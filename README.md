# RTX2070显卡公版扩容至16G显存ai生视频能力测试

> 测试周期：2026-11-23 — 2026-12-18
> 测试机：RTX 2070（Turing TU106 / sm_75），显存由 8GB 改卡扩容至 16GB
> 本文所有「实测」数字均来自本机脚本、日志、遥测 CSV 与逐帧验收产物；社区/他人数据单独标注来源，不混为同一口径。

---

## 一、声明

**本文 100% 由 AI 生成。** 由 WorkBuddy（腾讯混元 Hy）在本机实测数据、一手脚本日志、Windows 事件日志、公开 GitHub 资料与用户质量反馈的基础上撰写、核对与排版；人类只提供目标、授权与纠错，没有撰写正文。

**如果看不懂，可以直接让其他 AI 照抄学习。** 把本文整篇（或本仓库 `README.md` 原文）复制给任意 AI 作为上下文，并附上「请解释／复现／按此配置给出命令」即可。为方便机器读取，全文遵守三条约定：

1. 所有参数、命令、路径、注册表键、哈希、耗时均以**代码块或表格**给出，不以截图传参；
2. 「已实测」「社区数据」「未验证／未执行」三类结论分开标注，AI 复制时请勿把推断改写成实测；
3. 关键结论附来源文件／章节名，便于其他 AI 交叉核对。

**边界与免责**：这是一份 AI 生成的实测记录，不是硬件改装、刷 VBIOS、改注册表或固件解锁的操作建议。改卡本身、固件级修改、电源态锁定都有硬件与稳定性风险，本文记录的是「这台机器上发生了什么」，读者自行判断是否复用。文中明确列出「本轮未做」的事项，请勿把「未做」读成「做过」。

---

## 二、Windows 电脑的硬件配置

### 2.1 扩容后只读登记（`16G-EXPANSION-REGISTRY.md`）

| 项 | 本机实测 | 说明 |
| :--- | :--- | :--- |
| GPU | NVIDIA GeForce RTX 2070 / TU106 / **sm_75 / 36 SM** | PCI ID `VEN_10DE&DEV_1F07&SUBSYS_12AD10DE&REV_A1`，型号未变 |
| 显存 | **16384 MiB**（nvidia-smi，已用 542 / 空闲 15624） | PyTorch 也报 `TOTAL_GB 16.0 / FREE_GB 14.95`，不是驱动层虚标 |
| 架构能力 | Turing，无原生 bf16 Tensor Core、无 FP8／FP4 硬件加速 | 扩容只改容量，不改架构 |
| VBIOS | `90.06.0b.00.01` | TechPowerUp 库记录为 2018-08-31 RTX 2070 FE **原厂 8GB BIOS**，本机从未刷写；容量靠改颗粒 + strap 识别 |
| 驱动 | 621.40 | GSP Firmware `N/A`（20 系无 GSP） |
| 功耗墙 | 当前 185.00 W / 上限 215.00 W | **未上调** |
| BAR1 | 256 MiB（用 2 / 空 254） | 仍是老值，ReBAR / Above 4G 未启用 |
| 主板 / BIOS | Micro-Star MS-7B23 / 1.80（2019-12-26） | `EnvFirmwareType=Legacy`，MBR，**无 EFI 系统分区、无可移动 FAT32 卷** |
| 系统 / 内存 | Windows 10 专业版 19045 / RAM 31.94 GB（空闲约 24–27 GB） | G 盘空闲 247.7 GB → 156.29 GB（12-18） |
| WMI 陷阱 | `Win32_VideoController.AdapterRAM = 4293918720`（约 4.0 GB） | 32 位字段截断，**不能**用它判断扩容是否成功 |

### 2.2 运行时与算力基准

- ComfyUI **0.46.0** / torch **2.10.0+cu130** / CUDA 13.0 / **2448 节点**；启动参数 `--cache-none --use-pytorch-cross-attention --reserve-vram 0.5 --disable-pinned-memory`，后续加 `--disable-dynamic-vram`。
- 另有 **tela v0.4.27 sm_75**（纯 C++/CUDA 引擎）、**WanGP v20.30 + MMGP**。
- `bench-2070-compute.py`（n=4096 GEMM，CUDA Event，4 次取中位）：**FP16 32.568 TFLOPS**、FP32 7.564、INT8 31.414 TOPS、显存拷贝代理 374.47 GB/s。
- 这个 32.568 与社区 `physicsdolphin/nv-uefi-unlocker` 作者在 RTX 2070 8GB 自测的「解锁前约 36 TFLOPS」同档，说明**扩容 + 锁 P0 没有改变张量核发射率**。社区「解锁后 60–63 TFLOPS」属**他人实测、固件级**，本机是 Legacy BIOS 且无 ESP，前置条件不具备，**未执行**（见 `2070-16G-TELA-BOUNDARY-REPORT.md` §二）。

