---
title: "VGA: Empowering Aerial-Ground Localization by Visual Geometry Alignment"
title_zh: VGA：通过视觉几何对齐实现空-地定位
authors: "Lin, Tao Jun, Shi, Yujiao, Li, Hongdong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lin_VGA_Empowering_Aerial-Ground_Localization_by_Visual_Geometry_Alignment_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 4.0
evidence: 联合标定与BEV对齐的六自由度跨视角定位
tldr: 空-地视觉定位受场景尺度与视角差异影响而十分困难，且两视图往往未经标定。本文提出VGA统一框架，联合学习相机标定与鸟瞰投影，利用单目透视场推断的全局重力对齐先验，并在共享BEV平面中通过Procrustes对齐补全方位角，从而估计六自由度相对位姿。推理阶段进一步联合优化相对位姿，实验显示该方法在未标定条件下取得更准确的定位结果。该工作展示了标定学习与几何对齐联合对跨视角定位的价值。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 638, \"height\": 359}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 465, \"height\": 374}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 644, \"height\": 388}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 610, \"height\": 443}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 545, \"height\": 307}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 6, \"index\": 6, \"width\": 780, \"height\": 413}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 6, \"index\": 7, \"width\": 619, \"height\": 374}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 455, \"height\": 325}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 705, \"height\": 320}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 610, \"height\": 370}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 670, \"height\": 440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 670, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 798, \"height\": 309}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 484, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 750, \"height\": 316}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 778, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 771, \"height\": 496}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 765, \"height\": 526}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 764, \"height\": 455}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 760, \"height\": 455}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-vga-empowering-aerial-ground-localization-by-visual-geometry-alignment-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 795, \"height\": 450}]"
motivation: 空中与地面视图在场景尺度和视角上差异显著，且相机未标定，使跨视角六自由度相对位姿估计十分困难。
method: 提出VGA统一框架，联合学习相机标定与BEV投影，融合重力对齐先验与BEV平面Procrustes对齐。
result: 在未标定的空-地视图上联合优化相对位姿，取得更准确的六自由度定位结果。
conclusion: 该工作表明将标定学习与几何对齐结合可显著提升跨视角视觉定位的实用性。
---

## Abstract
Aerial-ground visual localization is a challenging task due to the significant differences in scene scale and view point captured between two views. In this work, we explore the practical benefit of jointly learning camera calibration and bird's-eye-view (BEV) projection for estimating full 6 Degrees-of-freedom relative camera pose between uncalibrated aerial and ground views. We present Visual Geometry Alignment (VGA), a unified framework that jointly learns a global gravity-alignment prior inferred from dense monocular perspective fields, and a planar alignment prior complementing the unobserved azimuth angle through Procrustes alignment in a shared BEV plane. At inference, we jointly refine the relative camera pose by integrating the predicted per-camera gravity alignment and relative planar azimuth angle, yielding improved orientation and translation alignment from visual input with extreme wide base-lines and limited overlap. We evaluate our method on challenging MatrixCity, ACC-NVS1 and ULTRRA ground-aerial pairs, demonstrating that optimizing with learned geometric priors can further improve the camera pose estimation across diverse altitudes and environment.

---

## 论文详细总结（自动生成）

# VGA：通过视觉几何对齐实现空-地定位——论文总结

## 1. 核心问题与整体含义

- **研究问题**：估计未标定航拍（aerial/UAV）图像与地面（ground）图像之间的完整 **6-DoF 相对相机位姿**，即相对旋转与平移，同时处理两视图间巨大的场景尺度差异、视角差异、外观差异和有限重叠。
- **背景与动机**：
  - 地面图像通常接近水平视角，航拍图像为俯视或斜视，二者可见表面、遮挡模式和分辨率差异显著；经典 SfM/COLMAP、SuperPoint/SuperGlue、LoFTR、ROMA 等匹配与几何流水线容易失效。
  - DUSt3R、MASt3R、VGGT、π3 等 3D 基础模型在普通多视图上表现强，但在空-地极端宽基线和尺度变化下性能显著下降。
  - 现有跨视角定位方法多面向卫星图与地面图，通常假设地面相机高度固定、内参已知或场景近似平面，难以处理无人机多高度、斜视角和未标定场景。
- **整体含义**：论文提出 **VGA（Visual Geometry Alignment）**，将“相机标定学习”和“共享 BEV 几何对齐”联合起来，用物理意义明确的几何先验约束跨视角位姿估计，并在推理阶段进一步优化，以提升极端宽基线空-地定位的精度与泛化性。

## 2. 方法论

### 2.1 核心思想

- 在 MASt3R 的 Siamese ViT 骨干上增加两个分支：
  1. **标定/重力分支**：预测每视图相机内参、重力方向（pitch/roll）和密集单目透视场。
  2. **BEV 几何分支**：将航拍与地面视图投影到共享的、重力对齐的规范 BEV 空间，学习 BEV 点图、置信度和局部描述子。
