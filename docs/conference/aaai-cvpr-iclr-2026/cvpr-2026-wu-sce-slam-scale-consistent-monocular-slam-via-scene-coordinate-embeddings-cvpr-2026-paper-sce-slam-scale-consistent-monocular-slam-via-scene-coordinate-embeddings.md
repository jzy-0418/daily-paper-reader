---
title: "SCE-SLAM: Scale-Consistent Monocular SLAM via Scene Coordinate Embeddings"
title_zh: SCE-SLAM：基于场景坐标嵌入的尺度一致单目SLAM
authors: "Wu, Yuchen, Li, Jiahe, Yu, Xiaohan, Yu, Lina, Zheng, Jin, Bai, Xiao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wu_SCE-SLAM_Scale-Consistent_Monocular_SLAM_via_Scene_Coordinate_Embeddings_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 4.0
evidence: 单目SLAM通过全局尺度一致性实现建图
tldr: 单目视觉SLAM虽可在资源受限平台实现三维重建与导航，却存在尺度漂移，即长序列中估计尺度逐渐发散的问题，因为现有帧间方法依赖局部优化而缺乏跨窗口全局约束。本文提出端到端SLAM系统SCE-SLAM，通过学习到的场景坐标嵌入编码规范尺度下的三维几何关系，并结合几何引导聚合模块维持尺度一致性。实验表明该系统在长序列上有效抑制尺度漂移。该工作为无外部传感器辅助的建图提供新思路，但不涉及多传感器融合。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-sce-slam-scale-consistent-monocular-slam-via-scene-coordinate-embeddings-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2338, \"height\": 1749}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-sce-slam-scale-consistent-monocular-slam-via-scene-coordinate-embeddings-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 2436, \"height\": 929}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-sce-slam-scale-consistent-monocular-slam-via-scene-coordinate-embeddings-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 1859, \"height\": 1195}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-sce-slam-scale-consistent-monocular-slam-via-scene-coordinate-embeddings-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 2314, \"height\": 870}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-sce-slam-scale-consistent-monocular-slam-via-scene-coordinate-embeddings-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 2325, \"height\": 1156}]"
motivation: 单目SLAM依赖局部帧间优化，缺乏跨窗口全局约束，导致长序列中估计尺度逐渐发散。
method: 提出端到端SCE-SLAM，用场景坐标嵌入作为规范尺度参考，并通过几何引导聚合维持尺度一致。
result: 在长序列场景中有效抑制尺度漂移，保持全局尺度一致性。
conclusion: 该工作提升了单目SLAM的长期尺度稳定性，但属于单一视觉模态方法，未使用多传感器融合。
---

## Abstract
Monocular visual SLAM enables 3D reconstruction from internet video and autonomous navigation on resource-constrained platforms, yet suffers from scale drift, i.e., the gradual divergence of estimated scale over long sequences. Existing frame-to-frame methods achieve real-time performance through local optimization but accumulate scale drift due to the lack of global constraints among independent windows. To address this, we propose SCE-SLAM, an end-to-end SLAM system that maintains scale consistency through scene coordinate embeddings, which are learned patch-level representations encoding 3D geometric relationships under a canonical scale reference. The framework consists of two key modules: geometry-guided aggregation that leverages 3D spatial proximity to propagate scale information from historical observations through geometry-modulated attention, and scene coordinate bundle adjustment that anchors current estimates to the reference scale through explicit 3D coordinate constraints decoded from the scene coordinate embeddings. Experiments on KITTI, Waymo, and vKITTI demonstrate substantial improvements: our method reduces absolute trajectory error by 8.36m on KITTI compared to the best prior approach, while maintaining 36 FPS and achieving scale consistency across large-scale scenes.

---

## 论文详细总结（自动生成）

# SCE-SLAM 论文总结

## 1. 核心问题与研究动机

- **问题背景**：单目视觉 SLAM 仅能恢复未知尺度的几何，核心挑战是**尺度漂移（scale drift）**，即长序列中估计尺度逐渐发散。
- **现有方法局限**：帧间（frame-to-frame）方法通过局部滑动窗口优化实现实时性，但各窗口独立建立尺度参考、缺乏跨窗口全局约束，导致尺度碎片化和地图不一致；而度量深度预测、多视角几何大模型（如 MASt3R、VGGT 类）或帧到模型方法则计算开销过大，难以实时。
- **核心洞察**：尺度是环境的持久几何不变量，应具备**时间尺度记忆**；光流约束本质上是尺度无关的（任意统一缩放产生相同像素对应），因此传统 BA 无法显式维持跨窗口尺度一致性。
- **研究目标**：在保持帧间方法实时效率的同时实现尺度一致的长期单目 SLAM，且不依赖外部度量深度先验或重型全局表示。

## 2. 方法论

### 整体架构
- **端到端双分支架构**（扩展自 DPVO）：
  - **光流分支**：提供像素级局部约束，保证跟踪精度。
  - **场景坐标分支**：通过 patch 级场景坐标嵌入 $h^{xyz}$ 维持全局尺度一致性。
