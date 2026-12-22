---
title: "x^2-Fusion: Cross-Modality and Cross-Dimension Flow Estimation in Event Edge Space"
title_zh: x^2-Fusion：事件边缘空间中的跨模态与跨维度流估计
authors: "Guo, Ruishan, Ruan, Ciyu, Wang, Haoyang, Gong, Zihang, Xu, Jingao, Chen, Xinlei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_x2-Fusion_Cross-Modality_and_Cross-Dimension_Flow_Estimation_in_Event_Edge_Space_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 4.0
evidence: 以统一潜在空间融合图像、LiDAR与事件数据
tldr: 现有图像、LiDAR与事件相机联合估计光流与场景流的方法在各模态独立特征空间中运作，缺乏共享潜在空间，跨传感器错配难以消除且融合结构冗余。本文提出x^2-Fusion，利用事件相机固有的时空边缘信号构建统一的事件边缘空间作为锚定表示，把多模态融合重构为表示统一问题。实验表明该框架在跨模态与跨维度运动估计上简化了融合流程并改善对齐效果。该工作为异构传感器统一表征提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 418, \"height\": 311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 5, \"index\": 2, \"width\": 2461, \"height\": 910}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 3274, \"height\": 1600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 3342, \"height\": 1048}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 3087, \"height\": 1363}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 661, \"height\": 549}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 600, \"height\": 498}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-guo-x2-fusion-cross-modality-and-cross-dimension-flow-estimation-in-event-edge-space-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 660, \"height\": 549}]"
motivation: 现有多模态运动估计方法在不同异构特征空间中分别处理图像、LiDAR与事件数据，导致跨传感器错配无法解决。
method: 提出x^2-Fusion，以事件相机时空边缘信号构建统一事件边缘空间，将多模态融合转化为表示统一。
result: 在2D光流与3D场景流联合估计任务上验证，融合结构得到简化且跨模态对齐改善。
conclusion: 该工作说明共享潜在空间是解决异构传感器错配的关键，为多模态融合提供统一表示范式。
---

## Abstract
Estimating dense 2D optical flow and 3D scene flow is essential for dynamic scene understanding. Recent work combines images, LiDAR, and event data to jointly predict 2D and 3D motion, yet most approaches operate in separate heterogeneous feature spaces. Without a shared latent space that all modalities can align to, these systems rely on multiple modality-specific blocks, leaving cross-sensor mismatches unresolved and making fusion unnecessarily complex. Event cameras naturally provide a spatiotemporal edge signal, which we can treat as an intrinsic edge field to anchor a unified latent representation, termed the Event Edge Space. Building on this idea, we introduce x^2-Fusion, which reframes multimodal fusion as representation unification: event-derived spatiotemporal edges define an edge-centric homogeneous space, and image and LiDAR features are explicitly aligned in this shared representation. Within this space, we perform reliability-aware adaptive fusion to estimate modality reliability and emphasize stable cues under degradation. We further employ cross-dimension contrast learning to tightly couple 2D optical flow with 3D scene flow. Extensive experiments on both synthetic and real benchmarks show that x^2-Fusion achieves state-of-the-art accuracy under standard conditions and delivers substantial improvements in challenging scenarios.

---

## 论文详细总结（自动生成）

# x²-Fusion 论文结构化总结

## 1. 核心问题与整体含义（研究动机与背景）

- **任务背景**：稠密 2D 光流与 3D 场景流估计是动态场景理解的基础能力，广泛应用于自动驾驶、目标跟踪与三维重建。近期工作尝试联合使用图像、LiDAR 与事件相机数据，同时预测 2D 与 3D 运动。
- **核心痛点**：现有多模态方法大多将各模态保留在原生格式（图像为 2D 网格、LiDAR 为点云、事件为异步流），并在**彼此分离的异构特征空间**中做空间融合。作者归纳出三大问题：
  1. **高复杂度**：缺乏共享通道基，需要对每一对模态做两两对齐，导致模块堆叠（RPEFlow 的分阶段融合块、CMX 的成对矫正/注意力、VisMoFlow 的多个手工物理空间）。
  2. **信息侵蚀**：融合被推迟到后期阶段，早期模态特定失真难以通过跨模态交互纠正。
  3. **高脆弱性**：缺少共同表示基础，遇到曝光极端、LiDAR 稀疏或运动模糊等退化时对齐本身崩溃。
