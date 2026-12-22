---
title: Fusion of Depth and Semantics for Probabilistic Floorplan Localization
title_zh: 融合深度与语义的概率化平面图定位
authors: "Ye, Kecheng, Chen, Mao, Zhang, Xiangkai, Yang, Xu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ye_Fusion_of_Depth_and_Semantics_for_Probabilistic_Floorplan_Localization_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 5.0
evidence: 融合深度与语义信息的概率化定位
tldr: 针对室内平面图定位中环境、几何与语义歧义导致相机位姿估计不稳定的问题，论文提出平面图感知的概率融合框架，在统一架构中联合建模深度与语义信息。方法将图像表示为带深度或语义标注的射线集合，并与2D平面图对齐，通过概率融合缓解单一线索的歧义。该工作为室内机器人与AR提供了一种轻量、长期稳定的定位方案，也展示了互补模态融合在定位中的价值。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1455, \"height\": 844}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1455, \"height\": 1056}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1455, \"height\": 1056}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1455, \"height\": 1056}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1280, \"height\": 930}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 614, \"height\": 639}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 710, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 710, \"height\": 627}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 635, \"height\": 644}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 1234, \"height\": 859}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 1280, \"height\": 656}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 1280, \"height\": 884}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 1280, \"height\": 884}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 1455, \"height\": 844}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 609, \"height\": 624}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 807, \"height\": 1280}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 922, \"height\": 1446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 517, \"height\": 562}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 522, \"height\": 559}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 922, \"height\": 1446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 769, \"height\": 1037}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 563, \"height\": 577}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 625, \"height\": 594}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 588, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 1455, \"height\": 844}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 878, \"height\": 1180}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 878, \"height\": 1178}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 1280, \"height\": 987}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 1280, \"height\": 987}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 7, \"index\": 31, \"width\": 565, \"height\": 558}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 7, \"index\": 32, \"width\": 615, \"height\": 578}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 7, \"index\": 33, \"width\": 1455, \"height\": 844}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 7, \"index\": 34, \"width\": 613, \"height\": 558}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 7, \"index\": 35, \"width\": 1280, \"height\": 990}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 8, \"index\": 36, \"width\": 948, \"height\": 953}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 8, \"index\": 37, \"width\": 640, \"height\": 360}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 8, \"index\": 38, \"width\": 1435, \"height\": 1091}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 8, \"index\": 39, \"width\": 1392, \"height\": 1091}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 8, \"index\": 40, \"width\": 1484, \"height\": 1083}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 1484, \"height\": 1081}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 8, \"index\": 42, \"width\": 849, \"height\": 853}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-fusion-of-depth-and-semantics-for-probabilistic-floorplan-localization-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 8, \"index\": 43, \"width\": 848, \"height\": 853}]"
motivation: 针对室内平面图定位受环境、几何和语义歧义影响的问题，旨在利用互补线索实现稳定相机位姿估计。
method: 提出平面图感知的概率融合框架，将深度与语义信息统一建模为射线并与2D平面图对齐。
result: 框架通过深度与语义的概率融合缓解多类歧义，实现相对2D平面图的相机位姿定位。
conclusion: 该工作为室内机器人与AR提供了轻量且长期稳定的多模态平面图定位方案。
---

