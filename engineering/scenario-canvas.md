# Tars 六大核心业务场景闭环（SC-01 ～ SC-06）

## SC-01 多源接入、版本草稿与子集划分治理 / Multi-Source Intake, Draft Versioning & Split Governance

本地文件、对象存储零拷贝与只读 SQL 三端全开「新增样本」与「按 ID 补充字段或标注」两模式；媒体列按值自动识别，草稿受 CAS 乐观锁与防泄漏测试集锁定保护，发布后冻结不可变快照。

- 核心实体：DS, VER, SUB, SPL, IMP, ITEM, RES
- 规格入口：reference.html#IMP-WRITE-MODE

## SC-02 对象存储零拷贝授权与空间用量隔离 / Zero-Copy Object Storage Grants & Managed Usage Isolation

在「集成管理」统一配置 S3 / OSS / GCS / MinIO 授权前缀与读写用途，每次读取按槽位实时复核权限；外部零拷贝原件不计入平台托管存储用量，撤权仅精准隔离受影响槽位。

- 核心实体：SRC, LOC, STORE, FILE, RES, Entitlement
- 规格入口：reference.html#STG-PAGE-01

## SC-03 多模态浏览、全行业专用查看器与质量语义策展 / Multimodal Browse, Domain Viewers & Semantic Curation

统一支持 2D 视觉、多候选偏好排序、ASR 多轨与单句 TTS 音频、原生视频双轨跨帧跟踪、3D 自动驾驶点云环视、具身 N-DoF 时序、医学 3D CT（真实 HU 门控）与复杂文档原页 PDF；配套质量扫描、去重与 2D 语义画布圈选。

- 核心实体：ITEM, FIELD, IDX, VIEW, CandidateSet, VideoTrack, MedicalVolumeAsset
- 规格入口：reference.html#BRW-QUERY-01

## SC-04 本体绑定、BYOK/私有模型单条试用与批量预标注 / Ontology Pinning, Playground & Batch Pre-labeling

在模型广场接入商业 BYOK API 或私有内网推理端点，按模态单条试用验证效果；批量预标注经 1–3 条试跑确认后异步执行，结果写入独立修订层，绝不污染人工真值。

- 核心实体：ONT, MODEL, ModelRevision, PRED, CanonicalEnvelope, RevisionLayer
- 规格入口：reference.html#MDL-TRY-05

## SC-05 定量评估、A/B 对比与外部训练集群开放闭环 / Evaluation, A/B Comparison & External Training Handoff Loop

针对 2D 检测、多候选偏好裁判、ASR/TTS 与视频跨帧跟踪执行定量评估与同口径 A/B 对比；一键打开「外部训练对接」抽屉导出非测试集发布快照至 Slurm/K8s/Ray，训后回传预测列回到 Tars 跑黄金集 A/B 验收。

- 核心实体：EVAL, EvaluationRun, ExternalTrainingHandoff, VER, SUB, MODEL
- 规格入口：reference.html#EXT-TRAIN-01

## SC-06 多模态片段策展、受控导出与全局任务监控 / Multimodal Moment Curation, Controlled Export & Jobs Monitor

在浏览中按父样本检索并合并视频/点云/音频/文档片段，保存零复制片段名单，按接收方权限选择 Mode A 引用清单（JSONL/Parquet）或 Mode B 物理包交付；全局任务监控实时追踪每条作业尝试与失败重试。

- 核心实体：SPAN, EXP, ExportFile, JOB, AUD, ACL
- 规格入口：reference.html#MC-QRY
