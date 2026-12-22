---
title: "MAV-SLAM: Multi-LLM-Agent Crew for Visual SLAM with 3D Gaussian Splatting"
title_zh: MAV-SLAM：基于多LLM智能体协同的3D高斯溅射视觉SLAM
authors: "Jian Yao, Lisha Tang, Yang Li, Danping Zou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=duIZUIRKJB"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 结合3D高斯溅射与多LLM智能体的视觉SLAM框架
tldr: 视觉SLAM在图像退化与处理策略差异下定位精度显著下降，传统流程难以自主应对动态扰动。本文提出MAV-SLAM框架，以多LLM智能体协同方式主动感知图像质量退化、自主制定并部署适配的处理策略，并与3D高斯溅射场景表示结合完成定位与建图。方法在退化环境下提升了位姿估计的度量精度与系统鲁棒性。该工作属于高斯溅射SLAM的直接探索，为智能自适应SLAM提供了新思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 环境导致的图像退化与处理策略差异会严重损害视觉SLAM的定位精度与鲁棒性。
method: 提出多LLM智能体编排的视觉SLAM框架，自主感知图像质量退化并选择补偿策略，结合3D高斯溅射表示。
result: 在存在动态扰动与图像退化的场景中提升了定位度量精度与系统自适应能力。
conclusion: 该工作将智能体编排引入高斯溅射SLAM，推动了自适应鲁棒定位建图的发展。
---

## Abstract
Visual Simultaneous Localization and Mapping (SLAM) reconstructs the metric structure of the physical world from sensor imagery, enabling precise robotic pose estimation. However, environmentally induced image degradation and varied image processing strategie significantly compromise localization accuracy. Intelligent SLAM systems address this challenge by autonomously perceiving dynamic perturbations and formulating adaptive processing strategies, further identifying and deploying optimal methodologies to achieve target localization objectives with enhanced metric precision. This paper introduces MAV-SLAM, a novel Multi-LLM-Agent-Orchestrated visual SLAM framework that proactively identifies and compensates for suboptimal image quality while autonomously selecting optimal depth estimation models. Specifically, we integrate a visual-language model that performs autonomous image restoration guided by image quality assessment, significantly enhancing SLAM localization performance. Furthermore, we implement a routing large language model for adaptive depth estimation, which consequently elevates the quality of 3D reconstruction via 3D Gaussian Splatting (3DGS). Rigorous evaluation across multiple benchmarks demonstrates that MAV-SLAM exhibits superior performance in both localization accuracy and 3DGS-based reconstruction fidelity, validating its effectiveness in real-world scenarios.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
结合3D高斯溅射与多LLM智能体的视觉SLAM框架。

### 2. 核心内容
视觉SLAM在图像退化与处理策略差异下定位精度显著下降，传统流程难以自主应对动态扰动。本文提出MAV-SLAM框架，以多LLM智能体协同方式主动感知图像质量退化、自主制定并部署适配的处理策略，并与3D高斯溅射场景表示结合完成定位与建图。方法在退化环境下提升了位姿估计的度量精度与系统鲁棒性。该工作属于高斯溅射SLAM的直接探索，为智能自适应SLAM提供了新思路。

### 3. 对应检索需求
Gaussian splatting SLAM methods for simultaneous localization and mapping。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=duIZUIRKJB](https://openreview.net/forum?id=duIZUIRKJB)
