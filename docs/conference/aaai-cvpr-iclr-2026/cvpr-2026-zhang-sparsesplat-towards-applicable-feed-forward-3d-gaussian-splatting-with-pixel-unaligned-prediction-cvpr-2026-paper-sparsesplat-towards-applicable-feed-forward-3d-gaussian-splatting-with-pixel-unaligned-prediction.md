---
title: "SparseSplat: Towards Applicable Feed-Forward 3D Gaussian Splatting with Pixel-Unaligned Prediction"
title_zh: SparseSplat：面向像素非对齐预测的可用前馈式3D高斯溅射
authors: "Zhang, Zicheng, Meng, Xiangting, Wu, Ke, Ding, Wenchao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_SparseSplat_Towards_Applicable_Feed-Forward_3D_Gaussian_Splatting_with_Pixel-Unaligned_Prediction_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 前馈式3D高斯溅射生成紧凑地图，面向下游重建，不含SLAM跟踪
tldr: 现有前馈式3D高斯溅射方法生成的地图空间分布均匀、冗余度高，难以融入下游重建任务。本文提出SparseSplat，利用基于熵的概率采样按局部信息丰富度自适应调整高斯密度，在纹理稀疏区域放置大而稀疏的高斯、在信息丰富区域放置小而密集的高斯，并设计专用点云网络。实验表明该方法在保持渲染质量的同时得到高度紧凑的3DGS地图，为可用的前馈高斯溅射奠定基础。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1197, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1197, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1197, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1197, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1197, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 2975, \"height\": 2475}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 1197, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 942, \"height\": 379}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 601, \"height\": 386}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 626, \"height\": 434}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 643, \"height\": 474}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 586, \"height\": 361}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 438, \"height\": 274}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 958, \"height\": 930}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 595, \"height\": 292}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 688, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 688, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 688, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 688, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 4, \"index\": 20, \"width\": 687, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 688, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 687, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 687, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 4, \"index\": 24, \"width\": 644, \"height\": 387}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 645, \"height\": 387}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 645, \"height\": 386}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 4, \"index\": 27, \"width\": 1460, \"height\": 836}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-sparsesplat-towards-applicable-feed-forward-3d-gaussian-splatting-with-pixel-unaligned-prediction-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 3848, \"height\": 1906}]"
motivation: 前馈式3D高斯溅射生成的高斯地图分布均匀且高度冗余，限制了其在下游重建任务中的应用。
method: 提出基于熵的概率采样策略自适应调整高斯密度，并设计专用点云网络实现像素非对齐预测。
result: 在保持渲染质量的前提下生成高度紧凑、结构感知的3D高斯地图。
conclusion: 为前馈式3D高斯溅射走向实际可用与下游集成提供了紧凑表征方案。
---

## Abstract
Recent progress in feed-forward 3D Gaussian Splatting (3DGS) has notably improved rendering quality. However, the spatially uniform and highly redundant 3DGS map generated by previous feed-forward 3DGS methods limits their integration into downstream reconstruction tasks. We propose SparseSplat, the first feed-forward 3DGS model that adaptively adjusts Gaussian density according to scene structure and information richness of local regions, yielding highly compact 3DGS maps. To achieve this, we propose entropy-based probabilistic sampling, generating large, sparse Gaussians in textureless areas and assigning small, dense Gaussians to regions with rich information. Additionally, we designed a specialized point cloud network that efficiently encodes local context and decodes it into 3DGS attributes, addressing the receptive field mismatch between the general 3DGS optimization pipeline and feed-forward models. Extensive experimental results demonstrate that SparseSplat can achieve state-of-the-art rendering quality with only 22% of the Gaussians and maintain reasonable rendering quality with only 1.5% of the Gaussians.

---

## 论文详细总结（自动生成）

