# 基于 SPOE 的 AI 网关：额度与语义治理设计

## 概述

本文档设计基于 HAProxy SPOE 的 AI 网关**数据面**：一个 `ai-spoa` Agent，负责额度执行与语义治理。控制面由 haproxy-ui 承担——项目已具备节点注册、事务化配置、历史、RBAC、SSE 与告警能力。

**状态**：设计文档，尚未实施。

**与其他文档的分工**：

| 文档 | 范围 |
|------|------|
| `waf-integration.md` | Coraza SPOA，基于规则的 WAF（注入特征、PII 正则） |
| `llm-gateway.md` | HAProxy 原生边缘治理（key 哈希、stick-table、模型路由、token 计数陷阱） |
| 本文档 | SPOA 数据面：额度状态机、基于 tokenizer 的计数、语义分类、同步/旁路分层 |

**依据等级**（沿用 `llm-gateway.md` 约定）：**官方**（HAProxy 文档 / 上游仓库）、**推断**（基于官方能力的设计结论）、**TODO**（实施前必须验证）。

---

## 1. 范围与边界

### 范围内

- 按 key / 团队 / 模型维度的**额度执行**，带预占与校正
- 按模型选择 tokenizer 的 **token 计数**（请求侧与响应侧）
- **语义治理**：注入打分、PII 检测、prompt 分类、响应侧 DLP
- 向 HAProxy 返回 allow / deny / throttle / route 决策变量
- 控制面集成：策略存储、配置生成、用量上报、审计

### 明确不做

| 排除项 | 原因 |
|--------|------|
| 每次请求都调用 LLM 做分类 | 循环依赖、秒级延迟、成本不可控——直接突破 SPOE 的毫秒级期限 |
| 完整成本计算（cache read/write、按次调用费） | 属于专用计费管线；本 Agent 只上报归一化用量 |
| 多实例全局强一致额度 | 需要共享状态服务（GPE / Redis），v1 不做——见 §4.4 |
| 替代 Coraza WAF | Coraza 负责 CRS 规则匹配；本 Agent 负责 AI 特有逻辑（§2） |

---

## 2. SPOE 架构

### 2.1 一个 frontend，两个 engine

SPOE 1.2 规范明确："A proxy can have several engines. Each engine is linked to an agent and only one." [1]

```haproxy
frontend llm_gw
    bind *:8443 ssl crt /etc/haproxy/certs/

    # Engine 1：Coraza WAF（基于规则，见 waf-integration.md）
    http-request set-var(txn.coraza.app) str(llm_gateway)
    filter spoe engine coraza config /etc/haproxy/coraza.cfg
    http-request send-spoe-group coraza coraza-req
    http-request deny deny_status 403 if { var(txn.coraza.action) -m str deny }

    # Engine 2：AI 额度 + 语义治理（本文档设计）
    filter spoe engine aigate config /etc/haproxy/aigate.cfg
    http-request send-spoe-group aigate ai-req

    http-request deny deny_status 403 if { var(txn.ai.decision) -m str deny }
    http-request deny deny_status 429 if { var(txn.ai.decision) -m str throttle }

    use_backend be_cheap if { var(txn.ai.route_hint) -m str cheap }
    default_backend llm_upstream

backend llm_upstream
    # 响应侧：校正实际 token 用量
    http-response send-spoe-group aigate ai-res
```

**决策顺序（推断）**：Coraza 先跑，明显恶意的请求在消耗 tokenizer 周期之前就被丢弃。两个 engine 都是同步的，延迟叠加——上线前必须实测合并后的 P99（§6.3）。

### 2.2 Agent 内部模块

```
ai-spoa（单二进制，Rust）
├── SPOP 传输层       # 握手、pipelining、帧关联
├── QuotaEngine       # 内存桶、预占/校正
├── TokenizerRegistry # model → tokenizers::Tokenizer（HF tokenizer.json）
├── PolicyMatcher     # key_hash / team / model → 策略
├── SemanticRules     # 正则 + 长度 + 轻量分类器
└── StateReporter     # 批量用量刷新 → haproxy-ui API
```

---

## 3. SPOE 消息契约

### 3.1 请求消息（`ai-req`）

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

**body 参数限制（官方 [1]）**：SPOE 分析受限于一个 `tune.bufsize`，且旧 Agent 只覆盖请求侧。大 prompt 要么调大 `tune.bufsize`（内存代价），要么只发送 `body_len` + 有界前缀（§5.1）。

