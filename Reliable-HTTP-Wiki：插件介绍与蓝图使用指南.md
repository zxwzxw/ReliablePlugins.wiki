# Reliable HTTP Wiki：插件介绍与蓝图使用指南

文档对应插件 1.0.1 · 更新：2026-10-19

## 1. 插件介绍与适用范围

Reliable HTTP 为 Unreal Engine 蓝图和 C++ 提供 HTTP(S) 客户端请求、排队与并发控制、有限重试、取消、JSON 转换、可选令牌刷新，以及文件上传和有界缓冲下载。适用于 REST 接口、配置读取、账号后端通信和小到中等响应的数据交换。

当前验证环境为 **UE 5.6.1 / Windows 64 位**；描述文件面向 UE 5.6。宣传图中的“UE 5.6+”不代表后续每个引擎版本都已完成编译与运行验收。其他版本使用源码重新构建并验证。插件独立运行，不依赖另外两款 Reliable 插件；游戏运行时不依赖 Python 或指定云服务。

它不提供服务端、Steam/EOS 房间、Actor 复制或 RPC，也不提供断点续传和流式大文件下载。包含的是从 C++ 反射生成的蓝图 API，不是预制玩法蓝图资产；本指南里的 `BP_...`、`WBP_...`、`S_...` 均需自己创建。

## 2. 安装与蓝图准备

1. 关闭编辑器，把插件目录放入 `YourProject/Plugins/ReliableHttp/`，确认该目录中直接包含 `ReliableHttp.uplugin` 和 `Source`。
2. 打开项目，在“编辑 → 插件”搜索 Reliable HTTP，启用并按提示重启。不要同时在引擎和项目目录安装重复副本。
3. 使用预编译包时确保引擎构建匹配；提示模块不兼容时，用当前引擎要求的 C++ 工具链重新构建源码。不要通过改文件名来绕过模块不兼容。
4. 在自己的内容目录创建 Actor 蓝图 `BP_RHExample`，放入测试关卡。打开 **Event Graph**，从 `Event BeginPlay` 或按钮调用的 Custom Event 发起操作。
5. 右键搜索 `Send Reliable HTTP`。节点仍使用英文名称，悬停可查看中文说明。若搜索不到，先确认插件启用、项目编译成功，并在运行时 Actor/Widget 事件图中搜索。
6. 所有管理 API 从游戏线程调用；不要在 Construction Script 中进行网络业务，也不要用阻塞循环等待异步结果。

本文示例优先使用随文档附带的可选本地服务，启动方法见 [TestTools 中文说明](../TestTools/README.zh-CN.md)。不启动该服务时，应把示例 URL 换成自己的真实接口。

## 3. 第一个蓝图：GET 请求

### 3.1 创建 Options

在 `BP_RHExample` 中放置 `Send Reliable HTTP`。从 Options 引脚拖线创建 `Make Reliable Http Options`；也可拆分结构体引脚，或在 Make 节点详情中显示需要的参数。

| 参数 | 本例设置 |
|---|---|
| URL | `http://127.0.0.1:18080/health` |
| Verb | `GET` |
| Expect Json / `bExpectJson` | true |
| Body、Binary Body、Upload File Path | 全部为空 |
| Download File Path | 空，表示读取普通响应 |
| Use Bearer Token / `bUseBearerToken` | false |

### 3.2 连接事件

```text
Event BeginPlay → Send Reliable HTTP
                    Options ← Make Reliable Http Options
                    On Success → Break Reliable Http Result → Print String(Body)
                    On Failure → Break Reliable Http Result → Get Error Description(Error) → 显示错误
                    On Retrying → 显示 NextAttempt 与 DelaySeconds
```

这是连线示意，不是能直接粘贴进编辑器的蓝图序列化代码。

