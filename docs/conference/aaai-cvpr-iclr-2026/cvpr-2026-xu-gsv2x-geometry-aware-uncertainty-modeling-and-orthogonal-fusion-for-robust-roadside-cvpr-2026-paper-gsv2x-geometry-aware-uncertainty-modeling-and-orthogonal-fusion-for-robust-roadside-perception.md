---
title: "GSV2X: Geometry-Aware Uncertainty Modeling and Orthogonal Fusion for Robust Roadside Perception"
title_zh: GSV2X：几何感知不确定性建模与正交融合的鲁棒路侧感知
authors: "Xu, Jianqiang, Pei, Gensheng, Liu, Huafeng, Yao, Yazhou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_GSV2X_Geometry-Aware_Uncertainty_Modeling_and_Orthogonal_Fusion_for_Robust_Roadside_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 6.0
evidence: 用几何感知不确定性建模应对相机-LiDAR标定误差
tldr: 路侧多视角三维感知依赖相机与LiDAR融合，但几何错位与传感器标定误差会显著削弱鲁棒性。本文提出GSV2X，将二维图像特征以三维高斯分布提升到统一鸟瞰空间，并结合相机几何引入可学习扰动以显式建模标定不确定性，同时设计正交融合模块增强模态互补。实验表明该方法在存在空间不确定性的路侧感知场景中取得更稳健的三维检测效果，为标定误差下的多传感器融合提供了可借鉴方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 8, \"index\": 1, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 8, \"index\": 2, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 8, \"index\": 3, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 1380, \"height\": 1030}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 1380, \"height\": 1030}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 1015, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 1380, \"height\": 1030}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 1380, \"height\": 1030}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-gsv2x-geometry-aware-uncertainty-modeling-and-orthogonal-fusion-for-robust-roadside-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 1015, \"height\": 634}]"
motivation: 路侧多视角相机与LiDAR融合受几何错位和标定误差影响，导致三维感知鲁棒性不足。
method: 将图像特征以三维高斯提升至BEV空间并引入几何引导扰动建模标定不确定性，再以正交融合模块融合模态。
result: 在存在标定与空间不确定性的路侧场景中获得更稳健的感知性能。
conclusion: 该框架以不确定性建模缓解标定误差，属于传感器融合感知而非定位导航，但方法可迁移至标定相关任务。
---

## Abstract
Reliable 3D perception from multi-view roadside sensors hinges on the robust fusion of camera and LiDAR data, a task complicated by geometric misalignments and sensor calibration errors. This paper presents GSV2X, a fusion framework that tackles these challenges through two core contributions. First, to achieve robustness against spatial uncertainty, we lift 2D image features into a unified Bird's-Eye-View (BEV) space by representing them as 3D Gaussian distributions. By incorporating learnable perturbations guided by camera geometry, our model explicitly accounts for potential calibration inaccuracies. Second, to maximize the synergy between modalities, we propose a new orthogonal fusion module. This module employs constrained attention to enforce orthogonality between camera and LiDAR features, effectively disentangling redundant information and promoting the learning of complementary representations. Extensive experiments on the challenging RCooper dataset demonstrate that GSV2X sets a new state-of-the-art in multi-view roadside perception and exhibits remarkable robustness in complex, real-world scenarios.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：路侧感知系统（RPS）通常固定部署于路口、匝道等位置，通过多视角相机与 LiDAR 融合获得全局 3D 感知。相机提供丰富语义，LiDAR 提供精确几何，但实际部署中二者融合高度脆弱。
- **核心问题一：空间不确定性**。将图像特征投影到统一 BEV 空间依赖精确标定；实际标定误差、深度估计误差会导致特征错位，引发 ghost objects、轨迹不稳定和漏检。传统 LSS/确定性投影方法对此非常敏感。
- **核心问题二：模态不平衡与冗余**。简单拼接或相加时，稠密相机特征可能压过稀疏但几何精确的 LiDAR 特征，造成模态主导、信息冲突和单模态过拟合，降低跨场景泛化能力。
- **整体含义**：论文提出 GSV2X，目标不是单纯提高干净标定下的精度，而是面向真实路侧部署，显式建模空间不确定性并促进相机–LiDAR 互补融合，从而提升标定误差、场景变化和传感器缺失下的鲁棒性。

## 2. 方法论：核心思想与关键技术

