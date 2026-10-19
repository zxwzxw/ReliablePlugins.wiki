# Reliable Download Manager Wiki：插件介绍与蓝图使用指南

插件 1.0.1 · 更新：2026-10-19

## 1. 插件介绍与边界

Reliable Download Manager 提供 HTTP(S) 文件流式下载、任务队列、暂停/恢复、持久化断点、范围响应验证、SHA-256 校验、速度与预计时间，以及原生 UMG 进度控件。适合项目自行组织模型、配置和资源文件的下载流程。


这是文件传输和校验工具，不包含下载服务器、Pak 挂载、解压、热更新安装、回滚、可执行程序替换或签名更新清单验证。蓝图 API 与原生控件来自 C++；没有预制玩法蓝图资产或演示地图。本文示例资产需自己创建。

## 2. 安装、测试资源与准备

1. 关闭编辑器，把插件放入 `YourProject/Plugins/ReliableDownloadManager/`，确认 `.uplugin` 和 Source 在该目录。
2. 启用 Reliable Download Manager 并重启/构建。预编译模块需匹配引擎，源码构建需引擎要求的 C++ 工具链。
3. 创建 Actor 蓝图 `BP_RDMExample` 并放入测试关卡。所有管理调用放在运行时 Event Graph；不要从 Construction Script 启动下载。
4. 创建 `RDMTask` 对象引用变量 `DownloadTask`，需要时再保存 `RDMManager` 引用。任务是 UObject，不使用 Spawn Actor 创建。
5. 启动随文档附带的可选 [本地测试服务](../TestTools/README.zh-CN.md)。示例 URL 为 `http://127.0.0.1:18082/slow`；文件共 2,097,160 字节，预期摘要见该服务生成的 ENDPOINTS.txt。

不使用本地工具时，替换为自己的可访问文件地址。演示暂停/续传最好使用支持稳定强 ETag 与 Range 的服务；普通网页 URL 可能返回 HTML 或不具备续传语义。

## 3. 第一个蓝图：创建任务、绑定事件、启动

### 3.1 获取管理器

搜索 `Get Game Instance Subsystem`，Class 选 `RDMManager`，使用当前正在运行的 GameInstance。菜单也可能提供对应类型的专用获取节点。不要自己 Construct 一个管理器。

### 3.2 设置 Options

从管理器引用拖线添加 `Create Download`。Options 使用 `Make RDMOptions`；通过拆分引脚或 Make 节点详情显示需要的字段。

| 字段 | 本例设置 | 原因 |
|---|---|---|
| URL | http://127.0.0.1:18082/slow | 本地可控下载 |
| RelativeDestination | manual/rdm-wiki.bin | Files 下的安全相对路径 |
| ChunkBytes | 262144 | 256 KiB，较快形成完整断点段 |
| BytesPerSecond | 65536 | 64 KiB/s，方便点击暂停 |
| ExpectedSHA256 | 从 ENDPOINTS.txt 复制，或首次先留空 | 配置时最终必须匹配 |
| Resume / bResume | true | 读取并验证可用断点 |
| Overwrite / bOverwrite | false | 保护已有完整文件 |
| RequestTimeout | 120 秒 | 本例分段与限速适用 |

### 3.3 保存任务与绑定事件

1. BeginPlay 连接 Create Download。
2. 检查返回对象有效且 Error=None，保存为 DownloadTask；失败时用 `Get Error Description` 显示 Error，不继续调用 Start。
3. 从 DownloadTask 拖出 `Bind Event to On Progress`，从红色 Event 引脚创建匹配 Custom Event。
4. 同样绑定 On State Changed、On Finished。三个事件均有 **Task、Snapshot** 参数。
5. 所有事件绑定后调用 DownloadTask 的 `Start`，检查 bool。true 表示开始/排队被接受，不等于文件已完成。

```text
BeginPlay → Get RDMManager → Create Download(Options)
  → 检查返回对象 → 保存 DownloadTask
  → Bind On State Changed → Bind On Progress → Bind On Finished
  → DownloadTask.Start

On Progress(Task, Snapshot) → 更新进度界面
On Finished(Task, Snapshot) → Switch Snapshot.State
  Completed → 使用 Task.Get Destination
  Failed    → 显示 Snapshot.Error
  Cancelled → 显示已取消
```

