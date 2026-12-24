# 管理场景全局画布 · 场景-对象-操作-用户故事摘要

共 8 个管理场景 · 60 个对象 · 80 项 RF · 198 条操作-故事

## SC-01 数据集资产与版本治理
### DS 数据集 · 10 项操作
- `RF-DS-CATALOG` 运营要找上次交付的道路图像。按名称和可见范围缩小目录，核对版本后打开原数据集。 / Operations finds the road images from the last delivery by name and access scope, checks the version and opens the original dataset. ｜角色：租户成员（管理员 / 运营 / 只读）
- `RF-DS-METADATA` 队友常把两个图集弄混。负责人补全名称、来源和许可，方便大家认准数据，旧版数据卡仍可查。 / The owner clarifies a confusing dataset name, source and license. Earlier release cards remain intact. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-CREATE` 首批录音还在路上，项目负责人可以先建空集；手头已有文件时，建好后接着导入。 / The lead can create an empty dataset while recordings are in transit or go straight to import if files are ready. ｜角色：管理员或具备建集权限的数据集负责人。
- `RF-DS-VERSION` 训练组要复跑旧实验，采集组还在补图。负责人把本轮说明和名单随版本发布，后续改动留在草稿。 / The owner releases a documented sample set for repeat training and keeps incoming images in a draft. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-DS-DELETE` 试采结束，管理员把整套试验数据移出目录，误删时可在保留期内申请恢复。 / After a pilot, the administrator moves its dataset to Trash, where recovery remains possible during retention. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-RECYCLE-RESTORE` 旧项目重新启动，管理员从回收站按原编号恢复数据集，团队能接着查当年的版本。 / The administrator restores a reopened project under its original dataset ID so the team can find past releases. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-RECYCLE-CLEANUP` 保留期内确认无需找回的资料，管理员先查清文件归属，再清理回收项和专属文件，避免误删共用原件。 / Before permanent cleanup, the administrator distinguishes exclusive files from shared originals and removes only eligible assets. ｜角色：数据集负责人、具管理权限成员
- `RF-SCENE-GUIDE` 给语音团队演示时，讲解人选到对应行业，能直接从相关样本讲到转写复核。 / A presenter selects the speech scenario to walk reviewers from a relevant recording to transcript review. ｜角色：管理员、授权研发或只读成员
- `RF-SPEC-READ` 评审时有人问起按钮为何禁用。研发在原页面打开对应讲解，找到权限和状态限制。 / During review, a developer opens the disabled control’s requirements in place and checks the relevant access and state rules. ｜角色：管理员、授权研发或只读成员
- `RF-DOMAIN-7` 数据团队从七类行业中选出自动驾驶，打开对应数据集查看一帧的多路素材。 / The team selects driving from seven domains and opens a dataset to inspect multiple views of one frame. ｜角色：租户成员（管理员 / 运营 / 只读）
### VER 数据集版本 · 6 项操作
- `RF-DS-METADATA` 队友常把两个图集弄混。负责人补全名称、来源和许可，方便大家认准数据，旧版数据卡仍可查。 / The owner clarifies a confusing dataset name, source and license. Earlier release cards remain intact. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-CREATE` 首批录音还在路上，项目负责人可以先建空集；手头已有文件时，建好后接着导入。 / The lead can create an empty dataset while recordings are in transit or go straight to import if files are ready. ｜角色：管理员或具备建集权限的数据集负责人。
- `RF-DS-VERSION` 训练组要复跑旧实验，采集组还在补图。负责人把本轮说明和名单随版本发布，后续改动留在草稿。 / The owner releases a documented sample set for repeat training and keeps incoming images in a draft. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-DS-DIFF` 新版测试数变少，分析员对照两版成员、字段和分布，查清少了样本还是改了划分。 / An analyst compares membership, fields and distributions to explain a smaller test set after release. ｜角色：具备数据集读取权限的所有角色（管理员、运营、只读）。
- `RF-ITEM-MOVE` 复核发现几条记录分错组，管理员核对目标子集和划分后迁移这些样本。 / A manager corrects misplaced samples by checking their destination subset and split before moving them. ｜角色：数据集负责人、具管理权限成员
- `RF-ITEM-DELETE` 清理试拍图时，运营核对勾选名单，只从草稿移出这些记录，旧版仍留着原成员。 / Operations checks the selection and removes test shots from the draft while preserving earlier releases. ｜角色：数据集负责人、具管理权限成员
### SUB 数据集子集 · 8 项操作
- `RF-DS-CREATE` 首批录音还在路上，项目负责人可以先建空集；手头已有文件时，建好后接着导入。 / The lead can create an empty dataset while recordings are in transit or go straight to import if files are ready. ｜角色：管理员或具备建集权限的数据集负责人。
- `RF-DS-VERSION` 训练组要复跑旧实验，采集组还在补图。负责人把本轮说明和名单随版本发布，后续改动留在草稿。 / The owner releases a documented sample set for repeat training and keeps incoming images in a draft. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-DS-DIFF` 新版测试数变少，分析员对照两版成员、字段和分布，查清少了样本还是改了划分。 / An analyst compares membership, fields and distributions to explain a smaller test set after release. ｜角色：具备数据集读取权限的所有角色（管理员、运营、只读）。
- `RF-SUB-CREATE-COPY` 夜间采集沿用白天的字段，管理员可以复制子集配置。需要另一套结构时再新建。 / A manager copies daytime settings for night captures or starts a new subset when its schema differs. ｜角色：数据集负责人、具管理权限成员
- `RF-SUB-MERGE-REMOVE` 分批接收的照片要统一交付，负责人合并字段一致的子集，确认哪些旧子集能从草稿移出。 / The owner combines compatible photo batches for delivery and checks which old subsets can leave the draft. ｜角色：数据集负责人、具管理权限成员
- `RF-SUB-SCHEMA` 首次导入双机位图片，工程师确认每列类型和框对应的相机，让后续批次沿用这份字段规则。 / On first import, the engineer confirms types and camera bindings for boxes so later batches can reuse the schema. ｜角色：查看：所有可读角色；首次确认定义：数据集管理员（草稿）。
- `RF-SPL-MANAGE` 测试集要留给独立验收。数据管理员按比例或条件分配成员，核对每组名单再保存。 / A manager reserves a test set for independent acceptance and checks split membership before saving a ratio or rule assignment. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-ITEM-MOVE` 复核发现几条记录分错组，管理员核对目标子集和划分后迁移这些样本。 / A manager corrects misplaced samples by checking their destination subset and split before moving them. ｜角色：数据集负责人、具管理权限成员
### SPL 数据划分 · 5 项操作
- `RF-DS-CREATE` 首批录音还在路上，项目负责人可以先建空集；手头已有文件时，建好后接着导入。 / The lead can create an empty dataset while recordings are in transit or go straight to import if files are ready. ｜角色：管理员或具备建集权限的数据集负责人。
- `RF-SUB-CREATE-COPY` 夜间采集沿用白天的字段，管理员可以复制子集配置。需要另一套结构时再新建。 / A manager copies daytime settings for night captures or starts a new subset when its schema differs. ｜角色：数据集负责人、具管理权限成员
- `RF-SUB-MERGE-REMOVE` 分批接收的照片要统一交付，负责人合并字段一致的子集，确认哪些旧子集能从草稿移出。 / The owner combines compatible photo batches for delivery and checks which old subsets can leave the draft. ｜角色：数据集负责人、具管理权限成员
- `RF-SPL-MANAGE` 测试集要留给独立验收。数据管理员按比例或条件分配成员，核对每组名单再保存。 / A manager reserves a test set for independent acceptance and checks split membership before saving a ratio or rule assignment. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-ITEM-MOVE` 复核发现几条记录分错组，管理员核对目标子集和划分后迁移这些样本。 / A manager corrects misplaced samples by checking their destination subset and split before moving them. ｜角色：数据集负责人、具管理权限成员
### FIELD 字段规则与布局 · 5 项操作
- `RF-DS-VERSION` 训练组要复跑旧实验，采集组还在补图。负责人把本轮说明和名单随版本发布，后续改动留在草稿。 / The owner releases a documented sample set for repeat training and keeps incoming images in a draft. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-DS-DIFF` 新版测试数变少，分析员对照两版成员、字段和分布，查清少了样本还是改了划分。 / An analyst compares membership, fields and distributions to explain a smaller test set after release. ｜角色：具备数据集读取权限的所有角色（管理员、运营、只读）。
- `RF-SUB-CREATE-COPY` 夜间采集沿用白天的字段，管理员可以复制子集配置。需要另一套结构时再新建。 / A manager copies daytime settings for night captures or starts a new subset when its schema differs. ｜角色：数据集负责人、具管理权限成员
- `RF-SUB-MERGE-REMOVE` 分批接收的照片要统一交付，负责人合并字段一致的子集，确认哪些旧子集能从草稿移出。 / The owner combines compatible photo batches for delivery and checks which old subsets can leave the draft. ｜角色：数据集负责人、具管理权限成员
- `RF-SUB-SCHEMA` 首次导入双机位图片，工程师确认每列类型和框对应的相机，让后续批次沿用这份字段规则。 / On first import, the engineer confirms types and camera bindings for boxes so later batches can reuse the schema. ｜角色：查看：所有可读角色；首次确认定义：数据集管理员（草稿）。
### TRASH 回收与清理记录 · 3 项操作
- `RF-DS-DELETE` 试采结束，管理员把整套试验数据移出目录，误删时可在保留期内申请恢复。 / After a pilot, the administrator moves its dataset to Trash, where recovery remains possible during retention. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-RECYCLE-RESTORE` 旧项目重新启动，管理员从回收站按原编号恢复数据集，团队能接着查当年的版本。 / The administrator restores a reopened project under its original dataset ID so the team can find past releases. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-RECYCLE-CLEANUP` 保留期内确认无需找回的资料，管理员先查清文件归属，再清理回收项和专属文件，避免误删共用原件。 / Before permanent cleanup, the administrator distinguishes exclusive files from shared originals and removes only eligible assets. ｜角色：数据集负责人、具管理权限成员
### ITEM 样本与修订 · 7 项操作
- `RF-DS-VERSION` 训练组要复跑旧实验，采集组还在补图。负责人把本轮说明和名单随版本发布，后续改动留在草稿。 / The owner releases a documented sample set for repeat training and keeps incoming images in a draft. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-DS-DIFF` 新版测试数变少，分析员对照两版成员、字段和分布，查清少了样本还是改了划分。 / An analyst compares membership, fields and distributions to explain a smaller test set after release. ｜角色：具备数据集读取权限的所有角色（管理员、运营、只读）。
- `RF-SUB-CREATE-COPY` 夜间采集沿用白天的字段，管理员可以复制子集配置。需要另一套结构时再新建。 / A manager copies daytime settings for night captures or starts a new subset when its schema differs. ｜角色：数据集负责人、具管理权限成员
- `RF-SUB-MERGE-REMOVE` 分批接收的照片要统一交付，负责人合并字段一致的子集，确认哪些旧子集能从草稿移出。 / The owner combines compatible photo batches for delivery and checks which old subsets can leave the draft. ｜角色：数据集负责人、具管理权限成员
- `RF-SPL-MANAGE` 测试集要留给独立验收。数据管理员按比例或条件分配成员，核对每组名单再保存。 / A manager reserves a test set for independent acceptance and checks split membership before saving a ratio or rule assignment. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-ITEM-MOVE` 复核发现几条记录分错组，管理员核对目标子集和划分后迁移这些样本。 / A manager corrects misplaced samples by checking their destination subset and split before moving them. ｜角色：数据集负责人、具管理权限成员
- `RF-ITEM-DELETE` 清理试拍图时，运营核对勾选名单，只从草稿移出这些记录，旧版仍留着原成员。 / Operations checks the selection and removes test shots from the draft while preserving earlier releases. ｜角色：数据集负责人、具管理权限成员
### FILE 平台文件与对象位置索引 · 2 项操作
- `RF-DS-RECYCLE-RESTORE` 旧项目重新启动，管理员从回收站按原编号恢复数据集，团队能接着查当年的版本。 / The administrator restores a reopened project under its original dataset ID so the team can find past releases. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-RECYCLE-CLEANUP` 保留期内确认无需找回的资料，管理员先查清文件归属，再清理回收项和专属文件，避免误删共用原件。 / Before permanent cleanup, the administrator distinguishes exclusive files from shared originals and removes only eligible assets. ｜角色：数据集负责人、具管理权限成员
### AUD 操作与访问记录 · 5 项操作
- `RF-DS-METADATA` 队友常把两个图集弄混。负责人补全名称、来源和许可，方便大家认准数据，旧版数据卡仍可查。 / The owner clarifies a confusing dataset name, source and license. Earlier release cards remain intact. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-DELETE` 试采结束，管理员把整套试验数据移出目录，误删时可在保留期内申请恢复。 / After a pilot, the administrator moves its dataset to Trash, where recovery remains possible during retention. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-RECYCLE-RESTORE` 旧项目重新启动，管理员从回收站按原编号恢复数据集，团队能接着查当年的版本。 / The administrator restores a reopened project under its original dataset ID so the team can find past releases. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-RECYCLE-CLEANUP` 保留期内确认无需找回的资料，管理员先查清文件归属，再清理回收项和专属文件，避免误删共用原件。 / Before permanent cleanup, the administrator distinguishes exclusive files from shared originals and removes only eligible assets. ｜角色：数据集负责人、具管理权限成员
- `RF-ITEM-DELETE` 清理试拍图时，运营核对勾选名单，只从草稿移出这些记录，旧版仍留着原成员。 / Operations checks the selection and removes test shots from the draft while preserving earlier releases. ｜角色：数据集负责人、具管理权限成员

