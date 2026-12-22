---
title: "PAUL: Uncertainty-Guided Partition and Augmentation for Robust Cross-View Geo-Localization under Noisy Correspondence"
title_zh: PAUL：噪声对应下不确定性引导的划分与增强鲁棒跨视角地理定位
authors: "Li, Zheng, Zhang, Xueyi, Guo, Yanming, Xie, Yuxiang, Ding, Zhaoyun, Cai, Siqi, Li, Haizhou, Lao, Mingrui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_PAUL_Uncertainty-Guided_Partition_and_Augmentation_for_Robust_Cross-View_Geo-Localization_under_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 4.0
evidence: 面向GPS漂移与噪声对应的鲁棒跨视角地理定位
tldr: 跨视角地理定位通常假设训练图像对完美对齐，但城市峡谷、电磁干扰与恶劣天气会引起GPS漂移，造成系统性对齐偏移与部分对应缺失。本文提出PAUL，利用不确定性引导的数据划分与增强策略，在噪声对应条件下稳健学习跨视角特征表示。实验表明该方法在存在对齐偏移的数据上显著提升定位鲁棒性与精度，为无人机等平台的卫星-视觉辅助定位提供了实用方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1009, \"height\": 452}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 376, \"height\": 799}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 526, \"height\": 1220}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 495, \"height\": 1145}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 285, \"height\": 648}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1127, \"height\": 2422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 390, \"height\": 730}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 318, \"height\": 594}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 379, \"height\": 707}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 287, \"height\": 533}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 377, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 696, \"height\": 674}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 674, \"height\": 695}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 864, \"height\": 864}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 384, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 4, \"index\": 20, \"width\": 376, \"height\": 799}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 376, \"height\": 799}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 377, \"height\": 799}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 1126, \"height\": 2421}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 4, \"index\": 24, \"width\": 694, \"height\": 1615}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 361, \"height\": 825}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 684, \"height\": 1593}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 8, \"index\": 27, \"width\": 1009, \"height\": 452}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 8, \"index\": 29, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 8, \"index\": 33, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 8, \"index\": 34, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 8, \"index\": 35, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 8, \"index\": 36, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 8, \"index\": 37, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 8, \"index\": 38, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 8, \"index\": 39, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 8, \"index\": 40, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-paul-uncertainty-guided-partition-and-augmentation-for-robust-cross-view-geo-localization-under-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 474, \"height\": 474}]"
motivation: 真实场景中GPS漂移导致跨视角图像对存在系统性对齐偏移，而现有方法假设训练数据完美对齐。
method: 提出PAUL，采用不确定性引导的样本划分与数据增强，在噪声对应条件下学习稳健的跨视角特征。
result: 在含对齐偏移的数据上定位鲁棒性与精度均得到提升。
conclusion: 该工作增强了卫星-视觉地理定位在GPS退化下的可靠性，但属于图像匹配定位而非多传感器紧耦合融合。
---

## Abstract
Cross-view geo-localization is a critical task for UAV navigation, event detection, and aerial surveying, which establish correspondence between drone-captured and satellite imagery. Most existing approaches embed cross-view data into a joint feature space to maximize similarity between paired images. However, these methods typically assume perfect alignment of image pairs in training data, an assumption that rarely holds in practical scenarios. In real-world conditions, factors such as urban canyon effects, electromagnetic interference, and adverse weather frequently induce GPS drift, resulting in systematic **alignment shifts** where only partial correspondences exist between image pairs. Despite its prevalence, this source of noisy correspondence has received limited attention in current research.To our best knowledge, this work presents the first systematic investigation of the **Noisy Correspondence in Cross-View Geo-Localization (NC-CVGL)** problem, specifically addressing the practical scenario where a significant portion of training pairs exhibit spatial misalignment due to GPS inaccuracies. To this end, we propose **PAUL** (**P**artition and **A**ugmentation by **U**ncertainty **L**earning), a framework that achieves noise-robust learning through three coordinated mechanisms: **Co-partition** separates noisy from clean samples using data uncertainty and loss patterns; **Co-augmentation** enhances high-confidence regions via local assessment; and **Co-training** refines learning through mutual supervision between dual networks.Unlike conventional noise-handling methods that filter or relabel noisy samples, PAUL effectively utilizes noisy data through this triple collaborative mechanism. Comprehensive experiments validate the effectiveness of individual components in PAUL, which consistently achieves superior performance over other competitive noisy-correspondence-driven methods in various noise ratios.

