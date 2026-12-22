---
title: Real-time Monocular SLAM with Stochastic Local Newton Optimized 3D Gaussian Splatting
title_zh: 基于随机局部牛顿优化的3D高斯溅射实时单目SLAM
authors: "Haichuan Li, Tomi Westerlund"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=wktBQXOtQS"
tags: ["query:dgs-slam"]
score: 10.0
evidence: 结合3D高斯溅射与局部牛顿优化的实时单目稠密SLAM
tldr: 现有3D高斯溅射SLAM优化数百万高斯参数计算开销大，难以兼顾实时性与建图质量。本文提出FSGS单目SLAM系统，采用参数特定的二阶随机局部牛顿优化，依次求解位置、朝向、尺度、不透明度与颜色参数的局部牛顿步，避免全局Hessian计算。系统利用关键帧间的结构化空间关系，在实时条件下实现稠密重建与精确相机跟踪，显著提升收敛速度。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 优化数百万高斯参数的计算负担使现有3DGS-SLAM难以同时满足实时性与建图质量。
method: 提出FSGS单目SLAM，采用参数特定的二阶随机局部牛顿优化依次求解各高斯属性，避免全局Hessian计算。
result: 在实时条件下实现了稠密重建与准确相机跟踪，并显著加快参数收敛速度。
conclusion: 为实时稠密高斯溅射SLAM提供了一种高效可扩展的优化方案。
---

## Abstract
We present FSGS, a novel monocular SLAM system that integrates Stochastic Local Newton optimization with 3D Gaussian Splatting (3DGS) for real-time dense reconstruction and accurate camera tracking. While existing methods often struggle with the computational burden of optimizing millions of Gaussian parameters, our approach employs a parameter-specific second-order optimization that substantially improves convergence speed while maintaining mapping quality. By sequentially optimizing position, orientation, scaling, opacity, and color parameters through local Newton solves, we achieve efficient updates without the computational overhead of global Hessian calculations. Our method leverages structured spatial relationships between keyframes through a K-nearest neighbor approach, employing secondary targets as preconditioners to prevent optimization overshoot. Experimental evaluation on TUM RGB-D datasets demonstrates that FSGS achieves competitive tracking accuracy (RMSE ATE < 1.5cm) while providing high-fidelity dense reconstructions at interactive rates. The system's robust performance across various indoor environments highlights the effectiveness of combining second-order optimization techniques with neural rendering for real-time SLAM applications.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
结合3D高斯溅射与局部牛顿优化的实时单目稠密SLAM。

### 2. 核心内容
现有3D高斯溅射SLAM优化数百万高斯参数计算开销大，难以兼顾实时性与建图质量。本文提出FSGS单目SLAM系统，采用参数特定的二阶随机局部牛顿优化，依次求解位置、朝向、尺度、不透明度与颜色参数的局部牛顿步，避免全局Hessian计算。系统利用关键帧间的结构化空间关系，在实时条件下实现稠密重建与精确相机跟踪，显著提升收敛速度。

### 3. 对应检索需求
real time dense SLAM using Gaussian splatting scene representations。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=wktBQXOtQS](https://openreview.net/forum?id=wktBQXOtQS)
