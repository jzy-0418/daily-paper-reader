---
title: "V2VLoc: Robust GNSS-Free Collaborative Perception via LiDAR Localization"
title_zh: V2VLoc：基于LiDAR定位的鲁棒无GNSS协同感知
authors: "Wenkai Lin, Qiming Xia, Wen Li, Xun Huang, Chenglu Wen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37633/41595"
tags: ["query:multisensor"]
score: 4.0
evidence: 无GNSS的LiDAR定位与位姿对齐
tldr: 多智能体协同感知依赖准确位姿，而传统GNSS定位在拒止环境下失效导致特征难以对齐。本文提出无GNSS协同感知框架V2VLoc，用轻量的带置信度位姿生成器输出紧凑位姿与置信度，并设计位姿感知时空对齐Transformer进行置信度感知的空间对齐与时序建模。实验表明该方法在GNSS缺失时仍能保持一致的协同感知效果，提升了对定位误差的鲁棒性。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: GNSS在拒止环境下失效，导致多智能体协同感知中位姿与特征对齐不一致。
method: 提出基于LiDAR定位的无GNSS协同感知框架，含带置信度位姿生成器与位姿感知时空对齐Transformer。
result: 实验显示该方法在无GNSS条件下缓解定位误差影响，保持协同感知性能。
conclusion: 为拒止环境下的多车协同感知提供了鲁棒的LiDAR定位与对齐方案。
---

## Abstract
Multi-agents rely on accurate poses to share and align observations, enabling a collaborative perception of the environment. However, traditional GNSS-based localization often fails in GNSS-denied environments, making consistent feature alignment difficult in collaboration. To tackle this challenge, we propose a robust GNSS-free collaborative perception framework based on LiDAR localization. Specifically, we propose a lightweight Pose Generator with Confidence (PGC) to estimate compact pose and confidence representations. To alleviate the effects of localization errors, we further develop the Pose-Aware Spatio-Temporal Alignment Transformer (PASTAT), which performs confidence-aware spatial alignment while capturing essential temporal context. Additionally, we present a new simulation dataset, V2VLoc, which can be adapted for both LiDAR localization and collaborative detection tasks. V2VLoc comprises three subsets: Town1Loc, Town4Loc, and V2VDet. Town1Loc and Town4Loc offer multi-traversal sequences for training in localization tasks, whereas V2VDet is specifically intended for the collaborative detection task. Extensive experiments conducted on the V2VLoc dataset demonstrate that our approach achieves state-of-the-art performance under GNSS-denied conditions. We further conduct extended experiments on the real-world V2V4Real dataset to validate the effectiveness and generalizability of PASTAT.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：多智能体协同感知需要将不同车辆的观测统一到同一坐标系，其前提是准确位姿。传统方案依赖 GNSS/RTK 等外部定位，但在隧道、卫星遮挡、干扰、欺骗等 GNSS 拒止环境中容易失效，导致特征对齐错误、协同检测性能下降。
- **现有方法不足**：
  - 基于 GNSS 的协同感知对设备依赖强，拒止环境下不可靠。
  - FreeAlign 等无外部定位方法依赖图匹配和共视目标，在观测重叠稀疏或目标较少时位姿估计不稳定。
  - 回归式 LiDAR 定位轻量、无需显式地图，但存在结构化、环境驱动的位姿误差；已有工作常用合成高斯噪声模拟定位误差，不能准确反映真实误差分布。
  - 缺少同时支持“回归式 LiDAR 定位”和“多车协同检测”的数据集，因为定位训练通常需要同一环境的多趟轨迹。
- **整体含义**：论文提出一个 **GNSS-free 协同感知框架**，用轻量回归式 LiDAR 定位生成紧凑位姿与置信度，再通过置信度感知的时空特征对齐完成协同 3D 检测；同时发布 V2VLoc 数据集，填补无 GNSS 协同感知与 LiDAR 定位联合评测的数据空白。

## 2. 方法论

### 2.1 总体流程

- 对每个智能体 \(i\)：
  1. 用位姿生成模块 \(P\) 从本地观测 \(O_i\) 估计位姿 \(\tau_i\) 和置信度 \(\sigma_i\)。
  2. 提取本地特征 \(f(O_i)\)，与邻居特征按位姿粗对齐。
  3. 经置信度感知空间对齐和时序 Transformer 编码，得到聚合特征 \(F_i^*\)。
  4. 检测头 \(D\) 输出 3D 框 \(\hat B_i\)。
- 框架采用两阶段：先在 Town1Loc/Town4Loc 上训练 PGC；再在 V2VDet 上逐帧估计位姿和置信度，进行特征对齐与多车协同检测。

### 2.2 Pose Generator with Confidence（PGC）

