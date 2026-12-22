---
title: "TokenSplat: Token-aligned 3D Gaussian Splatting for Feed-forward Pose-free Reconstruction"
title_zh: TokenSplat：面向前馈免位姿重建的Token对齐3D高斯溅射
authors: "Li, Yihui, Lv, Chengxin, Tang, Zichen, Yang, Hongyu, Huang, Di"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TokenSplat_Token-aligned_3D_Gaussian_Splatting_for_Feed-forward_Pose-free_Reconstruction_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 7.0
evidence: 从无位姿多视角图像联合进行3D高斯重建与相机位姿估计
tldr: 从无位姿多视角图像同时恢复三维结构与相机位姿是重建与定位的关键难题。本文提出前馈框架TokenSplat，设计Token对齐的高斯预测模块，在特征空间直接对齐跨视角语义对应信息，结合多尺度上下文特征实现长程跨视角推理并减少重叠高斯的冗余；同时引入可学习相机Token与非对称双流解码器以分离视点线索与场景语义。实验表明该方法在重建质量与位姿鲁棒性上均优于现有方案，为免位姿高斯重建提供新范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-tokensplat-token-aligned-3d-gaussian-splatting-for-feed-forward-pose-free-reconstruction-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1800, \"height\": 617}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-tokensplat-token-aligned-3d-gaussian-splatting-for-feed-forward-pose-free-reconstruction-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 7, \"index\": 2, \"width\": 6343, \"height\": 4292}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-tokensplat-token-aligned-3d-gaussian-splatting-for-feed-forward-pose-free-reconstruction-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 3145, \"height\": 827}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-tokensplat-token-aligned-3d-gaussian-splatting-for-feed-forward-pose-free-reconstruction-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 3067, \"height\": 1652}]"
motivation: 现有方法难以从无位姿多视角图像中同时稳健地恢复相机位姿与高质量3D高斯场景。
method: 提出Token对齐高斯预测模块与非对称双流解码器，在特征空间对齐跨视角信息并引入可学习相机Token。
result: 在无位姿多视角输入下实现了更鲁棒的位姿估计与更少冗余的高斯重建质量。
conclusion: 为免位姿前馈高斯重建与相机定位的联合求解提供了有效框架。
---

## Abstract
We present TokenSplat, a feed-forward framework for joint 3D Gaussian reconstruction and camera pose estimation from unposed multi-view images. At its core, TokenSplat introduces a Token-aligned Gaussian Prediction module that aligns semantically corresponding information across views directly in the feature space.Guided by coarse token positions and fusion confidence, it aggregates multi-scale contextual features to enable long-range cross-view reasoning and reduce redundancy from overlapping Gaussians.To further enhance pose robustness and disentangle viewpoint cues from scene semantics, TokenSplat employs learnable camera tokens and an Asymmetric Dual-Flow Decoder (ADF-Decoder) that enforces directionally constrained communication between camera and image tokens. This maintains clean factorization within a feed-forward architecture, enabling coherent reconstruction and stable pose estimation without iterative refinement.Extensive experiments demonstrate that TokenSplat achieves higher reconstruction fidelity and novel-view synthesis quality in pose-free settings, and significantly improves pose estimation accuracy compared to prior pose-free methods.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：3D Gaussian Splatting（3DGS）在高质量新视角合成中效率高，但多数方法依赖逐场景优化，泛化性和可扩展性有限；前馈式 3DGS 虽可直接从图像预测高斯，却通常需要精确相机位姿。
- **核心问题**：如何从**无位姿多视角图像**中，以**单次前馈**方式联合完成 3D 高斯重建与相机位姿估计，并避免现有免位姿方法中的两类缺陷：
  - 场景内容与视点线索在特征中纠缠，位姿误差易传播到重建；
  - 像素对齐高斯预测在多视角/密集视角下产生大量重叠、冗余高斯，导致几何模糊、颜色不一致和场景碎片化。
- **整体含义**：论文提出 TokenSplat，将多视角融合从像素级/3D 高斯属性级提升到 **token 级特征空间**，并通过非对称双流解码器显式分离相机推理与场景编码，为免位姿前馈高斯重建提供统一框架。

## 2. 方法论

### 2.1 核心思想

- 输入 \(N\) 张无位姿图像 \(\{I_i\}_{i=1}^N\)，网络同时输出：
  - 规范 3D 空间中的一组 3D 高斯参数：中心、不透明度、旋转四元数、尺度、球谐系数；
  - 各视图相对于参考视图 \(I_1\) 的相机位姿 \(P_i\)。
