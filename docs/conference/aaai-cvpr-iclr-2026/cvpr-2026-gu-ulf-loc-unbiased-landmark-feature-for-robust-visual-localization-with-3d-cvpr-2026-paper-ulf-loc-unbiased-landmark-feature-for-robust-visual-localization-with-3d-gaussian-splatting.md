---
title: "ULF-Loc: Unbiased Landmark Feature for Robust Visual Localization with 3D Gaussian Splatting"
title_zh: ULF-Loc：面向3D高斯溅射鲁棒视觉定位的无偏路标特征
authors: "Gu, Yingdong, Yan, Shaocheng, Zhao, Zhenjun, Kou, Yuan, Luo, Jianxin, Shi, Pengcheng, Li, Jiayuan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Gu_ULF-Loc_Unbiased_Landmark_Feature_for_Robust_Visual_Localization_with_3D_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 7.0
evidence: 基于3DGS特征场的鲁棒视觉定位与位姿估计
tldr: 现有基于3D高斯溅射的视觉定位依赖二维查询特征与高斯特征场直接匹配，而alpha混合优化会引入特征偏差导致误匹配。本文从理论上分析该偏差源于高斯间的相互纠缠，并提出无偏路标特征表示以支持更精确的匹配与位姿求解。方法在定位基准上取得更鲁棒的位姿估计结果。该工作聚焦单帧视觉定位，可为高斯溅射SLAM中的重定位与跟踪模块提供关键技术支撑。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gu-ulf-loc-unbiased-landmark-feature-for-robust-visual-localization-with-3d-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 6500, \"height\": 4032}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gu-ulf-loc-unbiased-landmark-feature-for-robust-visual-localization-with-3d-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 6500, \"height\": 468}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gu-ulf-loc-unbiased-landmark-feature-for-robust-visual-localization-with-3d-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 2009, \"height\": 1324}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gu-ulf-loc-unbiased-landmark-feature-for-robust-visual-localization-with-3d-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 4205, \"height\": 2364}]"
motivation: 3DGS视觉定位中alpha混合优化会给高斯点特征引入偏差，导致2D-3D匹配误配和定位退化。
method: 理论分析特征偏差来源，并设计无偏路标特征表示以支持精确匹配与位姿求解。
result: 在视觉定位任务上提升了匹配质量与位姿估计鲁棒性，优于依赖有偏特征的既有方法。
conclusion: 该工作揭示了3DGS特征学习偏差机理，为SLAM中的定位与重定位模块提供可靠特征基础。
---

## Abstract
Visual localization is a core technology for augmented reality and autonomous navigation. Recent methods combine the efficient rendering of 3D Gaussian Splatting (3DGS) with feature-based localization. These methods rely on direct matching between 2D query features and the 3D Gaussian feature field, but this often results in mismatches due to an inherent bias in the learned Gaussian feature. We theoretically analyze the feature learning process in 3DGS, revealing that the widely adopted alpha-blending optimization inherently introduces bias into 3D point features. This bias stems from the entanglement between individual Gaussians and their neighboring Gaussians, making the learned features unsuitable for precise matching tasks. Motivated by these findings, we propose ULF-Loc, an unbiased landmark feature framework that replaces biased feature optimization with geometry-weighted feature fusion. We further introduce keypoint-consensus landmark sampling to select reliable Gaussians and local geometric consistency verification to reject mismatches caused by rendering artifacts. On the Cambridge Landmarks dataset, ULF-Loc reduces the mean median translation error by 17% compared to the state-of-the-art, while achieving superior efficiency with only 1/10 the training time and 1/6 the GPU memory of STDLoc. Our code is accessible at https://github.com/Cyril-gyd/ULF-Loc.

---

## 论文详细总结（自动生成）

