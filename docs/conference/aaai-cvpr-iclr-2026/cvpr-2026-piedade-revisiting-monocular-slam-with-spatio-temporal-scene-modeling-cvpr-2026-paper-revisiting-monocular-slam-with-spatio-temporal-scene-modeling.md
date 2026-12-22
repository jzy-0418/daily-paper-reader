---
title: Revisiting Monocular SLAM with Spatio-Temporal Scene Modeling
title_zh: 以时空场景建模重新审视单目SLAM
authors: "Piedade, Valter, Manam, Lalit, Yamazaki, Masashi, Miraldo, Pedro"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Piedade_Revisiting_Monocular_SLAM_with_Spatio-Temporal_Scene_Modeling_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 6.0
evidence: 实时单目视觉SLAM流水线，模块化设计用于定位与建图
tldr: 视觉SLAM在AR/VR与机器人实时定位中至关重要，但单目、尤其是未标定场景下的实时SLAM仍存在效率低、缺乏模块化的问题。本文提出SLAM-MER，用C++从零实现的视觉SLAM流水线，显式利用SLAM问题的时空结构，引入基于近期关键帧缓冲的时序表征，并采用便于集成现成组件的模块化设计。实验表明该流程在提升定位精度的同时保持实时性与可扩展性，为稠密与稀疏SLAM系统设计提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-piedade-revisiting-monocular-slam-with-spatio-temporal-scene-modeling-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3661, \"height\": 2200}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-piedade-revisiting-monocular-slam-with-spatio-temporal-scene-modeling-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 5, \"index\": 2, \"width\": 2163, \"height\": 2155}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-piedade-revisiting-monocular-slam-with-spatio-temporal-scene-modeling-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 4236, \"height\": 3172}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-piedade-revisiting-monocular-slam-with-spatio-temporal-scene-modeling-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 1856, \"height\": 1576}]"
motivation: 实时单目SLAM在未标定场景下效率低且缺乏模块化，现有方法难以兼顾精度与实时性。
method: 用C++从零实现SLAM-MER流水线，基于关键帧缓冲构建时序表征并采用模块化组件设计。
result: 显式利用时空结构提升了定位性能，并保持实时运行与易扩展的模块化特性。
conclusion: 为实时单目视觉SLAM提供了一种高效、可组合的新流水线范式。
---

## Abstract
Visual SLAM is one of the most fundamental problems in computer vision, with direct applications to real-time localization tasks such as AR/VR, robotics, and 3D scene reconstruction. Although significant progress has been made in both sparse and dense approaches, real-time monocular SLAM remains challenging--particularly in the uncalibrated setting, where existing methods are often inefficient and lack modularity. In this paper, we present a new visual SLAM pipeline, called SLAM-MER, which is implemented from scratch in C++ explicitly leveraging the spatio-temporal structure of the SLAM problem for improved localization, and has modular design to easily integrate off-the-shelf components. We introduce a temporal representation based on a buffer of recent keyframes that preserves short-term scene continuity. We complement this by incorporating a spatial representation based on a 3D cell-based scene model, enabling efficient retrieval of relevant 3D points from previously reconstructed regions. Leveraging recent feed-forward geometry estimators, our hybrid design combines sparse keypoint-based localization with a semi-dense anchor-point-driven spatial representation. This integration allows us to achieve real-time performance (exceeding 80 FPS) and a substantial efficiency improvement compared to existing uncalibrated monocular SLAM pipelines, while maintaining or improving localization accuracy.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义（研究动机与背景）

- **研究背景**：视觉 SLAM 是 AR/VR、机器人和三维场景重建中的基础问题，需要同时估计相机轨迹并构建环境地图。稀疏方法和稠密方法均有进展，但**实时单目 SLAM**仍困难，尤其在**未标定（uncalibrated）**场景下，现有方法往往效率低、模块化不足。
- **核心问题**：如何在未知相机内参的单目条件下，实现**实时、准确、可模块化扩展**的 SLAM；同时避免稠密方法的高计算开销，以及传统稀疏方法对关键点跟踪和地图规模的限制。
- **整体含义**：论文提出 **SLAM-MER**，从零用 C++ 实现，显式利用 SLAM 问题的**时空结构**：用近期关键帧缓冲保持短期时序连续性，用 3D 单元格空间模型检索历史重建区域中的 3D 点；并结合前馈几何估计器，实现**稀疏关键点定位 + 半稠密锚点式地图表示**的混合设计。目标是兼顾实时性（>80 FPS）、未标定支持和定位精度，并提供可替换组件的模块化框架。

### 2. 论文提出的方法论

