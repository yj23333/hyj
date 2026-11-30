# ISAR-GSD 项目研究交接上下文

**交接版本：** 2026-11-27 v1.0  
**项目：** ISAR-GSD（单幅卫星 ISAR 图像连续横向 GSD 估计）  
**当前主线：** Track 2 — 数据/物理源头、坐标、几何可辨识性、关键点不确定性与创新性审查  
**正式实验线：** Track 1 — 9.16 Original / 11.9 V3 Canonical，冻结  
**交接目的：** 供新 ChatGPT 对话直接承接研究；本文件是研究上下文入口，不替代原始代码、数据、checkpoint、日志和完整证据包。

---

## 0. 新对话接手规则（先读）

新对话必须先完整阅读本文件，再按 `ARTIFACT_INDEX_20261127.md` 阅读专题材料。不得只根据本摘要推测未展示的源码实现；涉及网络层、张量形状、数据变换、loss、checkpoint 或运行参数时，以对应源码快照、配置、哈希清单和专题审计为准。

### 不可突破的研究边界

1. **Track 1 冻结。** 9.16 Original / 11.9 V3 Canonical 的正式源码、checkpoint、训练配置、正式预测与论文结果不得覆盖、修补或回写。
2. **Test/0.15 隔离。** `0.15 m/px` 是正式 Unseen 测试尺度。不得打开、复制、解析、统计、推理、训练、验证、调参或用于模型选择/创新决策。允许准确说明协议中存在 held-out 0.15；不要声称 0.15 数值从未出现在配置常量或类别定义中。
3. **原始标签 TXT 隔离。** 先前 P0 source export 曾包含完整 `aura.txt/tg.txt`，文件内含 held-out 记录。不得再次打开、复制、解析、筛选或重打包完整原始 TXT。后续优先索取标签解析/导出脚本、字段 schema、README 和不含样本行的坐标说明。
4. **隔离审计事故材料。** `manual_audit_manifest.csv` 曾在一次审查中被误打开，包含 held-out GSD 样本级记录。该文件已被明确隔离；不得再次打开、引用其任何样本值、行内容或图像路径。已有结论不依赖该文件。
5. **不提前训练。** 当前没有新模型训练授权。未通过 P0 数据/坐标/语义/生成链、Phase 4 数学 Gate 和 Phase 5 文献创新 Gate 前，不启动 P12 或其他新模型训练。
6. **不修改历史项目。** 只读使用 `/home/lcwt/SSD1/hyj/z/` 下既有项目；未来新开发只能放在独立新目录，不能覆盖 9.16/11.8/11.9。
7. **候选不是结论。** CSGE-Net 只是旧讨论中的候选名称，不是已确定架构。多尺度、deformable convolution、Pairwise、Shape-only、UPGC、Geometry V2 都不能自动视为最终方案。
8. **证据等级分开写。** 区分源码事实、哈希/文件身份事实、Train/Validation 派生统计、历史实验观察、数学推论、外部文献和待验证假设。相关性不能写成因果；合成仿真不能写成真实 ISAR 性能。
9. **Codex 角色受限。** ChatGPT/研究侧先确定科学问题、公式、假设、数据边界、验收标准；Codex 负责只读取证或经批准的实现，不得自行发明研究方向或启动实验。

---

## 1. 项目目标、数据和研究结构

### 1.1 研究目标

从单幅卫星 ISAR 图像估计连续横向 GSD（Ground Sampling Distance，m/px），重点是训练未见 GSD 条件下的连续泛化，而不是只识别训练中出现过的离散档位。

用户此前确认：同一状态组的不同 GSD 图像来自同一基础目标状态，卫星类别、姿态和时刻保持一致，主要变化与横向尺度有关。历史状态组标识为：

\[
s=(class\_name,\ pose\_raw,\ time\_raw).
\]

但“同一基础状态、主要变化为横向尺度”不等于已经证明图像由简单横向 resize 生成。真实机制仍可能是改变采样间隔、重采样、重新运行 ISAR 成像或其他后处理，必须由正式数据生成链证明。

### 1.2 V3 Canonical 数据协议（只列协议事实）

| Split | 图像数 | GSD |
|---|---:|---|
| Train | 1,419 | 0.05 / 0.10 / 0.20 / 0.25 |
| Validation | 335 | 0.05 / 0.10 / 0.20 / 0.25 |
| Test Seen | 420 | 0.05 / 0.10 / 0.20 / 0.25 |
| Test Unseen | 144 | 0.15 |

当前允许的几何和不确定性审计只使用 Train/Validation。当前 canonical Train/Validation CSV 的 group 数分别为 470/109，`group_key` 交集为 0。Train/Validation 均不含 0.15。

**严谨表述：** “0.15 samples/labels were excluded from training and validation.” 不要写成“0.15 数值从未在任何配置中出现”，因为历史配置/类别定义存在 0.15 相关常量。

### 1.3 两条主线