- **特征提取**：CNN backbone 融合预训练 DINOv3 特征（1×1 卷积融合），得到匹配特征与上下文特征。
- **Patch 采样**：区别于 DPVO 随机采样，采用 SuperPoint 关键点采样（每帧 80 个 patch，3×3 大小），保证多视角可观测性与可跟踪性。
- **双隐状态表示**：
  - $h^{flow}\in\mathbb{R}^{384}$：边级（edge-centric），编码瞬时像素运动，尺度无关。
  - $h^{xyz}\in\mathbb{R}^{384}$：patch 级（patch-centric），编码规范尺度参考下的持久几何关系，尺度感知，初始化为零。

### 模块一：几何引导尺度传播（Geometry-Guided Scale Propagation）
- **参考 patch 选择**：按历史 patch 的 BA 残差排序，保留残差最低的前 50%，并时间上限制在距当前窗口最近的 30 帧内，最终参考集 $R=1200$ 个 patch，以控制计算量。
- **几何调制注意力**：将特征相似度与 3D 空间距离结合，$\lambda$ 为可学习权重：
  $$e_{ar} = \frac{Q_a^\top K_r}{\sqrt{d}} - \lambda \|X_a - X_r\|^2$$
- **位置编码融合**：用 MLP 编码相对 3D 位移并融合到 value：$V^{geo}_r = V_r + \text{MLP}_{pos}(X_a - X_r)$。
- **空间相关性聚合**：$f^{sc} = \text{MLP}_{sc}(e_{ar}\cdot V^{geo}_r)$。
- **循环更新**：残差融合 $\tilde{h}^{xyz}=h^{xyz}+f^{sc}+f^{ctx}$，再经 GRU 实现跨迭代记忆累积。
- **帧级协调**：解码前通过 FrameAgg 聚合同帧 patch，保证同帧相机位姿下的尺度一致。

### 模块二：场景坐标束调整（Scene Coordinate Bundle Adjustment）
- **预测头**：SCHead 从 $h^{xyz}$ 解码残差 $\Delta X_k$ 与置信度 $w_k$，得到 $X^{prior}_k = X_k + \Delta X_k$，避免直接预测绝对坐标而丢弃 BA 几何信息。
- **双优化目标**（Gauss-Newton 交替求解）：
  - 光流残差 $r^{flow}_{ij}$：像素级局部精度，但尺度无关。
  - 场景坐标残差 $r^{xyz}_k = w^{xyz}_k(X^{prior}_k - T_{t(k)}\cdot\pi^{-1}(u_k,d_k))$：世界坐标下的显式尺度锚定约束，偏离参考尺度时产生修正梯度。
- **两阶段引导策略**：
  - Stage 1（初始化）：最小化光流残差，建立序列的规范尺度参考。
  - Stage 2（尺度锚定细化）：每轮迭代中 1 轮 SC 残差 BA + 2 轮光流残差 BA，实现局部精度与全局尺度一致性的平衡。
- **训练监督**：$L_{SC}=\sum_k \|X_k - X^{GT}_k\|^2$，总损失 $L_{total}=\lambda_1 L_{flow}+\lambda_2 L_{pose}+L_{SC}$（$\lambda_1=0.1,\lambda_2=10$）；前 10K 迭代冻结光流分支初始化坐标分支，随后联合优化。

## 3. 实验设计

- **数据集**：
  - KITTI Odometry（11 个驾驶序列，真实）
  - Waymo Open（9 个城市序列，真实）
  - Virtual KITTI（6 种天气条件，合成）
  - 4Seasons（定性闭环分析）
- **Benchmark 与指标**：ATE RMSE（米）、跨序列标准差（STD）、运行效率（FPS）；失败情形标注 TL（跟踪丢失）/OOM（显存不足）。
- **对比方法**：
  - 经典：ORB-SLAM2、LDSO
  - 帧间/学习型：DROID-VO、DPVO、DPV-SLAM、DPV-SLAM++、DROID-SLAM、MegaSaM
  - 多视角对齐/大模型类：MASt3R-SLAM、CUT3R、VGGT-Long
- **训练数据**：TartanAir 合成数据集，240K 迭代，AdamW（lr=8e-5，weight decay=1e-6），序列长度 15。
- **消融实验**：组件分析（表 4，5 组配置）、DINOv3 特征影响（表 5）、patch 采样策略可视化对比（图 5）、尺度一致性可视化（图 3，仅前 20 帧对齐）。

## 4. 资源与算力

- **论文未明确报告** GPU 型号、数量、训练总时长或显存占用等算力细节。
- 仅给出训练配置：TartanAir 上 240K 迭代、序列长度 15、两阶段课程训练（10K 迭代冻结光流分支）。
- 推理效率报告为 **36 FPS**，强调与帧间方法相当的实时性；但未说明测试硬件平台。

## 5. 实验数量与充分性

