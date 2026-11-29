---
author: Explorer
pubDatetime: 2026-10-18T05:07:00.000Z
modDatetime: 2026-11-29T05:29:30.519Z
title: Ternary Bonsai 2 / 2.5 (9B & 27B) 本地部署、多模型路由与跨机复用完整指南 (v2.1)
featured: false
draft: false
tags:
  - 模型量化
  - 三值化
  - Bonsai
  - llama.cpp
  - CUDA
  - WSL
  - 本地部署
  - Cloudflare Tunnel
description: 面向跨机复刻的 PrismML Ternary Bonsai 2 (9B) 与 Bonsai 2.5 (27B) 本地部署实战手册，涵盖专用 llama.cpp 引擎选型、混合注意力显存测算、原生多模型自动路由热切换、MTP 投机解码调优、API Key 文件化鉴权、Windows 显存治理，以及 Tailscale + Cloudflare 临时/固定公网穿透三入口并行架构。
---

> **文档版本**：v2.1（2026 年 11 月 · 新增 `--api-key-file` 强鉴权改造、Cloudflare 临时/永久穿透双方案、`401` 安全防呆脚本与三入口并行转发原理解析）  
> **适用范围**：任何配备 NVIDIA CUDA 显卡（6 GB / 8 GB / 12 GB / 16 GB+）的 Windows（WSL2）或原生 Linux x86_64 主机，从零搭建可直接复现。

> [!IMPORTANT]
> **跨机复用与脱敏说明**：本文档已按工程脱密规范完成处理，所有路径、密钥与网络参数均使用 `$HOME`、`/home/<username>`、`C:\Users\<username>`、`<YOUR_API_KEY>`、`192.168.1.x`、`100.x.y.z`、`<WSL_NODE>.<YOUR_TAILNET>.ts.net` 等自解释占位符，无任何本机硬编码私密信息。在新电脑部署时，只需按硬件显存档位选择对应参数即可一键复刻。

---

## 一、 核心技术背景与模型选型（Bonsai 2 9B vs Bonsai 2.5 27B）

PrismML 推出的 Ternary Bonsai 系列通过极端三值化量化（约 1.58-bit ~ 1.76-bit 有效精度）与 **阿达马激活变换（Hadamard activation transform）**，将传统 27B 级模型压入消费级 8 GB 显存中，并借助 **MTP（Multi-Token Prediction）投机解码** 保持高吞吐生成速度。

### 1. 双主力模型规格与能力对比

| 维度 | Ternary Bonsai 2 9B (`PQ2_0-MTP-Q8_0`) | Ternary Bonsai 2.5 27B (`PTQ1_0-mtp`) |
| :--- | :--- | :--- |
| **发布时间与协议** | 2026 年 10 月 / Apache 2.0 | 2026 年 11 月 24 日 / Apache 2.0 |
| **基座架构** | **Qwen3.5-9B** 混合注意力（24 层线性 Gated DeltaNet + 8 层全注意力） | **Qwen3.8-27B** 混合注意力（48 层线性 Gated DeltaNet + 16 层全注意力） |
| **推荐量化文件** | 主模型 `PQ2_0-MTP-Q8_0.gguf` (2.68 GB)<br>视觉投影 `mmproj-Q8_0.gguf` (624 MB) | 主模型 `PTQ1_0-mtp.gguf` (6.23 GB，原生 FP16 为 53.8 GB，约 1.76 bpw) |
| **原生多模态** | 支持（搭配 `mmproj-Q8_0` 直接识图） | 纯文本高阶推理与代码代理 |
| **Agent / 编码表现** | 轻量高效、日常问答与识图极速响应 | SWE-bench Verified **75.6**（Bonsai 2 为 60.8）<br>Tool Calling 均值 **77.2**（逼近 FP16 的 77.7）<br>DeepSWE **27.0**（Bonsai 2 为 0） |
| **8 GB 显卡可用上限** | **128K** 上下文（`q8_0` KV）+ 识图 + MTP | **32K** 上下文（`q4_0` KV）+ MTP（扩展 64K 需内存卸载） |

### 2. 为什么必须使用 `PrismML-Eng/llama.cpp` 专用引擎？

随着生态演进，上游原版 `llama.cpp`（`b11556+`）虽已合并基础 Hadamard 运行时，可直接加载通用 `Q2_0` 权重，但在中小显存生产部署中仍存在明显局限：

1. **量化体积差异**：27B 的 `Q2_0` 文件约 7.67 GB，在 8 GB 显存下已无法容纳；唯有 PrismML 专有格式 **`PTQ1_0`**（6.23 GB）与 **`PQ2_0`** 才能在 8 GB 显卡保留充足 KV Cache 空间。
2. **专属加速内核缺失**：上游尚未完整包含 `PTQ1_0` MMQ 块缩放内核、GQA=6 FlashAttention prefill 提速（+7% ~ 14.7%）以及 Turing 架构（`sm_75`，如 RTX 20 系列）深度编译优化。
3. **运维特性完备**：PrismML 分支（推荐 **`prism-b12232-f702476`** 及以上 CUDA 12.4 版本）原生支持 **Router Mode 多模型路由** 与 **`--sleep-idle-seconds` 空闲自动卸载休眠**，极适合作为个人桌面与移动端统一后端。

> [!NOTE]
> 请勿使用原生 Ollama、默认 LM Studio 内核或旧版 `llama.cpp` 运行 `PTQ1_0` / `PQ2_0` 模型；即使能强行加载 `Q2_0` 且无报错，若引擎缺少对应 Hadamard 激活变换运行时也会输出乱码。

---

## 二、 硬件分层规划与混合注意力显存数学（跨机选配速查）

### 1. 混合注意力为何能在 8 GB 显卡跑 32K ~ 128K 长上下文？

Qwen3.5 / Qwen3.8 基座均采用 **3:1 混合注意力架构**（75% 线性注意力 Gated DeltaNet + 25% 标准全注意力）：

- **75% 线性注意力层** 仅维护固定大小的循环状态（27B 约 149 MiB），**不随上下文长度增长而膨胀**。
- **25% 全注意力层** 才真正分配 KV Cache（27B 在 `q4_0` 量化下每 1K tokens 仅占约 18 MiB）。

因此 9B 模型在 8 GB 显卡上可以轻松拉满 128K 完整上下文，27B 模型也可以在 8 GB 显卡中稳跑 32K 上下文 + MTP 投机解码。

