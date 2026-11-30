> Text extraction of the original DOCX file ISAR_GSD_CODEX_NEW_SESSION_HANDOVER_20261125.docx. This is not the original DOCX binary.

<PARSED TEXT FOR PAGE: 1 / 7>
                     ISAR-GSD 新 Codex 会话研究交接文档
交接日期： 2026-11-25（Asia/Shanghai）
项目： ISAR-GSD
当前工作线： Track 2 — 模型数学推导与创新优化
当前唯一待执行任务： D1 — RGB 通道退化与辐射强度-GSD 组内关系诊断
当前阶段状态： H1 的 F1–F5 已完成；D1 尚待新 Codex 会话启动
重要： 本文用于新 Codex 会话接手服务器执行工作。Codex 负责源码/数据审计、实现、测试和执行；科学问题判断、数学推
导、模型创新方向由研究负责人和 ChatGPT 共同审查，Codex 不得自行决定创新方向。




0. 新会话首先要做什么
新 Codex 会话启动后，先阅读并遵守以下文件，不要直接开始写代码：
1.   ISAR_GSD_CODEX_NEW_SESSION_HANDOVER_20261125.md（本文）
2.   ISAR_GSD_D1_CHANNEL_RADIOMETRY_DIAGNOSTIC_TASKBOOK_20261125.md
3.   CODEX_D1_CHANNEL_RADIOMETRY_PROMPT_20261125.md
4.   ISAR_GSD_H1_AUTOMATION_EVIDENCE_PACKAGE_v3.zip（仅在需要核验 H1/F4 历史证据时读取）


其中：
    本交接文档负责说明项目背景、当前状态、工作分工和接手顺序；
    D1 专项任务书是 D1 的详细技术规范；
    Codex Prompt 是简短启动指令；
    H1 V3 ZIP 是已经完成的历史证据包，不是要求重新执行的任务。

新会话的第一条实际工作： 确认以上文件可读取、服务器工作区可访问、D1 输出目录尚未被占用，然后按 D1 任务书进行只
读预检。预检通过后执行 D1。不要重复 F1–F5。



1. 项目目标与研究主线
项目目标是研究 ISAR 图像中 GSD（Ground Sampling Distance，地面采样距离）的连续估计问题，尤其关注未见 GSD 的泛
化能力。研究目标不是单纯提高已见尺度测试精度，而是建立可解释、可验证、能经受论文审查的几何尺度表征与估计方法。
项目分成两条相互独立但最终衔接的主线。


Track 1：正式论文实验线（冻结）
正式基线为：
    9.16 Original
    11.9 V3 Canonical

根据项目负责人提供的进度，正式线已经完成六种模型、三个随机种子的正式对比实验，以及消融、LOSO、Bootstrap、统计
分析和效率比较。
原则：
    正式基线和既有正式结果冻结；
    不得因 Track 2 的探索性发现而擅自修改正式模型、训练配置或正式结果；
    后续如需修改，必须由研究负责人明确授权，并作为独立版本记录；

                                ISAR-GSD Codex New Session Handover | 1
<PARSED TEXT FOR PAGE: 2 / 7>
    0.15 m/px 是正式 Unseen 测试尺度，严禁用于新模型训练、验证、调参、模型选择或任何探索性分析。


Track 2：模型数学推导与创新优化线（当前主线）
当前目标是弄清楚模型应该学习什么信息，以及现有方法为什么没有稳定利用跨尺度几何关系。
主要研究主题：
5.   9.16 Original 的真实网络结构和信息流；
6.   P2、P6、P7、P11 历史实验；
7.   UPGC 与 Geometry V2 的数学假设、代码实现及失败原因；
8.   关键点定位与跨尺度几何一致性的关系；
9.   同一仿真状态组不同 GSD 图像的几何变换规律；
10. GSD 与物理尺度的可辨识性；
11. 辐射强度、图像背景、预处理和潜在 shortcut；
12. 新模型结构、数学约束和损失函数。

