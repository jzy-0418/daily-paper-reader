---
title: Causal Representation Learning on Degraded Multi‑Sensor Streams
title_zh: 退化多传感器流上的因果表示学习
authors: "Yihao Wang, Zhongdi Wu, Ying Zhang, Eric C. Larson"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=5txkAwKd12"
tags: ["query:multisensor"]
score: 5.0
evidence: 缺失与退化测量下的多传感器流融合
tldr: 多传感器实时融合系统常面临观测丢失与隐性退化，传感器数量增加使序列模型变得脆弱。本文提出两个可插拔模块：子通道分层输入嵌入把通道级表示拆分为细粒度子通道，使退化值只扰动局部表示；重复跨模态融合Transformer在模态间反复交换信息。实验表明二者可挂载于LSTM或因果Transformer等骨干，在退化多传感器流上显著提升因果估计的鲁棒性，为稳健多源融合提供了通用工具。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多传感器流存在缺失与退化测量，传感器增多使序列模型融合变得脆弱。
method: 提出子通道分层输入嵌入与重复跨模态融合Transformer两个可插拔模块，增强通道级与跨模态鲁棒性。
result: 实验显示模块可接入任意单向骨干，在退化多传感器流上提升因果估计稳健性。
conclusion: 为缺失与退化条件下的多传感器融合提供了通用、可插拔的鲁棒表示方法。
---

## Abstract
Many systems require real-time fusion of multi-sensor streams to produce causal estimates that drive online decisions. These systems must distill information across sensors while contending with missing and degraded measurements. As the number of sensors grows, both observable dropouts and latent degradation become more likely, making multi-sensor, multi-task processing brittle for conventional sequential models.  We propose two plug-in modules that attach to any unidirectional backbone (e.g., LSTM or causal Transformer): (i) Subchannel Hierarchical Input Embedding (SHIE) forms channel-level embeddings from fine-grained subchannels so that degraded values perturb only a local slice of the representation; (ii) Repetitive Cross-Modal Fusion Transformer (RCFT) performs iterative sensor-wise (cross-modal) attention at each time step, fusing concurrent measurements across sensors. Both modules support many-to-many estimation and are domain-agnostic with respect to loss functions and input/output shapes. We augment vanilla LSTM and Transformer backbones with SHIE and RCFT and evaluate on four multi-sensor datasets: electric grid state estimation, physical activity monitoring, room occupancy prediction, and cognitive load estimation. Across datasets, the augmented models outperform their baselines and remain accurate as missing-data rates rise far beyond those seen in training. Ablations isolate the contribution of each module, and the combined approach improves robustness without relying on separate imputation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
缺失与退化测量下的多传感器流融合。

### 2. 核心内容
多传感器实时融合系统常面临观测丢失与隐性退化，传感器数量增加使序列模型变得脆弱。本文提出两个可插拔模块：子通道分层输入嵌入把通道级表示拆分为细粒度子通道，使退化值只扰动局部表示；重复跨模态融合Transformer在模态间反复交换信息。实验表明二者可挂载于LSTM或因果Transformer等骨干，在退化多传感器流上显著提升因果估计的鲁棒性，为稳健多源融合提供了通用工具。

### 3. 对应检索需求
fusion of heterogeneous sensor measurements for robust localization and mapping。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=5txkAwKd12](https://openreview.net/forum?id=5txkAwKd12)
