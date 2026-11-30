# ISAR-GSD 近期工作事实明细

**统计区间：** 2026-11-11 至 2026-11-27  
**文档性质：** 工作事实与结果明细，不是周报压缩稿  
**整理日期：** 2026-11-27

## 1. 文档范围与证据来源

本文汇总以下四个会话中与 ISAR-GSD 有关的工作：

1. `新竹县1`
2. `新主线2`
3. `zongshu项目新主线`（即本次所称“zongshu项目主线”）
4. 当前会话 `读取新主线2的所有内容，并帮我完成需求文件的寻找工作`

聊天内容只用于恢复工作过程；结果状态同时以本地实验注册表、运行清单、日志、逐样本预测、SHA256 清单、冻结包和项目交接文件核验。本文采用以下状态口径：

- **VERIFIED**：已有可复核文件或实际检查输出支持。
- **COMPLETED**：指定执行过程已完成，但仍可能需要进一步科学解释。
- **BLOCKED**：缺少明确依赖、身份门禁或执行条件，不能继续作正式结论。
- **FAILED**：有真实失败日志或失败产物。
- **PENDING_CONFIRMATION**：现有证据不足以确认。
- **SUPERSEDED**：旧结论或旧产物已被后续核验结果替代。

11 月 11 日至 12 日在这四个会话中没有找到足够明确、可由运行证据确认的新增执行事项。因此本文不为这两天虚构工作量；可核验的连续工作从 11 月 13 日开始。

## 2. 阶段性工作总览

本阶段的工作不是单一训练任务，而是沿着以下几条路线逐步推进：

1. 对已有基线的身份、协议、数据和结果做可信度审计。
2. 补齐 LISE 和 LEVIRDet-GSD 两条基线，并处理数值稳定性、预训练来源和公平比较问题。
3. 完成六种正式方法的三随机种子实验、统计汇总和失败恢复。
4. 审计 9.16/V3 canonical 模型的实际计算路径，完成消融和 source-GSD LOSO。
5. 形成 P0–P4 的统计、效率、公平性和论文材料。
6. 对跨 GSD 图像的尺度关系开展 H1 证据实验，得到有限支持而非强结论。
7. 为 D1、D2-C、P0 源头审计和离线长期研究收集、校验、冻结服务器资料。
8. 建立长期研究工作区索引、项目隔离、实验注册表、文件索引和交接制度。
9. 继续追查 V3 数据生成链、坐标契约、标签语义和正式 ISAR 仿真源；确认若干关键源头材料仍然缺失。

到 11 月 27 日，P0–P4 实验与轻量证据包已经冻结；H1 的结论为 `LIMITED_SUPPORT`；D1 仅完成输入准备；D2-C 文件收集完成但正式执行受 runs-root 身份约束阻塞；P0 源头证据已收集，但正式仿真程序和完整物理语义尚未闭环。

## 3. 按日期展开的工作明细

### 3.1 11 月 11 日—12 日：证据空档

**做了什么**

四个目标会话中没有发现能够通过文件、日志或注册表确认的新增执行记录。

**结果怎么样**

这两天只作为本次统计区间的起点保留，不计入已完成科研任务。

**当前状态**

`PENDING_CONFIRMATION`。如果后续找到独立日志、提交记录或服务器时间戳，可以再补充。

### 3.2 11 月 13 日：Gate A 基线可信度审计

**做了什么**

- 对 V3 canonical 的四个 checkpoint、四种已有方法、Seen/Unseen 样本对齐和结果口径进行检查。
- 核查 Original 9.16、PatchMSDNet、Regression Tree 等方法是否属于原作者实现、忠实复现或适配实现。
- 检查 LISE、NNA25/Zabolotskiy、SatDINO 等候选方法的来源和可执行条件。
- 明确本地审计不能替代服务器 canonical split 的 group-overlap 与哈希核验。

**结果怎么样**

- V3 的 4 个 checkpoint SHA256 与 manifest 一致。
- 四种方法的 Seen 420 张、Unseen 144 张样本能够对齐。
- 修正了 Original 9.16 的一个指标口径错误：Unseen 最近档准确率应为 `114/144 = 79.167%`，不是此前写过的 `81.17%`。
- Regression Tree 被确认是“受 Binomial Tree 启发的适配实现”，不能表述成论文原始算法的忠实复现。
- PatchMSDNet 被确认是 clean-room adaptation，不是作者源码。
- LISE 找到了可追溯的正式来源和单位换算：`GSD(m/px) = 0.01 / (px/cm)`。
- NNA25/Zabolotskiy 和 SatDINO 因实现、来源或协议条件不足继续保持阻塞。

**当前状态**

本地 Gate A 审计完成，但由于当时缺 canonical split CSV，整体门禁为 `BLOCKED`；没有训练。