这是连线示意，不是可粘贴导入的蓝图。Create Download 成功仅表示对象已创建；已有目标等文件系统错误可能在 Start 后通过事件报告。

## 4. 使用内置下载进度控件

1. 在绑定任务事件之后、Start 之前添加 `Create Widget`。
2. Class 直接选择插件原生 `RDMProgressWidget`，Owning Player 使用当前 Player Controller。
3. 保存返回控件为 `ProgressWidget`，调用 `Add to Viewport`。
4. 对 ProgressWidget 调用 `Bind Task`，传入 DownloadTask。
5. 再 Start，运行后看到状态、字节、速度、进度条以及 `Pause / Resume`、`Cancel download` 按钮。
6. 游戏捕获鼠标时按 Shift+F1 释放鼠标；正式界面按项目需求设置输入模式和光标。

无需先创建一个 Widget Blueprint。若自行创建 RDMProgressWidget 子类并在 Designer 中放入根控件，原生实现可能不会再自动生成内置布局；要原样使用内置界面，直接实例化原生类。自定义界面请按下一章绑定事件。

内置取消按钮调用默认 Cancel，即删除部分断点；它不是“保留断点的暂停”。控件关闭只表示界面结束，是否同时暂停/取消任务由业务决定。

## 5. 自建 UMG 进度界面

创建 `WBP_RDMStatus`，放入 ProgressBar、TextBlock，以及 Pause/Resume/Cancel 按钮。给它一个 RDMTask 引用变量，绑定任务时先解除旧任务事件，再保存新任务并绑定，避免多次 Construct/绑定导致重复通知。

在 On Progress / On State Changed 中：

```text
Snapshot → Get Progress Fraction
  bTotalKnown=true  → ProgressBar.Set Is Marquee(false) → Set Percent(Fraction)
  bTotalKnown=false → ProgressBar.Set Is Marquee(true)

Break Snapshot → State / ReceivedBytes / TotalBytes / BytesPerSecond / SecondsRemaining
  → 更新文本
```

Fraction 是 0–1，不是 0–100。TotalBytes=-1 表示未知，SecondsRemaining=-1 表示无法估算，不要直接除以它们。BytesPerSecond/1024 可显示 KiB/s。完成状态应在 On Finished 再刷新一次，小文件可能没有明显的中间进度事件。

按钮接法：

- Pause：任务有效 → Pause。
- Resume：状态 Paused → Start；不要寻找不存在的 Resume 函数。
- Cancel：Cancel(Delete Partial=true 或 false)，由你的交互设计决定。

事件中的 Snapshot 是该次通知的快照，应优先使用它；不要在某个事件里重新启动任务后，再用 Get Snapshot 假设那仍是上一轮完成结果。

## 6. 暂停、取消、重下和任务释放

| 操作 | 行为 |
|---|---|
| Pause | 停当前传输，保留已提交分段，丢弃未完成分段，进入 Paused |
| Start | 启动/恢复；运行、已排队、已完成或已释放对象会拒绝重复启动 |
| Cancel(true) | 默认取消并尝试删除部分数据，查看 CleanupError |
| Cancel(false) | 取消但保留断点，便于后续恢复 |
| Restart | 放弃当前断点从零开始；活动任务先 Pause，仍受原有 Overwrite 控制 |
| Manager.Remove Task(Task, false) | 移除对象并停止操作，默认保留断点；对象之后不可再次 Start |
| Manager.Pause All | 暂停本管理器所有可暂停任务 |

Pause 不触发 On Finished；取消会以 Cancelled 终结，不能当成功使用文件。对已经终结的任务调用 Cancel 不会删除已完成目标。重试失败的非释放任务可显式 Start；已完成任务想重下，用适当的 Restart 或重建配置。

### 同一路径重复下载

管理器中的任何旧任务只要仍占用同一 RelativeDestination，新建同目标任务会 Busy，即使旧任务已经完成。先 `Remove Task`，然后再新建。

移除旧任务不等于删除最终文件。最终文件存在且 Overwrite=false，会在传输流程中报 AlreadyExists；想覆盖时，移除旧任务后创建 **Overwrite=true** 的新任务，或明确选择新目标路径。不能通过改一个外部 Options 变量来改变已创建任务的配置。

