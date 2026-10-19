# Reliable HTTP Wiki: Plugin Overview and Blueprint Guide

Plugin 1.0.1 · Updated 2026-10-19

## 1. Overview and supported scope

Reliable HTTP provides HTTP(S) client requests, bounded scheduling, finite retries, cancellation, JSON conversion, optional authentication refresh, file uploads and bounded buffered downloads for Unreal Engine Blueprints and C++. Typical uses include REST APIs, configuration retrieval and communication with your own application backend.

The verified environment is **UE 5.6.1 / Windows 64-bit**; the descriptor targets UE 5.6. The “UE 5.6+” marketing badge does not mean that every subsequent engine version has been compiled and tested. Rebuild and validate source for another engine version. The plugin works independently of the other Reliable plugins and has no runtime Python or mandatory cloud-service dependency.

It does not provide a backend, Steam/EOS sessions, Actor replication, RPCs, resumable downloads or streamed large-file downloading. Blueprint APIs are exposed through C++ reflection. Example assets named `BP_...`, `WBP_...` and `S_...` below must be created by you; they are not prebuilt gameplay assets in the package.

## 2. Installation and Blueprint preparation

1. Close the editor. Install the folder at `YourProject/Plugins/ReliableHttp/`, with `ReliableHttp.uplugin` and `Source` directly inside it.
2. Open the project, enable Reliable HTTP under Edit → Plugins and restart as requested. Avoid duplicate engine/project installations.
3. Precompiled binaries must match the engine build. If modules are incompatible, rebuild source with the toolchain required by that engine; renaming DLLs does not solve compatibility.
4. Create an Actor Blueprint named `BP_RHExample`, place it in a test level and open its **Event Graph**.
5. Search for `Send Reliable HTTP`. Node names remain English; Chinese hover help is available. Check plugin activation, successful compilation and the runtime graph context if a node is missing.
6. Call management APIs on the game thread. Start from BeginPlay or a Custom Event called by a button. Do not perform application networking in Construction Script or block the game thread waiting for completion.

Examples use the optional local service bundled with this Wiki. Follow [TestTools setup](../TestTools/README.en.md), or replace the example URLs with your own working endpoints.

## 3. First Blueprint: GET a JSON response

### 3.1 Make the options

Place `Send Reliable HTTP`. Drag from Options to create `Make Reliable Http Options`, or split the struct pin. Expose additional fields in the Make node as needed.

| Field | Example |
|---|---|
| URL | `http://127.0.0.1:18080/health` |
| Verb | `GET` |
| Expect Json / bExpectJson | true |
| Body, Binary Body, Upload File Path | all empty |
| Download File Path | empty for a normal response |
| Use Bearer Token / bUseBearerToken | false |

### 3.2 Connect the events

```text
Event BeginPlay → Send Reliable HTTP
                    Options ← Make Reliable Http Options
                    On Success → Break Reliable Http Result → Print String(Body)
                    On Failure → Break Reliable Http Result → display Error / StatusCode
                    On Retrying → display NextAttempt / DelaySeconds
```

This is a wiring schematic, not serialized Blueprint clipboard data.

1. Connect BeginPlay's execution output to the async node.
2. Break the Result struct and print Body and Status Code on On Success.
3. On On Failure, inspect Error, Status Code and, when appropriate, Error Message. `Get Error Description` returns an FText explanation; its shipped source text is Chinese.
4. Compile, save and play. The local endpoint returns 200 and JSON containing `"ok": true`.
5. The immediate **Then** output means activation has continued; it is not a completion or success event. Read final results from On Success / On Failure.

### 3.3 Keep and cancel the Action

Promote the Action output to an `ActiveHttpAction` variable and save it on the immediate Then branch. A cancel button can call `Is Valid(ActiveHttpAction) → Cancel`. Saving the reference only after success is too late to cancel an active operation.

For simultaneous requests, keep multiple references or use tags/request objects rather than overwriting one variable. Cancellation uses the failure path with Error=Cancelled; present it as an application decision rather than a server outage.

## 4. POST, query parameters and headers

### 4.1 Send JSON with POST

Use a Reliable Http Options variable:

