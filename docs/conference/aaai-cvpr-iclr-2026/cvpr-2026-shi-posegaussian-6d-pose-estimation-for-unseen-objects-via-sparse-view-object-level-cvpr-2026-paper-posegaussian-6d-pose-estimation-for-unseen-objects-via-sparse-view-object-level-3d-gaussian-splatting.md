---
title: "PoseGaussian: 6D Pose Estimation for Unseen Objects via Sparse-View Object-Level 3D Gaussian Splatting"
title_zh: PoseGaussian：基于稀疏视图对象级三维高斯溅射的未见物体六自由度位姿估计
authors: "Shi, Wubin, Gai, Shaoyan, Da, Feipeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_PoseGaussian_6D_Pose_Estimation_for_Unseen_Objects_via_Sparse-View_Object-Level_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 4.0
evidence: 基于对象级三维高斯溅射的六自由度位姿估计，与高斯位姿估计相关
tldr: 现有六自由度位姿估计方法依赖难以获取的CAD模型，而稀疏视图下的三维高斯溅射易出现漂浮伪影与外观过拟合，削弱位姿估计稳定性。本文提出PoseGaussian，利用稀疏RGB-D视图向高斯初始化注入深度结构先验，并改进优化以提升位姿估计稳定性。实验表明该方法在未见物体的稀疏视图位姿估计上表现稳健，为无需CAD模型的机器人抓取与操作提供新路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 6, \"index\": 1, \"width\": 350, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 350, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 350, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 430, \"height\": 430}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 430, \"height\": 430}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 6, \"index\": 6, \"width\": 430, \"height\": 430}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 400, \"height\": 400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 400, \"height\": 400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 350, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 350, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 350, \"height\": 350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 7, \"index\": 12, \"width\": 430, \"height\": 430}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 400, \"height\": 400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 400, \"height\": 400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 4800, \"height\": 3600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 8, \"index\": 23, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 8, \"index\": 24, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 8, \"index\": 25, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 8, \"index\": 26, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shi-posegaussian-6d-pose-estimation-for-unseen-objects-via-sparse-view-object-level-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 8, \"index\": 27, \"width\": 640, \"height\": 480}]"
motivation: 位姿估计方法依赖难以获得的CAD模型，且稀疏视图下高斯溅射易产生伪影与过拟合。
method: 利用稀疏RGB-D视图注入深度结构先验改进三维高斯溅射初始化与优化。
result: 在未见物体的稀疏视图六自由度位姿估计任务上取得更稳定的表现。
conclusion: 该方法验证了高斯溅射用于物体级位姿估计的潜力，但不构成SLAM系统。
---

## Abstract
6D pose estimation is a key technology in computer vision and robotic manipulation. However, many methods remain heavily dependent on CAD models that are difficult to obtain. Object-level 3D reconstruction provides an alternative route, and 3D Gaussian Splatting (3DGS) shows convincing potential owing to its training and rendering efficiency. Nevertheless, under sparse reference views, 3DGS is prone to floating artifacts and appearance overfitting, which weakens the stability of pose estimation. We present PoseGaussian, a method for sparse-view 6D pose estimation for unseen objects that builds on improved 3DGS. First, we use sparse RGB-D views to inject a depth structure prior into the 3DGS initialization for stable structure, and we adopt adaptive density control, view-warping augmentation, and joint photometric-depth supervision to reduce floaters and appearance overfitting under sparse reference views. Next, in the pose estimation stage, we apply a two-stage learning-guided ICP initializer that exploits geometric features to obtain a stable initial pose. Finally, we introduce a 3DGS-based iterative pose refiner that aligns rendered and query images in both appearance and geometry, further improving pose estimation accuracy. Experiments on LINEMOD, GenMOP, and our real-world datasets show that PoseGaussian achieves significant improvements over baseline methods under model-free and sparse-view settings, demonstrating strong generalization to unseen objects and robustness to view sparsity.

---

## 论文详细总结（自动生成）