- **核心思想**：不依赖每帧深度推断，也不采用昂贵的 3D–3D 匹配定位；而是通过**时空查询 3D 地图点**建立 3D–2D 对应，用轻量关键点跟踪完成实时定位，仅在创建关键帧时运行前馈深度/几何模型来扩充地图。
- **地图与图结构**：
  - 地图表示为 \(M=(K,P_w,C)\)：关键帧集合 \(K\)、3D 地图点集合 \(P_w\)、3D 单元格集合 \(C\)。
  - 每个关键帧包含 \(Sim(3)\) 位姿、2D 关键点及对应局部 3D 点；每个 3D 地图点包含世界坐标和描述子；3D 单元格对 3D 点做空间划分。
  - 共视图 \(G=(\{K\cup P_w\},\{E_{KK}\cup E_{KP}\})\)：关键帧-关键帧边表示相对位姿；关键帧-地图点边包含 3D–2D 投影约束和 3D–3D 欧氏距离约束。
- **定位流程**：
  - 使用 **ALIKED** 提取当前帧 2D 关键点。
  - **时序查询 \(Q_T\)**：维护最近 \(N\) 个已定位帧的缓冲 \(B\)，对缓冲中每帧找到与其共享 3D 点最多的关键帧，收集这些关键帧的 3D 地图点。
  - **空间查询 \(Q_S\)**：基于上一帧位姿 \(T_k\)，按距离排序 3D 单元格，并将占用单元格栅格化到图像以判断可见性，仅取最近可见单元格中的 3D 点。
  - 最终查询集合为 \(Q_{3D}=Q_T\cup Q_S\)，用 **FAISS** 做描述子最近邻搜索，建立 3D–2D 对应。
  - 位姿估计使用 **P4Pf + RANSAC**，并做内点精化；P4Pf 同时估计焦距。处理一定帧数后，取历史焦距中位数，后续改用更快的 **P3P**。假设焦距两轴相同、主点在图像中心。
- **关键帧创建**：
  - 三个判据：①位姿估计内点数量少；②带 3D–2D 对应的 2D 关键点在全图分布不足（用凸包面积比衡量）；③当前帧与上一已定位帧在各关键帧上跟踪 3D 点数量的直方图发生显著变化，用 KL 散度 \(D_{KL}(H_k\|H_{k-1})\) 判断。
  - 创建关键帧时，用 **MASt3R**（导出 ONNX，C++ ONNXRuntime 推理）预测局部点云和置信度，并通过匹配的 3D–2D 对应估计尺度因子，将局部 3D 点对齐到世界地图。
  - 仅关键帧运行深度推断，而非每帧运行，这是效率提升的关键。
- **后端调整与闭环**：
  - 定位模块与调整模块并行运行；调整模块持续监控共视图变化，用 **ISAM2/GTSAM** 做增量优化，不区分局部/全局调整。
  - 闭环检测使用 **MegaLoc** 图像级描述子检索候选关键帧，再通过 3D–2D 对应和绝对位姿估计做几何验证；验证后添加 \(E_{KP}\)、\(E_{KK}\) 边并融合 3D 地图点。闭环本身不立即优化，由后续 ISAM2 更新体现约束。
  - 当缓冲中无参考关键帧时触发重定位：图像检索候选关键帧并用位姿估计验证。
- **半稠密重建**：以稀疏 3D 地图点为锚点，从关键帧深度推断的稠密点云中采样邻近点并丢弃过远点；稠密点存储在关键帧局部坐标中，随地图点和关键帧优化而更新。

### 3. 实验设计

- **数据集/场景**：
  - **TUM RGB-D**：包含 360、desk、desk2、floor、plant、room、rpy、teddy、xyz 等序列。
  - **7-Scenes**：包含 chess、fire、heads、office、kitchen、stairs；pumpkin 因真值不一致被省略。
- **评价指标**：
  - 定位精度：ATE RMSE（经 \(Sim(3)\) Umeyama 对齐，使用 evo 工具）。
  - 效率：FPS，即每秒处理帧数。
  - 重建质量：在 7-Scenes 上报告 accuracy、completion、Chamfer distance。
- **对比方法**：
  - ORB-SLAM3、DPV-SLAM++、MASt3R-SLAM、DROID-SLAM、VGGT-SLAM（\(Sim(3)\) 与 \(SL(4)\)）、NICER-SLAM（7-Scenes）、Spann3R（重建评估）。
  - 按“稀疏/稠密定位”“是否稠密地图”“是否未标定”分组比较。
  - 对最接近的竞争者 MASt3R-SLAM 和 VGGT-SLAM，在同一机器上重新测量 FPS；SLAM-MER 处理视频流所有帧，不跳帧。
