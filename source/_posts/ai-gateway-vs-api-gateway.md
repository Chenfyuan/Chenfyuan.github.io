---
title: AI 网关与传统 API 网关：到底有什么区别
date: 2026-11-30 11:00:00
categories:
  - 大模型
tags:
  - AI 网关
  - API 网关
  - LiteLLM
  - Token
  - 面试
---

**一句话理解**：传统 API 网关管的是“这次请求能不能过、往哪走”；AI 网关还得看懂这次请求**消耗了多少 Token、花了多少钱、该交给哪家大模型、输出是否安全**，并且要能扛住长达数十秒的流式回答。

> 截止时点：2026-11。下文结论均来自各项目官方文档或技术规范，链接见文末；尚未成为事实的内容会明确标注。各厂商功能迭代很快，选型前请再核对官网当前页面。

<!-- more -->

## 本节重点

对求职的重要性：在 **LLM 应用工程 / AI 平台** 方向，这是「**必会 / 高频加分**」知识点。面试里经常被问：“你们调用大模型有没有统一入口？怎么控成本和限流？一家模型挂了怎么办？”

读完本课，你应能做到：

1. 用一句话讲清传统 API 网关和 AI 网关的分工，而不是把它们说成互相替代。
2. 从计费限流、协议适配、缓存、连接超时、安全、路由、可观测性这 7 个维度做对比。
3. 说出 AI 网关的 6 大核心能力，以及至少 3 个已核实过的真实产品。
4. 跑通文中的迷你网关示例，解释为什么精确缓存命中不扣 Token、主模型故障会切备用、预算不够会返回 429。

## 概念直觉

把流量想象成出城的货车。

**传统 API 网关**像高速公路的收费站加交通指挥：

- 先检查你是不是合法司机（鉴权、TLS 证书）。
- 再看这条路堵不堵、你这辆车今天是不是跑太多次（按请求次数限流，比如 QPS / RPM）。
- 然后按路牌把车送到对应出口（按路径、域名、Header 转发）。
- 它通常**不必打开货箱看里面装的是什么**。对它来说，一次查询订单和一次下载文件，都只是“一次 HTTP 请求”。

**AI 网关**更像一座**懂货物内容的智能调度中心**：

- 它不仅数车次，还要称货重：大模型是按 **Token** 计费的，两句看起来差不多的提问，费用可能差出几个数量级。
- 它要听得懂不同仓库的“方言”：OpenAI、Anthropic、Gemini、自家 vLLM，请求格式并不完全一样；对应用来说，最好只讲一种“普通话”（常见是 OpenAI 兼容接口）。
- 它要处理一种特殊的卸货方式：**流式输出**（SSE）。回答不是一次性卸完，而是一个字一个字往外流，连接可能维持几十秒。
- 它还要抽查货物安不安全：提示词里有没有注入攻击、有没有身份证号要脱敏、模型回答有没有违规内容。

所以，传统网关问的是“**这次请求过不过**”；AI 网关还要问“**这次调用贵不贵、稳不稳、安不安全、该交给谁**”。

```mermaid
flowchart TB
  Client[客户端 / 业务应用]
  subgraph North["外层：传统 API 网关（南北向入口）"]
    AG["TLS 终止 / WAF / 用户鉴权 / QPS 限流 / 路径路由"]
  end
  subgraph App["业务层"]
    Svc["应用服务 / Agent"]
  end
  subgraph South["内层：AI 网关（出向大模型流量）"]
    direction TB
    AIG["统一协议适配"]
    AIG --> Cache["精确缓存 / 语义缓存"]
    AIG --> Limit["TPM / RPM / 费用预算"]
    AIG --> Guard["护栏 / PII 脱敏"]
    AIG --> Route["模型路由与 Fallback"]
  end
  M1[模型提供商 A]
  M2[模型提供商 B]
  Local["自建推理集群"]
  Client --> AG --> Svc --> AIG
  Route --> M1
  Route --> M2
  Route --> Local
```

图里最重要的一点：**两者常常同时存在，分层互补，而不是二选一**。外层继续管“人访问你们系统”，内层再管“你们系统访问大模型”。

## 必要术语（人话解释）