CSGE-Net 只是此前讨论过的候选方向，尚未被证明具有创新性，也没有正式确定为新模型。不能将候选名称当成已成立的研
究贡献。



2. 研究协作分工

ChatGPT / 研究负责人负责
    科学问题分析和创新性审查；
    国内外论文检索、方法比较；
    数学推导和物理几何分析；
    现有模型缺陷诊断；
    新模型结构与损失函数设计；
    Codex 技术实现方案审查；
    对实验结果进行独立解释和复核。


Codex 负责
    服务器源码检索和历史代码恢复；
    数据、坐标、标签和预处理审计；
    按已批准方案实现代码；
    单元测试、运行诊断和统计分析；
    日志、配置、哈希和证据归档；
    将事实、异常和结果准确报告给研究负责人。

Codex 不得自行决定模型创新方向、擅自改变数学假设、挑选有利指标或把负结果包装成成功。



3. H1 历史审计状态：F1–F5 已完成
H1 的任务是验证同一仿真状态组跨 GSD 图像的横向结构对应关系，以及背景、插值、边界和辐射统计对该关系的影响。


3.1 当前权威证据包
文件名：
ISAR_GSD_H1_AUTOMATION_EVIDENCE_PACKAGE_v3.zip

SHA256：
346d8c6abc37ded35d6dcc1d5f773ba4f55e69f1a318f2d4fb814e4b0c9e648d

                                   ISAR-GSD Codex New Session Handover | 2
<PARSED TEXT FOR PAGE: 3 / 7>
V3 证据包状态：
    F1–F5 全部完成；
    F5 V2 是当前有效版本；
    F5 V1 的 ROBUST_SUPPORT 已标记为 SUPERSEDED；
    当前结论为 LIMITED_SUPPORT；
    流水线状态为 STOPPED_FOR_HUMAN_REVIEW；
    V3 已补齐历史依赖和控制元数据，作为 H1 当前正式归档版本。


3.2 F1–F5 工作概览
阶段                                        研究内容                              当前状态
F1                                        同状态与不同状态组负对照                      完成
F2                                        有效散射区域与背景敏感性分析                    完成
F3                                        插值、严格有效域、边界与抗混叠分析                 完成
F4                                        RGB 通道和辐射统计分析                     完成，但通道统计存在明显缺失
F5                                        综合证据判断与限制条件                       完成，结论 LIMITED_SUPPORT



H1 当前科学表述应保持克制：
在当前 V3 Canonical 数据生成和预处理条件下，同一仿真状态组的跨 GSD ISAR 图像存在稳定的横向各向异性结构对应关
系；已知 GSD 比例的 x-only warp 在同状态配对上的结构相似性收益高于匹配的不同状态组负对照。该经验关系在本次严格
有效域和固定抗混叠敏感性分析下保持，但仍受到背景区域贡献、RGB 通道缺失和辐射强度捷径风险的限制。

不能把它写成已经证明的普遍 ISAR 物理定律，也不能据此声称单幅图像绝对 GSD 已经可辨识，更不能声称新模型已经有效。


3.3 H1 主要证据摘要
    F1：992 个 matched blocks、3,968 次平衡配对评估、18 个分层；36/36 个 DID 分层置信区间下界大于零。
    F1 平均 DID：DID10 约 0.23930；DID12 约 0.25894。
    F2：Active 和 Background 区域均保留正向 x-only warp 增益；不能简单声称只有强散射中心携带跨尺度信息。
    F3：原始插值、严格支持域和抗混叠分析中，主要增益方向保持。
    F4：共 1,754 张批准图像、2,000 个 positive pairs、6,000 行 channel metrics、108 行 channel bootstrap；通道有效
     覆盖不完整。
    F5：因 F4 通道证据存在非有限结果，最终从 V1 ROBUST_SUPPORT 修正为 V2 LIMITED_SUPPORT。

