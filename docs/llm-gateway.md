# HAProxy as an LLM Gateway: Access Control Design

## Overview

This document describes how to use HAProxy as an LLM gateway with fine-grained access control, and where the boundary between open-source and Enterprise capabilities lies.

**Status**: Design documentation for future implementation. Not yet implemented in haproxy-ui.

**Evidence levels** used below:
- **Official** — HAProxy documentation or official blog/gist example, with link in [References](#references)
- **Inferred** — conclusion drawn from official capabilities, not explicitly stated upstream
- **TODO** — needs verification before implementation

## Capability Matrix

| Capability | HAProxy Community | HAProxy Enterprise |
|------------|:---:|:---:|
| API key hashing + denylist (no plaintext keys) | Yes [1] | Yes [1] |
| ACL routing by path / method / header | Yes | Yes |
| Request-rate limiting (stick tables) | Yes | Yes |
| **Token-level rate limiting** via response `usage` parsing | Yes, single instance [1] | Yes + GPE global aggregation [1] |
| Routing by request-body `model` field | Yes (body buffering) [2] | Yes |
| Long timeouts / SSE streaming passthrough | Yes [3] | Yes |
| Prompt content inspection / PII redaction / semantic routing | No — Coraza SPOA can partially cover [4] | Yes, Enterprise WAF [5] |
| Intermediate API key encryption / instant revocation | No | Yes [1] |
| 150+ AI metrics + Fusion dashboards | No | Yes [5] |

**Conclusion (Official)**: The basic and intermediate AI-gateway controls — key hashing, denylists, per-key quotas, token accounting, model routing — are achievable with community HAProxy. Global aggregation, semantic prompt inspection, and key encryption are Enterprise features [1][5].

---

## Architecture

```
                        ┌──────────────────────────────────────────────┐
                        │  HAProxy (community) — edge governance       │
Client ───────────────▶ │  1. Bearer token → SHA-256 hash               │
                        │  2. denylist.acl / rate-limits.map lookup     │
                        │  3. stick-table tracking + 429 enforcement    │
                        │  4. req.body json_query → model-based routing │
                        │  5. long client/server timeouts, SSE passthru │
                        └──────────┬───────────────────────────────────┘
                                   │
                   ┌───────────────┴───────────────┐
                   ▼                               ▼
        ┌────────────────────┐          ┌────────────────────────┐
        │ coraza-spoa (opt.) │          │ LLM backends           │
        │ prompt pattern /   │          │ OpenAI / vLLM / Ollama │
        │ PII regex / injection│        │ split by model / cost   │
        └────────────────────┘          └────────────────────────┘
                   │
                   ▼
        log-format → webhook / SSE → haproxy-ui alert pipeline
```

**Key principle (Inferred)**: HAProxy handles identity, quota, routing, and observability at line rate. Content understanding is delegated to Coraza SPOA (open source) or Enterprise WAF.

---

## Community Edition Implementation

All snippets below are adapted from the official HAProxy AI gateway guide [1]; configuration syntax is validated against the HAProxy 2.6 configuration manual [2].

**Version anchor (Official)**: `json_query` is documented in 2.6 [2]; array support was added in 2.9 [6]. This project's dev stack runs HAProxy 3.3.17 through the `haproxytech/haproxy-alpine:s6-3.3` image (repo evidence: commit `b474394`), so all shown syntax is available. **TODO (Inferred)**: verify `json_query('$.usage.prompt_tokens','int')` against an actual OpenAI-shaped response on 3.3.17 before implementing token accounting — the upstream example [1] does not pin a HAProxy version.

### 1. API Key Authentication and Denylist

Never store plaintext provider keys on the load balancer. Hash the incoming Bearer token and match against a hashed denylist:

```haproxy
# Extract Bearer token, SHA-256, hex encode
http-request set-var(txn.key_hash) http_auth_bearer(Authorization),sha2(256),hex

# denylist.acl: one compromised key hash per line
acl blocked_key var(txn.key_hash) -m -i -f /etc/haproxy/denylist.acl
http-request deny deny_status 403 if blocked_key
```

**Note (Official)**: Hash the key with `sha2(256),hex`; generate the denylist entries with any SHA-256 utility. HAProxy Enterprise is designed to perform no file I/O after startup, and Fusion keeps the denylist current in memory [1]. On community HAProxy, reloading the config (or using Runtime API map updates) is required to apply denylist changes — **TODO**: verify Runtime API `add acl` support for `-f` file-backed ACLs in the target HAProxy version.

### 2. Token-Level Quotas

Map file format [1]:
```
<key-hash> <per-minute-prompt>:<per-day-prompt>:<per-minute-completion>:<per-day-completion>
5fd924625a10e0baacdb8 100:200:1000:50000
813490e4ba67813490e4 300:600:2000:30000
```

Stick tables (local + aggregate variants; aggregate requires GPE — Enterprise only [1]):
```haproxy
peers mypeers
    bind 0.0.0.0:10000
    server lb1
    server gpe 192.168.50.40:10000

    table rates_prompt_minute.local type string len 128 size 50k expire 1m store gpc(1),gpc_rate(1,60s)
    table rates_prompt_day.local     type string len 128 size 50k expire 24h store gpc(1),gpc_rate(1,1d)
    table rates_completion_minute.local type string len 128 size 50k expire 1m store gpc(1),gpc_rate(1,60s)
    table rates_completion_day.local     type string len 128 size 50k expire 24h store gpc(1),gpc_rate(1,1d)
```

Fetch limits, track usage, enforce 429:
```haproxy
frontend llm_gw
    bind *:8443 ssl crt /etc/haproxy/certs/

    http-request set-var(txn.key_hash) http_auth_bearer(Authorization),sha2(256),hex
    http-request set-var(txn.maxrate_min_prompt) var(txn.key_hash),map(/etc/haproxy/rate-limits.map,0),field(1,:)
    http-request set-var(txn.maxrate_day_prompt) var(txn.key_hash),map(/etc/haproxy/rate-limits.map,0),field(2,:)
    http-request set-var(txn.maxrate_min_completion) var(txn.key_hash),map(/etc/haproxy/rate-limits.map,0),field(3,:)
    http-request set-var(txn.maxrate_day_completion) var(txn.key_hash),map(/etc/haproxy/rate-limits.map,0),field(4,:)

    http-request track-sc0 var(txn.key_hash) table rates_prompt_minute.local
    http-request track-sc1 var(txn.key_hash) table rates_prompt_day.local
    http-request track-sc2 var(txn.key_hash) table rates_completion_minute.local
    http-request track-sc3 var(txn.key_hash) table rates_completion_day.local

    http-request set-var(txn.rate_prompt_minute) sc_gpc_rate(0,0)
    http-request set-var(txn.rate_prompt_day) sc_gpc_rate(1,0)
    http-request set-var(txn.rate_completion_minute) sc_gpc_rate(2,0)
    http-request set-var(txn.rate_completion_day) sc_gpc_rate(3,0)

    http-request deny status 429 if { var(txn.rate_prompt_minute),sub(txn.maxrate_min_prompt) gt 0 }
    http-request deny status 429 if { var(txn.rate_prompt_day),sub(txn.maxrate_day_prompt) gt 0 }
    http-request deny status 429 if { var(txn.rate_completion_minute),sub(txn.maxrate_min_completion) gt 0 }
    http-request deny status 429 if { var(txn.rate_completion_day),sub(txn.maxrate_day_completion) gt 0 }

    default_backend llm_upstream
```

Backfill actual token usage from the provider response [1]:
```haproxy
backend llm_upstream
    # json_query requires JSON Path; 'int' conversion fails the sample if not an integer [2]
    http-response set-var(txn.prompt_tokens) res.body,json_query('$.usage.prompt_tokens','int')
    http-response set-var(txn.completion_tokens) res.body,json_query('$.usage.completion_tokens','int')

    # Only count requests that were within quota
    http-request sc-add-gpc(0,0) var(txn.prompt_tokens) if { var(txn.rate_prompt_minute),sub(txn.maxrate_min_prompt) le 0 }
    http-request sc-add-gpc(2,0) var(txn.completion_tokens) if { var(txn.rate_completion_minute),sub(txn.maxrate_min_completion) le 0 }

    server openai api.openai.com:443 ssl sni str(api.openai.com) check
```

**Caveat (Official)**: This is eventually consistent — the current request cannot know its own token cost in advance; limits are enforced on the next request after the response is parsed [1].

### 3. Model-Based Routing

`json_query` is available as a sample converter in HAProxy 2.6 [2]; array support was added in 2.9 [6]. Use request-body inspection to route by `model`:

```haproxy
frontend llm_gw
    # Buffer request body (default tune.bufsize applies)
    http-request set-var(txn.model) req.body,json_query('$.model','string')

    use_backend be_expensive if { var(txn.model) -m str gpt-4o }
    use_backend be_cheap      if { var(txn.model) -m str gpt-4o-mini }
    use_backend be_local      if { var(txn.model) -m found -m str llama }
```

**Warning (Official)**: The `json_query` converter is explicitly *not suitable for content sanitization* — duplicate-key extraction is undefined and parsing stops beyond 20 nesting levels [2]. Use it for routing/classification only, never for security decisions about untrusted content.

### 4. Long Timeouts and SSE

LLM responses can take tens of seconds; SSE streams are long-lived. Budgets should be per-route [3]:

```haproxy
frontend llm_gw
    timeout client  5m
    timeout http-request 2m
    timeout queue   30s
    timeout connect 5s

backend llm_upstream
    timeout server  5m
    timeout tunnel  1h
    # Do not buffer SSE responses; forwarding must be immediate
    option http-server-close
```

**Note (Inferred)**: Keep `tune.bufsize` large enough for the JSON body you need to inspect (token accounting via `res.body` only sees the configured buffer size [1]). Raising it increases per-connection memory — size it against your actual prompt/response distribution and monitor memory.

### 5. Logging and Observability

```haproxy
log-format "%ci:%cp [%tr] %ft %b/%s %ST %B %Ta key=%[var(txn.key_hash)] model=%[var(txn.model)] prompt_tokens=%[var(txn.prompt_tokens)] completion_tokens=%[var(txn.completion_tokens)] rate_min=%[var(txn.rate_prompt_minute)]"
```

Feed these logs into the existing haproxy-ui alert pipeline (webhook/SSE) for quota-breach and cost-anomaly notifications.

---

## Limitations and Gotchas

| Issue | Detail | Mitigation |
|-------|--------|------------|
| **Streaming token counting** (Official [1][2]) | `json_query('$.usage...')` inspects only `tune.bufsize` bytes of the response; SSE streams never contain a complete body in the buffer | Use non-streaming endpoints for accounting; or count tokens upstream and report via a side channel — **TODO** |
| **Eventual consistency** (Official [1]) | Limits are enforced based on the *previous* response's token count | Acceptable for cost control; add hard request-count limits as a backstop |
| **Multi-instance limits** (Official [1]) | Community stick tables are local; with N instances, divide the limit by N or use `peers` for synchronization | Use `peers` for local synchronization; use GPE/Fusion for accurate aggregate limits |
| **json_query is not a sanitizer** (Official [2]) | Undefined duplicate-key handling; 20-level nesting cap | Route/classify only; use Coraza/Enterprise WAF for content security |
| **Map miss = zero quota** (Official [1]) | `map(...,0)` returns 0 for unknown keys → all requests denied | Provision a default quota entry or an explicit allow-list |
| **Large buffer memory** (Official [1]) | Raising `tune.bufsize` to capture full bodies raises per-connection memory | Measure actual body sizes; cap with `tune.maxrewrite` awareness |

---

## Enterprise-Only Capabilities

Do not attempt to reimplement these on community HAProxy without a clear ops cost justification [1][5]:

- **Global Profiling Engine (GPE)** — aggregates stick tables across active/active instances; also supports dynamic thresholds based on historical usage (e.g. limit = 2× previous day's P90).
- **Enterprise WAF prompt inspection** — evaluates prompt safety, prevents data loss (PII), and influences routing.
- **Intermediate API keys** — developers never see real provider keys; hashes/quotas managed at the gateway.
- **Fusion control plane** — 150+ AI-specific metrics, centralized denylist/quota management, dashboards.

---

## Open-Source Content Security Bridge

For prompt-level security on community HAProxy, integrate **Coraza SPOA** as described in `docs/waf-integration.md`:

```haproxy
# In the LLM frontend, before routing decisions
http-request set-var(txn.coraza.app) str(llm_gateway)
filter spoe engine coraza config /etc/haproxy/coraza.cfg
http-request send-spoe-group coraza coraza-req
http-request deny deny_status 403 if { var(txn.coraza.action) -m str deny }
```

Coraza/CRS can detect prompt-injection signatures, PII patterns (credit card, SSN), and oversized prompts. This is pattern/rule-based — it does **not** provide semantic understanding; treat it as a complement, not a replacement for Enterprise WAF [4].

---

## Integration with haproxy-ui (Future Implementation)

### Planned Capabilities

| Feature | Description |
|---------|-------------|
| **API key vault** | Store key hashes (never plaintext) scoped to node groups; denylist toggle with instant generation of `denylist.acl` |
| **Quota editor** | Per-key minute/day prompt+completion limits; generates `rate-limits.map`; versioned in config history |
| **Model routing rules** | Visual editor for `model` → backend mapping with cost labels; uses existing rule pipeline |
| **Runtime API integration** | Push denylist/quota map updates without full HAProxy reload (verify Runtime API support — TODO) |
| **Token usage dashboard** | Trend charts by key/model/backend; quota-breach alerts via existing webhook pipeline |
| **WAF integration** | Reuse `waf_applications` / `waf_exclusions` tables for LLM-specific prompt rules |

### Non-Goals

- Tokenizer execution inside the UI (performance cost; rely on provider-reported usage).
- Semantic prompt classification (requires a model call; out of scope).
- Multi-instance GPE replacement (recommend Enterprise or dedicated LLM gateway).

### Data Model Additions (Future)

```sql
-- Hashed API keys with per-key quotas
CREATE TABLE llm_api_keys (
    id TEXT PRIMARY KEY,
    node_group_id TEXT REFERENCES node_groups(id),
    key_hash TEXT NOT NULL UNIQUE,          -- SHA-256 hex, plaintext never stored
    label TEXT,
    minute_prompt_limit INTEGER DEFAULT 0,
    day_prompt_limit INTEGER DEFAULT 0,
    minute_completion_limit INTEGER DEFAULT 0,
    day_completion_limit INTEGER DEFAULT 0,
    blocked BOOLEAN DEFAULT false,
    created_at INTEGER, updated_at INTEGER
);

-- Model → backend routing rules
CREATE TABLE llm_model_routes (
    id TEXT PRIMARY KEY,
    node_group_id TEXT REFERENCES node_groups(id),
    model_pattern TEXT NOT NULL,            -- exact or prefix match
    backend_ref TEXT NOT NULL,              -- existing backend identifier
    cost_label TEXT,
    priority INTEGER DEFAULT 100,
    created_at INTEGER
);
```

---

## Quick Reference: Common Tasks

### Block a compromised key
1. Compute `sha256sum` of the key value.
2. Append the hash to `denylist.acl`.
3. Reload HAProxy (or Runtime API map update — TODO verify).

### Add a per-key quota
1. Compute the key hash.
2. Add `<hash> <min_prompt>:<day_prompt>:<min_completion>:<day_completion>` to `rate-limits.map`.
3. Reload; verify with `sc_gpc_rate` logs.

### Route a new model to a cheaper backend
1. Add `use_backend` rule with `req.body,json_query('$.model','string')` match.
2. Validate with `curl -d '{"model":"..."}'` against the gateway.
3. Confirm the backend selection in logs.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| All requests return 403 | Key missing from quota map → `map(...,0)` yields zero | Add default entry |
| Token counters stay at zero | `res.body` beyond `tune.bufsize`, or non-JSON response | Increase `tune.bufsize`; verify response has `$.usage` |
| 429 fires before quota is reached | Aggregate vs local table mix-up; or stale counters | Check `track-scN`/`sc_gpc_rate(N,0)` pairing |
| Model routing never matches | Request body not buffered, or `json_query` returns nil | Check `option http-buffer-request` equivalent; log `txn.model` |
| Long requests time out mid-stream | `timeout server`/`tunnel` too short | Raise per-route timeouts; verify backend supports SSE |

---

## References

1. [Create an HAProxy AI gateway to control LLM costs, security, and privacy](https://www.haproxy.com/blog/create-haproxy-ai-gateway-to-control-llm-costs-security-privacy) — HAProxy Technologies blog, 2024-07-11. Config gists: [key hash/denylist/quotas/stick tables/token parsing](https://gist.github.com/haproxytechblog/8a65a65b4f866f1a68e62b4573bee7a3).
2. [HAProxy 2.6 Configuration Manual — json_query converter](https://www.haproxy.org/download/2.6/doc/configuration.txt) — HAProxy.org.
3. [How to reduce latency in AI application delivery](https://www.haproxy.com/blog/how-to-reduce-latency-in-ai-application-delivery) — HAProxy Technologies blog, 2026-05-29.
4. [Lessons learned in LLM prompt security: securing AI with AI](https://www.haproxy.com/blog/lessons-learned-in-llm-prompt-security-securing-ai-with-ai) — HAProxy Technologies blog, 2025-04-24.
5. [AI Gateway to Secure and Route Your AI Traffic](https://www.haproxy.com/solutions/ai-gateway) and [Benefits of using an AI gateway](https://www.haproxy.com/blog/benefits-of-using-an-ai-gateway) — HAProxy Technologies, 2026.
6. [Announcing HAProxy 2.9 — JSON array support in json_query](https://www.haproxy.com/blog/announcing-haproxy-2-9) — HAProxy Technologies blog, 2023-12-05.
7. [What to Look for in a Rate Limiting Solution](https://www.haproxy.com/blog/what-to-look-for-in-a-rate-limiting-solution) — HAProxy Technologies blog, 2026-07-02.
8. Local companion design: `docs/waf-integration.md`.

---

## Changelog

| Date | Version | Description |
|------|---------|-------------|
| 2026-12-18 | 1.0 | Initial design document based on HAProxy official AI gateway guidance (2024–2026) |

---

## Related Documents

- [WAF integration design](waf-integration.md) — Coraza SPOA configuration for prompt-level inspection
- [SPOE-based AI gateway design](ai-gateway-spoa-design.md) — quota state machine and semantic governance in a dedicated ai-spoa agent
- [Background process conventions](bg-processes.md) — detached dev/mock services used for verification

---

*This document will be updated when implementation begins.*