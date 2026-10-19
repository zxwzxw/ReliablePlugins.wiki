# Reliable Download Manager Wiki: Overview and Blueprint Guide

Plugin 1.0.1 · Updated 2026-10-19

## 1. Overview and boundaries

Reliable Download Manager provides streamed HTTP(S) file downloads, task queues, pause/resume, durable checkpoints, range validation, SHA-256 checks, speed/ETA and a native UMG progress widget. Applications can use it to organize downloads of their own models, configuration and resource files.

The verified environment is **UE 5.6.1 / Windows 64-bit**. The descriptor targets UE 5.6 and retains its Beta flag. The “UE 5.6+” marketing badge does not establish testing of every later engine release. Rebuild and validate other versions. Runtime has no dependency on Python, an external download SDK or the other Reliable plugins.

It does not provide a server, Pak mounting, extraction, patch installation, rollback, executable replacement or signed update-manifest verification. Blueprint APIs and the progress widget are native C++ features. Example gameplay Blueprint assets and maps below must be created by you.

## 2. Installation and test preparation

1. Close the editor and install at `YourProject/Plugins/ReliableDownloadManager/`, with the descriptor and Source inside.
2. Enable the plugin and restart/build as needed. Precompiled modules must match the engine; source builds require its supported toolchain.
3. Create and place Actor Blueprint `BP_RDMExample`. Use the runtime Event Graph, not Construction Script.
4. Add an `RDMTask` object-reference variable named `DownloadTask`. Optionally retain RDMManager too. Tasks are UObjects, not Actors to spawn.
5. Optionally start the [bundled local service](../TestTools/README.en.md). Use `http://127.0.0.1:18082/slow`; its file is 2,097,160 bytes, and its expected digest is written to ENDPOINTS.txt.

Replace URLs with your own resources when not using the fixture. To demonstrate resume, choose a server with stable strong ETags and correct Range behavior. A web page may return HTML or lack compatible resume semantics.

## 3. First Blueprint: create, bind, start

### 3.1 Get the manager

Search for Get Game Instance Subsystem and select RDMManager using the current runtime context. Some menus show a specialized getter. Do not construct your own subsystem.

### 3.2 Configure the task

Drag from the manager to Create Download and connect Make RDMOptions. Split/expose additional fields as needed.

| Field | Example | Purpose |
|---|---|---|
| URL | http://127.0.0.1:18082/slow | Controlled local resource |
| RelativeDestination | manual/rdm-wiki.bin | Safe path below Files |
| ChunkBytes | 262144 | 256 KiB committed segments |
| BytesPerSecond | 65536 | 64 KiB/s for visible pause testing |
| ExpectedSHA256 | Copy ENDPOINTS.txt, or initially leave empty | Required match when configured |
| Resume / bResume | true | Validate/reuse checkpoints |
| Overwrite / bOverwrite | false | Protect existing final files |
| RequestTimeout | 120 s | Suitable for this example |

### 3.3 Save and bind

1. Connect BeginPlay to Create Download.
2. Validate the returned task and Error=None; save DownloadTask. Display Get Error Description on failure instead of calling Start. The shipped helper text is Chinese FText.
3. Bind Event to On Progress and create a matching Custom Event from its Event pin.
4. Also bind On State Changed and On Finished. All three carry **Task and Snapshot**.
5. Only after binding, call DownloadTask.Start and check bool. Acceptance means started/queued, not completed.

```text
BeginPlay → Get RDMManager → Create Download(Options)
  → validate → save DownloadTask
  → bind On State Changed / On Progress / On Finished
  → DownloadTask.Start

On Progress(Task, Snapshot) → update UI
On Finished(Task, Snapshot) → Switch Snapshot.State
  Completed → consume Task.Get Destination
  Failed    → show Snapshot.Error
  Cancelled → show cancellation
```

This is a wiring schematic, not importable Blueprint clipboard data. Successful creation does not prove that an existing target can be overwritten; filesystem failures can arrive after Start.

## 4. Use the native progress widget

1. After binding your task events, before Start, add Create Widget.
2. Select native `RDMProgressWidget` directly. Use the current Player Controller as Owning Player.
3. Retain the widget and Add to Viewport.
4. Call Bind Task on that widget with DownloadTask.
5. Start. The widget shows state, bytes, speed, progress, Pause / Resume and Cancel download buttons.
6. In PIE, Shift+F1 releases the captured mouse. Set input mode/cursor appropriately for a production interface.