# ULF-Loc 论文中文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：视觉定位是 AR、自主导航等应用的核心技术。近年来，3D Gaussian Splatting（3DGS）因渲染效率高，被用于构建“高斯特征场”，再通过 2D 查询特征与 3D 高斯特征的直接匹配来估计 6-DoF 相机位姿。
- **核心问题**：现有 Feature-3DGS 类方法通常通过 \(\alpha\)-blending 优化高斯特征，使渲染特征与预训练 2D 特征一致；但论文指出，这种优化会**固有地给 3D 点特征引入偏差**，导致 2D-3D 匹配误配，进而降低定位精度。
- **偏差来源**：\(\alpha\)-blending 渲染时，每个高斯的特征会与邻近高斯“纠缠”，目标高斯被迫补偿邻域贡献，学到的特征偏离真实 3D 特征。
- **整体含义**：论文提出 **ULF-Loc**，用“无偏路标特征”替代有偏的 \(\alpha\)-blending 特征优化：先从稠密高斯中采样可靠稀疏路标，再通过几何加权多视角特征融合构造无偏、视角更稳定的 3D 特征，并结合粗到细定位和误匹配剔除，实现更鲁棒、更高效的 3DGS 视觉定位。

## 2. 方法论

### 2.1 理论分析：Feature-3DGS 的固有偏差

- 特征渲染公式为：
  \[
  F_s(u)=\sum_{i\in N(u)} f_i\alpha_iT_i,\quad T_i=\prod_{j<i}(1-\alpha_j)
  \]
  其中 \(f_i\) 为第 \(i\) 个高斯的特征，\(\alpha_i\) 为混合权重。
- 对目标高斯 \(t\)，将渲染特征分解为：
  \[
  F_s(u_k)=w_kf_t+(1-w_k)B_k,\quad w_k=\alpha_tT_t
  \]
  其中 \(B_k\) 为其余高斯的归一化背景特征。
- 假设 2D 特征 \(f^{2D}_k=\mu+\epsilon_k\)，\(\epsilon_k\sim N(0,\Sigma)\)，则最优 3D 特征相对真实特征 \(\mu\) 的期望偏差为：
  \[
  \mathbb{E}[f_t^*]-\mu=\mathbb{E}\left[\frac{1-w_k}{w_k}(\mu-B_k)\right]
  \]
- **结论**：无偏需要 \(w_k=1\)（目标高斯完全主导）或 \(B_k=\mu\)（背景特征与目标一致）；实际遮挡、视角变化下二者均不成立，因此偏差是结构性的。
- 论文还定义了特征距离一致性指标：
  \[
  D(g_i)=1-\frac{1}{|V_i|}\sum_{I\in V_i}\langle f_i,F_t(I)[u_i,v_i]\rangle
  \]
  实验显示 Feature-3DGS 距离分布宽，而特征融合分布尖锐地集中在较小距离，说明 2D-3D 一致性更好。

### 2.2 无偏特征构造：几何加权特征融合（GWFF）

- 不通过 \(\alpha\)-blending 优化每个高斯的特征，而是对每个 3D 高斯直接聚合其在多个可见视图中的 2D 特征：
  \[
  f^{fus}=\sum_{k=1}^{K}w_kf^{2D}_k,\quad \sum_{k=1}^{K}w_k=1
  \]
  线性融合在理论上保证 \(\mathbb{E}[f^{fus}]=\mu\)，避免 \(\alpha\)-blending 偏差。
- **几何权重**：
  \[
  w_{i,k}=n_i\cdot d_{i,k}
  \]
  其中 \(n_i\) 为高斯表面法线，由最小尺度方向得到并消歧；\(d_{i,k}\) 为从高斯中心指向相机中心的归一化观察方向。权重按可见视图归一化。
- 目的：处理非朗伯表面和视角相关外观变化，使融合特征更视角不变、更适合跨视角 2D-3D 匹配。

### 2.3 关键点共识路标采样（K.C. Sampling）

- 稠密 3DGS 高斯对定位存在冗余，直接匹配代价高且易受弱纹理/遮挡高斯影响。
- 对每个高斯 \(g_i\)，将其中心投影到所有训练视图，统计投影点附近存在 2D 关键点的视图数：
  \[
  S_i=\sum_{v\in V}\mathbb{I}\left[\min_{k\in K_v}\|P_{iv}-k\|\le \tau_D\right]
  \]
  其中 \(\tau_D=1\) 像素。
