> Text extraction of the original DOCX source `ISAR_GSD_P0_OFFLINE_SOURCE_AND_COORDINATE_AUDIT_20261126.docx`. The report includes an explicit disclosure of the 2026-11-26 isolated-file access incident. This Markdown is a readable text rendition, not the original DOCX binary.

<PARSED TEXT FOR PAGE: 1 / 4>
                                                                                          ISAR-GSD | P0 Offline Source & Coordinate Audit

                        ISAR-GSD P0 离线源码与坐标审计
                                                            第1轮
                             2026-11-26 | 服务器归档验收后 | 只读源码 + Train/Validation 审计
边界说明：本报告坐标偏移和组内配对数值仅由 Train/Validation 计算。但后续物理语义审查中，研究侧误打开了包含逐样本 held-out
记录的 manual_audit_manifest.csv。该文件内容已隔离且不用于任何结论；本报告不再声称整个审计过程完全没有接触 held-out 信
息。




0. 本轮最重要的结论
• 归档完整性通过：Part 1 20/20、Part 2 2,036/2,036、完整清单 2,040/2,040 SHA256 均匹配。
• 九个指定冻结 checkpoint 的字节 SHA256 独立复算后 9/9 匹配。
• Canonical Train/Val 与 11.2 group_prepared Train/Val 逐字节一致，但 11.8 文档所称 11.3 上游路径仍未完全核实。
• 在 512×512 原图中心相对坐标契约下，224 resize 后映射到 [-1,1] 的正确分母是 256；V3 配置使用 224，造成 8/7 坐标放大。
• 最大热图目标偏移约 3.80 个 64×64 cell，或 13.50 个 224 输入像素（Train/Val 派生）。
• V3 的 geo_only 选择的是几何专家输出，但该专家仍接收 image feature、satellite/pose probabilities 和 panel geometry；不是纯几
何输入。
• 同状态组跨 GSD 配对结构充足：Train 1,613 对，Validation 387 对；这是数据支持，不是实验结果。
• 绝对 GSD 仍受未知物理投影长度与 GSD 的尺度混淆约束。




1. 归档与 checkpoint 验收
 项目                                                                    结果
 Part 1 ZIP                                                            完整；20/20 内部 SHA256
 Part 2 ZIP                                                            完整；2,036/2,036 内部 SHA256
 完整归档清单                                                                2,040/2,040 全部匹配
 冻结 checkpoint                                                         V3 3/3、P6 3/3、P7 3/3；共 9/9




2. 数据谱系：输出身份确认，源头路径未完全闭环
11.8 Train CSV 与 11.2 group_prepared Train CSV SHA256 完全相同：
6c20723553c2e5e104fc3a77d5063407ac05bea9db61ce39e6acb9049407efa4。
11.8 Val CSV 与 11.2 group_prepared Val CSV SHA256 完全相同：
d47b42841068a7047cea6d784e780c6eb62111c20e0a1a56666d516121cde64f。
11.2 与 11.3 两份 input_manifest 均记录同一 metadata_csv：/home/lcwt/SSD1/hyj/z/10.12/prepared/metadata.csv，输入 SHA256
为 4a67bf1723adb807f4b67786effce0ff5ec00c335f9fc131283ef9836bae058c，参数为 heldout_gsd=0.15、seed=42、
val_fraction=0.15、test_fraction=0.2。10.12 README 说明默认复用 9.1/prepared/metadata.csv；重新准备时使用
9.1/prepare_data.py。
冲突：11.8 SOURCE_PROVENANCE 声称 CSV 来自 11.3/inputs/group_disjoint_prepared，但该路径下 CSV/manifest 未归
档；11.3/data/group_prepared 的 manifest 记录的 out_dir 却是 results/upgc_phase1_seed42/group_prepared。当前最稳妥结论是
输出字节身份已确认，直接复制路径未确认，10.12 metadata 与 9.1 导出脚本仍缺。
11.2 与 11.8 的 upgc_phase1/splits.py 内容相同：按 group_key、class、gsd_pattern 做组级分配，确保 Train/Val 状态组互斥，
Train/Val 排除 held-out source。
 Split           类别                   组数                    2 GSD                3 GSD                 4 GSD           组内无序配对
 Train           Aura                 185                   0                    0                     185             1110
                        2026-11-26 · Track 1 frozen · Train/Validation-only derived statistics · Test/0.15 excluded
<PARSED TEXT FOR PAGE: 2 / 4>
                                                                                           ISAR-GSD | P0 Offline Source & Coordinate Audit


 Train          TG                     285                   176                  109                    0                503
 Val            Aura                   43                    0                    0                      43               258
 Val            TG                     66                    33                   32                     0                129
 Train 合计       全部                     470                   176                  109                    185              1613
 Val 合计         全部                     109                   33                   32                     43               387
