# 开源数字芯片设计地图（2026 版）

**范围**：数字芯片（ASIC）RTL 设计，优先加速器，其次 CPU；覆盖 GitHub/GitLab 等代码平台与 ISCA/MICRO/ASPLOS/HPCA/DAC/ICCAD/FPGA/ISSCC/JSSC/TCAD/TC 等顶会顶刊论文工作。  
**整理时间**：2026-10-20　**条目数**：46 个设计 + 49 家企业（企业维度见 §7）

---

## 0. 阅读说明

**收录口径**

1. 只收"拿得到 RTL"的设计：仓库中能定位到可综合的 Verilog / SystemVerilog / Chisel / Bluespec / SpinalHDL / VHDL 源码，或能生成 RTL 的加速器生成器；
2. 纯体系结构模拟器与建模工具（gem5、Timeloop、SCALE-Sim、Accelergy）不算设计条目，只在附录提及；
3. 以 FPGA 为主要目标、但 RTL 可综合到 ASIC 的项目照收，并在"定位"列注明；
4. 同一项目有多个仓库时，优先给"主 RTL 仓库 + 默认分支"。

**流片标记**

| 标记 | 含义                                   |
| -- | ------------------------------------ |
| ✅  | 已流片，且有公开的投片/回片/点亮/量产证据（论文、官方博客、发布会）  |
| ◐  | 有物理实现（综合/布局布线）或间接流片证据，但该设计本身没有独立回片公开 |
| ✗  | 未见任何公开流片记录（不代表不能流片）                  |
| —  | 不适用（生成器/工具链）                         |

> **流片是加分项，不是硬门槛。** 本清单有 16 项标注为"未见公开流片"（另有 1 项是可综合的 CGRA 生成器），仍然收录——其中 Ara、SIGMA、MAERI、Mempool 等都是所在方向事实上的参考实现。反过来，有流片也不等于可量产，"开源 RTL"与"可交付芯片"之间还差 DFT、memory compiler、UPF、时序收敛等一整套后端工作。

**语言列**写主要 RTL 语言。Chisel / SpinalHDL / Bluespec 最终都会生成 Verilog，流片交付物仍是 Verilog；表中标"→Verilog"表示需要先跑生成流程。

**五条结论**

1. **加速器开源生态是"两超多强"**：Berkeley（Gemmini/Chipyard）与 PULP（Ara/Spatz/Snitch/Occamy/RedMule）两条线贡献了大多数"能跑完整栈"的设计；工业界只有 NVIDIA NVDLA 一家认真开源。
2. **真正走到硅上的开源加速器，几乎都依附于一个大 SoC**：Gemmini 依附 Chipyard，Spatz/Snitch 依附 Occamy，Ibex 依附 OpenTitan；"单加速器独立流片"极少。
3. **CPU 侧的开源与流片记录最完整**：从 32 位 MCU（SERV/PicoRV32/SCR1）到应用级（CVA6/OpenC910）再到高性能乱序（BOOM/XiangShan），每一档都有硅验证样本。
4. **Transformer/LLM 加速器是开源洼地**：顶会工作（SpAtten/A3/ELSA/FACT）基本不开 RTL，开源可用的主要是通用 GEMM 引擎（RedMule）和可编程向量/多核平台（Spatz/Occamy）。
5. **"开源 RTL"与"可量产"之间仍有距离**：DFT、memory compiler、UPF、时序收敛脚本大多缺失；选型时先看许可证与工具链锁定，再看 PPA 数字。

**一个结构性观察**：46 项里只有约三分之一能对应到 ISCA/MICRO/ASPLOS/HPCA/DAC/ISSCC/TVLSI/TCAD/TC 的正式论文，其余是技术报告、工业开源或社区项目。顶会论文的 RTL 开源率仍然偏低（加速器尤其明显），所以"能找到代码"和"能找到论文"经常对不上——本清单把两者都标出来，方便判断一项工作的可信度。

---

## 1. 加速器

### 1.1 通用 DNN / GEMM 加速器与生成器

