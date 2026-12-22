---
title: "Ultra Diffusion Poser: Diffusion-Based Human Motion Tracking from Sparse Inertial Sensors and Ranging-based Between-sensor Distances"
title_zh: Ultra Diffusion Poser：基于稀疏惯性传感器与测距传感器间距离的扩散式人体运动追踪
authors: "Hollidt, Dominik, Bendinelli, Tommaso, Holz, Christian"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Hollidt_Ultra_Diffusion_Poser_Diffusion-Based_Human_Motion_Tracking_from_Sparse_Inertial_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 5.0
evidence: 融合IMU与UWB测距等异构传感器以抑制惯性漂移
tldr: 稀疏惯性传感器的人体运动捕捉存在惯性漂移问题，已有方法仅把UWB传感器间距离当作额外输入特征，忽略了其对传感器位置施加的几何约束。本文提出Ultra Diffusion Poser扩散模型，在估计人体姿态的同时显式建模由UWB测距重建的三维传感器布局几何约束。实验表明该几何约束能提供更具信息量的输入并提升姿态重建精度。该工作为可穿戴异构传感融合与惯性漂移抑制提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1010, \"height\": 1233}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 545, \"height\": 1290}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 535, \"height\": 598}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 615, \"height\": 1166}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1280, \"height\": 960}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 542, \"height\": 821}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 338, \"height\": 477}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 446, \"height\": 653}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hollidt-ultra-diffusion-poser-diffusion-based-human-motion-tracking-from-sparse-inertial-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 1400, \"height\": 2066}]"
motivation: 稀疏惯性动捕受惯性漂移困扰，现有UWB距离仅作输入特征而忽略其几何约束。
method: 提出扩散模型Ultra Diffusion Poser，显式建模UWB测距重建的三维传感器布局几何约束用于姿态重建。
result: 实验表明引入传感器布局几何约束后姿态重建精度提升，优于仅将UWB距离作为输入特征的方案。
conclusion: 该工作说明异构惯性-UWB融合中显式利用几何约束可有效抑制漂移并提升动捕性能。
---

## Abstract
Methods using inertial measurement units (IMUs) provide a wearable alternative to camera-based motion capture. To mitigate drift from inertial signals, recent sparse inertial pose estimators integrate inter-sensor distances measured by ultra-wideband (UWB) ranging. So far, UWB distances have only been used as an additional input feature, ignoring the physical constraints they impose on sensor positions. However, these distances can also be used to reconstruct the underlying 3D sensor layout, which in turn provides more informative input for pose reconstruction. We propose Ultra Diffusion Poser, a diffusion model that explicitly models these geometric constraints. It includes a Spatial Layout Module that analytically reconstructs the 3D sensor positions from UWB measurements. These sensor positions are used alongside IMU signals and UWB distances as a conditioning signal during diffusion. Still, network predictions can violate inter-sensor distance measurements. To address this, we introduce UWB-Diffusion Guidance, which encourages alignment between predicted poses and measured distances during diffusion sampling. Together, these contributions enable our model to achieve state-of-the-art performance, reducing joint position error by up to 22% over prior work. Code can be found here https://github.com/eth-siplab/UltraDiffusionPoser.

---

## 论文详细总结（自动生成）

# Ultra Diffusion Poser (UDP) 论文结构化总结

## 1. 核心问题与研究动机

- **背景**：相机式动作捕捉受限于固定感知区域、遮挡、光照/背景、隐私与算力开销；体表可穿戴 IMU 是轻量替代方案，但商用高精度系统需 17–19 个传感器，当前研究目标是仅用 **6 个稀疏 IMU** 达到可比性能。
- **核心痛点（惯性漂移）**：IMU 的加速度与角速度存在噪声，且缺少跨帧、跨身体段的绝对观测，积分必然导致姿态漂移，纯 IMU 方法难以根治。
- **已有缓解手段的不足**：近期工作（UIP、UMotion、GIP）引入 **UWB 测距得到的传感器间两两距离** 作为不漂移的“体上约束”，但**仅将其当作额外输入特征**：
  1. 忽略了距离对传感器空间位置施加的**几何约束**，未能恢复完整三维传感器布局这一信息量更大的输入；
  2. 推理阶段不施加该约束，可能出现**与测量距离直接冲突**的姿态（如 UWB 报 90 cm 却预测手腕相距 70 cm）。
