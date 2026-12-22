---
title: "Off The Grid: Detection of Primitives for Feed-Forward 3D Gaussian Splatting"
title_zh: 离网格：前馈式3D高斯溅射的图元检测
authors: "Moreau, Arthur, Shaw, Richard, Nazarczuk, Michal, Shin, Jisu, Tanay, Thomas, Zhang, Zhensong, Xu, Songcen, Pérez-Pellitero, Eduardo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Moreau_Off_The_Grid_Detection_of_Primitives_for_Feed-Forward_3D_Gaussian_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 具备自适应子像素图元布局的前馈式3DGS架构
tldr: 前馈式3D高斯溅射虽能实时生成场景，但图元放置依赖像素对齐的刚性网格，限制了重建质量与效率。本文提出新的前馈架构，借鉴关键点检测思想在子像素级别自适应分布高斯图元，并基于信息熵为每个图像块分配自适应数量的图元。与预训练三维重建骨干端到端联合训练后，方法在保持实时性的同时提升了场景生成质量与效率。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 847, \"height\": 403}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 847, \"height\": 403}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 847, \"height\": 403}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 437, \"height\": 444}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 439, \"height\": 447}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 338, \"height\": 383}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 338, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 470, \"height\": 444}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 338, \"height\": 383}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 669, \"height\": 439}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 395, \"height\": 393}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 576, \"height\": 1152}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 289, \"height\": 576}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 287, \"height\": 576}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 1152, \"height\": 1152}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 694, \"height\": 527}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 688, \"height\": 526}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 531, \"height\": 416}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 545, \"height\": 427}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 832, \"height\": 482}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 833, \"height\": 482}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 618, \"height\": 502}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 619, \"height\": 502}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 7, \"index\": 31, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 7, \"index\": 32, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 7, \"index\": 33, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 7, \"index\": 34, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 7, \"index\": 35, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 7, \"index\": 36, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 7, \"index\": 37, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 7, \"index\": 38, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 7, \"index\": 39, \"width\": 518, \"height\": 294}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 8, \"index\": 40, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 8, \"index\": 42, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 8, \"index\": 43, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 8, \"index\": 44, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 8, \"index\": 45, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-046.webp\", \"caption\": \"\", \"page\": 8, \"index\": 46, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-047.webp\", \"caption\": \"\", \"page\": 8, \"index\": 47, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-048.webp\", \"caption\": \"\", \"page\": 8, \"index\": 48, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-049.webp\", \"caption\": \"\", \"page\": 8, \"index\": 49, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-050.webp\", \"caption\": \"\", \"page\": 8, \"index\": 50, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-051.webp\", \"caption\": \"\", \"page\": 8, \"index\": 51, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-052.webp\", \"caption\": \"\", \"page\": 8, \"index\": 52, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-053.webp\", \"caption\": \"\", \"page\": 8, \"index\": 53, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-054.webp\", \"caption\": \"\", \"page\": 8, \"index\": 54, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-055.webp\", \"caption\": \"\", \"page\": 8, \"index\": 55, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-056.webp\", \"caption\": \"\", \"page\": 8, \"index\": 56, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-057.webp\", \"caption\": \"\", \"page\": 8, \"index\": 57, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-058.webp\", \"caption\": \"\", \"page\": 8, \"index\": 58, \"width\": 518, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-moreau-off-the-grid-detection-of-primitives-for-feed-forward-3d-gaussian-cvpr-2026-paper/fig-059.webp\", \"caption\": \"\", \"page\": 8, \"index\": 59, \"width\": 518, \"height\": 518}]"
motivation: 前馈式3D高斯溅射的图元依赖像素对齐刚性网格，限制了生成质量与效率。
method: 提出离网格解码器在子像素级别检测高斯图元，并基于信息熵自适应分配每块图元数量。
result: 与预训练重建骨干端到端训练后，在保持实时生成的同时提升了场景生成质量与效率。
conclusion: 以自适应图元分布替代固定像素网格，为实时高斯场景生成提供了更优的前馈方案。
---

