---
title: Cross-temporal 3D Gaussian Splatting for Sparse-view Guided Scene Update
title_zh: 面向稀疏视角引导场景更新的跨时相3D高斯溅射
authors: "Zeyuan An, Yanghang Xiao, Zhiying Leng, Frederick W. B. Li, Xiaohui Liang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37217/41179"
tags: ["query:dgs-slam"]
score: 5.0
evidence: 跨时相相机位姿对齐与稀疏视角3DGS场景更新
tldr: 在缺乏密集扫描的真实应用中，跨时间维护一致的3D场景表示十分困难。本文提出跨时相3D高斯溅射框架，利用稀疏图像与已有场景先验分三阶段完成重建与更新：先进行跨时相相机对齐以估计并配准不同时刻的相机位姿，再基于干扰的置信度筛选可靠观测并融合更新高斯表示。方法能够在稀疏视角下高效更新场景，适用于城市规划、灾害评估与历史遗址保护等应用。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 真实场景常缺乏密集扫描，跨时间保持一致的3D场景表示并用稀疏视角更新十分困难。
method: 先做跨时相相机对齐估计并配准位姿，再基于置信度筛选观测并融合更新3D高斯场景表示。
result: 在稀疏图像与已有场景先验条件下实现了高效的跨时相场景重建与更新。
conclusion: 为无密集扫描条件下的场景持续更新提供了可行的高斯溅射框架。
---

## Abstract
Maintaining consistent 3D scene representations over time is a significant challenge in computer vision. 
Updating 3D scenes from sparse-view observations is crucial for various real-world applications, including urban planning, disaster assessment, and historical site preservation, where dense scans are often unavailable or impractical. In this paper, we propose Cross-Temporal 3D Gaussian Splatting (Cross-Temporal 3DGS), a novel framework for efficiently reconstructing and updating 3D scenes across different time periods, using sparse images and previously captured scene priors. 
Our approach comprises three stages: 1) Cross-temporal camera alignment for estimating and aligning camera poses across different timestamps; 2) Interference-based confidence initialization to identify unchanged regions between timestamps, thereby guiding updates; and 3) Progressive cross-temporal optimization, which iteratively integrates historical prior information into the 3D scene to enhance reconstruction quality.
Our method supports non-continuous capture, enabling not only updates using new sparse views to refine existing scenes, but also recovering past scenes from limited data with the help of current captures. Furthermore, we demonstrate the potential of this approach to achieve temporal changes using only sparse images, which can later be reconstructed into detailed 3D representations as needed. Experimental results show significant improvements over baseline methods in reconstruction quality and data efficiency, making this approach a promising solution for scene versioning, cross-temporal digital twins, and long-term spatial documentation.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：真实场景中往往难以获得密集扫描数据，但城市规划、灾害评估、历史遗址保护、数字孪生等应用需要在不同时间点重建、更新和比较三维场景。
- **核心问题**：如何在**非连续捕获、稀疏视角、相机条件不一致**的情况下，利用已有时间点 \(t_0\) 的场景先验，高效更新或恢复另一时间点 \(t_n\) 的三维场景表示。
- **现有方法不足**：
  - 动态 3DGS/4D-GS 类方法通常依赖密集时序观测和运动建模，不适合独立采集的时间点。
  - 变化检测方法多关注局部变化，难以恢复完整场景几何。
  - 场景编辑方法依赖人工标注或语义提示，几何一致性和自动化程度有限。
- **整体含义**：论文提出 **Cross-Temporal 3DGS**，将跨时相相机对齐、置信度区域筛选和渐进优化结合，试图实现“按需重建”的稀疏跨时相场景更新框架。

## 2. 方法论

### 核心思想

- 利用 \(t_0\) 时刻已有的高质量 3DGS 场景和点云作为历史先验。
- 从 \(t_n\) 时刻少量稀疏图像中估计新视角和结构，并将两个时间点统一到同一坐标系。
- 自动识别 \(t_0\) 与 \(t_n\) 之间相对稳定的区域，以高置信先验指导 \(t_n\) 重建，同时让变化区域由新观测驱动优化。
- 通过渐进式置信扩展，逐步把可靠的历史监督纳入训练。

### 关键技术细节

- **阶段一：跨时相相机对齐**
  - 使用 DUSt3R 从 \(t_n\) 的稀疏图像估计相机位姿并生成密集点云 \(P_n\)，并下采样至 \(1/4\) 以提高效率。
  - 将 \(P_n\) 与 \(t_0\) 的 COLMAP 坐标系对齐：通过最小化重投影误差求相似变换 \(S\)，使用 Levenberg–Marquardt 算法优化，并利用二维关键点匹配约束。
  - 对变换后的点云与 COLMAP 点云进一步使用 ICP 精配准，同时将变换应用于相机位姿。
  - 融合点云定义为：
    \[
    P_{\text{fused}} = P_c \cup P_n^{\text{aligned}}
    \]
  - 该阶段假设全局场景布局大体稳定，仅局部内容发生变化。