- **Track 1：正式实验线，冻结。** 9.16 Original / 11.9 V3 Canonical。六种模型 × 三个 seed 的正式主对比，以及消融、LOSO、Bootstrap、统计与效率比较已完成。论文写作和正式数字必须回到原始证据包核对。
- **Track 2：理论与创新线，当前工作。** 复审模型真正使用的信息、跨 GSD 几何规律、坐标/标签语义、雷达物理标定、关键点定位误差、不确定性、相对/绝对尺度可辨识性与创新边界。Track 2 不能回写 Track 1。

---

## 2. Track 1 正式基线：只读冻结

正式基线：
- `9.16 Original`
- `11.9 V3 Canonical`

历史主表六种方法：
1. ResNet18 Regression；
2. Regression Tree CNN adaptation；
3. PatchMSDNet clean-room adaptation；
4. LISE 2021 FIX2；
5. LEVIRDet-GSD scratch adaptation；
6. 9.16 Original Ours。

历史交接摘要中的 Unseen MAE：
- 9.16 Original：`0.017688 ± 0.001019`
- PatchMSDNet：`0.018230 ± 0.000756`

统计边界：每 seed 的 Ours-Patch 状态组 bootstrap CI 均跨 0，seed42 单次 PatchMSDNet MAE 略低。不能写成 9.16 在统计意义上显著优于 PatchMSDNet。正式论文数字必须核对原始逐样本预测、统计表和 Claim–Evidence Matrix。

### 2.1 9.16 / V3 结构信息（按现有源码审计摘要）

- 输入：RGB 224×224；
- ResNet18 image feature：256 维；
- satellite probabilities：2 维；
- pose probabilities：36 维；
- predicted keypoint-derived panel statistics：9 维；
- 拼接维度：303；
- `final_fusion_mode=geo_only`，最终输出来自 `gsd_geo`；
- `geo_only` 不代表纯解析物理模型：`geo_input_mode=full` 时，geo expert 输入包含 image latent、类别/姿态预测概率和 panel geometry；
- 模型是学习式 GSD 回归，不是解析 ISAR 反演；
- `kp_conf` 是 sigmoid heatmap peak，不是校准不确定性，也没有直接进入当前 geo GSD head。

参数量历史记录：总参数约 16,232,377，梯度活跃参数约 15,557,278。需要正式写论文时以实际 checkpoint/source snapshot 再核对。

---

## 3. 已完成研究工作与结论边界

### 3.1 H1：最终 `LIMITED_SUPPORT`

- H1 V1 的 `ROBUST_SUPPORT` 已被 V2/V3 独立证据审查取代。
- 最终只能写 `LIMITED_SUPPORT`，不得升级为 `ROBUST_SUPPORT`。
- F4 的 RGB 通道覆盖不完整；D1 后续解释了 G/B 通道退化的预处理根因，但这不改变 H1 的有限支持结论。
- 不把辐射统计关联直接写成因果捷径证明。

### 3.2 D1：原始图像通道与辐射统计复算完成

范围：V3 Canonical selected manifest 指定的 1,754 张 Train/Validation BMP、2,000 个 Positive Pair；无 Test/0.15、无训练、无 GPU。

关键事实：
- 1,754 张均为 512×512、24-bit、未压缩 RGB BMP；
- 原始 R/G/B 均存在非零 Sobel 梯度；
- G 通道 699/1,754 张 `p1=p99`（39.85%）；
- B 通道 1,736/1,754 张 `p1=p99`（98.97%）；
- 冻结逐通道 p1–p99 robust normalization 在 `p99<=p1` 时将该通道置零，导致归一化后梯度为零；
- 2,000 pairs 中 R 两方向均有限 2,000；G 两方向均有限 746；B 两方向均有限 7；
- 18/18 GSD-pair strata 与分层 group-cluster bootstrap 支持 raw radiometry 与 GSD 的组内负向关联。
结论：G/B NaN 的根因是稀疏通道 p1–p99 normalization collapse，而不是原图文件损坏或原始图像完全没有空间梯度。辐射统计与 GSD 的关联提示潜在 shortcut 风险，但不证明模型因果性地使用了捷径。

### 3.3 D2-A/B：几何—辐射诊断完成（样本范围必须保留）

- 使用 180 组分层 pair，不是 2,000 pair 全量复算。
- G/B 通道的 GSD 线索主要体现在空间占据率；G 支持区域几何对齐更明显，B 证据较弱。
- 做过支持掩码阈值敏感性、条件强度/归一化和空间打乱负对照。
- 不得因 NCC 增高就宣布某种正值归一化为最佳方案。

### 3.4 D2-C V2.2：冻结模型反事实输入诊断完成

