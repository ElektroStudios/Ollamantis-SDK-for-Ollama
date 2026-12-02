# Ollamantis SDK for Ollama

## Mandatory project skill
Use `ollamantis-sdk-for-ollama` for all work on this repository: implementation, review, bug fixes, refactoring, tests, public API documentation, build and release preparation.
Select exactly one local copy, using native discovery when available:
- OpenAI Codex and compatible agents: `.agents/skills/ollamantis-sdk-for-ollama/SKILL.md`.
- Claude Code: `.claude/skills/ollamantis-sdk-for-ollama/SKILL.md`.
- Other agents: use the supported discovery mechanism or the `.agents/skills/` copy.
If the preferred copy is unavailable, use the identical alternative. Never load both technical copies simultaneously. Resolve references relative to the selected SKILL.md. Report missing instructions instead of inventing compliance.

## Non-negotiable requirements
- Read the full coding standards and relevant references. Explicit current user instructions and verified project contracts override generic defaults.
- Maintain behavior and public API parity between net10 and net48, including JSON contracts, HTTP failures, streaming and cancellation. Preserve useful developer comments and XML documentation; do not compress explanations into vague statements.
- Protect transactional chat history and early tool calls. Keep per-conversation serialization and validate before HTTP. Use mock HTTP and controlled fixtures; no real model mutations, credential exposure or global process cleanup in tests.
- Preserve xUnit v2, actual dependencies and platform-specific implementation. Keep AnyCPU for normal release outputs and inspect the actual packaged assembly. Do not infer net48 runtime success from net10 tests.
- Respect static-only and explicit build/toolchain prerequisites; report actual checks and blockers. Preserve unrelated work and never commit, push, publish or release without explicit authorization.
- Technical skill copies must remain byte-identical. Private NOTES.md is local only: do not load as technical instruction, copy into shared documents, stage or include in public delivery. Do not edit .gitignore for it.