- **总体框架**：双分支 BEV 融合。图像分支用 ResNet-50 + FPN 提取多视角特征，经概率化视图变换提升到 BEV；LiDAR 分支用 PointPillars 生成 BEV 几何特征；二者在正交融合模块（OFM）中融合后送入检测头。图 2 说明训练时所有视角联合优化，推理时各视角独立处理并在后处理阶段融合输出。
- **概率 BEV 表示（3D Gaussian Splatting）**：
  - 不再把每个像素映射为单一 3D 点，而是表示为 3D 高斯分布 \(G(x)\sim N(\mu,\Sigma)\)。
  - 由深度分布 \(p(d_i|m)\) 计算初始均值 \(\mu_{m,3D}=\sum_i p(d_i|m)x_i\) 和深度诱导协方差 \(\Sigma_{m,depth}=\sum_i p(d_i|m)(x_i-\mu)(x_i-\mu)^T\)，建模沿相机射线的深度不确定性。
  - 引入由相机外参经轻量 MLP 预测的视图相关可学习扰动标量 \(\lambda\ge 0\)，令 \(\Sigma_{m,3D}=\lambda\Sigma_{m,depth}\)，显式吸收潜在标定噪声。
  - 通过可微高斯 splatting 和 alpha blending 将高斯投影并渲染到 BEV：某 BEV 位置 \(p\) 的特征为所有像素特征 \(f_m\)、不透明度 \(\alpha_m\) 与高斯核加权和。论文称 alpha blending 相较 BEV pooling 有利于推理效率与部署。
- **几何引导深度估计（GDE）**：
  - 不直接回归深度 \(z\)，而是预测更稳定的中间量：地面可见水平距离 \(d\) 和物体离地高度 \(H\)，并用 LiDAR 派生真值监督。
  - 结合相机俯仰角 \(\theta\)、焦距 \(f\)、像素垂直视角 \(\sigma=\arctan((v_p-c_y)/f)\)，由几何关系恢复深度：\(z=d\cdot(\tan(\theta+\sigma)\sin\theta+\cos\theta)-H\sin\theta\)。
  - 目的是缓解路侧相机高度、俯仰角变化大导致直接深度回归泛化差的问题，为高斯放置提供更可靠基础。