- **阶段二：基于干扰/扰动的置信度初始化**
  - 从 \(t_0\) 的 3DGS 模型 \(G_0\) 出发，先用 \(t_n\) 稀疏图像进行短暂适应，使与新观测冲突的高斯参数得到调整。
  - 对 \(G_0\) 施加受控扰动，并比较扰动后渲染图与 \(t_n\) 真值图的结构相似性，以判断哪些区域在跨时相后仍稳定。
  - 使用**修改版 SSIM**：去除亮度项并约束对比度项，强调结构相似性，降低光照和对比度变化的影响。
  - 将图像划分为 \(16\times16\) patch，修改版 SSIM 超过阈值 \(\tau=0.8\) 的区域视为高置信区域。
  - 使用 SSIM 类结构指标而非直接像素损失，目的是避免“颜色相似但在 \(t_n\) 已缺失”的区域被误更新。

- **阶段三：渐进跨时相优化**
  - 使用融合点云 \(P_{\text{fused}}\) 初始化 \(t_n\) 的 3DGS 模型 \(G_n\)，为稀疏视角重建提供几何约束；融合点云作为初始化先验，随优化推进逐渐淡出。
  - 初步训练损失结合光度一致性与置信度加权：
    \[
    L_{\text{init}}=\sum_p c_p\left[\sum_{k\in p}\|I_{\text{render},k}-I_{t_n,k}\|_1+
    \left(1-\text{SSIM}(I_{\text{render},p},I_{t_n,p})\right)\right]
    \]
    其中 \(c_p\) 为 patch 置信度。
  - **迭代置信扩展**：对 \(t_0\) 每个视角，用当前 \(G_n\) 渲染并与 \(t_0\) 真值图比较，采用更细的 \(32\times32\) patch 和更严格阈值 \(\tau_{\text{iter}}=0.92\)，每 108 epochs 更新一次置信图。
  - 高置信 patch 对应区域逐步加入监督集，形成“更好重建—更高置信—更多监督”的正反馈。
  - 终止条件：最多 7000 次迭代，或置信图覆盖变化低于 2%。
  - 最终静态区域由 \(t_0\) 高置信先验固定或约束，动态区域由 \(t_n\) 稀疏视图优化。

## 3. 实验设计

### 数据集 / 场景

- 论文构建了新的跨时相场景更新数据集，包含：
  - 1 个虚拟场景；
  - 4 个真实场景：City、Airpods、Cup、Keyboard、Tower。
- 每个场景：
  - \(t_0\)：100 张图像及对应相机位姿；
  - \(t_n\)：12 张图像；
  - 图像分辨率：1920×1080；
  - 提供 \(t_0\) 预训练 7000 epochs 的 3DGS 模型。
- 更新阶段使用 8 个稀疏训练视角和 4 个测试视角。
- 场景包含物体添加、移除和修改等变化。

### Benchmark 与评价指标

- 使用自建跨时相数据集作为 benchmark。
- 评价指标：
  - PSNR：图像重建质量；
  - SSIM：结构相似性；
  - LPIPS：感知相似性；
  - Time/s：训练时间消耗。

### 对比方法

- **Baseline**：直接 3DGS，仅使用 \(t_n\) 稀疏视图从头训练，不使用 \(t_0\) 图像先验；论文称其作为无场景先验的强下界。
- **InstantSplat**：近期稀疏视角 3DGS 重建方法。
- **GaussianEditor**：3DGS 场景编辑方法，论文通过提供文本提示将其适配到跨时相更新任务。
- **Ours**：Cross-Temporal 3DGS。

### 主要定量结果

- 表 1 平均结果：
  - Baseline：PSNR 15.87，SSIM 0.683，LPIPS 0.447，Time 160.55 s；
  - InstantSplat：PSNR 16.18，SSIM 0.580，LPIPS 0.534，Time 405.66 s；
  - GaussianEditor：PSNR 12.16，SSIM 0.554，LPIPS 0.714，Time 501.60 s；
  - Ours：PSNR 23.89，SSIM 0.8641，LPIPS 0.2394，Time 310.00 s。
- 论文报告相对直接 3DGS 基线 PSNR 提升超过 7 dB，并在 SSIM、LPIPS 上明显改善。

## 4. 资源与算力

- 论文明确说明所有实验在**单张 NVIDIA RTX A5000 GPU** 上完成。
- 训练相关设置：
  - \(t_0\) 预训练 3DGS 模型：7000 steps；
  - 置信度初始化前适应阶段：500 optimization steps；
  - 完整跨时相优化最多 7000 iterations；
  - 置信图每 108 epochs 细化一次；
  - 方法运行时间约 310 秒/场景更新。
