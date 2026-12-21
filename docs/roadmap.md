# Roadmap

The roadmap follows LSP's path: a working implementation for one real use first, then the spec written from it, then SDKs and outside adopters. **Each phase ends with a test that proves it works.**

```mermaid
flowchart LR
    P0["P0<br/>Prove it on one VM"] --> P1["P1<br/>Spec from what works"]
    P1 --> P2["P2<br/>Language tools and safety"]
    P2 --> P3["P3<br/>First editor client"]
    P3 --> P4["P4<br/>SDKs and adopters"]
```

| Phase | Ships | Done when |
| --- | --- | --- |
| **P0: prove it on one VM** | distant server on a UTM VM, plus an MCP adapter with read, write, list, search and run | An agent on the Mac edits and builds code on the VM, with no agent installed there |
| **P1: write the spec from what works** | JSON schemas for P0 operations, `initialize` with per-operation capabilities, conformance tests | A second, independent implementation passes the conformance tests |
| **P2: language tools and safety** | LSP and DAP pass-through in the spec, session policy, approvals, audit log | The agent gets diagnostics from the VM's rust-analyzer, and a denied write is logged |
| **P3: first editor client** | A Neovim plugin or Zed extension that uses only WSP | An edit, build and debug loop on the VM runs entirely from that editor |
| **P4: SDKs and outside adopters** | Rust and TypeScript SDKs, protocol 1.0 with additive-only changes | One agent tool and one editor outside this project adopt WSP |

!!! tip "P0 can start now"
    P0 needs no new protocol work. It uses distant as it is and adds only the MCP adapter, so it can start before any agreement with distant's maintainer. P1 onward depends on the upstream conversation in the [next steps](next-steps.md).