1. 把 BeginPlay 白色执行线接到异步节点输入。
2. 从 Result 引脚创建 `Break Reliable Http Result`，在 On Success 分支打印 Body、Status Code。
3. 在 On Failure 分支打印 Error、Status Code，必要时查看 Error Message；正式界面可以使用 `Get Error Description` 返回的 FText。
4. 编译、保存、运行。应得到 200，正文包含 `"ok": true`。
5. 把成功/失败当作终结事件；节点普通的即时执行输出 **Then** 只表示异步操作已被激活，不能在 Then 后直接读取“完成结果”。

### 3.3 如何保存与取消 Action

把异步节点的 Action 输出提升为变量 `ActiveHttpAction`，在 Then 执行分支保存它。取消按钮中：`Is Valid(ActiveHttpAction) → Cancel`。不要等 On Success 才保存 Action，否则下载/请求过程中无法通过该变量取消。

若可能同时请求多次，不要只用一个变量覆盖所有 Action；使用数组、业务 ID，或采用下文 Tag/Request 对象方式。取消后走失败路径，Error 为 Cancelled；不要把它提示成服务器异常。

## 4. POST、查询参数与请求头

### 4.1 POST JSON

把 Options 放入一个 `Reliable Http Options` 类型变量，按下面设置：

| 字段 | 值 |
|---|---|
| URL | `http://127.0.0.1:18080/echo` |
| Verb | `POST` |
| Body | `{"message":"你好","count":1}` |
| Headers | String→String Map：`Content-Type` → `application/json` |
| Expect Json | true；它检查的是响应，不是请求体 |

Headers 可连接 `Make Map`，键和值都是 String。服务器返回 JSON 中的 method 应为 POST，body 字段包含你发送的文本；body 被嵌入外层 JSON 时出现引号转义属于正常编码。

常规文本 Body 使用 UTF-8。载荷优先级是 **UploadFilePath > BinaryBody > Body**，因此改测文本前要清空旧上传路径和二进制体。GET、HEAD、OPTIONS 三种方法的三个载荷字段必须全部为空。

### 4.2 构造查询参数

```text
Make Map { q: "你好 世界", page: "1" }
  → Build URL(BaseURL = http://127.0.0.1:18080/echo)
  → Options.URL → Send Reliable HTTP
```

`Build URL` 对键和值编码；传入未编码的原始文本，避免重复编码。基础地址不要包含 `#fragment`，也不要包含用户名密码。不要把 Token 放入查询参数。

### 4.3 请求头与响应头

`Headers` 是字符串 Map；同名键的大小写变体会覆盖原值，不能据此创建重复请求头。不要自行设置 Host、Content-Length、Transfer-Encoding。普通静态 Bearer 头可由应用填入 Authorization；使用插件托管鉴权时不要再手动设置它。

响应读取用 `Get Response Header(Result, Name)`；需要全部同名值（例如 Set-Cookie）时用 `Get Response Header Values`。Result.Headers 为小写键对应的最后一个值，RawHeaders 保留原始头列表；插件没有独立持久化 Cookie 管理器。

## 5. JSON 与自定义蓝图结构体

1. 在内容浏览器创建 Structure `S_RHDemo`，添加 Message（String）、Count（Integer）。
2. 在 Actor 中创建该类型变量，或使用 `Make S_RHDemo` 设置数据。
3. 添加 `Struct To Json`，把实际结构体连接到 Struct 通配引脚，再把输出 Json 保存为 String。检查返回 bool。
4. 添加 `Json To Struct`，Json 输入使用上一步结果。从 Struct 输出连接到同类型目标变量的 **Set 节点 Value 输入**，确定通配类型。
5. 执行线上根据返回 bool 做 Branch，只有 true 分支执行该 Set，再 Break 变量读取 Message、Count；false 分支显示 Error，不更新旧业务数据。
6. 自己的服务端 JSON 必须匹配转换器使用的字段名、嵌套结构和类型；先观察 `Struct To Json` 的实际输出，再约定接口字段。通配引脚需要连接真实结构体以确定类型，不能把它理解为固定 int32。

`Expect Json` 只要求成功响应是合法 JSON，不会自动生成或填充你的结构体。`Is Valid Json` 可独立检查文本。HEAD、204 或空正文接口通常应关闭 Expect Json；正常 HTTP 状态仍可能因为 JSON 解析失败而进入 On Failure。

