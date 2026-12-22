---
title: "PFGS: Pose-Fused 3D Gaussian Splatting for Complete Multi-Pose Object Reconstruction"
title_zh: PFGS：面向完整多姿态物体重建的位姿融合3D高斯溅射
authors: "Ting-Yu Yen, Yu-Sheng Chiu, Shih-Hsuan Hung, Peter Wonka, Hung-Kuo Chu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=8bJs2ElHGM"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 位姿感知的3D高斯溅射融合与全局局部配准，用于多姿态重建
tldr: 现有3D高斯溅射多假设物体以单一静态姿态采集，导致遮挡与自遮挡区域缺失、重建不完整。本文提出位姿感知的PFGS框架，在给定主姿态与若干辅助姿态图像时，迭代地将每组辅助视角融合进主姿态的统一3D高斯表征，其融合策略结合全局与局部配准以有效合并视角并细化模型。实验表明该方法能重建出更完整的物体几何与外观，拓展了高斯溅射在真实多姿态采集场景下的适用性。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有3D高斯溅射假设物体单一静态姿态采集，遮挡区域缺失导致重建结果不完整。
method: 提出位姿感知的PFGS框架，结合全局与局部配准迭代融合辅助姿态图像到统一高斯表征。
result: 在多姿态采集数据上重建出更完整的物体，补全了遮挡与自遮挡区域。
conclusion: 将位姿配准与高斯溅射融合，提升了真实采集条件下物体重建的完整性。
---

## Abstract
Recent advances in 3D Gaussian Splatting (3DGS) have enabled high-quality, real-time novel-view synthesis from multi-view images. However, most existing methods assume the object is captured in a single, static pose, resulting in incomplete reconstructions that miss occluded or self-occluded regions. We introduce PFGS, a pose-aware 3DGS framework that addresses the practical challenge
of reconstructing complete objects from multi-pose image captures. Given images of an object in one main pose and several auxiliary poses, PFGS iteratively fuses each auxiliary set into a unified 3DGS representation of the main pose. Our pose-aware fusion strategy combines global and local registration to merge views effectively and refine the 3DGS model. While recent advances in 3D foundation models have improved registration robustness and efficiency, they remain limited by high memory demands and suboptimal accuracy. PFGS overcomes these challenges by incorporating them more intelligently into the registration process: it leverages background features for per-pose camera pose estimation and employs foundation models for cross-pose registration. This design captures the best of both approaches while resolving background inconsistency issues. Experimental results demonstrate that PFGS consistently outperforms strong baselines in both qualitative and quantitative evaluations, producing more complete reconstructions and higher-fidelity 3DGS models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
位姿感知的3D高斯溅射融合与全局局部配准，用于多姿态重建。

### 2. 核心内容
现有3D高斯溅射多假设物体以单一静态姿态采集，导致遮挡与自遮挡区域缺失、重建不完整。本文提出位姿感知的PFGS框架，在给定主姿态与若干辅助姿态图像时，迭代地将每组辅助视角融合进主姿态的统一3D高斯表征，其融合策略结合全局与局部配准以有效合并视角并细化模型。实验表明该方法能重建出更完整的物体几何与外观，拓展了高斯溅射在真实多姿态采集场景下的适用性。

### 3. 对应检索需求
Papers central to 帮我查找3D高斯溅射SLAM论文, especially work that connects or combines: Gaussian splatting SLAM methods for simultaneous localization and mapping; 3D Gaussian Splatting papers for simultaneous localization and mapping; real time dense SLAM using Gaussian splatting scene representations; novel Gaussian splatting SLAM methods for camera tracking and photorealistic mapping; photorealistic 3D reconstruction and pose estimation with Gaussian splatting SLAM.

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=8bJs2ElHGM](https://openreview.net/forum?id=8bJs2ElHGM)
