# Tars 个人设备登录、OAuth 应用授权与 API / CLI 访问规范

面向平台后端、SDK/CLI 与前端研发的正式身份鉴权与程序化访问契约。本规范统一定义个人交互式设备会话（`tars login` / `tars login --device`）、无人值守应用凭证（OAuth 2.0 Client Credentials）、分项操作权限矩阵以及与平台 `/v1/` OpenAPI 完全一致的请求契约。

## 1. 访问主体与适用场景

| 业务场景 | 接入入口与认证方式 | 产出身份与权限边界 |
|---|---|---|
| 工程师在本机或远程开发机以个人身份运行 CLI / SDK | 终端执行 `tars login`（本机浏览器 PKCE 确认）或 `tars login --device`（无头远程设备码确认）；在「个人中心 → 账号安全 → 已授权设备」回看与解除 | 仅绑定当前设备的短期用户会话，CLI 与同机 Python SDK 共用；其他设备无法继承 |
| 无人值守定时流水线向数据集草稿批量写入数据 | 工作空间 Owner 在「集成管理 → API 访问」创建应用并保存一次可见的 `Client Secret`；调用方经 `POST /v1/oauth/token` 换取短期 Bearer Token 后提交 `/v1/datasets/{id}/versions/{vid}/ingest-jobs` | 独立应用身份（`actor_type = application`）与异步作业 `job_id`；创建人退出个人设备不影响应用运行 |
| 外部训练/分析服务只读消费已发布版本并导出清单 | Owner 为目标应用仅勾选指定数据集与 `manifest` / `annotations` 导出权；调用方锁定已发布版本与非 `test` 划分发起 `POST /v1/exports` 或流式读取 | 受 `forbidExport`、医疗 PHI 门禁与单资源权限隔离保护；未获 `raw` 授权时严禁签发原始媒体下载链接 |

CLI、Python SDK 与 REST API 均为调用渠道，而非独立数据来源；数据来源仍严格区分本地上传、已登记对象存储连接与只读 SQL 数仓。当前 3 期正式范围仅启用 **Owner / Member / Viewer** 三类内置空间角色；应用不是工作空间成员，不占用成员席位，也不通过成员角色表达机器操作集合。

## 2. 个人设备会话与生命周期

| 阶段 | 客户端与用户动作 | 服务端状态、安全约束与异常处置 |
|---|---|---|
| 本机授权（PKCE） | 执行 `tars login`，CLI 创建短时一次性登录请求并拉起浏览器；用户核对账号、目标工作空间、设备标识与请求权限范围后确认，无需手动复制粘贴 Token | 确认前不创建 `DeviceSession`；同一请求最多消费一次；本机回调强校验 `state` 与 PKCE `code_verifier` |
| 远程设备码授权 | 无头终端执行 `tars login --device`，展示验证地址、一次性用户码与到期时间；用户在可信浏览器输入用户码并核对四要素确认 | 终端按服务端下发间隔轮询；验证码错误不签发会话；拒绝、过期或已消费均不可复用，须重新发起 |
| 运行时鉴权 | `tars auth status` 回显当前账号、工作空间与设备状态；同机 Python SDK（`from tars import Client`）读取本机安全凭据存储复用该会话 | 每次请求按「批准时权限上限 ∩ 当前成员实时空间与数据集权限」重检；跨工作空间调用须重新确认，检查状态不自动延展权限 |
| 退出与远程解除 | 终端执行 `tars logout` 结束本机 CLI / SDK 会话；或在「个人中心 → 账号安全 → 已授权设备」按设备、空间、授权时间与最近使用定位并解除单台设备 | 被解除设备的新请求立即返回 `401 ERR_TOKEN_EXPIRED`；其他设备、Web 会话与独立应用不受影响，且不删除历史作业记录 |
| 历史旧凭证兼容 | 仅在检测到早期遗留上传记录时展示只读兼容区，列出名称、空间、登记日期与状态 | 仅支持本人逐条撤销，禁止新增、复制或明文回显，严禁自动转换为设备会话或 OAuth 应用 |

