---
title: "VIRD: View-Invariant Representation through Dual-Axis Transformation for Cross-View Pose Estimation"
title_zh: VIRD：基于双轴变换的视角不变表示用于跨视角位姿估计
authors: "Park, Juhye, Lee, Wooju, Hong, Dasol, Sung, Changki, Seo, Youngwoo, Kang, Dongwan, Myung, Hyun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Park_VIRD_View-Invariant_Representation_through_Dual-Axis_Transformation_for_Cross-View_Pose_Estimation_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 5.0
evidence: 面向GNSS退化场景的地面-卫星跨视角位姿估计
tldr: GNSS在遮挡与多径环境下性能退化，跨视角位姿估计通过将地面图像与地理参考卫星图像匹配来实现全局定位，但两视角间视差巨大、空间对应稀缺。本文提出VIRD，对卫星视角施加极坐标变换以促进水平对应，并构建视角不变的跨视角表征。实验表明该方法在跨视角位姿估计上取得更优精度，为卫星与相机互补的全局定位提供了有效途径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 812, \"height\": 712}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1374, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1374, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 1424, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 1374, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 1374, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 918, \"height\": 282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 4096, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 4096, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 3942, \"height\": 1392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 4, \"index\": 24, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 4, \"index\": 27, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 8, \"index\": 29, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 8, \"index\": 33, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 8, \"index\": 34, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 8, \"index\": 35, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 8, \"index\": 36, \"width\": 1994, \"height\": 1994}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 8, \"index\": 37, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 8, \"index\": 38, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 8, \"index\": 39, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 8, \"index\": 40, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 8, \"index\": 42, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 8, \"index\": 43, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 8, \"index\": 44, \"width\": 1024, \"height\": 256}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-park-vird-view-invariant-representation-through-dual-axis-transformation-for-cross-view-pose-estimation-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 8, \"index\": 45, \"width\": 1994, \"height\": 1994}]"
motivation: GNSS在遮挡与多径下易退化，而地面与卫星视角差异大、空间对应有限，制约跨视角定位精度。
method: 提出VIRD，通过极坐标等双轴变换构造视角不变表示，增强地面图像与卫星图像间的空间对应。
result: 在跨视角位姿估计任务上优于现有方法，提升了卫星辅助全局定位精度。
conclusion: 该方法以相机-卫星跨视角匹配替代GNSS，为互补传感器定位提供思路，但未涉及惯性等紧耦合融合。
---

## Abstract
Accurate global localization is critical for autonomous driving and robotics, but GNSS-based approaches often degrade due to occlusion and multipath effects. As an emerging alternative, cross-view pose estimation predicts the 3-DoF camera pose corresponding to a ground-view image with respect to a geo-referenced satellite image. However, existing methods struggle to bridge the significant viewpoint gap between the ground and satellite views mainly due to limited spatial correspondences. We propose a novel cross-view pose estimation method that constructs view-invariant representations through dual-axis transformation (VIRD). VIRD first applies a polar transformation to the satellite view to facilitate horizontal correspondence, then uses context-enhanced positional attention on the ground and polar-transformed satellite features to mitigate vertical misalignment, explicitly bridging the viewpoint gap. To further strengthen view invariance, we introduce a view-reconstruction loss that encourages the derived representations to reconstruct the original and cross-view images. Experiments on the KITTI and VIGOR datasets demonstrate that VIRD outperforms the state-of-the-art methods without orientation priors, reducing median position and orientation errors by 50.7% and 76.5% on KITTI, and 18.0% and 46.8% on VIGOR, respectively.

---

## 论文详细总结（自动生成）

# VIRD 论文中文总结

## 1. 核心问题与整体含义

- **研究背景**：自动驾驶与移动机器人需要全局定位，但 GNSS 在密集城区易受遮挡和多径效应影响而退化。跨视角位姿估计（CVPE）通过将地面图像与地理参考卫星图像匹配，预测地面相机的 3-DoF 位姿，是 GNSS 退化场景下的重要替代方案。
- **核心问题**：地面视角与卫星视角之间存在显著视点差，主要表现为图像平面上的**水平轴错位**与**垂直轴错位**，导致跨视角空间对应稀缺。现有语义/对比学习方法偏重语义相似性、忽略空间对应；极坐标变换只解决水平对应；投影变换依赖相机参数且对建筑等垂直结构易产生严重伪影。
- **整体含义**：论文提出 VIRD，通过“双轴变换”显式构建视角不变表示，在无方向先验条件下完成 360° 全向 3-DoF 跨视角位姿估计，为卫星图像辅助的全局定位提供更稳健的视觉匹配方案。

