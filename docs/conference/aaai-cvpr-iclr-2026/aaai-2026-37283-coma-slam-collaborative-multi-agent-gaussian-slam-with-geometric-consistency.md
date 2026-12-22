---
title: "CoMA-SLAM: Collaborative Multi-Agent Gaussian SLAM with Geometric Consistency"
title_zh: CoMA-SLAM：具几何一致性的协同多智能体高斯SLAM
authors: "Lin Chen, Yongxin Su, Jvboxi Wang, Pengcheng Han, Zhenyu Xia, Shuhui Bu, Kun Li, Boni Hu, Shengqi Meng, Guangming Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37283/41245"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 分布式多智能体高斯溅射SLAM，兼顾跟踪精度与几何一致性
tldr: 高斯场景表征在跟踪与建图上已取得显著进展，但多数方法局限于单智能体，现有多智能体方案又依赖集中式架构，难以应对通信带宽约束，且3D高斯溅射的深度歧义影响几何一致性。本文提出首个分布式多智能体高斯SLAM框架CoMA-SLAM，采用2D高斯面元与鲁棒初始化策略，在高效管理通信带宽的同时可随智能体数量动态扩展。实验表明该方法显著提升跟踪精度与几何一致性，为协同高斯SLAM提供了可行方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有高斯SLAM多为单智能体，多智能体方案依赖集中式架构且深度歧义导致几何一致性差。
method: 提出分布式多智能体高斯SLAM框架，结合2D高斯面元与鲁棒初始化策略管理带宽并动态扩展。
result: 在受限通信带宽下提升了跟踪精度与几何一致性，并支持多智能体动态扩展。
conclusion: 首次将高斯SLAM拓展至分布式多智能体协同场景，为协同建图提供新框架。
---

## Abstract
Although Gaussian scene representation has achieved remarkable success in tracking and mapping, most existing methods are confined to single-agent systems. Current multi-agent solutions typically rely on centralized architectures, which struggle to account for communication bandwidth constraints. Furthermore, the inherent depth ambiguity of 3D Gaussian splatting poses notable challenges in maintaining geometric consistency. To address these challenges, we introduce CoMA-SLAM, the first distributed multi-agent Gaussian SLAM framework. By leveraging 2D Gaussian surfels and robust initialization strategy, CoMA-SLAM enhances tracking accuracy and geometry consistency. It efficiently manages communication bandwidth while dynamically scaling with the number of agents. Through the integration of intra- and inter-loop closure, distributed keyframe optimization and submap centric update, our framework ensures global consistency and robustly alignment. Synthetic and real-world experiments demonstrate that CoMA-SLAM outperforms state-of-the-art methods in pose accuracy, rendering fidelity, and geometric consistency while maintaining competitive efficiency across distributed multi-agent systems. Notably, by avoiding data transmission to a centralized server, our method reduces communication bandwidth by 99.8% compared to centralized approaches.

---

## 论文详细总结（自动生成）

# CoMA-SLAM 论文中文总结

## 1. 核心问题与整体含义

- **研究背景**：视觉 SLAM 正从稀疏地图走向支持新视角合成（NVS）的稠密表征，应用于 AR/VR、数字孪生、沉浸式远程呈现等。但 NeRF 类方法优化慢，3DGS 类方法虽渲染快，却存在深度歧义、几何畸变和新视角不一致问题。
- **多智能体场景的放大挑战**：将建图任务分布到多个智能体可加快覆盖与协同定位，但全局一致性、地图精确合并、通信带宽和可扩展性仍是难点。
- **现有方法不足**：
  - CP-SLAM 基于神经表征，速度慢、真实数据渲染差、可扩展性有限。
  - MAGiC-SLAM 是集中式 3D 高斯多智能体系统，依赖高带宽服务器，且几何一致性和深度伪影问题影响跟踪。
- **论文整体含义**：提出 **CoMA-SLAM**，首个**分布式多智能体高斯 SLAM**框架，目标是在通信受限条件下同时实现高精度跟踪、高保真渲染和几何一致性，并可随智能体数量动态扩展。

## 2. 方法论

### 2.1 核心思想

- 每个智能体独立执行局部跟踪与建图，通过分布式回环检测、分布式位姿图优化（DPGO）和子图中心更新实现全局一致性。
- 使用 **2D Gaussian Surfels** 替代 3D 高斯，使高斯基元贴合场景表面，提升表面建模、深度渲染和几何一致性。
- 通过轻量通信只交换必要特征、位姿和压缩深度，避免向中心服务器传输原始数据。

### 2.2 关键技术细节

- **2D 高斯面元场景表示**：
  - 每个 surfel 由中心 \(\mu_i\)、几何协方差 \(\Sigma_i=R_iS_i\)（第三维尺度为 0）、不透明度 \(o_i\) 和颜色 \(c_i\) 定义。
  - 相机由内参和 SE(3) 位姿表示。
  - 渲染时沿射线与 surfel 求交，按不透明度进行 alpha 混合，输出颜色、深度和累积不透明度；使用 \(D/A\) 归一化深度，缓解低不透明度导致的深度低估。

