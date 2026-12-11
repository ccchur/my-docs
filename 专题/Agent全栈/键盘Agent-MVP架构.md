---
tags:
  - Agent
  - FastAPI
  - PostgreSQL
  - 架构设计
created: 2026-12-11
---

# 键盘 Agent MVP 架构设计（FastAPI + PostgreSQL）

> **关联总计划**：[[学习路线与打卡]]
> **核心策略**：借用熟悉的键盘配置业务，用 PostgreSQL 中的“模拟设备状态表”替代真实硬件 SDK，将 100% 精力集中在 **FastAPI 三层架构、SQL 建模、Agent Loop 与 SSE 流式交互** 上。

---

## 一、 MVP 需求边界

* **V1 必做（跑通闭环）**：
  * 多轮对话（SSE 流式输出 + 前端 `AbortController` 随时中断）。
  * 自然语言查询当前设备配置、修改核心按键参数、切换配置档。
  * 前端实时展示 Tool Call 执行卡片（思考 / 调用中 / 执行完成）。
  * 会话记录与模拟设备配置持久化到 PostgreSQL，刷新不丢失。
* **V1 暂砍（后期按需加）**：
  * 复杂宏录制、多设备并发管理、完整登录计费体系、多步历史撤销栈（Undo）。

---

## 二、 3 个核心 Tool 设计

覆盖后端最典型的三类操作：**只读查询、带边界校验的写操作、事务状态切换**。

| Tool 名称 | 操作类型 | 模拟业务场景 | 练手核心考点 |
| :--- | :--- | :--- | :--- |
| `get_active_profile` | 只读查询 | “我现在是什么模式？WASD 触发键程是多少？” | 查库 + 序列化 JSON 返回给模型，基于真实状态防幻觉。 |
| `update_key_performance` | 带校验写操作 | “把 W、A、S、D 键程改成 0.1mm，开启 RT。” | Pydantic 参数边界校验（如 `0.1 <= actuation <= 4.0`），拦截模型非法参数 + 更新 `JSONB`。 |
| `switch_profile` | 事务状态切换 | “帮我切到办公静音模式。” | **数据库事务（Transaction）**保证旧配置 `is_active=false` 与新配置 `is_active=true` 的原子性；练习前端二次确认。 |

---

## 三、 最小数据表设计（PostgreSQL）

### 1. `sessions`（会话表）
* `id` (`UUID` / `BIGSERIAL`, PK)
* `title` (`VARCHAR`, 默认取首句提问前 20 字)
* `created_at` / `updated_at` (`TIMESTAMP`)

### 2. `messages`（消息与工具调用表）
* `id` (`BIGSERIAL`, PK)
* `session_id` (FK -> `sessions.id`，**建立普通索引**)
* `role` (`VARCHAR`: `user` / `assistant` / `tool`)
* `content` (`TEXT`)
* `tool_calls` (`JSONB`, 记录模型发起的工具调用请求)
* `tool_call_id` (`VARCHAR`, 当 `role = tool` 时对应调用 ID)
* `created_at` (`TIMESTAMP`)

### 3. `device_profiles`（模拟设备配置表）
* `id` (`BIGSERIAL`, PK)
* `name` (`VARCHAR`, 如 `"FPS 竞技模式"`、`"办公模式"`)
* `is_active` (`BOOLEAN`, 当前激活状态)
* `performance_config` (`JSONB`, 存按键触发键程、RT 状态等)
* `lighting_config` (`JSONB`, 存灯效模式、亮度、RGB)
* `key_mapping` (`JSONB`, 存基础改键映射)
* `updated_at` (`TIMESTAMP`)

---

## 四、 FastAPI 标准三层目录结构