**一句话**：这台机器是「16GB 显存的 Turing，算力仍被钳在原厂锁定态」。变大的是显存容量与稳定性，不是架构世代。

---

## 三、如何解决 TDR 问题

### 3.1 症状

改卡回来后，任务几乎都「**先出正确结果、后尾部复位**」：

```text
nvlddmkm 153: UCodeReset TDR occurred on GPUID:100
  → 约 30s 遥测空窗（驱动恢复）→ Display 4101 / Restarting TDR
  → 严重时 Kernel-Power 41 + EventLog 6008（掉电式整机重启，无蓝屏/minidump）
```

复位后必留坏 CUDA 上下文：同一 ComfyUI 进程内第二条任务 20 秒内报 `CUDA error: unknown error`。8G 时代累计 **23–24 次 `Kernel-Power 41`**；16G 改卡首轮 **23 次提交 / 21 次 TDR**。

### 3.2 先排除的假设（都实测过，别再绕）

| 假设 | 反证 |
| :--- | :--- |
| 驱动安装残留 | DDU 18.1.4.2 清洁安装 + 621.40 官方包重装 + 重启，仍 `UCodeReset` |
| WDDM/UVM 对大系统内存映射 | `bcdedit /set {current} removememory 16384` + 重启仍崩（已 `deletevalue` 还原） |
| 核心频率切换 / 降频 | `-lgc 1410,1410` 锁核成功仍崩；`-lmc 7001` 被驱动 `Not Supported` |
| GPU 空闲进省电态 | 持续 768² matmul keepalive 仍崩，且 keepalive 自身被打成 `cudaErrorIllegalAddress` |
| 功耗墙 / HAGS / 尖峰功耗 | 锁核后 175W 峰值照崩，锁 P0 后 52–183W 反而不崩 |
| 模型 / 权重格式 / 负载规模 | 1.6GB SD1.5（8 步）与 14.5GB H3 视频都触发；改后两者都稳 |
| 应用 CUDA 代码 bug | 结果像素正确；LTXV 与 8G 基线 **49/49 帧 framemd5 完全相同**；`nvlddmkm 153` 早于 ComfyUI 的 CUDA 异常 |
| 显存颗粒损坏 | 14GB 顺序分配写入测试通过；锁 P0 后 8GB+ 满载 10 分钟无错 |

### 3.3 定位：显存释放 + P-state 切换那一瞬

`telemetry-16g.ps1` 以 0.7s 采样 pstate / 核心与显存时钟 / 功耗 / 显存占用 / 利用率，改前 7 份遥测全部同一形态（`16G_TELEMETRY_KEEPALIVE2.csv`）：

```text
04:06:51.936  P2 1845 MHz 6801 MHz 182.99 W  3766 MiB  86 %
04:06:53.429  P2 1965 MHz 6801 MHz  53.36 W   694 MiB  67 %   ← 显存从 3766 掉回 694
04:06:54      nvlddmkm 153: UCodeReset TDR
（30s 遥测空窗 = 驱动恢复）→ 04:07:28 Reset / Restarting → 04:07:30 4101
```

改后 `P0LOCK` 遥测，**同样的显存释放，但 P-state / 显存时钟不再切换，复位消失**：

```text
04:14:54.259  P2 1830 MHz 6801 MHz 175.11 W  3626 MiB  82 %
04:14:55.773  P2 1965 MHz 6801 MHz  53.15 W   554 MiB  71 %
04:14:56.515  P2 1965 MHz 6801 MHz  53.22 W   554 MiB   0 %   ← 无复位、无遥测空窗
```

**结论**：`UCodeReset TDR` 是「显存释放瞬间的 P-state / 显存时钟切换」触发，不是算力不足、不是模型、不是驱动残留、也不是 CUDA 代码 bug。

### 3.4 解法（绕过，不是修复）

把 GPU 钉在高性能态。本机脚本 `probe-pstate-registry.ps1` 会遍历 `HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0000…0009`，按 `DriverDesc` 里含 `RTX 2070` 找到正确的类键，自动备份并写入，**避免硬编码 `NNNN` 编号**：