# SparseSplat 论文中文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：前馈式 3D Gaussian Splatting（3DGS）能够从带位姿的多视图图像中单次前向生成 3DGS 场景，适合 SLAM、AR/VR、机器人等下游任务。
- **核心问题**：现有前馈式 3DGS 多采用“像素对齐”范式，即每个输入像素预测一个高斯，导致 3DGS 地图空间分布均匀、高度冗余；在纹理稀疏区域仍分配大量高斯，内存与计算开销大，难以集成到资源受限的下游重建任务。
- **已有缓解方案的不足**：
  - 体素化方法（AnySplat、VolSplat）仍依赖刚性网格；
  - 后处理剪枝/合并方法（GGN、Long-LRM）只是清理冗余，而非从源头避免冗余。
- **作者指出的两个根本设计缺陷**：
  1. **分布不匹配**：像素/体素等刚性均匀结构与经典 3DGS 优化得到的内容自适应非均匀分布不一致；
  2. **感受野不匹配**：前馈模型用大感受野骨干提取全局上下文，却从单像素特征回归高斯属性，与 3DGS 优化的局部性不一致。
- **整体含义**：论文提出 SparseSplat，目标是生成“稀疏、紧凑、内容自适应”的前馈 3DGS 表示，在保持渲染质量的同时显著减少高斯数量，使前馈 3DGS 更适用于下游任务。

## 2. 方法论

### 2.1 核心思想

- 放弃“一像素一高斯”的像素对齐范式，改为**基于局部信息丰富度的概率采样**，只在高信息区域密集采样，在低纹理区域稀疏采样。
- 用 **3D 局部邻域预测**替代单像素属性回归，使预测器的感受野与经典 3DGS 优化的局部性对齐。
- 方法整体是“骨干无关”的：不提出新骨干，而是改变特征与深度的使用方式。

### 2.2 整体流程

1. **特征与深度提取**：使用冻结的 DepthSplat 预训练骨干，从多视图图像生成 2D 特征图 \(F\) 和深度图 \(D\)。
2. **自适应图元采样**：计算局部熵图，转为概率图，随机采样稀疏像素，再结合深度和相机参数反投影为稀疏 3D anchor 点云。
3. **3D 局部属性预测**：对每个 anchor 查询 3D KNN 邻域，提取中心点与邻居的几何特征和图像特征，经注意力聚合后回归完整高斯属性。
4. **渲染与监督**：用标准可微高斯渲染器渲染，仅使用 RGB 监督训练。

### 2.3 关键技术细节

- **信息丰富度估计**：
  - 对输入灰度图在每个 \(N\times N\) 局部窗口内计算 Shannon 熵：
    \[
    E(u,v)=-\sum_{i=0}^{L-1}p_i\log p_i
    \]
    其中 \(L\) 为灰度级数，\(p_i\) 为窗口内灰度直方图概率。
  - 高熵对应高频、纹理丰富区域；低熵对应平坦区域。
- **概率采样与反投影**：
  - 将熵图按理论最大值 \(\log L\) 归一化，并乘以温度参数 \(\tau\)：
    \[
    P_\tau(u,v)=\mathrm{clip}\left(\tau\cdot \frac{E(u,v)}{\log L},0,1\right)
    \]
  - 对每个像素生成随机数 \(r\sim U(0,1)\)，若 \(r<P_\tau(u,v)\) 则采样该像素。
  - \(\tau\) 是控制稀疏度的直观旋钮：\(\tau\) 越大，点云越密；\(\tau\) 越小，表示越稀疏。
  - 采样像素利用预测深度和相机参数反投影为 3D anchor 点云。
- **3D 局部属性预测器**：
  - 对每个 anchor 点，用 FAISS 在 3D 空间查询 \(K\) 个最近邻。
  - 对中心点和邻居分别提取：
    - 几何特征 \(g\)：xyz 坐标、表面法线、视线方向等；
    - 图像特征 \(v\)：来自骨干特征图。
  - 分别经可学习投影 \(\phi_g,\phi_v\) 后拼接：
    \[
    f=[\phi_g(g);\phi_v(v)]
    \]
  - 形成局部邻域特征集合，使用 **geo-aware attention** 聚合邻居信息，再由轻量 MLP 回归高斯属性：
    \[
    \{\alpha,s,q,c\}=\mathrm{MLP}_\theta(\tilde f_i)
    \]
    其中 \(\alpha\) 为不透明度，\(s\) 为 3D 尺度，\(q\) 为旋转四元数，\(c\) 为球谐系数。