| Field | Value |
|---|---|
| URL | `http://127.0.0.1:18080/echo` |
| Verb | `POST` |
| Body | `{"message":"hello","count":1}` |
| Headers | String→String Map: Content-Type → application/json |
| Expect Json | true, if the response is expected to be JSON |

Connect `Make Map` to Headers, using String keys and values. The echo response reports method=POST and returns the submitted body as a JSON string; escaped inner quotes are normal.

Body is UTF-8 text. Payload precedence is **UploadFilePath > BinaryBody > Body**. Clear stale file/binary values when switching to text. GET, HEAD and OPTIONS must leave all three payload fields empty. Expect Json validates the response, not the submitted body.

### 4.2 Build a query URL

```text
Make Map { q: "hello world", page: "1" }
  → Build URL(BaseURL = http://127.0.0.1:18080/echo)
  → Options.URL → Send Reliable HTTP
```

`Build URL` encodes query keys and values. Supply raw values to avoid double encoding. Do not include a fragment or URL-embedded credentials in the base address, and keep tokens out of query strings.

### 4.3 Read and write headers

Headers is a String map. Case variants of an existing key replace its previous value, so this map is not a mechanism for repeated wire headers. Host, Content-Length and Transfer-Encoding are owned by the backend. An application can supply a normal Authorization header, but must not also override Authorization when plugin-managed bearer authentication is enabled.

Use `Get Response Header` for the last matching value, and `Get Response Header Values` for repeated values such as Set-Cookie. Result.Headers uses lowercase names and stores the last value; RawHeaders retains the backend list. There is no independent persistent cookie manager.

## 5. JSON and user-defined Blueprint structs

1. Create a Structure asset `S_RHDemo` containing Message (String) and Count (Integer).
2. Make a value of that type in your Actor.
3. Connect the actual struct to `Struct To Json` to establish the wildcard pin type. Save Json and check the returned bool.
4. Add `Json To Struct` with the generated Json string. Connect its Struct output to the **Value input of a Set node** for a variable of the same struct type, establishing the wildcard type.
5. Branch on the returned bool and execute that Set only on true, then break/consume the variable. On false, inspect Error and preserve the old application value.
6. For external API responses, agree on field names, nesting and types with the backend. Inspect the converter's actual exported names first. The wildcard declarations are not fixed-integer conversions.

Expect Json only checks JSON validity; it does not fill your struct. `Is Valid Json` can validate arbitrary text separately. Usually disable Expect Json for HEAD, 204 and empty-body endpoints. An otherwise successful HTTP status can still end in On Failure because required JSON processing failed.

## 6. Request objects and shared management

Use the object API when you need an explicit request reference, state queries or grouped cancellation:

```text
Get Game Instance Subsystem(Class = ReliableHttpSubsystem)
  → Can Accept Requests → Branch
  → Send(Options) → Is Valid(Returned Request) → save ActiveRequest
  → Bind Event to On Completed
  → Bind Event to On Progress
  → Bind Event to On Retry
```

Search for Get Game Instance Subsystem in the runtime graph and select ReliableHttpSubsystem. Some editor menus expose a specialized getter. Use the current GameInstance rather than constructing a subsystem yourself.

Send schedules execution for a later tick. Bind immediately after it returns, without a Delay. On Completed handles success, failure and cancellation, so check Result.Success/Error. Can Accept Requests is only a point-in-time check; still validate Send's returned object because admission can fail or the subsystem can be closing.

Request methods include Cancel, Get State, Is Finished, Get Result and Get Request Id. Subsystem methods include Cancel By Tag, Cancel All, Get Pending Count and Set Max Concurrent Requests. For example, set Options.Tag=`InventoryUI`, then cancel that tag when the inventory closes.

GameInstance owns requests, so they can survive level travel. Destroying an Actor does not express your business cancellation policy. Explicitly decide whether its requests should continue, and route results to an object/UI that still exists.

## 7. Defaults, scheduling and retries

