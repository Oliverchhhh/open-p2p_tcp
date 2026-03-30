# 与上游版本的差异 (elefant-ai/open-p2p)

本仓库是 [elefant-ai/open-p2p](https://github.com/elefant-ai/open-p2p) 的 fork。
以下汇总了与上游的全部变更。

- **上游基准提交:** `c92eb78` (Initial commit)
- **当前分支:** `feature/tcp-transport`

---

## 1. 新增 TCP 传输支持

**提交:** `5a8d990` — Add TCP transport support alongside existing UDS
**作者:** shimizuryos (2026-03-24)

在原有 UDS（Unix Domain Socket）基础上，新增了通过 TCP 与 recap 通信的能力。
支持在 Linux 机器上运行推理服务器，通过局域网与 Windows 游戏机上的 recap 连接。

### 变更文件

| 文件 | 变更内容 |
|------|---------|
| `elefant/inference/unix_socket_server.py` | 在 `InferenceServer` 基类中新增 `transport` / `bind_host` / `bind_port` 参数，`_start_server()` 中根据参数分支选择 UDS 或 TCP |
| `elefant/policy_model/inference.py` | 新增 CLI 参数 `--transport` / `--bind-host` / `--bind-port`，支持环境变量 `P2P_BIND_HOST` / `P2P_BIND_PORT` |

### 新增启动选项

| CLI 参数 | 环境变量 | 默认值 | 说明 |
|---------|---------|--------|------|
| `--transport` | — | `uds` | 传输方式：`uds` 或 `tcp` |
| `--bind-host` | `P2P_BIND_HOST` | `0.0.0.0` | TCP 绑定地址 |
| `--bind-port` | `P2P_BIND_PORT` | `9000` | TCP 绑定端口 |

---

## 2. 新增 TCP 配置 README 文档

**提交:** `0b62972` — Add TCP remote inference setup guide to README
**作者:** shimizuryos (2026-03-24)

### 变更文件

| 文件 | 变更内容 |
|------|---------|
| `README.md` | 新增「Alternative Setup: TCP Remote Inference」章节，记录 Linux + Windows 双机配置的操作步骤、环境变量及要求 |
