# Historical regressions and current review candidates

## Evidence from history
- `fc28910cfb80f27036a86807c2aec4e7b0f20340`: fixed KeepAliveOption deserialization and boolean integer formatting. Preserve environment export semantics.
- `e696260131431b224595dff57f65a66b0a03d9fe`: EndpointBase renamed Host; do not revert public naming from stale docs.
- `e4b65aef9f963b9ee7eb1055f943b5521ac9a7f9`: cross-platform MAX_PATH fixes; do not reintroduce a universal Windows path limit.
- `fe24c84e485ce7923dd170b550287bad82eb0d36`: reachability helper eliminated rethrows; preserve its Boolean probe semantics rather than converting every negative reachability result into an exception.
- `adeec84aeecfd7229ff89c41bc7e0a59359fcb57`: v1.0.2 tests and four regressions corrected in both targets: duplicate/null history after failure, early tool calls lost, missing callback sent HTTP, missing generation request threw NullReferenceException. Preserve transactional history and local argument validation.
- `4f8856e9ada8c082c645a3b6d1aaa078f98d24bf`: v1.0.3 AnyCPU NuGet correction and regression tests for mid-stream error and callback throw. The earlier x64 package was uploaded accidentally; do not publish from an arbitrary currently selected solution platform.
- Historical owner feedback explicitly rejects deleting useful developer comments and shortening precise NDJSON explanations; see chat-session-and-concurrency.md. Source at inspected revision still contains the abbreviated comments and lacks the restored ChatSession inline explanations. Do not misrepresent the proposed replacement snippets as already committed.
- Historical conversation's unrelated ChatGPT Sites/radar material is not a requirement for Ollamantis. Historical toolchain-stop instruction was for requested code/tests work, not a reason to block an independent documentation task. Retain the owner's current explicit requirements when performing later code changes.

## Static candidates (not reproduced; investigate only when relevant to scope)
| Priority | Candidate and evidence | Suggested regression focus |
|---|---|---|
| High | StreamingPostAsJsonAsync returns last successful chunk at EOF without requiring Done; chat aggregation creates a non-null message even when no message arrived. ChatSession can commit incomplete content. | EOF before terminal marker, metadata-only stream, retry after truncated response; model transfer has a different terminal contract. |
| High | ProcessJsonResponseAsync falls back to empty DTO on malformed/nonobject success payload, then hydrates HTTP success; HydrateMetadata assumes error JSON value is string and catches only JsonException. | Malformed HTTP 200, null/array/nonstring error, distinguish protocol error from valid empty HTTP success for copy/delete. |
| High | HttpClient setter replaces the default without cleanup; disposal owns the current injected client with no ownership flag; setter after Dispose can introduce a new unowned client. | Ownership/lifetime, use-after-dispose, concurrent replacement; preserve compatibility or document breaking changes. |
| High | RunCommandAsync cancellation cancels waiting/reading but not the CLI itself; success is not derived from ExitCode. | Fake command returns nonzero, controlled process cancellation and pipe cleanup. No global process killing. |
| High | net48 cancellation adapters race original reads with TCS cancellation and can leave original work outstanding; cancellation callback continuations may run inline. | Stalled read cancellation, disposal, exception observation, event unsubscription, token identity. |
| Medium | Chat history/gate dictionaries grow without lifecycle management; shallow message copies permit caller mutation; protected Conversations lists are not protected from subclass access. | Long-running sessions, independent snapshots, safe lifecycle, reentrancy. |
| Medium | Callbacks are invoked before chunk aggregation; mutable response objects or tool calls can be changed by callback. | Define mutation and tool-call sequence semantics, avoid accidental duplication or loss. |
| Medium | Model transfer sums can overflow Long on malicious/unreasonable values and final success sets completed to total even when total unknown. | Large/invalid sizes, repeated digests, nullable counts; retain normal aggregation. |
| Medium | Explicit net48 System.Memory/System.Text.Json references lack project PackageReference or HintPath; restore alone may not resolve them on a clean agent. | Clean Windows build and downstream consumer binding validation; do not guess package versions from assembly identity. |
| Medium | AppVeyor packages all bin trees including tests; neither CI workflow explicitly runs tests. | Separate test execution/results and production artifacts; verify AnyCPU package before distribution. |

Do not treat these candidates as confirmed runtime bugs, or as permission to alter unrelated components. Keep security, actual API semantics and public compatibility ahead of mechanical analyzer cleanup.