## 6. Request 对象与统一管理

需要保存 Request、按分组取消或查询状态时使用对象 API：

```text
Get Game Instance Subsystem(Class = ReliableHttpSubsystem)
  → Can Accept Requests → Branch
  → Send(Options) → Is Valid(Returned Request) → 保存 ActiveRequest
  → Bind Event to On Completed
  → Bind Event to On Progress
  → Bind Event to On Retry
```

在当前 Actor 的事件图搜索 `Get Game Instance Subsystem`，Class 选择 ReliableHttpSubsystem；编辑器也可能显示对应类型的专用获取节点。不要自己 Construct 一个子系统。

`Send` 在后续 Tick 才执行，返回后应**立即绑定事件**，中间不要插入 Delay。On Completed 的 Result 同时覆盖成功、失败和取消，应先检查 Success/Error。`Can Accept Requests` 只是即时检查，仍要检查 Send 的返回对象；容量满或子系统关闭时可能为空。

- Request：`Cancel`、`Get State`、`Is Finished`、`Get Result`、`Get Request Id`。
- Subsystem：`Cancel By Tag`、`Cancel All`、`Get Pending Count`、`Set Max Concurrent Requests`。
- Options.Tag 可设为 `InventoryUI`，界面关闭时对该 Tag 取消，不影响其他功能请求。

请求由 GameInstance 持有，默认可跨关卡继续。Actor 被销毁不等于业务请求自动取消；明确设计页面/Actor 结束时是否 Cancel。不要让已经销毁的界面继续承担结果展示职责。

## 7. 参数与重试策略

| 选项 | 默认值 | 使用说明 |
|---|---:|---|
| AttemptTimeoutSeconds | 20 秒 | 单次尝试超时 |
| TotalTimeoutSeconds | 90 秒 | 包括排队、重试等待和鉴权刷新 |
| MaxResponseBytes | 67,108,864 | 默认 64 MiB，最多 512 MiB |
| Retry.MaxAttempts | 3 | 包含第一次尝试，范围 1–10 |
| Retry.BaseDelaySeconds | 0.5 秒 | 首次退避等待 |
| Retry.MaxDelaySeconds | 30 秒 | 最大重试等待 |
| Retry.bJitter | true | 为重试间隔加入随机抖动 |
| Retry.bRespectRetryAfter | true | 支持秒数与 HTTP 日期 |
| Retry.bAllowNonIdempotentRetries | false | POST/PATCH 重试须显式开启 |
| bExpectJson / bUseBearerToken | false / false | 按接口要求开启 |

“项目设置 → 插件 → Reliable HTTP”中的默认并发为 6、未完成请求容量为 256、诊断历史为 100。未完成包括运行、排队、退避及等待鉴权的请求；这些不是每帧请求次数。

常规可重试故障包括连接失败、单次超时，以及 408、429、500、502、503、504。GET、HEAD、PUT、DELETE、OPTIONS 默认允许按策略重试；POST/PATCH 需业务确认可安全重放。`IdempotencyKey` 只负责发送头，幂等语义必须由后端实现。

本地测试：URL=`http://127.0.0.1:18080/flaky/manual?run=wiki001`，GET，MaxAttempts=3。服务前两次返回 503，第三次成功，On Retrying 应触发两次。重复测试换 run 或重启服务。Retry-After 超过允许上限或总时限不足时不会提前重试。

## 8. Bearer 鉴权与共享刷新

可以直接通过 Headers 发送普通 Authorization；需要自动刷新时才使用下面的托管配置。不要将这两种方式混用到同一个请求。