安全落地约束：所有授权凭据在客户端写入操作系统密钥链/安全存储；状态输出、应用日志、URL Query、Shell 历史与导出清单中严禁写入任何 Bearer Token、`Client Secret`、用户码或预签名下载地址。

## 3. OAuth 应用登记、凭证轮换与生命周期

1. **应用目录与详情**：空间「集成管理 → API 访问」展示应用名称、状态、授权范围（指定数据集或全空间）、有效期与最近使用时间；详情呈现公开 `client_id`、创建人、创建时间、当前授权集合、凭证版本号及近端调用成败审计。未使用显示「尚未使用」，列表与详情永不回显 `Client Secret`。
2. **创建与范围校验**：创建须填写唯一名称（去除首尾空白，同空间不可重名）、目标数据集范围（默认显式指定 `dataset_id` 列表，拒绝空列表；选全空间须显式确认并逐请求实时鉴权）、至少一项操作权与未来到期日。仅空间 **Owner** 可管理应用，且逐数据集与逐操作均不得超出操作人自身可授范围（服务端强校验，前端禁选不代替服务端拦截）。
3. **一次性密钥与标准协议**：创建成功仅当次返回 `client_id` 与 `client_secret`，关闭后不可恢复原文。服务端仅采用标准 **OAuth 2.0 Client Credentials** 换取短期访问令牌，不另设平台私有 AK/SK。
4. **编辑与即时生效**：可修改名称、授权范围、操作集合与有效期，不可变更 `client_id`、创建人或迁移至其他空间；缩减权限对下一次 API 请求即时生效，且提交前按操作人实时权限重检。

| 应用状态 / 事件 | 允许的管理操作 | 换票（`/v1/oauth/token`）与业务请求行为 |
|---|---|---|
| 启用且未过期 | Owner 可编辑、查看审计活动、轮换密钥、停用或吊销 | 先校验应用状态与凭证版本，再按本次目标数据集、版本与操作实时鉴权 |
| 短期令牌到期 | 调用方持有效 `client_id / client_secret` 重新调用 `POST /v1/oauth/token` | 旧令牌返回 `401 ERR_TOKEN_EXPIRED`；新令牌受当前最新应用授权实时约束 |
| Secret 轮换 | 同一 `client_id` 生成新凭证版本并一次性展示新 Secret；新旧版重叠 24 小时，重叠期内禁止重复轮换 | 重叠期内新旧凭证均可换票，满 24 小时后旧凭证自动失效；已发令牌仍受自身 TTL 与实时应用范围约束 |
| 停用（Disabled） | 可编辑配置与查阅历史审计；未过期时可重新启用（不自动补跑历史失败任务） | 停用后立即拒绝换票，并同步拒绝该应用已签发但未过期的全部短期令牌 |
| 已过期（Expired） | 仅可查看历史或由 Owner 延长到期日（延长后仍检查原停用状态） | 到期即拒绝换票与所有业务请求；轮换凭证无法绕过应用到期时间 |
| 吊销（Revoked） | 进入不可逆只读终态，保留完整审计记录；重新接入须新建应用 | 永久拒绝换票与业务请求，不删除已完成的导入、评估与导出产物 |

## 4. 请求权限矩阵与资源隔离

管理应用的权限不等于直接读取或导出数据的权限：管理面动作按操作人实时角色与可授范围校验，机器业务请求按应用授权与资源实时状态校验，且无人值守调用不要求创建人在线。