# PoseGaussian 论文中文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：6D 位姿估计是计算机视觉与机器人操作的关键技术（自动驾驶、AR/VR、机器人抓取等），但主流实例级方法高度依赖大量标注与高质量 CAD 模型，且无法泛化到未见物体；类别级方法在类内变化大或测试物体超出训练类别时性能骤降。
- **现有路线的问题**：以参考图像为唯一先验的“无模型”方法中，NeRF 类方法训练/渲染成本高、缺少实时性；3DGS 训练与渲染高效，但多数方法仍依赖**密集多视图 + SfM 初始化**。在**稀疏参考视图 + 低纹理**条件下，3DGS 易出现 SfM 初始化失败、漂浮伪影（floaters）与外观过拟合，进而破坏下游位姿估计的稳定性。
- **整体含义**：论文提出 PoseGaussian，在**无 CAD 模型（model-free）+ 稀疏参考视图（8 视图）**设定下，重建对象级 3DGS 并完成未见物体的高精度 6D 位姿估计，为“无需 CAD 的机器人抓取/操作”提供新路径。核心论点：**改进的稀疏视图 3DGS 重建 + 几何引导初始化 + 可微渲染精化**三者结合可显著提升稀疏视图下的位姿稳定性。

## 2. 方法论

### 2.1 总体框架（三阶段）

- **阶段一：稀疏视图对象级 3DGS 重建**（Sec. 3.2）
- **阶段二：两阶段学习引导 ICP 位姿初始化**（Sec. 3.3）
- **阶段三：基于 3DGS 可微渲染的迭代位姿精化**（Sec. 3.4）

### 2.2 阶段一：结构先验初始化 + 稀疏训练策略

- **结构先验初始化（替代 SfM）**
  - 将参考视图的掩码区域内深度反投影到世界坐标系：`P_i = { T_i^{-1}(D_i(u,v) K^{-1}[u,v,1]^T) | (u,v) ∈ M_i }`，聚合得 `P_t = ∪_i P_i`。
  - 掩码边界做轻微**腐蚀**以去除混合深度与边缘伪影；再用 **KNN 自适应阈值**（基于全局均值 μ_d 与标准差 σ_d 构造阈值 τ，`d̄_i > τ` 判为离群点）剔除漂浮点。
  - 用清洗后的点云初始化高斯：点为 μ，RGB 映射为球谐颜色 c，局部邻域间距设初始各向同性尺度，旋转设为单位四元数，不透明度设常数。
- **稀疏训练策略**
  - **自适应密度控制**：不同于固定不透明度阈值剪枝，而是累积体渲染权重得到每个高斯长期平均贡献，仅当不透明度处于底部 5% **且**贡献也处于底部范围时才剪枝；致密化采用**方向性致密化**（周期性计算位置梯度范数，超阈值时沿主方向复制高斯）而非全局致密化，以覆盖薄结构与边界。
  - **视图扭曲增强**：对每个真实 RGB-D 视图施加小位姿扰动 δT，用深度前向投影合成伪视图与原始视图联合训练，扩充相机位姿空间数据、缓解过拟合。
- **联合监督损失**
  - `L_total = λ1‖Î − I‖1 + λ2 L_D-SSIM(Î, I) + λd L_depth`，其中 `L_depth = ‖D̂ − D‖1`。
  - **退火调度**：前 30% 迭代增大 λd 稳定几何、并将球谐阶数限制为 0–1 抑制高频过拟合；后期提高光度权重并将 SH 阶数升至 2–3 细化纹理与边界。

### 2.3 阶段二：两阶段学习引导 ICP 初始化

- **点云构建**：3DGS 点云 `P_G = {μ_i | α_i ≥ 0.7}`（低不透明度点贡献小且常为离群点）；查询点云由查询深度与 2D 掩码反投影得到 `P_Q`。
- **特征提取与匹配**：用 **KPConv-FPN** 提取多尺度特征（低分辨率用于粗全局匹配，高分辨率保留局部几何）；低分辨率域用 Coarsepoint Matching Module 建立粗对应；高分辨率域用 Local Superpoint Matching + **最优传输层**提升局部匹配质量。
- **求解**：对所有保留对应运行 ICP 求解相似变换 `{s, R_init, t_init} = argmin Σ ‖sRp + t − q‖²`。

