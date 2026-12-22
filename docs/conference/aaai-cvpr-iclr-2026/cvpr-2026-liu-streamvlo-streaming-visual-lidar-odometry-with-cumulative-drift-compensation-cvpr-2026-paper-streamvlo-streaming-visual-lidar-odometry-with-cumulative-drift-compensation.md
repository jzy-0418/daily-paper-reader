---
title: "StreamVLO: Streaming Visual-LiDAR Odometry with Cumulative Drift Compensation"
title_zh: StreamVLO：带累积漂移补偿的流式视觉-激光雷达里程计
authors: "Liu, Mengmeng, Liu, Jiuming, Yang, Michael Ying, Jiang, Chaokang, Li, Jiangtao, Zhang, Yunpeng, Wang, Hesheng, Nex, Francesco, Cheng, Hao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_StreamVLO_Streaming_Visual-LiDAR_Odometry_with_Cumulative_Drift_Compensation_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 8.0
evidence: 流式融合异构视觉与LiDAR线索并补偿累积漂移
tldr: 视觉-激光里程计在动态长时序场景中面临累积漂移与时间信息利用不足的问题。本文提出流式框架StreamVLO，基于Mamba构建统一时空关联模块，跨多帧片段融合异构视觉与LiDAR线索，并设计在线累积漂移补偿机制，以因果方式从历史帧迭代学习残差修正。实验表明该方法在4D动态环境中显著抑制累积漂移、提升定位精度，同时保持流式高效运行，为多传感器里程计提供了可扩展方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 745, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 745, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 745, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 719, \"height\": 563}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 705, \"height\": 562}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 709, \"height\": 559}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 717, \"height\": 553}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 2326, \"height\": 2001}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 7, \"index\": 12, \"width\": 2236, \"height\": 2001}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 1489, \"height\": 594}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 2381, \"height\": 721}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 2381, \"height\": 721}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 1280, \"height\": 1025}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 478, \"height\": 514}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-streamvlo-streaming-visual-lidar-odometry-with-cumulative-drift-compensation-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 472, \"height\": 510}]"
motivation: 动态长时序环境下视觉-激光里程计存在累积漂移，且以往成对帧方法对时间信息利用不足。
method: 基于Mamba的时空关联模块跨帧融合视觉与LiDAR线索，并用在线累积漂移补偿模块迭代学习残差修正。
result: 在4D动态环境中有效抑制累积漂移并提升定位精度，且保持流式在线效率。
conclusion: 该框架将异构传感器融合与在线漂移补偿结合，适用于连续鲁棒的定位任务。
---

## Abstract
We propose StreamVLO, a streaming visual-LiDAR odometry framework that performs unified spatio-temporal correlation with Mamba models and tackles the long-standing cumulative drift problem via an online Cumulative Drift Compensation scheme for localization in 4D dynamic environments. Specifically, StreamVLO introduces a unified spatio-temporal correlation module built on Mamba to fuse heterogeneous visual and LiDAR cues across multi-frame clips, overcoming the limited temporal exploration of prior pairwise methods. Furthermore, a Cumulative Drift Compensation module minimizes cumulative drift by iteratively learning residual corrections from multiple historical frames in a causal manner. To strengthen spatial feature representation on salient regions, we adopt a Keypoint-Aware Auxiliary Loss with a winner-takes-all strategy. StreamVLO achieves state-of-the-art performance on two commonly used autonomous driving datasets, reducing errors by 19% t_rel and 22% r_rel on KITTI, and by 18% ATE and 16% RPE on Argoverse, while remaining suitable for real-time deployment.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：视觉-激光雷达（Visual-LiDAR）里程计通过融合 2D 纹理与 3D 几何信息，可在自动驾驶、SLAM 等任务中提升定位鲁棒性。但现有方法多采用**成对帧输入**，只建模相邻帧关系，忽略多帧序列中的长时时间信息。
- **核心问题**：在动态、长时序场景中，里程计存在**累积漂移**；同时，视觉与 LiDAR 异构数据的时空关联利用不足，传统 SLAM 又常依赖建图、全局优化或回环检测。
- **整体含义**：论文提出 **StreamVLO**，一个流式、因果的视觉-LiDAR 里程计框架，在统一时空关联中融合多帧异构线索，并通过在线可微的累积漂移补偿抑制长程误差，目标是在不依赖显式建图和回环的情况下实现低漂移、实时定位。

## 2. 方法论：核心思想与关键技术细节

