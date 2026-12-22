---
title: "Energy-GS: Image Energy-guided Pose Alignment Gaussian Splatting with redesigned pose gradient flow"
title_zh: Energy-GS：图像能量引导的位姿对齐高斯溅射与重设计的位姿梯度流
authors: "Gao, Yu, Su, Lutong, Huang, Ruixiang, Jiang, Tianji, Tang, Jiadong, Yue, Yufeng, Yang, Yi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Gao_Energy-GS_Image_Energy-guided_Pose_Alignment_Gaussian_Splatting_with_redesigned_pose_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 6.0
evidence: 仅用RGB联合进行位姿估计与高斯溅射重建
tldr: 针对高斯溅射中相机位姿难以获取、联合优化依赖额外正则项或空间先验的问题，本文提出Energy-GS，仅用RGB图像联合优化场景表示与相机位姿，通过图像能量引导位姿对齐并重新设计位姿梯度流以改善收敛。实验表明该方法在无需先验与正则的条件下获得更准确的位姿估计与重建质量，为无位姿输入的高斯溅射重建提供了可行路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-energy-gs-image-energy-guided-pose-alignment-gaussian-splatting-with-redesigned-pose-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 6874, \"height\": 4347}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-energy-gs-image-energy-guided-pose-alignment-gaussian-splatting-with-redesigned-pose-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 2892, \"height\": 1082}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-energy-gs-image-energy-guided-pose-alignment-gaussian-splatting-with-redesigned-pose-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 5863, \"height\": 2033}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-energy-gs-image-energy-guided-pose-alignment-gaussian-splatting-with-redesigned-pose-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 5792, \"height\": 1521}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-energy-gs-image-energy-guided-pose-alignment-gaussian-splatting-with-redesigned-pose-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 6878, \"height\": 5344}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-energy-gs-image-energy-guided-pose-alignment-gaussian-splatting-with-redesigned-pose-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 6877, \"height\": 1010}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-energy-gs-image-energy-guided-pose-alignment-gaussian-splatting-with-redesigned-pose-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 2146, \"height\": 836}]"
motivation: 高斯溅射的高质量场景表示依赖准确相机位姿，而真实场景中位姿难获取，3DGS联合优化又常需额外正则或空间先验。
method: 提出Energy-GS位姿感知框架，仅用RGB图像联合优化场景表示与相机位姿，利用图像能量引导位姿对齐并重设计位姿梯度流。
result: 实验表明该方法摆脱了对额外正则和空间先验的依赖，取得更准确的相机位姿与更高质量的重建结果。
conclusion: 为无先验条件下高斯溅射与相机位姿的联合优化提供了简洁有效的解决方案。
---

## Abstract
High-quality 3D scene representation in radiance fields relies on accurate camera poses which are often difficult to acquire in real-world scenarios. An effective solution is to use RGB images for the joint optimization of radiance fields and camera poses, an approach that has been well explored in NeRF series methods. However, unlike NeRF, joint optimization in 3D Gaussian Splatting (3DGS) often requires additional regularization or prior spatial knowledge to reach comparable performance. To eliminate these dependencies, we introduce Energy-GS, a pose-aware Gaussian splatting framework that jointly optimizes scene representation and camera poses using only RGB images. We observe that pose gradients in joint optimization are unstable due to the point-based rendering mechanism. Furthermore, unlike NeRF's spatial sampling framework that enables coarse-to-fine pose alignment, rasterization-based 3DGS lacks controllable sampling and thus cannot support progressive pose refinement. To address these challenges, we redesign the optimization strategy of Gaussian primitives and introduce an image-energy-guided constraint that encourages progressive alignment of camera poses. Experiments on both synthetic and real-world datasets show that Energy-GS can effectively optimize the scene reconstruction and resolve camera pose misalignment at the same time. Benefiting from reliance on only RGB images, we believe this work provides promising insights for visual localization and dense mapping applications such as SLAM. The Code is available at \href https://github.com/SkylerGao/ENGS https://github.com/SkylerGao/ENGS

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：NeRF 与 3D Gaussian Splatting（3DGS）的高质量三维重建都依赖准确相机位姿，但真实场景中位姿往往难以获得；COLMAP 等 SfM 在稀疏视角、大基线变化下容易失败。
- **核心问题**：NeRF 领域已较充分地探索了“仅用 RGB 图像联合优化场景表示与相机位姿”，但 3DGS 的联合位姿优化仍不成熟，现有方法常依赖额外正则、深度/特征对应、序列输入或稠密立体先验（如 ISplat、NopoSplat、CF-GS、PCR-GS、3R-GS、GS-CPR）。
- **论文目标**：提出 **Energy-GS**，仅使用 RGB 图像联合优化 3DGS 场景表示与相机位姿，摆脱额外先验和正则依赖。
- **两大挑战**：
  - 3DGS 采用点基渲染，高斯基元的位置和数量在训练中动态变化，导致位姿梯度不稳定、不连续。
  - 3DGS 的光栅化缺乏 NeRF 式空间采样/位置编码机制，无法直接实现由粗到细的渐进位姿对齐，直接对全 RGB 图像做光度对齐易陷入局部最优。
