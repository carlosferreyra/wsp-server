# Problem

Remote development only works when the client and the server come from the same vendor. No open protocol exists for workspace services, so every editor builds its own remote stack.

- **Private protocols.** VS Code's remote server speaks an undocumented internal RPC that changes every release. Zed, JetBrains Gateway and Theia each use their own protocol.
- **Version lock.** Because those protocols are private, the client and server must match exactly. Every editor has to build and publish a server for each of its releases.
- **High cost for new editors.** rscode, a Rust rewrite of VS Code's workbench, removed remote support. Restoring it means reimplementing VS Code's remote protocol in Rust ([rscode#28](https://github.com/rokartur/rscode/issues/28), [rscode#277](https://github.com/rokartur/rscode/pull/277)).
- **Agents have no standard either.** Coding agents need files, processes, search and language intelligence on the machine where the code lives. Today they either run on that machine, so the agent and its credentials must be installed everywhere, or they use ad hoc MCP servers that each invent their own tools.
- **No safety model for agents.** Editor remote protocols assume a trusted human: VS Code's connection token grants full access. Agents need scoped access, approvals and an audit trail.

!!! note "The LSP parallel"
    LSP solved the same N×M problem for languages (every editor × every language). WSP aims to do the same for every client × every environment.

## Where the cut line sits

Every editor keeps its UI and text buffers local, because typing must not wait on the network. What can move is the layer of services near the data:

```text
┌─────────────────────────────────────────────┐
│ UI: drawing, keyboard, layout               │  always local
├─────────────────────────────────────────────┤
│ Editing state: text buffers, cursors, undo  │  local, for latency
├ ─ ─ ─ ─ ─ ─ ─ ─ CUT LINE ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┤
│ Services near the data:                     │  local or remote
│   files · processes/terminal · search       │
│   extension host (LSPs, git, linters)       │
│   debuggers · ports                         │
└─────────────────────────────────────────────┘
```

Agents have no latency-sensitive UI at all, so for them the whole workspace can sit behind the protocol. WSP standardizes the layer below the cut line.
