# Project Context Keeper v1.4


Main changes:
- Adds `temp/current-log-digest.md` for temporary log-summary caching.
- Large logs are read in bounded batches and compressed into a small evidence digest.
- Once a batch is summarized, later reasoning should use the digest instead of repeatedly reloading raw logs.
- `temp/` is temporary and normally should not be committed.
- Durable conclusions are promoted to `docs/current-status.md` or stable docs only when appropriate.
- Source/build-affecting changes still require compilation according to the project `AGENTS.md`.
- Stable project docs remain stable by default.
