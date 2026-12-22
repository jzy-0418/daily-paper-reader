---
title: Uncertainty-driven 3D Gaussian Splatting Active Mapping via Anisotropic Visibility Field
title_zh: 不确定性驱动的各向异性可见性场3D高斯溅射主动建图
authors: "Xue, Shangjie, Dill, Jesse, Ahuja, Dhruv, Dellaert, Frank, Tsiotras, Panagiotis, Xu, Danfei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xue_Uncertainty-driven_3D_Gaussian_Splatting_Active_Mapping_via_Anisotropic_Visibility_Field_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 5.0
evidence: 3DGS实时不确定性感知建图框架
tldr: 3D高斯溅射在训练视角未覆盖区域预测不可靠，且缺乏可实时计算的不确定性度量。本文提出GAVIS框架，用球谐函数表示每个粒子相对训练视角的各向异性可见性场，并将其融入基于贝叶斯网络的不确定性感知光栅化器。该方法可在约200帧每秒下实时量化新视角不确定性，并驱动基于最大信息增益的主动建图，提升了3DGS建图的可靠性与探索效率。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xue-uncertainty-driven-3d-gaussian-splatting-active-mapping-via-anisotropic-visibility-field-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 480, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xue-uncertainty-driven-3d-gaussian-splatting-active-mapping-via-anisotropic-visibility-field-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1709, \"height\": 629}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xue-uncertainty-driven-3d-gaussian-splatting-active-mapping-via-anisotropic-visibility-field-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xue-uncertainty-driven-3d-gaussian-splatting-active-mapping-via-anisotropic-visibility-field-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xue-uncertainty-driven-3d-gaussian-splatting-active-mapping-via-anisotropic-visibility-field-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 2072, \"height\": 1074}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xue-uncertainty-driven-3d-gaussian-splatting-active-mapping-via-anisotropic-visibility-field-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 2072, \"height\": 1580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xue-uncertainty-driven-3d-gaussian-splatting-active-mapping-via-anisotropic-visibility-field-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 3614, \"height\": 1233}]"
motivation: 训练视角未覆盖的区域在3DGS中预测不可靠，需要可实时计算的不确定性度量来指导主动建图。
method: 用球谐函数表示每个粒子相对训练视角的各向异性可见性场，并集成到基于贝叶斯网络的不确定性感知光栅化器中。
result: 系统实现约200帧每秒的实时不确定性量化，并据此在最大信息增益准则下执行主动建图。
conclusion: 该框架为3DGS提供了高效的不确定性度量，可用于主动探索与高质量建图。
---

## Abstract
We present Gaussian Splatting Anisotropic Visibility Field (GAVIS), a novel framework for uncertainty quantification and active mapping in 3DGS. Our key insight is that regions unseen from the training views yield unreliable predictions from the 3DGS. To address this, we introduce a principled and efficient method for quantifying the visibility field in 3DGS, defined as the anisotropic visibility of each particle with respect to the training views, and represented using spherical harmonics. The resulting visibility field is integrated into a Bayesian Network-based uncertainty-aware 3DGS rasterizer, enabling real-time (200 FPS) uncertainty quantification for synthesized views. Active mapping is further performed within a maximum information gain framework building on this formulation. Extensive experiments across diverse environments demonstrate that GAVIS consistently and significantly outperforms prior approaches in both accuracy and efficiency. Moreover, beyond standalone use, our method can be applied post-hoc to improve the performance of existing approaches.

---

## 论文详细总结（自动生成）

# 论文总结：Uncertainty-driven 3D Gaussian Splatting Active Mapping via Anisotropic Visibility Field（GAVIS, CVPR 2026）

## 1. 核心问题与整体含义（研究动机与背景）

- **应用背景**：自主机器人进入未知环境时需要进行**主动建图（Active Mapping / Next-Best-View 规划）**，其核心目标是让机器人选择能够最大程度降低地图不确定性、并带来最大信息增益的观测位姿。
- **核心矛盾**：3D Gaussian Splatting（3DGS）重建质量高、渲染快，但由于可训练参数规模巨大，**准确且高效地量化其不确定性仍然困难**。
- **现有方法的不足**：
  - 学习式不确定性量化方法（变分推断 VIMC、Fisher 信息/Laplace 近似 FisherRF 等）源自通用机器学习范式，**无法保证对“训练视角从未见过”的区域赋高不确定性**，常常低估分布外区域的不确定性。
  - NVF（Neural Visibility Field）虽然引入可见性来建模不确定性，但依赖**神经网络重新训练**来近似可见性场，耗时数分钟，且仅建模**各向同性（位置相关）**的可见性，忽略了可见性的**视角方向依赖性**。
