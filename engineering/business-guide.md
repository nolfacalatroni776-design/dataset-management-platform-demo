# 业务场景说明：Tars 帮算法与数据团队解决哪些问题

版本：V2 · 32 个对象 · 55 条关系 · 82 项研发功能

先用熟悉的工程概念认识数据对象和边界，再从全景及八个业务场景查操作。最后一章单列机器人采集数据的规划。平台负责数据管理、评估与难例挖掘；外部标注与下游训练对接属于未来规划。

## 新手研发 1 分钟速通：核心概念 ↔ 通用软件工程类比

| 核心概念 | 通用工程类比 | 在平台里的意思 | 具体例子 |
|---|---|---|---|
| 数据集 | Git 仓库或后台项目 | 它是数据的管理入口，挂版本、负责人和访问范围。 | 道路图像集 `ds_road_202611` 收纳道路样本。 |
| 草稿与发布版本 | 可写 Git 分支 / 只读 Release Tag | 草稿用来改数据；发布时固定成员、内容和字段规则，之后改草稿不会改变旧版本。 | 在 `V1.1` 草稿补夜雨图，已发布的 `V1.0` 仍能照原样导出。 |
| 子集与划分 | 项目内不同表结构 / 表内 `split` 枚举列 | 子集各有自己的字段规则；划分只把同一子集的记录分组。 | `day` 和 `night` 各有字段规则；在 `night` 内还能按 `train`、`test` 查询。 |
| 字段规则（Schema） | 数据库列定义和校验约束 | 它告诉导入和查看器哪列是图片、属性或标注，以及标注绑定到哪一列。 | `screenshot` 是图片列，`weather` 是天气属性，`gt_detections` 是绑定到 `screenshot` 的检测框。 |
| 标注本体（Ontology） | 带版本的标签词典和答题模板 | 它规定可选标签、属性或关系；旧标注按当时的词典版本解释。 | `ontv_road_10` 定义「车辆」「行人」类别以及天气单选。 |
| 真值与预标注 | 人工标准答案 / 模型写的草稿 | 评估参考和候选答案分层保存；模型重跑不会覆盖人工真值，导入的候选也不会自动升格。 | 同一张图保留人工框 `gt_detections` 和预测框 `pred_yolov8`，查看器可以分别开关。 |
| 派生字段 | 按样本 ID 关联的扩展结果表 | 分析结果有独立版本，能参与筛选或导出，无需修改原始字段规则。 | 评估结束保存 `eval.fn = 2`；下一次重评可生成另一份结果。 |
| 受控外部引用（BYOS） | 数据库只存外部文件指针 | 选择引用方式时，原件留在客户存储；平台按引用和当前权限读取。 | 保留 `s3://road-media/night/042.jpg` 及其连接和位置，撤权后只显示引用状态。 |
| 保存视图与固定名单 | 数据库 `VIEW` / 静态 ID 快照表 | 视图记查询条件及所用结果版本；固定名单锁定交接或重跑用的成员。 | 「雨夜」视图随可查数据变化；交给同事复核的 `road_000241` 等 30 个 ID 不会自动加人。 |
| 难例挖掘 | 错题本筛选与人工分流 | 用漏检、模型分歧或 Agent 过程违规等证据找待复核记录，再决定入库、送修或排除。 | 一张图漏掉行人，带原图和漏检依据进入候选；若查明是标错，就送修。 |
| 评估覆盖与真零 / `null` | 可计算记录计数 / SQL 的 `0` 与 `NULL` | 覆盖先数参考和预测均可用的样本；算出 0 就存 0，材料缺失则存 `null`，不计入有效值的均值。 | 100 条里 80 条可评；某条已评且没漏检为 `eval.fn = 0`，预测未执行的一条是 `null`。 |
| 检测指标：IoU / TP / FP / FN / mAP | 重叠比例 / 分类计数 / 汇总分 | IoU 是两框交集面积除以并集面积；TP、FP、FN 分别数检对、误报、漏报。mAP 按预测置信度排序计算各类别的平均精度，再对类别取平均；多阈值版还会对不同 IoU 门槛取平均。 | 预测车框与真值同类、IoU 为 0.72，通过 0.50 门槛可计 TP；多报一辆计 FP，漏掉一名行人计 FN。`mAP@0.5:0.95` 还会看更严格的匹配门槛。 |
| 对象存储：列目录 `list` / 读文件 `get` | 目录列表权限 / 单文件下载权限 | 看见文件名与读取文件内容是两项授权；平台分别核验。 | 可读 `refunds/T-042.json` 而无 `list` 权限时，粘贴准确路径可读取，目录选择器不可浏览。 |

正文和截图可离线阅读。对照链接需要同目录的研发参考首页。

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

## 0. 全景闭环：Tars 的数据飞轮如何运转

### 场景背景与要解决的问题

如果接入、质检、模型结果和修正名单散在网盘、表格与聊天记录，下次看见分数变化时，很难知道上一轮到底用过哪些数据。

### 操作故事

以道路集为例，先把白天基线固定为发布版；在新草稿补夜雨、跑质检、叠加模型候选，挑出错例逐条复核，再把确认的样本名单交给下游。

图中实线是平台内数据流转；两条虚线是未来生态对接。平台内人工复核负责判断候选与沉淀清单。外部人工标注、训练和 Agent 迭代由下游系统完成，回流后复用平台的导入或评估口径。

挖掘阶段可以用双预测源分歧在无真值时提出候选，也可先排已知质量异常和最极端尾部。人工确认的真难例进难例库；疑似错标或脏数据走送标修正或剔除。经多种子扩召回及送标前相似去重得到固定名单，交给下一轮标注与评测。

同一数据集、版本、子集与样本修订的送修状态跨任务生效；上一轮确认保留作历史证据，解除送修前不再作为真难例发出。

演示场景可聚焦四个行业的数据集，并切换销售与研发视角。「本页需求」可就地查看操作规则、实现对象及研发参考编号。

### 平台截图与看点

![道路数据集概览](screenshots/overview.png)

**截图看点：**看当前草稿、统计摘要、子集列表和划分入口。

![样本难例候选复核](screenshots/mining.png)

**截图看点：**每行保留原因和证据，人工分为真难例、疑似错标或脏数据、排除。

### 研发实现与交付边界

平台内交接的是可追溯版本、结果和名单。外部人工标注、模型训练及自动回流仍是未来对接。

### 一期与二期范围

- **一期｜统一术语与平台边界**：用「提交方式」区分 Web／SDK／CLI／API，用「数据来源」说明输入来自哪里；普通数据集点击「+ 新建难例挖掘任务」后直达样本向导；已绑定交互环境或已有交互运行记录时才选择证据来源。平台做数据管理、评测和难例挖掘；训练与外部人工标注由外部系统执行。 验收：核对入口、帮助、回执、结果、在线及离线研发说明使用同一组词；训练只作为下游使用场景，不出现可在平台发起训练的承诺。
- **一期｜按行业切换销售与研发导览**：选择行业后默认聚焦代表集；导览可折叠、切换视角，或沿样本、统计、难例、模型路径跳转。 不修改原始资源。 验收：无权访问的代表集不生成入口；全部行业恢复完整授权目录。
- **一期｜就地查看结构化研发需求**：开关显示数字锚点；未开启也可从本页需求或 Tooltip 打开。抽屉支持键盘翻页与回到原操作。 不修改原始资源。 验收：无特定操作匹配时转到当前模块说明，可从列表选择目标。

```text
接入与版本底座 → 挑数据与策展 → 本体与预标注 → 评估与难例挖掘 → 人工复核与清单沉淀
                      ↑______________________________________________│ 下一轮策展
［未来对接］待核验清单和候选预测 ⇢ 人工标注 ⇢ 经确认的 ground_truth ⇢ 导入
［未来对接］固定版本数据包 ⇢ 模型训练或 Agent 迭代 ⇢ 新版预测或新版 Agent ⇢ 同口径复评
```

### 阶段流转对照