- **消融实验**：
  - 时序缓冲大小 \(|B|=1,10,100,1000\)；
  - 空间单元格大小 \(8,16,32\) cm；
  - 时序+空间联合查询；
  - 是否启用闭环；
  - 在 TUM 的 desk 和 room 两个序列上报告 ATE、关键帧数、3D 点数、FPS。

### 4. 资源与算力

- 实验在**单台计算机**上完成：**Intel Core i9-14900K CPU + NVIDIA GeForce RTX 4090 GPU**。
- 论文**未明确说明训练时长或多 GPU 训练配置**；系统本身不训练新模型，而是集成预训练的 ALIKED、MASt3R、MegaLoc 等组件，并通过 ONNXRuntime 在 C++ 中推理。
- 因此可总结为：算力信息仅覆盖推理/实验硬件，未给出模型训练算力与时长。

### 5. 实验数量与充分性

- **实验规模**：
  - 主定位实验覆盖 2 个数据集：TUM RGB-D 的 9 个序列、7-Scenes 的 6 个序列。
  - 重建实验在 7-Scenes 上比较 accuracy/completion/Chamfer。
  - 消融实验在 2 个代表性序列上覆盖时序缓冲、空间单元格、联合查询和闭环等多个因素。
- **充分性**：对室内小规模 benchmark 而言较充分，能支撑“实时性显著提升、定位精度与最准确未标定方法相当”的结论；但消融仅限 desk/room，缺少更多场景和模块替换实验的正文结果（补充材料有额外实验）。
- **公平性**：
  - 优点：基线精度多引自原文，FPS 对最接近竞争者同机重测；区分标定/未标定设置；SLAM-MER 不跳帧。
  - 注意点：部分基线 FPS 为近似值或历史报告值；不同方法在帧跳过策略、稠密/稀疏输出、是否使用未标定设置上存在差异；重建 completion/Chamfer 对覆盖度敏感，而 SLAM-MER 的锚点式半稠密表示天然不追求全覆盖。总体较客观，但跨方法比较仍需结合设置差异解读。

### 6. 主要结论与发现

- SLAM-MER 是**实时未标定单目 SLAM** 流水线，在 TUM 上平均约 **86.6 FPS**，在 7-Scenes 上平均约 **103.2 FPS**，超过 80 FPS。
- 定位精度与最准确的未标定方法**相当**：TUM 平均 ATE 约 0.056 m，7-Scenes 约 0.059 m；部分序列更优，部分略逊于 VGGT-SLAM \(SL(4)\) 等。
- 效率显著优于现有未标定单目 SLAM：比 DPV-SLAM++ 快约 3 倍，比 DROID-SLAM 等稠密方法快 5 倍以上；且不依赖每帧深度推断。
- 消融表明：时序缓冲 \(|B|=100\) 是较好的精度-效率折中；32 cm 单元格在效率上更合适；时空联合查询提升 ATE，尤其在较长 room 序列；闭环对高漂移序列必要，desk 中空间查询本身可起到类似闭环的作用。
- 半稠密重建的 **accuracy 最好**（0.034 m，较最佳基线提升约 35%），但 completion 和 Chamfer 不如 VGGT-SLAM/MASt3R-SLAM，原因是锚点支持区域有限、未覆盖区域不生成半稠密点。
- 模块化 C++ 框架便于替换特征检测器、深度估计器、图像检索模块等；未来计划引入 \(SL(4)\) 位姿表示。

### 7. 优点

### 7. 优点

- **问题定位清晰**：抓住“实时 + 未标定 + 单目”这一实际部署中的关键矛盾，没有简单堆叠稠密模块，而是围绕 SLAM 的时空结构重新组织查询与地图维护。
- **效率优势突出**：仅关键帧运行深度/几何推断，定位帧通过轻量关键点与 3D 地图点查询完成，使系统在保持精度的同时达到 >80 FPS，明显区别于依赖逐帧深度或稠密匹配的方法。
- **未标定处理务实**：用 P4Pf 在线估计焦距，随后切换 P3P，并采用焦距中位数稳定策略；假设两轴焦距相同、主点居中，虽有限制，但符合许多实际单目场景，且避免复杂标定流程。
- **时空查询设计有针对性**：时序缓冲维持短期连续性，空间单元格模型支持历史区域检索；两者互补，既能处理局部跟踪，也能在重访时找回历史地图点，且对长序列漂移有一定抑制作用。
- **模块化与工程完整性强**：从零用 C++ 实现，特征提取、深度估计、图像检索、后端优化等均可替换；集成 ALIKED、MASt3R、MegaLoc、FAISS、GTSAM/ISAM2 等组件，并给出 ONNXRuntime 部署路径，具备较强工程参考价值。
- **半稠密地图表示有特色**：以稀疏 3D 点为锚点组织半稠密点，避免存储全图稠密点云的高开销，同时保持地图可随关键帧和地图点优化更新。
- **实验对比相对克制**：对最接近的未标定竞争者同机重测 FPS，区分标定/未标定与稀疏/稠密设置，并明确不跳帧处理视频流，增强了实时性结论的可信度。

