# 基于 Au@ZIF-8 核壳 SERS 探针检测巨噬细胞内源性硫化氢（H₂S）的技术方案

## 摘要

本方案旨在设计并构建一种基于 Au@ZIF-8 核壳结构的表面增强拉曼散射（SERS）探针，用于特异性检测不同表型巨噬细胞（M0/M1/M2）中的内源性硫化氢（H₂S）含量。该探针采用 Au@4-MBN@Ag 作为核心 SERS 传感单元，外部包覆 ZIF-8 金属有机框架（MOF）作为保护和选择性渗透壳层。该设计不仅能实现对活细胞内 nM 级 H₂S 的高灵敏度检测，还能有效避免细胞内复杂生物分子的干扰，为研究 H₂S 在巨噬细胞极化过程中的生物学功能提供可靠的分析工具。

---

## 一、 探针设计原理与检测机制

### 1.1 核心结构设计：Au@4-MBN@Ag@ZIF-8

该 SERS 探针由内向外分为四层结构，各层功能如下：

1.  **Au NPs 核心（~15 nm）**：提供基础的 SERS 增强电磁场。
2.  **拉曼报告分子层（4-MBN）**：4-巯基苯甲腈（4-mercaptobenzonitrile, 4-MBN）通过 Au-S 键自组装在金纳米颗粒表面。其在 2228 cm⁻¹ 处有强烈的 -C≡N 伸缩振动拉曼峰，处于细胞拉曼背景的“静默区”（1800-2800 cm⁻¹），可实现无背景干扰的检测 [1] [2]。
3.  **Ag 壳层（H₂S 响应层）**：银壳包裹在 Au@4-MBN 外部，进一步增强 SERS 信号。当环境中存在 H₂S 时，Ag 会与 H₂S 发生反应生成硫化银（Ag₂S）。由于 Ag₂S 的等离子体共振效应远弱于 Ag，随着 H₂S 浓度的增加，Ag 壳层被消耗，SERS 信号强度会产生浓度依赖性的衰减（“Turn-off”模式）[1]。
4.  **ZIF-8 外壳层**：ZIF-8 具有高度有序的微孔结构（孔径 ~0.34 nm），只允许 H₂S 等小分子气体进入，而将大分子蛋白质、多肽等阻挡在外，赋予探针极高的选择性和抗生物污染能力 [3]。此外，ZIF-8 具有良好的生物相容性，能促进巨噬细胞的内吞摄取 [4]。

### 1.2 H₂S 与巨噬细胞极化的生物学关联

巨噬细胞的极化状态（M1/M2）与其内源性 H₂S 含量密切相关。研究表明：
*   **M1 极化（促炎）**：在 LPS 或 IFN-γ 刺激下，巨噬细胞内源性 H₂S 产生酶（如 CSE）表达下调，导致早期（24 h 内）H₂S 浓度显著降低，以促进促炎细胞因子的分泌 [5]。
*   **M2 极化（抗炎/组织修复）**：在 IL-4 或 IL-13 刺激下，H₂S 信号通路通常被激活，促进线粒体生物合成和脂肪酸氧化，H₂S 浓度相对较高 [5]。

因此，通过 SERS 探针定量监测 M0、M1 和 M2 巨噬细胞内 H₂S 的动态变化，对于揭示其极化机制具有重要意义。

---

## 二、 探针制备步骤

### 2.1 试剂准备

*   氯金酸（HAuCl₄）、柠檬酸钠、硝酸银（AgNO₃）、抗坏血酸（AA）
*   4-巯基苯甲腈（4-MBN）
*   聚乙烯吡咯烷酮（PVP，Mw=55000）
*   六水合硝酸锌（Zn(NO₃)₂·6H₂O）、2-甲基咪唑（2-MIM）

### 2.2 步骤一：Au@4-MBN 的制备

1.  **Au NPs 合成**：采用经典柠檬酸钠还原法。将 100 mL HAuCl₄ (0.01 wt%) 溶液加热至沸腾，迅速加入 3 mL 柠檬酸钠 (1 wt%)，继续沸腾 30 min 直至溶液变为酒红色，冷却至室温。
2.  **4-MBN 修饰**：向上述 Au NPs 溶液中加入适量 4-MBN 乙醇溶液（终浓度约 10 μM），室温避光搅拌 12 h。离心洗涤去除未结合的 4-MBN，重悬于超纯水中。

### 2.3 步骤二：Au@4-MBN@Ag 的制备

1.  **Ag 壳层包覆**：在剧烈搅拌下，向 Au@4-MBN 溶液中依次加入适量的 AgNO₃ 溶液和抗坏血酸（AA）溶液。
2.  通过控制 AgNO₃ 和 AA 的加入量和反应时间，调节 Ag 壳层的厚度（建议控制在 2-5 nm 以获得最佳 SERS 增强和 H₂S 响应灵敏度）。
3.  离心洗涤，收集 Au@4-MBN@Ag 纳米颗粒。

### 2.4 步骤三：ZIF-8 壳层原位生长（Au@4-MBN@Ag@ZIF-8）

