---
title: "UV-RGS: Relightable 3D Gaussian Splatting from Unposed Views Under Varied Illuminations"
title_zh: UV-RGS：多变光照下基于未标定视图的可重光照三维高斯溅射
authors: "Wei Feng, Chi Huang, Qi Zhang, Qian Zhang, Nan Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37397/41359"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 从未标定视图联合优化相机位姿与高斯表示，与高斯溅射位姿估计相关
tldr: 现有基于三维高斯溅射的重光照方法依赖精确相机参数与静态光照，难以用于真实场景。本文提出UV-RGS，在仅有多光照下未标定视图的条件下，联合优化相机位姿、高斯表示、表面材质与环境光照，并设计视点相关的分解与光照建模策略。实验表明该方法在未知且变化光照下仍能实现高质量重光照重建，降低了对外部位姿标注的依赖，为无位姿高斯重建提供参考。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有重光照高斯方法过度依赖精确相机参数与静态光照，实际应用受限。
method: 从未标定视图联合优化相机位姿、高斯表示、表面材质与环境光照。
result: 在未知且变化的光照条件下实现高质量重光照重建与渲染。
conclusion: 该方法表明高斯溅射可同时估计位姿与光照，但未构建完整SLAM系统。
---

## Abstract
The latest advancements in scene relighting have been predominantly driven by inverse rendering with 3D Gaussian Splatting (3DGS). However, existing methods remain overly reliant on precise camera parameters under static illumination conditions, which is prohibitively expensive and even impractical in real-world scenarios. In this paper, we propose a novel learning from Unposed views under Varied illuminations Relightable 3D Gaussian Splatting (dubbed UV-RGS), to address this challenge by jointly optimizing camera poses, 3DGS representations, surface materials, and environment illuminations (i.e., unknown and varied lighting conditions in training) using only unposed views under varied lightings. Firstly, UV-RGS presents a viewpoint dividing strategy to group inputs into constituent units, enabling each unit can perform similar poses and illuminations. Next, for each unit, to get the constituent model, UV-RGS establishes an incrementally pose learning module to estimate coarse camera parameters, which also enjoy a proxy-view refinement to alleviate the sparse view learning. Additionally, for all constituent unit models, we introduce a holistic model learning strategy that integrates progressive unit aggregation component and the 3DGS coupled with camera poses joint optimization, which realizes the scene high-fidelity perception by the physical-based rendering. Extensive experiments on both real-world and synthetic challenging datasets demonstrate the effectiveness of UV-RGS, achieving the state-of-the-art performance for scene inverse rendering by learning 3DGS from only unposed views under varied illuminations.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：基于 3D Gaussian Splatting（3DGS）的逆渲染已成为场景重光照的重要方向，但现有方法普遍依赖**精确标定的相机位姿**和**静态/受控光照**。
- **核心问题**：在真实场景中，相机往往未标定，拍摄光照未知且变化，导致数据采集困难；现有 3DGS 重光照方法难以直接部署。
- **整体含义**：论文提出 **UV-RGS**，目标是在**仅给定未标定视图且光照未知且变化**的条件下，联合优化相机位姿、3DGS 表示、表面材质与环境光照，实现可重光照的逆渲染与高保真新视角合成。
- **定位**：作者声称这是首个将 3DGS 用于“未标定视图 + 变化光照”输入进行逆渲染的工作，可同时估计几何、材质和环境光照。

## 2. 方法论

- **核心思想**：采用“**分而治之、由局部到整体**”的策略：
  1. 先将多视角、多光照图像分组为光照和视角都尽量一致的“组成单元”；
  2. 对每个单元增量学习相机位姿与局部 3DGS；
  3. 再将局部模型渐进融合为整体模型，并用物理渲染联合优化位姿与 3DGS。
- **模块一：视点划分（Viewpoint Dividing）**
  - **按光照分组**：计算图像 HSV 空间中 H 通道分布向量，并用 DINOv2 提取 H 通道深度特征，基于两者相似度与贪心算法划分为若干光照一致组。
  - **按相机相关性分组**：用 SAM2 分割前景掩码，计算掩码余弦相似度，将每个光照组进一步划分为视角相近的单元。
  - 同一光照组内不同单元保留 **L 张重叠图像**，用于后续配准与融合。
  - 目的：缓解变化光照对体积渲染的冲突监督，并提升未标定位姿估计稳定性。
- **模块二：组成模型学习（Constituent Model Learning）**
  - **增量位姿学习**：初始化相机位姿为单位矩阵，将相邻视图间 6-DoF 相对位姿设为可学习参数；先以标准体积渲染训练首个视图模型，再将高斯位置、形状、视角方向和 SH 查询方向按相对位姿变换到下一视角，联合优化模型与相对位姿。
  - 文中给出式（5）的 WARP 形式：`(M_{i+1}, [Rt]_i) = WARP(M_i, μ_i, Σ_i, r_i)`。
  - **代理视图精化**：选择位姿距离最远的 top-N 视图对（经验 N=3），插值生成代理视图位姿，并利用渲染深度和 2D-3D 对应关系将代理视图投影回原视图，构造伪标签光度损失，以缓解少样本单元过拟合。
