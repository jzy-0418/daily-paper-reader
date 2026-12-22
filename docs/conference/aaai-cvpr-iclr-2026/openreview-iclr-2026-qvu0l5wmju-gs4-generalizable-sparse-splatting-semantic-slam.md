---
title: "GS4: Generalizable Sparse Splatting Semantic SLAM"
title_zh: GS4：可泛化的稀疏溅射语义SLAM
authors: "Mingqi Jiang, Chanho Kim, Chen Ziwen, Li Fuxin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=QVU0l5wMJu"
tags: ["query:dgs-slam"]
score: 10.0
evidence: 可泛化的高斯溅射语义SLAM，支持增量稠密建图与相机跟踪
tldr: 现有高斯溅射SLAM需逐场景优化，速度慢且高斯基元数量庞大，同时缺乏语义信息。本文提出GS4，首个可泛化的高斯溅射语义SLAM系统，从RGB-D视频流用前馈网络增量构建与更新三维高斯，实现彩色、深度、语义建图与相机跟踪。实验显示其速度快十倍、高斯数量少十倍，并在建图与跟踪指标上达到先进水平，推动了实时稠密高斯SLAM的实用化。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有高斯溅射SLAM需逐场景优化，速度慢、高斯数量大且缺乏语义整合。
method: 提出可泛化高斯溅射语义SLAM，用前馈网络从RGB-D视频流增量构建并更新三维高斯。
result: 相比先前方法速度提升十倍、高斯数量减少十倍，在颜色、深度、语义建图与相机跟踪上均达先进水平。
conclusion: GS4使实时、紧凑且可泛化的稠密高斯SLAM成为可能，是高斯溅射SLAM主题的核心工作。
---

## Abstract
Traditional SLAM algorithms excel at camera tracking, but typically produce incomplete and low-resolution maps that are not tightly integrated with semantics prediction. Recent work integrates Gaussian Splatting (GS) into SLAM to enable dense, photorealistic 3D mapping, yet existing GS-based SLAM methods require per-scene optimization that is slow and consumes an excessive number of Gaussians. We present GS4, the first \textit{generalizable} GS-based semantic SLAM system. Compared with prior approaches, GS4 runs 10× faster, uses 10× fewer Gaussians, and achieves state-of-the-art performance across color, depth, semantic mapping and camera tracking. From an RGB-D video stream, GS4 incrementally builds and updates a set of 3D Gaussians using a feed-forward network. First, the Gaussian Prediction Model estimates a sparse set of Gaussian parameters from input frame, which integrates both color and semantic prediction with the same backbone. Then, the Gaussian Refinement Network merges new Gaussians with the existing set while avoiding redundancy. Finally, we propose to optimize GS for only 1-5 iterations that corrects drift and floaters when significant pose changes are detected. Experiments on the real-world ScanNet benchmark demonstrate state-of-the-art semantic SLAM performance, with strong generalization capability shown through zero-shot transfer to the NYUv2 and TUM RGB-D datasets.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
可泛化的高斯溅射语义SLAM，支持增量稠密建图与相机跟踪。

### 2. 核心内容
现有高斯溅射SLAM需逐场景优化，速度慢且高斯基元数量庞大，同时缺乏语义信息。本文提出GS4，首个可泛化的高斯溅射语义SLAM系统，从RGB-D视频流用前馈网络增量构建与更新三维高斯，实现彩色、深度、语义建图与相机跟踪。实验显示其速度快十倍、高斯数量少十倍，并在建图与跟踪指标上达到先进水平，推动了实时稠密高斯SLAM的实用化。

### 3. 对应检索需求
real time dense SLAM using Gaussian splatting scene representations。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=QVU0l5wMJu](https://openreview.net/forum?id=QVU0l5wMJu)
