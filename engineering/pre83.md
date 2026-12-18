# 预标注一期研发参考 / Implementation guide

交互条目见 [PRE83-ONTOLOGY](reference.html#PRE83-ONTOLOGY)、[PRE83-PICK](reference.html#PRE83-PICK)、[PRE83-QUEUE](reference.html#PRE83-QUEUE)、[PG83-SCHEME](reference.html#PG83-SCHEME)。场景与业务数据分开，讲解回放不写业务库。

| 对象 / Record | 字段和操作 / Semantics |
|---|---|
| `orient.preannotation.schemes.v1` | `id,datasetId,source,archived,versions[].{number,savedAt,config}`。`schemeConfig` 白名单，`saveScheme` 追加，`snapshotScheme` 深拷贝。版本中排除名单、票据和凭证。Append revisions; do not embed credentials or receipts. |
| `config` | `taskType,inputFields,inputFormat,contract.{roles,output,modelVersion,connectionRevision,adapter,validation},serviceId,versionIds,questionId,mappings,threshold,instruction,examples,execution,reviewRule`。本体任务只接受一个已发布 ID；分类 `contract.output.question` 保存名称和 ID。旧数组只读，迁移先重新选择。One published ID when required; preserve old arrays for reading. |
| `tars.pre83.* / trial` | 域、空间、数据集、版本、子集隔离。`id,at,actor,split,manifest,config,cost,results`。`quoteKey` 覆盖配置、报价、当前人、输入范围和试跑 ID 集；仅当前窗口 `preview` 可授权。Historical logs never authorize submission. |
| `preannotate` | `schemeSnapshot,runConfig,trialId,inputIds,inputRows,manifest,classificationQuestion,ontologySnapshots,integrationConnection,executionAttempts,results[itemId]`。`manifest[].resources[]` 包含 name/type/revision/stamp；缺少原修订记 null，stamp 为本地内容指纹，不作安全校验。Keep frozen members and snapshots with each job. |
| `tars.pre83.* / review:runId` | 保存条件和人工决定，按成员与预测指纹定位。`valid/empty/invalid/failed` 不被覆写。`hardcaseFixedLists` 另存固定成员、来源、修订键、操作者及条件，复用浏览出口。Review logs never rewrite predictions. Fixed lists retain provenance. |

`ontology/Preannotation.jsx` 负责平台向导；`hf/Binding.jsx`、`hf/binding.js` 负责已有连接的输出绑定。`preannotation/phase.js` 实现演示预测与清单。`RunEvidence.jsx` 核对真值来源、目标字段、本体版本和单选问题，按预测分数降序做同类 IoU ≥ 0.50 一对一匹配。`ReviewQueue.jsx` 在写入前复核用户、范围和成员，`explore/hardcaseState.js` 落固定名单。教学数据见 `journeys/pre83/receipts.mjs`。

The local demo simulates predictions. The existing external connector has a separate execution path. For a production backend, enforce authorization, revision checks and idempotency in the write transaction; browser role controls and local fingerprints are not substitutes for those guarantees.

### 交接记录恢复 / Restoring issued lists

`App.jsx` 先恢复版本、任务与成员，再读 `hardcaseFixedLists`。按工作空间、当前人及数据集隔离读取，只接受本轮最后一次请求。目录缓存和已发布版本快照不能代表名单已恢复。`FixedList.jsx` 核对原批号、范围、来源运行的固定输入和逐项来源。新单另存 `metadata.workspace`；旧单只读，按当前空间的来源运行校验，不迁移、不重算成员。`ReviewQueue.jsx` 以同次运行所有交接成员锁定勾选；事务内仍按运行和修订键查重。

Restore versions, jobs and membership before reading `hardcaseFixedLists`. Accept only the latest request for this workspace, principal and dataset. Catalog caches and published snapshots cannot establish readiness. Check the batch, scope, frozen inputs and member provenance. New receipts include `metadata.workspace`; verify older receipts against the workspace’s source run without migration or reconstruction. Lock issued IDs across the run and recheck duplicate revision keys in the write transaction.

验收 / Acceptance：暂扣名单读取，直链不得出现列表或导出，复核不能勾选；放行后只恢复原成员。读取失败或名单为空时保留批号并允许重新读取。 / Hold the read: no browse results, export or review selection. Release it: only the original members return. Keep the batch ID and offer retry on error or empty membership.

### 同一运行的重试边界 / Retry within a run

按固定清单和字段读取最新回执。只有明确为超时、限流、暂时不可用的调用或读取失败才可重试；未知原因、输入或权限错误、未处理、合法空和有效缺分均不进入。格式校验错误和映射冲突保留原回执，修正配置并重新试跑后另开运行。取消后恢复也按同一规则；空清单不发起、不记尝试、不占点数。重试前重新校验执行权、连接和余额。多图按字段次执行，按原报价成员去重预留，成员整体有效才结算。保存被重试字段的原回执，按样本更新当前成功数，不改已交接名单或人工结论。

Check the latest receipt for each pinned input field. Retry only explicit timeouts, throttling or temporary unavailability. Exclude unknown causes, input and access errors, pending items, valid empties and usable outputs without scores. Preserve format and mapping errors; fix the settings, rerun the trial and start a new job. Recheck permission, connection, balance and eligibility on requeue. No candidates means no request, attempt or hold. Process fields independently, reserve per unpaid member and settle only usable members. Keep prior receipts and issued lists intact.

验收 / Acceptance：道路 V1.1 day 全部划分，保留线 0.95。首次 171/194，11 超时恢复后 182/194，累计 205 字段次；6 格式、6 映射不变。历史 48 条仅 2 超时可补，恢复后 47/48；独立教学 5/8 → 6/8。 / Road at 0.95: 171/194 → 182/194 over 205 field runs, with six format and six mapping errors unchanged. The historical run reaches 47/48 after two timeouts recover; teaching replay is 5/8 → 6/8.
