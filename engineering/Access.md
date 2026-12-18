# #90｜个人设备登录与应用 API 访问（一期）

产品详设与本地 PRD 修订稿，2026-12-15。三份基线原文保留。本稿定义新行为；下文接口是研发设计示例，演示中不安装 CLI、不访问真实系统、不签发可用凭证。

## 1. 谁从哪里开始

| 要解决的问题 | 实际入口与操作 | 得到什么 |
|---|---|---|
| 采集员在笔记本或远程机使用已有账号 | 从终端发起 `tars login` 或 `tars login --device`；在浏览器核对后批准。个人中心 → 账号安全 → 已授权设备用于回看和解除 | 这台设备独有的用户会话，CLI 与本机 SDK 可共用；其他机器不会获得它 |
| 道路夜间作业无需人工登录 | 本空间内置 Owner 在集成管理 → API 访问创建「道路采集」；调用方保存一次可见的 Secret，机器换票后向道路草稿提交固定批次 | 独立应用身份、一份导入任务。创建人的个人设备可以退出，不改变应用身份 |
| 客服交付要清单与标签，不交原始录音 | Owner 为「客服分析」只选客服数据集、导出清单与导出标注；应用指定已发布版本和 `zh` 子集 | 固定范围的清单包及导出任务；单个原件下载另行鉴权，本例拒绝 |

CLI、SDK、API 是调用渠道，文件、客户连接才是数据来源。应用不是成员，不占用成员角色来表达操作集合；一、二期成员只用内置角色，自定义成员角色属三期，不是本功能依赖。无新增一级导航。普通页仅呈现当前值、原因和下一步；案例、命令教学、流程复盘在功能讲解或程序化导入帮助展示。

## 2. 个人设备与历史上传凭证

| 时点 | 用户动作与判断 | 状态、输出与异常 |
|---|---|---|
| 本机发起 | CLI 建立短时单次请求，唤起浏览器；未登录先完成平台登录，再核对账号、空间、设备和所请求权限。回到终端前不需要复制 Token | 等待确认期间不创设备会话；同一请求最多消费一次。生产本机回调与此次请求及发起客户端绑定 |
| 远程发起 | 无浏览器的终端展示验证位置、一次性用户码和到期时间。用户另开可信浏览器，输入终端显示的码，核对同样四项并确认 | 待确认时终端按约定间隔等待。验证码错误不授权，可在原有效期内纠正；拒绝、到期、已消费只允许重新发起。仅持有可见设备码不构成授权 |
| 成功使用 | 终端报告当前账号、空间和设备；SDK 从本机用户授权上下文取会话。检查当前状态不会延长或扩大授权 | 每个请求按当前成员、工作空间、数据集权限与动作重检。批准时授予的上限与当前用户权限取交集；身份或空间变化须重新确认 |
| 退出或解除 | 本机退出结束此 CLI 及复用会话的本地 SDK；本人从安全页按设备、空间、授权日期和最近使用确定要解除的那台，确认影响后解除 | 所选设备的新请求均拒绝；其他设备、Web 登录、独立应用不变。再次使用须重新登录；不能用解除自动删除既有上传或工作记录 |
| 历史兼容 | 检测到旧记录才显示兼容区，列名称、空间、已知日期和状态；缺失信息展示未记录 | 旧有效记录由本人逐条撤销；不新增、复制、恢复明文、不自动删除或转换为设备／应用。旧注册表接收器只有同步撤销后才认识本地变更；不能把界面撤销说成所有历史离线接收器实时失效 |

生产 CLI 细节：本地回调校验本次请求关联信息，远程终端仅凭本次请求的私有轮询凭据获取结果；服务端限制尝试频率、请求过期并消费一次。授权数据使用系统安全存储；状态、日志、URL、命令历史、导出不落令牌或 Secret。Demo 只模拟确认、状态和解除，不从浏览器回调安装程序，也不驱动历史接收器。

## 3. 应用登记、分项授权与到期

