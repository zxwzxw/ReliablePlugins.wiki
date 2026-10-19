# Reliable WebSocket Wiki：插件介绍与蓝图使用指南

插件 1.0.1 · 更新：2026-10-19

## 1. 插件介绍

Reliable WebSocket 将标准 WebSocket 客户端会话接入 Unreal Engine 蓝图与 C++，支持文本、JSON 对象、二进制消息、自动重连、有界待发送队列、可选应用层心跳和诊断。适用于聊天后端、实时通知、仪表数据与自定义实时服务。

当前验证为 **UE 5.6.1 / Windows 64 位**，描述文件面向 UE 5.6，且保留 Beta 标记。“UE 5.6+”宣传标签不等于已测试全部后续版本。其他版本需要源码构建及验证。运行时使用引擎 WebSockets 模块，不依赖 Python、外部 SDK 或另两款 Reliable 插件。

这是客户端，不包含服务端、Socket.IO 协议、MQTT、Unreal Actor 复制或房间匹配。服务地址、鉴权、业务消息格式及订阅协议由项目提供。没有预制玩法 Blueprint 资产或演示关卡；下面的示例资产需自己创建。

## 2. 安装与准备

1. 关闭编辑器，将插件放到 `YourProject/Plugins/ReliableWebSocket/`，确认 `.uplugin` 与 Source 在该目录中。
2. “编辑 → 插件”启用 Reliable WebSocket，按提示重启或编译。预编译模块需要匹配引擎，源码构建需要相应 C++ 工具链。
3. 创建 Actor 蓝图 `BP_RWSExample`，放入空白测试关卡。使用 Event Graph 中的 BeginPlay/Custom Event，不在 Construction Script 中建立业务连接。
4. 创建 `ReliableWebSocketConnection` 对象引用变量 `SocketConnection`。它不是 Actor，不用 Spawn Actor 创建。
5. 可选：按 [TestTools 说明](../TestTools/README.zh-CN.md) 启动本地服务，默认回显地址为 `ws://127.0.0.1:18081/echo`。

节点名保持英文，中文编辑器中搜索 `Create Connection`、`Send Text` 等英文关键词。找不到对象方法时，先从正确类型的对象引用拖线并搜索。

## 3. 推荐接法：创建连接，先绑事件，再 Connect

此接法能在连接之前绑定接收事件，适合服务器在握手后立即推送欢迎消息的情况。

### 3.1 获取子系统与创建 Options

在 Actor 事件图搜索 `Get Game Instance Subsystem`，Class 选择 `ReliableWebSocketSubsystem`；也可能显示类型专用的获取节点。使用当前运行中的 GameInstance，不要手工构造子系统。

创建 `Make RWSOptions`：

| 字段 | 第一次测试设置 |
|---|---|
| URL | `ws://127.0.0.1:18081/echo` |
| Protocol | 空，除非服务器要求子协议 |
| Headers | 空；鉴权测试后再添加 |
| Auto Reconnect | true |
| Enable Heartbeat | false |
| 其余参数 | 保持默认 |

调用子系统的 `Create Connection(Options, Error)`。检查返回对象有效、Error=None，再保存至 SocketConnection。校验失败不要继续调用 Connect。

### 3.2 创建匹配签名的事件

从 SocketConnection 引用拖出 `Bind Event to On State Changed`。从红色 Event 引脚创建匹配的 Custom Event，例如 `HandleSocketState`；不要手写一个缺少参数的事件来凑接线。

按同样方式绑定：

| 事件 | 参数 | 示例处理 |
|---|---|---|
| On State Changed | Connection、State | Switch on ERWSState，更新界面 |
| On Text Message | Connection、Message | Print String(Message) |
| On Binary Message | Connection、Data | 保存/消费 Byte 数组 |
| On Error | Connection、Reason | Get Reason Description，显示原因 |
| On Retry Scheduled | Connection、RetryNumber、DelaySeconds | 显示重连等待 |

把绑定节点的执行线串联，**全部绑定后**才对 SocketConnection 调用 Connect。检查 Connect 的 bool；true 只表示已开始连接流程，实际成功要等 State=Connected。

```text
BeginPlay → 获取 ReliableWebSocketSubsystem
  → Create Connection → 检查对象 → 保存 SocketConnection
  → 绑定状态、文本、二进制、错误、重试事件
  → SocketConnection.Connect

HandleSocketState → Switch ERWSState
  Connected → Send Text("hello-plugin")
  Backoff   → 显示重连等待
  Failed    → 显示失败，可由用户决定再次连接
  Closed    → 显示已断开

HandleTextMessage → Print String(Message)
```

