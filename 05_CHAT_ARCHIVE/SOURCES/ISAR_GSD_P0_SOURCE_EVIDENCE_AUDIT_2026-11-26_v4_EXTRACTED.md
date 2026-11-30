> Text extraction of the original DOCX file ISAR_GSD_P0_SOURCE_EVIDENCE_AUDIT_20261126_v4.docx. This is not the original DOCX binary.

<PARSED TEXT FOR PAGE: 1 / 8>
                                                                                       ISAR-GSD | Track 2 源头证据审计


                        ISAR-GSD P0 源头证据独立审计
                                   坐标契约、关键点语义与不同 GSD 图像生成链
                        审计日期：2026-11-26 | 范围：仅历史源码、Train/Validation 原始图像与既有证据




0. 执行结论
P0 已取得部分可复核的历史源码与坐标文档证据，但尚未闭环。当前最可靠的判断是：历史数据说明将关键点定义为以
(256,256) 为原点的中心相对坐标；V3 Canonical 实际训练目标采用 raw/224；若 CSV 中仍是原始 512 图像中心相对像
素偏移，则物理输入图像坐标应采用 raw/256。两套坐标的用途必须分开，不能将 /224 简单标记为训练复现错误，也不
能把 /256 风险升级为已完全确认的主回归 bug。
不同 GSD 图像的现有 Pair 证据强烈支持横向单轴几何对齐，但不证明图像是由单一图像直接横向 resize 得到。正式导师
ISAR 仿真器、完整雷达参数和当前 V3 数据生成脚本仍未恢复。
本轮没有训练、没有 optimizer step、没有 GPU 操作、没有读取 Test/0.15 m/px，也没有修改正式源码、CSV、
checkpoint 或 Track 1 基线。



1. 交接包与证据范围
外层交接包 FILE_SHA256_MANIFEST.json 共 73 项；本轮对解压后的 73 项逐一重算 SHA256 与文件大小，结果 73/73
匹配，0 缺失、0 不匹配。
本轮读取并核验的材料包括：历史 9.16 prepare_data.py、11.8 README、11.9 V3 Canonical Dataset/Model/config、
geometry_contract.json、keypoint_mappings.json、UPGC phase1_decision.json、D1 原始图像清单与
pairwise_similarity.csv、D2-D 坐标审计报告，以及候选 TG1 多分辨率生成器源码。
图像范围限于 D1 归档中的 1,754 张 Train/Validation BMP（512×512、24-bit RGB）；GSD 为 0.05/0.10/0.20/0.25
m/px。没有读取 Test 或 0.15 m/px。



2. 已恢复的坐标源头证据
 证据文件                                  具体内容                                     审计判断
                                       parse_keypoint_file() 将 TXT 中 x/y 解析为
 9.16 historical prepare_data.py       float，并直接写入 kp*_x/kp*_y（约第 114–          历史 9.16 标签导出路径已部分恢复；不能自
 SHA256: 96b3b0fd…7d523b2              188 行）；未执行中心平移、缩放或归一                     动代表 V3 当前数据准备脚本。
                                       化。
 11.8 core README.md                   第 73 行明确写明关键点坐标已以 (256,256)              对原始坐标约定的强文档证据；仍需原始标
 SHA256: 2505579d…fc5edd06             为原点中心化，不得再次减去图像中心。                       签和导出脚本闭环。
                                       512×512；origin=image_center；
 geometry_contract.json                                                         配置契约已恢复；其自身不是原始标注文
                                       center=(256,256)；CSV keypoints center-
 SHA256: dbc01977…f38cc47c                                                      件。
                                       relative；Y 轴向下。
 V3 benchmark.json                     Canonical Original 9.16 配置显式
                                                                                V3 实际训练配置证据。
 SHA256: 25b54076…f663a8e              keypoint_scale=224.0；image_size=224。
                                       图像 PIL BILINEAR resize 到 224；
 Canonical dataset.py                  _load_keypoints() 将 CSV x/y 除以
                                                                                训练数据流源码已恢复。
 SHA256: 0a5c36c6…420d4bf              keypoint_scale；heatmap 将归一化坐标映
                                       射到 [-1,1] 网格。
 Canonical models.py                   SoftArgmax2D 使用 linspace(-1,1) 作为 x/y
                                                                                模型输出坐标范围已确认。
 SHA256: 6292ddc3…35eab836             输出坐标网格。




                                     研究内部工作文件 · 2026-11-26 · 不构成正式实验结果
