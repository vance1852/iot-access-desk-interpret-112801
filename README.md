# 政务辅办口译的双端交接与私密屏切换

fixtures/site.json 保存场地、设备和业务约定。fixtures/shift.ndjson 为合成班次记录，所有人、设备及凭据编号用于室内联调。

## 现场记录

公屏编号 public，面向居民的遮蔽端在 devices 里登记可观看位置。observed_visibility 表示屏的实测方向及屏面状态。screen_accept 仅表示显示器接到信封，rendered 给出实际呈现及观测位置，cleared 表示确实无旧内容。seat_attach 包括当前会话、授权席和租用屏。
utterance 的 seq 是会话内序号，sem 是语义版。resident_confirm 包括现场确认端、居民编号、序号和版本。repeat 更正语义文本从下一版起适用， public 字段为真只可使用事先标记的叫号通告。

## 本地回放

使用 Python 3.11 或更新版本，程序仅依赖标准库。在仓库根目录运行 `python3 -m unittest -v` 可检查数据与回放连接。运行 `python3 device_feed.py inspect` 查看设备消息数。`python3 device_feed.py serve` 在本机 9060 端口开启 HTTP 服务。可通过 --port、--trace 和 --outbox 调整监听端口、输入记录和发件文件。

设备信封每行包含 cursor、device、event 和 payload。cursor 从 1 开始，表示消息到达顺序；设备自身的时刻、序列和身份保留在 payload。可能晚到的现场消息按样本中的到达顺序回放。

GET /events 的 after 参数是最后读到的 cursor，缺省为 0，limit 在 1 到 250 之间。返回 events 以及可供下次读取的 after。POST /outbox 接收包含 device 和 payload 的 JSON 对象，返回 HTTP 202 表示发件已记入本地文件。实际设备的接收、读回和动作由各设备输入提供。