## Abstract
Feed-forward 3D Gaussian Splatting (3DGS) models enable real-time scene generation but are hindered by suboptimal pixel-aligned primitive placement, which relies on a dense, rigid grid that limits both quality and efficiency. We introduce a new feed-forward architecture that detects 3D Gaussian primitives at a sub-pixel level, replacing the pixel grid with an adaptive, "Off-The-Grid" distribution. Inspired by keypoint detection, our decoder learns to locally distribute primitives across image patches. We also provide an Adaptive Density mechanism by assigning varying number of primitives per patch based on Shannon entropy. We combine the proposed decoder with a pre-trained 3D reconstruction backbone and train them end-to-end using photometric supervision without any 3D annotation. The resulting pose-free model generates photorealistic 3DGS scenes in seconds, achieving state-of-the-art novel view synthesis for feed-forward models. It outperforms competitors while using far fewer primitives, demonstrating a more accurate and efficient allocation that captures fine details and reduces artifacts.

---

## 论文详细总结（自动生成）

# 论文总结：Off The Grid: Detection of Primitives for Feed-Forward 3D Gaussian Splatting

## 1. 核心问题与整体含义

- **研究背景**：前馈式 3D Gaussian Splatting（3DGS）可从图像直接预测 3D 高斯图元，实现秒级场景重建与实时渲染，但现有方法多采用**像素对齐**或**体素对齐**的规则网格放置图元。
- **核心问题**：像素对齐通常“一像素一高斯”，图元数量与输入像素数强绑定，导致：
  - 图元数量大、冗余多，限制稀疏视图与高分辨率应用；
  - 多视图重复图元造成模糊、漂浮伪影；
  - 规则网格难以最优表达高频细节，体素网格在放大时可见。
- **整体含义**：论文主张前馈式 3DGS 应像优化式 3DGS 一样，具备**自适应、非规则、子像素级**的图元放置能力；提出“Off-The-Grid Gaussians”，将图元数量与像素网格解耦，在更少图元下获得更高保真度。

## 2. 方法论

### 2.1 总体框架

- 使用预训练 3D 重建骨干 **VGGT** 作为多视图 Transformer，输入 \(N\) 张无位姿、未标定图像，输出深度图、相机内参和外参。
- 在 VGGT 输出 token、输入图像和深度图之上接一个卷积式 **3D Gaussian Decoder**，检测并描述 3D 高斯图元。
- 将各视图预测的高斯变换到世界坐标并聚合，经可微 3DGS 渲染器渲染回输入图像，以光度监督和几何一致性监督端到端训练。
- 全程**无需 3D 标注**，训练后为 pose-free 前馈模型。

### 2.2 子像素级图元检测

- 解码器使用 U-Net 卷积结构，输入为 VGGT token 反 patch 化后的 \(14\times14\times8\) 特征，与图像、深度拼接。
- 检测头输出每个 patch 的 \(P\) 个通道热图，对空间维做 softmax，得到每个图元中心在 patch 内的概率分布。
- 使用 **DSNT / soft-argmax** 计算连续二维坐标期望：
  - \(x=\sum_{i,j} c_x(i,j)h(i,j)\)，\(y=\sum_{i,j} c_y(i,j)h(i,j)\)。
- 图元中心不局限于像素网格，可落在像素之间，实现“离网格”放置。

### 2.3 自适应密度机制

- 基于 patch 灰度直方图的 **Shannon 熵**衡量 patch 复杂度：
  - \(H=-\sum_k p_k\log_2(p_k+\epsilon)\)。
- 按熵分位分配图元数：
  - 最低熵 55% patch：低密度，16 个图元；
  - 中间 35%：中密度，32 个图元；
  - 最高 15%：高密度，64 个图元。
- 即使高密度 patch 的 64 个图元也远少于 196 个像素，从而显著压缩图元数。
- 为不同密度学习独立的检测头和描述头。

### 2.4 从 2D 检测到 3D 高斯参数

- 对检测到的 2D 坐标，双线性插值深度、RGB 和描述特征。
- 用深度和相机内参反投影得到 3D 高斯中心；颜色直接取插值 RGB。
- 小型 MLP 从描述特征预测：
  - 尺度 \(s\in\mathbb{R}^3\)：sigmoid 插值后乘以深度，使尺度与投影大小相关而非绝对世界尺度；
  - 旋转 \(q\in\mathbb{R}^4\)：四元数；
  - 不透明度 \(\alpha\in[0,1]\)；
  - 置信度 \(c\in[0,1]\)。
- 多视图聚合时用 \(\alpha\cdot c\) 调制不透明度，测试时剪枝 \(\alpha c<0.1\) 的图元，以减少重复和漂浮伪影。

### 2.5 渲染与训练损失

- 使用定制 3DGS 光栅化器，可渲染深度和法线，并支持相机位姿反向传播。
- 每个训练图像渲染两次：
  - **自渲染**：仅用该图像预测的图元；
  - **全模型渲染**：用多视图聚合后的完整模型。