## SC-02 外部数据源、模型与存储接入治理
### SRC 数据源及修订 · 2 项操作
- `RF-INT-DATASOURCE` 每周从同一数仓取数，管理员验证一次连接供获准项目复用，凭据失效时可停用。 / An administrator verifies a warehouse connection for recurring imports by authorized projects and can disable it when credentials expire. ｜角色：管理员登记、编辑验证与启停连接；已获数据集使用权的运营仅查看并使用已授权给当前数据集的连接；只读与访客不投影连接详情。
- `RF-INT-S3-LOC` 客户只开放桶里的几个目录。管理员逐个登记授权位置，撤销前查清哪些数据还在引用。 / A customer grants access to selected prefixes. The administrator registers each one and checks references before revocation. ｜角色：管理员登记、编辑、核对旧授权、增删授权位置与启停数据源；授权运营可查看详情并从具读权位置发起导入。
### LOC 授权对象存储位置 · 2 项操作
- `RF-INT-S3-LOC` 客户只开放桶里的几个目录。管理员逐个登记授权位置，撤销前查清哪些数据还在引用。 / A customer grants access to selected prefixes. The administrator registers each one and checks references before revocation. ｜角色：管理员登记、编辑、核对旧授权、增删授权位置与启停数据源；授权运营可查看详情并从具读权位置发起导入。
- `RF-STO-BUCKET` 新项目要求原件留在指定区域，管理员查看数据集存储策略，选好平台默认写入桶。 / To meet residency requirements, the administrator checks dataset policy and chooses the default managed write bucket. ｜角色：租户存储管理员维护平台存储桶；数据集负责人与可读角色查看数据集固定存储策略。
### QUERY 查询模板与输入快照 · 0 项操作
### STORE 存储策略与平台桶 · 4 项操作
- `RF-INT-S3-LOC` 客户只开放桶里的几个目录。管理员逐个登记授权位置，撤销前查清哪些数据还在引用。 / A customer grants access to selected prefixes. The administrator registers each one and checks references before revocation. ｜角色：管理员登记、编辑、核对旧授权、增删授权位置与启停数据源；授权运营可查看详情并从具读权位置发起导入。
- `RF-STO-BUCKET` 新项目要求原件留在指定区域，管理员查看数据集存储策略，选好平台默认写入桶。 / To meet residency requirements, the administrator checks dataset policy and chooses the default managed write bucket. ｜角色：租户存储管理员维护平台存储桶；数据集负责人与可读角色查看数据集固定存储策略。
- `RF-STO-FILES` 同名视频放在不同目录。维护人打开桶内文件详情，核对实际路径和大小，找到要查的原件。 / A maintainer distinguishes videos with the same name by checking paths and sizes in the bucket directory. ｜角色：租户存储管理员或数据集负责人。
- `RF-STO-USAGE` 空间用量突然上涨，管理员按类别核对占用，判断该清临时包还是申请扩容。 / A storage spike prompts the administrator to compare categories before cleaning temporary bundles or requesting capacity. ｜角色：租户存储管理员与空间用量负责人。
### FILE 平台文件与对象位置索引 · 2 项操作
- `RF-STO-FILES` 同名视频放在不同目录。维护人打开桶内文件详情，核对实际路径和大小，找到要查的原件。 / A maintainer distinguishes videos with the same name by checking paths and sizes in the bucket directory. ｜角色：租户存储管理员或数据集负责人。
- `RF-STO-USAGE` 空间用量突然上涨，管理员按类别核对占用，判断该清临时包还是申请扩容。 / A storage spike prompts the administrator to compare categories before cleaning temporary bundles or requesting capacity. ｜角色：租户存储管理员与空间用量负责人。
### MODEL 模型服务与修订 · 7 项操作
- `RF-INT-MODEL` 语音组有现成的推理服务。管理员核实连接并登记后，项目成员可在授权范围内选用。 / An administrator verifies and registers the speech service so authorized teams can select it. ｜角色：管理员登记、编辑、停用与清除会话凭证；授权运营可查看并选用服务直达预标注。
- `RF-MOD-CATALOG` 要给道路图像画框，工程师按来源和行业筛选支持图片输入的候选模型。 / An engineer filters by provider, industry and image support to shortlist models for road detection. ｜角色：管理员、授权研发或只读成员
- `RF-MOD-DETAIL` 工程师选中了一个模型却无法使用，查看规格和启停状态，判断是输入不符还是服务停用。 / The engineer checks model specifications and status to distinguish incompatible inputs from a disabled service. ｜角色：管理员、授权研发或只读成员
- `RF-MOD-TRY` 正式跑批前，标注员上传一张代表图试用，检查返回的框能否对上原图。 / A labeler tries one representative image and checks returned boxes against the original before a batch. ｜角色：管理员、授权研发或只读成员
- `RF-MOD-CONNECT` 团队要用自己的接口，负责人按实际部署登记内网端点或商业 API，验证连接结果。 / A team using its own service registers a private endpoint or commercial API and checks the connection result. ｜角色：管理员、授权研发或只读成员
- `RF-MOD-DEFAULT` 多个项目约定使用同一模型，空间负责人核对任务适用范围后设为默认，减少重复选择。 / A workspace owner checks task compatibility before setting a shared default for recurring work. ｜角色：管理员、授权研发或只读成员
- `RF-DEC-PLAY` 质检员拿一张图连问几个问题，对照每项回答，找出需要改写的问题。 / A reviewer asks several questions about one image and spots ambiguous prompts from the answers. ｜角色：数据研发人员
### RES 资源引用 · 2 项操作
- `RF-STO-FILES` 同名视频放在不同目录。维护人打开桶内文件详情，核对实际路径和大小，找到要查的原件。 / A maintainer distinguishes videos with the same name by checking paths and sizes in the bucket directory. ｜角色：租户存储管理员或数据集负责人。
- `RF-STO-USAGE` 空间用量突然上涨，管理员按类别核对占用，判断该清临时包还是申请扩容。 / A storage spike prompts the administrator to compare categories before cleaning temporary bundles or requesting capacity. ｜角色：租户存储管理员与空间用量负责人。