- **跟踪**：
  - 先进行帧到帧多尺度密集配准，最小化几何和光度误差，得到初始相对位姿。
  - 再进行帧到模型优化，最小化渲染颜色与深度的 L1 损失，并使用深度掩码和不透明度掩码排除遮挡、动态物体及未建模区域。

- **自适应高斯增长**：
  - 在 alpha 混合过程中检查渲染深度附近是否已有高斯；若没有，或像素不透明度低于阈值 \(\tau_{\text{opacity}}\)，则反投影添加新 surfel。
  - 该策略减少冗余高斯基元，提升渲染效率并保持几何精度。

- **表面拟合初始化**：
  - 根据深度图和局部表面法线确定初始尺度和朝向：
    - 尺度由深度与焦距决定，第三维为 0；
    - 法线由深度梯度叉积计算；
    - 旋转矩阵由切平面基向量和法线构成。
  - 使 surfel 初始即贴合场景表面，减少额外朝向优化并改善深度渲染。

- **关键帧与子图建图**：
  - 每个智能体维护局部子图，超过大小阈值时触发新关键帧并重置子图。
  - 每 \(N_{\text{opt}}=5\) 帧进行一次建图优化，损失为颜色损失（L1+SSIM）加深度 L1 损失。

- **分布式回环与位姿图优化**：
  - **智能体内回环**：使用 DinoV2 提取特征、FAISS 检索，计算余弦相似度；通过时间过滤和多帧验证筛选回环；对候选子图首帧的彩色点云进行 FPFH+RANSAC 粗配准，再做几何与光度精配准；最后进行位姿图优化。
  - **智能体间回环**：智能体自动发现并交换关键帧特征，确认回环后才传输压缩深度；采用“相对到全局”配准：先优化智能体间相对变换 \(\hat T_{st}\)，再作为初值构建全局位姿图并联合优化。
  - **子图中心更新**：全局优化后计算每个子图的校正变换，直接作用于相机位姿和 Gaussian Surfels 的均值与协方差旋转，避免昂贵的稠密点云重优化。

- **轻量通信与深度压缩**：
  - 深度图从 16-bit 量化到 12-bit，分 \(8\times8\) 块选择最优预测器，残差经 zigzag 扫描、游程编码和 Zstd 熵编码。
  - 1200×680 深度图压缩至约 100KB，约为原始 1.6MB 的 1/16；运行时平均通信量约 2.2KB/帧。

## 3. 实验设计

- **数据集/场景**：
  - **ReplicaMultiagent**：合成数据集，包含 Office-0、Apt-0、Apt-1、Apt-2 四个场景，每个场景两个智能体。
  - **AriaMultiagent**：真实世界 Aria 室内记录，包含 Room0、Room1 两个环境，模拟三个并发智能体。
- **Benchmark 与指标**：
  - 跟踪精度：ATE RMSE（cm）。
  - 渲染质量：PSNR、SSIM、LPIPS。
  - 几何精度：渲染深度与真值深度的 L1 误差。
  - 效率：建图/跟踪每帧耗时、场景表示内存、每帧通信量。
- **对比方法**：
  - 跟踪：CCM-SLAM、Swarm-SLAM、CP-SLAM、MAGiC-SLAM，以及自身无回环版本。
  - 渲染：CP-SLAM、MAGiC-SLAM 与本文方法。
  - 消融：2DGS vs 3DGS、表面拟合初始化、回环、自适应高斯增长。
- **评估方式**：
  - 跟踪在完整多智能体序列上评估。
  - 渲染在 ReplicaMultiagent 上评估训练视图，在 AriaMultiagent 上合并全局地图后评估新视角合成。
  - 运行时、内存和通信在 ReplicaMultiagent Office-0 上比较。

## 4. 资源与算力

- 论文说明实验在配备 **NVIDIA RTX 4090 GPU** 和 **Intel Core i9-12900KF CPU** 的工作站上完成。
- **未明确说明**：GPU 数量、训练/运行总时长、能耗、是否多次重复实验及随机种子等。因此无法从文中准确估算总计算成本。
- 代码已开源：`https://github.com/npu-chenlin/CoMA-SLAM`。

## 5. 实验数量与充分性

- **实验规模**：
  - 跟踪对比覆盖 2 个数据集、共 6 个多智能体序列，并分智能体报告结果。
  - 渲染对比包括 ReplicaMultiagent 4 个序列的训练视图和 AriaMultiagent 2 个序列的新视角。
  - 包含运行时/内存/通信对比 1 组。
  - 消融实验包括 3 组关键组件消融和 1 组自适应增长对比。
  - 总体约为十余组定量实验，覆盖合成与真实、多智能体跟踪、渲染、几何、效率和消融。
