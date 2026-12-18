# LLM 流式合规治理的 TTFT 工程与 Zig 实现可行性

> 核心问题：合规强要求场景要求"先查后发"，必然推高首 token 延迟（TTFT）；业界用什么工程手法把代价压下来？如果自研 SSE 检查代理，Zig 0.17 的异步 I/O 是否已经可用？
>
> **一句话结论**：业界靠"检查与生成并行 + 句级缓冲 + 级联筛选"把合规检查的 TTFT 代价从数百毫秒压到几十毫秒；Zig 0.17 的 `std.Io` 接口已稳定，但原生 `Evented` 后端在 0.17.1 仍编译失败，生产需依赖第三方 `zio`。

**状态**：技术调研文档，面向 `docs/ai-gateway-spoa-design.md` 中"SSE 检查代理"的后续决策。信息截至 2026-12。

**依据等级**：**官方文档**（厂商文档/论文/标准草案，附链接）、**实测**（作者基准，注明未独立验证）、**推断**（基于事实的设计结论）、**TODO**（实施前验证）。

---

## 一、问题定义：合规与 TTFT 的冲突

流式响应下，内容安全面临两难：

- 等完整回答生成再检查 → 违规内容已到达客户端，无法撤回
- 每个 token 先检查再放行 → 检查延迟叠加到每个 chunk，TTFT 和 ITL 都恶化

IETF 基准草案把流式检查分三类并给出测量口径：

| 模式 | 特征 | 对 TTFT 的影响 |
|------|------|---------------|
| Buffered（全缓冲） | 收完整输出再分析 | 深度分析，但客户端 TTFT 最大 |
| Streaming（逐 token） | 每 token 检查 | 不增加 TTFT，但增加 ITL 和抖动 |
| **Hybrid** | 先缓冲前 N token 建上下文，之后流式 + 抽查，遇可疑升级为全缓冲 | 最常见折中 |

