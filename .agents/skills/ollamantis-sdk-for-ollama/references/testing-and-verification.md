# Tests and verification

## Actual suite
- `Source/Ollamantis.Tests` targets net10.0, references the actual net10 library and uses xUnit 2.9.3 (not v3). Current 13 Fact and 30 Theory declarations, 9 test classes plus MockHttpMessageHandler; count actual executed cases from runner results, not attribute counts. Historical 110 then 112 successful cases and 56.9% line coverage at v1.0.2 are prior reports, not current measurements.
- ChatSessionTests: history isolation, failed-turn retry, partial stream and callback exception, overlapping turns. EndpointContractTests covers all eleven endpoint families with sync/async variants. HttpFailureTests tests HTTP errors and missing request. StreamingTests tests aggregation, early tool calls, repeated layer digests, empty streams, cancellation and callback validation. JsonContractTests covers wire types and culture; EntityOptionBaseTests, JsonObjectBaseTests, ResponseBaseTests and EnvironmentVariablesTests cover equality, serialization, large sizes, metadata and environment values.
- MockHttpMessageHandler queues synthetic response factories, records Method, Url, MediaType, Body and throws on unexpected request; CreateClient disposes default HttpClient before injecting. Preserve deterministic fixtures and exact request assertions. Verify zero requests on local validation failures. Test HTTP status vs embedded API error separately.
- For concurrency, use controlled response factories and task signals; bounded timeout on all waits. Assert actual HTTP ordering and independent conversation IDs; do not rely on arbitrary sleep or assume all requests finish in order. When reading captured Requests during concurrent activity, account for its mutable List and lock discipline.
- Add regression tests before fixes when possible. Keep existing tests meaningful and extend coverage on the real library, not duplicated implementations. Preserve xUnit v2-compatible attributes and assertions, test categories if present, English names/docs, and explicit VB options. Do not claim test coverage of net48 merely because its source looks identical.
- New tests should cover truncated streams without done, JSON null and nonstring error, malformed success JSON, cancellation while a stalled stream awaits data, caller/chunk mutation, missing request/callback for every affected endpoint, model transfer terminal status, HttpClient ownership, CLI exit and cancellation using controlled process fakes, environment target scope and native guards. These are candidates, not an instruction to rewrite unrelated features.

## Verification commands (Windows developer environment; do not claim executed unless observed)
Use VS 2026 or another installed MSBuild supporting .slnx, .NET 10 SDK and .NET Framework 4.8 developer/reference assemblies. Resolve the net48 explicit references through the actual supported build configuration before proceeding. Run from repository root; respect static-only or no-build requests. If the owner explicitly requires clone/toolchain/real compilation as a prerequisite to code work, stop that work on failure and report the blocker. This does not prohibit static documentation-only tasks when requested separately.

```powershell
$solution = 'Source\Ollamantis.slnx'
$tests = 'Source\Ollamantis.Tests\Ollamantis.Tests.vbproj'
nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'Restore failed.' }
msbuild $solution /t:Build /p:Configuration=Release '/p:Platform=Any CPU'
if ($LASTEXITCODE -ne 0) { throw 'Solution build failed.' }
dotnet test $tests -c Release --no-build --logger 'trx;LogFileName=ollamantis.trx' --results-directory 'TestResults/Ollamantis'
if ($LASTEXITCODE -ne 0) { throw 'Tests failed.' }
```

- Verify output path/platform selection against current project files; no-build requires the exact tested output. On Linux/macOS, build/test the SDK-style net10 project directly if supported; do not assume classic net48 build/runtime is available. If Windows runtime verification is not possible, report it separately from compilation.
- Check TRX counters, failures, skips, errors and discovered cases. Coverage via `--collect 'XPlat Code Coverage'` is optional, report measured results and actual target. Do not alter source, skip tests or use adapted builds to hide a failure. Any source-linked compatibility harness is distinct from the original solution; report its scope.
- Neither current CI workflow explicitly invokes dotnet test. AppVeyor packages `Source\*\bin\*` without a test exclusion; Sonar compiles solution on Windows with GenerateResourceUsePreserializedResources=true. Do not claim CI test execution or production-only artifact packaging. Improve those workflows only within scope, excluding tests from distribution and keeping SDK target outputs distinguishable.
- No live Ollama, model download, model delete/push, user environment change, process kill, real prompts/images or paid external service in ordinary tests. Actual integration requires separate authorization and controlled server/models. A clean build does not verify HTTP streaming under real network conditions.
