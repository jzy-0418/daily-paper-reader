---
title: "Beyond Matching to Tiles: Bridging Unaligned Aerial and Satellite Views for Vision-Only UAV Navigation"
title_zh: 超越瓦片匹配：面向纯视觉无人机导航的未对齐航拍-卫星视图桥接
authors: "Liu, Kejia, Zhou, Haoyang, Xu, Ruoyu, Wang, Peicheng, Song, Mingli, Zhang, Haofei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Beyond_Matching_to_Tiles_Bridging_Unaligned_Aerial_and_Satellite_Views_CVPR_2026_paper.pdf"
tags: ["query:multisensor"]
score: 4.0
evidence: GNSS拒止下纯视觉无人机绝对定位与航向估计
tldr: 现有跨视角地理定位多将无人机视图与机载地图瓦片匹配，在精度与存储开销之间权衡，并忽视航向信息，且未充分考虑跨视角的显著差异。本文提出纯视觉导航方法Bearing-UAV，直接桥接未对齐的航拍与卫星视图，联合预测无人机绝对位置与航向。实验显示该方法在GNSS拒止环境下具有更好的泛化能力与导航精度。该工作为无卫星定位条件下的视觉导航提供新方案，但未融合惯性等传感器。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-beyond-matching-to-tiles-bridging-unaligned-aerial-and-satellite-views-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1721, \"height\": 1280}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-beyond-matching-to-tiles-bridging-unaligned-aerial-and-satellite-views-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 3739, \"height\": 921}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-beyond-matching-to-tiles-bridging-unaligned-aerial-and-satellite-views-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1660, \"height\": 479}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-beyond-matching-to-tiles-bridging-unaligned-aerial-and-satellite-views-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 1962, \"height\": 715}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-beyond-matching-to-tiles-bridging-unaligned-aerial-and-satellite-views-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 2969, \"height\": 1461}]"
motivation: 现有无人机跨视角定位依赖地图瓦片匹配，精度与存储开销相互制约，且忽略航向与视图差异。
method: 提出纯视觉方法Bearing-UAV，直接桥接未对齐的航拍与卫星视图，联合预测绝对位置与航向。
result: 在跨视角场景中提升泛化能力与导航精度，可用于GNSS拒止环境。
conclusion: 该工作展示了无瓦片依赖的视觉导航潜力，但仅使用视觉模态，未融合IMU或卫星定位。
---

## Abstract
Recent advances in cross-view geo-localization (CVGL) methods have shown strong potential for supporting unmanned aerial vehicle (UAV) navigation in GNSS-denied environments. However, existing work predominantly focuses on matching UAV views to onboard map tiles, which introduces an inherent trade-off between accuracy and storage overhead, and overlooks the importance of the UAV's heading during navigation. Moreover, the substantial discrepancies and varying overlaps in cross-view scenarios have been insufficiently considered, limiting their generalization to real-world scenarios. In this paper, we present Bearing-UAV, a purely vision-driven cross-view navigation method that jointly predicts UAV absolute location and heading from neighboring features, enabling accurate, lightweight, and robust navigation in the wild. Our method leverages global and local structural features and explicitly encodes relative spatial relationships, making it robust to cross-view variations, misalignment, and feature-sparse conditions. We also present Bearing-UAV-90k, a multi-city benchmark for evaluating cross-view localization and navigation. Extensive experiments show encouraging results that Bearing-UAV yields lower localization errors than previous matching/retrieval paradigms across diverse terrains. Our code is publicly available at https://github.com/liukejia121/bearinguav.

---

## 论文详细总结（自动生成）

以下总结基于论文正文与表格内容，按要点展开。

## 1. 论文的核心问题与整体含义

- **研究背景**：无人机在 GNSS 拒止环境下的自主导航需要可靠的绝对定位与航向信息。跨视角地理定位（CVGL）通过将无人机视角图像与卫星参考图像匹配，为纯视觉导航提供了可行路径。
- **现有问题**：当前主流方法遵循“匹配到瓦片”（Matching-to-Tile, M2T）范式，存在两类瓶颈：
  - 直接匹配机载卫星瓦片需要反复编码，计算与存储开销大，携带完整卫星影像的存储量随地图规模呈二次增长；
  - 预编码卫星瓦片为离散特征向量后进行检索，虽降低存储与计算开销，但定位精度受瓦片网格密度限制。
