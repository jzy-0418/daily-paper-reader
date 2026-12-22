---
title: Gaussian Mapping for Evolving Scenes
title_zh: 面向演化场景的高斯建图
authors: "Yugay, Vladimir, Kersten, Thies, Carlone, Luca, Gevers, Theo, Oswald, Martin R., Schmid, Lukas"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Yugay_Gaussian_Mapping_for_Evolving_Scenes_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 6.0
evidence: 面向持续演化场景的3DGS建图与新视角合成系统
tldr: 现有基于3D高斯溅射的建图系统多局限于静态场景，对场景在视野外长期演化的情况缺乏处理能力。本文提出面向演化场景的高斯建图方法，通过动态场景适应机制持续更新三维表示以反映最新变化，并缓解陈旧观测带来的几何与语义不一致问题。方法在长期动态场景中实现了持续更新的高质量新视角合成，扩展了高斯溅射建图在机器人与自动驾驶中的应用范围。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 4559, \"height\": 1481}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 4015, \"height\": 1437}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 7, \"index\": 12, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yugay-gaussian-mapping-for-evolving-scenes-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 640, \"height\": 480}]"
motivation: 现有高斯溅射建图系统多针对静态场景，难以应对视野外发生的长期场景变化。
method: 引入动态场景适应机制持续更新3D高斯表示，并处理陈旧观测造成的几何与语义不一致。
result: 在场景长期演化条件下维持了更新的几何与语义一致性，并保持良好的新视角合成质量。
conclusion: 把高斯建图从静态假设推进到长期动态场景，拓展了其在机器人与自动驾驶中的适用性。
---