| 名称            | 定位                                             | 论文 / 来源                              | 语言                            | 流片                                     | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **Gemmini**   | systolic array DNN 加速器生成器，RoCC 接入 Rocket/BOOM  | DAC 2021（UC Berkeley，最佳论文）           | Chisel→Verilog                | ✅ 论文明确"生成的加速器已被制造"                     | `src/main/scala/gemmini/`（`ucb-bar/gemmini`；Chipyard 中为 `generators/gemmini`）| [仓库](https://github.com/ucb-bar/gemmini) · [RTL](https://github.com/ucb-bar/gemmini/tree/master/src/main/scala/gemmini) |
| **NVDLA**     | 工业级可配置 DNN 推理 IP（Small/Full 两档）                | NVIDIA 开源项目，无顶会论文                    | Verilog                       | ◐ NVIDIA DLA 已产品化；开源 `nvdlav1` 无独立流片披露 | `vmod/`（`nvdla/hw`，分支 `nvdlav1`）；`cmod/` 为 C 模型| [仓库](https://github.com/nvdla/hw) · [RTL](https://github.com/nvdla/hw/tree/nvdlav1/vmod) |
| **VTA**       | 带 TVM 编译栈的 DNN 加速器                             | arXiv:1807.04188（2018）               | Verilog + Chisel/Scala（HLS 流） | ✗ 面向 FPGA                              | `hardware/`（`apache/tvm-vta`）| [仓库](https://github.com/apache/tvm-vta) · [RTL](https://github.com/apache/tvm-vta/tree/main/hardware) |
| **MAERI**     | 可重构互连 DNN 加速器（灵活数据流映射）                         | ASPLOS 2018（Georgia Tech）            | Bluespec SystemVerilog        | ✗                                      | `src/` + 根目录 `AcceleratorConfig.bsv`（`maeri-project/MAERI_bsv`）| [仓库](https://github.com/maeri-project/MAERI_bsv) · [RTL](https://github.com/maeri-project/MAERI_bsv/tree/master/src) |
| **SIGMA**     | 稀疏/不规则 GEMM，面向 DNN 训练                          | HPCA 2020（最佳论文，Georgia Tech + Intel） | Verilog / SystemVerilog       | ✗（论文为 28nm 综合/布局评估）                    | `vmod/`（Flex-DPE）、`gen_vmod/`、`tb/`（`gt-synergy-lab/SIGMA`）| [仓库](https://github.com/gt-synergy-lab/SIGMA) · [RTL](https://github.com/gt-synergy-lab/SIGMA/tree/master/vmod) |
| **DNNWeaver** | DNN→FPGA 加速器生成器（Verilog 模板）                    | MICRO 2016（Georgia Tech/UCSD）        | Verilog 模板 + Python 编译器       | ✗（FPGA）                                | `fpga/`（生成流程与模板）、`designs/`（`dnnweaver` 镜像仓库）| [仓库](https://bitbucket.org/hsharma35/dnnweaver.public) · [RTL](https://bitbucket.org/hsharma35/dnnweaver.public/src/master/fpga/) |
| **Spatial**   | 空间加速器 DSL 与编译器，输出 Verilog                      | PLDI 2018（Stanford）                  | Scala DSL→Verilog             | ✗                                      | `src/`（编译器）、`fringe/`（硬件 fringe 库）（`stanford-ppl/spatial`）| [仓库](https://github.com/stanford-ppl/spatial) · [RTL](https://github.com/stanford-ppl/spatial/tree/master/src) |
| **OpenTPU**   | Google TPU 的行为级复现（教学）                          | UCSB ArchLab 技术报告/仓库                 | PyRTL（Python→Verilog）         | ✗                                      | 根目录 `*.py`（`runtpu.py`、`sim.py`、`config.py`）；`old/` 为旧版（`UCSBarchLab/OpenTPU`）| [仓库](https://github.com/UCSBarchLab/OpenTPU) · [RTL](https://github.com/UCSBarchLab/OpenTPU) |
| **RedMule**   | FP16/FP8 GEMM 引擎，面向 TinyML 训练与 transformer 线性层 | FGCS 2023（ETH/PULP）                  | SystemVerilog                 | ✗（22nm 实现评估）                           | `rtl/`（`rtl/redmule_pkg.sv` 为参数入口）（`pulp-platform/redmule`）| [仓库](https://github.com/pulp-platform/redmule) · [RTL](https://github.com/pulp-platform/redmule/tree/devel/rtl) |

**点评**

- 这里其实是三条技术路线：**固定 systolic**（Gemmini、NVDLA）、**可重构互连**（MAERI、SIGMA）、**空间 DSL/生成器**（Spatial、DNNWeaver、VTA）。固定阵列 PPA 最好但难改；可重构互连灵活，代价是面积与功耗（SIGMA 论文自己就承认比同算力 systolic 多约 38% 面积、近 2 倍功耗）；生成器开发效率高，但生成质量取决于编译器。
- 若目标是"读得懂 + 改得动 + 有全栈"，**Gemmini 是性价比最高的起点**：Chisel 参数化、Chipyard 提供 Rocket/BOOM + SoC + 软件栈、DAC 论文有流片背书。
- **NVDLA 是唯一的工业级 Verilog 参考**，文档和验证最完整，但代码停留在 `nvdlav1`、配置空间固定，适合当 baseline，不适合当创新平台。
- MAERI/SIGMA 都停在 RTL + 综合评估，距离"可流片"还差后端；SIGMA 仓库 README 直接标了 "Under construction"。
- 如果不想从零搭 SoC，两个集成框架值得先看：**Chipyard**（Rocket/BOOM + Gemmini + 软件栈）与 **ESP**（Columbia，SystemVerilog 异构 SoC 平台，带加速器 socket）。它们本身不是"一颗芯片"，但决定了加速器能不能快速进系统。

### 1.2 Transformer / LLM 取向

严格说，开源 RTL 里没有"Transformer 专用"的顶会设计。但这个方向有三块可直接用的积木，且都已在上面或下面单独列条：

- **RedMule（§1.1）**：FP16/FP8 多精度 GEMM-Ops 引擎，覆盖 transformer 的线性层与 TinyML 训练，`rtl/` 可综合，22nm 实现评估。
- **Spatz（§1.3）**：512-bit VLEN 的紧凑 RVV 向量单元，Occamy 上跑 GPT-J 推理达到 75% FPU 利用率，是"可编程外壳"的现成选择。
- **Occamy（§1.4）**：432 核双 chiplet 系统，证明了开源 RTL 也能承载 LLM 推理这类大访存负载。

**点评**

- 顶会上的 SpAtten（HPCA 2021）、A3（HPCA 2021）、ELSA（HPCA 2021）、FACT（ISCA 2021）全部没有公开 RTL；能用的开源件是"通用 GEMM 引擎 + 可编程向量/多核外壳"。
- 现实的研究路径：以 **RedMule** 或 **Gemmini** 做矩阵计算核心，以 **Spatz/Ara** 做可编程外壳，自己补 softmax、LayerNorm、KV cache 的数据通路；或者直接在 **Occamy** 这类多核系统上做映射与调度研究。
- 这是本清单里最大的生态缺口，也是 2026 年仍然值得做的方向。

### 1.3 RISC-V 向量 / 松耦合加速器

| 名称         | 定位                                    | 论文 / 来源                          | 语言            | 流片                         | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **Ara**    | RVV 向量处理器（Ariane 标量核 + 可扩展 lane 向量单元） | IEEE TVLSI 2020（ETH Zurich/PULP） | SystemVerilog | ✗（22FDX 综合/布局 >1GHz，无回片公开） | `hardware/`（`pulp-platform/ara`）| [仓库](https://github.com/pulp-platform/ara) · [RTL](https://github.com/pulp-platform/ara/tree/main/hardware) |
| **Spatz**  | 512-bit VLEN 紧凑 RVV 协处理器，Snitch 的向量单元 | IEEE TCAD 2025（ETH/PULP）         | SystemVerilog | ✅ 随 Occamy 12nm 流片         | `hw/`（`pulp-platform/spatz`）| [仓库](https://github.com/pulp-platform/spatz) · [RTL](https://github.com/pulp-platform/spatz/tree/main/hw) |
| **Snitch** | 小型标量核，作为紧耦合加速器宿主                      | IEEE TC 2021（ETH/PULP）           | SystemVerilog | ✅ 随 Occamy 等系统 12nm 流片     | `hw/`（`pulp-platform/snitch`，仓库已归档）| [仓库](https://github.com/pulp-platform/snitch) · [RTL](https://github.com/pulp-platform/snitch/tree/master/hw) |
| **Vicuna** | RVV Zve32x 向量协处理器，面向时序可预测（WCET）       | ECRTS 2021（TU Wien）              | SystemVerilog | ✗（FPGA）                    | `rtl/`（`vproc/vicuna`）| [仓库](https://github.com/vproc/vicuna) · [RTL](https://github.com/vproc/vicuna/tree/main/rtl) |
| **Hwacha** | RoCC 向量协处理器，RVV 之前的探索                 | UC Berkeley 技术报告 2015            | Chisel        | ✗                          | `src/main/scala/hwacha/`（`ucb-bar/hwacha`，已归档）| [仓库](https://github.com/ucb-bar/hwacha) · [RTL](https://github.com/ucb-bar/hwacha/tree/master/src/main/scala) |

**点评**

- **Ara vs Spatz 是"完整合规 vs 小面积可扩展"两条路**：Ara 单核最多 16 lane、RVV 1.0 完整、适合做向量微架构研究；Spatz 只有 512-bit VLEN、面积小，靠多核堆吞吐，已在 Occamy 上拿到硅验证。
- **Vicuna 的卖点是时序可预测**，适合实时系统/ WCET 分析；只做整数与定点（Zve32x），不覆盖浮点与 ML。
- Hwacha 是历史节点：RoCC 接口、Chisel 实现，代码已归档，适合读史，不适合新项目。
- 一个容易混淆的点：**Ara 论文里的 1GHz+、33 DP-GFLOPS 来自 22FDX 的物理实现（综合+布局布线），不是硅测量**；ETH 自己的项目页也明确写过 "Ara was never taped-out"。引用时别把 PPA 数字当成流片实测。

### 1.4 多核 / 众核加速系统

| 名称          | 定位                                               | 论文 / 来源                     | 语言            | 流片                                            | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **Occamy**  | 双 chiplet、432 核 RV32 + Spatz，面向稠密/稀疏 FP8–FP64 计算 | ISSCC 2024；arXiv:2501.07330 | SystemVerilog | ✅ 12nm FinFET 计算 chiplet + 65nm 无源 interposer | `hw/`（`pulp-platform/occamy`）| [仓库](https://github.com/pulp-platform/occamy) · [RTL](https://github.com/pulp-platform/occamy/tree/main/hw) |
| **Mempool** | 256 核共享 L1 众核集群，分层蝶形互连                           | IEEE TC 2023（ETH/PULP）      | SystemVerilog | ◐ 22nm FDX 全流程 P\&R（600MHz、12.8mm²），未见回片      | `hardware/`（`pulp-platform/mempool`）| [仓库](https://github.com/pulp-platform/mempool) · [RTL](https://github.com/pulp-platform/mempool/tree/main/hardware) |

**点评**

- **Occamy 是目前"开源 + 硅验证 + 多 chiplet"的唯一公开样本**：12nm、双 chiplet、HBM2E、432 核，RTL 完整可下。它证明了开源 RTL 也能做到 2.5D 集成这个复杂度。
- Mempool 是"共享 L1 + 低延迟互连"的极限探索：256 核、1MB 全局可访问 SPM、最多 5 周期延迟；但只有物理实现，没有回片。适合做 NoC/存储层次研究，不适合当"已流片"引用。

### 1.5 CGRA / 可重构阵列

| 名称              | 定位                            | 论文 / 来源                                    | 语言              | 流片              | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **CGRA-ME 2.0** | CGRA 架构描述→映射→Verilog 生成的端到端框架 | ASAP 2017；DATE 2024（University of Toronto） | C++ 工具链→Verilog | —（生成器；可综合做 PPA） | 官方源码包 `src/`（`src/core`、`src/modules`、`adl_0/adl_1`），输出 Verilog；`cgra-me.ece.utoronto.ca`| [仓库](https://cgra-me.ece.utoronto.ca/) · [RTL](https://cgra-me.ece.utoronto.ca/) |

**点评**

- CGRA-ME 生成的是"你的 CGRA"，不是一个固定芯片，所以流片列标"—"。它的价值在于把架构描述（XML ADL）、LLVM DFG 提取、ILP/退火映射、Verilog 生成串成一条链。
- 同类还有 **OpenCGRA / CGRA-Flow**（PNNL/Northeastern，ICCD 2020 起）、**Pillars**（Chisel）、**Morpher**（NUS），都是生成器形态，公开流片记录很少；如果要做 CGRA 研究，优先选文档和映射器最完整的 CGRA-ME。

### 1.6 安全 / 密码 SoC（含加速器）

| 名称            | 定位                                           | 论文 / 来源                      | 语言            | 流片                                               | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **OpenTitan** | 开源硅根信任（RoT）SoC：Ibex 双锁步 + AES/HMAC/KMAC/OTBN | lowRISC（工业级开源项目，无顶会论文）       | SystemVerilog | ✅ Earl Grey：2023-11 投片，2024-02 验证硅，Chromebook 量产 | `hw/`（`hw/ip/` 各 IP、`hw/top_earlgrey/`）（`lowrisc/opentitan`）| [仓库](https://github.com/lowrisc/opentitan) · [RTL](https://github.com/lowrisc/opentitan/tree/master/hw) |
| **Caliptra**  | 数据中心 RoT：密码引擎 + 测量/ attestation              | OCP / CHIPS Alliance（2.0 规范） | SystemVerilog | ◐ 随多家 SoC 厂商集成，逐款流片未公开                           | `src/integration/`（顶层）、`src/riscv_core/veer_el2/`（`chipsalliance/caliptra-rtl`）| [仓库](https://github.com/chipsalliance/caliptra-rtl) · [RTL](https://github.com/chipsalliance/caliptra-rtl/tree/main/src) |

**点评**

- **OpenTitan 是开源硅的质量标杆**：RTL freeze → tapeout → 验证硅 → 量产全流程公开，DV 覆盖率高，还带一个双锁步 Ibex。想学"工业级开源硬件怎么做验证"，看它比看任何加速器都有用。
- Caliptra 走"规范 + 可集成 RTL"路线，定位是 SoC 里的 RoT 子系统，不是独立芯片；它的 RISC-V 核直接复用了 VeeR EL2。

---

## 2. CPU

### 2.1 高性能 / 应用级

| 名称                   | 定位                                   | 论文 / 来源                                    | 语言            | 流片                                                                  | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **XiangShan（香山）**    | 高性能乱序 RV64GCBK，目标 ARM A76 级          | MICRO 2022；IEEE Micro Top Pick 2023        | Chisel        | ✅ 雁栖湖 28nm/1.3GHz（2021-07 投片，2022-01 回片）；南湖 14nm/2GHz（2023-11 投片）   | `src/main/scala/xiangshan/`（`OpenXiangShan/XiangShan`，默认分支 `kunminghu-v3`）| [仓库](https://github.com/OpenXiangShan/XiangShan) · [RTL](https://github.com/OpenXiangShan/XiangShan/tree/kunminghu-v3/src/main/scala/xiangshan) |
| **BOOM / SonicBOOM** | 乱序 RV64GC，教学与研究并重                    | UC Berkeley 博士论文 2018；SonicBOOM CARRV 2020 | Chisel        | ✅ BOOM v2 于 TSMC 28nm HPM 流片（2 人 4 个月）                              | `src/main/scala/`（`exu/`、`lsu/`、`ifu/`）（`riscv-boom/riscv-boom`）| [仓库](https://github.com/riscv-boom/riscv-boom) · [RTL](https://github.com/riscv-boom/riscv-boom/tree/master/src/main/scala) |
| **Rocket Chip**      | 顺序 RV64GC 核 + SoC 生成器，RISC-V 生态基石    | UC Berkeley 技术报告 2016                      | Chisel        | ✅ 多次流片（SiFive FE310/HiFive 系列等）                                     | `src/main/scala/rocket/`（`chipsalliance/rocket-chip`）| [仓库](https://github.com/chipsalliance/rocket-chip) · [RTL](https://github.com/chipsalliance/rocket-chip/tree/master/src/main/scala/rocket) |
| **OpenC910**         | 乱序 RV64 应用级核（玄铁 C910 量产 IP 开源版）      | 阿里平头哥 2021 云栖大会开源（无顶会论文）                   | Verilog       | ✅ C910 12nm 量产（16 核 2.5GHz 版本）；玄铁系列出货 25 亿+                         | `C910_RTL_FACTORY/`（`T-Head-Semi/openc910`）| [仓库](https://github.com/T-Head-Semi/openc910) · [RTL](https://github.com/T-Head-Semi/openc910/tree/main/C910_RTL_FACTORY/gen_rtl) |
| **BlackParrot**      | Linux-capable 多核 RV64GC，模块化 FE/BE/ME | IEEE Micro 2020（Boston University）         | SystemVerilog | ✅ 12nm 四核（2019-07）、12nm 双核加速器宿主（2020-07）、28nm 异构双核（2022-08/2025-01） | `bp_fe/`、`bp_be/`、`bp_me/`、`bp_top/`、`bp_common/`（`black-parrot/black-parrot`）| [仓库](https://github.com/black-parrot/black-parrot) · [RTL](https://github.com/black-parrot/black-parrot/tree/master/bp_be) |
| **CVA6（Ariane）**     | 应用级顺序 RV64GC，Linux 可跑                | ETH Zurich/PULP；OpenHW Group 维护            | SystemVerilog | ✅ Ariane 22nm FDX（1.7GHz 级）；CVA6 多版本                                | `core/`（核心）、`corev_apu/`（SoC 封装）（`openhwgroup/cva6`）| [仓库](https://github.com/openhwgroup/cva6) · [RTL](https://github.com/openhwgroup/cva6/tree/master/core) |

**点评**

- **性能梯队**：XiangShan（昆明湖）≈ ARM A76 级；OpenC910 是"开源里最接近商用"的 Verilog 乱序核；BOOM 代码量小、文档好，是最适合改微架构的；Rocket 是生态与工具链的底座。
- **流片证据最扎实的是 XiangShan**：雁栖湖 28nm 已回片跑 Linux/Debian，南湖 14nm 两版投片（V2 2023-04 投片、2023-10 回片点亮）；BOOM v2、OpenC910、BlackParrot、CVA6 都有各自的硅样本。
- 选型建议：**改微架构 → BOOM；做工业级/乱序研究 → XiangShan；要 Verilog + 商用质量 → OpenC910；要稳定 SoC + 生态 → Rocket/CVA6。**

### 2.2 嵌入式 / MCU 级

| 名称                 | 定位                             | 论文 / 来源                          | 语言                     | 流片                                                        | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **Ibex**           | 嵌入式 RV32IMC，2/3 级流水，安全特性（ePMP） | lowRISC（OpenTitan 的 CPU）         | SystemVerilog          | ✅ 作为 OpenTitan Earl Grey 双锁步核流片                           | `rtl/`（`lowRISC/ibex`）| [仓库](https://github.com/lowRISC/ibex) · [RTL](https://github.com/lowRISC/ibex/tree/master/rtl) |
| **CV32E40P（RI5CY）** | 嵌入式 RV32IMFCXpulp，4 级顺序，PULP 扩展 | OpenHW Group（源自 PULP RI5CY）；TVLSI 2017 | SystemVerilog | ✅ RI5CY 已在 SMIC130/UMC65/TSMC55LP/TSMC40LP/GF22FDX 流片（如 Mr. Wolf） | `rtl/`（`openhwgroup/cv32e40p`）| [仓库](https://github.com/openhwgroup/cv32e40p) · [RTL](https://github.com/openhwgroup/cv32e40p/tree/master/rtl) |
| **E203（蜂鸟）**       | 超低功耗 RV32IMC，AXI/AHB           | 芯来科技（Nuclei）开源                   | Verilog                | ✗ 公开记录未见（FPGA 为主）                                         | `rtl/`（`riscv-mcu/e203_hbirdv2`）| [仓库](https://github.com/riscv-mcu/e203_hbirdv2) · [RTL](https://github.com/riscv-mcu/e203_hbirdv2/tree/master/rtl) |
| **C906（玄铁）** | 嵌入式/应用级 RV64，5 级顺序（C910 同代小核） | 平头哥 2021 开源（Apache-2.0） | Verilog | ✅ 用于全志 D1 等量产 SoC | `C906_RTL_FACTORY/gen_rtl/`（`XUANTIE-RV/openc906`）| [仓库](https://github.com/XUANTIE-RV/openc906) · [RTL](https://github.com/XUANTIE-RV/openc906/tree/main/C906_RTL_FACTORY/gen_rtl) |
| **VexRiscv**       | 可配置 RV32/RV64，插件式流水线           | SpinalHDL 社区                     | SpinalHDL→Verilog      | ◐ 多款第三方 SoC/ASIC 采用，官方未统一披露                               | `src/main/scala/vexriscv/`（`SpinalHDL/VexRiscv`）| [仓库](https://github.com/SpinalHDL/VexRiscv) · [RTL](https://github.com/SpinalHDL/VexRiscv/tree/master/src/main/scala/vexriscv) |
| **NaxRiscv**       | 乱序 RV32/RV64，LiteX 友好          | SpinalHDL 社区                     | SpinalHDL→Verilog      | ✗（FPGA/LiteX 为主）                                          | `src/main/scala/naxriscv/`（`SpinalHDL/NaxRiscv`）| [仓库](https://github.com/SpinalHDL/NaxRiscv) · [RTL](https://github.com/SpinalHDL/NaxRiscv/tree/main/src/main/scala/naxriscv) |
| **SERV**           | 位串行 RV32I，极小面积                 | Olof Kindgren                    | Verilog                | ✅ SKY130 OpenMPW 等开源流片                                    | `rtl/`（`olofk/serv`）| [仓库](https://github.com/olofk/serv) · [RTL](https://github.com/olofk/serv/tree/main/rtl) |
| **PicoRV32**       | 面积优化 RV32IMC                   | Claire Wolf / YosysHQ            | Verilog                | ✅ 大量开源流片（PicoSoC 180nm、Tiny Tapeout 等）                    | 根目录 `picorv32.v`（单文件）（`YosysHQ/picorv32`）| [仓库](https://github.com/YosysHQ/picorv32) · [RTL](https://github.com/YosysHQ/picorv32/blob/main/picorv32.v) |
| **NEORV32**        | MCU 级 RV32，外设齐全                | Stephan Nolting                  | VHDL                   | ✗（FPGA）                                                   | `rtl/core/`（`stnolting/neorv32`）| [仓库](https://github.com/stnolting/neorv32) · [RTL](https://github.com/stnolting/neorv32/tree/main/rtl/core) |
| **SCR1**           | MCU 级 RV32I/E，AXI/AHB          | Syntacore                        | SystemVerilog          | ✅ 厂商明确 "silicon-proven (including full-wafer production)" | `src/core/`、`src/top/`（`syntacore/scr1`）| [仓库](https://github.com/syntacore/scr1) · [RTL](https://github.com/syntacore/scr1/tree/master/src/core) |
| **VeeR EH1**       | 嵌入式 RV32IMC，双线程                | Western Digital / CHIPS Alliance | Verilog                | ◐ 厂商称已产品化验证；开源版无独立流片披露                                    | `design/`（`ifu/`、`exu/`、`lsu/`、`dec/`）（`chipsalliance/Cores-VeeR-EH1`）| [仓库](https://github.com/chipsalliance/Cores-VeeR-EH1) · [RTL](https://github.com/chipsalliance/Cores-VeeR-EH1/tree/main/design) |
| **Shakti C-Class** | 嵌入式/应用级 RV64，印度国家处理器计划         | IIT Madras                       | Bluespec SystemVerilog | ✅ RISECREEK 22nm Intel FFL（2018-07，350MHz）；RIMO 180nm SCL | GitLab `shaktiproject/cores` 的 `c-class/`（BSV 源码）| [仓库](https://gitlab.com/shaktiproject/cores) · [RTL](https://gitlab.com/shaktiproject/cores/-/tree/master/c-class) |


**点评**

- 这一档的关键指标是**面积、功耗、工具链成熟度**，不是性能。SERV（位串行）和 PicoRV32（面积优化）是开源流片常客；SCR1 有商用硅验证；Ibex 有 OpenTitan 背书。
- VexRiscv/NaxRiscv 用 SpinalHDL，生成 Verilog 可读性一般，但参数化程度高、上手快，适合快速搭 SoC。
- E203/NEORV32 文档友好、适合教学与 FPGA，但公开流片记录少；如果目标是"一年内流片"，优先 SERV/PicoRV32/Ibex，而不是这两者。

### 2.3 多核 / 众核 / 教学 SoC

| 名称 | 定位 | 论文 / 来源 | 语言 | 流片 | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **OpenPiton** | 众核框架（SPARC v9，可替换为 RISC-V 核） | ASPLOS 2016（Princeton） | Verilog | ✅ Piton 25 核 32nm SOI、1GHz | `piton/design/*/rtl/`（`PrincetonUniversity/openpiton`）| [仓库](https://github.com/PrincetonUniversity/openpiton) · [RTL](https://github.com/PrincetonUniversity/openpiton/tree/openpiton/piton/design) |
| **Celerity** | 16nm 511 核 RISC-V 分层加速器 SoC（5 Rocket + 496 manycore + 10 低功耗核 + BNN） | IEEE Micro 2018（UCSD/Michigan/Cornell） | Chisel/Verilog | ✅ TSMC 16nm FFC，385M 晶体管，已流片 | `opencelerity.org` 源码包；众核 `v/`（`bespoke-silicon-group/bsg_manycore`）| [仓库](https://opencelerity.org/) · [RTL](https://github.com/bespoke-silicon-group/bsg_manycore/tree/master/v) |
| **OpenSPARC T1** | 8 核 32 线程 SPARC v9，工业级开源鼻祖 | Sun Microsystems 2006 开源（Oracle 维护） | Verilog | ✅ UltraSPARC T1 90nm（2005） | 官方发布包 `design/`（无官方 GitHub 主仓）| [仓库](https://www.oracle.com/servers/technologies/opensparc-t1-page.html) · [RTL](https://www.oracle.com/servers/technologies/opensparc-t1-page.html) |
| **NutShell（果壳）** | 教学/研究 RV64GC SoC，双发射顺序 | 一生一芯（RISC-V Summit 2020 报告） | Chisel | ✅ 中芯国际 110nm（2019-12 投片，跑 Linux/UCAS-Core） | `src/`（`OSCPU/NutShell`）| [仓库](https://github.com/OSCPU/NutShell) · [RTL](https://github.com/OSCPU/NutShell/tree/master/src) |

**点评**

- OpenPiton 是"众核 + NoC + 目录一致性"的经典开源框架，Piton 25 核 32nm 已流片；OpenSPARC T1 更早，是工业级 RTL 开源的起点（90nm 量产芯片）。
- NutShell 证明了"教学芯片也能流片"：5 名本科生、110nm、跑 Linux，适合作为课程与入门参考，但不要拿它做高性能研究。

### 2.4 GPU / GPGPU

| 名称 | 定位 | 论文 / 来源 | 语言 | 流片 | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **Vortex** | RISC-V SIMT GPGPU，含 runtime/驱动/工具链 | Georgia Tech 开源项目（技术报告/工具链论文） | SystemVerilog | ✗（FPGA 与 28nm 综合流程） | `hw/`（`vortexgpgpu/vortex`）| [仓库](https://github.com/vortexgpgpu/vortex) · [RTL](https://github.com/vortexgpgpu/vortex/tree/master/hw) |
| **Nyuzi** | GPGPU（教学/研究） | Jeff Bush | SystemVerilog / Verilog | ✗ | `rtl/`（`jbush001/NyuziProcessor`）| [仓库](https://github.com/jbush001/NyuziProcessor) · [RTL](https://github.com/jbush001/NyuziProcessor/tree/master/rtl) |
| **MIAOW** | GPGPU（AMD 开源 RTL） | ISCA 2015 | Verilog | ✗ | `src/verilog/`（`VerticalResearchGroup/miaow`）| [仓库](https://github.com/VerticalResearchGroup/miaow) · [RTL](https://github.com/VerticalResearchGroup/miaow/tree/master/src/verilog) |

**点评**

- 开源 GPGPU 与商用 GPU 差距最大：Vortex 有完整工具链（SIMT core、缓存、runtime、ISA），但只有 FPGA/综合流程；Nyuzi/MIAOW 更适合教学与微架构研究。
- 如果目标是 AI 加速，不必从 GPU 起步——Gemmini/Spatz 的投入产出比高得多。

### 2.5 其他经典 ISA

| 名称 | 定位 | 论文 / 来源 | 语言 | 流片 | RTL 目录（仓库）| 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **LEON3** | SPARC V8 嵌入式核，航天/工业大量使用 | Cobham Gaisler GRLIB | VHDL | ✅ 多款航天/工业芯片（GR716 等） | `lib/gaisler/leon3/`（GRLIB 发布包）| [仓库](https://www.gaisler.com/index.php/downloads/leongrlib) · [RTL](https://www.gaisler.com/index.php/downloads/leongrlib) |
| **mor1kx** | OpenRISC 1000 实现 | OpenCores | Verilog | ◐ 有 ORSoC 等商用流片，公开记录零散 | `rtl/`（`openrisc/mor1kx`）| [仓库](https://github.com/openrisc/mor1kx) · [RTL](https://github.com/openrisc/mor1kx/tree/master/rtl) |

**点评**

- LEON3 是"开源 IP 商用化"最成功的案例之一，但 GRLIB 是发布包模式，不是 GitHub 协作模式；用它要接受工具链与许可的商业化约束。
- OpenRISC 生态老而稳，适合做兼容性/嵌入式研究，性能和生态都不如 RISC-V。

---

## 3. 按目标选型（速查）

| 你的目标 | 首选 | 备选 | 理由 |
|---|---|---|---|
| 快速改 DNN 数据流 | **Gemmini** | NVDLA | Chisel 参数化 + Chipyard 全栈 + 有流片背书 |
| 稀疏/不规则 GEMM | **SIGMA** | MAERI | 互连灵活、RTL 可读、论文解释充分 |
| Transformer / LLM | **RedMule + Spatz/Occamy** | Gemmini | 开源里唯一"低精度 GEMM + 可编程向量"组合 |
| 向量微架构 | **Ara** | Spatz / Vicuna | RVV 完整、lane 可扩展；Spatz 面积小；Vicuna 时序可预测 |
| 乱序 CPU 研究 | **BOOM** | XiangShan | 代码量小、文档全；XiangShan 更接近工业级 |
| 商用级 RISC-V | **OpenC910** | CVA6 | Verilog、量产验证、生态成熟 |
| 一年内流片（小面积） | **SERV / PicoRV32** | Ibex | 开源流片案例多、工具链成熟 |
| 安全 RoT | **OpenTitan** | Caliptra | 有硅验证、DV/文档体系完整 |
| 众核 / NoC | **OpenPiton** | Mempool / Occamy | 目录一致性 + 可扩展 NoC；Occamy 有硅 |
| CGRA | **CGRA-ME** | OpenCGRA / CGRA-Flow | 端到端映射 + RTL 生成 |

---

## 4. 未开源，但经典（各一句）

1. **DianNao（ASPLOS 2014）/ DaDianNao（MICRO 2014）/ PuDianNao（ASPLOS 2015）/ ShiDianNao（ISCA 2015）**：中科院计算所的加速器谱系，奠定了"专用缓冲 + PE 阵列"的范式，RTL 从未公开。
2. **Eyeriss（ISCA 2016 / JSSC 2017）与 Eyeriss v2（JETCAS 2019）**：MIT 的 row-stationary 数据流与稀疏 NoC 经典，只有架构论文与模型，RTL 未开源。
3. **Google TPU（ISCA 2017）与 TPU v4（ISCA 2023）**：systolic array + 光互连的工业标杆，公开的是架构与性能，不是 RTL。
4. **SCNN（ISCA 2017）**：NVIDIA 的稀疏卷积加速器，只开源了 Caffe 分支，硬件 RTL 未公开。
5. **EIE（ISCA 2016）/ Cambricon-X（MICRO 2016）**：稀疏权重压缩加速器的经典，无 RTL。
6. **Plasticine（ISCA 2017）**：可重构空间加速器，架构与编译思路影响很大，但 RTL 未开源。
7. **Graphicionado（MICRO 2016）/ HyGCN（MICRO 2019）**：图计算加速器经典，均无 RTL。
8. **ExTensor（MICRO 2019）/ SparTen（MICRO 2019）**：稀疏张量/卷积加速，均无 RTL。
9. **SpAtten（HPCA 2021）/ A3（HPCA 2021）/ ELSA（HPCA 2021）/ FACT（ISCA 2021）**：Transformer 加速器四件套，全部没有公开 RTL——这是本方向最大的开源缺口。
10. **Alpha 21264（ISCA 1998）**：乱序执行与物理寄存器重命名的教科书级微架构，RTL 从未公开。
11. **ARM Cortex-A76 / Neoverse N1**：乱序 ARM 核，只授权 RTL，不开放。
12. **IBM POWER9/POWER10**：OpenPOWER 开放的是固件与接口，核心 RTL 闭源。
13. **Intel Core / AMD Zen 系列**：x86 闭源，只有专利与少量逆向资料。
14. **SiFive U74/P670、T-Head C920 等商用 RISC-V 核**：可授权，不开放 RTL。

---

## 5. 检索方法与复现路径

**代码平台侧**

- GitHub Topics：`riscv`、`dnn-accelerator`、`systolic-array`、`cgra`、`tapeout`、`chisel`、`systemverilog`、`open-source-hardware`；
- 关键词组合：`"tape-out" OR "taped out" OR "silicon proven"` + `language:Verilog/SystemVerilog/Chisel`；
- 看三个信号：LICENSE 是否允许商用、README 是否有 "tape-out/silicon" 声明、仓库是否 archived。

**论文侧**

- DBLP 按会议捞：ISCA、MICRO、ASPLOS、HPCA、DAC、ICCAD、FPGA、ISSCC、JSSC、TCAD、TOCS、TC；
- 检索式：`("open-source" OR "open source") AND ("RTL" OR "Verilog" OR "Chisel") AND ("accelerator" OR "processor")`；
- 优先看 **Artifact Evaluation** 徽章（ISCA/MICRO/ASPLOS 的 Available / Evaluated / Reproduced），有 "Available" 基本意味着代码可获取。

**交叉验证顺序**

论文 artifact 链接 → GitHub/GitLab 仓库 → LICENSE → RTL 目录 → README 的流片声明 → 官方博客/发布会二次确认。本清单里 XiangShan、OpenTitan、BlackParrot、CVA6 的流片信息都做了二次确认；Ara 的"未流片"结论来自 ETH 项目页的明确表述，与论文中的物理实现数据区分开。

**本次检索的坑**

- GitHub 未认证 API 限流（60 次/小时），批量核对时容易中断；第三方镜像站的目录可能滞后；
- 部分仓库默认分支不是 `master`（XiangShan 是 `kunminghu-v3`，RedMule 是 `devel`）；
- 论文里的 "implemented in 22nm" 多数指综合/布局，不等于流片；"fabricated" / "taped out" / "silicon" 才是硬证据。

> 表中所有 RTL 路径均为**默认分支下的相对路径**，核对时间 2026-10-20；克隆后请以 README、`filelist.f`、`Bender.yml` 或 `*.core` 为准。

---

## 6. 使用建议与风险

1. **许可证不是统一的**：Apache-2.0、BSD-3、MIT、Solderpad 2.1、MulanPSL-2.0 都有；Solderpad 是硬件许可，商用前逐条看。PULP 系多为 Solderpad/Apache 混合，XiangShan 是 MulanPSL-2.0。
2. **"开源 ≠ 可量产"**：多数项目只做到 synthesis 或 P&R，缺 DFT/DFM、memory compiler、UPF、时序收敛脚本；真正流片还要补这些。
3. **工具链锁定严重**：Chipyard 子模块、Bender、mill/sbt、Chisel 版本、Verilator 版本都可能导致"昨天能跑今天不能跑"；先读 README 的版本表，再 `git submodule update --init --recursive`。
4. **区分 tape-out / bring-up / production**：投片、回片点亮、量产是三件事；本清单用 ✅/◐/✗ 区分，引用时别把"投片"写成"量产"。
5. **加速器论文的"开源"要验货**：不少工作只放仿真模型或 HLS 工程，不可综合；本清单只收能定位到 RTL 的条目。

---

## 7. 企业维度：芯片大厂到底开源了什么

先回答你的问题：**不是"都没有开源"，而是"开源到 RTL"的少，"开源到软件/文档"的多。** GPU/CPU/SoC 的核心 RTL，大厂几乎都不开；但企业开源 RTL 的名单比想象的长——NVIDIA、平头哥、芯来、Google、Microsoft、IBM、Oracle、WDC、SiFive、lowRISC、OpenHW 都有可综合的核心 RTL。高通、博通、AMD、Intel、Arm 主要停在"硬件周边/软件"这一层。

### 7.1 先把"开源"拆成四层

| 层级 | 含义 | 典型例子 | 能不能拿去做芯片 |
|---|---|---|---|
| **L1 开源 ISA** | 指令集规范开放，实现可以闭源 | RISC-V、LoongArch、OpenPOWER | 不能，只是规范 |
| **L2 开源 RTL** | 可综合的硬件描述代码 | NVDLA、OpenC910、E203、OpenTitan、CVA6 | 能，但还要后端 |
| **L3 开源硬件周边** | 参考设计、FPGA 加速器、外设 IP、固件 | FINN、OpenSIL、OPAE、SAI、Caliptra 的集成参考 | 部分能 |
| **L4 开源软件/驱动/SDK** | 与 RTL 无关 | ROCm、CUDA 的一部分、CANN、MUSA、BANG | 不能 |

> 这张表是理解后面所有结论的关键：**"开源 ISA"≠"开源 RTL"，"开源驱动/固件"≠"开源 RTL"，"开源 SDK/编译器"≠"开源 RTL"，"FPGA 加速器开源"≠"ASIC RTL 开源"。**

### 7.2 有核心 RTL 开源的企业（11 家，L2）

| 企业 | 地区 | 开源的核心 RTL | 流片 / 产品状态 | 代表仓库与 RTL 目录 |
|---|---|---|---|---|
| **NVIDIA** | 美国 | NVDLA（DNN 推理加速器） | ◐ 基于 Xavier DLA；开源版无独立流片披露 | `nvdla/hw` → `vmod/`；许可证为 NVIDIA Open NVDLA License（免版税，但非 OSI 标准许可） |
| **平头哥 T-Head（阿里）** | 中国 | OpenC910 / OpenC906 / OpenE906 / OpenE902（RISC-V） | ✅ C910 12nm 量产（16 核 2.5GHz 版本）；C906 用于全志 D1 等 | `XUANTIE-RV/openc910` → `C910_RTL_FACTORY/gen_rtl/`；另有 `openc906`、`opene906`、`opene902`；Apache-2.0 |
| **芯来科技 Nuclei** | 中国 | E203（蜂鸟）RV32IMC | ✗ 公开记录未见（FPGA/教学为主） | `riscv-mcu/e203_hbirdv2` → `rtl/`；Apache-2.0；商用 N100/N200/N300 不开源 |
| **Google** | 美国 | OpenTitan（与 lowRISC）、Open Se Cura（安全 ML SoC） | ✅ OpenTitan Earl Grey 2023-11 投片、2024-02 验证硅、量产；Open Se Cura 为参考设计 | `lowrisc/opentitan` → `hw/`；`opensecura.googlesource.com` → `hw/`；TPU 闭源 |
| **Microsoft** | 美国 | Caliptra（数据中心 RoT） | ◐ 随多家 SoC 集成，逐款流片未公开 | `chipsalliance/caliptra-rtl` → `src/`；Pluton 闭源 |
| **IBM** | 美国 | A2O / A2I（POWER，乱序/多线程）、Microwatt（顺序） | ◐ A2O 未产品化；Microwatt 计划 SKY130 Open MPW 流片，公开进度未见更新 | `OpenPOWERFoundation/a2o` → `rel/src/verilog/work`；`a2i`（VHDL）；`microwatt`（VHDL） |
| **Oracle / Sun** | 美国 | OpenSPARC T1 / T2 | ✅ UltraSPARC T1 90nm（2005）、T2 65nm（2007） | 官方发布包 → `design/`（无官方 GitHub 主仓） |
| **Western Digital** | 美国 | VeeR EH1 / EL2（RV32IMC） | ◐ 厂商称产品级；开源版无独立流片披露 | `chipsalliance/Cores-VeeR-EH1` → `design/`；`Cores-VeeR-EL2` |
| **SiFive** | 美国 | Rocket Chip（共同开发）、sifive-blocks 外设 IP | ✅ Rocket 多次流片（FE310/HiFive） | `chipsalliance/rocket-chip` → `src/main/scala/rocket/`；`sifive/sifive-blocks`；商用 U74/P670 闭源 |
| **lowRISC** | 英国 | Ibex（RV32IMC） | ✅ 作为 OpenTitan 的 CPU 流片 | `lowRISC/ibex` → `rtl/`；非营利组织 |
| **OpenHW Group** | 国际联盟 | CVA6（RV64GC 应用级） | ✅ Ariane 22nm FDX（1.7GHz 级） | `openhwgroup/cva6` → `core/`、`corev_apu/` |

**这一档的规律**

- **开源的是"上一代/边缘产品"，不是主力产品**：NVIDIA 开 NVDLA，不开 Hopper/Blackwell；平头哥开 C910，不开 C920；芯来开 E203，不开 N300；SiFive 开 Rocket，不开 U74/P670。
- **开源主体往往不是"总部"，而是联盟/子公司/合作项目**：OpenTitan 是 Google + lowRISC，CVA6 是 ETH + OpenHW，Caliptra 是 Microsoft + CHIPS Alliance，A2O 是 IBM → OpenPOWER Foundation。
- **许可证差异很大**：Apache-2.0（平头哥、芯来、CVA6）、BSD（Rocket/BOOM）、Solderpad（PULP）、MulanPSL-2.0（香山）、NVIDIA 自定义许可（NVDLA，免版税但含专利/商标条款）。

### 7.3 只开源硬件周边，没有核心 RTL（8 家，L3）

| 企业 | 地区 | 开源的硬件周边 | 为什么不算核心 RTL | 代表项目 |
|---|---|---|---|---|
| **AMD（含 Xilinx）** | 美国 | OpenSIL 固件、GPUOpen/ROCm 软件、Xilinx FINN/PYNQ/Vitis 库 | Ryzen/RDNA/CDNA 的 CPU/GPU RTL 闭源；FINN 是 FPGA DNN 加速器 | `Xilinx/finn`、AMD OpenSIL |
| **Intel** | 美国 | OPAE、OpenVINO、oneAPI、FPGA 参考设计 | Xeon/Arc 的 CPU/GPU RTL 闭源 | `OPAE/opae-sdk` |
| **Qualcomm** | 美国 | Hexagon LLVM 后端、FastRPC、AI Hub 工具 | Snapdragon 的 CPU/GPU/NPU RTL 闭源 | `github.com/quic` |
| **Broadcom** | 美国 | SAI、OpenNSL、OF-DPA 网络接口 | Tomahawk/Trident 交换芯片 RTL 闭源 | `opencomputeproject/SAI` |
| **Arm** | 英国 | CMSIS、Compute Library、Mbed OS | CPU/GPU/NPU RTL 只授权，不开放 | `ARM-software/*` |
| **Tenstorrent** | 加拿大/美国 | riscv-ocelot（BOOM 衍生乱序核）、tt-metal/tt-forge 全栈软件 | Ascalon 商用 IP 未公开 RTL；Ocelot 是学术核的衍生 | `tenstorrent/riscv-ocelot`、`tt-metal` |
| **芯原 VeriSilicon** | 中国 | 在 Open Se Cura 中开源 ISP IP，提供 SoC/后端 | 商用 IP 不开源 | Open Se Cura `hw/` |
| **地平线 Horizon** | 中国 | TogetherROS、OpenExplorer（部分） | BPU RTL 闭源 | `HorizonRobotics/togetheros` |

### 7.4 没有公开核心 RTL 的企业（30 家，L4 或完全闭源）

| 企业 | 地区 | 开源的到底是什么 | 核心 RTL 状态 | 代表产品 |
|---|---|---|---|---|
| **昆仑芯（百度）** | 中国 | PaddlePaddle 等 AI 框架/软件 | 闭源 | 昆仑 1/2 |
| **字节跳动** | 中国 | 无芯片相关开源；开源物是基础软件/算法 | 闭源 | 无公开芯片 |
| **燧原 Enflame** | 中国 | 无公开 RTL；TopsRider 软件闭源 | 闭源 | 邃思 |
| **寒武纪 Cambricon** | 中国 | 无公开 RTL；BANG/CNNL 为商用 SDK（未见公开源码） | 闭源 | MLU |
| **华为海思 HiSilicon** | 中国 | OpenHarmony、MindSpore、CANN（部分） | 闭源 | 麒麟/昇腾 |
| **壁仞 Biren** | 中国 | 无公开 RTL | 闭源 | BR100 |
| **摩尔线程** | 中国 | Torch-MUSA 等软件开源；MUSA SDK 部分开放 | 闭源 | MTT GPU |
| **天数智芯 Iluvatar** | 中国 | 无公开 RTL | 闭源 | 天垓/智铠 |
| **黑芝麻 Black Sesame** | 中国 | 无公开 RTL | 闭源 | 华山/武当 |
| **海光 Hygon** | 中国 | 无公开 RTL（x86 授权） | 闭源 | 深算 |
| **飞腾 Phytium** | 中国 | 无公开 RTL（Arm 授权） | 闭源 | 腾云/腾锐 |
| **申威 Sunway** | 中国 | 无公开 RTL | 闭源 | SW26010 |
| **兆芯 Zhaoxin** | 中国 | 无公开 RTL（x86 授权） | 闭源 | 开先/开胜 |
| **中兴 ZTE** | 中国 | 无公开 RTL | 闭源 | 珠峰 |
| **紫光展锐 UNISOC** | 中国 | 无公开 RTL | 闭源 | 唐古拉/虎贲 |
| **阿里云** | 中国 | 倚天 710（ARM）RTL 闭源；平头哥见 §7.2 | 闭源 | 倚天 710 |
| **全志 Allwinner** | 中国 | Tina Linux BSP、sunxi 文档 | 闭源；D1 内置平头哥开源 C906 核，但 SoC RTL 不开源 | D1 |
| **瑞芯微 Rockchip** | 中国 | Linux BSP、RKNN 工具链（部分） | 闭源 | RK3588 |
| **晶晨 Amlogic** | 中国 | BSP/文档 | 闭源 | S905 |
| **赛昉 StarFive** | 中国 | VisionFive SDK、OpenHarmony 支持 | 闭源；JH7110 用 SiFive U74 | VisionFive |
| **乐鑫 Espressif** | 中国 | ESP-IDF、BSP/示例 | 闭源 | ESP32 |
| **沁恒 WCH** | 中国 | OpenWCH SDK/示例 | 闭源 | CH32V |
| **兆易 GigaDevice** | 中国 | GD32 SDK | 闭源；GD32V 用 Nuclei 核 | GD32V |
| **腾讯** | 中国 | Tengine、TencentOS | 闭源 | 紫霄/沧海/玄灵 |
| **龙芯 Loongson** | 中国 | LoongArch ISA、OpenLoong 社区 | 闭源 | 3A6000 |
| **Apple** | 美国 | Darwin、Swift、MLX | 闭源 | M/A 系列 |
| **Samsung** | 韩国 | Tizen、ONE | 闭源 | Exynos |
| **Tesla** | 美国 | 无公开 RTL | 闭源 | FSD/Dojo |
| **Meta** | 美国 | OCP 硬件规范 | 闭源 | MTIA |
| **Amazon** | 美国 | Neuron SDK | 闭源 | Graviton/Trainium |

> 此外，**Marvell、Cerebras、SambaNova、Groq、Graphcore、Esperanto、Ventana、Ampere、Andes**，以及国内的**比特大陆、嘉楠、沐曦、景嘉微、中昊芯英、希姆计算**等也没有公开核心 RTL；开源物以编译器/SDK 为主，未单列。

### 7.5 六个常见误解

1. **"RISC-V 是开源的，所以 RISC-V 芯片也是开源的"**——错。RISC-V 只是 ISA 规范；平头哥 C920、SiFive P670、Andes AX65 都是 RISC-V，但 RTL 闭源。
2. **"AMD 开源了 ROCm/OpenSIL，所以 AMD 芯片开源"**——错。ROCm 是软件栈，OpenSIL 是固件；Ryzen/RDNA 的 RTL 没有公开。
3. **"NVIDIA 开源了 NVDLA，所以 NVIDIA GPU 开源"**——错。NVDLA 是独立的 DNN 加速器 IP，GPU 的 SM/Tensor Core 从未开源。
4. **"全志 D1 用了开源 C906，所以 D1 是开源芯片"**——错。D1 的 SoC 顶层、总线、外设、DDR 控制器都闭源；开源的只是其中的 CPU 核。
5. **"蜂鸟 E203 开源，所以芯来的核都开源"**——错。E203 是教学/开源核；N100/N200/N300 是商用 IP，需要授权。
6. **"开源了上一代，就等于开源了当前产品"**——错。C910 vs C920、E203 vs N300、Rocket vs U74、NVDLA vs Orin DLA，都是"开源旧核、保留主力"。

### 7.6 为什么大厂不爱开 RTL

- **IP 是核心资产**：CPU/GPU/NPU 的 RTL 直接对应授权费与毛利，开源等于放弃护城河。
- **"最后一公里"很贵**：开源 RTL 只是起点，后面还有 DFT、memory compiler、UPF、时序收敛、封装、测试、量产；大厂不愿意把整套后端能力一起送出去。
- **安全/合规/出口管制**：高性能核的 RTL 涉及出口管制与安全审查，开源的法律风险高。
- **生态锁定**：CUDA、ROCm、CANN、MUSA 的护城河在软件，不在 RTL；开源 RTL 对生态没有直接收益。
- **用旧核/边缘产品做开源**：既拿到了社区口碑与人才，又不威胁主力产品，这是目前最主流的策略。
- **学术合作是例外**：MIAOW（AMD 资助）、BOOM/Gemmini（Berkeley）、CVA6（ETH/OpenHW）、OpenTitan（Google/lowRISC）都是"企业出钱/出人 + 学术/联盟执行"的模式。

---

## 附录：术语与配套工具

- **RVV**：RISC-V Vector Extension；**RoCC**：Rocket Custom Coprocessor 接口；**CGRA**：粗粒度可重构阵列；**RoT**：Root of Trust；**NoC**：片上网络；**SPM**：便签式存储器；**BSV**：Bluespec SystemVerilog；**HLS**：高层次综合。
- **tape-out**：投片；**bring-up**：回片点亮；**P&R**：布局布线；**PPA**：功耗/性能/面积。
- **配套框架（非设计条目）**：Chipyard、ESP、OpenPiton 工具链、Bender、Verilator、Firrtl/Chisel。
- **建模/仿真工具（非 RTL）**：Timeloop + Accelergy（DNN 数据流/代价建模）、SCALE-Sim（systolic array 模拟）、gem5（体系结构模拟）、Sniper、Ramulator。