- **整体流程**：LiDAR 点云先投影为柱面伪图像，经点编码器得到多尺度点特征；图像经卷积特征金字塔得到多级视觉特征。随后通过统一时空关联模块融合，预测初始位姿，经迭代精化与累积漂移补偿得到最终位姿。
- **统一时空关联模块 MMG**：由 **MaxPooling、Mamba、gMLP** 构成，作为跨模态、跨时间的统一建模单元：
  - **Deformable Mamba（空间融合）**：以 LiDAR 特征为查询，将 LiDAR 点投影到图像平面，在参考点附近用自适应偏移进行双线性采样，得到视觉采样特征；与 LiDAR 特征拼接后经 gMLP、Mamba、MaxPooling 融合。随后通过 cost volume 生成跨帧运动特征 \(E_{ego}\)。
  - **Temporal Mamba（时间建模）**：维护两个记忆库：
    - **Memory Feature Bank**：存储历史 ego-motion 特征，长度 \(T_h\)，追加当前帧后经 MMG 得到更新特征 \(\hat{E}_{ego}\)；
    - **Memory Pose Bank**：存储历史四元数与平移，经 MMG 编码为 \(Q_{enc}\)、\(P_{enc}\)。
  - 记忆库初始化为零，并随每帧在线更新。
- **位姿预测与精化**：初始四元数由 \(\hat{E}_{ego}\oplus Q_{enc}\) 经 MLP 并归一化得到，初始平移由 \(\hat{E}_{ego}\oplus P_{enc}\) 经 MLP 得到；再经多层迭代精化得到 \(q^{(2)}, p^{(2)}\)。
- **累积漂移补偿 CDC**：
  - 对最近 \(T_g\) 帧的位姿进行累积复合，得到累积位姿 \((q^{cumul}_t, p^{cumul}_t)\)；
  - 将 \(T_t-T_g\) 时刻的源 LiDAR 点云用累积位姿变换到当前帧；
  - 通过 Pyramid、Warping、Cost Volume 结构计算与目标点云间的残差位姿 \((\Delta q^{(2)}, \Delta p^{(2)})\)；
  - 用残差更新当前位姿：\(q^{(3)}=\Delta q^{(2)}*q^{(2)}\)，平移按四元数旋转加残差平移更新。
  - 该过程可微，训练时在历史帧超过 \(T_g\) 后计算补偿损失；推理时每 \(T_g\) 帧执行一次以保持效率。
- **关键点感知辅助损失**：利用 cost volume 中每个查询预测位姿，采用 winner-takes-all 策略，仅优化与真值位姿误差最小的 top-\(k\) 查询，使模型关注静态高显著性区域。
- **损失函数**：回归损失覆盖初始、精化、补偿三个阶段，含可学习标量 \(k_t,k_q\)；总损失为各阶段加权回归损失与辅助损失之和，并在子片段 \(T_s\) 内做 Collective Average Loss 平均。
- **主要超参数**：\(T_h=30\)、\(T_g=20\)、top-\(k=100\)、子片段 \(T_s=3\) 帧、训练片段 \(T_C=60\) 帧；Adam，初始学习率 0.001，batch size 8。

## 3. 实验设计

- **数据集与 Benchmark**：
  - **KITTI Odometry**：使用左单目相机与 LiDAR，按常见协议 00–06 训练、07–10 测试；报告 \(t_{rel}\)、\(r_{rel}\)，并与 SLAM 方法比较 ATE。
  - **Argoverse**：按官方 65/24/24 划分训练、验证、测试；报告 ATE 与 RPE。
- **对比方法**：
  - 深度学习视觉里程计：SfMLearner、DFVO、Cho et al. 等；
  - LiDAR 里程计：LO-Net、PWCLO、DELO、TransLO、EfficientLO、DSLO、LAGLO 等；
  - 多模态里程计：An et al.、H-VLO、DVLO、DVLO4D；
  - 传统视觉 SLAM：ORB-SLAM2/3、LDSO、DROID-SLAM、DPV-SLAM、MambaVO++；
  - 传统视觉-LiDAR SLAM：DVL-SLAM、TVL-SLAM、HVL-SLAM、SDV-LOAM；
  - Argoverse 上对比 LeGO-LOAM、SUMA、PyLiDAR、DSLO、DVLO、DVLO4D。
- **其他实验**：
  - 跨数据集泛化：KITTI 训练、Argoverse 测试；
  - 高动态、高旋转场景；
  - 推理延迟对比；
  - 组件消融、融合策略消融、记忆长度/补偿间隔/top-\(k\) 等补充消融；
  - 轨迹可视化、LOAM 对比、top-\(k\) 查询可视化、补偿前后漂移对比。

## 4. 资源与算力

- 文中**未明确说明训练使用的 GPU 型号、数量、训练时长或总训练轮数**。
- 仅说明推理延迟在**单张 NVIDIA 4090 GPU** 上测量，KITTI 07–10 平均推理时间约 **74 ms**。
- 训练超参数有 batch size 8、初始学习率 0.001、每 13 个 epoch 指数衰减至 0.00001，但未给出完整训练 epoch 数和硬件规模。