- **整体含义**：本文主张把 UWB 距离从“辅助特征”升级为“显式几何约束”，通过闭式三维布局重建 + 采样期引导，在扩散式姿态估计框架内同时提升精度与物理合理性。

## 2. 方法论

### 2.1 问题设定与运动表示
- 输入：6 个传感器的全局朝向 `R ∈ R^{k×3×3}`、全局加速度 `A ∈ R^{k×3}`、两两距离矩阵 `D ∈ R^{k×k}`，以及 SMPL 体型参数 `β`；输出 SMPL 的局部关节旋转 `Θ`（24×3）与全局平移 `T`。
- 运动表示为 `M ∈ R^{N×147} = [Θ_6D, T]`（关节旋转用 6D 连续表示）；每条序列做规范化，使根关节固定从 `(0, root height, 0)` 起步，以抑制长序列中的表示漂移。
- 扩散条件张量 `C ∈ R^{N×154} = [P_SPL, P̄_SPL, R, A, D, β]`，即包含重建出的两组三维传感器布局、朝向、加速度、距离与体型。

### 2.2 Spatial Layout Module (SPL)：闭式三维布局重建
- 对每帧距离矩阵施加**度量多维尺度变换 (metric MDS)**，求使传感器点对距离最匹配测量值的三维坐标，采用**闭式解**：中心化矩阵 → 由平方距离构造 Gram 矩阵 → 奇异值分解 → 取前三个特征向量/特征值开方得到 `X_MDS ∈ R^{k×3}`。
- **歧义处理**：MDS 解仅确定到平移、旋转与反射。做法是先归一化到规范坐标系（骨盆置原点、躯干沿 y 轴直立、朝前由左腕确定），再用阈值判据（相邻帧布局差异超过 `c` 时翻转）消除逐帧反射、保证时序一致；同时保留原布局与其镜像 `X̄` 作为两个候选。
- **可学习定向**：3 层 LSTM 的 **Rotation Estimator** 输入 `(X, X̄, R, A, D)`，输出旋转 `R_MDS` 与逐传感器残差 `P_res`，最终 `P_SPL = R_MDS·X + P_res`、`P̄_SPL = R_MDS·X̄ + P_res`，表示头、骨盆、双腕、双膝六个位置；该模块与扩散模型**端到端联合训练**。

### 2.3 自回归扩散 inpainting
- 采用 DDPM 形式，去噪器预测干净运动：`M̂_0 = D_θ(M_t, M_hist, C, t)`。
- **inpainting 式时序一致性**：把上一步预测的历史帧 `M_hist`（长度 `N_H`）与噪声运动、条件信号投影到共享嵌入空间，条件与噪声运动相加后接在历史之后，加入可学习 history token，时间步经 MLP 编码后前置，得到长度 `1 + N_H + N` 的序列，用 **LSTM** 去噪。
- **训练损失**：标准扩散损失 + 平移 L2 损失 + SMPL 6D 角度损失 + 速度损失（鼓励更活跃的平移）。与 DiffusionPoser 不同，**不使用前向运动学损失**，显著加快训练。
- **推理**：自回归逐段填充，可生成任意长度序列，并对输出施加 σ=2 的高斯平滑。

### 2.4 UWB-Diffusion Guidance（采样期几何引导）
- 借鉴 **classifier guidance**：在反向采样的每一步，用 **in-the-loop 前向运动学 (FK)** 将当前预测姿态 `M̂_0` 映射为传感器位置并算出预测距离 `d̂_ij`，与实测 `d_ij` 比较得到引导损失 `ε_uwb = Σ_{i<j} ‖d̂_ij − d_ij‖²`。
- 将采样高斯均值沿该损失梯度方向偏移（`μ̃_t = μ_t − λ Σ_t ∇ε_uwb`）；因 UWB 距离是体内约束，**对根平移的梯度置零**。
- 与“逐帧姿态后优化”相比，引导发生在扩散采样内部，可避免不可行关节角、非自然姿态与抖动，保持运动平滑。