## Abstract
Floorplan localization aims to estimate the camera pose of a query image with respect to a 2D floorplan, providing a lightweight and long-term stable alternative to localization based on 3D maps or large image databases for indoor robotics and AR. Recent methods frame the problem as ray-based matching, representing the image as a set of rays annotated with depth or semantic labels and aligning them with the floorplan. However, they still face challenges in addressing the complexity of indoor environments, which can be decomposed into environmental, geometric, and semantic ambiguities.To address these ambiguities, we propose a floorplan-aware probabilistic fusion framework that models both depth and semantic information within a unified architecture. Our framework also combines a distribution-based ray confidence estimator, which down-weights uncertain geometric hypotheses, with a probabilistic semantic matching scheme based on Jensen-Shannon divergence (JSD), which preserves and leverages informative semantic ambiguity instead of collapsing it into hard labels. Experiments on challenging benchmarks demonstrate that our approach significantly outperforms prior methods in both robustness and accuracy.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究任务**：平面图定位（floorplan localization），即仅给定一张单目 RGB 查询图像和一张 2D 平面图，估计相机在平面图坐标系中的位姿 \(p=(x,y,\theta)\)。该任务面向室内机器人与 AR，目标是提供一种比 3D 地图或大规模图像数据库更轻量、长期稳定的定位方案。
- **背景与现状**：近期方法将问题建模为“射线匹配”：把图像表示为带深度或语义标签的射线集合，再与平面图渲染的射线对齐。深度射线提供几何度量信息，语义射线增强候选位姿区分度，但二者通常由独立网络预测、仅在后期融合。
- **核心挑战**：论文将图像—平面图匹配中的“感知歧义”分解为三类：
  - **环境歧义**：家具、动态遮挡等非结构元素使深度和语义线索可能分别“锁定”不同噪声，难以形成一致解释。
  - **几何歧义**：即使深度预测准确，仍需沿射线从多个候选深度中选择对应平面图深度的值，而非图像深度。
  - **语义歧义**：室内语义类别并非互斥，单条射线可能同时具有多种语义属性，硬标签匹配容易过惩罚。
- **整体含义**：论文主张深度与语义是互补证据——几何决定度量精度，语义在深度筛出的候选中提供更强判别力；应在统一概率框架中联合建模，并显式处理不确定性，而不是简单晚期融合。

## 2. 方法论

### 2.1 总体流程

- 输入为图像 \(I\) 与平面图 \(F\)，将状态空间离散为候选位姿集合，对每个候选位姿构造观测似然 \(P(I|p,F)\)。
- 方法分两阶段：
  1. **平面图感知的统一融合架构**：在共享表示上联合预测概率化深度射线、语义射线及房间类型。
  2. **概率化位姿评分**：将深度分布与语义分布分别转换为深度概率体和语义概率体，加权融合后选择得分最高位姿。

### 2.2 平面图感知统一融合架构

- **共享图像编码**：使用 DINOv2 图像编码器提取密集特征图 \(Z\) 和全局图像描述子 \(z_{\text{cls}}\)；全局描述子用于房间分类。
- **平面图编码**：平面图及其掩码经平面图编码器得到全局布局特征，并投影为布局 token \(t_F\)，作为场景尺度与结构先验注入图像特征。
- **射线 token 化**：对特征图做自适应宽度调整，将每一列视为垂直 token 序列，并拼接布局 token \(t_F\)，形成共享的增强序列。
- **模态特定查询**：深度分支和语义分支分别维护可学习查询，通过多头注意力从同一共享序列中读取信息，得到初始深度表示 \(H_{d,0}\) 与语义表示 \(H_{s,0}\)。相比垂直均值池化，这种设计让不同模态以各自方式聚合证据。
- **跨模态迭代交互**：将深度与语义特征送入多层跨注意力块，二者互相作为上下文更新：
  - 深度特征通过跨注意力读取语义特征，语义特征也读取深度特征；
  - 配合残差连接和前馈网络迭代细化；
  - 几何歧义可借助语义上下文消解，语义预测也可受几何结构正则化。
- **输出**：轻量 MLP 头将最终射线特征投影为离散深度分布、语义类别分布和房间类型预测。

### 2.3 基于分布的射线置信度估计器

- **动机**：传统射线方法用平面图 GT 深度监督预测深度，使单一预测器同时承担“忠实于图像证据”和“选择平面图深度”两个任务；在杂乱场景中容易顾此失彼。
- **深度概率化**：对每条射线的深度 logits 做 softmax，得到离散深度区间上的分布 \(\pi_i\)，以分布期望作为预测深度 \(\hat d_i\)。
- **置信度计算**：将射线特征、深度分布投影后与分布熵 \(H_i\) 拼接，经线性层和 sigmoid 输出每条射线的标量置信度 \(c_i\in[0,1]\)。高熵、双峰/多峰分布通常对应不可靠几何假设。
- **深度差异评分**：对候选位姿 \(p\)，渲染平面图深度 \(d_i^{fp}(p)\)，计算加权深度差异：
  - 对每条射线计算预测深度与平面图渲染深度的绝对差；
  - 以置信度 \(c_i\) 加权平均，得到深度差异图；
  - 再缩放为深度概率体，差异越小概率越高。
