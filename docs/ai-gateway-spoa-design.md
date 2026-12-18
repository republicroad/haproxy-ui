# SPOE-Based AI Gateway: Quota and Semantic Governance Design

## Overview

This document designs the **data plane** of an AI gateway built on HAProxy SPOE: an `ai-spoa` agent that enforces quotas and performs semantic governance. The control plane is haproxy-ui, which already provides node registration, transactional config, history, RBAC, SSE, and alerting.

**Status**: Design documentation. Not implemented.

**Relationship to other documents**:

| Document | Scope |
|----------|-------|
| `waf-integration.md` | Coraza SPOA for pattern-based WAF (prompt injection signatures, PII regex) |
| `llm-gateway.md` | HAProxy-native edge governance (key hashing, stick tables, model routing, token accounting caveats) |
| This document | SPOA data plane: quota state machine, tokenizer-based counting, semantic classification, sync/bypass split |

**Evidence levels** (same convention as `llm-gateway.md`): **Official** (HAProxy docs / upstream repos), **Inferred** (design conclusion from official capabilities), **TODO** (must verify before implementation).

---

## 1. Scope and Boundaries

### In scope

- Per-key / per-team / per-model **quota enforcement** with reservation and reconciliation
- **Token counting** with model-specific tokenizers at request and response phase
- **Semantic governance**: prompt injection scoring, PII detection, prompt classification, response-side DLP
- Allow / deny / throttle / route decisions returned to HAProxy as variables
- Control-plane integration: policy storage, config generation, usage reporting, audit

### Explicitly out of scope

| Excluded | Reason |
|----------|--------|
| Calling an LLM to classify every prompt | Circular dependency, seconds of latency, unbounded cost — breaks the SPOE milliseconds deadline |
| Full cost calculation (cache read/write, per-call fees) | Belongs to a dedicated billing pipeline; this agent reports normalized usage only |
| Multi-instance globally consistent quotas | Requires a shared state service (GPE/Redis); out of scope for v1 — see §4.4 |
| Replacing Coraza WAF | Coraza owns CRS rule matching; this agent owns AI-specific logic (§2) |

---

## 2. SPOE Architecture

### 2.1 Two engines, one frontend

Official SPOE 1.2 spec: *"A proxy can have several engines. Each engine is linked to an agent and only one."* [1]

```haproxy
frontend llm_gw
    bind *:8443 ssl crt /etc/haproxy/certs/

    # Engine 1: Coraza WAF (pattern-based, see waf-integration.md)
    http-request set-var(txn.coraza.app) str(llm_gateway)
    filter spoe engine coraza config /etc/haproxy/coraza.cfg
    http-request send-spoe-group coraza coraza-req
    http-request deny deny_status 403 if { var(txn.coraza.action) -m str deny }

    # Engine 2: AI quota + semantic governance (this design)
    filter spoe engine aigate config /etc/haproxy/aigate.cfg
    http-request send-spoe-group aigate ai-req

    http-request deny deny_status 403 if { var(txn.ai.decision) -m str deny }
    http-request deny deny_status 429 if { var(txn.ai.decision) -m str throttle }

    use_backend be_cheap if { var(txn.ai.route_hint) -m str cheap }
    default_backend llm_upstream

backend llm_upstream
    # Response phase: reconcile actual token usage
    http-response send-spoe-group aigate ai-res
```

**Decision order (Inferred)**: Coraza runs first so clearly malicious requests are dropped before spending tokenizer cycles. Both engines are synchronous and additive in latency — measure the combined P99 before enabling both in production (§6.3).

### 2.2 Agent internal layout

```
ai-spoa (single binary, Rust)
├── SPOP transport        # handshake, pipelining, frame correlation
├── QuotaEngine           # in-memory buckets, reserve/reconcile
├── TokenizerRegistry     # model → tokenizers::Tokenizer (HF tokenizer.json)
├── PolicyMatcher         # key_hash / team / model → policy
├── SemanticRules         # regex + length + lightweight classifier
└── StateReporter         # batched usage flush → haproxy-ui API
```

---

## 3. SPOE Message Contract

### 3.1 Request message (`ai-req`)

```haproxy
[aigate]
spoe-agent ai-agent
    messages ai-req ai-res
    groups   ai-req ai-res
    option   var-prefix ai
    option   set-on-error error
    timeout  processing 5ms
    use-backend ai-spoa
    log      global

spoe-message ai-req
    args app=var(txn.coraza.app) key_hash=var(txn.key_hash) \
         model=var(txn.model) path=path method=method \
         src_ip=src body=req.body body_len=req.hdr_cnt(Content-Length) \
         user_agent=req.hdr(User-Agent)

spoe-group ai-req
    messages ai-req
```

