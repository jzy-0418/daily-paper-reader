---
title: Dual-Agent Reinforcement Learning for Adaptive and Cost-Aware Visual-Inertial Odometry
title_zh: 面向自适应与代价感知视觉惯性里程计的双智能体强化学习
authors: "Pan, Feiyang, Zheng, Shenghe, Yin, Chunyan, Dou, Guangbin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Pan_Dual-Agent_Reinforcement_Learning_for_Adaptive_and_Cost-Aware_Visual-Inertial_Odometry_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 7.0
evidence: 相机与IMU融合的鲁棒自运动估计与自适应优化调度
tldr: 视觉惯性里程计中滤波方法高效但易漂移，优化方法精度高却依赖计算昂贵的视觉惯性光束法平差。本文将何时运行视觉前端与多大程度信任其输出建模为序列决策问题，用双智能体强化学习自适应地调度前端调用与权重，从而减少平差调用频率与强度。实验表明该方法在资源受限平台上降低计算开销的同时保持定位精度并抑制漂移，为实时鲁棒的自运动估计提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1188, \"height\": 963}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1584, \"height\": 465}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 1024, \"height\": 340}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 897, \"height\": 706}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 897, \"height\": 702}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 1256, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 952, \"height\": 810}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-pan-dual-agent-reinforcement-learning-for-adaptive-and-cost-aware-visual-inertial-odometry-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 952, \"height\": 803}]"
motivation: VIO中滤波方法易漂移，优化方法依赖计算昂贵的视觉惯性光束法平差，难以在受限平台运行。
method: 把何时运行视觉前端与信任其输出的程度建模为序列决策，用双智能体强化学习自适应调度。
result: 实验表明该方法减少光束法平差调用频率与强度，在受限算力下保持精度与低漂移。
conclusion: 为资源受限平台的实时鲁棒视觉惯性自运动估计提供了自适应调度方案。
---

## Abstract
Visual-Inertial Odometry (VIO) is a critical component for robust ego-motion estimation, enabling foundational capabilities such as autonomous navigation in robotics and real-time 6-DoF tracking for augmented reality.Existing methods face a well-known trade-off: filter-based approaches are efficient but prone to drift, while optimization-based methods, though accurate, rely on computationally prohibitive Visual-Inertial Bundle Adjustment (VIBA) that is difficult to run on resource-constrained platforms.Rather than removing VIBA altogether, we aim to reduce how often and how heavily it must be invoked. To this end, we cast two key design choices in modern VIO, when to run the visual frontend and how strongly to trust its output, as sequential decision problems, and solve them with lightweight reinforcement learning (RL) agents. Our framework introduces a lightweight, dual-pronged RL policy that serves as our core contribution: (1) a Select Agent intelligently gates the entire VO pipeline based only on high-frequency IMU data; and (2) a composite Fusion Agent that first estimates a robust velocity state via a supervised network , before an RL policy adaptively fuses the full (p, v, q) state.Experiments on the EuRoC MAV and TUM-VI datasets show that, in our unified evaluation, the proposed method achieves a more favorable accuracy-efficiency-memory trade-off than prior GPU-based VO/VIO systems: it attains the best average ATE while running up to 1.77xfaster and using less GPU memory. Compared to classical optimization-based VIO systems, our approach maintains competitive trajectory accuracy while substantially reducing computational load.

---

## 论文详细总结（自动生成）

# 论文总结：面向自适应与代价感知视觉惯性里程计的双智能体强化学习

## 1. 核心问题与研究动机

- **背景**：视觉惯性里程计（VIO）是机器人自主导航、无人机、自动驾驶与 AR 实时 6-DoF 跟踪的核心组件，需融合高频 IMU 与低频视觉帧，由后端估计器统一输出位姿。
- **核心矛盾**：VIO 后端存在长期的两难权衡——滤波类方法（MSCKF、ROVIO）计算高效但受线性化误差与噪声累积影响、精度次优；优化类方法（VINS-Mono、ORB-SLAM3）通过非线性视觉惯性光束法平差（VIBA）取得高精度，但 VIBA 计算代价高昂，难以部署到资源受限的边缘平台。
- **现有深度学习路线的不足**：端到端网络（VINet、SelfVIO）精度与泛化仍不及成熟优化框架；混合方法（iSLAM、DPVO）虽提升鲁棒性，但仍受制于同一个 VIBA 瓶颈；已有的自适应视觉模态选择工作（如 VS-VIO）在特征/隐表示层做重加权，每帧仍要跑视觉编码器，目标在精度而非显式优化算力。
- **本文切入点**：不彻底移除 VIBA，而是**降低其被调用的频率与强度**。作者把现代 VIO 中两个关键设计选择——(i) 何时运行视觉前端，(ii) 多大程度信任其输出相对于 IMU 传播——显式建模为**序列决策问题**，用轻量强化学习智能体求解。