### 3.3 11 月 14 日：LISE 独立实现与首版验证

**做了什么**

- 按论文路线独立实现 LISE 基线。
- 实现 MobileNetV2、五块图像裁剪、MAPE 损失、SGD 衰减、单位转换、Train/Val/frozen evaluation 链路。
- 增加单元测试、dry run、编译检查和打包验证。

**结果怎么样**

- 57 项测试通过。
- dry run、编译与 ZIP 完整性检查通过。
- 形成 `LISE2021_BENCHMARK_EXTENSION_V1_20261114.zip`。
- 包 SHA256：`070F…E856`。

**当前状态**

代码实现和本地验证为 `VERIFIED`；服务器 split 审计和正式训练在该日仍为 `BLOCKED`。

### 3.4 11 月 16 日：LISE 数值故障定位与 FIX2

**做了什么**

- 对 LISE FIX1 的训练失败进行数值级定位。
- 检查损失、目标值范围、梯度放大和单位换算之间的关系。
- 设计 FIX2，使内部学习目标从 `px/cm` 改为等价的 `px/m = 1/GSD`，最终输出仍转换成 `m/px`。
- 增加 16-step 数值稳定性门禁和逐 epoch 日志。
- 整理比较实验交接包。

**结果怎么样**

- FIX1 在 `global_step=10` 即出现数值发散，确认不是“训练时间太长”造成。
- 根因是原始 ISAR 标签只有 `0.04–0.20 px/cm`，MAPE 梯度含 `1/target`，产生约百倍放大。
- FIX2 保留网络、MAPE、学习率、增强和数据划分，只改变数值等价的内部目标尺度。
- LISE FIX2 测试 64 项通过；V3 相关测试 26 项通过。
- 形成 `ISAR_GSD_COMPARISON_HANDOFF_20261116.zip`，SHA256 `5fae…2c04`。
- 形成 LISE FIX2 包，SHA256 `766827…72ef`。

**当前状态**

- FIX1：`FAILED`，保留真实失败原因与日志。
- FIX2：实现与数值门禁 `VERIFIED`，随后进入正式训练。

### 3.5 11 月 17 日—18 日：LISE、LEVIRDet 与 seed42 正式对比

**做了什么**

- 完成 LISE FIX2 和 LEVIRDet-GSD scratch 的 seed42 正式训练与评估。
- 与 Original 9.16、PatchMSDNet、ResNet18、Regression Tree 的 seed42 冻结结果进行同协议比较。
- 尝试 LEVIRDet 官方预训练路线，并审计权重来源、结构兼容和归一化协议。

**结果怎么样**

| 方法 | Seen MAE | Unseen MAE | Unseen RMSE | Unseen 最近档准确率 |
|---|---:|---:|---:|---:|
| Original 9.16 | 0.009920 | 0.017692 | 0.023492 | 79.17% |
| PatchMSDNet adapted | 0.019145 | 0.017409 | 0.023701 | 75.69% |
| LISE FIX2 | 0.007342 | 0.027043 | — | 54.17% |
| LEVIRDet-GSD scratch | 0.009246 | 0.026964 | — | 63.19% |
| ResNet18 | — | 0.069857 | — | 0% |
| Regression Tree adapted | — | 0.055970 | — | 0% |

主要发现：

- Original 9.16 和 PatchMSDNet 在 Unseen 0.15 m/px 上明显优于其他已完成基线。
- LISE FIX2 与 LEVIRDet scratch 的 Seen 拟合不差，但外推到 Unseen 时误差显著增大。
- ResNet18 与 Regression Tree 对未见 GSD 的外推能力很弱。
- 官方预训练 LEVIRDet 尝试曾得到 Seen MAE 0.001045、Seen 准确率 99.52%、Unseen MAE 0.049468、Unseen 准确率 0% 的指示性结果；后续审计发现 checkpoint 来源、结构和归一化兼容门禁没有满足，因此该结果被排除出正式基线。

**当前状态**

- LISE FIX2 seed42：`COMPLETED`。
- LEVIRDet scratch seed42：`COMPLETED`。
- LEVIRDet official-pretrained：`BLOCKED`，早期结果不得作为正式论文结果。

### 3.6 11 月 19 日：P0–P4 正式任务线建立

**做了什么**

- 将后续工作组织为 P0–P4：身份与数据门禁、多随机种子、结构消融与 LOSO、统计泛化、公平性与论文材料。
- 建立持续进度记录和自动巡检，最初按小时、后调整为每 30 分钟检查。
- 明确训练安全约束：不覆盖 seed42、不使用 0.15 调参、不终止其他用户 GPU 任务。

**结果怎么样**

- 从临时命令执行转为有注册表、有失败保留、有恢复规则的正式流水线。
- 为后续 seed43/44 的 12 个新增运行和 P2–P4 证据形成统一目录与状态口径。

