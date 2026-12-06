<div align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1000&color=00FF00&center=true&vCenter=true&width=800&lines=Initializing+OmniMatrix+Ecosystem...;Loading+L0-L3+Architecture...;Mounting+GhostGPU+%26+PureIME...;System+Verified.+Ready+for+Input." alt="Typing SVG" />
  </a>
</div>

<div align="center">
  <h3>⚡ 全栈底层极客 | 硬件描述 | 操作系统 | 数据库 | 推理引擎 ⚡</h3>
  <p><i>"一条链只能证明顺序，一张矩阵才能证明耦合。"</i></p>
  
  [![Owner](https://img.shields.io/badge/owner-doujiaozh-0d1117?style=for-the-badge&logo=github&logoColor=white)](https://github.com/doujiaozh)
  [![Repositories](https://img.shields.io/badge/repositories-8-0d1117?style=for-the-badge)](https://github.com/doujiaozh?tab=repositories)
  [![License](https://img.shields.io/badge/docs-MIT-00FF00?style=for-the-badge)](https://github.com/doujiaozh)
</div>

---

### 🔥 核心级武器 (Tier 0 Weapons)

<table align="center" style="border: none; background-color: #0D1117; border-radius: 10px; padding: 20px;">
  <tr>
    <td align="center" width="50%" style="border-right: 1px solid #30363D;">
      <h2>🎮 GhostGPU</h2>
      <p><b>凭空手搓的虚拟 GPU</b></p>
      <p>纯 RTL 硬件描述语言，无第三方源码。64 个并发 MAC 单元，跑通 8x8 矩阵乘法与三角形光栅化。</p>
      <img src="https://img.shields.io/badge/Verilog-RTL-FF003C?style=flat-square&logo=cpu" />
      <img src="https://img.shields.io/badge/Memory-110MB-00FF00?style=flat-square" />
      <br/><br/>
      <a href="https://github.com/doujiaozh/GhostGPU"><b>👉 View Code</b></a>
    </td>
    <td align="center" width="50%">
      <h2>⌨️ PureIME</h2>
      <p><b>极致微内核多模态输入法</b></p>
      <p>纯 C 语言，静态内存池零 malloc。支持键盘、语音、眼动、肌电、脑机、脚趾控制，覆盖 8 大平台。</p>
      <img src="https://img.shields.io/badge/Pure_C-No_Malloc-00F0FF?style=flat-square&logo=c" />
      <img src="https://img.shields.io/badge/Memory-4.26MB-00FF00?style=flat-square" />
      <br/><br/>
      <a href="https://github.com/doujiaozh/PureIME"><b>👉 View Code</b></a>
    </td>
  </tr>
</table>

---

### 🧬 矩阵能力图 (OmniMatrix L0-L3)

```mermaid
flowchart TB
    subgraph L0["L0 / HARDWARE AND ISA"]
        direction LR
        RVE["RISC-V-Emu<br/>RV32IMA_Zicsc / SV32 MMU"]
        X86["x86_64 BARE METAL<br/>BIOS / PCI / ATA PIO"]
        GPU["GhostGPU<br/>Pure RTL / 64 MACs / Rasterizer"]
    end

    subgraph L1["L1 / OPERATING SYSTEM"]
        ZOS["Z-OS 1.3.0<br/>long mode / 4-level paging / ring-3"]
    end

    subgraph L2["L2 / STORAGE AND INFERENCE"]
        direction LR
        MDB["MiniDB<br/>skip list / WAL / SSTable / 225k gets/s"]
        TGC["TinyGPT-C<br/>GPT-2 in C11 / AVX2 / 4.63x speedup"]
    end

    subgraph L3["L3 / INTEGRATION AND PRESENTATION"]
        direction LR
        DIP["DataIntelligencePipeline<br/>C++ bridge / ECALL 1024"]
        AC["AutoCinema<br/>Programmatic 1080p Rendering"]
        PIME["PureIME<br/>Multi-modal HAL / 4.26MB"]
    end

    X86 -- "BIOS / long mode" --> ZOS
    RVE -- "guest ECALL" --> DIP
    GPU -. "RTL Simulation" .-> ZOS
    MDB -- "C ABI" --> DIP
    TGC -- "C ABI" --> DIP
    ZOS -- "ring-3 ABI" --> TGC
    DIP -. "render contract" .-> AC
    PIME -. "OS Integration" .-> ZOS
📊 极致性能账本 (Performance Ledger)
系统模块	工作负载	实测数据	状态
Z-OS	内核自检	441 / 441	PASS
GhostGPU	仿真峰值内存	110 MB	PASS
PureIME	运行时常驻内存	4.26 MB	PASS
MiniDB	重开读 10k + 2k 扫描	225,151 gets/s	PASS
TinyGPT-C	AVX2 + FP16 / 48 token	66.95 tok/s (4.63x)	SPEEDUP
RISC-V-Emu	guest 套件	11 / 11	PASS
Pipeline	端到端数据流转	9 / 9 (125 Bytes)	PASS
🛠️ 全栈系统展示 (The Six Systems)
01 RISC-V-Emu [L0 Hardware]
纯 C11 实现 RV32IMA_Zicsr，零运行时依赖。显式状态机处理取指、译码、执行及 trap。包含 SV32 MMU 与 UART、CLINT 外设。

02 Z-OS [L1 OS]
BIOS 两阶段引导的 x86_64 裸机内核。实现 4 级页表、每进程 PML4、完整 W^X 保护、抢占式调度及 e1000 网卡驱动。

03 MiniDB [L2 Storage]
C++17 手搓 LSM-Tree KV 引擎。包含跳表 memtable、WAL 恢复、L0-L3 分级压缩、布隆过滤器及 RESP2 协议服务。

04 TinyGPT-C [L2 Inference]
纯 C11 的 GPT-2 推理引擎。无 PyTorch 依赖，利用 AVX2/FMA/F16C 向量化与 KV Cache，实现 CPU 上的极速推理。

05 DataIntelligencePipeline [L3 Integration]
跨系统确定性数据链条。通过 ECALL 1024 协议，将 MiniDB、TinyGPT-C 与 RISC-V guest 无缝桥接，实现字节级对齐验证。

06 AutoCinema [L3 Presentation]
程序化电影引擎。基于 NumPy/OpenCV，精确量化剪辑点至 0.125 秒，自动生成带 3D 视差、动态字体的 1080p 视频。

<div align="center"> <h3>📈 GitHub 监控 (Telemetry)</h3> <img src="https://github-readme-stats.vercel.app/api?username=doujiaozh&show_icons=true&theme=radical&hide_border=true&bg_color=0D1117&title_color=00FF00&icon_color=00F0FF" alt="GitHub Stats" /> <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=doujiaozh&layout=compact&theme=radical&hide_border=true&bg_color=0D1117&title_color=00FF00" alt="Top Langs" /> </div>
<div align="center"> <img src="https://komarev.com/ghpvc/?username=doujiaozh&label=SYSTEM+SCAN&color=00FF00&style=for-the-badge" alt="Visitor Badge" /> </div> ```