- **训练目标**：
  - 仅 RGB 监督，损失为 MSE 与 LPIPS 的加权和：
    \[
    L=(1-\lambda)L_{\mathrm{MSE}}+\lambda L_{\mathrm{LPIPS}}
    \]
  - 深度由冻结骨干提供，训练重点为渲染质量。
- **默认设置**：熵窗口 \(N=7\)，KNN 邻居数 \(K=20\)。

## 3. 实验设计

- **数据集**：
  - **DL3DV**：主实验数据集，使用前 6000 个场景训练，官方 140 个场景测试；训练/测试严格分离。使用 \(270\times480\) 版本，训练与评估缩放到 \(256\times448\)。
  - **Replica**：跨数据集泛化测试，28 个场景全部仅用于测试；作者称此前未被用于训练前馈 3DGS。
- **评价指标**：
  - 新视角合成质量：PSNR、SSIM、LPIPS；
  - 效率：推理时间、3D 高斯数量（Gaussian Map size）。
- **对比方法**：
  - 像素对齐：MVSplat、DepthSplat；
  - 后处理：GGN、Long-LRM；
  - 体素化：AnySplat；
  - 其中 DepthSplat、AnySplat 使用官方 DL3DV 预训练权重；其余方法在 DL3DV 训练集上按原配置重训。
- **主要定量结果**：
  - DL3DV 上，SparseSplat-150k 达到 PSNR 24.20、SSIM 0.817、LPIPS 0.168，高斯数 150k，推理时间 0.398s；DepthSplat 为 PSNR 24.17、SSIM 0.816、LPIPS 0.152、688k、0.128s。
  - SparseSplat 在 100k/40k/10k 设置下分别达到 PSNR 23.95/22.65/21.29，体现稀疏条件下的渐进退化。
  - Replica 跨数据集：SparseSplat-150k PSNR 26.64、SSIM 0.846、LPIPS 0.180；DepthSplat 26.47、0.836、0.175；MVSplat 19.13、0.628、0.423。
- **定性分析**：
  - 展示 5 个 DL3DV 测试场景的渲染对比；
  - 椭圆渲染显示 SparseSplat 能按场景内容自适应分配高斯密度；
  - 在 6d81c 建筑场景中，对骨干深度误差表现得更鲁棒。
- **消融实验**：
  - 采样策略：Entropy vs. Random vs. Laplacian；
  - KNN 的 \(K\) 值：0、5、10、20、30；
  - 预测头：Graph-Conv、MLP、Max Pooling、Geo-aware Attention。
  - 消融模型统一训练 30k steps，并在 40k 高斯设置下评估。

## 4. 资源与算力

- 训练使用 **4 张 NVIDIA A100（80GB）GPU**。
- 最终主实验模型训练约 **48 小时**。
- 软件环境：PyTorch 2.4.1、CUDA 12.4。
- 优化器：Adam + cosine 学习率调度；batch size 为 2，学习率 \(2\times10^{-4}\)。
- 消融实验同样在 4 张 A100 上训练，但仅训练 30k steps。
- 论文未明确报告推理阶段显存占用、训练总 GPU 小时数、不同模型规模的具体训练成本等细节。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验：DL3DV 上多个稀疏操作点（150k、100k、40k、10k）与 5 类基线对比；
  - 跨数据集：Replica 上与 MVSplat、DepthSplat 对比；
  - 定性：5 个 DL3DV 场景；
  - 消融：采样策略 3 组、KNN 的 \(K\) 值 5 组、预测头 4 组。
- **充分性评价**：
  - 覆盖了渲染质量、表示紧凑度、推理时间、跨数据集泛化和关键模块消融，整体较完整。
  - 消融实验验证了熵采样优于随机/拉普拉斯采样，KNN 邻域和 geo-aware attention 有效。
  - 但仅使用 DL3DV 和 Replica 两个数据集，场景覆盖仍有限；Replica 只做测试，未做跨域训练对比。
  - 未报告多次随机种子、误差棒或统计显著性；消融训练步数较短，可能不能完全代表最终模型表现。
  - 与 AnySplat 的对比存在设置差异：AnySplat 使用自估计位姿且输入分辨率需为 14 的倍数，采用 \(252\times448\)，公平性受限；作者也说明其难以改为使用真值位姿。
  - GGN、Long-LRM 为重新训练，DepthSplat、AnySplat 为官方权重，训练配置不完全一致。
  - 论文提到 VolSplat 但主表未纳入对比。