## 3. 实验设计

- **训练数据**：沿用前人评测协议，在 **AMASS** 的同一划分上训练。
- **评测数据集（5 个）**：
  - 合成/动捕类：**DanceDB**（AMASS 中留出）、**TotalCapture (Real)**、**DIP-IMU** 测试集（用 DIP-IMU 训练划分）；
  - 真实采集（原始 IMU + UWB 记录）：**UIP-DB**、**GIP-DB**，两者均报告**零样本**与**微调后**结果。
- **评价指标**：SIP（肩/髋全局角度误差，°）、GAE（全关节平均全局角度误差，°）、JPE（根对齐关节位置误差，cm）、Jitter（全局关节位置三阶导/jerk 均值，m/s³）。
- **对比基线**：
  - IMU+UWB：UIP、UMotion、GIP；
  - 纯 IMU：TIP、PIP、PNP、GlobalPose、DynaIP，以及 TotalCapture 上的 DiffusionPoser。
  - 公平性措施：优先引用原论文数值，同时尽可能在**本文统一评测管线内复现**，并以 `*`（原文未给出）和 `†`（原文使用不同评测框架）显式标注。
- **附加实验**：UWB 噪声敏感性实验（将真实 UWB 距离与真值距离按 100%/75%/50%/25%/0% 线性插值，比较 UDP 与 UIP 的 GAE、JPE 改进量）；TotalCapture 上的消融实验；以及定性对比（Fig. 3，误差以红色亮度标示）。

## 4. 资源与算力

- **正文未明确报告** GPU 型号、GPU 数量、训练时长或参数量等算力信息；相关内容可能仅存在于补充材料（正文提及补充材料 Sec. A.1 有训练与评测协议细节），但提取文本中未包含。
- 可间接推断的效率信息：作者强调相比 DiffusionPoser **省去了前向运动学训练损失**，从而“显著加快训练”；去噪器与旋转估计器均为 **LSTM**（非 Transformer），架构相对轻量。但论文未给出具体的训练/推理时间或实时性指标。

## 5. 实验数量与充分性

- **规模概览**：5 个评测数据集（含 2 个真实世界数据集）上的主结果对比；2 个真实数据集各含零样本 + 微调两种设定；1 组 UWB 噪声梯度敏感性实验（5 个噪声档位）；1 组消融实验（6 种配置：完整模型、去掉 SPL+引导、去掉 SPL、去掉引导、去掉旋转估计器、旋转估计器去掉残差项）；以及多组定性结果（正文 Fig. 3 + 补充材料）。
- **充分性评价**：
  - 优点：覆盖合成→真实、零样本→微调、精度→平滑度（Jitter）→噪声鲁棒性，对比基线涵盖 8 个以上方法，且对复现数值做了 `*`/`†` 标注，评测协议与前人一致，整体较为客观。
  - 局限：消融实验**仅在 TotalCapture 单一数据集**上进行，未在其他数据集或真实数据上验证各模块贡献；噪声敏感性实验仅在 UIP-DB 上、且仅与 UIP 对比；未提供推理时延/实时性对比；SPL 中反射判定阈值 `c` 与引导系数 `λ` 的敏感性分析未在正文呈现。

## 6. 主要结论与发现

