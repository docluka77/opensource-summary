# 开源数字芯片设计地图（2026）

> 43 个可获取 RTL 的数字芯片设计 + 49 家芯片企业的开源盘点。加速器优先、CPU 其次；每条标注论文/仓库来源、实现语言、流片状态与 RTL 代码目录。

## 快速入口

| 文件 | 内容 |
|---|---|
| [`open-source-silicon-2026.html`](open-source-silicon-2026.html) | **设计清单（推荐）**：43 个设计，可搜索、按类别/流片状态筛选，支持导出 CSV |
| [`enterprise-open-source-2026.html`](enterprise-open-source-2026.html) | **企业图谱（推荐）**：49 家企业，按“是否有核心 RTL 开源”分三档，可筛选 |
| [`open-source-silicon-2026.md`](open-source-silicon-2026.md) | 完整报告：分类表、逐节点评、选型建议、检索方法、第 7 章企业维度 |
| [`open-source-silicon-2026.csv`](open-source-silicon-2026.csv) | 43 行设计数据（UTF-8 BOM，Excel 可直接打开） |
| [`enterprise-open-source-2026.csv`](enterprise-open-source-2026.csv) | 49 行企业数据 |

本地浏览：直接双击两个 HTML 即可，无需服务器。两个页面顶部可以互相跳转。

## 统计口径

**设计：43 项**

- 加速器 17 / CPU 24 / 安全 SoC 2
- 流片：✅ 20 项有公开投片/回片/量产证据；◐ 6 项为物理实现或间接流片；✗ 16 项未见公开流片；— 1 项为可综合 CGRA 生成器
- **流片是加分项，不是门槛**：未流片但重要的设计（Ara、SIGMA、MAERI、Mempool 等）同样收录

**企业：49 家**

- 🟢 L2 核心 RTL 开源：11 家（NVIDIA、平头哥、芯来、Google、Microsoft、IBM、Oracle、WDC、SiFive、lowRISC、OpenHW）
- 🟡 L3 仅硬件周边：8 家（AMD、Intel、Qualcomm、Broadcom、Arm、Tenstorrent、芯原、地平线）
- 🔴 L4 无公开核心 RTL：30 家（昆仑芯、字节、燧原、寒武纪、华为海思、全志、瑞芯微等）

## 几条结论

1. 加速器开源生态是“两超多强”：Berkeley（Gemmini/Chipyard）与 PULP（Ara/Spatz/Snitch/Occamy/RedMule）两条线贡献了大多数能跑完整栈的设计。
2. 真正走到硅上的开源加速器，几乎都依附于一个大 SoC：Gemmini 依附 Chipyard，Spatz/Snitch 依附 Occamy，Ibex 依附 OpenTitan。
3. CPU 侧的开源与流片记录最完整：从 32 位 MCU（SERV/PicoRV32/SCR1）到应用级（CVA6/OpenC910）再到高性能乱序（BOOM/XiangShan），每一档都有硅验证样本。
4. Transformer/LLM 加速器是开源洼地：SpAtten/A3/ELSA/FACT 均未开源 RTL，能用的是通用 GEMM 引擎（RedMule）与可编程向量/多核平台（Spatz/Occamy）。
5. 企业开源大多停在“上一代/边缘产品”：NVDLA 而非 GPU、C910 而非 C920、E203 而非 N300、Rocket 而非 U74。

## 数据说明

- 数据核对至 **2026-10-20**；RTL 路径为默认分支下的相对路径，克隆后以 README、`filelist.f`、`Bender.yml` 或 `*.core` 为准。
- “未见公开流片”只代表没有公开证据，不代表不能流片；“已流片”区分投片、回片点亮与量产。
- 各设计的代码与文档版权归原项目所有，使用时以各仓库 LICENSE 为准。
- 本清单为公开信息整理，如发现事实错误，欢迎提 Issue/PR 指正。
