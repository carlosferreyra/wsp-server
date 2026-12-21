# Next steps and sources

## Next steps

- [x] Install distant on a Mac and one UTM Linux VM, launch it over SSH, and exercise files, search, watching, processes and a build ([field test](field-test.md))
- [ ] Report the [field-test bugs](field-test.md#bugs-and-rough-edges) on distant's issue tracker
- [ ] Open an issue on distant describing WSP, the MCP adapter and scoping, and ask which parts the maintainer would accept upstream
- [ ] Build the P0 MCP adapter on distant's Rust client against the VM
- [ ] Answer the [open questions](risks.md#open-questions) before starting P1

## Sources

- [distant repository](https://github.com/chipsenkbeil/distant): `docs/PROTOCOL.md`, `docs/PLUGINS.md`, `docs/ARCHITECTURE.md` and `distant-core/src/client/lsp.rs` at commit `ba58064` (2026-04-17)
- [distant.nvim](https://github.com/chipsenkbeil/distant.nvim)
- [open-remote-ssh](https://github.com/jeanp413/open-remote-ssh)
- [rscode issue #28: Remote-SSH support](https://github.com/rokartur/rscode/issues/28) and [draft PR #277](https://github.com/rokartur/rscode/pull/277)
- [SSH FS on Open VSX](https://open-vsx.org/extension/Kelvin/vscode-sshfs)
- [VS Code blog: A Common Protocol for Languages (2016-06-27)](https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol)
- [Red Hat press release on LSP](https://www.redhat.com/en/about/press-releases/red-hat-codenvy-and-microsoft-collaborate-language-server-protocol)
- [Language Server Protocol specification repository](https://github.com/microsoft/language-server-protocol)