这是逻辑连线示意，不是可导入蓝图代码。接收事件中不要无条件把收到的内容再次 Send Text；连接回显服务器时会形成无限收发循环。

### 3.3 通过标准

运行后看到 Connecting → Connected，随后收到 `hello-plugin` 回显。把发送内容换成 `你好🙂`，也应收到相同文本。不能仅凭 Connect 返回 true 或 Send Text 返回正数判定远端已收到消息。

## 4. 另一种接法：Connect Web Socket 异步节点

```text
BeginPlay → Connect Web Socket(Options)
  Connected → 保存 Connection → 绑定 On Text Message → Send Text
  Failed    → 显示 Reason
  Then      → 可保存 Action，首次连接过程中用于 Cancel
```

Connected/Failed 是一次性的首次连接结果。成功后的会话由子系统继续持有；后续重连使用 Connection 的 On State Changed，而不是等待异步 Connected 输出再触发。

Action.Cancel 取消首次连接操作；首次成功之后 Action 已完成，调用它不会关闭现有会话。成功后要断开应对 Connection 调用 Disconnect。需要在首次连接前接住服务器立即推送的消息时，使用上一章对象方式提前绑定。

## 5. 文本、JSON 和二进制消息

### 5.1 发送文本

`SocketConnection → Send Text(Message)` 返回本地 MessageId。正数表示进入插件待发送队列，0 表示拒绝。拒绝时查看 On Error 和状态；未 Connect 的 Idle 状态不能靠离线队列发送。

### 5.2 发送 JSON

把 `{"action":"subscribe","topic":"updates"}` 传给 `Send Json`。此节点只接受 JSON 对象，不接受数组、普通字符串或数字；可先用 `Is Json Object` 检查。服务端必须理解你的字段，插件不自动包装特定厂商消息协议。

接收 JSON 时仍从 On Text Message 获得 String。可以由应用使用自己的解析方案；若选用另外的 JSON 工具，那是应用选择，不是本插件必须依赖 Reliable HTTP。

### 5.3 发送/接收二进制

从 Byte 数组变量或 `Make Array` 构造数据，传入 `Send Binary`。On Binary Message 返回已经组装完整的消息，包括合法的空消息。文本按 UTF-8 字节限制，二进制按实际字节限制；不要把单条消息字节上限理解为字符数。

### 5.4 提交不等于送达

On Message Submitted 表示消息交给本地 IWebSocket，并非服务器 ACK。已提交消息不会在断线后自动重放。需要业务确认、补发与去重时，应用和服务端共同设计 requestId、ACK、过期和幂等策略。

## 6. 自动重连与业务订阅恢复

状态枚举为 Idle、Connecting、Connected、Backoff、Closed、Failed，没有名为 Reconnecting 的额外状态。

开启 Auto Reconnect 后，传输故障或远端关闭可能进入 Backoff，再次尝试；短暂连接成功不一定清空重试预算，达到 StableConnectionSeconds 才会按策略重置。On Error 可以是可恢复错误，不要在任意错误回调中立即永久 Remove Connection。

将“恢复订阅”放入 On State Changed 的 **每次 Connected 分支**。所有事件只在创建连接时绑定一次，不要每次 Connected 再绑定一次，避免业务回调重复。

本地断线测试：

1. URL 改为 `ws://127.0.0.1:18081/drop-once?key=wiki001`，Auto Reconnect=true。
2. 创建 Actor 的 bool 变量 `DropSent=false`。
3. Connected 分支：若 DropSent=false，先设 true 再 Send Text(`drop`)；若 true，Send Text(`hello-after-reconnect`)。
4. 第一次发送会让测试服务中断一次；应出现 Backoff/Connecting，再次 Connected 后收到 hello-after-reconnect 回显。
5. 重复测试更换 key 或重启服务。不要在 Backoff 回调里再无条件 Connect，让插件自己的重连调度工作。

Update Headers 仅替换后续握手头，不改变当前已建立的连接，也不会自动向鉴权服务器获取新 Token。应用可在重试等待期间取得新凭据并更新，下一次握手才使用它。

## 7. 待发送队列和节流

队列只保存**尚未提交到底层**的消息。Queue While Offline=true 允许 Connecting/Backoff 期间排队；Idle、Closed、Failed 不接受这类发送。队列容量、TTL 和策略仍会生效。