以上是历史摘要。任何需要精确复核的数字都应回到 V3 ZIP 内的原始 CSV、报告和 manifest，不要只引用交接文档。


3.4 H1 自动化当前状态
V3 中 PHASE_STATE.yaml 记录：
    pipeline_status = STOPPED_FOR_HUMAN_REVIEW
    last_completed_phase = F5
    current_phase = null
    final_decision = LIMITED_SUPPORT
    F5 V2 = CURRENT
    F5 V1 = SUPERSEDED

H1 自动化不应继续执行。不要重新启动 H1 Automation，不要重跑 F1–F5，不要为了“确认完成”重新读取全部图像。



4. 当前唯一任务：D1 通道退化与辐射强度捷径诊断

4.1 任务定位
D1 是 H1 之后 Track 2 的定向诊断任务。它不是模型训练，不是正式论文基线实验，也不是新模型开发。
                                        ISAR-GSD Codex New Session Handover | 3
<PARSED TEXT FOR PAGE: 4 / 7>
D1 只回答两个问题：
D1-A：F4 的 G/B 通道为何出现大量 NaN？
   原始图像通道是否高度稀疏；
   p1–p99 robust normalization 是否退化；
   RGB 解码/颜色模式转换是否有问题；
   Sobel 梯度能量是否为零；
   NCC 分母是否为零；
   正反方向单侧 NaN 是否被 nanmean 合并掩盖；
   有限 B 通道结果是否由少量非退化图像或单向有效 pair 驱动。

D1-B：同一状态组内部，辐射统计是否随 GSD 系统变化？
   区分 between-group 与 within-group association；
   检查 raw mean、raw std、raw p99 以及各通道统计；
   采用 group fixed effect / within-group demeaning；
   使用 group-cluster bootstrap；
   判断辐射幅值是否为潜在 GSD 相关线索。

D1 不训练任何预测器，不证明模型已经使用 shortcut，也不将相关性解释为因果关系。


4.2 D1 当前前置线索（必须重新核验）
以下数字来自 V3 F4 表格和此前初步复核，只是 D1 的动机，不是 D1 最终结论：
指标                                                    初步 V3 统计
F4 图像数                                                1,754
F4 positive pairs                                     2,000
R 通道有限 pair 指标                                        2,000 / 2,000
G 通道有限 pair 指标                                        746 / 2,000
B 通道有限 pair 指标                                        7 / 2,000
Channel bootstrap 有限分层                                R 36/36；G 36/36；B 8/36
B 通道 p50=0 图像数                                        1,754（待 D1 直接复核）
B 通道 p99=0 图像数                                        1,736（待 D1 直接复核）
G 通道 p50=0 图像数                                        1,754（待 D1 直接复核）
G 通道 p99=0 图像数                                        699（待 D1 直接复核）
R 通道 p99=0 图像数                                        0（待 D1 直接复核）



V3 run_analysis.py 中的 robust_normalize() 按通道计算 p1/p99：
   若 high > low，按 (x-low)/(high-low) 归一化并裁剪到 [0,1]；
   否则通道输出保持全零。

因此 p1=p99 可能导致归一化后全零，继而 Sobel 梯度能量为零，NCC 可能产生 NaN。这是待验证的机制，不应提前当作所
有 NaN 的既定根因。
初步组内去均值相关（log GSD 与统计量）：
Split / Class                       raw_mean 组内相关                         raw_std 组内相关
Train / Aura                        -0.977                                -0.979
Train / TG                          -0.944                                -0.912
Validation / Aura                   -0.978                                -0.991
Validation / TG                     -0.944                                -0.869



这些数值是探索性复核。D1 必须从批准图像重新计算并用 group-cluster bootstrap 给出不确定性。不要将这些相关系数直接
写成最终结论。




                                  ISAR-GSD Codex New Session Handover | 4