### 8. 局限性

- **假设条件仍较强**：焦距两轴相同、主点在图像中心，且未显式处理严重畸变；在广角、强畸变或主点显著偏移的相机上可能退化。
- **半稠密重建覆盖度有限**：锚点式表示提升了 accuracy，但 completion 和 Chamfer 不如稠密方法；对需要完整场景几何的应用，地图覆盖仍不足。
- **关键帧深度推断依赖预训练模型**：MASt3R 等模型的尺度对齐和置信度质量会影响地图点扩展；若深度估计在纹理弱、反光或动态区域失效，可能引入错误 3D 点。
- **动态场景与大规模环境验证不足**：实验集中在室内中小规模数据集，未充分展示在动态物体、大尺度室外、剧烈光照变化下的鲁棒性。
- **消融覆盖有限**：主要消融集中在 desk 和 room 两个序列，对更多场景、不同特征/深度/检索模块替换的系统性评估主要依赖补充材料，正文证据略窄。
- **闭环与后端耦合较间接**：闭环验证后添加约束但不立即优化，依赖后续 ISAM2 更新；在快速闭环或高动态场景下，约束生效时延和一致性仍需更多分析。
- **长期漂移与全局一致性**：虽然闭环和空间查询可缓解漂移，但系统仍以增量优化为主，缺少显式全局批优化或层次化地图管理，超长序列的可扩展性有待验证。
- **实时性结论依赖高端硬件**：实验使用 i9-14900K + RTX 4090，未报告嵌入式或消费级移动平台表现；实际机器人/AR 部署中的功耗、显存和 CPU 占用仍需评估。

### 9. 对领域的启发

- **“关键帧重推断、定位帧轻查询”** 是兼顾实时性与地图质量的可行范式，可推广到其他未标定或弱标定视觉定位系统。
- **时空联合地图查询** 将短期时序连续性与长期空间重访结合起来，为稀疏 SLAM 中的地图点检索提供了比单一共视或单一空间索引更稳健的思路。
- **锚点式半稠密表示** 在稀疏与稠密之间提供了可调的中间形态，适合算力受限但需要一定几何密度的应用。
- **模块化 C++ 流水线** 降低了替换现代前馈几何模型的门槛，为“传统 SLAM 结构 + 学习型组件”的混合系统提供了工程模板。
- **未标定 SLAM 的评测应明确设置**：是否跳帧、是否使用稠密地图、是否在线估计内参等，都会显著影响 FPS 与精度比较；论文的同机重测和分组比较值得后续工作借鉴。

### 10. 可复现性与开放问题

- **可复现性**：论文描述了主要模块、数据流、关键参数和硬件环境，且使用公开数据集与公开预训练模型，具备较高复现基础；但部分实现细节（如具体阈值、FAISS 索引参数、ONNX 导出配置、ISAM2 噪声参数）需依赖代码或补充材料。
- **开放问题**：
  - 如何在严重畸变、主点偏移和变焦场景下在线估计更完整的内参；
  - 如何提升半稠密地图的 completion，同时保持低计算开销；
  - 如何将 \(SL(4)\) 位姿表示引入现有时空查询与后端优化框架；
  - 如何在动态环境和超大尺度场景中维持长期地图一致性；
  - 如何在嵌入式平台上保持实时性，并量化功耗与内存占用。

### 11. 总体评价

SLAM-MER 是一篇工程完成度高、问题意识明确的实时未标定单目 SLAM 工作。其核心贡献不在于提出全新的学习模型，而在于将前馈几何估计器与稀疏 SLAM 的时空查询结构有效结合，以关键帧深度推断和 3D 地图点检索实现高帧率定位，并在多个室内 benchmark 上取得与最准确未标定方法相当的精度。半稠密锚点地图和模块化 C++ 框架增强了实用性，但强相机假设、有限重建覆盖度和高端硬件依赖仍是其走向广泛部署前需要解决的问题。总体而言，该工作对“实时、未标定、模块化单目 SLAM”的研究与工程实践具有较强参考价值。

（完）