| Setting | Default | Meaning |
|---|---:|---|
| AttemptTimeoutSeconds | 20 s | Per-attempt timeout |
| TotalTimeoutSeconds | 90 s | Queue, retry waits and auth refresh included |
| MaxResponseBytes | 67,108,864 | 64 MiB default; 512 MiB maximum |
| Retry.MaxAttempts | 3 | Includes the initial attempt; range 1–10 |
| Retry.BaseDelaySeconds | 0.5 s | Initial backoff |
| Retry.MaxDelaySeconds | 30 s | Maximum retry delay |
| Retry.bJitter | true | Randomized retry timing |
| Retry.bRespectRetryAfter | true | Delta seconds and HTTP dates |
| Retry.bAllowNonIdempotentRetries | false | Explicit POST/PATCH replay permission |
| bExpectJson / bUseBearerToken | false / false | Enable for applicable endpoints |

Project Settings → Plugins → Reliable HTTP defaults to 6 concurrent requests, capacity 256 unfinished requests and history 100. Unfinished includes queued, running, backoff and auth-waiting requests; these settings are not requests-per-frame limits.

Ordinary retries cover connection failure, attempt timeout and HTTP 408/429/500/502/503/504. GET/HEAD/PUT/DELETE/OPTIONS are eligible by default. POST/PATCH require explicit opt-in and a backend that safely handles replay. IdempotencyKey adds a header; only the server can enforce idempotency.

Try GET `http://127.0.0.1:18080/flaky/manual?run=wiki001` with MaxAttempts=3. The fixture returns 503 twice, then succeeds; On Retrying fires twice. Change run or restart the service before repeating. A Retry-After exceeding the configured maximum terminates instead of retrying early; the overall deadline may also prevent another attempt.

## 8. Bearer authentication and shared refresh

Use a direct Authorization header for simple application-managed credentials. Use this separate managed workflow when you need automatic refresh:

1. Get ReliableHttpSubsystem.
2. Make Reliable Http Auth Config with ResourceOrigin=`scheme://host[:port]`, without a path or trailing slash. Set RefreshURL, AccessToken, RefreshToken and optional ClientId.
3. Call Configure Authentication and check bool. Reconfiguration ends old auth-dependent requests, so do not configure again for every request.
4. Enable Use Bearer Token on the business request. Its URL must match the exact configured origin; do not also add Authorization manually.
5. A replay-eligible 401 response can join a shared refresh. The refresh endpoint receives form-urlencoded POST fields grant_type=refresh_token, refresh_token and optional client_id.
6. Its JSON must contain a nonempty access_token and can rotate refresh_token. Each business request permits one auth replay separately from ordinary retries. POST/PATCH still require explicit replay permission.
7. Clear Authentication on logout; it terminates requests depending on the old identity. Tokens are kept in runtime memory, not automatically persisted to plugin config.

For the optional local fixture: ResourceOrigin=`http://127.0.0.1:18080`, RefreshURL=`http://127.0.0.1:18080/token`, AccessToken=`expired-wiki001`, RefreshToken=`wiki001`, and business GET=`http://127.0.0.1:18080/protected?run=wiki001`. These are local test values; use your own HTTPS service and credentials in production.

Browser login, client-secret exchange and provider SDKs are not included. Refresh itself is not automatically retried, avoiding blind reuse of a potentially rotated refresh token.

## 9. File transfer recipes

### 9.1 Raw file upload

Set UploadFilePath to an existing file and use the backend's POST/PUT method and content type. Keep the source unchanged until completion. This is a raw streamed upload, not multipart.

### 9.2 Multipart form upload

1. Store Options in a writable variable; set URL and POST.
2. Call Load Multipart File with Path, FieldName and ContentType. Check bool/Error before using the returned file struct.
3. Put files in an array and text fields in a String map.
4. Call Set Multipart Body on the Options variable; send that same modified variable only on success.
5. Do not overwrite its generated Content-Type/boundary afterward.

The entire buffered multipart body, including framing, is capped at 64 MiB. This is not a separate 64 MiB allowance per file.

### 9.3 Save a response to disk

Use GET with a writable complete DownloadFilePath, for example the engine's Get Project Saved Directory / Project Saved Dir combined with `RHDownloads/sample.bin`. Usually disable Expect Json. Optionally set a trusted 64-hex-character ExpectedSHA256.