<PARSED TEXT FOR PAGE: 5 / 7>
5. D1 数据边界与服务器位置

5.1 允许的数据
只允许 V3 Canonical Train/Validation selected manifest 精确列出的图像，GSD 仅限：
   0.05 m/px
   0.10 m/px
   0.20 m/px
   0.25 m/px

预计 manifest 记录数为 1,754，以实际哈希匹配的 manifest 为准。


5.2 绝对禁止
   不得访问、列举、扫描、复制、哈希、解码或使用任何 Test 数据；
   不得访问 0.15 m/px Unseen 数据；
   不得对 raw image tree 执行 glob 或递归扫描；
   不得读取 checkpoint；
   不得使用 GPU；
   不得训练、微调或拟合 GSD 预测器；
   不得修改 9.16 Original 或 11.9 V3 Canonical；
   不得修改 F0、Phase A–E、F1–F5 的历史代码、配置、CSV、报告、ZIP；
   不得覆盖旧证据；
   不得根据结果更换统计指标、GSD 分组、归一化分位点或样本筛选规则。


5.3 服务器环境
   Hostname：lcwt-Super-Server
   SSH 用户：lcwt
   项目根目录：/home/lcwt/SSD1/hyj/z/11.8
   H1 工作区：/home/lcwt/SSD1/hyj/z/11.8/cross_scale_image_audit_20261124
   Conda 环境：hyj
   历史记录的 SSH ED25519 fingerprint：SHA256:ekbwYj6QIfEygrne+suMlclICIrwGSjEZNdpdjqo2cY

新会话应重新验证当前 SSH 连接与 fingerprint，不要仅凭历史记录假定连接正常。服务器现状可能变化。


5.4 D1 输出目录
任务书指定：
/home/lcwt/SSD1/hyj/z/11.8/cross_scale_image_audit_20261124/h1_d1_channel_radiometry_diagnostic_v1/

若该目录已存在，不得覆盖；应检查其状态，使用独立 attempt 子目录或停止并报告。



6. D1 执行顺序
新 Codex 会话按以下顺序执行：
13. 阅读本文、D1 任务书、Codex Prompt；
14. 连接指定服务器，核验主机、用户、工作目录和 SSH fingerprint；
15. 检查 D1 输出目录是否已存在；
16. 从 V3 证据包/服务器权威路径核验 selected manifest、run_analysis.py、h1_phase_f_common.py、F4 脚本和配置的精确
    SHA256；
17. 只对 manifest 精确列出的批准图像逐条检查路径，不扫描目录；
18. 执行 D1-A：图像编码、逐通道分布、p1/p99 collapse、梯度能量、逐 pair 正反向 NCC NaN 根因；
                                      ISAR-GSD Codex New Session Handover | 5
<PARSED TEXT FOR PAGE: 6 / 7>
19. 执行 D1-B：每图像辐射统计、组内固定效应、组内差分、between/within 分解、group-cluster bootstrap；
20. 生成报告、CSV、测试、日志、访问日志和 SHA256；
21. 打包 ZIP，校验 CRC 和 SHA256；
22. 停止，交给研究负责人和 ChatGPT 独立审查。

D1 的详细统计设计、字段、NaN 分类、测试和交付清单以
ISAR_GSD_D1_CHANNEL_RADIOMETRY_DIAGNOSTIC_TASKBOOK_20261125.md 为准，不要在此自行简化。




