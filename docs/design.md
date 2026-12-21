# Design

WSP separates clients from workspaces. Each client talks to one protocol, and the same server runs wherever the code lives.

```mermaid
flowchart TB
    E["Editors<br/>Zed, Neovim, rscode"] --> SDK["WSP SDKs<br/>Rust, TypeScript"]
    A["Coding agents<br/>Claude Code, Codex"] --> MCP["MCP adapter<br/>workspace operations as agent tools"]
    O["Agent orchestrators<br/>T3 Code"] --> MCP
    SDK --> P["WSP<br/>versioned schema · capabilities · session policy · audit log"]
    MCP --> P
    P -- "over SSH or stdio" --> S["Workspace server (distant)<br/>files · exec and PTY · search · watch · tunnels · LSP/DAP pass-through"]
    S --> L["Local machine"]
    S --> V["VM over SSH"]
    S --> C["Container"]
    S --> CL["Cloud sandbox"]
```

Editors use an SDK directly. Agents and orchestrators reach the same server through an MCP adapter, so no agent needs to be installed on the remote machine.

## Transport and encoding

- The default transport is `ssh <host> wsp-server --stdio`. SSH carries the stream, so no port forwarding or `AllowTcpForwarding` is needed. Local and container workspaces use stdio or a Unix socket.
- The spec defines every message as a JSON schema. JSON is required; MessagePack (distant's current wire format) is an optional encoding agreed during the handshake.
- P0 reuses distant's existing launch-over-SSH and plugin transports unchanged.

## Handshake and capabilities

- `initialize` exchanges the protocol version, the client's identity and a session policy (see below).
- The server answers with one capability per operation and backend, for example `fs.watch: false` on the agentless `ssh` backend. Clients never have to try an operation to find out it is unsupported.
- From 1.0, changes are additive. A new capability never breaks an older client, which removes the exact-version lock.

## Services

| Namespace | Operations | Source in distant |
| --- | --- | --- |
| `fs` | read, write, append, list, create, remove, copy, rename, metadata, permissions | File, directory and path requests |
| `watch` | watch, unwatch, change events | `watch`, `unwatch` |
| `search` | start, results, done, cancel | `search`, `cancel_search` |
| `proc` | spawn (optional PTY), stdin, resize, kill, output, exit | `proc_*` requests |
| `tunnel` | open, listen, write, close | `tunnel_*` requests |
| `lsp`, `dap` | start a server on the workspace and relay its stream, with path rewriting | `RemoteLspCommand` (client side today) |
| `system` | system info, version, status | `system_info`, `version`, `status` |

## LSP and DAP pass-through

The server starts the language server or debug adapter on the workspace and relays its messages unchanged, except for paths. Workspace paths use a `wsp://<workspace>/<path>` URI and become `file://` paths on the server side.

distant already does this for LSP in its Rust client. WSP moves the rule into the spec so every SDK applies it the same way.

## Session policy and audit

- The **launcher**, meaning the human's tool and never the agent, sets the policy at `initialize`: allowed roots, read-only or read-write, allowed commands, whether tunnels and network access are allowed, and which operations need approval.
- An operation that needs approval returns `approval_required`. The client asks a human and retries with the approval token.
- The server writes one JSON-lines audit record per operation: time, session, operation, paths, exit code. Clients can stream it.

## MCP adapter

A small binary that is both an MCP server and a WSP client. It exposes a fixed tool set:

| Tool | Backed by |
| --- | --- |
| `read_file`, `write_file`, `list_dir` | `fs` |
| `search` | `search` |
| `run` (with timeout) | `proc` |
| `diagnostics`, `definition` | `lsp` pass-through |

It enforces nothing itself; the server applies the session policy.