| 术语 | 人话解释 |
|---|---|
| API 网关 | 位于客户端和后端服务之间的反向代理，负责管理、配置和路由请求。Kong 官方文档的定义是：an API gateway is a reverse proxy that lets you manage, configure, and route requests to your APIs。常见能力包括鉴权、TLS、限流、负载均衡、日志。 |
| AI 网关 | 面向大模型流量的网关。除了转发，还要处理 Token/费用、多模型协议适配、缓存、流式传输、模型路由与降级、提示词/输出护栏等。Higress 官方把它概括为“AI Native API Gateway”：本质仍是 API 网关，但把 AI 当成一等公民。 |
| Token | 模型处理文本的基本单位，也是主流云厂商计费的基本单位。英文单词往往一个词接近一个 Token，中文通常一个字可能对应一个甚至多个 Token，具体以各模型的分词器为准。 |
| RPM | Requests Per Minute，每分钟请求数。这是传统网关也熟悉的“按次数”限额。 |
| TPM | Tokens Per Minute，每分钟 Token 数。这是大模型场景更关键的限额，因为费用和上游配额都跟 Token 走。 |
| Token 级限流 | 不只限制“来了多少次请求”，还限制“这些请求一共消耗了多少 Token / 多少钱”。 |
| 语义缓存（Semantic Caching） | 不只对“完全相同的请求”复用结果，还会用向量相似度判断“意思很接近的提问”能否直接返回缓存答案。 |
| 模型路由与降级（Routing & Fallback） | 按成本、延迟、能力或负载选择模型；主模型超时、限流或故障时，自动改走备用模型或备用提供商。 |
| SSE（Server-Sent Events） | 一种让服务器持续向客户端推送事件的 HTTP 机制。OpenAI 官方文档写明：HTTP 流式输出（`stream=true`）走的就是 SSE。 |
| 安全护栏（Guardrails） | 在提示词进模型和回答出模型时做检查，例如拦截 Prompt 注入、对 PII（身份证、手机号等个人敏感信息）脱敏、过滤违规内容。 |
| TTFT | Time To First Token，从发出请求到收到**第一个非空输出 Token**的时间。NVIDIA NIM 基准文档把排队、预填充（prefill）和网络延迟都算进 TTFT。 |
| TPOT / ITL | Time Per Output Token，也叫 Inter-token Latency（ITL），指后续输出 Token 之间的平均间隔。NVIDIA 文档明确：ITL 又称 TPOT，且其计算通常**不把第一个 Token（TTFT）算进平均值**。 |
| 南北向 / 东西向 | 南北向一般指外部用户进入系统的流量；东西向指系统内部服务之间的流量。调用外部大模型，则是从你的系统“出去”的出向流量。 |

## 核心差异全景对比

下面这张表是“典型能力”对比，方便建立完整图景。具体到某一个开源项目或云产品，功能会有差别，后文会按官方文档逐个说明。

| 维度 | 传统 API 网关 | AI 网关 |
|---|---|---|
| 计费 / 限流 | 主要按请求次数：QPS、RPM，有时按带宽或并发连接 | 还要按 Token（TPM、输入/输出 Token）和**费用预算**（每天/每团队/每 API Key 最多花多少钱） |
| 协议与适配 | 多是 REST / gRPC **透传**，不改写业务语义 | 对应用暴露统一的 OpenAI 兼容接口，在网关里适配各家 LLM 的请求、响应和流式分片格式 |
| 缓存机制 | 按 URL、Header、查询参数做**精确匹配**缓存 | 精确缓存仍然有用；部分产品额外提供**向量语义缓存**，对“意思相近”的提示词复用答案 |
| 连接与超时 | 常见是短平快请求，超时往往几秒 | 需要稳住**长连接 SSE**：首 Token 可能要等数秒，整段回答可能持续几十秒，不能按普通 API 的短超时一刀切，也不能把流式响应缓冲成一次再返回 |
| 安全重点 | WAF、TLS、鉴权、防 SQL 注入 / XSS 等传统 Web 攻击 | 这些仍然需要；另外还要管 **Prompt 注入**、PII 脱敏、输入/输出内容安全。OWASP 将 Prompt Injection 列为 LLM 应用风险之首（LLM01） |
| 路由策略 | 按路径、域名、权重、轮询、灰度，在同一类上游之间做负载均衡和熔断 | 按模型能力、成本、延迟、地域路由；主提供商 429/5xx 时自动 Fallback 到另一家模型。还要考虑上下文窗口、是否支持工具调用/视觉等能力差异 |
| 可观测性 | 状态码、QPS、响应时间（RT / 延迟） | 在此之上增加：输入/输出 Token、费用归因（按团队/Key/模型）、TTFT、TPOT、缓存命中、Fallback 次数，以及 Prompt / Completion 的追踪（需注意日志里的敏感信息） |

一个关键直觉：**对传统网关几乎“等贵”的两次请求，对 AI 网关可能完全不等价。** 一句“你好”和一篇“请根据这 50 页材料写审计报告”，都是一次 HTTP POST，但 Token 和费用可能差出几百倍。

## 深入拆解 AI 网关的 6 大核心能力

### 1. Token 级限流与费用预算

传统限流问的是“每分钟几个请求”。大模型还要问“这些请求一共吃掉多少 Token、花掉多少钱”。

工程上有一个容易被忽略的痛点：**输出 Token 要等模型生成结束才知道准确值。** 所以许多网关只能：

- 请求前按提示词（再加一个预估的输出上限）做**准入检查**；
- 请求后再根据上游返回的 `usage` **记账、扣预算**。

这意味着硬限额可能被“刚好卡线”的请求轻微突破，属于实现上的常见折中，而不是实现者算错了。Envoy AI Gateway（现已更名为 Agent Router，见后文）的官方说明也指出：Token 使用量在响应完成后再计入，超限的后续请求会返回 429。LiteLLM 则为虚拟密钥、团队设置 TPM / RPM 和美元预算。

面试时可以补一句：只做 RPM 限流，挡不住“请求次数不多、但每次都塞了超长上下文”的费用爆炸。

### 2. 统一协议适配

应用最怕的是：今天接 OpenAI，明天接 Claude 或国产模型，就要改一遍 SDK、字段和错误码。

AI 网关的常见做法是：对内提供 **OpenAI 兼容的** `/v1/chat/completions`（以及部分产品还兼容 Anthropic 等格式），由网关负责：

