# Spatial AGI Research Papers - Daily Analysis

## 2026-12-07 研究的论文（精选5篇）

1. **Next-WAM: Any-to-any World Action Model for Robotic Manipulation** - arXiv:2612.05971
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: any-to-any世界动作模型, Mixture-of-Transformers三专家, 未来帧注意力屏蔽, 语言推理专家, flow matching动作块, LIBERO 98.4%/LIBERO-Plus 72.5%
   - 文档: papers/2026-12-07_01_Next-WAM_Any-to-any_World_Action_Model_Robotic_Manipulation.md
   - 亮点: 理解/生成/动作三专家参数分离+掩码联合注意力解决表征干扰；未来帧只作训练监督推理零生成；语言推理的价值兑现在分布偏移（+21.0pp）——理解-想象-行动三脑架构模板

2. **IPE: Inverse Physics Engine for Video** - arXiv:2612.06280
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 逆物理引擎, 外观先验×运动学似然贝叶斯融合, 反事实中训练, 像素对齐物理属性图, 密度/杨氏模量/摩擦, IPE-Real基准
   - 文档: papers/2026-12-07_02_IPE_Inverse_Physics_Engine_for_Video.md
   - 亮点: latent空间高斯乘积自动精度加权、运动无信息处优雅退化到先验；反事实组（首帧同单属性变）从数据层封死外观捷径；14个基准对全胜GPT-6 Astra（密度相关性0.808 vs 0.526）

3. **Agentic Geometric Perception** - arXiv:2612.06322
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动式几何感知, 测试时程序搜索, 编码agent调度SOTA工具, 样本特定推理策略, 超per-sample oracle, NVIDIA
   - 文档: papers/2026-12-07_03_Agentic_Geometric_Perception.md
   - 亮点: 搜索对象从解升级为推理程序本身；12任务16基准15胜最高5.8×，零训练零prompt调优；胜过每样本oracle（12/15）证明组合出新能力——agentic空间智能范式的宣言

4. **PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes** - arXiv:2612.01495
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 在线物理建图, 3DGS SLAM, DINOv3特征一鱼三吃, 外观×类别先验融合, 高斯过程测量传播, 互信息主动测量
   - 文档: papers/2026-12-07_04_PhysMap_Online_Gaussian_Splatting_Mapping_Physical_Parameters.md
   - 亮点: 首个建图过程中逐物体估计ρ/E/ν的系统（<2s vs 26s-70min）；实测值作为地图观测传播给相似物体；测3个物体全场误差-25%+——可交互空间地图的系统实现

5. **S²Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models** - arXiv:2612.06133
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 双重稀疏性, 多尺度事件记忆, 逐出时回顾性运动评分, 表征保持LoRA适配, 掩码过去事件重建, 反事实历史干预
   - 文档: papers/2026-12-07_05_S2Mem_Sparse_Cues_Decision_Relevant_Memory_VLA.md
   - 亮点: FT 54.0% vs LoRA约束90.0%证明微调亲手毁掉记忆读出；DINOv2特征内容监督替代VQA标注；反事实干预92.0%证明闭环记忆依赖——空间记忆系统的三轴设计checklist

## 2026-11-24 研究的论文（精选5篇）

1. **StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning** - arXiv:2611.27915
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 双目VLM, 度量3D空间推理, 标定几何接地, 视差监督泛化, 层级学习范式, Stereo3D-Bench, 干预实验, RoboCasa+4.3pp
   - 文档: papers/2026-11-24_01_StereoVLM_Binocular_VLM_Metric_3D_Spatial_Reasoning.md
   - 亮点: 首个几何感知双目VLM；δ1=95.17%；视差监督比深度监督泛化更强（中间几何量选择决定泛化）；干预实验证明接地性——感知侧几何接地的完整配方

2. **Ego4Gen: Generating Geometry-Grounded Motion Tokens as a World-Action Interface** - arXiv:2611.27513
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D未来生成, 几何运动token, 世界-动作接口, 点图+场景流, Cosmos3-Nano, 模态路由LoRA, FlowInverse两阶段逆动力学, OOD泛化
   - 文档: papers/2026-11-24_02_Ego4Gen_Geometry_Grounded_Motion_Tokens_World_Action_Interface.md
   - 亮点: 单图+文本联合生成时间对齐的RGB/点图/场景流；几何接地运动token在OOD下胜过抽象latent；极少动作标注即可闭环控制——想象层与行动层的标准接口候选

3. **MoRE: Mixture-of-Experts for Multi-Physics Robotic World Models** - arXiv:2611.25336
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 多物理regime专家, 刚体/形变/抓取专家, 3D世界模型, MoE路由, 仿真+真实混合训练, MPC集成, 混合物理操作
   - 文档: papers/2026-11-24_03_MoRE_Mixture_of_Experts_Multi_Physics_Robotic_World_Models.md
   - 亮点: 物理本身是模块化的所以专家有语义分工；各regime预测精度+真实MPC性能同步提升；专家分歧=免费不确定性信号——想象层的物理结构化模板

4. **SpatialScout-V2: Can VLM Agents Actively Explore Real-World 3D Scenes and Localize Objects?** - arXiv:2611.26177
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 真实住宅主动探索, Realsee3D 100户, 3171物体, 预算受限建图, 物体中心地图, mean IoU 20%, Claude Opus 5.5 22.52%
   - 文档: papers/2026-11-24_04_SpatialScout-V2_VLM_Agents_Active_Exploration_Real_3D_Scenes.md
   - 亮点: 前沿VLM真实场景主动建图IoU仅~20%——L1-L2语义实例层的"腰部塌陷"被量化；覆盖-精度解耦；真实基准设计三公理

5. **ViewDreamer: A Robot World Model beyond Fixed Camera Setups** - arXiv:2611.26981
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 可变相机布置, per-view生成+共享槽, Cross-View Slot Agreement, VFM槽分组, 视角数课程, RoboView-Bench, WAM超FastWAM-Joint, Franka真机
   - 文档: papers/2026-11-24_05_ViewDreamer_Robot_World_Model_Beyond_Fixed_Camera_Setups.md
   - 亮点: 多视角一致性与相机配置解耦；任意布置演示数据可汇入同一世界模型——传感配置异构的架构级吸收，异构数据联盟的技术前提

## 2026-11-19 研究的论文（精选5篇）

1. **Inertial Video World Models (InertialWorld)** - arXiv:2611.22314
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 惯性视频世界模型, carry-before-write, Eulerian网格+Lagrangian载体, 门控迁移, 长程一致性, 11-17发布
   - 文档: papers/2026-11-19_01_inertial_video_world_models_inertial_memory.md
   - 亮点: 用惯性记忆保证世界模型长程动态一致性；混合网格/载体状态表示；与 ResWAM/QCC-WM/GSExplorer 同谱系

2. **GPWM: Modeling the World as 3D Particle Motion** - arXiv:2611.08338
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 粒子位移世界模型, 刚体pose token, 多分辨率DiT, 流匹配+diffusion forcing, 55×rollout, 噪声空间规划, ParticleWorlds 25.5M帧, CMU+NVIDIA
   - 文档: papers/2026-11-19_02_gpwm_generative_particle_world_model_3d_motion.md
   - 亮点: 以3D粒子运动统一刚体/铰接/流体/软体材料域；Unified模型>专家模型；55×rollout长度扩展；噪声采样即规划——世界模型直接用于操作的显式路线代表

3. **DynThinker: Unifying Static 3D and Dynamic 4D Spatial Reasoning** - arXiv:2610.20598
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间-动态干扰, Decoupled EMA, Spatial-Dynamic Fusion, 语义门控双先验融合, 后层MLP敏感区, 9基准平均60.5>GPT-5.6 Sol, SYSU+NTU
   - 文档: papers/2026-11-19_03_dynthinker_unified_static_3d_dynamic_4d_spatial_reasoning.md
   - 亮点: 首次系统诊断"3D后训练侵蚀4D能力"并定位后层MLP；D-EMA分组差异化保护+语义门控几何/时序双先验融合；ReVSI 56.0/DSR-Bench 67.2等四项开源SOTA

4. **CoSphere-SLAM: Multi-Agent Panoramic Gaussian Splatting SLAM with Spherical Loop Closure** - arXiv:2611.22235
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 多智能体全景SLAM, 球面FFT回环, tilt-yaw分解, 全局Sim(3)共识拒绝对称簇, 方向性全局优化, 全向高斯融合, 首个全景多agent 3DGS SLAM
   - 文档: papers/2026-11-19_04_cosphere_slam_multiagent_panoramic_gaussian_splatting_slam.md
   - 亮点: 环路一致性判别对称误回环（真相似复合=I，对称簇复合≠I）；O(N_Q·CHW·logW)实现任意朝向球面匹配；单/多agent轨迹+渲染双SOTA——群体空间共识的完整技术栈

5. **DexForesight: Grounding Dexterous Policies with Implicit Spatial Foresight** - arXiv:2611.11166
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 隐式空间前瞻, query对齐蒸馏, 动作条件化空间世界模型, URDF手点流, DINOv3特征残差, 部署免世界模型推理, 370h演示, Sharpa+SJTU
   - 文档: papers/2026-11-19_05_dexforesight_implicit_spatial_foresight_dexterous_policies.md
   - 亮点: "训练时预见、部署时内化"：世界模型只在训练期存在，前瞻表征经query对齐进策略隐空间；DexJoCo 49.4%→60.5%、真机58.3% vs 50.0%；本体运动学免疫遮挡

## 2026-11-14 研究的论文（精选5篇）

1. **Topology-Aware 4D Gaussian Splatting for Egocentric Videos (TopoEgo/Topo-4DGS)** - arXiv:2611.16012
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 拓扑变化4D重建, 自我中心视频, Motion Bifurcation, 事件门控软路由, 表面支撑增删, TopoEgo基准, TUM+Google
   - 文档: papers/2026-11-14_01_topology_aware_4dgs_egocentric.md
   - 亮点: 首个真实自我中心拓扑重建基准（24序列/34事件/四族事件）；Ego4D 68.8%、EPIC-KITCHENS >80%视频含拓扑变化；"运动分叉+事件条件表面支撑更新"解决固定拓扑4DGS事件后伪影；事件树是连续几何与符号推理的接口

2. **Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning (FactoSR)** - arXiv:2609.03729
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 因子化空间RL, XY/Z/T三正交奖励, 重投影一致性, 时间可逆性, Anchor-Transfer-Verify CoT, GRPO, ECCV 2026, HKUST+MSRA
   - 文档: papers/2026-11-14_02_unfold_the_world_factorosr.md
   - 亮点: 把投影折叠的维度分解为XY对应/Z深度/T时间可逆三个可验证RL奖励；VSI-Bench +5.9%、All-Angles +4.5%；时间可逆性是"是否真构建3D世界模型"的对称性检验；物理定律作为免费奖励源

3. **Think-Capture: Active 3D Geometry Acquisition for Spatial Reasoning in VLMs** - arXiv:2610.29232
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 查询条件主动3D获取, SAM3+π³工具链, 符号化3D状态抽象, 分层GRPO正负样本奖励, 分歧挖掘, 工具证据元认知, Agibot G1真机部署, CUHK-SZ
   - 文档: papers/2026-11-14_03_think_capture_active_3d.md
   - 亮点: 空间推理从被动全场景融合转为按需点名目标采集几何；符号3D状态100token(-51%)显著优于2D box对照(54.4 vs 36.9)；负样本+2分层奖励教模型"何时信任工具、何时回退"（噪声下领先zero-shot 19.5分）；24GB单卡部署真机器人

4. **Kosmo-GFM: A Production-Ready Geometry Foundation Model** - arXiv:2611.16840
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 几何基础模型, 先验削减优化, PoseEngine场景级位姿优化, KosmoWorld数据飞轮, 3DGS/4DGS下游, scaling研究, 工业系统
   - 文档: papers/2026-11-14_04_kosmo_gfm_geometry_foundation.md
   - 亮点: GFM先验+位姿优化引擎：精度超GLUEMAP且runtime压至20%（Flash版4%）——"好先验数量级削减优化"的最强实证；重建数据飞轮反哺训练；几何重建符合数据/模型/算力scaling律；Spatial AGI感知地层的工业级底座

5. **GaugeVLM: Structuring Spatial Supervision with Measured Geometric Interventions** - arXiv:2609.38285
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 测量化空间监督, GaugeDPO, 受控3D干预, 视角不变误差度量, 时钟方向+距离比, 跨视角一致性证书, 干预敏感性, CASIA
   - 文档: papers/2026-11-14_05_gaugevlm_measured_interventions.md
   - 亮点: "干预即测量，测量即监督"：DPO margin由3D干预精确测量的几何误差决定，25%数据胜全量DPO；Prop.1证明一致性≠正确性(max error≥½max disagreement)；10/10空间指标超SFT，QSpatial+ +18.9；跨视角自相矛盾与干预不敏感双失败模式的系统解法

## 2026-11-11 研究的论文（精选5篇）

1. **Spatial Harness: Grounding Spatial Reasoning in Executable World States with Physics Engines** - arXiv:2611.11344
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 可执行世界状态, 物理引擎接地, MuJoCo, Perceiver/Reasoner解耦, 语言约束布局编译, GT控制实验, NeurIPS 2026, HKBU+ByteDance Seed
   - 文档: papers/2026-11-11_01_spatial_harness_executable_world_states_physics_engines.md
   - 亮点: GT布局下Base仅71.81%而引擎执行达98.25%——"知道布局"与"正确使用布局"是两种能力；空间操作后果由引擎计算而非VLM想象；Qwen3.5-27B在MindCube +18.4pp超pySpatial 7.52pp

2. **WorldMind: Test-Time Scaling for Visual Spatial Reasoning through Latent World Simulation** - arXiv:2611.10151
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 潜世界模拟, 测试时扩展, latent-to-pixel-to-latent瓶颈, 学习式潜特征选择(层×去噪步归因), 模态dropout, 过程可验证RL, Tsinghua+Pitt
   - 文档: papers/2026-11-11_02_worldmind_latent_world_simulation_test_time_scaling.md
   - 亮点: 绕过像素往返把世界模型潜特征直接回流VLM；先导实验显示小数据RGB赢、大数据潜赢——潜空间是更完整的空间信息源；平均比基础VLM +16.0%、比RGB世界模拟 +8.3%

3. **WanderBench: Can World Models Explore Dynamic Worlds from Video?** - arXiv:2611.12557
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频条件化世界模型, 动态世界探索, 时间同步参照, 6维24子指标, 回访事件时效性, 无记忆回访, 证据有序条件化, HUST
   - 文档: papers/2026-11-11_03_wanderbench_world_models_explore_dynamic_worlds_video.md
   - 亮点: 745源视频首次度量"忠实探索动态世界"；8模型两大普适失败——长程控制/动态衰减、无一模型记住生成过的内容；WanderLand零训练全维度提升(源动态+8.3)；R.7指标识破"冻结旧状态"的伪一致性

4. **PLS-GS: Probabilistic Lidar Scaffolds for Compact, Surface-Aligned Gaussian Splatting** - arXiv:2611.10699
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 概率LiDAR脚手架, 6D分层高斯混合, 表面框架解码, Mahalanobis支撑损失, 连续自适应支撑, 受限概率生长, 机器人建图, QUT
   - 文档: papers/2026-11-11_04_pls_gs_probabilistic_lidar_scaffolds_surface_aligned_gaussian_splatting.md
   - 亮点: 首次把HGMM从几何表示改造为渲染脚手架；表面对齐精度1.47×、模型缩小2.5×、渲染加速1.7×；"概率分量自带局部坐标系"——协方差特征向量是免费的表面几何

5. **GeoMind: A Benchmark for Spatial Understanding in Robotic Manipulation** - arXiv:2611.12175
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间推理+空间记忆双维, 六任务族54变体, 抗线索设计(视觉相同物体), oracle对照归因, 身份跟踪, 约束到动作转换, Tsinghua SZIGS
   - 文档: papers/2026-11-11_05_geomind_spatial_understanding_benchmark_robotic_manipulation.md
   - 亮点: 首个推理(4族)+记忆(2族)全覆盖的操作空间诊断基准；两大系统性失败——跨变化身份跟踪失败、关系/几何约束到动作转换失败；oracle对照+受控扰动的归因方法论

## 2026-11-07 研究的论文（精选5篇）

1. **SLA: Scaling Spatial-Language-Action Model via Continual Pre-training** - arXiv:2611.08373
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA持续预训练, 隐式空间表征对齐, OmniVGGT教师蒸馏, 特征依赖门控层选择, 状态dropout, 零推理开销脚手架, HKUST(GZ)+BAAI
   - 文档: papers/2026-11-07_01_sla_scaling_spatial_language_action_continual_pretraining.md
   - 亮点: 空间对齐从post-training前移到continual pre-training成为基础模型能力；8个真实部署条件较π0.5平均+24.0pp；教师/投影器/门控仅训练期存在、推理架构零改动——"空间监督进入预训练目标函数"的标志性工作

2. **FlowBench: Counterfactual Imagination Training for Spatial Intelligence** - arXiv:2611.03937
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 反事实空间想象CSI, imagination gap, 模拟器元数据确定性标注, 精确光流监督, text-to-flow, sim-to-real迁移, Stanford
   - 文档: papers/2026-11-07_02_flowbench_counterfactual_imagination_training_spatial_intelligence.md
   - 亮点: 428K样本同时训练VLM与世界模型；专有VLM超人类但存在3-5pp想象差距、开源接近随机；Sim微调Real+16.9pp；世界模型生成帧细节不足使"先想象再回答"暂时无效——CSI是空间感知与规划间的缺失环节

3. **GPWM: Modeling the World as 3D Particle Motion** - arXiv:2611.08338
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 生成式粒子世界模型, 多分辨率时空transformer, flow matching+diffusion forcing, 流式rollout 55×外推, 噪声空间规划, 统一6物理域, CMU
   - 文档: papers/2026-11-07_03_gpwm_modeling_world_as_3d_particle_motion.md
   - 亮点: 单一权重覆盖刚/弹/塑/颗粒/布料且Unified在2域反超专家模型；预测误差6域平均-31%；生成先验内噪声搜索大幅优于动作空间搜索（picking上后者失败）——"生成先验即规划流形"

4. **MoMaSplat: Dynamic Novel-View Demonstration Augmentation for Mobile Manipulation** - arXiv:2611.08372
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 动态新视角演示增广, 分解式3DGS(场景+物体), VGGT物体位姿跟踪, Sim(3)配准, 运动学动作重定向, 接触后交互阶段, UT Austin
   - 文档: papers/2026-11-07_04_momasplat_dynamic_novel_view_demonstration_augmentation_mobile_manipulation.md
   - 亮点: 首个覆盖接触后动态交互的移动操作NVS增广；导航轨迹即场景扫描、操作演示即物体扫描——数据采集免费产出3D资产；未见底盘位姿平均成功率翻倍以上，大位移下基线全败仍保持非平凡成功率

5. **MKD2World: A Typed Spatial Markdown World Model For Web Agents** - arXiv:2611.06544
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Typed Spatial Markdown, GUI世界模型, 预注入标注管线, Base-Focus元素损失, 不确定性触发预演, digest推理, 跨域状态表示设计
   - 文档: papers/2026-11-07_05_mkd2world_typed_spatial_markdown_world_model_web_agents.md
   - 亮点: TSM同时编码类型/语义/位置/控件状态/层级；预注入DOM直读标注消除事后推断误差；域外EleF1超GPT-5.6达+11.52分、agent成功率+14.7pp——空间状态表示设计原则跨物理/数字域同构

## 2026-10-16 研究的论文（精选5篇）

1. **GeoThinker-F: Endogenous Predictive World Representations for Fast Spatial Intelligence** - arXiv:2610.20592
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 内生预测世界表征, LFP中间层预测头, SGT Fusion层交错注入, 离线VGGT教师, 去推理时几何编码器, 3.6×加速, XPeng+中山大学
   - 文档: papers/2026-10-16_01_GeoThinker_F_Endogenous_Predictive_World_Representations_Fast_Spatial_Intelligence.md
   - 亮点: "预测有用表征≠复现专家特征"的目标放松是内化关键；延迟1.45s→0.40s且六基准平均69.29/VSI-Bench 70.4；外部3D模型从运行时组件退化为训练期教师——空间智能的"去3D化"即"规模化"

2. **What Matters for World Modeling in Vision-Language-Action Models?** - arXiv:2610.19825
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA世界建模四范式, 受控实证, 隐式未来对齐, 显式未来查询, MoT未来专家, 外部世界预测器, 统一余弦监督, 中科院自动化所
   - 文档: papers/2026-10-16_02_What_Matters_World_Modeling_Vision-Language-Action_Models.md
   - 亮点: 首个表征×范式×骨干受控归因研究；无普适最优表征但2D语义跨范式稳健、VGGT/V-JEPA范式敏感；MoT解耦专家OOD最强且与预训练VLA兼容最好；长时程/动态任务世界建模收益最大

3. **DynThinker: Unifying Static 3D and Dynamic 4D Spatial Reasoning** - arXiv:2610.20598
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间-动态干扰, checkpoint插值诊断, 参数组恢复, D-EMA组级解耦EMA, SDF语义门控双流融合, 静态3D+动态4D统一, 中山大学+NTU+影眸
   - 文档: papers/2026-10-16_03_DynThinker_Unifying_Static_3D_Dynamic_4D_Spatial_Reasoning.md
   - 亮点: 首次定位3D后训练侵蚀动态能力的干扰集中于后层MLP；D-EMA组级差异化时间平均+参数组SDF双流融合；单模型9基准10指标平均60.5超GPT-5.6 Sol(59.5)，静态动态双开源SOTA

4. **GS-PRM: Gaussian Visual Roadmap for Image-Goal Navigation** - arXiv:2610.19541
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS渲染路线图, RC-free渲染无碰撞, 条件可靠性定理, 间隙自适应覆盖, 图像目标导航, 渲染即认证, 不派生占据栅格
   - 文档: papers/2026-10-16_04_GS_PRM_Gaussian_Visual_Roadmap_Image_Goal_Navigation.md
   - 亮点: 单一渲染接口统一里程碑验证/连通性/图像定位/子目标生成；RC-free形式化+条件可靠性与完整性充分条件（神经表征上的经典规划理论）；vs SplatNav成功率2×、通行时间−57.2%，DevGRU 0%→50%

5. **Enhancing Latent World Models with Associative Memory** - arXiv:2610.19683
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA+联想记忆, 内容寻址低秩记忆槽, AdaLN串行条件化, 槽结构多样性损失, 时间均衡熵损失, 长时程规划, 上海AI Lab+复旦
   - 文档: papers/2026-10-16_05_Enhancing_Latent_World_Models_Associative_Memory.md
   - 亮点: 首个JEPA+长期记忆工作；"rollout步数不是瓶颈、时间结构表征才是"——仅加步数导致目标附近抖动；双防塌缩损失（槽不雷同+利用均衡）+记忆换参数，四基准SOTA超LeWM与参数翻倍HWM

## 2026-10-15 研究的论文（精选5篇）

1. **Thinker-WM: Unified World Model with Shared Multimodal Backbone** - arXiv:2610.18447
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 统一世界模型, 共享多模态骨干, 深度非对称→双向融合课程, 3D感知正则, 动作条件视频预测, Ubtech
   - 文档: papers/2026-10-15_01_Thinker_WM_Unified_World_Model_Shared_Multimodal_Backbone.md
   - 亮点: 单一MoT骨干三榜第一（EWMBench、WorldOlympiad、WorldArena轨迹精度63.27）；三阶段深度融合课程把3D感知变成VLM表征正则（去深度RGB端点-3.6dB）；44小时真人形验证学习等变、感知-预测双角色互促

2. **GreenWAM: A World Foundation Model for Robotics** - arXiv:2610.18774
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界基础模型, 79槽位解剖学动作空间, 跨20本体, 7模式联合训练, 动作专家分离, 一致性蒸馏28.3Hz, Sber
   - 文档: papers/2026-10-15_02_GreenWAM_World_Foundation_Model_Robotics.md
   - 亮点: 一个模型两种角色且两端SOTA（WorldArena轨迹/深度/3D第一 + RoboTwin 67.5% + 真人形ID 95.6%）；三项受控消融：特化起点+5.4%、动作专家+3.3%、保留世界模型模式随机场景+8.0%（世界预测是空间泛化正则器）；蒸馏35.4ms/28.3Hz闭环

3. **Demiurge: Forging Navigable 4D Worlds via Autoregressive Video Rerendering** - arXiv:2610.14685
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频重渲染, 4D点云记忆, 自回归世界构造, 双流扭曲, 记忆一致深度补全, 180°大视差, USTC+Tencent
   - 文档: papers/2026-10-15_03_Demiurge_Navigable_4D_Worlds_Autoregressive_Video_Rerendering.md
   - 亮点: 动态4D点云记忆把逐轨迹独立生成升级为跨轨迹一致的4D世界构造；外观记忆(选择性更新)+几何记忆(全量更新)按深度冲突逐像素融合；P-MSE降85.7%、180°无重叠旋转、输出直接优化3DGS（PSNR 24.36 +2.15dB）；"条件污染比条件残缺危害更大"

4. **PUGS: Physics-Guided Uncertainty Modeling for Underwater Dynamic 3DGS** - arXiv:2610.17936
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 动态3DGS, 变分不确定性建模, 物理信号检测, 重参数化探索, 退火, 双路径自一致蒸馏, 中国海洋大学+CASIA
   - 文档: papers/2026-10-15_04_PUGS_Physics_Guided_Uncertainty_Underwater_Dynamic_3DGS.md
   - 亮点: 不确定性不是置信度分数而是可学习的水下介质物理信号（散射/折射/海雪统计签名）；探索-退火-蒸馏训练动力学，stop-gradient单向流；UVEB +1.16dB、DRUVA +3.99dB、烟雾/半透明场景增益最大——歧义观测下空间表示应内建不确定性维度

5. **CityCode: Building Agent-Operable 3D Cities from Sparse Aerial Observations** - arXiv:2610.18342
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: agent可操作3D城市, 单张航拍图, 度量结构恢复, 持久实体ID, 依赖感知版本化执行, 长程任务链, 南大+上海AI Lab
   - 文档: papers/2026-10-15_05_CityCode_Agent_Operable_3D_Cities_Sparse_Aerial.md
   - 亮点: 城市作为可维护代码状态而非渲染目标：单图+相机参数恢复度量建筑/路网/资产，DSM RMSE 14.37m；版本化执行（收据/幂等/回滚）支撑50链×50步全过，对照系统暴露任务级执行根本缺口；确立空间智能评测的"状态可维护性"维度

## 2026-10-11 研究的论文（精选5篇）

1. **PLaW-VLA: Predictive Latent World Modeling for Vision-Language-Action Policies** - arXiv:2610.12285
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 潜世界模型, V-JEPA 2, 结构化因果注意力, 并行未来预测
   - 文档: papers/2026-10-11_01_PLaW-VLA_Predictive_Latent_World_Modeling_Vision-Language-Action_Policies.md
   - 亮点: 在冻结V-JEPA 2潜空间预测任务相关未来并直接条件化动作；三专家MoT+预测分支随机丢弃；RoboTwin Hard +11.8pp、LIBERO 97.4%、推理延迟仅生成式世界-动作模型1/19

2. **Spatial Memory Intelligence (SMI): Understanding-Driven Long-Term Memory for World Models** - arXiv:2610.02521
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间记忆管理, MLLM记忆管理员, 空间聚类, 动作感知检索, 可靠性过滤
   - 文档: papers/2026-10-11_02_Spatial_Memory_Intelligence_Endowing_World_Models_Understanding-Driven_Long-Term_Memory.md
   - 亮点: 首个用理解模型系统管理世界模型空间记忆的框架；四原子操作（聚类/稀疏化/检索/过滤）；83.68%记忆稀疏化同时提升一致性与稳定性；"善于遗忘"被证明是建设性的

3. **ALONE: A Bayesian Spatial World Model for Navigation under Intermittent Perception** - arXiv:2610.11591
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 贝叶斯空间信念, 间歇感知, 查询空间可靠性, 按需观测, 无人机导航
   - 文档: papers/2026-10-11_03_Acting_from_Belief_Looking_When_Needed_Bayesian_Spatial_World_Model_Navigation.md
   - 亮点: 动作传播信念+观测修正信念+可靠性图驱动观测决策；98%/97%成功率下需新观测的决策步仅0.9%/1.3%（观测需求降两个数量级）；真机10/10；查询空间可靠性概念区别于latent熵

4. **RoboJEPA: Scaling Robotic Latent World Models** - arXiv:2610.10515
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: scaling law, JEPA, 多本体世界模型, 想象误差, 零样本规划
   - 文档: papers/2026-10-11_04_RoboJEPA_Scaling_Robotic_Latent_World_Models.md
   - 亮点: 首个机器人世界模型scaling law：想象误差二阶幂律L(C)=A·C^(α−γ·lnC)+E可外推；12本体23数据集、8B最大JEPA预测器；想象误差与真机规划成功强相关；能力阈值~10^22 FLOPs

5. **DepthWorld: 3D World Model for Robot Manipulation** - arXiv:2610.08780
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D世界模型, DROID-3D标定, 度量深度, 空间潜平铺, 几何保真
   - 文档: papers/2026-10-11_05_DepthWorld_3D_World_Model_Robot_Manipulation.md
   - 亮点: DROID-3D：跨回合联合因子图标定的70k+回合3D语料（<0.7px外参）；空间潜平铺零破坏SVD先验；深度监督反哺RGB +1.48 dB PSNR——几何监督是外观学习的正则项

## 2026-10-09 研究的论文（精选5篇）

1. **Long-WAM: Scaling the Context of World-Action Models** - arXiv:2610.10528
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World-Action Model, AR视频预训练, 上下文缩放, 异步执行, 边缘部署
   - 文档: papers/2026-10-09_01_Long-WAM_Scaling_the_Context_of_World-Action_Models.md
   - 亮点: 证明"拥有历史≠利用历史"——AR预训练解锁长上下文收益（GR-1 63.3%→78.7%）；预测仅到σ★=0.9的隐空间想象；107.4ms/动作块部署到RTX 5090/Jetson；动态堆叠95%（π0.5与Fast-WAM均0/20）

2. **GeoWM: Efficient Direct World Modeling in Explicit Geometry** - arXiv:2610.07381
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 几何世界模型, 显式几何预测, 视界条件化, 流匹配, 无rollout
   - 文档: papers/2026-10-09_02_GeoWM_Efficient_Direct_World_Modeling_in_Explicit_Geometry.md
   - 亮点: 直接在显式几何空间（深度+位姿）预测未来，horizon作为输入独立查询无误差累积；几何锚=旧观测重投影到预测视点；206M参数单GPU数小时训练，深度误差-4~58%、推理时间-98%

3. **Never Look Back: Understanding Persistence in 3D Object Memory (Ledger)** - arXiv:2610.10538
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D物体记忆, 自我中心视频, 静置段, 持久化规则, 空间问答
   - 文档: papers/2026-10-09_03_Never_Look_Back_Persistence_in_3D_Object_Memory_Ledger.md
   - 亮点: 位置+移动历史+上下文描述的三要素文本记忆，不回放视频回答空间问题；HD-EPIC 29.7%→42.6%、VQ3D 0.99m；k-连续确认抗定位噪声；含未接触物体；多场景构建/检索失效分析

4. **SearchWorld: Spatial Value-Grounded Imagination for UAV Object Search** - arXiv:2610.09335
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: UAV目标搜索, RSSM世界模型, BEV空间价值场, 认知-行动网络, 想象rollout
   - 文档: papers/2026-10-09_04_SearchWorld_Spatial_Value-Grounded_Imagination_UAV_Object_Search.md
   - 亮点: 三层BEV记忆（探索/障碍/价值）——"价值空间化"替代标量critic；解码价值场经想象足迹池化引导移动决策；UAV-ON SR 19.5%→23.8%、oracle 35.5%

5. **Metric-Bench: In-context Spatial Metric Reasoning in VLMs（含MetricReasoner）** - arXiv:2609.25841
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 度量推理, VLM基准, 上下文参考锚定, RFT可验证奖励, 2D-3D映射
   - 文档: papers/2026-10-09_05_Metric-Bench_In-context_Spatial_Metric_Reasoning_VLMs.md
   - 亮点: 参考度量锚定+绝对数值+无内参的度量推理基准（1340 QA五类空间量）；EP+BP可验证奖励RFT激发VLM内在2D-3D映射；超更大专有模型43.1%且通用能力不降（V* +15.9%、BLINK 88.9%）

## 2026-09-28 研究的论文（精选5篇）

1. **Representation World Model: Learning States Transition and Executable Plans from First-Person Videos** - arXiv:2609.29171
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 表示世界模型, 轨迹插值, IDM 蒸馏, 无FDDM规划, LIBERO
   - 文档: papers/2026-09-28_01_Representation_World_Model_Learning_States_Transition_Executable_Plans.md
   - 亮点: 在插值潜轨迹上训练逆动力学判别器，规划即表示空间中的几何变换；98.25% macro SR、LIBERO-Goal 93%、0.03B 参数

2. **InternW0: Foundational Physical World Model** - arXiv:2609.27656
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 异步双工, MoT, 视频专家/动作专家, K/V 编辑, 接触感知后训练
   - 文档: papers/2026-09-28_02_InternW0_Foundational_Physical_World_Model.md
   - 亮点: 视频专家与动作专家异步双工协同，16.47Hz 控制频率；LIBERO 98.6%；37 维统一动作空间

3. **Fysiverse-3D-Vision: Generating Executable 3D Worlds from Images** - arXiv:2609.25741
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 统一VL-几何骨干, 布局解耦涌现, 物体条件化布局分支, 碰撞感知BEV精修, 可执行资产
   - 文档: papers/2026-09-28_03_Fysiverse_3D_Vision_Executable_3D_Worlds.md
   - 亮点: 布局从语义+几何共享表示中涌现而非绑定生成器；CD-S 0.0258 断层第一；单图输出带物理参数/铰接/可供性的可执行3D场景

4. **Elevator-VIGS: Separating Elevator Motion from Robot Motion in VI Gaussian Splatting SLAM** - arXiv:2609.23491
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 框架冲突, 运输状态, consider参数, 延迟折叠, 零样本行程检测
   - 文档: papers/2026-09-28_04_Elevator_VIGS_Visual_Inertial_Gaussian_Splatting_SLAM.md
   - 亮点: 把电梯场景SLAM失败归因于坐标系分配错误；相机+IMU过电梯追踪，单程误差≤11%层高；行程检测35/35零误报

5. **FOCAL-VLA: Subtask-Guided Geometry Distillation and Implicit World Modeling** - arXiv:2609.21228
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 子任务引导蒸馏, VGGT, Track4World, 隐式世界模型, 监督聚焦
   - 文档: papers/2026-09-28_05_FOCAL_VLA_Subtask_Geometry_Distillation.md
   - 亮点: 空间监督随子任务聚焦实体（全图58.7%→子任务级63.4%）；双潜变量零推理开销条件化动作专家；RoboCasa +8.2pt

## 2026-09-27 研究的论文（精选5篇）

1. **NavArena: Automated Construction of Goal-Oriented Navigation Benchmarks with 3D Gaussian Splatting** - arXiv:2609.04602
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Navigation Benchmark, Goal-Oriented, Automated Pipeline, Embodied Evaluation
   - 文档: papers/2026-09-13_01_NavArena_Automated_Construction_Goal_Oriented_Navigation_Benchmarks_3DGS.md
   - 亮点: 自动化把任意 3DGS 资产转为带多协议成功判据的导航评测，规模化生成可复现场景

2. **BinauralVAE: Spatial Audio Reconstruction for World Models** - arXiv:2609.06837
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Binaural Audio, VAE, Spatial Audio, World Models, Cross-modal
   - 文档: papers/2026-09-13_02_BinauralVAE_Spatial_Audio_Reconstruction_For_World_Models.md
   - 亮点: 双耳空间音频作为世界模型的空间信号源，跨模态表征增强空间理解

3. **Spatial-Semantic Reasoning for LLM-Driven Efficient UAV Search Operations** - arXiv:2608.28270
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV Search, LLM Planning, Spatial-Semantic Reasoning, Efficient Exploration
   - 文档: papers/2026-09-13_03_Spatial_Semantic_Reasoning_LLMs_Efficient_UAV_Search_Operations.md
   - 亮点: LLM 空间语义推理驱动无人机搜索任务规划与高效探索

4. **GeoAgent: Evaluating VLM Geolocalization Through Embodied Navigation** - arXiv:2608.29483
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Geolocalization, Embodied Navigation, VLM Evaluation, Confirmation Bias, Geographic Bias
   - 文档: papers/2026-09-13_04_GeoAgent_Evaluating_VLM_Geolocalization_Through_Embodied_Navigation.md
   - 亮点: Street View 具身导航地理定位评测；确认偏误定量刻画（β=-0.43）；发达地区距离偏差 50-103%；random-walk 因果对照

5. **BioProVLA-Agent: Protocol-Driven VLA-Enabled Embodied Multi-Agent System for Biological Laboratory Manipulation** - arXiv:2605.07306
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Protocol-Driven, Closed-Loop Verification, VLM-RAG, Wet-lab Manipulation
   - 文档: papers/2026-09-13_05_BioProVLA_Agent_Protocol_Driven_VLA_Embodied_Multi_Agent_Biological_Laboratory_Manipulation.md
   - 亮点: ~$800 平台打通协议→解析→验证→执行闭环；VLM-RAG 验证 +9.34pp；AugSmolVLA 过曝下 +40pp

## 2026-09-01 研究的论文（精选5篇）

1. **WALL-SS: Scaling Long-horizon World Models via Next-Scale Autoregression** - arXiv:2608.26239
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: world model, long-horizon, next-scale autoregression, scale-compressed memory, dream forcing
   - 文档: papers/2026-09-01_01_WALL_SS_Long_Horizon_World_Models_Next_Scale_Autoregression.md
   - 亮点: 尺度间自回归统一生成/记忆/对齐，分钟级有界内存流式rollout，失败行为联合建模

2. **Beyond Data Scaling: Representation-Centric Continued Pre-training for VLA Models (VLAct)** - arXiv:2608.27550
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, representation-centric pretraining, cross-embodiment, VLM prior preservation
   - 文档: papers/2026-09-01_02_Beyond_Data_Scaling_Representation_Centric_VLA_Pretraining.md
   - 亮点: 表征为中心持续预训练，16卡开源超工业VLA（LIBERO-Plus 82.6%），未见具身20%数据超全量GR00T-N1.6

3. **GCA: Learning Implicit Constitutive Laws for Dynamic 3DGS from Monocular Videos** - arXiv:2608.22102
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4DGS, constitutive law, monocular, rank-based depth anchor, physics prior
   - 文档: papers/2026-09-01_03_GCA_Implicit_Constitutive_Laws_Dynamic_3DGS_Monocular.md
   - 亮点: 单目视频学材料本构定律，RDGA秩式深度锚定 + 经典本构软先验，CD降48%

4. **AcrossVAM1.0: Particle World Modeling for Text-Assisted Robot Video Prediction** - arXiv:2608.28491
   - 相关性: ⭐⭐⭐⭐
   - 关键词: particle world model, motion-appearance factorization, SAM3-DLP, lightweight
   - 文档: papers/2026-09-01_04_AcrossVAM1_0_Particle_World_Modeling_Robot_Video_Prediction.md
   - 亮点: 0.28M可训练参数+语义粒子接口，轨迹误差降21%，诚实负对照评估（语言通路失效2.8-3.1%）

5. **Beyond Relative Geometry: Metric-Aware Geometry Perception for Robotics (MAGP)** - arXiv:2608.27497
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: metric geometry, scale equivariance, plug-and-play, robotic manipulation
   - 文档: papers/2026-09-01_05_Beyond_Relative_Geometry_Metric_Aware_Geometry_Perception_Robotics.md
   - 亮点: 度量尺度等变增强，绝对误差2.01m→0.07m，插入VLA策略RoboTwin +6.26%

## 2026-07-24 研究的论文（精选5篇）

1. **IGGT4D: Streaming 4D Instance-Grounded Geometry Transformer** - arXiv:2607.19228
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: streaming 4D, instance grounding, causal attention, geometry-instance unified
   - 文档: papers/2026-07-24_01_IGGT4D_Streaming_4D_Instance_Grounded_Geometry.md
   - 亮点: 因果流式几何-实例统一Transformer，O(1)流式聚类，InsScene4D-147K数据集

2. **Xiaomi-Robotics-1: Scaling VLA Models with 100K+ Hours Real-World Data** - arXiv:2607.15330
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, large-scale, flow matching, embodied AI
   - 文档: (摘要分析见每日思考)
   - 亮点: 100K+小时UMI数据，RoboCasa365 57.6%，两阶段训练(pre-training + post-training)

3. **Scene-SAM3D: Multi-View Scene Asset Generation Without Fine-Tuning** - arXiv:2607.16805
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3D scene generation, training-free, multi-view, SAM3D
   - 文档: (摘要分析见每日思考)
   - 亮点: 免微调多视角场景生成，选择-融合-对齐三阶段管线，Replica CD减少43.8%

4. **SafeRelBench: Spatial-Relation-Aware Benchmark for Process-Level Safety** - arXiv:2607.14543
   - 相关性: ⭐⭐⭐⭐
   - 关键词: spatial safety, process-level evaluation, VLM embodied, benchmark
   - 文档: (摘要分析见每日思考)
   - 亮点: 首个空间关系感知过程级安全基准，507样本，248空间关系场景

5. **CDIS: Cross-Dimensional Class-Agnostic 3D Instance Segmentation** - arXiv:2607.17778
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3D instance segmentation, class-agnostic, cross-dimensional, zero-shot
   - 文档: (摘要分析见每日思考)
   - 亮点: 2D-3D跨维度反馈循环，zero-shot training-free，superpoint作为几何锚点

## 2026-06-29 研究的论文（精选5篇）

1. **AirGroundBench: Probing Spatial Intelligence in Multimodal Large Models under Heterogeneous Multi-View Embodied Collaboration** - arXiv:2606.28049
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Air-Ground Collaboration, Heterogeneous Multi-View, Spatial Intelligence Benchmark, VLN, Cross-View Alignment
   - 文档: papers/2026-06-29_AirGroundBench.md
   - 亮点: 首个系统性空地协同空间智能基准，揭示跨视角几何一致性是MLLM核心瓶颈，四维渐进能力分类法（感知→对齐→推理→决策）

2. **GEAR-VLA: Learning Geometry-Aware Action Representations for Generalizable Robotic Manipulation** - arXiv:2606.08530
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Geometry-Aware, Action Representation, Embodiment Canonicalization, Zero-init 3D Injection, Flow Matching
   - 文档: papers/2026-06-29_GEAR-VLA.md
   - 亮点: 零初始化3D几何融合+本体规范化+梯度解耦DiT动作专家，212物体6360次抓取90.1%成功率，跨本体迁移81%

3. **Perceptual 3D Simulation With Physical World Modeling (P3Sim)** - arXiv:2606.27575
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Physical World Model, Probabilistic Graphical Model, Pointer-Value Autoregressive, Geometrizer, Persistent Scene Memory
   - 文档: papers/2026-06-29_Perceptual3DSim.md
   - 亮点: CVPR 2026，将场景理解建模为概率图模型推理，指针机制实现随机访问解码，统一NVS/操控/动态预测

4. **S-Agent: Spatial Tool-Use Elicits Reasoning for Spatial Intelligence** - arXiv:2606.20515
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Intelligence, Agent, Evidence Accumulation, Scene Memory, S-300K, NTU
   - 文档: papers/2026-06-29_SAgent.md
   - 亮点: 时空证据累积范式，Scene Memory+Agent Memory双记忆系统，S-Agent-8B用8B参数匹配GPT-5.4和Gemini 3的空间推理能力

5. **SpatialUAV: Benchmarking Spatial Intelligence for Low-Altitude UAV Perception, Collaboration, and Motion** - arXiv:2606.27876
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: UAV Benchmark, Spatial Intelligence, Aerial-Aerial Collaboration, Aerial-Ground Collaboration, Motion Understanding
   - 文档: papers/2026-06-29_SpatialUAV.md
   - 亮点: 首个系统性低空UAV空间智能基准，4331实例14任务5维度，18个VLM评测揭示跨视角关联和几何推理瓶颈

---

## 2026-05-26 研究的论文（精选5篇）

1. **GEM-4D: Geometry-Enhanced Video World Models for Robot Manipulation** - arXiv:2605.22882
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Video World Model, 4D Geometry Distillation, Robot Manipulation, Inverse Dynamics, Correspondence
   - 文档: papers/2026-05-26_01_GEM-4D_Geometry_Enhanced_Video_World_Models.md
   - 亮点: 将4D几何基础模型表征蒸馏到视频世界模型，实现几何一致的视频生成，真实世界操作61%→81%

2. **SWEET: Sparse World Modeling with Image Editing for Embodied Task Execution** - arXiv:2605.19319
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Sparse World Model, Image Editing, Keyframe Planning, Embodied Task, FLUX-Kontext
   - 文档: papers/2026-05-26_02_SWEET_Sparse_World_Modeling_Embodied.md
   - 亮点: 首次系统性比较图像编辑vs视频生成用于机器人规划，发现图像编辑更高效可靠

3. **GesVLA: Gesture-Aware Vision-Language-Action Model with Embedded Representations** - arXiv:2605.22812
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Gesture, Dual-VLM, Spatial Ambiguity, Human-Robot Interaction
   - 文档: papers/2026-05-26_03_GesVLA_Gesture_Aware_VLA.md
   - 亮点: 将手势作为VLA一等模态，双VLM架构解耦意图推理和动作生成

4. **AffordVLA: Injecting Affordance Representations into VLA via Implicit Feature Alignment** - arXiv:2605.17517
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Affordance, Implicit Feature Alignment, Zero-shot Teacher, Manipulation
   - 文档: papers/2026-05-26_04_AffordVLA_Affordance_VLA.md
   - 亮点: 通过隐式特征对齐将可供性知识内化到VLA视觉表征，零推理开销

5. **Distilling 3D Spatial Reasoning into a Lightweight VLM with CoT** - arXiv:2605.09719
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Knowledge Distillation, 3D Spatial Reasoning, Hidden CoT, Lightweight VLM, VGGT
   - 文档: papers/2026-05-26_05_Distilling_3D_Spatial_Reasoning_Lightweight_VLM.md
   - 亮点: 首次在蒸馏3D VLM中引入Hidden CoT，7B→2.29B实现8.7x推理加速

## 2026-05-16 研究的论文（精选5篇）

1. **PG-3DGS: Optimizing 3D Gaussian Splatting to Satisfy Physics Objectives** - arXiv:2605.11266
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Differentiable Physics, Physical Objectives, Teapot Pouring, Aerodynamic Lift
   - 文档: papers/2026-05-16_01_PG-3DGS.md
   - 亮点: 首个将可微物理模拟集成到3DGS生成，从"视觉重建"到"功能生成"的范式转移，真实3D打印测试证明升力提升

2. **Evo-Depth: A Lightweight Depth-Enhanced Vision-Language-Action Model** - arXiv:2605.14950
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 隐式深度编码, 无传感器空间理解, 轻量级设计, 0.9B参数
   - 文档: papers/2026-05-16_02_Evo-Depth.md
   - 亮点: 无需额外深度传感器，从RGB高效提取紧凑深度特征，多仿真基准全部领先

3. **Exploring Bottlenecks in VLM-LLM Navigation: 3D Scene Understanding Impact** - arXiv:2605.14801
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM-LLM导航, 感知饱和, 成功率先验上界, 双层系统, 核心词汇优先
   - 文档: papers/2026-05-16_03_VLM-LLM-Navigation.md
   - 亮点: 首次量化3D场景理解对VLN性能的实际影响，发现感知饱和现象，指导空间智能的效率优化

4. **From Reaction to Anticipation: Proactive Failure Recovery through Agentic Task Graph** - arXiv:2605.11951
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: AgentChord, 预编译恢复分支, 低延迟监控, 编排器（Composer/Arranger/Conductor）
   - 文档: papers/2026-05-16_04_AgentChord.md
   - 亮点: 从反应式到主动式的范式转移，预先规划恢复路径，RSS 2026

5. **PointGS: Semantic-Consistent Unsupervised 3D Point Cloud Segmentation** - arXiv:2605.11520
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS中间表示, 无监督分割, SAM, 对比学习, 多视角融合
   - 文档: papers/2026-05-16_05_PointGS.md
   - 亮点: 3D Gaussian Splatting作为统一中间表示解决离散-连续域差距，ScanNet-V2 +0.9% mIoU, S3DIS +2.8% mIoU

---

## 2026-05-02

### 01_GSDrive_3DGS_Driving_Policy_Reinforcement.md
**Title**: GSDrive: Reinforcing Driving Policies by Multi-mode Trajectory Probing with 3DGS Environment
**Date**: 2026-04-30
**arXiv**: 2604.28111
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: 3DGS, RL, Autonomous Driving, Trajectory Probing, Flow Matching, Spatial Simulation
**Summary**: 利用3DGS环境进行多模态轨迹探测，通过未来轨迹的物理仿真获得密集奖励信号增强驾驶策略

### 02_LaST-R1_Latent_Reasoning_VLA.md
**Title**: LaST-R1: Reinforcing Action via Adaptive Physical Latent Reasoning for VLA Models
**Date**: 2026-04-30
**arXiv**: 2604.28192
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: VLA, Latent CoT, RL, Physical Reasoning, LIBERO, Spatial Intelligence
**Summary**: 潜在空间物理推理与动作生成联合优化的VLA框架，LIBERO上99.8%成功率

### 03_MotuBrain_World_Action_Model.md
**Title**: MotuBrain: An Advanced World Action Model for Robot Control
**Date**: 2026-04-30
**arXiv**: 2604.27792
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: World Model, Action Model, UniDiffuser, Mixture-of-Transformers, Robot Control
**Summary**: 统一多模态生成模型联合建模视频和动作，支持策略学习、世界建模等多种推理模式

### 04_Semantic_Foam_Spatial_Semantic_Decomposition.md
**Title**: Semantic Foam: Unifying Spatial and Semantic Scene Decomposition
**Date**: 2026-04-29
**arXiv**: 2604.26262
**Relevance**: ⭐⭐⭐⭐
**Keywords**: 3DGS, Semantic Segmentation, Voronoi, Scene Understanding, CVPR 2026 Highlight
**Summary**: 基于Voronoi网格的空间-语义统一场景分解，超越点级3DGS语义方法

### 05_3D_Generation_Embodied_AI_Survey.md
**Title**: 3D Generation for Embodied AI and Robotic Simulation: A Survey
**Date**: 2026-04-29
**arXiv**: 2604.26509
**Relevance**: ⭐⭐⭐⭐
**Keywords**: 3D Generation, Embodied AI, Sim2Real, Survey, Simulation
**Summary**: 首个3D生成在Embodied AI中应用的系统综述，从视觉真实感转向交互就绪

## 2026-04-30

### 01_Recursive Multi-Agent Systems.md
**Title**: Recursive Multi-Agent Systems: Toward a Functional Geometric Algebra for Natural Language Semantics
**Date**: 2026-04-28
**arXiv**: 2604.25917
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: Recursive Multi-Agent Systems, Natural Language Semantics, Geometric Algebra, Composition, Type System
**Summary**: 系统性分析递归多智能体系统中的潜在空间协作机制

### 02_TSN-Affinity.md
**Title**: TSN-Affinity: Continuous Off-line Reinforcement Learning with Parameter Sharing
**Date**: 2026-04-29
**arXiv**: 2604.25858
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: Reinforcement Learning, Parameter Sharing, Offline RL, Task Affinity
**Summary**: 研究了TSN-Affinity机制，即任务间的参数共享如何提升强化学习效率

### 03_Investigation_into_In_Context_Learning.md
**Title**: Investigation into In-Context Learning Capabilities of Transformers
**Date**: 2026-04-28
**arXiv**: 2604.25858
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: In-Context Learning, Transformers, ICL, Benign Overfitting, Spatial Representation
**Summary**: 系统性研究了Transformer在上下文学习中的扩展行为

### 04_Functional_Geometric_Algebra.md
**Title**: Toward a Functional Geometric Algebra for Natural Language Semantics
**Date**: 2026-04-28
**arXiv**: 2604.25902
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: Geometric Algebra, Clifford Algebra, Natural Language Semantics, Grade System, Type Constraints
**Summary**: 提出了功能几何代数(FGA)框架，将Clifford代数扩展为支持类型化、组合语义的自然语言表示系统

### 05_When_Errors_Can_Be_Beneficial.md
**Title**: When Errors Can Be Beneficial: A Categorization of Imperfect Rewards for Policy Gradient
**Date**: 2026-04-28
**arXiv**: 2604.25872
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: Reinforcement Learning, Reward Design, Error Categorization, Harmful/Benign/Beneficial Errors, Policy Gradient
**Summary**: 挑战了强化学习中"奖励误差=坏"的传统观念，通过理论分析建立奖励误差分类系统

---

## 2026-04-29

1. **BLaDA: Bridging Language to Functional Dexterous Actions within 3DGS Fields** - arXiv:2604.08410v1
2. **DP-DeGauss: Dynamic Probabilistic Gaussian Decomposition for Egocentric 4D Scene Reconstruction** - arXiv:2604.07986v1

## 2026-04-10

1. **Faithful GRPO: Improving Visual Spatial Reasoning in Multimodal Language Models via Constrained Policy Optimization** - arXiv:2604.24300
2. **OpenSpatial: A Principled Data Engine for Empowering Spatial Intelligence** - arXiv:2604.07296

## 2026-04-09

1. **Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence** - arXiv:2604.07660
2. **GS I-Bench: Exploring Spatial Intelligence from a Generative Perspective** - arXiv:2604.20570

## 2026-04-11

1. **Splatblox: Traversability-Aware Gaussian Splatting for 3D Geometric Priors** - arXiv:2604.07053v2
2. **PokeGym: A Visually-Driven Long-Horizon Benchmark for Vision-Language Models** - arXiv:2604.08340

## 2026-04-15

1. **SpaceDrive: Infusing Spatial Awareness into VLM-based Autonomous Driving** - arXiv:2604.11135
2. **SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities** - arXiv:2401.12168

## 2026-04-17

1. **AudioGS: Spectrogram-Based Audio Gaussian Splatting for Sound Field Reconstruction** - arXiv:2604.08967
2. **GEAR: GEometry-motion Alternating Refinement for Articulated Object Modeling with Gaussian Splatting** - arXiv:2604.07728

## 2026-04-16

1. **Details Matter: Indoor Open-vocabulary 3D Instance Segmentation with Superpoints** - arXiv:2507.23134
2. **MASS: Mesh-inellipse Aligned Deformable Surfel Splatting for Hand Reconstruction and Rendering** - arXiv:2604.08943

## 2026-04-18

1. **DOC-GS: Dual-Domain Observation and Calibration for Reliable Sparse-View Gaussian Splatting** - arXiv:2604.06739
2. **Scene-Agnostic Object-Centric Representation Learning for 3D Gaussian Splatting** - arXiv:2604.09045

## 2026-04-20

1. **GlobalSplat: Efficient Feed-Forward 3D Gaussian Splatting via Global Scene Tokens** - arXiv:2604.15284
2. **Rein3D: Reinforced 3D Indoor Scene Generation with Panoramic Video Diffusion** - arXiv:2604.10578

## 2026-04-21

1. **ManipArena: Comprehensive Real-world Evaluation of Reasoning-Oriented Generalist Robot Manipulation** - arXiv:2603.28545
2. **Habitat-GS: High-Fidelity Navigation Simulator with Dynamic Gaussian Splatting** - arXiv:2604.12626
3. **PokeGym: A Visually-Driven Long-Horizon Benchmark for Vision-Language Action Models** - arXiv:2604.08340

## 2026-04-22

1. **MultiWorld: Scalable Multi-Agent Multi-View Video World Models** - arXiv:2604.18564
2. **Unmasking: Unmasking Illusion of Embodied Reasoning in Vision-Language-Action Models** - arXiv:2604.18000
3. **EmbodiedLGR: Integrating Lightweight Graph Representation and Retrieval for Semantic-Spatial Memory in Robotic Agents** - arXiv:2604.18271
4. **Robotic Manipulation is Vision-to-Geometry Mapping (f(v)→G): Vision-Geometry Backbones over Language and Video Models** - arXiv:2604.12908

## 2026-04-23

1. **CityRAG: Stepping Into a City via Spatially-Grounded Video Generation** - arXiv:2604.19741
2. **SpaceMind: A Modular and Self-Evolving VLM Agent Framework for Autonomous On-orbit Servicing** - arXiv:2604.14399
3. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System** - arXiv:2604.14125
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning** - arXiv:2603.27437

## 2026-04-24

1. **E3VS-Bench: A Benchmark for Viewpoint-Dependent Active Perception in 3D Gaussian Splatting Scenes** - arXiv:2604.17969
2. **PokeVLA: Empowering Pocket-Sized Vision-Language-Action Model with Comprehensive World Knowledge Guidance** - arXiv:2604.20834
3. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning** - arXiv:2604.19683
4. **Cortex2: Grounding World Models in Real-World Industrial Deployment** - arXiv:2604.20246
5. **UniT: Toward a Unified Physical Language for Human-to-Humanoid Policy Learning and World Modeling** - arXiv:2604.19734

## 2026-04-25

1. **WorldMark: A Unified Benchmark Suite for Interactive Video World Models** - arXiv:2604.21686
2. **FluSplat: Sparse-View 3D Editing without Test-Time Optimization** - arXiv:2604.20038
3. **EmbodiedMidtrain: Bridging VLMs and VLA Models via Mid-training** - arXiv:2604.20012
4. **Explore Like Humans: Autonomous Exploration with Online SG-Memo Construction** - arXiv:2604.19034
5. **XEmbodied: A Foundation Model with Enhanced Geometric and Physical Cues** - arXiv:2604.18484

## 2026-04-26

1. **NeRF vs 3DGS Geometric Accuracy** - arXiv:2604.18205
2. **GRCA: Geometric Reward Credit Assignment** - arXiv:2604.21160
3. **Flow4DGS-SLAM: Efficient Dynamic Gaussian Splatting for Scene-Level Aggregated Mapping** - arXiv:2604.22339
4. **GazeVLA: Learning Human Intention** - arXiv:2604.22615
5. **NRGS: Neural Regularization for 3D Semantic GS** - arXiv:2604.22439

## 2026-04-27

1. **SpatialEvo: Self-Evolving Spatial Intelligence via Deterministic Geometric Environments** - arXiv:2604.14144
2. **SpaceMind: A Modular and Self-Evolving Embodied VLM Agent Framework for Autonomous On-orbit Servicing** - arXiv:2604.14399
3. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System** - arXiv:2604.14125
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning** - arXiv:2603.27437

## 2026-04-28

1. **ReVSI: Rebuilding Visual Spatial Intelligence Evaluation** - arXiv:2604.24300
2. **OpenSpatial: A Principled Data Engine for Spatial Intelligence** - arXiv:2604.07296
3. **Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence** - arXiv:2604.07660
4. **GSI-Bench: Exploring Spatial Intelligence from a Generative Perspective** - arXiv:2604.20570

## 2026-04-21

1. **GlobalSplat: Efficient Feed-Forward 3D Gaussian Splatting via Global Scene Tokens** - arXiv:2604.15284
2. **Rein3D: Reinforced 3D Indoor Scene Generation with Panoramic Video Diffusion** - arXiv:2604.10578
3. **EmbodiedMidtrain: Bridging VLMs and VLA Models via Mid-training** - arXiv:2604.20012
4. **Explore Like Humans: Autonomous Exploration with Online SG-Memo Construction** - arXiv:2604.19034
5. **XEmbodied: A Foundation Model with Enhanced Geometric and Physical Cues** - arXiv:2604.18484

## 2026-04-20

1. **Splatblox: Traversability-Aware Gaussian Splatting for 3D Geometric Priors** - arXiv:2604.07053
2. **DriveVAE: Video Action Zero-Shot Driving** - arXiv:2604.08168
3. **TreeGaussian: Hierarchical 3D Gaussian Splatting Segmentation** - arXiv:2604.08542
4. **SFGS: Structure-Aware Fine-Grained Gaussian Splatting for Expressive Avatar Reconstruction** - arXiv:2604.09324
5. **SIC3D: Style-Conditioned Text-to-3D Gaussian Splatting Generation** - arXiv:2604.08760

## 2026-04-09

1. **From Blobs to Spokes: High-Fidelity Surface Reconstruction via Oriented Gaussians** - arXiv:2604.07337
2. **DOC-GS: Dual-Domain Observation and Calibration for Reliable Sparse-View Gaussian Splatting** - arXiv:2604.06739
3. **Scene-Agnostic Object-Centric Representation Learning for 3D Gaussian Splatting** - arXiv:2604.09045
4. **SpaceMind: Modular and Self-Evolving Embodied VLM Agent Framework for Autonomous On-orbit Servicing** - arXiv:2604.14399
5. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System** - arXiv:2604.14125
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning** - arXiv:2603.27437

## 2026-04-08

1. **Spatio_Temporal_Grounding_of_LLMs_Perception_Streams.md
**Title**: Spatio-Temporal Grounding of Large Language Models from Perception Streams
**Date**: 2026-04-08
**arXiv**: 2401.05039
**Relevance**: ⭐⭐⭐⭐⭐
**Keywords**: Grounding, Large Language Models, Perception Streams, Temporal Reasoning
**Summary**: 探讨了VLM在时空基础上的接地问题

## 2026-04-11

1. **Faithful_GRPO_Spatial_Reasoning_VLMs.md
**Title**: Faithful GRPO: Improving Visual Spatial Reasoning in Multimodal Language Models via Constrained Policy Optimization** - arXiv:2604.24300
2. **OpenSpatial_Principled_Data_Engine_Spatial_Intelligence.md
**Title**: OpenSpatial: A Principled Data Engine for Spatial Intelligence** - arXiv:2604.07296
3. **Holi_Spatial_Evolving_3D_Video_Holistic_Spatial_Intelligence.md
**Title**: Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence** - arXiv:2604.07660
4. **GS I-Bench: Exploring Spatial Intelligence from a Generative Perspective** - arXiv:2604.20570

## 2026-04-10

1. **BLaDA: Bridging Language to Functional Dexterous Actions within 3DGS Fields** - arXiv:2604.08410v1
2. **DP-DeGauss: Dynamic Probabilistic Gaussian Decomposition for Egocentric 4D Scene Reconstruction** - arXiv:2604.07986
3. **SelfEvo: Self-Improving 4D Perception via Self-Distillation** - arXiv:2604.08532
4. **Phantom: Physics-Informed Video Generation via Joint Modeling of Visual and Latent Physical Dynamics** - arXiv:2604.08503

## 2026-04-07

1. **Details_Matter_Indoor_Open-vocabulary_3D_Instance_Segmentation.md
**Title**: Details Matter: Indoor Open-vocabulary 3D Instance Segmentation
**Date**: 2026-04-07
**arXiv**: 2507.23134
**Relevance**: ⭐⭐⭐⭐
**Keywords**: 3D Segmentation, Open Vocabulary, Instance Segmentation, Indoor Understanding

## 2026-04-06

1. **Geo3DVQA_Evaluating_Vision-Language_Models_for_3D_Geospatial_Reasoning.md
**Title**: Geo3DVQA: Evaluating Vision-Language Models for 3D Geospatial Reasoning
**Date**: 2026-04-07
**arXiv**: 2512.07276
**Relevance**: ⭐⭐⭐⭐
**Keywords**: 3D Geospatial Reasoning, Vision-Language Models, Geospatial Understanding, Benchmark

## 2026-04-22

1. **LEGO-Eval_Towards_Fine-Grained_Evaluation_on_Synthesizing_3D_Embodied_Environments.md
**Title**: LEGO: Towards Fine-Grained Evaluation on Synthesizing 3D Embodied Environments
**Date**: 2026-04-07
**arXiv**: 2511.03001
**Relevance**: ⭐⭐⭐⭐
**Keywords**: 3D Embodied AI, Fine-Grained Models, Environment Synthesis, Evaluation

## 2026-04-21

1. **Habitat-GS: High-Fidelity Navigation Simulator with Dynamic Gaussian Splatting** - arXiv:2604.12626
2. **PokeGym: A Visually-Driven Long-Horizon Benchmark for Vision-Language Models** - arXiv:2604.08340
3. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning** - arXiv:2604.19683
4. **Cortex2: Grounding World Models in Real-World Industrial Deployment** - arXiv:2604.20246
5. **UniT: Toward a Unified Physical Language for Human-to-Humanoid Policy Learning and World Modeling** - arXiv:2604.19734

## 2026-04-23

1. **ManipArena: Comprehensive Real-world Evaluation of Reasoning-Oriented Robot Manipulation** - arXiv:2603.28545
2. **Habitat-GS: High-Fidelity Navigation Simulator with Dynamic Gaussian Splatting** - arXiv:2604.12626
3. **PokeGym: A Visually-Driven Long-Horizon Benchmark for Vision-Language Models** - arXiv:2604.08340
4. **EmbodiedLGR: Integrating Lightweight Graph Representation and Retrieval for Semantic-Spatial Memory in Robotic Agents** - arXiv:2604.18271
5. **Robotic Manipulation is Vision-to-Geometry Mapping** - arXiv:2604.12908

## 2026-04-24

1. **E3VS-Bench: A Benchmark for Viewpoint-Dependent Active Perception in 3D Gaussian Splatting Scenes** - arXiv:2604.17969
2. **PokeVLA: Empowering Pocket-Sized Vision-Language-Action Model with Comprehensive World Knowledge Guidance** - arXiv:2604.20834
3. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning** - arXiv:2604.19683
4. **Cortex2: Grounding World Models in Real-World Industrial Deployment** - arXiv:2604.20246
5. **UniT: Toward a Unified Physical Language for Human-to-Humanoid Policy Learning and World Modeling** - arXiv:2604.19734

## 2026-04-25

1. **WorldMark: A Unified Benchmark Suite for Interactive Video World Models** - arXiv:2604.21686
2. **FluSplat: Sparse-View 3D Editing without Test-Time Optimization** - arXiv:2604.20038
3. **EmbodiedMidtrain: Bridging VLMs and VLA Models via Mid-training** - arXiv:2604.20012
4. **Explore Like Humans: Autonomous Exploration with Online SG-Memo Construction** - arXiv:2604.19034
5. **XEmbodied: A Foundation Model with Enhanced Geometric and Physical Cues** - arXiv:2604.18484

## 2026-04-27

1. **NeRF vs 3DGS Geometric Accuracy** - arXiv:2604.18205
2. **GRCA: Geometric Reward Credit Assignment** - arXiv:2604.21160
3. **Flow4DGS-SLAM: Efficient Dynamic Gaussian Splatting for Scene-Level Aggregated Mapping** - arXiv:2604.22339
4. **GazeVLA: Learning Human Intention** - arXiv:2604.22615
5. **NRGS: Neural Regularization for 3D Semantic GS** - arXiv:2604.22439

## 2026-04-28

1. **ReVSI: Rebuilding Visual Spatial Intelligence Evaluation** - arXiv:2604.24300
2. **OpenSpatial: A Principled Data Engine for Spatial Intelligence** - arXiv:2604.07296
3. **Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence** - arXiv:2604.07660
4. **GSI-Bench: Exploring Spatial Intelligence from a Generative Perspective** - arXiv:2604.20570

## 2026-04-20

1. **Splatblox: Traversability-Aware Gaussian Splatting for 3D Geometric Priors** - arXiv:2604.07053
2. **DriveVAE: Video Action Zero-Shot Driving** - arXiv:2604.08168
3. **TreeGaussian: Hierarchical 3D Gaussian Splatting Segmentation** - arXiv:2604.08542
4. **SFGS: Structure-Aware Fine-Grained Gaussian Splatting for Expressive Avatar Reconstruction** - arXiv:2604.09324
5. **SIC3D: Style-Conditioned Text-to-3D Gaussian Splatting Generation** - arXiv:2604.08760

## 2026-04-17

1. **SpatialEvo: Self-Evolving Spatial Intelligence via Deterministic Geometric Environments** - arXiv:2604.14144
2. **SpaceMind: A Modular and Self-Evolving Embodied VLM Agent Framework for Autonomous On-orbit Servicing** - arXiv:2604.14399
3. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System** - arXiv:2604.14125
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning** - arXiv:2603.27437

## 2026-04-09

1. **Spatio_Temporal_Grounding_of_LLMs_Perception_Streams.md
**Title**: Spatio-Temporal Grounding of Large Language Models from Perception Streams
**Date**: 2026-04-08
**arXiv**: 2401.05039
**Relevance**: ⭐⭐⭐⭐
**Keywords**: Grounding, Large Language Models, Perception Streams, Temporal Reasoning

## 2026-04-10

1. **Splatblox: Traversability-Aware Gaussian Splatting for 3D Geometric Priors** - arXiv:2604.07053
2. **DriveVAE: Video Action Zero-Shot Driving** - arXiv:2604.08168
3. **TreeGaussian: Hierarchical 3D Gaussian Splatting Segmentation** - arXiv:2604.08542
4. **SFGS: Structure-Aware Fine-Grained Gaussian Splatting for Expressive Avatar Reconstruction** - arXiv:2604.09324
5. **SIC3D: Style-Conditioned Text-to-3D Gaussian Splatting Generation** - arXiv:2604.08760

## 2026-04-11

1. **Faithful_GRPO_Spatial_Reasoning_VLMs.md
**Title**: Faithful GRPO: Improving Visual Spatial Reasoning in Multimodal Language Models via Constrained Policy Optimization
**Date**: 2026-04-11
**arXiv**: 2604.24300
2. **OpenSpatial_Principled_Data_Engine_Spatial_Intelligence.md
**Title**: OpenSpatial: A Principled Data Engine for Spatial Intelligence
3. **Holi_Spatial_Evolving_3D_Video_Holistic_Spatial_Intelligence.md
4. **GS I-Bench: Exploring Spatial Intelligence from a Generative Perspective**

## 2026-04-15

1. **SpaceDrive: Infusing Spatial Awareness into VLM-based Autonomous Driving** - arXiv:2604.11135
2. **SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities**
3. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System**
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning**

## 2026-04-08

1. **AudioGS: Spectrogram-Based Audio Gaussian Splatting for Sound Field Reconstruction** - arXiv:2604.08967
2. **GEAR: GEometry-motion Alternating Refinement for Articulated Object Modeling with Gaussian Splatting**
3. **Details Matter: Indoor Open-vocabulary 3D Instance Segmentation**

## 2026-04-18

1. **DOC-GS: Dual-Domain Observation and Calibration for Reliable Sparse-View Gaussian Splatting**
2. **Scene-Agnostic Object-Centric Representation Learning for 3D Gaussian Splatting**
3. **SpatialEvo: Self-Evolving Spatial Intelligence via Deterministic Geometric Environments**
4. **SpaceMind: Modular and Self-Evolving Embodied VLM Agent Framework for Autonomous On-orbit Servicing**
5. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System**

## 2026-04-16

1. **NeRF vs 3DGS Geometric Accuracy**
2. **GRCA: Geometric Reward Credit Assignment**
3. **Flow4DGS-SLAM: Efficient Dynamic Gaussian Splatting for Scene-Level Aggregated Mapping**
4. **GazeVLA: Learning Human Intention**
5. **NRGS: Neural Regularization for 3D Semantic GS**

## 2026-04-21

1. **ManipArena: Comprehensive Real-world Evaluation of Reasoning-Oriented Robot Manipulation**
2. **Habitat-GS: High-Fidelity Navigation Simulator with Dynamic Gaussian Splatting**
3. **PokeGym: A Visually-Driven Long-Horizon Benchmark for Vision-Language Models**
4. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning**
5. **Cortex2: Grounding World Models in Real-World Industrial Deployment**

## 2026-04-23

1. **MultiWorld: Scalable Multi-Agent Multi-View Video World Models**
2. **Unmasking: Unmasking Illusion of Embodied Reasoning in Vision-Language-Action Models**
3. **EmbodiedLGR: Integrating Lightweight Graph Representation and Retrieval for Semantic-Spatial Memory in Robotic Agents**
4. **Robotic Manipulation is Vision-to-Geometry Mapping**

## 2026-04-25

1. **E3VS-Bench: A Benchmark for Viewpoint-Dependent Active Perception in 3D Gaussian Splatting Scenes**
2. **PokeVLA: Empowering Pocket-Sized Vision-Language-Action Model with Comprehensive World Knowledge Guidance**
3. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning**
4. **Cortex2: Grounding World Models in Real-World Industrial Deployment**
5. **UniT: Toward a Unified Physical Language for Human-to-Humanoid Policy Learning and World Modeling**

## 2026-04-24

1. **NeRF vs 3DGS Geometric Accuracy**
2. **GRCA: Geometric Reward Credit Assignment**
3. **Flow4DGS-SLAM: Efficient Dynamic Gaussian Splatting for Scene-Level Aggregated Mapping**
4. **GazeVLA: Learning Human Intention**
5. **NRGS: Neural Regularization for 3D Semantic GS**

## 2026-04-27

1. **SpatialEvo: Self-Evolving Spatial Intelligence via Deterministic Geometric Environments**
2. **SpaceMind: A Modular and Self-Evolving Embodied VLM Agent Framework for Autonomous On-orbit Servicing**
3. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System**
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning**

## 2026-04-26

1. **GlobalSplat: Efficient Feed-Forward 3D Gaussian Splatting via Global Scene Tokens**
2. **Rein3D: Reinforced 3D Indoor Scene Generation with Panoramic Video Diffusion**
3. **EmbodiedMidtrain: Bridging VLMs and VLA Models via Mid-training**
4. **Explore Like Humans: Autonomous Exploration with Online SG-Memo Construction**
5. **XEmbodied: A Foundation Model with Enhanced Geometric and Physical Cues**

## 2026-04-28

1. **ReVSI: Rebuilding Visual Spatial Intelligence Evaluation**
2. **OpenSpatial: A Principled Data Engine for Spatial Intelligence**
3. **Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence**
4. **GSI-Bench: Exploring Spatial Intelligence from a Generative Perspective**

---

## 2026-04-20

1. **Splatblox: Traversability-Aware Gaussian Splatting for 3D Geometric Priors**
2. **DriveVAE: Video Action Zero-Shot Driving**
3. **TreeGaussian: Hierarchical 3D Gaussian Splatting Segmentation**
4. **SFGS: Structure-Aware Fine-Grained Gaussian Splatting for Expressive Avatar Reconstruction**
5. **SIC3D: Style-Conditioned Text-to-3D Gaussian Splatting Generation**

---

## 2026-04-09

1. **Spatio_Temporal_Grounding_of_LLMs_Perception_Streams.md**
2. **OpenSpatial_Principled_Data_Engine_Spatial_Intelligence.md**
3. **Holi-Spatial_Evolving_3D_Video_Holistic_Spatial_Intelligence.md**
4. **GS I-Bench: Exploring Spatial Intelligence from a Generative Perspective**

## 2026-04-11

1. **Faithful_GRPO_Spatial_Reasoning_VLMs.md**
2. **OpenSpatial_Principled_Data_Engine_Spatial_Intelligence.md**
3. **Holi-Spatial_Evolving_3D_Video_Holistic_Spatial_Intelligence.md**
4. **GS I-Bench: Exploring Spatial Intelligence from a Generative Perspective**

## 2026-04-15

1. **SpaceDrive: Infusing Spatial Awareness into VLM-based Autonomous Driving**
2. **SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities**
3. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System**
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning**

## 2026-04-08

1. **AudioGS: Spectrogram-Based Audio Gaussian Splatting for Sound Field Reconstruction**
2. **GEAR: GEometry-motion Alternating Refinement for Articulated Object Modeling with Gaussian Splatting**
3. **Details Matter: Indoor Open-vocabulary 3D Instance Segmentation**

## 2026-04-18

1. **DOC-GS: Dual-Domain Observation and Calibration for Reliable Sparse-View Gaussian Splatting**
2. **Scene-Agnostic Object-Centric Representation Learning for 3D Gaussian Splatting**
3. **SpatialEvo: Self-Evolving Spatial Intelligence via Deterministic Geometric Environments**
4. **SpaceMind: Modular and Self-Evolving Embodied VLM Agent Framework for Autonomous On-orbit Servicing**
5. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System**

## 2026-04-16

1. **NeRF vs 3DGS Geometric Accuracy**
2. **GRCA: Geometric Reward Credit Assignment**
3. **Flow4DGS-SLAM: Efficient Dynamic Gaussian Splatting for Scene-Level Aggregated Mapping**
4. **GazeVLA: Learning Human Intention**
5. **NRGS: Neural Regularization for 3D Semantic GS**

## 2026-04-21

1. **ManipArena: Comprehensive Real-world Evaluation of Reasoning-Oriented Robot Manipulation**
2. **Habitat-GS: High-Fidelity Navigation Simulator with Dynamic Gaussian Splatting**
3. **PokeGym: A Visually-Driven Long-Horizon Benchmark for Vision-Language Models**
4. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning**
5. **Cortex2: Grounding World Models in Real-World Industrial Deployment**

## 2026-04-23

1. **MultiWorld: Scalable Multi-Agent Multi-View Video World Models**
2. **Unmasking: Unmasking Illusion of Embodied Reasoning in Vision-Language-Action Models**
3. **EmbodiedLGR: Integrating Lightweight Graph Representation and Retrieval for Semantic-Spatial Memory in Robotic Agents**
4. **Robotic Manipulation is Vision-to-Geometry Mapping**

---

## 2026-04-22

1. **E3VS-Bench: A Benchmark for Viewpoint-Dependent Active Perception in 3D Gaussian Splatting Scenes**
2. **PokeVLA: Empowering Pocket-Sized Vision-Language-Action Model with Comprehensive World Knowledge Guidance**
3. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning**
4. **Cortex2: Grounding World Models in Real-World Industrial Deployment**
5. **UniT: Toward a Unified Physical Language for Human-to-Humanoid Policy Learning and World Modeling**

## 2026-04-24

1. **NeRF vs 3DGS Geometric Accuracy**
2. **GRCA: Geometric Reward Credit Assignment**
3. **Flow4DGS-SLAM: Efficient Dynamic Gaussian Splatting for Scene-Level Aggregated Mapping**
4. **GazeVLA: Learning Human Intention**
5. **NRGS: Neural Regularization for 3D Semantic GS**

## 2026-04-25

1. **E3VS-Bench: A Benchmark for Viewpoint-Dependent Active Perception in 3D Gaussian Splatting Scenes**
2. **PokeVLA: Empowering Pocket-Sized Vision-Language-Action Model with Comprehensive World Knowledge Guidance**
3. **Mask World Model: Predicting What Matters for Robust Robot Policy Learning**
4. **Cortex2: Grounding World Models in Real-World Industrial Deployment**
5. **UniT: Toward a Unified Physical Language for Human-to-Humanoid Policy Learning and World Modeling**

## 2026-04-27

1. **SpatialEvo: Self-Evolving Spatial Intelligence via Deterministic Geometric Environments**
2. **SpaceMind: Modular and Self-Evolving Embodied VLM Agent Framework for Autonomous On-orbit Servicing**
3. **HiVLA: Visual-Grounded-Centric Hierarchical Embodied Manipulation System**
4. **SpatialStack: Layered Geometry-Language Fusion for 3D VLM Spatial Reasoning**

## 2026-04-26

1. **ReVSI: Rebuilding Visual Spatial Intelligence Evaluation**
2. **OpenSpatial: A Principled Data Engine for Spatial Intelligence**
3. **Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence**
4. **GSI-Bench: Exploring Spatial Intelligence from a Generative Perspective**

---

## Research Trends

### Current Focus
- **Embodied AI**: VLMs and embodied agents
- **Spatial Reasoning**: Grounding and consistency
- **Navigation**: Urban airspace and real-world environments
- **Foundation Models**: Embodied and multimodal

### Key Trends
1. Embodied VLMs bridging perception, reasoning, and action
2. Formal grounding for spatial and temporal reasoning
3. Real-world deployment challenges
4. Data infrastructure for spatial intelligence

---

## Analysis Quality Metrics
- **Average Relevance**: High (4.3/5)
- **Paper Count**: 30 (completed)

---

*最后更新时间: 2026-04-30*

---

## 2026-05-01 研究的论文（精选5篇）

1. **X-WAM: Unified 4D World Action Modeling from Video Priors with Asynchronous Denoising** - arXiv:2604.26694
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D World Model, Action Modeling, Video Generation, Asynchronous Denoising
   - 文档: papers/2026-05-01_01_X-WAM_Unified_4D_World_Action_Modeling.md
   - NotebookLM: [notebook_id]

2. **STARRY: Spatial-Temporal Action-Centric World Modeling for Robotic Manipulation** - arXiv:2604.26848
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Robotic Manipulation, Geometry-Aware Attention, Action Generation
   - 文档: papers/2026-05-01_02_STARRY_Spatial_Temporal_Action_Centric_World_Modeling.md
   - NotebookLM: [notebook_id]

3. **GaussianFlow SLAM: Monocular Gaussian Splatting SLAM Guided by GaussianFlow** - arXiv:2604.15612
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Gaussian Splatting, SLAM, Monocular, 3D Reconstruction, Spatial Perception
   - 文档: papers/2026-05-01_03_GaussianFlow_SLAM.md
   - NotebookLM: [notebook_id]

4. **AmaraSpatial-10K: A Spatially and Semantically Aligned 3D Dataset for Spatial Computing and Embodied AI** - arXiv:2604.23018
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Dataset, Spatial Computing, Embodied AI, Semantic Alignment
   - 文档: papers/2026-05-01_04_AmaraSpatial_10K.md
   - NotebookLM: [notebook_id]

5. **KinDER: A Physical Reasoning Benchmark for Robot Learning and Planning** - arXiv:2604.25788
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Physical Reasoning, Benchmark, Robot Learning, Planning, RSS 2026
   - 文档: papers/2026-05-01_05_KinDER_Physical_Reasoning_Benchmark.md
   - NotebookLM: [notebook_id]

---

*最后更新时间: 2026-05-01*

## 2026-05-03 研究的论文（精选5篇）

1. **UniSplat: Learning 3D Representations for Spatial Intelligence from Unposed Multi-View Images** - arXiv:2604.10573
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D表示学习, 空间智能, 高斯泼溅, 自监督, 无位姿
   - 文档: papers/2026-05-03_01_UniSplat_Learning_3D_Representations_Spatial_Intelligence.md
   - 会议: CVPR 2026

2. **BiSplat-WRF: Planar Gaussian Splatting with Bilinear Spatial Transformer for Wireless Radiance Field Reconstruction** - arXiv:2604.25945
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS, 无线辐射场, 电磁建模, 双线性空间变换器, 跨域
   - 文档: papers/2026-05-03_02_BiSplat-WRF_Planar_Gaussian_Splatting_Wireless.md
   - 会议: IEEE ICC 2026 Workshop

3. **GSI-Bench: Exploring Spatial Intelligence from a Generative Perspective** - arXiv:2604.20570
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 生成式空间智能, 基准评估, 多模态模型, 空间推理, 图像编辑
   - 文档: papers/2026-05-03_03_GSI-Bench_Exploring_Spatial_Intelligence_Generative.md
   - 会议: CVPR 2026

4. **Embodied Navigation Bench: How Far Are LMMs from Human-Level Spatial Action in Urban Airspace** - arXiv:2604.07973
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间行动, 城市导航, 3D导航, LMM评估, 具身AI, 无人机
   - 文档: papers/2026-05-03_04_Embodied_Navigation_Bench_Urban_Airspace.md

5. **Bringing a Personal Point of View: Evaluating Dynamic 3DGS for Egocentric Scene Reconstruction** - arXiv:2604.23803
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 自我中心, 3DGS评估, 动态场景重建, ego-exo, 场景理解
   - 文档: papers/2026-05-03_05_Egocentric_Dynamic_3DGS_Reconstruction.md
   - 会议: EgoVis Workshop at CVPR 2026

## 2026-05-04 研究的论文（精选5篇）

1. **STARRY: Spatial-Temporal Action-Centric World Modeling for Robotic Manipulation** - arXiv:2604.26848
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: world model, spatial-temporal, manipulation, VLA, GASAM, geometry-aware
   - 文档: papers/2026-05-04_01_STARRY_Spatial_Temporal_World_Model_Manipulation.md
   - 核心发现: GASAM几何感知选择性注意力调制，时空-动作联合去噪，RoboTwin 2.0达93.82%/93.30%

2. **ExoActor: Exocentric Video Generation as Generalizable Interactive Humanoid Control** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐
   - 关键词: video generation, humanoid, robot control, exocentric, embodied
   - 文档: papers/2026-05-04_02_ExoActor_Exocentric_Video_Humanoid_Control.md
   - 核心发现: 利用外中心视频生成模型实现人形机器人控制，视频到动作的桥接

3. **PRTS: A Primitive Reasoning and Tasking System via Contrastive Representations** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, reasoning, task decomposition, contrastive, primitive
   - 文档: papers/2026-05-04_03_PRTS_Primitive_Reasoning_Tasking_System.md
   - 核心发现: 对比表征学习用于VLA原语推理和任务分解，任务进度感知

4. **RADIO-ViPE: Online Tightly Coupled Multi-Modal Fusion for Open-Vocabulary Semantic SLAM** - arXiv:2604.26067
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: SLAM, semantic, multi-modal, foundation model, dynamic, open-vocabulary
   - 文档: papers/2026-05-04_04_RADIO_ViPE_Semantic_SLAM_Dynamic.md
   - 核心发现: 无标定单目RGB在线语义SLAM，几何-语义紧耦合因子图优化

5. **Libra-VLA: Achieving Learning Equilibrium via Asynchronous Coarse-to-Fine Dual-System** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, dual-system, asynchronous, learning equilibrium, coarse-to-fine
   - 文档: papers/2026-05-04_05_Libra_VLA_Learning_Equilibrium_Dual_System.md
   - 核心发现: 异步粗到细双系统架构实现VLA学习均衡

---

## 2026-05-06 研究的论文（精选5篇）

1. **MolmoAct2: Action Reasoning Models for Real-world Deployment** - arXiv:2605.02881
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Spatial Reasoning, Flow Matching, Action Tokenization, Bimanual, Open-source
   - 文档: papers/2026-05-06_01_MolmoAct2_Open_VLA_Deployment.md
   - 核心发现: 完全开源VLA，Molmo2-ER空间推理骨干+flow-matching动作专家+自适应深度推理，超越π0.5

2. **Embody4D: A Generalist 4D World Model for Embodied AI** - arXiv:2605.01799
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D World Model, Novel View Synthesis, Flow Matching, Multi-view, Compositional Data
   - 文档: papers/2026-05-06_02_Embody4D_4D_World_Model.md
   - 核心发现: 单目到4D的世界模型，组合式数据合成+置信度噪声注入+交互感知注意力

3. **Multi-Scale Gaussian-Language Map for Zero-shot Embodied Navigation and Reasoning (GLMap)** - arXiv:2605.01736
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Semantic Map, Zero-shot Navigation, VLM, Multi-scale Semantics
   - 文档: papers/2026-05-06_03_GLMap_Gaussian_Language_Map.md
   - 核心发现: CVPR2026，3DGS+多尺度语义+VLM双模态接口，零样本embodied导航

4. **Anticipation-VLA: Solving Long-Horizon Embodied Tasks via Anticipation-based Subgoal Generation** - arXiv:2605.01772
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, Long-horizon, Subgoal Generation, Hierarchical, Adaptive Planning
   - 文档: papers/2026-05-06_04_Anticipation_VLA_Subgoal.md
   - 核心发现: 自适应递归子目标生成，分层VLA架构解决长时序累积误差

5. **SpatialGrammar: A Domain-Specific Language for LLM-Based 3D Indoor Scene Generation** - arXiv:2604.27555
   - 相关性: ⭐⭐⭐⭐
   - 关键词: DSL, 3D Scene Generation, LLM, BEV, Spatial Reasoning, Indoor
   - 文档: papers/2026-05-06_05_SpatialGrammar_DSL_3D_Scene.md
   - 核心发现: 空间DSL+编译器反馈闭环+104M小模型竞争大LLM

## 2026-05-07 研究的论文（精选5篇）

1. **RL Token: Bootstrapping Online RL with Vision-Language-Action Models** - arXiv:2604.23073
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Online RL, Bootstrapping, Token-level Policy, π (Physical Intelligence)
   - 文档: papers/2026-05-07_01_RL_Token_Bootstrapping_Online_RL_with_VLA.md
   - 核心发现: 用RL token引导VLA模型在线强化学习，实现策略自举

2. **M²-VLA: Boosting VLMs for Generalizable Manipulation via Layer Mixture and Meta-Skills** - arXiv:2604.24182
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Layer Mixture, Meta-Skills, Generalizable Manipulation, Zero-shot
   - 文档: papers/2026-05-07_02_M2-VLA.md
   - 核心发现: 无需微调VLM，通过层混合和元技能实现通用机器人操作

3. **Emotion-Conditioned Short-Horizon Human Pose Forecasting with a Lightweight Predictive World Model** - arXiv:2604.23532
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Human Pose Forecasting, Emotion Conditioning, World Model, Multimodal Fusion
   - 文档: papers/2026-05-07_03_Emotion-Conditioned_Short-Horizon_Human_Pose_Forecasting.md
   - 核心发现: 情感嵌入作为姿态预测条件信号，轻量级预测世界模型

4. **GS-Playground: A High-Throughput Photorealistic Simulator for Vision-Informed Robot Learning** - arXiv:2604.25459
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Simulation, Robot Learning, Real2Sim, RSS 2026
   - 文档: papers/2026-05-07_04_GS-Playground.md
   - 核心发现: 并行物理引擎+批量3DGS渲染+自动Real2Sim流水线

5. **FreeTimeGS++: Secrets of Dynamic Gaussian Splatting and Their Principles** - arXiv:2605.03337
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 4D Gaussian Splatting, Dynamic Scene, Systematic Analysis, Rendering
   - 文档: papers/2026-05-07_05_FreeTimeGS++.md
   - 核心发现: 系统解构4DGS框架，发现5个隐藏关键因素并改进

## 2026-05-08 研究的论文（精选5篇）

1. **GSDrive: Reinforcing Driving Policies by Multi-mode Trajectory Probing with 3D Gaussian Splatting Environment** - arXiv:?
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Reinforcement Learning, Autonomous Driving, Trajectory Probing
   - 文档: papers/2026-05-08_01_GSDrive.md
   - 核心发现: 3DGS环境+多模态轨迹探测实现驾驶策略强化学习

2. **A Principled Approach for Creating High-fidelity Synthetic Demonstrations for Imitation Learning** - arXiv:?
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Synthetic Data, Imitation Learning, Robot Manipulation
   - 文档: papers/2026-05-08_02_Synthetic_Demonstrations.md
   - 核心发现: 基于原则的3DGS高保真合成模仿学习演示数据生成方法

3. **RoboVerse: Towards a Unified Platform, Dataset and Benchmark for Scalable and Generalizable Robot Learning** - arXiv:?
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Robot Learning, Unified Platform, Benchmark, Sim2Real
   - 文档: papers/2026-05-08_03_RoboVerse.md
   - 核心发现: 统一机器人学习平台+数据集+基准，5种机器人+16任务+45场景

4. **From Concept to Capability: Evaluating 3D Gaussian Splatting for Synthetic Scene Editing in Autonomous Driving** - arXiv:2605.01995
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Safety Evaluation, Autonomous Driving, ISO Standard, Fidelity Assessment
   - 文档: papers/2026-05-08_04_From_Concept_to_Capability.md
   - 核心发现: 首个面向工业安全的3DGS保真度评估框架，基于ISO标准定义Pass/Fail准则

5. **Ground4D: Spatially-Grounded Feedforward 4D Reconstruction for Unstructured Off-Road Scenes** - arXiv:2605.04435
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Feedforward 4DGS, Off-Road, Voxel-Grounded, Temporal Aggregation, Zero-shot
   - 文档: papers/2026-05-08_05_Ground4D.md
   - 核心发现: Voxel-Grounded Temporal Aggregation解决越野前馈4D重建，+1.48dB PSNR

## 2026-05-09 研究的论文（精选5篇）

1. **TriRelVLA: A Tri-Relational Compositional Structure for Generalizable Embodied Manipulation** - arXiv:2605.05714
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Tri-Relational, Generalization, Embodied Manipulation
   - 文档: papers/2026-05-09_01_TriRelVLA.md
   - 核心发现: 三元关系结构（Robot-Object-Goal）提升VLA操作泛化

2. **Multi-Scale Gaussian-Language Map for Zero-shot Embodied Navigation and Reasoning (GLMap)** - arXiv:2605.01736
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Semantic Map, Zero-shot, Navigation, Gaussian Estimator
   - 文档: papers/2026-05-09_02_GLMap.md
   - 核心发现: 多尺度高斯-语言地图统一显式几何+多尺度语义+大模型原生接口

3. **Reconstruction or Semantics? What Makes a Latent Space Useful for Robotic World Models** - arXiv:2605.06388
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Latent Space, Semantic vs Reconstruction, Diffusion
   - 文档: papers/2026-05-09_03_Reconstruction_or_Semantics.md
   - 核心发现: 语义潜空间在策略性能上全面优于重建潜空间，视觉保真度≠世界模型质量

4. **Toward Visually Realistic Simulation: VISER Benchmark** - arXiv:2605.06311
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Simulation, Visual Realism, PBR, Sim2Real, VLA Evaluation
   - 文档: papers/2026-05-09_04_VISER.md
   - 核心发现: Specular highlights和contact shadows是VLA空间理解的关键视觉因素

5. **Decompose and Recompose: Reasoning New Skills from Existing Abilities** - arXiv:2605.01448
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Cross-Task Generalization, Skill Decomposition, ICL, Atomic Skills
   - 文档: papers/2026-05-09_05_Decompose_and_Recompose.md
   - 核心发现: 原子技能-动作对齐将跨任务迁移从轨迹模仿提升到技能推理

---

## 2026-05-10

1. **OA-WAM: Object-Addressable World Action Model for Robust Robot Manipulation** - arXiv:2605.06481
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Object Addressability, Slot-based, Robust Manipulation
   - 文档: papers/2026-05-10_01_OA-WAM.md
   - 核心发现: Object Addressability概念——通过addr-only key投影+per-layer reset实现架构级对象身份解耦，几何扰动下swap-binding cosine 0.87 vs ≤0.09

2. **EA-WM: Event-Aware Generative World Model with Structured Kinematic-to-Visual Action Fields** - arXiv:2605.06192
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Video World Model, Kinematic-to-Visual Action Fields, Event-Aware, Diffusion
   - 文档: papers/2026-05-10_02_EA-WM.md
   - 核心发现: KVAFs将运动学信号投影到视觉域，EDLS事件驱动注意力聚焦交互状态变化，解决动作-视频域不对齐

3. **OpenGaFF: Open-Vocabulary Gaussian Feature Field with Codebook Attention** - arXiv:2605.06088
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Open-Vocabulary, Gaussian Feature Field, Codebook, Semantic Mapping
   - 文档: papers/2026-05-10_03_OpenGaFF.md
   - 核心发现: Gaussian Feature Field将语义建模为几何+外观的连续函数，结构化码本实现对象级语义一致性

4. **VLA-GSE: Boosting Parameter-Efficient Fine-Tuning in VLA with Generalized and Specialized Experts** - arXiv:2605.06175
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, PEFT, SVD, MoE, Generalized/Specialized Experts
   - 文档: papers/2026-05-10_04_VLA-GSE.md
   - 核心发现: SVD谱分解初始化通用专家+路由专业专家，2.51%参数更新超过FFT 6.3%，保留VLM知识

5. **FUS3DMaps: Scalable and Accurate Open-Vocabulary Semantic Mapping by 3D Fusion of Voxel- and Instance-Level Layers** - arXiv:2605.03669
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Semantic Mapping, Open-Vocabulary, Dual-Layer Fusion, Scalable, Sliding Window
   - 文档: papers/2026-05-10_05_FUS3DMaps.md
   - 核心发现: 首个跨层3D语义融合——稠密层+实例层互补增强，滑动窗口实现多层建筑级可扩展建图

---

## 2026-05-11 — 主题：空间智能的物理化转型

1. **PhysForge: Generating Physics-Grounded 3D Assets for Interactive Virtual World** - arXiv:2605.05163
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Generation, Physics-Grounded, VLM Planning, Diffusion, KineVoxel, PhysDB
   - 会议: ICML 2026
   - 文档: papers/2026-05-11_01_PhysForge.md
   - 核心发现: 功能驱动的3D资产生成范式——VLM规划物理蓝图+Diffusion实现，物理属性反哺结构规划

2. **RoboAlign-R1: Distilled Multimodal Reward Alignment for Robot Video World Models** - arXiv:2605.03821
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Reward Alignment, Teacher-Student Distillation, GRPO, Sliding Window
   - 文档: papers/2026-05-11_02_RoboAlign_R1.md
   - 核心发现: 8B教师蒸馏为98M学生奖励模型，六维评估+GRPO后训练提升10.1%，SWR缓解长时域漂移

3. **3DSS: 3D Surface Splatting for Inverse Rendering** - arXiv:2605.05876
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Differentiable Rendering, Surface Splatting, Inverse Rendering, EWA, BRDF
   - 文档: papers/2026-05-11_03_3DSS.md
   - 核心发现: 首个可微表面splatting逆向渲染器——区间合并表面分离+EWA覆盖度不透明度，保留表面语义

4. **When to Trust Imagination: Adaptive Action Execution for World Action Models** - 2026-05-07
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Action Model, Adaptive Execution, Uncertainty, Imagination vs Reality
   - 文档: papers/2026-05-11_04_When_to_Trust_Imagination.md
   - 核心发现: 世界模型想象的自适应信任机制——动态切换想象执行和实际执行，不确定性感知的空间推理

5. **DexSim2Real: Foundation Model-Guided Sim-to-Real Transfer for Generalizable Dexterous Manipulation** - 2026-05-03
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Sim-to-Real, Dexterous Manipulation, Foundation Model, Domain Adaptation
   - 文档: papers/2026-05-11_05_DexSim2Real.md
   - 核心发现: 基础模型引导sim-to-real迁移——仿真学习空间交互+基础模型知识桥接到真实世界

## 2026-05-12 研究的论文（精选5篇）

1. **NoiseGate: Learning Per-Latent Timestep Schedules as Information Gating in World Action Models** - arXiv:2605.07794
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Information Gating, Diffusion Forcing, GRPO, Noise-as-Masking
   - 文档: papers/2026-05-12_01_NoiseGate.md
   - 核心发现: 将逐帧时间步调度重构为可学习的信息门控策略，噪声水平在共享注意力中充当可靠性门

2. **Proxy3D: Efficient 3D Representations for Vision-Language Models via Semantic Clustering and Alignment** - arXiv:2605.08064
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, 3D Representation, Semantic Clustering, Spatial Intelligence, CVPR 2026
   - 会议: CVPR 2026
   - 文档: papers/2026-05-12_02_Proxy3D.md
   - 核心发现: 语义感知聚类生成紧凑3D代理表示，仅需视频帧即可实现高质量3D空间推理

3. **SplatWeaver: Learning to Allocate Gaussian Primitives for Generalizable Novel View Synthesis** - arXiv:2605.07287
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS, MoE, Adaptive Allocation, High-Frequency Prior, Generalizable NVS
   - 文档: papers/2026-05-12_03_SplatWeaver.md
   - 核心发现: Cardinality Gaussian Experts实现自适应原语分配，用更少原语达到更好渲染质量

4. **Mind the Gap: Geometrically Accurate Generative Reconstruction from Disjoint Views (GLADOS)** - arXiv:2605.07550
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Disjoint Views, Generative Reconstruction, Zero Overlap, Distributed Robotics
   - 文档: papers/2026-05-12_04_Mind_the_Gap_GLADOS.md
   - 核心发现: 开创不相交视角3D重建新范式，生成式桥接连接无重叠观测

5. **PathPainter: Transferring the Generalization Ability of Image Generation Models to Embodied Navigation** - arXiv:2605.07496
   - 相关性: ⭐⭐⭐⭐
   - 关键词: BEV, Navigation, Image Generation, Cross-view Localization, UAV
   - 文档: papers/2026-05-12_05_PathPainter.md
   - 核心发现: 图像生成模型世界理解能力迁移到具身导航，160米UAV户外长距离导航验证

## 2026-05-13 研究的论文（精选5篇）

1. **VEGA: Visual Encoder Grounding Alignment for Spatially-Aware VLA Models** - arXiv:2605.10485
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 空间接地, FiT3D, DINOv2, 视觉编码器对齐
   - 文档: papers/2026-05-13_01_VEGA.md
   - 亮点: 在视觉编码器输出层直接对齐3D感知特征，零推理开销，RoboTwin SOTA

2. **ALAM: Algebraically Consistent Latent Transitions for VLA Models** - arXiv:2605.10819
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 潜在动作模型, 代数约束, flow-matching, 视频预训练
   - 文档: papers/2026-05-13_02_ALAM.md
   - 亮点: 组合+反转一致性构建结构化转移空间，MetaWorld 47.9%→85.0%

3. **Distilling 3D Spatial Reasoning into Lightweight VLM with CoT** - arXiv:2605.09719
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 知识蒸馏, 3D空间推理, Hidden CoT, VGGT, 轻量化
   - 文档: papers/2026-05-13_03_Distilling_3D_Spatial_Reasoning.md
   - 亮点: Hidden CoT潜在推理，8.7x推理加速，保留54-72%空间推理能力

4. **SABER: Scalable Action-Based Embodied Dataset for VLA Adaptation** - arXiv:2605.09613
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 零售机器人, 数据集, 自然采集, 多视角, 动作表示
   - 文档: papers/2026-05-13_04_SABER.md
   - 亮点: 100+小时自然店内采集，44.8K样本，GR00T N1.6上2.19x提升

5. **E3VS-Bench: Viewpoint-Dependent Active Perception in 3DGS Scenes** - arXiv:2604.17969
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, 主动感知, 5-DoF, 基准测试, 视角依赖
   - 文档: papers/2026-05-13_05_E3VS_Bench.md
   - 亮点: 首个5-DoF主动空间感知基准，99个3DGS场景，2014个episode

## 2026-05-14 研究的论文（精选5篇）

1. **Uncovering and Shaping the Latent Representation of 3D Scene Topology in VLMs** - arXiv:2605.07148
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, 3D拓扑, 认知地图, Dirichlet能量, 线性提取
   - 文档: papers/2026-05-14_01_VLM_Latent_Topology.md
   - 亮点: 首次严格证明VLM内部存在3D场景拓扑表征，通过跨场景线性提取和Dirichlet能量正则化分离和塑形空间表征，500步微调提升拓扑理解12.1%

2. **ViSRA: A Video-based Spatial Reasoning Agent for Multi-modal LLMs** - arXiv:2605.10106
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: ViSRA, 推理时增强, Agent框架, 认知地图悖论, VSI-Bench
   - 文档: papers/2026-05-14_02_ViSRA.md
   - 亮点: 首个推理时空间推理Agent框架，四角色设计（plan-execute-reflect），发现认知地图注入反而降低性能，在已有和未见过任务上分别提升15.6%和28.9%

3. **PD-4DGS: Progressive Decomposition of 4D Gaussian Splatting** - arXiv:2605.11427
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: PD-4DGS, 分层变形分解, DASH/HLS, 首帧延迟, 码流压缩
   - 文档: papers/2026-05-14_03_PD-4DGS.md
   - 亮点: 首个4DGS渐进压缩框架，HDD分解变形网络为三层可传输层，首帧延迟从73-930s降到~1.7s，码流减少>60%

4. **Loc3R-VLM: Language-based Localization and 3D Reasoning** - arXiv:2603.18002
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Loc3R-VLM, 全局布局重建, 情境建模, 位姿先验, 认知地图
   - 文档: papers/2026-05-14_04_Loc3R-VLM.md
   - 亮点: 双重空间表征框架（全局布局+情境建模），利用3D基础模型提供轻量位姿先验，从单目视频实现语言定位SOTA

5. **R³L: Reasoning 3D Layouts from Relative Spatial Relations** - arXiv:2605.06758
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: R³L, 多跳推理, 不变性分解, 一致性想象, 参考系变换
   - 文档: papers/2026-05-14_05_R3L.md
   - 亮点: 首个针对多跳相对空间推理的系统框架，发现参考系变换错误累积是核心问题，通过不变性分解打断关系链消除语义/度量漂移

---

*最后更新时间: 2026-05-14*

## 2026-05-15 研究的论文（精选5篇）

1. **MAGS-SLAM: Monocular Multi-Agent Gaussian Splatting SLAM** - arXiv:2605.10760
   - 相关性: ★★★★★
   - 关键词: 3DGS, Multi-Agent SLAM, RGB-only, Sim(3), Collaborative Reconstruction
   - 文档: papers/2026-05-15_mags-slam.md
   - 亮点: 首个纯RGB多智能体3DGS SLAM，渲染质量超越需要深度传感器的方法

2. **Forecast-GS: Predictive 3D Representation for Language-Guided Manipulation** - arXiv:2605.11144
   - 相关性: ★★★★☆
   - 关键词: 3DGS, Robotic Manipulation, Language Grounding, Predictive Representation
   - 文档: papers/2026-05-15_forecast-gs.md
   - 亮点: 将3D高斯从场景表示升级为预测性操作工具，实现"先想象后执行"的空间推理

3. **Embodied Multi-Agent Coordination by Aligning World Models Through Dialogue** - arXiv:2605.12920
   - 相关性: ★★★★★
   - 关键词: Multi-Agent, World Models, LLM Planning, Dialogue, Hallucination
   - 文档: papers/2026-05-15_world-model-alignment.md
   - 亮点: 揭示LLM多智能体协作中60-69%的幻觉率导致世界模型对齐失败的关键瓶颈

4. **Real2Sim: Physics-driven Gaussian Splatting for Autonomous Driving** - arXiv:2605.13591
   - 相关性: ★★★★☆
   - 关键词: 4DGS, Autonomous Driving, MPM Physics, Simulation, Waymo
   - 文档: papers/2026-05-15_real2sim.md
   - 亮点: 将4D高斯与MPM物理求解器结合，首次从真实驾驶数据生成物理可信碰撞场景

5. **RotVLA: Rotational Latent Action for VLA Model** - arXiv:2605.13403
   - 相关性: ★★★★☆
   - 关键词: VLA, SO(n), Latent Action, Flow Matching, Cross-Embodiment
   - 文档: papers/2026-05-15_rotvla.md
   - 亮点: 用SO(n)旋转群替代离散VQ-VAE，1.7B参数在LIBERO上达到98.2%

---

*最后更新时间: 2026-05-15*

## 2026-05-16 研究的论文（精选5篇）

1. **GTA-VLA: Guide, Think, Act - Interactive Embodied Reasoning in VLA Models** - arXiv:2605.13632
   - 相关性: ★★★★★
   - 关键词: VLA, Interactive Reasoning, Spatial CoT, Embodied Manipulation, Human-in-the-Loop
   - 文档: papers/2026-05-16_01_GTA-VLA_Interactive_Embodied_Reasoning.md
   - 亮点: 提出Guide-Think-Act三阶段交互式VLA框架，显式空间定位是具身控制核心瓶颈，SimplerEnv 81.2% SOTA

2. **3D-Belief: Embodied Belief Inference via Generative 3D World Modeling** - arXiv:2605.11367
   - 相关性: ★★★★★
   - 关键词: 3D World Model, Belief Inference, Embodied AI, Generative Model, Spatial Understanding
   - 文档: papers/2026-05-16_02_3D-Belief_Embodied_Belief_Inference_Generative_3D_World.md
   - 亮点: 通过生成式3D世界建模实现具身信念推理，为Spatial AGI提供清晰的世界模型框架

3. **PG-3DGS: Optimizing 3D Gaussian Splatting to Satisfy Physics Objectives** - arXiv:2605.11266
   - 相关性: ★★★★☆
   - 关键词: 3DGS, Physics Simulation, Differentiable Physics, Functional Topology
   - 文档: papers/2026-05-16_03_PG-3DGS.md
   - 亮点: 将物理目标函数融入3D高斯优化，揭示空间智能需理解功能拓扑（物体内部连通性）

4. **Evo-Depth: A Lightweight Depth-Enhanced Vision-Language-Action Model** - arXiv:2605.14950
   - 相关性: ★★★★☆
   - 关键词: VLA, Depth Estimation, Lightweight, Embodied Manipulation, Implicit Depth
   - 文档: papers/2026-05-16_04_Evo-Depth.md
   - 亮点: 紧凑隐式深度特征即可显著提升操作性能，空间表示不需要完美只需"足够好"

5. **PointGS: Semantic-Consistent Unsupervised 3D Point Cloud Segmentation with 3DGS** - arXiv:2605.11520
   - 相关性: ★★★★☆
   - 关键词: 3DGS, Point Cloud Segmentation, Unsupervised, Semantic Consistency
   - 文档: papers/2026-05-16_05_PointGS.md
   - 亮点: CVPR 2026，结合3D高斯与点云实现无监督语义一致分割

## 2026-05-17 研究的论文（精选5篇）

1. **OnlinePG: Online Open-Vocabulary Panoptic Mapping with 3D Gaussian Splatting** - arXiv:2603.18510
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Panoptic Mapping, Open-Vocabulary, Semantic Segmentation, Online
   - 文档: papers/2026-05-17_01_OnlinePG.md
   - 亮点: 在线开放词汇全景映射，分层3D表示融合高斯几何+语义+实例身份，直接服务于Spatial AGI的空间语义理解需求

2. **PanoEnv: Exploring 3D Spatial Intelligence in Panoramic Environments with Reinforcement Learning** - arXiv:2602.21992
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, VLM, Reinforcement Learning, Panoramic, GRPO, VQA Benchmark
   - 文档: papers/2026-05-17_02_PanoEnv.md
   - 亮点: 首个精确3D标注的大规模全景空间推理VQA基准，基于GRPO的3D-aware RL后训练框架，从2D感知到3D推理的范式突破

3. **HiSpatial: Taming Hierarchical 3D Spatial Understanding in Vision-Language Models** - arXiv:2603.25411
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Hierarchical Spatial Understanding, VLM, Spatial Reasoning, Benchmark, CV-Bench
   - 文档: papers/2026-05-17_03_HiSpatial.md
   - 亮点: 超越GPT-5和Gemini-2.5-Pro，分层3D空间理解框架，CV-Bench 96.64%

4. **World Action Models: The Next Frontier in Embodied AI** - arXiv:2605.12090
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Action Model, Embodied AI, VLM, Tree Search, RL
   - 文档: papers/2026-05-17_04_World_Action_Models.md
   - 亮点: 统一世界模型与动作模型，结合VLM语义干预和树搜索评分，具身智能前沿方向

5. **AdaptSplat: Adapting Vision Foundation Models for Feed-Forward 3D Gaussian Splatting** - arXiv:2605.10239
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Vision Foundation Model, Feed-Forward, Novel View Synthesis
   - 文档: papers/2026-05-17_05_AdaptSplat.md
   - 亮点: 适配视觉基础模型到前馈3DGS，实现精确空间几何表征

---

*最后更新时间: 2026-05-17*

---

## 2026-05-18 研究的论文（精选5篇）

1. **Denoising-GS: Gaussian Splatting with Spatial-aware Denoising** - arXiv:2605.14880
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Denoising, Spatial Optimization, Uncertainty, NVS
   - 文档: papers/2026-05-18_01_Denoising-GS.md
   - 亮点: 将3DGS优化重新定义为去噪过程，动量偏置探索+空间梯度去噪+不确定性剪枝，SOTA

2. **Embodied Multi-Agent Coordination by Aligning World Models Through Dialogue** - arXiv:2605.12920
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Multi-Agent, World Model Alignment, Dialogue, Embodied AI, PARTNR
   - 文档: papers/2026-05-18_02_World_Model_Alignment_Dialogue.md
   - 亮点: 首次提出世界模型对齐度量框架，揭示对话降低冲突但不提高成功率的反直觉发现

3. **3D Primitives are a Spatial Language for VLMs** - arXiv:2605.12586
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, VLM, 3D Primitives, Code Generation, Self-Supervised
   - 文档: papers/2026-05-18_03_3D_Primitives_Spatial_Language.md
   - 亮点: 揭示VLM空间悖论——能精确重建3D场景但无法回答简单空间问题，Code-CoT+自监督微调

4. **ROSBag MCP Server: Analyzing Robot Data with LLMs for Agentic Embodied AI Applications** - arXiv:2511.03497
   - 相关性: ⭐⭐⭐⭐
   - 关键词: MCP, ROS, Agentic AI, Embodied AI, Tool Calling, LLM
   - 文档: papers/2026-05-18_04_ROSBag_MCP_Server.md
   - 亮点: MCP协议+Embodied AI交叉，8个LLM/VLM工具调用能力对比，Kimi K2和Claude Sonnet 4领先

5. **VidSplat: Gaussian Splatting Reconstruction with Geometry-Guided Video Diffusion Priors** - arXiv:2605.11424
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Video Diffusion, Sparse-View, SIGGRAPH 2026
   - 文档: papers/2026-05-18_05_VidSplat.md
   - 亮点: SIGGRAPH 2026，视频扩散先验+3DGS迭代重建，支持单图输入

---

*最后更新时间: 2026-05-18*

## 2026-05-22 研究的论文（精选5篇）

1. **GeoWorld-VLM** - arXiv:2605.16713
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, VLM, Spatial Reasoning, Knowledge Distillation, Geometry
   - 文档: papers/2026-05-22_01_GeoWorld-VLM.md
   - 核心发现: 从冻结的camera-conditioned世界模型向VLM视觉通路蒸馏几何知识，保持LLM冻结

2. **OrbiSim** - arXiv:2605.16395
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Differentiable Physics, World Model, Embodied Intelligence, Simulation
   - 文档: papers/2026-05-22_02_OrbiSim.md
   - 核心发现: 将世界模型重新定义为完全可微分的物理引擎，端到端仿真循环可微分

3. **BioProVLA-Agent** - arXiv:2605.07306
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, Embodied Agent, Protocol-Driven, Laboratory Automation, Closed-Loop
   - 文档: papers/2026-05-22_03_BioProVLA-Agent.md
   - 核心发现: 三Agent系统（协议解析+视觉验证+VLA执行）实现实验室闭环自动化

4. **ArchSIBench** - arXiv:2605.20837
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Intelligence, Benchmark, Architectural, VLM Evaluation
   - 文档: papers/2026-05-22_04_ArchSIBench.md
   - 核心发现: 从建筑学视角评估VLM空间智能，五维度17子任务，揭示高级空间认知差距

5. **ESI-Bench** - arXiv:2605.18746
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Spatial Intelligence, Active Exploration, Perception-Action Loop, Benchmark
   - 文档: papers/2026-05-22_05_ESI-Bench.md
   - 核心发现: 主动探索优于被动观测，失败源于动作盲区而非感知不足，模型缺乏元认知能力

## 2026-05-23 研究的论文（精选5篇）

1. **Exploring Bottlenecks in VLM-LLM Navigation** - arXiv:2605.14801
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLN, Zero-Shot Navigation, 3D Scene Understanding, Perception Saturation
   - 文档: papers/2026-05-23_01_Exploring_Bottlenecks_VLM-LLM_Navigation.md
   - 核心发现: 感知饱和效应——3D感知精度超过阈值后对VLN成功率边际贡献急剧下降；20个导航相关类别足以支持室内导航

2. **GaussianDream: A Feed-Forward 3D Gaussian World Model for Robotic Manipulation** - arXiv:2605.20752
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, World Model, VLA, Robotic Manipulation, Dense Supervision
   - 文档: papers/2026-05-23_02_GaussianDream_Feed_Forward_3D_Gaussian_World_Model.md
   - 核心发现: 前馈式3D高斯世界模型插件，训练时用3D高斯重建作密集监督，推理时仅保留紧凑prefix条件化动作生成

3. **3D Primitives are a Spatial Language for VLMs** - arXiv:2605.12586
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, 3D Primitives, VLM, Scene Reconstruction, Spatial Paradox
   - 文档: papers/2026-05-23_03_3D_Primitives_are_a_Spatial_Language_for_VLMs.md
   - 核心发现: VLM空间悖论——能生成精确3D重建代码却在简单空间问答中失败，是任务路由问题而非能力缺失

4. **EvoScene-VLA: Evolving Scene Beliefs Inside the Action Decoder** - arXiv:2605.21862
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Scene Belief, Flow Matching, Chunked Control, Embodied AI
   - 文档: papers/2026-05-23_04_EvoScene-VLA.md
   - 核心发现: 动作解码器内循环更新场景先验，联合flow-matching去噪动作和场景token，两级几何锚点确保3D结构编码

5. **Do VLMs Understand 3D Scenes or Just Catalogue Objects? (LLaVA³)** - arXiv:2511.16454
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Scene Understanding, Object-Centric, NeRF, VLM, Cubism-Inspired
   - 文档: papers/2026-05-23_05_Do_VLMs_Understand_3D_Scenes_or_Just_Catalogue_Objects.md
   - 核心发现: VLM不理解3D是信息格式问题而非能力不足，物体中心全方位视觉描述让冻结VLM媲美专用3D模型

---

## 2026-05-24

1. **SOMA: Spatial Memory for Out-of-Vision Manipulation in VLA** - arXiv:2605.22283
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Spatial Memory, Embodied AI, Manipulation, Out-of-Vision, 3D Understanding
   - 文档: papers/2026-05-24_01_SOMA_Spatial_Memory_OOV_Manipulation_VLA.md
   - 核心发现: 持久化空间记忆让VLA超越视野限制操作，多视角扫描构建3D-语义记忆，动态更新维持全局一致性，行为质变：更快定位、更少搜索、接近一次性抓取

2. **LVDrive: Latent Visual Representation Enhanced VLA Autonomous Driving** - arXiv:2605.22089
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, World Model, Autonomous Driving, Latent Representation, Scene Understanding
   - 文档: papers/2026-05-24_02_LVDrive_Latent_Visual_VLA_Driving.md
   - 核心发现: 潜空间未来场景预测优于像素级世界模型，两阶段轨迹解码（粗→精）利用未来语义特征，Bench2Drive SOTA (DS 80.71, SR 58.26%)

3. **ForeSplat: Optimization-Aware Foresight for Feed-Forward 3DGS** - arXiv:2605.22020
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Novel View Synthesis, Meta-Learning, 3D Reconstruction
   - 文档: papers/2026-05-24_03_ForeSplat_Optimization_Aware_3DGS.md
   - 核心发现: MetaGrad元学习让3DGS初始化更适合快速优化，零步质量略低但优化后显著超越vanilla，跨骨干通用，为边缘设备3D重建开辟道路

4. **GA-VLN: Geometry-Aware BEV Representation for Efficient VLN** - arXiv:2605.22036
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Vision-Language Navigation, BEV, Spatial Reasoning, 3D Grounded Representation, VGGT
   - 文档: papers/2026-05-24_04_GA-VLN_Geometry_Aware_BEV_VLN.md
   - 核心发现: 显式深度投影+隐式VGGT先验的BEV表示，token减少87%且性能提升，无需DAgger即达R2R-CE SOTA (SR 61%)，真实机器人零样本成功部署

5. **Flat-Pack Bench: Evaluating Spatio-Temporal Understanding in LVLMs** - arXiv:2605.21625
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial-Temporal Understanding, VLM Benchmark, Spatial Reasoning, Assembly, Tracking
   - 文档: papers/2026-05-24_05_Flat_Pack_Bench_Spatio_Temporal_VLM.md
   - 核心发现: 家具组装基准揭示VLM时空理解严重不足（GPT-5仅38% vs 人类94%），物体定位(37%)和时空推理(32%)是主要错误源，SAM2追踪IoU仅0.28

## 2026-05-25

1. **PanoWorld** (2605.17916) - 全屋全景空间世界模型，3DGS作为渐进空间记忆，Room-aware LRM [3D生成/世界模型]
2. **RoboFlow4D** (2605.17522) - 端到端轻量4D流世界模型，慢快协作架构，实时机器人操作 [操作/世界模型]
3. **Robo-Cortex** (2605.18729) - 自进化具身导航agent，双粒度认知记忆，自主知识归纳 [导航/自我进化]
4. **GEM** (2605.17682) - 连续4D高斯世界模型，非自回归任意时间查询，占据预测+运动规划 [自动驾驶/4D高斯]
5. **Seeing Together** (2605.18431) - 多机器人协作空间推理基准CoopSR，114K QA，SP-CoR框架 [多智能体/空间推理]

## 2026-06-19 研究的论文（精选5篇）

1. **3DVLA: Enhancing Vision-Language-Action Models via 3D Spatial and Instance Understanding** - arXiv:2605.29416
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 3D Spatial Understanding, Instance Understanding, Plug-and-Play, Self-Supervised Predictor, Multi-View Fusion
   - 文档: papers/2026-06-19_01_3DVLA.md
   - 亮点: Plug-and-play 3D注入框架，无需额外标注；废弃的masked predictor重新用于遮挡补全；无体素化多视图融合+Continuous 3D RoPE

2. **GN0: Toward a Unified Paradigm for Generation, Evaluation, and Policy Learning in VLN** - arXiv:2606.03682
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLN, 3DGS, BEV, DAgger, RL, Navigation Foundation Model, Unified Framework
   - 文档: papers/2026-06-19_02_GN0.md
   - 亮点: 统一数据生成+仿真评估+策略训练闭环；首个BEV-based导航基准GN-Bench；DAgger→RL打破专家分布狭窄瓶颈

3. **SpatialAct: Probing Spatial Reasoning-to-Action Capabilities of VLM Agents** - arXiv:2605.31148
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, Action-Conditioned, Multi-turn, Benchmark, Reasoning-to-Action Gap
   - 文档: papers/2026-06-19_03_SpatialAct.md
   - 亮点: 揭示reasoning-to-action gap——VLM单步推理可用但多轮交互中空间状态跟踪严重不足；五项基础能力诊断定位失败根因

4. **Reasmory: 3D Reconstruction as Explicit Memory for VLMs Spatial Reasoning** - arXiv:2606.00963
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Reconstruction, Explicit Memory, DSL, Structured Program Execution, Spatial Reasoning
   - 文档: papers/2026-06-19_04_Reasmory.md
   - 亮点: 3D重建作为显式空间记忆；轻量DSL约束空间查询；结构化程序执行>自由工具调用，超越GPT-5-mini和Gemini-3-flash 6-18%

5. **S-Agent: Spatial Tool-Use Elicits Reasoning for Spatial Intelligence** - arXiv:2606.20515
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Intelligence, Agent, Evidence Accumulation, Scene Memory, S-300K, NTU
   - 文档: papers/2026-06-19_05_S-Agent.md
   - 亮点: 时空证据累积范式；Scene Memory+Agent Memory双记忆系统；S-Agent-8B用8B参数匹配GPT-5.4和Gemini 3的空间推理能力

## 2026-06-20 研究的论文（精选5篇）

1. **VLM3: Vision Language Models Are Native 3D Learners** - arXiv:2605.30561
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, 3D Understanding, Depth Estimation, Focal Length Unification, Text-based Pixel Reference, Data Scaling
   - 文档: papers/2026-06-20_01_VLM3_Native_3D_Learners.md
   - 亮点: 范式转变——标准VLM无需架构修改即天生是3D学习者；焦距统一+文本像素引用+数据缩放三要素足矣；纯文本next-token预测达SOTA深度估计(Si_wf Δ=0.84→0.9)；4B模型+好数据>8B模型

2. **WorldOlympiad: Can Your World Model Survive a Triathlon?** - arXiv:2606.11129
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model Benchmark, Physical Faithfulness, Geometric Consistency, Interaction Fidelity, Geometry-Simulation Gap
   - 文档: papers/2026-06-20_02_WorldOlympiad_Triathlon_Benchmark.md
   - 亮点: 首个跨域"铁人三项"世界模型评测基准（物理/几何/交互）；量化Geometry-Simulation Gap——最强模型3D一致性仅~42%；MLLM-as-judge自动化评测达ρ=0.95人类对齐；揭示纯视频生成路线的空间理解瓶颈

3. **Occ-VLM: Occupancy Grounded Vision Language Model for Indoor Scene Understanding** - arXiv:2606.19776
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D VLM, Occupancy Prediction, 2D-3D Bridging, Occ Adapter, Indoor Scene Understanding, RGB-only
   - 文档: papers/2026-06-20_03_Occ-VLM_Occupancy_Grounded_VLM.md
   - 亮点: 仅用RGB+单个2D编码器实现3D VLM；Occ Adapter(161M参数)实现双向2D-3D增强；占用预测SOTA同时3D VQA和密集描述具竞争力；证明2D预训练语义可显著增强3D几何感知

4. **Ouroboros-Spatial: Closing the Data-Model Loop for Spatial Reasoning** - arXiv:2606.11719
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Self-evolving Framework, Spatial Reasoning, Data Efficiency, Confidence-based Difficulty, VSI-Bench SOTA
   - 文档: papers/2026-06-20_04_Ouroboros_Spatial_Data_Model_Loop.md
   - 亮点: 自进化数据-模型闭环，模型同时出题和解题；仅25.6k样本(比现有方法少10-100倍)达VSI-Bench SOTA(62.7/63.3)；代码执行保证ground truth可靠性；冻结Proposer的上下文反馈实现零开销难度估计

5. **MemoryWAM: Efficient World Action Modeling with Persistent Memory** - arXiv:2606.20562
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Action Model, Persistent Memory, Hybrid Memory, Gist Token, Robot Manipulation, Event Boundary
   - 文档: papers/2026-06-20_05_MemoryWAM_Persistent_World_Action.md
   - 亮点: 认知科学启发的混合记忆（短期窗口+事件边界锚点+gist压缩token）；KV cache压缩15倍同时性能反超全历史(83.0% vs 78.2%)；解决WAM记忆-效率权衡；6B参数双分支MoT架构

---

*最后更新时间: 2026-06-20*

## 2026-06-21 研究的论文（精选5篇）

1. **FlowMaps: Modeling Long-Term Multimodal Object Dynamics with Flow Matching** - arXiv:2606.20209
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Flow Matching, Object Dynamics, 3D Scene, Robot Navigation
   - 文档: papers/2026-06-21_01_FlowMaps_Long_Term_Object_Dynamics.md

2. **OneCanvas: 3D Scene Understanding via Panoramic Reprojection** - arXiv:2606.19253
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, 3D Scene Understanding, Panoramic, Spatial Reasoning
   - 文档: papers/2026-06-21_02_OneCanvas_Panoramic_Reprojection.md

3. **ImageWAM: Do World Action Models Really Need Video Generation, or Just Image Editing?** - arXiv:2606.19531
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Image Editing, Robot Manipulation, VLA
   - 文档: papers/2026-06-21_03_ImageWAM_Image_Editing_WAM.md

4. **LongSpace: Exploring Long-Horizon Spatial Memory from Perception to Recall in Video** - arXiv:2606.05677
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Memory, Long-Horizon Video, Benchmark, Geometry
   - 文档: papers/2026-06-21_04_LongSpace_Long_Horizon_Spatial_Memory.md

5. **SpatialSV: Internalizing Interpretable 3D Spatial Awareness in MLLMs via Task-Oriented Visual Supervision** - arXiv:2606.19915
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Spatial Awareness, MLLM, 3D Understanding, Interpretability, IJCAI 2026
   - 文档: papers/2026-06-21_05_SpatialSV_3D_Spatial_Awareness_MLLMs.md

## 2026-06-21 研究的论文（第二批，精选5篇）

1. **GEAR-VLA: Learning Geometry-Aware Action Representations for Generalizable Robotic Manipulation** - arXiv:2606.08530
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Geometry-Aware, 3D Fusion, Cross-Embodiment, Flow Matching
   - 文档: papers/2026-06-21_06_GEAR-VLA_Geometry_Aware_Action.md
   - 亮点: 粗到细动作学习 + 零初始化3D融合 + Embodiment Canonicalization，LIBERO 98.7%，跨具身零样本81%

2. **Embodied3DBench: Benchmarking Low-Level Embodied Spatial Intelligence of Vision Language Models** - arXiv:2605.29074
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Benchmark, Embodied Spatial Intelligence, VLM, 3D Interaction, VA-CoT
   - 文档: papers/2026-06-21_07_Embodied3DBench_Spatial_Intelligence_Benchmark.md
   - 亮点: 首个低级具身空间智能基准，6大任务揭示VLM在3D交互中的系统性缺陷

3. **Reason, Then Re-reason: Cross-view Revisiting Improves Spatial Reasoning** - arXiv:2606.11683
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, Cross-view, VGGT 3D Reconstruction, ICML 2026, VSI-Bench
   - 文档: papers/2026-06-21_08_Reason_Re-reason_Cross_View_Spatial.md
   - 亮点: 两阶段假设-验证范式，Qwen3-VL-4B+ReRe超越GPT-4o，+8.5分提升

4. **Mem-World: Memory-Augmented Action-Conditioned World Models for Persistent Robot Manipulation** - arXiv:2606.18960
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Model, Memory Augmentation, Surfel, Robot Manipulation, 4D Memory
   - 文档: papers/2026-06-21_09_Mem-World_Memory_World_Model.md
   - 亮点: 4D腕部视角surfel记忆，动作→FK→相机位姿→渲染→检索链条，r=0.97时序感知

5. **SpatialClaw: Rethinking Action Interface for Agentic Spatial Reasoning** - arXiv:2606.13673
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Action Interface, Agentic Spatial Reasoning, Code-as-Action, NVIDIA Research
   - 文档: papers/2026-06-21_10_SpatialClaw_Action_Interface_Spatial.md
   - 亮点: 代码即动作接口范式，20个基准平均59.9%（+11.2pp），接口设计而非工具数量是关键瓶颈

## 2026-06-22 研究的论文（精选5篇）

1. **μ₀: A Scalable 3D Interaction-Trace World Model** - arXiv:2606.13769
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Interaction Traces, World Model, Cross-Embodiment, TraceExtract, B-spline, Flow Matching
   - 文档: papers/2026-06-22_01_mu0_3d_interaction_trace_world_model.md
   - 亮点: 用3D交互轨迹作为紧凑、embodiment-agnostic的运动接口，无需动作标签即可预训练world model，trace-conditioned policies达到π₀级别性能

2. **PAIWorld: A 3D-Consistent World Foundation Model for Robotic Manipulation** - arXiv:2606.18375
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Multi-view World Model, 3D Consistency, Geometry-Aware Cross-View Attention, Geo-RoPE, 3D-REPA, WorldArena
   - 文档: papers/2026-06-22_02_paiworld_3d_consistent_world_foundation_model.md
   - 亮点: 诊断多视图世界模型两个根本缺陷（缺通信+缺几何先验），三组件方案实现超加性效果，WorldArena排名第1

3. **Embodied-R1.5: Evolving Physical Intelligence via Embodied Foundation Models** - arXiv:2606.11324
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Foundation Model, PGC Closed-Loop, 15B Tokens, Multi-task RL, Affordance Grounding, Open-Source
   - 文档: papers/2026-06-22_03_embodied_r1_5_physical_intelligence.md
   - 亮点: 8B参数在16/24个具身VLM基准达SOTA，PGC闭环框架实现自主纠错，推理能力可迁移至VLA

4. **GASP: Injecting 3D Spatial Priors into VLMs for Enhanced Geometric Reasoning** - arXiv:2605.30231
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Geometric Priors, Correspondence, Depth Consistency, VLM Transformer Layers, VSI-Bench, CVPR 2026
   - 文档: papers/2026-06-22_04_gasp_3d_spatial_priors_vlm.md
   - 亮点: 将correspondence和depth先验直接注入LLM所有transformer层，无需3D VQA数据即在VSI-Bench提升29%

5. **Stream3D-VLM: Online 3D Spatial Understanding with Incremental Geometry Priors** - arXiv:2606.06891
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Streaming 3D VLM, Incremental Geometry Priors, VSFI, GAVC, Online Spatial Understanding, 1M QA
   - 文档: papers/2026-06-22_05_stream3d_vlm_online_3d_understanding.md
   - 亮点: 首个在线流式3D VLM，增量注入几何先验实现实时空间理解，涵盖29个任务1M+ QA对

## 2026-06-27 研究的论文（精选5篇）

1. **HoloAgent-0: A Unified Embodied Agent Framework with 3D Spatial Memory** - arXiv:2606.23565
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Agent, 3D Spatial Memory, AgentOS, Closed-Loop Execution, Horizon Robotics
   - 文档: papers/2026-06-27_01_HoloAgent-0_Unified_Embodied_Agent.md
   - 亮点: 三层耦合架构（AgentOS + 3D空间记忆 + 技能执行），将LLM数字agent执行循环扩展到物理机器人，真实硬件全栈部署验证

2. **Pocket-SLAM: Rendering-Area-Aware Pruning for Memory-Efficient 3DGS-SLAM** - arXiv:2606.24796
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS-SLAM, Memory Efficiency, Rendering-Area-Aware Pruning, Tile-Level Budget, ICRA 2026
   - 文档: papers/2026-06-27_02_Pocket-SLAM_Memory_Efficient_3DGS_SLAM.md
   - 亮点: 渲染面积感知剪枝+瓦片级预算机制，EuRoC和KITTI上60%+内存削减+2倍FPS提升

3. **NavWM: A Unified Navigation World Model for Foresight-Driven Planning** - arXiv:2606.24101
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Visual Navigation, Foresight Planning, Multimodal Trajectory Prediction, ECCV 2026
   - 文档: papers/2026-06-27_03_NavWM_Navigation_World_Model.md
   - 亮点: 统一导航世界模型，Latent World Tokens + 锚点多模态轨迹预测，导航成功率66%→72%，零样本44%

4. **World Action Models Enable Continual Imitation Learning with Recurrent Generative Replays (ReGen)** - arXiv:2606.27374
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Continual Imitation Learning, World Action Model, Generative Replay, Catastrophic Forgetting
   - 文档: papers/2026-06-27_04_WAM_Continual_Imitation_Learning.md
   - 亮点: 首个用WAM自身生成能力实现持续学习的方法，ReGen将灾难性遗忘降低50%，无需存储旧任务真实数据

5. **dVLA-RL: Reinforcement Learning over Denoising Trajectories for Discrete Diffusion VLA Models** - arXiv:2606.23623
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Discrete Diffusion VLA, Reinforcement Learning, Denoising Trajectory, Policy Optimization
   - 文档: papers/2026-06-27_05_dVLA-RL_Discrete_Diffusion_VLA.md
   - 亮点: 首次将RL应用于离散扩散VLA模型，沿去噪轨迹定义MDP并优化，揭示RL训练的运动分布偏差现象

*最后更新时间: 2026-06-27*

---

## 2026-07-01 研究的论文（精选5篇）

1. **VLK: Learning Humanoid Loco-Manipulation from Synthetic Interactions in Reconstructed Scenes** - arXiv:2606.30645
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Vision-Language-Kinematics, Humanoid, 3DGS, Synthetic Data, Sim-to-Real, Loco-Manipulation
   - 文档: papers/2026-07-01_01_VLK_Humanoid_LocoManipulation_Synthetic_Interactions.md
   - 亮点: 3DGS重建场景+合成数据训练人形机器人导航和搬运，48000轨迹全自动生成，无需真实演示，Amazon FAR+UC Berkeley+Stanford

2. **CubifyGS: Object-Centric 3D Gaussian Splatting for Lifelong Dynamic Scene Maintenance** - arXiv:2606.28720
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Object-Centric, Lifelong Mapping, Dynamic Scene, Robotics, IROS 2026
   - 文档: papers/2026-07-01_02_CubifyGS_Object_Centric_Lifelong.md
   - 亮点: 物体级3DGS分解用于长期动态场景维护，刚体重排仅需更新变换矩阵

3. **PhysisForcing: Physics Reinforced World Simulator for Robotic Manipulation** - arXiv:2606.28128
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Simulator, Physics, Video Generation, Robotic Manipulation, NVIDIA, PKU
   - 文档: papers/2026-07-01_03_PhysisForcing_Physics_World_Simulator.md
   - 亮点: 物理强化视频世界模拟器，为视频生成注入物理约束，北大+NVIDIA合作，开源

4. **CRISP: From Hallucination to Grounding — Diagnosing Visual Spatial Intelligence** - arXiv:2606.26535
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, VLM Evaluation, Structural Diagnosis, Language Priors, ECCV 2026
   - 文档: papers/2026-07-01_04_CRISP_Diagnosing_Spatial_Intelligence.md
   - 亮点: 结构化诊断范式区分VLM的语言先验与真正空间推理，ECCV 2026接收

5. **Training Vision-Language-Action Models with Dense Embodied Chain-of-Thought Supervision** - arXiv:2606.30552
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, Chain-of-Thought, Cross-Embodiment, Dense Supervision, Embodied AI
   - 文档: papers/2026-07-01_05_Dense_Embodied_CoT_VLA.md
   - 亮点: 密集Embodied CoT监督桥接不同具身形态，显式推理步骤提升VLA跨具身迁移能力

*最后更新时间: 2026-07-01*

## 2026-07-02 研究的论文（精选5篇）

1. **Dive into the Scene: Breaking the Perceptual Bottleneck in Vision-Language Decision Making via Focus Plan Generation** - arXiv:2606.04046
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: SceneDiver, Focus Plan, Scene Graph, VLM Hallucination, Embodied AI, ICML 2026
   - 文档: papers/2026-07-02_01_SceneDiver_Focus_Plan_VLM.md
   - 亮点: 粗到细焦点计划生成解决VLM视觉幻觉，场景图引导的Agent式视觉探索，浙大ICML 2026

2. **AeroVerse-SatAgent: UAV-Satellite Collaborative Spatial Reasoning Inspired by the Dual Visual Pathway Theory** - arXiv:2606.31467
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: UAV-Satellite, Spatial Reasoning, Dual Visual Pathway, BEV, Cognitive Science
   - 文档: papers/2026-07-02_02_AeroVerse_SatAgent_UAV_Satellite.md
   - 亮点: 认知科学双通路启发UAV-卫星协作空间推理，130K数据集强制跨视角推理，中科院

3. **ViPSim: Collaborating Visual and Parameter Spaces for Consistent Long-Horizon Embodied World Models** - arXiv:2606.28804
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied World Model, Visual-Parameter Dual Space, Plücker Embedding, Long-Horizon, Video Diffusion
   - 文档: papers/2026-07-02_03_ViPSim_Visual_Parameter_Embedded_World_Model.md
   - 亮点: 视觉+参数双空间协同解决EWM表示鸿沟，Plücker嵌入+四重grounding，可变形物体涌现能力

4. **Shell-Supervised Gaussian Splatting for Urban Real-to-Sim Reconstruction** - arXiv:2606.30014
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS, Urban Reconstruction, Real-to-Sim, Facade Shell, Geometric Supervision
   - 文档: papers/2026-07-02_04_Shell_Supervised_GS_Urban_Real2Sim.md
   - 亮点: 外立面壳体作为轻量几何监督改善3DGS城市重建，掩码门控损失保留外观+正则化几何

5. **UniTacVLA: Unified Tactile Understanding and Prediction in Vision Language Action Models** - arXiv:2606.31723
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Tactile VLA, Tactile Chain-of-Thought, Contact-Rich Manipulation, Dual-Frequency Control
   - 文档: papers/2026-07-02_05_UniTacVLA_Tactile_VLA.md
   - 亮点: 触觉思维链+粗到细预测的统一触觉理解框架，预测+反应双频控制器，HIT+Daimon Robotics

*最后更新时间: 2026-07-02*

## 2026-07-03 研究的论文（精选5篇）

1. **RoboAtlas: Contextual Active SLAM** - arXiv:2606.26046
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Active SLAM, Semantic Mapping, Contextual Bandit, VLM Navigation, MERL
   - 文档: papers/2026-07-03_01_RoboAtlas_Contextual_Active_SLAM.md
   - 亮点: 上下文赌博机自适应探索策略，Scene Dictionary可扩展推理，7B+好地图>GPT-4o无地图，GOAT-Bench SOTA 90.6%

2. **OmniView-Space: Reinforcing Spatial Reasoning via Multi-Perspective Spatial Mapping** - arXiv:2607.00881
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, Ego-Frame Alignment, BEV Cognitive Map, MPSM, GRPO, 厦大+腾讯
   - 文档: papers/2026-07-03_02_OmniView_Space_Spatial_Reasoning.md
   - 亮点: 识别参考系不匹配为核心瓶颈，MPSM查询对齐的BEV认知地图+文本空间图，工具→蒸馏→内化三阶段路径

3. **MASER: Modality-Adaptive Specialist Routing for Embodied 3D Spatial Intelligence** - arXiv:2606.02463
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Modality Routing, DoRA Adapters, Open3D-VQA, CVPR Workshop 2026
   - 文档: papers/2026-07-03_03_MASER_Modality_Adaptive_Routing.md
   - 亮点: 首次实证问题语义预测最佳模态，点云仅51.5%最优，轻量MLP路由器~100K参数

4. **3D HAMSTER: Bridging Planning and Control in Hierarchical VLA via 3D Trajectory Guidance** - arXiv:2606.31329
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Hierarchical VLA, 3D Trajectory, Depth Encoder, Graffiti Effect, KAIST
   - 文档: papers/2026-07-03_04_3D_HAMSTER_Hierarchical_VLA.md
   - 亮点: 解决2D-3D表示不匹配的"涂鸦效应"，深度编码器+重建损失让VLM输出度量可靠3D轨迹，开源

5. **Structured 4D Latent Predictive Model for Robot Planning** - arXiv:2607.01166
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D Prediction, Structured Latent, Sparse Voxel, World Model, ICML 2026
   - 文档: papers/2026-07-03_05_Structured_4D_Latent_Predictive.md
   - 亮点: 3D原生世界模型，稀疏体素latent预测场景演化，可解码为3DGS/点云，粗到细两步生成

## 2026-07-04 研究的论文（精选5篇）

1. **L2D2-GS: Learning to Densify for Feedforward Dynamic Gaussian Scene Reconstruction** - arXiv:2606.29374
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Dynamic Scene, Self-supervised Densification, Geometric Reparameterization, PKU+Xiaomi
   - 文档: papers/2026-07-04_01_L2D2_GS_Dynamic_Gaussian_Reconstruction.md
   - 亮点: 将前馈重建重构为迭代优化+学习致密化，自监督reward解决credit assignment，几何重参数化防止早期退化

2. **SpaceEra++: A Unified Framework Towards 3D Spatial Reasoning in Video** - arXiv:2607.02300
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, Video Understanding, VLM, Unified Framework, HIT+Pengcheng Lab
   - 文档: papers/2026-07-04_02_SpaceEra++_3D_Spatial_Reasoning_Video.md
   - 亮点: 统一框架将3D空间推理能力注入视频VLM，支持机器人导航和embodied交互

3. **PhysMani: Physics-principled 3D World Model for Dynamic Object Manipulation** - arXiv:2607.01938
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS World Model, Divergence-free Velocity, Dynamic Manipulation, ECCV 2026, vLAR
   - 文档: papers/2026-07-04_03_PhysMani_Physics_3D_World_Model.md
   - 亮点: 物理原理驱动3D高斯世界模型，无散度速度场保证物理一致性，200ms/帧在线优化，PhysMani-Bench 16个动态操作任务

4. **RoboWorld: Fast and Reliable Neural Simulators for Generalist Robot Policy Evaluation** - arXiv:2607.01060
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Video World Model, Step Forcing, Robot Policy Evaluation, KAIST, ICML 2026
   - 文档: papers/2026-07-04_04_RoboWorld_Neural_Simulators.md
   - 亮点: Step Forcing解决自回归train-test gap，0-5 rubric连续评分+多视角分离评估，Pearson r=0.989与真实世界排名

5. **FastBridge: Closing the Model-Based Realization Gap in Safety Filters on 3DGS for Fast Quadrotor Flight** - arXiv:2607.01200
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Safety Filter, Collision Cone CBF, Backup CBF, Quadrotor
   - 文档: papers/2026-07-04_05_FastBridge_3DGS_Safety_Quadrotor.md
   - 亮点: 全非线性四旋翼动力学的collision cone ECBF，backup CBF保证QP可行性，47% jerk减少+2.25×速度提升

*最后更新时间: 2026-07-04*

---

## 2026-07-10 研究的论文（精选5篇）

1. **DSWAM: A Dual-System World Action Foundation Model for Fine-Grained Robot Manipulation** - arXiv:2607.04927
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Dual-System, Video Co-training, TensorRT, DeMaVLA, Midea Group+Tongji
   - 文档: papers/2026-07-10_01_DSWAM_Dual_System_WAM.md
   - 亮点: System 1(WAM执行器)+System 2(可选VLM规划器)双系统解耦，训练时视频协同训练+推理时直接动作预测，DeMaVLA匹配条件下96.3%成功率(+3.8%)

2. **WSA₁: A 3D-Centric World-Spatial-Action Model for Generalizable Robot Control** - arXiv:2607.03941
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D-Centric, World-Spatial-Action, Bidirectional Causal Attention, MoT, Tongji University
   - 文档: papers/2026-07-10_02_WSA1_3D_World_Spatial_Action.md
   - 亮点: 范式级创新——统一3D世界建模+3D约束2D视觉思考+3D逆动力学，双向因果注意力实现世界-动作互约束，仅6K小时数据(1K真实)达93% SR

3. **GeoGS-SLAM: Geometry-Only Gaussian Splatting for Dense Monocular SLAM** - arXiv:2607.07452
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Geometry-Only, SLAM, Sim(3) Map Update, Beihang University
   - 文档: papers/2026-07-10_03_GeoGS_SLAM_Geometry_Only.md
   - 亮点: 仅保留几何参数减少82%参数量，28K高斯(vs 198K)更好几何质量，无颜色渲染训练框架，统一Sim(3)回环更新避免地图撕裂

4. **EAGOR: Embodied Reasoning in Omni-Direction** - arXiv:2607.06165
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Omni-directional, Spherical Harmonics, Recursive Bayesian, Directional Reasoning, NTU
   - 文档: papers/2026-07-10_04_EAGOR_Omni_directional_Reasoning.md
   - 亮点: 球面谐波信念场(SH-BF)在球面上做递归贝叶斯方向估计，免训练框架(VLM+SH解耦)，HOS +34.4%/OSR-Bench +45.6%

5. **TouchWorld: A Predictive and Reactive Tactile Foundation Model for Dexterous Manipulation** - arXiv:2607.07287
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Tactile, Predictive World Model, Multi-timescale, Residual Correction, HIT Shenzhen+PHANES AI
   - 文档: papers/2026-07-10_05_TouchWorld_Tactile_Foundation.md
   - 亮点: 触觉双重角色(预测+反应)，三级多时间尺度架构(语义/动作/触觉)，残差纠正范式，Clean 65.0%/干扰 53.7%成功率

*最后更新时间: 2026-07-10*

## 2026-07-11 研究的论文（精选5篇）

1. **RynnWorld-4D: 4D Embodied World Models for Robotic Manipulation** - arXiv:2607.06559
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D World Model, RGB-DF, Diffusion, Tri-branch, Inverse Dynamics, DAMO Academy/Alibaba
   - 文档: papers/2026-07-11_01_RynnWorld_4D_4D_Embodied_World_Models_for_Robotic_Manipulati.md
   - 亮点: RGB-DF投影4D表示(同步生成RGB+Depth+Flow), 三分支Transformer+跨模态注意力, 254.4M帧Rynn4DDataset, 逆动力学头单次推理高频闭环控制

2. **CamVLA: From Fixed to Free Cameras - Calibration-Free View-Robust VLA** - arXiv:2607.05396
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: View-Robust VLA, Calibration-Free, Camera-Centric Action, Hand-Eye Matrix, NTU+Alibaba
   - 文档: papers/2026-07-11_02_From_Fixed_to_Free_Cameras_Calibration_Free_View_Robust_Visi.md
   - 亮点: 首个无标定视角鲁棒VLA——策略自己推断相机位姿, 相机中心动作+6-DoF手眼矩阵解耦, 自由向量变换数学正确性, 仅需单张RGB

3. **MultiUAV-Plat: LLM-Oriented Multi-UAV Collaborative Task Planning** - arXiv:2606.31073
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Multi-UAV, LLM Agent, Benchmark, RESTful API, Hidden Validation, NUDT
   - 文档: papers/2026-07-11_03_MultiUAV_Plat_An_LLM_Oriented_Platform_Benchmark_and_Framewo.md
   - 亮点: 首个LLM-agent导向多UAV协作平台, 75个任务/1500个NL任务/9396个验证检查, Agent4Drone 57.9% vs ReAct 30.6%(+27.3pp), 隐藏任务验证

4. **AugSplat: Radiance Field-Informed Gaussian Splatting for Sparse-View** - arXiv:2606.31556
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS, Sparse-View, NeRF Ensemble, View Augmentation, Uncertainty, Google+ETH Zurich
   - 文档: papers/2026-07-11_04_AugSplat_Radiance_Field_Informed_Gaussian_Splatting_for_Spar.md
   - 亮点: NeRF作为数据生成器(非最终表示), 集成方差→不确定性加权监督, Staged/Dual两种策略, 保持3DGS实时推理

5. **See-and-Reach: Precise VLN for UAVs (3DG-VLN)** - arXiv:2606.20045
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV-VLN-FOV, Dynamic 3D Direction, High-Resolution Dual-View, Waypoint Prediction, SDU+UTS
   - 文档: papers/2026-07-11_05_See_and_Reach_Precise_Vision_Language_Navigation_for_UAVs_wi.md
   - 亮点: 首次隔离"看到即到达"阶段+10米严格标准, 动态在线3D方向更新解决累积漂移, 高分辨率双视角(前视+下视), 2717条轨迹专用基准

## 2026-07-12 研究的论文（精选5篇）

1. **Track2Map: Online Deformable SLAM with Motion-Aware Pose Optimization in Robotic Surgery** - arXiv:2607.08408
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Deformable SLAM, Robotic Surgery, Motion Disentanglement, MICCAI 2026, UCL+Intuitive Surgical
   - 文档: papers/2026-07-12_01_Track2Map_Deformable_SLAM_Robotic_Surgery.md
   - 亮点: 光流方向圆标准差区分相机运动vs组织变形, 运动门控冻结/优化位姿, 跟踪驱动变形初始化, 无/噪声/干净位姿三种模式统一工作

2. **PanoLOG: Geometry and Gradient-based Partitioning for Panoramic Outdoor Reconstruction** - arXiv:2607.08769
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Panoramic 3DGS, ERP, Spatial Partitioning, Sky Sphere, Insta360 Research
   - 文档: papers/2026-07-12_02_PanoLOG_Panoramic_Outdoor_Reconstruction.md
   - 亮点: 首个全景专用分区策略G2PS, 几何+梯度双驱动相机-块分配, Pano360首个大规模全景基准(>200万㎡), 天空球建模

3. **MoE-GS: On the Design of Mixture-of-Experts for Dynamic Gaussian Splatting** - arXiv:2607.08250
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Dynamic 3DGS, Mixture-of-Experts, Multi-Deformation Modeling, MoDE, MoE-GS
   - 文档: papers/2026-07-12_03_MoE_GS_Dynamic_Gaussian_Splatting.md
   - 亮点: 系统分析单一形变模型局限(场景/空间/时间级), MoDE联合训练vs MoE-GS独立+路由两种策略, 开源MoE-GS Studio

4. **FabriVLA: A Lightweight Vision-Language-Action Model for Precise Multi-Task Manipulation** - arXiv:2607.08575
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Lightweight, Flow Matching, Gated Self-Attention, Shallow Layer Fusion, MT50 90%
   - 文档: papers/2026-07-12_04_FabriVLA_Lightweight_VLA_Manipulation.md
   - 亮点: 0.89B参数达MT50 90%成功率, 门控自注意力(零初始化渐进打开), 浅层VLM融合(layer6+layer14), 单阶段联合训练

5. **FSD-VLN: Fast-Slow Dual-System Modeling for Aerial Long-Horizon Vision-Language Navigation** - arXiv:2607.08359
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: UAV VLN, Fast-Slow Dual-System, Diffusion Transformer, Asynchronous, Pengcheng Lab
   - 文档: papers/2026-07-12_05_FSD_VLN_Aerial_Long_Horizon_VLN.md
   - 亮点: 快慢解耦(慢系统VLM+快系统DiT), 异步并行推理延迟降50%, DiT建模跨时间动作依赖, 成功率提升2倍

*最后更新时间: 2026-07-12*

## 2026-07-13 研究的论文（精选5篇）

1. **ACE-Brain-0.5: A Unified Embodied Foundational Model for Physical Agentic AI** - arXiv:2607.04426
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied AI, Foundation Model, SSR+, Self-Monitoring, Self-Improvement, Closed-Loop
   - 文档: papers/2026-07-13_01_ACE-Brain-0.5_Unified_Embodied_Foundation.md
   - 亮点: 五功能统一(感知/决策/交互/监控/改进), 8B单模型SSR+训练范式, Reactivate阶段防遗忘, 15基准14项超越前代

2. **Lift3D-VLA: Lifting VLA Models to 3D Geometry and Dynamics-Aware Manipulation** - arXiv:2607.06564
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 3D Point Cloud, GC-MAE, Layer-wise Temporal Action, 2D-to-3D Lifting
   - 文档: papers/2026-07-13_02_Lift3D-VLA_3D_Geometry_VLA.md
   - 亮点: 虚拟投影2D提升策略, GC-MAE重建+预测双目标, 层级时间动作建模, MetaWorld+10.8%/RLBench+11.1%

3. **Why Far Looks Up: Probing Spatial Representation in Vision-Language Models** - arXiv:2605.30161
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM Spatial Reasoning, Vertical-Distance Entanglement, Representation Probing, SpatialTunnel
   - 文档: papers/2026-07-13_03_Why_Far_Looks_Up_VLM_Spatial_Representation.md
   - 亮点: 发现VLM垂直-距离纠缠偏见, 数据规模加剧而非解决捷径, SpatialTunnel合成基准解耦垂直位置与深度, 表征质量预测鲁棒性

4. **WCog-VLA: A Dual-Level World-Cognitive VLA for End-to-End Autonomous Driving** - arXiv:2607.08375
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, Autonomous Driving, World Model, Game-CoT, ADDT, NAVSIM 92.9
   - 文档: papers/2026-07-13_04_WCog-VLA_World_Cognitive_Autonomous_Driving.md
   - 亮点: 双层世界认知(语义+生成), 博弈论思维链(Game-CoT), 对齐解耦扩散Transformer(ADDT), NAVSIM PDMS 92.9 SOTA

5. **TemporalGS: Training-Free Plug-and-Play Acceleration for 3DGS Rendering via Temporal Priors** - arXiv:2607.03390
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS, Rendering Acceleration, Temporal Priors, Training-Free, Plug-and-Play
   - 文档: papers/2026-07-13_05_TemporalGS_Training_Free_3DGS_Acceleration.md
   - 亮点: 首个训练无关3DGS渲染加速, 时间动态剔除+选择性渲染, 最高1.48×加速, 硬件光栅化兼容

*最后更新时间: 2026-07-13*

## 2026-07-14 研究的论文（精选5篇）

1. **PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving** - arXiv:2607.04637
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Autonomous Driving, 2D-to-2D Planning, GRPO, Decoupled Lifting
   - 文档: papers/2026-07-14_01_PixelPilot_Scalable_VLA_Autonomous_Driving.md
   - 会议: ECCV 2026

2. **MVP-Nav: Multi-layer Value Map Planner Navigator** - arXiv:2606.31919
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: RGB-only Navigation, 3D Foundation Model, VGGT, Semantic-Physical Alignment, Zero-shot
   - 文档: papers/2026-07-14_02_MVP-Nav_Multi-layer_Value_Map_Navigator.md

3. **DeGenseGS: Geometrically and Semantically Decoupled Surgical Scene Understanding in 4D Gaussian Splatting** - arXiv:2607.04761
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 4D Gaussian Splatting, Semantic-Geometric Decoupling, Surgical Scene, VLM, HexPlane
   - 文档: papers/2026-07-14_03_DeGenseGS_Decoupled_Surgical_4DGS.md

4. **GeoProp: Grounding Robot State in Vision for Generalist Manipulation** - arXiv:2607.07101
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Proprioception, Geometric Projection, FiLM, Robot Manipulation, Vision Grounding
   - 文档: papers/2026-07-14_04_GeoProp_Grounding_Robot_State_Vision.md
   - 机构: 阿里巴巴达摩学院

5. **MindEdit-Bench: Benchmarking Object-Level Counterfactual Spatial Reasoning in VLMs from In-the-Wild Photos** - arXiv:2607.00491
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Counterfactual Reasoning, Spatial Editing, VLM Benchmark, 3D Scene Graph, Cross-view
   - 文档: papers/2026-07-14_05_MindEdit-Bench_Counterfactual_Spatial_Reasoning.md
   - 数据集: HuggingFace (ZODAOfficial/MindEdit-Bench)

## 2026-07-15 研究的论文（精选5篇）

1. **ABot-3DWorld 0: A Universal World Model to Explore Any 3D Space** - arXiv:2607.11673
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, 3D Gaussian Splatting, SGP, Multimodal Generation, Geographic Anchoring
   - 文档: papers/2026-07-15_01_ABot-3DWorld_0_Universal_World_Model_3D_Space.md
   - 机构: 阿里巴巴高德地图

2. **SpaR3D-MoE: Adaptive 3D Spatial Reasoning from Sparse Views Meets Geometry-Inductive Mixture-of-Experts** - arXiv:2607.06620
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, MoE, Sparse RGB Views, VSI-Bench, ECCV 2026
   - 文档: papers/2026-07-15_02_SpaR3D_MoE_Adaptive_3D_Spatial_Reasoning.md
   - 发表: ECCV 2026

3. **GEM-Occ: From Visual Geometry Evidence to Embodied Semantic Occupancy Memory** - arXiv:2607.05543
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Semantic Occupancy, Gaussian Evidence Memory, Hierarchical Mapping, Free Space, HIOcc
   - 文档: papers/2026-07-15_03_GEM-Occ_Visual_Geometry_Embodied_Occupancy.md
   - 基准: HIOcc (ScanNet+ScanNet+++Matterport3D)

4. **SplatCtrl: Perception-Action Coupling via Gaussian Scene Representations and Reactive Robot Control** - arXiv:2607.08948
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Control Barrier Function, SDF, Reactive Control, Perception-Action Coupling
   - 文档: papers/2026-07-15_04_SplatCtrl_Perception_Action_Coupling_Gaussian.md
   - 发表: ICRA 2026

5. **MultiView-Bench: A Diagnostic Benchmark for World-Centric Multi-View Integration in VLMs** - arXiv:2607.08970
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Multi-View Integration, Allocentric, VLM Benchmark, ViewNavigator, Spatial Reasoning
   - 文档: papers/2026-07-15_05_MultiView-Bench_Diagnostic_Multi_View_VLM.md
   - 机构: Yale University

## 2026-07-16 研究的论文（精选5篇）

1. **WorldBagel: Uncovering the Power of Unified Multimodal Models for Vision-Language-Action-World Modeling** - arXiv:2607.03461
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLAW, Unified Model, BAGEL, Fourier Feature Action Tokenizer, World Modeling, VLA
   - 文档: papers/2026-07-16_01_WorldBagel_Unified_VLAW_Vision_Language_Action_World.md
   - 机构: Georgia Institute of Technology
   - 备注: Rejected by ECCV 2026

2. **RoboSnap: One-Shot Real-to-Sim Scene Generation for Generalizable Robot Learning and Evaluation** - arXiv:2607.06699
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Real-to-Sim, 3DGS, Layered Scene, SDF-Physics Optimization, DROID-Sim, Robot Learning
   - 文档: papers/2026-07-16_02_RoboSnap_One_Shot_Real_to_Sim_Robot_Learning.md
   - 机构: Shanghai AI Laboratory, SJTU, Zhejiang University, Tsinghua University

3. **Validate the Dream Before You Trust Its Verdict: Admissibility for World-Model Simulators** - arXiv:2607.07196
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Admissibility, L0-L4 Ladder, Trust Inversion, VV&A, Action-Robustness
   - 文档: papers/2026-07-16_03_Validate_Dream_World_Model_Admissibility.md
   - 领域: 自动驾驶安全验证

4. **ABot-AgentOS: A General Robotic Agent OS with Lifelong Multi-modal Memory** - arXiv:2607.10350
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Agent OS, Multi-modal Graph Memory, Verification-aware ReAct, EmbodiedWorldBench, Self-Evolution
   - 文档: papers/2026-07-16_04_ABot_AgentOS_General_Robotic_Agent_OS_Memory.md
   - 机构: AMap CV Lab

5. **ActiveFly-Bench: Aligning Embodied Question Answering with Vision-Language-Action for Aerial Embodied Perception** - arXiv:2607.10180
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: UAV, Air-EQA, Observation Behavior Planning, FLUC, 5-DoF Control, Embodied Perception
   - 文档: papers/2026-07-16_05_ActiveFly_Bench_UAV_Embodied_Perception_VLA.md
   - 机构: Tsinghua University, Manifold AI

---

## 2026-07-17 研究的论文（精选5篇）

1. **VistaVLA: Geometry- and Semantic-Aware 3D Gaussian-Grounded VLA for Robotic Manipulation** - arXiv:2607.12356
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, VLA, Semantic Cognitive Map, Merge-then-Query, Token Compression
   - 文档: papers/2026-07-17_01_VistaVLA_3D_Gaussian_Grounded_VLA.md
   - 机构: NTU Singapore, A*STAR I2R
   - 亮点: 99% token压缩，3D语义高斯作为VLA认知地图，OOD鲁棒性+22.8%

2. **GeoAnchor: Collaborative Reasoning via Latent Decomposition for 3D Spatial Understanding** - arXiv:2607.13454
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent Decomposition, Position/Direction/Geometry Latents, Interleaved Text-Latent Reasoning, MLLM
   - 文档: papers/2026-07-17_02_GeoAnchor_Latent_Decomposition_3D_Spatial.md
   - 机构: ACM MM 2026接收
   - 亮点: 三组件潜在分解(位置/方向/几何)，交错文本-潜在推理，协作训练策略

3. **Hallo4D: Multi-Modal Hallucination Mitigation for Consistent Spatio-Temporal Generation** - arXiv:2607.12752
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Hallucination Mitigation, 3D/4D Generation, LMM Detection, Generation-Detection-Correction, Multi-Model Voting
   - 文档: papers/2026-07-17_03_Hallo4D_Hallucination_Mitigation_Spatio_Temporal.md
   - 亮点: LMM作为空间一致性裁判，生成-检测-修正范式，model-agnostic

4. **DenseReward: Dense Reward Learning via Failure Synthesis for Robotic Manipulation** - arXiv:2607.13033
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Dense Reward, Failure Synthesis, Frame-Level, RL Training, Vision-Language Reward
   - 文档: papers/2026-07-17_04_DenseReward_Failure_Synthesis_Robotic.md
   - 亮点: 自动化失败数据合成管线，帧级密集奖励，支持MPC和RL

5. **SimWorlds: A Multi-Agent System for Dynamic 3D Scene Creation** - arXiv:2607.01766
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Multi-Agent, Dynamic 4D Scene, Text-to-Scene, Runtime State Inspection, 4DBuildBench
   - 文档: papers/2026-07-17_05_SimWorlds_Multi_Agent_Dynamic_3D_Scene.md
   - 机构: CMU (Ming-Hsuan Yang)
   - 亮点: 首个文本到动态4D场景系统，planner-coder-reviewer架构，运行时状态检查

---

## 2026-07-18 研究的论文（精选5篇）

1. **SeeSE3: Emergence of 3D Space in Vision Features** - arXiv:2607.14228
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: SE(3), Vision Foundation Model, Poincaré Adapter, Latent-Space Navigation, Visual Grid Code, Self-supervised
   - 文档: papers/2026-07-18_01_SeeSE3_Emergence_3D_Space_Vision_Features.md
   - 机构: Google DeepMind (Guibas, Ovsjanikov, Yang)
   - 亮点: 首次证明自监督视觉特征隐式包含SE(3)结构，Poincaré Task形式化，潜在空间导航

2. **AeroAct: Action-Centered World-Action Models for Language-Conditioned Quadrotor Flight** - arXiv:2026.07
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World-Action Model, Quadrotor, DiffAero, 3DGS Rendering, Sim-to-Real, Language-Conditioned
   - 文档: papers/2026-07-18_02_AeroAct_World_Action_Models_Quadrotor.md
   - 亮点: 首个面向四旋翼的WAM，DiffAero双渲染器管线，低成本手持采集设备

3. **SoftNav: Injecting 3D Scene Tokens into VLMs for Embodied Navigation** - arXiv:2607.14586
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Soft Token Injection, 3D Scene Encoder, VLM, Navigation, Representation Gap, Zero-shot Transfer
   - 文档: papers/2026-07-18_03_SoftNav_3D_Scene_Tokens_VLM_Navigation.md
   - 机构: 浙江大学 (IROS 2026)
   - 亮点: 首次量化文本序列化的表示差距，17M参数+1200样本达到SOTA，零样本迁移3个任务

4. **SpaceEra++: A Unified Framework Towards 3D Spatial Reasoning in Video** - arXiv:2026.07
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Video 3D Spatial Reasoning, VLM, Spatial Alignment, Progressive Reasoning, Dynamic Spatial Relations
   - 文档: papers/2026-07-18_04_SpaceErapp_3D_Spatial_Reasoning_Video.md
   - 亮点: 统一视频3D空间推理框架，感知→关系→推理层次化设计，空间对齐训练

5. **AeroVerse-SatAgent: UAV-Satellite Collaborative Spatial Reasoning Inspired by Dual Visual Pathway Theory** - arXiv:2026.06
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV-Satellite, Dual Visual Pathway, Multi-scale Spatial, What/Where Pathway, Cross-view
   - 文档: papers/2026-07-18_05_AeroVerse_SatAgent_UAV_Satellite_Spatial.md
   - 亮点: 认知科学双通路理论的AI映射，公里-厘米多尺度空间推理，异构多视角融合

---

## 2026-07-19 研究的论文（精选5篇）

1. **AeroAct: Action-Centered World-Action Models for Language-Conditioned Quadrotor Flight** - arXiv:2607.14997v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World-Action Model, Quadrotor Flight, Video Diffusion Transformer, Trajectory Prediction, 3DGS Rendering, Self-Guidance
   - 文档: papers/2026-07-19_01_AeroAct_WAM_Quadrotor.md
   - 机构: 北京理工大学
   - 亮点: 首个物理四旋翼WAM验证，训练-部署解耦设计（训练时视频监督，部署时仅动作解码），DiffAero+Isaac+3DGS三层数据管线，推理加速37.8%

2. **VistaVLA: Geometry- and Semantic-Aware 3D Gaussian-Grounded VLA for Robotic Manipulation** - arXiv:2607.12356v2
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Primitives, VLA, Semantic Grounding, Token Compression, Merge-then-Query, Cognitive Map
   - 文档: papers/2026-07-19_02_VistaVLA_3DGaussian_VLA.md
   - 机构: 南洋理工大学 EmPACT Lab, A*STAR
   - 亮点: 3D高斯原语作为VLA认知基元，MtQ实现99%token压缩（10^5→64），在线构建无需预建地图，OOD任务+30%

3. **SpaceEra++: A Unified Framework Towards 3D Spatial Reasoning in Video** - arXiv:2607.01784v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, VLM, ScenePick, SpaceAlign, GRPO, ScanForgeQA, Chain-of-Thought
   - 文档: papers/2026-07-19_03_SpaceEraPP_Spatial_Reasoning.md
   - 机构: 哈工大(深圳), 鹏城实验室 (NeurIPS 2025 Spotlight扩展)
   - 亮点: 全链路统一框架（数据→输入→训练→推理），ScanForgeQA 925K QA对，ScenePick空间-语义平衡采样，SpaceAlign双重约束RL

4. **Xiaomi-Robotics-U0: Unified Embodied Synthesis with World Foundation Model** - arXiv:2607.11643v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Foundation Model, 38B, Unified Training, Embodied Synthesis, Data Engine, Multi-view Generation
   - 文档: papers/2026-07-19_04_Xiaomi_Robotics_U0.md
   - 机构: 小米机器人
   - 亮点: 38B统一自回归框架，五维度结构化解耦控制，82.9×推理加速，World Arena第一，π₀.₅ OOD成功率36.9%→63.2%

5. **RxBrain: Embodied Cognition Foundation Model with Joint Language-Visual Reasoning and Imagination** - arXiv:2607.14187v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Embodied Cognition, Joint Language-Visual Planning, Visual Imagination, Mixture-of-Transformers, Subgoal Planning
   - 文档: papers/2026-07-19_05_RxBrain_Embodied_Cognition.md
   - 机构: 北京大学, 香港大学, 腾讯
   - 亮点: 语言-视觉互补的认知架构，联合计划序列（文本推理+视觉想象交替），自动视频→计划数据管线，RxBrain-Bench评估基准

## 2026-07-20 研究的论文（精选5篇）

1. **Instant NuRec: Feed-Forward 3D Gaussian Reconstruction for Driving Scene Simulation** - arXiv:2607.14203v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Feed-Forward 3DGS, Driving Simulation, Layered Output, 3DGUT, NuRec, AlpaSim
   - 文档: papers/2026-07-20_01_Instant_NuRec_Feed_Forward_3DGS_Driving_Sim.md
   - 机构: NVIDIA
   - 亮点: 1.5秒重建20秒多相机场景（10³-10⁴倍加速），分层输出（静态/动态/天空），Waymo PSNR +2.01dB

2. **SyncSpace: Layout-Conditioned 3D Gaussian Splatting for Space Reskinning in Mixed Reality** - arXiv:2607.10050v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: MR Space Reskinning, 3DGS, Layout Prior, Coarse-to-Fine Registration, Hand Tracking
   - 文档: papers/2026-07-20_02_SyncSpace_Layout_3DGS_MR_Reskinning.md
   - 机构: -
   - 亮点: 空间重皮肤化概念，布局先验条件化生成，物理-虚拟空间对齐，沉浸式世界替换

3. **REAL: Exploratory, Communicative, and Deployable — Vision-Driven Embodied Agents for Open-World Mobile Manipulation** - arXiv:2607.13653v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Agent, Sim-to-Real, Open-World Manipulation, VLM, Online RL, REAL-Bench
   - 文档: papers/2026-07-20_03_REAL_Vision_Driven_Embodied_Agents_Mobile.md
   - 机构: 上海AI Lab等 (ECCV 2026)
   - 亮点: 无Oracle感知sim-to-real一致API，241任务基准，真实双臂机器人78.3%成功率，超越商用VLM

4. **EgoHTR: Egocentric 4D Demonstrations of Human Terrain Traversal** - arXiv:2607.13472v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 4D Human Motion, Scene Reconstruction, Humanoid Robot, Terrain Traversal, Multi-sensor
   - 文档: papers/2026-07-20_04_EgoHTR_Egocentric_4D_Human_Terrain_Traversal.md
   - 机构: ETH Zurich, Microsoft, University of Toronto
   - 亮点: 55个场景对齐4D运动序列，150K+帧，可穿戴+3D扫描融合pipeline，Unitree G1部署

5. **JOP-VLN: Joint On-and-Off Policy Learning for Vision-and-Language Navigation** - arXiv:2607.13461v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLN, Imitation Learning, Reinforcement Learning, DAgger, High-Entropy Sampling
   - 文档: papers/2026-07-20_05_JOP_VLN_Joint_On_Off_Policy_VLN.md
   - 机构: - (IROS 2026)
   - 亮点: IL+RL首次整合，三阶段训练pipeline，R2R 69.9%新SOTA，错误校正优先轨迹排序

---

## 2026-07-21 研究的论文（精选5篇）

1. **DriftWorld: Fast World Modeling through Drifting** - arXiv:2607.15065v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Drifting Generative Model, Action-Conditioned Video Generation, Robot Planning, Policy Evaluation
   - 文档: papers/2026-07-21_01_DriftWorld_Fast_World_Modeling_Drifting.md
   - 机构: MIT, Harvard (Yilun Du)
   - 亮点: 单步前向传播30+FPS世界模型（比扩散快17倍），策略评估Pearson r=0.99，Action Accentuation技术

2. **WANDA: Worlds in One Demo — Synthetic Data Engine for Open-World Mobile Manipulation** - arXiv:2607.13154v2
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS World Substrate, One-Demo Learning, Trajectory Rearrangement, Cross-Embodiment, Synthetic Data
   - 文档: papers/2026-07-21_02_WANDA_Synthetic_Data_Engine_Mobile_Manipulation.md
   - 机构: Caltech (Guanya Shi, LecAR Lab)
   - 亮点: 单演示→数千训练轨迹，3DGS作为可操作世界基底，跨具身零样本部署，从照片生成3D世界

3. **COLMAR: Cooperative View Policy Learning for Multi-Agent Active 3D Reconstruction** - arXiv:2607.13524v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Multi-Agent, Active 3D Reconstruction, 3DGS, Parameter-Sharing PPO, View Policy
   - 文档: papers/2026-07-21_03_COLMAR_Cooperative_Multi_Agent_Active_3D.md
   - 机构: University of Maryland (Aniket Bera), IROS 2026
   - 亮点: 无通信多智能体协作（参数共享PPO），重建精度+54%覆盖+49%，3DGS质量作为RL奖励

4. **PGRD: Learning Physics-Guided Residual Dynamics for Deformable Object Simulation** - arXiv:2607.13451v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Physics Simulation, Residual Learning, Deformable Object, 3DGS Video Prediction, MPC
   - 文档: papers/2026-07-21_04_PGRD_Physics_Guided_Residual_Dynamics_Deformable.md
   - 机构: UIUC (Svetlana Lazebnik, Yunzhu Li)
   - 亮点: 弹簧-质点+Transformer残差混合范式，语言→目标图像→MPC操作规划，3DGS动态仿真

5. **SceneBind: Binding What and Where Across Vision, Audio and Language** - arXiv:2607.15265v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Omni-Modal, Semantic-Spatial Binding, Cross-Modal Retrieval, Audio-Visual Localization
   - 文档: papers/2026-07-21_05_SceneBind_Binding_What_Where_Multimodal.md
   - 机构: University of Washington (Eli Shlizerman)
   - 亮点: What+Where统一表示，轻量级空间token增强预训练编码器，双声道音频-视觉数据集

---

## 2026-07-22 研究的论文（精选5篇）

1. **E3DGS: Unified Geometric-Photometric Equivariance for 3D Gaussian Splatting via Color-as-Geometry Embedding** - arXiv:2607.15536
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, SE(3) Equivariance, Color-as-Geometry, Representation Theory, Wigner-D Matrix
   - 文档: papers/2026-07-22_01_E3DGS_Unified_Geometric_Photometric_Equivariance.md
   - 机构: University of Michigan (Maani Ghaffari)
   - 亮点: 首次将SH系数视为等变几何对象，𝔤𝔩(3)共轭统一几何+光度，O(1)成对交互无需CG张量积

2. **WCog-VLA: A Dual-Level World-Cognitive Vision-Language-Action Model for End-to-End Autonomous Driving** - arXiv:2607.08375
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, World Cognition, BEV, Game-CoT, ADDT, Autonomous Driving, Multi-Agent Trajectory
   - 文档: papers/2026-07-22_02_WCog_VLA_Dual_Level_World_Cognitive.md
   - 机构: Tongji University, NTU Singapore
   - 亮点: 双层世界认知（语义+生成），博弈论思维链推理（85k标注），NAVSIM SOTA PDMS 92.9

3. **Patch Policy: Efficient Embodied Control via Dense Visual Representations** - arXiv:2607.18236
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Dense Visual Features, ViT Patches, Block-Causal Attention, Efficient Control, LeCun
   - 文档: papers/2026-07-22_03_Patch_Policy_Dense_Visual_Representations.md
   - 机构: NYU, Meta-FAIR, AMI Labs (Yann LeCun, Lerrel Pinto)
   - 亮点: 0.7%参数超越OpenVLA-OFT 18%，~11ms推理，block-causal掩码保留空间细节

4. **Depth-Regularized JEPA World Models Learn More Transferable Representations from Real Outdoor Robot Data** - arXiv:2607.16314
   - 相关性: ⭐⭐⭐⭐
   - 关键词: JEPA, LeWorldModel, Depth Regularization, SIGReg, Outdoor Robot, Transferable
   - 文档: papers/2026-07-22_04_Depth_Reg_JEPA_World_Model_Transferable.md
   - 机构: Aigen (agricultural robot fleet)
   - 亮点: 训练时深度先验+推理时纯RGB，18M参数紧凑JEPA，VO误差降低33%，零推理成本几何注入

5. **PhyAgentOS: A Self-Evolving Operating System for Embodied Agents with Decoupled Cognitive Planning and Physical Execution** - arXiv:2607.16636
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied OS, State-as-a-File, Session-Centered Runtime, Semantic Verification, Epistemic Memory
   - 文档: papers/2026-07-22_05_PhyAgentOS_Self_Evolving_OS_Embodied.md
   - 机构: SCUT, Sun Yat-sen University (Liang Lin)
   - 亮点: 语义验证层填补"执行终止≠任务完成"空白，文件系统协议解耦认知-物理，19+具身验证

## 2026-07-23 研究的论文（精选5篇）

1. **Masked Visual Actions for Unified World Modeling** - arXiv:2607.19343
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: world model, video generation, VLA, masked actions, unified modeling
   - 机构: Stanford, MIT, Columbia, UC Berkeley (Li Fei-Fei, Jiajun Wu)
   - 文档: papers/2026-07-23_01_Masked_Visual_Actions_Unified_World_Modeling.md
   - 核心贡献: 提出像素空间masked visual action接口，单一checkpoint统一前向动力学+逆向动作推断

2. **Agentic Real2Sim: Physics-based World Modeling with Vision-Language Agents** - arXiv:2607.19190
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: real2sim, VLM agents, physics simulation, world model, episodic twin
   - 机构: JHU, UCLA, USC, MIT (Alan Yuille, Chenfanfu Jiang)
   - 文档: papers/2026-07-23_02_Agentic_Real2Sim_Physics_World_Modeling.md
   - 核心贡献: VLM Agent自动化Real2Sim流程，跨域统一(刚体/可变形体/人形)，开源VLM支持

3. **ZeroSplat: Generalized Referring Segmentation in 3D Gaussian Splatting** - arXiv:2607.18801
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, language segmentation, scene understanding, zero-shot, ECCV 2026
   - 发表: ECCV 2026
   - 文档: papers/2026-07-23_03_ZeroSplat_Generalized_Referring_Segmentation_3DGS.md
   - 核心贡献: Training-free zero-feature 3DGS分割，支持任意数量目标的广义referring segmentation

4. **RoboInter1.5: A Holistic Intermediate Representation Suite for Embodied World Modeling** - arXiv:2607.18709
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: embodied, world model, intermediate representation, manipulation, VQA, VLA
   - 机构: Beihang, Shanghai AI Lab, CUHK (Jiangmiao Pang)
   - 文档: papers/2026-07-23_04_RoboInter1.5_Holistic_Intermediate_Representation.md
   - 核心贡献: 230k episode密集标注10+种中间表示，VQA+VLA+World三模块联动

5. **Event3R: Asynchronous-to-Global 3D Reconstruction from Event Camera** - arXiv:2607.15727
   - 相关性: ⭐⭐⭐⭐
   - 关键词: event camera, 3D reconstruction, spatial-temporal, robotics, IROS 2026
   - 发表: IROS 2026
   - 文档: papers/2026-07-23_05_Event3R_Async_to_Global_3D_Reconstruction.md
   - 核心贡献: 首个前馈事件流到3D点云重建框架，MBM自监督预训练解决数据匮乏

---

## 2026-07-25 研究的论文（精选5篇）

1. **3D-Aware VLMs with Implicit and Explicit Geometries (VLM-IE3D)** - arXiv:2607.21595v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, 3D awareness, implicit geometry, explicit geometry, RGB-only, ECCV 2026
   - 机构: NTU, DAMO Academy Alibaba, HuPan Lab
   - 文档: papers/2026-07-25_01_3D_Aware_VLM_IE3D_Implicit_Explicit_Geometries.md
   - 核心贡献: 首个同时使用隐式(IGT)+显式(EGT)3D几何Token增强VLM的统一框架，RGB-only实现多任务SOTA

2. **SafeRelBench: A Spatial-Relation-Aware Benchmark for Process-Level Safety in VLM-Driven Embodied Agents** - arXiv:2607.14543v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: safety benchmark, spatial relations, process-level safety, embodied agents, VLM
   - 机构: BUPT, BIGAI
   - 文档: papers/2026-07-25_02_SafeRelBench_Spatial_Relation_Safety_VLM_Embodied.md
   - 核心贡献: 首个将空间关系（支撑/包含/邻近）作为安全评估核心维度的过程级基准，揭示任务成功≠安全合规

3. **GeoGS-SLAM: Online Monocular Reconstruction Using Gaussian Splatting with Geometric Priors** - arXiv:2607.11184v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: SLAM, 3D Gaussian Splatting, geometric priors, VGGT, monocular, RGB-only
   - 机构: Zhejiang University
   - 文档: papers/2026-07-25_03_GeoGS_SLAM_Monocular_Reconstruction_Geometric_Priors.md
   - 核心贡献: 首个结合VGGT前馈几何先验与3DGS光度优化的RGB-only SLAM系统，闭环重建管线实现高保真+高精度

4. **VTM-Nav: Hierarchical Visual-Topological Memory for Cross-Episode Object-Goal Navigation** - arXiv:2607.14514v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: object-goal navigation, cross-episode, visual-topological memory, VLM, training-free
   - 机构: CASIA, UCAS, Tsinghua
   - 文档: papers/2026-07-25_04_VTM_Nav_Cross_Episode_Visual_Topological_Memory.md
   - 核心贡献: 提出跨回合ObjectNav新设定，层次化视觉拓扑记忆（房间+物体）实现无训练经验复用

5. **PhysCoRe: Physics-Corrected Residual World Models for Material-Aware Deformable Dynamics** - arXiv:2607.20653v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: world model, deformable objects, MPM, material identification, residual correction
   - 机构: Georgia Tech
   - 文档: papers/2026-07-25_05_PhysCoRe_Physics_Corrected_Residual_World_Model.md
   - 核心贡献: 物理仿真器+学习模块混合架构，从运动推断材料属性（MfM）+内部残差校正（RfD）

## 2026-07-26 研究的论文（精选5篇）

1. **GLAM-SLAM: Real-time Gaussian Large-scale Mapping via Flow Densification and Spatial Decomposition** - arXiv:2607.21416
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS SLAM, 大规模建图, 流引导致密化, 空间分解, 实时
   - 会议: IROS 2026
   - 文档: papers/2026-07-26_01_GLAM_SLAM_Real_Time_Large_Scale_Mapping.md

2. **KineBench: Benchmarking Embodied World Models via IDM-Free Kinematic Grounding** - arXiv:2607.19876
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied世界模型, 闭环评估, 运动学接地, SPARC, Manipulability
   - 会议: ECCV 2026
   - 文档: papers/2026-07-26_02_KineBench_Embodied_World_Model_Kinematic_Grounding.md

3. **Athena-Brain Technical Report: An Efficient Robot Brain for General Intelligence** - arXiv:2026-07-21
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 紧凑机器人大脑, 设备端部署, 高层推理+底层执行, Embodied AI系统
   - 类型: Technical Report
   - 文档: papers/2026-07-26_03_Athena_Brain_Robot_General_Intelligence.md

4. **Beyond Episodic Evaluation: Memory Architectural Bottlenecks in Sequential Embodied QA** - arXiv:2026-07-23
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间记忆瓶颈, 序列化评估, episodic vs sequential, 架构限制
   - 机构: UMD, UT Austin, NVIDIA
   - 文档: papers/2026-07-26_04_Beyond_Episodic_Memory_Bottlenecks_Embodied_QA.md

5. **WorldScape Policy 2.0: Steerable World Action Modeling with Reasoning-Augmented Memory** - arXiv:2607.18840
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, 长短期事件记忆, ManipEvent-5M, 语义强制, 多模态控制
   - 机构: 清华, 上交
   - 文档: papers/2026-07-26_05_WorldScape_Policy_2_Reasoning_Augmented_Memory.md

## 2026-07-27 研究的论文（精选5篇）

1. **Splat-based 3D Scene Reconstruction with Extreme Motion-blur** - arXiv:2607.16926
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, 运动模糊, RGB-D重建, 联合优化, 低光照鲁棒性
   - 会议: ICCV 2025
   - 机构: KAIST, HYPERGRAM
   - 文档: papers/2026-07-27_01_Splat_based_3D_Scene_Reconstruction_with_Extreme_Motion.md

2. **GPOcc++: Unified Sparse Gaussian Occupancy Prediction with Visual Geometry Priors** - arXiv:2607.13481
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 占用预测, 稀疏高斯, 视觉几何先验, 表面到体积转换, 室内外统一
   - 会议: CVPR 2026 (扩展版)
   - 机构: HKUST(GZ), CUHK(SZ), Sun Yat-sen Univ
   - 文档: papers/2026-07-27_02_GPOccpp_Unified_Sparse_Gaussian_Occupancy_Predicti.md

3. **Worlds in One Demo (WANDA): A Synthetic Data Engine for Learning Open-World Mobile Manipulation** - arXiv:2607.13154
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 合成数据引擎, 一次演示, 移动操作, 3DGS世界重建, 跨环境泛化
   - 机构: Caltech (LeCAR Lab)
   - 文档: papers/2026-07-27_03_Worlds_in_One_Demo_A_Synthetic_Data_Engine_for_Lea.md

4. **Robostral Navigate: Scalable Vision-Language Navigation from Monocular RGB** - arXiv:2607.20785
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLN, 单目RGB, 指向导航, Prefix-Caching, 跨身体泛化
   - 机构: Meta/FAIR相关
   - 文档: papers/2026-07-27_04_Robostral_Navigate.md

5. **ZONDA: Zero-shot Object Navigation with Dynamic Avoidance in Multi-floor Environments** - arXiv:2607.21025
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 零样本导航, 多层规划, 动态行人避障, 多视角验证, VLM
   - 机构: SUSTech, Direct Drive Tech, Great Bay University
   - 文档: papers/2026-07-27_05_ZONDA_Zero_shot_Object_Navigation_with_Dynamic_Avo.md

## 2026-07-28 研究的论文（精选5篇）

1. **ViTacWorld: Scaling Visuo-Tactile World Models for Contact-Rich Robot Manipulation** - arXiv:2607.XXXXX
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: visuo-tactile, world model, robot manipulation, dream data, action-conditioned
   - 机构: ShanghaiTech University, InstAdapt
   - 文档: papers/2026-07-28_01_ViTacWorld_Visuo_Tactile_World_Models_Contact_Rich.md

2. **3D-Aware VLMs with Implicit and Explicit Geometries (VLM-IE3D)** - arXiv:2607.21595
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, 3D awareness, implicit geometry, explicit geometry, RGB-only, ECCV 2026
   - 会议: ECCV 2026
   - 机构: NTU, Shanghai AI Lab
   - 文档: papers/2026-07-28_02_3D_Aware_VLMs_Implicit_Explicit_Geometries.md

3. **SiPhy: Single-Image Physical Property Reasoning** - arXiv:2607.22355
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: physical reasoning, single-image, material estimation, mass, stiffness, ECCV 2026
   - 会议: ECCV 2026
   - 文档: papers/2026-07-28_03_SiPhy_Single_Image_Physical_Property_Reasoning.md

4. **MissionBench: Zero-Shot Mission-Level Evaluation for Aerial MLLM Agents** - arXiv:2607.22014
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV, MLLM, aerial, benchmark, mission-level, embodied, zero-shot
   - 机构: University of Amsterdam, University of Freiburg
   - 文档: papers/2026-07-28_04_MissionBench_Zero_Shot_Aerial_MLLM_Agents.md

5. **Robot-Factored World Models via Robot Rendering** - arXiv:2607.XXXXX
   - 相关性: ⭐⭐⭐⭐
   - 关键词: world model, robot rendering, factorization, video generation, cross-embodiment
   - 机构: University of Maryland (Hanbyul Joo)
   - 文档: papers/2026-07-28_05_Robot_Factored_World_Models_Robot_Rendering.md

## 2026-07-29 研究的论文（精选5篇）

1. **Data Pyramid for Embodied Manipulation** - arXiv:2607.24744v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: embodied data pyramid, data recipe, VLA, world-action model, tactile data, survey
   - 机构: HKU, NTU, SJTU, CUHK, PKU
   - 文档: papers/2026-07-29_01_Data_Pyramid_Embodied_Manipulation.md

2. **DeVA: Decoupled Video-Action Model with Physical Guidance** - arXiv:2607.24159v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: video-action model, decoupled experts, affordance, depth, Cosmos-Predict2, robot policy
   - 机构: UC Irvine, Georgia Tech
   - 文档: papers/2026-07-29_02_DeVA_Decoupled_Video_Action_Model.md

3. **N₀-TWAM: Scaling Tactile-Native World-Action Model** - arXiv:2607.23783v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: tactile world-action model, MoT, NeoForce, contact-rich manipulation, predict-then-act
   - 机构: NeoteAI, Fudan TEAI
   - 文档: papers/2026-07-29_03_N0_TWAM_Tactile_Native_World_Action_Model.md

4. **Real2Sim2Real for VLA Manipulation: AMD ROCm Pipeline** - arXiv:2607.22997v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Real2Sim, 3DGS, Genesis, SmolVLA, ROCm, sim-to-real, Franka
   - 机构: AMD AIG, BIT
   - 会议: WAICA 2026
   - 文档: papers/2026-07-29_04_Real2Sim2Real_VLA_AMD_ROCm.md

5. **VoLN: Vision-Only Long-Horizon Navigation** - arXiv:2607.21400v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: vision-only navigation, long-horizon, UAV, benchmark, beacons, spatial reasoning
   - 机构: Beihang University
   - 文档: papers/2026-07-29_05_VoLN_Vision_Only_Long_Horizon_Navigation.md

## 2026-07-30 研究的论文（精选5篇）

1. **SONG: A Photorealistic 3D Gaussian Simulation Platform for Benchmarking Social Navigation** - arXiv:2607.25219v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, social navigation, LLM behavior, Kimodo motion, sim-to-real, benchmark
   - 机构: Beijing Institute of Technology
   - 文档: papers/2026-07-30_01_SONG_Photorealistic_3D_Gaussian_Social_Navigation.md

2. **DC-WAM: Dynamic-Centric Visual Supervision and Reasoning for World-Action Models** - arXiv:2607.25918v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World-Action Model, dynamic-centric, DynaRoute, OOD robustness, flow matching
   - 机构: 多机构合作
   - 文档: papers/2026-07-30_02_DC_WAM_Dynamic_Centric_World_Action_Models.md

3. **WorldDiT: A Unified Diffusion Architecture for World and Action Modeling** - arXiv:2607.23909v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: unified DiT, diffusion policy, world modeling, RGB patch prediction, sub-billion
   - 机构: Bagel AI
   - 文档: papers/2026-07-30_03_WorldDiT_Unified_Diffusion_World_Action_Modeling.md

4. **Spatial-IQ: Deconstructing Spatial Intelligence via Hierarchical Capability Tests** - arXiv:2607.?????
   - 相关性: ⭐⭐⭐⭐
   - 关键词: spatial intelligence, hierarchical evaluation, MLLM, diagnostic benchmark, perception-cognition-reasoning
   - 机构: 多机构合作
   - 文档: papers/2026-07-30_04_SpatialIQ_Deconstructing_Spatial_Intelligence_Hierarchical.md

5. **SAM3D-Guided Object-Centric Representation Alignment for VLA Models** - arXiv:2607.?????
   - 相关性: ⭐⭐⭐⭐
   - 关键词: SAM3D, object-centric, 3D representation, VLA, π₀, occlusion, pose variation
   - 机构: 多机构合作
   - 文档: papers/2026-07-30_05_SAM3D_Guided_Object_Centric_VLA_Alignment.md

## 2026-07-31 研究的论文（精选5篇）

1. **SpatialQ: Understanding 3D Gaussian Splatting Scene Quality via Visual-based MLLM** - arXiv:2607.26595v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS quality assessment, MLLM reasoning, VGGT, depth+point cloud, degradation diagnosis
   - 机构: 北京大学, 鹏城实验室, 福州大学
   - 文档: papers/2026-07-31_01_SpatialQ_3DGS_Quality_MLLM.md

2. **TurboVLA: Real-Time Vision-Language-Action Model at 32 Hz on an RTX 4090 with <1 GB VRAM** - arXiv:2607.27205v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, V+L→A, Grounding DINO, non-autoregressive, real-time, 0.2B params
   - 机构: 华中科技大学, 华为
   - 文档: papers/2026-07-31_02_TurboVLA_Real_Time_VLA.md

3. **ByDeWay-V2: Explainable and Resource-Efficient Spatial Reasoning in MLLMs** - arXiv:2607.27145v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: spatial reasoning, MLLM, YOLO-World, geometric predicates, depth layering, auditable
   - 机构: Heritage Institute of Technology, IAIRO, Intel
   - 文档: papers/2026-07-31_03_ByDeWay_V2_Explainable_Spatial_Reasoning.md

4. **Genie Sim PanoWorld: Infinite Indoor 3D World Generation via Panoramic Scene Modeling** - arXiv:2607.26646v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: panorama-to-3DGS, NavMesh trajectory, video diffusion, PanoVGGT, embodied AI simulation
   - 机构: 字节跳动
   - 文档: papers/2026-07-31_04_Genie_Sim_PanoWorld_Infinite_3D_World.md

5. **Pegasus: From Passive Video to Editable Experience for Embodied Intelligence** - arXiv:2607.26903v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: cross-embodiment transfer, task graph, affordance latent, physics verification, human video
   - 机构: 未明确
   - 文档: papers/2026-07-31_05_Pegasus_Passive_Video_to_Editable_Experience.md

---

## 2026-08-01 研究的论文（精选5篇）

1. **ODEWorld: A Continuous Predictive Architecture via Physical-Time Flow** - arXiv:2607.27924
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: continuous-time world model, ODE, PT-Flow, JVP supervision, representation collapse, backward prediction
   - 机构: Tsinghua AIR, UC Berkeley BAIR
   - 文档: papers/2026-08-01_01_ODEWorld_Continuous_Predictive_Physical_Time_Flow.md

2. **World Action Planner: Generalizable Decision-Making with Action-Conditioned World Models** - arXiv:2607.27599
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: model-based planning, pose-image conditioning, VLM agent, imagination-evaluation loop, policy-as-tool
   - 机构: Harvard University (Yilun Du)
   - 文档: papers/2026-08-01_02_WAP_World_Action_Planner_Generalizable_Decision.md

3. **SeeSE3: Emergence of 3D Space in Vision Features** - arXiv:2607.14228
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: SE(3) emergence, Poincaré adapter, latent space navigation, visual grid code, self-supervised
   - 机构: Google DeepMind
   - 文档: papers/2026-08-01_03_SeeSE3_Emergence_3D_Space_Vision_Features.md

4. **ContactFlow: A Video Action Conditioning That Transfers Across Embodiments** - arXiv:2607.26579
   - 相关性: ⭐⭐⭐⭐
   - 关键词: contact flow, cross-embodiment transfer, embodiment-agnostic, video world model, propose-imagine-verify-act
   - 机构: University of Bonn, Lamarr Institute
   - 文档: papers/2026-08-01_04_ContactFlow_Video_Action_Conditioning_Cross_Embodiment.md

5. **What Can Latent World Models Know? Physical Parameter Identifiability in Multimodal Predictive Representations** - arXiv:2607.27017
   - 相关性: ⭐⭐⭐⭐
   - 关键词: identifiability map, PokeWorld, certificate-gated protocol, lazy equilibrium, SIGReg, physical parameters
   - 机构: NYU, CMU, Columbia University
   - 文档: papers/2026-08-01_05_Latent_WM_Physical_Parameter_Identifiability.md

## 2026-08-02 研究的论文（精选5篇）

1. **QuantWAMs: Calibrating at the Right Granularity for World Action Models** - arXiv:2607.28405
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Action Models, post-training quantization, shared-basis calibration, co-training saliency, rollout auditing, W4A4
   - 机构: (未明确)
   - 文档: papers/2026-08-02_01_QuantWAMs_Calibrating_World_Action_Models.md

2. **ViewMind3D: Modular View-Aware Inference for Training-Free 3D-QA** - arXiv:2607.28442
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: training-free 3D-QA, BEV viewpoint indicator, modular orchestration, multi-view selection, role-based reasoning
   - 机构: UT Arlington, NCKU
   - 文档: papers/2026-08-02_02_ViewMind3D_Modular_View_Aware_3D_QA.md

3. **CG-World: A Large-Scale World-State Dataset and Protocol for World Models** - arXiv:2607.26xxx
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: world-state dataset, evaluation protocol, hierarchical representation, diagnostic evaluation, world models
   - 机构: (未明确)
   - 文档: papers/2026-08-02_03_CGWorld_Large_Scale_World_State_Dataset.md

4. **Enfold: Folding World-Generator Computation into Predictive Representations for Efficient Embodied Control** - arXiv:2607.26657
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: computation folding, predictive representation, world generator distillation, multi-level states, gradient isolation, embodied control
   - 机构: (未明确)
   - 文档: papers/2026-08-02_04_Enfold_Folding_World_Generator_Predictive.md

5. **GeoAnchor: Collaborative Reasoning via Latent Decomposition for 3D Spatial Understanding** - arXiv:2607.13454
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: orthogonal latent decomposition, position/direction/geometry latents, interleaved text-latent reasoning, collaborative training, ACM MM 2026
   - 机构: (未明确)
   - 文档: papers/2026-08-02_05_GeoAnchor_Collaborative_Reasoning_3D_Spatial.md

## 2026-08-03 研究的论文（精选5篇）

1. **ACE-Data-0: Human-Centric Ambient Capture as Embodied Data Engine** - arXiv:2607.28625
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: embodied data engine, multi-modal synchronization, hand-object interaction, tactile sensing, home-scene HOI dataset
   - 机构: S-Lab NTU, ACE Robotics
   - 文档: papers/2026-08-03_01_ACE_Data_0_Human_Centric_Ambient_Capture_Embodied.md

2. **EgoGenesis: Egocentric World-Action Modeling with Online Anchored Projective Memory and Action-3D RoPE** - arXiv:2607.28243
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: egocentric video generation, OAPM, A3D-RoPE, world-action simulator, data augmentation, multi-embodiment
   - 机构: SJTU, Alibaba Group, HKUST
   - 文档: papers/2026-08-03_02_EgoGenesis_Egocentric_World_Action_Modeling_OAPM_A3D.md

3. **Hand-Object Interaction in the Age of Large Foundation Models: Reconstruction, Generation, and Embodied Transfer** - arXiv:2607.28394
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: HOI survey, foundation-model priors, geometric/semantic/visual priors, injection mechanisms, embodied transfer
   - 机构: 多家机构
   - 文档: papers/2026-08-03_03_HOI_Foundation_Models_Reconstruction_Generation_Embodied.md

4. **AdaAnchor4D: Anchor-Conditioned Spatiotemporal Feature Aggregation for Monocular UAV 4D Reconstruction** - arXiv:2607.28320
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV 4D reconstruction, dynamic Gaussian splatting, anchor-conditioned aggregation, decoupled deformation, density-adaptive coordinate warping
   - 机构: Xidian University, Sun Yat-sen University
   - 文档: papers/2026-08-03_04_AdaAnchor4D_Anchor_Conditioned_Spatiotemporal_UAV_4D.md

5. **Self-Evolving Learning for Embodied AI with Criticality Model** - arXiv:2607.28251
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: self-evolving training, criticality model, importance sampling, failure prediction, policy routing, information density
   - 机构: 多家机构
   - 文档: papers/2026-08-03_05_Self_Evolving_Learning_Embodied_AI_Criticality.md

## 2026-08-04 研究的论文（精选5篇）

1. **WCM: A World Critic Model for Vision-Language-Action Reinforcement Learning** - arXiv:2607.29613
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Critic Model, VLA-RL, LeJEPA, POMDP, value estimation, world modeling, Pi0/OpenVLA-OFT
   - 机构: 同济大学, 上海创新研究院, 复旦大学
   - 文档: papers/2026-08-04_01_WCM_World_Critic_Model_VLA_RL.md

2. **Spatial-IQ: Deconstructing Spatial Intelligence via Hierarchical Capability Tests** - arXiv:2607.2XXXX
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: spatial intelligence, hierarchical capability tests, perception-cognition separation, synthetic evaluation, MLLM diagnosis
   - 机构: MIT, NYU
   - 文档: papers/2026-08-04_02_Spatial_IQ_Deconstructing_Spatial_Intelligence.md

3. **3D-Aware VLMs with Implicit and Explicit Geometries** - arXiv:2607.2XXXX
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D-aware VLM, implicit geometry, explicit geometry, depth understanding, multi-modal fusion
   - 机构: NTU, Sea AI Lab
   - 文档: papers/2026-08-04_03_3D_Aware_VLMs_Implicit_Explicit_Geometries.md

4. **SONG: A Photorealistic 3D Gaussian Simulation Platform for Benchmarking Social Navigation** - arXiv:2607.2XXXX
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS simulation, social navigation, pedestrian avatars, semantic trajectories, embodied AI infrastructure
   - 机构: 北京交通大学
   - 文档: papers/2026-08-04_04_SONG_3DGS_Social_Navigation_Platform.md

5. **BWM: A Low-Cost High-Fidelity World Simulator for Robot Learning** - arXiv:2607.2XXXX
   - 相关性: ⭐⭐⭐⭐
   - 关键词: world simulator, low-cost, high-fidelity, robot learning, functional fidelity, hybrid rendering
   - 机构: 待确认
   - 文档: papers/2026-08-04_05_BWM_Low_Cost_World_Simulator_Robot_Learning.md

## 2026-08-05 研究的论文（精选5篇）

1. **SpatioLM: Towards General Physical Spatial Intelligence in Vision-Language Models** - arXiv:2608.01899
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: spatial intelligence, VLM, plug-and-play module, pseudo depth supervision, VSI-Bench, non-invasive, frozen backbone
   - 机构: Xiaomi Research
   - 文档: papers/2026-08-05_01_SpatioLM_Physical_Spatial_Intelligence_VLM.md

2. **SelfWAM: A Self-Grounded Unified World Action Model for Fast Robot Control** - arXiv:2608.00725
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, self-grounded, clean-action conditioning, robot self-mask prediction, Mixture-of-Transformers, action-conditioned future
   - 机构: 上海交通大学
   - 文档: papers/2026-08-05_02_SelfWAM_Self_Grounded_World_Action_Model.md

3. **Faster-WAM: Do World Action Models Need Deep Action Modules?** - arXiv:2608.02365
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: WAM, DoT, single-layer action head, docking interface, RoPE realignment, 66.5ms inference, OOD generalization
   - 机构: McMaster University
   - 文档: papers/2026-08-05_03_Faster_WAM_Deep_Action_Modules.md

4. **DF³: World Modeling via Decoder-Free Feature Forecasting in Autonomous Navigation** - arXiv:2608.02428
   - 相关性: ⭐⭐⭐⭐
   - 关键词: decoder-free, feature forecasting, world modeling, MACF, optical flow, spatial queries, autonomous navigation
   - 机构: Imperial College London
   - 文档: papers/2026-08-05_04_DF3_Decoder_Free_Feature_Forecasting.md

5. **OC-VLA++: Monocular Geometry-Guided Cross-View Consistency for Viewpoint-Robust Robotic Manipulation** - arXiv:2608.01066
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, cross-view equivariance, geometry-guided supervision, viewpoint generalization, camera coordinate grounding, paired-view training
   - 机构: Sydney University
   - 文档: papers/2026-08-05_05_OC_VLA_pp_Cross_View_Consistency.md

## 2026-08-07 研究的论文（精选5篇）

1. **DerainSplat: Feed-Forward Clean 3D Gaussian Splatting from Sparse Rainy Views** - arXiv:2608.02191v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Weather Robustness, Feed-Forward, Deraining, Spatial Intelligence
   - 文档: papers/2026-08-07_01_DerainSplat_Clean_3DGS_Rainy_Views.md
   - 核心贡献: 首个前馈雨雾→干净3DGS重建框架，四阶段物理引导合成管线

2. **RORA: Realistic Object Reconstruction with Articulation** - arXiv:2608.04842v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Object Articulation, Sim-to-Real, Robot Learning, Mixed Representation
   - 文档: papers/2026-08-07_02_RORA_Realistic_Object_Reconstruction_Articulation.md
   - 核心贡献: 单次静态扫描推断关节轴，3DGS+Mesh+URDF混合表示导出

3. **AtVLA: Look Where It Matters - Adaptive Visual Refinement for VLA Models** - arXiv:2608.02197v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Attention Artifacts, Register Token, Uncertainty, Adaptive Cropping
   - 文档: papers/2026-08-07_03_AtVLA_Adaptive_Visual_Refinement_VLA.md
   - 核心贡献: 揭示VLA注意力伪影与空间感知关联，Register+不确定性门控裁剪

4. **DecoupleGS: Interactive 3D Gaussian Splatting for E2E Autonomous Driving Testing** - arXiv:2608.01761v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS, Autonomous Driving, Closed-Loop Simulation, Scene Decomposition
   - 文档: papers/2026-08-07_04_DecoupleGS_Interactive_3DGS_Autonomous_Driving.md
   - 核心贡献: 解耦3DGS框架解决闭环仿真的效率/几何/光度三大冲突

5. **MobileWAM: Bridging World Action Models to Mobile Manipulation with Chain-of-Foresight** - arXiv:2608.04657v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Mobile Manipulation, MoE, Chain-of-Foresight, Video Diffusion
   - 文档: papers/2026-08-07_05_MobileWAM_World_Action_Model_Mobile_Manipulation.md
   - 核心贡献: 首个移动操作WAM，Mobile MoE+CoF实现训练密集监督推理零成本

---

## 2026-08-08 研究的论文（精选5篇）

1. **LAWM-3D: Learning 3D-Aware Latent Actions from Human Videos for Generalizable Robot World Models** - arXiv:2608.05706
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent Action Model, 3D-Aware, Multi-View, Geometric Alignment, World Model
   - 文档: papers/2026-08-08_01_LAWM-3D_3D_Aware_Latent_Actions_Human_Videos_World_Models.md
   - 核心贡献: 揭示多视角LAM失败模式，三重设计（统一标记化+几何对齐+非单射重建）实现3D感知潜在动作

2. **ω-0 (WA-0): A Latent Predictive World Action Model for Concurrent Humanoid Loco-Manipulation** - arXiv:2608.06375
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Humanoid, Loco-Manipulation, Latent Prediction, Diffusion
   - 文档: papers/2026-08-08_02_WA-0_Latent_Predictive_World_Action_Humanoid_LocoManipulation.md
   - 核心贡献: 首个全身协调WAM，潜在预测代替视频重建，40h+ ω-HOME数据集

3. **XEWorld: Can Action-Conditioned World Models Generalize to Unseen Robot Embodiments?** - arXiv:2608.05799
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Cross-Embodiment, World Model Evaluation, Diagnostic Benchmark, Visual Pattern Matching
   - 文档: papers/2026-08-08_03_XEWorld_Action_Conditioned_World_Models_Unseen_Embodiments.md
   - 核心贡献: 揭示当前世界模型本质是2D视觉模式匹配器，跨形态泛化需要架构创新解耦外观与物理

4. **GeniWorld: A Generalizable Interactive World Model for Robotic Manipulation via Visual Actions** - arXiv:2608.06332
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Interactive World Model, Visual Actions, URDF Rendering, Zero-Shot Generalization
   - 文档: papers/2026-08-08_04_GeniWorld_Generalizable_Interactive_World_Model_Visual_Actions.md
   - 核心贡献: URDF视觉动作渲染+机器人-环境解耦，零样本OOD泛化到随机场景

5. **Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing** - Tencent
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3D Unified Model, VLM, DiT, Text-to-3D, Part Generation
   - 文档: papers/2026-08-08_05_Hunyuan3D-Buffalo_Unified_3D_Generation_Understanding_Editing.md
   - 核心贡献: 首个工业级3D统一模型（理解+生成+编辑+部件分解），VLM+DiT双模块架构

---

## 2026-08-09 研究的论文（精选5篇）

1. **GeniWorld: A Generalizable Interactive World Model for Robotic Manipulation via Visual Actions** - arXiv:2608.06332
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Interactive World Model, Visual Action Representation, URDF Rendering, Zero-Shot Generalization, Data Synthesis
   - 文档: papers/2026-08-09_01_GeniWorld_Generalizable_Interactive_World_Model.md
   - 核心贡献: URDF视觉动作条件化解耦机器人运动学与环境动力学，实现世界模型零样本跨场景泛化和数据合成

2. **DyPES-VLA: Learning Shared Dynamics Priors and Embodiment-Specific Control for Cross-Embodiment Manipulation** - arXiv:2608.06374
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Cross-Embodiment VLA, Dynamics Priors, MoE Action Head, Future Prediction, Native Action Space
   - 文档: papers/2026-08-09_02_DyPES_VLA_Cross_Embodiment.md
   - 核心贡献: 共享动力学先验（未来预测监督）+ 具身特定MoE控制，无需动作空间对齐实现跨三大具身体操作

3. **Beyond Flat Policies: Hierarchical Post-Training for Embodied Agents in Robotic Manipulation (HiRoC)** - arXiv:2608.05999
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Hierarchical VLA, Task Decomposition, GRPO, Long-Horizon Manipulation, Subgoal Planning
   - 文档: papers/2026-08-09_03_HiRoC_Hierarchical_Post_Training.md
   - 核心贡献: 层次化后训练框架（规划器+执行器），层次化GRPO提供子目标级RL信号解决长时程任务

4. **ω-0: A Latent Predictive World Action Model for Concurrent Humanoid Loco-Manipulation** - arXiv:2608.06375
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Humanoid Loco-Manipulation, Latent Predictive WAM, Whole-Body Control, ω-HOME Dataset, SONIC Controller
   - 文档: papers/2026-08-09_04_Omega0_Latent_Predictive_WAM_Humanoid.md
   - 核心贡献: 潜在预测替代视频重建的全身WAM，实现并发行走-操作，40h真实世界家庭数据集ω-HOME

5. **iARCS: Iterative Agentic RL for Controllable 3D Scene Generation** - arXiv:2608.06161
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Controllable Scene Generation, Agentic RL, DDPO, LLM Reward Synthesis, Functional Constraints
   - 文档: papers/2026-08-09_05_iARCS_Agentic_RL_3D_Scene_Generation.md
   - 核心贡献: Agent驱动RL框架实现自然语言功能性约束可控的3D场景生成，两阶段策略+奖励反思循环

## 2026-08-10 研究的论文（精选5篇）

1. **WorldClaw: Agentic 3D Open-World Generation at Scale** - arXiv:2608.05248
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Agentic 3D Generation, Open-World, Coarse-to-Fine, Terrain Foundation, Asset Editing
   - 文档: papers/2026-08-10_01_WorldClaw_Agentic_3D_Open_World_Generation.md
   - 核心贡献: 从粗到细的agentic框架生成可探索3D世界，多agent协作维护全局空间一致性

2. **Disentangling 3D Modeling from Spatial Reasoning** - arXiv:2608.04568
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, 3D Modeling, Disentanglement, Spatial Token, VLM
   - 文档: papers/2026-08-10_02_Disentangling_3D_Modeling_Spatial_Reasoning.md
   - 核心贡献: 显式解耦3D建模与空间推理的新范式，通过空间token桥接2D视觉与3D空间

3. **SkillMemo: Expert-guided Skill Memory Framework for Compositional Embodied Manipulation** - arXiv:2608.05390
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Skill Memory, Compositional Manipulation, Expert Demonstration, Skill Primitives
   - 文档: papers/2026-08-10_03_SkillMemo_Expert_Skill_Memory_Embodied_Manipulation.md
   - 核心贡献: 专家引导的技能记忆框架，通过可组合技能原语实现复杂操作任务复用

4. **SG-WAM: Self-Guided World Modeling in Geometry-Aware Policy Space** - arXiv:2608.01397
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Geometry-Aware, Self-Guided, Robot Manipulation
   - 文档: papers/2026-08-10_04_SG_WAM_Self_Guided_World_Modeling_Geometry.md
   - 核心贡献: 在几何感知策略空间中构建自引导世界模型，几何一致性损失确保空间预测物理合理

5. **Talk2Sensors: 3D Visual Grounding via Sensor-Adaptive Physical Cue Matching** - arXiv:2608.04568
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Multi-Sensor Fusion, 3D Visual Grounding, Autonomous Driving, Adaptive Routing
   - 文档: papers/2026-08-10_05_Talk2Sensors_3D_Visual_Grounding_Autonomous_Driving.md
   - 核心贡献: 首个多传感器(camera+LiDAR+radar)3DVG数据集，查询自适应的物理线索匹配框架

## 2026-08-11 研究的论文（精选5篇）

1. **InstanceSplat: Instance-Aware Feed-Forward 3D Gaussian Splatting for Scene Understanding** - arXiv:2608.07144
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Instance-Aware, Feed-Forward, Scene Understanding, Open-Vocabulary
   - 文档: papers/2026-08-11_01_InstanceSplat_Instance_Aware_Feed_Forward_3DGS.md
   - 核心贡献: 首个统一的前馈实例感知3DGS框架，实例中心学习策略实现重建与场景理解互惠增强

2. **In-Context VLA: Endowing VLA Models with Language via In-Context Post-Training and Agentic Tool Use** - arXiv:2608.05738
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, In-Context Learning, Tool Use, Chain-of-Thought Critique, Robot Manipulation
   - 文档: papers/2026-08-11_02_InContext_VLA_Language_Via_InContext_Post_Training.md
   - 核心贡献: 揭示CoT对VLA低层控制的损害，提出"消费语言"范式+Agent工具使用接口

3. **BridgeVLA++: Data-Efficient, Generalizable, Memory-Augmented VLA for 3D Manipulation** - arXiv:2608.03872
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 3D Manipulation, Memory-Augmented, Data-Efficient, Generalizable
   - 文档: papers/2026-08-11_03_BridgeVLA_pp_Data_Efficient_Memory_Augmented.md
   - 核心贡献: 三合一VLA框架（数据效率+泛化+分层记忆），认知科学启发的工作/情景/语义记忆设计

4. **OutLangSplat: 3D Language Gaussian Splatting for UAV Outdoor Scenes** - arXiv:2608.04560
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3D Language GS, UAV, Outdoor Scenes, Open-Vocabulary, Dual-Branch
   - 文档: papers/2026-08-11_04_OutLangSplat_3D_Language_Gaussian_UAV_Outdoor.md
   - 核心贡献: 首个UAV户外3D语言高斯泼溅方法，2D-3D双分支+无训练可靠性聚合，首个UAV开放词汇3D理解数据集

5. **SpaceEra++: A Unified Framework Towards 3D Spatial Reasoning in Video** - arXiv:2607.02188
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLM, Spatial Reasoning, Video Understanding, Progressive Training, 3D Spatial Token
   - 文档: papers/2026-08-11_05_SpaceEra_pp_Unified_3D_Spatial_Reasoning_Video.md
   - 核心贡献: 渐进式多阶段训练（2D→3D→视频→统一），首次系统处理视频中3D空间推理，3D空间token接口设计

## 2026-08-12 研究的论文（精选5篇）

1. **GWM-VLA: Geometry-Aware Latent World Modeling for Vision-Language-Action Learning** - arXiv:2608.07619
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VGGT-Ω, Multi-view Geometry, Latent World Model, VLA, Flow Matching
   - 文档: papers/2026-08-12_01_GWM_VLA_Geometry_Aware_Latent.md
   - 核心创新: 使用VGGT-Ω几何编码器构建多视角几何感知状态，预测腕部视角patch tokens
   - 性能: LIBERO 97.1%, LIBERO-Plus 76.9%

2. **EmbodimentSemantic: A Spatial Scene-Graph Dataset and Benchmark for VLMs on Embodied Manipulation Trajectories** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Scene Graph, Embodied Manipulation, Spatial Relations, Benchmark
   - 文档: papers/2026-08-12_02_EmbodimentSemantic_A_Spatial_Scene_Graph.md
   - 核心创新: 首个专注于具身操作中动态空间关系（支撑/包含/顺序/遮挡/深度）的基准
   - 评估维度: 关系识别、场景图生成、空间接地、动态关系追踪

3. **SLIM-0.5B: Learning Action-Grounded Predictive Latents for Robot Manipulation** - arXiv:2608.09771
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent Interaction, MoT, Self-supervised, Flow Matching, Compact Policy
   - 文档: papers/2026-08-12_03_SLIM_Learning_Action_Grounded_Predictive.md
   - 核心创新: 0.5B参数的紧凑MoT策略，双向掩码预测（逆+前向动力学）学习动作接地表示
   - 性能: 与大规模VLA/WAM基线竞争，更低延迟和GPU内存

4. **World Tokens: Enhancing Embodied Policies with Training-Time World Modeling** - arXiv:2608.09730
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Adapter, Perceiver Resampler, Video World Model, Training-Inference Decoupling
   - 文档: papers/2026-08-12_04_World_Tokens_Enhancing_Embodied_Policies.md
   - 核心创新: World Adapter将VLM特征压缩为256个world tokens，训练时用视频WM监督，推理时完全移除
   - 性能: LIBERO 98.2%, SIMPLER-WidowX 71.5%, SIMPLER-GoogleRobot 82.1% (最佳)

5. **JEPA-WAM: Learning VLA Policies with Joint-Embedding World Modeling** - arXiv:2608.09381
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: V-JEPA, Joint Current-Future Target, Shared Predictor, Latent WAM, π₀.₅
   - 文档: papers/2026-08-12_05_JEPA_WAM_Learning_Vision_Language.md
   - 核心创新: V-JEPA空间中的联合当前-未来转换目标，共享预测器耦合转换预测和动作生成
   - 性能: LIBERO-Plus 79.2% (无预训练最佳), π₀.₅实例化86.3% (总体最佳)


---

## 2026-08-13 研究的论文（精选5篇）

1. **Embodied Multimodal Grounding for Open-Vocabulary Mobile Manipulation via Semantic 3D Gaussian Splatting** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Semantic 3DGS, Embodied Manipulation, Open-Vocabulary Grounding, Reachability-Aware, Diffusion VLA
   - 文档: papers/2026-08-13_01_Embodied_Multimodal_Grounding_Semantic_3DGS.md
   - 核心创新: Semantic-3DGS作为空间记忆+主动多视角+可达性感知+扩散VLA的完整embodied grounding框架
   - 会议: ACM Multimedia 2026 (MM '26)

2. **LEGO: Leveled Language Gaussian Splatting** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Hierarchical Semantic, Open-Vocabulary, SAM, CLIP, Multi-Granularity
   - 文档: papers/2026-08-13_02_LEGO_Leveled_Language_Gaussian_Splatting.md
   - 核心创新: 在3DGS中引入层次化语义表示，捕捉"花盆→花束→花蕾→花瓣"的固有语义层次

3. **4D-WAM: Infusing Spatiotemporal Awareness into World Action Models through Trajectory Fields** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Trajectory Fields, 4D Spatiotemporal, World Action Model, Stage-Level Reasoning
   - 文档: papers/2026-08-13_03_4D_WAM_Trajectory_Fields.md
   - 核心创新: 轨迹场概念将4D时空推理注入WAM，支持阶段级长时序规划
   - 团队: 中山大学、阿德莱德大学（Feras Dayoub）

4. **Multi-View Relational Distillation for Spatial Reasoning with Vision-Language Models** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, Spatial Reasoning, Multi-View Distillation, Ranking Loss, KAIST
   - 文档: papers/2026-08-13_04_Multi_View_Relational_Distillation_Spatial.md
   - 核心创新: 多视角3D关系蒸馏到VLM的2D特征空间，推理时单视角即可进行空间推理
   - 机构: KAIST (Seunghoon Hong组)

5. **Chain of Spatial Thoughts: Modality-Agnostic Spatial Grounding for Vision Language Models** - arXiv:待确认
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Spatial Chain-of-Thought, Modality-Agnostic, Spatial Grounding, Autonomous Driving
   - 文档: papers/2026-08-13_05_Chain_of_Spatial_Thoughts_VLM.md
   - 核心创新: 将CoT引入空间grounding，模态无关的空间描述语言+空间验证器+自适应推理深度
   - 机构: York University / Huawei

## 2026-08-14 研究的论文（精选5篇）

1. **Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction** - arXiv:2608.09146
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Neural SLAM, Multi-Submap, Loop Closure, Online Distillation, Large-Scale, SJTU/CMU
   - 文档: papers/2026-08-14_01_Multi_Submap_Neural_SLAM_Large_Scale.md
   - 核心创新: 渐进式多子图+层次化回环检测+在线蒸馏，解决大规模神经SLAM的灾难性遗忘和轨迹漂移
   - 机构: 上海交通大学 (Hesheng Wang组) / CMU / NTU

2. **G0.5: One Autoregressive Stream for Robot Reasoning and Action** - arXiv:2608.11739
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Autoregressive, Cross-Embodiment, Chain-of-Thought, Action Codec, Galaxea
   - 文档: papers/2026-08-14_02_G05_One_Autoregressive_Stream_Robot.md
   - 核心创新: 统一自回归VLA——推理和动作在同一token流中生成，跨具身动作codec+原生CoT
   - 机构: Galaxea AI (基于Qwen3.5 2B)

3. **SCOUT: Unlocking Enhanced Spatial Reasoning via Structured Chain-of-Thought and Multi-Objective Process Reward** - arXiv:2608.12220
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, Spatial Reasoning, Structured CoT, Process Reward, RL, Depth Perception
   - 文档: papers/2026-08-14_03_SCOUT_Spatial_Reasoning_Structured_CoT.md
   - 核心创新: 结构化CoT显式建模3D深度感知+5种过程奖励+token级信用分配，SCOUT-7B超越GPT-4o
   - 机构: (基于Qwen2.5-VL)

4. **AtlasVLA: Persistent World-Ego State Modeling for Vision-Language-Action Models** - arXiv:2608.06729
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Persistent Memory, 4D World State, Voxel Hashing, Ego-Working Memory, Wrist Camera
   - 文档: papers/2026-08-14_04_AtlasVLA_Persistent_World_Ego_State.md
   - 核心创新: 双记忆架构（4D世界状态+自我工作记忆），仅腕部相机超越多视角SOTA
   - 机构: 中科院自动化所

5. **VLAff: Vision-Language-Affordance Model for Unified Actionable Affordances** - arXiv:2608.05215
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Affordance, Egocentric Video, VLM, MANO, SfM, Zero-Shot Manipulation, IROS 2026
   - 文档: papers/2026-08-14_05_VLAff_Vision_Language_Affordance_Unified.md
   - 核心创新: 统一视觉/抓取/轨迹三种可供性的VLM基础模型+EgoAffordance 204K数据集
   - 机构: 东京大学 (IROS 2026)

## 2026-08-15 研究的论文（精选5篇）

1. **AlayaWorld: Interactive Long-Horizon World Modeling - Full Technical Report (v1.1)** - arXiv:2608.13492
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Streaming 3D Point Cache, Causal VAE, Camera Control, WBench
   - 文档: papers/2026-08-15_01_AlayaWorld_Interactive_Long_Horizon_World_Model_v1_1.md
   - 核心创新: 条件-生成表示匹配原则+流式3D点缓存空间记忆+几何化相机控制（移除AdaLN分支），WBench Consistency 89.5第一
   - 机构: 腾讯 Alaya Lab

2. **Spatial Memory Agent: Experience-Grounded Procedure Memory for Spatial Intelligence** - arXiv:2608.12743
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Memory, Procedure Memory, Transfer Reliability Score, Frozen VLM, Self-Evolution
   - 文档: papers/2026-08-15_02_Spatial_Memory_Agent_Experience_Grounded_Procedure_Memory.md
   - 核心创新: 冻结VLM无参数更新自演化+验证器引导反思蒸馏教训+TRS证据校准检索，跨模型迁移+9.4
   - 机构: 浙江大学/上海交大/上海创新研究院

3. **LocusGS: Spatially Grounded Tokens for Feed-Forward 3D Gaussian Splatting** - arXiv:2608.12825
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Query Anchoring, Anchor-to-Ray Bias, Feed-Forward, Spatial Grounding
   - 文档: papers/2026-08-15_03_LocusGS_Spatially_Grounded_Tokens_Feed_Forward_3DGS.md
   - 核心创新: 显式3D锚点状态(中心+半径)贯穿解码全程+anchor-to-ray几何偏置，一半高斯数超GS-LRM
   - 机构: 国防科技大学

4. **R4DSG: Relative 4D Scene Graph Memory for Object-Centric Question Answering in Long Egocentric Video** - arXiv:2608.11017
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D Scene Graph, Egocentric Video, Object-Centric QA, Anchor-Relative Transition, Wearable AI
   - 文档: papers/2026-08-15_04_R4DSG_Relative_4D_Scene_Graph_Memory.md
   - 核心创新: 相对4D场景图记忆（静态锚点+持久身份+转移事件），7小时视频压缩0.58MB，when类+12.5点
   - 机构: 同济大学/三星中国研究院/上海交大 (ACM MM 2026)

5. **DreamX-Phi 1.0: Action-Conditioned Video World Model for Robotic Manipulation** - arXiv:2608.13489
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Action-Conditioned World Model, PRoPE SE(3), Bimanual Manipulation, SAM3, V-JEPA, WorldArena
   - 文档: papers/2026-08-15_05_DreamX_Phi_Action_Conditioned_World_Model.md
   - 核心创新: PRoPE群作用注意力内嵌双臂SE(3)轨迹+SAM3 mask加权+V-JEPA Gram对齐，WorldArena 2.0 Track 1第一
   - 机构: 蚂蚁集团 DreamX Team

## 2026-08-16 研究的论文（精选5篇）

1. **Hugin: Enhancing Vision-Language Planning for Autonomous Logistics Sorting** - arXiv:2608.11692
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JMSU, Distributed Multi-Camera, VLM Planning, Global Context Ranking, Industrial Deployment
   - 文档: papers/2026-08-16_01_HUGIN_Vision_Language_Planning_Logistics_Sorting.md
   - 核心创新: 联合多场景理解(JMSU)形式化+内源数据增强EDA(原子事实约束重组)+全局上下文排序GCR(因果注意力锚点)，Qwen3-VL-8B 63.6%→78.8%，15,000+包裹真机部署
   - 机构: 未详(工业界，Norse神话命名)

2. **CausalSplat: Towards Comprehensive Hierarchical Reasoning in 3D Gaussian Splatting** - arXiv:2608.11150
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Reasoning Segmentation, 3D Scene Graph, Affordance, Counterfactual, Hierarchical Taxonomy
   - 文档: papers/2026-08-16_02_CausalSplat_Hierarchical_Reasoning_3DGS.md
   - 核心创新: 推理3D高斯分割任务定义+四级推理层级(空间/常识/可供性/反事实)+场景图感知-推理解耦架构，Causal-LERF 47.0 vs LUDVIG 23.6
   - 机构: 北京大学深圳研究生院/华北电力大学/湖南大学

3. **H2R-Bench: Benchmarking Human-to-Robot Manipulation Video Generation in World Models** - arXiv:2608.13049
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Cross-Embodiment Transfer, Video World Model, Functional Contact, Embodiment Correctness, Egocentric Video
   - 文档: papers/2026-08-16_03_H2R_Bench_Human_Robot_World_Model_Benchmark.md
   - 核心创新: 源相对人→机迁移评估+五维协议(H2RCore: 接触+本体占60%权重)+视觉质量与迁移脱钩实证(ρ=0.14)，11模型×6任务族×2本体
   - 机构: 上海交大/浙江大学/OPPO等

4. **HumanoidVLN: A Physics-Grounded Simulator and Benchmark for Vision-Language Navigation Across Diverse Humanoid Embodiments** - arXiv:2608.12860
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Humanoid VLN, Isaac Sim, RL Locomotion, 3DGS Real2Sim, Fall Rate, Multi-Agent Annotation
   - 文档: papers/2026-08-16_04_HumanoidVLN_Physics_Grounded_VLN_Simulator.md
   - 核心创新: 人形专属物理VLN基准(RL步行+PD/MPC分层控制×4本体)+摔倒率指标(2.7%-71%)+3DGS Real2Sim管线(Sim-Real r=0.935)+MAA标注，JanusVLN SR 43.55%第一
   - 机构: VinMotion(越南)/USC

5. **D3D-GEN: Robot-Aware Domain-Grounded Interactive 3D World Generation for Social Robotics** - arXiv:2608.11876
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Generation, Domain Grounding, RAG, Robot Infrastructure, Provenance, Isaac Sim/Gazebo
   - 文档: papers/2026-08-16_05_D3D_GEN_Robot_Aware_Interactive_3D_World_Generation.md
   - 核心创新: 领域知识获取任务化(接地研究→带溯源约束库，含机器人充电/走廊/停靠约束)+RAG世界生成(户型+资产填充)+场景图与环境同源生成，450世界三域全领先
   - 机构: 新加坡管理大学/柏林工大/马普所/布伦瑞克工大

## 2026-08-17 研究的论文（精选5篇）

1. **GST-Bench: Can VLMs Develop Global Spatial Awareness from Video?** - arXiv:2608.05747
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Global Spatial Awareness, Video VQA Benchmark, Self/Object Localization, Top-Down Map, GST-Train
   - 文档: papers/2026-08-17_01_GST_Bench_Global_Spatial_Awareness_Video.md
   - 核心创新: 首个强制跨帧全局推理的视频基准(目标不可见+离轨迹查询视角构造性防捷径)+俯视图三级抽象探测+Local/Global变体解耦诊断，22模型评测：Gemini-3-Pro 42.68 vs 人类79.08，GST-Train微调Qwen3-VL-8B达53.52(+27.63)
   - 机构: ByteDance Seed/浙江大学/新加坡国立大学

2. **SpatialAfford: Teaching Compact VLMs Where to Look and Where to Ground for Affordance** - arXiv:2608.00502
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Affordance Grounding, Attention-Output Mismatch, Spatial Attention Alignment, GRPO, Compact VLM
   - 文档: papers/2026-08-17_02_SpatialAfford_Compact_VLM_Affordance_Grounding.md
   - 核心创新: 诊断紧凑VLM"答对但看错"(注意力-输出失配,NSS≈0)+SAA(bbox几何→注意力监督分布,KL对齐"看哪里")+Spatial-Aware GRPO三层奖励("接地到哪")，4B超8B：ReasonAff gIoU 74.92(超Affordance-R1 +7.51)，AGD20K零样本P@50/NSS第一
   - 机构: 浙江大学/Vivo

3. **ERF-GS: Reconstructing Fast Motion from Disjoint Event-RGB Viewpoints** - arXiv:2608.08531
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Event Camera, 3D Gaussian Splatting, Fast Motion, Disjoint Viewpoints, Densification
   - 文档: papers/2026-08-17_03_ERF_GS_Event_RGB_Fast_Motion_3DGS.md
   - 核心创新: 分离视角事件-RGB融合(打破同视角惯例)+EARL(阈值噪声模型NLL+轨迹/颜色正则)+EDS(事件反投影→交叉验证→三重过滤致密化)，-ts/-mb/-dv三级退化协议下Neu3D/Nvidia-dv较4DGS提升0.9-1.4dB DPSNR，运动越快增益越大(Skating +2.77)
   - 机构: 香港大学/浙江大学CAD&CG国家重点实验室

4. **DynActiveGS: Active Gaussian Splatting for Dynamic Scene Reconstruction** - arXiv:2608.01178 (ACM MM 2026)
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Active Reconstruction, Uncertainty Decomposition, Dynamic Scenes, Voronoi Planning, DINOv3
   - 文档: papers/2026-08-17_04_DynActiveGS_Active_GS_Dynamic_Reconstruction.md
   - 核心创新: 首个动态场景主动3DGS重建框架+不确定性二分解(U_s结构"欠观测"vs U_m运动"不可靠"，归因分流)+DINOv3不确定性头β_t²加权双层抑制+运动风险注入Voronoi聚类距离，等预算1000步：Social-MP3D Acc 2.86cm/C.R.94.08%/PSNR 23.04全面领先
   - 机构: 清华大学深圳国际研究生院/华为/哈工大深圳/鹏城实验室

5. **UAV3DCrop: Benchmarking 3D Reconstruction in Repeated Multi-Angle UAV Crop Surveys** - arXiv:2608.06404
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV Benchmark, Precision Agriculture, Metric Scale, Crop Phenotyping, Feed-forward Geometry
   - 文档: papers/2026-08-17_05_UAV3DCrop_Multi_Angle_UAV_Crop_Reconstruction.md
   - 核心创新: 首个农田3D重建基准(88,830图/91场景/4作物/3季/RTK厘米级/CC BY 4.0)+三层目标评测(外观/几何/冠层高度排序互相错位：Splatfacto-big渲染第一但深度第四)+对齐/不对齐双条件揭露米制失败(仅MapAnything尺度AbsRel 0.027存活,其余0.89-0.97)+修正导出杠杆(Splatfacto深度7.5→1.4m)
   - 机构: 明尼苏达大学双城分校/威斯康星麦迪逊/匹兹堡大学/北京大学等

## 2026-08-18 研究的论文（精选5篇）

1. **Embodied Multimodal Grounding for Open-Vocabulary Mobile Manipulation via Semantic 3D Gaussian Splatting** - arXiv:2608.10756 (ACM MM 2026)
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Semantic-3DGS, Shared Interface, Open-Vocabulary Grounding, Mobile Manipulation, Late-Block Injection
   - 文档: papers/2026-08-18_01_Embodied_Multimodal_Grounding_Semantic_3DGS.md
   - 核心创新: 任务驱动局部Semantic-3DGS作为感知-动作共享接口(一材五用:主动视角/语言定位/障碍渲染/位姿提取/动作条件化)+晚块语义注入(最后5个扩散专家块+零初始化适配器保先验)+可达性感知站位, 50-trial真机: 长程60% vs PointVLA 40%/DexVLA 28%, 重杂乱74%, 照片欺骗误抓归零
   - 机构: ACM MM 2026

2. **Chain of Spatial Thoughts (Space Tokens): Modality-Agnostic Spatial Grounding for VLMs** - arXiv:2608.10278
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Tokens, Latent Distillation, VGGT-Omega, 3D Bounding Box, Chain-of-Thought
   - 文档: papers/2026-08-18_02_Chain_of_Spatial_Thoughts_Space_Tokens.md
   - 核心创新: 保留词表token+蒸馏内化显式3D几何(场景级VGGT-Omega潜在对齐+解码重建双监督, 物体级12D bbox匈牙利匹配), 推理零额外模块; token可解码回深度/点图验证几何编码真实性; VSI-Bench: Qwen3-VL-8B +4.3%, 物体大小79.2%/房间大小75.7% SOTA
   - 机构: VinAI相关研究组

3. **Spatial Memory Agent (SMA): Experience-Grounded Procedure Memory for Spatial Intelligence** - arXiv:2608.12743
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Procedural Memory, Training-free Self-evolution, Transfer Reliability Score, Verifier-guided Reflection, Frozen VLM
   - 文档: papers/2026-08-18_03_Spatial_Memory_Agent_SMA.md
   - 核心创新: 空间智能免参数更新自进化第三路线(verifier引导反思→可迁移经验卡+TRS访问证据贝叶斯校准, 创建对错与迁移价值解耦)+两阶段检索(语义过滤+相似度-TRS联合排序), 5基准×4冻结VLM共20评估宏平均全胜
   - 机构: 浙江大学/上海交大/上海创新研究院

4. **JEPA-WAM: Learning VLA Policies with Joint-Embedding World Modeling** - arXiv:2608.09381
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent World Action Model, V-JEPA, Joint Current-Future Target, Shared Predictor, OOD Generalization
   - 文档: papers/2026-08-18_04_JEPA_WAM_Joint_Embedding_World_Action_Model.md
   - 核心创新: V-JEPA空间联合当前-未来转移目标(表示变化而非绝对未来, patch级稠密对应)+共享预测器(Qwen2.5-0.5B)让转移监督直接塑造动作骨干, 部署时移除预测分支零开销; LIBERO-Plus 79.2%(无预训练最佳), π0.5实例化86.3%总体最佳(84.5→86.3)
   - 机构: XYZ Embodied AI等

5. **HumanoidVLN: A Physics-Grounded Simulator and Benchmark for VLN Across Diverse Humanoid Embodiments** - arXiv:2608.12860
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Humanoid VLN, Physics-Grounded Benchmark, 3DGS Real2Sim, Multi-Agent Annotation, Cross-Embodiment
   - 文档: papers/2026-08-18_05_HumanoidVLN_Physics_Grounded_Benchmark.md
   - 核心创新: 首个人形多样性物理接地VLN基准(4本体10-12DoF/1.17-1.80m, per-embodiment RL步态+PD/MPC分层控制)+可通行性筛选87场景(≥100m², 3DGS+TSDF碰撞网格Real2Sim)+双生成器-Reviewer MAA防幻觉标注(路由图五元组), 933 episodes; JanusVLN最佳SR 43.55%, sim-real相关r=0.935
   - 机构: VinMotion/USC

## 2026-08-19 研究的论文（精选5篇）

1. **GaussMemory: Task-Driven 3D Gaussian Scene Memory for Long-Horizon Robotic Manipulation** - arXiv:2608.14986v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Spatial Memory, VLA, Long-Horizon Manipulation, Unified Memory Attention
   - 文档: papers/2026-08-19_01_GaussMemory_Task_Driven_3DGS_Scene_Memory.md

2. **Gaussian-JEPA: Joint-Embedding Predictive Learning for 3D Gaussian Splats** - arXiv:2608.15651v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA, Self-Supervised Pretraining, 3D Gaussian Splatting, Representation Learning, Partial Observation
   - 文档: papers/2026-08-19_02_Gaussian_JEPA_Joint_Embedding_Predictive_3DGS.md

3. **τ0-VLA: a Hierarchical Robot Foundation Model with World-Model-Guided Test-Time Computation** - arXiv:2608.16885v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Hierarchical VLA, Test-Time Computation, World Model, Beam Search, Cross-Embodiment
   - 文档: papers/2026-08-19_03_Tau0_VLA_World_Model_Guided_Test_Time_Compute.md

4. **ChainSpace: A Chained-Reasoning Paradigm for Spatial Intelligence** - arXiv:2608.15788v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, Chained Benchmark, Persistent Spatial State, Data Efficiency, MLLM
   - 文档: papers/2026-08-19_04_ChainSpace_Chained_Reasoning_Spatial_Intelligence.md

5. **LaGSplat: Inferring Physics-Governed Interactive Simulation from Monocular Video Using Latent Lagrangian Gaussian Splatting** - arXiv:2608.16324v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Lagrangian Dynamics, 3D Gaussian Splatting, Interactive Simulation, System Identification, Force Injection
   - 文档: papers/2026-08-19_05_LaGSplat_Physics_Governed_Interactive_Simulation.md

## 2026-08-20 研究的论文（精选5篇）

1. **GroupForward: Building Referable 3D Scenes via Instance-Grouped Feed-Forward Gaussian Splatting** - arXiv:2608.17535v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Feed-Forward 3DGS, Instance Grouping, Open-Vocabulary Semantics, 3D Referring Segmentation, Scene Graph, VLM Reasoning
   - 文档: papers/2026-08-20_01_GroupForward_Instance_Grouped_Feed_Forward_3DGS.md
   - 核心创新: 前馈语义3DGS范式转变——低维实例嵌入替代per-Gaussian高维语义特征, 实例级语义聚合与传播(免闭合集标签), 实例场景图+VLM选择的指代推理框架RSRF(推理而非生成mask)

2. **Hydra-0: Action Flow for Generalist World Modeling and Control** - arXiv:2608.18077v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Action Flow, Generalist World Model, Cross-Embodiment, Video Generation, Open-Loop Policy Evaluation, World Action Model
   - 文档: papers/2026-08-20_02_Hydra_0_Action_Flow_Generalist_World_Model.md
   - 核心创新: 机器人动作表示为图像平面稀疏点轨迹(可逆接口: 正向运动学接地视频预测/逆向从期望物体流推断机器人运动), 机器人运动误差↓90.4%, RoboLab开环策略评估回放-真实相关r=0.96, 无需专家机器人演示的动作解码

3. **AlloEgo-VLM: Disambiguating Allocentric and Egocentric Reference Frames in Vision-Language Models** - arXiv:2608.15605v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Reference Frame Disambiguation, Egocentric/Allocentric, Spatial Semantics, VLM SFT, Embodied Object Search
   - 文档: papers/2026-08-20_03_AlloEgo_VLM_Allocentric_Egocentric_Reference_Frames.md
   - 核心创新: 形式化VLM参考系歧义问题(VSI-Bench 22%错误源于ego-allo转换), AlloEgo-View双视角结构化标注数据集(GPT-4o起草+Grounding DINO/PosDir校准+人工精修), 多阶段SFT即插即用, Isaac Sim物体搜索验证

4. **Embodied-Navigator (TAMP-Nav): Point, Think, Memorize, and Align for Efficient Navigation** - arXiv:2608.17512v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLN, Pixel-to-3D Action, Selective Reasoning, Anchor-Trajectory Memory, GRPO, R2R-CE
   - 文档: papers/2026-08-20_04_Embodied_Navigator_TAMP_Nav_Point_Think_Memorize_Align.md
   - 核心创新: 像素指点动作空间(VLM输出2D像素→深度反投影→SLAM), 选择性CoT+锚点-轨迹记忆(STI RoPE时空token), 两级GRPO(过程+结果双奖励)学会元认知推理调度; R2R-CE 66.2% SR, 仅90k轨迹

5. **MotionGS-SLAM: Event-Modulated Gaussian Splatting for Motion-Blur Robust SLAM** - arXiv:2608.15024v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Event Camera, Motion Blur, 3DGS SLAM, Physics-Based Rendering, Forward Blur Modeling
   - 文档: papers/2026-08-20_05_MotionGS_SLAM_Event_Modulated_Motion_Blur_Robust.md
   - 核心创新: 范式反转——去模糊逆问题→渲染管线内正向模糊生成; 事件调制双重高斯核(空间椭圆笔触拉伸+时间自适应曝光积分采样), 4D哈希网格实时事件-高斯关联, 几何-模糊协方差解耦; 剧烈运动下追踪与重建SOTA

## 2026-08-21 研究的论文（精选5篇）

1. **GS-VLA: Plug-and-Play Viewpoint Canonicalization for Frozen VLA Policies via Gaussian Splatting** - arXiv:2608.19066v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA Robustness, Viewpoint Canonicalization, 3DGS, Locality Assumption, Disocclusion Inpainting, Frozen Policy
   - 文档: papers/2026-08-21_01_GS_VLA_Viewpoint_Canonicalization_Frozen_VLA_Gaussian_Splatting.md
   - 核心创新: 视角鲁棒性从策略参数空间移到观测空间; Locality假设把NVS降维为O(ρ)线性disocclusion补全; 4M参数U-Net预测14维逐像素Gaussian属性+FiLM位姿对嵌入+可微α-splatting; 单检查点跨策略/任务/扰动尺度(5-200cm)泛化, LIBERO最差92.4%→9.3%崩塌大幅恢复, 比AnyCamVLA参数少42×

2. **CL4D: Contrastive Language–4D Pretraining for Vision-Language Reasoning in Dynamic Scenes** - arXiv:2608.18734v1 (ECCV 2026)
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D Point Cloud, Contrastive Pretraining, 4D VLM, Zero-shot Retrieval, Dynamic Scene Understanding
   - 文档: papers/2026-08-21_02_CL4D_Contrastive_Language_4D_Pretraining_Dynamic_Scenes.md
   - 核心创新: 首个语言对齐的动态4D点云对比预训练编码器(补全CLIP谱系2D→视频→3D→4D最后一级); 首个纯4D点云输入VLM(4DVLM); DynAction4D数据集(SMPL+Unity管线, HumanOnly/ObjInteractions/Cluttered三分段+Gemini生成4D-VQA); text-motion检索Recall@1 +16.75%, 纯点云输入击败喂RGB视频的Gemini/GPT-5

3. **World Tokens: Enhancing Embodied Policies with Training-Time World Modeling** - arXiv:2608.09730v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, World Model Distillation, Perceiver Resampler, Exclusive Routing, Flow Matching, Training-Time Supervision
   - 文档: papers/2026-08-21_03_World_Tokens_Training_Time_World_Modeling_Embodied_Policies.md
   - 核心创新: 世界建模只在训练时进行、部署时视频分支整体移除(VLA级延迟); World Adapter(256个Perceiver查询)输出世界token作为动作专家唯一视觉-语言上下文(独占路由防旁路); Canny边缘结构锚弱化外观依赖逼token携带语义; 双梯度在token汇合, 未来视频去噪直接塑造控制表征; 2B骨干LIBERO 98.2%/SIMPLER双榜最佳/真机R1 Pro 59.4%→76.0%

4. **CausalSplat: Towards Comprehensive Hierarchical Reasoning in 3D Gaussian Splatting** - arXiv:2608.11150v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Reasoning Segmentation, 3DGS, Scene Graph, Counterfactual Reasoning, Affordance, Benchmark
   - 文档: papers/2026-08-21_04_CausalSplat_Hierarchical_Reasoning_3DGS.md
   - 核心创新: 定义Reasoning 3D Gaussian Segmentation新任务; 四层推理分类学(空间/常识/可供性/预测反事实); Causal-LERF+Causal-ScanNet基准(231指令/14场景, 4标注员一致质控); 语义场景图(尺度自适应拓扑边)+VLM三段推理解耦显式结构感知与隐式逻辑推断; 首次把反事实物理推理纳入3D分割评测

5. **RoboInter1.5: A Holistic Intermediate Representation Suite for Embodied World Modeling and Robotic Manipulation** - arXiv:2607.18709v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Intermediate Representation, Embodied Dataset, VLA, World Model, Embodied VQA, Data Infrastructure
   - 文档: papers/2026-08-21_05_RoboInter1_5_Holistic_Intermediate_Representation_Suite.md
   - 核心创新: 230k回合/571场景/10+类逐帧稠密中间表示(子任务/技能/接地/可供性/抓取位姿/接触点/轨迹)与动作严格时间同步的开源数据集; 中间表示=正则化动作空间+约束世界rollout的双向接口; RoboInter-VLM(29类时空VQA)/VLA(隐式/显式/模块化三范式)/World(结构条件可控世界模型+首个IR条件长时域基准RoboInter-CV)三位一体; 世界模型预测反哺策略动作精度

## 2026-08-22 研究的论文（精选5篇）

1. **Stream4D: 4D-Consistency for Streaming Autoregressive Diffusion Video Models** - arXiv:2608.19556
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Video World Model, 4D Gaussian Splatting, Reward Design, DiffusionNFT, Autoregressive, RLHF
   - 文档: papers/2026-08-22_01_Stream4D_4D_Consistency_Streaming_AR_Video_Models.md
   - 核心创新: 揭示静态3DGS奖励的结构性reward hacking(冻结场景捷径, AR设定下被指数放大); 用前馈4DGS(MoVieS)重建作为critic使真实运动获得高一致性奖励; 门控运动奖励(高斯强度门×时间平滑×空间刚性); 三个AR backbone 4D-PSNR最高+6.76dB

2. **DECOWAM: Decoupled Whole-Body World-Action Model for Legged Mobile Manipulation** - arXiv:2608.20114
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Legged Robot, Mobile Manipulation, World-Action Model, Decoupled Interfaces, FastWAM, Dataset
   - 文档: papers/2026-08-22_02_DECOWAM_Decoupled_Whole_Body_World_Action_Model.md
   - 核心创新: 腿式移动操作的结构性困难形式化(动态视角/多速率动作耦合/层级意图); 四套解耦接口(残差适配+特权未来瓶颈蒸馏+GRL底盘/手臂因子分解+底盘速度自运动条件); 25.95M参数适配6.7B骨干, 动作MSE -21.7%; ARMDOG数据集(217回合/56k帧同步视频-全身状态-语言)

3. **HiTac-WAM: A Hierarchical Tactile World Action Model for Contact-Rich Robot Manipulation** - arXiv:2608.19574
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Tactile Sensing, World Action Model, Contact Physics, Slip Prediction, Candidate Ranking, Anomaly Detection
   - 文档: papers/2026-08-22_03_HiTac_WAM_Hierarchical_Tactile_World_Action_Model.md
   - 核心创新: 触觉预测按物理因果组织成有向层级(接触状态→3D形变场→滑移风险, stop-gradient条件化+接触门控); 定向注意力掩码(评判模态不污染冻结主干); 预测引导候选排序31.1%→61.1%+执行时预测验证闭环72.2%; slip AUPRC +60.4%

4. **QWM: Q-Learning With World Models** - arXiv:2608.17163
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Model-Based RL, Test-Time Search, Q-Learning, Tree Search, Sample Efficiency, VLA Fine-tuning
   - 文档: papers/2026-08-22_04_QWM_Q_Learning_With_World_Models.md
   - 核心创新: 世界模型纯测试时使用(想象用于评估而非训练, 零复合偏差); Q函数+预测奖励双估计器聚合的短视野树搜索; 在线rollout也用搜索改善数据质量; Robomimic/LIBERO样本效率与性能双超(EXPO/RLPD载体)

5. **4DAnyone: Create Anyone in 4D from a Casual Monocular Video** - arXiv:2608.20335
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D Human Reconstruction, Multi-view Video Generation, 4D Gaussian Splatting, Monocular, Context Packing
   - 文档: papers/2026-08-22_05_4DAnyone_Create_Anyone_in_4D_from_Monocular_Video.md
   - 核心创新: 多视角生成重建尺度失败的架构级归因(有界注意力上下文: 参考侧O(N)+目标侧组间隔离); RCP参考上下文O(1)压缩+TCR噪声感知分组轮换; 深度缓冲3D骨架条件(z-buffer解前后歧义, accuracy-over-density); 单目视频→4DGS人体完整管线

## 2026-08-23 研究的论文（精选5篇）

1. **Semantic Radiance Fields as Simulators for Spatial Reasoning in Real-World Scenes** - arXiv:2608.13095v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: semantic radiance field, simulator, SAM 3, embodied agents, IJCAI 2026 STRL
   - 文档: papers/2026-08-23_01_Semantic_Radiance_Fields_as_Simulators_for_Spatial_Reasoning_in_Real_World_Scenes.md
   - NotebookLM: [notebook_id]

2. **Reinforced Planning with Latent World Models (RP1)** - arXiv:2608.18669v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: learned planner, quasimetric critic, latent world model, offline RL, test-time search
   - 文档: papers/2026-08-23_02_Reinforced_Planning_with_Latent_World_Models.md
   - NotebookLM: [notebook_id]

3. **Spatial Memory Agent: Experience-Grounded Procedure Memory for Spatial Intelligence** - arXiv:2608.12743v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: spatial memory, training-free self-evolution, Transfer Reliability Score, VLM agent
   - 文档: papers/2026-08-23_03_Spatial_Memory_Agent_Experience_Grounded_Procedure_Memory_for_Spatial_Intelligence.md
   - NotebookLM: [notebook_id]

4. **ChainSpace: A Chained-Reasoning Paradigm for Spatial Intelligence** - arXiv:2608.15788v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: chained reasoning, persistent spatial state, benchmark, simulator supervision, 理想汽车
   - 文档: papers/2026-08-23_04_ChainSpace_A_Chained_Reasoning_Paradigm_for_Spatial_Intelligence.md
   - NotebookLM: [notebook_id]

5. **Beyond Similarity Matching: Structured Reasoning for Open-Vocabulary Referring Segmentation in 3DGS (QAGaussian)** - arXiv:2608.16103v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS, referring segmentation, query-conditioned slots, relation-aware graph, adaptive routing
   - 文档: papers/2026-08-23_05_Beyond_Similarity_Matching_Structured_Reasoning_for_Open_Vocabulary_Referring_Segmentation_in_3DGS.md
   - NotebookLM: [notebook_id]

## 2026-08-24 研究的论文（精选5篇）

1. **CoMVS-GS: Collaborative Multi-View Stereo and 3D Gaussian Splatting for Surface Reconstruction** - arXiv:2608.18413
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, MVS, PatchMatch Mutual Supervision, Delaunay Graph-Cut, Surface Reconstruction
   - 文档: papers/2026-08-24_01_CoMVS_GS_Collaborative_MVS_3DGS_Surface_Reconstruction.md

2. **Geometry-Aware Online Mapping for 3D Gaussian Splatting SLAM** - arXiv:2608.14902 (IROS 2026)
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS-SLAM, Densification, Online Budget, Pixel Footprint, Error-guided
   - 文档: papers/2026-08-24_02_Geometry_Aware_Online_Mapping_3DGS_SLAM.md

3. **BridgeVLA++: A Data-Efficient, Generalizable, and Memory-Augmented VLA Framework for 3D Manipulation** - arXiv:2608.05042
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Spatial Memory, Temporal Memory, 3D Manipulation, Heatmap Action
   - 文档: papers/2026-08-24_03_BridgeVLA_Plus_Memory_Augmented_3D_VLA.md

4. **GrabVG: Graph-Attentive Binding for Visual Grounding in UAV Imagery** - arXiv:2608.18996
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV, Visual Grounding, Graph Attention, Topological Disambiguation, Low-altitude
   - 文档: papers/2026-08-24_04_GrabVG_Graph_Attentive_Binding_UAV_Grounding.md

5. **World-Model-Grounded LLM Planning for AUV and ASV Navigation Near Offshore Wind Farms** - arXiv:2608.19661 (IROS 2026 Workshop)
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Model, LLM Planning, AUV/ASV, Trust-region MPC, Marine Robotics
   - 文档: papers/2026-08-24_05_World_Model_Grounded_LLM_Planning_AUV_ASV_Wind_Farms.md

## 2026-08-25 研究的论文（精选5篇）

1. **TopoSurfel: Closing the Loop between Gaussian Surfels and Meshes for Surface Reconstruction** - arXiv:2608.20687v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Surface Reconstruction, Differentiable Mesh, DPSR, Mesh-Guided Optimization
   - 文档: papers/2026-08-25_01_TopoSurfel_Closing_Loop_Gaussian_Surfels_Meshes.md

2. **GS-Voxel: Fitting-Free Structured Latents for Large-Scale 3DGS Generation** - arXiv:2608.17988v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS Generation, Structured Latents, Flow Models, Satellite-Conditioned, Aerial Scenes
   - 文档: papers/2026-08-25_02_GS_Voxel_Fitting_Free_Structured_Latents_Large_Scale_3DGS.md

3. **SpotlessGS: Relightable 3D Gaussian Splatting under Dynamic Illumination for Robotic Perception** - arXiv:2608.14713v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Relightable 3DGS, BRDF, Active Illumination, Robotic Perception, IROS 2026
   - 文档: papers/2026-08-25_03_SpotlessGS_Relightable_3DGS_Dynamic_Illumination_Robotic_Perception.md

4. **OVIP-SG: Open-Vocabulary Instance-Preserving Scene Graphs for Mapping and Retrieval of Small, Fine-Grained Objects** - arXiv:2608.17633v4
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Open-Vocabulary, Scene Graphs, Instance Preservation, Object Retrieval, Embodied Navigation
   - 文档: papers/2026-08-25_04_OVIP_SG_Open_Vocabulary_Instance_Preserving_Scene_Graphs.md

5. **Can Vision-Language Models Assess Proxemic Risk from Egocentric Robot Images?** - arXiv:2608.12515v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLM Evaluation, Proxemic Risk, Spatial Grounding, Socially-Aware Navigation, ECCV 2026 Workshop
   - 文档: papers/2026-08-25_05_Can_VLMs_Assess_Proxemic_Risk_Egocentric_Robot_Images.md

## 2026-08-26 研究的论文（精选5篇）

1. **AquaFlow: A Monocular Gaussian Splatting SLAM for Underwater Streaming Reconstruction** - arXiv:2608.22906v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Underwater 3DGS, Streaming SLAM, MASt3R Domain Adaptation, Physical Medium Model, Hybrid Neural-Gaussian Representation
   - 文档: papers/2026-08-26_01_AquaFlow.md

2. **In-Situ Reconstruction of the International Space Station Using 3D Gaussian Splatting and Astrobee** - arXiv:2608.21685v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: ISS Reconstruction, 3DGS, Astrobee Free-flyer, GLOMAP Global SfM, Appearance Embedding, Space Robotics
   - 文档: papers/2026-08-26_02_ISS_3DGS_Astrobee.md

3. **M³ISR: A Multi-Modal Multi-View Benchmark for 3D/4D Gaussian Splatting and Feedforward Compression** - arXiv:2608.22465v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS/4DGS Benchmark, Free-Viewpoint Video, Gaussian Compression, Streaming, Feedforward Compression, Rate-Distortion
   - 文档: papers/2026-08-26_03_M3ISR_Benchmark.md

4. **DreamMimic: Learning Visuomotor Whole-Body Loco-Manipulation via World Model** - arXiv:2608.22278v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Humanoid Loco-Manipulation, World Model, RSSM, Policy Distillation, Privileged Prediction Heads, PCG
   - 文档: papers/2026-08-26_04_DreamMimic.md

5. **Act with Intent: Distilling Behavior Intent for Vision-Language-Action Models** - arXiv:2608.23478v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Intention Distillation, Behavior-Level Supervision, Action Decoder, Teacher VLM, GR00T/π0.5
   - 文档: papers/2026-08-26_05_Act_with_Intent_Indi.md

## 2026-08-27 研究的论文（精选5篇）

1. **FixAnything: 3D-Consistent Rendering Refinement via Video Generative Priors** - arXiv:2608.23549v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS渲染修复, 视频扩散先验, Flow-DPO, SfM位姿奖励, 表示无关
   - 文档: papers/2026-08-27_01_FixAnything_3D_Consistent_Rendering_Refinement.md
   - 亮点: 单一通用视频模型统一修复3DGS/NeRF/Mesh/点云伪影；20条视频+LoRA<1%参数；几何一致性DPO零推理开销

2. **EmbodiedVAE: Disentangled Video VAE for Efficient and Controllable Embodied Manipulation** - arXiv:2608.02990v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频VAE, 臂/背景解耦, 不对称压缩, OT运动一致性, 操作世界模型
   - 文档: papers/2026-08-27_02_EmbodiedVAE_Disentangled_Video_VAE_Manipulation.md
   - 亮点: 具身定制tokenizer；机械臂4×(16×16)/背景8×(8×8)不对称压缩；重建PSNR平均+2dB且动作控制更精确

3. **AeroGround: A Comprehensive Benchmark for Aerial-Ground Collaborative Reasoning** - arXiv:2608.14721v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空地协同推理, VLM基准, 跨视角对应, 低空经济, 仿真数据引擎
   - 文档: papers/2026-08-27_03_AeroGround_Aerial_Ground_Collaborative_Reasoning.md
   - 亮点: 首个空地协同VLM基准（29K观测/2250QA/11任务）；最强54.4% vs 人类93.3%；四大短板=对应/配准/坐标变换/遮挡

4. **Explore, Map, Remember, Decide: Are Embodied VLMs Ready for Safety-Critical Scenarios?** - arXiv:2608.08077v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 安全关键评估, 空间记忆, 事后合理化, 心理学指标, 证据接地
   - 文档: papers/2026-08-27_04_EMRD_Embodied_VLMs_Safety_Critical.md
   - 亮点: VLM撤离决策靠文本先验而非探索证据；低光破坏全链而纹理无害；记忆不符合人类认知规律且不可预测

5. **Surgical WAM: A World-Action Model for Data-Efficient Surgical Robot Learning** - arXiv:2608.11204v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 世界-动作模型, 手术机器人, 无动作视频预训练, Cosmos Policy, 数据效率
   - 文档: papers/2026-08-27_05_Surgical_WAM_World_Action_Model_Surgical_Robot.md
   - 亮点: 首个手术WAM；固定动作预算下视频预训练使闭环成功率63.5%→77.8%；接触密集/双手任务收益最大

## 2026-08-28 研究的论文（精选5篇）

1. **4DGS-WAM: Bridging Past and Future with an Object-Centric World Action Model based on 4D Gaussian Splatting** - arXiv:2608.25956v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4DGS, World Action Model, Object-Centric, 静态复用, 时间条件化策略
   - 文档: papers/2026-08-28_01_4DGS_WAM_Object_Centric_World_Action_Model_4DGS.md

2. **GaussianDream++: Efficient 3D Gaussian World Modeling for Robotic Manipulation** - arXiv:2608.25659v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 高斯世界监督, 世界token, 非对称训练部署, 真机操作
   - 文档: papers/2026-08-28_02_GaussianDreampp_Efficient_3D_Gaussian_World_Modeling_Manipulation.md

3. **TrAct: Bridging Robot Control and Visual Prediction with Visual Tracks** - arXiv:2608.24101v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视觉轨迹接口, 轨迹条件世界模型, 测试时搜索, 跨具身, LIBERO-INTEGRAL
   - 文档: papers/2026-08-28_03_TrAct_Robot_Control_Visual_Prediction_Visual_Tracks.md

4. **V-Link: Recovering Lost Visual Representations in Action DiT for Vision-Language-Action Models** - arXiv:2608.25308v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VL→A传输瓶颈, 表示可达性, Spatial/Semantic Query, 非对称注入, GR00T N1.6
   - 文档: papers/2026-08-28_04_V_Link_Recovering_Lost_Visual_Representations_Action_DiT.md

5. **DesignAgent3D: Interactive 3D Scene Editing via Designer-like Multimodal Reasoning** - arXiv:2608.21438v1
   - 相关性: ⭐⭐⭐
   - 关键词: 3D场景编辑, Plan-Perceive-Act, Design Protocol, 几何锚定分割, human-in-the-loop
   - 文档: papers/2026-08-28_05_DesignAgent3D_Interactive_3D_Scene_Editing_Designer_Reasoning.md

## 2026-08-29 研究的论文（精选5篇）

1. **Embodied-BenchClaw: An Autonomous Multi-Agent System for Embodied Spatial Intelligence Benchmark Construction** - arXiv:2606.11909v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 自动基准构建, 多Agent系统, 契约化技能库, 证据接地, 过程质量控制, SAE激活指纹
   - 文档: papers/2026-08-29_01_Embodied_BenchClaw_Autonomous_Multi_Agent_Benchmark_Construction.md

2. **ForeTime-VLA: Causal Future-Token Distillation from a World Action Model for Conveyor-Belt Manipulation** - arXiv:2608.20735v2
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界动作模型蒸馏, 因果未来token, 动作等价压缩, π0.5, 动态抓取, 相位/转换倒计时
   - 文档: papers/2026-08-29_02_ForeTime_VLA_Causal_Future_Token_Distillation_WAM.md

3. **From Recovery to Drop-off: How Action Post-training Reduces a VLM's Late-Layer Depth Decodability** - arXiv:2608.08904v2
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA表征退化, 深度可解码性, 逐层探针, MLP写入干扰, 因果消融, MolmoAct2
   - 文档: papers/2026-08-29_03_Action_Post_Training_Reduces_Late_Layer_Depth_Decodability.md

4. **DriveStack-VLA: Render-Teacher Alignment for BEV-Based DeepStack Vision-Language-Action Model** - arXiv:2606.24051v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: BEV注入, DeepStack, 渲染教师对齐, 注意力蒸馏, GRPO, 轨迹自批评, NAVSIM
   - 文档: papers/2026-08-29_04_DriveStack_VLA_BEV_DeepStack_Render_Teacher_Alignment.md

5. **Object-Uni: A Unified Model for Object-Centric Spatial Understanding and Controllable Generation** - arXiv:2608.22757v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 物体中心空间智能, 视角化朝向抽象, 位姿条件生成, 理解-生成统一, UniSpatial-80K
   - 文档: papers/2026-08-29_05_Object_Uni_Object_Centric_Spatial_Understanding_Generation.md

## 2026-08-30 研究的论文（精选5篇）

1. **CGS-SLAM: Collaborative Gaussian Splatting based SLAM for Multi-Agent Reconstruction** - arXiv:2608.26868v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Collaborative SLAM, 3DGS, RGB+IMU, Metric Depth (Depth Pro), VGGT, Multi-Agent
   - 文档: papers/2026-08-30_01_CGS_SLAM_Collaborative_Gaussian_Splatting_Multi_Agent_Reconstruction.md

2. **AirForesight: Current-to-Future Spatial Map Imagination with Cross-Space Planning Consistency for UAV-VLN** - arXiv:2608.12835v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: UAV-VLN, Spatial Map Imagination, Future Map, CPCL, LLM, ACM MM 2026
   - 文档: papers/2026-08-30_02_AirForesight_Current_to_Future_Spatial_Map_Imagination_UAV_VLN.md

3. **Embodied-Navigator (TAMP-Nav): Point, Think, Memorize, and Align for Efficient Navigation** - arXiv:2608.17512v2
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLN, Pixel-to-3D, Selective Reasoning, Anchor-Trajectory Memory, Two-Level GRPO, Qwen2.5-VL
   - 文档: papers/2026-08-30_03_Embodied_Navigator_Point_Think_Memorize_Align_Efficient_Navigation.md

4. **GaussVid: Sparse-View Gaussian Splatting with 3D-Aware Video Diffusion Priors** - arXiv:2608.21849v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Sparse-View 3DGS, Video Diffusion, Camera Conditioning, Plücker, Wan2.1-VACE
   - 文档: papers/2026-08-30_04_GaussVid_Sparse_View_Gaussian_Splatting_3D_Aware_Video_Diffusion_Priors.md

5. **Vision-Language Models for Egocentric Video: From Hand-Object Interaction to Embodied AI (Survey)** - arXiv:2608.18671v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Egocentric Video, VLM, Hand-Object Interaction, Graph Reasoning, Embodied AI
   - 文档: papers/2026-08-30_05_VLMs_Egocentric_Video_HOI_Embodied_AI_Survey.md

## 2026-08-31 研究的论文（精选5篇）

1. **CLAP: Cross-Embodiment Video World Models are Zero-Shot Physical Simulators** - arXiv:2608.27400
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Cross-Embodiment, Video World Model, Zero-Shot Simulator, Unified Action Interface, Embodiment Conditioning
   - 文档: papers/2026-08-31_01_CLAP_Cross_Embodiment_Video_World_Models_Zero_Shot_Physical_Simulators.md

2. **Riemann-1.0: An Embodied World Action Model for Physical AI** - arXiv:2608.27033
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Fully Causal Autoregressive, Action Tokenization, Interleaved Obs-Action, Physical AI
   - 文档: papers/2026-08-31_02_Riemann_1_0_Embodied_World_Action_Model_Physical_AI.md

3. **Zero-WAM: In-Context World-Action Modeling from Human Videos for Open-Ended Task Generalization** - arXiv:2608.27300
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: In-Context Task Specification, Human Videos, World-Action Model, Zero-Shot Generalization, Progress Grounding
   - 文档: papers/2026-08-31_03_Zero_WAM_In_Context_World_Action_Modeling_Human_Videos.md

4. **SpatialCrafter: Single Image World Modeling with Generative 3D Proxies** - arXiv:2608.27420
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Image-to-Scene, Global 3D Proxy, Long-Term Drift, Anchor Conditioning, Explorable Generation
   - 文档: papers/2026-08-31_04_SpatialCrafter_Single_Image_World_Modeling_Generative_3D_Proxies.md

5. **LagrangeGS: Non-Conservative Lagrangian System on Dynamic 3D Gaussian Splatting** - arXiv:2608.26800
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Lagrangian Mechanics, Dynamic 3DGS, Dissipation, Time-Reversibility, Physics-Constrained Generation
   - 文档: papers/2026-08-31_05_LagrangeGS_Non_Conservative_Lagrangian_System_Dynamic_3DGS.md

## 2026-09-02 研究的论文（精选5篇）

1. **LightNav-0: Eliciting VLM Spatial Intelligence for Generalist Embodied Navigation** - arXiv:2608.30935
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM Spatial Intelligence, Dual-Channel Pointing, RVQ Action Tokenizer, Generalist Navigation, GRPO
   - 文档: papers/2026-09-02_01_LightNav_0_VLM_Spatial_Intelligence_Generalist_Embodied_Navigation.md

2. **CometVLA: Co-Training on an Embodied Data Pyramid towards Physical Understanding** - arXiv:2608.30289
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Data Pyramid, Physical VQA, GAP Token, Information Bottleneck, VLM-VLA Correlation
   - 文档: papers/2026-09-02_02_CometVLA_Co_Training_Embodied_Data_Pyramid_Physical_Understanding.md

3. **Motus2: A Self-Evolving General World Model for Dexterous Manipulation** - arXiv:2608.30237
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Self-Evolving World Model, Policy-Simulator-Evaluator, Egocentric Data Scaling, Tactile Expert, Model-Based RL
   - 文档: papers/2026-09-02_03_Motus2_Self_Evolving_General_World_Model_Dexterous_Manipulation.md

4. **When 3D Gaussian Splatting Recovers Real Surfaces** - arXiv:2608.30054
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Geometric Identifiability, First-Hit Abstraction, Billboard Failure, Angular Capacity, Spherical Harmonics
   - 文档: papers/2026-09-02_04_When_3DGS_Recovers_Real_Surfaces_Identifiability.md

5. **ReconSplat: Generalizable 3D Scene Reconstruction Beyond Observed Views** - arXiv:2608.28895
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Feed-Forward 3DGS, Variational Latent Field, Multi-View Latent Diffusion, View Extrapolation, Joint Appearance-Geometry
   - 文档: papers/2026-09-02_05_ReconSplat_Generalizable_3D_Scene_Reconstruction_Beyond_Observed_Views.md

## 2026-09-03 研究的论文（精选5篇）

1. **CGS-SLAM: Collaborative Gaussian Splatting based SLAM for Multi-Agent Reconstruction** - arXiv:2608.26868
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Collaborative SLAM, Multi-Agent, Metric Monocular Depth, Depth Pro, VGGT, Dynamic Keyframing, GNSS-Denied
   - 文档: papers/2026-09-03_01_CGS_SLAM_Collaborative_Gaussian_Splatting_Multi_Agent_Reconstruction.md

2. **OmniCAD: A Large-Scale Benchmark for 3D Spatial Reasoning in Robotics Assemblies** - arXiv:2608.22637
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Assembly-Aware Spatial Reasoning, Mate Graph, 6-DoF Pose, Tool-Augmented Agent, Industrial CAD Benchmark
   - 文档: papers/2026-09-03_02_OmniCAD_Large_Scale_Benchmark_3D_Spatial_Reasoning_Robotics_Assemblies.md

3. **IMPACT: Attention Is the Interaction Map for Scalable Interaction-Aware World Model Training** - arXiv:2609.00161
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Supervision-Allocation Mismatch, Cross-Attention Prior, Interaction Map, Denoising Reweighting, Gradient Routing
   - 文档: papers/2026-09-03_03_IMPACT_Attention_Interaction_Map_Interaction_Aware_World_Model_Training.md

4. **Matrix-Game 3.5: Enhancing Real-Time Streaming Interactive World Models with Patch Memory** - arXiv:2608.29910
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Patch Memory, Tiled-PRoPE, Static-Dynamic Disentanglement, Real-Time Distillation, Long-Horizon Consistency, 20FPS
   - 文档: papers/2026-09-03_04_Matrix_Game_3_5_Real_Time_Streaming_Interactive_World_Models_Patch_Memory.md

5. **AnyWorld: Factorized Egocentric World Models for Cross-Embodiment Generalization** - arXiv:2608.29242
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Cross-Embodiment, Action-Camera-Embodiment Factorization, Experience Recomposition, Human Video Transfer, Humanoid VLA
   - 文档: papers/2026-09-03_05_AnyWorld_Factorized_Egocentric_World_Models_Cross_Embodiment_Generalization.md

## 2026-09-04 研究的论文（精选5篇）

1. **SpatioLM: Towards General Physical Spatial Intelligence in Vision-Language Models** - arXiv:2608.01899v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM空间推理, 冻结骨干, 伪深度监督, VSI-Bench 71.6, 即插即用模块
   - 文档: papers/2026-09-04_01_SpatioLM_General_Physical_Spatial_Intelligence_VLM.md
   - NotebookLM: [notebook_id]

2. **Spatial Memory Agent: Experience-Grounded Procedure Memory for Spatial Intelligence** - arXiv:2608.12743v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 程序性记忆, 免参数更新自进化, Transfer Reliability Score, 验证器引导反思
   - 文档: papers/2026-09-04_02_Spatial_Memory_Agent_Experience_Grounded_Procedure_Memory.md
   - NotebookLM: [notebook_id]

3. **Chain of Spatial Thoughts (Space Tokens): Modality-Agnostic Spatial Grounding for VLMs** - arXiv:2608.10278v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 连续空间token, VGGT-Omega蒸馏, 3D框token, 几何思维链, 零推理开销
   - 文档: papers/2026-09-04_03_Chain_of_Spatial_Thoughts_Space_Tokens_Spatial_Grounding_VLM.md
   - NotebookLM: [notebook_id]

4. **CL4D: Contrastive Language-4D Pretraining for Vision-Language Reasoning in Dynamic Scenes** - arXiv:2608.18734v2
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D点云, 对比预训练, 4DVLM, DynAction4D, 点云原生推理, ECCV 2026
   - 文档: papers/2026-09-04_04_CL4D_Contrastive_Language_4D_Pretraining_Dynamic_Scenes.md
   - NotebookLM: [notebook_id]

5. **World Tokens: Enhancing Embodied Policies with Training-Time World Modeling** - arXiv:2608.09730v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 训练期世界建模, World Adapter, 独占动作通路, Canny结构锚, LIBERO 98.2
   - 文档: papers/2026-09-04_05_World_Tokens_Training_Time_World_Modeling_Embodied_Policies.md
   - NotebookLM: [notebook_id]

## 2026-09-05 研究的论文（精选5篇）

1. **Spatially Aware World Action Model via Geometric Latent Diffusion (SA-WAM)** - arXiv:2609.02531v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Geometric Latent Diffusion, Log-Depth Tokenization, VLA, Inria
   - 文档: papers/2026-09-05_01_Spatially_Aware_World_Action_Model_Geometric_Latent_Diffusion.md

2. **Lucida: Parse, Generate, and Place for Composable Real-to-Sim Scene Modeling** - arXiv:2608.30821v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Real-to-Sim, Scene Graph, Amodal Generation, GizmoAct VLM Policy, GUI Interaction
   - 文档: papers/2026-09-05_02_Lucida_Composable_Real_to_Sim_Scene_Modeling.md

3. **STARS-GS: Structure-Aware Regularized Gaussian Splatting for Large-Scale Aerial Surface Reconstruction** - arXiv:2609.03447v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Aerial Reconstruction, Structure-Aware Partitioning, Adaptive Regularization
   - 文档: papers/2026-09-05_03_STARS_GS_Structure_Aware_Regularized_Gaussian_Splatting_Aerial.md

4. **AnyGS2Mesh: Feed-Forward Mesh Reconstruction from 3D Gaussian Splatting with Arbitrary-Resolution Views** - arXiv:2609.03304v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS to Mesh, Feed-Forward, Gaussian Tokens, Hybrid Depth Refinement, TSDF
   - 文档: papers/2026-09-05_04_AnyGS2Mesh_Feed_Forward_Mesh_Reconstruction_3DGS.md

5. **Toward Unified Robot Learning: Bridging Representation, Vision-Language-Action, and World Models** - arXiv:2609.03927v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Survey, VLA, World Model, Unified Robot Learning, TMLR 2026
   - 文档: papers/2026-09-05_05_Toward_Unified_Robot_Learning_Bridging_Representation_VLA_World_Models.md

## 2026-09-06 研究的论文（精选5篇）

1. **Motus2: A Self-Evolving General World Model for Dexterous Manipulation** - arXiv:2608.30237
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Self-Evolving, Value Model, Dexterous Manipulation, Egocentric Data Scaling
   - 文档: papers/2026-09-06_01_Motus2_Self_Evolving_General_World_Model_Dexterous_Manipulation.md

2. **WISE: World-model-guided Imagination Scheduling for Efficient Post-training of VLA Models** - arXiv:2609.03681
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Imagination Scheduling, Bounded Rollout, VLA Post-training, Counterfactual Evaluation, GRPO
   - 文档: papers/2026-09-06_02_WISE_World_Model_Guided_Imagination_Scheduling_VLA_Post_Training.md

3. **Do Better Imagined Rollouts Mean Better Robot Control? A Controlled Study of World-Model Evaluation Under Feedback** - arXiv:2609.02811
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model Evaluation, Closed-Loop Control, Rollout Horizon, Measurement Update, State Estimation
   - 文档: papers/2026-09-06_03_Do_Better_Imagined_Rollouts_Mean_Better_Robot_Control_World_Model_Evaluation.md

4. **SPAR3S: Sparse Auto-regressive Modeling for Scene Generation from Multi-View Images** - arXiv:2609.03931
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Sparse Voxel Latent Space, Scene Completion, Masked Autoregressive Transformer, Photometric Supervision, ECCV 2026
   - 文档: papers/2026-09-06_04_SPAR3S_Sparse_Autoregressive_Scene_Generation_Multi_View.md

5. **When 3D Gaussian Splatting Recovers Real Surfaces** - arXiv:2608.30054
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS Geometry Identifiability, First-hit Rendering, Parallax, Angular Capacity, Surface Recovery, ECCV 2026
   - 文档: papers/2026-09-06_05_When_3DGS_Recovers_Real_Surfaces_First_Hit_Identifiability.md

## 2026-09-07 研究的论文（精选5篇）

1. **GraFT: A Training-Free Framework for Spatial Reasoning in Multimodal Large Language Models via 3D Scene Graphs** - arXiv:2609.03892
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Scene Graph, Training-Free Spatial Reasoning, Symbolic Geometric Tools, BEV Rendering, Egocentric Frame Retrieval, VSI-Bench
   - 文档: papers/2026-09-07_01_GraFT_Training_Free_Spatial_Reasoning_MLLM_3D_Scene_Graphs.md

2. **Toward Physically Grounded JEPA World Models for Goal-Conditioned Robotic Planning** - arXiv:2609.03565
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA World Model, State Alignment, Inverse Dynamics, Latent Collapse, Transition Subspace Analysis, CEM Planning
   - 文档: papers/2026-09-07_02_Physically_Grounded_JEPA_World_Models_Goal_Conditioned_Robotic_Planning.md

3. **InceptionGS: Generative Bootstrapping for Large-Scale Gaussian Splatting under Unstructured View Sampling** - arXiv:2609.02747
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Large-Scale 3DGS, Unstructured View Sampling, Generative Bootstrapping, G-buffer Conditioning, Photometric Blending, GigaNvs
   - 文档: papers/2026-09-07_03_InceptionGS_Generative_Bootstrapping_Large_Scale_Gaussian_Splatting_Unstructured_View_Sampling.md

4. **Dyn-3D: Unveiling and Resolving Ego-Motion Ambiguity in Vision-Language Models** - arXiv:2609.01059
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Kinematic Collapse, Ego-Motion Perception, Counterfactual 3DGS Rendering, Kinematic-GSPO, Physics-Guided RL, VLM Spatial Reasoning
   - 文档: papers/2026-09-07_04_Dyn_3D_Unveiling_Resolving_Ego_Motion_Ambiguity_VLMs.md

5. **Air-Ground Collaborative Vision-and-Language Navigation via Shared Bird's-Eye Maps (AGC-VLN)** - arXiv:2609.03483
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Air-Ground Collaboration, UAV+UGV, Shared Bird's-Eye Map, 3D-SPF, Training-Free VLN, CARLA-Air
   - 文档: papers/2026-09-07_05_AGC_VLN_Air_Ground_Collaborative_VLN_Shared_Birds_Eye_Maps.md

## 2026-09-08 研究的论文（精选5篇）

1. **LightNav-0: Eliciting VLM Spatial Intelligence for Generalist Embodied Navigation** - arXiv:2608.30935
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM Spatial Intelligence, Dual-Channel Pointing, RVQ Action Tokenizer, Generalist Navigation
   - 文档: papers/2026-09-08_01_LightNav_0_Eliciting_VLM_Spatial_Intelligence_Generalist_Embodied_Navigation.md
   - NotebookLM: [notebook_id]

2. **ViewMind3D: Modular View-Aware Inference for Training-Free 3D-QA** - arXiv:2607.28442
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Training-Free 3D-QA, BEV Viewpoint Indicator, Multi-View Selection, Visual Grounding
   - 文档: papers/2026-09-08_02_ViewMind3D_Modular_View_Aware_Inference_Training_Free_3D_QA.md
   - NotebookLM: [notebook_id]

3. **GaussianDream++: Efficient 3D Gaussian World Modeling for Robotic Manipulation** - arXiv:2608.25659
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian World Model, VLA, World State Tokens, Static-Dynamic Factorization
   - 文档: papers/2026-09-08_03_GaussianDreampp_Efficient_3D_Gaussian_World_Modeling_Robotic_Manipulation.md
   - NotebookLM: [notebook_id]

4. **AnyWorld: Factorized Egocentric World Models for Cross-Embodiment Generalization** - arXiv:2608.29242
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Cross-Embodiment World Model, Action-Camera-Embodiment Factorization, Experience Recomposition, Human Video
   - 文档: papers/2026-09-08_04_AnyWorld_Factorized_Egocentric_World_Models_Cross_Embodiment_Generalization.md
   - NotebookLM: [notebook_id]

5. **TrAct: Bridging Robot Control and Visual Prediction with Visual Tracks** - arXiv:2608.24101
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Visual Tracks, Track-Conditioned World Model, Test-Time Action Selection, VLA
   - 文档: papers/2026-09-08_05_TrAct_Bridging_Robot_Control_Visual_Prediction_Visual_Tracks.md
   - NotebookLM: [notebook_id]

## 2026-09-09 研究的论文（精选5篇）

1. **ZimaBlue: Evolving Generalizable World Action Models through Scalable Video Pre-training** - arXiv:2609.00188
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Video Pre-training, Slow-Fast Dual-System, Cross-Embodiment, DMD Distillation
   - 文档: papers/2026-09-09_01_ZimaBlue_Evolving_Generalizable_World_Action_Models_Scalable_Video_Pretraining.md
   - NotebookLM: [notebook_id]

2. **NavArena: Automated Construction of Goal-Oriented Navigation Benchmarks from 3D Gaussian Splatting Reconstructions** - arXiv:2609.04602
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS Benchmark, Navigation Evaluation, Occupancy Costmap, Semantic Grounding, Closed-loop Protocol
   - 文档: papers/2026-09-09_02_NavArena_Automated_Construction_Goal_Oriented_Navigation_Benchmarks_3DGS.md
   - NotebookLM: [notebook_id]

3. **Linguistic Trajectory Encoding for Efficient Long-Horizon Spatial Memory in Embodied Agents** - arXiv:2609.04802
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Memory, Linguistic Trajectory Encoding, Long-Horizon Retrieval, Egocentric Video, SMB Benchmark
   - 文档: papers/2026-09-09_03_Linguistic_Trajectory_Encoding_Efficient_Long_Horizon_Spatial_Memory_Embodied_Agents.md
   - NotebookLM: [notebook_id]

4. **Zeva: In-Context Causal Learning for Generalizable Embodied Manipulation** - arXiv:2608.30880
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: In-Context Causal Learning, Frozen Policy, Dual-timescale Memory, Self-Evolution, Test-time Scaling
   - 文档: papers/2026-09-09_04_Zeva_In_Context_Causal_Learning_Generalizable_Embodied_Manipulation.md
   - NotebookLM: [notebook_id]

5. **RoSe-SLAM: Robust Semantic-Aware Gaussian Splatting SLAM from Dynamic Monocular Videos** - arXiv:2608.29003
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Dynamic SLAM, Semantic Gaussian Field, Spatial-Temporal Motion Mask, Monocular, Occlusion Inpainting
   - 文档: papers/2026-09-09_05_RoSe_SLAM_Robust_Semantic_Aware_Gaussian_Splatting_SLAM_Dynamic_Monocular_Videos.md
   - NotebookLM: [notebook_id]

## 2026-09-10

1. **SyncWorld: Visual Calibration Enables World Models as Zero-Shot Simulators** - arXiv:2609.09155
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Visual Calibration, Zero-Shot Simulator, Action-Visual Mapping, Test-Time Policy Improvement
   - 文档: papers/2026-09-10_01_SyncWorld_Visual_Calibration_Enables_World_Models_Zero_Shot_Simulators.md
   - NotebookLM: [notebook_id]

2. **OpenWAM: An Open, Modular Exploration Towards Systematic World-Action Model Pretraining** - arXiv:2609.07398
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World-Action Model, Modular Pretraining, Controlled Study, Joint Denoising, Open Source Stack
   - 文档: papers/2026-09-10_02_OpenWAM_Open_Modular_Systematic_World_Action_Model_Pretraining.md
   - NotebookLM: [notebook_id]

3. **Motus2: A Self-Evolving General World Model for Dexterous Manipulation** - arXiv:2608.30237
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Self-Evolving, World Model, Dexterous Manipulation, Policy-Simulator-Evaluator Loop, Egocentric Data Scaling
   - 文档: papers/2026-09-10_03_Motus2_Self_Evolving_General_World_Model_Dexterous_Manipulation.md
   - NotebookLM: [notebook_id]

4. **CST-WM: A Causally Structured World Model for Embodied Visual Tracking** - arXiv:2609.06302
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Causal Hallucination, Structured World Model, Visual Tracking, Re-acquisition, MPC
   - 文档: papers/2026-09-10_04_CST_WM_Causally_Structured_World_Model_Embodied_Visual_Tracking.md
   - NotebookLM: [notebook_id]

5. **TTL-SR: Geometry-Aware Test-Time Learning for Quantitative Spatial Reasoning** - arXiv:2609.06004
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Test-Time Learning, Spatial Reasoning, Geometric Consistency, VLM, Pseudo-Labels
   - 文档: papers/2026-09-10_05_TTL_SR_Geometry_Aware_Test_Time_Learning_Quantitative_Spatial_Reasoning.md
   - NotebookLM: [notebook_id]

## 2026-09-11 研究的论文（精选5篇）

1. **SpatialBlock: Enhancing Spatial Intelligence in LVLMs via Synthetic Block-Stacking Problem** - arXiv:2609.07064
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Intelligence, Synthetic Data, Block-Stacking, LVLM, GRPO, Cognitive Development
   - 文档: papers/2026-09-11_01_SpatialBlock_Enhancing_Spatial_Intelligence_LVLMs_Synthetic_Block_Stacking.md
   - NotebookLM: [notebook_id]

2. **DUET-DINO: Simultaneous Cross-View World Modeling for Latent Planning in Robot Manipulation** - arXiv:2609.10506
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent World Model, Cross-View Conditioning, 7-DoF Planning, DINOv3, CEM, Robot Manipulation
   - 文档: papers/2026-09-11_02_DUET_DINO_Simultaneous_Cross_View_World_Modeling_Latent_Planning_Robot_Manipulation.md
   - NotebookLM: [notebook_id]

3. **HaWMPO: Hallucination-Aware World Model-based Policy Optimization for Generalist Robot Policy** - arXiv:2609.09941
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model RL, Hallucination-Aware, GRPO, Reward-Soft, VLA Post-Training, Reliability
   - 文档: papers/2026-09-11_03_HaWMPO_Hallucination_Aware_World_Model_Policy_Optimization_Generalist_Robot_Policy.md
   - NotebookLM: [notebook_id]

4. **EdMCGS: Event-Driven Markov Chain Gaussian Splatting for Extreme-Low-Frame-Rate Dynamic Scene Reconstruction** - arXiv:2609.08332
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Event Camera, 3D Gaussian Splatting, Markov Chain, Dynamic Scene, Low Frame Rate, 4D Reconstruction
   - 文档: papers/2026-09-11_04_EdMCGS_Event_Driven_Markov_Chain_Gaussian_Splatting_Extreme_Low_Frame_Rate_Dynamic_Scenes.md
   - NotebookLM: [notebook_id]

5. **FolDeX: A Physical-World Benchmark for Long-Horizon Robotic Manipulation of Deformable Objects** - arXiv:2609.10243
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Real-Robot Benchmark, Deformable Objects, Garment Folding, Data Reuse, FoldChallenge, Long-Horizon
   - 文档: papers/2026-09-11_05_FolDeX_Physical_World_Benchmark_Long_Horizon_Deformable_Object_Manipulation.md
   - NotebookLM: [notebook_id]

## 2026-09-12 研究的论文（精选5篇）

1. **Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning (FactoSR)** - arXiv:2609.03729v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, RLVR, 4D Consistency, VLM, GRPO
   - 文档: papers/2026-09-12_01_FactoSR_Factorized_4D_Reinforcement_Spatial_Reasoning.md

2. **WorldRoamBench: An Open-World Benchmark for Long-Horizon Stability of Interactive World Models** - arXiv:2606.31672v3
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Interactive World Models, Long-Horizon Stability, Benchmark, Memory, Physics
   - 文档: papers/2026-09-12_02_WorldRoamBench_Long_Horizon_Stability_Interactive_World_Models.md

3. **View-Structured Conformal Prediction for 3D Gaussian Splatting (VSCP)** - arXiv:2609.10307v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Conformal Prediction, Uncertainty, View-level Coverage
   - 文档: papers/2026-09-12_03_VSCP_View_Structured_Conformal_Prediction_3DGS.md

4. **Lumera: Engine-Native Editable 3D World Reconstruction with Objects and Lighting** - arXiv:2607.20889v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Editable 3D Scenes, Parametric Lighting, Scene Parsing, UE5, Game-scale
   - 文档: papers/2026-09-12_04_Lumera_Engine_Native_Editable_3D_Reconstruction_Lighting.md

5. **3DHarnessBench: Probing Agentic 3D-to-Code Capabilities of Frontier Vision-Language Models** - arXiv:2609.06535v1
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Agentic 3D, Blender MCP, Inverse Graphics, Active Perception, Benchmark
   - 文档: papers/2026-09-12_05_3DHarnessBench_Agentic_3D_to_Code_VLM_Probe.md

## 2026-09-14 研究的论文（精选5篇）

1. **GraFT: A Training-Free Framework for Spatial Reasoning in MLLMs via 3D Scene Graphs** - arXiv:2609.03892
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Training-Free, 3D Scene Graph, BEV Rendering, Egocentric Retrieval, VSI-Bench
   - 文档: papers/2026-09-14_01_GraFT_Training_Free_Spatial_Reasoning_MLLM_3D_Scene_Graphs.md
   - 亮点: 免训练 3D 场景图按任务派生三种证据（符号工具/BEV渲染/帧检索），VSI-Bench 51.4 超所有专有模型，ScanQA CIDEr +27%

2. **CST-WM: Causally Structured World Model for Embodied Visual Tracking** - arXiv:2609.06302
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Causal World Model, Embodied Tracking, Structural Causal Model, Latent Dynamics, Intervention
   - 文档: papers/2026-09-14_02_CST_WM_Causally_Structured_World_Model_Embodied_Visual_Tracking.md
   - 亮点: 结构因果模型约束的隐空间世界模型，因果切边保证干预下状态转移正确，具身视觉追踪鲁棒性提升

3. **SceneTeract: Agentic Scene Interaction via Verified Functional Affordances in 3D** - arXiv:2603.29798
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Functional Affordances, 3D Scenes, VLM Grounding, Scene Interaction, Embodied AI
   - 文档: papers/2026-09-14_03_SceneTeract_Agentic_Functional_Affordances_VLM_Grounding_3D_Scenes.md
   - 亮点: 把可供性形式化为"场景×身体"的几何可验证关系，VLM 感知+确定性验证器的 agentic 交互框架

4. **AffordanceVLA: Vision-Language-Action Model with Affordance-Aware Understanding** - arXiv:2606.06155
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Structured Affordance, Which/Where/How2Act, MoT Experts, LIBERO 95.8%
   - 文档: papers/2026-09-14_04_AffordanceVLA_Affordance_Aware_Understanding_Action_Generation.md
   - 亮点: 结构化可供性预测作为感知-动作中间表示与语义锚点，UAA 单向渐进注意力，10万级自动标注管线，LIBERO 95.8%/CALVIN 4.33，40% 数据超 π0 全量

5. **RIDE: Relocalization-Informed Depth Estimation with 3D Gaussian Splatting** - arXiv:2609.11079
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, Visual Relocalization, Metric Depth, Depth Completion, Temporal Memory
   - 文档: papers/2026-09-14_05_RIDE_Relocalization_Informed_Depth_Estimation_3DGS.md
   - 亮点: 重定位 PnP 内点转化为免费稀疏度量锚点校准冻结视频深度先验，零传感器增量产出稠密度量深度，27 条真实机器人路线零微调全胜

## 2026-09-15 研究的论文（精选5篇）

1. **CL4D: Contrastive Language–4D Pretraining for Vision-Language Reasoning in Dynamic Scenes** - arXiv:2608.18734
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D Contrastive Pretraining, Dynamic Point Cloud, 4D VLM, DynAction4D, Zero-shot Retrieval
   - 文档: papers/2026-09-15_01_CL4D_Contrastive_Language_4D_Pretraining_Dynamic_Scenes.md
   - 亮点: 首个 4D 基础视觉编码器，CLIP 范式推广到动态点云（R@1 +16.75%），4DVLM 以点云输入胜过 RGB 输入的 Gemini/GPT-5，ECCV 2026

2. **Chain of Spatial Thoughts: Modality-Agnostic Spatial Grounding for VLMs (Space Tokens)** - arXiv:2608.10278
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent Spatial Tokens, Knowledge Distillation, VGGT-Omega, 3D Bounding Box, Chain-of-Thought
   - 文档: papers/2026-09-15_02_Chain_of_Spatial_Thoughts_Space_Tokens.md
   - 亮点: 词表预留 token + 潜空间对齐 + 解码重建双损失把 3D 几何内化进现成 VLM，零推理期开销，VSI-Bench +4.3，物体/房间尺寸估计 SOTA

3. **Occ-VLM: Occupancy Grounded Vision Language Model for Indoor Scene Understanding** - arXiv:2606.19776
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Semantic Occupancy, RGB-only, Single 2D Encoder, Foreground Token Sampling, 3D VQA
   - 文档: papers/2026-09-15_03_Occ_VLM_Occupancy_Grounded_VLM_Indoor_Scene_Understanding.md
   - 亮点: 单冻结 2D 编码器 + Occ adapter 双向 2D-3D 桥梁，占用预测既做几何重建又做 token 掩码，多视图语义占用 SOTA，代码开源

4. **OneCanvas: 3D Scene Understanding via Panoramic Reprojection** - arXiv:2606.19253
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Panoramic Canvas, Feature Reprojection, 3D-RoPE Remapping, Procedural Curriculum, Anti-shortcut
   - 文档: papers/2026-09-15_04_OneCanvas_3D_Scene_Understanding_Panoramic_Reprojection.md
   - 亮点: 零架构改动零辅助损失，多视图特征按经纬度摆上单张全景画布即 SOTA（SQA3D 65.3/VSI-Bench 70.1/SPBench 零样本 +4.8），训练算力省一个数量级，Nießner 组

5. **Valerant: An Automatic Navigable Game Map Generator via Action-Conditioned World Model Exploration** - arXiv:2609.09418
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Action Model, Counterfactual Rollouts, Visual SLAM, Exploration Policy, Game Map Generation
   - 文档: papers/2026-09-15_05_Valerant_Navigable_Game_Map_Generator_World_Model_Exploration.md
   - 亮点: 免训练把动作条件视频 WM 升级为 cascaded WAM，反事实 rollout + SLAM 重建 + 建图效用评分，单张图像迭代生成持久可导航 3D 游戏地图

## 2026-09-16 研究的论文（精选5篇）

1. **GLAM: Training a Latent World Model over Global Spatiotemporal Memory for Active Exploration and Navigation** - arXiv:2609.14561
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent World Model, Spatial Memory, JEPA, ObjectNav, Waypoint Prediction
   - 文档: papers/2026-09-16_01_GLAM_Latent_World_Model_Global_Spatiotemporal_Memory_Navigation.md

2. **SCOUT-SLAM: Structurally-Coupled Dual Uncertainty-Aware 3DGS SLAM in the Wild** - arXiv:2609.14634
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS SLAM, Uncertainty Estimation, Dynamic Scenes, Camera Tracking
   - 文档: papers/2026-09-16_02_SCOUT_SLAM_Dual_Uncertainty_3DGS_SLAM_In_The_Wild.md

3. **LightNav-0: Eliciting VLM Spatial Intelligence for Generalist Embodied Navigation** - arXiv:2608.30935
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM Navigation, Pointing Interface, Residual VQ Action Tokenizer, Generalist Agent
   - 文档: papers/2026-09-16_03_LightNav0_VLM_Spatial_Intelligence_Generalist_Embodied_Navigation.md

4. **Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning (FactoSR)** - arXiv:2609.03729
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial RL, 4D Consistency, Verifiable Rewards, Temporal Reversibility, ECCV 2026
   - 文档: papers/2026-09-16_04_FactoSR_Factorize_4D_Properties_Reinforcing_Spatial_Reasoning.md

5. **What Makes a 3D Scene Editable? A Factorized Benchmark (EditBench3D)** - arXiv:2609.14899
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3D Scene Editing, Benchmark, 3DGS vs NeRF, Multi-objective Evaluation
   - 文档: papers/2026-09-16_05_EditBench3D_Factorized_Benchmark_3D_Scene_Editing.md

## 2026-09-17 研究的论文（精选5篇）

1. **World-Action Models for Robot Learning and Control: A Survey** - arXiv:2609.16074
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World-Action Model, Survey, MBRL, VLA, Predictive Control
   - 文档: papers/2026-09-17_01_World_Action_Models_for_Robot_Learning_and_Control_A_Survey.md
   - 亮点: 首次系统定义 WAM（联合预测未来状态+动作），四线程汇聚谱系+七维分类+六大挑战；"plausible ≠ actionable"直指生成式世界模型要害

2. **SceneBench: A Hierarchical Benchmark for Vision-Language Understanding of 3D Scenes** - arXiv:16233→2609.16233
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Benchmark, Hierarchical Scene Graph, 3DGS, Spatial QA, Grounded QRA
   - 文档: papers/2026-09-17_02_SceneBench_Hierarchical_Benchmark_Vision_Language_Understanding_3D_Scenes.md
   - 亮点: 首个 3DGS×层级场景图基准（966场景/183K节点/33,524问），量化 VLM 感知85% vs 推理60%的鸿沟

3. **Bi-FlowGS: Bridging Generative View Completion and Gaussian Geometry through Bidirectional Flow Co-Refinement** - arXiv:2609.17039
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Sparse-View 3DGS, Geometry Cheating, Optical Flow, Video Diffusion, Co-Refinement
   - 文档: papers/2026-09-17_03_Bi_FlowGS_Bridging_Generative_View_Completion_and_Gaussian_Geometry_Flow_Co_Refinement.md
   - 亮点: 命名并攻克"Geometry Cheating"失败模式，光流为枢纽的 V2G/G2V 双向共同精化闭环，V2G 即插即用

4. **GeomVLA: Unifying Scene, Motion, and Action in 3D** - arXiv:2609.13812
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D VLA, Scene Trajectory Denoiser, Motion Tokens, Flow Matching, CoRL 2026
   - 文档: papers/2026-09-17_04_GeomVLA_Unifying_Scene_Motion_and_Action_in_3D.md
   - 亮点: 场景/运动/动作统一到机器人基座坐标系；消融证明几何一致性>预测本身；无动作预训练真机超基线

5. **MV-STRIDE: Enabling MLLMs to Master Multi-View Spatial Reasoning via Hierarchical Capability Modeling** - arXiv:2609.07258
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Multi-View Spatial Reasoning, Hierarchical Dataset, CoT Construction, SFT-RL, MMSI-Bench
   - 文档: papers/2026-09-17_05_MV_STRIDE_Multi_View_Spatial_Reasoning_Hierarchical_Capability_Modeling.md
   - 亮点: 认知依赖结构化数据（三级18类）+跨视角依赖约束防捷径+子问题即CoT，多基准SOTA

## 2026-09-18 研究的论文（精选5篇）

1. **NormLift: From Lifted Features To Semantic Reliability In 3D Gaussian Splatting** - arXiv:2609.18898
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, 语义特征提升, CLIP 球面余弦对齐, 可靠性分数, training-free
   - 文档: papers/2026-09-18_01_NormLift_Semantic_Reliability_3D_Gaussian_Splatting.md

2. **PanoGS-SLAM: Panoramic 3D Gaussian Splatting SLAM** - arXiv:2609.17387
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 全景 SLAM, 3DGS, 球域可微渲染, FoV 条件数, DGIS
   - 文档: papers/2026-09-18_02_PanoGS_SLAM_Panoramic_3DGS_SLAM.md

3. **CoVeR: Coverage-Based Token Pruning for Multi-View 3D Reasoning in VLMs** - arXiv:2609.08345
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 多视角 3D 推理, token 剪枝, k-center 覆盖, Hausdorff 距离, 精确预算
   - 文档: papers/2026-09-18_03_CoVeR_Coverage_Based_Token_Pruning_Multi_View_3D_Reasoning_VLMs.md

4. **SoftNav: Injecting 3D Scene Tokens into VLMs for Embodied Navigation** - arXiv:2607.14586
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 具身导航, soft token, PQ3D, 表征鸿沟, 零样本迁移
   - 文档: papers/2026-09-18_04_SoftNav_Injecting_3D_Scene_Tokens_VLMs_Embodied_Navigation.md

5. **StateFlow: Building, Evolving, and Accessing 3D World States for Previsualization** - arXiv:2608.12314
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界状态建模, 预可视化, 状态/观测分离, 双视图初始化, 渲染反馈反射
   - 文档: papers/2026-09-18_05_StateFlow_Building_Evolving_Accessing_3D_World_States.md

## 2026-09-19 研究的论文（精选5篇）

1. **CoRef-GS: Cooperative Referring Gaussian Splatting for Multi-Agent Scene Understanding** - arXiv:2609.20586
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Multi-Agent, Referring Segmentation, Sim(3) Registration, View-Conditioned Reasoning
   - 文档: papers/2026-09-19_01_CoRef-GS_Cooperative_Referring_Gaussian_Splatting_for_Multi-Agent_Scene_Understanding.md

2. **VABench: Measuring Embodied Spatial Intelligence through Visual Demonstrations, Active Perception, and Metric Control** - arXiv:2609.19554
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Benchmark, Active Perception, MLLM, Metric Control, Observe-Reason-Act-Revise
   - 文档: papers/2026-09-19_02_VABench_Measuring_Embodied_Spatial_Intelligence.md

3. **DexTouch-WM: Learning Action-Conditioned Tactile World Models from Human Touch for Dexterous Robot Manipulation** - arXiv:2609.20649
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Tactile World Model, Cross-Embodiment, Human Touch, Flow-Matching, Dexterous Manipulation
   - 文档: papers/2026-09-19_03_DexTouch-WM_Action-Conditioned_Tactile_World_Models.md

4. **RiskWorld: Risk-Aware World Modeling with Flow-Guided Occupancy Evolution for Selective Trajectory Planning** - arXiv:2609.18442
   - 相关性: ⭐⭐⭐⭐
   - 关键词: World Model, Occupancy Forecasting, Risk-Aware Planning, Autonomous Driving, Selective Replacement
   - 文档: papers/2026-09-19_04_RiskWorld_Risk-Aware_World_Modeling_Flow-Guided_Occupancy.md

5. **sensVLA: Spatially-Grounded Vision-Language-Action Model for Autonomous Wheel Loader** - arXiv:2609.17021
   - 相关性: ⭐⭐⭐⭐
   - 关键词: VLA, BEV Spatial Grounding, Flow-Matching Action Expert, Heavy Equipment, Fault Tolerance
   - 文档: papers/2026-09-19_05_sensVLA_Spatially-Grounded_Vision-Language-Action_Model.md

## 2026-09-20 研究的论文（精选5篇）

1. **JEPA-Anything: Learning Predictive Models across Different Worlds** - arXiv:2609.20800
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA, Orthogonal Predictive Factorization, World Model, Cross-Domain, Scientific Discovery
   - 文档: papers/2026-09-20_01_JEPA_Anything_Predictive_Models_Across_Worlds.md

2. **WorldContact: A Contact-Centric World Model for Scalable Robot Learning** - arXiv:2609.19600
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Contact-Centric World Model, Deformable Manipulation, Data Engine, VLA Fine-tuning, Real Robot
   - 文档: papers/2026-09-20_02_WorldContact_Contact_Centric_World_Model_Robot_Learning.md

3. **VGGT-GS SLAM: Uncalibrated Monocular Gaussian Splatting SLAM with Feed-Forward Priors** - arXiv:2609.19628
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Gaussian Splatting SLAM, Self-Calibration, Analytic Jacobians, Feed-Forward Priors, Loop Closure
   - 文档: papers/2026-09-20_03_VGGT_GS_SLAM_Uncalibrated_Monocular_3DGS_SLAM.md

4. **ANASSA: An Agentic AI Orchestration Framework for Spatial Intelligence** - arXiv:2609.14824
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Agentic GIS, Multi-Agent Orchestration, Spatial Validation, Governance, Human-in-the-Loop
   - 文档: papers/2026-09-20_04_ANASSA_Agentic_AI_Orchestration_Spatial_Intelligence.md

5. **XPACE: Joint World and Action Modeling from Heterogeneous Experience** - arXiv:2609.17372
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Joint World-Action Model, Heterogeneous Experience, Video Prediction, Self-Improvement, Humanoid Robot
   - 文档: papers/2026-09-20_05_XPACE_Joint_World_Action_Modeling.md

## 2026-09-21 研究的论文（精选5篇）

1. **Astronex-World 1.0: Real-Time Interactive World Model Foundation** - arXiv:2609.20034
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model Foundation, Real-Time Interaction, PRoPE, Causal Diffusion, 5B Low-Cost Training
   - 文档: papers/2026-09-21_01_Astronex-World_Real-Time_Interactive_World_Model_Foundation.md
   - 亮点: 5B 双形态（双向教师+因果学生）世界模型基础，PRoPE 全层相机注入 + 64 维动作调制统一接口，两张 L20 跑完五阶段训练达到 13.6B-22B 模型 WBench 分数区间，预留动作序列输出接口

2. **Agile-WAM: An Agile Tactile World Action Model for Contact-Rich Robot Control** - arXiv:2609.20761
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Tactile WAM, Flow Matching, Multi-Horizon Prediction, Contact-Rich Manipulation, Low Latency
   - 文档: papers/2026-09-21_02_Agile-WAM_Agile_Tactile_World_Action_Model_Contact_Rich_Control.md
   - 亮点: 观测 latent 直接作流源的 vision-tactile-to-action 流匹配；多时域多模态预测（视觉远时域/触觉近时域）；真实任务成功率 +29.4%，推理延迟 11.9ms

3. **RawSLAM: Online HDR Gaussian SLAM from Linear Radiance** - arXiv:2609.20589
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: HDR SLAM, 3D Gaussian Splatting, Linear Radiance, Log Parameterization, Reinhard Loss
   - 文档: papers/2026-09-21_03_RawSLAM_Online_HDR_Gaussian_SLAM_from_Linear_Radiance.md
   - 亮点: 首个单曝光 16-bit 线性 HDR 在线 Gaussian SLAM；MLP-free log 颜色参数化 + Reinhard 域压缩损失架构无关可插拔 4 框架；LDR 输入误差也减半；发布 RAW+深度+IMU+OptiTrack 数据集

4. **Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning (FactoSR)** - arXiv:2609.03729
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, RLVR, Factorized Rewards, XY/ZZ/TT, GRPO, VLM
   - 文档: papers/2026-09-21_04_Unfold_The_World_FactoSR_Factorize_4D_Properties_Spatial_Reasoning.md
   - 亮点: 把 VLM 空间瓶颈诊断为投影维度失配；因子化 RL 奖励（重投影一致性/深度排序/时间可逆）+ Anchor-Transfer-Verify CoT；VSI-Bench +5.9%，通用能力保持

5. **SnapPhysics: A Physics-Aware Scene Graph from a Single View for Interactive Mixed Reality Scenes** - arXiv:2609.19815
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Physics Property Estimation, Single-View 3D Reconstruction, Scene Graph, VLM Grounding, Mixed Reality
   - 文档: papers/2026-09-21_05_SnapPhysics_Physics_Aware_Scene_Graph_Single_View_MR.md
   - 亮点: Training-free 从单图估计质量/摩擦/重心；深度锚定对齐（SAM3D+DA3）+ 物理感知场景图（支撑/接触+拓扑排序+材质传播）接地 VLM；F-Score +18.6%，mALDE −20.5%

## 2026-09-22 研究的论文（精选5篇）

1. **Adaptive World Memory 3D Foundation Model for Scalable 3D Mapping, Localization, and Rendering (AWM-3DFM)** - arXiv:2609.21502
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Foundation Model, Adaptive World Memory, 3DGS SLAM, SL(4) Optimization, Gaussian Rendering
   - 文档: papers/2026-09-22_01_AWM-3DFM_Adaptive_World_Memory_3D_Foundation_Model.md

2. **NavArena: Automated Construction of Goal-Oriented Navigation Benchmarks from 3D Gaussian Splatting Reconstructions** - arXiv:2609.04602
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Navigation Benchmark, 3DGS, Occupancy Costmap, Open-Vocabulary Semantic Grounding, Closed-Loop Evaluation
   - 文档: papers/2026-09-22_02_NavArena_Automated_Navigation_Benchmarks_from_3DGS.md

3. **3DWay: Generalizing Robot Manipulation via 3D Consistent Waypoints** - arXiv:2609.08224
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Intermediate Representation, 3D Waypoints, Multi-view Consistency, Triangulation, VLA Generalization
   - 文档: papers/2026-09-22_03_3DWay_Generalizing_Robot_Manipulation_via_3D_Consistent_Waypoints.md

4. **TTL-SR: Geometry-Aware Test-Time Learning for Quantitative Spatial Reasoning** - arXiv:2609.06004
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Test-Time Learning, Quantitative Spatial Reasoning, Geometric Consistency, VLM, Pseudo-labeling
   - 文档: papers/2026-09-22_04_TTL-SR_Geometry_Aware_Test_Time_Learning_Quantitative_Spatial_Reasoning.md

5. **WorldSculpt: Generating Compositional Worlds from Grounded Videos** - arXiv:2609.05416
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Compositional 3D Generation, Single-Object Generative Prior, Multi-view Conditioning, Canonicalization, Scene Benchmark
   - 文档: papers/2026-09-22_05_WorldSculpt_Generating_Compositional_Worlds_from_Grounded_Videos.md

## 2026-09-23 研究的论文（精选5篇）

1. **ME-VLM: A Unified VLM for Embodied Cognition and Agent Coordination** - arXiv:2609.24526
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied VLM, Agent RL, MOPD, Spatial Reasoning, Edge Deployment
   - 文档: papers/2026-09-23_01_ME-VLM_Unified_VLM_Embodied_Cognition_Agent_Coordination.md

2. **Dynamic Thermal Gaussians: Multimodal 4D Gaussian Splatting** - arXiv:2609.24531
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D Gaussian Splatting, RGB-Thermal, Multimodal Routing, Physical Field
   - 文档: papers/2026-09-23_02_Dynamic_Thermal_Gaussians_Multimodal_4D_Gaussian_Splatting.md

3. **Elevator-VIGS: Separating Elevator Motion from Robot Motion in Visual-Inertial Gaussian Splatting SLAM** - arXiv:2609.23491
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS SLAM, Transport State, Frame Conflict, Multi-Floor, VLM Ride Detection
   - 文档: papers/2026-09-23_03_Elevator-VIGS_Separating_Elevator_Motion_from_Robot_Motion_VIGS_SLAM.md

4. **OmniEcho: Spatial Audio Understanding for Embodied Agents** - arXiv:2609.23407
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Audio, FOA, Omni-Modal, Sound-Guided Navigation
   - 文档: papers/2026-09-23_04_OmniEcho_Spatial_Audio_Understanding_for_Embodied_Agents.md

5. **Spatial-Interactor: Learning Spatial Reasoning through Interaction with the Observable Physical World** - arXiv:2609.23038
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Reasoning, State Transition, Curriculum, On-Policy Distillation, LSI-108K
   - 文档: papers/2026-09-23_05_Spatial-Interactor_Learning_Spatial_Reasoning_through_Interaction.md

## 2026-09-24 研究的论文（精选5篇）

1. **φ-RIE: From Photorealistic Reconstruction to Interactive Environments** - arXiv:2609.26795
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Real2Sim, 3D Gaussian Splatting, Coupled Scene Construction, Interactive Environment, Robot Simulation
   - 文档: papers/2026-09-24_01_PhiRIE_From_Photorealistic_Reconstruction_to_Interactive_Environments.md

2. **Skytopia: Monocular Drone Navigation with Action-Conditioned Latent World Models** - arXiv:2609.26007
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Latent World Model, Drone Navigation, Action Conditioning, Flow Matching, 3DGS Simulation
   - 文档: papers/2026-09-24_02_Skytopia_Monocular_Drone_Navigation_Action_Conditioned_Latent_World_Models.md

3. **An Action Is Worth One Patch: Unified World-Action Modeling with PatchWAM** - arXiv:2609.25961
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Action-as-Patch, Joint Flow Matching, Unified Interface, Manipulation
   - 文档: papers/2026-09-24_03_PatchWAM_Unified_World_Action_Modeling_Action_as_Patch.md

4. **Metric-Bench: Exploring In-context Spatial Metric Reasoning in VLMs for Indoor Scenes** - arXiv:2609.25841
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Metric Reasoning, Spatial Benchmark, RFT, GRPO, Verifiable Reward
   - 文档: papers/2026-09-24_04_MetricBench_In_context_Spatial_Metric_Reasoning_VLM.md

5. **Bridge3D: Enabling Vision-Language-Action Models to See and Act in 3D** - arXiv:2609.24525
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, 3D Semantic Field, Spatial Cross-Attention, 3D RoPE, Layer-wise Probing
   - 文档: papers/2026-09-24_05_Bridge3D_Enabling_VLA_Models_to_See_and_Act_in_3D.md

## 2026-09-25 研究的论文（精选5篇）

1. **GaussianDS: Depth-supervised Semantic Gaussian Splatting for Scene Understanding** - arXiv:2609.27850
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Semantic 3DGS, Depth Supervision, Pseudo-Video Mask Propagation, Open-Vocabulary, Scene Understanding
   - 文档: papers/2026-09-25_01_GaussianDS_Depth_supervised_Semantic_Gaussian_Splatting_Scene_Understanding.md

2. **AWM-VLA: Aligned World Modeling for Efficient and Explainable Vision-Language-Action Policies** - arXiv:2609.27753
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Object-Centric Future Prediction, Latent Alignment, MGDA, Explainability
   - 文档: papers/2026-09-25_02_AWM-VLA_Aligned_World_Modeling_Efficient_Explainable_VLA_Policies.md

3. **Think Like a World Model, Act Like a VLA: Distilling World-Model Representations into Compact Robot Policies** - arXiv:2609.24682
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model Distillation, Feature Cache, Representation Alignment, Compact VLA, Teacher-Agnostic
   - 文档: papers/2026-09-25_03_Think_Like_a_World_Model_Act_Like_a_VLA_Distilling_WM_Reps_into_Compact_Policies.md

4. **TopoGS: Topology-Aware Anchor Feature Aggregation for Large-Scale 3D Gaussian Splatting** - arXiv:2609.27868
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Large-Scale 3DGS, Octree Anchor, LOD, Hierarchical Coupling, Containment Aggregation
   - 文档: papers/2026-09-25_04_TopoGS_Topology_Aware_Anchor_Feature_Aggregation_Large_Scale_3DGS.md

5. **TriWorldBench: A Tri-View Consistency Perspective on Embodied World Models** - arXiv:2609.26314
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model Benchmark, Tri-View Consistency, Bimanual Manipulation, Phase-Conditioned Evaluation, TWB-Score
   - 文档: papers/2026-09-25_05_TriWorldBench_Tri_View_Consistency_Perspective_on_Embodied_World_Models.md

## 2026-09-26 研究的论文（精选5篇）

1. **GPT-6-Astra Lights Up Embodied Navigation: Evaluation in Zero-Shot Vision-and-Language Navigation in Continuous Environments** - arXiv:2609.29861
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Zero-Shot VLN-CE, Foundation Model Evaluation, Monocular RGB, Test-Time Reasoning, Embodied Navigation
   - 文档: papers/2026-09-26_01_GPT-6-Astra_Zero_Shot_VLN_CE_Evaluation.md

2. **Do World Models Make Better Robots? A Survey of Evaluation Benchmarks for Predictive Embodied Intelligence** - arXiv:2609.29669
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model vs VLA, Benchmark Survey, Contrast Gap, Prediction-to-Action Bridge, Advantage-Aware Metrics
   - 文档: papers/2026-09-26_02_Do_World_Models_Make_Better_Robots_Eval_Survey.md

3. **World Action Agent: Harnessing VLMs for Robot Manipulation via World Action Rehearsal** - arXiv:2609.29964
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM Robot Pilot, Action Rehearsal, Contact Views, In-View Correction, Skill Evolution, LIBERO-Pro
   - 文档: papers/2026-09-26_03_World_Action_Agent_VLM_Robot_Manipulation_World_Action_Rehearsal.md

4. **BayesianGS-SLAM: Uncertainty-Aware Neural Rendering SLAM via Probabilistic Formulation** - arXiv:2609.24140
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS SLAM, Predictive Uncertainty, Opacity Variance, Uncertainty-Normalized Tracking, Predictive Surprise Keyframes
   - 文档: papers/2026-09-26_04_BayesianGS-SLAM_Uncertainty_Aware_Neural_Rendering_SLAM.md

5. **Seeing Is Not Measuring: Tool-Augmented Metric Spatial Reasoning for Vision-Language Models** - arXiv:2609.29073
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Tool-Augmented VLM, Metric Spatial Reasoning, ReVSI-Bench, Perception-Orchestration Decomposition, 3D Detection Tools
   - 文档: papers/2026-09-26_05_Seeing_Is_Not_Measuring_Tool_Augmented_Metric_Spatial_Reasoning.md

## 2026-09-27 研究的论文（精选5篇）

1. **Assisted Spatial Cognition Through Vision-Language Models** - arXiv:2609.12747
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 辅助导航, SLAM3R, SpatialLM, 度量接地, 数字孪生, 无障碍
   - 文档: papers/2026-09-27_01_Assisted_Spatial_Cognition_Through_VLMs.md
   - 亮点: 手机视频→公制点云→结构化3D→本地LLM 的分层流水线；"能算不要猜"原则；空间认知作为辅助技术的度量接地试金石

2. **SpatioLM: Towards General Physical Spatial Intelligence in Vision-Language Models** - arXiv:2608.01899
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM, 空间智能, 激发范式, 零初始化旁路, 伪深度监督, VSI-Bench
   - 文档: papers/2026-09-27_02_SpatioLM_General_Physical_Spatial_Intelligence.md
   - 亮点: 冻结主干+即插即用SV-Module激发隐式几何；VSI-Bench 71.6 首次破70；强底座 MD-S 83.5 断层第一；训练-推理不对称设计

3. **LightNav-0: Eliciting VLM Spatial Intelligence for Generalist Embodied Navigation** - arXiv:2608.30935
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 通用导航, 激发范式, 双通道pointing, 残差VQ动作分词, 跨本体零样本, ER mid-training
   - 文档: papers/2026-09-27_03_LightNav-0_VLM_Spatial_Intelligence_Generalist_Navigation.md
   - 亮点: 单模型统一指令跟随/ObjectNav/追踪；10/10 导航仿真环境单目SOTA；2K+场景4K+小时数据；真机跨本体零样本泛化

4. **IGGT4D: Streaming 4D Instance-Grounded Geometry Transformer** - arXiv:2607.19228
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 流式4D感知, 实例接地, 因果时空建模, 物体恒存性, InsScene4D-147K, 几何引导标注
   - 文档: papers/2026-09-27_04_IGGT4D_Streaming_4D_Instance_Grounded_Geometry_Transformer.md
   - 亮点: 位姿+几何+实例ID统一增量更新；147K场景4D实例数据集与几何引导自动标注飞轮；感知中间件定位

5. **GLAM: Training a Latent World Model over Global Spatiotemporal Memory** - arXiv:2609.14561
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型, 地图token记忆, JEPA, waypoint latent, 主动探索, ObjectNav
   - 文档: papers/2026-09-27_05_GLAM_Latent_World_Model_Global_Spatiotemporal_Memory.md
   - 亮点: 地图派世界模型开山样本；联合预测未来地图latent与导航意图；"预测记忆演化"作为原则化探索基础

## 2026-09-29 研究的论文（精选5篇）

1. **InternW0-Δ: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data** - arXiv:2609.31394
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Causal Imprint, 有向MoT, 4D蒸馏, 异构数据统一
   - 文档: papers/2026-09-29_01_InternW0Delta_World_Action_Model.md
   - 亮点: Causal Imprint训练期未来监督/推理零未来开销；20K+小时最大开源异构语料；LIBERO-Plus 92.8%、RoboTwin C2R 71.9%；RTX5090单卡152.8ms（5.11×加速）

2. **Rolling-WAM: World Action Models with Rolling Imagination** - arXiv:2609.30247
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Rolling Diffusion, 滑动窗口去噪, 计算摊销, 视频动作联合, Unitree G1
   - 文档: papers/2026-09-29_02_Rolling_WAM_Rolling_Imagination.md
   - 亮点: 滚动噪声调度不变量σ(j+1)(0)=σ(j)(1)；稳态N/W步去噪4.5×加速且保留完整视觉想象；LIBERO 98.1%、RoboTwin 93.3%；真机人形验证

3. **Towards VLA-Dreamer: Refining VLA Behavior Using World Models** - arXiv:2609.31313
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA世界模型, VLA嵌入空间, Imagination RL, 探针漂移度量, 概念论文
   - 文档: papers/2026-09-29_03_VLA_Dreamer_World_Model_Refinement.md
   - 亮点: VLA自身嵌入做世界模型训练场；单一表示三职能（策略输入/预测目标/奖励）；分割/深度探针接到预测嵌入量化想象漂移；判决性实验设计

4. **Metric-Bench: Exploring In-context Spatial Metric Reasoning in VLMs for Indoor Scenes** - arXiv:2609.25841
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 度量推理, 参照接地, 免内参, 可验证奖励RFT, ScanNet
   - 文档: papers/2026-09-29_04_Metric_Bench_Spatial_Metric_Reasoning.md
   - 亮点: 首个精确数值（非选择题）空间度量基准；三重可验证奖励（格式+指数精度+分箱接近）；超私有模型43.1%且通用不遗忘（V* +15.9%）；下游RoboSpatial +30.4%

5. **NavGen: Visual Generative Models as a Scalable Data Engine for Embodied 3D Navigation** - arXiv:2609.30770
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 生成式数据引擎, T2V导航数据, 运动再平衡, 长尾放大, UAV真机部署
   - 文档: papers/2026-09-29_05_NavGen_Generative_Navigation_Data_Engine.md
   - 亮点: 400K episodes生成数据管线（含运动对称纠偏+深度锁定风格放大10×）；多样性2.8×于最强基线、进步分+17%；47FPS推理、真机UAV零样本75%

## 2026-09-30 研究的论文（精选5篇）

1. **Spatial Grafting: Grounding 3D Features for Flow-Matching Robot Policies** - arXiv:2609.35249
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间接地接口, 空间银行, flow-matching动作专家, bank-only cross-attention, VLA/WAM通用
   - 文档: papers/2026-09-30_01_Spatial_Grafting_Grounding_3D_Features_Flow_Matching_Robot_Policies.md
   - 亮点: 冻结重建特征绑定度量+末端相对坐标，经bank-only cross-attention注入动作专家末段；一套接口通吃2 VLA+2 WAM；RoboTwin 2.0 94.0/92.4超WAM4D；B1K 5/6任务超2025冠军

2. **WM-VLM: Probing Internal World Models for Interleaved Visual-Textual Reasoning** - arXiv:2609.34826
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 内部世界模型, 交错视觉文本推理, 心理旋转, 可验证中间状态, 两阶段课程
   - 文档: papers/2026-09-30_02_WM_VLM_Internal_World_Models_Interleaved_Visual_Textual_Reasoning.md
   - 亮点: VLM内置轻量世界模型分支生成中间视觉状态，先想象后推理；2D/3D心理旋转最高+39.25个百分点；依赖性消融证明状态功能性

3. **RoGSW4RLD: Feed-Forward 4D Gaussian Lifting for Robot World Model Rollouts** - arXiv:2609.35311
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: rollout空间化, 前馈4D高斯场, 铰接几何先验, 保位移精炼, 跨视角一致性
   - 文档: papers/2026-09-30_03_RoGSW4RLD_Feed_Forward_4D_Gaussian_Lifting_Robot_World_Model_Rollouts.md
   - 亮点: 把世界模型多相机rollout前馈提升为统一可查询度量4D高斯场；DROID 256片段 PSNR+2.15dB、AbsRel-47%、位移误差-61%；Cosmos 3 rollout增益保持

4. **VCN-Bench: A Video-Contextualized Navigation Benchmark for Spatial Reasoning over Prior Visual Experience** - arXiv:2609.34687
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 先验视觉经验, 闭环空间推理, 目的地解析, 导航落差, 诊断式评测
   - 文档: papers/2026-09-30_04_VCN_Bench_Video_Contextualized_Navigation_Benchmark_Spatial_Reasoning.md
   - 亮点: Matterport3D上100k训练/1250评测、5类指令；发现巨大"解析-导航"落差——目标识别正确后导航仍频繁失败；MV-DualVLN双源基线

5. **CollisionSplatting: Collision-Aware Motion Planning in 3DGS Scenes** - arXiv:2609.35619
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS碰撞度量, 可调保守度, 图像条件奖励, MPPI/RRT, GPU加速规划
   - 文档: papers/2026-09-30_05_CollisionSplatting_Collision_Aware_Motion_Planning_3DGS.md
   - 亮点: 标准3DGS上概率启发、保守度可调的GPU碰撞度量，联合图像条件奖励实现几何+视觉统一规划；碰撞精度持平、吞吐大涨、显存大降；真机导航/操作验证

## 2026-10-01 研究的论文（精选5篇）

1. **Cache-Aware Conv3D Lowering Across Embedded World-Model Decoders** - arXiv:2609.31938
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型边缘部署, 因果Conv3D降级, 时间tap批量Conv2D, cache语义保持, Jetson Orin
   - 文档: papers/2026-10-01_01_Cache_Aware_Conv3D_Lowering_Embedded_World_Model_Decoders.md
   - 亮点: 不改模型的runtime等价变换——Conv3D占VAE解码95.95%的冗余被逐tapConv2D折叠消除；Jetson Orin上VAE解码7×、完整生成2×加速；跨Wan2.1/2.2通用，回收TensorRT绝对加速的95.55%

2. **Spatial-OPSD: Self-Improving Spatial Reasoning via Label-Free Self-Distillation** - arXiv:2609.37055
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 免标签自蒸馏, 特权空间上下文, on-policy蒸馏, 轮次递归自进化, 场景图脚手架
   - 文档: papers/2026-10-01_02_Spatial_OPSD_Self_Improving_Spatial_Reasoning_Label_Free_Self_Distillation.md
   - 亮点: 把重建工具链的几何输出变成教师的特权上下文（非答案标签），token级KL蒸馏内化空间知识；轮内冻结+轮间刷新的递归方案；4个VLM家族单轮一致提升，3轮达开源前沿

3. **Toward Comprehensive 3D Grounding: Orientation Grounding through Vision-Language Models** - arXiv:2609.33109
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 朝向接地, 6D朝向, 轴对称等价类, ReferOri数据集, 结构化span输出
   - 文档: papers/2026-10-01_03_Orientation_Grounding_VLM_ReferOri.md
   - 亮点: 首个referring朝向接地任务与718K查询ReferOri数据集（Map Anything+SAM2+SAM3D自动流水线，96%人工验证）；OG-VLM对称感知损失+sign/symmetry token；场景级超越Orient Anything

4. **NeuIDO: Neural Intrinsic Dynamics Operator for Physics-Informed 4D World Models** - arXiv:2609.24313
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 神经算子, 本构律学习, Branch-Trunk分解, 可微MPM, 零样本动力学推断
   - 文档: papers/2026-10-01_04_NeuIDO_Neural_Intrinsic_Dynamics_Operator_Physics_Informed_4D_World_Models.md
   - 亮点: 把"视频→本构函数"作为跨场景算子学习问题，结束逐场景动力学辨识；已知本构律预训练trunk+视频对齐branch两阶段；零样本新场景实时推断+少样本适配

5. **PhGS: Post-Hoc Pruning and Refinement of Single-View Feed-Forward 3D Gaussian Reconstructions** - arXiv:2609.20623
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 单视角前馈3DGS, 后验剪枝, 重要性采样, 递归精炼, backbone无关
   - 文档: papers/2026-10-01_05_PhGS_Post_Hoc_Pruning_Refinement_Single_View_Feed_Forward_3DGS.md
   - 亮点: 首个单视角前馈3DGS后验压缩管线——冻结基座+边缘/不透明度重要性剪枝+逐高斯MLP递归精炼；跨Flash3D/Niagara/SHARP通用；推理时可变保留率匹配弹性部署

## 2026-10-02 研究的论文（精选5篇）

1. **GaugeVLM: Structuring Spatial Supervision with Measured Geometric Interventions** - arXiv:2609.38285
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间偏好优化, GaugeDPO, 几何干预, 跨视角一致性, 测量margin, Constancy-Bench
   - 文档: papers/2026-10-02_01_GaugeVLM_Measured_Geometric_Interventions_Spatial_Supervision.md
   - 亮点: 把受控3D干预测得的几何误差直接作为DPO margin；物体干预（应变）+相机干预（恒定）结构化监督；恒常性证书（½最大分歧下界最大误差）；7B模型MSMU+15.0pp/QSpatial+ +18.9pp，25%偏好数据胜全量DPO

2. **Imagine3D-LLM: Teaching MLLMs to Imagine 3D Scenes Before Answering** - arXiv:2609.38177
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D想象, 高斯摘要token, 信息瓶颈, 物体分组涌现, 表征塑造, KAIST/ETH
   - 文档: papers/2026-10-02_02_Imagine3D_LLM_Teaching_MLLMs_to_Imagine_3D_Scenes.md
   - 亮点: MLLM内嵌少量摘要token解码紧凑3DGS、光度重建+蒸馏联合训练，"先想象后回答"；瓶颈诱导物体级分组涌现；只监督摘要token却重塑全模型3D感知，7项基准一致超越像素级3D注入

3. **Ego4WAM: What Matters When Scaling Egocentric Human Data for Robot Learning?** - arXiv:2609.40341
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 自我中心数据金字塔, World-Action Model, 人机对齐, 数据时长vs任务多样性, video-only世界建模, 闭环评测
   - 文档: papers/2026-10-02_03_Ego4WAM_Scaling_Egocentric_Human_Data_Robot_Learning.md
   - 亮点: 固定backbone系统性解耦人类数据扩展要素；对齐演示提升OOD泛化并降机器人数据需求；时长与多样性分轴作用于不同能力；video-only经世界建模依然有效；数据金字塔+三阶段训练协议+全闭环评测

4. **AgentSTAR: Agentic Shape Tracking and Reconstruction from Monocular Videos** - arXiv:2609.24487
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 分析-综合, VLM agent, 代码化物体模型, 渲染-比较循环, 铰接跟踪, Amazon FAR
   - 文档: papers/2026-10-02_04_AgentSTAR_Agentic_Shape_Tracking_Reconstruction_Monocular.md
   - 亮点: 自顶向下建模运动的"原因"而非"证据"——scene.py代码化几何+运动学；VLM指定搜索区域+数值优化精姿的agentic循环；ARCTIC大幅超越3D点跟踪SOTA、HOT3D超越全部刚体基线；可处理透明/严重遮挡物体

5. **EviSplat: Preserving Multi-View Evidence in 3D Gaussian Splatting for Open-Vocabulary Segmentation** - arXiv:2609.34853
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 开放词汇3D分割, 证据保留, 查询时聚合, 类别无关实例, 观测置信度, 3DGS
   - 文档: papers/2026-10-02_05_EviSplat_Multi_View_Evidence_3DGS_Open_Vocabulary_Segmentation.md
   - 亮点: 诊断"查询前合并多视角观测丢失证据"的系统性缺陷；实例内逐观测保留特征+逐高斯外观支持分布；查询时"最相关观测+局部证据+频度/明确度加权"两级打分；多数据集SOTA

## 2026-10-03 研究的论文（精选5篇）

1. **Sparse-WAM: Accelerating World Action Models via Action-Guided Sparse Imagination** - arXiv:2609.38984
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, 动作引导稀疏想象, token选择复用, 免训练加速, Pilot引擎, NJU/HKUST
   - 文档: papers/2026-10-03_01_Sparse_WAM_Action_Guided_Sparse_Imagination_World_Action_Models.md
   - 亮点: 发现动作-未来注意力时间对角对齐/热点移动/跨步稳定三大规律；帧特定核心token+共享空间锚点双通道选择；RTX 4090实测LIBERO 1.98×加速、成功率仅-0.30pp；想象正在成为空间智能核心算子的高效化关键

2. **Uruqi: Learning Spatial Cognition from Visual Experience** - arXiv:2609.39195
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间认知, 自运动追踪, 持久物体映射, motif驱动轨迹, episode耦合监督, 清华/BUPT
   - 文档: papers/2026-10-03_02_Uruqi_Learning_Spatial_Cognition_From_Visual_Experience.md
   - 亮点: 诊断GPT-5.5级模型自运动/物体映射系统性缺陷；特权几何编译为时间接地密集episode监督；11,738条motif轨迹仅合成数据即逼近GPT-6 Astra（47.73%→50.41% vs 50.08%）；外部基准零迁移+17.13%

3. **Do World Models Learn Global Understanding?** - arXiv:2609.34058
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 幺半群世界, 约束传播, 组合训练, 证明深度, grokking, Caltech
   - 文档: papers/2026-10-03_03_Do_World_Models_Learn_Global_Understanding.md
   - 亮点: "理解"=约束学习+推论传播的可判定形式化；next-state训练跨架构无法传播非平凡约束（64%错误为copy模式）；隐藏中间状态的组合训练达96%并迁移视觉(+42%)/语言(+73%)；泛化随证明深度急剧衰减可由加长路径补偿

4. **4Director: Controlling Video World Models with Rigid 3D Geometry** - arXiv:2610.02160
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频世界模型, 显式4D场景, canonical mesh, Motion Adapter, IG-IoU, Stability AI/UIUC
   - 文档: papers/2026-10-03_04_4Director_Controlling_Video_World_Models_Rigid_3D_Geometry.md
   - 亮点: 完整mesh+逐帧SE(3)消除图像平面歧义与几何不完备；深度视频锁定几何、生成器补全外观/光照/非刚性动态；RealCOD-Rigid 20,774段自动4D标注；转身揭示的表面是渲染而非重新想象——一致性由表示保证

5. **Beyond the Remembered World: Predictive 4D Belief for Persistent Navigation in Evolving Worlds** - arXiv:2609.39166
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 演化世界导航, 预测性4D信念, persistence-relocation, 可见性条件化负证据, ETA外推, 浙大/UCSD/Deeprobotics
   - 文档: papers/2026-10-03_05_Beyond_the_Remembered_World_Predictive_4D_Belief_Persistent_Navigation.md
   - 亮点: 空间记忆升级为时间索引概率信念（含unknown质量）；事件驱动predict-observe-replan滤波+动态重开；候选特定ETA外推+校准检测概率门控负证据；EvoWorld-Bench 80万任务配对时间控制+真机验证，例行模式收益最大

## 2026-10-04 研究的论文（精选5篇）

1. **Token-World: World Modeling in Vision-Language Model Token Space for Robot Manipulation** - arXiv:2610.00575
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型, VLM token空间, S-VAE紧凑压缩, flow matching DiT, 策略对齐仿真, PKU/HKUST
   - 文档: papers/2026-10-04_01_Token_World_World_Modeling_VLM_Token_Space_Robot_Manipulation.md
   - 亮点: 世界模型状态直接建在策略消费的VLM token空间，绕过RGB中间层；特征维压缩保空间布局，重构-可建模性权衡消融（d=16甜点）；闭环策略评估相关性0.794 vs Ctrl-World 0.583，仿真延迟降2-6倍

2. **MEGA: Object-Level Mesh Extraction from 3D Gaussian Splatting via Spatial Visual Distillation** - arXiv:2610.01707
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS, 物体级水密网格, 空间视觉蒸馏, 神经SDF, 高斯-网格统一表示, PKU/鹏城实验室
   - 文档: papers/2026-10-04_02_MEGA_Object_Level_Mesh_Extraction_3DGS_Spatial_Visual_Distillation.md
   - 亮点: 解决3DGS"能看不能摸"；segment-then-mesh范式：3DGS当老师216虚拟视角渲染→蒸馏神经SDF→水密坐标对齐网格；meshable方法SOTA且SVD可即插增强2DGS/PGSR；高斯管看、网格管摸的物理交互统一表示

3. **Social-WM: Safety-Aware Latent World Models for Robot Social Navigation** - arXiv:2609.40177
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 社交导航, 名义-可实现动作差异, 可实现逆动力学, 潜在世界模型, 安全信号, Lehigh
   - 文档: papers/2026-10-04_03_Social_WM_Safety_Aware_Latent_World_Models_Robot_Social_Navigation.md
   - 亮点: 把交互数据中"指令未完全执行"从噪声升为安全信号；逆动力学监督改用里程计实际运动，迫使潜在表征编码安全信息；propose-imagine-evaluate-select闭环，HM3D碰撞率近乎减半（39→21.67%），零样本迁移MP3D

4. **ChronoGraph: Functional 4D Scene Graphs with Vision-Language Models for Interaction Understanding and Grounded Planning** - arXiv:2609.39665
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D场景图, 可供性部件, Graph-as-CoT, 几何进奖励GRPO, 理解-规划统一, ETH/Berkeley/Google
   - 文档: papers/2026-10-04_04_ChronoGraph_Functional_4D_Scene_Graphs_VLM_Interaction_Understanding_Grounded_Planning.md
   - 亮点: 功能4D场景图统一交互理解与落地规划（观察转移与预期转移同构）；数据引擎自动产出15K带3D接地的QA并反作弊过滤；SFT+图奖励RL（NW对齐+3D中心高斯核奖励），9B达75.2逼近GPT-6 Astra，零样本VLM4D +6.6

5. **ASENA: Self-evolving Agents for Embodied Navigation** - arXiv:2609.39207
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 编码agent具身化, 权重固定工作区演化, 原子导航数据引擎, VLN工具化, 分层安全, NVIDIA
   - 文档: papers/2026-10-04_05_ASENA_Self_Evolving_Agents_Embodied_Navigation.md
   - 亮点: 编码agent接入真实G1：写程序/读传感器/修程序/沉淀技能，权重冻结靠工作区演化10轮72%→98%；几何验证的9类原子导航数据训练4B策略（R2R 68.7/RxR 70.2 SOTA）；揭示强编码agent本身即SOTA导航器（87-88%≈人类90%）

## 2026-10-05 研究的论文（精选5篇）

1. **KilometerVision: A New Frontier for Large-Scale Spatial Intelligence in VLMs** - arXiv:2609.39588
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 城市尺度空间智能, landmark-route-map认知范式, VPS视频地图锚定, 反捷径MCQA, VLM诊断, Google DeepMind, ECCV 2026
   - 文档: papers/2026-10-05_01_KilometerVision_Large_Scale_Spatial_Intelligence_VLM.md
   - 亮点: 首个公里级真实视频空间智能基准（235视频/288h/1000题）；VPS三遍标定把锚定成本降70倍；诊断出VLM靠2D识别+文本匹配绕过空间推理、无路径积分与认知地图——Spatial AGI能力边界的硬证据

2. **RelationVGGT: Visual Geometry Transformers for 3D Spatial Relation Segmentation** - arXiv:2610.00970
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D空间关系分割, 前馈无位姿, subject条件化逐像素关系场, DINOv2+Pi3双基础模型, VLM/LLM关系数据引擎, NeurIPS 2026
   - 文档: papers/2026-10-05_02_RelationVGGT_Visual_Geometry_Transformers_3D_Spatial_Relation_Segmentation.md
   - 亮点: 把体积式关系搜索改写为图像网格逐像素预测；target类别不给、由subject+relation推断封死语义捷径；ScanNet++实例标签+LLM自动产出多视角一致关系标注

3. **Reconstructing the Dynamic World: A Representation-Centric View of 4D Scene Reconstruction** - arXiv:2609.39960
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D重建综述, 4D NeRF/4DGS, 时间建模四分法, 逐场景优化金标准, 三轴评测(NVS/几何/效率), 102方法22数据集
   - 文档: papers/2026-10-05_03_Representation_Centric_View_4D_Scene_Reconstruction_Survey.md
   - 亮点: 覆盖最全的4D动态重建综述；统一"表征×时间建模×管线×目标"分类法；高PSNR≠正确运动的评测批判对Spatial AGI评测设计直接适用

4. **World Observer: Joint Actor-Observer Generation for Persistent World Modeling** - arXiv:2610.02162
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 持久世界模型, 观察与行动解耦, 全景observer, RoPE时间对齐跨流attention, Observer Sink, OOV世界空间指标, KAIST
   - 文档: papers/2026-10-05_04_World_Observer_Joint_Actor_Observer_Generation_Persistent_World_Modeling.md
   - 亮点: 命名并系统化世界模型四类视野外失败(frame-locked/lost/frozen/impostor)；联合生成actor+全景observer外化记忆；observer prompt可导演未见事件；OOV-D_gt/D_self/F指标

5. **UniWAM: Unified World-Action Model** - arXiv:2610.02054
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 统一世界-动作模型, MoT三专家(VLM推理+VGM生成+动作), 三源分层监督, 物理语言动作, 历史条件流匹配, 人机共训缩放律
   - 文档: papers/2026-10-05_05_UniWAM_Unified_World_Action_Model.md
   - 亮点: ~10k小时(VQA 8.3M对+人类5072h+机器人4958h)统一预训练；监督按物理一致性分层分配；未来帧噪声增强+历史初始化流匹配减少去噪步数；log-linear人机共训缩放律

## 2026-10-06 研究的论文（精选5篇）

1. **GeoLatent: Geometry-Guided Latent Structuring with Routed Optimization for 3D Reasoning** - arXiv:2610.02091
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 分解空间latent, 公共-残差几何对齐CR-GEO, 路由优化, 视觉瓶颈, 有效秩, 表征塌缩
   - 文档: papers/2026-10-06_01_GeoLatent_Geometry_Guided_Latent_Structuring_Routed_Optimization_3D_Reasoning.md
   - 亮点: 证明GeoAnchor coverage目标存在塌缩解析最优解；CR-GEO把几何有效秩1.00→3.87；bottleneck干预证明latent被真实使用(readout阻断89.1%→25.8%)；SPAR 73.0%/SPBench 72.1%均为SOTA

2. **From Reasoning Failures to Composable Video Spatial Intelligence (CROSS)** - arXiv:2610.01999
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间失败分类学, 受控诊断, 类型化几何算子, 坐标契约, 训练无关修复, SpatialClaw
   - 文档: papers/2026-10-06_02_From_Reasoning_Failures_to_Composable_Video_Spatial_Intelligence_CROSS.md
   - 亮点: 四类失败根因(感知不准/信息缺失/选错测量/参考系状态错误)解释52.5-99.1%的GT上下文失败；诊断驱动的算子库冻结后跨基准迁移(ReVSI 55.9→60.2, DSI-Bench 62.8→66.3)；"中心距vs表面距"发现极具工程价值

3. **TRACE: Privacy-Preserving Next-Best-View Selection over Distributed 3D Gaussian-Splat Maps** - arXiv:2610.00822
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 多机器人3DGS, 隐私保护NBV, 透射率/辐射聚合, 深度bin分解, SO(3)位姿梯度, 期望信息增益
   - 文档: papers/2026-10-06_03_TRACE_Privacy_Preserving_Next_Best_View_Distributed_3DGS_Maps.md
   - 亮点: 证明多机EIG耦合仅通过每射线两个统计量且可深度bin分解；消息尺寸与地图规模无关；零地图共享下达集中式EIG的97.9%(83.3%朝向差<15°)；有精确条件与误差界的可证明空间计算

4. **Are Frontier VLM Agents Ready to Be Robot Generalists? Embodied Agent Arena** - arXiv:2610.00854
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 具身评测, 五能力域, GeoProbe受控几何基准, 任务要求分层, 端点放置瓶颈, 参考系构造断层
   - 文档: papers/2026-10-06_04_Are_Frontier_VLM_Agents_Ready_To_Be_Robot_Generalists_Embodied_Agent_Arena.md
   - 亮点: 1000案例/32源/7模型统一评测；Astra估计接地强(Planning 80.3%)但操作仅41.8%——目标协调是泛化缺口；轨迹RMSE最低者追踪成功率反而不是最高,36/37失败在端点；oracle尺度对齐使深度AbsRel 0.104→0.038

5. **Spatial Strategies, Not Actions: Vector-Quantized Geodesics as Tools for LLM-Driven Agents** - arXiv:2610.00613
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 空间策略编排, 测地线测度量化, 自动技能发现, LLM工具选择, 部分可观测动态网格, 低延迟决策
   - 文档: papers/2026-10-06_05_Spatial_Strategies_Not_Actions_Vector_Quantized_Geodesics_LLM_Agents.md
   - 亮点: 魔方算法式分工——几何发现技能(250测地线→K=5原型),LLM只做识别选择；非推理配置+工具库≈CoT配置达标率而决策成本分钟级→秒级；可带符号测度量化为技能涌现留接口

## 2026-10-07 研究的论文（精选5篇）

1. **World Motion Models: Flexible Sequence Modeling of SE(3) Trajectories** - arXiv:2610.01742
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: SE(3)轨迹统一原语, per-token噪声flow matching, context token任意条件化, mask即任务, 跨具身
   - 文档: papers/2026-10-07_01_World_Motion_Models_Flexible_Sequence_Modeling_SE3_Trajectories.md
   - 亮点: NeurIPS 2026 Spotlight（Darrell/Kanazawa组）；铰接物体/人体/手物/相机/机器人统一为稀疏SE(3)轨迹token；单一网络经mask覆盖未来预测/infilling/MPC/IK/retargeting/策略学习六类任务；"mask即任务"是空间基础模型范式

2. **H-JEPA: End-to-End Learning of Hierarchical World Models for Visual Planning** - arXiv:2610.06805
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 层级JEPA, 每层独立潜在空间, 时间尺度分离, 自顶向下子目标规划, 涌现抽象
   - 文档: papers/2026-10-07_02_H_JEPA_Hierarchical_World_Models_Visual_Planning.md
   - 亮点: LeCun组对JEPA层级化的正式回答；高层自动丢弃快变量保留慢任务状态；Visual AntMaze三层18%→73%且规划计算更少；DROID真实视频层级提升离线规划保真度

3. **SpatialChain: A Benchmark for Auditing Spatial Reasoning Faithfulness in VLMs** - arXiv:2610.06413
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间推理忠实性, 场景图接地推理链, 捷径率, LLM judge校准, 符号验证数据
   - 文档: papers/2026-10-07_03_SpatialChain_Auditing_Spatial_Reasoning_Faithfulness_VLMs.md
   - 亮点: NeurIPS 2026 ESR Workshop；9个thinking-VLM中4个准确率≥79%但捷径率>39%；judge-人类一致性≈人类-人类、跨judge排名ρ=0.88；SFT使Qwen3-VL-8B +6.2pp且捷径率39%→22%

4. **EvoMem-VLA: State-Evolution Memory for Long-Horizon Robot Manipulation** - arXiv:2610.05418
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 状态演化记忆, 条件化delta tokenization, 变化即记忆, 任务自适应路由, 长时程操作
   - 文档: papers/2026-10-07_04_EvoMem_VLA_State_Evolution_Memory_Long_Horizon_Manipulation.md
   - 亮点: 证明孤立快照记忆不能告诉策略"什么变了"；有向delta token+证据关联构造演化记忆；单策略RMBench 80.7%/RoboMME 82.0%/真实83.8%全面SOTA；双路由覆盖普通与多阶段任务

5. **Mobile-4DGS: Unified Static-Dynamic Real-time Mobile Gaussian Splatting** - arXiv:2610.05289
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 移动端4DGS, 镜面能量折叠一阶SH, 二阶高斯运动, 可学习时间支撑, 深度顺序证书
   - 文档: papers/2026-10-07_05_Mobile_4DGS_Unified_Static_Dynamic_Realtime_Mobile_Gaussian_Splatting.md
   - 亮点: 移动端统一静态+动态实时高斯渲染；免形变网络纯显式4D（二阶运动+时间支撑+二值分区）；MC镜面能量折叠进一阶SH+预烘焙偏移；Depth-Order Certificate复用时间连贯性跳过排序

## 2026-10-08 研究的论文（精选5篇）

1. **M3SunAgent: Monocular 3D Spatial Understanding Agent for Metric Depth Estimation and 3D Visual Grounding** - arXiv:2610.07982
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间视觉编程, LLM任务规划, 实例级米制深度, 单目3D grounding, DSL程序, 零训练
   - 文档: papers/2026-10-08_01_M3SunAgent_Monocular_3D_Spatial_Understanding_Agent.md
   - 亮点: LLM生成DSL程序编排检测/测深/反投影/提升工具链，LLM与VLM全冻结零空间训练；实例深度δ<0.25达52.61%全场最佳，grounding mIoU 41.73%超空间训练的MonoVLM 3.62pp；证明接口正确性可补偿训练缺失

2. **Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning (FactoSR)** - arXiv:2609.03729
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 因子化奖励, XY重投影/Z深度序/T时间可逆, RLVR, GRPO, VLM空间推理, ECCV 2026
   - 文档: papers/2026-10-08_02_Unfold_The_World_Factorize_4D_Properties_Reinforcing_Spatial_Reasoning.md
   - 亮点: 把VLM空间瓶颈诊断为2D投影维度塌缩；将4D一致性分解为三个可验证几何子目标用GRPO优化；VSI-Bench +5.9%、All-Angles-Bench +4.5%且保留通用能力；奖励工程>数据工程

3. **StateFlow: Building, Evolving, and Accessing 3D World States for Previsualization** - arXiv:2608.12314
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 显式持久世界状态, 状态构建/演化/访问, 冲突感知双视图初始化, 世界记忆, 渲染反馈反思
   - 文档: papers/2026-10-08_03_StateFlow_Building_Evolving_Accessing_3D_World_States.md
   - 亮点: 主张生成式创作的缺失组件是显式持久工作状态而非更强生成器；编辑=结构化状态转移保留世界记忆避免全场景重生成；渲染反馈反思用物理校验替代VLM语义相机规划

4. **SoftNav: Injecting 3D Scene Tokens into VLMs for Embodied Navigation** - arXiv:2607.14586
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 实体级soft token, 表示间隙, 双冻结+17M参数, 1200样本蒸馏, 零样本迁移, IROS 2026
   - 文档: papers/2026-10-08_04_SoftNav_Injecting_3D_Scene_Tokens_VLMs_Embodied_Navigation.md
   - 亮点: 受控消融量化证明3D信息文本序列化有显著性能惩罚；PQ3D实体嵌入经MLP注入Qwen2.5-VL隐空间；HM3D-OVON 74.2/68.3/66.7% SR双SOTA，零样本过GOAT-Bench/SG3D并部署真实机器人

5. **DensiTok: Making Feed-Forward 3D Gaussian Splatting See More Views Than It Is Given** - arXiv:2610.07958
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 前馈3DGS, 稀疏视角, token空间证据增密, 单步flow-matching, 即插即用, 冻结骨干
   - 文档: papers/2026-10-08_05_DensiTok_FeedForward_3DGS_See_More_Views_Than_Given.md
   - 亮点: 把稀疏视角退化瓶颈定位于重建头之前的证据缺失；潜空间单步flow-matching按相机几何补全未观测视角token；增密证据而非合成像素，3骨干×2基准一致有效

## 2026-10-10 研究的论文（精选5篇）

1. **Distilling Routed 3D Privilege for Spatial Reasoning in Vision-Language Models (GPD)** - arXiv:2610.12355
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 几何特权蒸馏, 在策略自蒸馏OPSD, 问题条件化路由, 深度/语义/BEV文本线索, 错误门控GRPO, VLM空间推理
   - 文档: papers/2026-10-10_01_Distilling_Routed_3D_Privilege_Spatial_Reasoning_VLMs.md
   - 亮点: 诊断"空间错误起源于感知而非推理，答案特权纠正不了，只有场景真实几何可以"；depth/semantic/BEV按问题路由给OPSD教师做token级蒸馏，仅在错误轨迹施加；部署保持RGB-only，VSI-Bench 57.1超GRPO与answer-privileged OPSD

2. **UNITAS: A 3D-Native World Action Model for Embodied Manipulation** - arXiv:2610.12099
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D原生世界动作模型, action flow/scene flow, 共享度量坐标系, world-aligned位置嵌入, 物理时间轨迹tokenizer, 跨具身
   - 文档: papers/2026-10-10_02_UNITAS_3D_Native_World_Action_Model_Embodied_Manipulation.md
   - 亮点: 首个把观测/动作/场景动力学统一进共享度量3D坐标系的WAM；点轨迹作为人手/夹爪/场景的统一物理语言；1.7B参数RoboTwin位移误差比PointWorld低49%，LIBERO 99.8%，真机平均85%

3. **Slot3R: Set-Associative Spatial Memory for Streaming 3D Reconstruction** - arXiv:2610.12282
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 组相联空间记忆, 球面哈希寻址, 位置决定地址/内容决定合并, 置信度感知写入, 640token有界读出, training-free
   - 文档: papers/2026-10-10_03_Slot3R_Set_Associative_Spatial_Memory_Streaming_3D_Reconstruction.md
   - 亮点: 诊断Point3R"空间邻近混同状态同一"导致过早信息坍缩；同址K路槽位+特征相似度融合判据；7Scenes Acc误差降57-63%，19FPS跑通1000帧流（竞品800帧OOM）；空间记忆三准则：空间组织、地址/身份分离、存储访问解耦

4. **2DGS-Planner: Rasterization-based Path Planning in 2D Gaussian Splatting Map** - arXiv:2610.11752
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 光栅化查询接口, 多视角归因, 渲染法线离散度, 自适应路图采样, 圆柱净空场缓存, 未观测保守语义
   - 文档: papers/2026-10-10_04_2DGS_Planner_Rasterization_Path_Planning_2D_Gaussian_Splatting_Map.md
   - 亮点: "渲染好看≠基元几何对齐"，主张查询alpha合成几何而非把基元当障碍；贡献加权法线离散度免费度量结构复杂度引导采样；未观测=证据不足≠自由空间；GS地图落地机器人规划的查询接口范式

5. **DreamTrue: Action-Faithful Robot World Model with Counterfactual Post-Training** - arXiv:2610.12468
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 动作忠实世界模型, 纯RGB离线标定, SE(3)反事实动作, 具身视频奖励, RL后训练, 跨具身
   - 文档: papers/2026-10-10_05_DreamTrue_Action_Faithful_Robot_World_Model_Counterfactual_Post_Training.md
   - 亮点: "抓空但物体照样升起"的成功偏差幻觉——世界模型幻觉是因果错觉而非视觉伪影；三组对应+共面性纯RGB恢复标定(开源153K段)；缺陷标注训奖励+反事实RL后训练，交互缺陷率48.12%→6.25%；AgiBot World Challenge 2026世界模型赛道冠军

## 2026-10-12 研究的论文（精选5篇）

1. **Cross-Embodiment Robot Foundation World Models with Latent Actions (LAC-WM)** - arXiv:2610.10846
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 跨具身世界模型, 统一潜在动作空间, 逆动力学IDM, 运动解码器, 动作投影器, LoRA微调, Stanford+Meta FAIR
   - 文档: papers/2026-10-12_01_Cross_Embodiment_Robot_Foundation_World_Models_Latent_Actions.md
   - 亮点: 证明显式动作标签导致跨具身潜空间割裂且负scaling，统一潜在动作空间正scaling；灵巧操作+46.7%，LIBERO 82.4%→92.0%；UMAP可视化展示"运动解码损失焊接潜空间"；与RoboJEPA互补：统一干预表征+统一状态表征

2. **OuroWorld: Bringing Any 3D World Alive as Diverse, Endlessly Looping 3D Cinemagraphs** - arXiv:2610.12461
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D cinemagraph, 傅里叶周期形变场, looping by construction, Grounded Drift Field, mask-free, VLM动态导演, 4DGS
   - 文档: papers/2026-10-12_02_OuroWorld_Any_3DGS_Scene_Endlessly_Looping_3D_Cinemagraphs.md
   - 亮点: 五项能力全满足唯一方法(mask-free/true3D/数学循环/多样运动/光照)；循环由傅里叶参数化构造保证而非损失惩罚；锚定参考视角的drift field吸收生成不一致且推理时丢弃；39场景用户研究胜率70.8-99.0%；"结构不变量优先于软约束"的设计律

3. **LeWAM: A JEPA World Action Model with Diffusion-Steering-Based MPC** - arXiv:2610.12407
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA世界动作模型, 四模式掩码训练, rectified flow策略头, 扩散引导MPC, 噪声空间搜索, 典型集投影, SIGReg
   - 文档: papers/2026-10-12_03_LeWAM_JEPA_World_Action_Model_Diffusion_Steering_MPC.md
   - 亮点: 无重建统一WAM：前向/后向/逆动力学/策略四模式共享384维JEPA潜空间；DS-MPC把决策变量从动作空间移到策略噪声空间+球面投影，机制性杜绝"优化幻觉未来"；潜空间probe对齐更好且抗视觉干扰；"搜索必须以生成先验为边界"

4. **SpaceCast-Bench: Evaluating Predictive Spatial Reasoning in Vision-Language Models** - arXiv:2610.12402
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 预测性空间推理, observe-transform-infer, 空间状态更新, attachment图, 桥接视角, 空间基准, 几何接地管线
   - 文档: papers/2026-10-12_04_SpaceCast-Bench_Evaluating_Predictive_Spatial_Reasoning_VLMs.md
   - 亮点: 首个直接评测"未观测变换后果推断"的基准(3862题/182场景/16任务/3层级)；最佳模型58.0% vs 人类87.2%，空间特化模型近随机(迁移失败)；CoT无益、桥接视角关键、显式3D证据>生成结果图像；SFT数据引擎域内+31.7且6个域外基准一致提升

5. **World Motion Models: Flexible Sequence Modeling of SE(3) Trajectories** - arXiv:2610.01742
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: SE(3)轨迹token, any-to-any条件化, 逐token噪声水平flow-matching, 上下文token, 跨具身重定向, 低秩运动假设, Berkeley+Harvard
   - 文档: papers/2026-10-12_05_World_Motion_Models_Flexible_Sequence_Modeling_SE3_Trajectories.md
   - 亮点: "any-to-any边缘条件化=世界模型的操作型定义"；SE(3)轨迹作为4D世界统一语言(人体/手物/场景流/相机/机器人动作同语)；单网络掩码切换=策略/动力学/填充/重定向；9维三点pose参数化折叠旋转进欧氏空间；6应用全SOTA

## 2026-10-14 研究的论文（精选5篇）

1. **SpatialASM: Internalizing Active Mentalization for Spatial Reasoning** - arXiv:2610.13832
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动空间心理化, 视角规划, 视角想象, allocentric新颖视角生成, GeoP几何扰动过滤, 脚手架替换, GRPO, 上海AI Lab
   - 文档: papers/2026-10-14_01_SpatialASM_Internalizing_Active_Mentalization_for_Spatial_Reasoning.md
   - 亮点: 把"何时看哪里+那里有什么"形式化为ASM能力并用训练时NVG蒸馏进LVLM；渲染视图替换为文本caption实现"训练靠渲染、推理零渲染"；Spatial457-6d +8.7、MindCube +5.2，通用VQA回退<0.6；"空间想象可在语言token空间表达"

2. **LAPT-Scale: Scaling Embodied Policies with Latent Action Pre-Training on Human Videos** - arXiv:2610.13732
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 连续潜在动作模型, 人类视频预训练, 感知/语义/光流三重对齐, DINOv2+RAFT, 三阶段VLA训练, flow-matching动作专家, JD Joy
   - 文档: papers/2026-10-14_02_LAPT-Scale_Scaling_Embodied_Policies_Latent_Action_Pre_Training_Human_Videos.md
   - 亮点: 23.3K小时egocentric视频→连续潜在动作（d=32）；人视频1K→5K小时真机成功率63.3%→85.0%的scaling证据；统一动作专家跨潜在/机器人动作空间三阶段连续训练；"观察学习路线存在可预期scaling law"

3. **M3SunAgent: Monocular 3D Spatial Understanding Agent** - arXiv:2610.07982
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 单目3D空间理解, 空间视觉编程, LLM任务规划器, 实例级度量深度, 3D视觉定位, 焦距归一化, M3SI基准, HUST+A*STAR
   - 文档: papers/2026-10-14_03_M3SunAgent_Monocular_3D_Spatial_Understanding_Agent_Metric_Depth_3D_Visual_Grounding.md
   - 亮点: DSL程序统一实例级度量深度与单目3D grounding；多点采样+离群过滤聚合实例深度（δ<0.25达52.61%）；3D mIoU 41.73%超MonoVLM 3.62%且规划器零训练；空间agent路线与端到端VLM的正面对照

4. **SimVTA: Simulation-Grounded Video-Trajectory Alignment for Driving World Action Models** - arXiv:2610.13781
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 驾驶世界动作模型, 后训练监督缺口, 3DGS真实场景渲染, World Engine, 轨迹GRPO, 奖励+误差两阶段目标选择, 在线渲染, OpenDriveLab
   - 文档: papers/2026-10-14_04_SimVTA_Simulation_Grounded_Video_Trajectory_Alignment_Driving_World_Action_Models.md
   - 亮点: 用3DGS渲染为RL候选轨迹提供轨迹匹配未来视频，填补WAM后训练监督缺口；NAVSIM v1 PDMS +5.1（86.2→91.3）、v2 EPDMS 88.2、HUGSIM闭环HD-Score 38.8；高奖励+高误差目标选择+在线渲染保持轨迹-视频对应

5. **Rendering-Free Lookahead for Question-Guided Active Vision** - arXiv:2610.11039
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动视觉, answerability动作价值, 特权前瞻教师, 3DGS渲染目标, 两阶段价值蒸馏, LoRA, 零渲染部署, sim-to-real, 东京大学
   - 文档: papers/2026-10-14_05_Rendering_Free_Lookahead_Question_Guided_Active_Vision.md
   - 亮点: 用VLM可回答性对候选相机运动打分并蒸馏成动作价值策略；候选级价值蒸馏显著优于动作克隆（3.05 vs 2.47）且超GPT-5.1（2.81）；一步变体匹配特权渲染oracle（2.98）；迁移到真实6-DoF机械臂且部署零渲染

## 2026-10-17 研究的论文（精选5篇）

1. **DK-VLM: Geometry as Position for Spatial Reasoning in Vision-Language Models** - arXiv:2610.22356
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 双核注意力, 几何即位置, Point GTA, Camera GTA, 参考系复合监督, VSI-Bench 74.33, HIT+华为
   - 文档: papers/2026-10-17_01_DK-VLM_Geometry_as_Position_for_Spatial_Reasoning_VLMs.md
   - 亮点: 几何以第二位置编码并行进入注意力而非融合特征；语义核保留mRoPE+几何核全注意力+门控融合；RC分步转向/朝向链式目标监督参考系更新；3.86%可训练参数达VSI-Bench 74.33/ReVSI-32 58.28且通用视频理解不退化；"语义与空间可组合成多核认知架构"

2. **DepthWorld: 3D World Model for Robot Manipulation** - arXiv:2610.08780
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D世界模型, DROID-3D, 跨episode联合因子图, URDF渲染锚定, 空间潜变量平铺, SVD, 深度监督反哺RGB
   - 文档: papers/2026-10-17_02_DepthWorld_3D_World_Model_for_Robot_Manipulation.md
   - 亮点: 70K+ episodes标定3D语料（外参<0.7px@90%）；联合因子图分离共享运动学误差与场景外参噪声；潜变量平铺零修改VAE联合预测RGB+深度；同等预算深度监督提升RGB +1.48dB PSNR——"几何是外观理解的骨架"

3. **Urbex: Agentic Spatial Grounding for City-Scale 3D Scenes** - arXiv:2610.18356
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动空间搜索, 城市尺度3D grounding, 地标查询/缩放/斜视三工具, BEV坐标投影, RL搜索策略, CityRefer, 阿里DreamX
   - 文档: papers/2026-10-17_03_Urbex_Agentic_Spatial_Grounding_for_City_Scale_3D_Scenes.md
   - 亮点: grounding从候选排序重框为主动空间搜索；2D归一化坐标思考+环境负责度量投影的分工；exp(-d/τ)距离奖励解决零重叠稀疏奖励；CityRefer最佳Hit@1/IoU且快于最强排序基线、STPLS3D-Refer零样本鲁棒

4. **Make It Flow: Animating Water in 3D Gaussian Splatting Scenes** - arXiv:2610.13860
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS流体动画, 光流抬升, 3D欧拉运动场, cinemagraph对称变形, unscented transform, 实时渲染, TU Braunschweig
   - 文档: papers/2026-10-17_04_Make_It_Flow_Animating_Water_in_3D_Gaussian_Splatting_Scenes.md
   - 亮点: 无动态捕获/仿真/重训练给静态3DGS注入循环水流；多视角光流深度重投影+体素命中率精化为欧拉运动场；2D cinemagraph重述为高斯拉格朗日变形；"感知级保真与物理级保真应分层对待"

5. **SearchWorld: Spatial Value-Grounded Imagination for UAV Object Search via World Models** - arXiv:2610.09335
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: RSSM世界模型, 显式空间认知记忆, 空间价值层, 价值引导想象, 认知-行动网络替代actor-critic, UAV-ON, NUDT
   - 文档: papers/2026-10-17_05_SearchWorld_Spatial_Value_Grounded_Imagination_UAV_Object_Search_World_Models.md
   - 亮点: 三层BEV记忆（探索/障碍几何构造+价值学习解码）分类空间信息本质；标量critic升级为空间价值场"回答在哪值而非值多少"；想象足迹池化评估动作、决策时零像素解码；UAV-ON SR 23.8%/OSR 35.5%全面超已发表最佳

## 2026-10-18 研究的论文（精选5篇）

1. **Holi-Spatial 360: Generative Reconstruction from Sparse Panoramas for Spatial Rendering and Intelligence** - arXiv:2610.19502
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Spatial Data Engine, Sparse Panoramas, VLM Spatial Reasoning, Generative Reconstruction
   - 文档: papers/2026-10-18_01_Holi-Spatial_360_Sparse_Panorama_Multi_Room_3DGS.md
   - NotebookLM: [notebook_id]

2. **Demiurge: Forging Navigable 4D Worlds via Autoregressive Video Rerendering** - arXiv:2610.14685
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D World Generation, Video Rerendering, 4D Point-Cloud Memory, Autoregressive Generation, Cross-Trajectory Consistency
   - 文档: papers/2026-10-18_02_Demiurge_Navigable_4D_Worlds_Autoregressive_Video_Rerendering.md
   - NotebookLM: [notebook_id]

3. **Splat2Act: From Captured Scenes to Personalized VLA Manipulation** - arXiv:2610.13945
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Real-to-Sim-to-Real, VLA Personalization, 3DGS Digital Twin, Receptacle Discovery, Robot Manipulation
   - 文档: papers/2026-10-18_03_Splat2Act_Captured_Scenes_Personalized_VLA_Manipulation.md
   - NotebookLM: [notebook_id]

4. **Physical AI: A Survey of Models, Learning, Systems, and Open Challenges** - arXiv:2610.21171
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Physical AI Survey, Closed-Loop Interaction, World Models, VLA, Evaluation and Safety, Systems
   - 文档: papers/2026-10-18_04_Physical_AI_Survey_Models_Learning_Systems_Challenges.md
   - NotebookLM: [notebook_id]

5. **Grid or Nodes? Probing Object Memory in World Models Under Partial Observability** - arXiv:2610.18637
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model Memory, Object Permanence, Probing, Grid vs Node Memory, Partial Observability, Evaluation Methodology
   - 文档: papers/2026-10-18_05_Grid_or_Nodes_Probing_Object_Memory_World_Models.md
   - NotebookLM: [notebook_id]

## 2026-10-19 研究的论文（精选5篇）

1. **WorldRoPE: Probabilistic World-Centric Rotary Embedding for Multi-View Attention** - arXiv:2610.16337
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 位置编码, 世界系RoPE, 概率化体积高斯, 跨视图注意力, 不确定性衰减, 多视图Transformer
   - 文档: papers/2026-10-19_01_WorldRoPE_Probabilistic_World_Centric_Rotary_Embedding_Multi_View_Attention.md
   - 亮点: 把3D几何塞进RoPE标配、闭式积分零采样开销；深度不确定性驱动注意力衰减（模型"知道自己不知道"）；点支撑坍缩严格退化为标准RoPE

2. **Atomic-WAM: Execution-Grounded Atomic-Motion Reasoning for World Action Models** - arXiv:2610.20157
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, 原子运动, EG-GRPO, 执行接地, 任务欠规范, DROID自动标注
   - 文档: papers/2026-10-19_02_Atomic-WAM_Execution_Grounded_Atomic_Motion_Reasoning_WAM.md
   - 亮点: 原子运动描述弥合任务语义与动作生成鸿沟；冻结WAM、仅用执行成功率奖励RL优化推理器；real-to-sim默认/模糊指令39.6%/31.6%

3. **StateCraft: Augmenting Video World Models with Abstract-State Reasoning** - arXiv:2610.19795
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频世界模型, 抽象状态, LM+扩散, 持久记忆, 可编辑状态, 生成式界面
   - 文档: papers/2026-10-19_03_StateCraft_Video_World_Models_Abstract_State_Reasoning.md
   - 亮点: 抽象状态与视觉状态解耦根治"看不见就忘"；显式状态可编辑且生成遵循分布外编辑；3D PoC——动作改变不可见房间光照

4. **EgoJEPA: Beyond Retargeting for Dexterous Manipulation from Egocentric Videos** - arXiv:2610.20904
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 自中心视频, JEPA, 潜在动作, 具身无关, 效果感知, 轻量具身适配
   - 文档: papers/2026-10-19_04_EgoJEPA_Beyond_Retargeting_Dexterous_Manipulation_Egocentric_Videos.md
   - 亮点: 效果感知潜在动作替代规则化retargeting；三阶段解耦（人类先验/世界建模/具身适配）；3具身OOD 74% vs 65%，训练时间-47.2%

5. **LTM: Latent Transition Based In-Context Memory for Vision-Language-Action Models** - arXiv:2610.21362
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA记忆, 潜在转移, KV缓存, 延迟记忆准入, 有界上下文, π0.5
   - 文档: papers/2026-10-19_05_LTM_Latent_Transition_In_Context_Memory_VLA.md
   - 亮点: "转移即记忆"——相邻观测变化替代帧历史；零标注零外挂，200 token预算84%成功率；真机计数11.25%→82.50%

## 2026-10-20 研究的论文（精选5篇）

1. **DynThinker: Unifying Static 3D and Dynamic 4D Spatial Reasoning** - arXiv:2610.20598
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间推理, 3D/4D统一, D-EMA, 空间-动态干扰
   - 文档: papers/2026-10-20_01_DynThinker_Unifying_Static_3D_Dynamic_4D_Spatial_Reasoning.md

2. **T2-z: Test-Time Optimization of Environment Latents for Robotic World Models** - arXiv:2610.22364
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 测试时优化, 环境潜变量, 世界模型, 涌现式物理因素
   - 文档: papers/2026-10-20_02_T2-z_Test-Time_Optimization_Environment_Latents_Robotic_World_Models.md

3. **LAW: Unifying Language, Action, and World Modeling for Agentic Physical Intelligence** - arXiv:2610.23334
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM-WAM闭环, 语义子任务进度, MoTE, 长时程操作
   - 文档: papers/2026-10-20_03_LAW_Unifying_Language_action_World_Modeling_Agentic_Physical_Intelligence.md

4. **GeoThinker-F: Endogenous Predictive World Representations for Fast Spatial Intelligence** - arXiv:2610.20592
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 内生几何先验, LFP, SGT-Fusion, 推理加速3.6×
   - 文档: papers/2026-10-20_04_GeoThinker-F_Endogenous_Predictive_World_Representations_Fast_Spatial_Intelligence.md

5. **ORD-WM: Learning Object-Centric Rigid Dynamics for 3D World Modeling in Robotic Manipulation** - arXiv:2610.23156
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 物体中心, SE(3)刚体动力学, SDF-VNVAE, MPC
   - 文档: papers/2026-10-20_05_ORD-WM_Object-Centric_Rigid_Dynamics_3D_World_Modeling.md

## 2026-10-21 研究的论文（精选5篇）

1. **Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience** - arXiv:2610.26855
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 跨具身世界模型, loco-manipulation, 统一运动学接口, 10k小时人类视频, scaling定律
   - 文档: papers/2026-10-21_01_Ropedia_W0_Loco_Manipulation_World_Models_Cross_Embodiment.md
   - 亮点: 首个跨具身loci-manipulation世界基础模型；相机位姿+投影骨架统一接口；人类预训练数据单调提升机器人迁移；Xp-Teleop零样本超基线全量后训练

2. **Holi-World: Building Holistic World Intelligence from Human-Ego Experience** - arXiv:2610.26549
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界记录, 自动数据引擎, 静态3D+动态4D, grounded QA, 独立人工Bench
   - 文档: papers/2026-10-21_02_Holi-World_Holistic_World_Intelligence_Human_Ego_Experience.md
   - 亮点: 零标注ego视频→~80K可溯源QA；4B有据训练78.02 F1超零样本27B；ScanNet AP50 4.6×最强基线；身份持久性工程化

3. **SpatialScout: Can VLM Agents Actively Explore and Map 3D Scenes?** - arXiv:2610.26659
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动探索, 3D建图评测, 空间智能基准, 几何工具使用, 行为诊断
   - 文档: papers/2026-10-21_03_SpatialScout_VLM_Agents_Actively_Explore_Map_3D_Scenes.md
   - 亮点: 首个主动物体级3D建图基准；最强模型IoU仅41.71%、精确匹配3.25%；三角化质量决定7cm vs 68cm；失败模式taxonomy即研发路线图

4. **Fréchet Forcing: Training Long-Horizon Streaming World Models from Short Clips** - arXiv:2610.25666
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 长时程世界模型, Fréchet距离监督, 免教师蒸馏, 生成锚定, 漂移治理
   - 文档: papers/2026-10-21_04_Frechet_Forcing_Long_Horizon_Streaming_World_Models_Short_Clips.md
   - 亮点: 36 GPU小时把稳定rollout从253帧拉到4000+帧（16×）；DROID末段FVD降25×；四失败模式分类学+诊断探针方法论

5. **Anvil: Scaling Embodied Spatial Intelligence through Knowledge Recirculation** - arXiv:2610.21882
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 知识再循环, Ground-Relation-Act接口, 多教师蒸馏, 数据飞轮, 链式监督
   - 文档: papers/2026-10-21_05_Anvil_Scaling_Embodied_Spatial_Intelligence_Knowledge_Recirculation.md
   - 亮点: 5.8M源接地记录+11形式统一接口；语义首发错误路由蒸馏（VQA保持99.83%）；命名反馈修复10.09×；链式监督69.86% vs 原子44.68%证明组合必须链式训练

## 2026-10-22 研究的论文（精选5篇）

1. **BetaMem: Learning to Remember a Changing World for Embodied Agents** - arXiv:2610.26554
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 六层长期记忆, 双层写契约, 教师验证RL, 失败驱动自改进, 预算化遗忘
   - 文档: papers/2026-10-22_01_BetaMem_Learning_to_Remember_a_Changing_World_for_Embodied_Agents.md
   - 亮点: 记忆写入契约通过率50.9%→86.2%且token省47.3%；错误复发率成为一等指标(24.9%)；9B开源底座四记忆基准同尺寸登顶；记忆写入质量首次可训练

2. **DialogMem: Evaluating Dialogue-Grounded Embodied Memory in 3D Environments** - arXiv:2610.24767
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 对话接地记忆, 实例级导航, 三段诊断框架, oracle对照, 对象级条目
   - 文档: papers/2026-10-22_02_DialogMem_Evaluating_Dialogue_Grounded_Embodied_Memory_in_3D_Environments.md
   - 亮点: 首个对话作为具身记忆一等信息源的基准(142ep/14K QA/12K导航)；"QA涨导航不涨"确立记忆可行动性标准；三大瓶颈定位：接地/检索/定位

3. **CoWorld Reasoner: Agentic Multimodal Reasoning with the Evolving Video World Model-Driven Harness** - arXiv:2610.21910
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频世界模型工具化, 想象决策链, Harness协同进化, 权重冻结, 空间Agent
   - 文档: papers/2026-10-22_03_CoWorld_Reasoner_Agentic_Multimodal_Reasoning_Evolving_Video_World_Model.md
   - 亮点: 世界模型从流水线组件升级为Agent想象引擎；权重全冻结仅进化工具/技能/代码；七基准全正收益(MMSI+11.8%/ERQA+13.0%)；"脚手架即能力"范式

4. **MJev-Spatial: System One Spatial Intelligence via Native Attention Matching** - arXiv:2610.22276
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 判别式读出, 预训练QK匹配, 空间System1, 级联码本, 12基准SOTA
   - 文档: papers/2026-10-22_04_MJev-Spatial_System_One_Spatial_Intelligence_Native_Attention_Matching.md
   - 亮点: 零新参数用骨干Q/K投影做候选打分；12空间基准总分65.64%第一、12/12胜底座、2.5-5.6×加速；12.3M QA训练产线+吞吐30.8%；空间智能快档最强基线

5. **From Views to Worlds: Active Exploration over 3D Worlds for Vision-Language Models** - arXiv:2610.24676
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动世界中心推理, 显式3D世界, 双接口, RL探索策略, training-free
   - 文档: papers/2026-10-22_05_From_Views_to_Worlds_Active_Exploration_3D_Worlds_VLM.md
   - 亮点: passive view-centric→active world-centric范式升级；视觉+语言双接口零改造复用VLM；training-free即跨档提升、RL探索达SOTA；补全三级主动性工具箱

## 2026-10-23 研究的论文（精选5篇）

1. **Geospatial Vector Geometry as a Native Spatial Modality for Vision-Language Models (GeoVec-VLM)** - arXiv:2610.16769
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 原生空间模态, 矢量几何, RoPE_2D, 几何一致性, 地理尺度推理
   - 文档: papers/2026-10-23_01_GeoVec-VLM_Geospatial_Vector_Geometry_Native_Spatial_Modality.md
   - NotebookLM: N/A

2. **DeSpatial: The Devil of Agentic Spatial Reasoning Lies in 3D Itself** - arXiv:2610.20990
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: oracle实验, 3D感知瓶颈, 实例融合, 同帧排斥, VSI-Bench 98.23%
   - 文档: papers/2026-10-23_02_DeSpatial_Devil_of_Agentic_Spatial_Reasoning_Lies_in_3D_Itself.md
   - NotebookLM: N/A

3. **GeoMem-VLA: Internalizing 3D Scene Understanding into Temporal Memory for VLA Models** - arXiv:2610.29866
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 几何内化, GeoPlan token, VGGT教师, 情节记忆, 事件感知压缩
   - 文档: papers/2026-10-23_03_GeoMem-VLA_Internalizing_3D_Scene_Understanding_into_Temporal_Memory.md
   - NotebookLM: N/A

4. **SpatialBrain: Spatial Intelligence Growing from Experience** - arXiv:2610.29317
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 证据/经验分离, 技能库, 任务签名, 无标签自演化, 资源决策
   - 文档: papers/2026-10-23_04_SpatialBrain_Spatial_Intelligence_Growing_from_Experience.md
   - NotebookLM: N/A

5. **Rethinking Video Autoencoders for Interactive World Models (CADRE)** - arXiv:2610.30129
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 压缩设计空间, 动作延迟, ARR, 渐进自蒸馏, 域依赖压缩策略
   - 文档: papers/2026-10-23_05_Rethinking_Video_Autoencoders_for_Interactive_World_Models_CADRE.md
   - NotebookLM: N/A

## 2026-10-24 研究的论文（精选5篇）

1. **Think-Capture: Active 3D Geometry Acquisition for Spatial Reasoning in Vision-Language Models** - arXiv:2610.29232
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 查询条件式3D获取, 符号化3D状态, 分层GRPO, 工具容错, 分歧挖掘
   - 文档: papers/2026-10-24_01_Think-Capture_Active_3D_Geometry_Acquisition_Spatial_Reasoning_VLM.md
   - NotebookLM: N/A
   - 亮点: Reason-then-Act主动感知范式；符号化物体流+相机流仅100 token（压缩51%）；负样本(工具误导)奖励+2训练元认知容错；MindCube-Tiny 54.4%(+21.5)，24GB真机部署

2. **AEON: Unifying Video and 3D World Models** - arXiv:2610.28631
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4DGS世界表示, 域适配器, 视频DiT蒸馏, 4DRM四头解码, 持久4D环境
   - 文档: papers/2026-10-24_02_AEON_Unifying_Video_and_3D_World_Models.md
   - NotebookLM: N/A
   - 亮点: 4DGS统一视频/3D世界模型两范式；域适配器把Wan2.2生成潜空间直通翻译为4D重建潜空间；文本/单图→持久4D世界，可渲染/可编辑/可仿真；四头解耦+深度锚定免SfM

3. **RecallGS: Geometry-Grounded Recall for Online Semantic Gaussian Splatting** - arXiv:2610.31293
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 情景记忆, 非参数化先验, 渲染责任接地, 记忆路由, training-free
   - 文档: papers/2026-10-24_03_RecallGS_Geometry_Grounded_Recall_Online_Semantic_Gaussian_Splatting.md
   - NotebookLM: N/A
   - 亮点: 观测历史作为免训练几何-语义先验；recall-ground-fuse记忆路由管线；alpha-compositing权重双重复用（验证+融合）；ScanNet/ScanNet++强分割@2.48FPS零附加训练

4. **R4DGS: Referring Segmentation in 4D Gaussian Splatting (ReferGaussian)** - arXiv:2610.30326
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D指代接地, EntityBank, 时变查询, 零目标拒绝, 免训练实体化
   - 文档: papers/2026-10-24_04_R4DGS_Referring_Segmentation_in_4D_Gaussian_Splatting.md
   - NotebookLM: N/A
   - 亮点: 定义R4DGS新任务（时变/多目标/零目标）+首个基准R4D-Bench-QA(12场景89查询)；EntityBank把动态高斯重组为语言可寻址实体；MLLM约束分解+显式约束求解，ACM MM 2026

5. **AirPlayground: Benchmarking Aerial Navigation across Diverse Reconstructed Environments** - arXiv:2610.29699
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 可执行3DGS世界, 分层几何栈, 自动专家采集, 跨策略API, 空间泛化扩展律
   - 文档: papers/2026-10-24_05_AirPlayground_Benchmarking_Aerial_Navigation_Diverse_Reconstructed_Environments.md
   - NotebookLM: N/A
   - 亮点: 94可执行3DGS场景+94K闭环演示(50Hz/46.5M样本)；2D规划栅格+3D净空场分层几何；离线精度≠闭环表现的系统证据；ACT场景5→70未见成功率16.8%→29.4%

## 2026-10-25 研究的论文（精选5篇）

1. **SpatialBrain: Spatial Intelligence Growing from Experience** - arXiv:2610.29317
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间经验自演化, 3DFusionMemory, 技能库, 元认知路由, 无标签测试时自适应
   - 文档: papers/2026-10-25_01_SpatialBrain_Spatial_Intelligence_Growing_from_Experience.md
   - NotebookLM: N/A
   - 亮点: 证据/计算/经验三层解耦；权重固定下5基准4升（平均67.5→72.6，MindCube+20.4）；经验不含答案与坐标，块间合并防泄漏；超所有agentic框架与训练式空间模型

2. **From Views to Worlds: Active Exploration over 3D Worlds for VLMs (V2W)** - arXiv:2610.24676
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动探索, VLM兼容3D世界, 视觉/语言双接口, 探索策略RL, world-centric推理
   - 文档: papers/2026-10-25_02_From_Views_to_Worlds_Active_Exploration_3D_Worlds_VLM.md
   - NotebookLM: N/A
   - 亮点: view-centric→world-centric概念升级；重建3D世界+双接口training-free提升VLM；小模型探索低效→SFT+RL训练探索策略；MindCube-Tiny超GPT-4o 48.5点

3. **CoWorld Reasoner: Agentic Multimodal Reasoning with the Evolving Video World Model-Driven Harness** - arXiv:2610.21910
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频世界模型即想象引擎, 视觉想象元认知, 工具/技能/代码协同演化, 反事实生成, VLM-VWM分工
   - 文档: papers/2026-10-25_03_CoWorld_Reasoner_Agentic_Multimodal_Reasoning_Video_World_Model.md
   - NotebookLM: N/A
   - 亮点: VWM多操作工具化（新视角/未来帧/反事实）统一想象引擎；是否想象/想象什么的元认知技能；权重固定harness协同演化；7基准全面超越，MMSI+11.8%/ERQA+13.0%

4. **DynThinker: Unifying Static 3D and Dynamic 4D Spatial Reasoning** - arXiv:2610.20598
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间-动态干扰, D-EMA分组参数守恒, 语义门控先验融合, 单模型3D+4D统一, 能力保持
   - 文档: papers/2026-10-25_04_DynThinker_Unifying_Static_3D_Dynamic_4D_Spatial_Reasoning.md
   - NotebookLM: N/A
   - 亮点: 首次系统诊断3D后训练损害动态4D能力（敏感区=晚层MLP）；D-EMA分组时域EMA解耦保持与增强；SDF双先验流门控融合；10指标平均60.5超GPT-5.6 Sol，开源SOTA

5. **SkeLAM: Skeleton-Grounded Latent Action Model for Robot World Models** - arXiv:2610.31474
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 骨架接地潜在动作, 运动学/残差分解, 跨模态交换重建, 分支dropout因果性, 动作可控世界模型
   - 文档: papers/2026-10-25_05_SkeLAM_Skeleton_Grounded_Latent_Action_Model_Robot_World_Models.md
   - NotebookLM: N/A
   - 亮点: 潜在动作分解为骨架接地运动学+残差场景响应；DROID上ADE-19.5%/LPIPS-11.1% vs DreamDojo；预测成功率≈真机执行；零样本人→机器人运动迁移

---

## 2026-10-26 研究的论文（精选5篇）

1. **GeoThinker-F: Endogenous Predictive World Representations for Fast Spatial Intelligence** - arXiv:2610.20592
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 内生预测世界表征, 潜在帧预测LFP, SGT融合, 教师内化, 推理加速
   - 文档: papers/2026-10-26_01_GeoThinker-F_Endogenous_Predictive_World_Representations_Fast_Spatial_Intelligence.md
   - NotebookLM: N/A
   - 亮点: 把外部3D几何编码器从推理时移除，MLLM中间层LFP头从因果隐状态内生预测几何+未来语义表征；3.6×加速（1.45s→0.40s）性能无损（VSI-Bench 70.4）；空间智能"内化转向"代表作

2. **SpatialScout: Can VLM Agents Actively Explore and Map 3D Scenes?** - arXiv:2610.26659
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动探索建图, 物体级度量地图, 跨视图关联, 持久身份, 空间基准
   - 文档: papers/2026-10-26_02_SpatialScout_Can_VLM_Agents_Actively_Explore_and_Map_3D_Scenes.md
   - NotebookLM: N/A
   - 亮点: 首个主动物体级3D建图基准（80场景/3140目标/等价组防作弊）；最强Claude Opus 5.5仅41.71%重叠、3.25%达IoU>0.9；揭示被动QA高分与主动建构能力的数量级鸿沟

3. **Agentic World Action Models (AW-0)** - arXiv:2610.30136
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 代码第三模态, 混合Transformer联合去噪, 技能库自动蒸馏, 预测接地规划, 混合执行仲裁
   - 文档: papers/2026-10-26_03_Agentic_World_Action_Models_AW-0.md
   - NotebookLM: N/A
   - 亮点: 代码/视频/动作三流在MoT中联合去噪，代码双角色（WAM规划结构+可复用技能程序）；LLM代理自动标注3000h机器人+人类视频蒸馏50技能库；RoboTwin 2.0与真机双臂超VLA/WAM基线

4. **Anvil: Scaling Embodied Spatial Intelligence through Knowledge Recirculation** - arXiv:2610.21882
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 知识再循环, Ground-Relation-Act本体, 跨形式校验数据飞轮, 首错路由蒸馏, 错误传播评测
   - 文档: papers/2026-10-26_04_Anvil_Scaling_Embodied_Spatial_Intelligence_through_Knowledge_Recirculation.md
   - NotebookLM: N/A
   - 亮点: 11形式统一接口+三重准入校验的5.8M空间数据飞轮；语义首错路由多教师蒸馏精准命中失败阶段；学生协助验证但保留证据裁决权；7基准平均超Qwen3.5-9B 9.29点

5. **PanoGraphGS: Unifying Panoptic Segmentation and Hierarchical 3D Scene Graphs with Gaussian Splatting** - arXiv:2610.27696
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 全景3D高斯, 层次场景图, 持久实例身份, 匈牙利关联, 免深度纯RGB
   - 文档: papers/2026-10-26_05_PanoGraphGS_Unifying_Panoptic_Segmentation_and_Hierarchical_3D_Scene_Graphs.md
   - NotebookLM: N/A
   - 亮点: 首个端到端统一全景3DGS与floor-room-stuff-object四级场景图；SAM3伪标签匈牙利关联到持久身份；纯RGB免深度免训练恢复层级；物体节点精度超最强基线50+点，附NaviGS数据集

## 2026-10-27 研究的论文（精选5篇）

1. **Same Space or Not: Benchmarking Spatial Intelligence Through Cross-View Contradictions** - arXiv:2610.23959
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 跨视角矛盾归因, 场景状态一致性, 空间基准, True solve评估, 有效性约束发现
   - 文档: papers/2026-10-27_01_same_space_or_not.md
   - NotebookLM: N/A
   - 亮点: 1000题四视角找"入侵者"+证据解释；人类83.3% vs 最强VLM 39.7%（True solve仅34.9%）；GT相机信息是最有效干预（61%）；rationale监督微调21.89%→41.79%

2. **AutoPhyX: Automatic Text-Condition Physics Property Generation** - arXiv:2610.29517
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 文本条件物理属性, 体素参数场, 跨模态调制, FiLM, FEM/MPM仿真
   - 文档: papers/2026-10-27_02_autophyx.md
   - NotebookLM: N/A
   - 亮点: 首个文本条件前馈3D物理属性预测（E/ν/ρ）；OpenCLIP对齐+FiLM调制解视觉歧义；Text2PhyX 1700资产×8标注；PSNR 23.42→26.01、ABO-500 ADE降20%；兼容mesh/点云/3DGS/NeRF

3. **Reflect After Failure: Brain-Inspired Self-Evolving Agents for Embodied Spatial Intelligence (HiMeco)** - arXiv:2610.20312
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 失败归因, 元认知监控, 海马体记忆巩固, PEP诊断, 证据契约, 参数冻结自演化
   - 文档: papers/2026-10-27_03_himeco_reflect_after_failure.md
   - NotebookLM: N/A
   - 亮点: 感知/探索/规划三维失败诊断+证据契约过滤"蒙对"经验；策略库+参数化技能库轮次间演化；VLM全程冻结；ESI-Bench SOTA、EmbSpatial +3.94pp

4. **DRILL: Training World Models to Improve Policies, Not Predict Pixels** - arXiv:2610.30814
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型目标错配, 双层优化, 元梯度, GRPO, 访问率优势加权, PUR诊断
   - 文档: papers/2026-10-27_04_drill_world_models.md
   - NotebookLM: N/A
   - 亮点: 像素MSE与策略改进方向实质错配（+17% MSE换+13.1点成功率）；DRILL-VWI闭式替代=DRILL-IMG元梯度一阶近似；5仿真器×2 VLA骨干验证；与RLVR预训练互补再+3.2；NeurIPS 2026

5. **Thinker-WM: A Unified World Model with Shared Multimodal Representations for Embodied Intelligence** - arXiv:2610.18447
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 表征级多模态统一, Unified Dynamics Transformer, 深度原生模态, 世界-动作模型, 跨具身动作统一
   - 文档: papers/2026-10-27_05_thinker_wm.md
   - NotebookLM: N/A
   - 亮点: RGB+度量深度+动作在UDT共享表示内联合演化；同一参数化支持6种功能；Motion Probe证明冻结视觉表示含可恢复运动信息；31K小时数据（20K自中心+10K真机+1K仿真）；EWMBench/WorldOlympiad/WorldArena三榜第一

## 2026-10-29 研究的论文（精选5篇）

1. **DepthWorld: 3D World Model for Robot Manipulation** - arXiv:2610.08780
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: DROID-3D标定, 跨episode联合因子图, 手眼/关节偏置池化, SVD世界模型, spatial latent tiling, 机器人系点图监督, Stanford
   - 文档: papers/2026-10-29_01_depthworld_3d_world_model_robot_manipulation.md
   - 亮点: 7万+episode标定流水线使重投影误差比PointWorld基线好23×（外参4.9mm/0.39°）；零架构侵入的RGB+depth latent平铺（仅扩位置编码保留SVD先验）；深度监督同预算反哺RGB +1.48dB——几何与外观是互补目标

2. **SG²SLAM: Spatial Geometry-Informed 3DGS SLAM for Monocular Outdoor Navigation** - arXiv:2610.36312
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 流式空间几何先验, chunk级米制尺度锚定, 射线条件化高斯核, Schur补条件统计, 有界衰减不透明度, Sim(3)全局融合, Skoltech+中科院计算所+清华苏研院
   - 文档: papers/2026-10-29_02_sg2slam_spatial_geometry_informed_3dgs_slam_monocular_outdoor.md
   - 亮点: 用块级3D-3D关联替代逐帧2D-3D关联打破级联漂移（消融ATE 2.65→1.49m）；高斯原语加视线条件子空间机制性消除掠射角漂浮原语（PSNR 22.12→23.41）；KITTI 11序列平均ATE 6.24m/PSNR 22.70dB全面第一

3. **WorldSimProbe: Diagnosing Simulator Faithfulness in Action-Conditioned World Models** - arXiv:2608.09298
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 可观察仿真器契约, 动作实现-交互响应双链一致性, RMFA光流对齐, 接触幻觉诊断, 8交互原语, VLM裁判效度验证, 北大+EvoPhys+京东
   - 文档: papers/2026-10-29_03_worldsimprobe_diagnosing_simulator_faithfulness_acwm.md
   - 亮点: 5套件18,000实例体检6个ACWM：响应衰减普遍、假接触最难（38.6）、shake原语近乎缺失（0-1.2）；VLM/IDM评测OOD下效度崩塌（ρ=0.45/0.28）vs RMFA 0.75；诊断排序与下游OOD策略成功率闭环一致（53/34/21%）

4. **CL4D: Contrastive Language–4D Pretraining for Vision-Language Reasoning in Dynamic Scenes** - arXiv:2608.18734 (ECCV 2026)
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 首个4D对比预训练, 动态点云流, 帧特征伪图像ViT时序编码, 对称InfoNCE, 4DVLM, DynAction4D, Moratuwa+SMART/MIT+A*STAR
   - 文档: papers/2026-10-29_04_cl4d_contrastive_language_4d_pretraining.md
   - 亮点: 语言对齐4D基础编码器填补"几何×时间"空白象限（检索R@1超先前~16.75%）；4DVLM不用图像/视频直接吃4D点云，BLEU超Gemini/GPT-5（即使多视角渲染）；点云统一表征覆盖人/物/机械臂（RH20T验证）

5. **SpatioLM: Towards General Physical Spatial Intelligence in VLMs** - arXiv:2608.01899 (ICML 2026)
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 冻结VLM+旁路SV-Module, 中间层token激发, ControlNet式零投影注入, 帧内/全局交替注意力, 伪深度+射线图双重DPT监督, VSI-Bench首破70, 小米EV+同济
   - 文档: papers/2026-10-29_05_spatiolm_general_physical_spatial_intelligence_vlm.md
   - 亮点: 6×50M旁路模块激发VLM内在空间知识（无3D输入无外挂编码器）；VSI-Bench 71.6首破70且通用能力零损（对照Spatial-MLLM跌8-25%）；LIBERO 79.2→96.3，2B参数无机器人预训练超π0

## 2026-10-28 研究的论文（精选5篇）

1. **Robot-Aligned 3D Gaussian Splatting for Precise Reaching with Wrist-Camera VLA Policies (PrecisionReach-GS)** - arXiv:2610.35626
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS世界模型, VLA数据生成, 腕部相机精确触及, 子目标距离验证器, 电子废料拆解
   - 文档: papers/2026-10-28_01_robot_aligned_3dgs_precise_reaching.md
   - NotebookLM: N/A
   - 亮点: 机器人对齐3DGS世界模型自动合成腕部视角训练数据+指令条件触及验证器；模拟80%精确触及率（基线5%）；拆解场景13.3→100%触及、56→97%指令遵从；静态世界假设与仿真域差距为主要局限

2. **SG-Splat: Pose-Free 3D Gaussian Splatting under Pose Uncertainty** - arXiv:2610.35361
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 混合位姿训练, 双路径高斯配准, 位姿不确定性, 鲁棒优化, 轨迹误差缓解
   - 文档: papers/2026-10-28_02_sg_splat_pose_free_3dgs.md
   - NotebookLM: N/A
   - 亮点: PKU团队；合成位姿扰动+真实位姿混合训练对位姿噪声免疫；双路径（直接预测+梯度配准）高斯精调；FGPR+RGC两阶段鲁棒优化显著超基线；直面"位姿误差污染3DGS"的核心痛点

3. **SceneAgent: An Agentic Pipeline for Converting Real-World 3D/4D Captures into Simulation Environments** - arXiv:2610.34745
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 真实到仿真, 智能体转换管线, 仿真器渲染审查, 假设驱动修复, 任务性验证
   - 文档: papers/2026-10-28_03_sceneagent_agentic_real_to_sim.md
   - NotebookLM: N/A
   - 亮点: Harvard团队；LLM智能体协调生成-审查循环，8隔离视图仿真器渲染对比+任务性验证（目标条件导航成功率）；60.75% F1@1cm vs SimFoundry 6.9%；验证器独立审查者设计防"自己改自己改错"

4. **TrySee: Modular Perception-Enhanced VLM Grounding for Closed-Loop Robot Task Planning in Specialized Domains** - arXiv:2610.35687
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM任务规划, 视觉预处理模块, 共享词汇表, 动态预处理选择, 规划-验证分离, brownfield部署
   - 文档: papers/2026-10-28_04_trysee_vlm_grounding_task_planning.md
   - NotebookLM: N/A
   - 亮点: FZI/KIT；三函数视觉接口（find_objects/mask_objects/generate_pose）零VLM微调；规划准确率3.6%→83.6%、验证50.2%→91.2%、Overall 0→67.3%；掩码远胜语言描述（83.6% vs 20%）；181样本YOLOv9+SAM2零训练；真实UR10e电子废料拆解部署

5. **Dream to Assist: Intent-Conditioned World Models for Shared Vehicle Control (Dream2Assist)** - arXiv:2610.34650
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 意图条件世界模型, RSSM, 共享车辆控制, 虚构共同博弈, sim-to-real-human gap, CBF安全层
   - 文档: papers/2026-10-28_05_dream2assist_intent_world_model_shared_control.md
   - NotebookLM: N/A
   - 亮点: TRI+MIT；意图预测头嵌入RSSM+意图条件专家对齐奖励+L1-L2稀疏干预；双盲A/B意图条件化+52%扭矩对齐、碰撞率7.7%→2.7%；弯道失败根因=FCP模拟人类过于可重复（20%真实数据+平滑+奖励重构修复）；三阶段策略下选漏斗（1000→1）；GRIP实车零重训练迁移；"客观对齐≠主观偏好"评估警钟

## 2026-10-30 研究的论文（精选5篇）

1. **Robot-Aligned 3D Gaussian Splatting for Precise Reaching with Wrist-Camera VLA Policies (PrecisionReach-GS)** - arXiv:2610.35626
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 机器人对齐3DGS世界模型, 腕部相机视角合成, VLA训练数据引擎, 指令条件触及验证器, 无物理仿真无网格, π0.5, 电子废料拆解
   - 文档: papers/2026-10-30_01_robot_aligned_3dgs_wrist_camera_vla_precise_reaching.md
   - 亮点: 3DGS数据引擎自动合成腕部视角训练数据（绕开真机演示瓶颈）；π0.5精确触及80% vs 遥操作数据58.7%；state-masking消融证明指令条件关键；拆解场景触及率13.3→100%、指令遵从56→97%

2. **SceneAgent: An Agentic Pipeline for Converting Real-World 3D/4D Captures into Simulation Environments** - arXiv:2610.34745
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 真实到仿真智能体管线, 生成-审查循环, 仿真器渲染独立审查, 任务性验证(导航成功率), MPM/FLIP物理求解器选择, Harvard
   - 文档: papers/2026-10-30_02_sceneagent_agentic_pipeline_3d_4d_captures_simulation.md
   - 亮点: LLM多智能体真实扫描→可交互仿真；GraspClutter6D F1@1cm 9.51→60.75%（SimFoundry 6.9%）；4D IoU 0.86→99.09%；sim-only训练π0.5实机88%成功率；"验证器即质量上限"方法论

3. **LingGS: Decoupling Feed-forward Geometry Prediction and Camera Tracking in Gaussian SLAM** - arXiv:2610.36853
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 冻结流式3D模型, 虚拟RGB-D传感器, ORB-SLAM3式几何位姿求解, 直接深度残差IRLS(ε=0.05), Laplacian引导高斯插入, 逆深度损失, 近实时7FPS
   - 文档: papers/2026-10-30_03_linggs_decoupling_feedforward_geometry_prediction_camera_tracking_gaussian_slam.md
   - 亮点: 前馈点云流+经典几何求解的免训练SLAM范式；4数据集PSNR全面第一且ATE同步领先；"学习管几何先验、几何管位姿"的接口化设计；开放世界在线空间记忆的现实路径

4. **GaussianSpline: Adaptive Bézier Splines for Highly Dynamic 4D Gaussian Splatting** - arXiv:2610.35224
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 非均匀分段三次Bézier轨迹, 可学习时间分割(softmax单调), 反射式G¹连续性(可学习λ), 每高斯独立轨迹, 无辅助网络, Ben-Gurion
   - 文档: papers/2026-10-30_04_gaussianspline_adaptive_bezier_splines_highly_dynamic_4d_gaussian_splatting.md
   - 亮点: 时间容量按动态性自适应分配；flames PSNR +3.46dB全场最佳；消融证明K=2非均匀>K=4均匀（自适应分段>样条阶数）；自建碰撞合成场景+逐帧几何真值；静态区域零时间成本

5. **DynThinker: Unifying Static 3D and Dynamic 4D Spatial Reasoning** - arXiv:2610.20598
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间-动态干扰诊断(深层MLP敏感), D-EMA参数组差异化EMA, SDF双流语义门控先验注入, VDPM动态几何编码器, 零token注入, 中山大学+NTU
   - 文档: papers/2026-10-30_05_dynthinker_unifying_static_3d_dynamic_4d_spatial_reasoning.md
   - 亮点: 9基准10指标AVG 60.5超GPT-5.6 Sol(59.5)；ReVSI 56.0/DSR 67.2/DSI 51.2&40.1四项开源SOTA；checkpoint插值+参数组还原定位干扰参数区；"能力保持"成为空间后训练一等公民问题

## 2026-10-31 研究的论文（精选5篇）

1. **L3G-World: Real-Time Infinite World Generation with Latent 3D Gaussian Memory** - arXiv:2610.40614
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 潜在3D高斯记忆, O(S)记忆缩放, VAE潜特征直通渲染, spawn+残差refinement, 少步蒸馏DiT, 实时9.02FPS, KAIST
   - 文档: papers/2026-10-31_01_l3g_world_latent_3d_gaussian_memory_realtime_infinite_world.md
   - 亮点: 世界模型记忆按场景范围而非生成时长缩放（7.4GiB vs 基线11.7-66.7GiB）；每高斯携带VAE潜特征直接splatting到DiT潜空间（359×渲染加速）；前馈残差更新实现优化式修正能力（90×于ArtiFixer）；空间记忆设计公理："记忆规模应由世界大小而非经历时间决定"

2. **Wizard: Manipulate Any World in Real Time via Agentic Control** - arXiv:2610.40339
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: agentic世界模型, 统一结构化视觉代理(R/B/G几何编码), 骨架+动作库检索重定向, slot动态绑定参考图, 自适应注意力掩码, 24FPS, 750场景178角色
   - 文档: papers/2026-10-31_02_wizard_agentic_realtime_world_control.md
   - 亮点: 关节级动作首次进入agentic世界模型；符号状态层+结构化代理+神经渲染三层解耦架构；50.3h四源对齐数据含物体恒存性课程设计（消失重现场景）；零样本泛化来自代理表示的转换普适性而非生成器规模

3. **WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining** - arXiv:2610.39278
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频+查询条件3D flow联合生成, MoT共享RoPE时空约定, rectified flow, flow tokenization, 1.44M样本, WorldFlowBench, embodiment-free, RoboScience+NUS
   - 文档: papers/2026-10-31_03_worldflow_joint_video_3d_motion_prediction.md
   - 亮点: 联合视频生成使3D运动预测ADE降48-56%（视觉监督是几何预测的监督倍增器）；flow token与video token共享时空RoPE实现零参数跨模态对齐；激活预训练视频模型的物理常识为显式度量轨迹；SpatialCog ADE 0.060m超最强基线54.2%

4. **Zhengrong-Spatial-Aware 1.0: Advancing 3D Multimodal Intelligence** - arXiv:2610.37216
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 度量点图注入, MoGe单目几何, HiSpatial-3B全量SFT, Qwen3-VL QLoRA混合域, 输出格式分布设计, 任务感知评测, 四级空间能力层次
   - 文档: papers/2026-10-31_04_zhengrong_spatial_aware_3d_multimodal.md
   - 亮点: 3B+度量点图79.89% vs 32B纯微调47.60%——度量空间推理上表示工程胜过规模堆叠；格式混合8:2教训（自由格式:选择题朴素混合致大跌）；风格化独立split 14.9%→55.1%证明迁移性；垂直空间领域适配施工图

5. **Continuous-Action World Models: Learning Cross-Embodiment Spatiotemporal Dynamics Priors** - arXiv:2610.40401
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 连续动作函数, 物理时间接口, MoT三流编码(位置/姿态/夹爪), 独立时间查询解码, 锚定几何读出, 跨本体函数先验预训练, 同济大学
   - 文档: papers/2026-10-31_05_coawm_continuous_action_world_models.md
   - 亮点: "动作是函数不是序列"——执行频率成为推理时参数，一批执行时序工程问题(RTC/Legato/REMAC)被表示层消解；函数自编码器跨本体跨频率预训练扩大具身数据池；与3DGS空间场对称的运动时间场表示；先验学习与上下文选择两阶段解耦

### 本日主线观察

五篇论文拼出世界模型的完整架构图：L3G-World（记忆层：O(S)空间记忆）+ Wizard（状态层：符号化可编程代理）+ WorldFlow（动力学层：显式几何运动预测）+ CoAWM（动作层：连续函数化技能）+ Zhengrong（垂直适配：空间VLM工程方法）。共同趋势：表示决定上限——潜特征直通、结构化代理、共享时空RoPE、度量点图、连续函数，全部是把"空间/运动的正确表示"作为第一性设计对象。

## 2026-11-01 研究的论文（精选5篇）

1. **Video Generation Meets Agent Harness: Agentic Video Generation, Agentic World Modeling and Recursive Self-Improvement** - arXiv:2610.40191
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Agent Harness, Agentic视频生成, 世界状态外置, 递归自我改进RSI, 反馈三层分类, 程序化状态+神经渲染, NUS+NTU
   - 文档: papers/2026-11-01_01_agent_harness_agentic_video_world_modeling.md
   - 亮点: 以harness为分析单元统一生产/交互/开发三场景；L1-L4改进分层（输出/技能/模型/流程）澄清self-improvement概念混用；诚实结论——无系统完成视频RSI回路；"引擎持有状态+视频模型渲染"的混合架构对Spatial AGI路线图直接有用

2. **PhysVLMM: Interaction-Conditioned Physical Belief Maps for Articulated Objects in Robot Scene Maps** - arXiv:2610.40539
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 物理信念地图, 可辨识性命题, 动力学第四层, effort证据共享, look-alike分组, 风险校准abstain, 闭式后验
   - 文档: papers/2026-11-01_02_physvlmm_physical_belief_maps_articulated.md
   - 亮点: 两条命题证明被动观察不能辨识动力学、单部件测量不迁移——交互是空间物理的必经通道；effort标量+组级共轭更新快可微仿真4个数量级且CRPS更低（0.323 vs 0.544）；86%关节辨识 vs 48%基线；风险水平δ全程校准

3. **Probing Spatial State Representations in Visual Foundation Models** - arXiv:2610.40636
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间状态探测, 四层能力L1-L4, 物体持久性, 预测更新, actionability, 两条要素链, 十表征横评
   - 文档: papers/2026-11-01_03_probing_spatial_state_representations_vfm.md
   - 亮点: 空间能力是多维画像不是单标量——无表征全面领先；持久性/行动性依赖camera-pose读出而预测依赖场景读出（两条要素链）；更长前缀使所有模型持久性变差——论证显式空间记忆必要性；三个解耦（可解码≠输入使用≠功能效用）

4. **Decoding Geometry, Not Tokens: Efficient VLMs for Robot Affordance and Trajectory Prediction** - arXiv:2610.39416
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 解码接口错配, 连续几何回归, DETR几何头, 指令条件化查询, 冻结VLM, 3.8×吞吐, QUT+CSIRO
   - 文档: papers/2026-11-01_04_decoding_geometry_not_tokens_vlm_affordance.md
   - 亮点: 证明0.5-2B紧凑VLM中间层已含丰富空间信息——瓶颈在token化解码接口不在表征容量；轨迹误差降60%+、affordance mAP+85%；2B+几何头≈RoboBrain精度×3.8吞吐；确立"空间输出的连续几何通道"原则

5. **Ask to Evolve: A Unified Harness for Lifelong Embodied Navigation with Hybrid Action Space and Persistent Memory** - arXiv:2610.39446
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 终身导航harness, 混合动作空间, 主动交互提问, 持久空间记忆, place record对话绑定, 经验复用, 同济大学
   - 文档: papers/2026-11-01_05_ask_to_evolve_lifelong_embodied_navigation.md
   - 亮点: 感知/提问/记忆三信息源统一决策环；平均1.87次提问/回合达100% SR（四基准）；R2R重访SPL 82.23%→93.31%量化记忆价值；对话绑地点扩展空间记忆的社交维度；多天物理实验验证现实可行

## 2026-11-02 研究的论文（精选5篇）

1. **E0.5: From Reconstructive to Future-Predictive 3D Foundations for Robotic World-Action Modeling** - arXiv:2610.36011
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 几何原生WAM, 未来3D预测, VGGT-Omega, Flow-Matching, OOD泛化
   - 文档: papers/2026-11-02_01_e05_geometry_native_future_predictive_3d_wam.md
   - NotebookLM: [notebook_id]

2. **MemVLN: Streaming Episodic Memory for Vision-Language Navigation** - arXiv:2610.35066
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 情节记忆, VLN-CE, 航位推算位姿, 轨迹摘要监督, StreamVGGT
   - 文档: papers/2026-11-02_02_memvln_streaming_episodic_memory_vln.md
   - NotebookLM: [notebook_id]

3. **P³-VLM: A Point-based Alternative for Grounded 3D Vision-Language Models** - arXiv:2610.28018
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 语义泄漏, 点接地, 3DGS, 三通路架构, 去捷径评测, NeurIPS 2026 Spotlight
   - 文档: papers/2026-11-02_03_p3vlm_point_based_grounding_3d_vlm.md
   - NotebookLM: [notebook_id]

4. **HiFOR: Hierarchical Foresight with Action-Guided World Grounding for Vision-Language-Action Model** - arXiv:2610.40373
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 层次化前瞻, HDM, 因子化检索, 去噪感知, 里程碑自动标注
   - 文档: papers/2026-11-02_04_hifor_hierarchical_foresight_action_guided_world_grounding.md
   - NotebookLM: [notebook_id]

5. **S-Agent 2.0: Spatial Reasoning with a General Coding Agent** - arXiv:2610.28354
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 通用编码智能体, 证据回路, 场景记忆, 到达即解释, 工具增益衰减
   - 文档: papers/2026-11-02_05_sagent2_general_coding_agent_spatial_reasoning.md
   - NotebookLM: [notebook_id]

## 2026-11-03 研究的论文（精选5篇）

1. **SceneBloom: Agentic Indoor Environment Generation with Realistic and Diverse Layouts for Embodied Learning** - arXiv:2610.32978
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 室内环境生成, diffusion布局先验, 关系契约引导3D编译, 层次化功能区域采样, 物理合法场景, 零碰撞零越界, 生成数据>等量真实扫描
   - 文档: papers/2026-11-03_01_scenebloom_agentic_indoor_environment_generation_embodied_learning.md
   - 亮点: "神经提案+符号契约编译"架构同时拿到多样性/逼真度/物理完备性；生成场景训练的导航策略在真实扫描上超过等量真实数据——环境数据瓶颈被生产力解耦

2. **GOFusion: Real-Time Gaussian-Occupancy Submap Fusion for Fisher-Informed Autonomous Robot Navigation** - arXiv:2610.25261
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS占据子图锚定, 活跃子图显存有界优化, 栅格化器内嵌Fisher信息, 逐基元在线敏感度, Fisher驱动剪枝与NBV, 真实无人机自主探索
   - 文档: papers/2026-11-03_02_gofusion_realtime_gaussian_occupancy_submap_fusion_fisher_navigation.md
   - 亮点: 不确定性成为渲染副产品——每帧免费产出决策信号；同一Fisher场既压缩地图又引导探索；"几何+外观+信息场"三层空间表征的直接实现

3. **SpaceAct: Benchmarking 3D Spatial and Temporal Reasoning via Closed-Loop Action and Active Perception** - arXiv:2610.38405
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 闭环物理行动评测, 主动感知, 无特权坐标, 6-DoF位姿+扫掠碰撞检查, 分屏回滚纠错, SAPA框架, 诊断杠杆归因
   - 文档: papers/2026-11-03_03_spaceact_benchmark_3d_spatial_temporal_reasoning_closed_loop_action.md
   - 亮点: +plan仅关44%差距而+state关90%——瓶颈在3D视觉grounding不在规划；46%失败是碰撞/观察循环；空间智能评测从"说对"升级为"做到"

4. **State World Models: Execute the Rules, Generate the Pixels** - arXiv:2610.26811
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界演化与渲染解耦, 符号状态机+冻结视频模型, 可编辑3D场景preview引导, 隐藏状态, WorldState-Bench反事实孪生, 规则遵循32%→92%
   - 文档: papers/2026-11-03_04_state_world_models_execute_rules_generate_pixels.md
   - 亮点: 规则不在像素里——纯视频模型隐藏状态任务最高仅32%；同一冻结模型加符号harness达92%；空间智能需要视角不变的持久状态层

5. **A Sparse Topometric Graph for Scalable Cross-Session Indoor Navigation** - arXiv:2610.31432
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 稀疏拓扑度量图, 局部几何节点+距离加权可通行边, 几何-连通性双通道图匹配, 跨会话point-goal导航, 内存低两个数量级, 结构不变性
   - 文档: papers/2026-11-03_05_sparse_topometric_graph_scalable_cross_session_indoor_navigation.md
   - 亮点: 把空间记忆锚定在拓扑不变量上，内存降两个数量级且Gibson 77.1% SOTA；"表征的正确性>丰富性"；与MemVLN/DialogMem构成情节-语义-结构三层记忆谱系

## 2026-11-04 研究的论文（精选5篇）

1. **Reconstruction as Spatial Evaluation: Diagnosing Cross-View Spatial Intelligence in Large Vision-Language Models (ReconSpatial)** - arXiv:2611.02026
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 重建即评估, 联合3D box预测, Structure/Metric双轴, 随机布局基线校正, Structure-Metric鸿沟, 度量深度干预, 地图注入导航, 空间微调迁移, CASIA+阿里Token Hub
   - 文档: papers/2026-11-04_01_recons_spatial_eval_cross_view_spatial_intelligence.md
   - 亮点: 首创联合多视角3D重建作为LVLM空间评估范式；18个前沿模型普遍"关系对、尺度错"（GPT-6-Astra Structure 81.4% vs Metric 58.7%）；GT地图注入导航+55-70pp证明感知是瓶颈；空间微调收益可迁移

2. **VLSplat: Vision-Language Guided Object-Centric 3D Gaussian Splatting via Scene Graph** - arXiv:2611.01939
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 语言先验语义优化, 场景图训练脚手架, 组内去噪+组间补全, 合成物体视图CLIP门控, 混合SAM3/SAM2监督, 各向异性几何邻接, KAIST+SKKU
   - 文档: papers/2026-11-04_02_vlsplat_vlm_guided_object_centric_3dgs_scene_graph.md
   - 亮点: 把语言从"蒸馏对象"变为"分组修正的主动信号"；scene graph从输出抽象反转为优化脚手架；"合成视图+CLIP门控"形成生成式假设检验循环，修复mask过/欠分割

3. **SCOUT: Planning under Occlusion via Object-Centric World Model Rollouts** - arXiv:2611.01600
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 遮挡感知规划, GHOST隐藏场景重建, 可见/隐藏槽联合精炼, blocker层级+可达走廊, LLM提议+MCTS裁决, 幻觉槽零位移监督, initial-view协议, GMU
   - 文档: papers/2026-11-04_03_scout_planning_under_occlusion_object_centric_wm_rollouts.md
   - 亮点: 物体级"幻觉"重建隐藏场景（槽+存在概率），确定性几何谓词做感知-规划接口；LLM只剪枝、世界模型MCTS拍板；真机杂乱货架验证，长视野遮挡任务超VLA与3D世界模型

4. **WorldSketch: Sketching World Models for Zero-Shot Mobile Manipulation** - arXiv:2611.00513
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLM画世界模型, 最小运动学世界模型, 关节假设信念, 感知工具化点名测量, 渲染校验+执行反驳, 自改进免训练, RoboCasa 91%零样本, LIBERO-PRO 97%
   - 文档: papers/2026-11-04_04_worldsketch_sketching_world_models_zero_shot_mobile_manipulation.md
   - 亮点: VLM第三种角色——画任务最小充分的空间草图而非动作/代码；零样本91%/97%/76%且VLM token少10×；成功率对模型档位不敏感证明"架构功劳>模型功劳"；最小充分原则是空间表征设计新范式

5. **AuroraWorld: Structured 4D World Modeling for Exo-to-Ego Video Generation in Robot Manipulation** - arXiv:2611.00177
   - 相关性: ⭐⭐⭐⭐
   - 关键词: exo→ego视频合成, 结构化4D世界推断, IDM轨迹推断8D末端, 运动稳定化时间锚, action/view-aware噪声先验, 世界模型数据引擎, 策略学习增广
   - 文档: papers/2026-11-04_05_auroraworld_structured_4d_world_modeling_exo_to_ego.md
   - 亮点: 把exo→ego重构为"稀疏观测下的隐藏4D具身状态推断"；几何/关键帧/轨迹三支柱先验优于表观条件化；η·ρ双评分抓住"关键状态在停稳处"的操作时序语义；世界模型作数据引擎再获仿真+真机实证

## 2026-11-05 研究的论文（精选5篇）

1. **RoboWorM: Evaluating Movement Realism, Consistency and Acceleration Affects in Embodied Video World Models** - arXiv:2610.33807
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频世界模型评测, 确定性物理指标, KIVA运动学稳定性, RIGIS多视角一致性, 加速静默退化审计, 29000 rollouts, VLM-free评测
   - 文档: papers/2026-11-05_01_roboworm_embodied_video_world_model_physical_eval.md
   - 亮点: 用机器人硬件不变量替代VLM评判（KIVA幻觉检测对齐+25.8%、RIGIS相关+130%）；首次大规模揭示加速技术"保视觉、毁物理"的静默退化；空间评测应走确定性不变量路线

2. **Trace4D: Grounded Spatiotemporal Reasoning via 4D State Sequences** - arXiv:2611.02759
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D状态序列中间证据, 4D-grounded CoT, 600K野外4D感知样本, 几何感知GRPO, 零外部几何依赖, 视角变化推理, KAIST
   - 文档: papers/2026-11-05_02_trace4d_4d_state_sequences_grounded_spatiotemporal_reasoning.md
   - 亮点: 把几何放在推理链中间——4D状态既是推理工具又是监督对象；几何感知RL奖励防止CoT捷径退化；几何能力可完全内化进VLM权重

3. **Caging Vision-Language Navigation for Legged Robots via Barrier-Certified Safety Architecture** - arXiv:2611.04972
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: caging围栏化架构, VLA语义+形式化安全分层, SDF物理接地, Bezier参数化MPPI, dEBF可证明避碰, 人形+四足真机验证
   - 文档: papers/2026-11-05_03_caging_legged_vln_barrier_certified_safety.md
   - 亮点: "增强并围栏而非抛弃"——VLA能力与形式化安全分治；空间安全走控制理论确定性路线；SDF作为语义-几何-控制通用接口

4. **AgentVQA: A Unified Benchmark for Agentic Visual Understanding** - arXiv:2610.31494
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 五域统一智能体基准, 1000真实困难样本, 22模型评测, 离线排名追踪在线排名, 视觉状态接地瓶颈, 空间关系推断错误归因
   - 文档: papers/2026-11-05_04_agentvqa_unified_agentic_visual_understanding_benchmark.md
   - 亮点: 实证确认"视觉状态接地与维护失败"是VLM智能体第一瓶颈（最强仅58.5%）；错误不在任务理解/逻辑推理而在空间接地；为Spatial AGI资源投入指明最高杠杆方向

5. **CLOSER: Evidence-Aware Active Visual Verification for Embodied Object-Goal Navigation** - arXiv:2610.28476
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 停止决策闭环证据获取, 三值校准判定(target/non-target/uncertain), 嵌入多样性视角门, mask+深度扩散主动接近, 即插即用验证层, Gibson/HM3D成功+3.6
   - 文档: papers/2026-11-05_05_closer_evidence_aware_active_visual_verification_objectnav.md
   - 亮点: "验证优先于承诺"——不确定标签成为主动感知触发器；主动证据采集只需mask+深度，无需重型世界模型；与AgentVQA构成诊断-处方配对

## 2026-11-06 研究的论文（精选5篇）

1. **PrimeSim: A Generalist World Model Simulator from Large-Scale Cross-Embodiment Demonstrations** - arXiv:2611.04870
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型模拟器, 30110小时跨具身数据, 22平台统一动作表示, 帧对齐双路径动作条件, fast-video/slow-memory后训练, 层次时间记忆, 105秒rollout, r=0.99策略相关性, GRPO
   - 文档: papers/2026-11-06_01_primesim_generalist_world_model_simulator.md
   - 亮点: 首次用策略成功率相关性(r=0.99)证明视频世界模型可替代物理仿真器做策略训练；分层KV记忆(初始场景/稀疏长程/稠密近期)支撑长时程空间一致性；开源权重+训练代码

2. **Physical Diffusion Policy via MPM-Guided 3D Gaussian Simulation** - arXiv:2611.04493
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS-MPM可微物理仿真, 视频反演材料参数, VLM物理先验+参数裁剪, 材料感知MoE扩散策略, 物理记忆库, 可变形物体操作, HKU
   - 文档: papers/2026-11-06_02_physical_diffusion_policy_mpm_3dgs.md
   - 亮点: 逆向使用3DGS+MPM——从演示视频反演物理参数(E/ν/τY/η)注入策略条件；"LLM给方向、梯度给数值"的物理常识落地范式；物理记忆库让部署零仿真成本

3. **FloMo: 3D Scene Flow as a World Action Model Intermediate for Learning from Human Video** - arXiv:2611.05062
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D scene flow预测目标, 低熵动作中介, 冻结视频VAE复用, Wan2.2 5B+LoRA, 累积位移场, 人类视频迁移, 注意力归因容量审计, Georgia Tech
   - 文档: papers/2026-11-06_03_flomo_3d_scene_flow_world_action_model.md
   - 亮点: 干净消融证明WAM应预测运动而非视频——换视频目标伤OOD、加视频目标掉点、action注意力涌向motion；scene flow渲染成RGB复用冻结视频VAE，零新tokenizer

4. **From Pixels to Actions: Towards Native Vision-Language-Action Policies (NEO-VLA)** - arXiv:2611.06918
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: encoder-free VLA, 原生骨干多深度读取, 层映射动作专家, flow-matching连续动作, 激活干预因果证据, 2B/40层三阶段训练, LIBERO-plus鲁棒性
   - 文档: papers/2026-11-06_04_neo_vla_encoder_free_native_vla.md
   - 亮点: 证明动作关键视觉信号峰值在早期层——单一视觉端点是控制的结构瓶颈；层映射对比+激活干预双重证据；原生骨干优于编码器骨干且分布偏移下更鲁棒

5. **GaussianRenderFormer: Transformer-based Rendering of 3D Gaussian Splats** - arXiv:2611.05593
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 无光栅化器神经渲染, 高斯token化, 投影位置2D RoPE, 投影足迹keys, 4x4小patch, RenderFormer权重迁移, 可行性研究, Hebrew University
   - 文档: papers/2026-11-06_05_gaussianrenderformer_transformer_rendering_3dgs.md
   - 亮点: 首个无光栅化器的3DGS前馈神经渲染器(38.08dB vs 光栅化44.02dB)；"解析几何偏置+学习注意力"设计模式；6dB差距诊断为解码器瓶颈而非泛化问题

## 2026-11-08 研究的论文（精选5篇）

1. **PlayGen2: Learning Real-Time Playable Worlds with Explicit 3D State** - arXiv:2611.07867
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, Explicit 3D State, Occupancy Grid, Entity Table, Real-time Interaction
   - 文档: papers/2026-11-08_01_playgen2_explicit_3d_state_playable_world.md

2. **Physical Experience Builds Continual Spatial World Models** - arXiv:2611.04016
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Continual Learning, Spatial Change Memory, Physics-grounded Maze, Bayes Limit, Transfer
   - 文档: papers/2026-11-08_02_physical_experience_continual_spatial_world_models.md

3. **OpenNWM: A Generalist Navigation World Model with Latent Action Pretraining** - arXiv:2611.01844
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Navigation World Model, Latent Action, Action-free Video Pretraining, NavAnywhere 17.5M
   - 文档: papers/2026-11-08_03_opennwm_latent_action_navigation_world_model.md

4. **WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining** - arXiv:2610.39278
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Generative World Model, 3D Trajectory, Rectified Flow, MoT, Video-Geometry Coupling
   - 文档: papers/2026-11-08_04_worldflow_joint_video_3d_motion_prediction.md

5. **CST-Bench: Benchmarking Counterfactual Spatial Transition Reasoning with CT-OPSD** - arXiv:2611.07541
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Counterfactual Spatial Reasoning, Causal State Transition, Benchmark, Self-Distillation
   - 文档: papers/2026-11-08_05_cst_bench_counterfactual_spatial_transition_reasoning.md

## 2026-11-09 研究的论文（精选5篇）

1. **ReactWorld: Structuring Interaction Responses for Embodied Video Generation** - arXiv:2611.06120
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Video World Model, Interaction Response Field, Chain-of-Thought Generation
   - 文档: papers/2026-11-09_01_reactworld_structured_interaction_responses_embodied_video.md
   - NotebookLM: [notebook_id]

2. **AgiWorld: An Agentic Video World Model for Building Persistent Worlds** - arXiv:2611.02341
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Agentic World Model, Spatial Memory, Persistent Worlds, Closed-Loop Generation
   - 文档: papers/2026-11-09_02_agiworld_agentic_video_world_model_persistent_worlds.md
   - NotebookLM: [notebook_id]

3. **Concertina: Embodying Manipulation and Cognition in One Diffusion Vision-Language Model** - arXiv:2611.07513
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: eVLM, Continuous Latent Action, Diffusion VLM, Action Interface Audit
   - 文档: papers/2026-11-09_03_concertina_evlm_diffusion_vlm_manipulation_cognition.md
   - NotebookLM: [notebook_id]

4. **TwinBridge: Digital Twin-Driven Policy and Reward Transfer for Real-World Reinforcement Learning** - arXiv:2611.06442
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Digital Twin, 3D Gaussian Splatting, Visual Process Rewards, Sim-to-Real RL
   - 文档: papers/2026-11-09_04_twinbridge_digital_twin_policy_reward_transfer_real_world_rl.md
   - NotebookLM: [notebook_id]

5. **Where and Why is Grounded Reasoning Useful?** - arXiv:2611.08485
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Grounded Reasoning, Spatial Reasoning Benchmark, Undescribable References, BrickVision
   - 文档: papers/2026-11-09_05_where_why_grounded_reasoning_useful.md
   - NotebookLM: [notebook_id]

## 2026-11-10 研究的论文（精选5篇）

1. **MOMASPLAT: Dynamic Novel-View Demonstration Augmentation for Mobile Manipulation** - arXiv:2611.08372
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Gaussian Splatting, Mobile Manipulation, Novel-View Synthesis, Demonstration Augmentation, Action Retargeting
   - 文档: papers/2026-11-10_01_momasplat_dynamic_novel_view_demo_augmentation_mobile_manipulation.md

2. **SURE: Spatiotemporal Uncertainty Representation for Efficient Vision-Language-Action Learning** - arXiv:2611.09684
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Probabilistic Action Decoder, Soft-DTW, Data Efficiency, Spatial Uncertainty
   - 文档: papers/2026-11-10_02_sure_spatiotemporal_uncertainty_vla_learning.md

3. **Toward the Era of Agentic Embodied Intelligence (A2-MEAS/A2-WLA)** - arXiv:2611.09124
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Agentic Embodied AI, Multi-Agent Coordination, Long-Horizon Autonomy, Latent World Model, Failure Recovery, BEHAVIOR
   - 文档: papers/2026-11-10_03_agentic_embodied_intelligence_a2meas.md

4. **Interactive World Simulation with Cosmos for Physical AI** - arXiv:2611.06627
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Foundation Model, Real-Time Interactive Simulation, Physical AI, Multi-View AV Simulation, Controllable Video Transfer
   - 文档: papers/2026-11-10_04_interactive_world_simulation_cosmos_physical_ai.md

5. **BEV3SR: Evidence-Aware 3D Spatial Reasoning from Video** - arXiv:2611.09816
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: BEV Scene Memory, Spatial Reasoning, Reference Frame, Evidence Routing, Training-Free, VLM
   - 文档: papers/2026-11-10_05_bev3sr_evidence_aware_3d_spatial_reasoning_video.md

## 2026-11-12 研究的论文（精选5篇）

1. **OnlyAct: Extracting Action Representations from Foundation Models for World Models** - arXiv:2611.14420
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Action Representation, V-JEPA 2, Contrastive Disentanglement, Video World Models, Label-free, Action Transfer
   - 文档: papers/2026-11-12_01_onlyact_action_representations_foundation_models_world.md

2. **LaST0.5: A Generalist World Action Model with Interaction-Centric Latent Reasoning** - arXiv:2611.14048
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, Interaction-Centric Latent Reasoning, Mixture-of-Transformers, Affordance Supervision, Adaptive Execution, LIBERO 99.5%
   - 文档: papers/2026-11-12_02_last05_generalist_world_action_model_interaction_latent.md

3. **Zero-Shot VLA Adaptation with Retrieved Guidance (RAGu)** - arXiv:2611.10894
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Retrieval-Augmented Guidance, VLA Adaptation, Trajectory Warping, Functional-role Correspondence, Flow Matching Steering, Zero-shot
   - 文档: papers/2026-11-12_03_ragu_zero_shot_vla_adaptation_retrieved_guidance.md

4. **Spaghetti Splatting: Differentiating Curvilinear Dirac Masses via Convolution** - arXiv:2611.12716
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Curvilinear Primitives, Differentiable Rendering, Convolution, 3DGS Superset, Anti-aliasing, Physics-ready Geometry
   - 文档: papers/2026-11-12_04_spaghetti_splatting_curvilinear_dirac_convolution.md

5. **GEMOR-GS: Global Extrinsic-calibration-refined Mapping and Online Relocalization for 3DGS SLAM** - arXiv:2611.13528
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS SLAM, Extrinsic Calibration, Gated Joint Objective, Global Refinement, Re-localization, Re-enterable World Model
   - 文档: papers/2026-11-12_05_gemor_gs_global_extrinsic_3dgs_slam_relocalization.md

## 2026-11-13 研究的论文（精选5篇）

1. **SWAM: Scaling World Action Models with Cross-Modal Alignment** - arXiv:2611.12870
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Action Model, 跨模态对齐保护, 47k小时多源数据, UMI演示, MoT双分支DiT, 单向注意力, Flow Matching, SJTU+Noematrix
   - 文档: papers/2026-11-13_01_swam_scaling_world_action_models_cross_modal_alignment.md
   - 亮点: 首次系统研究"动作学习如何损害语言-视频对齐"；真机SR 40% vs OpenWAM 23.33%；47k小时数据+代码+权重全开源；数据配方×架构×scaling的完整证据链

2. **Compass 1: Towards Open-World and Persistent Embodied Navigation from Monocular RGB Videos** - arXiv:2611.12087
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 开放世界导航基础模型, History Representation Map, 记忆回溯, 结构化VQA监督, 跨本体zero-shot, Cosmos3-Edge, 异步双路由, Archon+港大+华为
   - 文档: papers/2026-11-13_02_compass1_open_world_persistent_embodied_navigation_monocular_rgb.md
   - 亮点: 320次真机试验总体SR 79.4% vs 基线17.8%；记忆回溯0%→58%证明持久性是监督设计问题；1m训练分布泛化0.35-1.5m四本体；2500+小时数据开源

3. **ObjectWorld: Scaling Object-Centric World Models with A Large-Scale 3D Full-Object Flow Dataset** - arXiv:2611.11085
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D全物体流, 物体中心世界模型, 1210小时数据集, 自动标注管线, 采样流预测, 流条件动作优化, 跨本体, NUS
   - 文档: papers/2026-11-13_03_objectworld_scaling_object_centric_world_models_3d_full_object_flow.md
   - 亮点: 全物体流统一刚体/可形变物体（含遮挡表面）；62%监督来自野外视频自动标注；"可大规模监督+可执行"的表示设计判据

4. **Trace4D: Grounded Spatiotemporal Reasoning via 4D State Sequences** - arXiv:2611.02759
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D状态序列, Grounded CoT, 跨时步差分推理, 几何感知GRPO, 双坐标约定, 全合成数据引擎, 推理时零外部几何依赖
   - 文档: papers/2026-11-13_04_trace4d_grounded_spatiotemporal_reasoning_4d_state_sequences.md
   - 亮点: 多时步4D状态序列作为显式中间表示；几何过程奖励防语言捷径；推理时自预测4D状态无需外部模型；600K+70K全合成训练数据

5. **Physical Diffusion Policy via MPM-Guided 3D Gaussian Simulation** - arXiv:2611.04493
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 可微仿真, 3DGS-MPM耦合, 材料参数反演, 物理感知MoE扩散策略, 物理记忆库, 策略平均化诊断, HKU
   - 文档: papers/2026-11-13_05_physical_diffusion_policy_mpm_guided_3d_gaussian_simulation.md
   - 亮点: 可微仿真逆向应用——从视频反演材料参数(E,ν,τ_Y,η)；MoE按物理regime路由解决异质物体策略平均化；3DGS作为几何-物理-渲染统一载体

## 2026-11-15 研究的论文（精选5篇）

1. **Spatial Foundry: A Multimodal Dataset for Spatial Intelligence** - arXiv:2611.17318
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间智能数据集, 5280可编辑场景, 多模态对齐, 观察变化/环境变化正交分解, 持久实例ID, 场景编辑记录, GPT-6布局生成
   - 文档: papers/2026-11-15_01_spatial_foundry_multimodal_dataset_spatial_intelligence.md
   - 亮点: 分离观察变化与环境变化的受控实验平台；数据链从2D户型图贯通4D时空+状态记录；多相机共享世界建模支持；空间智能研究从观察科学走向实验科学

2. **ReCan-GS: Reconstruct What You Can - Distractor-free 4D Gaussian Splatting** - arXiv:2611.16259
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4DGS, 形变场雅可比不确定度, 干扰物分解, 免掩码免预训练, 烟雾雾气去除, CMU+Fujitsu
   - 文档: papers/2026-11-15_02_recan_gs_distractor_free_4dgs.md
   - 亮点: 干扰物=形变空间不稳定性的几何定义而非语义定义；首个全动态场景去干扰4DGS；解析自检信号"知道自己哪里重建不可靠"

3. **DPGS-SLAM: Diffusion-Prior and Provenance-Aware Monocular Gaussian Splatting SLAM** - arXiv:2611.12038
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 动态SLAM, 扩散背景补全, provenance感知建图, 生成/观察分离, 自动交接, 单目RGB, 早稻田+华沙工大
   - 文档: papers/2026-11-15_03_dpgs_slam_diffusion_prior_provenance_aware_3dgs_slam.md
   - 亮点: 从"抑制动态"到"补全空洞"的范式推进；高斯原语带证据来源标签；ATE 1.2cm(TUM)/2.7cm(BONN)，StaDy4D PSNR超WildGS-SLAM 4.60dB；空间记忆"诚实地想象"工程模板

4. **ActWorld-JEPA: Action-Conditioned JEPA World Models Meet Latent Planning** - arXiv:2611.16579
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA世界模型, 候选条件化rollout, PC-JEPA, 关系残差重排R³, 有界门控修正, 端到端驾驶, 开源
   - 文档: papers/2026-11-15_04_actworld_jepa_action_conditioned_latent_planning_driving.md
   - 亮点: "预测准≠决策好"的显式桥接；有界门控残差是想象辅助决策的安全接口；NAVSIM v1 94.1 PDMS / v2 91.6 EPDMS / nuScenes L2 1.20m

5. **Driving World Models Move the Camera, Not the Scene** - arXiv:2611.15260
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型评估, 场景响应α, 反事实真值(重定时/立体), 计划-几何通道错配, ReTime-Compose免训练修复, 15模型审计
   - 文档: papers/2026-11-15_05_driving_world_models_move_camera_not_scene.md
   - 亮点: 已发布驾驶世界模型"动相机不动场景"（α≤0.23 vs 真实0.72）；scale-aligned ADE对执行与否失明；从真实日志提取未执行计划的反事实真值

## 2026-11-16 研究的论文（精选5篇）

1. **WanderBench: Can World Models Explore Dynamic Worlds from Video?** - arXiv:2611.12557
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频条件化世界模型, 世界探索基准, 时间同步源参考, 动态重访一致性, 事件时效性, 免训练WanderLand, 证据有序条件化, 华中科技大学
   - 文档: papers/2026-11-16_01_wanderbench_video_conditioned_world_exploration.md
   - 亮点: 首个"以录制视频为锚、按时间同步源事件评分"的世界探索基准；745视频×6维×24子指标；诊断两大失败模式（长时序丢相机控制与源动态、重访无记忆）；WanderLand免训练全维涨分（源动态+8.3，重访+4.8）

2. **PlayGen2: Learning Real-Time Playable Worlds with Explicit 3D State** - arXiv:2611.07867
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 显式3D世界状态, 体素占据+实体表, 状态-渲染解耦, 几何补全, 实体发现, 动作条件实体动力学, 持久世界记忆, 实时可玩, Doom, 腾讯+CUHK+NTU
   - 文档: papers/2026-11-16_02_playgen2_explicit_3d_state_playable_worlds.md
   - 亮点: 世界状态活在3D里、渲染只是投影——重访一致性在状态层面天然成立；"未知≠空"可用性掩码；生成帧永不回流状态预测；MacBook M4 Pro 160ms实时；零样本未见地图+多玩家组合+状态级可编程干预

3. **ProtoVis-Nav: Prototypical Visual Imagination for Visual-Spatial Aligned UAV Navigation** - arXiv:2611.17330
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: UAV VLN, 原型化视觉想象PVI, 下一位置图像投影, 局部想象监督, softmax原型混合, 先想象后行动, Qwen3VL LoRA, 北京理工
   - 文档: papers/2026-11-16_03_protovis_nav_prototypical_visual_imagination_uav.md
   - 亮点: 把全局未来帧预测压缩为32×32投影区域的局部原型想象——"最小充分想象"原则；PVI token进上下文参与航点预测；运动主导性前视/下视自动选择；想象值密度集中在决策相关区域

4. **STVLA: Spatial-aware and Temporal-memory for Vision-Language-Action Models** - arXiv:2611.16589
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA时序记忆, VGGT几何特征进记忆, 视觉-空间成对记忆, 相关性-非冗余性评分r×u, 跨模态检索, 块因果空间前缀段, 真实任务+30~58pt
   - 文档: papers/2026-11-16_04_stvla_spatial_temporal_memory_vla.md
   - 亮点: "场景空间表示应是记忆的一部分"——外观记忆恰在最需要时失效（遮挡/视角变化），几何键稳健；零参数r×u检索先验；4仿真基准全第一，真实世界较π0.5提升58.33/30.00/35.00pt

5. **MatrixSplat: Matrix-Parallel and Feature-Scalable 3DGS Rendering on GPUs** - arXiv:2611.15153
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS渲染加速, 阶数无关加权累加, Tensor Core MMA, 特征可扩展渲染, warp级高斯打包, 惰性通道分批取数, NeurIPS 2026, UT Arlington+Snap
   - 文档: papers/2026-11-16_05_matrixsplat_matrix_parallel_feature_scalable_3dgs.md
   - 亮点: 剖析证伪"排序是瓶颈"（RenderCUDA占77%、Tensor Core利用率0%）；阶数无关化把特征累加变稠密矩阵乘；高维特征kernel最高36.7×、端到端3.8×；原生维度语义渲染使压缩-解码不再是必需品

## 2026-11-17 研究的论文（精选5篇）

1. **GeoGR: Spatial–Semantic Token Compression and Group Routing for Efficient 3D VLMs** - arXiv:2610.13035
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D VLM效率, 体素token压缩, 语义显著性+空间覆盖双预算, Morton序锚点采样, 可恢复分组跳过RGS, 层间排序稳定性, 压缩感知后训练, EIT-NLP
   - 文档: papers/2026-11-17_01_geogr_spatial_semantic_token_compression_group_routing_3d_vlm.md
   - 亮点: 两级压缩（GeoSemZip表示级+GroupRoute计算级）保留95.2/96.8%性能、prefill加速6.8/6.1×；"低相关token会变重要"——压缩决策必须可恢复；30%最不冗余数据即可支撑压缩感知后训练；"空间智能系统应用自己的空间理解管理自己的计算资源"

2. **RigidGS: Geometry-Aware Object Decoupling for Rigid-Body Interaction in 3D Gaussian Splatting** - arXiv:2611.10199
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: object-aware 3DGS, mask精化, 深度分位数带重提示, COLMAP投影投票, 冻结物体身份, label-geometry解耦, 边界稳定正则, 免mesh刚体操纵, Quest 2, Wyoming
   - 文档: papers/2026-11-17_02_rigidgs_geometry_aware_object_decoupling_rigid_body_3dgs.md
   - 亮点: 诊断两大根因（SAM2 mask噪声、identity-geometry耦合）并给出"上游精化+一次性投票冻结+梯度隔离"构造性解法；LLFF/NVOS IoU+7.7、boundary IoU+14.5；耦合污染10次迭代即发生；干净分解+仿射+游戏引擎物理=消费级VR实时可交互

3. **ESI: An Embodied Self-Improvement Flywheel for LLM–VLA Agents** - arXiv:2611.18176
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 系统级后训练, LLM-VLA协作, intent gap, handoff gap, 协作即监督, 共享技能目录, 交互接地具身蒸馏, 失败episode局部有效片段, USTC
   - 文档: papers/2026-11-17_03_esi_embodied_self_improvement_flywheel_llm_vla.md
   - 亮点: 把"协作接口"做成学习目标：提示P+技能目录S+VLA参数θ每轮共同更新再共同部署；RoboDojo 10任务62.03 Score/49.41%成功率超所有已发表混合系统；教师纠正+学生续写=动作级监督，失败episode的局部成功片段也有价值；无代码路线击败code-based方法

4. **QCC-WM: Linking Macro-State Dynamics and Visual Generation via Quotient Causal Construction** - arXiv:2611.12353
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 动作条件世界模型, 商式因果构造QCC, 动作引导软商映射, 固定参考测量, 状态+增量双重监督, 运动引导参考搬运, 同测量readback空间修正, US-VLA超声预测, Information Fusion, UESTC
   - 文档: papers/2026-11-17_04_qcc_wm_quotient_causal_construction_macro_state_world_model.md
   - 亮点: 宏节点按动作响应构造而非外观相似；窗口内固定参考商测量保证跨时间步测量可比——递归预测误差抑制的关键；同一测量贯通构造/预测/生成/readback修正四环节；LPIPS较各步长最优基线降48.59/41.68/30.23%（4/8/16步）；"宏层可比微层更有效因果"（Hoel）的工程化落地

5. **Is Your Robot's Memory Just a Clock? Temporal Shortcuts in Memory-Augmented VLA Policies** - arXiv:2611.14488
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 记忆VLA诊断, phantom progress, 空事件注入, 时间捷径, visible/hidden对照, 时间戳缩放干预, 捷径在索引不在编码, 回环式事件索引, RoboMME
   - 文档: papers/2026-11-17_05_temporal_shortcuts_memory_augmented_vla_phantom_progress.md
   - 亮点: 空事件使最强记忆VLA成功率47→16、44→10（全为early stop）；hidden对照证明损伤只经记忆传导；时间可预测性在真实遥操作数据>92%；删时间戳不治愈——捷径活在均匀时间采样索引里；暂停增强训练无效且有害，事件索引（SLAM回环思想）免重训恢复过半；"记忆该数事件，不该数钟摆"

## 2026-11-18 研究的论文（精选5篇）

1. **ResWAM: Learning What Changes, Not What Stays, for World-Action Models** - arXiv:2611.19559
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视觉残差学习, World-Action Model, 双分支DiT, Flow Matching, 冻结DINOv3残差, LIBERO-Plus 81.1%, 92.7ms闭环
   - 文档: papers/2026-11-18_01_ResWAM_residual_world_action_models.md
   - 亮点: 把WAM监督从"完整未来"换成"特征残差"——残差有效秩22.06 vs 未来15.22、自动聚焦机械臂与操作对象；0.5B双分支DiT实现三基准SOTA+真机超π0.5十个百分点；"预测变化优于预测状态"的世界建模新原则

2. **GSExplorer: Interactive World Generation with a Persistent 3D Gaussian World State** - arXiv:2611.01543
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 持久3DGS世界状态, 生成-重建闭环, 不一致性过滤, 跨块Bundle Adjustment, 退化渲染条件, 293K训练对, HKUST-GZ+Horizon
   - 文档: papers/2026-11-18_02_GSExplorer_persistent_3dgs_world_state.md
   - 亮点: 持久3DGS世界状态+生成-重建闭环：WorldScore相机控制99.07、481帧leave-and-return回访一致；不一致性过滤是"记忆的免疫系统"；上下文受限退化数据管线实现训练-推理分布对齐

3. **Xiaomi Auto World Model 2.0: Causal World Models for Real-World Driving and Embodied Intelligence** - arXiv:2611.01677
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 因果世界模型, VTA+Multi-view RoPE, WorldRec 2.0动态3DGS, GLA流式推理, 物理因果数据管线, 1-7视图统一, 三段训练
   - 文档: papers/2026-11-18_03_Xiaomi_Auto_World_Model_2.0_causal_world_models.md
   - 亮点: 工业级统一Physical AI世界模型：1-7视图/Cam-Action-Layout三控制/分钟级流式；WorldRec 2.0单次前向重建静态+动态3DGS锚定生成；反事实轨迹数据类确认"物理常识需主动干预数据"；世界模型作为仿真+训练+策略基础设施

4. **PhysMoE: Fast Spatial Grounding with Single-Token Coordinate Representation in Modality-Decoupled VLMs** - arXiv:2611.13000
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 单token连续坐标, Semi-MoE模态路由, 视觉位置嵌入复用, 可微ESDF监督, 多峰可供性, 8.31x吞吐, NTU
   - 文档: papers/2026-11-18_04_PhysMoE_single_token_spatial_grounding.md
   - 亮点: 坐标单token化(8.31x加速)+复用ViT位置嵌入实现"看到的空间与说出的空间同坐标系"；顶层语言/空间专家路由消除梯度干扰；ESDF不对称损失优雅解决多峰可供性；+15.7%空间且11文本基准不掉点

5. **Pros4D: Modeling Evolving 4D Worlds in Latent Space for Dynamic Spatial Reasoning** - arXiv:2611.19803
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D潜状态推理, 观测/未来状态, 4DLA三路对齐, 几何数据引擎, Pros4D-Bench, 统一观测边界, 零工具调用
   - 文档: papers/2026-11-18_05_Pros4D_evolving_4d_worlds_latent_space.md
   - 亮点: 首次统一回溯理解与前瞻预测：潜观测状态自回归滚动为潜未来状态，held-out未来帧监督"越过观测边界"的想象力；Pros4D-8B零工具调用超越所有工具增强基线(VLM4D Syn 75.0%)；"观测边界"概念重定义动态空间智能评测

## 2026-11-18 趋势速览

- **世界模型三形态收敛**：ResWAM(策略内嵌残差前瞻)、GSExplorer(持久3DGS显式记忆)、XWM 2.0(平台级流式仿真)分别代表轻量闭环/显式记忆/重型平台三条路线，共同点都是"显式信号锚定+生成补全"混合架构
- **模态/功能通路结构性分离成主流**：ResWAM(动作/残差分支)、GSExplorer(内容/几何条件)、PhysMoE(语言/空间专家)、Pros4D(观测/未来状态)——2026年具身模型统一范式：共享注意力+专用通路
- **监督信号的信息论设计**：残差秩分析、ESDF场监督、几何对齐——监督目标正在从"完整观测"转向"信息密度最大且物理有效的目标"

## 2026-11-20 研究的论文（精选5篇）

1. **WM^MLLM: Turning MLLMs into World Models** - arXiv:2611.24193
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model, MLLM, Panorama State, Persistent Editing, Revision History
   - 文档: papers/2026-11-20_01_wm_mllm_turning_mllms_into_world_models.md
   - NotebookLM: [notebook_id]

2. **$Z$-sight: Unifying Vision-Language-Action and Latent World Modeling** - arXiv:2611.24940
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA, Latent World Model, Native Token Space, Joint Denoising, Humanoid
   - 文档: papers/2026-11-20_02_zsight_unifying_vla_and_latent_world_modeling.md
   - NotebookLM: [notebook_id]

3. **Embodied Graph: A Relational World Model for Long-Horizon Tasks** - arXiv:2611.24115
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Relational World Model, Graph State Abstraction, Long-Horizon, Minecraft, Web Agents
   - 文档: papers/2026-11-20_03_embodied_graph_relational_world_model_long_horizon.md
   - NotebookLM: [notebook_id]

4. **From Perception to Simulation: Unveiling and Empowering Mental Spatial Dynamics in MLLMs** - arXiv:2611.22541
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Simulation, Benchmark, Curriculum Learning, MLLM, Mental Grid
   - 文档: papers/2026-11-20_04_from_perception_to_simulation_mental_spatial_dynamics.md
   - NotebookLM: [notebook_id]

5. **Facet-SLAM: Real-Time Triangle Splatting SLAM** - arXiv:2611.23935
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Triangle Splatting, SLAM, Real-Time, GICP, Mesh Extraction, Jetson
   - 文档: papers/2026-11-20_05_facetslam_realtime_triangle_splatting_slam.md
   - NotebookLM: [notebook_id]

## 2026-11-21 研究的论文（精选5篇）

1. **ScaleWorld: High-Resolution World Generation through Shared Prediction and Refinement** - arXiv:2611.26615v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型, 高分辨率生成, 共享骨干, 非对称因果记忆, TA-OPD蒸馏, 流式生成
   - 文档: papers/2026-11-21_01_ScaleWorld_High_Resolution_World_Generation.md
   - NotebookLM: [notebook_id]

2. **Plan4D: Generative Plannable 4D Worlds** - arXiv:2611.26516v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D世界模型, 可规划性, 模型缝合, 场景流, 几何critic, NeurIPS 2026
   - 文档: papers/2026-11-21_02_Plan4D_Generative_Plannable_4D_Worlds.md
   - NotebookLM: [notebook_id]

3. **World Models Favor Learned Priors over Visual Evidence** - arXiv:2611.26366v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视觉校准, 长尾动力学, TailWorld基准, RIFT, 规则推断, 证据-先验冲突
   - 文档: papers/2026-11-21_03_World_Models_Favor_Learned_Priors_over_Visual_Evidence.md
   - NotebookLM: [notebook_id]

4. **Point Dynamics as Proxy for Robotic World Models** - arXiv:2611.25946v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 机器人世界模型, 3D点动力学, 模拟-渲染分离, 交互保真, PointWorld, DROID
   - 文档: papers/2026-11-21_04_Point_Dynamics_as_Proxy_for_Robotic_World_Models.md
   - NotebookLM: [notebook_id]

5. **World-delta: Continually Integrating Observations for Incremental 3D Scene Generation** - arXiv:2611.25802v1
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 增量3D生成, 持久世界状态, 观测校准, delta引导扩散, 3D高斯, 不确定性感知
   - 文档: papers/2026-11-21_05_World_delta_Incremental_3D_Scene_Generation.md
   - NotebookLM: [notebook_id]

## 2026-11-23 研究的论文（精选5篇）

> 基础日期: 2026-11-21（11-22 部分完成 4/5，本次正常执行）。搜索: arXiv API 限流 → web_fetch 降级，5 查询 243 篇候选。

1. **CoT-WAM: Collaborative Training of VLMs and World-Action Models via Plan Latents** - arXiv:2611.23803
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: WAM, VLM联训, 可学习潜在接口, 目标图像接地, 文本+图像双重监督, 两阶段训练, LIBERO/CALVIN/RoboCasa SOTA, HIT-Shenzhen+Simple AI
   - 文档: papers/2026-11-23_01_CoT-WAM_Collaborative_Training_of_VLM_and_World_Action_Models_via_Plan_Latents.md
   - 亮点: 语义→空间预测→控制的异构思维链；目标图像把抽象意图接地到具体空间终态；掩码信息瓶颈设计；零样本泛化+长程规划双验证

2. **TuringSpace: Grounding Spatial Intelligence in Action with Interactive CAPTCHAs** - arXiv:2611.25387
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 交互式空间CAPTCHA, 程序化任务生成, checker+oracle, Bench=Gym, CUA评测, 空间能力五分类, SFT迁移, Minnesota+USC等
   - 文档: papers/2026-11-23_02_TuringSpace_Grounding_Spatial_Intelligence_in_Action_with_Interactive_CAPTCHAs.md
   - 亮点: 人94.1% vs GPT-6 Astra 74.1%；最强模型失败源于感知误读；开源模型推理幻觉证据为错误信念辩护；合成屏幕训练迁移真实视频+9.9

3. **Pros4D: Modeling Evolving 4D Worlds in Latent Space for Dynamic Spatial Reasoning** - arXiv:2611.19803
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 演化潜在状态, 4D潜在对齐, 观测/未来状态, 几何接地, 数据引擎, Pros4D-40K, SAM3+DA3管线, XMU+CUHK+THU+HIT
   - 文档: papers/2026-11-23_03_Pros4D_Modeling_Evolving_4D_Worlds_in_Latent_Space_for_Dynamic_Spatial_Reasoning.md
   - 亮点: 统一回顾理解与前瞻预测的单一状态链；几何推导答案+VLM只verbalize；3B模型+23.9点追平7B专用模型；Dyn-Bench 65.6/VLM4D合成75.0

4. **Spatial Foundry: A Multimodal Dataset for Spatial Intelligence** - arXiv:2611.17318
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 受控场景数据基建, 5280住宅场景, 持久实例ID, 状态编辑记录, 变量分离, GPT-6布局生成, Infinigen+Blender, 多相机同状态
   - 文档: papers/2026-11-23_04_Spatial_Foundry_A_Multimodal_Dataset_for_Spatial_Intelligence.md
   - 亮点: 把实验设计（变量分离+干预记录）引入空间数据；世界模型监督从相关性升级为因果性；可编辑源场景=数据生成器；多相机-单状态序列独家支持共享世界建模

5. **Xiaomi Auto World Model 2.0: Causal World Models for Real-World Driving and Embodied Intelligence** - arXiv:2611.01677
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 因果世界模型, WorldRec 2.0, 3DGS显式场景记忆, VTA+多视角RoPE, GLA流式推理, 物理因果数据, 三角色(模拟器/训练器/WAM内核), 1-7视角
   - 文档: papers/2026-11-23_05_Xiaomi_Auto_World_Model_2.0_Causal_World_Models_for_Real-World_Driving_and_Embodied_Intelligence.md
   - 亮点: 显式记忆+隐式补全分层硬解决长程漂移；分钟级多视角实时流式；物理因果数据从Pre-train混入；世界模型基础设施化（三角色）拐点示范

## 2026-11-25 研究的论文（精选5篇）

1. **LatentParse: Parsing Visual Latents for Multimodal Spatial Reasoning** - arXiv:2611.31021
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 免训练, 潜特征解析, CLIP/DINOv3/VGGT, 基不变工具, 跨编码器共识, 照片盲分析师, MMSI-Bench, 相机推理+19.2pp
   - 文档: papers/2026-11-25_01_LatentParse_Parsing_Visual_Latents_for_Multimodal_Spatial_Reasoning.md
   - 亮点: 特征图直接输入VLM无效（-2.6~+0.6pp）但解析为关系证据有效——潜特征是空间知识仓库但需编译为命题；VLM空间瓶颈集中在相机/自我运动推理（31.4%→50.6%）

2. **VeriWorld: A Verifiable Visual SWE-Bench for Spatial Reasoning in 3D Environments** - arXiv:2611.30226
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 交互式3D评测, 确定性验证, V/S/C匹配信息条件, 视觉-结构鸿沟, UE5, code-as-action, Lean4可解性证书, NeurIPS 2026 D&B
   - 文档: papers/2026-11-25_02_VeriWorld_A_Verifiable_Visual_SWE-Bench_for_Spatial_Reasoning_in_3D_Environments.md
   - 亮点: 证明视觉-结构鸿沟普遍存在（显式给信息远强于从画面读取）；交互协议是混淆变量——batch动作接口0.57→0.93；空间评测的SWE-Bench式黄金标准

3. **SpatialDuet: Bayesian Task Routing Between a Metric Expert and a Geometry Expert** - arXiv:2611.29168
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 贝叶斯任务路由, 度量专家, 几何专家, 对数空间池化, MBR解码, 题型校准, 零训练, VSI-Bench+3.17%
   - 文档: papers/2026-11-25_03_SpatialDuet_Bayesian_Task_Routing_Metric_Geometry_Experts.md
   - 亮点: 小型空间VLM能力结构性互补，两个冻结专家+题型路由零训练超越最佳单模型——端侧Spatial AGI的"专家组合"路线实证

4. **JEPA-Shield: Safe Diffusion Planning with Latent World Models via Conformal Shielding** - arXiv:2611.29609
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: JEPA世界模型, conformal prediction, 不确定性管道, backup shield, 扩散采样MPC, 动作块边界概率安全, VParkBench, 可编辑3DGS环境
   - 文档: papers/2026-11-25_04_JEPA-Shield_Safe_Diffusion_Planning_Latent_World_Models_Conformal_Shielding.md
   - 亮点: 潜世界模型想象不能直接证明安全——潜→任务空间翻译+conformal管道+backup shield三级处理；泊车84.4%/82.3%/99.0%零违规；"潜空间理解+显式空间验证"双层架构原则

5. **ArgsWorld: Unifying 3DGS Scene Reconstruction, Generation and Extrapolation with Autoregressive Diffusion Transformer** - arXiv:2611.28792
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 自回归扩散世界模型, 显式3DGS输出, 场景修订机制, 3D Self-Forcing蒸馏, 分布匹配监督, 跨段外推, 世界模型持久空间记忆
   - 文档: papers/2026-11-25_05_ArgsWorld_Unifying_3DGS_Reconstruction_Generation_Extrapolation_Autoregressive_Diffusion.md
   - 亮点: 世界模型同步产出显式3DGS——从视频想象器升级为空间想象器；3DGS作为世界模型持久几何记忆；冻结历史+刷新场景特征=空间信念贝叶斯更新

## 2026-11-26 研究的论文（精选5篇）

1. **Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild** - arXiv:2611.33145
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Embodied Spatial Reasoning, 3DGS Outdoor Environment, VLM Benchmark, RTK Calibration
   - 文档: papers/2026-11-26_01_Lost_on_Campus_Evaluating_Embodied_Spatial_Reasoning_VLM_Outdoor_3DGS.md

2. **RoboProbe: Benchmarking Physical Plausibility of Robot World Models** - arXiv:2611.32152
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: World Model Evaluation, Physical Plausibility, Geometric Evidence, Agentic Audit
   - 文档: papers/2026-11-26_02_RoboProbe_Benchmarking_Physical_Plausibility_Robot_World_Models.md

3. **AnyPrune: Optimization-Free Pruning for Any Feedforward 3D Gaussian Splatting Pipeline** - arXiv:2611.32735
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS Pruning, Feedforward Pipeline, Importance Scoring, Deployment Efficiency
   - 文档: papers/2026-11-26_03_AnyPrune_Optimization-Free_Pruning_Feedforward_3DGS.md

4. **GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM** - arXiv:2611.32335
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS SLAM, Panoramic Camera, LiDAR Fusion, UAV, Embedded Deployment
   - 文档: papers/2026-11-26_04_GOLD-SLAM_Gaussian_Splatting_Omnidirectional_LiDAR_Depth_SLAM.md

5. **SplatTok: Data-Driven Compression of 3D Gaussian Splats with Scene-Level Tokens** - arXiv:2611.32202
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 3DGS Compression, Scene Resynthesis Codec, Latent Search, Generative Prior
   - 文档: papers/2026-11-26_05_SplatTok_Data-Driven_Compression_3DGS_Scene-Level_Tokens.md

## 2026-11-27 研究的论文（精选5篇）

1. **SplatWAM: Splatting World Action Models for Real-Time 3D Imagination** - arXiv:2611.33467
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 高斯世界动作模型, 显式3D状态生成式动力学, 无解码器任意视角渲染, log-Euclidean协方差, diffusion/shortcut forcing, 高斯token策略, 80FPS, 1B打7B VLA
   - 文档: papers/2026-11-27_01_SplatWAM_Splatting_World_Action_Models_Real-Time_3D_Imagination.md
   - 亮点: 世界模型状态=显式高斯场——渲染快12×且策略+24.8pp；感知-想象-行动全链路共享高斯状态；"直接在3D中想象"的完整闭环原型

2. **FOCI: Trajectory Optimization on Gaussian Splats for Gaussian Robots** - arXiv:2611.33380
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 高斯重叠积分碰撞度量, 全可微轨迹优化, 姿态感知规划, 任意机器人形态, 动态环境, ETH Hutter组, ANYmal实机
   - 文档: papers/2026-11-27_02_FOCI_Trajectory_Optimization_on_Gaussian_Splats_for_Gaussian_Robots.md
   - 亮点: 环境与机器人同为高斯场——碰撞检测退化为高斯求值；"高斯机器人"愿景：3DGS从看的表示变成动的表示；数十万高斯秒级规划

3. **WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion** - arXiv:2611.34810
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 单全景世界扩展, 稀疏互补高分辨率全景, 覆盖率引导视角选择, 3DGS warp几何锚, 联合全景扩散, 诊断式全局-局部注意力, 8.6×加速
   - 文档: papers/2026-11-27_03_WorldExpand_Building_Coherent_3D_Worlds_Sparse_Joint_Panoramic_Expansion.md
   - 亮点: 中间表示的空间经济学——稀疏关键观测替代稠密视频；"在哪看"(覆盖引导)+"怎么看"(联合扩散)的分工设计；生成预算花在信息量最大的空间位置

4. **ST-SfM: Spatio-Temporal Structure-from-Motion for Initialising 4D Gaussian Splatting** - arXiv:2611.32231
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 时空SfM, 4DGS初始化, STIP+HOG3D, 对极+时间双引导匹配, union-find一致轨迹, 亚帧时间戳4D点, N3DV
   - 文档: papers/2026-11-27_04_ST-SfM_Spatio-Temporal_SfM_Initialising_4D_Gaussian_Splatting.md
   - 亮点: 把"什么在动/哪里动/何时动"写进初始化点云；几何先验前置的匹配顺序几乎消除误匹配；经典时空特征在4D重建中的再定位

5. **CoVeR: Coverage-Based Token Pruning for Multi-View 3D Reasoning in VLMs** - arXiv:2609.08345
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 多视角token剪枝, 空间覆盖率, 离散k-center, 自适应体素+FPS, Hausdorff无盲区证书, 免训练确定性, 8% token保93.5%性能
   - 文档: papers/2026-11-27_05_CoVeR_Coverage-Based_Token_Pruning_Multi-View_3D_Reasoning_VLMs.md
   - 亮点: 纯几何坐标打败所有学习式剪枝——几何是第一等信号；体素饱和上限69%的诊断；覆盖率成为空间决策的统一货币（与WorldExpand呼应）

## 2026-11-28 研究的论文（精选5篇）

1. **SpatialScout-V2: Can VLM Agents Actively Explore Real-World 3D Scenes and Localize Objects?** - arXiv:2611.26177
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 主动空间建构, 物体中心地图, 真实住宅场景, 录制视角交互探索, 三角化工具, 双轨评测(all/submitted), VLM元认知盲区
   - 文档: papers/2026-11-28_01_SpatialScout-V2_VLM_Agents_Active_Exploration_Real_3D_Scenes.md
   - 亮点: 前沿VLM主动建图最佳IoU仅22.52%——"建构型评测"暴露端到端VLM的几何硬墙；覆盖与精度解耦的诊断范式；"知道自己漏了什么"是缺失的元认知能力

2. **ArgsWorld: Unifying 3DGS Scene Reconstruction, Generation and Extrapolation with Autoregressive Diffusion Transformer** - arXiv:2611.28792
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 自回归3DGS世界模型, chunk-wise修订, 历史latent锚定, 场景特征刷新, 渲染反馈回路, 3D Self-Forcing Distillation, 三分支DMD, 断点轨迹外推
   - 文档: papers/2026-11-28_02_ArgsWorld_Unified_3DGS_Reconstruction_Generation_Extrapolation.md
   - 亮点: 重建=生成=外推的统一——喂观测即感知、喂想象即规划；场景状态"活在"去噪过程中（渲染latent再进输入的隐马状态闭环）；novel-view渲染分支提供无真值几何监督

3. **StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning** - arXiv:2611.27915
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 标定双目VLM, 分层几何监督, 跨视对应→视差→度量深度→语义grounding, 视差监督泛化性, 5条件干预实验, Stereo3D-Bench, RoboCasa +4.3pp
   - 文档: papers/2026-11-28_03_StereoVLM_Binocular_VLM_Metric_3D_Spatial_Reasoning.md
   - 亮点: "视差优于深度"——监督信号应接近观测不变量；干预式评测把"空间判断是否基于证据"变成可测实验；几何训练跨任务溢出(+3.54/+4.3pp)证明几何是地基投资

4. **VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors** - arXiv:2611.33591
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 长时程视频世界模型, 重建点云+生成网格组合表征, 网格种子连通域滤波, 物体锚定Plücker射线, 相机-物体关系, 生成帧回流更新3D记忆
   - 文档: papers/2026-11-28_04_VivaWorld_Long_Horizon_Video_World_Model_Compositional_3D_Priors.md
   - 亮点: 重建(保真)+生成(补全)互补覆盖已见/未见区域；相机运动的语义锚定(物体中心)抑制长时程漂移——空间坐标系的物体中心主义；感知与想象经显式3D状态滚动闭环

5. **Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models** - arXiv:2611.34288
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D交互预演3DIR, 响应感知物体分组, 持久抓取记忆, 接触结构精修, 预演对齐视频生成RAVG, 物理-视觉解耦, 材质/视角可编辑, 夹爪偏移-79~84%
   - 文档: papers/2026-11-28_05_RehearsalWorld_Physically_Consistent_Editable_Robot_World_Models.md
   - 亮点: 显式3D表示=可施加约束的状态空间；"共同运动"定义物体的动力学分组观；附着关系是需持久记忆的一等状态；反事实推演(改材质/视角)因解耦而廉价

## 2026-11-30 研究的论文（精选5篇）

1. **Embodied-VGGT: Preserving Reliable Local Geometry for Long-Sequence Reconstruction** - arXiv:2611.33964
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 长序列重建, 具身先验, Sim(3)对齐, 地面尺度锚, KITTI
   - 文档: papers/2026-11-30_01_Embodied-VGGT_Preserving_Reliable_Local_Geometry_Long_Sequence_Reconstruction.md

2. **Parsing Visual Latents for Multimodal Spatial Reasoning (LatentParse)** - arXiv:2611.31021
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 训练无关, 潜在特征解析, 跨编码器共识, 相机运动理解
   - 文档: papers/2026-11-30_02_LatentParse_Parsing_Vision_Latent_Features_Multimodal_Spatial_Reasoning.md

3. **A Mesh for Every Moment (MEMO)** - arXiv:2611.34939
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 动态3DGS, 逐帧网格, 高斯过程运动模型, Blender-Moments基准
   - 文档: papers/2026-11-30_03_MEMO_A_Mesh_for_Every_Moment_Dynamic_Scene_Per_Frame_Mesh_Reconstruction.md

4. **Do We Still Need Reinforcement Learning When We Can Read the World Model?** - arXiv:2611.34656
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 策略合成, 可读世界模型, LLM编码智能体, 零试错
   - 文档: papers/2026-11-30_04_Do_We_Still_Need_RL_When_We_Can_Read_the_World_Model.md

5. **Can Visual World Models See Force?** - arXiv:2611.34422
   - 相关性: ⭐⭐⭐⭐
   - 关键词: 力感知, 表征探针, 世界模型评测, VLA物理理解
   - 文档: papers/2026-11-30_05_Can_Visual_World_Models_See_Force.md

## 2026-12-01 研究的论文（精选5篇）

1. **TESLA: Native 4D Gaussian Splatting Generation with Temporally Structured Latents** - arXiv:2611.37387
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 原生4D生成, 时间结构化潜表示, 几何-外观解耦, 原生4DGS解码器, 双四元数旋转, 每高斯时间偏移, Temporal Slat DiT, 45K动画序列/108万帧
   - 文档: papers/2026-12-01_01_TESLA_Native_4D_Gaussian_Splatting_Generation_Temporally_Structured_Latents.md
   - 亮点: 绕过"视频生成→重建"中间环节直接前馈输出原生4DGS；先稀疏结构序列后稠密外观的两阶段把4D生成复杂度釜底抽薪；任意视角×任意时刻渲染——空间想象引擎表示层的原生4D样板

2. **RoboProbe: Benchmarking Physical Plausibility of Robot World Models** - arXiv:2611.32152
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 物理合理性评测, 五定律专属指标, 接触保真, 物体持存, 不可穿透, 刚性残差, 盲审agentic自审, RP-Bench 761标注, 违规帧定位, AUROC 0.894
   - 文档: papers/2026-12-01_02_RoboProbe_Benchmarking_Physical_Plausibility_Robot_World_Models.md
   - 亮点: 把"物理合理吗"编译成五个可测量的几何谓词，VLM只做局部是非判断；违规帧定位中位偏差0.5-7帧；与Gemini 4 Argon的0.828对比证明纯语义判卷不可靠——世界模型物理验收标准

3. **BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving** - arXiv:2611.36334
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 七相机环视世界模型, 状态-外观解耦, 28块因果DiT, 稀疏rig邻接注意力, 四阶段课程, Antiphon Forcing, 双角色LoRA, rotary重定基, 10.85FPS, 209s稳定rollout, 3DGS修复器
   - 文档: papers/2026-12-01_03_BoschDreams7V_Controllable_Surround_View_Video_World_Model_Long_Horizon_Driving.md
   - 亮点: 物理交给规则引擎、渲染交给DiT的双重解耦；记忆写入与去噪分声部解决负梯度对齐（late-FVD -68%）；实时七路同步超过传感器时钟——空间世界模型从论文走向产线的工业蓝本

4. **SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence** - arXiv:2611.36849
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 具身空间心智理论, 主体间空间智能, 三层14任务, 视角/可见性, 信念归因与修订, 二阶信念, 多智能体协作, VirtualHome, 1172题, VLM仅61.1%
   - 文档: papers/2026-12-01_04_SpatialToM_Multi_Agent_Theory_of_Mind_Embodied_Spatial_Intelligence.md
   - 亮点: 把空间智能定义为 egocentric→intersubjective：他人是进入被遮挡世界的认知透镜；oracle物理记录61.1%→87.1%但信念重构/知行差距仍是瓶颈——Spatial AGI路线图补上社会空间层

5. **Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning (CoDance)** - arXiv:2611.36916
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 耦合策略优化, 物理感知反馈, 分层奖励归一化, 推理器-生成器失配, 嵌套rollout信用分配, CoTracker3点轨迹reward, Physics-IQ 48.3, WorldArena 41.5%
   - 文档: papers/2026-12-01_05_Aligning_Physical_Reasoning_Video_Generation_Coupled_Reinforcement_Learning.md
   - 亮点: 揭示reasoner即encoder架构下单边更新制造失配——推理与生成必须耦合训练；物理一致性提升兑现为闭环规划成功率14.0%→41.5%，完成"物理对齐→规划效用"因果链

## 2026-12-02 研究的论文（精选5篇）

1. **ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation** - arXiv:2611.39215
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Gaussian世界模型剪枝, 动作敏感度, 雅可比随机投影, 免训练, PhysMani-Bench, 渲染质量与成功率解耦, 97%剪枝不掉点, 显存3.6→2.2GiB
   - 文档: papers/2026-12-02_01_ActPrune_Action_Sensitive_Pruning_Gaussian_World_Models_Robotic_Manipulation.md
   - 亮点: 证明剪枝世界模型的渲染质量与策略成功率几乎反转（PSNR最高10.8dB的准则成功率仅37.3%，渲染最差4.0dB的ActPrune反超全模型46.3% vs 44.7%）——空间表示该保留什么由读它的策略决定，确立"决策感知空间表示"设计公理

2. **Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation** - arXiv:2611.38702
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D具身推理链, 像素对齐3D编码, (u,v,d)统一表示, GRPO RFT, 3D可验证奖励, Robo3D-3M 3M样本, Robo3D-Bench 1400题, 零动作训练
   - 文档: papers/2026-12-02_02_Robo3D-VLM_Grounding_Embodied_Reasoning_in_3D_Robotic_Manipulation.md
   - 亮点: 首个全链路3D接地VLM（指代/功能/放置/物体轨迹/末端轨迹），Robo3D-Bench 72.0% vs 基线≤9.1%；零动作训练真机Franka 88.0%（+38点）——空间推理本身可替代动作数据成为操作泛化主引擎

3. **Structured 3D Scene Representations Improve VLM Spatial Reasoning** - arXiv:2611.38360
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 文本化公制3D清单, oracle实验, Pi3X公制重建, SAM 3开放词汇分割, 跨视角体素关联, 误差注入实验, 覆盖优先于精度, 检测指标错位
   - 文档: papers/2026-12-02_03_Structured_3D_Scene_Representations_Improve_VLM_Spatial_Reasoning.md
   - 亮点: 真值清单让Gemini 3.8 Flash从68.6%跳到94.8%（+26.2点）证明VLM缺几何不缺推理；误差注入显示漏检损失2/3增益而误检几乎无害——感知评测应以下游推理增益为准，覆盖>精度

4. **VLA³: Towards Native Spatial Super-Sensing in Vision Language Action Model** - arXiv:2611.40705
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 原生空间超感知, MoT双专家(34B MoE理解+2B稠密动作), 单阶段三目标, 稠密几何重建, flow matching, 渲染对齐Plücker, VLA-PI基线+11.67%, 文本3D数据路线证伪
   - 文档: papers/2026-12-02_04_VLA3_Native_Spatial_Super_Sensing_Vision_Language_Action_Model.md
   - 亮点: 轻量专家+重建目标在标准MoT骨干上激发原生几何能力（OOD未见物体40.91%、空间VQA 57.4、通用保持53.1）；关键对照VLA-AR3D证明文本3D数据提QA不提操作——空间能力可以是被正确目标唤醒的骨干潜能

5. **LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control** - arXiv:2611.41903
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 循环双流扩散Transformer, RGB-pointmap联合生成, stop-gradient横向, 多出口监督, Plücker射线场, RAAF渲染对齐动作场, 参数-35.7%, 策略增强+61.8pp
   - 文档: papers/2026-12-02_05_LoopCA_Joint_Embodied_4D_World_Modeling_Looped_Computation_Aligned_Camera_Action.md
   - 亮点: 把相机与动作渲染到同一像素网格解决异构条件耦合；循环多出口提供算力旋钮（两环-25.7%延迟仅损0.15dB）；生成视角使操作成功率+61.8pp——世界模型价值由下游策略提升度量

## 2026-12-03 研究的论文（精选5篇）

1. **PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes** - arXiv:2612.01495
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS SLAM在线物理建图, DINOv3特征复用, 类别先验融合, 不确定性分层, 高斯过程测量传播, 主动测量选择, 密度误差减半, <2s/场景
   - 文档: papers/2026-12-03_01_PhysMap_Online_Gaussian_Splatting_Mapping_Physical_Parameters_Interactive_Scenes.md
   - 亮点: 首个在建图过程中在线估计全场景物理参数（ρ/E/ν）的系统——一份DINOv3特征四种用途（查询/物理/材质/回环），测量像相机帧一样进入地图并用GP传播修正相似物体；空间地图从"知道在哪"升级为"知道摸起来怎样"，为世界模型提供物理接地的状态初始化器

2. **OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding** - arXiv:2612.01380
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 空间记忆分层, PSM持久几何/TSS瞬态语义, Q-Graph查询自适应图, Node/Edge/Review三Agent, Q-Release用后即弃, 渲染即记忆访问, 粒度错配, 共图公平对比
   - 文档: papers/2026-12-03_02_OnQue_Spatial_Memory_Query_adaptive_Agentic_Graphs_Streaming_3D_Visual_Grounding.md
   - 亮点: 证明语义不需要被永久缓存——几何外观是可再生证据的持久基底，语义组织是查询时临时构建、用完即弃的计算；定位精度超流式/离线基线且存储/时间/显存三降，确立"按可再生性设计空间记忆"的新范式

3. **GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation** - arXiv:2612.01342
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3DGS世界动作模型, GSVAE高斯网格压缩, 3D锚点空间对齐, 跨视角一致性约束, 3D相对注意力, 解耦flow timesteps, WAM/WM双模式, 前馈结构化高斯网格
   - 文档: papers/2026-12-03_03_GSWAM_Unified_Gaussian_World_Action_Model_Robotic_Manipulation.md
   - 亮点: 填补"3D世界模型不出动作、2D WAM没几何"的空白——动作锚定末端位置、场景latent锚定高斯patch中心，联合分布p(场景,动作)首次有了真实几何载体；网格化+VAE适配层是无序3D数据进入生成模型的可行通路，3D锚点正在成为空间智能的主键

4. **SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents** - arXiv:2612.02447
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 免训练空间agent, 确定性几何委托, 共享prefill并行投票, 单趟重建跟踪(DA3+SAM3.1), 视点中心文本图, 4B七基准第一52.8%, 快2.7-10.6×, PawPrints基准
   - 文档: papers/2026-12-03_04_SpatialPaw_Delegating_Spatial_Reasoning_Fast_Lightweight_Training_Free_Agents.md
   - 亮点: 定量揭示小模型agent约50%步骤报错且修订失效、大模型解码主导延迟——解法是删除代码环节：VLM只输出几token选择，几何全委托确定性模块；2B管线≈4B基座证明架构收益大于参数收益，端侧Spatial AGI应"职责最小化+确定性委托"

5. **LeanWAM: Lean Imagination for Efficient World Action Model Training** - arXiv:2612.02077
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: WAM训练效率, future token层旁路, 边界锚定路由(头2+尾K-2), U形层敏感度, 线性readout证据链, 零新增参数, 训练推理同构, 三范式通用, GFLOPs-2.04×
   - 文档: papers/2026-12-03_05_LeanWAM_Lean_Imagination_Efficient_World_Action_Model_Training.md
   - 亮点: 指出WAM训练的future token全深度处理是从视频生成继承的结构性冗余——观测流是空间知识载体（全程精炼）、未来流是消费者（浅进深出）；联合/逆动力学/纯表示三范式通用省2×算力且成功率持平或更高，确立"模态角色决定计算深度"的多流架构设计定律

## 2026-12-04 研究的论文（精选5篇）

1. **WAMderer: Spatially Grounded World-Action Model for Coherent Traversals** - arXiv:2612.04359
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界动作模型, 图像对齐Plücker raymap动作token, 共享3D RoPE跨模态对齐, 几何引导残差一致性, 目标相对监督, 视频动作一致性度量, CARLA穿越数据集
   - 文档: papers/2026-12-04_01_WAMderer_Spatially_Grounded_World_Action_Model_for_Coherent_Traversals.md
   - 亮点: 点破"视觉可信≠几何一致"的WAM隐疾——生成的相机轨迹与视频恢复运动不一致；用共享VAE编码raymap让动作模态复用视频DiT先验、共享RoPE解决异分辨率空间对应、潜在残差层几何约束保留视角相关效应；把"空间对齐"变成可训练损失+可评测指标（轨迹比对），是动作-观测联合生成的完整性模板

2. **SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion** - arXiv:2612.03074
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Real2Sim2Real, 3DGS数字孪生, test-time training, 人形步行, 逐材质摩擦, TSDF碰撞mesh, 涌现避障行为, Unitree G1真机
   - 文档: papers/2026-12-04_02_SplatSlopes_Real2Sim2Real_RGB_D_Test_Time_Training_Humanoid_Locomotion.md
   - 亮点: 手机拍摄93分钟→splat+mesh+材质摩擦的现场数字孪生，test-time微调让人形策略成功率平均+23pp且跨策略/跨环境泛化（在合成测试上也赢）；avoid-leaves只靠RGB在未见场景绕障并经遮挡实验排除位置记忆——空间的外观、几何、物理三层可用一部手机捕获，证明"到哪儿学哪儿"的TTT闭环已工程可行

3. **DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?** - arXiv:2612.04225
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界模型域偏移, 受控场景偏移基准, turn-response控制保持度, LoRA轻量适应, 8 episodes/2%更新, 跨三骨干一致性, PSNR/LPIPS恢复量化
   - 文档: papers/2026-12-04_03_DoomShift_How_Much_Adaptation_Do_World_Models_Need_Under_Domain_Shift.md
   - 亮点: 首个在同一游戏内换地图、用录制帧给世界模型打分的受控基准——物理不变只变场景时，三骨干一致"保留控制、丢失外观"（PSNR掉2.8-3.3dB、turn-response保持）；rank-16 LoRA在8个episode、2%原更新量上恢复72-76% LPIPS且一半收益来自前150-250 updates；世界模型现场校准从研究问题变成运维问题

4. **JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback** - arXiv:2612.04116
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 均匀监督问题, JEPA潜在世界模型, 条件流匹配多假设, MLLM结果评判, JudgeGRFO组内相对反馈, 选择性反馈拒收, EgoDex/Physion/Maze
   - 文档: papers/2026-12-04_04_JudgeJEPA_Outcome_Aware_Latent_World_Modeling_Group_Relative_Feedback.md
   - 亮点: 命名并形式化"均匀监督问题"——逐点回归对接触点小误差与背景大误差一视同仁，稀释任务关键的空间交互信号；解法是让模型想象K个候选未来、渲染后果交给MLLM+几何反馈做组内相对评判、reward-weighted flow matching把结果级监督传回JEPA预测器；失败假设经对比产生监督，"预测-评判-改进"闭环在四基准SOTA

5. **Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models** - arXiv:2612.03325
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: VLA背侧通路, 类型化隐状态读出(Point/OFG/VTG), 无文本flow动作专家, 语言仅以几何到控制, 契约式教师, 接口因果消融, SimplerEnv WidowX 78.1% SOTA
   - 文档: papers/2026-12-04_05_Beyond_Text_Coordinates_A_Dorsal_Pathway_for_Vision_Language_Action_Models.md
   - 亮点: 把神经科学腹侧/背侧双通路转译成VLA架构原则——冻结VLM管识别推理、轻量头从隐状态直接解码类型化几何、动作专家零文本输入；移除类型化token掉25-44点、不用它们训练的专家80.8%→9.0%，证明几何接口是通路而非辅助件；比文本坐标解码快6.7-6.9×，真机同法同数据超π0.5达28点

## 2026-12-06 研究的论文（精选5篇）

1. **Embodied AI Progress Meta-Analysis: An Elo-Scale View** - arXiv:2611.37509
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 具身智能元分析, Elo量表, 两代模型断层, 6个月复利, 10倍加速, 能力前沿外推, 评测方法学, 大厂集中
   - 文档: papers/2026-12-06_01_Embodied_AI_Progress_Meta_Analysis_Elo_Scale.md
   - 亮点: 用Elo量表统一度量具身智能进展，实证两代模型断层与6个月翻倍的10倍加速复利；把"多快才算快"从直觉变成量表；为Spatial AGI投资/研究节奏提供宏观坐标系

2. **Splagent: 3DGS-Guided Agentic Scene Discovery and Reconstruction** - arXiv:2612.03734
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: agent式场景发现, 3DGS引导, 分层度量, 补集覆盖率, 关键帧审计, 观测预算, ScanNet++, 防侥幸重建
   - 文档: papers/2026-12-06_02_Splagent_3DGS_Guided_Agentic_Discovery_Reconstruction.md
   - 亮点: 把"该重建什么"交给agent增量决定并用可执行的覆盖判据审计每一步——发现-审计闭环；补集覆盖率与关键帧判据把"拍够了没"变成几何问题；与ROAM的A/N/S、UA-WMP的可靠性共同构成2026"证据主义"浪潮

3. **UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion** - arXiv:2612.04822
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 感知不确定性, 置信度头, posterior-prior KL, 置信度加权聚合, 风险-速度惩罚, RSSM, 四足运动, Tilt/Crawl
   - 文档: papers/2026-12-06_03_UA-WMP_Uncertainty_Aware_World_Models_Perceptive_Legged_Locomotion.md
   - 亮点: 四处外科手术式修改让世界模型运动策略"知道自己看没看清"——置信度头逐像素标注深度可靠性、KL分歧从训练正则升格为策略输入、不确定+高速时重罚；感知关键地形（Tilt/Crawl）收益最大；"疑空间"元认知进入空间运动控制

4. **CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting** - arXiv:2612.05662
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 前馈3DGS, 角度覆盖采样ACS, Scene-Ray RoPE, 角度偏置, 支架间距缩放, 几何外观耦合, 固定基元预算, DL3DV
   - 文档: papers/2026-12-06_04_CoReSplat_Coverage_Aware_Scaffold_Refinement_FeedForward_3DGS.md
   - 亮点: 把"有限查询预算花在哪"形式化为纯几何问题——贪心最远角采样直接以图像空间覆盖为目标；SR-RoPE一个旋转算子双坐标系（自注意力全局位置/交叉注意力相机局部方向）；DL3DV全配置LPIPS最低、PSNR+1.19~1.72dB；空间表征经济学成为一等研究问题

5. **ROAM-Bench: Evaluating Embodied Active Spatial Intelligence through Evidence Verification** - arXiv:2611.33143
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 具身主动空间智能, 证据核查, A/N/S三层, 严格任务成功, 失败模式分类学, 仿真oracle, 250任务, Isaac Sim
   - 文档: papers/2026-12-06_05_ROAM-Bench_Embodied_Active_Spatial_Intelligence_Evidence_Verification.md
   - 亮点: 用仿真oracle把"结果正确A"与"必需证据N"分开审计（T=A·N），暴露7个前沿VLM的侥幸正确与推理失败两种病；人类84%严格成功且零侥幸；评测从"看答案"走向"审过程"，证据核查成为具身评测新标准

## 2026-12-05 研究的论文（精选5篇）

1. **MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models** - arXiv:2612.02737
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 运动几何鸿沟, 轨迹等价性基准, 多视角受控渲染, ego/exo参考系变换, MapMaker几何文本地图, 外观捷径诊断, Guibas组
   - 文档: papers/2026-12-05_01_MEANDER_Diagnosing_and_Bridging_the_Motion_Geometry_Gap_in_VLMs.md
   - 亮点: 同一3D轨迹7相机5环境受控渲染，干净分离外观/视角因素——前沿VLM外观不变>97%但视角变换大幅掉分、开源4B-30B在随机线以下、所有模型偏屏幕空间描述；MapMaker把运动编译成结构化文本地图，zero-shot+6.8p并泛化到6个外部导航驾驶基准（+5.8p）；为Spatial AGI提供"控制外观变量的评测之镜"和"几何前端+语言后端"架构证据

2. **ENACT: Single-Image Human-Scene Interaction Motion from Language via Foundation-Model Orchestration** - arXiv:2612.02234
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 基础模型编排, 单图HSI运动合成, VLM关键帧解析, affordance snapping, 接触优化, 约束运动扩散, training-free
   - 文档: papers/2026-12-05_02_ENACT_Single_Image_Human_Scene_Interaction_Motion_from_Language.md
   - 亮点: "瓶颈是组合不是能力"——一个VLM+七个冻结专家（MoGe/Grounded-SAM/SAM 3D/FLUX/GVHMR/InteractVLM/Kimodo）从单图+文本合成场景感知全身交互运动，穿透率与脚滑动优于用完整3D场景训练的基线；VLM只管语义、几何交给优化器的分工，与ReKep范式呼应，是编排式空间智能的标杆案例

3. **EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments** - arXiv:2612.03496
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 物理高斯世界, 所见即所触, 共享协方差渲染与接触, EF形状定律, 窗口化多分辨率MPM, 消费级多GPU协同, 弹塑性数字孪生
   - 文档: papers/2026-12-05_03_EPGS_World_Contactable_Physical_Gaussian_Worlds_Real_Time_Robot_Simulation.md
   - 亮点: 渲染与接触共享同一演化协方差（"what you see is what you touch"），EF定律从数学上禁止塑性剪切拉长高斯（1.5 vs 18.3）；窗口化多分辨率+移动活跃窗口保留永久车辙印痕；4×RTX 4090无P2P实时弹塑性交互——空间表示从视觉层升级到物理层，有记忆的物理空间

4. **GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos** - arXiv:2612.04905
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 前馈4D重建, 单目视频, 显式时间属性(时间步/寿命/速度), 双头几何外观解耦, 选择性寿命约束, 交替注意力, 实时动态NVS
   - 文档: papers/2026-12-05_04_GAMMA_Feed_Forward_4D_Gaussian_Reconstruction_Monocular_Videos.md
   - 亮点: 把VGGT式前馈革命推进到动态场景——共享静态重建主干+显式时间参数（t_i/l_i/v_i/ω_i），数秒单次前向取代小时级逐场景优化；选择性寿命约束让原语在运动不连续处"生灭"，用表示拓扑变化吸收遮挡与消失；仅位姿单目视频即可训练，动态空间感知可规模化的关键组件

5. **StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting** - arXiv:2612.05243
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 4D占用预测, 直接4D场建模, 结构化4D高斯, 任意时刻并行采样, 无自回归rollout, 规划感知双向耦合, 自车相对坐标系
   - 文档: papers/2026-12-05_05_StreamOcc_4D_Gaussian_Splatting_Stream_Occupancy_Forecasting.md
   - 亮点: 世界模型的务实形态——未来不是帧序列而是显式可查询的时空场：带时间中心/时长/平面速度的4D高斯覆盖整个预测区间，任意时刻并行采样、零rollout误差累积；规划嵌入反向条件化场景精炼实现感知-规划统一；Occ3D-nuScenes SOTA + 8.0 FPS，与GAMMA/EPGS-World共同指向"显式4D高斯场"作为Spatial AGI统一世界表示

## 2026-12-08 研究的论文（精选5篇）

1. **Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds** - arXiv:2612.07009
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 视频世界模型, 几何脚手架, 体素特征记忆, 先存在后观看, 重访一致性, 决策级世界状态外置, Scene Harness, Meta
   - 文档: papers/2026-12-08_01_Being_Before_Seeing_Persistent_Video_Worlds_Geometric_Scaffolds.md
   - 亮点: "commit to existence before appearance"——生成前固定显式3D脚手架，深度控制视角、体素面按几何地址存储生成特征，从结构上斩断"生成→估计→记忆→生成"误差复利回路；重访LPIPS大幅优于SolarWM/MosaicMem，相机精确跟踪；同一世界状态支撑编辑/物理仿真/多人共享/游戏逻辑；Scene Harness轻量LLM五分钟建500m tile——空间即记忆索引、几何即存储结构

2. **Beyond Pixels: Grounding Video World Models with State-Centric Information** - arXiv:2612.07837
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 状态中心世界模型, SCWM状态-渲染解耦, DSWM双流独立噪声, 逆渲染, 混合监督, LLM状态数据增强, 状态空间物理指标, Kyutai
   - 文档: papers/2026-12-08_02_Beyond_Pixels_Grounding_Video_World_Models_State_Centric_Information.md
   - 亮点: 受控研究证明显式状态四重红利——小模型学动力学（策略可完全绕过像素训练）、状态空间可解释物理指标、LLM直接编辑117维状态注入先验/纠正策略偏置、双流独立噪声支持逆渲染+混合监督；仅10%配对数据即达全配对性能（gFID差0.4）；认知与感知的算力分层范式，世界状态不要藏在黑盒潜码里

3. **T4D: Comprehending the Dynamic World with MLLMs** - arXiv:2612.07012
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 动态空间智能, 4D空间推理基准, 六维分类(D1-D6), ego-exo配对视角迁移, 实例级3D轨迹, PAF位置寻址融合, TAP轨迹对齐训练, CUHK
   - 文档: papers/2026-12-08_03_T4D_Comprehending_Dynamic_World_MLLMs.md
   - 亮点: 首个自顶向下组织的动态空间智能体系——10任务/3250专家审核QA含配对跨视角迁移；物理可检验QA自动管线同产600K训练对；诊断出"轨迹token无图像地址→cross-attention匿名化"失败机制，PAF持久图像平面地址+TAP关闭2D捷径；"几何信息要有地址、有监督才会被使用"——感知-语言接口设计的普适教训

4. **GazeWAM: Intent-Aware Egocentric World Action Models** - arXiv:2612.06653
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 自我中心WAM, 自然视线意图预测, gaze双通道条件(语义裁剪+3D RoPE占位), 决策级评估, look-only负例, Cosmos3双塔, Meta
   - 文档: papers/2026-12-08_04_GazeWAM_Intent_Aware_Egocentric_World_Action_Models.md
   - 亮点: 首个从自然gaze读意图的WAM——0.75s过去(视频+头腕+视线)预测2s未来，无指令无旁白；≥3干扰物更近时正确抓取53.9%→61.9%(+8.1)、误伸14.7%→11.1%；只看过去的性能≈给定未来动作旁白——"意图写在眼睛里"；look-then-touch/look-only决策级评估树立运动预测新标准；主动式空间智能的第一块实测基石

5. **Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation** - arXiv:2612.04915
   - 相关性: ⭐⭐⭐⭐
   - 关键词: training-free世界生成, 3DGS扩展, 累积世界条件化, 放大率三分区, VLM一致性检验, 局部修复, 自由空间剪枝, 检查驱动步长
   - 文档: papers/2026-12-08_05_Wayfarer_Expanding_Explorable_3D_Worlds_Consistency_Driven.md
   - 亮点: 一致性从事后指标升级为全程控制信号——放大率m(x)量化"旧观察值多少信任"（保留/补细节/新建），重投影像素替代模糊渲染作条件，VLM物体级两段检验+整体布局检验+3D自由空间剪枝；长路线保持质量而视频方法退化；"生成-检验-修复"循环是空间内容工业化的质检雏形，观察成熟度可直接迁移为空间记忆置信分层

## 2026-12-09 研究的论文（精选5篇）

1. **UniWAVE: Unifying World as Video for Embodied Intelligence** - arXiv:2612.11656
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 世界动作模型, 动作视频化, 三正交平面投影, 相机解耦, 双臂chunk打包, 点图模态, flow matching统一架构, 闭环控制, HKUST+KlingAI
   - 文档: papers/2026-12-09_01_UniWAVE_Unifying_World_as_Video_for_Embodied_Intelligence.md
   - 亮点: 把动作"翻译"成保持时空连续性的视频语言——机器人坐标系三平面投影+双臂N步chunk单帧打包，无需具身预训练/相机标定/动作专家，单架构统一闭环策略+动作条件世界建模+逆动力学；RoboDojo 21.11%超过带预训练基线、延迟远低于Action Images；"空间知识迁就视频先验"的隐式派极致之作

2. **GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation** - arXiv:2612.11564
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 几何能量监督, ESDF梯度修正目标, 轨迹空间DAgger聚合, 无参考轨迹训练, 迭代路点精化, 冻结π0.5主干, 训练贵推理便宜, Manocha组
   - 文档: papers/2026-12-09_02_GEAR-Nav_Geometric_Energy_Guided_Vision-Language_Navigation.md
   - 亮点: 不用一条示范或规划轨迹——ESDF能量梯度+line search作为路点修正监督，配合模型诱导中间路径的DAgger式聚合，把预训练VLA蒸馏成避障导航策略；14步精化中位终点距离8.87m→1.26m，真实世界86.7%逼近VEGA的90.0%且无碰撞间隙反超6.7cm；"解析几何当教师、纯前馈做部署"的蒸馏范式

3. **Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World** - arXiv:2612.11498
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: sim-to-real人形基准, 真实场景3DGS+LiDAR重建, 1K五类材料交互资产, Humanoid Composer agentic示范生成, 跨场景泛化, 任务进度指标, G1+H2跨具身, NTU
   - 文档: papers/2026-12-09_03_Humanoid_World_Humanoid_Loco-Manipulation_Sim-to-Real_Benchmark.md
   - 亮点: 50个真实场所毫米级几何+3DGS外观双通道重建、100任务/两具身/三档泛化协议，coding agent零遥操作生成物理验证示范；残酷发现：VLA/WAM训练场景会搬篮子、未见场景0%，跨房间任务50试2成——"现有模型学会的是场景，不是空间"，跨场景泛化被确立为Spatial AGI头号公开问题

4. **STEMFly: Enhancing UAV Vision-Language Navigation via Sensor Grounding, Temporal Diversity and Episodic Memory** - arXiv:2612.11683
   - 相关性: ⭐⭐⭐⭐
   - 关键词: UAV-VLN, 传感器语言化SAPI, 时间多样性帧选择TDFS, 情景记忆终止验证MASV, 假阳性终止, 免训练上下文工程, OpenUAV基准修正, HIT深圳+鹏城实验室
   - 文档: papers/2026-12-09_04_STEMFly_UAV_Vision-Language_Navigation_Sensor_Temporal_Memory.md
   - 亮点: 更弱主干（LLaVA-1.5-7B）超越Qwen-2.5-3B驱动的TravelUAV——SR+7.89%/SPL+6.32%/导航误差-9.25m；三个免训练模块证明"上下文工程>主干规模"：连续传感翻译成文本、帧选择按信息增量、终止决策要求检测+记忆相似度双重证据；并顺带修正OpenUAV标注，树立基准自审先例

5. **SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation** - arXiv:2612.11628
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 显式3D空间理解, ManiSpatial-565K轨迹对齐空间QA, 约束唯一性设计, 空间答案条件化动作, 双流MoT逐层K/V, VGGT几何注入, 渐进三阶段训练, SimplerEnv-Spatial基准, 反事实答案干预
   - 文档: papers/2026-12-09_05_SpaVLA_Explicit_3D_Spatial_Understanding_to_Robotic_Manipulation.md
   - 亮点: 把空间理解做成控制信号——56.5万条与轨迹对齐的3D空间QA教会VLM"说出"空间关系，答案经逐层K/V硬连接驱动动作专家；SimplerEnv-Spatial 65.6% vs 基线37.3%，真实20cm目的地偏移下68.8%而基线全灭；反事实干预证明答案因果地steering动作——显式空间理解从能力变接口再变控制信号

## 2026-12-09 研究的论文（补充批次 · 恢复日1，与凌晨批次并存）

1. **Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World** - arXiv:2612.11498
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: LiDAR+3DGS 数字孪生, humanoid loco-manipulation benchmark, sim-to-real (Pearson 0.910), 空间泛化五轴 (V/S/G/I/C), 物理验证技能库
   - 机构: NTU MARS Lab, Singapore's Embodied AI Centre 等
   - 文档: papers/2026-12-09_01_Humanoid_World.md

2. **E0.5: Scalable World-Action Modeling on 3D Foundation Models through Future Geometry Prediction and Backbone Mixtures** - arXiv:2610.36011
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: geometry-native WAM, 3D foundation model backbone (VGGT-Omega), future geometry prediction, noise-level backbone mixture routing, RoboTwin 84.60%, 无具身预训练
   - 机构: X-Era AI Lab (零念时代), 中山大学 等
   - 文档: papers/2026-12-09_02_E0.5.md

3. **UniWAVE: Unifying World as Video for Embodied Intelligence** - arXiv:2612.11656
   - 相关性: ⭐⭐⭐⭐
   - 关键词: video-only WAM, 正交三平面投影动作视频, unified flow-matching, 零动作专家/零IDM, 闭环控制, 803ms 推理
   - 机构: HKUST, KlingAI Research (快手可灵)
   - 文档: papers/2026-12-09_03_UniWAVE.md

4. **Despa: Resolving Spatial Collapse in VLMs via Depth-Grounded Geometry** - arXiv:2612.09691
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Spatial Collapse (空间塌缩), GPE 几何位置嵌入, DoPE 深度RoPE通道, 度量空间推理, SpaBench/SpaDataset, 4B 碾压 235B
   - 机构: Alibaba Token Hub, 上海交通大学, 浙江大学
   - 文档: papers/2026-12-09_04_Despa.md

5. **SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation** - arXiv:2612.11628
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 显式3D空间理解→操作, VGGT 几何融合, ManiSpatial-565K 空间QA, 答案条件化 flow-matching 动作专家, SimplerEnv-Spatial 65.6, 可审计空间接口
   - 机构: 上海人工智能实验室, 浙江大学, 复旦大学 等
   - 文档: papers/2026-12-09_05_SpaVLA.md

## 2026-12-10 研究的论文（精选5篇）

1. **WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild** - arXiv:2612.11709
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: 3D Grounding, VLM, Monocular 3D Detection, Zero-target Rejection
   - 文档: papers/2026-12-10_01_WorldGround3D_Any-Prompt_Monocular_3D_Grounding_in_the_Wild.md

2. **EVA: Geometry-Grounded Sparse Planning for Robotic Manipulation** - arXiv:2612.09399
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Robotic Manipulation, VLM Agent, Metric 3D Grounding, Sparse Planning
   - 文档: papers/2026-12-10_02_EVA_Geometry-Grounded_Sparse_Planning_for_Robotic_Manipulation.md

3. **Redraft, Don't Resample: When Test-Time Compute Scales in Generative 3D Reconstruction** - arXiv:2612.01457
   - 相关性: ⭐⭐⭐⭐⭐
   - 关键词: Test-Time Compute, Generative 3D Reconstruction, VLM Editing, Coverage Analysis
   - 文档: papers/2026-12-10_03_Redraft_Dont_Resample_Test-Time_Compute_Scales_in_Generative_3D_Reconstruction.md

4. **Send Probabilities, Not Answers: False Alarms Compound in Multi-Camera VLM Agent Teams** - arXiv:2611.38272
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Multi-Agent VLM, Multi-View, Distributed Detection, Probability Fusion
   - 文档: papers/2026-12-10_04_Send_Probabilities_Not_Answers_False_Alarms_Compound_in_Multi-Camera_VLM_Agent_Teams.md

5. **Quantitative Motion Memory: Enabling Vision-Language Models to Measure Motion Across Videos and Time** - arXiv:2611.37019
   - 相关性: ⭐⭐⭐⭐
   - 关键词: Motion Quantification, VLM Tools, Motion Records, Temporal Search