- 使用共识分数引导的随机 k-NN 采样，获得空间均匀、判别性强的稀疏路标集合 \(\tilde{G}\)；默认采样 20,000 个路标，最近邻数 32。

### 2.4 粗到细定位与 LGCV

- **粗定位**：
  - 查询图像提取 2,048 个 SuperPoint 关键点及描述子；
  - 与路标高斯特征计算余弦相似度并匹配；
  - 用 RANSAC + PnP 估计初始位姿 \(P_{coarse}\)。
- **精定位**：
  - 根据初始位姿从 3DGS 渲染 RGB 图像和深度图；
  - 在查询图与渲染图上进行多分辨率、粗到细特征匹配；
  - 粗匹配使用余弦相似度矩阵、dual-softmax 和互最近邻（MNN）建立候选对应。
- **局部几何一致性验证（LGCV）**：
  - 对每个候选匹配，在其 K 邻域内构造三角形对；
  - 检查角一致性：\(|\cos\theta_x-\cos\theta_y|<1-\tau_a\)；
  - 检查尺度一致性：边长比例差异小于 \(\tau_s\)；
  - 统计满足双约束的三角形支持数，低于阈值则剔除；
  - 默认 \(\tau_a=0.9659\)、\(\tau_s=0.1\)、K=8、支持阈值=4。
- 剔除误匹配后，在细特征图上裁剪局部 patch 并再次 MNN 匹配，利用渲染深度将 2D 匹配提升为 3D，最后 RANSAC+PnP 求最终位姿，可迭代优化。

## 3. 实验设计

- **数据集**：
  - **7Scenes**：室内 RGB-D，7 个场景；
  - **12Scenes**：更复杂室内场景，按常见做法使用第一序列测试；
  - **Cambridge Landmarks**：大规模室外场景，含光照变化和运动模糊，5 个场景。
- **评价指标**：
  - 中位平移误差（cm）和中位旋转误差（°）；
  - 召回率：定位误差低于指定阈值（如 5cm/5°、2cm/2°、1cm/1°、50cm/5°、15cm/5°）的图像比例。
- **对比方法类别**：
  - 特征匹配：AS（SIFT）、HLoc、DVLAD+R2D2；
  - APR：DFNet、PMNet、Marepo；
  - SCR：DSAC*、ACE、NeuMap、GLACE；
  - NeRF/3DGS：PNeRFLoc、NeRFMatch、MCLoc、GSplatLoc、GSFFs-PR、STDLoc、GS-CPR 等。
- **主要结果**：
  - 7Scenes：平均中位误差 **0.7 cm / 0.20°**，优于 STDLoc 的 0.8 cm / 0.24°；1cm/1° 召回 **75.0%**，高于 STDLoc 的 72.8% 和 ACE+GS-CPR 的 66%。
  - 12Scenes：平均中位误差 **0.3 cm / 0.15°**，优于 STDLoc 的 0.4 cm / 0.18°；1cm/1° 召回 **94.1%**，高于 STDLoc 的 90.1%。
  - Cambridge Landmarks：平均中位误差 **8.3 cm / 0.13°**，较 STDLoc 的 10.1 cm / 0.14° 降低约 17%，较 NeuMap 的 12 cm / 0.29° 降低约 30%；50cm/5° 召回 93.7%、15cm/5° 召回 72.0%。
- **效率实验**：在 7Scenes Heads 场景比较训练时间与显存。
- **消融实验**：在 Cambridge Landmarks 上比较随机采样（RS）、最远点采样（FPS）、K.C. Sampling；Blending、GWFF、无几何权重 GWFF；是否使用 LGCV；并报告初始位姿与最终位姿召回。
- **其他分析**：路标数量对召回的影响（约 1,000 至 25,000 个路标，20,000 饱和）；LGCV 定性匹配剔除效果；特征距离分布对比。

## 4. 资源与算力