## 2. 方法论

### 2.1 总体框架（四个解耦模块）
- **IMU Preprocess**：偏置编码器 + 预积分，输出帧间惯性状态 (Δp, Δq, Δv, Δt)。
- **Select Agent**：仅基于 IMU 数据的 RL 调度器，决定是否启动整个 VO 管线。
- **Visual Odometry 模块**：DPVO 风格的 patch 化循环优化后端，输出稀疏、高精度但无度量的位姿。
- **Fusion Agent**：MLP1 监督估计速度 + MLP2（RL）自适应融合全状态 (p, v, q)，形成闭环反馈。

### 2.2 IMU 偏置估计器
- 使用两个轻量编码网络 `f_gbias`（陀螺）与 `f_abias`（加计），输入原始噪声序列及标定内参（噪声密度、偏置稳定性），输出 3 轴偏置估计。
- 设计取向是“估计器”而非“去噪器”，以捕捉慢变主导偏置、避免过拟合。
- 推理时用估计偏置校正帧间 IMU，再送入标准预积分得到相对运动与偏置。

### 2.3 RL 调度（Select Agent）
- 建模为 MDP：
  - **状态**：`s_sel = {Δp_t, Δq_t, Δv_t, Δt_vo_t}`，仅含惯性量与距上次 VO 的时长，**不需要计算任何视觉特征**。
  - **动作**：二值 `{0 跳过 VO, 1 运行 VO}`，可整帧跳过视觉编码器。
  - **奖励**：`R_episode = A/(ATE+ε) − B·N_f`（N_f 为 VO 调用次数），再叠加每步瞬时位姿误差的小惩罚以稳定学习。
- 采用 PPO 训练，策略网络为小型 MLP；训练在日志驱动但闭环的模拟器中与 VO 交互。

### 2.4 视觉里程计模块（DPVO 风格）
- 特征编码器 CNN 提取稠密特征图；Correction Predictor 将 patch 中心重投影到当前帧、计算视觉相似度（相关度），结合上下文特征由循环网络输出 2D 修正目标 δ 与置信权重 Σ。
- 修正目标与置信定义因子图中的因子，送入可微 Bundle Adjustment 层最小化 `‖ω_i(T,P) − [P' + δ]‖²_Σ`，求解最优位姿与深度增量 (ΔT, ΔP)。

### 2.5 初始化与尺度恢复
- 世界系对齐初始 IMU 体坐标系并令 z 轴对齐重力，固定初始位姿。
- 借鉴 VINS-Mono 线性初始化：在 n 个关键帧滑窗内收集 IMU 预积分 (α, β) 与 VO 相对平移，结合相机–IMU 外参，得到速度传播与位置传播方程（式 3–5），再推出尺度–平移耦合的线性约束（式 6）。
- 堆叠 n 个关键帧构成超定线性系统 `HX = b`，`X = [v_wb0, …, v_wbn, s]ᵀ`，最小二乘求解全局尺度 s 与初始速度；随后所有 VO 位姿按 s 缩放并对齐 IMU 朝向。

### 2.6 RL 自适应融合（Fusion Agent）
- 三部分：**MLP1**（监督）从缩放 VO 位姿与 IMU 预积分估计度量速度；**State Propagation** 用 IMU 预积分与速度做确定性前向传播；**MLP2**（RL）学习 IMU 预测与 VO 观测的权重。
- 状态融合 VO 与 IMU 的位姿/速度估计与置信线索；VO 置信来自视差与后端残差，IMU 置信来自偏置估计器与距上次 VO 的积分时长。
- 动作：7 维逐轴融合权重 `w = [w_px, w_py, w_pz, w_vx, w_vy, w_vz, w_q] ∈ [0,1]⁷`；位置/速度用凸组合（IMU 权重 = 1 − w），姿态用 slerp 更新以保持四元数归一化；VO 跳过时权重默认置零，退化为纯 IMU 传播。
- 奖励：`r_k = −‖p_k − p_gt‖²₂ − λ·Tr(Σ_k)`，第一项降低轨迹误差，第二项惩罚过度自信却不准确的不确定性；`Σ_k` 由 IMU 残差标准差 σ_imu 与 VO 置信 c_vo 构造。
- 训练协议：两阶段——MLP1 监督训练；MLP2 先以监督融合损失初始化，再在真实轨迹（EuRoC、TUM-VI）的 Gym 式 replay 环境中做 PPO 微调，天然包含真实传感器漂移与噪声，无需合成域随机化。

## 3. 实验设计

