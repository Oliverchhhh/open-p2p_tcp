# Docker 部署（Linux 推理环境）

## 对原仓库的修改

本仓库基于 [elefant-ai/open-p2p](https://github.com/elefant-ai/open-p2p) 做了以下改动：

**1. 合并 PR #20**

合并了 [PR #20](https://github.com/elefant-ai/open-p2p/pull/20)，增加了 TCP 传输支持，使推理服务可以运行在独立的 Linux 服务器上，Windows 通过 TCP 远程连接，无需 WSL。

**2. 修复多 GPU 环境下的报错**（`elefant/policy_model/inference.py`）

原代码在多 GPU 且没有 RTX 5090 时直接抛出异常。修改为默认使用第一张 GPU（cuda:0）。
```
            ## 默认用了第一张卡
            if device is None:
                logging.warning(f"No RTX 5090 found, using first GPU: {cuda_devices[0]}")
                device = "cuda:0"
                device_idx = 0
```

**3. 修复 uv 平台兼容问题**（`pyproject.toml`）

原代码 `[tool.uv] environments` 设置为 `darwin`，导致在 Linux 环境下 `uv sync` 报平台不兼容错误。修改为 `linux`。

---

## 构建 Docker 镜像
备注：这里构建docker,安装uv时会遇到网络问题，宿主机需要开启代理，我在dockerfile是硬编码了7890端口的代理。

```bash
docker build --network=host -t open-p2p .
```

## 下载模型权重

在宿主机直接下载（无需进入容器）：

```bash
HF_TOKEN=你的token \
huggingface-cli download guaguaa/open-p2p \
  --include "150M/*" \
  --local-dir /path/to/open-p2p/checkpoints
```

可选模型大小：`150M`、`300M`、`600M`、`1200M`，建议先用 150M 验证。

下载完成后目录结构：
```
checkpoints/
└── 150M/
    ├── checkpoint-step=00500000.ckpt
    └── model_config.yaml
```

---

## 验证推理环境（随机权重）

首次部署建议先用随机权重验证环境是否正常，无需下载权重：

```bash
docker run --rm --gpus all \
  --network=host \
  -e http_proxy=http://127.0.0.1:7890 \
  -e https_proxy=http://127.0.0.1:7890 \
  -e HF_TOKEN=你的token \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  open-p2p \
  .venv/bin/python elefant/policy_model/inference.py \
    --config config/policy_model/150M.yaml \
    --use_random_weights
```

看到如下输出说明环境正常：
```
INFO:root:Timing metrics for fps test (ms): { "get_action_time": { "mean": 14.x, ... } }
INFO:root:UDS server started on /tmp/uds.recap
```

> 首次运行会下载 `efficientnet_b0` 和 `google/embeddinggemma-300M` 权重到 `~/.cache/huggingface`，之后挂载缓存目录就不会重复下载。

---

## 启动真实推理服务（TCP 模式）

```bash
docker run --rm --gpus all \
  --network=host \
  -e http_proxy=http://127.0.0.1:7890 \
  -e https_proxy=http://127.0.0.1:7890 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -v /path/to/open-p2p/checkpoints:/app/checkpoints \
  open-p2p \
  .venv/bin/python elefant/policy_model/inference.py \
    --config checkpoints/150M/model_config.yaml \
    --checkpoint_path checkpoints/150M/checkpoint-step=00500000.ckpt \
    --transport tcp \
    --bind-port 9000
```

服务启动完成后会输出：
```
INFO:root:TCP server started on 0.0.0.0:9000
```

此时服务监听在 `0.0.0.0:9000`，等待 Windows 客户端连接。

### 可选参数

| 参数 | 说明 |
|------|------|
| `--bind-port 9000` | 监听端口，默认 9000 |
| `--bind-host 0.0.0.0` | 监听地址，默认所有网卡 |
| `--input_text` | 启用文字指令输入模式 |
| `--transport uds` | 改用 Unix Socket（仅本机 WSL 场景） |

---

## Windows 客户端连接

见 [recap-tcp](https://github.com/Oliverchhhh/recap_tcp.git)仓库的`README.md`和`DEPLOYMENT.md`

