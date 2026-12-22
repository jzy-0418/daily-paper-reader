---
title: Pose-Free Omnidirectional Gaussian Splatting for 360-Degree Videos with Consistent Depth Priors
title_zh: PFGS360：具有一致深度先验的360度视频无位姿全向高斯溅射
authors: "Zhuang, Chuanqing, Lu, Xin, Deng, Zehui, Lu, Zhengda, Wang, Yiqun, Diao, Junqi, Xiao, Jun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhuang_Pose-Free_Omnidirectional_Gaussian_Splatting_for_360-Degree_Videos_with_Consistent_Depth_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 5.0
evidence: 无位姿全向三维高斯溅射，基于球面一致性模块估计相机位姿
tldr: 现有全景三维高斯溅射依赖缓慢的SfM提供相机位姿与稀疏点先验。本文提出PFGS360，一种无位姿全向三维高斯溅射方法，构建球面一致性感知的位姿估计模块，利用高斯内部深度先验建立二维到三维对应关系以恢复相机位姿，并引入深度内点感知的致密化策略提升新视图合成保真度。实验表明该方法能在无位姿全景视频上实现准确位姿估计与高保真重建。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 1013, \"height\": 487}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 8080, \"height\": 1333}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 8080, \"height\": 1333}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 8080, \"height\": 1333}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 8080, \"height\": 1333}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 915, \"height\": 591}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 930, \"height\": 591}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 921, \"height\": 522}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 928, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 918, \"height\": 592}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 917, \"height\": 522}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 914, \"height\": 522}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 918, \"height\": 521}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 6, \"index\": 24, \"width\": 917, \"height\": 511}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 6, \"index\": 25, \"width\": 913, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 6, \"index\": 26, \"width\": 916, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 6, \"index\": 27, \"width\": 921, \"height\": 591}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 5700, \"height\": 1131}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 5700, \"height\": 1131}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 8, \"index\": 33, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 8, \"index\": 34, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 8, \"index\": 35, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 8, \"index\": 36, \"width\": 1600, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhuang-pose-free-omnidirectional-gaussian-splatting-for-360-degree-videos-with-consistent-depth-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 8, \"index\": 37, \"width\": 1600, \"height\": 800}]"
motivation: 全向高斯溅射依赖缓慢的SfM提供位姿与稀疏点先验，限制了实用性。
method: 构建球面一致性感知位姿估计模块，并采用深度内点感知的致密化策略重建三维高斯。
result: 在无位姿全景视频上实现准确相机位姿估计与更高保真度的新视图合成。
conclusion: 该方法展示了高斯溅射在位姿未知全景场景中的定位与重建能力。
---

## Abstract
Omnidirectional 3D Gaussian Splatting with panoramas is a key technique for 3D scene representation, and existing methods typically rely on slow SfM to provide camera poses and sparse points priors. In this work, we propose a pose-free omnidirectional 3DGS method, named PFGS360, that reconstructs 3D Gaussians from unposed omnidirectional videos. To achieve accurate camera pose estimation, we first construct a spherical consistency-aware pose estimation module, which recovers poses by establishing consistent 2D-3D correspondences between the reconstructed Gaussians and the unposed images using Gaussians' internal depth priors. Besides, to enhance the fidelity of novel view synthesis, we introduce a depth-inlier-aware densification module to extract depth inliers and Gaussian outliers with consistent monocular depth priors, enabling efficient Gaussian densification and achieving photorealistic novel view synthesis. The experiments show significant outperformance over existing pose-free and pose-aware 3DGS methods on both real-world and synthetic 360-degree videos. Code is available at https://github.com/zcq15/PFGS360.

---

## 论文详细总结（自动生成）

# PFGS360 论文中文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：全向 3D 高斯溅射（Omnidirectional 3DGS）是 360 度视频三维重建的关键技术，在虚拟旅游、室内可视化等 VR 应用中具有重要价值。
- **核心痛点**：现有全向 3DGS 方法（如 ODGS、OmniGS、360-GS）仍依赖耗时的 SfM（Structure-from-Motion）提供相机位姿与稀疏点先验；而透视图像领域广泛探索的无位姿 3DGS 方法无法直接迁移到全景场景，原因有三：
  1. 全景球面投影会导致光栅化过程中的位姿估计不稳定；
  2. 全向 3DGS 的雅可比矩阵会显著放大极点附近的 Gaussian 误差，破坏位姿梯度稳定性；球面仿射近似在不同区域引入不同投影误差，进一步干扰位姿梯度，尤其在视点变化大的帧间；
  3. 面向透视图像的 3D 视觉基础模型（VFM）无法直接处理全景图。
- **另一痛点**：单目深度估计（MDE）提供的密集几何先验在不同帧间不一致、不精确，会在 Gaussian 表示中引入离群点，阻碍高质量 3DGS 构建。
- **整体目标**：提出无需 SfM 先验的无位姿全向 3DGS 框架 **PFGS360**，同时实现准确相机位姿估计与高保真全景新视图合成。

## 2. 方法论

