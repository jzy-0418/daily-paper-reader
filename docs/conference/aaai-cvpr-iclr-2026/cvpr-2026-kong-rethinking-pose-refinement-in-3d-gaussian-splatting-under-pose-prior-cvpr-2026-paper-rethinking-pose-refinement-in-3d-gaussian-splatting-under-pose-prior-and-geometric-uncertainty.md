---
title: Rethinking Pose Refinement in 3D Gaussian Splatting under Pose Prior and Geometric Uncertainty
title_zh: 重新审视位姿先验与几何不确定性下的3D高斯溅射位姿优化
authors: "Kong, Mangyu, Lee, Jaewon, Lee, Seongwon, Kim, Euntai"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kong_Rethinking_Pose_Refinement_in_3D_Gaussian_Splatting_under_Pose_Prior_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 7.0
evidence: 面向3DGS的位姿优化，处理先验与几何不确定性
tldr: 现有3D高斯溅射位姿优化对初始位姿与重建几何高度敏感，单一确定性的位姿先验和几何误差会通过PnP传播并扭曲优化结果。本文系统分析这两类不确定性来源，并提出相应的鲁棒位姿优化方案，使优化过程在先验不准确和几何存在缺陷时仍能稳定收敛。实验表明该方法在多种不确定性条件下均优于原有流程，提升了定位与位姿估计精度。该工作为基于3DGS的定位与跟踪模块提供了更可靠的位姿优化基础。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 899, \"height\": 595}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 2404, \"height\": 498}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 500, \"height\": 506}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 505, \"height\": 506}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 1068, \"height\": 1080}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 6, \"index\": 6, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 6, \"index\": 7, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kong-rethinking-pose-refinement-in-3d-gaussian-splatting-under-pose-prior-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 1400, \"height\": 800}]"
motivation: 3DGS位姿优化对初始位姿和重建几何高度敏感，先验与几何误差会经由PnP求解器传播并破坏收敛。
method: 论文剖析位姿先验不确定性与几何不确定性两类来源，并构建对二者鲁棒的3DGS位姿优化流程。
result: 在存在位姿先验偏差与重建缺陷的场景中，所提方法显著提升位姿优化稳定性与定位精度。
conclusion: 该研究揭示了3DGS位姿优化的不确定性机理，为基于高斯表示的定位与跟踪提供更鲁棒的方案。
---

## Abstract
3D Gaussian Splatting (3DGS) has recently emerged as a powerful scene representation and is increasingly used for visual localization and pose refinement. However, despite its high-quality differentiable rendering, the robustness of 3DGS-based pose refinement remains highly sensitive to both the initial camera pose and the reconstructed geometry. In this work, we take a closer look at these limitations and identify two major sources of uncertainty: (i) pose prior uncertainty, which often arises from regression or retrieval models that output a single deterministic estimate, and (ii) geometric uncertainty, caused by imperfections in the 3DGS reconstruction that propagate errors into PnP solvers. Such uncertainties can distort reprojection geometry and destabilize optimization, even when the rendered appearance still looks plausible.To address these uncertainties, we introduce a relocalization framework that combines Monte Carlo pose sampling with Fisher Information-based PnP optimization. Our method explicitly accounts for both pose and geometric uncertainty and requires no retraining or additional supervision. Across diverse indoor and outdoor benchmarks, our approach consistently improves localization accuracy and significantly increases stability under pose and depth noise.

---

## 论文详细总结（自动生成）

# 论文总结：Rethinking Pose Refinement in 3D Gaussian Splatting under Pose Prior and Geometric Uncertainty

## 1. 核心问题与整体含义