## 2. 方法论

- **核心思想**：对卫星特征先做极坐标变换建立水平对应，再用上下文增强位置注意力（CEPA）学习共享虚拟垂直坐标上的垂直对应，最后以视角重建损失增强描述子的视角不变性，并通过“粗匹配 + 残差回归”得到最终位姿。
- **特征提取与极坐标变换**：
  - 地面图像 \(I_g\) 与卫星图像 \(I_s\) 经预训练 CNN 提取特征 \(F_g\in\mathbb{R}^{C\times H\times W_g}\)、\(F_s\in\mathbb{R}^{C\times A\times A}\)。
  - 对每个候选位置，以卫星特征上的候选点为中心做极坐标重采样，将方位角映射到水平轴、径向距离映射到垂直轴，得到 \(F_{s2p}\)；变换宽度设为 \(W_s=\frac{2\pi}{HFoV}\cdot W_g\)，以适配不同水平视场。
- **上下文增强位置注意力（CEPA）**：
  - 定义共享虚拟位置编码 \(P_a\)、地面位置编码 \(P_g\)、卫星位置编码 \(P_{s2p}\)，通过位置注意力计算各视图到共享虚拟垂直轴的权重：\(A_v=\mathrm{softmax}((P_aW^Q_v)(P_vW^K_v)^\top/\sqrt{d_k})\)。
  - 地面权重进一步用地面上下文增强：\(A_g'=A_g+\mathrm{Softmax}(\Phi(A_g\oplus F_g))\)，其中 \(\Phi\) 为卷积层，\(\oplus\) 为通道拼接，残差连接帮助梯度流动。
  - 用 \(A_g'\) 和 \(A_{s2p}\) 对地面与极坐标卫星特征沿垂直方向加权求和，得到垂直变换后的 \(F_g'\)、\(F_{s2p}'\)。该过程不依赖相机参数，并可适应不同水平方向的垂直结构变化。
- **垂直方向编码与描述子**：对 \(F_g'\)、\(F_{s2p}'\) 沿垂直方向用共享 MLP 压缩，保留宽度信息并展平，得到方向感知的一维描述子 \(D_g\)、\(D_{s2p}\)。
- **视角重建损失**：在真实位姿 \(p^*\) 下将卫星描述子水平移位并裁剪以对齐地面描述子；解码器 \(G_{i\to j}\) 分别重建原视图和跨视图。损失包括原视图重建 \(L_{origin}\) 与跨视图重建 \(L_{cross}\)，均采用 \(\ell_1\) 损失，\(L_{recon}=\alpha_1L_{origin}+\alpha_2L_{cross}\)，促使描述子保留跨视角共享结构。
- **匹配与回归**：
  - 用余弦相似度将地面描述子与候选位姿卫星描述子匹配，训练采用 InfoNCE 损失；推理时取相似度最大的候选位姿 \(p_m\)。
  - 回归模块根据 \(D_g\) 与 \(D_{p_m}\) 的差异及 \(p_m\) 预测残差 \(\Delta p=(\Delta x,\Delta y,\Delta\theta)\)，最终位姿 \(p_{final}=p_m+\Delta p\)，以 \(\ell_2\) 损失训练。
  - 总损失为 \(L=L_{recon}+L_{match}+L_{reg}\)，各模块端到端联合优化。

## 3. 实验设计

- **数据集/场景**：
  - **KITTI**：前视地面图像，配对 100 m×100 m、0.20 m/pixel 卫星图像，相机位于中心 40 m×40 m 区域；随机采样 \([-\pi,\pi)\) 方向以模拟无方向先验；分 same-area 与 cross-area。
  - **VIGOR**：地面全景与 70 m×70 m 卫星图像，使用正样本对；分 same-area/cross-area，并评估方向已知（aligned）与方向未知（unaligned，全 360°）设置。
- **Benchmark 与指标**：位置误差（m）和方向误差（°）的均值/中位数；KITTI 额外报告横向/纵向 R@1m、R@5m 及方向 R@1°、R@5°。
- **对比方法**：HighlyAccurate、SliceMatch、CCVPE、DenseFlow*、FG2*、MCC、HC-Net、FG2† 等；使用 VGG16、EfficientNet-B0 等 backbone，部分基线结果由官方实现复现（*）。
- **主要实验组**：KITTI same/cross-area（表1）；VIGOR same/cross-area × aligned/unaligned（表2）；双轴变换消融（表3）；模型组件消融（表4）；方向噪声鲁棒性（图6）；注意力与重建可视化（图5）。

## 4. 资源与算力

- 文中明确：训练 10 epochs，使用 **NVIDIA RTX A5000 GPU**、Adam 优化器、学习率 \(10^{-4}\)、batch size 4。
- **未明确说明**：GPU 数量（原文为“an NVIDIA RTX A5000 GPU”，倾向单卡但未明确）、训练总时长、显存占用、参数量、FLOPs 或推理时延；补充材料未包含在提取文本中，相关细节无法确认。

## 5. 实验数量与充分性

- 实验组数量较多：覆盖两个数据集、多个区域划分、两个 backbone、方向已知/未知设置；包含双轴变换消融、重建/回归组件消融、方向噪声鲁棒性实验和可视化分析。
- **充分性**：总体较充分，能支撑“双轴变换 + 重建损失有效”的结论；相同 backbone 下与基线比较，部分基线复现，公平性较好。
- **局限**：消融主要在 KITTI + VGG16 + cross-area 上完成，缺少 VIGOR 消融；未报告多次运行方差或显著性检验；未报告推理成本；部分对比使用更强 DINOv2 backbone，FG2† 使用两步推理；VIGOR aligned 设置下 FG2 优于 VIRD，说明并非所有设置均最优；随机方向设置与真实先验误差分布仍有差异。

## 6. 主要结论与发现

- 在无方向先验设置下，VIRD 在 KITTI 和 VIGOR 上总体优于现有方法：KITTI cross-area 中位位置/方向误差分别降低 **50.7%** 和 **76.5%**；VIGOR unaligned cross-area 分别降低 **18.0%** 和 **46.8%**。
- 双轴变换有效：Polar+PA 优于投影变换和纯极坐标；Polar+CEPA 进一步降低中位位置误差，说明上下文增强的垂直对应建模有效。
- 视角重建损失显著提升方向精度，同时使用原视图与跨视图重建时平均方向误差降低约 **39.1%**；重建结果能保留道路布局和建筑轮廓，过滤车辆、支路等跨视角不一致内容。
- 回归模块提升中位精度（约 0.85 m、0.83°），但可能使平均方向误差略增，作者解释为方向更精细后，错误反向预测会离真值更远。
- 对方向噪声更鲁棒；在 VIGOR aligned 设置下，FG2 仍具优势，VIRD 的主要优势集中在无方向先验/全向搜索场景。

## 7. 优点

- **显式空间对应建模**：水平极坐标变换 + 垂直 CEPA，直接针对地面-卫星视点差，而非仅依赖语义相似性。
- **无需相机参数**：CEPA 通过共享虚拟垂直轴学习跨视角垂直变换，避免投影变换对相机标定和深度的依赖。
- **上下文自适应**：地面注意力权重经局部上下文增强，可适应不同水平方向的建筑、道路等垂直结构变化。
- **视角重建损失**：以重建原视图和跨视图约束描述子视角不变性，思路清晰且与匹配任务互补。
- **端到端粗到精框架**：全局描述子匹配 + 残差回归，兼顾全向搜索与精细位姿。
- **实验较扎实**：多数据集、多 backbone、多 split、消融和噪声鲁棒性分析较完整，并提供注意力/重建可视化。

## 8. 不足与局限

- **位姿假设受限**：仅估计 3-DoF，假设 pitch/roll 可忽略；地面图像假设圆柱投影，KITTI 为有限水平视场前视图，VIGOR 为全景，跨数据集泛化仍需验证。
- **依赖地理参考卫星图像与候选网格**：需要预先地理配准的卫星图，推理需在候选位姿网格上匹配，候选数量较大时计算开销可能显著；文中未报告推理时延和显存。
- **CEPA 的共享虚拟轴假设**：默认不同水平方向可映射到统一垂直坐标，对高度变化剧烈、遮挡严重或非典型城市场景可能不足。
- **重建损失依赖真值位姿**：训练时需 GT pose 做对齐和极坐标卫星图生成，且 \(\alpha_1,\alpha_2\) 等权重未在正文给出。
- **实验覆盖有限**：仅在 KITTI/VIGOR 两个数据集上验证，缺少天气、季节、昼夜、传感器噪声、真实 GNSS 退化闭环等更复杂场景；未与 LiDAR 融合方法比较。
- **公平性与完整性**：部分基线使用更强 backbone 或两步推理；VIGOR aligned 下 FG2 更优；消融未覆盖 VIGOR；缺少方差/显著性统计和计算成本分析。
- **应用限制**：未来需扩展到 6-DoF、空地场景及更紧耦合的多传感器融合；当前方法仍是视觉-卫星匹配定位，不直接解决 GNSS 与惯性等紧耦合融合问题。

（完）