### 3.2 响应消息（`ai-res`）

```haproxy
spoe-message ai-res
    args app=var(txn.coraza.app) key_hash=var(txn.key_hash) \
         model=var(txn.model) status=status \
         usage_json=res.body response_prefix=res.body
    event on-http-response

spoe-group ai-res
    messages ai-res
```

### 3.3 Agent 返回变量

| 变量 | 类型 | 含义 | HAProxy 消费方 |
|------|------|------|----------------|
| `txn.ai.decision` | string | `allow` / `deny` / `throttle` | `http-request deny` |
| `txn.ai.quota_remaining` | int | 当前窗口剩余 token 额度 | 日志 / 响应头 |
| `txn.ai.token_est` | int | 请求前输入 token 估算 | 日志 / 额度审计 |
| `txn.ai.risk_score` | int | 注入 + PII 综合风险（0–100） | 日志 / 拒绝阈值 |
| `txn.ai.pii_hit` | bool | 命中 PII 模式 | 日志 / 告警 |
| `txn.ai.route_hint` | string | `cheap` / `standard` / `premium` | `use_backend` |
| `txn.ai.error` | int | Agent 内部错误码 | fail-open/closed（§4.5） |

命名规则（官方 [1]）：变量呈现为 `<scope>.<var-prefix>.<name>`——此处因使用 `set-var(txn.*)` 且配置 `var-prefix ai`，故为 `txn.ai.*`。

---

## 4. 额度治理

### 4.1 维度

额度键由四个维度组成：

```
quota_key = tenant_id | team_id | key_hash | model_family
```

策略可省略维度（例如团队级池跨 key 共享）。限制按 **token 类别** 跟踪，而非只看总数：

| 类别 | 来源 | 计数时机 |
|------|------|----------|
| input_uncached | `token_est` 减去 cached | 请求侧（估算），响应侧校正 |
| input_cached | provider usage | 仅响应侧 |
| input_cache_write | provider usage | 仅响应侧 |
| output | provider usage | 仅响应侧 |

这与 `llm-gateway.md` 参考文档 [1] 的归一化 schema 一致，避免"各家 input_tokens 含义不同"的归因错误。

### 4.2 预占 / 校正状态机

HAProxy 原生 token 限流是最终一致的——它统计的是**上一次**响应的用量 [2]。SPOA 通过预占改进：

```
请求阶段：
  est = tokenizer.encode(body).len
  if budget.remaining < est → decision = throttle
  else → budget.reserve(est); decision = allow; txn.ai.token_est = est

响应阶段：
  actual = parse_usage(res.body)        # 归一化后的各类别
  budget.reconcile(reserved=est, actual=actual)
  # 高估 → 释放差额
  # 低估 → 追加扣减（可能使下一请求进入 throttle）
  state_reporter.enqueue(usage_record)
```

**边界（推断）**：预占防止突发超额，但仍是估算。HAProxy stick-table 的硬请求数上限（见 `llm-gateway.md` §2）继续作为兜底。

### 4.3 执行分层

| 层 | 机制 | 粒度 | 延迟 |
|----|------|------|------|
| L1 | HAProxy stick-table | 按 IP / key 的请求速率 | 进程内，ns 级 |
| L2 | ai-spoa 内存桶 | token 额度，预占/校正 | ~100µs（TODO 基准测试） |
| L3 | haproxy-ui 策略库 | 日/月上限、异常检测 | 异步，离线 |

L1 常开；L2 是 SPOA 的职责；L3 只做上报与告警，不在关键路径上。

### 4.4 一致性模型

| 部署形态 | 方案 | 取舍 |
|----------|------|------|
| 单实例 | ai-spoa 内存桶 | 精确、最快 |
| 多实例静态分片 | 额度除以 N（与 HAProxy 原生方案 [2] 相同） | 无协调；流量不均时浪费余量 |
| 多实例共享状态 | Redis / GPE 式聚合 | 精确但增加网络跳转；**TODO** 验证延迟是否满足 `timeout processing` |

**v1 决策（推断）**：只支持单实例内存额度。HA 配对时用静态分片 + 单节点上限，并明确写入文档，避免静默超额。

### 4.5 失败策略

沿用 WAF 文档的 fail-open / fail-closed 模型：