You do not need to create a Widget Blueprint first. A custom subclass with a Designer root can prevent the native implementation from generating its built-in layout. Instantiate the native class for that layout, or build a custom event-driven UI as below.

The native cancel button uses default Cancel, which deletes partial data. Closing a widget alone is a UI action; your application decides whether to stop its task.

## 5. Build your own UMG interface

Create `WBP_RDMStatus` with a ProgressBar, TextBlocks and Pause/Resume/Cancel buttons. Keep a task reference. When rebinding, unbind the old task before binding the new one to avoid duplicate callbacks.

```text
Snapshot → Get Progress Fraction
  bTotalKnown=true  → Set Is Marquee(false) → Set Percent(Fraction)
  bTotalKnown=false → Set Is Marquee(true)

Break Snapshot → State / ReceivedBytes / TotalBytes / BytesPerSecond / SecondsRemaining
  → update labels
```

Fraction is 0–1, not 0–100. TotalBytes=-1 and SecondsRemaining=-1 indicate unknown values, not valid divisors or estimates. Divide bytes/second by 1024 for KiB/s. Refresh from On Finished as well because a small transfer may complete between progress events.

Pause calls Pause. Resume calls Start when Paused; there is no separate Resume method. Cancel chooses Delete Partial=true/false according to your interaction design.

Use the Snapshot carried by the event as authoritative for that notification. If a handler starts another operation, a fresh Get Snapshot can describe the new operation instead of the event being handled.

## 6. Pause, cancel, restart and remove

| Operation | Behavior |
|---|---|
| Pause | Stop transfer, keep committed segments, discard unfinished segment, enter Paused |
| Start | Start/resume; rejects duplicate active/queued, completed or released objects |
| Cancel(true) | Default cancellation, attempts partial cleanup; inspect CleanupError |
| Cancel(false) | Cancel while preserving checkpoints |
| Restart | Discard current resume progress and start from zero; pause active work first; original Overwrite still applies |
| Manager.Remove Task(Task, false) | Stop and permanently release task, preserving partial data by default |
| Manager.Pause All | Pause all eligible tasks in that manager |

Pause is not terminal and does not fire On Finished. Cancellation finishes as Cancelled. Cancelling a terminal task does not delete an already completed final file. A failed non-released object can Start again; completed work needs an appropriate Restart or a new task configuration.

### Reusing a destination

Any retained task with the same RelativeDestination blocks new creation with Busy, even if completed. Remove the old task first.

Removal does not delete the final file. If it exists and Overwrite=false, the new operation reports AlreadyExists. To replace it, remove the old object and create a new task with Overwrite=true, or use a new path. Changing an external Options variable does not reconfigure an already-created task.

## 7. Progress versus committed checkpoints

CommittedBytes is the validated prefix recorded in a checkpoint. ReceivedBytes additionally includes the unfinished segment. Only a complete verified segment becomes reusable progress. Falling back from ReceivedBytes to CommittedBytes after pause/retry can be expected.

With the example 256 KiB chunks and 64 KiB/s rate, wait until CommittedBytes≥262144, roughly four seconds or more, before pausing. Pausing immediately with zero committed bytes means the unfinished segment must be downloaded again.

Without a strong ETag, with unsupported HEAD, or with incompatible Range behavior, the plugin can fall back to full-response streaming. It still writes to disk, but interruption does not guarantee preservation of that incomplete response. An Accept-Ranges header alone is insufficient; status, Content-Range, length and strong validator must agree.

## 8. Restart recovery and rotating URLs

1. Use a new destination such as `manual/rdm-resume.bin` with Resume=true.
2. Wait for committed progress, Pause and stop PIE or close the application.
3. On the next run, recreate the task with the same destination, resource identity and expected digest, then Start.
4. Recovery verifies the checkpoint and prefix, probes the server and resumes when compatible. Observe Recovering/Probing and committed counts.
5. The old UObject is not restored automatically. Recreate application task options and supply current credentials.

With an empty ResourceKey, identity is bound to the exact URL. For rotating signed URLs, use a stable non-secret ResourceKey such as `model-hero-v3`, keeping the same resource version and expected digest. Do not place tokens in the key or reuse it to force unrelated files to share checkpoints.

Checkpoint metadata does not store original URL, ResourceKey or headers. Your application can persist an appropriate non-secret task description and trusted digest, then acquire fresh addresses/credentials at startup.