## 7. 理解进度与有效断点

CommittedBytes 是已提交并写入检查点的前缀；ReceivedBytes 还包括当前未提交分段。只有完整分段验证并提交后，才形成可复用进度。Pause 或重试后 ReceivedBytes 退回 CommittedBytes 可能完全正常。

本例每段 256 KiB、64 KiB/s，等 CommittedBytes≥262144（约 4 秒以上）后再暂停，容易观察续传。如果刚开始立即暂停，CommittedBytes 仍为 0，重新下载当前段是预期行为。

没有强 ETag、HEAD 不可用或 Range 行为不兼容时，会走完整响应回退。它仍流式写磁盘，但中断后不保证保留未完成完整响应。单靠“服务器写了 Accept-Ranges”也不足以证明可以续传；实际状态码、Content-Range、长度和强 ETag 必须正确。

## 8. 跨次运行恢复与签名 URL

1. 使用新目标 `manual/rdm-resume.bin`，其余保持上述演示值，Resume=true。
2. 下载到 CommittedBytes>0，Pause 后停止 PIE 或关闭应用。
3. 下次启动仍执行 Create Download，提供相同 RelativeDestination、资源身份和 ExpectedSHA256，再 Start。
4. 插件验证断点和保存前缀，探测远端后继续；可以观察 Recovering/Probing 状态与 CommittedBytes。
5. 不要期望旧 UObject 自动恢复，应用必须重建任务配置；鉴权头也需重新提供。

ResourceKey 为空时，断点身份基于精确 URL。签名 URL 轮换时，可使用稳定的非敏感 ResourceKey（如 `model-hero-v3`），确保它仍代表同一个资源版本及预期摘要。不能把 Token 当 ResourceKey，也不能为无关资源复用相同 Key 来强行拼接断点。

磁盘检查点不保存原始 URL、ResourceKey 或请求头；应用可保存自己的非敏感任务描述与可信摘要，再在启动时重新获取当前地址和凭据。

## 9. 配置参数参考

| 参数 | 默认值 | 规则 / 用途 |
|---|---:|---|
| URL | 空 | 必填 HTTP(S) 绝对地址；非 ASCII 路径/查询编码 |
| RelativeDestination | 空 | 必填安全 ASCII 相对路径，例如 models/hero.bin |
| ResourceKey / ExpectedSHA256 | 空 | 稳定资源身份 / 可选 64 位十六进制摘要 |
| Headers | 空 Map | 应用鉴权头；更新只影响后续请求 |
| Resume / Overwrite / RestartIfChanged | true / false / true | 恢复、覆盖、远端变化时有限重启 |
| Priority | 0 | 更大数值优先，不抢占正在下载的任务 |
| ChunkBytes | 2,097,152 | 默认 2 MiB，可配置 64 KiB–16 MiB |
| MaxFileBytes | 21,474,836,480 | 默认 20 GiB，配置上限 1 TiB；不是验收过此体积的承诺 |
| MaxRetries | 5 | 一次 Start 的总暂时故障重试预算，所有段共享 |
| MaxEntityRestarts | 2 | 远端变化/范围失效后的从零重启预算 |
| InitialRetryDelay / MaxRetryDelay | 0.5 / 30 秒 | 指数退避；数字 Retry-After 可延长，最多一小时 |
| RequestTimeout | 120 秒 | 每次 HEAD/GET 超时，包括限速等待 |
| BytesPerSecond | 0 | 0 不限速；正数为该任务写入限速 |

`Validate Options` 只检查配置合法性，不能保证磁盘可写或服务端兼容。不要设置保留头 Range、If-Range、Accept-Encoding、Host、Content-Length、Transfer-Encoding 等；由插件和引擎管理。

限速过低但 ChunkBytes 过大时，请求可能在收完一段前超时。例如 256 KiB 段、64 KiB/s 约需 4 秒；留出网络和调度余量。分段提交/哈希仍涉及磁盘与游戏线程工作，大段可能在慢盘上造成卡顿，需按项目负载选择。

## 10. 队列、并发和容量

管理器默认并发 3 个，`Set Max Concurrent` 可设 1–16，并返回 bool 表示设置是否有效。`Set Priority` 影响后续调度，不抢占在途下载。`Get Tasks` 查询当前保留任务。