1. 在当前空间打开 API 访问，列表显示名称、状态、授权范围、有效期与最近使用；选择一条后显示 Client ID、创建人、创建时间、当前授权、凭证版本以及本应用的成功/失败活动。未使用显示“尚未使用”；列表没有明文或再次展示按钮。
2. 创建需填名称、目标数据集范围、至少一项操作、未来到期日。保存时去除名称首尾空白，同一空间内不能重名。默认选择指定数据集；空名单拒绝。全空间需明选，提示覆盖本空间当前和以后符合条件的数据集；服务端逐请求重检。逐数据集与逐操作均不得超过管理者可授范围；界面禁选不代替服务端检查。普通成员、访客不能创建、查看密钥、改授权或管理成员。
3. 成功创建只展示一次 Client ID / Client Secret。Client ID 是公开标识，Secret 仅供调用方安全保存；关闭后详情只展示 Client ID、版本和生命周期。生成失败不新增应用。应用直接使用 OAuth Client Credentials，不增设一组平台 AK/SK。Secret 不写详情、URL、日志、浏览器持久化、导出的文件或说明样例。
4. 编辑可改名称、名单／全空间、操作和有效期，不能修改 Client ID、创建人或把应用转到另一空间。保存前重验当前授权。编辑前后历史按发生时的快照保留，缩减权限对下一次操作立即生效。旧弹窗在管理者权限改变后不可继续提交。

| 状态或事件 | 能做什么 | 下一次身份交换及业务请求 |
|---|---|---|
| 启用且未过期 | 有权者可编辑、查看活动、轮换、停用、吊销 | 先验应用与凭证，再按本次请求检查资源、范围和操作 |
| 令牌到期 | 同一应用持仍有效的凭证再换短期令牌；不改 Client ID/Secret，不延长应用到期日 | 旧令牌拒绝；新令牌也不能超过应用当前的业务授权 |
| Secret 轮换 | 同 Client ID 创建新版本，原文仅当次展示；新旧版重叠 24 小时，重叠期不能再轮换。部署新版本并验证换票后淘汰旧版 | 重叠期后旧凭证不再换票。轮换本身不等于令牌到期；已发令牌仍受自身到期和实时应用状态、范围约束 |
| 停用 | 编辑、查看历史；未过期可启用。重新启用不补跑失败任务 | 停用期间既拒绝换票，也拒绝用旧令牌发起的业务请求 |
| 应用到期 | 到期日过后即为过期，取具体空间约定日期边界；可编辑有效期。延长后仍要检查原停用状态 | 到期不能换票或执行请求；凭证轮换不能绕过到期 |
| 吊销 | 确认明确应用、空间、后果；进入只读终态，保留审核记录。再接入需新建身份 | 不可恢复、不可继续换票或调用；已完成导入与导出任务不删除 |

## 4. 请求权限矩阵

本期冻结契约的内置管理角色为 **Owner**。管理应用的资格不等于获取数据的资格；管理请求按操作人的可授范围检查，机器业务请求按应用授权检查。生产调用不要求创建者在线。Demo 控制台的操作者需要管理权才能扮演机器调用者，不应把该控制台前置条件变成生产应用的身份。

| 动作 / 生效对象 | 个人 CLI、同机 SDK | 道路采集 `road` | 客服分析 `support` | 缺条件的结果 |
|---|---|---|---|---|
| 管理应用或成员 | 应用管理要求本空间 Owner + 可授范围；设备登录本身不扩权 | 不允许 | 不允许 | 拒绝，不产生授权变更 |
| 确认导入道路草稿 / `day` | 当前成员可执行且有道路草稿管理权 | 允许：`import` + 道路集 + 可写草稿 + 可读来源 + 可用目标 | 拒绝 | 未授权拒绝；目标或存储不可用显示具体原因。失败不生成成功任务 |
| 导出客服已发布 V1.0 / `zh` 数据清单 | 当前成员可读此发布版且具备导出操作 | 拒绝 | 允许 `manifest` | 权限不足不创建包；草稿不能作为本例交付版本 |
| 在清单内包含有权的标注 | 原清单条件 + 标注记录可读 | 拒绝 | `manifest` + `annotations`，固定任务／结果版本 | 请求标注但缺权则拒绝并给出取消勾选的下一步，不能静默丢掉标注 |
| 单资源取得原文件 | 当前成员对资源可读、可下载，来源允许读取 | 拒绝 | 拒绝：没有 `raw` | 不签地址，也不把已签 URL 塞入清单；有 `raw` 的应用仍须满足来源范围 |
| 换到另一个空间或未授权数据集 | 按本人在目标空间重新登录／校验；本设备会话不能跨空间复用 | 拒绝 | 拒绝 | 不返回目标数据；对无法浏览的对象避免泄露名称或内容 |
| 下载已有清单产物 | 当前读权、导出权限、产物就绪；含标注时仍需有权 | 道路身份不因知道任务号而拥有下载权 | 核原应用、产物所属数据集、版本、固定内容及当前权限 | 拒绝新签地址；老的交付记录保留 |

