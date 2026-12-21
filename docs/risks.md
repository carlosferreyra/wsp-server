# Risks and open questions

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| distant has one maintainer and no tagged release since 2023-07 | Upstream changes may stall; P0 builds on unreleased code | Pin a `main` commit; keep WSP additions in separate crates; ask about co-maintenance |
| The maintainer declines WSP changes upstream | Capabilities, policy and the spec live outside distant | Ship them as a layer over distant's client and plugin APIs |
| distant's built-in SSH client mishandles agent-held keys, strict host-key checking and config aliases ([field test](field-test.md)) | Logins fail, or host keys are trusted silently | Default to the system's OpenSSH (`ssh <host> wsp-server --stdio`); report the bugs upstream |
| The nightly build has first-run and cleanup bugs (missing cache folder, orphaned servers) | Fragile setup for P0 | Document the workarounds; report upstream; pin a tested nightly |
| Pre-1.0 versioning locks client and server to the same minor version | The same lock WSP aims to remove | Make protocol 1.0 with additive changes a P4 deliverable |
| Agentless `ssh` mode lacks file watching | Editors miss outside changes | Prefer server mode on the workspace; advertise the gap as a capability |
| Policy enforced by a server the agent can reach some other way | Scoping can be bypassed | Policy is set by the launcher, never the agent; the agent never receives SSH credentials |
| No editor or agent tool adopts it | WSP stays a personal tool | Start with agents through MCP, which needs no one's agreement |

## Open questions

1. Should path rewriting for LSP and DAP happen on the server or in each SDK?
2. JSON-RPC 2.0 framing like LSP, or distant's own request and response wrapper?
3. Does WSP need its own name and repository, or does it live as a spec inside distant?
4. Which editor is the better first client: Neovim, through the existing `distant.nvim`, or Zed?