| 阶段 | 每环输入 | 平台做什么 / 如何交接 | 产出 | 对应章节、对象与场景 |
|---|---|---|---|---|
| 0 · 接入与版本底座 | 本地文件、SQL 表、仓库、多云对象存储（AWS S3 / Azure Blob / 阿里云 OSS / 腾讯云 COS / 谷歌云 GCS / 其他 S3 兼容） | 确认来源、字段与目标子集；仅向草稿写入，发布后固定成员与字段。 | 导入回执、草稿和不可变发布版本 | [1. 多源数据接入与版本管理](#guide-ingest) · [IMP](index.html#uml/IMP) · [VER](index.html#uml/VER) · [SC-01](index.html#scenarios/SC-01) · [SC-03](index.html#scenarios/SC-03) |
| 1 · 挑数据与策展 | 版本、子集、查询或上一轮复核清单 | 搜索、质量检查与筛选，区分可重复查询的视图和固定名单。 | 待运行或待复核的样本名单 | [2. 多模态浏览、检索与切片查看](#guide-browse) · [4. 质量检查、文档解析与数据策展](#guide-curate) · [VIEW](index.html#uml/VIEW) · [ITEM](index.html#uml/ITEM) · [SC-05](index.html#scenarios/SC-05) |
| 2 · 本体与预标注 | 固定样本名单、目标字段和本体版本 | 配置类别映射、试跑并保存独立预测层。 | 候选预测、任务结果与来源版本 | [3. 标注本体与模型预标注](#guide-labels) · [ONT](index.html#uml/ONT) · [PRED](index.html#uml/PRED) · [ANN](index.html#uml/ANN) · [SC-04](index.html#scenarios/SC-04) |
| 3 · 评估与难例挖掘 | 参考和预测；或本机 Agent 运行与步骤证据 | 在可评价范围计算指标，按信号查找候选，保留未评价原因。 | 经人工分流的难例与送修清单；可从种子扩召回，去重后形成固定待标名单。 | [5. 样本评估](#guide-evaluate) · [6. 难例挖掘（样本输出）](#guide-mine) · [7. Agent 环境评测与轨迹难例](#guide-agent) · [EVAL](index.html#uml/EVAL) · [RUN](index.html#uml/RUN) · [HARD](index.html#uml/HARD) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) |
| 4 · 人工复核与清单沉淀 | 候选样本、命中原因、可核对的证据 | 回原样本核查，保留或排除，固定成员后交接给下一轮策展。 | 复核判定、固定名单或导出包 | [6. 难例挖掘（样本输出）](#guide-mine) · [7. Agent 环境评测与轨迹难例](#guide-agent) · [8. 权限治理、标准导出与审计](#guide-govern) · [DEC](index.html#uml/DEC) · [HARD](index.html#uml/HARD) · [EXP](index.html#uml/EXP) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) · [SC-08](index.html#scenarios/SC-08) |
| 未来对接 · 人工标注 | 平台导出的待核验名单与候选预测 | 外部标注完成删误检、改错框/错类、补漏标；回流时显式映射和确认。 | 经确认的独立 `ground_truth` 标注层 | [3. 标注本体与模型预标注](#guide-labels) · [8. 权限治理、标准导出与审计](#guide-govern) · [ANN](index.html#uml/ANN) · [IMP](index.html#uml/IMP) · [EXP](index.html#uml/EXP) · [SC-04](index.html#scenarios/SC-04) · [SC-08](index.html#scenarios/SC-08) |
| 未来对接 · 模型训练与 Agent 迭代 | 固定版本数据包（JSONL / Parquet / COCO / YOLO 等） | 下游训练或迭代 Agent，带着版本与预测回平台按同口径评估或复测。 | 新版模型预测或新版 Agent、同口径复测结果 | [5. 样本评估](#guide-evaluate) · [7. Agent 环境评测与轨迹难例](#guide-agent) · [8. 权限治理、标准导出与审计](#guide-govern) · [EXP](index.html#uml/EXP) · [VER](index.html#uml/VER) · [EVAL](index.html#uml/EVAL) · [AGT](index.html#uml/AGT) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) · [SC-08](index.html#scenarios/SC-08) |

**研发快速对照**

- 核心对象：[DS](index.html#uml/DS) · [VER](index.html#uml/VER) · [VIEW](index.html#uml/VIEW) · [ONT](index.html#uml/ONT) · [PRED](index.html#uml/PRED) · [EVAL](index.html#uml/EVAL) · [HARD](index.html#uml/HARD) · [ANN](index.html#uml/ANN) · [EXP](index.html#uml/EXP)
- 管理场景：[SC-01](index.html#scenarios/SC-01) · [SC-03](index.html#scenarios/SC-03) · [SC-04](index.html#scenarios/SC-04) · [SC-05](index.html#scenarios/SC-05) · [SC-06](index.html#scenarios/SC-06) · [SC-07](index.html#scenarios/SC-07) · [SC-08](index.html#scenarios/SC-08)
- 功能清单：[RF-DS-VERSION](index.html#list/RF-DS-VERSION) · [RF-BRW-FILTER](index.html#list/RF-BRW-FILTER) · [RF-PRE-CONFIG-RUN](index.html#list/RF-PRE-CONFIG-RUN) · [RF-EVAL-METRIC](index.html#list/RF-EVAL-METRIC) · [RF-MINE-CONFIG](index.html#list/RF-MINE-CONFIG) · [RF-MINE-REVIEW](index.html#list/RF-MINE-REVIEW) · [RF-EXP-EXPORT](index.html#list/RF-EXP-EXPORT) · [RF-SCENE-GUIDE](index.html#list/RF-SCENE-GUIDE) · [RF-SPEC-READ](index.html#list/RF-SPEC-READ)
- 现阶段边界：实线表示已演示的平台内流程，部分推理、外源或执行使用本机示例。虚线表示未来生态对接，当前没有自动回流、外部人工标注或训练运行入口。

<a id="guide-ingest"></a>

## 1. 多源数据接入与版本管理：把散在各处的数据变成可以追溯的一版数据

### 场景背景与要解决的问题

白天基线已经发给训练同事，这周道路团队又收到一批夜雨图。仅在网盘新建文件夹无法保证原来交付的成员不变，也记不住每个框描述哪张图。

### 操作故事

打开「道路场景图像集」的概览，先看到已发布 `V1.0` 只固定 240 条日间样本。切到 `V1.1` 草稿，团队这次计划补 120 条雨夜图；这 120 条是说明本次操作的例子，不是截图里的现有成员数。用版本对比确认要补的范围，再点「导入数据」。

道路团队收到夜间图像、数仓清单和人工检测框。先从本地、数据集仓库或数据库、对象存储选择来源，预览这一批具体有哪些行或文件，再确认字段映射和目标子集。普通上传默认一文件一条；如果要把视频与字幕放进同一条，就选显式配对，设置配对键与文件分组。四段视频只有两份匹配字幕时，会预览四条，其中两条字幕留空。

从对象存储导入时，可先看已有连接的名称、厂商、状态及授权位置。不具备浏览权时，用清单或完整路径；具备浏览权时，可进子目录勾选。也能新增连接，保存后会选中新连接，仍需确认位置和文件范围再提交。只有数仓读权、没有媒体读权时，可以导入表里的结构化字段和路径，但不会读取媒体。 核对「客户 OSS · 图像素材」时，在保留原路径的情况下选择 AK / SK，填测试值；默认即可浏览和读取演示文件。需要写入作为 BYOS 目标时另选可读写模式。

确认映射时，可逐项查看字段类型及适用输入。比如检测框字段选「标注结果」，绑定到前视图 `screenshot`，确认是「真值（评估参考）」「预标注（待复核）」还是暂不指定。渠道由系统记录，后续可从回执、样本和导出查阅。已有固定字段规则的子集要映射到兼容字段；追加字段需明确确认，按 ID 补充只填空值，保留原 ID、划分和已有字段。

预览只确定候选，提交后才写样本并产生可追溯的回执。原件可以按授权复制到目标位置，也可以保留受控引用。打开导入的图片对时，每个窗格使用该字段的引用和当前权限；撤权、缺资源或解码失败时保留路径并显示原因。

在 `ds_road_202611` 中，已发布 `V1.0` 是日间基线，`V1.1` 草稿用来补 `night` 子集。移动草稿里的样本时，目标子集、划分和成员一起保存，已发布版本保持不变。本机的发布和移动回读在同一浏览器、同一来源地址中验证。

### 平台截图与看点

![版本差异抽屉](screenshots/versions.png)

**截图看点：**看左右两个固定版本，以及成员、字段和标注差异。

![导入第 1 步：选择来源](screenshots/import-sources.png)

**截图看点：**分辨本地文件、仓库或数据库、对象存储三个入口，来源在此确定。

![核对旧授权 · Google Cloud Storage](screenshots/cloud-gcs-review.png)

**截图看点：**归档连接保留待核对；填写演示项目和身份测试值，按原桶及前缀验证保存。

### 研发实现与交付边界

拆成数据集 DS、版本 VER、子集 SUB、资源 RES 和导入 IMP。回执固定读取来源、目标与映射，真正提交才写数据。示例中的云连通、数仓和仓库读取由本机材料模拟；按生产阶段另验权限、调度和落盘。

### 一期与二期范围

- **一期｜对象存储集成与位置授权**：对象存储连接只在「集成管理 → 数据源」维护。区分服务商与接入协议；AWS 是服务商，S3 兼容描述接口能力。仅按当前适配器验证连接，不能把 S3 兼容视为已支持所有厂商或原生协议。同一源的每个桶/前缀分别校验列目录、读取、写入后回读。导入复用已有连接和授权位置，可浏览时多选，不可浏览时用来源清单或逐行粘贴；回执记录实际参与对象与授权修订。 六种可登记项包括五家厂商和其他 S3 兼容；有管理权时，导入可直接打开登记表或跳到集成管理核对授权。 验收：验证授权子目录多选与取消、无列目录权时清单与粘贴批量提交且零列举、越界和重复行阻断、只读位置不能作为保存目标、已引用位置不可移除；权限撤销时不得部分写入。本机夹具不证明生产云端操作。
- **二期｜SQL 与数据表接入**：登记已授权连接和表，参数化查询，预览后固定候选名单、源修订和规则，映射至目标可写草稿子集；再次查询产生新输入。关联媒体按独立读授权和完整对象键读取。 验收：核对查询快照、实际写入和重复跳过；全部跳过仍产回执且不新增资源引用。源修订或授权变更时不得沿用旧凭证；支持范围、隔离及吞吐单独验收。本机 SQL 示例不代表数据库已接通。
- **二期｜导入升字段规则和外部标注映射**：一期已确认字段按兼容映射或另建子集，外部参考可按普通字段保存并在评估中显式引用。二期在具管理权限的草稿上，显式预览并确认字段规则升版；外部标注显式选择类型、资源字段、坐标或时码及本体版本，保存来源和结果层，不自动成为人工审定真值。 验收：预览新增列、旧值处理和受影响记录；取消或校验失败不改字段规则和发布快照；拒绝未知类别、缺资源或维度不匹配；回执能回查错误和实际层。生产迁移、幂等和跨来源身份另验。

**研发快速对照**

- 核心对象：[DS](index.html#uml/DS) · [VER](index.html#uml/VER) · [IMP](index.html#uml/IMP) · [LOC](index.html#uml/LOC) · [SUB](index.html#uml/SUB) · [SPL](index.html#uml/SPL) · [FIELD](index.html#uml/FIELD) · [TRASH](index.html#uml/TRASH) · [SRC](index.html#uml/SRC) · [QUERY](index.html#uml/QUERY) · [STORE](index.html#uml/STORE) · [FILE](index.html#uml/FILE) · [MODEL](index.html#uml/MODEL)
- 管理场景：[SC-01](index.html#scenarios/SC-01) · [SC-02](index.html#scenarios/SC-02) · [SC-03](index.html#scenarios/SC-03)
- 功能清单：[RF-IMP-SOURCE-LOCAL](index.html#list/RF-IMP-SOURCE-LOCAL) · [RF-IMP-SQL-PREP](index.html#list/RF-IMP-SQL-PREP) · [RF-IMP-REPO-OBJ](index.html#list/RF-IMP-REPO-OBJ) · [RF-IMP-SUBMIT](index.html#list/RF-IMP-SUBMIT) · [RF-DS-VERSION](index.html#list/RF-DS-VERSION) · [RF-DS-CATALOG](index.html#list/RF-DS-CATALOG) · [RF-DS-METADATA](index.html#list/RF-DS-METADATA) · [RF-DS-CREATE](index.html#list/RF-DS-CREATE) · [RF-DS-DIFF](index.html#list/RF-DS-DIFF) · [RF-DS-DELETE](index.html#list/RF-DS-DELETE) · [RF-DS-RECYCLE-RESTORE](index.html#list/RF-DS-RECYCLE-RESTORE) · [RF-DS-RECYCLE-CLEANUP](index.html#list/RF-DS-RECYCLE-CLEANUP) · [RF-DS-ROLLBACK](index.html#list/RF-DS-ROLLBACK) · [RF-SUB-CREATE-COPY](index.html#list/RF-SUB-CREATE-COPY) · [RF-SUB-MERGE-REMOVE](index.html#list/RF-SUB-MERGE-REMOVE) · [RF-SUB-SCHEMA](index.html#list/RF-SUB-SCHEMA) · [RF-SUB-LAYOUT](index.html#list/RF-SUB-LAYOUT) · [RF-SPL-MANAGE](index.html#list/RF-SPL-MANAGE) · [RF-ITEM-MOVE](index.html#list/RF-ITEM-MOVE) · [RF-ITEM-DELETE](index.html#list/RF-ITEM-DELETE) · [RF-INT-DATASOURCE](index.html#list/RF-INT-DATASOURCE) · [RF-INT-S3-LOC](index.html#list/RF-INT-S3-LOC) · [RF-INT-MODEL](index.html#list/RF-INT-MODEL) · [RF-STO-BUCKET](index.html#list/RF-STO-BUCKET) · [RF-STO-FILES](index.html#list/RF-STO-FILES) · [RF-STO-USAGE](index.html#list/RF-STO-USAGE) · [RF-IMP-HISTORY](index.html#list/RF-IMP-HISTORY) · [RF-IMP-REQUERY](index.html#list/RF-IMP-REQUERY) · [RF-IMP-HISTORY-RETRY](index.html#list/RF-IMP-HISTORY-RETRY) · [RF-IMP-PROGRAM](index.html#list/RF-IMP-PROGRAM) · [RF-JOB-TRACK](index.html#list/RF-JOB-TRACK)
- 现阶段边界：文件、回执、用途和绑定在本机演示；对象存储五家厂商及独立兼容项、数仓和仓库均使用本机示例。真实 IAM、凭证和远端持久化待验收。

<a id="guide-browse"></a>

## 2. 多模态浏览、检索与切片查看：从一大批图文音视频里找出同一类样本

### 场景背景与要解决的问题

两张图、录像和字幕可能来自不同目录。按文件名手工找容易把另一条记录的图配进来；仅保存 Excel 筛选也说不清复核人究竟拿到哪 30 条。

### 操作故事

反馈说“雨夜右侧画面看不清”时，先在 `ds_road_202611` 切到 `night`，筛 `weather` 为雨天，或打开已保存的「夜间雨天低照度」视图。当前子集的表格、画廊等视图共用数据集页头，窄屏也显示实际记录。浏览始终落在一个子集内，「全部划分」仍然只取这个子集。

点击一张图会打开样本查看器。道路双图 `screenshot` 和 `screenshot_right` 同屏使用一致的画布底色，便于对照；在客服数据 `ds_cs_202610`，也可围绕一条 `question` 核对 `recording`、`screen_video` 和 `screenshot`。驾驶视频和字幕需要对时，可从底部「同步：dashcam_video · subtitle」和窗格标识核对哪些字段联动。静态图片仍可独立查看。

字段能表达的条件先用筛选；只知道“想找像这张图的画面”时，用单独的「查找相似」入口，或提交文本、媒体及参考样本检索。有可用索引才会为它覆盖的样本排序，检索无需先生成二维画布。

需要重复排查时，保存筛选视图和要复看的结果版本。交给同事逐条复核时，再把当前命中的样本固化为名单。前者保存查询条件，后者固定实际交接的成员。

### 平台截图与看点

![道路数据浏览表格](screenshots/browse.png)

**截图看点：**看上方版本、子集和划分，再看列筛选、表格记录和选择入口。

![查找相似的检索结果](screenshots/similar.png)

**截图看点：**看参考样本、实际命中数量和相似度排序控件。

![行车视频与字幕同步](screenshots/viewer-video.png)

**截图看点：**看主视频窗格、字幕和底部时间轴；带同步标识的字段联动。

### 研发实现与交付边界

以版本、子集和划分为查询范围。ITEM 是原样本，查看器内定位标注框与时间段，VIEW 分别存查询条件与固定 ID，IDX 只为已覆盖样本排序。同一浏览会话可实际操作；真实索引质量和大规模响应时间需生产验证。

### 一期与二期范围

- **一期｜按种子样本查找相似数据**：选择种子样本与兼容输入字段；返回相近成员，用固定选择范围交给后续任务。 不修改原始资源。 验收：缺少索引或不兼容时提示生成素材；不将相似度当作错误结论。

**研发快速对照**

- 核心对象：[ITEM](index.html#uml/ITEM) · [RES](index.html#uml/RES) · [VIEW](index.html#uml/VIEW) · [IDX](index.html#uml/IDX)
- 管理场景：[SC-05](index.html#scenarios/SC-05)
- 功能清单：[RF-BRW-FILTER](index.html#list/RF-BRW-FILTER) · [RF-BRW-VIEWER](index.html#list/RF-BRW-VIEWER) · [RF-BRW-SEARCH](index.html#list/RF-BRW-SEARCH) · [RF-BRW-VIEW](index.html#list/RF-BRW-VIEW) · [RF-EXP-SIMILAR](index.html#list/RF-EXP-SIMILAR)
- 现阶段边界：本机可筛选、查看和保存视图；相似排序使用本地示例特征，生产向量编码、召回质量与规模待确认。

<a id="guide-labels"></a>

## 3. 标注本体与模型预标注：先把模型输出变成可检查的候选标签

### 场景背景与要解决的问题

团队要批量补车辆和行人框，又要避免不同批次用不同名字；让模型先画框可以省复核时间，但不能把它的输出当标准答案。

### 操作故事

假设要给一批道路图补框。`ds_road_202611` 已有前视图 `screenshot` 的人工参考 `gt_detections`，也带有预测字段 `pred_yolov8`。再做右侧图时，选 `screenshot_right`、检测模型和本体版本 `ontv_road_10`，先试跑，核对模型类别映射，再提交固定名单。示例任务 `PRE-ROAD-002` 跑的就是右侧图；其中有正常跑完但没达到阈值的样本，应该和请求失败分开查。 此时可以从当前浏览勾选几条再点「模型预标注」；没有合用方案就新建，有合用方案可直达试运行与提交。

在预标注结果里检查候选框。删误检、改错框或错类、补漏标需要人工标注。未来可对接外部标注环节并回流经确认的 `ground_truth`；当前可按已有导入规则接收人工参考文件。真值、附加标注与模型预测各自保存，预标注运行不会改写真值。

例如「靠近」是一项可单独保存的关系定义，本体里只填写名称、颜色和说明。实际标注时，在同一张图中选中某个行人框和某辆车的框建立一条关系；有向关系按所选起点和终点保存顺序。本机仅演示定义管理，关系实例的创建与接回留待外部标注联调。

想知道“雨天被遮挡的红车有多少辆、在哪几张图”？在道路场景图像集的预标注记录打开 PRE-ROAD-001 的「查看统计」。点车辆卡的「红色」：14 辆车分布在 13 张图，一张图里可以有两辆。再选天气「雨天」、遮挡程度「部分遮挡」、置信度下限 0.60，得到 2 辆车、2 张图。点「在数据浏览中查看命中样本」，打开第一张图，看高亮框上的红色和部分遮挡标签。若要的是重度遮挡，换掉遮挡程度再读数。

需要把数字交给同事时，下载统计 JSON；需要逐车复查则导出事实 JSONL，每行保留样本 ID 和框 ID。「属性缺失」说明模型没填颜色，「词典外值」说明填了但本体认不出，比如 crimson，两类问题要分别修。

### 平台截图与看点

![道路标注本体详情](screenshots/ontology.png)

**截图看点：**看版本信息以及对象、分类和关系页签：这些是词典定义，不是某张图的实际框。

![预标注入口](screenshots/preannotation.png)

**截图看点：**看「使用已有方案」和「新建配置」并列，从已选样本发起。

![预标注结果分析：车辆 → 红色](screenshots/annotation-stats-red.png)

**截图看点：**看左侧目标与样本双计数；上方筛选条与右侧颜色、遮挡、车型同步更新，14 辆车分布在 13 张图。

### 研发实现与交付边界

ONT 固定当前标签词典版本，ANN 隔离人工真值、导入的标注和模型预测，PRED 保存参数及输出。本机演示映射、叠加和任务回执；推理可用性及二期外部标注回流仍要联调。 两层共用结果层与样本定位：Annotation Facts 保留实例，orient.annotation_stats.v1 只聚合当前条件。

### 一期与二期范围

- **一期｜复核脱敏 CT 局部切片与报告**：打开切片叠加真值与预测，按病灶属性下钻；报告和框均明确为教学示例。 不修改原始资源。 验收：没有预测框仍保留真值和样本；无权用户不能访问。演示不提供临床判断。
- **一期｜标注结果按属性下钻、回看与导出**：组合类别、对象属性、上下文与置信度；回浏览按样本去重，JSONL 每行一条命中实例。 不修改原始资源。 验收：没有标注与推理失败分开；空结果导出空明细，不改变任务记录。

**研发快速对照**

- 核心对象：[ONT](index.html#uml/ONT) · [PRED](index.html#uml/PRED) · [ANN](index.html#uml/ANN)
- 管理场景：[SC-04](index.html#scenarios/SC-04)
- 功能清单：[RF-ONT-BIND](index.html#list/RF-ONT-BIND) · [RF-PRE-CONFIG-RUN](index.html#list/RF-PRE-CONFIG-RUN) · [RF-PRE-RESULTS](index.html#list/RF-PRE-RESULTS) · [RF-IMP-PAIR-MAP](index.html#list/RF-IMP-PAIR-MAP) · [RF-ONT-MANAGE](index.html#list/RF-ONT-MANAGE) · [RF-PRE-SCHEME](index.html#list/RF-PRE-SCHEME) · [RF-BRW-VIEWER](index.html#list/RF-BRW-VIEWER) · [RF-SCENE-CT](index.html#list/RF-SCENE-CT) · [RF-PRE-STATS](index.html#list/RF-PRE-STATS)
- 现阶段边界：本机可配置本体、映射并查看叠加结果；模型执行与重试使用演示数据，生产推理服务和结果持久化待确认。

<a id="guide-curate"></a>

## 4. 质量检查、文档解析与数据策展：决定下一批数据该留什么、补什么、送审什么

### 场景背景与要解决的问题

要交付图文对时，重复图片、黑帧和图文错配通常分散在几千条记录里，不能仅凭文件名或表格肉眼逐一检查。

### 操作故事

策展就是带着目的挑数据。假设准备发布一批图文对，`ds_caption_pairs` 里有重复图，也有图和文字各自正常、配到一起却说不通的样本。先决定查什么：给 `image` 或 `caption` 勾选本次要跑的检测项，再执行质量扫描。用精确或近似重复检查找待去重的内容，用跨模态一致性筛疑似错配；信号命中后回原样本确认，同图不同文也可能应该保留。 检查生成的分数可在派生字段管理按版本回查；没有生成二维画布前，界面只给生成入口。

只想补某类样本时，可以先语义检索，再打开二维语义画布看哪些样本聚在一起、哪些区域缺覆盖。框选后回到样本页复核，把筛选和使用的结果版本存成视图。历史扫描和派生结果版本保留，方便解释同一筛选为什么在两次运行后命中不同。用名单决定留、补、送审，检查任务本身不替团队删样本。

文档也有类似问题。`ds_documents_review` 的 `file` 有手册和回执，也有待补附件。解析可从可读文档提取正文或表格，先看预览，再补写草稿；原件保留，单独撤回这次写入时也不会抹掉后来的修改。

数据质量扫描仅开放图片、视频、音频、自由文本和文档。同类字段的检测项一致；先勾选再运行。结果按单项显示测量覆盖与无法测量条数，直方图可用 Min / Max 调整区间，再按该次的指标值返回数据浏览复核。没有像素、轨道、文字层或可靠元数据时不补造测量值。

需要逐行回答同一组问题时，从数据浏览的「分析」打开决策模型策展。以道路日间子集为例，先试跑 20 条，查看每题分布、待核对样本和 240 条全量估算。写入后可筛选雨雾眩光与清晰度，复核原图并更正低置信度的判断。模型广场可用单个文件验证问题，不产生数据集列。

### 平台截图与看点

![质量扫描 · 分布与阈值筛查](screenshots/quality.png)

**截图看点：**图片指标跨数据集一致。清晰度按实际像素计算；琥珀色为当前阈值命中，拖动滑块或修改数字会实时重算。

![图文一致性与派生结果](screenshots/consistency.png)

**截图看点：**看图文输入组合和运行结果；分数以独立字段 xmodal.align_score 保存。

![生成后的二维语义画布](screenshots/canvas.png)

**截图看点：**每个点代表可定位的样本；框选结果再回原样本确认，不等于修改成员。

![试跑并估算决策成本](screenshots/decision-trial.png)

**截图看点：**试跑前 min(20,子集条数) 条，展示逐题分布、样本去重的不确定率与成本。

### 研发实现与交付边界

每次检查创建 DER 结果版本，索引和二维点位用 IDX；原文件和样本不被扫描任务删除。按检查项执行和历史回读可在本机操作，真实 OCR、模型特征与异步资源调度需联调。

### 一期与二期范围

- **一期｜文档解析补写结果**：解析正文或结构后补写到原样本旁的派生字段，保留文件来源、页或段定位与任务归属；不自动生成独立样本。 验收：可从结果追到原文件和位置；重试只补未完成部分，撤回只移除此任务拥有且未被后续更改的值。
- **二期｜长文切片并生成独立样本**：独立拆样任务固定原文版本，选择切片规则、目标可写草稿子集和划分，预览输出。每片生成独立样本身份，保留父样本、原文偏移或页段定位及规则版本。与原样本解析补写及单样本内的媒体位置查看区分。 验收：重跑同一输入与规则能追查重复记录，无权写入或字段不兼容不得提交；验证历史原样本不变、切片可跳回原文、失败可按回执定位。Demo 无独立已验证提交入口。

**研发快速对照**

- 核心对象：[DER](index.html#uml/DER) · [JOB](index.html#uml/JOB) · [IDX](index.html#uml/IDX) · [VIEW](index.html#uml/VIEW)
- 管理场景：[SC-05](index.html#scenarios/SC-05)
- 功能清单：[RF-EXP-QUALITY](index.html#list/RF-EXP-QUALITY) · [RF-EXP-DUPLICATE](index.html#list/RF-EXP-DUPLICATE) · [RF-EXP-CONSISTENCY](index.html#list/RF-EXP-CONSISTENCY) · [RF-EXP-CANVAS](index.html#list/RF-EXP-CANVAS) · [RF-EXP-DOCPARSE](index.html#list/RF-EXP-DOCPARSE) · [RF-EXP-HISTORY](index.html#list/RF-EXP-HISTORY) · [RF-BRW-SELECT](index.html#list/RF-BRW-SELECT) · [RF-BRW-RESOURCE](index.html#list/RF-BRW-RESOURCE) · [RF-EXP-INDEX](index.html#list/RF-EXP-INDEX) · [RF-DEC-CONFIG](index.html#list/RF-DEC-CONFIG) · [RF-DEC-TRIAL](index.html#list/RF-DEC-TRIAL) · [RF-DEC-REVIEW](index.html#list/RF-DEC-REVIEW) · [RF-DEC-PLAY](index.html#list/RF-DEC-PLAY)
- 现阶段边界：本机可选项扫描、查看历史、框选样本并解析示例文档；部分媒体特征、投影及任务调度为模拟，生产 OCR、算力和质量口径待确认。

<a id="guide-evaluate"></a>

## 5. 样本评估：从「分数变了」追到「具体错在哪」

### 场景背景与要解决的问题

整批 mAP 下降只能说明总体分数变了。负责人还需要知道哪些样本根本没有参与、哪些只是预测没有框，以及错误是否集中在雨天。

### 操作故事

假设夜间检测漏掉更多行人。在 `ds_road_202611` 选 `night`，先确定只评当前筛选结果还是整个子集，再指定前视 `screenshot`、参考 `gt_detections` 和预测 `pred_yolov8`。评估按类别和框的重叠比例（IoU）匹配；按 `weather` 分组后，可点雨天计数核对误检或漏检的框。授权管理者保存检测评估后，可在浏览页按样本查派生列 `eval.tp`、`eval.fp`、`eval.fn` 和 `eval.iou`。 打开 PR 曲线可看不同置信度下查准率与召回率的取舍；混淆矩阵说明哪些类容易认错，天气切片帮助判断问题是否集中在雨天。

比较两版模型前，先确认实际计分的是同一批样本，用的是同一份参考标注、同一类别映射和阈值。客服示例 `ds_cs_202610` 用 `PRE-DEMO-002` 和 `PRE-DEMO-005` 的 `screenshot` 检测结果演练配对；两项都是任务结果，即使选在参考侧也不是独立人工真值。默认范围有 1,200 条，但两侧都可用的样本才计分。先看「评估覆盖」，再读分数。

没有参考或预测时，面板直接指出缺项；切换到有材料的资源、版本或子集，也可到预标注记录确认任务是否已完成。切换子集后仍留在评估面板，新范围重新校验，切回可恢复兼容选择。能管理数据集的成员可以在可写草稿补充参考，或从数据浏览选择样本配置演示预标注。 开放生成与问答中，只有选择 JSON 来源才需要字段路径；改选文本时会清除该路径。

如果预测正常跑完、明确返回空框，它仍是可评价结果；参考里有框时就可能产生漏检。点击「评估覆盖」中的计数或具体原因，能定位缺值、未执行、失败、未纳入任务或结构无效的原样本。只缺一侧、两侧均不可用和可评价分组互斥；零可评价不生成分数。检测保存记录会列出可评价数和范围总数，数据浏览下载 JSONL 时未计分样本的派生值保留为 `null`。

真值和预测都明确没有框时，该样本仍计入覆盖，TP、FP、FN 都是 0；需要框作分母的指标显示「—」。只有漏检时召回率是 0，只有误检时查准率是 0。保存明细保留这一差别，两次运行只有相应指标都有数值才显示差值。双空样本原生导出的三个计数仍为 0，没有匹配的 IoU 为 `null`。

单标签、多标签、语音转写和多边形分割也可以比较已有材料：分别需要单个类别、类别集合、同一音频文本和归一化多边形。此页的评分都要参考与预测；覆盖率只说明有多少条能评价。客服双任务例子仅用于演示参照差异。

### 平台截图与看点

![道路目标检测评估](screenshots/evaluation.png)

**截图看点：**上方先确认范围、目标图和两侧来源，再看可评价分母、查准率和各项计数。

![检测评估的诊断区](screenshots/evaluation-diagnostics.png)

**截图看点：**浏览混淆矩阵和指标明细；对照预览同页的 PR 曲线和天气切片定位错例。

### 研发实现与交付边界

EVAL 固定范围、参考、预测和阈值。通过检出数量下钻样本，保存后写 DER；计分分母、真实 0 和未计分 null 分开。当前是已有输出即时比较，仅检测可保存运行及派生；异步评估与其他生产指标待确认。

### 一期与二期范围

- **一期｜覆盖分母、真零与空值**：范围总数与可评价计数分开。有效空预测可在参考有效时参与评价，且是可评价子集；按可评价、仅参考不可用、仅预测不可用、两侧均不可用和适用的配对计算限制互斥计数。预测缺失、失败或无效、未参跑和参考不可用另按原因分解。某发现条件的命中率只能除以可判定该条件的记录；不可计算为 null，可计分的 0 保持数值。没有有效匹配的 IoU 为 null。 验收：用包含真零、空预测、缺失、失败和未参跑的固定样例，比对结果页、下钻名单、保存派生值和导出；正常空不可在总数重复累加。
- **二期｜整体检测 mAP 的生产口径**：对固定参考、预测和范围在集合级计算 AP 与 mAP。明确 IoU 阈值、匹配及置信度排序、类别参与规则、插值及聚合协议；按协议管理无真值类别和空预测。当前 2D 本机显示 mAP@0.5 与 mAP@0.5:0.95，不能将其当作生产协议已签收。 验收：固定带多类别、真零、无真值类别、漏检和重复预测的基准样例，与独立参考实现逐类别、逐阈值对账；保存版本、协议及覆盖计数。具体生产协议和容差待确认。
- **一期｜单条上传与模型试用**：按任务接收一张图、一段音频、单条文本或一对相似度输入；更换素材或参数即清空旧输出。 生产推理、跨租户调度与商业计费另行设计。 验收：拒绝空文件、类型不符与超过 25 MB 的输入；停用后不能运行。

**研发快速对照**

- 核心对象：[EVAL](index.html#uml/EVAL) · [ANN](index.html#uml/ANN) · [ITEM](index.html#uml/ITEM) · [DER](index.html#uml/DER)
- 管理场景：[SC-06](index.html#scenarios/SC-06)
- 功能清单：[RF-EVAL-METRIC](index.html#list/RF-EVAL-METRIC) · [RF-BRW-FILTER](index.html#list/RF-BRW-FILTER) · [RF-BRW-VIEWER](index.html#list/RF-BRW-VIEWER) · [RF-MOD-TRY](index.html#list/RF-MOD-TRY)
- 现阶段边界：本机即时比较已有结果，不调用模型。只读成员可查看；仅检测且有管理权限可保存运行与派生。生产异步评估、试跑及重试未在此页实现。

<a id="guide-mine"></a>

## 6. 难例挖掘（样本输出）：把模型处理不好的样本筛成可复核的清单

### 场景背景与要解决的问题

人工只能复核几十条道路图，不必先看完所有样本。团队要一张带原图和理由的错题本，能分辨模型漏检和标签本身标错。

### 操作故事

道路团队下周只有时间复核几十条。进入「难例挖掘」点「+ 新建难例挖掘任务」，普通数据集直接打开样本难例挖掘向导；也可从浏览页选好样本发起并继承名单。选 `ds_road_202611` 的范围，拿 `pred_yolov8` 与 `gt_detections` 对照，按漏检或误检筛选。

参考没有准备好时，可以选低置信度、分类预测不确定性，或用同版本、同子集、同输入的两组已有预测做模型分歧对照，例如道路 `PRE-ROAD-001` 对 `PRE-ROAD-005`。只计算双源材料有效的样本；缺源或失败保留 `null`。这些弱信号仅供复核，不能直接判任一模型错。

交付给团队的是样本、命中原因和可复核证据。来源模型和配置用来追溯；平台不做模型排名或训练。

「样本难例挖掘任务（已有模型输出）」可查已有样本任务。只有数据集已绑定交互环境或已有交互运行记录时，新建才展示证据选择，适用时可查「交互运行难例挖掘记录」；实际能否启动还要核对当前范围是否命中可用环境。只读成员可查有权记录，不能新建。

若复核时间有限，可先从质检结果排除模糊、黑帧、空白或缺附件，再选「半难区间」保留分数落在指定上下界的样本，或排除分数最极端的 5% 尾部。高置信度预测与独立真值冲突时，提示可能标错，供人工核对。

逐条复核为确认真难例（进难例库）、疑似错标或脏数据（送标注修正或剔除）、排除（非问题）。结果筛选与导出按去向分开，送修名单不会混入难例库。

从结果或难例库勾选多条种子，选兼容索引和目标划分；默认排除种子和已有真值，合并重复命中并保留最相似种子及分数。送标前按相似度预览代表样本，再保存固定视图、转入可写草稿或下载待标数据包。没有索引时可以直接用原名单。

复核和固定名单在同一浏览器里可刷新回读，内置例子仅供查看。如果某个样本修订已送修，即使先前打开了送标窗口，提交时也会再核对状态；解除送修要填理由，旧的确认和送修记录仍可查。

### 平台截图与看点

![样本难例候选复核](screenshots/mining.png)

**截图看点：**每行保留原因和证据，人工分为真难例、疑似错标或脏数据、排除。

![道路双图查看器](screenshots/viewer-road.png)

**截图看点：**两路道路图共享深色底，各绑定自身资源和缩放；标注始终画在其目标图上。

### 研发实现与交付边界

EVAL 保存输入和规则，HARD 保存原因、证据和人工决定。普通数据直接进入向导；Agent 选择受环境或记录条件限制。质检排除、候选三路分流和本机刷新回读可用；生产索引、多人协作和外部送修待联调。

**研发快速对照**

- 核心对象：[EVAL](index.html#uml/EVAL) · [HARD](index.html#uml/HARD) · [ITEM](index.html#uml/ITEM) · [PRED](index.html#uml/PRED) · [IDX](index.html#uml/IDX) · [VIEW](index.html#uml/VIEW) · [EXP](index.html#uml/EXP)
- 管理场景：[SC-06](index.html#scenarios/SC-06)
- 功能清单：[RF-MINE-CONFIG](index.html#list/RF-MINE-CONFIG) · [RF-MINE-REVIEW](index.html#list/RF-MINE-REVIEW)
- 现阶段边界：双源差异、门禁、区间和分流在本机可运行；特征检索和部分评分为本机模拟。生产推理、向量库、跨设备和多人协同及外部送修服务待确认。训练期的在线难例采样、损失重加权和训练批次策略归下游训练环节，本平台只管理数据、评测和挖掘。

<a id="guide-agent"></a>

## 7. Agent 环境评测与轨迹难例：最终回答对了，也要查过程有没有查错或越权

### 场景背景与要解决的问题

客服助手答对退款状态，有时只是碰巧；若它读取了无关旧单，响应文本无法反映这个风险。团队需要能重复放回同一环境，并看到它具体调用了哪些工具。

### 操作故事

客服退款助手偶尔会拿旧单回答。在绑定了退款查询环境的 `ds_cs_202610`，进入「难例挖掘」，点「+ 新建难例挖掘任务」打开证据选择。若当前样本命中退款模板、环境可用，可进入「交互难例挖掘配置」，在本机 `refund-desk@1` 运行。若只需要比较已有问答输出，可以选样本难例挖掘。`first-refund@1` 可能拿旧单回答；`first-refund@3` 能答对，却多读一张无关旧单。 未找到合适的环境或 Agent 时，从该卡片进入「集成管理 → 环境与 Agent」；右上「+ 接入环境 / Agent」登记业务名称和版本。演示远程登记只保存草稿，可运行资产仍通过详情显式配对。

一次运行可以组合检查最终回复、业务终态和过程约束，也可只选结果规则。比如 `constraint_minimal_read` 检查是否读了非目标旧单。复核按「整批运行 → 该条样本 → 本次尝试 → 第几步」（`run` → `episode` → `attempt` → `seq`）追溯，核对 `listRefunds`、`readRefund`、`reply` 的顺序和对象。保留证据后，才能把确认的失败送入轨迹难例库。

没有过程轨迹时，过程规则报不可判定；没有终态证据，也不能拿回答文字当作终态。证据缺失不抹掉已证实的结果命中。外部轨迹导入和远程执行沙箱还未接入，登记待验证资产不能把它放进可运行列表。

正式执行最多 20 个回合（样本数 × 重复次数）。入页超过上限时，先缩小名单或回到原筛选，再试跑和提交。

### 平台截图与看点

![难例挖掘里的交互环境与 Agent 入口](screenshots/agent-entry.png)

**截图看点：**证据选择卡说明需要检查的三项证据，并直接连到集成管理。

![环境与 Agent 版本](screenshots/agent-assets.png)

**截图看点：**资产用业务名作主标题，技术版本列在次行。右上可接入环境或 Agent，已有资产继续支持详情与配对。

![客服退款 Agent 运行与证据](screenshots/agent-trace.png)

**截图看点：**看运行与执行尝试，按事件 seq 核对工具步骤；回复、终态和过程是不同证据。

### 研发实现与交付边界

ENV、AGT 固定环境与策略，RUN 固定输入名单和规则，EP 记录尝试与步骤，DEC 关联评分和复核。固定退款环境能试跑；外部轨迹导入、远程沙箱和生产脱敏审计未接入。

**研发快速对照**

- 核心对象：[ENV](index.html#uml/ENV) · [AGT](index.html#uml/AGT) · [RUN](index.html#uml/RUN) · [EP](index.html#uml/EP) · [DEC](index.html#uml/DEC) · [HARD](index.html#uml/HARD)
- 管理场景：[SC-07](index.html#scenarios/SC-07)
- 功能清单：[RF-AGT-ASSETS](index.html#list/RF-AGT-ASSETS) · [RF-AGT-RUN](index.html#list/RF-AGT-RUN) · [RF-AGT-TRACE](index.html#list/RF-AGT-TRACE) · [RF-AGT-REVIEW](index.html#list/RF-AGT-REVIEW) · [RF-AGT-RESCORE](index.html#list/RF-AGT-RESCORE)
- 现阶段边界：本机可运行固定退款环境、看轨迹与复核；远程登记仅可保存草稿，外部轨迹导入和生产沙箱未接入。

<a id="guide-govern"></a>

## 8. 权限治理、标准导出与审计：把核验好的数据安全交给能用它的人

### 场景背景与要解决的问题

算法同事要拿一版明确的数据去训练，外部同事则只能看已授权的发布内容。如果同一个共享链接同时承载草稿、导出和管理动作，误发后就很难对账。

### 操作故事

道路团队要把已发布的 `ds_road_202611 / V1.0` 交给下游训练。先确认目标数据集和谁有读、管理或导出权限，只读成员不能凭深链改版本或权限。开始导出时，从当前筛选、整个子集或已选样本固定名单。行记录可用 `JSONL` 或 `Parquet`，检测标注可用 `COCO` 或 `YOLO`。收到包先查 `manifest.json` 的版本、范围、数量；含原件时，再查 `assets/missing.json`，把未授权或缺失的文件与已交付原件分开。

需要使用工作空间的外部连接时，按本次任务的目标数据集核对位置和权限。需要对外分享时，管理者先确认许可证与来源授权，再用匿名视角预览符合公开条件的已发布数据。草稿、独立预标注、内部任务和操作记录都不对匿名用户公开；预览本身不会修改权限。争议时从操作记录查谁在哪个范围发布、授权或导出。训练由拿到包的下游团队发起。

模型广场以别名登记托管、私有和商业 API 服务。目录、集成管理和任务候选共享启停状态，单条试用不产生数据集任务。

让讨论定位到一个按钮、一块区域或整页，而不是靠聊天截图猜位置。开启协作批注后点选元素、拖拽框选或聚合本页核心区，选择身份与标签，留言并跟进解决状态。

研发需要把选中控件与需求边界一起交给已使用的 AI 工具。输入 @ 选择助手；已连接时按 SSE 增量回答，离线时立即生成内置知识快答，支持复制完整 Prompt。

同事需要带走讨论上下文，并与自己的评审批注合并。按页面、角色、状态筛选；打开记录回到现场；复制分享链接、导出 Markdown 或导入导出 JSON。

按 Alt+C 开启，点选、框选、Shift+点击多选或全选生成选区。墨黑胶囊聚焦输入，Enter 提交、Shift+Enter 换行，误关可继续草稿。

通过 @ 选择目标，查看立即可读的知识快答或真实流式回答。可停止生成、保留已收到的片段并重新生成。

通过账本的活动回到页面与 Tab。可见角色光标与实时草稿；不同电脑主动加入同一房间后实时交换批注。

### 平台截图与看点

![导出道路样本](screenshots/export.png)

**截图看点：**切换实际范围和导出格式，选 COCO 后出现对应标签字段与确认条件。

![数据集操作记录](screenshots/audit.png)

**截图看点：**看操作人、动作、时间和对应对象；用于追溯，不能替代任务结果。

![存储分类用量](screenshots/storage.png)

**截图看点：**区分实际存储量与外部引用；对应位置可进一步查明细。

![实时同步与免登录分享](screenshots/collab-sharing.png)

**截图看点：**按页面、角色、状态筛选；打开记录回到现场；复制分享链接、导出 Markdown 或导入导出 JSON。

### 研发实现与交付边界

ACL 约束访问与提交，EXP 固定成员和导出文件，AUD 记录谁执行了什么。演示可实际生成下载包并验证角色；真实匿名站点、生产鉴权与计量待验。

### 一期与二期范围

- **一期｜负责人最低有效管理权**：访问范围和管理权限分别配置，负责人保留最低有效管理权；指定管理列表为空也不剥夺负责人。应用到写入时须按当前身份重新检查。 验收：从空名单或变更后的指定列表确认负责人仍可管理，非授权者从公开深链和已打开写窗都不能写；转移后核对新旧负责人实际权限。Demo 身份为示例。
- **二期｜私有与跨租户扩展权限**：新增私有管理范围与跨租户扩展授权，定义可邀请主体、范围、有效期、撤销和审计；不得绕过负责人最低权限，也不继承不相关租户的访问权。 验收：以不同租户主体验证入口、深链、提交、访问制品与撤权；管理员例外、分享模型及权限合同须在实现前定稿。
- **二期｜扩展导出、字段选择与原件包**：一期为 CSV／JSONL、全字段、资源 URI 和清单。二期增加字段选择与格式映射、COCO／YOLO／HF Datasets／WebDataset／Parquet、原件与缺项清单，提交时固定版本、名单、列和资源策略；按实际资源和导出权限授权。 验收：用目标格式读取器验证列、标注坐标和原件映射；缺文件、无权和部分成功分别出回执，不将缺失资源写成成功，核对原件包容量与链接到期。本机能读写部分格式，外部云原件下载和互操作仍须验收。
- **一期｜按来源、行业和模态检索模型**：搜索别名、用途或引擎，在四组分面中交叉缩小范围；卡片与列表共用条件。 生产推理、跨租户调度与商业计费另行设计。 验收：无匹配时展示清除筛选；只读用户可检索但不能改配置。
- **一期｜查阅模型规格与启停状态**：展示别名、部署框架或供应商、端点、许可与外调边界；停用立即从新任务候选中移除。 生产推理、跨租户调度与商业计费另行设计。 验收：修订冲突时拒绝覆盖；停用仍能查看规格。
- **一期｜登记部署端点或商业 API**：先选择接入形态；部署填写区域、引擎与算力，商业 API 填厂商、密钥引用并确认外调边界。 生产推理、跨租户调度与商业计费另行设计。 验收：重复别名、非 HTTPS、URL 携带凭证或缺少确认均阻止保存。
- **一期｜设置工作空间默认模型**：管理员按图像、视觉向量、多模态、文本与语音设置；新任务只取兼容且启用的服务。 生产推理、跨租户调度与商业计费另行设计。 验收：默认服务停用时回退到可用候选，历史执行不重写。
- **一期｜页面协作批注与三种锚定**：保存语义标识、结构选择器、滚动容器归一化坐标及视图上下文；ResizeObserver 与动画帧合并跟随布局、滚动与缩放。 验收：没有命中元素时保留区域快照；页面结构已变则显示快照，不伪造对应位置。
- **一期｜在选区内提问本机 AI**：桥接器探测 CLI 与已加载模型；按启用列表路由，回环 AI 服务独立鉴权。连接失败保留内置需求、对象关系与 PRD 依据。 验收：超时、中断或不可达时回到知识快答；主动连接和配置后才发送上下文。
- **一期｜实时同步与免登录分享**：同机广播优先、storage 兜底。房间使用独立令牌、SSE 和 POST，只转发该房间的新事件；离线可用片段分享、Markdown 和 JSON 备份。 验收：链接太长时改用 JSON；不同浏览器只通过分享快照交换，不自动持续联网同步。

**研发快速对照**

- 核心对象：[ACL](index.html#uml/ACL) · [EXP](index.html#uml/EXP) · [AUD](index.html#uml/AUD) · [VER](index.html#uml/VER)
- 管理场景：[SC-08](index.html#scenarios/SC-08)
- 功能清单：[RF-DS-SHARE](index.html#list/RF-DS-SHARE) · [RF-EXP-EXPORT](index.html#list/RF-EXP-EXPORT) · [RF-EXP-PUBLIC](index.html#list/RF-EXP-PUBLIC) · [RF-AUD-LOG](index.html#list/RF-AUD-LOG) · [RF-DS-OWNER](index.html#list/RF-DS-OWNER) · [RF-EXP-API](index.html#list/RF-EXP-API) · [RF-MOD-CATALOG](index.html#list/RF-MOD-CATALOG) · [RF-MOD-DETAIL](index.html#list/RF-MOD-DETAIL) · [RF-MOD-CONNECT](index.html#list/RF-MOD-CONNECT) · [RF-MOD-DEFAULT](index.html#list/RF-MOD-DEFAULT) · [RF-COL-ANCHOR](index.html#list/RF-COL-ANCHOR) · [RF-COL-AI](index.html#list/RF-COL-AI) · [RF-COL-SHARE](index.html#list/RF-COL-SHARE)
- 现阶段边界：本机可验证角色操作范围、生成下载包并预览匿名视角；真实公开站点、云原件鉴权和生产审计待确认。

<a id="guide-embodied"></a>

## 9. 规划扩展：面向具身智能 Episode（LeRobot / MCAP）的字段、导入与展示设计

**规划扩展 / 方案说明**

具身双臂操作 Episode 集提供双路本地视频和逐帧夹爪、关节数据，可从行业导览进入回放。以下规划针对完整机器人采集、通用格式导入与生产连接。

### 一期与二期范围

- **一期｜双臂 Episode 回放与状态核对**：并排播放前视与腕部，拖动同一时间轴查看帧号与左右关节；按结果筛出掉落轨迹。 不修改原始资源。 验收：未记录的状态保留缺失值；此处预置 LeRobot 式字段，不提供通用机器人设备接入。

### 沿用多字段组合与同步组

现有 `video`、`audio`、`segments`、`temporal_detections`、`point_cloud`、`detections_3d` 已提供媒体、时序标注和 3D 结构；沿用 `displayLayout.arrangement = timeline` 与 `syncGroup`，每一路独立定义、授权与导出，避免造一个无法按字段查询或替换的黑盒 Episode 类型。

数据资产层的物理/具身 Episode 是一段采集记录，可用 `item_id` 及版本定位。评测层软件 Agent 的 `EP` 是某个 `RUN` 下的交互回合、执行尝试和步骤轨迹。两个概念各有身份、权限和生命周期；未来需要关联时保留源 `item_id` 与尝试引用。

### 字段设计（FIELD）

规划扩展阶段 1 新增 `timeseries`：支持多通道数值流，承载 `observation.state` 的关节角/夹爪、`action`、IMU 和力矩等；记录通道名、单位、采样率和时间基准，支持 `scalar` / `vector` / `pose_6dof`（三轴位置与三轴姿态）/ `gnss`（卫星定位值） 子语义。新增 `point_cloud_sequence`：有时间戳的 3D 点云帧序列。

将两类字段加入 `displayLayout.syncGroup` 允许范围；给 `video` 和 `point_cloud_sequence` 增加可选相机内参、外参与坐标系。按公共时间戳对齐各路数据，明确时钟域、偏移和容差；缺帧留空，避免误配。规划扩展阶段 2 按需扩展 `robot_model`（URDF / MJCF：描述机器人部件、关节和运动结构的文件格式）和 `list<video>` 的同步工作台能力；现有通用视频列表可先复用。

### 导入兼容（RES / IMP / DER）

`RES` 扩展容器内切片 / Topic 指针：按容器版本固定 URI、通道标识、时间窗及行偏移（适用时记录字节/行组定位）；支持 LeRobot v3.0 共用 Parquet / MP4 的时间与行范围，以及 MCAP 原件不拆包搬运。受控引用沿用 BYOS 的媒体读取权；预检与派生分别记录回执。

规划扩展 · 阶段 1（首批验证）：LeRobot v2/v3。从 `meta/info.json` 判版本。v3 读取 `meta/tasks.parquet`、`meta/episodes/`、`data/` 与 `videos/`，用 episode 索引解析共享文件偏移；v2 按旧格式读取 `meta/tasks.jsonl`、`meta/episodes.jsonl` 与按 Episode 组织的数据/视频文件。两者都自动映射到多路 `video`、`timeseries` 和任务/成败等元数据，并给兼容轨道加入同一 `syncGroup`。

规划扩展 · 阶段 2（后续）：MCAP（可带索引的时序消息容器，常用于 ROS 2 和 Foxglove）。优先从文件尾部定位可选的 Summary Section，目标是有索引时秒级预检 Topic 与消息编码（例如 `cdr`、`protobuf`、`json`）；无 Summary、索引不全或编码未知时，标出限制并走异步扫描。原始 `.mcap` 留在 `RES` / BYOS，异步任务生成 `DER` 浏览派生层（视频代理和列存时序投影）。ROS 1 `.bag` 先保留消息字节与时间信息转封装至 MCAP；HDF5、RLDS 复用同一套多字段映射。

### 展示设计：Episode 同步工作台

参考 Hugging Face LeRobot Episode View，增强现有 `timeline` 布局。多路相机共享一条主控时间轴，`Space` 播放/暂停，可调倍速，`←/→` 逐帧，支持单机位放大或隐藏。下方 `timeseries` 折线图与播放器共用双向联动的竖向游标，悬停读数，点击异常尖峰直接定位画面，支持 State 与 Action 叠图。

叠加 `segments` / `temporal_detections` 阶段轨道，`↑/↓` 连续切换 Episode 时保留相机与信号通道上下文。列表或画廊一行一个 Episode，先展示主相机封面、时长/帧率、任务指令与成败标。规划扩展阶段 2 按需增加 3D 点云和 URDF 姿态回放，继续共享同一时间轴。

**研发快速对照 · 规划扩展 / 方案说明**

- 核心对象：[FIELD](index.html#uml/FIELD) · [RES](index.html#uml/RES) · [IMP](index.html#uml/IMP) · [DER](index.html#uml/DER) · [ITEM](index.html#uml/ITEM) · [SUB](index.html#uml/SUB) · [EP](index.html#uml/EP)
- 管理场景：[SC-01](index.html#scenarios/SC-01) · [SC-03](index.html#scenarios/SC-03) · [SC-05](index.html#scenarios/SC-05) · [SC-07](index.html#scenarios/SC-07)
- 功能清单：[RF-SUB-SCHEMA](index.html#list/RF-SUB-SCHEMA) · [RF-SUB-LAYOUT](index.html#list/RF-SUB-LAYOUT) · [RF-BRW-VIEWER](index.html#list/RF-BRW-VIEWER) · [RF-IMP-SUBMIT](index.html#list/RF-IMP-SUBMIT) · [RF-AGT-TRACE](index.html#list/RF-AGT-TRACE) · [RF-SCENE-ROBOT](index.html#list/RF-SCENE-ROBOT)
- 现阶段边界：预置 Episode 已可在本机回放；完整 LeRobot / MCAP 导入与机器人设备接入仍是规划。