**Body arg caveat (Official [1])**: SPOE analysis is limited to one `tune.bufsize` and request side only for older agents. For large prompts, either raise `tune.bufsize` (memory cost) or send only `body_len` + a bounded prefix (§5.1).

### 3.2 Response message (`ai-res`)

```haproxy
spoe-message ai-res
    args app=var(txn.coraza.app) key_hash=var(txn.key_hash) \
         model=var(txn.model) status=status \
         usage_json=res.body response_prefix=res.body
    event on-http-response

spoe-group ai-res
    messages ai-res
```

### 3.3 Variables returned by the agent

| Variable | Type | Meaning | HAProxy consumer |
|----------|------|---------|------------------|
| `txn.ai.decision` | string | `allow` / `deny` / `throttle` | `http-request deny` |
| `txn.ai.quota_remaining` | int | Remaining token budget in current window | log / response header |
| `txn.ai.token_est` | int | Pre-request input token estimate | log / quota audit |
| `txn.ai.risk_score` | int | Combined injection + PII risk (0–100) | log / deny threshold |
| `txn.ai.pii_hit` | bool | PII pattern matched | log / alert |
| `txn.ai.route_hint` | string | `cheap` / `standard` / `premium` | `use_backend` |
| `txn.ai.error` | int | Agent internal error code | fail-open/closed (§4.5) |

Naming rule (Official [1]): variables appear as `<scope>.<var-prefix>.<name>` — here `txn.ai.*` because `set-var(txn.*)` was used and `var-prefix ai` is configured.

---

## 4. Quota Governance

### 4.1 Dimensions

A quota key is composed of four dimensions:

```
quota_key = tenant_id | team_id | key_hash | model_family
```

Each dimension may be omitted by policy (e.g. a team-wide pool shared across keys). Limits are tracked per **token class**, not just total:

| Class | Source | Counted at |
|-------|--------|-----------|
| input_uncached | `token_est` minus cached | request (estimate), reconciled at response |
| input_cached | provider usage | response only |
| input_cache_write | provider usage | response only |
| output | provider usage | response only |

This matches the normalized schema in `llm-gateway.md` §References [1] and avoids the "each provider's input_tokens means something different" attribution bug.

### 4.2 Reserve / reconcile state machine

Native HAProxy token limiting is eventually consistent — it counts the *previous* response's usage [2]. The SPOA improves this with a reservation:

```
Request phase:
  est = tokenizer.encode(body).len
  if budget.remaining < est → decision = throttle
  else → budget.reserve(est); decision = allow; txn.ai.token_est = est

Response phase:
  actual = parse_usage(res.body)        # normalized classes
  budget.reconcile(reserved=est, actual=actual)
  # over-estimate → release difference
  # under-estimate → deduct extra (may push next request into throttle)
  state_reporter.enqueue(usage_record)
```

**Boundary (Inferred)**: reservation protects against burst overshoot but is still an estimate. A hard request-count cap in HAProxy stick tables (from `llm-gateway.md` §2) remains the backstop.

### 4.3 Enforcement layers

| Layer | Mechanism | Granularity | Latency |
|-------|-----------|-------------|---------|
| L1 | HAProxy stick table | per IP / key, request rate | in-process, ns |
| L2 | ai-spoa in-memory bucket | token budget, reserve/reconcile | ~100µs (TODO benchmark) |
| L3 | haproxy-ui policy store | daily/monthly caps, anomaly detection | async, offline |

L1 is always on. L2 is the SPOA's job. L3 is reporting and alerting, not on the critical path.

### 4.4 Consistency model

| Deployment | Approach | Trade-off |
|------------|----------|-----------|
| Single instance | In-memory buckets in ai-spoa | Exact, fastest |
| Multiple instances, static split | Divide quota by N (same as HAProxy-native approach [2]) | No coordination; wastes headroom when traffic is uneven |
| Multiple instances, shared state | Redis / GPE-style aggregation | Accurate but adds network hop; **TODO** verify latency against `timeout processing` |

**v1 decision (Inferred)**: single-instance in-memory quotas only. For HA pairs, use static split plus a per-node ceiling. Document the limitation rather than silently over-limit.

### 4.5 Fail policy

Reuse the WAF document's fail-open/closed model:

