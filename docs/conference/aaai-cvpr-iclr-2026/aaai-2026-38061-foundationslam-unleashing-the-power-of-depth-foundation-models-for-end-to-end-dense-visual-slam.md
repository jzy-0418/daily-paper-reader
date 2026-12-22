---
title: "FoundationSLAM: Unleashing the Power of Depth Foundation Models for End-to-End Dense Visual SLAM"
title_zh: FoundationSLAM：释放深度基础模型潜力的端到端稠密视觉SLAM
authors: "Yuchen Wu, Jiahe Li, Fabio Tosi, Matteo Poggi, Jin Zheng, Xiao Bai"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38061/42023"
tags: ["query:multisensor"]
score: 4.0
evidence: 联合优化位姿与深度的单目稠密SLAM
tldr: 现有基于光流的单目稠密SLAM缺乏几何一致性，导致跟踪与建图精度和鲁棒性不足。本文提出FoundationSLAM，借助深度基础模型引导光流估计，构建几何感知的混合光流网络，并设计双一致光束法平差层联合优化关键帧位姿与深度，同时引入可靠性感知细化机制。实验表明该系统在跟踪与建图精度上优于既有方法，为学习式单目稠密SLAM提供了几何一致的新路径。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 既有光流式单目稠密SLAM缺乏几何一致性，影响跟踪与建图的精度和鲁棒性。
method: 用深度基础模型引导构建几何感知混合光流网络，并加入双一致光束法平差层与可靠性感知细化。
result: 在多关键帧上实现一致的深度与位姿推断，跟踪与建图精度优于现有方法。
conclusion: 该系统提升了单目稠密SLAM的几何一致性，但仅使用单一视觉模态，未涉及多传感器融合。
---

## Abstract
We present FoundationSLAM, a learning-based monocular dense SLAM system that addresses the absence of geometric consistency in previous flow-based approaches for accurate and robust tracking and mapping.
Our core idea is to bridge flow estimation with geometric reasoning by leveraging the guidance from foundation depth models. 
To this end, we first develop a Hybrid Flow Network that produces geometry-aware correspondences, enabling consistent depth and pose inference across diverse keyframes. 
To enforce global consistency, we propose a Bi-Consistent Bundle Adjustment Layer that jointly optimizes keyframe pose and depth under multi-view constraints. Furthermore, we introduce a Reliability-Aware Refinement mechanism that dynamically adapts the flow update process by distinguishing between reliable and uncertain regions, forming a closed feedback loop between matching and optimization.
Extensive experiments demonstrate that FoundationSLAM achieves superior trajectory accuracy and dense reconstruction quality across multiple challenging datasets, while running in real-time at 18 FPS, demonstrating strong generalization to various scenarios and practical applicability of our method.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：单目稠密视觉 SLAM 近年以稠密光流作为跟踪与建图的统一表示，DROID-SLAM 及其变体已建立较强基线。
- **核心问题**：现有基于光流的单目稠密 SLAM 主要在二维图像空间估计像素对应关系，缺乏几何感知与多视图几何约束，导致：
  - 弱纹理、重复纹理、遮挡和模糊区域匹配不一致；
  - 优化过程中误差累积，深度出现结构伪影、分层歧义和不完整几何；
  - 跟踪位姿与稠密重建质量下降。
- **整体含义**：论文试图把深度基础模型提供的几何先验引入光流匹配，并通过多视图一致性优化与可靠性反馈形成闭环，使单目稠密 SLAM 从“纯 2D 匹配驱动”转向“几何感知匹配 + 多视图约束优化”的紧耦合范式。
- **目标**：在保持实时性的同时，提升轨迹精度和稠密重建质量，并增强跨场景泛化能力。

## 2. 方法论

### 2.1 核心思想

FoundationSLAM 是一个全可微、紧耦合的单目稠密 SLAM 框架，包含三个关键模块：

1. **Hybrid Flow Network**：利用深度基础模型的几何先验增强光流对应估计；
2. **Bi-Consistent Bundle Adjustment Layer**：联合优化关键帧位姿与深度，并显式施加多视图几何一致性；
3. **Reliability-Aware Refinement**：根据优化残差区分可靠与不可靠区域，选择性修正光流，形成匹配与优化的闭环反馈。

### 2.2 Hybrid Flow Network

- 采用双分支结构：
  - **几何先验分支**：使用冻结的 FoundationStereo FeatureNet 编码器，提供稳定的几何特征；
  - **任务特定适配分支**：可训练的 CNN 层，面向单目 SLAM 数据关联任务；
  - 两分支特征通过 \(3\times3\) 卷积和残差层融合，形成匹配描述子。