- 整体为 Transformer 前馈架构：共享 ViT 编码器 → 参考视图 Canonical Scene Decoder + 其余视图 ADF-Decoder → 相机位姿头 + Token-aligned Gaussian Prediction 模块。
- 关键设计：
  - **Token 对齐的高斯预测**：在特征空间聚合跨视角语义对应信息，减少重叠高斯冗余；
  - **非对称双流解码器 ADF-Decoder**：方向性约束相机 token 与图像 token 的通信，解耦位姿与场景语义；
  - **一对多高斯映射**：每个融合 token 预测多个高斯，使高斯密度与像素分辨率解耦。

### 2.2 关键技术细节

- **ViT 编码器**：
  - 每张图像切 patch 后编码为图像 token；
  - 各视图独立通过权重共享 ViT，无跨视图交互；
  - 可选地将相机内参编码为额外 token，与图像 token 拼接以缓解尺度歧义。
- **Canonical Scene Decoder**：
  - 以参考视图 \(I_1\) 为规范场景表示；
  - 通过 cross-attention 聚合其他视图信息，为后续位姿与场景特征细化提供一致基准。
- **ADF-Decoder**：
  - 共 12 个 decoder block；
  - 图像 token 与相机 token 分别做 self-attention：图像 token 聚合视图内上下文；相机 token 从对应视图图像 token 中提取几何线索；
  - 图像 token 做跨视图 cross-attention，且显式排除自身视图，避免信息泄漏；用超参数 \(p_{nv}\) 限制每视图关注邻居数，以平衡上下文与计算；
  - 相机 token 的跨视图 cross-attention 同时融合其他视图的图像 token 与相机 token：将其他相机 token 复制到与图像 token 数量匹配后，与图像 token 的 K/V 相加形成交叉注意力输入；
  - 在 attention 前后对图像 token 进行相机 token 调制，稳定更新并强化位姿/场景解耦；
  - 与对称注意力不同，该设计只允许稳定化的低频位姿对齐信号回流图像 token，降低视点线索污染场景语义的风险。
- **Token Fusion 与高斯预测**：
  - Token Fusion 先为每个 token 预测粗略位置和融合置信度；
  - 按空间邻近性以分组尺寸 \(\epsilon\) 分组，并用 softmax 归一化置信度加权融合，得到合并 token；
  - 融合网络采用 DPT 类架构；
  - 高斯预测头接收 Transformer decoder 的多尺度特征，先上采样和线性投影统一通道，再通过残差融合模块由深层到浅层渐进融合；
  - 最终预测块输出位置偏移与高斯属性，每个融合 token 生成多个更密集高斯。
- **相机位姿头**：
  - 以各非参考视图的相机 token 为输入，经线性投影回归相机变换 \(P\)；
  - 参考视图作为规范坐标基准。
- **损失函数**：
  - 渲染损失：L2 + LPIPS；
  - 位姿损失：MSE + 单位对偶四元数对齐损失，联合表示旋转和平移；
  - 总损失：渲染损失 + \(\lambda_c\) 位姿损失，端到端联合训练。

## 3. 实验设计

- **数据集**：
  - ScanNet：室内真实场景，采用 FreeSplat 的训练/测试划分；
  - RealEstate10K（RE10K）：采用 NoPoSplat 的划分。
- **任务与指标**：
  - 新视角合成：PSNR、SSIM、LPIPS；
  - 相机位姿估计：ATE、RPE-t、RPE-r。
- **对比方法**：
  - 需要位姿的方法：MVSplat、FreeSplat；
  - 免位姿方法：NoPoSplat、VicaSplat、SPFSplat、AnySplat；
  - AnySplat 同时报告零样本结果与在对应数据集微调后的 AnySplat*。
- **实验设置**：
  - RE10K：4-view 与 8-view 参考设置；
  - ScanNet：3-view、10-view、28-view；28-view 用 10-view 训练模型压力测试长序列扩展性；
  - 跨数据集泛化：RE10K 训练，ScanNet 零样本测试；
  - 统一在 \(256\times256\) 分辨率下报告定量结果；
  - 实现：PyTorch，ViT-Large、patch size 16；编码器-解码器和高斯中心头用 MASt3R 权重初始化，ADF-Decoder 及其余头随机初始化。
- **消融实验**：
  - 完整模型；
  - 替换为像素对齐高斯头；
  - 替换为 AnySplat 式高斯融合；
  - 去掉 ADF-Decoder，改用标准 ViT decoder；
  - 去掉内参嵌入。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长、总训练步数或参数量等算力信息。
- 仅说明使用 PyTorch 实现、ViT-Large 主干、\(256\times256\) 分辨率，并采用 MASt3R 预训练权重初始化部分模块。
- 因此无法从论文文本判断其训练成本、推理速度或硬件需求。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 新视角合成主实验：RE10K 4/8 视角、ScanNet 跨数据集 4/8 视角；
  - ScanNet 多视角扩展：3/10/28 视角；
  - 位姿估计：RE10K 4/8 视角及 ScanNet 跨数据集 4/8 视角；
  - ScanNet 位姿多视角：3/10/28 视角；
  - 组件消融：5 组；
  - 定性结果：RE10K/ScanNet 多视角对比、跨数据集泛化、场景级全局可视化与远视角渲染。