### 2. 跨机显存分层配置建议

在另一台新主机复刻时，先确认独立显卡显存总量，再按以下档位套用配置：

| 显卡显存档位 | 推荐部署模型与规格 | 上下文与 KV 量化 | MTP 步长 (`spec-draft-n-max`) | Router `--models-max` |
| :--- | :--- | :--- | :--- | :--- |
| **6 GB 级**（如 RTX 2060 / 3050） | 单跑 **Bonsai 2 9B** | `32768` ~ `65536` (`q8_0`) | `2` | 建议单模型脚本或 `1` |
| **8 GB 级**（如 RTX 2070S / 3060Ti / 4060） | **Router 模式**（9B + 2.5-27B 自动切换） | 9B：`131072` (`q8_0`)<br>27B：`32768` (`q4_0`) | 9B：`2`<br>27B：`3` | **`1`**（切换耗时约 4.7s） |
| **12 GB 级**（如 RTX 3060 / 4070） | **Router 模式**（高冗余窗口） | 9B：`131072` (`q8_0`)<br>27B：`65536` (`q8_0` 或 `q4_0`) | 9B：`3`<br>27B：`3` | **`1`** |
| **16 GB+ 级**（如 RTX 4080 / 5070Ti / 3090） | **Router 常驻双模型** | 双模型均 `131072` (`q8_0`) | `3` | **`2`**（双模型常驻零切换等待） |

### 3. 8 GB Turing 显卡实测基线数据

以下实测数据来自配备 8 GB 显存 Turing 架构显卡（如 RTX 2070 SUPER）的 WSL2 Ubuntu + CUDA 12.4 环境（引擎版本 `prism-b12232-f702476`）：

| 运行场景 | 实测显存占用 | 剩余余量 | Prefill 速度 | Decode 速度 | 切换 / 唤醒耗时 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bonsai-2-9B** (128K `q8_0` + `mmproj-Q8_0` + MTP2) | ~6,582 MiB | ~1,400 MiB（供 ViT 图像编码） | 高速 | **117 ~ 125 tok/s** | 热加载 2.4s；16 MB PNG 编码 1.4 ~ 5.3s |
| **Bonsai-2.5-27B** (32K `q4_0` + MTP3) | ~7,672 ~ 7,704 MiB | ~300 MiB | **112 ~ 163 tok/s** | **68 ~ 75 tok/s** | 从 9B 热切换至 27B 首字响应约 4.69s |
| **空闲自动休眠唤醒** (`--sleep-idle-seconds 600`) | 休眠释放至接近 0 MiB | 完整归还宿主机 | — | — | 从 Linux Page Cache 秒级唤醒约 2.0s |

> [!WARNING]
> **KV Cache `q4_0` vs `pq2_0m` 关键避坑**：虽然理论上 `pq2_0m` 比 `q4_0` 更省约 22% ~ 44% 的 KV 显存，但 `prism-b12232` 预编译二进制包目前缺少 `pq2_0m-pq2_0m` 的 FlashAttention 向量内核，会触发日志警告并退化为实时转 `f16` 计算，导致 27B 的 Prefill 速度骤降至约 **38 tok/s**（而 `q4_0` 为 **112 ~ 163 tok/s**）。**凡显存够用，27B 一律优先 `-ctk q4_0 -ctv q4_0`，9B 一律优先 `-ctk q8_0 -ctv q8_0`。**

---

## 三、 跨机零基础部署全流程（WSL2 / Linux）

### 1. 标准目录结构规划

在新电脑的 Linux 或 WSL2 主目录下，统一使用如下零散乱、自包含的目录树：

```text
$HOME/
├── bonsai-infra/                       # 推理引擎与运维脚本目录
│   ├── .api_key                        # API Key 私有密钥文件（权限 600）
│   ├── llama-prism-b12232-f702476/     # 解压后的 PrismML llama.cpp 构建包
│   │   ├── llama-server                # OpenAI 兼容 API 服务器
│   │   └── llama-cli                   # 命令行调试工具
│   ├── models_preset.ini               # 原生多模型路由配置文件
│   ├── start_server_router.sh          # [主力] 自动路由模式启动脚本
│   ├── start_server_9b.sh              # [可选] 9B 独立启动脚本
│   ├── start_server_27b.sh             # [可选] 27B 独立启动脚本
│   ├── start_server_27b_large_ctx.sh   # [可选] 27B 64K 内存卸载扩展脚本
│   ├── start_cf_quick.sh               # Cloudflare 临时公网隧道安全启动器
│   ├── stop_cf_quick.sh                # Cloudflare 临时公网隧道关闭器
│   ├── bonsai_menu.sh                  # 交互式服务管理菜单
│   └── bonsai_stop.sh                  # 一键停止全部服务与隧道脚本
└── models/prism-ml/                    # GGUF 模型权重存放根目录
    ├── Ternary-Bonsai-2-9B-gguf/
    └── Ternary-Bonsai-2.5-27B-gguf/
```

### 2. 轻量化 CUDA 12.x 运行时配置（免装完整 Toolkit）

`llama-server` 仅依赖核心动态链接库（`libcudart.so.12`、`libcublas.so.12` 等），在新机器上有两种零负担准备方式：

- **方式 A（主机已装 CUDA 12.4+ Toolkit）**：系统 `/usr/local/cuda/lib64` 已自带所需库，WSL2 中只需确保包含 `/usr/lib/wsl/lib`。
- **方式 B（复用 Conda / Python 虚拟环境，最轻量）**：如果新电脑曾装过 PyTorch 或 vLLM 的 Python 环境，无需下载数 GB 的 CUDA Toolkit，直接在启动脚本顶部自动探测并拼接库路径即可：

```bash
# 通用 CUDA 动态库探测片段（可直接复用在各启动脚本顶部）
NVIDIA_LIB_PATHS=$(python3 -c '
import glob, os
pats = [
    os.path.expanduser("~/anaconda3/envs/*/lib/python*/site-packages/nvidia/*/lib"),
    os.path.expanduser("~/miniconda3/envs/*/lib/python*/site-packages/nvidia/*/lib"),
    os.path.expanduser("~/.venv/lib/python*/site-packages/nvidia/*/lib"),
]
dirs = [d for p in pats for d in glob.glob(p) if os.path.isdir(d)]
print(":".join(dirs))
' 2>/dev/null)

export LD_LIBRARY_PATH="${NVIDIA_LIB_PATHS}:/usr/local/cuda/lib64:/usr/lib/wsl/lib:${LD_LIBRARY_PATH}"
```

