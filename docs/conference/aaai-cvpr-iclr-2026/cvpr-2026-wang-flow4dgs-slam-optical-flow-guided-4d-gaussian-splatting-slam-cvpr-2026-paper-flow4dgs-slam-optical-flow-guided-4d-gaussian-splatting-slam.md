---
title: "Flow4DGS-SLAM: Optical Flow-Guided 4D Gaussian Splatting SLAM"
title_zh: Flow4DGS-SLAM：光流引导的4D高斯溅射SLAM
authors: "Wang, Yunsong, Lee, Gim Hee"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Flow4DGS-SLAM_Optical_Flow-Guided_4D_Gaussian_Splatting_SLAM_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 光流引导的动态场景4D高斯溅射SLAM
tldr: 动态环境下的视觉SLAM需要同时估计相机位姿并重建静态与动态区域，现有3D高斯溅射SLAM难以高效兼顾两者。本文提出Flow4DGS-SLAM，利用输入深度与先验光流拟合相机自运动模型来分解光流，生成类别无关的运动掩码以分离动态与静态高斯，同时提供光流引导的相机位姿初始化。框架在动态场景中实现了鲁棒的位姿估计与逼真渲染。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 5010, \"height\": 2190}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 444, \"height\": 333}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 633, \"height\": 279}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 1234, \"height\": 923}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 1749, \"height\": 987}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 1171, \"height\": 876}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 953, \"height\": 713}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 749, \"height\": 708}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 748, \"height\": 706}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 748, \"height\": 706}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 702, \"height\": 352}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 885, \"height\": 662}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 886, \"height\": 661}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 590, \"height\": 445}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 588, \"height\": 351}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 989, \"height\": 718}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 1123, \"height\": 842}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 888, \"height\": 666}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 7, \"index\": 31, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 7, \"index\": 32, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 7, \"index\": 33, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 7, \"index\": 34, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 7, \"index\": 35, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 7, \"index\": 36, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 7, \"index\": 37, \"width\": 473, \"height\": 355}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 8, \"index\": 38, \"width\": 518, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 8, \"index\": 39, \"width\": 518, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 8, \"index\": 40, \"width\": 518, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 518, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 8, \"index\": 42, \"width\": 518, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 8, \"index\": 43, \"width\": 518, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 8, \"index\": 44, \"width\": 518, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-flow4dgs-slam-optical-flow-guided-4d-gaussian-splatting-slam-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 8, \"index\": 45, \"width\": 518, \"height\": 407}]"
motivation: 动态场景下3DGS-SLAM难以高效地同时重建静态与动态区域并保持位姿估计鲁棒。
method: 用相机自运动模型分解先验光流生成类别无关运动掩码，分离动静态高斯并初始化相机位姿。
result: 在动态环境中实现了鲁棒的相机位姿估计与高质量逼真渲染。
conclusion: 为动态场景的高斯溅射SLAM提供了一种高效的光流引导建模思路。
---

## Abstract
Handling the dynamic environments is a significant research challenge in Visual Simultaneous Localization and Mapping (SLAM). Recent research combines 3D Gaussian Splatting (3DGS) with SLAM to achieve both robust camera pose estimation and photorealistic renderings. However, using SLAM to efficiently reconstruct both static and dynamic regions remains challenging. In this work, we propose an efficient framework for dynamic 3DGS SLAM guided by optical flow. Using the input depth and prior optical flow, we first propose a category-agnostic motion mask generation strategy by fitting a camera ego-motion model to decompose the optical flow. This module separates dynamic and static Gaussians and simultaneously provides flow-guided camera pose initialization. We boost the training speed of dynamic 3DGS by explicitly modeling their temporal centers at keyframes. These centers are propagated using 3D scene flow priors and are dynamically initialized with an adaptive insertion strategy. Alongside this, we model the temporal opacity and rotation using a Gaussian Mixture Model (GMM) to adaptively learn the complex dynamics. The empirical results demonstrate our state-of-the-art performance in tracking, dynamic reconstruction, and training efficiency. Our code will be made publicly available upon paper acceptance.

---

## 论文详细总结（自动生成）

# Flow4DGS-SLAM 论文中文总结

## 1. 核心问题与整体含义

- **研究背景**：视觉SLAM是机器人、AR/VR、自动驾驶的基础任务，但主流系统（ORB-SLAM、iMAP、3DGS-SLAM等）大多假设世界静态。在真实动态环境中，移动物体会导致跟踪漂移甚至失败。
- **现有方案的不足**：
  - 多数3DGS-SLAM（如DG-SLAM、WildGS-SLAM）把动态物体当作离群点剔除，最终只能重建静态背景。
  - 动态3DGS方法（变形场MLP、参数化运动、时间偏移等）通常依赖预计算多视角位姿和长时间离线训练，无法嵌入在线SLAM。
  - 已有的4DGS-SLAM（CVPR 2025）虽尝试在线动态重建，但基于SC-GS稀疏控制点+MLP变形场，计算代价极高（FPS仅0.04）；依赖类别分割，对类别无关动态物体失效；且需要手工指定动态起始时间，难以处理“人物离开后再进入视野”等复杂动态。
