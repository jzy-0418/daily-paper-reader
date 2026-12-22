---
title: "AERGS-SLAM: Auto-Exposure-Robust Stereo 3D Gaussian Splatting SLAM"
title_zh: AERGS-SLAM：抗自动曝光的双目3D高斯溅射SLAM
authors: "Zhou, Zhiyu, Hui, Feng, Liu, Yu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhou_AERGS-SLAM_Auto-Exposure-Robust_Stereo_3D_Gaussian_Splatting_SLAM_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 抗自动曝光的双目3D高斯SLAM，兼顾定位与逼真建图
tldr: 现有3D高斯溅射SLAM难以应对相机自动曝光引起的图像外观变化，导致定位与光度真实感建图精度下降。本文提出AERGS-SLAM，设计相机曝光网络建模曝光成像过程并与高斯溅射联合优化，构建对曝光变化鲁棒的双目SLAM框架。方法在曝光剧烈变化的真实场景中实现了可靠定位与可控曝光的逼真重建，提升了3DGS-SLAM在真实应用中的鲁棒性。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 457, \"height\": 265}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1034, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 1034, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 6, \"index\": 24, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 6, \"index\": 25, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 6, \"index\": 26, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 6, \"index\": 27, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 6, \"index\": 28, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 6, \"index\": 29, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 8, \"index\": 33, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 8, \"index\": 34, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 8, \"index\": 35, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 8, \"index\": 36, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 8, \"index\": 37, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 8, \"index\": 38, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 8, \"index\": 39, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 8, \"index\": 40, \"width\": 752, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-aergs-slam-auto-exposure-robust-stereo-3d-gaussian-splatting-slam-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 752, \"height\": 480}]"
motivation: 现有3D高斯SLAM忽略了相机自动曝光带来的外观变化，导致定位与逼真建图精度下降。
method: 提出相机曝光网络建模曝光过程，并与高斯溅射联合优化，构建对曝光变化鲁棒的双目SLAM系统。
result: 在存在曝光变化的真实场景中实现可靠定位与曝光可控的光度真实感地图重建。
conclusion: 将曝光建模引入3DGS-SLAM，提升了真实场景下的定位鲁棒性与建图可用性。
---

## Abstract
3D Gaussian splatting (3DGS) has emerged as a revolutionary scene representation in simultaneous localization and mapping (SLAM) research. However, existing research on 3DGS-based SLAM fails to accurately address the appearance variations induced by camera auto-exposure in prevalent real-world scenarios, resulting in reduced localization and photorealistic mapping accuracy. To address this issue, we propose a stereo auto-exposure-robust Gaussian splatting SLAM (AERGS-SLAM), a framework robust to such variations and enables both reliable localization and exposure-controlled photorealistic mapping. Our key contributions are two fold. Firstly, we propose a camera exposure network to model the camera exposure process, which we integrate with Gaussian splatting to achieve exposure-controlled novel view synthesis. Secondly, we exploit an illumination-robust geometric feature for localization and Gaussian map initialization, enhancing localization accuracy under exposure-varying scenarios. Extensive experiments on public datasets and our self-collected real-world dataset demonstrate that AERGS-SLAM outperforms baselines in both localization performance and photorealistic mapping quality. Our code is available at: https://github.com/zzy-2021/AERGS-SLAM.

---

## 论文详细总结（自动生成）

# AERGS-SLAM 论文总结

## 1. 核心问题与整体含义

- **研究背景**：3D高斯溅射（3DGS）已成为SLAM中革命性的场景表示，现有3DGS-SLAM方法（如MonoGS、Photo-SLAM、SEGS-SLAM）大多假设输入图像严格满足**光度一致性**。
- **核心问题**：真实相机普遍启用**自动曝光（AE）**算法以获取高质量图像，但AE会引起图像外观变化，破坏光度一致性，导致**定位精度下降**与**逼真建图质量退化**。
- **现有方案的不足**：
  - 逐图像外观嵌入（MonoGS、SEGS-SLAM）无法建模复杂的AE机制，而AE引起的外观变化本质上是**视角无关**的（源于相机曝光控制而非视角），难以用外观嵌入缓解。
  - HDR-NeRF / HDR-GS 用相机响应函数（CRF）建模曝光，但将**逐点/逐高斯辐射度到颜色的映射与渲染过程耦合**，既损害外观重建质量，又显著增加计算开销。
  - 解耦式3DGS-SLAM（如Photo-SLAM依赖ORB-SLAM3）使用手工特征，对AE引起的光照变化鲁棒性不足；且仅采用多尺度频率表示加速训练，忽略连续帧的**时序动态**。
- **整体含义**：论文提出 **AERGS-SLAM**——一个**解耦式、抗自动曝光的双目3DGS-SLAM**框架，旨在同时实现光照鲁棒的定位与曝光可控的逼真建图。

## 2. 方法论

