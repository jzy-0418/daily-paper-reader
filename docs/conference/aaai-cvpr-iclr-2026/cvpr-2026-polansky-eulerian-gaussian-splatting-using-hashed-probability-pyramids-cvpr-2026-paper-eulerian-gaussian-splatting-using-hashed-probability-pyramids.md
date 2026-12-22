---
title: Eulerian Gaussian Splatting using Hashed Probability Pyramids
title_zh: 基于哈希概率金字塔的欧拉高斯溅射
authors: "Polansky, Mia Gaia, Kopanas, George, Garbin, Stephan, Zickler, Todd, Verbin, Dor"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Polansky_Eulerian_Gaussian_Splatting_using_Hashed_Probability_Pyramids_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 6.0
evidence: 概率化3D高斯表示与梯度驱动的密度控制
tldr: 针对3D高斯溅射依赖手工设计的致密化、分裂与剔除启发式规则的问题，本文提出一种概率化的溅射式辐射场框架，将高斯图元位置视为从可学习体积概率密度中采样的样本，并用内存高效的多尺度哈希分层网格实现端到端的密度梯度优化。为稳定随机训练，作者推导了带控制变量的无偏梯度估计器以显著降低方差。该框架在保留快速光栅化与测试时效率的同时，实现了对图元分布的梯度驱动控制。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 368, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 368, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 368, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 1297, \"height\": 840}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 979, \"height\": 546}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 979, \"height\": 546}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 979, \"height\": 546}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 1557, \"height\": 1038}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 1297, \"height\": 840}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 1557, \"height\": 1038}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 1557, \"height\": 1038}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 7, \"index\": 12, \"width\": 1557, \"height\": 1038}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 1256, \"height\": 828}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 1557, \"height\": 1038}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 1256, \"height\": 828}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 1557, \"height\": 1038}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 1256, \"height\": 828}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-polansky-eulerian-gaussian-splatting-using-hashed-probability-pyramids-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 1297, \"height\": 840}]"
motivation: 现有3D高斯溅射依赖手工调节的致密化与剔除启发式，难以对图元分布进行端到端优化。
method: 将图元位置建模为可学习体积概率密度的采样，用多尺度哈希分层网格表示该密度，并配合低方差无偏梯度估计器训练。
result: 在保持快速光栅化与测试时效率的同时，实现了对图元数量的梯度化控制并降低了训练方差。
conclusion: 为高斯溅射提供了一种概率化、可端到端优化的场景表示范式。
---

## Abstract
We introduce a probabilistic splat-based radiance field framework that retains the fast rasterization and test-time efficiency of 3D Gaussian Splatting (3DGS) while replacing heuristic primitive manipulation with gradient-based optimization of a volumetric probability density. Rather than relocating, splitting, or culling Gaussians via hand-tuned densification (e.g., ADC), we treat primitive locations as samples drawn from a persistent, learnable density. We instantiate this density with a novel, memory-efficient multi-scale hierarchical grid that enables end-to-end gradient-based control over primitive population density. To stabilize stochastic training, we derive an unbiased gradient estimator with control variates that markedly reduces variance. By allowing probability mass to flow to where the loss demands, our method eliminates brittle priors and naturally explores the volume, achieving state-of-the-art reconstruction quality on mip-NeRF 360 while preserving 3DGS-level rendering speed.

---

## 论文详细总结（自动生成）

# 论文总结：Eulerian Gaussian Splatting using Hashed Probability Pyramids

> CVPR 2026 | Mia Gaia Polansky, George Kopanas, Stephan Garbin, Todd Zickler, Dor Verbin（Harvard / Google DeepMind / Google）

---

## 1. 核心问题与整体含义（研究动机与背景）

- **背景张力**：NeRF 类方法通过梯度下降优化连续体密度场，训练过程较为干净，但渲染慢；3DGS 通过离散图元与可微光栅化实现实时渲染，但训练依赖 **自适应密度控制（ADC）** 等手工启发式，包括移动、分裂、剪枝，以及基于位置梯度的阈值与调度，因此常常脆弱且难以调参。
- **核心痛点**：在 3DGS 的 Lagrangian 视角下，若某个图元当前位置**没有局部梯度**，它就无法移动或"重生"，只能依赖额外启发式完成擦除与重插入，导致陷入局部最优、对初始化（如 COLMAP 点云）敏感。
- **论文主张**：提出 **Eulerian Gaussian Splatting (EGS)**，把"图元在哪"这一问题从"直接优化图元"转为"优化一个持久的、可学习的体积概率密度"，图元位置只是从该密度中**采样**得到的样本；让概率质量"流向损失需要的地方"，从而用**纯梯度信号**实现图元的新增、迁移与消亡，**完全消除 ADC 类启发式**。
- **整体含义**：在连续场优化（NeRF）与离散图元渲染（3DGS）之间架桥——训练时像 NeRF 一样灵活、自适应地分配容量，推理时保留 3DGS 级别的光栅化效率。

