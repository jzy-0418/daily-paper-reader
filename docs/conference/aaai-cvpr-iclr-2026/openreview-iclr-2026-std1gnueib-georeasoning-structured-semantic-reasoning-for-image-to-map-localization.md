---
title: "GeoReasoning: Structured Semantic Reasoning for Image-to-Map Localization"
title_zh: GeoReasoning：面向图像到地图定位的结构化语义推理
authors: "Yubo Zhao, Yu-Wing Tai, Chi-Keung Tang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=StD1GnueIb"
tags: ["query:multisensor"]
score: 4.0
evidence: 基于语义推理的零样本图像到地图自定位
tldr: 传统自定位方法依赖LiDAR、里程计或人工标记，在无这些传感器时难以工作。本文提出推理定位新范式与GeoReasoning零样本框架，利用多模态大模型从二维地图与第一人称图像中识别地标、通过可提示分割建立锚点并完成几何验证。实验表明该方法无需额外传感器即可实现图像到地图的定位，展示了语义推理在自定位中的潜力，为低成本、免标定的定位方案提供了新思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 传统定位依赖LiDAR、里程计或标记物，缺乏普适性，需探索基于语义推理的新型自定位范式。
method: 提出GeoReasoning零样本框架，用多模态大模型识别地图可见地标、分割锚定并进行几何验证。
result: 无需LiDAR或里程计即可完成图像到地图定位，验证了推理定位范式的可行性。
conclusion: 该工作拓展了自定位的范式，但侧重语义推理而非多传感器测量融合。
---

## Abstract
We introduce *reasoning localization*, a new paradigm for self-localization that leverages multimodal large language models (MLLMs) to interpret spatial context from 2D maps and first-person images. Unlike traditional approaches that depend on LiDAR, odometry, or engineered markers, reasoning localization emulates how humans orient by aligning visual cues with map structure. To address this new self-localization problem, we present **GeoReasoning**, a zero-shot framework that decomposes image-to-map grounding into *structured semantic reasoning* followed by *geometric verification*. Instead of directly predicting coordinates, GeoReasoning (i) identifies map-visible landmarks, (ii) grounds them as anchors via promptable segmentation, (iii) estimates coarse distances through language-based reasoning, and (iv) solves a robust triangulation program to recover the pose. This design separates high-level semantic reasoning from metric optimization, yielding interpretable rationales, verifiable intermediate outputs, and resilience against map symmetries. To support this task, we release the first benchmark for reasoning localization, spanning diverse indoor maps, image-map pairs, and candidate poses, along with diagnostic metrics such as rationale consistency, mean/median localization error, and success@$r$ for $r\in{0.1,0.5,1,3}$ m. Experiments with state-of-the-art MLLMs demonstrate that GeoReasoning significantly improves localization accuracy over direct prediction baselines, while exposing open challenges in symmetry disambiguation and monocular scale estimation. Our results highlight structured reasoning--geometry integration as a promising path toward scalable, human-like localization in GPS-denied settings.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于语义推理的零样本图像到地图自定位。

### 2. 核心内容
传统自定位方法依赖LiDAR、里程计或人工标记，在无这些传感器时难以工作。本文提出推理定位新范式与GeoReasoning零样本框架，利用多模态大模型从二维地图与第一人称图像中识别地标、通过可提示分割建立锚点并完成几何验证。实验表明该方法无需额外传感器即可实现图像到地图的定位，展示了语义推理在自定位中的潜力，为低成本、免标定的定位方案提供了新思路。

### 3. 对应检索需求
localization methods that fuse data from multiple complementary sensors。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=StD1GnueIb](https://openreview.net/forum?id=StD1GnueIb)
