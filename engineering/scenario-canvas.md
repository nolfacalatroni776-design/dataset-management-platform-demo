# Tars 六个典型客户操作流程（SC-01 ～ SC-06）

## SC-01 把道路照片和标注交到同一份草稿 / Import road photos and returned labels

采集团队先交道路照片和清单，标注方稍后再交框文件。

在草稿选择「新增样本」。收到框文件后，改选「按 ID 补充字段或标注」，按同一个编号核对原图。

数据负责人从回执检查漏件，确认后发布版本，供标注或评估团队读取。

- 核心实体：DS, VER, SUB, SPL, IMP, ITEM, RES
- 规格入口：reference.html#IMP-WRITE-MODE

## SC-02 分别授权前视和后视相机 / Grant access to two camera sources

前视图在 A 桶，后视图在 B 桶。原件都由客户保管。

在集成管理分别设置读取范围。撤销 B 的授权后，后视图和后视框不可查看，前视仍可打开。

数据管理员将可用连接交给审核员；托管缓存另计，原件不占平台托管容量。

- 核心实体：SRC, LOC, STORE, FILE, RES, Entitlement
- 规格入口：reference.html#STG-PAGE-01

## SC-03 从客服录音中选出需要复核的对话 / Select support calls for review

质检员拿到一批录音和带时间的转写，想确认客户实际说了什么。

打开样本，点击有疑问的句子回听。筛出需要人工核对的录音，保存当前样本名单。

复核员按固定名单打开同一批录音和转写，逐条检查。

- 核心实体：ITEM, FIELD, IDX, VIEW, CandidateSet, VideoTrack, MedicalVolumeAsset
- 规格入口：reference.html#BRW-QUERY-01

## SC-04 把模型预测框交给审核员 / Send model boxes for review

算法同事先在模型广场用一张道路图片查看预测框。

到草稿选图像列、核对类别映射。试跑默认取 3 条真实有效样本，不足 3 条按实际 1–2 条；确认结果再提交批量任务。

审核员在预标注记录查看新的预测结果，原人工框仍保留。

- 核心实体：ONT, MODEL, ModelRevision, PRED, CanonicalEnvelope, RevisionLayer
- 规格入口：reference.html#MDL-TRY-05

## SC-05 导出训练范围，比较回传预测 / Export training data and compare returned predictions

算法团队要用自己的集群训练，需要可复用的发布版数据范围。

在评估报告打开外部训练对接，下载训练清单；独立测试用途的样本不进入清单。客户在自有集群训练，把预测按样本编号写到获授权的可写目标。

Tars 固定数据范围并比较回传预测。评估员选择同数据集、版本、子集和真值列，在两侧共同可评的样本上重算差值。

- 核心实体：EVAL, EvaluationRun, ExternalTrainingHandoff, VER, SUB, MODEL
- 规格入口：reference.html#EXT-TRAIN-01

## SC-06 交付一批选定的录音片段 / Deliver selected audio clips

业务方需要核对几段录音。先在浏览中选片段，保存要交付的名单。

接收方有原件读权时可以交引用清单；需要文件时，先核对导出权限和数据集策略，再提交打包。

在任务监控查看打包结果，将清单或可下载文件交给接收方。清单本身不授予读取原件的权限。

- 核心实体：SPAN, EXP, ExportFile, JOB, AUD, ACL
- 规格入口：reference.html#MC-QRY
