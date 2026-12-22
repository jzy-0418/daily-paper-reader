---
title: Hierarchical Visual Relocalization with Nearest View Synthesis from Feature Gaussian Splatting
title_zh: 基于特征高斯溅射最近视角合成的层次化视觉重定位
authors: "Tao, Huaqi, Liu, Bingxi, Chen, Guangcheng, Tang, Fulin, He, Li, Zhang, Hong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_Hierarchical_Visual_Relocalization_with_Nearest_View_Synthesis_from_Feature_Gaussian_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 7.0
evidence: 基于特征高斯溅射的相机位姿重定位估计
tldr: 视觉重定位在重访已知场景时需估计相机位姿，但现有基于点的层次化方法受稀疏图像观测与弱特征匹配限制。本文提出SplatHLoc，以特征高斯溅射作为场景表示，并引入自适应视角检索合成更贴近查询视角的虚拟候选图像，从而改善初始位姿估计与后续特征匹配。方法在重定位精度上优于现有点式层次化方案，展示了高斯表示在相机位姿估计任务中的潜力。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 597, \"height\": 228}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 993, \"height\": 649}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 590, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 486, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 559, \"height\": 370}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 580, \"height\": 366}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 515, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 960, \"height\": 540}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 750, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 750, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 750, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 750, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 480, \"height\": 270}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 1848, \"height\": 1053}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-hierarchical-visual-relocalization-with-nearest-view-synthesis-from-feature-gaussian-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 1848, \"height\": 1053}]"
motivation: 基于点的层次化重定位受限于稀疏数据库图像和弱特征匹配，位姿估计精度不足。
method: 以特征高斯溅射表示场景，通过自适应视角检索合成接近查询视角的虚拟图像以提升初始位姿估计。
result: 在稀疏图像观测条件下提升了视觉重定位的位姿估计精度，优于现有点式层次化方法。
conclusion: 表明特征高斯溅射可作为有效场景表示服务于相机位姿估计与重定位任务。
---

## Abstract
Visual relocalization is a fundamental task in the field of 3D computer vision, estimating a camera's pose when it revisits a previously known scene. While point-based hierarchical relocalization methods have shown strong scalability and efficiency, they are often limited by sparse image observations and weak feature matching. In this work, we propose SplatHLoc, a novel hierarchical visual relocalization framework that uses Feature Gaussian Splatting as the scene representation. To address the sparsity of database images, we propose an adaptive viewpoint retrieval method that synthesizes virtual candidates with viewpoints more closely aligned with the query, thereby improving the accuracy of initial pose estimation. For feature matching, we observe that Gaussian-rendered features and those extracted directly from images exhibit different strengths across the two-stage matching process: the former performs better in the coarse stage, while the latter proves more effective in the fine stage. Therefore, we introduce a hybrid feature matching strategy, enabling more accurate and efficient pose estimation. Extensive experiments on both indoor and outdoor datasets show that SplatHLoc enhances the robustness of visual relocalization, setting a new state-of-the-art.

---

## 论文详细总结（自动生成）

# SplatHLoc 论文中文总结

## 1. 核心问题与整体含义

- **研究任务**：视觉重定位（Visual Relocalization），即在已知场景中根据查询图像估计相机的 6-DoF 位姿，广泛应用于机器人、AR、自动驾驶等。
- **背景与瓶颈**：现有方法大致分为结构基（SfM + PnP）、回归基和渲染基。层次化结构基方法（如 HLoc）扩展性好、效率高，但受限于**数据库图像视角稀疏**和**特征匹配能力弱**；当缺少与查询视角接近的参考图像时，2D-2D/2D-3D 对应关系不可靠，初始位姿误差大。
- **论文整体含义**：提出 **SplatHLoc**，以 **Feature Gaussian Splatting（FGS，特征高斯溅射）** 作为场景表示，利用其新视角合成与特征渲染能力，合成更接近查询视角的虚拟参考视图，并设计混合特征匹配策略，从而提升层次化视觉重定位的鲁棒性和精度。

## 2. 方法论

### 2.1 核心思想

- 用 FGS 同时表示场景的**颜色、深度和特征场**；
- 在检索阶段，通过**自适应由粗到细视角检索**，在初始检索视角附近扰动并渲染虚拟视图，寻找与查询更接近的参考视角；
- 在匹配阶段，利用**渲染特征做粗匹配、图像半稠密特征做细匹配**，弥补渲染特征与查询图像特征之间的“特征鸿沟”；
- 最后通过深度图将 2D-2D 匹配提升为 2D-3D，使用 RANSAC-PnP 估计并迭代精化位姿。