**当前状态**

计划和执行框架 `VERIFIED`；它是后续多种子与审计工作的基础，不单独构成模型结果。

### 3.7 11 月 20 日—23 日：三随机种子、多 GPU 安全恢复与 P1–P4 完成

#### 3.7.1 六方法三随机种子

**做了什么**

对以下六种方法完成 seed42、43、44 的正式登记和评估：

- ResNet18
- Regression Tree adapted
- PatchMSDNet adapted
- Original 9.16
- LISE FIX2
- LEVIRDet-GSD scratch

其中 seed43/44 共新增 12 个运行；加上 seed42，共形成 18 个正式模型运行。

**结果怎么样**

- 12/12 个 seed43/44 运行最终完成。
- P1 三种子聚合完成。
- Original 9.16 的 Unseen MAE：`0.017688 ± 0.001019`。
- PatchMSDNet 的 Unseen MAE：`0.018230 ± 0.000756`。
- 配对 bootstrap 未显示两者差异显著，因此正式表述为“性能接近”，不能声称 Original 或 PatchMSDNet 绝对获胜。

**当前状态**

P1：`COMPLETED / VERIFIED`。

#### 3.7.2 GPU 映射、队列校验与失败恢复

**做了什么**

- 处理 Regression Tree seed44 的物理 GPU 映射异常。
- 处理 LISE seed43 训练完成后被旧 manifest 校验器误拒的问题。
- 处理 LISE seed44 因其他进程进入 GPU 而被旧保守规则停止的问题。
- 将共享 GPU 规则改为：开跑前确认 UUID 和至少 12 GiB 空闲显存；训练启动后不因后来出现其他进程而自动终止。
- 检查本地电脑是否可承担正式训练。

**结果怎么样**

- Regression Tree seed44 的异常尝试被保留，只停止了己方 PID，没有触碰其他用户进程，也没有把失败尝试计入评估。
- LISE seed43 已完成 250/250 epoch 和冻结。旧校验器误以为 seed 必须位于 manifest 顶层，导致在 Test 解锁前停住；修正校验器后直接从冻结 checkpoint 恢复评估，没有重训。
- LISE seed44 attempt1 在 epoch 129 被旧安全规则停止，真实失败尝试归档；由于当时没有精确 optimizer resume，只能从 epoch 1 重启。
- 后续共享模式完成训练，全程没有终止其他用户任务。
- 本地 RTX 2060 仅 6 GB，且当前 PyTorch 为 CPU-only，适合调试和轻量模型，不适合正式完整配置。

**当前状态**

- 已恢复并最终完成的正式运行：`COMPLETED`。
- 被停止或映射异常的 attempt：`FAILED`，保留但不进入正式汇总。
- GPU 安全规则修订：`VERIFIED`。

#### 3.7.3 P2 canonical 路径审计与消融

**做了什么**

- 审计 9.16/V3 canonical 模型最终 `geo_only` 计算路径是否真正使用 GT 关键点。
- 对 GT 输入做扰动不变性测试。
- 统计训练路径中实际获得梯度的参数。
- 通过独立 adapter 构造六个消融臂，不修改 11.9 canonical 源码。
- 先做每臂 20-step、仅 Train 的 smoke test，再开展 source-GSD LOSO。

**结果怎么样**

- 最终预测使用网络内部预测关键点；GT tensor 虽通过接口传入，但不参与最终输出。
- GT 扰动前后输出差为 0，验证了上述结论。
- canonical 训练路径中活跃参数为 `15,557,278 / 16,232,377`。
- full-mask adapter 与 canonical parity 精确为 0 差异。
- 六个消融臂均通过 20-step Train-only smoke test，未访问 Val/Test。

**当前状态**

结构审计与消融实现：`VERIFIED`。

#### 3.7.4 Source-GSD LOSO

**做了什么**

- 在 0.05、0.10、0.20、0.25 四个 source GSD 上逐一留一。
- 对六个消融臂执行 4×6，共 24 个 LOSO 运行。
- 区分 0.10/0.20 的插值型留一与 0.05/0.25 的边界型留一。

**结果怎么样**

- 24/24 个 LOSO 运行完成。
- 纯 image-only 在 hold-0.10 上明显更差。
- 其他模块的贡献随 fold 改变，不具备全折一致性。
- 去掉 satellite/pose 条件在部分边界 fold 上反而改善，但不能据此推断正式 0.15 m/px，也不能改写 canonical 结论。
- 历史 geometry 审计中 P7 为 FAIL；确定性解析反演为 NO-GO，没有证据证明它能改善正式 0.15。

**当前状态**

LOSO 执行：`COMPLETED`；跨 fold 的模块因果结论仅为有限、条件性证据。