## SC-03 多模态数据入库与任务回执管理
### IMP 导入任务与回执 · 10 项操作
- `RF-IMP-SOURCE-LOCAL` 交件既有散图也有 Parquet 表和 WebDataset 分片，导入人先看各自读出的记录再决定怎么成条。 / The importer previews loose images, Parquet rows and WebDataset shards to decide how to group samples. ｜角色：具备数据集管理与使用权限的数据集负责人或授权运营。
- `RF-IMP-SQL-PREP` 运营只要本期已结工单，预览查询列和行数后确认导入范围，排除仍在处理的记录。 / Operations checks columns and counts before importing only closed tickets for the period. ｜角色：具备目标数据集使用权限的管理员或授权运营。
- `RF-IMP-REPO-OBJ` 原件已经在远端，导入人按仓库修订或授权桶路径找到这次交付，免去手工中转。 / The importer locates a delivery by repository revision or authorized bucket path without a manual transfer. ｜角色：具备数据集使用权限的管理员或授权运营。
- `RF-IMP-PAIR-MAP` 双机位图片的框贴错了相机。导入人逐行查配对键和字段映射，修正后再验坐标。 / Boxes appear on the wrong camera. The importer corrects pairing keys and field mappings before checking coordinates again. ｜角色：具备数据集使用与草稿管理权限的管理员或授权运营。
- `RF-IMP-SUBMIT` 预览后可能有人改了授权。提交时重查访问权，导入人拿回回执就能核对哪些记录写进了目标。 / Grants can change after preview. Submission rechecks access and gives the importer a receipt for the rows written. ｜角色：具备数据集使用与草稿写权限的管理员或授权运营。
- `RF-IMP-HISTORY` 供应商说已经补齐漏件，负责人从导入历史找到对应回执，核对补交批次的结果。 / After a supplier resends missing files, the owner checks the matching receipt in import history. ｜角色：数据集负责人、运营人员
- `RF-IMP-REQUERY` 下一期工单仍按上次口径取数，分析员调出原 SQL 参数重新查询，提交前查看这次的命中范围。 / An analyst reuses past SQL parameters for the next ticket batch and reviews the new matches before submission. ｜角色：数据集负责人、运营人员
- `RF-IMP-HISTORY-RETRY` 桶权限恢复后，导入人只重试原批次里读取失败的文件，避免已入库样本再写一遍。 / Once bucket access returns, the importer retries failed reads without duplicating successful writes. ｜角色：数据集负责人、运营人员
- `RF-IMP-PROGRAM` 采集设备每天交件，开发者按当前目标核对 SDK、CLI 或 API 示例，把定期导入接到现有程序。 / A developer checks SDK, CLI or API examples for the target dataset to connect a daily collection job. ｜角色：计划自动化集成导入流程的研发与数据工程师。
- `RF-SEQ-MULTICH-IMPORT` 数据工程师检查连续图像和点云扫帧的顺序，导入客服录音时核对声道，及早发现缺帧或错轨。 / The engineer checks image and scan order and verifies channel assignments on incoming support calls to catch gaps or swapped tracks. ｜角色：数据集负责人、具管理权限成员
### ITEM 样本与修订 · 4 项操作
- `RF-IMP-SUBMIT` 预览后可能有人改了授权。提交时重查访问权，导入人拿回回执就能核对哪些记录写进了目标。 / Grants can change after preview. Submission rechecks access and gives the importer a receipt for the rows written. ｜角色：具备数据集使用与草稿写权限的管理员或授权运营。
- `RF-IMP-HISTORY` 供应商说已经补齐漏件，负责人从导入历史找到对应回执，核对补交批次的结果。 / After a supplier resends missing files, the owner checks the matching receipt in import history. ｜角色：数据集负责人、运营人员
- `RF-IMP-REQUERY` 下一期工单仍按上次口径取数，分析员调出原 SQL 参数重新查询，提交前查看这次的命中范围。 / An analyst reuses past SQL parameters for the next ticket batch and reviews the new matches before submission. ｜角色：数据集负责人、运营人员
- `RF-IMP-HISTORY-RETRY` 桶权限恢复后，导入人只重试原批次里读取失败的文件，避免已入库样本再写一遍。 / Once bucket access returns, the importer retries failed reads without duplicating successful writes. ｜角色：数据集负责人、运营人员
### RES 资源引用 · 0 项操作
### JOB 处理任务及尝试 · 1 项操作
- `RF-JOB-TRACK` 夜间作业只完成了一半，值班人按尝试记录查清停在哪一步，再核对哪些未完成步骤能重试。 / An operator traces a partial overnight job through its attempts to identify unfinished steps eligible for retry. ｜角色：查看状态与回执：具数据集读权限的角色；取消或重试未完成步骤：发起人或管理员。
### QUERY 查询模板与输入快照 · 4 项操作
- `RF-IMP-SQL-PREP` 运营只要本期已结工单，预览查询列和行数后确认导入范围，排除仍在处理的记录。 / Operations checks columns and counts before importing only closed tickets for the period. ｜角色：具备目标数据集使用权限的管理员或授权运营。
- `RF-IMP-HISTORY` 供应商说已经补齐漏件，负责人从导入历史找到对应回执，核对补交批次的结果。 / After a supplier resends missing files, the owner checks the matching receipt in import history. ｜角色：数据集负责人、运营人员
- `RF-IMP-REQUERY` 下一期工单仍按上次口径取数，分析员调出原 SQL 参数重新查询，提交前查看这次的命中范围。 / An analyst reuses past SQL parameters for the next ticket batch and reviews the new matches before submission. ｜角色：数据集负责人、运营人员
- `RF-IMP-HISTORY-RETRY` 桶权限恢复后，导入人只重试原批次里读取失败的文件，避免已入库样本再写一遍。 / Once bucket access returns, the importer retries failed reads without duplicating successful writes. ｜角色：数据集负责人、运营人员
### LOC 授权对象存储位置 · 6 项操作
- `RF-IMP-SQL-PREP` 运营只要本期已结工单，预览查询列和行数后确认导入范围，排除仍在处理的记录。 / Operations checks columns and counts before importing only closed tickets for the period. ｜角色：具备目标数据集使用权限的管理员或授权运营。
- `RF-IMP-REPO-OBJ` 原件已经在远端，导入人按仓库修订或授权桶路径找到这次交付，免去手工中转。 / The importer locates a delivery by repository revision or authorized bucket path without a manual transfer. ｜角色：具备数据集使用权限的管理员或授权运营。
- `RF-IMP-SUBMIT` 预览后可能有人改了授权。提交时重查访问权，导入人拿回回执就能核对哪些记录写进了目标。 / Grants can change after preview. Submission rechecks access and gives the importer a receipt for the rows written. ｜角色：具备数据集使用与草稿写权限的管理员或授权运营。
- `RF-IMP-HISTORY` 供应商说已经补齐漏件，负责人从导入历史找到对应回执，核对补交批次的结果。 / After a supplier resends missing files, the owner checks the matching receipt in import history. ｜角色：数据集负责人、运营人员
- `RF-IMP-REQUERY` 下一期工单仍按上次口径取数，分析员调出原 SQL 参数重新查询，提交前查看这次的命中范围。 / An analyst reuses past SQL parameters for the next ticket batch and reviews the new matches before submission. ｜角色：数据集负责人、运营人员
- `RF-IMP-HISTORY-RETRY` 桶权限恢复后，导入人只重试原批次里读取失败的文件，避免已入库样本再写一遍。 / Once bucket access returns, the importer retries failed reads without duplicating successful writes. ｜角色：数据集负责人、运营人员

