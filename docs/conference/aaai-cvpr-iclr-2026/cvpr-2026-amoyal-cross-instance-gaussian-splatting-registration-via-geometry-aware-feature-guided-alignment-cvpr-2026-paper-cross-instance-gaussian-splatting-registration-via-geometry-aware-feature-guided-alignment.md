---
title: Cross-Instance Gaussian Splatting Registration via Geometry-Aware Feature-Guided Alignment
title_zh: 基于几何感知特征引导对齐的跨实例高斯溅射配准
authors: "Amoyal, Roy, Freifeld, Oren, Baskin, Chaim"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Amoyal_Cross-Instance_Gaussian_Splatting_Registration_via_Geometry-Aware_Feature-Guided_Alignment_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 通过相似变换配准两个3D高斯模型，属对齐问题而非SLAM
tldr: 现有3D高斯溅射模型对齐方法只能处理同一物体且需已知真实尺度，难以应对跨实例场景。本文提出高斯溅射对齐方法GSA，利用视点引导的球面图特征建立鲁棒对应关系，并设计两步优化框架：先以迭代特征引导的绝对定向求解器完成粗配准，再进一步细化相似变换（旋转、平移与尺度）。实验表明GSA可成功估计尺度并稳定对齐同类别不同物体的3D高斯模型，拓展了高斯表征的跨实例几何对齐能力。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1082, \"height\": 783}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 1082, \"height\": 783}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 1082, \"height\": 783}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 1082, \"height\": 783}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 2314, \"height\": 1013}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 1873, \"height\": 898}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 479, \"height\": 627}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 479, \"height\": 627}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 412, \"height\": 524}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-amoyal-cross-instance-gaussian-splatting-registration-via-geometry-aware-feature-guided-alignment-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 479, \"height\": 627}]"
motivation: 现有3D高斯模型对齐方法仅适用于同一物体且需输入真实尺度，无法处理同类别不同实例。
method: 利用视点引导球面图特征建立对应，并以两步粗到细优化求解旋转、平移与尺度的相似变换。
result: 成功估计尺度并稳定对齐同类别不同物体的两个独立3D高斯模型。
conclusion: 为高斯表征的跨实例几何配准提供了无需真值尺度的新方法。
---

## Abstract
We present Gaussian Splatting Alignment (GSA), a novel method for aligning two independent 3D Gaussian Splatting (3DGS) models via a similarity transformation (rotation, translation, and scale), even when they are of different objects in the same category (e.g., different cars). In contrast, existing methods can only align 3DGS models of the same object (e.g., the same car) and often must be given true scale as input, while we estimate it successfully. GSA leverages viewpoint-guided spherical map features to obtain robust correspondences and introduces a two-step optimization framework that aligns 3DGS models while keeping them fixed. First, we apply an iterative feature-guided absolute orientation solver as our coarse registration, which is robust to poor initialization (e.g., 180deg misalignment or a 10x scale gap). Next, we use a fine registration step that enforces multi-view feature consistency, inspired by inverse radiance-field formulations. The first step already achieves state-of-the-art performance, and the second further improves results. In the same-object case, GSA outperforms prior works, often by a large margin, even when the other methods are given the true scale. In the harder case of different objects in the same category, GSA vastly surpasses them, providing the first effective solution for category-level 3DGS registration and unlocking new applications. Project webpage: https://bgu-cs-vil.github.io/GSA-project

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **任务定义**：论文研究两个独立 3D Gaussian Splatting（3DGS）模型之间的配准问题，目标是估计一个相似变换 \(T=(s,R,t)\in \mathrm{Sim}(3)\)，使源模型在旋转、平移和尺度上对齐到目标模型，并尽量实现几何对齐与视觉一致性。
- **研究背景**：3DGS 是高效、高保真的新视角合成表示，但两个独立重建的 3DGS 模型通常具有任意尺度、位置和朝向，且高斯点分布不均匀。现有配准方法多来自点云配准或 NeRF/3DGS 场景配准，难以直接处理 3DGS 的尺度歧义、非均匀密度和结构差异。
- **关键缺口**：已有 3DGS 配准工作基本只能对齐“同一物体”的模型，且常需给定真实尺度；对于“同一类别下的不同物体”（如不同汽车）几乎失效。论文将问题扩展到**类别级/跨实例 3DGS 配准**。
- **整体含义**：GSA 是首个面向类别级 3DGS 配准的有效方案，可支持同步新视角合成、跨实例数据集可视化、语义分析以及几何/光度一致的对象替换等应用。

## 2. 方法论

### 2.1 核心思想

- 论文提出 **Gaussian Splatting Alignment（GSA）**：利用**视点引导的球面图几何感知特征**建立跨实例鲁棒对应，并通过“粗配准 + 细配准”的两阶段框架估计完整相似变换。
- 配准过程中两个 3DGS 模型保持固定，仅优化变换 \(T\)，不更新高斯参数。