- 采用回归式 LiDAR 定位思路：将原始 LiDAR 点云 RPC 映射到世界坐标点云 WPC/全局场景坐标，再用 RANSAC 求解 6-DoF 位姿。
- 网络同时回归场景坐标和位姿误差：
  - 场景坐标误差 \(u_i=\|y_i-y_i^*\|_1\)。
  - 损失函数同时约束坐标回归误差和误差预测：\(L_{\text{reg}}=\frac{1}{|Y|}\sum (u_i+\|u_i-\varepsilon_i\|_1)\)。
  - 置信度定义为 \(\sigma_i=1/(1+\varepsilon_i^2)\)：误差越小，置信度越高。
- 使用 Redundant Sample Downsampling（RSD）减少冗余点，提高训练效率并降低参数负担。
- 输出紧凑的位姿和置信度表示，用于降低通信量、时延和对齐失败率。

### 2.3 Pose-Aware Spatio-Temporal Alignment Transformer（PASTAT）

- **特征提取与粗对齐**：各车共享特征编码器；邻居传输编码特征、估计位姿 \(\tau_j\in SE(3)\) 和置信度 \(\sigma_j\in[0,1]\)。 ego 车根据相对位姿对邻居特征做刚性变换并拼接，得到粗对齐特征。
- **Confidence Embedding（CE）**：对置信度归一化后拼接到特征图，使网络显式感知位姿可靠性，形式为 \(F'_i=F_i\oplus \sigma_i/\sum_j\sigma_j\)。
- **Feature Spatial Alignment（FSA）**：用 CNN 和全连接层预测车辆间特征偏移，采用 3-DoF 变换，包括 \(x,y\) 平移和旋转角 \(\theta\)，对粗对齐特征进一步精对齐。
- **Vision Transformer with Temporal Encoding**：将精对齐特征展平为 token，使用 MSA、MLP、LayerNorm 和残差连接进行全局建模；加入正弦/可学习时间编码 \(E_t\)，捕获多帧时序上下文。
- **检测解码与损失**：输出旋转 3D 框 \((x,y,z,h,w,l,\theta)\)；边界框回归采用 Smooth L1，分类采用 Focal Loss。

## 3. 实验设计

- **数据集与场景**：
  - **V2VLoc**：基于 OpenCDA/CARLA 的模拟数据集，包含 Town1Loc、Town4Loc 和 V2VDet。Town1Loc/Town4Loc 为单智能体多趟轨迹，覆盖 31.31 km 道路，包括桥下、立交、环岛、匝道、加油站和城市街道等；V2VDet 为 2–4 车协同检测场景，包含 11,598 帧 LiDAR/4D 雷达、46,392 张相机图像和 260,210 个车辆 3D 框。检测划分为 6,697 训练、2,017 验证、2,884 测试帧。
  - **V2V4Real**：真实世界 V2V 数据集，约 410 km、20K+ 帧 LiDAR，划分 14,210 训练、2,000 验证、3,986 测试。
- **Benchmark 与指标**：
  - 协同检测使用车辆类 AP@0.3、AP@0.5、AP@0.7。
  - 对齐性能使用平均对齐时间、通信量 \(C(\log_2)\)、成功率 \(\delta_s\)（平移误差小于 3 m）。
- **对比方法**：
  - 检测：No Fusion、Late Fusion、Where2comm、CoBEVT、V2X-ViT、CoAlign、ERMVP、TraF-Align 与 PASTAT。
  - 对齐：ICP、FreeAlign、HypLiLoc、SGLoc、DiffLoc、LightLoc。
- **鲁棒性实验**：在 V2VDet 上施加不同 GNSS 高斯位姿扰动，噪声水平从 0.0/0.0 到 4.0/4.0 m/°。
- **消融实验**：在 V2VLoc 上逐步加入 PGC、CE、FSA、TE，共 5 组配置。

## 4. 资源与算力

- 论文提到 PASTAT 及实验在 **4 块 NVIDIA GeForce RTX 3090 GPU** 上训练。
- PGC 使用 PyTorch、多 GPU 服务器和 24 个数据加载 worker；但服务器 GPU 型号和数量未明确说明。
- 训练配置：
  - PGC：AdamW，初始学习率 \(10^{-3}\)，weight decay 1200，100 epochs，batch size 100。
  - PASTAT：OpenCOOD 框架、PointPillars 主干，Adam，初始学习率 0.001，weight decay \(10^{-4}\)，60 epochs，batch size 2，MultiStep 调度在第 15、50 epoch 衰减。
- **训练总时长、GPU 小时数未报告**，这是资源信息上的不足。

## 5. 实验数量与充分性

- 论文核心实验约包括：
  - 2 个数据集上的协同检测对比（V2VLoc/V2VDet 与 V2V4Real）；
  - 1 组对齐性能对比，含 6 种定位/对齐方法；
  - 1 组 GNSS 噪声鲁棒性实验，覆盖 5 个噪声水平和多种融合方法；
  - 1 组 5 配置的模块消融实验；
  - 1 组数据集特性对比表。
- **充分性**：
  - 覆盖模拟与真实数据集、定位对齐与检测任务、多 IoU 阈值、多基线、噪声扰动和模块消融，整体较充分。
  - 对齐实验使用时间、通信量和成功率，能体现无 GNSS 场景下的效率优势。
- **公平性与客观性需注意**：
  - V2VDet 使用 PGC 估计位姿，V2V4Real 因只有单趟轨迹无法训练 PGC，改用 GT 位姿加 1.0 m/1.0° 噪声；两个数据集的位姿条件并不完全一致。
  - V2V4Real 的真实实验仍使用合成噪声模拟定位误差，未完全验证真实 LiDAR 定位误差下的端到端性能。
  - 表 4 中 PASTAT 仅列出一组结果，作者解释为其不依赖 GNSS 扰动；与其他受扰动方法比较时需注意这一实验设置差异。
  - 未报告多次运行的方差、置信区间或显著性检验；部分基线实现细节和超参未完全展开。

## 6. 主要结论与发现

- 回归式 LiDAR 定位方法在无 GNSS 对齐中明显优于传统 ICP 和图匹配方法；LightLoc 达到 98.35% 对齐成功率、0.0081 s 对齐时间和较低通信量。
- 在 V2VDet 的 GNSS-denied 模拟设置下，PASTAT 达到最佳检测性能：AP@0.3/0.5/0.7 为 76.97/71.15/52.55，较此前 SOTA 在 AP@0.5 和 AP@0.7 上分别提升 4.40% 和 4.26%。
- 在 V2V4Real 真实数据集上，PASTAT 也取得有竞争力的结果（AP@0.3/0.5/0.7 为 63.52/61.51/40.29），说明其具有一定泛化能力。
- 消融表明各模块均有正向贡献：PGC 显著提升基础检测性能，CE、FSA、TE 进一步改善；PASTAT 整体在 PGC 基础上继续带来明显提升。
- V2VLoc 是首个同时支持回归式 LiDAR 定位和多车协同检测的模拟数据集，为 GNSS 拒止协同感知提供了数据基础。
- 方法不依赖 GNSS，因此在 GNSS 位姿扰动下保持稳定，验证了 LiDAR 定位替代外部定位的可行性。

## 7. 优点

- **问题切入新颖**：首次将回归式 LiDAR 定位用于无 GNSS 协同感知的特征对齐，建立可适配多种融合策略的感知流水线。
- **位姿与置信度联合建模**：PGC 同时输出位姿和置信度，既能降低通信量，又能让下游对齐显式感知定位可靠性。
- **针对定位误差的对齐设计**：CE 将置信度嵌入特征，FSA 做特征级精对齐，时序 Transformer 捕获多帧上下文，形成较完整的鲁棒对齐方案。
- **数据集贡献明确**：V2VLoc 提供多趟轨迹、多模态传感器和 3D 框标注，弥补现有协同感知数据集不支持回归式 LiDAR 定位的缺口。
- **实验维度较全面**：包含模拟与真实数据、检测与对齐、多基线、多噪声水平、模块消融和效率指标。
- **工程可复现性较好**：代码和数据集链接公开。

## 8. 不足与局限

- **真实 GNSS 拒止验证有限**：真实 V2V4Real 实验未训练 PGC，而是使用 GT 位姿加合成噪声；真实场景中 LiDAR 定位误差的端到端影响尚未充分验证。
- **数据域差距**：V2VLoc 为 CARLA 模拟数据，传感器噪声和场景分布与真实世界存在差异；真实数据仅用于扩展验证。
- **定位模型依赖多趟轨迹**：PGC 训练需要同一环境的多趟扫描，真实部署时数据采集成本较高；场景覆盖不足时泛化性可能受限。
- **对齐自由度有限**：FSA 仅预测 \(x,y\) 平移和旋转角，未显式建模坡度、俯仰/滚转等 3D 位姿误差；对较大初始位姿误差的鲁棒性仍需验证。
- **任务覆盖较窄**：仅评估车辆类 3D 检测，未覆盖行人、骑行者、分割、跟踪等任务，也未系统评估通信带宽受限、异步时延和更多智能体规模。
- **置信度校准分析不足**：置信度由预测误差启发式定义，未充分分析其校准性和对融合权重的理论影响。
- **实验报告不够完整**：缺少训练时长、GPU 小时、多次运行方差和显著性检验；部分比较条件不完全一致，表 4 中 PASTAT 的扰动结果呈现方式也需更清晰说明。
- **应用限制**：方法仍依赖 LiDAR 质量，在雨雾、动态遮挡、长走廊或几何退化场景中的定位与对齐鲁棒性尚未充分讨论。

（完）