## 5. 实验数量与充分性

- 论文包含约 **9 张主要定量表格**，覆盖 KITTI 深度里程计对比、传统视觉 SLAM、视觉-LiDAR SLAM、Argoverse、延迟、组件消融、融合策略消融、跨数据集泛化、高动态/高旋转场景；另有 Fig.5–8 的定性可视化与补充材料消融。
- **充分性**：
  - 覆盖多个数据集、多种基线类型和多个关键模块消融，整体较充分；
  - 对长时漂移、复杂运动、跨数据集泛化和实时性均有针对性验证。
- **公平性注意点**：
  - 部分基线标注 * 表示在 00–08 上训练，训练数据多于 StreamVLO 的 00–06，比较并非完全同数据规模；
  - 传统 SLAM 对比中，SLAM 方法通常使用建图、全局优化或回环检测，而 StreamVLO 是流式前端，设置不完全等价；
  - 未报告多次运行的均值/方差或置信区间；
  - 消融主要在 KITTI 07–10 上进行，跨数据集消融和更广泛场景覆盖有限；
  - 跨数据集只验证 KITTI→Argoverse，未报告反向迁移。

## 6. 主要结论与发现

- StreamVLO 在 KITTI 07–10 上取得平均 \(t_{rel}=0.59\%\)、\(r_{rel}=0.29^\circ/100m\)，在多数序列上优于深度 VO、LO 和多模态里程计方法；论文声称相对最强多模态基线降低约 **19% 平移误差、22% 旋转误差**。
- 在 Argoverse 上取得 ATE **0.073 m**、RPE **0.021 m**，相对 DVLO4D 等基线降低约 **18% ATE、16% RPE**。
- 在跨数据集 KITTI→Argoverse 设置下，StreamVLO 性能退化幅度明显小于 DVLO，显示更好的泛化性。
- 高动态和高旋转场景中，相对 DVLO 的优势更明显，说明长时时间建模和漂移补偿有助于稳定快速运动下的位姿估计。
- 消融表明统一 MMG、CDC 和 Keypoint-Aware Auxiliary Loss 均有贡献；Deformable Mamba 融合策略在精度和延迟间取得较好平衡。
- 推理延迟约 74 ms，低于 100 ms 的 10 Hz LiDAR 实时阈值，具备实时部署潜力。

## 7. 优点

- **流式多帧建模**：不局限于相邻帧对，利用记忆库显式保存历史特征与位姿，符合在线因果推理需求。
- **统一异构融合**：MMG 将视觉与 LiDAR 特征在统一模块中融合，Deformable Mamba 通过投影采样降低跨模态结构差异影响。
- **可微在线漂移补偿**：CDC 通过回溯历史帧并 warp 点云学习残差修正，无需建图或回环即可抑制累积漂移，且可端到端训练。
- **辅助损失设计有针对性**：winner-takes-all top-\(k\) 机制聚焦静态高显著性区域，有助于抑制动态物体带来的运动不一致。
- **效率与精度兼顾**：在保持 74 ms 推理延迟的同时取得较强精度，优于多种多模态和 SLAM 基线。
- **实验较全面**：包含多类基线、跨数据集、复杂运动、延迟和多项消融，结论支撑较充分。

## 8. 不足与局限

- **训练算力信息缺失**：未报告训练 GPU 数量、型号、时长和完整 epoch 数，复现成本与训练开销不透明。
- **长时记忆仍受超参数限制**：记忆长度 \(T_h\) 和补偿间隔 \(T_g\) 固定，虽为流式设计，但“任意长度”长期一致性仍依赖有限历史窗口。
- **无显式建图/回环**：CDC 可缓解相对累积漂移，但不能提供全局地图一致性或回环校正；在部分 KITTI 序列上 ATE 仍不及带回环/全局优化的 SLAM 方法。
- **对比公平性有限**：部分基线使用更多训练数据；传统 SLAM 与流式里程计设置不同；未提供重复实验统计显著性。
- **场景覆盖有限**：主要在 KITTI 和 Argoverse 的自动驾驶数据上验证，缺少夜间、雨雪、传感器失效、严重遮挡、非结构化环境等压力测试。
- **动态物体处理仍偏间接**：辅助损失通过 top-\(k\) 静态区域选择降低动态影响，但未显式建模动态物体；在静态特征稀少场景中可能受限。
- **系统级评估不足**：仅报告推理延迟，未给出显存占用、预处理耗时、完整 SLAM 集成性能及不同硬件平台表现。
- **泛化验证不完整**：仅报告 KITTI→Argoverse 单向跨数据集实验，缺少反向迁移和更多数据集验证。

（完）
