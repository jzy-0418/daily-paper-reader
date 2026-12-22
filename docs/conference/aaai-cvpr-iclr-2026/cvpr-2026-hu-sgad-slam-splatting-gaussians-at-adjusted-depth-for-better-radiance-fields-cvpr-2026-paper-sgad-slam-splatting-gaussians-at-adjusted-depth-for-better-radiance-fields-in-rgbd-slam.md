---
title: "SGAD-SLAM: Splatting Gaussians at Adjusted Depth for Better Radiance Fields in RGBD SLAM"
title_zh: SGAD-SLAM：沿调整深度溅射高斯以提升RGBD SLAM辐射场质量
authors: "Hu, Pengchong, Han, Zhizhong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Hu_SGAD-SLAM_Splatting_Gaussians_at_Adjusted_Depth_for_Better_Radiance_Fields_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 基于3DGS的RGBD SLAM跟踪与建图
tldr: 现有RGBD SLAM中的3D高斯表示或过于灵活或运动受限，导致收敛慢、渲染质量有限。本文提出SGAD-SLAM，采用像素对齐高斯并允许每个高斯沿其射线调整深度位置以最大化渲染质量，同时把每像素深度分布建模为高斯分布以快速将帧对齐到3D场景。方法在简化高斯数量以保证可扩展性的同时提升了渲染质量与跟踪效率，为高质量辐射场RGBD SLAM提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 4387, \"height\": 2060}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 2369, \"height\": 1082}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1200, \"height\": 680}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 1200, \"height\": 680}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1287, \"height\": 795}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 540, \"height\": 380}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1200, \"height\": 680}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1072, \"height\": 662}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 616, \"height\": 456}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 616, \"height\": 456}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 616, \"height\": 456}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 1192, \"height\": 736}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 540, \"height\": 380}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 540, \"height\": 380}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 1195, \"height\": 666}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 1196, \"height\": 669}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 3039, \"height\": 646}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 3364, \"height\": 745}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 3606, \"height\": 1028}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 2121, \"height\": 789}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 2125, \"height\": 609}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hu-sgad-slam-splatting-gaussians-at-adjusted-depth-for-better-radiance-fields-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 2465, \"height\": 706}]"
motivation: 现有RGBD SLAM中的3D高斯或视角绑定高斯过于灵活或运动受限，导致收敛慢或渲染质量不足。
method: 采用像素对齐高斯并允许每个高斯沿射线调整深度位置，同时将每像素深度建模为高斯分布以加速帧与场景的对齐跟踪。
result: 在简化高斯规模以提升可扩展性的前提下，方法同时改善了辐射场渲染质量与跟踪速度。
conclusion: 该工作为RGBD SLAM提供了兼顾渲染质量与系统可扩展性的高斯表示方案。
---

## Abstract
3D Gaussian Splatting (3DGS) has made remarkable progress in RGBD SLAM. Current methods usually use 3D Gaussians or view-tied 3D Gaussians to represent radiance fields in tracking and mapping. However, these Gaussians are either too flexible or too limited in movements, resulting in slow convergence or limited rendering quality. To resolve this issue, we adopt pixel-aligned Gaussians but allow each Gaussian to adjust its position along its ray to maximize the rendering quality, even if Gaussians are simplified to improve system scalability. To speed up the tracking, we model the depth distribution around each pixel as a Gaussian distribution, and then use these distributions to align each frame to the 3D scene quickly. We report our evaluations on widely used benchmarks, justify our designs, and show advantages over the latest methods in view rendering, camera tracking, runtime, and storage complexity. Please see our project page for code and videos at https://machineperceptionlab.github.io/SGAD-SLAM-Project.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：RGBD SLAM 需要联合估计相机位姿与场景几何，并越来越多地采用连续辐射场进行建图与渲染。NeRF 类方法渲染慢，3DGS 因显式高斯和可微溅射而成为更高效的替代方案。
- **核心问题**：现有 3DGS-based RGBD SLAM 中，高斯表示存在两难：
  - 全局可移动的 3D 高斯过于灵活，且需在 GPU 中维护整个场景的高斯，难以扩展到大规模场景；
  - view-tied 高斯严格绑定到固定深度点，运动自由度受限，影响新视角渲染质量。
- **论文目标**：在保持系统可扩展性和存储效率的同时，提升辐射场渲染质量、相机跟踪精度与效率。作者提出 **SGAD-SLAM**，核心是“像素对齐高斯 + 沿射线调整深度”，并用几何高斯分布匹配实现快速跟踪。

## 2. 方法论

### 2.1 核心思想

- 为每帧每个像素关联一个高斯，但允许每个高斯沿相机中心到该像素的射线移动，通过可学习的**深度偏移**调整位置。
- 高斯仅需拟合当前帧及其邻域帧，因此无需在训练时维护和优化整个场景的所有高斯，提升可扩展性。
- 跟踪不依赖渲染误差迭代优化，而是将每像素局部几何建模为高斯分布，通过 GICP 与全局几何高斯集对齐，实现快速、鲁棒的位姿估计。

### 2.2 简化高斯表示