出处：[IETF draft-gaikwad-llm-benchmarking-profiles-01](https://datatracker.ietf.org/doc/html/draft-gaikwad-llm-benchmarking-profiles-01)（官方草案）。草案明确：客户端观测 TTFT = 引擎生成 TTFT + 出站检查延迟，两者须分开测量。

---

## 二、业界降低合规 TTFT 的三种手法

### 2.1 异步等待缓冲：把检查藏进生成时间

SentGuard（论文，2026-06）的做法：轻量缓冲把 token 按**句子边界**分组，在 LLM 生成下一个句子时**并行**检查当前已缓冲的句子，只放行已验证的 chunk。

实测数据（论文作者，未独立验证）：

| 策略 | 额外延迟 |
|------|----------|
| 事后检查（post-hoc） | 固定 36 ms，但生成完才有结论 |
| 阻塞式句级检查 | 16 次串行检查 = **576 ms** |
| **异步等待缓冲** | **36 ms**（20–160 tokens/s 下检查完全被生成时间覆盖） |

效果：90.5% 的不安全内容在两句内被检测到，流式误报率 7.41%。320 tokens/s 时异步方案升至 102.5 ms，仍比阻塞式低 5.6 倍。

出处：[SentGuard 论文](https://arxiv.org/html/2606.02041)。

### 2.2 参数调优：NeMo 的三个旋钮

NVIDIA NeMo Guardrails 提供 `chunk_size` / `context_size` / `stream_first` 三个参数（官方文档）：

| 参数 | 低 TTFT 配置 | 高合规配置 | 含义 |
|------|-------------|-----------|------|
| `chunk_size` | 50 | 200 | 缓冲多少 token 才检查一次；越小首 token 越早，但上下文越短 |
| `context_size` | 20 | 50 | 滑动窗口，解决跨 chunk 违规（如 PII 被拆散） |
| `stream_first` | `true` | `false` | false 保证用户看不到违规内容，代价是每 chunk 增加检查延迟 |

NeMo 官方低延迟配置：`chunk_size: 50, context_size: 20, stream_first: true`。

NeMo 的实测（GPT-4o，20 请求）：流式 TTFT 均值 0.5475 s，非流式 3.6834 s，流式快 85.14%。

出处：[NeMo Output Rail Streaming 配置](https://docs.nvidia.com/nemo/guardrails/configure-guardrails/yaml-schema/streaming/output-rail-streaming)、[NeMo Microservices 文档](https://archive.docs.nvidia.com/nemo/microservices/25.4.0/guardrails/streaming-output.html)。

需要提醒的边界：NeMo 自己也承认 "Context lets a later check consider already approved text. **It cannot retract that text**"——已放行内容无法撤回。

### 2.3 级联筛选：廉价探针 + 重量模型

Hidden-State Probe（论文，2026-06）：复用生成模型自身的 hidden state 做一级探针，只在其判定可疑时才调用完整 guard 模型。

实测对比（1000 条 BeaverTails，8B 生成器）：

| 方法 | F1 | 额外 VRAM | 尾部 P50/P95/P99 |
|------|-----|-----------|------------------|
| Hidden-state probe | 0.795 | 8 MB | **0.1 / 0.1 / 0.1 ms** |
| Post-hoc 8B guard | 0.855 | 15.5 GB | 448 / 551 / 602 ms |
| Streaming 8B guard | 0.846 | 14.2 GB | 39 / 43 / 54 ms |

探针用有界的准确率差距（F1 0.795 vs 0.85）换两个数量级的算力与近零延迟。每 2 个 token 探一次（`pi=2`）是默认推荐：`pi≥10` 会因漏掉短违规片段导致召回崩塌。

出处：[Hidden-State Probe 论文](https://arxiv.org/pdf/2606.10487)。

### 2.4 三种手法的组合

| 场景 | 推荐组合 | TTFT 代价 |
|------|----------|-----------|
| 普通流量 | 旁路审计 / `stream_first:true` | 0 |
| 敏感但量大 | 句级缓冲 + 异步并行检查 + 正则探针 | ~36 ms（被生成覆盖） |
| 强合规（金融/医疗） | `chunk_size:50` + `stream_first:false` + 级联探针 | 50–100 ms 可控 |

**推断**：合规与低 TTFT 不是非此即彼——并行化和级联筛选让"用户看不到违规内容"与"TTFT 不明显增加"可以同时成立。

---

## 三、Zig 实现 SSE 检查代理的可行性

### 3.1 为什么这次 Zig 是合理选项

与之前的结论区分：

| 场景 | Zig 适合度 | 原因 |
|------|-----------|------|
| SPOE Agent | ❌ | 无 SPOE 库，协议栈需从零实现 |
| HAProxy 原生 filter | ❌ | 需 fork + 重编译 HAProxy |
| **独立 SSE 检查代理** | ✅ | 普通网络服务，无上述障碍 |

SentGuard 的核心工作（句级缓冲、逐帧解析、异步并行检查、级联筛选）恰好是 Zig 的强项：无 GC、延迟可控、内存精确管理。

### 3.2 生态现状（截至 2026-12）

| 组件 | 项目 | 状态 |
|------|------|------|
| HTTP/1.1 + HTTP/2 服务端/客户端 | [httpz.zig](https://github.com/allain/httpz.zig) | 支持 SSE、chunked、keep-alive、TLS（OpenSSL） |
| Pingora 式反代框架 | [zigora](https://github.com/Jeevananthan-23/zigora) v0.1.1 | Cloudflare Pingora 的 Zig 移植，基于 `std.Io` |
| 反代基准实现 | [reverse-proxy](https://github.com/AakrishtSP/reverse-proxy) | 含 chunked 流式帧扫描器，io_uring×8 loops ~527k req/s |
| 异步运行时 | [zio](https://github.com/lalinsky/zio) 0.20.0 | 完整 `std.Io` 实现，要求 Zig 0.17 |

Zig 0.16 的 HTTP server 用约 50 行标准库代码达到与 Caddy 相当的吞吐（~448k vs ~443k req/s 的 toy benchmark），出处：[Writing a HTTP/1.1 Server in Zig 0.16](https://doprz.dev/blog/posts/zig-http-server/)。该作者也明确提醒：这是静态响应的有利场景，真实场景（TLS、动态路由）Caddy 会领先。

### 3.3 实现映射

```
Zig SSE 检查代理
├─ httpz / std.http.Server ── 接收客户端请求 + 连接上游 LLM
├─ 流式帧扫描器            ── parse-sse-chunk 等价物（参考 reverse-proxy 的 framing scanner）
├─ 句子边界缓冲            ── 按句号/换行分组 token（SentGuard）
├─ 异步检查任务            ── std.Io.Group.concurrent，与上游生成并行
├─ 级联筛选                ── 本地正则/PII 探针 → 命中才调用外部 guard 服务
└─ 释放控制                ── 通过后才写回客户端；违规时发 JSON error 并终止
```

### 3.4 三个约束

1. **tokenizer**：纯 Zig 有 [tokenizers-zig](https://github.com/SMC17/tokenizers-zig)（BPE/WordPiece/Unigram），但 pre-1.0 + **AGPL-3.0**，商用闭源需避开。本设计不做实时 token 计数（靠 provider usage），可不使用它。
2. **ML 语义判定**：Zig 生态弱。重量级 guard 应外部服务化（Python/ONNX Runtime 容器），Zig 只做本地轻量筛选 + 并行调度。
3. **async 运行时成熟度**：见下一节。

---

## 四、Zig 0.17 异步 I/O 的真实状态

### 4.1 `std.Io` 与两种实现

Zig 0.16 引入 `std.Io` 作为 I/O 与并发的**抽象接口**，应用层写 `io.read()` / `io.sleep()`，不关心底层调度。两个官方实现：

| | `std.Io.Threaded` | `std.Io.Evented` |
|---|---|---|
| 模型 | 每任务一个 OS 线程 | 少量线程 + 事件循环 + 非阻塞 I/O |
| 底层 | 线程池 | Linux io_uring、BSD kqueue、macOS GCD、Windows IOCP |
| 1 万并发任务 | ~20 秒，5 万撞 `ulimit -u` | ~10 秒（真正并发） |
| 状态 | 稳定可用 | **experimental，0.17.1 编译失败** |

出处：[Zig Devlog 2026-02](https://zig.divio.city/devlog/2026/)、[async I/O 实测](https://lalinsky.com/2026/05/11/async-io-in-zig-016-today.html)。

### 4.2 Evented 是什么

`std.Io.Evented` 是事件驱动 I/O 实现：把 socket 注册到内核（io_uring / epoll / kqueue），哪个连接有数据就处理哪个，一个线程可服务几万连接。这是 nginx、Envoy、tokio 的共同模型。

应用层代码在两种实现间完全一致，只改初始化：

```zig
// Threaded
var threaded: std.Io.Threaded = .init(gpa, .{...});
const io = threaded.io();

// Evented
var evented: std.Io.Evented = undefined;
try evented.init(gpa, .{...});
const io = evented.io();

// 业务代码不变
try std.Io.File.stdout().writeStreamingAll(io, "Hello\n");
```

### 4.3 0.17.1 的阻塞问题

0.17.1 上 `Evented` 的 io_uring 后端引用了 `Io.Operation.net_accept`，而 `Io.Operation` 中已无该成员：

```zig
var io_instance: std.Io.Evented = undefined;
try io_instance.init(std.testing.allocator, .{});
// error: enum 'Io.Operation' has no member named 'net_accept'
```

出处：[Ziggit 0.17.1 讨论](https://ziggit.dev/t/zig-0-17-1-released/18197)。Andrew Kelley 的说法是 "we almost had it but ripped it out"，社区早已知悉它是 work-in-progress。

### 4.4 现实可用的三条路

| 方案 | 状态 | 适用场景 |
|------|------|----------|
| `std.Io.Threaded` | 官方可用，每连接一线程 | 低并发、开发期 |
| **zio 0.20.0** | 完整 `std.Io` 实现（io_uring/epoll/kqueue/IOCP），Linux 自动 io_uring→epoll 回退、work-stealing、零拷贝 sendfile | **生产可用** |
| 自研 Evented 后端 | 需追主干修复 | 不建议 |

zio 0.20.0 于 2026-11-11 发布，要求 Zig 0.17（breaking release）。出处：[zio changelog](https://lalinsky.github.io/zio/changelog/)。

`httpz.zig` 等库基于 `std.Io`，换 zio 的 `io()` 即可——作者原话 "just pass zio's io and it will work the same way"。

### 4.5 调整后的技术栈

```
Zig 0.17 + zio 0.20.0 (async I/O)
  └─ httpz.zig (HTTP/1.1 + SSE + TLS)
       └─ 句子缓冲 + std.Io.Group 并行检查
            └─ 本地正则/PII 筛选 → 外部 guard 服务（重量级）
```

**风险（推断）**：zio 0.20.0 刚发布，与 0.17 的兼容仍在磨合；官方 Evented broken 意味着 zig 的 async 未达"开箱即用"。若团队无 Zig 强偏好，tokio 生态更稳；若有 Zig 能力且追求极致性能，zio + httpz 是当前最优组合，但须先做最小 spike 验证 `std.Io.Group.concurrent` + SSE 流式转发的稳定性。

---

## 五、结论

1. **合规 TTFT 有成熟工程解**：并行化（SentGuard 576ms→36ms）、句级缓冲、级联筛选（探针 0.1ms vs guard 448ms）。三者组合可同时满足"用户看不到违规内容"和"TTFT 可控"。
2. **Zig 可实现 SSE 检查代理**：独立服务场景下无 SPOE / HAProxy fork 障碍，生态（httpz、zigora、reverse-proxy）够用。
3. **但 async 有硬伤**：必须用 zio 0.20.0 兜底，官方 `std.Io.Evented` 在 0.17.1 编译失败。
4. **定位**：该代理是 `docs/ai-gateway-spoa-design.md` 中"尽力而为响应 DLP"的升级路径——只在合规强要求场景启用，普通流量继续走旁路审计。

---

## 关联文档

- [基于 SPOE 的 AI 网关：额度与语义治理设计](../ai-gateway-spoa-design.zh.md) — 主设计，本文是其流式合规部分的补充调研
- [HAProxy 作为 LLM 网关](../llm-gateway.md) — 原生边缘治理、token 用量归一化
- [Coraza WAF 与 HAProxy 集成](../waf-integration.zh.md) — 引擎 1 的规则型 WAF
- [HAProxy 扩展与 WAF 技术调研](haproxy-extension-and-waf-research.md) — 同目录的 Zig 扩展 HAProxy 调研

---

## TODO（实施前验证）

- [ ] 最小 spike：`std.Io.Group.concurrent` + SSE 逐帧转发的稳定性（zio 0.20.0 + Zig 0.17）
- [ ] 句级缓冲在不同 provider SSE 格式（OpenAI / Anthropic / Responses / Gemini）上的边界正确性
- [ ] 级联探针的 F1 阈值按自有流量校准
- [ ] zio 0.20.0 在生产负载下的连接数与内存上限
- [ ] 合规路径的 TTFT 基线测量（区分引擎 TTFT 与客户端观测 TTFT）