## SC-04 标注本体、模型预标注与标注层治理
### ONT 标注本体及版本 · 4 项操作
- `RF-ONT-MANAGE` 要给车辆补上车型属性，标注负责人改好本体草稿再发布，新旧批次各有定义可查。 / The lead publishes a draft with vehicle types so reviewers can trace which definition each batch used. ｜角色：标注负责人或具有本体管理权限的成员（只读成员可查阅已发布本体）。
- `RF-ONT-BIND` 同一子集反复做检测，负责人固定默认本体版本，后续任务沿用约定的类别。 / The lead pins a default ontology version for recurring detection tasks on the subset. ｜角色：数据集负责人或具备管理权限的成员。
- `RF-PRE-SCHEME` 下一批图片继续按相同口径标注，负责人调出上次保存的方案，核对输入后复用。 / For a new image batch, the lead checks inputs against the saved labeling setup before reusing it. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
- `RF-PRE-CONFIG-RUN` 怕整批图片都标错位置，标注员先用少量样本核对坐标，通过后才提交预标注。 / A labeler checks coordinates on a small trial before submitting a batch that might otherwise be misaligned. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
### PRED 预标注方案及结果 · 5 项操作
- `RF-PRE-SCHEME` 下一批图片继续按相同口径标注，负责人调出上次保存的方案，核对输入后复用。 / For a new image batch, the lead checks inputs against the saved labeling setup before reusing it. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
- `RF-PRE-CONFIG-RUN` 怕整批图片都标错位置，标注员先用少量样本核对坐标，通过后才提交预标注。 / A labeler checks coordinates on a small trial before submitting a batch that might otherwise be misaligned. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
- `RF-PRE-RESULTS` 本轮没出框的图需要复查，质检员按任务筛出记录，区分正常空结果和失败。 / A reviewer filters the run to distinguish valid empty predictions from failures on images without boxes. ｜角色：查看结果与统计：有数据集读权限的所有角色；执行/取消/重试失败项：具备运行权限的操作者。
- `RF-PRE-STATS` 路口行人的标注数偏少，质检员沿属性分布找到原图，导出可复查的明细。 / A reviewer traces a low pedestrian count at intersections through attributes to original images and exports details. ｜角色：管理员、授权研发或只读成员
- `RF-PRELABEL-RUNFIRST` 语音工程师先试跑分声道转写，确认双方发言没有串轨，再提交整批并按标准结果查看统计。 / A speech engineer checks speakers in a channel trial before submitting the batch and reviewing standardized results. ｜角色：算法工程师、数据集负责人
### ANN 样本标注层 · 2 项操作
- `RF-PRE-RESULTS` 本轮没出框的图需要复查，质检员按任务筛出记录，区分正常空结果和失败。 / A reviewer filters the run to distinguish valid empty predictions from failures on images without boxes. ｜角色：查看结果与统计：有数据集读权限的所有角色；执行/取消/重试失败项：具备运行权限的操作者。
- `RF-PRE-STATS` 路口行人的标注数偏少，质检员沿属性分布找到原图，导出可复查的明细。 / A reviewer traces a low pedestrian count at intersections through attributes to original images and exports details. ｜角色：管理员、授权研发或只读成员
### ITEM 样本与修订 · 4 项操作
- `RF-PRE-SCHEME` 下一批图片继续按相同口径标注，负责人调出上次保存的方案，核对输入后复用。 / For a new image batch, the lead checks inputs against the saved labeling setup before reusing it. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
- `RF-PRE-CONFIG-RUN` 怕整批图片都标错位置，标注员先用少量样本核对坐标，通过后才提交预标注。 / A labeler checks coordinates on a small trial before submitting a batch that might otherwise be misaligned. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
- `RF-PRE-RESULTS` 本轮没出框的图需要复查，质检员按任务筛出记录，区分正常空结果和失败。 / A reviewer filters the run to distinguish valid empty predictions from failures on images without boxes. ｜角色：查看结果与统计：有数据集读权限的所有角色；执行/取消/重试失败项：具备运行权限的操作者。
- `RF-PRE-STATS` 路口行人的标注数偏少，质检员沿属性分布找到原图，导出可复查的明细。 / A reviewer traces a low pedestrian count at intersections through attributes to original images and exports details. ｜角色：管理员、授权研发或只读成员
### RES 资源引用 · 0 项操作
### MODEL 模型服务与修订 · 2 项操作
- `RF-PRE-SCHEME` 下一批图片继续按相同口径标注，负责人调出上次保存的方案，核对输入后复用。 / For a new image batch, the lead checks inputs against the saved labeling setup before reusing it. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
- `RF-PRE-CONFIG-RUN` 怕整批图片都标错位置，标注员先用少量样本核对坐标，通过后才提交预标注。 / A labeler checks coordinates on a small trial before submitting a batch that might otherwise be misaligned. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
### JOB 处理任务及尝试 · 2 项操作
- `RF-PRE-SCHEME` 下一批图片继续按相同口径标注，负责人调出上次保存的方案，核对输入后复用。 / For a new image batch, the lead checks inputs against the saved labeling setup before reusing it. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。
- `RF-PRE-CONFIG-RUN` 怕整批图片都标错位置，标注员先用少量样本核对坐标，通过后才提交预标注。 / A labeler checks coordinates on a small trial before submitting a batch that might otherwise be misaligned. ｜角色：具备数据集运营或管理权限的成员（`canManage && allowed('run', datasetId)`）。