- **充分性**：
  - 覆盖两个数据集、多个视角数量、NVS 与位姿两类任务、跨数据集泛化和主要模块消融，整体较充分；
  - 消融直接对应 Token 融合、ADF-Decoder、内参嵌入等核心设计，能支撑主要主张。
- **客观性与公平性**：
  - 遵循已有工作的数据划分和固定分辨率，基线覆盖 pose-required 与 pose-free 两类；
  - AnySplat 同时报告零样本和微调结果，比较相对透明；
  - 但未报告多次运行的均值/方差、置信区间或显著性检验；部分基线结果可能直接引用既有论文；
  - 仅两个数据集、单一 \(256\times256\) 分辨率，长序列最多 28 视角，实验覆盖仍有限。

## 6. 主要结论与发现

- TokenSplat 在免位姿设置下，NVS 质量和位姿估计精度均优于现有免位姿方法，并在密集视角下超过部分需要位姿的方法。
- RE10K 8-view 下达到 26.15 PSNR、0.858 SSIM、0.135 LPIPS，优于 NoPoSplat、VicaSplat、SPFSplat、AnySplat* 及 FreeSplat。
- ScanNet 28-view 下保持稳定：26.87 PSNR、0.859 SSIM、0.173 LPIPS，明显优于 FreeSplat、NoPoSplat、AnySplat* 等，说明 token 级特征融合对长序列冗余更鲁棒。
- 位姿估计方面，RE10K 8-view 下 ATE 0.012、RPE-t 0.019、RPE-r 0.458；ScanNet 28-view 下 ATE 0.080、RPE-t 0.075、RPE-r 0.709，均优于免位姿基线。
- 跨数据集 RE10K→ScanNet 泛化中，NVS 与位姿指标均领先，说明方法具有较强零样本迁移能力。
- 消融表明：
  - 像素对齐高斯头会降低重建与位姿性能；
  - AnySplat 式局部高斯融合优于像素头但弱于 token 级融合；
  - 去掉 ADF-Decoder 会增加位姿纠缠，RPE-r 与 LPIPS 变差；
  - 去掉内参嵌入主要影响尺度/重建质量，位姿仍具竞争力。

## 7. 优点

- **问题定位清晰**：同时针对免位姿重建中的“位姿-场景纠缠”和“像素级高斯冗余”两个核心痛点。
- **Token 级跨视角融合**：在特征空间对齐语义对应信息，而非仅在像素级或 3D 高斯属性级局部融合，有利于长程跨视角推理和减少重叠高斯。
- **一对多高斯预测**：将高斯密度与图像分辨率解耦，可生成更密集、表达力更强且结构更连贯的高斯。
- **方向性约束的双流解码**：ADF-Decoder 通过非对称信息流分离相机与场景特征，无需迭代细化即可联合估计位姿与重建。
- **端到端前馈框架**：单次前馈完成重建与位姿估计，工程上较简洁。
- **实验覆盖较全面**：包含多视角、长序列、跨数据集、NVS 与位姿双任务及组件消融；定性结果展示了全局场景一致性和远视角渲染优势。

## 8. 不足与局限

- **规范坐标与绝对位姿限制**：方法以参考视图 \(I_1\) 为规范坐标预测相对位姿，未解决全局绝对位姿、绝对尺度和真实世界坐标系对齐问题。
- **内参与尺度依赖**：内参仅作为可选嵌入，消融显示去掉后重建质量下降；对无内参、尺度歧义或变焦序列的鲁棒性未充分验证。
- **数据集与场景覆盖有限**：仅在 ScanNet 和 RE10K 上实验，主要涉及静态室内/房地产场景；未验证动态场景、无界大场景、透明/反光材质或极端光照。
- **分辨率与长序列限制**：定量结果固定在 \(256\times256\)，未报告高分辨率表现；长序列仅到 28 视角，且 28-view 使用 10-view 模型测试，更大规模扩展性仍待验证。
- **算力与效率信息缺失**：未报告 GPU 型号、数量、训练时长、推理速度、显存占用和参数量，难以评估实际部署成本。
- **超参数与鲁棒性分析不足**：token 分组尺寸 \(\epsilon\)、邻居数 \(p_{nv}\)、融合置信度机制等缺少敏感性分析；遮挡、低纹理、重复结构下融合置信度可靠性未讨论。
- **统计严谨性有限**：未报告多次运行方差或显著性检验；部分基线结果来源与训练细节不完全透明，公平性仍有一定不确定性。
- **位姿比较范围**：位姿实验仅与免位姿方法比较，未与 COLMAP/SfM 或优化式位姿估计进行系统对比，因此对“位姿精度提升”的解读应限定在免位姿前馈方法范围内。

（完）