- 改写请求体、Header 和鉴权方式；
- 把各家的流式分片再转回应用熟悉的格式；
- 统一错误码（例如把上游的额度用尽映射成可识别的 429）。

LiteLLM 官方文档的原话是：若客户端能用 OpenAI API，就能用网关，无需改客户端代码。这是面试里很好用的一句“产品级定义”。

### 3. 精确缓存与语义缓存

缓存是省钱和降延迟的第一杠杆。

- **精确缓存**：请求体（模型名、提示词、温度、`max_tokens` 等）完全一致才命中。实现简单、行为可预期。Cloudflare AI Gateway 官方文档写明：当前缓存只对**完全相同**的请求生效，缓存键包含提供商、路径、模型、鉴权头和完整请求体；并写了“计划在未来加入语义检索缓存”。
- **语义缓存**：先把提示词做成向量，用余弦相似度判断“这句话是不是和缓存里某句一个意思”。Portkey 官方文档的例子是：“Who is the US president?” 和 “Tell me who is the president of the US.” 可视为语义命中；同时也写明：模型、温度等参数仍需精确匹配，并且会先查精确缓存，未命中再做语义检索。Higress、Kong 也在官方文档中提供了语义缓存能力。

风险必须说清楚：**意思相近不等于答案可以复用。** “帮我取消订单”和“帮我查询取消规则”向量可能很近，但动作完全不同。相似度阈值、是否缓存个性化/时效性数据，都要业务把关。后文“常见误区”还会再强调这一点。

### 4. 模型路由与自动降级 Fallback

路由不再只是“`/orders` 到订单服务”，而是：

- 简单问题走便宜、低延迟的小模型；
- 需要长上下文、工具调用或视觉能力时走更强的模型；
- 某个提供商返回 429、503 或超时，按预先排好的名单切到备用模型。

LiteLLM 把 Fallback 分成三类，这一点很实用：普通错误（含限流）、上下文窗口超限、内容策略违规，可以走不同的备用模型。Portkey 则支持按状态码触发（例如只对 429、503 降级），并提醒：一次请求可能实际打到多个模型，延迟和价格也会变化。

工程痛点：

- **流式请求中途失败**不好补救。如果已经把半段回答推给用户，再换一个模型重说，用户会看到“话锋突然断掉或重来”。LiteLLM 文档提到，可在**首个分片到达前**把失败切走；一旦开始输出，处理会更棘手。
- 备用模型必须能力兼容。主模型支持视觉或函数调用，备用模型如果不支持，降级等于换了一种错误。

### 5. SSE 流式传输与超时策略

用户之所以觉得 ChatGPT“在打字”，就是因为流式输出：模型边生成，网关边转发。OpenAI 官方指南明确，HTTP 流式（`stream=true`）使用 **Server-Sent Events（SSE）**。

这对网关提出了和传统 REST 很不一样的要求：

- 必须**逐块转发**，不能把整个响应收齐再返回，否则 TTFT 会变成“整段生成时间”，体验直接崩掉。
- 空闲超时、读超时要比普通 API 更宽，但又不能宽到让故障请求一直占着连接。常见做法是：连接总时长放宽，同时单独监控 TTFT，首 Token 迟迟不来就熔断或降级。
- 传统反向代理如果开启了响应缓冲，可能把 SSE 的效果“吃掉”，这是联调时的高频坑。

OpenAI 还提醒过一个安全细节：流式输出会让内容审核更难，因为你在完整文本出来之前，只能看到片段。护栏如果只在“整段回答结束后”再检查，用户可能已经读到了不该读的内容。

### 6. 安全护栏：Prompt 注入、PII 与内容安全

传统 WAF 擅长识别 SQL 注入、XSS 这类有较明确模式的攻击。Prompt 注入则是用自然语言（甚至藏在网页、PDF、图片里的间接注入）改写模型行为。OWASP GenAI 项目将 **Prompt Injection** 列为 LLM 应用 Top 10 的 LLM01，并区分直接注入和间接注入。

AI 网关常见的护栏动作包括：

- 输入侧：检测越狱/注入、主题黑名单、PII 脱敏后再发给上游，避免身份证号、手机号离开你的边界；
- 输出侧：检查违规内容、防止系统提示词或内部数据被“套话”带出来；
- 记录审计日志，但日志本身也要脱敏。

Kong AI Gateway 官方用例里可以清楚看到这条产品线：Prompt Guard、Semantic Prompt Guard、Sanitizer（PII 脱敏）、Response Guard，以及对接云厂商的内容安全服务。Cloudflare 则提供 Guardrails 和 DLP。LiteLLM 文档也把内容过滤和 PII masking 列为网关能力。

护栏不是银弹。OWASP 自己也写了：由于生成式模型的特性，目前没有绝对防住 Prompt 注入的方法，只能降低影响。面试里这样讲，比空口说“我们加了护栏就安全了”更专业。

## 主流开源与云端方案速览

下面 5 个方案都已在本次写作中核对官方文档，只记录文档里写明的定位和能力，不编造市场份额或未核对的数字。功能以你查阅时的官网为准。