- **整体含义**：为无额外先验条件下的 3DGS 位姿联合优化提供简洁路径，对视觉定位、稠密建图、SLAM 等应用有潜在价值。

## 2. 方法论

### 2.1 总体框架

- 从**不准确初始相机位姿**和**随机初始化高斯基元**出发，将相机位姿参数化为可学习变量，与高斯场景表示联合优化。
- 相比原始 3DGS，主要引入两项修改：
  - 重设计高斯基元优化策略，稳定相机位姿梯度流。
  - 引入图像能量引导的渐进对齐策略，避免局部最优。
- 最终通过预测图像与目标能量图像之间的光度损失，同时监督位姿细化和场景重建。

### 2.2 重设计位姿梯度流

- **问题分析**：NeRF 通过全局 MLP 表示场景，可学习参数数量和结构相对固定；3DGS 的高斯集合会因致密化、剪枝、位置更新等不断变化，导致不同迭代中参与位姿梯度计算的高斯基元集合不一致，位姿梯度波动。
- **固定高斯位置与数量**：在位姿对齐阶段，将高斯基元位置设为不可学习，不进行分裂/克隆，使参与优化的基元集合更稳定。
- **处理 3σ 原则带来的集合变化**：原始 3DGS 中，投影半径小于 3σ 的高斯才参与渲染；σ 变化会动态改变贡献集合。Energy-GS 固定用于投影回真值信号的标准差，同时渲染时仍允许其学习；通过固定位置并让部分基元同时贡献重叠信号区域，增强跨视图信息共享，稳定对齐。
- **1D 信号对齐降维验证**：构造 \(s(x)=H(x+T;g)\) 任务，联合优化可学习信号 \(H\) 与平移 \(T\)，表明致密化和可学习位置会妨碍对齐，而冻结基元并共享信息更有利于可靠对齐。
- **延迟致密化**：早期位姿优化阶段不执行致密化；当位姿趋于稳定、真值图像能量水平超过阈值 \(L\) 后重新激活。激活步定义为 \(s=\min\{\text{step}\mid l_v(\text{step})>L\}\)。虽然位置不更新，但仍计算位置反向梯度以正确执行克隆/分裂。

### 2.3 图像能量引导的渐进对齐

- **动机**：模拟 NeRF 中由低频到高频的粗到细对齐，但 3DGS 光栅化没有空间采样机制，因此改为对真值图像做能量分解。
- **SVD 能量分解**：对图像 \(I=U\Sigma V^T\)，总能量为 \(E=\sum_i \sigma_i^2\)；能量级别 \(l_v\) 对应能量图像 \(I_E=\sum_{i=0}^{l_v}u_i\sigma_i v_i^T\)，即保留前 \(l_v\) 个奇异分量。
- **能量控制策略**：对不同能量分量施加平滑掩码，并随优化进度逐渐提高能量级别；掩码后的目标图像可写为
  \[
  I_E(\alpha)=(\omega(\alpha)\cdot U_{l_v})(\omega(\alpha)\cdot \Sigma_{l_v})(\omega(\alpha)\cdot V_{l_v}^T)
  \]
  其中 \(\alpha\in[0,T]\) 随优化推进，权重 \(\omega(\alpha)\) 按对数形式调度。