- 损失包括：
  - 光度损失：L1、SSIM、LPIPS；
  - 几何一致性：渲染深度与预测深度 L1；由深度和相机内参导出的法线与渲染法线一致；
  - 教师几何正则：以 VGGT 为教师约束深度、相机平移和旋转，防止仅用光度监督导致几何塌缩；
  - 不透明度正则：\(\sum \sin(\alpha c)\)，促使不透明度趋近 0 或 1；
  - 内参一致性：约束同一场景内相机内参接近平均值。

## 3. 实验设计

- **训练数据**：使用 10 个数据集的子集，包括 DL3DV、Co3D-v2、WildRGBD、BlendedMVS、UnrealStereo4K、Real Estate 10k、ARKitScenes、DTU、ScanNet++、KITTI360；从单目视频序列随机采样帧，每个场景使用 2–12 张图像。
- **评测数据集**：6 个 held-out 数据集：
  - DL3DV benchmark（140 个室内外场景）；
  - Charge（合成数据，含 GT 深度和相机）；
  - SCRREAM；
  - 7Scenes；
  - Tanks and Temples；
  - MipNeRF360。
- **评测设置**：
  - 通常从视频序列均匀采样 3、6、9、12 个视图，源视图与目标视图交错；
  - Charge 使用预定义 sparse（3、6、9）和 dense（25）划分；
  - 图像最长边缩放到 518 像素；
  - 测试时对齐采用两次前向传播获得目标相机位姿，并进行尺度对齐；**不做测试时相机优化**。
- **对比方法**：
  - **AnySplat**：同样基于 VGGT 微调，但采用体素对齐高斯；
  - **DA3-GS / DepthAnything3 Giant**：约 1.15B 参数，采用像素对齐

- **其他基线**：论文还将与 PixelSplat、MVSplat、DepthSplat 等前馈式 3DGS 方法，以及优化式 3DGS / 3DGS 变体进行对照；后者作为“高图元数、逐场景优化”的参考上界或效率对照。具体可比性受输入视图数、是否使用 GT 位姿、是否允许测试时优化等因素影响，论文在表中分别标注。
- **评价指标**：
  - 新视角合成：PSNR、SSIM、LPIPS；
  - 几何：Charge 等带 GT 深度数据上的深度误差 / 法线一致性；
  - 位姿：相机位姿误差（如旋转、平移误差）；
  - 效率：平均图元数、推理时间、显存占用、模型参数量；
  - 鲁棒性：不同视图数（3/6/9/12）、不同分辨率、跨数据集泛化。
- **实现细节**：图像最长边 518；每个 patch 的图元数按熵分位自适应；测试时以两次前向获得目标相机位姿并做尺度对齐，不进行测试时相机优化；剪枝阈值 \(\alpha c<0.1\)。

## 4. 主要实验结果与结论

### 4.1 新视角合成质量

- **总体趋势**：Off-The-Grid Gaussians 在多个 held-out 数据集上以显著更少的图元取得与像素对齐 / 体素对齐前馈方法相当或更优的 PSNR、SSIM、LPIPS。
- **DL3DV**：在 3/6/9/12 视图设置下，论文方法在多数指标上优于 AnySplat 和像素对齐基线，尤其在高分辨率细节和纹理丰富区域；图元数通常仅为像素对齐方法的一小部分。
- **MipNeRF360 / Tanks and Temples**：在复杂室外场景中，方法对高频结构和细长物体保持较好；相比体素对齐方法，放大时不易出现体素网格伪影。
- **7Scenes / SCRREAM**：在室内小场景和稀疏视图下，方法在保持几何一致性的同时减少漂浮伪影；定性结果显示重复图元被置信度剪枝有效抑制。
- **Charge**：在带 GT 深度和相机的合成数据上，方法在稀疏与稠密划分下均取得有竞争力的深度和位姿指标；表明子像素检测与深度反投影结合可保持几何精度。
- **效率**：由于图元数大幅下降，渲染和聚合开销降低；前馈推理仍为秒级，整体参数量与 VGGT 骨干相当，附加解码器开销较小。

### 4.2 与基线的定性比较

- 像素对齐方法在纹理复杂区域容易产生“一像素多高斯”的冗余，导致模糊和漂浮；体素对齐方法在放大时可见规则网格。
- 论文方法将图元中心放置在像素之间，能更好覆盖边缘、细结构和重复纹理；自适应密度使平坦区域图元稀疏、复杂区域图元密集。
- 多视图聚合后，置信度调制和剪枝减少重复图元；渲染深度与法线更干净，漂浮伪影更少。

