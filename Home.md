# zalo-agent-cli Wiki

CLI tool for Zalo automation — multi-account, proxy support, bank transfers, QR payments.

## Quick Start

```bash
npm install -g zalo-agent-cli
zalo-agent login                           # 1. Login via QR
zalo-agent friend search "Name"            # 2. Find a friend
zalo-agent listen                          # 3. Listen for threadId
zalo-agent msg send <THREAD_ID> "Hello!"   # 4. Send a message
```

## Command Reference

| Group | Commands | Description |
|-------|----------|-------------|
| [Messages](Messages) | 16 | Text, images, files, voice, video, stickers, links, bank cards, QR |
| [Friends](Friends) | 22 | List, find, add, remove, block, alias, recommendations |
| [Groups](Groups) | 27 | Create, rename, members, settings, links, notes, invites |
| [Conversations](Conversations) | 15 | Mute, pin, archive, hidden, auto-delete |
| [Profile](Profile) | 11 | View/update profile, avatar gallery, privacy |
| [Polls](Polls) | 7 | Create, vote, lock polls |
| [Reminders](Reminders) | 6 | Create, edit, remove reminders |
| [Auto-Reply](Auto-Reply) | 4 | Auto-reply rules |
| [Quick Messages](Quick-Messages) | 4 | Saved quick messages |
| [Labels](Labels) | 2 | Conversation labels |
| [Catalog](Catalog) | 9 | Zalo Shop catalogs & products |
| [Listener](Listener) | 1 | Real-time listener with webhook |
| [Accounts](Accounts) | 6 | Multi-account & proxy |

## Guides

- [Multi-Account & Proxy](Multi-Account-&-Proxy)
- [VPS / Headless Setup](VPS-Setup)
- [Bank Card & QR Payments](Bank-Card-&-QR-Payments)
- [Security](Security)

## Global Flags

| Flag | Description |
|------|-------------|
| `--json` | Output results as JSON (machine-readable) |
| `-V, --version` | Show version |
| `-h, --help` | Show help |

> `-t 0` = User (default), `-t 1` = Group — used across all thread-related commands.