#### 3.7.5 P3 泛化统计与 P4 论文材料

**做了什么**

- 对六方法做 seed gap、Aura/TG 分层、source-bin 偏差和误差 CDF 分析。
- 统一效率计时和公平性审计口径。
- 生成中英文论文段落、表格、8 张图及图注。
- 再次审查 QMRNet、SpatialSR、NNA25、SatDINO 的纳入条件。

**结果怎么样**

- P3 泛化分析与 P4 材料完成。
- QMRNet、SpatialSR、NNA25、SatDINO 因来源、实现或协议门禁未满足，继续保持 `BLOCKED`，没有用不等价结果填表。
- 最终形成 `ISAR_GSD_P0_P4_FINAL_LIGHTWEIGHT_V2_20261124.zip`：667 个文件，38 项测试通过，服务器同步核验通过，SHA256 `24b5…20b21`。

**当前状态**

P0–P4 轻量冻结包：`VERIFIED`。

### 3.8 11 月 24 日：历史资料归档与长期上下文治理

**做了什么**

- 搜集历史源码、计划、结果和会话中的文件引用。
- 对 P2/P6/P7、UPGC、Geometry V2、P11 等历史路线做存在性检索。
- 建立总工作区索引、项目级状态、决策、实验注册表、文件索引和 handoff。
- 明确 ISAR_GSD、ISAR_OPEN_WORLD、D4RT_REFERENCE 三个项目隔离，以及 11.9 canonical 与 11.8 扩展线的边界。

**结果怎么样**

- 形成历史源码包 `ISAR_GSD_HISTORICAL_SOURCE_20261124.zip`，约 2.88 MiB，612 个成员、610 行 manifest。
- 找到 P2/P6/P7、UPGC、Geometry V2 相关源码；未找到 P11。
- 形成会话计划—结果归档 `ISAR_GSD_CONVERSATION_PLAN_RESULT_ARCHIVE_20261124.zip`，SHA256 `a18ca954bb08771384db0874a7d99548d20ffc5b32b0e72e29657e5303c9f2bf`。
- 该包覆盖 188 个会话 turn、19 页内容、9 组计划—结果映射、4 个嵌入 ZIP，并扫描 1761 个文本文件。
- 建立 `RESEARCH_WORKSPACE_INDEX.md`、根级 `AGENTS.md` 和 `research_context/` 体系。
- 初始登记 24 条版本路由、28 个实验族；12 项测试通过，59 项路径/证据检查无错误、无警告。

**当前状态**

历史资料与工作区治理：`VERIFIED`。P11：`MISSING / BLOCKED`。

### 3.9 11 月 25 日：H1 跨 GSD 尺度关系审计

#### 3.9.1 数据与边界核验

**做了什么**

- 核验 V3 Train/Val CSV 哈希、样本量、group 数量和图像格式。
- 构造同状态跨 GSD 的无序图像对。
- 明确只使用 Train/Val，不访问 Test/0.15，不加载 checkpoint，不训练。

**结果怎么样**

- Train SHA256：`6c207235…efa4`；Val SHA256：`d47b4284…64f`，与 V3 manifests 一致。
- Train：1419 张、470 组；Val：335 张、109 组；合计 1754 张 BMP。
- 构造 2000 个无序跨 GSD 对：Train 1613，Val 387。
- 图像均为 512×512、RGB、uint8、8-bit BMP。
- 仍未解决两个坐标契约问题：中心究竟是 `(256,256)` 还是 `(255.5,255.5)`；原始 512 到模型 224 的坐标映射规则未找到源头定义。

**当前状态**

数据身份与访问边界：`VERIFIED`；坐标契约：`PENDING_CONFIRMATION`。

#### 3.9.2 H1 主实验与统计

**做了什么**

- 使用 RGB 联合梯度幅值 NCC 比较三种尺度假设：M1 正确比例缩放、M0 不缩放、M2 反向缩放。
- 对 Train 和 Val 分别统计，并做 bootstrap 置信区间。
- 执行 F0 门禁和 F1–F5 分层、复现与通道稳定性审计。

**结果怎么样**

| 数据 | M1 正确缩放 | M0 不缩放 | M2 反向缩放 |
|---|---:|---:|---:|
| Train NCC | 0.6610 | 0.4043 | 0.2485 |
| Val NCC | 0.6638 | 0.3996 | 0.2492 |

- Train：M1−M0 = 0.3076，95% CI `[0.2976, 0.3176]`；M1−M2 = 0.4531，CI `[0.4450, 0.4611]`。
- Val：M1−M0 = 0.3013，CI `[0.2827, 0.3195]`；M1−M2 = 0.4404，CI `[0.4252, 0.4544]`。
- F0 共 15/15 门禁通过，8/8 测试通过。
- F1 得到 992 个 matched blocks、18 个 strata；DID10、DID12 的置信区间均为正。
- 1,984 个正向复现的最大绝对差仅 `2.70e-13`。
- F1–F3 为正向且稳定；F4 共 108 个通道分层 bootstrap 行，其中 80 行有有限值且 CI 为正，28 行因退化梯度无法定义。

