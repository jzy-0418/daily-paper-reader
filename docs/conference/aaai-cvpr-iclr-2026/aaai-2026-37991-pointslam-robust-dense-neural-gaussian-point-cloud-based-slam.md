---
title: "PointSLAM++: Robust Dense Neural Gaussian Point Cloud-based SLAM"
title_zh: PointSLAM++：稳健的稠密神经高斯点云SLAM
authors: "Xu Wang, Boyao Han, Xiaojun Chen, Ying Liu, Ruihui Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37991/41953"
tags: ["query:dgs-slam"]
score: 10.0
evidence: 基于神经高斯基元的RGB-D SLAM系统，兼顾建图与位姿优化
tldr: 现有SLAM方法在深度噪声下难以保持结构一致性与稳健位姿估计。本文提出PointSLAM++，一种基于分层约束神经高斯表示的RGB-D SLAM系统，通过渐进式位姿优化抑制深度传感器噪声，并用动态神经表示图按局部几何复杂度调整高斯节点分布。实验表明该方法显著提升定位精度并保持实时重建，为机器人导航与增强现实提供了高质量高斯场景建图方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有SLAM在深度噪声下难以维持结构一致性与稳健位姿估计，影响实时三维重建质量。
method: 提出分层约束的神经高斯表示生成高斯基元建图，并结合渐进式位姿优化与动态神经表示图。
result: 该方法在深度噪声场景下显著提升定位精度，并保持结构一致的高斯点云地图。
conclusion: PointSLAM++为鲁棒稠密高斯SLAM提供了可实时运行的建图与定位方案。
---

## Abstract
Real-time 3D reconstruction is crucial for robotics and augmented reality, yet current simultaneous localization and mapping(SLAM) approaches often struggle to maintain structural consistency and robust pose estimation in the presence of depth noise. This work introduces PointSLAM++, a novel RGB-D SLAM system that leverages a hierarchically constrained neural Gaussian representation to preserve structural relationships while generating Gaussian primitives for scene mapping. It also employs progressive pose optimization to mitigate depth sensor noise, significantly enhancing localization accuracy. Furthermore, it utilizes a dynamic neural representation graph that adjusts the distribution of Gaussian nodes based on local geometric complexity, enabling the map to adapt to intricate scene details in real time. This combination yields high-precision 3D mapping and photorealistic scene rendering. Experimental results show PointSLAM++ outperforms existing 3DGS-based SLAM methods in reconstruction accuracy and rendering quality, demonstrating its advantages for large-scale AR and robotics.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：实时三维重建对机器人、VR/AR 至关重要。传统 RGB-D SLAM（特征/体素/TSDF）跟踪稳定但细节粗糙；NeRF 类隐式 SLAM 重建精细但计算量大、尺度受限；3DGS-SLAM 兼具点云效率与神经渲染保真度，成为新方向。
- **核心问题**：现有 3DGS-SLAM 存在三类痛点：
  1. **过度依赖精确深度**：深度噪声、缺失或遮挡会导致跟踪与重建精度下降；
  2. **高斯球过拟合与冗余**：对每个训练视角拟合高斯，忽略局部几何结构，限制大场景扩展；
  3. **视角依赖建模弱**：视角相关效果被烘焙进单一高斯参数，跨视角插值与光照变化鲁棒性不足。
- **整体含义**：论文提出 **PointSLAM++**，一种 RGB-D SLAM 系统，通过**渐进式位姿优化**抑制深度噪声，通过**分层约束神经高斯表示**保持结构一致性并自适应细节，通过**视角相关环境补偿**提升跨视角渲染质量，目标是实现稳健定位与高保真建图/渲染。

## 2. 方法论

### 2.1 渐进式位姿优化（PPO）

