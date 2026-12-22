---
title: "VarSplat: Uncertainty-aware 3D Gaussian Splatting for Robust RGB-D SLAM"
title_zh: VarSplat：面向鲁棒RGB-D SLAM的不确定性感知3D高斯溅射
authors: "Tran, Anh Thuan, Kosecka, Jana"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Tran_VarSplat_Uncertainty-aware_3D_Gaussian_Splatting_for_Robust_RGB-D_SLAM_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 不确定性感知的3DGS RGB-D SLAM，提升跟踪与建图鲁棒性
tldr: 现有3D高斯溅射SLAM隐式处理观测可靠性，在低纹理、透明表面与复杂反射区域易产生位姿漂移与全局对齐误差。本文提出VarSplat，显式学习每个高斯的表观方差，并借助全方差定律与alpha混合在单次光栅化中渲染可微的逐像素不确定性图。该不确定性图用于引导跟踪、子图配准与局部优化，从而提升RGB-D SLAM的定位鲁棒性与重建质量。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tran-varsplat-uncertainty-aware-3d-gaussian-splatting-for-robust-rgb-d-slam-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3300, \"height\": 1368}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tran-varsplat-uncertainty-aware-3d-gaussian-splatting-for-robust-rgb-d-slam-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 3476, \"height\": 1335}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tran-varsplat-uncertainty-aware-3d-gaussian-splatting-for-robust-rgb-d-slam-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 8, \"index\": 3, \"width\": 3000, \"height\": 1261}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tran-varsplat-uncertainty-aware-3d-gaussian-splatting-for-robust-rgb-d-slam-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 2685, \"height\": 1966}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tran-varsplat-uncertainty-aware-3d-gaussian-splatting-for-robust-rgb-d-slam-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 3000, \"height\": 2357}]"
motivation: 现有3DGS-SLAM隐式处理测量可靠性，在低纹理、透明与复杂反射区域易发生位姿漂移。
method: 显式学习每个高斯的表观方差，并用全方差定律与alpha混合在单次光栅化中渲染逐像素不确定性图。
result: 不确定性图引导跟踪、子图配准与局部优化，提升了RGB-D SLAM在困难区域的定位鲁棒性与重建质量。
conclusion: 将显式不确定性建模引入高斯溅射SLAM，有效缓解了退化场景下的漂移问题。
---

## Abstract
Simultaneous Localization and Mapping (SLAM) with 3D Gaussian Splatting (3DGS) enables fast, differentiable rendering and high-fidelity reconstruction across diverse real-world scenes. However, existing 3DGS-SLAM approaches handle measurement reliability implicitly, making pose estimation and global alignment susceptible to drift in low-texture regions, transparent surfaces, or areas with complex reflectance properties. To this end, we introduce VarSplat, an uncertainty-aware 3DGS-SLAM system that explicitly learns per-splat appearance variance. By using the law of total variance with alpha compositing, we then render differentiable per-pixel uncertainty map via efficient, single-pass rasterization. This map guides tracking, submap registration, and loop detection toward focusing on reliable regions and contributes to more stable optimization. Experimental results on Replica (synthetic) and TUM-RGBD, ScanNet, and ScanNet++ (real-world) show that VarSplat improves robustness and achieves competitive or superior tracking, mapping, and novel view synthesis rendering compared to existing studies for dense RGB-D SLAM.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：3D Gaussian Splatting（3DGS）因可微、快速光栅化和高保真重建，已成为稠密 RGB-D SLAM 的重要表示；但现有 3DGS-SLAM 通常**隐式处理观测可靠性**，在低纹理、透明/反射表面、深度不连续和遮挡边界处，均匀光度权重会使位姿估计和全局对齐产生漂移。
- **核心问题**：如何在线、端到端地显式建模 3DGS 的**外观不确定性**，并将其用于跟踪、子图配准和回环检测，以提升 RGB-D SLAM 在退化区域的鲁棒性。
- **整体含义**：VarSplat 将“每个高斯的表观方差”作为地图表示的一等参数，并通过全方差定律与 alpha 混合在单次光栅化中渲染逐像素不确定性图；不确定性不仅是可视化副产品，而是贯穿建图、跟踪、配准和回环的置信度信号。
- **定位**：作者称其为首个在在线 3DGS-SLAM 中学习 per-splat appearance variance 并渲染 per-pixel uncertainty 的系统；区别于几何深度方差、概率滤波或预训练不确定性预测器。

