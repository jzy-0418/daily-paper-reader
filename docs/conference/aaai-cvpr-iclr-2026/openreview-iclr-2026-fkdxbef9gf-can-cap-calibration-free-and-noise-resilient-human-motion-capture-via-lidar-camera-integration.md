---
title: "Can-Cap: Calibration-Free and Noise-Resilient Human Motion Capture via LiDAR-Camera Integration"
title_zh: Can-Cap：基于LiDAR-相机集成的免标定抗噪人体动作捕捉
authors: "Aoru Xue, Yujing Sun, Yiming Ren, Kwok-Yan Lam, Mao Ye, Yuexin Ma"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=FkdxBEF9gf"
tags: ["query:multisensor"]
score: 5.0
evidence: 免预标定的LiDAR-相机跨传感器对齐
tldr: 多模态LiDAR与相机可提供更丰富信息，但现有方法依赖预先标定实现跨传感器对齐，误差会传播，且要求固定摆放与高度重叠视场，在视角变化或噪声较大时性能显著下降。本文提出免标定且抗噪的Can-Cap框架，在无需预标定条件下融合LiDAR与相机数据完成三维人体动作捕捉，并可适应动态变化视角与部分传感器失效。实验表明该方法在噪声与视角变化下保持稳定精度。该工作为跨传感器外参对齐与鲁棒融合提供可借鉴思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有LiDAR-相机动作捕捉依赖预标定对齐，误差易传播，且要求固定传感器布局与重叠视场，鲁棒性不足。
method: 提出免标定、抗噪的Can-Cap框架，在无预标定条件下融合LiDAR与相机数据完成三维人体动作捕捉。
result: 在视角动态变化、噪声较大或部分传感器失效时仍保持稳定的人体动作捕捉精度。
conclusion: 该工作说明免标定的跨传感器对齐思路可提升多模态融合的灵活性与鲁棒性，对传感器外参估计有借鉴意义。
---

## Abstract
We propose $\textbf{Can-Cap}$, a $\underline{\textbf{Ca}}$libration-Free and $\underline{\textbf{N}}$oise-Resilient 3D human motion $\textbf{Cap}$ture framework that integrates multi-modal data from LiDAR and camera. While multi-modal sensors provide richer information than single-modal sensors, most existing approaches rely on pre-calibration for cross-sensor alignment, which propagates errors, especially when sensors have varying or dynamically changing perspectives. This reliance also requires fixed sensor placement with highly overlapping views, limiting flexibility and diminishing the benefits of diverse viewpoints for handling occlusions. Furthermore, prior methods often degrade under substantial noise or partial sensor failures, conditions common in real-world scenarios. To address these challenges, $\textbf{Can-Cap}$ introduces a Unified Across-Sensor Motion Estimator that reconstructs local pose and shape in a human-centric space without calibrations between sensors, supporting flexible number of sensors, and a Noise-Resistant Trajectory Tracker that maintains robustness under severe point cloud noise through iterative refinement. These calibration-free and noise-resilient features makes CAN-Cap more practical in real-world deployment. Notable, operating in real time at 25 FPS, $\textbf{Can-Cap}$ achieves state-of-the-art results on Human-M3 and FreeMotion, as well as strong cross-domain performance on LiDARHuman and RELI11D. This combination of flexibility and robustness opens new opportunities for motion capture in real-world scenarios, e.g. sports analytics, field robotics, and large-scale immersive environments.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
免预标定的LiDAR-相机跨传感器对齐。

### 2. 核心内容
多模态LiDAR与相机可提供更丰富信息，但现有方法依赖预先标定实现跨传感器对齐，误差会传播，且要求固定摆放与高度重叠视场，在视角变化或噪声较大时性能显著下降。本文提出免标定且抗噪的Can-Cap框架，在无需预标定条件下融合LiDAR与相机数据完成三维人体动作捕捉，并可适应动态变化视角与部分传感器失效。实验表明该方法在噪声与视角变化下保持稳定精度。该工作为跨传感器外参对齐与鲁棒融合提供可借鉴思路。

### 3. 对应检索需求
How are extrinsic and temporal calibration parameters estimated among camera, LiDAR, inertial and satellite navigation sensors?

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=FkdxBEF9gf](https://openreview.net/forum?id=FkdxBEF9gf)
