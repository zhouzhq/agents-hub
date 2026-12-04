# Cloud Agents API 调用方案

> 仅作前端对接参考。本仓库不创建新应用、不生成密钥、不修改现有任务。  
> 官方文档：[Cloud Agents API](https://cursor.com/docs/cloud-agent/api/endpoints) · [API Overview](https://cursor.com/docs/api)

基址：`https://api.cursor.com`

## 认证

| 项 | 说明 |
| --- | --- |
| 权限 | Cloud Agents 可用套餐；用户 API Key（Dashboard → API Keys）或企业 Service Account（含 Cloud Agents / Run Cloud Agents 权限） |
| Basic | `Authorization: Basic {base64(API_KEY + ':')}` 或 `curl -u API_KEY:` |
| Bearer | `Authorization: Bearer {API_KEY}` |
| Content-Type | 写操作：`application/json`；SSE：`Accept: text/event-stream` |

**注意：** 浏览器直连 `api.cursor.com` 会暴露密钥并受 CORS 限制，生产环境应经自有后端代理；本页默认使用本地状态引擎，API 适配层仅作可选对接。

## 入口一览

| 用途 | 方法 | 路径 |
| --- | --- | --- |
| 智能体名单 | `GET` | `/v1/agents` |
| 智能体详情 | `GET` | `/v1/agents/{id}` |
| 任务/运行状态 | `GET` | `/v1/agents/{id}/runs`、`/v1/agents/{id}/runs/{runId}` |
| 历史与实时流 | `GET` | `/v1/agents/{id}/stream`、`/v1/agents/{id}/runs/{runId}/stream` |
| 用量/花费 | `GET` | `/v1/agents/{id}/usage` |
| 发送指令（跟进） | `POST` | `/v1/agents/{id}/runs` |
| 发送指令（运行中转向） | `POST` | `/v1/agents/{id}/runs` + `"delivery":"steer"` |
| 取消运行 | `POST` | `/v1/agents/{id}/runs/{runId}/cancel` |
| 校验密钥 | `GET` | `/v1/me` |

遗留对话历史（迁移期仍可用）：`GET /v0/agents/{id}/conversation` — 新集成优先用 runs + stream。

## 1. 读取智能体名单

```http
GET /v1/agents?limit=20&includeArchived=false
Authorization: Bearer YOUR_API_KEY
```

响应关键字段：`items[].id`、`name`、`status`（`ACTIVE` | `IDLE` | `ARCHIVED`）、`latestRunId`、`url`、`createdAt`、`updatedAt`。

分页：将上一页的 `nextCursor` 作为 `cursor` 查询参数；无更多页时不返回 `nextCursor`。

## 2. 读取任务状态

```http
GET /v1/agents/{id}
GET /v1/agents/{id}/runs?limit=20
GET /v1/agents/{id}/runs/{runId}
Authorization: Bearer YOUR_API_KEY
```

- Agent `status`：是否保活（ACTIVE / IDLE / ARCHIVED）
- Run `status`：`CREATING` | `RUNNING` | `WAITING_FOR_BACKGROUND_WORK` | `FINISHED` | `ERROR` | `CANCELLED` | `EXPIRED`
- 终端 run 含 `durationMs`、`result`、`git.branches`

前端状态映射建议：

| API | 指挥中心 |
| --- | --- |
| Run RUNNING / CREATING | 工作中（绿） |
| WAITING_FOR_BACKGROUND_WORK / 需人工 | 等待人工（黄） |
| ERROR | 卡住（红） |
| FINISHED 且 Agent IDLE | 休息（灰） |

## 3. 读取历史记录

```http
GET /v1/agents/{id}/runs
GET /v1/agents/{id}/runs/{runId}/stream
  Accept: text/event-stream
  Last-Event-ID: <optional>
GET /v1/agents/{id}/stream
  Accept: text/event-stream
Authorization: Bearer YOUR_API_KEY
```

SSE 事件：`status`、`assistant`、`thinking`、`tool_call`、`heartbeat`、`result`、`error`、`done`。  
用量历史：`GET /v1/agents/{id}/usage`（可带 `runId`）。

## 4. 发送指令

**普通跟进（新 run）：**

```http
POST /v1/agents/{id}/runs
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json

{"prompt":{"text":"批准继续执行"}}
```

忙碌时返回 `409 agent_busy`。

**运行中转向（steer）：**

```http
POST /v1/agents/{id}/runs
Content-Type: application/json

{"prompt":{"text":"跳过该步骤并继续"},"delivery":"steer"}
```

成功为 `202`，`delivery` 为 `steered` 或 `queued`。steer 体仅允许 `prompt` + `delivery`。

**取消：**

```http
POST /v1/agents/{id}/runs/{runId}/cancel
```

## 指挥中心动作 ↔ API

| UI 动作 | 建议调用 |
| --- | --- |
| 批准 / 回复 | `POST .../runs`，`prompt.text` 为批准或回复内容 |
| 跳过 | `POST .../runs`（或 steer）说明跳过步骤 |
| 修复 | 向运维类跟进发送修复指令；或对故障 agent `steer`/`follow-up` |
| 查状态 | `GET agent` + `GET runs/{latestRunId}` |
| 查花费 | `GET .../usage` |
| 查故障 | 筛选 `run.status === "ERROR"` 或 stream `error` |

## 本页默认行为

`index.html` 内 `StateEngine` 为唯一数字来源；`CursorCloudApi` 为只读适配草图（需后端注入密钥代理）。默认 `DATA_MODE = "local"`，不会请求官方接口、不会改动现有任务。