**结果解释**

数据支持“在当前图像对、当前梯度特征和当前缩放实验下，正确比例缩放比不缩放或反向缩放更一致”。但由于通道退化、坐标契约未闭环、成像源程序缺失，不能上升为普遍物理定律或完整纵向 GSD 标定结论。

**当前状态**

H1 最终结论：`STOPPED_FOR_HUMAN_REVIEW / LIMITED_SUPPORT`，不是 `ROBUST_SUPPORT`。

#### 3.9.3 H1 证据修复

**做了什么**

- 统一内部状态字段。
- 将旧 F5 v1 标记为 `SUPERSEDED`，以 F5 v2 为当前版本。
- 补齐四项精确依赖和证据链。

**结果怎么样**

形成 H1 v3 证据包，SHA256：`346d8c6abc37ded35d6dcc1d5f773ba4f55e69f1a318f2d4fb814e4b0c9e648d`。

**当前状态**

证据包：`VERIFIED`；科学结论仍为 `LIMITED_SUPPORT`。

### 3.10 11 月 26 日：D1、D2-C、P0 与长期离线归档

#### 3.10.1 D1 输入准备

**做了什么**

- 整理 D1 所需 V3 元数据、任务书、1754 张图像 manifest、2000 对关系表和 F4 代码/配置/结果。
- 单独打包 1754 张原始 BMP 与 SHA256SUMS。

**结果怎么样**

- `D1_INPUTS_METADATA_20261126.zip`，SHA256 `8326…`。
- `D1_RAW_IMAGES_SHA256_ONLY_20261126.zip` 恰含 1754 张 BMP 和 UTF-8 无 BOM 的 SHA256SUMS。
- 1754/1754 图像哈希验证通过。
- 原图包 SHA256：`93c9df02450bac2594474a12d644b651fd0c69897d4e470337726408d64b840a`。

**当前状态**

D1 输入：`VERIFIED`；D1 分析本身：`NOT_RUN`。

#### 3.10.2 D2-C 文件收集

**做了什么**

- 收集 seed42/43/44 的正式 checkpoint、config、run manifest 和 validation predictions。
- 收集 P1 注册表、335 张 Validation BMP、正式 val.csv、环境信息和六个源码 SHA256。
- 严格核对运行身份，不为满足预期目录而改名或伪造路径。

**结果怎么样**

- 形成 `ISAR_GSD_D2C_INPUT_20261126.zip`。
- SHA256：`12b00dc04b8eba8c66e355b139052dc5e54ccfcf02227e11ac8dae21da656fe3`。
- 365 个 ZIP 成员，其中 364 个受 manifest 管理。
- 8/8 收集项齐全；Validation 为 335 张、109 组。
- seed42 位于 11.9 canonical；seed43/44 的正式 COMPLETE 运行位于 11.8 next-stage 的 `runs_multiseed`。

**当前状态**

- 文件收集：`VERIFIED`。
- D2-C 正式执行：`BLOCKED_RUNS_ROOT_MISMATCH`。没有通过复制、改 config 或伪造目录来绕过身份门禁，也没有推理或训练。

#### 3.10.3 P0 源头证据只读收集

**做了什么**

- 从服务器只读定位 Aura/TG 原始标签、V3 train/val、数据准备候选源码、坐标与关键点语义候选、正式 ISAR 仿真程序候选。
- 检查 Train/Val group_key 互斥和 source GSD 范围。
- 对导出的每个文件记录路径、行号和 SHA256。

**结果怎么样**

- 形成 `ISAR_GSD_P0_SOURCE_EVIDENCE_EXPORT_20261126_184600.zip`。
- SHA256：`5635f3d0411aca76bfad8d0d5e5efd473a3e33aa76ccf5a2ec2c6791841d4771`。
- 收集 Aura/TG 原始标签、V3 train/val 和 250 个源码候选。
- Train/Val 分别为 470/109 个 group，交集为 0；只含 source GSD。
- 262 个受管文件全部通过哈希检查。

**当前状态**

证据收集：`VERIFIED`；P0 科学结论：尚未关闭。

#### 3.10.4 长期研究资料冻结

**做了什么**

- 为断开服务器后的独立研究收集 11.3 数据链、11.8/11.9/9.16 源码、V3/P6/P7 九个 checkpoint、关键点与坐标资料、仿真程序候选及历史研究线。
- 对 Windows 路径长度进行重新打包。
- 将超出 GPT 单文件 512 MB 限制的大包按内容拆成两份，而不是对一个 ZIP 做不可独立打开的二进制分卷。

