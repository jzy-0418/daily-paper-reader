---
title: "TWINGS: Thin Plate Splines Warp-aligned Initialization for Sparse-View Gaussian Splatting"
title_zh: TWINGS：面向稀疏视角高斯溅射的薄板样条形变对齐初始化
authors: "Kim, Hyeseong, Son, Geonhui, Lee, Deukhee, Hwang, Dosik"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_TWINGS_Thin_Plate_Splines_Warp-aligned_Initialization_for_Sparse-View_Gaussian_Splatting_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 面向稀疏视角重建的几何精确3DGS初始化
tldr: 稀疏视角输入下3D高斯溅射常因点云稀疏而重建质量不佳。本文提出TWINGS框架，利用薄板样条这一非刚性形变模型估计全局一致的形变场，将深度反投影点与三角化控制点对齐，并在控制点附近采样以生成几何精确的快速初始化。实验表明该初始化能显著提升稀疏视角下的新视角合成质量，为稀疏观测的高斯重建提供了通用且可复用的预处理手段。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 403, \"height\": 592}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 787, \"height\": 590}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 309, \"height\": 698}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 787, \"height\": 590}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 14086, \"height\": 5781}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 6, \"index\": 7, \"width\": 11051, \"height\": 5311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 7647, \"height\": 2345}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 6805, \"height\": 1255}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 415, \"height\": 311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 415, \"height\": 311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 415, \"height\": 311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 515, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 515, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 415, \"height\": 311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 415, \"height\": 311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 415, \"height\": 311}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 515, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 515, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 564, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 564, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 564, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 8, \"index\": 23, \"width\": 564, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 8, \"index\": 24, \"width\": 1001, \"height\": 750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 8, \"index\": 25, \"width\": 1001, \"height\": 750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 8, \"index\": 26, \"width\": 564, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kim-twings-thin-plate-splines-warp-aligned-initialization-for-sparse-view-gaussian-splatting-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 8, \"index\": 27, \"width\": 564, \"height\": 419}]"
motivation: 稀疏视角下3D高斯溅射的点云初始化稀疏且几何不准，限制了重建与新视角合成质量。
method: 用薄板样条估计全局一致的形变，将深度反投影点与三角化控制点对齐，并在控制点附近采样生成初始化。
result: 提供了快速且几何准确的3DGS初始化，显著改善稀疏视角下的场景重建与新视角合成效果。
conclusion: 说明形变对齐的初始化策略可有效缓解稀疏观测给高斯溅射带来的几何缺陷。
---

## Abstract
Novel view synthesis from sparse-view inputs poses a significant challenge in 3D computer vision, particularly for achieving high-quality scene reconstructions with limited viewpoints. We introduce TWINGS, a framework that enhances 3D Gaussian Splatting (3DGS) by directly addressing point sparsity. We employ Thin Plate Splines (TPS), a smooth non-rigid deformation model that minimizes bending energy to estimate a globally coherent warp from control-point correspondences, to align backprojected points from estimated depth with triangulated 3D control points, yielding calibrated backprojected points. By sampling these calibrated points near the control points, TWINGS provides a fast and geometrically accurate initialization for 3DGS, ultimately improving structural detail preservation and color fidelity in reconstructed scenes. Extensive experiments on DTU, LLFF, and Mip-NeRF360 demonstrate that TWINGS consistently outperforms existing methods, delivering detailed and accurate reconstructions under sparse-view scenarios.

---

## 论文详细总结（自动生成）

# TWINGS 论文中文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：稀疏视角新视角合成是 3D 计算机视觉中的难点。3D Gaussian Splatting（3DGS）依赖 SfM（如 COLMAP）点云初始化，但在极少视角下，COLMAP 难以获得足够特征对应，初始点云极度稀疏且几何不可靠，导致 3DGS 易过拟合训练视角、产生漂浮伪影和局部极小值。
- **核心矛盾**：一方面初始点云稀疏不可靠；另一方面单目深度估计可提供稠密几何先验，但存在固有尺度歧义和跨视角几何不一致。已有方法多用全局缩放/偏移或学习相关性对齐深度，只能处理单一刚性变换，难以纠正复杂非刚性形变。
- **整体含义**：论文提出 **TWINGS**，核心不是改进 3DGS 优化器，而是直接解决“点稀疏 + 深度几何不一致”的初始化问题：用薄板样条（TPS）将单目深度反投影点非刚性形变对齐到多视图三角化控制点，再在可靠控制点附近采样，生成稠密、几何一致的 3DGS 初始化点云。该方法作为即插即用模块 **TWINGS-Init**，可接入现有 3DGS 框架。

## 2. 方法论：核心思想、关键技术与流程

