---
title: Parallelizable Riemannian Alternating Direction Method of Multipliers for Non-convex Pose Graph Optimization
title_zh: 面向非凸位姿图优化的可并行黎曼交替方向乘子法
authors: "Xin Chen, Chunfeng Cui, Deren Han, Liqun Qi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/41007/44968"
tags: ["query:multisensor"]
score: 5.0
evidence: 用于SLAM位姿图优化的可并行黎曼ADMM求解器
tldr: 位姿图优化是SLAM的数学核心，但现有求解器复杂度随图规模多项式增长，难以支撑大规模实时部署。本文通过变量复制与等式约束重构问题，提出可并行的黎曼交替方向乘子法PRADMM，实现跨节点的高效并行计算。实验表明该方法在大规模位姿图上较现有先进求解器具有更好的可扩展性与求解效率，为机器人导航与建图的实时后端优化提供了通用工具。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有位姿图优化求解器复杂度随图规模多项式增长，制约大规模SLAM的实时部署。
method: 通过复制变量并引入等式约束重构问题，提出可并行的黎曼交替方向乘子法PRADMM。
result: 相比先进求解器，PRADMM在大规模图上实现高效并行计算，缓解复杂度增长问题。
conclusion: 该求解器为SLAM后端提供可扩展优化工具，但本身不涉及多传感器测量融合。
---

## Abstract
Pose graph optimization (PGO) is fundamental to robot perception and navigation systems, serving as the mathematical backbone for solving simultaneous localization and mapping (SLAM). Existing solvers suffer from polynomial growth in computational complexity with graph size, hindering real-time deployment in large-scale scenarios. In this paper, by duplicating variables and introducing equality constraints, we reformulate the problem and propose a Parallelizable Riemannian Alternating Direction Method of Multipliers (PRADMM) to solve it efficiently. Compared with the state-of-the-art methods that usually exhibit polynomial time complexity growth with graph size,  PRADMM  enables efficient parallel computation across vertices regardless of graph size. Crucially, all subproblems admit closed-form solutions, ensuring  PRADMM maintains exceptionally stable performance. Furthermore, by carefully exploiting the structures of the coefficient matrices in the constraints, we establish the global convergence of PRADMM under mild conditions, enabling larger relaxation step sizes within the interval (0,2). Extensive empirical validation on two synthetic datasets and multiple real-world 3D SLAM benchmarks confirms the superior computational performance of PRADMM.

---

## 论文详细总结（自动生成）

# 论文总结：面向非凸位姿图优化的可并行黎曼交替方向乘子法（PRADMM）

## 1. 核心问题与研究背景

- **问题定位**：位姿图优化（Pose Graph Optimization, PGO）是机器人感知与导航的基础，也是同步定位与建图（SLAM）的数学核心，广泛用于传感器网络、运动恢复结构、光束法平差等场景。
- **关键瓶颈**：现有求解器（一阶 SGD、二阶 Gauss-Newton/Levenberg-Marquardt、信任域、凸松弛 SE-Sync 等）的计算复杂度随图规模**多项式增长**；二阶方法 Hessian 构建代价高，且易陷入局部极小；凸松弛虽能保证全局最优，但求解 SDP 或其低秩近似代价过高，难以在大规模场景中实时部署。
- **黎曼 ADMM 现状**：现有黎曼 ADMM 变体（SOC、MADMM、ADMM-NSSC、Prox-ADMM、RADMM、PieADMM 等）普遍要求线性等式约束中最后一块系数矩阵为**单位阵/满射**，且仅能证明**子序列收敛**或**遍历复杂度**，松弛步长 τ 仅限于 τ=1（非凸情形）。
- **本文目标**：设计一种可跨图顶点并行、子问题有闭式解、复杂度相对图规模近似常数、并在更弱条件下具备**全局收敛**保证的黎曼 ADMM 算法。

## 2. 方法论

### 核心思想
- **变量复制 + 等式约束重构**：通过引入辅助变量 p̃_i 和 s_i，将原问题 (1) 中四次多项式形式的目标拆解为多线性形式 (2)，即
  - 约束 p̃_i = q̃_i、t_i = s_i；
  - 目标 f 与 g 分别由旋转/平移相关项构成，顶点间依赖被解耦。
- **并行化机制**：按顶点划分边集 E_in_i / E_out_i，使每个顶点子问题只依赖其局部邻域，从而对 n 个顶点并行更新；每个子问题复杂度为 O(s)（s 为稀疏度度量），每轮迭代总体达到 O(m/n)，在固定图稀疏度（m/n 常数）下相对图规模**尺度不变**。

