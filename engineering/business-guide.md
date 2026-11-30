# 业务场景说明：Orient Data 帮算法与数据团队解决哪些问题

构建：4372 候审

先看数据如何转一圈，再从八个已演示场景查具体操作和研发对象。最后一章是具身 Episode 的方案说明。平台负责数据管理、评估与难例挖掘；人工标注系统与下游训练的闭环对接属于未来规划。

正文可离线阅读。对照链接需要同目录的研发参考首页。

## 目录

- [0. 全景闭环](#guide-flywheel)
- [1. 多源数据接入与版本管理](#guide-ingest)
- [2. 多模态浏览、检索与切片查看](#guide-browse)
- [3. 标注本体与模型预标注](#guide-labels)
- [4. 质量检查、文档解析与数据策展](#guide-curate)
- [5. 样本评估](#guide-evaluate)
- [6. 难例挖掘（样本输出）](#guide-mine)
- [7. Agent 环境评测与轨迹难例](#guide-agent)
- [8. 权限治理、标准导出与审计](#guide-govern)
- [9. 规划扩展](#guide-embodied)

<a id="guide-flywheel"></a>

## 0. 全景闭环：Orient Data 的数据飞轮如何运转

例：从日间道路图的已发布版本出发，补夜雨数据，再用预标注候选与独立人工参考做评估。误检、漏检、错类或过程规则违例带着证据进入人工复核，形成固定清单，供下一轮筛选、补数或重评。查询视图保存筛选口径，交接和重跑使用固定成员名单。

图中实线是平台内数据流转；两条虚线是未来生态对接。平台内人工复核负责判断候选与沉淀清单。外部人工标注、训练和 Agent 迭代由下游系统完成，回流后复用平台的导入或评估口径。

挖掘阶段可以用双预测源分歧在无真值时提出候选，也可先排已知质量异常和最极端尾部。人工确认的真难例进难例库；疑似错标或脏数据走送标修正或剔除。经多种子扩召回及送标前相似去重得到固定名单，交给下一轮标注与评测。

同一数据集、版本、子集与样本修订的送修状态跨任务生效；上一轮确认保留作历史证据，解除送修前不再作为真难例发出。

### 一期与二期范围

- **一期｜统一术语与平台边界**：用「提交方式」区分 Web／SDK／CLI／API，用「数据来源」说明输入来自哪里；统一经「新建难例发现任务」选择证据来源。平台做数据管理、评测和难例挖掘；训练与外部人工标注由外部系统执行。 验收：核对入口、帮助、回执、结果、在线及离线研发说明使用同一组词；训练只作为下游使用场景，不出现可在平台发起训练的承诺。

```text
接入与版本底座 → 挑数据与策展 → 本体与预标注 → 评估与难例挖掘 → 人工复核与清单沉淀
                      ↑______________________________________________│ 下一轮策展
［未来对接］待核验清单和候选预测 ⇢ 人工标注 ⇢ 经确认的 ground_truth ⇢ 导入
［未来对接］固定版本数据包 ⇢ 模型训练或 Agent 迭代 ⇢ 新版预测或新版 Agent ⇢ 同口径复评
```

### 阶段流转对照

| 阶段 | 每环输入 | 平台做什么 / 如何交接 | 产出 | 对应章节、对象与场景 |
|---|---|---|---|---|
| 0 · 接入与版本底座 | 本地文件、SQL 表、仓库、S3 · BYOS | 确认来源、字段与目标子集；仅向草稿写入，发布后固定成员与字段。 | 导入回执、草稿和不可变发布版本 | [1. 多源数据接入与版本管理](#guide-ingest) · [IMP](index.html#uml/IMP) · [VER](index.html#uml/VER) · [SC-01](index.html#scenarios/SC-01) · [SC-03](index.html#scenarios/SC-03) |
| 1 · 挑数据与策展 | 版本、子集、查询或上一轮复核清单 | 搜索、质量检查与筛选，区分可重复查询的视图和固定名单。 | 待运行或待复核的样本名单 | [2. 多模态浏览、检索与切片查看](#guide-browse) · [4. 质量检查、文档解析与数据策展](#guide-curate) · [VIEW](index.html#uml/VIEW) · [ITEM](index.html#uml/ITEM) · [SC-05](index.html#scenarios/SC-05) |
| 2 · 本体与预标注 | 固定样本名单、目标字段和本体版本 | 配置类别映射、试跑并保存独立预测层。 | 候选预测、任务结果与来源版本 | [3. 标注本体与模型预标注](#guide-labels) · [ONT](index.html#uml/ONT) · [PRED](index.html#uml/PRED) · [ANN](index.html#uml/ANN) · [SC-04](index.html#scenarios/SC-04) |
| 3 · 评估与难例挖掘 | 参考和预测；或本机 Agent 运行与步骤证据 | 在可评价范围计算指标，按信号查找候选，保留未评价原因。 | 经人工分流的难例与送修清单；可从种子扩召回，去重后形成固定待标名单。 | [5. 样本评估](#guide-evaluate) · [6. 难例挖掘（样本输出）](#guide-mine) · [7. Agent 环境评测与轨迹难例](#guide-agent) · [EVAL](index.html#uml/EVAL) · [RUN](index.html#uml/RUN) · [HARD](index.html#uml/HARD) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) |
| 4 · 人工复核与清单沉淀 | 候选样本、命中原因、可核对的证据 | 回原样本核查，保留或排除，固定成员后交接给下一轮策展。 | 复核判定、固定名单或导出包 | [6. 难例挖掘（样本输出）](#guide-mine) · [7. Agent 环境评测与轨迹难例](#guide-agent) · [8. 权限治理、标准导出与审计](#guide-govern) · [DEC](index.html#uml/DEC) · [HARD](index.html#uml/HARD) · [EXP](index.html#uml/EXP) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) · [SC-08](index.html#scenarios/SC-08) |
| 未来对接 · 人工标注 | 平台导出的待核验名单与候选预测 | 外部标注完成删误检、改错框/错类、补漏标；回流时显式映射和确认。 | 经确认的独立 `ground_truth` 标注层 | [3. 标注本体与模型预标注](#guide-labels) · [8. 权限治理、标准导出与审计](#guide-govern) · [ANN](index.html#uml/ANN) · [IMP](index.html#uml/IMP) · [EXP](index.html#uml/EXP) · [SC-04](index.html#scenarios/SC-04) · [SC-08](index.html#scenarios/SC-08) |
| 未来对接 · 模型训练与 Agent 迭代 | 固定版本数据包（JSONL / Parquet / COCO / YOLO 等） | 下游训练或迭代 Agent，带着版本与预测回平台按同口径评估或复测。 | 新版模型预测或新版 Agent、同口径复测结果 | [5. 样本评估](#guide-evaluate) · [7. Agent 环境评测与轨迹难例](#guide-agent) · [8. 权限治理、标准导出与审计](#guide-govern) · [EXP](index.html#uml/EXP) · [VER](index.html#uml/VER) · [EVAL](index.html#uml/EVAL) · [AGT](index.html#uml/AGT) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) · [SC-08](index.html#scenarios/SC-08) |

**研发快速对照**

- 核心对象：[DS](index.html#uml/DS) · [VER](index.html#uml/VER) · [VIEW](index.html#uml/VIEW) · [ONT](index.html#uml/ONT) · [PRED](index.html#uml/PRED) · [EVAL](index.html#uml/EVAL) · [HARD](index.html#uml/HARD) · [ANN](index.html#uml/ANN) · [EXP](index.html#uml/EXP)
- 管理场景：[SC-01](index.html#scenarios/SC-01) · [SC-03](index.html#scenarios/SC-03) · [SC-04](index.html#scenarios/SC-04) · [SC-05](index.html#scenarios/SC-05) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) · [SC-08](index.html#scenarios/SC-08)
- 功能清单：[RF-DS-VERSION](index.html#list/RF-DS-VERSION) · [RF-BRW-FILTER](index.html#list/RF-BRW-FILTER) · [RF-PRE-CONFIG-RUN](index.html#list/RF-PRE-CONFIG-RUN) · [RF-EVAL-METRIC](index.html#list/RF-EVAL-METRIC) · [RF-MINE-CONFIG](index.html#list/RF-MINE-CONFIG) · [RF-MINE-REVIEW](index.html#list/RF-MINE-REVIEW) · [RF-EXP-EXPORT](index.html#list/RF-EXP-EXPORT)
- 现阶段边界：实线表示已演示的平台内流程，部分推理、外源或执行使用本机示例。虚线表示未来生态对接，当前没有自动回流、外部人工标注或训练运行入口。

<a id="guide-ingest"></a>

## 1. 多源数据接入与版本管理：把散在各处的数据变成可以追溯的一版数据

假设自动驾驶团队要补一批夜间道路图像：图片在客户对象存储，清单可能来自数仓，人工框也可能随本地文件交来。先预览来源，确认这一批究竟包含哪些行和文件，再对齐字段、配对关系与目标子集，最后提交导入。预览和确认 SQL 范围只给出候选名单，真正提交后才写入样本并产生回执；出了问题能回到该批次查来源和失败明细。

直接从客户对象存储导入时，下拉用连接名、服务商或存储类型和可读位置区分连接。可浏览时进入授权子目录勾选文件；只能读取时，选一份来源清单或一次粘贴多条完整路径。文件逐条预检，处理无效行后再固定范围；图片对由同一清单行的字段声明。实际提交后，从回执或样本来源查看使用的连接和对象路径。Amazon S3 和 S3 兼容连接均为本机演示配置。

存放在哪和能读什么是两件事。选择客户自有存储（BYOS）或使用受控引用，要按配置区分授权写入的副本与留在原处的客户文件。采用受控引用时，平台不搬运原件。打开已导入的图片对，每个窗格按该字段的引用和当前授权显示对应本机示例图片；撤权、缺资源或图片解码失败时显示原因并保留路径。只有表读取权、没有媒体读取权时，不读取媒体。

打开道路场景图像集 `ds_road_202611` 就能看到为什么要分开：已发布的 `V1.0` 是日间基线，`V1.1` 草稿用来补 `night` 子集。移动样本时，目标子集、划分和成员一起保存；刷新后仍可对账。发布固定的旧版不随草稿变化。本机演示的发布与移动回读只在同一浏览器的同源存储中有效。

### 一期与二期范围

- **一期｜对象存储集成与位置授权**：对象存储连接只在「集成管理 → 数据源」维护。区分服务商与接入协议；AWS 是服务商，S3 兼容描述接口能力。仅按当前适配器验证连接，不能把 S3 兼容视为已支持所有厂商或原生协议。同一源的每个桶/前缀分别校验列目录、读取、写入后回读。导入复用已有连接和授权位置，可浏览时多选，不可浏览时用来源清单或逐行粘贴；回执记录实际参与对象与授权修订。 验收：验证授权子目录多选与取消、无列目录权时清单与粘贴批量提交且零列举、越界和重复行阻断、只读位置不能作为保存目标、已引用位置不可移除；权限撤销时不得部分写入。本机夹具不证明生产云端操作。
- **二期｜SQL 与数据表接入**：登记已授权连接和表，参数化查询，预览后固定候选名单、源修订和规则，映射至目标可写草稿子集；再次查询产生新输入。关联媒体按独立读授权和完整对象键读取。 验收：核对查询快照、实际写入和重复跳过；全部跳过仍产回执且不新增资源引用。源修订或授权变更时不得沿用旧凭证；支持范围、隔离及吞吐单独验收。本机 SQL 示例不代表数据库已接通。
- **二期｜导入升字段规则和外部标注映射**：一期已确认字段按兼容映射或另建子集，外部参考可按普通字段保存并在评估中显式引用。二期在具管理权限的草稿上，显式预览并确认字段规则升版；外部标注显式选择类型、资源字段、坐标或时码及本体版本，保存来源和结果层，不自动成为人工审定真值。 验收：预览新增列、旧值处理和受影响记录；取消或校验失败不改字段规则和发布快照；拒绝未知类别、缺资源或维度不匹配；回执能回查错误和实际层。生产迁移、幂等和跨来源身份另验。

**研发快速对照**

- 核心对象：[DS](index.html#uml/DS) · [VER](index.html#uml/VER) · [IMP](index.html#uml/IMP) · [LOC](index.html#uml/LOC) · [SUB](index.html#uml/SUB) · [SPL](index.html#uml/SPL) · [FIELD](index.html#uml/FIELD) · [TRASH](index.html#uml/TRASH) · [SRC](index.html#uml/SRC) · [QUERY](index.html#uml/QUERY) · [STORE](index.html#uml/STORE) · [FILE](index.html#uml/FILE) · [MODEL](index.html#uml/MODEL)
- 管理场景：[SC-01](index.html#scenarios/SC-01) · [SC-02](index.html#scenarios/SC-02) · [SC-03](index.html#scenarios/SC-03)
- 功能清单：[RF-IMP-SOURCE-LOCAL](index.html#list/RF-IMP-SOURCE-LOCAL) · [RF-IMP-SQL-PREP](index.html#list/RF-IMP-SQL-PREP) · [RF-IMP-REPO-OBJ](index.html#list/RF-IMP-REPO-OBJ) · [RF-IMP-SUBMIT](index.html#list/RF-IMP-SUBMIT) · [RF-DS-VERSION](index.html#list/RF-DS-VERSION) · [RF-DS-CATALOG](index.html#list/RF-DS-CATALOG) · [RF-DS-METADATA](index.html#list/RF-DS-METADATA) · [RF-DS-CREATE](index.html#list/RF-DS-CREATE) · [RF-DS-DIFF](index.html#list/RF-DS-DIFF) · [RF-DS-DELETE](index.html#list/RF-DS-DELETE) · [RF-DS-RECYCLE-RESTORE](index.html#list/RF-DS-RECYCLE-RESTORE) · [RF-DS-RECYCLE-CLEANUP](index.html#list/RF-DS-RECYCLE-CLEANUP) · [RF-DS-ROLLBACK](index.html#list/RF-DS-ROLLBACK) · [RF-SUB-CREATE-COPY](index.html#list/RF-SUB-CREATE-COPY) · [RF-SUB-MERGE-REMOVE](index.html#list/RF-SUB-MERGE-REMOVE) · [RF-SUB-SCHEMA](index.html#list/RF-SUB-SCHEMA) · [RF-SUB-LAYOUT](index.html#list/RF-SUB-LAYOUT) · [RF-SPL-MANAGE](index.html#list/RF-SPL-MANAGE) · [RF-ITEM-MOVE](index.html#list/RF-ITEM-MOVE) · [RF-ITEM-DELETE](index.html#list/RF-ITEM-DELETE) · [RF-INT-DATASOURCE](index.html#list/RF-INT-DATASOURCE) · [RF-INT-S3-LOC](index.html#list/RF-INT-S3-LOC) · [RF-INT-MODEL](index.html#list/RF-INT-MODEL) · [RF-STO-BUCKET](index.html#list/RF-STO-BUCKET) · [RF-STO-FILES](index.html#list/RF-STO-FILES) · [RF-STO-USAGE](index.html#list/RF-STO-USAGE) · [RF-IMP-HISTORY](index.html#list/RF-IMP-HISTORY) · [RF-IMP-REQUERY](index.html#list/RF-IMP-REQUERY) · [RF-IMP-HISTORY-RETRY](index.html#list/RF-IMP-HISTORY-RETRY) · [RF-IMP-PROGRAM](index.html#list/RF-IMP-PROGRAM) · [RF-JOB-TRACK](index.html#list/RF-JOB-TRACK)
- 现阶段边界：本机可读本地文件并演示入库、回执和版本；数仓、仓库和客户 S3 使用本机模拟，生产连接、权限撤销和写入语义待确认。

<a id="guide-browse"></a>

## 2. 多模态浏览、检索与切片查看：从一大批图文音视频里找出同一类样本

假设算法同事收到一句反馈：“雨夜右侧画面看不清。”在 `ds_road_202611` 先选 `night` 子集，再筛 `weather` 为雨天，或打开演示里已存好的「夜间雨天低照度」视图。打开任一条样本，可以在同一查看器核对 `screenshot` 和 `screenshot_right`；不必在两个文件夹里猜哪两张图是一组。换到客服数据 `ds_cs_202610`，也可以围绕一条 `question` 同看 `recording`、`screen_video` 与 `screenshot`。

字段能描述的条件先用筛选；只知道“想找像这张图的画面”时，再用文本、媒体或参考样本检索。有可用索引才对其覆盖的样本做相似排序，检索本身不依赖二维投影。浏览始终落在一个子集内，「全部划分」仍然只取这个子集。

下次要重复排查时，保存筛选视图，并把需要复看的结果版本一并固定。要交给同事逐条复核时，先确认命中的样本再固化为名单；一个视图保存的是查询口径，不能把它当作已经交接的固定成员清单。

核对驾驶样本时，主视图优先显示行车视频字段。底部「同步：dashcam_video · subtitle」列出实际联动字段，窗格的「同步」标识区分同步媒体与独立的静态图片。

**研发快速对照**

- 核心对象：[ITEM](index.html#uml/ITEM) · [RES](index.html#uml/RES) · [VIEW](index.html#uml/VIEW) · [IDX](index.html#uml/IDX)
- 管理场景：[SC-05](index.html#scenarios/SC-05)
- 功能清单：[RF-BRW-FILTER](index.html#list/RF-BRW-FILTER) · [RF-BRW-VIEWER](index.html#list/RF-BRW-VIEWER) · [RF-BRW-SEARCH](index.html#list/RF-BRW-SEARCH) · [RF-BRW-VIEW](index.html#list/RF-BRW-VIEW)
- 现阶段边界：本机可筛选、查看和保存视图；相似排序使用本地示例特征，生产向量编码、召回质量与规模待确认。

<a id="guide-labels"></a>

## 3. 标注本体与模型预标注：先把模型输出变成可检查的候选标签

假设要给一批道路图补框。`ds_road_202611` 已有前视图 `screenshot` 的人工参考 `gt_detections`，也带有预测字段 `pred_yolov8`。再做右侧图时，选 `screenshot_right`、检测模型和本体版本 `ontv_road_10`，先试跑，核对模型类别映射，再提交固定名单。示例任务 `PRE-ROAD-002` 跑的就是右侧图；其中有正常跑完但没达到阈值的样本，应该和请求失败分开查。

在预标注结果里检查候选框。删误检、改错框或错类、补漏标需要人工标注。未来可对接外部标注环节并回流经确认的 `ground_truth`；当前可按已有导入规则接收人工参考文件。真值、附加标注与模型预测各自保存，预标注运行不会改写真值。

例如「靠近」是一项可单独保存的关系定义，本体里只填写名称、颜色和说明。实际标注时，在同一张图中选中某个行人框和某辆车的框建立一条关系；有向关系按所选起点和终点保存顺序。本机仅演示定义管理，关系实例的创建与接回留待外部标注联调。

**研发快速对照**

- 核心对象：[ONT](index.html#uml/ONT) · [PRED](index.html#uml/PRED) · [ANN](index.html#uml/ANN) · [UNIT](index.html#uml/UNIT)
- 管理场景：[SC-04](index.html#scenarios/SC-04)
- 功能清单：[RF-ONT-BIND](index.html#list/RF-ONT-BIND) · [RF-PRE-CONFIG-RUN](index.html#list/RF-PRE-CONFIG-RUN) · [RF-PRE-RESULTS](index.html#list/RF-PRE-RESULTS) · [RF-IMP-PAIR-MAP](index.html#list/RF-IMP-PAIR-MAP) · [RF-ONT-MANAGE](index.html#list/RF-ONT-MANAGE) · [RF-PRE-SCHEME](index.html#list/RF-PRE-SCHEME) · [RF-BRW-SUBSAMPLE](index.html#list/RF-BRW-SUBSAMPLE)
- 现阶段边界：本机可配置本体、映射并查看叠加结果；模型执行与重试使用演示数据，生产推理服务和结果持久化待确认。

<a id="guide-curate"></a>

## 4. 质量检查、文档解析与数据策展：决定下一批数据该留什么、补什么、送审什么

策展就是带着目的挑数据。假设准备发布一批图文对，`ds_caption_pairs` 里有重复图，也有图和文字各自正常、配到一起却说不通的样本。先决定查什么：给 `image` 或 `caption` 勾选本次要跑的检测项，再执行质量扫描。用精确或近似重复检查找待去重的内容，用跨模态一致性筛疑似错配；信号命中后回原样本确认，同图不同文也可能应该保留。

只想补某类样本时，可以先语义检索，再打开二维语义画布看哪些样本聚在一起、哪些区域缺覆盖。框选后回到样本页复核，把筛选和使用的结果版本存成视图。历史扫描和派生结果版本保留，方便解释同一筛选为什么在两次运行后命中不同。用名单决定留、补、送审，检查任务本身不替团队删样本。

文档也有类似问题。`ds_documents_review` 的 `file` 有手册和回执，也有待补附件。解析可从可读文档提取正文或表格，先看预览，再补写草稿；原件保留，单独撤回这次写入时也不会抹掉后来的修改。

### 一期与二期范围

- **一期｜文档解析补写结果**：解析正文或结构后补写到原样本旁的派生字段，保留文件来源、页或段定位与任务归属；不自动生成独立样本。 验收：可从结果追到原文件和位置；重试只补未完成部分，撤回只移除此任务拥有且未被后续更改的值。
- **二期｜长文切片并生成独立样本**：独立拆样任务固定原文版本，选择切片规则、目标可写草稿子集和划分，预览输出。每片生成独立样本身份，保留父样本、原文偏移或页段定位及规则版本。与原样本解析补写及媒体对象裁剪区分。 验收：重跑同一输入与规则能追查重复记录，无权写入或字段不兼容不得提交；验证历史原样本不变、切片可跳回原文、失败可按回执定位。Demo 无独立已验证提交入口。

**研发快速对照**

- 核心对象：[DER](index.html#uml/DER) · [JOB](index.html#uml/JOB) · [IDX](index.html#uml/IDX) · [VIEW](index.html#uml/VIEW)
- 管理场景：[SC-05](index.html#scenarios/SC-05)
- 功能清单：[RF-EXP-QUALITY](index.html#list/RF-EXP-QUALITY) · [RF-EXP-DUPLICATE](index.html#list/RF-EXP-DUPLICATE) · [RF-EXP-CONSISTENCY](index.html#list/RF-EXP-CONSISTENCY) · [RF-EXP-CANVAS](index.html#list/RF-EXP-CANVAS) · [RF-EXP-DOCPARSE](index.html#list/RF-EXP-DOCPARSE) · [RF-EXP-HISTORY](index.html#list/RF-EXP-HISTORY) · [RF-BRW-SELECT](index.html#list/RF-BRW-SELECT) · [RF-BRW-RESOURCE](index.html#list/RF-BRW-RESOURCE) · [RF-EXP-INDEX](index.html#list/RF-EXP-INDEX)
- 现阶段边界：本机可选项扫描、查看历史、框选样本并解析示例文档；部分媒体特征、投影及任务调度为模拟，生产 OCR、算力和质量口径待确认。

<a id="guide-evaluate"></a>

## 5. 样本评估：从「分数变了」追到「具体错在哪」

假设夜间检测的召回掉了。在 `ds_road_202611` 选 `night`，指定前视 `screenshot`、参考 `gt_detections` 和预测 `pred_yolov8`。检测评估按类别和框的重叠程度（IoU）匹配；在 `weather` 切片里再看雨天样本有多少误检或漏检，点进去核对具体框。保存评估时，逐条样本可得到派生列 `eval.tp`、`eval.fp`、`eval.fn` 和 `eval.iou`，方便回浏览页继续找错例。

比较两版模型前，先确认实际计分的是同一批样本，用的是同一份参考标注、同一类别映射和阈值。客服示例 `ds_cs_202610` 用 `PRE-DEMO-002` 和 `PRE-DEMO-005` 的 `screenshot` 检测结果演练配对；两项都是任务结果，即使选在参考侧也不是独立人工真值。默认范围有 1,200 条，但两侧都可用的样本才计分。先看「评估覆盖」，再读分数。

没有参考或预测时，面板直接指出缺项；切换到有材料的资源、版本或子集，也可到预标注记录确认任务是否已完成。切换子集后仍留在评估面板，新范围重新校验，切回可恢复兼容选择。能管理数据集的成员可以在可写草稿补充参考，或从数据浏览选择样本配置演示预标注。

如果预测正常跑完、明确返回空框，它仍是可评价结果；参考里有框时就可能产生漏检。点击「评估覆盖」中的计数或具体原因，能定位缺值、未执行、失败、未纳入任务或结构无效的原样本。只缺一侧、两侧均不可用和可评价分组互斥；零可评价不生成分数。检测保存记录会列出可评价数和范围总数，数据浏览下载 JSONL 时未计分样本的派生值保留为 `null`。

真值和预测都明确没有框时，该样本仍计入覆盖，TP、FP、FN 都是 0；需要框作分母的指标显示「—」。只有漏检时召回率是 0，只有误检时查准率是 0。保存明细保留这一差别，两次运行只有相应指标都有数值才显示差值。双空样本原生导出的三个计数仍为 0，没有匹配的 IoU 为 `null`。

单标签、多标签、语音转写和多边形分割也可以比较已有材料：分别需要单个类别、类别集合、同一音频文本和归一化多边形。此页的评分都要参考与预测；覆盖率只说明有多少条能评价。客服双任务例子仅用于演示参照差异。

### 一期与二期范围

- **一期｜覆盖分母、真零与空值**：范围总数与可评价计数分开。有效空预测可在参考有效时参与评价，且是可评价子集；按可评价、仅参考不可用、仅预测不可用、两侧均不可用和适用的配对计算限制互斥计数。预测缺失、失败或无效、未参跑和参考不可用另按原因分解。某发现条件的命中率只能除以可判定该条件的记录；不可计算为 null，可计分的 0 保持数值。没有有效匹配的 IoU 为 null。 验收：用包含真零、空预测、缺失、失败和未参跑的固定样例，比对结果页、下钻名单、保存派生值和导出；正常空不可在总数重复累加。
- **二期｜整体检测 mAP 的生产口径**：对固定参考、预测和范围在集合级计算 AP 与 mAP。明确 IoU 阈值、匹配及置信度排序、类别参与规则、插值及聚合协议；按协议管理无真值类别和空预测。当前 2D 本机显示 mAP@0.5 与 mAP@0.5:0.95，不能将其当作生产协议已签收。 验收：固定带多类别、真零、无真值类别、漏检和重复预测的基准样例，与独立参考实现逐类别、逐阈值对账；保存版本、协议及覆盖计数。具体生产协议和容差待确认。

**研发快速对照**

- 核心对象：[EVAL](index.html#uml/EVAL) · [ANN](index.html#uml/ANN) · [ITEM](index.html#uml/ITEM) · [DER](index.html#uml/DER)
- 管理场景：[SC-06](index.html#scenarios/SC-06)
- 功能清单：[RF-EVAL-METRIC](index.html#list/RF-EVAL-METRIC) · [RF-BRW-FILTER](index.html#list/RF-BRW-FILTER) · [RF-BRW-VIEWER](index.html#list/RF-BRW-VIEWER)
- 现阶段边界：本机即时比较已有结果，不调用模型。只读成员可查看；仅检测且有管理权限可保存运行与派生。生产异步评估、试跑及重试未在此页实现。

<a id="guide-mine"></a>

## 6. 难例挖掘（样本输出）：把模型处理不好的样本筛成可复核的清单

假设道路团队下周只来得及复核几十条样本。进「难例发现」页，在顶栏点唯一的「+ 新建难例发现任务」，在证据选择器里进入样本难例发现向导。选定 `ds_road_202611` 范围，拿 `pred_yolov8` 与 `gt_detections` 比，按漏检或误检筛选。复核人可回原样本查原因和证据，再决定保留、排除或把固定名单送下一轮核验。

参考没有准备好时，可以选低置信度、分类预测不确定性，或用同版本、同子集、同输入的两组已有预测做模型分歧对照，例如道路 `PRE-ROAD-001` 对 `PRE-ROAD-005`。只计算双源材料有效的样本；缺源或失败保留 `null`。这些弱信号仅供复核，不能直接判任一模型错。

交付给团队的是样本、命中原因和可复核证据。来源模型和配置用来追溯；平台不做模型排名或训练。

页内的「交互运行难例发现记录」和「样本难例发现任务（已有模型输出）」分别显示历史记录。选择器按当前数据集、版本、子集和划分显示两条路径是否可用。只读可看有权的记录，不能建任务；受限访客不开放建任务。

先勾选质检门禁排除已知的模糊、黑帧、空白或缺附件；在检查与结果看具体剔除量。开启半难区间，填写上下界或排除最极端的 5% 尾部。高置信度与独立真值冲突时标记疑似错标，仅作审标线索，不自动改写真值。

逐条复核为确认真难例（进难例库）、疑似错标或脏数据（送标注修正或剔除）、排除（非问题）。结果筛选与导出按去向分开，送修名单不会混入难例库。

从结果或难例库勾选多条种子，选兼容索引和目标划分；默认排除种子和已有真值，合并重复命中并保留最相似种子及分数。送标前按相似度预览代表样本，再保存固定视图、转入可写草稿或下载待标数据包。没有索引时可以直接用原名单。

正式任务的复核和固定名单保存在当前浏览器，刷新后可以继续；内置例子仅供查看。已打开的送标窗在执行时重查样本修订。解除送修要填写理由，之前的确认与送修不改写。

**研发快速对照**

- 核心对象：[EVAL](index.html#uml/EVAL) · [HARD](index.html#uml/HARD) · [ITEM](index.html#uml/ITEM) · [PRED](index.html#uml/PRED) · [IDX](index.html#uml/IDX) · [VIEW](index.html#uml/VIEW) · [EXP](index.html#uml/EXP)
- 管理场景：[SC-06](index.html#scenarios/SC-06)
- 功能清单：[RF-MINE-CONFIG](index.html#list/RF-MINE-CONFIG) · [RF-MINE-REVIEW](index.html#list/RF-MINE-REVIEW)
- 现阶段边界：双源差异、门禁、区间和分流在本机可运行；特征检索和部分评分为本机模拟。生产推理、向量库、跨设备和多人协同及外部送修服务待确认。训练期的在线难例采样、损失重加权和训练批次策略归下游训练环节，本平台只管理数据、评测和挖掘。

<a id="guide-agent"></a>

## 7. Agent 环境评测与轨迹难例：最终回答对了，也要查过程有没有查错或越权

假设客服退款助手偶尔会拿旧单回答。进入 `ds_cs_202610` 的「难例发现」，点击顶栏「+ 新建难例发现任务」。只有已有问答时走样本难例发现向导；当前范围命中退款模板时，可进入交互难例发现配置，在本机 `refund-desk@1` 生成步骤证据。`first-refund@1` 按首条记录取单，可能答成旧单；`first-refund@3` 能答对，却多读了一张无关旧单。

一次运行可以组合检查最终回复、业务终态和过程约束，也可只选结果规则。比如 `constraint_minimal_read` 检查是否读了非目标旧单。复核按「整批运行 → 该条样本 → 本次尝试 → 第几步」（`run` → `episode` → `attempt` → `seq`）追溯，核对 `listRefunds`、`readRefund`、`reply` 的顺序和对象。保留证据后，才能把确认的失败送入轨迹难例库。

没有过程轨迹时，过程规则报不可判定；没有终态证据，也不能拿回答文字当作终态。证据缺失不抹掉已证实的结果命中。外部轨迹导入和远程执行沙箱还未接入，登记待验证资产不能把它放进可运行列表。

正式执行最多 20 个回合（样本数 × 重复次数）。入页超过上限时，先缩小名单或回到原筛选，再试跑和提交。

**研发快速对照**

- 核心对象：[ENV](index.html#uml/ENV) · [AGT](index.html#uml/AGT) · [RUN](index.html#uml/RUN) · [EP](index.html#uml/EP) · [DEC](index.html#uml/DEC) · [HARD](index.html#uml/HARD)
- 管理场景：[SC-07](index.html#scenarios/SC-07)
- 功能清单：[RF-AGT-ASSETS](index.html#list/RF-AGT-ASSETS) · [RF-AGT-RUN](index.html#list/RF-AGT-RUN) · [RF-AGT-TRACE](index.html#list/RF-AGT-TRACE) · [RF-AGT-REVIEW](index.html#list/RF-AGT-REVIEW) · [RF-AGT-RESCORE](index.html#list/RF-AGT-RESCORE)
- 现阶段边界：本机可运行固定退款环境、看轨迹与复核；远程登记仅可保存草稿，外部轨迹导入和生产沙箱未接入。

<a id="guide-govern"></a>

## 8. 权限治理、标准导出与审计：把核验好的数据安全交给能用它的人

假设道路团队要把 `ds_road_202611` 的已发布 `V1.0` 交给下游训练。先确认谁能读取、管理或执行导出，只读成员不能凭深链改版本或权限。再按实际交付范围选格式：行记录可以用 `JSONL` 或 `Parquet`，检测标注可以用 `COCO` 或 `YOLO`。拿到包先检查 `manifest.json` 的版本、范围和数量；勾选原件时，再看 `assets/missing.json`。遇到未授权或缺失的媒体，不把引用当成已交付原件。

若要让外部人员看，管理者先确认许可证与来源授权，再用匿名视角预览符合公开条件的已发布数据。草稿、独立预标注结果、内部任务和操作记录不会出现在匿名页；预览也不会替管理员改权限。发生误分享或对账争议时，回操作记录查是谁在什么范围做了发布、授权或导出。训练由拿到包的下游团队发起。

### 一期与二期范围

- **一期｜负责人最低有效管理权**：访问范围和管理权限分别配置，负责人保留最低有效管理权；指定管理列表为空也不剥夺负责人。应用到写入时须按当前身份重新检查。 验收：从空名单或变更后的指定列表确认负责人仍可管理，非授权者从公开深链和已打开写窗都不能写；转移后核对新旧负责人实际权限。Demo 身份为示例。
- **二期｜私有与跨租户扩展权限**：新增私有管理范围与跨租户扩展授权，定义可邀请主体、范围、有效期、撤销和审计；不得绕过负责人最低权限，也不继承不相关租户的访问权。 验收：以不同租户主体验证入口、深链、提交、访问制品与撤权；管理员例外、分享模型及权限合同须在实现前定稿。
- **二期｜扩展导出、字段选择与原件包**：一期为 CSV／JSONL、全字段、资源 URI 和清单。二期增加字段选择与格式映射、COCO／YOLO／HF Datasets／WebDataset／Parquet、原件与缺项清单，提交时固定版本、名单、列和资源策略；按实际资源和导出权限授权。 验收：用目标格式读取器验证列、标注坐标和原件映射；缺文件、无权和部分成功分别出回执，不将缺失资源写成成功，核对原件包容量与链接到期。本机能读写部分格式，外部云原件下载和互操作仍须验收。

**研发快速对照**

- 核心对象：[ACL](index.html#uml/ACL) · [EXP](index.html#uml/EXP) · [AUD](index.html#uml/AUD) · [VER](index.html#uml/VER)
- 管理场景：[SC-08](index.html#scenarios/SC-08)
- 功能清单：[RF-DS-SHARE](index.html#list/RF-DS-SHARE) · [RF-EXP-EXPORT](index.html#list/RF-EXP-EXPORT) · [RF-EXP-PUBLIC](index.html#list/RF-EXP-PUBLIC) · [RF-AUD-LOG](index.html#list/RF-AUD-LOG) · [RF-DS-OWNER](index.html#list/RF-DS-OWNER) · [RF-EXP-API](index.html#list/RF-EXP-API)
- 现阶段边界：本机可验证角色操作范围、生成下载包并预览匿名视角；真实公开站点、云原件鉴权和生产审计待确认。

<a id="guide-embodied"></a>

## 9. 规划扩展：面向具身智能 Episode（LeRobot / MCAP）的字段、导入与展示设计

**规划扩展 / 方案说明**

面向机器人和传感器采集数据，一条成员记录表示一个可回放的物理 Episode，复用样本、子集与版本治理。本章中的字段、容器指针和同步操作列为规划，不标为本机可运行。

### 沿用多字段组合与同步组

现有 `video`、`audio`、`segments`、`temporal_detections`、`point_cloud`、`detections_3d` 已提供媒体、时序标注和 3D 结构；沿用 `displayLayout.arrangement = timeline` 与 `syncGroup`，每一路独立定义、授权与导出，避免造一个无法按字段查询或替换的黑盒 Episode 类型。

数据资产层的物理/具身 Episode 是一段采集记录，可用 `item_id` 及版本定位。评测层软件 Agent 的 `EP` 是某个 `RUN` 下的交互回合、执行尝试和步骤轨迹。两个概念各有身份、权限和生命周期；未来需要关联时保留源 `item_id` 与尝试引用。

### 字段设计（FIELD）

一期新增 `timeseries`：支持多通道数值流，承载 `observation.state` 的关节角/夹爪、`action`、IMU 和力矩等；记录通道名、单位、采样率和时间基准，支持 `scalar` / `vector` / `pose_6dof` / `gnss` 子语义。新增 `point_cloud_sequence`：有时间戳的 3D 点云帧序列。

将两类字段加入 `displayLayout.syncGroup` 允许范围；给 `video` 和 `point_cloud_sequence` 增加可选相机内参、外参与坐标系。按公共时间戳对齐各路数据，明确时钟域、偏移和容差；缺帧留空，避免误配。二期按需扩展 `robot_model`（URDF / MJCF）和 `list<video>` 的同步工作台能力；现有通用视频列表可先复用。

### 导入兼容（RES / IMP / DER）

`RES` 扩展容器内切片 / Topic 指针：按容器版本固定 URI、通道标识、时间窗及行偏移（适用时记录字节/行组定位）；支持 LeRobot v3.0 共用 Parquet / MP4 的时间与行范围，以及 MCAP 原件不拆包搬运。受控引用沿用 BYOS 的媒体读取权；预检与派生分别记录回执。

一期 LeRobot v2/v3：从 `meta/info.json` 判版本。v3 读取 `meta/tasks.parquet`、`meta/episodes/`、`data/` 与 `videos/`，用 episode 索引解析共享文件偏移；v2 按旧格式读取 `meta/tasks.jsonl`、`meta/episodes.jsonl` 与按 Episode 组织的数据/视频文件。两者都自动映射到多路 `video`、`timeseries` 和任务/成败等元数据，并给兼容轨道加入同一 `syncGroup`。

二期 MCAP（ROS 2／Foxglove）：优先从文件尾部定位可选的 Summary Section，目标是有索引时秒级预检 Topic 与消息编码（例如 `cdr`、`protobuf`、`json`）；无 Summary、索引不全或编码未知时，标出限制并走异步扫描。原始 `.mcap` 留在 `RES` / BYOS，异步任务生成 `DER` 浏览派生层（视频代理和列存时序投影）。ROS 1 `.bag` 先保留消息字节与时间信息转封装至 MCAP；HDF5、RLDS 复用同一套多字段映射。

### 展示设计：Episode 同步工作台

参考 Hugging Face LeRobot Episode View，增强现有 `timeline` 布局。多路相机共享一条主控时间轴，`Space` 播放/暂停，可调倍速，`←/→` 逐帧，支持单机位放大或隐藏。下方 `timeseries` 折线图与播放器共用双向联动的竖向游标，悬停读数，点击异常尖峰直接定位画面，支持 State 与 Action 叠图。

叠加 `segments` / `temporal_detections` 阶段轨道，`↑/↓` 连续切换 Episode 时保留相机与信号通道上下文。列表或画廊一行一个 Episode，先展示主相机封面、时长/帧率、任务指令与成败标。二期按需增加 3D 点云和 URDF 姿态回放，继续共享同一时间轴。

**研发快速对照 · 规划扩展 / 方案说明**

- 核心对象：[FIELD](index.html#uml/FIELD) · [RES](index.html#uml/RES) · [IMP](index.html#uml/IMP) · [DER](index.html#uml/DER) · [ITEM](index.html#uml/ITEM) · [SUB](index.html#uml/SUB) · [EP](index.html#uml/EP)
- 管理场景：[SC-01](index.html#scenarios/SC-01) · [SC-03](index.html#scenarios/SC-03) · [SC-05](index.html#scenarios/SC-05) · [SC-07](index.html#scenarios/SC-07)
- 功能清单：[RF-SUB-SCHEMA](index.html#list/RF-SUB-SCHEMA) · [RF-SUB-LAYOUT](index.html#list/RF-SUB-LAYOUT) · [RF-BRW-VIEWER](index.html#list/RF-BRW-VIEWER) · [RF-IMP-SUBMIT](index.html#list/RF-IMP-SUBMIT) · [RF-AGT-TRACE](index.html#list/RF-AGT-TRACE)
- 现阶段边界：规划扩展 / 方案说明：研发对照链接仅指向现有基础对象或相邻能力；规划不新增已实装对象、关系或 RF，也不代表已能导入 LeRobot / MCAP 或回放联动。