- **研究背景**：3D Gaussian Splatting（3DGS）已成为视觉定位与位姿精化的重要场景表示，其"渲染-比较（render-and-compare）"式流程（先渲染合成视图，再用 2D–2D 匹配 + 渲染深度提升为 2D–3D 对应，最后用 PnP-RANSAC 求解）在当前定位精度上处于领先地位。
- **核心问题**：现有 3DGS 位姿精化流程隐含两个过强假设，导致鲁棒性不足：
  1. **位姿先验不确定性**：回归/检索模型（APR/SCR）只输出单个确定性位姿估计，一旦先验偏差大或被遮挡，匹配质量急剧下降，精化结果高度依赖初值。
  2. **几何不确定性**：3DGS 的椭球基元只是近似，稀疏视角重建或含动态物体区域的几何精度在空间上分布不均；现有方法把所有渲染深度等权信任，几何误差会经由 PnP 求解器传播，扭曲重投影几何并破坏优化稳定性——即使渲染外观看起来仍然合理。
- **整体含义**：论文主张将 3DGS 位姿精化从"确定性流程"重构为"概率化、不确定性感知"的流程，从而在先验不准确和几何有缺陷时仍能稳定收敛，且**无需重训练、无需额外监督**。

## 2. 方法论（UGS-Loc 框架）

- **总体思路**：将位姿先验表示为分布，通过蒙特卡洛采样探索多个假设；同时从高斯参数直接量化几何不确定性，并将其注入 PnP-RANSAC，实现"双不确定性联合建模"。

### 2.1 蒙特卡洛精化（Monte Carlo Refinement，应对位姿先验不确定性）
- 受 MCL（蒙特卡洛定位）启发，将相机位姿表示为带权粒子集合 $\mathcal{P}=\{(T^{(m)}, w^{(m)})\}_{m=1}^{M}$。
- **关键改造**：用局部优化（即下文 3.3 的 PnP 精化）替代标准 MCL 中无方向的"预测/随机扰动"步骤，作为**有向预校正机制**，引导每个粒子收敛到似然分布附近的众数，从而缓解 6DoF 高维状态空间采样效率低的问题。
- **重要性权重设计**（避免额外的光度渲染误差，抗域偏移与外观变化）：
  - 使用匹配模块固有的**匹配置信度图 $S_m$** 与**几何不确定性图 $U_m$**，权重定义为二者乘积的归一化：
    $$w^{(m)} = \frac{\sum_{i=1}^{n_m} S_m(r_i)\cdot(1-U_m(r_i))}{\sum_{j=1}^{M}\sum_{i=1}^{n_j} S_j(r_i)\cdot(1-U_j(r_i))}$$
  - 论文通过 Fig. 3 验证：高匹配置信度、低几何不确定性均与更小的定位误差强相关。
- 最终位姿通过对粒子按权重重采样获得（取最高权重粒子或 SE(3) 加权均值）。

### 2.2 Fisher 信息引导的位姿精化（应对几何不确定性）
- **Fisher 信息近似**：基于 FisherRF 的思路，扩展到锚点式高斯表示（Scaffold-GS），参数 $\theta=(\phi, g)$，$g=D(\phi)$；Fisher 信息定义为对数似然负 Hessian 的期望，并用 Laplace 近似取对角元素加正则项：
  $$H''[y|x,\theta] \simeq \mathrm{diag}\big((\nabla_\theta f)^\top(\nabla_\theta f)\big) + \lambda I$$
  单次反向传播即可获得。
- **深度不确定性聚合**：将训练视角 $x_i$ 的 Fisher 信息累加为全局矩阵 $G=\sum_i H''[y|x_i,\theta]$，再按 3DGS 渲染公式将每个高斯沿射线的深度贡献加权求和，投影为逐像素 2D 不确定性图：
  $$U = \frac{1}{N}\sum_{i=1}^{N}\mathrm{tr}(G_i)\, d_i \alpha_i \prod_{j=1}^{i-1}(1-\alpha_j)$$
- **不确定性引导的 PnP 采样**：将每个 2D–3D 对应的不确定性 $U(r_i)$ 归一化为 $\bar{U}\in[0,1]$，构造采样权重
  $$s_i = e^{-\beta \bar{U}(r_i)} + \epsilon$$
  使 RANSAC 的最小子集采样偏向几何可靠区域，并进一步把该权重用于**加权共识评估**（最终位姿由最大化 $\sum s_i$ 选出），迭代使用 EPnP 求解。Fig. 4 显示高不确定性区域的对应被自然抑制，内点更可靠。

