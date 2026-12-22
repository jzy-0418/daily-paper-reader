---
title: Dual-Path Inertial Odometry with Temporal Attention
title_zh: 双路径惯性里程计与时序注意力
authors: "Chenyang Li, Xiaoqiang Teng, Yukun Xing, LI Haisheng, Wenhao Xu, Yuanyuan Xu, Shibiao Xu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=XRf2Uscsa4"
tags: ["query:multisensor"]
score: 4.0
evidence: 面向惯性里程计的IMU流处理与漂移抑制
tldr: "针对惯性里程计易受噪声和高频瞬态影响而产生漂移的问题，论文提出双路径惯性里程计框架：一条分支直接处理原始IMU测量以保留高频信息，另一条分支采用Savitzky-Golay滤波获得更平滑且符合牛顿运动约束的信号。两路输出由紧凑的时序注意力机制在线融合，根据运动动态调整权重。在RONIN数据集上，该方法相较此前最优将最终位置误差降低约10%，并在四种手机型号和三种采样率下保持优势，为惯性传感器融合定位提供了更稳健的前端处理思路。"
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 针对惯性里程计在噪声与高频瞬态下漂移明显的问题，旨在提升IMU定位的鲁棒性与精度。
method: 构建原始IMU分支与Savitzky-Golay平滑分支，并通过时序注意力机制在线融合两路输出。
result: "在RONIN数据集上最终位置误差降低约10%，且在多种手机与采样率下均保持增益。"
conclusion: 双路径与时序注意力可有效抑制惯性漂移，为多传感器定位提供更稳健的IMU处理模块。
---

## Abstract
We present a dual-path inertial odometry framework that processes the IMU stream through two parallel branches. One branch works directly on raw measurements to preserve high-frequency transients, while the other applies a Savitzky–Golay filter to enforce smoother, Newton-consistent motion and reduce drift. The outputs are fused online by a compact temporal-attention mechanism that adjusts their relative weights according to the motion dynamics. On the RONIN dataset, our method reduces final position error by about 10% compared with the previous state of the art, and this advantage persists across four smartphone models and three sampling rates. Integrating the dual-path block into other backbones yields similar gains — for example, roughly a 10% error reduction for a ResNet-based odometry network — and produces consistent improvements for both TCN and LSTM baselines, suggesting the approach generalizes across architectures.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向惯性里程计的IMU流处理与漂移抑制。

### 2. 核心内容
针对惯性里程计易受噪声和高频瞬态影响而产生漂移的问题，论文提出双路径惯性里程计框架：一条分支直接处理原始IMU测量以保留高频信息，另一条分支采用Savitzky-Golay滤波获得更平滑且符合牛顿运动约束的信号。两路输出由紧凑的时序注意力机制在线融合，根据运动动态调整权重。在RONIN数据集上，该方法相较此前最优将最终位置误差降低约10%，并在四种手机型号和三种采样率下保持优势，为惯性传感器融合定位提供了更稳健的前端处理思路。

### 3. 对应检索需求
IMU preintegration on manifold for inertial aided sensor fusion。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=XRf2Uscsa4](https://openreview.net/forum?id=XRf2Uscsa4)