**结果怎么样**

- Windows 兼容主包：`ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS.zip`。
- SHA256：`8ebd06c0ca93e97a505d23b2ad467690422d40678fadca9ca1068d6cd8103d0d`。
- 共 2041 个文件，2040 个 manifest 条目，V3/P6/P7 的 9/9 checkpoint 齐全。
- Windows Explorer 可识别，最大路径长度降到 240；原包有 49 条路径超过 260。
- 明确记录两个缺失项：11.3 文档所称 upstream prepared 目录在服务器不存在；TG 四点异常没有找到同状态的 Aura Validation 精确配对图，没有用近似样本替代。
- 拆分 Part 1：361,694,849 bytes，含 V3+P6 共 6 个 checkpoint，20/20 清单通过，SHA256 `d59b612a2e38c2fadb14fa2b8648dc743695d02796b95d2c76e84cf4490e0202`。
- 拆分 Part 2：197,273,256 bytes，含 P7 3 个 checkpoint及其余资料，2036/2036 清单通过，SHA256 `28125f65bc1a0eeead5a1d2d2747621e7827edaa0d28205634213dcca2797553`。

**当前状态**

九权重和长期资料冻结：`VERIFIED`；明确缺失项继续保持 `MISSING`，没有以相似文件代替。

### 3.11 11 月 27 日：NEXT_ACTION 源头闭环核验与证据包

**做了什么**

- 读取 `NEXT_ACTION(1).md`，按其中的证据需求继续做服务器只读检查。
- 追查 9.1、10.12、11.3 的数据准备脚本和 metadata 身份。
- 确认最终六方法多种子注册表的真实位置。
- 搜索正式雷达/ISAR 图像生成程序和 TG optical renderer。
- 建立不含大图、权重、预测与日志的轻量源头证据包。

**结果怎么样**

- 9.1 `prepare_data.py` SHA256：`96b3b0fd…523b2`；`run_prepare` SHA256：`5dd75…a355`。
- 9.1 metadata SHA256：`bd6f…54a67`；10.12 metadata SHA256：`4a67…058c`，符合预期的版本关系。
- 11.3 实际 `data/group_prepared/train.csv`、`val.csv` 哈希与 canonical 一致。
- 11.8 文档引用的 `inputs/group_disjoint_prepared` 在当前服务器不存在。
- 9.1 源码显示坐标块按先 x 后 y 解析，配置写有 center-origin、y-down；但单位、x 方向、像素中心和 512→224 resize 规则仍无正式定义。
- 历史 9.1 splitter 不是 group-disjoint，不能冒充 V3 canonical 的最终分组脚本。
- 最终六方法实际注册表位于 11.8 的 `multiseed_registry.json`，不是 11.9 的五臂注册表；其中有 12 个 seed43/44 COMPLETE 记录和 seed42 身份信息。
- 没有找到正式雷达/ISAR generator；搜索命中主要来自 collector 或 archive 文本。
- TG optical renderer 仍为 `UNVERIFIED`，没有用候选程序替代正式源。
- 形成 `NEXT_ACTION_EVIDENCE_20261127.zip`：46,224 bytes、29 个 ZIP entry、26 个 manifest 成员、哈希失败 0。
- 包内无 BMP、checkpoint、metadata、prediction 和日志。
- SHA256：`b5a0c8d95c9badc4d69d80538a483995723b39b219498d2f1836182e70640bd4`。
- 包含 20 个静态源码/文档以及 BOUNDARY、schema、metadata identity、generator provenance、baseline identity 和 missing-items 说明。

**当前状态**

- 数据链与注册表身份核验：`VERIFIED`。
- 正式 generator、完整物理语义、TG renderer：`MISSING / UNVERIFIED`。
- P0 仍不能宣告科学闭环。

## 4. 按研究路线归纳的主要成果

### 4.1 基线可信度和结果口径

**完成事项**

- 校正 Original 9.16 的 Unseen 最近档准确率。
- 将“原作者实现”“忠实复现”“clean-room adaptation”“受启发适配”分开标注。
- 排除未通过来源与协议门禁的 official-pretrained LEVIRDet、QMRNet、SpatialSR、NNA25、SatDINO。

**结果**

正式比较范围被收敛为六种可解释、可追溯的方法。结果表中不再混入身份不清或协议不等价的模型。

### 4.2 模型训练与多种子结果

**完成事项**

- 修复 LISE 原始目标尺度引发的 MAPE 数值发散。
- 完成六方法三种子，共 18 个正式运行。
- 建立失败 attempt 与正式 COMPLETE run 的隔离。

**结果**