## 6. 主要结论与发现

- SparseSplat 能以 **约 22% 的高斯数量**（150k vs. 688k）达到与 DepthSplat 相当甚至略优的 PSNR/SSIM，同时保持有竞争力的渲染质量。
- 在仅使用 **约 1.5% 高斯**（10k）时仍能保持合理渲染质量，PSNR 为 21.29，体现稀疏条件下的渐进退化能力。
- 熵采样比随机采样和拉普拉斯边缘采样更有效地指导稀疏高斯分配。
- 3D KNN 邻域信息对属性预测至关重要：\(K=0\) 时性能明显下降，\(K=20\) 后收益递减。
- Geo-aware attention 显著优于 Graph-Conv、MLP 和 Max Pooling；Max Pooling 在训练中失败。
- 3D 局部预测器使模型对骨干深度估计误差更鲁棒，尤其在天空-建筑边界等深度错误区域。
- 方法可通过 \(\tau\) 在单一模型内灵活调节高斯数量，适应不同下游任务对内存和质量的权衡。

## 7. 优点

- **问题定位清晰**：明确指出“分布不匹配”和“感受野不匹配”两个根本问题，而非仅做后处理剪枝。
- **方法简洁有效**：用 Shannon 熵作为信息丰富度度量，概率采样直接生成内容自适应的稀疏 anchor，避免刚性像素/体素网格。
- **稀疏度可控**：温度参数 \(\tau\) 提供直观的质量-内存权衡，单一模型可覆盖 10k 到 150k 多个操作点。
- **局部预测设计合理**：3D KNN + geo-aware attention 与 3DGS 局部优化特性对齐，且消融验证有效。
- **骨干无关**：冻结 DepthSplat 骨干，便于未来直接受益于更强多视图深度模型。
- **实验对比维度较全**：同时报告 PSNR/SSIM/LPIPS、高斯数量、推理时间，并包含跨数据集泛化和模块消融。
- **定性分析有针对性**：椭圆渲染展示自适应密度分配，深度误差场景展示鲁棒性。

## 8. 不足与局限

- **计算效率问题**：150k 模型推理时间 0.398s，慢于 DepthSplat 的 0.128s，主要开销来自 KNN；作者在局限中承认 KNN 上下文聚合计算效率不高。
- **严重深度错误下的失效风险**：3D KNN 在严重深度估计错误时可能无法纳入正确上下文，例如某视角点被错误投影到另一视角前景并遮挡真实区域时，3D KNN 难以利用被遮挡区域的共视线索。作者认为基于 2D 共视性的上下文聚合更有效。
- **下游任务未真正验证**：论文面向 SLAM、AR/VR、机器人等应用，但未实际集成到这些系统中做端到端实验，主要验证仍是新视角合成。
- **跨数据集覆盖有限**：仅 DL3DV 训练、Replica 测试；未覆盖更多户外/动态/大规模场景。
- **公平性限制**：AnySplat 使用自估计位姿和不同分辨率，比较并非完全同条件；部分基线重训、部分用官方权重，训练预算与配置不完全一致。
- **指标权衡**：150k 模型 LPIPS 为 0.168，略逊于 DepthSplat 的 0.152；Replica 上 LPIPS 也略逊于 DepthSplat。PSNR/SSIM 优势与感知指标优势并不完全一致。
- **实验统计不足**：未报告多随机种子方差或置信区间；消融仅训练 30k steps，可能与最终模型结论存在偏差。
- **稀疏采样随机性**：概率采样引入随机性，论文未详细分析采样方差对训练稳定性和最终质量的影响。
- **应用限制**：方法依赖预训练深度骨干，深度质量仍是上限；在严重几何错误区域虽更鲁棒，但并非根本解决深度估计问题。

（完）
