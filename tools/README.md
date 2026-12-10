# tars-cli · 本机导入适配器

使用 Python 3 标准库；无需安装第三方包。设置随机环境变量 `TARS_TOKEN`。`python3 tars-cli serve ./pool --port 4411` 启动仅回环的演示接收器；`python3 tars-cli upload --workers 4 fileA fileB` 并发发送原始文件并校验 SHA-256。接收器的 `POST /bucket-events` 要求 `X-Tars-Signature` 为使用该密钥对原始 JSON 字节计算的 HMAC-SHA256 十六进制字符串，字段为 bucket、key、version。成功事件记入 `events.jsonl`，可在三期导入。`python3 tars-cli bag session.db3 > frames.jsonl` 只读流式导出 ROS2 SQLite 消息索引；原始 CDR 在包内保留。