### 2.2 预处理与特征增强 3DGS

- 预处理流程：
  - 用 COLMAP 估计相机位姿；
  - 用 SAM 提取物体掩码；
  - 用文献 [20] 的视点引导球面图特征计算每张图像的特征图；
  - 将掩码同时应用于图像和特征图。
- 构建特征增强 3DGS：
  - 每个高斯表示为 \(g=(p,\Sigma,\alpha,SH,f)\)，其中 \(f\in\mathbb{R}^3\) 为提升到 3D 的几何感知特征；
  - 同时渲染颜色和特征图；
  - 训练损失为 \(L=L_{\text{rgb}}+\lambda_f L_f\)，其中 \(L_{\text{rgb}}\) 含 L1 与 SSIM，\(L_f\) 为特征图 L1 损失；
  - 为避免低分辨率特征影响几何，先优化颜色与几何，再固定几何优化提升特征。

### 2.3 粗配准：特征引导的迭代绝对定向

- 粗配准完全在 3D 高斯空间中进行，不依赖渲染；将每个高斯视为带特征描述子的点。
- 算法流程：
  1. 初始变换设为单位变换；
  2. 对源模型中的每个点 \(p_i\)，在目标模型中按特征距离 \(\|f_i-f_j\|\le \tau_f\) 剪枝候选集；
  3. 在候选集中选择空间最近点 \(q_i\)；
  4. 基于对应点最小化 \(\sum_i \|T(p_i)-q_i\|_2^2\)，闭式求解 \(\mathrm{Sim}(3)\) 变换；
  5. 迭代直至收敛或达到迭代上限。
- 闭式求解采用**混合策略**：旋转和平移使用 Kabsch–Umeyama 类解法，尺度使用 Horn 的对称公式。文中设置 \(\tau_f=0.01\)，最多 6 次迭代。
- 该阶段宣称可应对 180° 旋转错位、最高约 10× 尺度差以及跨实例结构差异。

### 2.4 细配准：多视角特征一致性优化

- 细配准以粗配准结果为初始化，固定两个 3DGS 模型，通过可微渲染优化变换 \(T\)。
- 核心损失为多视角特征一致性：
  \[
  L_{\text{MV-FC}}=\sum_{k=1}^{N}
  \left\|
  \mathrm{Rend}_f(TG_1,C_k^\star)
  -
  \mathrm{Rend}_f(G_2,C_k^\star)
  \right\|_2^2
  \]
  即在多个目标视角下，使变换后的源模型与目标模型渲染出的特征图尽可能一致。
- 理论来源：将 inverse radiance field 从“相机位姿估计”推广到“场景空间中的场到场配准”，并从 \(\mathrm{SE}(3)\) 扩展到 \(\mathrm{Sim}(3)\)。多视角约束用于消除单视角下的尺度–深度歧义。
- 细配准使用 3 个多样化视角、60 次迭代、学习率 0.01，用 ADAM 优化。跨实例时颜色渲染不可用，因此改用语义–几何特征渲染。

## 3. 实验设计

- **同物体配准**：
  - 数据集：Objaverse 中 15 个合成物体；
  - 遵循 [4,5] 的评估协议；
  - 对比方法：FGR、REGTR、DReg-NeRF、GaussReg；
  - 指标：相对旋转误差 RRE、绝对平移误差 ATE。
  - 为公平比较，实验确保基线所假设的固定尺度 \(s=1\) 成立；GSA 未获知真实尺度，但推断出约等于 1 的尺度。
- **类别级跨实例配准**：
  - 数据集：ShapeNet 的 6 个类别：Airplane、Bus、Boat、Car、Chair、Motorcycle；
  - 每类随机选 5 个物体，所有两两组合共每类 10 对、总计 60 对；
  - 对源模型施加随机相似变换：每轴旋转至多 180°、尺度至多 10×、任意平移；
  - 由于类别级存在一对多歧义，主要报告 RRE。
- **真实世界类别级配准**：
  - 3D Real Car 中人工对齐 5 个模型，形成 10 对；
  - CO3Dv2 中 3 个类别各 10 个模型，形成 \(3\times 45=135\) 对；
  - 共 145 对；
  - 不使用掩码或相机位姿等特权信息，从零运行流程；
  - 对比主要基线 GaussReg。
- **消融与配置分析**：
  - 粗配准迭代次数：1 次、3 次、至收敛；
  - 细配准视角：3 个相似视角、3 个多样视角、30 个视角；
  - 细配准使用颜色渲染替代特征渲染；
  - 去掉粗配准中的特征引导、仅按空间最近点匹配；
  - 附录还涉及不同特征选择、保留背景高斯等分析。

## 4. 资源与算力