Original 9.16 与 PatchMSDNet 在三种子 Unseen MAE 上接近，bootstrap 不支持显著胜负；其他方法显示较明显的未见 GSD 外推弱点。

### 4.3 Canonical 模型结构与可解释性

**完成事项**

- 证明最终输出依赖预测关键点而非 GT 关键点。
- 完成梯度活跃参数统计。
- 完成六消融臂 parity、smoke test 和 24 个 source-GSD LOSO。

**结果**

部分条件模块在不同 GSD fold 上贡献不稳定；image-only 在 hold-0.10 明显退化。当前证据不支持把单个 fold 的改善外推为正式 0.15 的改善。

### 4.4 H1 图像尺度证据

**完成事项**

- 基于 1754 张 Train/Val 原图和 2000 个跨 GSD 图像对检验比例缩放假设。
- 完成 F0–F5 门禁、分层与复现检查。

**结果**

正确比例缩放在 Train/Val 上均明显优于不缩放和反向缩放，但由于坐标契约、生成器和退化通道问题，结论严格限制为 `LIMITED_SUPPORT`。

### 4.5 数据、源码和权重长期保存

**完成事项**

- 冻结 D1、D2-C、P0 和长期离线研究资料。
- 保存 V3/P6/P7 九个 checkpoint。
- 为 GPT 上传限制和 Windows 路径限制分别做结构化重打包。

**结果**

服务器断开后仍可在本地进行大部分源码审计、模型结构研究和权重分析；但正式 ISAR generator、完整坐标/物理语义等源头缺口仍会限制最终科学结论。

### 4.6 工作区与会话治理

**完成事项**

- 建立总索引、项目隔离、状态标准、注册表、文件索引和 handoff。
- 对四个长会话中的计划、执行结果和附件进行映射归档。

**结果**

后续工作能够区分 11.9 canonical、11.8 扩展线、历史工程和证据副本，降低在不同协议之间误抄结果或覆盖文件的风险。

## 5. 失败、纠正和被否决的路线

| 事项 | 实际情况 | 处理结果 | 当前状态 |
|---|---|---|---|
| Original 9.16 准确率 | 曾写成 81.17% | 按逐样本结果修正为 114/144=79.167% | VERIFIED |
| LISE FIX1 | step 10 数值发散 | 定位 MAPE/小目标放大，改为等价 px/m 内部目标 | FAILED，FIX2 替代 |
| LEVIRDet official-pretrained | 有指示性运行结果 | 来源、结构、归一化门禁不满足，排除正式表 | BLOCKED |
| Regression Tree seed44 异常尝试 | GPU 物理映射异常 | 仅停止己方 PID，保留失败尝试，不计评估 | FAILED attempt |
| LISE seed43 | 训练完成后被 manifest 校验器误拒 | 修复 validator，从冻结权重继续，无重训 | COMPLETED |
| LISE seed44 attempt1 | epoch 129 被旧共享 GPU 规则停止 | 归档失败尝试，修订规则后重训 | FAILED attempt；正式 run COMPLETED |
| P7 解析几何反演 | 历史审计失败 | 不作为 0.15 改进证据 | FAIL / NO-GO |
| H1 F5 v1 | 状态与依赖表达不完整 | 标为 SUPERSEDED，发布 v2/v3 证据 | SUPERSEDED |
| D2-C 执行 | 三个正式 run 不在同一预期根目录 | 不伪造路径或 config | BLOCKED_RUNS_ROOT_MISMATCH |
| 11.3 upstream prepared | 文档引用目录不存在 | 记录真实目录与哈希，不造替代物 | MISSING |
| 正式 ISAR generator | 全项目搜索未找到 | 保存搜索证据和缺失说明 | MISSING |
| TG optical renderer | 无正式身份闭环 | 不以候选源码代替 | UNVERIFIED |
| TG 四点异常 Aura 配对图 | 无精确同状态 Validation 对应 | 不用近似样本替代 | MISSING |

## 6. 当前研究状态矩阵