- **被忽视的关键因素**：现有方法普遍忽略无人机航向估计；同时，航拍-卫星跨视角场景中存在显著外观差异、视角视差、未对齐、重叠区域变化和特征稀疏等问题，导致模型在真实场景中的泛化能力不足。
- **论文目标**：提出一种超越瓦片匹配的纯视觉跨视角导航方法，直接桥接未对齐的航拍与卫星视图，联合回归无人机的绝对位置与航向，并构建多城市基准数据集以支持更真实的评估。

## 2. 论文提出的方法论

### 2.1 核心思想

- 提出 **Bearing-UAV**：一个单阶段、纯视觉的跨视角位置-航向联合回归网络。
- 输入为一个无人机视角图像块（UAV-view patch, UVP）以及四个相邻遥感卫星瓦片（Remote-Sensing Tile, RST）的特征和相对坐标；四个相邻 RST 组成一个遥感块（Remote-Sensing Block, RSB）。
- 不将定位结果限制在瓦片中心或离散网格，而是利用相邻瓦片提供的上下文与相对位置线索，直接回归 UAV 在 RSB 内的连续相对坐标和航向。
- 绝对地理位置可由 RSB 索引与回归得到的相对坐标确定性恢复。

### 2.2 关键技术细节

- **GLUF（Global-Local Unity Feature）全局-局部统一特征**：
  - 使用 VGG-16 提取特征图，经 Non-local Block 获得半全局特征图；
  - 引入 K 个可学习聚类中心，对空间位置特征进行软分配与相似度加权；
  - 聚合得到 K 个聚类级局部描述子，归一化后拼接并再次归一化，形成 GLUF 向量；
  - 同时保留全局相似性线索和有序的局部位置感知特征，以应对部分重叠和跨视角未对齐。
- **RCE（Relative Coordinate Encoder）相对坐标编码器**：
  - 用轻量 MLP 将四个 RST 相对于 RSB 中心的二维相对坐标编码为嵌入向量；
  - 将位置嵌入注入 RST 特征，显式提供相对空间布局信息。
- **PSG（Patch Similarity-Guided）块相似度引导**：
  - 计算 UVP 的 GLUF 向量与四个相邻 RST 特征之间的余弦相似度；
  - 经 softmax 得到权重，对四个 RST 的相对坐标加权求和，得到相似度引导坐标，作为位置回归的强先验。
- **CA（Cross-Attention）跨视角注意力**：
  - 以 UVP 特征为 Query，四个 RST 特征为 Key/Value；
  - 通过缩放点积注意力提取重叠感知的跨视角对应关系，增强在错位和稀疏特征条件下的匹配能力。
- **融合与双头回归**：
  - 将 UVP 描述子、跨注意力特征和相似度引导坐标拼接为融合特征；
  - 两个独立 MLP 头分别回归相对位置和航向；
  - 航向用单位方向向量 \((\cos\hat\theta,\sin\hat\theta)\) 表示，而非直接回归角度，以缓解周期性和角度不连续问题。
- **损失函数**：采用 Smooth L1 损失，位置损失与航向损失加权为 \(L_{\text{sum}}=0.8L_p+0.2L_h\)。
- **Bearing-Naver 导航方案**：
  - 将卫星地图视为重叠 RSB 集合，支持将机载 RST 预编码为紧凑特征表；
  - 每一步采集当前 UVP 与对应 RST 特征，使用 Bearing-UAV 回归位置与航向；
  - 计算当前位置到下一航点的方位角，调整无人机航向并更新状态，逐步完成航点导航；
  - 强调航向对齐对抑制长距离旋转漂移的重要性。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- 构建 **Bearing-UAV-90K** 多城市跨视角基准：
  - 数据来自 Google Earth 2D 卫星模式和 3D UAV 视角模式；
  - 四幅连续卫星影像，每幅 4096×4096 像素、0.25 m/px，划分为 16×16 个 RST；任意 2×2 相邻 RST 构成 RSB，共形成 15×15 个索引 RSB；
  - 每个 RSB 随机采样 100 个相机位置与偏航角，共约 90k 个 UAV 视角图像块；
  - 另采集 90k 个卫星视角图像块作为理想参考；
  - 提供航向标注、未对齐样本和多城市连续卫星瓦片；
  - 划分比例为 7:2:1（训练/验证/测试）。
- 设计 8 条弯曲导航路线，每条路线包含多个航点；每城市 2 条，长度约 500–1200 m，航点数超过 10 个；导航步长 25 m，到达航点阈值半径为 20 m。

### 3.2 对比方法与评价指标

