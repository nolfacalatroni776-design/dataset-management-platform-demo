# Tars 个人设备登录、OAuth 应用授权与 API / CLI 访问规范

## 1. 选择身份

个人开发机用本人会话，CI、训练和定时任务用独立应用。两种身份分开配置，应用无需创建人在线。每次请求都核对令牌受众、有效期和实时授权，权限不足即拒绝。

## 2. 个人设备会话

| 操作 | 确认与失效条件 |
|---|---|
| `tars login` | 本机浏览器核对账号、工作空间、设备及权限范围；回调校验 state 和 PKCE code_verifier。确认前不建会话，短时请求只能消费一次。 |
| `tars login --device` | 远程终端显示验证地址、一次性码与到期时间，按指定间隔轮询。可信浏览器输入码并核对同样四项。错码不签发；拒绝、过期或已消费须重发。 |
| `tars auth status` | 显示账号、空间、设备，不续权。同机 SDK 从安全存储复用会话。权限取批准上限与当前成员权限的交集，跨空间须重新确认。 |
| `tars logout` | 结束本机 CLI 和 SDK 会话。也可从个人中心 → 账号安全 → 已授权设备按设备、空间、授权及最近使用时间定位并解除。新请求立即返回 401 ERR_TOKEN_EXPIRED，其他设备、网页、独立应用和历史任务不受影响。 |
| 云存储委托与分片 | 仅记主体、用途、范围和失效时间，不存明文。最多 10,000 片，续签后仅重试失败片，按片号提交全部 ETag。 |
| 历史上传凭证 | 有记录才显示名称、空间、登记日期和状态，仅本人可逐条撤销。禁止新增、复制或回显；撤销不创建会话或应用。 |

## 3. 应用登记与轮换

在「集成管理 → API 访问」查看名称、状态、范围、有效期与最近使用（无记录显示“尚未使用”）。详情另列 client_id、创建人和时间、授权集合、凭证版本及调用成败。

仅 Owner 可管理。名称去首尾空格后空间内唯一；默认指定非空数据集列表，全空间须明确确认。至少一项操作、未来到期日。修改名称、范围、操作和期限时与创建一样逐集逐项复核可授权限，缩权下次请求生效。创建人、空间、client_id 不可改。

| 事件 | 换票与业务请求 |
|---|---|
| 创建或换票 | Client Secret 仅当次可见，仅存单向摘要。OAuth 2.0 Client Credentials：POST /v1/oauth/token，Basic base64(client_id:client_secret)，表单 grant_type=client_credentials。先验应用和凭证版本，返回 Bearer access_token 与 expires_in；过期返回 401，用有效凭证重换。 |
| 轮换 | 保持 client_id，新 Secret 仅显示一次。新旧版本重叠 24 小时，可同时换票，期间禁止再次轮换。届满旧凭证失效；已发令牌仍受自身 TTL 和当前授权限制。 |
| 停用 | 立即拒绝换票和已发令牌。可编辑、查审计；未过期可启用，不补跑。 |
| 过期 | 停止换票与业务请求，轮换无效。只可查看历史或由 Owner 延期；延期仍检查停用状态。 |
| 吊销 | 永久拒绝，终态只读，保留审计和既有产物。重新接入须新建应用。 |

## 4. 权限矩阵

应用仅限已授权空间、数据集与操作；管理应用不授予数据权。下表对比两种最小授权，额外权限须单独申请。

| 动作 | 个人 CLI / SDK | 入库应用 import | 交付应用 manifest + annotations |
|---|---|---|---|
| 管理应用或成员 | Owner 且在可授范围 | 拒绝 | 拒绝 |
| 提交入库 | 执行权和目标集管理权 | 可写草稿及已授权存储连接 | 拒绝 |
| 导出清单 | 版本读权和导出权 | 拒绝 | 固定发布版，限获准划分 |
| 附标注 | 另验标注层读权 | 拒绝 | 锁定任务与结果版本，缺 annotations 拒绝整次请求 |
| 下载原件 | 文件读权、下载权和来源授权 | 拒绝 | 缺 raw 则拒绝，清单不签发原件地址 |
| 查询作业 | 可见所属空间和数据集 | 重检授权 | 重检授权 |
| 下载既有产物 | 复查来源版本及文件权 | job_id 不授予下载权 | 复查当前授权 |

越权或存储路径越界返回 403 ERR_PERMISSION_DENIED / ERR_STORAGE_UNTRUSTED；不可见作业返回 404 ERR_JOB_NOT_FOUND，不泄露名称。forbidExport 返回 403 ERR_EXPORT_FORBIDDEN，医疗影像缺脱敏声明拒绝交付。撤权立即停止新签发，既有短链接可能有效至到期。

## 5. /v1/ 接口与审计

授权与访问事件持续写入；范围 3 开放审计日志查询与导出。

### 5.1 身份与记录

每次请求独立 request_id。actor_type 为 person 时记 account_id、device_session_id；application 记 app_id、operator_id = null。管理操作另记本人 operator_id 和受影响 app_id。日志不存密钥、令牌或签名地址。

LoginRequest 记录账号、空间、模式、设备、权限上限、TTL 和消费标记：PENDING → APPROVED / REJECTED / EXPIRED。DeviceSession 记录授权及最近活跃时间：ACTIVE → LOGGED_OUT / REVOKED。

ApiApplication 记录 app_id、client_id、creator_id、workspace_id、expires_at 和状态（ACTIVE ↔ DISABLED、EXPIRED、REVOKED）。CredentialVersion 按版本校验，ApplicationGrant 记录 scope_mode（selected / workspace）、dataset_ids[] 和 actions[]。

### 5.2 请求顺序

| 步骤 | 契约 |
|---|---|
| 建草稿 | POST /v1/datasets/{id}/drafts，指定 from_version，获取 draft_version 和 draft_revision。 |
| 本地分片 | POST /v1/uploads/init 提交 file_name、size_bytes、sha256；按返回地址 PUT 各片，再 POST parts（part_number、etag）换取暂存 manifest_uri。 |
| 入库 | POST /v1/datasets/{id}/versions/{vid}/ingest-jobs：subset、manifest_uri、storage_connection_id（桶）、expected_draft_revision、conflict_policy（skip_existing / overwrite_non_truth / append_annotations）。dry_run=true 零写入；直写发布版或修订冲突返回 409。 |
| 导出 | POST /v1/exports：dataset_id、version、subset、exclude_splits、format、include_annotations、include_assets。训练只选 train / val，排除 test。 |
| 跟踪 | 受理后返回 202、job_id。GET /v1/jobs/{job_id} 查状态和计数，GET /v1/jobs/{job_id}/errors 取 NDJSON 错行。仅重试 retryable=true 的失败行。 |

异步提交带 Idempotency-Key；24 小时内同键同载荷重放原 job_id，异载荷返回 409 ERR_IDEMPOTENCY_CONFLICT。失败不创建成功作业。[状态与错误码](foundation.html#async-jobs-contract)

CLI：tars ingest --dry-run、tars export、tars eval compare。Python：pip install tars-sdk，from tars import Client，应用使用 TARS_API_URL 和 TARS_API_TOKEN。[SDK 与 CLI 示例](reference.html#sdk-openapi-contract)

## 6. 验收边界

A1 过期码与重复确认不发会话；A2 双设备解除一台，仅该台失效；A3 预检无写入，幂等重放不重复入库；A4 交付授权不可下载原件；A5 轮换满 24 小时旧密钥不可换票；A6 吊销后拒绝新调用与签发，审计可查。
