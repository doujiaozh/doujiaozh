<div align="center">

# OMNIMATRIX

### 从模拟硅片到渲染银幕的六系统能力矩阵

**RISC-V-Emu / Z-OS / MiniDB / TinyGPT-C / DataIntelligencePipeline / AutoCinema**

[![Owner](https://img.shields.io/badge/owner-doujiaozh-0d1117?style=flat-square&logo=github&logoColor=white)](https://github.com/doujiaozh)
[![Repositories](https://img.shields.io/badge/repositories-6-0d1117?style=flat-square)](https://github.com/doujiaozh?tab=repositories)
[![Verification](https://img.shields.io/badge/verified-2026.11.27-238636?style=flat-square)](https://github.com/doujiaozh/OmniMatrix)
[![License](https://img.shields.io/badge/docs-MIT-0d1117?style=flat-square)](https://github.com/doujiaozh/OmniMatrix/blob/main/LICENSE)

`L0` 指令模拟 · `L1` 裸机内核 · `L2` 存储与推理 · `L3` 集成与呈现

**doujiaozh / 个人技术主页** · 与 [OmniMatrix](https://github.com/doujiaozh/OmniMatrix) 聚合仓库同步

</div>

---

## 00 / Manifesto

一条链只能证明顺序，一张矩阵才能证明耦合。

OmniMatrix 把六个独立系统放进同一张能力图。RISC-V-Emu 负责指令级执行边界，Z-OS 负责特权级与地址空间，MiniDB 负责把写入变成可恢复的状态，TinyGPT-C 负责把矩阵乘法压进 AVX2 的 256 位通道，DataIntelligencePipeline 负责让存储、推理与模拟器在同一份数据上互证，AutoCinema 负责把结果推向可观看的出口。

这张图不追求把六个项目塞进同一个 bootloader。它追求的是另一件事：每个项目都能被另一个项目验证，每个数字都能被另一台机器复现，每条链接都能落到真实代码。

---

## 01 / Architecture

```mermaid
flowchart TB
    subgraph L0["L0 / HARDWARE AND ISA"]
        direction LR
        RVE["RISC-V-Emu<br/>RV32IMA_Zicsr<br/>SV32 MMU / UART / CLINT"]
        X86["x86_64 BARE METAL<br/>BIOS / PCI / ATA PIO / e1000"]
    end

    subgraph L1["L1 / OPERATING SYSTEM"]
        ZOS["Z-OS 1.3.0 Isolation<br/>long mode / 4-level paging<br/>ring-3 / VFS / TCP-IP / GUI"]
    end

    subgraph L2["L2 / STORAGE AND INFERENCE"]
        direction LR
        MDB["MiniDB<br/>skip list / WAL / SSTable<br/>bloom filter / L0-L3 compaction"]
        TGC["TinyGPT-C<br/>GPT-2 in C11 / FP16 weights<br/>AVX2 / FMA / F16C / KV cache"]
    end

    subgraph L3["L3 / INTEGRATION AND PRESENTATION"]
        direction LR
        DIP["DataIntelligencePipeline<br/>C++ bridge / ECALL 1024<br/>deterministic 125-byte payload"]
        AC["AutoCinema<br/>NumPy / OpenCV / moviepy<br/>90 s / 1080p / 120 BPM"]
    end

    X86 -- "BIOS / long mode / MMIO" --> ZOS
    RVE -- "guest ECALL 1024" --> DIP
    MDB -- "C ABI / db_get / db_put" --> DIP
    TGC -- "C ABI / tgpt_forward" --> DIP
    ZOS -- "ring-3 ABI / CPUID gate" --> TGC
    DIP -. "render contract / roadmap" .-> AC
```

**判读规则**

- 实线表示已实现的代码级调用或二进制接口。
- 虚线表示数据契约或路线图，不代表现有调用。
- 分层表示能力归属，不是单一启动链。Z-OS 目标 x86_64，RISC-V-Emu 承载 RV32 guest，二者构成双基底。

**真正的耦合点**

闭环发生在 L3。MiniDB 保存提示词，TinyGPT-C 在同一进程内完成推理，结果写回 MiniDB，RISC-V-Emu 中的 guest 再通过 ECALL 1024 从同一数据库读回。Z-OS 从另一侧提供内核级证据：分页、ring-3、系统调用与网络栈都能在 QEMU 中由 441 项检查逐条断言。

---

## 02 / The Six Systems

### 01 RISC-V-Emu

`L0 HARDWARE AND ISA` `C11` `ZERO RUNTIME` `11/11 PASS`

指令级基底。用 C11 从指令编码层实现 RV32IMA_Zicsr，没有模拟框架，没有运行时依赖。取指、译码、执行、地址转换、MMIO 与 trap 都是显式状态机。

- **RV32IMA_Zicsr**：32 个通用寄存器、M 扩展乘除法、A 扩展 LR.W/SC.W、六种 CSR 指令、M/U 特权级、ECALL/EBREAK/MRET。
- **SV32 MMU**：两级页表、4 KiB 页与 4 MiB 大页、V/R/W/X/U 权限检查、A/D 位硬件更新、指令/加载/存储缺页，对应 mcause 12/13/15。
- **MMIO 与外设**：0x10000000 UART、0x02000000 CLINT；mtime 每条退休指令加一，定时器中断完全可复现。
- **可观测性**：单步跟踪、指令统计、trap 统计、最大步数保护；11 个 guest 二进制覆盖 ISA、M/A、CSR、UART、timer、SV32 与 guard。
- **边界**：RV32IMA_Zicsr 单核模型，无 TLB，M-mode 地址不翻译，未实现 MPRV。

[Repository](https://github.com/doujiaozh/RISC-V-Emu) · [Test Harness](https://github.com/doujiaozh/RISC-V-Emu/blob/main/tests/run_tests.py)

### 02 Z-OS

`L1 OPERATING SYSTEM` `C + NASM` `x86_64` `441/441 PASS`

BIOS 两阶段引导进入 long mode 的 x86_64 裸机内核。1.3.0 代号 Isolation。它不是 Linux 的替代品，而是把隔离、调度、存储、网络与图形逐层做成可验证的工程基座。

- **MMU 与隔离**：4 级页表、每进程 PML4、共享内核高半区、完整 W^X（零 RWX 页）、SMEP/SMAP、堆 KASLR、ring-3 ELF64 进程。
- **调度与 POSIX 原语**：抢占式内核线程、时间片用户进程、fork 续点、阻塞 wait、信号、凭据、描述符表、select 与非阻塞 socket。
- **存储与网络**：ATA PIO、持久化 ZFS 镜像、VFS/ramfs；e1000、ARP/IPv4/ICMP/UDP/TCP/DHCP/DNS/HTTP 与 socket 系统调用。
- **图形**：800x600x32 framebuffer、compositor、窗口管理、8x16 点阵字体、PS/2 鼠标、桌面 shell。
- **验证**：441 项内核自检全通过；boot、storage、network、tcp、internet、platform、hardening、desktop 分阶段 QEMU 断言。
- **边界**：开发质量，不是生产系统；KPTI、内核镜像 KASLR、SMP、POSIX ABI、按需分页、动态链接仍在路线图。

[Repository](https://github.com/doujiaozh/Z-OS) · [Verification Ledger](https://github.com/doujiaozh/Z-OS/blob/main/docs/VERIFICATION.md)

### 03 MiniDB

`L2 STORAGE` `C++17` `LSM` `225,151 gets/s`

Windows 7 上从零实现的持久化 KV 引擎。C++17 核心，C API 对外，6379 端口提供 RESP2 服务。

- **LSM 压缩**：跳表 memtable 冻结为 L0 SSTable；L0 允许键范围重叠，L1 到 L3 全局有序且不重叠；按层容量触发归并，墓碑只在最底层回收。
- **WAL 与恢复**：长度、CRC32、序号、类型、键、值逐条追加；截断尾部直接丢弃；清单驱动层级重建，未被引用的 SSTable 视为残留。
- **读路径**：memtable 到 immutable，再到 L0 新文件优先；L1 以上按最小键二分定位；每个 SSTable 先过布隆过滤器，再块索引二分，再块内偏移二分。
- **网络与事务**：固定线程池、RESP2、MULTI/EXEC/DISCARD、流水线与半包重组、二进制安全批量字符串、连接级事务隔离。
- **实测**：64 KiB memtable 5,180 ops/s；4 MiB memtable 212,734 ops/s；重开读 225,151 gets/s；16 并发网络 2,962 与 23,848 ops/s。
- **边界**：单进程写、无 WATCH/键过期/SCAN/主从复制、RESP2 而非 RESP3。

[Repository](https://github.com/doujiaozh/MiniDB) · [Verification Notes](https://github.com/doujiaozh/MiniDB/blob/main/README.md)

### 04 TinyGPT-C

`L2 INFERENCE` `C11` `AVX2` `4.63x`

纯 C11 的 GPT-2 推理引擎。没有 PyTorch、TensorFlow、BLAS 或任何深度学习运行时。

- **模型**：distilgpt2，6 层、12 头、768 维、1024 上下文、50,257 词表、约 82M 参数。
- **AVX2 加速**：AVX2/FMA/F16C 向量化、FP16 权重、[输出, 输入] 转置布局、按头 OpenMP；激活、LayerNorm、Softmax、残差保持 FP32。
- **KV Cache**：自回归解码只重算当前 token；top-k、top-p、贪心、温度、种子均可控。
- **一致性**：48 token 采样序列与标量基线逐 id 一致；16 步贪心与 transformers 4.44.0 + PyTorch 2.2.1 逐 id 一致。
- **Z-OS 集成**：CPUID/XGETBV 门控的 AVX2 自检 ELF，9,032 字节，SHA-256 为 b349f3666affcb28d0c606701dbae160d5d3b24bfd2c4cd8d7cba44ba70ca031；内核未开 XSAVE 时自动走标量分支。
- **边界**：CPU 推理，模型权重不随仓库分发。

[Repository](https://github.com/doujiaozh/TinyGPT-C) · [Verification Ledger](https://github.com/doujiaozh/TinyGPT-C/blob/main/VERIFICATION.md)

### 05 DataIntelligencePipeline

`L3 INTEGRATION` `C++17 + RV32` `9/9 PASS` `125 B`

把三个独立系统接成一条可字节级复现的数据链。桥接层不通过 shell 传递提示词，而是直接调用 C API。

- **Stage 1**：从 MiniDB 读 `pipeline:prompt`；首次运行写入默认提示词。
- **Stage 2**：同进程调用 TinyGPT-C，生成 24 token，输出 125 字节。
- **Stage 3**：写入 `pipeline:ai_result` 与 `pipeline:ai_meta`，执行 flush、close、回读校验。
- **Stage 4**：启动 RISC-V-Emu，guest 通过 ECALL 1024 打开同一 MiniDB 路径读取结果；guest 输出与导出文件逐字节一致。
- **ECALL 1024 ABI**：a7 为 1024，a0 为 key 指针，a1 为 key 长度 1 到 255，a2 为目标地址，a3 为容量 1 到 4096；返回长度或 -1/-2/-3；不向 guest 暴露主机指针。
- **证据**：9/9 检查通过；payload 125 字节，SHA-256 为 aa73b011f624d0bf9d4fdba99a351a138892f47dcb90688028d4a44703929812，FNV-1a 为 b475b9740a97810d；连续两次运行逐字节一致，guest 退出码 0。
- **边界**：固定 24 token 演示；327 MB 权重外置；Windows、MinGW 与 RISC-V GCC 工具链。

[Repository](https://github.com/doujiaozh/DataIntelligencePipeline) · [Verification Script](https://github.com/doujiaozh/DataIntelligencePipeline/blob/main/scripts/verify.py)

### 06 AutoCinema

`L3 PRESENTATION` `Python` `90 s` `1080p`

程序化电影引擎。输入一个照片与片段目录，输出 90 秒、120 BPM、180 拍的成片。

- **节拍锁定**：54 个剪辑点量化到 0.125 秒，全部落在鼓点上；5 幕结构，3.00 秒 drop。
- **视觉系统**：RGB 平面分离、带状位移、扫描线、镜头径向 warp、显著性伪 3D 视差、动态字体、文字遮罩、青橙调色、辉光、颗粒、暗角、漏光、方向模糊。
- **音频系统**：NumPy 加法合成 heartbeat、kick、snare、hats、bass、arp、pad、choir、wind、risers 与 impacts。
- **成片规格**：1920x1080、30 fps、90.02 秒（目标 90.00）、H.264 11,799 kb/s、AAC 216 kb/s（目标 256k）、2.35:1、135,279,658 字节。
- **验证矩阵**：时长、分辨率、流、解码扫描、信箱几何、调色符号、效果单测、节拍网格、剪辑与鼓点相关性、音频余量。
- **边界**：依赖本地素材与系统字体；90 秒 1080p 渲染是计算密集型任务，不是云端服务。

[Repository](https://github.com/doujiaozh/AutoCinema) · [Engine Notes](https://github.com/doujiaozh/AutoCinema/blob/main/README.md)

---

## 03 / Performance Ledger

| 系统 | 工作负载 | 实测 | 条件 | 结果类型 |
| --- | --- | --- | --- | --- |
| Z-OS | 内核自检 | 441 / 441 | QEMU 7.0.0 / 256 MiB | PASS |
| Z-OS | 引导镜像 | 1,474,560 B | 1.44 MiB floppy / 32-sector stage2 | PASS |
| MiniDB | 10k 随机读写 / 64 KiB memtable | 5,180 ops/s | 13 次刷盘 / 4 次压缩 | PASS |
| MiniDB | 10k 随机读写 / 4 MiB memtable | 212,734 ops/s | 同一负载 | PASS |
| MiniDB | 重开读 10k + 2k 扫描 | 225,151 gets/s | 零误差 | PASS |
| MiniDB | 16 并发 / 10k 混合 / 64 KiB | 2,962 ops/s | L0=2 / L1=1 / CHECK OK | PASS |
| MiniDB | 16 并发 / 10k 混合 / 1 MiB | 23,848 ops/s | 同一负载 | PASS |
| MiniDB | 4 写 + 4 读并发 | 90,000 ops | 零撕裂读 / 零跨键污染 | PASS |
| TinyGPT-C | 标量基线 / 48 token | 3.321 s / 14.45 tok/s | i5-7400 / Win7 SP1 | BASELINE |
| TinyGPT-C | AVX2 + OpenMP + FP16 / 48 token | 0.717 s / 66.95 tok/s | 同一机器 | SPEEDUP 4.63x |
| TinyGPT-C | logits 内核 | 6.1 ms / 约 12.6 GB/s | 77 MB FP16 权重读取 | PASS |
| RISC-V-Emu | guest 套件 | 11 / 11 | RV32IMA_Zicsr | PASS |
| RISC-V-Emu | SV32 / timer / UART | 90/2、100/1、47/0 指令/陷阱 | 确定性 mtime | PASS |
| DataIntelligencePipeline | 端到端 | 9 / 9 | 24 token / 两次运行 | PASS |
| AutoCinema | 主预告片渲染 | 90.02 s / 1920x1080 / 30 fps | H.264 11,799 kb/s / AAC 216 kb/s | PROBED |

测试环境并非同一台机器。Z-OS 为 QEMU 7.0.0 与 256 MiB 客户机；MiniDB 与 TinyGPT-C 为 Windows 7 SP1、Intel Core i5-7400、8 GB 单通道 DDR4-2400；AutoCinema 为本机 Python 3.11 渲染。跨系统数字不可直接横比，它们只证明各自的设计上限与回归基线。

---

## 04 / Integrity Ledger

### 4.1 Source Identity

| 项目 | 快照提交 | 提交日期 | 主语言 |
| --- | --- | --- | --- |
| RISC-V-Emu | `0af080c874e9e3a3c035de0bc3c670191c7f98a4` | 2026-11-27 | C11 |
| Z-OS | `35df9bdaf3964ce7bdd9cdfb2b0f12cdb63df97e` | 2026-11-27 | C + NASM |
| MiniDB | `73c64d846eec8b291a265eb4aad3a5b5408d959b` | 2026-11-27 | C++17 |
| TinyGPT-C | `43260b97a6001926a35a6b0489221091bbb2d1d0` | 2026-11-27 | C11 |
| DataIntelligencePipeline | `e9de59764754071a03b6a1df72c884143c2669af` | 2026-11-27 | C++17 + C |
| AutoCinema | `17004636761e8e8476104859686980ec2902fc75` | 2026-11-27 | Python |

快照固定于 2026-11-27 的提交树，分支后续推进不改变本账本。

### 4.2 Source Tree Checksums

| 项目 | `git archive` 字节 | SHA-256 |
| --- | --- | --- |
| RISC-V-Emu | 122,880 | `13f6ce67950206067c60db538e768d81eb713a0be096e0440dc46967b5961d8b` |
| Z-OS | 1,054,720 | `6808a69bad21420d098515203fd51da42072677a88ca286a95a7d1b4440ff2ba` |
| MiniDB | 256,000 | `94d336707a3d2f09663e170ea0df38c90c6c70dde051073fea93776485c2686b` |
| TinyGPT-C | 122,880 | `3e957472641367812feaf9b1a378dc9ac4faa371cb1a00e2e68da5308cf3ab61` |
| DataIntelligencePipeline | 1,935,360 | `4a5b7e9b4c0415e3f0ee1e290c101f861904697e31f0f6022fd7894b492042bf` |
| AutoCinema | 122,880 | `4d6b5982af6b58b6e4cdfe3437e61dedfeb3695ab26bad7ad7da4ffae1b7ab2a` |

哈希对象是 4.1 中固定的提交树，而不是当前工作区。`git archive` 忽略未跟踪文件与本地构建产物，因此可在任意机器上复现；构建出的 exe、dll、mp4 会随编译器、时间戳与并行任务变化，不作为跨机器常量。

子项目许可状态以各自仓库为准。OmniMatrix 聚合文档采用 MIT；未附 LICENSE 的仓库不自动授予再分发权利。

---

## 05 / End-to-End Evidence

| 阶段 | 动作 | 接口 | 记录 |
| --- | --- | --- | --- |
| 1 | 读取提示词 | `db_get` / `pipeline:prompt` | `STAGE=1 STATUS=OK SOURCE=stored` |
| 2 | 模型推理 | `tgpt_forward` / 24 token | `STAGE=2 STATUS=OK ENGINE=TinyGPT-C BYTES=125` |
| 3 | 写回结果 | `db_put` / `pipeline:ai_result` | `STAGE=3 STATUS=OK VERIFIED=yes` |
| 4 | guest 读回 | `ECALL 1024` | `STAGE=4 STATUS=OK EXIT_CODE=0 MATCH=yes` |

| 指标 | 值 |
| --- | --- |
| payload 字节 | 125 |
| payload SHA-256 | `aa73b011f624d0bf9d4fdba99a351a138892f47dcb90688028d4a44703929812` |
| payload FNV-1a | `b475b9740a97810d` |
| 连续运行 | 2 次逐字节一致 |
| guest 退出码 | 0 |

这条链证明的不是模型会说话，而是数据在三个运行时之间没有失真。

---

## 06 / Quick Start

| 系统 | 工具链 | 构建 | 验证 |
| --- | --- | --- | --- |
| RISC-V-Emu | C11 + PowerShell | `.\build.ps1` | `python tests\run_tests.py` |
| Z-OS | NASM + Clang/LLD + QEMU | `python tools/build.py` | `python tools/verify.py all` |
| MiniDB | MinGW-w64 GCC 8.1 | `build.bat` | `build\test_levels.exe` |
| TinyGPT-C | GCC 8+ / AVX2 CPU | `mingw32-make` | `mingw32-make test` |
| DataIntelligencePipeline | MinGW + RISC-V GCC 14.2 | `pwsh -NoProfile -File scripts\build.ps1` | `python scripts\verify.py` |
| AutoCinema | Python 3.11 + ffmpeg | `python epic_cinema.py` | 内置 `RESULT: PASS` 或 `RESULT: FAIL` |

---

## 07 / Boundaries

- Z-OS 是工程基座，不是生产系统。SMP、POSIX ABI、按需分页、动态链接与用户态堆仍在路线图。
- MiniDB 是单进程写模型。WATCH、键过期、SCAN、主从复制与 RESP3 未实现。
- TinyGPT-C 只验证 distilgpt2 架构，CPU 推理，权重不随仓库分发。
- RISC-V-Emu 只实现 RV32IMA_Zicsr 单核模型，没有 TLB，M-mode 不做地址翻译。
- DataIntelligencePipeline 是固定 24 token 的确定性演示，不是通用推理服务。
- AutoCinema 依赖本地素材、系统字体与 ffmpeg，渲染成本随分辨率与时长线性上升。
- 六个仓库保持独立发布节奏。OmniMatrix 只负责聚合、交叉验证与叙事，不复制子项目源码。

---

## 08 / License

OmniMatrix 聚合文档与仓库内容采用 MIT。六个子项目分别维护自己的许可与发布节奏，使用前请阅读对应仓库的 LICENSE；未显式声明许可的仓库，默认保留全部权利。

<div align="center">
<sub>OMNIMATRIX / doujiaozh / 2026</sub>
</div>