- **训练监督**：期望深度用 L1 损失监督平面图 GT 深度；置信度估计器使用“深度误差乘以置信度 + \(\lambda(1-c_i)^2\) 正则”的损失，使模型学习对本身歧义的射线降权。

### 2.4 基于 JSD 的概率语义匹配

- **语义输出**：语义头为每条射线输出 \(C_s\) 维语义概率向量 \(R_i\)，表示模型对墙、门、窗等类别的信念分布。
- **候选位姿语义目标**：对候选位姿 \(p\)，从语义平面图渲染对应射线的目标分布 \(P_i\)。
- **JSD 匹配**：语义差异定义为所有射线 Jensen–Shannon 散度之和：
  - \(D_s(p)=\sum_i \mathrm{JSD}(R_i\|P_i)\)；
  - 再通过参数 \(\alpha\) 逆缩放转换为语义概率体。
- **相对交叉熵的优势**：
  - CE 在目标概率很小时会给出极大惩罚，单条解释不佳的射线可能主导位姿评分；JSD 对称、有界，对“歧义但兼容”的预测给出有限合理惩罚。
  - JSD 对 logits 温度缩放的经验稳定性更好。
  - 语义概率向量位于概率单纯形上，可线性插值，从而在射线下采样时保留（平滑后的）不确定性，而非退化为多数投票硬标签。
- **最终融合**：深度概率体与语义概率体加权求和，取最高概率候选位姿作为预测。

## 3. 实验设计

- **数据集/场景**：
  - **Structured3D（S3D）**：合成、大规模、照片级真实室内数据集；使用 **S3D(full)**（3,296 个带家具房屋）和 **S3D(empty)**（3,496 个无家具房屋）评估不同杂乱程度下的鲁棒性。
  - **Zillow Indoor Dataset（ZInD）**：真实室内数据集，含 1,575 个场景，主要为 360° 全景并标注房间布局、窗、门、开口；实验中裁剪为透视 RGB 图像。
- **Benchmark 指标**：定位召回率，报告定位误差在 **0.1 m、0.5 m、1 m、以及 1 m 且 30° 朝向误差**以内的查询比例。
- **对比方法**：
  - 语义感知射线方法：**SemRayLoc**（主要 SOTA 基线）。
  - 深度/几何方法：**F3Loc**、**3DP**、**RSKFLoc**、**LASER**；部分为单帧单视角版本（表中下标 s）。
  - 作者还报告仅使用深度分支的 **Ours_d**，以与深度-only 基线公平比较。
  - 提供 **ORACLE** 上界，即使用 GT 深度与语义射线的定位结果。
- **主要实验表**：
  - 表 1：S3D(full) 与 S3D(empty) 定位召回。
  - 表 2：ZInD 定位召回。
  - 表 3：S3D(full) 测试集深度 MAE 与 4 类语义分类准确率。
  - 表 4：S3D(full) 消融，考察统一融合架构（UFA）、平面图感知（FPA）、置信度估计器、JSD 语义匹配、refine 策略。
- **定性/机制分析**：图 3 展示射线预测样例；图 4 分析熵—置信度、深度误差—置信度关系及双峰分布案例；图 5 对比硬标签投票与概率语义匹配。

## 4. 资源与算力

- 论文正文**未明确报告** GPU 型号、数量、训练时长、参数量、训练轮次或推理延迟等算力信息。
- 仅可确认使用 **DINOv2** 作为图像编码器，并提到室内定位系统有实时性需求；但未给出实际运行时间或硬件配置。
- 因此，无法从论文判断训练/推理成本，也无法复现其算力预算。

## 5. 实验数量与充分性

