# 对象存储连接与标注字段语义｜4384 桌面演示

以下说明 4384 的桌面操作、数据模型和生产待验证范围。演示只用随包数据：不联网，表单里的测试凭证不写入连接、任务记录或回执。

| 对象存储服务 | 需要登记的配置 | 对象引用 | 官方接口依据 |
|---|---|---|---|
| Amazon S3 | 桶与前缀、AWS 区域（本机可留空）、Access Key（AK / SK）或 IAM Role（STS） | `s3://bucket/key` | [ListObjectsV2](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html) 与 [GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)；通用桶分别涉及 `s3:ListBucket` 和 `s3:GetObject`。 |
| Azure Blob | 存储账号、容器及前缀；账号推导标准 Blob 端点；账号区域选填，仅说明位置。存储账号 Access Key、连接字符串、SAS Token 或 Entra ID 托管身份 | `https://account.blob.core.windows.net/container/key`，无签名 | [List Blobs](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs)、[Get Blob](https://learn.microsoft.com/en-us/rest/api/storageservices/get-blob)、[用户委派 SAS](https://learn.microsoft.com/en-us/rest/api/storageservices/create-user-delegation-sas)。Entra 数据权限可能一起覆盖列举和读取；SAS 许可区分 `l` 与 `r`，实际位置能力分别验证。 |
| 阿里云 OSS | 桶与前缀、OSS 地域；派生 `bucket.oss-<region>.aliyuncs.com`；Access Key（AK / SK）或 RAM Role（STS） | `oss://bucket/key` | [ListObjectsV2](https://www.alibabacloud.com/help/en/oss/developer-reference/listobjectsv2) 的 `oss:ListObjects` 与 [GetObject](https://www.alibabacloud.com/help/en/oss/developer-reference/getobject) 的 `oss:GetObject`；RAM 或桶策略授权。 |
| 腾讯云 COS | 完整 `桶名-APPID` 与前缀、COS 地域；派生 `bucket.cos.<region>.myqcloud.com`；Access Key（AK / SK）或 CAM Role（STS） | `cos://bucket-APPID/key`，本机接受此表示；生产请求用区域端点 | [腾讯 COS 官方 Python SDK](https://github.com/tencentyun/cos-python-sdk-v5/blob/master/qcloud_cos/cos_client.py) 的 `list_objects` 和 `get_object` 及 [STS SDK](https://github.com/tencentyun/qcloud-cos-sts-sdk)。列举与精确读取分别对应 `cos:GetBucket`、`cos:GetObject`。 |
| 谷歌云存储（GCS） | 桶与前缀；所登记项目 ID 指身份所在项目；桶位置选填、不是请求端点。Service Account 密钥（JSON / 摘要）、HMAC（AK / SK）或 WIF | `gs://bucket/key` | [IAM 权限](https://docs.cloud.google.com/storage/docs/access-control/iam-permissions)、[列举对象](https://docs.cloud.google.com/storage/docs/listing-objects) 与 [Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation)；`storage.objects.list` 与 `storage.objects.get` 独立。 |
| 其他 S3 兼容对象存储 | 独立 HTTPS 端点、桶与前缀、可选签名区域和服务商描述；Access Key（AK / SK）或兼容服务角色授权 | 所选连接上下文内 `s3://bucket/key` | 协议兼容范围取决于实现和验证。仅用 `s3://` 不能推断厂商或端点；连接 ID 必须随引用保留。 |

新增、编辑和核对旧授权使用同一认证表单。输入方式随厂商和凭证模式变化，SK、Token 等敏感形式默认遮蔽，可临时显示。点「填入本机示例配置」可填测试值；编辑已有来源时保留目标路径。旧连接保留原 ID 和位置，厂商明确时按原登记展示；没有厂商时不推断。

| 位置能力 | 可以做什么 | 例子 |
|---|---|---|
| `list` | 列出授权前缀下有哪些文件或子目录。 | 展开 `raw/city/` 后发现 `example-001.json` 和 `archive/`。目录权限本身不表示文件内容可读。 |
| `read`（云端通常称 `get`） | 读取一个已知完整对象键。 | 无目录权时，把 `raw/city/example-001.json` 粘贴到导入向导，或用 `path` 清单导入；不能从目录随意找文件。 |
| `writeReadback` | 在指定前缀写副本或产物，并核对写后能读。 | 可把导入副本保存到 `output/night/` 的 BYOS 目标；只读位置不会出现在可保存目标里。 |

「验证并保存」默认模拟成功并给予 `list` 与 `read`，无需特定桶名。折叠的「演示校验结果」也可选仅精确读取、可读写 BYOS 或模拟凭证失效。失败不改变现有生效修订；成功记录模式、演示结果与位置能力，不保存 AK、SK、Token、JSON 或角色输入值。已被引用的位置仍受保护，不得更换服务地址或路径。非内置前缀用明确标注的演示 JSON 文件和清单；跨浏览器、跨端口无自动迁移。生产适配须研发另验：身份委托及凭证保管、有效期与轮换、端点校验、对象版本或 generation、前缀/IAM 约束、即时撤销和异步任务重验。不支持 Azure 主权云或自定义域名、GCS S3 模式、OSS/COS 私网或自定义端点、S3 专门桶类型等扩展配置；全桶范围也未开放模拟。

## 标注字段、样本来源与评估

以道路左侧图 `screenshot` 和人工核对的检测框文件为例：导入时创建 `gt_detections`，将「字段用途」选作标注结果、「标注对象」绑定到 `screenshot`、「标注用途」选真值。系统自动把「来源渠道」记为文件导入。以后从数据表导入同类检测框，来源渠道可以不同，前三个维度仍分别设置。标注绑定控制层该画在哪张图上，真值用途控制能否用作评估参考。

| 维度 | 持久层与回读 | 规则 |
|---|---|---|
| 字段用途 | `FIELD.role = annotation` | 说明字段内容；不是人员身份。原始内容、辅助信息与标注结果相互区分。 |
| 标注对象字段 | `FIELD.targetField`；提交时复制至回执 `annotationBindings`、样本 `_annotationImports` | 同一子集内的独立字段键，按类型选择；没有兼容字段时不能提交。已固定字段继续沿用旧规则。 |
| 标注用途 | `FIELD.annotationUse = preannotation / ground_truth / ''` | `preannotation` 是待复核候选；`ground_truth` 是显式选定的参考答案；空值表示未指定，不默认真值。内容格式的自动识别不认定用途。 |
| 来源渠道 | 回执及样本 `sourceChannel = file_import / table_query`，另保留任务和文件或行位置 | 无需用户选择渠道。旧 `_annotationImports.source` 和 `annotationSource` 可回读；旧 `source=import` 本身仅表示历史导入，不是参考答案或预测。 |
| 评估兼容 | 新真值的旧兼容字段 `source=ground_truth`；新预标注或未指定的兼容字段 `source=import` | 评估只使用兼容的显式真值和已有可归因模型预测/任务，仍校验对象字段、模型类型和范围；预标注不推导为模型预测。指标公式不变。 |
| 导出 | `manifest.json` 的 `field_definitions` 和 `annotation_definitions`；通用数据包保留逐条 `_annotationImports` | COCO/YOLO 的标准格式无这些语义，包内随清单外带；COCO 图像按所选检测框的绑定追溯。 |

本机使用已确认任务保存字段规则、回执和样本。文件型标注批中要跨刷新保存的浏览器临时媒体上限为 2 MiB，受浏览器容量限制；生产大文件、权限与并发仍须按目标服务验收。导入的预标注不是平台预标注任务；独立复核层、审核通过后的状态流转及跨用户审计另设计。