### 核心思想
采用**解耦式流水线**：定位线程与逼真建图线程并行运行；通过**相机曝光网络（CEN）** 建模CRF，将渲染与曝光过程解耦；通过**光照鲁棒几何特征**提升定位鲁棒性；通过**时间感知滑动窗口由粗到细优化（CTFO）** 融入SLAM关键帧的时序动态。

### 关键技术细节

- **3DGS表示**：各向异性高斯椭球，参数为位置均值 P∈R³、协方差 Σ∈R⁶、球谐系数 S、不透明度 α；球谐恢复辐射度 e∈R³。通过投影与α混合渲染辐射图。
- **相机曝光网络（CEN）**：
  - 物理成像过程建模：`Ic = f(Ie·Δt)`，f 为 CRF。
  - 依据 Debevec & Malik 的CRF标定，转换到对数域：`ln f⁻¹(Ic) = ln(Ie) + ln(Δt)`。
  - 令 g(·) = (ln f⁻¹(·))⁻¹，由网络估计：`Ic = g(ln Ie + ln Δt)`；用**三个独立MLP**分别建模RGB三通道。
  - 与3DGS渲染公式结合得到曝光控制渲染方程（式8）。
  - **与HDR-GS的关键区别**：HDR-GS 将逐高斯辐射度 eᵢ 映射为逐高斯颜色 cᵢ（与渲染耦合）；本文CEN 将**逐图像辐射图 Ie** 映射为颜色图 Ic（解耦）。优势：(1) 无需重算渲染方程；(2) 复杂度仅依赖网络结构与渲染图像尺寸，而非高斯椭球数量。
  - 损失：光度损失 `Lc = (1−λ)|Ic−Ic_gt|₁ + λ(1−SSIM)`，单位曝光损失 `Lu = ‖g(0)−C0‖²₂`（固定辐射图尺度），总损失 `L = Lc + λu·Lu`。
- **光照鲁棒定位（IRL）**：
  - 采用基于学习特征的双目SLAM流水线（AirSLAM），滑动窗口内联合估计位姿与3D路标，通过局部BA最小化鲁棒核加权重投影残差。
  - 用学习式光照鲁棒特征替代ORB手工特征，提升AE场景下的匹配可靠性，进而提升残差 E(k,j) 的可信度。
  - 优化的关键帧集作为训练视角，3D路标集作为高斯椭球初始化。
- **时间感知滑动窗口由粗到细优化（CTFO）**：
  - 滑动窗口内 L 个关键帧按观测先后排序，每帧分配驻留时间 Nl。
  - 缩放函数 `αl = h(Nl) = −0.065·Nl + 8`（Nl≤100），Nl>100 时固定为1.5。
  - **新关键帧（驻留短、信息不全）用较大下采样尺度监督低频结构；老关键帧（驻留长）用小尺度保留高频细节**，动态进行优化。
- **回环检测**：检测时空分离但空间相近的关键帧，建立新2D-3D约束，用于BA校正位姿、减少轨迹漂移，进而改善建图与曝光估计。

## 3. 实验设计

### 数据集/场景
- **EuRoC MAV**：因无公开AE鲁棒SLAM数据集，作者对图像做亮度调整模拟AE变化，`Vout = A·Vint`，A 每图像在 [0.5, 1.5] 均匀随机采样。
- **自采集真实数据集**：ZED 2i 双目相机采集6个序列（S1–S6），记录了真实曝光时间用于曝光估计评估。

### Benchmark 与指标
- **定位**：全帧绝对轨迹误差的 RMSE（越低越好）。
- **逼真建图**：PSNR↑、SSIM↑、LPIPS↓（新视角合成质量）。
- **曝光估计**：估计的相对曝光时间（ms），与真实记录对比。
- **参考位姿**：自采集数据集采用 DROID-SLAM 轨迹作为参考（非真值）。

### 对比方法（7个）
- MonoGS（耦合式3DGS-SLAM SOTA）
- Photo-SLAM、SEGS-SLAM（代表性解耦3DGS方法）
- Ours + HDR-GS（用HDR-GS曝光建模替换CEN的变体）
- ORB-SLAM3（手工特征传统SLAM）
- DROID-SLAM、AirSLAM（学习增强方法）

### 消融实验
针对三个核心模块 IRL、CTFO、CEN，构造5组配置（1）无CTFO/CEN/IRL（即原Photo-SLAM）（2）无CTFO/CEN（3）无CEN（4）无CTFO（5）完整方法。

## 4. 资源与算力

- **硬件**：单台台式机，**1块 RTX 4090 24GB GPU**、Intel Core i7-13900K CPU、32GB 内存；所有方法均使用官方实现。
- **实现**：C++ + LibTorch，定位与建图模块并行运行。
- **超参**：MLP学习率 0.001，曝光时间学习率 0.02，λ=0.4，λu=0.5，C0=0.73。
- **未明确说明**：论文**未报告训练/运行时长、收敛所需迭代数、显存占用峰值**等算力细节；仅在渲染速度上给出 HDR-GS 416 FPS 与本文 3700 FPS 的对比。