## SC-05 数据浏览、质检探索与语义索引管理
### VIEW 保存视图与样本名单 · 6 项操作
- `RF-BRW-SELECT` 抽检要覆盖整批，复核人跨页勾选或从全部命中随机抽取，核对最终样本数。 / To cover the full batch, a reviewer selects across pages or samples randomly from all hits and checks the final count. ｜角色：具备数据集读权限的角色可勾选与抽样；基于选择发起的下游操作（移动/删除/预标注/难例挖掘/导出）各自再校验对应权限。
- `RF-BRW-VIEW` 每日巡检要重跑筛选，交接却要保留当天结果。负责人分别保存查询条件和固定结果版本。 / A lead saves a reusable query for daily checks and a fixed result version for handover. ｜角色：具备数据集读权限的角色可打开视图；创建/更新/删除视图作用于当前子集视图集合。
- `RF-EXP-CONSISTENCY` 配文疑似错行，质检员比较图文内容，在派生列里核对可疑配对。 / A reviewer compares images with captions and examines suspect pairs in a derived column. ｜角色：数据策展人员、算法工程师
- `RF-EXP-CANVAS` 策展人在二维画布上圈出一小片离群点，打开原样本核实是否值得送审。 / A curator selects outliers on the map and inspects the originals before sending them for review. ｜角色：查看与框选：有数据集读权限的所有角色；保存配置与生成新投影：具备数据集操作权限。
- `RF-EXP-HISTORY` 换模型后分布变了，分析员从探索记录切回旧结果，对照两轮使用的输入。 / After a model change, an analyst retrieves an earlier exploration result to compare inputs behind the changed distribution. ｜角色：具备数据集读权限的所有角色。
- `RF-DEC-REVIEW` 模型对部分问题拿不准，审核员逐题检查派生列内的答案，确认后接着看下一条。 / A reviewer checks uncertain answers in the derived field one by one and continues to the next item. ｜角色：数据研发人员
### IDX 向量索引与二维画布 · 4 项操作
- `RF-BRW-SEARCH` 样本没标天气，策展人用一句描述或雨天参考图检索，找出值得细看的画面。 / With no weather tags, a curator uses text or a rainy reference image to retrieve likely scenes. ｜角色：具备数据集读权限的所有角色（若触发外部向量后端连接则按连接使用权限校验）。
- `RF-EXP-INDEX` 团队反复查找相似工单，工程师为指定字段准备向量索引或文本指纹，后续查询可复用。 / For recurring ticket searches, an engineer prepares reusable embeddings or text fingerprints for the chosen field. ｜角色：具备数据集操作权限的数据运营或算法工程师。
- `RF-EXP-CANVAS` 策展人在二维画布上圈出一小片离群点，打开原样本核实是否值得送审。 / A curator selects outliers on the map and inspects the originals before sending them for review. ｜角色：查看与框选：有数据集读权限的所有角色；保存配置与生成新投影：具备数据集操作权限。
- `RF-EXP-SIMILAR` 刚找到一张漏检图，复核人拿它作参考查找相似画面，判断问题是否反复出现。 / A reviewer uses a missed detection as a reference to check whether similar scenes show the same failure. ｜角色：管理员、授权研发或只读成员
### DER 派生结果版本 · 9 项操作
- `RF-BRW-FILTER` 分析员在一个子集里筛出夜间样本，按分数排序，对照字段统计检查低分集中在哪一段。 / An analyst filters one subset to night scenes and compares sorted scores with field statistics. ｜角色：具备数据集读取权限的所有角色（管理员、运营、只读）。
- `RF-BRW-VIEW` 每日巡检要重跑筛选，交接却要保留当天结果。负责人分别保存查询条件和固定结果版本。 / A lead saves a reusable query for daily checks and a fixed result version for handover. ｜角色：具备数据集读权限的角色可打开视图；创建/更新/删除视图作用于当前子集视图集合。
- `RF-EXP-QUALITY` 一批录音夹着长静音，质检员选对应音频检查，从分布尾部找回原录音试听。 / A reviewer checks the audio field for long silences and listens to recordings at the tail of the distribution. ｜角色：具备数据集操作权限的数据运营或算法工程师（只读可看已有质量结果）。
- `RF-EXP-DUPLICATE` 重复图片可能换过文件名或尺寸。策展人用哈希找相同文件，再人工确认近似组。 / A curator checks hashes for renamed copies and reviews near matches for resized images. ｜角色：数据策展人员、算法工程师
- `RF-EXP-CONSISTENCY` 配文疑似错行，质检员比较图文内容，在派生列里核对可疑配对。 / A reviewer compares images with captions and examines suspect pairs in a derived column. ｜角色：数据策展人员、算法工程师
- `RF-EXP-HISTORY` 换模型后分布变了，分析员从探索记录切回旧结果，对照两轮使用的输入。 / After a model change, an analyst retrieves an earlier exploration result to compare inputs behind the changed distribution. ｜角色：具备数据集读权限的所有角色。
- `RF-DEC-CONFIG` 团队既关心画质也关心内容是否合题，策展人把两项写成独立问题，分别查看回答。 / A curator sets separate questions for visual quality and relevance so the team can inspect each answer. ｜角色：数据研发人员
- `RF-DEC-TRIAL` 预算有限，任务负责人先看小批回答和估算费用，再决定是否扩大范围。 / With a limited budget, the lead checks trial answers and estimated cost before expanding the run. ｜角色：数据研发人员
- `RF-DEC-REVIEW` 模型对部分问题拿不准，审核员逐题检查派生列内的答案，确认后接着看下一条。 / A reviewer checks uncertain answers in the derived field one by one and continues to the next item. ｜角色：数据研发人员
### ITEM 样本与修订 · 16 项操作
- `RF-BRW-FILTER` 分析员在一个子集里筛出夜间样本，按分数排序，对照字段统计检查低分集中在哪一段。 / An analyst filters one subset to night scenes and compares sorted scores with field statistics. ｜角色：具备数据集读取权限的所有角色（管理员、运营、只读）。
- `RF-BRW-SELECT` 抽检要覆盖整批，复核人跨页勾选或从全部命中随机抽取，核对最终样本数。 / To cover the full batch, a reviewer selects across pages or samples randomly from all hits and checks the final count. ｜角色：具备数据集读权限的角色可勾选与抽样；基于选择发起的下游操作（移动/删除/预标注/难例挖掘/导出）各自再校验对应权限。
- `RF-BRW-SEARCH` 样本没标天气，策展人用一句描述或雨天参考图检索，找出值得细看的画面。 / With no weather tags, a curator uses text or a rainy reference image to retrieve likely scenes. ｜角色：具备数据集读权限的所有角色（若触发外部向量后端连接则按连接使用权限校验）。
- `RF-BRW-VIEW` 每日巡检要重跑筛选，交接却要保留当天结果。负责人分别保存查询条件和固定结果版本。 / A lead saves a reusable query for daily checks and a fixed result version for handover. ｜角色：具备数据集读权限的角色可打开视图；创建/更新/删除视图作用于当前子集视图集合。
- `RF-BRW-VIEWER` 同一时刻有几路画面，复核人同步查看不同机位，再切换图层确认是人工框还是预测框。 / A reviewer synchronizes camera views and switches layers to tell human boxes from predictions. ｜角色：具备数据集读权限的所有角色。
- `RF-EXP-QUALITY` 一批录音夹着长静音，质检员选对应音频检查，从分布尾部找回原录音试听。 / A reviewer checks the audio field for long silences and listens to recordings at the tail of the distribution. ｜角色：具备数据集操作权限的数据运营或算法工程师（只读可看已有质量结果）。
- `RF-EXP-DUPLICATE` 重复图片可能换过文件名或尺寸。策展人用哈希找相同文件，再人工确认近似组。 / A curator checks hashes for renamed copies and reviews near matches for resized images. ｜角色：数据策展人员、算法工程师
- `RF-EXP-CONSISTENCY` 配文疑似错行，质检员比较图文内容，在派生列里核对可疑配对。 / A reviewer compares images with captions and examines suspect pairs in a derived column. ｜角色：数据策展人员、算法工程师
- `RF-EXP-INDEX` 团队反复查找相似工单，工程师为指定字段准备向量索引或文本指纹，后续查询可复用。 / For recurring ticket searches, an engineer prepares reusable embeddings or text fingerprints for the chosen field. ｜角色：具备数据集操作权限的数据运营或算法工程师。
- `RF-EXP-CANVAS` 策展人在二维画布上圈出一小片离群点，打开原样本核实是否值得送审。 / A curator selects outliers on the map and inspects the originals before sending them for review. ｜角色：查看与框选：有数据集读权限的所有角色；保存配置与生成新投影：具备数据集操作权限。
- `RF-SCENE-ROBOT` 机器人抓取失败，工程师回放双臂示教，对照关节曲线和画面定位松爪时刻。 / After a failed grasp, the engineer replays both arms and checks joint traces against video to locate the release. ｜角色：管理员、授权研发或只读成员
- `RF-SCENE-CT` 影像复核人从报告提到的位置回到脱敏 CT，逐层核对切片和标注是否对应。 / An imaging reviewer traces a report reference to the de-identified CT and checks annotations across slices. ｜角色：管理员、授权研发或只读成员
- `RF-EXP-SIMILAR` 刚找到一张漏检图，复核人拿它作参考查找相似画面，判断问题是否反复出现。 / A reviewer uses a missed detection as a reference to check whether similar scenes show the same failure. ｜角色：管理员、授权研发或只读成员
- `RF-DEC-CONFIG` 团队既关心画质也关心内容是否合题，策展人把两项写成独立问题，分别查看回答。 / A curator sets separate questions for visual quality and relevance so the team can inspect each answer. ｜角色：数据研发人员
- `RF-DEC-TRIAL` 预算有限，任务负责人先看小批回答和估算费用，再决定是否扩大范围。 / With a limited budget, the lead checks trial answers and estimated cost before expanding the run. ｜角色：数据研发人员
- `RF-DEC-REVIEW` 模型对部分问题拿不准，审核员逐题检查派生列内的答案，确认后接着看下一条。 / A reviewer checks uncertain answers in the derived field one by one and continues to the next item. ｜角色：数据研发人员
### RES 资源引用 · 4 项操作
- `RF-BRW-VIEWER` 同一时刻有几路画面，复核人同步查看不同机位，再切换图层确认是人工框还是预测框。 / A reviewer synchronizes camera views and switches layers to tell human boxes from predictions. ｜角色：具备数据集读权限的所有角色。
- `RF-BRW-RESOURCE` 点云打不开但相机正常，复核人查点云文件的来源和当前授权，确定该找谁恢复读取。 / With cameras visible but the scan missing, a reviewer checks the scan source and access to identify who can restore it. ｜角色：具备数据集读权限的用户与排查无法预览问题的运营/管理员。
- `RF-SCENE-ROBOT` 机器人抓取失败，工程师回放双臂示教，对照关节曲线和画面定位松爪时刻。 / After a failed grasp, the engineer replays both arms and checks joint traces against video to locate the release. ｜角色：管理员、授权研发或只读成员
- `RF-SCENE-CT` 影像复核人从报告提到的位置回到脱敏 CT，逐层核对切片和标注是否对应。 / An imaging reviewer traces a report reference to the de-identified CT and checks annotations across slices. ｜角色：管理员、授权研发或只读成员