### 算法流程（Algorithm 2）
- 增广拉格朗日函数 L_β，含惩罚参数 β₁、β₂ 与乘子 λ、z；
- 交替更新四个变量块：
  1. **p̃ 子问题**（球面约束二次规划）：Σ₁、Σ₂ 为标量矩阵时闭式解为 −b/‖b‖；一般矩阵情形通过广义特征值问题（Algorithm 1，求最右实特征值 λ*，再解 (A+λ*I)⁻¹b）求解；
  2. **q̃、t、s 子问题**：无流形约束的最小二乘问题，直接闭式解 (A_s,i)⁻¹b_s,i；
  3. **对偶更新**：λ^{k+1} = λ^k − τβ₁(p̃^{k+1}−q̃^{k+1})，z 类似，采用**过松弛** τ ∈ (0,2)。
- 各变量块近端项采用对角正定矩阵 H_i 的结构化正则。

### 理论分析
- 将模型抽象为 4 块形式 min f(x₁,x₂,x₃,x₄)+g(x₁,x₂) s.t. ΣA_i x_i = 0, x₁∈M。
- **关键理论创新**：故意令 A₄ 为单射（行秩亏），违背经典 ADMM 分析假设；转而利用组合矩阵 [A₂, A₄] 的可逆性（对应 x₂ 与 x₄ 交替更新）构造迭代残差界，得到引理 2 中的 ‖Δλ^{k+1}‖² 递推不等式。
- 构造 Lyapunov/merit 函数 Ψ^k，证明其在 β 充分大时单调不增（Theorem 1），进而得到子序列收敛至增广拉格朗日驻点。
- 利用 PGO 目标的多项式结构满足**黎曼 Kurdyka–Łojasiewicz 性质**，给出 ‖grad Ψ^{k+1}‖ 的误差界（引理 3），进而证明**有限长度性质与整序列全局收敛**（Theorem 2），并覆盖 0<τ<2 的过松弛范围。

## 3. 实验设计

- **数据集/场景**：
  - **合成数据集 1 — Circular Ring**：半径 2 的单闭环，稀疏观测 m=n=100；三种噪声配置（σr=0.01/σt=0.01、0.03/0.05、0.05/0.1）。
  - **合成数据集 2 — Cube**：2×2×2 网格世界，n̂³ 个顶点，随机回环概率 p_cube；评估 n̂ 从 2 到 10，重点报告 n̂=7, p_cube=0.3（m=697）；另在 p_cube=0.3 与 0.9 下扫描规模。
  - **真实基准**：多个广泛使用的 3D SLAM 基准（SE-Sync 评测集），正文给出 **Sphere 数据集**（n=2200, m=8647）结果，其余基准结果在附录。
- **对比方法**：mG-N（流形 Gauss-Newton）、SE-Sync、RS+PS（旋转同步+位姿同步）、PieADMM、RGD（黎曼梯度下降）、SOC；后两者因非并行或分解不良在大型实验中排除。
- **评价指标**：相对误差 Rel. Err.、NRMSE、CPU 时间；真实数据集上采用旋转角误差 Loss(θ)、平移误差 Loss(t) 与耗时。
- **实验设置**：MATLAB 2020a；所有方法均使用 chordal 初始化；结果取 5 次运行平均；PRADMM 设 τ=1.4、tol=1e-4、MaxIter=300；H₁∈{0.1,1,10}、H₂₋₄=0.001，并依据 Theorem 1 的 merit 函数下降性质调节 β。

## 4. 资源与算力

- 文中明确说明：**MATLAB 2020a，Intel i7-10700F CPU 台式机，16GB 内存**。
- **未使用 GPU**，未报告任何神经网络训练时长或大规模集群资源（本文为迭代数值优化算法，不涉及训练）。
- 论文未给出内存占用峰值、并行实现（如多线程/GPU 加速）的具体硬件配置细节。

## 5. 实验数量与充分性评估

- **实验规模**：
  - 合成环形数据集：3 种噪声水平 × 7 种方法（表 2）；
  - 立方体数据集：n̂=2–10 的规模扫描（图 3，两种回环密度），以及 n̂=7 的详细对比表（表 3）与轨迹可视化（图 2）；
  - 真实基准：Sphere（表 4），其余多个 SLAM 基准位于附录（正文未展开）；
  - 参数敏感性：对 H₁、β、τ 有经验性讨论，但未见系统消融表。
