---
title: "AeroGS: Scale-Aware Gaussian Splatting for Pose-Free Dynamic UAV Scene Reconstruction"
title_zh: AeroGS：面向免位姿动态无人机场景重建的尺度感知高斯溅射
authors: "Li, Tingyun, Liu, Xinyi, Zhang, Yongjun, Wan, Yi, Liu, Xiaoan, Fan, Weiwei, Liu, Jiahao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_AeroGS_Scale-Aware_Gaussian_Splatting_for_Pose-Free_Dynamic_UAV_Scene_Reconstruction_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 7.0
evidence: 高斯溅射框架联合恢复相机轨迹并重建场景
tldr: 无人机单目视频的三维重建面临动态场景需精确位姿、而长轨迹位姿在弱纹理与运动物体处易失效的困境，现有方法只能分别处理免位姿静态重建或已知位姿动态重建。本文提出尺度感知高斯溅射框架AeroGS，核心是尺度感知时空锚点，可同时建模运动耦合与剧烈尺度变化，从无位姿视频中联合求解相机轨迹与动态场景。实验表明其在真实航拍数据上取得更准确的轨迹估计与动态重建质量，为野外无人机场景建模提供可行方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 770, \"height\": 433}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 770, \"height\": 433}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 658, \"height\": 321}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 660, \"height\": 318}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1355, \"height\": 755}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 659, \"height\": 317}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 658, \"height\": 314}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 1026, \"height\": 549}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 550, \"height\": 246}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 552, \"height\": 248}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 1007, \"height\": 549}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 553, \"height\": 245}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 1, \"index\": 13, \"width\": 551, \"height\": 247}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 1, \"index\": 14, \"width\": 551, \"height\": 245}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 1, \"index\": 15, \"width\": 552, \"height\": 245}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 1, \"index\": 16, \"width\": 1026, \"height\": 546}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 1, \"index\": 17, \"width\": 459, \"height\": 307}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 1, \"index\": 18, \"width\": 459, \"height\": 307}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 1, \"index\": 19, \"width\": 768, \"height\": 428}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 1, \"index\": 20, \"width\": 1007, \"height\": 537}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 1, \"index\": 21, \"width\": 661, \"height\": 319}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 1, \"index\": 22, \"width\": 659, \"height\": 320}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 1, \"index\": 23, \"width\": 1359, \"height\": 755}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 2, \"index\": 24, \"width\": 776, \"height\": 402}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 731, \"height\": 556}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 1435, \"height\": 699}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 5, \"index\": 27, \"width\": 5813, \"height\": 1666}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 5813, \"height\": 1666}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 4790, \"height\": 2720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 2440, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 3518, \"height\": 2365}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-aerogs-scale-aware-gaussian-splatting-for-pose-free-dynamic-uav-scene-reconstruction-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 5589, \"height\": 2402}]"
motivation: 无人机长轨迹位姿在弱纹理与动态物体场景中易失效，现有方法无法同时处理免位姿与动态重建。
method: 提出尺度感知高斯溅射框架，以尺度感知时空锚点联合建模运动耦合与剧烈尺度变化。
result: 从无位姿单目航拍视频中联合恢复相机轨迹并重建动态场景，轨迹与重建质量更优。
conclusion: 拓展了高斯溅射在免位姿、大尺度动态无人机场景下的重建与定位能力。
---

## Abstract
Monocular UAV videos pose a fundamental challenge for 3D reconstruction: dynamic scene modeling requires accurate camera poses, yet recovering poses from long UAV trajectories often fails in texture-sparse regions and in the presence of moving objects. Existing approaches typically handle either pose-free static reconstruction or dynamic reconstruction with known poses, but jointly solving both from casual aerial footage remains difficult due to motion coupling and severe scale variation. We introduce AeroGS, a scale-aware Gaussian splatting framework that jointly recovers camera trajectories and reconstructs dynamic scenes from pose-free monocular videos. Central to our method are scale-aware spatio-temporal anchors (S2A-Anchors), which enable a unified optimization via three key decoupling mechanisms: (i) separating ego-motion from object motion, (ii) isolating static geometry from temporal deformation, and (iii) adapting to scale variation between distant terrain and nearby objects. This design effectively stabilizes optimization under large motion and scale imbalance. Extensive experiments on UAV and driving benchmarks show that AeroGS achieves state-of-the-art rendering quality (PSNR/LPIPS), precise trajectory recovery (ATE/RPE), and faithful motion reconstruction, consistently surpassing recent pose-free baselines.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **核心问题**：从**无相机位姿的长单目无人机视频**中，联合恢复相机轨迹并重建包含刚性与非刚性运动的动态3D场景。
- **研究背景与动机**：
  - 动态场景建模通常依赖精确相机位姿，但无人机长轨迹的SfM/SLAM在**弱纹理、滚动快门、平台抖动、移动物体**等条件下容易漂移或失败。
  - 单目航拍存在严重的**相机自运动与物体运动耦合**：像素运动是相机ego-motion与物体自身运动的混合，直接优化易产生退化解。
  - 无人机高度变化导致**极端尺度变化**：高空时行人/车辆仅占少量像素，低空时又需要建模精细非刚性形变。
  - 现有方法分为免位姿静态重建、已知位姿动态重建、动态SLAM三类，但难以同时处理“长序列、无位姿、多尺度、刚性与非刚性动态”的联合问题。