<PARSED TEXT FOR PAGE: 2 / 8>
                                                                         ISAR-GSD | Track 2 源头证据审计

3. /224 与 /256：必须保留的双坐标体系
设原始 512×512 图像中心相对坐标为 x_raw、y_raw。历史文档将图像中心定义为 (256,256)，图像缩放比例为
224/512=7/16。按中心化连续坐标映射，缩放后坐标为 x_224,c = x_raw·(224/512)。224 输入图像半宽为 112，因此物理
图像归一化坐标为 x_physical = x_224,c/112 = x_raw/256；y 轴同理。
V3 Canonical 的实际训练配置使用 x_train=x_raw/224、y_train=y_raw/224。因此 x_train=(8/7)·x_physical，即相对
中心的目标坐标放大 14.286%。
 坐标                               定义                              用途与边界
                                  假设为 512 原图中心相对像素偏移；中心           必须由 aura.txt/tg.txt 或等价原始标签最终
 原始标签坐标
                                  (256,256)。                      确认。
                                                                  忠实复现 V3 当时实际训练目标；不能在训练
 V3 训练目标坐标                        raw/224。
                                                                  复现误差中擅自替换。
                                  raw/256（在原始中心相对像素假设成立           用于解释预测点在 224×224 输入图像中的物
 物理输入图像坐标
                                  时）。                             理位置。
                                                                  模型坐标输出；与训练目标的尺度关系必须
 SoftArgmax 输出                    [-1,1]。
                                                                  明确。



重要勘误：/224 不是“V3 训练配置记录错了”。它确实是 V3 checkpoint 的训练目标约定；真正的风险是该训练目标是否
与原始 512→224 图像坐标映射一致。旧报告中的训练目标误差与物理定位误差必须分别命名。
此外，Dataset 的可选 external-keypoint 路径注释称，当 image_size=keypoint_scale=224 时坐标范围约为
[-0.5,0.5]；但内部 SoftArgmax2D 输出范围为 [-1,1]。这提示可选 external-keypoint 路径存在另一项坐标契约不一致风
险，需在后续使用该路径前单独审查；目前不把它混同为 V3 主训练结论。



4. 关键点编号与面板语义
 类别                     关键点结构                     已有编号假设                  尚未确认
                                                                          四点是否均为经人工确认的真实
                                                  长边组 B：kp2-kp3、kp4-
 Aura                   4 点；panel_slices=[0,4]。                           物理面板角点；面板宽度和物理
                                                  kp1。
                                                                          边界。
                                                                          两块面板的物理角点语义、可见
                        8 点；两个四点面板：[0,4]、         长边组 A：kp1-kp2、kp3-
 TG                                                                       性/遮挡规则、7m×3m 先验是否
                        [4,8]。                    kp4；两块面板共用编号方向。
                                                                          与标注角点严格对应。



UPGC phase1_decision.json（SHA256 49b16c66…3d076087）明确记录 keypoint_semantics_reviewed=false，且
blocking_reasons 包含 keypoint_semantics_not_reviewed_or_mismatched；recommend_phase2=false。TG 的物
理尺寸与标注角点尚未完成权威核验。
现有 Aura GT overlay 与点序/长边组在图像上具有一致性，但单张可视化只能证明几何外观相容，不能替代人工语义审
查或原始标注说明。



5. 不同 GSD 图像：目前能证明什么
5.1 图像文件证据
D1 原始图像包包含 1,754 张 Train/Validation BMP，全部 512×512、24-bit RGB、未压缩；文件元数据仅包含
compression 与 dpi（0,0），没有雷达采样、成像模式、PSF、距离向/横向有效像素间距或仿真器版本。RGB 三通道不
能被当作三种独立物理极化观测。

5.2 已有 Pair 结果的独立汇总
 对齐方法                             Gradient NCC 中位数                解释
                              研究内部工作文件 · 2026-11-26 · 不构成正式实验结果
