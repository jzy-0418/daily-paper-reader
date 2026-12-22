---
title: "ODGS-SLAM: Omnidirectional Gaussian Splatting SLAM"
title_zh: ODGS-SLAM：全向高斯溅射SLAM
authors: "Spiss, Stefan, Hieronimy, Joey, Ritter, Marcel, Harders, Matthias"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Spiss_ODGS-SLAM_Omnidirectional_Gaussian_Splatting_SLAM_CVPR_2026_paper.pdf"
tags: ["query:dgs-slam"]
score: 10.0
evidence: 以3DGS为统一表示的跟踪与建图SLAM系统
tldr: 针对现有3DGS SLAM仅适用于透视相机、难以覆盖全向视野的问题，本文提出ODGS-SLAM，以3D高斯溅射作为跟踪与建图的统一表示，基于等距柱状投影模型给出建图与位姿估计的闭式梯度，并引入基于图分析的关键帧剔除以降低内存。实验表明该系统可从全景RGB/RGBD序列重建场景并估计位姿，支持增强现实与自主系统等全向感知应用。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-spiss-odgs-slam-omnidirectional-gaussian-splatting-slam-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1145, \"height\": 623}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-spiss-odgs-slam-omnidirectional-gaussian-splatting-slam-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 960, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-spiss-odgs-slam-omnidirectional-gaussian-splatting-slam-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 960, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-spiss-odgs-slam-omnidirectional-gaussian-splatting-slam-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 960, \"height\": 480}]"
motivation: 现有3DGS SLAM面向常规透视相机，难以利用全景图像理解完整周围环境，限制了在AR与自主系统中的应用。
method: 以3D高斯溅射为跟踪与建图统一表示，采用等距柱状投影推导建图与位姿闭式梯度，并用图分析剔除关键帧。
result: 实验表明系统能从全景RGB或RGBD序列重建场景几何并估计相机位姿，同时有效控制内存占用。
conclusion: 将3DGS SLAM扩展到全向输入，为全景感知下的实时定位与稠密建图提供了完整方案。
---

## Abstract
This work presents ODGS-SLAM, an omnidirectional simultaneous localization and mapping (SLAM) system utilizing 3D Gaussian Splatting (3DGS) as the unified representation for tracking and mapping. Thus, it reconstructs scene geometry from panoramic image sequences (RGB or RGBD) via splats while also estimating the camera poses. Such a framework is important to understand the full surrounding, e.g., for augmented reality applications or autonomous systems. We extended existing 3DGS-SLAM methods to handle omnidirectional input by including closed-form gradients for mapping and camera pose estimation, utilizing an equirectangular projection model. To reduce memory footprint, a key frame removal procedure based on graph analysis is proposed, enabling the application to handle larger input sizes. For evaluation, we provide a dataset of controlled real-world and synthetic test scenes (indoor and outdoor), employing a custom developed virtual camera lens. An extensive evaluation shows that, for camera tracking, the proposed method achieves statistically significant lower ATE RMSE scores compared to a recent omnidirectional SLAM system, as well as other 3DGS-SLAM frameworks, while reaching a similar mapping performance.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：现有 3D Gaussian Splatting（3DGS）SLAM 方法主要面向透视相机，视场角（FoV）有限，存在盲区，跟踪鲁棒性和环境感知完整性受限。
- **问题定位**：全向 SLAM 已有研究，但尚未充分将 360° 全景视觉与 3DGS 统一表示结合；如何用 3DGS 同时完成全向相机跟踪与稠密建图，是本文要解决的核心问题。
- **整体含义**：论文提出 **ODGS-SLAM**，自称首个基于 3DGS 的全向 SLAM 系统。系统从全景 RGB 或 RGBD 序列重建场景几何并估计相机位姿，面向 AR、自主系统、机器人导航等需要完整周围感知的应用。

## 2. 方法论

- **核心思想**：以 3D 高斯作为跟踪和建图的统一场景表示，基于等距柱状投影（equirectangular projection）扩展 3DGS 渲染与可微优化，使同一高斯地图既用于新帧位姿估计，也用于地图优化。
- **3DGS 表示与渲染**：
  - 每个高斯由协方差、中心、透明度和单一颜色表示；为速度优先，不使用球谐函数表示视角相关颜色。
  - 通过可微溅射渲染颜色、深度和轮廓图，像素颜色按前到后混合；深度和轮廓可由相同混合公式替换颜色项得到。
  - 使用自适应密度控制，每 150 次迭代执行一次，删除透明度低于 0.7 的高斯。
- **全向投影扩展**：
  - 将全景输入映射到球面坐标系 \(S^2\)，用方位角 \(\phi\) 和俯仰角 \(\theta\) 表示光线方向。
  - 高斯中心归一化后投影到单位球，再转换为等距柱状图像坐标；协方差先投影到球面切平面，再映射到等距柱状图像平面。
  - 引入水平缩放因子 \(\sec(\theta)\) 补偿等距柱状投影在两极和经度方向的畸变；给出全向投影雅可比 \(J_o=S_oQ_oJ_pT_\mu\)。