- **整体含义**：论文提出AeroGS，试图填补“免位姿动态无人机场景重建”的统一框架空白，使野外航拍视频无需预先位姿即可同时完成轨迹估计、静态背景重建和动态目标建模。

## 2. 方法论：核心思想、关键技术细节与流程

- **核心思想**：以**尺度感知时空锚点（S²A-Anchors）**为基本表示单元，在增量优化框架中实现三重解耦：
  1. **Ego-motion与object-motion解耦**：通过静态置信度软路由梯度，分别约束位姿和动态运动。
  2. **Appearance与deformation解耦**：将时间不变的规范特征与时空变形分离，避免静态外观被动态形变污染。
  3. **Scale与complexity解耦**：根据锚点空间尺度调整变形容量，并根据运动复杂度自适应致密化。
- **算法流程**：
  - **初始化阶段**：用MASt3R估计前 \(N_{\text{init}}=3\) 帧位姿，并由点云和深度先验初始化八叉树锚点。
  - **增量帧处理阶段**：对新帧用PnP-RANSAC估计位姿，再光度细化；在局部滑动窗口内联合优化位姿与锚点场景。
  - **最终全局细化阶段**：全局优化所有位姿和锚点参数，修正漂移并保证一致性。
- **关键技术细节**：
  - 每个锚点维护32维规范特征 \(f_i\)、动态运动参数 \(\theta_{\text{dyn},i}\) 与速度 \(v_i(t)\)，并预测静态置信度 \(\alpha_i=\mathrm{MLP}_{\text{filter}}(f_i,\gamma(\mu_i),\gamma(t))\)。
  - **运动解耦**：静态损失按 \(\alpha_i\) 加权，位姿梯度主要来自高 \(\alpha_i\) 锚点；动态运动用前向-后向3D速度循环一致性损失 \(L_{\text{cycle}}\) 自监督，并按 \(1-\alpha_i\) 加权；熵正则 \(L_{\text{entropy}}=\mathbb{E}[\alpha_i(1-\alpha_i)]\) 促使二值化分配。
  - **外观-变形解耦**：轻量MLP解码器将规范特征映射为每帧高斯属性；层级时空变形模块HSTD使用B样条时间基、多尺度控制点（3层、每层5个控制点）和运动引导调制网络预测 \(\Delta\mu_{\text{mod}}(t)\)；最终位置为 \(\tilde{\mu}_i(t)=\mu_i+(1-\alpha_i)\Delta\mu_{\text{mod}}(t)\)。
  - **尺度-复杂度解耦**：控制点网络以尺度编码 \(\gamma(s_i)\) 为条件，其中 \(s_i=2^{-l_i}s_{\text{root}}\)；以时间变形方差定义运动复杂度，超过阈值 \(\tau_{\text{complex}}\) 时分裂出8个子锚点并继承父锚点特征与静态置信度。
  - **总损失**：\(L_{\text{total}}=L_{\text{static}}+\lambda_{\text{motion}}L_{\text{motion}}+\lambda_{\text{entropy}}L_{\text{entropy}}+\lambda_{\text{sparse}}L_{\text{sparse}}\)，其中稀疏损失 \(\sum(1-\alpha_i)\) 鼓励少用动态锚点。

## 3. 实验设计：数据集、Benchmark与对比方法

- **数据集/场景**：
  - **VisDrone**：8个城市无人机序列，位姿由COLMAP提供，用于重建与新视角合成。
  - **UAVDT**：6个无人机序列，位姿由PI3预测，用于高度变化场景。
  - **Au-air**：多高度航拍视频，包含多样运动目标，主要用于损失消融与可视化。
  - **KITTI Odometry**：4个驾驶序列，按PVG设置，用于动态场景下轨迹精度评估。
- **Benchmark与指标**：
  - 渲染质量：PSNR、SSIM、LPIPS。
  - 位姿精度：ATE、RPE（平移/旋转）。
  - 任务包括场景重建、新视角合成、轨迹恢复、静态-动态分解。
- **对比方法**：
  - **已知位姿动态重建**：4DGS、Grid4D、Deform-GS、S3Gaussian、PVG、DeGauss、AD-GS、DeSiRe-GS。
  - **免位姿重建**：CF-3DGS、HT-3DGS、LongSplat、CF-3DGS+4DGS。
  - KITTI轨迹对比主要针对免位姿方法。