<PARSED TEXT FOR PAGE: 3 / 8>
                                                                                    ISAR-GSD | Track 2 源头证据审计
    No warp                            0.3932                                 同状态跨 GSD 图像直接比较。
    X-only warp                        0.6925                                 按 GSD 比例只变换横向坐标。
    Isotropic warp                     0.2492                                 横纵同时按比例缩放。



2,000 组 Positive Pair 中，X-only Gradient NCC 高于 no-warp 的比例为 98.35%，高于 isotropic 的比例为 100%。这
强烈支持当前图像/标签协议具有横向单轴几何对应关系。
但 NCC 提升不等于像素级生成链证明。不同 GSD 图像可能来自同一连续场景的不同采样、重新运行成像仿真、或包含不
同 PSF/量化/强度归一化的后处理。现有 Pair 指标不能在这些机制之间作唯一判别。

5.3 辐射幅值证据
D1 原始像素复算显示，同状态组内 raw_mean、raw_std、raw_p99 随 GSD 增大而下降；R 通道对 raw_mean 组内斜
率贡献约 82.39%–91.42%。这说明辐射幅值与 GSD 高度相关，但不能仅据此将其定性为非物理 shortcut。其来源仍可能
是仿真响应、采样/重采样、动态范围、量化或导出流程。

5.4 候选 TG1 生成器不能替代正式 ISAR 仿真链
归档中的 tg1_resolution_operator_kp 候选生成器是 optical-style 3D OBJ 正交投影/面片云渲染流程：通过相机
pixel_size_x/y 投影，使用面片法向与面积形成能量，叠加 Rayleigh speckle、可选噪声、PSF 高斯模糊和归一化。它没
有证据表明是导师生成 Aura/TG 正式 ISAR 图像的程序。其 README 也明确区分插值 resize 与真正重新生成的图像。
历史 SOURCE_INVENTORY/MISSING_ITEMS.md 已记录：未找到可确认的正式电磁/ISAR 仿真程序，也未找到可独立还
原的完整雷达系统参数和横向采样配置。候选 TG1 工程只能保留为旁证，禁止用它补造正式生成链。



6. P0 未闭环项目
    编号                       必须恢复的原始证据                        当前状态                     为什么不可替代
                             data/keypoints/aura.txt、tg.txt   未在交接包/610 项              确认坐标原点、单位、数值布
    P0-1
                             或等价源标签。                          SOURCE_MANIFEST 中找到。     局、点数与原始记录。
                             当前 V3
                             group_disjoint_prepared 的
                                                              未找到；归档仅有历史 9.16          确认 V3 是否在写入 CSV 前转换
    P0-2                     train/val CSV 生成脚本或
                                                              prepare_data.py。         过坐标；确认当前数据来源。
                             notebook，以及 CSV 本体/哈
                             希。
                                                              有 README 与
                             标注坐标说明、512 图像坐标约                                          最终区分连续坐标中心 256 与像
    P0-3                                                      geometry_contract，缺原始导
                             定、像素中心/边界定义。                                              素索引中心 255.5 等细节。
                                                              出说明。
                             kp1…kp8 物理语义、面板分
                                                              只有组合映射；UPGC 明确未完         决定几何约束是否对应真实面板
    P0-4                     组、编号方向、遮挡/可见性规
                                                              成人工语义审核。                 物理结构。
                             则。
                             正式 ISAR 仿真程序、雷达系统
                                                              历史服务器源码审计标记未找到           区分物理成像规律与图像重采
    P0-5                     参数、横向/距离向采样配置、
                                                              权威副本。                    样/导出伪影。
                             PSF/成像与导出脚本。




7. Codex 任务：暂缓执行，额度恢复后只做只读取证
目前不下达训练任务。等 Codex 额度恢复后，只需一次小型只读取证，不让 Codex 决定创新方向，也不让它训练。建议
检索范围：
      /home/lcwt/SSD1/hyj/z/data/keypoints/（只定位 aura.txt、tg.txt 或等价文件）
      /home/lcwt/SSD1/hyj/z/11.8/data/group_disjoint_prepared/（只读取当前 V3 train/val CSV、manifest、hash）
      /home/lcwt/SSD1/hyj/z/11.8/、/home/lcwt/SSD1/hyj/z/11.9/ 中与 group_disjoint_prepared 生成相关的脚
       本/notebook/config
                                    研究内部工作文件 · 2026-11-26 · 不构成正式实验结果