| 业务动作 / 目标对象 | 个人 CLI / 同机 SDK | 应用：数据入库（`import`） | 应用：只读交付（`manifest` + `annotations`） | 缺少条件时的服务端响应 |
|---|---|---|---|---|
| 管理空间应用或成员 | 须为本空间 Owner 且在可授范围内；设备登录本身不扩权 | 拒绝 | 拒绝 | `403 ERR_PERMISSION_DENIED`，不产生变更 |
| 向可写草稿提交批量导入（`/v1/datasets/{id}/versions/{vid}/ingest-jobs`） | 成员具执行权且具目标数据集管理权 | 允许：`import` + 授权数据集 + 可写草稿 + 授权对象存储连接 | 拒绝 | `403` / `409 ERR_VERSION_IMMUTABLE`；失败不创建成功作业 |
| 导出已发布版本数据清单（`POST /v1/exports`） | 成员具该版本读权与导出权 | 拒绝 | 允许：`manifest` + 已发布不可变版本 + 未触发 `forbidExport` | `403 ERR_EXPORT_FORBIDDEN` 或 `403 ERR_PERMISSION_DENIED` |
| 导出清单附带标注层 | 满足清单条件且目标标注层可读 | 拒绝 | 允许：`manifest` + `annotations`（锁定任务/结果版本） | 缺 `annotations` 权时明确拒绝，绝不静默丢弃标注列 |
| 下载单条原始媒体文件 | 成员具资源读权与下载权且源连接可读 | 拒绝 | 拒绝（未授权 `raw`） | `403 ERR_PERMISSION_DENIED`；绝不向清单写入预签名 URL |
| 跨工作空间或访问未授权数据集 | 须在目标空间重新确认设备会话 | 拒绝 | 拒绝 | `403` / `404`（避免泄露无权对象名称或元数据） |
| 查询作业或下载既有导出产物 | 须对来源版本与产物内容具备实时权限 | 仅知 `job_id` 不授予下载权 | 按原应用授权与当前实时权限复核 | 撤权或过期后立即拒绝签发新下载地址 |

对象存储校验不变量：所有外部媒体引用必须同时满足「连接处于启用状态 + URI 落于已授权前缀内 + 对应读或写后读能力已通过验证」，禁止整桶通配权限与跨前缀越界；原始媒体下载须逐次实时鉴权，清单文件仅保留受控无签名 URI 或资源标识。

## 5. 领域实体关系与统一 `/v1/` API / CLI 契约

```mermaid
erDiagram
  ACCOUNT ||--o{ MEMBERSHIP : "joins workspace"
  WORKSPACE ||--o{ MEMBERSHIP : "has members"
  ACCOUNT ||--o{ LOGIN_REQUEST : "reviews"
  LOGIN_REQUEST ||--o| DEVICE_SESSION : "creates once on approval"
  WORKSPACE ||--o{ DEVICE_SESSION : "bounds user session"
  WORKSPACE ||--o{ APP : "owns"
  ACCOUNT ||--o{ APP : "registers as creator"
  APP ||--o{ CREDENTIAL_VERSION : "exchanges for short tokens"
  APP ||--|| GRANT : "limits each new request"
  GRANT }o--o{ DATASET : "explicit IDs or whole workspace"
  DATASET ||--o{ VERSION : "pins business input"
  CONNECTION ||--o{ LOCATION : "authorizes path and purpose"
  APP ||--o{ REQUEST_ACTIVITY : "acts as application"
  DEVICE_SESSION ||--o{ REQUEST_ACTIVITY : "acts as person"
  REQUEST_ACTIVITY ||--o| JOB : "accepted submission starts"
  JOB ||--o{ ARTIFACT : "produces when ready"
```

### 5.1 请求主体与审计记账规则

请求主体严格二选一：`actor_type = person` 记录 `account_id` 与 `device_session_id`；`actor_type = application` 记录 `app_id` 且 `operator_id = null`（严禁将应用创建人填充为无人值守作业的操作人）。管理员创建、修改或吊销应用时另以本人记 `operator_id` 与受影响 `app_id`。每次调用生成独立 `request_id`；仅在实际受理异步长任务后分配 `job_id`。

