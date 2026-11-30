# ISAR-GSD 服务器离线归档验收与首轮源头审计

日期：2026-11-26  
归档：`ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART1_OF_2.zip` + `...PART2_OF_2.zip`

## 1. 归档完整性验收

- PART 1 ZIP：可解压，`zipfile.testzip()` 无错误；21 entries；解压字节 401,297,438。
- PART 2 ZIP：可解压，`zipfile.testzip()` 无错误；2,166 entries；解压字节 278,311,613。
- 合并后 2,045 个文件（包括两个卷各自的 split README 和卷级 SHA256 文件）。
- 全局 `SHA256SUMS_FULL_ARCHIVE.txt` 声明 2,040 个文件；逐一计算后 missing=0、mismatch=0。
- `FILE_MANIFEST.csv`：2,025 个源文件记录，均标记 `HARDLINKED_VERIFIED`。
- `COLLECTION_SUMMARY.json`：源文件复制数 2,025；源文件总字节 657,547,820；search hits 59,837；checkpoint 9/9；missing/skipped entries 20；boundary status PASS。
- 两卷分别有独立的 `SHA256SUMS.txt`，不能互相替代；全局清单才用于完整 archive 内容核验。

**验收结论：两个上传分卷及其合并内容完整性通过。** 这只证明归档字节与 Codex 生成的清单一致，不自动证明清单中每个科学结论或边界声明正确。

## 2. 九个 checkpoint 独立哈希核验

`CHECKPOINT_HASH_AUDIT.csv` 中 9/9 为 MATCHED；全局 SHA256 文件也覆盖这些文件。包含：
- V3 Canonical seed42/43/44；
- P6 seed42/43/44；
- P7 seed42/43/44。

未加载 checkpoint、未实例化模型、未推理、未训练。后续可把这些 checkpoint 用于只读离线分析，但须先确认对应运行配置与模型代码版本。

## 3. 边界审查：证书 PASS，但需精确解释

`BOUNDARY_CERTIFICATE.json` 声明：
- test CSV/images/labels copied/opened = 0；
- 0.15 samples copied/opened = 0；
- raw aura/tg TXT copied/opened = 0；
- model loads/training/inference/GPU = 0。

归档中未发现完整 `aura.txt` 或 `tg.txt`，也没有 Test CSV、Test 图像或 0.15 样本行文件进入归档。

但 11.3 `data/group_prepared/split_report.json` 是一个汇总元数据文件，其中包含 `test_seen` 的分区统计，以及 `test_unseen` 144 rows / 144 groups / GSD 0.15 的汇总计数。它不包含 Test 图像路径或逐样本标签，但说明采集器复制并保留了 Test/0.15 的**聚合协议元数据**。

因此应将边界表述精确为：
- 未复制或读取 Test 样本级 CSV/图像/标签；
- 未复制 0.15 样本级数据；
- 归档中存在描述 Test/0.15 分区的汇总统计元数据。
若项目规则把“任何 Test/0.15 信息”也定义为禁止，而不仅是样本级访问，则这份聚合报告应从后续研究材料中隔离；不要再从它提取任何 Test/0.15 结果。

## 4. 11.3 数据谱系：找到上游说明，但缺关键 split CSV

归档包含：
- 11.3 `gsd_generalization/` 的核心源码、配置、测试、README；
- `data/group_prepared/input_manifest.json`；
- `data/group_prepared/split_report.json`；
- seed42 screen 的部分 run manifest 与 summary。

`input_manifest.json` 指向：
`/home/lcwt/SSD1/hyj/z/10.12/prepared/metadata.csv`
SHA256：
`4a67bf1723adb807f4b67786effce0ff5ec00c335f9fc131283ef9836bae058c`

split report 的 Train/Val 统计：
- Train 1419 rows / 470 groups；
- Val 335 rows / 109 groups；
与之前 canonical CSV 审计数量一致。

但 `11.3/inputs/group_disjoint_prepared/` 中的 train.csv、val.csv、input_manifest、split_report、config、README 均缺失。实际归档的 11.3 split 目录是 `data/group_prepared/`，而且只有 manifest/report，并没有 Train/Val CSV。11.8 `SOURCE_PROVENANCE.md` 文字称其 CSV 从 `11.3/inputs/group_disjoint_prepared/` 复制，与归档中的 11.3 实际目录布局不一致。

**结论：目前只能证明 11.3 的一份 group-prepared split report 与 canonical Train/Val 行数/组数相同；不能证明 V3 当前使用的 CSV 与该 split report 是逐行同一文件。** 需要用已上传 P0 审计包中的 Train/Val CSV 与 11.3 源文件哈希/行内容对照；11.3 split CSV 缺失是归档缺口。

## 5. 坐标契约与 V3 代码核验

11.8 `configs/geometry_contract.json` 明确写：
- 原图 512×512；
- 原点 `image_center`；
- center `(256.0,256.0)`；
- CSV keypoints 为 center-relative；
- 不应再次减中心；
- 图像 y 轴向下。

11.8 `configs/keypoint_mappings.json` 写：
- coordinate system `original_512_centered_pixels`；
- Aura 4 keypoints，单 panel；
- TG 8 keypoints，两个 4 点 panel；
- TG 两个 panel shared numbering direction；
- Aura long-edge group B；TG long-edge group A。
但同一 contract 也明确：TG 7×3 m prior 尚未验证其与被标注角点的物理对应；Aura 14.96 m 已记录，但 panel width 未知。

V3 `11.9/configs/benchmark.json`：
- image_size=224；
- heatmap_size=64；
- original_916 `keypoint_scale=224.0`。

