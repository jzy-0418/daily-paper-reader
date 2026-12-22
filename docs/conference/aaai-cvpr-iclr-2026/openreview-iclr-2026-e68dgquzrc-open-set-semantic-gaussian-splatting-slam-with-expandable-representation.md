---
title: Open-Set Semantic Gaussian Splatting SLAM with Expandable Representation
title_zh: 具有可扩展表示的开放集语义高斯溅射SLAM
authors: "Yucheng Yan, Chen Liang, Wenguan Wang, Yi Yang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=E68dgQUzrC"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 具备可扩展开放集语义表示的高斯溅射SLAM系统
tldr: 针对现有语义3DGS SLAM语义集成不可扩展、内存开销大且跨视角不一致的问题，本文提出开放集语义高斯溅射SLAM系统，引入可扩展语义特征池将场景级语义与单个高斯解耦，每个高斯仅用轻量索引向量引用语义并支持动态更新。实验表明该方法在保持语义一致性的同时将内存开销降低数个量级，使智能手机等日常设备可动态采集开放语义场景。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有3DGS语义SLAM存在语义集成不可扩展、内存开销过高和跨视角不一致等问题，难以支持动态开放场景。
method: 提出开放集语义GS-SLAM系统，构建可扩展语义特征池，高斯通过轻量索引向量引用语义，并引入跨视角一致性机制。
result: 实验表明该方法将内存开销降低数个量级，同时支持语义的动态更新与跨视角一致性。
conclusion: 使日常设备能够动态构建带丰富可扩展语义的三维场景，推动沉浸式虚拟世界应用。
---

## Abstract
This work enables everyday devices, e.g., smartphones, to dynamically capture open-ended 3D scenes with rich, expandable semantics for immersive virtual worlds. While 3DGS and foundation models hold promise for semantic scene understanding, existing solutions suffer from unscalable semantic integration, prohibitive memory costs, and cross-view inconsistency. To respond, we propose Open-Set Semantic Gaussian Splatting SLAM, a GS-SLAM system augmented by an expandable semantic feature pool that decouples condensed scene-level semantics from individual 3D Gaussians. Each Gaussian references semantics via a lightweight indexing vector, reducing memory overhead by orders of magnitude while supporting dynamic updates. Besides, we introduce a consistency-aware optimization strategy alongside a Semantic Stability Guidance mechanism to enhance long-term, cross-view semantic consistency and resolve inconsistencies. Experiments demonstrate that our system achieves high-fidelity rendering with scalable, open-set semantics across both controlled and in-the-wild environments, supporting applications like 3D localization and scene editing. These results mark an initial yet solid step towards high-quality, expressive, and accessible 3D virtual world modeling. Our code will be publicly released.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
具备可扩展开放集语义表示的高斯溅射SLAM系统。

### 2. 核心内容
针对现有语义3DGS SLAM语义集成不可扩展、内存开销大且跨视角不一致的问题，本文提出开放集语义高斯溅射SLAM系统，引入可扩展语义特征池将场景级语义与单个高斯解耦，每个高斯仅用轻量索引向量引用语义并支持动态更新。实验表明该方法在保持语义一致性的同时将内存开销降低数个量级，使智能手机等日常设备可动态采集开放语义场景。

### 3. 对应检索需求
3D Gaussian Splatting papers for simultaneous localization and mapping。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=E68dgQUzrC](https://openreview.net/forum?id=E68dgQUzrC)
