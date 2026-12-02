# SOP 交互时序图

这些图按当前代码更新，覆盖首次形成 SOP、后续复用、进度流与应用网关。旧版演示中的轮询交互已改为 SSE；视频记录的是录制时的实际版本。接入字段和错误码见 [接入协议](personal-agent.md)，应用接入步骤见 [README](../README.md#应用如何接入)。

图中 **SopAgent** 负责通用编排；**应用后端** 指 `data-agent-chat`。子 Agent 是 SopAgent 内根据角色定义创建的运行实例，各自使用独立模型上下文，并不要求部署为独立服务。

| 接口方向 | 提供方 | 用途 |
| --- | --- | --- |
| 应用后端 → `/v1/personal-agent/*` | SopAgent | 创建、补充、确认、恢复任务，读取任务和 SOP |
| SopAgent → `/internal/sop/*` | 应用后端 | 提供工具目录、模型调用和业务工具 |

## 首次需求：创建团队、用户确认、保存与执行

以下为首次规划新 SOP 的正常路径。图中角色为职责示意，名称、数量、指令、工具范围和依赖由 Planner 根据本次需求自主生成。所有进度推送均经应用代理转发给页面；为便于阅读，仅展示关键状态。

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant UI as 业务页面
    participant APP as 应用后端
    participant SOP as SopAgent
    participant TEAM as 动态子 Agent
    participant DB as SopAgent 数据库

    U->>UI: 提出需求并上传 Excel 或 CSV
    UI->>APP: 上传附件，取得 attachmentId
    APP-->>UI: 附件引用
    UI->>APP: POST /api/sop/tasks
    APP->>SOP: POST /v1/personal-agent/tasks<br/>request + context.attachmentId<br/>Accept: text/event-stream
    SOP->>DB: 保存新任务，启动后台分析
    SOP-->>APP: task.snapshot，完整任务及 id
    APP-->>UI: 转发快照，展示任务卡片
    Note over UI,SOP: 首条快照取当前状态，可能已进入分析阶段<br/>页面直接消费 POST 响应，不另开 GET 订阅
    SOP->>APP: GET /internal/sop/capabilities
    APP-->>SOP: 可用工具、参数、读写属性及必需阶段
    SOP->>APP: POST /internal/sop/model，purpose=planner
    APP-->>SOP: 模型生成角色定义和依赖
    SOP->>DB: 保存计划，为各角色创建运行记录
    SOP->>TEAM: 按阶段和依赖启动分析角色
    loop 分析角色按需调用模型与已授权工具
        TEAM->>APP: /internal/sop/model 或 /internal/sop/tools/{name}
        APP-->>TEAM: 模型决策或真实工具回执
    end
    Note over TEAM,APP: 确认前仅允许 read 工具<br/>商品 Demo 解析附件、查询商品并生成预检变更单
    TEAM-->>SOP: 分析结果、工具证据、待确认问题
    SOP->>DB: 保存分析，计算 planHash，进入待确认
    SOP-->>APP: task.waiting_confirmation，关闭本轮流
    APP-->>UI: 展示团队、变更清单和确认入口
    opt 用户补充或修改要求
        U->>UI: 补充范围或回答问题
        UI->>APP: POST /api/sop/tasks/{id}/feedback<br/>revision + message
        APP->>SOP: POST /v1/personal-agent/tasks/{id}/feedback<br/>Accept: text/event-stream
        SOP->>SOP: 根据补充重新规划并创建本轮角色实例
        SOP->>TEAM: 重新分析、查询和预检
        TEAM-->>SOP: 新方案和工具证据
        SOP-->>APP: 本轮快照和进度，直到再次待确认
        APP-->>UI: 更新卡片，重新核对
    end
    U->>UI: 确认当前方案
    UI->>APP: POST /api/sop/tasks/{id}/confirm<br/>revision + planHash
    APP->>SOP: POST /v1/personal-agent/tasks/{id}/confirm<br/>Accept: text/event-stream
    SOP->>SOP: 核验版本、方案哈希和待解决问题
    SOP->>DB: 原子保存批准、冻结 SOP 定义、进入执行
    SOP-->>APP: task.snapshot，含 sopId
    APP-->>UI: 更新为执行中
    SOP->>TEAM: 按依赖启动执行阶段角色
    TEAM->>APP: 执行已批准变更单
    APP->>APP: 核验批准、业务权限、版本和幂等状态
    APP-->>TEAM: 实际执行回执
    TEAM->>APP: 读回业务状态并逐项验收
    APP-->>TEAM: 验收回执
    TEAM-->>SOP: 执行产物与工具证据
    SOP->>DB: 保存结果，检查必需工具成功证据
    SOP-->>APP: task.succeeded 或 task.failed，关闭流
    APP-->>UI: 展示最终结果
```

SOP 在用户确认时保存，执行随后进行；应用无需再调用单独的“创建角色”“保存 SOP”或“启动执行”接口。确认必须使用用户当前看到的 `revision` 和 `planHash`，过期请求返回 `409`。尚未回答的问题会阻止确认；工具失败也可能使任务提前进入 `failed`。

## 下一次同类需求：复用定义，创建新实例

复用的是冻结的角色和流程定义。本次输入、附件、运行上下文、变更单与用户批准都属于新任务，不能沿用上一次的业务批准。

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant UI as 业务页面
    participant APP as 应用后端
    participant SOP as SopAgent
    participant DB as SopAgent 数据库
    participant TEAM as 本次子 Agent

    UI->>APP: GET /api/sop/sops
    APP->>SOP: GET /v1/personal-agent/sops
    SOP->>DB: 读取当前项目和用户可见的 SOP
    DB-->>SOP: SOP 列表
    SOP-->>UI: 经应用代理返回列表
    U->>UI: 选择 SOP，提出新需求并上传新附件
    UI->>APP: POST /api/sop/tasks<br/>request + attachmentId + sopId
    APP->>SOP: POST /v1/personal-agent/tasks<br/>request + context + sopId，接受 SSE
    SOP->>DB: 保存新任务，加载所选 SOP
    SOP-->>UI: 经代理返回首快照和后续进度
    SOP->>APP: 读取工具目录，调用模型检查 SOP 适用性
    APP-->>SOP: 适用性结论
    alt SOP 不适用或当前工具不满足定义
        SOP->>DB: 保存失败原因
        SOP-->>UI: task.failed，经代理返回并关闭流
    else SOP 适用
        SOP->>TEAM: 使用冻结定义创建新实例，绑定本次输入
        TEAM->>APP: 重新读取附件、查询当前数据、生成新变更单
        APP-->>TEAM: 本次业务事实和预检回执
        TEAM-->>SOP: 新分析结果
        SOP->>DB: 保存新分析和 planHash
        SOP-->>UI: task.waiting_confirmation，经代理返回并关闭流
        U->>UI: 核对并批准本次变更
        UI->>APP: POST /api/sop/tasks/{id}/confirm
        APP->>SOP: 提交本次 revision 和 planHash，接受 SSE
        SOP->>DB: 保存本次批准，关联原 SOP
        SOP->>TEAM: 执行并读回验收
        TEAM->>APP: 调用业务执行与验收工具
        APP-->>TEAM: 实际回执
        TEAM-->>SOP: 本次结果和证据
        SOP-->>UI: 最终任务，经代理返回并关闭流
    end
```

显式传入 `sopId` 时，服务先检查适用性。未指定 `sopId` 时，Planner 也可以选择当前可见、适用的已保存 SOP。复用过程中不会把旧任务的对话当作新任务上下文。

## 进度流：POST 响应与刷新恢复

三个 POST（创建、补充、确认）带 `Accept: text/event-stream` 后，直接返回 HTTP `200` SSE。未选择 SSE 的旧调用方仍得到 `202` JSON。`GET /tasks/{id}/events` 始终返回 SSE，适用于刷新、打开历史任务或断线重连。

```mermaid
sequenceDiagram
    autonumber
    participant UI as 业务页面
    participant APP as 应用代理
    participant API as SopAgent API
    participant WORK as 后台任务
    participant DB as 数据库

    UI->>APP: POST /api/sop/tasks，Accept: text/event-stream
    APP->>API: POST /v1/personal-agent/tasks，接受 SSE
    API->>DB: 创建任务
    API->>WORK: 启动后台执行
    API->>API: 原子读取快照并注册订阅
    API-->>APP: task.snapshot，data 为完整任务
    APP-->>UI: 立即转发，保存任务 id，恢复卡片
    loop 直到本轮待确认或结束
        WORK->>DB: 保存新状态，增加 revision
        WORK-->>API: 通知订阅者最新完整任务
        API-->>APP: task.updated 或停点事件
        APP-->>UI: 按 revision 更新卡片
    end
    Note over UI,API: 待确认、成功、失败事件发送后关闭本轮流<br/>空闲时每 15 秒发送注释心跳
    UI->>APP: POST /api/sop/tasks/{id}/confirm，接受 SSE
    APP->>API: 提交批准，直接消费本次响应流
    API->>WORK: 批准保存后启动执行
    API-->>UI: 经代理发送 task.snapshot 与执行进度
    UI-xAPP: 页面关闭或网络断开
    APP-xAPI: 关闭上游订阅
    Note over API,WORK: 仅取消订阅，后台任务继续运行
    WORK->>DB: 持续保存执行状态和结果
    UI->>APP: 重开页面或恢复网络<br/>GET /api/sop/tasks/{id}/events
    APP->>API: GET /v1/personal-agent/tasks/{id}/events
    API->>API: 原子读取最新快照并注册订阅
    API-->>UI: 经代理发送 task.snapshot，恢复整页
    alt 当前仍在运行
        WORK-->>API: 后续状态更新
        API-->>UI: 经代理持续发送完整任务
        API-->>UI: 停点事件，关闭流
    else 已待确认、成功或失败
        API-->>UI: 对应停点事件，随后关闭流
    end
```

| 事件 | 页面动作 |
| --- | --- |
| `task.snapshot` | 恢复最新完整任务，创建响应中还要保存任务 ID |
| `task.updated` | 更新团队、角色、工具和进度卡片 |
| `task.waiting_confirmation` | 更新方案，展示确认入口，结束本轮订阅 |
| `task.succeeded` / `task.failed` | 更新最终结果，结束本轮订阅 |

每个事件的 `data` 都是完整任务对象，`id` 是任务 `revision`。慢连接可能跳过中间版本；恢复接口始终从最新快照开始，不按 `Last-Event-ID` 重放历史 SSE。已保存的业务过程仍在任务的 `events` 中。

恢复页面无需先发 `GET /tasks/{id}`，正常交互也不轮询这个接口。它仍可供后台单次查询，例如业务工具核对任务批准。已知任务 ID 时，未收到停点事件就断流，应退避重连 GET events，不能自动重发 POST；创建响应在首快照前丢失、尚未取得 ID 时，先查看任务列表核对是否已创建。

## 模型与业务工具：应用提供网关

`/internal/sop/*` 由应用后端实现，SopAgent 根据规划和执行状态决定何时调用。模型地址、密钥与模型名称由应用侧配置；任务进度 SSE 由 SopAgent 生成，模型网关继续返回普通 JSON。

```mermaid
sequenceDiagram
    autonumber
    participant SOP as Planner 或子 Agent 运行时
    participant GW as 应用网关 /internal/sop
    participant LLM as 模型服务
    participant DATA as 应用业务数据与函数

    SOP->>GW: GET /capabilities
    GW-->>SOP: tools，含参数、effect、requiredPhase
    loop 规划或单个子 Agent 的决策回合
        SOP->>GW: POST /model<br/>purpose + system + messages
        GW->>LLM: 使用应用侧模型配置调用模型
        LLM-->>GW: 生成结果
        GW-->>SOP: 普通 JSON，content 为模型响应文本
        alt 决定调用工具
            SOP->>SOP: 校验工具授权、参数、阶段和批准要求
            SOP->>GW: POST /tools/{name}<br/>taskId + callId + arguments<br/>执行阶段附带 approval
            GW->>GW: 校验网关身份、数据权限和业务条件
            opt 需要核对任务或批准
                GW->>SOP: GET /v1/personal-agent/tasks/{id}
                SOP-->>GW: 当前任务 JSON 和批准证据
            end
            GW->>DATA: 执行业务查询、预检、写入或读回
            DATA-->>GW: 实际结果或业务错误
            GW-->>SOP: 普通 JSON，result 为工具回执
            SOP->>SOP: 保存回执并供下一回合使用，推送任务进度
        else 角色完成
            SOP->>SOP: 保存产物，检查阶段必需工具的成功证据
        end
    end
```

应用调用 SopAgent 使用服务令牌；SopAgent 调用应用网关使用另一个网关令牌，两者均在服务端携带已确认的项目和用户作用域。具体商品工具、业务校验、批准校验及幂等执行留在应用侧。当前 Demo 的必需证据是确认前的预检，以及确认后的实际执行和读回验收。

## 对应实现

- [任务编排、确认和 SOP 复用](../internal/application/personalagent/service.go)
- [子 Agent 运行、工具授权与证据检查](../internal/application/personalagent/execution.go)
- [应用网关调用](../internal/application/personalagent/gateway.go)
- [任务快照与订阅](../internal/application/personalagent/stream.go)
- [SSE 协议与停点](../internal/httpapi/personalagentapi/stream.go)

应用侧的代理、模型网关和商品工具位于 `data-agent-chat/backend/app/sop.py`，应用前端的流式订阅位于 `data-agent-chat/web/src/sop/`。
