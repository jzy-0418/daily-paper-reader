---
title: "LiREC-Net: A Target-Free and Learning-Based Network for LiDAR, RGB, and Event Calibration"
title_zh: LiREC-Net：面向LiDAR、RGB与事件相机的无靶标学习式标定网络
authors: "Dash, Aditya Ranjan, Battrawy, Ramy, Schuster, René, Stricker, Didier"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Dash_LiREC-Net_A_Target-Free_and_Learning-Based_Network_for_LiDAR_RGB_and_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 8.0
evidence: 联合标定LiDAR、RGB与事件相机的无靶标学习网络
tldr: 针对现有多传感器学习式标定方法通常只处理单一传感器对、难以直接用于自然驾驶场景的问题，论文提出LiREC-Net，一种无靶标的学习式标定网络，可在统一框架中联合标定LiDAR、RGB与事件数据等多种模态对。方法引入共享LiDAR表示以复用特征并减少冗余计算，提高多传感器对齐效率。该工作面向自动驾驶多传感器融合前的精确配准需求，为多模态联合标定提供了可扩展方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 7, \"index\": 1, \"width\": 1296, \"height\": 949}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 7, \"index\": 2, \"width\": 1241, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 1241, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 1240, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 1240, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 1440, \"height\": 1080}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 1440, \"height\": 1080}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dash-lirec-net-a-target-free-and-learning-based-network-for-lidar-rgb-and-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 1296, \"height\": 949}]"
motivation: 针对现有学习式标定多局限于双模态、自然场景下多传感器联合标定困难的问题，旨在实现无靶标高精度对齐。
method: 提出LiREC-Net统一网络，联合标定LiDAR、RGB与事件数据，并利用共享LiDAR表示减少冗余计算。
result: 该网络可在自然驾驶场景中无靶标联合标定多种传感器模态对，提高多传感器对齐的准确性与效率。
conclusion: 统一的多模态标定框架有助于自动驾驶系统在多传感器融合前获得精确的空间对齐参数。
---

## Abstract
Advanced autonomous systems rely on multi-sensor fusion for safer and more robust perception. To enable effective fusion, calibrating directly from natural driving scenes (i.e., target-free) with high accuracy is crucial for precise multi-sensor alignment. Existing learning-based calibration methods are typically designed for only a single pair of sensor modalities (i.e., a bi-modal setup). Unlike these methods, we propose LiREC-Net, a target-free, learning-based calibration network that jointly calibrates multiple sensor modality pairs, including LiDAR, RGB, and event data, within a unified framework. To reduce redundant computation and improve efficiency, we introduce a shared LiDAR representation that leverages features from both its 3D nature and projected depth map, ensuring better consistency across modalities. Trained and evaluated on established datasets, such as KITTI and DSEC, our LiREC-Net achieves competitive performance to bi-modal models and sets a new strong baseline for the tri-modal use case.

---

## 论文详细总结（自动生成）

# LiREC-Net 论文总结

## 1. 核心问题与研究背景

- **背景**：自动驾驶系统依赖 LiDAR、RGB 相机、事件相机等多传感器融合；传感器在振动、温度变化、轻微碰撞、维护后位姿会漂移，因此需要持续标定以保持空间对齐。
- **现有痛点**：
  - 传统靶标法（棋盘格、ArUco 标记）精度高，但需要受控空间、人工摆放和反复采集，难以在运行中频繁执行。
  - 现有学习式无靶标标定方法（LC-CNet、CalibNet、LCCRAFT、PseudoCal、MULiEv 等）基本只处理**单一传感器对**（LiDAR-RGB 或 LiDAR-Event），扩展到三传感器时需重复建模，且易产生不一致。
- **核心问题**：如何在**自然驾驶场景、无靶标**条件下，用**一个统一网络**联合标定 LiDAR-RGB 与 LiDAR-Event 两对模态，并兼顾精度与效率。
- **整体含义**：LiREC-Net 是首个面向 LiDAR、RGB、事件相机的三模态联合标定框架，可在三模态或退化的单对模式下工作，为多传感器融合提供可扩展、可重复的自动标定方案。

## 2. 方法论

### 2.1 问题形式化