- 模型：9.16 Original / V3 Canonical；seed 42/43/44。
- 数据：Validation 335 张、109 groups。
- 六条件 × 335 × 3 seeds = 6,030 predictions；CPU/no training/no GPU。
- C0 Original MAE 约 0.00746。
- 幅值干预 C1A/C1B/C2 使绝对 MAE 大幅恶化，但组内 GSD 排序仍约 97.6%–99.8%。
- 强空间打乱 C3/C4 使预测接近下界、MAE 显著恶化。
结论：绝对校准对输入强度分布敏感；某些幅值干预下相对排序仍较稳。排序稳定不等于绝对 GSD 正确；不能写成已经证明模型学到物理几何，也不能写成已证明辐射捷径的因果结论。

### 3.5 D2-D：GT 几何、模型预测几何与 P7 诊断完成

经验 GT 规律：
\[
x(g)\approx A/g,\qquad y(g)\approx C.
\]
它是当前 Train/Validation 标签坐标的强经验规律，不是已确认的通用 ISAR 物理定律，也不证明图像强度层做了横向 resize。

P7 历史结果：
- P6/P7 三 seed 平均 MAE 约 0.004590 / 0.004573，平均改善仅 0.374%；
- P7 关键点归一化误差恶化约 13.25%，PCK@0.05 下降约 34.36%；
- 历史梯度探针显示乘权后的等变梯度相对关键点监督梯度偏强：Backbone X 约 2.10×、Y 约 1.73×；Keypoint head X 约 2.40×、Y 约 1.82×；
- P7 普通加权求和，没有梯度协调。
判断：等变项过强并与关键点监督冲突是有力解释，但不是严格因果证明。不得直接复活 P7，也不得照搬旧权重。

### 3.6 D2-E：5,000 次合成坐标仿真完成（不是模型实验）

只验证代数性质：
- Pairwise 可消除共同平移；
- 独立点噪声下差分方差增大；
- 单点异常会污染该点参与的多条 pair；
- Shape-only 消除整体尺度，因此不能独立承担绝对 GSD。
不含真实 ISAR 图像、不含模型训练，不得引用为真实性能提升。

### 3.7 D2-F：零均值对比子空间补充审计完成

对关键点向量使用 Helmert/正交对比基 \(Q\)，满足 \(Q^TQ=I,\ Q^T1=0\)，构造 \(z_x=Q^Tx,\ z_y=Q^Ty\)，消除共同平移且避免完整点对图的伪重复自由度。

GT Train/Validation：
- Train 1,613 个组内 GSD pair；Validation 387 个；
- Aura x 对比残差中位数：Train `8.68e-5`，Val `9.33e-5`；
- TG x 对比残差中位数：Train `4.49e-4`，Val `4.59e-4`；
- y 漂移中位数约 `1e-5` 或更低。
这说明 GT 标签中的相对横向尺度关系非常稳定，纵向对比近似不变。

冻结预测 Validation（既有预测的离线后处理，没有重新推理）：
- Aura：774 pairs，预测 x 比例拟合残差中位数 `0.1756`，GT 对应 `0.000093`；
- TG：387 pairs，预测 x 残差中位数 `0.6481`，GT 对应 `0.000459`；
- 预测 y 漂移中位数 Aura `0.1560`、TG `0.4973`，GT 约 `5.6e-6`、`7.0e-6`；
- x 误差中的零均值形变分量平方误差占比中位数：Aura `85.1%`、TG `93.7%`。
判断：冻结模型预测没有恢复 GT 的跨尺度结构稳定性；误差不只是共同平移。不要简单增加 Pairwise loss 权重。

---

## 4. P0：数据谱系、坐标、语义和物理生成链的最新状态

### 4.1 11.2 → 11.3 → 11.8 Train/Validation 文件身份

已新增 checksum 证据：
- 11.3 `MANIFEST_SHA256.txt` 的 `data/group_prepared/train.csv` 与 `val.csv` 哈希，与 11.8 实际 canonical Train/Val 哈希完全匹配。
- Train SHA256：`6c20723553c2e5e104fc3a77d5063407ac05bea9db61ce39e6acb9049407efa4`
- Val SHA256：`d47b42841068a7047cea6d784e780c6eb62111c20e0a1a56666d516121cde64f`
- 因此 11.8 CSV 内容身份符合 11.3 发布清单；但 11.3 原 CSV 字节原件未包含在当前归档，属于 checksum-manifest identity，不是本地原件直接逐字节比较。
- 11.8 `SOURCE_PROVENANCE.md` 写的 `11.3/inputs/group_disjoint_prepared` 与 11.3 README/checksum 的 `11.3/data/group_prepared` 不一致，属于文档路径错误/未证实路径表述。
- 11.2/11.3 `input_manifest.json` 记录的生成时 `out_dir=results/upgc_phase1_seed42/group_prepared` 与发布包重组路径 `data/group_prepared` 要分开理解。

### 4.2 最上游数据来源仍未闭环

