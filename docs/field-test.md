# Field test: distant against a Linux VM

!!! success "Result: the P0 scenario works"
    On 2026-12-20, distant ran a full edit-and-build loop on a Linux VM from a Mac: it wrote a C file on the VM, compiled it with `gcc`, and ran it. Nothing ran on the VM except the distant server. Getting there took workarounds for several bugs, listed below.

## Setup

| | Client | Workspace |
| --- | --- | --- |
| Machine | MacBook (Apple silicon), macOS | UTM virtual machine, Parrot Security 7.5, Linux aarch64 |
| distant build | `0.21.0-nightly.20260418` (commit `ba58064`) | Same build |
| Connection | `distant launch` over SSH; the server then accepts direct TCP from the Mac | |

Both sides must run the same pre-1.0 minor version, so both used the same nightly build. The release binaries' SHA-256 checksums were verified before installing.

## What worked

| Area | Result | Notes |
| --- | --- | --- |
| Version and capabilities | :material-check: | The server reports 8 capabilities: `exec`, `fs_io`, `fs_perm`, `fs_search`, `fs_watch`, `sys_info`, `tcp_tunnel`, `tcp_rev_tunnel` |
| System info | :material-check: | OS, architecture, user, shell, working directory |
| Files | :material-check: | Make directory, write, read, exists, metadata, copy, rename, list |
| Search | :material-check: | By file contents and by path |
| File watching | :material-check: | Modify and create events arrived as they happened |
| Processes | :material-check: | stdout, stderr, exit codes, working directory and `--shell` all work |
| Build on the workspace | :material-check: | `gcc` compiled and ran a program on the VM |
| Raw JSON API (`distant api`) | :material-check: | Replies carry `origin_id` matching the request `id`, and can arrive out of order |

### The JSON API in practice

`distant api` is the closest thing distant has to a wire protocol for other programs. The client first answers an authentication handshake, then sends one JSON request per line:

```json
{"type":"auth_initialization_response","methods":["none"]}
{"id":"1","payload":{"type":"version"}}
{"id":"2","payload":{"type":"file_read_text","path":"/tmp/wsp-test/hello.c"}}
{"id":"3","payload":{"type":"exists","path":"/tmp/wsp-test/nope"}}
{"id":"4","payload":{"type":"system_info"}}
```

The replies came back as JSON lines, matched by `origin_id`. They are not guaranteed to arrive in request order: in this run, the reply to request 4 arrived before the reply to request 3.

```json
{"id":"…","origin_id":"1","payload":{"type":"version","protocol_version":"0.21.0","capabilities":["exec","fs_io","fs_perm","fs_search","fs_watch","tcp_tunnel","tcp_rev_tunnel","sys_info"]}}
{"id":"…","origin_id":"2","payload":{"type":"text","data":"#include <stdio.h>\n…"}}
{"id":"…","origin_id":"4","payload":{"type":"system_info","family":"unix","os":"linux","arch":"aarch64","username":"user","shell":"/usr/bin/zsh"}}
{"id":"…","origin_id":"3","payload":{"type":"exists","value":false}}
```

This handshake is not described in `PROTOCOL.md`; it was found in the source (`src/cli/common/client.rs`).

## Bugs and rough edges

| # | Problem | Impact | Workaround used |
| --- | --- | --- | --- |
| 1 | Crashes on first run because it never creates its own log/cache folder (`~/Library/Caches/distant` on macOS, `~/.cache/distant` on Linux) | Every command fails on a fresh install, on both machines | Create the folder by hand |
| 2 | An `IdentityFile` that points to a `.pub` file, meaning "use this key from the agent" (the usual setup for hardware-backed agents such as Secretive), is read as a private key and fails; the agent is never asked | SSH login fails where OpenSSH succeeds | Use a host entry with a regular key file |
| 3 | Ignores `StrictHostKeyChecking yes` and writes new host keys to the configured known_hosts file | Silent trust-on-first-use, even when the user asked for strict checking | None; the written keys matched the existing ones |
| 4 | After `distant launch`, the client connects to the server by hostname over plain TCP, so `~/.ssh/config` aliases fail ("needs to be resolvable outside of ssh"); the `tunnel` option does not change this in launch mode | Host aliases cannot be used | Connect by IP and pass the key and known_hosts file as `ssh.*` options |
| 5 | `distant spawn -- sh -c '…'` re-splits the command on spaces and loses quoting | Shell commands silently run the wrong thing | `distant spawn --shell -c '…'` |
| 6 | `distant api` does not exit when its input ends | Scripts hang until a timeout | Kill it, or close the session explicitly |
| 7 | `distant kill` closes the connection but leaves the server process running on the workspace | One orphaned server per launch attempt | Stop the servers by hand |
| 8 | Option values must be `true`/`false` (`yes` is rejected), and the docs lag the code (capabilities, the JSON auth handshake) | Trial and error | Read the source |

The command that finally worked:

```sh
distant launch ssh://user@<vm-ip> \
  --distant /home/user/.local/bin/distant \
  --options 'ssh.identity_files="<path-to-private-key>",ssh.identities_only="true",ssh.user_known_hosts_files="<known-hosts-file>",ssh.strict_host_key_checking="true"'
```

## What this changes in the proposal

- **Capability negotiation is further along than its docs say.** distant already reports one capability per operation family. The gap is accuracy per backend (for example, the agentless `ssh` backend cannot watch files) and a documented, versioned list. See [Why distant](why-distant.md).
- **distant's built-in SSH client is the weakest part.** Bugs 2, 3 and 4 all come from it. The [design](design.md#transport-and-encoding)'s default transport, `ssh <host> wsp-server --stdio` through the system's own OpenSSH, avoids all three: OpenSSH already handles agents, host-key checking and config aliases. This is now listed under [risks](risks.md).
- **The wire protocol needs a written spec.** The auth handshake and reply ordering had to be learned from the source, which is the gap [P1](roadmap.md) is meant to close.
- **Bugs 1, 5, 6 and 7 are worth reporting upstream** as part of the conversation in [next steps](next-steps.md).