- 文中仅说明所有实验在 **NVIDIA RTX 3090 GPU** 上运行，并采用统一初始化和视角集。
- **未明确说明** GPU 数量、总训练时长、单次运行耗时或总 GPU 时。因此无法从论文正文准确核算总算力成本。
- 超参数层面提到：粗配准最多 6 次迭代，细配准 60 次迭代、学习率 0.01、3 个视角；这些是算法配置，不等同于完整算力统计。

## 5. 实验数量与充分性

- 实验规模大致包括：
  - 同物体：15 个 Objaverse 合成物体；
  - 跨实例合成：ShapeNet 6 类、60 对；
  - 真实类别级：3D Real Car 与 CO3Dv2 共 145 对；
  - 多组消融：迭代次数、视角数量与多样性、颜色/特征渲染、特征引导开关等；
  - 附录另有尺度估计、特征替换、背景高斯等补充分析。
- **充分性**：覆盖合成与真实数据、同物体与跨实例、定量与定性、多个消融，整体较充分；粗阶段和细阶段均有单独评估。
- **客观性与公平性**：
  - 优点：统一初始化与视角集；同物体实验中基线获得真实尺度信息，而 GSA 自行估计尺度，比较设置对基线较有利。
  - 限制：类别级跨实例只报告 RRE，尺度和平移主要靠定性展示；真实数据 GT 为人工对齐，可能存在标注偏差；每类样本数量有限；未报告多次运行的方差或置信区间。
  - 总体看实验设计较合理，但统计显著性和类别覆盖仍有限。

## 6. 主要结论与发现

- GSA 能估计完整 \(\mathrm{Sim}(3)\) 变换，包括未知尺度，并在同物体配准中显著优于 FGR、REGTR、DReg-NeRF 和 GaussReg。
- 同物体结果中，GSA 粗配准已达 RRE 3.13°、ATE 0.01；粗+细达到 RRE 0.36°、ATE 0.001，接近完美对齐。
- 类别级 ShapeNet 实验中，GSA 在 6 类上均大幅优于基线；粗+细 RRE 分别为 Airplane 2.45°、Bus 2.41°、Boat 22.68°、Car 1.71°、Chair 10.86°、Motorcycle 4.05°。
- 真实数据上，GSA 在 3D Real Car 和 CO3Dv2 上显著优于 GaussReg；例如 3D Real Car 平均 RRE 为 1.82°，GaussReg 为 109.72°。
- 消融表明：仅 3 次粗迭代加 3 个多样化细视角已接近更多迭代/视角的效果；使用过于相似的视角会损害结果；细配准使用颜色替代特征会明显退化；去掉特征引导后粗配准 RRE 升至 136.29°。
- 论文结论：GSA 提供了首个有效的类别级 3DGS 配准方案，并可支持对象替换和同步新视角合成。

## 7. 优点

- **问题定义有新意**：首次系统处理同类别不同物体的 3DGS 配准，而非仅同物体配准。
- **完整相似变换估计**：无需真实尺度输入，可同时估计旋转、平移和尺度，对 180° 旋转和 10× 尺度差具有鲁棒性。
- **特征引导的对应机制**：利用几何感知特征约束 ICP 式对应，缓解跨实例结构差异导致的错误匹配。
- **粗到细框架清晰**：粗阶段闭式、快速且已很强；细阶段通过多视角可微特征渲染进一步提升。
- **理论推广较自然**：将 inverse radiance field 从相机空间推广到场景空间和多视图特征场，并用多视角解决尺度–深度歧义。
- **实验覆盖较广**：合成同物体、合成跨实例、真实跨实例均有评估，并包含较丰富消融。
- **应用价值明确**：展示了跨数据集对象替换等下游应用，说明方法具有实际场景编辑潜力。

## 8. 不足与局限

- **依赖几何感知特征质量**：论文明确承认，若特征不优，配准精度会下降；文中也提到 DINOv2 或 [38] 特征通常完全失败，说明方法对特征选择敏感。
- **跨实例存在固有歧义**：同类别不同物体在尺度、平移和局部结构上是一对多问题，论文类别级实验主要报告 RRE，尺度和平移的定量评估不足。
- **仅聚焦物体级配准**：未系统处理场景级 3DGS 配准、遮挡、多物体交互或大规模场景。
- **预处理依赖较强**：需要 COLMAP、SAM 和特定特征提取流程；真实场景中相机位姿、掩码和特征质量会影响结果。
- **真实数据 GT 有限**：真实类别级评估依赖人工对齐的少量模型，可能存在标注偏差；类别和实例数量仍有限。
- **统计与算力报告不足**：未报告多次运行方差、置信区间、失败率、总训练时长或 GPU 数量，难以评估稳定性和计算成本。
- **应用展示偏定性**：对象替换和同步新视角合成主要作为应用展示，缺少系统量化评价。
- **特征与背景处理仍有工程细节**：背景高斯去除、特征分辨率与几何优化分离等依赖具体实现，泛化性需更多验证。

（完）