- **论文目标**：提出一个**光流引导的高效动态3DGS-SLAM框架**，在同一在线系统中同时完成鲁棒相机跟踪与静态/动态区域的逼真4D重建。

## 2. 方法论

### 2.1 整体框架
- 在线跟踪 + 4D场景建图双线程：输入RGB-D视频 → 先验光流/语义掩码 → 相机诱导运动分解 → 静态高斯精化位姿 → 动态高斯混合表示 + 光流引导4D建图。

### 2.2 相机诱导运动分解（Camera-Induced Motion Decomposition）
- **光流与相机自运动建模**：用RAFT估计光流 $F(u,v)$，基于小运动假设建立 $F(u,v)=J(x)\xi$，其中 $\xi=[\rho^\top,\theta^\top]^\top\in\mathbb{R}^6$ 为相机twist，$J$ 为2×6图像雅可比（含深度 $Z$ 与内参）。
- **IRLS求解**：仅堆叠语义掩码 $M_s=0$（YOLOv9给出）且深度有效的像素，用Cauchy权重IRLS求解 $\hat\xi$，得到刚性流预测 $\hat F=J\hat\xi$。
- **类别无关动态掩码**：计算残差 $r=\|F-\hat F\|_2$，采用中位数+MAD自适应阈值 $M_{ca}=1(r>\text{median}(r)+k\cdot\text{MAD}(r))$，最终 $M_{dy}=M_s\cup M_{ca}$。这样无需类别先验即可捕获任意运动的动态物体。
- **相机位姿初始化**：用 $M_{dy}=0$ 的像素二次加权最小二乘精化twist $\hat\xi^*$，经SE(3)指数映射得到当前帧位姿初值 $T^{cw}_t=T^{cw}_{t-1}\exp_{se(3)}(\hat\xi^*)$，形成粗到细跟踪。

### 2.3 混合4D高斯表示
- 高斯分为静态与动态两类，静态沿用标准3DGS。
- 动态高斯定义为：静态属性 $\{s_i,\sigma_i,c_i\}$ + **显式关键帧位置** $x_i(t)$ + **GMM时变不透明度与旋转**。
  - 显式位置：在少量关键帧学习3D中心，任意时刻线性插值，便于光流引导的显式操作。
  - GMM建模：对归一化时间 $\hat t\in[0,1]$ 学习 $K=3$ 个混合分量（权重、均值、方差），不透明度系数 $m_i(t)=1-\exp(-A_i\sum w_{i,k}\mathcal{N}(\hat t;\mu_{i,k},\tau^2_{i,k}))$；旋转为各分量控制四元数按激活权重归一化加权（公式10）。以极少参数量实现平滑时变属性。

### 2.4 跟踪
- 用 $M_{dy}$ 与不透明度掩码生成有效掩码 $M_v=(\neg M_{dy})\cap M_o$，仅对静态高斯渲染的颜色/深度计算L1损失优化位姿；跟踪前先用运动分解给出粗位姿。

### 2.5 光流引导4D建图
- **场景流高斯传播**：将上一关键帧动态高斯中心投影到图像，用光流 $F_{t_{k-1},t_k}$ 传播像素位置，反投影得到3D变形 $\Delta x_i^k$；用KNN高斯加权平滑（公式14–15）抑制光流噪声、保证局部刚性。
- **自适应高斯插入**：用后向光流 $F_{t_k,t_{k-1}}$ 把当前动态掩码warp到上一关键帧，找出“新出现”的动态像素 $M_{insert}$，按密度因子 $1/D_{init}$ 采样并反投影初始化新动态高斯，无需场景特定超参数。
- **优化**：滑动窗口（8个关键帧）+2个随机历史关键帧，**仅50次迭代**（4DGS-SLAM为200次）；损失含颜色、深度、光流、掩码、各向同性项；光流损失仅最后25次迭代启用以加速。

## 3. 实验设计

- **数据集**：TUM RGB-D（6个动态序列：fr3/sit_st、sit_xyz、sit_rpy、walk_st、walk_xyz、walk_rpy）与BONN（9个序列：ballon、ballon2、ps_track、ps_track2、sync、sync2、p_no_box、p_no_box2、p_no_box3）。
- **评价指标**：跟踪用ATE RMSE（cm）；渲染用PSNR/SSIM/LPIPS。
- **对比方法**：
  - 静态SLAM：MonoGS、SplaTAM；
  - 动态SLAM/重建：SC-GS、4DGS-SLAM；
  - 仅跟踪对比：RoDyn-SLAM。
