# wsp-server

**WSP (Workspace Server Protocol)** is a proposal for an open, versioned protocol for the services a development workspace offers: files, processes and terminals, search, file watching, port forwarding, and pass-through to language servers (LSP) and debuggers (DAP). Editors, coding agents and agent orchestrators would all use the same protocol, whether the workspace is local, on a VM, in a container or in the cloud.

The proposal builds on [distant](https://github.com/chipsenkbeil/distant), which already implements most of the server side.

> **Status:** draft proposal. Nothing is implemented yet.

**📖 Read it at [carlosferreyra.github.io/wsp-server](https://carlosferreyra.github.io/wsp-server/).**

## Contents

| Page | What it covers |
| --- | --- |
| [Overview](docs/index.md) | Summary and the ask |
| [Problem](docs/problem.md) | Why every editor and agent has its own private remote stack |
| [Prior art](docs/prior-art.md) | VS Code's server, Zed, Neovim, LSP, DAP, MCP, ACP, SSH FS, distant |
| [Why distant](docs/why-distant.md) | What distant covers and the gaps WSP fills |
| [Design](docs/design.md) | Transport, capabilities, services, LSP/DAP pass-through, policy, MCP adapter |
| [Roadmap](docs/roadmap.md) | Five phases, each with a test that proves it works |
| [Non-goals](docs/non-goals.md) | What WSP deliberately leaves out |
| [Risks and open questions](docs/risks.md) | What could go wrong and what is undecided |
| [Field test](docs/field-test.md) | distant against a real Linux VM: what worked and the bugs found |
| [Next steps and sources](docs/next-steps.md) | What happens next and where the facts come from |

## Building the docs locally

```sh
uv venv && uv pip install -r requirements.txt
uv run mkdocs serve
```

The site is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and deployed to GitHub Pages by `.github/workflows/docs.yml` on every push to `main`.