- **实验规模**：主要包括 3 个数据集设置（S3D full、S3D empty、ZInD）的定位召回、1 个预测性能表、1 个含 11 行配置的消融表，以及 2 组机制/案例可视化分析。若按不同阈值和配置计，结果数量较多。
- **充分性**：
  - 覆盖合成与真实数据、带家具与空房、多个严格阈值、深度-only 对照、语义方法对照、ORACLE 上界、深度/语义预测指标和逐组件消融，整体较系统。
  - 消融控制较细：分别加入 FPA、置信度、JSD、refine，并在 SemRayLoc 与 UFA 上对比，能较好说明各模块贡献。
- **公平性**：
  - 对 S3D(empty) 和 ZInD 中原始论文未报告的结果，作者称通过公开代码重跑；Ours_d 与深度-only 基线比较也较公平。
  - 使用 ORACLE 上界和统一 refine 设置有助于控制变量。
  - 但部分基线为单帧单视角版本，与完整模型设置并非完全一致；重跑的具体配置、超参和训练细节未充分展开。
- **仍显不足**：
  - 消融主要在 S3D(full) 上完成，未在 ZInD 或 S3D(empty) 上重复全部消融。
  - 未报告多次运行的方差、置信区间或统计显著性检验。
  - 对 \(\alpha\)、\(\lambda\)、融合权重等超参的敏感性分析缺失。
  - 房间类型预测虽在架构中提及，但缺少单独实验评估。

## 6. 主要结论与发现

- **S3D(full)**：完整模型达到 **71.4% R@1 m, 30°**，SemRayLoc 为 57.5%，提升 **13.9 个百分点**；在 0.1 m 严格阈值下达到 12.0%，SemRayLoc 为 5.7%。仅深度分支的 Ours_d 也达到 60.8%，已超过 SemRayLoc 的 57.5%，说明统一融合反哺了深度分支。
- **S3D(empty)**：完整模型达到 **75.1% R@1 m, 30°**，优于 SemRayLoc 的 67.2% 和 F3Loc 的 42.8%。
- **杂乱鲁棒性**：从 S3D(empty) 到 S3D(full)，F3Loc 从 42.8% 降至 21.3%（下降 21.5 个百分点），SemRayLoc 从 67.2% 降至 57.5%，而本文方法从 75.1% 降至 71.4%，仅下降 3.7 个百分点，显示对家具/杂乱环境更鲁棒。
- **ZInD 真实数据**：完整模型达到 **50.2% R@1 m, 30°** 和 8.1% R@0.1 m，明显优于 SemRayLoc 的 31.9% 和 3.3%；Ours_d 的 35.4% 也优于 F3Loc_s 的 11.5%，表明从合成到真实场景具有一定泛化能力。
- **射线预测质量**：表 3 中深度 MAE 从 SemRayLoc 的 0.423 m 降至 0.287 m，4 类语义准确率从 89.1% 升至 94.5%，说明定位提升与射线级预测改善一致。
- **消融结论**：
  - UFA + refine 相比 SemRayLoc + refine 在 1 m, 30° 上提升 10.2 个百分点

### 消融结论（续）

- **平面图感知（FPA）**：在统一融合架构上加入平面图布局 token 后，定位召回进一步提升，说明场景尺度与结构先验有助于约束射线—平面图匹配，缓解几何歧义。
- **置信度估计器**：消融显示移除置信度加权后性能下降，表明显式建模射线可靠性、对高熵或多峰深度分布降权，是提升杂乱场景鲁棒性的关键。
- **JSD 语义匹配**：相比硬标签或交叉熵式匹配，JSD 在语义歧义射线上给出更平滑、有界的惩罚，有助于避免单条解释不佳的射线主导候选位姿评分。
- **refine 策略**：与 UFA 结合时带来稳定增益；作者将 UFA + refine 与 SemRayLoc + refine 对比，说明提升并非仅来自后处理细化，而主要来自统一概率融合架构。
- **深度分支的反哺效应**：仅使用深度分支的 Ours_d 已超过 SemRayLoc，说明语义上下文参与联合建模后，不仅提升语义判别，也能反向正则化深度预测，使几何分支受益。
- **ORACLE 上界**：GT 深度与语义射线下的定位结果仍高于完整模型，说明射线级预测误差与候选深度选择仍是主要瓶颈，方法尚未触及任务上界。