<PARSED TEXT FOR PAGE: 4 / 8>
                                                                                  ISAR-GSD | Track 2 源头证据审计
      /home/lcwt/SSD1/hyj/z/ 中与正式 Aura/TG ISAR 仿真、雷达参数、横向采样、图像导出直接相关的文件；不得扫描
       或读取其他用户目录
输出要求：KEYPOINT_AND_SIMULATION_PROVENANCE.md（逐条写明路径、行号、SHA256、证据结论）；相关文
件只读副本；SHA256SUMS.txt；ZIP。缺失项必须写 MISSING/UNRESOLVED。只允许在独立导出目录写结果，不得修
改原始目录、CSV、源码或 checkpoint。禁止训练、GPU、Test/0.15 访问。



8. 研究决策与停止条件
      Track 1（9.16 Original / 11.9 V3 Canonical）继续冻结；不回写、不修补、不重训。
      0.15 m/px 继续作为严格边界；不打开、不评估、不参与调参。
      D1、D2-A/B、D2-C、D2-D、D2-E 不重做；本报告仅整理已有证据与独立源码核验。
      在 P0-1 至 P0-5 关键证据闭环前，不定案新的几何 loss，不定案下一代架构，不把 CSGE-Net 视为已确定模型。
      后续数学研究必须区分：同状态组相对尺度关系、绝对 GSD 可辨识性、物理输入坐标、训练目标坐标和图像生成机
       制。



附录 A. 关键文件 SHA256
    文件                                                SHA256
                                                      96b3b0fd6006c1629feccdc4b056adf5145a1de4649e0365f7dd154
    prepare_data.py（历史 9.16）
                                                      8e7d523b2
                                                      2505579da82421619fdb7ef35734a214f098dce5b91bc9a9da8afea
    11.8 README.md
                                                      9fc5edd06
                                                      0a5c36c6c66b778bddaabff5799eba21d1a0b7c7dc2961a592b0f3d
    V3 Canonical dataset.py
                                                      94270d4bf
                                                      6292ddc378a80a499a3be5993d83a66ffafce785a2489ca5bdb404c
    V3 Canonical models.py
                                                      535eab836
                                                      25b540765ab17c4cad6d4ea918a0962ba520ff0596af1d1cfe11f9cb
    V3 benchmark.json
                                                      6f663a8e
                                                      dbc019773d26cb5d3a853ee765f93342cb847abf70e0e74a96ff646
    geometry_contract.json
                                                      bf38cc47c
                                                      cbee9568871c090745df0b3cbd944bfac10c58ccd0f71e1b193a6e1
    keypoint_mappings.json
                                                      9580995c8
                                                      49b16c665031d099f7e01b46c7d443d335b5fb2b286d669139445d
    UPGC phase1_decision.json
                                                      1c3d076087
                                                      13aef39aa16561c659666653b605ada4308edd6aca897b9931b32c
    候选 TG1 多分辨率生成器
                                                      45b5ffc4c0
                                                      bbd75d310c5ec4c6217361cfbc2a827d3186e35578a57ca9caffcfeb
    D1 pairwise_similarity.csv
                                                      900947a4
                                                      5eb7321f2470488ef64918a2ce3fae0585a50597e3023b74d6bbb4c
    D1 selected_image_manifest.csv
                                                      d3c359db7




                        本报告结论：P0 部分恢复，源头证据未闭环；当前不进入新架构设计或训练。




                                     研究内部工作文件 · 2026-11-26 · 不构成正式实验结果
<PARSED TEXT FOR PAGE: 5 / 8>
                                                                        ISAR-GSD | Track 2 源头证据审计