- **实验规模**：3 个主要数据集（KITTI 11 序列、Waymo 9 序列、vKITTI 6 天气条件）+ 1 个定性数据集（4Seasons）+ 2 组消融（组件、DINOv3）+ 2 组可视化分析（尺度漂移、patch 采样一致性），总体覆盖较全面。
- **公平性**：在有/无闭环（LC）条件下分别比较，区分了 DPVO、DPVO-SLAM 等不同基线设置；同时报告 ATE 与 STD，兼顾精度与稳定性；失败情形（TL/OOM）也如实标注。
- **充分性**：主实验与消融较充分，但存在以下欠缺：
  - 未对关键超参数（参考集比例 50%、30 帧窗口、$\lambda$、参考集大小 1200）做敏感性分析；
  - 未报告嵌入维度、patch 数量的消融；
  - 未给出训练/推理硬件与显存数据；
  - 与最新大模型类方法（如 π3 等）未做定量对比；
  - 缺少室内、动态场景、剧烈光照等更广泛场景的评估。

## 6. 主要结论与发现

- **KITTI**：带 LC 平均 ATE 为 **14.07m**，为所有方法（含有/无 LC）中最低，相比最佳先前方法降低 **8.36m**；无 LC 条件下平均 ATE 25.79m，优于 DPVO（53.61m）、DROID-VO（54.19m）等，并与带 LC 的 DPV-SLAM++（25.75m）相当。
- **Waymo**：平均 ATE **0.915m**，优于 MegaSaM（2.776m）、VGGT-Long（1.996m）、MASt3R-SLAM（5.560m）等，表明学到的嵌入比外部度量深度先验更有效。
- **Virtual KITTI**：平均 ATE **0.280m**，优于带 LC 的 DPV-SLAM++（0.343m），跨天气条件鲁棒。
- **尺度一致性验证**：仅用前 20 帧对齐时，本方法全程保持均匀尺度，而 DPVO、VGGT-Long 出现渐进尺度漂移。
- **闭环可靠性**：在 4Seasons 上成功闭环，而带显式闭环模块的 DPV-SLAM++ 因尺度碎片化而失败，说明尺度一致性是可靠闭环的前提。
- **消融结论**：DINOv3 特征单独使用提升有限（53.61→45.84m），但与几何引导聚合存在协同效应（25.79m；带 LC 14.07m）；SuperPoint 采样显著优于随机采样（31.83→25.79m）；几何调制注意力 + 参考 patch 选择 + 帧级聚合带来主要增益（43.62→31.83m）。

## 7. 优点

- **问题定位清晰**：将尺度漂移归因于“缺乏时间尺度记忆”，并提出与光流约束互补的显式尺度锚定机制，理论动机自洽。
- **轻量高效**：以 patch 级隐式嵌入替代 NeRF/3DGS 等重型场景表示与全局注意力，保持 36 FPS 实时性，同时避免二次复杂度。
- **几何先验融入合理**：用 3D 空间邻近性调制注意力（距离惩罚 + 相对位移 MLP），既降低计算量又抑制虚假长程关联，并基于 BA 残差筛选可靠参考 patch。
- **双阶段训练与两阶段 BA 调度设计巧妙**：由光流初始化规范尺度，再由坐标分支内化并传播，形成尺度一致性的自举闭环。
- **评估方式有洞察**：采用“仅前 20 帧对齐”的评估来直接暴露尺度漂移，而非仅依赖全局对齐后的 ATE，更贴近尺度一致性的本质。
- **多基准、跨合成/真实、跨天气验证**，且消融设计较有针对性。

## 8. 不足与局限

- **算力信息缺失**：未报告 GPU 型号/数量、训练时长、显存与参数量，复现与成本评估困难。
- **训练依赖合成数据**：仅在 TartanAir 上训练，存在 sim-to-real 泛化风险，真实场景下的尺度参考初始化质量未充分讨论。
- **场景覆盖有限**：评估集中于自动驾驶（KITTI/Waymo/vKITTI/4Seasons），缺少室内、动态物体、剧烈光照变化、手持/机器人等场景；方法对动态场景与无纹理区域的鲁棒性未知。
- **超参数敏感性未验证**：参考 patch 比例（50%）、时间窗口（30 帧）、参考集规模（1200）、注意力距离权重 $\lambda$ 等均为固定设定，缺少消融与敏感性分析。
- **初始化依赖**：$h^{xyz}$ 初始化为零，Stage 1 尺度参考完全由光流 BA 建立，若初始化阶段漂移或失败，可能影响后续尺度锚定。
- **单模态局限**：方法为纯视觉单目，不涉及多传感器融合（如 IMU、轮速计），在极端运动或退化场景下缺乏互补信息。
- **绝对精度仍有空间**：无 LC 条件下 KITTI 平均 ATE 25.79m，绝对精度仍受长序列累积误差影响；与带 LC 方法相比，闭环后性能提升显著，说明方法本身尚不能完全替代闭环机制。
- **对比时效性**：未与部分最新大模型类 SLAM（如 π3、其他 2025 年后工作）进行定量比较，部分基线（如 CUT3R、MASt3R-SLAM）在 KITTI/Waymo 上出现 OOM/TL，削弱了对比的全面性。

（完）
