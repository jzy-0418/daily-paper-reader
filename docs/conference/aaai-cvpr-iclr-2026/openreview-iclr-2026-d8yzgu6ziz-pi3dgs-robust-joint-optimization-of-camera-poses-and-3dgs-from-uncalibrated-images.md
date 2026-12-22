---
title: "Pi3DGS: Robust Joint Optimization of Camera Poses and 3DGS from Uncalibrated Images"
title_zh: Pi3DGS：无标定图像下相机位姿与3DGS的鲁棒联合优化
authors: "Yuhang Li, Bin-Bin Gao, Jun Liu, Zhenye Gan, Chengjie Wang, Lei Dai, Zhihua Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=d8yZgU6ZIz"
tags: ["query:dgs-slam"]
score: 8.0
evidence: 无标定图像下相机位姿与3DGS联合优化
tldr: 直接从无标定RGB图像重建时，3DGS的离散点式表示使场景几何与相机参数的联合优化存在固有歧义且易失败。本文提出无需SfM的Pi3DGS框架，借助预训练前馈三维模型进行场景初始化，并采用由粗到细的对齐流程鲁棒地联合优化相机位姿与高斯场景。方法在无标定图像上实现高质量光度重建与稳定位姿估计。该工作与高斯溅射SLAM中的位姿估计和建图联合优化目标高度一致。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 无标定图像下3DGS的离散表示使场景几何与相机位姿联合优化存在歧义，通常依赖SfM预处理。
method: 提出免SfM的Pi3DGS框架，利用预训练前馈模型初始化场景，并通过由粗到细对齐联合优化位姿与高斯。
result: 在无标定图像上实现稳定的相机位姿估计与高保真重建，减少了对SfM预处理的依赖。
conclusion: 该工作为高斯溅射下的位姿与场景联合优化提供了鲁棒方案，可直接支撑SLAM式建图与定位。
---

## Abstract
Recent advancements in neural rendering for 3D reconstruction have focused on constructing representations directly from uncalibrated RGB images, bypassing the need for Structure-from-Motion (SfM) preprocessing. A primary challenge in this domain is the joint optimization of scene geometry and camera parameters, a task fraught with inherent ambiguities. Although 3D Gaussian Splatting (3DGS) has achieved photorealistic reconstruction quality, its discrete, point-based representation complicates this joint optimization process. To address these challenges, we propose a robust, SfM-free framework that leverages pre-trained 3D feed-forward models within a coarse-to-fine alignment pipeline. Our method introduces Pi3 for scene initialization and proceeds with the joint training of geometry and camera poses. To enhance the stability of camera pose optimization, we employ 3D and 2D filters to regularize the gradients from signal alignment. Furthermore, we incorporate a geometric regularization based on image matching to provide global constraints for camera pose refinement, which significantly improves both reconstruction quality and pose estimation accuracy. Our method achieves competitive performance in novel view synthesis and camera pose estimation, demonstrating its robustness across diverse datasets.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
无标定图像下相机位姿与3DGS联合优化。

### 2. 核心内容
直接从无标定RGB图像重建时，3DGS的离散点式表示使场景几何与相机参数的联合优化存在固有歧义且易失败。本文提出无需SfM的Pi3DGS框架，借助预训练前馈三维模型进行场景初始化，并采用由粗到细的对齐流程鲁棒地联合优化相机位姿与高斯场景。方法在无标定图像上实现高质量光度重建与稳定位姿估计。该工作与高斯溅射SLAM中的位姿估计和建图联合优化目标高度一致。

### 3. 对应检索需求
photorealistic 3D reconstruction and pose estimation with Gaussian splatting SLAM。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=d8yZgU6ZIz](https://openreview.net/forum?id=d8yZgU6ZIz)