- 论文明确说明所有实验在 **单张 NVIDIA RTX 4090 GPU** 上完成。
- 3DGS 训练遵循原始 3DGS 设置，每个场景训练 **30,000 次迭代**。
- 效率对比（7Scenes Heads 场景）：
  - ULF-Loc：**5 分钟训练，1,086 MB 显存**；
  - STDLoc：50 分钟，6,566 MB；
  - GSplatLoc：1.5 小时，6,986 MB；
  - PNeRFLoc：58 分钟，6,396 MB。
- 论文称相比 STDLoc 约 **1/10 训练时间、1/6 GPU 显存**。
- 未明确报告：总实验累计耗时、GPU 总数量（表述为单卡）、推理时延/FPS、能耗、存储占用等。

## 5. 实验数量与充分性

- **实验规模**：
  - 3 个公开数据集，共约 24 个场景：7Scenes 7 个、12Scenes 12 个、Cambridge 5 个；
  - 4 组主定位结果表（7Scenes、12Scenes、Cambridge、召回率）；
  - 1 组训练时间/显存效率实验；
  - 1 组 8 个 case 的消融实验；
  - 1 组路标数量影响曲线（3 个代表场景）；
  - 1 组 LGCV 定性对比；
  - 另有特征距离分布分析。
- **充分性判断**：
  - 覆盖室内/室外、多类 baseline、多个核心模块消融，整体较充分；
  - 消融主要在 Cambridge Landmarks 上完成，未在 7Scenes/12Scenes 上重复验证；
  - 12Scenes 主表因篇幅仅展示 4 个场景，完整结果在附录；
  - 未报告多次运行均值/方差、随机种子、置信区间；
  - 未做 LGCV 阈值、路标数量在全部数据集上的敏感性分析；
  - 效率比较仅一个场景，且未报告推理时间。
- **公平性判断**：
  - 方法统一使用 SuperPoint 作为特征提取器，baseline 覆盖 FM、APR、SCR、NeRF/GS 多类；
  - 7Scenes/12Scenes 使用 SfM pseudo ground truth，Cambridge 使用公开 ground truth，符合常见协议；
  - 部分 baseline 结果可能直接引用原论文而非统一重跑，检索设置（如 HLoc top-10）和训练环境差异可能影响比较；
  - 表 2 中部分方法存在缺项，召回比较并非所有方法全覆盖。

## 6. 主要结论与发现

- \(\alpha\)-blending 特征优化在 3DGS 中会引入结构性偏差，偏差来源于目标高斯与邻域高斯的纠缠，无法通过简单优化消除。
- 直接对多视角 2D 特征进行几何加权线性融合，可以得到理论无偏且更视角稳定的 3D 路标特征，显著提升 2D-3D 匹配一致性。
- K.C. Sampling 能有效从稠密高斯中筛选几何稳定、判别性强的稀疏路标；相比随机采样和 FPS，明显提升初始位姿和最终定位召回。
- GWFF 相比 Blending 特征和去掉几何权重的版本均带来稳定提升；LGCV 能有效剔除由渲染模糊、伪影导致的误匹配。
- ULF-Loc 在三个基准上取得有竞争力的定位精度，同时训练时间和显存显著低于 Feature-3DGS 类方法，验证了“稀疏无偏路标特征”路线的有效性。

## 7. 优点

- **理论贡献清晰**：对 Feature-3DGS 的 \(\alpha\)-blending 偏差给出可解释的数学分解和期望偏差公式，指出偏差的结构性来源。
- **方法针对性强**：用“直接多视角特征融合”替代“有偏特征场优化”，从根源上规避偏差，而不是后处理修补。
- **效率优势突出**：无需为每个高斯学习高维描述子，仅对稀疏路标构造特征，训练时间和显存大幅下降。
- **模块设计完整**：K.C. Sampling 解决“选哪些路标”，GWFF 解决“如何构造无偏特征”，LGCV 解决“渲染伪影导致误匹配”，形成完整粗到细定位流程。
- **实验覆盖较广**：室内外三个基准、多类 baseline、召回率和效率指标、消融与定性分析结合。
- **工程实用性较好**：默认参数明确，单卡可训练，代码开源，便于复现和集成到重定位/跟踪模块。