| 参数 | 默认值 | 含义 |
|---|---:|---|
| MaxQueuedMessages | 128 | 未提交消息条数上限 |
| MaxQueuedBytes | 4,194,304 | 默认总容量 4 MiB |
| MaxMessageBytes | 1,048,576 | 默认单条 1 MiB，不能大于队列字节容量 |
| OverflowPolicy | RejectNewest | 也可 DropOldest，丢弃旧的未提交消息 |
| MessageTTL | 30 秒 | 0 表示不因时间过期 |
| SendBytesPerSecond | 1,048,576 | 本地交给底层的令牌桶速率，不是测速结果 |
| MaxMessagesPerTick | 16 | 每 Tick 提交预算 |
| MaxReceiveBytes | 1,048,576 | 完整接收消息与相关回调约束 |

处理 On Message Dropped，读取 MessageId、Reason。QueueFull、Expired、QueueCleared、Stopped 等原因对应不同业务决策。Clear Queue 只清未提交消息，不断开连接。

实时音视频等时效消息可关闭离线排队或缩短 TTL。插件队列限制不等于引擎、TLS、操作系统发送缓冲都受同一限制；持续发送到慢端时仍应验证项目实际负载。

## 8. 应用层心跳

默认关闭。启用前确认服务器支持你配置的**文本**请求/回复协议，例如精确的 `rws:ping` / `rws:pong`。

| 参数 | 默认值 |
|---|---:|
| EnableHeartbeat | false |
| HeartbeatInterval | 15 秒 |
| HeartbeatTimeout | 5 秒 |
| HeartbeatRequest | rws:ping |
| HeartbeatResponse | rws:pong |

可在本地 `/echo` 服务开启默认心跳测试，它认识该约定。等待中的精确回复由插件消费，不会作为普通 On Text Message 再发给业务。普通聊天流量不会替代心跳回复，也不会取消心跳超时。

这是应用层文本心跳，不是一个可对任意 WebSocket 服务通用配置的控制帧 Ping/Pong API。不支持该约定的服务应保持关闭或使用服务实际实现的协议。

## 9. 连接选项、校验与生命周期

| 参数 | 默认值 / 规则 |
|---|---|
| URL | 必填，合法小写 ws:// 或 wss://，非 ASCII 路径/查询应编码 |
| Protocol | 空；填写时为单个合法子协议 token |
| Headers | 可选 String Map，受限制，不手动覆盖握手保留头 |
| AutoReconnect | true |
| MaxRetries | 8，指首次之后的重试次数；0 表示不重试 |
| InitialRetryDelay / MaxRetryDelay | 0.5 / 30 秒 |
| RetryJitter | 0.2 |
| ConnectTimeout | 10 秒 |
| StableConnectionSeconds | 10 秒 |
| CloseOnMapChange | false |

`Validate Options` 只检查配置，不发起网络。`Get Reason Description` 可将 Reason 转成中文 FText。跨地图保留是默认行为，但如果自己在 Actor EndPlay 调用了 Disconnect，当然会主动断开。

- **Disconnect**：停止连接与重试，清空未提交队列，状态 Closed；保留对象，可再次显式 Connect。
- **Remove Connection**：由子系统永久移除并释放会话，之后不能用同一个对象重连。
- **Disconnect All / Get Connections**：停止该子系统的全部连接但保留对象 / 查询其连接列表；避免把全局停止误用于只关闭一个界面的场景。
- **GameInstance 结束**：释放其全部会话。

短期测试 Actor 可在 EndPlay 对有效连接 Disconnect。需要跨图长期连接时，把引用与业务处理放到持续存在的 GameInstance 相关逻辑，不依赖即将销毁的关卡 Actor。子系统最多保留 64 个连接，结束的无用连接应 Remove。

## 10. WSS、证书和鉴权

给 Headers 的 Authorization 加入应用取得的 Bearer 值，实际有凭据的服务使用 wss://。插件不包含浏览器登录、refresh_token 服务或自动鉴权刷新流程。

证书验证保持启用，证书信任和打包由 Unreal 后端及项目配置决定。生产 WSS 使用**匹配证书 DNS SAN 的域名**。UE 5.6 libwebsockets 对仅 IP SAN 的数字地址存在名称校验限制；不要把 `127.0.0.1` 与有 localhost 域名证书的测试服务混用。

本 Wiki 的本地 ws:// 服务不承担 WSS 证书验收。不要把开发测试 CA 或私钥当作生产证书打包，也不要通过跳过验证来排错。

## 11. 诊断和事件参考