附录 B. 既有几何证据的适用边界（补充审查）
历史 GEOMETRY_EVIDENCE_BOUNDARY.md 对横向尺度律的判定是 CONDITIONAL，而不是普遍物理定律。其成立
至少要求：同一物理点、相同姿态/时刻和可见性、坐标中心与缩放定义一致，并且不同 GSD 的成像变化主要体现为横向
比例变化。
    命题                                历史证据状态                       当前研究含义
                                                                   当前 GT/图像协议中的强经验关系；不能直
    横向 x~1/g 尺度律                      CONDITIONAL
                                                                   接称为一般 ISAR 成像定律。
                                                                   必须确认距离向采样、中心与后处理未改
    纵向 y 近似不变                         CONDITIONAL
                                                                   变；有效 gy 仍需权威来源。
                                                                   关键点语义未人工核验；散射中心不一定等
    面板统计代表真实物理边                       BLOCKED
                                                                   于面板角点。
                                                                   当前语义、覆盖率、系统标定和关键点误差
    固定尺寸解析反演                          NO-GO
                                                                   均未满足硬门槛。




B1. UPGC 的硬性前置条件
     距离向 GSD（gy）必须来自权威系统元数据或独立标定，并保存来源文件及 SHA256；不得把训练标签中的 0.05 直
      接当成已验证 gy。
     TG 的 7 m 长边必须由人工语义清单确认：kp1–kp2/kp3–kp4 为长边时 axis=0；kp2–kp3/kp4–kp1 为长边时
      axis=1。配置必须与 manual_audit_manifest.csv 一致。
     人工语义清单需要逐项确认 semantic_match、order_match、physical_part；现有 phase1_decision.json 的
      keypoint_semantics_reviewed=false，不能视为通过。
     UPGC Phase 1 的 Go 条件还包括合成实验可观测覆盖率至少 80%，且公开尺寸 Oracle 在历史划分和 group-disjoint
      划分上均优于所有简单解析基线。当前归档决策为 recommend_phase2=false。

B2. 图像生成链对论文主张的影响
历史 UPGC 设计文档明确指出：如果当前多 GSD 图像只是对同一图像做横向重采样，那么当前数据最多验证模型能否恢
复该生成尺度；若要声称真实 ISAR 物理 GSD 定标，还需要独立 CAD 仿真集或真实测量集。因此，P0-5 不只是补充工程
说明，而是决定论文科学主张边界的关键证据。
在正式仿真器、雷达参数、横向/距离向采样、PSF、插值/抗混叠、裁剪/中心偏移、动态范围和 BMP 导出规则恢复之前，
不把当前辐射幅值变化称为非物理 shortcut，也不把横向几何律称为已证明的雷达物理定律。

B3. 来源位置
     01_Original_916_V3/audits/GEOMETRY_EVIDENCE_BOUNDARY.md
     06_UPGC/source/server_11.2/README_UPGC_PHASE1.md
     06_UPGC/design/2026-11-02-upgc-isar-geometry-design.md
     06_UPGC/results/local_phase1_seed42/phase1_decision.json
     10_Source_Inventory/MISSING_ITEMS.md




                                   研究内部工作文件 · 2026-11-26 · 不构成正式实验结果
<PARSED TEXT FOR PAGE: 6 / 8>
                                                                             ISAR-GSD | Track 2 源头证据审计

附录 C. 不同 GSD 图像直接重采样假设的局部检验
为进一步区分“仅有横向几何对应”与“可能由同一图像直接横向重采样”两种解释，本轮额外对 40 组 Train/Validation 同状
态图像做了小样本像素级诊断：Aura 20 组、TG 20 组，均比较 0.05→0.10 m/px。仅使用原始 R 通道；按预期横向比例
进行 x-only warp，并测试 Gaussian anti-alias。
这不是完整生成链复现，也不是模型实验；它是为 P0-5 提供方向性证据。没有使用 Test/0.15、没有训练、没有 GPU。
    指标                                    40 组中位数                       解释
    No-warp 原始 R Pearson                  0.2860                        不变换时同状态跨 GSD 图像像素相关较低。
    X-only warp 原始 R Pearson              0.8500                        按横向尺度变换后相关显著提高。
    X-only + Gaussian anti-alias 全有效区
                                          0.9027                        抗混叠处理进一步提高全图像素相关。
    Pearson
                                                                        目标/高能区域仍存在较强但非完美的像素对
    X-only + AA，R>20 活跃区 Pearson          0.8155
                                                                        应。
    R>20 支持区域 Dice                        0.8503                        中等亮度以上的空间支持区域重叠较高。
    X-only + AA，R>80 活跃区 Pearson          0.5693                        最高亮度散射点的强度对应明显弱于全图。
                                                                        高亮点位置仍有较高重叠，但并非完全一
    R>80 支持区域 Dice                        0.7788
                                                                        致。




