# 标注事实与统计 JSON（v1）

每个实例先落为可定位的事实；任务状态另按样本保存。任何条件先过滤事实，再从相同的事实列表计算统计与浏览名单。不预存所有属性组合，也不为分类、关系新建平台管理对象。

| 事实字段 | 含义 |
|---|---|
| `sample_id / instance_id / target_field / layer_id` | 数据集中的真实样本、层内实例与所附资源。不同样本或层可以重复使用一个局部框 ID。 |
| `source_type / entity_kind` | 来源为 `preannotation`、`ground_truth` 或 `imported`；区分对象、整条分类答案、片段与文本跨度。 |
| `class_id / class_name / display_name` | 本体标识、类别键、界面名；样本级答案额外保留 `question_key / value`。 |
| `confidence / area_ratio / duration_ms / span_length` | 未报告时为 null，不能作零分。图像使用归一化区域面积，音视频用毫秒，实体用字符跨度。 |
| `attributes / sample_context` | 实例原始属性与样本上下文分开；词典外原值不丢弃。天气例 `rain`，验证集 `val`。 |

`<taskId>-annotation-facts.jsonl` 每行一个当前命中的实例。没有命中时文件为空；当前名单为这些行 `sample_id` 去重后得到。真值或导入层没有任务时，文件名前缀用层 ID。

| `orient.annotation_stats.v1` 字段 | 口径 |
|---|---|
| `schema_version / meta` | 版本常量；`dataset_id / version / subset / split / source_type / task_id / layer_id / target_field / ontology:{id,version} / generated_at / applied_filters`。过滤器以 `{field,value}` 逐项记录，基线为 `[]`。无任务或本体时相应标识为 null。 |
| `coverage` | `total_samples = succeeded_samples + failed_samples + not_run_samples`；正常无目标 `valid_empty_samples` 属成功，超时和结构非法属失败。`samples_with_annotations / total_instances` 说明原始范围，`matched_samples / matched_instances` 说明当前命中，基线也返回这两个字段。 |
| `objects[]` | 类别记录内含 `instance_count / sample_count`；实例占比分母是当前命中对象总数，样本覆盖率分母是固定范围成功样本数。`confidence` 含 min/p50/p95/max 与五个区间；`metrics` 只列有值指标。分位数按排序位置线性插值。尺度：小 `<1%`，中 `[1%,10%]`，大 `>10%`。 |
| `objects[].attributes[]` | `attr_id / attr_key / display_name / value_type / annotated_count / missing_count`；枚举及多选按值列 `value / label / instance_count / sample_count / ratio`，多选的百分比和可超过 100%。`unknown_values` 与词典内取值分列。数值给分位数与 bins，文本给非空数、长度分箱与前十个高频值。 |
| `classifications[]` | 每题带 `question_id / question_key / display_name / multi_select / answered_samples / missing_samples / values`。各答案以回答该题的去重样本数为分母。未运行和推理失败不当做漏答。 |
| `relations[]` | 根据样本层内真实端点关联；保留 ID、名称、方向、关系实例数、去重样本数，`top_pairs` 列起止类别与双计数。对象筛选后只保留至少一端命中的关系。 |
| `cross_tabs[]` | `dimensions` 声明 `keys` 的顺序，每个 cell 的 `instance_count` 与 `sample_count` 分别计数。道路示例按类别×车身颜色×天气；增加属性或划分条件也加入相应维度。 |

JSON 下载名 `<taskId>-annotation-stats.json`。计数使用数字，比例为 0–1；界面才格式化成百分比。对象、分类与关系列表无数据均输出空数组。不以生成文本的字数冒充实体数。