```haproxy
# 默认 fail-open（可用性优先）
# 不对 txn.ai.error 采取动作

# 敏感路径 fail-closed
acl sensitive path_beg /api/admin /api/payment
http-request deny deny_status 500 if sensitive { var(txn.ai.error) -m int gt 0 }
```

Agent 侧：`timeout processing` 到期时，HAProxy 通过 `option set-on-error error` 设置 `txn.ai.error`。**TODO**：在项目 dev 镜像的 HAProxy 3.3.17 上用 staging 测试确认 `set-on-error` 的确切语义。

---

## 5. 语义治理

### 5.1 Token 计数

**库选型（推断）**：Rust `haproxy-spoe-rs` + HuggingFace `tokenizers` crate。`tokenizers` 是 Rust 原生实现，按模型加载 `tokenizer.json`，MIT/Apache 许可 [3]。

```
TokenizerRegistry:
  model "gpt-*"    → tiktoken 兼容的 BPE
  model "llama/*"  → HF tokenizer.json
  model "claude/*" → HF tokenizer.json（近似；provider 计数才是权威）
```

**准确性边界（官方 [3]）**：HF tokenizer 与 provider tokenizer 可能不一致（Anthropic 指出 Claude 4.7+ 对同样文本多产生约 30% token）。SPOA 估算是**预算护栏**，不是计费依据；响应中的 provider `usage` 才是权威，用于校正估算（§4.2）。

**大 body 处理**：若 `body` 超出 SPOE 帧上限，只发 `body_len`，用廉价估算（`len/4`）做预检，并把 `token_est` 标记为近似值。绝不因为 body 放不下而让请求失败。

### 5.2 Prompt 分类

分两层：

| 层 | 运行位置 | 检查内容 | 期限 |
|----|----------|----------|------|
| 同步（每次请求） | SPOA handler | 长度、关键词黑名单、PII 正则、简单注入特征 | <5 ms |
| 旁路（抽样） | Python sidecar，异步 | transformer 注入分类器、与已知攻击的 embedding 相似度、主题敏感度 | 无 SPOE 期限 |

旁路结果按 prompt 前缀哈希缓存，写回 SPOA 规则缓存。后续相同或近似 prompt 无需再次调用模型即可继承评分。

**与 Coraza 的关系（推断）**：Coraza/CRS 已通过 `waf-integration.md` 覆盖基于特征的注入与 PII 模式。SPOA 的正则层应保持最小，专注 **AI 特有**信号（如 "ignore previous instructions"、角色扮演越狱开头、prompt 外泄请求），避免重复 CRS 规则。

### 5.3 响应侧 DLP

`ai-res` 在 `on-http-response` 运行，检查 `response_prefix`（受 `tune.bufsize` 限制）。可以：

- 检测回答中的 PII 泄漏（正则 + 缓存的分类器结果）
- 检测数据外泄模式（base64 大块、长十六进制串、内部主机名）
- 设置 `txn.ai.decision = deny` 阻断响应

**边界（官方 [1]）**：响应检查受限于单个 buffer，SSE 流无法完整检查。流式场景下响应侧 DLP 只能是尽力而为——UI 中必须明确标注。

### 5.4 同步/旁路分层理由

SPOE handler 运行在关键路径上：HAProxy 挂起流直到 ACK。重处理不能放在这里。旁路 sidecar 是唯一可以接受模型调用的地方，且必须 fail-open 并抽样。

---

## 6. Agent 实现

### 6.1 语言

首选 Rust（`haproxy-spoe-rs` v1.0 + `tokenizers`）。若团队缺乏 Rust 能力，Go 作为备选。不推荐 Zig——语言评估见设计讨论：没有 SPOE 库，协议栈需要从零实现 [4]。

### 6.2 模块边界

| 模块 | 职责 | 状态 |
|------|------|------|
| `transport` | SPOP 握手、pipelining、帧关联 | 连接级 |
| `quota` | 预占 / 校正 / 桶过期 | 内存，按 quota_key 分片 |
| `tokenizer` | model → tokenizer 查找与 encode | 只读缓存 |
| `policy` | key_hash / team / model → 限制 | 启动时从 haproxy-ui API 加载 + reload |
| `semantic` | 正则、PII、缓存的分类器评分 | 规则缓存 + 旁路结果 |
| `reporter` | 批量用量事件 → haproxy-ui | 有界队列，溢出则丢弃 |

