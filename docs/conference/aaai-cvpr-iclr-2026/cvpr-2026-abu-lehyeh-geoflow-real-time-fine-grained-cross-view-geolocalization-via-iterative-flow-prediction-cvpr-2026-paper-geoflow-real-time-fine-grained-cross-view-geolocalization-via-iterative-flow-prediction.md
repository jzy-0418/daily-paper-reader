---
title: "GeoFlow: Real-Time Fine-Grained Cross-View Geolocalization via Iterative Flow Prediction"
title_zh: GeoFlow：基于迭代流预测的实时细粒度跨视角地理定位
authors: "Abu Lehyeh, Ayesh, Zhang, Xiaohan, Arrabi, Ahmad, Sultani, Waqas, Chen, Chen, Wshah, Safwan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Abu_Lehyeh_GeoFlow_Real-Time_Fine-Grained_Cross-View_Geolocalization_via_Iterative_Flow_Prediction_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 4.0
evidence: 无GPS场景下相机与卫星影像跨视角地理定位
tldr: GPS拒止区域的安全导航需要快速准确的定位，而细粒度跨视角地理定位中高精度模型往往难以实时。本文提出轻量高效的GeoFlow，学习直接的概率映射来预测修正当前位置假设所需的距离与方向位移，并配合迭代式推断算法逐步收敛。实验表明该方法在保持实时性的同时取得高精度定位，打破了精度与速度的权衡，可用于地面图像相对卫星图像的精准地理定位。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 728, \"height\": 353}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 727, \"height\": 353}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 347, \"height\": 348}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 907, \"height\": 1285}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 907, \"height\": 1285}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 907, \"height\": 1285}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 632, \"height\": 632}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 632, \"height\": 632}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 632, \"height\": 632}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-abu-lehyeh-geoflow-real-time-fine-grained-cross-view-geolocalization-via-iterative-flow-prediction-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 632, \"height\": 632}]"
motivation: GPS拒止区域需要快速精准定位，但细粒度跨视角地理定位中高精度模型难以实时运行。
method: 学习直接的概率映射预测修正位置假设的位移距离与方向，并设计迭代式推断算法逐步精化定位。
result: 实验表明该方法在保持实时速度的同时取得高精度，打破精度与速度的权衡。
conclusion: 为拒止环境下的跨视角地理定位提供了轻量实时的解决方案。
---

## Abstract
Accurate and fast localization is vital for safe autonomous navigation in GPS-denied areas. Fine-Grained Cross-View Geolocalization (FG-CVG) aims to estimate the precise 2-Degree-of-Freedom (2-DoF) location of a ground image relative to a satellite image. However, current methods force a difficult trade-off, with high-accuracy models being slow for real-time use. In this paper, we introduce GeoFlow, a new approach that offers a lightweight and highly efficient framework that breaks this accuracy-speed trade-off. Our technique learns a direct probabilistic mapping, predicting the displacement (in distance and direction) required to correct any given location hypothesis. This is complemented by our novel inference algorithm, Iterative Refinement Sampling (IRS). Instead of trusting a single prediction, IRS refines a population of hypotheses, allowing them to iteratively 'flow' from random starting points to a robust, converged consensus. Even its iterative nature, this approach offers flexible inference-time scaling, allowing a direct trade-off between performance and computation without any re-training. Experiments on the KITTI and VIGOR datasets show that GeoFlow achieves state-of-the-art efficiency, running at real-time speeds of 29 FPS while maintaining competitive localization accuracy. This work opens a new path for the development of practical real-time geolocalization systems.

---

## 论文详细总结（自动生成）

# 论文总结：GeoFlow——基于迭代流预测的实时细粒度跨视角地理定位

## 1. 核心问题与研究背景

- **应用背景**：自动驾驶、机器人、增强现实等智能系统需要在 GPS 拒止/信号受遮挡环境中实现安全导航，因此依赖地面图像与卫星影像的跨视角定位成为关键替代方案。
- **任务定义**：细粒度跨视角地理定位（FG-CVG）目标是估计地面相机相对于参考卫星图的精确 2-DoF 平面位置 (x, y)。论文指出，许多实际场景（车载相机）中朝向 θ 可由 IMU/罗盘获得，因此聚焦 2-DoF 问题，并强调这是拒止环境下导航的基础性挑战。
- **核心矛盾**：现有方法存在明显的"精度—速度"权衡：
  - **匹配类方法**将空间离散化为网格做分类，带来量化误差，且搜索区域扩大时误差与可扩展性问题加剧，概率不确定性也被量化伪影削弱；
  - **回归类方法**在连续空间工作，但简单直接回归精度不足；先进方法往往依赖相机内参先验、BEV 或单应性等中间步骤，计算复杂，难以实时；且多输出确定性点估计，缺乏连续空间的不确定性建模与推理时可伸缩性。