- 采用简化的球形高斯，每个高斯仅保留：
  - 颜色 \(R^3\)
  - 单一半径/方差 \(R^1\)
  - 不透明度 \(R^1\)
  - 深度偏移 \(R^1\)
- 相比标准 3DGS 省略了 4D 旋转、3D 位置和两个额外方差项；同时省略局部 densification 过程。
- 高斯位置由调整后的深度决定：\(\tilde D_i = |D_i + \delta_i|\)，其中 \(\delta_i\) 为第 \(i\) 帧学习的深度偏移。该偏移使高斯可位于真实深度点之前或之后。

### 2.3 建图流程

- 对第 \(i\) 帧深度图 \(D_i\) 的每个像素 \(j\) 初始化高斯 \(g_i^j\)，形成集合 \(G_i\)。
- 通过 splatting 将 \(G_i\) 渲染到当前帧及其 \(NN(i)\) 个邻居帧，得到 RGB 与深度渲染结果。
- 优化目标为当前帧高斯属性 \(G_i\) 与深度偏移 \(\delta_i\)，最小化当前帧和邻居帧上的：
  - RGB L1 损失
  - SSIM 损失
  - 有效深度掩码下的深度 L1 损失
- 仅当前视图的高斯和深度偏移可学习，邻居视图的高斯与调整深度固定，以维持跨帧外观和几何一致性。
- 对缺失深度，采用深度插值或用邻近历史视图高斯渲染补全。

### 2.4 跟踪流程

- **初始化**：默认使用恒定速度假设；也可用上一帧高斯对当前 RGBD 帧做渲染误差最小化以获得更鲁棒初始化。ScanNet++ 上先用 RGBD odometry 初始化，再用渲染误差粗略优化。
- **帧到场景匹配**：
  - 对当前帧深度图下采样得到 3D 点集，对每个点用其 \(K_c\) 个最近邻计算协方差矩阵，并用 SVD 提取尺度和旋转，形成局部几何高斯分布集合 \(T_i\)。
  - 维护一个全局几何高斯集合 \(T\)，逐步加入历史帧中不重叠的高斯。
- **GICP 匹配**：
  - 使用广义 ICP 最大化 \(T_i\) 与 \(T\) 中高斯分布的重叠。
  - 对应关系采用**点到面距离**，将高斯最小尺度对应向量视为法向量。
  - 迭代最小化对应高斯间的协方差加权对齐误差，估计当前相机位姿 \(p_i\)。
- **尺度归一化**：对每个高斯尺度归一化，减少不同帧深度范围变化对几何匹配的影响。
- **更新全局集合**：跟踪后，将 \(T_i\) 中与现有 \(T\) 不重叠的高斯加入全局集合。

## 3. 实验设计

- **数据集**：
  - Replica：合成室内场景，用于跟踪、渲染、重建、运行时与存储分析。
  - TUM-RGBD：真实 RGBD 序列，用于跟踪、渲染、鲁棒性和消融。
  - ScanNet：真实扫描数据，用于跟踪与渲染。
  - ScanNet++：大运动、挑战性场景，用于跟踪、渲染和新视角合成。
- **评价指标**：
  - 跟踪：ATE RMSE [cm]。
  - 渲染：PSNR ↑、SSIM ↑、LPIPS ↓。
  - 重建：Depth L1 [cm] ↓、F1 [%] ↑，使用 Marching Cubes 重建网格。
  - 效率：每帧跟踪/建图/总运行时间、总高斯数与最大可学习高斯数。
- **对比方法**：
  - NeRF/隐式场类：NICE-SLAM、Vox-Fusion、ESLAM、DF-Prior、Co-SLAM、Point-SLAM、Loopy-SLAM 等。
  - 3DGS 类：SplaTAM、GS-SLAM、Gaussian-SLAM、VTGS-SLAM、GS-ICP SLAM、LoopSplat、CG-SLAM 等。
- **实验类型**：
  - 多数据集跟踪与渲染对比；
  - Replica 重建对比；
  - ScanNet++ 新视角合成；
  - 运行时与内存/高斯数量对比；
  - 高斯建模方式消融；
  - 深度噪声鲁棒性消融；
  - GICP 对应度量与尺度归一化消融。

## 4. 资源与算力

- 文中提到使用了 **8 个 GPU 并行**进行建图实验（Table 8 的 “Ours†: Parallel on 8 GPUs”），但**未明确 GPU 型号**。
- 未明确报告总训练时长、单场景训练轮数、显存峰值或能耗。
- 报告了每帧运行时间：
  - 单卡配置：跟踪约 0.01 s/帧，建图约 0.89 s/帧，总计约 0.90 s/帧；
  - 8 GPU 并行配置：总计约 0.16 s/帧。
- 高斯规模方面，总高斯数约 326,400K，最大可学习高斯数约 816K；8 GPU 并行时最大可学习高斯数约 6,528K。
- 致谢提到 NVIDIA academic award，但不等同于具体算力说明。

## 5. 实验数量与充分性