### 2.3 实现细节
- 全程固定迭代次数 $N=2$、粒子数 $m=8$；粒子间用多进程并行处理。
- 匹配模块默认 MASt3R（不微调）；扰动噪声：首次迭代平移 10cm / 旋转 0.01°，后续迭代 1cm / 0.01°。
- Fisher 信息仅对 Scaffold-GS 的锚点特征与局部高斯偏移计算；Scaffold-GS 训练 30k 迭代并采用曝光自适应策略。

## 3. 实验设计

- **数据集/场景**：
  - **7Scenes**（室内，7 个场景，1–18 m³）
  - **12Scenes**（室内，更大范围 14–79 m³）
  - **Cambridge Landmarks**（室外大尺度，875–5600 m²，4 个场景，光照与视角变化显著）
- **Benchmark 指标**：中位平移误差（cm）与旋转误差（°）；召回率（在 [2cm, 2°] 与 [5cm, 5°] 阈值下的准确率）。
- **对比方法**：
  - APR：PoseNet、MS-Transformer、LENS、DFNet、Marepo、RAP 等；
  - SCR：DSAC*、ACE、GLACE；
  - 神经渲染后精化（NRP）：FQN-MN、CrossFire、pNeRFLoc、NeFeS 30/50、HR-APR、NeRFMatch、MCLoc、GS-CPR、STDLoc 等。
- **组合方式**：以 DFNet、Marepo、ACE 作为位姿先验，与 GS-CPR 及本文方法组合对比；另构造 **GS-CPR²**（迭代式确定性精化）作为公平基线。
- **消融实验**：
  - 与简单迭代精化的对比（Cambridge，Fig. 6）；
  - 粒子数影响（2/4/8/16，Table 5）；
  - 不同 2D 匹配模块（SuperPoint+LightGlue vs. MASt3R，Table 6）；
  - 不确定性引导 PnP 的定性效果（Fig. 4）；
  - 匹配置信度/几何不确定性与误差的相关性统计（Fig. 3）。

## 4. 资源与算力

- **GPU**：NVIDIA RTX A5000（文中表述为"all experiments are conducted on an NVIDIA RTX A5000 GPU"，未明确 GPU 数量）。
- **训练**：Scaffold-GS 训练 30k 迭代（沿用 GS-CPR 设置）；文中**未给出**训练总时长、场景数×训练时长的具体统计。
- **推理开销**：m=8 时渲染全部粒子视图 190 ms，批处理 MASt3R 推理 492 ms，不确定性引导 PnP（多进程）377 ms；端到端每迭代约 **1.1 s**，总计约 2.2 s（N=2）。文中对比 MCLoc 的 80 迭代约 2.4 s/query。

## 5. 实验数量与充分性

- **规模**：3 个标准数据集（共 23 个子场景）+ 2 个室内/室外维度 + 多组先验组合（DFNet / Marepo / ACE），共 4 张主结果表 + 2 张消融表 + 3 张分析图（Fig. 3/4/6）。
- **充分性评估**：
  - **较充分**：覆盖室内外、小/大尺度场景；覆盖多种位姿先验（强/弱先验，如 DFNet 与 ACE 误差差约 5 倍）；覆盖多种匹配器（稀疏 vs 稠密）；包含"是否只是多迭代带来的收益"的关键对照（GS-CPR²），这对论证公平性很重要。
  - **客观性**：指标采用领域通用的中位误差与阈值召回率；与 GS-CPR 使用同一基线与同一匹配器（MASt3R）对比，较为公平。
  - **不足**：缺少对 β、ε、λ 等超参数的敏感性分析；缺少与部分最新 NeRF 类精化方法在 12Scenes/Cambridge 上的完整对比；未报告多次运行的方差/置信区间。

## 6. 主要结论与发现