- 使用冻结的 FoundationStereo ContextNet 提供带几何先验的上下文特征。
- 在动态维护的关键帧图上，MixFeatureNet 提取匹配特征，Feature Aggregator 结合初始光流输入，Flow GRU 迭代预测光流增量 \(\Delta F\) 和置信度图 \(\omega\)。

### 2.3 Bi-Consistent Bundle Adjustment Layer

- **光流一致性残差**：将帧 \(i\) 的像素 \(u_i\) 按深度 \(D_i\) 反投影为 3D 点，经相对位姿 \(T_{ji}\) 变换并投影到帧 \(j\)：
  \[
  u_{\text{proj}}=\pi(T_{ji}\cdot\pi^{-1}(u_i,D_i))
  \]
  最小化其与预测对应点的差异：
  \[
  L_{\text{flow}}=\|u_{\text{proj}}-(u_i+F_{i\to j})\|_1
  \]
- **几何一致性残差**：进行对称双向检查，将帧 \(i\) 的 3D 点投影到帧 \(j\)，采样帧 \(j\) 深度后再反投影回帧 \(i\)：
  \[
  u_j=\pi(T_{ji}\cdot\pi^{-1}(u_i,D_i)),\quad
  u_i^{\text{back}}=\pi(T_{ij}\cdot\pi^{-1}(u_j,D_j))
  \]
  \[
  L_{\text{geo}}=\|u_i^{\text{back}}-u_i\|
  \]
  仅对 \(L_{\text{geo}}<\tau\)（\(\tau=1\) 像素）的像素计算，以避免遮挡和深度不连续区域被错误约束。
- **联合损失**：使用置信度 \(\omega(u_i)\) 平衡两类残差：
  \[
  L_{\text{BA}}=\sum_{u_i\in\Omega}
  \left(\omega(u_i)L_{\text{flow}}(u_i)+(1-\omega(u_i))L_{\text{geo}}(u_i)\right)
  \]
- 使用 Gauss-Newton 优化，对深度和位姿求雅可比并求解增量 \(\Delta D\)、\(\Delta T\)。每个迭代执行一次光流更新和两次 BA。

### 2.4 Reliability-Aware Flow Refinement

- **边级光流可靠性**：根据前向投影残差 \(L_{\text{proj}}<\tau_{\text{edge}}\) 生成二值掩码 \(M^{\text{edge}}_{i\to j}\)。
- **节点级几何可靠性**：计算关键帧 \(i\) 与所有邻居的平均几何残差，若小于 \(\tau_{\text{node}}\) 则置为可靠：
  \[
  M^{\text{node}}_i(u)=1 \quad \text{if} \quad
  \frac{1}{n}\sum_{j\in N(i)}L_{\text{geo}}^{(i,j)}(u)<\tau_{\text{node}}
  \]
- 最终可靠性掩码为：
  \[
  M_i(u)=M^{\text{edge}}_{i\to j}(u)\cdot M^{\text{node}}_i(u)
  \]
- **自适应更新策略**：
  - 可靠区域 \(M_i=1\)：保留局部相关性体积，使用高分辨率相关采样进行精细匹配；
  - 不可靠区域 \(M_i=0\)：屏蔽相关特征，仅依赖含几何先验的上下文信息进行修正。
- 实现中设置 \(\tau_{\text{edge}}=\tau_{\text{node}}=5\)，略大于相关搜索半径 3，以区分可靠代价体积匹配范围与几何先验修正范围。
- 算法流程为：计算 4D 相关体积 → 乘以可靠性掩码 → Feature Aggregator → Flow GRU 预测 \(\Delta F\) → 更新光流，并与 BA 优化形成闭环。

## 3. 实验设计

- **数据集与场景**：
  - 跟踪评估：TUM-RGBD、EuRoC MAV、ETH3D-SLAM；
  - 稠密重建评估：7Scenes（seq-01）和 EuRoC VICON room 序列；
  - 定性对比：TNT 数据集，以及 EuRoC、7Scenes 的重建可视化；
  - 训练数据：TartanAir 的 6 帧序列，构建 18 条边的共视关系图。
- **评价指标**：
  - 跟踪：ATE RMSE、AUC；
  - 建图：Accuracy、Completion、Chamfer Distance，距离截断在 0.5 米以内；
  - 效率：FPS。
- **对比方法**：
  - 经典稀疏方法：ORB-SLAM3；
  - 匹配式/学习式方法：DeepV2D、DeepFactors、DPV-SLAM、DPV-SLAM++、DROID-SLAM；
  - NeRF 类方法：GO-SLAM；
  - 几何增强方法：VGGT-SLAM、MASt3R-SLAM。