### 6.3 性能预算

| 阶段 | 预算 | 说明 |
|------|------|------|
| SPOP 解码 + 编码 | <0.2 ms | Rust agent，pipelined [3] |
| 策略查找 | <0.1 ms | 内存 hash map |
| tokenizer encode | 0.5–2 ms | 取决于 prompt 长度；小 body 跳过 |
| 同步语义规则 | <0.5 ms | 仅正则 |
| **handler 总计** | **<5 ms** | `timeout processing` 硬期限 |

**合并 P99（推断）**：Coraza 与 ai-spoa 都增加延迟。两者同时开启前必须基准测试。若合并 P99 超预算，考虑合并为单 agent + 两个消息组（仍是两条逻辑流水线，一套传输）。

---

## 7. 控制面集成（haproxy-ui）

### 7.1 数据模型增补

扩展 `llm-gateway.md` 中提出的表：

```sql
-- 额度策略（维度 + 按类别的限制）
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
    request_limit INTEGER,                 -- L1 兜底
    on_exceed TEXT DEFAULT 'throttle',     -- 'throttle' | 'deny'
    enabled BOOLEAN DEFAULT true,
    created_at INTEGER, updated_at INTEGER
);

-- ai-spoa 刷新的用量记录
CREATE TABLE ai_usage_records (
    id TEXT PRIMARY KEY,
    ts INTEGER NOT NULL,
    node_id TEXT NOT NULL,
    tenant_id TEXT, team_id TEXT, key_hash TEXT, model TEXT,
    input_uncached INTEGER, input_cached INTEGER,
    input_cache_write INTEGER, output INTEGER,
    estimated_input INTEGER,               -- SPOA 预占值
    reconcile_delta INTEGER,               -- 实际 - 估算
    decision TEXT,
    created_at INTEGER
);

-- 语义治理规则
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

### 7.2 UI 页面

| 页面 | 内容 |
|------|------|
| **AI 网关 → 额度** | 策略列表、维度过滤、按类别限制、超限动作 |
| **AI 网关 → Key** | 复用 `llm_api_keys`（见 `llm-gateway.md`），展示实时剩余额度 |
| **AI 网关 → 语义规则** | 规则编辑器、风险权重、请求/响应作用域、dry-run |
| **AI 网关 → 用量** | 按 key/team/model 的 token 趋势、校正差额分布、throttle 事件 |
| **AI 网关 → 配置** | `aigate.cfg` + `spoe.cfg` 预览、diff、事务推送 |

所有配置变更必须走现有事务化配置管线——不要手工编辑文件（P6.2 的教训，记录于 `bg-processes.md`）。

### 7.3 告警

| 事件 | 通道 |
|------|------|
| 额度阈值跨越（80%） | Webhook + SSE |
| throttle / deny 突增 | Webhook + SSE |
| 校正差额 > 20% | Webhook（tokenizer 漂移信号） |
| Agent 不可达 | 现有节点健康告警 |

---

## 8. 可观测性

从 ai-spoa 导出指标（拉取或推送到 haproxy-ui）：

| 指标 | 类型 | 用途 |
|------|------|------|
| `ai_requests_total{decision}` | counter | allow/deny/throttle 分布 |
| `ai_handler_duration_seconds` | histogram | 必须低于 5 ms |
| `ai_tokens_reserved_total` / `ai_tokens_reconciled_total` | counter | 估算准确度 |
| `ai_reconcile_delta` | histogram | tokenizer 漂移 |
| `ai_quota_remaining{scope}` | gauge | 额度消耗 |
| `ai_semantic_hits_total{kind}` | counter | PII / 注入命中率 |
| `ai_spoe_errors_total` | counter | 超时、畸形帧 |

HAProxy log-format 增补：

```haproxy
log-format "... ai_decision=%[var(txn.ai.decision)] ai_est=%[var(txn.ai.token_est)] ai_quota=%[var(txn.ai.quota_remaining)] ai_risk=%[var(txn.ai.risk_score)]"
```

---

## 9. 上线计划

| 阶段 | 交付物 | 完成标准 |
|------|--------|----------|
| **P11.0 Spike** | 最小 Rust SPOA：NOTIFY/ACK echo + 一个 `set-var` | dev 栈往返 P99 < 1 ms；HAProxy 3.3.17 配置校验通过 |
| **P11.1 额度 MVP** | 预占/校正、key_hash + model 维度、1m/1d 窗口 | 100 rps 合成负载下额度生效；校正差额已测量 |
| **P11.2 Tokenizer** | HF tokenizer.json 注册表、按模型 encode | 样本 prompt 估算误差 < 10%；大 body 回退可用 |
| **P11.3 同步语义** | 关键词/正则/PII 规则、风险评分、旁路 stub | 规则开启后 handler P99 < 5 ms |
| **P11.4 控制面** | haproxy-ui 表 + 额度/规则/用量页、配置生成 | 配置事务化生成；历史/diff 可用 |
| **P11.5 旁路 sidecar** | Python 分类器 + 结果缓存 | 抽样分类；缓存命中率已测量 |
| **P11.6 响应 DLP** | `ai-res` handler、SSE 限制说明 | 非流式泄漏被阻断；流式标注为尽力而为 |

**门禁规则**：P11.0 的延迟结果决定是否继续。若双 engine 合并 P99 无法满足期限，需重新评估合并 engine 或缩减同步层。

---

## 10. 风险与未决问题

| 风险 / 问题 | 影响 | 缓解 / 下一步 |
|-------------|------|---------------|
| HAProxy 3.3.17 上 `set-on-error` 语义 | 失败策略可能不如预期触发 | TODO：staging 测试中在请求中途杀掉 agent |
| Coraza + ai-spoa 合并延迟 | 负载下可能超过 5 ms | TODO：双 engine 基准测试；考虑单 agent |
| tokenizer 与 provider 分歧 | 预算护栏估算偏差 | 用 usage 校正；差额 > 20% 告警 |
| 多实例额度精度 | HA 配对可能超额 | v1 静态分片；明确记录限制 |
| 旁路缓存陈旧 | 旧分类评分用于新 prompt | 前缀哈希 + TTL；规则变更时失效 |
| AGPL 许可 | 仅在选用 `tokenizers-zig` 时相关（未选用） | Rust `tokenizers` 为 MIT/Apache |

---

## 关联文档

- [Coraza WAF 集成设计](waf-integration.zh.md) — 同一 frontend 的 engine 1
- [HAProxy 作为 LLM 网关](llm-gateway.md) — 原生边缘治理、token 用量归一化、能力矩阵（暂无中文版）
- [流式合规 TTFT 与 Zig 可行性](bestpractice/llm-streaming-guardrails-ttft-and-zig.md) — SSE 检查代理升级路径的调研依据
- [后台进程约定](bg-processes.zh.md) — 用于验证的脱离式 dev/mock 服务

---

## 参考

1. [HAProxy SPOE 规范 v1.2](https://github.com/haproxy/haproxy/blob/master/doc/SPOE.txt) — 多 engine、事件、`var-prefix`、`set-on-error`、buffer 限制。
2. [Create an HAProxy AI gateway](https://www.haproxy.com/blog/create-haproxy-ai-gateway-to-control-llm-costs-security-privacy) — HAProxy Technologies，2024-07-11。最终一致的 token 限流及其局限。
3. [haproxy-spoe-rs](https://blog.none.at/blog/2026/2026-04-12-haproxy-spoa-rs/) — Rust SPOA 库、pipelining、性能预算、`tokenizers` 选型理由（作者基准，未独立验证）。
4. 语言生态：[HAProxy Wiki SPOE](https://github-wiki-see.page/m/haproxy/wiki/wiki/SPOE%3A-Stream-Processing-Offloading-Engine)、[tokenizers-zig](https://github.com/SMC17/tokenizers-zig)。
5. [LLM Token Cost: How It Is Calculated and Attributed](https://signalcost.com/blog/llm-token-cost-attribution) — token 类别归一化，2026-09-24 快照。
6. [OpenRouter Usage Accounting](https://openrouter.ai/docs/cookbook/administration/usage-accounting) — provider usage 中的 cached / cache-write / reasoning 字段。

---

## 变更记录

| 日期 | 版本 | 说明 |
|------|------|------|
| 2026-12-18 | 0.1 | 初版：额度状态机、语义治理分层、SPOE 契约、上线计划 |

---

*尚未实施。所有 TODO 项必须在 P11.0 / P11.1 中解决后才能确认设计。*