- 在 7Scenes 上，相对 ACE/DFNet/Marepo 先验，中位平移与旋转误差改善约 **40%**；相对确定性基线 GS-CPR 再提升约 **20%**；平均误差达 0.64 cm / 0.21°（ACE + Ours）。
- 在 [2cm, 2°] 严格阈值下平均召回率：DFNet + UGS-Loc 达 **95.1%**，优于 GS-CPR（76.5%）与迭代版 GS-CPR²（86.1%），说明收益**并非来自迭代次数**，而是来自概率化建模。
- 在 12Scenes 上，[2cm, 2°] 准确率最高达 **99.1%**，中位误差最低（0.4 cm / 0.18°）。
- 在 Cambridge 上，相对 GS-CPR 中位平移误差降低约 **30%**；DFNet 与 ACE 两种差距很大的先验经精化后结果接近（10.7 vs 10.5 cm），甚至在 Shop 场景 DFNet 先验结果优于 ACE 先验精化结果，体现对先验噪声的鲁棒性。
- 粒子数从 2 增至 16 时精度持续提升（Cambridge 平均 11.8→9.6 cm），说明多假设采样能更好覆盖先验不确定性、避免局部最优。
- 使用轻量稀疏匹配器（SuperPoint+LightGlue）也能取得与稠密匹配器接近的精度（11/0.26 vs 11/0.20），说明框架对匹配器不敏感。
- 匹配置信度高、几何不确定性低与位姿误差小强相关，验证了两类加权信号的有效性。

## 7. 优点

- **问题洞察清晰**：明确指出 3DGS 位姿精化中被忽视的两类不确定性来源，并将其与 PnP 误差传播机理关联，动机充分。
- **训练免费（training-free）**：无需重训练 3DGS、无需额外监督或场景特定调参，可直接接在现有 APR/SCR 先验之上，工程兼容性好。
- **不确定性量化有理论依据**：用 Fisher 信息直接从高斯参数（锚点特征与局部偏移）导出几何不确定性，并通过渲染权重投影为 2D 不确定性图，避免依赖光度误差，抗域偏移。
- **权重设计轻量**：复用匹配器自带的置信度图与几何不确定性图，省去额外渲染开销。
- **实验对照设计扎实**：专门构造迭代式 GS-CPR² 排除"多迭代即提升"的替代解释；同时给出先验质量差异极大（DFNet vs ACE）下的鲁棒性证据。
- **效率可控**：单次查询约 2.2 s，优于同类蒙特卡洛方法 MCLoc；并明确报告各模块耗时拆分，便于复现与调优。

## 8. 不足与局限

- **对场景表示的依赖**：Fisher 信息推导基于 **Scaffold-GS（锚点式）** 参数（锚点特征与局部高斯偏移），方法是否能直接迁移到标准 3DGS 或其他变体未充分验证。
- **近似带来的误差**：Fisher 信息使用对角 Hessian + Laplace 近似，忽略参数相关性；聚合仅基于**训练视角**累积，测试视角变化下的不确定性可能被低估。
- **超参数缺乏敏感性分析**：扰动范围（10cm/0.01°、1cm/0.01°）、采样权重中的 β、ε，以及 Hessian 正则 λ 均为固定设定，未报告取值依据或鲁棒性范围。
- **概率建模较简化**：粒子采样采用均匀分布扰动而非学习到的先验分布；重要性权重由两项启发式指标乘积构成，缺乏概率意义上的校准（calibration）验证。
- **计算成本**：端到端约 1.1 s/迭代、2.2 s/查询，对实时性要求高的 AR/VR 或机器人应用仍偏重；且粒子数与精度存在明确权衡。
- **评测覆盖有限**：仅在静态、已重建好的场景上评测；未涉及动态场景、极端光照/遮挡、以及在线增量式建图等更复杂条件；部分对比方法（如最新 NeRF 类精化）未在所有数据集上完整覆盖。
- **统计严谨性**：未报告多次随机种子运行的均值/方差，也缺少失败案例的系统分析（例如先验极端错误时的崩溃边界）。

（完）