- 11.2/11.3 manifest 记录 metadata 路径 `/home/lcwt/SSD1/hyj/z/10.12/prepared/metadata.csv`，SHA256 为 `4a67bf1723adb807f4b67786effce0ff5ec00c335f9fc131283ef9836bae058c`。
- metadata 原件未归档，无法本地重算其 hash。
- 10.12 README 指向 9.1 的 metadata/prepare workflow，但 exact `9.1/prepare_data.py` 与 `run_prepare.sh` 未在冻结归档中找到。
- 不能用 5.16、6.15、7.23、8.12、9.16 的 prepare_data.py 代替 9.1 版本，除非拿到版本关系或 hash 证据。
- 11.3 manifest 的 heldout_gsd=0.15 是协议元数据；不能读取相应 heldout 样本。

### 4.3 `/224` 与 `/256`：必须按实验分支区分

| 分支 | 实际 keypoint scale | 证据与解释 |
|---|---:|---|
| Track 1：11.9 Canonical `original_916` | 224 | benchmark config/wrapper 实际使用 `/224` |
| Track 2 历史 P7：11.8 `equiv_v1` seeds 42/43/44 | 256 | 三个 seed args 均记录 `/256`，符合当前 512 center-relative contract 的条件性物理映射 |

当前配置/文档支持 512×512 原图、中心 `(256,256)`、CSV 已 center-relative、Y 向下、不应再次减中心。若 CSV 值确为原图 512 frame 的中心相对像素偏移，则物理一致的归一化为 `/256`。V3 Original916 的 `/224` 相对 `/256` 放大 `8/7 = 14.286%`。

**最重要的限定：** exact 9.1 label exporter 缺失，因此 `/224` 是高可信坐标注册风险，不应写成已被完全证明的历史训练 bug。`/224` 是 Track 1 的历史训练目标口径；`/256` 是在原图坐标契约假设下的物理输入定位口径。两种误差回答不同问题，不可互相替代，也不能修补冻结基线。

其他坐标风险：
- 可选 external-keypoint loader 的归一化存在独立问题；当前 V3 Canonical 没有启用该路径。
- Dataset resize 图像时没有对原图尺寸做 fail-fast 断言。
- 像素中心是 `(256,256)` 还是 0…511 像素中心 `(255.5,255.5)` 的半像素约定仍未闭环；该问题小于 `/224` vs `/256` 的主尺度差，但要单独记录。

### 4.4 Train/Validation 当前数据核验

| 指标 | Train | Validation |
|---|---:|---:|
| 行数 | 1,419 | 335 |
| group 数 | 470 | 109 |
| Aura 行数 | 740 | 172 |
| TG 行数 | 679 | 163 |
| GSD | 0.05/0.10/0.20/0.25 | 0.05/0.10/0.20/0.25 |

- group overlap = 0。
- Train：Aura 全 4 点，TG 全 8 点。
- Validation：Aura 全 4 点；TG 162 行 8 点，1 行 4 点。
- 唯一异常行：`TG_pose99_time601`，GSD=0.05，`num_keypoints=4`。该 group 在当前 Validation CSV 只有这一行；不能说当前 Validation 中存在一对可直接比较的同组异常图像。
- 先前路线图“需要两张 TG 异常 Validation 图像”的旧计划，应由当前 CSV 复核结果更新：目前只确认一条 Validation 记录，且既有审计指出精确 Aura 同状态 GSD=0.05 对照图缺失。
- 不补标、不删除、不用推测代替图像/标注来源证据。

### 4.5 物理关键点语义

配置能描述 Aura 4 点、TG 8 点、panel slices、edge group 等映射，但不能当作人工语义核验：
- TG 7 m 长边究竟对应 kp1–kp2/kp3–kp4，还是 kp2–kp3/kp4–kp1，需要人工确认；
- 需要确认八个 TG 点是否确实对应两个太阳翼的物理角点、编号方向是否一致或可由矩形对称变换解释；
- Aura 只有 14.96 m 长度来源，宽度未解决，不进入绝对矩形主实验；
- `keypoint_mappings.json` 的 `TG long_edge_group=A/axis=0`、`Aura group=B/axis=1` 是配置，不是人工核验结果；
- `RANGE_GSD` 必须来自生成脚本、雷达参数或独立标定，不能从训练标签反推；当前 effective range GSD 仍 unresolved。
- Geometry V2 的 affine + ideal orthographic singular-value inverse 是候选数学/诊断基线，不是完整 ISAR forward model；TG rectangle oracle 因 coverage/calibration blockers 为 No-Go，不得宣称绝对标定已解决。

### 4.6 正式 ISAR 生成链

仍未找到可被认定为官方的完整生成链。需追踪：
- 输入究竟是 Range-Doppler、Range-Cross-range 还是已标定二维 ISAR 图像；
- 载频/波长、带宽、脉冲宽度、PRF、采样率、角速度/合成孔径角；
- 回波仿真、距离压缩、方位处理/聚焦、成像算法；
- PSF、旁瓣、range/cross-range resolution；
- 像素网格间距、名义 GSD、effective GSD、resolution-cell spacing 的区别；
- 裁剪、插值、抗混叠、重采样、归一化和量化处理。
TG1、MetaPoint、论文复现工程只能标记为 `CANDIDATE_NOT_OFFICIAL`，不能代替导师正式数据生成链。