- **保留基础分量**：\(l_v=1\) 包含基础亮度与纹理分布，渐进学习该分量会引起位姿显著波动，因此对 \(l_v=1\) 的奇异值及左右奇异向量完整保留，掩码策略仅用于 \(l_v>1\)。
- **作用**：让 3DGS 先学习低能量、粗粒度信息，再逐步引入高频细节，从而平滑位姿对齐并缓解“多壳”局部最优现象。

## 3. 实验设计

- **数据集**：
  - 合成数据集：NeRF Synthetic 类场景，主表展示 chair、ficus、hotdog、lego 等。
  - 真实数据集：Mip-NeRF 360，主表展示 bicycle、counter、garden、stump 等。
  - 对初始相机位姿随机加噪；同一场景下所有方法使用相同随机噪声。
- **评价指标**：
  - 渲染质量：PSNR↑、SSIM↑、LPIPS↓。
  - 位姿估计：旋转误差 Rotation(°)↓、绝对轨迹误差 ATE(m)↓。
- **对比方法**：BARF、SC-NeRF、CF-GS、3R-GS，以及加入相机位姿梯度的原始 3DGS；均使用作者公开实现并保持默认超参数。
- **消融实验**：
  - 在合成场景（文中称 ship 场景）上逐步加入“重设计梯度流”和“能量控制”模块，报告 PSNR、SSIM、LPIPS、旋转误差和 ATE。
  - 另设 1D 信号对齐任务，对比原始、重设计、原始+能量、重设计+能量等策略。
  - 提供多组定性可视化，包括位姿优化前后对比、消融结果和“多壳”现象分析。

## 4. 资源与算力

- 文中说明所有实验在 **NVIDIA RTX 4090 GPU（24 GB 显存）** 上完成，使用 **PyTorch 2.6.0**。
- 训练迭代数：合成数据集 50,000 次，Mip-NeRF 360 数据集 100,000 次；能量阈值 \(L\) 分别设为 20 和 50。
- **未明确说明**：GPU 具体数量、总训练时长、单场景耗时、显存占用等；论文未给出完整计算成本统计。

## 5. 实验数量与充分性

- **实验数量**：
  - 主定量实验覆盖 8 个场景、6 种方法，同时报告渲染 3 项指标和位姿 2 项指标。
  - 消融实验包含 3 组模块配置；1D 信号任务包含多组策略对比；另有多组定性可视化。
- **充分性**：
  - 覆盖合成与真实场景，兼顾渲染质量和位姿精度，且同时进行模块消融和降维机理解释，整体设计较完整。
  - 但主表只展示部分场景，完整结果在补充材料；消融主要在单一场景完成；未报告多次运行方差或显著性检验。
- **客观性与公平性**：
  - 同一场景使用相同初始位姿噪声，对比方法使用官方开源实现和默认超参，基本公平。
  - 但未针对各基线单独调参；部分对比方法依赖序列、深度或特征先验，与“仅 RGB”设定不完全同条件；也未与更多近期无位姿 3DGS 方法（如 ISplat、NopoSplat、PCR-GS、GS-CPR、TrackGS、ZeroGS 等）直接比较。

## 6. 主要结论与发现

- 仅用 RGB 图像可以联合优化 3DGS 场景表示与相机位姿，并有效纠正初始位姿偏差。
- 固定高斯位置/数量、重设计 3σ 贡献集合和延迟致密化，可显著稳定位姿梯度流。
- 图像能量引导的渐进对齐能缓解直接全 RGB 光度对齐导致的局部最优和“多壳”现象。
- 合成数据集上，Energy-GS 的位姿估计在多数场景达到最佳，渲染质量与 BARF 可比；真实 Mip-NeRF 360 上，渲染和位姿结果与 3R-GS 总体相当，并优于多数其他基线。
- 消融显示两模块均有效，能量控制带来的提升尤为明显：PSNR 从 12.38 提升至 24.12，旋转误差从 7.087° 降至 1.065°。

## 7. 优点

- **仅依赖 RGB**：无需深度、特征对应、序列约束或稠密立体先验

