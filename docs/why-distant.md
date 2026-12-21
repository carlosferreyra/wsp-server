# Why build on distant

distant already implements most of the WSP server. Its 29 request types cover files, directories, watching, search, processes with a PTY, and TCP tunnels ([PROTOCOL.md](https://github.com/chipsenkbeil/distant/blob/main/docs/PROTOCOL.md)).

Backends are plugins that speak JSON-lines over stdin/stdout, with three built in:

- `host`: a distant server running on the machine
- `ssh`: agentless, nothing installed remotely
- `docker`: containers through the Docker API

## Coverage

| WSP need | distant today | Gap WSP fills |
| --- | --- | --- |
| Files, directories, metadata, permissions | :material-check: Yes | None |
| File watching | :material-alert-outline: Server mode only; not in the agentless `ssh` plugin | Advertise it per backend |
| Search (streaming, cancellable) | :material-check: Yes | None |
| Processes with a PTY | :material-check: Yes, including resize | None |
| Port forwarding (forward and reverse) | :material-check: Yes | None |
| Containers | :material-check: `docker` plugin; no watching or reverse tunnels | None for P0 |
| Auth, encryption, reconnection | :material-check: Key exchange, encrypted frames, one-time-password reconnect | None |
| LSP pass-through | :material-check: `RemoteLspCommand` in the Rust client rewrites `file://` and `distant://` paths | Lift it into the protocol so non-Rust clients get it |
| DAP pass-through | :material-close: No | Path rewriting for debug adapters |
| Capability negotiation | :material-alert-outline: `Version` returns 8 capabilities, one per operation family ([field test](field-test.md)); `PROTOCOL.md` documents only the two tunnel types | Accurate capabilities per backend, in a documented, versioned list |
| SSH client | :material-alert-outline: Built-in Rust client; in the field test it could not use agent-held keys, ignored strict host-key checking and could not use config aliases | Use the system's OpenSSH as the default transport |
| Version compatibility | :material-alert-outline: Semver ranges; before 1.0 the minor version must match | A 1.0 protocol with additive changes |
| Formal spec | :material-alert-outline: Reference tables, not a schema | A schema-level spec and conformance tests |
| SDKs | :material-alert-outline: Rust; `distant.nvim` (Lua) last updated 2024-10 | TypeScript SDK |
| Agent scoping and approvals | :material-close: None | Per-session policy |
| Audit log | :material-close: None | Structured log of every operation |
| MCP adapter | :material-close: None | WSP exposed as MCP tools |

!!! note "In progress upstream"
    A `feature/file-mount` branch (+24.5k lines) adds FUSE, NFS, macOS FileProvider and Windows Cloud Files mounts. That would let any editor open a remote workspace as a local folder.

## Project facts

As of 2026-12-20:

- **License:** MIT OR Apache-2.0
- **Maintainers:** one (423 commits, the only listed contributor)
- **Last tagged release:** v0.20.0 (2023-07)
- **`main`:** 0.21.0-dev, with commits through 2026-04-17; nightly builds are published
- **Tested:** the 2026-04-18 nightly ran a full edit-and-build loop on a Linux VM; see the [field test](field-test.md)