---

## 5. P0-3：Heatmap 不确定性审计状态（非常重要）

### 5.1 已完成

- 源码确认 P7 forward 返回完整 `keypoint_heatmaps`，形状为每点 64×64；
- SoftArgmax 使用 `softmax(temperature × logits)`，temperature=20；
- `kp_conf_per_point` 是 `max(sigmoid(logits))`，源码明确说明不是 calibrated probability；
- 现有 D2-C/D2-D CSV 只有坐标和 sigmoid peak，没有完整 64×64 logits/probability map，不能从单个 peak 反推出 covariance；
- P7 seeds 42/43/44 checkpoint hash 与 `best_model.sha256` 匹配；关键源码和 Validation CSV hash 与 run manifests 匹配；
- P0-3 V1 exporter 的 4/4 数学单测通过，三个 seed 在精确 source snapshot 上完成 checkpoint load + dummy forward；
- V2 exporter 已完成静态复核和加固：checkpoint SHA 缺失即 fail-closed；固定断言 224/256/64/temperature20/8点；固定验证 335 rows/109 groups/Aura172/TG163/四种 source GSD；增加 GT-neighborhood mass 与 nearest-cell NLL，识别“窄而错”的 heatmap。

### 5.2 仍未完成

**完整 Validation 图像的真实冻结推理/heatmap 统计导出尚未运行。** 本地 P0-3 包没有完整 Validation 图像目录，因此尚无真实全量 heatmap covariance/entropy/GT-support CSV。不要误把 dummy forward 当成完整 Validation 结果。

V2 导出计划只针对冻结 P7 seeds 42/43/44 的 Validation，CPU-only、eval/no_grad、无训练、无 GPU、无 Test/0.15。应导出：
- `cov_xx/cov_xy/cov_yy`、协方差特征值；
- entropy、effective support；
- softmax top1/top2 cell ratio（注意不是两个局部模式的分离度）；
- sigmoid peak；
- SoftArgmax 坐标、GT 坐标和历史训练目标误差；
- nearest GT cell NLL；
- GT 半径 1/2/4 cells 的概率质量。

### 5.3 现有 sigmoid peak 的可靠性很弱

控制关键点编号后：
- Aura 点内 Spearman(conf,error) `-0.050`，95% CI `[-0.112, 0.004]`，低置信度识别高误差 AUC `0.510`；
- TG 点内 Spearman `-0.189`，95% CI `[-0.235, -0.138]`，AUC `0.588`。
因此不能令几何权重等于 `kp_conf` 或其倒数。Heatmap covariance 也不能直接等同真实定位误差 covariance，必须做 group-aware calibration。

### 5.4 导出后预注册统计方案

- 以 `group_key` 为独立单位，不可按图像随机拆分；
- 三个 seed 是同一批图像的重复预测，不是三倍独立样本；分别校准，再汇总中位数/范围/最差 seed；
- 每个 class×kp_idx 分层；
- 检查 trace/logdet covariance、entropy、effective support、GT-neighborhood mass 与定位误差的点内排序/AUC；
- 做 leave-one-group-out 或 group-held-out conformal calibration；
- 报告 50/68/80/90/95% 椭圆覆盖率、椭圆面积和最差点；
- 只有点内预测力稳定且组级覆盖可靠，才可考虑 geometry weighting；若 heatmap 窄而错普遍存在，不能把 spread 当作误差方差。

---

## 6. Phase 4 数学可辨识性：当前已形成的预备框架

本轮新增独立数学备忘录，仍是理论候选，不是模型定案。

### 6.1 三个问题必须分开

1. **结构对应：** 不同 GSD 的 kp 是否代表同一物理结构/同一标注定义？如果点序/语义变化，尺度律可能失效。
2. **相对横向尺度：** 同状态组两张图像的零均值横向对比向量可满足 \(z_b^x \approx s z_a^x\)，理想 \(s=g_a/g_b\)。需要结构对应稳定、横向跨度非退化和噪声模型合理。
3. **绝对 GSD：** 单幅图像 \(z^x=\alpha/g\) 中，若物理结构尺度 \(\alpha\) 未知，则 \((\alpha,g)\to(c\alpha,cg)\) 观测不变，绝对 GSD 不可唯一辨识。必须有独立物理尺度、姿态/投影模型、雷达标定或其他经验证的绝对锚点。

### 6.2 统计表示与候选估计器

取 \(Q^TQ=I,\ Q^T1=0\)，定义 \(z_x=Q^Tx,\ z_y=Q^Ty\)：
- 消除共同平移；
- 保留 \(K-1\) 个独立零均值几何自由度；
- 比完整 \(K(K-1)/2\) pairwise 图少伪重复。

