---
title: "ST-VLO: Unified Spatio-Temporal Correlation for Visual-LiDAR Odometry with Temporal Drift Compensation"
title_zh: ST-VLO：统一时空关联与时间漂移补偿的视觉-激光雷达里程计
authors: "Mengmeng Liu, Jiuming Liu, Michael Ying Yang, Chaokang Jiang, Jiangtao Li, Yunpeng Zhang, Hesheng Wang, Francesco Nex, Hao Cheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=XwFXJ38jET"
tags: ["query:multisensor"]
score: 8.0
evidence: 融合异构视觉与LiDAR信息进行定位并补偿漂移
tldr: 现有视觉-激光里程计多为成对帧处理，时间信息利用不足，且在动态环境中累积漂移严重。本文提出ST-VLO框架，基于Mamba构建统一的时空关联模块，跨多帧片段融合异构视觉与LiDAR信息，并设计时间漂移补偿模块迭代学习残差修正。实验表明该方法在4D动态环境中有效抑制累积漂移、提升定位精度，同时保持较高效率，为多传感器里程计提供了新思路。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 既有成对帧里程计对时序信息挖掘不足，且长期累积漂移限制了动态环境下的定位精度。
method: 基于Mamba构建统一时空关联模块跨帧融合视觉与LiDAR异构信息，并设计时间漂移补偿模块迭代学习残差修正。
result: 在4D动态环境定位中有效抑制累积漂移，提升精度并保持高效推理。
conclusion: 该工作将异构传感器融合与漂移补偿统一到流式里程计框架中，适用于鲁棒定位。
---

## Abstract
We propose an effective and efficient visual-LiDAR odometry framework named ST-VLO, which establishes the unified spatio-temporal correlation with Mamba models and addresses the long-standing cumulative drift problem with temporal compensation for the localization in 4D dynamic environments. 
Specifically, ST-VLO includes a novel unified spatial-temporal correlation module established on Mamba to fuse heterogeneous visual and LiDAR information across multi-frame video clips, overcoming the insufficient temporal information exploration in previous pairwise odometry methods. Furthermore, a Temporal Drift Compensation module is designed to minimize cumulative drifts by iteratively learning correction residuals from multiple history frames. To strengthen the spatial feature representation on salient features, we also propose a Keypoint-Aware Auxiliary Loss with a winner-takes-all strategy.
ST-VLO achieves state-of-the-art performance on two commonly-used autonomous driving datasets, surpassing previous methods with a 19\% \( t_{rel} \) and 22\% \( r_{rel} \) reduction on KITTI, and a 18\% ATE and 16\% RPE reduction on Argoverse.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
融合异构视觉与LiDAR信息进行定位并补偿漂移。

### 2. 核心内容
现有视觉-激光里程计多为成对帧处理，时间信息利用不足，且在动态环境中累积漂移严重。本文提出ST-VLO框架，基于Mamba构建统一的时空关联模块，跨多帧片段融合异构视觉与LiDAR信息，并设计时间漂移补偿模块迭代学习残差修正。实验表明该方法在4D动态环境中有效抑制累积漂移、提升定位精度，同时保持较高效率，为多传感器里程计提供了新思路。

### 3. 对应检索需求
localization methods that fuse data from multiple complementary sensors。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=XwFXJ38jET](https://openreview.net/forum?id=XwFXJ38jET)