- **论文提问**：能否在连续空间求解 FG-CVG、达到高精度、同时满足实时部署速度？论文主张 GeoFlow 打破了该权衡。

## 2. 方法论

### 2.1 总体思想
- 借鉴流匹配（flow matching）的"迭代输运"直觉，但不学习连续流场，而是学习一个**回归场** v_φ(q₀, I_g, I_s)：给定任意初始位置假设 q₀，直接预测到真值的**概率化位移**（极坐标下的距离 r 与方向 θ）。
- 推理时通过多假设、多轮迭代使候选位姿"流动"并收敛到稳健共识，模拟人类"先粗后细"的定位过程。

### 2.2 跨视角特征提取与匹配
- 地面与卫星各用一个轻量 **EfficientNet-B0** 主干（ψ_g、ψ_s），刻意选择轻量设计以突出方法本身有效性。
- 特征经 1×1 卷积投影到统一维度 d，加固定 2D 正弦位置编码注入空间信息。
- 展平为 token 序列后做**交叉注意力**：地面 token 作 Query，卫星 token 作 Key/Value，经缩放点积 + Softmax 加权求和，得到融合后的地面表示；再用自适应平均池化聚合成单一视觉上下文向量 f_vis ∈ R^d。

### 2.3 概率位移回归
- 随机采样初始位姿 q₀=(x₀,y₀)，经坐标投影层得到高维嵌入 s，与 f_vis 拼接为联合表示 z = [f_vis ⊕ s]，送入 MLP。
- MLP 分两个预测头：
  - **距离头**：预测高斯分布 N(μ_r, σ_r²) 的均值与方差；
  - **方向头**：预测 von Mises–Fisher（vMF）分布（单位圆 S¹ 上的分布）的均值方向 μ_θ 与集中度 κ，归一化常数 C₂(κ) = (2πI₀(κ))⁻¹。
- 单步精化公式：q̂₁ = q₀ + μ_r · μ_θ / ‖μ_θ‖₂。

### 2.4 训练目标
- 对每个样本随机采样 q₀，计算真值位移 u_gt = q_gt − q₀，分解为 r_gt 与 θ_gt。
- **距离损失**：高斯 NLL，L_r = ½[(r_gt − μ_r)²/σ_r² + log σ_r²]，逆方差加权惩罚 + 方差正则项。
- **方向损失**：Angular vMF（AngMF）损失，L_θ = −log(κ/2+1) + κ·arccos(μ_θᵀ·θ_gt) + log(1+exp(−κπ))，直接最小化角度误差并正则化集中度。
- 总损失 L = L_r + L_θ，使网络同时学到位移与置信度。

### 2.5 迭代精化采样（IRS）推理算法
- 初始化 N 个从宽先验（如卫星图均匀采样）得到的候选位姿 Q₀。
- 共 R 轮：每轮把上一轮所有候选位姿分别送入回归网络预测位移并做单步更新（式 12），N 个候选**并行**精化。
- 最终位置取全部收敛候选的**均值**作为稳健估计。
- **效率关键**：EfficientNet 主干与交叉注意力只运行一次得到 f_vis，迭代仅重复极轻量的坐标投影层与回归 MLP。
- **推理时可伸缩性**：可在不重训练的前提下调节 N 与 R，直接权衡精度与算力；多假设共识也提供了一种自然的定位置信度度量。

## 3. 实验设计

- **数据集 / 场景**：
  - **VIGOR**：105,214 张地面全景图 + 90,618 张航拍图，覆盖美国 4 个城市，每张航拍图约 70 m × 70 m；采用 [9] 修正后的 2-DoF 位姿标签；评测 same-Area 与 cross-Area。
  - **KITTI**：前视有限视场地面图 + [17] 增强的航拍图，每块约 100 m × 100 m；按标准划分评测 same-area（Test1）与 cross-area（Test2）；沿用先前工作假设地面图位于航拍图中央 40 m × 40 m 区域。