## SC-06 样本评估与难例挖掘闭环管理
### EVAL 评估与难例挖掘任务 · 4 项操作
- `RF-EVAL-METRIC` 召回率下滑，算法工程师从漏检明细打开原样本，比对真值和预测图层。 / To investigate lower recall, an engineer opens missed examples and compares reference and prediction layers. ｜角色：所有可读角色可查阅；有数据集管理权限的角色可保存检测结果。
- `RF-MINE-CONFIG` 已有预测还没用完，算法组在七类难例任务里选择合适的判断规则，用现有结果挑出候选。 / Engineers choose among seven mining tasks to shortlist difficult cases from existing outputs. ｜角色：算法工程师、数据运营（具运行权限）
- `RF-MINE-REVIEW` 标注名额有限，审核人逐条看证据，排除参考错误，只交接选中的难例。 / With limited labeling slots, a reviewer excludes reference errors and hands off only selected difficult cases. ｜角色：具有数据集查看权限的运营或研究人员。
- `RF-EVAL-RUNFIRST` 算法工程师拿预标注运行发起评估，在可比范围内对照版本，导出低分或漏检样本供复核。 / An engineer evaluates a pre-labeling run, compares compatible versions and exports low scores or misses for review. ｜角色：算法工程师、质检负责人
### HARD 难例候选清单与复核名单 · 1 项操作
- `RF-MINE-REVIEW` 标注名额有限，审核人逐条看证据，排除参考错误，只交接选中的难例。 / With limited labeling slots, a reviewer excludes reference errors and hands off only selected difficult cases. ｜角色：具有数据集查看权限的运营或研究人员。
### VIEW 保存视图与样本名单 · 1 项操作
- `RF-MINE-REVIEW` 标注名额有限，审核人逐条看证据，排除参考错误，只交接选中的难例。 / With limited labeling slots, a reviewer excludes reference errors and hands off only selected difficult cases. ｜角色：具有数据集查看权限的运营或研究人员。
### DER 派生结果版本 · 1 项操作
- `RF-MINE-CONFIG` 已有预测还没用完，算法组在七类难例任务里选择合适的判断规则，用现有结果挑出候选。 / Engineers choose among seven mining tasks to shortlist difficult cases from existing outputs. ｜角色：算法工程师、数据运营（具运行权限）
### ITEM 样本与修订 · 3 项操作
- `RF-EVAL-METRIC` 召回率下滑，算法工程师从漏检明细打开原样本，比对真值和预测图层。 / To investigate lower recall, an engineer opens missed examples and compares reference and prediction layers. ｜角色：所有可读角色可查阅；有数据集管理权限的角色可保存检测结果。
- `RF-MINE-CONFIG` 已有预测还没用完，算法组在七类难例任务里选择合适的判断规则，用现有结果挑出候选。 / Engineers choose among seven mining tasks to shortlist difficult cases from existing outputs. ｜角色：算法工程师、数据运营（具运行权限）
- `RF-MINE-REVIEW` 标注名额有限，审核人逐条看证据，排除参考错误，只交接选中的难例。 / With limited labeling slots, a reviewer excludes reference errors and hands off only selected difficult cases. ｜角色：具有数据集查看权限的运营或研究人员。
### ANN 样本标注层 · 2 项操作
- `RF-EVAL-METRIC` 召回率下滑，算法工程师从漏检明细打开原样本，比对真值和预测图层。 / To investigate lower recall, an engineer opens missed examples and compares reference and prediction layers. ｜角色：所有可读角色可查阅；有数据集管理权限的角色可保存检测结果。
- `RF-MINE-CONFIG` 已有预测还没用完，算法组在七类难例任务里选择合适的判断规则，用现有结果挑出候选。 / Engineers choose among seven mining tasks to shortlist difficult cases from existing outputs. ｜角色：算法工程师、数据运营（具运行权限）
### PRED 预标注方案及结果 · 1 项操作
- `RF-MINE-CONFIG` 已有预测还没用完，算法组在七类难例任务里选择合适的判断规则，用现有结果挑出候选。 / Engineers choose among seven mining tasks to shortlist difficult cases from existing outputs. ｜角色：算法工程师、数据运营（具运行权限）
### IDX 向量索引与二维画布 · 1 项操作
- `RF-MINE-REVIEW` 标注名额有限，审核人逐条看证据，排除参考错误，只交接选中的难例。 / With limited labeling slots, a reviewer excludes reference errors and hands off only selected difficult cases. ｜角色：具有数据集查看权限的运营或研究人员。
### EXP 导出任务与导出文件 · 1 项操作
- `RF-MINE-REVIEW` 标注名额有限，审核人逐条看证据，排除参考错误，只交接选中的难例。 / With limited labeling slots, a reviewer excludes reference errors and hands off only selected difficult cases. ｜角色：具有数据集查看权限的运营或研究人员。