## Abstract
Mapping systems with novel view synthesis (NVS) capabilities are widely used in computer vision, as well as in various applications, including augmented reality, robotics, and autonomous driving. Most notably, 3D Gaussian Splatting-based systems show high NVS performance; however, many current approaches are limited to static scenes. While recent works have begun addressing short-term dynamics (motion within the camera's view), long-term dynamics (the scene evolving through changes out of view) remain less explored.To overcome this limitation, we introduce a dynamic scene adaptation mechanism that continuously updates the 3D representation to reflect the latest changes. In addition, since maintaining geometric and semantic consistency remains challenging due to stale observations disrupting the reconstruction process, we propose a novel keyframe management mechanism that discards outdated observations while preserving as much information as possible. We thoroughly evaluate Gaussian Mapping for Evolving Scenes (GaME) on both synthetic and real-world datasets, achieving a 29.7% improvement in PSNR and a 3 times improvement in L1 depth error over the most competitive baseline.

---

## 论文详细总结（自动生成）

### 1. 论文的核心问题与整体含义

- **研究背景**：视觉建图与三维重建需要在新视角合成（NVS）能力下保持场景一致性，广泛应用于 AR/VR、机器人、自动驾驶等。3D Gaussian Splatting（3DGS）因实时、高质量渲染成为主流表示。
- **核心问题**：现有 3DGS 在线建图系统大多假设场景静态；近期工作处理“短时动态”（相机视野内运动），但“长时动态”（数据采集期间相机视野外发生的场景结构变化）仍缺乏有效方案。
- **关键挑战**：
  - 地图会过时：新增、移动、移除的物体未及时更新。
  - 陈旧观测会污染优化：旧关键帧仍包含已变化区域，破坏 3DGS 重建一致性。
- **整体含义**：论文提出 **GaME（Gaussian Mapping for Evolving Scenes）**，面向演化场景的在线 3DGS 建图系统，能够在单目 RGB-D 输入流中持续更新地图，并支持对输入视角与未见视角的高质量颜色/深度渲染。论文声称这是首个面向长时演化场景、具备 NVS 能力的建图系统。

### 2. 论文提出的方法论

- **核心思想**：不将场景显式建模为独立对象，而是维护一个全局 3D 高斯集合；在需要时通过“动态场景适应（DSA）”检测变化并增删高斯，同时通过“关键帧管理”屏蔽陈旧观测区域而非丢弃整帧。
- **在线建图流程**：
  - 输入：单目 RGB-D 相机、已位姿图像流。
  - 表示：全局 3DGS 地图，每个高斯包含均值、协方差、透明度、颜色等参数。
  - 优化损失：颜色损失（L1 + SSIM）与深度 L1 损失，并加入各向同性正则防止退化高斯。
  - 每个关键帧触发 DSA 模块，更新全局地图；随后在局部共视窗口内优化。
- **动态场景适应 DSA**：
  - **Add（新增/新观测）**：
    - 检测与当前观测冲突的已有高斯，条件包括渲染透明度足够高且观测深度比渲染深度更近。
    - 在新探索区域播种新高斯；新区域由低透明度、较大深度过冲或高颜色误差判定。
    - 将当前 RGB-D 帧反投影到 3D，作为新高斯均值，并针对当前关键帧做少量迭代优化。
  - **Remove（移除/过时几何）**：
    - 检测高透明度但与新观测颜色、几何不一致的高斯；深度条件反号，表示观测射线“穿透”当前模型，从而避免把遮挡误判为消失。
    - 额外使用颜色冲突信号，可检测几何变化不显著的变化（如墙上画作被移除）。
    - 将待移除高斯渲染到共视关键帧，验证颜色/深度一致性；利用 SAM 密集掩码与 FlashSplat 将掩码最优分配给高斯，以移除完整物体，即使当前帧只看到部分。
    - 最终从全局模型中移除联合集合，并少量迭代优化整合变化。
- **关键帧管理**：
  - 按平移/旋转阈值选择关键帧，保持非冗余与宽基线。
  - **共视性**：通过将当前帧 3D 点重投影到其他帧并检查遮挡来确定，而非依赖重渲染高斯数量；论文认为在多房间环境中更可靠。
  - **关键帧掩码**：不丢弃整帧，而是将新增/移除区域渲染到共视关键帧，依据颜色/深度冲突检测陈旧区域；Remove 用 SAM 掩码对齐物体，Add 用形态学闭运算；优化时忽略被掩码区域，保留背景等有效信息。
- **可选最终细化**：增量处理已较好收敛，最终细化可进一步提升渲染质量。

### 3. 实验设计

- **数据集/场景**：
  - **Flat**：合成环境，两个 RGB-D 序列，包含显著长期场景变化。
  - **Aria**：真实世界数据，选取两个房间记录，经历长期变化。
  - **TUM-RGBD**：三个静态场景，用于验证方法不丧失静态重建能力，遵循 MonoGS 协议。
- **Benchmark 协议**：
  - 将每个场景的 RGB-D 捕获合并为连续序列，模拟真实演化过程。
  - 每个场景最后一段序列每 10 帧留作新视角测试，其余 90% 用于输入视角评估。
  - 为隔离建图性能，GaME 与基线均使用真值位姿；另在 Aria room0 上用外部 SLAM 估计位姿测试鲁棒性。
- **评价指标**：PSNR、SSIM、LPIPS、Depth L1（cm）。
- **对比方法**：
  - SplaTAM、MonoGS：在线 3DGS 重建/SLAM 基线。
  - DG-SLAM：动态 3DGS 方法。
  - Wild-GS：因依赖现成深度估计器且与真值位姿不一致，并在 Aria/Flat 上跟踪失败，未能比较。
- **主要结果**：
  - Flat：GaME 输入/新视角 PSNR 为 24.55/24.26 dB，Depth L1 为 6.9/7.9 cm；MonoGS 为 21.24/21.33 dB、30.95/29.91 cm。
  - Aria 平均：GaME PSNR 31.39/31.23 dB，Depth L1 1.22/1.24 cm；MonoGS 为 24.20/24.11 dB、5.07/5.05 cm。
  - TUM-RGBD 静态场景平均 PSNR：GaME 20.63 dB，SplaTAM 21.19 dB，MonoGS 17.48 dB，表现与 SOTA 相当。
  - 运行时：Flat 上 GaME 0.52 FPS，MonoGS 4.21 FPS，SplaTAM 0.13 FPS，DG-SLAM 0.25 FPS；论文称在线但非实时。

### 4. 资源与算力

- 文中明确提到运行时分析在 **NVIDIA RTX 3090 GPU** 上完成。
- **未明确说明**：GPU 数量、总训练/运行时长、显存占用、每个场景的具体优化迭代次数与总计算成本。
- 论文仅报告 FPS 作为映射时间指标，未给出完整算力预算。

### 5. 实验数量与充分性

- **实验数量**：约 9 组表格/分析，包括：
  - Flat 与 Aria 的演化场景主实验；
  - TUM-RGBD 静态场景实验；
  - DSA 消融：无 DSA、仅 Add、仅 Remove、Add+Remove；
  - 关键帧管理消融：不过滤、全帧过滤、部分区域过滤；
  - 位姿噪声鲁棒性；
  - 最终细化消融；
  - 超参数鲁棒性：对深度、颜色、透明度阈值做 ±10%/±20% 扰动；
  - 运行时分析。
- **充分性**：
  - 覆盖合成与真实数据、静态与演化场景、多个基线、多项消融与鲁棒性分析，整体较充分。
  - 但演化场景规模仍有限：Flat 两个序列、Aria 两个房间记录；未报告多次随机运行误差条或置信区间。
  - 消融中部分最终渲染差异较小，作者也承认关键帧优化可修正细节。
- **公平性**：
  - 主实验统一使用真值位姿，协议一致，较公平。
  - 未与 Wild-GS 比较，原因已说明但仍是覆盖缺口。
  - 论文引言贡献处称“325% depth improvement”，而摘要/结论称“3× L1 depth error improvement”“29.7% PSNR”，数字表述存在不一致，需注意。

### 6. 论文的主要结论与发现

- GaME 能在线检测并整合场景新增、移动、移除的刚性几何变化，同时保持高保真 NVS。
- 在 Flat 和 Aria 上显著优于 MonoGS、SplaTAM、DG-SLAM；摘要称相对最强基线取得 **29.7% PSNR 提升**和 **约 3× L1 深度误差改善**。
- DSA 的 Add 与 Remove 组合效果最佳；仅 Add 或仅 Remove 均不如完整组合。
- 关键帧管理至关重要：完全丢弃冲突关键帧会导致严重欠约束和深度误差爆炸；完全不屏蔽会保留背景但产生变化区域伪影；部分区域屏蔽取得最佳平衡。
- 方法对相机位姿噪声和关键阈值变化较鲁棒；在静态 TUM-RGBD 场景上不退化。
- 系统为增量在线处理，但当前速度尚未达到实时。

### 7. 优点

- **问题定位清晰**：明确区分短时动态与长时动态，聚焦视野外长期演化这一较少探索的问题。
- **方法设计针对性强**：DSA 同时利用几何与颜色冲突，能处理几何不显著变化；Remove 通过共视关键帧和 SAM/FlashSplat 实现完整物体移除。
- **关键帧管理有亮点**：不丢弃整帧而只屏蔽陈旧区域，兼顾背景约束与变化区域一致性。
- **共视性判定更稳健**：使用 3D 点重投影而非重渲染高斯数量，适合多房间环境。
- **实验较全面**：合成/真实、演化/静态、消融、位姿噪声、超参数、运行时均有覆盖。
- **工程可行性**：单目 RGB-D 在线增量建图，代码开源；可结合外部跟踪/重定位方法扩展。

### 8. 不足与局限

- **未处理短时动态**：视野内移动物体会导致低效的反复增删；作者明确列为未来方向。
- **依赖外部位姿跟踪**：主要实验使用真值位姿，实际部署需外部 SLAM/里程计；变化感知跟踪尚未解决。
- **仅建模最终一致状态**：未构建完整 4D 变化历史，无法回溯场景演化过程。
- **非实时**：Flat 上 0.52 FPS，低于 MonoGS；计算开销仍是应用限制。
- **变化检测较简单**：采用阈值法，虽鲁棒但可能依赖场景与传感器噪声特性；未与学习式变化检测深度结合。
- **实验覆盖有限**：演化数据集规模较小，缺少多次运行统计与误差条；未与 Wild-GS 比较；真实场景仅两个房间记录。
- **指标偏差风险**：变化区域通常占图像较小部分，整体 PSNR/SSIM 可能受背景主导；论文也指出背景像素占多数并主导损失。
- **依赖分割模块**：Remove 与关键帧掩码依赖 SAM/FlashSplat，可能引入分割质量与计算成本影响。
- **数字表述不一致**：引言贡献中的“325% depth improvement”与摘要/结论的“3×”表述需读者谨慎对待。

（完）