## 9. Options reference

| Option | Default | Rule / purpose |
|---|---:|---|
| URL | empty | Required HTTP(S) absolute URI; encode non-ASCII path/query |
| RelativeDestination | empty | Required safe ASCII relative path |
| ResourceKey / ExpectedSHA256 | empty | Stable identity / optional 64-hex expected digest |
| Headers | empty | App credentials; updates affect subsequent requests |
| Resume / Overwrite / RestartIfChanged | true / false / true | Resume, replace and bounded entity-change restart |
| Priority | 0 | Higher schedules first, without preemption |
| ChunkBytes | 2,097,152 | 2 MiB default; 64 KiB–16 MiB |
| MaxFileBytes | 21,474,836,480 | 20 GiB default; 1 TiB configuration ceiling, not a tested-payload claim |
| MaxRetries | 5 | Shared transient-failure budget per Start, not per segment |
| MaxEntityRestarts | 2 | From-zero entity/range recovery budget |
| InitialRetryDelay / MaxRetryDelay | 0.5 / 30 s | Backoff; numeric Retry-After can extend up to one hour |
| RequestTimeout | 120 s | Each HEAD/GET, including throttle waits |
| BytesPerSecond | 0 | 0 disables limiting; positive values limit task sink writes |

Validate Options checks configuration, not server compatibility or disk writability. Range, If-Range, Accept-Encoding, Host, Content-Length, Transfer-Encoding and other reserved headers are managed internally.

Avoid a rate/chunk combination that exceeds the request deadline. A 256 KiB segment at 64 KiB/s needs about four seconds before network/scheduling overhead. Segment validation/commit still involves disk and game-thread work; large chunks may hitch on slow storage. Choose settings for the real workload.

## 10. Queues, priorities and retained capacity

The manager defaults to three concurrent active tasks. Set Max Concurrent accepts 1–16 and returns whether the setting is valid. Set Priority affects future scheduling, not active-request preemption. Get Tasks returns retained tasks.

At most 256 tasks are retained, including finished/failed tasks not removed. Unbind unused UI and Remove tasks when their objects are no longer required. Tasks/processes targeting the same file can contend for a private filesystem lease and return Busy; do not bypass it to append concurrently.

## 11. Storage, hashes and HTTPS

Default output:

```text
Saved/ReliableDownloads/Files/<RelativeDestination>
```

Packaged Saved locations can differ from editor paths. Use manager Get Storage Root and task Get Destination for actual paths, and consume a new output only after Completed.

RelativeDestination currently accepts safe ASCII paths only, not absolute paths, traversal, Chinese filenames, Windows device names or short-name alias syntax. The root can contain non-ASCII characters. SetStorageRoot is **C++ only**, before any tasks exist; it is not a Blueprint configuration node.

Completion computes ActualSHA256. ExpectedSHA256 enables comparison with a trusted expected digest. Final replacement occurs only after required validation; failure preserves an existing target. A digest comparison alone does not authenticate a publisher or replace HTTPS.

HTTPS uses engine certificate verification. The app supplies credentials; Update Headers affects subsequent requests and does not implement token refresh. Redirects follow the engine backend, so use canonical final URLs and verify your service's authenticated redirect behavior.

## 12. One-shot Download File async node

```text
BeginPlay / Custom Event → Download File(Options)
  Then      → save Action
  Progress  → update Snapshot; Task is also provided
  Completed → consume Task.Get Destination / Snapshot.ActualSHA256
  Failed    → inspect Snapshot.Error / State
```

Then is immediate continuation, not completion. Action.Cancel has no preserve-partial parameter and uses default cancellation. Prefer the object workflow for early widget binding, explicit Pause/Start, cleanup choice and multi-task management.

A failed result can carry a null Task; validate it. This async implementation removes a created task on failure, so do not assume the returned failed object can Start again. Successful tasks remain retained; remove them when no longer needed to release destination/capacity occupancy.

## 13. States, snapshots and diagnostics

| State | Meaning |
|---|---|
| Created / Queued | Created / awaiting scheduling |
| Recovering / Probing | Checking saved prefix / probing remote resource |
| Downloading / RetryWait | Receiving / waiting for transient-failure retry |
| Paused | Committed progress preserved |
| Completed / Failed / Cancelled | Terminal success / failure / cancellation |

