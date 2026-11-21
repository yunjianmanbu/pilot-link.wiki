# Pilot Link · Wiki

**English** | [中文](Home.zh-CN)

Pilot Link is the half that lives on your phone: it reads sessions from your computer, continues the conversation and approves tool calls. It connects to the desktop agent over WebSocket with end-to-end encryption; the relay in between only forwards frames and neither stores content nor holds keys.

[![CI](https://github.com/yunjianmanbu/pilot-link/actions/workflows/ci.yml/badge.svg)](https://github.com/yunjianmanbu/pilot-link/actions/workflows/ci.yml)

## Start here

| What you want to know | Where to go |
| --- | --- |
| Install the APK, pair with the desktop | [README](https://github.com/yunjianmanbu/pilot-link#readme) |
| Build, offline packaging, wgt hot update | [README.zh-CN.md](https://github.com/yunjianmanbu/pilot-link/blob/main/README.zh-CN.md) (in Chinese) |
| It will not connect and you want your own relay | [pilot-connector](https://github.com/yunjianmanbu/pilot-connector) |
| UI and interaction design | [DESIGN.md](https://github.com/yunjianmanbu/pilot-link/blob/main/DESIGN.md) |

## How a connection travels

```
phone (Pilot Link) ──wss──▶ relay (pilot-connector) ──wss──▶ desktop agent (Pilot)
        └──────── end-to-end encrypted envelopes, the relay only forwards by room ────────┘
```

So: if a relay goes down, point the phone at another one; and whoever runs the relay cannot read your sessions.

## Where to report something

- A reproducible bug → [Issues](https://github.com/yunjianmanbu/pilot-link/issues/new/choose)
- Usage questions → [Discussions](https://github.com/yunjianmanbu/pilot/discussions)
- Security vulnerability → [SECURITY.md](https://github.com/yunjianmanbu/pilot-link/blob/main/SECURITY.md)
