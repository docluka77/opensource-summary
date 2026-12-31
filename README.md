# 开源数字芯片设计地图（2026）

> 46 个可获取 RTL 的数字芯片设计 + 49 家芯片企业的开源盘点。加速器优先、CPU 其次；每条标注论文/仓库来源、实现语言、流片状态与 RTL 代码目录，并提供仓库/RTL 直达链接。

## 快速入口

| 文件 | 内容 |
|---|---|
| [`open-source-silicon-2026.html`](open-source-silicon-2026.html) | **设计清单（推荐）**：46 个设计，可搜索、按类别/流片状态筛选，仓库与 RTL 路径可点击 |
| [`enterprise-open-source-2026.html`](enterprise-open-source-2026.html) | **企业图谱（推荐）**：49 家企业，按“是否有核心 RTL 开源”分三档，可筛选 |
| [`open-source-silicon-2026.md`](open-source-silicon-2026.md) | 完整报告：分类表（含“链接”列）、逐节点评、选型建议、检索方法、第 7 章企业维度 |
| [`open-source-silicon-2026.csv`](open-source-silicon-2026.csv) | 46 行设计数据，含仓库链接与 RTL 链接（UTF-8 BOM，Excel 可直接打开） |
| [`enterprise-open-source-2026.csv`](enterprise-open-source-2026.csv) | 49 行企业数据 |

本地浏览：直接双击两个 HTML 即可，无需服务器；两个页面顶部可以互相跳转。

## 常用直达链接（仓库 / RTL）