---

## 论文详细总结（自动生成）

# PAUL 论文结构化总结

## 1. 核心问题与研究动机

- **任务背景**：跨视角地理定位（CVGL）旨在将无人机（UAV）拍摄的图像与卫星图像匹配，是无人机导航、事件检测与航空测绘的关键技术。
- **核心痛点**：现有 CVGL 方法普遍假设训练图像对“完美对齐、空间重叠充分”，但真实采集中的城市峡谷、电磁干扰、恶劣天气等会引发 **GPS 漂移**，导致卫星瓦片与真实 UAV 位置发生系统性偏移，训练对仅存在**部分空间重叠**（semi-positive）。
- **问题定义**：作者首次系统提出 **NC-CVGL（Noisy Correspondence in Cross-View Geo-Localization）** 问题。与经典噪声对应（完全错配/语义错误）不同，NC-CVGL 的噪声源于坐标误差造成的**系统性对齐偏移**，噪声对仍保留大量有效信息。
- **现有方法不足**：传统噪声对应方法要么直接丢弃噪声样本，要么将其转为负样本/特征锚点，对 NC-CVGL 而言“完全排除”会浪费有价值信息；且多数 CVGL 工作只关注推理阶段鲁棒性，仍依赖干净训练数据。
- **实验佐证**：作者在文中展示 SOTA 模型 Sample4Geo 随噪声比例上升（0→0.3→0.6→0.9）性能显著下降（Cross-Area R@1 从 55.21% 降至 41.92%），说明该问题切实存在。

## 2. 方法论（PAUL 框架）

**核心思想**：从“激进过滤噪声”转向“**挖掘噪声中的潜在信号**”，通过三个协同机制实现噪声鲁棒学习，并基于两个独立初始化、共享架构的 ViT 网络构成双网络体系。

### 2.1 Co-partition（协同划分）
- 基于 InfoNCE 损失分布天然呈现混合模型（干净样本损失低、噪声样本损失高）的观察。
- 用 **双成分高斯混合模型（GMM）** 对损失值建模：$p(\ell|\theta)=\beta\mathcal{N}(\ell;\mu_c,\sigma_c^2)+(1-\beta)\mathcal{N}(\ell;\mu_n,\sigma_n^2)$。
- 用 EM 算法更新参数，为每个样本计算“干净”后验概率 $w_i$，实现**软概率划分**，避免硬阈值，从而把噪声样本保留下来供后续利用。

### 2.2 Co-augmentation（不确定性引导的空间增强）
- 引入 **Evidential Deep Learning（EDL）**，将批内 $K$ 个样本的匹配视为 $K$ 类分类问题。
- 相似度 logits $s_i$ 经 $e_i=\exp(\tanh(s_i/\tau))$ 转为证据向量，参数化 Dirichlet 分布 $\alpha_i=e_i+1$，从而得到伪类概率的均值与方差。
- EDL 损失 $\ell_{EDL}$ 由 MSE 项 + KL 正则项构成，样本总不确定性 $u_i=K/\sum_k\alpha_{ik}$。
- 用 $\ell_{EDL}$ 对输入的梯度生成显著性图 $H_x=\text{Normalize}(\partial \ell_{EDL}/\partial x)$，经阈值 $\eta$ 过滤并取最大连通分量得到掩码 $M_x$，**只保留高置信度局部区域**，掩蔽低置信度背景后加入增强集 $D^{aug}$。

### 2.3 Co-training（交叉监督鲁棒学习）
- 两个独立网络 A、B 互相交换各自划分得到的样本集合：$D_A = D^B_c \cup D^B_{aug} \cup D^B_n$。
- 总损失：$L_{total}=L_{match}$（对干净+增强样本用 InfoNCE）+ $\lambda_{EDL}\cdot L_{EDL}$（对噪声样本用 EDL 正则项），后者起到“抑制高不确定性预测”的可靠性感知正则化作用。
- 完整流程（Algorithm 1）：先 1 个 epoch 的 warmup（仅 InfoNCE），之后每个 epoch 依次执行 Co-partition → Co-augmentation → Co-training。

