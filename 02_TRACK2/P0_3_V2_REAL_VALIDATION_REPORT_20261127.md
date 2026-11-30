# P0-3 V2：真实冻结 P7 Validation 热图导出与组级校准

**日期：2026-11-27 | Track 2 | 状态：EXPORT COMPLETE；UNCERTAINTY WEIGHTING NO-GO（当前代理）**

## 1. 研究断点与本轮新增工作

以 `ISAR_GSD_HANDOVER_CONTEXT_20261127.zip` 为当前版本，21 项清单哈希均通过；P0-3 V2 子包 15 项清单哈希均通过。本轮不重复 H1/D1/D2-A/B/C/D/E/F。交接中 P0-3 实际导出原为 pending；本轮从主证据包内 D1 嵌套原始图像归档取得完整 Validation，故无需服务器或 Codex。没有重训、没有修改 Track 1 或 P7。

## 2. 输入与运行验收

- 三个 P7 checkpoint 与各自 best_model.sha256 匹配；9 个源码文件（含 scale_methods/__init__.py）与三个 run manifest 的 hash 匹配。
- Validation CSV SHA256 `d47b42841068a7047cea6d784e780c6eb62111c20e0a1a56666d516121cde64f`；335 图像、109 groups、Aura 172/TG 163；仅四个源 GSD。每 seed 1988 有效点（Aura 688，TG 1300）。
- 仅提取 hash-verified val.csv 对应的 335 个 BMP，逐文件与 D1 SHA256 以及 D2C 独立 Validation manifest 比较，335/335 匹配；均 512×512 RGB。没有提取其他图像。
- 原 V2 exporter 保持不变；单测 5/5 通过。CPU PyTorch 2.10.0 / torchvision 0.25.0，4 threads，batch 16，逐 seed 独立运行。第一次三 seed 连续命令因工具超时停止（仅 seed42 CSV 已生成），最终三个 seed 各自完整重新执行并生成独立 summary/checksum；最终结果不使用首次中断输出。
- 3×335=1005 image forwards；3×1988=5964 有效点。三个 seed SoftArgmax reproduction max diff 均 0.0；GT 坐标均在热图范围；导出 CSV 无缺失值。没有保存 raw heatmaps。
- 详细运行元数据见 EXPORT_SUMMARY_seed*.json。脚本、原始 CSV 和本地图像哈希清单随包交付。

## 3. 统计方法与口径

误差是相对历史 /256 训练目标的归一化误差，不是已确认物理误差。高误差阈值沿用 0.1。每 seed、class×kp_idx 分开计算 Spearman 和 AUC，类级等权 macro 平均；同类别组共同重采样 200 次，percentile CI（受本地运行时限限制，属于初步 CI，正式论文应增加重复数）。所有指标定向为高值=高风险；GT mass 取负。旧报告是跨 seed 合并的点内百分位 AUC，本轮是 per-seed macro，不能直接将数值差当提升；同一批本轮预测重新计算 sigmoid peak 作配对基准。风险覆盖按点号内百分位排序后合并，200 次组级 bootstrap；不合并三个 seed 当独立样本。

椭圆按原协议使用 group 内最大 Mahalanobis score、LOO 和固定 SHA256 group-key 五折，分别用 eps=1e-6 和 (2/63)^2/12≈8.398e-5；50/68/80/90/95% 均报告。增加各点号同组校准的各向同性圆形基准（score=||e||²），检验面积效率。面积是归一化坐标²，未裁剪至热图边界。LOO 覆盖在连续 score 下近似由秩构造决定，不是独立外部泛化证据；五折也是内部 Validation 交叉校准，不能代替 Test。椭圆覆盖率为有限样本经验值，未给独立置信区间；不同 LOO 校准集重叠，不把覆盖事件当独立 Bernoulli。

## 4. 实证结果

### 4.1 高误差识别 AUC（点号内 macro）

| Class | Seed | sigmoid peak | trace | logdet eps=1e-6 | entropy | GT mass r2（诊断） |
|---|---:|---:|---:|---:|---:|---:|
| Aura | 42 | .527 | .559 | .571 | .521 | .958 |
| Aura | 43 | .647 | .663 | .711 | .670 | .961 |
| Aura | 44 | .607 | .655 | .685 | .667 | .968 |
| TG | 42 | .611 | .538 | .515 | .437 | .926 |
| TG | 43 | .590 | .568 | .558 | .503 | .897 |
| TG | 44 | .634 | .585 | .573 | .497 | .918 |