最多保留 256 个任务，已完成/失败但未 Remove 的任务也占用保留容量。长期运行时在业务不再需要对象后解除 UI 绑定并 Remove。不同任务/进程写同一目标可能因文件租约 Busy，不能强行绕过锁去追加。

## 11. 文件位置、校验与 HTTPS

默认根目录为项目 Saved 下的 `ReliableDownloads`，最终文件在：

```text
Saved/ReliableDownloads/Files/<RelativeDestination>
```

打包应用的 Saved 实际位置可能不同于编辑器，使用管理器 `Get Storage Root` 和任务 `Get Destination` 获取真实位置。仅 Completed 后才把最终路径当作本次成功文件使用。

RelativeDestination 目前只接受安全 ASCII 路径；不能填绝对路径、`..`、中文文件名、Windows 设备名或短文件名别名。存储根目录可以含中文。自定义根目录的 SetStorageRoot 是 **C++ 接口**，必须在创建任何任务之前调用，不是蓝图配置节点。

完整下载计算 ActualSHA256；配置了 ExpectedSHA256 才会与期望值比较。期望摘要应来自可信清单。校验成功后才替换最终文件，失败保护旧目标；SHA-256 不自动验证发布者身份，也不能代替 HTTPS。

HTTPS 使用引擎正常证书验证。鉴权头由应用提供，可通过 Update Headers 更新后续请求；插件没有自动刷新 Token 的后端流程。重定向遵循引擎后端，鉴权下载建议使用最终规范地址并验证自己服务的重定向行为。

## 12. 一站式 Download File 异步节点

只需要一次性进度和完成结果时，可使用 `Download File`：

```text
BeginPlay / Custom Event → Download File(Options)
  Then      → 保存 Action
  Progress  → 更新 Snapshot；输出中同时提供 Task
  Completed → 使用 Task.Get Destination / Snapshot.ActualSHA256
  Failed    → 显示 Snapshot.Error / State
```

普通 Then 不是完成事件。Action.Cancel 没有“保留断点”参数，当前实现按默认取消处理。需要提前绑定原生控件、明确 Pause/Start、控制 DeletePartial 或管理多任务时，优先使用 Create Download 对象方式。

异步失败分支可能得到空 Task；始终 Is Valid。该异步实现失败时会从管理器移除已创建任务，不能直接把失败输出 Task 当作可 Start 的恢复对象。成功任务仍由管理器保留；处理完结果后按业务需要 Remove，避免重复目标占用。

## 13. 状态、快照与诊断

| 状态 | 含义 |
|---|---|
| Created / Queued | 已创建 / 等待调度 |
| Recovering / Probing | 校验本地前缀 / 探测远端 |
| Downloading / RetryWait | 接收数据 / 等待暂时故障重试 |
| Paused | 暂停并保留已提交断点 |
| Completed / Failed / Cancelled | 成功 / 失败 / 取消终结 |

| Snapshot 字段 | 用途 |
|---|---|
| State、Error | 状态与主错误 |
| CleanupError | 清理断点错误，独立于主错误 |
| CommittedBytes、ReceivedBytes、TotalBytes | 已提交、已接收、总量（未知为 -1） |
| BytesPerSecond、SecondsRemaining | 平滑速率、ETA（未知为 -1） |
| Retries、Requests、EntityRestarts | 普通重试、HEAD/GET 累计请求、实体重启 |
| LastHttpStatus、ActualSHA256 | 最近状态码、完成摘要 |
| TaskId | 当前对象 ID，不是跨进程资源标识 |

进度通常约 10 Hz，短传输可能跳过中间通知。On Finished 每个已启动操作的终结触发一次；Pause 不触发，而重新 Start 的新操作可再次终结。

“窗口 → **Reliable Download Manager Diagnostics**”查看编辑器任务、Pause All 和导出。诊断文件为 `Saved/ReliableDownloadManager/diagnostics.json`，不是下载文件的 Files 目录。打包游戏使用 Get Snapshot、Get Diagnostics Json 与自己的 UI。导出不包含 URL、目的路径、凭据、ResourceKey 或文件正文；应用日志仍需自己管理。

