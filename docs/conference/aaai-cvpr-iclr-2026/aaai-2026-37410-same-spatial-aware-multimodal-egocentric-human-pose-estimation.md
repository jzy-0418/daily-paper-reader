---
title: "SAME: Spatial-Aware Multimodal Egocentric Human Pose Estimation"
title_zh: SAME：空间感知的多模态第一视角人体姿态估计
authors: "Yurong Fu, Peng Dai, Yu Zhang, Feng Yiqiang, Yang Zhang, Haoqian Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37410/41372"
tags: ["query:multisensor"]
score: 5.0
evidence: 相机与稀疏IMU多模态融合并进行坐标对齐
tldr: 针对仅依赖视觉或稀疏IMU的第一视角人体姿态估计在遮挡和病态情形下性能受限的问题，本文提出空间感知多模态融合框架SAME，采用基于双坐标系的两阶段网络，将IMU信号变换到局部坐标系并与立体图像迭代融合以估计三维姿态。实验表明该框架能结合相机与惯性互补信息，提升姿态估计的准确性与鲁棒性。其双坐标系融合思路对相机-IMU异构融合有借鉴意义，但目标任务是人体姿态估计而非多传感器定位与建图。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 仅用视觉或稀疏惯性数据的第一视角人体姿态估计易受遮挡和病态问题影响。
method: 提出SAME空间感知多模态融合框架，采用双坐标系两阶段网络，将稀疏IMU信号变换到局部坐标系并与立体图像迭代融合。
result: 在融合立体图像与稀疏IMU后，提升了第一视角人体姿态估计的准确性和鲁棒性。
conclusion: 展示了相机-IMU异构融合与坐标一致性处理的有效性，但任务为人体姿态估计而非定位建图。
---

## Abstract
Egocentric human pose estimation (HPE) plays a crucial role in immersive applications such as virtual and augmented reality. However, existing methods relying on either visual or sparse inertial data alone often suffer from occlusion or ill-posed problems. In this work, we propose SAME, a novel spatial-aware multimodal fusion framework combining the complementary signals from the stereo images and sparse IMUs for accurate and robust egocentric HPE. It adopts a two-stage network based on a dual coordinate frame to mitigate the coordinate inconsistencies among the stereo cameras and the IMUs. In the first stage, the IMU signals are transformed into the local frame and iteratively fused with the stereo images for estimating 3D poses in the local frame. In the second stage, the local poses are transformed into the global frame with the 6DOF head poses provided by the head-mounted display's (HMD) SLAM algorithm and then temporally aggregated via a temporal Transformer network. Meanwhile, to achieve geometric and semantic alignment among multi-modal features, we present a depth-guided spatial-aware deformable stereo attention network and a modality-aware Transformer decoder for cross-view and cross-modal feature fusion. Extensive experiments demonstrate that our approach achieves state-of-the-art performance on the public EMHI multi-modal egocentric pose estimation benchmark.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：第一视角人体姿态估计（Egocentric HPE）是 VR/AR 沉浸式应用的关键技术，通常依赖头戴式相机、稀疏 IMU 等可穿戴传感器。
- **核心问题**：单一模态存在固有缺陷：
  - 视觉方法易受严重自遮挡、下半身出视野、视角频繁变化影响；
  - 稀疏 IMU 方法虽避免遮挡，但存在时间漂移和病态问题；
  - 现有多模态方法多采用晚期融合，或简单拼接 IMU 与视觉特征，未充分利用模态互补性，也未解决相机与 IMU 之间的坐标不一致。
- **整体含义**：论文提出 **SAME**，一个空间感知的多模态融合框架，结合立体图像与稀疏 IMU 信号，通过双坐标系两阶段网络实现准确、鲁棒的第一视角 3D 人体姿态估计。

## 2. 方法论

### 2.1 核心思想

- 采用**双坐标系两阶段网络**：
  1. **局部坐标系阶段**：将 IMU 信号变换到左相机坐标系（局部帧），与立体图像迭代融合，估计局部帧 3D 姿态；
  2. **全局坐标系阶段**：利用 HMD SLAM 提供的 6DOF 头姿将局部姿态变换到全局帧，再用时间 Transformer 进行时序聚合与细化。
- 采用**中期融合**而非晚期融合：在特征提取后迭代融合视觉与 IMU 特征，使整个网络可端到端训练。
- 通过**深度引导的空间感知可变形立体注意力**和**模态感知 Transformer 解码器**，实现多视角、多模态特征的几何与语义对齐。

### 2.2 关键技术与流程

- **多模态特征提取**：
  - IMU 分支：类似 HMD-Poser 的网络，先将原始 IMU 数据转换到局部帧，输出初始 3D 关节位置 \(J_{imu}\) 和 IMU 特征 \(F_{imu}\)；
  - 视觉分支：预训练 ResNet 提取左右立体图像特征，并估计 2D 关节位置，作为后续注意力参考锚点。