```powershell
powershell -File G:\ComfyUI\probe-pstate-registry.ps1            # 只读查看类键与当前值，并自动备份
powershell -File G:\ComfyUI\probe-pstate-registry.ps1 -Set       # 写 DisableDynamicPstate=1 (DWORD)
:: 然后重启；重启后再跑一次不带参数的脚本校验 DriverDesc 与值

:: 等价的手工写法（本机的类键恰好是 0002）：
reg export "HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0002" G:\ComfyUI\pstate-registry-backup.reg /y
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0002" /v DisableDynamicPstate /t REG_DWORD /d 1 /f
```

空闲态从 `P8 / 300 MHz / 405 MHz / 10.6 W` 变成 `P2 / 1965 MHz / 6801 MHz / 52.7 W`。

**验收**（`census-16g-events.ps1 -Minutes 19`，覆盖重启以来）：`nvlddmkm_153=0`、`Display_4101=0`、`KernelPower_41=0`、`EventLog_6008=0`、`BugCheck_1001=0`。同一 ComfyUI 进程连续 4 条任务零复位：SD1.5 ×2（各 10s）、LTXV 49 帧（2m00s）、H3 124 帧（**10m42s**）。后续在**非 ComfyUI** 的 tela CUDA 引擎上同样零事件。

### 3.5 代价、风险与回退

- 待机功耗 **10.6 W → 52.7–56.8 W**，P2 / 1965 MHz / 6801 MHz 常驻，待机温度约 44–48 °C；长期高电压/高温对改卡焊点与导热垫不友好。
- `DisableDynamicPstate` 是**驱动私有、NVIDIA 未文档化**的行为；驱动重装、DDU、换 PCIe 槽后 `Class\{...}\NNNN` 编号可能变化导致静默失效，需重新确认 `DriverDesc`。
- 这是**绕过（workaround）**，不是修 VBIOS 里的 16GB 时序表。要从「绕过」变「修复」需要改卡方/硬件侧配合，本轮未做。
- 回退：`powershell -File G:\ComfyUI\probe-pstate-registry.ps1 -Clear` 后重启，或 `reg import G:\ComfyUI\pstate-registry-backup.reg`。

### 3.6 多源资料（解释为何选这条路）