- **总体 SOTA**：在几乎所有评测设定下取得最低 JPE，**相对此前工作最多降低 22%**，相对纯 IMU 方法最多降低 **35%**；SIP 在 DIP-IMU、DanceDB、TotalCapture 上均最低（肢体末端估计最准，对视觉质量影响最大）；GAE 为最优或具竞争力（DIP-IMU 上略逊 DynaIP，TotalCapture 上略逊 GlobalPose）。
- **平滑性**：在所有数据集上抖动最小（如 DIP-IMU Jitter 0.125 vs UIP 0.240、PIP 0.240），且**无需物理优化器**即可实现。
- **真实数据泛化**：在传感器更新、噪声更低的 **GIP-DB** 上零样本与微调均达 SOTA（微调后 JPE 6.68 cm）；但在 IMU 漂移极大（3.21°/min）、UWB 误差达 17.5 cm 的 **UIP-DB** 上零样本仅具竞争力（JPE 11.72 vs UIP 10.65），微调后反超（9.04 cm）。
- **噪声敏感性**：随 UWB 噪声降低，UDP 相对 UIP 的优势单调扩大（100% 真实噪声下 GAE 优 1.67°、JPE 反而差 1.07 cm；0% 完美距离下 GAE 优 4.59°、JPE 优 1.40 cm），说明其性能强依赖 UWB 质量。
- **消融结论**：去掉 SPL 使 SIP 上升约 7%；去掉 UWB-Diffusion Guidance 使 SIP 升 5%、JPE 升 7%；两者同时去除使 JPE 恶化 17%，证明互补；去掉旋转估计器、去掉残差项均使误差上升，说明定向与残差精修均有效。

## 7. 优点

- **把“距离”真正用作几何约束**：用闭式 MDS 将标量距离提升为三维布局先验，思路简洁、无需迭代优化、可解释性强，且用 SVD 保证解析可解。
- **处理 MDS 歧义的工程方案完整**：规范坐标系归一化 + 帧间反射一致性阈值 + 保留镜像双候选 + 端到端可学习旋转估计与残差，形成闭环，避免仅用未定向布局带来的性能损失。
- **采样期引导而非事后优化**：将 FK 嵌入扩散采样循环，在修正与 UWB 冲突姿态的同时保持时间平滑，规避了逐帧后优化造成的抖动与不可行关节角。
- **训练效率设计**：摒弃 FK 训练损失，改用平移/角度/速度辅助损失，训练更快且不牺牲精度。
- **无需物理优化器或卡尔曼滤波调参**：相较 PIP/PNP/GlobalPose 的物理优化与 UMotion 的手工调参，UDP 为全数据驱动管线，部署更简单。
- **实验规范**：明确区分“原论文报告值 / 本文复现值 / 评测框架差异”，并给出 Jitter 与 GT 参考值，评测透明度较好。

## 8. 不足与局限

- **对 UWB 噪声高度敏感**：作者自述因对 UWB 依赖更强，在 UIP-DB 高噪声条件下零样本不如 UIP；引导系数 `λ` 需按预期噪声水平人工调整，缺乏不确定性建模（文中列为未来工作）。
- **缺少显式物理约束**：不保证零脚滑、不穿透地面、严格物理一致性；在提供地面/环境信息、需要强物理约束的任务上仍逊于物理优化器。
- **传感器配置固定**：与多数前人工作一样限定 **6 个固定位置传感器**，不支持任意/可变传感器布局，也不支持少于 6 个的情形（本文未验证）。
- **单人设定**：仅利用体上（intra-body）约束，未利用人际 UWB 距离与环境固定 UWB 锚点，无法处理多人场景或全局环境感知精修。
- **对体型参数 `β` 的依赖**：需预先给定 SMPL 体型，未讨论体型估计误差或未知体型下的表现。
- **超参与启发式设计**：反射判定的阈值 `c`、高斯平滑 `σ`、历史长度 `N_H` 等缺乏系统敏感性分析；帧间反射判定依赖前一帧，存在误差累积风险。
- **消融覆盖面有限**：仅在 TotalCapture 单一数据集做消融，未在真实世界数据集上验证各模块（尤其 SPL）的贡献。
- **算力与实时性信息缺失**：未报告 GPU 资源、训练时长、推理延迟，而“稀疏 IMU 可穿戴动捕”通常对实时性有强需求，缺少该维度对比（对比基线如 TIP/PIP 多主打实时）使应用评估不完整。
- **精度指标侧重局部**：主要贡献集中于局部姿态与体上约束，全局平移/全局轨迹精度仅通过速度损失与微调间接体现，未单独给出全局轨迹误差指标。

（完）