- **数据集**：
  - **EuRoC MAV**：11 个序列（MH2–5、V11–3、V21–3），室内 MAV 场景，主评测集。
  - **TUM-VI**：Corridor、Magistrale、Room、Slide 四类场景各 1–3 序列，手持场景。
  - **TartanAir**：仅用于视觉网络预训练。
  - **训练/微调**：IMU Bias Estimator 与两个 RL 智能体仅在每个数据集的一个验证序列上微调（EuRoC 的 MH01、TUM-VI 的 Corridor 4），其余序列全部用于评测。
- **评价指标**：SE(3) 对齐 RMSE ATE（m）；初始尺度误差（%）；平均吞吐 FPS（总帧数/总运行时间）；峰值 GPU 显存（GB）；CPU 侧各模块耗时分解。
- **对比方法**：
  - **经典 CPU VIO**：MSCKF、OKVIS、ROVIO、VINS-Mono、VI-DSO、DM-VIO、ORB-SLAM3。
  - **GPU 学习类 VO/VIO**：DPVO、iSLAM、DROID-VO（作者说明未将 RNIN-VIO、CoVIO、VS-VIO 等驾驶场景方法作为主数值基线，因其在 EuRoC 上域差距导致 ATE 明显变大，仅在附录给出）。
  - **消融基线**：RL-gating(KF)（IMU+视觉输入做关键帧调度，对应 Messikommer 等人的思路）、固定跳帧、启发式门控、Heuristic Fusion（固定 0.9 VO 权重）、EKF Fusion。
- **硬件**：所有 GPU 方法在 NVIDIA RTX 3090 上基准测试；CPU 方法在双路 Intel Xeon Platinum 8260 上测试；所有方法 BA/VIBA 统一在 CPU 上计时以保公平。

## 4. 资源与算力

- **明确给出**：GPU 型号 NVIDIA RTX 3090（数量未说明，推测单卡）；CPU 为双路 Intel Xeon Platinum 8260。
- **训练规模线索**：图 5 显示 Select Agent 的 PPO 训练曲线覆盖约 **100 万 timesteps** 并稳定收敛；视觉网络先在 TartanAir 上预训练；RL 与偏置估计器在单序列上微调。
- **未明确说明**：GPU 卡数量、各阶段具体训练/微调总时长、总功耗与成本；也未在真正的边缘设备（如 Jetson 系列）上给出实测运行数据——文中仅提到附录 C 有部署可行性分析。

## 5. 实验数量与充分性

- **实验组数概览**：
  1. 经典 CPU VIO 对比（EuRoC，表 1）。
  2. 经典 CPU VIO 对比（TUM-VI，表 2）。
  3. CPU 侧耗时分解（表 3，Tracking / BA / Mapping / Total / BA 占比）。
  4. GPU 学习类对比（EuRoC，表 4，含 ATE/FPS/VRAM）。
  5. 融合策略消融（表 5：Heuristic / EKF / RL，及换用 DROID-VO 后端的泛化测试）。
  6. 视觉退化鲁棒性（表 6：0% / 5% / 10% 图像模糊+噪声）。
  7. IMU Bias Estimator 消融（图 4：偏置分量开启组合、固定偏置 vs 随机噪声）。
  8. Select Agent 消融（图 5 训练曲线；图 6 skip ratio 曲线与 50% 跳过下的吞吐对比）。
  9. 初始化尺度误差逐序列报告（表 1 末行）。
- **充分性与公平性评价**：
  - **较充分之处**：覆盖“精度—吞吐—内存”三维度；CPU 与 GPU 计时分离、设备记账透明；调度器消融在相同平均跳过比例（约 50%/75%/87.5%）与相同训练预算下对比，具备可比性；基线均以官方开源实现于统一硬件重跑。
  - **需注意之处**：消融主表（表 5、表 6）与融合策略分析仅在 MH04 单序列上进行；泛化测试仅用 DROID-VO 在单序列复验；TUM-VI 结果以场景均值报告，细粒度结果在附录；训练与评测同数据集（仅单序列微调），存在分布偏差/数据泄漏风险；未报告随机种子与多次运行方差；缺少端到端在边缘硬件上的实测对比。

## 6. 主要结论与发现