- **局部帧迭代姿态估计**：
  - 初始 3D 姿态取 \(J_L^0=J_{imu}\)，通过多视角融合模块与多模态融合模块交替迭代 \(N\) 次，粗到细地细化姿态。
- **空间感知多视角融合（SA-MVF）**：
  - 提出深度引导的 3D 位置编码网络：对每个采样 2D 点，沿相机反投影射线，在关节深度附近 \([d(J_L)-\delta, d(J_L)+\delta]\) 的小壳层范围内均匀采样若干 3D 点，再经 MLP 映射为 3D 位置编码；
  - 通过反投影函数保证不同相机采样点统一到局部坐标系，实现跨视角几何对齐；
  - 使用可变形注意力在 2D 参考点附近采样图像特征，并融合 3D 位置编码；
  - 对低置信度 2D 关节进行掩码，随后用自注意力建模关节间运动学关系。
- **模态感知多模态融合（MA-MMF）**：
  - 采用堆叠的 Transformer 层；
  - 对 IMU 与视觉特征使用**不同的 Key/Value 投影矩阵**，以保留各模态独特特征、避免粒度不匹配；
  - 使用**共享 Query 投影矩阵**实现模态协作；
  - 输出融合特征用于下一轮迭代，并通过轻量 MLP 回归局部帧关节位置。
- **全局帧姿态细化**：
  - 利用 HMD SLAM 的 6DOF 头姿将局部姿态变换到全局帧；
  - 使用时间 Transformer 网络（TTN）在时间窗口 \(T=32\) 上聚合信息，包含 3 层 Transformer、8 个注意力头、前馈维度 256；
  - 最终由 MLP 输出全局帧关节位置。
- **损失函数**：
  - 总损失为局部帧 3D 关节损失、全局帧 3D 关节损失与地面穿透损失之和；
  - 地面穿透损失惩罚低于地面平面的关节，以提升物理合理性。

## 3. 实验设计

- **数据集与 benchmark**：
  - 使用公开 **EMHI** 多模态第一视角人体姿态估计基准；
  - 数据集包含 885 个序列、58 名受试者、39 类动作，约 307 万帧；
  - 按官方划分：70% 训练，Protocol1 占 16%，Protocol2 占 14%；
  - Protocol1 与训练集动作相同，评估跨受试者泛化；Protocol2 包含训练集中未出现的动作，评估分布外动作泛化。
- **评价指标**：
  - 精度指标：PA-MPJPE、MPJPE、上肢 MPJPE（U-PE）、下肢 MPJPE（L-PE）、脚部 MPJPE（FootPE）、手部 MPJPE（HandPE）；
  - 物理合理性指标：Ground 指标；
  - 所有指标单位为毫米。
- **对比方法**：
  - 单模态基线：HMD-Poser（IMU）、UnrealEgo（立体视觉）、EgoPoseFormer（立体视觉）；
  - 多模态基线：FRAME（立体图像 + 头部 6D 姿态）、MEPoser（与本方法相同的 IMU + 立体图像输入）；
  - HMD-Poser、UnrealEgo、MEPoser 的部分结果直接采用 MEPoser 论文提供的评估结果；EgoPoseFormer 与 FRAME 在 EMHI 上按原论文设置重训。
- **实验类型**：
  - 主对比实验：Protocol1 与 Protocol2 上 7 项指标；
  - 关键组件消融：SA-MVF、MA-MMF、TTN；
  - 输入模态消融：仅 IMU、仅立体图像、IMU + 左相机、IMU + 立体图像；
  - 地面穿透损失消融；
  - 逐关节误差分析；
  - 定性可视化对比，将预测与真值重投影到外部参考视角；
  - 补充材料还包含模型规模、超参数和计算效率等实验。

## 4. 资源与算力

- 论文明确说明：
  - 使用 **8 张 NVIDIA A100 GPU** 训练；
  - 完整模型训练约 **20 小时**；
  - batch size 为 4，AdamW 优化器，初始学习率 \(1\times10^{-3}\)，权重衰减 \(3\times10^{-5}\)，训练 20 个 epoch；
  - 先分别训练视觉与 IMU 两个专用 backbone；受 GPU 资源限制，训练完整模型时冻结这两个预训练 backbone。
- 论文承认端到端微调整个模型可能进一步提升性能，但未在实验中实现。
- 主文未报告推理时延、显存占用等部署效率数据，仅称补充材料包含计算效率结果。

## 5. 实验数量与充分性

- **实验数量**：
  - 主对比表 1 组，覆盖两个协议、5 个对比方法、7 项指标；
  - 关键组件消融表 1 组，含 5 种配置；
  - 输入模态消融表 1 组，含 4 种配置；
  - 地面穿透损失消融表 1 组，含 2 种配置；
  - 逐关节误差分析图 1 组；
  - 定性对比图 1 组；
  - 补充材料另有模型规模、超参数、计算效率等实验。
