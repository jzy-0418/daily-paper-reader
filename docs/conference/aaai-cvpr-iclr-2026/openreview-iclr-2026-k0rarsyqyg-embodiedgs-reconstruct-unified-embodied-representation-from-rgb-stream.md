---
title: "EmbodiedGS: Reconstruct Unified Embodied Representation from RGB Stream"
title_zh: EmbodiedGS：从RGB视频流重建统一具身表示
authors: "Huangxing Chen, Xiuwei Xu, Haowen Sun, Wenxuan Guo, Jiwen Lu, Jie Zhou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=K0RarSYqYg"
tags: ["query:dgs-slam"]
score: 9.0
evidence: 从RGB流增量稠密SLAM，构建对象中心三维高斯表示，无需真值位姿
tldr: 现有稠密SLAM依赖精确相机位姿与RGB-D输入，且缺乏实例级场景理解，重建质量易受系统误差影响。本文提出EmbodiedGS，仅从无位姿RGB视频流联合执行增量三维重建与感知，构建兼具几何精度与实例信息的对象中心三维高斯表示，并借助MASt3R-SLAM类前端恢复位姿。实验表明该方法在无位姿RGB输入下获得准确重建与实例理解，拓展了高斯SLAM在具身场景中的应用。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 稠密SLAM依赖精确位姿与RGB-D输入，且缺乏实例级理解，重建质量易受误差影响。
method: 提出EmbodiedGS流程，从无位姿RGB视频流联合执行增量重建与感知，构建对象中心三维高斯表示。
result: 在仅有无位姿RGB输入条件下实现几何准确且含实例级信息的高斯重建。
conclusion: 该方法将高斯SLAM扩展到无位姿RGB流与对象级理解，服务具身智能场景。
---

## Abstract
This paper addresses the challenge of incrementally reconstructing object-centric 3D representations from only a pose-free RGB video stream. Existing dense SLAM methods face a dual challenge: they are constrained by a reliance on precise camera poses and RGB-D input for initialization, and they lack precise instance-level scene understanding. Moreover, the quality of their reconstruction and perception is fragile to systematic errors.
To this end, we propose EmbodiedGS, a pipeline that jointly performs incremental 3D reconstruction and perception from RGB stream to constructs an Object-Centric 3D Gaussians (OCGS) representation that is both geometrically accurate and rich with instance-level information.
Specifically, our approach leverages MASt3R-SLAM for Gaussian geometric initialization and  introduces a Global-Associated Instance Memory (GAIM) to consistently track objects across views using multi-modal cues. We then construct the initial OCGS by lifting instance information to 3D Gaussians via optimizable binary embeddings. Finally, this representation is refined through a joint optimization process that leverages the synergy between reconstruction and perception to mutually correct inaccuracies, yielding a robust, high-fidelity OCGS.
Extensive experiments are conducted on TUM-RGBD and ScanNet datasets and a real-world robotic platform, where EmbodiedGS demonstrates competitive performance even compared with RGB-D SLAM methods and offline 3D instance segmentation methods.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
从RGB流增量稠密SLAM，构建对象中心三维高斯表示，无需真值位姿。

### 2. 核心内容
现有稠密SLAM依赖精确相机位姿与RGB-D输入，且缺乏实例级场景理解，重建质量易受系统误差影响。本文提出EmbodiedGS，仅从无位姿RGB视频流联合执行增量三维重建与感知，构建兼具几何精度与实例信息的对象中心三维高斯表示，并借助MASt3R-SLAM类前端恢复位姿。实验表明该方法在无位姿RGB输入下获得准确重建与实例理解，拓展了高斯SLAM在具身场景中的应用。

### 3. 对应检索需求
novel Gaussian splatting SLAM methods for camera tracking and photorealistic mapping。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=K0RarSYqYg](https://openreview.net/forum?id=K0RarSYqYg)