1. 获取 ReliableHttpSubsystem。
2. 创建 `Make Reliable Http Auth Config`：ResourceOrigin 为精确源 `scheme://host[:port]`，**不含路径和末尾斜杠**；填写 RefreshURL、AccessToken、RefreshToken，可选 ClientId。
3. 调用 `Configure Authentication` 并检查 bool。配置替换会结束旧鉴权相关请求，不要每次发请求都重新配置。
4. 业务 Options 开启 Use Bearer Token，URL 必须属于配置的精确源，Headers 不再加入 Authorization。
5. 安全可重放的业务请求遇到 401 时，可以参与同一次刷新。刷新端接收 form-urlencoded POST：grant_type=refresh_token、refresh_token，可选 client_id。
6. 刷新响应必须含非空 access_token，可选新 refresh_token。每个业务请求只允许一次鉴权重放，独立于普通重试预算；POST/PATCH 仍需显式允许重放。
7. 登出时调用 `Clear Authentication`，它还会终止依赖旧鉴权的请求。Token 保存在运行时内存，不由插件自动写入配置。

随文档本地服务可用以下测试值：ResourceOrigin=`http://127.0.0.1:18080`，RefreshURL=`http://127.0.0.1:18080/token`，AccessToken=`expired-wiki001`，RefreshToken=`wiki001`，业务 GET=`http://127.0.0.1:18080/protected?run=wiki001`。这是本机测试凭据；真实服务使用自己的 HTTPS 地址与认证流程。

没有浏览器登录、client secret 交换或特定服务商 SDK。刷新请求本身不自动重试，避免盲目重放已经轮换的 refresh token。

## 9. 文件上传与下载

### 9.1 原始文件上传

设置 UploadFilePath 为存在的本地文件，Verb 使用服务端要求的 POST/PUT，Content-Type 按后端要求填写。清空其他载荷以免混淆。该方式是原始文件流，不是 multipart；传输结束前不要修改源文件。

### 9.2 multipart/form-data

1. 使用一个可写的 Options 结构体变量，设置 URL 和 Verb=POST。
2. `Load Multipart File(Path, FieldName, ContentType)`，检查 bool 和 Error；成功得到 Multipart File。
3. 将文件放入数组，文本字段放入 String→String Map。
4. `Set Multipart Body(Options, Fields, Files, Error)` 修改该 Options 变量；成功才继续发送同一个变量。
5. 不要之后再覆盖生成的 Content-Type/boundary。失败时修正 Error，不发送半成品。

整个 multipart 缓冲体包括边界在内最多 64 MiB，并非每个文件各 64 MiB。

### 9.3 保存响应为文件

1. Verb=GET；DownloadFilePath 使用可写完整路径。可以使用引擎 `Get Project Saved Directory` 或 `Project Saved Dir`，再组合 `RHDownloads/sample.bin`。
2. Expect Json 通常为 false；可选 ExpectedSHA256 为可信来源提供的 64 位十六进制摘要。
3. On Success 后读取 SavedFilePath、SHA256；下载结果的 Body/Bytes 不用于保留另一份文件内容。
4. 失败查看 Error。摘要不符时不会替换已有目标文件。

该下载接收的是有大小上限的完整缓冲响应，之后校验并替换文件。没有 Pause、Range 续传或操作系统后台传输；较大资源改用专用流式下载管理器。响应转换和文件保存还可能产生额外内存与游戏线程开销。

## 10. 结果、进度与诊断

| 结果字段 | 含义 |
|---|---|
| bSuccess / Error | 包括所要求的 JSON、校验、写入等处理是否成功 |
| StatusCode | 最近 HTTP 状态；未取得有效响应时可为 0 |
| Body / Bytes | 普通响应的文本与原始字节；HTTP 错误正文可能包含后端信息 |
| Attempts / ElapsedSeconds | 尝试次数和耗时 |
| SavedFilePath / SHA256 | 文件保存成功后的路径与摘要 |
| RequestId | 关联脱敏诊断的请求标识 |

Progress 只有 Attempt、BytesSent、BytesReceived；不承诺总字节数或可靠百分比，重试后字节计数会重置。不要用固定猜测的总大小计算“真实进度”。

`Get Diagnostics` 返回有界历史，`Export Diagnostics(FilePath)` 写出 JSON，`Clear Diagnostics` 清空历史。**HTTP 插件没有编辑器诊断窗口**。导出不含 URL、Tag、头、Token 和正文，但这不控制引擎日志或你自己 Print String 的内容。

