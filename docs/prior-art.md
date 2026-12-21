# Prior art

Several projects cover parts of WSP, but none is an open, editor-neutral standard for the whole services layer.

| Project | What it covers | Why it isn't WSP |
| --- | --- | --- |
| VS Code remote server (REH) + [open-remote-ssh](https://github.com/jeanp413/open-remote-ssh) | Full remote development for VS Code-based editors | Private protocol, exact version match, VS Code internals only |
| Zed remote server | SSH and Dev Containers for Zed | Zed-specific protocol |
| Neovim `--listen` / `--remote-ui` | Documented, stable msgpack-RPC between UI and core | Covers the editor core, not workspace services |
| JetBrains Gateway | Thin client plus remote IDE backend | Proprietary |
| [SSH FS](https://open-vsx.org/extension/Kelvin/vscode-sshfs) | Remote files, terminals and tasks from an extension | Language tools still run locally |
| LSP / DAP | Open standards for language servers and debuggers | One service each; WSP reuses them as they are |
| MCP | Open standard for exposing tools to agents | Defines the transport for tools, not which workspace tools exist |
| ACP (Agent Client Protocol) | Editor-to-agent protocol, including file and terminal access through the editor | Depends on the editor's own remote support |
| [distant](https://github.com/chipsenkbeil/distant) | Remote files, processes, search, watching and tunnels over SSH, Docker or its own server, plus remote LSP | Closest match; lacks a formal spec, agent scoping and an MCP adapter ([details](why-distant.md)) |

## How LSP started

LSP's history shows how a standard like this can start:

| When | What happened |
| --- | --- |
| Before 2015 | OmniSharp (C#) and tsserver (TypeScript) already ran as out-of-process servers, each with its own protocol |
| 2015 | VS Code integrated them and defined one common protocol |
| 2015-09 | `vscode-languageserver-node` (client library and server SDK) and the empty `language-server-protocol` repo are created |
| 2015-12-11 | First spec content: "Documented first set of requests and notifications", written from the working code |
| 2016-06-27 | Public launch with Red Hat and Codenvy ([VS Code blog](https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol)) |

The lessons WSP takes from it:

1. Build it for a real product first.
2. Write the spec after the code works.
3. Ship reference libraries with it.
4. Get two outside adopters at launch.
5. Governance can come later.