| 设计 | 仓库 | RTL 目录 |
|---|---|---|
| Gemmini | [ucb-bar/gemmini](https://github.com/ucb-bar/gemmini) | [src/main/scala/gemmini](https://github.com/ucb-bar/gemmini/tree/master/src/main/scala/gemmini) |
| NVDLA | [nvdla/hw](https://github.com/nvdla/hw) | [vmod](https://github.com/nvdla/hw/tree/nvdlav1/vmod) |
| Ara | [pulp-platform/ara](https://github.com/pulp-platform/ara) | [hardware](https://github.com/pulp-platform/ara/tree/main/hardware) |
| Spatz | [pulp-platform/spatz](https://github.com/pulp-platform/spatz) | [hw](https://github.com/pulp-platform/spatz/tree/main/hw) |
| XiangShan（香山） | [OpenXiangShan/XiangShan](https://github.com/OpenXiangShan/XiangShan) | [src/main/scala/xiangshan](https://github.com/OpenXiangShan/XiangShan/tree/kunminghu-v3/src/main/scala/xiangshan) |
| BOOM / SonicBOOM | [riscv-boom/riscv-boom](https://github.com/riscv-boom/riscv-boom) | [src/main/scala](https://github.com/riscv-boom/riscv-boom/tree/master/src/main/scala) |
| OpenC910 | [T-Head-Semi/openc910](https://github.com/T-Head-Semi/openc910) | [C910_RTL_FACTORY/gen_rtl](https://github.com/T-Head-Semi/openc910/tree/main/C910_RTL_FACTORY/gen_rtl) |
| CVA6（Ariane） | [openhwgroup/cva6](https://github.com/openhwgroup/cva6) | [core](https://github.com/openhwgroup/cva6/tree/master/core) |
| OpenTitan | [lowrisc/opentitan](https://github.com/lowrisc/opentitan) | [hw](https://github.com/lowrisc/opentitan/tree/master/hw) |
| CV32E40P（RI5CY） | [openhwgroup/cv32e40p](https://github.com/openhwgroup/cv32e40p) | [rtl](https://github.com/openhwgroup/cv32e40p/tree/master/rtl) |
| C906（玄铁） | [XUANTIE-RV/openc906](https://github.com/XUANTIE-RV/openc906) | [C906_RTL_FACTORY/gen_rtl](https://github.com/XUANTIE-RV/openc906/tree/main/C906_RTL_FACTORY/gen_rtl) |
| Celerity | [opencelerity.org](https://opencelerity.org/) | [bsg_manycore/v](https://github.com/bespoke-silicon-group/bsg_manycore/tree/master/v) |

完整 46 条的链接在 `open-source-silicon-2026.md` 每个设计表的最后一列“链接”，以及 HTML 表格的路径/仓库文字上。

## 统计口径

**设计：46 项**

- 加速器 17 / CPU 27 / 安全 SoC 2
- 流片：✅ 23 项有公开投片/回片/量产证据；◐ 6 项为物理实现或间接流片；✗ 16 项未见公开流片；— 1 项为可综合 CGRA 生成器
- **流片是加分项，不是门槛**：未流片但重要的设计（Ara、SIGMA、MAERI、Mempool 等）同样收录

**企业：49 家**

- 🟢 L2 核心 RTL 开源：11 家（NVIDIA、平头哥、芯来、Google、Microsoft、IBM、Oracle、WDC、SiFive、lowRISC、OpenHW）
- 🟡 L3 仅硬件周边：8 家（AMD、Intel、Qualcomm、Broadcom、Arm、Tenstorrent、芯原、地平线）
- 🔴 L4 无公开核心 RTL：30 家（昆仑芯、字节、燧原、寒武纪、华为海思、全志、瑞芯微等）

## 几条结论

1. 加速器开源生态是“两超多强”：Berkeley（Gemmini/Chipyard）与 PULP（Ara/Spatz/Snitch/Occamy/RedMule）两条线贡献了大多数能跑完整栈的设计。
2. 真正走到硅上的开源加速器，几乎都依附于一个大 SoC：Gemmini 依附 Chipyard，Spatz/Snitch 依附 Occamy，Ibex 依附 OpenTitan。
3. CPU 侧的开源与流片记录最完整：从 32 位 MCU（SERV/PicoRV32/SCR1/CV32E40P）到应用级（CVA6/OpenC910）再到高性能乱序（BOOM/XiangShan），每一档都有硅验证样本。
4. Transformer/LLM 加速器是开源洼地：SpAtten/A3/ELSA/FACT 均未开源 RTL，能用的是通用 GEMM 引擎（RedMule）与可编程向量/多核平台（Spatz/Occamy）。
5. 企业开源大多停在“上一代/边缘产品”：NVDLA 而非 GPU、C910 而非 C920、E203 而非 N300、Rocket 而非 U74。

## 数据说明

- 数据核对至 **2026-10-20**；RTL 路径为默认分支下的相对路径，克隆后以 README、`filelist.f`、`Bender.yml` 或 `*.core` 为准。
- “未见公开流片”只代表没有公开证据，不代表不能流片；“已流片”区分投片、回片点亮与量产。
- 各设计的代码与文档版权归原项目所有，使用时以各仓库 LICENSE 为准。
- 本清单为公开信息整理，如发现事实错误，欢迎提 Issue/PR 指正。

## 引用这份清单

[引用信息](CITATION.cff)对应本资料汇编。请注明所用快照的提交号。若引用具体设计或复用其 RTL，请按[第三方来源说明](THIRD_PARTY_NOTICES.md)查找原始论文、仓库和相应版本的许可。

## 版权与许可

Copyright (c) 2026 docluka77

| 复用对象 | 适用许可 |
| --- | --- |
| Markdown、CSV 及网页中的原创分析、注释和受保护的资料选择与编排，包括脚本中嵌入的清单内容 | [CC BY 4.0](LICENSES/CC-BY-4.0.txt) |
| 网页的原创 HTML 结构、CSS 样式和 JavaScript 程序逻辑 | [MIT](LICENSES/MIT.txt) |

转载或改编原创内容时，请注明作者和来源、链接许可协议，并标明所作修改。可按下例署名，并根据实际情况调整修改说明。

> docluka77，《[开源数字芯片设计地图（2026）](https://github.com/docluka77/opensource-summary)》，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。本文节选了部分条目并调整了排序。

复用完整网页时，还需保留代码的 MIT 版权及许可声明。客观事实与第三方材料的权利范围见[根目录许可说明](LICENSE)。