“窗口 → **Reliable WebSocket Diagnostics**”显示运行中会话，支持导出到 `Saved/ReliableWebSocket/diagnostics.json`。它是编辑器面板；打包游戏使用对象查询 API 或你自己的 UI。

常用对象方法：Get State、Get Diagnostics、Get History、Get Diagnostics Json。计数包括 Attempts、Connections、SubmittedMessages、ReceivedMessages、DroppedMessages、QueuedMessages、QueuedBytes、RetryCount；它们随连接对象生命周期累计，不在每次重连都清零。

| 事件 | 主要参数 / 用途 |
|---|---|
| OnStateChanged | Connection、State；驱动状态 UI 与重新订阅 |
| OnTextMessage / OnBinaryMessage | 完整业务消息 |
| OnMessageSubmitted | MessageId、Reason；本地提交通知 |
| OnMessageDropped | MessageId、Reason；已接纳消息被丢弃 |
| OnError | Reason；不保证是不可恢复终结 |
| OnRetryScheduled | RetryNumber、DelaySeconds |
| OnTransportClosed | Code、bWasClean；底层远端/关闭回调 |

手动 Disconnect 会先解除底层事件，再通过 Closed 状态通知，不应依赖 On Transport Closed 完成所有主动关闭逻辑。诊断不保留 URL、头、消息正文和远端关闭原因原文；应用日志另行负责。

## 12. 常见错误与 FAQ

| Reason / 现象 | 建议 |
|---|---|
| InvalidOptions / InvalidEndpoint | 校验 URL、子协议、超时与大小配置 |
| TransportError / ConnectTimeout | 服务是否运行，升级握手、网络、证书、代理 |
| HeartbeatTimeout | 先确认服务器认识文本心跳约定 |
| RetryExhausted | 预算用尽；排除故障后由用户显式重连 |
| QueueFull / MessageTooLarge | 减少发送量，选择合理队列/单条上限 |
| NotRunning | 先 Connect；检查 Idle、Closed、Failed |
| ReceiveLimit | 远端消息或处理积压超限；检查负载与限制 |
| 相同消息回调多次 | 是否重复绑定事件，或在回显接收中再次发送 |

**Q1：能连接 Socket.IO 地址吗？** 不能直接使用，Socket.IO 额外协议需要自己实现。

**Q2：Connect 返回 true 就能确认连接成功吗？** 不能，等待 Connected 状态。

**Q3：Send Text 返回正数代表送达吗？** 只代表本地队列接纳；以业务 ACK 或本地测试的回显验证往返。

**Q4：为什么重连后异步 Connected 不再执行？** 异步节点只负责首次结果，后续看对象状态事件。

**Q5：重连会恢复聊天频道订阅吗？** 不会，应用需要在每次 Connected 时恢复订阅。

**Q6：已发送消息会自动补发吗？** 已交给底层的消息不会自动重放；需要应用定义确认、去重和重发策略。

**Q7：为什么发到离线队列仍返回 0？** 只有 Connecting/Backoff 支持该排队，未启动或已停止不支持；容量和大小限制也会拒绝。

**Q8：心跳回复没有进入文本事件正常吗？** 正常，等待中的匹配回复由插件消费。

**Q9：换 Token 后为何当前连接没变？** Update Headers 只影响下一次握手；已经建立的会话由服务端定义认证寿命。

**Q10：如何主动断开而不重连？** Disconnect；它会停止自动重试。

**Q11：Remove 后还能 Connect 吗？** 不能，请重新 Create Connection 并绑定事件。

**Q12：蓝图里需要 C++ 或额外 HTTP 插件吗？** 使用蓝图 API 不需要写 C++；源码构建需要工具链。HTTP 插件不是依赖。

**Q13：可以用于实时音视频吗？** 能发送字节，但编解码、分包、同步、时效和服务协议要自己实现，不能把队列当成实时媒体引擎。

**Q14：本地能连，打包 WSS 失败怎么办？** 检查目标包证书信任、DNS 与证书匹配、网络环境和构建配置；本地明文 ws 测试不能证明 WSS 配置正确。

## 13. 手动验证清单

测试文本/中文与 emoji 回显、二进制回显、Send Json 对非对象的拒绝、一次断线后的重连、Connected 订阅恢复、手动 Disconnect 不再重试、关闭 GameInstance 后会话释放，以及项目自己的 WSS/鉴权端点。收到回显或业务 ACK 才能验证相应往返。

接口依据当前源码公开头文件及实现；节点图为手工搭建指导，没有附带可导入蓝图。历史 UE 5.6.1 / Win64 验收与这次 Wiki 编写是不同工作。