## 2. 方法论

- **核心思想**：每个 3D 高斯除位置、协方差/尺度、不透明度、SH 颜色外，额外学习外观方差 \(\sigma_i^2\in\mathbb{R}^3\)；该方差表示均值颜色周围的观测不确定性，而非几何协方差。建图时与颜色、几何联合优化；渲染时通过全方差定律得到可微逐像素方差 \(V\)。
- **表示与渲染**：
  - 子图 \(P_s\) 包含 \(N_s\) 个高斯 \(G_i(\mu_i,\Sigma_i,\alpha_i,s_i,c_i,\sigma_i^2)\)。
  - Alpha 混合权重 \(w_i=T_i\alpha_i,\ T_i=\prod_{j<i}(1-\alpha_j)\)；渲染颜色 \(C=\sum_i w_i c_i\)，深度 \(D=\sum_i w_i z_i\)。
  - 由全方差定律 \(\mathrm{Var}[X]=E[\mathrm{Var}(X|Z)]+\mathrm{Var}(E[X|Z])\)，条件于第 \(i\) 个高斯有 \(E[X|Z=i]=c_i,\ \mathrm{Var}(X|Z=i)=\sigma_i^2\)。
  - 逐像素不确定性为：
    \[
    V=\sum_i w_i(\sigma_i^2+c_i^2)-\left(\sum_i w_i c_i\right)^2
    \]
    该式与颜色/深度共享同一单次光栅化流程，保持在线效率。
- **建图优化**：
  - 损失 \(L_{\text{map}}=\lambda_{\text{color}}L_{\text{color}}+\lambda_{\text{depth}}L_{\text{depth}}+\lambda_{\text{reg}}L_{\text{reg}}+\lambda_{\text{var}}L_{\text{var}}\)。
  - 颜色为 L1+SSIM，深度为 L1，尺度正则为尺度 L1。
  - 方差损失采用高斯负对数似然形式：\(L_{\text{var}}=\frac{1}{2V}(\|\hat I-I\|_2^2+\|\hat D-D\|_2^2)+\log V\)；梯度经 \(V\) 传到每个 \(\sigma_i^2\)，即 \(\partial L_{\text{var}}/\partial\sigma_i^2=(\partial L_{\text{var}}/\partial V)w_i\)。作者强调使用平方 L2 而非 L1，以匹配高斯 NLL 的二阶矩假设。
- **不确定性加权**：
  - 对帧内像素和子图内高斯做中位数中心化对数缩放：\(e_V=\mathrm{median}(\log V)\)，\(w_p=\exp[-(\log V-e_V)/\tau]\)；对 \(\sigma^2\) 类似得到 \(w_s\)。方差越大权重越小。
- **下游模块**：
  - **跟踪**：在活动子图中优化位姿，光度项按逐像素不确定性权重加权，深度项不加权；跟踪时冻结方差并停止梯度。
  - **回环检测**：沿用 LoopSplat 的子图关键帧描述符，但用 per-splat 方差得到子图可靠性比例 \(r=\sum_j w_s\alpha_j/\sum_j\alpha_j\)，以 \(r_q r_{db}\) 调制跨子图相似度。
  - **子图配准**：检测回环后，用逐像素不确定性权重调制光度/深度配准损失。
  - **全局融合与细化**：用 TSDF 融合子图并初始化全局高斯，最终颜色细化阶段不使用不确定性权重，以聚焦外观质量。