Aura 的 logdet 有一定潜力，但三 seed 中仅 seed44 的初步配对 CI 排除零（AUC 差 +.077，CI [.005,.141]）；TG 三 seed 的 logdet 均低于 sigmoid peak。TG entropy 接近或低于随机排序。GT mass/NLL 使用 GT，只能做诊断，不能成为单图部署时的置信度权重。

### 4.2 窄而错

补充描述性定义：每 seed×class×kp_idx 的 trace 最低四分位为窄，高误差仍为 >0.1。不是预注册的物理阈值，也不是训练阈值。

| Seed | Aura 窄且错 / 窄 | TG 窄且错 / 窄 |
|---|---:|---:|
| 42 | 26/172 (15.1%) | 192/328 (58.5%) |
| 43 | 25/172 (14.5%) | 163/328 (49.7%) |
| 44 | 24/172 (14.0%) | 141/328 (43.0%) |

TG 中窄热图仍频繁严重错位；GT r2 mass 能诊断这些错误，但不能部署。风险覆盖中 TG 保留最低 trace 的20%点，高误差率为63.5/48.8/46.2%，高于同 seed 的 sigmoid peak 筛选44.2/41.5/35.0%。

### 4.3 90% LOO 组覆盖与椭圆面积

下表为各点号 median area 的类内中位数。各 seed/class 的点号中位组覆盖约90.7%–90.8%，不能仅凭覆盖宣称不确定性有效。

| Seed | Aura heat eps1 / eps2 / circle | TG heat eps1 / eps2 / circle |
|---|---|---|
| 42 | .141 / .089 / .108 | 12.940 / 2.038 / 1.780 |
| 43 | .136 / .072 / .110 | 14.394 / 2.294 / 1.507 |
| 44 | .063 / .058 / .108 | 9.928 / 3.144 / 2.301 |

TG 热图椭圆在 eps1 下极大，eps2 虽明显改善仍劣于圆形基准。固定五折也显示类似敏感性；TG heat eps1 面积约10.6–14.3，eps2 约1.7–3.3。不同点号最差覆盖/面积、各置信水平详见 ellipse_calibration.csv。90% 固定五折的最差组覆盖：Aura seed43 kp1（eps2）83.72%；TG seed44 kp5（eps2）87.69%。LOO 的最差面积：TG seed42 kp8（eps1）319.45，eps2 下 TG seed44 kp8 仍达18.79。没有无限分位数。由于冻结模型历史上可能使用 Validation 选 checkpoint，内部覆盖不构成独立新组的正式保证。校准可产生保守集合，但不能证明 heat covariance 是 residual covariance。

## 5. Gate 决策

- **P0-3 real export：COMPLETE。** 三 seed 全量真实 Validation 导出已完成。
- **Heatmap-derived inverse-variance weighting：NO-GO。** 当前 spread/entropy 不能稳定优于 sigmoid peak，TG 尤其明显；面积效率对 epsilon 高度敏感。Aura 有有限潜力，不能掩盖 TG 失败。不得直接用 Σ_heat^{-1}、kp_conf 或 GT-support 作后续模型权重。
- **不确定性研究并未整体否定。** 后续可研究基于独立组校准的 residual covariance、结构对应错误与点相关漂移，但不启动训练；当前证据不证明错误的物理成因。
- 仍保持 P0-1/2/4/5 未闭环、Phase4/5 未最终通过；不预设 CSGE-Net。

## 6. 下一步（按交接顺序）

P0-1/2 需 exact 9.1/prepare_data.py、run_prepare.sh、10.12 metadata 的服务器端 SHA256 与列级 schema（不导出任何样本行），以及无样本的标签字段/坐标说明。P0-4 需人工点序、面板长边与不可见规则确认；P0-5 需正式 ISAR 成像/导出链和雷达标定参数。现有归档的缺失状态不因本轮导出而改变。仅当这些源头资料确实需要服务器/导师时再请求，不重复取本地已存在文件。

## 7. 边界声明

本轮未读取 Test/0.15、完整 aura.txt/tg.txt 或隔离的 manual_audit_manifest.csv；未读取 Train 图像、未训练、未使用 GPU、未修改冻结模型。保留 2026-11-26 manual_audit_manifest.csv 误打开事故披露：历史事故文件继续隔离，不使用其中任何内容。此声明限于本轮实际操作，不能消除历史事故。