- **评价指标**：平均/中位平移误差（米）；KITTI 额外报告纵向/横向 recall@1m 与 @5m；所有方法对比推理速度 FPS。
- **对比方法**：GGCVT、CCVPE、HC-Net、DenseFlow、FG²。
- **基准结果**：
  - KITTI：同区域 mean 0.98 m、median 0.68 m，FPS 29.49；跨区域 mean 8.42 m、median 5.60 m。
  - VIGOR：同区域 mean 3.51 m、median 2.53 m；跨区域 mean 4.62 m、median 2.78 m；FPS 29.49。
- **效率对比（表 5，KITTI）**：GeoFlow 7.38 M 参数、686 MiB 显存、29.49 FPS、8.42 m；CCVPE 57.40 M / 4730 MiB / 24 FPS / 9.16 m；HC-Net 11.21 M / 1900 MiB / 25 FPS / 8.47 m。论文称参数比 CCVPE 少 7.8×、内存少 6.9×。
- **推理时缩放实验**：固定 N=10 变化 R∈{1,3,5,10}（表 3）；固定 R=5 变化 N∈{1,5,10,20}（表 4），均在 KITTI cross-area。
- **消融实验（表 6）**：单次预测 (N=1,R=1) 12.47 m vs 完整 IRS 8.42 m；中位误差 11.79 → 5.60。
- **定性结果**：图 3 展示 5 个随机初始假设在 R=10 下的收敛轨迹；图 4 展示 N=10 假设在 R=1→4 中逐渐收缩成紧密簇的过程，用以说明置信度形成。

## 4. 资源与算力

- 正文仅说明**所有效率基准在单块 NVIDIA V100 GPU 上运行**，用于 FPS/内存/参数量对比。
- **未明确给出**：GPU 数量、训练总时长、批大小、优化器与学习率、epoch 数等训练配置；文中说明"实现细节请见补充材料"。
- 因此本文正文层面的算力可复现性信息是不完整的，读者需查阅补充材料才能获得训练成本细节。

## 5. 实验数量与充分性评估

- **实验组数概览**：2 个数据集 × 2 个划分（same/cross-area）的主对比（表 1、表 2）；1 组参数/内存/FPS 效率对比（表 5）；2 组推理时缩放曲线（表 3、表 4，共 8 个配置）；1 组 IRS 消融（表 6）；2 组定性可视化（图 3、图 4）。正文共约 6 个量化表格。
- **充分之处**：
  - 覆盖两个主流数据集与同域/跨域两种难度设置，跨域设置对泛化性有一定说服力；
  - 效率对比与精度同表呈现，直接支撑"速度—精度"主张；
  - 推理时缩放与 IRS 消融直接验证了方法的核心创新点，且消融结果（mean −32.5%、median −52.5%）与主结论一致。
- **不够充分之处**：
  - 消融维度较窄：未在正文中给出主干网络选择、位置编码、注意力结构、距离/方向分布族选择、损失权重等组件级消融；
  - 未报告多次运行的均值±方差或置信区间，无法判断差异是否具统计显著性（例如 KITTI 跨域 8.42 vs HC-Net 8.47 的微小差距）；
  - 论文声称 IRS 提供"自然置信度"，但正文没有对不确定性/校准质量做定量评测（如 NLL、ECE、置信度—误差相关性曲线）；
  - 未报告失败案例或退化场景分析；
  - 效率对比仅覆盖 3 个方法（表 5），未包含 FG² 等更重模型的显存/参数对比。
- **公平性**：FPS 均在 V100 上统一测量，且精度对比沿用各数据集标准协议与相同假设（KITTI 中央 40 m 区域），整体比较口径较为公平；但不同方法的输入分辨率、主干规模差异较大，论文未做等容量对照（例如以更强主干替换 EfficientNet-B0），因此"精度略低是轻量设计的必然代价"这一解释尚缺乏直接证据。

## 6. 主要结论与发现