- **GICP 粗配准**：以前后帧局部点云做广义迭代最近点，最小化对应点距离，得到初始位姿 \(T\in SE(3)\)。
- **ORB 特征增强配准**：提取多尺度 ORB 特征并结合深度形成局部点云，以 GICP 位姿初始化，通过点到面约束配准到全局地图，降低深度噪声导致的 GICP 误匹配。
- **Bundle Adjustment 精化**：在 \(SE(3)\) 流形上参数化位姿，联合优化相机位姿与三维路标，最小化鲁棒重投影误差；采用 Huber 核、深度先验和 Levenberg-Marquardt 求解，首帧锚定以消除尺度歧义。
- **重定位恢复**：高速运动、低纹理或动态干扰导致跟踪失败时，通过全局特征匹配建立对应集，使用 PnP+RANSAC 求初始位姿，再以同一鲁棒重投影目标非线性优化；内点率超过阈值时确认重定位成功。

### 2.2 分层神经高斯表示

- **地图初始化**：不用 COLMAP 稀疏点云，而是用 SLAM 跟踪中稳定的 ORB 特征点云加深度数据增量初始化地图。
- **锚点表示**：每个神经高斯锚点表示为  
  \(N_v=(p_v,f_v,l_v,O_v)\)，其中 \(p_v\) 为体素中心位置，\(f_v\in\mathbb{R}^{32}\) 为局部上下文特征，\(l_v\in\mathbb{R}^3\) 为缩放因子，\(O_v\in\mathbb{R}^{k\times3}\) 为可学习偏移。
- **高斯生成**：每个锚点通过 MLP \(F_a\) 生成 \(K\) 个神经高斯，属性包括位置 \(\mu\)、不透明度 \(\alpha\)、四元数 \(q\)、缩放 \(s\)、颜色 \(c\)；位置由锚点中心加偏移与缩放得到：\(\mu=x_v+O\cdot l_v\)。MLP 输入包含锚点特征、相对视距与视向。
- **分层锚点优化**：
  - **主锚点**：由 ORB 特征生成，稳定、不可分裂/删除，使用较小学习率；
  - **次锚点**：由深度数据和更小体素生成，用于补充低纹理区域细节；
  - 通过体素化神经高斯点并计算平均梯度 \(\nabla g\)：若 \(\nabla g>\tau_g\) 且体素无锚点，则部署次锚点；若已有次锚点，则逐步减半其不透明度直至剔除。该机制按局部几何复杂度自适应调整高斯节点分布。
