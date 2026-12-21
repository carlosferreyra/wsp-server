# Non-goals

- **Running VS Code extensions remotely.** That needs VS Code's own server and extension host. For rscode, the Remote-SSH work in [rscode#277](https://github.com/rokartur/rscode/pull/277) and its follow-ups covers it.
- **Editor UI or text buffers.** Typing, cursors and rendering stay local in every client. WSP covers only the services near the data.
- **Replacing LSP, DAP or MCP.** WSP carries LSP and DAP unchanged and is exposed to agents through MCP.
- **Provisioning environments.** Creating VMs, containers or cloud sandboxes is out of scope. WSP connects to a workspace that already exists; Dev Containers support can build on it later.
- **Forking distant.** Improvements go upstream where the maintainer agrees; anything else lives in separate crates that depend on distant.