- GeoFlow 在**实时速度**（29.49 FPS）下达到与 SOTA 可比的精度，是所对比方法中最快的，比 HC-Net 快约 1.2×（KITTI）/1.5×（VIGOR），比 FG² 等重模型快 5–14×。
- 在 KITTI 同区域设置中 mean 误差 0.98 m，横向 recall@5m 达 99.68%，与顶级方法基本持平；跨区域设置 mean 8.42 m，与最快的 HC-Net（8.47 m）相当，比 CCVPE 降低约 8.1%。
- 在 VIGOR 上同区域 mean 误差比 CCVPE 降低 2.5%，跨区域降低 7.0%，同时优于 GGCVT 与 DenseFlow。
- 模型规模与内存占用显著低于同类：7.38 M 参数、686 MiB，分别比 HC-Net 小 1.5×/内存少 2.7×，比 CCVPE 小 7.8×/内存少 6.9×。
- **IRS 是关键组件**：从单次预测到完整 IRS，mean 误差降 32.5%，median 误差降 52.5%，说明多假设共识而非单点回归才是稳健定位的主要来源。
- **推理时可缩放性成立**：R 从 1 增至 3 即带来 20.8% 的 mean 误差下降，继续增至 10 收益递减；N 从 1 增至 20 呈稳定但幅度较小的改善（8.58 → 8.41 m）；所有配置下速度均保持在 26 FPS 以上。默认取 N=10、R=5。
- 定性结果显示：不同随机初始假设被回归场一致地引导至真值附近并形成紧密簇，验证了"流式收敛"的行为假设。

## 7. 优点与亮点

- **问题切入务实**：明确以 2-DoF（假设朝向已知）为落地形态，直接面向拒止环境导航的实际需求，避免 3-DoF/6-DoF 带来的额外复杂度。
- **连续空间 + 无量化误差**：绕开匹配类方法的网格离散化限制，且不需要相机内参、BEV 或单应性估计等中间几何步骤，推理管线简洁。
- **概率化位移建模**：距离用高斯、方向用 vMF 并配 NLL 损失，在连续空间中同时给出位移与不确定性，弥补了多数回归方法仅输出确定性点估计的缺陷。
- **解耦式高效迭代**：将昂贵的视觉特征提取与交叉注意力只执行一次，迭代仅重复轻量 MLP，使"迭代方法通常昂贵"的直觉被有效规避，是实现实时速度的关键工程洞见。
- **无重训练的推理时可伸缩性**：N、R 可调即形成精度—速度旋钮，这对不同算力平台的实际部署很有价值，也是该任务上首次被报告的推理时缩放现象。
- **多假设共识带来的鲁棒性**：取群体均值自然抑制单点歧义，同时群体收敛程度可作为置信度信号。
- **效率指标全面**：同时报告参数量、显存、FPS 与精度，效率主张有完整数据支撑，且模型轻量到具备嵌入式部署潜力。

## 8. 不足与局限

- **精度并非全面领先**：在 VIGOR 上明显落后 FG²（同区域 3.51 vs 2.18 m，跨区域 4.62 vs 2.74 m）；KITTI 跨区域 median 误差 5.60 m 明显差于 HC-Net（4.57 m）与 FG²（4.03 m），且横向/纵向 recall@1m 在跨域设置下偏低（36.36%/14.76%）。论文对"精度略低是轻量设计的预期结果"的解释缺少等容量对照实验支撑。
- **任务范围受限**：仅处理 2-DoF 且依赖朝向已知（来自 IMU/罗盘）的假设；3-DoF 扩展被放到补充材料，正文未验证其性能与代价。真实全景/大视场与剧烈朝向误差场景下的鲁棒性未讨论。
- **对搜索区域先验的依赖**：KITTI 沿用"目标位于航拍图中央 40 m × 40 m"的强假设，且 IRS 从整幅卫星图均匀采样初始假设；当目标偏离中心或搜索范围显著扩大时，回归场与均匀采样的有效性、收敛轮数需求是否仍成立，缺乏分析。
- **置信度主张缺定量验证**：论文多次强调 IRS 提供定位置信度，但正文没有校准性指标（如置信度—真实误差相关性、NLL/ECE），该优势目前主要是定性陈述。
- **均值聚合的潜在风险**：最终位置取全部候选的算术均值，若回归场存在多模态吸引子或部分候选陷入局部最优，均值可能落在错误位置；论文未分析候选分布的多峰性与异常点剔除机制。
- **训练与算力信息不完整**：正文仅给出 V100 用于推理基准，训练硬件数量、时长、超参数均缺失（推给补充材料），削弱了可复现性与训练成本评估。
- **实验覆盖与统计严谨性不足**：消融维度窄（缺少主干、分布族、损失项、位置编码等组件级消融）；无多次运行方差或误差棒；未报告失败案例；数据集仅两个（美国城市 + 德国道路），跨地域/跨传感器泛化性证据有限。
- **部署侧证据欠缺**：FPS 在 V100 上测得，未在 Jetson 等边缘设备上验证实际嵌入式实时性，而"面向自动驾驶部署"是论文的核心动机之一。

（完）