- **消融实验**：去掉运动分解、去掉光流传播、去掉自适应插入、去掉GMM、去掉KNN平滑（在fr3/walk_xyz和ballon2上）。
- **运行时间分析**：动态分割、跟踪、建图各阶段耗时与整体FPS。
- **定性结果**：非关键帧渲染对比、跟踪轨迹对比、2D点随Gaussian flow的时空一致性可视化。

## 4. 资源与算力

- **GPU**：单块NVIDIA RTX A6000。
- **训练配置**：跟踪阶段TUM/BONN分别最多100/200次迭代；建图每步50次迭代、窗口8、仅最后25次加光流损失；在线训练后额外1500次颜色精化。关键帧策略：基于运动掩码差异，至少每5帧选1帧。
- **运行时间**：总FPS约0.50（对比4DGS-SLAM 0.04，MonoGS 1.93）；动态分割68ms、跟踪427ms、建图6285ms（4DGS-SLAM建图110562ms）。
- **未明确说明**：论文未报告完整序列训练总时长、显存占用、模型大小等资源细节。

## 5. 实验数量与充分性

- **实验规模**：2个数据集共15个动态序列；跟踪+渲染两张主表；运行时间表；5项消融；多组定性图（图1、3、4）。
- **充分性**：主实验覆盖室内动态场景，与SOTA方法对比完整；消融验证了每个模块的必要性。
- **可改进之处**：
  - 消融仅在2个序列上完成，覆盖场景偏少；
  - 未与更近期的动态SLAM（如ADD-SLAM、WildGS-SLAM）定量对比；
  - 4DGS-SLAM结果使用官方代码复现，公平性良好，但缺少在同等迭代设置下的对照分析；
  - 仅报告了单次运行结果，未给出多次运行的方差/稳定性统计。

## 6. 主要结论与发现

- **跟踪精度**：TUM平均ATE 1.9cm（优于4DGS-SLAM 2.1cm）；BONN平均ATE 3.5cm（优于4DGS-SLAM 3.9cm）。
- **渲染质量**：TUM平均PSNR 26.55dB（4DGS-SLAM 22.55dB），BONN平均29.71dB（4DGS-SLAM 23.81dB），SSIM/LPIPS均显著领先。
- **效率**：建图时间从110562ms降至6285ms，整体FPS从0.04提升到0.50（约12.5倍），同时用更少迭代获得更优跟踪。
- **消融结论**：运动分解对类别无关动态场景（如ballon2）的跟踪与渲染都至关重要；光流传播与自适应插入显著改善快速运动与新出现物体的重建；GMM时变属性提升复杂动态表达能力；KNN平滑增强局部刚性。
- **核心发现**：显式关键帧位置 + 光流先验传播可大幅加速动态高斯收敛；类别无关运动掩码比语义分割更通用；粗到细相机初始化可有效抑制动态场景下的轨迹漂移。

## 7. 优点

- **方法创新**：
  - 提出类别无关运动分解模块，将6-DoF相机自运动拟合与光流残差统计结合，同时解决动态掩码生成和位姿初始化两个问题。
  - 混合4D高斯表示：显式位置便于光流引导传播，GMM时变属性以极小参数开销实现平滑复杂动态，兼顾效率与表达力。
  - 自适应插入机制用光流回溯自动发现新动态区域，无需手工设置动态起始时间，能处理“离开再进入”类复杂动态。
- **实验亮点**：
  - 渲染质量相对4DGS-SLAM有大幅提升（PSNR +4~6dB）。
  - 效率提升显著（建图速度约17倍）。
  - 消融设计覆盖每个关键组件，并配合定性可视化（跟踪轨迹、2D流一致性）佐证。

## 8. 不足与局限

- **依赖外部先验**：仍需RAFT光流与YOLOv9语义掩码作为输入；光流估计误差（尤其在遮挡、快速运动区域）可能传递到掩码与传播模块；语义模型虽只作辅助，但仍存在类别偏差风险。
- **场景覆盖有限**：仅在室内RGB-D（TUM、BONN）上验证，缺少户外、自动驾驶、大尺度场景的实验；未验证单目或深度退化情况。
- **SLAM系统完整性**：未包含回环检测/全局优化，长期漂移风险未讨论。
- **效率仍有提升空间**：0.50 FPS 仍远低于实时要求；动态分割68ms/帧成为额外开销；建图阶段6285ms/步仍较重。
- **实验充分性**：消融只在2个序列上完成；缺少与更多近期动态SLAM方法的对比；未报告多次运行统计量与失败案例分析。
- **应用限制**：对快速相机运动（论文自身用“与内点比例成比例的阈值”截断运动幅度以保持鲁棒）、低纹理场景和光照剧烈变化下的表现未做专门评估。

（完）