- **实验数量**：覆盖 4 个主流数据集、3 类任务（跟踪、渲染、重建）、多种指标，并包含运行时/存储对比、3 组主要消融（高斯建模、噪声鲁棒性、GICP/尺度归一化）以及 ScanNet++ 新视角合成，整体实验组数较多。
- **充分性**：
  - 在 Replica、TUM-RGBD、ScanNet、ScanNet++ 上均进行了验证，涵盖合成与真实数据、常规与挑战性运动。
  - 消融实验直接支撑了深度偏移、像素对齐高斯、几何分布建模和尺度归一化的有效性。
  - 但部分逐场景结果和细节放在补充材料，正文以平均结果为主；对动态场景、室外场景、极端光照和超大规模场景的覆盖仍有限。
- **客观性与公平性**：
  - 作者明确标注了依赖预训练数据驱动先验的方法（如 Loopy-SLAM、LoopSplat、CG-SLAM），并指出其与无预训练先验方法对比存在不公平性。
  - 指出 Point-SLAM 需要 GT 深度引导采样，对 NeRF 类方法比较存在额外优势。
  - GS-ICP SLAM 未报告 ScanNet 结果，作者称用其代码也无法得到合理结果，因此该数据集对比存在缺失。
  - 总体上对比设置较透明，但部分 baseline 的预训练先验、深度输入和缺失结果会影响结论的严格可比性。

## 6. 主要结论与发现

- 像素对齐高斯配合可学习深度偏移，可在简化高斯属性、限制运动并省略 densification 的条件下显著提升渲染质量。
- 仅优化当前帧及其邻居帧相关高斯即可获得高质量辐射场，避免维护全场景所有高斯，提升大规模场景可扩展性与存储效率。
- 基于局部几何高斯分布与 GICP 的跟踪策略速度快、鲁棒性高，在多个数据集上取得有竞争力的 ATE。
- 在 Replica 上，方法在 8 个场景中的 6 个取得最佳跟踪结果，平均 ATE 约 0.16 cm；TUM-RGBD 平均 ATE 约 2.0 cm；ScanNet 平均约 7.9 cm；ScanNet++ 平均约 0.59 cm。
- 渲染方面，在 Replica、TUM、ScanNet 上 PSNR/SSIM 多数领先，例如 Replica PSNR 44.87、TUM PSNR 38.60、ScanNet PSNR 42.31；ScanNet++ 训练视角 PSNR 36.73、新视角 22.32。
- 重建方面，Replica 上 Depth L1 为 0.30 cm、F1 为 90.9%，优于对比方法。
- 对随机深度噪声具有较强鲁棒性：在 10%–40% 额外噪声下，渲染指标基本不变，ATE 维持在约 2.0–2.2 cm。

## 7. 优点

- **表示设计简洁有效**：每个高斯仅 6 个属性，显著降低存储；深度偏移弥补了简化高斯和固定射线约束带来的表达能力损失。
- **可扩展性好**：无需在训练时维护全场景所有高斯，仅优化当前帧相关高斯，适合大场景。
- **跟踪效率高**：几何分布 + GICP 的跟踪方式比渲染误差迭代更快，且不依赖预训练先验或显式回环检测。
- **鲁棒性较好**：局部几何高斯建模和尺度归一化提升了深度噪声与大深度变化下的稳定性。
- **实验较全面**：多数据集、多指标、多类 baseline 与多组消融，且对部分不公平对比设置进行了说明。
- **工程并行潜力**：支持多 GPU 并行建图，运行时优势明显。

## 8. 不足与局限

- **依赖 RGBD 输入与深度质量**：需要深度图，缺失深度需修补；深度噪声、缺失或系统误差仍可能影响建图和跟踪。
- **缺少显式回环与全局位姿图优化**：主要依赖 GICP 几何对齐；在 ScanNet++ 等大运动场景需额外 RGBD odometry 初始化，长轨迹漂移风险未充分讨论。
- **全局几何集合仍需维护**：虽然渲染高斯可按帧优化，但跟踪用的全局几何高斯集合 \(T\) 仍需逐步更新，超大规模场景下的存储与更新策略未详细展开。
- **场景覆盖有限**：实验集中在室内 RGBD 场景，缺少动态物体、室外、极端光照、重复纹理等场景验证。
- **部分指标并非全面最优**：例如 Replica 上 LPIPS 为 0.021，并非所有对比方法中最低；ScanNet 平均 ATE 7.9 cm 略逊于 Loopy-SLAM/LoopSplat 的 7.7 cm；TUM 平均 ATE 与 CG-SLAM 持平。论文结论应理解为整体优势而非所有指标绝对领先。
- **算力报告不完整**：未说明 GPU 型号、训练总时长、显存峰值和能耗，复现成本与资源需求不够透明。
- **对比公平性仍有边界**：部分 baseline 使用预训练先验或 GT 深度，GS-ICP SLAM 在 ScanNet 上结果缺失；不同方法的输入假设和先验使用不完全一致。
- **简化高斯与无 densification 的长期影响**：虽然本文渲染效果较好，但在更复杂几何、精细结构或大视角变化下的新视角合成能力仍可能受限，需更多场景验证。

（完）