## 5. 实验数量与充分性

- **实验规模**：
  - 定位定量：表1覆盖 EuRoC 6个序列 + 自采集 6个序列，共**12个序列**，对比8个方法（含本文）。
  - 建图定量：表2覆盖**12个序列**，对比5个方法。
  - 曝光估计：图7展示 S1、S2、S3 共**3个场景**的曝光时间曲线。
  - 消融：表3的**5组配置** × **2个数据集**（EuRoC、自采集）。
  - 定性：图6多方法渲染对比、图8曝光可控渲染对比（3个 Δt 值）。
- **充分性评价**：
  - 覆盖较全面：定位、建图、曝光估计、消融、定性渲染均有，且同时使用公开与自采真实数据。
  - **公平性考量**：所有基线使用官方实现并在相同处理后的EuRoC上评测；但**自采集数据的参考轨迹来自DROID-SLAM而非真值**，存在参考偏差风险。
  - EuRoC的AE模拟仅为**全局亮度缩放**，与真实AE的局部非线性、自动增益/白平衡耦合等机制存在差距，模拟真实度有限。
  - 部分基线（MonoGS、Photo-SLAM）在多序列上运行失败（标记X），可能影响方法间可比性的完整性。

## 6. 主要结论与发现

- **定位**：AERGS-SLAM 在处理的 EuRoC 上取得优于所有3DGS基线的定位精度，且**在所有序列上均成功运行**，验证学习式光照鲁棒特征的鲁棒性；在自采集数据上定位精度显著优于所有基线。
- **建图**：PSNR/SSIM/LPIPS 优于 Photo-SLAM（无曝光机制）、SEGS-SLAM（外观嵌入）、MonoGS（可学习曝光参数）；优于将逐高斯辐射度映射为颜色的 HDR-GS，说明**逐图像辐射图→RGB 的解耦映射更有效**。
- **曝光估计**：能同步估计随帧变化的真实曝光时间，估计值比 HDR-GS 更接近真值；曝光可控渲染质量更高，且渲染速度约为 HDR-GS 的**近10倍**（3700 FPS vs 416 FPS）。
- **消融结论**：IRL 显著降低 RMSE 并间接提升 PSNR；CEN 使 EuRoC PSNR 提升超 5 dB；CTFO 提升建图质量；三者协同达到最佳。
- **总体结论**：将曝光建模引入3DGS-SLAM，能提升真实曝光变化场景下的定位鲁棒性与建图可用性。

## 7. 优点

- **问题定位准确且具现实意义**：首次系统性针对3DGS-SLAM中的相机自动曝光问题提出解耦建模方案。
- **方法创新点清晰**：
  - CEN 将渲染与曝光**解耦**，避免重算渲染方程，复杂度与高斯数量无关，兼顾精度与效率（渲染提速约10倍）。
  - 复用/引入学习式光照鲁棒特征（AirSLAM）替代手工ORB，直接改善BA残差可靠性。
  - CTFO 提出**时间感知**的滑动窗口由粗到细策略，区分新旧关键帧的时序信息，区别于固定的多尺度频率递进。
- **实验设计较全面**：公开+自采双数据、定位/建图/曝光估计多维度、含替换模块的对比变体（Ours+HDR-GS）与消融，代码开源。
- **工程价值**：解耦流水线并行运行，兼顾实时性与精度；支持曝光可控的新视角合成（可操作辐射图调节 Δt）。

## 8. 不足与局限

- **AE模拟真实性有限**：EuRoC上的AE通过全局亮度缩放模拟，无法反映真实AE算法的局部非线性、曝光-增益耦合、白平衡联动等复杂机制。
- **自采集数据缺真值**：参考轨迹来自 DROID-SLAM 而非外部真值（如动捕/Mocap），存在参考偏差风险，定量结论的绝对可信度受限。
- **定位模块依赖外部系统**：直接采用 AirSLAM 默认设置，未针对曝光场景做专门的端到端联合优化；论文未报告与 AirSLAM 在定位精度上的显著改进幅度（部分序列本文与AirSLAM接近甚至略差，如 S5 0.523 vs 0.478）。
- **算力与效率信息不完整**：未报告训练时长、迭代次数、显存占用、定位/建图线程的实时帧率等关键工程指标；FPS 对比仅针对曝光渲染环节。
- **实验覆盖**：未涉及动态场景、极端低光/高动态范围（HDR）真实场景；自采集序列数量（6个）与场景多样性有限；缺少对 CRF 单调可逆假设失效情形的讨论。
- **潜在偏差**：部分基线在多序列运行失败（X），可能因实现/调参问题影响对比公平性；曝光估计评估仅在图7展示3个场景，样本量偏小。

（完）