```haproxy
# Fail-open default (availability first)
# no action on txn.ai.error

# Fail-closed for sensitive routes
acl sensitive path_beg /api/admin /api/payment
http-request deny deny_status 500 if sensitive { var(txn.ai.error) -m int gt 0 }
```

Agent-side: on `timeout processing` expiry, HAProxy applies `option set-on-error error` → `txn.ai.error` is set. **TODO**: confirm exact `set-on-error` semantics on HAProxy 3.3.17 (project's dev image) with a staging test.

---

## 5. Semantic Governance

### 5.1 Token counting

**Library choice (Inferred)**: Rust `haproxy-spoe-rs` + HuggingFace `tokenizers` crate. The `tokenizers` crate is Rust-native, loads `tokenizer.json` per model, and is MIT/Apache licensed [3].

```
TokenizerRegistry:
  model "gpt-*"    → tiktoken-compatible BPE
  model "llama/*"  → HF tokenizer.json
  model "claude/*" → HF tokenizer.json (approximate; provider count is authoritative)
```

**Accuracy boundary (Official [3])**: HF tokenizers and provider tokenizers can diverge (Anthropic notes Claude 4.7+ produces ~30% more tokens for the same text). The SPOA estimate is a **budget guard**, not a billing source. Provider `usage` from the response is authoritative and reconciles the estimate (§4.2).

**Large body handling**: if `body` exceeds the SPOE frame limit, send `body_len` only and use a cheap byte/4 estimate (`len/4`) for pre-check, then mark `token_est` as approximate. Never fail the request because the body did not fit.

### 5.2 Prompt classification

Two tiers:

| Tier | Runs in | Checks | Deadline |
|------|---------|--------|----------|
| Sync (mandatory) | SPOA handler, every request | length, keyword blocklist, PII regex, simple injection signatures | <5 ms |
| Bypass (sampled) | Python sidecar, async | transformer-based injection classifier, embedding similarity to known attacks, topic sensitivity | no SPOE deadline |

Bypass results are cached by a hash of the prompt prefix and written back into the SPOA's rule cache. Subsequent identical/near-identical prompts inherit the score without a second model call.

**Relationship to Coraza (Inferred)**: Coraza/CRS already covers signature-based injection and PII patterns via `waf-integration.md`. The SPOA's regex layer should stay minimal and focus on **AI-specific** signals (e.g. "ignore previous instructions", role-play jailbreak openers, prompt-exfiltration requests). Avoid duplicating CRS rules.

### 5.3 Response-side DLP

`ai-res` runs on `on-http-response` and inspects `response_prefix` (bounded by `tune.bufsize`). It can:

- Detect PII leakage in the answer (regex + cached classifier result)
- Detect data-exfiltration patterns (base64 blobs, long hex strings, internal hostnames)
- Set `txn.ai.decision = deny` to block the response

**Boundary (Official [1])**: response inspection is limited to one buffer; SSE streams cannot be fully inspected. For streaming, response-side DLP is best-effort only — mark it as such in the UI.

### 5.4 Sync vs bypass rationale

The SPOE handler runs on the critical path: HAProxy suspends the stream until ACK. Heavy processing must not happen there. The bypass sidecar is the only place a model call is acceptable, and it must be fail-open and sampled.

---

## 6. Agent Implementation

### 6.1 Language

Rust is the primary choice (`haproxy-spoe-rs` v1.0 + `tokenizers`). Go is the fallback if the team lacks Rust capacity. Zig is not recommended — see the language evaluation in the design discussion: no SPOE library exists, and the protocol stack would need to be implemented from scratch [4].

### 6.2 Module boundaries

| Module | Responsibility | State |
|--------|----------------|-------|
| `transport` | SPOP handshake, pipelining, frame correlation | connection-scoped |
| `quota` | reserve / reconcile / bucket expiry | in-memory, sharded by quota_key |
| `tokenizer` | model → tokenizer lookup, encode | read-only cache |
| `policy` | match key_hash / team / model → limits | loaded from haproxy-ui API at start + reload |
| `semantic` | regex, PII, cached classifier scores | rule cache + bypass results |
| `reporter` | batched usage events → haproxy-ui | bounded queue, drop on overflow |

### 6.3 Performance budget

| Phase | Budget | Notes |
|-------|--------|-------|
| SPOP decode + encode | <0.2 ms | Rust agent, pipelined [3] |
| Policy lookup | <0.1 ms | in-memory hash map |
| Tokenizer encode | 0.5–2 ms | depends on prompt length; skip for small bodies |
| Semantic sync rules | <0.5 ms | regex only |
| **Total handler** | **<5 ms** | `timeout processing` hard deadline |

**Combined P99 (Inferred)**: Coraza + ai-spoa both add latency. Measure with both engines enabled before rollout. If combined P99 exceeds budget, merge into a single agent with two message groups (still two logical pipelines, one transport).

---

## 7. Control-Plane Integration (haproxy-ui)

### 7.1 Data model additions

Extends the tables proposed in `llm-gateway.md`:

```sql
-- Quota policies (dimensions + per-class limits)
CREATE TABLE ai_quota_policies (
    id TEXT PRIMARY KEY,
    node_group_id TEXT REFERENCES node_groups(id),
    scope_type TEXT NOT NULL,              -- 'tenant' | 'team' | 'key' | 'model'
    scope_value TEXT NOT NULL,             -- key_hash / team id / model family
    window TEXT NOT NULL,                  -- '1m' | '1d' | '1mo'
    input_limit INTEGER,
    input_cached_limit INTEGER,
    input_cache_write_limit INTEGER,
    output_limit INTEGER,
    request_limit INTEGER,                 -- L1 backstop
    on_exceed TEXT DEFAULT 'throttle',     -- 'throttle' | 'deny'
    enabled BOOLEAN DEFAULT true,
    created_at INTEGER, updated_at INTEGER
);

-- Usage records flushed from ai-spoa
CREATE TABLE ai_usage_records (
    id TEXT PRIMARY KEY,
    ts INTEGER NOT NULL,
    node_id TEXT NOT NULL,
    tenant_id TEXT, team_id TEXT, key_hash TEXT, model TEXT,
    input_uncached INTEGER, input_cached INTEGER,
    input_cache_write INTEGER, output INTEGER,
    estimated_input INTEGER,               -- what SPOA reserved
    reconcile_delta INTEGER,               -- actual - estimate
    decision TEXT,
    created_at INTEGER
);

-- Semantic governance rules
CREATE TABLE ai_semantic_rules (
    id TEXT PRIMARY KEY,
    node_group_id TEXT REFERENCES node_groups(id),
    kind TEXT NOT NULL,                    -- 'keyword' | 'regex' | 'pii' | 'classifier'
    pattern TEXT NOT NULL,
    action TEXT NOT NULL,                  -- 'log' | 'deny' | 'score'
    risk_weight INTEGER DEFAULT 0,
    scope TEXT DEFAULT 'request',          -- 'request' | 'response'
    enabled BOOLEAN DEFAULT true,
    created_at INTEGER
);
```

### 7.2 UI surfaces

| Page | Content |
|------|---------|
| **AI Gateway → Quotas** | Policy list, dimension filters, per-class limits, on-exceed action |
| **AI Gateway → Keys** | Reuse `llm_api_keys` from `llm-gateway.md`; show live remaining budget |
| **AI Gateway → Semantic Rules** | Rule editor, risk weight, request/response scope, dry-run mode |
| **AI Gateway → Usage** | Token trends by key/team/model, reconcile-delta distribution, throttle events |
| **AI Gateway → Config** | Generated `aigate.cfg` + `spoe.cfg` preview, diff, transaction push |

All config changes flow through the existing transactional config pipeline — do not hand-edit files (this is the P6.2 lesson recorded in `bg-processes.md`).

### 7.3 Alerting

| Event | Channel |
|-------|---------|
| Quota threshold crossing (80%) | Webhook + SSE |
| Throttle / deny spike | Webhook + SSE |
| Reconcile delta > 20% | Webhook (tokenizer drift signal) |
| Agent unreachable | Existing node health alert |

---

## 8. Observability

Export from ai-spoa as counters/gauges (pull or push to haproxy-ui):

| Metric | Type | Purpose |
|--------|------|---------|
| `ai_requests_total{decision}` | counter | allow/deny/throttle breakdown |
| `ai_handler_duration_seconds` | histogram | must stay under 5 ms |
| `ai_tokens_reserved_total` / `ai_tokens_reconciled_total` | counter | estimate accuracy |
| `ai_reconcile_delta` | histogram | tokenizer drift |
| `ai_quota_remaining{scope}` | gauge | budget burn |
| `ai_semantic_hits_total{kind}` | counter | PII / injection hit rate |
| `ai_spoe_errors_total` | counter | timeouts, malformed frames |

HAProxy log-format additions:

```haproxy
log-format "... ai_decision=%[var(txn.ai.decision)] ai_est=%[var(txn.ai.token_est)] ai_quota=%[var(txn.ai.quota_remaining)] ai_risk=%[var(txn.ai.risk_score)]"
```

---

## 9. Rollout Plan

| Phase | Deliverable | Exit criterion |
|-------|-------------|----------------|
| **P11.0 Spike** | Minimal Rust SPOA: NOTIFY/ACK echo + one `set-var` | Round-trip P99 < 1 ms on dev stack; HAProxy 3.3.17 config validates |
| **P11.1 Quota MVP** | Reserve/reconcile, key_hash + model dimensions, 1m/1d windows | Quota enforced under 100 rps synthetic load; reconcile delta measured |
| **P11.2 Tokenizer** | HF tokenizer.json registry, per-model encode | Estimate error < 10% on sample prompts; large-body fallback works |
| **P11.3 Semantic sync** | Keyword/regex/PII rules, risk score, bypass stub | <5 ms handler P99 with rules enabled |
| **P11.4 Control plane** | haproxy-ui tables + Quotas/Rules/Usage pages, config generation | Config generated transactionally; history/diff works |
| **P11.5 Bypass sidecar** | Python classifier + result cache | Sampled classification, cache hit rate measured |
| **P11.6 Response DLP** | `ai-res` handler, SSE limitation documented | DLP blocks non-streaming leaks; streaming marked best-effort |

**Gate rule**: P11.0's latency result decides whether to continue. If the two-engine combined P99 cannot meet the deadline, reconsider merging engines or reducing the sync tier.

---

## 10. Risks and Open Questions

| Risk / question | Impact | Mitigation / next step |
|-----------------|--------|------------------------|
| `set-on-error` semantics on HAProxy 3.3.17 | Fail policy may not trigger as designed | TODO: staging test with agent killed mid-request |
| Coraza + ai-spoa combined latency | Could exceed 5 ms under load | TODO: benchmark both engines; consider single agent |
| Tokenizer divergence from provider | Budget guards mis-estimate | Reconcile from usage; alert on delta > 20% |
| Multi-instance quota accuracy | Over-limit in HA pair | v1 static split; document limitation |
| Bypass cache staleness | Old classifier score applied to new prompt | Hash prefix + TTL; invalidate on rule change |
| AGPL concern | Only relevant if using `tokenizers-zig` (not chosen) | Rust `tokenizers` is MIT/Apache |

---

## Related Documents

- [WAF integration design](waf-integration.md) — Coraza SPOA, engine 1 of the same frontend
- [HAProxy as an LLM Gateway](llm-gateway.md) — native edge governance, token usage normalization, capability matrix
- [中文版 / Chinese version](ai-gateway-spoa-design.zh.md) — this design in Chinese
- [Streaming compliance TTFT & Zig feasibility](bestpractice/llm-streaming-guardrails-ttft-and-zig.md) — research backing the SSE inspection proxy upgrade path
- [Background process conventions](bg-processes.md) — detached dev/mock services for verification

---

## References

1. [HAProxy SPOE specification v1.2](https://github.com/haproxy/haproxy/blob/master/doc/SPOE.txt) — multi-engine, events, `var-prefix`, `set-on-error`, buffer limits.
2. [Create an HAProxy AI gateway](https://www.haproxy.com/blog/create-haproxy-ai-gateway-to-control-llm-costs-security-privacy) — HAProxy Technologies, 2024-07-11. Eventually-consistent token limiting and its limitations.
3. [haproxy-spoe-rs](https://blog.none.at/blog/2026/2026-04-12-haproxy-spoa-rs/) — Rust SPOA library, pipelining, performance budget, `tokenizers` rationale (author benchmark, not independently verified).
4. Language ecosystem: [HAProxy Wiki SPOE](https://github-wiki-see.page/m/haproxy/wiki/wiki/SPOE%3A-Stream-Processing-Offloading-Engine), [tokenizers-zig](https://github.com/SMC17/tokenizers-zig).
5. [LLM Token Cost: How It Is Calculated and Attributed](https://signalcost.com/blog/llm-token-cost-attribution) — token class normalization, 2026-09-24 snapshot.
6. [OpenRouter Usage Accounting](https://openrouter.ai/docs/cookbook/administration/usage-accounting) — cached / cache-write / reasoning token fields in provider usage.

---

## Changelog

| Date | Version | Description |
|------|---------|-------------|
| 2026-12-18 | 0.1 | Initial design: quota state machine, semantic governance tiers, SPOE contract, rollout plan |

---

*Implementation has not started. All `TODO` items must be resolved in P11.0/P11.1 before committing to the design.*