- 将 6-DoF 旋转分解为“重力对齐分量 + 残余方位角 α”，把复杂 6-DoF 跨视角匹配转化为 BEV 平面中的 4-DoF（方位角 α 与 xy 平移，另含尺度 s）对齐问题。
- 推理时联合优化：Sampson 重投影误差 + 重力方向约束 + BEV 平面方位角约束，细化相对位姿。

### 2.2 关键技术细节

- **骨干与基础预测**：
  - 输入航拍-地面图像对 \((I_a,I_g)\)，MASt3R 骨干输出几何感知特征 token，并预测密集 3D 点图、置信度图和局部描述子。
  - 点图定义每个像素到公共航拍相机坐标系下 3D 点的对应。
- **重力引导的标定**：
  - 引入 calibration tokens，经 Transformer Decoder 与图像特征交互，得到标定嵌入；MLP 头预测每视图的 \((vFOV,c_x,c_y,\theta,\phi)\)，其中 θ、φ 为相对重力的 pitch/roll。
  - 通过 DPT 头预测密集透视场 \((u,\phi)\)：\(u\) 表示像素处场景几何的上方向投影，\(\phi\) 表示入射视线与水平面的纬度角。
  - 透视场由建筑边缘、树木等竖直结构及道路、屋顶等水平面线索推断；再用 Levenberg–Marquardt 优化全局标定参数并得到重力向量。
- **Neural BEV Projector**：
  - 利用标定嵌入（隐式内参与重力嵌入）和可学习 BEV queries，将两视图特征投影到共享 BEV 潜空间。
  - 每视图预测规范 BEV 点图、置信度和 BEV 局部描述子；BEV 网格例如 \(200\times200\)，地面 BEV 覆盖约 \(100m\times100m\)，航拍 BEV 尺度可变。
  - BEV GT 由两视图 GT 3D 点图合并后投影到规范 BEV 空间得到；每格高度取投影点最大 z 值。
- **训练损失**：
  - 透视场损失：预测与 GT 上方向夹角误差 + 纬度 L1 误差。
  - 标定参数损失：预测与 GT 标定参数 L1。
  - BEV 几何损失：置信度加权的度量回归损失。
  - BEV 匹配损失：基于 GT BEV 对应关系的 InfoNCE 对比损失。
  - 总损失为上述四项加权和：\(\mathcal L=\lambda_{Pers}\mathcal L_{Pers}+\lambda_\xi\mathcal L_\xi+\lambda_{conf}\mathcal L_{bevconf}+\lambda_{match}\mathcal L_{bevmatch}\)。
- **推理时位姿-几何联合优化**：
  - 目标：\(\arg\min_{R_{ag},t_{ag}}\lambda_S E_S+\lambda_g E_g+\lambda_\alpha E_\alpha\)。
  - \(E_S\)：基于 MASt3R 内点对应的 Sampson 重投影误差。
  - \(E_g=\|R_{ag}\vec g_g-\vec g_a\|_2^2\)：重力方向约束，正则化 roll/pitch。
  - \(E_\alpha=\|\log(R_{ag,z}^T R_z(\alpha))\|_2^2\)：BEV 平面方位角约束；α 由两视图 BEV 点图经 Procrustes/Kabsch–Umeyama 加 RANSAC 估计的平面变换得到。
  - 标定参数还可用 LM 基于透视场进一步细化。优化仅增加数毫秒开销。

## 3. 实验设计

- **数据集/场景**：
  - **MatrixCity**：Unreal Engine 5 合成大规模城市，使用 SmallCity 子集训练，评估 BigCity；包含航拍与街景图像、GT 内参/外参/深度。作者筛选得到约 **309,330** 个航拍-地面图像对。
  - **AerialMegaDepth**：真实与伪合成空-地匹配数据集，约 **105k** 个筛选后的航拍-地面图像对，用于训练 BEV 分支等。
  - **ACC-NVS1** 与 **ULTRRA**：用于零样本泛化评估，具有较大高度变化和跨域外观变化。
- **评测指标**：
  - **RTA@τ / RRA@τ**：相对平移/旋转角度误差低于阈值 τ 的百分比。
  - **AUC@30**：在 \(\min(RRA@30,RTA@30)\) 下的曲线下面积。
- **对比方法**：
  - 匹配器/几何方法：LoFTR、SuperPoint+SuperGlue、ROMA。
  - 3D 基础模型：MASt3R（官方版、AerialMegaDepth 微调版、AerialMegaDepth+MatrixCity 微调版）、VGGT、π3。
  - 论文在 MatrixCity 上以相同协议微调 MASt3R 作为强基线；在 ACC-NVS1/ULTRRA 上做零样本比较。
- **评估协议**：从透视和 BEV 局部特征图做互近邻匹配，再在已知 GT 内参下估计本质矩阵恢复相对位姿。

## 4. 资源与算力