## 14. 故障排查

| Error / 现象 | 处理方向 |
|---|---|
| InvalidOptions / InvalidPath | Validate Options，安全相对路径、限制和摘要格式 |
| Busy | 旧同目标任务未 Remove，或目标租约被其他操作持有 |
| AlreadyExists | 已有最终文件，选择新路径或重建 Overwrite=true 任务 |
| Network / Timeout / Http | 服务、网络、证书、LastHttpStatus、限速与超时 |
| Protocol / RemoteChanged | 服务 Range/ETag/长度/编码不兼容或资源变化 |
| Checkpoint / Integrity | 身份、摘要、断点数据；必要时显式重新下载 |
| Disk | 空间、权限、文件占用、可写同文件系统存储 |
| SizeLimit | 文件超出 MaxFileBytes，按真实资源设置 |
| Cancelled | 主动取消，区别于网络失败 |
| 暂停后进度回退一点 | 未提交分段丢弃，检查 CommittedBytes |
| Pause 无完成回调 | 正常，等待 Start/终结或观察状态事件 |

## 15. 常见问题

**Q1：所有下载地址都能续传吗？** 不能。需要稳定强 ETag 和兼容 Range；不满足时可以完整流式下载，中断后可能重下。

**Q2：恢复一定要原来的 TaskId 吗？** 不需要。TaskId 是对象身份，恢复依赖目标、资源身份、摘要与有效检查点。

**Q3：程序重启是否自动加载下载列表？** 不会。应用启动后重建需要的任务，并提供当前 URL/请求头。

**Q4：为什么暂停后没有 On Finished？** 暂停不是终结，观察 State=Paused；Start 继续。

**Q5：取消会保留断点吗？** 默认不保留。任务 Cancel(false) 保留；原生控件按钮与异步 Action.Cancel 使用默认删除行为。

**Q6：为什么任务已完成，新建同文件仍 Busy？** 旧对象还在管理器里；先 Remove Task，再处理已有最终文件的覆盖规则。

**Q7：如何显示进度百分比？** 使用 Get Progress Fraction，同时检查 bTotalKnown；未知总量显示不确定进度。

**Q8：可以使用中文目录和文件名吗？** 根目录可以含中文，RelativeDestination 目前只接受安全 ASCII。

**Q9：下载完成就能直接 Mount Pak 吗？** 插件不提供挂载/解压/更新安装；完成后可把路径交给项目自己的相应系统。

**Q10：能从蓝图修改存储根目录吗？** 当前只有 C++ SetStorageRoot，且必须在任务创建前调用。

**Q11：最大 20 GiB 是否表示已实测 20 GiB？** 不是。它是默认配置上限，历史网络验收夹具约 2 MiB；正式大文件需要项目级验证。

**Q12：ExpectedSHA256 为空是否还计算摘要？** 完成后仍计算 ActualSHA256，只是不与预期值比较。

**Q13：失败后能否再次 Start？** 对未释放的对象任务可以；异步失败输出的任务可能已被移除，应重新创建。

**Q14：调整外部 Options 变量会改变现有任务吗？** 不会，创建时配置已保存；公开支持的运行时调整使用 Update Headers、Set Priority 等接口，其他配置重建任务。

## 16. 本地手动测试

| 测试 | 操作与预期 |
|---|---|
| 普通完成 | /slow，等待 Completed，2,097,160 字节，摘要匹配 |
| 暂停/继续 | CommittedBytes>0 后 Pause，再 Start，复用已提交进度 |
| 跨次运行 | 相同 URL/身份/目标/摘要重建，校验有效前缀 |
| 取消 | 新目标下载中 Cancel，Cancelled，不发布成功文件 |
| 摘要失败 | 新目标、ExpectedSHA256=64 个 0，最终 Integrity |
| 完整回退 | /no-head 或 /no-etag，能完整下载但不保证中断续传 |
| 非法分段 | /bad-range，应拒绝错误分段且不发布成功文件 |
| 404 | /missing，失败并可读取 LastHttpStatus |

每项使用新目标名，或先释放旧任务并明确处理覆盖，避免 Busy/AlreadyExists 混淆结果。本指南核对当前源码；蓝图示例需手工创建，不是新一轮运行验收报告。