---

## 2. 方法论

### 2.1 概率化渲染模型

- 目标：`I = E_{G~p(G)}[Render(G, π)]`，其中 `G = {G_i}` 为从分布 `p(G)` 采样的 N 个高斯。
- 两个简化假设：
  - **独立性**：`p(G) = ∏_i p(G_i)`。
  - **位置/属性解耦**：`p(G_i) = p_θ(μ_i) · p_φ(φ_i | μ_i)`。其中 `θ` 是位置的体积概率分布参数；`φ` 是其余属性（旋转、尺度、不透明度、颜色），由 **3D 哈希网格** 确定性地给出（因为属性比位置更容易优化，无需随机建模）。

### 2.2 哈希概率金字塔（Hashed Probability Pyramid）

- 形式：`p_θ(μ) = (1/Z) ∏_{ℓ=0}^{L-1} f_θ^{(ℓ)}(μ)`，每一层 `f^{(ℓ)}` 是分辨率为 `N_ℓ³` 的**分段常值**密度。
- **完备参数化**：第 0 层（最粗）积分归一化为 1；其余各层要求每个 2×2×2 块积分归一化为 1。这样自由度总数恰等于最细层稠密网格的自由度 `N_{L-1}³ − 1`（文中给出计数公式 (6)），因此**不损失表达能力**。
- **内存压缩**：每层最多分配 B 个 2×2×2 块，用哈希函数 `T_ℓ`（复用 Instant-NGP 哈希编码）平铺到该层所有 bin。由于 3D 表面稀疏，哈希冲突多落在空区域，可通过将粗层 bin 置零来容纳；各层冲突相互独立，概率极低。
- **高效采样**：由粗到细逐层**逆变换采样**（式 (7)），每级对 2×2×2 块做条件采样。
- **端到端可微采样**：只抽一个 `u^(0) ~ U([0,1]³)`，再递归定义 `u^(ℓ) = frac(μ^(ℓ-1) N_{ℓ-1})`（式 (8)）。因所有分布分段常值（bin 内均匀），该构造有效，且保证最终样本对金字塔参数可微。
- **无界场景**：用 L∞ 对称的收缩函数（式 (9)，改进自 mip-NeRF 360，采用 L∞ 而非 L2），收缩因子 `a = 3/4`。

### 2.3 优化与梯度估计

- 损失对 `ξ ∈ {θ, φ}` 的梯度：`∇_ξ L = ∇_I L · ∇_ξ I`；每次迭代用**单次蒙特卡洛**（一组 N 个高斯）估计期望与梯度。
- **关键难点**：`θ` 影响采样分布，其梯度估计器方差决定训练稳定性。
  - 路径估计器（自动微分）虽无偏，但**方差极大**，实践中收敛差。
  - 采用**得分函数估计器 + 控制变量**：
    `∇_θ I = E[ Σ_i (I − I_{−i}) · ∇_θ log p_θ(μ_i) ]`（式 (13)），其中 `I_{−i}` 为剔除第 i 个高斯后的渲染图。因 `I_{−i}` 与 `μ_i` 统计独立且 `E[∇_θ log p_θ] = 0`，估计器**仍无偏**。
  - **计算可行性关键恒等式**：`I − I_{−i} = o_i ∂I/∂o_i`（式 (14)），即该差可直接从自动微分对不透明度的梯度获得，无需渲染 M 次，因此**计算代价与普通自动微分相当，但方差显著更低**。

### 2.4 损失函数

- 式 (15)：`λ₁‖I − I^GT‖₁ + (1−λ₁)·SSIM`，加三项正则：
  - 不透明度 L1（带阈值 τ=0.05，`λ_o=0.05`）；
  - 尺度 L1（`λ_s=0.02`）；
  - 球谐系数 L1（`λ_c=1e-3`，权重 `w` 对 ℓ≥1 为 `0.2ℓ`，ℓ=0 为 0）。
- 参数设置：`λ₁=0.8`。

### 2.5 关键实现细节