- 未明确说明 CPU、内存、存储、总实验时长、能耗或多卡配置。

## 5. 实验数量与充分性

- **实验组数**：
  - 1 组主定量对比，覆盖 5 个场景的平均结果；
  - 定性对比图，展示 Airpods、Tower 等场景在训练视角和测试视角下的效果；
  - 3 组消融实验：
    1. 跨时相相机对齐消融：2 个变体；
    2. 置信度初始化与渐进优化消融：2 个变体；
    3. 稀疏视角数量与分布消融：4/6/8 个视角 × 集中/均匀两种布局，共 6 种设置。
- **充分性评价**：
  - 对论文提出的三个核心模块均做了消融，且覆盖了视角数量和空间分布，整体较系统。
  - 但数据集规模较小：仅 5 个场景，且每场景 \(t_n\) 只有 12 张图像、4 个测试视角。
  - 未报告多随机种子、误差棒或统计显著性检验。
  - GaussianEditor 是为适配任务而使用文本提示，和本文自动更新流程的任务设定并不完全对等，比较公平性存在讨论空间。
  - 定性结果数量有限，且图注中的场景数量与列出的场景名称表述不完全一致。

## 6. 主要结论与发现

- Cross-Temporal 3DGS 能从稀疏 \(t_n\) 图像和 \(t_0\) 历史先验中有效更新三维场景，在 PSNR、SSIM、LPIPS 上显著优于直接 3DGS、InstantSplat 和适配后的 GaussianEditor。
- 跨时相相机对齐，尤其是粗配准后的 ICP 精配准，对几何一致性至关重要。
- 置信度初始化与渐进置信扩展均有效：去掉置信度估计或固定置信图都会降低重建质量。
- 视角数量增加会提升质量，但超过 6 个视角后收益递减；均匀分布的视角通常优于集中分布，尤其在 LPIPS 上更明显。
- 方法在仅 4 个均匀稀疏视角下仍保持一定竞争力，显示较好的极端稀疏鲁棒性。
- 运行时间约 310 秒，慢于直接 3DGS 基线，但快于 InstantSplat 和 GaussianEditor，在质量与效率之间取得折中。
- 方法支持非连续捕获，可用于场景更新、历史场景恢复、场景版本管理和长期空间记录等场景。

## 7. 优点

- **问题定位清晰**：针对稀疏、非连续、跨时相场景更新这一实际缺口，提出统一 3DGS 框架。
- **无需密集时序和显式运动建模**：不同于 4D-GS 等动态重建方法，适合独立采集的时间点。
- **自动置信度机制**：不依赖人工标注或稠密光流，通过扰动和修改版 SSIM 自动识别稳定区域。
- **几何先验利用充分**：结合 DUSt3R 点云、COLMAP 点云、相似变换和 ICP 精配准，为稀疏重建提供较强几何约束。
- **渐进式优化设计合理**：先高置信静态区域、后扩展可靠监督，有助于缓解稀疏视角下的漂浮物和针状伪影。
- **实验消融较系统**：覆盖相机对齐、置信度初始化、渐进优化、视角数量和分布等关键因素。
- **数据效率较高**：在 4–8 个稀疏视角下仍能取得较好结果，具有实际部署潜力。
- **应用导向明确**：面向数字孪生、灾害评估、文化遗产保护等长期空间文档场景。

## 8. 不足与局限

- **极端稀疏下的位姿可靠性**：DUSt3R 在图像重叠少、弱纹理或极端稀疏条件下可能产生不可靠位姿，并将误差传播到初始化和优化阶段。
- **全局布局稳定假设**：方法假设全局场景布局基本不变，对大规模形变、严重结构变化或剧烈几何变化处理能力有限。
- **数据集规模有限**：仅 1 个虚拟场景和 4 个真实场景，且 \(t_n\) 每场景仅 12 张图像、4 个测试视角，外部泛化能力仍需验证。
- **统计严谨性不足**：未报告多随机种子、方差、置信区间或显著性检验，结果稳定性证据有限。
- **对比公平性可讨论**：GaussianEditor 需人工文本提示适配，且其原始任务并非跨时相重建；InstantSplat 与本文在输入先验和初始化设置上也不完全一致。
- **超参数依赖**：置信度阈值 \(\tau=0.8\)、\(\tau_{\text{iter}}=0.92\)、patch 大小、适应步数等为手工设定，缺少敏感性分析。
- **运行效率仍有限**：虽优于部分基线，但约 310 秒的更新耗时仍高于直接 3DGS 基线，实时性不足。
- **动态区域监督仍稀疏**：变化区域主要依赖 \(t_n\) 的少量视图优化，在遮挡或视角覆盖不足时可能细节不完整。
- **基准为自建**：缺少在公开跨时相数据集上的横向验证，结论的通用性仍需进一步检验。

（完）