## SC-07 Agent 环境评测与轨迹复核管理
### ENV 环境版本 · 2 项操作
- `RF-AGT-ASSETS` 同一个代理换了环境就跑不通。评测人核对远端登记的固定版本，验证这对环境和代理能否一起运行。 / After an environment change, the evaluator checks registered revisions and tests the agent and environment together. ｜角色：管理员维护与启停资产、执行配对检查与远程登记；授权运营可查看状态并复用已验证配对回执。
- `RF-AGT-RUN` 任务最终成功，过程却可能违规。评测人分别查终态和执行轨迹，缺轨迹的记录只能按已有结果判断。 / An evaluator checks the outcome and trace for violations even on successful runs. Missing traces limit judgment to available results. ｜角色：评测管理员、具运行权限运营人员
### AGT Agent 版本 · 2 项操作
- `RF-AGT-ASSETS` 同一个代理换了环境就跑不通。评测人核对远端登记的固定版本，验证这对环境和代理能否一起运行。 / After an environment change, the evaluator checks registered revisions and tests the agent and environment together. ｜角色：管理员维护与启停资产、执行配对检查与远程登记；授权运营可查看状态并复用已验证配对回执。
- `RF-AGT-RUN` 任务最终成功，过程却可能违规。评测人分别查终态和执行轨迹，缺轨迹的记录只能按已有结果判断。 / An evaluator checks the outcome and trace for violations even on successful runs. Missing traces limit judgment to available results. ｜角色：评测管理员、具运行权限运营人员
### RUN Agent 评测运行 · 2 项操作
- `RF-AGT-RUN` 任务最终成功，过程却可能违规。评测人分别查终态和执行轨迹，缺轨迹的记录只能按已有结果判断。 / An evaluator checks the outcome and trace for violations even on successful runs. Missing traces limit judgment to available results. ｜角色：评测管理员、具运行权限运营人员
- `RF-AGT-TRACE` 代理在某一步选错工具，复核人逐步核对调用与回执，导出脱敏轨迹交给开发者复现。 / A reviewer traces a wrong tool choice through calls and receipts and exports a redacted trace for developers. ｜角色：具备数据集读权限的算法、测试与运营人员。
### EP 评测回合、执行尝试与轨迹 · 3 项操作
- `RF-AGT-TRACE` 代理在某一步选错工具，复核人逐步核对调用与回执，导出脱敏轨迹交给开发者复现。 / A reviewer traces a wrong tool choice through calls and receipts and exports a redacted trace for developers. ｜角色：具备数据集读权限的算法、测试与运营人员。
- `RF-AGT-RESCORE` 新增评分维度后，评测人用原轨迹单独补评，保留旧分数供对照。 / An evaluator applies a new criterion to the stored trace and keeps the old score for comparison. ｜角色：评测管理员、具复核权限运营人员
- `RF-AGT-REVIEW` 同一失败回合命中多条规则，审核人核实后只收录一次，排除误报。 / A reviewer rejects false alarms and records one confirmed case even when several rules flag the same episode. ｜角色：评测管理员、具复核权限运营人员
### DEC 评分与复核决定 · 2 项操作
- `RF-AGT-RESCORE` 新增评分维度后，评测人用原轨迹单独补评，保留旧分数供对照。 / An evaluator applies a new criterion to the stored trace and keeps the old score for comparison. ｜角色：评测管理员、具复核权限运营人员
- `RF-AGT-REVIEW` 同一失败回合命中多条规则，审核人核实后只收录一次，排除误报。 / A reviewer rejects false alarms and records one confirmed case even when several rules flag the same episode. ｜角色：评测管理员、具复核权限运营人员
### HARD 难例候选清单与复核名单 · 1 项操作
- `RF-AGT-REVIEW` 同一失败回合命中多条规则，审核人核实后只收录一次，排除误报。 / A reviewer rejects false alarms and records one confirmed case even when several rules flag the same episode. ｜角色：评测管理员、具复核权限运营人员
### ITEM 样本与修订 · 1 项操作
- `RF-AGT-RUN` 任务最终成功，过程却可能违规。评测人分别查终态和执行轨迹，缺轨迹的记录只能按已有结果判断。 / An evaluator checks the outcome and trace for violations even on successful runs. Missing traces limit judgment to available results. ｜角色：评测管理员、具运行权限运营人员
### VIEW 保存视图与样本名单 · 0 项操作
### IDX 向量索引与二维画布 · 0 项操作
### EXP 导出任务与导出文件 · 0 项操作