- **模块三：整体模型学习（Holistic Model Learning）**
  - **渐进融合**：
    - 同光照组成模型先利用共享视图的相对位姿差进行配准；
    - 融合时裁剪半径外高斯、过滤低不透明度高斯，并在体素网格内对位置和不透明度做加权平均；协方差与 SH 保留最高不透明度高斯的属性；
    - 同光照模型各自再以体积渲染精化，随后用 ICP 配准不同光照模型并合并。
  - **PBR 与 3DGS 联合优化**：
    - 先通过体积渲染得到每像素 albedo、metallic、roughness 等材质属性；
    - 再代入物理渲染方程计算最终颜色；
    - 同时优化相机相对位姿与 3DGS 模型。
- **损失函数**：组成模型和整体模型均采用光度损失与 D-SSIM 的加权组合：`L = (1-λ)L_pho + λL_D-SSIM`，实验取 `λ=0.2`。

## 3. 实验设计

- **数据集 / 场景**：
  - **NeRF-OSR**：真实世界室外场景，包含变化光照。
  - **TensoIR Synthetic**：合成场景，包含材质、法线等真值，用于逆渲染评估。
- **评估指标**：
  - 渲染质量：PSNR、SSIM、LPIPS；
  - 几何：Normal MAE、MDAE；
  - 位姿：RPE（旋转和平移）。
- **对比方法**：
  - 重光照/逆渲染基线：TensoIR、GSIR、SVG-IR、NeRF-OSR；
  - 未标定位姿基线：CF-3DGS、GGRT、SFGS。
- **实验类型**：
  - 两个数据集上的重光照新视角与几何定量对比；
  - TensoIR Synthetic 上的法线、NVS、albedo 渲染对比；
  - 关键模块消融：Viewpoint Dividing、Constituent Model Learning、Holistic Model Learning；
  - 相机位姿估计对比；
  - 定性可视化：重光照、albedo、法线、深度等。

## 4. 资源与算力

- 文中明确：实验在**单张 RTX 3090** 上进行，训练约 **10K iterations**，耗时约 **1.5 小时**。
- 所有基线采用与 UV-RGS 相同的迭代设置和硬件条件。
- 未明确说明显存占用、各阶段具体耗时、总 GPU 数量或大规模场景的扩展成本。

## 5. 实验数量与充分性

- **实验数量**：约包括 4 组定量表（两个数据集主结果、合成场景分解结果、模块消融、位姿对比）和 2 组定性图，覆盖重光照、NVS、法线、albedo、深度和位姿指标。
- **充分性**：
  - 主结果、消融和位姿对比均有，能支撑核心主张；
  - 但消融主要报告 NeRF-OSR 上的重光照指标，未在 TensoIR Synthetic 上重复；
  - 未单独消融代理视图策略，也未系统分析分组阈值、重叠视图数 L、代理视图数 N、体素分辨率等超参数敏感性；
  - 真实场景缺少材质、法线和 albedo 真值，相关分解只能定性展示。
- **公平性**：
  - 使用相同迭代数和硬件，并报告三次平均结果，具有一定公平性；
  - 但作者对 TensoIR、GSIR、SVG-IR 等基线进行了“未标定 + 变化光照”适配，可能并非其原生最优设定；NeRF-OSR 本身也依赖精确位姿，因此对比需谨慎解读。

## 6. 主要结论与发现

- UV-RGS 在 NeRF-OSR 和 TensoIR Synthetic 上均显著优于现有重光照逆渲染基线，取得 SOTA 级重光照和新视角合成结果。
- 在 NeRF-OSR 上，UV-RGS 达到 PSNR 21.69、SSIM 0.884、LPIPS 0.208、MDAE 0.197，明显优于 SVG-IR 等。
- 在 TensoIR Synthetic 上，NVS、albedo 渲染和法线估计均优于对比方法；表 2 中 NVS PSNR 33.68、Normal MAE 4.774。
- 位姿估计误差低于 CF-3DGS、GGRT、SFGS，说明分组与增量学习可缓解变化光照下的位姿估计困难。
- 消融表明视点划分、组成模型学习和整体模型学习均有效，PSNR 从 17.55 逐步提升至 21.69。

## 7. 优点

- **问题设定具有现实意义**：同时处理未标定位姿和未知变化光照，贴近真实采集条件。
- **分层分组策略**：结合光照表示和相机相关性划分单元，降低光照变化与视角差异对 3DGS 优化的干扰。
- **代理视图伪标签**：针对少样本单元构造额外监督，缓解过拟合和位姿退化。
- **渐进融合与联合优化**：从局部模型到整体模型，结合 PBR 实现材质、光照和位姿联合优化，流程较完整。
- **实验较全面**：包含真实与合成数据集、重光照、NVS、法线、albedo、位姿和消融，定量与定性结合。

## 8. 不足与局限

- **预处理依赖较强**：依赖 HSV 分布、DINOv2、SAM2、贪心划分、ICP 等模块，误差可能逐级传播。
- **假设限制**：假设同一单元内光照近似静态、视角相近，且不同单元间存在重叠图像；在强光照变化、大视角差异或稀疏无序采集下可能失效。
- **逆渲染物理建模有限**：采用 PBR 形式，但对复杂间接光照、透明/镜面/高动态材质等场景的适用性未充分验证。
- **实验覆盖有限**：仅两个数据集；真实场景缺少材质和法线真值，分解质量定量不足；消融和超参数敏感性分析不充分。
- **公平性风险**：基线经过适配改造，且部分基线原生设定不同，比较结果需结合实现细节理解。
- **应用限制**：训练仍需约 1.5 小时/场景，未报告显存和更大规模场景成本；方法并非完整 SLAM 系统，主要面向离线重建与重光照。

（完）