- **位姿估计与梯度**：
  - 扩展 ODGS，使相机外参可优化；对光度误差和几何误差分别推导关于相机位姿的解析梯度。
  - 梯度通过高斯均值、协方差和混合权重反传到相机旋转与平移；为效率忽略视角相关颜色项和协方差项。
- **损失与预处理**：
  - 光度误差和深度误差采用 L1 形式；加入各向同性正则项避免高斯过度拉长。
  - 每帧引入可优化仿射曝光校正 \(e^{a_k}I+b_k\)。
  - 使用强度掩码、梯度掩码、深度范围掩码和轮廓掩码过滤无效像素。
  - 引入纬度权重 \(w_{\text{lat}}(y)=\cos((y/H-1/2)\pi)\) 缓解等距柱状图像两极拉伸；跟踪时还乘以轮廓覆盖率。
- **跟踪流程**：
  - 初始位姿采用恒速运动假设，对最近三帧相对运动加权平均，权重为 \([0.5,0.3,0.2]\)。
  - 每帧跟踪优化 50 次或相对位姿变化小于 \(10^{-5}\)；RGBD 时以 \(\lambda_{\text{pho}}=0.95\) 混合光度与几何误差。
- **关键帧与建图**：
  - 依据帧间共视度插入关键帧，阈值 \(\tau_{\text{cov}}>0.9\)；新关键帧后做 10 次初始地图优化。
  - 提出**基于图分析的关键帧剔除**：用 KD-tree 找空间邻近关键帧，再通过球面旋转对齐和图像 L1 相似度判断冗余；构建冗余图，以年龄和连通性评分 \(R_k=0.5A_k+C_k\) 贪心剔除，保留较新且连接更好的关键帧。
  - 建图优化活动窗口关键帧加两个随机历史关键帧，损失为光度/几何误差加各向同性正则，\(\lambda_{\text{iso}}=10\)。

## 3. 实验设计

- **数据集**：作者自建数据集，包含真实与合成、室内与室外场景：
  - 真实室内：Insta360 Pro（6 目鱼眼）和 Insta360 X4（2 目鱼眼），采集 RGB/RGBD 序列。
  - 合成室内：Blender 渲染的 Italian Flat 场景，使用自定义虚拟鱼眼镜头模拟 Insta360 Pro 畸变。
  - 合成室外：虚拟城市场景。
  - 序列类型包括探索（Ex）、单向运动（ID）、折返（Rt）、圆周运动（C）；共约 20 个相机运动序列。
  - 输入分辨率：全向 1920×960，透视 720×960、FoV≈97°；室外场景因规模过大采用半分辨率。
- **评价指标**：
  - 跟踪：ATE RMSE（米）。
  - 建图：PSNR、SSIM、mSSIM、LPIPS、mLPIPS。
  - 计算性能：跟踪/建图单帧时间、前端/后端 CPU RAM 与 GPU 显存。
- **对比方法**：
  - **MonoGS / GS-SLAM**：透视 3DGS-SLAM，用于隔离全向输入和本文扩展的贡献。
  - **GASL / Gaussian-SLAM**：透视 RGBD 3DGS-SLAM。
  - **PMSP / PatchMatch-Stereo-Panorama**：基于 ORB 特征的传统全向 SLAM。
  - 本文方法在表中简称 **O-SLM**。
- **统计检验**：Shapiro-Wilk 检验后使用非参数 Kruskal-Wallis H 检验和 Dunn 事后检验；Insta360 X4 序列使用 Mann-Whitney U 检验。

## 4. 资源与算力

- 实验平台：NVIDIA RTX 4090 GPU、Intel Core i7-9700K CPU、至少 32 GB RAM。
- 论文**未明确说明 GPU 数量、总训练/运行时长**；SLAM 为逐序列在线优化，报告的是每帧跟踪和建图时间。
- 报告的单帧时间：ODGS-SLAM 跟踪约 1.1–1.7 s，建图约 2.5–3.1 s；PMSP 跟踪约 43–59 ms；MonoGS 跟踪约 0.28–0.51 s、建图约 0.82–0.87 s。
- 显存占用：ODGS-SLAM 前端/后端 GPU 显存约 5.4–10.7 GB；内存约 1.8–2.0 GB。关键帧剔除可显著降低显存。

## 5. 实验数量与充分性

- **实验规模**：
  - 跟踪实验覆盖 4 类场景、约 20 个序列，按 RGB/RGBD、不同相机和安装方式分别报告。
  - 建图实验按场景分组比较 3DGS 方法；PMSP 因只输出点云被排除。
  - 内存与运行时间实验覆盖多个场景。
  - 消融实验：在合成室内 Ex1 前 750 帧上分别禁用恒速运动、深度掩码、关键帧剔除、纬度加权。
  - 参数研究：改变图像尺寸、点云采样率、跟踪迭代次数、致密化阈值和位姿收敛阈值。