- **关键洞察**：在主动建图中，训练视角未覆盖的区域预测不可靠，应当被赋予高不确定性。因此，需要一个能**解析、快速、方向感知**地量化 3DGS 可见性场的机制。
- **整体含义**：本文提出 GAVIS（Gaussian Splatting Anisotropic Visibility Field），为 3DGS 提供实时（约 200+ FPS）不确定性量化，并驱动基于最大信息增益的主动建图；它既可独立使用，也可作为 post-hoc 模块提升现有方法。

## 2. 方法论（核心思想、关键技术细节与流程）

### 2.1 核心思想
- 将每个高斯粒子相对训练视角集合的**可见性**建模为**视角方向 d 的函数**（各向异性），并用**球谐函数（SH）**解析地表示与存储，从而在**常数时间**内完成查询，在**与视角数线性相关的时间**内完成构造。

### 2.2 各向异性可见性场公式
- **单视角可见性**：对训练视角 p，粒子 i 沿新渲染方向 d 的可见性为三部分之积：
  - `V_p^(i)(d) = Φ_{i,p} · T_p(t_i^p) · ν(d; d_p)`
  - `Φ_{i,p}`：粒子是否在相机 p 的视场内（0/1 指示）；
  - `T_p(t_i^p)`：沿训练视角射线到粒子的透射率（遮挡概率，直接由辐射场获得）；
  - `ν(d; d_p) = ζ·exp(κ d·d_p)`，其中 `ζ = exp(-κ)`：**方向可见性函数**，基于 von Mises–Fisher 分布（球面高斯类比），κ 控制集中度，且 `ν(d_p;d_p)=1`。
- **多视角合并**：`V^(i)(d) = 1 − ∏_{p∈P} (1 − V_p^(i)(d))`，即“至少被一个训练视角看见”的概率。

### 2.3 球谐表示与高效构造
- 将方向核 ν 展开为球谐级数：系数 `a_lm = 4π i_l(κ) Y_lm*(d_p)`（`i_l` 为修正球贝塞尔函数）。
- 直接做 SH 乘积会带来 `O(|P|·L³)` 的计算与 `O(|P|²L²)` 的存储，复杂度随轨迹长度二次增长，不可用。
- **关键技巧**：对合并公式应用 **AM-GM 不等式**得到下界：
  - `V^(i)(d) ≥ 1 − (1 − Ṽ^(i)(d)/|P|)^{|P|}`，其中 `Ṽ^(i)(d) = Σ_p V_p^(i)(d)`。
- 因此可线性累加得到 SH 系数：
  - `γ_lm^P = 4π ζ i_l(κ) Σ_{p∈P} Φ_{i,p} T_p(t_i^p) Y_lm*(d_p)`
  - 每个粒子仅需 `(L+1)²` 个参数；文中取 **L = 2**（与 3DGS 视相关颜色常用阶数一致）。
- **构造阶段**：用修改版 3DGS 光栅化器高效计算单视角可见性 `Φ_{i,p}T_p(t_i^p)`；构建时间 **< 1 秒**，较 NVF 提速约 500×。
- **查询阶段**（Alg. 1）：先算 `Ṽ`，再用 AM-GM 下界估计 `V`，为**常数时间、无需梯度**。

### 2.4 可见性场密度控制（Visibility Field Density Control）
- 3DGS 的自适应密度控制导致“真空自由空间”与“未充分探索区域”在粒子层面都表现为空，粒子中心的不确定性度量会误判。
- **解决方案**：在场景中均匀采样**零不透明度“虚拟粒子”**（约占总数 5–10%），用其相对全部训练视角的可见性判断：可见性低 → 未探索区域（保留）；可见性高 → 自由空间（按阈值剪枝）；保留下来的虚拟粒子设 `V^(i)(d)=0`，并入训练好的 3DGS 参与不确定性量化。

### 2.5 不确定性感知 3DGS 光栅化与主动建图
- 将 NVF 的贝叶斯网络式不确定性感知体渲染推广到 3DGS 光栅化：像素颜色分布建模为**高斯混合模型（GMM）**，并加入可见性修正项（公式 3：`Σ w*_i v_i N(μ_ci,Q_ci) + N(μ_0,Q_0) Σ w*_i(1−v_i)`），其中 `v_i` 由可见性场沿射线方向 d 查询得到。
- **规划目标**：在候选位姿集合中，选择使观测熵最大的位姿（`τ* = argmax_τ H(Z_τ)`），即最大信息增益近似。
- 整体流程：训练 3DGS → 构造可见性场并加入虚拟粒子 → 对候选视角做不确定性感知光栅化并算熵 → 选最大熵视角作为下一观测。

