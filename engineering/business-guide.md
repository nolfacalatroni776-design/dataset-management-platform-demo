# Tars 产品研发需求审阅稿

本稿收录 1017 条逐点手写的需求。编号用于定位同一条中英文规格。未收录的功能不能视为已完成。

## 数据集管理（621）

### SHL-NAV-01 · 打开数据集目录 / Open the dataset catalog

入口动作 / Entry action

**功能说明 / Purpose**

返回当前空间的资产目录，重新选择要查看或管理的数据集。

Return to the workspace asset catalog to choose a dataset to inspect or manage.

**入口状态与点击交互 / Availability and activation**

从侧栏点击“数据集管理”进入目录；在单个数据集的概览、浏览或挖掘页，侧栏仍标识所属的数据集模块。返回目录不更改选中数据集的内容或访问权限。

Datasets opens the catalog. Keep this navigation item active inside a dataset’s overview, browser and mining pages. Returning to the catalog changes neither the asset nor its access policy.

**关联需求 / Related requirements**

- CAT-CARD-03 · 数据集标识 / Dataset identifier [触发目标 / Opens]：目录按稳定的资产标识区分名称相同的数据集。 / The destination distinguishes identically named assets by catalog identifier.

### OVW-IMPORT-01 · 向当前数据集导入数据 / Start an import into this dataset

入口动作 / Entry action

**功能说明 / Purpose**

将新样本或附件导入已打开的数据集，而不是另建一个数据集。

Bring samples or attachments into the open dataset without creating a separate dataset.

**入口状态与点击交互 / Availability and activation**

从页头打开导入流程，带入当前数据集并记住返回页。无管理权限时禁用并提示账号不在管理范围；打开流程不会立即写入样本。

Open the import flow from the header with the dataset and return page retained. Disable it outside the account’s management scope and explain why. Opening the flow does not add samples.

**关联需求 / Related requirements**

- IMP-SRC-01 · 从本地选择导入来源 / Use local files as the import source [触发目标 / Opens]：进入导入后先选择文件或其他数据来源，再确认如何成条。 / Import begins by choosing a file or another source before defining sample organization.

### OVW-MENU-01 · 打开数据集管理操作 / Open management actions for a dataset

入口动作 / Entry action

**功能说明 / Purpose**

把变更负责人、查看存储设置和删除数据集集中在“更多”中。

Group ownership transfer, storage settings and dataset deletion under More.

**入口状态与点击交互 / Availability and activation**

在当前数据集页头点击更多打开设置选单；只读成员仍可查看存储设置，不能发起删除或转移。关闭选单返回原版本和子页。

Open More in the dataset header to see the settings menu. Read-only members can inspect storage settings but cannot transfer ownership or delete the dataset. Closing returns to the same version and tab.

**关联需求 / Related requirements**

- OVW-OWNER-01 · 打开负责人转移表单 / Open the ownership transfer form [触发目标 / Opens]：转移负责人的入口位于此选单内，另行确认后才生效。 / Ownership transfer starts in this menu and requires separate confirmation.

### OVW-OWNER-01 · 打开负责人转移表单 / Open the ownership transfer form

入口动作 / Entry action

**功能说明 / Purpose**

为数据集指定接管人，以便原负责人交接管理职责。

Hand dataset management responsibility from the current owner to a successor.

**入口状态与点击交互 / Availability and activation**

在更多操作中选择转移负责人，展示当前负责人、接管者与选填原因。仅负责人或租户管理员可确认；打开表单不会改变所有权。

Choose Transfer ownership to see the current owner, successor selector and optional reason. Only the owner or tenant administrator may confirm. Opening the form leaves ownership intact.

**关联需求 / Related requirements**

- OVW-MENU-01 · 打开数据集管理操作 / Open management actions for a dataset [上游数据 / Data source]：选择的是当前数据集的负责人，而非整个空间的所有者。 / The menu supplies a dataset, not the owner of the entire workspace.

### OVW-STORAGE-01 · 查看数据集存储设置 / Inspect storage settings for a dataset

入口动作 / Entry action

**功能说明 / Purpose**

核对当前数据集使用的存储位置，再决定是否需要管理员调整资源。

Inspect where the current dataset stores its resources before requesting an administrative change.

**入口状态与点击交互 / Availability and activation**

从更多菜单打开存储设置，保持当前数据集上下文。查看不要求转移或删除权限，关闭后返回数据集，不会移动既有媒体。

Open storage settings from More with the active dataset retained. Viewing does not require transfer or deletion rights. Closing returns to the dataset without moving existing media.

**关联需求 / Related requirements**

- OVW-MENU-01 · 打开数据集管理操作 / Open management actions for a dataset [上游数据 / Data source]：此选单提供要核对存储的数据集身份。 / The management menu identifies the dataset whose storage is being inspected.

### OVW-REMOVE-01 · 进入数据集删除确认 / Review a dataset deletion

入口动作 / Entry action

**功能说明 / Purpose**

从已打开的数据集发起移入回收站前的检查，防止误删相邻目录记录。

Review the open dataset before moving it to the recycle bin, avoiding deletion of a neighboring catalog record.

**入口状态与点击交互 / Availability and activation**

点击删除数据集打开原因与确认表单。只读成员的入口置灰；关闭或取消保留原数据集，只有完成确认后才从正常目录中移出。

Delete dataset opens the reason and confirmation form. Disable this action for read-only members. Closing or cancelling preserves the dataset; remove it from the active catalog only after confirmation.

**关联需求 / Related requirements**

- OVW-MENU-01 · 打开数据集管理操作 / Open management actions for a dataset [上游数据 / Data source]：更多菜单传入当前数据集，而非目录中最近选中的卡片。 / More supplies the open dataset rather than the last selected catalog card.

### OVW-TAB-01 · 查看版本概览 / Open the version overview

入口动作 / Entry action

**功能说明 / Purpose**

查看所选版本包含的样本、子集和资源，以及该版本能否继续修改。

Inspect the samples, subsets and resources in the selected version and whether it is editable.

**入口状态与点击交互 / Availability and activation**

点击概览保留数据集和版本，选中概览页签并显示版本指标与子集列表。仅打开概览不创建草稿。

Choosing Overview preserves the dataset and version, activates its tab and displays version metrics and subsets. Viewing the overview does not create a draft.

**关联需求 / Related requirements**

- OVW-KPI-03 · 子集 / 划分 / Subsets / splits [触发目标 / Opens]：概览中的子集与划分指标按当前版本的结构计算。 / Overview shows subset and split counts for the selected version structure.

### OVW-TAB-02 · 浏览版本中的样本 / Browse the samples in a version

入口动作 / Entry action

**功能说明 / Purpose**

从数据集页头进入样本列表，对当前范围逐条查看或筛选。

Open the sample list from the dataset header to inspect or filter the active scope.

**入口状态与点击交互 / Availability and activation**

点击数据浏览显示当前版本的表格或画廊。保留合法子集与划分；空范围显示零条结果，不自动改看另一版本。

Browse opens the table or gallery for the selected version. Retain a valid subset and split. An empty scope shows zero results instead of silently switching versions.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [触发目标 / Opens]：浏览页的结果数用于核对当前范围是否包含有效样本。 / The matching count tells readers whether the browsing scope contains samples.

### OVW-TAB-03 · 打开语义画布 / Open the semantic canvas

入口动作 / Entry action

**功能说明 / Purpose**

在当前数据集内查看样本向量的位置关系并圈选相近样本。

Inspect the relative positions of sample vectors and select neighboring samples within the dataset.

**入口状态与点击交互 / Availability and activation**

点击语义画布打开当前版本的画布。已有坐标时显示散点；未构建时显示配置和生成入口。切换页签不应自动启动向量计算。

Open Canvas for the current version. Show points when coordinates exist, otherwise offer configuration and generation. Entering the tab must not start vector computation.

**关联需求 / Related requirements**

- CAN-POINT-01 · 在画布上定位一条样本 / Inspect a plotted sample [触发目标 / Opens]：只有打开有坐标的画布，才能点选其对应的样本。 / Point selection needs an open canvas with sample coordinates.

### OVW-TAB-04 · 进入难例挖掘任务列表 / Open hard-case mining tasks

入口动作 / Entry action

**功能说明 / Purpose**

查看针对当前数据集发起的挖掘任务，按失败或不确定原因回溯具体样本。

Review mining tasks for the dataset and trace failures or uncertain decisions to individual samples.

**入口状态与点击交互 / Availability and activation**

点击难例挖掘进入任务列表；即使暂无任务也能看见新建入口。只有进入配置并提交后才执行新任务。

Open Hard Cases to view the task list. Keep the creation entry in an empty list. A new task runs only after configuration and submission.

**关联需求 / Related requirements**

- MIN-CFG-01 · 难例挖掘的主输入字段 / Primary mining input [触发目标 / Opens]：新建挖掘任务从此处进入配置流程。 / The task list is where a new mining configuration begins.

### OVW-TAB-05 · 打开数据集运行记录 / Open dataset run history

入口动作 / Entry action

**功能说明 / Purpose**

查找当前数据集的历史处理记录，区别正在执行、已完成和有失败项的工作。

Find past processing runs for the dataset, distinguishing in-progress work, completions and runs with failures.

**入口状态与点击交互 / Availability and activation**

选择运行记录打开记录列表，预标注结果明细也保持此页签选中。打开列表不会重新提交历史运行。

Selecting Runs opens the history list; keep this tab active in pre-label result details too. Opening the list never resubmits a previous run.

**关联需求 / Related requirements**

- RUN-COUNT-02 · 推理成功 / Successful inference [口径联动 / Related behavior]：预标注结果明细解释一次运行中成功推理的样本数。 / Pre-label details explain how many samples in a run completed inference successfully.

### OVW-VER-01 · 切换数据集版本 / Switch dataset version

筛选与视图 / Filter or view

**功能说明 / Purpose**

在同一数据集内选择草稿或一个已发布快照，明确后续操作所读的数据。

Choose the draft or a released snapshot within the dataset to establish which data subsequent actions will read.

**选项规则与联动交互 / Options and behavior**

只列可读版本，版本号旁标明草稿或已发布。切换后保留仍有效的子集与划分，否则回到有效范围；关闭详情，清空勾选、筛选、相似查询与已选视图。重复选择当前版本保持原状。

List readable versions with draft or published status. Keep the subset and split if valid in the new version; otherwise resolve an available scope. Close details and clear selection, filters, similarity queries and saved-view selection. Reselecting the same version has no effect.

**关联需求 / Related requirements**

- OVW-KPI-03 · 子集 / 划分 / Subsets / splits [上游数据 / Data source]：结构指标必须改读新版本自己的子集与划分清单。 / Structure counts must read the subset and split definitions of the newly selected version.

### CAT-CARD-01 · 数据集名称 / Dataset name

入口动作 / Entry action

**功能说明 / Purpose**

按名称打开数据集，查看版本、成员规模与子集。目录里名称可以相同，进入的是所点卡片的那一份数据集。

Open a dataset to inspect its versions, sample count and subsets. Datasets with the same display name remain separate destinations.

**入口状态与点击交互 / Availability and activation**

有读取权限才能看到卡片。标题显示 Dataset.name；点击标题或用 Enter 激活，按卡片的稳定标识打开概览。浏览者只进入可读版本；此动作不会创建草稿。

Only readable datasets appear. The title shows Dataset.name. Click it or press Enter to open the overview using the card’s stable identifier. Readers land on an accessible version; opening the card does not create a draft.

**关联需求 / Related requirements**

- OVW-KPI-01 · 本版数据 / Version sample count [触发目标 / Opens]：概览用打开的数据集和所选版本统计成员，不能沿用上一个数据集的数量。 / The overview counts members of the dataset just opened and its selected version.

### CAT-CARD-02 · 数据集简介 / Dataset description

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让团队在打开数据前知道这批样本记录了什么，以及可用于什么任务。

Explain what the collection contains and which tasks it supports before someone opens it.

**展示格式与交互表现 / Display and behavior**

在名称下显示业务简介。未填写时显示“暂无数据集描述。”；不把标识或负责人当作简介。该段文字没有独立操作。

Show the description under the name. Display “No dataset description yet.” when empty. Neither the identifier nor the owner substitutes for a description. The paragraph has no action.

**数据来源与计算口径 / Source and calculation**

Dataset.description (string，可空)：团队维护的自由文本简介。目录读取当前有权查看的数据卡；元信息保存成功后刷新。

Dataset.description (nullable string) contains the team’s free-text description. Read it from the accessible dataset card and refresh after a metadata edit.

**关联需求 / Related requirements**

- CAT-CARD-01 · 数据集名称 / Dataset name [口径联动 / Related behavior]：名称和简介描述同一份资产；从名称进入查看完整信息。 / The name opens the asset described by this paragraph.

### CAT-CARD-03 · 数据集标识 / Dataset identifier

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分名称相同的资产，供成员在目录中按标识找回同一份数据集。

Distinguish collections with identical names and find the same dataset again by its identifier.

**展示格式与交互表现 / Display and behavior**

原样显示完整标识，切换界面语言时保持不变。它是只读文本；要打开资产，点击卡片标题。

Display the identifier verbatim in either language. It is read-only; the card title opens the asset.

**数据来源与计算口径 / Source and calculation**

Dataset.dataset_id (string)：创建时分配的唯一标识，不能为空。修改名称或负责人不改变该值，删除后不得重新分配给其他资产。

Dataset.dataset_id (string) is assigned on creation and must be unique and nonempty. A rename or ownership transfer preserves it, and deletion does not release it for reuse.

**关联需求 / Related requirements**

- CAT-CARD-01 · 数据集名称 / Dataset name [口径联动 / Related behavior]：标题跳转使用此标识定位目标，不能用可能重复的名称作键。 / Title navigation uses this identifier, never the potentially duplicated name.

### CAT-CARD-06 · 数据集负责人 / Dataset owner

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

告诉使用者有数据维护或访问问题时该联系谁。负责人属于数据集，不随查看的版本改变。

Identify the person to contact about dataset maintenance or access. Ownership belongs to the dataset across all its versions.

**展示格式与交互表现 / Display and behavior**

在数据集标识后显示一位当前负责人的姓名。此字段只读，点击不会转移所有权，也不会更改分享范围。

Show the current owner’s display name after the dataset identifier. Reading this field neither transfers ownership nor changes sharing.

**数据来源与计算口径 / Source and calculation**

Dataset.owner_id (string) 引用负责维护该资产的账户；用账号资料中的展示姓名显示。移交完成后刷新负责人，不改写历史操作人的姓名。

Dataset.owner_id (string) references the account responsible for the collection. Resolve its display name from the account profile. Refresh after transfer without changing the attribution of past actions.

**关联需求 / Related requirements**

- OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions [权限约束 / Access policy]：读者需要访问权限时，可联系卡片上的负责人检查分享范围；显示姓名本身不会授权。 / A reader requesting access can ask the named owner to review the sharing policy. Displaying the name grants no access.

### CAT-CARD-04 · 发布与草稿标记 / Release and draft labels

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在不进入详情的情况下区分已有正式版本的资产与仍在准备首版的资产。

Distinguish an asset with a release from one still preparing its first version.

**展示格式与交互表现 / Display and behavior**

展示最近一次成功发布的版本；没有发布记录时显示“未发布”。只有具有管理权且存在草稿时，才在发布标签后另列草稿号。

Show the latest successful release or “Unpublished” if none exists. Add a separate draft label only when a draft exists and the reader can manage the dataset.

**数据来源与计算口径 / Source and calculation**

DatasetVersion.published_version (string|null)：最新发布版本的展示号。草稿号独立读取；创建草稿不改变最新发布号，发布成功才替换。

DatasetVersion.published_version (string|null) is the most recent released version label. Read the draft separately. Creating one does not replace the release label; successful publication does.

**关联需求 / Related requirements**

- CAT-CARD-05 · 训练、验证与测试划分 / Training, validation and test splits [口径联动 / Related behavior]：同一张卡的划分统计来自读者有权访问的版本。 / The split bar on the same card describes the version visible to this reader.

### CAT-CARD-05 · 训练、验证与测试划分 / Training, validation and test splits

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

比较当前可读版本中各划分的规模，检查是否缺少验证或测试数据。

Compare split sizes in the visible version to spot a missing validation or test set.

**展示格式与交互表现 / Display and behavior**

条段宽度表示占比；图例显示非空组的整数条数。总数为零时仅显示“暂无样本”。这是只读分布，不会重新分配样本。

Segment width represents share; the legend shows integer counts for nonempty groups. Show “No samples” at zero. The bar does not reassign samples.

**数据来源与计算口径 / Source and calculation**

DatasetVersion.split_counts (map<string, integer>)：管理者优先取草稿，其他人取最新发布快照。排除已删除成员，每条按所属划分计一次；val 与 validation 合并，未知值计入其他。条宽 = 该组数 / 四组总数。

DatasetVersion.split_counts (map<string, integer>) counts live members once by assigned split. Use the draft for managers when available, otherwise the latest release. Merge val and validation; place other values in Other. Width = group count / sum of all four counts.

**关联需求 / Related requirements**

- CAT-CARD-04 · 发布与草稿标记 / Release and draft labels [上游数据 / Data source]：草稿与发布快照成员可能不同，必须先确定统计的版本。 / Resolve the visible version before counting: draft membership can differ from the released snapshot.

### CAT-FIND-01 · 搜索目录 / Search the catalog

筛选与视图 / Filter or view

**功能说明 / Purpose**

从当前有权访问的数据集中按名称或标识找一份资产。

Find an accessible dataset by display name or identifier.

**选项规则与联动交互 / Options and behavior**

搜索框默认为空；逐字缩小当前页签中的结果。清空文字恢复该页签的列表；切到“我管理的”时，同一关键词只能命中有管理权的数据集。

Start with an empty query and filter the active tab as the user types. Clearing restores that tab’s results. Managed by Me restricts the same query to datasets the reader can manage.

**查询过滤规则 / Query semantics**

名称或稳定标识任一个包含关键词即命中，不区分大小写；先按工作空间、读取权和未回收状态限制候选，再匹配文本。计数不得泄露不可读数据集。

Match a case-insensitive substring in the name or stable identifier. Apply workspace, read-access and trash constraints before matching; counts must not reveal inaccessible collections.

**关联需求 / Related requirements**

- CAT-CARD-03 · 数据集标识 / Dataset identifier [上游数据 / Data source]：标识是名称之外的搜索键，重命名后仍可找到原资产。 / The identifier remains searchable after a rename.

### CAT-VIEW-01 · 目录画廊与列表 / Gallery and list views

筛选与视图 / Filter or view

**功能说明 / Purpose**

画廊用封面辨认资产；列表用于逐行对照名称和版本。

Use covers to recognize assets in the gallery, or compare names and versions in a list.

**选项规则与联动交互 / Options and behavior**

两个按钮互斥，选中态跟随当前布局。切换后保持原有搜索词、范围和访问权限，两种布局打开同一个数据集标识。

The two layout buttons are mutually exclusive. Preserve the query, scope and access rules when switching. Both layouts open the same dataset identifier.

**关联需求 / Related requirements**

- CAT-FIND-01 · 搜索目录 / Search the catalog [口径联动 / Related behavior]：改变布局时保留目录关键词，不应重新显示被筛掉的资产。 / Changing layout preserves the query and must not reintroduce filtered assets.

### BRW-DECISION-01 · 指定模型要判断的素材 / Choose the material to judge

表单配置 / Form field

**配置项说明 / Configuration**

为本批问题选择一列原始内容。判断依据来自同一条样本的该列，不能把上一条样本的素材带入下一条。

Choose one source column for the whole question set. Each answer must refer to the material in that sample, never to the preceding sample.

**输入校验与联动规则 / Validation and dependencies**

允许文本、图像、视频、音频及文档；切换后重新筛选能读该类型的模型，废弃旧试跑。单条缺值进入待核对，不当作否。

Allow text, images, video, audio and documents. Recheck model compatibility and invalidate a previous trial on change. Missing material goes to review rather than becoming a negative answer.

**写入字段定义 / Stored field**

运行记录保存数据集版本、子集和源字段名称，使复核人员能从答案找到当时送判的素材。

Record the dataset version, subset and source field on the run so a reviewer can trace an answer back to its input.

**关联需求 / Related requirements**

- BRW-DECISION-02 · 选择决策策展模型 / Select the curation model [口径联动 / Related behavior]：能否选择某个决策模型取决于它能否读取这里的素材类型。 / Eligibility of a decision model depends on its ability to read this material.

### BRW-DECISION-02 · 选择决策策展模型 / Select the curation model

表单配置 / Form field

**配置项说明 / Configuration**

确定由哪个模型针对同一批素材回答问题，使试跑能够代表后续全量执行。

Choose which model answers the questions for this material so the trial represents the intended full run.

**输入校验与联动规则 / Validation and dependencies**

只列已启用且支持该素材类型的决策服务；受限外部服务不能处理未公开且未经脱敏的数据。换模型需重新确认费用。

List only enabled decision services compatible with the material. A restricted external service cannot process private, unsanitized data. Confirm the quote again after changing models.

**写入字段定义 / Stored field**

将实际使用的模型标识记在运行上；历史初判、分布和人工复核记录均保留原模型归属。

Record the chosen model identifier on the run. Historical predictions, distributions and reviews remain attributable to the original model.

**关联需求 / Related requirements**

- BRW-DECISION-12 · 试跑策展问题并估算全量用量 / Trial the questionnaire and estimate full-run usage [上游数据 / Data source]：试跑只使用此处确认的模型，便于决定是否继续处理全量。 / The trial uses this model so its answers can inform the decision to run the full scope.

### BRW-DECISION-03 · 挑选行业问题模板 / Choose an industry question template

筛选与视图 / Filter or view

**功能说明 / Purpose**

在道路、对话或其他行业问题集中选择一个起点，减少从空白列表设计问题的工作。

Choose a starting question set for road scenes, conversations or another domain instead of composing the first draft from scratch.

**选项规则与联动交互 / Options and behavior**

仅改变待载入模板。即使现有问题已修改，切换选项也应保留其文本和列名，直至明确点击载入。

Change only the pending template choice. Preserve edited question text and column names until the user explicitly loads the template.

**关联需求 / Related requirements**

- BRW-DECISION-04 · 载入模板问题 / Load the template questions [触发目标 / Opens]：用户确认载入后，所选模板才替换当前问题。 / The selected template replaces the questions only when explicitly loaded.

### BRW-DECISION-04 · 载入模板问题 / Load the template questions

入口动作 / Entry action

**功能说明 / Purpose**

把选中模板中的问题、答案类型和建议列名填入本次策展，供继续增删或改写。

Populate this curation draft with the selected template’s questions, answer types and suggested column names for further editing.

**入口状态与点击交互 / Availability and activation**

整组替换现有问题，不追加重复题；重置试跑和报价确认。载入不会改变素材字段、提交推理或改写已有数据。

Replace the question set rather than appending duplicates. Clear trial and quote confirmation, retaining the source field. Loading questions does not submit inference or change existing data.

**关联需求 / Related requirements**

- BRW-DECISION-05 · 编写模型要回答的问题 / Write the question the model must answer [触发目标 / Opens]：载入后的每个问题仍可逐题修改判断标准。 / Each loaded question remains editable so its decision criterion can be refined.

### BRW-DECISION-05 · 编写模型要回答的问题 / Write the question the model must answer

表单配置 / Form field

**配置项说明 / Configuration**

一题只描述一个可由当前素材判断的事项，如通话是否涉及退款。答案和置信度都按题保存。

Ask one question that can be judged from the material, such as whether a call concerns a refund. Store the answer and confidence per question.

**输入校验与联动规则 / Validation and dependencies**

允许多题；任一题去除首尾空格后为空时禁止试跑。修改题意使旧答案失去可比性，需重新试跑。

Allow multiple questions, but block a trial if any prompt is blank after trimming. Editing a question invalidates earlier trial answers.

**写入字段定义 / Stored field**

把问题原文和题序保存在运行的问卷快照上，展示历史回答时使用当次文本。

Save question wording and order in the run’s questionnaire snapshot. Display historical answers against that wording.

**关联需求 / Related requirements**

- BRW-DECISION-06 · 设定问题的答案类型 / Set the question’s answer type [口径联动 / Related behavior]：问题应与给定答案类型相符，才能比较各样本的回答。 / Question wording must fit the answer type for answers to be comparable across samples.

### BRW-DECISION-06 · 设定问题的答案类型 / Set the question’s answer type

表单配置 / Form field

**配置项说明 / Configuration**

区分二选一判断与五档评分，让后续能够按是否满足条件或按质量程度筛样。

Distinguish a binary decision from a five-point score so downstream selection can use a yes/no criterion or an ordinal quality rating.

**输入校验与联动规则 / Validation and dependencies**

每题独立选是非或一至五分。换类型后原试跑失效；低置信或缺失结果属待核对，不是零分或否。

Choose binary or one-to-five per question. A type change invalidates the trial. A missing or low-confidence answer needs review; it is neither zero nor No.

**写入字段定义 / Stored field**

保存答案类型，按该类型限制人工改判的可选值，并用对应的答案档位计算分布。

Store the answer type, restrict manual corrections to that domain and aggregate the distribution into its matching bins.

**关联需求 / Related requirements**

- BRW-DECISION-09 · 设置单题待核对阈值 / Set a question’s confidence cutoff [口径联动 / Related behavior]：置信阈值决定是否待核对，不改变此处定义的答案取值范围。 / The confidence threshold sets review status without changing the answer domain.

### BRW-DECISION-07 · 删除策展问卷中的一题 / Remove one question from the questionnaire

入口动作 / Entry action

**功能说明 / Purpose**

在提交前移除当前不需要的问题，同时移除本次草稿中对应的派生列配置。

Remove an unwanted question and its proposed output column from the unsubmitted questionnaire.

**入口状态与点击交互 / Availability and activation**

仅删除所点行并保留其余顺序。批量策展至少保留一题，单素材问题试用至少保留两题；不删除已执行任务的列。

Remove only the selected row and preserve the order of the rest. Keep at least one question for batch curation and two for a single-material trial. Never delete columns from a completed run.

**关联需求 / Related requirements**

- BRW-DECISION-10 · 追加独立策展问题 / Append a curation question [口径联动 / Related behavior]：需要替换判断标准时，可删除原题再新增独立问题。 / A criterion can be replaced by removing the original question and adding a new one.

### BRW-DECISION-08 · 为问题指定派生列名 / Name the question’s derived column

表单配置 / Form field

**配置项说明 / Configuration**

让每道题的正式答案拥有可独立筛选和引用的列，避免后续只能解析整段问答文本。

Give each question a separately addressable output column so filters do not need to parse a block of question-and-answer text.

**输入校验与联动规则 / Validation and dependencies**

一至六十三个字符，英文字母开头，后接字母、数字或下划线。各题互异，不与原字段、非决策派生字段或保留键重名。

Use one to 63 characters, starting with a letter and followed by letters, digits or underscores. Names must differ across questions and cannot collide with source fields, other derived fields or reserved keys.

**写入字段定义 / Stored field**

将列名与问题一同保存。正式执行后按子集和数据集版本登记结果版本；重新使用已有决策列名时保留旧运行的来源。

Save the name with its question. Register full-run output by subset and dataset version, preserving the earlier run’s provenance when a decision column name is reused.

**关联需求 / Related requirements**

- BRW-DECISION-05 · 编写模型要回答的问题 / Write the question the model must answer [上游数据 / Data source]：列的业务含义由该次运行保存的问题正文决定。 / The question text saved with the run defines what the column means.

### BRW-DECISION-09 · 设置单题待核对阈值 / Set a question’s confidence cutoff

表单配置 / Form field

**配置项说明 / Configuration**

以模型对答案的把握程度分流人工核对。对于评分题，低评分本身不是低置信。

Route answers for review based on model confidence. A low score on a rating question is not itself low confidence.

**输入校验与联动规则 / Validation and dependencies**

每题填写零到一之间的有限数值，包含端点；空值不能运行。置信度严格低于阈值才进入待核对，缺失输入始终待核对。

Require a finite value from zero through one per question. Blank is invalid. Confidence strictly below the threshold requires review, and missing input always requires review.

**写入字段定义 / Stored field**

按题保存阈值、初判与初判置信度。样本只要有一题待核对且未被人工确认，就在待核对样本集内计一次。

Store the threshold, original answer and confidence per question. Count a sample once in the review queue if any question still needs a human decision.

**关联需求 / Related requirements**

- BRW-DECISION-12 · 试跑策展问题并估算全量用量 / Trial the questionnaire and estimate full-run usage [口径联动 / Related behavior]：正式执行前可用试跑观察这一阈值带来的人工核对量。 / Use trial answers to inspect the review load produced by this cutoff before a full run.

### BRW-DECISION-10 · 追加独立策展问题 / Append a curation question

入口动作 / Entry action

**功能说明 / Purpose**

在同一次素材读取中再判断一个方面，给新问题独立设置答案类型和列名。

Ask about another aspect of the same material and assign the new question its own type and output name.

**入口状态与点击交互 / Availability and activation**

在末尾新增空白是非题，分配未占用的建议列名，默认置信阈值为 0.72。新增后须补齐题目；单素材试用最多五题。

Append an empty binary question with an unused suggested name and a default cutoff of 0.72. Require question text before running; single-material trials allow up to five questions.

**关联需求 / Related requirements**

- BRW-DECISION-08 · 为问题指定派生列名 / Name the question’s derived column [触发目标 / Opens]：新题建议的列名可在正式执行前调整。 / The suggested output name can be revised before the full run.

### BRW-DECISION-11 · 确认本批试跑报价 / Accept the trial quote

表单配置 / Form field

**配置项说明 / Configuration**

在执行有成本的模型试跑前，要求发起人核对本次范围、计费方式和预计用量。

Ask the submitter to review scope, billing method and estimated usage before starting a model trial that may incur cost.

**输入校验与联动规则 / Validation and dependencies**

未勾选时不能发起试跑。切换客户密钥计费或修改策展配置后重新确认，不把旧报价当作新配置的同意。

Block trial execution without confirmation. Require fresh consent after changing the credential billing method or curation configuration.

**写入字段定义 / Stored field**

确认关联当前参数与试跑样本的报价，勾选动作本身不会执行推理或生成账单。

Bind consent to the current configuration and quoted trial samples. Checking the box does not itself run inference or incur a charge.

**关联需求 / Related requirements**

- BRW-DECISION-12 · 试跑策展问题并估算全量用量 / Trial the questionnaire and estimate full-run usage [权限约束 / Access policy]：报价确认是试跑前须满足的执行条件。 / Quote acceptance is a prerequisite for starting the trial.

### BRW-DECISION-12 · 试跑策展问题并估算全量用量 / Trial the questionnaire and estimate full-run usage

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

在写入列之前检验问题是否可判、答案分布是否可用、以及正式执行预计要耗多少点数。

Validate that the questions can be answered, inspect their answer distributions and estimate the full run before creating result columns.

**前置条件与完整交互规则 / Prerequisites and interaction**

在可执行草稿中，按当前子集顺序取范围内前二十条；不足二十条取全部。检查模型可用、问题与列名合法并已确认试跑报价。

In a writable draft, take the first twenty eligible samples in subset order, or all if fewer. Check model eligibility, question and column validity, and trial quote acceptance.

**数据变更与后端接口契约 / Data changes and API contract**

返回逐样本逐题的答案、置信度和待核对原因。全量估算按该模型计价单位与范围计算，同一素材上的问题数不重复计费。

Return the answer, confidence and review reason per sample and question. Estimate full cost using the model’s billing unit and scope, without multiplying usage by question count.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

配置 → 试跑 → 查看答案及待核对占比。返回调整后旧试跑失效；只有单独确认全量执行才写入正式派生列。

Configure → trial → inspect answers and review share. Editing invalidates the trial; only a separate full-run action writes the derived columns.

**关联需求 / Related requirements**

- BRW-DECISION-09 · 设置单题待核对阈值 / Set a question’s confidence cutoff [上游数据 / Data source]：按单题阈值标出试跑中需要人工复核的回答。 / Use each question’s cutoff to flag answers that need human review in the trial.

### BRW-RECIPE-01 · 使用已有预标注方案 / Use a saved pre-labeling scheme

入口动作 / Entry action

**功能说明 / Purpose**

把曾经验证过的字段、输出和模型组合带到这批样本，避免每批重新配对。

Bring a previously validated combination of inputs, outputs and model to a new batch without rebuilding the mapping.

**入口状态与点击交互 / Availability and activation**

打开可复用方案列表。已有编辑草稿时，先确认是否放弃参数；保留本次选择的样本。选中方案后仍需核对适用范围再提交。

Open the reusable scheme library. Ask before discarding an edited setup and retain the selected samples. Selecting a scheme still requires checking its scope before submission.

**关联需求 / Related requirements**

- BRW-RECIPE-03 · 选择预标注任务类型 / Choose the pre-labeling task [口径联动 / Related behavior]：方案记录的任务必须与新范围中可用的输入类型兼容。 / The saved task must be compatible with inputs available in the new scope.

### BRW-RECIPE-02 · 从空白预标注配置开始 / Start a fresh pre-labeling setup

入口动作 / Entry action

**功能说明 / Purpose**

当新数据的字段或标注目标与已有方案不同时，依次选择本批输入、输出和模型。

Choose inputs, outputs and model anew when the fields or annotation objective differ from an existing scheme.

**入口状态与点击交互 / Availability and activation**

保留选定样本，回到任务与输入步骤。已有未提交参数时先确认是否重置；不会覆盖方案库的已保存版本。

Keep the selected samples and return to task and input setup. Confirm before resetting pending edits. A fresh setup never overwrites a stored scheme version.

**关联需求 / Related requirements**

- BRW-RECIPE-03 · 选择预标注任务类型 / Choose the pre-labeling task [触发目标 / Opens]：新配置首先要求选择与样本字段兼容的预标注任务。 / A fresh setup starts with the pre-labeling task compatible with the sample fields.

### BRW-RECIPE-03 · 选择预标注任务类型 / Choose the pre-labeling task

表单配置 / Form field

**配置项说明 / Configuration**

确定要让模型执行的工作，例如从图片定位对象或把音频转成带时间段的文本，以此决定需要何种输入和输出。

Specify the work, such as locating objects in an image or transcribing audio into timed text. This determines the required input and output.

**输入校验与联动规则 / Validation and dependencies**

仅列子集字段能够支持的任务；更换任务时优先保留兼容主字段，否则选择兼容字段，并重新检查模型服务、默认本体和输出定义。

Offer tasks supported by the subset schema. On change, keep the primary field if compatible, otherwise select a compatible field and reassess the service, default ontology and output definition.

**写入字段定义 / Stored field**

把任务类型与输入配方保存在预标注运行上；任务不同的已有标注不能用于本次跳过判断。

Save the task type with the input recipe on the pre-labeling run. An existing annotation for a different task cannot make this sample eligible to skip.

**关联需求 / Related requirements**

- BRW-RECIPE-04 · 选取预标注输入字段 / Select fields for pre-labeling [口径联动 / Related behavior]：可选输入的类型、数量及能否混合由任务决定。 / The task determines which input types, counts and combinations are valid.

### BRW-RECIPE-04 · 选取预标注输入字段 / Select fields for pre-labeling

表单配置 / Form field

**配置项说明 / Configuration**

指明一条样本的哪些列可以送给模型，以及输出框、实体位置或时间段应当指向哪份源素材。

Specify which columns of a sample are model inputs and where a result box, entity span or time range must point.

**输入校验与联动规则 / Validation and dependencies**

至少保留一个兼容主字段。转写、视频检测等专用任务单选资源；多图检测逐字段处理并关联各自原图。允许组合的任务可附加上下文。

Keep at least one compatible primary field. Dedicated tasks such as transcription and video detection use one resource; multi-image detection yields separate results for each image. Other supported tasks may add context.

**写入字段定义 / Stored field**

按顺序保存字段名及类型；缺失值按样本报告，不把有效数值零或布尔假当作缺失。

Store ordered field names and types. Report absent inputs per sample without treating numeric zero or Boolean false as missing.

**关联需求 / Related requirements**

- BRW-RECIPE-07 · 设定组合输入格式 / Choose how combined inputs are encoded [口径联动 / Related behavior]：在允许组合的任务中，字段类型和名称决定输入如何序列化。 / For composable tasks the field names and types determine input serialization.

### BRW-RECIPE-05 · 上移组合输入字段 / Move an input field earlier

入口动作 / Entry action

**功能说明 / Purpose**

将前置说明或问题移到引用它的内容之前，使同一行数据按需要的阅读顺序进入模型。

Place instructions or a question before the content they refer to so one row reaches the model in the intended reading order.

**入口状态与点击交互 / Availability and activation**

与上方相邻字段交换位置，首项不提供可执行的上移动作。保留所选字段和主定位字段，重新生成预览。

Swap with the preceding field. The first field cannot move up. Keep membership and primary location field intact and refresh the preview.

**关联需求 / Related requirements**

- BRW-RECIPE-07 · 设定组合输入格式 / Choose how combined inputs are encoded [口径联动 / Related behavior]：分段组合输入会按移动后的顺序提交各字段。 / Labeled text follows the revised field order when submitted.

### BRW-RECIPE-06 · 下移组合输入字段 / Move an input field later

入口动作 / Entry action

**功能说明 / Purpose**

将补充材料排在主要内容之后，不必删除字段再重新勾选。

Put supplementary material after the primary content without removing and reselecting a field.

**入口状态与点击交互 / Availability and activation**

与下一字段交换，末项禁用。修改本次配置顺序，不重排子集的原始字段，也不修改其他样本。

Swap with the following field; disable at the last position. Change only the current recipe order, leaving the subset schema and all sample values intact.

**关联需求 / Related requirements**

- BRW-RECIPE-10 · 已有有效结果而跳过的样本数 / Samples skipped for usable previous results [口径联动 / Related behavior]：顺序是可复用输入定义的一部分，不应误跳过不同顺序的结果。 / Order is part of the input signature; results for a different order must not be skipped as identical.

### BRW-RECIPE-07 · 设定组合输入格式 / Choose how combined inputs are encoded

表单配置 / Form field

**配置项说明 / Configuration**

决定模型收到的是按字段名分段的文本，还是保留键名和数据类型的结构化对象。

Choose between text sections labeled with field names and a structured object that preserves names and value types.

**输入校验与联动规则 / Validation and dependencies**

只在支持组合的任务中提供。切换格式刷新当前样本预览；图像作为附件，不把图片地址误作普通正文。

Offer this setting only for composable tasks. Refresh the sample preview on change. Provide images as attachments rather than substituting their addresses as prose.

**写入字段定义 / Stored field**

将格式与有序字段一起写入运行的输入定义。重新判断重复结果时，须区分同一批字段的不同编码。

Persist the encoding alongside ordered fields in the run’s input definition. Distinguish different encodings of the same fields when checking for previous results.

**关联需求 / Related requirements**

- BRW-RECIPE-10 · 已有有效结果而跳过的样本数 / Samples skipped for usable previous results [上游数据 / Data source]：判断已有结果能否复用时须比对这份输入定义。 / Checking a prior result for reuse includes comparing this input definition.

### BRW-RECIPE-08 · 是否再处理已有有效结果的样本 / Include samples that already have usable results

表单配置 / Form field

**配置项说明 / Configuration**

在节省重复推理与为同一批样本生成新结果之间明确选择。

Choose whether to avoid duplicate inference or produce new results for samples already processed.

**输入校验与联动规则 / Validation and dependencies**

关闭时跳过输出和输入定义相同的已有有效结果；打开后恢复这些样本的资格。调整时立即重算本次应处理数。

When off, skip samples with usable results for the same input and output definitions. Turning it on restores those samples to eligibility and updates the execution count.

**写入字段定义 / Stored field**

保存运行的重复处理选项和被跳过的样本标识。重新处理另存结果，不能抹去原标注。

Record the reprocessing choice and skipped sample identifiers. Reruns create separate results and do not erase earlier annotations.

**关联需求 / Related requirements**

- BRW-RECIPE-10 · 已有有效结果而跳过的样本数 / Samples skipped for usable previous results [口径联动 / Related behavior]：该开关决定符合重复条件的样本是否计入跳过数。 / This setting determines whether matching previous results count as skips.

### BRW-RECIPE-09 · 预标注范围中的已选样本 / Samples in the pre-labeling selection

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示本次带入的样本量，作为核对跳过与实际处理数的起点。

Show the size of the incoming selection as the starting point for reconciling skips and actual work.

**展示格式与交互表现 / Display and behavior**

以条为单位，与跳过和应处理分别列出。跨页全选时不截成表格当前页的行数。

Show a sample count separately from skips and eligible work. A cross-page selection must not be truncated to the current table page.

**数据来源与计算口径 / Source and calculation**

从本次带入的样本清单排除已删除项，校验其属于当前子集；一条样本选择多个输入字段仍计一条。

Exclude deleted items from the supplied selection and validate membership in the current subset. Multiple selected input fields still count as one sample.

**关联需求 / Related requirements**

- BRW-RECIPE-11 · 本次应处理样本数 / Eligible samples for this run [上游数据 / Data source]：应处理数要在此选择清单中扣除跳过的样本。 / Eligible work is computed from this selection after removing skips.

### BRW-RECIPE-10 · 已有有效结果而跳过的样本数 / Samples skipped for usable previous results

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

解释已选量与待执行量之间的差额，避免用户误以为部分样本未被选中。

Explain the difference between selection and execution counts so skipped samples are not mistaken for selection loss.

**展示格式与交互表现 / Display and behavior**

显示本批跳过的样本条数；允许重复处理时为零。已有失败记录本身不能成为跳过理由。

Display skipped samples for this batch; show zero when reprocessing is enabled. A failed earlier attempt alone never qualifies as reusable.

**数据来源与计算口径 / Source and calculation**

在同一版本、子集、任务、主字段、有序输入及输出定义下匹配有效结果。切片任务还应比对切分方式与指定切点，再按样本去重。

Match usable results on version, subset, task, primary field, ordered recipe and output definition. For segmentation also compare method and explicit cut points, then deduplicate sample identifiers.

**关联需求 / Related requirements**

- BRW-RECIPE-08 · 是否再处理已有有效结果的样本 / Include samples that already have usable results [口径联动 / Related behavior]：启用重新处理后，已匹配的结果仍保留，但不再排除该样本。 / Enabling reprocessing keeps prior results but no longer excludes the sample.

### BRW-RECIPE-11 · 本次应处理样本数 / Eligible samples for this run

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对将实际提交给预标注任务的样本数，避免把所选样本总数当作执行工作量。

Show how many samples the task will actually receive instead of treating the selection total as the execution volume.

**展示格式与交互表现 / Display and behavior**

以样本条数展示。为零时解释现有结果已覆盖本批，阻止无工作量的提交；多图调用次数另列。

Display samples. At zero, explain that prior results cover the selection and block an empty submission. Show image-field calls as a separate quantity.

**数据来源与计算口径 / Source and calculation**

在有效选择清单内排除本次跳过的标识。执行固定该名单，后续浏览页改筛选不会改变已提交运行。

Remove skipped identifiers from the valid selection. Freeze that list on submission so future browse filters do not alter an existing run.

**关联需求 / Related requirements**

- BRW-RECIPE-09 · 预标注范围中的已选样本 / Samples in the pre-labeling selection [上游数据 / Data source]：所选清单给出计算基数，每个标识最多计一次。 / The selection is the base population, with each sample identifier counted once.

### CAT-TRASH-01 · 打开数据集回收站 / Open dataset trash

入口动作 / Entry action

**功能说明 / Purpose**

查找已从目录移除、仍在保留期内的数据集并检查恢复条件。

Locate datasets removed from the catalog and check whether they are still recoverable.

**入口状态与点击交互 / Availability and activation**

从目录进入回收站，不执行删除。按管理权限展示已回收资产、截止时间与清理进度；普通目录搜索不包含这些资产。

Opening Trash does not delete anything. Show trashed assets, deadlines and cleanup progress subject to management access. Exclude those assets from ordinary catalog searches.

**关联需求 / Related requirements**

- CAT-RESTORE-01 · 检查数据集能否原位恢复 / Inspect dataset restore eligibility [触发目标 / Opens]：选定回收项后，先检查原身份和保留文件，再决定是否恢复。 / Select a trashed asset to check its identity and retained files before restoring it.

### CAT-RESTORE-01 · 检查数据集能否原位恢复 / Inspect dataset restore eligibility

入口动作 / Entry action

**功能说明 / Purpose**

在承诺恢复前核对原数据集标识、版本和子集关系、文件可读性及恢复后的访问范围。

Verify the original dataset identity, version relationships, readable files and post-restore access before committing a restore.

**入口状态与点击交互 / Availability and activation**

只有可管理且未过截止、未终止恢复期的条目可确认。恢复时沿用原标识；曾公开的资产恢复为租户内访问，不自动重新公开。

Allow confirmation only to managers before the deadline and before retention has ended. Preserve the original identifier and restore previously public assets to tenant-only access.

**关联需求 / Related requirements**

- CAT-ACCESS-01 · 目录中的访问范围 / Catalog access policy [口径联动 / Related behavior]：恢复后目录必须展示实际生效的访问范围。 / After restore, the catalog must reflect the access policy actually in force.

### CAT-NEW-01 · 从目录新建数据集 / Start a dataset from the catalog

入口动作 / Entry action

**功能说明 / Purpose**

为一批独立维护的数据申请新的资产身份，后续版本、权限和存储均归该资产。

Start a separately managed collection with its own identity, version history, access policy and storage.

**入口状态与点击交互 / Availability and activation**

具有创建权限时打开新建表单，未提交前不占用目录名；无权限时显示禁用原因。取消返回原目录及搜索范围。

Open setup for users with creation rights. Opening does not reserve a catalog name; explain missing permissions and restore the original catalog scope on cancellation.

**关联需求 / Related requirements**

- OVW-IMPORT-01 · 向当前数据集导入数据 / Start an import into this dataset [触发目标 / Opens]：创建成功后才有可接收首批样本的数据集和草稿。 / The first import needs the dataset and draft established by successful creation.

### CAT-RANGE-01 · 浏览全部可读数据集 / Browse all readable datasets

筛选与视图 / Filter or view

**功能说明 / Purpose**

列出当前工作空间内该账号可以读取的资产，便于跨负责人寻找数据。

Find collections across owners within the current workspace and the signed-in account’s read access.

**选项规则与联动交互 / Options and behavior**

数量按未回收、可读的不同数据集标识统计，不受当前搜索词或展示布局影响。点击保留搜索词，不得因选“全部”展示无权访问的名称。

Count distinct readable, untrashed dataset identifiers before keyword filtering. Keep the current query when switching; All must never disclose inaccessible titles.

**关联需求 / Related requirements**

- CAT-FIND-01 · 搜索目录 / Search the catalog [口径联动 / Related behavior]：搜索只能在当前可见资产集合中继续缩小结果。 / Search narrows this visible set and cannot widen access.

### CAT-RANGE-02 · 只看我管理的数据集 / Show datasets I manage

筛选与视图 / Filter or view

**功能说明 / Purpose**

把目录缩小到自己负责或获授管理权的资产，便于执行发布和维护工作。

Limit the catalog to collections the account owns or manages for release and maintenance work.

**选项规则与联动交互 / Options and behavior**

在可读且未回收的集合中核对负责人和有效管理授权，不把只读协作者算作管理者。没有命中时提供返回全部目录的入口。

Check ownership and effective management grants within the readable, untrashed population. Read-only collaboration does not qualify. Offer the full catalog when the managed set is empty.

**关联需求 / Related requirements**

- CAT-RANGE-01 · 浏览全部可读数据集 / Browse all readable datasets [口径联动 / Related behavior]：全部范围仍受读取权限约束，可用于找回协作但不负责的资产。 / All can recover readable collaborations outside the managed set, subject to read access.

### CAT-RANGE-03 · 解释目录可见范围 / Explain catalog scope

入口动作 / Entry action

**功能说明 / Purpose**

解释为什么同一空间中两位成员看到的目录数量不同，以及为何已回收资产搜不到。

Explain why members of one workspace see different catalog counts and why trashed collections are absent from search.

**入口状态与点击交互 / Availability and activation**

打开说明时保留选中页签和关键词，说明读取权与管理权的区别；收起后焦点仍在范围说明处。

Keep the tab and query unchanged while explaining read versus management access. Dismissing the explanation leaves the scope control available.

**关联需求 / Related requirements**

- CAT-RANGE-02 · 只看我管理的数据集 / Show datasets I manage [口径联动 / Related behavior]：范围说明中的管理资格必须与“我管理的”实际筛选条件一致。 / The explanation of management eligibility must match Managed by Me.

### CAT-SIZE-01 · 可读版本的记录与子集数 / Rows and subsets in the readable version

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在打开资产前对比样本量和组织规模，同时避免通过计数泄露未发布草稿。

Compare collection size and organization before opening an asset without exposing unreleased membership through counts.

**展示格式与交互表现 / Display and behavior**

显示非负的记录数和子集数，已建立但尚无成员的子集仍计入子集数。切换卡片或列表不改变口径。

Show nonnegative row and subset counts. An existing empty subset counts as a subset. Use the same population in gallery and list views.

**数据来源与计算口径 / Source and calculation**

管理者优先读取当前草稿；其他读者使用可读发布快照。按该版本排除已删除行，再分别统计成员数和已定义的子集数。

Use the current draft for managers when available; otherwise use the readable release snapshot. Exclude deleted members, then count rows and defined subsets independently.

**关联需求 / Related requirements**

- CAT-CARD-05 · 训练、验证与测试划分 / Training, validation and test splits [上游数据 / Data source]：划分条与规模徽标必须来自同一份可读版本。 / The split bar and size badge must use the same readable version.

### CAT-COVER-01 · 从预览封面打开数据集 / Open a dataset from its cover

入口动作 / Entry action

**功能说明 / Purpose**

让用户从缩略预览识别数据内容并进入相应资产，封面标注仅用于辨识。

Recognize a collection from its thumbnails and open it; overlays on the cover serve identification only.

**入口状态与点击交互 / Availability and activation**

点击预览区域进入与标题一致的数据集概览。封面内的框不执行编辑，记录数徽标不改变目的地。

Clicking the preview opens the same dataset overview as the title. Boxes are not editable on the cover and its size badge does not change the destination.

**关联需求 / Related requirements**

- CAT-CARD-01 · 数据集名称 / Dataset name [口径联动 / Related behavior]：封面与标题共用稳定资产标识，不以封面图片地址作为跳转依据。 / The cover and title use the stable asset identifier rather than an image URL.

### CAT-TASK-01 · 主要任务与模态徽标 / Primary task and modality badge

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助用户区分画面相似但用途不同的资产，例如影像检测和图文配对。

Distinguish collections with similar previews but different uses, such as detection and image–text pairing.

**展示格式与交互表现 / Display and behavior**

名称旁用一个简短的任务标签说明用途。无专属业务标签时显示已有模态，不猜测业务类型。

Show one concise task label next to the name. Fall back to registered modalities without guessing a use case.

**数据来源与计算口径 / Source and calculation**

优先读取数据卡已登记的主要任务描述；无任务时取最多两种模态。该摘要不是对每条样本重新分类得到的统计。

Prefer the primary task description registered on the dataset card; otherwise use up to two modalities. This is metadata, not a fresh classification of every sample.

**关联需求 / Related requirements**

- CAT-CARD-02 · 数据集简介 / Dataset description [口径联动 / Related behavior]：简介可补充任务背景，但不能改变模态字段的实际类型。 / The description adds task context without changing the actual field types.

### CAT-ACCESS-01 · 目录中的访问范围 / Catalog access policy

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分公开、租户内可见与指定用户访问的数据集，避免误以为目录中可见就可向外分享。

Distinguish public, tenant-only and restricted datasets; appearing in a catalog does not authorize external sharing.

**展示格式与交互表现 / Display and behavior**

显示生效的可见范围，作为只读字段；授权名单不展开在目录中，读者不因点击标记获得更多权限。

Show the effective policy as a read-only label. Do not expose grantee lists or elevate access when the label is clicked.

**数据来源与计算口径 / Source and calculation**

读取数据集级访问策略，不以当前用户角色或发布状态推断；分享配置保存成功后同步更新该标记。

Read the dataset-level access policy independently of user role and release status. Refresh after a successful sharing change.

**关联需求 / Related requirements**

- OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions [上游数据 / Data source]：分享配置决定标签所反映的有效可见性。 / Saved sharing settings determine the effective visibility reflected here.

### CAT-TIME-01 · 目录更新时间 / Last catalog update

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

定位近期发生变更的数据集，与数据产生时间、首次创建时间分别展示。

Identify recently changed collections independently of sample capture time or the original creation date.

**展示格式与交互表现 / Display and behavior**

在目录显示最近一次登记的更新时间；没有具体时刻时不得编造精确到分钟的时间。

Show the most recently recorded update. Without an exact timestamp, do not invent minute-level precision.

**数据来源与计算口径 / Source and calculation**

以数据集元信息中的更新时间为准，不取当前浏览时间、样本中最大的拍摄时间或最近一次下载时间。

Use the collection metadata update timestamp, not the current browse time, latest image capture or most recent download.

**关联需求 / Related requirements**

- CAT-CARD-03 · 数据集标识 / Dataset identifier [口径联动 / Related behavior]：更新时间随资产变化，稳定标识不因更新而改变。 / An update may change this time but preserves the stable dataset identifier.

### CAT-NEW-02 · 为新数据集命名 / Name a new dataset

表单配置 / Form field

**配置项说明 / Configuration**

填写团队在目录、面包屑和导入目标中辨认这份资产所用的名称。

Enter the name teammates will recognize in the catalog, breadcrumbs and import targets.

**输入校验与联动规则 / Validation and dependencies**

去掉首尾空白后要求 4–20 个字符，同一空间不可重名，回收站保留期内的名称也不能占用；失败时保留已填字段。

Trim surrounding whitespace and require 4–20 characters. Names must be unique within the workspace, including trash reservations. Preserve the form on failure.

**写入字段定义 / Stored field**

保存为 Dataset.name，独立分配稳定的数据集标识。正式创建时再次检查唯一性，防止两个成员同时占用同名。

Store Dataset.name separately from the stable dataset identifier. Recheck uniqueness when committing creation to handle concurrent submissions.

**关联需求 / Related requirements**

- CAT-CARD-01 · 数据集名称 / Dataset name [口径联动 / Related behavior]：创建成功后目录标题使用提交的名称打开同一资产。 / The catalog title opens the new asset under the submitted name.

### CAT-NEW-03 · 填写数据来源与用途说明 / Describe the collection

表单配置 / Form field

**配置项说明 / Configuration**

记录数据从哪里来、包含哪些内容及适用场景，供后续使用者判断是否适合任务。

Document provenance, contents and intended use so a reader can judge suitability.

**输入校验与联动规则 / Validation and dependencies**

选填，最长 10,000 字符，保留 Markdown 与换行，显示输入长度；留空也可继续设置首批导入。

Optional, up to 10,000 characters. Preserve Markdown and line breaks and show the length. An empty description does not block initial import setup.

**写入字段定义 / Stored field**

随数据卡保存 description；不应把占位提示或“暂无说明”当作用户填写的正文写入。

Store the description with the dataset card without persisting placeholder text or the empty-state label as user content.

**关联需求 / Related requirements**

- CAT-CARD-02 · 数据集简介 / Dataset description [口径联动 / Related behavior]：目录简介读取该说明，缺值时使用空态。 / The catalog description reads this field and has its own empty state.

### CAT-ADV-01 · 展开创建时的存储与权限选项 / Open storage and access settings during creation

入口动作 / Entry action

**功能说明 / Purpose**

在通常的默认设置之外，为需要客户存储或协作授权的资产配置保存位置与成员。

Set an explicit storage location or team access when default creation settings do not meet collection needs.

**入口状态与点击交互 / Availability and activation**

默认收起；展开或折叠不提交，也不清除已选位置和人员。只有切换存储种类时才替换对应的必填项。

Start collapsed. Opening or closing does not submit or clear locations or people. Switching storage mode changes the required destination fields.

**关联需求 / Related requirements**

- CAT-STORE-01 · 选择数据集默认写入位置 / Select the default write destination [触发目标 / Opens]：展开后选择托管或自有存储，决定后续目标校验。 / Choosing managed or customer storage determines which destination checks follow.

### CAT-STORE-01 · 选择数据集默认写入位置 / Select the default write destination

表单配置 / Form field

**配置项说明 / Configuration**

确定后续导入副本和新生成文件写入平台托管桶还是客户已授权的位置。

Determine whether imported copies and new outputs go to managed storage or a customer-authorized location.

**输入校验与联动规则 / Validation and dependencies**

托管模式要求可写且有容量的桶；客户模式要求验证过的连接与授权前缀。切换后不可继续使用另一模式遗留的桶或连接。

Managed storage requires a writable bucket with capacity. Customer storage requires a verified connection and permitted prefix. Discard incompatible destination references when switching.

**写入字段定义 / Stored field**

保存存储模式及对应的桶标识与区域，或保存连接标识、修订与目标路径；不在数据卡保存访问密钥。

Store the mode plus bucket identifier and region, or connection identifier, revision and target prefix. Never store access keys on the dataset card.

**关联需求 / Related requirements**

- OVW-STORAGE-01 · 查看数据集存储设置 / Inspect storage settings for a dataset [口径联动 / Related behavior]：创建结束后可从数据集存储设置核对实际写入位置。 / Dataset storage settings expose the destination established during creation.

### CAT-NEXT-01 · 确认基本信息并继续创建 / Continue from dataset details

入口动作 / Entry action

**功能说明 / Purpose**

将已核对的名称、存储和权限带到可选的首批导入步骤，同一路径也能创建空资产。

Carry the validated name, destination and access settings to optional first import, including the option to create an empty collection.

**入口状态与点击交互 / Availability and activation**

先检查创建权、名称唯一性与目标写入权限。校验失败停留原步；返回修改存储或授权后，先前导入预检失效，提交前须重新确认。

Check creation rights, name availability and destination write access first. Stay on errors. Changing storage or access after returning invalidates the earlier import preflight.

**关联需求 / Related requirements**

- CAT-NEW-02 · 为新数据集命名 / Name a new dataset [上游数据 / Data source]：名称冲突必须在离开基本信息前定位到对应输入项。 / A name collision must be identified before leaving the details step.

### CAT-CANCEL-01 · 取消数据集创建 / Cancel dataset setup

入口动作 / Entry action

**功能说明 / Purpose**

放弃未提交的资产配置，以免产生无用途的数据集或空导入任务。

Discard uncommitted setup without creating an unwanted collection or empty import job.

**入口状态与点击交互 / Availability and activation**

取消或关闭创建弹窗后清除这一次待创建配置并返回目录；下次新建不带回刚取消的名称、位置或成员。

Canceling or closing clears this pending setup and returns to the catalog. A later creation must not inherit the canceled name, destination or members.

**关联需求 / Related requirements**

- CAT-NEW-01 · 从目录新建数据集 / Start a dataset from the catalog [口径联动 / Related behavior]：目录新建入口可开始一份独立的创建配置。 / The catalog action starts a separate setup after cancellation.

### CAT-MANAGE-01 · 选择新数据集的管理范围 / Choose who can manage the new dataset

表单配置 / Form field

**配置项说明 / Configuration**

明确哪些人可维护草稿、版本和成员，管理权独立于只读访问。

Define who can maintain drafts, versions and membership separately from read-only access.

**输入校验与联动规则 / Validation and dependencies**

可限指定人员或开放给租户内所有用户。选择指定人员时展示名单，创建者始终保留，不允许从授权名单中剔除。

Restrict management to named users or grant it tenant-wide. Reveal the roster for named access and retain the creator as a manager.

**写入字段定义 / Stored field**

记录管理策略和去重后的管理账户标识，租户通用策略不另存无效的指定名单。

Persist the management policy and deduplicated manager account identifiers. Do not retain an ineffective named roster for a tenant-wide grant.

**关联需求 / Related requirements**

- CAT-RANGE-02 · 只看我管理的数据集 / Show datasets I manage [口径联动 / Related behavior]：管理授权决定该资产是否进入成员的“我管理的”目录。 / The effective management grant determines Managed by Me membership.

### CAT-READ-01 · 选择新数据集的读取范围 / Set the new dataset’s read access

表单配置 / Form field

**配置项说明 / Configuration**

规定哪些空间成员可以查看已发布内容，不因设为可读而暴露草稿。

Specify who may read released content without exposing drafts through a read grant.

**输入校验与联动规则 / Validation and dependencies**

可指定名单或选择租户内所有用户；指定名单时保留创建者。创建步骤不直接发布互联网公共链接。

Choose named users or all tenant members. Retain the creator in named access. Dataset setup does not publish an internet share link.

**写入字段定义 / Stored field**

保存数据集级读取策略及对应账户标识，与管理授权分开存储；正式发布前仍须校验版本可读性。

Store the dataset read policy and grantee identifiers separately from management grants. Version readability remains a separate check.

**关联需求 / Related requirements**

- CAT-ACCESS-01 · 目录中的访问范围 / Catalog access policy [口径联动 / Related behavior]：创建生效后目录显示的访问范围从此策略读取。 / The catalog’s access label reflects the committed read policy.

### OVW-MERGE-11 · 给合并后的子集命名 / Name the merged subset

表单配置 / Form field

**配置项说明 / Configuration**

为合并后的唯一目标子集指定名称，使下游可以区分原来源与新范围。

Name the single destination subset so consumers can distinguish the new scope from its sources.

**输入校验与联动规则 / Validation and dependencies**

去除首尾空格后须为一至六十四个字符，不能与现有子集名称重复，包括准备合并的来源；修改名称后须重新确认。

Trim the name and require one to 64 characters. Reject any existing subset name, including selected sources, and reset acknowledgement after editing.

**写入字段定义 / Stored field**

创建时为目标分配新标识，名称写在新子集上。源样本继续使用原身份，不按目标名称构造新样本标识。

Allocate a fresh destination identity and store the name on it. Retain source sample identities rather than deriving new identifiers from the destination name.

**关联需求 / Related requirements**

- OVW-MERGE-17 · 执行子集合并并保留样本身份 / Merge subsets while preserving sample identities [上游数据 / Data source]：确认合并后，成员迁入这个新命名的子集。 / On confirmation, members move into this newly named destination.

### OVW-MERGE-12 · 选择要合并的来源子集 / Choose the source subsets to merge

表单配置 / Form field

**配置项说明 / Configuration**

决定这次重组涉及哪些子集，未勾选的子集保留自己的成员、划分和配置。

Choose which subsets participate. Unselected subsets retain their members, splits and configuration.

**输入校验与联动规则 / Validation and dependencies**

至少选择两个已确认字段规则的子集。每次增减来源都重新检查字段兼容性、所需映射并撤销原确认。

Require at least two subsets with confirmed schemas. Recheck compatibility and required mappings after any selection change and clear the old acknowledgement.

**写入字段定义 / Stored field**

按来源子集标识保存选择，无需按样本逐个打勾；成员由本版清单决定，不跨历史版本挪动数据。

Store source subset identifiers rather than per-sample selections. Determine membership from this version’s manifest without relocating historical data.

**关联需求 / Related requirements**

- OVW-MERGE-13 · 来源子集的字段兼容结果 / Schema compatibility for each source [口径联动 / Related behavior]：选择的来源必须通过同一套字段兼容检查。 / All selected sources must pass the same schema compatibility check.

### OVW-MERGE-13 · 来源子集的字段兼容结果 / Schema compatibility for each source

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

解释哪些来源可以直接合并，避免把同名但类型或用途不同的数据混入同一列。

Explain which sources may merge directly, avoiding columns that share a name but differ in type or role.

**展示格式与交互表现 / Display and behavior**

分别显示字段未确认、与比较源一致或有差异。未通过时不得继续；不能用同样的字段数替代明细比较。

Distinguish an unconfirmed schema, a match with the comparison source and a mismatch. Block on incompatibility; identical field counts are insufficient.

**数据来源与计算口径 / Source and calculation**

比较选中来源的已确认有序字段清单，依次核对名称、类型和用途。任何来源缺规则或定义不同都不允许直接合并。

Compare the confirmed ordered fields of selected sources by name, type and role. A missing schema or mismatch prevents a direct merge.

**关联需求 / Related requirements**

- OVW-MERGE-17 · 执行子集合并并保留样本身份 / Merge subsets while preserving sample identities [权限约束 / Access policy]：正式合并时需要再次确保来源的字段定义可以共用。 / Recheck that the sources can share one schema before committing the merge.

### OVW-MERGE-14 · 每个来源子集的成员数量 / Member count per source subset

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对本次成员迁移的数据量，防止误选一个规模相近但内容不同的子集。

Check the migration size per source so a similarly sized but unintended subset is easier to detect.

**展示格式与交互表现 / Display and behavior**

每个来源行展示当前版本成员数，即便没有被选中也可对照。不以媒体文件数、标注对象数或划分数代替。

Display current-version members for each source row, including unselected rows for comparison. Do not substitute file, annotation or split counts.

**数据来源与计算口径 / Source and calculation**

按当前版本的样本成员和所属子集标识计数。确认范围的总量仅汇总已选来源。

Count current-version sample memberships by subset identifier. Include only selected sources in the confirmation total.

**关联需求 / Related requirements**

- OVW-MERGE-12 · 选择要合并的来源子集 / Choose the source subsets to merge [口径联动 / Related behavior]：是否被选中决定该行成员是否进入合并范围。 / Source selection determines whether its members enter the merge.

### OVW-MERGE-15 · 指定每个来源划分的去向 / Map each source split to a destination split

表单配置 / Form field

**配置项说明 / Configuration**

让负责人决定哪些训练或测试划分应合并、哪些应保持隔离，避免仅凭名称误并测试集。

Let the owner decide which training or test partitions to combine and which to keep separate instead of assuming equal names imply equivalence.

**输入校验与联动规则 / Validation and dependencies**

每个已选来源的每个划分都必须明确选择。允许多个来源指向同一目标，也可用独立目标保留边界；修改后撤销上次确认。

Require an explicit destination for each split in each selected source. Permit many-to-one mapping or distinct targets to retain boundaries. Clear acknowledgement when edited.

**写入字段定义 / Stored field**

以来源子集和来源划分为联合键保存去向。迁移时逐成员按此键写入目标划分，不进行随机重分配。

Key the mapping by both source subset and source split. Apply it per member without random reassignment.

**关联需求 / Related requirements**

- OVW-MERGE-17 · 执行子集合并并保留样本身份 / Merge subsets while preserving sample identities [上游数据 / Data source]：只有完整映射才能在合并后还原每位成员的新划分。 / Complete mappings are required to determine each member’s destination split.

### OVW-MERGE-16 · 确认实际合并范围与划分映射 / Acknowledge merge scope and split mapping

表单配置 / Form field

**配置项说明 / Configuration**

在来源将被新子集替代前，要求操作者核对所选来源数、成员总量与各划分去向。

Before replacing source subsets, require the operator to verify the selected source count, total membership and destination splits.

**输入校验与联动规则 / Validation and dependencies**

只有名称有效、来源兼容且映射齐全时显示。对名称、来源或映射的后续修改都应清除本次确认。

Show only for a valid name, compatible sources and complete mappings. Clear acknowledgement after any change to name, sources or mapping.

**写入字段定义 / Stored field**

这次确认只适用于当前版本的这份迁移计划，勾选本身不会改变成员关系。

Scope acknowledgement to this migration plan and current version. Checking it does not modify any membership.

**关联需求 / Related requirements**

- OVW-MERGE-15 · 指定每个来源划分的去向 / Map each source split to a destination split [上游数据 / Data source]：确认前每个选中来源的划分都必须已经有明确去向。 / Each selected source split requires an explicit destination before acknowledgement.

### OVW-MERGE-17 · 执行子集合并并保留样本身份 / Merge subsets while preserving sample identities

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

把字段一致的来源收拢为一个目标子集，同时保持历史版本和样本标识可追溯。

Consolidate schema-compatible sources into one destination while preserving historical versions and sample identities.

**前置条件与完整交互规则 / Prerequisites and interaction**

限可写草稿；至少两个兼容来源、有效新名称、完整划分映射及显式范围确认，缺一不执行。

Require a writable draft, at least two compatible sources, a valid new name, complete split mappings and explicit acknowledgement.

**数据变更与后端接口契约 / Data changes and API contract**

创建目标子集，继承兼容字段；按映射迁移成员并在目标内重编序号。若来源包含默认子集则目标接替默认身份，生成一条合并运行记录。

Create the destination with the shared schema, migrate memberships and renumber within the target. Transfer default-subset status if selected and record one merge run.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

预检 → 核对迁移计划 → 提交 → 打开新子集。原数据身份与历史版本不变，当前草稿才移除旧来源；失败时不显示迁移成功。

Preflight → review plan → submit → open destination. Preserve sample identity and history; remove old sources only from the current draft. Do not confirm a failed migration.

**关联需求 / Related requirements**

- OVW-MERGE-16 · 确认实际合并范围与划分映射 / Acknowledge merge scope and split mapping [权限约束 / Access policy]：提交只接受用户已核对的同一批来源和映射。 / Commit accepts only the source set and mappings that the user acknowledged.

### OVW-FREEZE-01 · 即将发布的版本与修订 / Version and revision awaiting release

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指出这次检查对应的确切草稿，避免把另一次修订的检查结果用于当前发布。

Identify the exact draft inspected so a successful check for another revision cannot authorize this release.

**展示格式与交互表现 / Display and behavior**

版本号与修订号一起显示。即使版本名称相同，也应能看出草稿是否已更新。

Show the version number with the revision. A renamed or similarly named draft must remain distinguishable after editing.

**数据来源与计算口径 / Source and calculation**

从当前草稿读取版本和修订；提交时重新核验所属数据集与草稿身份，变更后要求复查。

Read both values from the active draft. Recheck dataset and draft identity on submission and require another review after a change.

**关联需求 / Related requirements**

- OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version [口径联动 / Related behavior]：发布必须固定预检所针对的同一版内容。 / The release must freeze the same content reviewed in preflight.

### OVW-FREEZE-02 · 发布覆盖的子集和成员 / Subsets and members covered by release

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

列出发布将固定多少子集、多少条成员，便于识别漏收或意外带入的数据。

Show the number of subsets and member samples to be frozen so missing or unexpected data is visible before release.

**展示格式与交互表现 / Display and behavior**

将子集数和数据条数同时展示；页面筛选、翻页或单个子集的视图不会缩小发布范围。

Show both subset and sample counts. Browse filters, pagination and a single-subset view do not narrow release scope.

**数据来源与计算口径 / Source and calculation**

按目标草稿的子集清单和完整成员清单分别计数。待回收成员须另行处理，不能一边包含在范围中一边静默排除。

Count the draft’s subset manifest and full member manifest separately. Resolve recycled members explicitly rather than silently dropping them from the advertised scope.

**关联需求 / Related requirements**

- OVW-FREEZE-05 · 发布检查：成员身份仍然有效 / Release check: member identity validity [口径联动 / Related behavior]：范围内有失效成员时应在成员身份检查中定位问题。 / Invalid members within this scope are identified by the membership check.

### OVW-FREEZE-03 · 发布前的可见范围 / Visibility at release review

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在固定版本前核对资料对哪些人可见，尤其防止把受限内容误作公开资料。

Review who can see the material before freezing it, particularly to avoid releasing restricted material as public.

**展示格式与交互表现 / Display and behavior**

按数据集的实际访问范围显示；选择公开时另提示外部浏览、下载和许可证责任。预检页不是修改权限的入口。

Display the dataset’s actual access scope. For public access call out external viewing, downloads and licensing responsibility. Access is not edited in preflight.

**数据来源与计算口径 / Source and calculation**

读取该数据集当前有效的访问设置，不能由版本名称、子集数量或文件的可访问地址推断。

Read the dataset’s effective access configuration. Do not infer visibility from a version name, subset count or accessible file address.

**关联需求 / Related requirements**

- OVW-FREEZE-08 · 发布检查：公开许可与来源依据 / Release check: rights for public distribution [上游数据 / Data source]：公开依据检查只在目标访问范围为公开时适用。 / The public-release check applies only when the target access scope is public.

### OVW-FREEZE-04 · 发布检查：是否有可固定的数据 / Release check: nonempty member manifest

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

防止把一个还没有数据的草稿当作可以交付的版本。

Prevent a draft with no data from being delivered as a usable release.

**展示格式与交互表现 / Display and behavior**

至少有一条成员时通过并列出数量；零条显示阻断和最少一条数据的修复条件。

Pass with the member count when at least one member exists. At zero, block and state the requirement to add a sample.

**数据来源与计算口径 / Source and calculation**

检查当前草稿完整成员清单的长度，而不是当前分页的可见行数或历史版本样本总量。

Check the complete draft manifest length, not visible page rows or a historical version’s sample total.

**关联需求 / Related requirements**

- OVW-FREEZE-02 · 发布覆盖的子集和成员 / Subsets and members covered by release [上游数据 / Data source]：该检查使用本次待发布范围的成员数量。 / This check uses the member count for the release under review.

### OVW-FREEZE-05 · 发布检查：成员身份仍然有效 / Release check: member identity validity

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

避免已回收样本以失效引用留在不可修改的交付版本中。

Prevent an immutable release from retaining invalid references to recycled samples.

**展示格式与交互表现 / Display and behavior**

命中回收成员则阻断，并提示恢复身份或明确移出草稿后重检；不允许用同名新样本冒充原身份。

Block on a recycled member. Require restoration of the identity or explicit removal from the draft before rechecking. A new sample with the same name is not a substitute.

**数据来源与计算口径 / Source and calculation**

逐个核对目标草稿成员的删除状态，出现任一已回收标记即不通过，不需要等到整批失效。

Inspect deletion status for each draft member. One recycled member fails this check irrespective of how many others remain valid.

**关联需求 / Related requirements**

- OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version [权限约束 / Access policy]：成员仍失效时不得生成正式快照。 / An unresolved member identity blocks creation of the release snapshot.

### OVW-FREEZE-06 · 发布检查：内容写入已结束 / Release check: no conflicting content writes

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

保证冻结中的数据不会同时被导入、复制或其他内容写入作业改变。

Ensure an import, copy or another content-writing job cannot alter the data while it is being frozen.

**展示格式与交互表现 / Display and behavior**

仍有冲突运行时显示阻断，提示等待其结束再重检。只读交付导出或素材申请不应被当作内容改写。

Block while a conflicting run remains active and require a fresh check after it ends. Read-only exports and material requests are not content mutations.

**数据来源与计算口径 / Source and calculation**

预检、发布按钮可用状态和提交前复检共同使用同一写入判断，不能清单显示通过但提交时才判为冲突。

Apply the same write-conflict predicate in preflight, button availability and submission recheck so the checklist cannot report a false pass.

**关联需求 / Related requirements**

- OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version [权限约束 / Access policy]：存在活动写入时发布必须保留草稿，不留下不完整快照。 / An active write must leave the draft intact rather than create a partial snapshot.

### OVW-FREEZE-07 · 发布检查：当前用户有版本管理权 / Release check: version management permission

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

明确本次操作人是否获准替这个数据集发布版本，防止仅有浏览权的成员改变交付状态。

Verify that the acting user may publish a version for this dataset rather than allowing a viewer to change release state.

**展示格式与交互表现 / Display and behavior**

按实际身份与权限显示通过或阻断。不能把固定姓名或数据集负责人称谓当作所有操作者的授权结论。

Show pass or block for the actual actor and effective permission. A hard-coded name or dataset owner title is not evidence that every actor may publish.

**数据来源与计算口径 / Source and calculation**

在本数据集上计算当前用户的版本管理权；在写入前再次读取，撤回授权后不能凭先前打开的窗口发布。

Evaluate the current user’s version-management grant on this dataset. Recheck before writing so an open dialog cannot bypass revoked permission.

**关联需求 / Related requirements**

- OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version [权限约束 / Access policy]：版本发布在实际写入时也必须校验此权限。 / The release write must enforce this same permission.

### OVW-FREEZE-08 · 发布检查：公开许可与来源依据 / Release check: rights for public distribution

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在公开发布时让负责人判断源数据和原文件是否有合法公开与分发依据。

For a public release, require the owner to review the basis for distributing the source data and original files.

**展示格式与交互表现 / Display and behavior**

公开范围显示需确认并列出许可、原始数据及原件；非公开范围显示不适用，而非宣称已完成公开许可审查。

For public access show confirmation required for licensing, data and originals. For nonpublic access show not applicable, not a claim that public rights were verified.

**数据来源与计算口径 / Source and calculation**

根据本数据集访问范围决定是否要求额外确认。系统只记录操作者确认，不能由公开设置反推权利已经获得。

Determine applicability from the dataset’s access scope. Record the actor’s acknowledgement; a public access setting itself does not prove distribution rights.

**关联需求 / Related requirements**

- OVW-FREEZE-09 · 确认本次固定的发布范围 / Acknowledge the exact release scope [口径联动 / Related behavior]：用户需在确认范围时明确接受适用的公开责任。 / Scope acknowledgement must explicitly cover applicable public distribution responsibility.

### OVW-FREEZE-09 · 确认本次固定的发布范围 / Acknowledge the exact release scope

表单配置 / Form field

**配置项说明 / Configuration**

要求提交人在最后一步确认已核对成员、字段规则及划分，避免只看版本名称就意外发布。

Require final acknowledgement of membership, field rules and splits so a version name alone cannot trigger accidental publication.

**输入校验与联动规则 / Validation and dependencies**

默认未选。公开数据另确认许可、来源及外部下载边界；勾选不消除阻断项，也不直接触发发布。

Default unchecked. For a public dataset also acknowledge licensing, sources and external downloads. Checking neither clears blockers nor triggers publication.

**写入字段定义 / Stored field**

确认只适用于所见数据集、草稿及本次发布请求，不能作为另一个版本的授权。

Bind acknowledgement to the dataset, draft and release request being reviewed. It cannot authorize publishing a different version.

**关联需求 / Related requirements**

- OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version [权限约束 / Access policy]：确认与所有阻断项通过后才允许提交。 / Submission requires this acknowledgement as well as passing all blocking checks.

### OVW-FREEZE-10 · 发布清单检查项目 / Release checklist criterion

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让发布人区分清单正在检查数据就绪、成员身份、写入作业、管理权限还是公开依据。

Distinguish readiness, member identity, conflicting writes, management permission and public rights in the release checklist.

**展示格式与交互表现 / Display and behavior**

每个检查占一行，同行显示结论与解释。查看具体验收条件时，应按该行实际项目阅读。

Use one row per check with its outcome and explanation. The detailed acceptance rule belongs to the specific criterion in that row.

**数据来源与计算口径 / Source and calculation**

项目由发布检查范围确定；即使全部通过也保留各项目，不用单一绿色状态取代清单。

Use the set of checks defined for release. Keep criteria visible even when all pass rather than collapsing the checklist into one green status.

**关联需求 / Related requirements**

- OVW-RELEASE-01 · 检查当前草稿能否发布 / Check readiness for release [上游数据 / Data source]：打开发布检查后按项目展示本次审查内容。 / Opening release review presents the criteria to be inspected.

### OVW-FREEZE-11 · 发布清单结论列 / Release checklist outcome column

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分会阻止发布的错误、尚需人工确认的事项以及当前不适用的检查。

Distinguish release blockers from items requiring acknowledgement and checks that do not apply here.

**展示格式与交互表现 / Display and behavior**

按行显示通过、阻断、需确认或不适用；不要把需确认与已通过用同一状态呈现。

Display Passed, Blocked, Confirmation required or Not applicable for each check. Do not present an unacknowledged item as a pass.

**数据来源与计算口径 / Source and calculation**

结论来自该项目对本次草稿的检查结果，不以用户是否已勾选总确认来覆盖阻断。

Derive each outcome from that criterion’s check against the current draft. Scope acknowledgement never overrides a blocker.

**关联需求 / Related requirements**

- OVW-FREEZE-09 · 确认本次固定的发布范围 / Acknowledge the exact release scope [口径联动 / Related behavior]：需确认的事项由范围确认承接；阻断事项必须另外解决。 / Scope acknowledgement covers items requiring confirmation; blockers must be resolved separately.

### OVW-FREEZE-12 · 发布检查结果的依据 / Evidence behind a release check

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

向发布人说明为什么通过或阻断，以及怎样满足该项条件，而不是仅给状态颜色。

Explain why a release criterion passed or failed and what would satisfy it rather than relying on a status color.

**展示格式与交互表现 / Display and behavior**

逐行展示数量、成员有效性或待处理动作等适用证据，公开检查说明需核对哪些材料。

Show relevant evidence per row, such as counts, identity validity or remediation. For public distribution name the source materials requiring review.

**数据来源与计算口径 / Source and calculation**

从与该行结论相同的草稿和检查快照读取原因；发布范围发生变化后应重新计算两者。

Read the explanation from the same draft and check snapshot as the row outcome. Recompute both after a change in release scope.

**关联需求 / Related requirements**

- OVW-FREEZE-11 · 发布清单结论列 / Release checklist outcome column [口径联动 / Related behavior]：每条依据都应能解释相邻结果列的结论。 / The evidence must explain the adjacent outcome for the same criterion.

### OVW-CARD-02 · 数据卡的模态标签 / Modality tags on the dataset card

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明数据集登记了哪些内容形态，帮助读者判断能否用于自己的任务。

Show which content modalities the dataset catalogues so readers can assess its suitability.

**展示格式与交互表现 / Display and behavior**

每种已登记模态单列一枚标签，图文组合可同时出现两项；这不是样本数统计。

Show each registered modality once. Image and text can coexist; these tags do not count samples.

**数据来源与计算口径 / Source and calculation**

读取所看版本的数据卡模态列表，不根据当前页首个文件的扩展名推断整版数据。

Read the modality list for the card being inspected rather than extrapolating from the first file on the page.

**关联需求 / Related requirements**

- OVW-META-05 · 维护人工模态标签 / Maintain curator-assigned modalities [上游数据 / Data source]：管理员维护的模态构成数据卡上的人工标签。 / The curated modality list supplies the card’s manual tags.

### OVW-CARD-03 · 数据内容使用的语言 / Languages of the dataset content

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助使用者辨认素材采用哪些语言，与账号界面语言无关。

Identify the languages of the material independently of the reader’s interface language.

**展示格式与交互表现 / Display and behavior**

每个登记的语言标识单独显示，多语言数据不折算成单一主语言。

Display each registered language separately rather than reducing multilingual content to one primary language.

**数据来源与计算口径 / Source and calculation**

取数据卡已登记的语言清单；当前查询命中某种语言不会改写数据卡。

Read the registered languages from the dataset card. Filtering rows to one language does not change the card.

**关联需求 / Related requirements**

- OVW-META-03 · 登记数据内容的语言 / Declare content languages [上游数据 / Data source]：语言编辑保存后的值供数据卡阅读。 / Saved content-language tags are the source for this display.

### OVW-CARD-04 · 数据适用的任务类别 / Tasks the dataset supports

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用业务任务说明这批数据的预期用途，例如问答或回答质量复核。

Describe intended uses of the data such as question answering or response quality review.

**展示格式与交互表现 / Display and behavior**

按登记顺序显示任务标签；多项并列不表示已经执行过这些任务。

Show task tags in their registered order. Multiple tags are not evidence of completed runs.

**数据来源与计算口径 / Source and calculation**

来自数据集资料中的任务类别，不能从某个模型最近一次运行反向填充。

Read the declared tasks from dataset metadata rather than inferring them from a recent model run.

**关联需求 / Related requirements**

- OVW-META-04 · 登记适用任务类别 / Declare intended tasks [上游数据 / Data source]：编辑任务类别后更新这批数据的用途说明。 / Editing task categories updates these declared uses.

### OVW-CARD-05 · 数据卡所列许可证 / License declared on the dataset card

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让使用者识别数据集登记的许可条件，在分发原件前核对适用权利。

Identify the dataset’s declared license so recipients can check applicable rights before distributing originals.

**展示格式与交互表现 / Display and behavior**

显示已登记的许可名称；未设置时保持未设置，不据此推断公共领域或允许下载。

Show the registered license name. An unset license means neither public domain nor permission to download.

**数据来源与计算口径 / Source and calculation**

读取对应数据卡的许可值。存储桶的访问权限和数据许可证是不同的信息。

Read the license value on the applicable dataset card, independently of bucket access permissions.

**关联需求 / Related requirements**

- OVW-META-06 · 指定并锁定数据许可证 / Assign and lock the data license [上游数据 / Data source]：展示值来自受发布锁定规则约束的许可证字段。 / The displayed license comes from the field governed by release locking.

### OVW-CARD-06 · 数据集的默认写入位置 / Dataset default write destination

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在开始导入前查看新数据通常会写到哪个桶或客户连接。

Identify the standard bucket or customer connection for new writes before starting an import.

**展示格式与交互表现 / Display and behavior**

平台桶展示桶名和区域；外部连接展示已配置的目标。此处不授予用户直接访问对象的权限。

Show the bucket and region for managed storage or the configured external destination. The summary does not grant direct object access.

**数据来源与计算口径 / Source and calculation**

读取当前数据集的存储策略，不表示已有所有文件都位于这里，也不因更改预设移动原件。

Read the dataset storage policy. Existing objects can live elsewhere and changing the default does not migrate them.

**关联需求 / Related requirements**

- OVW-STORAGE-01 · 查看数据集存储设置 / Inspect storage settings for a dataset [触发目标 / Opens]：可进入存储设置核对该位置的配置。 / Open storage settings to inspect this destination.

### OVW-CARD-07 · 数据卡对应的版本 / Version represented by the dataset card

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分仍可更新的草稿资料与对外阅读的发布快照。

Distinguish editable draft information from the released snapshot being read.

**展示格式与交互表现 / Display and behavior**

同时显示版本号与草稿或发布状态；切换版本后刷新两者，避免沿用上个版本的说明。

Show the version number and its draft or released state together, refreshing both on version change.

**数据来源与计算口径 / Source and calculation**

比对当前可读版本与草稿标识；已发布时资料以对应快照为准。

Compare the readable version with the draft identity. For a release, use the corresponding metadata snapshot.

**关联需求 / Related requirements**

- OVW-VER-01 · 切换数据集版本 / Switch dataset version [上游数据 / Data source]：版本选择决定应当阅读哪一份数据卡。 / The selected version determines which dataset card is shown.

### OVW-BADGE-01 · 版本目录的发布状态 / Release state in the version list

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让成员在进入版本前判断它是否仍可变更。

Tell members whether a listed version is still mutable before they open it.

**展示格式与交互表现 / Display and behavior**

在每个可读版本旁显示草稿或已发布；状态与是否正选中该行分别表示。

Label each readable version as draft or published independently of which row is currently selected.

**数据来源与计算口径 / Source and calculation**

版本标识等于当前草稿时标为草稿，其余必须是可读的发布记录；不从版本号大小推断。

Mark the active draft identity as draft; other listed entries must be readable releases. Do not infer state from version numbering.

**关联需求 / Related requirements**

- OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version [上游数据 / Data source]：正式发布后对应版本在列表中显示为已发布。 / Publishing changes the corresponding list entry to released.

### OVW-ACT-01 · 了解数据集操作记录字段 / Understand dataset activity fields

入口动作 / Entry action

**功能说明 / Purpose**

解释最近操作中的对象、范围、结果、时间和人员，使读者能分辨数据集级和版本级变更。

Explain activity targets, scope, outcomes, times and actors so dataset-wide changes are distinguishable from version changes.

**入口状态与点击交互 / Availability and activation**

打开说明时保留当前概览。标明最近三项按发生时间倒序，异步动作另有任务编号，系统执行与人员执行分别显示。

Keep the overview in place. Explain that the three most recent events are ordered newest first, asynchronous events carry job IDs and system actions have a distinct actor.

**关联需求 / Related requirements**

- OVW-ACT-02 · 查看此数据集的完整操作记录 / Open the full dataset activity history [触发目标 / Opens]：需要检查更早的事件时进入完整记录。 / Open the full history to inspect earlier events.

### OVW-ACT-02 · 查看此数据集的完整操作记录 / Open the full dataset activity history

入口动作 / Entry action

**功能说明 / Purpose**

从概览的最近三条活动继续追溯更早的变更。

Trace changes beyond the three events shown on the overview.

**入口状态与点击交互 / Availability and activation**

打开当前数据集的活动窗口，可核对各版本和数据集级动作；打开记录不会重跑、重试或撤销原动作。

Open activity for this dataset across versions and dataset-wide operations. Inspecting an event neither retries nor undoes the original action.

**关联需求 / Related requirements**

- OVW-ACT-01 · 了解数据集操作记录字段 / Understand dataset activity fields [口径联动 / Related behavior]：完整记录沿用最近操作所解释的范围与对象口径。 / Full history uses the same scope and target definitions as recent activity.

### OVW-LABEL-01 · 展开外部精标导出与回流 / Open external annotation handoff options

入口动作 / Entry action

**功能说明 / Purpose**

将外部标注分为交付数据和接回标注两个方向，让负责人选择正确的交接步骤。

Separate sending data for external annotation from bringing completed labels back so the owner chooses the correct direction.

**入口状态与点击交互 / Availability and activation**

展开显示导出精标数据和导入标注结果。展开本身不生成文件，回流入口仅对有管理权限的用户可用。

Reveal export-for-labeling and import-annotations actions. Expanding creates no file; returning annotations requires dataset management permission.

**关联需求 / Related requirements**

- OVW-IMPORT-01 · 向当前数据集导入数据 / Start an import into this dataset [口径联动 / Related behavior]：收到标注后通过导入流程确认与原样本的关联。 / Returned annotations need an import review against the original samples.

### OVW-SUBACT-01 · 子集列表的行操作 / Actions available for a subset

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明该列管理的是行内指定子集，避免误把操作施加到整个版本。

Identify actions scoped to the listed subset rather than the whole version.

**展示格式与交互表现 / Display and behavior**

分别提供配置与更多操作。配置可核对字段和划分；移出等改写操作受草稿状态限制。

Offer separate configuration and more-actions controls. Configuration exposes fields and splits; mutations such as removal require a draft.

**数据来源与计算口径 / Source and calculation**

以该行的子集标识与当前版本确定目标，复制和移出前分别校验可写状态。

Resolve the target from the row’s subset ID and active version, and check draft writability before copying or removal.

**关联需求 / Related requirements**

- OVW-SUBSET-06 · 打开子集操作菜单 / Open the subset actions menu [触发目标 / Opens]：更多操作展开当前行可执行的子集变更。 / The row menu exposes available changes for this subset.

### OVW-AUTOMODE-01 · 字段规则识别的内容模态 / Modalities identified from field definitions

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

补充人工标签，让维护者看到实际确认的字段规则中包含何种素材。

Complement manual tags by identifying media and content types present in confirmed field definitions.

**展示格式与交互表现 / Display and behavior**

只读展示去重的类型；尚无已确认规则时明确提示，不默认填为文本。

Display distinct types read-only. Indicate when no confirmed schema is available rather than defaulting to text.

**数据来源与计算口径 / Source and calculation**

从具有已确认规则的子集读取字段类型，将图片列表归为图像、音频列表归为音频；纯数值属性不算作媒体。

Inspect field types of subsets with confirmed schemas. Image and audio collections contribute their media types; numeric attributes do not count as media.

**关联需求 / Related requirements**

- OVW-SUBSET-02 · 子集字段规则状态 / Subset schema status [上游数据 / Data source]：未确认的字段规则不能作为自动识别依据。 / Unconfirmed schemas cannot supply authoritative modality evidence.

### OVW-LICLOCK-01 · 许可证能否继续变更 / Whether the license remains editable

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在编辑资料时解释为何许可证可补充或已经锁定。

Explain why a license remains available for completion or has become locked.

**展示格式与交互表现 / Display and behavior**

首次发布时固定已有许可；已有发布版且此前为空时可首次补充，补充后锁定。新草稿不解锁。

Freeze an existing license at first release. A missing license can be supplied once after a release and becomes locked. A new draft does not unlock it.

**数据来源与计算口径 / Source and calculation**

根据许可锁定状态、是否已有发布版本和是否已填写许可判断，提交时再检查。

Evaluate the lock flag, presence of a release and existing license; recheck at submission.

**关联需求 / Related requirements**

- OVW-META-06 · 指定并锁定数据许可证 / Assign and lock the data license [权限约束 / Access policy]：此规则决定许可证字段是否可编辑。 / This rule governs whether the license field can be edited.

### OVW-SAVEMETA-01 · 保存数据集资料更改 / Save revised dataset metadata

入口动作 / Entry action

**功能说明 / Purpose**

把经核对的名称、简介、语言、任务、模态和许可提交为当前数据卡资料。

Commit reviewed name, description, languages, tasks, modalities and license to the current dataset card.

**入口状态与点击交互 / Availability and activation**

检查名称长度、语言标签、任务去重和许可锁定；出错保留输入，成功再更新当前资料，历史发布卡不追溯改写。

Validate name length, language tags, unique tasks and license locking. Preserve edits on error; on success update current metadata without rewriting historical cards.

**关联需求 / Related requirements**

- OVW-LICLOCK-01 · 许可证能否继续变更 / Whether the license remains editable [权限约束 / Access policy]：即使表单打开后状态变化，保存也必须遵守许可锁定。 / Saving must respect the license lock even if it changed while editing.

### OVW-SAVENOTE-01 · 保存当前版本的名称和说明 / Save the version name and notes

入口动作 / Entry action

**功能说明 / Purpose**

把针对这一版的说明关联到所选版本，避免与数据集的公共简介混用。

Attach the revised name and notes to the selected version rather than the general dataset description.

**入口状态与点击交互 / Availability and activation**

提交前核对所选版本和编辑权限。成功后在版本头部读回结果，不创建新版本或改变草稿和发布状态。

Verify the target version and edit permission. On success display the changes in its header without creating a version or changing release status.

**关联需求 / Related requirements**

- OVW-NOTE-02 · 填写本版本说明 / Write version notes [上游数据 / Data source]：保存时使用本次编辑的版本说明。 / The edited release notes are an input to this save.

### OVW-SHARE-04 · 分享时设置管理范围 / Set management access when sharing

表单配置 / Form field

**配置项说明 / Configuration**

决定哪些内部用户能维护数据集及其版本，区别于只有阅读权的人。

Determine which internal users can manage the dataset and its versions, separately from readers.

**输入校验与联动规则 / Validation and dependencies**

在指定用户与租户内所有用户间选择，保留负责人的管理权；修改选择后需保存才生效。

Choose named users or all tenant users while preserving the owner’s management access. Save before the change takes effect.

**写入字段定义 / Stored field**

记录到数据集管理权限策略，作用于当前和未来版本，不作为单条链接的授权。

Persist a dataset management policy applying to current and future versions, not a grant attached to one link.

**关联需求 / Related requirements**

- OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions [口径联动 / Related behavior]：保存分享配置才写入所选管理范围。 / Saving sharing settings commits the selected management scope.

### OVW-SHARE-05 · 分享时设置阅读范围 / Set dataset readership when sharing

表单配置 / Form field

**配置项说明 / Configuration**

决定哪些人可阅读已发布内容，并提示向公众开放时的额外责任。

Choose who can read published content and explain the additional obligations of public access.

**输入校验与联动规则 / Validation and dependencies**

可选指定用户、租户内用户或公开。公开需有许可证并确认来源授权，不能凭链接开放未发布草稿。

Allow named users, tenant members or public access. Public distribution requires a license and acknowledgement of source rights; a link cannot expose an unreleased draft.

**写入字段定义 / Stored field**

将目标可见性保存在数据集级访问策略，不改变管理角色或分享链接的定位参数。

Store the target visibility on the dataset access policy without changing management roles or link coordinates.

**关联需求 / Related requirements**

- OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions [权限约束 / Access policy]：访问范围和公开授权在同一次提交中核验。 / The access policy and public-rights acknowledgement are validated together.

### OVW-PUBLIC-01 · 预览访客可见的公开页 / Preview the public dataset page

入口动作 / Entry action

**功能说明 / Purpose**

发布分享前检查外部读者可以获取的数据卡与版本内容。

Review the card and version content an external reader can access before sharing.

**入口状态与点击交互 / Availability and activation**

进入公开阅读视图，遵守实际已保存的访问权限；预览不保存未提交的权限更改，也不生成授权。

Open the public reading view under effective saved permissions. Previewing neither commits pending access changes nor grants access.

**关联需求 / Related requirements**

- OVW-SHARE-05 · 分享时设置阅读范围 / Set dataset readership when sharing [权限约束 / Access policy]：公开阅读页必须遵守已生效的阅读范围。 / The public page enforces the effective readership policy.

### CAT-TRASH-02 · 清空仍处于保留期的回收项 / Request early cleanup of retained datasets

入口动作 / Entry action

**功能说明 / Purpose**

允许管理员提前结束回收站内数据集的可恢复期限。

Allow an administrator to end the recovery period early for retained datasets.

**入口状态与点击交互 / Availability and activation**

无可处理项或无权限时禁用。打开后列明影响范围并要求输入确认词；仅打开窗口不删除文件。

Disable when there are no eligible items or permission is absent. Show the affected scope and require a typed confirmation; opening the dialog deletes no files.

**关联需求 / Related requirements**

- CAT-RECOVER-03 · 回收项当前能否恢复 / Current restoration eligibility [口径联动 / Related behavior]：确认清空会提前终止按原截止时间恢复的资格。 / Confirming cleanup ends eligibility before the original deadline.

### CAT-TRASH-03 · 从回收站返回数据集目录 / Return from trash to the dataset catalog

入口动作 / Entry action

**功能说明 / Purpose**

检查已删除数据后返回当前用户可读取的活动数据集。

Return to the readable active dataset catalog after checking deleted assets.

**入口状态与点击交互 / Availability and activation**

保留回收项状态；返回不恢复数据、不提前清理，也不更改原恢复截止时间。

Leave retained items untouched. Navigation neither restores items nor starts cleanup or changes their recovery deadlines.

**关联需求 / Related requirements**

- CAT-TRASH-01 · 打开数据集回收站 / Open dataset trash [口径联动 / Related behavior]：需要继续检查保留项时可以从目录再次进入回收站。 / The catalog provides the return path to retained items.

### CAT-DELETE-01 · 待移入回收站的数据集 / Dataset identified for recycling

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

明确即将停止使用的数据集，防止误删同名资产。

Identify the dataset to be taken out of use and distinguish it from similarly named assets.

**展示格式与交互表现 / Display and behavior**

同时显示名称与稳定标识，确认弹窗的目标不能随后台选择漂移。

Show the name together with its stable identifier. Keep the confirmation target fixed even if the background selection changes.

**数据来源与计算口径 / Source and calculation**

从触发删除的记录读取数据集标识，以同一标识复核权限与删除状态。

Read the ID of the record that initiated deletion and use that same ID to recheck permission and deletion state.

**关联需求 / Related requirements**

- OVW-REMOVE-01 · 进入数据集删除确认 / Review a dataset deletion [上游数据 / Data source]：删除入口携带需要核对的数据集身份。 / The removal entry supplies the dataset identity to verify.

### CAT-DELETE-02 · 软删除影响的版本范围 / Versions affected by soft deletion

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

提醒管理者删除会影响整份数据集，绝非只移除当前子集或可见记录。

Explain that deletion affects the entire dataset, not only the selected subset or visible rows.

**展示格式与交互表现 / Display and behavior**

列出发布版本与草稿的总数，同时说明子集、划分与样本都进入保留范围。

Show the combined number of releases and drafts and identify subsets, splits and samples as included.

**数据来源与计算口径 / Source and calculation**

按数据集的发布版本清单计数，存在草稿时加一；不以当前可见页或搜索命中数作为分母。

Count published versions for the dataset and add one if a draft exists. Never derive impact from page size or search matches.

**关联需求 / Related requirements**

- CAT-DELETE-05 · 确认整份数据集停止访问 / Acknowledge loss of access to the dataset [口径联动 / Related behavior]：用户确认的范围是所列全部版本。 / The acknowledgement covers every listed version.

### CAT-DELETE-03 · 移入回收站后的可恢复时限 / Retention period after moving to trash

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在删除前告知何时仍能恢复，帮助管理者区分保留与物理清理。

Explain the recovery window before deletion so retention is distinguishable from physical cleanup.

**展示格式与交互表现 / Display and behavior**

显示七天期限；具体截止时刻须在成功移入后计算，到期或主动清空后不能因文件尚在排队清理而恢复。

State the seven-day window. Compute the exact deadline on a successful move. Pending cleanup never extends eligibility after expiry or explicit purge.

**数据来源与计算口径 / Source and calculation**

截止时间等于移入回收站的时刻加七个二十四小时，不从用户打开确认框时开始计时。

The deadline is the successful move time plus seven 24-hour periods, not the time the confirmation dialog was opened.

**关联需求 / Related requirements**

- CAT-RECOVER-02 · 恢复截止时刻 / Restore deadline [口径联动 / Related behavior]：恢复预检显示实际记录的具体截止时刻。 / Restore preflight displays the recorded deadline.

### CAT-DELETE-04 · 记录移入回收站的原因 / Record a reason for recycling

表单配置 / Form field

**配置项说明 / Configuration**

要求删除操作者留下业务原因，供后续恢复和审查时核对。

Require the operator to state why the dataset is being recycled for later restoration or review.

**输入校验与联动规则 / Validation and dependencies**

必填，可输入最多五百字符，去除两端空白后不能为空；不满足时不允许确认。

Require a nonempty trimmed reason of at most 500 characters. Do not allow confirmation when invalid.

**写入字段定义 / Stored field**

随该数据集的回收记录保存原因，并与删除时间和执行身份关联。

Persist the reason on this dataset’s trash record with the deletion time and actor.

**关联需求 / Related requirements**

- CAT-DELETE-06 · 将数据集及全部版本移入回收站 / Move a dataset and its versions to trash [上游数据 / Data source]：移入时需要将本次填写的原因一起落入回收记录。 / The move must commit the reason alongside the trash record.

### CAT-DELETE-05 · 确认整份数据集停止访问 / Acknowledge loss of access to the dataset

表单配置 / Form field

**配置项说明 / Configuration**

在提交前让用户确认所有版本将停止访问和新的使用。

Before submission require acknowledgement that every version will stop serving access and new use.

**输入校验与联动规则 / Validation and dependencies**

初始未选，勾选本身不触发删除；有未结束的冲突写入时即使勾选也不能继续。

Default unchecked. Checking does not delete the dataset, and cannot override active conflicting writes.

**写入字段定义 / Stored field**

确认只用于本次所选数据集的软删除，不可复用于永久清理或另一份数据集。

Bind acknowledgement to this dataset and this soft-deletion request, not to permanent cleanup or another dataset.

**关联需求 / Related requirements**

- CAT-DELETE-02 · 软删除影响的版本范围 / Versions affected by soft deletion [上游数据 / Data source]：应先展示全部受影响版本再让操作者确认。 / Show all affected versions before requesting acknowledgement.

### CAT-DELETE-06 · 将数据集及全部版本移入回收站 / Move a dataset and its versions to trash

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

暂停数据集的正常访问，同时保留有限时间的原位恢复机会。

Suspend normal access while preserving a limited opportunity to restore the original dataset.

**前置条件与完整交互规则 / Prerequisites and interaction**

仅管理用户在原因与确认齐备后提交；复查是否已经回收，以及是否还有导入、复制、预标注或素材写入未结束。

Require management access, reason and acknowledgement. Recheck existing trash state and outstanding import, copy, prelabel or material writes.

**数据变更与后端接口契约 / Data changes and API contract**

按数据集标识原子登记删除人、原因、删除时刻与恢复截止，保留版本和成员关系；重复提交不能生成新的保留期限。

Atomically record actor, reason, deletion timestamp and expiry by dataset ID while preserving versions and membership. Repeated requests must not extend retention.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

活动数据集 → 保留期内回收项；检查受阻则保持活动，成功后转到回收站。到期或确认彻底删除才转入清理。

An active dataset becomes retained trash. A blocked request leaves it active; success opens trash. Only expiry or explicit purge advances it to cleanup.

**关联需求 / Related requirements**

- CAT-RESTORE-01 · 检查数据集能否原位恢复 / Inspect dataset restore eligibility [触发目标 / Opens]：保留期内可从回收项发起原位恢复预检。 / Retained items can enter restore preflight before expiry.

### CAT-RECOVER-01 · 恢复沿用的身份与版本关系 / Identity and relationships preserved on restore

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让管理者确认恢复会找回原对象，而非生成同名数据集副本。

Confirm that restoring returns the original object instead of creating a similarly named copy.

**展示格式与交互表现 / Display and behavior**

列明数据集标识、版本、子集及划分关系继续沿用；不承诺已失效的外部文件重新可读。

State that dataset identity, versions, subsets and splits are retained. This does not promise renewed access to external files.

**数据来源与计算口径 / Source and calculation**

基于回收项保留的版本与成员清单恢复，不重新按当前目录或名称建立关系。

Restore from retained version and member manifests, not by reconstructing relationships from current directory names.

**关联需求 / Related requirements**

- CAT-RECOVER-07 · 按原身份恢复数据集 / Restore the original dataset [口径联动 / Related behavior]：提交恢复时必须复用同一数据集身份。 / The restore operation must preserve the same dataset identity.

### CAT-RECOVER-02 · 恢复截止时刻 / Restore deadline

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示当前回收项最后还能被恢复的时间边界。

Identify the cutoff beyond which the retained dataset cannot be restored.

**展示格式与交互表现 / Display and behavior**

展示具体日期和时间；到达截止时刻即不可恢复，不以窗口打开时是否还有效为准。

Show a date and time. Eligibility ends at the cutoff even if the dialog was open before then.

**数据来源与计算口径 / Source and calculation**

直接读取回收记录的到期时间；反复打开预检不重算七天期限。

Read expiry from the trash record. Reopening preflight never restarts the seven-day window.

**关联需求 / Related requirements**

- CAT-RECOVER-03 · 回收项当前能否恢复 / Current restoration eligibility [上游数据 / Data source]：期限是恢复资格判断的一项必要条件。 / The recorded deadline is part of the eligibility decision.

### CAT-RECOVER-03 · 回收项当前能否恢复 / Current restoration eligibility

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在确认前说明对象是否仍处于可恢复状态，以及操作者能否执行。

Explain whether the object is still recoverable and whether the actor can restore it.

**展示格式与交互表现 / Display and behavior**

保留期结束、已清理或已主动结束恢复时显示不可恢复；没有权限与期限失效应分别说明。

Distinguish missing permission from expiry, completed cleanup or an explicit end to the recovery period.

**数据来源与计算口径 / Source and calculation**

检查管理权、回收标记、未清理状态、未提前终止且当前时刻早于截止时刻。提交时重新执行检查。

Require management access, retained trash, no purge or early termination and a current instant before expiry. Repeat the checks at submission.

**关联需求 / Related requirements**

- CAT-RECOVER-07 · 按原身份恢复数据集 / Restore the original dataset [权限约束 / Access policy]：不满足恢复条件时即使旧预检曾通过也不能写入。 / A formerly successful preflight cannot override current ineligibility.

### CAT-RECOVER-04 · 恢复涉及的文件边界 / File availability after restoration

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分可随数据集恢复的专属平台文件与需要重新检查可读性的外部原件。

Distinguish retained dataset-owned files from externally controlled originals whose readability must be rechecked.

**展示格式与交互表现 / Display and behavior**

列明保留期内的专属文件可以恢复；外部文件不可读时不能把恢复数据集等同于恢复远端凭据。

State which retained owned files return. Restoring a dataset does not repair external permissions or credentials.

**数据来源与计算口径 / Source and calculation**

按对象归属和保留状态判断，不以样本仍有原地址推断文件存在。

Assess ownership and retention per object rather than assuming that a persisted sample address proves the file exists.

**关联需求 / Related requirements**

- CAT-RECOVER-06 · 确认恢复原数据和保留文件 / Acknowledge restoration of retained content [口径联动 / Related behavior]：确认恢复前需要明确所含文件范围。 / File scope must be understood before confirming restoration.

### CAT-RECOVER-05 · 恢复后的数据访问范围 / Readership after restoration

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

恢复时防止未经审查再次向公众开放，同时保留原受限数据的合理访问范围。

Prevent an unreviewed return to public distribution while retaining appropriate restricted access.

**展示格式与交互表现 / Display and behavior**

原来公开的对象预告恢复为租户内可见；其他对象说明恢复后实际采用的原访问策略。

Show tenant-only readership for formerly public datasets and the retained access policy for other datasets.

**数据来源与计算口径 / Source and calculation**

按保留的访问范围计算目标策略，并与恢复操作一起生效，不把旧分享链接视为额外授权。

Calculate the target policy from retained visibility and apply it with restoration. An old share link conveys no independent grant.

**关联需求 / Related requirements**

- OVW-SHARE-05 · 分享时设置阅读范围 / Set dataset readership when sharing [口径联动 / Related behavior]：恢复后如需重新公开，必须通过分享范围重新授权。 / Making the restored dataset public again requires a deliberate readership change.

### CAT-RECOVER-06 · 确认恢复原数据和保留文件 / Acknowledge restoration of retained content

表单配置 / Form field

**配置项说明 / Configuration**

让操作者明确同意本次预检所述身份、文件和访问范围。

Obtain explicit acknowledgement of the identity, files and access policy shown in preflight.

**输入校验与联动规则 / Validation and dependencies**

默认不勾选；无权限或对象已不可恢复时不能确认。勾选不会提前把数据放回目录。

Default unchecked. Disable if the actor lacks permission or restoration is unavailable. Checking does not return the item to the catalog.

**写入字段定义 / Stored field**

确认仅适用于当前回收记录，不延长保留期，也不授权后续公开。

Limit acknowledgement to this retained record; it neither extends the deadline nor authorizes future publication.

**关联需求 / Related requirements**

- CAT-RECOVER-07 · 按原身份恢复数据集 / Restore the original dataset [权限约束 / Access policy]：只有已确认且当前仍合法的恢复请求可提交。 / Submission requires acknowledgement and continuing eligibility.

### CAT-RECOVER-07 · 按原身份恢复数据集 / Restore the original dataset

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

将仍在保留期的数据集及其保留资源重新提供给有权访问的用户。

Return a retained dataset and its recoverable resources to authorized users.

**前置条件与完整交互规则 / Prerequisites and interaction**

要求管理权和明确确认；提交时重新读取回收项，已到期、已清理或提前终止的请求须拒绝。

Require management access and acknowledgement. Read fresh trash state and reject expired, purged or explicitly terminated records.

**数据变更与后端接口契约 / Data changes and API contract**

以回收项原标识恢复版本与成员关系并更新可见性；原为公开时收紧至租户。保存恢复记录，不创建另一套版本。

Restore versions and membership under the original identity and apply the recovered visibility, restricting formerly public datasets to the tenant. Record restoration without creating duplicate versions.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

保留中 → 恢复活动状态并返回目录；期限冲突 → 保持原清理状态，提示刷新，不使用同名新对象替代。

Retained becomes active and returns to the catalog. On a retention conflict preserve cleanup state and require refresh rather than substituting a new object.

**关联需求 / Related requirements**

- CAT-RECOVER-05 · 恢复后的数据访问范围 / Readership after restoration [口径联动 / Related behavior]：恢复写入必须采用预检展示的访问保护。 / The restore write must enforce the access protection shown in preflight.

### CAT-CHECK-01 · 恢复预检检查项 / Restore preflight criterion

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

将身份、时限、文件和访问权限分开核对，避免单一成功提示掩盖差异。

Separate identity, retention, files and readership checks instead of hiding them behind a single success indicator.

**展示格式与交互表现 / Display and behavior**

每行一个检查主题，其结论在同一行显示，未通过的项目保留可见。

Use one criterion per row alongside its finding, keeping unsuccessful checks visible.

**数据来源与计算口径 / Source and calculation**

由恢复规则确定必查主题，不能只列成功读取的回收项属性。

Derive required criteria from the restore policy rather than listing only successfully read trash metadata.

**关联需求 / Related requirements**

- CAT-RESTORE-01 · 检查数据集能否原位恢复 / Inspect dataset restore eligibility [触发目标 / Opens]：检查项列表是从回收记录进入预检后的核对内容。 / The criteria are reviewed when a retained item enters preflight.

### CAT-CHECK-02 · 恢复预检的逐项结果 / Finding for each restore check

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

展示各项恢复检查在当前数据集上的具体结论。

Show the concrete outcome of each restore criterion for the selected dataset.

**展示格式与交互表现 / Display and behavior**

并列呈现截止时刻、资格和恢复后的权限等各自适用的信息，不用一个统一通过结论取代。

Present applicable facts such as the cutoff, eligibility and resulting permissions rather than one blanket pass.

**数据来源与计算口径 / Source and calculation**

按当前回收记录及有效管理权限逐项读取或计算，窗口打开后的变化在提交时复核。

Read or calculate each finding using the retained record and current management permission, and recheck changes on submission.

**关联需求 / Related requirements**

- CAT-RECOVER-03 · 回收项当前能否恢复 / Current restoration eligibility [权限约束 / Access policy]：是否可恢复是提交时仍须成立的结果。 / Restoration eligibility must remain true at submission.

### ANL-BROWSE-01 · 回到分析范围的数据浏览 / Browse the analysis population

入口动作 / Entry action

**功能说明 / Purpose**

从分析页查看支撑当前分析的样本，以便从汇总值回到原始内容。

Inspect the samples underlying the current analysis rather than reading the aggregate alone.

**入口状态与点击交互 / Availability and activation**

进入同一数据集和版本的浏览页，不额外套用尚未选择的异常阈值或创建处理作业。

Open Browse for the same dataset and version without adding an unselected anomaly threshold or starting a processing job.

**关联需求 / Related requirements**

- BRW-SCOPE-01 · 选择浏览子集 / Choose a subset to browse [口径联动 / Related behavior]：浏览范围决定用户可以继续核对哪些样本。 / Browse scope determines the samples available for inspection.

### ANL-MODE-01 · 配置按字段的质量扫描 / Configure a field quality scan

入口动作 / Entry action

**功能说明 / Purpose**

选择适合某个输入字段的质量检测，区分可测、异常与无法测量。

Choose quality checks suitable for one input field and distinguish measurable, anomalous and unmeasurable cases.

**入口状态与点击交互 / Availability and activation**

进入扫描配置并可回看该范围的历史结果；点击能力卡不运行未选项目，也不直接写入派生字段。

Open scan configuration and history for the scope. Selecting this capability neither runs unselected checks nor writes derived fields.

**关联需求 / Related requirements**

- ANL-FIELD-01 · 指定质量扫描目标字段 / Select the field to inspect for quality [触发目标 / Opens]：先选择目标字段，才能列出适合的质量检查。 / The target field determines the applicable checks.

### ANL-MODE-02 · 检查重复样本分组 / Inspect duplicate grouping options

入口动作 / Entry action

**功能说明 / Purpose**

按指定字段查找完全相同或可能重复的样本，供人工判断是否保留。

Find exact or possible duplicates by a specified field for a subsequent retention decision.

**入口状态与点击交互 / Availability and activation**

打开比对字段与检测模式设置，执行后可查看组和组内保留标记。进入设置不会移除重复样本。

Open the comparison-field and matching-mode controls. An executed check exposes groups and suggested keep flags; opening configuration never removes samples.

**关联需求 / Related requirements**

- BRW-DERIVED-02 · 查看派生字段及其来源 / Inspect derived fields and their origins [口径联动 / Related behavior]：分组标识和保留建议可作为派生字段追溯。 / Group identity and keep recommendations remain traceable as derived fields.

### ANL-MODE-03 · 查看向量与聚类分析 / Inspect embedding and cluster analysis

入口动作 / Entry action

**功能说明 / Purpose**

选择按表示向量分析样本群组，帮助发现密集重复或代表性不足的区域。

Inspect sample groups in embedding space to identify dense or poorly represented regions.

**入口状态与点击交互 / Availability and activation**

显示向量、聚类和画布相关配置；选择分析类型本身不生成新向量或替换既有投影。

Show embedding, cluster and canvas configuration without computing vectors or replacing projections merely on selection.

**关联需求 / Related requirements**

- CAN-BUILD-01 · 构建或刷新二维语义画布 / Build or refresh a semantic projection [触发目标 / Opens]：有合适的输入和向量后才可发起画布构建。 / A canvas build requires suitable inputs and embeddings.

### ANL-MODE-04 · 查看跨模态一致性分析 / Inspect cross-modal consistency options

入口动作 / Entry action

**功能说明 / Purpose**

判断两种素材是否描述同一样本，例如图文错配或字幕与音频时间偏移。

Inspect whether paired modalities correspond, such as a mismatched caption or subtitle offset against audio.

**入口状态与点击交互 / Availability and activation**

进入相应素材配对设置，按实际可用字段核对输入。点击入口不自动修正配对或覆写原文。

Open pairing settings and inspect available inputs. Opening the capability does not repair pairs or overwrite source content.

**关联需求 / Related requirements**

- BRW-DERIVED-02 · 查看派生字段及其来源 / Inspect derived fields and their origins [口径联动 / Related behavior]：运行生成的一致性信号应作为派生结果查看。 / A completed consistency signal is inspected as a derived result.

### ANL-FIELD-01 · 指定质量扫描目标字段 / Select the field to inspect for quality

表单配置 / Form field

**配置项说明 / Configuration**

限定此次扫描的测量对象，避免把样本身份、标签或预测结果当作原始文本材料。

Select the measurement target without treating identifiers, categories or prediction outputs as source material.

**输入校验与联动规则 / Validation and dependencies**

仅列支持的原始文本或媒体字段。切换目标时重置当前选项并展示适用检查与对应历史，运行中不可切换。

Offer supported source text and media fields. A change resets check choices and selects applicable history; disable changes during execution.

**写入字段定义 / Stored field**

在扫描记录中固定字段名与类型，并与当次版本、子集和样本名单共同归档。

Freeze the field name and type with the version, subset and sample manifest in the scan record.

**关联需求 / Related requirements**

- ANL-SCAN-01 · 对选定字段执行所选质量检查 / Run selected quality checks for a field [上游数据 / Data source]：测量和派生字段名均取决于选中的输入字段。 / The selected input determines measurements and derived-field identity.

### ANL-ALL-01 · 勾选该字段的全部检查 / Select every applicable check

入口动作 / Entry action

**功能说明 / Purpose**

一次纳入该字段支持的所有质量检查，便于做全面排查。

Include all checks supported by the selected field in a comprehensive review.

**入口状态与点击交互 / Availability and activation**

只改变当前检测清单，其他字段的项目不加入；按全选后仍须明确执行扫描。

Change the current checklist only, excluding checks belonging to other fields. Execution still requires a separate submission.

**关联需求 / Related requirements**

- ANL-SCAN-01 · 对选定字段执行所选质量检查 / Run selected quality checks for a field [口径联动 / Related behavior]：提交时按勾选后的清单实际测量。 / Execution measures the checks selected at submission.

### ANL-INVERT-01 · 反选当前字段的检查项 / Invert check selection for this field

入口动作 / Entry action

**功能说明 / Purpose**

让复核人快速改查本轮尚未选中的检查，而不必逐项取消再选择。

Switch to checks currently omitted from the review without individually toggling each one.

**入口状态与点击交互 / Availability and activation**

对当前适用清单取补集；原来全选则变成全不选，空清单禁止运行，已有结果不受影响。

Invert within the applicable checks only. All selected becomes none; an empty selection cannot run and existing results remain intact.

**关联需求 / Related requirements**

- ANL-ALL-01 · 勾选该字段的全部检查 / Select every applicable check [口径联动 / Related behavior]：全选或反选均只影响当前目标字段的适用清单。 / Both select-all and invert operate on the current field’s applicable checks.

### ANL-LENGTH-01 · 检测文本的实际字符数 / Measure actual text length

表单配置 / Form field

**配置项说明 / Configuration**

将异常短或过长文本暴露给复核人员，并与缺失文本区分。

Expose unusually short or long content for review while distinguishing absent text.

**输入校验与联动规则 / Validation and dependencies**

勾选后对每条实际字符串按 Unicode 码点计数，空格和换行计入；空串为零，非字符串不能作为零。

When selected, count Unicode code points including spaces and newlines. An empty string has zero length; a non-string is not a zero-length measurement.

**写入字段定义 / Stored field**

将本项选择固定在扫描清单中，输出为该字段的逐样本数值派生列。

Record the check in the scan selection and produce a numeric length per sample for this field.

**关联需求 / Related requirements**

- ANL-SCAN-01 · 对选定字段执行所选质量检查 / Run selected quality checks for a field [口径联动 / Related behavior]：运行时仅对勾选了长度检查的批次写长度结果。 / Write lengths only for scans that selected the length check.

### ANL-CHAR-01 · 检测非预期字符占比 / Measure unexpected character share

表单配置 / Form field

**配置项说明 / Configuration**

查找文本中可疑的替换字符、异常控制符与残留标记，作为人工复核线索。

Identify replacement characters, unexpected controls and leftover markup as review signals.

**输入校验与联动规则 / Validation and dependencies**

排除合法换行、回车与制表符；异常字符数除以实际字符数，最高百分之百，空文本无有效分母。

Exclude normal line feeds, carriage returns and tabs. Divide suspect character count by actual characters, cap at 100 percent and report empty text as unmeasurable.

**写入字段定义 / Stored field**

仅在选中时产生对应字段的百分比测量值，不自动清洗或改变原文。

Produce a percentage measurement for the selected field only when enabled; do not automatically clean or change the source text.

**关联需求 / Related requirements**

- ANL-FIELD-01 · 指定质量扫描目标字段 / Select the field to inspect for quality [上游数据 / Data source]：分母取所选字段的文字，不串入其他内容。 / The denominator comes from the selected text field only.

### ANL-REPEAT-01 · 检测空白与高重复文本 / Measure blank or frequently repeated text

表单配置 / Form field

**配置项说明 / Configuration**

发现仅由符号构成的内容，或在当前名单中频繁重复的模板式文本。

Detect content consisting of symbols only or recurring boilerplate within the current population.

**输入校验与联动规则 / Validation and dependencies**

对归一化后的相同文本按出现次数除以名单总数；无文字或数字的内容记为百分之百风险，不直接判定删除。

Divide the frequency of normalized matching text by population size. Text with no letters or numbers receives a 100 percent signal, not automatic deletion.

**写入字段定义 / Stored field**

为当前字段登记重复度派生值及对应扫描范围，范围变化后旧分值不代表新范围。

Record the repetition score for this field and scan population. Scores from another population are not interchangeable.

**关联需求 / Related requirements**

- ANL-SCAN-01 · 对选定字段执行所选质量检查 / Run selected quality checks for a field [上游数据 / Data source]：频率统计必须使用运行固定的完整样本名单。 / Frequency calculations must use the complete frozen scan population.

### ANL-BASIC-01 · 检查文本字段完整性 / Check text field completeness

表单配置 / Form field

**配置项说明 / Configuration**

检查必填文本缺失或类型不符，区分合法可空值与损坏数据。

Identify absent required text or type mismatches while distinguishing legitimate missing optional values.

**输入校验与联动规则 / Validation and dependencies**

有效文字记正常，必填缺失或非文本类型记异常；可空字段无可用文字时列为无法测量。

Record valid text as normal, a missing required value or wrong type as anomalous, and unavailable optional text as unmeasurable.

**写入字段定义 / Stored field**

按该字段的声明和本行实际值写入离散检查结果，不以其他字段是否有值代替。

Write a discrete result from the field definition and actual row value. Another populated field cannot satisfy this check.

**关联需求 / Related requirements**

- ANL-FIELD-01 · 指定质量扫描目标字段 / Select the field to inspect for quality [上游数据 / Data source]：字段的必填与类型声明决定完整性判断。 / Completeness depends on the selected field’s type and presence requirements.

### ANL-SCAN-01 · 对选定字段执行所选质量检查 / Run selected quality checks for a field

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

为一个确定的样本范围生成可复核的逐项测量和历史回执。

Generate reviewable per-check measurements and a historical receipt for a defined population.

**前置条件与完整交互规则 / Prerequisites and interaction**

需要运行权、非空名单及至少一项检查。冻结字段、名单和勾选项，处理时阻止重复发起；范围变化则不回写。

Require run permission, a nonempty population and at least one check. Freeze the field, identities and selected checks, block duplicate starts and abandon writeback if scope changes.

**数据变更与后端接口契约 / Data changes and API contract**

登记运行身份、版本、子集、划分、输入标识与各项测量，按样本身份写派生列。无原件或无法测量保存缺值，不伪造正常结果。

Record run identity, version, subset, split, input identities and check measurements. Write derived values by sample ID. Preserve unavailable measurements as missing.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

配置 → 运行 → 回执与分布。失败保留错误，历史按同字段和范围读取；后续调阈值只查询已有测量，不重新执行检测。

Configuration proceeds to execution, receipt and distribution. Retain failures, scope history to the same field and population, and reuse measurements when adjusting review thresholds.

**关联需求 / Related requirements**

- BRW-DERIVED-02 · 查看派生字段及其来源 / Inspect derived fields and their origins [触发目标 / Opens]：运行登记的字段可从派生字段管理追溯。 / Derived-field management exposes the outputs of the recorded run.

### EVL-WORD-01 · 转写词错误率 / Word error rate

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

衡量把预测转写对齐到参考文本时的词级编辑错误，用于空白分词适用的语言。

Measure word-level alignment errors against reference transcripts where whitespace tokenization is appropriate.

**展示格式与交互表现 / Display and behavior**

以百分比显示；参考词总数为零显示无可用比率。插入过多时允许超过百分之百。

Display a percentage or no rate if total reference words are zero. Excess insertions may produce a rate above 100 percent.

**数据来源与计算口径 / Source and calculation**

汇总可评价配对的词替换、删除、插入数，再除以参考词总数；不平均各条百分比。预测正常返回空文本时计删除。

Sum word substitutions, deletions and insertions over evaluable pairs, then divide by total reference words. Do not average row rates; a valid empty prediction contributes deletions.

**关联需求 / Related requirements**

- EVL-COVER-02 · 可评价样本 / Scorable sample pairs [上游数据 / Data source]：仅有有效配对的样本参加错误率计算。 / Only evaluable transcript pairs contribute to this rate.

### EVL-CHAR-01 · 转写字符错误率 / Character error rate

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

按字符衡量预测和参考的差异，避免无空格文本被当作一个长词。

Measure transcript differences by character so unspaced language is not treated as one long word.

**展示格式与交互表现 / Display and behavior**

汇总显示百分比，参考字符为零时不显示零错误率；结果不代表说话人分离准确度。

Display the aggregate percentage, leaving it undefined when no reference characters exist. This does not measure speaker diarization.

**数据来源与计算口径 / Source and calculation**

移除空白后按 Unicode 字符对齐，汇总替换、删除与插入再除以累计参考字符。缺失结果与有效空预测分别处理。

Remove whitespace, align Unicode characters, sum substitutions, deletions and insertions and divide by total reference characters. Distinguish unavailable results from valid empty predictions.

**关联需求 / Related requirements**

- EVL-WORD-01 · 转写词错误率 / Word error rate [口径联动 / Related behavior]：两项使用同一有资格的配对范围，分词单位不同。 / Both rates use the same eligible pairs but different token units.

### EVL-DETAIL-01 · 展开逐样本评价结果 / Inspect individual evaluation results

入口动作 / Entry action

**功能说明 / Purpose**

从聚合结果回查参与评价的样本，了解差异集中在哪些输入。

Trace aggregate scores to the contributing samples to locate the inputs responsible for differences.

**入口状态与点击交互 / Availability and activation**

显示可评价明细总数并最多列出前一百条；显示上限仅影响预览，不改变上方汇总分母。

Show the total number of scored rows and preview at most the first hundred. The display limit does not change the aggregate denominator.

**关联需求 / Related requirements**

- EVL-COVER-02 · 可评价样本 / Scorable sample pairs [上游数据 / Data source]：明细只包含真正完成配对计算的样本。 / Detail rows come only from pairs that were scored.

### IMP-COMPARE-01 · 按目标子集对照来源字段 / Compare input fields with a target subset

表单配置 / Form field

**配置项说明 / Configuration**

在映射前决定参照哪一套字段规则，避免把同名来源列写入错误的子集。

Choose the schema to compare against before mapping, so a familiar column name does not direct data into the wrong subset.

**输入校验与联动规则 / Validation and dependencies**

可选已有子集或新建子集；切换时清除原目标的字段映射并按新规则重新核对。

Choose an existing or new subset. Changing it clears mappings for the previous target and requires review against the new schema.

**写入字段定义 / Stored field**

将目标子集标识与此批映射配置关联，映射阶段不向目标写入数据。

Associate the target subset ID with this batch’s mapping configuration, without writing records during comparison.

**关联需求 / Related requirements**

- IMP-TARGET-01 · 确认导入目标子集 / Confirm the import destination subset [口径联动 / Related behavior]：提交阶段应再次核对映射所指的目标子集。 / Review the mapped target again at submission.

### IMP-MAPCOL-01 · 指定一个来源字段的保存去向 / Map an input field to its destination

表单配置 / Form field

**配置项说明 / Configuration**

决定本列进入哪个目标字段，或明确将此列排除在本次导入之外。

Choose the destination field for this input column, or explicitly omit it from this import.

**输入校验与联动规则 / Validation and dependencies**

展示兼容字段，文件类输入按资源类型适配；新增字段须另行确认规则变更。未纳入不等于用空值覆盖旧字段。

Offer compatible fields, matching resource types for file inputs. Adding a field requires confirmation of a schema change. Omitting it does not overwrite an existing value with null.

**写入字段定义 / Stored field**

按来源字段名记录目标键或排除状态；预检与实际写入都使用这份映射。

Record a destination key or exclusion for the source field name. Preflight and the actual import use the same mapping.

**关联需求 / Related requirements**

- IMP-COMPARE-01 · 按目标子集对照来源字段 / Compare input fields with a target subset [上游数据 / Data source]：候选目标字段来自当前对照子集的规则。 / Candidate destinations come from the selected comparison schema.

### IMP-PEEK-01 · 预览映射前的来源记录 / Preview source records during mapping

入口动作 / Entry action

**功能说明 / Purpose**

检查样例值与嵌套结构，再决定如何命名、映射和指定字段类型。

Inspect values and nested structures before choosing field names, mappings and types.

**入口状态与点击交互 / Availability and activation**

按来源顺序显示最多五条，标题显示实际预览数；合上预览不重置映射，预览数不是可导入总数。

Show at most the first five input records with the actual preview count. Collapsing preserves mappings; preview size is not the importable total.

**关联需求 / Related requirements**

- IMP-MAPCOL-01 · 指定一个来源字段的保存去向 / Map an input field to its destination [口径联动 / Related behavior]：查看实际值可帮助判断目标字段是否选对。 / Actual values help verify the chosen destination.

### IMP-TARGET-01 · 确认导入目标子集 / Confirm the import destination subset

表单配置 / Form field

**配置项说明 / Configuration**

将本批数据交给指定草稿的已有或新子集，明确成员归属。

Direct the batch to an existing or new subset of the writable draft, establishing membership.

**输入校验与联动规则 / Validation and dependencies**

更换子集后清除旧映射并重新指定适用划分。新建目标应校验名称唯一；只读发布版本不得接收追加。

Changing target clears stale mappings and resets the split to a valid choice. Check uniqueness for new subsets and reject writes to immutable releases.

**写入字段定义 / Stored field**

固定任务的目标版本与子集标识；只有通过预检并提交才创建成员。

Pin the target version and subset ID in the job. Create members only after validated submission.

**关联需求 / Related requirements**

- IMP-SPLIT-01 · 选择固定划分或按比例分配 / Choose fixed or proportional split assignment [口径联动 / Related behavior]：目标子集定义本次可用划分。 / The target subset defines the available split policy.

### IMP-SPLIT-01 · 选择固定划分或按比例分配 / Choose fixed or proportional split assignment

表单配置 / Form field

**配置项说明 / Configuration**

决定新样本进入一个指定划分，还是按可复核的比例划分。

Choose between sending new members to a single split and assigning them by a reproducible ratio.

**输入校验与联动规则 / Validation and dependencies**

固定方式要求选本子集的一个划分；比例方式显示训练、验证、测试比例与随机种子，不能同时套用固定划分。

For fixed assignment select one split of the target subset. Ratio mode exposes train, validation and test shares and a seed instead of a fixed split.

**写入字段定义 / Stored field**

将分配模式和对应参数关联本次导入；只追加字段时保留已有成员划分。

Record the method and its applicable parameters on this import. Field-only updates preserve existing split membership.

**关联需求 / Related requirements**

- IMP-SPLIT-02 · 指定导入后的固定划分 / Choose the destination split [口径联动 / Related behavior]：只有固定方式会把所有新增成员放入同一个划分。 / Only fixed assignment directs all new members into one split.

### IMP-SPLIT-02 · 指定导入后的固定划分 / Choose the destination split

表单配置 / Form field

**配置项说明 / Configuration**

将本批新增样本统一写入目标子集中已存在的指定划分。

Assign every new member in this batch to one existing split in the target subset.

**输入校验与联动规则 / Validation and dependencies**

只列目标子集的划分；切换子集后不得保留已不存在的划分标识。

Offer splits of the selected subset only. A subset change must not retain an invalid split identifier.

**写入字段定义 / Stored field**

将该划分标识写入新成员关系，不更改源文件或其他子集内同一样本的划分。

Store the chosen split in the new membership record without changing the source file or memberships in other subsets.

**关联需求 / Related requirements**

- IMP-TARGET-01 · 确认导入目标子集 / Confirm the import destination subset [上游数据 / Data source]：固定划分必须属于此次确认的导入目标。 / The fixed split must belong to the confirmed destination.

### IMP-COUNT-01 · 当前批次的来源记录数 / Input records in this batch

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明解析与配对后有多少来源记录进入检查，区分记录数、文件数与最终成功数。

Count source records entering validation after parsing and pairing, separately from files or eventual successful writes.

**展示格式与交互表现 / Display and behavior**

在提交前列出整数；排除某条问题记录不改变原批次的来源总数。

Display an integer before submission. Excluding an invalid record does not reduce the original source count.

**数据来源与计算口径 / Source and calculation**

使用输入记录清单的长度，多个配对文件组成一条样本时按一条记录计。

Count entries in the input manifest. Several paired files forming one sample count as one record.

**关联需求 / Related requirements**

- IMP-COUNT-02 · 通过预检的可导入数据量 / Records eligible after validation [口径联动 / Related behavior]：来源总数和可导入数分开显示，才能解释预检差额。 / Separate source and eligible counts explain the preflight difference.

### IMP-COUNT-02 · 通过预检的可导入数据量 / Records eligible after validation

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在真正写入前告诉用户有多少条满足当前映射和目标条件。

Before writing, report how many records satisfy the current mappings and destination requirements.

**展示格式与交互表现 / Display and behavior**

显示可执行条数，不作为已写入结果。问题修复或排除、目标变化后刷新。

Show an eligible count rather than a successful-write count, refreshing after repairs, exclusions or target changes.

**数据来源与计算口径 / Source and calculation**

从本次写入候选数扣除仍有问题的记录数；重复跳过项和已排除项不再算入可写名单。

Subtract remaining invalid records from the write candidates; exclude skipped duplicates and explicitly excluded records from that population.

**关联需求 / Related requirements**

- IMP-COMMIT-01 · 按已核对的范围提交导入 / Submit a reviewed import batch [上游数据 / Data source]：正式提交应以预检确认的可执行名单为依据。 / Submission uses the eligible population established in preflight.

### IMP-COUNT-03 · 仍需处理的问题记录数 / Records with unresolved validation problems

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明还有多少条来源数据阻止当前批次提交。

Show how many input records still block submission of this batch.

**展示格式与交互表现 / Display and behavior**

按条而非按错误项展示；一条记录同时缺两个必填字段仍只算一条。

Count records rather than errors. A record missing two required fields still contributes one.

**数据来源与计算口径 / Source and calculation**

在未排除的候选中按来源行索引合并校验问题；修复并通过复检或明确排除后移出计数。

Group issues by source row among nonexcluded candidates. Remove a row only after successful revalidation or explicit exclusion.

**关联需求 / Related requirements**

- IMP-COUNT-04 · 主动排除的来源记录数 / Explicitly excluded input records [口径联动 / Related behavior]：已排除的问题行与仍阻断提交的行分别计数。 / Excluded problems and outstanding blockers are counted separately.

### IMP-COUNT-04 · 主动排除的来源记录数 / Explicitly excluded input records

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

解释预检中主动不提交了多少条，避免将排除误报为写入失败。

Show how many records were deliberately kept out of submission without reporting them as write failures.

**展示格式与交互表现 / Display and behavior**

数量为零也展示；若恢复排除项，应重新进入校验并更新问题与可导入数。

Show zero explicitly. Restoring an excluded record returns it to validation and refreshes both eligible and problem counts.

**数据来源与计算口径 / Source and calculation**

按本批唯一排除行索引计数，不改变来源记录或生成失败任务。

Count distinct excluded row indexes in the batch. Exclusion neither alters inputs nor creates a failed import job.

**关联需求 / Related requirements**

- IMP-COUNT-01 · 当前批次的来源记录数 / Input records in this batch [上游数据 / Data source]：被排除的记录仍是原来源清单的一部分。 / Excluded records remain part of the original input manifest.

### IMP-REVIEW-01 · 核对已有子集的增量写入策略 / Review incremental writes to an existing subset

入口动作 / Entry action

**功能说明 / Purpose**

比较追加成员、按键匹配和标注更新等写入边界，避免误覆盖已有数据。

Review append, keyed matching and annotation-write boundaries before changing an existing subset.

**入口状态与点击交互 / Availability and activation**

展开预检与增量配置后核对目标、匹配字段及异常处理；仅展开不执行写入，检查结果应区别新增、匹配和隔离。

Expand to inspect destination, identity matching and issue handling. Expansion performs no write; distinguish new, matched and isolated records in review.

**关联需求 / Related requirements**

- IMP-TARGET-01 · 确认导入目标子集 / Confirm the import destination subset [口径联动 / Related behavior]：增量预检的目标必须与实际写入目标一致。 / Incremental review and actual writes must target the same subset.

### IMP-BACK-01 · 返回上一个适用的导入步骤 / Return to the preceding applicable import step

入口动作 / Entry action

**功能说明 / Purpose**

允许在正式提交前更正来源、配对或映射，保留仍然适用的选择。

Allow correction of the source, pairing or mappings before submission while retaining still-applicable choices.

**入口状态与点击交互 / Availability and activation**

按实际经过的步骤返回，跳过免配对来源不需要的步骤；处理或预检未结束时不得重入并修改名单。

Follow the actual path, skipping pairing for sources that do not need it. Block re-entry while processing or preflight is outstanding.

**关联需求 / Related requirements**

- IMP-COMPARE-01 · 按目标子集对照来源字段 / Compare input fields with a target subset [口径联动 / Related behavior]：返回调整映射后须按新目标重新检查。 / Returning to change mappings requires rechecking the new target.

### IMP-NEXT-01 · 确认来源并进入组织或映射 / Advance from source selection

入口动作 / Entry action

**功能说明 / Purpose**

在已取得可处理输入后，让导入继续到适合当前来源的下一步。

Continue only after processable input is available, taking the path applicable to that source.

**入口状态与点击交互 / Availability and activation**

输入尚未读取完成则禁用。需要配对的文件先组织样本，已具备结构的纯记录可直接确认映射，全部重复跳过则查看提交回执。

Disable until inputs are ready. File groups go to sample organization, structured records may proceed to mapping, and an all-skipped batch goes to submission review.

**关联需求 / Related requirements**

- IMP-ORGANIZE-01 · 决定来源文件如何组成样本 / Choose how files become samples [触发目标 / Opens]：跨文件输入需要在下一步确定样本组织方式。 / Cross-file sources require sample organization in the following step.

### IMP-NEXT-02 · 确认配对结果并继续 / Advance from reviewed pairings

入口动作 / Entry action

**功能说明 / Purpose**

在每个来源文件已明确如何组成记录后，开始核对字段写入目标。

Proceed to field mapping after determining how source files form records.

**入口状态与点击交互 / Availability and activation**

没有组成样本、存在未解决的冲突或空映射时阻止继续；通过后使用实际配对结果作为映射输入。

Block when no samples form or unresolved collisions or empty mappings remain. Pass the reviewed pairing output into mapping.

**关联需求 / Related requirements**

- IMP-MAPCOL-01 · 指定一个来源字段的保存去向 / Map an input field to its destination [触发目标 / Opens]：来源列由已经核对的配对行提供。 / Reviewed paired rows supply the input columns for mapping.

### IMP-NEXT-03 · 确认字段映射并启动预检 / Validate mappings and start preflight

入口动作 / Entry action

**功能说明 / Purpose**

在执行写入前把已经核对的字段映射交给目标与记录校验。

Hand reviewed field mappings to destination and record validation before any data is written.

**入口状态与点击交互 / Availability and activation**

配置错误时留在字段页并保留修改。进入预检后核对合法目标、字段类型和逐条问题，成功预检不等于已提交。

Stay on mapping with edits intact on configuration error. Preflight checks destinations, field types and record issues; passing does not submit the batch.

**关联需求 / Related requirements**

- IMP-COUNT-03 · 仍需处理的问题记录数 / Records with unresolved validation problems [触发目标 / Opens]：预检会按记录列出仍需处理的问题。 / Preflight counts records still requiring attention.

### IMP-COMMIT-01 · 按已核对的范围提交导入 / Submit a reviewed import batch

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

将通过预检的来源名单与目标固定在可追溯任务中，允许随后离开页面。

Freeze validated inputs and destination in a traceable job that can continue after leaving the page.

**前置条件与完整交互规则 / Prerequisites and interaction**

仅在可写草稿、权限有效、预检完成且问题已解决时允许提交；没有可写项时，仅明确的全部跳过批次可提交跳过回执。

Require a writable draft, valid authorization, completed checks and no unresolved blockers. An empty write set is accepted only as an explicitly all-skipped receipt.

**数据变更与后端接口契约 / Data changes and API contract**

固定来源、映射、目标版本、子集、划分与排除名单，分配任务标识，防止重复提交生成两批成员。记录逐行成功、失败与跳过。

Freeze source, mappings, target version, subset, split and exclusions. Assign a job identity and prevent duplicate submission from creating duplicate memberships. Record row outcomes.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

待预检 → 可提交 → 排队或运行 → 完成、部分失败或失败。已跳过的记录保持原样，成功与失败均可从历史回查。

Preflight leads to ready, then queued or running, and finally success, partial failure or failure. Skipped records stay unchanged and history retains outcomes.

**关联需求 / Related requirements**

- IMP-HISTORY-05 · 查看单次导入回执 / Inspect a single import receipt [触发目标 / Opens]：通过任务回执可按同一标识追查提交的实际结果。 / The job receipt traces actual outcomes for the submitted identity.

### MIN-EXIT-01 · 离开配置并查看挖掘任务列表 / Leave configuration for the mining task list

入口动作 / Entry action

**功能说明 / Purpose**

在无需启动本次配置时回到当前数据集的已有挖掘记录。

Return to existing runs of the current dataset when the configuration does not need to be launched.

**入口状态与点击交互 / Availability and activation**

离开配置不视为提交或完成试跑；任务列表只列已经登记的任务。

Leaving configuration neither submits a job nor counts as a successful trial. List only registered runs.

**关联需求 / Related requirements**

- MIN-LIST-03 · 打开某次挖掘任务的结果 / Open results for one mining run [触发目标 / Opens]：回到列表后可以打开已有运行核对结果。 / Existing runs can be inspected after returning to the list.

### MIN-STAGE-01 · 回到数据与目标步骤 / Revisit data and goals

入口动作 / Entry action

**功能说明 / Purpose**

在后续步骤发现范围有误时返回任务名、输入名单与字段配置。

Return to naming, population and input fields when a later step reveals a scope problem.

**入口状态与点击交互 / Availability and activation**

可从后续步骤返回首步。实际修改输入或范围会使旧预检和试跑失效；点击步骤标签本身不启动运行。

Allow returning to step one from a later stage. Editing scope or inputs invalidates earlier checks and trials; navigating does not start work.

**关联需求 / Related requirements**

- MIN-CFG-02 · 挖掘数据范围 / Mining input scope [触发目标 / Opens]：该步骤定义后续预测所使用的样本集合。 / This step defines the population supplied to prediction.

### MIN-STAGE-02 · 回看预测来源配置 / Revisit prediction-source configuration

入口动作 / Entry action

**功能说明 / Purpose**

从步骤条回到为样本提供预测结果的方式与参数。

Return to the method and settings supplying predictions for the samples.

**入口状态与点击交互 / Availability and activation**

仅已到达的步骤可回看。保留当前任务资料，改变预测源后必须重新核对字段路径及下游预检。

Only a reached stage is revisitable. Preserve task details, but recheck field paths and downstream preflight after changing prediction source.

**关联需求 / Related requirements**

- MIN-PREDICT-01 · 生成预测或复用已有预测 / Generate predictions or reuse existing outputs [触发目标 / Opens]：预测来源步骤必须确定复用结果还是生成预测。 / This step establishes whether to reuse or generate predictions.

### MIN-STAGE-03 · 回看发现难例的评价依据 / Revisit the mining evaluation criteria

入口动作 / Entry action

**功能说明 / Purpose**

回到定义差异、评分或不确定性条件的步骤，核对难例候选如何产生。

Revisit discrepancy, grading or uncertainty criteria that determine how hard-case candidates are found.

**入口状态与点击交互 / Availability and activation**

只允许回到已到达的评价步骤；修改规则后不得继续沿用旧试跑结论。

Allow navigation to a reached criteria stage only; changed rules invalidate earlier trial conclusions.

**关联需求 / Related requirements**

- MIN-METHOD-01 · 选定难例评价方式 / Select the criterion for mining candidates [触发目标 / Opens]：进入后可核对本次任务采用的评价方式。 / The criteria stage identifies the selected evaluation method.

### MIN-STAGE-04 · 查看任务检查与试运行步骤 / Inspect preflight and trial stage

入口动作 / Entry action

**功能说明 / Purpose**

在最终提交前集中核对可执行和被排除的样本，并决定是否先试跑。

Review executable and excluded samples together and decide whether to trial before submission.

**入口状态与点击交互 / Availability and activation**

尚未到达检查步骤时不可从步骤条跳过先决配置；进入后仍须实际检查和确认。

Do not let the step bar bypass prerequisites. Entering the final stage is not equivalent to running checks or acknowledgement.

**关联需求 / Related requirements**

- MIN-CHECK-10 · 重新检查完整任务配置 / Recheck the complete mining configuration [触发目标 / Opens]：进入预检页面后仍需执行任务配置检查。 / The configuration must be checked after entering preflight.

### MIN-PREDICT-01 · 生成预测或复用已有预测 / Generate predictions or reuse existing outputs

表单配置 / Form field

**配置项说明 / Configuration**

决定是否消耗模型调用，或直接以已有输出作为难例评价材料。

Decide whether to incur inference work or use existing predictions as the material for mining.

**输入校验与联动规则 / Validation and dependencies**

复用时选择兼容的运行或字段；生成时指定适配任务的模型。切换方式清空不再适用的路径并重做预检。

Choose a compatible run or field for reuse, or a task-compatible model for generation. Switching clears stale paths and invalidates preflight.

**写入字段定义 / Stored field**

固定预测来源方式与相应引用，计算阶段按模式读取既有结果或生成结果。

Pin the prediction mode and its applicable reference, then read existing outputs or generate predictions accordingly.

**关联需求 / Related requirements**

- MIN-CHECK-05 · 预检所用的实际预测来源 / Prediction source actually checked [口径联动 / Related behavior]：检查摘要应反映最终采用的预测来源。 / Preflight shows the prediction source actually in use.

### MIN-PREDICT-02 · 选择已有预测运行或字段 / Choose a pre-existing prediction run or field

表单配置 / Form field

**配置项说明 / Configuration**

为已有结果指定明确来源，确保评价使用相同输入、范围与兼容输出。

Identify a concrete output source with compatible inputs, scope and prediction shape.

**输入校验与联动规则 / Validation and dependencies**

区分运行产物与数据字段；缺失或失败结果在预检中单列，不用空预测或零分替代。

Distinguish run output from a dataset field. Count missing or failed results separately in preflight rather than substituting an empty prediction or zero score.

**写入字段定义 / Stored field**

在配置中保存来源种类及运行标识或字段名；来源为带模型信息的字段时保留其模型溯源。

Store the source kind and run identity or field key. Preserve available model provenance when a prediction field carries it.

**关联需求 / Related requirements**

- MIN-PREDICT-01 · 生成预测或复用已有预测 / Generate predictions or reuse existing outputs [上游数据 / Data source]：只在复用已有预测时需要选择该来源。 / Selecting an existing source applies only when reusing predictions.

### MIN-BATCH-01 · 每批处理样本数 / Samples per processing batch

表单配置 / Form field

**配置项说明 / Configuration**

控制挖掘时一次交给处理器的样本量，不改变任务固定的总范围。

Limit the number of samples passed to the processor per batch without changing the frozen population.

**输入校验与联动规则 / Validation and dependencies**

接受一至一百二十八的整数；拒绝零、负数、小数与超限值。末批可少于配置数。

Accept integers from one through 128. Reject zero, negative, fractional or oversized values. The last batch can be shorter.

**写入字段定义 / Stored field**

保存任务批大小；批次切分不能产生重复计数或漏掉可执行记录。

Store the batch size on the task. Partitioning must neither duplicate nor omit eligible records.

**关联需求 / Related requirements**

- MIN-CHECK-10 · 重新检查完整任务配置 / Recheck the complete mining configuration [口径联动 / Related behavior]：正式确认前应校验批大小合法。 / Preflight validates the allowed batch-size range.

### MIN-TRIALSIZE-01 · 限制试运行样本数 / Limit the size of a mining trial

表单配置 / Form field

**配置项说明 / Configuration**

用小规模验证预测和评价链路，避免将试跑误作全量运行。

Test prediction and scoring on a small population without confusing a trial with the full run.

**输入校验与联动规则 / Validation and dependencies**

配置一至五十的整数，从可执行名单前部取样，不足时只取实际可用数。

Accept an integer from one through fifty. Use the first eligible samples and stop at the available count.

**写入字段定义 / Stored field**

保存试跑上限；试跑记录的实际输入数必须与正式任务范围区分。

Store the trial limit separately from the full task scope and record how many samples actually ran.

**关联需求 / Related requirements**

- MIN-CHECK-12 · 在可执行样本上少量试跑 / Trial a small eligible sample set [上游数据 / Data source]：试跑使用此上限截取合格输入。 / The trial takes eligible inputs up to this limit.

### MIN-METHOD-01 · 选定难例评价方式 / Select the criterion for mining candidates

表单配置 / Form field

**配置项说明 / Configuration**

说明候选来自与参考的差异、评分规则、预测不确定性还是独立预测之间的分歧。

Specify whether candidates come from reference differences, rubric scores, uncertainty or disagreement between predictions.

**输入校验与联动规则 / Validation and dependencies**

按任务类型提供可用方式。无真值路径不强制参考；双源分歧须独立来源，不能继续使用上一种方式的参考确认。

Offer methods compatible with the task type. Reference-free paths do not require truth; disagreement requires independent sources and cannot reuse prior reference acknowledgement.

**写入字段定义 / Stored field**

保存评价方法与适用参数，清除旧检查、试跑和不兼容的来源配置。

Store the method and applicable parameters while invalidating stale checks, trials and incompatible source settings.

**关联需求 / Related requirements**

- MIN-SUMMARY-06 · 本次评价方式摘要 / Current evaluation method summary [口径联动 / Related behavior]：右侧摘要应复述实际采用的方法。 / The configuration summary must show the selected criterion.

### MIN-JUDGE-01 · 指定评分模型与版本 / Select the grading model version

表单配置 / Form field

**配置项说明 / Configuration**

在按规则评分时固定负责评价输出的模型，把它与生成待评预测的模型区分。

For rubric-based scoring, pin the evaluator independently of the model producing the prediction.

**输入校验与联动规则 / Validation and dependencies**

只在评分规则路径选择。改变评分模型后要求重新检查并试跑，不能沿用旧分数作为新结果。

Select only on the rubric path. Invalidate prior checks and trial results when the judge changes; old grades are not new results.

**写入字段定义 / Stored field**

将评分模型版本与规则文本一并保存在任务配置中，以便解释候选形成原因。

Retain the grading model version and rubric text together as evidence of how candidates were produced.

**关联需求 / Related requirements**

- MIN-RUBRIC-01 · 编写挖掘任务的分档评分规则 / Write a graded rubric for mining [口径联动 / Related behavior]：相同评分模型在不同规则下所得分数不能混为同一口径。 / Results from one judge under different rubrics are not interchangeable.

### MIN-RUBRIC-01 · 编写挖掘任务的分档评分规则 / Write a graded rubric for mining

表单配置 / Form field

**配置项说明 / Configuration**

说明评价者应该奖励或扣分的行为及分档依据，使低分候选能够人工复核。

Describe behaviors to reward or penalize and the score bands that make low-scoring candidates reviewable.

**输入校验与联动规则 / Validation and dependencies**

按规则评分时必填，去除首尾空白后至少三十字符；应写清各档差别。改动后使之前的预检和试跑失效。

Require at least thirty trimmed characters for rubric scoring and distinguish grade bands. A change invalidates previous checks and trials.

**写入字段定义 / Stored field**

任务固定保存本次规则原文和评分模型版本，不用后来修改的规则解释历史结果。

Freeze the rubric text and judge version with the run; do not reinterpret historical scores using a later rubric.

**关联需求 / Related requirements**

- MIN-JUDGE-01 · 指定评分模型与版本 / Select the grading model version [上游数据 / Data source]：评分模型需要读取此规则才能按业务标准判分。 / The judge needs this rubric to apply the intended business criteria.

### MIN-REFERENCE-01 · 指定评价参考字段 / Select a field as the evaluation reference

表单配置 / Form field

**配置项说明 / Configuration**

明确用于对照的参考答案或标注来自哪一列，不能把未验证的预测列默认当成真值。

Identify the reference answer or annotation field rather than treating an unverified prediction as ground truth.

**输入校验与联动规则 / Validation and dependencies**

需要参考的评价必须选择兼容字段；按评分规则时可省略。更换字段后清除旧路径和已核对标记。

Require a compatible reference for reference-based evaluation, but allow omission for rubric scoring. Clear the previous path and verification flag when changing fields.

**写入字段定义 / Stored field**

保存参考字段键及适用的结构化路径到任务配置；无法取得参考的样本按缺失策略处理。

Store the reference field key and any structured path on the task. Handle unavailable reference values using the configured missing-data policy.

**关联需求 / Related requirements**

- MIN-CHECK-06 · 选择不可评价样本的处理策略 / Choose how to handle unevaluable samples [口径联动 / Related behavior]：参考缺失的样本须按预检中已选择的策略处理。 / Missing references must follow the policy selected during preflight.

### MIN-BAND-01 · 限定半难候选的分数区间 / Restrict candidates to a semi-hard score band

筛选与视图 / Filter or view

**功能说明 / Purpose**

优先查看有辨别价值的中间难度样本，而不是把最高风险或损坏的输入默认当作最佳候选。

Prioritize informative intermediate-difficulty samples instead of automatically choosing extreme or corrupted inputs.

**选项规则与联动交互 / Options and behavior**

启用后可设包含端点的上下界，留空表示该端不限；可单独排除极端尾部。无分值样本保留在原始结果，不计入区间命中。

Enable inclusive optional lower and upper bounds, with a separate extreme-tail exclusion. Unscored records remain in the original results and do not count as band hits.

**关联需求 / Related requirements**

- MIN-CHECK-12 · 在可执行样本上少量试跑 / Trial a small eligible sample set [口径联动 / Related behavior]：先试跑可核对评分范围是否产生合适的复核候选。 / A trial helps check whether the band yields suitable review candidates.

### BRW-NUMBER-01 · 数据浏览中的样本编号 / Sample number in the browse table

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

为样本提供便于沟通和逐行核对的数字编号，同时保留稳定的数据标识用于追溯。

Provide a human-readable number for discussing and reviewing samples while retaining a stable identity for traceability.

**展示格式与交互表现 / Display and behavior**

表头区分编号、排序和字段筛选；数据行以补零编号展示，当前行在第几页不改变编号。

Distinguish the number heading from its sort and filter actions. Pad row numbers for display without renumbering when the page changes.

**数据来源与计算口径 / Source and calculation**

取自样本登记的数值编号，不用可见行序号替代；定位、加入选择和写回仍按样本身份执行。

Read the recorded sample number, not its current row index. Navigation, selection and writes address the stable sample identity.

**关联需求 / Related requirements**

- BRW-ROW-01 · 通过样本编号打开详情 / Open a sample by number [触发目标 / Opens]：点击编号时以同一行的稳定标识定位样本详情。 / Opening a number resolves details using the identity of that row.

### BRW-DERIVED-01 · 整体显示或隐藏派生列 / Show or hide derived columns as a group

筛选与视图 / Filter or view

**功能说明 / Purpose**

临时隐藏模型和分析生成的列以专注于原始数据，或恢复显示这些结果。

Hide model and analysis outputs to focus on source data, or restore the derived columns for review.

**选项规则与联动交互 / Options and behavior**

显示当前字段清单中的派生列数，为零时禁用。全部隐藏时再次点击恢复派生列，原始列显隐不变。

Show the number of derived definitions and disable when zero. If all are hidden, activate to restore derived columns without changing original-column visibility.

**关联需求 / Related requirements**

- BRW-COLUMN-01 · 切换单个字段列的可见性 / Show or hide one field column [口径联动 / Related behavior]：组开关与逐列开关共享当前显示偏好。 / The group toggle and individual column controls share the same visibility preferences.

### BRW-DERIVED-02 · 查看派生字段及其来源 / Inspect derived fields and their origins

入口动作 / Entry action

**功能说明 / Purpose**

当样本表出现计算结果时，查看对应字段的定义、来源运行与可用版本。

Inspect the definition, producing run and available versions of a computed result shown in the sample table.

**入口状态与点击交互 / Availability and activation**

进入派生字段管理；若从显示设置进入则先关闭浮层。仅打开不会执行模型或删除任何版本的结果。

Open derived-field management, dismissing display settings when entering from its popover. Opening it neither runs a model nor deletes any result version.

**关联需求 / Related requirements**

- BRW-DERIVED-01 · 整体显示或隐藏派生列 / Show or hide derived columns as a group [口径联动 / Related behavior]：隐藏的派生列仍可在字段管理中追溯。 / A hidden derived column remains available for provenance review.

### BRW-RUNS-01 · 从数据浏览进入预标注记录 / Inspect prelabel history from Browse

入口动作 / Entry action

**功能说明 / Purpose**

从样本浏览追查某批预标注由哪次运行产生。

Trace a set of prelabel outputs from sample browsing to its producing run.

**入口状态与点击交互 / Availability and activation**

转到当前数据集的预标注记录，保留版本、子集和划分上下文；此入口不创建新运行。

Open prelabel history for the active dataset, version, subset and split without creating a new run.

**关联需求 / Related requirements**

- RUN-PRE-02 · 预标注记录与创建时间 / Pre-label record and creation time [触发目标 / Opens]：记录提供运行标识和创建时间以定位正确批次。 / Run identity and creation time distinguish the intended batch.

### BRW-READAPI-01 · 查看当前范围的程序化读取方法 / Inspect programmatic access to the current scope

入口动作 / Entry action

**功能说明 / Purpose**

让研发人员从当前浏览范围获取对应版本、子集与划分的读取参数。

Give developers version, subset and split parameters for reading the data they are currently inspecting.

**入口状态与点击交互 / Availability and activation**

打开读取说明，区分已发布版本与需显式允许的草稿。示例只包含凭据占位符，打开不创建导出文件。

Open read instructions distinguishing a released version from an explicitly allowed draft. Show a credential placeholder and create no export file.

**关联需求 / Related requirements**

- OVW-VER-01 · 切换数据集版本 / Switch dataset version [上游数据 / Data source]：读取参数必须指向用户选中的版本。 / Read parameters must reference the version selected by the user.

### BRW-MICRO-01 · 显示或隐藏表头分布微图 / Toggle header distribution charts

筛选与视图 / Filter or view

**功能说明 / Purpose**

在数据密集的表格中决定是否为每列展示分布概览。

Choose whether distribution charts occupy space inside the field headers of a dense table.

**选项规则与联动交互 / Options and behavior**

关闭仅收起图形与分布摘要；保留列、排序和已有筛选。重新开启按当前范围显示分布，不重新写入样本。

Hiding collapses charts and their summaries only. Preserve columns, sort and filters. Restoring shows distributions for the current scope without writing data.

**关联需求 / Related requirements**

- BRW-DIST-01 · 数值列值域 / Numeric range [口径联动 / Related behavior]：微图打开时数值列会展示当前范围的值域。 / Numeric range summaries are visible when header charts are enabled.

### BRW-PARSE-01 · 准备解析文档字段 / Prepare parsing for a document field

入口动作 / Entry action

**功能说明 / Purpose**

从某个文档列发起版面解析配置，以得到对应文档的页面结构和可检索文本。

Start layout-parsing configuration for a particular document column to obtain page structure and searchable text.

**入口状态与点击交互 / Availability and activation**

仅在支持解析的可写草稿展示；携带当前列名打开配置，打开并不等于已创建任务或已有解析结果。

Show in a writable draft with parsing available. Pass the selected column to configuration; opening does not create a job or imply results exist.

**关联需求 / Related requirements**

- BRW-ATTACH-02 · 客服说明文档 / Support reference manual [上游数据 / Data source]：解析输入来自选择的文档字段原件。 / Parsing uses the source document in the selected field.

### BRW-RANDOM-01 · 选择按数量或比例抽样 / Choose count or percentage sampling

筛选与视图 / Filter or view

**功能说明 / Purpose**

决定是在本次查询中取固定条数，还是按结果规模保持相同比例。

Choose between a fixed number of records and a fraction that scales with the query results.

**选项规则与联动交互 / Options and behavior**

切换为比例时预填百分之十；切回数量时预填二十条或全部候选中的较小值，尚不变更选择名单。

Switching to percentage starts at ten percent. Switching to count starts at the lesser of twenty and the candidate count, without changing the selection.

**关联需求 / Related requirements**

- BRW-RANDOM-02 · 填写抽样数量或百分比 / Enter the sample count or percentage [口径联动 / Related behavior]：抽样数值的单位由所选抽样方式决定。 / The mode determines how the sampling value is interpreted.

### BRW-RANDOM-02 · 填写抽样数量或百分比 / Enter the sample count or percentage

表单配置 / Form field

**配置项说明 / Configuration**

指定本次从完整命中名单中实际抽取多少条。

Specify how many rows to draw from the complete query result.

**输入校验与联动规则 / Validation and dependencies**

条数须为正整数且不大于候选数；比例最多两位小数且不超过百分之百，换算后向下取整，结果为零时不可提交。

Require a positive integer no larger than the candidate count, or a percentage with at most two decimals up to 100. Round the converted count down and reject a zero-sized draw.

**写入字段定义 / Stored field**

作为本次临时抽样的参数，仅在确认后将抽中的样本标识写入选择名单。

Use the value for this draw only. Selected sample identities change only after confirmation.

**关联需求 / Related requirements**

- BRW-RANDOM-03 · 执行不放回随机抽样 / Draw a random sample without replacement [上游数据 / Data source]：执行抽样时按经过校验的实际条数取样。 / Execution draws exactly the validated count.

### BRW-RANDOM-03 · 执行不放回随机抽样 / Draw a random sample without replacement

入口动作 / Entry action

**功能说明 / Purpose**

在全部查询命中中产生临时复核名单，避免只抽取当前页或重复选中同一条。

Produce a temporary review selection from all query matches without limiting the draw to the current page or selecting a row twice.

**入口状态与点击交互 / Availability and activation**

随机打散候选标识并取要求的数量，替换原选择并记录前后名单供撤销；不移动样本、不更改所属划分。

Shuffle candidate identities, take the requested count and replace the selection. Retain before and after lists for undo, leaving membership and splits unchanged.

**关联需求 / Related requirements**

- BRW-RANDOM-02 · 填写抽样数量或百分比 / Enter the sample count or percentage [上游数据 / Data source]：结果数量必须等于抽样数值换算后的条数。 / The size of the result must match the converted sample count.

### BRW-AUDIO-11 · 核对上一条录音 / Review the preceding recording

入口动作 / Entry action

**功能说明 / Purpose**

在同一查询范围内继续回听前一条录音及其对应参考和预测转写。

Inspect the preceding recording and its reference and predicted transcripts within the same result set.

**入口状态与点击交互 / Availability and activation**

按列表顺序向前移动，不循环。到第一条停止；切换时停止旧录音并载入新录音的波形、说话人和台词。

Move backwards in list order without wrapping. Stop at the first item; switching stops the previous audio and loads the new waveform, speakers and lines.

**关联需求 / Related requirements**

- BRW-AUDIO-01 · 播放与暂停录音 / Play or pause a recording [口径联动 / Related behavior]：切换后的播放控件必须播放新录音的音频。 / After switching, play must use the new recording.

### BRW-AUDIO-12 · 继续核对下一条录音 / Review the following recording

入口动作 / Entry action

**功能说明 / Purpose**

连续核对本批录音，不必退出工作台重新找下一条样本。

Continue through a batch of recordings without closing the workbench to locate the next sample.

**入口状态与点击交互 / Availability and activation**

向后打开相邻录音，末条保持原位，不循环至第一条。新录音从自己的起点开始，不沿用上条的播放时间。

Open the adjacent later recording and stay on the last item rather than wrapping. Use the new audio’s own starting position instead of the prior playback time.

**关联需求 / Related requirements**

- BRW-AUDIO-11 · 核对上一条录音 / Review the preceding recording [口径联动 / Related behavior]：前后导航使用同一有序查询结果。 / Both recording navigation actions use the same ordered result list.

### CAN-HISTORY-01 · 展开画布配置及投影历史 / Inspect canvas configuration and projection history

入口动作 / Entry action

**功能说明 / Purpose**

核对当前点位是由哪些输入、向量与投影配置产生的，避免比较不同投影时误读位置变化。

Identify the inputs, embeddings and projection configuration behind the displayed points before comparing positions across projections.

**入口状态与点击交互 / Availability and activation**

展开当前结果的配置摘要；存在历史结果时可进一步切换。仅展开不重新生成向量、不改变圈选。

Expand the current result’s configuration summary. Allow inspecting prior results when available. Expansion alone neither regenerates vectors nor changes the selection.

**关联需求 / Related requirements**

- CAN-BUILD-01 · 构建或刷新二维语义画布 / Build or refresh a semantic projection [上游数据 / Data source]：历史记录的依据来自实际完成的画布构建。 / History is supplied by completed canvas builds.

### MIN-START-01 · 从任务列表新建难例挖掘 / Start hard-case mining from the task list

入口动作 / Entry action

**功能说明 / Purpose**

为当前数据集准备新的挖掘任务，区分已有样本预测与需要交互环境的运行。

Prepare a mining task for the current dataset, distinguishing existing predictions from work that needs an interactive environment.

**入口状态与点击交互 / Availability and activation**

要求运行权限。已有环境绑定或交互运行时先选择任务路径，否则进入样本配置第一步；点击不产生正式运行。

Require run permission. If an environment binding or interaction history exists, offer the applicable path first; otherwise open sample configuration at step one without submitting a run.

**关联需求 / Related requirements**

- MIN-CFG-02 · 挖掘数据范围 / Mining input scope [触发目标 / Opens]：创建向导需要先确定要挖掘的样本范围。 / Configuration first needs a sample scope for mining.

### MIN-POOL-01 · 展开本子集已确认难例 / Inspect confirmed hard cases in this subset

入口动作 / Entry action

**功能说明 / Purpose**

查看人工已确认而仍适合复用的难例，区分候选、送修与最终保留。

Inspect human-confirmed cases eligible for reuse, distinguishing them from candidates, repairs and exclusions.

**入口状态与点击交互 / Availability and activation**

按当前子集展开或收起，按样本标识去重；送修中的样本暂停用于复用，原任务的复核历史保留。

Expand or collapse the subset list and deduplicate by sample identity. Hold items sent for correction out of reuse while preserving review history in the originating task.

**关联需求 / Related requirements**

- MIN-LIST-03 · 打开某次挖掘任务的结果 / Open results for one mining run [上游数据 / Data source]：难例的确认决定可回到来源任务核对。 / The originating task supplies the case’s confirmation decision.

### MIN-FAIL-01 · 继续复核部分完成任务的失败项 / Resume review of a partially completed task

入口动作 / Entry action

**功能说明 / Purpose**

从任务列表直接查看上次有失败结果的那次挖掘，不把评分失败误作模型难例。

Open the mining run that had processing failures without treating failed scoring as a confirmed model hard case.

**入口状态与点击交互 / Availability and activation**

携带部分完成任务的标识并预选失败结果。打开不自动重试，不改变已成功样本的预测或复核决定。

Carry the partially completed task ID and preselect failed results. Opening does not retry or change successful predictions and human decisions.

**关联需求 / Related requirements**

- MIN-LIST-07 · 难例任务执行状态 / Mining run execution state [上游数据 / Data source]：只有任务执行状态表明部分完成时才提供该复核入口。 / The shortcut is available for a run whose status indicates partial completion.

### OVW-INHERIT-01 · 新草稿的版本名称 / Display name of a new draft

表单配置 / Form field

**配置项说明 / Configuration**

为下一版准备便于团队识别的名字，同时保留独立的系统版本号。

Give the upcoming draft a recognizable name independently of its assigned version number.

**输入校验与联动规则 / Validation and dependencies**

名称选填，最多六十四字符。已有草稿时显示继续入口，不能用新名字另建并行草稿。

Allow an optional name of up to 64 characters. When a draft exists, resume it rather than using a new name to create a parallel draft.

**写入字段定义 / Stored field**

创建成功时在新版本的资料记录中存放去除首尾空白的名称，不改来源版本。

On successful creation store the trimmed name in the new version’s metadata without renaming the source release.

**关联需求 / Related requirements**

- OVW-DRAFT-01 · 创建或继续版本草稿 / Start or resume a version draft [触发目标 / Opens]：从创建草稿入口填写新版本的显示名称。 / The draft entry collects the new version’s display name.

### OVW-INHERIT-02 · 选择继承成员或建立空草稿 / Inherit members or start an empty draft

表单配置 / Form field

**配置项说明 / Configuration**

决定新草稿沿用发布版本的数据还是从无成员的状态开始。

Choose whether the new draft begins with released members or without any data.

**输入校验与联动规则 / Validation and dependencies**

继承时展示来源版本和子集预览；空草稿不携带样本，留出初始子集供后续导入。

For inheritance show a source release and subset preview. Empty mode starts without members and keeps an initial subset for subsequent import.

**写入字段定义 / Stored field**

用本次模式决定新草稿的初始成员清单；不删除原发布版成员或底层文件。

Use the selected mode to build the new draft manifest without deleting source membership or files.

**关联需求 / Related requirements**

- OVW-INHERIT-03 · 选择草稿继承的发布版本 / Select the release to inherit [口径联动 / Related behavior]：仅继承模式需要指定哪一个已发布版本作为来源。 / Only inheritance requires selecting a source release.

### OVW-INHERIT-03 · 选择草稿继承的发布版本 / Select the release to inherit

表单配置 / Form field

**配置项说明 / Configuration**

明确哪个已固定版本是草稿的起点，不把其他草稿中的后续改动带入。

Identify the immutable starting point of the draft without incorporating later edits from another working version.

**输入校验与联动规则 / Validation and dependencies**

只列本数据集已发布版本。切换后按新来源刷新子集、成员数和规则，并清除上一个来源的勾选覆盖。

List releases of this dataset only. A source change reloads subsets, member counts and rules and clears overrides from the previous source.

**写入字段定义 / Stored field**

创建时按源版本标识取其成员和子集快照；预览和提交须使用同一来源。

Resolve membership and subset snapshots by the selected release ID, using the same source for both preview and creation.

**关联需求 / Related requirements**

- OVW-INHERIT-05 · 勾选要继承的子集 / Select subsets to inherit [上游数据 / Data source]：可勾选的子集只能来自所选发布版本。 / Eligible subsets must belong to the selected release.

### OVW-INHERIT-05 · 勾选要继承的子集 / Select subsets to inherit

表单配置 / Form field

**配置项说明 / Configuration**

限定哪些已发布子集进入新草稿，不需要先把整个版本复制后再删除。

Limit which released subsets enter the new draft without first copying an entire version and deleting unwanted groups.

**输入校验与联动规则 / Validation and dependencies**

初始包含来源中的子集，逐个取消时只排除该子集及其成员。至少保留一个子集，若要空名单则改用空草稿模式。

Initially include source subsets. Deselecting one excludes its members only. Require a subset for inheritance; use empty mode for a fresh dataset manifest.

**写入字段定义 / Stored field**

用所选来源的子集标识过滤新草稿的子集和成员清单，不能按显示名称跨版本匹配。

Filter both new subset and member manifests by source subset ID rather than matching display names across versions.

**关联需求 / Related requirements**

- OVW-INHERIT-07 · 可继承的子集成员数 / Members eligible for inheritance by subset [口径联动 / Related behavior]：勾选范围决定预览中的哪些成员数会进入新草稿。 / Selection determines which previewed member counts contribute to the draft.

### OVW-INHERIT-06 · 继承来源的字段规则 / Schema inherited from each source subset

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确认新草稿会承接哪一份字段约束，便于判断后续增量导入能否对齐。

Identify the field contract carried into the draft before preparing incremental imports.

**展示格式与交互表现 / Display and behavior**

逐子集显示已确认规则标识；没有规则时标为待确认，不用相邻子集的规则代替。

Show each confirmed schema identifier or indicate pending confirmation. Never substitute a neighboring subset’s schema.

**数据来源与计算口径 / Source and calculation**

读取所选发布快照该子集的规则引用，与正在编辑的数据集当前规则分离。

Read the source subset’s schema reference from the selected release snapshot independently of current working definitions.

**关联需求 / Related requirements**

- OVW-INHERIT-03 · 选择草稿继承的发布版本 / Select the release to inherit [上游数据 / Data source]：来源版本的变更必须同步更新字段规则预览。 / Changing source release updates the schema preview.

### OVW-INHERIT-07 · 可继承的子集成员数 / Members eligible for inheritance by subset

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在创建草稿前核对每个来源子集实际会贡献多少样本。

Check how many samples each source subset contributes before creating a draft.

**展示格式与交互表现 / Display and behavior**

按子集显示整数，允许零；不以当前浏览筛选或当前页大小改变计数。

Show integer counts, including zero, independently of current browse filters and page size.

**数据来源与计算口径 / Source and calculation**

在所选发布快照内按子集统计有效的样本成员，和最终继承使用同一份清单。

Count live members by subset in the selected release snapshot using the same manifest that creation will inherit.

**关联需求 / Related requirements**

- OVW-INHERIT-05 · 勾选要继承的子集 / Select subsets to inherit [口径联动 / Related behavior]：只有被选中的子集成员进入新草稿。 / Only members of selected subsets enter the new draft.

### OVW-INHERIT-08 · 继承时保留的样本关系 / Sample relationships retained on inheritance

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让用户理解继承保留样本身份与划分，而非复制每份源文件。

Explain that inheritance retains sample identities and splits without duplicating every source file.

**展示格式与交互表现 / Display and behavior**

逐来源显示将保留的关系；后续编辑只影响草稿，不能反向改写既有发布清单。

Show retained relationships per source. Later edits affect the draft without mutating the released manifest.

**数据来源与计算口径 / Source and calculation**

根据来源成员的样本、子集与划分标识建立草稿关系，已有文件继续按原引用读取。

Construct draft relationships from source sample, subset and split IDs and continue to reference the existing files.

**关联需求 / Related requirements**

- OVW-INHERIT-03 · 选择草稿继承的发布版本 / Select the release to inherit [上游数据 / Data source]：所保留的关系以指定发布版本的冻结清单为准。 / Retained relationships come from the specified release’s frozen manifest.

### OVW-META-01 · 修改数据集名称 / Rename a dataset

表单配置 / Form field

**配置项说明 / Configuration**

给目录和数据集页头设置可识别的业务名称，已有链接继续按原数据集标识定位。

Set a recognizable name for the catalog and dataset header. Existing links continue resolving by dataset identifier.

**输入校验与联动规则 / Validation and dependencies**

去掉首尾空白后应有四至二十个字符；不合格时保留输入，让管理者修正后再次保存。

Require four to twenty characters after trimming. Keep an invalid edit visible so the manager can correct it and save again.

**写入字段定义 / Stored field**

只写当前数据集的显示名称；已发布数据卡仍展示发布时封存的标题。

Write the display name on the dataset. Previously published cards retain their captured titles.

**关联需求 / Related requirements**

- OVW-TAB-01 · 查看版本概览 / Open the version overview [口径联动 / Related behavior]：概览页头需同步展示修改后的当前名称。 / The overview header must reflect the current dataset name.

### OVW-META-02 · 编写数据集说明 / Describe a dataset

表单配置 / Form field

**配置项说明 / Configuration**

让维护者记录素材来源、适用任务和使用限制，方便读者判断数据是否适合自己的场景。

Let maintainers explain provenance, intended tasks and restrictions so readers can judge suitability.

**输入校验与联动规则 / Validation and dependencies**

接受最多一万个字符的 Markdown，保留换行；展示时须屏蔽可执行内容。清空说明不删除任何样本。

Accept up to ten thousand Markdown characters and preserve line breaks. Strip executable content on display; clearing the description removes no samples.

**写入字段定义 / Stored field**

保存到数据集说明，与版本变更说明分别维护；更新外层资料不回写历史发布快照。

Store the dataset description separately from version notes. Editing current metadata must not rewrite prior releases.

**关联需求 / Related requirements**

- OVW-NOTE-02 · 填写本版本说明 / Write version notes [口径联动 / Related behavior]：针对单版的差异和注意事项应写入该版说明。 / Changes specific to a release belong in its version notes.

### OVW-META-03 · 登记数据内容的语言 / Declare content languages

表单配置 / Form field

**配置项说明 / Configuration**

标明语料、对话或转写中使用的语言，便于使用者判断语言覆盖范围。

Identify languages used in text, conversations or transcripts so consumers can assess language coverage.

**输入校验与联动规则 / Validation and dependencies**

接受逗号分隔的语言标签，按 BCP 47 规范化；含非法标签或超过十项时指出问题并阻止保存。

Accept comma-separated tags and canonicalize them under BCP 47. Block saving invalid tags or more than ten languages.

**写入字段定义 / Stored field**

保存规范化后的语言清单；空清单表示未声明，不推断为界面语言。

Persist the canonical language list. An empty list means undeclared and must not inherit the interface language.

**关联需求 / Related requirements**

- OVW-META-02 · 编写数据集说明 / Describe a dataset [口径联动 / Related behavior]：使用说明可进一步交代同一语料内各语言的来源。 / The dataset description can explain the provenance of each language.

### OVW-META-04 · 登记适用任务类别 / Declare intended tasks

表单配置 / Form field

**配置项说明 / Configuration**

描述数据集可以支持的任务，例如目标检测或语音转写，供目录读者判断用途。

Describe tasks the dataset can support, such as object detection or transcription, for people browsing the catalog.

**输入校验与联动规则 / Validation and dependencies**

逗号拆分并去除首尾空白；最多五项，每项不超过三十二个字符。同一类别重复时要求修正。

Split at commas and trim. Allow up to five distinct entries of at most thirty-two characters; reject duplicates.

**写入字段定义 / Stored field**

按输入顺序保存类别名称；声明适用任务不创建处理作业，也不变更样本标注。

Persist task names in the supplied order. Declaring a task does not launch processing or change annotations.

**关联需求 / Related requirements**

- OVW-META-02 · 编写数据集说明 / Describe a dataset [口径联动 / Related behavior]：类别补充了说明中的预期用途，读者可用两者判断适配性。 / Readers can compare the declared tasks with the intended uses in the description.

### OVW-META-05 · 维护人工模态标签 / Maintain curator-assigned modalities

表单配置 / Form field

**配置项说明 / Configuration**

补充管理者知道的内容模态，让读者能发现同时包含多种素材的数据。

Let curators declare modalities they know are present so readers can discover mixed-media datasets.

**输入校验与联动规则 / Validation and dependencies**

可分别勾选或取消文本、图像、音频等标签；取消最后一项只清空人工声明，不覆盖字段推断结果。

Allow independent toggles for text, image, audio and other supported modalities. Clearing the final choice removes only the manual declaration.

**写入字段定义 / Stored field**

以模态集合写入当前资料，和根据已确认字段识别的模态分开存储。

Persist a set of curator-assigned modalities separately from those inferred from confirmed fields.

**关联需求 / Related requirements**

- OVW-META-04 · 登记适用任务类别 / Declare intended tasks [口径联动 / Related behavior]：模态描述数据形态，任务类别说明这些素材准备解决的问题。 / Modalities describe the materials; task categories explain what the materials are intended to solve.

### OVW-META-06 · 指定并锁定数据许可证 / Assign and lock the data license

表单配置 / Form field

**配置项说明 / Configuration**

声明使用与再分发数据时适用的许可，为管理员决定是否公开提供依据。

Declare terms for use and redistribution so administrators can assess whether public access is permissible.

**输入校验与联动规则 / Validation and dependencies**

发布前可改选；首次携带许可证发布即锁定。已有发布版本但尚未指定时只允许补充一次，新建草稿不解锁。

Allow changes before publication. Lock the first license attached to a release, or the first later assignment if releases exist without one. A new draft does not unlock it.

**写入字段定义 / Stored field**

保存许可标识与锁定状态；服务端核对当前发布历史和已有锁，拒绝过时客户端覆盖已锁定许可。

Store the license identifier and lock state. Check publication history and the existing lock before accepting edits from a stale client.

**关联需求 / Related requirements**

- OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions [权限约束 / Access policy]：开放对外访问前必须确认许可证和来源授权。 / Enabling public access requires license and source authorization checks.

### OVW-NOTE-01 · 设置版本显示名称 / Set a version display name

表单配置 / Form field

**配置项说明 / Configuration**

给已编号的版本补充简短名称，让交付双方能够辨认验收批次。

Give a numbered version a short name that delivery and acceptance teams can recognize.

**输入校验与联动规则 / Validation and dependencies**

选填，最多六十四个字符；清空后仍显示系统版本号，改名不改变外部链接。

Allow an empty name or up to sixty-four characters. Keep the system version number when cleared and preserve external links.

**写入字段定义 / Stored field**

按数据集和版本共同定位名称，去掉首尾空白；不修改任何成员的样本身份。

Address the name by dataset and version, trimming its boundaries without changing sample membership or identity.

**关联需求 / Related requirements**

- OVW-VER-01 · 切换数据集版本 / Switch dataset version [口径联动 / Related behavior]：同一数据集可有多个版本，选择器用稳定版本号定位。 / Use the stable version number to select among versions of the same dataset.

### OVW-NOTE-02 · 填写本版本说明 / Write version notes

表单配置 / Form field

**配置项说明 / Configuration**

记录该版本的交付范围、修订缘由或已知限制，帮助后续使用者解释结果差异。

Record release scope, reasons for revision or known limitations to explain differences in downstream results.

**输入校验与联动规则 / Validation and dependencies**

选填，允许多行，最多两千字符；保存前复核版本与管理权限，失败时保留未保存的说明。

Allow empty or multiline notes up to two thousand characters. Recheck the version and management permission on save; retain edits after a failure.

**写入字段定义 / Stored field**

说明与显示名称同属版本资料，成功变更记录更新时间，不重算统计或解封已发布成员。

Store notes with the version display metadata and update the modification time only on change. Preserve frozen membership and statistics.

**关联需求 / Related requirements**

- OVW-NOTE-01 · 设置版本显示名称 / Set a version display name [口径联动 / Related behavior]：名称和说明必须保存到打开弹窗时指定的同一版本。 / Save both the title and notes against the version originally opened.

### OVW-EDIT-01 · 打开版本资料编辑 / Edit version display information

入口动作 / Entry action

**功能说明 / Purpose**

让管理员更正当前版本的名称和说明，帮助使用者区别版本用途，无需重发内容。

Let managers correct a version’s name and notes without republishing data, so consumers can distinguish release purposes.

**入口状态与点击交互 / Availability and activation**

携带数据集与版本标识，展示该版现有信息。没有管理权限不提供编辑入口；此操作不能改成员、划分或版本号。

Open the selected dataset/version pair with its current metadata. Require management access. This entry changes neither membership, splits nor the version number.

**关联需求 / Related requirements**

- OVW-NOTE-02 · 填写本版本说明 / Write version notes [触发目标 / Opens]：编辑窗口内的版本说明只属于选中的这一版。 / The notes in this editor belong to the selected version only.

### OVW-RELEASE-01 · 检查当前草稿能否发布 / Check readiness for release

入口动作 / Entry action

**功能说明 / Purpose**

冻结数据前核对本版成员、写入作业及访问边界，找出必须先修复的问题。

Before freezing data, review membership, pending writes and access boundaries and identify blocking issues.

**入口状态与点击交互 / Availability and activation**

只对可管理草稿开放。先打开检查清单，列出范围和逐项结果；点击入口本身不产生发布快照。

Offer for a manageable draft only. Open scope and individual check outcomes first; merely opening it creates no release snapshot.

**关联需求 / Related requirements**

- OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version [口径联动 / Related behavior]：必须在看过当前修订的检查结果后才能确认发布。 / Release confirmation follows review of checks for the current revision.

### OVW-RELEASE-02 · 确认发布固定版本 / Publish an immutable dataset version

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

把经过核对的草稿固定为可复用的交付版本，让下游能重新取得同一批样本、字段定义与划分。

Freeze a reviewed draft for delivery so downstream consumers can recover the same samples, field definitions and splits.

**前置条件与完整交互规则 / Prerequisites and interaction**

需管理权限、非空且有效的成员清单、无阻断写入及显式范围确认。公开交付另需确认来源和许可。保存中阻止重复提交。

Require management access, a nonempty valid manifest, no conflicting writes and explicit scope acknowledgement. Public release additionally requires licensing and provenance confirmation.

**数据变更与后端接口契约 / Data changes and API contract**

按数据集、版本号和预期草稿修订提交发布；服务端重新读取权限与草稿，原子固定成员、划分、字段规则和数据卡，记录发布者与时间。

Publish against dataset, version and expected draft revision. Recheck permissions and draft state atomically, freeze members, splits, schema and card, and record actor and timestamp.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

阻断或并发修订变化 → 保留草稿并要求复查；成功 → 同一版本号变为已发布并清除草稿引用；下一版草稿需另行创建。

A blocker or revision conflict retains the draft and requires review. Success marks the same version published and clears the draft reference; a subsequent draft is created separately.

**关联需求 / Related requirements**

- OVW-RELEASE-01 · 检查当前草稿能否发布 / Check readiness for release [上游数据 / Data source]：确认对象必须是本次预检的版本与修订。 / The version and revision submitted must match the preflight review.

### OVW-DRAFT-01 · 创建或继续版本草稿 / Start or resume a version draft

入口动作 / Entry action

**功能说明 / Purpose**

从已发布资产准备下一轮修改，同时保持交付出去的版本可重现。

Prepare the next round of work from published assets while keeping previously delivered versions reproducible.

**入口状态与点击交互 / Availability and activation**

管理者可选继承已发布版本或使用空草稿；已有草稿时只允许继续该草稿，不能创建第二份并行草稿。

Managers may inherit a release or start empty. If a draft already exists, resume it instead of creating a second concurrent draft.

**关联需求 / Related requirements**

- OVW-RELEASE-01 · 检查当前草稿能否发布 / Check readiness for release [口径联动 / Related behavior]：新草稿完成修改后，必须单独核对其可发布性。 / A newly edited draft requires its own readiness check.

### OVW-COMPARE-01 · 比较两版数据内容 / Compare two dataset versions

入口动作 / Entry action

**功能说明 / Purpose**

查明版本之间新增、移除或改变划分的成员，解释相同分析为何得到不同结果。

Identify added, removed and reassigned members to explain analysis differences between releases.

**入口状态与点击交互 / Availability and activation**

至少有两个可读版本才提供入口。对同一数据集内的指定版本比较，不能因为可查看差异而授予源对象访问权限。

Require two readable versions of the same dataset. Viewing a diff grants no new access to underlying resources.

**关联需求 / Related requirements**

- OVW-VER-01 · 切换数据集版本 / Switch dataset version [上游数据 / Data source]：选择可读版本后才能确定差异的两个比较端点。 / Readable version selection determines the two endpoints of a comparison.

### OVW-CARD-01 · 编辑当前数据集资料 / Edit current dataset metadata

入口动作 / Entry action

**功能说明 / Purpose**

分别维护目录展示名称、说明、语言、模态、任务以及许可证，让使用者能判断数据适用性。

Maintain current discovery metadata including name, description, language, modalities, tasks and license so consumers can assess suitability.

**入口状态与点击交互 / Availability and activation**

只对有管理权的用户开放；编辑的是当前资料，既有发布数据卡保持快照。进入编辑前不更改资料。

Require dataset management access. Edit current metadata while preserving historical published cards; opening the editor makes no change.

**关联需求 / Related requirements**

- OVW-META-01 · 修改数据集名称 / Rename a dataset [触发目标 / Opens]：打开资料编辑后可以修改当前数据集的显示名称。 / Opening the metadata form allows changing the dataset’s current display name.

### OVW-SUBSET-01 · 浏览一个子集的全部划分 / Browse all splits in one subset

入口动作 / Entry action

**功能说明 / Purpose**

从子集名进入该子集，查看其自身定义的字段和全部划分的数据。

Open a named subset to inspect its own fields and all split members.

**入口状态与点击交互 / Availability and activation**

携带当前版本和子集标识，清除旧选择及搜索；空子集进入空结果，不应退回其他有数据的子集。

Pass the version and subset identifier and clear stale selections and search. Keep empty subsets empty rather than redirecting to a populated neighbor.

**关联需求 / Related requirements**

- BRW-SCOPE-01 · 选择浏览子集 / Choose a subset to browse [口径联动 / Related behavior]：浏览页范围选择器应显示刚刚打开的子集。 / The browse scope selector must reflect the subset that was opened.

### OVW-SUBSET-02 · 子集字段规则状态 / Subset schema status

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断子集是否已经确认过字段结构，从而了解下一批导入需首次建模还是按现有规则对齐。

Identify whether a subset schema is confirmed so future imports know when to establish fields versus align with existing ones.

**展示格式与交互表现 / Display and behavior**

未确认时明确提示待首次确认；确认后显示规则标识。点击定位本子集的规则配置，不带入相邻子集。

Show pending until first confirmation, then show the schema identifier. Open the selected subset’s configuration rather than a neighboring subset.

**数据来源与计算口径 / Source and calculation**

从当前版本内该子集的字段规则引用读取状态，不根据已有样本数或列标题猜测是否已确认。

Determine status from the subset schema reference in this version, not from sample counts or visible column titles.

**关联需求 / Related requirements**

- OVW-SUBSET-05 · 配置一个子集 / Configure one subset [触发目标 / Opens]：查看规则时编辑目标必须是当前行对应的子集。 / Editing rules must target the subset identified by the current row.

### OVW-SUBSET-03 · 本版本内子集样本数 / Subset sample count for this version

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明当前版本中该子集包含多少有效样本，不把同一数据集其他子集的成员加进来。

Report valid members in the subset in this version without including members from neighboring subsets.

**展示格式与交互表现 / Display and behavior**

按条显示，空子集明确为零；点击数量进入该子集的全部划分，方便与实际样本表核对。

Show a sample count, explicitly zero when empty. Open all splits for the subset when clicked to allow verification in Browse.

**数据来源与计算口径 / Source and calculation**

使用当前版本成员清单，限定该子集并排除已删除成员。发布版本按冻结清单计算，不随草稿追加而增长。

Use the version manifest filtered to this subset, excluding deleted members. Published counts use the frozen manifest and do not grow with later draft imports.

**关联需求 / Related requirements**

- OVW-SUBSET-01 · 浏览一个子集的全部划分 / Browse all splits in one subset [触发目标 / Opens]：数量入口与同一行子集名称应指向相同的浏览范围。 / Count and name on the same row must open the same browsing scope.

### OVW-SUBSET-04 · 子集内各划分的成员数 / Subset membership by split

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示训练、验证或测试各自包含多少条，方便发现空划分或不均衡分配。

Show training, validation and test membership separately to reveal empty or imbalanced splits.

**展示格式与交互表现 / Display and behavior**

已建划分即使为零也展示；点击只打开该子集下所选划分，不用全部划分替代空结果。

Include configured splits with zero members. Clicking opens that exact subset and split, never all splits as a substitute for zero hits.

**数据来源与计算口径 / Source and calculation**

在当前版本的有效成员中同时匹配子集与划分标识，显示成员数而非计划比例或目标配额。

Count live version members matching both subset and split identifiers. Report actual membership rather than target ratios or quotas.

**关联需求 / Related requirements**

- BRW-SCOPE-02 · 按训练、验证或测试划分浏览 / Browse by training, validation or test split [口径联动 / Related behavior]：浏览器应保留被点选划分并返回对应成员。 / Browse must retain the clicked split and show its members.

### OVW-SUBSET-05 · 配置一个子集 / Configure one subset

入口动作 / Entry action

**功能说明 / Purpose**

在明确的子集范围内查看或编辑基础资料、字段规则及划分，避免改到其他子集。

Inspect or edit basic metadata, schema and splits within an explicit subset scope.

**入口状态与点击交互 / Availability and activation**

从行内配置打开该子集的基本信息；从字段状态进入则直接定位字段规则。只读版本不得覆盖冻结结构。

The row action opens basic details; the schema link opens field rules directly. Preserve frozen structures on read-only releases.

**关联需求 / Related requirements**

- OVW-SUBSET-02 · 子集字段规则状态 / Subset schema status [上游数据 / Data source]：子集已有规则决定打开配置时的字段状态。 / Existing subset rules determine the initial schema state in configuration.

### OVW-SUBSET-06 · 打开子集操作菜单 / Open the subset actions menu

入口动作 / Entry action

**功能说明 / Purpose**

在一个确定子集上执行复制或移出本版操作，避免批量误选。

Expose duplication or removal for exactly one subset without implicitly selecting others.

**入口状态与点击交互 / Availability and activation**

展开靠近当前行，限制在视口内；已发布版本不能复制或移除，草稿只剩一个子集时不能移出。取消菜单不产生写入。

Anchor the menu to the row within the viewport. Published versions prohibit both mutations; the last draft subset cannot be removed. Dismissing makes no changes.

**关联需求 / Related requirements**

- OVW-DRAFT-01 · 创建或继续版本草稿 / Start or resume a version draft [权限约束 / Access policy]：结构变更只允许在可写草稿中执行。 / Structural mutations require a writable draft.

### OVW-SUBSET-07 · 准备新建子集 / Start a new subset

入口动作 / Entry action

**功能说明 / Purpose**

在同一版本为结构或用途不同的数据建立独立容器，随后可在导入时确认字段。

Prepare a distinct subset for data with a different structure or purpose; its fields can be confirmed during import.

**入口状态与点击交互 / Availability and activation**

只允许在可写草稿中开始创建。先填写子集资料，确认前不占用标识、不增加子集数量。

Start only in a writable draft. Collect subset details before confirmation without reserving an identity or incrementing the subset count.

**关联需求 / Related requirements**

- OVW-SUBSET-02 · 子集字段规则状态 / Subset schema status [口径联动 / Related behavior]：新建但未确认字段的子集应显示等待首次确认。 / A new subset without a schema must show pending first confirmation.

### OVW-SUBSET-08 · 准备合并多个子集 / Prepare a subset merge

入口动作 / Entry action

**功能说明 / Purpose**

将结构相近的子集整理为统一目标，合并前先核对字段映射与成员范围。

Consolidate related subsets by reviewing field mappings and source membership before merging into a target.

**入口状态与点击交互 / Availability and activation**

只在草稿开放配置，要求选择来源与目标。仅展开合并窗口不改变任何成员或既有版本。

Configure only in a draft and require explicit sources and target. Opening the merge dialog changes no membership or earlier release.

**关联需求 / Related requirements**

- OVW-SUBSET-02 · 子集字段规则状态 / Subset schema status [上游数据 / Data source]：不同子集的字段规则决定哪些字段可对齐或需要人工映射。 / Each subset’s schema determines which fields align or need manual mapping.

### OVW-DEFAULT-01 · 默认子集标记 / Default subset indicator

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标出没有显式指定子集时的默认定位，帮助使用者分清默认子集与样本最多的子集。

Identify the default destination when a subset is not explicit, independent of which subset is largest.

**展示格式与交互表现 / Display and behavior**

默认标记附在对应子集名称旁；空默认子集仍显示标记。标记不可用来推断该子集拥有更多权限。

Show the badge beside its subset name even if that subset is empty. It conveys no additional access rights.

**数据来源与计算口径 / Source and calculation**

读取版本内子集配置的默认标志，不从名称、排序或样本数量推断。

Read the default flag in the version’s subset configuration, never infer it from name, order or volume.

**关联需求 / Related requirements**

- OVW-SUBSET-01 · 浏览一个子集的全部划分 / Browse all splits in one subset [口径联动 / Related behavior]：直接点击任意子集时应尊重显式选择而非回退默认项。 / An explicit subset choice takes precedence over the default destination.

### OVW-SUBEDIT-01 · 切换到子集基本信息 / Open subset identity and layout settings

入口动作 / Entry action

**功能说明 / Purpose**

维护当前子集的名称、说明及默认查看布局。

Maintain the selected subset’s name, description and default viewing layout.

**入口状态与点击交互 / Availability and activation**

切换时保持子集身份；若当前页有未保存的配置，先询问是否放弃。

Keep the same subset when switching; request confirmation before discarding unsaved settings on the current tab.

**关联需求 / Related requirements**

- OVW-SUBNAME-01 · 新建或修改子集名称 / Name or rename a subset [触发目标 / Opens]：基本信息页可更改此子集的展示名称。 / The identity tab allows editing this subset’s display name.

### OVW-SUBEDIT-02 · 切换到子集字段规则 / Open the subset field contract

入口动作 / Entry action

**功能说明 / Purpose**

查看此子集支持的字段及类型，在还没有规则时开始首次确认。

Inspect this subset’s field names and types or begin initial confirmation when no schema exists.

**入口状态与点击交互 / Availability and activation**

进入同一子集的规则页，已确认的规则按版本读取；切换不自动保存刚编辑的布局或发布新规则。

Open the same subset’s schema. Read confirmed rules by version; switching does not save layout edits or publish a new schema.

**关联需求 / Related requirements**

- OVW-SUBSET-02 · 子集字段规则状态 / Subset schema status [上游数据 / Data source]：规则页应与子集列表展示的规则标识对应。 / The schema page must match the identifier in the subset list.

### OVW-SUBEDIT-03 · 切换到子集划分配置 / Open subset split configuration

入口动作 / Entry action

**功能说明 / Purpose**

管理当前子集内的训练、验证、测试或自定义划分。

Manage train, validation, test or custom splits within the selected subset.

**入口状态与点击交互 / Availability and activation**

仅更换配置页，不把样本移至其他划分。离开有未保存修改的页面须先确认。

Switch configuration tabs without reassigning samples. Confirm before leaving unsaved edits.

**关联需求 / Related requirements**

- OVW-SUBSET-04 · 子集内各划分的成员数 / Subset membership by split [口径联动 / Related behavior]：划分配置决定子集列表中可以展示哪些划分。 / Split configuration determines which groups are listed for the subset.

### OVW-SUBNAME-01 · 新建或修改子集名称 / Name or rename a subset

表单配置 / Form field

**配置项说明 / Configuration**

给同一数据集内的组织单元一个易于识别且唯一的名称。

Give an organizational unit within the dataset a unique, recognizable name.

**输入校验与联动规则 / Validation and dependencies**

一至六十四字符，不得为空或与其他子集重名。编辑自己的名称时排除当前对象后再查重。

Require one to 64 characters and reject blanks or collisions with other subsets. Exclude the current subset’s own ID when validating a rename.

**写入字段定义 / Stored field**

保存为目标子集的展示名称；编辑名称保留成员的子集标识及原划分。

Persist the display name on the target subset. A rename preserves membership IDs and existing splits.

**关联需求 / Related requirements**

- OVW-SUBSET-01 · 浏览一个子集的全部划分 / Browse all splits in one subset [口径联动 / Related behavior]：保存后列表使用新名称打开同一子集。 / The list opens the same subset under its saved name.

### OVW-SUBDESC-01 · 填写子集用途说明 / Describe the purpose of a subset

表单配置 / Form field

**配置项说明 / Configuration**

说明本子集的来源、纳入边界或使用方式，让协作者区分相近名称的子集。

Explain the source, inclusion criteria or purpose so collaborators can distinguish similar subsets.

**输入校验与联动规则 / Validation and dependencies**

允许留空，最多一千字符；修改说明不改变成员或样本的业务字段。

Allow an empty description, limited to 1,000 characters. Editing it changes neither membership nor sample fields.

**写入字段定义 / Stored field**

与子集标识一起保存说明，概览行读取该说明作为辅助信息。

Store the description against the subset identity and show it as secondary information in the overview.

**关联需求 / Related requirements**

- OVW-SUBSAVE-01 · 保存已有子集资料与布局 / Save changes to an existing subset [口径联动 / Related behavior]：说明在保存子集配置时生效。 / The description takes effect when subset settings are saved.

### OVW-LAYOUT-01 · 恢复此子集的推荐查看布局 / Restore the recommended subset layout

入口动作 / Entry action

**功能说明 / Purpose**

在自定义排列不适合当前素材时，按现有字段重新选取默认布局。

Rebuild the recommended layout from the current fields when custom arrangements no longer fit the material.

**入口状态与点击交互 / Availability and activation**

只重置当前编辑中的展示配置，不重置子集名和字段规则；保存后才成为后续查看器的默认设置。

Reset the layout under edit without resetting the subset name or schema. It becomes the viewer default only after saving.

**关联需求 / Related requirements**

- OVW-SUBSAVE-01 · 保存已有子集资料与布局 / Save changes to an existing subset [口径联动 / Related behavior]：推荐布局仍需随本次子集编辑一起提交。 / The recommended layout must still be committed with the subset edit.

### OVW-LAYOUT-02 · 选择子集的默认窗格排列 / Choose the default pane arrangement

表单配置 / Form field

**配置项说明 / Configuration**

给每次首次浏览这一子集的成员一个适合内容类型的起始布局。

Provide a suitable initial layout for people opening this subset for the first time.

**输入校验与联动规则 / Validation and dependencies**

可选单栏、并排、上下、网格或主视图配时间轴；更换仅预设排列，不修改媒体或标注坐标。

Offer single, side-by-side, stacked, grid and primary-with-timeline layouts. A change sets arrangement only; it does not transform media or annotation coordinates.

**写入字段定义 / Stored field**

将排列方式保存到该子集的默认展示配置，样本查看器可临时覆盖并恢复。

Store arrangement in the subset’s display defaults. A sample viewer can override it temporarily and restore those defaults.

**关联需求 / Related requirements**

- BRW-PANES-03 · 恢复子集默认查看布局 / Restore the subset’s default viewer layout [上游数据 / Data source]：查看器恢复默认布局时读取子集保存的排列方式。 / Restoring viewer defaults reads the saved subset arrangement.

### OVW-LAYOUT-03 · 指定默认主显示字段 / Choose the default primary display field

表单配置 / Form field

**配置项说明 / Configuration**

决定打开样本时优先展示哪项素材，避免多模态样本默认落在辅助列。

Choose which material is initially prominent instead of opening multimodal samples on an auxiliary field.

**输入校验与联动规则 / Validation and dependencies**

从子集内适用的非标注字段选择，不将真值或预测图层误用作原始主视图。

Offer applicable non-annotation fields of this subset; do not treat truth or prediction layers as the original primary view.

**写入字段定义 / Stored field**

保存字段键而非页面序号；字段清单变化后应验证引用仍有效。

Store the field key rather than its visual index and revalidate the reference when the schema changes.

**关联需求 / Related requirements**

- BRW-PANES-04 · 指定一个窗格展示的字段 / Assign a field to one pane [口径联动 / Related behavior]：样本窗格可以查看或临时改选默认字段。 / Individual sample panes may inspect or temporarily override this default.

### OVW-BINDONT-01 · 配置子集的默认标注本体 / Configure default annotation ontologies for a subset

入口动作 / Entry action

**功能说明 / Purpose**

为可预标注的字段及任务指定兼容的本体版本，减少每次执行时重复匹配。

Select compatible ontology versions for fields and tasks so prelabel runs need not repeatedly resolve the same mappings.

**入口状态与点击交互 / Availability and activation**

从子集配置携带当前子集进入绑定窗口。打开不会启动任务或应用其他子集的绑定。

Carry the selected subset into the binding dialog. Opening it neither starts a job nor applies another subset’s defaults.

**关联需求 / Related requirements**

- OVW-SUBSET-05 · 配置一个子集 / Configure one subset [上游数据 / Data source]：绑定操作限定于当前所配置的子集。 / The binding target comes from the subset being configured.

### OVW-SUBSAVE-01 · 保存已有子集资料与布局 / Save changes to an existing subset

入口动作 / Entry action

**功能说明 / Purpose**

将名称、说明和默认查看布局作为对既有子集的更新提交。

Commit name, description and viewing defaults as an update to the existing subset.

**入口状态与点击交互 / Availability and activation**

校验名称后按原子集标识更新；不创建新版本、不复制成员和数据。保存失败保留当前编辑。

Validate the name and update by the original subset ID. Do not create versions or duplicate members and data. Keep edits on failure.

**关联需求 / Related requirements**

- OVW-LAYOUT-02 · 选择子集的默认窗格排列 / Choose the default pane arrangement [上游数据 / Data source]：保存后该排列才成为子集的默认值。 / The chosen arrangement becomes the subset default only after this save.

### OVW-SUBCREATE-01 · 创建新的空子集 / Create an empty subset

入口动作 / Entry action

**功能说明 / Purpose**

为新来源或独立规则建立新的成员集合，不复制另一子集的样本。

Create a new collection for a separate source or schema without copying another subset’s samples.

**入口状态与点击交互 / Availability and activation**

校验名称后分配独立标识和一个空的默认划分，字段规则留待首次确认。若同名或不可写不创建空壳。

Validate the name, allocate a distinct ID and an empty default split, and leave field rules pending initial confirmation. A collision or nonwritable state must not create a partial subset.

**关联需求 / Related requirements**

- OVW-SUBNAME-01 · 新建或修改子集名称 / Name or rename a subset [上游数据 / Data source]：新子集需要通过名称唯一性检查。 / New subset creation requires a unique validated name.

### OVW-SUBREMOVE-01 · 确认从草稿移出一个子集 / Remove a subset from the working draft

入口动作 / Entry action

**功能说明 / Purpose**

移除此草稿里的子集和成员关系，同时保留历史版本、数据身份及资源。

Remove subset membership in this draft while preserving historical versions, logical sample identities and resources.

**入口状态与点击交互 / Availability and activation**

须保留至少一个子集；移出默认子集前必须选择替代。成功后清除旧选择，不能删除原文件。

Keep at least one subset. Require a replacement before removing the default, then clear stale selections without deleting underlying files.

**关联需求 / Related requirements**

- OVW-DEFAULT-01 · 默认子集标记 / Default subset indicator [口径联动 / Related behavior]：移出默认子集必须让另一子集承接默认标记。 / A different subset must become the default before the former default is removed.

### OVW-OWNER-02 · 交接前的现任负责人 / Current owner before transfer

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在交接表中显示当前负责人的身份，区分操作者、接管者和其他管理用户。

Identify the present owner separately from the acting administrator, successor and other managers.

**展示格式与交互表现 / Display and behavior**

只读显示实际负责人，不能因由租户管理员代办就显示为管理员本人。

Show the actual owner read-only, even when a tenant administrator is performing the transfer.

**数据来源与计算口径 / Source and calculation**

从所选数据集的有效所有权记录读取，不从账户昵称或当前登录角色推断。

Read effective dataset ownership rather than inferring it from the signed-in name or role.

**关联需求 / Related requirements**

- OVW-OWNER-04 · 选择接管负责人 / Select a successor owner [口径联动 / Related behavior]：候选接管者不能是当前负责人本人。 / The current owner is ineligible as their own successor.

### OVW-OWNER-03 · 交接涉及的数据集 / Dataset being transferred

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确认所有权变更将作用于哪份数据集，而不是当前空间的全部资产。

Identify the one dataset changing owners rather than implying a transfer of all workspace assets.

**展示格式与交互表现 / Display and behavior**

展示所选资产名称；提交目标按稳定标识固定，不因同名资产被选中而漂移。

Display the selected asset name while pinning the submission target by persistent ID, independent of naming collisions.

**数据来源与计算口径 / Source and calculation**

从交接入口携带的数据集身份读取名称，提交时复核目标仍存在。

Resolve the name from the dataset identity passed into transfer and recheck existence at submission.

**关联需求 / Related requirements**

- OVW-OWNER-01 · 打开负责人转移表单 / Open the ownership transfer form [上游数据 / Data source]：负责人交接只处理入口选定的数据集。 / Ownership transfer applies only to the dataset selected at entry.

### OVW-OWNER-04 · 选择接管负责人 / Select a successor owner

表单配置 / Form field

**配置项说明 / Configuration**

指定将承接这份数据集管理责任的人员。

Identify the person who will take ownership responsibility for this dataset.

**输入校验与联动规则 / Validation and dependencies**

必须选择有效管理用户并排除当前负责人；未选时不可确认交接。

Require an eligible managing user other than the incumbent. Block confirmation until a successor is selected.

**写入字段定义 / Stored field**

提交时用该成员的身份替换数据集所有者，不改变样本归属、存储目标或租户。

On submission replace the dataset owner identity without changing sample membership, storage destination or tenant.

**关联需求 / Related requirements**

- OVW-OWNER-06 · 确认变更数据集负责人 / Confirm dataset ownership transfer [上游数据 / Data source]：最终交接必须针对当前选择并仍具资格的成员。 / Transfer must name the selected, still-eligible member.

### OVW-OWNER-05 · 说明负责人交接原因 / Record the reason for ownership transfer

表单配置 / Form field

**配置项说明 / Configuration**

可选填写岗位调整或项目移交等背景，方便后续追溯。

Optionally describe a role change or project handover so the transfer can be understood later.

**输入校验与联动规则 / Validation and dependencies**

允许留空；填写时去掉两端空白，最多五百字符。原因不代替接管人的资格检查。

Allow omission; trim entered text and limit it to 500 characters. A stated reason never substitutes for successor eligibility.

**写入字段定义 / Stored field**

与交接对象、前后负责人及操作时刻记录在一起，不覆盖数据集公开说明。

Record it with the target, previous and new owners and event time without overwriting the public dataset description.

**关联需求 / Related requirements**

- OVW-OWNER-06 · 确认变更数据集负责人 / Confirm dataset ownership transfer [口径联动 / Related behavior]：提交成功时才登记本次交接原因。 / Record the reason only for a completed transfer.

### OVW-OWNER-06 · 确认变更数据集负责人 / Confirm dataset ownership transfer

入口动作 / Entry action

**功能说明 / Purpose**

将所选资产的单一负责人从当前所有者交接给指定管理用户。

Transfer responsibility for the selected asset from its incumbent owner to one eligible managing member.

**入口状态与点击交互 / Availability and activation**

复核操作者权限、目标资产和接管资格，变更所有权并保留交接原因；不迁移原件或修改版本内容。

Recheck actor authority, target identity and successor eligibility, then change ownership and retain the transfer reason. Do not migrate objects or modify version contents.

**关联需求 / Related requirements**

- OVW-OWNER-02 · 交接前的现任负责人 / Current owner before transfer [上游数据 / Data source]：交接记录要能回查变更前的实际负责人。 / Transfer history must identify the actual prior owner.

### CAT-RECYCLED-01 · 回收项名称与数据集标识 / Identity of a retained dataset

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助管理员确认要恢复或清理的原数据集，避免把同名资产误当成同一个对象。

Identify the original dataset before restoration or cleanup, even when two assets share a display name.

**展示格式与交互表现 / Display and behavior**

名称下显示稳定标识。改名历史不改变恢复目标，名称相同也不能合并回收项。

Show the stable identifier beneath the name. Renaming does not change the restore target, and namesakes remain separate.

**数据来源与计算口径 / Source and calculation**

从移入回收站时保留的数据集记录读取标识和名称；恢复继续使用该标识。

Read the name and identifier from the retained dataset record. Restoration reuses that identifier.

**关联需求 / Related requirements**

- CAT-RECOVER-01 · 恢复沿用的身份与版本关系 / Identity and relationships preserved on restore [口径联动 / Related behavior]：恢复预检使用此标识核对原版本关系。 / Restore preflight uses this identity to resolve original versions.

### CAT-RECYCLED-02 · 移入回收站的操作者与时间 / Who recycled the dataset and when

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让接手恢复的管理员追溯是谁执行了删除，而非显示当前登录人。

Let the restoring administrator identify who initiated deletion, independently of the current viewer.

**展示格式与交互表现 / Display and behavior**

同格显示执行人及移入时刻；即使管理员稍后交接也不得改写该记录。

Show the actor and move time together. Later changes in ownership must not rewrite the record.

**数据来源与计算口径 / Source and calculation**

以软删除成功时的审计事件为准，记录当时的身份和时间戳，不使用数据集最后更新时间。

Use the successful soft-deletion event, with its actor and timestamp, rather than the last dataset update.

**关联需求 / Related requirements**

- CAT-DELETE-06 · 将数据集及全部版本移入回收站 / Move a dataset and its versions to trash [上游数据 / Data source]：成功移入回收站产生这次操作记录。 / Moving the dataset to trash creates this audit event.

### CAT-RECYCLED-03 · 已登记的删除原因 / Recorded reason for deletion

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在恢复前了解这份资产为何停止使用，使管理员可以判断是否应撤销删除。

Explain why the asset was withdrawn so an administrator can decide whether to reverse deletion.

**展示格式与交互表现 / Display and behavior**

按删除时填写的文字只读展示；原因很长时允许查看全文，不在此改写。

Display the submitted reason as read-only and make the complete text available when long.

**数据来源与计算口径 / Source and calculation**

从这一回收项的删除记录读取原因，不能用数据集说明或最近操作备注代替。

Read the reason from this item’s deletion record, independently of its description or later activity notes.

**关联需求 / Related requirements**

- CAT-DELETE-04 · 记录移入回收站的原因 / Record a reason for recycling [上游数据 / Data source]：这里回显删除人提交的原因原文。 / This field displays the reason entered by the deleting user.

### CAT-RETENTION-01 · 了解回收站保留期限 / Inspect the retention policy

入口动作 / Entry action

**功能说明 / Purpose**

解释列表里的截止时刻代表最后的恢复机会，不能理解为所有对象物理删除完成时间。

Explain that the deadline ends eligibility for restoration; physical cleanup may finish later.

**入口状态与点击交互 / Availability and activation**

打开说明可查看七天保留期和提前清理的影响；关闭说明不改变任何条目的截止时刻。

Open the explanation for the seven-day window and early cleanup rules. Closing it leaves deadlines untouched.

**关联需求 / Related requirements**

- CAT-RECOVER-02 · 恢复截止时刻 / Restore deadline [口径联动 / Related behavior]：期限说明解释同列所示的绝对截止时刻。 / The policy explains the absolute timestamp shown in the same column.

### CAT-RECYCLED-04 · 回收项可执行的处置 / Available retention actions

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

把恢复检查与提前终止保留期分开，便于按单个数据集作出选择。

Distinguish restore review from early termination of retention for one dataset.

**展示格式与交互表现 / Display and behavior**

分别显示检查并恢复、彻底删除；查看者或过期项目不能通过这些入口变更状态。

Show restore review and permanent deletion separately; viewers and expired records cannot mutate retention.

**数据来源与计算口径 / Source and calculation**

以该回收项的截止时刻、清理状态及操作者管理权限确定可用动作。

Determine availability from the record deadline, cleanup state and the actor’s management rights.

**关联需求 / Related requirements**

- CAT-RESTORE-01 · 检查数据集能否原位恢复 / Inspect dataset restore eligibility [触发目标 / Opens]：选择恢复会先进入保留内容预检。 / Selecting restore opens the retained-content checks first.

### CAT-PURGE-01 · 申请提前彻底删除此数据集 / Request early permanent deletion

入口动作 / Entry action

**功能说明 / Purpose**

管理员可在保留期结束前单独清理误传或已确认废弃的数据集。

An administrator may initiate cleanup of a specific mistaken upload or obsolete asset before its retention expires.

**入口状态与点击交互 / Availability and activation**

打开二次确认并列出专属文件、共享文件和外部原件的不同处理方式；此时仍可取消并保持可恢复。

Open confirmation with separate treatment of exclusive files, shared files and external originals. Cancellation still preserves restoration eligibility.

**关联需求 / Related requirements**

- CAT-RECOVER-02 · 恢复截止时刻 / Restore deadline [口径联动 / Related behavior]：确认提前清理将结束原本尚未到期的恢复机会。 / Confirming early cleanup ends an otherwise valid restore window.

### CAT-ACTIONS-01 · 目录列表中的数据集操作 / Actions on a catalog dataset

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明当前账号可对列表里这一份数据集执行哪些动作。

Identify which actions the current account may take on the dataset in this row.

**展示格式与交互表现 / Display and behavior**

查看进入所选数据集；有管理权限时另列删除，并在删除前打开影响确认。

Open enters the selected dataset. Managers also see deletion, which first opens an impact review.

**数据来源与计算口径 / Source and calculation**

根据目标数据集的有效读取与管理授权决定按钮，不以目录中其他资产的权限推断。

Resolve controls from effective read and management grants on the target, independently of permissions on other catalog entries.

**关联需求 / Related requirements**

- CAT-DELETE-01 · 待移入回收站的数据集 / Dataset identified for recycling [触发目标 / Opens]：删除前必须再次标明即将处理的数据集。 / Deletion review identifies the selected dataset once again.

### CAT-STEP-02 · 了解建立数据集后的可选导入步骤 / Inspect the optional import step

入口动作 / Entry action

**功能说明 / Purpose**

在填写基本信息时提前说明，数据可以在建好数据集后再接入。

Explain during setup that data can be added after the dataset has been created.

**入口状态与点击交互 / Availability and activation**

基本信息尚未确认时只显示步骤次序；先通过名称和存储检查，不能直接跳过第一步提交文件。

Present the step as upcoming until identity and storage checks pass. It cannot bypass the first step to submit files.

**关联需求 / Related requirements**

- CAT-NEXT-01 · 确认基本信息并继续创建 / Continue from dataset details [上游数据 / Data source]：基本信息通过后才能进入可选导入环节。 / Identity and storage validation unlock the optional import step.

### CAT-BUCKET-01 · 选择新数据集的托管存储桶 / Choose a managed bucket for a new dataset

表单配置 / Form field

**配置项说明 / Configuration**

为后续导入副本及新产物指定空间内实际承载写入的存储桶。

Select the workspace bucket that will receive imported copies and newly produced assets.

**输入校验与联动规则 / Validation and dependencies**

显示区域和已用容量；已停用或配额已满的桶不可选。已有默认桶可写时优先预选。

Show region and used capacity. Disable full or inactive buckets; preselect the default only if writable.

**写入字段定义 / Stored field**

记录所选桶的身份，由平台按新数据集标识分配目录，避免不同数据集因同名而共用路径。

Store the chosen bucket and allocate a directory from the new dataset identity so namesakes cannot share a prefix.

**关联需求 / Related requirements**

- STR-DEFAULT-01 · 将新桶设为默认目标 / Make the new bucket the default [上游数据 / Data source]：空间默认桶决定创建时优先推荐哪个可写目标。 / The workspace default determines which writable destination is suggested first.

### CAT-MANAGERS-01 · 指定新数据集的管理成员 / Grant management to named dataset members

表单配置 / Form field

**配置项说明 / Configuration**

限制哪些成员能够维护数据内容、版本与配置；这份名单与发布内容的读者名单独立。

Choose who may maintain content, versions and configuration, separately from readers of published material.

**输入校验与联动规则 / Validation and dependencies**

仅在指定用户模式下逐人勾选，负责人固定保留，移除其他人不应撤销其独立读取授权。

Offer individual selection in named-user mode, keep the owner mandatory and preserve independent read grants when removing a manager.

**写入字段定义 / Stored field**

创建时按成员身份保存去重管理名单，不将同名账号合并，也不据此改写空间成员角色。

Persist distinct member identities at creation without coalescing namesakes or changing workspace roles.

**关联需求 / Related requirements**

- CAT-MANAGE-01 · 选择新数据集的管理范围 / Choose who can manage the new dataset [上游数据 / Data source]：只有指定用户管理方式需要维护这份名单。 / Only named-user management requires an explicit membership list.

### CAT-READERS-01 · 指定发布内容的访问成员 / Grant access to named readers

表单配置 / Form field

**配置项说明 / Configuration**

限定除管理者之外哪些空间成员可以读取这一数据集的已发布内容。

Determine which workspace members beyond managers may read published content from this dataset.

**输入校验与联动规则 / Validation and dependencies**

在指定访问模式下允许多选，创建者保留；勾选访问者不赋予草稿编辑或发布能力。

Allow multiple readers in named-access mode and retain the creator. Selecting a reader grants neither draft editing nor publication.

**写入字段定义 / Stored field**

将可访问成员名单写入数据集读取策略；版本访问校验应使用实际登录身份核对。

Save the reader identities in the dataset access policy and check the actual signed-in principal on version access.

**关联需求 / Related requirements**

- CAT-READ-01 · 选择新数据集的读取范围 / Set the new dataset’s read access [上游数据 / Data source]：访问范围选为指定用户时由名单界定读者。 / The named access mode delegates reader selection to this list.

### CAT-PURGE-02 · 本次永久清理的选择范围 / Selection scope for permanent cleanup

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明此次意图是清理一份数据集，还是提前结束整个回收站中所有可恢复项的保留期。

Distinguish a single dataset purge from ending retention early for every restorable item in trash.

**展示格式与交互表现 / Display and behavior**

同时展示目标名称与原截止时间，不能把全部清空显示为单项操作。

Show the target and original deadline; never describe a whole-trash operation as a single-item action.

**数据来源与计算口径 / Source and calculation**

依据实际确认入口和当前可处置的回收项确定范围，单项操作绑定原数据集标识。

Resolve scope from the confirmation action and eligible trash items. Bind a single purge to the original dataset identity.

**关联需求 / Related requirements**

- CAT-PURGE-01 · 申请提前彻底删除此数据集 / Request early permanent deletion [上游数据 / Data source]：单行入口应限制本次永久清理的目标。 / The row action limits this purge to its selected dataset.

### CAT-PURGE-03 · 清理影响的对象类别 / Types of objects affected by cleanup

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

将数据集业务记录、专属文件、共享文件、外部原件和审计分列核对。

Review dataset records, exclusive files, shared files, external originals and audit records separately.

**展示格式与交互表现 / Display and behavior**

同一类别单独一行，即使都源自同一数据集也不能将外部原件与平台副本并成一项。

Present one row per category; keep external originals and platform-managed copies distinct even for the same dataset.

**数据来源与计算口径 / Source and calculation**

按归属、有效引用及保存位置划分类别；该分类清单是范围说明，不代表每类文件已经删除。

Classify by ownership, live references and storage location. This scope list does not certify deletion of any file.

**关联需求 / Related requirements**

- CAT-PURGE-04 · 各类对象的保留和清理规则 / Retention and disposal treatment by category [口径联动 / Related behavior]：不同类别必须对应不同的保留或清理规则。 / Each category has its own retention or disposal rule.

### CAT-PURGE-04 · 各类对象的保留和清理规则 / Retention and disposal treatment by category

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让管理员在终止恢复前判断哪些内容会失去，哪些内容仍由其他资产或客户管理。

Before ending restoration, explain what will be lost and what remains under another asset’s or the customer’s control.

**展示格式与交互表现 / Display and behavior**

明确专属平台文件需归属及引用复核；共享文件、外部原件和操作审计按各自规则保留。

Explain checks on ownership and references for exclusive files and separate retention rules for shared content, external originals and audit history.

**数据来源与计算口径 / Source and calculation**

按实际内容归属、有效依赖和删除授权决定物理操作；异步作业的完成与否另看执行结果。

Base physical action on actual ownership, active dependencies and delete permissions. Use the asynchronous job result for completion.

**关联需求 / Related requirements**

- CAT-PURGE-03 · 清理影响的对象类别 / Types of objects affected by cleanup [上游数据 / Data source]：同一行的对象类别决定适用哪项清理规则。 / The object category in the same row determines the applicable policy.

### CAT-PURGE-05 · 输入永久清理的确认文本 / Type the permanent-cleanup confirmation

表单配置 / Form field

**配置项说明 / Configuration**

在不可撤销操作前确认管理员已辨明单个目标和全站清空的区别。

Require a deliberate confirmation that distinguishes a single target from clearing the entire trash.

**输入校验与联动规则 / Validation and dependencies**

单项要求完整数据集名称，全清要求提示中的清空短语；文本不匹配或恢复期已结束不得执行。

Require the full dataset name for a single removal or the displayed clear-all phrase for emptying trash. Block mismatches and expired retention.

**写入字段定义 / Stored field**

确认文本只用于核对本次提交意图，不作为数据集名称变更、清理原因或永久保存的凭证。

Use the text only to validate this action, never as a rename, cleanup reason or permanently stored credential.

**关联需求 / Related requirements**

- CAT-PURGE-06 · 结束恢复期并提交清理 / End restoration eligibility and queue cleanup [权限约束 / Access policy]：确认值匹配后才可提交结束恢复期。 / The confirmation must match before retention may be ended.

### CAT-PURGE-06 · 结束恢复期并提交清理 / End restoration eligibility and queue cleanup

入口动作 / Entry action

**功能说明 / Purpose**

对已确认范围的回收项立即关闭恢复入口，并提交后台清理而非等待物理删除才反馈。

Close restoration eligibility for the confirmed scope immediately and queue cleanup without waiting for every physical deletion.

**入口状态与点击交互 / Availability and activation**

再次核对权限、确认文本和仍可恢复的状态；成功后列出清理进度，失败应保留可追溯的逐项结果。

Recheck authority, typed confirmation and current eligibility. On acceptance show cleanup progress, retaining traceable item-level outcomes on failure.

**关联需求 / Related requirements**

- CAT-RECOVER-02 · 恢复截止时刻 / Restore deadline [口径联动 / Related behavior]：提前结束恢复使原截止时间不再是可恢复承诺。 / Ending retention early supersedes the previous restoration deadline.

### BRW-DOCFILE-01 · 交付资料的原文档 / Original document in a delivery sample

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标明一条交付资料所引用的原文件，供浏览者核对页内信息及启动解析。

Identify the original file referenced by a delivery sample so reviewers can inspect page evidence or initiate parsing.

**展示格式与交互表现 / Display and behavior**

有有效文件引用时允许预览；缺少原件须明确显示缺失。不能把已提取正文或封面图当作原件。

Offer preview for an available reference and indicate a missing original explicitly. Extracted text and covers are not substitutes for the source.

**数据来源与计算口径 / Source and calculation**

从本版样本的文档资源引用读取，预览计数仅纳入实际可预览的样本，不按页数重复统计。

Read the document reference on this version’s sample. Preview coverage counts previewable samples once, regardless of page count.

**关联需求 / Related requirements**

- BRW-PARSE-01 · 准备解析文档字段 / Prepare parsing for a document field [触发目标 / Opens]：解析配置需要明确定位待处理的原文档列。 / Parsing configuration must identify the original document column.

### BRW-DOCTITLE-01 · 交付资料的文档标题 / Title of a delivery document

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用可读标题辨认交付手册、回执和邮件，方便查找目标资料而不必打开每个文件。

Identify delivery manuals, receipts and messages by readable title without opening every file.

**展示格式与交互表现 / Display and behavior**

展示样本登记的标题并保留原始文字及扩展名；同名文件仍分别占用自己的样本行。

Display the recorded title, preserving its text and any extension. Files with the same title remain separate sample rows.

**数据来源与计算口径 / Source and calculation**

读取版本内该样本的标题字段，无标题不根据其他行补写；标题不是文档或样本的唯一标识。

Read the title on that version’s sample without borrowing from another row. A title is not a document or sample identifier.

**关联需求 / Related requirements**

- BRW-DOCFILE-01 · 交付资料的原文档 / Original document in a delivery sample [口径联动 / Related behavior]：标题用于定位资料，原文档列承担实际内容读取。 / The title locates material while the document column provides its content.

### BRW-QUICK-01 · 展开常用筛选条件 / Expand frequently used filters

入口动作 / Entry action

**功能说明 / Purpose**

让用户在完整条件编辑器之外快速找到当前数据适用的媒体、标注或质检条件。

Expose shortcuts for media, annotation and quality predicates applicable to the current data.

**入口状态与点击交互 / Availability and activation**

收起只隐藏快捷项，不能移除已应用条件；重新展开应保留每个条件的选中态。

Collapse hides shortcuts without removing applied predicates. Reopening must reflect their current selection.

**关联需求 / Related requirements**

- BRW-QUICK-02 · 仅看含指定媒体的样本 / Keep samples with the indicated media [触发目标 / Opens]：快捷区根据当前字段提供相应媒体存在性筛选。 / The shortcut area offers a media-presence filter for an available field.

### BRW-QUICK-02 · 仅看含指定媒体的样本 / Keep samples with the indicated media

筛选与视图 / Filter or view

**功能说明 / Purpose**

挑出当前子集中有图像、视频、音频或文档字段值的样本，避免逐行检查空单元格。

Find samples with a value in the indicated image, video, audio or document field without checking empty cells individually.

**选项规则与联动交互 / Options and behavior**

按钮标明实际媒体类型；选中加入对应字段的有值条件，再点仅撤销该项。存在字段值不表示资源已通过解码或质检。

Label the actual media type. Toggle the corresponding field-presence predicate without removing other filters. Presence does not certify decodability or quality.

**关联需求 / Related requirements**

- BRW-SCOPE-01 · 选择浏览子集 / Choose a subset to browse [上游数据 / Data source]：当前子集决定可用的媒体字段和候选样本。 / The active subset determines available media fields and candidate samples.

### BRW-QUICK-03 · 仅看已有标注的样本 / Keep samples that already have annotations

筛选与视图 / Filter or view

**功能说明 / Purpose**

在审核、抽查或重新标注前找出当前范围内已经有标注记录的样本。

Find samples with existing annotations in the current scope before review, spot checks or relabeling.

**选项规则与联动交互 / Options and behavior**

筛选标注存在标记为真的样本；不要求结果已经人工确认。再点取消该条件并保留其他条件。

Filter on annotation presence without requiring human confirmation. Toggle again to remove just this predicate.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [口径联动 / Related behavior]：表格只展示范围与标注条件共同命中的结果。 / The table shows the intersection of scope and annotation presence.

### BRW-FACET-01 · 选择用于筛选的类别字段 / Choose a categorical filter field

筛选与视图 / Filter or view

**功能说明 / Purpose**

在场景、意图、天气、类别、语言等实际存在的字段之间选择要核对的标签维度。

Choose an available label dimension such as scenario, intent, weather, category or language.

**选项规则与联动交互 / Options and behavior**

切换后刷新候选值并清空候选搜索词。切换字段本身不新增条件，也不取消另一字段已选的值。

Switching refreshes candidates and clears their search term. It neither creates a predicate nor removes selections on another field.

**关联需求 / Related requirements**

- BRW-FACET-03 · 多选同一字段的标签值 / Select multiple values for one label field [触发目标 / Opens]：勾选后才把当前维度的值应用到样本查询。 / Selecting a value applies this dimension to the sample query.

### BRW-FACET-02 · 在候选标签中查找 / Find a value among candidate labels

筛选与视图 / Filter or view

**功能说明 / Purpose**

当一个类别字段含很多取值时，按可读名称找到需要选择的标签。

Find a label by its displayed name when a category has many possible values.

**选项规则与联动交互 / Options and behavior**

忽略大小写匹配候选标签的显示文字；输入不改变样本查询或已勾选标签，清空后恢复完整候选列表。

Match display text case-insensitively. Typing does not filter samples or change selected values; clearing restores the candidate list.

**关联需求 / Related requirements**

- BRW-FACET-01 · 选择用于筛选的类别字段 / Choose a categorical filter field [上游数据 / Data source]：只搜索当前所选类别字段的取值。 / Search only values of the selected category field.

### BRW-FACET-03 · 多选同一字段的标签值 / Select multiple values for one label field

筛选与视图 / Filter or view

**功能说明 / Purpose**

允许同时查看多个类别，例如普通话和英语客服记录，而无需分别查找。

Review multiple categories together, such as Mandarin and English support records, in a single result set.

**选项规则与联动交互 / Options and behavior**

同字段所选值按任一匹配，其他字段条件保留；取消最后一项移除该字段的成员条件。

Match any selected value within the field while retaining other predicates. Clearing the last value removes the field-membership predicate.

**关联需求 / Related requirements**

- BRW-FACET-04 · 只保留一个标签值 / Keep only one value in this facet [口径联动 / Related behavior]：仅看提供从多选快速收束为单值的途径。 / Only narrows the multiselection to one value in a single step.

### BRW-FACET-04 · 只保留一个标签值 / Keep only one value in this facet

筛选与视图 / Filter or view

**功能说明 / Purpose**

复核某个类别时，直接将此字段已选的多个值收束为指定的一项。

When investigating a single category, narrow the active field’s selected values to the indicated one.

**选项规则与联动交互 / Options and behavior**

替换当前字段的成员条件而保留其他字段、划分和搜索词；不得清空整个筛选器。

Replace this field’s membership values while preserving other fields, split and search text. Do not reset the complete query.

**关联需求 / Related requirements**

- BRW-FACET-03 · 多选同一字段的标签值 / Select multiple values for one label field [口径联动 / Related behavior]：仅看替换的是同一个多选集合。 / Only replaces the same multivalue selection.

### BRW-ORDER-01 · 在筛选浮层指定样本排序 / Choose sample order from the filter menu

筛选与视图 / Filter or view

**功能说明 / Purpose**

浏览者可以先选排序字段再选升降序，即使当前表格没有显示该字段。

Choose a field and direction for the result order, including when the field is not currently displayed.

**选项规则与联动交互 / Options and behavior**

将选项中的字段和方向同时应用到完整命中集，再分页；恢复默认不改变已筛选的样本集合。

Apply the selected field and direction to all matches before pagination. Restoring default order leaves membership unchanged.

**关联需求 / Related requirements**

- BRW-SORT-01 · 按当前数据列排序 / Sort by this sample column [口径联动 / Related behavior]：菜单与表头应反映同一个生效排序。 / The menu and column headers reflect the same active order.

### BRW-ANALYZE-01 · 从筛选浮层选择分析目的地 / Choose an analysis destination while browsing

入口动作 / Entry action

**功能说明 / Purpose**

让正在排查样本的用户直接转向统计、标注结果或语义画布。

Take the user investigating samples directly to statistics, annotation results or the semantic canvas.

**入口状态与点击交互 / Availability and activation**

根据所选动作展开浏览统计或打开相应分析视图；不把导航动作误写成一个样本过滤条件。

Expand browse statistics or open the selected analysis view. Navigating must not append a sample predicate.

**关联需求 / Related requirements**

- BRW-RUNS-01 · 从数据浏览进入预标注记录 / Inspect prelabel history from Browse [口径联动 / Related behavior]：预标注记录可用于追溯结果来自哪次任务。 / Prelabel history helps trace annotation evidence back to a run.

### BRW-VIEWINFO-01 · 已保存视图的标识信息 / Saved view identity and attribution

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示当前子集内可复用的已命名视图，使同事知道谁维护了这组查询。

Identify reusable named views in the current subset and who maintains them.

**展示格式与交互表现 / Display and behavior**

按行展示名称、可选说明、创建者与更新时间，标出正在使用的视图。

Show name, optional description, creator and update time per row, marking the active view.

**数据来源与计算口径 / Source and calculation**

从所选子集的已保存视图记录读取；当前标签按活跃视图标识比对，不按同名判断。

Read saved views for the selected subset; compare stored identifiers, not names, to identify the active one.

**关联需求 / Related requirements**

- BRW-VIEWINFO-02 · 已保存的样本范围与查询 / Saved sample scope and predicates [口径联动 / Related behavior]：需要结合视图的范围与条件来判断能否复用。 / Scope and predicates determine whether a saved view is useful.

### BRW-VIEWINFO-02 · 已保存的样本范围与查询 / Saved sample scope and predicates

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在打开前核对视图将查询哪个版本、子集、划分和哪组条件。

Inspect version, subset, split and predicates before opening a view.

**展示格式与交互表现 / Display and behavior**

逐行给出范围、筛选摘要和表格或画廊方式；全部划分不能误显示为某个划分名。

Show scope, query summary and table or gallery mode. Represent all splits explicitly rather than naming a single split.

**数据来源与计算口径 / Source and calculation**

从保存时的范围、查询与展示配置读取，不能用当前页面尚未保存的修改覆盖预览。

Read saved scope, query and presentation; unsaved page changes do not overwrite the preview.

**关联需求 / Related requirements**

- BRW-VIEWINFO-01 · 已保存视图的标识信息 / Saved view identity and attribution [上游数据 / Data source]：依据所选视图身份定位它自己的查询。 / Resolve the stored query using the selected view’s identity.

### BRW-VIEWINFO-03 · 视图管理中的逐行动作 / Actions for a saved view

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分恢复此视图的浏览条件与删除这份已保存配置。

Distinguish reopening the view’s browse configuration from deleting that saved configuration.

**展示格式与交互表现 / Display and behavior**

打开应用本行配置；删除须另行确认，并说明样本、原文件及其他视图继续保留。

Open applies this row’s settings. Deletion requires confirmation and preserves samples, original files and other views.

**数据来源与计算口径 / Source and calculation**

按视图标识确定操作对象；当该子集没有已保存视图时不显示虚构的行动作。

Resolve actions against the view identity and show no fictitious row actions for an empty subset.

**关联需求 / Related requirements**

- BRW-VIEWINFO-02 · 已保存的样本范围与查询 / Saved sample scope and predicates [上游数据 / Data source]：打开视图会重新应用此行保存的查询范围。 / Opening a view reapplies the scope and predicates saved in its row.

### BRW-BYOK-01 · 决定是否使用客户自己的模型凭证 / Choose customer-provided model billing

表单配置 / Form field

**配置项说明 / Configuration**

区分使用空间购买的点数与使用客户已授权的厂商凭证执行模型任务。

Distinguish workspace credit usage from a model run billed through the customer’s authorized provider account.

**输入校验与联动规则 / Validation and dependencies**

切换后立即使旧报价确认失效；客户凭证可用时显示由厂商结算，不能把零平台点数说成模型免费。

Invalidate prior quote confirmation on a switch. When customer credentials are usable, show provider billing; zero platform credits does not mean free inference.

**写入字段定义 / Stored field**

任务记录保存结算来源和凭证引用，不把密钥写进运行参数或报价回执。

Persist the billing source and a credential reference on the run, never a raw key in run parameters or quote receipts.

**关联需求 / Related requirements**

- BRW-DECISION-12 · 试跑策展问题并估算全量用量 / Trial the questionnaire and estimate full-run usage [口径联动 / Related behavior]：策展试跑前必须按实际选定的结算来源重新报价。 / A curation trial requires a quote for its selected billing source.

### BRW-PREKEEP-01 · 预标注结果如何保存 / How prelabel results are retained

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在选择输入时说明新的预测将附着于原样本，不会替换导入字段或旧标注。

Explain during input selection that a new prediction attaches to the original sample without replacing its imported fields or prior labels.

**展示格式与交互表现 / Display and behavior**

明确显示保留原数据与既有结果；同一素材重复运行时保留各运行产物以便对照。

State that originals and prior results remain available. Repeated runs on a source retain separate results for comparison.

**数据来源与计算口径 / Source and calculation**

结果按运行标识、样本身份和输入字段关联；时间切分任务保存片段引用，不覆写源媒体。

Link results by run, sample and input field. Temporal segmentation stores segment references without rewriting source media.

**关联需求 / Related requirements**

- RUN-PRE-06 · 分析某次预标注结果 / Analyze one pre-labeling run [口径联动 / Related behavior]：独立保存的结果可按对应运行打开分析。 / Separately retained results can be analyzed by their originating run.

### BRW-PRENEXT-01 · 校验配置并继续预标注向导 / Validate the current prelabel step and continue

入口动作 / Entry action

**功能说明 / Purpose**

在进入下一步前发现缺失的输入、本体、结果定义或模型执行条件。

Catch missing inputs, ontology, result definition or model execution requirements before proceeding.

**入口状态与点击交互 / Availability and activation**

逐步校验本页必填项，未通过时停留并说明原因。通过只切换步骤并保留配置，不立即调用模型或扣款。

Validate the current step and explain any blocker in place. A successful step preserves configuration and proceeds without inference or billing.

**关联需求 / Related requirements**

- BRW-PREKEEP-01 · 预标注结果如何保存 / How prelabel results are retained [口径联动 / Related behavior]：用户确认输入时可同时核对结果是否保留原件。 / Input review includes checking how originals and results will be retained.

### RUN-PREOPS-01 · 预标注记录的运行与分析入口 / Run and analysis actions in prelabel history

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让使用者从同一次预标注记录分别核对执行详情或分析已写入的预测结果。

From a single prelabel record, inspect execution details or analyze its stored predictions.

**展示格式与交互表现 / Display and behavior**

查看运行定位本行任务；结果已产出时可打开统计。尚无结果不应展示空统计为已完成。

Open run targets this row’s task. Offer statistics for produced results; an empty analysis is not evidence of completion.

**数据来源与计算口径 / Source and calculation**

按运行标识关联输入快照、处理状态和对应结果集，不能混入同名的其他运行。

Resolve input snapshot, processing state and result set by run identity, excluding other runs with the same name.

**关联需求 / Related requirements**

- RUN-PRE-06 · 分析某次预标注结果 / Analyze one pre-labeling run [触发目标 / Opens]：统计入口必须分析这条运行独立产生的结果。 / Statistics must analyze results produced by this specific run.

### IMP-HISTORY-01 · 打开数据集导入历史 / Open import history for this dataset

入口动作 / Entry action

**功能说明 / Purpose**

让执行导入的人确认之前提交的是哪一批、当前进度如何，以及哪些输入没能写入。

Let the importer identify earlier batches, inspect progress and locate inputs that were not written.

**入口状态与点击交互 / Availability and activation**

只列当前数据集内的导入任务。点开历史不重复读取来源，也不把正在编辑的配置提交为任务。

List import jobs for this dataset only. Opening history neither rereads the source nor submits unfinished configuration.

**关联需求 / Related requirements**

- IMP-HISTORY-05 · 查看单次导入回执 / Inspect a single import receipt [触发目标 / Opens]：历史行内的详情可追查一批数据的处理结果。 / Follow a history row to inspect the outcome of a particular batch.

### IMP-EXIT-01 · 离开导入并返回数据集 / Leave import and return to the dataset

入口动作 / Entry action

**功能说明 / Purpose**

完成核对后回到发起导入的位置，避免用户丢失原来的数据集或目录上下文。

Return to the launch location after review without losing the original dataset or catalog context.

**入口状态与点击交互 / Availability and activation**

未提交且已选入记录或仍在准备时，先确认是否离开；已有任务不因离开而取消。没有待处理输入时直接返回。

Confirm before leaving if inputs are prepared or still loading but no job was submitted. Leave directly otherwise; exiting does not cancel a submitted job.

**关联需求 / Related requirements**

- IMP-HISTORY-01 · 打开数据集导入历史 / Open import history for this dataset [口径联动 / Related behavior]：离开后仍能在历史中查到已经提交的任务。 / Submitted imports remain accessible through history after leaving.

### IMP-GUIDE-01 · 查看程序化导入说明 / Read the programmatic import guide

入口动作 / Entry action

**功能说明 / Purpose**

为批量或定时导入提供与手工选文件不同的接入路径，便于开发者准备授权与输入清单。

Give developers preparing batch or scheduled ingestion an alternative to picking files manually.

**入口状态与点击交互 / Availability and activation**

从来源选择步打开说明页。阅读或复制调用示例不表示已授权，也不会产生新的导入运行。

Open the guide from source selection. Reading or copying an example grants no permissions and does not create an import run.

**关联需求 / Related requirements**

- IMP-SRC-01 · 从本地选择导入来源 / Use local files as the import source [口径联动 / Related behavior]：需要手工检查文件时可回到本地来源入口。 / Operators needing file inspection can return to the local source option.

### IMP-HISTORY-02 · 导入任务名称与来源 / Import identity and source

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

同一文件可能导入多次；用任务名称和唯一标识辨别具体批次，再核对当时的来源名称。

A file can be imported repeatedly. Distinguish batches by job name and unique identifier, then compare source names.

**展示格式与交互表现 / Display and behavior**

主行显示名称，下方显示任务标识和已记录的文件名；来源未保留时说明缺失，不推断一个文件名。

Show the job name above its identifier and the captured file name. Indicate missing provenance instead of guessing a filename.

**数据来源与计算口径 / Source and calculation**

从该次提交的导入记录读取，后续重命名源文件不应改写旧记录。

Read the submitted import record. A subsequent file rename must not rewrite provenance on older jobs.

**关联需求 / Related requirements**

- IMP-HISTORY-05 · 查看单次导入回执 / Inspect a single import receipt [触发目标 / Opens]：同名任务通过行内标识打开各自的回执。 / Open each receipt by row identifier even when names match.

### IMP-HISTORY-03 · 导入执行状态 / Import execution state

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分尚在排队、正在执行和已产生最终结果的导入批次，避免重复提交。

Distinguish queued, executing and settled import batches to avoid accidental resubmission.

**展示格式与交互表现 / Display and behavior**

运行中若已有进度则并列显示执行阶段和百分比；没有进度时只显示状态，不把缺值补成完成。

Show the phase and percentage together when progress is available. With no progress report show the state alone.

**数据来源与计算口径 / Source and calculation**

状态及进度来自同一任务最近一次处理回执；已处理数包含被拒绝的输入，不能替代写入成功数。

Use the latest execution update for that job. Processed inputs can include rejected records and cannot stand in for successful writes.

**关联需求 / Related requirements**

- IMP-HISTORY-04 · 导入处理数量 / Import outcome counts [口径联动 / Related behavior]：状态结束后仍须用处理数量区分成功和跳过。 / Inspect outcome counts even after a job reaches a terminal state.

### IMP-HISTORY-04 · 导入处理数量 / Import outcome counts

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

量化本批写入规模，区分没有写入的来源记录与已成功进入数据集的记录。

Quantify writes for the batch and distinguish unwritten source entries from records added to the dataset.

**展示格式与交互表现 / Display and behavior**

普通批次显示成功数和本批输入总数；数据湖同步单列写入和跳过，两者均明确标注单位。

Show successful writes and submitted input count for standard imports. For lake synchronization label writes and skips separately.

**数据来源与计算口径 / Source and calculation**

成功数只取已提交写入的记录；跳过数来自同步回执。不得把跳过加进成功数或当作格式错误。

Count committed records as successes. Read skips from the synchronization receipt; never count a skip as a write or automatically classify it as malformed.

**关联需求 / Related requirements**

- IMP-HISTORY-05 · 查看单次导入回执 / Inspect a single import receipt [口径联动 / Related behavior]：出现数量差异时从此批次详情追查输入处理原因。 / Use the batch receipt to investigate discrepancies in counts.

### IMP-HISTORY-05 · 查看单次导入回执 / Inspect a single import receipt

入口动作 / Entry action

**功能说明 / Purpose**

从记录打开一个确定的导入任务，查看来源和处理结果而不重新执行它。

Open a particular import job to inspect its source and outcome without running it again.

**入口状态与点击交互 / Availability and activation**

点击任务名称或该行的查看详情都应传递同一任务标识；运行中进入进度，结束后进入结果。

The job name and its Details action must pass the same identifier. Show progress for an active job and its result after completion.

**关联需求 / Related requirements**

- IMP-HISTORY-03 · 导入执行状态 / Import execution state [上游数据 / Data source]：回执首先根据所选任务的状态决定展示进度还是结果。 / The selected job state determines whether the receipt shows progress or results.

### IMP-NEW-01 · 从历史发起新导入 / Start a fresh import from history

入口动作 / Entry action

**功能说明 / Purpose**

导完一批后开始准备另一批，保留原任务回执供其他人核对。

Prepare another batch after an import while keeping the earlier receipt available for review.

**入口状态与点击交互 / Availability and activation**

回到来源步骤并清除前一批的来源选择、回放标记和临时配置；等用户选择输入并正式提交后才创建新任务。

Return to source selection and clear previous source, replay flags and transient settings. Create a job only after new inputs are selected and submitted.

**关联需求 / Related requirements**

- IMP-SRC-01 · 从本地选择导入来源 / Use local files as the import source [触发目标 / Opens]：新的准备流程从选择本地文件或其他来源开始。 / New intake begins with local files or another selected source.

### IMP-ORGANIZE-01 · 决定来源文件如何组成样本 / Choose how files become samples

表单配置 / Form field

**配置项说明 / Configuration**

区分每个文件各成一条、多个文件配成一条，以及按已知身份补充已有样本。

Distinguish one sample per file, several paired files per sample and attachment to an existing sample identity.

**输入校验与联动规则 / Validation and dependencies**

只有文件型输入需要选择；结构化清单直接按记录解析。补充已有样本需有可匹配的目标子集，不能隐式改为创建新身份。

Offer for file inputs; structured manifests are read as records. Appending needs a target subset and must not silently create identities for unmatched files.

**写入字段定义 / Stored field**

在导入准备配置保存组织方式。它决定成员构造方法，不等同于目标版本的写入策略。

Store the organization mode in import preparation. It determines row construction, separately from the target version’s write strategy.

**关联需求 / Related requirements**

- IMP-PAIR-01 · 指定跨文件配对规则 / Choose a cross-file pairing rule [口径联动 / Related behavior]：选择显式配对后才需要定义跨文件分组规则。 / Explicit pairing requires a rule for grouping files.

### IMP-PAIR-01 · 指定跨文件配对规则 / Choose a cross-file pairing rule

表单配置 / Form field

**配置项说明 / Configuration**

确定哪些图片、字幕或其他文件属于同一个逻辑样本，避免仅凭上传顺序拼接。

Determine which images, captions or other files belong to the same logical sample without relying on upload order.

**输入校验与联动规则 / Validation and dependencies**

支持按文件主干、目录、捕获键或已提供的清单配对；没有配对清单时不提供该选项。改变规则立即重算缺配与冲突。

Offer filename stem, directory, captured key or a supplied manifest. Hide the manifest choice without a manifest and recompute missing and conflicting matches on change.

**写入字段定义 / Stored field**

保存规则类型及其参数；同一配对键形成候选样本，再按来源字段映射填入各列。

Persist the rule and its parameters. One key forms a candidate sample and source mappings determine which fields receive each file.

**关联需求 / Related requirements**

- IMP-MAPPING-01 · 把一类来源文件映射到样本字段 / Map a file group to a sample field [口径联动 / Related behavior]：配对规则决定哪几个文件同属一条，字段映射决定它们分别写到哪一列。 / The rule decides which files share a sample; mappings decide which columns they populate.

### IMP-MAPPING-01 · 把一类来源文件映射到样本字段 / Map a file group to a sample field

表单配置 / Form field

**配置项说明 / Configuration**

把按扩展名或文件名后缀分出的来源材料放入明确的字段，如图片和对应文本分别归列。

Map a source group identified by extension or suffix to a particular column, keeping images and associated text separate.

**输入校验与联动规则 / Validation and dependencies**

要求来源组有非空字段名；同一配对键的多个文件映射到同一字段时标出冲突，不能悄悄覆盖。

Require a nonblank field for each group. Flag multiple files targeting one field under the same key instead of silently overwriting.

**写入字段定义 / Stored field**

保存来源组到字段名的映射。此步建立候选行，后续字段确认再决定目标类型与可写规则。

Persist source-group-to-field mapping. This step assembles candidate rows; target typing and write rules are confirmed afterward.

**关联需求 / Related requirements**

- IMP-COLLIDE-01 · 同键同字段冲突数 / Conflicting key-and-field assignments [口径联动 / Related behavior]：映射重叠会增加同键同字段冲突数。 / Overlapping mappings can produce same-key, same-field collisions.

### IMP-PREVIEW-01 · 只查看缺配或冲突的组合 / Show only incomplete or conflicting pairs

筛选与视图 / Filter or view

**功能说明 / Purpose**

在配对预览中优先定位需要修复的组合，不必逐条查看完整样本。

Focus the preview on groups needing repair instead of reviewing every complete sample.

**选项规则与联动交互 / Options and behavior**

勾选仅收窄预览行，不能排除实际准备导入的完整样本，也不改变统计分母；取消恢复当前预览。

Limit the preview only. Do not exclude complete rows from import or change count denominators. Clear the option to restore the preview.

**关联需求 / Related requirements**

- IMP-MISSING-01 · 处理配对样本缺失的字段 / Handle missing fields in paired samples [口径联动 / Related behavior]：若要实际跳过缺配样本，需要明确改变缺字段处理策略。 / Actually skipping incomplete samples requires changing the missing-field policy.

### IMP-PAIRKEY-01 · 预览中的配对键 / Pairing key in the preview

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标识按所选规则被放在同一候选行的材料，帮助维护者查明哪些文件本应或不应配对。

Identify materials grouped on one candidate row and investigate unintended pairings or separations.

**展示格式与交互表现 / Display and behavior**

每组显示规则提取的键；这是配对依据，不等于正式样本标识，后续改规则时键和分组都可能变化。

Display the key produced by the rule. It is not the final sample identifier and may change along with grouping when the rule changes.

**数据来源与计算口径 / Source and calculation**

使用文件路径、文件主干、捕获值或清单行生成的分组键，不以预览行序充当键。

Use the group key from the path, stem, captured value or manifest entry rather than the preview row number.

**关联需求 / Related requirements**

- IMP-PAIR-01 · 指定跨文件配对规则 / Choose a cross-file pairing rule [上游数据 / Data source]：选择的配对规则决定该键的提取口径。 / The selected pairing rule defines how this key is derived.

### IMP-PAIRIMAGE-01 · 核对配对行的图像材料 / Inspect the image in a paired row

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

检查归入图像列的文件是否与同一行说明匹配，以识别错误配对。

Inspect the file assigned to the image column against the description in the same row to catch mismatches.

**展示格式与交互表现 / Display and behavior**

可预览时显示缩略图，保留所属字段；未提供时显示空值。缩略图不替换原文件字节。

Show a thumbnail when previewable and retain its field context. Mark missing inputs explicitly. Thumbnails do not replace original file bytes.

**数据来源与计算口径 / Source and calculation**

按同一配对键读取映射到图像列的来源内容，不跨行寻找一张替代图像。

Read the source assigned to the image field for this exact pairing key without substituting an image from another row.

**关联需求 / Related requirements**

- IMP-PAIRKEY-01 · 预览中的配对键 / Pairing key in the preview [上游数据 / Data source]：图像和配文只有来自同一分组键才能在一行对照。 / Image and caption must share a grouping key to be compared on one row.

### IMP-PAIRTEXT-01 · 核对配对行的配文 / Inspect a caption in a paired row

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

检查对应说明是否描述当前图像，也能发现图像存在但未提供配文的样本。

Check whether the text describes the paired image and find images lacking a caption.

**展示格式与交互表现 / Display and behavior**

显示来源文本的简短预览，缺配时显示无值；过长文本可截断预览，不得截断即将写入的原文。

Show a short source-text preview and indicate missing values. Preview truncation must not truncate the text prepared for import.

**数据来源与计算口径 / Source and calculation**

从相同配对键的配文字段取值，不复用相邻行的说明或用文件名造句。

Read the caption field for the same pairing key; never borrow neighboring text or synthesize captions from filenames.

**关联需求 / Related requirements**

- IMP-PARTIAL-01 · 缺少部分字段的配对组数 / Incomplete pairing groups [口径联动 / Related behavior]：配文缺失是缺字段组的一个具体来源。 / A missing caption can make a pairing group incomplete.

### IMP-PAIRSTATE-01 · 配对预览的行状态 / Pairing outcome for a preview row

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分已配齐、缺少字段和重复键冲突，供导入者逐组决定如何处理。

Distinguish complete, incomplete and conflicting groups so an importer can decide how each should be handled.

**展示格式与交互表现 / Display and behavior**

阻断冲突优先显示，其次列出缺少的字段名；配齐不表示已经通过目标字段类型校验或已经写入。

Show blocking conflicts first, then names of missing fields. Complete pairing does not mean target types are valid or writes have occurred.

**数据来源与计算口径 / Source and calculation**

从该分组的冲突标识与预期字段差集得出；范围是一个配对键，不能由全批成功率推测单行状态。

Derive from this group’s conflict flag and missing expected fields. Never infer the outcome for a key from the batch success rate.

**关联需求 / Related requirements**

- IMP-MISSING-01 · 处理配对样本缺失的字段 / Handle missing fields in paired samples [口径联动 / Related behavior]：缺字段行下一步是否保留取决于处理策略。 / The missing-field policy determines whether incomplete rows continue.

### IMP-COMPLETE-01 · 完整配对组数 / Number of field-complete groups

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

统计所有预期来源字段都有材料的分组，而非已写入目标数据集的样本量。

Count groups containing materials for all expected source fields before any write to the dataset.

**展示格式与交互表现 / Display and behavior**

按组显示条数，零表示没有配齐的组。字段齐全仍可能存在同一字段的多文件冲突，须另看冲突项。

Report a group count, including zero. A field-complete group may still have multiple files in one field; check conflict counts separately.

**数据来源与计算口径 / Source and calculation**

每个分组键若没有缺失预期字段则计一条，与预览显示了多少行无关。

Count one per grouping key with no missing expected fields, independently of the preview limit.

**关联需求 / Related requirements**

- IMP-COLLIDE-01 · 同键同字段冲突数 / Conflicting key-and-field assignments [口径联动 / Related behavior]：材料齐全与材料唯一属于两个独立检查。 / Completeness and uniqueness of materials are independent checks.

### IMP-PARTIAL-01 · 缺少部分字段的配对组数 / Incomplete pairing groups

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

量化已识别配对键但仍缺材料的组，帮助估计需要补文件的工作量。

Quantify groups with a recognized key but missing materials to estimate remediation effort.

**展示格式与交互表现 / Display and behavior**

每组只记一条，即使缺多个字段；选择跳过也应保留缺配统计以解释排除量。

Count each group once even if several fields are missing. Keep the count when incomplete groups are skipped to explain exclusions.

**数据来源与计算口径 / Source and calculation**

逐键比较本组实际字段与预期字段，差集非空即计数；不能用无配对键的单文件数量替代。

Compare actual and expected fields by key and count a nonempty difference. Files without a key are a separate population.

**关联需求 / Related requirements**

- IMP-MISSING-01 · 处理配对样本缺失的字段 / Handle missing fields in paired samples [口径联动 / Related behavior]：跳过缺配组时该数量可用于解释候选行减少。 / This count helps explain a smaller candidate population under skip policy.

### IMP-UNPAIRED-01 · 无法参与配对的文件数 / Unpaired source files

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

找出未能提取有效键或未被配对清单引用的原始文件，区别于已经成组但缺列的样本。

Identify input files without a usable key or manifest reference, distinct from formed groups missing fields.

**展示格式与交互表现 / Display and behavior**

以文件数而不是样本数展示；即使后续选择各自成条，仍可核对此次无法配对的文件规模。

Use file units, not sample units. Preserve the unpaired count even if those files later become standalone samples.

**数据来源与计算口径 / Source and calculation**

从配对规则未命中的来源集合计数；清单模式按实际列入清单的文件路径核对。

Count source files not matched by the rule. For manifests reconcile supplied file paths with entries actually referenced.

**关联需求 / Related requirements**

- IMP-ORPHAN-01 · 处理未配对的文件 / Handle files with no pairing match [口径联动 / Related behavior]：处理策略决定这些文件是跳过还是独立成条。 / The handling policy decides whether these files are skipped or become standalone rows.

### IMP-COLLIDE-01 · 同键同字段冲突数 / Conflicting key-and-field assignments

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

识别多个文件争用同一个候选行字段的情况，防止覆盖造成材料丢失。

Find multiple files competing for the same candidate field so material is not lost through overwrites.

**展示格式与交互表现 / Display and behavior**

以冲突位置数展示，同一位置三个文件仍为一处；即使选择首个或列表，也保留原始冲突统计。

Count conflicting positions, not excess files. Three files at one position are one conflict. Retain the count under first-file or list handling.

**数据来源与计算口径 / Source and calculation**

按配对键和目标字段联合分组，来源文件多于一个的位置计一处；与缺配组数不能直接相加。

Group jointly by pairing key and target field and count positions containing multiple files. Do not add this count to incomplete groups.

**关联需求 / Related requirements**

- IMP-MAPPING-01 · 把一类来源文件映射到样本字段 / Map a file group to a sample field [上游数据 / Data source]：冲突出现在映射到同一字段的多份来源材料上。 / Conflicts arise where multiple source materials map to the same field.

### IMP-MISSING-01 · 处理配对样本缺失的字段 / Handle missing fields in paired samples

表单配置 / Form field

**配置项说明 / Configuration**

决定保留不完整但仍有价值的样本，还是仅将字段齐备的行交给后续导入。

Choose whether to retain useful incomplete samples or continue only with field-complete groups.

**输入校验与联动规则 / Validation and dependencies**

保留时缺失列为空，不填造内容；跳过时整组不进入下一步。两种处理均不能隐去原始缺配计数。

Keep missing fields empty when retaining a group; skipping removes the whole group from the next step. Both policies retain the original incomplete count.

**写入字段定义 / Stored field**

保存缺配策略并据此构造候选成员清单，不影响无配对键文件的独立处理策略。

Store the incomplete-group policy and apply it to the candidate manifest, separately from handling unkeyed files.

**关联需求 / Related requirements**

- IMP-PARTIAL-01 · 缺少部分字段的配对组数 / Incomplete pairing groups [上游数据 / Data source]：该策略只作用于已经成组但缺少预期字段的样本。 / This policy applies only to recognized groups missing expected fields.

### IMP-ORPHAN-01 · 处理未配对的文件 / Handle files with no pairing match

表单配置 / Form field

**配置项说明 / Configuration**

明确无法配对的来源是否仍有独立样本价值，避免无声丢弃或硬塞入错误组合。

Decide whether unmatched files are useful on their own instead of silently dropping them or forcing a false pairing.

**输入校验与联动规则 / Validation and dependencies**

非清单配对可选跳过或独立成条。独立成条时保留该文件自身映射，不从其他样本补齐字段。

Outside manifest pairing, skip or form a standalone row. A standalone row keeps its own file mapping without filling fields from other groups.

**写入字段定义 / Stored field**

将未配对文件策略写入本批组织配置；按该策略单独追加候选行，不更改已配齐组的身份。

Store the unpaired-file policy in batch organization settings. Append standalone candidates separately without changing complete groups.

**关联需求 / Related requirements**

- IMP-UNPAIRED-01 · 无法参与配对的文件数 / Unpaired source files [上游数据 / Data source]：只有未能被配对规则归组的来源文件受此策略影响。 / Only source files outside recognized pairing groups are affected.

### RUN-LAYER-01 · 从结果分析返回预标注记录 / Return to the pre-label ledger

入口动作 / Entry action

**功能说明 / Purpose**

结束单层统计，回到预标注记录比较另一批结果的任务类型、状态或处理规模。

Leave analysis of one layer to compare task types, states or processed volume in the pre-label ledger.

**入口状态与点击交互 / Availability and activation**

保留当前数据集定位；分析中的类别和置信度条件不充当历史任务筛选，也不覆盖已写入结果。

Retain the dataset context. Class and confidence filters do not become history filters or overwrite outputs.

**关联需求 / Related requirements**

- RUN-PRE-06 · 分析某次预标注结果 / Analyze one pre-labeling run [口径联动 / Related behavior]：可从另一行进入与该运行对应的结果分析。 / Another ledger row opens analysis for its corresponding execution.

### RUN-LAYER-02 · 选择标注结果来源 / Choose an annotation result source

筛选与视图 / Filter or view

**功能说明 / Purpose**

让复核者明确正在统计哪次模型试算或哪一列已有标注，避免混合覆盖相同样本的不同结果。

Identify the exact inference run or existing annotation field under review without mixing layers that cover the same samples.

**选项规则与联动交互 / Options and behavior**

按来源标识切换并清除旧层的类别、属性和置信度选择；仅列当前版本、子集可读取的层。

Switch by source identifier and clear class, attribute and confidence choices from the previous layer. List only readable layers for the version and subset.

**查询过滤规则 / Query semantics**

覆盖分母始终沿用所选来源的输入清单；后续实例筛选单独计算命中数。

Use the input manifest of the selected source for coverage. Calculate filtered instance and sample hits separately.

**关联需求 / Related requirements**

- RUN-COUNT-01 · 范围样本总数 / Samples in scope [上游数据 / Data source]：更换来源后必须读取该来源自己的固定输入数。 / A source change requires its own frozen input count.

### RUN-SLICE-01 · 限定需要分析的标注类别 / Restrict analysis to a class

筛选与视图 / Filter or view

**功能说明 / Purpose**

在同一结果层内只看指定类型的目标，便于检查某一类的属性与置信度。

Inspect attributes and confidence for one type of target within the selected annotation layer.

**选项规则与联动交互 / Options and behavior**

按类别标识匹配实例；更换类别时移除旧类别的属性条件，保留划分等独立条件。空选项恢复全部类别。

Match instances by class identifier. Drop attributes tied to the previous class, retain independent constraints such as split, and allow all classes.

**关联需求 / Related requirements**

- RUN-LAYER-02 · 选择标注结果来源 / Choose an annotation result source [上游数据 / Data source]：类别候选必须取自正在分析的结果来源。 / Class choices must belong to the active annotation layer.

### RUN-SLICE-02 · 按样本划分核对标注结果 / Inspect annotations by sample split

筛选与视图 / Filter or view

**功能说明 / Purpose**

将当前层的实例限制在训练、验证或测试成员内，以免把不同用途的数据混在同一分布中。

Limit layer instances to training, validation or test members so distributions do not mix different dataset purposes.

**选项规则与联动交互 / Options and behavior**

只列来源记录中实际存在的划分；实例继承各自所属样本的划分。取消选择后保留其他实例条件。

Offer only splits present in the source records. Inherit split membership from each instance’s sample and keep other criteria when cleared.

**关联需求 / Related requirements**

- RUN-LAYER-02 · 选择标注结果来源 / Choose an annotation result source [上游数据 / Data source]：分组所用的划分属于来源运行记录的范围。 / Split membership belongs to the scope recorded for the source run.

### RUN-SCORE-01 · 设置标注置信度下限 / Set a minimum annotation confidence

筛选与视图 / Filter or view

**功能说明 / Purpose**

只复核分数达到指定可靠程度的实例，例如排查高置信的错误判断。

Review instances at or above a specified score, for example to investigate confident mistakes.

**选项规则与联动交互 / Options and behavior**

输入零至一的数值，含下界；留空不设下限。填写后无置信度的实例不命中，零分仍是有效分数。

Accept a value from zero to one inclusive. Blank means no minimum. Exclude missing scores when set, while treating zero as a valid score.

**关联需求 / Related requirements**

- RUN-SCORE-02 · 设置标注置信度上限 / Set a maximum annotation confidence [口径联动 / Related behavior]：上下限共同限定同一实例分数，区间内两个端点均可命中。 / Both bounds apply to the same instance score and include their endpoints.

### RUN-SCORE-02 · 设置标注置信度上限 / Set a maximum annotation confidence

筛选与视图 / Filter or view

**功能说明 / Purpose**

隔离较低置信度的输出，检查需要人工复核的临界预测。

Isolate low-confidence outputs and inspect borderline predictions that may need human review.

**选项规则与联动交互 / Options and behavior**

上限在零至一之间，等于上限时保留。留空后取消上限；同时设置下限时只保留同时满足两个条件的实例。

Include scores equal to the upper bound within zero to one. Clearing the bound removes it; apply both tests if a lower bound is also present.

**关联需求 / Related requirements**

- RUN-SCORE-01 · 设置标注置信度下限 / Set a minimum annotation confidence [口径联动 / Related behavior]：与下限组合才能精确复核一个指定的置信区间。 / Combine the minimum and maximum to review a particular score interval.

### RUN-RESET-01 · 重置结果分析筛选 / Reset annotation analysis filters

入口动作 / Entry action

**功能说明 / Purpose**

让分析者在连续下钻后重新取得所选结果层的总体分布。

Return to the full distribution for the chosen layer after a series of drilldowns.

**入口状态与点击交互 / Availability and activation**

一次清除类别、属性、划分、置信度等当前条件；保留结果层和版本。没有条件时禁用，不重复执行模型。

Clear class, attribute, split, confidence and other active criteria together. Keep the layer and version. Disable with no filters and never repeat inference.

**关联需求 / Related requirements**

- RUN-LAYER-02 · 选择标注结果来源 / Choose an annotation result source [口径联动 / Related behavior]：恢复总体分布时仍以当前层为口径。 / The restored distribution still uses the selected layer.

### RUN-HITS-01 · 在数据浏览中复核命中样本 / Review matching samples in Browse

入口动作 / Entry action

**功能说明 / Purpose**

把实例级统计落到可逐条检查的样本，使复核者能定位原图、文本或预测对象。

Turn instance-level statistics into reviewable samples with access to the original image, text or predicted object.

**入口状态与点击交互 / Availability and activation**

携带来源层、版本、子集、划分、去重样本名单及每条首个匹配实例；清除不相干的旧查询和选择，零命中不回退为全量。

Carry layer, version, subset, split, deduplicated sample IDs and the first matching instance per sample. Clear stale queries and selections. Zero hits must not expand to all samples.

**关联需求 / Related requirements**

- OVW-TAB-02 · 浏览版本中的样本 / Browse the samples in a version [触发目标 / Opens]：目标是原数据集的浏览视图，并按传入名单限定行。 / Open Browse for the same dataset restricted to the supplied sample list.

### RUN-STATS-01 · 查看或导出聚合统计 / Inspect or export aggregate statistics

入口动作 / Entry action

**功能说明 / Purpose**

提供一份可复算的聚合结果，供研发确认当前数字来自哪个层、什么时间和哪些过滤条件。

Provide a reproducible aggregate so reviewers can identify its layer, generation time and applied filters.

**入口状态与点击交互 / Availability and activation**

打开统计预览，包含格式版本、来源范围、覆盖、类别、属性和交叉计数；复制或下载时沿用这份预览，不混入其他运行。

Show a preview containing schema version, scope, coverage, classes, attributes and cross-tab counts. Copy or download that same preview without mixing in another run.

**关联需求 / Related requirements**

- RUN-FACTS-01 · 导出命中标注实例明细 / Export matching annotation instances [口径联动 / Related behavior]：需要追溯聚合中的单个目标时应查看实例明细。 / Use the instance-level export to trace individual targets behind an aggregate.

### RUN-FACTS-01 · 导出命中标注实例明细 / Export matching annotation instances

入口动作 / Entry action

**功能说明 / Purpose**

为复核和二次分析交付逐实例记录，避免下游将一个样本内的多个对象折叠为一项。

Deliver one record per matching instance so downstream reviewers do not collapse multiple objects in a sample into one.

**入口状态与点击交互 / Availability and activation**

以所选来源命名 JSONL 文件；每行保留样本、实例与结果层标识以及对应类别、属性等事实。没有命中时交付零行，不写入占位对象。

Name the JSONL file for the active source. Each line carries sample, instance and layer identifiers plus class and available facts. Export zero lines for zero hits.

**关联需求 / Related requirements**

- RUN-STATS-01 · 查看或导出聚合统计 / Inspect or export aggregate statistics [口径联动 / Related behavior]：明细按相同筛选聚合，应能复核统计文件中的命中数。 / Aggregating these facts under the same filters must reconcile with the statistics export.

### RUN-ANSWER-01 · 按样本分类答案下钻 / Drill down by a sample classification answer

筛选与视图 / Filter or view

**功能说明 / Purpose**

从一个分类问题的答案分布定位特定回答，例如只复核意图被标为退款咨询的样本。

Navigate from the answer distribution for one question to samples with a particular answer, such as refund inquiries.

**选项规则与联动交互 / Options and behavior**

每个答案显示去重样本数及其占已回答样本数的比例；同一多选问题的百分比之和可能超过百分之百。

Show distinct samples per answer divided by distinct samples answering the question. Multi-select percentages may sum to more than one hundred.

**查询过滤规则 / Query semantics**

点击先按问题和答案选中样本，再在其中应用实例条件；未回答的问题不作为任何具体答案。

Select samples by question and answer, then apply instance conditions within those samples. Missing answers never stand in for a specific response.

**关联需求 / Related requirements**

- RUN-HITS-01 · 在数据浏览中复核命中样本 / Review matching samples in Browse [口径联动 / Related behavior]：答案命中的样本清单可继续进入浏览页复核。 / The samples matching an answer can be inspected in Browse.

### RUN-CROSS-01 · 交叉统计中的类别 / Class in an annotation cross-tab

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指出本组统计使用的对象类别或分类答案，帮助区分不同业务含义的计数。

Identify the object class or classification answer represented by the cell to distinguish counts with different meanings.

**展示格式与交互表现 / Display and behavior**

类别是组合键的一部分，须与同一行的划分或属性一起阅读；缺失值单独标出。

Read the class together with the split or attributes in the row. Show a missing key explicitly.

**数据来源与计算口径 / Source and calculation**

取筛选后实例携带的类别名称，与其他维度共同分组；同一类别可出现在多个不同的组合行。

Group filtered instances by their class name and the other dimensions. The same class can appear in several distinct rows.

**关联需求 / Related requirements**

- RUN-CROSS-03 · 交叉组内标注实例数 / Instance count in a cross-tab group [口径联动 / Related behavior]：每行目标个数只覆盖这一组类别与维度组合。 / The instance count belongs only to this combination of class and dimensions.

### RUN-CROSS-02 · 交叉统计中的划分 / Split in an annotation cross-tab

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标出组合对应的训练、验证或测试范围，支持核对不同划分中同类结果的差异。

Identify the training, validation or test partition in the group for comparisons of the same class across splits.

**展示格式与交互表现 / Display and behavior**

显示样本所属划分的可读名称；未登记时显示缺值，不能归入训练集或测试集。

Display a readable split label. Represent missing membership explicitly rather than assigning it to training or test.

**数据来源与计算口径 / Source and calculation**

从实例的样本上下文读取划分，按完整组合键分组；不按当前查看者选择临时改写原划分。

Read split membership from the sample context and group by the complete key. Viewer choices do not relabel original membership.

**关联需求 / Related requirements**

- RUN-SLICE-02 · 按样本划分核对标注结果 / Inspect annotations by sample split [上游数据 / Data source]：按划分筛选和交叉表分组使用相同的成员归属。 / The split filter and the cross-tab must use the same membership.

### RUN-CROSS-03 · 交叉组内标注实例数 / Instance count in a cross-tab group

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

回答满足一组条件的目标有多少个，保留同一样本中的多个不同标注。

Count targets satisfying a particular combination without collapsing distinct annotations in one sample.

**展示格式与交互表现 / Display and behavior**

以整数个数展示，在涉及样本数旁独立成列。一个样本有三个匹配框时本列增加三。

Show an integer beside the separate sample count. Three matching boxes in one sample contribute three here.

**数据来源与计算口径 / Source and calculation**

按当前筛选保留实例后，以行的完整维度值组合分组并统计记录条数。

After applying the active filters, group matching instance records by the complete dimension tuple and count records.

**关联需求 / Related requirements**

- RUN-CROSS-04 · 交叉组内去重样本数 / Distinct sample count in a cross-tab group [口径联动 / Related behavior]：对照去重样本数才能判断一条样本是否贡献了多个目标。 / Compare the distinct sample count to see whether samples contributed multiple targets.

### RUN-CROSS-04 · 交叉组内去重样本数 / Distinct sample count in a cross-tab group

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

量化需要逐条复核多少样本，与实例规模分开，方便估算人工核对工作量。

Measure how many separate samples require review, independently of the number of instances.

**展示格式与交互表现 / Display and behavior**

以条为单位，同一样本在本组合内多次命中只记一次；不可直接将各行相加作为全局去重总数。

Count each sample once within the group. Do not add row counts to obtain a globally deduplicated total.

**数据来源与计算口径 / Source and calculation**

对该组合所有命中实例的样本标识取不同值计数；同一样本可在不同行贡献不同实例。

Count distinct sample identifiers among matching instances in the group. A sample may contribute instances to more than one group.

**关联需求 / Related requirements**

- RUN-HITS-01 · 在数据浏览中复核命中样本 / Review matching samples in Browse [口径联动 / Related behavior]：浏览名单同样按样本身份去重，便于实际逐条复核。 / Browse uses distinct sample identities for practical record-by-record review.

### RUN-RECORDS-01 · 展开本运行逐条明细 / Expand individual run outcomes

入口动作 / Entry action

**功能说明 / Purpose**

在查看聚合分布时就地核对哪些输入成功、正常为空或执行失败。

Inspect which inputs succeeded, validly returned nothing or failed without leaving aggregate analysis.

**入口状态与点击交互 / Availability and activation**

仅具体运行提供展开和收起；直接读取的标注字段没有运行回执。收起保留原统计条件，不重新提交推理。

Offer expansion only for a run, since an annotation field alone has no execution receipt. Collapsing retains filters and does not resubmit inference.

**关联需求 / Related requirements**

- RUN-PRE-05 · 预标注状态及已处理规模 / Pre-label status and processed volume [上游数据 / Data source]：逐条回执是解释运行状态和处理规模的直接依据。 / Individual outcomes explain the run status and processed volume.

### BRW-RULE-01 · 展开字段筛选编辑器 / Open the field filter editor

入口动作 / Entry action

**功能说明 / Purpose**

在当前浏览范围内按原始字段、媒体属性或指定运行结果构造查询，检查关键词无法区分的样本。

Build a query over fields, media properties or a particular run within the current browsing scope.

**入口状态与点击交互 / Availability and activation**

展开时保留已有条件，尚无条件时提供一个空行。折叠只收起编辑区，不把未完成的条件用于当前样本表。

Preserve existing predicates when opened and start with one blank row if none exist. Collapsing never applies an unfinished predicate.

**关联需求 / Related requirements**

- BRW-RULE-10 · 应用字段筛选条件 / Apply the field expression [口径联动 / Related behavior]：实际替换样本表的查询需要明确应用条件。 / Replacing the live sample query requires an explicit apply action.

### BRW-RULE-02 · 设置条件之间的组合关系 / Choose how predicates combine

筛选与视图 / Filter or view

**功能说明 / Purpose**

表达样本必须同时符合多项要求，或只需符合任意一项，避免逐项筛选时误取交集。

Specify whether samples must meet every requirement or only one, avoiding an unintended intersection.

**选项规则与联动交互 / Options and behavior**

全部满足按交集，任一满足按并集；组内关系只影响该组。无条件时保留整个候选范围。选择先改变草稿预览。

Use intersection for All and union for Any. A group’s operator affects only its children; no predicates retain the candidate scope. Preview changes before applying.

**关联需求 / Related requirements**

- BRW-RULE-07 · 添加括号条件组 / Add a grouped expression [口径联动 / Related behavior]：需要不同组合关系共存时可用一层条件组。 / Use a condition group when different operators must coexist.

### BRW-RULE-03 · 为条件选择字段或结果层 / Choose a field or result layer for a predicate

筛选与视图 / Filter or view

**功能说明 / Purpose**

把比较限定到具体字段及来源，使两个同名预测列仍能分别查询。

Identify the field and source being compared so similarly named prediction layers remain distinguishable.

**选项规则与联动交互 / Options and behavior**

显示字段名称、来源和类型；改选后重置原运算符、取值和对象条件，采用新字段支持的运算符。候选不足时不猜测字段。

Display name, source and type. On change clear prior operands and object restrictions and choose an operator supported by the new field. Never guess an absent field.

**关联需求 / Related requirements**

- BRW-RULE-04 · 选择字段比较运算符 / Choose a field comparison operator [口径联动 / Related behavior]：字段类型决定下一步可以使用哪些比较方式。 / Field type determines the comparisons offered next.

### BRW-RULE-04 · 选择字段比较运算符 / Choose a field comparison operator

筛选与视图 / Filter or view

**功能说明 / Purpose**

区分精确匹配、区间以及是否缺值等不同检索意图；标注字段按满足约束的对象数比较。

Distinguish exact match, range and missing-value queries. For annotation fields compare the count of qualifying objects.

**选项规则与联动交互 / Options and behavior**

未选字段时禁用；切换运算符清空不再适用的取值。数值区间含两端，日期时间区间含开始、不含结束。

Disable until a field is chosen and clear incompatible operands when switching. Include both ends of numeric ranges; use start-inclusive, end-exclusive time ranges.

**关联需求 / Related requirements**

- BRW-RULE-05 · 填写条件取值与区间 / Supply a predicate value or range [口径联动 / Related behavior]：运算符决定是否需要填值、一个值还是两个区间端点。 / The operator determines whether no operand, one value or two bounds are needed.

### BRW-RULE-05 · 填写条件取值与区间 / Supply a predicate value or range

筛选与视图 / Filter or view

**功能说明 / Purpose**

指定字段实际要匹配的内容，例如某个布尔值、文本片段、数量或时间边界。

Specify the value to match, such as a Boolean, text fragment, count or time boundary.

**选项规则与联动交互 / Options and behavior**

按字段类型提供输入；对象数量为非负整数，区间需校验边界，日期按界面标明的时区录入。条件不完整时禁用应用。

Use a type-appropriate control. Require nonnegative integral object counts, validate range bounds and interpret time in the indicated zone. Block incomplete predicates.

**关联需求 / Related requirements**

- BRW-RULE-10 · 应用字段筛选条件 / Apply the field expression [口径联动 / Related behavior]：只有完整且合法的取值才可提交为样本查询。 / Only complete, valid operands can be committed to the sample query.

### BRW-RULE-06 · 添加一条查询条件 / Add a query predicate

入口动作 / Entry action

**功能说明 / Purpose**

在已有比较之外再检查一个维度，例如同时约束录音时长和转写状态。

Check another dimension in addition to existing comparisons, such as duration alongside transcription state.

**入口状态与点击交互 / Availability and activation**

在所选位置增加一行未配置条件，保留其他行和组合关系；新行完成之前不改变已应用的查询结果。

Append an empty predicate at the selected level while preserving its siblings and Boolean operator. Until completed, it does not change live results.

**关联需求 / Related requirements**

- BRW-RULE-03 · 为条件选择字段或结果层 / Choose a field or result layer for a predicate [触发目标 / Opens]：新增条件的第一步是选定待检查字段。 / The first choice for the new predicate is the field to inspect.

### BRW-RULE-07 · 添加括号条件组 / Add a grouped expression

入口动作 / Entry action

**功能说明 / Purpose**

支持表达“文本满足条件且标签取其一”等需要括号限定优先级的查询。

Support queries such as a text condition combined with any of several tags by specifying precedence.

**入口状态与点击交互 / Availability and activation**

在顶层建立一组，初始为任一满足并带一个空条件；组里只允许普通条件，不继续嵌套组。空组不可应用。

Create one top-level group with Any and a blank child. Permit ordinary predicates inside but no nested groups. Reject an empty group.

**关联需求 / Related requirements**

- BRW-RULE-02 · 设置条件之间的组合关系 / Choose how predicates combine [口径联动 / Related behavior]：先计算组内关系，再按外层关系合并结果。 / Evaluate the group before combining its result with outer siblings.

### BRW-RULE-08 · 移除草稿中的单条条件 / Remove a draft predicate

入口动作 / Entry action

**功能说明 / Purpose**

删除写错或已不需要的比较，同时保留同组其他判断。

Remove an incorrect or obsolete comparison without discarding sibling predicates.

**入口状态与点击交互 / Availability and activation**

只从当前草稿移除对应行；应用前已有查询保持不变。若删空一个组，需补入条件或删除该组。

Remove only that row from the draft. The applied query stays intact. An emptied group must be filled or removed before application.

**关联需求 / Related requirements**

- BRW-RULE-10 · 应用字段筛选条件 / Apply the field expression [口径联动 / Related behavior]：去除谓词后的命中范围需要显式应用才生效。 / The broadened or changed result scope takes effect only on apply.

### BRW-RULE-09 · 清空条件草稿 / Clear the draft expression

入口动作 / Entry action

**功能说明 / Purpose**

一次移掉编辑中的全部字段条件，便于重新组织查询或恢复未按字段过滤的结果。

Remove all draft predicates to rebuild a query or return to results without field constraints.

**入口状态与点击交互 / Availability and activation**

无草稿行时禁用；清空后预览回到当前关键词与范围命中的集合，确认应用前表格行保持不变。

Disable when no draft rows exist. Preview returns to the current search and scope; table rows remain unchanged until applied.

**关联需求 / Related requirements**

- BRW-RULE-11 · 取消字段条件编辑 / Cancel field predicate edits [口径联动 / Related behavior]：误清草稿后可取消编辑并找回上次生效的条件。 / Cancelling after an accidental clear restores the last applied query.

### BRW-RULE-10 · 应用字段筛选条件 / Apply the field expression

入口动作 / Entry action

**功能说明 / Purpose**

将检查过命中数的草稿用于样本浏览，让用户复核预览和实际行集一致。

Apply a previewed expression to sample browsing so the operator can reconcile the preview count with the live rows.

**入口状态与点击交互 / Availability and activation**

只在草稿有效且有修改时启用；按已选关系规范化条件，再与当前范围和关键词求交。保留原条件用于撤销。

Enable only for valid, changed drafts. Normalize predicates, apply the selected logic and intersect with scope and search. Retain the prior expression for undo.

**关联需求 / Related requirements**

- BRW-QUERY-03 · 执行当前检索 / Run the current search [口径联动 / Related behavior]：字段筛选与已经执行的检索同时限定可见样本。 / Both the applied text query and field expression constrain visible samples.

### BRW-RULE-11 · 取消字段条件编辑 / Cancel field predicate edits

入口动作 / Entry action

**功能说明 / Purpose**

让浏览者试算不同条件后放弃这一轮修改，继续使用之前的查询。

Let reviewers try different conditions and abandon the current edits while continuing with the original query.

**入口状态与点击交互 / Availability and activation**

还原上次生效的条件与组合关系，清除草稿提示并关闭编辑；取消不撤销更早已经提交的筛选。

Restore the last applied predicates and operator, clear the draft indicator and close the editor. Earlier committed queries remain intact.

**关联需求 / Related requirements**

- BRW-RULE-01 · 展开字段筛选编辑器 / Open the field filter editor [口径联动 / Related behavior]：重新打开编辑器时从仍生效的条件继续。 / Reopening the editor resumes from the predicates that remain in force.

### MIN-CHECK-01 · 预检输入总数 / Total input to preflight

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对正式任务将固定多少样本，防止把试跑条数当成任务范围。

Verify the size of the population to freeze for the job, distinct from the smaller trial size.

**展示格式与交互表现 / Display and behavior**

按条展示完整输入，与可执行、材料不合格和质检剔除三项并列，未指定模型不会把总数清零。

Display total samples alongside executable, material failures and quality exclusions. An unconfigured model does not reduce the scope to zero.

**数据来源与计算口径 / Source and calculation**

取当前范围、筛选结果或选择快照中的行数。选择快照的版本、子集或划分不再匹配时，要求重新选择。

Count rows in the chosen scope, filtered set or selection snapshot. Require a fresh selection if its version, subset or split no longer matches.

**关联需求 / Related requirements**

- MIN-CFG-02 · 挖掘数据范围 / Mining input scope [上游数据 / Data source]：预检使用在第一步选定的数据范围，而不是全空间样本量。 / Preflight uses the scope chosen in the first step, not the workspace population.

### MIN-CHECK-02 · 符合执行条件的样本数 / Samples eligible for execution

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

给出材料足够且通过质检门禁、实际能够评价的样本量。

Count samples with sufficient evaluation material that also pass the configured quality gate.

**展示格式与交互表现 / Display and behavior**

与完整输入分别显示。为零时不可试跑或提交，不能因为有完整输入就显示可以启动。

Show separately from total input. Disable trial and submission at zero even when the input scope itself is nonempty.

**数据来源与计算口径 / Source and calculation**

逐条检查任务所需输入、预测和评价证据；没有任何排除原因的行才计入，按样本计而非按预测对象计。

Check required inputs, predictions and evaluation evidence per row. Count samples with no exclusion reasons, not individual predicted objects.

**关联需求 / Related requirements**

- MIN-CHECK-12 · 在可执行样本上少量试跑 / Trial a small eligible sample set [上游数据 / Data source]：少量试跑按可执行清单的顺序取样。 / The trial takes a prefix of this eligible population.

### MIN-CHECK-03 · 材料缺失或结构不符的样本数 / Samples with missing or malformed material

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

辨别不能评价的数据，避免把缺失预测或格式错误算成模型失败。

Identify unevaluable data without turning missing predictions or malformed material into model errors.

**展示格式与交互表现 / Display and behavior**

以条为单位单列，检查明细说明缺少哪个输入或为何结构不匹配；数值为零表示本次未发现此类问题。

Report a separate sample count and explain each missing input or structural mismatch in the details. Zero means no such issues were found in this scope.

**数据来源与计算口径 / Source and calculation**

计入有材料错误且未归入质检剔除的样本，一条样本有多个错误也只算一次。

Count samples with material errors that were not classified as quality exclusions. Multiple errors on a sample still count once.

**关联需求 / Related requirements**

- MIN-CHECK-06 · 选择不可评价样本的处理策略 / Choose how to handle unevaluable samples [口径联动 / Related behavior]：材料不合格数决定严格策略是否阻止正式提交。 / The material failure count determines whether the strict policy blocks submission.

### MIN-CHECK-04 · 被已有质检结果剔除的样本数 / Samples excluded by prior quality findings

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

把因已知数据质量问题排除的样本与推理失败、缺少真值分开。

Separate samples excluded by known data quality issues from inference failures and absent ground truth.

**展示格式与交互表现 / Display and behavior**

以条展示，不并入无法执行的材料错误数。存在剔除项时可检查样本编号和实际命中的质量原因。

Show a separate count rather than merging it with material failures. When nonzero, expose the sample identifiers and matched quality reasons.

**数据来源与计算口径 / Source and calculation**

仅在启用质量门禁时复用与当前样本及字段修订匹配的质检结论；剔除样本不进入正式难例评分。

Use quality findings matching the current sample and field revision only when the gate is enabled. Excluded samples never enter hard-case scoring.

**关联需求 / Related requirements**

- MIN-QUALITY-01 · 排除已知质检异常输入 / Exclude inputs with known quality defects [上游数据 / Data source]：第一步的开关控制这一排除规则是否生效。 / The first-step gate determines whether these exclusions apply.

### MIN-CHECK-05 · 预检所用的实际预测来源 / Prediction source actually checked

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

提交前让发起人核对将评价哪一份输出，特别是已有预测字段和新调用模型容易混淆时。

Verify precisely which output will be evaluated, particularly when an existing prediction field could be confused with newly generated predictions.

**展示格式与交互表现 / Display and behavior**

单源按配置显示模型或预测字段；双源对比分别列出两份来源。来源缺失显示未选，不得补上默认模型名称。

For a single source show the configured model or prediction field. For comparison show both sources. Represent an absent choice explicitly rather than substituting a model.

**数据来源与计算口径 / Source and calculation**

从本次预检配置读取生成模型、已有预测引用或成对来源标识，绑定输入快照，便于正式结果回溯。

Read the generating model, existing prediction reference or source pair from the inspected configuration. Associate it with the input snapshot for result lineage.

**关联需求 / Related requirements**

- MIN-SUMMARY-05 · 本次预测来源摘要 / Prediction provenance summary [口径联动 / Related behavior]：侧栏概括来源方式，此处核实该方式实际引用的预测材料。 / The sidebar summarizes the source mode; this check identifies the prediction material it references.

### MIN-CHECK-06 · 选择不可评价样本的处理策略 / Choose how to handle unevaluable samples

表单配置 / Form field

**配置项说明 / Configuration**

决定一批数据中部分样本缺材料时，是先处理其余样本，还是等材料完整再开始。

Decide whether to process the usable portion of a batch or wait until all required material is available.

**输入校验与联动规则 / Validation and dependencies**

宽松策略保留缺失原因并只处理可执行样本；严格策略只要存在材料缺失就阻止提交。两种策略都不允许空任务。

The skip policy records reasons and evaluates only eligible samples. The stop policy blocks submission on any material failure. Neither permits an empty job.

**写入字段定义 / Stored field**

把缺失处理选择写入任务配置快照。未评价的结果保持空值，不给零分、不伪造模型失误。

Persist the missing-material policy in the job configuration snapshot. Keep unevaluated scores null; never convert them to zero or a model mistake.

**关联需求 / Related requirements**

- MIN-CHECK-03 · 材料缺失或结构不符的样本数 / Samples with missing or malformed material [上游数据 / Data source]：严格策略使用预检材料错误数判断是否阻断。 / Strict submission checks the preflight material failure count.

### MIN-CHECK-07 · 预检明细的样本编号 / Sample identity in preflight details

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指出哪条输入出现问题，便于操作者在数据浏览中核查原始材料。

Identify the affected input so the operator can inspect the original material in the dataset.

**展示格式与交互表现 / Display and behavior**

以稳定样本编号展示；预检只列出前五条明细，顶部数量始终针对完整范围。

Display the stable identifier. Preview only the first five detail rows, while keeping headline counts scoped to the entire population.

**数据来源与计算口径 / Source and calculation**

取预检逐样本记录的标识，不用行号代替；翻页、排序或试运行不能改变该标识。

Read the identifier from the per-sample inspection record, never its row number. Sorting, paging or trial execution cannot change that identity.

**关联需求 / Related requirements**

- MIN-CHECK-09 · 样本预检原因 / Preflight explanation for a sample [口径联动 / Related behavior]：用同一标识把检查原因对应回原始数据。 / Use the same identifier to trace an inspection reason back to its source material.

### MIN-CHECK-08 · 样本预检结论 / Per-sample preflight disposition

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明样本是否进入本次评价，以及没有进入究竟是质检剔除还是材料不完整。

Show whether a sample will enter evaluation and distinguish a quality exclusion from incomplete material.

**展示格式与交互表现 / Display and behavior**

每条只显示一个结论：质检门禁剔除、无法执行或可执行。尚未运行时不显示成功与失败等推理结论。

Display one disposition per sample: excluded by quality, cannot execute, or eligible. Do not use inference success or failure labels before running.

**数据来源与计算口径 / Source and calculation**

优先识别命中质量门禁的行，其余有检查原因的行归为无法执行，无原因的行归为可执行。

Classify quality-gated rows first; classify remaining rows with inspection reasons as unavailable and the rest as eligible.

**关联需求 / Related requirements**

- MIN-CHECK-02 · 符合执行条件的样本数 / Samples eligible for execution [口径联动 / Related behavior]：结论为可执行的所有样本汇总成顶部可执行数。 / All samples with an eligible disposition contribute to the top-level eligible count.

### MIN-CHECK-09 · 样本预检原因 / Preflight explanation for a sample

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指出缺少的材料或命中的异常，帮助发起人决定调整配置还是修复样本。

Identify missing material or the specific anomaly so the submitter can decide whether to change configuration or repair the sample.

**展示格式与交互表现 / Display and behavior**

保留同条样本的多项原因并分隔显示。全部通过时明确说明字段与评价材料可用，不显示空错误框。

Present all reasons for the same sample separately. When all checks pass, say the fields and evaluation material are available rather than showing an empty error.

**数据来源与计算口径 / Source and calculation**

读取该行实际检查得到的原因列表；不得根据任务级汇总反推单行原因。

Read the reasons actually produced for that row. Do not infer individual failures from job-level totals.

**关联需求 / Related requirements**

- MIN-CHECK-08 · 样本预检结论 / Per-sample preflight disposition [口径联动 / Related behavior]：明细原因解释该行的预检结论。 / The individual reasons explain the disposition of that row.

### MIN-CHECK-10 · 重新检查完整任务配置 / Recheck the complete mining configuration

入口动作 / Entry action

**功能说明 / Purpose**

在执行前重新核验输入范围和预测、评价材料是否仍然有效，防止用过期预检启动任务。

Revalidate the scope, predictions and evaluation material immediately before running so stale preflight does not authorize a job.

**入口状态与点击交互 / Availability and activation**

点击后使用当前配置重算三类样本数量和配置错误。有配置错误则保持未通过；每次检查后都要求重新确认范围。

Recompute the three sample groups and configuration errors from the current draft. Errors prevent a passing check; every check requires fresh scope acknowledgement.

**关联需求 / Related requirements**

- MIN-CHECK-11 · 确认本次执行与排除范围 / Acknowledge the execution scope and exclusions [触发目标 / Opens]：检查通过后，用户才可以确认本次可执行与排除数量。 / Only a passing check allows the user to acknowledge execution and exclusions.

### MIN-CHECK-11 · 确认本次执行与排除范围 / Acknowledge the execution scope and exclusions

表单配置 / Form field

**配置项说明 / Configuration**

让提交人明确接受此次可执行、材料缺失和质检剔除的数量，避免把部分处理误解为全量处理。

Ask the submitter to acknowledge executable, material-failure and quality-excluded counts so partial processing is not mistaken for full coverage.

**输入校验与联动规则 / Validation and dependencies**

只在配置检查通过后出现，默认未勾选。范围或业务配置发生变化须重新检查，不能复用先前确认。

Show unchecked after a passing configuration check. A scope or configuration change requires another check; prior consent cannot carry over.

**写入字段定义 / Stored field**

确认对应此版本、子集、输入名单和检查结论。它授权继续试跑或提交，本身不创建运行。

Associate acknowledgement with the version, subset, input list and inspection outcome. It enables trial or submission but does not itself create a run.

**关联需求 / Related requirements**

- MIN-CHECK-10 · 重新检查完整任务配置 / Recheck the complete mining configuration [上游数据 / Data source]：确认必须引用最近一次通过的预检。 / Acknowledgement must refer to the latest successful preflight.

### MIN-CHECK-12 · 在可执行样本上少量试跑 / Trial a small eligible sample set

入口动作 / Entry action

**功能说明 / Purpose**

先用少量真实输入检查评价结果和原因是否符合任务目标，再决定是否启动正式任务。

Inspect scores and reasons on a small set of actual inputs before committing to a formal job.

**入口状态与点击交互 / Availability and activation**

仅在预检及确认通过后可用。从可执行清单开头取设定数量，不足则全取；展示逐条指标和原因，不发布正式派生分数。

Enable only after preflight and acknowledgement. Take up to the configured count from the start of the eligible list and show per-row metrics and reasons without publishing derived scores.

**关联需求 / Related requirements**

- MIN-CHECK-02 · 符合执行条件的样本数 / Samples eligible for execution [上游数据 / Data source]：试跑只从材料通过检查的样本中取数据。 / Only samples whose material passed inspection can enter the trial.

### MIN-CHECK-13 · 提交正式难例挖掘任务 / Submit a formal hard-case mining job

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

按已确认的范围固定输入、评价规则和输出来源，使难例可以回溯到当时的样本与预测。

Freeze the accepted scope, evaluation rules and output provenance so each hard case traces back to the samples and predictions used.

**前置条件与完整交互规则 / Prerequisites and interaction**

校验执行权限、配置检查、范围确认和可执行数量；严格缺失策略下有材料错误则阻止。重复按键不能创建并行的重复任务。

Check run permission, passing configuration, scope acceptance and nonempty eligible population. Under the strict policy, block on material failures. Repeated presses must not start duplicate jobs.

**数据变更与后端接口契约 / Data changes and API contract**

创建运行标识，保存输入快照、执行者、配置和逐条修订信息；将难例分数写为该运行所属的独立派生列，未评价保持空值。

Create a run identity and save its input snapshot, actor, configuration and per-sample revision. Publish scores to a derived column owned by the run; leave unevaluated values null.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

配置通过 → 确认 → 正式提交 → 结果页。跳过有问题的材料时保留部分完成和原因；保存失败提示重试，不提示成功。

Validated → acknowledged → submitted → results. Skipped invalid material remains attributable in partial completion. A persistence failure prompts a retry instead of reporting success.

**关联需求 / Related requirements**

- MIN-CHECK-06 · 选择不可评价样本的处理策略 / Choose how to handle unevaluable samples [权限约束 / Access policy]：提交前按缺失策略决定部分样本不可执行时能否继续。 / The missing-material policy determines whether a partially executable scope may proceed.

### MIN-COMBO-01 · 配置多字段模型输入 / Inspect the model input composition

入口动作 / Entry action

**功能说明 / Purpose**

当任务需要把问题和图像等材料一起送入模型时，展开检查各字段怎样组成一条请求。

Inspect how fields form one model request when the task requires materials such as both a question and an image.

**入口状态与点击交互 / Availability and activation**

展开列出已有字段、用途和可选背景；收起不移除任何材料。单字段任务可仅使用主输入。

Expand to see the configured fields, their roles and optional context. Collapsing removes nothing. A single-field task may use the primary input alone.

**关联需求 / Related requirements**

- MIN-COMBO-02 · 选择组合中的输入字段 / Choose a field in the input composition [触发目标 / Opens]：打开组合配置后可以为每个位置挑选真实输入字段。 / Opening composition gives access to field selection at each position.

### MIN-COMBO-02 · 选择组合中的输入字段 / Choose a field in the input composition

表单配置 / Form field

**配置项说明 / Configuration**

指定一次模型调用中某项材料来自哪个字段，例如问题文本和配图分别取自不同列。

Identify which field supplies each part of one request, such as separate columns for a question and its illustration.

**输入校验与联动规则 / Validation and dependencies**

候选取当前子集字段定义中的非标注字段；修改后重新检查与任务类型相符的主输入，并使旧试跑和预检失效。

Offer non-annotation fields from the active subset schema. On change, re-evaluate the primary compatible input and invalidate old trials and checks.

**写入字段定义 / Stored field**

按位置保存字段标识和角色；使用第一个与任务类型兼容的字段作为主输入，保留其他材料。

Store field and role by position. Use the first field compatible with the task type as the primary input while retaining the other materials.

**关联需求 / Related requirements**

- MIN-CFG-01 · 难例挖掘的主输入字段 / Primary mining input [口径联动 / Related behavior]：主输入必须能在实际提交的字段组合中定位。 / The primary input must resolve within the submitted field composition.

### MIN-COMBO-03 · 说明组合字段的输入角色 / Assign an input role to a field

表单配置 / Form field

**配置项说明 / Configuration**

明确每项材料是图像、音频、问题、背景还是参考材料，避免把需要回答的问题当作参考答案。

Distinguish an image, audio clip, question, context or reference so a prompt is not mistaken for an expected answer.

**输入校验与联动规则 / Validation and dependencies**

每个位置选一个角色，修改只影响该位置；需重新验证模型是否接受新的输入组合。

Select one role per position. A change affects that position only and requires the model’s compatibility with the composition to be rechecked.

**写入字段定义 / Stored field**

角色随输入字段和顺序进入任务配置；角色是调用语义，不修改数据集列类型。

Persist the role together with ordered field references on the job. A request role does not change the dataset column type.

**关联需求 / Related requirements**

- MIN-COMBO-02 · 选择组合中的输入字段 / Choose a field in the input composition [上游数据 / Data source]：角色必须绑定在特定字段上，不能脱离字段独立提交。 / A role must belong to a specific selected field in the submitted request.

### MIN-COMBO-04 · 加入一项输入材料 / Add a material to model input

入口动作 / Entry action

**功能说明 / Purpose**

将另一列加入本次请求，例如在已有图片旁补充问题文本，而不改变数据集字段。

Add another column to the request, such as a question accompanying an existing image, without modifying the dataset schema.

**入口状态与点击交互 / Availability and activation**

优先加入尚未使用的非标注字段并给出可调整的初始角色；没有可用字段时不得制造空字段或悄悄重复第一列。

Prefer an unused non-annotation column with an editable initial role. If none remain, do not create an empty field or silently duplicate the first column.

**关联需求 / Related requirements**

- MIN-COMBO-03 · 说明组合字段的输入角色 / Assign an input role to a field [口径联动 / Related behavior]：新增位置的初始角色必须可按调用意图校正。 / Allow correction of the suggested role according to how the input will be used.

### MIN-COMBO-05 · 移除一项输入材料 / Remove one input material

入口动作 / Entry action

**功能说明 / Purpose**

缩减多字段调用所需的材料，例如不再提供上下文图片，保留其他字段和顺序。

Remove a material such as a context image without changing the order of remaining fields.

**入口状态与点击交互 / Availability and activation**

只移除选中位置，剩最后一项时禁止移除；若主输入随之变化，须重新验证模型兼容性和试运行结果。

Remove only the selected position and disable removal for the final item. Recheck model compatibility and trial results if the primary input changes.

**关联需求 / Related requirements**

- MIN-COMBO-02 · 选择组合中的输入字段 / Choose a field in the input composition [口径联动 / Related behavior]：移除后仍须存在能承担主输入的字段。 / A field capable of serving as primary input must remain.

### MIN-CONTEXT-01 · 附加可选背景字段 / Provide optional background context

表单配置 / Form field

**配置项说明 / Configuration**

在需要上下文才能理解问题时额外传递说明文本、文档或结构化资料。

Attach explanatory text, a document or structured material when a question cannot be understood on its own.

**输入校验与联动规则 / Validation and dependencies**

提供当前子集中适合承载背景的文本、文档和结构化字段，排除主输入；选“不使用背景”明确取消，不填充虚构内容。

Offer suitable text, document and structured columns from the subset, excluding the primary input. Choosing no context removes the reference without inventing content.

**写入字段定义 / Stored field**

保存可空的背景字段引用；执行时由每条样本取对应值，不能拿第一条样本的背景复用到整批。

Store a nullable background field reference. Resolve its value separately for each sample instead of reusing the first sample’s context.

**关联需求 / Related requirements**

- MIN-CFG-01 · 难例挖掘的主输入字段 / Primary mining input [口径联动 / Related behavior]：背景只能补充主输入，不能替代待检查的主字段。 / Context supplements the primary input rather than replacing the field under review.

### MIN-QUALITY-01 · 排除已知质检异常输入 / Exclude inputs with known quality defects

表单配置 / Form field

**配置项说明 / Configuration**

避免把黑帧、空白、损坏或缺附件导致的不可处理样本错误归因给模型。

Avoid attributing black frames, blank content, corruption or missing attachments to model performance.

**输入校验与联动规则 / Validation and dependencies**

开启后只采用版本、子集和字段修订一致的质检依据。剔除组单列原因和数量，不混入模型误判或评分失败。

Use only quality evidence matching the version, subset and field revision. Report excluded records and reasons separately from model errors or scoring failures.

**写入字段定义 / Stored field**

将开关及据此剔除的成员记录在本次检查和输入快照中；不得从源数据集删除这些样本。

Record the policy and excluded members in this inspection and input snapshot. Do not delete the affected samples from the source dataset.

**关联需求 / Related requirements**

- MIN-LIST-05 · 难例任务输入条数 / Mining run input count [口径联动 / Related behavior]：完整输入数应可与质检排除数、其余待评输入分别核对。 / Reconcile the full input count with quality exclusions and remaining candidates.

### MIN-BACK-01 · 返回上一配置步骤 / Return to the preceding mining step

入口动作 / Entry action

**功能说明 / Purpose**

让操作人修正之前选错的范围、预测来源或评价依据，而无需退出任务向导。

Revisit scope, prediction source or evaluation settings without leaving the mining wizard.

**入口状态与点击交互 / Availability and activation**

首步禁用，其他步骤保留已填内容向前返回一页。只导航不触发模型调用；修改配置后需重新检查。

Disable on step one. Else return one step with inputs retained, without invoking a model. Changed configuration requires a fresh check.

**关联需求 / Related requirements**

- MIN-NEXT-01 · 校验并进入下一配置步骤 / Validate and advance the mining wizard [口径联动 / Related behavior]：修正后仍须按相同步骤校验前进。 / After correction, moving forward still runs the applicable validation.

### MIN-NEXT-01 · 校验并进入下一配置步骤 / Validate and advance the mining wizard

入口动作 / Entry action

**功能说明 / Purpose**

按数据目标、预测来源、评价依据的依赖顺序配置任务，防止缺少输入时跳到试运行。

Follow dependencies from data and target through prediction and evaluation, preventing trials with incomplete inputs.

**入口状态与点击交互 / Availability and activation**

要求范围非空、名称有效；第一步核对主字段类型，选择生成预测时在来源步核对模型兼容性。前进只切换步骤，不提交正式任务。

Require a nonempty scope and name. Check primary field compatibility in step one and model compatibility when generating predictions. Advancing does not submit a job.

**关联需求 / Related requirements**

- MIN-CFG-02 · 挖掘数据范围 / Mining input scope [上游数据 / Data source]：当前范围决定是否有输入可进入后续配置。 / The selected scope determines whether there are inputs for later steps.

### MIN-SUMMARY-01 · 本次任务范围摘要 / Mining scope summary

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

贯穿各步骤显示计划运行的版本、子集和划分，使操作者知道正在配置哪批数据。

Keep the chosen version, subset and split visible throughout configuration so operators know which population is in scope.

**展示格式与交互表现 / Display and behavior**

按版本、子集、划分组合展示；全部划分明确标示。不会把跨版本的旧选择直接带入。

Show version, subset and split together and label all-split scope explicitly. Do not carry incompatible cross-version selections forward.

**数据来源与计算口径 / Source and calculation**

取当前数据集范围；使用已选名单时还须验证其快照记录的三个范围值均相符。

Read the current dataset scope. For a saved selection, verify all three scope components against its captured scope before use.

**关联需求 / Related requirements**

- MIN-CFG-02 · 挖掘数据范围 / Mining input scope [上游数据 / Data source]：摘要必须解释操作者实际选定的输入范围。 / The summary must describe the input scope selected by the operator.

### MIN-SUMMARY-02 · 配置范围的实际输入条数 / Actual count in the configured input scope

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分整个数据集的规模和本次任务真正可送入预检的样本数。

Distinguish total dataset size from the samples in scope for this run’s preflight.

**展示格式与交互表现 / Display and behavior**

随当前范围、筛选结果或临时选择切换而更新；没有匹配成员显示零，不使用数据集总量兜底。

Update for the scope, filtered results or explicit selection. Report zero for no matching members rather than falling back to dataset size.

**数据来源与计算口径 / Source and calculation**

按当前选定输入清单的行数统计，尚未扣除第四步预检中发现的缺字段或质检异常。

Count rows in the chosen manifest before subtracting missing fields or quality defects discovered in final preflight.

**关联需求 / Related requirements**

- MIN-QUALITY-01 · 排除已知质检异常输入 / Exclude inputs with known quality defects [口径联动 / Related behavior]：质检剔除后的可执行数应与此处原始输入数分开。 / Keep post-quality eligible counts distinct from this initial population.

### MIN-SUMMARY-03 · 当前配置的任务类型 / Current mining task type

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在后续步骤回显选定的问题类型，帮助识别错用另一任务类型的模型或评价方式。

Keep the selected problem type visible later in setup to expose mismatched models or evaluation methods.

**展示格式与交互表现 / Display and behavior**

只读显示实际选定的任务类型；不能由预测字段名或样本类型临时推断另一个类型。

Show the effective type as read-only; do not silently substitute a guess based on prediction names or sample media.

**数据来源与计算口径 / Source and calculation**

与向导首步任务类型共用同一配置值，修改类型后重新读取可选来源与评价规则。

Read the value selected in step one; changing type requires refreshed source and evaluation choices.

**关联需求 / Related requirements**

- MIN-CFG-04 · 选择难例任务类型 / Choose the mining task type [上游数据 / Data source]：首步类型选择是摘要及后续兼容性检查的依据。 / The type selected at setup drives the summary and later compatibility checks.

### MIN-SUMMARY-04 · 当前主输入字段摘要 / Current primary input summary

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让复核者在选择预测或评价材料时仍能确认模型实际检查的主字段。

Keep the actual primary input visible while reviewers choose predictions and evaluation material.

**展示格式与交互表现 / Display and behavior**

仅回显主字段名，不把背景字段误标为主输入；编辑输入组合后同步刷新。

Display the primary field only, distinguish it from background context and refresh after composition changes.

**数据来源与计算口径 / Source and calculation**

读取当前任务配置的主输入引用；组合中首个兼容位置变更时采用已解析的主字段。

Read the primary reference from current configuration, using the resolved primary field when the first compatible position changes.

**关联需求 / Related requirements**

- MIN-COMBO-02 · 选择组合中的输入字段 / Choose a field in the input composition [上游数据 / Data source]：组合中的字段选择可能改变最终承担主输入的列。 / Changing a field in the composition can change which column supplies primary input.

### MIN-SUMMARY-05 · 本次预测来源摘要 / Prediction provenance summary

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

提示将读取已有预测还是准备生成新输出，帮助操作者在提交前识别额外调用。

Indicate whether the job reads existing predictions or will generate outputs so operators can recognize extra calls before submission.

**展示格式与交互表现 / Display and behavior**

双预测比较分别列出两端，未选齐时明确提示；此模式使用已有输出，不将双源比较计为两次新推理。

For paired comparison show both sources or mark the pair incomplete. Existing outputs must not be counted as two new inference calls.

**数据来源与计算口径 / Source and calculation**

读取任务的预测策略和双源标识，而非根据所选评价模型猜测预测来源。

Read the prediction strategy and paired source references rather than inferring provenance from the evaluation model.

**关联需求 / Related requirements**

- MIN-LIST-06 · 任务评价依据 / Mining evaluation basis [口径联动 / Related behavior]：评价依据决定如何比较这些输出，不能取代来源记录。 / Evaluation criteria describe comparison, not the provenance of the outputs.

### MIN-SUMMARY-06 · 本次评价方式摘要 / Current evaluation method summary

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

概括将由评分规则、参考差异还是不确定性等信号判定样本需要复核。

Identify whether scoring rules, reference differences or uncertainty signals will be used to flag review candidates.

**展示格式与交互表现 / Display and behavior**

按任务当前选项展示方法；改变评价方式后更新摘要，旧试跑结果不再证明新配置有效。

Reflect the current method immediately. A trial under a previous method does not validate the revised configuration.

**数据来源与计算口径 / Source and calculation**

读取任务的评价方法选项；已提交历史应保留当次方法，不能之后随默认设置变化。

Read the job’s selected evaluation method and preserve it on submission independently of later default settings.

**关联需求 / Related requirements**

- MIN-LIST-06 · 任务评价依据 / Mining evaluation basis [口径联动 / Related behavior]：提交后的评价依据列承接这次选定的方法。 / The evaluation basis in job history derives from the method selected here.

### MIN-LIST-01 · 按难例任务状态筛选 / Filter mining runs by status

筛选与视图 / Filter or view

**功能说明 / Purpose**

专门找出尚需跟进的部分完成任务，或核对哪些任务已结束、已取消。

Find partially completed runs needing follow-up, or verify which runs completed or were cancelled.

**选项规则与联动交互 / Options and behavior**

按任务执行状态精确匹配，同时保留类型与名称搜索；恢复全部状态不改变任何运行记录。

Match execution state exactly while preserving the type and name filters. Showing all states does not mutate any run.

**关联需求 / Related requirements**

- MIN-LIST-07 · 难例任务执行状态 / Mining run execution state [上游数据 / Data source]：筛选依据是该任务行的执行状态，不是样本的复核标记。 / Use the execution state on the row rather than sample review labels.

### MIN-LIST-02 · 按挖掘任务类型筛选 / Filter by mining task type

筛选与视图 / Filter or view

**功能说明 / Purpose**

只查看使用同一种任务定义的运行，避免把开放生成与检测定位当成同一种挖掘。

Limit review to one task definition without mixing open generation and detection-localization runs.

**选项规则与联动交互 / Options and behavior**

选择一个已支持的任务类型，与状态、名称查询取交集；选择全部类型解除这一限制。

Select a supported type and intersect it with status and name filters. All types releases only this restriction.

**关联需求 / Related requirements**

- MIN-LIST-03 · 打开某次挖掘任务的结果 / Open results for one mining run [口径联动 / Related behavior]：每条记录的类型与筛选所用的任务类型必须一致。 / The type on a row must agree with the recorded type used by this filter.

### MIN-LIST-03 · 打开某次挖掘任务的结果 / Open results for one mining run

入口动作 / Entry action

**功能说明 / Purpose**

从任务名定位该次执行的输入、评价依据和待复核样本，同名运行仍按各自标识区分。

Open the captured inputs, evaluation criteria and review candidates for one execution; distinguish same-name runs by identifier.

**入口状态与点击交互 / Availability and activation**

点击名称时携带任务标识并按当时的输入快照恢复结果；后续查询或子集变更不得替换本次运行的样本名单。

Pass the run identifier and restore its captured input scope. Later queries or subset edits must not substitute a new sample list.

**关联需求 / Related requirements**

- MIN-LIST-05 · 难例任务输入条数 / Mining run input count [上游数据 / Data source]：结果所用名单应与任务登记的输入数量一致。 / The result population must correspond to the input count recorded for this run.

### MIN-LIST-04 · 任务标记 / Mining run marker

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标明给这次运行登记的用途标记，帮助读者识别示例记录及自建任务。

Display the purpose marker recorded for an execution to distinguish example records and user-created tasks.

**展示格式与交互表现 / Display and behavior**

独立于名称和执行状态展示；没有标记时显示缺省值，不自动推断任务已完成或样本困难程度。

Show the marker separately from name and execution state. When absent use an empty marker, without inferring completion or difficulty.

**数据来源与计算口径 / Source and calculation**

读取单个任务的标记，不把任务标记批量复制为其输入样本的标签。

Read the marker from the job. Do not copy it into labels on all input samples.

**关联需求 / Related requirements**

- MIN-LIST-07 · 难例任务执行状态 / Mining run execution state [口径联动 / Related behavior]：任务标签只说明用途，实际是否完成另看执行状态。 / The marker describes purpose; use execution status to determine completion.

### MIN-LIST-05 · 难例任务输入条数 / Mining run input count

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

回答发起此次挖掘时究竟送入多少样本，不随当前子集扩充而变化。

Report how many samples entered the mining execution, independently of later growth in the subset.

**展示格式与交互表现 / Display and behavior**

按条显示整数；零表示输入名单为空，历史输入信息缺失时另行标识。

Show an integer sample count. Distinguish an empty manifest from a historical manifest that is unavailable.

**数据来源与计算口径 / Source and calculation**

按本次输入快照中的成员计数，不使用命中难例数、有效评价数或当前数据集总数替代。

Count members in the captured input manifest, never hard-case hits, valid evaluations or current dataset size.

**关联需求 / Related requirements**

- MIN-LIST-03 · 打开某次挖掘任务的结果 / Open results for one mining run [口径联动 / Related behavior]：打开结果时按该输入名单核对可评价与未评价数量。 / Reconcile evaluated and unevaluated samples against this manifest in results.

### MIN-LIST-06 · 任务评价依据 / Mining evaluation basis

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明这次任务凭什么判定样本需要复核，例如参考差异、评分规则或无需真值的信号。

Identify the evidence used to flag candidates, such as reference discrepancies, scoring rules or reference-free signals.

**展示格式与交互表现 / Display and behavior**

按提交配置显示评价方法；不能将两个任务的同名分数解读为同一套依据。

Show the submitted evaluation method. Identically named scores across jobs need not use comparable criteria.

**数据来源与计算口径 / Source and calculation**

读取执行时固化的评价配置摘要，之后修改模型默认路由不能追溯改写历史依据。

Read the evaluation configuration captured for execution. Later changes to default models must not rewrite historical criteria.

**关联需求 / Related requirements**

- MIN-LIST-03 · 打开某次挖掘任务的结果 / Open results for one mining run [口径联动 / Related behavior]：进入原任务可进一步复核采用该依据得到的结果。 / Open the original job to inspect results under the captured criteria.

### MIN-LIST-07 · 难例任务执行状态 / Mining run execution state

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断这次任务的结果是否齐全；部分完成时，已有结果仍可复核。

Determine whether a run returned all results. Completed outputs remain reviewable after partial completion.

**展示格式与交互表现 / Display and behavior**

分别展示已完成、部分完成、已取消等状态；取消并不表示此前成功评价的输入均已失败。

Distinguish complete, partial and cancelled states. Cancellation does not turn earlier successful evaluations into failures.

**数据来源与计算口径 / Source and calculation**

使用任务执行记录的状态，不按难例池数量反推；零命中也可以是正常完成。

Use the recorded execution state rather than inferring it from pool size. Zero candidates can be a valid completed outcome.

**关联需求 / Related requirements**

- MIN-LIST-01 · 按难例任务状态筛选 / Filter mining runs by status [口径联动 / Related behavior]：记录状态同时决定该任务会出现在哪组筛选结果。 / The recorded state also determines inclusion in the status filter.

### MIN-LIST-08 · 挖掘任务创建时间 / Mining job creation time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让同一范围上反复运行的任务按提交时间可区分，便于复核先后顺序。

Distinguish successive jobs over the same scope by their creation time and establish their sequence.

**展示格式与交互表现 / Display and behavior**

展示创建任务的日期时间；没有可靠时间时标明缺失，不用结果生成或页面打开时间填补。

Show when the job was created. Indicate missing timestamps rather than substituting result generation or page load time.

**数据来源与计算口径 / Source and calculation**

取任务记录创建时间。重看结果或复制配置都不能更新原记录的创建时间。

Read the original job creation timestamp. Reviewing results or copying configuration must not modify it.

**关联需求 / Related requirements**

- MIN-LIST-09 · 沿用难例任务配置 / Reuse a mining configuration [口径联动 / Related behavior]：沿用配置创建的后续任务应有独立的创建时间。 / A subsequent job using copied configuration receives its own creation time.

### MIN-LIST-09 · 沿用难例任务配置 / Reuse a mining configuration

入口动作 / Entry action

**功能说明 / Purpose**

以既有任务的类型和处理配置为起点准备另一轮挖掘，保留原结果供比较。

Prepare another mining run from an existing type and configuration while preserving the earlier results.

**入口状态与点击交互 / Availability and activation**

需运行权限；打开向导第一步，清除原任务标识、输入快照、试跑及确认状态。操作者重新确定范围并提交后才产生新运行。

Require run permission. Open step one and clear the old identifier, input snapshot, trial and confirmation flags. Create a new execution only after scope selection and submission.

**关联需求 / Related requirements**

- MIN-CFG-01 · 难例挖掘的主输入字段 / Primary mining input [触发目标 / Opens]：新运行从任务配置开始，名称和输入范围需重新核对。 / The new configuration requires review of its name and input scope.

### OVW-KPI-03 · 子集 / 划分 / Subsets / splits

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看当前版本定义了几个子集及多少个划分，包括尚未导入数据的空划分。

Count subsets and their configured splits, including empty partitions awaiting imports.

**展示格式与交互表现 / Display and behavior**

显示两个整数，以斜杠相隔。左侧是子集数，右侧是各子集划分数之和。两个子集各有 train 时，右侧计两个划分。

Show two integers separated by a slash. The left counts subsets; the right sums their split counts. Two subsets with a train split contribute two splits.

**数据来源与计算口径 / Source and calculation**

DatasetVersion.subsets (array) 保存版本内的子集；Subset.splits (array) 保存该子集定义的划分。左值 = 子集数组长度，右值 = 各子集划分数组长度之和。新增空划分即刷新，不必等待样本分配。

DatasetVersion.subsets (array) lists the version’s subsets; Subset.splits (array) lists each subset’s partitions. Count the former and sum the lengths of the latter. Refresh on adding an empty split without waiting for samples.

**关联需求 / Related requirements**

- CAT-CARD-05 · 训练、验证与测试划分 / Training, validation and test splits [口径联动 / Related behavior]：空划分算在结构数量里，但不会占据样本分布条的宽度。 / An empty partition counts here but takes no width in the distribution bar.

### OVW-KPI-04 · 资源引用 / Referenced assets

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

辨认当前版本中通过受控地址访问外部原件的样本，不把这项数字误读成已复制的文件量。

Identify samples that refer to controlled external assets without mistaking the count for copied files.

**展示格式与交互表现 / Display and behavior**

以样本为单位显示整数，无引用时显示 0。纯展示项；同一地址被两个不同样本引用时计两条，不显示字节数。

Display a read-only sample count, zero when none. Two distinct samples referencing the same address count twice; the metric does not report bytes.

**数据来源与计算口径 / Source and calculation**

Sample.uri (nullable string) 记录受控资源地址。当前版本中先删除软删除成员并按样本标识去重，再数 uri 非空的成员数；不对 URI 本身去重。

Sample.uri (nullable string) holds a controlled resource address. Exclude deleted members, deduplicate by sample ID and count members with nonempty uri. Do not deduplicate the addresses themselves.

**关联需求 / Related requirements**

- OVW-KPI-01 · 本版数据 / Version sample count [上游数据 / Data source]：资源引用仅是本版有效成员中的一部分。 / Only live version members are eligible to count as referencing a resource.

### OVW-SHARE-01 · 分享 / Share

入口动作 / Entry action

**功能说明 / Purpose**

设置谁可以访问这个数据集，或把当前版本、子集与划分的直达链接发给团队成员。

Choose who can access the dataset or give a teammate a direct link to the current version, subset and split.

**入口状态与点击交互 / Availability and activation**

数据集标题右侧显示“分享”。没有管理权时禁用并说明当前账号不在管理范围。点击打开“分享与权限”，带入现行访问范围、管理范围和当前定位；关闭返回原页面。打开或复制链接都不会授予权限。

Share appears beside the dataset title. Disable it for users outside the management scope and explain why. Open Sharing & Permissions with current grants and location. Closing returns to the same page. Opening or copying a link grants no access.

**关联需求 / Related requirements**

- OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions [触发目标 / Opens]：在这里进入权限编辑；只有保存后的访问策略才对其他用户生效。 / This opens the policy editor; other users see a change only after the policy is saved.

### OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

由有管理权的成员决定团队或外部读者能否访问已发布的数据；设置覆盖整个数据集，包括未来版本。

Let a dataset manager decide who may read released data. The policy applies to the entire dataset, including future versions.

**前置条件与完整交互规则 / Prerequisites and interaction**

管理范围可选指定成员或整个租户；访问范围还可选公开。选择公开时要求有效许可证并确认拥有来源授权，缺少任何一项则留在表单并提示补齐。仅有读取权的人不能查看草稿。保存成功关闭面板并提示权限已更新。

Management can be limited to named members or the tenant. Read access can additionally be public. Publishing access requires a valid license and confirmation of redistribution rights; keep the form open if either is missing. Readers cannot view drafts. Close and confirm after a successful save.

**数据变更与后端接口契约 / Data changes and API contract**

PUT /api/v1/datasets/{datasetId}/sharing：access_scope (enum: named, tenant, public) 决定读者范围；management_scope (enum: named, tenant) 决定管理范围；rights_confirmed (boolean) 仅公开时必为真。服务端校验管理权与许可证，403 拒绝无权写入，422 返回公开条件缺失；两种失败均保留旧策略。200 返回已保存的两项范围，重复提交相同策略不重复授予权限。

PUT /api/v1/datasets/{datasetId}/sharing accepts access_scope (named, tenant or public), management_scope (named or tenant) and rights_confirmed (boolean; required true for public access). Verify management authority and the license. Return 403 for missing permission or 422 for unmet public-access conditions without changing the policy. Return 200 with both saved scopes. Repeating identical settings creates no duplicate grants.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

保存 → 检查管理权 → 非公开直接校验范围；公开再校验许可证与授权确认 → 事务更新策略 → 刷新可见范围。数据集（Dataset）1 : 1 分享策略（SharingPolicy）；数据集 1 : N 数据集版本（DatasetVersion），只读用户只可读取已发布版本。

Save → check management access → validate scopes; for public access also verify license and confirmation → commit policy → refresh visibility. One Dataset has one SharingPolicy and many DatasetVersions. Read-only users see released versions only.

**关联需求 / Related requirements**

- OVW-SHARE-03 · 复制当前定位链接 / Copy a link to this location [口径联动 / Related behavior]：保存决定谁有权读；复制链接只决定读者打开哪份内容。 / Saving changes who can read; copying a link only selects the destination.

### OVW-SHARE-03 · 复制当前定位链接 / Copy a link to this location

入口动作 / Entry action

**功能说明 / Purpose**

让接收者打开相同的数据集版本、子集和划分，无需手动重选。

Take the recipient to the same dataset version, subset and split.

**入口状态与点击交互 / Availability and activation**

点击复制包含 dataset、version、subset、split 的数据浏览链接，不附带勾选项或临时筛选。成功提示“链接已复制，未更改权限”；若剪贴板不可用，保留可选中的完整链接供手动复制。接收者仍要经过访问校验。

Copy a browse link containing dataset, version, subset and split. Exclude selections and temporary filters. Confirm that access is unchanged. If clipboard access fails, leave the full link selectable for manual copying. Verify access when the recipient opens it.

**关联需求 / Related requirements**

- OVW-SHARE-02 · 保存数据集分享权限 / Save dataset sharing permissions [权限约束 / Access policy]：将链接转发给他人不会扩大访问范围，实际可读性取决于保存的分享策略。 / Forwarding never expands access; the saved policy controls readability.

### OVW-KPI-01 · 本版数据 / Version sample count

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

回答当前版本实际包含多少条未删除样本，不受浏览页分页影响。

Count live samples in the selected version regardless of the browser page size.

**展示格式与交互表现 / Display and behavior**

显示非负整数并使用千分位。空版本显示 0；只读卡片，不打开样本详情。

Display a nonnegative integer with thousands separators. An empty version shows 0. The card does not open a sample.

**数据来源与计算口径 / Source and calculation**

Sample.id (string) 是成员的稳定标识，Sample.deleted (boolean) 标记删除。对当前版本的成员先排除已删除，再按 id 去重计数；草稿增删或切换版本后重算。

Sample.id (string) identifies a member; Sample.deleted (boolean) marks removal. Within the selected version discard deleted rows and count distinct IDs. Recompute after draft membership changes or switching versions.

**关联需求 / Related requirements**

- OVW-KPI-02 · 预标注覆盖率 / Pre-label coverage [口径联动 / Related behavior]：该数是预标注覆盖率的分母，两个卡片必须使用相同的有效成员集合。 / This is the coverage denominator; both cards must use the same live membership.

### OVW-KPI-02 · 预标注覆盖率 / Pre-label coverage

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看本版有多少有效成员已经有标注，不把一条样本上的多个标注当成多条数据。

Measure the share of live members already carrying annotations without multiplying samples that have several annotations.

**展示格式与交互表现 / Display and behavior**

显示一位小数和百分号，下方给出已覆盖条数与总条数。分母为零显示“—”；有成员但都未标注显示 0.0%。

Show one decimal and a percent sign, with the covered and total counts underneath. An empty denominator shows “—”; a populated version with no annotated members shows 0.0%.

**数据来源与计算口径 / Source and calculation**

Sample.hasAnnotation (boolean) 表示该版本成员已具有标注。对未删除成员按 Sample.id 去重，覆盖率 = 标记为真的成员数 ÷ 去重成员数 × 100。切换版本或成员标注状态变化时刷新。

Sample.hasAnnotation (boolean) marks a version member as annotated. Deduplicate live members by Sample.id. Coverage = annotated member count / live distinct member count × 100. Refresh on version or annotation membership changes.

**关联需求 / Related requirements**

- OVW-KPI-01 · 本版数据 / Version sample count [上游数据 / Data source]：本版数据提供同版本、同一去重规则的分母。 / Use the version sample count as the denominator with identical exclusions.

### BRW-HIST-01 · 从数值直方图筛选区间 / Filter by a numeric histogram bin

筛选与视图 / Filter or view

**功能说明 / Purpose**

通过编号、评分等数值列的分布选择一个区间，查看落入该区间的具体样本。

Select an interval from a numeric field such as item number or score to inspect its matching samples.

**选项规则与联动交互 / Options and behavior**

一根柱子对应一个区间，提示上下限和样本数。点击替换该列之前的图表条件，再点已选柱取消；零计数柱不参与筛选。其他列已生效条件继续保留。

Each bar shows its bounds and count. Clicking replaces the previous chart condition on that column; clicking the selected bin removes it. Empty bins cannot filter. Conditions on other columns remain active.

**查询过滤规则 / Query semantics**

排除空值及非有限数值。最小值等于最大值时只分一箱；整数最多九箱，浮点数非恒定时九箱。整数两端包含，浮点区间左闭右开，最后一箱包含最大值。

Exclude empty and nonfinite values. Use one bin for a constant range, at most nine bins for integers and nine for a nonconstant floating-point range. Integer bounds are inclusive; floating bins are left-inclusive and right-exclusive except for the final maximum.

**关联需求 / Related requirements**

- BRW-FILT-01 · 打开筛选与排序 / Open filters and sorting [口径联动 / Related behavior]：图表生成的上下限作为同一列的区间条件出现在筛选范围内。 / The bounds become a range condition in the active filter set.

### BRW-HIST-02 · 按文本或结构化内容的长度筛选 / Filter by text or serialized length

筛选与视图 / Filter or view

**功能说明 / Purpose**

查找特别短的答复、异常长的提问或体积较大的结构化工单，而不按文字本身匹配。

Locate unusually short replies, long questions or large structured tickets independently of their wording.

**选项规则与联动交互 / Options and behavior**

长度柱显示字符数区间和记录数。点击按该字段的长度过滤；再次点击有效区间移除它。没有有效内容时不显示可用区间。

Length bars display a character interval and record count. Click to filter by that field’s length; click the active interval again to remove it. With no valid content there is no selectable interval.

**查询过滤规则 / Query semantics**

文本按 Unicode 码点计数；结构化对象先序列化为 JSON 再计数。排除 null 和空字符串，使用整数闭区间；查询字段是原字段的长度，不是文件字节数。

Count Unicode code points in text; serialize structured objects as JSON before counting. Exclude null and empty strings and use closed integer intervals. Query the field length, not the file size in bytes.

**关联需求 / Related requirements**

- BRW-HIST-01 · 从数值直方图筛选区间 / Filter by a numeric histogram bin [口径联动 / Related behavior]：长度虽然使用整数分箱，但比较的量是字符数，不是原字段的数值。 / Length uses integer bins but compares the character count rather than a numeric field value.

### BRW-HIST-03 · 按媒体能否预览筛选 / Filter by media preview availability

筛选与视图 / Filter or view

**功能说明 / Purpose**

在同一媒体字段中分别查看可播放或可查看的资源，以及缺件或暂时无法预览的样本。

Separate usable resources in a media field from missing or currently unpreviewable attachments.

**选项规则与联动交互 / Options and behavior**

只展示有成员的状态段，悬停可见该状态记录数。选择可预览段后，只保留该字段可预览的行；选择不可用段不会删除坏件或重新上传文件。

Display only nonempty segments and reveal the count on hover. Selecting Previewable retains rows with an accessible preview in that field. Selecting Unavailable neither deletes broken references nor uploads replacements.

**查询过滤规则 / Query semantics**

当前命中范围内逐样本检查指定字段。可预览数为通过资源可用检查的行数；不可预览数为总行数减去可预览数。多附件字段按行计数，不按附件件数累加。

Check the specified field on each matching row. Available counts rows that pass resource readiness; unavailable equals total rows minus available. Count a collection of attachments once per sample, not once per attachment.

**关联需求 / Related requirements**

- BRW-MEDIA-01 · 从媒体单元格预览原件 / Preview a media field [口径联动 / Related behavior]：选中可预览状态后，可从对应单元格直接打开媒体。 / The previewable subset exposes the matching media-cell actions.

### BRW-HIST-04 · 按类别分布筛选样本 / Filter by a category distribution

筛选与视图 / Filter or view

**功能说明 / Purpose**

从表头看出哪些类别覆盖了较多样本，并按类别打开该组成员。

Inspect class prevalence in a column header and narrow the table to one group.

**选项规则与联动交互 / Options and behavior**

色带按计数从高到低排列，显示类别与计数。点击新类别替换本列图表条件；再次点已生效的类别取消，不影响其他列的筛选。

Order segments by descending count and expose category and count. Choosing a category replaces the chart filter for that column; choosing the active category again clears it without touching other columns.

**查询过滤规则 / Query semantics**

标量枚举按非空原始值分组。标注列先在每条记录内去重标签，再为出现的每个标签加一；同一样本可以计入多个不同标签。选取标注类别要求至少有一个匹配对象。

Group nonempty scalar values by their stored value. For annotations, deduplicate labels within each sample and add one per distinct label. A sample may count toward multiple labels. Filtering requires at least one matching object.

**关联需求 / Related requirements**

- BRW-FILT-02 · 用单元格的值筛选 / Filter by the value of a cell [口径联动 / Related behavior]：对于普通枚举，类别色带与同行字段值胶囊都可定位同值样本。 / For scalar categories, a header segment and a value pill can identify the same group of samples.

### BRW-ROW-01 · 通过样本编号打开详情 / Open a sample by number

入口动作 / Entry action

**功能说明 / Purpose**

查看一条样本的完整字段和标注。固定在表格左侧的编号使用户横向查看宽表时仍能定位当前行。

Inspect a single sample’s fields and annotations. Its pinned number identifies the row even when the table is scrolled horizontally.

**入口状态与点击交互 / Availability and activation**

显示带井号的六位编号，下方保留稳定样本标识。点击编号按标识打开该版本的样本详情，默认不指定字段；不改变行勾选或排序。

Display a hash and six-digit number above the stable sample ID. Open details by ID in the current version with no preferred field. Preserve selection and sort order.

**关联需求 / Related requirements**

- BRW-MEDIA-01 · 从媒体单元格预览原件 / Preview a media field [口径联动 / Related behavior]：同一详情也可由媒体单元格打开；后者额外定位到点击的字段。 / The media cell opens the same detail surface with a specific field in focus.

### BRW-MEDIA-01 · 从媒体单元格预览原件 / Preview a media field

入口动作 / Entry action

**功能说明 / Purpose**

在有图像、录音、视频、文档或附件组的样本上直接查看相应资源，不必先打开详情再寻找字段。

Open the relevant image, recording, video, document or attachment collection without finding the field again in the sample viewer.

**入口状态与点击交互 / Availability and activation**

只有字段存在可预览资源时才显示可点击缩略图。点击携带样本标识和字段名进入详情；音视频显示播放提示。未上传与暂不可预览分别显示文字，不提供失效按钮。

Render a clickable thumbnail only for a previewable resource. Open the sample with its field name in focus; audio and video use a play cue. Distinguish missing uploads from unavailable previews and offer neither as a dead button.

**关联需求 / Related requirements**

- BRW-AUDIO-01 · 播放与暂停录音 / Play or pause a recording [触发目标 / Opens]：选中录音字段后，用户可在详情中播放该样本的音轨。 / A recording field leads to a viewer that can play that sample’s track.

### BRW-PICK-01 · 勾选单条样本 / Select an individual sample

筛选与视图 / Filter or view

**功能说明 / Purpose**

把当前行加入批量处理名单，允许在同一范围内逐条选择不相邻的样本。

Build a batch from individual, nonadjacent samples in the current scope.

**选项规则与联动交互 / Options and behavior**

复选框由稳定样本标识控制。已选再点即移除；只要名单非空就显示数量和批量操作。勾选不修改数据或开始推理；切换版本或范围会清空选择。

Key the checkbox by stable sample ID. Click again to remove it. Show the count and batch actions while the set is nonempty. Selection neither edits data nor starts inference; clear it on a version or scope change.

**关联需求 / Related requirements**

- BRW-PICK-02 · 勾选当前页 / Select the current page [口径联动 / Related behavior]：表头复选框批量增删同一名单中的当前页成员。 / The header adds or removes the current page’s members from the same set.

### BRW-PICK-02 · 勾选当前页 / Select the current page

筛选与视图 / Filter or view

**功能说明 / Purpose**

一次选中当前排序和筛选结果中这一页的全部样本，区别于选择全部命中结果。

Select one visible page of sorted, filtered results without selecting every match across pages.

**选项规则与联动交互 / Options and behavior**

当前页非空且每行已选时表头打勾。勾选取已有名单与本页标识的并集，取消只减去本页标识；两种操作均保留其他页的选择。

Check the header only when the page is nonempty and every row is selected. Checking unions page IDs with the existing set; clearing subtracts only this page. Both operations preserve off-page selections.

**关联需求 / Related requirements**

- BRW-PICK-01 · 勾选单条样本 / Select an individual sample [口径联动 / Related behavior]：批量选中后可取消单行，无须重新选择整页。 / A user can remove one row from a page selection without rebuilding the batch.

### BRW-FILT-02 · 用单元格的值筛选 / Filter by the value of a cell

筛选与视图 / Filter or view

**功能说明 / Purpose**

点一下渠道、语言、是否确认等可枚举值，即可聚焦同值样本。

Narrow the table to samples sharing an enumerable value such as channel, language or confirmation status.

**选项规则与联动交互 / Options and behavior**

非空的可筛字段才显示胶囊。点击加入该字段的具体值并返回第 1 页；再次点击有效胶囊取消该条件。退出此前的保存视图，保留无关字段条件。

Offer a pill only for nonempty filterable values. Click to apply its field value and return to page one; click an active pill again to remove that condition. Leave the saved-view selection and retain unrelated conditions.

**查询过滤规则 / Query semantics**

按当前子集的字段键和原始类型归一化条件。例如 P3 匹配数值 3，“否”匹配布尔 false，不以翻译后的标签进行全文检索。

Normalize the condition using the current subset’s field key and value type. P3 matches the number 3 and No matches boolean false; translated display labels are not search terms.

**关联需求 / Related requirements**

- BRW-FILT-01 · 打开筛选与排序 / Open filters and sorting [口径联动 / Related behavior]：由值胶囊加上的条件也应在筛选面板中可见并可移除。 / The filter panel must expose conditions applied by value pills for inspection and removal.

### BRW-SIM-01 · 以整条样本查找相似数据 / Find neighbors of a sample

入口动作 / Entry action

**功能说明 / Purpose**

把一条已有样本作为检索参考，根据索引覆盖的字段组合查找相似成员。

Use an existing sample as the reference for retrieval over the field combination covered by an index.

**入口状态与点击交互 / Availability and activation**

点击编号旁的找相似，把当前样本标识带入查询，不指定单一字段。提示中可展示索引字段组合；用户可在检索控件调整返回数量。打开检索不复制样本，也不写入标注。

The action beside the sample number starts a query with the sample ID and no single-field restriction. Show indexed fields in the hint when known; allow result count adjustment in search. Starting a query neither copies the sample nor writes annotations.

**关联需求 / Related requirements**

- BRW-SIM-02 · 按指定字段查找相似数据 / Find neighbors by one field [口径联动 / Related behavior]：如果只想按一张图或一段文本比较，需改用具体字段上的入口。 / Use the field action instead when only one image or text value should drive the comparison.

### BRW-SIM-02 · 按指定字段查找相似数据 / Find neighbors by one field

入口动作 / Entry action

**功能说明 / Purpose**

仅用点击的文本或媒体字段作为参考，避免其他字段掩盖要比较的内容。

Restrict the reference to the selected text or media field so unrelated values do not influence the comparison.

**入口状态与点击交互 / Availability and activation**

在支持语义比较并有有效值的字段旁显示找相似。点击带入当前样本标识和精确字段名；不支持的类型不显示入口，空值不执行查询。不得静默替换成整条样本搜索。

Offer similarity on supported fields with usable values. Pass both the sample ID and the exact field name. Omit unsupported types and never submit an empty reference or silently substitute whole-sample retrieval.

**关联需求 / Related requirements**

- BRW-SIM-01 · 以整条样本查找相似数据 / Find neighbors of a sample [口径联动 / Related behavior]：整条入口不携带字段限制；两个入口共享样本标识但比较范围不同。 / Both actions use the same sample identity; only the field action restricts the comparison.

### BRW-AUDIO-03 · 录音回放倍速 / Recording playback speed

表单配置 / Form field

**配置项说明 / Configuration**

允许复核人员放慢难辨音节或加快熟悉片段，录音和转写时间戳保持原样。

Slow down unclear syllables or accelerate familiar passages without changing recording or transcript timestamps.

**输入校验与联动规则 / Validation and dependencies**

详情播放器默认 1×，单选 0.75×、1×、1.25× 或 1.5×。立即改变播放速度，不将当前位置换算成另一秒数。

Default to 1× in the detail player. Offer 0.75×, 1×, 1.25× and 1.5×. Apply the selected rate immediately without rescaling the current position.

**写入字段定义 / Stored field**

Playback.rate（小数）是本次播放的时间倍率，只接受下拉选项。样本时长和段落起止秒数不随之更新。

Playback.rate is a session-local decimal restricted to the offered rates. It changes neither sample duration nor segment boundaries.

**关联需求 / Related requirements**

- BRW-AUDIO-02 · 按波形定位转写 / Seek within a recording [口径联动 / Related behavior]：倍速播放时游标仍按录音的原始时间轴定位。 / Seeking at any speed still uses original media time.

### BRW-AUDIO-04 · 调整试听音量 / Set listening volume

表单配置 / Form field

**配置项说明 / Configuration**

在详情中调整输出响度，避免直接修改训练所用原始录音的振幅。

Adjust listening level without altering the amplitude of the source recording.

**输入校验与联动规则 / Validation and dependencies**

音量滑杆默认最大，支持 0 至 1、步长 0.05。拖动立即生效，设为 0 只静音，播放进度和字幕仍继续。

Start at full volume. Accept 0 through 1 in steps of 0.05. Apply changes immediately. At zero, mute output while playback time and captions continue.

**写入字段定义 / Stored field**

Playback.volume（小数）是播放器输出增益，作用于当前媒体元素。波形振幅从录音读取，音量不参与波形计算。

Playback.volume is a decimal output level on the current media element. Waveform peaks come from the recording and are independent of listening volume.

**关联需求 / Related requirements**

- BRW-AUDIO-01 · 播放与暂停录音 / Play or pause a recording [口径联动 / Related behavior]：静音后的播放或暂停仍由同一播放按钮控制。 / The same playback control remains active when output is muted.

### BRW-AUDIO-01 · 播放与暂停录音 / Play or pause a recording

入口动作 / Entry action

**功能说明 / Purpose**

直接试听当前卡片的原始录音，逐条比较语音质量；打开详情后也可使用同一个播放动作。

Listen to the recording on a sample card to compare speech quality across samples. The detail viewer offers the same playback action.

**入口状态与点击交互 / Availability and activation**

首次点击读取此条样本的音频。开始播放后才将按钮切换为暂停，并暂停之前播放的录音。暂停保留当前秒数；读取失败就地提示录音不可读。退出查看器终止其中的播放。

Read this sample’s audio on first play. Switch the button to pause when playback starts and pause the previously playing recording. Pausing preserves the position. Report an unreadable recording in place; closing the viewer stops it.

**关联需求 / Related requirements**

- BRW-AUDIO-02 · 按波形定位转写 / Seek within a recording [口径联动 / Related behavior]：播放从当前游标继续；拖动进度只更改这份录音的播放位置。 / Playback resumes from the cursor; moving the cursor changes the position of this recording alone.

### BRW-AUDIO-02 · 按波形定位转写 / Seek within a recording

筛选与视图 / Filter or view

**功能说明 / Purpose**

从可见的声音峰值或说话人片段直接定位原声，核对转写是否过早或过晚。

Use a visible amplitude peak or speaker interval to hear the original speech and check transcript timing.

**选项规则与联动交互 / Options and behavior**

横轴从零到录音总时长。点击或拖动到比例 p 时，跳到 p × 时长秒；拖出两端时停在起点或终点。左右方向键移动一秒。按分段色块跳到该段开始时间，高亮满足“起点 ≤ 当前秒 < 终点”的转写，静音区不高亮。

The horizontal axis spans the full duration. A pointer at fraction p seeks to p times the duration, clamped at either end. Arrow keys move one second. A speaker block seeks to its start; highlight a transcript only when start ≤ playback time < end, leaving silence unhighlighted.

**关联需求 / Related requirements**

- BRW-AUDIO-01 · 播放与暂停录音 / Play or pause a recording [口径联动 / Related behavior]：暂停时也可定位；点播放后从核对的位置开始听。 / Seeking also works while paused, so the next play starts at the point under review.

### BRW-FILT-01 · 打开筛选与排序 / Open filters and sorting

入口动作 / Entry action

**功能说明 / Purpose**

从浏览工具栏打开当前结果的筛选、保存视图与排序设置，在同一处调整要看的样本。

Open filters, saved views and sorting together to change which samples appear in the current browser.

**入口状态与点击交互 / Availability and activation**

展开后保留当前子集、划分、已选标签与排序。标注状态和标签即时生效；手工组合字段条件先编辑草稿，再点击应用。按 Escape 返回入口；没有生效条件时结果上方不留空筛选条。

Opening preserves the subset, split, tags and sort order. Annotation status and tag choices apply immediately; manually composed field conditions require Apply. Escape returns focus to the trigger. With no filters applied, reserve no row for active filter chips.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [口径联动 / Related behavior]：应用条件后刷新命中总数，不能只统计当前分页中的剩余行。 / Applying conditions refreshes the matching count across the scope, not just the rows on the current page.

### BRW-LIST-01 · 当前命中数据量 / Matching sample count

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明当前浏览条件命中多少条数据，供批量操作前核对范围。

Show how many samples match before acting on a batch.

**展示格式与交互表现 / Display and behavior**

结果列表上方显示整数、版本、草稿或发布状态与修订号；条件尚未应用时独立显示提示。翻页不会改变命中数。

Show the integer count above the list with version, draft/release status and revision. Flag unapplied conditions separately. Pagination does not change the total.

**数据来源与计算口径 / Source and calculation**

对所选版本、子集、划分中满足已应用字段条件及检索范围的成员计数。未提交的筛选草稿、每页大小和复选框勾选数均不参与。

Count members of the selected version, subset and split satisfying applied field filters and the active search. Ignore unapplied filters, page size and checkbox selection.

**关联需求 / Related requirements**

- BRW-EXP-01 · 打开导出配置 / Open export configuration [口径联动 / Related behavior]：从命中列表导出时，勾选范围可能比命中总数更小，需在导出配置中核对。 / Selections exported from the result list may be smaller than its total.

### BRW-EXP-01 · 打开导出配置 / Open export configuration

入口动作 / Entry action

**功能说明 / Purpose**

把本次要交付的样本带到导出配置页，先核对范围，再决定生成什么格式。

Take the intended samples to export configuration to check the scope and choose a format.

**入口状态与点击交互 / Availability and activation**

从浏览工具栏打开独立导出页，带入版本、子集、划分和选定成员标识。若来源是固定难例视图，只带入与固定名单相交的成员。打开配置不生成文件。

Open the export page with version, subset, split and selected member IDs. From a frozen hard-case view, intersect the selection with its fixed IDs. Opening the page does not generate a file.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [上游数据 / Data source]：当前命中集用于核对导出对象来源；不能误把当前分页当成全部结果。 / The matching count identifies the source scope; one page is not the entire result.

### BRW-SCOPE-01 · 选择浏览子集 / Choose a subset to browse

筛选与视图 / Filter or view

**功能说明 / Purpose**

把当前版本的行、字段和划分候选切换到一种样本组织方式，例如从客服双声道录音转到多人会议。

Change the rows, fields and eligible splits to a particular sample organization, for example from stereo support calls to multi-speaker meetings.

**选项规则与联动交互 / Options and behavior**

仅有一个子集时省略选择器。选择另一子集后默认全部划分，清空旧子集的查询、条件、视图和勾选，关闭详情。范围变化同步到浏览地址。

Omit the selector for a single subset. On a subset change, use all splits, clear the previous query, conditions, view and selections, close details and update the browsing address.

**关联需求 / Related requirements**

- BRW-SCOPE-02 · 按训练、验证或测试划分浏览 / Browse by training, validation or test split [上游数据 / Data source]：划分候选只来自新选子集，不能沿用另一子集的测试集。 / Split choices belong to the newly selected subset, not the previous one.

### BRW-SCOPE-02 · 按训练、验证或测试划分浏览 / Browse by training, validation or test split

筛选与视图 / Filter or view

**功能说明 / Purpose**

隔离同一子集中用途不同的样本，核对训练和评估数据。

Inspect training and evaluation populations separately within one subset.

**选项规则与联动交互 / Options and behavior**

全部与该子集已定义的划分互斥，各自显示未删除样本数，空划分显示 0。点击后同步地址、清空勾选并重新计算结果；同一子集内保留字段筛选。

All and the defined splits are mutually exclusive. Show undeleted sample counts, including zero for an empty split. Changing split updates the address and results and clears selections while retaining field filters within the subset.

**查询过滤规则 / Query semantics**

先限定版本及子集、排除已删除行；全部统计所有剩余行，单一划分仅计 split 等于选中值的行。胶囊计数不因关键词过滤而减少。

Scope to version and subset and exclude deleted rows. All counts the remainder; an individual split counts exact split membership. A keyword filter does not reduce the pill counts.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [口径联动 / Related behavior]：划分数给出检索前范围，命中数还要叠加当前查询条件。 / Split counts precede filtering; the results count also applies the current query.

### BRW-QUERY-01 · 切换检索方式 / Choose a search method

筛选与视图 / Filter or view

**功能说明 / Purpose**

在字段文字匹配、语义描述、媒体相似检索与字段等值查询之间选择。

Choose among literal search, semantic descriptions, media similarity and field equality.

**选项规则与联动交互 / Options and behavior**

默认关键词。切换到语义或媒体时选择与输入、目标字段兼容的索引；没有可用索引时展示配置和原因。SQL 与关键词不要求索引，切换方式本身不会提交新查询。

Default to keyword search. For semantic or media search, select an index compatible with input and target fields. Show configuration and the reason when none is usable. SQL and keyword searches need no vector index. Changing method does not submit a new query.

**关联需求 / Related requirements**

- BRW-QUERY-02 · 输入样本检索条件 / Enter a sample query [口径联动 / Related behavior]：输入框按选中的方式提示描述文本、媒体地址或等值条件。 / The input prompts for a description, media address or equality condition according to this choice.

### BRW-QUERY-02 · 输入样本检索条件 / Enter a sample query

筛选与视图 / Filter or view

**功能说明 / Purpose**

在当前浏览范围中输入样本编号、关键词、自然语言描述、媒体地址或等值表达式。

Enter an item identifier, keyword, description, media address or equality expression for the current browse scope.

**选项规则与联动交互 / Options and behavior**

输入时保留草稿，回车等同搜索。媒体模式可粘贴参考图替换地址；SQL 支持已有字段如 split = 'train'，不接受任意语句。无效输入保留供修改，不清空现有结果。

Retain the draft while typing; Enter is equivalent to Search. Media mode accepts a pasted reference image instead of a URL. SQL accepts equality on an existing field such as split = 'train', not arbitrary statements. Preserve invalid input and current results for correction.

**关联需求 / Related requirements**

- BRW-QUERY-03 · 执行当前检索 / Run the current search [触发目标 / Opens]：回车使用搜索按钮相同的校验与提交路径。 / Enter uses the same validation and execution path as the Search button.

### BRW-QUERY-03 · 执行当前检索 / Run the current search

入口动作 / Entry action

**功能说明 / Purpose**

把尚未应用的输入变成当前结果范围，使列表和结果数对应同一次查询。

Apply the pending input so the sample list and result count refer to the same query.

**入口状态与点击交互 / Availability and activation**

关键词可用空串清除。语义检索要求兼容索引、有效输入及 1–10000 的整数上限；媒体读取中禁用。SQL 字段不存在时给出合法示例；相似查询成功后回第一页按相似度排列。

An empty keyword clears literal search. Semantic search needs a compatible index, valid input and an integer limit from 1 to 10,000. Disable submission while media loads. Show a valid example for unknown SQL fields. A successful similarity query starts on page one ordered by similarity.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [口径联动 / Related behavior]：执行成功后才更新命中统计，避免把正在输入的条件算入结果。 / Update the result count only when the submitted query takes effect.

### BRW-DISPLAY-01 · 打开表格显示设置 / Open table display settings

入口动作 / Entry action

**功能说明 / Purpose**

在不改变样本集合的前提下，选择表格中显示的原始列与派生结果列。

Choose source columns and derived results to display without changing which samples match.

**入口状态与点击交互 / Availability and activation**

表格模式从显示与叠加打开选择面板。列按原始和派生分组；按 Escape 或点击外侧收起。重新打开时按当前列偏好回显。

In table mode open Display & overlays for source and derived column groups. Escape or a click outside dismisses the panel. Reopening reflects the current visibility preferences.

**关联需求 / Related requirements**

- BRW-COLUMN-01 · 切换单个字段列的可见性 / Show or hide one field column [触发目标 / Opens]：面板中的每个复选框决定对应列是否可见。 / Each checkbox in this panel controls visibility of its own column.

### BRW-COLUMN-01 · 切换单个字段列的可见性 / Show or hide one field column

筛选与视图 / Filter or view

**功能说明 / Purpose**

保留核对所需字段，例如只同时查看问题、回答与复核结果。

Keep just the fields needed for a review, such as question, answer and review outcome.

**选项规则与联动交互 / Options and behavior**

勾选后显示该字段，取消后同时隐藏表头与各行单元格。按字段名记录隐藏集合，不改变行数据、筛选条件或同名值在其他字段的显示。

Checking shows the field; unchecking hides its header and cells together. Record hidden fields by name. Leave sample values, predicates and matching values in other fields unchanged.

**关联需求 / Related requirements**

- BRW-DISPLAY-01 · 打开表格显示设置 / Open table display settings [上游数据 / Data source]：列清单取自当前子集可显示的原始与派生字段。 / The display panel lists the source and derived fields available in this subset.

### BRW-COLUMN-02 · 只显示原始字段 / Show source fields only

筛选与视图 / Filter or view

**功能说明 / Purpose**

一次隐藏模型和质检写入的派生列，方便核对输入材料。

Hide model and quality-derived columns together when inspecting source inputs.

**选项规则与联动交互 / Options and behavior**

点击后将全部派生字段加入隐藏集合，维持原始字段之前的显隐状态。仅影响表格；已计算的结果和对应运行记录继续保留。

Add all derived fields to the hidden set while preserving the prior visibility of source fields. This affects the table only; computed values and their run records remain available.

**关联需求 / Related requirements**

- BRW-COLUMN-03 · 恢复全部字段列 / Restore all field columns [口径联动 / Related behavior]：需要同时查看原始与派生结果时可恢复全部列。 / Restore all columns to inspect the original inputs beside their results again.

### BRW-COLUMN-03 · 恢复全部字段列 / Restore all field columns

筛选与视图 / Filter or view

**功能说明 / Purpose**

撤销逐列隐藏与“仅看原始字段”，重新展开当前子集的完整表格。

Undo individual column hiding and source-only display to see the complete subset table.

**选项规则与联动交互 / Options and behavior**

在表格显示面板点击恢复全部列，清空隐藏集合，原始列与派生列都重新出现。保持排序、检索和勾选样本不变。

Restore all columns clears the hidden set and brings back both source and derived fields. Keep the current sort, search and sample selection.

**关联需求 / Related requirements**

- BRW-COLUMN-01 · 切换单个字段列的可见性 / Show or hide one field column [口径联动 / Related behavior]：恢复后仍可逐列取消不需要的字段。 / After restoring, individual unwanted fields can be hidden again.

### BRW-GALLERY-01 · 打开画廊显示与叠加设置 / Open gallery display and overlays

入口动作 / Entry action

**功能说明 / Purpose**

逐项设置样本卡片的主体、大小和可见标注，使同一批样本适合逐图或逐段核查。

Adjust the main preview, density and annotation overlays to inspect this group of samples visually.

**入口状态与点击交互 / Availability and activation**

仅在画廊模式打开该浮层。按当前子集提供布局和尺寸；有可显示标注时才出现图层设置。收起后继续查看原来的结果。

Open this popover in gallery mode. Offer layout and size for the active subset, and layer options only when annotations exist. Closing returns to the same results.

**关联需求 / Related requirements**

- BRW-OVERLAY-01 · 显示或隐藏标注叠加 / Show or hide annotation overlays [触发目标 / Opens]：浮层中的标注开关统一控制选中图层的可见性。 / The annotation switch in the popover controls visibility of the selected layers.

### BRW-GALLERY-02 · 选择自动布局或单字段卡片 / Choose automatic or single-field cards

筛选与视图 / Filter or view

**功能说明 / Purpose**

决定每张卡片并排展示子集推荐的多个预览，还是集中查看一个字段。

Decide whether each card combines the subset’s recommended previews or focuses on one field.

**选项规则与联动交互 / Options and behavior**

默认自动，优先使用子集配置的字段组合；切到单字段时只显示所选字段并开放预览字段选择。切回自动恢复推荐组合，不更新子集定义。

Default to automatic and prefer the subset’s configured field combination. Single-field mode shows only the chosen field and exposes a field picker. Switching back restores the recommendations without modifying the subset definition.

**关联需求 / Related requirements**

- BRW-GALLERY-03 · 指定画廊的预览字段 / Choose the gallery preview field [触发目标 / Opens]：只有单字段布局需要由用户指定主体字段。 / Only the single-field layout requires an explicit preview field.

### BRW-GALLERY-03 · 指定画廊的预览字段 / Choose the gallery preview field

筛选与视图 / Filter or view

**功能说明 / Purpose**

在单字段布局中把同一个字段作为所有样本卡片的主体，例如固定查看右侧相机。

Use the same primary field for all single-field cards, for example the right camera.

**选项规则与联动交互 / Options and behavior**

仅列出当前子集可预览字段，切换后整屏卡片改读该列。某行缺失该字段时显示空态，不从其他行借用资源；样本编号仍打开原样本。

List previewable fields in the active subset. Changing the choice updates every card to read that field. Show an empty state on rows without a value, never borrowing media from another row. The item number still opens the original sample.

**关联需求 / Related requirements**

- BRW-ROW-01 · 通过样本编号打开详情 / Open a sample by number [口径联动 / Related behavior]：点击编号时应把当前预览字段作为详情的初始焦点。 / Opening the item number should carry the selected preview field into detail.

### BRW-GALLERY-04 · 调整画廊卡片尺寸 / Adjust gallery card size

筛选与视图 / Filter or view

**功能说明 / Purpose**

在看清媒体细节与一屏容纳更多样本之间调整卡片密度。

Choose between larger media previews and more samples per row.

**选项规则与联动交互 / Options and behavior**

小、中、大单选，默认中；网格最小列宽分别为 210、270、360 像素，实际列数按容器宽度重排。尺寸变化不裁改媒体文件，不重置筛选。

Offer small, medium and large with medium selected initially. Use minimum column widths of 210, 270 and 360 pixels respectively; fit the column count to the container. Resizing never edits media or clears filters.

**关联需求 / Related requirements**

- BRW-GALLERY-01 · 打开画廊显示与叠加设置 / Open gallery display and overlays [上游数据 / Data source]：三档尺寸只作用于打开此设置的画廊。 / These three sizes apply to the gallery that opened the display settings.

### BRW-OVERLAY-01 · 显示或隐藏标注叠加 / Show or hide annotation overlays

筛选与视图 / Filter or view

**功能说明 / Purpose**

临时查看未覆盖图形的原图，随后可以恢复上一组参考框与预测框。

Inspect unobstructed media and then restore the same reference and prediction overlays.

**选项规则与联动交互 / Options and behavior**

有标注字段时默认开启；关闭后隐藏图形和图层设置但保留图层选择，重新打开时恢复。开关只作用于预览，不删除标注或过滤样本。

Start enabled when annotation fields exist. Turning it off hides shapes and layer options but retains the selection; turning it on restores them. Neither annotations nor sample membership change.

**关联需求 / Related requirements**

- BRW-OVERLAY-02 · 选择参考或预测图层 / Select reference or prediction layers [口径联动 / Related behavior]：总开关打开后才应用逐图层的勾选状态。 / Per-layer selections take effect only when the master switch is on.

### BRW-OVERLAY-02 · 选择参考或预测图层 / Select reference or prediction layers

筛选与视图 / Filter or view

**功能说明 / Purpose**

对同一媒体分别查看人工真值和模型结果，以区分标注来源。

Inspect human reference and model output separately on the same media.

**选项规则与联动交互 / Options and behavior**

每个标注字段独立勾选，可多选。带目标字段的图层只叠加到匹配媒体；真值框实线，预测框虚线。切换图层不隐藏样本，也不修改字段内容。

Allow independent multiple selection by annotation field. Layers with a target field render only on matching media. Draw reference boxes solid and prediction boxes dashed. Layer changes neither hide samples nor modify field values.

**关联需求 / Related requirements**

- BRW-OVERLAY-03 · 调整叠加对象最低置信度 / Set the minimum overlay confidence [口径联动 / Related behavior]：所选图层中的带分数对象还需通过显示阈值。 / Objects with scores in the selected layers must also pass the display threshold.

### BRW-OVERLAY-03 · 调整叠加对象最低置信度 / Set the minimum overlay confidence

筛选与视图 / Filter or view

**功能说明 / Purpose**

隐藏低分检测结果，核对高置信对象是否与参考轮廓一致。

Hide low-scoring detections when comparing confident predictions with reference outlines.

**选项规则与联动交互 / Options and behavior**

开启叠加时显示滑块；范围 0–1，步长 0.05，默认 0，读数保留两位小数。仅隐藏分数严格低于阈值的对象；无分数真值照常显示，不减少样本数。

Show the slider when overlays are enabled. Range 0–1, step 0.05, default 0; display two decimals. Hide only objects scoring strictly below the threshold. Unscored references remain visible and the sample count stays unchanged.

**关联需求 / Related requirements**

- BRW-OVERLAY-02 · 选择参考或预测图层 / Select reference or prediction layers [上游数据 / Data source]：置信度仅检查已勾选且匹配目标字段的图层对象。 / Confidence applies only to selected layer objects for the target field.

### BRW-VIEW-01 · 切回表格视图 / Switch to the table view

筛选与视图 / Filter or view

**功能说明 / Purpose**

按列比较同一批样本的字段值，并利用列头分布发现异常。

Compare field values across the same samples and inspect outliers through header distributions.

**选项规则与联动交互 / Options and behavior**

选中表格后关闭展开的分析工具，更新浏览地址中的视图模式。保留查询范围与选择，仅改变呈现方式；当前视图用按下状态标识。

Selecting Table closes open analysis tools and updates the view mode in the browsing address. Preserve the query scope and selections and mark Table as pressed.

**关联需求 / Related requirements**

- BRW-HIST-01 · 从数值直方图筛选区间 / Filter by a numeric histogram bin [触发目标 / Opens]：数值分布柱出现在表格列头，可继续按区间筛选。 / The table headers expose numeric distributions for interval filtering.

### BRW-VIEW-02 · 切换到样本画廊 / Switch to the sample gallery

筛选与视图 / Filter or view

**功能说明 / Purpose**

以媒体预览浏览当前命中样本，音频可以在卡片内直接试听。

Browse matching samples as media previews, with inline playback for recordings.

**选项规则与联动交互 / Options and behavior**

选择画廊后在地址中记录画廊模式，保持数据集、版本、筛选与勾选。再次切回表格无需重做查询。切换本身不播放媒体。

Record gallery mode in the address and retain dataset, version, filters and selections. Returning to the table requires no new query. Changing view does not start playback.

**关联需求 / Related requirements**

- BRW-AUDIO-01 · 播放与暂停录音 / Play or pause a recording [触发目标 / Opens]：音频画廊中的播放按钮只播放对应卡片的录音。 / Each audio card has a play action for that specific recording.

### BRW-BULK-01 · 选择跨页的全部命中样本 / Select matching samples across all pages

入口动作 / Entry action

**功能说明 / Purpose**

为后续批量操作加入完整查询范围，而不限于当前分页。

Prepare a bulk selection covering the whole query rather than only the displayed page.

**入口状态与点击交互 / Availability and activation**

点击结果数旁的选择全部打开确认框，列出范围、命中数、已有选择和预计新增数。确认按样本标识取并集；取消保留原选择，零命中时不能确认。

Open confirmation beside the result count and display scope, hits, prior selections and expected additions. On confirmation take the union by sample ID. Cancel preserves the selection; disable confirmation for zero matches.

**关联需求 / Related requirements**

- BRW-PICK-02 · 勾选当前页 / Select the current page [口径联动 / Related behavior]：本页复选框只影响当前分页，跨页选择则使用完整查询结果。 / The page checkbox affects one page, whereas this selection uses the entire matching set.

### BRW-AUDIO-05 · 回听前三秒 / Replay the previous three seconds

入口动作 / Entry action

**功能说明 / Purpose**

在转写核对中退回刚听过的一小段语音，不必沿整段录音拖动。

Revisit a short phrase during transcript review without dragging through the whole recording.

**入口状态与点击交互 / Availability and activation**

每次从当前时间减三秒，最早到零。播放中继续播放，暂停中只定位；游标和句段高亮跟随新的音频时间。

Subtract three seconds from the current position, clamping at zero. Continue if playing or only seek if paused. Update the playhead and active transcript segment to the new audio time.

**关联需求 / Related requirements**

- BRW-AUDIO-02 · 按波形定位转写 / Seek within a recording [口径联动 / Related behavior]：退回后的波形游标与手动拖动使用同一播放位置。 / The backward jump and waveform scrubbing share the same playhead.

### BRW-AUDIO-06 · 向前跳过三秒 / Skip ahead three seconds

入口动作 / Entry action

**功能说明 / Purpose**

越过已核查的短语或静音，继续听当前录音的下一部分。

Skip a reviewed phrase or silence and continue within the same recording.

**入口状态与点击交互 / Availability and activation**

将播放位置增加三秒，最多到录音末尾。到达末尾也不自动切到下一条样本；时间读数与句段高亮同步。

Advance three seconds, stopping at the recording duration. Reaching the end never advances to the next sample. Synchronize the time display and active transcript segment.

**关联需求 / Related requirements**

- BRW-AUDIO-05 · 回听前三秒 / Replay the previous three seconds [口径联动 / Related behavior]：跳过头时可用反向三秒操作返回刚刚核听的位置。 / The three-second backward action can return to the phrase just skipped.

### BRW-AUDIO-07 · 按说话人轨道定位转写片段 / Seek to a transcript segment on a speaker lane

入口动作 / Entry action

**功能说明 / Purpose**

从说话人的时间色块直接回到对应发言，定位叠话或识别错误。

Jump from a speaker’s time block to the corresponding utterance to investigate overlap or recognition errors.

**入口状态与点击交互 / Availability and activation**

色块起止对应参考片段的起止秒数，按说话人分轨。点击准确跳到该段起点，保留播放或暂停状态；段末不包含在高亮区间，静音不假定有人发言。

Position blocks at the reference segment’s start and end seconds on a lane per speaker. Clicking seeks to the segment start without changing play state. Highlight with an exclusive end; silence does not imply an active speaker.

**关联需求 / Related requirements**

- BRW-AUDIO-02 · 按波形定位转写 / Seek within a recording [口径联动 / Related behavior]：色块定位和波形拖动操作的是同一条录音时间轴。 / The segment blocks and draggable waveform address the same recording timeline.

### BRW-AUDIO-08 · 已播放时间与录音总时长 / Elapsed and total recording time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

展示当前录音的播放位置与可定位的总长度，区分播放进度和转写段数。

Show the playhead position and recording duration independently of the transcript segment count.

**展示格式与交互表现 / Display and behavior**

以 分:秒 / 分:秒 显示，秒数补足两位并向下取整；播放、暂停或跳段后读数与媒体时钟一致。此读数不能直接编辑。

Display m:ss / m:ss with two-digit seconds rounded down. Playback, pause and seeking keep the reading aligned with the media clock. The readout is not editable.

**数据来源与计算口径 / Source and calculation**

当前位置取媒体播放秒数（非负数）；总长优先取已加载录音的时长，载入前用样本登记时长，未知暂显示 0:00。

Read elapsed seconds as a nonnegative number from the media playhead. Prefer the loaded recording duration; before loading use the registered sample duration, or 0:00 if unknown.

**关联需求 / Related requirements**

- BRW-AUDIO-07 · 按说话人轨道定位转写片段 / Seek to a transcript segment on a speaker lane [口径联动 / Related behavior]：点选说话人片段后，已播放时间立即移至该段起点。 / Choosing a speaker segment immediately moves the elapsed readout to its start.

### BRW-PANES-01 · 调整详情窗格数量 / Set the number of detail panes

筛选与视图 / Filter or view

**功能说明 / Purpose**

为同一样本并排留出一至四个观察位置，例如同时检查两台相机与关节轨迹。

Allocate one to four panes for a sample, for example to compare two cameras and a joint trace.

**选项规则与联动交互 / Options and behavior**

仅在可配置布局下出现。增开窗格优先补入尚未显示的可选字段；减少时收起末端窗格，不删除数据。布局随数据集、版本与子集保存。

Show this in configurable layouts. Fill additional panes with unused eligible fields where available. Reducing the count hides trailing panes without deleting values. Save the layout for this dataset, version and subset.

**关联需求 / Related requirements**

- BRW-PANES-04 · 指定一个窗格展示的字段 / Assign a field to one pane [口径联动 / Related behavior]：窗格数量确定后仍可为每个位置单独选择字段。 / Each visible pane can receive a different field after setting the count.

### BRW-PANES-02 · 调整多窗格排列 / Arrange detail panes

筛选与视图 / Filter or view

**功能说明 / Purpose**

为不同核查工作选择左右对照、上下对照、网格或以时间轴为主的布局。

Arrange panes side by side, vertically, in a grid or around a timeline to suit the review.

**选项规则与联动交互 / Options and behavior**

排列只作用于当前版本的子集布局。单窗格占满主区域；三个以上窗格按可用空间排布。切换排列不会把不同样本的媒体混在一起。

Apply the arrangement to this version and subset. A single pane fills the main area; lay out three or more panes within available space. Rearranging must never mix media from different samples.

**关联需求 / Related requirements**

- BRW-PANES-03 · 恢复子集默认查看布局 / Restore the subset’s default viewer layout [口径联动 / Related behavior]：恢复默认布局可撤销自定义排列与字段组合。 / Reset restores the subset arrangement and field combination together.

### BRW-PANES-03 · 恢复子集默认查看布局 / Restore the subset’s default viewer layout

入口动作 / Entry action

**功能说明 / Purpose**

舍弃个人调过的窗格组合，以子集设计者推荐的字段重新打开当前样本视图。

Discard personal pane choices and view the current sample with the subset’s recommended fields.

**入口状态与点击交互 / Availability and activation**

点击后同时恢复窗格数、排列和字段配置，并提示已恢复。只替换当前数据集、版本、子集的布局偏好；保持当前样本与已选择的样本集合。

Restore pane count, arrangement and field assignments together and confirm the reset. Replace preferences only for this dataset, version and subset; retain the active sample and selection.

**关联需求 / Related requirements**

- BRW-PANES-01 · 调整详情窗格数量 / Set the number of detail panes [口径联动 / Related behavior]：恢复后的窗格数来自子集推荐值，不沿用用户上次选的数量。 / After reset use the subset’s recommended pane count, not the last manual count.

### BRW-PANES-04 · 指定一个窗格展示的字段 / Assign a field to one pane

筛选与视图 / Filter or view

**功能说明 / Purpose**

在同一样本内换一个观察对象，例如把某窗格从前置相机改为腕部相机。

Change what one pane shows for the current sample, such as switching the front camera to a wrist camera.

**选项规则与联动交互 / Options and behavior**

每个窗格有独立下拉，显示字段与类型，候选为可查看原始字段和可独立预览的时序标注。更改仅作用于该窗格，其他窗格不变；按新字段类型提供对应查看工具。

Each pane has its own picker listing names and types for ordinary fields and independently viewable temporal annotations. Changing it leaves sibling panes intact and provides tools for the new field type.

**关联需求 / Related requirements**

- BRW-PANES-05 · 最大化或还原当前窗格 / Maximize or restore a single pane [口径联动 / Related behavior]：可将选好字段的窗格临时放大，以便检查细节。 / Once a field is assigned its pane can be temporarily maximized for inspection.

### BRW-PANES-05 · 最大化或还原当前窗格 / Maximize or restore a single pane

筛选与视图 / Filter or view

**功能说明 / Purpose**

检查局部细节时临时扩展一个窗格，同时保留原来的多字段对照布局。

Temporarily expand one pane for closer inspection without discarding the multi-field layout.

**选项规则与联动交互 / Options and behavior**

点击当前窗格右上角的最大化只显示该窗格；按钮随即变为还原。还原后重新显示原来的字段组合，不能把最大化解释成换样本或全屏整个查看器。

Maximize in the pane header shows that pane alone and becomes Restore. Restoring shows the original field combination. Maximizing changes neither the sample nor the size of the entire viewer.

**关联需求 / Related requirements**

- BRW-FULL-01 · 展开或退出查看器全屏 / Expand or exit the full viewer [口径联动 / Related behavior]：查看器全屏调整整组窗格与侧栏的可用空间，作用范围不同。 / Viewer fullscreen changes the space available to all panes and the sidebar.

### BRW-FULL-01 · 展开或退出查看器全屏 / Expand or exit the full viewer

筛选与视图 / Filter or view

**功能说明 / Purpose**

让整个详情工作台占用更大显示区域，以便同时查看媒体和侧栏信息。

Give the entire detail workbench more space for both media and the information sidebar.

**选项规则与联动交互 / Options and behavior**

点击全屏扩展当前详情，保留窗格组合及当前行；再次点击退出全屏恢复原尺寸。退出全屏不等于关闭详情。

Fullscreen expands the current detail view while retaining its panes and row. Exit fullscreen restores its original size and keeps the detail open.

**关联需求 / Related requirements**

- BRW-CLOSE-01 · 关闭样本查看器 / Close the sample viewer [口径联动 / Related behavior]：真正回到样本列表需使用关闭查看器。 / Use Close viewer when the intended destination is the sample list.

### BRW-CLOSE-01 · 关闭样本查看器 / Close the sample viewer

入口动作 / Entry action

**功能说明 / Purpose**

完成单条核查后返回原浏览范围，继续处理其他样本。

Return to the browsing scope after inspecting an individual sample.

**入口状态与点击交互 / Availability and activation**

点击右上角关闭，或在没有子弹窗和输入焦点占用时按 Escape。保留当前查询及已勾选成员；关闭不执行标注提交。

Use the close control at top right or Escape when no child dialog or input owns the key. Preserve the query and selected members. Closing does not submit annotations.

**关联需求 / Related requirements**

- BRW-ROW-01 · 通过样本编号打开详情 / Open a sample by number [口径联动 / Related behavior]：回到浏览列表后，仍可通过编号重新打开指定样本。 / The item number in the browse list can reopen a particular sample.

### BRW-PREV-01 · 在详情中查看上一条样本 / Inspect the previous sample

入口动作 / Entry action

**功能说明 / Purpose**

沿当前列表的顺序回看上一条记录，不按样本编号推算前一项。

Review the preceding record in the current list order rather than subtracting one from the item number.

**入口状态与点击交互 / Availability and activation**

首条置灰并提示已经是第一项；其他位置打开前一个样本标识，沿用当前窗格配置。焦点不在输入控件或子弹窗时可用左方向键。

Disable on the first result and explain the boundary. Otherwise open the preceding sample ID with the current pane configuration. Left arrow works when neither an input control nor a child dialog owns the keyboard.

**关联需求 / Related requirements**

- BRW-NEXT-01 · 在详情中查看下一条样本 / Inspect the next sample [口径联动 / Related behavior]：上一条和下一条依据同一有序结果，前后移动应能回到原记录。 / Both directions traverse the same ordered results, so moving back and forth returns to the original record.

### BRW-NEXT-01 · 在详情中查看下一条样本 / Inspect the next sample

入口动作 / Entry action

**功能说明 / Purpose**

连续检查当前查询命中的样本，无需关闭详情再点下一行。

Inspect consecutive matches without closing the viewer and opening another row.

**入口状态与点击交互 / Availability and activation**

当前项之后有记录时可用；到末项置灰并说明已经是最后一项。按下一条或右方向键加载相邻样本并更新位置，不循环跳回首条。

Enable when a following result exists. Disable at the end with a last-item explanation. Next or Right arrow loads the adjacent record and updates position without wrapping to the first item.

**关联需求 / Related requirements**

- BRW-PREV-01 · 在详情中查看上一条样本 / Inspect the previous sample [口径联动 / Related behavior]：检查下一条后仍可按相同结果顺序向前回看。 / The previous action retraces the same result order.

### BRW-ZOOM-01 · 缩小图像预览 / Zoom out of an image preview

筛选与视图 / Filter or view

**功能说明 / Purpose**

查看更大范围的图像和标注位置，帮助判断局部对象的上下文。

See more of the image and annotation positions to understand a local object in context.

**选项规则与联动交互 / Options and behavior**

每次将本窗格缩放比例降低 25 个百分点，最低 50%，到下限禁用。其他窗格和原始图像尺寸不变；叠加图形保持与媒体对齐。

Reduce pane zoom by 25 percentage points to a minimum of 50%, disabling at the limit. Other panes and the original image dimensions stay unchanged; overlays remain aligned.

**关联需求 / Related requirements**

- BRW-ZOOM-03 · 让图像重新适应窗格 / Fit the image to its pane [口径联动 / Related behavior]：缩小后可使用适应恢复默认居中显示。 / Fit restores the default centered view after zooming out.

### BRW-ZOOM-02 · 放大图像预览 / Zoom into an image preview

筛选与视图 / Filter or view

**功能说明 / Purpose**

放大当前图像中的小对象，以检查框边缘、轮廓与图像的吻合程度。

Enlarge small objects in the active image to inspect how closely boxes and contours fit.

**选项规则与联动交互 / Options and behavior**

按一次增加 25 个百分点，最高 300%，到上限后不可再放大。仅改变本窗格显示比例，不改变框坐标或资源分辨率。

Increase zoom by 25 percentage points per activation to a maximum of 300%. Disable further enlargement at the limit. Change pane magnification without altering box coordinates or asset resolution.

**关联需求 / Related requirements**

- BRW-ZOOM-04 · 当前窗格缩放比例 / Current pane magnification [口径联动 / Related behavior]：当前缩放比例即时显示放大后的百分比。 / The zoom readout immediately reflects the new magnification.

### BRW-ZOOM-03 · 让图像重新适应窗格 / Fit the image to its pane

入口动作 / Entry action

**功能说明 / Purpose**

一键回到完整画面，找回因放大或平移暂时离开视野的标注。

Return to the full image to recover annotations moved offscreen by zooming or panning.

**入口状态与点击交互 / Availability and activation**

点击适应将缩放恢复为 100%，同时清零水平和垂直平移。保留所选图层、活动样本与相邻窗格的缩放状态。

Fit resets zoom to 100% and removes both horizontal and vertical pan offsets. Keep selected layers, the active sample and magnification in neighboring panes.

**关联需求 / Related requirements**

- BRW-ZOOM-04 · 当前窗格缩放比例 / Current pane magnification [口径联动 / Related behavior]：适应操作后，读数应回到相对窗格的 100%。 / After fitting, the relative zoom readout returns to 100%.

### BRW-ZOOM-04 · 当前窗格缩放比例 / Current pane magnification

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

读出当前图像相对适应窗格尺寸的放大程度，不作为原图像素数。

Read image magnification relative to its fitted size, independent of its native pixel dimensions.

**展示格式与交互表现 / Display and behavior**

以整数百分比显示；100% 为默认适应尺寸，放大缩小后即时更新。只读，每个窗格独立。

Display an integer percentage. The fitted size is 100%; update immediately after zooming. The readout is read-only and independent per pane.

**数据来源与计算口径 / Source and calculation**

窗格缩放系数为数值，当前范围 0.5–3。显示值为系数乘 100 后取最近整数，平移不会改变该值。

Pane zoom is a number from 0.5 to 3. Multiply by 100 and round to the nearest integer for display. Panning does not alter the value.

**关联需求 / Related requirements**

- BRW-ZOOM-01 · 缩小图像预览 / Zoom out of an image preview [口径联动 / Related behavior]：缩小一步会让读数下降 25 个百分点，直到下限。 / Zooming out reduces the readout by 25 percentage points until the lower bound.

### BRW-INFO-01 · 查看样本字段信息 / Inspect sample field information

入口动作 / Entry action

**功能说明 / Purpose**

查阅当前样本中各非标注字段的值，区分字段身份、类型与实际内容。

Inspect non-annotation fields in the current sample, distinguishing the field name and type from its actual value.

**入口状态与点击交互 / Availability and activation**

信息是详情侧栏默认页签；点击后只替换侧栏正文，保留媒体窗格和样本位置。切换到另一条时读新样本的字段值。

Info is the initial sidebar tab. Selecting it replaces only the sidebar body, preserving media panes and position. Moving to another sample reads that sample’s values.

**关联需求 / Related requirements**

- BRW-PANES-04 · 指定一个窗格展示的字段 / Assign a field to one pane [口径联动 / Related behavior]：侧栏核对字段身份后，可在指定窗格内进一步查看其内容。 / After identifying a field in the sidebar, assign it to a pane for closer inspection.

### BRW-INFO-02 · 核对样本标注图层 / Inspect the sample’s annotation layers

入口动作 / Entry action

**功能说明 / Purpose**

逐层查看当前样本的人工标注和预测对象，区分不同来源的同名类别。

Inspect human and predicted objects layer by layer, distinguishing identical class names from different sources.

**入口状态与点击交互 / Availability and activation**

标注页签括号内是标注字段数量，并非检测对象数。点击打开分层内容，切换侧栏不修改标注；没有对象与没有定义图层应分别表达。

The tab count is the number of annotation fields, not detected objects. Open the layered content without editing annotations. Distinguish an empty layer from no defined layers.

**关联需求 / Related requirements**

- BRW-OVERLAY-02 · 选择参考或预测图层 / Select reference or prediction layers [口径联动 / Related behavior]：画廊中勾选的参考与预测图层在详情里可分别核对内容。 / Reference and prediction overlays chosen in the gallery can be inspected separately in detail.

### BRW-INFO-03 · 查看样本派生结果 / Inspect derived sample results

入口动作 / Entry action

**功能说明 / Purpose**

查看模型、分析或策展为当前样本补充的输出，区别于导入时的原始资料。

Inspect outputs added by models, analysis or curation separately from the originally imported data.

**入口状态与点击交互 / Availability and activation**

点击派生结果页签列出当前子集的派生字段及该行值；角标统计字段数量，而不是成功运行次数。查看不触发重算。

List the subset’s derived fields and their values for the active row. The badge counts fields rather than successful runs. Inspection does not recalculate them.

**关联需求 / Related requirements**

- BRW-COLUMN-02 · 只显示原始字段 / Show source fields only [口径联动 / Related behavior]：表格中隐藏派生列不会移除此处能够核对的派生值。 / Hiding derived columns in the table does not remove their values from this detail view.

### BRW-INFO-04 · 追溯样本来源与版本成员关系 / Trace sample origin and version membership

入口动作 / Entry action

**功能说明 / Purpose**

核对样本的来源标识及哪些发布版本包含它，判断正在检查的是哪一版数据。

Check the sample’s origin and which released versions contain it to identify the data under review.

**入口状态与点击交互 / Availability and activation**

打开来源页签保留当前样本；列出命中该样本标识的发布快照，无发布成员时提示当前草稿成员。草稿删除是单独操作，打开来源不会执行。

Open Source without changing the active sample. List released snapshots that contain its ID; indicate draft membership when none do. Draft deletion is a separate action and never runs on entry.

**关联需求 / Related requirements**

- OVW-VER-01 · 切换数据集版本 / Switch dataset version [口径联动 / Related behavior]：版本选择决定当前打开的记录，来源页签则解释其跨版本归属。 / Version selection sets the active record; Source explains its membership across versions.

### BRW-INFO-05 · 查看相似与重复排查入口 / Inspect similarity and duplicate checks

入口动作 / Entry action

**功能说明 / Purpose**

以当前样本为参考，准备在浏览结果中查找内容相近或疑似重复的成员。

Use the current sample as a reference for finding similar or potentially duplicate members.

**入口状态与点击交互 / Availability and activation**

选中页签先展示查找说明及入口，不立即执行检索。继续进入数据浏览时带入当前样本标识；不可把单纯相似的成员自动删除。

Selecting the tab shows the explanation and search entry without executing a query. Continuing into Browse carries the current sample ID. Similarity alone must never delete a member.

**关联需求 / Related requirements**

- BRW-SIM-01 · 以整条样本查找相似数据 / Find neighbors of a sample [触发目标 / Opens]：继续查找时把当前行作为整条样本检索的参考。 / Continue searching with the current row as the whole-sample reference.

### VWR-IDENTITY-01 · 查看器当前样本标识 / Identity of the sample being inspected

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确认所有窗格、标注和时间轴展示的是同一条样本，避免将相似素材的记录混淆。

Confirm that the panes, annotations and timeline describe one sample rather than another visually similar recording.

**展示格式与交互表现 / Display and behavior**

与样本展示序号分开呈现稳定标识；上一条或下一条切换时一起更新。

Show the stable identity separately from its display number. Update it whenever the reviewer moves to another sample.

**数据来源与计算口径 / Source and calculation**

从当前版本成员读取样本标识，不能以素材名、列表位置或窗格顺序代替。

Read the identifier from the selected version member, not from its file name, list position or pane order.

**关联需求 / Related requirements**

- BRW-NEXT-01 · 在详情中查看下一条样本 / Inspect the next sample [口径联动 / Related behavior]：切换样本后可通过此标识核实新的查看对象。 / After navigation, this identity verifies which sample is now under inspection.

### VWR-POSITION-01 · 样本查看窗格编号 / Pane position in the sample viewer

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用短编号区别当前布局中的多个观察位置，便于复核者说清是哪一窗的图像或时序材料。

Number the viewing positions so reviewers can identify a particular image or time-based pane when discussing the sample.

**展示格式与交互表现 / Display and behavior**

从一开始，编号跟随布局位置。放大一个窗格时保留它原来的编号，不把它重新标为第一窗。

Number panes from one by layout position. A maximized pane retains its position number rather than being relabeled as the first pane.

**数据来源与计算口径 / Source and calculation**

取该窗格在当前布局中的顺序，与选择的字段名、样本编号和相机标识分开。

Use the position within the current layout, independently of the field name, sample identifier or camera identity.

**关联需求 / Related requirements**

- BRW-PANES-04 · 指定一个窗格展示的字段 / Assign a field to one pane [口径联动 / Related behavior]：可以在保持窗格位置不变的情况下更换所观察的字段。 / The inspected field can change without changing the pane’s layout position.

### VWR-LAYERS-01 · 打开当前素材的标注叠加选项 / Open overlay options for this material

入口动作 / Entry action

**功能说明 / Purpose**

检查当前素材关联了哪些标注字段，可在查看源图或视频时对比不同结果。

Inspect annotation fields linked to the current material to compare alternative results on an image or video.

**入口状态与点击交互 / Availability and activation**

存在匹配标注字段才提供此入口。括号内统计已开启的匹配图层数，不是对象个数；打开选项不会自行切换图层。

Offer only when matching annotation fields exist. The count is the number of enabled matching layers, not the number of objects. Opening options does not toggle a layer.

**关联需求 / Related requirements**

- VWR-LAYERS-02 · 按标注字段切换叠加图层 / Toggle an annotation field’s overlay [触发目标 / Opens]：打开后才可逐个选择与该素材匹配的图层。 / Opening the menu exposes the individual layers associated with the material.

### VWR-LAYERS-02 · 按标注字段切换叠加图层 / Toggle an annotation field’s overlay

筛选与视图 / Filter or view

**功能说明 / Purpose**

分别对照某个来源的标注和原素材，不必关闭同一画面中的其他标注来源。

Compare one annotation source with the original material without hiding other annotation sources on the same image.

**选项规则与联动交互 / Options and behavior**

每个开关仅作用于对应字段。关闭后仍保留标注数据、其他图层和类别筛选；切换样本时可沿用同名字段的显示选择。

Each switch controls one field. Hiding it preserves its data, other layers and class filters. A choice may carry across samples with the same field.

**关联需求 / Related requirements**

- VWR-LAYERS-01 · 打开当前素材的标注叠加选项 / Open overlay options for this material [口径联动 / Related behavior]：菜单上的已开启图层数随该字段的勾选状态更新。 / The menu’s enabled-layer count updates with the field selection.

### VWR-LAYERS-03 · 在叠加标签上显示置信度 / Show confidence on overlay labels

筛选与视图 / Filter or view

**功能说明 / Purpose**

需要比较模型确信程度时，把对象置信度写在标签旁，不必切到原始标注内容。

Display an object’s confidence beside its label when reviewers need to assess model certainty without inspecting raw annotations.

**选项规则与联动交互 / Options and behavior**

此开关仅改变标签文字。关闭后不隐藏框或改变保留阈值；缺少置信度时不虚构一个分数。

Change label text only. Switching it off neither hides geometry nor changes the threshold. Missing confidence must not become an invented score.

**关联需求 / Related requirements**

- VWR-LAYERS-04 · 按置信度过滤当前查看器叠加 / Filter viewer overlays by confidence [口径联动 / Related behavior]：标签展示数值与按阈值过滤是两种独立操作。 / Displaying a score and filtering by a cutoff are independent operations.

### VWR-LAYERS-04 · 按置信度过滤当前查看器叠加 / Filter viewer overlays by confidence

筛选与视图 / Filter or view

**功能说明 / Purpose**

把低置信的预测对象暂时隐藏，便于与参考标注核对高置信输出。

Temporarily hide low-confidence predictions when comparing higher-confidence outputs against reference annotations.

**选项规则与联动交互 / Options and behavior**

在零至一之间调节，步长 0.05，显示两位小数。调整只重绘当前结果，不改写对象置信度或删除原始标注。

Set a threshold from zero through one in 0.05 steps, displayed to two decimals. Redraw results without editing stored scores or deleting annotations.

**关联需求 / Related requirements**

- VWR-LAYERS-02 · 按标注字段切换叠加图层 / Toggle an annotation field’s overlay [口径联动 / Related behavior]：阈值只影响已开启图层的可见结果。 / The cutoff affects visible results from enabled layers.

### VWR-LAYERS-05 · 按类别显示或隐藏叠加对象 / Show or hide an overlay class

筛选与视图 / Filter or view

**功能说明 / Purpose**

在多类别标注密集的画面中单独核查关注的类别，减少其他框的遮挡。

Isolate classes of interest in densely annotated material to reduce occlusion from unrelated objects.

**选项规则与联动交互 / Options and behavior**

每次只改变所点类别的隐藏状态；再次点击恢复。保留图层开关和置信度阈值，不修改对象所属类别。

Toggle visibility only for the selected class; click again to restore it. Preserve layer switches and confidence cutoff without changing any object’s class.

**关联需求 / Related requirements**

- VWR-LAYERS-04 · 按置信度过滤当前查看器叠加 / Filter viewer overlays by confidence [口径联动 / Related behavior]：类别和置信阈值共同决定哪些叠加对象可见。 / Class selection and the confidence cutoff jointly determine visible overlay objects.

### VWR-CLOCK-01 · 同步播放或暂停当前样本 / Play or pause a sample in sync

入口动作 / Entry action

**功能说明 / Purpose**

同时观察同一时间点的视频、声音和事件标注，避免在独立播放器上分别校时。

Inspect video, sound and event annotations at the same instant without aligning independent players manually.

**入口状态与点击交互 / Availability and activation**

从当前共享位置继续，暂停时保留进度。只有加入同步的字段联动；缺少原媒体时不能把时间轴推进当作成功播放了原片。

Resume from the shared position and retain it on pause. Only synchronized fields follow the clock. Advancing a timeline without source media is not evidence of original media playback.

**关联需求 / Related requirements**

- VWR-CLOCK-04 · 定位共享时间轴 / Seek on the shared timeline [口径联动 / Related behavior]：播放与手动定位使用同一条样本时间轴。 / Playback and manual seeking operate on the same sample timeline.

### VWR-CLOCK-02 · 共享时间轴回退一秒 / Seek one second backward in sync

入口动作 / Entry action

**功能说明 / Purpose**

让复核者重新看刚刚发生的事件，并保持各时序素材对齐。

Replay the moment immediately preceding an event without misaligning the synchronized sources.

**入口状态与点击交互 / Availability and activation**

从当前位置减一千毫秒，最早停在零；同步更新当前帧、字幕和游标，不改变播放速率。

Subtract one thousand milliseconds and clamp at zero. Update the frame, captions and playhead together without changing playback speed.

**关联需求 / Related requirements**

- VWR-CLOCK-04 · 定位共享时间轴 / Seek on the shared timeline [口径联动 / Related behavior]：回退后进度控件反映同一个时间值。 / The shared progress control reflects the new time after stepping back.

### VWR-CLOCK-03 · 共享时间轴前进一秒 / Seek one second forward in sync

入口动作 / Entry action

**功能说明 / Purpose**

快速跳过已核对的短片段，保持多个素材窗口在同一时刻。

Skip a short reviewed interval while keeping the material panes at the same instant.

**入口状态与点击交互 / Availability and activation**

从当前位置加一千毫秒，到样本时长为止；不跳到下一样本，也不把越界值写入进度。

Add one thousand milliseconds and clamp at sample duration. Do not move to the next sample or write an out-of-range playhead position.

**关联需求 / Related requirements**

- VWR-CLOCK-04 · 定位共享时间轴 / Seek on the shared timeline [口径联动 / Related behavior]：前进动作的最大值由该条样本共享时间轴决定。 / The current sample’s shared timeline supplies the maximum seek position.

### VWR-CLOCK-04 · 定位共享时间轴 / Seek on the shared timeline

筛选与视图 / Filter or view

**功能说明 / Purpose**

直接定位到同一样本的某个瞬间，联动查看图像帧、字幕或机器人状态。

Jump to an instant in the sample to inspect its frame, caption or robot state together.

**选项规则与联动交互 / Options and behavior**

允许拖动或键盘微调，范围从零至本样本时间轴末端，步长五十毫秒。游标和已同步窗格一同更新；定位不编辑任何时间边界。

Allow dragging or keyboard adjustment from zero to the sample timeline end in fifty-millisecond steps. Move the playhead and synced panes together without editing annotation boundaries.

**关联需求 / Related requirements**

- VWR-SEGMENT-01 · 按时间标注片段定位素材 / Seek to a temporal annotation [口径联动 / Related behavior]：从事件段跳转时应定位至同一时间轴上该段起点。 / Selecting an event segment must resolve to its start on this same timeline.

### VWR-CLOCK-05 · 调整同步播放速率 / Adjust synchronized playback speed

筛选与视图 / Filter or view

**功能说明 / Purpose**

慢放核对快速变化的场景，或快放浏览较长片段，同时保持各媒体相对时间不变。

Slow down fast-changing scenes or skim long clips while preserving timing relationships between media.

**选项规则与联动交互 / Options and behavior**

在 0.5、1、1.5、2 倍间选择；不改变当前位置、素材时长或已标注的起止时间。

Choose 0.5×, 1×, 1.5× or 2× without changing the current position, media duration or recorded annotation times.

**关联需求 / Related requirements**

- VWR-CLOCK-01 · 同步播放或暂停当前样本 / Play or pause a sample in sync [口径联动 / Related behavior]：共享播放按照所选倍率推进全部已同步窗格。 / Shared playback advances synchronized panes at the selected rate.

### VWR-FRAME-01 · 从视频窗格启动或暂停播放 / Play or pause from a video pane

入口动作 / Entry action

**功能说明 / Purpose**

在观看画面的位置直接控制播放，无需移到页面底部寻找时间轴。

Control playback beside the image under inspection rather than moving to the bottom timeline.

**入口状态与点击交互 / Availability and activation**

从当前样本时间继续或暂停。参与同步的视频与共享游标一致；只有具备可读原件时才显示原视频画面。

Resume or pause at the current sample time. Synchronized video follows the shared playhead; original footage requires a readable source.

**关联需求 / Related requirements**

- VWR-CLOCK-01 · 同步播放或暂停当前样本 / Play or pause a sample in sync [口径联动 / Related behavior]：窗格播放和共享播放控制的是同一样本的时间状态。 / Pane and shared playback act on the same sample clock.

### VWR-FRAME-02 · 向前回看一个画面间隔 / Step back one display interval

入口动作 / Entry action

**功能说明 / Purpose**

在动作边缘附近回看紧邻画面，便于核对目标出现时间。

Inspect the immediately preceding image near an action boundary to check when a target appeared.

**入口状态与点击交互 / Availability and activation**

每次按键将时间向前移动约三十三毫秒，起点钳制为零。此步长是时间定位，不代表对任意帧率素材都精确回退一个编码帧。

Seek backward about 33 milliseconds per press and clamp at zero. This time-based step is not a guarantee of exactly one encoded frame for every source frame rate.

**关联需求 / Related requirements**

- VWR-FRAME-03 · 向后查看一个画面间隔 / Step forward one display interval [口径联动 / Related behavior]：向后再前进同一显示间隔，可来回比对邻近画面。 / The opposite step lets the reviewer compare adjacent display instants.

### VWR-FRAME-03 · 向后查看一个画面间隔 / Step forward one display interval

入口动作 / Entry action

**功能说明 / Purpose**

在视频窗格内细看相邻时刻的差异，而不用靠反复播放或猜测进度比例。

Inspect a nearby moment in the video pane without repeatedly playing the clip or guessing a seek percentage.

**入口状态与点击交互 / Availability and activation**

每次增加约三十三毫秒，不超过样本时长。同步窗格读取新位置，不会延长标注片段或改变原视频。

Advance about 33 milliseconds up to sample duration. Synced panes read the new position without extending an annotation or changing the source video.

**关联需求 / Related requirements**

- VWR-CLOCK-04 · 定位共享时间轴 / Seek on the shared timeline [口径联动 / Related behavior]：逐次推进更新共享游标，与滑动条定位结果一致。 / Each forward step updates the same playhead as the seek control.

### VWR-SEGMENT-01 · 按时间标注片段定位素材 / Seek to a temporal annotation

入口动作 / Entry action

**功能说明 / Purpose**

从字幕、说话段或动作阶段直接跳到它在素材中的开始位置，用上下文核实标注。

Jump from a caption, speaker segment or action phase to its start in the material to verify it in context.

**入口状态与点击交互 / Availability and activation**

片段列表和同步轨道都以标注起点定位。通常按起点包含、终点排除判断当前段；最后一段允许落在样本末尾。点击不改写片段。

Seek to the annotated start from either the segment list or timeline track. Treat intervals as start-inclusive and end-exclusive except at the final endpoint. Seeking never edits a segment.

**关联需求 / Related requirements**

- VWR-CLOCK-04 · 定位共享时间轴 / Seek on the shared timeline [口径联动 / Related behavior]：点击片段后游标、视频与其他同步材料定位到相同时间。 / After selecting a segment, the playhead and synchronized material move to the same timestamp.

### VWR-WAVE-01 · 在音频窗格播放或暂停 / Play or pause the audio pane

入口动作 / Entry action

**功能说明 / Purpose**

听取时序素材中的声音并对照其他窗格中的事件，不离开当前样本。

Listen to audio while comparing events in other panes without leaving the sample.

**入口状态与点击交互 / Availability and activation**

按钮控制该窗格的播放状态；有可用原音频时联动实际播放，没有可读音频时明确说明只可核对时间轴。

Use the pane control to toggle playback. Play a readable original audio source when present; explicitly identify timeline-only inspection when no source is playable.

**关联需求 / Related requirements**

- VWR-CLOCK-01 · 同步播放或暂停当前样本 / Play or pause a sample in sync [口径联动 / Related behavior]：多素材样本中的音频窗格可与共享播放同步。 / An audio pane in a multi-material sample can follow the shared clock.

### VWR-PDF-01 · 回到上一页文档预览 / Return to the previous document page

入口动作 / Entry action

**功能说明 / Purpose**

在原页预览与提取内容之间对照时回看上一页，核实跨页信息。

Check the preceding document page while comparing extracted text with page images across a boundary.

**入口状态与点击交互 / Availability and activation**

页码减一，第一页不可再回退。同步换成该页的缩略图、文本块和可用识别框，不换文档。

Decrement the page number and disable at page one. Switch the thumbnail, text blocks and available recognition boxes together without changing documents.

**关联需求 / Related requirements**

- VWR-PDF-03 · 在当前页查看原始 PDF / Inspect the original PDF at the current page [口径联动 / Related behavior]：打开原件时应从回退后当前页继续核对。 / Opening the original should start at the currently inspected page.

### VWR-PDF-02 · 查看下一页文档预览 / Inspect the next document page

入口动作 / Entry action

**功能说明 / Purpose**

逐页核对解析是否遗漏后续页面和跨页内容。

Inspect later pages in sequence to detect missing or incomplete extraction.

**入口状态与点击交互 / Availability and activation**

只在还有下一页时推进；最后一页禁用。切换到另一份文档从该文档第一页开始，页数取自其解析结果。

Advance only while another page exists; disable at the last page. Start a different document at its first page and use that document’s parsed page count.

**关联需求 / Related requirements**

- VWR-PDF-01 · 回到上一页文档预览 / Return to the previous document page [口径联动 / Related behavior]：向前和向后翻页共享同一文档与页码边界。 / Forward and backward navigation share the same document and bounds.

### VWR-PDF-03 · 在当前页查看原始 PDF / Inspect the original PDF at the current page

入口动作 / Entry action

**功能说明 / Purpose**

从结构化解析结果回到对应原页，核实文本、布局和图片是否忠于原文件。

Return from structured extraction to the source page to verify text, layout and images against the original file.

**入口状态与点击交互 / Availability and activation**

仅当存在可读 PDF 原件时提供；展开后定位当前页，收起返回解析视图。没有原件时不能以预览图冒充原件。

Offer only for a readable original PDF. Expand at the current page and collapse back to extraction. Do not substitute a preview image for an unavailable original.

**关联需求 / Related requirements**

- VWR-PDF-02 · 查看下一页文档预览 / Inspect the next document page [口径联动 / Related behavior]：翻页会改变原件查看时使用的目标页码。 / Page navigation changes the source page opened for comparison.

### BRW-DIST-01 · 数值列值域 / Numeric range

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

读出范围内最小值与最大值，判断编号或数值字段是否落在预期区间。

Read the smallest and largest values to check the extent of a number or identifier column.

**展示格式与交互表现 / Display and behavior**

只有一种数值时只列该值；所有行都缺值时标为暂无有效值，不能显示为零。

Show one number for a constant column. Indicate no valid values for an empty column; zero is a valid observation.

**数据来源与计算口径 / Source and calculation**

读取当前分布范围内该列非空且有限的数值，分别取最小与最大，不从当前页首尾两行推断。

Take the minimum and maximum finite nonempty values across the distribution scope, independent of pagination and row order.

**关联需求 / Related requirements**

- BRW-HIST-01 · 从数值直方图筛选区间 / Filter by a numeric histogram bin [口径联动 / Related behavior]：摘要说明总值域，柱条进一步限定其中一个区间。 / The summary spans the complete range; a bar selects one interval within it.

### BRW-DIST-02 · 文本与结构化内容长度范围 / Text and structured content lengths

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示这一列最短和最长的内容，以便发现截断文本或异常长的记录。

Expose unusually short or long records by showing the shortest and longest content in the field.

**展示格式与交互表现 / Display and behavior**

文本以字数、结构化内容以字符数标示；不把内容的数字外观误当成数值区间。

Use character lengths for text and serialized structures, even when the displayed content resembles a number.

**数据来源与计算口径 / Source and calculation**

排除缺值与空串，按 Unicode 码点计数；结构化值先序列化再计数，不以存储字节数代替字符数。

Exclude missing and empty strings. Count Unicode code points, serializing structured values first; byte length is not character length.

**关联需求 / Related requirements**

- BRW-HIST-02 · 按文本或结构化内容的长度筛选 / Filter by text or serialized length [口径联动 / Related behavior]：长度柱的上下界和摘要必须使用相同的计数单位。 / Length bins must use the same units as the displayed range.

### BRW-DIST-03 · 媒体可预览数与尺寸提示 / Preview availability and media dimensions

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断当前媒体列有多少条可以打开，以及这批资源中已知的尺寸或时长。

See how many rows have a usable preview and an available example of the media dimensions or duration.

**展示格式与交互表现 / Display and behavior**

显示可预览行数；有尺寸时附宽×高，否则有时长时附秒数。该参数取自单份资源，不代表整列规格相同。

Show the number of previewable rows followed by known width and height or, otherwise, duration. This describes one asset, not every asset in the column.

**数据来源与计算口径 / Source and calculation**

每行按该字段的预览可用状态计一次，不累加附件数。尺寸或时长读取范围内首条具备相应元数据的记录，不用文件大小推算。

Count each row once by availability of its field preview, irrespective of attachment count. Read the first available media metadata; never infer duration or dimensions from file size.

**关联需求 / Related requirements**

- BRW-HIST-03 · 按媒体能否预览筛选 / Filter by media preview availability [触发目标 / Opens]：可用性分布允许单独查看没有可用预览的样本。 / Availability bins isolate rows with no usable preview.

### BRW-DIST-04 · 枚举类别数与首位占比 / Distinct categories and leading share

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看类别集中程度，快速识别几乎恒定的枚举或标注类别。

Identify near-constant categorical fields and dominant annotation labels.

**展示格式与交互表现 / Display and behavior**

显示不同非空类别数及出现最多者所占的整数百分比；多标签字段各类可同时出现，占比总和可以超过百分之百。

Show the distinct category count and the leading share rounded to a whole percent. Shares may sum above 100 percent in multilabel fields.

**数据来源与计算口径 / Source and calculation**

首位占比＝包含该类别的样本行数除以范围总行数。空值占分母但不构成类别，同一行同类多个标注只计一次。

Divide rows containing the leading category by all scoped rows. Missing values remain in the denominator and repeated objects of one class count once per row.

**关联需求 / Related requirements**

- BRW-HIST-04 · 按类别分布筛选样本 / Filter by a category distribution [触发目标 / Opens]：选择色带中的类别可以复查构成该占比的样本。 / Selecting the category band opens the population behind its share.

### BRW-OBJECTS-01 · 单条样本的标注项数 / Annotation instances on one sample

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分一条样本有多少个标注对象和这条样本出现过多少种类别。

Distinguish the number of annotated instances on one sample from the number of distinct labels.

**展示格式与交互表现 / Display and behavior**

数量后最多列出三个标签及各自次数。同一标签的多个对象计为多项；已给出的空列表显示零项。

Show the total and up to three labels with their frequencies. Separate objects count separately even with the same label; an explicitly empty list has zero instances.

**数据来源与计算口径 / Source and calculation**

解析当前行当前标注字段的对象或分段集合，按集合长度计数。字段未提供时显示缺值，不并入同一行的另一预测层。

Count the decoded objects or segments for this row and field. An absent field stays missing; other prediction layers never contribute to the total.

**关联需求 / Related requirements**

- BRW-INFO-02 · 核对样本标注图层 / Inspect the sample’s annotation layers [触发目标 / Opens]：打开标注页签可核对摘要所指图层中的逐项对象。 / Inspect the individual objects behind the count on the annotation tab.

### BRW-PAGE-01 · 选择每页样本数 / Change samples per page

筛选与视图 / Filter or view

**功能说明 / Purpose**

在逐行复核和较大批量浏览间调整当前样本表一次展示多少条。

Choose a page length suited to close inspection or scanning a larger set of rows.

**选项规则与联动交互 / Options and behavior**

仅接受 20、50 或 100 条；更改后回到第一页，沿用原查询、排序和勾选。末页不足时只展示实际命中行。

Offer 20, 50 and 100 rows. Return to page one without changing the query, sort or selection. A short final page contains only actual matches.

**关联需求 / Related requirements**

- BRW-PICK-02 · 勾选当前页 / Select the current page [口径联动 / Related behavior]：本页勾选的范围随分页大小变化，不代表命中总数。 / Selecting this page acts on the new page length rather than the entire result count.

### BRW-PAGE-02 · 查看上一页记录 / View the preceding page

入口动作 / Entry action

**功能说明 / Purpose**

在同一结果集中向前翻一页，找回刚看过的记录。

Return to the preceding page of records within the current result set.

**入口状态与点击交互 / Availability and activation**

保留筛选和排序，页号减一；位于第一页或结果为空时禁用，不循环至末页。

Subtract one from the current page without changing filters or sort order. Disable on page one, including an empty result; never wrap to the end.

**关联需求 / Related requirements**

- BRW-PAGE-03 · 查看下一页记录 / View the following page [口径联动 / Related behavior]：可用下一页返回先前阅读的位置。 / The next-page action returns to the page just left.

### BRW-PAGE-03 · 查看下一页记录 / View the following page

入口动作 / Entry action

**功能说明 / Purpose**

继续查看尚未显示的下一批命中记录，分页不会改变结果集成员。

Read the next group of matching records without changing result membership.

**入口状态与点击交互 / Availability and activation**

当前页最后一条后还有记录时启用，页号加一；恰好满页但没有更多结果时也禁用。

Advance by one only when more records follow this page. Disable at the end even when the last page is completely full.

**关联需求 / Related requirements**

- BRW-PAGE-02 · 查看上一页记录 / View the preceding page [口径联动 / Related behavior]：上一页可返回原页复核，无需重新检索。 / Return to the previous page to review it without issuing a different search.

### VWR-CT-01 · 打开 CT 序列阅片窗 / Open the CT series viewer

入口动作 / Entry action

**功能说明 / Purpose**

在同一阅片窗比较相邻切片，调节灰度对比度以复核结节边界。

Inspect adjacent slices in one viewer and adjust grayscale contrast to review nodule boundaries.

**入口状态与点击交互 / Availability and activation**

有切片资源时可展开或收起。以 8 位灰度预览时标明单位，不把预览级数解释为原始组织衰减值。

Expand or collapse when a slice resource exists. Label an 8-bit grayscale preview as such; its display levels are not tissue attenuation measurements.

**关联需求 / Related requirements**

- VWR-CT-02 · 调整切片窗宽 / Adjust slice window width [触发目标 / Opens]：展开后可调整窗宽，以不同对比度观察同一切片。 / Opening the viewer exposes the width control for comparing contrast on the same slice.

### VWR-CT-02 · 调整切片窗宽 / Adjust slice window width

筛选与视图 / Filter or view

**功能说明 / Purpose**

改变映射到黑白两端的灰度跨度，便于观察相近灰度之间的差别。

Adjust the grayscale span mapped to black and white to inspect differences between similar pixel values.

**选项规则与联动交互 / Options and behavior**

8 位预览默认宽度 180，可选 1 至 255；以当前窗位为中心线性拉伸，区间外截断。调整不修改源影像。

For an 8-bit preview start at width 180 and accept 1 through 255. Stretch linearly about the selected level and clip outside the window without altering the source.

**关联需求 / Related requirements**

- VWR-CT-03 · 调整切片窗位 / Adjust slice window level [口径联动 / Related behavior]：窗位决定同一窗宽应用在哪一段灰度上。 / Window level positions this width on the grayscale range.

### VWR-CT-03 · 调整切片窗位 / Adjust slice window level

筛选与视图 / Filter or view

**功能说明 / Purpose**

移动当前窗宽的灰度中心，在保持对比跨度时查看不同亮度区间。

Move the center of the grayscale window while retaining its span to inspect a brighter or darker range.

**选项规则与联动交互 / Options and behavior**

默认中心为 120 级，可从 0 调至 255。改变中心后重绘当前切片，不切换样本，也不更改结节测量值。

Start at gray level 120 and allow levels 0 through 255. Redraw the current slice without changing the selected sample or any nodule measurement.

**关联需求 / Related requirements**

- VWR-CT-02 · 调整切片窗宽 / Adjust slice window width [口径联动 / Related behavior]：窗宽保持独立，二者共同决定当前可见灰阶。 / Width remains independent; the two settings determine the displayed gray levels.

### VWR-CT-04 · 按顺序切换 CT 切片 / Step through CT slices

筛选与视图 / Filter or view

**功能说明 / Purpose**

沿当前阅片顺序定位另一张切片，同时读取与之绑定的报告和标注。

Locate another slice in the current review order and load its corresponding report and annotations.

**选项规则与联动交互 / Options and behavior**

位置限制于首张与末张之间，按样本标识更新详情；沿用已选窗宽和窗位，不把前一张的结节框套到新图。

Constrain the position to the available slices and switch details by sample identifier. Preserve window settings but never reuse a previous slice’s boxes.

**关联需求 / Related requirements**

- VWR-CT-01 · 打开 CT 序列阅片窗 / Open the CT series viewer [口径联动 / Related behavior]：序列顺序来自阅片窗当前允许查看的切片集合。 / The slice sequence is restricted to the viewer’s current review population.

### EVL-MODE-01 · 选择评价任务类型 / Choose the evaluation task

筛选与视图 / Filter or view

**功能说明 / Purpose**

按预测结果的形态选择评价方法，避免用检测框指标评价分类、转写或文本回答。

Choose a scoring method compatible with the prediction, rather than applying box metrics to classifications, transcripts or answers.

**选项规则与联动交互 / Options and behavior**

更换类型后重列可用目标、参考层及预测层。只有已有结果可以配对时展示指标；切换方法不触发模型推理。

Rebuild target, reference and prediction choices for the new method. Show scores only for comparable outputs; switching methods does not invoke inference.

**关联需求 / Related requirements**

- EVL-TARGET-01 · 选择评价目标资源 / Choose the resource being scored [口径联动 / Related behavior]：任务决定哪些媒体或文本字段可以作为评价目标。 / The task determines which media or text fields qualify as targets.

### EVL-TARGET-01 · 选择评价目标资源 / Choose the resource being scored

筛选与视图 / Filter or view

**功能说明 / Purpose**

识别要比较的样本内资源，例如双目样本的左图而非右图。

Identify the resource within each sample, such as the left image rather than its stereo partner.

**选项规则与联动交互 / Options and behavior**

只提供本子集与任务兼容的字段。更换目标后两侧来源都按其目标绑定重新筛选，失效来源需重选，不能跨图配对。

Offer compatible fields from this subset. Refilter both sources by their target binding; require a replacement for a stale choice and never compare boxes across images.

**关联需求 / Related requirements**

- EVL-TRUTH-01 · 指定评价参考层 / Choose the reference layer [口径联动 / Related behavior]：可信参考须指向选中的资源才能用于逐样本配对。 / A reference must target this resource before it can participate in sample matching.

### EVL-TRUTH-01 · 指定评价参考层 / Choose the reference layer

筛选与视图 / Filter or view

**功能说明 / Purpose**

选择作为比较基准的人工真值或明确标识的替代参考，将两者的证据强度区分展示。

Select the human ground truth or an explicitly identified substitute reference so their evidentiary strength stays clear.

**选项规则与联动交互 / Options and behavior**

优先选择属于同一资源的真值。没有独立真值时不得将相对另一份输出的一致度称作准确率；取消参考后撤下旧分数。

Prefer ground truth for the same resource. Agreement with another output must not be reported as accuracy. Remove obsolete scores when the reference is cleared.

**关联需求 / Related requirements**

- EVL-PRED-01 · 指定待评价预测层 / Choose predictions to score [口径联动 / Related behavior]：预测来源必须独立于参考，防止数据与自身得到满分。 / The prediction must differ from the reference to prevent self-comparisons.

### EVL-PRED-01 · 指定待评价预测层 / Choose predictions to score

筛选与视图 / Filter or view

**功能说明 / Purpose**

在同一资源的多个模型输出之间选定本次待核对的一层。

Choose which of several model outputs for the same resource to evaluate.

**选项规则与联动交互 / Options and behavior**

排除已选作参考的字段，只列兼容任务的预测。来源失效时保留待重选提示；逐样本区分缺失输出和有效空结果。

Exclude the selected reference and list only compatible predictions. Flag a stale choice for replacement, distinguishing missing outputs from valid empty results per sample.

**关联需求 / Related requirements**

- EVL-RECALL-01 · 检测召回率 / Detection recall [上游数据 / Data source]：有效空检测仍可能有漏检，缺失预测则不能当作已评价。 / An empty detection result can contain misses; an absent prediction is not an evaluated result.

### EVL-RANGE-01 · 展开评价范围选项 / Open evaluation scope options

入口动作 / Entry action

**功能说明 / Purpose**

在修改统计分母前查看评价正在使用的样本范围。

Inspect the population used by the evaluation before changing its denominator.

**入口状态与点击交互 / Availability and activation**

点击更改范围展开范围选择器；展开或关闭本身保留当前样本集合与已有指标。

Open Change scope to expose the population selector. Expanding or collapsing it alone preserves the sample set and displayed metrics.

**关联需求 / Related requirements**

- EVL-RANGE-02 · 选择分析或评价样本范围 / Choose the analysis or evaluation population [触发目标 / Opens]：展开后才可从当前查询换为整个子集。 / The expanded selector allows switching from query matches to the complete subset.

### EVL-RANGE-02 · 选择分析或评价样本范围 / Choose the analysis or evaluation population

筛选与视图 / Filter or view

**功能说明 / Purpose**

区分重现浏览页当前命中集合与分析整个子集两种统计边界。

Distinguish analysis of current browse matches from analysis of an entire subset.

**选项规则与联动交互 / Options and behavior**

选当前筛选结果时沿用浏览查询；选子集全部时包含该子集各划分。显示各自样本数并重新计算，不清除原有浏览条件。

Use browse predicates for current matches. For the entire subset, include all its splits. Display the population sizes and recompute without clearing the original browse query.

**关联需求 / Related requirements**

- EVL-AP-01 · 平均精度：交并比 0.50 / Mean average precision at 0.50 overlap [上游数据 / Data source]：平均精度只使用所选范围内可配对的记录。 / Average precision uses comparable observations from this selected population.

### EVL-IOU-01 · 设置检测框匹配阈值 / Set box overlap for matching

筛选与视图 / Filter or view

**功能说明 / Purpose**

规定预测框必须与同类真值框重合到什么程度，才算一次正确定位。

Set how closely a predicted box must overlap a ground-truth box of its class to count as a correct localization.

**选项规则与联动交互 / Options and behavior**

阈值 0.10 至 0.95，步长 0.05。交并比＝交集面积／并集面积，等于阈值可匹配；阈值改变时重算当前工作点，不改平均精度的固定阈值网格。

Allow 0.10–0.95 in increments of 0.05. Divide intersection area by union area; equality qualifies. Recompute the operating point without changing the fixed overlap grid for average precision.

**关联需求 / Related requirements**

- EVL-PREC-01 · 检测精确率 / Detection precision [口径联动 / Related behavior]：提高匹配门槛可能令原来的正确检测计入误检。 / A stricter overlap cutoff can turn a previously correct localization into a false detection.

### EVL-CONF-01 · 设置检测置信度下限 / Set minimum detection confidence

筛选与视图 / Filter or view

**功能说明 / Purpose**

模拟按指定置信度保留检测结果，评估精确率与召回率的取舍。

Assess the precision–recall tradeoff when suppressing detections below a chosen confidence.

**选项规则与联动交互 / Options and behavior**

从 0 至 1 按 0.05 调整，保留等于下限及以上的预测。未附置信度的结果不按低分丢弃；不截断平均精度所需的完整排序。

Use 0–1 in 0.05 increments, keeping scores at or above the cutoff. Do not discard unscored predictions as low-confidence detections or truncate the ranking used for average precision.

**关联需求 / Related requirements**

- EVL-RECALL-01 · 检测召回率 / Detection recall [口径联动 / Related behavior]：提高置信度可能移除正解，使同一批真值出现新的漏检。 / Raising the confidence cutoff can remove a correct prediction and leave its reference object unmatched.

### EVL-SLICE-01 · 选择切片对比维度 / Choose a dimension for slice comparison

筛选与视图 / Filter or view

**功能说明 / Purpose**

按天气、场景、划分等分组比较同一工作点的结果，定位模型在哪类输入上漏检较多。

Compare one operating point across weather, scene or split to locate populations with more missed objects.

**选项规则与联动交互 / Options and behavior**

优先使用已知枚举或低基数字符串，维度失效则回到划分。缺值独立归入未知组；仅改变分组，不改变整体评价范围。

Offer known categories or low-cardinality string fields and fall back to split if invalid. Group missing values as unknown; regrouping does not change the overall evaluation population.

**关联需求 / Related requirements**

- EVL-RECALL-01 · 检测召回率 / Detection recall [口径联动 / Related behavior]：切片召回率在本组内重算，以便与整体漏检程度比较。 / Recompute recall within each slice to compare its missed-object rate against the aggregate.

### EVL-AP-01 · 平均精度：交并比 0.50 / Mean average precision at 0.50 overlap

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

比较检测器在严格固定的重叠门槛下，从高置信度到低置信度的整体表现。

Summarize detection quality across the confidence ranking at a fixed overlap of 0.50.

**展示格式与交互表现 / Display and behavior**

以 0 至 1 的数显示，最多三位小数。无真值支持的类别不参与平均；所有类别都无真值显示空值，存在真值但没有预测则为零。

Display 0–1 with up to three decimals. Exclude unsupported classes; no supported classes yields an undefined value, whereas references without predictions yield zero.

**数据来源与计算口径 / Source and calculation**

分类别按置信度降序，一条预测只配同样本同类未占用且交并比最高的真值（至少 0.50）。合并同分工作点；在 101 个召回位置 r＝0,0.01,…,1 取召回≥r 的最高精确率，无点取零。先平均这 101 项，再等权平均有真值的类别。

Rank predictions per class by descending confidence. Match each to the best unused same-class reference in the same sample with overlap ≥0.50. Pool tied scores. At 101 recall levels from 0 to 1, take the highest precision at or above that recall, or zero if unreachable. Average those values, then equally weight supported classes.

**关联需求 / Related requirements**

- EVL-AP-02 · 平均精度：交并比 0.50 至 0.95 / Mean average precision across overlap thresholds [口径联动 / Related behavior]：多阈值指标沿用同一排序与积分，并增加更严格的定位门槛。 / The multi-threshold metric retains this ranking and integration rule at stricter overlap cutoffs.

### EVL-AP-02 · 平均精度：交并比 0.50 至 0.95 / Mean average precision across overlap thresholds

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分大致检出目标与在多个定位精度要求下均能准确框出目标的模型。

Distinguish finding an object approximately from locating it consistently under stricter overlap requirements.

**展示格式与交互表现 / Display and behavior**

与固定 0.50 指标并列，取值 0 至 1；不受置信度或工作点匹配滑块影响。没有参考框的范围显示不可计算。

Present alongside the fixed 0.50 result on a 0–1 scale. Operating-point controls do not alter it. A scope without reference boxes has no defined score.

**数据来源与计算口径 / Source and calculation**

在 0.50、0.55 直至 0.95 共十个门槛独立重置真值占用状态，分别求各有真值类别的 101 点插值平均精度。对所有类别与十个门槛的组合等权取均值，不按类别样本量加权。

Reset matches independently at each of the ten overlaps from 0.50 to 0.95 in steps of 0.05. Compute 101-point interpolated AP for each supported class at each threshold, then average all class–threshold pairs equally.

**关联需求 / Related requirements**

- EVL-AP-01 · 平均精度：交并比 0.50 / Mean average precision at 0.50 overlap [上游数据 / Data source]：第一个门槛的结果应与单列的 0.50 平均精度一致。 / The first threshold must reproduce the separately displayed mean AP at 0.50.

### EVL-PREC-01 · 检测精确率 / Detection precision

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

回答当前保留的预测框中有多少比例正确定位了同类别的真实对象。

Measure what fraction of retained predictions correctly localize a reference object of the same class.

**展示格式与交互表现 / Display and behavior**

显示 0 至 1 的比例；没有保留的预测框显示横线，而有预测但无一正确应显示零。

Show a ratio from 0 to 1. No retained predictions yields a dash; retained predictions with no correct match yield zero.

**数据来源与计算口径 / Source and calculation**

精确率＝正确匹配数／（正确匹配数＋误检数）。按置信度降序在同一样本内一对一匹配；重复预测只允许一个命中。按当前汇总范围先加计数后相除，不平均样本百分比。

Precision = true positives / (true positives + false positives). Match one-to-one within a sample in confidence order; only one duplicate may claim a reference. Sum counts within the displayed population before dividing.

**关联需求 / Related requirements**

- EVL-CONF-01 · 设置检测置信度下限 / Set minimum detection confidence [上游数据 / Data source]：只有通过该置信度下限的预测才进入精确率分母。 / Only predictions surviving the confidence cutoff enter this denominator.

### EVL-RECALL-01 · 检测召回率 / Detection recall

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

回答实际参考框中有多少被同类预测检出，用于判断漏检程度。

Measure what fraction of reference objects have a correct same-class detection.

**展示格式与交互表现 / Display and behavior**

零表示有真值但全部漏检；分母为零显示横线。分组时必须按该类别或切片范围独立取分母。

Zero means all existing references were missed. Show a dash for an empty denominator. Use references local to the class or slice for grouped results.

**数据来源与计算口径 / Source and calculation**

召回率＝正确匹配数／（正确匹配数＋漏检数）。真值最多匹配一次，位置正确但类别错误仍是参考类别的一次漏检，不能同时计作正确。

Recall = true positives / (true positives + false negatives). Each reference can match once. A correct location with the wrong class remains a miss for the reference class.

**关联需求 / Related requirements**

- EVL-IOU-01 · 设置检测框匹配阈值 / Set box overlap for matching [上游数据 / Data source]：匹配所需的最低重叠程度决定哪些真值算作已检出。 / The overlap cutoff determines which reference objects qualify as detected.

### EVL-MATRIX-01 · 从混淆矩阵查看对象事件 / Inspect object events from a confusion cell

入口动作 / Entry action

**功能说明 / Purpose**

沿真值类别与预测类别的交叉格追溯错分，或分别从背景行和未检出列定位误检与漏检。

Trace a class confusion at the intersection of truth and prediction, or use the background row and missed column for spurious and missing detections.

**入口状态与点击交互 / Availability and activation**

格内数字是对象事件数。非零可打开包含这些事件的去重样本名单；同一样本多个事件只列一次。零格禁用，不发起空名单跳转。

The cell counts object events. Open a nonzero cell to browse distinct samples containing its events; multiple events can belong to one sample. Disable empty cells.

**关联需求 / Related requirements**

- EVL-IOU-01 · 设置检测框匹配阈值 / Set box overlap for matching [上游数据 / Data source]：跨类别混淆也要求框位置满足当前交并比门槛。 / A cross-class confusion still requires sufficient spatial overlap at the current threshold.

### EVL-SAVE-01 · 保存检测评价快照 / Save a detection evaluation snapshot

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

让复核人员能重现这次评价，并在样本表查看各条记录的正确检测、误检、漏检和匹配重叠程度。

Preserve a reproducible evaluation and expose correct detections, false alarms, misses and matched overlap for individual samples.

**前置条件与完整交互规则 / Prerequisites and interaction**

仅数据集管理者可保存。要求同一目标资源有有效的参考和预测配对，至少一条可评价；未计分的样本留空，不能写入全零结果。

Require dataset management access, compatible reference and prediction sources on one target and at least one evaluable sample. Unscored rows retain missing values rather than all-zero results.

**数据变更与后端接口契约 / Data changes and API contract**

提交到 POST /datasets/{datasetId}/versions/{version}/evaluations，携带子集、范围样本标识、来源修订、两项阈值、类别映射与切片维度。按提交键去重；在同一事务创建评价运行并登记四个派生字段修订。

Submit subset, scoped sample identifiers, source revisions, both thresholds, label mapping and slice dimension to POST /datasets/{datasetId}/versions/{version}/evaluations. Deduplicate by submission key; commit the run and four derived-field revisions together.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

校验失败 → 保留配置；保存成功 → 返回运行标识，切换同版本同子集的生效派生修订，旧运行仍可追溯。事务失败不得留下部分新列或成功回执。

Invalid input → retain configuration. Success → return the run identifier and activate the new revisions within this subset and version while preserving older runs. Roll back partial columns and withhold success on failure.

**关联需求 / Related requirements**

- OVW-TAB-05 · 打开数据集运行记录 / Open dataset run history [触发目标 / Opens]：保存后可在运行记录按标识找回固定范围与当时指标。 / Run history retrieves the saved population and scores by the returned identifier.

### CAN-CONFIG-01 · 调整画布输入与投影配置 / Configure canvas inputs and projection

入口动作 / Entry action

**功能说明 / Purpose**

在生成二维坐标前确定分析哪些字段、用哪种向量表示以及处理哪些样本。

Choose the analyzed fields, vector representation and sample population before building a projection.

**入口状态与点击交互 / Availability and activation**

从空画布或已有结果均可打开配置；打开不启动作业。已有画布保持可读，确认新的生成任务后才更新相应运行记录。

Open from an empty or existing canvas without starting a job. Keep existing results readable until a new build is submitted and tracked.

**关联需求 / Related requirements**

- CAN-BUILD-01 · 构建或刷新二维语义画布 / Build or refresh a semantic projection [触发目标 / Opens]：生成任务需要已确认的输入、向量模型和投影选择。 / A build needs a resolved input recipe, vector model and projection choice.

### CAN-BUILD-01 · 构建或刷新二维语义画布 / Build or refresh a semantic projection

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

把同版本中可比较的样本投影到二维空间，供用户检查聚类邻域并圈出待复核样本。

Project comparable samples within one version into two dimensions for neighborhood inspection and review selection.

**前置条件与完整交互规则 / Prerequisites and interaction**

固定范围与输入字段；输入为空、不兼容或没有可处理样本时说明原因。已有排队或进行中的同一作业时打开进度，不能重复提交。

Capture scope and input fields. Explain invalid inputs or an empty eligible population. Open progress for an existing queued or active build instead of submitting it again.

**数据变更与后端接口契约 / Data changes and API contract**

POST /datasets/{datasetId}/versions/{version}/projections 携带子集、成员标识、字段与模型修订、向量后端和降维配置。按输入签名复用向量，只补缺失或变化项；以提交键去重并返回运行标识。

POST /datasets/{datasetId}/versions/{version}/projections accepts subset, member identifiers, field and model revisions, vector backend and projection settings. Reuse vectors by input signature, rebuild missing or changed inputs and deduplicate submissions by key. Return a run identifier.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

排队 → 向量补齐 → 计算坐标 → 登记结果。逐样本记录失效或失败原因；部分完成只绘成功点，整批失败保留先前可读投影并允许核对原因。

Queue → resolve vectors → compute coordinates → register the projection. Retain individual exclusion reasons. Draw successful points on partial completion and keep the previous readable projection when an entire build fails.

**关联需求 / Related requirements**

- CAN-OMIT-01 · 查看未显示的画布成员 / Inspect members missing from the canvas [触发目标 / Opens]：结果的逐项排除原因供未显示样本明细使用。 / Per-sample exclusion reasons feed the omitted-samples inspection.

### CAN-OMIT-01 · 查看未显示的画布成员 / Inspect members missing from the canvas

入口动作 / Entry action

**功能说明 / Purpose**

分清样本没有向量、坐标生成失败和已被筛选隐藏三类问题，以便选择补建或清除筛选。

Distinguish missing vectors, failed projection and points hidden by current filters before deciding whether to rebuild.

**入口状态与点击交互 / Availability and activation**

有未显示样本时打开原因明细。已生成但被筛掉的点标为隐藏，不把它们重复送入向量计算。

Open reason details when any members are absent. Mark projected but filtered points as hidden rather than sending them through vector computation again.

**关联需求 / Related requirements**

- CAN-BUILD-01 · 构建或刷新二维语义画布 / Build or refresh a semantic projection [上游数据 / Data source]：只有真正缺失的向量或坐标才需要重新构建。 / Only missing vectors or coordinates call for a rebuild.

### CAN-COLOR-01 · 改变画布点的着色依据 / Color canvas points by a field

筛选与视图 / Filter or view

**功能说明 / Purpose**

在相同坐标上比较来源、标签或聚类分组，判断局部邻域是否由某个属性主导。

Compare source values, labels or cluster assignments at fixed coordinates to inspect neighborhood composition.

**选项规则与联动交互 / Options and behavior**

可选统一颜色、标量字段和可用的派生分组；仅在已有结果时提供聚类和独特性。切换仅重绘颜色，不提交投影作业。

Offer one color, scalar fields and available derived groups. Show cluster and uniqueness options only when available. Recolor without launching a new projection.

**关联需求 / Related requirements**

- CAN-BUILD-01 · 构建或刷新二维语义画布 / Build or refresh a semantic projection [上游数据 / Data source]：点的位置来自同一份投影，不因颜色映射重新布局。 / Point positions come from the same projection regardless of coloring.

### CAN-FACET-01 · 选择画布筛选字段 / Choose a canvas filter field

筛选与视图 / Filter or view

**功能说明 / Purpose**

先指定要观察的属性，例如天气、数据来源或已有预标注结果，再选具体取值。

Choose an attribute such as weather, source or an existing prediction before selecting a value.

**选项规则与联动交互 / Options and behavior**

只列可按值比较的字段和结果。换字段时清除上一个字段的值与临时圈选，重新列出新字段在投影样本中的取值。

Offer comparable fields and result attributes. Changing fields clears the old value and pending selection and rebuilds choices from projected samples.

**关联需求 / Related requirements**

- CAN-FACET-02 · 按字段取值隐藏或显示点 / Filter canvas points by value [触发目标 / Opens]：取值候选取决于此处选中的字段，不能跨字段沿用。 / Value choices belong to the selected field and cannot carry across fields.

### CAN-FACET-02 · 按字段取值隐藏或显示点 / Filter canvas points by value

筛选与视图 / Filter or view

**功能说明 / Purpose**

在已有二维布局中隔离某一组样本，而不改变样本坐标或源数据。

Isolate a group within an existing projection without changing coordinates or source records.

**选项规则与联动交互 / Options and behavior**

取值精确匹配，并与样本搜索相交。选全部取消此值约束；更改后清除原临时圈选及框选区域，侧栏预览与点集同步。

Match the value exactly and intersect with the sample query. All removes the value constraint. Clear stale selections and the selection rectangle, keeping the sidebar aligned with visible points.

**关联需求 / Related requirements**

- CAN-FIND-01 · 搜索画布内的样本 / Search plotted samples [口径联动 / Related behavior]：字段值与编号搜索共同决定当前可见的点集合。 / The chosen value and sample query jointly determine visible points.

### CAN-CLEAR-01 · 清除画布筛选和搜索 / Clear canvas filters and search

入口动作 / Entry action

**功能说明 / Purpose**

在局部检查后重新显示当前投影中的全部可用点。

Return from a narrowed inspection to all available points in the current projection.

**入口状态与点击交互 / Availability and activation**

存在关键词或字段值时展示。清空文字、字段值及待确认圈选，保留输入配置和投影；缺少坐标的成员不会因清除筛选出现。

When a query or field value is active, clear it and the provisional selection. Preserve configuration and projection; members without coordinates do not appear simply because filters were cleared.

**关联需求 / Related requirements**

- CAN-OMIT-01 · 查看未显示的画布成员 / Inspect members missing from the canvas [口径联动 / Related behavior]：清除后仍不可见的样本可从未显示原因继续核对。 / Inspect omission reasons for members still absent after clearing filters.

### CAN-ZOOM-01 · 放大画布视野 / Zoom into the canvas

入口动作 / Entry action

**功能说明 / Purpose**

放大邻近点之间的视觉间距，便于准确选择密集区域中的样本。

Increase screen separation between neighboring points for more precise review.

**入口状态与点击交互 / Availability and activation**

每次提升 0.2 倍，最高三倍；点的投影值与当前筛选保持不变，圈选按变换后的屏幕位置计算。

Increase scale by 0.2 to a maximum of 3×. Keep projection coordinates and filters unchanged and hit-test using transformed display positions.

**关联需求 / Related requirements**

- CAN-BOX-01 · 矩形圈选画布样本 / Select samples inside a rectangle [口径联动 / Related behavior]：框选需要使用当前放大后的显示坐标定位样本。 / Box selection uses displayed positions at the current magnification.

### CAN-ZOOM-02 · 缩小画布视野 / Zoom out of the canvas

入口动作 / Entry action

**功能说明 / Purpose**

把更多聚类邻域放回同一视野，便于查看离群点与整体分布的相对位置。

Bring multiple neighborhoods into view to compare outliers with the overall distribution.

**入口状态与点击交互 / Availability and activation**

每次减少 0.2 倍，最低 0.5 倍；不清除已选样本，不因缩放而重新计算向量或聚类。

Reduce scale by 0.2 to a minimum of 0.5×. Preserve selection and do not recompute vectors or clusters.

**关联需求 / Related requirements**

- CAN-ZOOM-03 · 重置画布视野 / Restore the initial canvas viewport [口径联动 / Related behavior]：缩小仍保留平移偏移，若要回到初始原点应使用重置视野。 / Zooming out retains pan offset; use reset to restore the original origin.

### CAN-ZOOM-03 · 重置画布视野 / Restore the initial canvas viewport

入口动作 / Entry action

**功能说明 / Purpose**

在多次平移或缩放后找回画布原始坐标范围。

Recover the original viewport after panning and zooming through a projection.

**入口状态与点击交互 / Availability and activation**

归零水平与垂直平移、恢复一倍缩放并清除框选矩形；不切换投影、不更改字段筛选或提交样本选择。

Reset both pan offsets, return to 1× and clear the selection rectangle. Do not switch projection, change filters or commit selection.

**关联需求 / Related requirements**

- CAN-PAN-01 · 平移画布视野 / Pan the canvas [口径联动 / Related behavior]：重置撤销观察视角的位移，而不改变点的位置数据。 / Reset undoes viewing offsets without changing the projected point data.

### CAN-VIEW-01 · 切换画布样本列表与画廊 / Switch the canvas sample preview layout

筛选与视图 / Filter or view

**功能说明 / Purpose**

列表便于核对标识，画廊便于快速辨认媒体，同时保持与点云上的同一批样本对应。

Use the list to inspect identities and the gallery to recognize media while retaining the same projected population.

**选项规则与联动交互 / Options and behavior**

列表和画廊互斥，只改变侧栏排列。切换保留预览字段、筛选、当前圈选与投影位置。

List and gallery are mutually exclusive sidebar layouts. Preserve field choice, filtering, current selection and projected coordinates.

**关联需求 / Related requirements**

- CAN-PREVIEW-01 · 选择侧栏样本预览字段 / Choose the sidebar preview field [口径联动 / Related behavior]：侧栏两种布局都显示选定的同一个预览字段。 / Both sidebar layouts use the same selected preview field.

### CAN-SAMPLE-01 · 限定画布侧栏的样本范围 / Choose which samples appear beside the canvas

筛选与视图 / Filter or view

**功能说明 / Purpose**

在当前可见点与已有选择的交集中核对样本，避免看见其他子集或被隐藏的成员。

Inspect visible projected samples or their intersection with the established selection, excluding hidden or unrelated members.

**选项规则与联动交互 / Options and behavior**

切换到已选样本只列既在可见点集中又在已提交选择中的标识。切换清空临时圈选；没有交集时明确为空。

Selected shows only visible points whose identifiers belong to the committed selection. Switching clears the temporary selection and explicitly shows an empty intersection.

**关联需求 / Related requirements**

- CAN-PICK-01 · 增减画布待选样本 / Toggle a provisional canvas sample [口径联动 / Related behavior]：临时圈选尚未加入选择时，不能算作已提交的成员。 / A pending pick is not yet a member of the committed selection.

### CAN-PREVIEW-01 · 选择侧栏样本预览字段 / Choose the sidebar preview field

筛选与视图 / Filter or view

**功能说明 / Purpose**

在不离开画布的情况下核查同一批点的图像、文本或其他字段内容。

Inspect images, text or other fields of the same projected records without leaving the canvas.

**选项规则与联动交互 / Options and behavior**

候选取自当前子集字段规则；选择后按字段类型读取各行对应值，多资源列显示数量。它不替换向量输入或重新计算坐标。

Choose from this subset’s schema and render each row’s value by type, including counts for multi-asset fields. This does not replace the vector input or recompute coordinates.

**关联需求 / Related requirements**

- CAN-VIEW-01 · 切换画布样本列表与画廊 / Switch the canvas sample preview layout [口径联动 / Related behavior]：切换列表和画廊应保持当前预览字段不变。 / Changing sidebar layout should preserve this field choice.

### CAN-PICK-01 · 增减画布待选样本 / Toggle a provisional canvas sample

筛选与视图 / Filter or view

**功能说明 / Purpose**

在侧栏逐个补选或排除样本，精调准备加入共享选择的名单。

Refine a provisional review set one sample at a time before adding it to the shared selection.

**选项规则与联动交互 / Options and behavior**

复选框按样本标识独立切换，不触碰其他待选项；同步点的选中状态，只有确认加入时才改变共享选择。

Toggle the individual identifier while retaining other provisional picks. Reflect the choice on its point and change shared selection only on explicit addition.

**关联需求 / Related requirements**

- CAN-SAMPLE-01 · 限定画布侧栏的样本范围 / Choose which samples appear beside the canvas [口径联动 / Related behavior]：共享选择与临时圈选是不同范围，切换预览时需要区分。 / Committed and provisional selections represent different preview populations.

### CAN-FOCUS-01 · 从侧栏聚焦单个投影样本 / Focus a single projected sample

入口动作 / Entry action

**功能说明 / Purpose**

点击预览内容，把当前复核目标收拢到对应样本并在画布上定位该点。

Focus the review on one sidebar item and highlight its corresponding point.

**入口状态与点击交互 / Availability and activation**

以点击的样本标识替换临时圈选，不直接进入详情或把样本加入共享选择；多选请使用旁边的复选框。

Replace the provisional selection with the clicked identifier. Do not open details or add to shared selection. The adjacent checkbox preserves multiple picks.

**关联需求 / Related requirements**

- CAN-PICK-01 · 增减画布待选样本 / Toggle a provisional canvas sample [口径联动 / Related behavior]：复选框增减名单；点击预览则明确只聚焦这一条。 / The checkbox toggles membership, whereas the preview focuses one sample.

### CAN-DETAIL-01 · 核对画布样本详情 / Inspect the sample behind a canvas point

入口动作 / Entry action

**功能说明 / Purpose**

从投影点回到原始记录，检查预览没有展开的媒体、标注或结构化字段。

Inspect original media, annotations and structured fields beyond the projected point preview.

**入口状态与点击交互 / Availability and activation**

按该行稳定样本标识打开详情，不按分页顺序推测目标。关闭后回到此前画布范围，不重新提交向量任务。

Open the row’s stable sample identifier rather than deriving a target from page position. Closing returns to the canvas context without submitting a vector job.

**关联需求 / Related requirements**

- CAN-PREVIEW-01 · 选择侧栏样本预览字段 / Choose the sidebar preview field [口径联动 / Related behavior]：详情应属于预览字段所在的同一条样本。 / Details must resolve the same sample that supplied the preview.

### EVL-GATE-01 · 展开版本回归门禁 / Open the version regression gate

入口动作 / Entry action

**功能说明 / Purpose**

在数据集版本交付前，检查指定通过率与门槛的比较结果及回执内容。

Inspect how a dataset version’s evaluation pass rate compares with a release threshold and preview its receipt.

**入口状态与点击交互 / Availability and activation**

打开门禁可见回调地址、最低通过率和本次通过率。展开不向接收端发送请求，也不自动发布版本。

Opening reveals the callback address, minimum passing rate and observed rate. It neither sends a callback nor publishes a dataset version.

**关联需求 / Related requirements**

- EVL-GATE-05 · 保存并预览门禁回执 / Save and preview a regression receipt [触发目标 / Opens]：设置完成后可保存目标并预览这一次判定的回执。 / After configuration, save the destination and inspect a receipt for this comparison.

### EVL-GATE-02 · 回归结果的回调地址 / Regression result callback address

表单配置 / Form field

**配置项说明 / Configuration**

指定后续持续集成系统接收数据集回归判定的目标位置。

Identify the destination at which continuous integration can receive a dataset regression decision.

**输入校验与联动规则 / Validation and dependencies**

要求完整 HTTPS 地址，严格内网部署须为允许的内网目标。更换地址后旧预览失效，不能用回执预览替代连通性验证。

Require an HTTPS destination and an approved private endpoint under internal-only policy. Changing the address invalidates the preview; previewing a receipt is not a connection test.

**写入字段定义 / Stored field**

按数据集保存回调地址，不将本次评价分数或登录凭证拼接进地址，也不覆盖其他数据集的门禁配置。

Store the callback destination per dataset. Do not append credentials or scores to its URL and do not overwrite other datasets’ gate settings.

**关联需求 / Related requirements**

- EVL-GATE-05 · 保存并预览门禁回执 / Save and preview a regression receipt [上游数据 / Data source]：保存前需要再次校验目标地址及管理权限。 / Recheck management rights and the callback destination before saving.

### EVL-GATE-03 · 最低回归通过率 / Minimum regression pass rate

表单配置 / Form field

**配置项说明 / Configuration**

给出此次版本验收中允许通过的最低比率，作为不可随结果解释而移动的判定线。

Set the minimum acceptable rate for this version check so the acceptance criterion is explicit.

**输入校验与联动规则 / Validation and dependencies**

允许 0 至 1 的有限数，步长 0.01；与门槛相等即通过，非法或空输入不应得到通过回执。

Allow a finite value from 0 through 1 at 0.01 increments. Equality passes; blank or invalid values must never yield a passing receipt.

**写入字段定义 / Stored field**

回执单独记录 threshold，其单位是小数比例而非百分数字面值；不得用本次实测值覆盖门槛。

Record threshold as a fraction rather than a percentage literal. Keep it independent of the observed pass rate.

**关联需求 / Related requirements**

- EVL-GATE-04 · 本次回归评价通过率 / Observed regression pass rate [口径联动 / Related behavior]：门槛与实测值使用同一比例单位才能比较。 / The threshold and observed rate must use the same scale.

### EVL-GATE-04 · 本次回归评价通过率 / Observed regression pass rate

表单配置 / Form field

**配置项说明 / Configuration**

将待核对的评价结果与事先约定的门槛比较，预览版本回执。

Supply the evaluation result to compare with the declared threshold when previewing a version receipt.

**输入校验与联动规则 / Validation and dependencies**

填写 0 至 1 的比率，与最低通过率分开；预览输入不是一次新的模型评价，不能改写原始评价运行。

Enter a fraction between 0 and 1 separately from the threshold. A preview is not a new model evaluation and cannot overwrite the source run.

**写入字段定义 / Stored field**

本次回执以 score 保存输入比率，并记录对应数据集与版本；该值不应写作数据集的永久质量属性。

Record score on this receipt with its dataset and version. It is not a permanent dataset quality attribute.

**关联需求 / Related requirements**

- EVL-GATE-05 · 保存并预览门禁回执 / Save and preview a regression receipt [上游数据 / Data source]：预览按本次填写的实测通过率产生判定。 / Preview derives its decision from this observed rate.

### EVL-GATE-05 · 保存并预览门禁回执 / Save and preview a regression receipt

入口动作 / Entry action

**功能说明 / Purpose**

让有管理权限的用户在联调持续集成之前核对结果结构和阈值方向。

Allow a manager to verify the result structure and direction of the threshold before integrating a CI consumer.

**入口状态与点击交互 / Availability and activation**

地址与两项比率验证通过后保存目标并显示 dataset、version、threshold、score、passed。实测值不低于门槛预览 200，否则预览 412；状态码不是远端实收回执。

After validating the destination and rates, save the address and show dataset, version, threshold, score and passed. Preview 200 when the rate meets the threshold or 412 otherwise; these are not remote delivery acknowledgments.

**关联需求 / Related requirements**

- EVL-GATE-03 · 最低回归通过率 / Minimum regression pass rate [上游数据 / Data source]：回执中的通过判断需要使用当前配置的最低通过率。 / The receipt decision uses the configured minimum passing rate.

### EVL-SUBSET-01 · 切换分析所用子集 / Choose the working subset

筛选与视图 / Filter or view

**功能说明 / Purpose**

在同一数据集版本内切换要分析的样本组织及其字段规则。

Choose the sample collection and corresponding schema to inspect within one dataset version.

**选项规则与联动交互 / Options and behavior**

只列版本内存在的子集，切换后回到全部划分，重新解析可用字段与结果来源。没有子集时禁用。

Offer only subsets in this version. Reset to all splits on change and resolve available fields and sources again. Disable when there are no subsets.

**关联需求 / Related requirements**

- EVL-SPLIT-01 · 按样本划分限定分析 / Restrict analysis by split [口径联动 / Related behavior]：划分候选必须来自新选中的子集。 / Split choices must come from the newly selected subset.

### EVL-SPLIT-01 · 按样本划分限定分析 / Restrict analysis by split

筛选与视图 / Filter or view

**功能说明 / Purpose**

单独观察训练、验证或测试样本，避免不同用途的成员混入同一次核查。

Inspect training, validation or test membership separately when reviewing a collection.

**选项规则与联动交互 / Options and behavior**

在当前子集的划分中单选，全部表示保留所有划分；不改变成员实际用途。若另选整个子集分析，明确其覆盖全部划分。

Choose one defined split, or all splits within this subset. This does not reassign samples. An explicit whole-subset analysis includes all splits.

**关联需求 / Related requirements**

- EVL-RANGE-02 · 选择分析或评价样本范围 / Choose the analysis or evaluation population [口径联动 / Related behavior]：当前查询沿用划分，整个子集则另取完整分母。 / Current-query analysis honors the split; whole-subset analysis uses its own full denominator.

### EVL-OBJECT-01 · 正确匹配的对象数 / Matched detections

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

统计当前检测工作点下类别和位置同时正确的预测对象数量。

Count predictions with both the correct class and sufficient overlap at the current operating point.

**展示格式与交互表现 / Display and behavior**

按整体、类别或切片范围显示整数。一个样本有多个独立命中时可以贡献多次。

Show an integer within the overall, class or slice population. A sample with multiple correct detections may contribute more than once.

**数据来源与计算口径 / Source and calculation**

置信度筛选后按分数降序处理预测，匹配同一样本同类、达到门槛且尚未使用的最高重叠真值框；每对匹配贡献一项。

After confidence filtering, process predictions by descending score. Match the best unused same-class box in the same sample above the overlap cutoff, counting each pair once.

**关联需求 / Related requirements**

- EVL-PREC-01 · 检测精确率 / Detection precision [上游数据 / Data source]：正确匹配数量是精确率分子，重复框不能重复增加它。 / Matched detections supply the precision numerator; duplicate boxes do not inflate it.

### EVL-OBJECT-02 · 未匹配的预测对象数 / False detections

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

衡量当前工作点保留下来、却不能作为正确检测的预测数量。

Measure retained predictions that cannot be credited as correct detections.

**展示格式与交互表现 / Display and behavior**

整数按预测类别归属。零表示在当前范围没有误检，不能据此认定没有漏检。

Count by predicted class. Zero means no false detections in scope and says nothing by itself about misses.

**数据来源与计算口径 / Source and calculation**

同类一对一匹配结束后，所有剩余预测各计一次，包括重复框、错类框和落在背景上的预测。

After one-to-one same-class matching, count each remaining prediction once, including duplicates, wrong-class boxes and background detections.

**关联需求 / Related requirements**

- EVL-MATRIX-01 · 从混淆矩阵查看对象事件 / Inspect object events from a confusion cell [触发目标 / Opens]：误检可从对应错类格或背景行追溯到原样本。 / False detections can be traced through a confusion cell or the background row.

### EVL-OBJECT-03 · 未检出的参考对象数 / Missed reference objects

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

统计已提供有效真值但未被当前模型正确检出的对象。

Count valid reference objects that the model failed to detect correctly.

**展示格式与交互表现 / Display and behavior**

按真值类别展示非负整数，背景预测不增加参考类漏检数；同一实际对象最多遗漏一次。

Display a nonnegative count by reference class. A background prediction alone adds no miss; each reference can be missed at most once.

**数据来源与计算口径 / Source and calculation**

有效配对样本内，参考框数减正确匹配数。错分类别的空间匹配仍计一次漏检，不能因为出现在混淆矩阵中而扣掉它。

Subtract correct matches from reference boxes in evaluable pairs. A spatial match with the wrong class remains one miss even when represented in the confusion matrix.

**关联需求 / Related requirements**

- EVL-RECALL-01 · 检测召回率 / Detection recall [上游数据 / Data source]：漏检和正确匹配之和给出召回率分母。 / Misses plus correct matches supply the recall denominator.

### EVL-OBJECT-04 · 检测工作点计数汇总 / Detection operating-point counts

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在一个摘要中核对正确匹配、误检与漏检三类对象数，用来解释精确率和召回率。

Read correct detections, false alarms and misses together to interpret precision and recall.

**展示格式与交互表现 / Display and behavior**

始终按正确／误检／漏检顺序显示三个整数；三者不是互斥的样本分组，一个样本可有多个事件。

Display integers in true-positive, false-positive, false-negative order. These are object events, not mutually exclusive sample groups.

**数据来源与计算口径 / Source and calculation**

仅汇总本次可评价样本，经类别映射、置信度筛选和匹配后分别求三类事件的和；不得把三项相加当作样本数。

Aggregate each event type after class mapping, score filtering and matching on evaluable samples only. The sum of the three is not a sample count.

**关联需求 / Related requirements**

- EVL-OBJECT-01 · 正确匹配的对象数 / Matched detections [上游数据 / Data source]：首项来自同类真值与预测的一对一正确匹配。 / The first count comes from one-to-one same-class matches.

### EVL-CLASS-01 · 评价类别与命中样本 / Evaluated class and supporting samples

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

按业务类别检查检测表现，区分某类目标的困难与全局评价下降。

Inspect performance per class to distinguish a difficult category from an overall degradation.

**展示格式与交互表现 / Display and behavior**

列出类别名称与色标，点击类别行回到包含该类相关事件的样本，不把对象次数当作下钻样本数。

Show a name and color per class. Opening the row retrieves distinct samples with related events, not one row per object.

**数据来源与计算口径 / Source and calculation**

使用本次评价映射后的类别标识，类别来自参与匹配的参考或预测；下钻按该类别关联的样本标识去重。

Use the evaluated class after label mapping, drawn from participating references or predictions. Deduplicate contributing sample identifiers for drill-down.

**关联需求 / Related requirements**

- EVL-MATRIX-01 · 从混淆矩阵查看对象事件 / Inspect object events from a confusion cell [口径联动 / Related behavior]：矩阵保留真值与预测类别对，可进一步定位类别混淆方向。 / The matrix preserves truth–prediction pairs to reveal the direction of class confusion.

### EVL-SUPPORT-01 · 类别的真值对象数 / Ground-truth support by class

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断一个类别的指标由多少个真实标注对象支持，而不是按含该类的图片数量估计。

Know how many labeled objects support a class metric rather than estimating support from image counts.

**展示格式与交互表现 / Display and behavior**

按类别显示整数，只有预测而没有真值的类别可显示零支持；此时该类平均精度无分母。

Display an integer per class. A prediction-only class can have zero support and undefined average precision.

**数据来源与计算口径 / Source and calculation**

在可评价样本内求该参考类别的正确匹配数加漏检数。一个样本中同类有多个框时分别计数。

Sum true positives and false negatives for the reference class among evaluable samples. Separate boxes in one image count separately.

**关联需求 / Related requirements**

- EVL-RECALL-01 · 检测召回率 / Detection recall [上游数据 / Data source]：类别召回率只对这一类真值数量求比例。 / Class recall uses this class-specific support as denominator.

### EVL-CLASSAP-01 · 单类别平均精度 / Average precision for one class

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

定位哪些类别在置信度排序中较早出现误检，或难以达到高召回。

Identify classes with early false alarms in confidence order or insufficient coverage at higher recall.

**展示格式与交互表现 / Display and behavior**

每个类别单列 0 至 1 的数值，无参考支持显示横线，不与其他类别平均后再展示。

Show a separate 0–1 score for each class and a dash without reference support. Do not average in other classes.

**数据来源与计算口径 / Source and calculation**

仅取本类预测，按置信度降序与同样本真值以 0.50 重叠门槛一对一匹配；按 101 个召回点的插值精确率取均值。

Rank this class’s predictions only and match references one-to-one within samples at overlap 0.50. Average interpolated precision across 101 recall levels.

**关联需求 / Related requirements**

- EVL-AP-01 · 平均精度：交并比 0.50 / Mean average precision at 0.50 overlap [口径联动 / Related behavior]：整体固定阈值平均精度是受支持类别的单类结果等权平均。 / The fixed-threshold mean AP equally averages supported class scores.

### EVL-CURVE-01 · 选择精确率召回曲线类别 / Select a precision–recall curve

筛选与视图 / Filter or view

**功能说明 / Purpose**

观察某一类别的置信度排序质量，或查看合并预测事件的整体走势。

Inspect confidence ranking for a single class or view the aggregate trend from pooled events.

**选项规则与联动交互 / Options and behavior**

选定类别后只绘制其可用召回点；无有效预测时说明无曲线。整体曲线汇合各类检测按分数排序，不是单类曲线坐标的逐点平均。

Plot only available operating points for the chosen class. Explain when a curve cannot be drawn. The aggregate curve ranks pooled class events; it is not a pointwise average of curves.

**关联需求 / Related requirements**

- EVL-CLASSAP-01 · 单类别平均精度 / Average precision for one class [口径联动 / Related behavior]：单类曲线与对应平均精度使用同一批排序事件。 / The class curve and its AP use the same ranked events.

### EVL-SLICE-02 · 切片分组值与弱势提示 / Slice value and weak-group flag

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

识别表现落后的具体取值，例如雨天、夜间或某个语言区域。

Identify a specific value with lower performance, such as rain, nighttime or a language region.

**展示格式与交互表现 / Display and behavior**

显示分组值；本组召回率比整体低超过 0.05 时标为弱势。任一召回率不可算时不作判断。

Show the group value. Flag a slice when recall is more than 0.05 below overall recall; skip the comparison when either value is undefined.

**数据来源与计算口径 / Source and calculation**

逐条按选中切片字段分桶，缺值归未知。在组内汇总对象后计算召回，与同一范围和工作点的整体结果比较。

Group rows by the selected field, assigning absent values to unknown. Aggregate object counts within each group and compare recall to the same population and operating point.

**关联需求 / Related requirements**

- EVL-SLICE-01 · 选择切片对比维度 / Choose a dimension for slice comparison [上游数据 / Data source]：分组值取决于选定的切片字段。 / The selected slice dimension determines the grouping values.

### EVL-SLICE-03 · 切片的可评价样本数 / Evaluable samples per slice

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对局部评价有多少样本支持，避免把小样本波动误判为整体规律。

Check how many samples underpin a local result before interpreting a small group’s variation.

**展示格式与交互表现 / Display and behavior**

显示样本行数，不按每条记录内的框数展开；正常空预测只要配对有效也计一条。

Show sample rows rather than expanding by box count. A valid pair with an empty prediction still contributes one sample.

**数据来源与计算口径 / Source and calculation**

在可评价样本集合内按切片分组计数；包括未知组时，各切片行数之和应等于可评价样本总数。

Group only evaluable samples. With the unknown group included, slice sizes must sum to the evaluable population.

**关联需求 / Related requirements**

- EVL-SLICE-04 · 查看当前切片的样本 / Browse samples in this slice [触发目标 / Opens]：查看样本应返回构成该切片数量的同一批标识。 / Drill-down should return the same identifiers counted for this slice.

### EVL-SLICE-04 · 查看当前切片的样本 / Browse samples in this slice

入口动作 / Entry action

**功能说明 / Purpose**

从异常分组直接回到样本浏览核对原始媒体与标注，避免人工复建同名筛选。

Inspect media and annotations behind a slice without manually reconstructing its population.

**入口状态与点击交互 / Availability and activation**

使用本次评价保存的分组成员标识跳转，保留数据集、版本和子集。显示该组所有可评价样本，不只显示漏检样本。

Navigate with the member identifiers from this evaluation, retaining dataset, version and subset. Include all evaluable samples in the group, not only missed detections.

**关联需求 / Related requirements**

- EVL-SLICE-03 · 切片的可评价样本数 / Evaluable samples per slice [上游数据 / Data source]：切片成员名单与切片样本计数应完全对应。 / Slice membership must reconcile with the displayed sample count.

### EVL-FONE-01 · 切片检测 F1 分数 / Detection F1 by slice

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在一个切片内综合评估错检和漏检，防止仅靠提高其中一项指标掩盖另一项损失。

Assess false alarms and missed detections jointly within a slice.

**展示格式与交互表现 / Display and behavior**

显示 0 至 1 的分数，分母为零显示横线；存在错误但无正确匹配时应显示零。

Show a score from 0 to 1 and a dash for a zero denominator. Errors with no correct detections yield zero.

**数据来源与计算口径 / Source and calculation**

按切片汇总对象数后计算 2×正确数／（2×正确数＋误检数＋漏检数），不平均各条样本自己的分数。

After aggregating objects in the slice, compute 2×TP/(2×TP+FP+FN); do not average per-sample scores.

**关联需求 / Related requirements**

- EVL-OBJECT-04 · 检测工作点计数汇总 / Detection operating-point counts [上游数据 / Data source]：切片 F1 使用相同工作点的三类对象事件定义。 / Slice F1 uses the same operating-point event definitions as the object summary.

### EVL-COVER-01 · 评价范围总数 / Evaluation population

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对本次准备评价的样本数，包括最终因来源缺失而不能计分的样本。

Count the initial evaluation population, including samples that eventually prove unscorable.

**展示格式与交互表现 / Display and behavior**

显示范围内行数，零表示该次查询没有成员。查看名单时返回完整范围，不能只返回有框样本。

Show scoped rows; zero means no matches. Opening the population must include rows without boxes.

**数据来源与计算口径 / Source and calculation**

以所选版本、子集及分析范围生成的样本名单为准，每个样本标识计一次；核对可评价数与各互斥排除组之和。

Count identifiers once in the selected version, subset and scope. Reconcile against evaluable rows plus all mutually exclusive exclusion groups.

**关联需求 / Related requirements**

- EVL-RANGE-02 · 选择分析或评价样本范围 / Choose the analysis or evaluation population [上游数据 / Data source]：更换评价范围会重新建立完整分母。 / Changing the evaluation scope establishes a new denominator.

### EVL-COVER-02 · 可评价样本 / Scorable sample pairs

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确认真正进入本次评分的是哪些参考与预测都可比较的样本。

Identify rows with comparable reference and prediction inputs that actually contribute to scores.

**展示格式与交互表现 / Display and behavior**

显示样本数，非零时可查看名单。正常返回空框集合仍属有效输入，不能单凭没有框排除。

Show a sample count with drill-down when positive. A valid empty box set is still usable input and must not be excluded for having no objects.

**数据来源与计算口径 / Source and calculation**

逐样本校验两侧输入类型、目标资源及本指标需要的结构，再检查配对限制；仅全部通过者进入评分集合。

Validate both inputs against the target resource, supported types and metric-specific structure, then apply pair limits. Score only rows passing all checks.

**关联需求 / Related requirements**

- EVL-AP-01 · 平均精度：交并比 0.50 / Mean average precision at 0.50 overlap [上游数据 / Data source]：计算检测平均精度之前必须先界定可评价样本。 / Detection AP requires the scorable population to be resolved first.

### EVL-COVER-03 · 仅参考不可用 / Only the reference is unusable

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

找出预测已具备但缺乏有效参考的样本，交给真值维护人员核对。

Find rows with a usable prediction but no usable reference for the ground-truth team to review.

**展示格式与交互表现 / Display and behavior**

按样本列数，可打开非空名单；不要把这些缺参考的预测直接算成误检。

Count samples and allow inspection of nonempty groups. Predictions lacking a usable reference must not automatically become false positives.

**数据来源与计算口径 / Source and calculation**

仅当预测侧有效且参考侧缺值、未产出或结构不符时计入。两侧均不可用的样本另分组，不重复计数。

Require a usable prediction and an absent, unproduced or malformed reference. Exclude rows with unusable inputs on both sides.

**关联需求 / Related requirements**

- EVL-TRUTH-01 · 指定评价参考层 / Choose the reference layer [上游数据 / Data source]：更换参考来源后应逐条重新判断此分组。 / Reevaluate group membership when the reference source changes.

### EVL-COVER-04 · 仅预测不可用 / Only the prediction is unusable

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

找出已有参考而预测缺失、执行失败或格式无效的样本，区分推理链路问题与模型漏检。

Find rows with usable references but absent, failed or malformed predictions. Separate pipeline failure from a missed detection.

**展示格式与交互表现 / Display and behavior**

非零可下钻到原样本；有效空预测应参与评价，而不是作为“未返回”列入此组。

Open affected rows from a positive count. A valid empty prediction is scorable rather than a missing response.

**数据来源与计算口径 / Source and calculation**

要求参考侧有效且预测侧未通过当前指标的输入检查。按样本标识计数，不按未返回对象的预估数量计数。

Require a usable reference and a prediction that fails the metric’s input checks. Count sample identifiers, not an estimated number of absent objects.

**关联需求 / Related requirements**

- EVL-PRED-01 · 指定待评价预测层 / Choose predictions to score [上游数据 / Data source]：本组定位的是所选预测来源的覆盖与结构问题。 / This group isolates coverage and structure problems in the chosen prediction source.

### EVL-COVER-05 · 参考与预测均不可用 / Neither side is usable

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分两侧都不足以评价的样本，避免两边各报一次导致覆盖统计超过范围总数。

Separate rows without either usable input so coverage totals do not double-count exclusions.

**展示格式与交互表现 / Display and behavior**

显示独立的非负样本数，可查看对应原记录；不推断是模型误检，也不填零分。

Show a separate nonnegative count and allow inspection of affected records. Neither infer a model error nor assign zero scores.

**数据来源与计算口径 / Source and calculation**

同一标识在当前参考与预测来源上均未通过有效性校验时只计一条，排除于两个单侧不可用组。

Count once when both selected sources fail validation on the same row and exclude it from either single-side failure group.

**关联需求 / Related requirements**

- EVL-COVER-01 · 评价范围总数 / Evaluation population [口径联动 / Related behavior]：该组与单侧失败及可评价组共同核对整体分母。 / This group reconciles with one-sided failures and scorable pairs against the population.

### EVL-COVER-06 · 超出转写配对计算上限 / Transcript pairs over the computation limit

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标明两段转写均有效、但组合长度不适合当前对齐计算的样本。

Identify valid transcript pairs whose combined size exceeds the supported alignment computation.

**展示格式与交互表现 / Display and behavior**

只在语音评价时列出，与参考缺失或预测失败分别统计。超限应显示不可计分，不返回伪造的字符错误率。

Show only for speech evaluation, independently of missing references and failed predictions. Mark affected pairs unscorable instead of returning a fabricated character error rate.

**数据来源与计算口径 / Source and calculation**

先验证参考与预测均有效，再检查配对计算约束；同一样本只进入超限组，不并入可评价分母。

Validate both transcripts before checking pair-level computation constraints. Count the pair once and exclude it from the scored population.

**关联需求 / Related requirements**

- EVL-COVER-02 · 可评价样本 / Scorable sample pairs [口径联动 / Related behavior]：仅通过配对长度检查的样本才参与转写评价。 / Only pairs passing the size check contribute to transcript scores.

### EVL-REASON-01 · 展开不可评价原因 / Inspect reasons for exclusion

入口动作 / Entry action

**功能说明 / Purpose**

定位具体输入问题，区分来源未执行、字段缺值、结构错误或配对超限。

Locate the specific input defect, distinguishing unexecuted sources, missing fields, malformed values and oversized pairs.

**入口状态与点击交互 / Availability and activation**

仅有排除原因时可展开，按原因呈现样本名单入口。展开不重试任务，不改变本次评分范围。

Offer the disclosure when reasons exist and list the affected sample groups. Opening it neither retries a job nor changes which pairs were scored.

**关联需求 / Related requirements**

- EVL-COVER-04 · 仅预测不可用 / Only the prediction is unusable [口径联动 / Related behavior]：排除原因可解释有真值但预测不可用的具体业务情况。 / Exclusion reasons explain why a prediction was unusable despite an available reference.

### EVL-LABEL-01 · 打开预测类别映射 / Open prediction label mapping

入口动作 / Entry action

**功能说明 / Purpose**

在两个来源使用不同标签命名时，为本次评价建立预测与参考的同义对应。

Reconcile naming differences between the two sources for this evaluation.

**入口状态与点击交互 / Availability and activation**

存在预测类别时展示入口。展开后按预测类别分别选择目标；关闭面板保留已选映射，不改动原始标注。

Offer the panel when predicted labels exist. Each prediction label receives its own target; closing preserves mappings without editing source annotations.

**关联需求 / Related requirements**

- EVL-LABEL-02 · 映射一个预测类别 / Map one predicted class [触发目标 / Opens]：面板中的单项映射决定某个预测名称参与哪一类的匹配。 / Each mapping determines the reference class against which one predicted label is matched.

### EVL-LABEL-02 · 映射一个预测类别 / Map one predicted class

筛选与视图 / Filter or view

**功能说明 / Purpose**

将一个预测名称与参考类别对齐，解决命名不同导致的假性错类。

Align one predicted label to a reference class to prevent naming differences from creating false confusions.

**选项规则与联动交互 / Options and behavior**

可保留原名，或从本评估真实出现的参考类别中选一项。更换来源组合后独立读取映射；更改时重算指标与矩阵，不写回标注。

Keep the original label or choose an observed reference class. Scope mappings to the source pair. Recompute metrics and the matrix without rewriting either annotation layer.

**关联需求 / Related requirements**

- EVL-MATRIX-01 · 从混淆矩阵查看对象事件 / Inspect object events from a confusion cell [口径联动 / Related behavior]：映射影响预测轴类别及该格的对象集合。 / Mapping changes the prediction axis and object membership of its cells.

### EVL-MATRIX-02 · 混淆矩阵的真值与预测轴 / Truth and prediction axes

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明矩阵行代表真实类别、列代表预测类别，避免把误检和漏检方向读反。

Identify rows as reference classes and columns as predicted classes to avoid reversing false alarms and misses.

**展示格式与交互表现 / Display and behavior**

在行末补无真值的背景，在列末补未检出的预测；两者不是标注本体中的新类别。

Append a background row for unmatched predictions and a missed column for unmatched references. Neither creates an ontology class.

**数据来源与计算口径 / Source and calculation**

从本次可评价的参考与有效预测标签构建轴，遵循当前类别映射，同一标签在单一维度只出现一次。

Build axes from reference and retained prediction labels in evaluable samples after class mapping, deduplicating labels within each dimension.

**关联需求 / Related requirements**

- EVL-MATRIX-01 · 从混淆矩阵查看对象事件 / Inspect object events from a confusion cell [口径联动 / Related behavior]：每个可点击格的事件由其所在行、列共同确定。 / Both axis labels identify which events a cell opens.

### BRW-TICKET-01 · 工单上下文 / Ticket context

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

保留客户提问时的订单状态、渠道和标签，让复核人依据当时信息判断回答。

Preserve the order status, channel and tags that were available when the customer asked the question.

**展示格式与交互表现 / Display and behavior**

表格展示结构化内容；截断时展开整段并保留嵌套层次。缺少订单金额表示未知，不显示为零元。

Show structured content, expanding truncated text with nesting intact. An absent order amount is unknown, not a zero-value order.

**数据来源与计算口径 / Source and calculation**

Sample.ticket_context（JSON 对象）属于该次对话；channel 为渠道文本，order.status 为状态，order.amount 为数值，tags 为文本数组。仅对已声明路径按相应类型比较。

Sample.ticket_context is a JSON object for this exchange. channel names the channel, order.status the order state, order.amount the numeric amount and tags the string labels. Compare declared paths using their own types.

**关联需求 / Related requirements**

- BRW-HIST-02 · 按文本或结构化内容的长度筛选 / Filter by text or serialized length [口径联动 / Related behavior]：长度分布使用整个上下文序列化后的字符数，不是订单金额分布。 / Length distribution counts the serialized context characters, not order amounts.

### BRW-TEXT-01 · 客户问题原文 / Original customer question

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

保留客户实际提出的问题，使检索与答复质量判断使用同一份输入。

Preserve the question actually asked so search and answer review use the same input.

**展示格式与交互表现 / Display and behavior**

按原有字符显示，可以展开长问题；包含 HTML 字样时作为文字呈现，不执行或丢弃。空值不套用上一行的问题。

Show the original characters and allow long questions to expand. Display HTML-looking input as literal text. Never reuse the preceding row’s question for a missing value.

**数据来源与计算口径 / Source and calculation**

Sample.question（字符串）取自该条输入对话，区别于客服回复；关键词检索可按原文匹配，长度统计只计此字段字符。

Sample.question is the input utterance string on this row, separate from the agent response. Literal search can match its content; field-length counts use only this string.

**关联需求 / Related requirements**

- BRW-TEXT-02 · 客服回答原文 / Original support answer [口径联动 / Related behavior]：问题与回答必须在同一条样本上对照，不能按相同问题文本跨行拼接。 / Pair a question with the answer on the same sample, never by joining identical question texts across rows.

### BRW-TEXT-02 · 客服回答原文 / Original support answer

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对客户得到的具体答复，而非系统对工单的分类或建议答案。

Review the answer the customer received, distinct from a ticket category or suggested response.

**展示格式与交互表现 / Display and behavior**

保留答复中的标点与步骤，长文本可展开后再收起；没有回答时保留缺失状态，不用问题补齐。

Preserve punctuation and instructions. Expand long responses and collapse them again. A missing answer remains missing; never substitute the question.

**数据来源与计算口径 / Source and calculation**

Sample.answer（字符串）是同一行的回复正文。按回答检索相似文本时只使用该字段的内容及兼容索引，不将问题长度当作答案长度。

Sample.answer is the response string on that row. A field-specific similarity query uses this content and a compatible index; answer length is independent of question length.

**关联需求 / Related requirements**

- BRW-SIM-02 · 按指定字段查找相似数据 / Find neighbors by one field [口径联动 / Related behavior]：在回答字段上找相似时，参考内容必须取当前行的回复。 / A field-specific similarity search from this cell uses the current row’s response.

### BRW-TEXT-03 · 多轮对话消息序列 / Ordered conversation turns

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

保留一场对话内各轮发言的角色和次序，避免把用户与客服说的话颠倒。

Preserve role and order across conversation turns so customer utterances cannot be mistaken for agent replies.

**展示格式与交互表现 / Display and behavior**

按源顺序呈现消息集合；预览截断时进入详情查看上下文。空数组代表零轮，不代表一条空文本消息。

Present messages in source order; inspect the conversation in detail if the preview is abbreviated. An empty array means zero turns, not one empty utterance.

**数据来源与计算口径 / Source and calculation**

Sample.messages（数组）的每项含 role（发言角色）与 content（原文字符串）。轮数取元素数，不按句号或换行拆分。

Sample.messages is an array of objects holding role (speaker role) and content (original string). Count turns by array elements, not by sentences or line breaks.

**关联需求 / Related requirements**

- BRW-ROW-01 · 通过样本编号打开详情 / Open a sample by number [口径联动 / Related behavior]：通过编号打开详情后仍应展示同一条样本的完整消息序列。 / Opening the item number must preserve this sample’s complete turn sequence.

### BRW-LANG-01 · 样本内容语言 / Sample content language

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分简体中文、繁体中文和英文样本，避免将界面语言当作内容语言。

Distinguish Simplified Chinese, Traditional Chinese and English samples independently of interface language.

**展示格式与交互表现 / Display and behavior**

显示已登记语言标记，如 zh-CN、zh-Hant 或 en；同值胶囊可筛选。界面切到英文时不改写样本语言。

Display the recorded tag, such as zh-CN, zh-Hant or en, and allow exact-value filtering via its pill. Switching the interface to English does not relabel samples.

**数据来源与计算口径 / Source and calculation**

Sample.language（字符串）存储样本语言标记。按标记完整分组；未提供的值不并入英文，也不从子集名称猜测。

Sample.language stores the sample language tag as a string. Group by the full tag; missing values are neither English nor inferred from subset names.

**关联需求 / Related requirements**

- BRW-FILT-02 · 用单元格的值筛选 / Filter by the value of a cell [口径联动 / Related behavior]：点击语言胶囊时应把语言标记作为等值条件。 / The language pill applies equality on the actual language tag.

### BRW-SOURCE-01 · 样本来源标记 / Sample source identifier

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

追溯样本来自哪个文件、导入批次或外部来源，便于回到同批数据核查。

Trace samples to their source file, intake batch or external origin so related records can be inspected together.

**展示格式与交互表现 / Display and behavior**

显示原始来源标记，保留文件扩展名或批次拼写。该文字不承诺有下载地址；未知来源不得用当前数据集名称填充。

Preserve the original source label, including extension or batch spelling. A label need not be a download URL. Do not substitute the dataset name for a missing origin.

**数据来源与计算口径 / Source and calculation**

Sample.source（字符串）是导入记录携带的来源值，多个样本可共享；它不是样本主键。按来源分组时分别累计各行。

Sample.source is an imported origin string shared by any number of samples, not their primary key. Grouping by source counts each member row.

**关联需求 / Related requirements**

- BRW-INFO-04 · 追溯样本来源与版本成员关系 / Trace sample origin and version membership [口径联动 / Related behavior]：来源页签可在样本身份的上下文中核对此标记和版本归属。 / Source detail supplies sample identity and version membership alongside provenance.

### BRW-PRIORITY-01 · 工单优先级 / Ticket priority

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标明工单被分配的处理级别，以便按优先级复核客服答复。

Show the assigned service priority so responses can be reviewed within a priority group.

**展示格式与交互表现 / Display and behavior**

以 P 加整数显示，按具体等级筛选或按数值排序；无值保持缺失，不当作最低优先级。

Prefix the integer with P. Filter by exact level or sort numerically; a missing assignment is not the lowest priority.

**数据来源与计算口径 / Source and calculation**

Sample.priority（整数）在客服数据中取 1–5。存储原始等级数，不带显示前缀；级别本身不代表已确认或已回复。

Sample.priority is an integer from 1 to 5 for support tickets. Store the number without its presentation prefix. Priority does not imply confirmation or response.

**关联需求 / Related requirements**

- BRW-FILT-02 · 用单元格的值筛选 / Filter by the value of a cell [口径联动 / Related behavior]：点击 P2 应匹配整数 2，而不是检索含 P2 的文本。 / Clicking P2 matches the integer 2, not text containing P2.

### BRW-CONFIRMED-01 · 工单是否已确认 / Ticket confirmation flag

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分已经完成确认和仍待确认的样本，供复核人员选择工作范围。

Separate confirmed and unconfirmed samples when defining a review population.

**展示格式与交互表现 / Display and behavior**

布尔值显示为“是”或“否”；未提供不等同于否。点击已有值可查看相同确认状态的样本，不触发确认操作。

Show a Boolean as Yes or No. Missing is distinct from No. Clicking an existing value filters by confirmation state without confirming the item.

**数据来源与计算口径 / Source and calculation**

Sample.confirmed（布尔值）记录该条工单的确认标志。按 true/false 精确比较，与样本是否存在标注分别判断。

Sample.confirmed is the ticket’s Boolean confirmation flag. Compare true or false exactly, independently of whether the sample contains annotations.

**关联需求 / Related requirements**

- BRW-FILT-02 · 用单元格的值筛选 / Filter by the value of a cell [口径联动 / Related behavior]：该胶囊按布尔值筛选，不按翻译后的显示文字匹配。 / The pill filters using the Boolean rather than its localized display text.

### BRW-CREATED-01 · 样本创建时间 / Sample creation timestamp

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确认样本最初登记的时间，区别于版本发布时间和最近一次推理完成时间。

Identify when the sample was first recorded, distinct from version publication or the last inference run.

**展示格式与交互表现 / Display and behavior**

显示源时间戳及其时区信息；按时间排序应保持同一时刻的语义。缺失时间不使用页面打开时刻填补。

Show the source timestamp with its timezone. Sort chronologically by the represented instant. Never fill missing timestamps with page-open time.

**数据来源与计算口径 / Source and calculation**

Sample.created_at（带时区时间戳）是行级创建时间；导出或修改筛选不重写。解析带偏移的时间时先换算为同一时间基准。

Sample.created_at is a zoned row creation timestamp. Export and filtering do not rewrite it. Normalize offsets to a common basis for comparisons.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [口径联动 / Related behavior]：按时间排序只改变命中行的次序，不增加命中样本数。 / Sorting by creation time rearranges matching rows without increasing their count.

### BRW-BOX-01 · 主图真值检测框 / Reference boxes on the primary image

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

展示当前主图已经核准的对象框，用来与同一目标字段上的预测比较。

Show confirmed reference objects for the primary image so predictions can be compared on the same target.

**展示格式与交互表现 / Display and behavior**

表格摘要按对象数和类别显示；同图中两辆车算两个对象。详情叠加以实线描边；已标注的空框集合与缺少标注字段分别处理。

Summarize object count and labels; two cars in one image count as two objects. Draw reference boxes solid in detail. Distinguish an annotated empty collection from a missing layer.

**数据来源与计算口径 / Source and calculation**

Sample.gt_detections（检测对象集合）绑定 screenshot。每个对象有类别及归一化左上角、宽、高；只在对应主图坐标系绘制，不投到右侧相机。

Sample.gt_detections is a detection collection targeting screenshot. Each object has a label and normalized left, top, width and height. Render against the primary image coordinates, never the right camera.

**关联需求 / Related requirements**

- BRW-BOX-02 · 道路检测模型预测框 / Road detector predictions [口径联动 / Related behavior]：对比时只取目标图像与该真值层一致的预测对象。 / Compare predictions targeting the same image as this reference layer.

### BRW-BOX-02 · 道路检测模型预测框 / Road detector predictions

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看道路检测模型给主图返回的对象、类别与置信度，识别漏检和误检。

Inspect detections, labels and scores returned for the primary road image to identify misses and false positives.

**展示格式与交互表现 / Display and behavior**

显示预测数量和类别摘要，详情中用虚线与参考框区分。模型成功返回零个框仍是有效空预测；没有结果层不能写作零个框。

Summarize predicted objects and labels and use dashed outlines in detail. A successful empty detection is a valid prediction; an absent result layer must not be reported as zero objects.

**数据来源与计算口径 / Source and calculation**

该样本预测字段为检测对象集合，绑定目标 screenshot 及运行所用模型。框为归一化 xywh，confidence 为单对象分数；预测层不覆盖人工真值。

The sample prediction field holds a detection collection tied to screenshot and the model used for its run. Boxes are normalized xywh and confidence is per object. Predictions do not overwrite manual ground truth.

**关联需求 / Related requirements**

- BRW-BOX-01 · 主图真值检测框 / Reference boxes on the primary image [口径联动 / Related behavior]：检测框对照要读取同一行主图的真值集合。 / Detection comparison reads reference objects from that same row’s main image.

### BRW-BOX-03 · 右侧相机真值框 / Reference boxes on the right camera

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

记录右侧摄像头画面中实际出现的目标，防止双目对照时套用左图标注。

Record objects on the right-camera image without accidentally applying left-view annotations to a stereo comparison.

**展示格式与交互表现 / Display and behavior**

展示右图对象数与类别。图像未加载时仍可查看标注摘要，但不得把这些框画到左图预览。

Show right-view counts and classes. If the image is unavailable its annotation summary can still be inspected; never draw these boxes on the left view.

**数据来源与计算口径 / Source and calculation**

Sample.gt_right（检测对象集合）目标为 screenshot_right，每个框的位置和宽高均相对于右图归一化。不同相机出现同名类别不自动合并。

Sample.gt_right is a detection collection targeting screenshot_right. Coordinates and dimensions are normalized to the right image. Same-class objects in different cameras are not implicitly merged.

**关联需求 / Related requirements**

- BRW-OVERLAY-02 · 选择参考或预测图层 / Select reference or prediction layers [口径联动 / Related behavior]：右侧图层只有在目标媒体字段匹配时才可叠加。 / Render the right-view layer only where its media target matches.

### BRW-REC-01 · 音频样本原件 / Source recording

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

定位本条语音样本实际播放的音频，与参考转写和模型输出分开。

Identify the playable recording for this sample independently of its reference transcript and predictions.

**展示格式与交互表现 / Display and behavior**

资源可用时显示音频预览并可打开工作台；缺失或不可读取时提示状态，不能以其他样本录音代播。

Offer audio preview and the workbench when the recording is accessible. Show missing or unavailable status otherwise; never substitute a different sample’s recording.

**数据来源与计算口径 / Source and calculation**

Sample.audio（音频资源引用）指向该行录音。此字段不保存预测文本；片段时间均以此音频起点为零秒。

Sample.audio is the resource reference for this row’s recording, not a store for prediction text. Segment timestamps are seconds from the start of this recording.

**关联需求 / Related requirements**

- BRW-AUDIO-01 · 播放与暂停录音 / Play or pause a recording [口径联动 / Related behavior]：播放当前行时必须解析此资源引用。 / Playback of this row must resolve that recording reference.

### BRW-ASR-01 · 参考说话人与转写分段 / Reference speaker and transcript segments

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看人工参照的说话人、起止时间与台词，为识别和说话人分离评估提供依据。

Inspect reference speakers, intervals and utterances used to evaluate recognition and diarization.

**展示格式与交互表现 / Display and behavior**

按参考分段顺序展示，允许不同说话人时间重叠。没有参考段时不伪造台词；从轨道选择一段定位到录音起点偏移。

Preserve reference segment order and allow overlap between speakers. Do not invent text when no reference exists. Choosing a lane block seeks to its offset from recording start.

**数据来源与计算口径 / Source and calculation**

Sample.gt_asr_segments（片段数组）：speaker 为说话人标识，start_sec 与 end_sec 为秒，text 为原文。每段满足起点小于终点；命中区间左闭右开。

Sample.gt_asr_segments is an array with speaker ID, start_sec and end_sec in seconds, and text. Require start before end; use inclusive starts and exclusive ends for playback matching.

**关联需求 / Related requirements**

- BRW-AUDIO-07 · 按说话人轨道定位转写片段 / Seek to a transcript segment on a speaker lane [口径联动 / Related behavior]：轨道色块的位置和跳转时间来自参考段的起止秒数。 / Speaker-lane blocks and seek targets use the reference segment boundaries.

### BRW-ASR-02 · 模型切分与识别文本 / Predicted segments and recognition text

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

与参考录音对齐检查模型实际听到的文字及划分的说话人。

Compare what the recognizer transcribed and which speaker it assigned against the reference recording.

**展示格式与交互表现 / Display and behavior**

保留模型给出的片段边界和顺序，不强行按参考段数补齐。展示分段摘要，打开工作台后可按字符对照插入、删除与替换。

Preserve predicted boundaries and order rather than padding to the reference segment count. Summarize segments and allow character-level insertions, deletions and substitutions to be inspected in the workbench.

**数据来源与计算口径 / Source and calculation**

Sample.pred_paraformer_vad（预测片段数组）包含 speaker、起止秒、text 与 confidence（0–1 数值）。各预测段引用本行录音，不能写回参考层。

Sample.pred_paraformer_vad is a predicted segment array containing speaker, start and end in seconds, text and numeric confidence from 0 to 1. Segments refer to this recording and must not overwrite references.

**关联需求 / Related requirements**

- BRW-ASR-01 · 参考说话人与转写分段 / Reference speaker and transcript segments [口径联动 / Related behavior]：两组片段共享录音时间基准，但预测与参考不要求逐段一一对应。 / Both layers use the recording clock without requiring one-to-one alignment of segments.

### BRW-ASR-03 · 参考语音分段数 / Reference segment count

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示这条录音需要核对多少个参考发言片段，并非说话人数或预测条数。

Show how many reference utterance intervals require inspection in this recording, independently of speakers or predictions.

**展示格式与交互表现 / Display and behavior**

显示非负整数。同一说话人的多段分别计数；已知空参考集合显示 0，未知参考不等于零。

Show a nonnegative integer. Count separate intervals from the same speaker separately. A known empty reference has zero segments; an unavailable reference is unknown.

**数据来源与计算口径 / Source and calculation**

Sample.segment_count（派生整数）等于当前样本参考片段数组长度。参考修订更新后重算；重叠段仍各算一段，不按秒数加总。

Sample.segment_count is the length of the active reference segment array. Recalculate after reference revision. Overlapping intervals count separately; never sum their duration here.

**关联需求 / Related requirements**

- BRW-ASR-01 · 参考说话人与转写分段 / Reference speaker and transcript segments [口径联动 / Related behavior]：切分段数的唯一输入是当前参考层，不是模型切分结果。 / This count reads the current reference layer, not model-predicted segmentation.

### BRW-ASR-04 · 有效语音占录音时长的比例 / Fraction of recording containing speech

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分长时间静音与连续发言录音，避免把双人叠话重复计时。

Distinguish extended silence from continuous speech without counting overlapping speakers twice.

**展示格式与交互表现 / Display and behavior**

按百分比显示，两位小数精度；无发言且总时长有效为 0%。录音总时长未知或为零时不能报告可比较的覆盖率。

Present a percentage to two-decimal precision. With a valid duration and no speech it is 0%. An unknown or zero duration cannot yield a comparable coverage figure.

**数据来源与计算口径 / Source and calculation**

Sample.speech_ratio（百分数）= 100 × 参考发言时间区间并集长度 / 录音总秒数。按所有起止边界切段，有至少一名参考说话人的区间只累计一次；时长或参考边界改变时重算。

Sample.speech_ratio is 100 times the union duration of reference speech intervals divided by recording seconds. Partition at all boundaries and count each interval with at least one reference speaker once. Recompute after duration or reference timing changes.

**关联需求 / Related requirements**

- BRW-ASR-01 · 参考说话人与转写分段 / Reference speaker and transcript segments [口径联动 / Related behavior]：计算有效发言秒数需要读取参考层中的全部时间边界。 / Computing effective speech seconds requires all boundaries in the reference layer.

### BRW-ASR-05 · 录音字符错误率 / Character error rate per recording

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

量化一条录音的预测转写需要多少次字符修改才能与参考一致，帮助定位最难识别的样本。

Measure the edits needed to align a recording’s predicted transcript with its reference and identify difficult samples.

**展示格式与交互表现 / Display and behavior**

列值为百分数，保留两位小数精度；画廊摘要保留一位。额外插入很多字符时可能超过 100%，不能截断。没有可比较的参考字符时应标为不可评估。

Store percentage precision to two decimals and show one in the gallery summary. Excess insertions can push the value above 100%; do not cap it. Mark samples with no reference characters as unevaluable.

**数据来源与计算口径 / Source and calculation**

Sample.cer_pct（派生百分数）：分别顺序拼接参考和预测文本，转小写，仅保留 Unicode 字母与数字。按字符算最少替换、删除、插入次数之和，除以参考字符数再乘 100；任一转写修订后重算。

Sample.cer_pct is a derived percentage. Concatenate each layer in order, lowercase and retain Unicode letters and numbers. Divide minimum character substitutions, deletions and insertions by reference character count and multiply by 100. Recalculate when either transcript changes.

**关联需求 / Related requirements**

- BRW-ASR-02 · 模型切分与识别文本 / Predicted segments and recognition text [口径联动 / Related behavior]：分子必须取实际模型预测与同录音参考的差异，不能只统计两层长度差。 / The numerator compares actual predictions to the same recording’s reference, not merely their lengths.

### BRW-ASR-06 · 参考录音是否存在叠话标记 / Reference speech overlap flag

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

找出参考分段中标记了抢话或叠话的录音，以单独检查分离表现。

Find recordings marked as containing overlapping speech for a separate diarization review.

**展示格式与交互表现 / Display and behavior**

显示是或否，点击同值胶囊可缩小范围；否表示当前参考没有叠话标记，不表示录音只有一名说话人。

Show Yes or No and allow exact-value filtering. No means no overlap flag in the current reference, not necessarily a single-speaker recording.

**数据来源与计算口径 / Source and calculation**

Sample.has_overlap（布尔值）在至少一个参考段的 overlap 标志为真时为真。依据参考修订重算，不根据预测段互相重叠直接判真。

Sample.has_overlap is true if any reference segment carries a true overlap flag. Recompute from the reference revision. Overlapping prediction intervals alone do not set it.

**关联需求 / Related requirements**

- BRW-ASR-01 · 参考说话人与转写分段 / Reference speaker and transcript segments [口径联动 / Related behavior]：叠话判断取参考片段的明确标记，不取说话人数量。 / Use explicit overlap flags in reference segments rather than the speaker count.

### BRW-ASR-07 · 最低预测分段置信度 / Lowest predicted segment confidence

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示模型在本条录音上最不确定的一段，用于找出虽整体可读但局部难辨的样本。

Expose the least certain predicted interval so local recognition problems remain visible even in a readable transcript.

**展示格式与交互表现 / Display and behavior**

以 0–1 小数显示；没有带有效分数的预测段时显示缺失，不用 0 代替。此值不是整条录音平均分。

Display a decimal from 0 to 1. Show missing when no predicted segment has a valid score, not zero. The value is not the mean confidence of the recording.

**数据来源与计算口径 / Source and calculation**

Sample.min_seg_conf（可空数值）取当前预测片段内有限且在 0–1 范围的 confidence 最小值；更新预测层时重算。参考段不参与。

Sample.min_seg_conf is the nullable minimum of finite confidence values in the 0–1 range across active predicted segments. Recompute on prediction revision and exclude the reference layer.

**关联需求 / Related requirements**

- BRW-ASR-02 · 模型切分与识别文本 / Predicted segments and recognition text [口径联动 / Related behavior]：最低分来自预测层各段置信度，而非真值字段。 / The minimum uses confidence on predicted segments rather than a ground-truth field.

### BRW-CT-01 · 轴位切片 / Axial slice

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示当前影像样本对应的切片，供核对报告所指位置及目标框。

Inspect the slice belonging to this imaging sample and locate the regions referenced by its annotations.

**展示格式与交互表现 / Display and behavior**

以当前切片的预览作为入口。窗口设置仅改变观察效果；切片缺失时不得取相邻病例图片补位。

Use the slice preview as the entry point. Window adjustments affect viewing only. Never substitute another case’s image when the slice is missing.

**数据来源与计算口径 / Source and calculation**

Sample.ct_slice（图像引用）标识该行的切片资源，两类结节框均基于这一图像坐标系。不得用患者姓名或报告正文充当资源标识。

Sample.ct_slice is the image reference for the row. Both nodule layers use its coordinate space. Patient names and report text are not resource identifiers.

**关联需求 / Related requirements**

- BRW-CT-03 · 结节参考框 / Reference nodule boxes [口径联动 / Related behavior]：参考结节框只能叠加到其引用的切片。 / Render reference nodules only on their associated slice.

### BRW-CT-02 · 影像报告原文 / Imaging report text

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

将与该切片关联的报告和图像放在同一条样本上审阅，避免误配别的检查记录。

Read the report associated with this sample beside its slice without mixing examinations.

**展示格式与交互表现 / Display and behavior**

展示文本，可展开截断部分；报告未提供时显示缺失，不根据预测框自动补写结论。

Show report text with expandable overflow. If none is available, report it as missing rather than generating a finding from prediction boxes.

**数据来源与计算口径 / Source and calculation**

Sample.report（字符串）是随样本登记的叙述性报告。保留原文、单位与标点，不把它当作模型分数或审核状态。

Sample.report is the narrative report string registered with the sample. Preserve original units and punctuation. It is neither a model score nor review status.

**关联需求 / Related requirements**

- BRW-CT-01 · 轴位切片 / Axial slice [口径联动 / Related behavior]：报告与切片通过同一样本标识关联，不按报告文字匹配。 / Pair the report to its slice by sample identity, never by matching report text.

### BRW-CT-03 · 结节参考框 / Reference nodule boxes

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

提供人工参考位置及属性，作为检查模型在该切片上是否检出的依据。

Provide reference locations and attributes for checking detections on this slice.

**展示格式与交互表现 / Display and behavior**

按参考对象汇总类别与数量。参考框实线，与预测层分别展示；空集合不可解释为尚未运行模型。

Summarize reference classes and counts. Keep solid reference boxes separate from predictions. An empty reference set says nothing about whether inference ran.

**数据来源与计算口径 / Source and calculation**

Sample.nodule_reference（检测对象集合）包含对象标识、类别、归一化 xywh 框和属性；目标字段为 ct_slice。对象数量取集合长度。

Sample.nodule_reference contains detection IDs, classes, normalized xywh boxes and attributes targeting ct_slice. Count objects by collection length.

**关联需求 / Related requirements**

- BRW-CT-04 · 切片上的模型预测框 / Model detections on a slice [口径联动 / Related behavior]：评估预测是否漏检需要同一切片的参考框与预测框。 / Checking a missed detection needs reference and predicted boxes on the same slice.

### BRW-CT-04 · 切片上的模型预测框 / Model detections on a slice

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看模型对本切片实际返回的候选位置，区分未检出与没有结果。

Inspect candidate regions actually returned by the model and distinguish a negative result from an absent output.

**展示格式与交互表现 / Display and behavior**

按候选数和类别摘要展示，详情中预测框使用虚线。成功返回空数组显示零对象；推理失败或缺层不计作未检出。

Summarize candidate counts and classes, using dashed outlines in detail. A successful empty array has zero objects. Inference failure or missing output is not a negative detection.

**数据来源与计算口径 / Source and calculation**

Sample.nodule_prediction（预测对象集合）记录当前运行的框、类别和对象置信度，目标为本行 ct_slice。匹配人工参考时保留两组独立对象标识。

Sample.nodule_prediction is the run’s collection of boxes, classes and object scores targeting the row’s ct_slice. Preserve separate object IDs when matching predictions to references.

**关联需求 / Related requirements**

- BRW-CT-03 · 结节参考框 / Reference nodule boxes [口径联动 / Related behavior]：人工参考不因模型输出为空而被清空。 / An empty prediction must not erase the reference objects.

### BRW-CT-05 · 结节测量直径 / Measured nodule diameter

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

比较参考标记中记录的结节大小；像素框宽度不能代替实际测量值。

Compare nodule size recorded in the annotation; pixel box width is not a physical measurement.

**展示格式与交互表现 / Display and behavior**

以毫米为单位显示数值，支持按数值区间筛选。未测量时留空，不能显示零毫米；保留源测量精度。

Show millimeters and permit numeric range filtering. Missing measurements stay blank rather than zero millimeters. Preserve the recorded precision.

**数据来源与计算口径 / Source and calculation**

Sample.diameter_mm（非负数值，可空）是样本关联结节的登记直径，单位 mm；不按图像缩放比例重算。

Sample.diameter_mm is the nullable, nonnegative diameter registered for the sample’s nodule, in millimeters. Image zoom does not recalculate it.

**关联需求 / Related requirements**

- BRW-HIST-01 · 从数值直方图筛选区间 / Filter by a numeric histogram bin [口径联动 / Related behavior]：按大小定位样本时，直方图区间比较毫米测量值。 / Histogram bins for nodule size compare the millimeter measurement.

### BRW-CT-06 · 结节实性标注 / Nodule density classification

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

按参考记录的实性描述划分样本，核对模型在不同标注类别下的结果。

Group samples by annotated density to inspect output within each reference category.

**展示格式与交互表现 / Display and behavior**

展示“实性”“部分实性”等本体选项。未标注单独处理，不能用显示窗宽推定类别；点击枚举值仅筛选。

Show ontology choices such as solid and part-solid. Treat unannotated values separately and never infer a class from image window width. Selecting a value filters only.

**数据来源与计算口径 / Source and calculation**

Sample.density（可空枚举字符串）取样本参考本体允许的实性类别。按原始类别值比较，不按文字相似合并。

Sample.density is a nullable enum string from the reference ontology’s density choices. Compare original enum values rather than merging similar wording.

**关联需求 / Related requirements**

- BRW-CT-03 · 结节参考框 / Reference nodule boxes [口径联动 / Related behavior]：实性属于参考对象的属性，应与该切片参考层一并核对。 / Density is a reference object attribute and should be reviewed alongside its slice’s reference layer.

### BRW-CT-07 · 钙化特征标注 / Annotated calcification pattern

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看标记者登记的钙化表现，区分明确记录“无”和未填写。

Inspect the recorded calcification pattern, distinguishing an explicit absence from an omitted observation.

**展示格式与交互表现 / Display and behavior**

使用本体选项展示，如“无”或“点状”；缺失不归入“无”。切换枚举筛选不修改报告与原标记。

Present ontology values such as none or punctate. Never group missing data with none. Applying the enum filter does not edit the report or reference label.

**数据来源与计算口径 / Source and calculation**

Sample.calcification（可空枚举）存储记录的特征类别，统计按值分组，不能按描述中是否含“钙化”替代。

Sample.calcification is the nullable recorded pattern enum. Aggregate by its value rather than searching report text for the word calcification.

**关联需求 / Related requirements**

- BRW-CT-02 · 影像报告原文 / Imaging report text [口径联动 / Related behavior]：叙述性报告与结构化钙化标记可对照，但必须保留不同来源。 / Review the narrative report alongside the structured pattern while preserving their distinct sources.

### BRW-CT-08 · 已登记的结节评估意见 / Recorded nodule assessment

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

供资料复核者查看已有评估标注，区分已有意见与仍待复核的记录。

Let data reviewers distinguish a recorded assessment from a case still awaiting review.

**展示格式与交互表现 / Display and behavior**

按原选项显示“倾向良性”或“待复核”等意见；不可把待复核解释为另一种诊断。此列只呈现原始意见。

Display the registered value such as leaning benign or pending review. Pending review is not an alternate diagnosis. This column presents the existing annotation only.

**数据来源与计算口径 / Source and calculation**

Sample.assessment（分类枚举）来自登记的参考属性，不由置信度、框直径或检出状态自动推断。

Sample.assessment is a categorical reference attribute. It is not inferred from confidence, box diameter or detection status.

**关联需求 / Related requirements**

- BRW-CT-04 · 切片上的模型预测框 / Model detections on a slice [口径联动 / Related behavior]：模型返回候选框不能自动覆盖已有参考评估意见。 / Returning a model candidate must not replace the recorded reference assessment.

### BRW-CT-09 · 切片检测核对状态 / Slice detection review status

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

快速找出已有参考目标但模型未检出的样本，优先安排结果核查。

Find slices where a reference target was not detected and prioritize them for result review.

**展示格式与交互表现 / Display and behavior**

显示本条结果登记的“已匹配”或“预测未检出”等状态；未运行保持缺失，不能归入漏检。此状态不表示患者评估结论。

Display the recorded state such as matched or prediction missed. Unrun cases remain missing, not missed detections. This state is not a patient assessment.

**数据来源与计算口径 / Source and calculation**

Sample.review_status（枚举字符串）描述本行预测与参考的核对结论，必须对应相同版本的两层输出；更换结果层后旧结论不直接沿用。

Sample.review_status is the reconciliation enum for predictions and references on the row. It must refer to aligned layer revisions; do not carry a verdict across a replacement prediction layer.

**关联需求 / Related requirements**

- BRW-CT-04 · 切片上的模型预测框 / Model detections on a slice [口径联动 / Related behavior]：没有对应的模型输出时无法判定是否已匹配。 / A match verdict requires the corresponding model output.

### BRW-ROBOT-01 · 前视相机视频 / Front camera stream

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

从固定前视角观察整段机器人轨迹，核对动作是否完成指令。

Inspect the complete robot trajectory from the front view against the assigned instruction.

**展示格式与交互表现 / Display and behavior**

预览中播放本条轨迹的前视视频，工作台与腕部视图对时；缺少前视流时标明不可用，不能用腕部画面冒充。

Play this episode’s front video and synchronize it with the wrist view in the workbench. If missing, mark it unavailable rather than substituting the wrist stream.

**数据来源与计算口径 / Source and calculation**

Sample.front_camera（视频引用）是具身轨迹的主视频，关联该轨迹的共享时钟。它与腕部视频有独立资源标识。

Sample.front_camera is the episode’s primary video reference and follows its shared clock. It has a different resource ID from the wrist stream.

**关联需求 / Related requirements**

- BRW-ROBOT-02 · 腕部相机视频 / Wrist camera stream [口径联动 / Related behavior]：同轨迹双视角按时间对齐，而不是按两个文件的名字拼接。 / Synchronize the two views by episode time, not by matching file names.

### BRW-ROBOT-02 · 腕部相机视频 / Wrist camera stream

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在夹取位置附近观察接触和释放细节，与前视全景互补。

Inspect contact and release near the gripper alongside the wider front-camera view.

**展示格式与交互表现 / Display and behavior**

在独立窗格播放腕部视频；同步移动到同一轨迹时间。该帧没有资源时显示缺失，不复用上一条轨迹的画面。

Play the wrist stream in its own pane and seek it to the shared episode time. Missing media stays unavailable; never reuse a frame from a previous episode.

**数据来源与计算口径 / Source and calculation**

Sample.wrist_camera（视频引用）属于同一 episode_index，使用该流的时间信息读取对应帧。角度不同不代表两个样本。

Sample.wrist_camera is a video reference for the same episode_index. Resolve its frame using that stream’s timing. Different camera angles do not constitute two samples.

**关联需求 / Related requirements**

- BRW-PANES-04 · 指定一个窗格展示的字段 / Assign a field to one pane [口径联动 / Related behavior]：可以把另一窗格设为前视或腕部字段，保持样本身份不变。 / Assign another pane to front or wrist media without changing sample identity.

### BRW-ROBOT-03 · 机器人任务指令 / Robot task instruction

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明本轨迹被要求完成什么，避免仅从末帧猜测成功条件。

State what the episode was intended to achieve rather than inferring success criteria from its last frame.

**展示格式与交互表现 / Display and behavior**

显示原始自然语言指令，长句可展开；缺少指令显示未提供，不从实际结果反推命令。

Show the original natural-language instruction and allow long text to expand. Missing instructions stay missing; do not infer them from the outcome.

**数据来源与计算口径 / Source and calculation**

Sample.instruction（字符串）记录轨迹采集时的任务指令，与 outcome 分开保存；同一句指令可以对应多条不同结果的轨迹。

Sample.instruction is the task string recorded at episode collection and stored separately from outcome. Multiple episodes with the same instruction may end differently.

**关联需求 / Related requirements**

- BRW-ROBOT-05 · 轨迹执行结果 / Episode execution outcome [口径联动 / Related behavior]：实际执行结果需与原指令分开核对。 / Evaluate the observed outcome separately against the original instruction.

### BRW-ROBOT-04 · 采集轨迹序号 / Collection episode index

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标识一轮完整执行在采集序列中的位置，区别于轨迹内部的帧序号。

Identify the complete execution’s position in the collection, distinct from any frame index inside it.

**展示格式与交互表现 / Display and behavior**

以非负整数显示，包括合法的 0。按数值排列而不是按字符串；不能把 0 当作未提供。

Show a nonnegative integer, including a valid zero. Sort numerically; zero is not a missing value.

**数据来源与计算口径 / Source and calculation**

Sample.episode_index（整数）为原始采集轨迹序号，在所属采集序列内解释。定位到某帧还需该轨迹内的 frame_index 或 timestamp。

Sample.episode_index is an integer interpreted within the collection it came from. Frame-level lookup additionally needs a frame_index or timestamp within that episode.

**关联需求 / Related requirements**

- BRW-ROBOT-07 · 关节随时间的轨迹 / Time-indexed joint trace [口径联动 / Related behavior]：关节记录的帧序号只有与正确轨迹组合后才有意义。 / Joint frame indices are meaningful only within their own episode.

### BRW-ROBOT-05 · 轨迹执行结果 / Episode execution outcome

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分已放置工件与执行中途掉落等结局，供按失败模式审阅示教数据。

Separate completed placements from failures such as dropping the workpiece during execution.

**展示格式与交互表现 / Display and behavior**

显示整条轨迹原有结果，如“失败 · 中途掉落”；筛选时按该完整类别匹配，不以是否有视频判断成功。

Show the outcome label for the full episode, such as failure from a dropped part. Filter by the complete category, not by video availability.

**数据来源与计算口径 / Source and calculation**

Sample.outcome（结果枚举）由轨迹记录提供，描述整个任务终态。与某时刻的 gripper 动作不同，不能逐帧重复统计一次结果。

Sample.outcome is the recorded terminal category of the complete episode. It differs from a gripper action at an instant; do not count the outcome once per frame.

**关联需求 / Related requirements**

- BRW-ROBOT-06 · 夹爪释放状态 / Gripper release state [口径联动 / Related behavior]：提前张开是可能解释掉落的动作证据，与最终结果独立记录。 / Early opening can help explain a drop but is recorded separately from the final outcome.

### BRW-ROBOT-06 · 夹爪释放状态 / Gripper release state

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对夹爪是否按时释放，以分析失败轨迹在哪个动作环节出现偏差。

Review whether the gripper released on schedule to investigate a failed episode’s action sequence.

**展示格式与交互表现 / Display and behavior**

显示采集标签如“提前张开”“按时释放”，不可用时保留未知。点击类别筛选不会向设备发送控制命令。

Show the recorded label, such as opened early or released on time. Retain unknowns. Filtering the label sends no control command to a device.

**数据来源与计算口径 / Source and calculation**

Sample.gripper（状态枚举）是采集轨迹的夹取动作描述。不能将它解释为关节角度、握持力或任务成功率。

Sample.gripper is the recorded grasp-action category for the episode. It is not a joint angle, a grip-force reading or a task success rate.

**关联需求 / Related requirements**

- BRW-ROBOT-02 · 腕部相机视频 / Wrist camera stream [口径联动 / Related behavior]：腕部视频提供复核夹爪动作的近距画面。 / The wrist stream supplies the close-up evidence for inspecting a gripper action.

### BRW-ROBOT-07 · 关节随时间的轨迹 / Time-indexed joint trace

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

把前视或腕部视频中的动作与关节读数对齐，定位异常动作时刻。

Align visible motions in front or wrist video with joint readings to locate an anomalous instant.

**展示格式与交互表现 / Display and behavior**

表格可展开结构化序列；工作台按共享时间定位相应读数。缺失帧不可用下一条轨迹的数据补齐。

Allow the structured trace to expand in the table. Resolve readings against the shared workbench clock. Never fill a missing frame with data from the next episode.

**数据来源与计算口径 / Source and calculation**

Sample.joint_trace（有序数组）每项含 frame_index（帧整数）、timestamp（秒）及关节角数值（弧度）。按同轨迹时间定位，不按表格行号对齐。

Sample.joint_trace is an ordered array with integer frame_index, timestamp in seconds and joint angle readings in radians. Align by episode time, not by table row position.

**关联需求 / Related requirements**

- BRW-ROBOT-04 · 采集轨迹序号 / Collection episode index [口径联动 / Related behavior]：必须先确定采集轨迹，再读取其内部的帧与角度。 / Resolve the collection episode before looking up its internal frames and angles.

### BRW-ROBOT-08 · 夹取阶段时间段 / Grasp phase intervals

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

将接近、夹取或释放等阶段定位到前视视频上，便于复查阶段间的过渡。

Locate grasp phases on the front video to inspect transitions between portions of a manipulation episode.

**展示格式与交互表现 / Display and behavior**

按时间段而非检测框呈现；选择阶段应定位同轨迹相应时间，不能把阶段数量当帧数。

Present intervals rather than bounding boxes. Selecting a phase should locate its time within the same episode. The interval count is not the frame count.

**数据来源与计算口径 / Source and calculation**

Sample.grasp_phases（时序标注集合）包含阶段类别和起止时间，目标为 front_camera。区间必须有序且位于本轨迹有效时长内。

Sample.grasp_phases is a temporal annotation collection with phase classes and start/end times targeting front_camera. Require ordered boundaries within the episode duration.

**关联需求 / Related requirements**

- BRW-ROBOT-01 · 前视相机视频 / Front camera stream [口径联动 / Related behavior]：阶段时间须落在该条轨迹的前视视频时间范围内。 / Phase timing belongs to the front stream of this specific episode.

### BRW-OCR-01 · 票据页图像 / Receipt page image

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

提供文字检测与识别所使用的原始页面，以核对分行位置和内容。

Provide the source page used for text detection and recognition so line positions and content can be checked.

**展示格式与交互表现 / Display and behavior**

展示该页缩略预览，可进入详情检查文字框。页面缺失时保留所属样本及识别结果，不能从其他票据借图。

Show a page thumbnail that opens text-box inspection. If the image is missing retain its sample and OCR results without borrowing another receipt’s page.

**数据来源与计算口径 / Source and calculation**

Sample.page_image（图像引用）是该票据行的原始页面，layout 坐标以该图为基准，预览缩放不改写原始位置。

Sample.page_image references the source page for this receipt row. Layout coordinates use that image as their basis; preview zoom never rewrites source positions.

**关联需求 / Related requirements**

- BRW-OCR-02 · 票据文字版面框 / Receipt text layout boxes [口径联动 / Related behavior]：文字框只有与该票据页面配对后才能定位到具体行。 / Text boxes locate receipt lines only when paired with their own page.

### BRW-OCR-02 · 票据文字版面框 / Receipt text layout boxes

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对每行票据文字在扫描页上的位置，发现漏行、错行或重复识别区域。

Inspect each text line’s location on a receipt scan to find missing, shifted or duplicated regions.

**展示格式与交互表现 / Display and behavior**

以对象数概览版面，详情在对应票据图上叠加框。一个框是一处文字区域，不能直接当作一个字符或一个商品。

Summarize by object count and overlay boxes on the associated receipt in detail. A box represents a text region, not one character or necessarily one purchased item.

**数据来源与计算口径 / Source and calculation**

Sample.layout（检测对象集合）按对象保存文本、标识和归一化 xywh 框，目标为 page_image；同名文字区域仍按不同对象保留。

Sample.layout stores detected regions with text, ID and normalized xywh boxes targeting page_image. Preserve separate regions even when their text matches.

**关联需求 / Related requirements**

- BRW-OCR-03 · 票据识别全文 / Recognized receipt text [口径联动 / Related behavior]：同一批文字区域按行读取后构成票据识别全文。 / Reading the receipt regions in line order yields its recognized text.

### BRW-OCR-03 · 票据识别全文 / Recognized receipt text

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在不逐框点击的情况下阅读票据识别出的多行文字，核对文字遗漏。

Read recognized receipt lines without opening every individual box and inspect for omissions.

**展示格式与交互表现 / Display and behavior**

保留换行、数字和货币符号，表格过长时可展开。缺少识别内容不表示原页没有文字。

Preserve line breaks, numbers and currency symbols; allow long table values to expand. Missing OCR output does not mean the page contained no text.

**数据来源与计算口径 / Source and calculation**

Sample.ocr_text（字符串）保存当前票据页面的识别文字，按来源行顺序组合。不要按金额或类别重新排列文本。

Sample.ocr_text is the recognized string for the receipt page in the original line order. Do not reorder its lines by price or class.

**关联需求 / Related requirements**

- BRW-OCR-01 · 票据页图像 / Receipt page image [口径联动 / Related behavior]：文字有疑义时需返回同一样本的源页图像核对。 / Resolve ambiguous recognition against the source page of the same sample.

### BRW-TICKET-02 · 工单界面截图 / Support ticket screenshot

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看客户反馈时附带的界面截图，以核对工单描述所指的页面或错误提示。

Inspect the screen captured with a support ticket to identify the page or message described by the customer.

**展示格式与交互表现 / Display and behavior**

可读时展示截图预览；缺附件时明确提示，不以同一工单的照片组替代。单击预览打开当前行的截图字段。

Preview the screenshot when readable. Report a missing attachment without substituting the ticket photo collection. Activating preview opens the screenshot on the current row.

**数据来源与计算口径 / Source and calculation**

客服样本的 screenshot（图像引用）关联工单截图；资源元数据可提供宽、高及格式。它不表示道路摄像头拍摄的目标检测主图。

For a support sample, screenshot is the ticket’s image reference. Asset metadata can supply width, height and format. Its role is distinct from the primary camera frame of a road-detection sample.

**关联需求 / Related requirements**

- BRW-TICKET-01 · 工单上下文 / Ticket context [口径联动 / Related behavior]：将截图与同条工单上下文对照，才能理解反馈发生的位置。 / Read the screenshot beside the context of the same ticket to locate the reported issue.

### BRW-ROAD-01 · 道路场景主相机图像 / Primary road camera frame

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示检测任务的主视角，让复核者在正确镜头上核对真值与预测。

Show the primary detection view so reviewers compare references and predictions against the correct camera.

**展示格式与交互表现 / Display and behavior**

展示当前采集样本的主图；有右侧镜头时以独立字段并列，不镜像主图代替。图片无法预览时保留原字段归属。

Show the sample’s primary frame and keep a right-camera stream in its own field. Do not mirror the main image as a substitute. An unpreviewable frame keeps its field identity.

**数据来源与计算口径 / Source and calculation**

道路样本的 screenshot（图像引用）为主相机图像，gt_detections 等图层通过目标字段关联。使用该图的实际宽高换算归一化坐标。

In road samples, screenshot is the primary camera image reference. Layers including gt_detections refer to it by target field. Convert normalized coordinates with that image’s own dimensions.

**关联需求 / Related requirements**

- BRW-BOX-01 · 主图真值检测框 / Reference boxes on the primary image [口径联动 / Related behavior]：主图真值框的坐标系由该资源决定。 / The primary camera asset defines the coordinate space for its reference boxes.

### BRW-ROAD-02 · 道路采集场景 / Road collection scene

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分不同道路环境下的实拍样本，复核模型在不同场景中的识别情况。

Distinguish road environments and examine how detection results vary between collection scenes.

**展示格式与交互表现 / Display and behavior**

显示采集标签，选择类别后只看对应样本。天气和场景独立，选择雨天不应自动选择任何道路类型。

Show the collection label and filter to the selected scene. Weather and scene are independent; choosing rain must not imply a road type.

**数据来源与计算口径 / Source and calculation**

道路样本的 scene（分类字符串）保存采集环境类别，统计时按样本行分组。同一场景可以包含不同天气和多个目标。

For a road sample, scene is its recorded environment category. Group sample rows by scene. A scene may include several weather conditions and many detected objects.

**关联需求 / Related requirements**

- BRW-WEATHER-01 · 场景天气条件 / Scene weather conditions [口径联动 / Related behavior]：道路场景和天气可组合筛选，两项条件分别读取各自字段。 / Road scene and weather filters can be combined while reading their respective fields.

### BRW-ROBOT-09 · 机器人采集工位 / Robot collection workcell

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标明轨迹采集于哪个操作台或装配环境，便于核查不同工位的表现。

Identify the workcell or assembly setting in which an episode was collected.

**展示格式与交互表现 / Display and behavior**

按登记的工位名称显示，例如装配桌 A 与装配桌 B 分开。相同任务指令可在多个工位执行，不按指令合并场景。

Keep registered workcell names separate, such as assembly tables A and B. A shared instruction does not merge distinct collection locations.

**数据来源与计算口径 / Source and calculation**

具身轨迹的 scene（字符串）是该轨迹的采集工位标签，与相机流和最终结果分开存储。不同轨迹可共享工位标签。

For a robot episode, scene is its workcell label string, stored separately from camera streams and the final outcome. Multiple episodes may share a workcell.

**关联需求 / Related requirements**

- BRW-ROBOT-05 · 轨迹执行结果 / Episode execution outcome [口径联动 / Related behavior]：可在同工位范围内比较成功与掉落轨迹的终态。 / Compare successful placements and drops within the same workcell.

### BRW-ROAD-03 · 道路难例复核预测层 / Road hard-case review predictions

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

保留专门用于难例复核的预测，使复核人员可与常规道路检测输出分别对照。

Retain predictions produced for hard-case review independently of ordinary road detections.

**展示格式与交互表现 / Display and behavior**

按派生结果展示对象数与类别；有层但为空和没有该层分别表达。查看或隐藏复核层不会把结果写入真值。

Show derived object counts and labels. Distinguish an empty output from an absent layer. Inspecting or hiding review predictions must not write them into references.

**数据来源与计算口径 / Source and calculation**

Sample.pred_road_hard_review（预测对象集合）绑定主图 screenshot，使用该层记录的模型与本体版本。与常规预测同类别的框也保留各自来源。

Sample.pred_road_hard_review is a prediction collection targeting screenshot, with its own model and ontology version. Even matching classes retain provenance separate from ordinary predictions.

**关联需求 / Related requirements**

- BRW-BOX-02 · 道路检测模型预测框 / Road detector predictions [口径联动 / Related behavior]：同图上的两类预测需要分层比较，不能将其对象数直接累加为一次运行结果。 / Compare the two prediction layers on the same image without summing their objects as one run.

### BRW-ROAD-04 · 行车记录视频 / Dashcam sequence

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看单帧前后的交通过程，为遮挡、运动方向和短时事件提供上下文。

Inspect traffic before and after a frame to review occlusion, motion direction and short events.

**展示格式与交互表现 / Display and behavior**

表格展示视频资源入口，打开后保留该样本和视频字段，字幕或事件按视频时间对齐。单个静态截图不能代替可播放视频。

Open the video with both sample and field retained. Align subtitles or events by video time. A still frame cannot stand in for playable video.

**数据来源与计算口径 / Source and calculation**

Sample.dashcam_video（视频资源引用）标识本条行车片段，时间段以该媒体时间基准表达。预览封面不是第二条样本。

Sample.dashcam_video references the driving clip for the row. Intervals use that media clock. Its preview poster is not another sample.

**关联需求 / Related requirements**

- BRW-ROAD-05 · 行车字幕与事件时间段 / Driving subtitle and event intervals [口径联动 / Related behavior]：行车字幕必须挂接至该视频时间轴上。 / Driving subtitles must reference this specific video timeline.

### BRW-ROAD-05 · 行车字幕与事件时间段 / Driving subtitle and event intervals

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

把与行车视频对应的字幕或事件定位到具体时段，供逐段核对。

Locate a subtitle or event within the driving video for interval-by-interval inspection.

**展示格式与交互表现 / Display and behavior**

展示时间段集合的摘要，进入详情后参照起止时间核查。与图像框区分：时间段表达发生在何时，而非画面中的位置。

Summarize intervals and inspect their start/end times in detail. Unlike image boxes, an interval identifies when an event occurred rather than its position in a frame.

**数据来源与计算口径 / Source and calculation**

Sample.subtitle（时间段集合）在本子集中以 dashcam_video 为目标，每项有时间边界和相应文字或类别。统计分段数量按记录项计。

Sample.subtitle is a temporal collection targeting dashcam_video in this subset. Each entry carries interval boundaries and its text or label. Count interval records.

**关联需求 / Related requirements**

- BRW-ROAD-04 · 行车记录视频 / Dashcam sequence [口径联动 / Related behavior]：若视频引用失效，应保留段记录并说明无法回放原片段。 / If video access fails, retain the interval records and report that playback is unavailable.

### BRW-ASR-08 · 录音业务场景 / Recording scenario

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指出为什么产生这段录音，例如售后沟通，让转写质量可以按业务场景检查。

Identify the business setting of a recording, such as post-sale support, for scenario-specific transcript review.

**展示格式与交互表现 / Display and behavior**

显示来源登记的场景标签；选择某个值仅收窄结果，不切换数据集。未登记的场景不归入已有标签。

Show the registered scenario label. Selecting a value narrows results without switching datasets. Do not assign unlabeled recordings to an existing category.

**数据来源与计算口径 / Source and calculation**

Sample.scenario（字符串）描述录音用途。按完整标签分组，不从预测文本中猜测业务场景。

Sample.scenario is a string describing recording purpose. Group by the complete label rather than guessing from the predicted transcript.

**关联需求 / Related requirements**

- BRW-FILT-02 · 用单元格的值筛选 / Filter by the value of a cell [口径联动 / Related behavior]：可按本行场景值定位同类录音，再比较识别错误。 / Filter on this scenario value before comparing recognition errors across similar calls.

### BRW-ASR-09 · 口音与环境标签 / Accent and acoustic environment

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标记录音的口音、噪声环境等采集条件，便于核对困难条件下的识别。

Identify the accent or acoustic conditions assigned during collection for targeted recognition review.

**展示格式与交互表现 / Display and behavior**

保留完整原标签；标签中同时包含口音与噪声时不自动拆成两次计数。未登记时与“无噪声”区分。

Keep the full source label. A compound accent/noise label does not contribute two counts. Missing is distinct from an explicit quiet-environment label.

**数据来源与计算口径 / Source and calculation**

Sample.accent_noise（字符串）是采集记录中的环境分类。标签是定性值，不等价于以分贝计的信噪比。

Sample.accent_noise is the categorical environment string recorded at collection. It is qualitative, not a numerical signal-to-noise measurement.

**关联需求 / Related requirements**

- BRW-ASR-10 · 录音信噪比 / Recording signal-to-noise ratio [口径联动 / Related behavior]：环境标签与信噪比可并列核对，但不能互相换算。 / Inspect the environment label beside signal-to-noise ratio without converting one into the other.

### BRW-ASR-10 · 录音信噪比 / Recording signal-to-noise ratio

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

衡量源录音中信号相对于噪声的强弱，辅助发现背景噪声影响识别的样本。

Inspect signal strength relative to noise when investigating recognition failures in noisy recordings.

**展示格式与交互表现 / Display and behavior**

单位为 dB，按数值比较；零分贝是有效读数，负值也合法。没有测量值保持缺失，不解释为静音。

Use dB and compare numerically. Zero and negative decibel values are valid. A missing measurement is not silence.

**数据来源与计算口径 / Source and calculation**

Sample.snr_db（可空数值）读取采集阶段登记的信噪比。若由功率计算，值为 10 × log10（信号功率 / 噪声功率），不是两个分贝值相除。

Sample.snr_db is the nullable SNR measurement registered at intake. When calculated from powers, use 10 × log10(signal power / noise power), not the quotient of two decibel readings.

**关联需求 / Related requirements**

- BRW-ASR-05 · 录音字符错误率 / Character error rate per recording [口径联动 / Related behavior]：按信噪比选取样本后，可以对照同组录音的字符错误率。 / After selecting an SNR range, compare the recordings’ character error rates.

### BRW-ASR-11 · 话单或会议编号 / Call or meeting identifier

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

将录音样本追溯到上游通话或会议记录，避免用表格序号冒充来源编号。

Trace a recording to the originating call or meeting record independently of its table position.

**展示格式与交互表现 / Display and behavior**

按原字符串展示，保留前导零和分隔符。不同样本可能关联同一通话；点击某行编号仍打开该样本。

Preserve the string including leading zeros and separators. Multiple samples can refer to one call; the item-number action still opens that particular sample.

**数据来源与计算口径 / Source and calculation**

Sample.call_id（字符串）为来源系统的通话或会议键，不能假定跨来源全局唯一。定位一条数据仍使用数据集与样本标识。

Sample.call_id is the call or meeting key from the source system, not necessarily unique across sources. Address a sample using the dataset and sample ID.

**关联需求 / Related requirements**

- BRW-ROW-01 · 通过样本编号打开详情 / Open a sample by number [口径联动 / Related behavior]：样本详情通过行标识打开，不能仅凭相同话单号合并记录。 / Open details by row identity and never collapse records solely because their call IDs match.

### BRW-ASR-12 · 录音时长（秒） / Recording duration in seconds

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

给出整条录音的持续时长，用于核对分段边界与发言占比。

Show the full recording length for validating segment boundaries and the fraction containing speech.

**展示格式与交互表现 / Display and behavior**

表格按秒显示，可按数值比较；与播放器的分:秒格式区分。未知时长不当作一条零秒录音。

Display seconds in the table for numeric comparison, independently of the player’s minutes:seconds display. Unknown duration is not a zero-length recording.

**数据来源与计算口径 / Source and calculation**

Sample.duration（非负数值，秒）为媒体登记时长。分段结束时间不可超出对应录音；转写文本长度不用于推算持续时间。

Sample.duration is the nonnegative registered media length in seconds. Segment ends must not exceed their recording; never estimate duration from transcript text length.

**关联需求 / Related requirements**

- BRW-ASR-04 · 有效语音占录音时长的比例 / Fraction of recording containing speech [口径联动 / Related behavior]：计算语音占比时使用整条录音时长，而非最后一段的结束时刻。 / Speech coverage uses the full recording duration rather than the last segment’s end time.

### BRW-ASR-13 · 录音说话人数 / Number of speakers in a recording

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分双人通话与多人会议样本，不把多个发言片段误当作多个人。

Distinguish two-person calls and multi-party meetings without counting separate turns as separate people.

**展示格式与交互表现 / Display and behavior**

显示非负整数；缺少标记者记录时显示未知。不要用声道数量代替说话人数，单声道也可能记录多人。

Show a nonnegative integer, with unknown for an absent registration. Do not substitute channel count: a mono recording can contain multiple speakers.

**数据来源与计算口径 / Source and calculation**

Sample.speaker_count（整数）为来源登记的人数。若从参考分段核验，在本录音内对非空说话人标识去重；同一人出现多段只算一次。

Sample.speaker_count is the registered integer speaker count. To cross-check from references, deduplicate nonempty speaker IDs within this recording, counting repeated turns once.

**关联需求 / Related requirements**

- BRW-ASR-03 · 参考语音分段数 / Reference segment count [口径联动 / Related behavior]：同一录音的参考段数可以大于说话人数，二者不可互换。 / One recording may have many more reference turns than distinct speakers.

### BRW-CALL-01 · 通话或会议录音 / Call or meeting recording

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

关联当前客服或会议记录的完整声音材料，供转写核查或回听。

Identify the full audio material attached to a support or meeting record for listening and transcript checks.

**展示格式与交互表现 / Display and behavior**

可访问时提供播放入口，无法解析附件时显示无附件。存在文件名不等于能够播放；不直接启动自动播放。

Offer playback when accessible; indicate a missing attachment when the asset cannot be resolved. A file name alone does not establish playability. Do not autoplay.

**数据来源与计算口径 / Source and calculation**

Sample.recording（音频资源引用）定位该行的单个录音附件。时长、采样率与声道数取媒体元数据，不由文件扩展名推断。

Sample.recording is the single audio asset reference for this row. Read duration, sampling rate and channel count from media metadata rather than inferring them from the extension.

**关联需求 / Related requirements**

- BRW-MEDIA-01 · 从媒体单元格预览原件 / Preview a media field [口径联动 / Related behavior]：播放入口需在录音引用可解析时才打开对应媒体字段。 / Open the corresponding media field only when its recording reference resolves.

### BRW-CALL-02 · 语音留言附件组 / Voice-message attachments

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分单条通话录音与一张工单随附的多段语音留言。

Distinguish the main call recording from a collection of separate voice messages attached to a ticket.

**展示格式与交互表现 / Display and behavior**

摘要按附件数量显示，保留来源顺序；数组为空表示没有留言，列表中不可读的附件各自提示失败。

Summarize by attachment count in source order. An empty array means no voice messages; report individual unreadable attachments independently.

**数据来源与计算口径 / Source and calculation**

Sample.voicemails（音频引用数组）每个元素是一段独立留言。数量取附件元素数，不按说话人数或句段数量计数。

Sample.voicemails is an array of audio references, one per separate message. Count attachment elements rather than speakers or transcript intervals.

**关联需求 / Related requirements**

- BRW-CALL-01 · 通话或会议录音 / Call or meeting recording [口径联动 / Related behavior]：完整通话和留言数组来自不同字段，查看时要带对字段名。 / Full calls and voice-message arrays occupy different fields; carry the correct field into preview.

### BRW-ATTACH-01 · 操作录屏 / Screen recording

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看工单随附的操作过程，区分动态复现材料与静态截图。

Inspect the sequence of actions attached to a support ticket separately from static screenshots.

**展示格式与交互表现 / Display and behavior**

按视频预览；可读取时进入该行的录屏字段，不能读取时保留缺件提示。不得用首帧图代替完整视频的可播放状态。

Preview as video; open the row’s screen recording when available, otherwise report unavailability. A poster image alone does not establish playback availability.

**数据来源与计算口径 / Source and calculation**

Sample.screen_video（视频引用）定位录屏附件；时长以秒、帧率以帧/秒保存于资源元数据。一个文件即一个资源，不按帧计附件数。

Sample.screen_video references the screen recording. Resource metadata records seconds and frames per second. Each file is one attachment regardless of frame count.

**关联需求 / Related requirements**

- BRW-MEDIA-01 · 从媒体单元格预览原件 / Preview a media field [口径联动 / Related behavior]：录屏单元格必须把样本及录屏字段同时传入查看器。 / The cell passes both the sample and its screen-recording field into the viewer.

### BRW-ATTACH-02 · 客服说明文档 / Support reference manual

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让复核人员查看工单引用的操作说明或政策文件，以核对回答依据。

Inspect the instruction or policy document referenced by a support ticket when reviewing its answer.

**展示格式与交互表现 / Display and behavior**

文档可以预览时定位该附件；不可访问时提示无预览。多个工单引用同一份说明书不应复制出不同文档内容。

Open this attachment when a preview exists and report unavailable previews. Tickets sharing a manual should not acquire divergent copies of its content.

**数据来源与计算口径 / Source and calculation**

Sample.manual（文档引用）指向参考说明文件，页数取文档元数据。引用关系不意味着工单负责人能够修改源手册。

Sample.manual references a support document. Page count comes from its document metadata. A reference does not grant the ticket owner edit rights on the manual.

**关联需求 / Related requirements**

- BRW-MEDIA-01 · 从媒体单元格预览原件 / Preview a media field [口径联动 / Related behavior]：文档预览需解析说明文件的引用，并保留原工单上下文。 / Resolve the manual reference for preview while preserving the originating ticket.

### BRW-ATTACH-03 · 工单补充附件 / Supplementary ticket file

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

保留客户提交的凭证或其他补充资料，不将其与固定参考手册混为一类。

Keep customer-supplied evidence and supplementary files separate from common reference manuals.

**展示格式与交互表现 / Display and behavior**

显示附件状态与可用入口。没有浏览器预览能力时保留附件引用和缺少预览提示，不宣称文件已损坏。

Show attachment status and available actions. If browser preview is unsupported, retain the file reference and explain the missing preview without declaring corruption.

**数据来源与计算口径 / Source and calculation**

Sample.attachment（文件资源引用）定位工单的补充文件；文件类型和访问能力取资源记录，不能仅由用户填写的名称决定。

Sample.attachment references a supplementary ticket file. Determine media type and access capability from its resource record, not just a user-supplied filename.

**关联需求 / Related requirements**

- BRW-HIST-03 · 按媒体能否预览筛选 / Filter by media preview availability [口径联动 / Related behavior]：该附件是否具备可预览资源影响本字段的可用性分布。 / The attachment’s actual preview availability contributes to this field’s availability distribution.

### BRW-ATTACH-04 · 工单图片组 / Ticket photo collection

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

浏览客户随工单提交的多张图片，并保留它们与同一条问题的关系。

Inspect the multiple photos submitted with one ticket while preserving their relationship to its question.

**展示格式与交互表现 / Display and behavior**

按图片组呈现并标记数量；有可用图片时可进入详情查看。两张照片属于一条样本，不应据此增加样本命中数。

Show the collection and its size, offering detail when imagery is available. Two photos attached to one ticket are still one matching sample.

**数据来源与计算口径 / Source and calculation**

Sample.photos（图像资源引用数组）按来源顺序存储每张图片。区分缺失字段、空数组和元素不可读取三种情况。

Sample.photos is an ordered array of image references. Distinguish a missing field, an empty collection and individual unreadable images.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [口径联动 / Related behavior]：命中样本数按工单行计，不按这组图片的附件数展开。 / Count matching ticket rows rather than expanding photo attachments into extra samples.

### BRW-CHANNEL-01 · 工单受理渠道 / Ticket intake channel

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查明是电话还是在线客服受理，以便对照同一渠道内的问题与回答。

Identify whether the ticket came through a call or online support and compare responses within that channel.

**展示格式与交互表现 / Display and behavior**

按来源登记的自然语言值显示，按同值胶囊可筛选。缺失不推断为在线渠道，语言切换不改变底层值。

Display the registered channel label with exact-value filtering. Do not infer an online channel for missing values; interface translation preserves the stored value.

**数据来源与计算口径 / Source and calculation**

Sample.channel（分类字符串）记录该工单的受理渠道，按一条工单一个值统计；渠道不是数据的导入文件名。

Sample.channel is the categorical intake channel, counted once per ticket. It is distinct from the file that imported the record.

**关联需求 / Related requirements**

- BRW-TICKET-01 · 工单上下文 / Ticket context [口径联动 / Related behavior]：工单上下文也可能带源渠道，可在同一行核对而非按名称跨工单合并。 / The ticket context may also identify the source channel; cross-check within the same row.

### BRW-SCORE-01 · 样本登记置信度 / Registered sample confidence

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看此条样本登记的置信分，区别于某个检测框或语音片段的模型分数。

Inspect the confidence assigned to the sample independently of any box or speech-segment score.

**展示格式与交互表现 / Display and behavior**

按 0–1 数值展示和比较，零分与未提供分别显示；不因为其他对象分数更高而替换该行读数。

Display and compare a number from 0 to 1, keeping zero distinct from missing. Do not replace the row score with a higher object-level score.

**数据来源与计算口径 / Source and calculation**

Sample.confidence（可空数值）为行级录入分数。区间统计排除缺失；不能取该行所有预测对象的平均值当作原分。

Sample.confidence is a nullable, recorded row score. Exclude missing values from range statistics. Do not reconstruct it by averaging prediction objects.

**关联需求 / Related requirements**

- BRW-HIST-01 · 从数值直方图筛选区间 / Filter by a numeric histogram bin [口径联动 / Related behavior]：数值柱只统计落入该区间的有效样本分数。 / A numeric bin counts valid row scores inside its bounds.

### BRW-IMAGE-01 · 图像描述文本 / Image caption

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

将图像与对应的描述作为一对材料检查，识别图文内容不匹配的样本。

Inspect image and caption as a pair to identify mismatches between visual content and its description.

**展示格式与交互表现 / Display and behavior**

逐行保留原描述，可展开长文本。空描述不从文件名补写；找相似时可以仅以该字段的文字为参考。

Preserve the original caption per row and expand long text. Never fill absent captions from filenames. A field-specific similarity query may use only this caption.

**数据来源与计算口径 / Source and calculation**

Sample.caption（字符串）为当前图像样本的来源描述；同一描述可对应多张不同图片，不作为图像去重主键。

Sample.caption is the source description string for the image sample. Multiple images can share a caption, so it is not an image deduplication key.

**关联需求 / Related requirements**

- BRW-SIM-02 · 按指定字段查找相似数据 / Find neighbors by one field [口径联动 / Related behavior]：从描述字段发起相似检索时，参考对象不是整行的媒体与元数据组合。 / Similarity from a caption uses the field value rather than the entire multimodal row.

### BRW-IMAGE-02 · 图文对中的图像 / Image in an image–caption pair

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确定一条图文样本描述的是哪张图，避免配对关系随列表排序而改变。

Identify the image described by a caption without letting table order determine the pairing.

**展示格式与交互表现 / Display and behavior**

显示可访问的图像预览；无法读取时仍保留同一行的描述。点击预览打开这张图所在样本，不跳转到同名资源的另一行。

Display an accessible image preview. Keep its caption on the same row if media cannot be read. Opening a preview targets that sample, never a different row with the same filename.

**数据来源与计算口径 / Source and calculation**

Sample.image（图像资源引用）与同一行的 caption 构成图文对。资源身份与样本身份独立，不以描述文本定位文件。

Sample.image is an image reference paired with caption on the same row. Resource identity is distinct from sample identity; never locate files by caption text.

**关联需求 / Related requirements**

- BRW-IMAGE-01 · 图像描述文本 / Image caption [口径联动 / Related behavior]：描述与图像通过同一样本关联，排序后仍要保持配对。 / The caption and image stay paired by sample after reordering.

### BRW-IMAGE-03 · 右侧相机画面 / Right camera frame

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在双目或多相机样本中明确展示右视角，避免把两个摄像头的目标坐标混用。

Identify the right view in stereo or multi-camera samples so detections stay in the correct coordinate space.

**展示格式与交互表现 / Display and behavior**

以右相机原始资源预览，画面缺失时保留右侧字段空态。左右同时查看时不复制主图填补空缺。

Preview the right-camera asset. If missing, retain an empty right field rather than duplicating the primary image in a side-by-side view.

**数据来源与计算口径 / Source and calculation**

Sample.screenshot_right（图像资源引用）为该样本的右侧镜头，绑定右图标注的 targetField；归一化框按右图自身尺寸换算。

Sample.screenshot_right references the row’s right-camera image and is the targetField for right-view annotations. Scale normalized boxes using this image’s own dimensions.

**关联需求 / Related requirements**

- BRW-BOX-03 · 右侧相机真值框 / Reference boxes on the right camera [口径联动 / Related behavior]：右侧真值框必须投影到该字段的图像，不能照搬至主图。 / Right-camera reference boxes belong on this field, not the primary image.

### BRW-WEATHER-01 · 场景天气条件 / Scene weather conditions

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在道路样本中比较不同天气对目标可见度和模型结果的影响。

Compare target visibility and detection results across recorded weather conditions in road samples.

**展示格式与交互表现 / Display and behavior**

展示采集时登记的天气类别；按标签筛选，不把夜间或拍摄地点误归为天气。缺失条件单独处理。

Show the recorded weather category. Filter by that label without treating time of day or location as weather. Keep missing conditions separate.

**数据来源与计算口径 / Source and calculation**

Sample.weather（枚举字符串）属于当前道路样本的环境元数据，不读取实时天气。按登记值聚合样本，不按检测框数计数。

Sample.weather is the environmental category recorded with this road sample, not a live forecast. Group sample rows by the registered value, not by box count.

**关联需求 / Related requirements**

- BRW-BOX-02 · 道路检测模型预测框 / Road detector predictions [口径联动 / Related behavior]：限定雨天等条件后，可在同一范围核对道路检测预测。 / Restrict the population by weather before reviewing road-model detections.

### BRW-MEET-01 · 会议主题 / Meeting topic

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

按讨论内容区分会议录音，快速定位同一主题下的转写材料。

Distinguish meeting recordings by discussion topic and locate related transcripts.

**展示格式与交互表现 / Display and behavior**

显示会议记录的主题标签，支持按已有值收窄列表；没有主题时不截取第一句转写作为标题。

Show the registered meeting topic and narrow by existing labels. Do not use the first transcribed sentence as a substitute for a missing topic.

**数据来源与计算口径 / Source and calculation**

Sample.topic（分类字符串）为来源会议的主题；允许不同会议共用同一主题。按主题统计使用样本行数，不按说话人计数。

Sample.topic is the meeting’s registered category string. Multiple meetings can share it. Count sample rows by topic, not individual speakers.

**关联需求 / Related requirements**

- BRW-MEET-02 · 会议转写正文 / Meeting transcript [口径联动 / Related behavior]：限定会议主题后，可核对同组录音的完整转写。 / Narrowing by meeting topic allows comparison of the associated transcripts.

### BRW-MEET-02 · 会议转写正文 / Meeting transcript

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

提供会议录音对应的连续文字内容，便于搜索和对照原始发言。

Provide the continuous text associated with a meeting recording for search and comparison with the audio.

**展示格式与交互表现 / Display and behavior**

保持原文顺序，长文本可展开；此列不承诺逐词时间戳。没有转写时不把标题或主题误作正文。

Preserve utterance order and allow expansion. This text field does not imply word-level timestamps. Do not substitute a title or topic for a missing transcript.

**数据来源与计算口径 / Source and calculation**

Sample.transcript（字符串）保存当前录音的转写正文。与 recording 通过样本关联；逐段说话人和边界若存在，应由单独的结构化分段字段承载。

Sample.transcript is the transcript string for the recording on the same row. Where available, speaker intervals and boundaries belong in a separate structured segment field.

**关联需求 / Related requirements**

- BRW-CALL-01 · 通话或会议录音 / Call or meeting recording [口径联动 / Related behavior]：审阅转写时，应回听与该行关联的录音原件。 / Check transcript accuracy against the original recording on the same row.

### BRW-SORT-01 · 按当前数据列排序 / Sort by this sample column

筛选与视图 / Filter or view

**功能说明 / Purpose**

按正在核查的值排列结果，例如先看最低置信度或最近创建的样本。

Order matching samples by the field under review, for example lowest confidence or most recent creation time.

**选项规则与联动交互 / Options and behavior**

可排序表头依次切换升序、降序和默认编号顺序；切到另一列从升序开始。排序后回第一页，不改变条件。媒体和结构化对象不提供标量排序。

Cycle a sortable header through ascending, descending and default item order. Start ascending on a different field. Return to page one without changing predicates. Media and structured collections have no scalar sort.

**查询过滤规则 / Query semantics**

数值按大小、时间按时间戳、布尔按真假、文本按字符序排列。空值在两种方向均置末，平局依次按编号与样本标识打破。

Compare numeric magnitude, timestamp, Boolean value or collated text as appropriate. Nulls sort last in both directions; break ties by item number and then sample identifier.

**关联需求 / Related requirements**

- BRW-LIST-01 · 当前命中数据量 / Matching sample count [口径联动 / Related behavior]：改变顺序不应改变完整查询的命中数。 / The order can change without changing the matching population.

### BRW-WHERE-01 · 从列头配置字段条件 / Build a predicate from a column header

入口动作 / Entry action

**功能说明 / Purpose**

针对正在查看的列建立条件，不让用户在所有字段中重新寻找它。

Start a condition for the column under inspection without making the reviewer locate it in a field list.

**入口状态与点击交互 / Availability and activation**

点击列头的筛选图标打开条件编辑器，预选该字段及其适用操作符。已有条件保留并复制为可编辑草稿。只有应用后重算列表，取消不改变结果。

Open the condition editor with the field and its compatible operator preselected. Copy existing conditions into an editable draft. Recompute rows only after Apply; cancellation leaves the result unchanged.

**关联需求 / Related requirements**

- BRW-FILT-01 · 打开筛选与排序 / Open filters and sorting [触发目标 / Opens]：列头入口在统一筛选面板内编辑完整条件集合。 / The column shortcut edits the full condition set in the shared filter panel.

### BRW-EXPAND-01 · 展开或收起单元格全文 / Expand or collapse a cell’s full text

筛选与视图 / Filter or view

**功能说明 / Purpose**

在表格里读全过长问题、答复或结构化工单，不必离开当前行逐条比对。

Read a long question, answer or structured ticket in the table without leaving the row under comparison.

**选项规则与联动交互 / Options and behavior**

内容超过当前列宽两行预览时才提供展开，点击显示该格全文并可再次收起；短内容没有无效按钮。展开状态区分样本与字段，不改变排序、过滤和其他行。

Offer Expand only when content overflows the two-line preview at the current column width. Reveal that cell’s full content and allow collapse. Short values need no button. Track expansion per sample and field without changing sort, filters or other rows.

**关联需求 / Related requirements**

- BRW-TICKET-01 · 工单上下文 / Ticket context [口径联动 / Related behavior]：展开工单上下文时需保留原 JSON 的字段与嵌套值。 / Expanding a ticket context must preserve its original JSON fields and nested values.

### BRW-AUDIO-09 · 逐字对照预测与参考 / Compare predicted and reference characters

筛选与视图 / Filter or view

**功能说明 / Purpose**

帮助复核人找到预测转写里具体的错字、漏字和多字，而不仅是看到一个错误率。

Locate individual substitutions, omissions and insertions instead of only reporting an aggregate error rate.

**选项规则与联动交互 / Options and behavior**

默认选中；显示预测与参考的编辑差异，关闭后保留参考段和播放位置。再次开启按当前录音重新呈现，开关不会改写转写内容。

Enable by default to show edits between prediction and reference. Disabling keeps reference segments and playback position intact. Re-enabling shows the current recording’s comparison without modifying either transcript.

**关联需求 / Related requirements**

- BRW-ASR-05 · 录音字符错误率 / Character error rate per recording [口径联动 / Related behavior]：字符编辑对照解释同一录音字符错误率的来源。 / Character edits explain the error rate for this recording.

### BRW-AUDIO-10 · 通过转写时间戳跳段 / Seek using a transcript timestamp

入口动作 / Entry action

**功能说明 / Purpose**

从正在读的转写句子直接定位录音，检查文字对应的实际发音。

Seek from the utterance being read to the corresponding audio to verify what was spoken.

**入口状态与点击交互 / Availability and activation**

每句显示起止秒数，保留两位小数。点击将该句设为当前核对段，并把录音定位至其起点；不会创建新转写段或更改边界。

Show start and end seconds to two decimals. Selecting a timestamp marks the segment under review and seeks to its start without creating a segment or changing its boundaries.

**关联需求 / Related requirements**

- BRW-AUDIO-07 · 按说话人轨道定位转写片段 / Seek to a transcript segment on a speaker lane [口径联动 / Related behavior]：同一参考段的文本时间戳和说话人轨道使用相同起点。 / The textual timestamp and speaker lane for a reference segment use the same start.

### BRW-AI-01 · 选择样本处理与策展操作 / Choose an AI processing or curation action

入口动作 / Entry action

**功能说明 / Purpose**

从当前浏览结果发起预标注、是非或打分策展、向量索引构建或随机抽取。

Start pre-labeling, binary or score-based curation, vector indexing or random sampling from the current results.

**入口状态与点击交互 / Availability and activation**

选择预标注需要管理权限及命中样本；已有勾选时保留，无勾选则带入命中集合。决策策展带入筛选后的标识，索引与抽样各进自己的配置。打开菜单不会执行推理。

Pre-labeling needs management access and matching rows. Preserve a selection if present; otherwise carry all matches. Decision curation receives filtered IDs, while indexing and sampling open their respective configurations. Merely opening this menu never starts inference.

**关联需求 / Related requirements**

- BRW-BULK-01 · 选择跨页的全部命中样本 / Select matching samples across all pages [口径联动 / Related behavior]：预标注前可跨页确认选择集，避免只处理当前分页。 / Select all matching pages before pre-labeling when the intended scope exceeds one page.

### BRW-ANNOTATED-01 · 按是否已有标注筛选 / Filter by annotation presence

筛选与视图 / Filter or view

**功能说明 / Purpose**

将已有标注与仍待补标的样本分开查看，规划下一批标注工作。

Separate samples with annotations from those still awaiting annotation when planning the next batch.

**选项规则与联动交互 / Options and behavior**

默认全部。已有标注和未标注为互斥单选，立即替换该条件并回到第一页；选择全部只移除此条件，不清除搜索和其他字段筛选。

Default to All. Annotated and Unannotated are mutually exclusive; replace the condition and return to page one. All removes only this condition, preserving search and other field constraints.

**查询过滤规则 / Query semantics**

使用样本的 hasAnnotation 布尔标记做等值比较，不能按当前是否显示叠加或是否勾选该行推断标注状态。

Match the sample’s Boolean hasAnnotation value. Do not infer annotation presence from overlay visibility or whether the row is selected.

**关联需求 / Related requirements**

- BRW-FILT-01 · 打开筛选与排序 / Open filters and sorting [上游数据 / Data source]：标注状态是筛选与排序中的业务条件，可与其他已生效条件组合。 / Annotation presence is a business condition in Filter & sort that combines with other active predicates.

### BRW-SAVED-01 · 应用已保存视图 / Apply a saved browse view

筛选与视图 / Filter or view

**功能说明 / Purpose**

恢复同一子集先前保存的查询范围，用相同条件复查新增或修订过的样本。

Restore a query saved for this subset and recheck new or revised samples under the same conditions.

**选项规则与联动交互 / Options and behavior**

选中命名视图后载入其查询与展示配置；选全部数据清除当前视图查询。字段条件仍有未应用草稿时阻止切换，提示先应用或取消；新建与管理选项各自打开视图管理。

Load a named view’s query and presentation. All data clears the active view query. Block switching while field conditions have unapplied edits and prompt to apply or cancel. New and Manage open their respective view management actions.

**关联需求 / Related requirements**

- BRW-WHERE-01 · 从列头配置字段条件 / Build a predicate from a column header [口径联动 / Related behavior]：从列头打开的条件草稿应先处理，避免切换视图时丢失。 / Resolve any draft predicate opened from a column before replacing the view.

### RUN-TAB-01 · 查看数据处理运行 / Inspect processing runs

入口动作 / Entry action

**功能说明 / Purpose**

把预标注、质量扫描、难例挖掘与向量构建等改变或分析样本的任务汇入一处。

Find pre-labeling, quality scans, mining and vector construction together as operations on samples.

**入口状态与点击交互 / Availability and activation**

按发生时间从新到旧列出该数据集的处理记录；切换页签回到第一页，导入、导出及读取请求分别查看。

List processing runs for this dataset newest first. Switching tabs starts on page one; imports, exports and read requests have separate ledgers.

**关联需求 / Related requirements**

- RUN-FILTER-01 · 按处理类型查运行 / Filter runs by processing type [触发目标 / Opens]：处理类型筛选用于从多种运行中只看一种。 / The type filter isolates one process from this combined ledger.

### RUN-TAB-02 · 查看导入记录 / Inspect import runs

入口动作 / Entry action

**功能说明 / Purpose**

追查哪次导入把样本写入目标版本，并沿记录检查分批处理结果。

Trace the import that wrote samples to a target version and inspect its batch outcomes.

**入口状态与点击交互 / Availability and activation**

只列导入作业；进入后清空前一页签的任务搜索，从第一页开始。读取或下载文件不构成一次导入。

List only import jobs. Clear the preceding tab’s search and start on page one. Reading or downloading a file is not an import.

**关联需求 / Related requirements**

- RUN-DETAIL-01 · 打开单次运行详情 / Open one execution record [触发目标 / Opens]：从导入任务详情核对固定范围和实际写入结果。 / Import details identify the captured target scope and actual write outcome.

### RUN-TAB-03 · 查看导出作业记录 / Inspect export runs

入口动作 / Entry action

**功能说明 / Purpose**

核对基于数据集生成交付文件的作业，与后来对该文件的下载分别追溯。

Trace the job that built a dataset delivery separately from subsequent downloads of the file.

**入口状态与点击交互 / Availability and activation**

只展示当前数据集的导出任务。切换不生成新文件，不把一次文件下载算作新的导出作业。

Show export jobs belonging to this dataset. Opening the tab does not create a file, and downloading one is not a new export job.

**关联需求 / Related requirements**

- EXP-SRC-01 · 查看导出来源版本 / View export source version [口径联动 / Related behavior]：归档文件保留生成它的来源版本，以便与导出作业对照。 / An archived export retains its source version for comparison with the producing job.

### RUN-TAB-04 · 查看外部访问请求 / Inspect external requests

入口动作 / Entry action

**功能说明 / Purpose**

定位调用方何时读取数据、下载文件或访问分享链接，区分拒绝、失败与成功。

Identify when a client read data, downloaded a file or followed a share link and distinguish denials from failures and successes.

**入口状态与点击交互 / Availability and activation**

按请求逐行展示，分页请求分别计数。复制调用示例不产生日志；展开详情查看该请求身份、参数、响应与耗时。

Use one row per request, including separate page fetches. Copying an API example produces no request event. Inspect identity, parameters, response and duration in details.

**关联需求 / Related requirements**

- RUN-TAB-03 · 查看导出作业记录 / Inspect export runs [口径联动 / Related behavior]：生成导出包是作业，随后读取该包才是一次外部请求。 / Creating an export is a job; retrieving that file is an access request.

### RUN-FILTER-01 · 按处理类型查运行 / Filter runs by processing type

筛选与视图 / Filter or view

**功能说明 / Purpose**

把模型预标注、难例挖掘等不同作业分开，定位需要排查的一类运行。

Isolate one family of operations, such as model pre-labeling or hard-case mining, before investigation.

**选项规则与联动交互 / Options and behavior**

默认全部处理类型，与状态和搜索取交集；更改类型回第一页。按运行的业务类型匹配，不按任务名称猜测。

Default to all processing types. Intersect with status and search, returning to page one on change. Match the recorded processing type instead of guessing from job names.

**关联需求 / Related requirements**

- RUN-COL-02 · 作业处理类型 / Run processing category [上游数据 / Data source]：类型选项应与记录列中的标准分类一致。 / Filter choices use the same normalized categories as the processing-type column.

### RUN-FILTER-02 · 按运行状态查任务 / Filter jobs by run state

筛选与视图 / Filter or view

**功能说明 / Purpose**

找出仍在排队、尚在处理或部分失败的任务，便于安排跟进。

Locate queued, active or partially completed jobs for follow-up.

**选项规则与联动交互 / Options and behavior**

全部状态不作限制，其余选项精确匹配作业状态。部分完成不能因已有成功样本而并入已完成；改变选项回到第一页。

All is unrestricted; other options match the job state exactly. Do not classify partial completion as completion because some rows succeeded. Reset pagination after a change.

**关联需求 / Related requirements**

- RUN-COL-04 · 运行生命周期状态 / Run lifecycle state [上游数据 / Data source]：列表中的状态值正是此筛选判断的依据。 / The state displayed in the ledger is the value tested by this filter.

### RUN-FIND-01 · 按任务名称或标识查找运行 / Find a run by name or identifier

筛选与视图 / Filter or view

**功能说明 / Purpose**

通过同事提供的运行标识或任务名片段，直接定位一次处理、导入或导出。

Locate a processing, import or export run from a colleague’s identifier or part of a remembered job name.

**选项规则与联动交互 / Options and behavior**

忽略首尾空白和大小写，匹配名称、标识或业务类型；保留已选状态和类型。空串恢复当前筛选下的全部任务。

Trim whitespace and match name, identifier or task type case-insensitively. Retain status and type filters. An empty query restores all jobs matching those filters.

**关联需求 / Related requirements**

- RUN-COL-01 · 运行名称与唯一标识 / Run name and identifier [上游数据 / Data source]：运行标识能区分重名任务，适合精确找回某次执行。 / The run identifier distinguishes separate executions with the same name.

### RUN-COL-01 · 运行名称与唯一标识 / Run name and identifier

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

识别一次执行，而不是将同一方案名称下的多次任务合并。

Identify an individual execution rather than merging jobs that share a recipe name.

**展示格式与交互表现 / Display and behavior**

名称下方保留稳定标识。点击任务名打开这一条运行；重试或沿用配置产生的新任务有独立身份。

Display the stable identifier below the name. Open that execution from its name; a new run created from the same configuration has its own identity.

**数据来源与计算口径 / Source and calculation**

读取运行记录的 name 与 id；难例任务亦按其任务标识定位，不以分页顺序或名称作为主键。

Use the name and identifier of the run record, including the original mining task identifier. Neither display order nor the name serves as a key.

**关联需求 / Related requirements**

- RUN-DETAIL-01 · 打开单次运行详情 / Open one execution record [触发目标 / Opens]：详情需携带行内运行标识，避免打开同名的另一任务。 / Pass the row identifier to details to avoid opening a namesake.

### RUN-COL-02 · 作业处理类型 / Run processing category

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明这次运行实际做了什么，区分构建指纹、构建索引、生成画布与调用模型。

Describe what the job did, distinguishing fingerprints, indexes and canvas construction from inference.

**展示格式与交互表现 / Display and behavior**

展示标准业务类型；预标注和难例等有更具体子类型时在下一行补充，不把模型名当成类型。

Show the normalized operation and, where available, its pre-label or mining subtype. A model name is not a job category.

**数据来源与计算口径 / Source and calculation**

按任务种类与产出映射分类：有指纹产出归指纹构建，有投影产出归画布；导入和导出分别来自各自作业类别。

Classify from job kind and outputs: fingerprints indicate fingerprint construction and projections indicate canvas construction. Import and export derive from their own job kinds.

**关联需求 / Related requirements**

- RUN-FILTER-01 · 按处理类型查运行 / Filter runs by processing type [口径联动 / Related behavior]：排查同类运行时使用该标准分类作为查询条件。 / Queries for similar runs use this same normalized category.

### RUN-COL-03 · 运行固定数据范围 / Captured run scope

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确定作业执行时消费的版本、子集、划分和输入规模，而非今天浏览页的选择。

Identify the version, subset, split and input size consumed at execution rather than today’s browse selection.

**展示格式与交互表现 / Display and behavior**

第一行显示版本／子集／划分，下面显示输入行数；全部划分不代表跨子集。未记录的版本不回填当前版本。

Show version, subset and split, then input rows. All splits remains within one subset. Never backfill an unknown version with the current one.

**数据来源与计算口径 / Source and calculation**

读取提交范围快照和输入数。难例任务优先按封存的样本标识名单计数，不随源数据增删而变化。

Read the submitted scope and input count. For mining, prefer the captured list of sample identifiers; subsequent membership changes do not alter historical counts.

**关联需求 / Related requirements**

- RUN-DETAIL-01 · 打开单次运行详情 / Open one execution record [上游数据 / Data source]：详情中的逐行结果只应针对当次运行固定的输入。 / Detailed outcomes must refer to this execution’s captured inputs.

### RUN-COL-04 · 运行生命周期状态 / Run lifecycle state

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分等待、进行中、结束以及部分完成等阶段，提示是否已有可查结果。

Distinguish waiting, active, terminal and partially completed runs to indicate availability of outcomes.

**展示格式与交互表现 / Display and behavior**

使用状态文字配合色标，同一状态不因任务类型改变含义；部分完成保留为独立状态。

Pair text with color consistently across job types and keep partial completion distinct.

**数据来源与计算口径 / Source and calculation**

读取运行自身的状态字段，不从成功样本数、说明文字或当前是否可下载倒推。

Read the job’s recorded state independently of its successful sample count, narrative summary or download availability.

**关联需求 / Related requirements**

- RUN-FILTER-02 · 按运行状态查任务 / Filter jobs by run state [口径联动 / Related behavior]：状态筛选必须能精确找回同一状态的记录。 / State filtering must find exactly the records carrying the chosen state.

### RUN-COL-05 · 处理结果摘要 / Processing outcome summary

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

不打开详情即可了解运行返回了什么，例如评价依据、已计分数或部分失败原因。

See what a run returned before opening it, such as scoring coverage, evaluation criteria or partial failures.

**展示格式与交互表现 / Display and behavior**

保留任务类型特有的结果文字；尚无阶段结果时显示等待执行，不把未返回解释为全部成功。

Preserve the outcome specific to the job type. Show a waiting indication when no phase result exists rather than claiming universal success.

**数据来源与计算口径 / Source and calculation**

读取运行阶段回执；难例挖掘显示该任务登记的评价依据。列表只展示已登记内容，不重算历史推理。

Use the job’s phase receipt or the recorded evaluation basis for mining. Display the recorded summary without rerunning historical inference.

**关联需求 / Related requirements**

- RUN-DETAIL-01 · 打开单次运行详情 / Open one execution record [触发目标 / Opens]：摘要不足以判断某条样本时可进入运行明细。 / Inspect execution details when a summary cannot explain an individual sample.

### RUN-COL-06 · 运行发起人与创建时间 / Run initiator and creation time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助协作者确认谁发起了某次运行以及它与相邻运行的先后顺序。

Identify the initiator and establish the chronological order of neighboring runs.

**展示格式与交互表现 / Display and behavior**

时间另行显示。旧记录缺少身份时应明确标识未经记录，不能将当前登录者当作历史发起人。

Show time on a separate line. Identify unknown legacy actors explicitly; never substitute the currently signed-in person.

**数据来源与计算口径 / Source and calculation**

读取创建时记录的 actor、createdAt 或历史 time。转移数据集所有权不应追溯改写发起人。

Use the actor and creation timestamp captured at submission, including legacy time fields. Transferring ownership must not reattribute older executions.

**关联需求 / Related requirements**

- RUN-COL-01 · 运行名称与唯一标识 / Run name and identifier [口径联动 / Related behavior]：同名任务以标识与创建时间交叉核对。 / Cross-check identifiers and creation times for jobs sharing a name.

### RUN-DETAIL-01 · 打开单次运行详情 / Open one execution record

入口动作 / Entry action

**功能说明 / Purpose**

从运行列表追查某项任务的输入、配置、质量或执行结果。

Trace the inputs, configuration and outcomes of a particular job from the run ledger.

**入口状态与点击交互 / Availability and activation**

使用该行的运行标识跳转；难例挖掘恢复对应任务的固定输入并打开结果页，其余任务进入处理详情。查看不重放执行。

Navigate by the row’s run identifier. Restore a mining run’s captured inputs for its results page; other jobs open task details. Inspection does not replay execution.

**关联需求 / Related requirements**

- RUN-COL-03 · 运行固定数据范围 / Captured run scope [上游数据 / Data source]：以当次输入范围解释结果，不能替换为当前浏览列表。 / Interpret outcomes against the captured inputs, never today’s browse list.

### RUN-PRE-01 · 查找预标注运行 / Find a pre-labeling run

筛选与视图 / Filter or view

**功能说明 / Purpose**

在当前版本和子集的预标注历史中，按记录、任务、方案或模型定位一次推理。

Find an inference in the current version and subset by record, task, scheme or model.

**选项规则与联动交互 / Options and behavior**

仅查预标注作业；划分不是全部时要求运行划分匹配。对名称、标识、模型及方案做不区分大小写的包含匹配。清空文本恢复原范围。

Search only pre-labeling jobs, matching the recorded split when a specific split is active. Match substrings in names, identifiers, models and schemes case-insensitively; clear to restore the scope.

**关联需求 / Related requirements**

- RUN-PRE-04 · 运行使用的方案与模型 / Scheme and model used for a run [上游数据 / Data source]：方案和模型搜索应命中当次运行的配置快照。 / Scheme and model queries match the configuration captured for that execution.

### RUN-PRE-02 · 预标注记录与创建时间 / Pre-label record and creation time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用不可混淆的运行标识区分同名的预标注批次，查看它们的创建时间。

Distinguish identically named pre-label batches by run identifier and inspect when they were created.

**展示格式与交互表现 / Display and behavior**

名称、运行标识、创建时间分行排列；时间缺失显示横线，不以最近打开记录的时间代填。

Show name, identifier and creation time separately. Missing time is a dash, never the time of the latest view.

**数据来源与计算口径 / Source and calculation**

从对应预标注任务读取 id、name、createdAt 或旧版时间字段，重新试跑不得改变旧记录的创建时间。

Read id, name and createdAt or its legacy equivalent from the recorded job. A later trial does not rewrite the older creation time.

**关联需求 / Related requirements**

- RUN-DETAIL-01 · 打开单次运行详情 / Open one execution record [触发目标 / Opens]：查看运行必须带入该记录标识才能找到对应的推理结果。 / Run details need this identifier to recover the corresponding inference results.

### RUN-PRE-03 · 预标注任务及输入字段 / Pre-label task and input fields

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分在同一批样本上对不同字段执行的分类、检测或转写任务。

Distinguish classification, detection and transcription jobs that used different fields of the same samples.

**展示格式与交互表现 / Display and behavior**

先显示业务任务名称，再显示该次作业选定的输入字段组合；多输入不可只显示第一列。

Show the business task followed by the input field combination actually selected for this run. Preserve all inputs for composite recipes.

**数据来源与计算口径 / Source and calculation**

按任务配置中的 taskType 与输入配方解析，不按当前子集默认主字段推断历史输入。

Resolve the captured task type and input recipe rather than inferring historical inputs from the current subset default.

**关联需求 / Related requirements**

- RUN-PRE-04 · 运行使用的方案与模型 / Scheme and model used for a run [口径联动 / Related behavior]：比较运行时要同时核对输入与模型方案。 / Comparisons between runs need both the input recipe and model configuration.

### RUN-PRE-04 · 运行使用的方案与模型 / Scheme and model used for a run

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核实结果由哪个模型、哪个已保存方案修订产生，便于复现同一批推理。

Identify the model and saved scheme revision responsible for the outputs so the inference can be reproduced.

**展示格式与交互表现 / Display and behavior**

使用已保存方案时显示名称及版本号，单次配置标为临时配置。另列运行时的模型名称，名称缺失才回退到模型标识。

Show the scheme name and revision, or identify a one-off configuration as temporary. Display the recorded model name, falling back to its identifier when necessary.

**数据来源与计算口径 / Source and calculation**

读取运行的方案快照和模型引用；后续修改方案、默认路由或模型别名，不得改变历史记录的归属。

Read the scheme snapshot and model reference on the run. Later edits to schemes, default routes or aliases must not reassign historical results.

**关联需求 / Related requirements**

- RUN-PRE-01 · 查找预标注运行 / Find a pre-labeling run [口径联动 / Related behavior]：这些快照名称也是检索旧运行所需的关键字。 / Snapshot names are also needed to find older runs by keyword.

### RUN-PRE-05 · 预标注状态及已处理规模 / Pre-label status and processed volume

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断批次是否结束，并区分部分完成中的成功与失败，避免把已处理当作已产出标注。

Determine whether a batch is finished without confusing processed inputs with inputs that yielded annotations.

**展示格式与交互表现 / Display and behavior**

部分完成时显示成功、失败及固定总数；其余状态显示已登记结果数／总输入。正常空结果也是一份结果。

For partial completion show successes, failures and frozen input count. Otherwise show recorded results over inputs. A valid empty output is still a recorded result.

**数据来源与计算口径 / Source and calculation**

总数来自提交清单；部分完成的失败项含执行失败和无效响应。其他状态按有结果记录的样本标识数统计，不累加检测框个数。

Use the submitted population as denominator. Partial failures include execution failures and invalid responses. Otherwise count distinct inputs with a result, not the number of detected objects.

**关联需求 / Related requirements**

- RUN-COUNT-03 · 正常空结果 / Valid empty results [口径联动 / Related behavior]：正常返回零对象需要在结果分析中独立辨认。 / A successful response with zero objects is identified separately in result analysis.

### RUN-PRE-06 · 分析某次预标注结果 / Analyze one pre-labeling run

入口动作 / Entry action

**功能说明 / Purpose**

打开本次运行的类别分布、覆盖率以及失败或正常为空的样本组。

Open class counts, coverage and samples grouped by failure or valid empty output for this execution.

**入口状态与点击交互 / Availability and activation**

按行内运行标识并带入固定版本、子集与划分；没有封存输入时禁用统计入口。切换分析不触发重复推理。

Use the row’s run identifier and captured version, subset and split. Disable analysis without captured inputs. Opening it never repeats inference.

**关联需求 / Related requirements**

- RUN-COUNT-01 · 范围样本总数 / Samples in scope [上游数据 / Data source]：分析分母来自所选运行，而不是目前子集中的行数。 / The denominator belongs to the chosen run, not current subset membership.

### RUN-PRE-07 · 从预标注历史返回样本浏览 / Return from pre-label history to samples

入口动作 / Entry action

**功能说明 / Purpose**

结束历史核查，回到同一数据集的样本表继续选择或复核输入。

Leave run history to select or review inputs in the same dataset.

**入口状态与点击交互 / Availability and activation**

返回时沿用版本、子集与划分；不把历史搜索文本作为样本检索条件，也不自动启动新预标注作业。

Keep the current version, subset and split. Do not turn a history search into a sample filter or launch a new pre-label job.

**关联需求 / Related requirements**

- OVW-TAB-02 · 浏览版本中的样本 / Browse the samples in a version [触发目标 / Opens]：返回的目的地与当前数据集的数据浏览页签一致。 / Return to the browse tab of the current dataset.

### RUN-COUNT-01 · 范围样本总数 / Samples in scope

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

给这次运行划定分母，回答模型原本应处理多少条样本。

Establish how many samples this run was expected to process.

**展示格式与交互表现 / Display and behavior**

显示整数，包括成功、失败和未处理的样本。切换来源或划分会改变范围；用类别、置信度下钻不会改写顶部总数。

Show an integer including successes, failures and unprocessed samples. Changing source or split can change scope; drilling into a class or confidence band does not change the headline.

**数据来源与计算口径 / Source and calculation**

RunInput.sample_id (string) 是运行冻结的输入标识。与当前版本、子集和划分中未删除成员求交集，按 sample_id 去重计数；无输入显示 0。

RunInput.sample_id (string) identifies a frozen input. Intersect it with live members of the selected version, subset and split, then count distinct sample IDs. No inputs gives 0.

**关联需求 / Related requirements**

- RUN-COUNT-02 · 推理成功 / Successful inference [口径联动 / Related behavior]：成功只覆盖总输入中的一部分；不能用它代替运行范围。 / Success covers only part of the frozen scope and cannot replace it.

### RUN-COUNT-02 · 推理成功 / Successful inference

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分已完成推理与仍未处理或失败的输入；正确返回空结果也是成功。

Distinguish completed inference from pending or failed work. A valid empty prediction is a success.

**展示格式与交互表现 / Display and behavior**

显示整数。36 条输入中若 29 条有预测、3 条正常为空、4 条失败，此处显示 32。不要把空结果再加到 32 上。

Show an integer. For 29 nonempty predictions, 3 valid empty predictions and 4 failures out of 36 inputs, show 32. Do not add the three empty results again.

**数据来源与计算口径 / Source and calculation**

RunResult.state (enum) 记录每个输入的最终结果。统计当前范围内 state 为 valid 或 empty 的去重 sample_id；failed、invalid 和 pending 均排除。选择另一运行后重新取其结果。

RunResult.state (enum) identifies the input outcome. Count distinct in-scope sample IDs in valid or empty, excluding failed, invalid and pending. Read the selected run again when switching runs.

**关联需求 / Related requirements**

- RUN-COUNT-03 · 正常空结果 / Valid empty results [口径联动 / Related behavior]：正常空结果是成功的子集，而非第三种互斥成功状态。 / Valid empty results form a subset of successes, not a separate additive total.

### RUN-COUNT-03 · 正常空结果 / Valid empty results

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

记录模型成功读取输入并明确返回没有目标的样本，避免把没有目标误报为故障。

Count successful responses reporting no target, so absence of detections is not mistaken for a failure.

**展示格式与交互表现 / Display and behavior**

即使没有实例也显示样本数。正常空结果属于成功；零条显示 0，不留空。

Show a sample count even though those samples have no instances. Include them in successes and display 0 for none.

**数据来源与计算口径 / Source and calculation**

RunResult.state = empty 表示有效空响应。计数为当前范围内最终状态恰为 empty 的不同 sample_id 数；没有结果记录的样本是 pending，不算空。

RunResult.state = empty means a valid empty response. Count distinct in-scope sample IDs whose final state is empty. A missing result is pending, never empty.

**关联需求 / Related requirements**

- RUN-COUNT-04 · 推理失败 / Failed inference [口径联动 / Related behavior]：无目标无需重试；请求或结果校验失败应出现在失败计数。 / A no-target response needs no retry; request and validation failures belong in the failure count.

### RUN-COUNT-04 · 推理失败 / Failed inference

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指出没有获得可用结果的输入，供操作者决定是否检查文件或重试推理。

Identify inputs with unusable outcomes so operators can inspect the file or retry inference.

**展示格式与交互表现 / Display and behavior**

显示样本数而非出错次数。同一条样本的一次请求失败和一次格式错误，不能累计成两条失败数据。

Show sample count, not number of errors. A request failure and a validation error on the same sample cannot count as two failed inputs.

**数据来源与计算口径 / Source and calculation**

按每个 RunResult.sample_id (string) 取所选运行的有效结果，最终状态为 failed 或 invalid 计 1；正常空和未运行计 0。重试结果生效后刷新。

For each RunResult.sample_id (string), use the effective outcome in the selected run. Count failed or invalid once; count empty and pending as zero. Refresh when a retry becomes effective.

**关联需求 / Related requirements**

- RUN-COUNT-01 · 范围样本总数 / Samples in scope [上游数据 / Data source]：只按本次冻结范围计失败，不能累计其他运行的报错。 / Failures are counted only in this frozen input scope, never across runs.

### RUN-COUNT-05 · 有标注样本 / Annotated samples

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

统计至少产出一项有效标注的样本，而不是框、片段或分类答案的数量。

Count samples with at least one valid annotation rather than boxes, segments or answers.

**展示格式与交互表现 / Display and behavior**

一张图有十个框仍显示一条有标注样本。纯展示；选择另一修订层后重新统计。

Ten boxes in one image contribute one annotated sample. This is read-only; recalculate on a change of revision layer.

**数据来源与计算口径 / Source and calculation**

AnnotationFact.sample_id (string) 关联标注与样本。对当前范围与所选来源的有效标注明细执行 COUNT(DISTINCT sample_id)，空结果没有明细。

AnnotationFact.sample_id (string) links an annotation to its sample. Count distinct sample_id over valid annotation facts in scope and source. Empty results have no facts.

**关联需求 / Related requirements**

- RUN-COUNT-06 · 标注实例总数 / Annotation instances [口径联动 / Related behavior]：同一组标注明细按样本去重得本项，按明细条数得到实例数。 / The same facts produce this distinct-sample count and the undeduplicated instance count.

### RUN-COUNT-06 · 标注实例总数 / Annotation instances

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

衡量该来源实际产出的有效标注量，用于区分样本数量和单样本标注密度。

Measure effective annotation volume so sample count is not confused with annotation density.

**展示格式与交互表现 / Display and behavior**

计量单位是实例：同一条录音的两个有效转写片段计 2。追加类别筛选只改变命中明细，不改顶部总量。

Count instances: two valid transcript segments in one recording count as two. Class filtering changes matched details, not the headline total.

**数据来源与计算口径 / Source and calculation**

AnnotationFact.instance_id (string) 是样本和修订层内的实例标识。累计所选层、当前输入范围下有效标注明细的行数；失败记录、空结果和对象关系边均不构成实例。

AnnotationFact.instance_id (string) identifies an instance within its sample and revision layer. Count valid annotation facts in scope; failures, empty results and relationship edges contribute no instances.

**关联需求 / Related requirements**

- RUN-COUNT-05 · 有标注样本 / Annotated samples [口径联动 / Related behavior]：比较有标注样本数，可识别一条样本有多个框或片段的情形。 / Compare with annotated samples to recognize several boxes or segments per sample.

### IMP-SRC-01 · 从本地选择导入来源 / Use local files as the import source

入口动作 / Entry action

**功能说明 / Purpose**

从使用者能访问的本地文件准备一次导入，可提交记录文件或有配对关系的媒体目录。

Prepare an import from files available to the user, including record files and directories of paired media.

**入口状态与点击交互 / Availability and activation**

第一步点击本地来源后显示文件、文件夹和格式选择。选择来源本身不写入草稿；已有读取或映射工作时，按向导的更换来源确认处理，不能把旧预览作为新来源的校验结果。

Selecting Local in step one exposes file, folder and format controls. Choosing a source writes no draft rows. If a read or mapping already exists, use the source-change confirmation and never treat the old preview as validation of the new source.

**关联需求 / Related requirements**

- IMP-FILE-01 · 选择本地文件 / Choose local files [触发目标 / Opens]：选好本地来源后，文件选择器才会读取本批待导入文件。 / The file picker supplies the local batch after the source is chosen.

### IMP-SRC-02 · 从仓库或数据库选择来源 / Use a repository or warehouse source

入口动作 / Entry action

**功能说明 / Purpose**

从固定的仓库版本读取数据；开通数据库导入时，也允许从已授权的数据仓库选择记录。

Read data from a pinned repository revision, or choose records from an authorized warehouse when SQL import is available.

**入口状态与点击交互 / Availability and activation**

选择后展示在线来源列表。公开数据集仓库不要求私有凭据，受限仓库使用已授权连接；实际读取前仍须选仓库与版本或数据库查询范围。切换该入口不立即发起导入。

Open the online source list. Public dataset repositories require no private credential; restricted repositories use a granted connection. Choose a repository and revision or a database query scope before reading. Activating the entry does not submit an import.

**关联需求 / Related requirements**

- INT-NAV-01 · 查看数据源连接 / Open data source connections [上游数据 / Data source]：需要凭据的在线来源从空间已登记的数据源连接中选择。 / Private online sources use connections registered in the workspace’s data-source inventory.

### IMP-SRC-03 · 从客户对象存储选择来源 / Use customer object storage as the source

入口动作 / Entry action

**功能说明 / Purpose**

从已经获准访问的桶或容器选择对象，保留指向原件的引用，不要求把大文件先下载到使用者电脑。

Select objects in an authorized bucket or container while preserving references to originals, without first downloading large files to the user’s computer.

**入口状态与点击交互 / Availability and activation**

点击后进入连接与对象范围选择，只提供启用、已核对且有可读位置的来源。用户尚未选择对象时不能用其他桶的旧回执继续。切换至此不会改变桶的访问权限。

Open connection and object-scope selection. Offer only enabled, verified sources with a readable location. Do not accept an old receipt from another bucket before objects are selected. Entering this mode changes no storage grants.

**关联需求 / Related requirements**

- INT-SRC-01 · 数据源类型 / Data source type [上游数据 / Data source]：对象存储来源使用连接清单中的对象存储类型及其授权范围。 / Object imports consume registered object-storage connections and their granted scopes.

### IMP-FILE-01 · 选择本地文件 / Choose local files

入口动作 / Entry action

**功能说明 / Purpose**

一次选择一组散文件，用于读取记录或在后续组织步骤中配对。

Select a group of individual files for record parsing or pairing in the organization step.

**入口状态与点击交互 / Availability and activation**

点击打开支持多选的系统文件选择器。确认后以本次选择替换待读清单，显示读取结果或具体失败文件；单批超过 20 GB 时要求拆分或改用对象存储。取消选择不提交任务。

Open a multi-file system picker. Confirming replaces the pending file selection and yields a read receipt or a specific failing filename. Above 20 GB per batch, request a smaller batch or object storage. Cancelling submits nothing.

**关联需求 / Related requirements**

- IMP-FMT-02 · 切换解析格式 / Change detected format [口径联动 / Related behavior]：读取结果若误识别行业格式，可复用这批文件重新解析。 / A misidentified format can be corrected by reparsing the same selected files.

### IMP-FILE-02 · 选择完整目录 / Choose a directory tree

入口动作 / Entry action

**功能说明 / Purpose**

保留子目录关系，使图像与掩码、目录名与类别等结构在解析时仍可识别。

Preserve relative directory structure so image-mask pairs and folder-derived classes remain recognizable.

**入口状态与点击交互 / Availability and activation**

在本地来源中点击选择文件夹，读取所选目录下的文件及相对路径。预检后查看成条数与字段；路径同末端文件名但所属目录不同的资源不能直接按文件名合并。不会将本机绝对路径用作共享资源地址。

Choose a folder from the local source and retain descendant files and relative paths. Review resulting sample counts and fields after preflight. Do not merge identically named files from different directories by filename alone or use an absolute local path as a shareable resource URI.

**关联需求 / Related requirements**

- IMP-FMT-01 · 数据集格式（可选） / Dataset format (optional) [口径联动 / Related behavior]：识别掩码配对或按目录抽取类别时都要读取相对路径。 / Both mask pairing and folder classification depend on relative paths.

### IMP-FMT-01 · 数据集格式（可选） / Dataset format (optional)

表单配置 / Form field

**配置项说明 / Configuration**

文件夹可能是分类目录，也可能是图像与掩码配对；允许上传前指定行业格式，以消除这种歧义。

A folder may encode classes or contain image/mask pairs. Allow an explicit dataset format before upload to disambiguate.

**输入校验与联动规则 / Validation and dependencies**

本地文件与对象存储默认自动识别；仓库来源读取仓库元信息，不显示此选项。单选项按五组组织，只列当前阶段开放的格式。选择掩码提示同名配对，选择目录分类提示目录名用作标签；普通表格和原始媒体继续自动读取。

Default local and object-store sources to auto-detection. Repository metadata supplies the format for repository imports, so omit the selector there. Group available standards into five families and expose only enabled formats. Masks require matching stems; class folders contribute labels. Read ordinary tables and raw media automatically.

**写入字段定义 / Stored field**

ImportDraft.format (enum)：auto 或选定的标准格式键，如 coco、tree、mask。保存的是解析约定，不改变源文件扩展名或媒体类型。

ImportDraft.format (enum) is auto or a selected standard key such as coco, tree or mask. It changes parser selection, not source extensions or media types.

**关联需求 / Related requirements**

- IMP-FMT-02 · 切换解析格式 / Change detected format [口径联动 / Related behavior]：读取后沿用同一组选项纠正解析；修改必须使条数与字段预览一起更新。 / Reuse the same format choices after reading; correcting a format changes both counts and fields.

### IMP-FMT-02 · 切换解析格式 / Change detected format

表单配置 / Form field

**配置项说明 / Configuration**

当自动识别结果不符合文件组织方式时，不必重新选择文件即可纠偏。

Correct a misidentified package without selecting the files again.

**输入校验与联动规则 / Validation and dependencies**

回执显示格式、条数和已知标注数。只在可重读的来源显示纠偏控件。用同一批 images/ 与 masks/ 文件从掩码切换到目录分类时，应把配对样本改为各目录的分类成员，并更新预览；无效格式提示缺少的结构，不沿用旧的成功回执。

Show detected format, record count and annotation count when known. Offer correction only for rereadable sources. Switching paired images/masks to class folders rebuilds folder-labeled members and field previews. On an incompatible format show the missing structure rather than stale success.

**写入字段定义 / Stored field**

ImportDraft.format (enum) 保存修改后的格式；解析预览的 records (array) 是重新组织后的样本，problems (array) 按源文件记录失败原因。纠偏不会提交导入，也不会修改既有数据集成员。

ImportDraft.format (enum) stores the corrected parser. Preview records (array) are rebuilt members and problems (array) report source-level errors. Correction neither submits an import nor modifies existing membership.

**关联需求 / Related requirements**

- IMP-FMT-01 · 数据集格式（可选） / Dataset format (optional) [上游数据 / Data source]：上传前与识别后必须使用同一套可用格式，避免出现无法重选的值。 / Pre-upload and correction selectors share the available standard formats.

### MIN-CFG-03 · 难例任务名称 / Hard-case task name

表单配置 / Form field

**配置项说明 / Configuration**

为本次检查起可读名称，以便把同一数据版本上的多次难例挖掘区分开。

Name a mining run so reviewers can distinguish several investigations on the same version.

**输入校验与联动规则 / Validation and dependencies**

进入第一步时提供与当前子集推荐方案对应的名称，可直接修改。切换任务类型保留名称；修改配置需重新检查，不能沿用旧试跑回执。

Prefill the name from the subset’s recommended configuration and allow editing in step one. Keep the name on task-type change. Editing configuration invalidates prior checks and trial receipts.

**写入字段定义 / Stored field**

MiningTask.name（字符串）存入任务记录，正式提交另分配稳定任务标识。同名任务不能共用结果或因改名而覆盖上次运行的派生分数。

MiningTask.name is a display string on the run; submission assigns a separate stable task ID. Identically named tasks must not share results or overwrite another run’s derived scores.

**关联需求 / Related requirements**

- MIN-FIND-01 · 搜索难例任务名称 / Search mining task names [口径联动 / Related behavior]：提交后，任务列表通过保存的名称筛选历史运行。 / After submission the task list searches the stored display name.

### MIN-CFG-04 · 选择难例任务类型 / Choose the mining task type

表单配置 / Form field

**配置项说明 / Configuration**

明确要查找的是转写错误、检测错误、生成回答偏差或其他业务错误，再配置与其兼容的比较方法。

Specify whether the investigation concerns transcription, detection, generated responses or another supported error family before choosing comparison rules.

**输入校验与联动规则 / Validation and dependencies**

默认采用当前子集推荐任务。切换类型保留名称、数据范围和已冻结的选中样本；重新选择兼容主输入，重置原预测与评价参数。没有兼容字段时不保留上一类型的输入。

Default to the subset recommendation. Changing type preserves name, scope and captured selected samples; reset prediction and evaluation options and choose a compatible primary input. Never retain an incompatible prior input.

**写入字段定义 / Stored field**

MiningTask.type（枚举）决定可用输入类型、预测任务类别和评价方式。任务快照应同时保存最终类型和选定字段名，避免以后更改子集配置影响历史解释。

MiningTask.type is the enum governing compatible input kinds, prediction tasks and evaluation modes. Capture the selected type and field names in the run so later subset changes cannot alter its interpretation.

**关联需求 / Related requirements**

- MIN-CFG-01 · 难例挖掘的主输入字段 / Primary mining input [口径联动 / Related behavior]：切换类型时重新过滤主输入字段候选，避免把音频交给图像检测任务。 / Changing type filters input candidates again so an image task cannot receive audio.

### MIN-FIND-01 · 搜索难例任务名称 / Search mining task names

筛选与视图 / Filter or view

**功能说明 / Purpose**

通过任务名在当前数据集找回需要复核的那次挖掘。

Find the investigation that needs review by its saved task name in the current dataset.

**选项规则与联动交互 / Options and behavior**

初始无关键词。键入后立即与现有任务类型、状态条件取交集；清空文字保留这两个条件。搜索不启动新任务，也不重新计算难例。

Begin with no query. Intersect typed text with the current type and status conditions. Clearing text preserves both. Searching starts no task and recomputes no hard-case scores.

**查询过滤规则 / Query semantics**

在当前数据集的任务记录中对 MiningTask.name（字符串）作包含匹配，不检索样本内容、评价规则或模型输出。

Match a substring of MiningTask.name within the dataset’s existing task records. Exclude sample contents, evaluation rules and model outputs from the name search.

**关联需求 / Related requirements**

- MIN-CFG-03 · 难例任务名称 / Hard-case task name [上游数据 / Data source]：搜索使用任务创建时填写并随记录保存的名称。 / Search reads the name supplied at creation and stored with the run.

### CAN-POINT-01 · 在画布上定位一条样本 / Inspect a plotted sample

入口动作 / Entry action

**功能说明 / Purpose**

从聚类分布中的一个点找回实际样本，核对看似相邻的数据在内容上是否相似。

Trace one point in the cluster plot back to the actual sample and inspect whether neighboring points really contain similar material.

**入口状态与点击交互 / Availability and activation**

悬停或键盘聚焦时显示样本预览；平移模式下单击选中这一条，Shift 点选增删一个成员。Enter 或空格支持键盘选择，双击打开详情。点位通过样本标识引用当前版本，不通过屏幕坐标反查。

Hover or focus to preview. In pan mode click to select one sample, or Shift-click to toggle its membership. Enter and Space select from the keyboard; double-click opens details. Resolve the sample by its ID in the current version, never by reverse lookup of screen coordinates.

**关联需求 / Related requirements**

- BRW-ROW-01 · 通过样本编号打开详情 / Open a sample by number [口径联动 / Related behavior]：画布与浏览表从不同入口查看同一条样本，两个入口均应保留样本标识和版本。 / Canvas and table inspect the same record; both must retain its sample ID and version.

### CAN-BOX-01 · 矩形圈选画布样本 / Select samples inside a rectangle

筛选与视图 / Filter or view

**功能说明 / Purpose**

圈出一片聚集或孤立的样本，以便检查这批成员，再决定是否保存。

Inspect a cluster or a group of outliers by selecting the corresponding region before deciding whether to save the members.

**选项规则与联动交互 / Options and behavior**

有投影点时可以从平移切到框选。按下并拖动形成矩形，松开时用框内可见点替换临时选区。缩放和平移后仍按屏幕可见位置判断；筛选隐藏的点不能被选入。

Switch from pan to rectangle selection when a projection exists. Drag a rectangle and release to replace the temporary selection with visible points inside it. Test displayed positions after zoom and pan; exclude filtered-out points.

**查询过滤规则 / Query semantics**

边界包含矩形四边，先将投影坐标乘缩放系数并加平移量，再比较横纵坐标。输出是样本标识集合，不自动写入保存视图或难例库。

Include all four rectangle edges. Scale and translate projected coordinates before the containment test. The result is a set of sample IDs; selection alone does not persist a view or add hard cases.

**关联需求 / Related requirements**

- CAN-POINT-01 · 在画布上定位一条样本 / Inspect a plotted sample [口径联动 / Related behavior]：圈选后可逐点核对选区成员，防止仅凭散点位置判断样本。 / Inspect individual selected points before drawing conclusions from their positions.

### CAN-PAN-01 · 平移画布视野 / Pan the canvas

筛选与视图 / Filter or view

**功能说明 / Purpose**

在放大的投影图内移动可视区域，继续检查屏幕边缘之外的点。

Move the visible window over a magnified projection to inspect points beyond its current edges.

**选项规则与联动交互 / Options and behavior**

平移是初始模式。按住画布拖动更新横纵偏移，释放后停在当前位置；点击而没有拖动则按样本选择处理。不申请新的向量或重算聚类。

Start in pan mode. Drag to change the horizontal and vertical offsets; releasing preserves the new position. A click without dragging selects a point. Panning requests no new embeddings and does not recompute clusters.

**关联需求 / Related requirements**

- CAN-BOX-01 · 矩形圈选画布样本 / Select samples inside a rectangle [口径联动 / Related behavior]：同一拖动手势在框选模式下改为选择成员，不再移动画布。 / In rectangle mode the same drag selects members rather than moving the viewport.

### CAN-FIND-01 · 搜索画布内的样本 / Search plotted samples

筛选与视图 / Filter or view

**功能说明 / Purpose**

在已有投影中寻找特定编号或包含某段分析文本的样本。

Locate a particular sample identifier or analysis-field text within an existing projection.

**选项规则与联动交互 / Options and behavior**

输入立即更新显示的点、样本预览列表并清除临时点选。关键词与字段值筛选同时生效；没有匹配点时提示清空筛选，不启动新的投影任务。

Typing updates points and their sample list immediately and clears the temporary point selection. Intersect text with the active field-value filter. Offer to clear filters when nothing matches without starting another projection.

**查询过滤规则 / Query semantics**

对有有效投影的样本，将样本标识与本次向量输入字段的可读内容作不区分大小写的包含匹配。不得返回没有投影坐标的成员。

Match a case-insensitive substring against the sample ID and readable values of the embedding input fields. Never include members lacking usable projected coordinates.

**关联需求 / Related requirements**

- CAN-POINT-01 · 在画布上定位一条样本 / Inspect a plotted sample [触发目标 / Opens]：命中点仍可悬停查看实际样本并打开详情。 / A matching point retains its hover preview and detail action.

### MIN-CFG-01 · 难例挖掘的主输入字段 / Primary mining input

表单配置 / Form field

**配置项说明 / Configuration**

指定模型预测究竟对应哪一列原始输入。例如双摄像头数据中的前视图与侧视图不能互换。

Identify which original column the prediction concerns. Front and side camera images in the same sample are not interchangeable.

**输入校验与联动规则 / Validation and dependencies**

第一步只列当前子集中与任务匹配的字段：转写选音频，实例分割选图像，目标检测可选图像或视频。字段不匹配时阻止下一步并提示“当前输入字段与任务类型不匹配”。改变输入后要重新检查预测来源。

Step one lists compatible subset fields: audio for transcription, images for instance segmentation, images or video for detection. Block Next on a mismatch and explain that the input is incompatible with the task. Recheck prediction sources after changing input.

**写入字段定义 / Stored field**

MiningTask.input (string，必填) 是选中的字段名，不是样本内容；提交时与当前版本、子集及任务类型一起冻结。后续读取预测要核对预测记录引用的输入字段。

MiningTask.input (required string) is the selected field name, not the sample value. Freeze it with version, subset and task type at submission. Match later predictions against the source input field.

**关联需求 / Related requirements**

- MIN-CFG-02 · 挖掘数据范围 / Mining input scope [口径联动 / Related behavior]：挖掘任务从冻结的样本范围读取此列；两者共同决定可评价输入。 / The frozen sample scope and chosen column together determine evaluable inputs.

### MIN-CFG-02 · 挖掘数据范围 / Mining input scope

表单配置 / Form field

**配置项说明 / Configuration**

区分检查整个划分、仅检查筛选结果、或只检查从浏览页勾选的名单。

Distinguish mining a whole split from mining filtered results or an explicit browser selection.

**输入校验与联动规则 / Validation and dependencies**

当前范围读取所选版本、子集和划分；当前筛选结果只取命中行。只有携带选择快照时才提供“当前选择”。如果切换版本、子集或划分后与快照不符，选择范围为空；没有可执行数据时不能进入下一步。

Current scope uses the selected version, subset and split; filtered results use matching rows only. Offer Current Selection only with a selection snapshot. If its version, subset or split no longer agrees, the selection is empty. Do not advance without input.

**写入字段定义 / Stored field**

MiningTask.inputSnapshot.ids (string[]) 是正式提交时的样本标识清单；scopeRef 固定版本、子集和划分标识。运行中不因浏览页重新勾选而扩增成员。

MiningTask.inputSnapshot.ids (string[]) freezes the member identifiers at submission. scopeRef records version, subset and split. Later browser selections cannot expand a running task.

**关联需求 / Related requirements**

- MIN-CFG-01 · 难例挖掘的主输入字段 / Primary mining input [口径联动 / Related behavior]：有范围但缺少可读主输入的样本不能被默认为有效预测。 / In-scope samples without a readable primary input cannot be assumed to have valid predictions.

## 本体管理（33）

### SHL-NAV-02 · 打开空间本体库 / Open the workspace ontology library

入口动作 / Entry action

**功能说明 / Purpose**

查找可在多个子集复用的标注体系，并进入其版本管理。

Find annotation definitions reusable across subsets and inspect their version histories.

**入口状态与点击交互 / Availability and activation**

从主导航进入本体列表时清除上次从数据集带入的单本体定位和返回目标。先展示库，由用户选择现有本体或有权时新建。

Opening Ontology from workspace navigation clears a prior dataset-specific focus and return target. Show the library first; let the user select an ontology or create one if authorized.

**关联需求 / Related requirements**

- ONT-NEW-01 · 新建本体 / New ontology [触发目标 / Opens]：本体库提供创建新体系的入口，新建不会自动将其绑定给当前数据集。 / The library offers creation without implicitly binding the result to the current dataset.

### ONT-FIND-01 · 搜索本体库 / Search the ontology library

筛选与视图 / Filter or view

**功能说明 / Purpose**

在已有标注体系中找到与当前业务场景有关的定义，避免重复新建。

Find definitions relevant to the current annotation project before creating a duplicate ontology.

**选项规则与联动交互 / Options and behavior**

搜索默认空白；输入后立即与模态单选条件取交集。无结果时显示调整名称或数据类型的提示并提供清除筛选。

Start with an empty query and intersect typed text immediately with the selected modality. On no matches offer to clear filters and explain that either name or modality can be adjusted.

**查询过滤规则 / Query semantics**

将 Ontology.name（名称）、description（选填说明）及 modality 对应的可读类型名作不区分大小写的包含匹配。标签名称、属性值不在这次检索范围。

Match a case-insensitive substring against Ontology.name, optional description and the readable modality name. This library search does not inspect individual label names or attribute values.

**关联需求 / Related requirements**

- ONT-NEW-02 · 本体名称 / Ontology name [上游数据 / Data source]：库内名称来自创建时保存的本体名称，重名校验并不取代此搜索。 / Library results use the saved ontology name; uniqueness validation does not replace discovery.

### ONT-FIND-02 · 按标注数据类型查看本体 / Filter ontologies by modality

筛选与视图 / Filter or view

**功能说明 / Purpose**

从共享本体库挑出适用于图像、文本或其他特定数据类型的标注体系。

Narrow the shared library to image, text or another annotation modality.

**选项规则与联动交互 / Options and behavior**

默认全部，允许选择一个类型。保留现有搜索文字；切回全部仅解除类型限制，不取消关键词。该筛选不会修改本体的可用状态。

Default to all modalities and allow one selection. Preserve the current query. Returning to All clears only the modality restriction and does not change any ontology’s availability.

**查询过滤规则 / Query semantics**

Ontology.modality 是创建时固定的枚举标识，按精确相等匹配；表格或 JSON 与文本使用不同标识，即使字段都包含文字也不能混算。

Ontology.modality is the immutable modality enum assigned at creation. Match by exact equality. Tabular or JSON uses a different identifier from text even when both contain strings.

**关联需求 / Related requirements**

- ONT-NEW-03 · 新本体的数据类型 / Modality of a new ontology [上游数据 / Data source]：可被本筛选找到的类型就是该本体创建时确定的类型。 / The creation form sets the modality that this filter matches.

### ONT-NEW-03 · 新本体的数据类型 / Modality of a new ontology

表单配置 / Form field

**配置项说明 / Configuration**

在配置对象或分类题之前，先确定这套标注定义适用的媒体类型。

Establish the applicable media type before configuring annotation objects or classification questions.

**输入校验与联动规则 / Validation and dependencies**

来自任务配置时预选该任务的模态，直接新建默认文本。必须从提供的类型单选；创建后固定。一个本体仍可用于同模态下多个兼容任务。

Prefill the calling task’s modality when available, otherwise default to text. Require a listed value and lock it after creation. An ontology can still serve several compatible tasks within its modality.

**写入字段定义 / Stored field**

Ontology.modality（必填枚举）属于本体本身，各个草稿和已发布版本继承它。切换版本不能改变适用媒体类型。

Ontology.modality is a required enum on the ontology itself, inherited by draft and published versions. Switching versions cannot change its media type.

**关联需求 / Related requirements**

- ONT-FIND-02 · 按标注数据类型查看本体 / Filter ontologies by modality [口径联动 / Related behavior]：库按这个字段筛选，因此创建后会出现在相应数据类型下。 / The library uses the stored modality to place the new ontology under the correct filter.

### ONT-NEW-04 · 本体使用说明 / Ontology usage notes

表单配置 / Form field

**配置项说明 / Configuration**

说明标注体系的适用边界，例如哪一类工单应使用这套意图分类。

Document when to use the ontology, such as which support tickets should use an intent taxonomy.

**输入校验与联动规则 / Validation and dependencies**

选填多行文本，最多 2,000 字符，初始空白。不要求已有标签或分类题才能填写；取消新建不保留说明。

Start with an optional multiline input limited to 2,000 characters. No labels or questions are required before writing it. Cancelling creation discards the notes.

**写入字段定义 / Stored field**

Ontology.description（文本）存放本体层面的使用说明，不作为某个版本的发布说明。未填写时库仍按名称可检索。

Ontology.description is ontology-level usage guidance rather than a version release note. An ontology with no notes remains searchable by name.

**关联需求 / Related requirements**

- ONT-FIND-01 · 搜索本体库 / Search the ontology library [口径联动 / Related behavior]：管理员可以在库中用说明中的关键词找到该本体。 / Words in the notes make the ontology discoverable through library search.

### ONT-NEW-05 · 本体管理范围 / Ontology management scope

表单配置 / Form field

**配置项说明 / Configuration**

决定谁可维护本体定义和后续版本，而不是决定样本的读取权限。

Determine who may maintain ontology definitions and versions independently of access to sample data.

**输入校验与联动规则 / Validation and dependencies**

展开管理设置，默认为指定用户并包含负责人。选租户内所有用户时收起逐人选择；切回指定用户后可调整名单，负责人不能从此处移除。

Expand management settings. Default to named users including the owner. Tenant-wide management hides individual selection; switching back allows changes to the list, with the owner retained.

**写入字段定义 / Stored field**

Ontology.management（枚举）记录指定用户或租户内所有用户；managers（成员标识数组）仅在指定范围时决定额外管理者，不能跨租户授予权限。

Ontology.management selects named users or all tenant users. The managers array identifies additional members for named scope only; it must never grant cross-tenant access.

**关联需求 / Related requirements**

- ONT-NEW-02 · 本体名称 / Ontology name [口径联动 / Related behavior]：管理策略随所命名的新本体一起保存，只影响这一个体系。 / Store the policy on the named ontology, not every schema in the workspace.

### ONT-NEW-01 · 新建本体 / New ontology

入口动作 / Entry action

**功能说明 / Purpose**

为一类数据建立可复用的标注定义，以后可以在多个兼容任务中选择同一个本体版本。

Create reusable annotation definitions for a modality so compatible tasks can select the same ontology version.

**入口状态与点击交互 / Availability and activation**

在本体列表右上角打开创建表单。直接进入时默认文本；从任务绑定入口进入时带入该任务的数据类型。取消返回列表；仅打开不创建记录。

Open the creation form from the ontology list. Default to text when opened directly, or inherit the task modality when arriving from binding. Cancel returns to the list; opening alone creates no record.

**关联需求 / Related requirements**

- ONT-NEW-02 · 本体名称 / Ontology name [触发目标 / Opens]：创建表单首先需要一个能与现有本体区分的名称。 / The creation form first requires a name distinct from existing ontologies.

### ONT-NEW-02 · 本体名称 / Ontology name

表单配置 / Form field

**配置项说明 / Configuration**

为将被团队复用的标注体系命名，避免绑定任务时把两套不同规范误认为同一套。

Name a reusable label system so task owners can distinguish competing standards.

**输入校验与联动规则 / Validation and dependencies**

单行必填，最多 64 字符。点击“创建并配置”时去除首尾空格；结果为空或与已有名称相同则提示“请填写不重复的本体名称”，保留输入。通过后进入首个草稿版本继续配置。

Require a single line of up to 64 characters. Trim surrounding whitespace on Create and configure. Keep the form open with a unique-name error when empty or duplicated. On success continue in the initial draft.

**写入字段定义 / Stored field**

Ontology.name (string，1–64 字符) 保存去除首尾空格后的名称，在本体库内唯一。内部引用使用独立标识；名称不代替本体版本号。

Ontology.name (string, 1–64 characters) stores the trimmed name, unique within the ontology library. References use a separate identifier; the name is not a version number.

**关联需求 / Related requirements**

- ONT-NEW-01 · 新建本体 / New ontology [上游数据 / Data source]：由新建入口打开的草稿表单收集名称，取消不会占用名称。 / The new ontology form collects the name; canceling does not reserve it.

### ONT-LIB-01 · 按身份打开标注本体 / Open an ontology by identity

入口动作 / Entry action

**功能说明 / Purpose**

区分名称相似但定义或维护团队不同的本体，并从列表定位其版本。

Distinguish similarly named ontologies maintained by different teams and locate the definitions for one identity.

**入口状态与点击交互 / Availability and activation**

展示本体名称、稳定标识和说明；点击按本体标识进入详情。名称翻译或说明更改不应改变历史任务的引用。

Show the name, stable identifier and notes. Open the detail view by identifier so renaming or translating descriptions cannot redirect historical references.

**关联需求 / Related requirements**

- ONT-LIB-04 · 本体发布版本与工作草稿 / Published ontology and working draft [触发目标 / Opens]：进入详情后应能区分同一本体的草稿和发布版本。 / Details must distinguish draft and published versions of the selected ontology.

### ONT-LIB-02 · 本体适用的数据类型 / Ontology modality

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在选用标注定义前辨别它服务于图像、文本、视频还是其他数据类型。

Identify whether the definitions apply to images, text, video or another data type before choosing them.

**展示格式与交互表现 / Display and behavior**

显示本体建立时选定的类型，列头和列表随界面语言本地化；类型不会随正在查看的数据集改变。

Display the registered type in the interface language. Viewing another dataset does not change an ontology’s modality.

**数据来源与计算口径 / Source and calculation**

从本体的 modality 枚举读取，不按名称推测，也不按引用它的样本数最多的模态重标。

Read the ontology’s modality enumeration. Do not infer it from a name or from the most frequent sample type among its consumers.

**关联需求 / Related requirements**

- ONT-NEW-03 · 新本体的数据类型 / Modality of a new ontology [上游数据 / Data source]：创建时选择的固定类型决定此列的内容。 / The fixed type selected at creation supplies this column.

### ONT-LIB-03 · 本体标注内容统计 / Ontology feature counts

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

不进入编辑器也能判断一套定义主要包含分类问题、标注对象还是对象关系。

See whether a definition set contains classification questions, objects or relationships without opening its editor.

**展示格式与交互表现 / Display and behavior**

按类型分别显示非零项；没有有效定义时显示待配置。问题的多个答案选项不应增加分类问题数。

Show nonzero counts by feature kind. A version with no active definitions is empty. Multiple answer options still belong to one question.

**数据来源与计算口径 / Source and calculation**

以列表代表的最新版本为准，排除已归档定义；分别按顶层定义的 kind 计数，不累加对象属性或嵌套问题的选项。

Count active top-level features by kind in the latest represented version. Exclude archived definitions and do not add object attributes or nested answer options.

**关联需求 / Related requirements**

- ONT-LIB-04 · 本体发布版本与工作草稿 / Published ontology and working draft [上游数据 / Data source]：版本变更可能改变定义数量，统计必须对应明确的版本。 / Definition counts may differ between versions and need an explicit version context.

### ONT-LIB-04 · 本体发布版本与工作草稿 / Published ontology and working draft

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

分清任务可引用的稳定定义和仍在编辑的内容，避免把草稿版本交给新任务。

Distinguish stable definitions available to jobs from work in progress so new jobs do not reference a draft.

**展示格式与交互表现 / Display and behavior**

分别显示最新发布号和存在时的草稿号；仅有草稿时明确标示尚未发布，旧发布版本不因创建草稿而消失。

Display the latest release and any draft separately. Mark an ontology with only a draft as unpublished; opening a draft preserves the prior release.

**数据来源与计算口径 / Source and calculation**

按同一本体的版本状态分别取最新发布记录和活动草稿。版本标识独立于显示号，历史任务始终保留原版本引用。

Within the ontology, select the most recent release and the active draft by status. Stable version identifiers are independent of display numbers; historical jobs retain their original references.

**关联需求 / Related requirements**

- ONT-LIB-05 · 引用本体的任务数 / Tasks referencing an ontology [口径联动 / Related behavior]：任务引用按实际版本标识核对，不依赖当前展示的最新号。 / Count references by actual version identifiers, independent of the latest visible label.

### ONT-LIB-05 · 引用本体的任务数 / Tasks referencing an ontology

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

识别已有任务依赖的定义集合，修改或归档前评估影响范围。

Identify definition sets used by existing jobs before considering changes or archival.

**展示格式与交互表现 / Display and behavior**

显示引用该本体任一版本的可见任务数；显示零表示范围内没有任务引用，不等于没有子集默认绑定。

Show visible tasks that reference any version. Zero means no job reference in scope and does not rule out a subset default.

**数据来源与计算口径 / Source and calculation**

按任务标识计数；任务引用的版本集合与本体版本集合有交集即计一。一个任务引用同一本体多个版本，也只计一次。

Count distinct jobs whose referenced version set intersects the ontology’s versions. Multiple matching versions on one job still contribute one.

**关联需求 / Related requirements**

- ONT-LIB-06 · 查看与配置本体 / Inspect or configure an ontology [触发目标 / Opens]：查看与配置入口可继续核对具体任务和对应版本。 / Open details to inspect which tasks and versions account for the count.

### ONT-LIB-06 · 查看与配置本体 / Inspect or configure an ontology

入口动作 / Entry action

**功能说明 / Purpose**

查看该本体的对象、分类与引用信息，有管理权限时进入草稿维护。

Inspect objects, classification questions and references, with draft maintenance available to managers.

**入口状态与点击交互 / Availability and activation**

按行内本体标识打开详情。发布版本只读，管理者可基于它打开草稿；只有草稿可编辑，进入页面不会改变发布定义。

Open the ontology identified by the row. Published versions are read-only. Managers may open a draft; entering the page never changes released definitions.

**关联需求 / Related requirements**

- ONT-LIB-04 · 本体发布版本与工作草稿 / Published ontology and working draft [口径联动 / Related behavior]：当前所选版本的状态决定能否直接编辑。 / Editing availability follows the state of the selected version.

### ONT-TERM-01 · 了解标注本体的复用边界 / Explain ontology reuse

入口动作 / Entry action

**功能说明 / Purpose**

解释本体是可复用的一组标注定义，帮助区分本体、数据集和一次任务的标注结果。

Explain an ontology as a reusable collection of annotation definitions, distinct from a dataset or the annotations produced by one run.

**入口状态与点击交互 / Availability and activation**

从列表标题旁打开说明。查看说明不选择本体、不改变版本，也不会将它绑定到当前子集。

Open the explanation beside the list heading. Reading it selects no ontology, changes no version and creates no subset binding.

**关联需求 / Related requirements**

- ONT-LIB-05 · 引用本体的任务数 / Tasks referencing an ontology [口径联动 / Related behavior]：同一本体可被多个任务复用，引用次数单独展示。 / Because jobs may reuse an ontology, task references have a separate count.

### ONT-QUESTION-01 · 命名分类或属性问题 / Name a classification or attribute question

表单配置 / Form field

**配置项说明 / Configuration**

用一个清楚的问题定义标注员要回答的内容，区分整条样本的问题与单个对象的属性。

State what the annotator must answer, distinguishing whole-sample questions from per-object attributes.

**输入校验与联动规则 / Validation and dependencies**

去除首尾空白后一至六十四个字符。同级特征、同对象属性或同一选项下的追问按各自范围判重。

Require one to sixty-four trimmed characters. Check duplicates within the feature group, object attributes or follow-ups under the same option as appropriate.

**写入字段定义 / Stored field**

名称随稳定问题标识保存在本体版本；重命名不把历史答案重新分配到另一个问题。

Store the name with a stable question identifier in the ontology version. Renaming does not reassign historical answers.

**关联需求 / Related requirements**

- ONT-QUESTION-02 · 选择问题回答方式 / Choose a question’s answer mode [口径联动 / Related behavior]：问题名确定要问什么，回答方式决定如何记录答案。 / The name defines what is asked; answer mode determines how to record it.

### ONT-QUESTION-02 · 选择问题回答方式 / Choose a question’s answer mode

表单配置 / Form field

**配置项说明 / Configuration**

决定一个问题收集单个选项、多个选项还是自由文本，确保答案结构与任务要求相符。

Choose whether a question accepts one option, several options or free text so stored answers match the task.

**输入校验与联动规则 / Validation and dependencies**

单选和多选至少需要一个有效选项，自由文本不需要选项。改换方式重置当前选项配置，不改已发布版本。

Single and multiple choice require at least one valid option; free text needs none. Changing mode resets draft options without modifying a published version.

**写入字段定义 / Stored field**

按问题标识保存回答类型；选项题存选项引用，自由文本题存实际回答，不用文字值替代选项身份。

Persist mode by question identifier. Choice answers reference options; free text stores an answer string instead of an option identity.

**关联需求 / Related requirements**

- ONT-OPTION-01 · 编辑一个答案选项的名称 / Name a specific answer option [口径联动 / Related behavior]：只有选项型回答才需维护可选答案名称。 / Named options are required only for choice-based questions.

### ONT-QUESTION-03 · 要求回答当前问题 / Make a question required

表单配置 / Form field

**配置项说明 / Configuration**

决定提交标注前是否必须回答这道题，避免把缺答误记为“否”或空类别。

Decide whether submission requires an answer to this question, rather than interpreting absence as a negative or empty class.

**输入校验与联动规则 / Validation and dependencies**

只对实际展示的问题生效；条件追问的父选项未命中时不要求作答。已发布定义只能查看。

Enforce only when the question is presented. A follow-up whose parent option was not selected must not block submission. Published definitions are read-only.

**写入字段定义 / Stored field**

在问题定义上保存 required 布尔值；消费本体的任务按其固定版本校验答案完整性。

Persist the required flag on the definition. Tasks validate answer completeness against their pinned ontology version.

**关联需求 / Related requirements**

- ONT-FOLLOW-01 · 为所选答案添加条件追问 / Add a follow-up under an answer [口径联动 / Related behavior]：条件追问的实际触发状态决定必答规则是否适用。 / Whether a follow-up is triggered determines whether its required flag applies.

### ONT-QUESTION-04 · 允许搜索答案选项 / Allow searching answer options

表单配置 / Form field

**配置项说明 / Configuration**

当候选答案较多时，允许标注员按名称缩小列表，提高选中既定类别的效率。

Let annotators narrow long option lists by name to find a predefined answer.

**输入校验与联动规则 / Validation and dependencies**

仅对单选和多选问题提供；开启搜索不会创建自由文本答案，也不改变选项顺序或已选择的值。

Offer only for single- or multiple-choice questions. Search does not create free-text answers or alter selection and ordering.

**写入字段定义 / Stored field**

保存问题的 searchable 标志，搜索词仅用于本次挑选，不是标注内容。

Store the searchable flag on the question. Search text is transient and never becomes an annotation.

**关联需求 / Related requirements**

- ONT-OPTION-01 · 编辑一个答案选项的名称 / Name a specific answer option [上游数据 / Data source]：候选搜索使用当前问题已配置的选项名称。 / Search uses option names defined for this question.

### ONT-OPTION-01 · 编辑一个答案选项的名称 / Name a specific answer option

表单配置 / Form field

**配置项说明 / Configuration**

让每个答案有可辨认的业务标签，供标注、导出和分类结果对照。

Provide a recognizable business label for each answer for annotation, export and result comparison.

**输入校验与联动规则 / Validation and dependencies**

名称不能为空，最多六十四字符，去除首尾空白后在当前题内唯一。不能用顺序号代替稳定选项身份。

Require a nonblank label up to sixty-four characters, unique within the question after trimming. An ordinal is not an option identity.

**写入字段定义 / Stored field**

按问题与选项标识写入显示名称，保持该选项的条件追问及其引用关系。

Persist the label by question and option identifier, preserving follow-up branches and references to that choice.

**关联需求 / Related requirements**

- ONT-FOLLOW-01 · 为所选答案添加条件追问 / Add a follow-up under an answer [口径联动 / Related behavior]：后续问题挂在选项身份上，改名后仍属于同一答案。 / Follow-up questions stay attached to the same option after renaming.

### ONT-OPTION-02 · 在草稿中添加答案选项 / Add an answer option to the draft

入口动作 / Entry action

**功能说明 / Purpose**

扩充当前问题可选答案，给新出现的业务类别一个独立的标注值。

Add a distinct answer value for a newly recognized business category.

**入口状态与点击交互 / Availability and activation**

仅对可编辑的选项题开放；末尾添加独立标识、空名称和空追问列表。填写有效名称后才能保存题目。

Allow only on editable choice questions. Append a fresh identity with a blank label and no follow-ups, requiring a valid name before saving.

**关联需求 / Related requirements**

- ONT-OPTION-01 · 编辑一个答案选项的名称 / Name a specific answer option [触发目标 / Opens]：新增后需要给该选项填写唯一的可读名称。 / The new option needs a unique readable label.

### ONT-OPTION-03 · 上移一个答案选项 / Move an answer option up

入口动作 / Entry action

**功能说明 / Purpose**

把较常见的答案提前展示，无需为改变顺序重新创建选项。

Place a frequently used answer earlier without recreating the option.

**入口状态与点击交互 / Availability and activation**

与前一项交换位置；首项或只读版本不可执行。稳定标识、名称及条件追问随选项一起移动。

Swap with the preceding option. Disable at the top or on read-only versions. Keep the identity, name and follow-ups together.

**关联需求 / Related requirements**

- ONT-OPTION-04 · 下移一个答案选项 / Move an answer option down [口径联动 / Related behavior]：需要恢复相邻项的原次序时可反向下移。 / Moving the choice back down restores its former adjacent order.

### ONT-OPTION-04 · 下移一个答案选项 / Move an answer option down

入口动作 / Entry action

**功能说明 / Purpose**

把较少使用的答案放到后面，在不改变分类含义的情况下调整展示顺序。

Move a less frequent choice later without changing the meaning of the classification.

**入口状态与点击交互 / Availability and activation**

与后一项交换位置，末项禁用。不得因次序变化而重编号历史答案或把子问题转移到另一选项。

Swap with the following option and disable at the bottom. Reordering must not renumber historical responses or transfer children to another option.

**关联需求 / Related requirements**

- ONT-OPTION-03 · 上移一个答案选项 / Move an answer option up [口径联动 / Related behavior]：两个方向均应只改变题内展示次序。 / Both directions change only the order within the question.

### ONT-OPTION-05 · 从草稿移除指定答案 / Remove a specific draft option

入口动作 / Entry action

**功能说明 / Purpose**

删除不再适用的选项以及只在选择它时才生效的追问，避免下一版继续新增这些答案。

Remove an obsolete option and follow-ups that apply exclusively to it so the next version no longer solicits those answers.

**入口状态与点击交互 / Availability and activation**

按选项标识定位，仅修改当前编辑内容。若删空选项型问题，保存前需新增至少一个合法选项或改变回答方式。

Target the option by identifier in the current edit. If a choice question becomes empty, add a valid option or change mode before saving.

**关联需求 / Related requirements**

- ONT-QUESTION-02 · 选择问题回答方式 / Choose a question’s answer mode [口径联动 / Related behavior]：回答方式规定移除后是否仍须保留至少一个选项。 / Answer mode determines whether an option must remain after removal.

### ONT-FOLLOW-01 · 为所选答案添加条件追问 / Add a follow-up under an answer

入口动作 / Entry action

**功能说明 / Purpose**

只在标注员选中某一答案时进一步询问细节，让其他回答路径不承担多余必填项。

Ask for further detail only after a specific answer is chosen, without burdening unrelated response paths.

**入口状态与点击交互 / Availability and activation**

在该选项下创建一条独立子问题；其回答方式、必答状态和选项均独立配置，同级追问不得重名。

Create a child question under the option with independent mode, requirement and choices. Siblings under that option must have distinct names.

**关联需求 / Related requirements**

- ONT-QUESTION-01 · 命名分类或属性问题 / Name a classification or attribute question [触发目标 / Opens]：新追问必须填写可区分的业务问题名称。 / The new follow-up needs a distinguishing business question name.

### ONT-HINT-01 · 编写本体标注说明 / Write annotation guidance for a definition

表单配置 / Form field

**配置项说明 / Configuration**

解释对象、问题或关系的判定标准，特别说明边界例子与容易混淆的情况。

Explain decision criteria for an object, question or relation, including edge cases and commonly confused examples.

**输入校验与联动规则 / Validation and dependencies**

接受最长五百字符的说明，发布版只读；未填写不自动生成定义或推断标注规则。

Accept up to five hundred characters and keep published versions read-only. Missing guidance does not imply generated definitions or inferred rules.

**写入字段定义 / Stored field**

按特征标识保存说明文本到草稿，历史任务继续使用其绑定版本中的说明。

Persist guidance on the draft feature. Historical jobs keep the instructions in their pinned ontology version.

**关联需求 / Related requirements**

- ONT-SAVE-01 · 保存标注定义到本体草稿 / Save a definition to the ontology draft [口径联动 / Related behavior]：说明随当前定义一起保存，不另建一个标注类别。 / Guidance is saved with its definition rather than creating another annotation class.

### ONT-SAVE-01 · 保存标注定义到本体草稿 / Save a definition to the ontology draft

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

把对象、分类题或关系的有效配置纳入待发布版本，同时保持已发布标注依据不变。

Add a valid object, classification or relation definition to the working version while preserving published annotation semantics.

**前置条件与完整交互规则 / Prerequisites and interaction**

需要可编辑草稿。检查名称和同级唯一性、答案方式、选项与条件追问；失败定位具体问题并保留录入。

Require an editable draft. Validate names, sibling uniqueness, answer modes, options and nested follow-ups. Identify errors without losing edits.

**数据变更与后端接口契约 / Data changes and API contract**

按本体、草稿修订和特征标识执行新增或替换；服务端验证完整候选结构后保存。新增特征分配新身份，编辑沿用原身份。

Insert or replace by ontology, draft revision and feature identifier after validating the candidate structure. New features acquire identities; edits retain theirs.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

非法定义 → 保持编辑；有效定义 → 更新草稿；发布另行确认。运行任务已经固定的本体版本不随保存改变。

Invalid definition → remain editing; valid definition → update draft; publish separately. Existing jobs keep their pinned versions.

**关联需求 / Related requirements**

- ONT-OPTION-01 · 编辑一个答案选项的名称 / Name a specific answer option [口径联动 / Related behavior]：选项重名或未填写会阻止选项型定义保存。 / An unnamed or duplicate option blocks saving a choice definition.

### ONT-HELP-01 · 查看分类问题的含义 / Read the classification definition guide

入口动作 / Entry action

**功能说明 / Purpose**

说明分类问题何时用于整条样本、何时作为某个对象的属性，避免两类答案混淆。

Explain when a classification question applies to the whole sample versus a particular object’s attribute.

**入口状态与点击交互 / Availability and activation**

打开当前分类类型的术语提示。提示只解释作用范围，不修改问题定义，也不新增标注。

Open a definition of the classification’s scope. Reading the explanation neither edits the question nor adds an annotation.

**关联需求 / Related requirements**

- ONT-QUESTION-01 · 命名分类或属性问题 / Name a classification or attribute question [口径联动 / Related behavior]：先区分回答范围，再为问题取业务名称。 / Determine the scope before naming the business question.

### ONT-HELP-02 · 查看选项与条件追问说明 / Read answer-option and follow-up guidance

入口动作 / Entry action

**功能说明 / Purpose**

帮助维护者理解单选、多选、答案顺序以及按答案显示追问之间的关系。

Explain how single choice, multiple choice, answer ordering and conditional follow-up questions interact.

**入口状态与点击交互 / Availability and activation**

从选项标题旁打开说明，不改变已配置答案；只在支持答案选项的问题中呈现。

Open from the options heading without changing choices. Offer it only for questions supporting predefined answers.

**关联需求 / Related requirements**

- ONT-FOLLOW-01 · 为所选答案添加条件追问 / Add a follow-up under an answer [口径联动 / Related behavior]：说明解释为什么追问要附在具体选项下。 / The guidance explains why a follow-up belongs to a specific answer.

### ONT-GRANTS-01 · 展开本体管理授权设置 / Inspect ontology management grants

入口动作 / Entry action

**功能说明 / Purpose**

创建本体时先填写术语信息，若需限定维护人员，可展开查看管理范围与成员。

Keep terminology setup focused while allowing authors to expand management scope and member grants before creation.

**入口状态与点击交互 / Availability and activation**

收起或展开不重置已选范围，也不授予任何权限；随本体创建成功才保存授权方案。

Collapsing or expanding preserves selections without granting access; commit the policy on successful creation.

**关联需求 / Related requirements**

- ONT-NEW-05 · 本体管理范围 / Ontology management scope [触发目标 / Opens]：打开授权区可调整谁有权维护本体定义。 / The expanded area exposes the scope for maintaining definitions.

### ONT-GRANTS-02 · 指定本体的管理成员 / Select named ontology maintainers

表单配置 / Form field

**配置项说明 / Configuration**

在限定管理范围时，逐一授权可维护问题、对象和版本的成员。

In a restricted management scope, individually authorize the members who may maintain questions, objects and versions.

**输入校验与联动规则 / Validation and dependencies**

允许多选但保留负责人；切换为全租户时不把隐藏的个人名单当作额外限制。

Allow multiple maintainers with the owner retained. In tenant-wide mode the hidden individual list is not an extra restriction.

**写入字段定义 / Stored field**

按本体标识保存管理策略及授权成员身份；不得把本体管理权扩展为整个空间的管理权。

Store policy and member identities against the ontology; these grants do not confer workspace administration.

**关联需求 / Related requirements**

- ONT-NEW-05 · 本体管理范围 / Ontology management scope [上游数据 / Data source]：先选指定用户管理方式才需要这份成员名单。 / Named-user management enables this membership list.

### ONT-CREATE-01 · 创建本体并进入首版配置 / Create an ontology and configure its first draft

入口动作 / Entry action

**功能说明 / Purpose**

将已命名的标注体系建为独立对象，供定义标签、属性和分类问题。

Create the named annotation vocabulary as a distinct object ready for labels, attributes and classification questions.

**入口状态与点击交互 / Availability and activation**

名称为空或重名时保留表单并提示；成功保存数据类型和管理授权，建立首版草稿，不自动发布。

Keep the form open for an empty or duplicate name. On success save modality and grants, create the first draft and leave it unpublished.

**关联需求 / Related requirements**

- ONT-NEW-02 · 本体名称 / Ontology name [上游数据 / Data source]：创建前必须确认本体名称能够单独识别。 / Creation requires a distinguishable ontology name.

### ONT-RETIRE-01 · 确认归档或移除草稿中的定义 / Confirm retirement or removal of a draft definition

入口动作 / Entry action

**功能说明 / Purpose**

允许维护者停止使用某条标注定义，保留历史结果的可解释性。

Allow maintainers to retire a particular definition while preserving interpretation of historical annotations.

**入口状态与点击交互 / Availability and activation**

确认时重新核对草稿及引用：有引用则归档，无引用才移除；不能借此修改已发布版本。

Recheck draft editability and references on confirmation. Archive referenced definitions and remove only unreferenced ones, leaving published versions intact.

**关联需求 / Related requirements**

- ONT-SAVE-01 · 保存标注定义到本体草稿 / Save a definition to the ontology draft [口径联动 / Related behavior]：归档或移除以当前可编辑的草稿定义为目标。 / Retirement acts on definitions in the editable draft.

## 模型广场（96）

### SHL-NAV-03 · 进入模型广场 / Open the model hub

入口动作 / Entry action

**功能说明 / Purpose**

从空间级模型目录发现适合当前任务的模型，再决定是否查看、试用或修改默认选择。

Discover models for a task in the workspace catalog before inspecting, trying or choosing a default model.

**入口状态与点击交互 / Availability and activation**

点击模型广场打开模型主页，不沿用此前查看的单个模型。导航本身不执行试用、不建立服务连接，也不产生费用。

Open the hub without retaining the previously viewed model detail. Navigation does not run inference, create a service connection or incur a charge.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [触发目标 / Opens]：到达目录后可从具体模型卡片打开详情。 / The catalog presents individual model cards leading to their details.

### MOD-FIND-01 · 在模型目录中搜索 / Search the model catalog

筛选与视图 / Filter or view

**功能说明 / Purpose**

用模型标识、服务方或任务描述找到要比较的模型，不必记住完整型号。

Find models to compare by identifier, provider or task description without knowing the complete model name.

**选项规则与联动交互 / Options and behavior**

搜索初始为空，输入即收窄结果，保留当前行业及其他分面选项。没有符合条件的模型时保留输入并提供清空操作。搜索不会更改端点或默认路由。

Start empty and narrow results as the user types. Retain industry and facet selections. Keep the query and offer reset on an empty result. Search does not modify endpoints or defaults.

**查询过滤规则 / Query semantics**

在当前行业及通用模型中，对模型标识、服务方、部署信息、说明、支持任务和能力描述做忽略大小写的包含匹配，然后与选中的分面取交集。

Within the selected industry and general-purpose models, match a case-insensitive substring across ID, provider, deployment details, description, supported tasks and capabilities. Intersect this with active facets.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [触发目标 / Opens]：结果中的模型卡按标识进入详情，不以搜索字符串代替模型标识。 / Open a matching card by model ID rather than passing the search string as the model identifier.

### MOD-COST-01 · 按模型成本档位筛选 / Filter by model cost tier

筛选与视图 / Filter or view

**功能说明 / Purpose**

在比较同类任务的服务时，将旗舰、均衡和经济档分别查看。

Compare services for similar work within the flagship, balanced or economy cost tier.

**选项规则与联动交互 / Options and behavior**

单选一个档位，“不限”解除成本限制。保留服务方、区域和搜索条件；选项旁数量按当前行业与通用模型统计，不表示完成一次任务的费用。

Select one tier or clear only that restriction with Any. Retain provider, region and query. Option counts describe models in the current industry plus general-purpose models, not the price of a run.

**查询过滤规则 / Query semantics**

Model.tier（枚举）是目录登记的成本档位。按档位精确匹配，不按计价单位或模型名推断；同档模型仍可能按不同单位计费。

Model.tier is the registered catalog cost band. Match it exactly without inferring a band from a name or unit price. Models in one tier can still use different billing units.

**关联需求 / Related requirements**

- MOD-FIND-01 · 在模型目录中搜索 / Search the model catalog [口径联动 / Related behavior]：可以同时限定成本档位并按任务词查找模型。 / Combine the cost band with a search term describing the desired task.

### MOD-PROV-01 · 按模型服务方筛选 / Filter by model provider

筛选与视图 / Filter or view

**功能说明 / Purpose**

只比较指定服务方提供的模型，区分模型名称与提供推理服务的机构。

Compare models supplied by a selected provider, distinguishing the serving organization from the model name.

**选项规则与联动交互 / Options and behavior**

候选来自目录中实际出现的服务方，单选；“不限”恢复全部服务方。切换后立即刷新目录，不会更改集成管理中的连接或密钥。

List actual providers from the catalog, with one selection or Any. Refresh the catalog immediately without changing integration credentials or connections.

**查询过滤规则 / Query semantics**

优先匹配 Model.provider（字符串，服务方），未填写时使用 engine（字符串，服务引擎）。选项去重，同一服务方不同区域的模型不会因此合并成一张卡。

Prefer Model.provider, the serving organization string, falling back to engine when absent. Deduplicate options, not model cards: endpoints in different regions can still appear separately.

**关联需求 / Related requirements**

- MOD-ZONE-01 · 部署区域筛选 / Deployment region filter [口径联动 / Related behavior]：服务方与区域是独立维度，可进一步限定某家服务在指定区域的条目。 / Provider and region are independent filters that can identify a particular regional offering.

### MOD-STATE-01 · 按模型启停状态筛选 / Filter by model availability

筛选与视图 / Filter or view

**功能说明 / Purpose**

区分已经启用的服务和保留在目录中但暂时停用的模型。

Separate enabled services from models retained in the catalog but currently disabled.

**选项规则与联动交互 / Options and behavior**

选项为不限、已启用、已停用，默认不限；与行业、成本和关键词同时生效。点击状态选项只筛选，不会启停任何服务。

Offer Any, Enabled and Disabled, default Any. Combine the selection with industry, cost and query. Choosing a filter does not enable or disable a service.

**查询过滤规则 / Query semantics**

Model.on（布尔值）为当前启停状态。true 和 false 精确匹配；未选条件时两类均可见，但已停用项仍不能作为可执行服务使用。

Model.on is the current boolean enablement flag. Match true or false exactly. With no restriction both states remain visible; a disabled listing is not thereby eligible for execution.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [口径联动 / Related behavior]：用户可打开停用项查看详情；使用权限与目录可见性仍是两件事。 / A disabled card remains inspectable; catalog visibility is distinct from permission to run it.

### MOD-CARD-01 · 打开模型详情 / Open model details

入口动作 / Entry action

**功能说明 / Purpose**

在目录里比较模型能做的任务、服务提供方、端点区域和费用，再打开一个模型试用。

Compare supported tasks, service provider, endpoint region and cost before opening a model to try it.

**入口状态与点击交互 / Availability and activation**

整张卡片是一个入口。点击或按 Enter 后，按模型标识进入单模型视图，头栏保留提供方与具体区域；试用和规格分别可选。此操作不提交推理请求，也不扣点。

Activate the card with a click or Enter. Open details by model identifier and preserve provider and region in the header. Playground and deployment specs are separate tabs. Opening the card runs no inference and spends no credits.

**关联需求 / Related requirements**

- MOD-ZONE-01 · 部署区域筛选 / Deployment region filter [上游数据 / Data source]：区域筛选决定哪些部署可在此目录中打开。 / The region filter determines which deployments are available to open.

### MOD-ZONE-01 · 部署区域筛选 / Deployment region filter

筛选与视图 / Filter or view

**功能说明 / Purpose**

按部署所在地区缩小模型目录，让用户先排除不符合数据驻留要求的端点。

Narrow the model directory by deployment geography before considering endpoints for a data residency requirement.

**选项规则与联动交互 / Options and behavior**

全部区域、北美、欧洲、亚太、中国和客户内网互斥选择。改变区域时清空目录关键词和细分条件；卡片保留具体区域和城市。严格内网部署不显示公网区域选择。

All Regions, US, EU, APAC, China and Private VPC are mutually exclusive. A region change clears the text query and secondary facets. Cards retain the specific region and city. Strict private deployments omit the public region selector.

**查询过滤规则 / Query semantics**

ModelEndpoint.region (string) 是已配置端点所在区域。按区域组筛选：例如 US-East 和 US-West 都归北美；On-Prem VPC 只归客户内网。不能根据供应商注册地推断端点区域。

ModelEndpoint.region (string) identifies the configured deployment. Group US-East and US-West under US; classify On-Prem VPC only as private. Never infer endpoint location from the provider’s headquarters.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [口径联动 / Related behavior]：筛选只缩小候选；用户仍要在卡片上确认该具体服务与区域。 / Filtering narrows candidates; each card identifies the actual service and region.

### MOD-ADD-01 · 打开模型接入表单 / Start connecting a model

入口动作 / Entry action

**功能说明 / Purpose**

把可用的推理服务登记为工作空间可以配置和试用的模型。

Register an inference service so workspace members can configure and try its model.

**入口状态与点击交互 / Availability and activation**

从模型广场点击接入模型打开新连接表单，选择商业接口、私有端点或可用的托管方式。需要管理权限；仅打开表单不会创建端点、预留算力或计费。

Connect Model opens a new connection form offering commercial APIs, private endpoints and available managed deployment modes. Require management access. Opening the form neither creates an endpoint nor reserves or bills compute.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [口径联动 / Related behavior]：成功登记的模型应能按唯一标识从目录进入详情。 / A successfully registered model should be addressable by its unique ID in the catalog.

### MOD-INT-01 · 打开模型服务集成管理 / Open model service integrations

入口动作 / Entry action

**功能说明 / Purpose**

需要检查提供方连接、授权范围或凭证时，从模型目录进入连接管理。

Go from the model catalog to connection management to inspect provider access, scopes or credentials.

**入口状态与点击交互 / Availability and activation**

点击“集成管理 · 模型服务”进入集成管理中的模型服务页签。跳转只改变位置，不更改当前模型状态或轮换凭证。

Open the Model services tab in Integrations. This navigation neither changes model availability nor rotates provider credentials.

**关联需求 / Related requirements**

- INT-NAV-02 · 查看模型服务连接 / Open model service connections [触发目标 / Opens]：目标页签只列模型连接，避免误把数据源连接当作推理端点。 / The destination lists model connections so data sources are not mistaken for inference endpoints.

### MOD-TASK-01 · 按模型可执行的标准任务筛选 / Filter by supported model task

筛选与视图 / Filter or view

**功能说明 / Purpose**

找出能执行某项任务的模型，例如只查看可做目标检测的候选服务。

Find candidate services for an operation, such as models capable of object detection.

**选项规则与联动交互 / Options and behavior**

任务单选，“不限”解除本条件。数量统计当前行业和通用模型中支持该任务的模型数；模型可能同时计入多个任务。保留其他分面与搜索词。

Select one task or Any to clear this restriction. Counts include industry-specific and general models supporting that task; a model can appear in multiple counts. Preserve other facets and the search term.

**查询过滤规则 / Query semantics**

按支持任务集合精确包含所选值匹配；不按模型名是否含有相关词推断能力。目录结果同时满足其他生效条件。

Require exact membership in the registered supported-task set. Do not infer capabilities from a word in the model name. Intersect with the other active restrictions.

**关联需求 / Related requirements**

- MOD-TAGS-01 · 模型支持的任务标签 / Supported tasks on a model card [上游数据 / Data source]：卡片任务标签列出参与该筛选的同一组标准任务。 / The task labels on a card expose the same task set used for filtering.

### MOD-TAGS-01 · 模型支持的任务标签 / Supported tasks on a model card

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明此模型可接收哪些标准业务任务，帮助区分目标检测、分割、转写等输出。

Identify which standard tasks a model accepts, distinguishing detection, segmentation and transcription outputs.

**展示格式与交互表现 / Display and behavior**

每种已登记任务显示一枚自然语言标签，不把传输特性混作任务。标签本身不筛选；普通点击卡片进入对应模型详情。

Show a localized label per registered task, keeping transport capabilities out of the task list. Labels do not filter; ordinary card activation opens that model’s details.

**数据来源与计算口径 / Source and calculation**

模型描述的 supported_tasks 为任务枚举数组，按描述顺序展示。模型配置变更后重新读取，不以输入媒体类型自行推导任务。

The model description’s supported_tasks is an array of task enums. Display in descriptor order and reread after configuration changes; input modality alone does not determine supported tasks.

**关联需求 / Related requirements**

- MOD-TASK-01 · 按模型可执行的标准任务筛选 / Filter by supported model task [口径联动 / Related behavior]：按任务筛选时，这组标签解释模型为何出现在结果中。 / These labels explain why the model matches a task filter.

### MOD-ID-01 · 模型的调用标识 / Callable model identifier

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示登记的模型标识，用于区分同一提供方的不同型号或部署别名。

Identify a registered model unambiguously among variants and deployment aliases from the same provider.

**展示格式与交互表现 / Display and behavior**

在卡片标题保留完整拼写、大小写和版本分隔符，切换语言不翻译标识。打开详情时仍显示同一标识。

Preserve spelling, case and version punctuation in the card title. Never translate the identifier. The detail view must show the identical identifier.

**数据来源与计算口径 / Source and calculation**

Model.id（字符串）是目录中唯一可选的模型键；详情查询和路由引用该值，而不是使用说明文案或服务方名称。

Model.id is the unique string key of a selectable catalog model. Use it for detail lookup and routing, not the description or provider name.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [口径联动 / Related behavior]：打开模型详情时携带的就是卡片标题中的标识。 / The card opens details using exactly the identifier shown in its title.

### MOD-ORIGIN-01 · 模型服务来源 / Model service origin

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分由谁提供推理服务以及服务登记在哪个部署区域，避免把模型作者误认为服务提供方。

Identify the inference provider and registered deployment region, which need not be the model author.

**展示格式与交互表现 / Display and behavior**

以“服务方 · 具体区域”展示，卡片空间不足时悬停可读完整来源。私有端点显示登记的内网位置，不用用户所在位置代替。

Show provider and specific region together, exposing the full value on hover when space is limited. For a private endpoint show the registered internal location, never the viewer’s location.

**数据来源与计算口径 / Source and calculation**

Model.serviceOrigin（字符串）记录服务部署来源；缺失时使用该模型登记的 engine 服务描述。该值不是运行时网络定位结果。

Model.serviceOrigin is the registered deployment-origin string. If absent, use the model’s engine service description. This is not a live network geolocation.

**关联需求 / Related requirements**

- MOD-PROV-01 · 按模型服务方筛选 / Filter by model provider [口径联动 / Related behavior]：按服务方筛选后仍展示具体部署来源，以区分同一服务方的不同区域。 / Display the specific origin after provider filtering to distinguish the provider’s regions.

### MOD-ENDPOINT-01 · 从端点区域查看模型部署 / Inspect a model from its endpoint region

入口动作 / Entry action

**功能说明 / Purpose**

从模型卡片的地域标识进入该模型，核对实际使用的服务区域与部署说明。

Follow a card’s endpoint region into that model to inspect its service location and deployment details.

**入口状态与点击交互 / Availability and activation**

区域尾部显示跳转箭头。激活后进入同一卡片的模型详情，可继续查看规格与部署；不直接向端点发送请求，也不切换工作空间地域。

Show a navigation arrow after the region. Activating it opens that card’s model details, from which Specs & Deployment is available. No endpoint request or workspace region change occurs.

**关联需求 / Related requirements**

- MOD-DETAIL-02 · 查看模型规格与部署详情 / Inspect model specifications and deployment [触发目标 / Opens]：在详情里打开规格页签可核对端点、协议及数据驻留边界。 / Open Specs in detail to verify endpoint, protocol and residency boundaries.

### MOD-TAB-01 · 打开可用模型目录 / Open the available model catalog

入口动作 / Entry action

**功能说明 / Purpose**

浏览当前部署范围内可供选择的模型，并比较任务、服务方和计价方式。

Browse the models offered in the active deployment scope and compare tasks, providers and billing units.

**入口状态与点击交互 / Availability and activation**

点击模型目录显示筛选区与模型列表；保留当前适用的筛选条件。无匹配结果时显示空态，不把历史试用型号补为可用候选。

Select Catalog to show filters and the model list with applicable restrictions retained. Show an empty result when nothing matches; never insert historical trials as available candidates.

**关联需求 / Related requirements**

- MOD-FIND-01 · 在模型目录中搜索 / Search the model catalog [触发目标 / Opens]：目录提供搜索，可通过型号、服务方和任务词缩小范围。 / Catalog search narrows candidates by identifier, provider and task terms.

### MOD-TAB-02 · 查看默认模型路由 / Inspect default model routes

入口动作 / Entry action

**功能说明 / Purpose**

查明某类任务未显式指定模型时采用哪一个默认服务。

Inspect which model will be preferred when a task has no explicit model selection.

**入口状态与点击交互 / Availability and activation**

选择默认模型页签打开路由配置。切换页签本身不会把最近试用的模型设为默认，也不更改已有运行的模型版本。

Choose Default models to inspect routing configuration. Navigation alone must neither make the last tried model the default nor alter the version in historical runs.

**关联需求 / Related requirements**

- MOD-ID-01 · 模型的调用标识 / Callable model identifier [口径联动 / Related behavior]：默认路由需引用模型的注册标识，不能以翻译后的名称匹配。 / Default routes refer to registered model identifiers, not translated names.

### MOD-TAB-03 · 查看历史试用样例 / Open historical model trials

入口动作 / Entry action

**功能说明 / Purpose**

查阅用于回放的历史试用型号和任务，避免与当前生产候选清单混淆。

Inspect historical trial models and tasks separately from current production candidates.

**入口状态与点击交互 / Availability and activation**

选择历史试用样例后显示模型、提供方、任务及打开试用操作。查看旧样例不会重新启用退役模型或把它加入默认路由。

Show historical model IDs, providers, tasks and an Open trial action. Viewing an example does not reactivate a retired model or add it to default routing.

**关联需求 / Related requirements**

- MOD-TRIAL-01 · 打开一条历史模型试用 / Open one historical model trial [触发目标 / Opens]：历史表中的打开试用操作以该行标识载入具体样例。 / The trial action on a history row loads the example for that model ID.

### MOD-TRIAL-01 · 打开一条历史模型试用 / Open one historical model trial

入口动作 / Entry action

**功能说明 / Purpose**

从选定的历史记录回看相应模型的试用界面。

Revisit the trial interface for the model named on a particular history row.

**入口状态与点击交互 / Availability and activation**

点击行尾打开试用，传入该行模型标识并打开试用页签。不能因为记录位置或排序变化而打开相邻模型；查看不自动执行推理。

Use the row’s model ID to open its playground. A reorder must never open a neighboring model, and viewing the trial must not start inference automatically.

**关联需求 / Related requirements**

- MOD-TAB-03 · 查看历史试用样例 / Open historical model trials [上游数据 / Data source]：模型标识来自历史试用表中被点击的那一行。 / The clicked history row supplies the model identifier.

### MOD-BACK-01 · 从模型详情返回列表 / Return from model detail to its list

入口动作 / Entry action

**功能说明 / Purpose**

完成单模型核对后，继续浏览之前的目录或历史列表。

Resume browsing the originating catalog or history list after inspecting one model.

**入口状态与点击交互 / Availability and activation**

点击返回目录退出选中型号的详情，回到列表层。返回不提交试用、不改变模型可用状态；下次打开型号时从试用页签开始。

Back clears the selected model and returns to the list. It neither submits a trial nor changes availability. Opening a model again starts on its playground tab.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [口径联动 / Related behavior]：返回后可重新选择另一张卡片比较模型。 / The list allows selecting a different model card for comparison.

### MOD-DETAIL-01 · 打开单模型在线试用 / Open the model playground

入口动作 / Entry action

**功能说明 / Purpose**

在提交批量任务之前先查看该型号适合的输入，并用单条素材检查输出。

Inspect a model’s expected input and test a single item before submitting a batch task.

**入口状态与点击交互 / Availability and activation**

进入型号详情默认显示试用；从规格切回时仍使用同一型号。打开试用不等于执行，必须由用户选定输入并明确运行。

Open model detail on Playground by default. Returning from Specs keeps the same model. Merely opening the playground must not run inference; the user supplies input and explicitly runs it.

**关联需求 / Related requirements**

- MOD-ID-01 · 模型的调用标识 / Callable model identifier [上游数据 / Data source]：试用提交必须使用当前详情的型号，不能沿用另一张卡片的模型。 / Trial execution must use the active detail ID, not the model from a previously viewed card.

### MOD-DETAIL-02 · 查看模型规格与部署详情 / Inspect model specifications and deployment

入口动作 / Entry action

**功能说明 / Purpose**

在使用模型前核对输入输出、协议、端点、算力与数据驻留范围。

Review inputs, outputs, protocol, endpoint, compute and residency before using a model.

**入口状态与点击交互 / Availability and activation**

从详情选择规格与部署后以字段列表显示当前型号的登记信息。商业接口显示协议，其他部署显示许可；此页签为读取操作，不会探测连接。

Open Specs & Deployment to read the selected model’s registered fields. Commercial APIs show a protocol; other deployments show a license. Viewing this tab does not probe the connection.

**关联需求 / Related requirements**

- MOD-ORIGIN-01 · 模型服务来源 / Model service origin [口径联动 / Related behavior]：部署信息用于核实卡片上展示的服务来源与区域。 / Deployment details provide context for the service origin and region shown on the card.

### MDL-DEFAULT-01 · 视觉检测与分割的默认模型 / Default model for visual detection and segmentation

表单配置 / Form field

**配置项说明 / Configuration**

为新建检测或分割作业提供首选视觉模型，减少每一批重新查找连接。

Provide a preferred visual model for new detection or segmentation jobs instead of forcing a new directory search for every batch.

**输入校验与联动规则 / Validation and dependencies**

仅管理员可改，只能选择当前可用模型。任务需要掩码时仍要核对分割能力，不能以检测框替代分割输出。

Require an administrator and an available model. For a mask task, still validate segmentation support; bounding boxes are not a substitute.

**写入字段定义 / Stored field**

在当前空间登记视觉任务的模型标识。新任务按具体标准任务核对后取用；变更不替换已有运行的模型。

Store the visual route’s model identifier in the workspace. Resolve it against the new job’s specific task without replacing models recorded on existing runs.

**关联需求 / Related requirements**

- MDL-CONTRACT-01 · 模型接受的输入及返回的结果形态 / Accepted model inputs and output shapes [上游数据 / Data source]：默认值必须支持该任务需要的图像输入与结果形态。 / The default must support the image input and output shape required by the job.

### MDL-DEFAULT-02 · 多模态理解与文档解析的默认模型 / Default for multimodal understanding and document parsing

表单配置 / Form field

**配置项说明 / Configuration**

指定新建理解或解析任务时首先考虑的连接，而不要求每位用户都认识全部厂商与型号。

Choose the initial connection for understanding or parsing tasks without requiring every operator to know the provider catalog.

**输入校验与联动规则 / Validation and dependencies**

只列可用候选；解析文档时还要校验文档模态与解析输出。通用理解不能自动视为具有版面解析能力。

Offer available candidates. Document parsing also requires document input and parsing output; general understanding is not evidence of layout extraction support.

**写入字段定义 / Stored field**

按空间保存该场景首选标识；记录具体作业实际解析到的模型，以后切换默认不改变既有解析产物。

Persist the workspace preference and record the actual model resolved for each job. Later default changes do not modify existing parsed output.

**关联需求 / Related requirements**

- MOD-TAGS-01 · 模型支持的任务标签 / Supported tasks on a model card [上游数据 / Data source]：能否处理具体任务取决于连接声明的标准能力。 / A connection’s declared standard tasks determine eligibility for the requested operation.

### MDL-DEFAULT-03 · 语音转写的默认模型 / Default for speech recognition

表单配置 / Form field

**配置项说明 / Configuration**

为音频转写任务预选能处理语音的连接，方便在相同工作空间保持一致的转写来源。

Preselect a speech-capable connection to keep transcription provenance consistent across new jobs in one workspace.

**输入校验与联动规则 / Validation and dependencies**

仅已启用且可用于语音识别的模型可选择。停用或数据边界不符时不能继续把该标识作为有效默认。

Allow enabled speech recognition models only. A disabled model or a model outside the permitted boundary cannot remain an effective default.

**写入字段定义 / Stored field**

将转写场景的模型引用保存至该空间；旧转写文本、时间段和说话人信息保留原模型归属。

Store the speech route’s model reference in the workspace. Earlier text, timings and speaker annotations retain their original provenance.

**关联需求 / Related requirements**

- MDL-SWITCH-01 · 启用或停用模型调用 / Enable or disable a model for new calls [权限约束 / Access policy]：停用模型后，新的语音任务应重新解析有效候选。 / After deactivation, new speech jobs must resolve an eligible candidate again.

### MDL-DEFAULT-04 · 文本生成的默认模型 / Default for text generation

表单配置 / Form field

**配置项说明 / Configuration**

为新建文本生成或改写任务设置主力模型，避免作业默认落到不接受文本的专用端点。

Set the preferred model for new text generation or rewriting jobs rather than defaulting to an endpoint that does not accept text.

**输入校验与联动规则 / Validation and dependencies**

限有管理权限者选择可调用文本模型。若原首选已停用，展示实际可用默认；无候选时保持空态。

Allow administrators to choose a callable text model. If a preference becomes unavailable show the effective eligible default or none when no candidate remains.

**写入字段定义 / Stored field**

把文本场景与模型标识成对存入空间设置，不覆盖其他场景的选择或历史生成结果。

Store the text route and model identifier as a workspace preference, without overwriting another route or prior generated text.

**关联需求 / Related requirements**

- MOD-ID-01 · 模型的调用标识 / Callable model identifier [上游数据 / Data source]：默认路由引用模型标识而非可能变动的展示文案。 / The default route references a model ID rather than mutable display copy.

### MDL-DEFAULT-05 · 向量索引的默认表征模型 / Default embedding model for new indexes

表单配置 / Form field

**配置项说明 / Configuration**

新建索引时优先使用空间首选的表征模型，使同一份向量材料的生成条件可追溯。

Prefer the workspace embedding model for new indexes and retain the conditions used to produce each vector artifact.

**输入校验与联动规则 / Validation and dependencies**

在向量与重排分类内，只能设置可生成向量且支持目标字段的模型。仅能为已有候选排序的端点不能充当索引编码器。

Within embedding and reranking services, require a model that generates embeddings and fits the input. A reranker alone cannot encode an index.

**写入字段定义 / Stored field**

保存空间表征模型引用。已有向量材料按原模型和输入字段复用，更换默认不重算也不混合不同向量空间。

Store the workspace embedding preference. Reuse existing material by original model and inputs; a new default does not recompute vectors or mix embedding spaces.

**关联需求 / Related requirements**

- MDL-CONTRACT-01 · 模型接受的输入及返回的结果形态 / Accepted model inputs and output shapes [上游数据 / Data source]：建立索引需要向量输出，不能只看连接所属的目录分类。 / Index construction requires vector output, regardless of catalog grouping.

### MDL-DEFAULT-06 · 结构化决策的默认模型 / Default model for structured decisions

表单配置 / Form field

**配置项说明 / Configuration**

为是非与评分策展预选能够逐题输出结构化答案的模型。

Preselect a model capable of returning structured per-question answers for binary and score-based curation.

**输入校验与联动规则 / Validation and dependencies**

只允许已启用并有决策能力的候选。打开具体任务时再与目标素材类型比对；不兼容时采用该任务可用的候选或提示缺模型。

Require an enabled decision-capable model. On opening a job, also match the material type, falling back to an eligible candidate or reporting that none is available.

**写入字段定义 / Stored field**

将结构化决策默认值按工作空间保存。任务内改选只作用于当前策展配置，不反向修改空间首选。

Store the decision default per workspace. An override inside a curation task changes its run configuration only, never the workspace preference.

**关联需求 / Related requirements**

- BRW-DECISION-02 · 选择决策策展模型 / Select the curation model [触发目标 / Opens]：策展表单按当前输入读取可用默认值，发起人仍可改选模型。 / The curation form resolves a compatible default and lets the submitter override it.

### MDL-TRY-01 · 载入单条模型试用素材 / Load a single trial sample

入口动作 / Entry action

**功能说明 / Purpose**

用与当前任务相符的一条素材检查请求和输出；视觉试用可分别检查道路、结节或机械臂场景。

Inspect a request and output with one task-appropriate sample. Visual trials can use road, nodule or robot-arm material.

**入口状态与点击交互 / Availability and activation**

选择样例替换先前上传内容并清空旧结果；这一步只更换输入，不自动执行或新增数据集样本。

Choosing a sample replaces the upload and clears the previous output. It changes input only, without running inference or adding a dataset member.

**关联需求 / Related requirements**

- MDL-TRY-05 · 执行一条素材的模型试用 / Run the model on one trial input [触发目标 / Opens]：选定单条素材后需另行执行才能看到该素材的结果。 / Execution is required separately to obtain a result for the selected material.

### MDL-TRY-02 · 上传一条模型试用素材 / Upload one trial input

表单配置 / Form field

**配置项说明 / Configuration**

用自己的单条文件测试模型是否适合业务材料，与使用已有样例互斥。

Try the model on one user-supplied file instead of a preset to check suitability for actual material.

**输入校验与联动规则 / Validation and dependencies**

按任务接受图片、音频或文本。要求文件非空且不超过 25 MB；不能接受的类型显示原因，旧输出不得继续冒充此次结果。

Accept image, audio or text according to the task. Require a nonempty file no larger than 25 MB, explain rejected types and never present stale output as the result of the new file.

**写入字段定义 / Stored field**

保留试用输入的文件名及内容引用；文本试用最多取前一万二千个字符。上传不会写入数据集或扩展批量作业范围。

Retain the file name and content reference for the trial, reading up to 12,000 characters for text. Upload neither writes a dataset nor broadens a batch job.

**关联需求 / Related requirements**

- MDL-TRY-05 · 执行一条素材的模型试用 / Run the model on one trial input [上游数据 / Data source]：执行针对当前通过校验的文件，不使用上一次上传的文件。 / Execution uses the current validated file, not a preceding upload.

### MDL-TRY-03 · 填写单条试用的提示文字 / Enter the single-trial prompt

表单配置 / Form field

**配置项说明 / Configuration**

说明要模型针对这一条素材完成什么判断；纯文本试用中，该文字本身就是待处理输入。

State what the model should judge about this item. In text-only trials, the text itself is the material to process.

**输入校验与联动规则 / Validation and dependencies**

编辑后清空旧输出；文本生成不允许纯空白提示。视觉任务仍须有图片，不能用提示词代替缺失素材。

Clear old output after an edit and reject blank text for text generation. Visual tasks still require an image; the prompt cannot substitute for missing material.

**写入字段定义 / Stored field**

把本次提示和所选素材一起作为此次请求的输入。它不修改模型默认系统配置，也不成为数据集字段。

Send the prompt with the selected material as input to this trial. It changes neither model-wide configuration nor a dataset field.

**关联需求 / Related requirements**

- MDL-TRY-05 · 执行一条素材的模型试用 / Run the model on one trial input [上游数据 / Data source]：试用结果只能对应最后提交的这份提示与素材。 / Trial output must correspond to the prompt and material actually submitted.

### MDL-TRY-04 · 设置单素材预测保留阈值 / Set the confidence cutoff for a trial

表单配置 / Form field

**配置项说明 / Configuration**

在同一视觉素材上检查保留哪些预测对象，帮助判断当前阈值会不会压掉需要的结果。

Check which predictions would remain for one visual input and whether a cutoff suppresses relevant results.

**输入校验与联动规则 / Validation and dependencies**

取零至一、步长 0.01。调整后原输出失效，需重新运行；没有对象达到阈值时允许正常返回空集合。

Use zero to one in steps of 0.01. Changing the cutoff invalidates old output and requires rerun. An empty set is valid if no object meets the threshold.

**写入字段定义 / Stored field**

仅将阈值随这一次试用提交，不覆盖后续批量预标注方案保存的置信阈值。

Attach the cutoff to this single trial only; do not overwrite the threshold of a saved batch pre-labeling scheme.

**关联需求 / Related requirements**

- MDL-TRY-05 · 执行一条素材的模型试用 / Run the model on one trial input [口径联动 / Related behavior]：重新运行时按本次阈值生成和展示试用结果。 / On rerun the trial result reflects the selected cutoff.

### MDL-TRY-05 · 执行一条素材的模型试用 / Run the model on one trial input

入口动作 / Entry action

**功能说明 / Purpose**

让发起人先核对一条素材的输出形态和内容，再决定是否在数据集上提交批量任务。

Inspect the structure and content of one output before deciding whether to submit a dataset batch job.

**入口状态与点击交互 / Availability and activation**

确认模型仍启用、输入符合任务且参数有效。返回结果应与本次素材及参数对应；切换输入后丢弃迟到的旧结果。单条试用不写批量标注。

Recheck enablement, task-compatible input and valid parameters. Associate output with that submission and discard late responses after input changes. A single trial creates no batch annotations.

**关联需求 / Related requirements**

- MDL-TRY-02 · 上传一条模型试用素材 / Upload one trial input [上游数据 / Data source]：试用执行依赖当前已验证素材或选定样例。 / Execution depends on the current validated upload or selected preset.

### MDL-TRY-06 · 从模型试用转到数据集管理 / Open datasets after a single trial

入口动作 / Entry action

**功能说明 / Purpose**

当需要批量预标注或挖掘难例时，从单条试用回到数据管理入口选择正式作业范围。

When batch pre-labeling or mining is needed, leave the single trial and choose a dataset as the actual job scope.

**入口状态与点击交互 / Availability and activation**

跳转至可访问的数据集目录。不得把试用素材自动导入、选中某个未授权数据集，或沿用试用参数直接提交批量任务。

Open the accessible dataset directory. Never auto-import the trial material, select an unauthorized dataset or submit a batch using trial parameters.

**关联需求 / Related requirements**

- BRW-AI-01 · 选择样本处理与策展操作 / Choose an AI processing or curation action [口径联动 / Related behavior]：进入目标数据集后由浏览页的策展入口选择样本范围及任务。 / After choosing a dataset, its curation entry supplies the sample scope and task.

### MDL-RECONFIG-01 · 编辑并重新测试已接入的模型 / Edit and retest an existing model connection

入口动作 / Entry action

**功能说明 / Purpose**

在同一个模型身份下更新服务地址、鉴权引用或部署参数，让后续调用改用审核过的修订。

Update a service address, credential reference or deployment parameter under the existing model identity so later calls use the reviewed revision.

**入口状态与点击交互 / Availability and activation**

管理员从详情打开预填连接表单。更改影响连通性的参数须重新测试；打开或取消不会替换当前生效配置。

Administrators open a prefilled connection form. Changes affecting connectivity require a new test; opening or cancelling leaves the effective configuration untouched.

**关联需求 / Related requirements**

- MDL-ACTIVATE-01 · 确认接入或保存模型连接修订 / Register a model or save a connection revision [触发目标 / Opens]：编辑器的保存步骤决定本次连接修订何时生效。 / Saving in the connection form determines when the edited revision takes effect.

### MDL-SWITCH-01 · 启用或停用模型调用 / Enable or disable a model for new calls

表单配置 / Form field

**配置项说明 / Configuration**

让空间管理员暂停使用某个模型，而不删除历史任务使用的模型标识和输出。

Let a workspace administrator suspend a model without deleting the identity or outputs recorded in historical jobs.

**输入校验与联动规则 / Validation and dependencies**

开关读当前状态，仅管理员可操作。停用后从新任务候选和有效默认模型中移出；已有试用记录仍可查阅。

Read the current state and restrict changes to administrators. A disabled model leaves new-task candidates and effective defaults while historical trial records remain available.

**写入字段定义 / Stored field**

写入该空间模型连接的启用标记。启动新调用时重新检查此标记，不能只相信先前打开的选择列表。

Store the enabled flag on the workspace connection. Recheck before a new invocation rather than trusting an already-open picker.

**关联需求 / Related requirements**

- MDL-ON-01 · 模型是否启用 / Model enabled state [口径联动 / Related behavior]：模型目录的启用状态应立即反映该设置。 / The model directory should immediately reflect the updated availability.

### MDL-CONTRACT-01 · 模型接受的输入及返回的结果形态 / Accepted model inputs and output shapes

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断素材是否能交给此模型，以及返回的是框、文本、时间片段还是向量。

Determine whether material can be supplied to this model and whether it returns boxes, text, timed segments or vectors.

**展示格式与交互表现 / Display and behavior**

将支持的输入模态和输出类型分组展示，用方向符区分两端；多种可能输出不能表述为每次都同时返回。

Group supported input modalities and output types on opposite sides of a direction marker. Supported alternatives do not imply every call returns every type.

**数据来源与计算口径 / Source and calculation**

读取当前连接生效的能力描述。实际请求必须同时满足输入和任务契约，不能只按模型名称猜测。

Read the effective capability description. Requests must satisfy both input and task contracts rather than relying on the model name.

**关联需求 / Related requirements**

- MDL-CAPS-03 · 声明连接可接收的输入模态 / Declare accepted input modalities [上游数据 / Data source]：接入时确认的输入模态决定此处能展示哪些素材类型。 / Input modalities confirmed during intake determine the materials shown here.

### MDL-FAMILY-01 · 模型的能力类别 / Model family

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分基础模型和专用任务模型，帮助用户判断它适合开放问题还是限定的视觉、语音等任务。

Distinguish foundation models from specialized task models when deciding between open-ended questions and a narrowly defined vision or speech task.

**展示格式与交互表现 / Display and behavior**

清楚展示能力类别，另列标准任务。不能只凭“基础模型”或“专用模型”就承诺某项任务可调用。

Show the family separately from standard tasks. A family label does not itself guarantee that a particular operation is callable.

**数据来源与计算口径 / Source and calculation**

取模型能力记录中的分类，与收费档位、运行位置和启用状态独立。

Use the family in the model capability record, independent of pricing tier, runtime location or enabled state.

**关联需求 / Related requirements**

- MOD-TAGS-01 · 模型支持的任务标签 / Supported tasks on a model card [口径联动 / Related behavior]：能实际开展哪些业务任务要以具体任务标签为准。 / Use the specific task labels to establish which operations are supported.

### MDL-TRAITS-01 · 影响调用的模型技术特性 / Model traits relevant to invocation

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在研发对接时解释开放词表等能力，帮助选择正确的调用方式，同时保持目录卡片简洁。

Explain traits such as open-vocabulary detection to integrators without crowding the model directory cards.

**展示格式与交互表现 / Display and behavior**

只在规格详情展示已声明特性。未声明时显示空态，不能把没有记录解释成支持所有特性。

Show declared traits in deployment details. When none are listed, show an empty state rather than implying universal support.

**数据来源与计算口径 / Source and calculation**

使用生效的模型能力描述，不将行业标签、任务标签或开发者愿望作为技术承诺。

Use the effective capability description rather than treating industry tags, task labels or intended features as technical guarantees.

**关联需求 / Related requirements**

- MDL-CONTRACT-01 · 模型接受的输入及返回的结果形态 / Accepted model inputs and output shapes [口径联动 / Related behavior]：技术特性帮助理解能力限制，实际输入输出以契约为准。 / Traits help explain capabilities while the contract defines the actual inputs and outputs.

### MDL-WIRE-01 · 商业端点使用的接口协议 / Interface protocol of a commercial endpoint

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让调用方核对当前商业推理服务使用哪一种请求与响应协议，避免把模型许可当作调用规范。

Identify the request and response protocol used by a commercial inference service without conflating it with model licensing.

**展示格式与交互表现 / Display and behavior**

展示当前连接实际选择的协议或驱动。协议未登记时明确缺失，不以“按协议”替代具体名称。

Name the protocol or driver selected on the effective connection. If unrecorded, state that instead of displaying a circular “per protocol” description.

**数据来源与计算口径 / Source and calculation**

读取连接修订上的协议驱动，更新但未验证生效的连接草稿不能提前覆盖该值。

Read the driver from the effective connection revision. An unvalidated draft must not replace it prematurely.

**关联需求 / Related requirements**

- MDL-DRIVER-01 · 指定通信协议驱动 / Select the inference protocol driver [上游数据 / Data source]：接入时确认的通信驱动决定研发看到的协议。 / The configured communication driver determines the protocol shown to developers.

### MDL-LICENSE-01 · 部署模型的授权说明 / License for deployed model weights

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明平台或客户部署的模型权重按什么授权使用，便于在交付或转部署前检查许可条件。

Identify the licensing terms for weights used in a platform or customer deployment so users can check them before delivery or redeployment.

**展示格式与交互表现 / Display and behavior**

保留登记的协议名或分组件授权说明。未登记时不宣称可商用、可分发或无使用限制。

Preserve the recorded license name or component-specific terms. An absent record does not imply commercial use, redistribution or unrestricted rights.

**数据来源与计算口径 / Source and calculation**

取部署对象登记的授权信息，与传输协议、模型启用状态和空间采购套餐分开。

Read licensing information from the deployment record, independently of wire protocol, enablement and workspace subscription.

**关联需求 / Related requirements**

- MDL-WEIGHTS-01 · 选择托管权重来源 / Choose a hosted weight source [口径联动 / Related behavior]：权重来源不同，其使用与分发条件也需分别核对。 / Different weight sources may require different licensing checks.

### MDL-ADDRESS-01 · 实际推理端点地址 / Effective inference endpoint address

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在排查连接时定位实际接收请求的服务，而不是只知道模型别名或区域。

Locate the service that receives inference requests when troubleshooting, beyond the model alias or region label.

**展示格式与交互表现 / Display and behavior**

展示当前地址及必要路径，不展示密钥、授权头或临时凭据。查看地址本身不会发送模型请求。

Show the current address and required path without keys, authorization headers or temporary credentials. Viewing the endpoint makes no inference request.

**数据来源与计算口径 / Source and calculation**

读取当前模型连接的有效端点；不得用正在编辑的草稿地址替换正在服务的地址。

Read the endpoint on the effective model connection rather than substituting an address under edit.

**关联需求 / Related requirements**

- MDL-RECONFIG-01 · 编辑并重新测试已接入的模型 / Edit and retest an existing model connection [口径联动 / Related behavior]：要调整实际推理地址需进入连接编辑并通过验证。 / Changing the inference destination requires connection editing and validation.

### MDL-RESIDENCY-01 · 推理时的数据传输边界 / Data transfer boundary during inference

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在试用前说明素材可能送往公网云区域还是在私有部署内运行，供使用者判断该数据是否允许提交。

Explain whether inference may send material to a public cloud region or use a private deployment so users can check whether submission is permitted.

**展示格式与交互表现 / Display and behavior**

商业服务列明外部区域与需核实的保留策略。私有部署按实际网络配置描述；仅有私有地址不能替代合规验证。

For commercial services identify the external region and retention considerations. Describe private deployments according to network configuration; an internal address is not proof of compliance.

**数据来源与计算口径 / Source and calculation**

依据连接部署类型、实际服务区域及允许的数据范围，不根据模型品牌承诺数据不会出域。

Use deployment type, effective service region and permitted dataset scope. A model brand does not establish a data boundary.

**关联需求 / Related requirements**

- MDL-BOUNDARY-01 · 限制外部端点可接收的数据集 / Restrict datasets sent to external inference [口径联动 / Related behavior]：端点可接收的数据范围必须符合此处描述的传输边界。 / The data permitted at the endpoint must respect the described transfer boundary.

### MDL-COMPUTE-01 · 推理使用的算力来源 / Compute backing the inference service

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助管理员区分由服务商管理的推理、统一网关调用和空间托管的计算资源。

Help administrators distinguish provider-managed inference, calls through a gateway and workspace-managed compute.

**展示格式与交互表现 / Display and behavior**

展示已登记的资源说明；服务商托管且没有设备明细时只说明由服务商管理，不猜测显卡规格。

Display registered compute details. If provider-managed hardware is unspecified, state that management model rather than guessing a GPU type.

**数据来源与计算口径 / Source and calculation**

从连接部署记录读取算力描述，使用托管资源时与部署规格对应；它不等同于模型价格或延迟承诺。

Read compute from the deployment record, reflecting the managed deployment configuration where applicable. It is not a price or latency guarantee.

**关联需求 / Related requirements**

- MDL-GPU-01 · 选择托管计算实例规格 / Select the hosted accelerator type [上游数据 / Data source]：平台托管部署的计算规格来自接入时选定的资源。 / Platform-managed compute specifications come from the resources selected during intake.

### MDL-MODE-01 · 筛选模型接入形态 / Filter by deployment mode

筛选与视图 / Filter or view

**功能说明 / Purpose**

区分通过商业接口调用、由平台托管部署和由客户自有服务器提供的模型。

Distinguish commercial APIs, platform-hosted deployments and models running on customer servers.

**选项规则与联动交互 / Options and behavior**

同一时间只选一种形态，不限清除这一维。与区域、任务和启停状态取交集；筛选不会切换任何实际推理端点。

Select one mode or clear this dimension with All. Intersect with region, task and state; filtering never redirects a live endpoint.

**关联需求 / Related requirements**

- MOD-ENDPOINT-01 · 从端点区域查看模型部署 / Inspect a model from its endpoint region [口径联动 / Related behavior]：在模型详情核对具体端点区域后才能判断实际部署位置。 / Inspect the endpoint region to determine the location of a particular deployment.

### MDL-SECTOR-01 · 筛选模型适用行业 / Filter by supported industry

筛选与视图 / Filter or view

**功能说明 / Purpose**

寻找针对自动驾驶、医疗或具身场景登记的模型，并可单独查看通用模型。

Find models registered for driving, healthcare or robotics, or choose general-purpose models separately.

**选项规则与联动交互 / Options and behavior**

行业适配条件按注册行业精确匹配；不限只取消当前条件，仍遵守空间和区域范围。结果为零时保留当前条件供调整。

Match the registered industry exactly. Clearing this filter preserves workspace and regional scope. Keep choices visible when the intersection is empty.

**关联需求 / Related requirements**

- MDL-SECTOR-02 · 模型登记的适用行业 / Registered model industry [上游数据 / Data source]：卡片行业摘要解释模型为何命中此筛选条件。 / The industry shown on the card explains inclusion in this filter.

### MDL-LAYOUT-01 · 切换模型卡片与紧凑列表 / Switch model catalog layout

筛选与视图 / Filter or view

**功能说明 / Purpose**

卡片便于按任务浏览，列表便于在相同范围内逐行比对模型。

Use cards for discovery and the compact list for row-by-row comparison of the same models.

**选项规则与联动交互 / Options and behavior**

两个选项互斥。切换只改变排列，保留查询词、行业、成本与区域筛选，以及进入详情时使用的模型标识。

Keep the options mutually exclusive. Preserve the query, industry, cost, regional filters and model identifiers when changing layout.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [口径联动 / Related behavior]：两种布局打开同一注册记录，不能因重排而选错端点。 / Both layouts must open the same registry record regardless of order.

### MDL-TIER-01 · 模型成本档位 / Model cost tier

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用旗舰、均衡、经济等档位快速定位资源取舍，避免把档位当作精度保证。

Use cost tiers to compare resource tradeoffs without representing a tier as a guaranteed accuracy level.

**展示格式与交互表现 / Display and behavior**

卡片底部显示当前档位；未知档位不应默认标成经济档。任务标签与成本档位分别展示。

Show the registered tier in the card footer. An unknown tier must not default to economy. Keep cost separate from task capabilities.

**数据来源与计算口径 / Source and calculation**

读取模型注册信息中的 tier，不依据单价跨语音、图像和文本等不同计量单位直接排序后分档。

Read the registered tier rather than ranking raw prices across incompatible speech, image and token units.

**关联需求 / Related requirements**

- MOD-COST-01 · 按模型成本档位筛选 / Filter by model cost tier [口径联动 / Related behavior]：成本筛选匹配卡片所展示的这一档位。 / Cost filters match the tier displayed on the card.

### MDL-RATE-01 · 模型单价和计费单位 / Model unit rate and billing unit

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在选模型前了解调用按张、条、音频分钟或文本用量计费，防止只比较数字大小。

Compare per-image, per-record, audio-time or text usage rates without confusing different billing units.

**展示格式与交互表现 / Display and behavior**

点数与计费单位一起显示；单位不同的两个模型不可仅以卡片数字倍数估算节省额。此处不产生扣费。

Display credits together with their unit. Rates with different units do not determine savings by a simple ratio. Viewing a card incurs no charge.

**数据来源与计算口径 / Source and calculation**

读取该模型价目表的单价与单位；运行前应按任务预估用量报价，结算以实际受计量处理量为准。

Read the model tariff and unit together. Estimate cost from expected billable usage before a run and settle from measured usage.

**关联需求 / Related requirements**

- MDL-TIER-01 · 模型成本档位 / Model cost tier [口径联动 / Related behavior]：同档位仍可能按不同单位定价，需结合单价比较。 / Models in one tier can still have different units and tariff values.

### MDL-SECTOR-02 · 模型登记的适用行业 / Registered model industry

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指出该端点面向通用数据还是某个行业，为专业场景筛选提供依据。

Identify whether an endpoint is general-purpose or registered for a particular industry.

**展示格式与交互表现 / Display and behavior**

显示注册行业的自然名称。行业标签不是合规认证，也不意味着该模型支持行业内全部任务。

Use the registered industry’s display name. Industry assignment neither certifies compliance nor promises support for every task in that industry.

**数据来源与计算口径 / Source and calculation**

读取模型登记的 industry 值，与任务能力和服务提供方分别维护；改变目录筛选不会写回注册信息。

Read the registered industry independently of provider and task capabilities. Browsing filters never modify registration.

**关联需求 / Related requirements**

- MDL-SECTOR-01 · 筛选模型适用行业 / Filter by supported industry [口径联动 / Related behavior]：行业筛选使用此项登记值定位专业模型。 / The industry facet selects models by this registered value.

### MDL-ON-01 · 模型是否启用 / Model enabled state

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在看见端点之前就能判断它是否允许新任务选用，区分停用记录和被删除的注册信息。

Distinguish endpoints available to new jobs from disabled registrations that still exist.

**展示格式与交互表现 / Display and behavior**

显示已启用或已停用。停用仍可查阅历史与规格；仅查看状态不能启用模型，也不保证运行时网络连通。

Display Enabled or Disabled. Disabled models retain history and specifications. Reading this flag cannot enable a model and does not prove endpoint health.

**数据来源与计算口径 / Source and calculation**

读取注册记录当前启用标志。新任务校验时重新取值，历史运行保留提交时的模型配置。

Read the current registry flag and recheck it for new submissions. Historical jobs retain the model configuration captured at execution.

**关联需求 / Related requirements**

- MOD-STATE-01 · 按模型启停状态筛选 / Filter by model availability [上游数据 / Data source]：启停状态筛选应与卡片状态保持一致。 / Enabled-state filters should agree with the state displayed on each card.

### MDL-TASKLIST-01 · 展开可筛选的标准模型任务 / Expand standard model-task filters

入口动作 / Entry action

**功能说明 / Purpose**

帮助用户按要做的事情选择模型，例如识别语音、生成文本或检测目标。

Help users find models by intended work, such as transcribing audio, generating text or detecting objects.

**入口状态与点击交互 / Availability and activation**

展开显示可用任务选项；收起保留当前选择。展开本身不更换模型、调整路由或执行试用。

Expand to reveal task choices and retain selections on collapse. Expansion does not select a model, change a route or start a trial.

**关联需求 / Related requirements**

- MDL-FAMILY-01 · 模型的能力类别 / Model family [口径联动 / Related behavior]：可选任务需与模型登记的能力类别一致。 / Task choices correspond to registered model capabilities.

### MDL-COMMAND-01 · 复制已有服务器的推理服务启动命令 / Copy the inference-server launch command

入口动作 / Entry action

**功能说明 / Purpose**

为运维人员提供可在自己的服务器上核对和使用的启动命令，便于准备待接入端点。

Give operators a launch command to review and use on their own server when preparing an inference endpoint.

**入口状态与点击交互 / Availability and activation**

仅复制命令；运行前须指定获授权的权重目录或模型仓库。复制不部署实例，也不把模型连接标记为已验证。

Copy only. Operators must supply an authorized weight location or repository before running it. Copying neither deploys an instance nor verifies the connection.

**关联需求 / Related requirements**

- MDL-SERVER-01 · 定位已有推理服务器 / Locate an existing inference server [口径联动 / Related behavior]：服务运行后应将真实端点填入接入表单。 / Once running, enter the actual service endpoint into the intake form.

### MDL-ALIAS-01 · 登记空间内的模型别名 / Assign a workspace model alias

表单配置 / Form field

**配置项说明 / Configuration**

为连接建立稳定的调用名，让任务配置能区分同厂商同型号的不同端点。

Assign a stable invocation name to distinguish separate endpoints for the same provider and model.

**输入校验与联动规则 / Validation and dependencies**

新建使用二至八十位小写字母、数字、点、短横线或下划线，以字母或数字起始。在空间内唯一；编辑连接不允许改掉既有标识。

For a new connection require 2–80 lowercase letters, digits, dots, hyphens or underscores, starting alphanumeric. Enforce workspace uniqueness and keep existing identifiers immutable.

**写入字段定义 / Stored field**

按空间与别名建立唯一约束，保存时再次判重。名称冲突不覆盖任何注册记录或默认路由。

Enforce uniqueness on workspace and alias and recheck at save. A collision must not overwrite a registered endpoint or default route.

**关联需求 / Related requirements**

- MOD-FIND-01 · 在模型目录中搜索 / Search the model catalog [口径联动 / Related behavior]：模型登记后可通过该稳定别名搜索。 / Once registered, the model can be found by its stable alias.

### MDL-TASK-01 · 选择模型的主要任务分类 / Set the primary model task

表单配置 / Form field

**配置项说明 / Configuration**

为模型目录指定一个主任务，帮助使用者识别它主要用于检测、转写、生成还是其他标准任务。

Classify the model under a primary task, such as detection, transcription or generation, for catalog discovery.

**输入校验与联动规则 / Validation and dependencies**

从标准任务中单选；主分类只用于登记和展示，不能代替协议中声明并验证的实际能力。

Choose one standard task. The primary classification describes the registry entry and does not replace validated protocol capabilities.

**写入字段定义 / Stored field**

保存主任务和对应服务类别。需要调用该模型时另行检查实际支持的输入模态与输出类型。

Persist the primary task and service category. At invocation, separately check supported input modalities and output type.

**关联需求 / Related requirements**

- MDL-CAPS-02 · 声明连接支持的任务集合 / Declare supported endpoint tasks [口径联动 / Related behavior]：是否可用于具体作业还须核对连接所支持的任务集合。 / Eligibility for a job also depends on the connection’s supported task set.

### MDL-INDUSTRY-01 · 登记连接适用行业 / Declare a connection’s industry

表单配置 / Form field

**配置项说明 / Configuration**

指出该服务面向的业务领域，使登记者能够区分专业行业模型和通用服务。

Distinguish a specialist model serving a particular industry from a general service.

**输入校验与联动规则 / Validation and dependencies**

选择一个登记行业或通用类别。行业是用途提示，不能自行放开医疗数据或其他受限数据的访问。

Choose one registered industry or the general category. This designation does not authorize access to medical or otherwise restricted data.

**写入字段定义 / Stored field**

在模型注册记录保存行业分类，供行业筛选和目录摘要使用。

Store the industry on the model registration for catalog filtering and display.

**关联需求 / Related requirements**

- MDL-SECTOR-01 · 筛选模型适用行业 / Filter by supported industry [口径联动 / Related behavior]：目录按登记行业筛选已注册模型。 / The catalog filters registered models using this declared industry.

### MDL-PROVIDER-01 · 指明实际推理服务提供方 / Identify the serving provider

表单配置 / Form field

**配置项说明 / Configuration**

区分开发模型的机构与承接这次推理的服务商，方便核对调用边界。

Distinguish the model developer from the provider serving this connection when reviewing data transfers.

**输入校验与联动规则 / Validation and dependencies**

商业接口要求非空服务方；不要用模型别名充当服务方。私有服务器的登记则从部署形态与框架形成来源说明。

Require a nonblank provider for a commercial API; do not use its model alias as provider. Private deployments identify the hosting context and runtime separately.

**写入字段定义 / Stored field**

将服务商和具体端点区域一同登记，同一服务方的不同区域端点保留独立身份。

Register provider and endpoint location together. Connections in different regions remain distinct even under the same provider.

**关联需求 / Related requirements**

- MOD-PROV-01 · 按模型服务方筛选 / Filter by model provider [口径联动 / Related behavior]：目录服务方筛选读取登记时确认的实际提供方。 / Provider filtering uses the serving provider recorded at registration.

### MDL-REGION-01 · 登记商业端点所在区域 / Record the commercial endpoint region

表单配置 / Form field

**配置项说明 / Configuration**

在数据交付给外部服务前说明端点实际所在区域，供空间管理员核对驻留要求。

Identify where the external endpoint serves requests so workspace administrators can check residency requirements.

**输入校验与联动规则 / Validation and dependencies**

从可用的具体云区域单选，不能用宽泛大区充当部署位置。变更区域应重新验证对应端点。

Select a specific available cloud region. A broad geography is insufficient, and changing the region requires rechecking the endpoint.

**写入字段定义 / Stored field**

保存具体区域及用于目录筛选的地区分组。分组仅用于查询，不替换已登记的端点区域。

Store the specific region and a grouping for catalog filters. The group is a query aid and does not replace the endpoint location.

**关联需求 / Related requirements**

- MOD-ZONE-01 · 部署区域筛选 / Deployment region filter [口径联动 / Related behavior]：筛选可按大区聚合，但卡片仍需显示具体部署区域。 / Filters may aggregate by geography while cards retain the actual deployment region.

### MDL-PROTOCOL-01 · 选择厂商接口协议 / Choose the provider API family

表单配置 / Form field

**配置项说明 / Configuration**

确定商业端点采用哪类请求封装与鉴权头，避免将一种厂商的请求送到另一类接口。

Choose the request family and authentication headers for the commercial endpoint to avoid cross-protocol requests.

**输入校验与联动规则 / Validation and dependencies**

切换预设协议相应更新建议地址；自定义接口要求填写实际地址。切换后须重新检查连接。

Switching a preset refreshes the suggested address; custom protocols require an explicit URL. Revalidate after a change.

**写入字段定义 / Stored field**

保存协议名称，与实际端点地址和响应解码配置配套使用，不能仅凭域名猜测鉴权头。

Persist the API family alongside the endpoint and decoding settings. Do not infer authentication headers solely from a hostname.

**关联需求 / Related requirements**

- MDL-ENDPOINT-01 · 指定商业推理端点地址 / Specify a commercial inference endpoint [口径联动 / Related behavior]：协议决定如何调用，但真正接收请求的地址须另行登记。 / Protocol controls how to call; the actual receiving address is registered separately.

### MDL-ENDPOINT-01 · 指定商业推理端点地址 / Specify a commercial inference endpoint

表单配置 / Form field

**配置项说明 / Configuration**

让连接绑定到明确的外部推理服务路径，供调用前检查数据将送往何处。

Bind to an explicit external inference path so operators can inspect where data will be sent.

**输入校验与联动规则 / Validation and dependencies**

商业接口只接受 HTTPS；拒绝带用户名、密码、查询串或片段的地址。凭据必须在单独的受保护字段提供。

Require HTTPS and reject embedded credentials, query strings and fragments. Supply credentials separately in the protected field.

**写入字段定义 / Stored field**

随连接修订保存规范化地址；提交作业时固定所用连接修订，不能事后将已执行调用归属到其他端点。

Save the normalized address with the connection revision. Pin jobs to the revision used so completed calls cannot be reassigned to another endpoint.

**关联需求 / Related requirements**

- MDL-KEY-01 · 提供商业接口凭据 / Supply commercial API credentials [口径联动 / Related behavior]：鉴权引用与地址分开，避免密钥出现在路径或请求预览。 / Keeping authentication separate prevents credentials from appearing in the address or preview.

### MDL-KEY-01 · 提供商业接口凭据 / Supply commercial API credentials

表单配置 / Form field

**配置项说明 / Configuration**

允许推理服务代表空间向选定提供方鉴权，无须让每位作业发起者看到密钥。

Let the workspace authenticate to its provider without exposing the credential to each job submitter.

**输入校验与联动规则 / Validation and dependencies**

商业模式必填，支持输入密钥或密钥库引用，遮蔽录入内容。协议草稿、复制示例和测试回执均不能包含明文。

Require a masked secret or vault reference in commercial mode. Exclude plaintext from protocol drafts, copied examples and check receipts.

**写入字段定义 / Stored field**

业务记录保存凭据引用；读取连接仅返回脱敏提示。更换凭据后必须用新引用重新验证连接。

Keep a secret reference on the business record. Return only masked credential information when reading and revalidate after rotation.

**关联需求 / Related requirements**

- MDL-ENDPOINT-01 · 指定商业推理端点地址 / Specify a commercial inference endpoint [口径联动 / Related behavior]：只有在已核对的端点上才可使用该连接凭据。 / Use the connection credential only at the verified endpoint.

### MDL-THROTTLE-01 · 设置每秒请求上限 / Limit requests per second

表单配置 / Form field

**配置项说明 / Configuration**

将平台对供应商的请求速率限制在连接配额内，防止大批量预标注挤占端点。

Keep platform traffic within the connection quota so large pre-labeling jobs do not saturate the endpoint.

**输入校验与联动规则 / Validation and dependencies**

以每秒请求数录入正整数；不接受零、负数或小数。单个请求包含的样本数不计作多个请求。

Require a positive integer in requests per second. Reject zero, negatives and fractions. Multiple samples in one request still constitute one request.

**写入字段定义 / Stored field**

在连接限流配置保存每秒请求数，调度时对使用该连接的并发作业共用额度。

Store the rate on the connection and share that limit across jobs using the same connection.

**关联需求 / Related requirements**

- MDL-TIMEOUT-01 · 设置请求超时秒数 / Set request timeout in seconds [口径联动 / Related behavior]：速率控制发起频次，已发请求的等待时长另行限定。 / Rate limits govern dispatch frequency; response wait time is a separate setting.

### MDL-TIMEOUT-01 · 设置请求超时秒数 / Set request timeout in seconds

表单配置 / Form field

**配置项说明 / Configuration**

限制单次推理等待时间，避免一个无响应的端点长期占用执行位。

Bound the wait for a single inference response so a silent endpoint does not indefinitely occupy an execution slot.

**输入校验与联动规则 / Validation and dependencies**

单位为秒，必须是正整数；达到时限仍无有效响应应记录超时，不作为正常空结果。

Use positive integer seconds. If there is no valid response by the deadline, record a timeout rather than a valid empty result.

**写入字段定义 / Stored field**

在连接修订上保存超时值，每次调用按当时修订执行；超时记录保留作业与输入标识供复核。

Persist the deadline on the revision used for invocation. Associate timeout outcomes with job and input identities for review.

**关联需求 / Related requirements**

- RUN-COUNT-04 · 推理失败 / Failed inference [口径联动 / Related behavior]：调用超时属于失败输入，不应混入成功但无目标的计数。 / A timed-out input belongs in failures rather than successful zero-object responses.

### MDL-PRICE-01 · 登记每千次请求参考单价 / Register a reference price per thousand requests

表单配置 / Form field

**配置项说明 / Configuration**

为商业连接的批量调用提供美元预算依据，使操作者能估算请求数带来的费用。

Give operators a USD estimate for commercial batch usage based on request volume.

**输入校验与联动规则 / Validation and dependencies**

接受非负数字，零表示声明免费，空值不等于零。标尺为每千次请求，不得与每千词元或每张图片价格混用。

Accept a nonnegative amount. Zero means explicitly free; blank is not zero. Do not mix the per-thousand-request unit with token or image pricing.

**写入字段定义 / Stored field**

保存金额、美元币种与计价单位；预估金额为预期请求数除以一千再乘参考单价，不充当实际账单。

Persist amount, USD currency and unit. Estimate cost as expected requests divided by one thousand times the reference price; this is not an invoice.

**关联需求 / Related requirements**

- MDL-THROTTLE-01 · 设置每秒请求上限 / Limit requests per second [口径联动 / Related behavior]：限速影响执行时长，不能以每秒速率替代计费请求总数。 / Rate affects duration and must not substitute for total billable requests.

### MDL-SERVER-01 · 定位已有推理服务器 / Locate an existing inference server

表单配置 / Form field

**配置项说明 / Configuration**

将已有推理服务接入工作空间，无需复制模型权重或新购算力。

Connect an existing inference service without copying its weights or provisioning new compute.

**输入校验与联动规则 / Validation and dependencies**

接受完整 HTTP 或 HTTPS 地址，禁止内嵌凭证、查询或片段；严格内网部署只接受组织允许的内网端点。

Require an HTTP or HTTPS address without credentials, query or fragment. Under strict private deployment accept only organizationally approved internal endpoints.

**写入字段定义 / Stored field**

保存服务器地址与运行框架，探测及正式调用均使用获准网络范围，不把内网地址当作商业公网地址。

Record the server address and runtime. Run checks and inference within the allowed network scope; do not treat an internal host as a public commercial API.

**关联需求 / Related requirements**

- MDL-HEALTH-01 · 指定服务器健康检查路径 / Specify the server health path [口径联动 / Related behavior]：健康检查路径需相对于该服务器验证。 / Validate the health path against this registered server.

### MDL-RUNTIME-01 · 声明已有服务的推理框架 / Declare the inference runtime

表单配置 / Form field

**配置项说明 / Configuration**

区分提供端点的推理框架，便于维护人员核对部署能力与协议配置。

Identify the inference runtime so maintainers can check deployment capabilities against protocol settings.

**输入校验与联动规则 / Validation and dependencies**

从可选框架或自定义 HTTP 服务中选择；切换意味着先前探测不再有效，并不自动在客户服务器安装软件。

Choose a supported runtime or custom HTTP. A change invalidates the previous check and does not install software on a customer server.

**写入字段定义 / Stored field**

保存部署框架名称，配合服务器地址解释运行环境；实际请求仍以验证通过的协议配置为准。

Store the runtime name alongside the server address. Construct actual requests using the validated protocol configuration.

**关联需求 / Related requirements**

- MDL-SERVER-01 · 定位已有推理服务器 / Locate an existing inference server [上游数据 / Data source]：框架描述的正是该地址承接的推理服务。 / The runtime describes the inference service at that address.

### MDL-HEALTH-01 · 指定服务器健康检查路径 / Specify the server health path

表单配置 / Form field

**配置项说明 / Configuration**

探测已有服务器是否可用，同时避免把存活检查误当成一次正式业务推理。

Probe the existing server for availability without treating a liveness check as business inference.

**输入校验与联动规则 / Validation and dependencies**

使用以斜杠开头的相对路径，允许路径段、字母数字、下划线和短横线；不接受另一主机或含凭据地址。

Require a slash-prefixed path using ordinary path segments, alphanumerics, underscores and hyphens. Reject a second host or credential-bearing URL.

**写入字段定义 / Stored field**

保存相对路径，探测时结合当前服务器地址记录健康结果与时间。健康通过仍需检查实际响应契约。

Store the relative path and use it with the server address to record health status and check time. Liveness does not prove response compatibility.

**关联需求 / Related requirements**

- MDL-SERVER-01 · 定位已有推理服务器 / Locate an existing inference server [口径联动 / Related behavior]：修改服务器地址后必须重新检查同一路径。 / Recheck the health path after changing the server address.

### MDL-PRIVATEKEY-01 · 提供内网服务鉴权引用 / Supply private server authentication

表单配置 / Form field

**配置项说明 / Configuration**

当客户内网服务要求额外鉴权时提供调用凭据；无需应用层密钥的服务可留空。

Provide application credentials if the customer’s internal service requires them. Leave empty if no such credential is needed.

**输入校验与联动规则 / Validation and dependencies**

遮蔽输入，不放入启动命令或协议草稿。由服务端验证是否满足该部署实际鉴权要求，而非强制所有私有服务共用一把密钥。

Mask input and exclude it from launch commands and drafts. Validate against the actual deployment policy instead of requiring one common secret for all private services.

**写入字段定义 / Stored field**

将内网端点与可空的密钥库引用关联；切换接入形态不把内网凭据转发给商业服务方。

Associate the private endpoint with a nullable vault reference. Switching modes must never forward a private credential to a commercial provider.

**关联需求 / Related requirements**

- MDL-SERVER-01 · 定位已有推理服务器 / Locate an existing inference server [口径联动 / Related behavior]：内网凭据仅用于其所属的已配置服务器。 / Use the private credential only with its associated server.

### MDL-BATCH-01 · 限制服务器单批输入数 / Limit inputs per inference batch

表单配置 / Form field

**配置项说明 / Configuration**

避免一次向客户服务器发送超过其显存或服务配置可承受的样本数。

Avoid sending more samples in one request than the customer server can accommodate.

**输入校验与联动规则 / Validation and dependencies**

输入正整数，最小为一；批内不足上限时按实际条数发出，不为凑数复制样本。

Require an integer of at least one. Send the actual remaining inputs for a short final batch without padding with duplicate samples.

**写入字段定义 / Stored field**

保存单批最大输入数，供调度拆分清单；每条输出仍需对应原始输入标识。

Store the maximum input count per batch for scheduling. Each output still needs its original input identity.

**关联需求 / Related requirements**

- MDL-SERVER-01 · 定位已有推理服务器 / Locate an existing inference server [上游数据 / Data source]：批大小应以该服务器可承受的容量为准。 / Size batches to the capability of the chosen server.

### MDL-WEIGHTS-01 · 选择托管权重来源 / Choose a hosted weight source

表单配置 / Form field

**配置项说明 / Configuration**

区分从平台权重库部署和从客户已授权存储路径加载，明确读取权重所需的权限。

Distinguish platform catalog weights from customer storage and identify the permissions needed to read them.

**输入校验与联动规则 / Validation and dependencies**

两种来源互斥；改选后必须按新来源校验权重标识，不能把目录别名当作对象存储路径使用。

Choose one source. Revalidate the weight reference after switching; a catalog identifier is not an object-storage path.

**写入字段定义 / Stored field**

在部署配置保存来源类型和对应标识。切换来源只修改准备中的部署，不移动客户对象。

Store the source type with its reference on deployment configuration. Changing source does not move customer objects.

**关联需求 / Related requirements**

- MDL-WEIGHTS-02 · 定位部署所需权重 / Locate deployment weights [口径联动 / Related behavior]：来源决定后续字段填写权重标识还是存储路径。 / The source determines whether the next field expects a catalog identifier or a storage path.

### MDL-WEIGHTS-02 · 定位部署所需权重 / Locate deployment weights

表单配置 / Form field

**配置项说明 / Configuration**

以明确的库内标识或对象存储路径指定实际待加载的模型权重。

Identify the precise model weights to load by catalog identifier or object-storage location.

**输入校验与联动规则 / Validation and dependencies**

权重不可为空；客户来源必须提供包含桶和对象位置的 S3 路径，并有读取权限。检查失败时保留输入，不启动实例。

Require a nonempty reference. Customer storage requires an S3 path identifying bucket and object location plus read access. Preserve input and do not launch on failure.

**写入字段定义 / Stored field**

将经验证的权重引用与部署修订关联；后续新部署替换权重不应更改旧修订的溯源。

Associate the verified weight reference with the deployment revision. Later weight changes must not rewrite prior revision provenance.

**关联需求 / Related requirements**

- MDL-WEIGHTS-01 · 选择托管权重来源 / Choose a hosted weight source [上游数据 / Data source]：验证路径的规则来自所选权重来源。 / Interpret and validate this reference according to its selected source.

### MDL-GPU-01 · 选择托管计算实例规格 / Select the hosted accelerator type

表单配置 / Form field

**配置项说明 / Configuration**

选定承载权重的加速卡规格，判断显存及每小时计算费用是否满足部署要求。

Choose an accelerator profile and assess whether memory and hourly cost fit the deployment.

**输入校验与联动规则 / Validation and dependencies**

只提供平台可分配的型号；改选同步刷新显存、吞吐和费用估算，尚不分配实例或产生计费。

Offer allocatable profiles. Refresh memory, throughput and cost estimates on change without provisioning or billing at selection time.

**写入字段定义 / Stored field**

保存计算规格标识，实例申请时结合副本数检查账户配额与区域容量。

Persist the compute profile identifier and check account quota and regional capacity with replica count when provisioning.

**关联需求 / Related requirements**

- MDL-REPLICA-01 · 配置托管副本数 / Configure hosted replicas [口径联动 / Related behavior]：部署时申请的计算资源由单机规格与副本数共同决定。 / Requested resources depend on both accelerator profile and replica count.

### MDL-REPLICA-01 · 配置托管副本数 / Configure hosted replicas

表单配置 / Form field

**配置项说明 / Configuration**

指定要承载同时推理流量的实例数量，让资源估算随部署规模变化。

Set how many serving instances should handle concurrent traffic and size estimates accordingly.

**输入校验与联动规则 / Validation and dependencies**

接受一至八的整数；拒绝空值、小数与越界数量。费用估算以单副本小时费乘副本数，不能当作实际吞吐承诺。

Require an integer between one and eight inclusive. Reject missing, fractional and out-of-range values. Multiply per-replica hourly price by count without promising measured throughput.

**写入字段定义 / Stored field**

保存期望副本数，由部署服务记录实际就绪数；资源不足时不能把期望值显示为已就绪实例。

Store the desired replica count separately from actual ready replicas. Insufficient capacity must not appear as a ready deployment.

**关联需求 / Related requirements**

- MDL-GPU-01 · 选择托管计算实例规格 / Select the hosted accelerator type [上游数据 / Data source]：每个副本使用所选择的计算规格。 / Each requested replica uses the selected compute profile.

### MDL-IDLE-01 · 配置空闲缩容等待时间 / Set the idle scale-to-zero delay

表单配置 / Form field

**配置项说明 / Configuration**

在没有请求时释放托管资源，同时让用户理解下次调用可能需等待启动。

Release hosted resources when there is no traffic while making the next request’s possible cold start understandable.

**输入校验与联动规则 / Validation and dependencies**

以分钟输入至少一的整数。等待期间若接到请求则重新计时；正在处理的请求不应因空闲策略而中断。

Accept whole minutes of at least one. Reset the timer on new traffic and do not interrupt an in-flight request under idle policy.

**写入字段定义 / Stored field**

在部署策略中保存空闲等待分钟；缩容保留权重引用和连接标识，以便之后恢复服务。

Persist the idle delay in deployment policy. Scaling to zero retains the weight reference and connection identity for later restart.

**关联需求 / Related requirements**

- MDL-REPLICA-01 · 配置托管副本数 / Configure hosted replicas [口径联动 / Related behavior]：缩至零释放实际副本，不等于删除期望部署配置。 / Scaling actual replicas to zero does not delete the desired deployment configuration.

### MDL-CAPS-02 · 声明连接支持的任务集合 / Declare supported endpoint tasks

表单配置 / Form field

**配置项说明 / Configuration**

指定这个端点真正能执行哪些标准任务，供预标注、向量索引等业务选择兼容服务。

Declare standard tasks the endpoint can actually perform so pre-labeling, embedding and other jobs select compatible services.

**输入校验与联动规则 / Validation and dependencies**

允许多选，至少一项；仅列平台已开放的能力。切换通信协议后必须重新确认默认能力是否符合端点。

Allow multiple tasks and require at least one. Offer supported platform capabilities only and reconsider defaults after a driver change.

**写入字段定义 / Stored field**

在连接修订持久化 supported_tasks，与输入模态和实际响应校验结果联合约束可执行作业。

Persist supported_tasks on the connection revision and enforce it together with input modalities and validated response behavior.

**关联需求 / Related requirements**

- MDL-TASK-01 · 选择模型的主要任务分类 / Set the primary model task [口径联动 / Related behavior]：能力集合不同于目录中的单一主分类。 / The supported set is distinct from the single primary catalog classification.

### MDL-INTAKE-01 · 接入商业模型接口 / Connect a commercial model API

入口动作 / Entry action

**功能说明 / Purpose**

将已有供应商账号授权的推理接口登记给工作空间使用，不要求自行部署权重。

Register a provider API authorized for the workspace without deploying model weights.

**入口状态与点击交互 / Availability and activation**

切换到服务方、区域、端点和凭据表单，重置之前的校验回执。严格内网空间不提供该模式。

Show provider, region, endpoint and credentials and invalidate the previous check. Do not offer this mode in strict internal workspaces.

**关联需求 / Related requirements**

- MDL-ENDPOINT-01 · 指定商业推理端点地址 / Specify a commercial inference endpoint [触发目标 / Opens]：必须先定位商业端点才能验证供应商连接。 / Select the commercial endpoint before validating the provider connection.

### MDL-INTAKE-02 · 选择部署服务器接入 / Choose a deployment-backed connection

入口动作 / Entry action

**功能说明 / Purpose**

使用组织已有的推理服务，或在有算力配额时申请平台托管部署。

Use an existing organizational inference service or request a platform-managed deployment when capacity is available.

**入口状态与点击交互 / Availability and activation**

从商业模式切入时先展示已有服务器；只展示部署策略允许的子模式，不沿用商业端点的校验结论。

When switching from a commercial API start with an existing server. Show permitted deployment options only and discard commercial check results.

**关联需求 / Related requirements**

- MDL-INTAKE-03 · 连接已部署的推理服务器 / Use an already deployed server [触发目标 / Opens]：已有服务器接入不需要申请新的算力实例。 / Connecting an existing server does not require provisioning new compute.

### MDL-INTAKE-03 · 连接已部署的推理服务器 / Use an already deployed server

入口动作 / Entry action

**功能说明 / Purpose**

让维护者接入已有运行时，通过服务地址和健康路径确认可调用状态。

Connect a running service and verify availability through its address and health path.

**入口状态与点击交互 / Availability and activation**

选择后只展示服务器地址、框架、健康路径、鉴权和批大小；不使用托管权重或副本配置。

Show server address, runtime, health path, authentication and batch size. Do not provision hosted weights or replicas for this mode.

**关联需求 / Related requirements**

- MDL-SERVER-01 · 定位已有推理服务器 / Locate an existing inference server [触发目标 / Opens]：通过所填地址才能定位已部署服务。 / The supplied address locates the already deployed service.

### MDL-INTAKE-04 · 配置平台托管的模型部署 / Configure platform-hosted deployment

入口动作 / Entry action

**功能说明 / Purpose**

在没有现成服务器时，以已授权权重和计算资源构建受管推理端点。

Prepare a managed inference endpoint from authorized weights and compute when no server is already available.

**入口状态与点击交互 / Availability and activation**

只在空间开放托管部署时显示；切换后要求选择权重、实例、副本和缩容策略。选择页签本身不申请资源。

Offer only where hosted deployment is enabled. Request weights, instance, replicas and scaling policy. Opening the tab reserves no capacity.

**关联需求 / Related requirements**

- MDL-WEIGHTS-01 · 选择托管权重来源 / Choose a hosted weight source [触发目标 / Opens]：托管部署首先需要确定可读取的权重来源。 / Hosted deployment begins with an authorized source of model weights.

### MDL-DRIVER-01 · 指定通信协议驱动 / Select the inference protocol driver

表单配置 / Form field

**配置项说明 / Configuration**

确定平台怎样发送输入、接收同步或异步结果并解析响应，避免把看似成功的回执误读为标注。

Determine how to send inputs, receive synchronous or asynchronous results and decode them without mistaking transport success for valid annotations.

**输入校验与联动规则 / Validation and dependencies**

更换驱动时带入相应的输出类型、任务和输入模态默认值，并清除旧响应样例和已验证状态。

On driver change seed appropriate output, task and input modality defaults and clear the previous response sample and validation.

**写入字段定义 / Stored field**

将驱动标识保存在连接修订。已在执行的任务继续按原修订解码，不能因维护者改选而更改历史结果。

Store the driver identifier on the revision. Running jobs continue decoding with their original revision to preserve output meaning.

**关联需求 / Related requirements**

- MDL-ADAPTER-01 · 配置响应适配类型 / Select the response adapter type [口径联动 / Related behavior]：驱动确定传输方式，适配器确定要解析出的业务结果形态。 / The driver specifies transport while the adapter specifies the business output shape.

### MDL-ADAPTER-01 · 配置响应适配类型 / Select the response adapter type

表单配置 / Form field

**配置项说明 / Configuration**

把服务响应解释为分类、二维框、多边形、时间段、文档块、分值、文本或向量，供下游按正确类型消费。

Interpret provider output as classifications, boxes, masks, segments, document blocks, scores, text or vectors for downstream consumers.

**输入校验与联动规则 / Validation and dependencies**

变更输出类型后必须重新验证最小响应；响应缺少对应类型的关键字段时阻止启用。

Revalidate a minimal response after changing output type. Block activation when required fields for that type are missing.

**写入字段定义 / Stored field**

保存适配类型标识及握手验证的输出形态，后续任务按固定修订读写对应结果列。

Persist the adapter identifier and validated output shape. Jobs write the corresponding result column against a pinned revision.

**关联需求 / Related requirements**

- MDL-SAMPLE-02 · 校验最小响应内容 / Validate the minimal response payload [上游数据 / Data source]：响应样例用于检验能否解析为选定结构。 / The sample response tests whether the selected structure can be decoded.

### MDL-STREAM-01 · 启用流式响应解析 / Enable streamed response parsing

表单配置 / Form field

**配置项说明 / Configuration**

让支持流式输出的文本服务按增量片段返回，而非要求一次交付完整回复。

Allow capable text services to return incremental chunks instead of a single complete response.

**输入校验与联动规则 / Validation and dependencies**

只在支持流式的驱动中展示。测试必须确认分段可按顺序拼合，连接中断不能标为完整结果。

Offer only for a compatible driver. Verify ordered reassembly of chunks and never mark an interrupted stream complete.

**写入字段定义 / Stored field**

将流式开关保存到协议修订，请求时采用相应响应读取方式，最终仍输出一份可追溯的结果。

Store the flag on the protocol revision. Select the corresponding response reader and produce one traceable final result.

**关联需求 / Related requirements**

- MDL-DRIVER-01 · 指定通信协议驱动 / Select the inference protocol driver [上游数据 / Data source]：只有支持流式读回的通信驱动可启用这个选项。 / Only drivers supporting streamed reads may enable this option.

### MDL-CAPS-01 · 展开任务与输入模态声明 / Inspect declared tasks and input modalities

入口动作 / Entry action

**功能说明 / Purpose**

在接入时核对模型宣称能做什么、可以接收哪些素材，使能力配置可审查。

Review what tasks the endpoint claims to perform and which media it accepts during registration.

**入口状态与点击交互 / Availability and activation**

展开提供两组独立多选：任务集合和输入模态。收起保留选项；勾选任务不能自动证明该服务接收所有模态。

Expand separate task and input modality selections. Collapsing retains choices; selecting a task does not imply support for all input media.

**关联需求 / Related requirements**

- MDL-CAPS-02 · 声明连接支持的任务集合 / Declare supported endpoint tasks [触发目标 / Opens]：可在这里核对并修改标准任务集合。 / Use this disclosure to inspect and change the supported task set.

### MDL-CAPS-03 · 声明连接可接收的输入模态 / Declare accepted input modalities

表单配置 / Form field

**配置项说明 / Configuration**

标明可发送图像、音频、文本、文档或视频中的哪些材料，防止向纯文本端点派发音频。

Specify which images, audio, text, documents or video may be sent so audio is not dispatched to a text-only endpoint.

**输入校验与联动规则 / Validation and dependencies**

允许多选且至少一项；与支持任务分别维护。改变模态后旧协议校验不能继续作为启用依据。

Allow multiple modalities with at least one required, independent of supported tasks. A change invalidates the previous protocol check.

**写入字段定义 / Stored field**

将模态集合写入连接修订，作业提交时逐项验证输入材料是否被允许。

Persist the accepted set on the connection revision and validate every input material against it at job submission.

**关联需求 / Related requirements**

- MDL-CAPS-02 · 声明连接支持的任务集合 / Declare supported endpoint tasks [口径联动 / Related behavior]：作业需同时满足任务与输入模态两项约束。 / Jobs must satisfy both task and input modality constraints.

### MDL-SAMPLE-01 · 查看最小请求与响应样例 / Inspect a minimal request and response

入口动作 / Entry action

**功能说明 / Purpose**

让接入者在启用前看清驱动所需请求结构以及响应如何被检验。

Show operators the request structure expected by the driver and how the response will be checked before activation.

**入口状态与点击交互 / Availability and activation**

展开可读的请求样例和可编辑的最小响应；仅打开预览不会向端点发送数据，也不记录一次推理。

Expand the example request and editable minimal response. Opening the preview sends no data and creates no inference run.

**关联需求 / Related requirements**

- MDL-SAMPLE-02 · 校验最小响应内容 / Validate the minimal response payload [触发目标 / Opens]：可在预览中录入该驱动实际要解析的响应。 / Within the preview supply the response the driver should decode.

### MDL-SAMPLE-02 · 校验最小响应内容 / Validate the minimal response payload

表单配置 / Form field

**配置项说明 / Configuration**

以一份最小响应验证返回结构能否映射为所声明的结果，避免错误连接被选入生产任务。

Check whether a minimal response maps to the declared output before a misconfigured endpoint is used by jobs.

**输入校验与联动规则 / Validation and dependencies**

可替换预置响应进行检查；不合法的序列化内容、缺少必填键或向量维度不符均须报告，不产生业务样本标注。

Allow replacement of the sample response. Report malformed serialization, missing required keys or dimension mismatch without creating sample annotations.

**写入字段定义 / Stored field**

把验证得到的结果类型、时间及维度等摘要附在配置修订上；样例不作为正式推理产物。

Attach validation outcome, time and applicable dimensions to the revision. Do not store the sample as production inference output.

**关联需求 / Related requirements**

- MDL-ADAPTER-01 · 配置响应适配类型 / Select the response adapter type [上游数据 / Data source]：校验须依据选定适配类型解释这些内容。 / Validate the response against the selected adapter type.

### MDL-BOUNDARY-01 · 限制外部端点可接收的数据集 / Restrict datasets sent to external inference

表单配置 / Form field

**配置项说明 / Configuration**

避免在使用商业服务策展时将未经允许的私有样本发送到组织外部。

Prevent unapproved private samples from being sent outside the organization during commercial curation.

**输入校验与联动规则 / Validation and dependencies**

默认只允许公开或已脱敏数据集。启用限制时，试跑和全量调用执行同一检查，不因样本量少而豁免。

Default to public or de-identified datasets. Apply the same check to trials and full runs; small samples do not bypass it.

**写入字段定义 / Stored field**

在商业连接保存 restricted 策略，执行时读取实际数据集访问或脱敏状态。取消此额外限制不授予新的数据集权限。

Store the restricted policy on the commercial connection. Check actual dataset access or de-identification state at execution; removing the extra restriction grants no dataset rights.

**关联需求 / Related requirements**

- MDL-ENDPOINT-01 · 指定商业推理端点地址 / Specify a commercial inference endpoint [口径联动 / Related behavior]：边界检查在向所登记外部端点发送样本之前执行。 / Enforce the boundary before sending samples to the registered external endpoint.

### MDL-EXAMPLE-01 · 预览外部接口调用方式 / Preview the external API invocation

入口动作 / Entry action

**功能说明 / Purpose**

让接入者核对 URL、鉴权头及请求体是否与供应商约定一致。

Let the integrator inspect the URL, authorization header and payload shape against the provider contract.

**入口状态与点击交互 / Availability and activation**

打开只读的命令与调用预览，按所选协议展示鉴权占位符；绝不插入所填密钥，预览不会实际执行。

Show a read-only invocation using authentication placeholders for the selected protocol. Never insert entered secrets or execute the preview.

**关联需求 / Related requirements**

- MDL-PROTOCOL-01 · 选择厂商接口协议 / Choose the provider API family [上游数据 / Data source]：预览采用的鉴权头和请求格式由协议选择决定。 / The selected protocol determines the headers and format shown in the preview.

### MDL-TEST-01 · 验证商业接口连接 / Check a commercial API connection

入口动作 / Entry action

**功能说明 / Purpose**

启用前核对提供方、端点、凭据、限流预算和最小推理响应能否配合工作。

Check provider, endpoint, credential, rate budget and minimal inference response together before activation.

**入口状态与点击交互 / Availability and activation**

先检查必填参数和地址限制，再由服务端使用受控测试输入验证认证及响应解析；失败指明出错步骤，保留配置，不启用。

Validate required settings and endpoint restrictions first. Test authentication and response decoding server-side using controlled input. On failure identify the stage, retain settings and keep inactive.

**关联需求 / Related requirements**

- MDL-SAMPLE-02 · 校验最小响应内容 / Validate the minimal response payload [口径联动 / Related behavior]：有效的传输响应还必须通过已选输出类型的解析检查。 / A transport response must also decode as the declared output type.

### MDL-TEST-02 · 探测已有推理服务器 / Probe an existing inference server

入口动作 / Entry action

**功能说明 / Purpose**

在客户部署边界内确认服务器存活并能返回平台可解析的推理结果。

Confirm inside the customer deployment boundary that the server is healthy and can return decodable inference output.

**入口状态与点击交互 / Availability and activation**

使用登记的健康路径和所需凭据检查服务器；区分网络不可达、鉴权被拒和响应不合规。任何失败均不启用新配置。

Probe the registered health path with required authentication. Distinguish reachability, authorization and response-contract failures. Do not activate failed configuration.

**关联需求 / Related requirements**

- MDL-HEALTH-01 · 指定服务器健康检查路径 / Specify the server health path [上游数据 / Data source]：服务器存活探测路径由连接配置指定。 / The connection configuration supplies the server liveness path.

### MDL-TEST-03 · 检查托管部署资源 / Check hosted deployment resources

入口动作 / Entry action

**功能说明 / Purpose**

在占用算力前确认权重可读、资源规格有效且副本需求在可分配范围内。

Verify weight access, valid compute profile and allocatable replicas before consuming capacity.

**入口状态与点击交互 / Availability and activation**

核对来源、路径、副本和空闲策略，再检验输入输出契约。显示检查结果并使后续确认可用，资源检查本身不启动计费实例。

Check source, path, replica count and idle policy and validate the input/output contract. Report the check and enable confirmation without launching billable replicas.

**关联需求 / Related requirements**

- MDL-WEIGHTS-02 · 定位部署所需权重 / Locate deployment weights [上游数据 / Data source]：读不到指定权重时不应继续申请部署资源。 / Do not request deployment resources when the selected weights are unreadable.

### MDL-DRAFT-01 · 保存尚未生效的连接草稿 / Save an inactive connection draft

入口动作 / Entry action

**功能说明 / Purpose**

允许维护者中途保存尚未通过校验的配置，下次补全而不影响已有任务。

Let maintainers save incomplete configuration to finish later without disrupting existing jobs.

**入口状态与点击交互 / Availability and activation**

按空间与目标连接区分草稿，保存非敏感表单和协议配置，排除明文凭据；不启用、不更改当前活动修订。

Scope drafts to workspace and target connection. Save nonsensitive fields and protocol settings without raw credentials. Leave the active revision untouched.

**关联需求 / Related requirements**

- MDL-DRAFT-02 · 恢复未启用的连接草稿 / Restore an inactive connection draft [触发目标 / Opens]：以后可恢复同一目标的草稿，再进行校验。 / Restore the draft for the same target before validating it.

### MDL-DRAFT-02 · 恢复未启用的连接草稿 / Restore an inactive connection draft

入口动作 / Entry action

**功能说明 / Purpose**

继续编辑先前保存的连接形态与协议草稿，减少重复录入。

Resume the saved connection mode and protocol configuration without re-entering all settings.

**入口状态与点击交互 / Availability and activation**

只在当前空间和目标有草稿时提供入口；恢复后清除旧校验结果，缺少凭据时须重新提供，不自动接入。

Show only if a draft exists for this workspace and target. Restore with validation cleared, request any missing credentials and leave the connection inactive.

**关联需求 / Related requirements**

- MDL-DRAFT-01 · 保存尚未生效的连接草稿 / Save an inactive connection draft [上游数据 / Data source]：恢复范围不得超出原来保存草稿的空间与目标。 / Restore only within the workspace and target where the draft was saved.

### MDL-ACTIVATE-01 · 确认接入或保存模型连接修订 / Register a model or save a connection revision

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

将已验证配置登记为可选服务；更新已有连接时保留其身份和原有启停选择。

Register validated configuration as a selectable service. When editing, preserve its identity and existing enabled state.

**前置条件与完整交互规则 / Prerequisites and interaction**

只有当前这份配置校验成功才能确认；任一关键参数变更都需重新测试。提交中禁止并发重复保存，失败保留输入。

Require a successful check for this exact configuration. Retest after material changes, prevent duplicate submissions and preserve input on failure.

**数据变更与后端接口契约 / Data changes and API contract**

以空间、模型别名和预期修订提交端点、任务、协议、凭据引用及握手摘要。服务端检查管理权限、别名唯一性及修订竞争后原子登记。

Submit workspace, alias, expected revision, endpoint, capabilities, protocol, credential reference and handshake. Atomically check management rights, uniqueness and revision conflicts.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

未验证 → 不可确认；校验通过 → 可提交；冲突或失败 → 保留原修订；成功 → 清除未生效草稿，返回模型标识，旧任务继续使用原修订。

Unverified → blocked; verified → submittable; conflict or failure → prior revision retained; success → clear inactive draft and return model identity, leaving old jobs pinned.

**关联需求 / Related requirements**

- MDL-ALIAS-01 · 登记空间内的模型别名 / Assign a workspace model alias [上游数据 / Data source]：别名标识本次登记的服务，冲突不能覆盖其他模型。 / The alias identifies this registration; collisions must never overwrite another model.

### MDL-HISTORY-01 · 历史试用的模型标识 / Model identity in the trial archive

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确认这份试用材料对应哪个模型，避免把旧样例错认作当前默认路由的推理结果。

Identify the model used by archived trial material without treating an old example as output from the current default route.

**展示格式与交互表现 / Display and behavior**

完整保留模型标识及版本分隔符；历史型号未在当前目录启用，也仍可作为历史资料定位。

Retain the full model identifier and version punctuation. A historical identity can remain inspectable without being active in the current catalog.

**数据来源与计算口径 / Source and calculation**

从试用样例关联的模型记录读取，不用同一任务当前推荐的服务替换。

Read the model linked to the trial record rather than substituting the current recommendation for that task.

**关联需求 / Related requirements**

- MOD-TRIAL-01 · 打开一条历史模型试用 / Open one historical model trial [口径联动 / Related behavior]：打开历史试用须携带该行模型的身份。 / Opening an archived trial must preserve the identity on that row.

### MDL-HISTORY-02 · 历史试用的服务提供方 / Provider recorded for an archived trial

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

辨别同一模型由平台、客户内网或外部提供方提供的历史试用服务。

Distinguish historical trials served by the platform, the customer’s network or an external provider.

**展示格式与交互表现 / Display and behavior**

优先显示已登记的服务方，缺失时回显该记录的引擎说明；不以模型名字前缀补造供应商。

Prefer the recorded provider and fall back to the registered engine description. Never infer a provider from a model-name prefix.

**数据来源与计算口径 / Source and calculation**

读取这份历史服务记录的提供方或引擎字段，而非使用当前目录的部署默认值。

Use provider or engine from the historical service record, not current catalog deployment defaults.

**关联需求 / Related requirements**

- MDL-HISTORY-01 · 历史试用的模型标识 / Model identity in the trial archive [口径联动 / Related behavior]：模型标识与提供方共同帮助分辨样例使用的服务。 / The model identifier and provider help distinguish the service behind the example.

### MDL-HISTORY-03 · 历史试用支持的任务 / Tasks associated with trial examples

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在打开历史样例前说明它可用于检查哪些任务，例如检测、分割或转写。

Identify tasks covered by an archived example, such as detection, segmentation or transcription, before opening it.

**展示格式与交互表现 / Display and behavior**

一行可列多个任务，保持自然语言标签，不能把任务列表解读为已经执行了多次推理。

List multiple tasks if applicable using readable labels, without implying one inference execution for every listed task.

**数据来源与计算口径 / Source and calculation**

取历史模型能力声明中的支持任务集合，展示时翻译任务标签但不改任务身份。

Read the supported task set from the historical capability declaration. Translate labels without changing task identities.

**关联需求 / Related requirements**

- MOD-TRIAL-01 · 打开一条历史模型试用 / Open one historical model trial [口径联动 / Related behavior]：选择样例后进入的试用应与这些任务能力相符。 / The opened trial must be compatible with these declared tasks.

## 存储管理（78）

### SHL-NAV-04 · 进入空间存储 / Open workspace storage

入口动作 / Entry action

**功能说明 / Purpose**

从工作空间管理数据所在的存储资源，区分平台托管存储桶和私有部署的内网挂载。

Manage storage resources from the workspace, distinguishing hosted buckets from private network mounts.

**入口状态与点击交互 / Availability and activation**

管理身份可从侧栏进入。默认定位到存储桶入口；部署方式决定实际管理平台桶还是内网网关。打开页面不创建桶或挂载。

Expose the sidebar entry to administrators. Open the bucket landing view; the deployment determines whether it manages platform buckets or the private gateway. Navigation creates neither a bucket nor a mount.

**关联需求 / Related requirements**

- STO-BKT-01 · 存储桶已用容量 / Bucket capacity used [触发目标 / Opens]：托管存储视图允许在选择文件前先检查桶的容量情况。 / Hosted storage shows bucket capacity before the user chooses an object.

### STO-NEW-01 · 新桶名称 / New bucket name

表单配置 / Form field

**配置项说明 / Configuration**

为租户的文件根目录指定可辨认的名字，供数据集创建与存储管理选择。

Give the tenant’s file root a recognizable name for dataset configuration and storage management.

**输入校验与联动规则 / Validation and dependencies**

初始为空，未填写时不能提交。去除首尾空白后须为 1 至 64 个字符，且不能与本租户已有桶重名；冲突时保留表单与其他输入。

Start blank and disable submission without a name. Trim and require 1–64 characters; reject an existing bucket name in this tenant without losing other entered values.

**写入字段定义 / Stored field**

StorageBucket.name（非空字符串）在同一租户内唯一。根目录随桶创建，同名的子目录或其他租户的桶不构成本租户重名。

StorageBucket.name is a nonempty string unique per tenant. Create its root together with the bucket; a folder of the same name or a bucket in another tenant does not conflict.

**关联需求 / Related requirements**

- STO-NEW-02 · 桶的数据驻留区域 / Bucket data residency region [口径联动 / Related behavior]：名称与部署区域一同标识新建桶的用途，重名不会因改用其他区域而放行。 / Name uniqueness remains tenant-wide even when the requested region differs.

### STO-NEW-02 · 桶的数据驻留区域 / Bucket data residency region

表单配置 / Form field

**配置项说明 / Configuration**

指定新对象实际落地的区域，以满足数据集驻留要求。

Choose the physical region where new objects will reside to meet the dataset’s residency requirement.

**输入校验与联动规则 / Validation and dependencies**

仅从当前租户已开通的具体区域单选，不能输入任意地名。创建后区域固定；成功返回列表时按刚选的区域过滤，可立即找到新桶。

Select one provisioned region, with no free-text region names. Residency is fixed after creation. On success filter the bucket list to that region so the new bucket is visible.

**写入字段定义 / Stored field**

StorageBucket.region（必填区域标识）随创建写入。修改列表过滤器不会迁移对象或改变已存的区域。

StorageBucket.region is the required residency identifier recorded on creation. Changing a list filter neither migrates objects nor changes recorded residency.

**关联需求 / Related requirements**

- STO-NEW-01 · 新桶名称 / New bucket name [口径联动 / Related behavior]：同一租户以桶名称选定资源，再用区域确认其驻留位置。 / Within a tenant the bucket name identifies the resource and the region confirms residency.

### STO-NEW-03 · 独立容量上限 / Dedicated bucket capacity limit

表单配置 / Form field

**配置项说明 / Configuration**

决定新桶独享一个容量上限，还是从租户剩余容量中共享使用。

Choose between a dedicated bucket limit and shared use of the remaining tenant capacity.

**输入校验与联动规则 / Validation and dependencies**

可留空；填写时单位为 TB，接受有限的正数，零、负数和非数字均在提交时拦截。创建时桶内无文件，用量从零开始。

The optional input uses TB. If supplied, require a finite positive number and reject zero, negative and nonnumeric values at submission. A newly created bucket starts empty with zero usage.

**写入字段定义 / Stored field**

StorageBucket.quota_tb（可空小数）为空表示共享，不等于配额为零；非空为独立上限，以 TB 保存。

StorageBucket.quota_tb is a nullable decimal in TB. Null means shared capacity, not zero capacity; a supplied value is the dedicated limit.

**关联需求 / Related requirements**

- STO-BKT-01 · 存储桶已用容量 / Bucket capacity used [口径联动 / Related behavior]：容量指标用这里保存的独立上限或共享标志解释已用空间。 / Capacity reporting interprets used space against this limit or its shared designation.

### STO-NEW-04 · 新桶可见性 / Initial bucket visibility

表单配置 / Form field

**配置项说明 / Configuration**

为同一平台中的其他使用者指定新桶的发现范围。

Set the discoverability of a new storage bucket to other platform users.

**输入校验与联动规则 / Validation and dependencies**

默认私有，也可选平台内公开。此项描述平台内可见性，不能通过选择公开使对象获得匿名下载地址。取消创建不改变其他桶。

Default to private and offer platform-visible as the alternative. This governs platform discoverability and must not grant anonymous object downloads. Cancelling creation leaves all existing buckets unchanged.

**写入字段定义 / Stored field**

StorageBucket.visibility（枚举）取私有或平台内公开，随新桶保存；对象读取权限在下载时单独校验。

StorageBucket.visibility is private or platform-visible. Store it with the new bucket; authorize object reads separately at download time.

**关联需求 / Related requirements**

- STO-NEW-01 · 新桶名称 / New bucket name [口径联动 / Related behavior]：可见性归属于当前命名的单个桶，不是租户级默认策略。 / Visibility belongs to the named bucket rather than a tenant-wide default policy.

### STO-NEW-05 · 桶用途描述 / Bucket purpose description

表单配置 / Form field

**配置项说明 / Configuration**

让管理者注明这个桶用于哪些数据或团队，减少仅凭名称选错存储位置的可能。

Let administrators describe the intended data or team so a short bucket name is not the only selection cue.

**输入校验与联动规则 / Validation and dependencies**

初始空白，选填，最多 200 字符。说明不参与名称唯一性判断，也不改变容量或访问策略。

Start blank and allow up to 200 characters. The description is optional and has no effect on name uniqueness, capacity or access policy.

**写入字段定义 / Stored field**

StorageBucket.desc（可空文本）保存创建者提供的用途说明；空值表示未填写，不能用桶名反向生成说明。

StorageBucket.desc is optional descriptive text supplied at creation. Empty means no description; do not fabricate it from the bucket name.

**关联需求 / Related requirements**

- STO-NEW-01 · 新桶名称 / New bucket name [口径联动 / Related behavior]：两个字段用途不同：名称标识桶，说明补充用途。 / The name identifies the bucket while the description explains its intended use.

### STO-BKT-01 · 存储桶已用容量 / Bucket capacity used

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

查看选定桶消耗的存储空间，并区分独立桶配额与共享租户配额。

See how much storage a bucket consumes and whether it has a dedicated or shared quota.

**展示格式与交互表现 / Display and behavior**

详情保留两位小数并显示 TB；列表以已用量与配额并列展示。未设独立配额时明确标注共享租户配额，不能以零容量代替。

In details show TB with two decimal places. In the list show usage alongside the quota. A missing dedicated quota reads Shared Tenant Quota, never zero capacity.

**数据来源与计算口径 / Source and calculation**

StorageBucket.used_tb (decimal) 是该桶最近容量快照的已用量。StorageBucket.quota_tb (decimal|null) 是独立上限，null 表示共享；不要从文件条数推算容量。

StorageBucket.used_tb (decimal) is usage in the latest capacity snapshot. StorageBucket.quota_tb (nullable decimal) is the dedicated limit; null denotes shared quota. Do not estimate bytes from object count.

**关联需求 / Related requirements**

- STO-BKT-02 · 桶内对象数 / Objects in bucket [口径联动 / Related behavior]：对象数和容量描述同一个桶，但上传同样数量的文件可能占用完全不同的容量。 / Both describe the same bucket; equal object counts can consume very different storage.

### STO-BKT-02 · 桶内对象数 / Objects in bucket

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示当前桶内业务对象与系统对象的总数，避免把当前文件夹行数误认为整桶数量。

Count dataset and system objects across the bucket, rather than rows in the current folder.

**展示格式与交互表现 / Display and behavior**

以非负整数显示。打开子文件夹不改变整桶统计；新建空文件夹不增加文件数，上传或删除文件才改变相应计数。

Show a nonnegative integer. Entering another folder does not affect the bucket total. Empty folders do not count as files; uploading or deleting files changes the count.

**数据来源与计算口径 / Source and calculation**

按 StorageObject.key (string，桶内对象键) 计当前存在的文件对象，排除目录节点。合计包括目录树外已登记的后台对象；没有目录明细时读取桶的库存快照。

Count existing file objects by StorageObject.key (string, unique within its bucket) and exclude directory nodes. Include inventoried background objects outside the displayed tree; fall back to bucket inventory when a tree is unavailable.

**关联需求 / Related requirements**

- STO-BKT-01 · 存储桶已用容量 / Bucket capacity used [口径联动 / Related behavior]：对象数量用于盘点，判断是否逼近配额应读取已用容量。 / Use object count for inventory; consult capacity to assess quota pressure.

### STR-TAB-01 · 浏览平台存储桶 / Browse managed buckets

入口动作 / Entry action

**功能说明 / Purpose**

检查工作空间可用的物理保存位置，核对区域、容量和状态后再选择文件目录。

Inspect available storage locations and compare regions, capacity and status before entering an object directory.

**入口状态与点击交互 / Availability and activation**

切换到桶清单，按当前可见范围展示；仅浏览此页不设置数据集默认桶，也不开始上传。

Open the bucket directory within current visibility grants. Browsing does not bind a dataset or initiate an upload.

**关联需求 / Related requirements**

- STR-BUCKET-01 · 打开存储桶目录 / Open a bucket directory [触发目标 / Opens]：选择桶名称才进入该桶内的对象目录。 / Selecting a name opens the object directory for that bucket.

### STR-TAB-02 · 查看工作空间存储用量 / Inspect workspace storage usage

入口动作 / Entry action

**功能说明 / Purpose**

从单桶管理转到空间汇总，查看文件、结构化内容和临时占用分别消耗了多少容量。

Move from individual buckets to workspace totals for files, structured content and temporary storage.

**入口状态与点击交互 / Availability and activation**

切换后展示空间统计口径和明细，不因刚查看某个桶而只统计该桶，也不改变配额。

Display workspace-scoped usage and breakdowns. A previously inspected bucket does not limit the totals, and viewing usage does not change quota.

**关联需求 / Related requirements**

- STO-BKT-01 · 存储桶已用容量 / Bucket capacity used [口径联动 / Related behavior]：空间总量与单桶已用量的统计范围不同，比较时须标识范围。 / Workspace totals and individual bucket usage must be distinguished when comparing capacity.

### STR-REGION-01 · 按实际存储区域找桶 / Filter buckets by physical region

筛选与视图 / Filter or view

**功能说明 / Purpose**

寻找符合数据驻留要求的保存位置，检查指定区域内仍有哪些桶可供使用。

Find locations meeting residency requirements and inspect the buckets in a chosen region.

**选项规则与联动交互 / Options and behavior**

默认全部区域，只列工作空间已开通区域；与状态筛选同时生效。切换筛选不迁移文件，不修改桶的区域。

Default to all available regions and intersect with the state filter. Changing the filter does not migrate objects or reconfigure a bucket’s region.

**关联需求 / Related requirements**

- STR-BUCKET-02 · 桶的物理云区域 / Bucket storage region [上游数据 / Data source]：筛选值必须与桶登记的物理区域一致。 / Filter against each bucket’s registered physical region.

### STR-STATUS-01 · 按存储桶状态筛选 / Filter bucket operating state

筛选与视图 / Filter or view

**功能说明 / Purpose**

区分可继续写入的位置、已满配额和被管理员停用的桶。

Separate available destinations from buckets at quota and administratively disabled locations.

**选项规则与联动交互 / Options and behavior**

全部状态展示本区域所有可见桶；单选可用、配额已满或已停用后按状态精确匹配，不改变桶或使用中的数据集。

All states includes every visible bucket in the region. Match available, quota-full or disabled states exactly without changing destinations or existing datasets.

**关联需求 / Related requirements**

- STR-BUCKET-04 · 存储桶写入状态 / Bucket availability for writes [上游数据 / Data source]：状态列解释该桶为何出现在筛选结果中。 / The state shown on a bucket explains its inclusion in the filtered list.

### STR-BUCKET-01 · 打开存储桶目录 / Open a bucket directory

入口动作 / Entry action

**功能说明 / Purpose**

从工作空间桶清单打开指定桶，查看其资源、路径和关联数据集。

Navigate from the workspace bucket list into a specific bucket to inspect objects, paths and dataset associations.

**入口状态与点击交互 / Availability and activation**

点击名称或行内详情均打开同一桶。名称旁标明是否为默认位置；查看详情本身不改变默认值和写入权限。

The name and Details action open the same bucket. Mark the default separately; opening a directory never grants writes or changes the default.

**关联需求 / Related requirements**

- STO-BKT-02 · 桶内对象数 / Objects in bucket [口径联动 / Related behavior]：目录中的文件应归属于当前打开的桶，与清单对象数口径对应。 / Objects listed in the directory belong to the same bucket counted in the catalog.

### STR-BUCKET-02 · 桶的物理云区域 / Bucket storage region

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在选择数据保存位置前核对对象实际驻留的云区域，不以当前用户地理位置代替。

Inspect the physical storage region before choosing a destination, independently of the reader’s location.

**展示格式与交互表现 / Display and behavior**

展示具体区域名称，只读；同一桶从不同页面打开时区域保持一致。

Show the specific region as a read-only value and keep it consistent across catalog and detail views.

**数据来源与计算口径 / Source and calculation**

读取桶创建时固定的区域标识；数据集绑定桶后随该桶确定保存区域，不从账户的默认区域动态推断。

Read the immutable region identifier set at bucket creation. A bound dataset inherits that location rather than dynamically following an account preference.

**关联需求 / Related requirements**

- STO-NEW-02 · 桶的数据驻留区域 / Bucket data residency region [上游数据 / Data source]：创建时确认的驻留区域直接决定此列。 / The residency choice made at creation supplies this column.

### STR-BUCKET-03 · 桶可见性策略 / Bucket visibility policy

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对谁可以发现和使用此桶，避免把目录可见误认为文件已公开。

See the bucket discovery policy without mistaking directory visibility for public object access.

**展示格式与交互表现 / Display and behavior**

显示当前生效策略；只读列表不直接授予权限。访问具体对象仍需通过对象和数据集授权检查。

Display the effective policy without granting access from the list. Reading an object still requires applicable object and dataset permissions.

**数据来源与计算口径 / Source and calculation**

使用桶级 visibility，而非关联数据集的分享范围；调整桶可见性后刷新此列，不改写数据集分享设置。

Read bucket visibility separately from dataset sharing. Refresh this column after policy changes without rewriting associated dataset grants.

**关联需求 / Related requirements**

- STO-NEW-04 · 新桶可见性 / Initial bucket visibility [上游数据 / Data source]：新桶的初始可见性来自建立时的显式选择。 / New buckets obtain their initial policy from the creation form.

### STR-BUCKET-04 · 存储桶写入状态 / Bucket availability for writes

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断该保存位置可否接受新绑定和新对象，区分容量阻断与人工停用。

Determine whether the destination accepts new bindings and objects, distinguishing capacity restrictions from administrative suspension.

**展示格式与交互表现 / Display and behavior**

使用文字区分可用、配额已满和已停用。历史资源仍应按其访问策略查看，不能仅因停写就标记丢失。

Distinguish available, quota-full and disabled by text. Existing resources retain their own read policy; suspension alone is not data loss.

**数据来源与计算口径 / Source and calculation**

读取当前桶状态；创建绑定或上传时重新检查状态与可用配额，不能依靠列表上一次刷新的标记授权写入。

Read the current bucket state. Recheck state and capacity on binding or upload instead of authorizing a write from a cached list badge.

**关联需求 / Related requirements**

- STR-STATUS-01 · 按存储桶状态筛选 / Filter bucket operating state [口径联动 / Related behavior]：单状态筛选以这一生效状态匹配。 / State filters match the effective value displayed here.

### STR-BUCKET-05 · 桶关联的数据集数 / Datasets associated with this bucket

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

估计调整桶权限或停用时可能涉及多少数据集，不以文件数替代引用数。

Gauge the number of datasets affected by bucket access changes without substituting object count for references.

**展示格式与交互表现 / Display and behavior**

显示已知数量，零表示没有引用；统计未知时显示横线。打开详情后仍只展示当前用户有权读取的资产。

Show the known count, including zero for no references, and a dash when unavailable. Detail links remain restricted by dataset read permissions.

**数据来源与计算口径 / Source and calculation**

按桶与数据集的有效绑定统计不同数据集标识。同一数据集中的多个版本、子集或对象不重复增加该数。

Count distinct dataset identifiers with active bindings to the bucket. Multiple versions, subsets or objects from one collection do not increase it.

**关联需求 / Related requirements**

- STR-BUCKET-01 · 打开存储桶目录 / Open a bucket directory [触发目标 / Opens]：进入该桶详情后可进一步核对关联资产。 / Opening bucket details allows inspection of associated assets.

### STR-BUCKET-06 · 桶统计快照时间 / Bucket statistics timestamp

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断容量和文件量有多新，避免误把上一次统计结果当成实时值。

Assess the freshness of capacity and object counts instead of mistaking a prior snapshot for live totals.

**展示格式与交互表现 / Display and behavior**

与同次统计的容量和数量同行显示；未完成统计时不应以当前页面打开时间代替。

Display alongside capacity and count from the same snapshot. Do not substitute the page-open time when no measurement is available.

**数据来源与计算口径 / Source and calculation**

读取桶用量快照的采集时间；与对象上传时间、桶创建时间分别维护。收集新快照后同时刷新统计值与时间。

Read the usage snapshot’s collection time, separate from upload and bucket creation dates. Refresh counts and timestamp together after collection.

**关联需求 / Related requirements**

- STO-BKT-01 · 存储桶已用容量 / Bucket capacity used [口径联动 / Related behavior]：已用容量与快照时间应属于同一次采集。 / Reported usage and timestamp should come from one collection cycle.

### STR-PATH-01 · 沿路径返回上级目录 / Navigate to an ancestor folder

入口动作 / Entry action

**功能说明 / Purpose**

通过桶名和逐级目录名确认对象位置，直接回到指定上级目录查找同级对象。

Use the bucket and successive directory names to identify location and jump to an ancestor to inspect its siblings.

**入口状态与点击交互 / Availability and activation**

点击桶名回到根目录，点击路径片段只保留至该层；切换目录清空旧勾选，避免对另一目录中的文件执行批量操作。

The bucket name opens root; a segment truncates the path at that level. Clear selections when navigating to prevent cross-folder batch actions.

**关联需求 / Related requirements**

- STR-OPEN-01 · 进入所选文件夹 / Open a selected folder [口径联动 / Related behavior]：从目录行下钻后，面包屑应反映新的完整路径。 / Opening a child directory updates the full breadcrumb path.

### STR-OPEN-01 · 进入所选文件夹 / Open a selected folder

入口动作 / Entry action

**功能说明 / Purpose**

浏览一个文件夹的直接子对象；文件夹名称后的数量帮助判断其下是否还有内容。

Browse the immediate children of a folder, using the count beside its name to distinguish empty and populated folders.

**入口状态与点击交互 / Availability and activation**

点击名称或打开按钮均追加同一个目录片段并清除勾选；空文件夹也可进入，展示空目录而非保留上一级内容。

The folder name and Open append the same path segment and clear selection. Empty folders open with an empty list, not stale parent contents.

**关联需求 / Related requirements**

- STR-PATH-01 · 沿路径返回上级目录 / Navigate to an ancestor folder [口径联动 / Related behavior]：进入子目录后可通过路径返回其父级。 / After descent the path provides navigation back to the parent.

### STR-SELECT-01 · 勾选当前目录全部对象 / Select all objects in the current folder

筛选与视图 / Filter or view

**功能说明 / Purpose**

为批量下载、删除或转入导入向导形成当前目录的操作集合。

Build a current-directory selection for download, deletion or handoff to import.

**选项规则与联动交互 / Options and behavior**

勾选取当前目录下全部直接文件和文件夹，取消清空；不把其他目录的对象混入。纳入目录后的递归处理由具体操作决定。

Select all immediate files and folders or clear the selection. Exclude entries in other folders; each action determines how to handle selected folders recursively.

**关联需求 / Related requirements**

- STR-SELECT-02 · 选择一个文件或文件夹 / Select a file or folder [口径联动 / Related behavior]：逐行取消其中一个对象后即不再处于全选状态。 / Deselecting a single object clears the all-selected state.

### STR-SELECT-02 · 选择一个文件或文件夹 / Select a file or folder

筛选与视图 / Filter or view

**功能说明 / Purpose**

把单个对象纳入或移出待处理清单，同时继续查看当前路径中的其他对象。

Add or remove one directory entry from a pending action set without leaving its folder.

**选项规则与联动交互 / Options and behavior**

按对象标识判断是否已选；点击勾选框不打开详情、不进入文件夹。空文件夹可选，但不能为下载提供文件内容。

Track membership by object identifier. A checkbox does not open details or descend into a folder. Empty folders can be selected but provide no download payload.

**关联需求 / Related requirements**

- STR-DOWNLOAD-01 · 下载文件或打包选中对象 / Download a file or archive a selection [口径联动 / Related behavior]：下载前解析所选对象，勾选本身不传输文件。 / Resolve the selected entries at download time; selecting them transfers no files.

### STR-OBJECT-01 · 对象或目录名称 / Object or folder name

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在桶内区分可进入的文件夹和可检查内容的文件，辨认同名但不同目录的对象。

Distinguish navigable folders from inspectable files and identify same-name objects at different paths.

**展示格式与交互表现 / Display and behavior**

目录名带路径分隔符并附后代文件数；文件名保留扩展名并附当前状态。名称列不以显示名替代对象身份。

Suffix folder names with a separator and descendant count; retain file extensions and show file state. The label does not replace object identity.

**数据来源与计算口径 / Source and calculation**

名称取目录项末级路径，数量递归统计子树的文件，排除文件夹本身。

Use each directory entry’s final path segment. Count descendant files recursively, excluding folder entries themselves.

**关联需求 / Related requirements**

- STR-OPEN-01 · 进入所选文件夹 / Open a selected folder [口径联动 / Related behavior]：目录类型的名称打开其子清单。 / Names representing folders open their child listing.

### STR-OBJECT-02 · 对象用途与保存来源 / Object purpose and storage origin

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

解释该文件是平台保存还是对客户对象的引用，目录行则说明该目录的用途。

Identify platform-stored files versus references to customer objects and describe a folder’s purpose.

**展示格式与交互表现 / Display and behavior**

文件行显示登记的保存来源，目录行显示目录说明；两者都不据此推断可写权限。

Show the recorded storage origin for files and the purpose for folders. Neither label implies write permission.

**数据来源与计算口径 / Source and calculation**

依据目录项类型分别读取文件来源和目录说明，缺少用途时只标为目录，不猜测外部协议。

Read file origin or directory description according to entry type. With no description identify a folder as such without guessing an external protocol.

**关联需求 / Related requirements**

- STR-OBJECT-05 · 目录项关联的数据集 / Dataset associated with an entry [口径联动 / Related behavior]：来源与关联的数据集是不同信息，同一来源可服务多个数据集。 / Origin and dataset association are separate; one origin may serve several datasets.

### STR-OBJECT-03 · 目录中的对象大小 / Size of a directory entry

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让操作人预估传输或复制数据量，区别单文件与整个目录的占用。

Estimate transfer or copy volume while distinguishing one file from an entire folder.

**展示格式与交互表现 / Display and behavior**

用字节或易读单位显示；零字节文件显示零，未统计不等于零。目录值表示子树占用而非文件夹条目的大小。

Show bytes or a readable size unit. Distinguish a zero-byte file from an unmeasured value. Folder sizes represent their contents.

**数据来源与计算口径 / Source and calculation**

文件使用对象内容长度；目录使用已统计子树字节或累计已知文件大小。不得从显示名称、文件数推算字节。

Read file content length. For a directory use its measured subtree usage or known descendant byte totals, never estimates based on names or file count.

**关联需求 / Related requirements**

- STR-DOWNLOAD-01 · 下载文件或打包选中对象 / Download a file or archive a selection [口径联动 / Related behavior]：大小用于估算下载量；归档封装后体积可与原始合计不同。 / Size estimates download volume; archive framing can change the delivered byte count.

### STR-OBJECT-04 · 目录项更新时间 / Directory entry modification time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在同名文件被替换后辨认较新的对象记录，以便追查输入是否变化。

Recognize newer entries after replacement and investigate whether an input has changed.

**展示格式与交互表现 / Display and behavior**

显示目录记录的更新时间；浏览、勾选和下载不应改变该值。未知时间不借用存储桶统计时间。

Display entry modification time. Browsing, selection and download should not change it, and an unknown time must not inherit a bucket snapshot timestamp.

**数据来源与计算口径 / Source and calculation**

读取文件或目录项最近的已提交变更时间；与用户读取对象的访问时间分别记录。

Read the last committed change to the entry and keep it separate from user access times.

**关联需求 / Related requirements**

- STR-OBJECT-01 · 对象或目录名称 / Object or folder name [口径联动 / Related behavior]：该时间和名称一起定位当前目录中的对象记录。 / The time and name together describe the entry shown in the current directory.

### STR-OBJECT-05 · 目录项关联的数据集 / Dataset associated with an entry

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助操作人在复制或删除前识别此对象属于哪一组业务数据。

Identify the business dataset associated with an entry before copying or deleting it.

**展示格式与交互表现 / Display and behavior**

在有查看权限时显示已登记的数据集名称，未建立关联时显示空值；文件夹名即使与数据集同名也不能当作关联。

Show the recorded dataset name when readable and an empty value when unlinked. A matching folder name does not establish an association.

**数据来源与计算口径 / Source and calculation**

通过对象或目录项的登记关联查询可见数据集；列值不授予新的读取或管理权限。

Resolve the entry’s registered association within visible datasets. Showing an association grants no additional access or management rights.

**关联需求 / Related requirements**

- STR-BUCKET-05 · 桶关联的数据集数 / Datasets associated with this bucket [口径联动 / Related behavior]：桶级统计按数据集去重，同一数据集多行不可重复相加。 / Bucket-level counts deduplicate datasets named across directory rows.

### STR-INSPECT-01 · 查看单文件资源详情 / Inspect an individual file

入口动作 / Entry action

**功能说明 / Purpose**

在不下载整份文件的情况下核对对象位置、来源版本、长度和校验摘要。

Inspect location, source version, byte length and integrity digest without first downloading the full file.

**入口状态与点击交互 / Availability and activation**

仅文件打开资源详情；点击名称和详情均指向同一个对象标识。关闭后保留原目录和选择，文件夹则进入子目录。

Only files open resource details; the file name and Details action resolve the same identifier. Retain path and selection on close. Folders open their child list.

**关联需求 / Related requirements**

- STR-OBJECT-03 · 目录中的对象大小 / Size of a directory entry [口径联动 / Related behavior]：资源详情中的字节长度应能解释目录列表里的大小。 / The byte length in details should reconcile with the size in the directory listing.

### STR-DOWNLOAD-01 · 下载文件或打包选中对象 / Download a file or archive a selection

入口动作 / Entry action

**功能说明 / Purpose**

保留文件的原始字节用于离线交付；多个文件或包含目录的选择通过归档一次交付。

Deliver original bytes for offline use and package multiple files or folder selections into one archive.

**入口状态与点击交互 / Availability and activation**

行按钮只下载所在文件；工具栏优先下载勾选范围，未勾选时使用当前目录首个直接文件。选中目录时递归保持相对路径，无文件则禁用。

The row action downloads its file. The toolbar prefers the selection, otherwise the first immediate file. Recurse through selected folders with relative paths; disable without files.

**关联需求 / Related requirements**

- STR-SELECT-02 · 选择一个文件或文件夹 / Select a file or folder [上游数据 / Data source]：工具栏的处理范围来自当前目录勾选，不含以前访问的目录。 / The toolbar uses the current folder selection rather than previously visited locations.

### STR-MKDIR-01 · 在当前路径新建文件夹 / Start a folder at the current path

入口动作 / Entry action

**功能说明 / Purpose**

给后续上传和文件整理准备一个明确的目录层级，不要求先上传对象。

Create a directory level for future uploads and organization without requiring a first file.

**入口状态与点击交互 / Availability and activation**

只在当前桶可写时开放；打开空白名称输入，标出目标桶和父路径。取消不产生空目录项。

Require a writable bucket, open an empty name input and identify the destination bucket and parent. Cancelling creates no entry.

**关联需求 / Related requirements**

- STR-PATH-01 · 沿路径返回上级目录 / Navigate to an ancestor folder [上游数据 / Data source]：目录创建位置由当前路径决定，不能误建到上级根目录。 / The active path determines where the new directory belongs.

### STR-UPLOAD-01 · 向当前目录上传对象 / Upload objects to the current directory

入口动作 / Entry action

**功能说明 / Purpose**

允许操作者向选定的桶路径写入一个或多个文件并核对目标位置。

Let operators submit one or more files to the selected bucket path after checking the destination.

**入口状态与点击交互 / Availability and activation**

配额已满或桶已停用时不能发起写入。打开时清空此前暂选文件；相同目录和文件名表示覆盖该对象，不影响其他目录同名文件。

Block writes to a full or disabled bucket. Start with an empty staging list. A same-name upload replaces only the object at that path.

**关联需求 / Related requirements**

- STR-OBJECT-04 · 目录项更新时间 / Directory entry modification time [口径联动 / Related behavior]：覆盖成功后仅目标目录项需要更新修改时间。 / A successful replacement updates modification time on the target entry.

### STR-COPY-01 · 在当前目录复制选中文件 / Copy selected files within the current directory

入口动作 / Entry action

**功能说明 / Purpose**

在不改动原文件的前提下建立独立副本，让后续操作针对新的对象身份。

Create independent copies with new object identities while leaving original files untouched.

**入口状态与点击交互 / Availability and activation**

需可写且至少勾选一个文件；目录不参与复制。为每个副本分配未冲突的名称和新标识，按原字节生成长度和摘要。

Require write access and at least one selected file. Skip folders. Assign each copy an unused name and new identifier, deriving length and digest from the original bytes.

**关联需求 / Related requirements**

- STR-INSPECT-01 · 查看单文件资源详情 / Inspect an individual file [口径联动 / Related behavior]：复核副本时摘要应可比较，但位置和身份须与原件区分。 / Digest comparison should be possible while the copy remains distinguishable by path and identity.

### STR-DELETE-01 · 检查待删除的文件与目录 / Review files and folders for deletion

入口动作 / Entry action

**功能说明 / Purpose**

删除前确认精确范围，防止误把整个文件夹当作单个文件处理。

Review the exact deletion scope to avoid treating an entire folder as a single file.

**入口状态与点击交互 / Availability and activation**

行操作只传该对象，工具栏传当前勾选；先显示确认，再执行删除。只读归档不允许删除，取消后保留目录内容。

Pass the row entry for row actions or checked entries from the toolbar. Require confirmation, prohibit deletion in read-only archives and preserve contents on cancel.

**关联需求 / Related requirements**

- STR-DOWNLOAD-01 · 下载文件或打包选中对象 / Download a file or archive a selection [口径联动 / Related behavior]：删除前可先下载需保留的原始文件。 / Download any original files that must be retained before removal.

### STR-IMPORT-01 · 将桶内对象交给数据集导入 / Hand bucket objects to dataset import

入口动作 / Entry action

**功能说明 / Purpose**

直接从已定位的桶和目录准备导入，避免重新查找相同输入材料。

Prepare dataset ingestion from the located bucket and directory without finding the same inputs again.

**入口状态与点击交互 / Availability and activation**

传递桶、路径与勾选标识；未勾选按当前目录判断。没有文件或桶已停用时禁用，进入向导不等于已写入样本。

Pass the bucket, path and selected identifiers; use the current directory if none are selected. Disable for empty inputs or a disabled bucket. Opening the wizard writes no samples.

**关联需求 / Related requirements**

- IMP-HISTORY-01 · 打开数据集导入历史 / Open import history for this dataset [口径联动 / Related behavior]：完成向导并提交后，可在目标数据集的导入历史核对任务回执。 / After wizard submission, the target dataset’s import history gives access to the job receipt.

### STR-OBJECT-11 · 对象在桶中的位置 / Object location within the bucket

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助使用者确认详情对应的确切文件，区分不同目录下的同名对象。

Identify the exact file under inspection, distinguishing objects with the same name in different folders.

**展示格式与交互表现 / Display and behavior**

显示含桶名、当前目录和文件名的完整位置；位置不是公开下载链接，也不应包含访问密钥。

Show the bucket, current directory and object name. The location is not a public download link and must not include credentials.

**数据来源与计算口径 / Source and calculation**

由所选桶和对象键组成，根目录对象不插入空路径段。

Combine the selected bucket with its object key, omitting an empty directory segment for root objects.

**关联需求 / Related requirements**

- STR-INSPECT-01 · 查看单文件资源详情 / Inspect an individual file [上游数据 / Data source]：对象详情沿用用户从目录中打开的那一项。 / The details view uses the exact entry opened from the directory.

### STR-OBJECT-12 · 对象保存方式 / How the object is stored

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分平台直接保存的内容、只读冷归档、临时对象以及保留在客户存储的外部引用。

Distinguish platform-managed content, read-only cold archives, temporary objects and external references retained in customer storage.

**展示格式与交互表现 / Display and behavior**

按对象实际来源展示保存方式；不能根据名称后缀猜测，也不能把临时分片标为客户外部引用。

Display storage mode from the object’s source, never from its extension. A temporary part is not an external customer reference.

**数据来源与计算口径 / Source and calculation**

读取对象登记的存储来源。未识别的来源保留原标签或未知，不承诺内容已复制至平台。

Read the registered source. Preserve an unrecognized label or show unknown without claiming the platform copied the content.

**关联需求 / Related requirements**

- STR-OBJECT-20 · 从详情下载当前对象 / Download the inspected object [口径联动 / Related behavior]：下载时必须能从该保存方式所指内容读取原字节。 / Download requires access to the bytes for this storage mode.

### STR-OBJECT-13 · 对象登记的来源版本 / Registered source revision of an object

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标明这个对象来自哪次写入或哪个外部来源修订，避免把来源更新误判为原文件完好。

Identify the originating write or external revision so changes at the source are not mistaken for unchanged content.

**展示格式与交互表现 / Display and behavior**

保留登记的版本说明或可读状态；无版本记录时明确缺失，不制造默认初版。

Show the recorded revision or availability status. Indicate missing revision information rather than inventing an initial version.

**数据来源与计算口径 / Source and calculation**

读取对象自身的来源记录，区别于关联数据集版本。两者可能来自不同系统，不可互相补值。

Use the object’s own provenance, separately from a linked dataset release. They may originate in different systems and cannot fill in for one another.

**关联需求 / Related requirements**

- STR-OBJECT-15 · 关联这个对象的数据集与版本 / Dataset and release linked to this object [口径联动 / Related behavior]：数据集版本与来源版本各有不同的追溯对象。 / The dataset release and the storage source revision refer to different entities.

### STR-OBJECT-14 · 对象字节数与内容摘要 / Object byte count and content digest

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让接收方核对文件大小和内容身份，即便文件名没变也能识别字节被替换。

Verify size and content identity so a changed file can be detected even if its name has not changed.

**展示格式与交互表现 / Display and behavior**

同时显示人类可读的大小、字节总数和完整的六十四位十六进制 SHA-256。无摘要用缺失态，不用截断串冒充完整值。

Show a readable size, byte count and all 64 hexadecimal SHA-256 digits. Show missing when unavailable rather than treating a truncated string as a full digest.

**数据来源与计算口径 / Source and calculation**

优先显示本对象最新一次成功读取的实测大小与摘要，否则显示登记元数据；合法零字节不能回退为另一份非零值。

Prefer size and digest from a successful read of this object; otherwise use its registered metadata. A valid zero-byte measurement must not fall back to a nonzero size.

**关联需求 / Related requirements**

- STR-OBJECT-19 · 重新读取并校验对象字节 / Reread and verify the object bytes [上游数据 / Data source]：重新检查从实际读取的字节计算摘要，与已登记值比对。 / Readback computes a digest from actual bytes and compares it with the registered value.

### STR-OBJECT-15 · 关联这个对象的数据集与版本 / Dataset and release linked to this object

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

从存储对象追溯使用它的数据集，判断替换或删除文件可能影响哪份交付。

Trace an object to its consuming dataset to understand what delivery might be affected by replacement or removal.

**展示格式与交互表现 / Display and behavior**

只展示明确登记的数据集与版本。仅有数据集名时不附加虚构版本，没有关联时显示空态。

Show only recorded dataset and release information. Do not append a made-up release to a dataset name; show no association when none is known.

**数据来源与计算口径 / Source and calculation**

取本对象的关联记录，而不把来源版本、当前打开的数据集或普遍使用的草稿号当作引用证据。

Read the object’s association record. Neither its source revision nor the current dataset or a common draft number proves that association.

**关联需求 / Related requirements**

- STR-OBJECT-13 · 对象登记的来源版本 / Registered source revision of an object [口径联动 / Related behavior]：文件来源修订不足以证明某个数据集版本使用了该文件。 / A source file revision alone does not establish which dataset release used it.

### STR-OBJECT-16 · 对象媒体解析信息 / Media metadata for the object

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在下载前查看已有解析结果，如音频采样率与声道，或图像与视频的格式。

Inspect known metadata before downloading, such as audio sample rate and channels or image and video format.

**展示格式与交互表现 / Display and behavior**

保留已解析和待解析状态；普通清单文件没有媒体信息时显示空态，不以零分辨率或零时长替代。

Distinguish parsed from pending. Show no media metadata for an ordinary manifest rather than zero resolution or duration.

**数据来源与计算口径 / Source and calculation**

读取对象登记的解析元信息，字段是否存在由其媒体类型和解析结果决定，不能从扩展名推导数值。

Use the recorded extraction metadata. Available fields depend on media type and parsing results; do not derive numeric measurements from extensions.

**关联需求 / Related requirements**

- STR-OBJECT-17 · 对象元信息解析时间 / Media metadata extraction time [口径联动 / Related behavior]：解析内容与解析时间均应来自同一对象的解析记录。 / Media metadata and its timestamp should come from the same object parsing record.

### STR-OBJECT-17 · 对象元信息解析时间 / Media metadata extraction time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断当前显示的媒体信息是什么时候取得的，以便发现较旧的解析结果。

Identify when the displayed metadata was obtained so a reviewer can recognize stale extraction results.

**展示格式与交互表现 / Display and behavior**

只在确有记录时显示解析时间，未记录用缺失态。不能因已经解析就显示一个通用时间。

Show a parsing time only when recorded. A parsed status alone does not justify displaying a generic timestamp.

**数据来源与计算口径 / Source and calculation**

取对象解析记录的完成时刻，不用上传时间、页面打开时间或手动校验时间代替。

Read extraction completion time, not upload time, page-open time or manual verification time.

**关联需求 / Related requirements**

- STR-OBJECT-16 · 对象媒体解析信息 / Media metadata for the object [上游数据 / Data source]：时间说明的是媒体信息的解析，而不是文件摘要校验。 / The timestamp belongs to media extraction, not digest verification.

### STR-OBJECT-18 · 本次字节校验回执 / Result of the current readback check

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

解释当前对象是否真正重新读取、摘要是否与登记一致，区分未核验与已通过。

Explain whether this object was reread and whether its digest matches registration, distinguishing an unchecked file from a verified one.

**展示格式与交互表现 / Display and behavior**

分开显示尚未检查、计算中、一致、不一致、无登记摘要及读取失败。摘要不一致不能同时显示“通过”。

Distinguish not checked, computing, match, mismatch, no registered digest and read failure. A mismatch must never also be labeled verified.

**数据来源与计算口径 / Source and calculation**

回执关联本次对象、实读字节数、时间和实际摘要；若基线不存在，只说明已计算，不给出一致性结论。

Associate the receipt with the object, bytes read, time and observed digest. With no baseline, report calculation only, not a match.

**关联需求 / Related requirements**

- STR-OBJECT-19 · 重新读取并校验对象字节 / Reread and verify the object bytes [上游数据 / Data source]：只有实际发起重新读取，才会产生本次校验回执。 / The receipt requires an actual readback request for this object.

### STR-OBJECT-19 · 重新读取并校验对象字节 / Reread and verify the object bytes

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

在交付或排查来源变化前验证内容完整性，不依赖目录中原有的绿色状态。

Verify content integrity before delivery or when investigating a changed source, independently of its catalog status.

**前置条件与完整交互规则 / Prerequisites and interaction**

仅对所选具体文件重检；计算时防止重复发起。外部来源不可读时报告失败，不转用其他对象字节。

Verify the selected file alone and prevent concurrent duplicate checks. If an external source is unreadable, report failure instead of substituting another file.

**数据变更与后端接口契约 / Data changes and API contract**

读取完整字节并计算 SHA-256，记录实读长度和时间；有登记摘要时比较整串，不把实测值写回去掩盖差异。

Read all bytes, compute SHA-256 and record length and check time. Compare the full registered digest where available; never overwrite it to conceal a difference.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

未检查 → 读取与计算 → 一致、不一致或无基线；读取异常保留失败原因，可重试，不能写出通过回执。

Unchecked → read and hash → match, mismatch or no baseline. A read failure keeps a retryable reason and cannot produce a passing receipt.

**关联需求 / Related requirements**

- STR-OBJECT-18 · 本次字节校验回执 / Result of the current readback check [触发目标 / Opens]：重新检查完成后以明确结果展示回执。 / Completing a readback produces an explicit outcome in the receipt.

### STR-OBJECT-20 · 从详情下载当前对象 / Download the inspected object

入口动作 / Entry action

**功能说明 / Purpose**

领取当前所核对文件的原字节，避免误将列表选中的其他文件或文件夹一并下载。

Retrieve the bytes of the inspected file without accidentally downloading other selected files or directories.

**入口状态与点击交互 / Availability and activation**

下载以详情的对象标识为准，使用对应文件名；无法读取时提示失败。下载不修改对象、关联版本或校验基线。

Resolve the file by the details object identity and use its file name. Report a read failure. Download does not modify the object, its linked release or its registered digest.

**关联需求 / Related requirements**

- STR-OBJECT-14 · 对象字节数与内容摘要 / Object byte count and content digest [口径联动 / Related behavior]：接收方可用详情里的大小和摘要核对下载所得文件。 / Use the displayed size and digest to verify the downloaded file.

### STR-NEW-01 · 打开新建存储桶表单 / Open bucket creation

入口动作 / Entry action

**功能说明 / Purpose**

为新的数据驻留区域或独立容量管理建立专用桶。

Prepare a dedicated bucket for a residency region or a separate capacity allowance.

**入口状态与点击交互 / Availability and activation**

从桶列表进入；已有区域筛选时预填该区域，尚未提交前不会产生存储桶。

Open from the bucket directory and prefill the active region filter where applicable. No bucket exists until creation succeeds.

**关联需求 / Related requirements**

- STO-NEW-02 · 桶的数据驻留区域 / Bucket data residency region [触发目标 / Opens]：新桶建立前需确认实际保存文件的区域。 / The storage region must be reviewed before the bucket is created.

### STR-TENANT-01 · 新桶所属工作空间 / Workspace that will own the bucket

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明将承担存储管理与容量归属的空间，防止误建到其他租户。

Identify the workspace responsible for bucket management and capacity before provisioning.

**展示格式与交互表现 / Display and behavior**

只读展示当前空间名称；要为其他空间创建，必须先切换到有权管理的目标空间。

Show the current workspace read-only. Creating in another space requires switching into an authorized management context first.

**数据来源与计算口径 / Source and calculation**

取自认证会话的当前工作空间，提交时按该身份校验，不能接受表单自报任意租户。

Derive ownership from the active authenticated workspace and validate it at submission; never trust an arbitrary tenant supplied by a form.

**关联需求 / Related requirements**

- SHL-SPACE-01 · 切换当前工作空间 / Switch the active workspace [上游数据 / Data source]：当前空间决定新存储桶的目标归属。 / The active workspace determines which context owns a new bucket.

### STR-DEFAULT-01 · 将新桶设为默认目标 / Make the new bucket the default

表单配置 / Form field

**配置项说明 / Configuration**

让以后创建的数据集优先预选该存储桶，减少重复选择。

Preselect this bucket for future datasets so creators need not repeatedly choose it.

**输入校验与联动规则 / Validation and dependencies**

每个租户最多一个默认桶；勾选后在创建成功时替换旧默认，取消创建不能改变旧设置。

Allow at most one default per tenant. Replace the previous default only on successful creation; cancelling preserves it.

**写入字段定义 / Stored field**

更新桶的默认标志，不改变历史数据集的目标或搬迁已存文件。

Update the bucket default flag without migrating objects or reassigning existing dataset destinations.

**关联需求 / Related requirements**

- CAT-STORE-01 · 选择数据集默认写入位置 / Select the default write destination [口径联动 / Related behavior]：新数据集配置会读取空间内的默认桶。 / New dataset setup reads the workspace default bucket.

### STR-CREATE-01 · 提交创建存储桶 / Create the configured bucket

入口动作 / Entry action

**功能说明 / Purpose**

按已选区域、容量、可见性及默认策略为本空间登记新的空桶。

Register an empty bucket in this workspace with the selected region, capacity, visibility and default policy.

**入口状态与点击交互 / Availability and activation**

复核名称在租户内唯一且一至六十四字符，有独立配额时须为正数。成功后创建空根目录、文件数归零并切到对应区域；失败不改变原默认桶。

Check tenant uniqueness, a name length of one to 64 and a positive optional quota. On success create an empty root, report zero files and show its region. Failure preserves the previous default.

**关联需求 / Related requirements**

- STR-DEFAULT-01 · 将新桶设为默认目标 / Make the new bucket the default [口径联动 / Related behavior]：仅创建成功后才可更换默认目标。 / Default selection changes only after bucket creation succeeds.

### STR-VIS-01 · 切换现有桶的可见性 / Change bucket visibility

入口动作 / Entry action

**功能说明 / Purpose**

在私有与平台内可见之间切换桶的发现范围，明确它与数据集文件读取权的区别。

Switch bucket discoverability between private and platform-visible while preserving dataset-level file authorization.

**入口状态与点击交互 / Availability and activation**

只更新所选桶的可见性并回显生效状态。切换不公开互联网访问、不改变其他桶，也不解除数据集访问限制。

Update only the selected bucket and confirm its new visibility. Do not grant public internet access, modify other buckets or bypass dataset permissions.

**关联需求 / Related requirements**

- STR-BUCKET-03 · 桶可见性策略 / Bucket visibility policy [口径联动 / Related behavior]：可见性变更后桶列表回显新的策略。 / The bucket list reflects the updated visibility policy.

### STR-DISABLE-01 · 停用存储桶并保留归档读取 / Disable writes while retaining archived reads

入口动作 / Entry action

**功能说明 / Purpose**

暂停新文件进入某桶，在不打断已有归档读取的前提下退出写入服务。

Stop new writes to a bucket without interrupting access to its archived files.

**入口状态与点击交互 / Availability and activation**

停用后关闭其默认资格，禁止创建目录、上传和删除，历史文件仍可读可下载；此操作不删除对象。

Clear its default status and block directory creation, upload and deletion. Archived files remain readable and downloadable; disabling deletes no objects.

**关联需求 / Related requirements**

- STR-BUCKET-04 · 存储桶写入状态 / Bucket availability for writes [口径联动 / Related behavior]：目录必须展示停用后的写入状态。 / The directory must show the resulting write status.

### STR-CREDENTIAL-01 · 管理当前桶的对象访问凭证 / Manage object-access credentials for this bucket

入口动作 / Entry action

**功能说明 / Purpose**

查看受控对象访问的凭据配置，避免将桶的可见性误当成可下载凭据。

Inspect credential settings for controlled object access rather than treating bucket visibility as a download credential.

**入口状态与点击交互 / Availability and activation**

只打开所选桶的凭证窗口，清除上次显示的明文。签发凭证须另行操作，不能在打开时自动授权。

Open credential controls for this bucket only and clear previously displayed plaintext. Issuance requires a separate action.

**关联需求 / Related requirements**

- STR-VIS-01 · 切换现有桶的可见性 / Change bucket visibility [权限约束 / Access policy]：更改桶的可见性本身不发放对象访问凭证。 / Changing bucket visibility does not issue object credentials.

### STR-AUDIT-01 · 查看当前桶的对象操作审计 / Inspect object operations for this bucket

入口动作 / Entry action

**功能说明 / Purpose**

定位谁对当前桶的对象执行了操作，帮助核查写入、下载与删除。

Identify actions on objects in this bucket to review writes, downloads and deletion.

**入口状态与点击交互 / Availability and activation**

从桶详情打开记录窗口并保持目标桶，浏览审计不重复执行原操作。

Open the audit window from bucket details with the target preserved. Inspecting an event never repeats the operation.

**关联需求 / Related requirements**

- STR-DELETE-02 · 确认删除所选存储对象 / Confirm removal of selected storage objects [口径联动 / Related behavior]：确认删除后可从对象操作记录追查执行结果。 / A confirmed deletion can be traced through object operation records.

### STR-TEMP-01 · 上传暂存空间占用 / Upload staging storage usage

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

将临时上传内容占用的空间与长期保存的业务文件区分，帮助排查容量不足。

Distinguish temporary upload storage from retained business objects when investigating capacity pressure.

**展示格式与交互表现 / Display and behavior**

按容量单位展示暂存占用及保留天数；零值不表示整个桶为空。

Show staging capacity and retention days. Zero staging usage does not mean the bucket is empty.

**数据来源与计算口径 / Source and calculation**

统计当前桶暂存前缀里尚未清理的分片字节，不能用该桶文件数或全部对象字节替代。

Sum retained chunk bytes under the staging prefix in this bucket. Neither object count nor total bucket bytes is an equivalent measure.

**关联需求 / Related requirements**

- STO-BKT-01 · 存储桶已用容量 / Bucket capacity used [口径联动 / Related behavior]：暂存量用来解释总容量中的一部分。 / Staging usage explains one component of total capacity.

### STR-NAME-01 · 填写当前目录下的新文件夹名 / Name a folder in the current directory

表单配置 / Form field

**配置项说明 / Configuration**

为新建子目录提供一个目录段名称，避免把完整路径误写成文件夹名。

Specify a single child name rather than passing a complete path as the folder name.

**输入校验与联动规则 / Validation and dependencies**

必填，拒绝路径分隔符、特殊保留字符和父级跳转，检测当前目录同名对象；失败保留输入。

Require a name, reject separators, reserved characters and traversal segments, and check siblings for collisions without losing rejected input.

**写入字段定义 / Stored field**

将名称与当前桶和父目录组合，创建前不预占其他目录下的同名路径。

Resolve the name under the current bucket and parent. Identical names under other parents are independent.

**关联需求 / Related requirements**

- STR-MKDIR-02 · 确认创建桶内文件夹 / Create the named folder in the bucket [上游数据 / Data source]：目录提交使用已核验的单段名称。 / Directory creation requires the validated child name.

### STR-MKDIR-02 · 确认创建桶内文件夹 / Create the named folder in the bucket

入口动作 / Entry action

**功能说明 / Purpose**

在当前路径增加一个空子目录，为后续上传或归类文件提供目标。

Create an empty child directory at the current path for organizing subsequent uploads.

**入口状态与点击交互 / Availability and activation**

复核桶可写及名称可用后添加目录，成功关闭窗口并显示目标路径。遇到重名或停用时保持原目录内容。

Recheck writability and name availability before adding the folder. On success close and identify the path; a collision or disabled bucket leaves contents unchanged.

**关联需求 / Related requirements**

- STR-NAME-01 · 填写当前目录下的新文件夹名 / Name a folder in the current directory [上游数据 / Data source]：写入的文件夹必须来自本次通过校验的名称。 / The created folder uses the name validated for this request.

### STR-PICKFILES-01 · 选择待上传的本机文件 / Select files for bucket upload

表单配置 / Form field

**配置项说明 / Configuration**

从本机选取一个或多个文件组成当前目录的待上传清单。

Choose one or more local files to stage for the current bucket directory.

**输入校验与联动规则 / Validation and dependencies**

读取真实字节并预览文件名、大小及同路径覆盖提示；只选择文件不算已上传，读取失败须提示。

Read actual bytes and preview names, sizes and in-directory replacement warnings. Selection is not an upload; report read failures.

**写入字段定义 / Stored field**

暂存本批文件的字节、名称、媒体类型和内容摘要，确认时才更新目标目录。

Stage bytes, name, media type and digest for each file, applying changes to the directory only after confirmation.

**关联需求 / Related requirements**

- STR-UPLOAD-02 · 确认上传并按路径更新对象 / Upload staged files to their destination paths [上游数据 / Data source]：确认上传使用已经读完的待上传清单。 / Upload confirmation consumes the fully read staging list.

### STR-UPLOAD-02 · 确认上传并按路径更新对象 / Upload staged files to their destination paths

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

把已核对的文件保存到选定目录，使后续读取或下载得到该文件的实际字节。

Save reviewed files into the selected directory so later reads and downloads resolve the actual uploaded bytes.

**前置条件与完整交互规则 / Prerequisites and interaction**

要求桶可写且清单非空。仍在读文件时禁止确认，提交前复核目标目录，同名文件按该目录路径覆盖。

Require a writable bucket and nonempty list. Disable while reading files; recheck the destination and replace same-name files at that path.

**数据变更与后端接口契约 / Data changes and API contract**

登记实际字节数、媒体类型、摘要与对象更新时刻。新增文件才增加文件数，覆盖不增加条数。

Store actual size, media type, digest and modification time. Increment file count for new paths only, never for replacements.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

待上传 → 提交 → 区分新增与覆盖并刷新目录。不可写或读取失败保持原对象；下载应得到与最后成功上传一致的字节。

Staged files proceed to submission and a receipt separating new and overwritten objects. A write block or read failure preserves originals. Downloads reflect the last successful upload.

**关联需求 / Related requirements**

- STR-OBJECT-19 · 重新读取并校验对象字节 / Reread and verify the object bytes [口径联动 / Related behavior]：上传后可以通过重读字节核对内容摘要。 / A byte-level reread can verify the digest after upload.

### STR-DELETE-02 · 确认删除所选存储对象 / Confirm removal of selected storage objects

入口动作 / Entry action

**功能说明 / Purpose**

从当前桶移除已经核对的文件或目录，不把打开确认窗口误当作删除。

Remove reviewed files or folders from the active bucket, independently of opening the confirmation dialog.

**入口状态与点击交互 / Availability and activation**

仅处理确认名单，目录包含其后代；成功后清除对应选择并刷新文件数。取消确认须保留全部原对象。

Act on the confirmed list only, including descendants of selected directories. Refresh selection and counts on success; cancellation preserves the originals.

**关联需求 / Related requirements**

- STR-DELETE-01 · 检查待删除的文件与目录 / Review files and folders for deletion [上游数据 / Data source]：最终删除范围由先前展示的选择清单确定。 / The prior review establishes the exact objects to remove.

### STR-ROWACTION-01 · 对象目录的行操作 / Operations on a directory entry

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分对当前文件或目录的操作与批量工具栏中对勾选名单的操作。

Distinguish operations on one directory entry from toolbar actions on the current selection.

**展示格式与交互表现 / Display and behavior**

文件可查看详情或下载，目录可进入。删除等改写动作根据桶状态和权限决定是否可用。

Files can be inspected or downloaded and folders opened. Write actions depend on bucket state and permission.

**数据来源与计算口径 / Source and calculation**

按行内对象标识、类型和所属桶计算允许的操作，不采用上一行的文件路径。

Resolve actions from this entry’s identity, type and bucket. Never reuse the previous row’s file path.

**关联需求 / Related requirements**

- STR-INSPECT-01 · 查看单文件资源详情 / Inspect an individual file [触发目标 / Opens]：文件行可进入该对象专属的资源详情。 / A file’s inspection action opens that object’s details.

### STR-GATE-01 · 切换内网存储协议 / Switch intranet storage protocol

筛选与视图 / Filter or view

**功能说明 / Purpose**

按实际部署选择 MinIO、Ceph RGW、专有云对象存储或网络文件系统，进入相应的挂载视图。

Choose MinIO, Ceph RGW, a private-cloud object store or a network file system to inspect its mount.

**选项规则与联动交互 / Options and behavior**

切换协议返回该挂载根目录并清除上次探测回执；原挂载的目录与文件继续保留。

Switching returns to the mount root and clears the previous probe receipt. Existing folders and files on the old mount remain intact.

**关联需求 / Related requirements**

- STR-GATE-02 · 选择工作池或原位只读挂载 / Select a working pool or a read-only source [口径联动 / Related behavior]：挂载用途进一步区分同一协议的工作池与只读源。 / The mount role separates working pools from read-only sources using the same protocol.

### STR-GATE-02 · 选择工作池或原位只读挂载 / Select a working pool or a read-only source

筛选与视图 / Filter or view

**功能说明 / Purpose**

区分平台可以写入的内网工作目录和只允许原位读取的客户业务桶。

Separate the writable intranet work area from a customer source that permits in-place reads only.

**选项规则与联动交互 / Options and behavior**

切换用途回到对应根目录。只读源允许浏览与读取，不提供创建、上传、删除或写入探测。

Return to the selected root. Read-only sources permit browsing and retrieval but prohibit creation, upload, deletion and write probes.

**关联需求 / Related requirements**

- STR-GATE-03 · 验证当前挂载的访问能力 / Probe access on the current mount [权限约束 / Access policy]：自检需要按所选用途决定能否尝试写入。 / The selected role determines whether the probe may attempt a write.

### STR-GATE-03 · 验证当前挂载的访问能力 / Probe access on the current mount

入口动作 / Entry action

**功能说明 / Purpose**

在导入或写入重要文件前验证目标可读取，以及工作池是否确实具备写入权限。

Verify readability and, for a working pool, actual write access before importing or storing important files.

**入口状态与点击交互 / Availability and activation**

只读源验证枚举能力；可写池另外创建唯一临时对象并删除。输出耗时和失败环节，不得覆盖用户文件。

Check listing on read-only sources. On writable pools also create and delete a uniquely named probe. Report latency and the failing step without replacing user objects.

**关联需求 / Related requirements**

- STR-GATE-10 · 内网操作与权限自检回执 / Intranet operation and permission-test receipt [口径联动 / Related behavior]：操作完成后由诊断回执说明探测结果。 / The diagnostic receipt reports the outcome of the access test.

### STR-GATE-04 · 填写内网子目录名称 / Name an intranet subdirectory

表单配置 / Form field

**配置项说明 / Configuration**

指定要在当前挂载路径下创建的一层目录名称，避免写入相邻业务目录。

Name a single folder directly under the current mount path to avoid writing into a neighboring business directory.

**输入校验与联动规则 / Validation and dependencies**

拒绝空名、路径分隔符、点及双点。在当前父目录查重，其他路径有同名目录不构成冲突。

Reject blanks, path separators, dot and double dot. Check collisions in this parent; a namesake elsewhere is allowed.

**写入字段定义 / Stored field**

提交时组合挂载身份、父路径和目录名作为目标，输入本身不产生存储记录。

At submission, resolve the destination from mount identity, parent and folder name. Typing creates no storage record.

**关联需求 / Related requirements**

- STR-GATE-05 · 在内网工作池新建目录 / Create a folder in the intranet pool [上游数据 / Data source]：只有确认新建才把这个名字写入目录。 / Only the create action commits this name to the directory.

### STR-GATE-05 · 在内网工作池新建目录 / Create a folder in the intranet pool

入口动作 / Entry action

**功能说明 / Purpose**

为当前工作池添加空目录以组织接下来上传的文件。

Create an empty folder in the current working pool to organize subsequent uploads.

**入口状态与点击交互 / Availability and activation**

仅开放给有写权限的成员；同名时保留原对象并提示冲突，成功才刷新当前目录并清空名称。

Require write permission. Preserve existing entries on collision and report the conflict. Refresh the listing and clear the name only on success.

**关联需求 / Related requirements**

- STR-GATE-04 · 填写内网子目录名称 / Name an intranet subdirectory [上游数据 / Data source]：目标目录名来自当前父路径下的输入项。 / The folder name is supplied within the selected parent directory.

### STR-GATE-06 · 上传文件到内网目录 / Upload a file to an intranet directory

表单配置 / Form field

**配置项说明 / Configuration**

将选择的文件按原始字节保存到当前工作池路径，使后续处理可从内网读取。

Store the selected file’s original bytes in the current working pool for downstream access within the intranet.

**输入校验与联动规则 / Validation and dependencies**

仅可写挂载允许上传；用户取消不创建记录，同名已存在须提示冲突并保留原件。

Allow upload on writable mounts only. Cancellation creates no record; an existing name causes a conflict and preserves the original.

**写入字段定义 / Stored field**

记录所属空间、协议挂载、父目录、文件名及实际字节长度，将文件内容与该路径关联。

Record workspace, protocol mount, parent, file name and actual byte length, associating the content with that path.

**关联需求 / Related requirements**

- STR-GATE-08 · 内网文件字节数与目录类型 / Intranet file byte count or directory type [口径联动 / Related behavior]：上传的实际字节数作为目录列表中的大小。 / The uploaded byte length supplies the size in the directory listing.

### STR-GATE-07 · 当前内网目录的条目名称 / Entry name in the current intranet directory

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标识当前目录直接包含的文件或子目录，便于选择后续操作对象。

Identify each immediate file or folder in the current directory before choosing an action.

**展示格式与交互表现 / Display and behavior**

按条目展示实际名称；同名但位于其他挂载或其他父路径的对象不进入本列表。

Display the stored name. Exclude identically named entries from other mounts or parents.

**数据来源与计算口径 / Source and calculation**

按空间、协议、用途和精确父路径读取直接子项，不能把更深层的后代混入。

List immediate children by workspace, protocol, role and exact parent path, excluding deeper descendants.

**关联需求 / Related requirements**

- STR-GATE-01 · 切换内网存储协议 / Switch intranet storage protocol [上游数据 / Data source]：切换协议后应查新挂载内的条目。 / A protocol change selects a different namespace for listing.

### STR-GATE-08 · 内网文件字节数与目录类型 / Intranet file byte count or directory type

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分可直接下载的文件与需要进入的目录，并预先展示文件传输大小。

Distinguish downloadable files from navigable folders and expose the expected file transfer size.

**展示格式与交互表现 / Display and behavior**

文件按实际字节数展示，零字节显示为零；目录显示目录类型，不虚报累计大小。

Show actual bytes for files, including zero. Identify a folder as a directory without inventing an aggregate size.

**数据来源与计算口径 / Source and calculation**

读取对象登记的类型及内容长度，不以名称扩展名推断目录或估算传输量。

Read the stored kind and content length rather than guessing type or size from the name.

**关联需求 / Related requirements**

- STR-GATE-06 · 上传文件到内网目录 / Upload a file to an intranet directory [上游数据 / Data source]：上传完成时保存的内容长度是此列的数据来源。 / The committed upload length supplies this column.

### STR-GATE-09 · 内网条目可用操作 / Available actions for an intranet entry

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

针对当前行区分进入目录与下载文件，并说明何时可以删除。

Distinguish opening a folder from downloading a file and indicate when removal is available.

**展示格式与交互表现 / Display and behavior**

目录提供打开，文件提供原件下载；删除另行确认，仅可写挂载允许，非空目录不得直接删除。

Offer open for folders and original-byte download for files. Confirm deletion separately; require a writable mount and an empty folder.

**数据来源与计算口径 / Source and calculation**

依据所选条目类型、挂载用途和当前成员权限决定动作集合。

Derive the actions from entry kind, mount role and the current member’s permissions.

**关联需求 / Related requirements**

- STR-GATE-02 · 选择工作池或原位只读挂载 / Select a working pool or a read-only source [权限约束 / Access policy]：只读挂载必须禁止对条目执行删除。 / Read-only mounts prohibit deletion of their entries.

### STR-GATE-10 · 内网操作与权限自检回执 / Intranet operation and permission-test receipt

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明最近一次探测、创建、上传或删除是否成功，使用户能区分空目录和权限故障。

Report the latest probe, creation, upload or deletion outcome so an empty directory is distinguishable from an access failure.

**展示格式与交互表现 / Display and behavior**

操作完成后展示结果或具体冲突；探测展示耗时和读写边界。切换挂载清除旧回执。

Show the result or specific conflict after completion. Probes include elapsed time and read/write capability. Clear stale feedback on mount changes.

**数据来源与计算口径 / Source and calculation**

直接使用该次操作的返回结果，耗时按开始至结束计算；未探测不能显示通过。

Use the actual operation result and elapsed time from start to finish. Never present an untested mount as verified.

**关联需求 / Related requirements**

- STR-GATE-03 · 验证当前挂载的访问能力 / Probe access on the current mount [上游数据 / Data source]：读写自检产生带耗时的权限回执。 / The access probe produces a timed permission receipt.

### STR-STAGED-01 · 本批待上传的文件名 / File name in the pending upload

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

逐个核对哪些本机文件将写入当前目录，防止选错文件后直接提交。

Inspect which local files are waiting for upload to this folder before committing the batch.

**展示格式与交互表现 / Display and behavior**

每个候选文件单独一行，保留文件名和扩展名；移出清单后该行立即消失。

List one candidate per row with its original name and extension. Removing a candidate removes its preview row.

**数据来源与计算口径 / Source and calculation**

以已选文件的名称定位待写入对象，父路径由打开上传窗时的目标目录确定。

Use the selected file name as the destination leaf under the folder targeted when upload was opened.

**关联需求 / Related requirements**

- STR-PICKFILES-01 · 选择待上传的本机文件 / Select files for bucket upload [上游数据 / Data source]：选择文件后才有待提交的文件名可供核对。 / Selecting files supplies these names for review.

### STR-STAGED-02 · 待上传文件的字节大小 / Size of a pending upload

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在真正写入前核对单个文件的体积，使用户发现误选的大文件或空文件。

Review each file’s size before writing, including unusually large selections or an empty file.

**展示格式与交互表现 / Display and behavior**

以可读容量单位显示所选文件本身的大小；覆盖旧对象时不把旧大小累加到此值。

Display the selected file size in readable units. Replacing an object does not add its old size to this value.

**数据来源与计算口径 / Source and calculation**

按已经读取的文件内容长度换算展示单位；实际配额变动另按新旧对象大小差计算。

Format the measured content length. Compute any quota change separately as the difference between the new and replaced sizes.

**关联需求 / Related requirements**

- STR-UPLOAD-02 · 确认上传并按路径更新对象 / Upload staged files to their destination paths [上游数据 / Data source]：正式提交使用这一批已读取的文件字节。 / The upload commits the bytes staged for this batch.

### STR-STAGED-03 · 按目标路径判断新建或覆盖 / Creation or replacement at the upload destination

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在确认上传前标出哪些候选会更新已有对象，避免将覆盖误认为保留两份副本。

Flag which candidates replace existing objects before confirmation so an overwrite is not mistaken for a second copy.

**展示格式与交互表现 / Display and behavior**

同目录同名文件显示覆盖且文件计数不增加；新文件显示新增一项，重名目录应阻断写入。

An existing file at the same path is replaced without increasing the count. A new file adds one; a folder collision blocks writing.

**数据来源与计算口径 / Source and calculation**

按目标桶和规范化的完整路径比对目录记录，提交时复核，不以源文件在本机的位置判断。

Compare the destination bucket and normalized full path, rechecking at commit independently of the source machine’s file path.

**关联需求 / Related requirements**

- STR-UPLOAD-02 · 确认上传并按路径更新对象 / Upload staged files to their destination paths [口径联动 / Related behavior]：实际写入应与当前可见的覆盖策略一致。 / The final write must honor the reviewed replacement policy.

### STR-UNSTAGE-01 · 从待上传清单移除一个文件 / Remove one file from a pending upload

入口动作 / Entry action

**功能说明 / Purpose**

在确认前撤回误选文件，保留其余已暂存的候选。

Withdraw a mistaken selection before confirmation while retaining the other staged files.

**入口状态与点击交互 / Availability and activation**

仅移除所选行；不删除电脑上的原件，也不删除桶内可能存在的同名文件。清单为空时不能确认上传。

Remove just the selected candidate, leaving both its local original and any existing bucket object untouched. An empty batch cannot be submitted.

**关联需求 / Related requirements**

- STR-STAGED-01 · 本批待上传的文件名 / File name in the pending upload [上游数据 / Data source]：移除操作针对清单内这一行所选的文件。 / Removal targets the selected candidate in this row.

### STR-NAVDIR-01 · 在内网挂载中进入子目录 / Enter a folder on an intranet mount

入口动作 / Entry action

**功能说明 / Purpose**

打开当前目录下已存在的指定子目录，查看其中的直接子项。

Open an existing child folder of the current directory to inspect its immediate entries.

**入口状态与点击交互 / Availability and activation**

保留挂载协议与用途，只更新父路径；空目录给出明确空态，进入目录本身无需写权限。

Keep protocol and mount role while changing the parent path. Show an explicit empty state; browsing requires no write grant.

**关联需求 / Related requirements**

- STR-GATE-07 · 当前内网目录的条目名称 / Entry name in the current intranet directory [口径联动 / Related behavior]：进入子目录后重新查询其直接子项。 / Entering a folder reloads its immediate children.

### STR-PARENT-01 · 返回内网上一级目录 / Return to the parent intranet directory

入口动作 / Entry action

**功能说明 / Purpose**

从嵌套目录回到其直属父目录，继续查找同级资料。

Return from a nested directory to its immediate parent to find sibling material.

**入口状态与点击交互 / Availability and activation**

每次只回退一级；位于挂载根时不显示此操作，不能导航到相邻空间或协议。

Move up exactly one level. Hide the control at the mount root and prohibit crossing into another workspace or protocol.

**关联需求 / Related requirements**

- STR-NAVDIR-01 · 在内网挂载中进入子目录 / Enter a folder on an intranet mount [口径联动 / Related behavior]：上一级是进入子目录后的原路返回。 / Parent navigation reverses one step of folder descent.

### STR-GATEDOWN-01 · 下载内网挂载的原文件 / Download original content from an intranet mount

入口动作 / Entry action

**功能说明 / Purpose**

从所选内网路径取回指定文件，支持对只读取数源的核验。

Retrieve the selected file from its intranet path, including for inspection of a read-only source.

**入口状态与点击交互 / Availability and activation**

按行取原始字节并保留文件名；不能把目录当普通文件下载，也不能将预览或文件列表作为原件返回。

Download the row’s original bytes with its name. A directory, preview or listing is not a substitute for the file.

**关联需求 / Related requirements**

- STR-GATE-08 · 内网文件字节数与目录类型 / Intranet file byte count or directory type [口径联动 / Related behavior]：下载字节长度应与该文件的登记大小一致。 / Download length should match the recorded file size.

### STR-GATEREM-01 · 核对待删除的内网条目 / Review removal of an intranet entry

入口动作 / Entry action

**功能说明 / Purpose**

在工作池中删除不再需要的文件或空目录前，先核对具体名称。

Review the name before removing an obsolete file or empty folder from a working pool.

**入口状态与点击交互 / Availability and activation**

只允许有写权限的成员打开删除确认。显示目标名称及非空目录限制；取消不改变条目。

Only writable members may request confirmation. Display the target and the nonempty-folder restriction; cancellation leaves it untouched.

**关联需求 / Related requirements**

- STR-GATEREM-02 · 确认移除内网文件或空目录 / Confirm removal of an intranet file or empty folder [触发目标 / Opens]：申请删除后仍须明确确认才影响原件。 / Requesting removal still requires confirmation before content is affected.

### STR-GATEREM-02 · 确认移除内网文件或空目录 / Confirm removal of an intranet file or empty folder

入口动作 / Entry action

**功能说明 / Purpose**

从当前挂载清理已核对的单个条目，不递归删除目录内容。

Remove the reviewed entry from the current mount without recursively deleting content.

**入口状态与点击交互 / Availability and activation**

提交时复查写权限及子项，目录非空则保留并提示先清空；成功后刷新列表并给出删除回执。

Recheck write access and children at commit. Preserve nonempty folders with an explanation. Refresh the listing and report success after removal.

**关联需求 / Related requirements**

- STR-GATE-10 · 内网操作与权限自检回执 / Intranet operation and permission-test receipt [口径联动 / Related behavior]：删除成功或非空阻断都应产生可读回执。 / Both removal and a nonempty-folder block require readable feedback.

## 集成管理（53）

### SHL-NAV-05 · 打开外部连接管理 / Open external integrations

入口动作 / Entry action

**功能说明 / Purpose**

集中管理导入数据和调用模型需要使用的外部连接。

Manage the external connections used to ingest data and call model services.

**入口状态与点击交互 / Availability and activation**

管理员或具备空间安全权限时显示入口。点击进入集成管理的连接视图；身份配置和审计记录由空间设置管理。进入列表不探测或启用凭证。

Show Integrations to administrators or members with workspace security permission. Open the connections view. Workspace settings own identity and audit controls. Listing connections does not probe or enable credentials.

**关联需求 / Related requirements**

- INT-SRC-01 · 数据源类型 / Data source type [触发目标 / Opens]：数据源视图按连接类型区分可接入的数据来源。 / The data source view distinguishes upstream systems by connection type.

### INT-NAV-01 · 查看数据源连接 / Open data source connections

入口动作 / Entry action

**功能说明 / Purpose**

查看能为数据导入提供文件或记录的仓库、数据库和对象存储连接。

Inspect repository, database and object storage connections that can supply records or files for data ingestion.

**入口状态与点击交互 / Availability and activation**

点击数据源页签回到连接清单，清除上一页的搜索、类型和状态条件。登记连接不会使用户自动取得读取其远端文件的权限。

Choosing Data Sources opens the connection inventory and clears the prior search, type and status filters. A registered connection does not itself grant access to every remote file.

**关联需求 / Related requirements**

- INT-SRC-01 · 数据源类型 / Data source type [触发目标 / Opens]：到达后可按仓库、数据库或对象存储缩小连接清单。 / Narrow the destination inventory to repositories, databases or object stores.

### INT-NAV-02 · 查看模型服务连接 / Open model service connections

入口动作 / Entry action

**功能说明 / Purpose**

查看可用于推理的服务连接和授权，供管理员检查凭据或停用失效连接。

Inspect inference service connections and grants so administrators can check credentials or disable an invalid connection.

**入口状态与点击交互 / Availability and activation**

选择模型服务后只展示模型连接，清空原数据源搜索及筛选。这里管理连接；模型的介绍和在线试用仍在模型广场。

Select Model Services to list only inference connections and clear the preceding data-source search and filters. Manage connections here; discover and try models in the hub.

**关联需求 / Related requirements**

- INT-FIND-02 · 搜索模型服务连接 / Search model service connections [触发目标 / Opens]：管理员可在本页按连接名或授权范围查找具体模型服务。 / Administrators can locate a particular inference service by connection name or grant scope.

### INT-FIND-01 · 搜索数据源连接 / Search data source connections

筛选与视图 / Filter or view

**功能说明 / Purpose**

定位一个已登记的上游数据源，尤其适用于多个团队使用相同存储服务的情况。

Locate a registered upstream source when several teams use the same storage provider.

**选项规则与联动交互 / Options and behavior**

初始为空，输入时保留类型和状态条件。无匹配时可清除筛选；搜索不会连接远端、读取数据或更改授权。

Start empty and retain the selected type and status as the user types. Offer to reset when nothing matches. Searching does not contact the source, read its data or change its grants.

**查询过滤规则 / Query semantics**

通过连接名称、服务名、授权范围和类型名称做忽略大小写的包含匹配，忽略查询首尾空白；对象存储连接的匹配范围包含其授权位置。

Trim the query and match a case-insensitive substring across connection name, service, grant scope and type name. For object storage include the authorized locations in the searchable scope.

**关联需求 / Related requirements**

- INT-SRC-01 · 数据源类型 / Data source type [口径联动 / Related behavior]：数据源类型与搜索取交集，避免查找桶名时混入其他类型连接。 / Search intersects with source type, allowing a bucket query to exclude unrelated connection kinds.

### INT-FIND-02 · 搜索模型服务连接 / Search model service connections

筛选与视图 / Filter or view

**功能说明 / Purpose**

在已接入的推理服务中寻找一个凭据配置，而不是检索可试用模型的公开目录。

Find a configured inference connection among integrated services, independently of the public model catalog.

**选项规则与联动交互 / Options and behavior**

模型服务页签中输入字符串即过滤，清空输入恢复同一状态筛选下的服务。命中名称不能绕开已停用或授权失效状态。

Filter immediately in Model Services. Clearing text restores the services allowed by the current status filter. A name match never overrides disabled or expired credentials.

**查询过滤规则 / Query semantics**

对连接的 name（显示名）、service（服务类型名）和 scope（授权对象范围）做不区分大小写的包含匹配，不检索密钥或令牌原文。

Use a case-insensitive substring match on name (display name), service (service type) and scope (granted resource range). Never index raw credentials or tokens.

**关联需求 / Related requirements**

- INT-SRC-02 · 连接状态 / Connection status [口径联动 / Related behavior]：搜索结果继续受连接状态约束，可只检索当前可用的推理服务。 / Status remains in effect, allowing search within usable inference services only.

### INT-SRC-01 · 数据源类型 / Data source type

筛选与视图 / Filter or view

**功能说明 / Purpose**

把可用于导入的连接按数据集仓库、数据库或对象存储分开，避免在模型服务中寻找存储凭证。

Separate dataset hubs, SQL warehouses and object stores so users can find an import connection without searching model credentials.

**选项规则与联动交互 / Options and behavior**

默认全部类型，一次选一个。对象存储只向具有相应访问能力的用户提供。换类型后状态恢复为全部状态；同一关键词仍生效。

Default to all types, with one selection at a time. Offer object storage only when the user can access it. Changing type resets status to All and preserves the text query.

**查询过滤规则 / Query semantics**

DataSource.group (enum: hub, sql, object) 是连接类型。限制工作空间与权限后，类型、状态和关键词取交集；关键字可匹配名称、服务或授权范围。

DataSource.group (hub, sql or object) identifies the connection type. After scope and access checks, intersect type, status and text filters. Text can match name, service or authorization scope.

**关联需求 / Related requirements**

- INT-SRC-02 · 连接状态 / Connection status [口径联动 / Related behavior]：换类型会重置状态，避免把上一种类型独有的状态带到新列表。 / Changing type clears status choices that may not exist for the new connection type.

### INT-SRC-02 · 连接状态 / Connection status

筛选与视图 / Filter or view

**功能说明 / Purpose**

找出失效授权或待核对连接，让维护人优先处理当前不可用于导入的来源。

Surface expired grants or connections awaiting verification so maintainers can restore usable sources.

**选项规则与联动交互 / Options and behavior**

单选，默认全部。仓库和数据库可筛授权失效；对象存储类型可筛待核对。可用和已停用分别列出。零命中时保留筛选条件，不改变连接状态。

Default to All and select one status. Hubs and warehouses support Auth Expired; object stores support Pending Check. Active and Disabled are distinct. Preserve filters on empty results without modifying the connection.

**查询过滤规则 / Query semantics**

DataSource.status (enum) 表示当前可用、授权失效、待核对或已停用。状态用精确相等匹配；不把未核对的连接算作授权失效。

DataSource.status (enum) represents active, expired authorization, pending verification or disabled. Match exact status; an unverified grant is not an expired grant.

**关联需求 / Related requirements**

- INT-SRC-01 · 数据源类型 / Data source type [上游数据 / Data source]：当前数据源类型决定状态下拉可列出的候选值。 / The current source type determines available status options.

### INT-ADD-01 · 登记新的数据源连接 / Register a data source connection

入口动作 / Entry action

**功能说明 / Purpose**

为后续导入建立可复用的读取位置和授权，避免在每个任务重新填写连接凭证。

Register a reusable source and grant so imports do not require credentials on every run.

**入口状态与点击交互 / Availability and activation**

只有连接管理员可新建。根据当前分类预选仓库、数据库或对象存储；打开表单本身不验证远端或授权数据集使用。

Limit creation to connection managers and preselect the current repository, database or object-storage category. Opening setup does not contact the source or authorize datasets.

**关联需求 / Related requirements**

- INT-SRC-01 · 数据源类型 / Data source type [口径联动 / Related behavior]：列表的来源类别决定新建时优先展示哪种连接配置。 / The active source category determines which setup is offered first.

### INT-NAV-03 · 管理评测环境与执行代理 / Manage evaluation environments and agents

入口动作 / Entry action

**功能说明 / Purpose**

为交互评测准备可配对的环境与执行代理，区别于只读取数据或调用推理模型。

Prepare an environment and agent pair for interactive evaluation, separate from data retrieval and inference endpoints.

**入口状态与点击交互 / Availability and activation**

启用交互评测功能时展示此页签。进入后列出环境和代理配置，未验证配对前不应开始运行。

Show this tab when interactive evaluation is available. Open its environment and agent configuration without starting a run before pairing is validated.

**关联需求 / Related requirements**

- INT-NAV-02 · 查看模型服务连接 / Open model service connections [口径联动 / Related behavior]：单次推理服务单独管理，不能因已接入模型而推断代理环境已配对。 / An inference integration is separate and does not establish an agent–environment pair.

### INT-HUB-01 · 从模型服务打开模型广场 / Open the model hub from integrations

入口动作 / Entry action

**功能说明 / Purpose**

由连接治理切换到模型目录，查看已登记型号的任务能力、端点和试用说明。

Move from connection governance to the catalog to inspect model capabilities, endpoints and trial options.

**入口状态与点击交互 / Availability and activation**

从模型服务页前往当前空间的模型广场，不创建连接、不发送试用素材，也不改变既有授权。

Open the current workspace hub without creating a connection, sending trial material or changing existing grants.

**关联需求 / Related requirements**

- MOD-TAB-01 · 打开可用模型目录 / Open the available model catalog [触发目标 / Opens]：目标目录提供按任务与区域筛选后的模型详情入口。 / The destination catalog opens individual models after task and regional filtering.

### INT-IDENT-01 · 查看数据源名称与服务 / Inspect a named data source

入口动作 / Entry action

**功能说明 / Purpose**

区分同一供应商在不同团队或授权前缀下的多个读取连接。

Distinguish multiple sources from the same provider across teams or authorized prefixes.

**入口状态与点击交互 / Availability and activation**

显示连接名与服务名。点击任一行的名称或详情按当前连接标识打开，先清除上次选择的目标数据集。

Show the connection and service names. Open the selected identifier from its name or Details and clear the previous target dataset choice.

**关联需求 / Related requirements**

- INT-SCOPE-01 · 连接已授权的资源范围 / Authorized resource scope [口径联动 / Related behavior]：同一服务的不同连接可以拥有完全不同的读取范围。 / Two connections to the same service may have different read grants.

### INT-IDENT-02 · 查看模型服务连接 / Inspect a model service connection

入口动作 / Entry action

**功能说明 / Purpose**

核实某个型号绑定的是哪项推理服务及其当前连接授权。

Identify the inference service and connection grant associated with a registered model.

**入口状态与点击交互 / Availability and activation**

按连接标识打开单条服务详情，展示已登记配置与使用位置；不在展开列表时发送真实推理请求。

Open the selected service registration with its configuration and usage locations. Inspecting a list entry must not submit inference.

**关联需求 / Related requirements**

- INT-HUB-01 · 从模型服务打开模型广场 / Open the model hub from integrations [口径联动 / Related behavior]：要比较型号与任务能力，可从模型服务进入模型广场。 / Use the model hub to compare model capabilities after inspecting the connection.

### INT-KIND-01 · 数据源服务类别 / Source service category

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

告诉导入人员此连接提供仓库拉取、数据库读取还是对象存储读取。

Identify whether import will read a dataset repository, a database or objects from storage.

**展示格式与交互表现 / Display and behavior**

显示标准业务类型，连接名称和具体供应商另列。类型只读；不能通过重命名把数据库连接变成存储桶。

Display the normalized service category separately from provider and alias. Renaming a database connection cannot convert it into an object store.

**数据来源与计算口径 / Source and calculation**

读取连接模板所属的服务组；对象存储授权位置统一归入对象存储，而不为每个前缀新建一种类型。

Resolve the category from the connection template. Authorized object prefixes all belong to object storage rather than defining new service types.

**关联需求 / Related requirements**

- INT-SRC-01 · 数据源类型 / Data source type [上游数据 / Data source]：类型筛选使用此标准分类限制来源清单。 / The source filter restricts results by this normalized category.

### INT-SCOPE-01 · 连接已授权的资源范围 / Authorized resource scope

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在重用连接前核对可访问的仓库、表、对象前缀或服务范围，避免误选另一个团队的数据。

Inspect authorized repositories, tables, object prefixes or service scopes before reusing a connection.

**展示格式与交互表现 / Display and behavior**

按连接展示已登记的范围；对象存储有多个位置时逐个列出。缺失显示横线，不能理解为允许所有资源。

Show the registered scope for each connection, listing multiple object locations individually. A dash means unspecified and never means unrestricted access.

**数据来源与计算口径 / Source and calculation**

普通连接读取 scope，对象存储读取授权位置集合；实际使用仍须同时满足该范围、有效凭证与目标数据集的使用权。

Read the connection scope or object-location grants. Use requires all three: an in-scope resource, valid credentials and authorization for the target dataset.

**关联需求 / Related requirements**

- INT-IDENT-01 · 查看数据源名称与服务 / Inspect a named data source [口径联动 / Related behavior]：针对具体连接可进入详情核对授权修订与使用位置。 / Inspect a specific connection for its grant revision and usage locations.

### INT-HEALTH-01 · 连接当前可用性 / Current connection availability

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分连接可以使用、管理员已停用、需要更新授权与等待首次核对几种情况。

Distinguish usable connections from disabled, expired and pending-verification registrations.

**展示格式与交互表现 / Display and behavior**

按状态显示文字，待核对不能标成可用。历史作业仍可读，当前不可用状态影响后续新任务。

Display an explicit state and never present a pending grant as usable. Historical jobs remain readable while current state constrains new work.

**数据来源与计算口径 / Source and calculation**

读取连接的有效授权状态，存储位置同时核查启用与待验证标志；筛选或打开详情不更新验证时间。

Read the effective connection state, including enabled and pending flags for storage. Filtering or opening details does not refresh the verification timestamp.

**关联需求 / Related requirements**

- INT-SRC-02 · 连接状态 / Connection status [口径联动 / Related behavior]：状态条件匹配此列的有效值，不按颜色推断。 / Status filtering matches this effective state rather than a visual color.

### INT-EDIT-01 · 编辑连接或重新核对授权 / Edit or reauthorize a connection

入口动作 / Entry action

**功能说明 / Purpose**

修改已登记连接的配置，或针对授权失效、首次待核对状态恢复可用性。

Edit an existing registration or restore usability after grant expiry or pending initial verification.

**入口状态与点击交互 / Availability and activation**

只有管理员可操作。按数据源种类打开相应配置表单；模型注册端点进入模型连接配置。未保存的编辑不得更改历史任务引用的修订。

Restrict editing to managers. Open the appropriate source form or model registration form for a registered endpoint. Unsaved edits must not alter revisions referenced by existing jobs.

**关联需求 / Related requirements**

- INT-HEALTH-01 · 连接当前可用性 / Current connection availability [口径联动 / Related behavior]：重新核对成功后才更新当前可用状态。 / Only successful verification updates the effective availability state.

### INT-SERVICE-01 · 选择数据源类型与服务 / Choose the source service and type

表单配置 / Form field

**配置项说明 / Configuration**

决定要登记仓库、数据库还是对象存储来源，使后续表单和权限验证使用对应服务约定。

Choose a repository, database or object store so the form and authorization checks use the correct service contract.

**输入校验与联动规则 / Validation and dependencies**

仅列空间允许接入的服务；已有连接的服务类型锁定。切换有未保存输入的服务时先确认是否放弃该份配置。

Offer services permitted in the workspace and lock the service on an existing connection. Confirm before discarding unsaved configuration on switch.

**写入字段定义 / Stored field**

保存连接模板标识及服务组，后续调用按模板解释授权范围，不按用户自定义的连接名称猜测协议。

Persist the service template and group. Interpret resource scope by template, not by a user-chosen connection name.

**关联需求 / Related requirements**

- INT-KIND-01 · 数据源服务类别 / Source service category [口径联动 / Related behavior]：成功登记后，目录分类取自这里选定的服务类型。 / Catalog classification derives from this service choice after registration.

### INT-NAME-01 · 命名集成连接 / Name an integration connection

表单配置 / Form field

**配置项说明 / Configuration**

给空间内可复用的读取或推理授权起可识别的名称，方便作业发起人选对连接。

Name a reusable data or inference grant so job submitters can distinguish connections in the workspace.

**输入校验与联动规则 / Validation and dependencies**

去掉首尾空白，最多四十字符且非空。同一空间不允许两份不同连接重名；编辑当前连接时可沿用原名。

Trim, require a nonempty name of at most forty characters and reject duplicates in the workspace. An edited connection may retain its current name.

**写入字段定义 / Stored field**

名称存在连接记录上，与稳定连接标识分离；重命名不得使旧运行的连接引用失效。

Store display name separately from stable connection identity. Renaming must not break references from earlier jobs.

**关联需求 / Related requirements**

- INT-IDENT-01 · 查看数据源名称与服务 / Inspect a named data source [口径联动 / Related behavior]：目录展示该名称，打开详情时仍使用稳定标识。 / The directory displays this name but opens details by stable identity.

### INT-ADDRESS-01 · 配置连接目标地址 / Configure the service destination

表单配置 / Form field

**配置项说明 / Configuration**

确定连接实际访问的仓库、数据库或服务端点，在验证前让维护者检查网络目标。

Identify the actual repository, database or service endpoint for review before verification.

**输入校验与联动规则 / Validation and dependencies**

必须提供带受支持协议的地址；更改目标后旧验证失效。秘密信息通过凭据字段提交，不应放入可见地址。

Require an address with a supported scheme. Changing it invalidates verification. Submit secrets separately instead of putting them in a displayed address.

**写入字段定义 / Stored field**

保存连接端点并按所选服务校验协议，历史作业引用其运行时的配置修订。

Persist the endpoint and validate its scheme for the selected service. Historical jobs refer to the revision used when they ran.

**关联需求 / Related requirements**

- INT-VERIFY-01 · 验证当前连接与授权 / Validate connection and authorization [口径联动 / Related behavior]：连通性检查应针对当前地址，不能复用旧端点通过结果。 / Test the current address rather than carrying over success from a previous endpoint.

### INT-REGION-01 · 登记数据源服务区域 / Declare the source service region

表单配置 / Form field

**配置项说明 / Configuration**

说明从哪里读取数据，便于核对数据驻留与跨区域访问边界。

Record where data is read from for residency and cross-region access review.

**输入校验与联动规则 / Validation and dependencies**

优先选择具体云区域；客户自有区域按授权配置登记。区域调整后需重新验证，不会迁移源文件。

Prefer a specific cloud region and use the authorized location for customer-managed sources. Revalidate after a change; no source files are moved.

**写入字段定义 / Stored field**

将服务区域保存到数据源连接修订，与调用者所在地区或目标数据集的存储区域分开。

Persist service location on the source revision, separately from caller location and destination dataset storage.

**关联需求 / Related requirements**

- INT-ADDRESS-01 · 配置连接目标地址 / Configure the service destination [口径联动 / Related behavior]：区域与地址须共同描述同一份数据源服务。 / The region and endpoint must describe the same source service.

### INT-GRANT-01 · 限定可访问的远端资源范围 / Set the allowed remote resource scope

表单配置 / Form field

**配置项说明 / Configuration**

将凭据可用于哪些仓库、命名空间、表或对象前缀明确写出，避免在导入时意外读取其他资产。

Specify which repositories, namespaces, tables or object prefixes are in scope to prevent unrelated assets being imported.

**输入校验与联动规则 / Validation and dependencies**

范围不能为空；按服务解释仓库名、前缀或模型组。输入修改后重新探测远端授权，不能仅相信用户填写的范围。

Require a scope and interpret it for the selected service. Recheck remote grants when edited instead of trusting the supplied pattern alone.

**写入字段定义 / Stored field**

在连接版本保存已请求并验证的资源范围；执行时还要检查具体资源是否落在有效范围内。

Save the requested, verified resource scope on the revision and enforce membership again when an actual resource is accessed.

**关联需求 / Related requirements**

- INT-SCOPE-01 · 连接已授权的资源范围 / Authorized resource scope [口径联动 / Related behavior]：连接列表和详情只展示该修订已经确认的资源授权。 / The directory and detail view report the grants confirmed for this revision.

### INT-SECRET-01 · 提供或轮换访问凭据 / Supply or rotate a connection credential

表单配置 / Form field

**配置项说明 / Configuration**

授权平台以指定身份访问服务，同时避免业务作业和日常查看者接触原始秘密。

Authorize service access with a defined identity while keeping raw secrets out of jobs and routine inspection.

**输入校验与联动规则 / Validation and dependencies**

新建必填；编辑时留空沿用原凭据，填写新值意味着轮换并需重新验证。输入遮蔽，失败提示不包含秘密。

Require credentials on creation. When editing, blank retains the existing credential; a replacement requires verification. Mask input and exclude secrets from errors.

**写入字段定义 / Stored field**

交由密钥服务保存，只在连接记录写引用和可脱敏识别的验证信息；不把凭据放进任务快照或导出文件。

Store secrets through credential management. Keep only a reference and safe verification metadata on the connection, never raw material in job snapshots or exports.

**关联需求 / Related requirements**

- INT-VERIFY-01 · 验证当前连接与授权 / Validate connection and authorization [口径联动 / Related behavior]：验证的必须是本次选定或轮换后的凭据。 / Validation must use the credential actually selected or rotated for this edit.

### INT-ALLOW-01 · 核对允许使用连接的数据集 / Review datasets allowed to use the connection

入口动作 / Entry action

**功能说明 / Purpose**

区分“连接能读哪些外部资源”与“哪些数据集可使用这份连接”，避免把两种授权混为一谈。

Distinguish the remote resources a connection may read from the datasets allowed to use that connection.

**入口状态与点击交互 / Availability and activation**

展开后显示可授予的数据集及已选数量；沿用空间授权的连接说明继承规则，不能把展开动作视为授权。

Expand to show eligible datasets and the selected count. Describe inherited workspace scope where applicable. Opening the list grants nothing.

**关联需求 / Related requirements**

- INT-ALLOW-02 · 授权指定数据集使用连接 / Grant a dataset use of this connection [触发目标 / Opens]：实际新增或移除某个授权需操作对应数据集的选择项。 / Change a grant using the control for that specific dataset.

### INT-ALLOW-02 · 授权指定数据集使用连接 / Grant a dataset use of this connection

表单配置 / Form field

**配置项说明 / Configuration**

让连接只在选定的数据集内可用，同时保留每位使用者原有的数据集权限约束。

Make a connection available in selected datasets while retaining each operator’s dataset-level permissions.

**输入校验与联动规则 / Validation and dependencies**

逐项勾选可管理的数据集，显式授权模式至少保留一项；取消不删除历史作业，但之后不得再从该数据集发起新使用。

Toggle eligible datasets individually. Explicit scope must include at least one. Removal preserves historical jobs while preventing future use in that dataset.

**写入字段定义 / Stored field**

保存数据集标识集合，和继承空间范围的空引用区别处理；服务端核对每个标识的授权边界。

Persist dataset identifiers separately from a null scope indicating inheritance. Recheck grant authority for every identifier server-side.

**关联需求 / Related requirements**

- INT-GRANT-01 · 限定可访问的远端资源范围 / Set the allowed remote resource scope [口径联动 / Related behavior]：可用数据集限定调用方，远端资源范围限定可读取的内容。 / Dataset grants constrain callers; remote scope constrains what they may read.

### INT-VERIFY-01 · 验证当前连接与授权 / Validate connection and authorization

入口动作 / Entry action

**功能说明 / Purpose**

在保存前核对远端服务可达、凭据有效且声明资源可读，使任务不会因未经检验的授权而失败。

Check reachability, credential validity and access to declared resources before allowing the connection to be saved.

**入口状态与点击交互 / Availability and activation**

先验证名称、地址和范围，再按服务执行最小权限探测。区分鉴权拒绝与超时，检查中禁止重复发起；配置一旦修改就清除旧回执。

Validate name, endpoint and scope, then run a minimal permission probe. Distinguish denial from timeout, prevent duplicate checks and invalidate the receipt on edits.

**关联需求 / Related requirements**

- INT-SAVE-01 · 保存已验证的集成连接 / Save a verified integration connection [口径联动 / Related behavior]：只有同一份配置的验证回执才能允许保存。 / Only a receipt for the exact current configuration can authorize saving.

### INT-SAVE-01 · 保存已验证的集成连接 / Save a verified integration connection

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

将一份经验证的授权登记给空间重复使用；维护旧连接时保留引用它的作业可追查。

Register verified access for reuse while retaining traceability from older jobs during maintenance.

**前置条件与完整交互规则 / Prerequisites and interaction**

要求有连接管理权限、配置完整且当前验证通过；首次创建和编辑分别校验名称冲突、授权范围及原修订。

Require management rights, complete settings and current verification. Check name conflicts, allowed scope and the previous revision as appropriate for creation or edit.

**数据变更与后端接口契约 / Data changes and API contract**

新建分配连接标识，编辑按原标识递增修订；保存端点、范围、数据集授权、已验证权限、凭据引用、维护人及验证时间。

Assign identity on creation and increment revision on edit. Persist endpoint, scope, dataset grants, verified permissions, credential reference, maintainer and verification time.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

待验证 → 已验证 → 保存成功可用；验证失败或并发修订冲突 → 保留表单，不能覆盖原授权。历史任务保留运行时修订。

Pending check → verified → saved and usable. On failed validation or revision conflict retain the edit and existing grant. Historical jobs retain their original revision.

**关联需求 / Related requirements**

- INT-VERIFY-01 · 验证当前连接与授权 / Validate connection and authorization [上游数据 / Data source]：保存只能接受经过当前参数校验的连接。 / Save accepts only the configuration covered by the latest successful check.

### INT-RECORD-01 · 连接的稳定标识 / Stable connection identity

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用与名称无关的标识定位连接，让运行记录在连接改名后仍能指回原授权。

Identify a connection independently of its name so job history still resolves the original grant after renaming.

**展示格式与交互表现 / Display and behavior**

原样显示完整标识，不截去能区分两个连接的部分；同一修订更新不产生新的连接身份。

Show the complete identifier without hiding its distinguishing part. A new configuration revision does not create a new connection identity.

**数据来源与计算口径 / Source and calculation**

读取空间连接的主键，作业引用另行记录配置修订；标识本身不是访问令牌。

Read the workspace connection key. Job references also capture the revision; knowing the identifier is not an access credential.

**关联需求 / Related requirements**

- INT-RECORD-05 · 连接配置修订号 / Connection configuration revision [口径联动 / Related behavior]：稳定标识与修订共同定位某次任务使用的实际配置。 / Identity and revision together identify the configuration a job used.

### INT-RECORD-02 · 连接登记的服务地址 / Registered connection destination

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

供作业发起人核对这次读取或推理将访问哪一服务。

Show the service a read or inference operation will use before a job is dispatched.

**展示格式与交互表现 / Display and behavior**

只读显示已保存地址，不包含密码和临时授权参数；查看地址不代表验证当前可达性。

Show the stored address without secrets or transient authorization parameters. Inspecting it is not a live reachability check.

**数据来源与计算口径 / Source and calculation**

读取当前生效修订的端点，尚未验证保存的编辑不会改变详情回显。

Read the endpoint from the effective revision; unverified edits do not change the detail view.

**关联需求 / Related requirements**

- INT-ADDRESS-01 · 配置连接目标地址 / Configure the service destination [上游数据 / Data source]：详情显示的是已通过验证并保存的地址字段。 / The detail shows the address that was verified and saved.

### INT-RECORD-03 · 连接已登记的权限能力 / Verified connection capabilities

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

解释凭据已被确认可以执行读取还是其他操作，避免把能列目录等同于能写数据。

Identify which operations were verified for the credential so listing resources is not mistaken for permission to write.

**展示格式与交互表现 / Display and behavior**

与允许的远端范围分开显示；未验证的能力不能补为可用，也不能因空间管理员正查看就扩大。

Display separately from the resource scope. Do not infer unverified rights or expand them for an administrator viewing the record.

**数据来源与计算口径 / Source and calculation**

从连接验证回执读取已确认的权限集合；具体作业执行时仍需复核凭据和当前远端状态。

Read the capabilities confirmed by the verification receipt. At execution the credential and current remote permissions still require validation.

**关联需求 / Related requirements**

- INT-VERIFY-01 · 验证当前连接与授权 / Validate connection and authorization [上游数据 / Data source]：权限结论来自最近一次对应配置的验证。 / Capabilities derive from verification for the corresponding configuration.

### INT-RECORD-04 · 连接凭据的脱敏状态 / Masked credential status

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助维护者区分已配置、仅当前会话可用或需要重新授权，不向业务使用者泄露秘密。

Distinguish configured credentials, session-scoped authorization and reauthorization needs without exposing secrets.

**展示格式与交互表现 / Display and behavior**

只显示已验证指纹、脱敏提示或需授权状态；无凭据不能显示成已保存，临时会话失效应提示重新授权。

Show only a safe fingerprint, masked status or authorization requirement. Never label an absent credential as saved; expire session-only grants visibly.

**数据来源与计算口径 / Source and calculation**

根据凭据引用、验证摘要以及服务类型的会话有效状态解释，绝不在详情中解密或回显凭据明文。

Derive the indicator from the credential reference, verification metadata and applicable session state. Never decrypt or return the raw secret for display.

**关联需求 / Related requirements**

- INT-SECRET-01 · 提供或轮换访问凭据 / Supply or rotate a connection credential [上游数据 / Data source]：轮换凭据后状态应随新验证回执刷新。 / Refresh the status from the new verification receipt after rotation.

### INT-RECORD-05 · 连接配置修订号 / Connection configuration revision

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

辨别同一连接的不同配置，解释旧作业为何使用了不同地址、授权范围或凭据。

Distinguish revisions of one connection and explain differences in destinations, grants or credentials across jobs.

**展示格式与交互表现 / Display and behavior**

按整数展示已保存修订；测试、编辑未保存草稿或浏览详情均不应自行递增。

Display the saved integer revision. Tests, unsaved edits and detail views do not increment it.

**数据来源与计算口径 / Source and calculation**

每次提交新的有效配置递增；关联任务存当次修订，不能以详情里当前修订回填所有历史任务。

Increment when a valid new configuration is committed. Jobs retain the revision used, not the revision currently displayed in details.

**关联需求 / Related requirements**

- INT-SAVE-01 · 保存已验证的集成连接 / Save a verified integration connection [上游数据 / Data source]：配置修订在成功保存后才变化。 / The configuration revision changes only after a successful save.

### INT-RECORD-06 · 连接维护人 / Connection maintainer

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

指明需要更新授权或排查故障时可联系的维护人，而不是最近一个读取数据的成员。

Identify who maintains access or investigates connection problems, not the last account to read data.

**展示格式与交互表现 / Display and behavior**

按登记身份显示姓名；身份已无法解析时保留可识别的历史信息，不改填当前登录人。

Show the registered maintainer. If the identity no longer resolves, preserve available historical information rather than substituting the viewer.

**数据来源与计算口径 / Source and calculation**

读取连接维护责任归属，职责与最近使用人、任务发起人分别维护。

Read assigned maintenance responsibility separately from last user or originating job actor.

**关联需求 / Related requirements**

- INT-EDIT-01 · 编辑连接或重新核对授权 / Edit or reauthorize a connection [口径联动 / Related behavior]：执行连接维护仍需检查权限，显示姓名本身不授予编辑权。 / Actual maintenance requires authorization; displaying a name grants no edit rights.

### INT-RECORD-07 · 连接最近验证时间 / Most recent connection verification

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

判断授权结论有多新，帮助维护人员决定是否需要再次检验远端可用性。

Assess how recent the authorization evidence is and whether another remote check is warranted.

**展示格式与交互表现 / Display and behavior**

显示最近验证时间；未记录时明确未知。打开详情或执行列表查询不能刷新该时间。

Show the latest verification timestamp or indicate it is unknown. Opening details and listing records do not refresh it.

**数据来源与计算口径 / Source and calculation**

取保存的验证回执时间，而非配置创建时间或当前设备时钟。凭据过期仍可使旧成功回执失去时效。

Read the timestamp from the recorded check, not configuration creation or the current device clock. Credential expiry can invalidate earlier success.

**关联需求 / Related requirements**

- INT-VERIFY-01 · 验证当前连接与授权 / Validate connection and authorization [上游数据 / Data source]：重新验证后才有新的可达性与授权检查时间。 / A new verification provides fresh reachability and authorization evidence.

### INT-READREGION-01 · 已保存的数据源服务区域 / Recorded source location

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在使用连接前确认数据源所在的位置，识别可能的跨区域读取。

Review the source location and recognize possible cross-region reads before using the connection.

**展示格式与交互表现 / Display and behavior**

显示已登记的具体区域或客户配置位置；未明确具体地点时如实说明，不使用目标数据集的位置替代。

Show the registered region or customer-configured location. Indicate unspecified locations without substituting the destination dataset region.

**数据来源与计算口径 / Source and calculation**

使用当前连接修订的服务区域，不能由浏览器语言或操作者所在城市推断。

Use the service region on the connection revision, not one inferred from language or operator location.

**关联需求 / Related requirements**

- INT-REGION-01 · 登记数据源服务区域 / Declare the source service region [上游数据 / Data source]：只读区域应与已保存的来源区域配置一致。 / The read-only value must match the saved source-region setting.

### INT-USE-01 · 选择本次调用的目标数据集 / Select the target dataset for this use

表单配置 / Form field

**配置项说明 / Configuration**

确定接下来将向哪个数据集导入样本或发起预标注，避免误用同名来源。

Identify the destination dataset for an import or pre-labeling run before using the connection.

**输入校验与联动规则 / Validation and dependencies**

只列连接授权范围与操作者数据集权限的交集；初始不代选。切换连接时清空目标，需重新核对。

Offer only the intersection of connection grants and operator access, with no automatic selection. Clear the target on connection change.

**写入字段定义 / Stored field**

把所选数据集标识带入本次作业准备上下文，不修改连接允许使用的数据集集合。

Pass the selected dataset identifier to job preparation. This choice does not edit the connection’s allowlist.

**关联需求 / Related requirements**

- INT-ALLOW-02 · 授权指定数据集使用连接 / Grant a dataset use of this connection [权限约束 / Access policy]：连接可用范围决定可供选择的目标集合。 / Connection grants constrain the available target datasets.

### INT-IMPORT-01 · 使用连接准备数据导入 / Prepare an import using a connection

入口动作 / Entry action

**功能说明 / Purpose**

从已验证的连接进入指定目标数据集，沿用已登记来源准备导入。

Start import preparation for a chosen dataset using an already verified connection as its source.

**入口状态与点击交互 / Availability and activation**

要求连接可用、凭据仍有效且目标已选；携带目标、连接标识与修订进入导入。打开向导不表示已经读取或写入整批数据。

Require a usable connection, valid credentials and a chosen target. Pass destination, connection identity and revision. Opening the wizard does not ingest a batch.

**关联需求 / Related requirements**

- INT-USE-01 · 选择本次调用的目标数据集 / Select the target dataset for this use [上游数据 / Data source]：发起导入需明确定位使用该连接的目标数据集。 / Import requires a definite destination for this connection.

### INT-ASSET-01 · 登记评测环境或代理 / Register an evaluation environment or agent

入口动作 / Entry action

**功能说明 / Purpose**

为可复现的交互评测登记环境或代理，先记录固定版本和接入边界。

Register the pinned version and connection boundaries of an environment or agent for reproducible interactive evaluation.

**入口状态与点击交互 / Availability and activation**

仅管理员可打开登记表。登记草稿不等于服务已连通，不能直接用于正式运行。

Only administrators can open registration. A connection draft is not proof of connectivity and cannot directly authorize a formal run.

**关联需求 / Related requirements**

- INT-REMOTE-09 · 保存待验证的交互资产 / Save an interactive asset pending validation [触发目标 / Opens]：表单提交后得到尚未启用的接入草稿。 / Submitting the form creates a disabled connection draft.

### INT-ASSET-02 · 环境或代理名称与固定版本 / Environment or agent identity and pinned version

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分同一业务代理的多个版本，使每次配对都能追溯到实际执行的对象。

Distinguish multiple versions of the same agent so each pairing identifies the asset actually evaluated.

**展示格式与交互表现 / Display and behavior**

名称与含版本的标识同时展示；名称相同但版本不同的资产各占一行。

Display the name with the versioned identifier. Keep distinct versions in separate rows even when names match.

**数据来源与计算口径 / Source and calculation**

取自登记的资产身份；运行时使用固定标识，不将最新别名替代为已验证的版本。

Read the registered asset identity. Runs use the pinned identifier rather than substituting an unverified latest alias.

**关联需求 / Related requirements**

- INT-ASSET-05 · 查看固定资产的详情并核对配对 / Inspect a pinned asset and its pairing [上游数据 / Data source]：详情与配对按行内固定身份定位资产。 / Pairing details resolve the pinned identity in that row.

### INT-ASSET-03 · 交互资产的执行位置 / Execution location of an interactive asset

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分由平台提供的业务环境与运行在客户网络的服务，便于判断连接边界。

Distinguish a platform-provided business environment from a service running in the customer network.

**展示格式与交互表现 / Display and behavior**

对内置资产显示平台内置环境，对登记的远端资产按所选客户侧或平台托管位置展示。

Show a platform-provided environment for built-in assets and the registered customer or hosted location for remote assets.

**数据来源与计算口径 / Source and calculation**

由资产的接入方式和执行位置确定；地理区域或测试结果不可替代执行位置。

Read asset integration type and execution placement, not geographic region or probe result.

**关联需求 / Related requirements**

- INT-REMOTE-04 · 选择资产执行位置 / Set asset execution placement [上游数据 / Data source]：远端资产位置来自登记时选择的运行边界。 / Remote placement is specified during asset registration.

### INT-ASSET-04 · 评测资产当前启用状态 / Evaluation asset activation state

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明某一固定版本能否参与新的配对和运行。

Show whether a pinned asset version is available for new pairings and runs.

**展示格式与交互表现 / Display and behavior**

区分启用和停用；启用并不表示任意环境和代理都已经通过配对测试。

Distinguish enabled from disabled. An enabled asset does not imply all possible environment and agent pairs have been validated.

**数据来源与计算口径 / Source and calculation**

读取该资产版本的启用标记。切换状态不能抹去历史运行保存的资产身份。

Read activation for that asset version; changes must not erase the identity captured by historical runs.

**关联需求 / Related requirements**

- INT-ASSET-05 · 查看固定资产的详情并核对配对 / Inspect a pinned asset and its pairing [口径联动 / Related behavior]：配对检查还须另外核验两个启用资产能否协作。 / Pair checks separately establish whether two enabled assets can work together.

### INT-ASSET-05 · 查看固定资产的详情并核对配对 / Inspect a pinned asset and its pairing

入口动作 / Entry action

**功能说明 / Purpose**

核对交互环境的动作、观察和代理配置能否组成可执行的评测回合。

Inspect whether the environment actions, observations and agent configuration can form an executable evaluation episode.

**入口状态与点击交互 / Availability and activation**

进入所选版本详情，显示环境、工具和配对结果。查看不触发试跑，管理员须另行发起检查。

Open the selected version’s details, tools and pairing state. Viewing does not execute a trial; an administrator starts a check explicitly.

**关联需求 / Related requirements**

- INT-ASSET-02 · 环境或代理名称与固定版本 / Environment or agent identity and pinned version [上游数据 / Data source]：固定版本是解释和复用配对回执的前提。 / A pinned version is needed to interpret and reuse the pairing receipt.

### INT-REMOTE-01 · 选择登记环境或代理 / Choose environment or agent registration

表单配置 / Form field

**配置项说明 / Configuration**

标明本次接入的是提供业务状态与观察的环境，还是选择动作的代理。

Distinguish an environment providing business state and observations from the agent selecting actions.

**输入校验与联动规则 / Validation and dependencies**

只能选一种资产角色，不能因为二者共享服务地址就当作同一个接口契约。

Select exactly one asset role. A shared endpoint does not make the environment and agent contracts interchangeable.

**写入字段定义 / Stored field**

保存资产类型，与固定版本、名称共同描述本次接入对象。

Store the asset kind alongside its fixed version and business name.

**关联需求 / Related requirements**

- INT-REMOTE-09 · 保存待验证的交互资产 / Save an interactive asset pending validation [口径联动 / Related behavior]：保存登记时必须知道资产在交互中的角色。 / Registration needs the asset’s role within the interaction.

### INT-REMOTE-02 · 命名外部交互资产 / Name an external interactive asset

表单配置 / Form field

**配置项说明 / Configuration**

给评测环境或代理一个能辨认业务用途的名字。

Give an external evaluation environment or agent a recognizable business name.

**输入校验与联动规则 / Validation and dependencies**

去除首尾空白后必填，最多七十字符。名称用于展示，不能把它当作可调用地址。

Require a trimmed name of up to 70 characters. A display name is not a callable address.

**写入字段定义 / Stored field**

与接入类型、固定版本和连接描述一起登记，避免重名资产被静默覆盖。

Register the name with asset type, fixed version and connection description rather than silently replacing assets with the same name.

**关联需求 / Related requirements**

- INT-ASSET-02 · 环境或代理名称与固定版本 / Environment or agent identity and pinned version [上游数据 / Data source]：名称和固定版本共同用于识别待配对资产。 / The name and pinned version identify the intended asset.

### INT-REMOTE-03 · 固定外部资产版本 / Pin the external asset version

表单配置 / Form field

**配置项说明 / Configuration**

明确哪次服务发布参与评测，防止下次复跑时实际切到另一份服务。

Identify the service release being evaluated so later runs do not silently use a different release.

**输入校验与联动规则 / Validation and dependencies**

版本不能为空，最多四十字符；使用可稳定定位的版本标识，不从名称猜测。

Require a nonempty version up to 40 characters. Use an identifiable release rather than inferring one from the name.

**写入字段定义 / Stored field**

将版本作为接入草稿身份的一部分；新版本须重新验证兼容性和连通性。

Include the version in the draft identity. A new version needs its own compatibility and connectivity checks.

**关联需求 / Related requirements**

- INT-ASSET-02 · 环境或代理名称与固定版本 / Environment or agent identity and pinned version [口径联动 / Related behavior]：资产列表按固定版本区分各次登记。 / The asset list distinguishes registrations by pinned version.

### INT-REMOTE-04 · 选择资产执行位置 / Set asset execution placement

表单配置 / Form field

**配置项说明 / Configuration**

说明评测动作将交给客户网络中的已有服务还是平台托管服务。

Specify whether actions will run in the customer network or in a platform-hosted service.

**输入校验与联动规则 / Validation and dependencies**

仅支持客户侧与平台托管两种位置，选择位置不创建实例或改变网络授权。

Offer customer-side and platform-hosted placement. Choosing placement neither provisions an instance nor grants network access.

**写入字段定义 / Stored field**

保存为当前接入资产的执行位置，供后续连通性验证采用对应网络路径。

Record execution placement on the asset for later connectivity checks over the corresponding network path.

**关联需求 / Related requirements**

- INT-ASSET-03 · 交互资产的执行位置 / Execution location of an interactive asset [口径联动 / Related behavior]：详情展示的执行位置应与登记时一致。 / Displayed execution placement must agree with registration.

### INT-REMOTE-05 · 选择交互观察的输入格式 / Choose the observation format

表单配置 / Form field

**配置项说明 / Configuration**

说明代理要接收结构化观察还是图像，以便在试跑前发现格式不匹配。

Specify structured or image observations so incompatibilities can be identified before a trial.

**输入校验与联动规则 / Validation and dependencies**

每份登记选一个格式。不能把图像接口仅凭文件名声明为支持结构化观察。

Choose one format per registration. A filename alone cannot establish support for structured observations.

**写入字段定义 / Stored field**

保存观察类型，兼容性检查比较环境输出与代理可接收类型；此声明不代替真实试跑。

Record the observation type and compare environment output with accepted agent inputs. Declarations do not replace an actual trial.

**关联需求 / Related requirements**

- INT-ASSET-05 · 查看固定资产的详情并核对配对 / Inspect a pinned asset and its pairing [口径联动 / Related behavior]：配对详情需要检查两端是否使用兼容的观察格式。 / Pair review needs compatible observation formats on both ends.

### INT-REMOTE-06 · 登记资产端点或接入标识 / Record an asset endpoint or client identifier

表单配置 / Form field

**配置项说明 / Configuration**

为后续接入核验保留服务地址或客户端标识，而不用在任务中反复填写。

Record a service address or client identifier for subsequent connection review instead of entering it in every task.

**输入校验与联动规则 / Validation and dependencies**

最多二百五十字符，草稿可先留空。单纯填写地址不能视为服务已通过验证。

Allow up to 250 characters and permit omission in a draft. Recording an address does not verify the service.

**写入字段定义 / Stored field**

保存去除首尾空白的端点描述，不将鉴权测试值拼入地址或显示到资产列表。

Persist the trimmed endpoint description without embedding the credential test value in the address or list display.

**关联需求 / Related requirements**

- INT-REMOTE-09 · 保存待验证的交互资产 / Save an interactive asset pending validation [上游数据 / Data source]：草稿保存连接描述，正式连接仍需后续核验。 / The draft stores connection metadata pending actual verification.

### INT-REMOTE-07 · 设定交互资产的鉴权方式 / Set the asset authentication method

表单配置 / Form field

**配置项说明 / Configuration**

说明后续连接服务需要密钥、授权令牌，还是在受控内网中免鉴权。

Specify key authentication, delegated authorization or access within a trusted private network.

**输入校验与联动规则 / Validation and dependencies**

提供密钥、OAuth 或内网免鉴权；选择免鉴权时收起测试值，不把其他方式的凭证继续使用。

Offer an API key, OAuth or private-network access without credentials. Hide the test value for the last option and do not reuse credentials from another method.

**写入字段定义 / Stored field**

保存认证方式的类型，不保存本次临时录入的测试密钥。

Store the method identifier without retaining the temporary test secret.

**关联需求 / Related requirements**

- INT-REMOTE-08 · 临时录入鉴权测试值 / Enter a transient authentication test value [口径联动 / Related behavior]：鉴权方式决定是否需要显示临时测试输入。 / Authentication method determines whether a temporary test input applies.

### INT-REMOTE-08 · 临时录入鉴权测试值 / Enter a transient authentication test value

表单配置 / Form field

**配置项说明 / Configuration**

允许管理员在配置需要认证的服务时核对测试凭证，避免将明文写入接入草稿。

Allow a temporary credential to be entered for an authenticated service without writing its plaintext into the registration.

**输入校验与联动规则 / Validation and dependencies**

以遮蔽输入呈现，免鉴权模式不展示；保存登记不回显、不上传该值，也不据此宣称验证通过。

Mask the field and omit it for unauthenticated access. Saving registration neither uploads nor echoes the value and is not a successful probe.

**写入字段定义 / Stored field**

不进入持久化资产、指纹、操作日志或试运行输出；离开表单即释放。

Exclude the secret from stored assets, fingerprints, logs and trial outputs; discard it on leaving the form.

**关联需求 / Related requirements**

- INT-REMOTE-09 · 保存待验证的交互资产 / Save an interactive asset pending validation [权限约束 / Access policy]：保存草稿时必须剔除临时密钥原文。 / Saving a draft must exclude the transient secret.

### INT-REMOTE-09 · 保存待验证的交互资产 / Save an interactive asset pending validation

入口动作 / Entry action

**功能说明 / Purpose**

登记后续可继续检查的环境或代理，不把尚未接通的端点放入可运行候选。

Register an environment or agent for follow-up checks without admitting an unverified endpoint to runnable candidates.

**入口状态与点击交互 / Availability and activation**

校验管理权限、资产类型、名称和版本，保存非敏感配置及兼容性结果，状态保持未启用。保存失败保留表单，成功后显示接入草稿。

Validate management permission, kind, name and version. Save nonsensitive configuration and compatibility results with activation disabled. Preserve edits on failure and show the draft on success.

**关联需求 / Related requirements**

- INT-ASSET-04 · 评测资产当前启用状态 / Evaluation asset activation state [口径联动 / Related behavior]：登记成功与资产启用是两个不同状态。 / Registration and activation are distinct asset states.

### INT-MATCHES-01 · 当前列表命中的连接数 / Matching connections in the active list

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示当前页签中符合搜索和筛选条件的数据源或模型服务数量。

Count data sources or model services matching the search and filters on the active tab.

**展示格式与交互表现 / Display and behavior**

数字随查询更新，单位反映连接类型；列表分页不改变总数，空结果显示零。

Update on query changes and label the connection type. Pagination leaves the total unchanged; show zero for no matches.

**数据来源与计算口径 / Source and calculation**

在当前空间和访问权限内对筛选后的不同连接统计，先计数再截取单页行。

Count distinct matching connections within the workspace and access scope before selecting a page of rows.

**关联需求 / Related requirements**

- INT-NAV-02 · 查看模型服务连接 / Open model service connections [口径联动 / Related behavior]：切换模型服务页签会改用模型连接集合。 / Switching to model services selects the model-connection population.

### INT-ROWOPS-01 · 连接清单的逐行操作 / Actions for a connection row

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在一行内提供查看连接及可用的维护动作，让用户知道修改针对哪一个端点。

Expose inspection and permitted maintenance actions for an individual connection so the target endpoint is clear.

**展示格式与交互表现 / Display and behavior**

查看打开详情；维护入口根据类型、授权和连接来源显示，不让查看者直接覆盖接入配置。

Open reveals details. Maintenance depends on type, authorization and origin; viewers cannot overwrite configuration.

**数据来源与计算口径 / Source and calculation**

按当前行的连接标识定位记录，依据其来源与权限确定可执行的操作。

Resolve the record by its connection identity and determine allowed actions from origin and permissions.

**关联需求 / Related requirements**

- INT-EDIT-01 · 编辑连接或重新核对授权 / Edit or reauthorize a connection [触发目标 / Opens]：编辑入口必须打开所选连接的现有授权配置。 / Editing opens the existing authorization settings of the selected connection.

### INT-PAUSE-01 · 核对连接停用或重新启用 / Review disabling or reenabling a connection

入口动作 / Entry action

**功能说明 / Purpose**

在计划维护或授权收回时停止新的连接使用，也允许恢复已停用的连接。

Stop new use of a connection for maintenance or revoked authorization, or restore one that was disabled.

**入口状态与点击交互 / Availability and activation**

详情中根据实际状态显示停用或启用；点击先查看影响，单纯打开确认窗不能改变连接状态。

Offer disable or enable according to the stored state. First show the impact; opening confirmation alone must not change the connection.

**关联需求 / Related requirements**

- INT-HEALTH-01 · 连接当前可用性 / Current connection availability [口径联动 / Related behavior]：确认后列表应重新读取该连接的可用性。 / The list reloads availability after the change is confirmed.

## 文件与导出（14）

### SHL-NAV-06 · 打开交付下载中心 / Open the delivery center

入口动作 / Entry action

**功能说明 / Purpose**

查找已经生成或仍在处理的数据包，查看来源版本并取回就绪文件。

Find completed and pending packages, trace them to their source version and retrieve ready files.

**入口状态与点击交互 / Availability and activation**

拥有导出权限才显示侧栏入口。点击只打开当前空间且来源可读的交付列表，不选中某个历史文件，也不自动开始下载。

Show the sidebar entry only with export permission. Open deliveries readable in this workspace without selecting a historical artifact or starting a download.

**关联需求 / Related requirements**

- EXP-LIST-01 · 交付文件状态 / Export file status [触发目标 / Opens]：进入后可按文件状态只看可下载项或需要重试的记录。 / Filter the destination by readiness to find downloads or failed deliveries.

### EXP-PAGE-01 · 当前交付结果页 / Delivery page and result count

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明当前能查看多少份交付文件，以及眼前这十行在结果中的位置。

Show how many deliveries are accessible and where the current ten-row window sits in the result.

**展示格式与交互表现 / Display and behavior**

显示匹配总数、当前页和总页数；空结果仍显示共零条、第 1/1 页。数字不会把无权限文件的存在透露给访问者。

Display matches, current page and total pages. An empty result reads zero records, page 1 of 1. Never disclose restricted files through the count.

**数据来源与计算口径 / Source and calculation**

先校验 ExportFile 所在空间及来源版本的读权，再按来源和状态过滤。总页数等于匹配数除以十向上取整，最小为一；匹配数不按文件名去重。

Authorize files in the workspace and check source-version access before applying origin and status. Pages equal ceiling(matches / 10), with a minimum of one. Do not deduplicate matches by filename.

**关联需求 / Related requirements**

- EXP-LIST-01 · 交付文件状态 / Export file status [上游数据 / Data source]：一个文件从失败变为就绪时，要重新计算当前状态筛选下的条数。 / When retry changes a file to ready, recalculate matches for the selected status.

### EXP-PAGE-02 · 查看上一页交付文件 / Previous page of deliveries

筛选与视图 / Filter or view

**功能说明 / Purpose**

回看前一批交付文件，同时保留正在检查的来源与生成状态。

Review the preceding batch of deliveries without losing the active source or readiness filters.

**选项规则与联动交互 / Options and behavior**

每次只回退一页，第一页禁用；点击不启动下载、不改变文件状态。若结果减少导致页数不足，先回落到最后有效页。

Move back exactly one page and disable on the first. Do not download or change any file. If the result shrinks, clamp to the last valid page before navigating.

**关联需求 / Related requirements**

- EXP-PAGE-01 · 当前交付结果页 / Delivery page and result count [口径联动 / Related behavior]：当前页号决定是否还有可回看的前一批结果。 / The displayed page number determines whether an earlier batch exists.

### EXP-PAGE-03 · 查看下一页交付文件 / Next page of deliveries

筛选与视图 / Filter or view

**功能说明 / Purpose**

继续查看同一交付清单的后续记录，避免一次加载长列表。

Continue through the same set of deliveries without expanding it into an unbounded list.

**选项规则与联动交互 / Options and behavior**

当前页不足末页时前进一页，新页最多十条。只有十条或最后一页时不可继续；更改来源或文件状态后重新从第一页开始。

Advance one page only when another exists. Show at most ten records. Disable on the final page, including a single ten-record result; changing file origin or status restarts at page one.

**关联需求 / Related requirements**

- EXP-LIST-02 · 按交付来源筛选 / Filter by delivery source [口径联动 / Related behavior]：来源变化会丢弃旧页号，避免在更小的结果集中误显空页。 / Changing origin discards the old offset to avoid false empty pages.

### EXP-LIST-02 · 按交付来源筛选 / Filter by delivery source

筛选与视图 / Filter or view

**功能说明 / Purpose**

在同一个下载中心区分数据集整包、运行结果、精标交接包和知识包。文件扩展名相同也可能来自不同业务。

Distinguish dataset packages, run results, annotation handoffs and knowledge packages even when they share a file extension.

**选项规则与联动交互 / Options and behavior**

默认全部来源。切换来源保留文件状态，回到第一页；未开放知识工作台时不提供知识包选项。没有匹配文件时允许直接换回全部。

Start with all sources. Changing the source preserves the status and returns to page one. Offer knowledge packages only when the knowledge workspace is enabled. Keep the selector available for empty results.

**查询过滤规则 / Query semantics**

ExportFile.type（枚举）记录创建文件的业务类型。在调用者可读取的空间及版本内与所选类型精确匹配；不根据文件名推测类型。

ExportFile.type is the enumerated business origin recorded at creation. Match it exactly within readable workspace versions; do not infer it from the filename.

**关联需求 / Related requirements**

- EXP-LIST-01 · 交付文件状态 / Export file status [口径联动 / Related behavior]：来源和状态同时生效，可单独查看交接包中尚未就绪的任务。 / Combine origin and state to isolate pending handoff packages.

### EXP-COL-01 · 导出文件名 / Delivered filename

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标识使用者最终会收到的文件，保留生成时指定的扩展名。

Identify the file a recipient will receive, including its original extension.

**展示格式与交互表现 / Display and behavior**

显示完整名称，纯展示项。不同版本可生成同名文件，下载必须选择对应行的操作。

Show the stored filename as text. Versions may produce identically named files; use the action on the intended row to download.

**数据来源与计算口径 / Source and calculation**

ExportFile.name（非空字符串）由创建导出的业务提供；一次重试沿用原文件名，即使重建的任务标识不同。

ExportFile.name is the nonempty filename supplied by the originating export. A retry preserves it even though the new attempt has a different task identifier.

**关联需求 / Related requirements**

- EXP-FILE-01 · 下载就绪文件 / Download a ready file [口径联动 / Related behavior]：下载时把此名称交给浏览器，保留用户可识别的版本文件。 / Pass this name to the browser when saving the selected artifact.

### EXP-COL-02 · 交付来源与版本 / Delivery origin and version

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

回答文件由哪种业务、哪个数据集、哪个版本生成，以区分同名交付物。

Disambiguate similarly named artifacts by business origin, dataset and version.

**展示格式与交互表现 / Display and behavior**

先显示业务类型，再以斜杠分隔数据集和版本。该列只读；进入版本使用同行的来源按钮。

Show the origin type first, followed by dataset and version separated by a slash. This column is read-only; the source button on the row opens that version.

**数据来源与计算口径 / Source and calculation**

ExportFile.dataset（字符串）是来源数据集标识，version（字符串）是生成时的版本标识，type（枚举）是交付业务。发布新版本不改写历史文件的来源。

ExportFile.dataset and version are the dataset and version identifiers captured at export. The type enum identifies the originating operation. A later release does not change historical provenance.

**关联需求 / Related requirements**

- EXP-SRC-01 · 查看导出来源版本 / View export source version [上游数据 / Data source]：来源按钮用该列的两个标识定位，不从当前选中版本推断。 / Source navigation uses both stored identifiers, independent of the current version selector.

### EXP-COL-03 · 文件生成状态 / Artifact readiness

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分可交付的文件、尚在生成的文件和需要处理的失败记录。

Distinguish delivered bytes from work in progress and failed generation.

**展示格式与交互表现 / Display and behavior**

每行只显示一个状态徽章。处理中不能下载；就绪显示下载；失败提供重试。新尝试写完文件后才切换到可下载。

Show one status badge per row. Processing has no active download; ready offers download and failed offers retry. Mark ready only after persisting the bytes.

**数据来源与计算口径 / Source and calculation**

ExportFile.status（枚举）取处理中、可下载、失败。状态来自该条交付的当前尝试；不以文件名、大小或是否有旧副本推断成功。

ExportFile.status is the current attempt’s processing, ready or failed state. Neither filename, size nor an earlier copy implies success.

**关联需求 / Related requirements**

- EXP-RETRY-01 · 按原参数重试失败导出 / Rebuild a failed export [口径联动 / Related behavior]：重建期间状态先回到处理中；完成后该行才允许下载新文件。 / A retry restores processing before the replacement artifact becomes downloadable.

### EXP-COL-04 · 文件行可用操作 / Available delivery actions

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在一行内区分处理文件和追溯来源两个操作目的。

Separate obtaining the file from inspecting where it originated.

**展示格式与交互表现 / Display and behavior**

操作列标题本身不能排序或提交。前一个按钮随文件状态改变；后一个按钮查看来源版本，不触发下载。

The heading neither sorts nor submits. The first action changes with readiness; the second opens the source version without downloading.

**数据来源与计算口径 / Source and calculation**

根据 ExportFile.status（生成状态）决定是否能取得文件；定位目标使用 ExportFile.dataset 与 version（字符串标识）。进入列表和执行动作均须校验读权。

Use ExportFile.status to determine whether delivery is possible. ExportFile.dataset and version identify the navigation target. Check read access both at listing and activation.

**关联需求 / Related requirements**

- EXP-SRC-01 · 查看导出来源版本 / View export source version [触发目标 / Opens]：右侧按钮直接打开对应版本，文件失败也能追查输入。 / The second action opens the version even if generation failed.

### EXP-FILE-01 · 下载就绪文件 / Download a ready file

入口动作 / Entry action

**功能说明 / Purpose**

取回选中行对应的交付内容，在浏览器中按其原始文件名保存。

Retrieve the selected delivery and save it under its original filename.

**入口状态与点击交互 / Availability and activation**

仅文件可下载时启用。点击重新核对导出权限及来源版本，读取该行的字节并启动一次下载；成功记入下载审计。失去读权则显示原因，不交付文件。

Enable for ready files only. Recheck export permission and source readability, retrieve the row’s bytes, start one download and record the download event. If access was revoked, show the reason and deliver no bytes.

**关联需求 / Related requirements**

- EXP-COL-01 · 导出文件名 / Delivered filename [上游数据 / Data source]：建议保存名和扩展名来自此行文件名。 / The suggested save name and extension come from the selected file row.

### EXP-RETRY-01 · 按原参数重试失败导出 / Rebuild a failed export

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

失败发生在文件生成阶段时，允许按当时的版本和样本范围重新生成，避免使用者重选样本或意外导出最新草稿。

Recover from generation failure using the original version and sample selection, without making the user reconstruct the selection or export today’s draft.

**前置条件与完整交互规则 / Prerequisites and interaction**

只有仍有导出及来源读取权的人可重试失败记录。一次点击开始一次新尝试，不自动下载；生成时屏蔽重复提交。成功后行内出现下载按钮；仍然缺少来源则保留失败状态并显示原因。

Allow retry only for a failed record with export and source-read access. Start one new attempt without downloading. Block duplicate submissions during generation. Offer download on success; retain failure and show the reason if source material is unavailable.

**数据变更与后端接口契约 / Data changes and API contract**

POST /api/v1/exports/{exportId}/attempts 使用交付标识，不接受替换来源的参数。锁定失败记录后返回 202 和新的 attemptId（字符串）；无读权返回 403，非失败状态返回 409。ExportAttempt.previousTask 指向上一任务；从冻结版本按原 sampleIds 顺序生成 JSONL，保存字节成功后记录重试审计。

POST /api/v1/exports/{exportId}/attempts takes the delivery identifier and accepts no source overrides. Lock the failed record; return 202 with a new string attemptId, 403 for revoked access or 409 for an ineligible state. ExportAttempt.previousTask identifies the preceding job. Serialize the captured sampleIds in order from the frozen version. Audit the retry after the bytes are stored.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

一份来源版本可产生多份交付，一份交付可经历多次尝试。失败 → 取得执行权 → 处理中 → 文件就绪；若快照或样本缺失则回到失败。用户随后点击下载，产生独立下载事件。

One source version can yield many deliveries; one delivery can have several attempts. Move from failed through an exclusive processing claim to ready, or back to failed if a snapshot or member is missing. A subsequent user download creates a separate event.

**关联需求 / Related requirements**

- EXP-FILE-01 · 下载就绪文件 / Download a ready file [触发目标 / Opens]：只有本次重建完成后，才开放新文件的下载入口。 / Enable download of the replacement only after this attempt completes.

### EXP-LIST-01 · 交付文件状态 / Export file status

筛选与视图 / Filter or view

**功能说明 / Purpose**

按文件是否已就绪筛选交付记录，区分等待处理的文件与已经可以下载的结果。

Separate ready downloads from work in progress and failed deliveries.

**选项规则与联动交互 / Options and behavior**

默认全部；可单选可下载、处理中、失败。与来源类型同时过滤；改变条件回到第一页，每页十条。无可访问文件时保留控件并说明没有匹配结果。

Start with All and allow Ready, Processing or Failed. Intersect status with source type. Changing either resets to page one with ten records per page. Retain controls and show an empty message when nothing accessible matches.

**查询过滤规则 / Query semantics**

ExportFile.status (enum) 是交付状态。先按空间、文件下载权、来源版本可读性筛选，再按状态匹配；无权记录既不出现在列表也不计入条数。

ExportFile.status (enum) is the delivery state. Check workspace, download permission and source-version readability before status matching. Unauthorized rows contribute neither records nor counts.

**关联需求 / Related requirements**

- EXP-SRC-01 · 查看导出来源版本 / View export source version [口径联动 / Related behavior]：结果行携带来源数据集和版本；追溯不依赖文件名。 / Matching rows carry the originating dataset and version independently of the filename.

### EXP-SRC-01 · 查看导出来源版本 / View export source version

入口动作 / Entry action

**功能说明 / Purpose**

从导出的文件回到生成它的版本，避免把历史交付与今天的草稿内容混为一谈。

Return from a delivered file to the version that produced it rather than the current draft.

**入口状态与点击交互 / Availability and activation**

点行内“查看来源版本”跳至该记录的数据集概览，带入已记录的数据集标识和版本号。无需先下载文件；导航时重新检查读取权，不因为持有文件名而授予权限。

Open the row’s dataset overview using the recorded dataset identifier and version. Download is not required. Check read access again on navigation; possession of a filename grants no access.

**关联需求 / Related requirements**

- OVW-KPI-01 · 本版数据 / Version sample count [触发目标 / Opens]：打开后概览统计的是文件对应版本的成员，而非最新草稿成员。 / The destination overview counts members in the export’s originating version.

### EXP-AUDIT-01 · 下载操作审计回执 / Download audit receipt

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让操作者确认这次下载请求已记入审计，便于以后按来源版本核对是谁取用了文件。

Confirm the download request was recorded so a reviewer can trace file access by actor and originating version.

**展示格式与交互表现 / Display and behavior**

只有分发文件并记录事件后才显示成功提示。提示不代表浏览器已将全部字节写入用户磁盘；权限或审计失败时显示对应错误。

Show success after file delivery is initiated and the event is recorded. This does not attest that every byte reached local disk. Report permission or audit errors separately.

**数据来源与计算口径 / Source and calculation**

审计事件引用本次文件、数据集、来源版本、运行标识与执行身份。重建任务和下载是两次不同操作，各保留自己的记录。

The event identifies the file, dataset, originating version, run and actor. Rebuilding an export and downloading it are separate events with distinct records.

**关联需求 / Related requirements**

- EXP-FILE-01 · 下载就绪文件 / Download a ready file [上游数据 / Data source]：回执针对用户刚执行的下载，不以列表“可下载”状态代替事件。 / The receipt follows an actual download action, not merely a Ready badge.

## 空间设置（122）

### SHL-NAV-07 · 打开空间治理设置 / Open workspace settings

入口动作 / Entry action

**功能说明 / Purpose**

由空间管理者维护空间信息、成员、账单、安全访问和审计记录。

Let workspace managers maintain workspace details, membership, billing, access controls and audit history.

**入口状态与点击交互 / Availability and activation**

只向有空间管理权限的身份显示。点击主导航进入设置首页；只有显式选择审计页签或使用审计深链时才展示日志。打开设置不提交任何修改。

Expose Settings to workspace managers. Sidebar navigation opens the settings landing page. Show the audit log only after choosing its tab or opening its deep link. Opening settings submits no changes.

**关联需求 / Related requirements**

- SET-AUD-01 · 按操作类型查看审计日志 / Filter audit events by type [触发目标 / Opens]：审计页签是治理视图的一部分，可用操作类型筛选历史事件。 / The audit tab within governance filters historical events by action type.

### SET-PAGE-01 · 审计命中条数与页码 / Audit result count and page position

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

告诉审阅人筛选后共有多少条匹配的操作记录，不把当前页行数误作事件总数。

Tell a reviewer how many operations match, distinct from the number of rows currently visible.

**展示格式与交互表现 / Display and behavior**

与上一页、下一页并列，以一为起始页码。空结果显示零条、第 1/1 页；十一个匹配事件显示两页。

Place the count beside the paging controls using one-based numbering. Zero matches show page 1 of 1; eleven events require two pages.

**数据来源与计算口径 / Source and calculation**

取当前空间内命中操作类型且命中搜索条件的事件数。每条事件计一次，多次操作同一对象不能合并；总页数为匹配数除十上取整，至少为一。

Count events in the workspace that satisfy both type and text filters. Repeated operations on one object remain separate events. Page count is ceiling(matches / 10), at least one.

**关联需求 / Related requirements**

- SET-AUD-03 · 按操作人或对象搜索审计日志 / Search audit actors and targets [上游数据 / Data source]：输入新的操作人或对象后，应先重新计数，再展示第一页。 / Recount when actor or object search changes before displaying the first page.

### SET-PAGE-02 · 回看较新的审计记录 / Return to newer audit events

筛选与视图 / Filter or view

**功能说明 / Purpose**

按审计发生时间倒序回到更靠前的记录，用来比对一次操作之前和之后的变化。

Move toward newer events in reverse chronological order when comparing related activity.

**选项规则与联动交互 / Options and behavior**

点击上一页保留当前操作类型和关键词，页号减一；在第一页禁用。翻页不会生成新的审计事件，也不会标记事件已处理。

Previous retains type and query and decrements the page once. Disable it on the first page. Paging creates no audit event and does not acknowledge the events being reviewed.

**关联需求 / Related requirements**

- SET-AUD-04 · 审计发生时间 / Audit event time [口径联动 / Related behavior]：事件按发生时刻倒序排列，上一页始终指向较新的那一批。 / Descending event time means the preceding page contains newer records.

### SET-PAGE-03 · 继续查看较早的审计记录 / Continue to older audit events

筛选与视图 / Filter or view

**功能说明 / Purpose**

在不改变审阅条件的情况下查看更早一批事件。

Inspect an older batch of events under the same review criteria.

**选项规则与联动交互 / Options and behavior**

下一页每次前进十条，末页禁用；尾页不足十条时只展示剩余事件。点击不改变导出范围，导出仍包含所有匹配页。

Advance by ten and disable on the last page. A partial final page contains only the remaining events. Paging does not narrow CSV export, which includes all matching pages.

**关联需求 / Related requirements**

- SET-AUD-02 · 导出审计 CSV / Export audit CSV [口径联动 / Related behavior]：分页只限制表格，不能使导出的事件数误变为十条。 / The visible ten-row window must never become the export limit.

### SET-AUD-04 · 审计发生时间 / Audit event time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

标明动作实际发生的时间，以便把同一对象上的连续操作按先后还原。

Reconstruct the order of changes to an object using the time each event occurred.

**展示格式与交互表现 / Display and behavior**

按浏览器时区显示到分钟，格式为 YYYY-MM-DD HH:mm；鼠标悬停可查看带时区的原始时间。无时间时显示破折号。默认较新的事件在前。

Show local browser time to the minute as YYYY-MM-DD HH:mm. Hover for the original timestamp and offset. Use a dash when absent. Newest events appear first.

**数据来源与计算口径 / Source and calculation**

AuditEvent.at（带时区的时间戳）记录事件时刻。按绝对时刻降序排列后再分页；相同分钟的两条记录仍是两个事件。

AuditEvent.at is the timestamp with offset. Sort by instant before pagination. Two events rendered in the same minute remain distinct records.

**关联需求 / Related requirements**

- SET-AUD-02 · 导出审计 CSV / Export audit CSV [口径联动 / Related behavior]：导出时间与表格采用同一显示精度，方便跨页比对事件。 / CSV uses the same display precision so reviewers can compare events across pages.

### SET-AUD-05 · 审计操作人 / Audit actor

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

辨认动作由哪位成员或系统执行；操作对象的负责人不一定是操作人。

Identify the member or system that acted, independently of the target object’s owner.

**展示格式与交互表现 / Display and behavior**

成员显示姓名，事件带角色时附角色；没有成员身份的系统事件显示“系统”。此列不提供用户切换。

Display the member name and recorded role when supplied. System-originated events without a member display System. The cell cannot switch identity.

**数据来源与计算口径 / Source and calculation**

AuditEvent.actor（可空字符串）记录执行者展示名；role（可空字符串）是事件所记角色。历史记录不按今天的成员角色重新计算。

AuditEvent.actor is the nullable actor display name and role is the nullable role recorded for the event. Do not reconstruct historical roles from current membership.

**关联需求 / Related requirements**

- SET-AUD-03 · 按操作人或对象搜索审计日志 / Search audit actors and targets [口径联动 / Related behavior]：审阅人可把已知的操作人姓名输入搜索框以缩小日志范围。 / Reviewers can enter the recorded name in search to narrow the log.

### SET-AUD-06 · 审计动作说明 / Recorded audit action

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

允许审阅人读出发生的具体变化，包括生成交付物与后来下载它的区别。

Tell reviewers exactly what happened, distinguishing generation of a delivery from its subsequent download.

**展示格式与交互表现 / Display and behavior**

以简短徽章显示该次动作，不提供重复执行入口。有具体说明时优先显示说明，否则显示该事件的类型。

Show a read-only action badge. Prefer the event description and fall back to its type. Clicking the description must not repeat the recorded action.

**数据来源与计算口径 / Source and calculation**

AuditEvent.action（字符串）是发生时记下的操作说明；event_type（字符串）是供筛选的动作分类。同类动作描述中可以含不同文件名。

AuditEvent.action is the description captured at execution; event_type classifies it for filtering. Several events of one type may describe different filenames.

**关联需求 / Related requirements**

- SET-AUD-01 · 按操作类型查看审计日志 / Filter audit events by type [口径联动 / Related behavior]：操作类型下拉归并同一类动作，不为每个文件名单设一项。 / The type selector groups actions without creating an option per filename.

### SET-AUD-07 · 审计目标对象 / Audit target object

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

显示一次动作作用于哪份数据资产或哪个空间，帮助区分同一人连续执行的相似操作。

Distinguish similar actions by the data asset or workspace each action affected.

**展示格式与交互表现 / Display and behavior**

资产事件显示记录的对象名称或数据集标识；空间级事件显示空间。此列不把目标当作出站链接。

Display the recorded object name or dataset identifier for an asset event, and the workspace for a workspace event. Do not turn the cell into an external link.

**数据来源与计算口径 / Source and calculation**

AuditEvent.target（字符串）标识事件作用对象，space（字符串）是所属工作空间。查询先限制工作空间，再读取目标；不可将其他空间的同名对象并入结果。

AuditEvent.target identifies the affected object; space identifies its workspace. Scope the query by workspace before resolving targets so names shared across tenants remain distinct.

**关联需求 / Related requirements**

- SET-AUD-03 · 按操作人或对象搜索审计日志 / Search audit actors and targets [口径联动 / Related behavior]：在搜索框输入对象名可查看同一对象上的不同动作。 / Search the displayed object name to review different actions against it.

### SET-AUD-08 · 审计执行结果 / Audit outcome

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分已经执行的动作、被策略拦截的请求和尝试执行后失败的请求。

Separate completed actions from policy blocks and operations that attempted execution but failed.

**展示格式与交互表现 / Display and behavior**

每行显示成功、已拦截或失败的文字徽章，不能仅靠颜色区分；拦截和失败都不表示目标对象已按请求修改。

Use a labeled Success, Blocked or Failed badge per row. Do not rely on color or imply that a blocked or failed request changed its target.

**数据来源与计算口径 / Source and calculation**

AuditEvent.status（枚举）为成功、已拦截、失败。旧事件只有说明时，先识别拒绝或拦截，再识别失败；普通已执行记录归到成功。每个事件只显示一个结果。

AuditEvent.status is success, blocked or failed. For older events that contain only a description, recognize denials first and failures second; ordinary completed activity is successful. Show one outcome per event.

**关联需求 / Related requirements**

- SET-AUD-02 · 导出审计 CSV / Export audit CSV [口径联动 / Related behavior]：CSV 的结果列沿用同一分类，导出后仍能区分拒绝和失败。 / CSV preserves this classification so review outside the workspace distinguishes denial from failure.

### SET-MEM-01 · 搜索空间成员 / Search workspace members

筛选与视图 / Filter or view

**功能说明 / Purpose**

按姓名或邮箱定位现有成员，便于核对席位和角色；待接受邀请不属于现有成员。

Locate current members by name or email to check seats and roles. A pending invitation is not a current member.

**选项规则与联动交互 / Options and behavior**

初始搜索为空。键入后立即与角色条件取交集，清除搜索不会清除角色筛选。每页十人，筛选变化回第一页。搜索只改变列表，不修改成员或角色。

Start empty. Intersect typed text with the selected role immediately. Clearing text preserves the role filter. Show ten members per page, reset to page one when the query changes, and never alter a membership through search.

**查询过滤规则 / Query semantics**

WorkspaceMembership.account_id (string) 关联当前空间成员和账号；Account.email 与 Account.name (string) 分别是登录邮箱和展示姓名。只搜索已有成员的姓名和邮箱，不包含其他空间或待接受邀请。

WorkspaceMembership.account_id (string) joins workspace membership to its account. Account.email and Account.name (strings) hold login email and display name. Search current members only; exclude other workspaces and outstanding invitations.

**关联需求 / Related requirements**

- SET-AUD-03 · 按操作人或对象搜索审计日志 / Search audit actors and targets [口径联动 / Related behavior]：在成员列表确认人员后，可用其姓名在审计日志查找该成员执行过的操作。 / After identifying a member here, use the name to find that person’s actions in the audit log.

### SET-AUD-01 · 按操作类型查看审计日志 / Filter audit events by type

筛选与视图 / Filter or view

**功能说明 / Purpose**

在安全审阅时单独查看一种动作，例如仅检查版本修改记录。

Isolate one class of activity during a security review, such as changes to dataset versions.

**选项规则与联动交互 / Options and behavior**

默认“全部”。下拉只列当前空间记录中实际出现的非空类型，去重后单选。选择类型或切回全部时保留搜索文字，返回第 1 页。

Default to All. Offer each nonempty event type found in the current workspace once. Selecting one or restoring All retains the search text and returns to page one.

**查询过滤规则 / Query semantics**

AuditEvent.event_type (string) 是单次事件的动作类型。先限制所属空间，再按类型精确匹配；选择“全部”时不传类型限制。

AuditEvent.event_type (string) classifies one event. Scope to the current workspace first and match the type exactly; omit the type constraint for All.

**关联需求 / Related requirements**

- SET-AUD-02 · 导出审计 CSV / Export audit CSV [口径联动 / Related behavior]：导出使用这两项筛选的交集，不受当前页号限制。 / The export uses the same intersection regardless of page number.

### SET-AUD-03 · 按操作人或对象搜索审计日志 / Search audit actors and targets

筛选与视图 / Filter or view

**功能说明 / Purpose**

从当前空间找出与某位成员或某份数据集有关的操作记录。

Locate events involving a named member or dataset within the current workspace.

**选项规则与联动交互 / Options and behavior**

搜索框默认空白。键入后立即回到第 1 页，保留所选操作类型。无命中时显示空表；清空文字即恢复该类型下的全部记录。

Start with an empty search. Typing returns to page one while preserving the selected event type. Show an empty result for no matches; clearing the text restores all events of that type.

**查询过滤规则 / Query semantics**

对当前空间事件的 actor（操作人姓名）、target（对象名）、action（操作说明）三个字符串分别作不区分大小写的包含匹配；任一匹配即保留，并与操作类型条件取交集。

Match the query as a case-insensitive substring of actor (display name), target (object name), or action (description), all strings. Keep a record if any field matches and it satisfies the selected type.

**关联需求 / Related requirements**

- SET-AUD-02 · 导出审计 CSV / Export audit CSV [口径联动 / Related behavior]：导出跨页读取当前关键字命中的全部日志；搜索空结果时，CSV 只有列名。 / CSV export includes every matching page; when the search finds nothing, only the column headings are exported.

### SET-AUD-02 · 导出审计 CSV / Export audit CSV

入口动作 / Entry action

**功能说明 / Purpose**

将本次筛选得到的全部审计事件交给审阅人，包括不在当前分页的记录。

Give reviewers all matching audit events, including those outside the current page.

**入口状态与点击交互 / Availability and activation**

点击后下载 audit-log.csv。列依次为时间、操作人、动作、目标、状态；用双引号转义单元格，避免以公式起始字符开头的文本被表格软件执行。空结果仍导出标题行。导出不改变事件状态。

Download audit-log.csv with time, actor, action, target and status in that order. Quote and escape cells; neutralize text starting with spreadsheet formula characters. Keep the header when there are no matches. Export does not change events.

**关联需求 / Related requirements**

- SET-AUD-01 · 按操作类型查看审计日志 / Filter audit events by type [上游数据 / Data source]：读取当前空间筛选后的所有事件，而不是抓取表格上可见的十行。 / Read all filtered workspace events, not the ten rows rendered on screen.

### SET-BUDGET-01 · 月度预算点数 / Monthly credit budget

表单配置 / Form field

**配置项说明 / Configuration**

以平台点数设置本空间当月预计消耗的参照值，供负责人按消耗比例收预警。

Set the workspace’s expected monthly spend in platform credits so its owner can receive a usage warning at a chosen fraction of budget.

**输入校验与联动规则 / Validation and dependencies**

要求有限正数，零不是无限预算。停用告警时保留预算，重新启用无需重填。

Require a finite positive number. Zero does not mean unlimited. Preserve the budget when alerts are disabled so enabling them again does not require re-entry.

**写入字段定义 / Stored field**

保存空间预算点数，单位与消费流水一致。该数不是可用余额，调高预算不会增加点数。

Persist a budget denominated in ledger credits. It is separate from available balance; raising it cannot grant credits.

**关联需求 / Related requirements**

- SET-BUDGET-02 · 消耗达到预算多少时告警 / Usage threshold as a share of budget [口径联动 / Related behavior]：阈值以月度预算为分母计算告警触发点。 / The percentage threshold uses the monthly budget as its denominator.

### SET-BUDGET-02 · 消耗达到预算多少时告警 / Usage threshold as a share of budget

表单配置 / Form field

**配置项说明 / Configuration**

允许负责人在预算用尽前获知消耗进展，例如预算一万点、阈值八成时在消耗八千点提醒。

Notify the owner before exhausting the budget: an 80 percent threshold on ten thousand credits corresponds to eight thousand spent.

**输入校验与联动规则 / Validation and dependencies**

受理百分之一到百分之一百；百分之一百表示达到预算时才通知，空值、零和超上限值不可保存。

Accept one through one hundred percent. At one hundred, notify when the budget is reached. Reject empty, zero and above-range values.

**写入字段定义 / Stored field**

按百分数保存；以本周期消费点数除以月预算与之比较，不按剩余账户余额的比例计算。

Store a percentage. Compare it with cycle spend divided by monthly budget, not with a fraction of remaining account balance.

**关联需求 / Related requirements**

- SET-BUDGET-01 · 月度预算点数 / Monthly credit budget [上游数据 / Data source]：阈值必须与同一空间同一策略的预算一起解释。 / Interpret the threshold with the budget from the same workspace policy.

### SET-BUDGET-03 · 启用空间预算提醒 / Enable workspace budget alerts

表单配置 / Form field

**配置项说明 / Configuration**

由空间负责人决定是否接收预算进度通知，使预算仍可用于内部核算而不必开启提醒。

Let the owner choose whether to receive usage alerts while retaining a budget for internal accounting.

**输入校验与联动规则 / Validation and dependencies**

开关先改变表单草稿，保存后生效；关闭只停止后续预算提醒，不影响流水和运行中任务。

The toggle edits a draft and takes effect on save. Switching it off stops future budget reminders without changing ledger entries or running jobs.

**写入字段定义 / Stored field**

将启用标记与月预算和阈值一起写入当前空间的告警策略，不影响其他空间。

Store the enabled flag alongside the budget and threshold in the current workspace’s policy without affecting another workspace.

**关联需求 / Related requirements**

- SET-BUDGET-04 · 保存空间预算告警策略 / Save the workspace budget policy [口径联动 / Related behavior]：保存动作决定本次开关变更何时生效。 / Saving determines when the changed alert setting takes effect.

### SET-BUDGET-04 · 保存空间预算告警策略 / Save the workspace budget policy

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

将负责人审核过的预算、阈值和提醒状态一次生效，避免使用新预算搭配旧阈值。

Apply the reviewed budget, threshold and alert status together so a new budget is never evaluated using an old threshold.

**前置条件与完整交互规则 / Prerequisites and interaction**

仅云版空间负责人可保存。对金额与百分比共同校验；任一不合法时保留草稿，并保留原有效策略。

Only a cloud workspace owner may save. Validate amount and percentage together; retain the draft and previous effective policy when either is invalid.

**数据变更与后端接口契约 / Data changes and API contract**

对当前空间原子更新预算点数、阈值百分比与告警启用标记。保存不创建充值订单，也不改动历史消费。

Atomically update the workspace budget, threshold percentage and alert flag. This creates no top-up order and does not modify historical spending.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

编辑 → 校验 → 已保存；无权限或校验失败时返回明确原因，只有成功后才显示保存回执。

Edit → validate → saved. Return an explicit reason for a permission or validation failure; show the saved receipt only after success.

**关联需求 / Related requirements**

- SET-BUDGET-03 · 启用空间预算提醒 / Enable workspace budget alerts [上游数据 / Data source]：告警是否启用与金额和阈值在同一份策略中提交。 / Alert enablement is submitted in the same policy as the amount and threshold.

### SET-LEDGER-01 · 点数流水发生时间 / Credit ledger event time

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

确定某笔用量在什么时候记账，供负责人按账期核对模型消费。

Identify when a usage entry was recorded so the owner can reconcile model consumption by billing period.

**展示格式与交互表现 / Display and behavior**

列表展示年月日和分钟，保留原时间供检查；未知时间留空态，不以当前浏览时间填充。

Display date and minute, retaining the underlying timestamp for inspection. An unknown timestamp stays unavailable rather than becoming the current viewing time.

**数据来源与计算口径 / Source and calculation**

读取空间中该流水的发生时间。重新打开账单、分页或提交充值申请均不得改写它。

Read the event time on that workspace ledger entry. Reopening billing, paging or requesting a top-up must not change it.

**关联需求 / Related requirements**

- SET-LEDGER-03 · 单笔点数变动 / Credits moved in one ledger entry [口径联动 / Related behavior]：时间确定哪一周期应计入该笔点数变动。 / The timestamp identifies the cycle to which this credit movement belongs.

### SET-LEDGER-02 · 点数流水项目说明 / Credit ledger description

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让财务或空间负责人知道该笔变动来自哪项业务，例如视觉检测试跑，而不是只看到一串金额。

Tell the workspace owner what activity caused a movement, such as a detection trial, instead of showing only an amount.

**展示格式与交互表现 / Display and behavior**

展示登记时的项目名称，按当前界面语言呈现标准项目；保留可区分不同用途的信息。

Display the recorded activity description, localizing standard activities while preserving the information that distinguishes their purpose.

**数据来源与计算口径 / Source and calculation**

取自同一条流水保存的业务摘要，不按点数正负推测模型名称或任务类型。

Read the description from the same ledger event. Do not guess a model or task type from the sign of its amount.

**关联需求 / Related requirements**

- SET-LEDGER-03 · 单笔点数变动 / Credits moved in one ledger entry [口径联动 / Related behavior]：项目及点数必须取自同一流水，才能逐笔对账。 / Use the same ledger entry for the description and amount so it can be reconciled.

### SET-LEDGER-03 · 单笔点数变动 / Credits moved in one ledger entry

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对每笔操作实际记账的点数，区分扣减与增加。

Review the credit movement actually posted for an operation and distinguish debits from additions.

**展示格式与交互表现 / Display and behavior**

以点数而非法币显示，保留正负方向；零点不伪装为付费消费。

Use credits rather than currency, preserving the direction of movement. Do not present a zero-credit entry as a paid charge.

**数据来源与计算口径 / Source and calculation**

直接读取该笔入账的带符号点数。待确认充值订单不构成流水，不提前增加余额。

Read the signed amount on the posted entry. A pending top-up order is not a ledger posting and does not increase the balance.

**关联需求 / Related requirements**

- SET-TOPUP-03 · 创建待确认的充值订单 / Create a pending credit top-up order [口径联动 / Related behavior]：提出充值申请与实际点数入账是不同事件。 / Requesting a top-up and posting credits are distinct events.

### SET-TOPUP-01 · 选择充值结算方式 / Select how a top-up will be settled

表单配置 / Form field

**配置项说明 / Configuration**

说明这笔点数申请准备通过在线支付、对公转账还是合同结算，供后续核对收款。

Specify whether credits will be settled online, by bank transfer or under a contract so the payment can be reconciled later.

**输入校验与联动规则 / Validation and dependencies**

三种方式单选，切换不改变申请点数。年度授权的内网空间不提供云点数充值入口。

Allow one of the three methods. Changing it retains the requested amount. An on-premises workspace with an annual license has no cloud top-up entry.

**写入字段定义 / Stored field**

将选定方式写入新订单，历史订单保留创建时的支付方式。

Write the selected method on the new order. Existing orders retain their original settlement method.

**关联需求 / Related requirements**

- SET-TOPUP-03 · 创建待确认的充值订单 / Create a pending credit top-up order [上游数据 / Data source]：订单需要保存申请人实际选择的结算渠道。 / The order records the settlement channel actually chosen by the requester.

### SET-TOPUP-02 · 填写申请充值的点数 / Enter the requested top-up credits

表单配置 / Form field

**配置项说明 / Configuration**

明确希望增加多少平台点数，避免把申请数量与人民币或美元金额混填。

Specify how many platform credits are requested rather than entering a currency amount in the credit field.

**输入校验与联动规则 / Validation and dependencies**

只接受正整数；空值、负数、零及小数均不创建订单。可在提交前修改，不改变当前余额。

Accept positive whole credits only. Blank, negative, zero and fractional amounts create no order. Edits before submission do not affect the balance.

**写入字段定义 / Stored field**

以点数存入当前空间的充值申请；在支付或合同结算确认前仅作为待结算的申请数量。

Store credits on the workspace top-up request. Until payment or contract settlement is confirmed this is a requested quantity only.

**关联需求 / Related requirements**

- SET-TOPUP-03 · 创建待确认的充值订单 / Create a pending credit top-up order [上游数据 / Data source]：正式创建订单时锁定当次申请的点数。 / Creating the order fixes the credit quantity requested at that time.

### SET-TOPUP-03 · 创建待确认的充值订单 / Create a pending credit top-up order

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

为后续支付和入账创建一条可追踪申请，使负责人能区分准备购买的点数与已到账点数。

Create a traceable request for settlement so the owner can distinguish requested credits from credits already posted.

**前置条件与完整交互规则 / Prerequisites and interaction**

仅云版空间负责人可创建。确认充值方式和正整数点数后提交；创建期间阻止重复点击。

Only a cloud workspace owner can create an order. Require a settlement method and positive whole credits and block repeated submission while creating it.

**数据变更与后端接口契约 / Data changes and API contract**

产生独立订单标识，保存空间、结算方式和申请点数，初态为待确认。本操作不扣款、不记入点数余额。

Issue a distinct order identity and record workspace, settlement method and requested credits with pending status. Do not charge or post credits at creation.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

填写 → 创建 → 列表出现待确认订单；校验失败提示原因并保留输入，不能展示入账成功。

Enter details → create → list the pending order. On a validation failure preserve inputs and explain the issue; never report that credits have posted.

**关联需求 / Related requirements**

- SET-TOPUP-02 · 填写申请充值的点数 / Enter the requested top-up credits [上游数据 / Data source]：订单数量来自提交时通过校验的申请点数。 / The order quantity comes from the validated credit amount at submission.

### SET-ORDER-01 · 充值或套餐申请编号 / Billing request identifier

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用独立编号追踪每次申请，区分金额相同的多笔订单。

Track each request under its own identifier so two orders for the same amount remain distinguishable.

**展示格式与交互表现 / Display and behavior**

列表保留完整编号；翻页、切换语言或重新读取订单时不重新编号。

Display the order identifier intact. Paging, changing language or reloading the list never renumbers orders.

**数据来源与计算口径 / Source and calculation**

取创建时分配的订单标识。套餐变更与充值申请共用列表，但各自拥有唯一编号。

Read the identity assigned at creation. Plan changes and top-ups share the list but each request has its own identifier.

**关联需求 / Related requirements**

- SET-TOPUP-03 · 创建待确认的充值订单 / Create a pending credit top-up order [上游数据 / Data source]：新建充值订单后用生成的编号核对回执。 / Reconcile the receipt for a new top-up using its issued identifier.

### SET-ORDER-02 · 订单结算方式或申请类型 / Order settlement method or request type

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区别需核对收款的充值申请和等待审批的套餐变更，明确下一步由谁处理。

Distinguish a top-up awaiting payment reconciliation from a plan change awaiting approval.

**展示格式与交互表现 / Display and behavior**

充值行列出选择的支付渠道；套餐变更行显示套餐变更申请，不误标在线支付。

For top-ups display the chosen payment channel; for plan changes show the request type rather than mislabeling it as online payment.

**数据来源与计算口径 / Source and calculation**

读取订单创建时保存的结算方式或申请类型，不使用当前表单所选值回填历史记录。

Read the method or request type recorded on order creation. Never backfill history from the current form selection.

**关联需求 / Related requirements**

- SET-TOPUP-01 · 选择充值结算方式 / Select how a top-up will be settled [上游数据 / Data source]：充值类订单使用创建时确定的支付方式。 / A top-up order uses the settlement method chosen when it was created.

### SET-ORDER-03 · 订单申请内容与数量 / Order subject and requested quantity

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明该次申请实际购买点数还是变更套餐，以便核对不同类型的订单。

Show whether the request concerns credits or a plan change so different orders can be reconciled correctly.

**展示格式与交互表现 / Display and behavior**

充值展示请求的点数；套餐变更展示目标套餐名称，不把非数字套餐名当作零点订单。

Show requested credits for a top-up and target plan for a plan change. A plan name is not a zero-credit order.

**数据来源与计算口径 / Source and calculation**

按订单自身记录的目标套餐或点数读取，不能用账户当前套餐或余额代替该次申请内容。

Use the order’s recorded plan or credit amount rather than substituting the account’s current plan or balance.

**关联需求 / Related requirements**

- SET-ORDER-01 · 充值或套餐申请编号 / Billing request identifier [口径联动 / Related behavior]：按申请编号追踪这一笔购买或变更的具体内容。 / The request identifier ties these details to the specific purchase or change.

### SET-ORDER-04 · 订单确认状态 / Order confirmation status

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

向发起人说明申请是否已完成结算，避免认为提交订单就已到账。

Tell the requester whether settlement has been confirmed so a submitted order is not mistaken for credited funds.

**展示格式与交互表现 / Display and behavior**

新申请显示待确认。不要在订单尚未结清时显示余额增加或套餐已经变更。

New requests show Pending. Do not report a higher balance or a changed plan before the order is settled.

**数据来源与计算口径 / Source and calculation**

状态属于该笔订单；只有可核对的支付或合同确认事件才能推进结算，申请成功回执不能代替到账凭据。

Status belongs to the order. Only a reconciled payment or contract confirmation can advance settlement; a request receipt is not proof of funds.

**关联需求 / Related requirements**

- SET-LEDGER-03 · 单笔点数变动 / Credits moved in one ledger entry [口径联动 / Related behavior]：点数是否真正入账须以对应流水核对，不能只看申请。 / Use the posted ledger movement to verify crediting, not the existence of a request.

### SET-RATEID-01 · 计价标尺对应的模型型号 / Model identifier on the rate card

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明参考单价适用于哪一个实际模型，使预算人员能区分同一供应商的多个型号。

Identify the exact model to which a reference price applies, distinguishing multiple offerings from the same provider.

**展示格式与交互表现 / Display and behavior**

每个型号独立一行，保留完整标识；同档模型可以有不同计价单位，不能据档位推断型号。

Show the full identifier on its own row. Models in one tier may use different units, so tier alone cannot identify a model.

**数据来源与计算口径 / Source and calculation**

读取可报价模型目录中该条目的稳定型号，与同一行的服务来源及费率关联。

Read the identifier on the priceable catalog entry and associate it with the provider and rate in that same row.

**关联需求 / Related requirements**

- MDL-RATE-01 · 模型单价和计费单位 / Model unit rate and billing unit [口径联动 / Related behavior]：需先确定具体型号才能解释对应的单价单位。 / The exact model is needed to interpret its associated rate and unit.

### SET-RATEORIGIN-01 · 费率所对应的服务来源与区域 / Provider and region for a listed model rate

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分调用由谁提供以及执行区域，避免将其他供应商或其他部署的费率用于预算。

Distinguish provider and execution region so budgets do not use rates from another deployment.

**展示格式与交互表现 / Display and behavior**

按模型登记的服务方与具体区域展示；私有部署展示登记位置，不把供应商总部当执行区域。

Display the registered service and specific region. For private deployments show the registered location, not the provider’s headquarters.

**数据来源与计算口径 / Source and calculation**

以本条报价所用服务目录记录为准；不得根据型号名称猜地区或把不同端点的费用合并。

Use the service record associated with this rate. Do not infer geography from the model name or combine charges from different endpoints.

**关联需求 / Related requirements**

- SET-RATEID-01 · 计价标尺对应的模型型号 / Model identifier on the rate card [上游数据 / Data source]：服务来源与同一行的模型标识共同界定价目。 / Provider and model identity together identify the priced offering.

### SET-PLANREQ-01 · 申请变更空间套餐 / Request a workspace plan change

入口动作 / Entry action

**功能说明 / Purpose**

让管理员按比较结果申请所需订阅方案，包括从当前方案降档或升级。

Allow administrators to request the chosen subscription after comparing it with the current plan, including downgrades.

**入口状态与点击交互 / Availability and activation**

只给非当前方案提供申请。登记目标方案和申请类型，确认前保持原授权与余额，不自动收款。

Offer requests only for other plans. Record the target and request type, preserving current entitlements and balance until confirmed; do not collect payment automatically.

**关联需求 / Related requirements**

- SET-ORDER-02 · 订单结算方式或申请类型 / Order settlement method or request type [口径联动 / Related behavior]：申请在订单列表中按套餐变更类型识别。 / The orders list identifies the request as a plan change.

### SET-RATES-01 · 查看三档模型用量计价标尺 / Inspect rates across three model tiers

入口动作 / Entry action

**功能说明 / Purpose**

让预算管理者在查看账单时比较不同档位的单位用量成本。

Help budget owners compare unit costs across model tiers while reviewing workspace billing.

**入口状态与点击交互 / Availability and activation**

展开显示各档位对应的计价单位和参考单价；这张价目表不能替代具体运行的报价或扣点流水。

Expand to show the unit and reference rate per tier. The rate card does not replace a run-specific quote or a posted debit.

**关联需求 / Related requirements**

- SET-LEDGER-03 · 单笔点数变动 / Credits moved in one ledger entry [口径联动 / Related behavior]：实际点数变动仍应以已入账的单笔流水为准。 / Use the posted transaction for the actual credit change.

### NTF-ROWOPS-01 · 对单条通知可执行的操作 / Actions on an individual notification

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

帮助接收人从一条事件通知打开对应对象，或单独处理它的阅读状态。

Let a recipient open the object associated with an event or address the reading state of that individual notification.

**展示格式与交互表现 / Display and behavior**

本行动作只作用于该事件，不代替全部标为已读；没有业务去向时保留可用的阅读操作。

Actions affect only this event, independently of marking the whole inbox read. Retain reading actions where no business destination exists.

**数据来源与计算口径 / Source and calculation**

使用通知身份、接收账号及事件关联目标解析可用操作，不依据同名标题猜测去向。

Resolve actions from notification identity, recipient and linked event target rather than guessing from the title.

**关联需求 / Related requirements**

- NTF-COL-03 · 本人通知阅读状态 / Personal notification read state [口径联动 / Related behavior]：单条阅读操作应反映在接收人的阅读状态列。 / A single-event read action updates the recipient’s read-state column.

### SET-TAB-01 · 查看空间常规信息 / Open general workspace information

入口动作 / Entry action

**功能说明 / Purpose**

确认当前所处空间及默认数据驻留区域，避免在同名资产之间混淆组织边界。

Inspect the active workspace and default data residency before acting on similarly named assets.

**入口状态与点击交互 / Availability and activation**

选择常规信息显示当前空间资料，并更新页签地址；此处展示空间信息不会修改任何存储桶或成员。

Open the current workspace details and reflect the tab in the address. Reading this information does not modify buckets or membership.

**关联需求 / Related requirements**

- SET-SPACE-02 · 空间默认数据驻留区域 / Default data residency [口径联动 / Related behavior]：常规信息中的默认区域只描述本空间。 / The residency default in General belongs only to the active workspace.

### SET-TAB-02 · 管理空间成员与角色 / Open workspace members and roles

入口动作 / Entry action

**功能说明 / Purpose**

核对谁占用席位以及每人可以执行哪些操作，区分成员管理与角色定义。

Inspect who occupies seats and which operations members may perform, distinguishing membership from role definitions.

**入口状态与点击交互 / Availability and activation**

具有成员或角色查看权限时提供入口。进入后只开放获准子页，切换页签不改变席位数和任何授权。

Offer the tab to accounts allowed to inspect membership or roles, exposing only authorized subviews. Navigation does not change grants or seat usage.

**关联需求 / Related requirements**

- SET-MEM-01 · 搜索空间成员 / Search workspace members [触发目标 / Opens]：成员清单支持继续定位要核对角色的账户。 / The member list can locate the account whose role needs review.

### SET-TAB-03 · 查看套餐与账单 / Open plans and billing

入口动作 / Entry action

**功能说明 / Purpose**

在云服务空间核对订阅方案、点数用量和预算，判断下次任务能否正常发起。

Inspect the subscription, credit consumption and budget for a cloud workspace before submitting more runs.

**入口状态与点击交互 / Availability and activation**

限有账务权限的负责人进入。展示当前空间账务，不因打开页签创建订单或修改额度；私有化授权有单独信息入口。

Limit this cloud billing view to the authorized owner. Opening the tab creates no order and changes no quota. Private license information has a separate destination.

**关联需求 / Related requirements**

- SET-PLAN-01 · 比较四档订阅套餐 / Compare subscription plans [触发目标 / Opens]：需要比较变更方案时再展开四档套餐明细。 / Open the plan comparison only when considering a subscription change.

### SET-TAB-04 · 查看安全与访问设置 / Open workspace access and security

入口动作 / Entry action

**功能说明 / Purpose**

确认组织当前的单点登录接入，并找到管理自己命令行令牌的位置。

Inspect organization sign-on and locate the personal command-line token controls.

**入口状态与点击交互 / Availability and activation**

按空间安全权限显示页签。组织身份提供方与个人令牌分开管理；打开状态卡不产生新令牌或修改登录策略。

Gate the tab by workspace security permissions. Organization identity providers and personal tokens remain separate. Opening this view neither issues a token nor changes sign-on policy.

**关联需求 / Related requirements**

- PRF-TAB-02 · 管理账号安全与命令行令牌 / Open account security and CLI tokens [触发目标 / Opens]：个人命令行凭证由其持有人在账户安全页管理。 / The credential owner manages personal CLI access from account security.

### SET-TAB-05 · 查看空间审计日志 / Open the workspace audit log

入口动作 / Entry action

**功能说明 / Purpose**

按空间追溯成员操作、资源更改和访问事件，便于核对结果与责任人。

Trace member actions, resource changes and access events within one workspace.

**入口状态与点击交互 / Availability and activation**

仅具审计查看权限时展示；进入后按记录查询，不重新执行已记录的操作。页签地址可回到同一空间的审计视图。

Offer only with audit access. Query existing records without replaying their actions. The tab address returns to this workspace’s audit view.

**关联需求 / Related requirements**

- SET-AUD-01 · 按操作类型查看审计日志 / Filter audit events by type [触发目标 / Opens]：进入后可通过审计筛选缩小排查范围。 / Audit filtering narrows the investigation after opening the log.

### SET-SPACE-01 · 当前空间名称 / Active workspace name

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

核对当前正在查看哪个组织的设置，同一账号在多个空间之间可以有不同角色。

Identify which organization owns the displayed settings, as an account may have different roles across workspaces.

**展示格式与交互表现 / Display and behavior**

只读显示当前空间名称，不以个人昵称或数据集负责人代替。切换空间后随已授权目标更新。

Display the active workspace name read-only. A personal nickname or dataset owner is not a substitute. Refresh after an authorized workspace switch.

**数据来源与计算口径 / Source and calculation**

以当前会话选择的有效空间标识读取名称；不得显示已经退出或不再具有成员资格的组织资料。

Resolve the name from the active authorized workspace identifier, excluding organizations the account has left or can no longer access.

**关联需求 / Related requirements**

- SET-TAB-01 · 查看空间常规信息 / Open general workspace information [口径联动 / Related behavior]：打开常规信息时必须读取当前空间而非上次缓存的空间。 / General information must resolve the active workspace, not a previously inspected one.

### SET-SPACE-02 · 空间默认数据驻留区域 / Default data residency

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明新资源未另选位置时使用哪个云区域，或是否限定在客户内网部署。

Identify the default cloud location for new resources or an on-premises residency boundary.

**展示格式与交互表现 / Display and behavior**

显示具体地点；私有部署显示内网环境。默认值不代表所有历史对象已迁移到这一位置。

Show the specific region, or the private environment for an on-premises deployment. A default is not evidence of migration of existing objects.

**数据来源与计算口径 / Source and calculation**

云部署读取工作空间区域配置；私有部署以本地部署域为准。实际对象的位置仍以其所属桶记录为准。

Read workspace region configuration in the cloud and the deployment domain on premises. Actual object residency remains a property of the containing bucket.

**关联需求 / Related requirements**

- STR-BUCKET-02 · 桶的物理云区域 / Bucket storage region [口径联动 / Related behavior]：核对某个具体对象位置时应使用桶的实际区域。 / Use the bucket’s physical region when verifying an individual object.

### SET-PLAN-01 · 比较四档订阅套餐 / Compare subscription plans

入口动作 / Entry action

**功能说明 / Purpose**

比较当前订阅与其他计划的费用和能力，决定是否向空间发起变更申请。

Compare pricing and included capabilities across the current plan and alternatives before requesting a change.

**入口状态与点击交互 / Availability and activation**

展开列出各档方案，仅非当前档显示申请入口。比较本身不登记订单、不扣款，也不自动扩充授权。

Expand the plans and offer a change request only for alternatives to the current tier. Comparing creates no order, charge or grant.

**关联需求 / Related requirements**

- SET-TAB-03 · 查看套餐与账单 / Open plans and billing [口径联动 / Related behavior]：当前订阅来自同一空间账单，不能以其他组织的方案作基准。 / The current subscription must come from the billing workspace being compared.

### PRF-TAB-01 · 维护个人基础资料 / Open personal profile details

入口动作 / Entry action

**功能说明 / Purpose**

查看或维护本人昵称、通知方式、语言等资料，供协作界面与通知投递使用。

Inspect or maintain personal display data, notification preferences and language used throughout collaboration.

**入口状态与点击交互 / Availability and activation**

从个人中心进入本人资料，切换不保存未提交变更。用户资料不应修改工作空间名称或登录主体标识。

Open the signed-in user’s profile. Tab navigation does not submit edits. Profile details must not rename a workspace or change the login identity.

**关联需求 / Related requirements**

- SET-SPACE-01 · 当前空间名称 / Active workspace name [口径联动 / Related behavior]：个人昵称与组织名称来自不同对象，编辑资料不可混用。 / The account display name and organization name belong to different entities.

### PRF-TAB-02 · 管理账号安全与命令行令牌 / Open account security and CLI tokens

入口动作 / Entry action

**功能说明 / Purpose**

在本人账号范围管理密码和可撤销的个人访问凭证。

Manage the signed-in account’s password and revocable personal access credentials.

**入口状态与点击交互 / Availability and activation**

进入只显示已有凭证的状态；不会自动生成新密钥。离开该页时清除一次性展示的明文，不应通过返回页签再次取回。

Opening shows credential status without minting a new secret. Clear one-time plaintext on leaving and never redisplay it by returning to the tab.

**关联需求 / Related requirements**

- SET-TAB-04 · 查看安全与访问设置 / Open workspace access and security [口径联动 / Related behavior]：空间安全设置可指引到个人凭证，但不代他人签发。 / Workspace security may link here but cannot issue another user’s personal credential.

### PRF-TAB-03 · 查看我的组织 / Open my organizations

入口动作 / Entry action

**功能说明 / Purpose**

核对本人已加入哪些工作空间及所承担的角色，区分已生效成员关系和待接受邀请。

Inspect active workspace memberships and roles separately from invitations awaiting acceptance.

**入口状态与点击交互 / Availability and activation**

按本人的有效成员记录列出组织。查看列表不切换空间；主动选择目标后才进入其授权范围。

List organizations from the caller’s active membership records. Viewing the list does not switch workspaces; entering one explicitly changes scope.

**关联需求 / Related requirements**

- PRF-TAB-04 · 处理发给我的空间邀请 / Open my workspace invitations [口径联动 / Related behavior]：尚未接受的邀请不应提前显示为组织成员关系。 / A pending invitation must not appear as active membership.

### PRF-TAB-04 · 处理发给我的空间邀请 / Open my workspace invitations

入口动作 / Entry action

**功能说明 / Purpose**

集中核对发往本人账号的加入邀请，在承诺占用席位前了解目标组织与角色。

Review invitations issued to this account and inspect the organization and offered role before accepting a seat.

**入口状态与点击交互 / Availability and activation**

仅列收件身份匹配的邀请，进入不等于接受。只有未过期的待处理邀请可接受或拒绝，处理后刷新状态。

Show invitations addressed to the current identity. Opening is not acceptance. Only pending, unexpired invitations are actionable; refresh after a decision.

**关联需求 / Related requirements**

- PRF-TAB-03 · 查看我的组织 / Open my organizations [口径联动 / Related behavior]：只有接受成功的邀请才会成为我的组织中的有效关系。 / Only an accepted invitation creates a membership under My Organizations.

### NTF-ALL-01 · 将空间通知全部标为已读 / Mark workspace notifications as read

入口动作 / Entry action

**功能说明 / Purpose**

一次清除本人在当前空间累积的未读标记，便于关注后续新事件。

Acknowledge the current user’s outstanding notifications within the active workspace.

**入口状态与点击交互 / Availability and activation**

包括当前类别过滤之外的未读消息，零未读时禁用。操作只改变本人阅读状态，不接受邀请、不处理失败任务，也不影响他人。

Include unread messages outside the current category filter. Disable at zero unread. Update only this reader’s state; do not accept invites, retry jobs or affect other users.

**关联需求 / Related requirements**

- SHL-NOTICE-03 · 标记单条通知为已读 / Mark one notification read [口径联动 / Related behavior]：全读操作与逐条阅读写入同一账户维度的已读标记。 / Bulk and individual acknowledgement update the same account-scoped markers.

### NTF-COL-01 · 通知标题 / Notification title

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

用事件发生时的摘要识别应当关注的任务、数据集或空间事项。

Identify the relevant job, collection or workspace event from the summary recorded when it occurred.

**展示格式与交互表现 / Display and behavior**

以通知标题显示，已读后保留同一文本；操作按钮另列，阅读标题不会重放业务动作。

Display the event title unchanged by reading state. Keep actions separate; reading a title never replays the event.

**数据来源与计算口径 / Source and calculation**

从账号有权查看的通知事件读取 title；标题不是路由标识，打开关联对象要使用事件的目标引用。

Read the title from the authorized notification. It is not a route key; use the event’s target reference to open related business data.

**关联需求 / Related requirements**

- SHL-NOTICE-04 · 从通知打开相关业务 / Open the business object of a notification [口径联动 / Related behavior]：查看相关业务需按事件目标跳转，不能按可能重复的标题匹配。 / Related navigation uses the event target rather than a possibly repeated title.

### NTF-COL-02 · 通知事件类别 / Notification category

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

区分运行完成、运行失败、共享、余额告警和系统公告等不同处理语境。

Distinguish finished or failed jobs, sharing changes, budget alerts and announcements.

**展示格式与交互表现 / Display and behavior**

类别使用稳定的业务名称；未读状态由独立字段展示，不能把类别颜色当作是否已处理的依据。

Use a stable category name. Reading state is separate; category styling does not indicate acknowledgement.

**数据来源与计算口径 / Source and calculation**

读取生成通知时登记的事件类型，不从通知标题猜测；筛选采用同一类型值。

Read the event type assigned when the notification was created, rather than inferring it from the title. Use that same value for filtering.

**关联需求 / Related requirements**

- SHL-NOTICE-02 · 按通知类型查看 / Filter by notification category [上游数据 / Data source]：按类型筛选以此列的标准值作比较。 / Notification filtering compares this category value.

### NTF-COL-03 · 本人通知阅读状态 / Personal notification read state

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

识别当前账号是否已经看过某个事件，和事件本身是否解决相互独立。

Distinguish whether the current account acknowledged an event from whether the underlying issue is resolved.

**展示格式与交互表现 / Display and behavior**

显示已读或未读，单条确认后立即反映，并与铃铛未读数同步；其他成员不应随之变为已读。

Show Read or Unread and refresh the bell count after acknowledgement. Other members’ read state must remain independent.

**数据来源与计算口径 / Source and calculation**

按空间、账号和通知标识读取阅读标记。重复确认幂等，不允许把同一条消息从未读合计中减两次。

Resolve state by workspace, account and notification identifier. Repeated acknowledgement is idempotent and must not decrement the unread total twice.

**关联需求 / Related requirements**

- SHL-NOTICE-03 · 标记单条通知为已读 / Mark one notification read [上游数据 / Data source]：行内标为已读操作更新的就是这一字段。 / The row acknowledgement updates this state.

### PRF-AVATAR-01 · 更换账户头像 / Replace the account avatar

表单配置 / Form field

**配置项说明 / Configuration**

为成员设置容易辨认的头像，避免同名成员在协作时混淆。

Give members a recognizable picture to distinguish accounts with similar names.

**输入校验与联动规则 / Validation and dependencies**

接受 PNG、JPEG 或 WebP，最多 150,000 字节；超限或格式错误时保留原图。选择后先预览，保存资料才生效。

Accept PNG, JPEG or WebP up to 150,000 bytes. Keep the previous picture on rejection and preview a valid selection before saving.

**写入字段定义 / Stored field**

将选中的图片关联到当前账户的头像，不使用文件名作为成员身份。

Attach the selected picture to the signed-in account. A filename is never a member identifier.

**关联需求 / Related requirements**

- PRF-SAVE-01 · 保存个人联系资料 / Save personal contact details [口径联动 / Related behavior]：头像与其他资料在保存后一起更新。 / Saving the profile commits the selected avatar.

### PRF-EMAIL-01 · 登录邮箱 / Sign-in email address

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

说明当前编辑的是哪个账号，区分登录身份与接收通知的联系方式。

Identify the account being edited separately from the address that receives notifications.

**展示格式与交互表现 / Display and behavior**

完整显示当前登录邮箱，只读；保存资料不能借此换绑其他账号。

Show the signed-in address read-only. Saving contact details cannot transfer the account to a different address.

**数据来源与计算口径 / Source and calculation**

取自已认证账户；工作空间邀请地址、昵称和通知邮箱均不能覆盖该值。

Read the authenticated account identity, independent of its invitations, display name or notification address.

**关联需求 / Related requirements**

- AUTH-MAIL-01 · 账号邮箱 / Account email address [上游数据 / Data source]：身份验证成功的邮箱决定资料所属账户。 / The authenticated email identifies the account that owns this profile.

### PRF-NAME-01 · 个人昵称 / Personal display name

表单配置 / Form field

**配置项说明 / Configuration**

设置协作者识别本人时看到的名称，无需以登录邮箱作为称呼。

Set the name colleagues see instead of using a sign-in address as a personal name.

**输入校验与联动规则 / Validation and dependencies**

允许修改既有昵称；全空白不可保存，提示检查昵称并保留输入。

Allow the current name to be edited. Reject whitespace-only names without discarding the input.

**写入字段定义 / Stored field**

保存为当前账户的显示名称，成员身份、角色和登录邮箱不随名称变化。

Store the display name on the current account without changing its membership, role or sign-in email.

**关联需求 / Related requirements**

- PRF-SAVE-01 · 保存个人联系资料 / Save personal contact details [口径联动 / Related behavior]：提交资料时昵称是必须通过的校验项。 / Profile submission requires a valid name.

### PRF-NOTIFY-01 · 个人通知邮箱 / Notification email address

表单配置 / Form field

**配置项说明 / Configuration**

允许将业务通知寄往常用邮箱，无需更换登录身份。

Allow business notices to be addressed to a preferred mailbox without changing sign-in identity.

**输入校验与联动规则 / Validation and dependencies**

可以留空，已填写时必须符合邮箱格式；不合法时整份资料不提交。

Allow an empty value. A nonempty address must be valid or the entire profile submission is rejected.

**写入字段定义 / Stored field**

单独保存通知地址；不能用此地址登录另一账户或自动接受发给它的邀请。

Store the notification address separately. It grants neither sign-in rights nor invitations addressed to another account.

**关联需求 / Related requirements**

- PRF-EMAIL-01 · 登录邮箱 / Sign-in email address [口径联动 / Related behavior]：登录身份和接收通知的地址需要分别显示。 / The login identity and notification address are distinct fields.

### PRF-PHONE-01 · 联系手机号 / Contact phone number

表单配置 / Form field

**配置项说明 / Configuration**

为成员资料补充可选电话，便于业务联系。

Add an optional phone number to the member’s business contact details.

**输入校验与联动规则 / Validation and dependencies**

允许留空或清除；保留区号和用户输入的前导零，不转换为数值。

Allow omission or clearing. Preserve country prefixes and leading zeroes as entered.

**写入字段定义 / Stored field**

作为账户联系资料的文本保存；填写电话本身不代表号码完成身份验证。

Store it as contact text on the account. Entering a number does not verify ownership.

**关联需求 / Related requirements**

- PRF-SAVE-01 · 保存个人联系资料 / Save personal contact details [口径联动 / Related behavior]：电话录入或清空后随资料提交。 / Saving the profile commits a changed or cleared contact number.

### PRF-JOB-01 · 岗位或职务名称 / Professional title

表单配置 / Form field

**配置项说明 / Configuration**

填写成员在业务中的职务，让协作者了解分工。

Record the member’s professional title so collaborators can understand responsibilities.

**输入校验与联动规则 / Validation and dependencies**

可留空或修改为自由文本。填写管理员等职务名称不能获得管理权。

Accept optional free text. A title such as Administrator does not confer administrative access.

**写入字段定义 / Stored field**

存到账户的职务字段，不写入任何空间的角色授权记录。

Store the title on the account without modifying role assignments in any workspace.

**关联需求 / Related requirements**

- SET-MEMBER-03 · 更改成员的空间角色 / Change a member’s workspace role [权限约束 / Access policy]：实际空间权限只能通过成员角色配置调整。 / Actual workspace permissions are changed through the member role assignment.

### PRF-LANG-01 · 账户界面语言偏好 / Account language preference

表单配置 / Form field

**配置项说明 / Configuration**

让成员在简体中文或英文中阅读页面，使用自己熟悉的界面语言。

Let a member read product controls in their preferred interface language, Chinese or English.

**输入校验与联动规则 / Validation and dependencies**

切换即刷新当前界面，同时保持当前页签；从顶栏选择其他语言时，此项应同步反映。

Apply a selection immediately without leaving the tab. A change from the top bar must also update this selector.

**写入字段定义 / Stored field**

保存到当前账户的语言偏好；不翻译用户录入的姓名、资料或数据集内容。

Persist the account language preference. User names, authored profile text and dataset content keep their original language.

**关联需求 / Related requirements**

- SHL-LANG-01 · 切换界面语言 / Choose the interface language [口径联动 / Related behavior]：顶栏与账户偏好共同控制当前阅读语言。 / The top bar and account preference control the same reading language.

### PRF-ZONE-01 · 个人时区偏好 / Preferred time zone

表单配置 / Form field

**配置项说明 / Configuration**

记录成员用于阅读时间的时区，跨地区协作时可区分本地钟点。

Record the member’s preferred time zone for interpreting timestamps across regions.

**输入校验与联动规则 / Validation and dependencies**

从支持的时区中选择；列出时区标识以区分同一时刻在不同地区的表示。

Choose a supported zone, using its identifier to distinguish regional representations of the same instant.

**写入字段定义 / Stored field**

保存账户时区标识，不改写历史事件时间，也不改变空间的数据驻留区域。

Store the zone identifier on the account without rewriting event instants or workspace residency.

**关联需求 / Related requirements**

- PRF-SAVE-01 · 保存个人联系资料 / Save personal contact details [口径联动 / Related behavior]：时区随资料提交后保留到后续会话。 / A saved time zone remains part of the account in later sessions.

### PRF-SAVE-01 · 保存个人联系资料 / Save personal contact details

入口动作 / Entry action

**功能说明 / Purpose**

将本页修改的昵称、联系方式、职务、头像和时区一并提交给当前账号。

Commit edited name, contacts, title, picture and time zone together for the current account.

**入口状态与点击交互 / Availability and activation**

先检查昵称和非空通知邮箱；任一错误保留编辑态，成功后回显已保存。不可更新登录邮箱或空间角色。

Check the name and any supplied notification address first. Preserve the edit on failure and confirm success only after saving. Sign-in address and workspace roles are outside this action.

**关联需求 / Related requirements**

- PRF-NOTIFY-01 · 个人通知邮箱 / Notification email address [口径联动 / Related behavior]：通知邮箱非法时不能只保存其余字段并报告成功。 / An invalid notification address must not produce a partially saved success.

### PRF-OLDPASS-01 · 核验当前密码 / Verify the current password

表单配置 / Form field

**配置项说明 / Configuration**

账号已登录时，更换密码仍需核验原密码，避免仅凭会话即接管凭据。

Require the existing password before changing it even when a session is already signed in.

**输入校验与联动规则 / Validation and dependencies**

遮蔽输入，原密码错误时保留既有凭据并告诉用户核对当前密码。

Mask the input. When verification fails, keep the existing credential and identify the current password as the issue.

**写入字段定义 / Stored field**

只作为本次凭据变更的验证材料，不保存到个人资料或审计详情。

Use the value only to verify this credential change. Never store it in profile data or audit details.

**关联需求 / Related requirements**

- PRF-CHANGEPASS-01 · 提交账户密码修改 / Commit a password change [权限约束 / Access policy]：密码更新前必须先通过当前密码核验。 / The credential update requires successful verification of the current password.

### PRF-NEWPASS-01 · 设定新的登录密码 / Set a replacement sign-in password

表单配置 / Form field

**配置项说明 / Configuration**

为已经验证身份的账户指定下一次密码登录所用的凭据。

Specify the credential to be used for subsequent password sign-ins after the account is verified.

**输入校验与联动规则 / Validation and dependencies**

以密码输入框录入，至少八个字符；不满足长度时不替换原凭据。

Use a masked field and require at least eight characters. A shorter value must not replace the current credential.

**写入字段定义 / Stored field**

只保存独立盐值和密码派生摘要，不能在资料页回显新密码。

Store a separate salt and derived password digest. Never return the new password in the profile.

**关联需求 / Related requirements**

- AUTH-LOGIN-01 · 验证邮箱密码并登录 / Authenticate with email and password [口径联动 / Related behavior]：修改成功后密码登录使用新凭据校验。 / Subsequent password sign-in validates the replacement credential.

### PRF-CHANGEPASS-01 · 提交账户密码修改 / Commit a password change

入口动作 / Entry action

**功能说明 / Purpose**

用核验过的当前密码授权替换凭据，保持账号和成员关系不变。

Authorize credential replacement with the verified current password while retaining account identity and memberships.

**入口状态与点击交互 / Availability and activation**

原密码不符或新密码不合法时不写入。替换成功后清空两栏并显示成功回执，回执中不含任何密码。

Do not write if either verification or new-password validation fails. On success clear both fields and show a receipt containing no password.

**关联需求 / Related requirements**

- PRF-NEWPASS-01 · 设定新的登录密码 / Set a replacement sign-in password [上游数据 / Data source]：合法的新密码用于生成替换凭据。 / A valid new password is required to derive the replacement credential.

### PRF-TOKENNAME-01 · 命名个人上传令牌 / Name an upload token

表单配置 / Form field

**配置项说明 / Configuration**

给不同设备或上传客户端的凭据起可识别的名字，方便按用途吊销。

Name credentials by device or upload client so an operator can revoke the intended one.

**输入校验与联动规则 / Validation and dependencies**

名称全空白时不能生成。名称可被本人看到，不应填入密钥原文。

Do not issue a token for a blank name. The label remains visible to its owner and should not contain secret material.

**写入字段定义 / Stored field**

将名称与令牌标识、空间及签发时间一并登记；认证时不使用名称作为密钥。

Store the label with token identity, workspace and issue time. The name is never an authentication secret.

**关联需求 / Related requirements**

- PRF-ISSUE-01 · 签发当前空间的个人上传令牌 / Issue a personal workspace upload token [上游数据 / Data source]：令牌生成时使用此名登记可管理的凭据。 / Issuance records this name on the manageable credential.

### PRF-ISSUE-01 · 签发当前空间的个人上传令牌 / Issue a personal workspace upload token

入口动作 / Entry action

**功能说明 / Purpose**

为具有运行权限的成员签发仅用于当前空间命令行上传的凭据。

Issue a credential restricted to command-line uploads in this workspace for a member allowed to run work.

**入口状态与点击交互 / Availability and activation**

检查空间权限和非空名称后生成随机密钥，仅此次展示；登记摘要、签发人和空间，记审计并同步已关联的授权文件。

Check workspace permission and a nonempty label, generate a random secret and show it once. Register its digest, owner and workspace, audit issuance and synchronize any linked authorization file.

**关联需求 / Related requirements**

- PRF-COPY-01 · 复制刚签发的上传令牌 / Copy the newly issued upload secret [触发目标 / Opens]：明文只在刚签发后提供给本人复制。 / Only the issuing member can copy the newly issued plaintext.

### PRF-COPY-01 · 复制刚签发的上传令牌 / Copy the newly issued upload secret

入口动作 / Entry action

**功能说明 / Purpose**

让签发人把一次性显示的凭据交给自己的上传客户端。

Let the issuing member supply the once-visible credential to their upload client.

**入口状态与点击交互 / Availability and activation**

仅在签发结果仍可见时提供，复制成功才提示。关闭或切换页签后不能从令牌摘要反查原文。

Offer copying only while the issue result is visible and confirm only a successful clipboard write. Leaving the tab must not allow plaintext recovery from the digest.

**关联需求 / Related requirements**

- PRF-ISSUE-01 · 签发当前空间的个人上传令牌 / Issue a personal workspace upload token [上游数据 / Data source]：复制使用本次生成的原文，不复制摘要或名称。 / The clipboard receives the newly issued secret, not its digest or label.

### PRF-REGISTRY-01 · 关联命令行上传授权清单 / Link the CLI upload authorization file

入口动作 / Entry action

**功能说明 / Purpose**

把本账号仍有效的上传令牌摘要交给接收端校验，无需分发密钥原文。

Supply the receiver with digests for this account’s active upload credentials without distributing their secrets.

**入口状态与点击交互 / Availability and activation**

选择文件后写入有效令牌标识、摘要、空间和上传范围。支持持续关联时随签发和吊销刷新，否则下载清单并提示替换接收端副本。

Write active token IDs, digests, scopes and workspaces to the chosen file. Refresh a linked file on issue or revocation; otherwise download a copy that the receiver must replace.

**关联需求 / Related requirements**

- PRF-REVOKE-01 · 吊销指定个人上传令牌 / Revoke one personal upload token [口径联动 / Related behavior]：清单更新是接收端识别令牌吊销的依据。 / The receiver recognizes revocation through its updated registry.

### PRF-CLIHELP-01 · 查看命令行接收端与上传用法 / Inspect CLI receiver and upload usage

入口动作 / Entry action

**功能说明 / Purpose**

说明接收端读取哪份授权清单，以及客户端如何传入自己的个人令牌。

Explain which authorization file the receiver reads and how the client passes its personal upload token.

**入口状态与点击交互 / Availability and activation**

展开后显示接收服务和上传命令的参数示例，使用占位符而非实际密钥；提示未关联的清单在吊销后需要替换。

Expand to show receiver and upload command arguments with a placeholder rather than a real secret. Explain that an unlinked registry must be replaced after revocation.

**关联需求 / Related requirements**

- PRF-REGISTRY-01 · 关联命令行上传授权清单 / Link the CLI upload authorization file [上游数据 / Data source]：接收端配置使用已关联或已下载的授权清单。 / Receiver setup uses the linked or downloaded authorization file.

### PRF-REVOKE-01 · 吊销指定个人上传令牌 / Revoke one personal upload token

入口动作 / Entry action

**功能说明 / Purpose**

在设备遗失或上传工作结束后使该令牌失效，保留同账号其他设备的凭据。

Invalidate one credential after device loss or completion of an upload assignment while leaving other credentials active.

**入口状态与点击交互 / Availability and activation**

按令牌标识撤销并记审计，清除已显示的原文、同步授权文件。已吊销项保留状态，不再出现吊销按钮；离线接收端须读取更新后的清单。

Revoke by token ID, audit the change, clear displayed plaintext and update the registry. Keep revoked items visible without a second revoke action; offline receivers must read the updated file.

**关联需求 / Related requirements**

- PRF-REGISTRY-01 · 关联命令行上传授权清单 / Link the CLI upload authorization file [口径联动 / Related behavior]：未关联的接收端只有替换文件后才获得新授权状态。 / An unlinked receiver learns the new authorization state only after its file is replaced.

### PRF-ACCEPT-01 · 接受发给本账号的空间邀请 / Accept a workspace invitation

入口动作 / Entry action

**功能说明 / Purpose**

以受邀邮箱加入指定空间并取得邀请中明确分配的角色。

Join the specified workspace under the invited email with the role offered in the invitation.

**入口状态与点击交互 / Availability and activation**

仅待接受的本人邀请可操作；提交时复核收件人和有效期，写入成员关系并标记已接受。失效邀请不得增加成员。

Allow only a pending invitation for the signed-in recipient. Recheck addressee and validity before recording membership and acceptance. An invalid invitation must not add a member.

**关联需求 / Related requirements**

- SET-INVITE-03 · 创建一批空间邀请 / Issue workspace invitations in a batch [上游数据 / Data source]：接受时读取邀请签发时指定的空间和角色。 / Acceptance uses the workspace and role specified when the invitation was issued.

### PRF-DECLINE-01 · 拒绝空间邀请 / Decline a workspace invitation

入口动作 / Entry action

**功能说明 / Purpose**

让受邀人明确拒绝加入某个空间，无需忽略通知直至邀请过期。

Let a recipient decline joining a workspace explicitly instead of waiting for the invitation to expire.

**入口状态与点击交互 / Availability and activation**

核对当前账号与待接受状态后记为已拒绝，不建立成员关系；已接受、撤回或过期的邀请不可再拒绝。

Verify the account and pending status, mark the invitation declined and create no membership. An accepted, withdrawn or expired invitation cannot be declined.

**关联需求 / Related requirements**

- PRF-TAB-04 · 处理发给我的空间邀请 / Open my workspace invitations [口径联动 / Related behavior]：拒绝结果仍在本人邀请记录中可见。 / The recipient can still see the declined invitation in their history.

### SET-SEATS-01 · 查看成员与席位 / Inspect members and seat usage

入口动作 / Entry action

**功能说明 / Purpose**

将已加入账号与尚占用名额的邀请并列核对，判断空间还能容纳多少人。

Review joined accounts alongside outstanding seat reservations to see how many people the workspace can still admit.

**入口状态与点击交互 / Availability and activation**

需成员管理权限；打开成员与席位保留角色定义不变，成员清单和待接受邀请分开列示。

Require membership access. Opening the seat view leaves role definitions unchanged and separates joined members from pending invitations.

**关联需求 / Related requirements**

- SET-INVITE-03 · 创建一批空间邀请 / Issue workspace invitations in a batch [口径联动 / Related behavior]：批量邀请能否提交取决于当前可用席位。 / A batch invitation is subject to the remaining seat count.

### SET-ROLES-01 · 查看空间角色与权限 / Inspect workspace roles and rights

入口动作 / Entry action

**功能说明 / Purpose**

让有权维护角色的人核对内置与自定义角色的权限构成，避免用移除成员代替收窄权限。

Let role managers inspect built-in and custom grants without removing members merely to narrow access.

**入口状态与点击交互 / Availability and activation**

只向具备角色查看或管理权限的成员开放；打开角色页不默认更换任何成员的已分配角色。

Expose the panel only to accounts granted role access. Opening role definitions does not reassign anyone’s role.

**关联需求 / Related requirements**

- SET-MEMBER-03 · 更改成员的空间角色 / Change a member’s workspace role [口径联动 / Related behavior]：分配给成员的是这里已定义并可授权的角色。 / Members can be assigned only roles defined and grantable in this workspace.

### SET-JOINED-01 · 查看已加入成员 / View joined workspace members

入口动作 / Entry action

**功能说明 / Purpose**

只核对已经取得空间成员资格的账户，避免把尚未接受的邀请当作当前成员。

Inspect only accounts that have joined the workspace, excluding pending invitees from membership.

**入口状态与点击交互 / Availability and activation**

打开后按姓名、邮箱或角色定位当前成员，并展示该成员可执行的行操作；待接受记录另在邀请页查看。

Search joined members by identity or role and show available row actions. Pending records remain under Invitations.

**关联需求 / Related requirements**

- SET-MEMBER-02 · 成员姓名与账号邮箱 / Member name and account email [上游数据 / Data source]：已加入清单以当前空间实际成员关系为依据。 / The joined list uses actual membership in the current workspace.

### SET-INVITES-01 · 查看空间邀请记录 / Review workspace invitations

入口动作 / Entry action

**功能说明 / Purpose**

跟进邀请是否已接受、已撤销或过期，以免为同一邮箱重复占位。

Track accepted, revoked and expired invitations to avoid reserving duplicate seats for the same address.

**入口状态与点击交互 / Availability and activation**

打开后展示收件邮箱、拟分配角色、状态及到期时间；仅待接受记录可执行相应管理操作。

Show recipient, proposed role, status and expiry. Offer pending-invitation management actions only while the invitation is outstanding.

**关联需求 / Related requirements**

- SET-INVITE-03 · 创建一批空间邀请 / Issue workspace invitations in a batch [上游数据 / Data source]：批量邀请成功后新记录应能在本清单核对。 / Successfully created invitations appear in this ledger.

### SET-MEMBER-01 · 按成员角色筛选 / Filter members by assigned role

筛选与视图 / Filter or view

**功能说明 / Purpose**

核查某一角色的所有成员，例如确认当前仍有谁拥有负责人权限。

Locate all members assigned a role, such as checking who currently holds owner rights.

**选项规则与联动交互 / Options and behavior**

按角色精确匹配，与姓名或邮箱搜索取交集。角色不限仅解除该维度；无匹配时不列入其他角色填充。

Intersect an exact role match with name or email search. All clears only the role filter; do not fill empty results with other roles.

**关联需求 / Related requirements**

- SET-MEMBER-03 · 更改成员的空间角色 / Change a member’s workspace role [口径联动 / Related behavior]：修改某个成员角色后，其在当前筛选中的归属也应更新。 / Changing a member’s role changes which role-filtered list contains that member.

### SET-MEMBER-02 · 成员姓名与账号邮箱 / Member name and account email

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

在多人同名时用账号邮箱辨别目标，防止把授权或移除操作施加到另一个人。

Resolve people sharing a display name by account email to avoid changing the wrong membership.

**展示格式与交互表现 / Display and behavior**

显示成员姓名并附完整账号邮箱；即使姓名缺失也保留可识别的账号定位。

Show the member’s name with the full account email. Preserve a usable identity if the display name is missing.

**数据来源与计算口径 / Source and calculation**

以当前空间的成员关系为分母，再用账号引用读取资料；同一账号在其他空间的角色不合并到此行。

Start from workspace membership and resolve the account profile. Do not merge grants the account holds elsewhere into this row.

**关联需求 / Related requirements**

- SET-MEMBER-05 · 核对要移除的成员 / Review a member removal [口径联动 / Related behavior]：移除确认要复述同一账号，以免同名误删。 / Removal confirmation must identify that same account to distinguish namesakes.

### SET-MEMBER-03 · 更改成员的空间角色 / Change a member’s workspace role

表单配置 / Form field

**配置项说明 / Configuration**

为已有成员调整在当前空间内可执行的操作，保留其身份与其他空间的成员资格。

Adjust permitted operations for an existing workspace member while preserving identity and memberships elsewhere.

**输入校验与联动规则 / Validation and dependencies**

仅允许分配存在且可授权的角色；变更负责人须由负责人执行，不许降级最后一位负责人。失败时保留原角色。

Allow only existing, grantable roles. Owner changes require an owner, and the final owner cannot be demoted. Preserve the former role on failure.

**写入字段定义 / Stored field**

按空间和账号更新角色引用；服务端在同一事务锁定最后负责人的约束，避免并发移除所有管理者。

Update the role reference for the workspace-account pair, enforcing the final-owner invariant transactionally under concurrent changes.

**关联需求 / Related requirements**

- SET-ROLES-01 · 查看空间角色与权限 / Inspect workspace roles and rights [上游数据 / Data source]：可分配角色来自本空间有效的角色定义。 / Assignable roles come from active definitions in this workspace.

### SET-MEMBER-04 · 成员的有效访问范围摘要 / Member access scope summary

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

解释账号在此空间的访问边界，尤其区分仅限已授权发布版本的查看者。

Summarize the account’s workspace access boundary, especially viewers limited to authorized published versions.

**展示格式与交互表现 / Display and behavior**

查看者显示已授权的发布版本，其余显示空间与角色约束；摘要不承诺可见空间内全部数据集。

For viewers show authorized published versions. Otherwise show the workspace and role constraint without promising access to all datasets.

**数据来源与计算口径 / Source and calculation**

读取当前空间的角色归属与资源级授权共同判定；仅用于提示，业务读写仍须逐项鉴权。

Interpret the workspace role together with resource grants. This is explanatory; actual reads and writes still require authorization.

**关联需求 / Related requirements**

- SET-MEMBER-03 · 更改成员的空间角色 / Change a member’s workspace role [上游数据 / Data source]：成员角色变更后访问范围提示须同步更新。 / Refresh the scope summary when the assigned role changes.

### SET-MEMBER-05 · 核对要移除的成员 / Review a member removal

入口动作 / Entry action

**功能说明 / Purpose**

管理员离职交接或清理席位时，先确认要撤销的是哪个账号在本空间的成员资格。

Identify the exact account whose membership will be revoked when offboarding or reclaiming a seat.

**入口状态与点击交互 / Availability and activation**

点击当前行打开确认框，并复述目标邮箱；取消不修改资格。不得删除账号本身或其他组织的关系。

Open confirmation for that row and repeat the target email. Cancelling changes nothing; do not delete the account or its other organization memberships.

**关联需求 / Related requirements**

- SET-MEMBER-06 · 确认撤销空间成员资格 / Confirm workspace membership revocation [触发目标 / Opens]：只有明确确认后才执行成员资格撤销。 / Revoke membership only after explicit confirmation.

### SET-MEMBER-06 · 确认撤销空间成员资格 / Confirm workspace membership revocation

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

结束目标账号依该空间成员关系获得的访问，同时保留历史操作归属和账号身份。

End access derived from the target membership while retaining account identity and historical audit attribution.

**前置条件与完整交互规则 / Prerequisites and interaction**

提交时复核操作者权限和目标资格；涉及负责人时须由负责人执行，最后一位负责人禁止移除。

Recheck operator authority and target membership. Only an owner may remove another owner, and the final owner must remain.

**数据变更与后端接口契约 / Data changes and API contract**

按空间与目标账号删除成员关系并释放席位；事务内检查负责人数量，更新访问授权，保留历史业务记录。

Remove the workspace-account membership and release its seat. Enforce ownership transactionally, refresh access and preserve historical business records.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

确认 → 鉴权或负责人保护失败则保留成员并说明原因；成功 → 从成员表移除，按剩余成员和有效邀请重算席位。

Confirm → retain membership on authorization or ownership failure; otherwise remove the row and recalculate seats from members and valid invitations.

**关联需求 / Related requirements**

- SET-MEMBER-05 · 核对要移除的成员 / Review a member removal [上游数据 / Data source]：确认使用此前核对的空间与目标账号。 / Use the workspace and target account reviewed in the confirmation dialog.

### SET-INVITE-01 · 填写批量邀请邮箱 / Enter invitation recipient addresses

表单配置 / Form field

**配置项说明 / Configuration**

一次为多位待加入人员准备邀请，避免重复输入同一账号而占用多个席位。

Prepare invitations for multiple people without consuming duplicate seats for repeated addresses.

**输入校验与联动规则 / Validation and dependencies**

按换行、空格、逗号或分号拆分，统一大小写再去重；无效地址、已有成员、存在待接受邀请或席位不足均须提示。

Split on whitespace, commas or semicolons, normalize case and deduplicate. Flag invalid addresses, existing members, pending invitations or insufficient seats.

**写入字段定义 / Stored field**

按规范化邮箱创建邀请目标；编辑输入期间不写入成员关系，不提前生成有效邀请码。

Use normalized email as the invitation target. Editing the input neither grants membership nor generates a usable invitation code.

**关联需求 / Related requirements**

- SET-INVITE-03 · 创建一批空间邀请 / Issue workspace invitations in a batch [口径联动 / Related behavior]：最终提交需再次对同一批规范化邮箱核验席位与重复邀请。 / Recheck seats and duplicate invitations for the normalized batch on submission.

### SET-INVITE-02 · 为邀请指定角色 / Choose the role offered to invitees

表单配置 / Form field

**配置项说明 / Configuration**

规定这批收件人接受邀请后将获得什么权限，避免默认赋予负责人权限。

Define what rights recipients gain on acceptance without implicitly elevating them to owners.

**输入校验与联动规则 / Validation and dependencies**

只列空间有效角色；授予负责人需操作者本身有负责人授权。要给不同成员不同角色时应分批提交。

Use active workspace roles only; granting ownership requires owner authority. Submit separate batches for recipients requiring different roles.

**写入字段定义 / Stored field**

将拟授予角色引用写在每条邀请上，接受时重新校验，发出邀请本身不激活相应权限。

Store the proposed role on each invitation and revalidate it on acceptance. Issuance alone does not activate the grant.

**关联需求 / Related requirements**

- SET-MEMBER-03 · 更改成员的空间角色 / Change a member’s workspace role [口径联动 / Related behavior]：邀请成为成员后的角色仍受同一空间分配规则约束。 / Accepted roles remain subject to the workspace’s membership assignment rules.

### SET-INVITE-03 · 创建一批空间邀请 / Issue workspace invitations in a batch

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

把已核对邮箱与角色变成可接受的邀请，为每位收件人预留一个席位。

Turn reviewed recipients and role into actionable invitations, reserving one seat per recipient.

**前置条件与完整交互规则 / Prerequisites and interaction**

需要成员管理权限。校验整批邮箱、角色、重复关系、待处理邀请与剩余席位，任一失败不应留下部分创建记录。

Require membership management rights and validate the whole batch for addresses, role, duplicates, pending invites and available seats. Avoid partial creation on failure.

**数据变更与后端接口契约 / Data changes and API contract**

提交空间、规范化收件人集合和目标角色；事务内重查容量后为每个地址写待接受记录、独立邀请凭据和七天有效期。

Submit workspace, normalized recipients and role. Recheck capacity transactionally, then create a pending record, individual credential and seven-day expiry per address.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

发出 → 待接受且预留席位；接受 → 转为成员；撤销或过期 → 释放占位。仅创建邀请不表示邮件已送达或收件人已加入。

Issued → pending with reserved seat; accepted → membership; revoked or expired → release reservation. Creation does not prove delivery or acceptance.

**关联需求 / Related requirements**

- SET-INVITES-01 · 查看空间邀请记录 / Review workspace invitations [触发目标 / Opens]：可在邀请记录中核对签发结果、状态及到期时间。 / Inspect issued invitations, states and expiry in the invitation ledger.

### SHL-CLOSE-01 · 关闭当前业务弹窗 / Close the active business dialog

入口动作 / Entry action

**功能说明 / Purpose**

结束查看当前窗口或退出尚未提交的操作，回到发起该操作的位置。

Finish inspecting the current dialog or leave an unsubmitted action and return to its launch point.

**入口状态与点击交互 / Availability and activation**

只关闭当前最上层窗口，不触发保存、授权或删除。表单启用未保存保护时先确认是否放弃；关闭后把焦点交还触发入口。

Dismiss only the active layer without saving, granting access or deleting. Honor any unsaved-edit confirmation and return focus to the invoking control.

**关联需求 / Related requirements**

- SHL-DISCARD-01 · 继续编辑未保存的表单 / Continue editing an unsaved form [口径联动 / Related behavior]：存在待处理的未保存修改时先让用户决定是否继续编辑。 / When unsaved edits require confirmation, let the user return to editing.

### SHL-DISCARD-01 · 继续编辑未保存的表单 / Continue editing an unsaved form

入口动作 / Entry action

**功能说明 / Purpose**

关闭放弃修改提示并回到原表单，让不慎退出的用户保住已填内容。

Dismiss the discard prompt and return to the original form without losing entered values.

**入口状态与点击交互 / Availability and activation**

只撤销这次离开请求，不保存也不清空输入；原窗口继续显示，之后仍可按原业务校验正式提交。

Cancel only the request to leave. Keep the original dialog and values without saving or resetting them, ready for normal submission.

**关联需求 / Related requirements**

- SHL-CLOSE-01 · 关闭当前业务弹窗 / Close the active business dialog [上游数据 / Data source]：提示来自尝试关闭带有未保存修改的业务窗口。 / This prompt follows an attempt to close a dialog with unsaved edits.

### SHL-DISCARD-02 · 确认放弃未保存修改 / Discard uncommitted changes

入口动作 / Entry action

**功能说明 / Purpose**

明确舍弃当前编辑与上次保存之间的差异，并退出原业务表单。

Explicitly discard the difference between the current form and its last saved state, then leave the editor.

**入口状态与点击交互 / Availability and activation**

关闭确认和原窗口，不提交修改、不回滚已经完成的其他业务事务。下次打开按已保存内容重新载入。

Close the prompt and editor without applying edits or rolling back other completed transactions. Reopen from the saved record.

**关联需求 / Related requirements**

- SHL-DISCARD-01 · 继续编辑未保存的表单 / Continue editing an unsaved form [口径联动 / Related behavior]：若还需保留当前输入，则应继续编辑而非放弃。 / Continue editing when the current inputs still need to be retained.

### SHL-PAGING-01 · 记录列表的命中数与页号 / Record count and current page

指标与展示 / Metric

**字段 / 指标说明 / Metric definition**

让用户区分当前页可见记录和整个筛选结果集的规模，避免把十行当成全部记录。

Distinguish the visible page from the whole matching result set so a ten-row page is not mistaken for the total.

**展示格式与交互表现 / Display and behavior**

同时显示匹配总数、当前页与总页数。空集合显示零条和第一页，删除或筛选后页号不得超出末页。

Show total matches, current page and page count. Empty results show zero records on page one. Clamp the page after deletions or filtering.

**数据来源与计算口径 / Source and calculation**

以用户可见且符合筛选的记录数计算总数，总页数取总数除以页容量向上取整，最少一页。

Count authorized matching records. Page count is the ceiling of matches divided by capacity, with a minimum of one.

**关联需求 / Related requirements**

- BRW-PAGE-03 · 查看下一页记录 / View the following page [口径联动 / Related behavior]：当前页与总页数决定下一页是否可用。 / Current and total page numbers determine whether another page is available.

### SHL-FIND-01 · 打开快速检索 / Open Quick Find

入口动作 / Entry action

**功能说明 / Purpose**

从当前空间直接定位数据集、模型、功能页或常用操作，不必逐层浏览侧栏。

Find a dataset, model, page or common action without retracing the sidebar hierarchy.

**入口状态与点击交互 / Availability and activation**

点击顶栏快速检索或使用 Command/Ctrl+K 打开，输入框立即获得焦点。按 Escape 或点击浮层外关闭；未选结果就关闭时停留在原业务页面。

Activate the top-bar control or press Command/Ctrl+K to open and focus the query. Escape or an outside click closes it. Dismissing without picking a result preserves the current page.

**关联需求 / Related requirements**

- SHL-FIND-02 · 检索空间内的业务入口 / Search workspace destinations [触发目标 / Opens]：打开后键入关键词，立即缩小四组候选结果。 / Typing immediately narrows the four groups in the search dialog.

### SHL-FIND-02 · 检索空间内的业务入口 / Search workspace destinations

筛选与视图 / Filter or view

**功能说明 / Purpose**

在一个输入框中按名称、资产标识或相关说明检索用户可进入的目标。

Search accessible destinations by their name, asset identifier or secondary description in one input.

**选项规则与联动交互 / Options and behavior**

初始为空，按数据集、模型、功能模块、快捷操作分组；无命中的组不展示。输入变化将高亮移到首项，上下键循环移动，Enter 打开当前项。总结果为空时显示无匹配，不执行任何操作。

Start empty and group matches by dataset, model, page and shortcut. Hide empty groups. Editing resets the highlight to the first result; arrows wrap and Enter activates it. Show No matches without firing an action when the list is empty.

**查询过滤规则 / Query semantics**

对标题与副标题做去除首尾空白、不区分大小写的包含匹配。数据集候选来自当前可读目录；模型只列已启用项；模块和快捷操作沿用当前用户权限。

Trim the query and match a case-insensitive substring across title and subtitle. Use readable catalog assets, enabled models and only the pages and shortcuts available to the current user.

**关联需求 / Related requirements**

- SHL-FIND-03 · 打开检索到的数据集 / Open a dataset search result [触发目标 / Opens]：命中资产后从数据集结果直接打开该资产，和只过滤目录不同。 / Activating a dataset match opens that asset directly rather than filtering the catalog.

### SHL-FIND-03 · 打开检索到的数据集 / Open a dataset search result

入口动作 / Entry action

**功能说明 / Purpose**

从检索结果按稳定标识进入目标数据集，避免打开同名资产。

Open the intended dataset by stable ID even if several assets have the same display name.

**入口状态与点击交互 / Availability and activation**

结果显示数据集名和标识。点击或按 Enter 关闭检索并打开该资产，使用进入时仍可读的版本；搜索文字不作为样本浏览的条件。

Show the dataset name and identifier. Click or press Enter to close search and open the asset with a readable version. Do not carry the global query into sample filters.

**关联需求 / Related requirements**

- CAT-CARD-03 · 数据集标识 / Dataset identifier [上游数据 / Data source]：副标题和跳转参数使用目录的同一资产标识。 / The subtitle and navigation target use the same catalog identity.

### SHL-FIND-04 · 打开检索到的模型 / Open a model search result

入口动作 / Entry action

**功能说明 / Purpose**

从快速检索直接查看已启用模型的详情和服务来源。

Inspect an enabled model and its provider directly from global search.

**入口状态与点击交互 / Availability and activation**

模型分组显示模型标识与服务来源，激活后关闭检索，打开该模型详情。此动作不修改默认模型，也不发出推理请求。

List model ID and service origin in the model group. Activate a row to dismiss search and open that model’s detail. This changes no default route and sends no inference request.

**关联需求 / Related requirements**

- MOD-CARD-01 · 打开模型详情 / Open model details [触发目标 / Opens]：从快速检索与从模型目录卡片应抵达同一模型详情。 / Quick Find and the hub card must resolve to the same model detail.

### SHL-FIND-05 · 跳转检索到的模块 / Go to a page search result

入口动作 / Entry action

**功能说明 / Purpose**

无需离开检索框即可切换到有权访问的其他工作空间模块。

Switch to another permitted workspace module directly from the query box.

**入口状态与点击交互 / Availability and activation**

功能模块分组显示页面名和路由。激活后关闭浮层并按目标路由导航。没有管理权限的模块不会仅因输入了准确页面名就出现在结果中。

Each page result shows its name and route. Activating it closes the dialog and navigates to that route. Knowing the exact name of an unauthorized page must not make it appear.

**关联需求 / Related requirements**

- SHL-FIND-02 · 检索空间内的业务入口 / Search workspace destinations [权限约束 / Access policy]：页面候选与侧栏共用权限范围，检索不能扩大导航可见性。 / Page candidates use the sidebar’s access scope; searching cannot broaden it.

### SHL-FIND-06 · 从快速检索发起导入 / Start an import from Quick Find

入口动作 / Entry action

**功能说明 / Purpose**

已在工作空间内选择数据集时，直接进入该资产的数据导入流程。

Start importing into the dataset already selected in the workspace.

**入口状态与点击交互 / Availability and activation**

可管理当前资产时在快捷操作中显示导入及数据集名称。激活后关闭检索，打开本地导入入口；用户仍要选择来源、确认组织方式和目标后再提交。

Show the import shortcut and dataset name when the user can manage the asset. Activation dismisses search and opens the local import entry. The user must still select the source, confirm organization and choose the target before submission.

**关联需求 / Related requirements**

- IMP-FMT-01 · 数据集格式（可选） / Dataset format (optional) [触发目标 / Opens]：进入来源步骤后可选行业格式，快捷入口不替用户设定解析方式。 / The source step offers a format choice; the shortcut does not preselect a parser.

### SHL-FIND-07 · 从快速检索新建数据集 / Start dataset creation from Quick Find

入口动作 / Entry action

**功能说明 / Purpose**

在有资产管理权限的工作空间发起新数据集的登记。

Start registering a dataset in a workspace where the user can manage assets.

**入口状态与点击交互 / Availability and activation**

快捷操作显示“新建数据集”和空间名。激活只打开创建表单，不复用上一条检索结果的名称，也不预先创建空资产；取消返回原工作区。

Show Create dataset and the target workspace name. Activation opens the creation form without copying the search result’s title or reserving an empty asset. Cancel returns to the workspace.

**关联需求 / Related requirements**

- SHL-NAV-01 · 打开数据集目录 / Open the dataset catalog [口径联动 / Related behavior]：创建成功的资产属于当前空间，可通过该空间的目录重新打开。 / Once created, the asset belongs to the current workspace and can be reopened from its catalog.

### SHL-NOTICE-01 · 打开通知中心 / Open the notification center

入口动作 / Entry action

**功能说明 / Purpose**

在当前操作不中断的情况下查看与此账号、空间有关的运行和协作消息。

Inspect run and collaboration messages for the current account and workspace without leaving the current task.

**入口状态与点击交互 / Availability and activation**

铃铛在未读数大于零时显示数字。点击打开侧边通知列表，打开本身不标记任何一条为已读；关闭返回原页面。

Display a count on the bell only when it is positive. Clicking opens the notification drawer but marks no individual notification read. Dismissing returns to the underlying page.

**关联需求 / Related requirements**

- SHL-NOTICE-02 · 按通知类型查看 / Filter by notification category [触发目标 / Opens]：在通知列表内可以只看运行失败或预算告警等一类消息。 / Inside the drawer the user can isolate failed runs or budget alerts by category.

### SHL-NOTICE-02 · 按通知类型查看 / Filter by notification category

筛选与视图 / Filter or view

**功能说明 / Purpose**

将运行失败、数据集共享或预算告警等需要不同处理方式的通知分开。

Separate notices requiring different responses, such as failed runs, sharing events or budget alerts.

**选项规则与联动交互 / Options and behavior**

首次显示全部。单选类型立即回到第一页，仅改变列表；未读总数仍统计全部可见类型。无匹配时保留选择器并显示该类暂无消息。

Start with All. Selecting a category resets to page one and filters the list only; the unread count still spans all accessible categories. Keep the selector and show an empty notice if nothing matches.

**查询过滤规则 / Query semantics**

Notification.type（枚举）为运行完成、运行失败、数据集共享、预算或余额告警、系统公告。先限制空间、收件人和管理权限，再做精确类型匹配。

Notification.type is run complete, run failed, dataset shared, budget/balance alert or announcement. Apply workspace, recipient and management constraints before exact type matching.

**关联需求 / Related requirements**

- SHL-NOTICE-03 · 标记单条通知为已读 / Mark one notification read [口径联动 / Related behavior]：切换类型不更新已读标记；逐条确认由行内操作执行。 / Filtering leaves the read flag intact; the row action acknowledges one notification.

### SHL-NOTICE-03 · 标记单条通知为已读 / Mark one notification read

入口动作 / Entry action

**功能说明 / Purpose**

将已经处理或了解的这条消息从自己的未读计数中移除，同时保留消息记录。

Remove an acknowledged message from the user’s unread count while preserving its history.

**入口状态与点击交互 / Availability and activation**

仅未读行显示此操作。点击按账号、空间及通知标识标记为已读，立即更新行状态及铃铛计数，不打开相关业务；再次载入仍为已读。

Offer this action only on unread rows. Record the read marker by account, workspace and notification ID. Update the row and bell count without opening the target. Reloading preserves the read state.

**关联需求 / Related requirements**

- SHL-NOTICE-01 · 打开通知中心 / Open the notification center [口径联动 / Related behavior]：读取一条消息只影响同一账号在当前空间的铃铛数字。 / Reading one notice changes only this account’s bell count in the current workspace.

### SHL-NOTICE-04 · 从通知打开相关业务 / Open the business object of a notification

入口动作 / Entry action

**功能说明 / Purpose**

沿着运行、共享或告警通知找到后续需要查看的业务页面。

Follow a run, share or alert notification to its relevant business page.

**入口状态与点击交互 / Availability and activation**

点击先将此条标为已读，再关闭通知抽屉并跳转其记录的目标。空间设置类通知只给可访问设置的负责人提供跳转，其他通知不能借此扩大业务权限。

Mark this notice read, dismiss the drawer and follow its recorded destination. Settings notices expose navigation only to an authorized owner. A notification must not grant additional access to its target.

**关联需求 / Related requirements**

- SHL-NOTICE-03 · 标记单条通知为已读 / Mark one notification read [口径联动 / Related behavior]：打开业务时沿用同一条消息的已读标记，不能重复减去未读数。 / Opening the target reuses the same read marker; it must not decrement the count twice.

### AUTH-MAIL-01 · 账号邮箱 / Account email address

表单配置 / Form field

**配置项说明 / Configuration**

通过邮箱定位登录账号，并把注册、找回密码和验证码验证绑定到同一收件人。

Identify the sign-in account and bind registration, recovery and code verification to the same recipient.

**输入校验与联动规则 / Validation and dependencies**

非单点登录方式使用邮箱输入框，初始为空。提交和请求验证码前去除首尾空白并转为小写；无有效地址时提示输入有效邮箱。更换收件地址后旧验证码不能用于新地址。

Start with an empty email input for non-SSO flows. Trim and lowercase before submission or code issuance. Reject an invalid address and require a new verification challenge when the recipient changes.

**写入字段定义 / Stored field**

Account.email（非空字符串）是归一化的登录名。注册时拒绝同地址的第二个账号，已有账号登录不覆盖成员的显示姓名。

Account.email is the nonempty normalized sign-in address. Reject a second registration for that address; signing in must not overwrite the member display name.

**关联需求 / Related requirements**

- AUTH-CODE-01 · 输入邮箱验证码 / Enter an email verification code [口径联动 / Related behavior]：验证码同时校验收件邮箱和有效期，不能仅按六位数字查找账号。 / Code verification checks recipient and expiration, not just the six digits.

### AUTH-NAME-01 · 注册显示姓名 / Registration display name

表单配置 / Form field

**配置项说明 / Configuration**

记录成员在空间成员列表和业务记录中使用的姓名，与登录邮箱分别维护。

Record the name shown to teammates and in activity records, independently of the sign-in address.

**输入校验与联动规则 / Validation and dependencies**

只在自助注册时显示，为必填文本；提交时去掉首尾空白，空字符串提示输入姓名。验证通过后带至创建或加入空间步骤，未经完成不能生成成员席位。

Require a text value only during self-registration. Trim surrounding whitespace and reject an empty result. Carry the validated name to workspace onboarding; it does not create a seat by itself.

**写入字段定义 / Stored field**

Account.name（非空字符串）保存显示名，不作唯一登录键。成员所属空间和角色另由成员关系记录决定。

Account.name is a nonempty display string, not a unique login key. Membership records determine workspace and role separately.

**关联需求 / Related requirements**

- SET-MEM-01 · 搜索空间成员 / Search workspace members [口径联动 / Related behavior]：加入成功后，空间管理员可以用该显示名搜索成员。 / After joining, the member is searchable by this name in workspace settings.

### AUTH-PASS-01 · 现有账号密码 / Existing account password

表单配置 / Form field

**配置项说明 / Configuration**

验证尝试登录的人是否持有该邮箱账号的现有密码。

Verify possession of the current password for the supplied account email.

**输入校验与联动规则 / Validation and dependencies**

只在密码登录显示，遮盖输入并允许密码管理器填写现有密码。切换方式即清空。凭据错误不进入空间；连续五次失败进入十五分钟锁定。

Mask the value in password sign-in and allow current-password autofill. Clear it when the method changes. Reject invalid credentials; five consecutive failed attempts lock sign-in for fifteen minutes.

**写入字段定义 / Stored field**

LoginRequest.password（必填字符串）只用于比对账户凭证。不得回显、记入访问日志或作为个人资料返回；成功登录清除失败记录。

LoginRequest.password is a required string used only to verify the stored credential. Never echo it, log it or expose it in profile responses. Clear failed attempts on success.

**关联需求 / Related requirements**

- AUTH-MAIL-01 · 账号邮箱 / Account email address [上游数据 / Data source]：必须在输入邮箱对应账号的凭证范围内比对密码。 / Verify against the credential belonging to the normalized email.

### AUTH-PASS-02 · 设置注册密码 / Choose a registration password

表单配置 / Form field

**配置项说明 / Configuration**

为新邮箱账号建立之后可以再次登录的凭证。

Establish a reusable sign-in credential for a newly registered email.

**输入校验与联动规则 / Validation and dependencies**

自助注册使用遮盖的新密码输入，至少八位。邮箱验证和姓名校验通过后才接受密码；密码太短则保留表单并提示最低长度。

Provide a masked new-password input in registration and require at least eight characters. Accept it only after email and name checks. Keep the form open and explain the minimum length on failure.

**写入字段定义 / Stored field**

Account.credential（凭证对象）保存独立盐值和慢哈希结果，不保存明文。账号在创建空间或接受有效邀请后完成登记。

Account.credential stores an independent salt and slow password hash, never plaintext. Complete account creation only when the user creates a workspace or accepts a valid invitation.

**关联需求 / Related requirements**

- AUTH-PASS-01 · 现有账号密码 / Existing account password [口径联动 / Related behavior]：注册完成后的密码登录使用这里建立的凭证。 / Subsequent password sign-in verifies the credential established here.

### AUTH-PASS-03 · 重设账号密码 / Choose a replacement password

表单配置 / Form field

**配置项说明 / Configuration**

邮箱持有人找回账号时，用新凭证替换原密码。

Replace the existing password when the email owner recovers an account.

**输入校验与联动规则 / Validation and dependencies**

找回密码页使用遮盖输入，至少八位。提交前须通过同邮箱、未过期的验证码；成功后清除账号失败锁定并回到密码登录，要求使用新密码重新登录。

Mask the recovery password and require at least eight characters. Verify an unexpired code for the same email before replacement. After success, clear the failed-login lock and return to sign-in; require the new credential.

**写入字段定义 / Stored field**

PasswordReset.newPassword（必填字符串）仅用于生成替换凭证；替换 Account.credential 成功后旧密码失效。验证码失败时不得更新任一凭证字段。

PasswordReset.newPassword is a required input used to derive a replacement credential. The old password becomes invalid on replacement. A failed code check must leave the existing credential untouched.

**关联需求 / Related requirements**

- AUTH-CODE-01 · 输入邮箱验证码 / Enter an email verification code [权限约束 / Access policy]：重设之前必须证明对该账号邮箱的控制权。 / Recovery requires evidence of control over the account email before replacement.

### AUTH-CODE-01 · 输入邮箱验证码 / Enter an email verification code

表单配置 / Form field

**配置项说明 / Configuration**

用发送至登录邮箱的一次性数字校验该邮箱的控制权，用于验证码登录、注册或找回密码。

Prove control of the supplied email for passwordless sign-in, registration or recovery.

**输入校验与联动规则 / Validation and dependencies**

输入六位数字并保留前导零。提交时核对收件邮箱、完整数字和五分钟有效期；不匹配或过期时显示错误，继续停留在原步骤。切换方式清空输入和原挑战。

Accept six digits as text, preserving leading zeroes. On submit verify the recipient, full digits and five-minute validity window. Show an error in place on mismatch or expiry. Changing method clears both input and challenge.

**写入字段定义 / Stored field**

VerificationChallenge.email（字符串）是归一化收件人，expiresAt（时间戳）是到期时刻，code（六字符输入）仅供验证。不同邮箱的相同数字不是同一次挑战。

VerificationChallenge.email is the normalized recipient and expiresAt is the expiration instant. The six-character code is verification input only. Identical digits issued to two recipients do not identify the same challenge.

**关联需求 / Related requirements**

- AUTH-MAIL-01 · 账号邮箱 / Account email address [上游数据 / Data source]：验证码的收件人必须等于正在提交的归一化邮箱。 / The code recipient must match the normalized email being submitted.

### AUTH-TAB-01 · 选择密码登录 / Choose password sign-in

入口动作 / Entry action

**功能说明 / Purpose**

使用已注册邮箱和密码验证账户身份，再进入有成员资格的工作空间。

Use an existing email and password to authenticate before entering an authorized workspace.

**入口状态与点击交互 / Availability and activation**

切换后展示邮箱和当前密码，清除其他方式留下的密码、验证码和错误提示；切换本身不创建会话。

Show email and current password, clearing secrets, codes and errors from the prior method. Switching alone does not create a session.

**关联需求 / Related requirements**

- AUTH-PASS-01 · 现有账号密码 / Existing account password [触发目标 / Opens]：密码输入项仅接收当前账户凭据，不用于设置新密码。 / The password input accepts existing credentials rather than setting a new password.

### AUTH-TAB-02 · 选择邮箱验证码登录 / Choose email code sign-in

入口动作 / Entry action

**功能说明 / Purpose**

为能访问已注册邮箱的成员提供一次性验证方式，无须同时输入密码。

Offer one-time email verification for registered members without requiring a password as well.

**入口状态与点击交互 / Availability and activation**

切换后仅要求邮箱和该邮箱的有效验证码，不显示密码框。切换邮箱后不得沿用发给其他地址的验证码。

Request email and a valid code for that address and omit the password field. A code for another address must not survive an email change.

**关联需求 / Related requirements**

- AUTH-ISSUE-01 · 向邮箱发送一次性验证码 / Send a one-time email code [触发目标 / Opens]：用户必须为当前邮箱取得登录用途的验证码。 / Sign-in requires a code issued to the current address for this purpose.

### AUTH-TAB-03 · 选择企业单点登录 / Choose single sign-on

入口动作 / Entry action

**功能说明 / Purpose**

将身份验证交给工作空间已接入的组织目录，沿用目录身份与平台账号的有效映射。

Delegate authentication to a configured organization directory and use its active mapping to a platform account.

**入口状态与点击交互 / Availability and activation**

按部署环境展示可用目录提供方，不要求本平台密码。未映射账号或无有效空间成员资格时说明原因，不自动授予角色。

Offer identity providers configured for this deployment without asking for a local password. Missing mappings or workspace membership must not create roles automatically.

**关联需求 / Related requirements**

- AUTH-IDP-01 · 选择组织身份提供方 / Choose an organization identity provider [触发目标 / Opens]：所选身份提供方决定后续校验的目录范围。 / The chosen provider establishes the directory in which identity must be verified.

### AUTH-TAB-04 · 开始邮箱注册 / Start email registration

入口动作 / Entry action

**功能说明 / Purpose**

为尚无账号的使用者建立身份，并将注册与加入现有工作空间区分为两个决定。

Start an account for a new user and keep account creation separate from membership in a workspace.

**入口状态与点击交互 / Availability and activation**

进入后填写姓名、邮箱、新密码及验证码。尚未完成邮箱验证时不进入组织，也不占用邀请席位。

Collect name, email, a new password and verification code. Do not enter an organization or consume an invitation seat before email verification.

**关联需求 / Related requirements**

- AUTH-REGISTER-01 · 验证注册资料并继续 / Verify registration details and continue [触发目标 / Opens]：注册首步通过后才能选择创建空间或接受邀请。 / The first registration step must pass before workspace creation or invitation acceptance.

### AUTH-TAB-05 · 找回已有账户密码 / Recover an existing account

入口动作 / Entry action

**功能说明 / Purpose**

给无法使用原密码、仍可控制注册邮箱的用户提供重设入口。

Allow users who control their registered address to recover access when their old password is unavailable.

**入口状态与点击交互 / Availability and activation**

展示邮箱、验证码及新密码。开始找回不会立即修改密码或登录，未完成验证仍可返回其他登录方式。

Show email, verification code and new password. Starting recovery neither changes credentials nor signs in, and the user may return before verification.

**关联需求 / Related requirements**

- AUTH-RESET-01 · 重设账户密码 / Reset an account password [触发目标 / Opens]：只有完成验证码及新密码校验才可更新凭据。 / Credentials can be changed only after verifying the code and the replacement password.

### AUTH-ISSUE-01 · 向邮箱发送一次性验证码 / Send a one-time email code

入口动作 / Entry action

**功能说明 / Purpose**

把本次登录、注册或找回密码的验证挑战交付给填写邮箱的持有人。

Deliver a challenge for the selected login, registration or recovery purpose to the holder of the entered mailbox.

**入口状态与点击交互 / Availability and activation**

校验邮箱后签发六位码，有效期五分钟，绑定地址及用途；再次发送撤销旧挑战并限制频率。页面只提示已发送，不回显验证码。

Validate the address and issue a six-digit challenge valid for five minutes, scoped to address and purpose. Rate-limit resends and revoke the prior challenge. A production receipt must never display the code.

**关联需求 / Related requirements**

- AUTH-CODE-01 · 输入邮箱验证码 / Enter an email verification code [上游数据 / Data source]：输入的验证码必须能匹配本次签发的地址、用途和有效期。 / The entered code must match the address, purpose and validity window of this issuance.

### AUTH-IDP-01 · 选择组织身份提供方 / Choose an organization identity provider

表单配置 / Form field

**配置项说明 / Configuration**

指定本次单点登录使用哪个组织目录及信任配置。

Identify the directory and trust configuration that should authenticate the current session.

**输入校验与联动规则 / Validation and dependencies**

仅列部署中启用的提供方，内网目录只在对应环境可选。更换提供方后必须重新校验身份，不能复用另一个目录的凭证。

Offer only configured providers, with internal directories limited to their deployment. Changing providers requires fresh identity validation; credentials are not portable across directories.

**写入字段定义 / Stored field**

在本次登录挑战保存 provider_id 与租户范围，不改组织的全局默认提供方，不在客户端保存目录密码。

Store provider_id and tenant scope on the authentication challenge. Do not change the organization default or retain directory passwords on the client.

**关联需求 / Related requirements**

- AUTH-DIR-01 · 选择已映射的目录身份 / Select a mapped directory identity [口径联动 / Related behavior]：目录身份映射必须属于所选信任提供方。 / An identity mapping must belong to the selected trusted provider.

### AUTH-DIR-01 · 选择已映射的目录身份 / Select a mapped directory identity

表单配置 / Form field

**配置项说明 / Configuration**

将组织认证的目录主体关联到已获准访问的工作空间账号。

Associate the directory principal with a platform account allowed into a workspace.

**输入校验与联动规则 / Validation and dependencies**

只允许选取有效映射；选择器用于确定登录目标，不能仅凭选中一个姓名或邮箱就视为认证成功。

Allow only active mappings. Selecting a name or email identifies the login target; it is not proof of identity.

**写入字段定义 / Stored field**

会话请求使用提供方标识与目录主体标识查找账号，验证提供方签发的身份声明后再检查空间成员资格。

Resolve the account from provider and subject identifiers, verify the provider assertion and then check workspace membership.

**关联需求 / Related requirements**

- AUTH-SSO-01 · 以目录身份进入空间 / Enter a workspace through single sign-on [上游数据 / Data source]：登录提交需验证此目录主体及其成员资格。 / SSO submission must validate this principal and its workspace membership.

### AUTH-LOGIN-01 · 验证邮箱密码并登录 / Authenticate with email and password

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

验证账户对凭据的控制权，并只进入其有权使用的工作空间。

Verify control of account credentials and enter only a workspace the account may access.

**前置条件与完整交互规则 / Prerequisites and interaction**

要求有效邮箱、既有密码和未被锁定的账号。提交中阻止重复点击；验证失败不清空邮箱，不向用户披露密码细节。

Require an eligible email, existing password and an unlocked account. Guard duplicate submissions. Preserve the address on failure without disclosing password details.

**数据变更与后端接口契约 / Data changes and API contract**

POST /sessions/password 接收邮箱与密码，经服务端校验凭据摘要、锁定状态和有效成员关系后签发会话。失败更新尝试计数，不写入明文密码日志。

POST /sessions/password accepts email and password. Check the credential hash, lock state and active membership before issuing a session. Record failed attempts without logging plaintext credentials.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

验证失败 → 保持未登录；身份有效但无可用空间 → 提示加入空间；两项均满足 → 创建会话并进入已授权空间的目录。

Invalid credentials → remain signed out. Valid identity without a workspace → explain membership requirements. Valid identity and membership → issue a session and open the authorized catalog.

**关联需求 / Related requirements**

- AUTH-PASS-01 · 现有账号密码 / Existing account password [上游数据 / Data source]：提交仅校验本次输入的当前密码，不能更改账户凭据。 / This submission verifies the current password and must not replace account credentials.

### AUTH-LOGIN-02 · 凭邮箱验证码登录 / Sign in with an email challenge

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

使用短期邮箱挑战替代密码验证既有账户，避免重复提交建立多个会话。

Authenticate an existing account with a short-lived email challenge instead of a password.

**前置条件与完整交互规则 / Prerequisites and interaction**

提交必须匹配邮箱、登录用途、最新挑战与有效期。过期、错误或已使用时停留表单，允许重新请求验证码。

Match address, login purpose, latest challenge and expiry. Remain on the form for expired, incorrect or consumed codes and allow requesting a replacement.

**数据变更与后端接口契约 / Data changes and API contract**

POST /sessions/email-code 接受 challenge_id、邮箱及 code。服务端原子消费挑战，检查账号锁定与有效成员资格，成功后签发会话。

POST /sessions/email-code accepts challenge_id, email and code. Atomically consume the challenge, check locks and active membership, then issue a session on success.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

挑战不匹配 → 记录失败；挑战有效但无空间 → 不授予业务访问；成功 → 返回可进入空间，已用验证码不能重放。

Mismatch → record failure. Valid challenge without workspace → deny business access. Success → return an allowed workspace and prevent reuse of the consumed code.

**关联需求 / Related requirements**

- AUTH-ISSUE-01 · 向邮箱发送一次性验证码 / Send a one-time email code [上游数据 / Data source]：服务端必须核对此前专为该邮箱登录签发的挑战。 / Validation requires a challenge issued specifically for login at this address.

### AUTH-SSO-01 · 以目录身份进入空间 / Enter a workspace through single sign-on

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

复用企业身份服务验证员工身份，保持组织管理的认证与平台角色授权相互独立。

Authenticate through the organization while keeping directory authentication separate from platform role grants.

**前置条件与完整交互规则 / Prerequisites and interaction**

使用当前提供方和映射身份发起认证，取消认证返回原登录页。目录身份已停用或成员资格已撤销均不能进入。

Authenticate with the selected provider and mapped identity. Cancellations return to sign-in. A disabled identity or revoked membership cannot enter.

**数据变更与后端接口契约 / Data changes and API contract**

由认证回调校验签名、受众、有效期及请求状态，再按提供方和主体查本地账号。将会话与获准空间绑定，不接受客户端传入角色。

Validate signature, audience, expiry and request state at the authentication callback. Resolve the local account by issuer and subject, bind the session to an allowed workspace and ignore client-supplied roles.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

提供方拒绝 → 不签发会话；认证成功但映射缺失 → 提示联系管理员；账号与成员均有效 → 登录并记录提供方与登录时间。

Provider denial → no session. Valid assertion without mapping → request administrator assistance. Valid account and membership → sign in and record issuer and login time.

**关联需求 / Related requirements**

- AUTH-DIR-01 · 选择已映射的目录身份 / Select a mapped directory identity [上游数据 / Data source]：映射标识用于核对组织主体，不以展示姓名作凭据。 / Use the mapping identifier to resolve the principal; a display name is not a credential.

### AUTH-REGISTER-01 · 验证注册资料并继续 / Verify registration details and continue

入口动作 / Entry action

**功能说明 / Purpose**

将已验证的邮箱、姓名与新凭据带入工作空间创建或邀请加入步骤。

Carry the verified address, name and new credential into workspace creation or invitation acceptance.

**入口状态与点击交互 / Availability and activation**

要求邮箱尚未注册、姓名非空、密码达标且验证码有效。首步成功仅进入空间选择；若注册竞争导致邮箱已被占用，提交前再次检查并提示。

Require an unregistered address, nonblank name, valid password and code. Success opens workspace selection only. Recheck uniqueness at commit in case another registration has claimed the address.

**关联需求 / Related requirements**

- AUTH-NAME-01 · 注册显示姓名 / Registration display name [上游数据 / Data source]：验证通过的姓名用于建立新账号资料。 / The verified registration name supplies the new account profile.

### AUTH-RESET-01 · 重设账户密码 / Reset an account password

核心业务流 / Workflow

**功能定位与业务目标 / Business objective**

让持有注册邮箱的用户替换遗失的凭据，并通过新密码重新登录。

Allow the holder of the registered email address to replace a lost credential and sign in again.

**前置条件与完整交互规则 / Prerequisites and interaction**

要求找回用途的验证码与邮箱匹配且未过期、新密码通过强度校验。验证未完成时原密码仍然有效。

Require an unexpired recovery challenge for the given address and a replacement meeting password policy. Until validation succeeds, retain the old credential.

**数据变更与后端接口契约 / Data changes and API contract**

POST /password-resets/confirm 接受挑战标识、一次性码与新密码，原子消费挑战并替换密码摘要。重置相应失败计数，审计不保存密码或验证码。

POST /password-resets/confirm accepts a challenge identifier, one-time code and new password. Atomically consume the challenge and replace the credential hash. Reset failure counters and exclude secrets from audit logs.

**业务状态流程与领域对象关系 / State transitions and entity relationships**

无效挑战 → 不改账号；更新成功 → 返回密码登录，提示用新密码验证，不因凭据更新自动授予新空间访问权。

Invalid challenge → leave the account unchanged. On success return to password sign-in and require the new credential, without granting new workspace membership.

**关联需求 / Related requirements**

- AUTH-PASS-03 · 重设账号密码 / Choose a replacement password [上游数据 / Data source]：重设操作写入的是经过校验的新密码，不可沿用输入框中的旧值。 / Reset commits the validated replacement password, never a stale current-password entry.

### SHL-HOME-01 · 从 Tars 标识返回目录 / Return to the catalog from Tars

入口动作 / Entry action

**功能说明 / Purpose**

让已登录用户从任何业务页面返回当前工作空间的数据集目录。

Give signed-in users a way back to the dataset catalog of their current workspace.

**入口状态与点击交互 / Availability and activation**

点击侧栏顶部标识直接打开目录，保留登录身份和工作空间。目录中的私有数据仍按当前成员权限显示。

Activate the logo at the top of the sidebar to open the catalog with the same identity and workspace. Private datasets remain subject to membership permissions.

**关联需求 / Related requirements**

- SHL-NAV-01 · 打开数据集目录 / Open the dataset catalog [触发目标 / Opens]：标识与数据集管理入口打开同一份授权目录。 / The logo and Datasets navigation open the same authorized catalog.

### SHL-CRUMB-01 · 沿面包屑返回数据集管理 / Return to Datasets via the breadcrumb

入口动作 / Entry action

**功能说明 / Purpose**

在查看某个数据集、导入流程或回收站时，返回上一级数据集目录。

Return one level to the catalog from a dataset, its import flow or the recycle bin.

**入口状态与点击交互 / Availability and activation**

路径中的“数据集管理”可以点击；空间名与当前数据集名是定位信息。点击父级后不提交正在浏览的版本，也不恢复已删除内容。

Datasets is the actionable parent; the space and current dataset names identify the location. Following the parent neither publishes a version nor restores deleted content.

**关联需求 / Related requirements**

- SHL-NAV-01 · 打开数据集目录 / Open the dataset catalog [触发目标 / Opens]：父级路径终点是当前空间的数据集目录。 / The parent path terminates at the catalog in this workspace.

### SHL-SPACE-01 · 切换当前工作空间 / Switch the active workspace

筛选与视图 / Filter or view

**功能说明 / Purpose**

选择接下来要访问的组织空间，避免在同名数据集之间混用成员权限。

Choose the organization workspace for subsequent navigation so similarly named datasets remain within the correct membership boundary.

**选项规则与联动交互 / Options and behavior**

默认显示当前空间，只列本人有成员记录的空间。选中后切换会话空间并返回其目录。由部门目录映射的身份锁定在映射空间，选择器不可编辑。

Default to the current space and list only spaces with an active membership for this account. Selecting one changes the session space and opens its catalog. A directory-mapped identity is locked to its assigned space.

**关联需求 / Related requirements**

- SHL-FIND-01 · 打开快速检索 / Open Quick Find [权限约束 / Access policy]：切换空间后，快速检索只能在新空间的授权范围内查找。 / Quick Find must respect the newly selected workspace’s accessible resources.

### SHL-LANG-01 · 切换界面语言 / Choose the interface language

筛选与视图 / Filter or view

**功能说明 / Purpose**

在中文和英文之间切换界面及研发说明的阅读语言。

Read both the interface and its product requirements in Chinese or English.

**选项规则与联动交互 / Options and behavior**

两枚语言按钮互斥，当前语言标为已选。切换时保留当前路由，刷新后沿用偏好；用户录入的名称、样本内容、模型标识不作翻译。

The two language buttons are mutually exclusive. Mark the active language, preserve the route on change and remember the preference across reloads. Leave user-entered names, sample content and model identifiers intact.

**关联需求 / Related requirements**

- SHL-ACCOUNT-01 · 展开当前账户菜单 / Open the signed-in account menu [口径联动 / Related behavior]：语言变化时，账户入口同步更新操作文案，仍指向同一身份。 / Changing language updates account menu actions without switching identities.

### SHL-ACCOUNT-01 · 展开当前账户菜单 / Open the signed-in account menu

入口动作 / Entry action

**功能说明 / Purpose**

核对当前登录身份，进入个人中心或结束本次登录。

Check which account is signed in, open its profile or end its session.

**入口状态与点击交互 / Availability and activation**

侧栏底部显示头像或姓名首字及角色；激活姓名展开菜单，再次激活收起。未登录时不显示此入口。展开时不切换工作空间。

Show an avatar or initial and the workspace role at the bottom of the sidebar. Activate the account name to expand or collapse the menu. Hide the entry when signed out; opening it keeps the same workspace.

**关联需求 / Related requirements**

- SHL-LOGOUT-01 · 退出当前登录 / Sign out of the current session [触发目标 / Opens]：退出当前身份需从这个账户菜单发起。 / Sign-out is available from this identity’s account menu.

### SHL-PROFILE-01 · 从账户菜单打开个人中心 / Open Profile from the account menu

入口动作 / Entry action

**功能说明 / Purpose**

让当前成员管理自己的资料和凭证，不必进入空间成员管理。

Let members manage their own profile and credentials independently of workspace member administration.

**入口状态与点击交互 / Availability and activation**

点击个人中心收起菜单并打开当前账号的资料页。切换资料标签时仍使用当前身份；不允许通过此入口指定另一成员。

Choosing Profile closes the menu and opens details for the signed-in account. Keep the identity fixed across profile tabs; the entry accepts no alternate member identifier.

**关联需求 / Related requirements**

- SHL-ACCOUNT-01 · 展开当前账户菜单 / Open the signed-in account menu [上游数据 / Data source]：个人中心读取展开菜单时对应的登录账号。 / Profile uses the signed-in account identified in the menu.

### SHL-LOGOUT-01 · 退出当前登录 / Sign out of the current session

入口动作 / Entry action

**功能说明 / Purpose**

结束当前账号对空间的访问，把设备交回登录页面。

End this account’s workspace session and return the device to sign-in.

**入口状态与点击交互 / Availability and activation**

点击退出后清除当前会话和部门身份映射，跳转登录页。后续访问受限页面需要重新登录；退出不会删除空间成员或已创建的数据集。

Sign-out clears the current session and its department identity mapping, then opens sign-in. Protected pages require a new session. Memberships and datasets survive sign-out.

**关联需求 / Related requirements**

- AUTH-MAIL-01 · 账号邮箱 / Account email address [触发目标 / Opens]：需要再次登录时，邮箱登录从账号输入开始。 / A new email sign-in begins with the account address field.