- **充分性**：
  - 合成与真实数据结合、多尺度、多噪声水平、多指标（精度+耗时）的设计较为完整；
  - 存在**部分基准结果仅在附录**、正文可核查数据有限的情况；
  - 缺少对 τ 不同取值的消融对比（虽然 τ=1.4 被固定使用），也缺少并行加速比（线程数/核数）的实测；
  - 消融实验覆盖较少（主要是参数经验选择说明，非独立消融）。
- **公平性**：
  - 所有方法统一采用 chordal 初始化、5 次平均，具有一定公平性；
  - 但 **SE-Sync 的 CPU 时间未计入最优性检验时间**，这会低估 SE-Sync 实际开销，作者已明确声明；
  - RGD 与 SOC 因"非并行化或分解不良"被排除于大规模实验，属于合理但需注意的对比缺口；
  - 在 Sphere 数据集上，PRADMM 的 Loss(θ) 与 Loss(t) **并非最优**（SE-Sync/RS+PS 更优），表明其优势主要体现在时间而非全部精度指标。

## 6. 主要结论与发现

- PRADMM 在所有测试场景中**计算时间显著优于或接近最优**：环形数据集（0.065s vs PieADMM 0.123s、SE-Sync 0.179s）、立方体（0.213s vs SE-Sync 0.575s、PieADMM 0.920s）、Sphere（0.387s vs SE-Sync 1.142s、RS+PS 0.987s）。
- **可扩展性突出**：随 n̂ 增长，PRADMM 运行时间增长平缓，性能退化明显小于 mG-N、SE-Sync、PieADMM（图 3）。
- **精度表现**：在环形与立方体数据上相对误差略优或持平于 SOTA；Sphere 数据上旋转/平移误差处于中等水平，但耗时优势明显。
- **理论结论**：在行秩亏系数矩阵条件下仍可建立全局收敛，且过松弛步长 τ∈(0,2) 得到理论支持，突破此前 τ=1 或凸情形 τ∈(0,(1+√5)/2) 的限制。
- 子问题闭式解保证算法行为稳定、无需内循环迭代。

## 7. 优点（亮点）

- **算法设计**：变量复制 + 结构化分裂将四次非凸问题转为多线性，实现全子问题闭式解；按顶点完全并行，理论复杂度 O(m/n) 相对图规模近似常数，直接针对 SLAM 实时性痛点。
- **理论贡献**：突破经典 ADMM 对最后块系数矩阵满射/双射的要求，处理 A₄ 单射（行秩亏）情形；将非凸 ADMM 全局收敛证明推广到 0<τ<2，是较实质性的理论进展（相对现有 τ=1 的文献）。
- **工程可用性**：给出完整伪代码、广义特征值求解子程序、开源代码（GitHub）；对一般 Σ₁、Σ₂ 矩阵情形也给出可解方案，不限于标量简化。
- **实验设计**：合成+真实、多尺度+多噪声、轨迹可视化+定量表+规模-时间曲线，对比方法涵盖二阶、凸松弛、流形分裂与黎曼 ADMM 多个流派。

## 8. 不足与局限

- **实验覆盖有限**：正文仅呈现 2 个合成数据集 + 1 个真实基准（Sphere），其余 3D SLAM 基准结果置于附录，正文证据链不完整；消融实验（τ、H_i、β 的敏感性）缺乏系统表格。
- **精度并非全面占优**：Sphere 数据集上 Loss(θ)（1.63e+06）与 Loss(t)（8.13e+03）均差于 SE-Sync/RS+PS，且 PieADMM 的 Loss(t)（7.63e+03）更低；方法定位偏向"快速但精度中等"，对精度敏感场景适用性需进一步验证。
- **公平性细节**：SE-Sync 未计最优性检查时间；RGD、SOC 在大规模实验中被排除；未与真正的分布式/多核并行实现进行加速比对比，PRADMM 的并行潜力主要在复杂度层面论证，实测并行效率数据缺失。
- **参数与理论条件**：全局收敛要求 β 充分大（β>max{β′,β′′}），实际中 β 依赖经验调节；τ 固定为 1.4，未验证不同 τ 下的收敛速度/稳定性差异；理论界中的常数（α₁、α₂ 等）在 τ 接近 0 或 2 时会恶化。
- **应用限制**：假设旋转以单位四元数表示、噪声模型为 vMF 与高斯；对鲁棒核/异常值处理未涉及；大规模场景下的实际并行硬件实现（多核/GPU）与内存开销未评估；代码为 MATLAB，工程落地需进一步移植。
- **其他**：文中部分符号（如 iPRADMM/iRADMM）疑似笔误，可能影响复现理解；Table 1 中 iADMM 标注"✓1 仅 τ=1 有效"与正文表述需读者自行核对。

（完）