- **精度**：EuRoC 平均 ATE **0.092 m**，为所有 GPU 学习类基线中最佳（DPVO 0.106、DROID-VO 0.188、iSLAM 0.529），与优化类经典方法 DM-VIO（0.069）接近，但不及 ORB-SLAM3（0.041）；TUM-VI 平均 0.80 m，优于 VINS-Mono（0.94）与 OKVIS（1.22），与 DM-VIO（0.77）相当。初始尺度误差平均 **1.11%**。
- **效率**：平均吞吐 **39 FPS**，较 DPVO（22 FPS）提升 **1.77×**；显存 **4.37 GB**，较 DROID-VO（8.63 GB）降低 **45.2%**，为 GPU 基线中最低。
- **后端开销**：CPU 侧 BA/VIBA 时间由 ORB-SLAM3 的 121.09 ms 降至 12.77 ms（约 9.5×），总耗时 54.75 ms，低于 ORB-SLAM3 的 214.72 ms 与 DM-VIO 的 64.01 ms；BA 占总耗时比例由 56%/41% 降至 23%，说明优化负载发生结构性下降。
- **消融发现**：
  - 同时估计陀螺与加计偏置最优；固定偏置模型优于通用随机噪声模型。
  - 在激进跳过（75–87.5%）下，IMU-only 先验调度比固定跳帧与启发式门控退化更平缓，且与 RL-gating(KF) 相当；50% 跳过目标下 IMU-only 吞吐更高而 ATE 仅增 < 3%，表明视觉输入对长时调度带来的增量信息有限却引入额外算力。
  - RL 融合（0.112 m）优于 EKF（0.127 m）与启发式固定权重（0.143 m）；换用 DROID-VO 后端仍将 ATE 由 0.399 降至 0.237 m，显示策略跨后端可迁移（状态–动作基于物理量而非架构特征）。
  - 在 5%/10% 图像模糊+噪声下，本方法 ATE 由 0.112 增至 0.138/0.153，始终优于 DPVO（0.137→0.174/0.192）。

## 7. 优点与亮点

- **问题建模有新意**：把“何时运行视觉前端”“多大程度信任其输出”从固定启发式或优化器副产品，显式形式化为两个 MDP，用轻量 RL 求解，视角清晰且切中 VIBA 瓶颈的本质（调用频率与强度）。
- **IMU-only 先验调度是关键差异点**：调度决策在视觉计算之前完成，可整帧跳过视觉编码器，因此节省幅度大于基于已提取视觉特征的 keyframe 调度类 RL 方法；这是与 Messikommer 等工作最实质的区别。
- **解耦架构替代单体 VIBA**：四模块清晰分工，便于模块替换与复用（已用 DROID-VO 验证 Fusion Agent 的跨后端泛化）。
- **训练协议贴近现实**：在真实轨迹的 Gym 式 replay 环境中做 PPO 微调，直接捕捉真实传感器漂移与噪声，避免合成域随机化。
- **评估透明且多维**：CPU/GPU 计时分离记账，同时报告精度、吞吐、显存三类指标；与 GPU 基线同硬件重跑；调度消融在相同跳过比例与相同训练预算下比较，公平性意识好。
- **鲁棒性验证**：针对视觉退化的合成干扰实验，体现调度 + 融合双智能体在部分视觉不可靠时仍能维持精度的优势。

## 8. 不足与局限

- **精度上限受限**：平均 ATE 0.092 m 明显落后 ORB-SLAM3 的 0.041 m；作者亦承认无法匹配金标准精度，仅与 DM-VIO 一档相当，说明“弱化 VIBA”仍以精度换取效率。
- **数据集覆盖窄**：仅在 EuRoC（室内 MAV）与 TUM-VI（室内手持）两个中小尺度室内数据集评测；未在户外、大尺度、高速/驾驶场景（如 KITTI）验证，泛化性证据不足；文中以域差距为由排除驾驶类方法，但这也削弱了与当代学习型 VIO 的横向比较完整性。
- **训练/评测同源风险**：偏置估计器与 RL 智能体分别在 MH01 与 Corridor 4 单序列上微调，再评测同一数据集的其余序列，存在场景先验与分布泄漏的可能；未报告多随机种子、方差或统计显著性检验。
- **依赖真值奖励**：Select Agent 的 episodic 奖励与 Fusion Agent 的奖励均依赖 ATE/ground-truth 位姿，训练阶段需真值轨迹，限制了在无标注新场景中的在线自适应能力。
- **单目初始化敏感**：依赖单目 VO + 线性初始化估计全局尺度，平均尺度误差 1.11%（部分序列 1.5–1.7%）；尺度错误会传播至融合与调度，长期运行的尺度漂移未深入分析。
- **消融规模偏小**：融合策略对比与鲁棒性实验主要在 MH04 单序列上完成；跨后端泛化仅一个序列；视觉退化仅为合成模糊+高斯噪声，未覆盖真实运动模糊、低光、遮挡、曝光变化等。
- **部署证据不足**：所有效率与显存数据在 RTX 3090 桌面级 GPU 上测得，未在 Jetson/嵌入式等真实资源受限平台上给出实测 FPS、功耗或延迟分布（仅称附录有可行性分析）；此外，VO 模块本身仍为 DPVO 风格网络，实际边缘部署仍有一定门槛。
- **未覆盖的鲁棒性维度**：作者列为未来工作的外参失准、VO 长时间失效（outage）等关键失效模式尚未评估；此外，RL 策略在超出训练分布的极端运动或传感器故障下的稳定性未讨论。

（完）
