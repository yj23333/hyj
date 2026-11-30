# 下一次唯一取证任务（合并去重版，直接交给 Codex / 导师）
2026-11-27 | 仅只读取证；不是训练或实现任务。优先 A→B→C，能取多少如实标记，不必等全部齐才返回。

## A. Codex / 服务器（工作目录 `/home/lcwt/SSD1/hyj/z/`）
1. **P0-1/2：**精确 `9.1/prepare_data.py`、`9.1/run_prepare.sh` 静态源码和字节 SHA256，版本证据。仅从审查过的源码/说明获取 schema：坐标原点、像素/归一化单位、x/y 轴、无效点、resize 与跨尺度标签生成。`9.1/prepared/metadata.csv` 和 `10.12/prepared/metadata.csv` 仅在已批准的服务器端纯文件身份核验范围内返回 SHA256，不读/导出数据行；若违反隔离则 MUST SKIP。后者历史预期 `4a67bf1723adb807f4b67786effce0ff5ec00c335f9fc131283ef9836bae058c`。11.3 Train/Val 发布原件若在，提供路径、已许可 hash 与 `data/group_prepared` / `inputs/group_disjoint_prepared` 文档路径差异证据。不必再传现有 11.8 Train/Val 文件。
2. **P0-5：**正式生成器 exact static source、版本/哈希、数据生产关联的无样本证明、参数 schema 和导出合同：载频/波长、带宽、PRF、有效脉冲、FFT 长度、角速度/孔径角、窗口、运动补偿、轴、pixel spacing vs resolution、裁剪/resize/插值/抗混叠/灰度量化，GSD 标签计算与单位。不运行生成器，不把候选 renderer 代替实际链。
3. **历史比较方法：**最终六模型 registry/dispatch、正式 run 的 seed 级实际入口路径、静态源文件 hash 与有效配置、历史训练时源身份凭据（若有），重点 LISE FIX2、LEVIRDet-GSD scratch adaptation，以及 Regression Tree CNN、PatchMSDNet 适配说明。只给缺项：已找到冻结 PART2 的 `11.9/benchmark/{models,data,objectives,registry,train,runner,provenance}.py` 和 `configs/benchmark.json`，无需重传完全相同的文件。该 registry 只有含 constant 的5臂，不能把它当最终六模型运行入口。给出实际采用的扩展 registry 与差异源。参数量、checkpoint 身份、训练/Validation CSV hash 优先摘录现有非样本级文档；若没有训练时 source hash 需明确标为当前快照，而不是假装历史身份已确认。禁止重跑训练/推理/正式评估。

验收包：`BOUNDARY.md`, `missing_items.md`, `SHA256SUMS.txt`, `source_files/`（仅已人工审查静态文件）, `schema_from_source.md`, `metadata_identity.txt`, `generator_provenance.md`, `baseline_run_identity.md`（非样本级）。请按显式文件白名单打包，严禁全工程打包。找不到= MISSING；找到了但版本关联不足= UNVERIFIED。遇疑问停止导出该项。保留历史报告，不修改工程。

## B. 导师 / 人工标注者
请确认：Aura kp1–4、TG kp1–8 分别标什么物理角点？两 panel/长边顺序、不可见规则？名义 Aura 14.96m、TG 7×3m 是否对应所标注角点？Aura 宽度、metric 3D 坐标和投影长度/姿态来源若无即未知。仅 SOP 或空白示意图。另请确认图像横/纵轴、实际 GSD 定义、512 中心坐标和像素中心、/224 与 /256 的实义、是否通过不同物理成像条件或重新采样得到数据。若存在独立 range pixel spacing 或校准参考，给无样本说明及误差。

## C. 合法获取关键全文（用户有权限时）
- PatchMSDNet DOI 10.1080/01431161.2026.2740241，全文/接受稿；公开 Gitee 代码已见，不需重复找。仍需正式版本和许可确认。
- Akei et al. (1993), Radar Image Cross-Range Scaling Method--By Analysis of Picture Segments--, IEICE E76-B(10):1258–1262。已找到官方目录购买入口，暂无全文。优先学校图书馆或馆际互借。
- 其他仍缺全文见上一轮文献矩阵。不要绕过访问控制。

硬边界：Track1 冻结；只允许 Train/Validation 的授权取证；任何 Test/0.15 样本、完整 raw TXT、隔离 manual_audit_manifest.csv 均不读取/复制/解析/统计/使用；不得导出逐样本 ID、图像、预测、完整 metadata、正式评估结果、含隔离记录的日志或配置。不得用现存运行脚本做“dry run”测试。2026-11-26 历史隔离事故继续披露。

下一次：仅验收真实回传材料并更新相应 gates。若关键物理信息永久缺失，须由用户/导师另行明确批准缩减研究主张（经验性标签预测而非物理反演），不能自行跳过 P0 或 Phase4/5 Gate。无需为推进而继续制造重复合成任务。