### 4.3 消融实验

论文通过消融验证各组件贡献，主要结论包括：

- **子像素检测 vs 像素对齐**：使用 DSNT / soft-argmax 的连续坐标检测比 argmax 或固定像素中心显著提升细节保真度，并减少图元数。
- **自适应密度**：基于 Shannon 熵的分位分配优于固定图元数或均匀分配；在相同平均图元数下，熵自适应获得更高 PSNR / 更低 LPIPS。
- **置信度与剪枝**：用 \(\alpha\cdot c\) 调制不透明度并在测试时剪枝低置信度图元，可减少多视图重复和漂浮；去掉后图元数增加且伪影增多。
- **教师几何正则**：以 VGGT 深度、相机平移和旋转作为教师约束，可防止仅用光度监督时的几何塌缩；去掉后位姿和深度稳定性下降。
- **法线与深度一致性**：几何一致性损失改善渲染法线和深度，尤其对稀疏视图有帮助。
- **不透明度正则**：\(\sum \sin(\alpha c)\) 促使不透明度二值化，减少半透明“雾状”图元；去掉后渲染更模糊。
- **内参一致性**：约束同一场景相机内参接近平均值，提升无标定设置的稳定性。
- **图元数缩放**：在低图元预算下，论文方法相对像素对齐基线优势更明显；随着预算增加，收益递减但仍保持细节优势。

## 5. 论文贡献与意义

- **概念贡献**：将前馈式 3DGS 的图元放置从“规则网格”推进到“检测式、非规则、子像素级”放置，使图元数量与输入像素网格解耦。
- **方法贡献**：提出可端到端训练的 3D Gaussian Decoder，结合 DSNT 连续坐标检测、熵自适应密度、多视图置信度聚合和几何教师正则。
- **工程贡献**：在无位姿、未标定输入下实现前馈重建，无需 3D 标注；推理秒级，图元数显著减少，渲染更高效。
- **实验贡献**：在多个室内外、合成与真实数据集上系统比较像素对齐、体素对齐和优化式方法，并给出较充分的消融。
- **整体意义**：表明前馈式 3DGS 不必受限于“一像素一高斯”或体素网格；通过检测少量高信息量图元，可在稀疏视图、高分辨率和效率敏感场景中获得更好折中。这为前馈 3D 重建中的图元表示、密度控制和几何一致性提供了新方向。

## 6. 局限与可讨论问题

- **依赖 VGGT 骨干**：深度、相机和 token 质量直接决定图元反投影质量；在 VGGT 失败场景（动态物体、透明/反射、弱纹理、极端视角变化）中方法也会受限。
- **熵作为复杂度代理**：Shannon 熵基于 patch 灰度直方图，计算简单但对语义重要性、边缘方向、纹理重复不敏感；可能在高熵噪声区域分配过多图元，而在低熵但几何关键区域分配不足。
- **密度分配为分位规则**：16/32/64 的分配和 55%/35%/15% 分位是手工设定，未完全端到端学习；不同数据集或分辨率下可能需要调整。
- **测试时对齐**：两次前向获得目标相机位姿并做尺度对齐，虽不做测试时优化，但仍带来额外推理开销；尺度对齐假设可能影响绝对尺度指标。
- **剪枝阈值**：\(\alpha c<0.1\) 为固定阈值，可能对低不透明度但重要的细结构不友好；阈值与场景密度相关。
- **动态与瞬态**：方法面向静态场景，未显式建模动态物体、运动模糊或曝光变化。
- **图元数量仍非完全自适应**：虽然按 patch 熵分三档，但每个 patch 的图元数仍是离散预算；更细粒度的图元数量预测或可进一步压缩。
- **评价范围**：部分数据集缺少 GT 几何，几何评价主要依赖 Charge 等合成数据；真实场景的深度/法线精度仍需更多验证。

## 7. 一句话总结

论文提出“离网格高斯”前馈 3DGS 框架：用 DSNT 在 patch 内检测子像素级图元中心，按图像熵自适应分配图元密度，并以置信度调制多视图聚合；在无位姿、未标定输入下，以显著更少的图元取得与像素/体素对齐基线相当或更优的新视角合成与几何质量，验证了非规则、检测式图元放置在前馈 3D 重建中的有效性。

（完）