- 论文明确说明：
  - 使用 **8 张 48G L40 GPU**。
  - 第一阶段：在 MASt3R 检查点上微调 Transformer 骨干 **20 epochs**，有效 batch size 32。
  - 第二阶段：训练新增标定与 BEV 分支 **50 epochs**，AdamW，学习率 \(1\times10^{-4}\)，cosine scheduler，5 epochs warm-up。
  - 总训练时间约 **60 小时**。
- 推理阶段联合优化只增加“几毫秒”开销。
- 其他数据预处理与补充实现细节在补充材料中，正文未完全展开。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主定量实验两组：MatrixCity BigCity 基准（Table 1）；ACC-NVS1 与 ULTRRA 零样本评估（Table 2，合并报告）。
  - 消融实验一组：MatrixCity BigCity 上比较 Baseline、+Planar Alignment、+Gravity Prior、Joint Optimization（Table 3）。
  - 定性实验：与 VGGT、π3、AerialMegaDepth 等在挑战场景下可视化对比（Fig. 4）。
  - 补充材料中还有优化权重等额外消融，但正文未详述。
- **充分性判断**：
  - 覆盖合成城市、真实/伪合成空-地数据及零样本跨域场景，包含定量、定性、消融和泛化评估，整体较完整。
  - 消融仅在 MatrixCity 上进行，未在零样本数据集上验证各先验的泛化贡献；BEV 单独增益相对有限，联合优化在低阈值指标上并非全面提升。
  - 对比对象主要是通用匹配器和 3D 基础模型，未系统比较专用跨视角定位方法在相同空-地多高度设置下的表现。
  - 评测时使用 GT 内参恢复相对位姿，而论文强调“未标定”输入；自身预测的内参与尺度未在标准协议中显式评估，存在主张与评测协议之间的张力。
  - 总体可视为**较充分但非全面**：主结论有支撑，但公平性和覆盖范围仍有改进空间。

## 6. 主要结论与发现

- VGA 在 MatrixCity BigCity 上显著优于微调后的 MASt3R 基线：
  - AUC@30 从 **29.12** 提升到 **34.97**；
  - RRA@25° 从 **33.54** 提升到 **46.70**；
  - RTA@25° 从 **37.10** 提升到 **45.64**。
- 在 ACC-NVS1 与 ULTRRA 零样本评估中：
  - RRA@25° 达到 **76.34%**，AUC@30 达到 **47.45**，优于 VGGT、π3、MASt3R 等基线；
  - 但低阈值 RTA@2°、RTA@5° 并非最优，π3 在部分低阈值平移指标上更高。
- 消融表明：
  - 重力先验带来稳定提升，是有效的方向正则；
  - BEV 平面对齐先验提供互补的方位角约束；
  - 联合优化在高阈值旋转/平移指标和 AUC 上最好，但 RTA@2° 略低于仅重力先验，说明不同先验间存在权衡。
- 论文结论：将可解释几何先验与学习式 3D 表示结合，可提升极端宽基线空-地定位的精度和跨高度泛化能力。

## 7. 优点

- **几何先验显式且可解释**：重力对齐与 BEV 平面方位角约束分别处理 roll/pitch 和残余方位角，降低跨视角匹配歧义。
- **联合标定与 BEV 投影**：不依赖已知内参和固定地面高度，尝试从视觉输入同时推断标定、重力、BEV 几何与描述子。
- **推理时轻量优化**：将学习预测与 Sampson 重投影、重力、BEV 方位角约束结合，仅增加数毫秒，能细化位姿。
- **跨高度与零样本泛化**：在合成城市和真实/伪合成空-地数据上训练，并在 ACC-NVS1、ULTRRA 上展示零样本效果。
- **监督设计利用双视角互补信息**：BEV GT 通过融合两视图 GT 点云构建，有助于缓解遮挡和宽基线几何不一致。
- **实验维度较丰富**：包含多数据集、定量指标、消融和定性可视化。

## 8. 不足与局限

- **仅支持两视图推理**：框架假设成对航拍-地面输入，未利用时序或多视图一致性；未来需扩展到多帧/序列设置。
- **预测内参与尺度未充分评估**：虽然模型预测内参、重力与 BEV 尺度，但标准评测仍使用 GT 内参恢复位姿，未显式量化内参与尺度预测精度。
- **BEV 分支学习难度大、增益有限**：消融中 BEV 平面先验单独带来的提升相对边际；联合优化在 RTA@2° 等低阈值指标上略低于重力单独优化。
- **场景假设偏城市结构**：重力与透视场依赖建筑边缘、道路、屋顶等城市线索，在非城市、动态或纹理退化场景中的鲁棒性未充分验证。
- **对比范围有限**：主要对比通用匹配器和 3D 基础模型，缺少与专用跨视角定位方法在相同多高度、未标定设置下的系统比较。
- **实验覆盖仍有缺口**：消融仅在 MatrixCity 上进行；ACC-NVS1 与 ULTRRA 合并报告，未分别展示各数据集细节；低阈值平移精度在零样本场景中不占优。
- **应用限制**：依赖航拍与地面图像对及重力/平面结构假设；在极端遮挡、非刚性动态场景或航拍尺度变化极大时可能退化。

（完）
