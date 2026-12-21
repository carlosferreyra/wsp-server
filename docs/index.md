# WSP: Workspace Server Protocol

!!! info "Status: draft proposal · 2026-12-20"
    Nothing here is implemented yet. This site describes the problem, the design and the first milestone.

**WSP is a proposed open, versioned protocol for the services a development workspace offers:** files, processes and terminals, search, file watching, port forwarding, and pass-through to language servers (LSP) and debuggers (DAP).

Any client — an editor, a coding agent or an agent orchestrator — would use the same protocol whether the workspace is local, on a VM, in a container or in the cloud.

The proposal builds WSP on [distant](https://github.com/chipsenkbeil/distant), an existing MIT/Apache-2.0 Rust project that already implements most of the server side. WSP adds what distant lacks: a schema-level spec, explicit capability negotiation, agent scoping and auditing, and an MCP adapter so any agent can use a remote workspace today.

!!! tip "The ask"
    Agreement from distant's maintainer on which pieces go upstream, then a first milestone where **an agent on a Mac edits and builds code on a Linux VM, with no agent installed on the VM.**

## Read the proposal

<div class="grid cards" markdown>

-   :material-alert-circle-outline: **[Problem](problem.md)**

    ---

    Every editor and agent builds its own private remote stack, locked to its own version.

-   :material-library-outline: **[Prior art](prior-art.md)**

    ---

    VS Code's server, Zed, Neovim, LSP, DAP, MCP, ACP, SSH FS and distant, compared.

-   :material-check-decagram-outline: **[Why distant](why-distant.md)**

    ---

    What distant already covers, and the gaps WSP fills.

-   :material-sitemap-outline: **[Design](design.md)**

    ---

    Layers, transport, capabilities, services, LSP/DAP pass-through, policy and the MCP adapter.

-   :material-flag-checkered: **[Roadmap](roadmap.md)**

    ---

    Five phases, each ending with a test that proves it works.

-   :material-shield-alert-outline: **[Risks and open questions](risks.md)**

    ---

    What could go wrong, how to handle it, and what is still undecided.

-   :material-test-tube: **[Field test](field-test.md)**

    ---

    distant against a real Linux VM: an edit-and-build loop works, and 8 bugs found along the way.

</div>

Also see [Non-goals](non-goals.md) and [Next steps and sources](next-steps.md).