- **总体流程**：
  1. 对训练视图进行稠密图像匹配，构建多视图对应关系；
  2. 对多视图对应进行三角化，得到可靠 3D 控制点；
  3. 用单目深度估计器估计深度并反投影，得到稠密但几何不一致的点图；
  4. 以匹配像素处的反投影点为初始控制点、三角化点为期望控制点，拟合 TPS 非刚性形变；
  5. 对全部反投影点施加 TPS，得到校准反投影点（CBP）；
  6. 在三角化控制点附近按半径采样 CBP，得到 CBPS 初始化点集；
  7. 将采样点与 COLMAP 点云结合，初始化 3DGS。

- **多视图对应与三角化**：
  - 使用稠密匹配器建立查询像素与其他视图的对应集合 \(M\)。
  - 对每组对应，用 DLT 线性方法求解初始 3D 点，再通过非线性优化最小化多视图重投影误差，得到期望控制点 \(X^*\)。
  - 该设计提供全局一致的多视图几何约束，而非仅成对匹配。

- **深度反投影点图**：
  - 对估计深度图 \(D_{i,j}\) 和相机内参 \(K\)，按
    \[
    X_{i,j}=K^{-1}[i,j,1]^T D_{i,j}
    \]
    反投影得到稠密点图 \(X_{\text{est}}\)。
  - 在匹配像素位置索引反投影点，作为 TPS 初始控制点；对应三角化点作为目标控制点。

- **TPS 非刚性形变**：
  - TPS 模型由全局仿射项与局部非仿射径向基项组成：
    \[
    TPS(X)=t+AX+\sum_{p_q\in M} w_{p_q}U(\|X-X^*(p_q)\|)
    \]
    其中 \(U(r)=r\)，\(t\) 与 \(A\) 为全局仿射参数，\(w\) 为局部非刚性权重。
  - TPS 通过最小化弯曲能量，在控制点对应处实现精确插值，并将平滑修正传播到邻近区域。
  - 对全部反投影点施加 TPS，得到校准反投影点 CBP，使其更接近真实场景几何。

- **校准反投影点采样（CBPS）**：
  - 仅保留靠近可靠三角化控制点的 CBP：
    \[
    S_{\text{CBPS}}=\bigcup_{x\in X^*}\{b\in B\mid \|b-x\|\le r\}
    \]
  - 采样半径 \(r\) 设为场景尺度 \(S\) 的分数，\(S\) 为包围相机位姿的包围球半径。
  - 目的是在可靠几何附近获得稠密且几何一致的初始化点，同时平衡前景/背景密度并抑制残余误差。

- **3DGS 训练设置**：
  - 采用 DropGaussian 的结构正则化策略。
  - 损失为：
    \[
    \mathcal{L}=\mathcal{L}_1(\hat I,I)+\lambda_1\mathcal{L}_{D-SSIM}(\hat I,I)+\lambda_2\mathcal{L}_D(\hat D,D_{\text{est}})
    \]
    其中 \(\lambda_1=0.2\)，\(\lambda_2=0.01\)。
  - TWINGS-Init 作为即插即用初始化模块，不改变 3DGS 主体框架。

## 3. 实验设计

- **数据集与 benchmark**：
  - **DTU**：3/6/9 个训练视角，图像下采样 \(\times 8\)。
  - **LLFF**：3/6/9 个训练视角，图像下采样 \(\times 8\)。
  - **Mip-NeRF360**：12/24 个训练视角，图像下采样 \(\times 4\)。
- **评价指标**：
  - PSNR、SSIM、LPIPS；DTU 表还报告 AVGE（PSNR、SSIM、LPIPS 的几何平均）。
- **对比方法**：
  - NeRF 类：Mip-NeRF、DietNeRF、RegNeRF、FreeNeRF、SparseNeRF；
  - 3DGS 类：3DGS、FSGS、CoR-GS、DNGaussian、DropGaussian、CoMapGS。
- **实验类型**：
  - 三个数据集的主定量对比；
  - 多组定性可视化对比；
  - 消融：成对对应 vs 多视图对应；TWINGS-Init 接入 3DGS/FSGS/CoR-GS；LS/FFD/TPS 形变方法比较；采样半径 \(r\) 的敏感性分析；
  - 点云可视化与形变效果可视化。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练总时长、显存占用或整体训练成本。
- 仅报告 **TWINGS-Init 初始化模块耗时约 12.45 秒**，并称其可无缝集成到 3DGS 方法中、附加时间成本较小。
- 因此，无法从文中判断完整 3DGS 训练阶段的算力消耗和不同基线之间的训练成本差异。

## 5. 实验数量与充分性

- **实验数量**：
  - 主实验覆盖 3 个数据集、共 8 个视角配置：DTU 3/6/9、LLFF 3/6/9、Mip-NeRF360 12/24；
  - 每个配置对比多类 NeRF/3DGS 基线；
  - 4 组主要消融（对应表 4–7），包括多视图对应、插件模块、形变方法和采样半径；
  - 多组定性图展示 DTU、Mip-NeRF360、LLFF 及点云/形变可视化。
  - 若按“数据集 × 视角 × 方法/变体”计，量化配置数量较多，整体实验较充分。