候选：
- Pointwise：保留绝对位置，但对平移/坐标契约敏感；
- Pairwise/contrast：消除共同平移，但不自动抗点噪声/点相关形变；
- Shape-only：消除整体尺度，不能独立回归绝对 GSD；
- panel/edge robust aggregation：可能抑制异常点，但依赖点序与面板语义已核实；
- LS/TLS/GLS：可作为组内相对比例估计器候选。两图均有噪声时不能简单把单向 LS 当作无偏；需考虑 errors-in-variables 和跨图像 covariance。

### 6.3 不确定性传播

每点 heatmap covariance 先变换到对比空间：
\[
\Sigma_z=Q^T\Sigma_{point}Q.
\]
还需考虑同图点间相关、跨 GSD 图像误差相关、共同漂移和点相关散射漂移。Heatmap spread 不是自动校准的 localization error covariance。

---

## 7. Phase 5 文献初审与创新边界

已完成两层定向筛查：
- P0 Next Stage 内有 11-paper literature matrix / novelty screen；
- 本轮新做 ISAR cross-range scaling 与物理链定向初审。

目前必须承认的先例：
- Xu, Zhang & Xing (2014)：两个子孔径 ISAR 图像的 SIFT/SURF 特征匹配 + RANSAC + 有效转角速度估计，已用于 cross-range/azimuth scaling。不能声称“首次用特征点几何做 ISAR 横向尺度标定”。
- Anger et al. (2024)：卫星 ISAR 系统与处理链；cross-range 与中心频率/合成孔径角/角速度采样有关。
- Czerwinski & Usoff (2014)：range resolution 与带宽、cross-range resolution 与波长/合成孔径角的物理关系。
- Guo et al. (2024)：CAD/电磁回波仿真/ISAR 成像 + 三帧图像序列 CNN 姿态回归已有先例。
- 2024 One-Bit Cross-Range Scaling：echo-domain cross-range 标定方向仍在发展。
- 2017 non-uniform rotating target affine-invariant normalization/weighted averaging 也是相关先例。

**潜在差异只能作为待验证假设：**
1. 单幅图像、无原始回波/子孔径序列条件下的连续 GSD 估计；
2. group-disjoint 的未见目标状态/未见尺度泛化协议；
3. 将结构对应、相对横向尺度与绝对标定显式分离；
4. 面向 ISAR 散射漂移的组级不确定性校准。
必须先确认项目实际输入和标签定义，再逐公式比较 prior art。当前文献工作是定向初审，不是完整系统综述，也不能直接形成最终 novelty claim。

---

## 8. 当前阶段 Gate 状态

| Gate / 工作包 | 状态 | 说明 |
|---|---|---|
| Track 1 | FROZEN | 正式基线不可修改 |
| H1 | COMPLETE / LIMITED_SUPPORT | 不升级结论 |
| D1 | COMPLETE | 1,754 images / 2,000 pairs |
| D2-A/B | COMPLETE WITH SCOPE | 180-pair diagnostics |
| D2-C V2.2 | COMPLETE | 6,030 predictions; no causal overclaim |
| D2-D | COMPLETE DIAGNOSTICS | GT law / coordinate / P7 |
| D2-E | COMPLETE / SYNTHETIC ONLY | 5,000 synthetic coordinate trials |
| D2-F | COMPLETE / TRAIN-VAL ONLY | GT contrast law + frozen prediction contrast post-processing |
| Phase 0 archive freeze | COMPLETE WITH DOCUMENTED GAPS | 两个分卷、manifest/checksum audit；不是所有源头文件都齐全 |
| P0-1 label/export provenance | PARTIAL / BLOCKED | exact 9.1 exporter、metadata 原件缺失；raw full TXT 不重读 |
| P0-2 split provenance | PARTIAL, IMPROVED | 11.3 release manifest 与 11.8 Train/Val hash 匹配；最上游 metadata/source script 缺失 |
| P0-3 coordinate contract | PARTIAL / BRANCH-SCOPED | Track1 `/224` 与 P7 `/256` 已区分；pixel-center 和 exporter 仍待确认 |
| P0-4 physical semantics | UNRESOLVED | 配置映射不等于人工逐点物理语义确认 |
| P0-5 official ISAR generation | MISSING | 未找到可认定为官方的完整链 |
| P0-3 heatmap uncertainty | EXPORTER READY, REAL VAL EXPORT PENDING | V2 脚本静态审查/测试完成，真实全量 Validation 导出未运行 |
| Phase 4 math | PRELIMINARY COMPLETE | 相对/绝对可辨识性和噪声传播已形成备忘录 |
| Phase 5 literature | INITIAL SCREEN COMPLETE | 定向初审，需系统比较 |
| Phase 6 architecture | NOT STARTED | 不预设模型 |
| Phase 7 training | NOT AUTHORIZED | 不启动 |
| Phase 8 Test/0.15 | NOT AUTHORIZED | 仍隔离 |