对象存储还要满足连接未停用、授权位置匹配、读写用途验证通过。导入读取来源须有读权，写目标需写与写后读权限；引用既有文件不能转授权。**一期包只含各子集的 CSV/JSONL、必带的 `manifest.json`、`dataset_card.md` 和所选有权标注（按导出约定写入数据记录）。** 资源值是受控引用／标识，不是原文件，也不是可绕过授权的下载 URL。原文件在资源详情或独立 API 按单资源授权获取。签新地址逐次鉴权；提供方已签的短时下载地址可能持续到自身到期，除非提供方另行作废。已完成的下载无法收回；需要即时切断时走每次鉴权的下载代理。

## 5. 对象、关系与研发接口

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
  REQUEST_ACTIVITY ||--o| TASK : "accepted submission may start"
  TASK ||--o{ ARTIFACT : "produces when ready"
```

请求主体二选一：`actor_type=person` 记录用户与设备；`actor_type=application` 记录 `app_id`，无人值守调用的 `operator_id=null`。管理者新建、改授权等操作另以本人记 `operator_id`、受影响 `app_id`；演示控制台如记录发起模拟的人，单列 `simulated_by`。不可把创建人当机器人调用的操作人。`request_id` 定位每次成败；`task_id` 只在实际接受异步作业后产生。来源类型、渠道 Web/SDK/CLI/API 分列。任务与请求保留空间、目标数据集/版本/子集、固定输入、时间、操作、鉴权结果与失败原因；不写 token、secret、用户码或签名 URL。

| 对象 | 稳定标识、必须保存的业务关系 | 生命周期／操作 |
|---|---|---|
| 登录请求／设备会话 | 请求 ID、请求绑定的用户、空间、模式、设备、权限上限、到期与一次消费状态；设备会话另有独立 ID、授权／最近使用时间 | 待确认 → 拒绝、到期或确认；设备会话 → 已退出或已解除 |
| 应用、授权、凭证版本 | `app.id`、稳定 `clientId`、`creator`、`workspace`、`all` 或 `datasetIds`、操作集合、`expiresOn`、状态；凭证版本、创建与失效时点。保存可验证证明，不保留可回显的原文 | 编辑与凭证轮换分别记事件；应用停用可逆、吊销终态 |
| 已发令牌／下载地址 | 令牌绑定主体、受众、到期；新请求不能只相信签发时的权限快照。产物签发记录只留产物、发生时间、到期等元信息 | 令牌交换、业务授权、签发下载地址是三件事；均不把敏感值记入审计 |
| 旧凭证 | 保留原记录 ID、原归属、名称、已知历史状态及日期 | 只读兼容与撤销；不派生新身份 |

下面只描述请求与决策，非可调用服务。标识均为演示值；`<…>` 表示由客户端安全提供，不打印。生产令牌时长由服务端声明，讲解的 15 分钟令牌、5 分钟下载地址是独立演算刻度，不是平台 SLA。

```text
个人：tars login                         → 浏览器确认 / 本机完成
远程：tars login --device                → 等待终端显示的一次性设备码 / 本人确认
已确认：本机 SDK 从同一用户会话取身份     → 提交前仍然检查当前数据集权限
状态：tars auth status                   → 核对当前账号、工作空间及本设备状态
退出：tars logout                        → 结束该台设备会话

POST /oauth/token
Authorization: Basic <由调用方运行时提交应用凭证>
Content-Type: application/x-www-form-urlencoded
grant_type=client_credentials
→ 200 {"token_type":"Bearer","access_token":"<仅返回调用方>","expires_in":900}
→ 401 invalid_client（凭证不匹配，或旧版已过重叠期）

POST /datasets/ds_road_202611/imports/prepare
Authorization: Bearer <短期令牌>
{"workspace":"数据研发中心","version":"draft","subset_id":"day",
 "source":{"connection_id":"SRC-legacy-v1:access90-road","location_id":"<该连接已授权位置>","path":"drive_lake/pairs.jsonl"}}
→ 200 {"prepared_id":"prep-road-01","checked":true,"writes":0}
POST /imports/prep-road-01/confirm        → 重检当前权限、草稿、固定来源、位置授权
→ 200 {"task_id":"IMP-DEMO-01","status":"queued"}
GET /tasks/IMP-DEMO-01                   → 有权才返回同一任务及实际结果

POST /exports
{"workspace":"数据研发中心","dataset_id":"ds_cs_202610","version":"V1.0",
 "subset_ids":["zh"],"format":"jsonl","include_annotations":true,"include_assets":false}
→ 202 {"task_id":"EXP-DEMO-01","status":"queued"}
GET /tasks/EXP-DEMO-01                    → ready 时带 artifact_id
POST /artifacts/<产物ID>/download         → 复核 manifest；含标注另验 annotations
POST /resources/<原始录音ID>/download     → 403 action_not_granted；不返回地址
```

研发错误建议：身份不可用／短期令牌到期 → 401 并提示重新登录或换票；空间、数据集、操作越权或来源授权不足 → 403，不泄露对象细节；目标状态、预检快照变化 → 409，要求重新预检；授权或凭证重复提交 → 按请求 ID 返回既有结果或拒绝重复消费。OAuth/auth API 的真实路径、SDK 方法名、令牌时长、服务端存储和历史接收器同步机制须以发布接口为准。

## 6. 三份本地 PRD 可直接采用的修订段

以下只替换列出的段或添加一句；不改旧任务、无关段、图片、批注、匿名公开规则。储存和导入两份基线是带 JSON 包装的本地文档快照，定位的是 `data.document.content` 解码后的正文标题／原句。这里没有写回线上文档。

### A. 《数据存储 PRD｜v2.23》

**功能清单 →「程序化访问、权限与审计」**，将“生成或吊销限定范围的凭证”替换为：

> 个人设备通过浏览器确认后访问；后台服务在「集成管理 → API 访问」登记应用、限定范围与操作。客户对象存储连接单独保管提供方凭证。记录操作主体、渠道、目标及成败。

**§2.2 角色与权限**，将“客户连接凭证保存后只显示名称、状态和到期时间。平台对象访问凭证在生成时展示一次，并支持吊销。”整段替换为：

> 客户存储连接凭证仅在原连接中维护；保存后展示名称、状态和到期信息。平台的个人程序化访问通过已授权设备建立，后台访问通过本空间应用身份建立。内置 Owner 在其可授范围内管理应用；应用 Secret 仅在创建或轮换成功当次展示，之后不能恢复原文。应用不得取得成员管理权或客户存储的原始凭证。

**§2.3.4 资源操作与目录同步**，仅替换“程序化访问”段中从“用户可生成只读或读写凭证”至“相关凭证失效”的句子，保留原有对象操作及 S3 网关交付边界：

> 个人 CLI 或本机 SDK 使用已确认的设备会话；机器以应用凭证换短期访问令牌。平台按本请求的空间、资源和具体动作重新鉴权，应用凭证不替代客户存储授权，也不额外签发平台 AK/SK。本期应用可授权的操作见 API 访问，已有对象操作不因登记应用而自动开放。

**§2.3.5 审计与下载**，在“下载加速”段后增加：

> 获取原文件是独立下载操作。签发前校验当前身份、资源下载权、来源连接及路径；不把签名地址写入清单和审计。撤权后不再签发新地址。先前签发的来源地址可能在自身有效期内继续访问，除非来源侧另行作废；需要立即切断每次读取时使用鉴权代理。

**§2.4.2 验证与使用**，在“没有目录浏览权限时”段后增加：

> 调用方只提交连接标识、已授权位置和该位置内的路径。应用授权与存储授权同时满足才能读取或写入；连接已停用、路径越界、来源读或目标写后读验证失效时返回对应原因，不回显提供方凭证。

### B. 《数据导入需求说明｜v1.27》

**§1.3 支持的提交方式**，将“程序化入口：SDK、CLI、API”行的行为与边界两列替换为：

> 行为：个人 CLI 发起本机浏览器授权或远程设备码授权，本机 SDK 可复用其会话；无人值守任务使用本空间应用凭证换短期令牌。两者均声明目标、来源与字段关系，经准备检查和再次确认提交。
>
> 边界：程序化只是渠道，不是第四种来源。服务端按当前主体检查数据集、导入操作、目标草稿、来源授权、容量、字段和重复提交。客户本地路径须先上传；客户存储仅引用已登记连接和授权位置。

**§4.2 导入任务与数据集可见范围**，保留原句“导入任务继承目标数据集的可见范围”，其后增加：

> 个人请求关联用户和设备；应用请求关联独立应用身份，不把应用创建人记为日常操作人。任务查询、失败明细、重试及报告下载逐次验权；知道任务编号不增加可见范围。

**§5.11.1 页面布局与默认视图、§5.12.2 默认列与操作**，将字段“发起人”改为“发起主体”；§5.12.2「发起信息」一行替换为：

> 个人任务显示用户；自动化任务显示应用名称。渠道单列 Web／SDK／CLI／API，不与来源类型合并。详情可查请求编号、创建与更新时间；发生人工管理动作时另查实际操作人，不能用应用创建人填充无人值守请求。

**§5.13.1 入口与页面组织**，在“默认选择用户最近使用的标签”段后增加：

> CLI 标签先说明 `tars login` 和 `tars login --device` 的区别及本人确认步骤；SDK 标签说明复用本机用户会话，后台程序则使用应用身份。API 标签说明应用凭证换短期令牌，在请求头使用该令牌。普通个人中心不提供生成、复制令牌、关联注册表或发起登录的按钮。帮助页不执行真实命令。

**§5.13.2 带入内容与边界提示、§5.13.3 发起后的页面结果**，分别在原末段后增加：

> 准备结果只回预检编号、固定输入和问题；不创建任务，不展示任何秘密。来源、授权位置、映射或目标变化使预检失效。
>
> 确认时再次检查应用或本人授权；未通过返回请求编号和原因，不伪造执行任务。已接受才返回同一个实际任务的编号与按当前用户可打开的详情。授权恢复不自动重跑原失败调用。

### C. 《数据集管理 PRD｜v3.29》

**§3.1.1 数据集管理权限与访问权限**，在既有用户权限表之后增加（不把用户访问权限改成应用的隐式全权）：

> 应用不是成员。应用访问既受当前空间和数据集的授权边界约束，也受单列操作约束：导入、导出清单、导出标注、下载原始资源分别配置。指定范围按 dataset_id 生效；全空间须明确授权。应用只有导出清单权限时不能导出标注或下载原件。创建人的成员角色或其个人设备不是运行凭证。

**§5.2.7 导出数据、§6.5.8 导出配置、检查与结果**，在前者“导出范围与内容”表后、后者“资源原文件”行说明末尾追加：

> 程序化导出成功后，任务保存归档返回的包 ID。「查看导出包」打开「文件与导出」，先沿用当前部署、空间、导出权与版本可读性筛选，再按包 ID、任务号、数据集、版本和子集定位。历史任务未记录包 ID 时，按原任务号和上述范围唯一匹配；已记录的 ID 不匹配时不得降级。加载期间不展示其他文件，无法唯一定位时提示核对任务号或权限。「查看全部文件」解除定位。下载沿用原调用身份和当前授权校验。
>
> A successful programmatic export records its archive ID. View export package opens Exports within the current deployment, workspace and readable releases. Match the package ID, job, dataset, release and subset. Only legacy jobs without an archive ID may match by job and scope alone. Show no unrelated files while loading or when the match is missing or ambiguous. View all files clears the filter. Download checks the original caller and current grants again.

> 应用导出以固定版本、子集及请求成员为范围；清单包中的原始及系统字段依原规则导出，资源字段保留受控 URI 或标识。清单需要 `manifest`，附标注另需 `annotations` 及对应记录可读。单资源原件下载需要 `raw` 和来源授权；本期清单不会打包原文件或附签名地址。取已有产物也按实际包所含内容重新验权。

**§5.6 核心操作的 OpenAPI**，仅替换“身份与权限”段落中登录调用部分，保留同段匿名公开、会话边界与凭证不入日志原意：

> 个人 CLI／本机 SDK 用浏览器或设备码确认后的会话，按当下成员、数据集和动作权限访问。无人值守调用通过 Client ID / Client Secret 换短期令牌，以应用身份访问其空间内被授予的数据集及操作。读清单、附标注、下载原件不相互授予权限。每次请求检查当前状态和范围；操作或数据集被收回、停用、过期或吊销均约束后续请求。匿名公开访问仍依 §3.1.1，仅限公开内容；不得用匿名回退扩大应用授权。

**§6.5.11 导入交接与 API 使用**，将“API 抽屉展示当前版本……”段替换为：

> API 抽屉展示当前数据集、版本、子集／split、分页和固定身份查询。个人 SDK 示例复用本机登录会话，后台示例使用短期令牌占位符；应用账户不展示 Secret 或客户存储凭证。说明只复制示例、不执行调用。程序化导入转到现有帮助；原文件下载与已发布清单导出分别说明。外部计算产出通过新增数据流程写入，平台模型预标注仍由独立任务生成结果；读取、统计及导出固定实际任务记录。

## 7. 主线挂接与旧文案替换位置

| 基线文件／入口 | 目标改法及双语口径 |
|---|---|
| `src/foundation/Profile.jsx`，安全页签和 `{can('run') && …}` 旧签发区域 | “账号安全与 CLI 令牌 / Security & CLI Tokens” → “账号安全 / Account security”；保留改密码；新“已授权设备 / Authorized devices”与历史区替代名称、签发、复制和注册表控件。旧 `area=tokens` 深链兼容落安全页，不生成新令牌 |
| `src/foundation/Settings.jsx` 安全与访问；`src/foundation/guide.js`；`src/product/i18n.jsx` | “管理个人 CLI Token / Manage personal CLI tokens” → “查看已授权设备 / View authorized devices”；删除教用户生成、复制、关联授权文件的活动入口和实时说明，旧记录撤销仍能定位 |
| `src/specs/profileDetails.mjs` 的 `PRF-TOKENNAME-01 / ISSUE / COPY / REGISTRY / CLIHELP / REVOKE`、`workspacePages.mjs` 旧文案；全局命令和引导 | 旧签发功能不作为现役讲解；保留账号安全页、历史读取和撤销语义。搜索旧“令牌/Token/Registry File”提示，区分新接入与明确标记的兼容说明；不要把 Hugging Face、模型厂商或存储连接的凭证文本一并改掉 |
| `public/tools/tars-cli` 与 `public/tools/README.md` | 原工具提供 `bag / serve / upload`，接收器可使用固定环境凭证或按次读旧注册表；它不实现 `tars login`。如保留交付，标明“历史本机适配器 / Legacy local adapter”，不从新设备或应用界面拉起。不要让新讲解触发旧接收器、上送对象或替换旧授权文件 |
| `src/importflow/index.jsx` 的 `screen==='program'`、`SetupPages.jsx` 的 `ProgramPage`、`src/ApiReadPanel.jsx` | “Client(api_key=…)”换为本机已授权 SDK 上下文或机器换取的短期令牌；`orient import` 帮助与新 Tars 身份入口统一。`include_assets` 不写成一期包可带原文件。`src/integrations/usageCode.js` 的 bearer 环境变量只描述短期令牌，不长期保存客户 Secret |
| `src/integrations/Integrations.jsx`、集成页签、工作台导航 | 新“API 访问 / API access”置于既有集成管理；与对象存储连接、下游平台集成的密钥和使用记录分开。无额外一级导航 |
| `src/journeys/lifecycle/Access.jsx` 与 `src/journeys/Shell.jsx / Brief.jsx` | 基线已有 `id:'access'`（identity、grants、owner、viewer、sso、offline）。合并 `accessJourney.steps`，讲解／案例分支识别六个新节点后渲染 `<AccessGuide en={lang==='en'} step={step} actions={actions}/>`；其余节点继续走原 View、Briefs、Review。不要重复注册第二个同名场景，不要把旧节点替换掉。若传 `go`，节点点击同步宿主深链；关闭讲解不在普通页遗留教学内容 |
| `src/specs/index.mjs` 与研发参考 | 将 `AccessSpecs.mjs` 接入与 `adapter/RevisionSpecs.mjs` 相同的五元组规范化路径。绑定 `ACC-LOGIN/DEVICE/APPS/SCOPE/ROTATE/REVOKE/IMPORT/EXPORT`。研发/导出投影若引用旧集，使用既有构建流程同步更新；研发参考链接应可打开本详设 |

讲解内普通操作只更新组件内存。“打开平台的模拟授权窗口 / Open the platform demo approval”显式调 `actions.startLogin('local'|'device')`；设备、应用按钮打开相应管理页面；“打开道路导入演示 / Open the road import demo”“打开客服导出演示 / Open the support export demo”打开平台本机请求模拟器。四个目的地使用 `actions.open('devices'|'apps'|'import'|'export')`。从讲解跳过去不会自动提交本地任务。无 actions 时可独立演示；业务界面、存储与真实网络不作为其隐藏依赖。

## 8. 可复核的中英验收条件

| 当…… | 应…… / Expected result |
|---|---|
| A1 本机确认，远程设备码错误、拒绝、过期、最后重新确认 | 只有有效请求的一次本人确认建立对应设备。Only a fresh, matching approval creates a session for the requesting device. |
| A2 两台设备都已授权，解除一台；旧凭证撤销 | 仅所选设备的 CLI 与 SDK 需重登；另一台及旧任务保留。Only the selected device loses its CLI/SDK session; other devices and historical jobs remain. |
| A3 道路应用对有效路径 prepare，再确认；另试越界路径、发布版、客服集、异空间、导出 | 预检不建任务；成功确认给独立 ID；每种拒绝可查原因。Prepare creates no job; confirmation returns a job ID; each failed request has a reason. |
| A4 客服应用导清单、附标注、请求录音、换越权数据集 | 前两项按固定成员交付，后两项不返回原件或任务。Manifest and authorized labels are pinned; out-of-scope data and original recordings are withheld. |
| A5 让短期令牌过期与轮换长期凭证；分别试旧版、新版和重叠期结束 | 可分别观察重新换票、同一 Client ID、24 小时后旧版本失效。Token renewal, stable client identity and retirement of the previous credential are distinguishable. |
| A6 给客服包签发地址，再收回操作、停用或吊销 | 新签失败；服务商未作废的已发地址在自身有效期内仍可能可用，到期后拒绝；道路应用不受影响。New issuance fails; a previously issued link may work until its own expiry. Road is independent. |
| A7 普通成员越权或 Owner 选择无权数据／全空间 | 服务端拒绝管理变更且不发 Secret。A role check and the grantable scope must both pass; invalid grants issue no credential. |
| A8 关闭讲解、切账号／空间／语言、复查历史及普通页 | 业务状态不因看讲解而变化；中英文按相同判断显示，原有设备、导入、导出与成员节点不会被演示覆盖。Walkthrough state is disposable; switching language preserves the decision, and existing records and membership guides remain intact. |
| A9 客服 JSONL 任务成功后再导出同范围 CSV，在原任务点「查看导出包」并刷新 | 「文件与导出」只显示原任务的 JSONL 包。下载前复核当前授权；无权、缺包或结果不唯一时不代选其他文件，不新建导出。View export package opens only the original JSONL archive, even after a later CSV export. Recheck authorization at download. Never substitute another file or start a new export. |