7. D1 必须交付的文件
至少包括：
   d1_preflight.md
   d1_input_manifest.json
   d1_source_inventory.csv
   d1_image_encoding_metadata.csv
   d1_channel_image_diagnostics.csv
   d1_channel_pair_direction_diagnostics.csv
   d1_channel_pair_summary.csv
   d1_channel_stratum_summary.csv
   d1_radiometric_per_image.csv
   d1_radiometric_pooled_between_within.csv
   d1_radiometric_fixed_effects.csv
   d1_radiometric_fixed_effects_bootstrap.csv
   d1_radiometric_pairwise_within_group.csv
   d1_radiometric_pairwise_bootstrap.csv
   d1_channel_root_cause_report.md
   d1_radiometric_shortcut_report.md
   D1_INTEGRATED_DIAGNOSTIC_REPORT.md
   D1_MODEL_DESIGN_IMPLICATIONS.md
   d1_access_log.json
   d1_execution.log
   SHA256SUMS.txt
   完整 ZIP 交付包

ZIP 不得包含原始图像、Test/0.15 数据或 checkpoint。CSV 应使用匿名 group hash 和 image hash。



8. 停止条件和异常处理
以下情况停止并报告：
   任一输入文件哈希不匹配；
   manifest 中出现未批准 split 或 GSD；
   任何批准图像路径不存在；
   代码需要扫描 manifest 之外的路径；
   必须修改历史源码或结果才能继续；
   颜色解码差异无法解释；
   无法正确按 group 执行统计；
   发现 F4 历史实现存在可能影响 F5 结论的实质错误。

如果发现历史 F4 实现错误：
   不得自动修改 H1 V3；
   不得自行改变 LIMITED_SUPPORT；
                                        ISAR-GSD Codex New Session Handover | 6
<PARSED TEXT FOR PAGE: 7 / 7>
   不得覆盖旧 CSV/报告；
   只报告差异、影响范围和建议，等待研究负责人决定是否建立修订版分析。



9. D1 完成后的研究审查问题
研究负责人将重点审查：
23. G/B NaN 中有多少比例可由 p1=p99 解释；
24. 是否存在颜色模式转换或通道编码异常；
25. B 通道有限结果是否由少量图像或单向有效 pair 驱动；
26. F4 的 nanmean 是否掩盖正反方向有效性差异；
27. RGB 三通道是否适合并列作为独立表征通道；
28. 同一状态组内 raw_mean/raw_std/raw_p99 与 GSD 的关系是否稳定；
29. 这种关系更可能来自物理成像响应、数据导出/归一化，还是仍无法区分；
30. 未来模型是否需要显式区分几何结构表征与辐射幅值信息；
31. 是否需要后续设计强度反事实扰动实验。

D1 完成后必须停止。不得自动进入新模型设计，不得训练模型。



10. 新 Codex 会话启动时可直接粘贴的指令
请先完整阅读 ISAR_GSD_CODEX_NEW_SESSION_HANDOVER_20261125.md、
ISAR_GSD_D1_CHANNEL_RADIOMETRY_DIAGNOSTIC_TASKBOOK_20261125.md 和
CODEX_D1_CHANNEL_RADIOMETRY_PROMPT_20261125.md。

当前 H1 的 F1–F5 已完成，H1 V3 证据包为正式归档，最终结论是 LIMITED_SUPPORT，状态为
STOPPED_FOR_HUMAN_REVIEW。不要重新运行 F1–F5。

现在只接手 Track 2 的 D1 诊断任务。先确认文件可读、服务器环境与 SSH fingerprint、输入哈希和输出目录状态；预检通过
后，严格按照 D1 任务书执行 D1-A 通道退化根因诊断和 D1-B 辐射强度-GSD 组内关系分析。
只使用 V3 selected manifest 精确列出的 Train/Validation 图像，GSD 仅限 0.05、0.10、0.20、0.25 m/px。严禁访问
Test/0.15、扫描 raw image tree、读取 checkpoint、使用 GPU、训练模型或修改正式基线及 F1–F5 历史证据。
Codex 只负责按任务书执行和报告，不得自行决定模型创新方向。D1 完成后生成完整报告、代码、CSV、日志、访问记录、
SHA256 和 ZIP，停止并等待研究负责人审查。不要自动启动新模型设计或训练。




                               ISAR-GSD Codex New Session Handover | 7