## 3. 实验设计

- **数据集**：
  - **GTA-UAV**（合成数据，33,763 张 UAV 图像，含正样本与半正样本，支持 Cross-Area 与 Same-Area 两种划分）——作者称其为目前唯一公开、同时包含正样本与半正样本、适合 NC-CVGL 的数据集。
  - **UAV-VisLoc**（真实数据，6,742 对 nadir UAV 图像与高分辨率卫星地图，覆盖中国 11 个区域）。作者按 GTA-UAV 协议重组：Changjiang-20 + Taizhou-1 作训练，Changjiang-23 + Taizhou-6 作跨区域测试（无空间重叠）。
- **噪声设置**：通过 IoU 阈值 $\tau_m=0.39$、$\tau_s=0.14$ 划分干净/半正样本；GTA-UAV 测试噪声率 0%、30%、60%；UAV-VisLoc 测试 0%、30%。
- **评价指标**：R@1、R@5、AP、SDM@3、Dis@1（top-1 定位误差）。
- **对比方法（8 个）**：InfoNCE（Sample4Geo 基线）、NCR、BiCro、RCL、CRCL、ESC、GSC、CREAM。
- **实现细节**：ViT-Base 编码器，输入 384×384；Adam（初始 LR 1e-4，余弦调度）；5 epochs；batch size 64；1 个 warmup epoch。

## 4. 资源与算力

- 文中明确说明：全部实验在 **单张 NVIDIA RTX 3090 GPU** 上完成。
- **未明确说明**：具体训练时长/总 GPU 小时数、参数量、推理开销、显存占用等均未报告。
- 训练轮数较短（5 epochs + 1 warmup），整体算力需求较低，但这也提示“长训练下方法是否仍占优”未被验证。

## 5. 实验数量与充分性

- **主实验**：2 个数据集 × 多噪声率（GTA-UAV 3 档、UAV-VisLoc 2 档）× 9 种方法（含自身）× 5 个指标，共约 9 组主对比表。
- **消融实验（6 组）**：
  1. $L_{match}$ / $L_{EDL}$ 组件有效性（GTA-UAV Cross-Area, 30%）；
  2. 超参数 $\lambda$（0.001/0.005/0.01/0.1）敏感性；
  3. 超参数 $\lambda_{EDL}$（0.1/0.5/1/2）敏感性；
  4. 数据划分策略对比（GMM vs. BMM vs. Uncertainty）——统计每轮所选噪声集中的真干净/真噪声比例；
  5. 掩码生成的引导损失对比（$L_{EDL}$ 引导 vs. 不确定性引导 vs. InfoNCE 引导）；
  6. 增强策略对比（局部放大、zero masking、Gaussian noise masking、mean-value masking）。
- **定性实验**：Grad-CAM 注意力图案例研究（对比三种引导损失下的关注区域）。
- **充分性评价**：
  - 优点：消融维度较全面，覆盖组件、超参、划分、掩码引导、增强策略五个层面，并配有定量+定性验证。
  - 潜在不足：消融基本集中在 GTA-UAV Cross-Area 30% 这一单一设置，其他噪声率/数据集未做同等消融；未报告多次随机种子/方差或置信区间，统计显著性无法判断；对比方法在不同噪声率下的训练/调参协议未详细说明，公平性只能部分保证。

## 6. 主要结论与发现

- **PAUL 全面优于对比方法**：在 GTA-UAV 与 UAV-VisLoc 的所有噪声率设置下取得最高 R@1，且在 AP、SDM@3、Dis@1 等指标上多数领先。
  - 例：GTA-UAV Cross-Area 30% 噪声下 R@1 58.70%（次优 GSC 54.41%，InfoNCE 46.27%）；60% 噪声下 R@1 52.61%（次优 CREAM 52.38%）。
  - UAV-VisLoc 30% 噪声下 R@1 26.64%（InfoNCE 24.57%，其余方法普遍更低）。