### 2.4 阶段三：3DGS 可微渲染迭代精化

- **更新形式**：`T_{k+1} = ΔT_k T_k`，`ΔT_k = [ΔR_k, Δt_k]`；参考 FoundationPose，将增量变换**解耦为平移与旋转**，并**绕物体质心旋转**以避免平移-旋转耦合导致的漂移。
- **优化目标**：`L_pose = L_t + L_R`，其中平移项 `L_t = λt L_SSIM(C(T), I_que) + λd L_SNDA`，旋转项 `L_R = λr L_SSIM + λr L_MS-SSIM`。
- **尺度归一化深度对齐损失（SNDA）**：因纯 z 轴平移对表观不敏感，引入 `L_SNDA = (1/|Ω|) Σ_{u∈Ω} sqrt((D̂(u;T)/ŝ − D(u)/s_z)² + ε²)`，ŝ 与 s_z 由两深度图的中位深度归一化，ε 为 Charbonnier 常数以提升鲁棒性与可微性。
- **解耦更新**：先以 `L_t` 优化平移（Eq. 14），再以 `L_R` 优化旋转（Eq. 15）。
- **特点**：不依赖额外 CNN/Transformer 精化器或任务特定可训练参数，因此对未见实例泛化更好。

## 3. 实验设计

- **训练数据集**：合成数据 **MegaPose** 与 **Google Scanned Objects**。
- **评估数据集/场景**：
  - **Linemod**（13 个物体，6D 位姿标准基准）
  - **GenMOP**（10 个物体，每物体约 200 张多变背景/光照图像）
  - **自采集真实场景**（Intel RealSense D435i，无 CAD 的少视图定性评估）
- **评估指标**：ADD(S)-0.1d、Prj-5；以及 BOP 挑战中的 AR（含 AR_VSD、AR_MSSD、AR_MSPD）。
- **对比方法**：3DGS 类（SG-Pose、IG-6DoF）与典型无模型方法（Gen6D、OnePose++、Cas6D）；部分对比在不同参考视图数（>200 / 16 / 8）下进行。
- **实现细节**：遵循 Gen6D 的未见物体评估设置，用 **CNOS** 生成实例掩码，**ZoeDepth** 估计深度图；优化器 Adam，10,000 次迭代，余弦学习率退火；自适应密度控制 500–6k 步（每 500 步致密化、每 100 步剪枝）；每物体选 8 个 RGB-D 参考视图（按视角覆盖度排序），每个真实视图施加 2 次小位姿扰动（旋转 1–3°，平移 0.5%–1.5% 物体尺度）。

## 4. 资源与算力

- **硬件**：Intel Xeon Gold 6226R CPU + **两块 RTX 3090 Ti GPU**；PyTorch 2.0.0，CUDA 11.8。
- **推理耗时**：单张 RTX 3090 Ti 上，640×480 图像位姿估计约 **0.67 s**（两阶段 ICP 初始化 0.25 s + 3DGS 迭代精化 0.42 s）。
- **重建耗时**：每个物体级 3DGS 用 8 个参考视图训练 10k 迭代，平均 **2.21 分钟/物体**。
- **说明**：文中未给出全部实验累计 GPU 小时数，仅给出单次重建与单帧推理的时长，以及硬件配置。

## 5. 实验数量与充分性

- **主要实验组数**（约）：
  - Linemod 定量对比（Table 1，ADD(S)-0.1d，含 200 视图与 8/16 视图两种设定，13 物体）
  - GenMOP 定量对比（Table 2，ADD-0.1d 与 Prj-5 两组指标，200 视图与 8/16 视图设定）
  - 真实场景定性实验（Fig. 7）
  - 消融实验（Table 3）：完整方法 + 6 个变体（A0 去自适应密度控制、A1 去视图扭曲、A2 换原版 3DGS、A3/A4 换 Gen6D/Cas6D 选择器、A5 换 Gen6D 精化器），报告 Pose ACC 与 AR（MSPD/MSSD/VSD/mean）
  - 参考视图数量影响实验（Fig. 8，8–32 视图范围，含重建质量可视化）