## 11. 故障排查

| 现象 / Error | 检查与处理 |
|---|---|
| 节点搜索不到 | 插件启用、构建、事件图上下文、英文名称 |
| InvalidRequest | URL、方法、保留头、载荷规则、限值；队列满也检查 Pending 数量 |
| Network / Timeout | 服务是否启动、DNS/证书、代理、单次与总时限 |
| HttpStatus | 查看 StatusCode；401 需鉴权，404 检查路径，503 检查服务与重试 |
| InvalidJson | 响应是否 JSON；HEAD/204/空正文时关闭 Expect Json |
| ResponseTooLarge | 按真实需求调整限制，或拆分接口响应 |
| Authentication | 精确源、令牌、刷新响应和重放许可 |
| FileIO / Integrity | 路径、空间、权限、文件占用与可信摘要 |
| Unsupported | 当前引擎 HTTP 后端没有接受所需有界接收流 |
| Cancelled | 用户或业务主动取消，按业务状态处理 |

本地连接受系统代理影响时，可在编辑器启动参数中加入 `-HttpNoProxy=127.0.0.1,localhost`。不要以关闭 HTTPS 证书校验作为排错方案。

## 12. 常见问题

**Q1：蓝图项目能用吗？** 能，运行时 API 和异步节点对蓝图开放；源码构建仍需要引擎要求的 C++ 工具链，预编译包需匹配引擎。

**Q2：Then 是否代表请求成功？** 否，它是即时执行输出；等待 On Success / On Failure。

**Q3：为什么 200 仍然失败？** JSON 不合法、响应超限、摘要不匹配或文件保存失败都可能使整个操作失败。

**Q4：GET 能发送 Body 吗？** 当前实现拒绝 GET/HEAD/OPTIONS 的 Body、BinaryBody 和 UploadFilePath；把参数放进查询字符串，或按服务约定使用其他方法。

**Q5：POST 会自动重试吗？** 默认不进行普通 POST/PATCH 重试。开启前必须确认后端支持安全重放；仅填写 IdempotencyKey 不足以保证安全。

**Q6：为何 On Retrying 两次但 Attempts=3？** MaxAttempts 包含首次尝试。重试事件报告下一次尝试与等待时间。

**Q7：Expect Json 会直接得到结构体吗？** 不会；它只检查 JSON 合法性，结构体转换要显式调用 Json To Struct。

**Q8：如何取消界面的一组请求？** 设置共同 Tag，界面关闭时 Cancel By Tag；不要用 Cancel All 影响其他功能。

**Q9：可以暂停后断点续传吗？** HTTP 请求对象只提供取消，没有暂停或续传接口。

**Q10：切换地图会自动终止吗？** 默认不会，GameInstance 持有请求。根据页面和业务生命周期主动取消。

**Q11：诊断是日志脱敏的完整替代吗？** 不是，导出脱敏只覆盖插件自己的诊断；应用和引擎日志需要自己管理。

**Q12：需要另两款插件或云订阅吗？** 不需要；后端服务可能有自己的账号、费用和协议。

## 13. 手动验证清单

| 场景 | 预期结果 |
|---|---|
| GET /health | 200、On Success、合法 JSON |
| POST /echo | 方法与中文 Body 正确返回 |
| GET /status/404 | On Failure、HttpStatus、404 |
| GET /flaky/manual?run=新值 | 两次重试后第三次成功 |
| GET /malformed 且 Expect Json=true | InvalidJson |
| GET /delay/5 后 Cancel | 一次取消终结，不进入成功分支 |
| 手动结构体 JSON 往返 | 两次转换 bool 为 true，值一致 |

本 Wiki 是使用说明；新增示例蓝图需按步骤自己创建。历史验收包含 UE 5.6.1 / Win64 编辑器及 Development 打包运行，Shipping 完成编译；没有将这次文档编写冒充为新一轮业务联调。
