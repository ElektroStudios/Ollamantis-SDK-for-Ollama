---
name: ollamantis-sdk-for-ollama
description: Maintain, review, test and release the Ollamantis VB.NET SDK for Ollama across .NET 10 and .NET Framework 4.8. Use for HTTP and JSON contracts, NDJSON streaming, transactional chat history, model transfers, environment and CLI utilities, compatibility and AnyCPU NuGet packaging.
---

# Ollamantis SDK for Ollama

## Mandatory workflow
1. Read `references/coding-standards.md` in full, then `references/repository-and-standards.md` and `references/lessons-and-regressions.md`. Inspect current source, project files, tests and relevant documentation before editing. Explicit current user instructions and more specific verified project contracts override general defaults.
2. Select the affected technical references below; read every applicable one in full. Follow `references/testing-and-verification.md` for code/test verification and `references/delivery-and-release.md` for delivery. If a reference is missing, report that rather than inventing compliance.
3. Reproduce relevant regressions with deterministic tests when code execution is requested and possible. Inspect both library trees and public API/JSON behavior. Keep the two implementations aligned; preserve target-specific compatibility and useful comments. Do not introduce unrelated changes.
4. Check actual test/build results, package architecture where relevant, and report unverified targets. Do not publish, commit or modify user environment/model stores without explicit authorization.

## Reference routing
- `references/http-and-endpoint-contracts.md`: OllamaClient, endpoints, HTTP errors, ownership, cancellation and public API.
- `references/ndjson-and-model-transfers.md`: streaming callbacks, generation and chat aggregation, layer totals and terminal status.
- `references/chat-session-and-concurrency.md`: per-ID gates, transactional history, retry, public extension points and mandatory explanatory comments.
- `references/json-and-entity-contracts.md`: DTOs, converters, options, culture and XML examples.
- `references/engine-environment-and-native-compatibility.md`: CLI, processes, environment scopes, native compatibility and safe test boundaries.
- `references/testing-and-verification.md`: existing xUnit v2 tests, mock transport and platform-specific verification.
- `references/delivery-and-release.md`: version policy, actual NuGet contents, AnyCPU verification and release boundaries.

## Non-negotiable invariants
- Never lose earlier tool calls or append a failed/partial chat turn to history. Validate requests and callbacks before HTTP. Preserve exact JSON wire types and meaningful developer documentation.
- No live model operations in ordinary tests. No silent fallback, fake tests, unbounded waits, real credentials or process-wide destructive cleanup.
- AnyCPU is the release target. Do not conflate an x64 Ollama process with the managed SDK's assembly target. No automatic migration to xUnit v3 or a single multitargeted project.