```text
keyboard-agent-backend/
├── app/
│   ├── main.py                # 入口：初始化 FastAPI、挂载路由与 CORS 中间件
│   ├── core/
│   │   ├── config.py          # pydantic-settings 读取 .env 配置
│   │   └── database.py        # PostgreSQL 异步连接池与 AsyncSession 工厂
│   ├── models/                # SQLAlchemy 2.0 表模型 (sessions / messages / profiles)
│   ├── schemas/               # Pydantic 请求/响应体 & Tool 参数校验模型
│   ├── repositories/          # 数据访问层：只负责 SQL / ORM 读写
│   │   ├── message_repo.py
│   │   └── profile_repo.py
│   ├── services/              # 业务逻辑层
│   │   ├── agent_service.py   # 核心 Agent Loop 与 SSE 事件生成器
│   │   └── profile_service.py # 键程范围校验、配置档切换事务
│   ├── tools/                 # Tool 注册表（生成 JSON Schema 并路由到 Service）
│   │   └── registry.py
│   └── routers/               # 路由层 (Handler)：接 HTTP 请求、返回 StreamingResponse
│       └── chat_router.py
├── pyproject.toml             # uv 依赖管理
└── .env                       # API Key 与数据库连接串
```

---

## 五、 核心请求时序图（以“把 WASD 键程改成 0.1mm”为例）

```text
前端(UI)      Router(FastAPI)     AgentService        LLM API      Tool & ProfileService     PostgreSQL
  |                  |                 |                |                     |                   |
  |-- POST /chat --->|                 |                |                     |                   |
  |                  |-- 建 SSE 流 --->|                |                     |                   |
  |                  |                 |-- 存用户消息 & 查历史 ----------------------------------->|
  |                  |                 |                |                     |                   |
  |                  |                 |=== Agent Loop (第 1 轮) =============|                   |
  |                  |                 |-- 携带 Tool Schema 调模型 ---------->|                   |
  |                  |                 |<-- 返回 tool_call: update_key_perf --|                   |
  |                  |<-- SSE: tool_start               |                     |                   |
  |<-- 渲染执行卡片 --|                 |                |                     |                   |
  |                  |                 |-- 路由调用工具 ---------------------->|                   |
  |                  |                 |                |                     |-- 校验 & 更新库 -->|
  |                  |                 |<-- 返回执行结果 JSON -----------------|                   |
  |                  |<-- SSE: tool_end                 |                     |                   |
  |<-- 更新卡片状态 --|                 |-- 存 tool 结果消息 ------------------------------------->|
  |                  |                 |                |                     |                   |
  |                  |                 |=== Agent Loop (第 2 轮) =============|                   |
  |                  |                 |-- 把工具结果塞回上下文再调模型 ------->|                   |
  |                  |                 |<-- 流式返回最终文本 Token ------------|                   |
  |                  |<-- SSE: delta --|                |                     |                   |
  |<-- 打字机渲染 ----|                 |                |                     |                   |
  |                  |                 |-- 存 assistant 最终回复 --------------------------------->|
  |<-- SSE: done ----|<-- 结束循环 ----|                |                     |                   |
```

---

## 六、 架构 3 条硬边界

1. **单向依赖**：严格遵循 `Router -> Service -> Repository`。绝不在 `Router` 里直接写 SQL，也不在 `Repository` 里写业务校验。
2. **Tool 只是“翻译官”**：`tools/registry.py` 只负责暴露 JSON Schema、用 Pydantic 校验并反序列化参数，随后转交给 `ProfileService` 执行，真正的业务规则与事务都在 Service 层。
3. **断开即止损**：在流式生成器中持续检查 `await request.is_disconnected()`，前端一旦取消请求，立即终止上游 LLM 流并释放数据库会话。

---

## 七、 后期演进预留

* **工具解耦**：参考 [[MCP]]，将 `tools/` 中的能力抽离为独立的 `FastMCP` 服务。
* **知识检索**：参考 [[RAG]]，在现有 PostgreSQL 启用 `pgvector`，导入键盘说明书支持带溯源问答。
* **规范注入**：参考 [[Skill]]，按需动态加载不同业务模块的操作规范，控制上下文窗口大小。