- **视角相关环境补偿**：将归一化相机视向 \(v\) 与锚点外观特征 \(\hat f_a\) 通过 MLP 嵌入为 \(f'_a=\mathrm{Embed}(\hat f_a,v)\)，作为上下文特征初值，以补偿视角变化和光照/反射差异。

### 2.3 SLAM 系统流程

- **跟踪**：GICP 粗估位姿，ORB 点云约束与重投影误差精化。
- **高斯致密化**：当前帧为关键帧时，根据 ORB 特征及深度添加新锚点。
- **地图更新**：关键帧时优化当前及重叠历史关键帧的 RGB/深度误差；非关键帧随机选历史关键帧优化。
- **关键帧选择**：基于几何一致性，当前帧与地图平均点云距离超阈值或内点过少时选为新关键帧；新高斯仅添加到非重叠区域以减缓误差累积。
- **损失函数**：颜色 L1、D-SSIM、深度 L1，并加入尺度正则引导高斯椭球趋于各向同性。

## 3. 实验设计

- **数据集/场景**：
  - **Replica**：高精度合成 RGB-D，用于基础验证；
  - **TUM-RGBD**：真实场景，含运动模糊、深度噪声和不完整深度，使用 `fr1/desk`、`fr2/xyz`、`fr3/office`；
  - **ScanNet++**：大规模室内场景，视角间隔大、纹理稀疏、深度误差较大，用于测试鲁棒性。
- **评价指标**：渲染质量 PSNR↑、SSIM↑、LPIPS↓；跟踪精度 ATE RMSE↓；效率指标包括建图时间、跟踪时间、FPS、GPU 显存。
- **对比方法**：NICE-SLAM、Point-SLAM、SplaTAM、MonoGS、Photo-SLAM、GS-ICP SLAM。作者称使用各方法官方代码复现；ScanNet++ 上将所有方法的地图更新频率加倍以保证公平。
- **实验组成**：
  - 表1：Replica 与 ScanNet++ 的渲染和 ATE 对比；
  - 表2：TUM-RGBD 渲染性能；
  - 表3：TUM-RGBD 跟踪 ATE；
  - 表4：ScanNet++ 效率与显存；
  - 表5：TUM-RGBD 消融实验；
  - 图5：Replica、TUM、ScanNet++ 定性渲染对比；图3 展示 GICP 误匹配问题。

## 4. 资源与算力

- 实验平台：**Intel Xeon Silver 4314 CPU + Nvidia RTX 3090 GPU**；文中未明确 GPU 数量，通常理解为单卡配置。
- 软件：Python/PyTorch，跟踪与建图均用 Python 实现。
- 运行开销：ScanNet++ 上建图 8m13s、跟踪 1m00s、FPS 3.33、GPU 显存 10.11 GB。
- **未明确说明**：训练/优化总时长、迭代次数、随机种子、重复实验次数及方差。论文仅报告运行时与显存，未给出完整算力预算。

## 5. 实验数量与充分性

- 共约 **5 组定量表格 + 定性对比图**，覆盖 3 个数据集、6 个基线方法，包含渲染、跟踪、效率和消融四类评价。
- **充分性中等偏上**：跨合成/真实/大规模数据集，基线较新且含官方代码复现；ScanNet++ 统一加倍更新频率，体现一定公平性。
- **不足**：
  - Replica 和 ScanNet++ 表1主要给聚合结果，缺少逐场景细分；TUM 仅 3 个序列；
  - 消融仅在 TUM 聚合结果上报告，未分别验证分层锚点、重定位模块、次锚点梯度阈值等；
  - “w/o NeuGS&VDC”将两个模块合并去除，缺少单独去除 NeuGS 的变体；
  - 未报告多次运行误差条/置信区间；
  - 表1中 Point-SLAM 的 Replica PSNR=5.17 与其余结果差异极大，疑似录入或 OCR 问题，需核实；
  - 表4的 FPS 与时间指标口径不够清晰，且建图时间 Ours 明显慢于 GS-ICP SLAM。

## 6. 主要结论与发现

- **渲染质量**：Replica 上 PSNR 39.46、SSIM 0.979、LPIPS 0.027，均为最佳；ScanNet++ 上 PSNR 26.51、SSIM 0.905、LPIPS 0.148，显著优于对比方法；TUM 平均 PSNR 26.16、LPIPS 0.106 最佳，但 SSIM 0.885 略低于 SplaTAM 的 0.897。
- **跟踪精度**：TUM 平均 ATE 1.08 cm 最佳；ScanNet++ ATE 6.73 cm，远优于 SplaTAM/MonoGS/GS-ICP SLAM，并在其他方法失败时保持定位；Replica ATE 0.19 cm，略逊于 GS-ICP SLAM 的 0.16 cm，但作者称与 GS-ICP 可比。
- **消融结论**：去除 PPO 后 ATE 从 1.08 cm 恶化至 17.33 cm，说明渐进位姿优化对抑制深度噪声至关重要；去除 NeuGS 与 VDC 后 PSNR 降至 24.06、ATE 升至 2.32；仅去除 VDC 后 PSNR 降至 25.36、ATE 1.10，说明视角相关补偿主要提升渲染一致性。
- **效率**：相较 SplaTAM/MonoGS 大幅提速，FPS 3.33 为表中最高，但建图时间仍高于 GS-ICP SLAM。

## 7. 优点

- **位姿优化链条完整**：GICP 粗配准 + ORB 特征点到面配准 + BA 精化 + PnP/RANSAC 重定位，形成多层鲁棒位姿估计，针对深度噪声和跟踪失败设计明确。
- **分层锚点设计有针对性**：主锚点保持 ORB 结构稳定，次锚点按体素梯度自适应增删，兼顾 SLAM 地图稳定性与细节表达，避免直接大规模修改共享地图影响跟踪。
- **视角相关建模**：将视向与外观特征嵌入 MLP，显式补偿光照/反射变化，优于单一高斯参数烘焙。
- **实验覆盖较广**：合成、真实噪声、大规模稀疏视角三类数据，对比多种 NeRF/3DGS SLAM 基线，并报告效率/显存。
- **定性结果直观**：在 MonoGS 失败场景下仍保持定位与高质量重建，展示鲁棒性。

## 8. 不足与局限

- **实时性表述需谨慎**：论文称实时，但 ScanNet++ 上 FPS 3.33、建图 8m13s，远低于常见 30 FPS；作者也承认计算成本增加，未来需提升效率以部署到

边缘或移动设备。  
- **对 RGB-D 输入的依赖仍然存在**：系统整体仍以深度图为重要输入，虽然 PPO 通过 ORB 点云与重投影约束缓解深度噪声，但对深度缺失、严重遮挡或纯 RGB 场景的适应性尚未系统评估。  
- **重定位模块缺乏独立实验验证**：论文描述了 PnP+RANSAC 与鲁棒重投影优化流程，但未在表中单独报告重定位成功率、恢复时间或失败案例，难以判断其在高速运动、低纹理和动态干扰下的实际贡献。  
- **动态场景与长期运行未覆盖**：TUM 和 ScanNet++ 仍以静态室内场景为主，未评估动态物体、光照突变、长时间漂移和地图老化问题；对于实际机器人长期部署而言，这些因素可能显著影响跟踪与建图稳定性。  
- **大场景扩展性仍有限**：ScanNet++ 上显存约 10.11 GB、FPS 3.33，说明当前分层锚点机制虽能控制冗余，但尚未达到轻量级实时 SLAM 的资源水平；更大规模、多房间或室外场景的可扩展性仍需验证。  
- **视角相关建模较简化**：环境补偿仅以归一化视向与锚点外观特征嵌入 MLP，未显式分离曝光、白平衡、镜面反射和光照方向，跨视角一致性提升可能受场景材质限制。  
- **消融实验不够细粒度**：缺少对主/次锚点比例、梯度阈值 \(\tau_g\)、尺度正则权重、重定位阈值、关键帧选择阈值等超参数的敏感性分析；也未单独报告“仅去除 NeuGS”或“仅去除重定位”的变体。  
- **公平性与可复现性细节不足**：虽称使用官方代码复现并统一 ScanNet++ 更新频率，但未给出各基线的训练迭代数、分辨率、关键帧策略和硬件占用细节；未报告多次运行方差，表1中个别异常数值也需作者核实。  
- **效率指标口径需进一步说明**：FPS、建图时间与跟踪时间的统计范围（是否含初始化、是否含高斯优化、是否按关键帧平均）不够清晰；与 GS-ICP SLAM 相比建图时间仍偏长，说明精度提升伴随明显计算代价。  

## 9. 总体评价与适用边界

PointSLAM++ 的主要贡献在于把**稳健位姿估计**与**分层神经高斯建图**较完整地结合起来：PPO 通过 GICP、ORB 点到面约束、BA 与重定位形成多级位姿优化链，对深度噪声和跟踪失败具有针对性；NeuGS 通过主/次锚点和梯度驱动增删，在保持 SLAM 地图结构稳定性的同时补充局部细节；VDC 则以视向嵌入改善跨视角渲染一致性。实验覆盖 Replica、TUM-RGBD 和 ScanNet++，在渲染质量与跟踪精度上整体优于多种 NeRF/3DGS SLAM 基线，尤其在大规模稀疏视角场景中表现出较强鲁棒性。

但其适用边界也较明确：当前系统仍依赖 RGB-D 输入，实时性距离常规机器人 SLAM 要求有差距，动态与长期场景未充分验证，消融和统计显著性报告不够完整。因此，该工作更适合被理解为**面向高保真室内重建与稳健定位的 RGB-D 3DGS-SLAM 方案**，而非已经可直接部署于低算力移动平台的实时系统。未来若能在锚点剪枝、增量优化调度、动态物体处理和无深度输入适应性上进一步改进，其工程价值会更强。

（完）