- **充分性**：
  - 覆盖三个代表性 benchmark，包含稀疏程度变化和多个基线，消融覆盖核心组件，整体较充分。
  - 但缺少随机种子、方差/置信区间、显著性检验和训练成本报告；部分基线结果直接引用或由作者提供，公平性依赖原始实验设置一致性。
  - 未充分分析匹配失败、深度估计器差异、控制点数量/质量、TPS 参数敏感性、不同场景尺度自适应策略等鲁棒性问题。
- **客观性与公平性**：
  - 采用与先前工作一致的 split、训练视角数和下采样设置，指标标准；插件消融在同一基线框架内比较，较公平。
  - 但 DTU 3-view 中部分 COLMAP 失败场景按先前工作用随机点云初始化基线；CoMapGS 使用作者提供渲染结果；不同方法的训练细节和正则化可能不完全一致。文中部分数值存在轻微不一致，例如正文称 CoR-GS + TWINGS-Init 为 21.17，而表 5 为 21.27，需要谨慎看待。

## 6. 主要结论与发现

- TWINGS 能显著改善稀疏视角 3DGS 的初始化质量，使重建点云更稠密且更贴近真实几何。
- 在 **DTU 3/6/9-view** 上，TWINGS 在 PSNR、SSIM、LPIPS、AVGE 上均取得表中最佳；3-view 下 PSNR 为 21.52，明显优于 CoR-GS 的 19.21 和 DropGaussian 的 18.41。
- 在 **LLFF 3-view** 上取得最佳 PSNR/SSIM/LPIPS；但在 6-view 和 9-view 的 PSNR 上并非全面最佳，CoMapGS 在部分设置更高。
- 在 **Mip-NeRF360 12-view** 上取得最佳 PSNR/SSIM，LPIPS 略逊于 DropGaussian；24-view 下 PSNR 略高于 DropGaussian，但 LPIPS 不如 DropGaussian。
- 插件实验显示：TWINGS-Init 使 vanilla 3DGS 在 DTU 3-view 上 PSNR 从 17.65 提升到 20.21（+2.56 dB）；使 CoR-GS 从 19.21 提升到 21.27（表 5）。
- 消融表明：多视图对应优于成对对应；TPS 优于线性缩放和 FFD；采样半径需随视角稀疏程度调整，3-view 时较大半径更有利，视角增多时过大半径可能次优。
- 定性结果显示 TWINGS 更好保留窗框、文字、瞳孔、草叶、标牌等高频细节，减少过平滑和伪影。

## 7. 优点

- **问题定位清晰**：聚焦 3DGS 初始化这一关键瓶颈，而非仅增加训练正则化，具有较强通用性。
- **非刚性对齐合理**：用 TPS 处理单目深度与多视图三角化几何之间的空间变化偏差，比全局缩放/偏移更符合实际误差结构。
- **多视图全局一致性**：通过多视图对应和三角化构建控制点，避免仅成对匹配造成的全局不一致。
- **即插即用**：TWINGS-Init 可接入 3DGS、FSGS、CoR-GS 等框架，初始化耗时约 12.45 秒，工程实用性较好。
- **CBPS 设计有针对性**：只在可靠控制点附近采样，兼顾点密度与几何可靠性，避免直接使用全部反投影点带来的误差传播。
- **实验较系统**：覆盖三个 benchmark、多个视角设置、多个基线和多组消融，定性可视化较丰富。

## 8. 不足与局限

- **依赖上游几何质量**：方法依赖图像匹配、相机参数、三角化控制点和单目深度估计；在弱纹理、遮挡、重复纹理或匹配失败场景中，控制点可能不可靠，TPS 对齐可能被错误对应污染。
- **TPS 全局形变假设有限**：TPS 适合平滑非刚性形变，但对剧烈局部变形、离群控制点、多物体独立运动或深度估计严重错误可能不够鲁棒；文中未系统分析异常控制点剔除策略。
- **采样半径需手动/经验设定**：\(r\) 与视角数和 COLMAP 点云密度相关，缺乏自适应选择机制；3-view 与 9-view 的最优半径不同。
- **并非所有设置全面领先**：LLFF 6/9-view 的 PSNR 和 Mip-NeRF360 24-view 的 LPIPS 并非最佳，摘要中“consistently outperforms”表述偏强。
- **应用限制**：作者指出方法主要针对极稀疏视角下 COLMAP 点云质量差的场景；视角增多或纹理丰富、SfM 已可靠时收益递减。
- **实验覆盖与报告不足**：未报告 GPU 型号、数量、训练时长、内存和失败案例比例；缺少随机种子/方差、统计显著性、跨深度估计器泛化、控制点数量影响和运行时细分分析。
- **公平性风险**：部分基线结果引用自先前工作或作者提供，训练细节可能不完全一致；DTU 部分场景使用随机点云初始化；正文与表格存在轻微数值不一致。

（完）