- **充分性判断**：
  - 主文实验覆盖了主要模块、输入模态和损失项，指标较全面，包含精度与物理合理性，消融逻辑清晰；
  - 主对比同时在 Protocol1 和 Protocol2 上报告，能考察跨受试者与未见动作泛化；
  - 但实验仅基于 **EMHI 单一数据集**，缺少跨数据集、跨设备、真实野外场景验证；
  - 消融实验主要在 Protocol2 上进行，未在两个协议上同时报告消融结果；
  - 部分基线结果直接引用已有论文，EgoPoseFormer 与 FRAME 为作者重训，存在复现差异和公平性讨论空间；
  - 未报告多次运行的均值/方差或统计显著性检验。
- **总体评价**：实验设计较完整，主结论有支撑，但外部有效性和统计稳健性仍有限。

## 6. 主要结论与发现

- SAME 在 EMHI 的 Protocol1 和 Protocol2 上均取得最优结果：
  - Protocol1：PA-MPJPE 20.7、MPJPE 33.4、U-PE 22.8、L-PE 48.8、FootPE 57.5、HandPE 23.5、Ground 2.0；
  - Protocol2：PA-MPJPE 21.6、MPJPE 38.0、U-PE 25.5、L-PE 56.1、FootPE 66.9、HandPE 25.4、Ground 4.7。
- 相比 MEPoser，Protocol1 MPJPE 从 36.9 降至 33.4，HandPE 从 45.0 降至 23.5；Protocol2 MPJPE 从 47.6 降至 38.0，HandPE 从 53.8 降至 25.4，手部误差改善超过 45%。
- 逐关节分析显示，性能提升主要集中在肘、手、膝、踝、脚等肢体关节，说明稀疏 IMU 与立体视觉融合对肢体遮挡区域特别有效。
- 消融表明：
  - 去除深度引导 3D 位置编码的 SA-MVF 会显著降低精度；
  - 用普通 Transformer 解码器替代 MA-MMF 或去除 TTN 均导致 MPJPE/PA-MPJPE 变差；
  - TTN 对降低 Ground 指标贡献显著；
  - 地面穿透损失同时改善精度与物理合理性；
  - IMU 与立体图像均重要，二者结合最优。
- 结论：双坐标系、中期多模态融合、空间感知多视角融合与全局时序细化共同带来更准确、更鲁棒的第一视角人体姿态估计。

## 7. 优点

- **双坐标系设计合理**：将局部帧姿态估计与全局帧时序细化分离，缓解立体相机与 IMU 的坐标不一致，并利用全局重力/地面参考提升物理合理性。
- **中期融合而非晚期融合**：视觉与 IMU 特征在特征层面迭代交互，避免简单拼接或独立模型后融合的次优性。
- **深度引导 3D 位置编码有针对性**：不同于大范围多视角 3D 检测中的共享视锥，该方法聚焦关节深度附近的小壳层范围，更适配第一视角人体姿态估计。
- **模态感知融合设计**：独立 K/V 投影保留模态特性，共享 Query 促进协作，针对视觉与 IMU 的粒度差异有明确考虑。
- **物理合理性约束**：全局帧 TTN 与地面穿透损失有助于减少滑步、穿地等伪影。
- **实验指标全面**：同时报告整体、上下肢、脚、手和 Ground 指标，并进行逐关节分析，能定位性能提升来源。
- **消融较系统**：分别验证关键模块、输入模态和损失项的作用。

## 8. 不足与局限

- **数据依赖强**：作者自述方法高度依赖大规模高质量标注数据，真实野外高质量 GT 难以采集；未来需研究半监督/无监督方法。
- **数据集覆盖有限**：仅在 EMHI 单一基准上验证，缺少跨数据集、跨设备、跨动作域的泛化实验；EMHI 虽来自真实 VR 产品套件，但受试者、动作和采集环境仍有限。
- **未完全端到端训练**：虽然框架理论上可端到端训练，但实现中因 GPU 资源限制冻结了两个预训练 backbone，可能限制性能上限。
- **推理效率未在主文充分展示**：主文未给出时延、参数量、显存等部署指标，实际 VR/AR 实时应用可行性需参考补充材料。
- **硬件与系统依赖**：方法依赖立体相机、多个稀疏 IMU、HMD SLAM 头姿和地面高度信息；SLAM 误差、IMU 佩戴位置变化、地面假设失效均可能影响性能。
- **对比公平性需谨慎**：部分基线结果直接引用 MEPoser 论文，EgoPoseFormer 和 FRAME 为作者重训；不同实现、训练资源和数据划分细节可能影响比较。
- **统计稳健性不足**：未报告多次运行方差或显著性检验，消融主要在 Protocol2 上进行。
- **Protocol2 仍有较大误差**：未见动作下 MPJPE 为 38.0 mm，说明分布外动作和极端姿态仍是挑战。
- **应用限制**：尚未讨论隐私、佩戴舒适性、长期漂移、跨用户校准和消费级设备上的实时性等问题。

（完）