| 领域对象 | 核心持久化字段与不变量 | 状态流转 |
|---|---|---|
| `LoginRequest` / `DeviceSession` | `request_id`、`account_id`、`workspace_id`、`mode`、设备标识、权限上限、TTL 与单次消费标记；`DeviceSession` 独立记录授权时间与最近活跃时间 | `PENDING → APPROVED / REJECTED / EXPIRED`；会话 `ACTIVE → LOGGED_OUT / REVOKED` |
| `ApiApplication` / `CredentialVersion` / `ApplicationGrant` | `app_id`、稳定 `client_id`、`creator_id`、`workspace_id`、`scope_mode`（`selected` / `workspace`）、`dataset_ids[]`、`actions[]`、`expires_at`、状态；凭证仅保存单向哈希校验摘要 | `ACTIVE ↔ DISABLED`；`EXPIRED`；`REVOKED`（不可逆终态） |
| 令牌与预签名下载地址 | 短期 Bearer Token 绑定主体、受众与 TTL；每次业务调用重检实时权限，不信任过期快照 | 换票、业务鉴权、媒体签发三步解耦，敏感凭据永不入审计日志 |

### 5.2 全站唯一 CLI、Python SDK 与 `/v1/` REST 契约示例

全站统一安装包为 `pip install tars-sdk`，唯一 Python 客户端为 `from tars import Client`（通过 `TARS_API_URL` 与 `TARS_API_TOKEN` 环境变量配置），所有 REST 端点强制使用 `/v1/` 前缀，所有异步作业统一通过 `GET /v1/jobs/{job_id}` 与 `GET /v1/jobs/{job_id}/errors` 追踪状态机（完整 6 类长任务状态机与错误码表见 [foundation.html#async-jobs-contract](foundation.html#async-jobs-contract) 与 [reference.html#sdk-openapi-contract](reference.html#sdk-openapi-contract)）。

```sh
# 1. 个人 CLI 交互登录与状态查询
tars login                         # 本机浏览器 PKCE 确认
tars login --device                # 远程终端一次性设备码确认
tars auth status                   # 核对当前账号、工作空间与设备会话状态
tars logout                        # 结束当前设备 CLI 与同机 SDK 会话

# 2. 统一 CLI 数据入库、受控导出与测试集回归评估
tars ingest \
  --dataset ds_road_202611 \
  --version V1.1 \
  --subset day \
  --mode add \
  --conflict-policy skip_existing \
  --file ./manifest.jsonl \
  --dry-run

tars export \
  --dataset ds_road_202611 \
  --version V1.0 \
  --subset day \
  --splits train,val \
  --exclude-splits test \
  --format coco_yolo_manifest \
  --out ./tars_ds_road_202611_V1.0_train

tars eval compare \
  --dataset ds_road_202611 \
  --subset day \
  --split test \
  --truth gt_detections \
  --candidate pred_ext_v2
```

```python
# 3. 统一 Python SDK 客户端（pip install tars-sdk）
import os
from tars import Client

client = Client(
    base_url=os.environ["TARS_API_URL"],
    api_token=os.environ["TARS_API_TOKEN"],
)

# 写入草稿（支持 dry_run=True 预检与 Idempotency-Key 幂等提交）
draft = client.dataset("ds_road_202611").draft("V1.1")
check = draft.ingest(
    subset="day",
    manifest_uri="s3://fleet-raw/drive_lake/pairs.jsonl",
    storage_connection_id="conn_s3_fleet_prod",
    conflict_policy="skip_existing",  # skip_existing | overwrite_non_truth | append_annotations
    dry_run=True,
)
assert check.ok, check.summary
job = draft.ingest(
    subset="day",
    manifest_uri="s3://fleet-raw/drive_lake/pairs.jsonl",
    storage_connection_id="conn_s3_fleet_prod",
    conflict_policy="skip_existing",
    idempotency_key="ingest-road-20261227-01",
)
print(job.wait().summary)
```

```http
# 4. 统一 /v1/ REST OpenAPI 契约（OAuth 换票 → 草稿/上传/入库 → 统一作业轮询 → 受控导出）
POST /v1/oauth/token
Authorization: Basic <base64(client_id:client_secret)>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
# → 200 {"token_type":"Bearer","access_token":"<short-lived>","expires_in":900}
# → 401 {"code":"ERR_TOKEN_EXPIRED","message":"invalid_client or expired credential"}

POST /v1/datasets/ds_road_202611/drafts
Authorization: Bearer $TARS_API_TOKEN
{"from_version":"V1.0","note":"nightly-intake"}

POST /v1/uploads/init
Authorization: Bearer $TARS_API_TOKEN
{"file_name":"manifest.jsonl","size_bytes":1048576,"sha256":"<hex>"}

POST /v1/datasets/ds_road_202611/versions/V1.1/ingest-jobs
Authorization: Bearer $TARS_API_TOKEN
Idempotency-Key: ingest-road-20261227-01
{
  "subset": "day",
  "storage_connection_id": "conn_s3_fleet_prod",
  "conflict_policy": "skip_existing",
  "dry_run": false,
  "manifest_uri": "s3://fleet-raw/drive_lake/pairs.jsonl"
}
# → 202 {"job_id":"job_ing_9042","status":"QUEUED","idempotency_replayed":false}

GET /v1/jobs/job_ing_9042
Authorization: Bearer $TARS_API_TOKEN
# → 200 {"job_id":"job_ing_9042","type":"import","status":"PARTIAL_FAILED","counts":{"submitted":1000,"succeeded":998,"skipped":0,"failed":2}}

GET /v1/jobs/job_ing_9042/errors
Authorization: Bearer $TARS_API_TOKEN
Accept: application/x-ndjson

POST /v1/exports
Authorization: Bearer $TARS_API_TOKEN
Idempotency-Key: export-cs-20261227-01
{
  "dataset_id": "ds_cs_202610",
  "version": "V1.0",
  "subset": "zh",
  "exclude_splits": ["test"],
  "format": "jsonl_manifest",
  "include_annotations": true,
  "include_assets": false
}
# → 202 {"job_id":"job_exp_3108","status":"QUEUED"}
```

## 6. 核心验收不变量

| 验收编号 | 触发场景 | 预期结果（服务端强约束） |
|---|---|---|
| A1 | 本机 PKCE 确认；远程设备码错码、拒绝、过期后重新确认 | 仅有效请求的一次本人确认生成 `DeviceSession`；已消费/过期码拒绝复用 |
| A2 | 双设备授权后解除单台设备 | 仅被解除设备的 CLI / SDK 会话失效返回 `401`；另一台设备、Web 登录与历史任务不受影响 |
| A3 | 应用以 `dry_run=true` 预检再携 `Idempotency-Key` 提交入库；对越界路径、已发布版、跨空间或未授权集重试 | `dry_run` 零写入；重复键同载荷重放原 `job_id`，同键异载荷返回 `409 ERR_IDEMPOTENCY_CONFLICT`；越权或直写发布版返回 `403` / `409` |
| A4 | 仅获 `manifest` + `annotations` 权限的应用请求导出清单与下载原始录音 | 清单与授权标注按固定版本交付；请求原始媒体返回 `403 ERR_PERMISSION_DENIED`，且清单不含预签名 URL |
| A5 | 短期令牌到期与 `Client Secret` 轮换（24 小时重叠期） | 令牌过期后用有效凭证换取新票；轮换保持 `client_id` 稳定，24 小时后旧版凭证自动失效 |
| A6 | 撤权、停用或吊销应用后查询既有导出产物或发起新调用 | 立即拒绝新换票、新业务请求与新下载地址签发；吊销进入不可逆只读终态并完整保留审计日志 |