## SC-08 权限共享、对外导出与审计合规治理
### ACL 访问授权 · 4 项操作
- `RF-DS-SHARE` 同事只需看发布结果，负责人核对访问和管理名单，再把对应版本的链接发给他。 / The owner checks reader and manager grants before sharing a release link with a colleague who only needs to view it. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-OWNER` 负责人调岗，交接双方核对数据集和接管人，转交后能查到新的责任人。 / During a role change, both parties check the dataset and successor and verify the new owner after transfer. ｜角色：当前数据集负责人、租户管理员
- `RF-EXP-API` 开发者对照 SDK 和 HTTP 示例，模拟读取第一页，再用游标接着取下一页。 / A developer checks the SDK and HTTP examples and simulates fetching a second page with the first page’s cursor. ｜角色：计划用代码拉取数据集的算法与数据工程师。
- `RF-EXP-PUBLIC` 发布前，负责人按匿名访客视角查看公开页，核对外部读者能看什么、能否导出。 / Before release the owner previews the public page as a guest and checks visibility and export rights. ｜角色：管理者从匿名视角核对即将公开的内容；生产环境面向允许匿名访问的外部消费者。
### EXP 导出任务与导出文件 · 1 项操作
- `RF-EXP-EXPORT` 训练组需要 COCO 标注和原图，交付人按授权范围打包，核对缺件清单再交付。 / The sender packages authorized COCO labels and images for training and checks the missing-file list before handoff. ｜角色：具备数据集版本与下载权限的所有角色（公开导出面向可访问已发布公开集的读者）。
### AUD 操作与访问记录 · 4 项操作
- `RF-DS-SHARE` 同事只需看发布结果，负责人核对访问和管理名单，再把对应版本的链接发给他。 / The owner checks reader and manager grants before sharing a release link with a colleague who only needs to view it. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-OWNER` 负责人调岗，交接双方核对数据集和接管人，转交后能查到新的责任人。 / During a role change, both parties check the dataset and successor and verify the new owner after transfer. ｜角色：当前数据集负责人、租户管理员
- `RF-EXP-API` 开发者对照 SDK 和 HTTP 示例，模拟读取第一页，再用游标接着取下一页。 / A developer checks the SDK and HTTP examples and simulates fetching a second page with the first page’s cursor. ｜角色：计划用代码拉取数据集的算法与数据工程师。
- `RF-AUD-LOG` 合作方报告下载被拒，管理员按时间对照数据集操作和外部访问记录，查明授权是否变过。 / After a partner reports a denied download, an administrator compares dataset changes with external access events to check for grant changes. ｜角色：具备当前数据集读权限的管理员、负责人与审核人员。
### DS 数据集 · 4 项操作
- `RF-DS-SHARE` 同事只需看发布结果，负责人核对访问和管理名单，再把对应版本的链接发给他。 / The owner checks reader and manager grants before sharing a release link with a colleague who only needs to view it. ｜角色：数据集负责人、具管理权限成员
- `RF-DS-OWNER` 负责人调岗，交接双方核对数据集和接管人，转交后能查到新的责任人。 / During a role change, both parties check the dataset and successor and verify the new owner after transfer. ｜角色：当前数据集负责人、租户管理员
- `RF-EXP-PUBLIC` 发布前，负责人按匿名访客视角查看公开页，核对外部读者能看什么、能否导出。 / Before release the owner previews the public page as a guest and checks visibility and export rights. ｜角色：管理者从匿名视角核对即将公开的内容；生产环境面向允许匿名访问的外部消费者。
- `RF-AUD-LOG` 合作方报告下载被拒，管理员按时间对照数据集操作和外部访问记录，查明授权是否变过。 / After a partner reports a denied download, an administrator compares dataset changes with external access events to check for grant changes. ｜角色：具备当前数据集读权限的管理员、负责人与审核人员。
### VER 数据集版本 · 2 项操作
- `RF-EXP-API` 开发者对照 SDK 和 HTTP 示例，模拟读取第一页，再用游标接着取下一页。 / A developer checks the SDK and HTTP examples and simulates fetching a second page with the first page’s cursor. ｜角色：计划用代码拉取数据集的算法与数据工程师。
- `RF-EXP-PUBLIC` 发布前，负责人按匿名访客视角查看公开页，核对外部读者能看什么、能否导出。 / Before release the owner previews the public page as a guest and checks visibility and export rights. ｜角色：管理者从匿名视角核对即将公开的内容；生产环境面向允许匿名访问的外部消费者。
### ITEM 样本与修订 · 1 项操作
- `RF-EXP-EXPORT` 训练组需要 COCO 标注和原图，交付人按授权范围打包，核对缺件清单再交付。 / The sender packages authorized COCO labels and images for training and checks the missing-file list before handoff. ｜角色：具备数据集版本与下载权限的所有角色（公开导出面向可访问已发布公开集的读者）。
### RES 资源引用 · 1 项操作
- `RF-EXP-EXPORT` 训练组需要 COCO 标注和原图，交付人按授权范围打包，核对缺件清单再交付。 / The sender packages authorized COCO labels and images for training and checks the missing-file list before handoff. ｜角色：具备数据集版本与下载权限的所有角色（公开导出面向可访问已发布公开集的读者）。
