# NOC Command Center

**A lightweight, tailnet-only operations dashboard for a Linux server.** One small stdlib-only Python process (about 80 MB RAM cap) with a single-page UI: services, containers, virtual machines, processes, storage, logs, a network view and an in-browser terminal.

## Features

- Systemd unit browser (user and system scope) with start/stop/restart and recent logs.
- Podman/Docker container list, actions and log tail; libvirt VM inventory.
- Live CPU, memory, disk, network and process telemetry with quick-action panels.
- Real PTY terminal in the browser (xterm.js).
- Access gate: every request must carry an allow-listed Tailscale login header injected by `tailscale serve`; it listens on a private unix socket and never exposes a public port.

## Run it

~~~bash
cp noc-command.service ~/.config/systemd/user/ && systemctl --user enable --now noc-command
NOC_ALLOWED_LOGINS=you@example.com tailscale serve --bg --https=8447 unix:/path/to/run/noc.sock
~~~

Environment: `NOC_ALLOWED_LOGINS`, `NOC_SOCK`, `NOC_PORT`, `NOC_TS_HOST`.

## Source code

The source code in this repository is encrypted with [git-crypt](https://github.com/AGWA/git-crypt) so it cannot be copied or misused.
The README, documentation, screenshots and user-facing install scripts stay readable.
Access to the source is available on request: open an issue or contact the repository owner [@lildonny901](https://github.com/lildonny901).
Once you have a key file: `git clone <repo-url> && cd <repo> && git-crypt unlock /path/to/key`.

## License

Copyright (c) 2026 Donny Buford. All rights reserved. See [LICENSE](LICENSE).
