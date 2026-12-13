# oi

oi saves commands as named scripts and runs them by name. `moi set ports ss -tlnp` saves one, and `oi ports` runs it. Each script is an ordinary executable file, and the owner can approve individual scripts for AI agents to run.

It is a Go module, `github.com/p3bot/oi`, with three binaries split by authority:

| Binary | User | Purpose |
| --- | --- | --- |
| `oi` | Owner | List and run any script |
| `moi` | Owner | Manage scripts and agent approvals |
| `aoi` | Agents | List and run approved scripts only |

The split is the security boundary: `oi` and `aoi` never change scripts or approvals.

The design is `oi-ydtv` in the tk `oi` scope: `tk design get oi-ydtv`.