V3 `benchmark/train.py` 将 `keypoint_scale` 从 config 传给 `ISARGSDDataset`。`dataset.py` 将 CSV 中 x/y 直接除以 `keypoint_scale`，随后把 normalized coordinates 映射到 64×64 heatmap：
`px=(x_norm+1)/2*(64-1)`，y 同理。

若 CSV 坐标确为 512 原图中心相对像素坐标，且坐标范围以图像半宽 256 为归一化基准，则与 `/256` 相比 `/224` 会把归一化坐标放大 `256/224=8/7`，即 14.286%。这与已知 D2-D 结论一致。此处并非 224 输入 resize 自动要求分母 224：图像 resize 与标签坐标的物理/原图坐标系是两件事，必须保持显式变换契约。

另外源码存在两个不同默认值：
- `ISARGSDDataset.__init__` 默认 `keypoint_scale=256.0`；
- benchmark train 的 config fallback 为 224.0；
- 当前正式 benchmark config 显式设置 224.0。
因此实际 run 应以运行时 config/args/run manifest 为准，不能仅看 Dataset 默认参数。不得修正冻结基线。

## 6. 关键点物理语义：配置层已知，人工定义仍未闭环

目前能确认的是“程序中的编号/边组约定”，不是已被人工标注规范或 CAD 图纸证实的物理角点语义。

配置定义：
- 每个四点 panel 的 A 边组：(kp1-kp2)、(kp3-kp4)；
- B 边组：(kp2-kp3)、(kp4-kp1)；
- Aura 长边组 B；
- TG 长边组 A；
- TG 两个 panel 的编号方向相同。

但尚未在归档中发现能明确回答以下问题的权威材料：
- kp1 在目标图像上对应哪个具体物理角；
- kp1→kp2 的顺/逆时针方向及图像上下/左右定义；
- TG panel 0/1 对应目标哪一块实体面板；
- 7m×3m 是否是每块 panel 的实体尺寸，是否与当前标注四点严格对应；
- Aura 14.96m 对应哪一条标注边/哪两个点；
- 遮挡、不可见、弱散射、缺点的人工标注规则。

不能用 TG1 optical-style renderer 的 top-left/top-right/bottom-right/bottom-left 语义替代真实 Aura/TG 的 ISAR 标注定义。

## 7. TG 四点异常图像

归档只包含：
`08_VALIDATION_ANOMALY_IMAGES/tg/<单张 BMP>`

`ANOMALY_RECORD.json` 和 MISSING_ITEMS 说明 TG 四点异常被定位，但与之具有相同 `pose_raw/time_raw` 且 GSD=0.05 的 Aura 对照图未找到。当前只有 TG 图像，不能据此判定是标签错误、可见性规则还是数据配对错误。异常必须标为 unresolved，不得自行修正/删除。

## 8. ISAR 图像生成链

`OFFICIAL_ISAR_CHAIN_STATUS.md` 明确写明没有候选源被提升为 official。800 个命中候选均需人工审查；所有关键词命中只属于候选或第三方参考。

目前归档包含：
- 项目内 ISAR 成像/雷达特征相关材料；
- TG1 optical-style renderer 源码和说明；
- MetaPoint 相关项目清单/候选材料；
- AD-RISAR 第三方复现源码/说明。

这些材料不能证明真实 Aura/TG 图像是由何种回波仿真、距离压缩、方位压缩、聚焦、重采样或采样间隔调整生成。正式链仍未闭环。特别是 TG1 renderer 是候选生成器，不是正式 ISAR 生成链。

## 9. 归档缺口清单

1. 11.3 指定路径下 canonical Train/Val CSV 与 split manifest 缺失。
2. `11.8/benchmark_extension_final/next_stage_20261126` 缺失；该目录未收集。
3. TG 异常的同组 Aura 对照图缺失。
4. 正式 Aura/TG ISAR 生成链、雷达参数、回波与处理链未找到。
5. 人工关键点语义规范/CAD 角点映射未找到明确权威来源。
6. split_report 含 Test/0.15 聚合统计，严格隔离政策需明确是否连聚合元数据也排除。

## 10. 后续工作顺序（离线，不需要 Codex）

1. 先把本归档与之前上传的 P0 source evidence ZIP / audit ZIP 做文件级对照；复用已有 Train/Val CSV，不碰 Test/0.15。
2. 对 11.8 Train/Val CSV 的哈希、行数、关键列与 group_key 做独立复核，并与 11.3 split_report 只比较允许的 Train/Val 汇总。
3. 逐行审查 11.8 `SOURCE_PROVENANCE.md`、dataset.py、benchmark train/config，画出真实数据到 heatmap 的坐标变换链。
4. 从旧版 prepare_data/label parser 找到原始标签导出和坐标生成逻辑；只审源码，不读完整 raw TXT。
5. 对配置中的 kp 编号语义做证据分级，缺乏人工图纸/规范的项保持 unresolved。
6. 用现有 TG Validation 图像和 anomaly metadata 做图像观察；由于缺 Aura 对照图，不能完成配对裁决。
7. 先完成数学推导与文献检索，再决定是否需要任何新工程任务。

## 11. 研究判断

归档已足够支持后续离线审查的主要源码、冻结权重和历史诊断；但不等于 P0 已完全关闭。最重要的科学风险仍是：**坐标契约和数据生成链尚未形成一条从原始标注到最终模型输入/输出的、每一步都有权威证据的闭环。**

当前不训练、不修改 Track 1、不访问 Test/0.15，不把 CSGE-Net 视为已确定架构。