，方法设定简洁、通用性较好，可迁移至多种 3DGS 流水线。
- **机理解释较深入**：从高斯基元集合动态变化、3σ 投影准则、致密化时机三个层面分析位姿梯度不稳定来源，并用 1D 信号对齐的降维任务加以验证，理论与实验互相印证。
- **无需额外网络或先验模块**：不引入深度估计网络、特征匹配模块或序列假设，改动集中在优化策略与目标图像调度上，工程实现成本较低。
- **渐进式目标设计巧妙**：利用 SVD 能量分解构造由粗到细的监督信号，弥补了 3DGS 光栅化缺乏空间采样/位置编码的先天不足，是面向点基渲染器的针对性设计。
- **延迟致密化策略合理**：既避免了早期位姿不稳定时新增高斯基元带来的梯度噪声，又保留了后期场景细节恢复能力，兼顾稳定性与重建质量。
- **实验维度较全**：同时报告渲染质量与位姿精度，涵盖合成与真实场景，并配有定性可视化与“多壳”现象分析，便于直观理解方法效果。

## 8. 局限与改进方向

- **对初始位姿的依赖仍存在**：方法从“不准确初始位姿”出发，但未系统讨论初始误差多大时会失效；当初始旋转/平移偏差较大时，低能量分量是否仍能引导到正确吸引域缺乏边界分析。
- **超参数敏感性未充分探讨**：能量阈值 \(L\)（合成 20、真实 50）、能量调度函数 \(\omega(\alpha)\) 的对数形式、致密化激活时机等均为关键超参，论文未给出敏感性曲线或自适应设定方案。
- **对比基线覆盖不全**：未与 ISplat、NopoSplat、PCR-GS、GS-CPR、TrackGS、ZeroGS 等近期无位姿 3DGS 方法直接比较；且部分基线使用了序列、深度或特征先验，与“仅 RGB”设定并非完全同条件，结论的横向可比性受限。
- **场景规模与尺度受限**：Mip-NeRF 360 属中小规模场景，方法在城市场景、大范围室外场景或存在动态物体的场景中的可扩展性未验证；同时未报告显存占用与单场景耗时，难以评估相对基线的计算代价。
- **消融实验场景单一**：模块消融主要在 ship 单一场景上完成，缺少跨场景统计；也未报告多次随机种子运行的均值与方差，结果稳健性证据不足。
- **位姿表示较简单**：仅优化相机外参（旋转、平移），未讨论内参未知、畸变、卷帘快门等更实际的退化情形。
- **理论分析偏定性**：关于“固定位置与 3σ 集合可稳定梯度”的论证主要依赖 1D 玩具实验与直觉分析，缺少对位姿梯度方差或收敛性的形式化刻画。
- **可改进方向**：可引入自适应能量阈值（依据当前位姿残差或渲染损失动态调整）、与轻量级几何先验（如单目深度一致性）结合以扩展到大基线场景、在更多场景上做统计显著性检验，并补充计算成本与显存对比。

## 9. 潜在影响与应用价值

- **方法层面**：为点基渲染器（3DGS 及其变体）的位姿联合优化提供了“稳定梯度流 + 渐进目标”这一可复用的设计范式，其中“冻结基元位置以稳定梯度”“对目标图像做能量分解实现粗到细”两点对其他可微渲染管线（如 2DGS、Mip-Splatting）具有迁移潜力。
- **应用层面**：仅需 RGB 图像即可完成位姿细化与场景重建，适用于视觉定位（重定位、位姿精化）、无位姿标定的稠密建图、SLAM 前端/后端初始化、以及众包采集图像的场景重建等对采集条件要求较低的任务。
- **工程层面**：不依赖额外网络与先验模块，易于集成到现有 3DGS 训练框架中，作为位姿精化模块使用。

## 10. 总结性评价

Energy-GS 针对“仅用 RGB 联合优化 3DGS 与相机位姿”这一尚未充分解决的问题，指出现有 3DGS 位姿梯度不稳定与缺乏粗到细对齐机制两大症结，并给出简洁对应的两项设计：固定高斯基元位置/数量、重设计 3σ 贡献集合并延迟致密化以稳定位姿梯度；以及基于 SVD 能量分解的图像能量渐进对齐以缓解局部最优与“多壳”现象。实验在合成与真实数据集上验证了其在位姿精度和渲染质量上的有效性，消融实验显示能量控制模块贡献显著。论文的机理解释较深入、方法简洁通用，但在基线覆盖、场景多样性、超参敏感性、统计显著性与计算成本报告方面仍有提升空间，整体属于问题定位清晰、方案针对性强的增量式方法贡献。

（完）