- **组件互补**：仅用 $L_{match}$ 或仅用 $L_{EDL}$ 均低于二者结合（58.70% vs 55.72%/54.36%），说明干净监督稳定特征空间、不确定性建模利用难样本，二者协同增益。
- **GMM 划分优于 BMM 与纯不确定性划分**：能更精确地识别出真噪声样本，从而为后续增强与 EDL 提供更可靠的输入。
- **$L_{EDL}$ 引导的掩码生成最佳**：相比 InfoNCE 引导（偏向已学好样本）与纯不确定性引导（覆盖不完整），EDL 引导的注意力图更完整地覆盖跨视角一致的关键区域。
- **直接掩码（zero masking）优于局部放大、噪声掩码与均值掩码**：避免几何畸变与额外误差注入。
- **超参数规律**：$\lambda$ 在 0.005、$\lambda_{EDL}$ 在 1 附近达到最佳，过大或过小都会导致性能下降，需精细调参。

## 7. 优点

- **问题新颖且贴近真实**：首次系统定义 NC-CVGL，将 GPS 漂移导致的“部分对齐噪声”与经典语义错配噪声区分开，填补 CVGL 训练侧噪声鲁棒性研究的空白。
- **“利用噪声”而非“过滤噪声”**：通过 GMM 软划分 + 不确定性引导区域掩码，把噪声对中仍存在的局部重叠信号蒸馏为可用监督，理念具有启发性。
- **EDL 的创造性使用**：不仅把 EDL 用作损失正则项，还用来**生成空间掩码定位可信区域**，将不确定性量化与数据增强耦合，形成“评估—增强—再训练”闭环。
- **双网络交叉监督**：Co-training 机制缓解残余噪声带来的确认偏差，结构清晰。
- **消融系统性强**：针对划分策略、掩码引导、增强方式等做了针对性对照，并辅以真噪声/真干净比例统计与 Grad-CAM 可视化，说服力较强。
- **工程实用性**：基于 Sample4Geo + ViT-Base 的轻量改动，单卡即可训练，便于在 UAV 平台部署场景迁移。

## 8. 不足与局限

- **数据集与噪声模拟的人为性**：噪声由 IoU 阈值（$\tau_m=0.39$、$\tau_s=0.14$）人工划分，并非真实 GPS 漂移分布；GTA-UAV 为合成数据，UAV-VisLoc 的划分协议由作者自行重组，与真实部署噪声的差距未知。
- **真实噪声数据缺失**：作者在结论中亦承认，未来需构建含真实世界噪声的大规模数据集并在实际 UAV 平台上评测；当前结论对真实部署的外推性有限。
- **算力与训练细节报告不充分**：仅给出单卡型号，未报告训练时长、显存、推理成本、参数量与多次运行的方差，复现与效率评估受限；且仅训练 5 epochs，长训练下方法是否仍保持优势未验证。
- **阈值与超参依赖**：IoU 阈值、GMM 成分假设、掩码阈值 $\eta$、$\lambda$ 与 $\lambda_{EDL}$ 均需人工设定，且文中超参敏感度分析显示性能对 $\lambda$ 较敏感，跨数据集迁移需重新调参。
- **GMM 假设的稳健性**：方法基于“干净/噪声损失呈双成分高斯混合”的假设，在极端噪声率（>60%）或噪声分布非双峰时可能失效；60% 噪声下 R@1 提升幅度已明显收窄（52.61% vs 52.38%）。
- **消融覆盖不均**：全部消融集中在 GTA-UAV Cross-Area 30% 单一设置，未在 UAV-VisLoc 或高噪声率下重复消融，组件贡献的普适性证据不足。
- **对比公平性存疑**：基线方法（NCR、BiCro、CREAM 等）原本面向跨模态检索设计，迁移到 CVGL 时的适配细节与调参协议未充分说明；且部分基线在 0% 噪声下即显著低于 InfoNCE（如 BiCro 43.73%），提示其在本任务上可能未被充分调优，对比结论需谨慎看待。
- **应用限制**：方法依赖训练阶段可获取的 UAV–卫星成对坐标标注，属于图像匹配定位而非多传感器紧耦合融合；对无 GPS 或完全无标注场景的适用性未讨论。

（完）