### 3. 下载并解压 PrismML 专用推理引擎

前往官方仓库 [PrismML-Eng/llama.cpp Releases](https://github.com/PrismML-Eng/llama.cpp/releases) 获取最新 CUDA 12.4 Linux x64 构建包（以已验证稳定版本 `prism-b12232-f702476` 为例）：

```bash
mkdir -p "$HOME/bonsai-infra" && cd "$HOME/bonsai-infra"

# 若有本地代理或镜像加速可按需添加下载工具参数
wget -c "https://github.com/PrismML-Eng/llama.cpp/releases/download/prism-b12232-f702476/llama-prism-b12232-f702476-bin-ubuntu-x64-cuda-12.4.zip"
unzip -o llama-prism-b12232-f702476-bin-ubuntu-x64-cuda-12.4.zip -d llama-prism-b12232-f702476
chmod +x llama-prism-b12232-f702476/llama-server llama-prism-b12232-f702476/llama-cli
```

> [!TIP]
> 升级新版本引擎后，验证 `bonsai-infra` 内的启动脚本都能正常拉起服务，即可清理旧版引擎目录，避免占用系统盘空间。

### 4. 免代理高速下载模型权重与校验

使用 `aria2c` 配合 `--all-proxy=""` 直连国内 Hugging Face 镜像站，可跑满带宽（实测 25+ MiB/s）且不消耗代理流量。**务必下载 `mmproj-Q8_0.gguf` 版本视觉层**：

> [!WARNING]
> **切勿使用 `Ternary-Bonsai-2-9B-mmproj-BF16.gguf`**：PrismML 官方已标注 `BF16` 视觉投影层在连续发送多张图片请求时存在导致 `llama-server` 崩溃的已知缺陷。请统一使用 **`Ternary-Bonsai-2-9B-mmproj-Q8_0.gguf`**（体积仅 624 MB，连续处理十余 MB 级图片稳定无崩溃）。

```bash
# 1. 下载 Ternary Bonsai 2 9B 与 Q8_0 视觉层
mkdir -p "$HOME/models/prism-ml/Ternary-Bonsai-2-9B-gguf"
cd "$HOME/models/prism-ml/Ternary-Bonsai-2-9B-gguf"

aria2c -c -x 16 -s 16 -k 1M --all-proxy="" \
  "https://hf-mirror.com/prism-ml/Ternary-Bonsai-2-9B-gguf/resolve/main/Ternary-Bonsai-2-9B-PQ2_0-MTP-Q8_0.gguf"

aria2c -c -x 16 -s 16 -k 1M --all-proxy="" \
  "https://hf-mirror.com/prism-ml/Ternary-Bonsai-2-9B-gguf/resolve/main/Ternary-Bonsai-2-9B-mmproj-Q8_0.gguf"

# 2. 下载 Ternary Bonsai 2.5 27B (PTQ1_0-mtp)
mkdir -p "$HOME/models/prism-ml/Ternary-Bonsai-2.5-27B-gguf"
cd "$HOME/models/prism-ml/Ternary-Bonsai-2.5-27B-gguf"

aria2c -c -x 16 -s 16 -k 1M --all-proxy="" \
  "https://hf-mirror.com/prism-ml/Ternary-Bonsai-2.5-27B-gguf/resolve/main/Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf"

# 3. 校验 27B 权重完整性（断点续传后强烈建议执行）
echo "e0fc5f3d47b9c926d52677d303b19df356a2376614b3e1cb9973865fc04ca431  Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf" | sha256sum -c -
```

---

## 四、 生产级部署方案：原生多模型路由、强鉴权与独立脚本

### 1. 生成强 API Key 并收紧文件权限（暴露任何远程/公网入口前必做）

即使只跑局域网或 Tailscale，启用密钥后也能防止同网段误扫或公网隧道开放时被白嫖 GPU。强烈推荐使用 `--api-key-file` 从受保护文件加载密钥，而非直接将明文 `--api-key` 写在命令行参数中（防止通过 `ps aux` 泄露）：

```bash
printf 'sk-bonsai-%s\n' "$(openssl rand -hex 20)" > "$HOME/bonsai-infra/.api_key"
chmod 600 "$HOME/bonsai-infra/.api_key"
```

### 2. 主力推荐：原生 Router Mode（前端无缝热切换 9B / 2.5-27B）

无需手动在终端停机切换模型。利用 `llama-server` 原生 `--models-preset` 与 `--models-max 1 --models-autoload`，当客户端请求 `model: "bonsai-2-9b"` 或 `model: "bonsai-2.5-27b"` 时，后端会在约 4~5 秒内自动卸载旧模型、加载目标模型并立即响应；空闲 10 分钟后自动释放显存。

创建预设文件 `$HOME/bonsai-infra/models_preset.ini`（注意 INI 文件不支持读取 `$HOME` 变量，部署时需按当前用户名生成实际绝对路径）：

```ini file="models_preset.ini"
version = 1

[*]
n-gpu-layers = 99
flash-attn = on
parallel = 1
cache-ram = 2048
checkpoint-every-nt = 4096
sleep-idle-seconds = 600
spec-type = draft-mtp
spec-draft-n-min = 0
spec-draft-p-min = 0
spec-draft-window = 4096
temp = 1.0
top-p = 0.95
top-k = 20
min-p = 0.0
repeat-penalty = 1.0

[bonsai-2-9b]
model = /home/<username>/models/prism-ml/Ternary-Bonsai-2-9B-gguf/Ternary-Bonsai-2-9B-PQ2_0-MTP-Q8_0.gguf
mmproj = /home/<username>/models/prism-ml/Ternary-Bonsai-2-9B-gguf/Ternary-Bonsai-2-9B-mmproj-Q8_0.gguf
image-min-tokens = 1024
ctx-size = 131072
cache-type-k = q8_0
cache-type-v = q8_0
spec-draft-type-k = q8_0
spec-draft-type-v = q8_0
batch-size = 1024
ubatch-size = 512
spec-draft-n-max = 2
presence-penalty = 1.0
reasoning-budget = 2048
reasoning-budget-message = Thinking budget reached. Summarize concisely and output the final answer directly.

[bonsai-2.5-27b]
model = /home/<username>/models/prism-ml/Ternary-Bonsai-2.5-27B-gguf/Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf
ctx-size = 32768
cache-type-k = q4_0
cache-type-v = q4_0
spec-draft-type-k = q4_0
spec-draft-type-v = q4_0
batch-size = 512
ubatch-size = 256
spec-draft-n-max = 3
reasoning-effort-allow = medium,xhigh
reasoning-effort-fallback = medium
```

> [!TIP]
> 在新电脑生成 `models_preset.ini` 后，可执行一行命令自动把 `/home/<username>` 替换为当前真实主目录：
> `sed -i "s|/home/<username>|$HOME|g" "$HOME/bonsai-infra/models_preset.ini"`

创建 Router 启动脚本 `$HOME/bonsai-infra/start_server_router.sh`（若新机显存 ≥ 16 GB，可将 `--models-max 1` 改为 `--models-max 2` 实现双模型常驻）：

```bash file="start_server_router.sh"
#!/bin/bash
set -e

INFRA_DIR="$HOME/bonsai-infra"
ENGINE_DIR="$INFRA_DIR/llama-prism-b12232-f702476"

# 若使用 Conda/Python CUDA 动态库，可在此补充路径或使用第三节自动探测片段
export LD_LIBRARY_PATH="/usr/local/cuda/lib64:/usr/lib/wsl/lib:${LD_LIBRARY_PATH}"
export LLAMA_MTP_PREFILL_LEAN=1

cd "$ENGINE_DIR"
exec ./llama-server \
  --models-preset "$INFRA_DIR/models_preset.ini" \
  --models-max 1 \
  --models-autoload \
  --host 0.0.0.0 \
  --port 8000 \
  --api-key-file "$INFRA_DIR/.api_key" \
  --sleep-idle-seconds 600
```

### 3. 可选独立启动脚本（单模型锁定 / 64K 超长文本扩展）

若需要固定锁定单个模型（避免并发误切换），或需要 8 GB 显卡以内存卸载方式硬扛 27B 64K 长文章分析，可配套以下三个独立脚本（同样全部强制挂载 `--api-key-file`）：

```bash file="start_server_9b.sh"
#!/bin/bash
export LD_LIBRARY_PATH="/usr/local/cuda/lib64:/usr/lib/wsl/lib:${LD_LIBRARY_PATH}"
export LLAMA_MTP_PREFILL_LEAN=1
cd "$HOME/bonsai-infra/llama-prism-b12232-f702476"

exec ./llama-server \
  -m "$HOME/models/prism-ml/Ternary-Bonsai-2-9B-gguf/Ternary-Bonsai-2-9B-PQ2_0-MTP-Q8_0.gguf" \
  --mmproj "$HOME/models/prism-ml/Ternary-Bonsai-2-9B-gguf/Ternary-Bonsai-2-9B-mmproj-Q8_0.gguf" \
  --image-min-tokens 1024 \
  --alias bonsai-2-9b \
  --host 0.0.0.0 \
  --port 8000 \
  --api-key-file "$HOME/bonsai-infra/.api_key" \
  -ngl 99 \
  -fa on \
  -np 1 \
  -c 131072 \
  -ctk q8_0 \
  -ctv q8_0 \
  -ctkd q8_0 \
  -ctvd q8_0 \
  --cache-ram 2048 \
  --checkpoint-every-nt 4096 \
  --sleep-idle-seconds 600 \
  -b 1024 \
  -ub 512 \
  --spec-type draft-mtp \
  --spec-draft-n-min 0 \
  --spec-draft-n-max 2 \
  --spec-draft-p-min 0 \
  --spec-draft-window 4096 \
  --reasoning-budget 2048 \
  --reasoning-budget-message "Thinking budget reached. Summarize concisely and output the final answer directly." \
  --temp 1.0 \
  --top-p 0.95 \
  --top-k 20 \
  --min-p 0.0 \
  --presence-penalty 1.0 \
  --repeat-penalty 1.0
```

```bash file="start_server_27b.sh"
#!/bin/bash
export LD_LIBRARY_PATH="/usr/local/cuda/lib64:/usr/lib/wsl/lib:${LD_LIBRARY_PATH}"
export LLAMA_MTP_PREFILL_LEAN=1
cd "$HOME/bonsai-infra/llama-prism-b12232-f702476"

exec ./llama-server \
  -m "$HOME/models/prism-ml/Ternary-Bonsai-2.5-27B-gguf/Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf" \
  --alias bonsai-2.5-27b \
  --host 0.0.0.0 \
  --port 8000 \
  --api-key-file "$HOME/bonsai-infra/.api_key" \
  -ngl 99 \
  -fa on \
  -np 1 \
  -c 32768 \
  -ctk q4_0 \
  -ctv q4_0 \
  -ctkd q4_0 \
  -ctvd q4_0 \
  --cache-ram 2048 \
  --checkpoint-every-nt 4096 \
  --sleep-idle-seconds 600 \
  -ub 256 \
  -b 512 \
  --spec-type draft-mtp \
  --spec-draft-n-min 0 \
  --spec-draft-n-max 3 \
  --spec-draft-p-min 0 \
  --spec-draft-window 4096 \
  --reasoning-effort-allow medium,xhigh \
  --reasoning-effort-fallback medium \
  --temp 1.0 \
  --top-p 0.95 \
  --top-k 20 \
  --min-p 0.0
```

```bash file="start_server_27b_large_ctx.sh"
#!/bin/bash
# 8 GB 显卡 64K 超长文本应急版：通过 -nkvo 将 KV Cache 卸载到系统内存，关闭 MTP 以让出显存
export LD_LIBRARY_PATH="/usr/local/cuda/lib64:/usr/lib/wsl/lib:${LD_LIBRARY_PATH}"
cd "$HOME/bonsai-infra/llama-prism-b12232-f702476"

exec ./llama-server \
  -m "$HOME/models/prism-ml/Ternary-Bonsai-2.5-27B-gguf/Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf" \
  --alias bonsai-2.5-27b \
  --host 0.0.0.0 \
  --port 8000 \
  --api-key-file "$HOME/bonsai-infra/.api_key" \
  -ngl 99 \
  -fa on \
  -np 1 \
  -c 65536 \
  -nkvo \
  -ctk q4_0 \
  -ctv q4_0 \
  --cache-ram 0 \
  --sleep-idle-seconds 600 \
  -ub 128 \
  -b 256 \
  --temp 1.0 \
  --top-p 0.95 \
  --top-k 20 \
  --min-p 0.0
```

### 4. 核心工程调优参数解析表

| 参数 / 环境变量 | 适用范围 | 工程作用与踩坑经验 |
| :--- | :--- | :--- |
| `--api-key-file "$HOME/bonsai-infra/.api_key"` | 全部模式（强烈推荐） | 强制在 `/v1/models`、`/v1/chat/completions` 等接口校验 `Bearer` 密钥（未携带返回 `401`），**同时保护局域网、Tailscale 与 Cloudflare 公网入口**，且不在进程命令行 (`ps aux`) 暴露明文密钥。 |
| `-np 1` | 全部 8~12 GB 卡 | `llama-server` 默认开启 4 个并发槽位，会把 KV Cache 乘 4 倍；个人使用锁定单槽位是防 OOM 第一原则。 |
| `LLAMA_MTP_PREFILL_LEAN=1` + `--spec-draft-window 4096` | MTP 投机解码 | 精简 Prefill 阶段 MTP 状态内存，并把草稿 KV 窗口限制在 4096，避免长对话后草稿头显存膨胀和减速。 |
| `--sleep-idle-seconds 600` | 全部模式 | 空闲 10 分钟后自动卸载 GPU 显存（约归还全部 VRAM），有新请求时约 2 秒从 Linux Page Cache 唤醒。 |
| `--cache-ram 2048 --checkpoint-every-nt 4096` | 多轮长对话 | 分配 2 GB 主机内存作前缀与状态快照缓存，实测混合注意力多轮前缀复用率可达 `f_keep = 1.000`。 |
| `--reasoning-budget 2048` + `--reasoning-budget-message` | **Bonsai 2 9B 必配** | 修复 9B 对简单问题“过度思考”（常自循环消耗 1,300+ tokens 导致客户端超时断开）问题，到上限自动强制收敛输出正文。 |
| `--reasoning-effort-allow medium,xhigh` + `--reasoning-effort-fallback medium` | **Bonsai 2.5 27B 必配** | 27B 仅支持 `medium` / `xhigh` 两档思考强度；无此回退参数时，若客户端默认发送 `low` 或 `high` 会直接报 HTTP 500。 |
| `--image-min-tokens 1024` | 9B 视觉多模态 | 保证高分辨率截图 / 文档图像具备足够视觉 token 解析精度，避免细节被过度下采样丢失。 |
| `--min-p 0.0` | 全部模式 | **必须显式声明**：`llama.cpp` 默认 `min_p = 0.05`，会破坏 Qwen3.5/3.8 推荐 Thinking 采样分布（`temp 1.0, top_p 0.95, top_k 20`）。 |
| `--reasoning-format none`（按客户端选配） | 仅兼容老旧客户端 | 现代客户端（Open WebUI、PocketPal 新版等）可直接解析 `delta.reasoning_content`；若遇到不识别思考字段、在正文中出现空首包超时的老客户端，可额外加入该参数将 `<think>` 合入 `delta.content`。 |

---

## 五、 日常运维与便捷控制方案

### 1. 交互式启动菜单与停止脚本设计规范

编写 `$HOME/bonsai-infra/bonsai_menu.sh` 与 `$HOME/bonsai-infra/bonsai_stop.sh` 时，建议遵循三条实战准则：

1. **禁止在菜单脚本内执行 `clear`**：会清空 Windows Terminal 历史回溯日志，影响排错。
2. **轮询 `/v1/models` 须携带 Bearer Key**：开启 `--api-key-file` 后，无密钥访问 `/v1/models` 会返回 `401`。菜单里的 `wait_for_ready` 函数必须读取 `.api_key` 并通过 `-H "Authorization: Bearer $API_KEY"` 探测，直到模型列表就绪再放行提示。
3. **停机同步清理临时公网隧道**：`bonsai_stop.sh` 不仅杀掉 `bonsai` 模型会话，也要同步清理 Cloudflare 临时隧道 `cf-quick`，防止后端停机后留下孤儿公网隧道进程。

```bash file="bonsai_stop.sh"
#!/bin/bash
echo "正在停止 Bonsai 模型服务与 Cloudflare 临时隧道..."
tmux kill-session -t cf-quick 2>/dev/null || true
rm -f /tmp/cf_quick.log
tmux kill-session -t bonsai 2>/dev/null || true
killall -9 llama-server 2>/dev/null || true
sleep 1
echo "✅ Bonsai 模型服务与临时隧道已停止，显存已释放。"
```

别忘了给所有脚本赋予执行权限：

```bash
chmod +x "$HOME"/bonsai-infra/*.sh
```

### 2. 三种零冗余日常启动方式

- **方式 A：WSL 终端原生别名**（追加到 `~/.bashrc` 末尾，按需管理模型与临时隧道）：

```bash
# Bonsai Model Management & Cloudflare Quick Tunnel
alias bonsai="$HOME/bonsai-infra/bonsai_menu.sh"
alias bonsai-router="tmux new-session -d -s bonsai $HOME/bonsai-infra/start_server_router.sh && echo 'Bonsai Router started on :8000'"
alias bonsai-stop="$HOME/bonsai-infra/bonsai_stop.sh"
alias bonsai-log="tmux attach -t bonsai"
alias bonsai-cf="$HOME/bonsai-infra/start_cf_quick.sh"
alias bonsai-cf-stop="$HOME/bonsai-infra/stop_cf_quick.sh"
```

  - 看实时日志时敲 `bonsai-log`；退出查看请按 **`Ctrl+B` 松开后再按 `D`**（切勿直接 `Ctrl+C`，否则会终止服务）。

- **方式 B：Windows `Win + R` 历史记忆秒启**：按下 `Win + R`，输入以下原生命令一次并回车（后续直接按 `Win + R` + 回车即可 1 秒后台静默启动，`<WSL_DISTRO>` 默认一般为 `Ubuntu-24.04`）：

```cmd
wsl -d Ubuntu-24.04 tmux new-session -d -s bonsai /home/<username>/bonsai-infra/start_server_router.sh
```

- **方式 C：Windows 桌面零脚本快捷方式**：桌面右键 -> **新建** -> **快捷方式** -> 对象位置填入 `wsl.exe -d Ubuntu-24.04 tmux new-session -d -s bonsai /home/<username>/bonsai-infra/start_server_router.sh`，命名 `启动 Bonsai 服务`，双击即后台静默运行。

---

## 六、 客户端接入规范（OpenAI 兼容协议）

Router 模式启动后，同一个端口同时暴露双模型 ID：

- **本地 Base URL**：`http://127.0.0.1:8000/v1`（局域网设备：`http://192.168.1.x:8000/v1`）
- **API Key**：`<YOUR_API_KEY>`（即 `$HOME/bonsai-infra/.api_key` 中保存的密钥；开启 `--api-key-file` 后所有入口均需使用同一密钥）
- **Model ID**：
  - `bonsai-2-9b`（支持文本 + 图片输入，128K 上下文）
  - `bonsai-2.5-27b`（强编码 / Agent / 复杂推理，32K 上下文）

### 1. DeepSeek Harness (`cordis.patch.yml`) 双模型接入

在 Windows 用户环境变量注入 `BONSAI_LOCAL_API_KEY` 保持与 `.api_key` 一致（新开终端生效）：

```powershell
[Environment]::SetEnvironmentVariable("BONSAI_LOCAL_API_KEY", "<YOUR_API_KEY>", "User")
```

然后在 `C:\Users\<username>\.dsh\profiles\desktop\cordis.patch.yml` 中配置同一 Provider 下的双模型切换：

```yaml file="cordis.patch.yml"
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: bonsai-local
    model: bonsai-2.5-27b

- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      bonsai-local:
        displayName: Bonsai Local Router
        apiKeyEnv: BONSAI_LOCAL_API_KEY
        api: openai-completions
        baseURL: http://127.0.0.1:8000/v1
        models:
          - id: bonsai-2.5-27b
            name: bonsai-2.5-27b
            contextWindow: 32000
            maxTokens: 8192
            input:
              - text
          - id: bonsai-2-9b
            name: bonsai-2-9b
            contextWindow: 128000
            maxTokens: 8192
            input:
              - text
              - image
```

### 2. 移动端与桌面端第三方客户端（PocketPal AI / Chatbox / Open WebUI）

- 协议选择 **OpenAI API Compatible**，API Key 填入 `<YOUR_API_KEY>`。
- **参数自动继承机制**：像 PocketPal AI 这类基于 llama.cpp 生态的客户端，在连接远程服务器时会自动读取 `/props` 端点：
  - 服务器未强行截断时，`max_tokens` 显示为 `Unlimited` 并继承服务端 `temp=1.0 / top_p=0.95 / top_k=20 / min_p=0.0`，建议保持默认即可。
- **移动端发图建议**：`bonsai-2-9b` 后端实测可无压力编码 16 MB+ 原图；但在弱网或公网穿透场景（如手机 4G/5G），建议客户端开启图片压缩（长边 1280~1600px、约 300~600 KB），可成倍降低 Base64 上传耗时与断流概率。

---

## 七、 Windows 宿主机显存卫生治理（8 GB 显卡必读）

在 Windows + WSL2 架构下，**宿主机与 WSL2 共享同一块物理显卡显存**。对于 27B 这种需要 ~7.5 GB 显存的档位，Windows 桌面后台软件悄悄吃掉 1~2 GB 显存，往往就是直接报 OOM（`out of memory`）的真正元凶。

### 1. 常见隐形显存消耗大户

使用 `nvidia-smi` 检查宿主机进程显存占用（注意这几个高频“偷显存”软件类型）：

| 软件类型 | 典型常驻显存开销 | 处理建议 |
| :--- | :--- | :--- |
| **动态壁纸软件**（如 Wallpaper Engine 等） | 约 1.0 ~ 1.3 GB | 跑 27B 前设置为“其他程序全屏/最大化时暂停”或暂时退出托盘 |
| **远程桌面控制软件**（如向日葵、ToDesk 等） | 活跃/推流期约 0.8 ~ 1.0 GB | 纯后台托管可调低画质/帧率；不需要远控时彻底退出 |
| **显卡覆盖层 / 即时重放录屏**（NVIDIA Overlay） | 约 600 ~ 900 MiB | 在 NVIDIA App 设置中关闭“游戏内覆盖 / 即时重放” |
| **浏览器硬件加速（多标签页）** | 约 300 ~ 800 MiB | 长时间跑本地推理时关闭冗余视频/WebGL 标签页 |

### 2. 安全释放检查命令

在 PowerShell 执行 `nvidia-smi` 查看右下角 `Processes` 列表的 `GPU Memory Usage`，确认空闲显存至少达到 **7.7 GiB 以上**再加载 27B：

```powershell
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
```

> [!CAUTION]
> 清理显存时**严禁**强行结束 Windows 系统关键进程（`dwm.exe`、`explorer.exe`、`csrss.exe`）或 WSL2 核心虚拟机进程（`vmmem` / `vmmemWSL`），否则会导致桌面黑屏、系统注销或 WSL 实例崩溃。

---

## 八、 远程与异地访问规范（三入口并行 · Tailscale · Cloudflare 临时/永久隧道）

### 1. 三入口并行架构与 `/v1` 透明转发原理

在实际运维中，**局域网直连、Tailscale HTTPS 与 Cloudflare Tunnel 并非互斥替代关系，而是完全可以同时开启、互为备份的三个“独立前台”**：

```text
  [手机 5G / 外网] ──► Cloudflare Tunnel (cloudflared) ────┐
                                                           │ 换头并原样透传路径/Header
  [外网 / 其他电脑] ─► Tailscale HTTPS (tailscale serve) ──┼──► 127.0.0.1:8000 (唯一 llama-server)
                                                           │         └── 统一校验 --api-key-file
  [家里 Wi-Fi 手机] ──► 局域网 IP (Windows portproxy) ─────┘
```

- **互不抢占端口**：三种方案各自监听外网隧道或宿主机代理接口，统一向本机 `127.0.0.1:8000` 转发请求，彼此零冲突（注：8 GB 显存下配置了 `-np 1`，多端同一秒并发请求会自动顺序排队，不会报错）。
- **`/v1` 是如何自动“挂载”到域名下的？**：`llama-server` 本身就是完整的 HTTP API 服务，天生自带 `/props`、`/v1/models`、`/v1/chat/completions` 等路由；`cloudflared` 与 `tailscale serve` 只需指向根地址 `http://127.0.0.1:8000`，当客户端访问 `https://<域名>/v1/chat/completions` 时，隧道会**原封不动保留 `/v1/chat/completions` 路径与 `Authorization: Bearer ...` 请求头**透传给后端校验与推理。

### 2. Windows 宿主机端口映射与防火墙放行（局域网基础）

因 WSL2 默认处于虚拟 NAT 子网内，需以管理员身份在 Windows PowerShell 建立 `portproxy` 映射并放行 8000 端口（若 WSL 重启后内部 IP 变化，可重复执行或配置为镜像网络模式 `networkingMode=mirrored`）：

```powershell
# 查看当前 WSL2 实例内部 IP
$wslIp = (wsl hostname -I).Trim().Split(" ")[0]

# 建立 Windows 0.0.0.0:8000 -> WSL:8000 端口转发
netsh interface portproxy delete v4tov4 listenport=8000 listenaddress=0.0.0.0 2>$null
netsh interface portproxy add v4tov4 listenport=8000 listenaddress=0.0.0.0 connectport=8000 connectaddress=$wslIp

# 放行 Windows 入站防火墙 TCP 8000（只需执行一次）
netsh advfirewall firewall add rule name="Bonsai 8000" dir=in action=allow protocol=TCP localport=8000
```

### 3. Cloudflare Tunnel 两种落地方案（零成本临时方案 vs 自有域名永久方案）

首先需区分 Cloudflare 的三种常见域名，避免选型误区：

| 域名形态 | 代表格式 | 费用 | 能否当 Tunnel 入口？ | 生命周期与特点 |
| :--- | :--- | :---: | :---: | :--- |
| **Workers / Pages 免费域** | `*.workers.dev` / `*.pages.dev` | 免费 | **否** | 无独立 DNS Zone，无法挂载内网隧道的 `CNAME` 记录。 |
| **Quick Tunnel 临时域名** | `https://xxxx.trycloudflare.com` | **完全免费、免账号** | **是（按需随开随用）** | **在 `cf-quick` 进程 / WSL / 电脑不重启的前提下持续有效**（短时网络波动会自动重连）；一旦关闭隧道、重启 WSL 或电脑，再开会分配新随机域名，且官方不提供长期 SLA。 |
| **Named Tunnel 固定域名** | `https://bonsai.yourdomain.com` | 仅需 1 个自有域名（如首年约 \$0.99 的 `.xyz`） | **是（永久固定推荐）** | 托管进 Cloudflare DNS 后隧道永久免费不限流量，支持 `systemd` 自启与 Cloudflare Access 二次身份拦截。 |

#### 零成本 Quick Tunnel 安全落地（强制 `401` 门禁）

为防止无鉴权接口意外暴露到公网，推荐编写强制校验鉴权的 `$HOME/bonsai-infra/start_cf_quick.sh` 与 `$HOME/bonsai-infra/stop_cf_quick.sh`：

- 必须使用 `--protocol http2`（规避家用宽带或代理对 UDP/QUIC 7844 端口的阻断）。
- **硬性安全门禁**：脚本先无密钥探测 `http://127.0.0.1:8000/v1/models`，**必须收到 `401` 才允许拉起隧道**；若无鉴权直接返回 `200` 则拒绝启动。

```bash file="start_cf_quick.sh"
#!/bin/bash
# Cloudflare Quick Tunnel 安全启动脚本（内置未鉴权 401 强制门禁）
INFRA_DIR="$HOME/bonsai-infra"
KEY_FILE="$INFRA_DIR/.api_key"
CLOUDFLARED="${CLOUDFLARED:-$HOME/.local/bin/cloudflared}"
LOG_FILE="/tmp/cf_quick.log"

if [ ! -x "$CLOUDFLARED" ] || [ ! -s "$KEY_FILE" ]; then
  echo "❌ 缺少 cloudflared 或 $KEY_FILE，拒绝启动公网隧道。"
  exit 1
fi

API_KEY=$(tr -d '\r\n' < "$KEY_FILE")
UNAUTH_CODE=$(curl -s -o /dev/null -w "%{http_code}" --max-time 3 http://127.0.0.1:8000/v1/models 2>/dev/null || echo "000")
if [ "$UNAUTH_CODE" != "401" ]; then
  echo "❌ 安全拦截：127.0.0.1:8000 未处于 401 鉴权状态（当前 HTTP=$UNAUTH_CODE），已拒绝暴露公网！"
  exit 1
fi

AUTH_CODE=$(curl -s -o /dev/null -w "%{http_code}" --max-time 3 -H "Authorization: Bearer ${API_KEY}" http://127.0.0.1:8000/v1/models 2>/dev/null || echo "000")
if [ "$AUTH_CODE" != "200" ]; then
  echo "❌ API Key 校验失败（HTTP=$AUTH_CODE），已中止。"
  exit 1
fi

tmux kill-session -t cf-quick 2>/dev/null || true
rm -f "$LOG_FILE"
tmux new-session -d -s cf-quick "bash -lc '$CLOUDFLARED tunnel --protocol http2 --url http://127.0.0.1:8000 2>&1 | tee $LOG_FILE'"

for _ in $(seq 1 40); do
  URL=$(grep -oE 'https://[a-zA-Z0-9-]+\.trycloudflare\.com' "$LOG_FILE" 2>/dev/null | head -n 1 || true)
  REG=$(grep -E 'Registered tunnel connection' "$LOG_FILE" 2>/dev/null | head -n 1 || true)
  if [ -n "$URL" ] && [ -n "$REG" ]; then
    echo "✅ 临时公网 Base URL: ${URL}/v1"
    echo "   可选模型: bonsai-2-9b / bonsai-2.5-27b（已强制校验 API Key）"
    echo "⚠️ 用完请运行 stop_cf_quick.sh（bonsai-cf-stop）收回公网入口。"
    exit 0
  fi
  sleep 1
done

echo "❌ 40 秒内未能完成隧道注册，请查看 $LOG_FILE"
tmux kill-session -t cf-quick 2>/dev/null || true
exit 1
```

```bash file="stop_cf_quick.sh"
#!/bin/bash
tmux kill-session -t cf-quick 2>/dev/null || true
rm -f /tmp/cf_quick.log
echo "✅ Cloudflare 临时隧道已关闭（本地与 Tailscale 服务保持运行）。"
```

> [!NOTE]
> **Cloudflare 免费版边界提示**：单次 HTTP 请求体上限 **100 MB**（发送几 MB~几十 MB 图片给 Bonsai 绰绰有余，但不适合传 GB 级压缩包）；无任何字节回传超过 **100 秒** 会触发断连，因此务必保留前文为 9B 配置的 `--reasoning-budget 2048` 避免长时间思考不输出。

### 4. Tailscale 方案、移动端 VPN 冲突与双线分工

若使用 Tailscale 官方 HTTPS（自动签发 Let's Encrypt 证书满足 iOS ATS 强制 HTTPS 要求），可在节点执行：

```bash
tailscale serve --bg 8000
```

针对 iOS 系统 `NetworkExtension` 仅允许单个 `Personal VPN` 激活导致手机代理与官方 Tailscale App 互斥的问题，结合 Cloudflare Tunnel 可形成最优工程分工：

| 接入场景 | 推荐 Base URL | 客户端动作 | 底层原理说明 |
| :--- | :--- | :--- | :--- |
| **家中同局域网 Wi-Fi** | `http://192.168.1.x:8000/v1` | 关闭代理直连 | 避开路由器 **NAT Hairpinning（发卡弯）丢包** 与 **iOS `mDNSResponder` DNS 抢答 `NXDOMAIN`**，毫秒级极速传大图。 |
| **外出 4G/5G（追求极速与零冲突）** | **Cloudflare Tunnel**<br>`https://xxxx.trycloudflare.com/v1` 或自有域名 | 手机代理可常开、**无需开 Tailscale** | 经 Cloudflare 边缘走 HTTP/2 长连接，彻底绕开 UDP 打洞与海外公共 DERP 拥堵。 |
| **外出内网组网兜底** | **Tailscale HTTPS**<br>`https://<WSL_NODE>.<YOUR_TAILNET>.ts.net/v1` | 代理内置 WireGuard 节点或 Tailscale App | 走 WireGuard 隧道直连（若内网设备传 GB 级文件可用 LocalSend / Taildrop）。 |

### 5. 关键避坑：Tailscale 重复守护进程与 DERP 中继导致大图“假死断网”

跨机部署 Tailscale 时，以下两个网络细节极易被忽略：

1. **禁止 Windows 宿主机与 WSL2 同时运行两个独立 Tailscale 客户端**：两者在同一台物理机争抢本地网关路由与 UDP 打洞端口，容易引发环路或掉线。确定唯一入口即可（例如只开单个节点或配合 `networkingMode=mirrored`）。
2. **警惕代理 TUN 与 `DERP relay` 退化**：
   - 执行 `tailscale status` 查看对端连接状态：正常直连显示 `direct <IP:Port>`；若代理全局 TUN 劫持 UDP 打洞包，状态会退化为 **`relay "hkg"` / `relay "..."`（DERP 中继服务器绕行，RTT 常见 300~400 ms）**。
   - **典型症状**：纯文本短对话正常（`HTTP 200`）；一旦发送几 MB 的 Base64 图片给 `bonsai-2-9b`，请求体在 400 ms 高延迟与中继拥堵下极易在上传半途卡死超时，前端弹出“网络错误 / 生成失败”。
   - **最优对策**：外出需要高频传图片时，直接切换使用前文的 **Cloudflare Tunnel（`bonsai-cf` / 固定域名）**；实测 4,000+ 视觉 token 图文请求可稳定秒过。

---

## 九、 跨机迁移与常见故障排查速查表

| 故障现象 | 根本原因 | 标准解决方案 |
| :--- | :--- | :--- |
| 报错 `unknown tensor type PQ2_0/PTQ1_0` 或输出乱码 | 使用了原版 `llama.cpp` / Ollama / 错误后端 | 换用 `PrismML-Eng/llama.cpp` Releases 中的 `llama-prism` 二进制包（推荐 `b12232+`）。 |
| 27B Prefill 只有 30~40 tok/s 且日志出现 `converting K and V to f16` | KV Cache 设为了 `pq2_0m`，当前预编译包缺少其 FlashAttention 向量核 | 将 27B 的 `-ctk / -ctv` 改为 **`q4_0`**（Prefill 恢复至 110~160+ tok/s）。 |
| 连续发送图片给 9B 时后端崩溃退出 | 加载了存在缺陷的 `mmproj-BF16.gguf` | 替换为 **`Ternary-Bonsai-2-9B-mmproj-Q8_0.gguf`**。 |
| 9B 简单问候思考上千字后前端断开报网络错误 | 未限制 9B 思考预算，长时间无正文返回触发客户端超时 | 配置 **`--reasoning-budget 2048`** 及 `--reasoning-budget-message`。 |
| 客户端请求 27B 直接返回 **HTTP 500** | 客户端发送了模型不支持的 `reasoning_effort`（如 `low` / `high`） | 加入 **`--reasoning-effort-allow medium,xhigh --reasoning-effort-fallback medium`**。 |
| 开启 `--api-key-file` 后菜单启动一直卡在等待就绪，或客户端报 `401` | 探测脚本未携带 `Authorization: Bearer` 请求头，或客户端仍填着旧密钥 | 菜单脚本 `wait_for_ready` 同步读取 `.api_key`；客户端统一更换为 `.api_key` 中的新密钥。 |
| 8 GB 显卡加载 27B 报 `CUDA error: out of memory` | 并发槽位未设 `-np 1`，或 Windows 桌面软件占用了 1~2 GB 显存 | 确认 `-np 1`，用 `nvidia-smi` 排查并暂停动态壁纸 / 远控 / NVIDIA Overlay。 |
| Tailscale 外网发图片上传半途报网络中断，纯文本正常 | Tailscale 退化为高延迟 DERP `relay` 中继导致多 MB Base64 请求卡死 | 改用 **`cloudflared`（`--protocol http2`）** 隧道承载外网图文请求；回家切回局域网直连。 |
| 老旧客户端连接时报空响应或首字超时 | 客户端无法识别 `delta.reasoning_content` | 仅针对老旧客户端追加 `--reasoning-format none` 将思考流并入正文输出。 |