## 3. 实验设计

### 3.1 数据集与场景
覆盖 **3 类场景、4 个数据集**：
- **NeRF Synthetic**：物体级重建（10 步规划）；
- **Space 数据集**（HST 哈勃望远镜、ISS 国际空间站）：空间机器人场景（10 步规划）；
- **Gibson**（8 个室内环境，40 步规划）与 **HM3D**（8 个室内环境，80 步规划）：家庭机器人场景。
- 规划步数取“最强方法达到合理重建质量所需的最小步数”。

### 3.2 对比基线
- **FisherRF**（Fisher 信息 / Laplace 近似，3DGS 版）
- **VIMC**（变分推断 / 随机辐射场，3DGS 版）
- **NVF**（NeRF + 神经可见性场，最强基线）
- 所有方法共享**同一主动建图流程与同一无启发式的均匀碰撞自由位姿采样器**，以保证不确定性量化方法本身的公平比较。

### 3.3 评价指标
- 图像质量：**PSNR、SSIM、LPIPS**
- 网格/覆盖：**CR（完成率）、VIS（场景视觉覆盖）**（附录另报 Comp/Acc）
- 效率：**T_UP（不确定性准备时间）**、**UQ FPS（每候选视角不确定性量化帧率）**
- 不确定性质量：**AUSE-D（深度版）**，并提出更契合主动建图目标的 **AUSE-V（可见性版）**。

### 3.4 主要实验组
- 表 1：4 个数据集上完整定量对比；
- 表 2：消融（各向同性可见性 / 去掉密度控制 / 两者都去掉）；
- 表 3：post-hoc 模块（Fisher+GAVIS、VIMC+GAVIS）；
- 表 4：AUSE-D/AUSE-V 不确定性质量评估（5 个代表性场景）；
- 图 4/5/6：定性结果（重建轨迹、不确定性图 vs GT 可见性）；附录另含 Comp/Acc、更多定性结果。

## 4. 资源与算力

- 文中明确说明：**运行时评估在单张 NVIDIA A40 GPU 上完成**。
- 报告了准备时间量级：GAVIS 的 `T_UP` 约 **0.17 s（NeRF/太空）～0.79 s（HM3D）**，NVF 为 140–285 s，FisherRF 约 0.37–1.59 s，VIMC 约 9.5–114.5 s；UQ 帧率 GAVIS 约 **193–252 FPS**，NVF 约 4–12 FPS。
- **未明确说明**：GPU 数量（仅提及单卡）、总训练时长、3DGS 训练超参细节、各数据集实验总机时。论文也未给出总能耗/碳排估算。因此算力成本只能从单卡 + 单次规划步数间接推断，**缺乏完整的训练时长报告**。

## 5. 实验数量与充分性

- **实验数量**：约 4 组主表 + 若干定性图，覆盖 4 个数据集、16+ 个室内环境、2 个空间目标、1 个合成物体集；含 3 组消融变体、2 组 post-hoc 组合、2 种 AUSE 指标、多种效率指标。总体**覆盖较广**。
- **公平性**：
  - 所有方法采用**同一主动建图流程、同一视角采样器、相同训练视角与轨迹**，并分别报告与候选视角数无关的 `T_UP` 与与候选视角数相关的 `UQ FPS`，**效率比较分解清晰、较为客观**。
  - 作者主动指出 **Acc（网格精度）与 3DGS 下的主动建图目标不对齐**，并新提出 **AUSE-V** 以更契合任务目标——这是有反思性的做法，但也意味着部分指标是作者自定义的，需注意其客观性边界。
- **潜在不足**：
  - 消融实验主要报告**全数据集平均**结果，未逐数据集给出方差分析；
  - 各向异性增益主要体现在图像指标上，**在 CR/VIS 等各向同性指标上增益不明显，甚至部分场景（Gibson）低于 NVF**（CR 0.831 vs 0.880，VIS 0.890 vs 0.915），说明某些结论存在指标依赖性；
  - 未见对超参数（κ、L、虚拟粒子比例 5–10%、可见性阈值）的敏感性分析；
  - 无真实机器人平台部署验证，均为仿真/离线数据集。

## 6. 主要结论与发现