- 输入：失配准 LiDAR 点云 $P\in\mathbb{R}^{N\times3}$、RGB 图像 $I\in\mathbb{R}^{H\times W\times3}$、事件表示 $E\in\mathbb{R}^{H\times W\times2}$，以及已知相机内参 $K_{RGB}$、$K_{Ev}$。
- 输出：每个模态对 $v\in\{\text{Li-RGB},\text{Li-Ev}\}$ 的 LiDAR 到相机外参，参数化为平移 $\hat t_v\in\mathbb{R}^3$ 与单位四元数 $\hat q_v\in\mathbb{R}^4$。
- **关键假设**：RGB 与事件相机之间已预标定（$T_{Ev\to RGB}$ 已知）；两对变换彼此独立、可不同；仅单相机可用时只预测对应单对变换。

### 2.2 输入预处理

- **LiDAR**：变换到相机坐标系，去除负深度点，按 $Z_{\max}$ 截断，重采样到固定 $N$ 点（多则随机降采样，少则复制上采样）；同一批点分别送入点编码器与深度编码器。
- **缩放深度投影（SDP）**：用 $R'=\mathrm{diag}(W'/W, H'/H, 1)$、$K'_{Cam}=R'K_{Cam}$ 直接将点投影到模型输入分辨率 $H'\times W'$ 的深度图，避免先按原内参投影再缩放造成的模糊伪影。
- **RGB**：用训练集统计量做逐通道标准化，双线性缩放至 $H'\times W'$。
- **事件**：在 50 ms 时间窗内累积为正、负极性两通道帧；与 RGB、LiDAR 时钟同步，以 RGB 时间戳为中心切片；用已知外参 $T_{Ev\to RGB}$ 变换到 RGB 相机坐标系；再双线性缩放。

### 2.3 网络架构

- **共享 LiDAR 分支**：
  - 点编码器采用 **PTV3（Point Transformer V3）**，通过空间填充曲线序列化，实现高效局部注意力，捕捉细粒度 3D 几何。
  - 深度编码器采用 **MViTV2（Mobile Vision Transformer V2）**，捕捉投影深度图的空间上下文。
  - 点特征经**缩放特征投影（SFP）**投影到与深度特征一致的分辨率 $H''\times W''$，通道对齐后与深度特征拼接融合，形成统一 LiDAR 表示。
- **RGB / 事件编码器**：各用一个独立的 MViTV2，分别提取外观与运动线索。
- **成对代价体**：借鉴 PWC-Net 与 LCCNet，用通道归一化内积计算匹配代价：
  $C(y,x,\Delta x,\Delta y)=\frac{1}{C}\sum_c F_{Li,c,y,x}\cdot F_{Cam,c,y+\Delta y,x+\Delta x}$，
  在半径 $d$ 的方形窗口内形成 $H''\times W''\times M$ 的代价体，其中 $M=(2d+1)^2$；经 LeakyReLU 后送入上下文模块。
- **上下文模块**：两条路径拓扑相同，各含 5 个卷积层，采用 DenseNet 式跳跃拼接，保留低层与高层信息并扩展通道容量。
- **预测头**：展平后经共享全连接层，再分为平移头（两层 FC + LeakyReLU，输出 3D 平移）与旋转头（两层 FC + LeakyReLU，输出归一化四元数）。
- **迭代精化**：训练 $S$ 个独立模型，分别对应由大到小的扰动范围；推理时级联更新
  $\hat T_v^{(k)}=\Delta\hat T_v^{(k)}\,\hat T_v^{(k-1)}$，$\hat T_v^{(0)}=I$。

### 2.4 损失函数

- 平移损失：预测与真值平移的 Smooth L1。
- 旋转损失：预测与真值单位四元数之间的角距离。
- 点云距离损失：用预测变换与真值变换分别作用于同一点云后的欧氏距离。
- 单对总损失：$\mathcal{L}_v=(1-w)(\lambda_t\mathcal{L}_{trans}+\lambda_r\mathcal{L}_{rot})+w\mathcal{L}_{pcd}$；
- 总体损失：$\mathcal{L}_{total}=\mathcal{L}_{Li-RGB}+\mathcal{L}_{Li-Ev}$。

### 2.5 扰动协议

- 5 阶段：$\pm\{20^\circ/150\text{cm},\,10^\circ/100\text{cm},\,5^\circ/50\text{cm},\,2^\circ/20\text{cm},\,1^\circ/10\text{cm}\}$（对齐 RegNet / LCCNet）。
- 2 阶段：$\pm\{10^\circ/100\text{cm},\,1^\circ/10\text{cm}\}$（对齐 MULiEv）。
- 训练时各阶段由大到小逐级初始化训练；评估时从最大范围随机扰动一次，再顺序通过所有阶段；**两对模态施加相互独立的扰动**，模拟各自失配准。