- **算法流程概括**：流式 RGB-D 输入 → 子图初始化/扩展 → 联合优化位姿、高斯参数和 \(\sigma^2\) → 渲染颜色、深度和 \(V\) → 用 \(V\) 和 \(\sigma^2\) 分别指导跟踪、配准与回环 → 子图合并与全局细化。

## 3. 实验设计

- **数据集/场景**：
  - **Replica**（合成）：沿用先前工作 8 个序列。
  - **TUM-RGBD**（真实）：5 个序列。
  - **ScanNet**（真实）：6 个场景。
  - **ScanNet++**（真实）：5 个场景（a–e，指定 scene ID），并做新视角合成。
- **Benchmark/指标**：
  - 跟踪：关键帧平均绝对轨迹误差 **ATE RMSE（cm）**。
  - 重建：1 cm 体素网格，渲染深度 **Depth L1** 与对 GT 网格顶点的 **F1**。
  - 渲染：输入训练视角的 **PSNR、SSIM、LPIPS**；ScanNet++ 额外报告新视角合成 PSNR。
  - 运行时：每帧/每迭代时间。
- **对比方法**：
  - NeRF/神经隐式：NICE-SLAM、ESLAM、Point-SLAM、GO-SLAM、Loopy-SLAM、Uni-SLAM；部分表含 Co-SLAM、MIPS-Fusion。
  - 3DGS：SplaTAM、MonoGS、Gaussian-SLAM、LoopSplat、CG-SLAM；部分表含 Photo-SLAM。
  - 其中 Uni-SLAM 使用终止概率不确定性，CG-SLAM 使用深度几何不确定性，作为不确定性相关基线。
- **实验组织**：4 个跟踪表、1 个 Replica 重建表、2 个渲染表、3 个消融/运行时表，另有不确定性可视化和轨迹/配准定性图。

## 4. 资源与算力

- 文中仅在运行时表注明使用 **A100 80GB** 计算 Replica/Room0 的每帧和每迭代时间。
- **未明确说明** GPU 数量、总训练时长、每场景训练轮数、总能耗或多次运行硬件配置；因此无法从论文确定完整算力预算。
- 运行时结果：VarSplat 建图约 **1.9 s/帧**、跟踪约 **2.0 s/帧**；LoopSplat 分别约 1.2 s/帧和 1.8 s/帧；SplaTAM 约 5.8 s/帧和 3.5 s/帧。VarSplat 比 LoopSplat 略慢，但明显快于 SplaTAM/NICE-SLAM/Point-SLAM 的部分阶段。

## 5. 实验数量与充分性

- **数量**：覆盖 4 个数据集、约十余组表格式定量实验，包括：
  - 4 组跟踪实验（Replica、ScanNet++、TUM-RGBD、ScanNet）；
  - 1 组 Replica 重建实验；
  - 2 组渲染实验（3 数据集输入视角 + ScanNet++ 新视角）；
  - 2 组消融（不确定性模块组合、方差训练策略）；
  - 1 组运行时对比；
  - 多组定性可视化（挑战区域不确定性、消融轨迹/配准、深度对不确定性的影响）。
- **充分性**：
  - 优点：合成+真实、多场景、多类基线、跟踪/重建/渲染/运行时/消融均有覆盖，能支撑“不确定性提升鲁棒性”的主结论。
  - 局限：消融仅在 ScanNet 的 6 个场景上完成；部分数据集序列数较少；未报告多次随机运行的均值/方差或统计显著性；未系统评估不确定性校准质量（如 ECE、NLL 校准曲线）。
- **公平性**：
  - 与公开基线在同一数据集和指标下比较，并标注了部分特殊设置（如 Photo-SLAM 使用 ORB-SLAM3 特征）。
  - 但不同方法的实现、硬件、训练预算和序列选择可能不完全一致；表格中部分结果来自原论文，严格同算力/同调参对比有限。总体属于领域常见对比方式，但非完全受控实验。

## 6. 主要结论与发现

