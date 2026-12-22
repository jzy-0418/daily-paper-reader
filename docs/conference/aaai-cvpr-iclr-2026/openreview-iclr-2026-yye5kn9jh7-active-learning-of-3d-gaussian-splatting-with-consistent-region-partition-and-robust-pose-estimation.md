---
title: Active Learning of 3D Gaussian Splatting with Consistent Region Partition and Robust Pose Estimation
title_zh: 具有一致区域划分与鲁棒位姿估计的3D高斯溅射主动学习
authors: "Ruiqi Li, Yiu-ming Cheung"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=yye5kN9jH7"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 面向高斯溅射扫描的鲁棒位姿估计，非完整SLAM
tldr: 针对辐射场扫描依赖人工经验采集图像、缺少采集阶段反馈导致重复或信息不足的问题，本文提出面向3D高斯溅射的主动学习算法，通过一致区域划分与鲁棒位姿估计来选择并定位最具信息量的下一张图像。实验表明该策略能有效减少采集冗余、提升重建流程效率，为高斯溅射的高效数据采集与位姿估计提供了新方法。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 辐射场扫描通常需要用户凭经验采集大量图像，缺乏采集阶段的反馈，容易重复或遗漏信息，降低重建效率。
method: 提出主动学习算法，划分一致区域并鲁棒估计最具信息量图像的位姿，用以指导下一视角的图像采集。
result: 实验表明该方法在减少冗余采集的同时提升了重建效率，并能稳定给出高质量视角位姿。
conclusion: 为高斯溅射的主动数据采集与鲁棒位姿估计提供了有效方案，改善了扫描工作流效率。
---

## Abstract
Radiance fields have been successful in reconstructing 3D assets for scenes presented in Virtual Reality and Augmented Reality (VR/AR). The general workflow of scanning objects with radiance field representation involves a heavy workload of capturing images depicting the object empirically by the user, and lacks feedback for the image collection stage. This would lead to potential repeated or deficient gathering of information, affecting the efficiency of the reconstruction workflow. In this paper, we therefore present an active learning algorithm for 3D Gaussian Splatting that guides the image capturing by estimating the pose of the most informative image. Specifically, our method first partitions the consistent regions in the model by analyzing the Gaussian attributes and visibility features. Then, we determine the informative region to explore by estimating the semantic feature variance of each Gaussian, which evaluates the quality of the Gaussian cloud from the semantic level features. Furthermore, we tackle the practical problem of noise in the pose of the collected image via a robust pose optimization method. Extensive experimental results on both synthetic and real-world scenes demonstrate the remarkable performance of our algorithm in active learning of the radiance field under both accurate and noisy pose conditions.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向高斯溅射扫描的鲁棒位姿估计，非完整SLAM。

### 2. 核心内容
针对辐射场扫描依赖人工经验采集图像、缺少采集阶段反馈导致重复或信息不足的问题，本文提出面向3D高斯溅射的主动学习算法，通过一致区域划分与鲁棒位姿估计来选择并定位最具信息量的下一张图像。实验表明该策略能有效减少采集冗余、提升重建流程效率，为高斯溅射的高效数据采集与位姿估计提供了新方法。

### 3. 对应检索需求
photorealistic 3D reconstruction and pose estimation with Gaussian splatting SLAM。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=yye5kN9jH7](https://openreview.net/forum?id=yye5kN9jH7)