注：Validation 的 109 组中，有 1 组只有 1 个 source GSD，因此不产生组内配对。




3. 坐标语义的历史源码证据
11.8 geometry_contract.json 第 4–9 行：原图 512×512、中心原点 (256,256)、CSV 已是 center-relative、不得再次减中心、Y 向下。
5.16.1 README 第 23–32 行：TXT block format；中心原点；pixel_x=W/2+x、pixel_y=H/2+y；Aura 四点为一个 panel 的四角，TG
八点为两个 panel 的四角；GSD 主要改变 x 轴尺度，y 轴相对稳定。5.16.1 prepare_data.py 第 119–128、172–184 行将 x/y 数列配对
后直接写入 CSV，没有加回中心。6.15 prepare_data.py 第 146–155、183–185 行也直接复制坐标。
重要区分：6.3.关键点/prepare_data.py 第 105–109 行显式执行 center_origin_to_pixel，加上 W/2、H/2；它是独立检测器分支的绝对
像素坐标表示，不能与 Canonical center-relative CSV 混用。




4. /224 与 /256 的数学推导
原图中心相对坐标 x_o，经 512→224 resize 后：x_224=(224/512)x_o=(7/16)x_o。输入图半宽为 112，因此归一化到 [-1,1]：
x_norm=(x_224/112)=x_o/256。
V3 dataset.py 将 CSV 坐标除以 keypoint_scale，benchmark.json 将其设为 224。因此 x_norm,V3=x_o/224=(8/7)(x_o/256)。
64×64 heatmap 的目标中心 h_x=(x_norm+1)×63/2。两种归一化分母的目标中心差为 |Δh_x|=31.5|x_o|(1/224−1/256)=0.017578125|
x_o|。映射回 224 输入像素的差为 |Δx_224|=|x_o|/16。
 Split               轴                         平均热图偏移                   P95 热图偏移                 最大热图偏移                最大输入像素偏移
 Train               x                         0.653                    2.354                    3.790                 13.477
 Train               y                         1.238                    3.337                    3.785                 13.459
 Val                 x                         0.676                    2.536                    3.797                 13.499
 Val                 y                         1.234                    3.307                    3.794                 13.489



这些偏移是坐标映射差异，不是模型预测误差。Train/Val 坐标绝对值未超过 224，因此目标仍在 heatmap 有效区域，但存在系统性空间
错位。
train.py 的 masked_keypoint_stats 把归一化误差乘以 keypoint_scale=224 记为 kp_pixel_error；这恢复的是 CSV 坐标单位，不是
224 输入图像像素误差（输入像素对应比例为 112）。正式基线不改，但未来报告应澄清单位。




5. V3 实际 GSD 数据流
benchmark.json 指定 image_size=224、keypoint_scale=224、heatmap_size=64、exp_id=p4、use_xres_heatmap=true、
geo_input_mode=full、final_fusion_mode=geo_only。dataset.py 先 resize 图像，再将 CSV 坐标除以 keypoint_scale，构造 64×64
heatmap。SoftArgmax 输出 [-1,1] 坐标。
models.py forward：内部热图预测关键点，计算 panel features；geo_input_mode=full 时保留图像特征与 panel geometry，并拼接
satellite/pose probabilities；geo_gsd_head 输出 gsd_geo；final_fusion_mode=geo_only 只选择 gsd_geo 作为最终专家输出。故
geo_only 不等于纯几何输入。
geometry.py 的 panel features 包括 x/y span、diagonal、bbox area、lx/diag、PCA major/minor span 和方向。TG 按前四点/后四
点分成两 panel 后平均。panel 内部点排列对 min/max/PCA 基本不敏感，但 TG panel 分组重要。
kp_conf 是 sigmoid heatmap peak，不是 calibrated probability、covariance 或 entropy；它没有直接进入 geo head cond。
panel_conf 是 lx/diag 的形状比，不是定位置信度。
                         2026-11-26 · Track 1 frozen · Train/Validation-only derived statistics · Test/0.15 excluded
<PARSED TEXT FOR PAGE: 3 / 4>
                                                                                               ISAR-GSD | P0 Offline Source & Coordinate Audit
P4 loss 权重：final 1.0、net 0.5、geo 0.05（warmup 后）、sat 0.2、pose 0.2、kp 0.2、ordinal 0.1、class 0.1、pose adversarial
0.03（warmup 后）。axis_constraint 默认 false，因此专门的 y-invariant 与 x-scale consistency losses 未启用。xres heatmap 是辅
助监督，hm_in_final 默认 false，不是最终融合输出。