由于金属表面与 ZIF-8 亲和力弱，需先用 PVP 进行表面改性：
1.  **PVP 修饰**：将 Au@4-MBN@Ag 沉淀重悬于 PVP 溶液（25.5 mg/mL）中，室温搅拌 24 h，离心收集。
2.  **ZIF-8 生长**：将 PVP 修饰的颗粒分散于甲醇中。分别配制 7.5 mM 的 2-甲基咪唑甲醇溶液和 7.5 mM 的 Zn(NO₃)₂ 甲醇溶液。
3.  将上述两种前驱体溶液等体积混合后，立即加入纳米颗粒分散液中。在 50°C 下静置反应 2 h。
4.  离心（8000 rpm, 10 min），用甲醇洗涤 3 次，最终分散于 PBS 或细胞培养基中备用。

---

## 三、 巨噬细胞极化及 SERS 检测流程

### 3.1 细胞培养与极化诱导

选用 RAW 264.7 鼠源巨噬细胞系作为模型。

| 表型 | 诱导条件 | 培养时间 | 预期 H₂S 水平变化 |
| :--- | :--- | :--- | :--- |
| **M0 (未极化)** | 常规 DMEM 培养基 (含 10% FBS) | 24 h | 基础水平 |
| **M1 (促炎)** | LPS (100 ng/mL) + IFN-γ (20 ng/mL) | 24 h | **降低**（CSE 表达下调） |
| **M2 (抗炎)** | IL-4 (20 ng/mL) + IL-13 (20 ng/mL) | 24 h | **升高/维持** |

### 3.2 探针孵育与细胞毒性评估

1.  **CCK-8 毒性测试**：使用不同浓度（0-100 μg/mL）的探针与细胞共孵育 24 h，评估 ZIF-8 壳层带来的生物相容性，确定安全工作浓度（通常 20-50 μg/mL 为宜）。
2.  **探针内吞**：将处于对数生长期的巨噬细胞接种于共聚焦培养皿中。加入适宜浓度的 Au@4-MBN@Ag@ZIF-8 探针，孵育 4-6 h 以确保充分的细胞摄取（内吞作用）。

### 3.3 活细胞内 SERS 成像与 H₂S 定量分析

1.  **清洗**：用 PBS 洗涤细胞 3 次，去除未被摄取的胞外探针。
2.  **拉曼检测**：使用共聚焦拉曼显微镜（激发波长推荐 785 nm，以降低细胞自发荧光和光损伤）。
3.  **信号采集**：
    *   聚焦于细胞内区域，采集 2228 cm⁻¹ 处（4-MBN 的 -C≡N 峰）的 SERS 信号。
    *   由于 Ag 壳层与 H₂S 反应生成 Ag₂S，该峰的强度会**随 H₂S 浓度的升高而降低**。
4.  **数据处理**：
    *   根据预先建立的 SERS 强度与 H₂S 浓度的标准曲线，计算细胞内 H₂S 的绝对浓度或相对变化量。
    *   对比 M0、M1、M2 三组细胞的 2228 cm⁻¹ 峰强：**M1 组峰强最高**（H₂S 最少，Ag 壳保留最多）；**M2 组峰强相对较低**（H₂S 较多，Ag 壳被消耗）。

---

## 四、 关键参数与优化建议

1.  **ZIF-8 壳层厚度**：过厚的 ZIF-8 会阻碍电磁场增强，降低 SERS 灵敏度；过薄则无法有效保护 Ag 壳层免受细胞内其他活性硫物质（如谷胱甘肽 GSH）的干扰。建议通过控制反应时间将厚度优化在 10-20 nm 之间。
2.  **Ag 壳层的均匀性**：Ag 壳层的完整性直接决定了 H₂S 响应的动态范围。必须确保 4-MBN 修饰后，Ag 能均匀沉积在 Au 表面。
3.  **内参校准（进阶设计）**：若需更精确的定量，可设计双拉曼报告分子体系（比率型探针）。例如，将另一种不受 H₂S 影响的拉曼分子嵌入 Au 核心内部作为内标，通过计算特征峰的强度比值（I_响应 / I_内标），消除探针浓度分布不均带来的误差。

---

## 五、 参考文献

[1] Zhang, W. S., Wang, Y. N., & Xu, Z. R. (2020). High sensitivity and non-background SERS detection of endogenous hydrogen sulfide in living cells using core-shell nanoparticles. *Analytica chimica acta*, 1094, 106-112.
[2] He, J., Qi, P., Zhang, D., Zeng, Y., Zhao, P., & Wang, P. (2023). Determination of sulfide in complex biofilm matrices using silver-coated, 4-mercaptobenzonitrile-modified gold nanoparticles, encapsulated in ZIF-8 as surface-enhanced Raman scattering nanoprobe. *Microchimica Acta*, 190(12), 475.
[3] Zhou, Y., Mazur, F., Fan, Q., & Chandrawati, R. (2022). Synthetic nanoprobes for biological hydrogen sulfide detection and imaging. *View*, 3(3), 20210008.
[4] Kota, D., et al. (2021). Low doses of zeolitic imidazolate framework-8 (ZIF-8) nanoparticles exhibit good biocompatibility. *Journal of Hazardous Materials*.
[5] Sun, F., Luo, J. H., Yue, T. T., Wang, F. X., Yang, C. L., Zhang, S., ... & Wang, C. Y. (2020). The role of hydrogen sulphide signalling in macrophage activation. *Immunology*, 162(1), 3-10.