| 来源 | 关键内容 |
| :--- | :--- |
| [TechSpot 2026-05-15](https://www.techspot.com/community/topics/modder-creates-a-fully-working-16gb-rtx-3070-using-vram-from-a-dead-amd-gpu.297492/) | 16GB RTX 3070 改卡「黑屏发生在切换电源状态、退出负载时」；追到 BIOS 里 16GB 时序配置未完成；用 `DisableDynamicPstate` 强制 P0，代价待机约 70W |
| [Tom's Hardware 同题报道](https://www.tomshardware.com/uk/pc-components/gpus/fully-functional-rtx-3070-16gb-gets-frankensteined-into-existence-by-harvesting-dead-pcbs-and-rx-6800-xts-vram-chips-doubles-frame-rate-in-games-like-spider-man-2-at-4k-and-includes-switch-for-8gb-mode) | 独立媒体复述同一手材料：「memory timings set in BIOS were the underlying problem」 |
| [ComputerBase 原作者长帖](http://www.computerbase.de/forum/threads/nvidia-grafikkarten-deals-die-geforce-rtx-5000-guenstig-kaufen-inkl-fe-drop-tracker.2228191/post-31493435) | 逐档验证只有 P3（显存 5001 MHz）立刻黑屏，P0/P2/P4/P5 稳定；改时序 VBIOS 因 Falcon 签名校验失败 |
| [Overclock.net 锁 P0 帖](https://www.overclock.net/threads/forcing-graphics-card-to-use-p0-performance-state-using-registry-key.1794931/) | 类键路径、需重启、`nvidia-smi` 验证；驱动重装/换槽后编号可能变 |
| [Blur Busters KBOOST 指南](https://forums.blurbusters.com/viewtopic.php?t=11445) | `.reg` 写法、子键可能是 `0001`/`0002`、与「首选最大性能」的区别 |
| [valleyofdoom/PC-Tuning 文档](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/configure-nvidia.md) | `reg add ... DisableDynamicPstate`；指出 CUDA 负载下驱动会进 P2、显存仍可能降频 |
| [TechPowerUp VBIOS 库](https://www.techpowerup.com/vgabios/204549/nvidia-rtx2070-8192-180831) | `90.06.0B.00.01` 是 2018-08-31 RTX 2070 FE 原厂 8GB BIOS，`Memory Support` 只列 8 Gbit 颗粒 |
| [NVIDIA 论坛锁显存频率消 TDR](https://www.nvidia.com/en-us/geforce/forums/studio-drivers/39/593764/tdr-resets-issue-apparently-solved-for-me/) | 固定显存 8001 MHz、核心可变后 TDR 消失的旁证 |

**来源边界（必须保留）**：以上一手材料全部来自 **Ampere / RTX 3070 8GB→16GB** 改卡，没有「RTX 2070 Turing 16GB + UCodeReset」的一手帖；`UCodeReset` 的精确语义 NVIDIA 未公开文档化。本机 VBIOS 的 16GB 时序表是否与 3070 同型、坏的是否同样是 5001 MHz 档，**未实测，不作断言**。可确认的是本机现象与解法同构。

---

## 四、如何在 20 系显卡上使用 tela 架构（引用与致谢）

### 4.1 为什么需要「架构移植」

`tela`（上游 `sfumato-ai/tela`）是纯 C++20/CUDA 的音画同步生成引擎，**零 Python / ComfyUI 依赖**。官方构建面向 `sm_80/86/89/120`，依赖 Ampere+ 的 `mma.sync...bf16`、`cp.async`，20 系 Turing `sm_75` 没有对应 kernel image：

```text
上游 G:\tela\bin\tela.exe v0.5.20 doctor → RTX 2070 (sm_75) | untested
实跑 → qwen3vl_kernels.cu:570: no kernel image is available for execution on the device
```

社区的 Turing 移植包解决了这一层：用 Turing 原生 FP16/INT8 `mma.sync` 重写 FlashAttention / Spark 稀疏注意力 / W4A8 GEMM，**修复 Turing 黑图溢出**（DiT 45–50 层 hidden states 达 ±200000 超 FP16 65504，warp 级动态缩放，`amax > 16384` 才触发），并提供 `text=int4` 零 RAM mmap 流式、持久 prompt embedding 磁盘缓存、6 步视频 LoRA 离线折叠等低显存手段。

### 4.2 本机实际步骤（`2070-16G-TELA-BOUNDARY-REPORT.md` §三～§五）

1. 取 Windows 预编译包 `tela-v0.4.27-rtx20xx-sm75-win64-cuda12.8.zip`：**67,929,458 B**，SHA256 `34e169e0261d0dfd9569ab009258777a9a367ced1cca34a1daad610098b3d133`，`unzip -t` 全 OK，解压到 `G:\tela_sm75`，17 个成员齐全。
2. 复用 `G:\tela\bin` 已有的 `cudart64_12.dll` / `cublasLt64_12.dll` 与 `ffmpeg.exe` / `ffprobe.exe`；设置 `TELA_CACHE=G:\tela_sm75\_cache`、`TELA_MODELS=G:\ComfyUI\models`。**本步零新增权重下载。**
3. `tela.exe doctor`：

```text
sfumato tela 0.4.27 (abi v2)
gpu         RTX 2070 (sm_75) | 15.0 GB / 16.0 GB free | supported
residency   6GB 7/50 | 8GB 17/50 | 12GB 36/50 | 16GB 50/50 | 24GB 50/50
host        26.6 GB / 31.9 GB free RAM
models      G:\ComfyUI\models | 3 H3 checkpoints | text=ok vae_enc=ok ...
```

4. 离线量化出 INT4 单文件（零下载、**152.29s**）：

```bat
tela quantize --in minimax_h3_fl2va_pruned_int8_convrot.safetensors --format int4 --device 0
:: → G:\ComfyUI\models\diffusion_models\minimax-h3-fl2va-int4.safetensors  11,776,381,072 B
```

5. 渲染（首次 / 稳态同一配方，只差缓存是否命中）：

```bat
set "PATH=G:\tela\bin;G:\tela_sm75\bin;%PATH%"
set "TELA_CACHE=G:\tela_sm75\_cache"
set "TELA_MODELS=G:\ComfyUI\models"
"G:\tela_sm75\bin\tela.exe" render ^
  --checkpoint "G:\ComfyUI\models\diffusion_models\minimax-h3-fl2va-int4.safetensors" ^
  --quant dit=w4a8 --quant text=int4 --quant vae-video-dec=int8 ^
  --prompt "@G:\tela_sm75\beach_prompt.txt" ^
  --width 640 --height 384 --frames 124 --seed 42 ^
  --knots 1.0,0.972973,0.923077,0.8,0.571429,0.333333,0.0 ^
  --lora none --spark on --audio generate --vram-budget auto --preview off --crf 12
```

6. **决定性证据**（启动日志）：

```text
w4a4 self-contained (11.8 GB · loaded in 22.67 s)
dit_load budget_mib=14545 refiner=pinned resident=50/50
  heap_mapped_mib=9856.0 heap_used_mib=9856.0 checkpoint_tail_bytes=0
gpu        RTX 2070 (sm_75, 17.2 GB) | int4.w4a8.mma_int8.mma_int8
attention  Spark fidelity | top-k 20 % | 2 dense steps
[tela:perf] ... streamed_blocks=0/50 heap_parks=0 text_evictions=1
```

`resident=50/50` + `streamed_blocks=0/50` + `checkpoint_tail_bytes=0` 证明 **50 个 DiT 块全常驻、零权重流送**——这是 8G 时代（17/50）做不到的边界。Spark 注意力在 sm_75 上可用，也修正了上游 issue #365 在 Tesla T4 上「Spark 不可用、必须 `--spark off`」的结论（那是上游构建，本移植重写了 Turing spark kernel）。

7. **首次与稳态必须分开报**：首次 `1221.7s`（DiT 71.1 · encode 1138.6 · decode 11.5），93% 是 `text=int4` 一次性打包 25.9GB INT8 文本编码器为 14.92GB `w4g32` 缓存；同提示词缓存命中态第二次 **73.2s**（DiT 61.4 · encode 0.0 · decode 11.4），这才是稳态吞吐。同题 ComfyUI H3 基线 8G `8m43s` / 16G+P0 锁 `10m42s`，稳态约 **8.8×**，但这是**换引擎 + 换权重驻留方式**，不是「同一模型快 8.8 倍」。

### 4.3 引用的文章／帖子链接

| 链接 | 本文引用了什么 |
| :--- | :--- |
| [sfumato-ai/tela](https://github.com/sfumato-ai/tela) | 上游引擎、Sfumato Source-Available Community License v1.0 |
| [wawo-123/tela-rtx20xx-sm75](https://github.com/wawo-123/tela-rtx20xx-sm75) | **Turing sm_75 移植 README**（支持表、低显存手段、80W 笔记本 RTX 2060 6GB 实测基准、提速手册），本文 §4.1 与配方主要来源 |
| [Windows 预编译包 release](https://github.com/wawo-123/tela-rtx20xx-sm75/releases/tag/v0.4.27-rtx20xx-sm75) | 本机实际使用的 `tela-v0.4.27-rtx20xx-sm75-win64-cuda12.8.zip` |
| [上游 PR #235 `feat(kernels): add Turing (sm_75) CUDA backend support`](https://github.com/sfumato-ai/tela/pull/235) | Turing PTX/MMA 回退、warp 级动态缩放、64 KiB opt-in SMEM 守卫；RTX 2060 6GB L0 kernel 验证 |
| [上游 issue #71](https://github.com/sfumato-ai/tela/issues/71) | sm_75 / Tesla T10 的 ptxas 指令矩阵与 13 个失败单元；维护者自述无 20 系实机 |
| [上游 issue #365](https://github.com/sfumato-ai/tela/issues/365) | sm_75 上端到端最完整的一手实测（Tesla T4 15.3GB）；Spark 不可用与 `--vram-budget 12gb` |
| [deepbeepmeep/WanGP#2156](https://github.com/deepbeepmeep/WanGP/issues/2156) | 唯一明确写 RTX 2070（Max-Q / cc 7.5 / 8GB）实机的 GitHub 帖子；Turing FP16 溢出与 2 的幂缩放解法，与 tela warp 缩放同源 |
| [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) | 固件级张量核解锁的社区资料（36 → 60–63 TFLOPS 为他人数据；本机 Legacy 无 ESP，未执行） |
| [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates) | `video_hunyuan_video_1.5_720p_i2v.json` 官方模板（§5 配方来源） |
| [ComfyUI 官方文档：MiniMax H3 视频生成](https://docs.comfy.org/zh/tutorials/video/minimax/minimax-h3) | H3 官方工作流与许可口径 |

**诚实边界**：定向核查结论是 **GitHub 上没有「拿 RTX 2070 实机跑 tela 并给出数据」的一手帖子**。README 支持表把 2070 列 ✅ 属推断；社区 sm_75 实测集中在 80W 笔记本 RTX 2060 6GB、Tesla T4、Tesla T10。本文 §4.2 的数据是**这台 2070 改卡机上首次的一手实机结果**，不是转述社区数字。

### 4.4 致谢

- **sfumato-ai 与 `tela` 上游维护者／贡献者**：提供纯 C++/CUDA 引擎与后续 Turing 后端合并；License 为 Sfumato Source-Available Community License v1.0（个人／爱好者／学术／符合门槛的小实体免费，超出需商业授权）。
- **GitHub 用户 `wawo-123`**：完成 `tela-rtx20xx-sm75` 移植、Windows 预编译包、Turing 黑图溢出修复与持久化 prompt 缓存，并向上游提交 [PR #235](https://github.com/sfumato-ai/tela/pull/235)。**没有这份移植，20 系无法开箱使用 tela。**
- **上游 [issue #71](https://github.com/sfumato-ai/tela/issues/71) 与 [issue #365](https://github.com/sfumato-ai/tela/issues/365) 的报告者与讨论者**：提供了 sm_75 的失败矩阵、编译要点与端到端耗时，让本文能区分「上游构建」与「社区移植」。
- **ComputerBase 原作者长帖、TechSpot / Tom's Hardware 报道、Overclock.net / Blur Busters / valleyofdoom 文档作者**：改卡时序表问题与 `DisableDynamicPstate` 绕过的线索来源，直接支撑 §3。
- **ComfyUI / Comfy-Org 与工作流模板维护者**、**MiniMax H3、HunyuanVideo 1.5、Qwen3-VL、Wan 系列、LTX 系列模型与工具作者**：本文所有实测都建立在这些开放权重与模板之上。
- 致谢仅表示**资料被引用与实机验证**，不代表上述任何人或项目为本文结论背书。

---

## 五、目前已经跑通的几个最高画质的模型（含生成时间）

**口径**：全部为本机一手实测；耗时是「从提交到出片」的墙钟时间，含模型加载与 VAE 解码；「原生」指该分辨率由模型采样产生，不是 RIFE/RealESRGAN 放大补的。

| # | 模型 / 配方 | 原生规格 | 生成耗时 | 产物与验收 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **HunyuanVideo 1.5 720p I2V + 1080p SR** | **1920×1072** / 24fps / 25f / 1.04s；基片 1280×720 | **40m07s**（20 步基片 15m37s，46.86 s/步；两个 4 步 SR 子采样各约 97.4 s/步） | `HY15_1080SR_NEWFRAME_1920x1080_25F.mp4`；边缘能量 3.64（简单放大）→ 4.02（原生 SR），约 +10.4% |
| 2 | **HunyuanVideo 1.5 720p 官方 20 步** | 1280×720 / 25f / 1.04s；cfg=6 / shift=7 / euler+simple | **18m22s** | `HY15_720P_1280x720_25F.mp4`；采样中 `15,671/16,384 MiB`、173.39W，贴上限但零 OOM/TDR；25/25 全帧网格干净 |
| 3 | **HunyuanVideo 1.5 5 段尾帧链式** | 1280×720 / 125f / **5.208s** | **1h31m22s**（5 段各约 18m06s） | `HY15_5SEC_20261218_BEACH5_CONCAT.mp4`；5/5 成功、零重试，`-c copy` 拼接；`diff_mean 3.021 / max 4.673`，接缝最大 4.972（1.61× 均值）属正常波动 |
| 4 | **MiniMax H3 + tela sm75 INT4 w4a8**（20 步足步数档） | 832×480 / 124f / 5.17s + AAC 32kHz 立体声 | **335.5s（5m36s）** | `TELA_HQ_H4_832x480_20STEP.mp4`；50/50 零流送；白比基尼、自然肤色、云层浪花细节完整；本引擎最高画质成片 |
| 5 | 同上，稳态最低档（6 步 `--knots`） | 640×384 / 124f / 5.17s | **73.2s** | 最快稳态；但「非蒸馏底模 + 蒸馏步数」，服装/提示词漂移，画质低于 #4 |
| 6 | **MiniMax H3 ComfyUI GGUF Q3_K_M + Q2_K TE**（16G + P0 锁基线） | 640×384 / 124f / 4 步 | **10m42s**（8G 原卡基线 8m43s） | `16G_ISO_P0LOCK_H3BASE.mp4`；§3.4 的连续 4 任务验收片；832×480/8步 30m47s，960×544/8步 36m30s |
| 7 | **Wan2.2 TI2V-5B（WanGP `ti2v_2_2`）** | 1280×704 / 121f / 30 步 / 5.041s | **29m35s**（8G 时 31m16s，16G 仅约 5% 提速） | `WANGP_BEACH_16G_720P.mp4`；与 8G 版 121/121 帧 MAD<1（0.5674），但人物仅约 74×214 px、近静态 |
| 8 | **WanGP `animate2_distilled`（角色图 + 驱动视频动作迁移）** | 65f / 10 步 | **7m10s** | `WANGP_ANIMATE2_65F.mp4`；本机迄今**脸最清楚、身份最一致**的一条 |
| 9 | Wan2.2 TI2V-5B fp16（ComfyUI 原生，8G 时代） | 832×480 / 49f / 20 步 | **2m42s** | 纯 fp16 dense 单模型路径，绕开 int8/GGUF/comfy_kitchen 硬挂路径 |

### 5.1 已被实测证伪的「加码」杠杆（同样重要）

| 尝试 | 结果 |
| :--- | :--- |
| HY1.5 官方原配 **50 步 / 121 帧** | tqdm `710.70 s/it` → 约 **9 小时 52 分**；跑满 240 分钟上限、20/50 步时 `/interrupt` 止损，无成片。教训：禁止用「步数×帧数」线性外推给超线性负载定上限，必须提交后读 tqdm `s/it` 重算 |
| HY1.5 **50 步 / 25 帧** | 41m25s（20 步的 2.25×），MAD 仅 2.96、同帧并排几乎重合 → **负收益** |
| HY1.5 480p `steps 12→20` | 5m42s → 8m03s（+41%），无实质画质提升 |
| `CLIPVisionEncode(crop=none)` | 负收益，但把「人物比例异常」根因钉死在采样能力而非裁剪 |
| ComfyUI H3 「加步数」 | 832×480 / 20 步 1h1m47s，边缘能量比 0.765、云层浪花沙粒被抹平 → 反而更差 |
| `comfy kitchen attention` 在 `GGUF Q3_K_M + 4step turbo` 上 | **1.50× 变慢**（只在 `*_pruned_int8_convrot` 组合上才约 1.75× 加速） |

### 5.2 画质阶梯（实测排序后的可复制结论）

**先给足步数 → 再抬分辨率 → 然后换高精度权重 → 最后做后期放大**。反过来（先抬分辨率、步数不变）已被证伪。当前最高画质母版是 #4（H3 tela 832×480/20 步，音画同步、335.5s），最高原生分辨率是 #1（1920×1072），最长可播放成片是 #3（5.208s）。

### 5.3 必须保留的边界

- 输出 #1 是 **1920×1072 而非 1920×1080**（纵向 −0.74%，H.264 宏块 16 对齐），不是几何压扁。
- **1080p SR 是生成式重绘，不是超分**：`HunyuanVideo15SuperResolution` 带 `noise_augmentation 0.7` + 8 步采样，表情/发型/人物大小与 720p 基片不完全一致，不能说「逐帧一致的更高分辨率版」。
- 换首图就换人物与服装（同 seed 换画布会改变 latent 噪声路径）；#1 用的是新生成的 16:9 首图，不是旧成片里那个人物的高清修复版。
- 最长成片 **5.21 秒**，不是 1 分钟；**不是韩舞**，也没有实现「参考图同一个人 + 大幅舞蹈 + 脸手不崩」这个最初目标。
- `RIFE VFI ×2 + RealESRGAN ×2` 后期能提升播放观感与有效清晰度，但放大的细节是插值/超分所得，**不是模型生成的**。

---

## 六、计算最低限度的 WorkBuddy 积分花销

### 6.1 先分清什么不花积分

**本机 GPU 采样、下载权重、跑 ComfyUI / tela / WanGP、遥测与逐帧验收，都不消耗 WorkBuddy 积分**（消耗的是本机电力、显存与墙钟时间）。积分只花在**智能体的模型往返**上：每一轮「读上下文 + 思考 + 调用工具 + 回复」都是一次计费调用。因此「积分花销」与「生成了多少小时视频」没有直接换算关系，只与 agent 的调度方式有关。

### 6.2 唯一可查的一手计费样本

会话日志里有 3 条 `model-usage` 记录带 `rawUsage.credit` 字段（模型 `hy4` / `hy4std`）：

| credit | prompt_tokens | 缓存命中 | 未命中 | completion_tokens |
| ---: | ---: | ---: | ---: | ---: |
| **6.93** | 175,323 | 145,408 | 29,915 | 2,507（其中 reasoning 2,378） |
| **1.60** | 223,239 | 222,848 | 391 | 19 |
| **1.05** | 139,149 | 139,008 | 141 | 40（其中 reasoning 18） |

**最低单次 = 1.05 积分**；即使 99.9% 提示词命中缓存、只输出 40 token 的「空转」往返，也要 1–2 积分。带新提示词与推理的往返约 7 积分。三条样本不足以拟合线性费率公式（代入第三组不自洽），所以**不编造单价公式**。

### 6.3 会话规模的可核实下界

对同一份会话日志做只读计数：

```text
providerData.stepSeq      max 5863 / unique 5837   ← 可识别的模型调用步数
type:function_call        6605
type:function_call_result 6594
type:message role=assistant 1983
type:reasoning            4171
模型分布（同一 step 会有多条记录）: hy4 15879 / minimax-m3-pay 3371 / hy4-flash-free 64
任务清单: 160 项（#1–#157 已完成，#158–#160 为本文）
```

按**已观测最低单次 1.05 积分**给每个调用步计价：

```text
5837 × 1.05 ≈ 6129 积分   ← 本会话可核实的下限（不含长输出/多模型差异，必然低估）
```

另一个独立口径：用户在 2026-11-25 复盘「等待期轮询浪费约 **300 积分**」，当时核实约 **700 次模型往返**（TaskOutput 102、远程 PowerShell 约 200、队列约 120、GPU/日志抓取约 135 + 诊断约 150），折合约 0.43 积分/往返。按此更保守口径：

```text
5837 × 0.43 ≈ 2510 积分   ← 绝对下限（口径来自不同时点/可能的免费档，不与 1.05 混用）
```

**结论：本次长周期测试的 WorkBuddy 积分下限约 2,500（最保守）～ 6,100 积分（按已观测最低单次）**，可信的「最低限度」取 **≈ 6,100 积分** 为本会话可核实下限。用户 2026-12-01 自述「大概消耗了 8000 积分」，与该下限同一量级（1.3×）；且那个数字停在 12-01，之后又继续了 17 天会话，所以**累计实际花销必然更高**——但账本接口不可查，不给确切值。

### 6.4 为什么花掉这么多、最低能压到多少

根因是**用高频 agent 轮询代替脚本内部阻塞等待**：长任务一跑就是几十分钟到数小时，期间反复抓日志、查队列、查 GPU、确认「服务是否还活着」，每次都触发一次计费往返，信息量却常为零。11-25 那次单是等待期就确认约 700 次往返 / 300 积分。

**理论最低做法**（已在本项目固化为原则）：把长任务封装成一键脚本，脚本内完成重启清 swap → 起服务 → 提交 → 内部轮询等待 → 取回成片 → 全项验收 → 写报告，agent **只读一次报告**；20s 心跳由本地脚本写日志，不产生模型往返。按此路径，需求、授权与结论往返只需几十次，即使按 1.05–6.93 的区间计价也只是**数百积分量级**，而不是数千。也就是说：**同样的成片成果，积分下限可以低一个数量级；8000 积分与成果不匹配，主要花在等待和反复确认上，不是花在 GPU 生成上。**

### 6.5 不确定性声明

- 无官方计费表、无账本查询接口；三条 `credit` 样本来自不同上下文长度与缓存命中率，不足以反推费率。
- 不同模型（`hy4` / `hy4-flash-free` / `minimax-m3-pay`）费率可能不同，日志里的 `credit` 只覆盖 `hy4std`。
- `stepSeq` 是会话内序号，可能不含所有后台/异步调用，因此 `5837` 本身也是**下界**。
- 跨会话、跨工作区的积分未计入；用户自述的 8000 积分按用户口径记录，未替其核实。
- 以上全部是**下限估算**，不是账单；不给「实际共花费 X 积分」这种无依据的精确数字。

---

## 附：本机一手资料索引（供其他 AI 核对）

| 文件 | 内容 |
| :--- | :--- |
| `16G-EXPANSION-REGISTRY.md` | 扩容后只读登记 |
| `16G-P0LOCK-ROOTCAUSE-REPORT.md` | TDR 根因、测试矩阵、遥测、回退 |
| `2070-16G-TELA-BOUNDARY-REPORT.md` | 算力基准、tela sm75 部署、INT4 量化、50/50 零流送 |
| `TELA-SM75-HIGHER-QUALITY-FEASIBILITY.md` | 20 步 / INT8 / 分辨率单变量画质档 |
| `HOW-TO-GET-HIGHER-QUALITY-VIDEO.md` | 画质阶梯与 §22–§29 全部实测（720p、5 秒链、1080p SR、拉宽诊断） |
| `CURRENT-16G-MODEL-CAPABILITY.md` | 模型能力 A/B/C/D 分级清单 |
| `GITHUB-2070-UNLOCK-RESEARCH.md` | GitHub 社区调研、tela 引用与致谢来源 |
| `ARTICLE-FACTCHECK.md` | 本文六部分逐条事实核实清单 |