## 7. 局限性与潜在问题

- **算力与效率信息缺失**：论文未报告 GPU 型号、训练时长、参数量、推理延迟或内存占用。由于任务面向机器人与 AR，实时性与轻量化是重要卖点，但缺少这些数据会削弱其实际部署说服力。
- **消融覆盖范围有限**：主要消融在 S3D(full) 上完成，未在 S3D(empty) 与 ZInD 上重复全部组件消融；因此各模块在空房、真实场景中的贡献是否一致仍不清楚。
- **统计显著性不足**：未报告多次运行的方差、置信区间或显著性检验，难以判断不同配置间提升是否稳定。
- **超参敏感性缺失**：JSD 逆缩放参数 \(\alpha\)、置信度正则系数 \(\lambda\)、深度与语义概率体融合权重等均未做敏感性分析，实际应用时调参成本与鲁棒性未知。
- **房间类型预测缺少独立评估**：架构中引入房间类型预测，但实验表未单独报告房间分类精度或其定位增益，相关模块的必要性证据不足。
- **真实场景召回仍偏低**：ZInD 上最佳 R@1 m, 30° 为 50.2%，R@0.1 m 仅 8.1%，说明从合成到真实场景的泛化虽有提升，但离高可靠室内定位仍有距离。
- **依赖平面图与语义标注质量**：方法假设可获得 2D 平面图及语义/房间标注；若平面图存在绘制误差、语义标签体系不一致或房间结构缺失，概率匹配可能退化。
- **动态与遮挡处理仍有限**：置信度机制可降权不可靠射线，但论文未系统评估动态物体、强遮挡、光照变化、运动模糊等真实干扰。
- **基线设置不完全对等**：部分对比方法为单帧单视角版本，且部分结果由作者重跑；重跑配置、训练细节与超参未充分展开，公平性虽大体合理但仍有复现疑虑。

## 8. 启发与可复用点

- **统一概率框架优于晚期融合**：将深度与语义放在共享表示和跨模态迭代交互中联合建模，可让几何与语义互相消歧，而不是各自预测后再加权。
- **显式不确定性建模**：深度分布熵与学习到的射线置信度可直接用于位姿评分降权，为处理感知歧义提供了可复用范式。
- **JSD 作为概率语义匹配损失**：相比交叉熵，JSD 对称、有界、对歧义兼容预测更宽容，适合语义类别非互斥的室内场景。
- **平面图 token 注入**：将平面图全局布局特征作为 token 注入图像射线序列，是一种轻量的场景先验融合方式。
- **ORACLE 上界分析**：通过 GT 射线定位上界定位瓶颈，有助于区分“感知预测误差”与“位姿搜索/匹配误差”。

## 9. 总体评价

- **创新性**：论文将深度与语义从“独立预测、后期融合”推进到“统一概率融合”，并显式引入射线置信度与 JSD 概率语义匹配，问题分解清晰，方法设计有针对性和一致性。
- **实验强度**：覆盖合成与真实、带家具与空房、多个严格阈值、深度-only 对照、ORACLE 上界、射线级预测指标与逐组件消融，整体较系统；在 S3D 与 ZInD 上均显著优于 SemRayLoc。
- **主要短板**：算力与效率信息缺失、消融数据集覆盖不足、超参敏感性与统计显著性未报告、房间类型模块缺少独立验证，真实场景绝对召回仍有限。
- **综合判断**：这是一篇问题定义清楚、方法有较强创新性、实验证据较充分的平面图定位论文；其核心贡献——统一概率融合、置信度加权射线评分与 JSD 语义匹配——对室内定位与具身智能中的多模态地图匹配具有较好参考价值，但可复现性与实际部署效率仍需补充验证。

（完）