- **主要结果**：
  - TUM-RGBD 平均 ATE 为 0.024，优于 MASt3R-SLAM 的 0.030 和 DROID-SLAM 的 0.038；
  - EuRoC 平均 ATE 为 0.019，优于 DROID-SLAM 的 0.022 和 MASt3R-SLAM 的 0.041；
  - ETH3D-SLAM 上 ATE 为 0.069、AUC 为 24.775，均为最优；
  - 7Scenes 和 EuRoC 稠密重建中，Chamfer Distance 分别达到 0.047 和 0.048，整体最优；
  - 单张 RTX 4090 上推理速度为 18 FPS。

## 4. 资源与算力

- 训练使用 **8 张 RTX 4090 GPU**，批大小为 8，训练约 **5 天**。
- 训练步数为 300K，使用 AdamW 优化器和 OneCycleLR 调度，学习率 \(3.5\times10^{-4}\)，权重衰减 \(10^{-5}\)。
- 输入图像缩放至 \(512\times384\)。
- 测试时采用 ViT-S，并对基础模型编码使用半分辨率，单张 4090 上达到 18 FPS。
- 文中未明确报告显存占用、CPU 配置、推理内存消耗及训练总能耗。

## 5. 实验数量与充分性

- **实验规模**：
  - 跟踪实验覆盖 TUM-RGBD 9 条序列、EuRoC 11 条序列、ETH3D-SLAM；
  - 建图实验覆盖 7Scenes 和 EuRoC VICON 序列；
  - 消融实验在 EuRoC 上进行，包含 7 种组件组合；
  - 另有效率对比、TNT 定性对比、深度一致性和光流细化可视化。
- **充分性评价**：
  - 覆盖多个标准 benchmark 和多种范式基线，消融较完整地验证了 Bi-Consistent BA、Node-wise 与 Edge-wise 可靠性模块的贡献，整体较充分。
  - 但仍有不足：未报告多次运行的方差或统计显著性；消融主要在 EuRoC 单一数据集上完成；缺少大规模户外、长序列和回环场景；建图定量评估仅限少量序列；FPS 对比受关键帧数量、子图输出方式和分辨率策略影响，公平性有限；部分基线使用未标定图像或不同输出粒度，需谨慎解读。

## 6. 主要结论与发现

- 引入深度基础模型的几何先验可显著改善光流对应的几何一致性，从而提升位姿跟踪与稠密重建。
- 双向几何一致性约束和置信度加权 BA 能有效增强多视图一致性，减少分层和结构伪影。
- 基于优化残差的可靠性感知细化可针对孔洞、反射、重复纹理等困难区域进行选择性修正，优于简单将残差作为额外输入的做法。
- FoundationSLAM 在多个挑战性数据集上取得领先的轨迹精度和重建质量，同时保持 18 FPS 实时运行，显示出较好的泛化性和实用潜力。

## 7. 优点

- **紧耦合闭环设计**：光流估计、BA 优化和可靠性反馈相互驱动，而非简单串联。
- **几何先验注入方式明确**：双分支混合光流网络将冻结基础模型特征与任务适配特征融合。
- **双向一致性约束**：同时使用光流残差和对称几何残差，并通过置信度加权平衡。
- **结构化可靠性细化**：不是简单把残差拼入网络，而是对可靠/不可靠区域采用不同更新路径，机制清晰。
- **实验覆盖较广**：在 TUM、EuRoC、7Scenes、ETH3D、TNT 上验证，并与经典、学习式、NeRF 类和几何增强方法对比。
- **实时性较好**：在单目 RGB 输入下达到 18 FPS，兼顾精度与效率。

## 8. 不足与局限

- **模态与场景限制**：仅使用单目 RGB，未涉及多传感器融合、惯性、深度或事件相机；缺少大规模户外、长时序和回环检测评估。
- **训练域偏差风险**：训练主要依赖 TartanAir 合成数据，虽在多个真实数据集测试，但仍可能存在域差距。
- **实验公平性需注意**：部分基线使用未标定图像、不同关键帧策略或子图级输出；FPS 对比未完全统一关键帧数量和计算条件。
- **统计充分性有限**：未报告重复实验方差、置信区间或显著性检验；消融仅在 EuRoC 上完成。
- **建图评估范围有限**：定量重建仅覆盖 7Scenes 和 EuRoC 的部分序列，且距离截断为 0.5 米，可能掩盖大尺度误差。
- **系统级能力未充分讨论**：未明确讨论回环闭合、重定位、长期漂移、失败恢复和内存占用；推理速度依赖半分辨率基础编码和关键帧管理。
- **先验依赖**：方法性能可能受冻结基础模型特征质量及跨域泛化能力影响，论文未充分分析先验失效时的退化行为。

（完）
