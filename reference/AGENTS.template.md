# AGENTS.md

## Working rules
- Read relevant implementation before editing.
- Prefer the smallest change that satisfies the task.
- Do not guess behavior from filenames or old chat context.
- Preserve unrelated uncommitted changes.
- Inspect `git diff` before finishing.

## Development environment
- Workspace: `<discover or fill>`
- Build: `<discover or fill>`
- Test: `<discover or fill>`

## Forbidden / risky actions
- `<project-specific restrictions>`

## Documentation
- Architecture: `docs/architecture.md`
- Current state: `docs/current-status.md`
- Code navigation: `docs/code-map.md`
- Interfaces: `docs/interfaces.md`
- Logging: `docs/logging.md`
- Flows: `docs/flows/`
- Decisions: `docs/adr/`

## Debugging
- For runtime failures, first read the relevant flow and `docs/logging.md`.
- Use `docs/code-map.md` to locate the owning module/symbol.
- Use `docs/interfaces.md` only when the fault crosses module boundaries.
- Prefer log evidence and current runtime state over speculative code changes.