- **核心主张**：把多模态融合重新表述为**表示统一（representation unification）** 问题——利用事件相机天然的时空边缘信号作为内在“边缘场”，构建一个所有模态都能对齐的**同质潜在空间**（Event Edge Space, EES），从而实现简单、稳健、可扩展的融合。

## 2. 论文方法论

### 2.1 核心思想

- 选择**边缘**作为共同语言：边缘以模态无关的方式刻画物体边界与场景不连续，跨传感器结构一致。
- 选择**事件**作为锚点：事件在运动边缘处触发，空间聚合得到像素对齐的边缘曲线，时间聚合得到连续边缘轨迹；且事件与图像共享 2D 像素坐标、与 LiDAR 共享异步稀疏采样特性，构成“几何对齐图像 + 结构相似 LiDAR”的双重对应。
- 整体框架包含三大组件：**事件边缘编码器预训练 + 边缘锚定对称正则化**（Sec 3.1）、**可靠性感知自适应融合**（Sec 3.2）、**跨维度对比学习**（Sec 3.3）。

### 2.2 关键技术细节

**(1) 事件边缘编码器预训练（自监督）**
- 事件流时空体素化后输入稀疏 3D CNN，输出多尺度事件特征金字塔 {F^E_s}。
- 定义像素级事件边缘强度：
  `e_E(x,y) = Ã_E(x,y) · (1 − σ̃_t(x,y)) ∈ [0,1]`
  其中 Ã_E 为归一化事件活跃度，σ̃_t 为归一化时间方差；值越大表示运动边缘越强且时间越连贯。
- 预训练任务：将时间窗切成前后两半，用前半体素预测后半的边缘强度，损失为
  `L_edge^E = Σ_s λ_s ‖g_s(F_s^{E,past}) − e_s^{E,future}‖_1`
- 预训练完成后**冻结**事件编码器，其特征作为固定的“边缘原型”。

**(2) 图像–LiDAR 在 EES 中对齐**
- 图像编码器输出 2D 特征金字塔 F^I，LiDAR 编码器输出点级特征金字塔 F^L；分别接轻量投影头（1×1 卷积 / 共享 MLP）投影到共同通道维度 C_s：
  `Z^I_s = h^I_s(F^I_s), Z^L_s = h^L_s(F^L_s), Z^E_s ≡ F^E_s`
- 事件特征 Z^E **停止梯度**（stop-gradient）作为固定原型。
- **边缘锚定对称正则化**：对 2D 分支做像素级对齐（LiDAR 特征插值到图像平面），对 3D 分支做点云域对齐（采样图像/事件特征到投影点位置），用 ℓ1 距离度量三元组一致性：
  `D_s^{2/3D}(p) = Σ_{m,n∈{I,E,L}} ‖Z^m_s(p) − Z^n_s(p)‖_1`
  并以事件边缘图 e_E 作为权重先验加权求和，总对齐损失 `L_align = λ_2D L_align^{2D} + λ_3D L_align^{3D}`。

**(3) 可靠性感知自适应融合**
- **全局可靠性分数 ω_m**：通过时空分解——T(·) 用时间差分 + 卷积 + 线性投影捕捉细粒度时间变化，S(·) 用膨胀卷积 + 梯度幅值编码空间结构——经 softmax 归一化得到。
- **局部注意力 A_m(x)**：对三模态特征体 [Z^I, Z^L, Z^E] 施加高通滤波 (H) ⊕ 平均池化 (P) ⊕ 分组 1×1 卷积 (G) 后 softmax。
- **融合公式**：`F_fused(x) = Σ_m [ω_m A_m(x) / Σ_n ω_n A_n(x)] · Z^m(x)`，同时兼顾全局与局部可靠性。
- **交叉注意力 Transformer**：以 F_fused 为 Query，以辅助特征（2D 分支用 [Z^{L,2D}, Z^E]，3D 分支用 [Z^{I,3D}, Z^{E,3D}]）为 Key/Value，标准缩放点积注意力 + FFN + 残差连接。
- 采用对称双分支（2D/3D）解码器，每支均含一个可靠性感知自适应融合模块。