- **防御性采样**：对 20% 的样本在映射前加高斯噪声（初始 σ=2e-3，前 20K 迭代线性退火到 0），防止概率密度提前归零而无法恢复。
- **样本取整（Sample Rounding）**：`μ' = (⌊μ N_{L-1}⌋ + 1/2)/N_{L-1}`，把样本吸附到最细层 bin 中心，降低渲染与梯度方差；因使用上述自定义梯度估计器，**不影响梯度**。
- **重复样本剔除**：取整后多个样本落入同一 bin，剔除重复位置，仅渲染唯一高斯集。这同时构成**自然剪枝机制**——模型倾向于在重要区域堆叠概率，唯一图元数随训练自动下降。初始 `N=1.5×10⁷`，并设下界为 3DGS-MCMC 报告的图元数，低于下界则重采样。
- **精化步骤**：概率与属性网格优化完后，采样得到离散高斯，再跑 **5K 步标准梯度优化**微调（实验同时报告有/无精化结果）。
- **属性网格设置**：17 通道多分辨率哈希网格，分三支经小型 MLP 映射到不透明度(1)、颜色(8)、尺度+旋转(8)；尺度参数乘以收缩函数 Jacobian 的逆平方根（参考 NeRF-Casting），以抵消远近图元投影尺寸差异。
- **金字塔设置**：`L=12`，`N₀=2`，`N₁₁=4096`，预算 `B=2¹⁸`（每层最多 `2²¹` 参数）；`p^(0)...p^(6)` 为稠密层，`p^(7)...p^(11)` 使用哈希共享。
- **其他**：视锥剔除、随机背景色 `c_bg ∈ [0, 1/2]³`（评估时用黑色）、场景尺度归一化（相机中心归一化到 `[-1,1]³`）。

---

## 3. 实验设计

### 3.1 数据集与基准

- **mip-NeRF 360**：全部 9 个场景（5 室外 + 4 室内）。
- **Tanks & Temples**：2 个场景（Train、Truck）。
- **Deep Blending**：2 个场景（Dr Johnson、Playroom）。
- 指标：**PSNR ↑ / SSIM ↑ / LPIPS ↓**，按场景与数据集平均报告。

### 3.2 对比方法与初始化

- 基线：**Taming-3DGS**（作为标准 3DGS 的可固定图元预算代理）、**3DGS-MCMC**（代表性 SOTA）。
- 两种初始化：**COLMAP** 与 **随机**（随机基线在相机中心界定的立方体内均匀采样 100K 点，Taming-3DGS 亦按此适配）。
- 迭代预算统一：室外 35K（30K 概率 + 5K 精化），其余 65K（60K + 5K）；若某基线 65K 效果不如 35K，则报告较优值。
- 主要直接对比对象是 **MCMC-Random**（相同随机初始化与训练预算），以确保公平。

### 3.3 消融实验

- 在 mip-NeRF 360 的 **6 个场景**（3 室外 + 3 室内）上消融 5 项设计，并分别在**精化前 / 精化后**报告：无不透明度正则、无尺度正则、无样本取整、无防御性采样、无自定义梯度（改用自动微分），以及完整模型。
- 定性对比：Fig. 4 与补充材料给出 EGS vs MCMC-Random vs GT 的细节对比。

---

## 4. 资源与算力

- 明确说明：**单张 NVIDIA H200 GPU**。
- 训练时长：**35K 迭代约 3.5 小时；65K 迭代约 7.25 小时**。
- 未明确说明：总实验次数对应的总 GPU 小时数、峰值显存占用、推理帧率的具体数值（仅定性称"保留 3DGS 级渲染速度"）。

---

## 5. 实验数量与充分性

- **主表（Tab. 1）**：3 个数据集、13 个场景 × 6 种配置（COLMAP-Taming / COLMAP-MCMC / 随机-Taming / 随机-MCMC / Ours 精化前 / Ours 精化后），共 78 组 PSNR/SSIM/LPIPS 数值。
- **消融（Tab. 2）**：6 场景 × 6 配置 × 2 阶段（精化前/后）= 72 组指标。
- **定性**：1 组主对比图（4 行场景）+ 补充材料多组。
- 评价：
  - **充分性**：覆盖室内/室外、三个标准基准、两种初始化、有/无精化，消融覆盖全部关键组件，属于较充分。
  - **公平性**：统一迭代预算、统一随机初始化流程、统一下界图元数（对齐 MCMC 报告的图元数），并特意把 Taming-3DGS 适配到相同随机初始化，整体设计**较为客观公平**。
  - **可改进点**：未报告训练时间/显存/渲染 FPS 的**定量对比表**；未给出图元数量的定量统计与消融；未包含与更多概率化方法（如 INPC、Lagrangian Hashing）的定量对比；消融仅 6 场景、仅 mip-NeRF 360，未跨数据集验证。

---

## 6. 主要结论与发现

