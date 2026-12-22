---
title: "GaussianFusion: Unified 3D Gaussian Representation for Multi-Modal Fusion Perception"
title_zh: GaussianFusion：面向多模态融合感知的统一3D高斯表示
authors: "Xiao Zhao, Chang Liu, Mingxu Zhu, Zheyuan Zhang, Linna Song, Qingliang Luo, Chufan Guo, Kuifeng Su"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=7jXxQ9bGoU"
tags: ["query:multisensor"]
score: 4.0
evidence: 3D高斯空间中的多模态融合感知，非定位任务
tldr: 针对鸟瞰图离散网格表示在多模态融合感知中导致细节丢失、限制跨模态特征对齐与交互的问题，本文提出GaussianFusion框架，利用共享且连续的3D高斯空间统一多模态特征，并设计前向投影模块实现跨模态信息融合。实验表明该表示能更好保留边缘和细纹理细节，提升多任务多模态感知中的特征对齐与交互效果。其贡献在于突破传统BEV范式，为多传感器融合感知提供统一3D表示，但未直接面向定位与建图。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: BEV离散网格表示在多模态融合感知中造成细节损失并限制跨模态特征对齐。
method: 提出GaussianFusion框架，用共享连续的3D高斯空间统一多模态特征，并设计前向投影模块实现跨模态信息交互。
result: 在多任务多模态融合感知中更好保留边缘和细纹理细节，提升特征对齐与交互效果。
conclusion: 为多传感器融合感知提供统一3D高斯表示，但面向感知任务而非定位建图。
---

## Abstract
The bird’s-eye view (BEV) representation enables multi-sensor features to be fused within a unified space, serving as the primary approach for achieving comprehensive multi-task perception. However, the discrete grid representation of BEV leads to significant detail loss and limits feature alignment and cross-modal information interaction in multimodal fusion perception. In this work, we break from the conventional BEV paradigm and propose a new universal framework for multi-task multi-modal fusion based on 3D Gaussian representation. This approach naturally unifies multi-modal features within a shared and continuous 3D Gaussian space, effectively preserving edge and fine texture details. To achieve this, we design a novel forward-projection-based multi-modal Gaussian initialization module and a shared cross-modal Gaussian encoder that iteratively updates Gaussian properties based on an attention mechanism. GaussianFusion is inherently a task-agnostic model, with its unified Gaussian representation naturally supporting various 3D perception tasks. Extensive experiments demonstrate the generality and robustness of GaussianFusion. On the nuScenes dataset, it outperforms the 3D object detection baseline BEVFusion by 2.6 NDS. Its variant surpasses GaussFormer on 3D semantic occupancy with 1.55 mIoU improvement while using only 30% of the Gaussians and achieving a 450% speedup.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
3D高斯空间中的多模态融合感知，非定位任务。

### 2. 核心内容
针对鸟瞰图离散网格表示在多模态融合感知中导致细节丢失、限制跨模态特征对齐与交互的问题，本文提出GaussianFusion框架，利用共享且连续的3D高斯空间统一多模态特征，并设计前向投影模块实现跨模态信息融合。实验表明该表示能更好保留边缘和细纹理细节，提升多任务多模态感知中的特征对齐与交互效果。其贡献在于突破传统BEV范式，为多传感器融合感知提供统一3D表示，但未直接面向定位与建图。

### 3. 对应检索需求
fusion of heterogeneous sensor measurements for robust localization and mapping。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=7jXxQ9bGoU](https://openreview.net/forum?id=7jXxQ9bGoU)
