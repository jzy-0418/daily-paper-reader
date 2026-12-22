---
title: "Flash-Mono: Feed-Forward Accelerated Gaussian Splatting Monocular SLAM"
title_zh: Flash-Mono：前馈加速的高斯溅射单目SLAM
authors: "Zicheng Zhang, Ke Wu, Xiangting Meng, Keyu Liu, Jieru Zhao, Wenchao Ding"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=nv3q3crc5D"
tags: ["query:dgs-slam"]
score: 10.0
evidence: 前馈加速的高斯溅射单目SLAM系统
tldr: 针对单目3D高斯溅射SLAM因逐场景从零训练导致效率低、几何精度差且缺乏跨帧尺度一致性的问题，本文提出Flash-Mono系统，包含多帧上下文驱动的循环前馈预测前端、2D高斯溅射建图后端以及基于隐状态的高效回环模块。实验表明该前馈范式显著提升运行效率与多视角一致性，为实时高精度单目高斯溅射SLAM提供了新路径。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 单目3DGS SLAM受限于耗时的从零优化与单帧几何先验导致的帧间尺度不一致，效率与精度均不理想。
method: 提出Flash-Mono，由多帧递归前馈预测前端、2D高斯溅射建图后端和隐状态回环模块组成，直接预测高斯属性。
result: 实验显示该系统在时间效率、几何精度和多视角一致性上均优于传统逐场景优化式单目GS SLAM。
conclusion: 验证了前馈范式在高斯溅射单目SLAM中的有效性，推动了实时一致的稠密建图与定位。
---

## Abstract
Monocular 3D Gaussian Splatting SLAM suffers from critical limitations in time efficiency, geometric accuracy, and multi-view consistency. These issues stem from the time-consuming $\textit{Train-from-Scratch}$ optimization and the lack of inter-frame scale consistency from single-frame geometry priors. We contend that a feed-forward paradigm, leveraging multi-frame context to predict Gaussian attributes directly, is crucial for addressing these challenges. We present Flash-Mono, a system composed of three core modules: a feed-forward prediction frontend, a 2D Gaussian Splatting mapping backend, and an efficient hidden-state-based loop closure module. We trained a recurrent feed-forward frontend model that progressively aggregates multi-frame visual features into a hidden state via cross attention and jointly predicts camera poses and per-pixel Gaussian properties. By directly predicting Gaussian attributes, our method bypasses the burdensome per-frame optimization required in optimization-based GS-SLAM, achieving a $\textbf{10x}$ speedup while ensuring high-quality rendering. The power of our recurrent architecture extends beyond efficient prediction. The hidden states act as compact submap descriptors, facilitating efficient loop closure and global $\mathrm{Sim}(3)$ optimization to mitigate the long-standing challenge of drift. For enhanced geometric fidelity, we replace conventional 3D Gaussian ellipsoids with 2D Gaussian surfels. Extensive experiments demonstrate that Flash-Mono achieves state-of-the-art performance in both tracking and mapping quality, highlighting its potential for embodied perception and real-time reconstruction applications.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
前馈加速的高斯溅射单目SLAM系统。

### 2. 核心内容
针对单目3D高斯溅射SLAM因逐场景从零训练导致效率低、几何精度差且缺乏跨帧尺度一致性的问题，本文提出Flash-Mono系统，包含多帧上下文驱动的循环前馈预测前端、2D高斯溅射建图后端以及基于隐状态的高效回环模块。实验表明该前馈范式显著提升运行效率与多视角一致性，为实时高精度单目高斯溅射SLAM提供了新路径。

### 3. 对应检索需求
Gaussian splatting SLAM methods for simultaneous localization and mapping。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=nv3q3crc5D](https://openreview.net/forum?id=nv3q3crc5D)
