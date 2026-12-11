在实际项目中，MCP（Model Context Protocol）的本质是**给 Agent 和外部系统之间装一个标准化的“USB-C 接口”**，解决过去每个应用都要为每个数据源重复写胶水代码的 $N \times M$ 集成难题。

生产环境的落地通常围绕**架构选型、原语设计、工程规范、安全兜底**四个维度展开。

## 1. 先做架构判断：什么时候该用 MCP？

MCP 分为三个角色：**Host**（宿主应用，如 IDE、Web Agent）、**Client**（维护协议连接的客户端模块）、**Server**（提供具体能力的服务端）。

- **适合用 MCP**：需要对接多个外部生态工具（GitHub、数据库、飞书等）；或者你做的工具能力需要同时提供给多个客户端（自研 Web Agent、Cursor、Claude Desktop 等）复用。
- **没必要硬套 MCP**：如果是纯内部单体应用，只有几个强耦合的专属接口且不对外复用，直接写原生 Function Calling 更轻量，避免过度设计。

## 2. 能力原语与传输层选型

写 MCP Server 时，先按**控制权**划分原语，再按**部署形态**选传输管道：

| 维度 | 选项 | 适用场景 | 实战避坑点 |
| --- | --- | --- | --- |
| 原语：Tools | 模型控制（Model-controlled） | 动态查询（如写 SQL）、写操作、有副作用的动作 | 描述（description）和 JSON Schema 要写清楚，这是给 LLM 看的说明书 |
| 原语：Resources | 应用/用户控制（App-controlled） | 只读元数据（如 DB Schema、配置文件、日志） | 通过 URI 定位（如 db://main/schema），客户端可安全缓存或手动 @ 挂载 |
| 原语：Prompts | 用户控制（User-controlled） | 固定工作流模板（如 /code-review） | 适合沉淀团队高频 SOP |
| 传输：stdio | 本地子进程通信 | 桌面端、CLI、本地开发工具 | 严禁向 stdout 打日志（print/console.log 会直接撞毁 JSON-RPC 解析），调试日志全走 stderr |
| 传输：Streamable HTTP | 远程网络通信 | Web Agent、云端 SaaS、多租户服务 | 取代旧版 SSE，兼容标准 HTTP 网关与负载均衡，方便接入 OAuth 鉴权 |

## 3. 核心交互与错误处理规范

一个健康的 MCP 运行闭环分为**连接发现**和**调用自愈**两步：

1. **标准生命周期**：Client 连上 Server 后，先发 `initialize` 完成版本与能力握手，再调 `tools/list` 拉取工具清单，由 Client 转换成当前大模型的 Function Calling 格式塞进上下文。
2. **双层错误处理（关键）**：
  - **业务/参数错 → 返回 `isError: true`**：模型拼错表名、传错 ID、查询无结果时，返回正常工具结果并标记 `isError: true`，在 `content` 里给出**可行动的修正提示**（如列出可用表名），让 LLM 自动重试自愈。
  - **协议/系统崩 → 抛 JSON-RPC Error**：仅在工具不存在、Schema 严重非法、Server 进程异常时抛出，由 Client 直接拦截并中断。

## 4. 生产级安全防线（绝不依赖 Prompt）

Prompt 是概率性的，防不住间接提示词注入（Indirect Prompt Injection）。安全闸门必须做在确定性的代码层：

- **Client / Host 层（执行前拦截）**：结合工具的 `annotations`（如 `readOnlyHint`、`destructiveHint`）做策略分级。只读操作自动放行，**高危写入或外发操作强制挂起循环、弹窗展示完整参数**，用户确认才放行；拒绝则伪造一条 `isError: true` 退回给模型。
- **Server 层（硬权限兜底）**：坚持最小权限原则——查库工具连只读账号、文件工具锁死白名单目录防 `../` 越权、远程 Server 严格校验 OAuth Scope。

## 5. 实战落地演进路径

1. **V1 本地最小闭环**：用官方 SDK（TypeScript / Python）起一个 `stdio` Server，暴露 2~3 个核心 Tool，跑通 `isError` 自愈和 `stderr` 日志。
2. **V2 体验与安全加固**：把静态上下文抽成 `Resources` 减少无效工具调用；在 Client 层加上高危操作人工审批拦截。
3. **V3 远程化与生产部署**：切到 `Streamable HTTP`，补齐 OAuth 2.0 鉴权、超时重试和调用链监控。