- 对比基线：University-1652、SUES-200、DenseUAV、GTA-UAV。
- 评价指标：
  - 定位/航向：Recall@1、LSR@15、HSR@15、MLE（平均定位误差）、MHE（平均航向误差）；
  - 导航：SR@20、SPL、NE；
  - 效率：模型大小、单步推理时间、GFLOPs。
- 同时报告卫星视角和 UAV 视角下的结果，卫星视角作为理想情况参考。

## 4. 资源与算力

- 训练与评估使用 **NVIDIA H100 GPU**；论文表述为“on an NVIDIA H100 GPU”，未明确 GPU 数量。
- Bearing-Naver 导航方案在配备 **RTX 4000 GPU** 的笔记本上运行。
- 训练设置：Adam 优化器，学习率 \(5\times10^{-5}\)，batch size 16，训练 100 个 epoch，无权重衰减，使用 ReduceLROnPlateau 调度器。
- 论文未明确给出总训练时长、GPU 数量、能耗或完整算力预算。

## 5. 实验数量与充分性

- 主文实验组数较多，主要包括：
  - **主对比实验**：4 个 CVGL 基线 + 本文方法，在卫星视角和 UAV 视角下评估定位、航向与导航性能；
  - **数据集规模实验**：从 10% 到 100% 共 10 个规模，分析性能随数据量变化；
  - **城市组合实验**：单城市、双城市、三城市、四城市共 9 种组合；
  - **天气增强实验**：雨、雪、雾、强光、混合、正常及无增强基线共 7 组；
  - **导航实验**：8 条多航点路线，并展示典型路线轨迹；
  - **效率对比**：5 个模型的模型大小、推理时间和 GFLOPs；
  - **消融实验**：GLUF、RCE、PSG、CA 四个模块的逐项移除，共 5 组；
  - 补充材料还包含 ResNet、ViT、MobileNet 等 backbone 替换、误差分布、更多导航轨迹和卫星视角消融等。
- **充分性评价**：
  - 实验覆盖定位、航向、导航、数据规模、城市多样性、天气鲁棒性、效率和消融，维度较全面；
  - 对关键模块和数据因素进行了较系统的分析；
  - 但导航对比中基线方法普遍不具备航向估计分支，导航性能比较存在一定的不对等性；天气实验主要验证本文模型自身增强前后的差异，未与其他方法在相同天气条件下横向比较；主文也未与 AngleRobust 等航向估计方法进行直接定量对比。
  - 整体上实验较充分，但公平性和真实场景覆盖仍有提升空间。

## 6. 论文的主要结论与发现

- Bearing-UAV 在定位精度上显著优于传统匹配/检索范式：
  - UAV 视角下 MLE 约 8.61 m、MHE 约 12.90°；卫星视角下 MLE 约 5.66 m、MHE 约 4.15°；
  - 天气增强后 UAV 视角 MLE 降至 7.48 m、MHE 降至 9.63°；
  - 相比基线，Recall@1 提升约 10%，LSR@15 提升约 60%。
- 联合航向估计使纯视觉端到端导航成为可能：
  - UAV 视角下导航 SR@20 约 50%，卫星视角约 62.5%；
  - 在典型复杂路线中，仅本文方法能在 45 步内到达最终航点。
- 数据规模达到约 60%（约 54k）后性能逐渐饱和。
- 增加城市多样性不会导致性能下降，四城市训练整体略优于单城市，说明模型对多城市环境具有较好泛化能力。
- 天气增强提升跨天气鲁棒性，其中光照增强收益最明显，有助于缩小 UAV 与卫星视角的亮度差异。
- 消融表明 GLUF 贡献最大；RCE 对航向回归尤其重要；PSG 和 CA 进一步提升定位与航向成功率。
- 模型较轻量：约 66 MB，单步推理约 133.5 ms，256×256 输入下约 10.5 GFLOPs，具备近实时和常数时间扩展能力。

## 7. 优点

- **范式创新**：从“匹配到瓦片”转向连续位置与航向联合回归，突破瓦片网格密度对定位精度的限制。
- **单阶段多任务**：一个网络同时完成跨视角定位与航向估计，避免两阶段方法中定位误差向航向传播。
- **跨视角鲁棒性设计**：GLUF 结合全局与局部结构，RCE 显式注入相对空间关系，PSG 和 CA 处理重叠、错位与特征稀疏。
- **航向表示合理**：使用方向向量回归航向，缓解角度周期性问题。
- **数据集贡献**：Bearing-UAV-90K 提供多城市、连续卫星瓦片、未对齐 UAV 视角和航向标注，填补了相关基准空白。
- **导航方案完整**：Bearing-Naver 将定位与航向预测接入航点导航流程，支持预编码特征表查找。
- **实验分析较全面**：覆盖数据规模、城市多样性、天气、效率、消融和导航路线，且代码公开。

