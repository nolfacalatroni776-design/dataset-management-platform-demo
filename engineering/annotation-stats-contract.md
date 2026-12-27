# 标注事实与统计 JSON（v1）

每个实例先落为可定位的事实；任务状态另按样本保存。状态筛选直接读取成员名单；实例条件要求同一个事实命中。不预存所有属性组合，也不为分类、关系新建平台管理对象。

| 事实字段 | 含义 |
|---|---|
| `sample_id / instance_id / target_field / layer_id` | 数据集中的真实样本、层内实例与所附资源。不同样本或层可以重复使用一个局部框 ID。 |
| `source_type / entity_kind` | 来源为 `preannotation`、`ground_truth` 或 `imported`；区分对象、整条分类答案、片段与文本跨度。 |
| `class_id / class_name / display_name` | 本体标识、类别键、界面名；样本级答案额外保留 `question_key / value`。 |
| `confidence / area_ratio / duration_ms / span_length` | 未报告时为 null，不能作零分。图像使用归一化区域面积，音视频用毫秒，实体用字符跨度。 |
| `attributes / sample_context` | 实例原始属性与样本上下文分开；词典外原值不丢弃。天气例 `rain`，验证集 `val`。 |

`<taskId>-annotation-facts.jsonl` 每行一个当前命中的实例。没有命中时文件为空；实例命中名单按 `sample_id` 去重。状态下钻可能只有成员而没有实例，使用 `coverage.idsByState`。真值或导入层没有任务时，文件名前缀用层 ID。

| `tars.annotation_stats.v1` 字段（兼容历史旧名） | 口径 |
|---|---|
| `schema_version / meta` | 版本常量；`dataset_id / version / subset / split / source_type / task_id / layer_id / target_field / ontology:{id,version} / generated_at / applied_filters`。过滤器以 `{field,value}` 逐项记录，基线为 `[]`。无任务或本体时相应标识为 null。 |
| `coverage` | `total_samples = succeeded_samples + failed_samples + not_run_samples`；正常无目标 `valid_empty_samples` 属成功，超时和结构非法属失败。`samples_with_annotations / total_instances` 说明原始范围，`matched_samples / matched_instances` 说明当前命中，基线也返回这两个字段。 |
| `meta.snapshot_id / scope_kind` | 本地快照标记与统计范围；输入名单见 `sample_ids`，命中见 `matched_ids`。模型版本、服务修订、评分方法、来源、调用标记与尝试次数仅在有证据时记录。 |
| `coverage.idsByState` | 每个样本只属一态。U = ok + valid_empty；N = U + failed + invalid + pending。旧字段 failed_samples 是推理及校验失败之和。 |
| `members / memberCoverage` | 按字段和资源记录状态、可用对象数、可选空因与过滤数。部分成功不改变整行终态。 |
| `distributions` | 使用原始数值，边界见 lowerInclusive 和 inclusive，null 端点无限制。最后一档含最大值。主图不套用已选柱，明细与分类保留全部条件。低分含 3，边界严格介于 3 与 4 之间，达标含 4；以本次运行阈值为准。 |
| `objectCountDistribution / zeroFreqClasses` | 固定范围内按样本计 0、1、2、3+，正常空计入零档。固定本体中未出现的类别单列。 |
| `speakerStats / dimAverages` | 声道内按录音统计说话人；跨录音只汇总标签。评分分项仅按有限值求均值，并给有效数和总数。 |
| `objects[]` | 类别记录内含 `instance_count / sample_count`；实例占比分母是当前命中对象总数，样本覆盖率分母是固定范围成功样本数。`confidence` 含 min/p50/p95/max 与区间（最多五个等宽桶，少量离散值逐值展示）；`metrics` 只列有值指标。分位数按排序位置线性插值。尺度：小 `<1%`，中 `[1%,10%]`，大 `>10%`。 |
| `objects[].attributes[]` | `attr_id / attr_key / display_name / value_type / annotated_count / missing_count`；枚举及多选按值列 `value / label / instance_count / sample_count / ratio`，多选的百分比和可超过 100%。`unknown_values` 与词典内取值分列。数值给分位数与 bins，文本给非空数、长度分箱与前十个高频值。 |
| `classifications[]` | 每题带 `question_id / question_key / display_name / multi_select / answered_samples / missing_samples / values`。各答案以回答该题的去重样本数为分母。未运行和推理失败不当做漏答。 |
| `relations[]` | 根据样本层内真实端点关联；保留 ID、名称、方向、关系实例数、去重样本数，`top_pairs` 列起止类别与双计数。对象筛选后只保留至少一端命中的关系。 |
| `cross_tabs[]` | `dimensions` 声明 `keys` 的顺序，每个 cell 的 `instance_count` 与 `sample_count` 分别计数。道路示例按类别×车身颜色×天气；增加属性或划分条件也加入相应维度。 |

JSON 下载名 `<taskId>-annotation-stats.json`。计数使用数字，比例为 0–1；界面才格式化成百分比。对象、分类与关系列表无数据均输出空数组。不以生成文本的字数冒充实体数。