## 3. 实验设计

- **数据集**：
  - **KITTI Odometry**：Velodyne HDL-64E LiDAR + 左 RGB；因无事件数据，用 **V2E** 从 RGB 合成事件；每帧限 $N=20000$ 个前向点。
  - **DSEC**：真实 LiDAR（VLP-16）+ RGB（FLIR Blackfly-S 左相机）+ 事件（Prophesee Gen3.1 左相机）；LiDAR 密度约为 KITTI 的 1/4，光照与天气更多变；每帧限 $N=5000$ 个前向点。
- **评价指标**：平均平移误差 $e_t$（cm）、平均旋转误差 $e_r$（°）。
- **对比方法**：
  - KITTI（5 阶段 $\pm20^\circ/150\text{cm}$）：RegNet、CalibNet、LCCNet、PseudoCal（LiDAR-RGB）；LiDAR-Event 无既有方法，本文首建基线；LCCRAFT 因指标不同放在补充材料。
  - DSEC：LiDAR-Event 对比 MULiEv（2 阶段协议）；LiDAR-RGB 无先前工作，本文首建基线。
- **效率对比**：双模态（两独立模型）与三模态（共享 LiDAR 分支）的推理时间、参数量、GPU 显存（表 3）。
- **消融实验**（DSEC）：
  - 表 4：LiDAR 点特征 / 深度特征的单用与融合；
  - 表 5：SDP、SFP 的单独与联合作用；
  - 表 6：MViTV2 与 ResNet 编码器对比。
- **定性结果**：图 3（KITTI）、图 4（DSEC）展示标定前后 LiDAR 投影到 RGB 与事件帧的对齐效果。

## 4. 资源与算力

- **训练硬件**：4 张 NVIDIA **RTX A6000 / L40S** GPU，batch size 64。
- **效率评测硬件**：统一在 NVIDIA **H200** GPU、相同设置下评测。
- **优化与轮次**：Adam，初始学习率 $3\times10^{-4}$，按验证损失饱和手动设定里程碑并以 0.5 衰减；DSEC 第一阶段 150 epoch、后续每阶段 70 epoch；KITTI 第一阶段 120 epoch、后续每阶段 50 epoch。
- **未明确说明**：论文未给出总训练时长（GPU 小时）、单阶段具体耗时、完整学习率衰减里程碑数值（部分超参在补充材料）；也未报告参数量级以外的训练能耗信息。

## 5. 实验数量与充分性评估

- **实验组数概览**：
  - 2 个数据集 × 2 种扰动协议；
  - 主对比 2 张表（KITTI、DSEC）；
  - 双模态 / 三模态对比 1 张表（含精度 + 3 项效率指标）；
  - 3 组消融（特征融合、缩放投影、编码器骨干）；
  - 2 组定性可视化；
  - 与 LCCRAFT 的补充对比。
- **充分性与公平性**：
  - 优点：扰动范围与阶段数严格对齐 RegNet、LCCNet、MULiEv 的评测协议，具备较好可比性；效率评测使用统一 H200 与相同设置；消融覆盖了核心设计模块。
  - 局限：
    - KITTI 的事件为 **V2E 合成**，无法验证真实事件传感器特性；
    - 真实三模态数据仅 DSEC 一个，场景与 LiDAR 稀疏性单一；
    - DSEC 上 LiDAR-RGB 无外部基线，KITTI 上 LiDAR-Event 无外部基线，部分结论属“首建基线”，缺少横向参照；
    - 未报告多次随机种子 / 方差 / 置信区间，单次数值可能受随机扰动采样影响；
    - 缺少跨数据集泛化实验（如 KITTI 训练、DSEC 测试）；
    - 未与端到端三模态或多任务标定方法对比（目前也不存在同类工作）；
    - 部分对比（LCCRAFT）置于补充材料，正文不完整。

## 6. 主要结论与发现