## 8. 不足与局限

- **纯视觉依赖**：未融合 IMU、GNSS、视觉里程计等传感器，长航程旋转漂移和视觉退化场景下仍有风险。
- **真实场景验证不足**：数据主要来自 Google Earth 模拟/合成视角，缺少真实无人机飞行实验和硬件闭环部署验证。

- **地图与卫星数据依赖较强**：方法仍依赖预先获取的连续卫星瓦片及其特征表；若卫星影像过期、存在云遮挡、季节差异或局部缺失，特征匹配与坐标回归可能退化。论文未系统评估卫星底图质量下降对定位和导航的影响。
- **航向估计的绝对参考仍受约束**：航向由图像内容回归，缺少 IMU/磁力计等外部参考；在纹理重复、特征稀疏或视角变化剧烈区域，航向可能出现较大偏差，且论文未充分讨论航向误差随飞行距离累积的统计特性。
- **动态与真实退化场景覆盖有限**：实验中的天气增强主要为图像级合成增强，未涵盖真实雨雪雾、运动模糊、光照突变、遮挡、移动物体和不同飞行高度/速度等复杂因素；真实无人机视角的畸变、振动和曝光变化也可能影响泛化。
- **导航实验规模与公平性有限**：导航仅在 8 条路线和较少城市组合上验证，路线长度与场景复杂度相对有限；基线方法多数不具备航向估计分支，导航对比存在能力不对等，且未与“定位+独立航向估计”的两阶段强基线进行充分比较。
- **基准数据集仍属模拟/合成性质**：Bearing-UAV-90K 虽提供多城市、连续瓦片和航向标注，但 UAV 视角来自 Google Earth 3D 模拟，与真实机载相机在传感器噪声、几何畸变和地物动态方面存在差距；数据许可、长期维护和跨区域泛化也需进一步验证。
- **消融与理论分析深度有限**：消融主要验证模块有无，缺少对 GLUF 聚类数 K、RCE 编码维度、PSG/CA 权重、损失权重等超参数的敏感性分析；对跨视角注意力是否真正学习到几何对应关系、相似度引导坐标失效条件等机理性分析较少。
- **效率与部署评估不完整**：虽报告模型大小、GFLOPs 和单步推理时间，但未给出完整导航流程中的特征表构建时间、地图存储随规模增长的实际曲线、端到端功耗和嵌入式平台部署表现；训练算力预算和总训练时长也未明确。
- **任务边界与安全机制不足**：论文聚焦纯视觉位置-航向回归与航点导航，未讨论定位置信度估计、失败检测、回退策略和多传感器融合机制；在安全关键场景中，缺少不确定性量化和异常处理会限制实际部署。

## 9. 可进一步改进的方向

- 引入轻量 IMU、视觉里程计或高度计进行松耦合/紧耦合融合，以抑制长航程航向漂移并提升退化场景鲁棒性。
- 增加真实无人机飞行数据集与硬件在环/实飞闭环验证，覆盖不同高度、速度、光照、天气和卫星底图质量条件。
- 设计定位置信度与航向不确定性输出，结合失败检测和重定位机制，提高导航安全性。
- 对关键超参数和模块机理进行更系统的敏感性分析与可解释性研究。
- 扩展导航评测协议，加入更强两阶段基线、更多路线和更长航程，并报告误差累积与恢复能力。

## 10. 总体评价

Bearing-UAV 的核心贡献在于将跨视角地理定位从离散瓦片匹配推进到连续位置与航向联合回归，并通过 GLUF、RCE、PSG 和 CA 等模块处理航拍-卫星视图间的未对齐、部分重叠和特征稀疏问题。Bearing-UAV-90K 基准和 Bearing-Naver 导航方案增强了论文的系统完整性。实验表明该方法在定位精度、航向估计、导航成功率和模型轻量化方面具有明显优势，消融与多因素分析也较充分。其主要局限在于真实场景验证不足、对卫星底图和纯视觉输入的依赖较强，以及导航对比的公平性和动态退化场景覆盖仍有提升空间。总体而言，论文方法具有较强创新性和工程潜力，但距离安全关键场景下的可靠部署仍需多传感器融合与真实环境验证。

（完）