**(4) 跨维度对比学习（CCL）**
- **跨时间对比（pull）**：计算 2D/3D 特征的时间差分并经全局平均池化得运动向量 M^{2D}/M^{3D}（3D 特征先投影到 2D），用余弦相似度损失 `L_pull` 约束 2D–3D 运动一致性。
- **跨任务对比（push）**：用变分编码得到 2D/3D 潜在分布 N(μ,σ)，对采样潜在对施加对称 BCE 损失 `L_push`，最小化二者互信息以鼓励帧内互补性。
- 总对比损失 `L_contra = L_pull + γ·L_push`。

**(5) 总目标**
- `L_total = L_task + λ_align·L_align + λ_contra·L_contra`，其中 L_task 为 PWC 式由粗到细的流监督（逐层上采样并 warp 初始化下一层）。

## 3. 实验设计

- **数据集**：
  - **EKubric**（合成）：15,367 个带标注的 Image–LiDAR–Event 三元组。
  - **DSEC**（真实世界）：城市驾驶场景，含复杂交通元素。
- **退化压力测试**：依据已有噪声模型合成 4 种退化——图像欠曝、图像过曝、LiDAR 稀疏、LiDAR 漂移。
- **评价指标**：
  - 2D：EPE 2D、ACC 1px、Fl（EPE>3px 且误差>5% 的离群率）。
  - 3D：EPE 3D、ACC .05 / ACC .10（5cm / 10cm 内准确率）。
- **对比方法（约 14 个）**：
  - 单模态：RAFT、FlowFormer（图像）；PV-RAFT（点云）；E-RAFT（事件）。
  - 双模态：RAFT-3D（图像+深度）；CamLiFlow（图像+点云）；Diff-ABFlow、DCEIFlow、STFlow（图像+事件）。
  - 三模态：VisMoFlow（按原方法复现，代码不可得）、RPEFlow。
- **消融与定性分析**：
  - Table 2：EES 有效性（w/o EES、w/o 边缘锚定正则化、w/o 事件编码器预训练、完整模型）。
  - Table 3：跨维度学习与联合任务（Model#A 独立监督、Model#B 联合、Model#C 联合+CCL）。
  - 图 7：跨模态特征对齐的 t-SNE 可视化；图 8：2D/3D 融合特征的类内/类间距离与误差图；图 5–6：光流/场景流视觉对比。

## 4. 资源与算力

- **硬件**：训练使用 **4 块 NVIDIA RTX A6000 GPU**，评估在单 GPU 上完成。
- **训练配置**：PyTorch 实现；Adam 优化器，初始学习率 1e-4，权重衰减 1e-6，batch size 8；MultiStepLR 调度（指定里程碑处 0.5× 衰减）；同步批归一化 + 混合精度训练。
- **训练时长**：论文**未明确报告**具体训练时长/迭代次数/收敛时间，复现信息不完整。

## 5. 实验数量与充分性

- **实验规模**：
  - 2 个数据集（合成 + 真实）× 5 种条件（标准 + 4 种退化）× 约 14 个对比方法，构成主实验表（Table 1）。
  - 2 组核心消融（EES 组件 4 变体、跨维度学习 3 变体）。
  - 多组定性与可视化分析（t-SNE、误差图、视觉对比）。
- **充分性评价**：
  - **较充分**：合成与真实数据集互补；退化场景覆盖曝光与点云两类典型失效模式；消融直接对应三大技术组件；报告了参数量（8.2M）与效率对比。
  - **客观/公平性**：
    - 与 RPEFlow（9.8M）对比时，x²-Fusion 参数量更小却精度更高，比较相对公平。
    - **潜在偏差**：VisMoFlow 为作者自行复现（论文明确标注 † 表示代码不可用、按原方法复现），可能引入实现差异，影响公平性。
    - 退化数据由噪声模型**合成注入**，与真实极端环境仍有差距。

