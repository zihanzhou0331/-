# Au@ZIF-8 核壳 SERS 探针制备与构建技术指南

**作者：** Manus AI
**日期：** 2026年3月24日

## 摘要

表面增强拉曼光谱（Surface-Enhanced Raman Spectroscopy, SERS）是一种具有单分子级灵敏度的无损检测技术。然而，传统金属纳米颗粒 SERS 基底在实际应用中常面临稳定性差、对目标分子吸附能力弱等挑战。将贵金属纳米颗粒（如 Au、Ag）与金属有机框架（Metal-Organic Frameworks, MOFs）结合，构建核壳结构（如 Au@ZIF-8），是解决上述问题的有效策略。ZIF-8（沸石咪唑酯骨架-8）不仅具有优异的热稳定性和化学稳定性，其丰富的孔隙结构还能富集目标分子，并作为分子筛实现选择性检测。本文系统总结了 Au@ZIF-8 核壳 SERS 探针的制备原理、详细合成步骤、关键参数控制及应用场景，为相关领域的研究人员提供技术参考。

## 一、 制备原理与设计策略

Au@ZIF-8 核壳 SERS 探针的构建主要依赖于在金纳米颗粒（Au NPs 或 AuNRs）表面原位生长 ZIF-8 壳层。由于纯金表面与 ZIF-8 前驱体（Zn²⁺ 和 2-甲基咪唑）之间的相互作用较弱，直接包覆通常会导致单独的 ZIF-8 晶体成核。因此，**表面配体交换与修饰**是实现均匀核壳结构的关键步骤 [1]。

常用的表面修饰剂为聚乙烯吡咯烷酮（PVP）。PVP 的吡咯烷酮环中的氧原子和氮原子可与 Zn²⁺ 发生配位作用，从而在金纳米颗粒表面形成局部高浓度的金属离子区域，诱导 ZIF-8 在金表面异相成核并外延生长，最终形成致密的壳层 [2]。

## 二、 详细合成步骤

基于不同形貌的金核（球形或棒状），Au@ZIF-8 的制备流程略有差异，但总体遵循“金核合成 → 表面修饰 → ZIF-8 壳层生长”的三步法。

### 2.1 球形 Au@ZIF-8 核壳结构制备

球形 Au@ZIF-8 结构在挥发性有机物（VOCs）气体检测和食品安全领域应用广泛。以下为经典的合成路线 [3] [4]：

**1. 金纳米颗粒（Au NPs）的制备**
采用经典的柠檬酸钠还原法制备 15 nm 的金纳米颗粒。
- 将 100 mL 氯金酸（HAuCl4，0.01 wt%）水溶液加入圆底烧瓶中，加热至沸腾。
- 在剧烈搅拌下，快速加入 3 mL 柠檬酸钠水溶液（1 wt%）。
- 溶液颜色在几分钟内由浅黄色变为酒红色，继续加热沸腾 30 分钟以确保反应完全。
- 冷却至室温，得到柠檬酸根稳定的 Au NPs 溶胶。

**2. PVP 表面修饰**
- 取 20 mL 上述 Au NPs 溶胶，加入 400 μL PVP 水溶液（25.5 mg/mL，Mw=55000）。
- 在室温下持续搅拌 24 小时，使 PVP 充分替换金表面的柠檬酸根配体。
- 通过离心收集 PVP-Au NPs，并重新分散于少量溶剂中备用。

**3. ZIF-8 壳层生长**
通过控制反应条件，可以制备单核或多核的 Au@ZIF-8 结构。以单核壳结构为例：
- 将浓缩的 PVP-Au NPs（约 5 μL）转移至烧瓶中，加入 5 mL 2-甲基咪唑（Hmim）甲醇溶液（7.5 mM）。
- 轻轻摇晃混合均匀后，一次性加入 5 mL 硝酸锌（Zn(NO3)2）甲醇溶液（7.5 mM）。
- 将混合液在 50°C 下静置加热 2 小时（不搅拌）。
- 反应结束后，离心（如 7000 g，10 分钟）收集淡红色浑浊产物，并用甲醇洗涤数次。

### 2.2 金纳米棒 AuNRs@ZIF-8 制备

金纳米棒（AuNRs）具有各向异性的结构，表现出两个局域表面等离子体共振（LSPR）吸收峰，在 SERS 增强和光热治疗方面具有独特优势 [5] [6]。

**1. 金纳米棒（AuNRs）的制备（晶种法）**
- **晶种液制备：** 将 250 μL HAuCl4 (0.01 M) 加入 10 mL CTAB (0.1 M) 溶液中，剧烈搅拌下加入 600 μL 冰冷的 NaBH4 (0.01 M)，溶液变棕色。30°C 静置 2 小时。
- **生长液制备：** 依次混合 40 mL CTAB (4 mM)、2 mL HAuCl4 (0.01 M) 和 400 μL AgNO3 (0.01 M)，用 HCl 调节 pH 至 1，加入 320 μL 抗坏血酸（AA, 0.1 M）使溶液褪色。
- **生长：** 将 400 μL 晶种液加入生长液中，30°C 静置 4 小时以上。离心收集 CTAB 稳定的 AuNRs。

**2. PVP 配体交换**
由于 CTAB 结合力较强，需进行充分的配体交换：
- 将 5 g PVP 溶解于 100 mL N,N-二甲基甲酰胺（DMF）中。
- 将离心得到的 AuNRs 重悬于上述 PVP/DMF 溶液中，剧烈搅拌 2~4 小时。
- 离心收集 PVP 修饰的 AuNRs，并分散于甲醇中。

