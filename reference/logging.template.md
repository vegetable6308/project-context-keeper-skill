# Logging

> Keep this file operational and concise. Record how to find current runtime evidence; do not paste long historical logs here.

## Log sources

| Module / node / process | Log source / path | Live command | Notes |
|---|---|---|---|
| `<module>` | `<path/topic/system>` | `<command>` | `<notes>` |

## Common live-view commands

```bash
# Add verified commands only.
```

## Key log markers

| Flow / phase | Module | Keywords / markers | What they prove |
|---|---|---|---|
| `<phase>` | `<module>` | `<keyword>` | `<meaning>` |

## Correlation fields

Record identifiers that let logs from different modules be tied to the same operation:

- task/request ID:
- timestamp format/timezone:
- robot/device ID:
- other correlation key:

## Fault-oriented lookups

### `<symptom>`
Check in this order:

1. `<log source / keyword>`
2. `<log source / keyword>`
3. `<related code-map symbol>`

Expected evidence:

```text
<short example pattern, not a large real log dump>
```

## Rotation / retention

- Log retention:
- Rotation behavior:
- Archived location:

## Noisy / misleading logs

- `<known noisy message and why it can usually be ignored>`

## Safety / privacy

- Do not document credentials, tokens, private keys, or sensitive production payloads.
- Prefer commands/search patterns to copied raw logs.
- Mark unverified locations or commands as `To verify`.