## 8. 不足与局限

- **理论假设较强**：偏差分析假设 2D 特征围绕真实 3D 特征独立同分布扰动，实际中遮挡、非朗伯反射、动态物体和优化非凸性会使偏差更复杂。
- **无偏融合的适用边界**：线性加权融合在视角外观差异极大、可见视图权重不可靠或法线估计错误时，未必能保证稳定无偏。
- **依赖场景特定训练与 SfM 位姿**：需要先对每个场景训练 3DGS，并使用 SfM/GT 位姿；扩展到动态场景、超大场景或在线建图仍有挑战。
- **路标采样依赖训练视图和 2D 关键点**：在弱纹理、重复纹理或训练视角覆盖不足区域，路标可靠性和新

- **路标采样依赖训练视图和 2D 关键点**：在弱纹理、重复纹理或训练视角覆盖不足区域，路标可靠性和**新视角泛化能力会下降**；共识分数阈值 \(\tau_D=1\) 像素较严格，可能漏掉训练视角少但实际可用的高斯。
- **对渲染质量敏感**：精定位阶段依赖 3DGS 渲染 RGB 与深度图；若新视角与训练视角差异大，渲染伪影、浮空物或深度误差会直接影响局部 patch 匹配和 2D-3D 提升，LGCV 只能部分缓解。
- **实时性证据不足**：论文强调训练效率，但未系统报告查询阶段端到端时延、各模块耗时占比和 FPS；粗匹配需对 2,048 个查询关键点与约 20,000 个路标计算相似度，精匹配还需渲染与多分辨率匹配，实际部署的实时性仍需验证。
- **评测公平性仍有提升空间**：部分 baseline 结果引用原论文而非统一环境重跑，检索设置、特征提取器和训练协议不完全一致；表 2 召回比较存在方法缺项，难以完全排除协议差异带来的影响。
- **统计稳健性不足**：未报告多次运行的均值/方差、随机种子或置信区间；消融集中在 Cambridge Landmarks，未在 7Scenes/12Scenes 上重复验证，结论的跨数据集普适性仍需补充。
- **场景假设较理想**：方法默认场景静态、训练视图位姿可靠、高斯表面法线可估计；对动态物体、反光/透明材质、严重遮挡和超大尺度场景的适应性尚未充分讨论。
- **超参数敏感性分析有限**：LGCV 的角度阈值 \(\tau_a\)、尺度阈值 \(\tau_s\)、邻域 K、支持数阈值，以及路标数量、最近邻数等，主要给出默认值或单数据集曲线，缺少跨数据集的系统敏感性分析。

## 9. 总体评价与适用场景

- **定位**：ULF-Loc 属于“稀疏无偏路标 + 3DGS 渲染辅助精定位”的技术路线，核心贡献在于揭示并规避 Feature-3DGS 的 \(\alpha\)-blending 结构性偏差，而非单纯堆叠网络或增加特征维度。
- **适用场景**：适合已具备场景级 SfM/位姿、可离线训练 3DGS 的室内外重定位与 AR 定位任务；尤其适合 GPU 显存和训练预算有限、但又需要厘米级精度的应用。
- **不适用或需谨慎的场景**：动态场景、训练视角严重不足、渲染质量差、对查询时延有严格实时要求，或无法获得可靠场景位姿的在线建图场景。
- **研究价值**：论文把“特征场优化偏差”从工程问题提升为可分析的理论问题，并给出“采样—融合—验证”的完整替代方案，对后续 3DGS 定位、神经特征场和稀疏路标设计具有参考意义。
- **后续可改进方向**：引入不确定性感知的视角权重与法线估计、将 LGCV 与学习式离群点剔除结合、报告端到端推理时延、在更多数据集和多次运行下验证统计稳健性，并探索动态/大尺度场景的增量式路标维护。

（完）