- **充分性与公平性评价**：
  - **较充分**：覆盖两个标准基准 + 真实数据；消融覆盖重建策略、初始化器、精化器三条主线；参考视图数扫描验证稀疏鲁棒性。
  - **公平性**：遵循 Gen6D 评估协议、使用相同掩码生成（CNOS）与标准指标，对比方法涵盖 3DGS 类与无模型类，设置合理。
  - **不足**：Table 1 中部分基线（Gen6D/Cas6D 等）存在较多空缺值（–），横向对比不完全；真实场景仅定性；未见统计显著性检验或多次运行方差报告。

## 6. 主要结论与发现

- **稀疏视图鲁棒性**：Linemod 上仅用 **8 视图**的 PoseGaussian 超过使用 **16 视图**的 Gen6D/OnePose++/Cas6D 等基线；200 视图下较最新基线 IG-6DoF 提升约 **2.1%**。
- **GenMOP**：200 视图下 ADD-0.1d 与 Prj-5 平均指标均最优；8 视图下接近其他方法 16 视图水平。
- **消融结论**：去除自适应密度控制或视图扭曲均明显掉点；直接用原版 3DGS 掉点最明显（说明深度先验初始化与稀疏训练策略是重建可靠性的关键）；替换初始化器为 Gen6D/Cas6D 选择器显著降低精度；替换为学习式精化器也掉点，表明 3DGS 迭代优化对未见实例泛化更优。
- **定性发现**：低纹理与遮挡场景下，深度引导定位更稳定，最终位姿对齐更准确；8 视图下原版 3DGS 出现外观模糊与漂浮伪影，本方法几何更密、边界更干净。
- **真实场景**：无 CAD 的少视图真实数据上可保持重建质量与准确位姿。

## 7. 优点

- **问题定位准确**：明确指认稀疏视图 3DGS 的三大痛点（SfM 失败、漂浮伪影、外观过拟合）并逐一给出对应机制。
- **初始化设计巧**：用 RGB-D 深度反投影替代 SfM，配合掩码腐蚀 + KNN 自适应离群点剔除，从源头抑制漂浮物。
- **训练策略针对性强**：自适应密度控制（贡献+不透明度双判据、方向性致密化）与视图扭曲增强、光度-深度联合退火监督形成闭环。
- **无任务特定参数**：精化阶段直接用 3DGS 渲染器做 render-compare-backprop，不引入额外学习式精化网络，泛化性更好。
- **几何细节考虑周全**：平移-旋转解耦 + 绕质心旋转避免漂移；针对 z 轴平移不敏感引入尺度归一化深度对齐损失。
- **工程完整性**：给出可复现的实现细节（迭代数、致密化/剪枝频率、扰动幅度、耗时统计）。

## 8. 不足与局限

- **输入依赖**：需要 RGB-D 参考视图与查询深度（无深度时依赖 ZoeDepth 估计，会引入误差）；查询端还需实例掩码（CNOS），端到端自主性有限。
- **稀疏的“下限”未探明**：仅验证到 8 视图，未测试 2–4 视图等更极端稀疏情形；且参考视图需按视角覆盖度挑选，实际部署可能难以保证。
- **对比完整性**：Table 1 部分基线数值缺失，跨方法对比存在不完整；真实场景仅有定性展示，缺少定量评测。
- **数据集覆盖有限**：仅 Linemod（13 类）、GenMOP（10 类）与少量自采物体，类别多样性有限；对严重遮挡、透明/反光材质、大尺度场景未做系统评估。
- **效率与实时性**：单帧 0.67 s、每物体重建约 2.21 分钟，仍难满足高实时性机器人闭环需求；对动态场景未涉及。
- **消融与统计分析**：缺少多次运行的方差/置信区间报告；部分结论（如“深度引导在低纹理更稳定”）主要依赖定性图，量化支撑偏弱。
- **可复现性**：部分超参数（λ1、λ2、λd、λt、λr 具体取值，KPConv-FPN 细节，初始不透明度常数）未在正文完整给出，需依赖附录或代码。

（完）