- **精度领先**：GAVIS 在所有数据集、所有图像指标上均优于 FisherRF、VIMC，并显著优于 NVF（NeRF-Synthetic PSNR 24.26 vs NVF 22.59；Space 26.14 vs 23.76；Gibson 24.42 vs 23.29；HM3D 23.97 vs 22.69）。在 Gibson/HM3D 等复杂室内场景相对 3DGS 基线的提升尤其明显，说明**可见性建模对复杂场景主动建图至关重要**。
- **效率领先**：相对 NVF，可见性场构造约 **500× 加速**，不确定性量化约 **30× 加速**；实时量化可达约 **200+ FPS**。也显著快于需要反向传播的 FisherRF 与需多次随机光栅化的 VIMC。
- **消融结论**：去掉各向异性（设为各向同性）或去掉可见性场密度控制都会造成全指标下降；两者同时去掉退化为 NVF 的 3DGS 直接扩展，性能最差（24.70 → 23.38 PSNR）。
- **post-hoc 有效性**：将 GAVIS 作为后处理模块接入后，FisherRF 从 20.73→24.70 PSNR、VIMC 从 20.14→24.21 PSNR，证明**可见性建模是主动建图的主导因素**；但 VIMC+GAVIS 仍不如 GAVIS 单独（采样噪声抵消收益）。
- **不确定性质量**：AUSE-D（0.224 vs NVF 0.381）与 AUSE-V（0.176 vs 0.231）均为最佳；定性上能识别门后、墙后等未被训练视角覆盖的区域，而 3DGS 基线常误赋低不确定性。
- **指标差异的解释**：CR/VIS 等本质上**各向同性、方向无关**（网格面被任一方向看过即算可见），无法体现“多方向重访”的各向异性收益，故增益不明显。

## 7. 优点与亮点

- **解析式、无需训练**：用 SH 解析构造可见性场，避免 NVF 每次规划都要重训神经网络的瓶颈，构造 < 1 秒、查询常数时间，具备真实机器人实时性潜力。
- **首次在 3DGS 中显式建模方向各向异性可见性**：认识到“看一面墙的一侧并不能说明另一侧”，弥补 NVF 各向同性建模的理论缺陷，物理直觉清晰。
- **数学处理巧妙**：借助 AM-GM 不等式绕开 SH 乘积的高复杂度，把构造复杂度从 `O(|P|·L³)` 降为**线性于视角数**、存储降为每粒子 `(L+1)²`，L=2 即可。
- **可见性场密度控制**：用少量虚拟粒子解决 3DGS 自适应密度控制下“自由空间 vs 未探索区域”混淆问题，是 3DGS 场景下的针对性设计。
- **即插即用的 post-hoc 能力**：可作为模块提升 FisherRF/VIMC 等已有方法，说明框架具有通用性。
- **实验设计细致**：统一流程与采样器、分解 `T_UP` 与 `UQ FPS`、提出更契合任务的 AUSE-V、覆盖合成/空间/室内多域、含定性不确定性图与 GT 可见性对照。
- **诚实的局限性讨论**：明确讨论 Acc 与目标不对齐、各向同性指标难以体现各向异性收益。

## 8. 不足与局限

- **指标依赖性与部分场景劣势**：在 Gibson 上 CR/VIS 低于 NVF（0.831/0.890 vs 0.880/0.915），论文以“各向同性指标”解释，但这意味着**最终几何/覆盖指标上并非全面占优**，对以网格覆盖为目标的实际应用可能存在权衡。
- **自定义指标与评估主观性**：AUSE-V 是作者提出的变体，其与主动建图性能的相关性论证主要在附录，外部可比性有限。
- **超参数敏感性未充分验证**：κ（方向集中度）、SH 阶数 L、虚拟粒子比例（5–10%）、可见性剪枝阈值等均未做系统敏感性分析；κ 的物理含义（等价于方向“方差倒数”）对场景尺度/视角密度的鲁棒性未知。
- **资源与复现信息不完整**：仅提及单张 A40，未给出总训练时长、3DGS 训练超参、各数据集训练/规划总机时、随机种子与多次运行方差（表中仅给标准差，未说明重复次数与种子设置）。
- **场景覆盖偏差**：空间数据集仅 HST/ISS 两个目标；室内以 HM3D/Gibson 仿真为主；**无真实机器人实机部署、无真实传感器噪声/位姿误差/运动约束**验证，实际机器人闭环可行性仍待证明。
- **依赖 3DGS 训练质量与 SfM/深度初始化**：虚拟粒子机制虽缓解但未根治“稀疏初始化导致未见区域无粒子”的问题；若初始点云覆盖极差，可见性场构造的可靠性会受影响。
- **与学习式不确定性互补性未充分探索**：VIMC+GAVIS 仍逊于 GAVIS 单独，说明各向异性可见性场与参数/采样不确定性如何**真正融合**仍是开放问题；论文仅做了简单后处理式融合。
- **局限性声明中的外推**：作者称可见性场“可推广到其他需要可见性估计的 3DGS 任务”，但未提供除主动建图外的实验支持。

（完）