- **KITTI（5 阶段 $\pm20^\circ/150\text{cm}$）**：LiDAR-RGB 为 **1.80 cm / 0.11°**，LiDAR-Event 为 **1.82 cm / 0.12°**；优于 CalibNet、RegNet；旋转优于 LCCNet（0.11° vs 0.16°），平移高约 21 mm；相比 PseudoCal（1.18 cm / 0.05°）平移差 62 mm、旋转差 0.06°。首次给出 KITTI 上 LiDAR-Event 标定基线。
- **DSEC**：5 阶段下 LiDAR-RGB 为 **2.51 cm / 0.14°**（该数据集首个基线），LiDAR-Event 为 **1.18 cm / 0.07°**；对比 MULiEv（2 阶段 0.81 cm / 0.10°），平移稍逊但旋转更优（0.07° vs 0.10°），且是唯一统一处理两对模态的框架。
- **三模态 vs 双模态（效率显著提升）**：
  - KITTI 5 阶段：推理 0.33 s vs 0.51 s，参数 1.7×10⁹ vs 1.9×10⁹，显存 11.1 vs 14.6 GiB；
  - DSEC 2 阶段：0.14 s vs 0.22 s，0.7×10⁹ vs 0.8×10⁹，7.1 vs 9.7 GiB；
  - 精度整体可比或更优（如 DSEC 2 阶段 LiDAR-Event 由 3.43 cm/0.18° 改善为 2.05 cm/0.25°），效率收益来自共享 LiDAR 分支。
- **消融结论**：
  - 点特征与深度特征缺一不可：仅点特征为 14.43 cm / 0.70°（LiDAR-RGB），仅深度特征为 2.97 cm / 0.70°，融合后 2.51 cm / 0.14°；
  - SDP 与 SFP 均必要：同时去除后退化至 3.37 cm / 0.34°（RGB）与 3.35 cm / 0.30°（Event）；
  - MViTV2 明显优于 ResNet（2.51 cm/0.14° vs 3.04 cm/0.19°；Event 1.18 cm/0.07° vs 2.45 cm/0.16°）。

## 7. 优点与亮点

- **统一框架**：首个在一个无靶标学习网络中同时处理 LiDAR-RGB 与 LiDAR-Event 的工作，并支持退化为单对模式，避免重复建模与结果不一致。
- **共享 LiDAR 表示**：3D 点特征（PTV3）与投影深度特征（MViTV2）融合后供两对模态复用，实测推理时延、参数量、显存均下降，是效率提升的核心来源。
- **SDP / SFP 缩放投影**：从内参缩放入手，避免“先投影再缩放”造成的模糊，针对跨模态特征对齐的精度瓶颈做了细致处理，并由消融验证。
- **双扰动训练策略**：允许两对模态相对于 LiDAR 独立失配准，同时保持对相机预标定假设的处理，训练更贴近真实部署中多对独立漂移的情形。
- **公平可比**：扰动范围、阶段数与 RegNet、LCCNet、MULiEv 对齐，并在统一 H200 上评测效率。
- **填补空白**：提供 KITTI LiDAR-Event 与 DSEC LiDAR-RGB 的首个基线。

## 8. 不足与局限

- **预标定假设**：要求 RGB 与事件相机之间外参 $T_{Ev\to RGB}$ 已知；作者承认这是共享 LiDAR 表示能在公共坐标系下工作的关键前提，未来需联合估计。
- **模态覆盖有限**：仅覆盖三种传感器，尚未扩展到热成像、雷达、深度等；也未验证更多相机数量的扩展性。
- **数据真实性风险**：KITTI 的事件数据为 V2E 合成，不能完全代表真实事件相机的噪声、延迟与极性特性；真实三模态实验仅 DSEC 一个数据集。
- **精度优势有限**：在 KITTI 上平移误差略逊于 LCCNet（+21 mm）与 PseudoCal（+62 mm）；在 DSEC 上平移略逊于 MULiEv（1.18 cm vs 0.81 cm），整体是“可比”而非全面领先。
- **三模态并非总是更优**：表 3 中部分设置下三模态精度略低于双模态（如 DSEC 2 阶段 LiDAR-RGB 2.62 cm vs 2.55 cm；KITTI 5 阶段 DSEC LiDAR-RGB 2.51 cm vs 1.40 cm），说明共享表示在个别配置下存在精度—效率权衡。
- **训练与部署成本**：迭代精化需训练多个阶段模型并串联推理，训练开销与部署复杂度较高；论文未报告总训练时长与各阶段成本。
- **实验严谨性不足**：无多次运行方差 / 显著性检验；无跨数据集泛化测试；部分对比（LCCRAFT）在补充材料；缺少对同步误差、时间偏移、点云稀疏度等鲁棒性因素的敏感性分析。
- **应用限制**：依赖三传感器时序同步；面向静态帧外参标定，未涉及在线漂移监测与连续标定；在极端天气、低纹理、事件稀疏场景下的表现未单独评估。

（完）
