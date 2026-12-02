# 讨论图归档

这里保存前期聊天中出现过的 Mermaid 架构图、流程图和时序图，按讨论顺序整理。图中的早期选型与固定角色示例保留为设计背景，**不作为当前接口或已实现能力的承诺**。

当前接入请看 [最新时序图](sequence-diagrams.md) 和 [应用接入说明](../README.md#应用如何接入)；演示录像见 [视频目录](demo/README.md)。

## 初期应用与上下文架构

讨论日期：2026-11-06。早期技术选型草案。图中的 LangGraph、知识检索和案例检索属于当时讨论的设计，不代表当前 SopAgent 已实现；当前主编排使用 Go 服务。

```mermaid
flowchart TB
    UI["业务工作台：对话、预览、确认"] --> API["FastAPI：认证、会话、审批"]
    API --> FLOW["LangGraph：理解、查证、澄清"]
    FLOW <--> MODEL["境内模型 API"]
    FLOW <--> CTX["ContextBuilder：组装当前任务上下文"]

    CTX --> KB["业务知识检索"]
    CTX --> CASE["历史案例检索"]
    CTX --> QUERY["商品、价格、库存、销量查询"]

    FLOW --> PLAN["生成草案与规则预检"]
    PLAN --> PREVIEW["生成具体变更预览"]
    PREVIEW --> UI

    API -->|"批准固定版本的变更单"| WORKER["执行 Worker"]
    WORKER --> ADAPTER["后台操作适配层"]
    QUERY --> ADAPTER
    ADAPTER --> SYSTEM["现有业务后台"]
    WORKER --> VERIFY["读回验证、回执与案例候选"]
```

## Excel 上下架业务闭环

讨论日期：2026-11-17。最初讨论业务协作、人工确认和读回验收的流程图。模板、映射与案例沉淀属于后续扩展方向。

```mermaid
flowchart TD
    A["一句话＋Excel"] --> B["协调 Agent：明确任务与选择 SOP"]
    B --> C["分析 Agent＋工具：解析、匹配、查询"]
    C --> D["生成变更单与校验报告"]
    D --> E["业务查看差异并确认"]
    E --> F["业务执行服务：实施配置"]
    F --> G["读回对账，返回逐行结果"]
    G --> H["沉淀模板、映射与处理案例"]
```

## 嵌入现有业务系统的服务架构

讨论日期：2026-11-17。初期服务拆分设想，包含上下文组装和案例回流等扩展模块。当前服务职责和网关接口以 README 为准。

```mermaid
flowchart TD
    A[现有业务页面<br/>聊天、附件、变更预览、确认] --> B[Agent 服务 API<br/>接入业务用户身份与权限]
    B --> C[个人协调 Agent]
    C --> D[上下文组装<br/>当前任务、业务事实、有效规则、历史案例]
    C --> E[Planner<br/>选择角色、拆任务、生成执行计划]
    E --> F[SOP 引擎<br/>状态、并行、暂停、重试、恢复]
    F --> G[子 Agent<br/>理解、分析、复核]
    F --> H[业务工具适配器<br/>解析、查询、预检、执行、对账]
    H --> I[现有商品后台]
    F --> J[产物与案例候选]
    J --> D
```

## 首次形成 SOP 与再次复用

讨论日期：2026-11-18。早期 MVP 演示草图，图中角色只是举例。后续已明确不预置固定业务角色，由 Planner 自主生成；SOP 在用户确认时保存，并非执行成功后才保存。

```mermaid
flowchart TD
    A[首次：提出需求＋上传 Excel] --> B[协调 Agent 拆任务]
    B --> C[分析子 Agent：解释表格、查询商品]
    C --> D[复核子 Agent：检查歧义和遗漏]
    D --> E[用户查看、修改并确认方案]
    E --> F[生成并保存 SOP]
    F --> G[试运行、执行与读回验证]
    G --> H[下次：提出同类需求＋新 Excel]
    H --> I[匹配已有 SOP、填入新参数]
    I --> J[生成本次变更清单]
    J --> K[用户确认后执行、返回结果]
```

## 动态子 Agent 定义的创建与复用

讨论日期：2026-11-18。明确角色定义、任务实例与 SOP 的关系。当前实现将角色定义冻结进 SOP，下次创建新的执行实例。

```mermaid
flowchart TD
    A[用户提出需求] --> B[Planner 分析目标与可用能力]
    B --> C[自主设计子 Agent 和任务依赖]
    C --> D[运行时创建并执行子 Agent]
    D --> E[汇总方案，用户介入修改或确认]
    E --> F[生成 SOP<br/>保存流程与子 Agent 定义]
    F --> G[下次匹配 SOP]
    G --> H[加载已保存的定义<br/>创建新的执行实例]
```

## 应用与 SopAgent 调用时序（旧版轮询）

讨论日期：2026-11-19。历史轮询方案，已被 SSE 替代。当前创建、补充和确认 POST 可直接返回进度流；恢复页面使用 GET /tasks/{id}/events。保留此图供对照，接入请使用当前时序图。

```mermaid
sequenceDiagram
    participant A as 应用后端
    participant S as SopAgent

    A->>S: POST /tasks：需求＋附件引用
    S-->>A: 返回任务 ID（后台继续运行）

    S->>A: GET /internal/sop/capabilities
    A-->>S: 可用工具及参数说明

    loop 规划角色、分析需求
        S->>A: POST /internal/sop/model
        A-->>S: 模型生成的计划或下一步动作
        S->>A: POST /internal/sop/tools/{工具名}
        A-->>S: 查询、解析或预检的真实结果
    end

    A->>S: GET /tasks/{id}：查询进度
    S-->>A: 等待确认＋方案和变更单

    Note over A: 展示给用户，由用户确认
    A->>S: POST /tasks/{id}/confirm
    Note over S: 保存 SOP，开始执行
    S->>A: 继续调用模型及执行、验收工具
    A-->>S: 执行与读回结果

    A->>S: GET /tasks/{id}
    S-->>A: 最终结果
```
