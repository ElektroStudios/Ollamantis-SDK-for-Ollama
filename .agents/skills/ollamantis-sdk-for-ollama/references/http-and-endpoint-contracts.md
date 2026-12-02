# HTTP and endpoint contracts

- `Core/Client/OllamaClient.vb` exposes mutable Host and HttpClient, read-only Management and Generation providers, default host `http://localhost:11434/`, default timeout 30 minutes. Host replaced EndpointBase in v1.0.1. Preserve existing public names and overloads, and inspect callers before changing ownership or behavior.
- `EndpointsProviderBase` connects providers to the client. `OllamaClientHelper` owns serialization, HTTP transport, response hydration and stream processing; do not duplicate this logic in endpoint wrappers.
- Build request URLs with Host.TrimEnd("/"c) followed by `/api/{endpointAction}`. Preserve HTTP verbs and JSON body contracts. Test trailing slash/no trailing slash, request media type, and exact path. Validate request and streaming callback before network I/O; no request mutation before failing those checks.

| Provider | Operation | HTTP endpoint |
|---|---|---|
| Management | GetOllamaVersion | GET /api/version |
| Management | ListLocalModels | GET /api/tags |
| Management | ListRunningModels | GET /api/ps |
| Management | ShowModel | POST /api/show |
| Management | CopyModel | POST /api/copy |
| Management | DeleteModel | DELETE /api/delete (JSON body) |
| Management | PullModel / StreamPullModelAsync | POST /api/pull |
| Management | PushModel / StreamPushModelAsync | POST /api/push |
| Generation | GenerateEmbeddings | POST /api/embed |
| Generation | GenerateCompletion / StreamCompletionAsync | POST /api/generate |
| Generation | GenerateChatCompletion / StreamChatCompletionAsync | POST /api/chat |

- Sync wrappers must delegate to the corresponding async methods with the same semantics, without recursive overload calls or captured synchronization context deadlocks. Preserve explicit cancellation token overloads and ConfigureAwait(False) on library awaits.
- Generation nonstream methods explicitly set request.Stream=False; streaming sets True, intentionally mutating direct caller requests. ChatSession instead constructs an outbound request. Model transfers also set the mode explicitly. Do not make undocumented changes to those caller-visible semantics.
- Nonstream response handling deserializes object JSON, or uses a nonpublic default constructor for empty/nonobject/malformed bodies. ResponseBase.HydrateMetadata records IsSuccessful, StatusCode, ReasonPhrase and ErrorMessage; embedded `error` forces failure even for HTTP 200. Preserve the HTTP status rather than inventing a status for an API-level error. Ordinary non-success responses are returned as typed results, not automatically thrown via EnsureSuccessStatusCode; transport/cancellation/serialization exceptions have distinct behavior.
- Keep using/disposal scopes for requests, content, responses and streams. HttpClient is intended to be reused. Current setter does not dispose the previous client and Dispose disposes the current one (including injected clients); tests explicitly dispose the default before replacing it. Treat ownership as a public compatibility issue, not a silent change.
- Do not silently relax TLS, send prompts/images/credentials to a new host, or add unbounded retries. Confirm destination and explicit authorization for live model operations; tests must use synthetic requests and mock handlers.