| 方案 | 定位（按官方文档） | 已核实的核心能力 |
|---|---|---|
| **LiteLLM Proxy** | 开源自建。给应用一个 OpenAI 兼容端点，对接官方所称的 100+ 家 LLM 提供商，也可纳管 MCP 工具和 A2A。另有 Python SDK，但多应用、要做虚拟密钥和统一记账时官方建议用网关。 | 虚拟密钥与访问控制；按 Key/团队/标签做花费跟踪和预算；负载均衡、Fallback、重试；护栏（内容过滤、PII masking）；对接 Langfuse、Datadog、OpenTelemetry、Prometheus 等日志指标。仓库：[BerriAI/litellm](https://github.com/BerriAI/litellm) |
| **Kong AI Gateway** | 建立在 Kong Gateway 之上的 AI 治理层，可走 Konnect 托管（含 Fully-hosted Dedicated Cloud Gateways），也可在自有环境跑数据面，并支持 on-prem。官方强调：如果只是把 LLM 的 API 挂到普通 Kong Gateway 后面，只能在 API 层面处理流量；AI Policies 才能“看懂提示词”。 | 跨提供商路由与负载均衡、流式传输；Token / 请求 / 延迟分析；语义缓存、Prompt 压缩；Prompt Guard / 语义护栏 / PII 脱敏 / 响应护栏；按 Token 或费用做高级限流。 |
| **Cloudflare AI Gateway** | 云托管。官方定位是观察和控制 AI 应用：分析、日志、缓存、限流、重试和模型 Fallback 等，强调改一行代码即可接入。 | 分析请求数、Token 和费用；**精确缓存**（官方写明语义检索缓存仍为计划中）；按时间窗口做请求限流，另有花费限额（Spend Limits）；模型别名、动态路由和 Fallback；Guardrails 与 DLP；密钥托管（BYOK）。 |
| **Agent Router**（原 **Envoy AI Gateway**） | 开源控制面，流量由 Envoy / Envoy Gateway 承载。官方 README 写明：2026 年该项目已更名为 Agent Router，成为 Agentic AI Foundation 项目；**CRD、CLI（`aigw`）、镜像和 Helm chart 名称保持不变**，原站点 `aigateway.envoyproxy.io` 会重定向到 [theagentrouter.ai](https://theagentrouter.ai)。 | OpenAI 兼容入口；提供商 Fallback；按团队/应用/模型做 Token 限额；凭证集中管理；MCP 工具路由；可观测性包含使用了哪个模型、Token 数、TTFT、Fallback 发生位置（官方写明遵循 OpenTelemetry GenAI 约定）。仓库现为 [theagentrouter/agent-router](https://github.com/theagentrouter/agent-router)，旧地址 `envoyproxy/ai-gateway` 会重定向。 |
| **Higress AI Gateway** | CNCF Sandbox 开源项目，基于 Istio 和 Envoy 的 AI 原生 API 网关；也可使用阿里云托管版。官方明确：它既能做 AI 网关，也能做 Kubernetes Ingress、微服务网关和安全防护网关（含 WAF）。 | 统一协议接入、多模型负载均衡与 Fallback、语义缓存、Token 级限流与配额、内容安全（如提示词注入检测、敏感内容识别）、可观测性，以及把 SSE 流式报文交给 Wasm 插件处理。仓库：[higress-group/higress](https://github.com/higress-group/higress) |

补充一个同样常见、且已核对官方文档的方案：**Portkey AI Gateway**。它同时提供云产品与开源网关（官方给出 `npx @portkey-ai/gateway`，仓库为 [Portkey-AI/gateway](https://github.com/Portkey-AI/gateway)）。已核实能力包括统一 API、精确缓存与语义缓存、跨提供商 Fallback、按请求或 Token 的速率限制、费用/Token 预算、重试与熔断、负载均衡。官方也注明：语义缓存在其云产品上需向量数据库，并仅在部分 Enterprise 方案中提供。

选型不必背产品名单，面试抓住三条就够：要不要自建、要不要语义缓存和 Token 预算、已有的入口网关（Kong / Envoy / 云厂商）能不能扩展而不是再架一套。

## 动手小实验：用 Python 写一个迷你 AI 网关

下面这个单文件示例**不需要 API Key**，只用 Python 3 标准库。它演示三件 AI 网关最典型的事：

1. **精确缓存**：相同提示词第二次直接返回，不再扣 Token。
2. **主备 Fallback**：主模型抛出模拟 503 时，自动改走备用模型。
3. **Token 桶限流**：预算不够时返回 429。这里用字符数近似 Token，真实系统必须用各模型自己的分词器。

把代码保存为 `mini_ai_gateway.py`，执行 `python3 mini_ai_gateway.py` 即可。

```python
# -*- coding: utf-8 -*-
"""迷你 AI 网关演示：Token 桶限流 + 主备模型自动降级 + 精确缓存。

无需 API Key，零外部依赖，可直接用 Python 3 运行：
    python3 mini_ai_gateway.py
"""
from __future__ import annotations

import hashlib
import time
from collections import OrderedDict
from dataclasses import dataclass
from typing import Optional


class FakeLLMError(RuntimeError):
    """模拟上游故障（例如 HTTP 503 / 429）。"""


class FakeLLM:
    def __init__(self, name: str, *, fail: bool = False) -> None:
        self.name = name
        self.fail = fail

    def complete(self, prompt: str) -> tuple[str, int, int]:
        if self.fail:
            raise FakeLLMError(f"{self.name} 暂时不可用（模拟 503）")
        text = f"[{self.name} 回答] 关于「{prompt}」：Token 是模型计费和限流的基本单位。"
        # 演示用：用字符数近似 Token。真实系统必须用各模型自己的 tokenizer。
        prompt_tokens = max(1, len(prompt))
        completion_tokens = max(1, len(text))
        return text, prompt_tokens, completion_tokens


class TokenBucket:
    def __init__(self, capacity: int, refill_per_sec: float) -> None:
        self.capacity = capacity
        self.tokens = float(capacity)
        self.refill_per_sec = refill_per_sec
        self.last = time.monotonic()

    def allow(self, n: int) -> bool:
        now = time.monotonic()
        self.tokens = min(
            self.capacity,
            self.tokens + (now - self.last) * self.refill_per_sec,
        )
        self.last = now
        if self.tokens >= n:
            self.tokens -= n
            return True
        return False

    @property
    def remaining(self) -> int:
        return int(self.tokens)


@dataclass
class GatewayResult:
    ok: bool
    status: int
    text: str
    model: Optional[str]
    prompt_tokens: int
    completion_tokens: int
    cached: bool
    fallback: bool
    error: Optional[str] = None

    @property
    def total_tokens(self) -> int:
        return self.prompt_tokens + self.completion_tokens


class MiniAIGateway:
    def __init__(
        self,
        primary: FakeLLM,
        backup: FakeLLM,
        *,
        token_budget: int,
        refill_per_sec: float = 0.0,
        cache_size: int = 32,
    ) -> None:
        self.primary = primary
        self.backup = backup
        self.bucket = TokenBucket(token_budget, refill_per_sec)
        self.cache: OrderedDict[str, GatewayResult] = OrderedDict()
        self.cache_size = cache_size

    @staticmethod
    def cache_key(prompt: str) -> str:
        # 精确缓存：提示词完全一致才命中。语义缓存需要向量相似度，本演示不做。
        return hashlib.sha256(prompt.encode("utf-8")).hexdigest()

    def chat(self, prompt: str) -> GatewayResult:
        key = self.cache_key(prompt)
        if key in self.cache:
            hit = self.cache[key]
            self.cache.move_to_end(key)
            return GatewayResult(
                ok=True,
                status=200,
                text=hit.text,
                model=hit.model,
                prompt_tokens=0,
                completion_tokens=0,
                cached=True,
                fallback=hit.fallback,
            )

        last_error = "所有上游都不可用"
        for i, model in enumerate((self.primary, self.backup)):
            try:
                text, prompt_tokens, completion_tokens = model.complete(prompt)
            except FakeLLMError as exc:
                last_error = str(exc)
                continue

            total = prompt_tokens + completion_tokens
            if not self.bucket.allow(total):
                return GatewayResult(
                    ok=False,
                    status=429,
                    text="",
                    model=None,
                    prompt_tokens=prompt_tokens,
                    completion_tokens=completion_tokens,
                    cached=False,
                    fallback=i > 0,
                    error=f"Token 预算不足：本次需要 {total}，剩余 {self.bucket.remaining}",
                )

            result = GatewayResult(
                ok=True,
                status=200,
                text=text,
                model=model.name,
                prompt_tokens=prompt_tokens,
                completion_tokens=completion_tokens,
                cached=False,
                fallback=i > 0,
            )
            self.cache[key] = result
            if len(self.cache) > self.cache_size:
                self.cache.popitem(last=False)
            return result

        return GatewayResult(
            ok=False,
            status=503,
            text="",
            model=None,
            prompt_tokens=0,
            completion_tokens=0,
            cached=False,
            fallback=True,
            error=last_error,
        )


def show(title: str, result: GatewayResult, budget_left: int) -> None:
    print(f"\n--- {title} ---")
    if result.ok:
        src = "缓存命中" if result.cached else ("备用模型" if result.fallback else "主模型")
        print(f"状态: {result.status}  来源: {src}  模型: {result.model}")
        print(
            f"用量: prompt={result.prompt_tokens}  "
            f"completion={result.completion_tokens}  "
            f"total={result.total_tokens}  预算剩余={budget_left}"
        )
        print(f"回复: {result.text}")
    else:
        print(f"状态: {result.status}  错误: {result.error}  预算剩余={budget_left}")


def main() -> None:
    print("迷你 AI 网关演示（无需 API Key）")
    print("能力：精确缓存 + 主备 Fallback + Token 桶限流")
    print("说明：演示用字符数近似 Token；演示期间预算不自动补充，便于观察超限。")

    print("\n========== 场景 1：精确缓存 ==========")
    gw = MiniAIGateway(
        FakeLLM("primary-llm"),
        FakeLLM("backup-llm"),
        token_budget=400,
        refill_per_sec=0.0,
    )
    q = "什么是 Token？"
    show("第一次请求（缓存未命中，走主模型）", gw.chat(q), gw.bucket.remaining)
    show("第二次相同请求（应命中缓存，不再扣 Token）", gw.chat(q), gw.bucket.remaining)
    show("措辞略有不同（精确缓存不应命中）", gw.chat("什么是token？"), gw.bucket.remaining)

    print("\n========== 场景 2：主模型故障，自动 Fallback ==========")
    gw2 = MiniAIGateway(
        FakeLLM("primary-llm", fail=True),
        FakeLLM("backup-llm"),
        token_budget=400,
        refill_per_sec=0.0,
    )
    show("主模型返回 503，应自动改走备用模型", gw2.chat("解释一下模型降级"), gw2.bucket.remaining)

    print("\n========== 场景 3：主备都故障 ==========")
    gw3 = MiniAIGateway(
        FakeLLM("primary-llm", fail=True),
        FakeLLM("backup-llm", fail=True),
        token_budget=400,
        refill_per_sec=0.0,
    )
    show("两个上游都失败，应返回 503", gw3.chat("还在吗"), gw3.bucket.remaining)

    print("\n========== 场景 4：Token 预算耗尽（429） ==========")
    gw4 = MiniAIGateway(
        FakeLLM("primary-llm"),
        FakeLLM("backup-llm"),
        token_budget=80,
        refill_per_sec=0.0,
    )
    for i, prompt in enumerate(
        ["短问", "再问一次稍长一点的问题", "第三次请求应该会超预算"], start=1
    ):
        show(f"第 {i} 次请求：{prompt}", gw4.chat(prompt), gw4.bucket.remaining)


if __name__ == "__main__":
    main()
```

我在 Python 3.13 下实际运行的输出如下（已核对，和上面脚本一致）：

```text
迷你 AI 网关演示（无需 API Key）
能力：精确缓存 + 主备 Fallback + Token 桶限流
说明：演示用字符数近似 Token；演示期间预算不自动补充，便于观察超限。

========== 场景 1：精确缓存 ==========

--- 第一次请求（缓存未命中，走主模型） ---
状态: 200  来源: 主模型  模型: primary-llm
用量: prompt=10  completion=52  total=62  预算剩余=338
回复: [primary-llm 回答] 关于「什么是 Token？」：Token 是模型计费和限流的基本单位。

--- 第二次相同请求（应命中缓存，不再扣 Token） ---
状态: 200  来源: 缓存命中  模型: primary-llm
用量: prompt=0  completion=0  total=0  预算剩余=338
回复: [primary-llm 回答] 关于「什么是 Token？」：Token 是模型计费和限流的基本单位。

--- 措辞略有不同（精确缓存不应命中） ---
状态: 200  来源: 主模型  模型: primary-llm
用量: prompt=9  completion=51  total=60  预算剩余=278
回复: [primary-llm 回答] 关于「什么是token？」：Token 是模型计费和限流的基本单位。

========== 场景 2：主模型故障，自动 Fallback ==========

--- 主模型返回 503，应自动改走备用模型 ---
状态: 200  来源: 备用模型  模型: backup-llm
用量: prompt=8  completion=49  total=57  预算剩余=343
回复: [backup-llm 回答] 关于「解释一下模型降级」：Token 是模型计费和限流的基本单位。

========== 场景 3：主备都故障 ==========

--- 两个上游都失败，应返回 503 ---
状态: 503  错误: backup-llm 暂时不可用（模拟 503）  预算剩余=400

========== 场景 4：Token 预算耗尽（429） ==========

--- 第 1 次请求：短问 ---
状态: 200  来源: 主模型  模型: primary-llm
用量: prompt=2  completion=44  total=46  预算剩余=34
回复: [primary-llm 回答] 关于「短问」：Token 是模型计费和限流的基本单位。

--- 第 2 次请求：再问一次稍长一点的问题 ---
状态: 429  错误: Token 预算不足：本次需要 64，剩余 34  预算剩余=34

--- 第 3 次请求：第三次请求应该会超预算 ---
状态: 429  错误: Token 预算不足：本次需要 64，剩余 34  预算剩余=34
```

**读懂它：**

1. 场景 1：第二次完全相同的请求命中缓存，`total=0`，预算从 338 不再下降。把 “Token” 改成 “token” 后变成另一次未命中，说明这是**精确缓存**，不是语义缓存。
2. 场景 2：主模型被设置成必失败，网关没有把 503 直接甩给调用方，而是自动改走 `backup-llm`。
3. 场景 3：主备都挂了，才把 503 返回，避免“假成功”。
4. 场景 4：预算只有 80。第一次用掉 46，剩下 34；第二次需要 64，于是返回 429，且**预算不会被透支成负数**。注意：本演示是在本地模型已经“生成完”之后才检查预算，这是为了代码简单；生产里通常会先做预估准入，再在事后精确记账。

Token 桶本身还支持按时间补充额度（`refill_per_sec`）。演示里把它设为 0，只是为了让超限稳定可复现。

## 架构选型：有了 AI 网关，还要传统 API 网关吗？

要。**它们不是替代关系，而是分层互补。**

一个在生产里很常见、也很好讲的画法是：

1. **外层入口继续用传统 API 网关**（或 Ingress / Kubernetes Gateway API 实现）：终止 TLS、做 WAF、对终端用户做登录鉴权、按 URL 把流量分到订单、支付、AI 助手等不同服务，并做面向“人访问系统”的 QPS 限流。
2. **内层调用大模型时再经过 AI 网关**：统一协议、Token / 费用预算、多模型容灾、语义或精确缓存、护栏和 Token 级可观测性。这里管的是“系统访问模型”的出向流量。

理由也很具体：

- 传统网关已经擅长南北向安全与流量治理，没必要让 AI 网关重复做一遍全部 WAF / 证书 / 用户体系。
- 传统网关默认按请求计数、按短请求超时，直接拿来扛 SSE 和 Token 预算，会留下明显盲区。
- 即便某个产品（例如 Higress）能同时承担“普通 API 网关 + AI 网关”，那也是**同一套软件打开了两类能力**，在概念上这两层职责仍然值得分开设计。Higress 官方就写过：AI 网关的本质仍是 API 网关，只是把 AI 当成一等公民。
- Agent Router（原 Envoy AI Gateway）的官方 README 也采用两层网关的讨论方式：一层做集中入口、认证和全局限流，另一层再对自建推理集群做更细的模型访问控制。

面试里可以记这句口诀：**外层管“谁能进门”，内层管“出门找哪个模型、花多少 Token”。**

## 常见误区

- ❌ **“AI 网关只是给 OpenAI 加了个反向代理。”** → 只做反向代理，解决不了 Token 预算、多厂商协议差异、语义缓存、护栏和按模型降级。Kong 官方 FAQ 也专门区分了“把 LLM API 挂到普通网关后面”和“用能理解提示词的 AI Policies”。
- ❌ **“语义缓存一定能省钱，而且没有风险。”** → 它能提高命中率，但也可能把“意思相近、决策不同”的问题答串。个性化、强时效、涉及写操作的请求，默认不该进语义缓存。另外，不是所有名叫 AI 网关的产品都已经提供语义缓存：Cloudflare 官方仍写着当前只缓存完全相同的请求。
- ❌ **“有了 AI 网关，就不需要传统 API 网关了。”** → 用户入口的 TLS、WAF、登录态和南北向限流，仍然是传统网关的主场。正确做法是分层，而不是替换。
- ❌ **“限流只要限制每分钟请求数就够了。”** → 大模型的成本和上游配额按 Token 走。请求很少但上下文极长，照样能把预算打爆。只做 RPM，等于只用收费站数车，却从不称货重。

## 面试口径

**30 秒版**：传统 API 网关是反向代理，主要管鉴权、TLS、按请求次数限流和按路径转发，通常不理解请求体里的业务内容。AI 网关面向大模型流量，还要管 Token 和费用预算、把各家模型统一成 OpenAI 兼容接口、做精确或语义缓存、扛住 SSE 流式长连接、按成本和可用性做模型路由与 Fallback，并对 Prompt 注入、PII 和输出内容做护栏。两者是分层互补：外层传统网关管南北向入口，内层 AI 网关管出向大模型的流量。

**2 分钟版**：先用“收费站数车次，调度中心还要称货重”的类比开场，再按 7 个维度展开：限流从 QPS/RPM 扩展到 TPM 和美元预算；协议从透传变成统一适配；缓存从精确匹配扩展到向量语义匹配（并主动说清楚误伤风险）；连接从短请求变成 SSE，超时和缓冲策略都要改；安全从 WAF/SQL 注入扩展到 OWASP LLM01 的 Prompt 注入；路由从路径/权重变成按模型能力与成本降级；观测从状态码和 RT 扩展到 Token、费用、TTFT/TPOT。接着举 1～2 个真实方案，例如 LiteLLM 适合开源自建统一入口，Kong / Higress / Envoy 系适合已经有网关体系的平台团队，Cloudflare / Portkey 适合托管接入。最后补一个工程细节：输出 Token 往往事后才准确，所以限流是“预估准入 + 事后记账”；以及流式一旦开始吐词，中途 Fallback 会很棘手。

## 本课验收题

1. 为什么对传统 API 网关“几乎等贵”的两次请求，对 AI 网关可能差出几个数量级？
2. 精确缓存和语义缓存的差别是什么？什么情况下不该用语义缓存？
3. 为什么说“有了 AI 网关就不需要传统网关”是误区？
4. TTFT 和 TPOT（ITL）分别衡量什么？为什么流式场景不能只用“整段响应时间”？
5. 文中示例为什么第二次相同请求不再扣 Token，而把 “Token” 改成 “token” 后又扣了？场景 4 为什么第二次会 429？

<details>
<summary>参考答案要点</summary>

1. 传统网关主要按请求次数看待流量；大模型按 Token 计费和限流。提示词长短、是否携带长上下文，会让两次看起来都是一次 POST 的调用，费用和耗时完全不同。
2. 精确缓存要求请求（至少是作为缓存键的那些字段）完全一致；语义缓存用向量相似度匹配“意思相近”的提示词。涉及写操作、个性化、强时效，或“相近但不等于可复用”的决策类问题，不应默认走语义缓存。
3. 传统网关仍负责南北向的 TLS、WAF、用户鉴权和入口限流；AI 网关负责出向大模型的 Token、多模型容灾和护栏。二者分层互补，不是替代。
4. TTFT 是发请求到收到第一个非空 Token 的时间，影响“多久开始出字”；TPOT/ITL 是后续 Token 的平均间隔，影响“出字是否顺滑”。如果只看整段时间，会掩盖“很久才开始说”或“首字很快但后面卡顿”这两种不同问题；网关也不能把 SSE 缓冲成一次再返回。
5. 第二次请求与第一次的提示词完全相同，命中精确缓存，所以 `total=0`、预算不变；改了大小写后缓存键变了，只能重新调用模型并扣费。场景 4 的预算是 80，第一次用掉 46，剩余 34，第二次需要 64，Token 桶拒绝放行，返回 429。

</details>

## 一句话总结、掌握标准、作业、下一课预告

- **一句话总结**：传统 API 网关管“请求过不过、往哪走”；AI 网关还要管 Token、费用、多模型方言、流式输出和内容安全。二者分层互补。
- **掌握标准**：能画出“外层传统网关 + 内层 AI 网关”的图，能按 7 个维度对比，能解释 TPM、语义缓存、Fallback、TTFT，并能读懂示例里的 200 / 429 / 503。
- **作业**：把示例里的 `refill_per_sec` 从 `0.0` 改成一个正数（例如每秒补充 20 个 Token），再调整请求间隔，观察原来会 429 的请求是否在等待后通过，并用自己的话解释 Token 桶和“固定窗口限流”的差别。
- **下一课预告**：Prompt 注入与安全护栏——直接/间接注入、PII 脱敏，以及流式输出下内容安全该怎么做。

## 参考资料

- Kong, *Kong Gateway*（传统 API 网关定义与能力）. [developer.konghq.com/gateway](https://developer.konghq.com/gateway/)
- Kong, *AI Gateway*（AI Policies、语义缓存、护栏、跨提供商路由）. [developer.konghq.com/ai-gateway](https://developer.konghq.com/ai-gateway/)
- LiteLLM, *LiteLLM AI Gateway*. [docs.litellm.ai/docs/simple_proxy](https://docs.litellm.ai/docs/simple_proxy)
- LiteLLM, *Fallbacks (Provider Failover)*. [docs.litellm.ai/docs/proxy/reliability](https://docs.litellm.ai/docs/proxy/reliability)
- LiteLLM, *Budgets, Rate Limits*. [docs.litellm.ai/docs/proxy/users](https://docs.litellm.ai/docs/proxy/users)
- LiteLLM 源码仓库. [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm)
- Cloudflare, *AI Gateway Overview*. [developers.cloudflare.com/ai-gateway](https://developers.cloudflare.com/ai-gateway/)
- Cloudflare, *AI Gateway Features*. [developers.cloudflare.com/ai-gateway/features](https://developers.cloudflare.com/ai-gateway/features/)
- Cloudflare, *Caching*（当前为精确匹配，语义检索缓存为计划中）. [developers.cloudflare.com/ai-gateway/features/caching](https://developers.cloudflare.com/ai-gateway/features/caching/)
- Agent Router（原 Envoy AI Gateway）官方站点与文档. [theagentrouter.ai](https://theagentrouter.ai) · [theagentrouter.ai/docs](https://theagentrouter.ai/docs/)
- Agent Router 源码仓库（`envoyproxy/ai-gateway` 会重定向至此）. [github.com/theagentrouter/agent-router](https://github.com/theagentrouter/agent-router)
- Envoy Gateway, *GenAI Traffic Management* 说明. [gateway.envoyproxy.io](https://gateway.envoyproxy.io/)
- Higress, *What Is Higress?*（CNCF Sandbox、AI Native API Gateway 定义）. [higress.ai/en/docs/latest/overview/what-is-higress](https://higress.ai/en/docs/latest/overview/what-is-higress/)
- Higress, *AI Gateway* 产品说明. [higress.ai/en/ai-gateway](https://higress.ai/en/ai-gateway/)
- Higress, *Semantic Caching*. [higress.ai/en/docs/ai/scene-guide/semantic-cache](https://higress.ai/en/docs/ai/scene-guide/semantic-cache/)
- Higress, *AI Token Rate Limiting*. [higress.ai/en/docs/latest/plugins/ai/api-consumer/ai-token-ratelimit](https://higress.ai/en/docs/latest/plugins/ai/api-consumer/ai-token-ratelimit/)
- Higress 源码仓库. [github.com/higress-group/higress](https://github.com/higress-group/higress)
- Portkey, *AI Gateway*. [portkey.ai/docs/product/ai-gateway](https://portkey.ai/docs/product/ai-gateway)
- Portkey, *Cache (Simple & Semantic)*. [portkey.ai/docs/product/ai-gateway/cache-simple-and-semantic](https://portkey.ai/docs/product/ai-gateway/cache-simple-and-semantic)
- Portkey, *Fallbacks*. [portkey.ai/docs/product/ai-gateway/fallbacks](https://portkey.ai/docs/product/ai-gateway/fallbacks)
- Portkey 开源网关仓库. [github.com/Portkey-AI/gateway](https://github.com/Portkey-AI/gateway)
- OpenAI, *Streaming API responses*（明确 HTTP 流式使用 SSE）. [developers.openai.com/api/docs/guides/streaming-responses](https://developers.openai.com/api/docs/guides/streaming-responses)
- MDN, *Server-sent events*. [developer.mozilla.org/en-US/docs/Web/API/Server-sent_events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- NVIDIA, *NIM Benchmarking: Metrics*（TTFT、ITL/TPOT 定义）. [docs.nvidia.com/nim/benchmarking/llm/metrics](https://docs.nvidia.com/nim/benchmarking/llm/metrics)
- OWASP GenAI, *LLM01: Prompt Injection*. [genai.owasp.org/llmrisk/llm01-prompt-injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