| Snapshot field | Meaning |
|---|---|
| State, Error | Current state and primary error |
| CleanupError | Separate partial-data cleanup failure |
| CommittedBytes, ReceivedBytes, TotalBytes | Committed/received/total; unknown total is -1 |
| BytesPerSecond, SecondsRemaining | Smoothed rate and ETA; unknown ETA is -1 |
| Retries, Requests, EntityRestarts | Retry budget use, cumulative HEAD/GET count, from-zero restarts |
| LastHttpStatus, ActualSHA256 | Last status and completed digest |
| TaskId | Current object ID, not cross-process resource identity |

Progress is approximately 10 Hz; short transfers may skip intermediate events. On Finished fires once for each started operation's terminal transition. Pause does not fire it; a subsequent Start can lead to another terminal operation.

Window → Reliable Download Manager Diagnostics provides editor inspection, Pause All and export to `Saved/ReliableDownloadManager/diagnostics.json`, separate from the download Files directory. Packaged games use Get Snapshot, Get Diagnostics Json and their own UI. Exports omit URLs, destination paths, credentials, ResourceKey and payloads; application logging is separate.

## 14. Troubleshooting

| Error / symptom | Check |
|---|---|
| InvalidOptions / InvalidPath | Config, safe relative names, limits and digest format |
| Busy | Retained same-target task or another filesystem lease holder |
| AlreadyExists | New path or a new Overwrite=true task |
| Network / Timeout / Http | Service, network, TLS, LastHttpStatus, rate/deadline combination |
| Protocol / RemoteChanged | Range/ETag/length/encoding compatibility or resource changes |
| Checkpoint / Integrity | Identity, digest and checkpoint content; explicit fresh download if needed |
| Disk | Space, permissions, locks and suitable same-filesystem storage |
| SizeLimit | MaxFileBytes versus actual size |
| Cancelled | An application cancellation, not a network failure |
| Progress falls slightly after pause | An unfinished segment was discarded; inspect committed bytes |
| No finish event after Pause | Expected; observe state or resume to a terminal outcome |

## 15. FAQ

**Can every URL resume?** No. Stable strong ETags and compatible ranges are required; a streamed full-response fallback may restart after interruption.

**Must recovery use the old TaskId?** No. It uses destination, resource identity, digest and valid stored checkpoints.

**Are tasks automatically recreated after restart?** No. Recreate options and provide current URL/credentials yourself.

**Why does Pause not finish the async operation?** Pause is nonterminal; observe Paused and Start to continue.

**Does cancellation preserve progress?** Not by default. Task.Cancel(false) does; the native button and async Action use default deletion.

**Why is a completed target still Busy?** The old task is retained. Remove it, then separately handle final-file overwrite policy.

**How do I display a percentage?** Get Progress Fraction plus bTotalKnown. Use indeterminate UI for unknown totals.

**Can filenames contain Chinese characters?** The root can; RelativeDestination currently requires safe ASCII.

**Can I mount a downloaded Pak through this plugin?** No. Pass a successful path to your own mounting/installation system.

**Can Blueprints change the root?** Only the C++ SetStorageRoot API exists, before task creation.

**Does a 20 GiB default mean 20 GiB was tested?** No. It is a configuration limit; the network acceptance fixture was approximately 2 MiB. Validate real large resources in your project.

**Is a hash computed when ExpectedSHA256 is empty?** Yes; it is returned as ActualSHA256 without expected-value comparison.

**Can a failed task Start again?** An unreleased object task can. The async failure path may already have removed its object, requiring new creation.

**Does changing my external Options variable update an existing task?** No. Use exposed runtime methods such as Update Headers and Set Priority, or recreate for other settings.

## 16. Local manual cases

| Case | Expected |
|---|---|
| /slow completion | Completed, 2,097,160 bytes, matching digest |
| Pause/Start after committed bytes | Reuse validated committed progress |
| Recreate across runs | Verify/reuse same identity, destination and digest |
| Cancel active download to a new target | Cancelled, no successfully published output |
| New target with 64 zero digest characters | Integrity failure |
| /no-head or /no-etag | Full-response completion; no general interrupted-resume guarantee |
| /bad-range | Reject invalid range, do not publish successful output |
| /missing | Failure with HTTP status available |

Use fresh names for cases or remove old tasks and handle overwrite explicitly. The guide is checked against current source; its examples are instructions, not bundled Blueprint assets or a new runtime acceptance report.