### 2.2 FGS 场景表示与训练

- 高斯基元由 SfM 点云初始化，每个高斯基元包含中心、旋转四元数、尺度、不透明度、颜色和特征向量。
- 训练时联合优化辐射场与特征场：
  - 图像编码器采用 SuperPoint，输出特征维度 \(C=256\)；
  - FGS 渲染低维特征 \(C'=64\)，再通过一个 \(3\times3\) 卷积的**场景特定特征解码器**恢复到 256 维，并双线性插值到图像特征分辨率；
  - 损失为光度损失与特征损失的加权和：
    \[
    L = L_{\text{rgb}} + \gamma L_{\text{feat}}
    \]
    其中 \(L_{\text{rgb}}\) 为 L1 与 D-SSIM 的组合，\(L_{\text{feat}}\) 为渲染特征与图像编码特征的 L1 损失。
- 低维特征渲染 + 特征解码器的设计用于降低地图存储、训练显存和渲染开销。

### 2.3 自适应由粗到细视角检索

- **粗检索**：使用 VPR 模型（MixVPR）对查询图像检索 top-\(k_1\) 候选，再用轻量稀疏匹配器（SuperPoint + LightGlue）做几何验证，选择内点数最多的候选参考图像。
- **细检索触发条件**：若最高内点数低于阈值，说明共视性不足，则进入细检索。
- **细检索**：对初始检索位姿施加随机扰动，在角度 \(a^\circ\) 和距离 \(b\) m 范围内生成 \(k_2\) 个虚拟视角，并由 FGS 渲染虚拟关键帧；随后重新检索 \(k_3\) 个候选并再次几何验证，选出与查询最对齐的虚拟参考视图。
- 参数关系为 \(k_3 < k_1 \le 10 < k_2 \le 150\)。通过控制几何验证次数和逐步缩小搜索空间，保持整体效率。
- 该方法相当于“按需合成最近视角”，避免像 GPVK-VL 那样预先扩充大量虚拟关键帧导致存储和搜索开销。

### 2.4 混合由粗到细特征匹配

- **粗匹配：使用 FGS 渲染特征**
  - 查询图像特征 \(F_t\) 与渲染特征 \(F_r^{high}\) 计算相似度矩阵：
    \[
    S_c = \frac{1}{\tau}\langle F_t, F_r^{high}\rangle
    \]
  - 对相似度矩阵分别做行、列 Softmax，得到双向匹配概率；
  - 使用互最近邻（MNN）过滤和置信度阈值 \(\theta\) 得到粗匹配集合。
  - 动机：渲染特征包含多视角信息，避免从渲染图像中重新提取特征带来的误差累积，适合块级/粗级匹配。
- **细匹配：使用半稠密匹配器**
  - 使用 JamMa 作为半稠密匹配器，从查询图像和渲染图像中提取 1/2 分辨率的细特征；
  - 对每个粗匹配位置裁剪局部特征窗口，计算相关性矩阵并做双向 Softmax；
  - 通过半稠密匹配器的解码器、MNN 过滤和亚像素精化，得到像素级细匹配。
  - 动机：渲染特征与查询图像特征存在特征鸿沟，难以建模精细几何关系；直接从图像提取的细特征更适合细匹配。

### 2.5 重定位流程

1. 检索并几何验证得到参考图像及其相机内外参；
2. 由 FGS 渲染参考视角的颜色图和深度图；
3. 用混合匹配器建立查询图像与渲染图像之间的 2D-2D 对应；
4. 利用渲染深度图将 2D-2D 对应提升为 2D-3D 对应：
   \[
   X_r = T \cdot \left(D_r(x_r)\cdot K^{-1}[x_r;1]^T\right)
   \]
5. 使用 RANSAC-PnP 估计初始 6-DoF 位姿；
6. 从估计位姿重新渲染颜色和深度图，再次匹配并重估位姿，迭代精化。室内 7-Scenes/12-Scenes 迭代 4 次，室外 Cambridge 迭代 2 次。

## 3. 实验设计

### 3.1 数据集与评价指标

- **7-Scenes**：7 个室内场景，手持 Kinect RGB-D，分辨率 \(640\times480\)，小尺度、纹理和几何多样。
- **12-Scenes**：12 个室内房间、4 个大场景，RGB-D 扫描，覆盖不同光照、布局和物体布置。
- **Cambridge Landmarks**：5 个室外场景，手机拍摄，包含大尺度、动态物体、光照变化和运动模糊。
- **指标**：
  - 中位平移误差（cm）和中位旋转误差（°）；
  - 召回率：位姿误差低于给定阈值的查询比例，如 R@[2cm, 2°]、R@[5cm, 5°]、R@[5m, 10°]。

### 3.2 对比方法

- **结构基**：AS (SIFT)、HLoc (SP+SG)、DVLAD+R2D2；
- **回归基**：DSAC*、ACE、NBE+SLD、GLACE、NeuMap、Marepo 等；
- **NeRF 渲染基**：DFNetS50、CrossFire、PNeRFLoc、NeRFMatch；
- **高斯溅射渲染基**：GSplatLoc、ACE+GS-CPR、LoGS、RAP ref、STDLoc；
- **效率与映射对比**：主要与 STDLoc 比较运行时、地图大小、映射时间和 GPU 显存；
- **消融对比**：SP+LightGlue、FGS-Matcher、ELoFTR、JamMa 及其粗/细阶段组合。

### 3.3 主要实验结果

- **7-Scenes**：SplatHLoc 平均中位误差 **0.55 cm / 0.17°**，优于 STDLoc 的 0.76/0.24、LoGS 的 0.76/0.24、ACE+GS-CPR 的 0.78/0.25 等。
- **12-Scenes**：SplatHLoc 平均误差 **0.3 cm / 0.14°**，R@[2cm,2°] 为 **97.3%**；优于 DSAC*、Marepo、ACE 等，但 R@ 略低于 ACE+GS-CPR 的 98.7%。
- **Cambridge Landmarks**：SplatHLoc 平均误差 **9 cm / 0.13°**，优于 STDLoc 的 10/0.14、LoGS 的 10/0.20、HLoc 的 11/0.21 等；但部分场景如 College 略逊于 STDLoc。
- **初始位姿**：SplatHLoc init 在室内明显优于传统结构基方法，但在室外平均误差 17 cm/0.25° 仍弱于 HLoc 的 11/0.21；精化后反超，说明迭代精化是关键。
- **消融结果**：
  - Stairs 场景中，基线 MixVPR + SP+LightGlue 为 1.82 cm/0.49°、R@[5cm,5°] 75.5%；加入自适应检索后为 1.57/0.45、80.5%；加入混合匹配后为 1.14/0.33、84.0%；二者结合达到 1.03/0.30、91.9%。
  - 粗/细阶段替换实验表明：**渲染特征用于粗匹配、半稠密匹配器特征用于细匹配**效果最佳；反过来使用半稠密粗特征 + 渲染细特征会下降。
- **效率结果**：
  - 7-Scenes 上总运行时间低于 STDLoc，迭代精化约快一倍；
  - 初始位姿估计在前六个场景略慢于 STDLoc，但 STDLoc 需要采样高斯球并训练场景特定检测器；在低纹理 Stairs 场景中其初始化甚至超过 SplatHLoc 总时间；
  - 特征解码器使 SplatHLoc 每个高斯特征维度为 64，而 STDLoc 为 256。
- **映射开销（Chess 场景）**：
  - SplatHLoc：地图大小 353.21 MB，映射时间约 46 分钟，峰值显存约 4 GB；
  - STDLoc：904.02 MB，约 146 分钟，约 12 GB。

## 4. 资源与算力

- 论文明确说明所有实验在**单张 NVIDIA RTX 3090 GPU** 的服务器上完成。
- 训练阶段每个场景训练 **30,000 步**，特征场学习率 0.001，使用 gsplat 优化；文中未明确给出所有场景的总训练 GPU 小时数。
- 映射分析表给出了 Chess 场景的映射时间约 **46 分钟**、峰值显存约 **4 GB**。
- 论文未明确说明是否使用多卡并行、CPU 配置、总实验运行时长或重复实验次数。
- 运行时分析仅覆盖 7-Scenes，未报告 Cambridge/12-Scenes 的完整运行时。

## 5. 实验数量与充分性

- **实验规模**：
  - 3 个公开数据集上的主实验：7-Scenes、12-Scenes、Cambridge Landmarks；
  - 与结构基、回归基、NeRF 渲染基、GS 渲染基等多类方法对比；
  - 2 组消融实验：自适应检索与混合匹配模块消融；粗/细匹配阶段特征来源消融；
  - 运行时分析、映射开销分析、定性可视化与轨迹误差可视化；
  - 同时报告初始位姿与精化后位姿，便于分析各阶段贡献。
- **充分性**：
  - 覆盖室内外、小尺度和大尺度场景，基线较全面，主结论有较强支撑；
  - 消融实验验证了两个核心模块及“渲染特征粗匹配 + 图像特征细匹配”的设计判断；
  - 效率与地图存储分析补充了实际部署价值。
- **不足与公平性注意**：
  - 自适应检索的消融主要在 Stairs 单一低纹理场景进行，未覆盖多个场景；
  - 未系统分析扰动范围 \(a,b\)、候选数 \(k_1,k_2,k_3\)、内点阈值等超参数的敏感性；
  - 未报告多次运行的均值/方差或误差棒，统计显著性未知；
  - 不同方法使用不同场景表示、训练数据和离线训练成本，比较并非完全等资源；
  - 部分对比数字来自不同论文设置，且表中存在缺失或四舍五入；
  - 运行时对比仅与 STDLoc 在 7-Scenes 上进行，未覆盖所有方法和大场景；
  - 12-Scenes 上初始 R@ 明显低于 ACE，精化后仍略低于 ACE+GS-CPR，说明并非所有指标都绝对领先。

## 6. 主要结论与发现

- SplatHLoc 在 7-Scenes 和 Cambridge Landmarks 上取得新的 SOTA 或极具竞争力的结果，在 12-Scenes 上精度接近最优。
- **自适应由粗到细视角检索**能有效缓解数据库视角稀疏问题，尤其在低纹理区域提升明显。
- **渲染特征更适合粗匹配，图像半稠密特征更适合细匹配**；混合匹配策略优于单独使用 FGS-Matcher 或半稠密匹配器。
- 利用 FGS 渲染深度图将 2D-2D 匹配提升为 2D-3D，并结合 RANSAC-PnP 与迭代渲染-匹配-精化，可显著改善初始位姿。
- 特征压缩与特征解码器设计显著降低地图大小、映射时间和 GPU 显存，整体效率优于 STDLoc。
- 方法对弱纹理和光照变化具有一定鲁棒性，但性能仍依赖 FGS 地图质量与数据库图像覆盖。

## 7. 优点

- **表示新颖且实用**：将 FGS 同时用于视角检索、特征匹配和深度提升，充分发挥颜色、深度、特征多模态渲染能力。
- **按需合成最近视角**：不是预先扩充数据库，而是在初始检索不可靠时扰动并渲染虚拟视图，兼顾精度与存储效率。
- **对特征鸿沟的观察有价值**：明确指出渲染特征与图像特征在粗/细匹配阶段的不同优势，并用消融实验验证。
- **混合匹配设计合理**：粗匹配利用 FGS 的多视角特征，细匹配利用半稠密匹配器的像素级能力，兼顾鲁棒性与精度。
- **效率优化明显**：低维特征渲染 + 场景特征解码器降低地图大小、映射时间和显存；运行时优于 STDLoc。
- **实验较全面**：涵盖室内外三个数据集、多类基线、初始/精化结果、消融、运行时和映射开销。
- **工程可复现性较好**：给出了主要网络、匹配器、优化库、迭代次数和关键超参数，并提供项目页面。

## 8. 不足与局限

- **依赖 FGS 地图质量**：性能受训练图像数量、视角覆盖和 SfM/COLMAP 重建质量影响；稀疏或弱纹理场景可能退化。
- **需要逐场景训练**：每个场景需 30,000 步 FGS 训练，虽然映射时间已优化，但仍不是免训练方法；大规模场景需分块扩展。
- **超参数与触发策略敏感性未充分研究**：虚拟视角扰动范围、检索候选数、内点阈值等对性能的影响缺少系统分析。
- **室外初始位姿仍偏弱**：SplatHLoc init 在 Cambridge 上弱于 HLoc，最终依赖迭代精化；部分场景如 College 不如 STDLoc。
- **并非所有指标绝对领先**：12-Scenes 的 R@[2cm,2°] 略低于 ACE+GS-CPR；初始召回率明显低于 ACE。
- **实验统计性不足**：缺少多次运行方差、误差棒和失败案例分析；消融场景覆盖有限。
- **应用限制**：渲染图像可能存在 floaters/伪影，细匹配仍使用渲染图像；动态物体、极端光照和大尺度场景的鲁棒性仍需更多验证。
- **系统复杂度与依赖**：依赖 VPR、稀疏匹配器、半稠密匹配器、FGS 训练和 PnP 等多个模块，误差可能逐级传播；实际部署需考虑内存、延迟和维护成本。

（完）
