# Pilot Link 手机端 · Wiki

[English](Home) | **中文**

Pilot Link 是装在手机上的那一半：读电脑上的会话、接着聊、批准工具调用。它通过 WebSocket
连到你电脑上的桌面端，消息端到端加密；中间那段由中继转发帧，中继不存内容也不持密钥。

[![CI](https://github.com/yunjianmanbu/pilot-link/actions/workflows/ci.yml/badge.svg)](https://github.com/yunjianmanbu/pilot-link/actions/workflows/ci.yml)

## 先看这几处

| 想知道 | 去哪 |
| --- | --- |
| 安装 APK、配对电脑 | [README 中文](https://github.com/yunjianmanbu/pilot-link/blob/main/README.zh-CN.md) |
| 打包装机、离线打包、wgt 热更 | [README · 出包到发布](https://github.com/yunjianmanbu/pilot-link/blob/main/README.zh-CN.md) |
| 连不上，想自己搭中继 | [pilot-connector](https://github.com/yunjianmanbu/pilot-connector) |
| 界面与交互设计 | [DESIGN.md](https://github.com/yunjianmanbu/pilot-link/blob/main/DESIGN.md) |

## 连接是怎么走的

```
手机(Pilot Link) ──wss──▶ 中继(pilot-connector) ──wss──▶ 桌面端(Pilot)
        └──────── 端到端加密的信封，中继只按房间转发 ────────┘
```

所以：中继挂了换一个地址即可；中继运营者看不到会话内容。

## 出问题该在哪说

- 能复现的 bug → [Issues](https://github.com/yunjianmanbu/pilot-link/issues/new/choose)
- 用法提问 → [Discussions](https://github.com/yunjianmanbu/pilot/discussions)
- 安全漏洞 → [SECURITY.md](https://github.com/yunjianmanbu/pilot-link/blob/main/SECURITY.md)