| 工作项 | 当前状态 | 已有证据 | 仍缺什么 |
|---|---|---|---|
| Gate A 基线身份审计 | VERIFIED | checkpoint、manifest、逐样本对齐 | 个别被阻塞方法的正式来源 |
| 六方法三种子 P1 | VERIFIED | 18 个正式运行、聚合、bootstrap | 无必须项 |
| Canonical 路径审计 | VERIFIED | GT 扰动、梯度统计、parity | 更深层物理解释非当前门禁 |
| 六消融 source-GSD LOSO | COMPLETED | 24/24 runs | 不得外推为 0.15 正式结论 |
| P3/P4 统计与论文材料 | VERIFIED | 表格、图、审计、轻量包 | 后续人工论文定稿 |
| H1 尺度证据 | LIMITED_SUPPORT | 2000 对、F0–F5、v3 包 | 坐标契约、generator、退化通道解释 |
| D1 输入 | VERIFIED / NOT_RUN | 元数据包、1754 BMP 哈希包 | D1 正式分析尚未执行 |
| D2-C 输入 | VERIFIED | 3 个模型、335 Val、注册表、环境 | runs-root 身份门禁需正式解决 |
| P0 源头证据 | VERIFIED collection | 原标签、V3 CSV、250 候选源码 | 正式 generator 与物理语义闭环 |
| 九 checkpoint 长期冻结 | VERIFIED | V3/P6/P7 9/9，manifest | 无必须项 |
| P11 | MISSING | 搜索记录 | 源码与结果 |
| QMRNet/SpatialSR/NNA25/SatDINO | BLOCKED | 门禁审计 | 正式源码、权重或等价协议 |
| 正式雷达/ISAR generator | MISSING | 负向搜索证据 | 原始程序、参数和身份说明 |

## 7. 关键交付物索引

| 交付物 | 作用 | 核验状态 |
|---|---|---|
| `LISE2021_BENCHMARK_EXTENSION_V1_20261114.zip` | LISE 初版实现 | 测试/编译/打包通过 |
| `ISAR_GSD_COMPARISON_HANDOFF_20261116.zip` | 基线比较交接 | VERIFIED |
| `ISAR_GSD_P0_P4_FINAL_LIGHTWEIGHT_V2_20261124.zip` | P0–P4 冻结证据 | 667 files，38 tests |
| `ISAR_GSD_HISTORICAL_SOURCE_20261124.zip` | 历史源码归档 | 612 members |
| `ISAR_GSD_CONVERSATION_PLAN_RESULT_ARCHIVE_20261124.zip` | 会话计划—结果归档 | 188 turns，SHA 已核验 |
| H1 v3 evidence ZIP | H1 尺度证据 | LIMITED_SUPPORT，SHA 已核验 |
| `D1_INPUTS_METADATA_20261126.zip` | D1 元数据与关系输入 | VERIFIED |
| `D1_RAW_IMAGES_SHA256_ONLY_20261126.zip` | 1754 张 BMP | 1754/1754 hashes pass |
| `ISAR_GSD_D2C_INPUT_20261126.zip` | D2-C 三模型与 Validation 输入 | 收集 VERIFIED，执行 BLOCKED |
| `ISAR_GSD_P0_SOURCE_EVIDENCE_EXPORT_20261126_184600.zip` | P0 源头只读证据 | 262/262 hashes pass |
| `ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS.zip` | 长期离线科研资料 | 9/9 checkpoints |
| Archive Part 1 / Part 2 | 适配 GPT 512 MB 上传限制 | 两包均独立可开、清单通过 |
| `NEXT_ACTION_EVIDENCE_20261127.zip` | 数据链、注册表和 generator 溯源 | 26/26 manifest，0 hash failure |

## 8. 截至 11 月 27 日的核心结论

1. 六种可正式比较的方法已经完成三随机种子；Original 9.16 与 PatchMSDNet 的 Unseen 表现接近，统计证据不支持宣称显著胜负。
2. 9.16/V3 canonical 最终路径使用预测关键点而非 GT 关键点；六臂消融和 24 个 source-GSD LOSO 已完成，但各模块贡献具有 fold 条件性。
3. H1 对“正确比例缩放更符合跨 GSD 图像结构”给出稳定正证据，但证据等级只能是 `LIMITED_SUPPORT`。
4. D1、D2-C、P0 和长期归档所需的大部分文件已经收集、校验并本地冻结。
5. 当前最大的科学缺口不是再跑一个普通模型，而是找到正式 ISAR 生成程序、完整坐标/关键点/物理语义和 V3 最终数据生成链的原始依据。
6. 对缺失材料始终采用“明确记录缺失”而不是用近似文件、改名目录或修改配置来伪造闭环。

## 9. 后续工作依赖

按依赖关系，后续最有价值的工作是：

1. 从原作者、服务器备份或更早工程中恢复正式雷达/ISAR generator 及参数文件。
2. 恢复 V3 group-disjoint 最终生成脚本，解释 9.1 历史 splitter 与 canonical 数据之间的转换链。
3. 找到坐标单位、x/y 方向、像素中心、512→224 resize 和关键点物理语义的正式规范。
4. 由任务书维护者决定 D2-C 是否接受 seed42 与 seed43/44 位于不同正式 runs root，或提供修订后的身份规则；在此之前不绕过门禁。
5. 在上述源头证据闭环后，再判断是否进入下一代架构、物理约束或新的正式训练。

本文保留了成功、失败、阻塞、撤销和缺失项的完整区别，可作为后续周报压缩、阶段汇报或研究交接的事实底稿。