- **跟踪鲁棒性提升**：
  - Replica 平均 ATE RMSE **0.23 cm**，优于 LoopSplat 0.26、CG-SLAM 0.27。
  - ScanNet++ 平均 **1.69 cm**，优于 LoopSplat 2.05、Gaussian-SLAM 2.68；SplaTAM 在某场景失败至 443.10 cm。
  - TUM-RGBD 平均 **3.20 cm**，优于 LoopSplat 3.33、CG-SLAM 4.0。
  - ScanNet 平均 **6.5 cm**，优于 GO-SLAM 6.8、LoopSplat 7.7、CG-SLAM 8.1。
- **重建质量保持**：Replica 上 Depth L1 **0.50**、F1 **90.2%**，与 LoopSplat（0.51/90.4）接近，说明不确定性正则未明显破坏网格质量；但并非重建最佳（Loopy-SLAM 更优）。
- **渲染竞争力**：Replica PSNR 37.15、SSIM 0.986、LPIPS 0.109；TUM 23.14/0.883/0.248；ScanNet 24.92/0.848/0.422；ScanNet++ 新视角 PSNR 平均 **21.33** 为最佳。总体“competitive or superior”，但部分数据集上 Gaussian-SLAM 的 PSNR 更高。
- **消融结论**：
  - 不确定性用于跟踪+回环+配准三者组合最佳：ATE 从无不确定性的 **8.20** 降至 **6.53**；单独跟踪为 7.63，跟踪+回环 7.49，回环+配准 7.51。
  - 方差训练中，跟踪时冻结方差、加入深度残差、使用平方 L2 均有益；完整配置 6.53，冻结/无深度/用 L1 替代分别退化到 7.55/7.17/7.38。
- **定性发现**：高不确定性集中在低纹理墙面、深度空洞、透明/反射表面和遮挡边界；不确定性图可区分可靠区域，抑制错误回环和子图重影。

## 7. 优点

- **表示层面的创新**：首次在在线 3DGS-SLAM 中显式学习 per-splat appearance variance，而非依赖几何深度方差或预训练预测器。
- **渲染效率高**：利用全方差定律和 alpha 混合，将不确定性渲染嵌入同一单次可微光栅化，避免 Monte Carlo 采样或额外网络。
- **全流程一致性**：同一不确定性同时服务跟踪、子图配准和回环检测，形成局部到全局的置信度机制；方差在跟踪/配准中冻结并停止梯度，避免与位姿优化冲突。
- **理论形式清晰**：方差损失与高斯 NLL 对应，梯度可解析传到每个高斯的方差，解释性较好。
- **实验覆盖较广**：合成与真实数据集、多类 NeRF/3DGS 基线、跟踪/重建/渲染/运行时/消融均有报告。
- **工程可复现性较好**：方法建立在子图 3DGS-SLAM 流程上，模块化接入跟踪、回环和配准，且保持与现有 rasterizer 兼容。

## 8. 不足与局限

- **不确定性类型有限**：主要建模外观方差，未显式区分动态物体、运动模糊、传感器噪声或几何深度不确定性；对动态场景的鲁棒性未验证。
- **实验覆盖限制**：消融仅限 ScanNet 6 场景；未在大规模室外、长时动态或极端透明场景系统评估；部分数据集序列数较少。
- **公平性/统计性不足**：未报告多次运行方差、置信区间或显著性检验；部分基线结果来自不同硬件/实现，严格同预算对比不足。
- **实时性限制**：约 2 s/帧的跟踪与建图开销仍非实时；相比 LoopSplat 略慢，资源受限平台部署需优化。
- **不确定性校准未验证**：论文展示高不确定性区域合理，但缺少校准误差、NLL 校准或下游风险覆盖分析；安全关键应用仍需额外验证。
- **性能并非全面最佳**：重建指标为第三，部分渲染 PSNR 低于 Gaussian-SLAM；方法优势主要体现在跟踪鲁棒性和困难区域，而非所有重建/渲染指标。
- **应用限制**：依赖 RGB-D 输入和子图流程；回环检测仍依赖描述符与相似度调制，在重复结构、动态干扰或大尺度漂移下可能存在误检/漏检风险。

（完）