---

## 9. 后续工作计划（按依赖顺序，不跳 Gate）

### Step 1 — 整理并执行 P0-3 Heatmap V2 只读导出（优先级高）

**前提：** 能访问原始 Validation 图像与 exact P7 frozen source/checkpoints。优先在服务器运行已审查的 V2 exporter；如果改在本地执行，必须先确认完整 Validation 图像文件与路径哈希匹配。

范围：P7 seed42/43/44，335 张 Validation、109 groups；CPU-only；eval/no_grad；不训练、不更新权重、不使用 GPU、不访问 Test/0.15。

交付：
- 每 seed 的 heatmap covariance/entropy/GT-support CSV；
- per-class/per-keypoint/group summary；
- group-aware calibration / conformal coverage；
- 三 seed 汇总和最差点/最差 seed；
- SHA256、运行日志、输入 split hash、边界声明。

验收：
- exporter 的 fail-closed SHA/config checks 全部通过；
- 实际使用 hash-verified 335-row val.csv，不按 checkpoint 中 328 的旧 metadata 截断；
- 只产生 Validation 派生统计，不保存/泄露 Test/0.15；
- 不把 heatmap covariance 直接叫 error covariance；
- 不把 sigmoid peak 或 top1/top2 cell ratio误称校准概率/双峰分离度。

### Step 2 — 补齐 P0-1/P0-2 上游数据准备证据

只读请求：
1. exact `/home/lcwt/SSD1/hyj/z/9.1/prepare_data.py`；
2. exact `/home/lcwt/SSD1/hyj/z/9.1/run_prepare.sh`；
3. 不含样本行的 schema、README、坐标字段说明；
4. 10.12 metadata 的服务器端 SHA256 与列级 schema（不导出任何 held-out 行）；
5. 如有必要，服务器端核对 11.3 train/val hash，不重新上传 Test/0.15。
不得用旧版本脚本替代 9.1；不得重新读取/复制完整 `aura.txt/tg.txt`。

### Step 3 — 补齐 P0-4 物理语义

- 找到安全的人工标注 SOP/说明或让标注者/导师确认；
- 明确 Aura kp1–kp4 的物理对象；
- 明确 TG 两 panel 的点序、长边边组和遮挡/不可见规则；
- 确认 TG 7m×3m 与当前被标注角点是否一一对应；
- 确认 Aura 宽度是否存在可靠来源；没有则不做绝对矩形假设；
- 任何逐样本材料必须先保证不含 held-out/Test/0.15，且不得使用被隔离的 `manual_audit_manifest.csv`。

### Step 4 — 补齐 P0-5 正式 ISAR 生成链

向导师/服务器源代码请求正式生成器、雷达参数、成像和导出处理流程。明确：
- Range vs cross-range 轴定义；
- 名义 GSD、effective pixel spacing、resolution cell 的关系；
- 是否更改 PRF、角速度、合成孔径角、频率/带宽；
- 是否重采样、裁剪、插值、抗混叠、量化。
若找不到官方链，标记 MISSING，不用第三方 renderer 冒充。

### Step 5 — 完成 Phase 4 数学 Gate

在语义和生成链证据基础上：
- 完善相对尺度估计的 LS/TLS/GLS 与 errors-in-variables；
- 比较 Pointwise、Pairwise、Helmert contrast、panel-level robust aggregation；
- 推导 covariance propagation、共同/相关误差和点相关漂移；
- 构造可辨识性反例；
- 明确绝对 GSD 所需物理锚点；
- 写出可证伪假设和失败判据。

### Step 6 — 完成 Phase 5 系统文献审查

围绕 ISAR cross-range calibration、单幅 ISAR regression、keypoint/feature registration、scale/anisotropic equivariance、uncertainty calibration、deformable/multiscale networks、physical calibration 建立矩阵。每篇核对完整论文、输入信息、标签、假设、方法公式、评估协议、代码/数据可用性和与本项目差异。不得以“多尺度 backbone”作为唯一创新声明。

### Step 7 — Phase 6 候选架构比较（仅 Gate 4/5 通过后）

比较 2–3 个候选，而不是预设 CSGE-Net：
- structure/correspondence representation；
- relative cross-range scale measurement；
- absolute calibration/anchor；
- radiometry vs spatial support separation；
- uncertainty-aware robust keypoint matching；
- multi-scale/deformable feature extractor；
- direct visual regression baseline。

每个候选必须给公式、张量形状、数据流、物理假设、参数/计算量、失败模式、消融矩阵、梯度预算和可证伪指标。

### Step 8 — Phase 7 独立实现与源 GSD 验证（需另行批准）

只在全新目录实现；先单测、坐标变换测试、合成反例、group-disjoint/leakage 审计、forward/backward smoke（另行批准）、梯度预算。训练只允许源 GSD 0.05/0.10/0.20/0.25，多 seed，Validation 只用于预注册模型选择。不触碰 Test/0.15。