**3. ZIF-8 壳层生长**
- 取 2 mL PVP-AuNRs 甲醇溶液，依次加入 2 mL 2-甲基咪唑甲醇溶液（13~22 mM）和 2 mL 硝酸锌甲醇溶液（6.5~13 mM）。
- 在室温下剧烈搅拌 1~2 小时。
- 离心（6000 rpm，5 分钟）收集产物，用甲醇洗涤两次。

## 三、 关键参数与形貌控制

为了获得最佳的 SERS 性能，需要对 Au@ZIF-8 的结构参数进行精细调控：

| 调控参数 | 影响与机制 |
| :--- | :--- |
| **PVP 分子量与浓度** | PVP 是引导 ZIF-8 成核的关键。分子量过低或浓度不足会导致包覆不均匀；浓度过高则可能引起纳米颗粒团聚。通常使用 Mw=55000 的 PVP [2]。 |
| **Zn²⁺ 与 2-MIM 的摩尔比** | 影响 ZIF-8 的成核速率和晶体尺寸。较高的配体/金属比通常有利于形成较小的 ZIF-8 晶体和较薄的壳层。 |
| **反应温度与时间** | 室温下反应通常得到较薄的壳层（如 3~15 nm）；升高温度（如 50°C）或延长反应时间会显著增加壳层厚度（可达 50 nm 以上）[1]。 |
| **Au NPs 的浓度** | 影响单核与多核结构的形成。高浓度的 Au NPs 倾向于形成多核包裹的结构，而低浓度下更容易形成单核结构 [2]。 |
| **溶剂体系** | 甲醇是最常用的溶剂，有利于 ZIF-8 的快速成核与生长。水相体系虽然更环保，但反应动力学较难控制，容易产生单独的 ZIF-8 晶体。 |

**壳层厚度对 SERS 性能的影响：**
在 SERS 检测中，电磁场增强（EM）随距离呈指数衰减。因此，ZIF-8 壳层厚度至关重要。研究表明，壳层厚度为 3 nm 的 Au@ZIF-8 探针对挥发性有机物（如甲苯）表现出最强的 SERS 信号。当壳层厚度增加到 15 nm 或 50 nm 时，目标分子距离金核表面过远，导致 SERS 信号显著降低 [1]。

## 四、 性能表征与应用

### 4.1 表征方法
- **形貌表征：** 扫描电子显微镜（SEM）和透射电子显微镜（TEM）用于观察核壳结构、壳层厚度和颗粒均一性。ZIF-8 通常呈现正十二面体形貌。
- **结构与成分分析：** X射线衍射（XRD）用于确认金和 ZIF-8 的晶体结构；能谱仪（EDS）Mapping 用于证明 Au、Zn、N 元素的空间分布。
- **光学性质：** 紫外-可见吸收光谱（UV-Vis）监测 LSPR 峰的红移。例如，AuNRs 包覆 ZIF-8 后，其吸收峰通常会红移 10~20 nm，这是由于周围介质折射率的改变所致 [5] [6]。

### 4.2 SERS 应用场景
1. **气体检测：** 利用 ZIF-8 的多孔性和吸附能力，Au@ZIF-8 探针可用于检测极难吸附的挥发性有机物（VOCs），如甲苯、乙苯等，甚至可实现吸附/脱附过程的实时原位监测 [1]。
2. **食品安全与环境监测：**
   - 结合拉曼报告分子（如 4-MBA），Au@ZIF-8 纸基传感器可用于高灵敏检测肉类腐败产生的生物胺（如腐胺、尸胺）[7]。
   - 对环境水体中的双酚 A（BPA）等内分泌干扰物进行快速检测，检测限可低至 0.1 mg/L [4]。
3. **生物医学：** AuNR@ZIF-8 结构兼具 SERS 成像和光热治疗（PTT）能力。ZIF-8 的孔道可高负载抗癌药物（如阿霉素 DOX），并在肿瘤微环境（弱酸性）或近红外光照射下实现药物的按需释放 [6]。

## 参考文献

[1] Chen, Q.-Q., et al. "Au@ZIF-8 Core–Shell Nanoparticles as a SERS Substrate for Volatile Organic Compound Gas Detection." *Analytical Chemistry*, 2021, 93(19), 7188–7195. https://pubs.acs.org/doi/10.1021/acs.analchem.0c05432
[2] Chen, L., et al. "Synthesis of Au@ZIF-8 single- or multi-core–shell structures for photocatalysis." *Chemical Communications*, 2014, 50, 8651-8654. https://pubs.rsc.org/en/content/articlehtml/2014/cc/c4cc02818j
[3] 袁阳涛, 等. "AuNRs@ZIF-8的制备及其表面增强拉曼散射光谱研究." *光电工程*, 2023, 50(6), 230029. https://www.oejournal.org/article/doi/10.12086/oee.2023.230029
[4] Xie, Y., et al. "Application of a Novel Au@ZIF-8 Composite in the Detection of Bisphenol A by Surface-Enhanced Raman Spectroscopy." *Foods*, 2023, 12(4), 813. https://pmc.ncbi.nlm.nih.gov/articles/PMC9956950/
[5] Huang, J., et al. "Metal organic framework-coated gold nanorod as an on-demand drug delivery platform for chemo-photothermal cancer therapy." *Journal of Nanobiotechnology*, 2021, 19, 219. https://pmc.ncbi.nlm.nih.gov/articles/PMC8287674/
[6] Zheng, G., et al. "Encapsulation of single plasmonic nanoparticles within ZIF-8 and SERS analysis of the MOF flexibility." *Small*, 2016, 12(17), 2254-2263.
[7] Kim, H., et al. "Au@ZIF-8 SERS paper for food spoilage detection." *Biosensors and Bioelectronics*, 2021, 179, 113063. https://www.sciencedirect.com/science/article/pii/S0956566321001007