### 核心思想
采用**逐帧（frame-by-frame）**的序列化重建流程：首帧用单目深度初始化 Gaussian，后续每帧通过**球面一致性感知位姿估计（SCA-PE）**求解相机位姿，再通过**深度内点感知致密化（DIA-Densify）**融合多帧一致的深度先验，并对 Gaussian 与位姿进行联合优化。

### 关键模块一：球面一致性感知位姿估计（SCA-PE）
- **球面一致性感知位姿求解器**：
  - 先为每个已访问视图渲染深度图 $D_k^r$，提供跨帧尺度一致的几何先验；
  - 计算球面重投影一致性：将源图像素投影到参考图像再反投影，用**重投影切向角度误差**和**相对深度误差**双重判据构造一致性掩码：
    $$C_{src,ref}(x) = \mathbb{I}(L_{tan}(m_i, m'_i) \le \epsilon_{tan}) \cap \mathbb{I}(| \|x_i\| - \|x'_i\| | / \|x_i\| \le \epsilon_{dep})$$
    其中 $\epsilon_{tan}=0.008$，$\epsilon_{dep}=0.05$；
  - 计算跨帧一致性图 $M_k^{con} = C_{k,t} \times C_{k,k-1}$，同时捕捉相邻帧局部一致性与多帧全局一致性；
  - 用 SIFT 描述子在已访问帧与新帧间提取特征匹配，结合渲染深度与一致性掩码得到 2D–3D 对应；
  - 通过最小化**球面一致性感知重投影误差**求解位姿，权重系数 $\lambda$ 引入球面平衡项 $\sin(\cdot)$ 并乘以一致性掩码，损失采用球面切向距离形式 $L_{tan} = 2\sqrt{1 - \frac{m'_k \cdot m_{t+1}}{1 + m'_k \cdot m_{t+1}}}$。
- **位姿后优化（Post Pose Refinement）**：
  - 固定 Gaussian 参数、仅优化相机位姿时，直接使用光度损失会受 Gaussian 几何误差与新观测缺失区域噪声干扰；
  - 引入相邻帧一致性掩码 $M_k^{adj} = C_{k,k-1} \times C_{k,k+1}$ 作为光度损失（L1 + DSSIM，$\lambda_{dssim}=0.2$）的加权项，提升鲁棒性。

### 关键模块二：深度内点感知致密化（DIA-Densify）
- **深度内点合并（DIM）**：
  - 将单目深度图 $D_k^m$ 通过一致性掩码 $M_k^{con}$ 对齐到当前 3DGS 尺度（线性拟合 $\lambda_s, \lambda_t$）；
  - 在相邻帧一致性区域 $M_k^{con,a}$ 基础上，进一步用**归一化互相关（NCC）**判别高置信度深度内点：
    $$M_k^{ncc} = \mathbb{I}(F(I_k, W(I_{k-1}, D_k^a)) > F(I_k, W(I_{k-1}, D_k^r)))$$
  - 取交集 $M_k^{inlier} = M_k^{inc} \cap M_k^{con,a} \cap M_k^{ncc}$，将对应 3D 点重投影并入 Gaussian 模型。
- **Gaussian 离群点剪枝（GOP）**：
  - 将一致性/不一致性掩码按最大渲染权重 $\omega$ 加权累积到每个 Gaussian 上（类似 Mini-Splatting 的像素归属策略）；
  - 累积内点占比 $A_i^{inlier} > 0.8$ 的 Gaussian 被深度内点替换并剪除；满足 $A_i^{inlier} \le 0.8 \cap A_i^{inc} > 0.8$ 的 Gaussian 重置为初始不透明度。
- 最终执行 Gaussian 与相机位姿联合优化，优化后的 $G_{t+1}$ 进入下一帧迭代。

## 3. 实验设计

### 数据集 / Benchmark
- **OB3D**（合成数据集）：包含 **Egocentric** 与 **NonEgocentric** 两个子集，每个子集又分 indoor / outdoor 场景，提供渲染引擎导出的真值相机位姿，可定量评估新视图合成与位姿估计精度。
- **Ricoh360**（真实世界全景视频数据集）：包含成像畸变、运动模糊、过曝、人形遮挡等挑战，用于评估真实场景有效性。

### 对比方法
- **位姿感知（pose-aware）方法**：ODGS、OmniGS（依赖真值位姿先验）；
- **无位姿（pose-free）方法**：CF-3DGS、HT-3DGS、3R-GS；
- 为公平比较，透视方法均适配为全景版本（MDE 替换为全景 MDE UniK3D，光栅化替换为全景光栅化）。

### 评估指标
- 新视图合成：PSNR ↑、SSIM ↑、LPIPS ↓；
- 位姿估计：RPE_t（平移相对位姿误差）↓、RPE_r（旋转相对位姿误差）↓、ATE（绝对轨迹误差）↓。

## 4. 资源与算力

- 论文明确说明：**所有实验在单张 NVIDIA RTX 4090 GPU 上完成**。
- 实现框架：PyTorch + Nerfstudio，全景 3DGS 光栅化基于 gsplat 开发。
- **未明确说明**：训练时长、迭代次数、显存占用、每帧优化耗时等具体数值，论文中未见相关报告。

## 5. 实验数量与充分性

### 实验数量概览
- **定量对比实验 3 组**：表 1（OB3D 新视图合成）、表 2（OB3D 位姿估计）、表 3（Ricoh360 新视图合成）；
- **消融实验 2 组**：表 4（模块组件逐级消融：B → B+PnP → B+SCA-PE → +DIM → +GOP，共 5 个配置）、表 5（不同单目深度模型：DepthAnywhere、DA2、UniK3D，共 3 个配置）；
- **定性可视化 4 组**：图 5/6（OB3D 新视图合成与位姿可视化）、图 7（Ricoh360 新视图合成）、图 8（消融可视化）。

### 充分性与公平性评估
- **充分性**：覆盖合成与真实数据集、新视图合成与位姿估计两类任务、模块级与深度模型级消融，整体较为完整；但对长序列视频的扩展性、计算效率、运行时间缺乏定量分析。
- **公平性**：为透视无位姿方法替换全景 MDE 与全景光栅化以适配任务，考虑较为周全；与依赖真值位姿的 ODGS/OmniGS 对比，结论有说服力。但未报告随机种子或多次运行方差，统计显著性未验证。

## 6. 主要结论与发现

- **新视图合成显著领先**：
  - OB3D-Egocentric：PSNR 35.77（vs. 次优 31.35 OmniGS），提升约 4.42 dB；
  - OB3D-NonEgocentric：PSNR 30.81（vs. 次优 26.75 OmniGS），提升约 4.06 dB；
  - 在多数场景下**超越使用真值位姿先验的 ODGS/OmniGS**，尤其在大视点变化的 NonEgocentric 场景中优势更明显；
  - Ricoh360 真实数据：PSNR 28.05，比次优方法高 1.78 dB。
- **位姿估计精度极高**：OB3D-Egocentric RPE_t 0.018 / RPE_r 0.015 / ATE 0.0001；NonEgocentric RPE_t 0.040 / RPE_r 0.016 / ATE 0.0007，大幅优于 CF-3DGS、HT-3DGS、3R-GS（后者在户外大位移场景下位姿估计完全失效）。
- **消融验证**：SCA-PE 带来最大增益（PSNR 20.17→28.99，RPE_t 3.684→0.077）；DIM 进一步提升几何结构质量；GOP 最终消除残留伪影。
- **深度模型依赖**：UniK3D（绝对深度、相邻帧一致性强）表现最佳；DepthAnywhere 与 DA2 因尺度/仿射不变损失导致跨帧不一致，性能下降但仍优于对比基线。

## 7. 优点

- **完全消除 SfM 依赖**，用球面一致性感知的 PnP 式求解器替代光栅化梯度位姿优化，规避了全景极点误差放大问题，思路契合全景几何特性。
- **一致性掩码贯穿位姿求解、后优化与致密化全流程**，设计统一且自洽；同时结合相邻帧与跨帧一致性，兼顾局部与全局几何约束。
- **NCC 相似度筛选深度内点**借鉴 MVS 思想，配合 Gaussian 离群点剪枝，有效抑制 MDE 噪声，提升致密化效率。
- **性能超越依赖真值位姿的方法**，结果具有较强说服力；在真实数据 Ricoh360 上也验证了鲁棒性。
- 代码已开源（https://github.com/zcq15/PFGS360），可复现性好。
- 消融实验设计清晰，逐级验证各模块贡献。

## 8. 不足与局限

- **对 MDE 模型质量高度敏感**：表 5 显示换用 DepthAnywhere/DA2 后 RPE_t 从 0.040 恶化至 0.389/0.441，说明方法性能强依赖单目深度估计器的跨帧一致性，实际部署存在模型选择风险。
- **效率未量化**：虽声称消除 SfM 提速，但未报告总耗时、单帧优化时间、内存占用，也缺少与 SfM 预处理时间的直接对比；逐帧迭代 + 多帧深度渲染累积可能导致长视频开销较大。
- **序列累积误差风险**：逐帧流程存在误差传播可能，长序列（数百/上千帧）下的漂移未做专门评估；论文仅在 OB3D 和 Ricoh360 两个数据集上验证，场景多样性有限。
- **真实数据位姿定量评估缺失**：Ricoh360 仅报告新视图合成指标，位姿精度只在合成 OB3D 上定量评估，真实场景位姿准确性缺乏定量证据。
- **消融对比对象有限**：基线基于 CF-3DGS 改造，未与更多近期无位姿全景方法（如 Panosplatt3R、SC-OmniGS）进行对比。
- **应用限制**：方法面向静态场景重建，未处理动态物体；依赖 SIFT 匹配在纹理匮乏场景（如户外大场景）可能失效（虽文中未显式暴露该失败案例）。
- **统计报告不足**：未提供多次运行的方差或置信区间，也未报告各场景细粒度结果的全部数值。

（完）