- **随机初始化下的 SOTA**：mip-NeRF 360 平均 PSNR **28.35**（精化后），优于 MCMC-Random（28.10）与 Taming-Random（26.24）；室外平均 25.49 优于所有随机初始化基线。
- **可与 COLMAP 初始化方法竞争**：mip-NeRF 360 平均 28.35 vs COLMAP-MCMC 28.38、COLMAP-Taming 28.30，差距极小；室外平均 25.49 甚至略高于 COLMAP-MCMC 的 25.48；室内 31.92 略低于 32.01。
- **无需 SfM 点云**：仅凭图像监督即可恢复高质量几何与外观，训练流程**无启发式、端到端、跨场景通用**。
- **自定义梯度估计器是决定性因素**：改用自动微分（路径估计器）后 PSNR 从 29.29 跌至 **22.35**（精化前），且训练显著不稳定——证明控制变量设计是方法成立的关键。
- **不透明度正则是第二重要组件**：去掉后 PSNR 降至 26.32，大而不透明的高斯会遮挡其下方信号，导致训练停滞。
- **样本取整**在精化前收益明显（28.85 vs 29.29），精化后差距缩小（29.44 vs 29.52），符合"降低方差主要帮助训练阶段"的预期。
- **防御性采样与尺度正则**带来中等收益，并额外改善训练稳定性。
- **自然剪枝现象**：随着概率向重要区域集中，重复样本剔除自动减少图元数，无需显式剪枝规则。
- **定性发现**：相比 MCMC-Random，EGS 更好重建串灯、远处树木、叶片与草地等细结构，伪影更少。

---

## 7. 优点

- **范式层面的贡献**：把 3DGS 的密度控制问题重构为"对全局归一化体积概率密度的梯度优化"，彻底移除 ADC 的阈值/调度/位置梯度启发式，理念干净、自洽。
- **Hashed Probability Pyramid 设计精巧**：
  - 分段常值多尺度乘积形式，**完备参数化**（自由度不损失）；
  - 哈希块平铺实现**近 4096³ 分辨率而参数量受限**（每层 ≤2²¹）；
  - 支持**逐层逆变换采样**，且通过 `frac()` 递归实现**单随机数、端到端可微**的采样链。
- **梯度估计器的关键洞察**：`I − I_{−i} = o_i ∂I/∂o_i` 使控制变量估计器在**几乎零额外渲染成本**下获得大幅方差下降，且严格无偏；这是论文最具技术含量的部分。
- **优雅的工程细节**：样本取整 + 重复剔除 → 同时降方差与自然剪枝；L∞ 收缩函数与立方网格对称性匹配；尺度乘以收缩 Jacobian 逆平方根。
- **实验说服力**：明确对齐随机初始化与迭代预算，直接对标 MCMC-Random；同时报告精化前后，透明度高；消融覆盖全部关键模块且结论与直觉一致。
- **实际价值**：摆脱对 SfM/COLMAP 初始化的依赖，对 SfM 失败场景（无纹理、重复结构）具有潜在鲁棒性优势。

---

## 8. 不足与局限

- **训练成本高**：作者自述仍**比标准 3DGS 更慢、更占内存**（每步需 `N=1.5×10⁷` 样本采样 + 大量哈希网格查询）；35K 迭代需 3.5 小时、65K 需 7.25 小时（单 H200），与 3DGS 的分钟级训练差距明显。
- **渲染效率未定量验证**："保留 3DGS 级渲染速度"仅定性陈述，文中未给出 FPS、图元数量、显存占用的定量表，缺少对部署可行性的直接证据。
- **依赖精化步骤**：最终最佳结果依赖额外 5K 步标准优化；若把概率模型与精化视为整体，则"完全无启发式"的主张被部分削弱（精化阶段回到了普通离散图元优化）。
- **室内场景略逊**：室内平均 PSNR 31.92 低于 COLMAP-MCMC 的 32.01，说明高分辨率/复杂室内结构下概率采样分辨率仍受限。
- **仍有少量启发式残留**：防御性采样噪声及其退火调度、随机背景色范围、不透明度阈值 τ=0.05、下界重采样阈值等，虽为轻量但仍属人工设定。
- **哈希冲突风险**：金字塔细层依赖冲突假设（表面稀疏），在稠密/半透明体积场景（如烟雾、玻璃、植被密集区）中可能限制表达；论文未做针对性压力测试。
- **实验覆盖偏差**：仅限标准 NVS 基准（mip-NeRF 360 / T&T / DB），未涉及动态场景、大规模无界城市级场景、少视角/稀疏视角、或下游任务（如 SLAM、语义嵌入——与元数据中 "dgs-slam" 的关联仅为间接）。消融仅 6 个场景，统计显著性有限（无方差/多次运行报告）。
- **方法适用性限制**：需要已知相机位姿与相机内参；收缩函数与场景归一化依赖相机中心分布，对极端相机配置（如全景、鱼眼）适配性未知。
- **理论边界**：控制变量估计器依赖 `I_{−i}` 与 `μ_i` 独立，这在单次蒙特卡洛估计（仅一组样本）下的实际偏差/方差权衡仅由消融间接佐证，缺少更严格的分析或不同样本数 M 的敏感性实验。

---

（完）