- **充分性**：
  - 覆盖真实/合成、室内/室外、RGB/RGBD、多种运动模式和统计显著性检验，整体较充分。
  - 但受基线输入模态限制，并非所有方法都能在所有设置上运行；户外场景仅部分方法成功，且采用半分辨率。
  - 消融和参数研究主要基于单一合成序列，泛化性有限。
- **公平性**：
  - 作者尽量将对比方法参数匹配到 ODGS-SLAM，MonoGS 使用 Replica 参数，GASL 使用默认配置，并增加初始点云密度以适配全向像素量。
  - 但 MonoGS/GASL 是透视方法，PMSP 仅支持 RGB，比较本质上是“全向 3DGS-SLAM vs 透视 3DGS-SLAM/传统全向 SLAM”，并非完全同模态基准。
  - 每个方法报告 3–5 次运行均值；统计检验支持结论，但部分序列因失败被排除，存在一定选择偏差风险。

## 6. 主要结论与发现

- ODGS-SLAM 在绝大多数序列上取得更低的 ATE RMSE：
  - 合成 RGB 平均 ATE：O-SLM 0.068 m，PMSP 0.093 m，MonoGS 0.663 m。
  - 合成 RGBD 平均 ATE：O-SLM 0.029 m，MonoGS 0.579 m，GASL 2.295 m。
  - Insta360 Pro RGB 平均 ATE：O-SLM 0.031 m，PMSP 0.122 m，MonoGS 0.310 m。
  - Insta360 X4 直接安装/延长安装平均 ATE：O-SLM 0.032/0.062 m，PMSP 0.068/0.148 m。
- 统计检验表明 ODGS-SLAM 相对其他方法的跟踪改进具有显著性。
- 建图质量与其他 3DGS-SLAM 方法总体可比，部分场景 PSNR 更高，但并非所有指标均最优。
- 关键帧剔除能以较小运行开销显著降低内存占用；纬度加权对跟踪精度重要，禁用后 ATE 明显变差。
- 主要瓶颈是运行时间，跟踪超过 1 秒，尚未达到实时；参数研究可通过降低分辨率等换取速度，但 ATE 会上升。
- 户外 RGB 下 ODGS-SLAM 因尺度漂移失败；MonoGS 在旋转估计或 RGB 模式下失败，GASL 出现显存不足。

## 7. 优点

- **首个全向 3DGS-SLAM 系统**：将 360° 全景输入与 3DGS 统一跟踪/建图表示结合，填补方法空白。
- **方法完整**：从球面投影、等距柱状畸变补偿、解析位姿梯度到曝光校正、掩码和纬度加权，形成较完整的全向 3DGS 优化管线。
- **关键帧剔除有针对性**：利用全向图像的旋转不变重叠特性，通过空间邻近和球面旋转对齐相似度构图剔除冗余关键帧，兼顾内存和近期观测。
- **数据集贡献**：提供真实/合成、鱼眼/全景/透视、RGB/RGBD 的多场景序列，并包含受控虚拟镜头畸变，便于调试和跨方法比较。
- **实验较规范**：使用 ATE、PSNR、SSIM、LPIPS、运行时间和内存等多维指标，并进行非参数统计检验和消融/参数研究。
- **结论有实际价值**：证明全向 360° 感知能显著提升稠密神经 SLAM 的跟踪精度，同时揭示实时性和户外尺度漂移是后续关键问题。

## 8. 不足与局限

- **运行速度慢**：跟踪和建图均超过 1 秒/帧，未达到实时；高分辨率和等距柱状处理带来额外开销。
- **内存占用仍高**：尽管关键帧剔除有效，GPU 显存仍可达约 10.7 GB，限制了更大规模场景。
- **缺少显式回环/全局一致性机制**：文中未报告回环检测或全局光束法平差，长期运行和户外场景存在漂移风险；户外 RGB 已出现尺度漂移失败。
- **户外实验受限**：仅部分方法成功跟踪完整户外序列，且使用半分辨率；户外 RGB 下本文方法失败。
- **基准与覆盖有限**：使用自建数据集而非标准公开全向 RGBD SLAM benchmark；场景和序列规模有限，消融/参数研究主要在单一合成序列上完成。
- **对比公平性受模态限制**：透视 3DGS 基线无法利用 360° 输入，PMSP 仅支持 RGB；部分方法因输入要求或失败被排除，统计结论存在一定样本选择偏差。
- **建图评价不完整**：PMSP 因只输出点云未参与建图指标比较；建图结果按场景分组，未逐序列充分展示。
- **超参数较多**：曝光、掩码、纬度权重、关键帧阈值、正则项等依赖人工设定；论文虽做参数研究，但跨场景鲁棒性仍需验证。
- **应用限制**：RGBD 模式依赖深度输入，RGB 模式初始化将高斯置于单位球附近；在尺度大、纹理弱或光照变化强的场景中可能受限。

（完）