C1. 可支持的解释
局部结果支持：同状态 0.05 与 0.10 图像在横向变换后具有很强的空间结构对应；该对应不是普通二维等比例缩放。中高
强度支持区域有较高重叠。

C2. 不能据此声称的结论
     不能证明高 GSD 图像是低 GSD BMP 的确定性 resize/downsample 结果。
     最高亮度散射点的强度相关只有中等，可能受到独立 speckle、成像 PSF、幅值归一化、量化或重新运行仿真的影
      响。
     不能据此证明不同 GSD 一定重新运行了 ISAR 仿真；也不能证明它们一定来自同一张图像的重采样。
     生成链的唯一确认仍需要正式 ISAR 仿真源代码、参数配置、采样和导出脚本。
局部诊断 CSV：p0_direct_resampling_subset.csv；40 行；SHA256：
d8bd61bd6e50fb1a31b588a7069a262f7f995b17e66d8c73adab13cf8fff4bb7。
最终判断：当前图像数据强烈支持横向单轴几何变换；但直接重采样与重新成像/重新渲染之间仍不可辨识。P0-5 仍未关
闭。




                                        研究内部工作文件 · 2026-11-26 · 不构成正式实验结果
<PARSED TEXT FOR PAGE: 7 / 8>
                                                                         ISAR-GSD | Track 2 源头证据审计

附录 D. Validation 关键点编号一致性补充审查
本轮使用 D2-D 已归档的 D2D_MODEL_VS_GT_KEYPOINTS_CORRECTED_256.csv（SHA256：
ddf3b65af67e6d9b3f5df1e5dbbb41d3b77491b1fe751baf7cae22b677fddc14）。该文件是 Validation 预测/GT 对照派
生表，不是原始 aura.txt/tg.txt；本分析去重后按 group、image、GSD、keypoint index 检查点序几何。
对每个四点面板计算有向多边形面积符号（shoelace winding sign），检查同一状态组跨可用 GSD 是否发生顺/逆时针翻
转。
 类别                              组内跨 GSD 翻转                         观察
 Aura                            43 个 group-panel 中 0 个翻转           同一状态组内点序方向稳定；跨不同状态组
                                                                    有 28 组负向、15 组正向。
 TG                              131 个 group-panel 中 0 个翻转          两块面板分别检查；跨不同状态组有向面积
                                                                    符号约各占一半，说明不能假设全数据固定
                                                                    图像顺/逆时针方向。

解释：在当前 Validation GT 派生标签中，同一状态组内的四点编号方向没有随 GSD 改变，支持跨尺度标签顺序的内部
一致性。但不同姿态/状态组之间 winding sign 会变化；这不能直接解释为标注错误，也不能证明点对应真实太阳翼物理
角点。物理部件语义仍须人工核验。

D1. 代表性可视化（仅作图像空间一致性检查）
下图从 Aura 与 TG 的 Validation 状态组中选取代表样本，将原始 512 图像上的 GT 点按中心 (256,256) 映射回像素位
置。它用于检查点序与可见散射结构是否大致相容，不构成权威语义确认。




样本：Aura_pose249_time2401 与 TG_pose1899_time3001；显示 0.05/0.10/0.20 m/px。图像 SHA256：
965cf63485d08c4f15ae98dfc5ad5c9b8a4dcdaea4459f29976aadd82d6c3e7c。



                              研究内部工作文件 · 2026-11-26 · 不构成正式实验结果
<PARSED TEXT FOR PAGE: 8 / 8>
                                                         ISAR-GSD | Track 2 源头证据审计
D2. 结论边界
   可以支持：同一状态组内跨 GSD 的点编号方向具有内部一致性；点的位置随横向尺度变化呈现稳定的图像空间对应。
   不能支持：kp1…kp8 已经被人工确认是物理面板角点；TG 两块面板与公开 7m×3m 尺寸已建立权威对应。
   下一步仍需原始 TXT、标注说明和人工语义清单；在此之前，固定尺寸解析反演继续 NO-GO。




                     研究内部工作文件 · 2026-11-26 · 不构成正式实验结果