On Success, use SavedFilePath and SHA256; do not expect Body/Bytes to keep a second file payload. An integrity mismatch leaves an existing destination untouched. Reception is a bounded complete buffer followed by verification and replacement, with possible additional memory and game-thread costs. There is no Pause, Range resume or OS background-transfer service.

## 10. Results, progress and diagnostics

| Result field | Meaning |
|---|---|
| bSuccess / Error | Includes required JSON, integrity and file-processing success |
| StatusCode | Last HTTP status; may be 0 before any valid response |
| Body / Bytes | Ordinary text/raw response; error responses can contain backend details |
| Attempts / ElapsedSeconds | Attempts and elapsed time |
| SavedFilePath / SHA256 | Successful file output information |
| RequestId | Correlation with redacted diagnostics |

Progress contains Attempt, BytesSent and BytesReceived. It does not promise a total or reliable percentage, and per-attempt counts can restart on retry.

Get Diagnostics, Export Diagnostics(FilePath) and Clear Diagnostics manage bounded history. **There is no HTTP editor diagnostics panel.** Exports omit URLs, tags, headers, tokens and bodies; this does not redact your own prints or engine logs.

## 11. Troubleshooting

| Symptom / error | Check |
|---|---|
| Missing node | Activation, build, Event Graph context and English search name |
| InvalidRequest | URL/method, reserved headers, payload rules, limits and admission capacity |
| Network / Timeout | Service, DNS, certificates, proxy and both deadlines |
| HttpStatus | StatusCode and backend route/auth/service state |
| InvalidJson | Actual content; disable expectation for HEAD/204/empty responses |
| ResponseTooLarge | Reduce response or choose a justified limit |
| Authentication | Exact origin, token, refresh shape and replay permission |
| FileIO / Integrity | Path, space, permissions, locks and trusted digest |
| Unsupported | Engine backend did not accept the required bounded receive archive |
| Cancelled | Handle as an application/user cancellation |

If a system proxy interferes with local tests, launch the editor with `-HttpNoProxy=127.0.0.1,localhost`. Do not disable certificate verification to solve HTTPS errors.

## 12. FAQ

**Can a Blueprint-only project use it?** Yes. Source builds still require the engine's C++ toolchain; precompiled binaries must match.

**Does Then indicate success?** No. Wait for On Success / On Failure.

**Why can HTTP 200 fail?** Required JSON, size, integrity or file processing can fail after transport succeeds.

**Can GET carry Body?** This implementation rejects GET/HEAD/OPTIONS bodies and file payloads; use a query or another backend-supported method.

**Are POST retries automatic?** Not by default. Enable replay only when the server can safely handle it; an idempotency header alone is insufficient.

**Why are there two retry events but three attempts?** MaxAttempts includes the initial request.

**Does Expect Json create my structure?** No. Explicitly call Json To Struct and handle conversion errors.

**How do I cancel a page's requests?** Give them a common Tag and cancel that tag, instead of cancelling unrelated work.

**Can I pause and resume downloads?** No. HTTP request objects expose cancellation, not resumable downloading.

**Does level travel stop requests?** Normally no; GameInstance ownership preserves them until completion, cancellation or shutdown.

**Are all logs automatically redacted?** No. Only plugin diagnostic exports follow that omission policy.

**Are other Reliable plugins or a cloud subscription required?** No. Your chosen backend can have separate requirements and fees.

## 13. Manual checks

| Case | Expected |
|---|---|
| GET /health | 200 and successful JSON result |
| POST /echo | Correct method and text body |
| GET /status/404 | HttpStatus failure, code 404 |
| /flaky/manual with a new run | Two retries, third attempt succeeds |
| /malformed with Expect Json=true | InvalidJson |
| /delay/5 followed by Cancel | One cancelled terminal result |
| Struct → JSON → same struct | Both bool returns true and values preserved |

This is documentation, not a claim that new Blueprint assets were generated. Previous acceptance covered UE 5.6.1 / Win64 editor and Development packaged execution, with Shipping compilation; writing this Wiki is not a new application-backend acceptance run.