### Step 9 — Phase 8 最终测试与论文

方法、超参数、阈值和模型选择完全冻结后，才可另行申请一次正式 Test Seen/Unseen 评估。当前不授权、不收集 Test/0.15。之后完成论文 Methodology、Experiments、Results、Ablation、Limitations、Related Work、Discussion 和投稿前证据审计。

---

## 10. 研究侧 / 工程侧 / 用户分工

### ChatGPT（研究侧）
- 科学问题、文献检索、物理解释、数学推导、创新性审查；
- 对 Codex 任务书和结果做独立审查；
- 不在缺少源码时猜实现；
- 在前提不成立时主动停止或重设研究问题。

### Codex（工程侧）
- 只读恢复源码/数据/日志、hash/provenance；
- 执行已审核的导出脚本和单元测试；
- 只有研究方案与验收标准通过后才实现新模型；
- 所有结果提供 source path、config、data hash、checkpoint hash、运行日志和 boundary certificate；
- 不自行决定模型创新，不擅自训练或更改协议。

### 用户
- 提供项目源文件、服务器访问/导出结果和导师资料；
- 关键研究方向和新训练由用户与研究侧确认；
- 用户此前授权研究侧按合理顺序推进，但不意味着允许违反上述边界。

---

## 11. 重要边界事故披露（必须保留）

2026-11-26，在审查 TG 物理点序时，研究侧误打开：
`02_LABEL_SEMANTICS_AND_COORDINATES/11.2/results/upgc_phase1_seed42/keypoint_semantics/manual_audit_manifest.csv`。

该文件含逐样本 held-out GSD 记录，违反当前 Test/0.15 隔离要求。后续已作如下处理：
- 不再打开、解析、筛选、统计或引用该文件；
- 不使用从该文件看到的任何样本值、行内容或图像路径；
- 将其视为隔离材料，不纳入证据矩阵；
- 已有坐标偏移和组内配对统计独立来自 Canonical Train/Validation CSV，不依赖该文件；
- 只继续使用不含样本级记录的 README、配置和源码。

新对话必须知悉此事并继续隔离，不能假装未发生，也不能继续使用该文件中的信息。

---

## 12. 当前关键文件与新对话上传建议

### 12.1 本次交接包内已包含

- 当前交接 Markdown / Word；
- 新对话启动提示；
- Artifact Index；
- 原 `PROJECT_MASTER_CONTEXT.md`；
- 原始交接总纲；
- 2026-11-26 长期研究路线图；
- P0 provenance reconciliation；
- Coordinate Contract v1；
- P0-3 confidence audit 与 group-aware calibration protocol；
- D2-F GT / frozen-prediction contrast audit 与 uncertainty design；
- Phase 4 identifiability memo；
- 最新定向 ISAR cross-range literature audit；
- 小型证据 ZIP：P0 Next Stage、P0-3 V2、P0 Phase1、Phase4、Literature audit。

### 12.2 如需在新对话检查原始项目证据，再额外上传

优先：
1. `ISAR_GSD_RESEARCH_HANDOVER_PACKAGE_20261126(1).zip`（55 MB，主证据包）；
2. `ISAR_GSD_HISTORICAL_SOURCE_20261124_nested.zip`（历史源码）；
3. `ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART1_OF_2.zip`；
4. `ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART2_OF_2.zip`；
5. 需要实际运行 P0-3 时，确认有完整 Validation images 和 P7 source/checkpoints。

不要为了“保险”把所有历史包一次性重复上传。先按具体任务调用对应证据。

### 12.3 明确不要重新上传/打开的材料

- 不要上传或打开完整 raw `aura.txt/tg.txt` 文件；
- 不要打开被隔离的 `manual_audit_manifest.csv`；
- 不要提供任何 Test CSV、Test 图像、Test 标签或 0.15 样本；
- P0 source evidence export ZIP 虽然存在，但其中包含完整 raw label TXT；新对话若收到该包，必须跳过/隔离这些完整 TXT，不得解析其内容。

---

## 13. 新对话第一轮应该怎么做

1. 阅读本文件与 Artifact Index；
2. 回复简短具体的交接完整性确认，复述 Track 1/Track 2 状态、坐标分支、P0 缺口、Heatmap 导出状态和硬性边界；
3. 不重复 H1/D1/D2-C/D2-D/D2-E/D2-F 已完成工作；
4. 先检查是否已有实际 P0-3 V2 heatmap 导出结果；若没有，执行前先核对服务器/本地文件可用性和 hash；
5. 按 Step 1→4 补齐 P0，再完成 Phase 4/5，最后才讨论架构；
6. 不要先给用户一串重复背景问题，不要直接让 Codex 训练。

**一句话研究原则：先把数据和物理问题定义清楚，再设计模型；先证明值得训练，再消耗训练资源。**