## 4. 资源与算力

- 论文明确说明所有实验使用**单张RTX 3090 GPU**。
- 训练/优化设置：局部窗口每帧约400次迭代；每10帧进行一次全局同步，约900次迭代；最终全局细化约10,000次迭代。
- **未明确说明**：总训练时长、显存占用、参数量、各数据集总帧数、推理速度/实时性定量数据。

## 5. 实验数量与充分性

- **实验规模**：
  - 主定量表覆盖VisDrone和UAVDT两个无人机数据集，包含场景重建与新视角合成两类任务，对比约10种方法。
  - KITTI轨迹表对比5种方法，报告PSNR/SSIM/LPIPS及ATE/RPE。
  - 两组累计消融：Au-air上的损失消融4种配置；UAVDT上的模块消融4种配置。
  - 另有多组定性对比、静态-动态分解可视化和新视角合成可视化。
- **充分性评价**：
  - 覆盖无人机与驾驶场景，包含重建、NVS、轨迹和分解，实验维度较完整；消融能逐项验证核心模块。
  - **不足**：未报告多次运行的均值/方差或显著性检验；消融分别只在单一数据集上做；缺少超参数敏感性（如 \(\tau_{\text{complex}}\)、\(\lambda_{\text{mod}}\)）；缺少计算开销、显存和运行时间定量；未与动态SLAM/在线系统进行定量比较。
- **公平性评价**：
  - AeroGS在表1中为无位姿输入，而部分动态重建基线使用COLMAP/PI3估计位姿，条件不完全相同；但论文强调AeroGS无需输入位姿仍优于这些方法。与免位姿基线在KITTI上的比较相对直接。
  - 基线位姿来源不同可能影响结果解释，需结合原文设置理解。

## 6. 主要结论与发现

- AeroGS在无输入位姿条件下取得**SOTA渲染与轨迹精度**：
  - VisDrone：重建PSNR 29.40，比DeSiRe-GS高1.09 dB；NVS PSNR 28.56，高1.57 dB。
  - UAVDT：重建PSNR 27.77，比PVG高2.71 dB；NVS PSNR 26.07，比DeSiRe-GS高2.16 dB。
  - KITTI：PSNR 26.10；ATE 0.006，较LongSplat降低约57%；RPE平移0.143，较LongSplat降低约72%。
- 消融表明：
  - 运动正则、熵正则和稀疏损失逐步提升Au-air PSNR（28.14→30.21→30.83→31.35）。
  - 模块累计加入Ego-Obj、HSTD、Scale-Complexity后，UAVDT PSNR从24.59提升至27.77。
- 静态-动态分解可视化显示AeroGS能较干净地分离运动车辆与静态背景，减少动态鬼影和静态元素误入动态层。
- 结论：显式解耦对联合位姿-动态优化至关重要；朴素组合CF-3DGS+4DGS出现优化失败，说明简单串联不可行。

## 7. 优点

- **问题定位准确**：聚焦无人机长视频中“无位姿+动态+尺度剧变”的联合难题，应用价值明确。
- **方法系统性强**：三重解耦分别对应运动耦合、外观-形变污染和尺度-复杂度失配，逻辑完整。
- **软梯度路由设计**：用可学习静态置信度而非硬掩码分离位姿与动态监督，减少不可微和误分风险。
- **HSTD与尺度条件化**：B样条多尺度控制点加运动调制，兼顾非刚性表达与稳定性；复杂度致密化实现容量自适应。
- **实验表现突出**：无位姿条件下在多个无人机数据集上超过已知位姿动态重建方法，轨迹误差显著降低。
- **可视化证据充分**：静态-动态分解和消融可视化直观支撑机制有效性。

## 8. 不足与局限

- **计算成本高**：最终全局细化10,000次迭代，作者也承认高斯溅射计算开销大，难以实时或大规模部署。
- **运动假设限制**：假设运动相对平滑，在极快动态或高度杂乱场景可能退化。
- **实验覆盖有限**：仅4个数据集，KITTI为驾驶场景而非无人机；缺少更多真实野外长序列和极端天气/光照测试。
- **统计严谨性不足**：未报告重复实验方差、置信区间或失败案例比例。
- **消融与超参数覆盖不足**：消融未跨数据集交叉验证；尺度阈值、损失权重等敏感性未分析。
- **对比公平性需注意**：部分已知位姿基线使用COLMAP/PI3估计位姿，且AeroGS无位姿；虽体现优势，但条件并非完全一致。
- **未定量比较动态SLAM/在线系统**：尽管相关工作讨论了动态SLAM，实验未纳入此类基线。
- **应用限制**：滚动快门、平台抖动、弱纹理和极小目标仍是无人机场景的长期难点，论文未给出这些因素的单独定量分析。

（完）