## 6. 主要结论与发现

- **性能 SOTA**：
  - EKubric 标准：EPE 2D 0.430、ACC 1px 96.86%、Fl 1.43%；EPE 3D 0.024、ACC .05 96.78%、ACC .10 97.62%。
  - DSEC 标准：EPE 2D 0.322、ACC 1px 95.80%、Fl 1.13%；EPE 3D 0.094、ACC .05 64.39%、ACC .10 78.27%。
  - 参数量仅 8.2M，小于 RPEFlow 的 9.8M。
- **退化鲁棒性显著**：如 EKubric 欠曝下 EPE 2D 从 RPEFlow 的 3.663 降至 1.143（提升 2.52），ACC 1px 从 33.96% 升至 68.87%；DSEC 漂移退化下 ACC .05 从 0.51% 提升至 19.36%。
- **EES 机制有效**：显式边缘中心空间把“对齐”从解码器中卸载，使解码器专注运动建模；边缘原型提供固定锚点，对称正则化把图像/LiDAR 特征拉向事件聚类（t-SNE 验证）。
- **跨维度学习有效**：联合 2D&3D 估计优于独立监督，叠加 CCL 后进一步提升（0.386→0.325 EPE 2D；0.113→0.103 EPE 3D），并呈现更紧凑的类内分布。
- **总体洞察**：共享潜在空间是解决异构传感器错配的关键，且事件锚点的双模态对应性是构建该空间的自然选择。

## 7. 优点

- **理念新颖**：首次提出边缘中心的同质潜在空间，将“多模态融合”重构为“表示统一”，替代堆叠式模态特定融合模块，架构更简洁可扩展。
- **锚点选择有物理依据**：事件与图像共享 2D 像素坐标、与 LiDAR 共享异步稀疏结构，双重对应关系论证充分。
- **自监督预训练 + 冻结原型 + stop-gradient**：提供稳定对齐锚点，避免联合训练中事件特征漂移。
- **对称正则化设计**：双向映射 I⇔E 与 L⇔E，配合事件边缘图加权，语义迁移明确。
- **两级可靠性建模**：全局分数 + 局部注意力的融合权重，针对退化场景有针对性。
- **跨维度对比学习双向约束**：pull（时间一致性）+ push（任务互补性），并用互信息/变分视角给出理论支撑。
- **效率与鲁棒性兼顾**：参数更少、精度更高，退化条件下增益尤为突出。
- **实验较完整**：合成+真实双数据、标准+4 种退化、消融与 t-SNE 定性分析相互印证。

## 8. 不足与局限

- **数据集覆盖有限**：仅在 EKubric（合成）与 DSEC（驾驶）上验证，未涵盖无人机、手持、室内等场景，泛化性证据不足；作者虽声称 EES 模态无关，但未做跨传感器扩展验证。
- **预训练流程增加复杂度**：事件编码器需额外的自监督预训练阶段并冻结，训练流程相对两段式，部署时对事件预训练质量有依赖。
- **复现基线风险**：VisMoFlow 为自行复现，可能与原论文存在实现差异，影响对比公平性。
- **退化合成真实性**：4 种退化由噪声模型合成，与真实极端天气/传感器故障仍有差距。
- **3D 精度仍有空间**：DSEC 上 ACC .05 仅 64.39%、ACC .10 78.27%，说明 3D 场景流绝对精度尚未达到理想水平。
- **敏感性分析缺失**：未系统报告 λ_align、λ_contra、γ 等损失权重的敏感性，也未分析预训练/冻结策略的边界条件。
- **推理效率未报告**：只给出参数量，未报告推理时延、显存占用等部署关键指标。
- **训练时长/收敛信息缺失**：未报告训练时间与迭代次数，复现门槛信息不完整。
- **事件相机固有噪声未深入讨论**：事件阈值敏感、噪声累积等实际部署问题在正文中讨论较少。

（完）