6. GT 单轴尺度律与可辨识性
已完成 D2-D 和 geometry_contract 支持同状态组中 x 坐标近似随 1/g 变化、y 坐标近似不变。该标注几何规律不证明图像强度是横向
resize 副本。
对同一状态组定义 d_ij(g)=x_i(g)−x_j(g)，共同平移可抵消；若结构对应成立，则 d_ij(g)≈A_ij/g，故 g_a/g_b≈|d_ij(g_b)|/|d_ij(g_a)|。
这支持相对尺度。
若 d_x=L_x/g 且 L_x 未知，则 (L_x,g)→(cL_x,cg) 不改变 d_x。绝对 GSD 需要经验证的物理投影长度或独立系统标定。Aura 14.96 m 与
TG 7 m×3 m 均尚未确认严格对应标注角点。




7. 对下一阶段的约束
• 继续冻结 Track 1；不修补 /224、不重新训练。
• 先补齐 P0 证据矩阵：metadata 原文件、9.1 prepare_data 确切版本、11.8 provenance 路径冲突。
• 建立正式坐标契约，明确 original pixel / resized pixel / normalized / heatmap / SoftArgmax 的正反变换。
• 人工确认 Aura 点定义、TG panel 分组、物理尺寸与标注角点关系；不直接改标签。
• 把关键点定位、相对横向尺度、绝对 GSD 标定分开比较；pairwise 是候选，不是已定模型。
• 不把 CSGE-Net 当作已确定架构；科学方案通过审查后才交 Codex 实现。




8. P0 未决证据
    未决项                                                                     状态
    10.12 prepared/metadata.csv 原文件                                         缺失；仅有被记录的 SHA256
    9.1 prepare_data.py 确切版本                                                缺失
    11.3/inputs/group_disjoint_prepared 直接来源                                未取得；与 11.2 输出内容相同但路径未闭环
    Aura/TG 关键点人工物理语义                                                       部分文档，未完整人工确认
    TG 四点异常的 Aura 精确配对图                                                     未取得
    官方 ISAR 生成链                                                             未找到可提升为 official 的源码
    有效 range-direction GSD                                                  effective_gy_m_per_px 仍为 null




9. 结论
本轮将 /224 与 /256 从配置疑点推进为由坐标契约、图像 resize 和热图映射共同推导的确定性坐标注册不一致，并量化了 Train/Val 上
的偏移。数据 split 输出身份已确认，但原始 metadata 输入和导出脚本仍缺；V3 geo_only 也不是纯几何路径。后续必须把结构定位、
相对横向尺度与绝对物理标定作为三个独立科学问题。




10. 物理关键点语义：配置事实与人工验证要求
      11.2 README_UPGC_PHASE1.md 要求 RANGE_GSD 必须是距离向像素间距 gy，且来源于数据生成脚本、雷达参数或独立标定；
       不能用训练标签猜测。
      同一 README 要求人工确认 TG 的 7 m 长边究竟对应 kp1–kp2/kp3–kp4，还是 kp2–kp3/kp4–kp1；错误会造成长短边互换和伪多
       解。
      人工必须确认 TG 八点确实对应两块太阳翼的四个物理角点，且点序一致或可由矩形对称变换解释。


                             2026-11-26 · Track 1 frozen · Train/Validation-only derived statistics · Test/0.15 excluded
<PARSED TEXT FOR PAGE: 4 / 4>
                                                                                        ISAR-GSD | P0 Offline Source & Coordinate Audit
   physical_priors.json 记录 TG 7 m×3 m 的公开尺寸来源；Aura 只有 14.96 m 长度、宽度未解决。公开尺寸来源不证明它对应当前
    标注角点。
   geometry_contract.json 明确 TG 7 m×3 m 与标注角点对应关系未验证，绝对矩形 Oracle 仅作诊断，Phase 1.1 因 coverage 和
    calibration blockers 为 No-Go。
   keypoint_mappings.json 的 TG A/axis=0、Aura B/axis=1 是配置记录，不是人工核验结果。




11. 审计勘误：held-out 文件误访问
在继续核查 TG 物理点序时，研究侧误打开了 11.2/keypoint_semantics/manual_audit_manifest.csv。该文件包含逐样本记录，其中出
现 held-out GSD 记录。打开该文件违反当前隔离要求。
   不再打开、解析、筛选、统计或引用该文件；不使用从中看到的样本值、行内容或图像路径。
   将该文件视为隔离材料，不纳入后续证据矩阵。
   坐标偏移和组内配对统计独立来自 Canonical Train/Validation CSV，不依赖该文件。
   Codex 的 BOUNDARY_CERTIFICATE.json 仅描述服务器采集过程，不代表 ChatGPT 后续文件审查行为。




                      2026-11-26 · Track 1 frozen · Train/Validation-only derived statistics · Test/0.15 excluded