- **充分性**：
  - 覆盖较全面，既有 SOTA 对比，也有组件消融；同时报告跟踪、渲染、深度、内存和通信，能支撑核心主张。
  - 合成与真实数据结合，增强了结论可信度。
- **客观性与公平性注意点**：
  - 部分基线在部分序列上无效或不支持（表中以 ✗ 或“-”表示），并非所有方法都能全序列对比。
  - 渲染表 3 的 Aria 新视角仅对比 MAGiC-SLAM，基线数量较少。
  - 消融主要在 Office-0 单一场景完成，跨场景泛化性验证有限。
  - 未报告多次运行方差、置信区间或失败率；单智能体补充结果放在附录，正文未展开。
  - 分布式方法与集中式方法的通信/内存比较具有架构差异，需结合部署条件理解。

## 6. 主要结论与发现

- CoMA-SLAM 在跟踪精度上总体优于现有多智能体 SLAM：
  - ReplicaMultiagent 上 Office-0 平均 ATE 约 **0.10cm**，Apt-0 约 **0.16cm**，Apt-1 约 **0.27cm**。
  - AriaMultiagent 两个环境平均 ATE 均约 **0.38cm**，显著低于 MAGiC-SLAM 的 1.15cm 和 0.65cm。
- 渲染与几何精度提升明显：
  - ReplicaMultiagent 平均 PSNR **38.38dB** vs MAGiC-SLAM **34.26dB**；Depth L1 **0.48cm** vs **1.30cm**。
  - AriaMultiagent 新视角 PSNR **23.60dB** vs **22.61dB**；Depth L1 **2.8cm** vs **3.15cm**。
- 通信效率突出：分布式设计下平均约 **2.2KB/帧**，相比集中式方案约 **1.7MB/帧**，论文称通信带宽降低 **99.8%**。
- 内存占用降低约 **15.4%**（47.4MB vs 54.6MB），但每帧建图和跟踪耗时略高于 MAGiC-SLAM（0.36s/0.16s vs 0.31s/0.10s）。
- 消融表明：
  - 2D surfel 相比 3D 高斯显著改善 ATE（0.24→0.10cm）。
  - 表面拟合初始化改善跟踪和渲染（ATE 0.18→0.10cm）。
  - 回环将单智能体平均 ATE 从 0.21cm 降至 0.10cm。
  - 自适应增长在保持/略提升 PSNR 的同时将高斯基元数从 1.05M 降至 0.71M，减少约 32%。

## 7. 优点

- **首创性**：首个分布式多智能体 Gaussian SLAM 框架，区别于集中式 CP-SLAM、MAGiC-SLAM。
- **几何一致性设计**：2D Gaussian Surfels + 射线求交 + 表面拟合初始化，针对 3DGS 深度歧义和几何畸变问题。
- **高效地图管理**：自适应高斯增长和子图策略减少冗余基元与内存占用。
- **分布式全局一致性**：智能体内/间回环、相对到全局配准、DPGO 和子图中心更新形成较完整的分布式优化链路。
- **通信友好**：只传特征、位姿和压缩深度，深度压缩比高，适合带宽受限的多机器人场景。
- **实验较全面**：合成与真实数据、跟踪/渲染/深度/效率/消融均有覆盖，且开源代码。
- **可扩展性**：不依赖中心服务器，理论上可随智能体数量扩展，避免集中式瓶颈。

## 8. 不足与局限

- **渲染效率限制**：论文承认 2D Gaussian Surfels 的渲染效率低于 3D 高斯渲染器，即使减少基元数量，帧率仍可能受限。
- **实时性未充分证明**：每帧建图/跟踪耗时高于 MAGiC-SLAM，论文未给出实际帧率或在线运行的长时稳定性。
- **实验覆盖有限**：
  - 真实世界仅 AriaMultiagent 两个室内环境；新视角渲染仅对比 MAGiC-SLAM。
  - 消融主要在 Office-0 单一场景完成。
  - 未专门评估动态场景、大规模室外场景、通信丢包/带宽波动、不同智能体数量扩展实验。
- **依赖 RGB-D 与深度质量**：方法依赖 RGB-D 输入和深度图初始化/压缩；深度噪声、缺失或有损压缩对跟踪和配准的影响未系统量化。
- **通信假设较理想**：自动发现和特征交换假设局域网可用；未报告通信延迟、丢包、异构网络下的鲁棒性。
- **公平性风险**：部分基线在部分序列失败或不支持，集中式与分布式架构的通信/内存对比需谨慎解读；未报告多次运行统计显著性。
- **算力信息不完整**：仅说明单工作站配置，未给出 GPU 数量、训练时长、总能耗，复现成本不易精确估计。
- **应用限制**：当前面向室内多智能体协同建图与 NVS，距离大规模、长时、异构机器人部署仍需验证。

（完）