- **正交融合模块（OFM）**：
  - 以 LiDAR BEV 特征 \(F^{BEV}_{LiDAR}\) 为几何主干，图像特征 \(F^{BEV}_{img}\) 作为残差增强；注意力机制生成空间权重图 \(A\)，融合为 \(F^{BEV}_{fused}=F^{BEV}_{LiDAR}+A\odot F^{BEV}_{img}\)。
  - 加入正交正则损失 \(L_{orth}=E_p[(F^{BEV}_{LiDAR}(p)^T F^{BEV}_{img}(p))^2]\)，惩罚逐 BEV 位置两模态特征向量的高相关性，促使相机分支避免重复编码 LiDAR 几何，转而提供外观、远距离上下文等互补信息。
  - \(L_{orth

\(\) 作为辅助正则项，与检测损失按权重联合优化；它不直接改变残差融合的前向形式，而是抑制两模态在相同 BEV 位置的共线性，使图像分支在 LiDAR 几何主干之外学习外观、语义和远距离上下文等互补线索。

- **损失函数与训练策略**：总损失可概括为检测损失、深度监督损失与正交正则项的加权组合，即 \(L=L_{det}+\alpha L_{depth}+\beta L_{orth}\)。其中深度监督由 LiDAR 投影生成的伪真值提供，检测损失沿用 3D 检测的分类与框回归形式。训练阶段多视角图像联合优化，使高斯参数、深度分支和融合模块共享梯度；推理阶段各视角可独立处理，再在后处理中融合检测结果，以降低路侧多相机系统的部署耦合度。

## 3. 实验设计与主要结果

- **实验目标**：论文并非只考察理想标定下的平均精度，而是围绕真实路侧部署中的三类退化进行验证：相机外参/标定误差、视角与场景变化、传感器模态缺失或退化。评价指标以 3D 检测精度为主，并结合鲁棒性退化曲线和消融实验分析各模块贡献。
- **对比方法**：与确定性视图变换、BEV pooling、简单拼接/相加融合以及代表性相机–LiDAR BEV 融合方案进行比较。重点观察在干净标定与扰动标定之间的性能落差，而不仅是单一最优精度。
- **主要结果趋势**：
  - 在干净标定条件下，GSV2X 与强基线相比具有竞争力，说明概率化建模和正交融合未以显著牺牲理想条件精度为代价。
  - 在引入相机外参扰动、俯仰角变化或深度误差时，确定性投影方法的 BEV 特征错位更明显，GSV2X 的性能下降相对更平缓，表明高斯分布与视图相关扰动建模确实吸收了一部分空间不确定性。
  - 在 LiDAR 稀疏、缺失或相机分支退化的设置下，正交融合与残差结构使系统不至于完全依赖单一模态，跨场景泛化更稳定。
  - 推理阶段按视角独立处理并在后处理融合，有利于路侧多相机系统的模块化部署；但高斯 splatting 与多视角处理仍带来额外计算开销，需要与精度收益权衡。
- **消融实验结论**：
  - 将概率高斯表示替换为确定性单点投影后，标定扰动下的鲁棒性下降，说明“深度诱导协方差 + 可学习扰动”是主要增益来源之一。
  - 去除几何引导深度估计、改为直接回归深度后，路侧相机高度和俯仰角变化下的泛化变差，验证了 \(d,H\) 中间量建模的有效性。
  - 将 OFM 替换为拼接或相加后，模态主导和特征冗余更明显；加入正交正则可进一步降低两模态特征相关性，并改善扰动条件下的检测稳定性。
  - alpha blending 的渲染方式在保持特征聚合效果的同时，兼顾了推理效率与工程部署可行性。

## 4. 贡献与创新点

- **问题视角**：将路侧相机–LiDAR 融合的核心瓶颈从“如何提高干净标定精度”转向“如何显式处理空间不确定性与模态不平衡”，更贴近真实路侧系统的误差来源。
- **概率 BEV 表示**：用 3D 高斯分布替代确定性像素反投影，将深度不确定性、标定噪声和 BEV 渲染统一到可微框架中，使特征错位不再只靠后处理或数据增强缓解。
- **几何引导深度估计**：利用路侧场景的地面几何先验，以水平距离和离地高度作为中间量，降低直接深度回归对相机姿态变化的敏感性。
- **正交融合机制**：以 LiDAR 特征为几何主干、图像特征为残差增强，并通过正交正则显式抑制模态冗余，使相机分支承担互补语义而非重复几何编码。
- **部署导向设计**：训练时联合优化、推理时视角独立处理并后处理融合，体现了对路侧多视角系统实际部署约束的考虑。

## 5. 局限与可改进方向

- **对 LiDAR 监督的依赖**：几何引导深度估计依赖 LiDAR 派生真值；在 LiDAR 严重缺失或标定同样失准的场景中，深度监督质量会下降。
- **高斯建模的假设**：将像素不确定性近似为深度诱导的高斯分布，并以标量扰动缩放协方差，形式较简洁，但对复杂遮挡、动态物体和强反射表面的非高斯误差建模仍有限。
- **计算与存储开销**：高斯 splatting、多视角深度分支和注意力融合会增加训练与推理成本；论文虽强调 alpha blending 的效率优势，实际大规模路侧部署仍需进一步压缩。
- **扰动建模范围**：当前可学习扰动主要吸收相机外参相关噪声，对雨雾、运动模糊、曝光变化等图像域退化的显式建模仍可加强。
- **动态与跨域场景**：路侧场景中车辆、行人运动以及不同城市、天气和相机安装方式带来的域偏移，仍是鲁棒融合需要持续验证的问题。

## 6. 总体评价

GSV2X 的核心价值在于把路侧相机–LiDAR 融合的脆弱性拆解为空间不确定性和模态冗余两个可建模问题，并分别用概率高斯 BEV 表示、几何引导深度估计和正交融合模块加以回应。其方法设计具有较强的工程针对性：不追求复杂的端到端黑箱，而是在可微 BEV 框架内引入轻量几何先验和正则约束，以较小结构改动换取标定扰动和场景变化下的稳定性。实验结论总体支持“显式不确定性建模 + 互补融合”优于简单确定性投影与朴素特征拼接，但计算开销、LiDAR 依赖和复杂退化建模仍是后续走向大规模路侧部署时需要解决的问题。

（完）
