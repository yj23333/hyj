# ISAR-GSD GPT 可直接阅读交接文档

> 本文件由真实冻结报告、CSV 和 JSON 自动合并。若 ZIP 无法读取，请直接上传本 Markdown。

> 阅读顺序：FINAL_HANDOVER → FINAL_FAIL_BLOCKED → PAPER_EXPERIMENTS_CN → MULTISEED_METRICS → 各专项报告。


---

## 文件：`README.md`

# ISAR-GSD P0–P4 最终轻量交付

本目录是 2026-11-19 任务书的完整执行结果：canonical 审计、六方法三种子正式对比、9.16 结构与 source-GSD LOSO、统计/效率/泛化分析、论文材料及候选方法 Gate。

## 先读

- `reports/FINAL_HANDOVER.md`：完整交接。
- `PROGRESS.md`：逐任务、命令、失败、修复和 SHA-256 台账。
- `reports/FINAL_FAIL_BLOCKED.md`：未解决 BLOCKED 与历史失败原因。
- `tables/MULTISEED_METRICS.csv`：六方法 seed42/43/44 指标。
- `paper/PAPER_EXPERIMENTS_CN.md`：可用于论文的中文实验章节。
- `configs/final_method_catalog.json`：方法身份与论文计数口径。

## 快速验证

```bash
python -m pytest -q
python -m json.tool configs/final_method_catalog.json
python -m json.tool evidence/qmrnet_source_audit.json
```

冻结时测试结果为 `38 passed`。

## 包的边界

最终 ZIP 包含代码、配置、结果 CSV/JSON、报告、图、日志、测试和失败证据；不包含模型 checkpoint、原始 ISAR 图像、Conda 环境或旧版本 ZIP，因此可复核结果与分析，但不能单独重新训练全部模型。

严格规则：历史结果只读；0.15 不得进入训练/验证/调参；任何新 run 必须独立命名；训练一旦启动，不得因为共享 GPU 或后来出现其他进程而中断。


---

## 文件：`PROGRESS.md`

# ISAR GSD 下一阶段执行台账

任务规范：`spec/ISAR-GSD_Codex下一阶段详细任务书_2026-11-19.docx`

任务书 SHA-256：`7cb79d36cea2ec74dc6fa61d9c6508d26b87297e847261a3c024614aea5d58c3`

执行原则：历史 seed42、11.9 V3、benchmark_extension_v1 和冻结 checkpoint 只读；所有新增文件写入 `next_stage_20261119` 或服务器对应的新目录；0.15 仅在模型冻结后评价；不得干扰其他用户 GPU。

## 当前任务状态

| 任务 | 状态 | 说明 |
|---|---|---|
| P0-01 | COMPLETE | 已生成 SOURCE_OF_TRUTH 与 FILE_INVENTORY；本地和服务器关键来源、时间戳、哈希及方法状态已核验。 |
| P0-02 | COMPLETE | official 结果包安全导入；420/144 行和哈希通过。记录了归档内旧 exit code 与服务器最终 exit code 的打包时序差异。 |
| P0-03 | COMPLETE | Canonical split、GSD 集合、group overlap 与 official 冻结测试时间线均完成只读审计，状态 PASS。 |
| P0-04 | COMPLETE | 8 个 COMPLETE 条件共 4512 行逐样本预测完成对齐；无重复键，指标复算在 1e-9 容差内零差异。 |
| P0-05 | COMPLETE | 模型/数据/patch 代码哈希一致，训练定义一致；环境不同且外部预训练 0.15 暴露未知，判为有条件的 Tier 2 初始化诊断。 |
| P0-06 | COMPLETE | 144/144 official unseen 预测均落在 0.10±0.005；完成连续分布、档位、类别、Seen 源档和三方法对照分析及图。 |
| P0-07 | COMPLETE | 方法身份、三状态词表和论文计数口径已统一；BLOCKED 证据迁移并保持指标空白。 |
| P0-08 | COMPLETE | 已从冻结逐样本 CSV 生成主表、三张论文图和 Ours/Patch、Aura/TG 分层表；完成哈希与视觉核验。 |
| P0-09 | COMPLETE | 强校验、2 项测试、全链文件清单、最终审计/交接和两个版本化 ZIP 均已通过解压复核。 |
| P1-01 | COMPLETE | 六个主表模型的 seed43/44 共 12 个唯一 run 已预注册；配置只改变 seed 和必要的新 runs_root，哈希及差异检查 PASS。 |
| P1-02 | COMPLETE | 环境、canonical 数据、全部图像路径、GPU 隔离和六方法 20-step smoke 全部 PASS；失败 attempt 已保留。 |
| P1-03 | COMPLETE | 六个方法的 seed43/44 共 12/12 run 均完成训练、冻结、单次固定 Seen/Unseen 评价和 `RUN_COMPLETE.json`；共享期间未中断或干预他人任务。 |
| P1-04 | COMPLETE | 六方法 seed42/43/44 已完成逐种子指标、across-seed mean±std 和 Ours/Patch 状态组 cluster bootstrap；完整测试 18 passed。 |
| P2-01 | COMPLETE | 已完成 V3 canonical 9.16 真实结构、损失、张量、GT 依赖及 0.15 风险审计；未启动训练。 |
| P2-02 | COMPLETE | 受控消融协议和机器可读注册表已预注册；尚未实现或训练。 |
| P2-03 | COMPLETE | 四个 source-GSD LOSO folds × 6 arms、seed42 共 24/24 完成并聚合；未访问 0.15/Test。 |
| P2-04 | COMPLETE | 已只读复核 P2/P6/P7、32-batch 梯度诊断与 UPGC/Geometry V2；明确协议差异、数学适用条件和 No-Go/Blocked 边界。 |
| P3-01 | COMPLETE | 已完成三种子 Seen→Unseen gap、Aura/TG 分层、0.15 预测分布、源档偏向和误差 CDF；全部来自冻结逐样本 CSV。 |
| P3-02 | COMPLETE | 六方法已在同一 L40、逻辑 batch1、20 warmup/100 measurements 上完成无标签完整链路计时和公平性审计。 |
| P3-03 | COMPLETE | 已生成可用于论文的中英双语七节结果稿、统一表注/图注和可核验方法 DOI/URL。 |
| P4-01 | COMPLETE (METHOD BLOCKED) | 已完成论文、官方 iquaflow、许可证、训练/解码与尺度合成审计；paper-faithful 合成监督与 strict 0.15 隔离冲突，未启动训练。 |
| P4-02 | COMPLETE | 已复核 SpatialSR、NNA25、SatDINO 最新官方页面/仓库；无足以改变 Gate 的新证据，三者保持 BLOCKED。 |
| FINAL | COMPLETE | 已更新最终交接、复现审计和 FAIL/BLOCKED 清单，生成轻量 ZIP、payload 哈希清单并完成解压后 38 tests 与逐文件哈希复核。 |

## 最近检查

- 2026-11-19：创建版本化下一阶段目录并固定任务书副本与 SHA-256。
- 已知前序最终扩展包：`C:/Users/11236/Desktop/zongshu/11.8/ISAR_GSD_FINAL_BASELINE_EXTENSION_seed42_20261119.zip`；本阶段仍需按新任务书独立建立台账和发布目录。
- 2026-11-20 00:58 CST，P0-01 COMPLETE：读取本地最终报告、目录和服务器四个只读来源；生成 `reports/SOURCE_OF_TRUTH_20261119.md` 与 `manifests/FILE_INVENTORY.json`。服务器未发现本项目训练；GPU 1 被其他任务占用，GPU 0/2 空闲；本轮未启动训练。
- 2026-11-20 01:02 CST，P0-02 COMPLETE：结果包 SHA-256 `48d10a8d6a8324ca80d7df0db2221704c1936e4e9e48def425617825e05132a8` 匹配；25 个条目无路径越界；Seen/Unseen 为 420/144 且关键字段空值为 0；导入清单含 22 个文件。
- P0-02 警告：归档在包装脚本写入最终 exit code 前约 12 ms 创建，因此归档内保留旧值 `2`；服务器最终原始退出码为 `0`，日志为 `PIPELINE COMPLETE`。已只读补取最终退出码并在 `reports/IMPORT_INTEGRITY.md` 说明，未改动原归档。
- 2026-11-20 01:58 CST，P0-03 COMPLETE：split 行数 1419/335/420/144，状态组 470/109/144/144；Train、Val 与两个测试集交集均为 0，Seen/Unseen 的 144 组重合符合配对设计；Train/Val/Seen GSD 为 0.05/0.10/0.20/0.25，Unseen 仅 0.15。`best.pt` 在测试预测生成约 10 秒前冻结，测试解锁顺序 PASS。
- 2026-11-20 02:05 CST，P0-04 COMPLETE：8 个 COMPLETE 条件逐样本对齐总计 4512 行，唯一键重复 0；统一指标与冻结记录在 `1e-9` 容差内差异 0。输出 `results/ALL_METHOD_PREDICTIONS_ALIGNED.csv`、最终表、统一指标和复算审计。
- 2026-11-20 02:56 CST，P0-05 COMPLETE：scratch/official 实际模型、dataset、patch 代码哈希完全一致，模型与训练配置除初始化外一致；official 346/346 strict load 且 optimizer/scheduler 重新初始化。运行环境分别为 Python 3.9/Torch 2.1 与 Python 3.12/Torch 2.7，且外部预训练 0.15 暴露无法排除，故只作 `CONDITIONAL` Tier 2 初始化消融。
- 2026-11-20 03:58 CST，P0-06 COMPLETE：official unseen 预测范围 0.097741–0.102977、均值 0.100532、标准差 0.000972，144/144 映射至 0.10；Aura/TG 均塌缩。对照 scratch、PatchMSDNet、9.16 的连续分布，生成统计 JSON、逐样本对照 CSV、报告和经目视检查的分布图。
- 2026-11-20 05:01 CST，P0-07 COMPLETE：生成 schema v2 方法目录和 provenance matrix，统一为 COMPLETE/BLOCKED/OPTIONAL；明确五个外部方法仅对应四篇不同来源论文，official 只作初始化消融；SpatialSR/NNA25/SatDINO gate 报告已迁移并保留空指标。
- 2026-11-20 06:05 CST，P0-08 COMPLETE：以 P0-04 冻结逐样本预测为唯一输入，生成 `MAIN_TABLE.csv`、三张 seed42 论文图、Ours/Patch 逐样本误差表和 Aura/TG 分层表；全部文件记录 SHA-256，三个 PNG 已逐张目视核验。PatchMSDNet 的 Unseen MAE 比 9.16 低 0.000283 m/px，但 9.16 的 Unseen RMSE 和五档准确率更优；单种子不作显著性主张。
- 2026-11-20 06:05 CST，P0-09 一致性检查发现并修复 P0-06 逐样本对照 CSV 空表：不同来源的 `sample_id` 一个带类别目录、另一个只含文件名。先以集成测试复现 0 行错误，再统一按 basename 配对；测试由 FAIL 转 PASS，全套 `pytest` 为 1 passed。重生成结果为 144 行、重复键 0，统计 JSON 与分布图哈希未变化。
- 2026-11-20 07:08 CST，P0-09 COMPLETE：新增 `scripts/verify_final.py` 及集成测试，测试先因脚本缺失 FAIL，随后全套 `pytest` 为 2 passed；强校验 `PASS`、失败项 0。生成全链文件清单、最终复现审计、交接与 README；两个 ZIP 的最终哈希以 `releases/final_20261119/SHA256SUMS` 为唯一来源。两包路径安全、无零字节文件，可执行包解压后再次得到 2 passed、verify PASS、SHA256SUMS PASS。本阶段未启动任何新训练。
- 2026-11-20 08:12 CST，P1-01 COMPLETE：从服务器只读采集六个 seed42 冻结配置、manifest 与训练入口。发现 V3 同时存在旧 `runs/` 和正式 `runs_v3_canonical/`，已裁定并核验仅以 canonical 为准，未使用旧配置启动实验。生成 12 个唯一 run_id；V3 配置只改 `seed/runs_root`，LISE/LEVIRDet 只改 `seed`。注册检查为 methods=6、runs=12、unique=12、hashes=PASS、diffs=PASS。计划 SHA-256 `34e425081c329b257017cb334a4251ecad7b57d2b116dddf041eea2d2a566278`；注册表 SHA-256 `b638fb37780fecd91a31b4ca0811d0049df7f2f02c3bd0f2a8c900a2e169865b`；日志 SHA-256 `22da323e5cba2f140de87d786ab6a6b59dec88c6d28713d6b8fd27396768d46b`。服务器未发现本项目进程；GPU 0/2 空闲，GPU 1 被其他任务 100% 占用，本轮未启动训练。
- 2026-11-20 09:07–10:05 CST，P1-02 COMPLETE：远端 `hyj` 为 Python 3.9.23、Torch 2.1.0+cu121；canonical 1419/335/420/144 行和全部 2318 个图像路径解析 PASS。物理 GPU 0 串行完成六方法各 20 个优化步骤，loss/梯度 finite、非零梯度、checkpoint strict 重载均 PASS，峰值显存约 0.85–6.29 GiB，`test_splits_accessed=false`。ResNet attempt1 因 CUDA context 初始化顺序在第 0 步失败并保留；最小修复后 attempt2 PASS。preflight 也保留一次 Conda nounset 失败链。最终 Gate 日志 SHA-256 `e85fc1a47e9ce2c8f335cc86863ed04794567f8481dba271107ae9d995fb2816`，聚合结果 SHA-256 `74e33725d2dab4b387c1d6e1dea815afaffcbcf012b4b0e66448c5b810977cbf`，wrapper 本地/远端 SHA-256 均为 `869b67336283e29b49bdf82e2ff3163f4272605f06346a1f83bb489957249f90`。smoke 结束后 GPU 0 显存回落至 26 MiB；GPU 1 的他人任务未受干预。本轮未启动长训或 Test 评价。
- 2026-11-20 10:18 CST，P1-03 RUNNING：新增 V3 串行队列（SHA-256 `bf4b3af169ec581038fa9af6e9ce58818f279514fe1aa9b1ce19c182e641f4d8`）和 `nohup+setsid` 启动脚本（SHA-256 `4ee118d8c83a30ba353242dc2e6ac2dd35328c64b0ec7651dfc0a07f757a7484`）；本地 5 tests PASS，远端 bash/py_compile/help PASS。启动前 run 根目录为空，GPU 0 无外部 compute process。队列 PID `2253956`、物理 GPU 0、PPID 1；状态文件 `reports/P1_V3_QUEUE_STATE.json`，日志 `logs/p1_v3_multiseed_queue.log`。队列只包含四个 V3 方法的 seed43/44 共 8 run；每个 run 先冻结并核对 checkpoint 哈希、确认无测试预测，再写 `EVAL_UNLOCK.json` 并调用固定 evaluator 各一次。任何失败或已有不完整目录都会停止而非覆盖。当前 `resnet18_regression_seed43=TRAINING`，其余 7 个 PENDING；LISE/LEVIRDet 尚未启动。
- 2026-11-20 11:09 CST，P1-03 SAFETY PAUSE：队列完成 5/8（ResNet18/Regression Tree/PatchMSDNet/9.16 seed43，加 ResNet18 seed44），每个完成 run 均有 frozen manifest、`EVAL_UNLOCK.json` 和 `RUN_COMPLETE.json`。第 6 个 `regression_tree_seed44` 正在训练时发现 PID `2253956` 实际出现在物理 GPU 1 UUID `GPU-a3f23be1-c5c5-7d92-5e2b-551fced29a38`，与他人 PID `8925` 共享；原因是 CUDA 默认枚举顺序与 `nvidia-smi` index 不一致，`CUDA_VISIBLE_DEVICES=0` 没有指向预期的物理 GPU 0。已仅向本项目 PID `2253956` 发送 TERM 并确认停止；GPU 1 回落为仅他人进程 16720 MiB。未完成目录保留 `config.json` 与 `best_model.pth`，未覆盖、删除或评价。队列状态文件仍保留停止时现场。定时检查间隔已由 1 小时改为 30 分钟并保持 ACTIVE。

- 2026-11-20 11:46–11:53 CST，P1-03 SAFE RESUME：复核时本项目无残留进程，物理 GPU 0/2 空闲，GPU 1 仍仅为他人 PID `8925`。启动脚本改为先按 `nvidia-smi` 物理 index 解析稳定 UUID，再设置 `CUDA_VISIBLE_DEVICES=<UUID>`；队列在分配 1 元素 CUDA 张量并同步后，反查当前 PID 的 `nvidia-smi` UUID，不一致即失败退出。本地全套 `pytest` 为 6 passed；服务器 Python 编译和 bash 语法 PASS；独立短探针确认 L20 的物理 GPU 0 UUID 为 `GPU-a58a46b7-6c97-4d31-b776-d107ba634ac8`。未完成 attempt1 已原样迁移至 `failed_attempts/regression_tree_seed44_attempt1_safety_stop_20261120_1109/`，停止现场保存为 `reports/P1_V3_QUEUE_STATE_safety_stop_20261120_1109.json`（SHA-256 `b40d28327c89274ce185d9f5f499c8bb74650456d9977d0a286a7b48154db851`）。新队列 PID `2470382`、PPID 1，`nvidia-smi` 实测仅该 PID 占用物理 GPU 0，UUID 精确匹配且无外部 compute process；已从头重训 `regression_tree_seed44`，其后 `patchmsdnet_seed44`、`original_916_seed44` 排队。修复后队列脚本 SHA-256 `10603ca3e0c98cc367ae6f7718027e12ed5685ba40354a60e0afbd744a03283f`，启动脚本 SHA-256 `c08a33329ea307a9c22a8f2f264bc820445043b96e034de0b7dab967c827e5ea`。

- 2026-11-20 12:14 CST，P1-03 V3 COMPLETE：恢复队列已完成 `regression_tree_seed44`、`patchmsdnet_seed44`、`original_916_seed44` 的训练、冻结、解锁与固定 Seen/Unseen 评价；V3 共 8/8 run 均有 `RUN_COMPLETE.json`。队列状态为 COMPLETE，PID 已退出，物理 GPU 0 显存回落至 26 MiB；GPU 1 仍只有他人 PID `8925`，未受干预。P1-04 尚不能开始，因为任务书规定六个主表模型都需具备 seed42/43/44，LISE 与 LEVIRDet 的四个新种子仍待完成。
- 2026-11-20 12:14–12:23 CST，P1-03 EXTERNAL QUEUE START：新增 LISE/LEVIRDet 串行队列、UUID 启动脚本和 LEVIRDet 历史只读实现的薄包装器；包装器只解除原入口硬编码的 `seed==42` 检查，仍强制 `held_out_gsd=0.15` 且只允许预注册 seed43/44，未修改 `benchmark_extension_v1`。测试先复现缺失队列模块，随后全套 `pytest` 为 7 passed；远端首次 CLI Gate 发现包装器模块搜索路径失败，最小修复后 bash/py_compile/help 全部 PASS。远端 SHA-256：队列 `083894622b58a8468b081674a472d5cbcfc3eccced1d41b6ce35cde45e51fe34`，启动脚本 `695af12a997f6f8a6e0eddeb282dbd5b4f375170fdaee432a02cb1ddb3caa8ff`，包装器 `4e713d9bebf9b49e366e69973e3d9e7b30d89dad341b140001c2cd70b339db5a`。启动前四个目标目录均不存在，GPU 0 无计算进程。新队列 PID `3935575`、训练子进程 PID `3937499`，二者均实测落在物理 GPU 0 UUID `GPU-a58a46b7-6c97-4d31-b776-d107ba634ac8`，无外部 compute process；当前 `lise2021_fix2_seed43=TRAINING`，其余三项 PENDING。每个 run 只在 frozen manifest 与 checkpoint hash 核验后写 `EVAL_UNLOCK.json` 并调用固定 evaluator 一次。

- 2026-11-20 12:45 CST，P1-03 HEARTBEAT：外部方法队列 PID `3935575` 与 LISE seed43 子进程 PID `3937499` 均健康；两者只占用物理 GPU 0 UUID `GPU-a58a46b7-6c97-4d31-b776-d107ba634ac8`（约 5.7 GiB），GPU 1 仍只有他人进程。`lise2021_fix2_seed43` 已运行至 epoch 18/250，loss 与 validation MAPE 均为有限值，checkpoint 和训练日志持续更新；队列状态保持 TRAINING，其余三项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-20 13:15 CST，P1-03 HEARTBEAT：外部队列与 LISE seed43 子进程继续健康，仅占用物理 GPU 0 UUID，未与 GPU 1 的他人任务共享。训练已到 epoch 44/250，train MAPE 约 6.08、val MAPE 约 5.47，数值有限且日志持续更新；其余三项仍 PENDING。本轮未重启、未修改配置、未访问测试集。

- 2026-11-20 13:45 CST，P1-03 HEARTBEAT：LISE seed43 正常训练至 epoch 69/250，train MAPE 约 5.13、val MAPE 约 4.75，队列、训练子进程和日志持续健康。两个本项目 PID 均只位于物理 GPU 0 UUID，GPU 1 仍仅为他人进程；其余三项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-20 14:15 CST，P1-03 HEARTBEAT：LISE seed43 正常训练至 epoch 95/250，train MAPE 约 4.65、val MAPE 约 4.43，日志持续更新且数值有限。队列与训练子进程仍仅位于物理 GPU 0 UUID，GPU 1 仍仅为他人进程；其余三项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-20 14:45 CST，P1-03 HEARTBEAT：LISE seed43 正常训练至 epoch 121/250，train MAPE 约 4.30、val MAPE 约 4.39；日志与 checkpoint 持续更新。队列及子进程仍只占用物理 GPU 0 UUID，未干扰 GPU 1 的他人任务；其余三项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-20 15:15 CST，P1-03 HEARTBEAT：LISE seed43 正常训练至 epoch 146/250，train MAPE 约 4.15、val MAPE 约 4.19，训练日志持续更新且无非有限值。队列和子进程仍只在物理 GPU 0 UUID，未干扰他人任务；其余三项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-23 11:02 CST，P1-03 RECOVERABLE FAILURE：服务器已无本项目进程；外部队列状态为 FAILED。LISE seed43 实际完成 250/250 并生成 `FROZEN_MANIFEST.json` 与 checkpoint，但 LISE 清单把 seed 保存在 `config.json` 而不是 manifest 顶层，旧队列错误要求 `manifest.seed==43`，因此在写 `EVAL_UNLOCK.json` 和任何 `test_*` 文件前主动失败。只读核验确认 `test_seen/test_unseen_predictions.csv`、`final_summary.json` 和 `EVAL_UNLOCK.json` 均不存在，checkpoint SHA-256 为 `7fd24b002cc1a8ecb9571efe3565473f63c93b89c4915e4b7fb5d7f27199d04d`，冻结状态可安全继续。
- 2026-11-23 11:02–11:10 CST，P1-03 FIX VERIFIED / WAITING GPU：先新增回归测试并观察缺失 API 导致 RED，再实现最小修复：统一从冻结目录 `config.json` 验证 seed，同时校验 manifest config/checkpoint 哈希；仅当不存在 `EVAL_UNLOCK.json`、`final_summary.json` 和测试预测时，允许 `FROZEN_RESUME` 跳过训练直接进入一次固定评价。全套本地 `pytest` 为 9 passed；远端脚本编译 PASS，真实 LISE seed43 冻结目录返回 `FROZEN` 且 `frozen_run_can_resume_before_unlock=True`。修复脚本远端 SHA-256 `96ba58331e9ef115f5ecb4092a942a296dde0e187bab4c72fb206558a61935e2`。当前三张 GPU 均有他人计算进程且利用率 100%，未启动或挤占；定时任务已从 PAUSED 恢复为 ACTIVE，保持每 30 分钟检查。

- 2026-11-23 11:37 CST，P1-03 HEARTBEAT / WAITING GPU：本项目无运行进程。GPU 0/1/2 均仍有他人计算进程，利用率分别约 62%/94%/89%；GPU 0 虽剩余 12.3 GiB、GPU 1 剩余 29.3 GiB，但均不满足“不影响他人”的安全恢复条件，GPU 2 仅剩 3.6 GiB。未启动共享训练，冻结恢复现场保持不变。

- 2026-11-23 12:07 CST，P1-03 HEARTBEAT / WAITING GPU：本项目无运行进程。三张 GPU 仍均有他人计算进程；GPU 0/1 利用率约 98%/90%，GPU 2 虽瞬时利用率 0% 但仅剩 3.6 GiB，均不满足安全恢复条件。未共享或启动训练，冻结 checkpoint 与恢复判定保持有效。

- 2026-11-23 12:37–12:38 CST，P1-03 SAFE RESUME：物理 GPU 0 的 RAD 验证任务已结束，显存回落至 26 MiB、利用率 0%，且无他人 compute process。使用稳定 UUID `GPU-a58a46b7-6c97-4d31-b776-d107ba634ac8` 恢复 external queue，PID `3656901`、PPID 1。日志明确记录 `RESUME_FROZEN lise2021_fix2_seed43`，未重新训练；随后写入解锁并以固定 evaluator 单次评价，当前状态 `EVALUATING`。队列父进程与评价子进程均只位于物理 GPU 0，评价显存约 1.2 GiB；GPU 1/2 的他人任务未受影响。

- 2026-11-23 13:07 CST，P1-03 LISE43 COMPLETE / LISE44 RUNNING：`lise2021_fix2_seed43` 已完成冻结后单次 Seen/Unseen 评价并写入 `RUN_COMPLETE.json`，队列未重训该 run。随后自动进入 `lise2021_fix2_seed44`，当前训练至 epoch 26/250，train MAPE 约 7.67、val MAPE 约 6.58，数值有限。队列 PID `3656901`、训练子进程 PID `3673888` 均只位于物理 GPU 0 UUID，显存约 5.7 GiB，无外部 compute process；当前总进度 9/12。

- 2026-11-23 13:37 CST，P1-03 HEARTBEAT：LISE seed44 正常训练至 epoch 52/250，train MAPE 约 6.25、val MAPE 约 5.32，数值有限且日志持续更新。队列与训练子进程仍只占用物理 GPU 0 UUID，GPU 1/2 的他人任务未受影响；LEVIRDet 两项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-23 14:07 CST，P1-03 HEARTBEAT：LISE seed44 正常训练至 epoch 79/250，train MAPE 约 5.36、val MAPE 约 5.08，数值有限且日志持续更新。队列和训练子进程仍只占用物理 GPU 0 UUID，GPU 1/2 的他人任务未受影响；LEVIRDet 两项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-23 14:38 CST，P1-03 HEARTBEAT：LISE seed44 正常训练至 epoch 106/250，train MAPE 约 4.70、val MAPE 约 4.37，数值有限且日志持续更新。队列和训练子进程仍只占用物理 GPU 0 UUID，GPU 1/2 的他人任务未受影响；LEVIRDet 两项 PENDING。本轮未重启、未改配置、未访问测试集。

- 2026-11-23 15:07 CST，P1-03 SAFETY PAUSE：LISE seed44 训练至 epoch 129/250 时，检测到他人 `cjhrad` 新进程进入同一物理 GPU 0 并占用约 17.5 GiB；该进程不是启动时存在的进程。依照 UUID 隔离规则，已仅向本项目队列 PID `3656901` 和训练子进程 PID `3673888` 发送 TERM 并确认退出，未触碰他人进程。seed44 attempt1 仅含 config、environment、train_log 和 best checkpoint，无 frozen manifest、无解锁、无测试预测；已原样迁移至 `failed_attempts/lise2021_fix2_seed44_attempt1_gpu_overlap_20261123_1507/`。停止现场保存为 `reports/P1_EXTERNAL_QUEUE_STATE_gpu_overlap_20261123_1507.json`，SHA-256 `f742582cce68b6a3016ba7f0965ec8423b2ac1e666d1569da0185eb31bcd8710`。后续不得利用该 attempt 的测试结果（实际未评价），须在安全 GPU 上从头重跑 seed44。

## 2026-11-23 共享恢复记录

- 2026-11-23 15:31 CST，P1-03 SHARED RESUME / NO-AUTO-STOP POLICY：用户明确批准在显存充足时共享 GPU，并要求本项目训练启动后不得因其他进程存在或后来进入而自动中断。新增 external queue 专用显式共享策略：默认仍为独占；仅 `--allow-shared-gpu` 时允许外部 compute process，启动及每个新训练前要求空闲显存至少 `12288 MiB`，继续强制物理 index/UUID 与当前 PID 的 UUID 映射校验；运行中不含因共享而 kill/TERM 的逻辑。V3 队列、模型、数据、超参和评价协议未改。
- 测试按 RED→GREEN 实施，全套本地 `pytest` 为 `14 passed`，Python 编译 PASS，远端 bash/py_compile PASS。远端队列脚本 SHA-256 `6777d14afdfd0ef15000d3621f5d0ea894881b04a40eaacc70826dd9f9deebf2`，启动脚本 SHA-256 `b565f79cbff078fa3e3b9c56c53978013cda6408cb57095589f2e0eb98a6496c`；旧脚本备份于 `script_backups/20261123_shared_gpu/`。Heartbeat 已同步为共享门槛和“启动后禁止因共享自动中断”规则。
- GPU 1 启动前约有 `29.8 GiB` 空闲显存，已有 LaMa PID `916436`；以 `ALLOW_SHARED_GPU=1 MIN_FREE_MIB=12288` 启动队列 PID `2854503`，训练子进程 PID `2856573`，两者均核验位于物理 GPU 1 UUID `GPU-a3f23be1-c5c5-7d92-5e2b-551fced29a38`。本项目约占 `5.5 GiB`，核验时 GPU 1 仍余约 `24.3 GiB`；状态为 `lise2021_fix2_seed44=TRAINING`，LISE43 COMPLETE、LEVIRDet seed43/44 PENDING。未停止、修改或重启他人任务。

## 2026-11-23 P1 完成记录

- 2026-11-23 20:47 CST，P1-03 COMPLETE：共享队列依次完成 LISE seed44、LEVIRDet scratch seed43 和 seed44；四个 external run 与八个 V3 run 全部为 COMPLETE，总计 12/12。LISE seed44 完成 250 epochs 后冻结并单次评价；LEVIRDet 两个种子各完成 20 epochs、冻结并单次评价。队列最终状态 `COMPLETE`，没有重复评价，也没有覆盖 seed42 或历史冻结目录。
- 2026-11-23 20:50 CST，P1-04 COMPLETE：从服务器导入排除 checkpoint 的轻量结果归档，SHA-256 `866e9b9fabf781007c5c43294e92a954a93226daf7bb97e265e8178c18159454`；核验 12 个 `RUN_COMPLETE.json`、预测哈希及 420/144 行合同。生成 `tables/MULTISEED_METRICS.csv`、`reports/PAIRED_STATISTICAL_ANALYSIS.md`、`figures/multiseed_summary.png` 与审计 JSON。六方法三种子 Unseen MAE mean±std 中，9.16 Original 为 `0.017688±0.001019`，PatchMSDNet 为 `0.018230±0.000756`；Ours-Patch 三种子 MAE 差值均值 `-0.000543 m/px`、种子间标准差 `0.001045 m/px`。三个 Unseen 单种子状态组 bootstrap 95% CI 均跨 0，因此不作“显著优于”表述。Seen bootstrap 以 144 个状态组为单位并保留组内不同 GSD；修复了组大小不等时的加权统计问题。全套 `pytest` 为 `18 passed`，60 行 CSV 合同 PASS，图像已目视检查。指标 CSV SHA-256 `b3fbff1bf739d20720d8d4c00c4ea090843e9e72649d0461120a2afc2538a922`，统计报告 SHA-256 `7116bee41c345dbca3a9ac67ddcc870ada4cf914d4cffcfdf0fad0d9fe5983d2`，图 SHA-256 `96021d49b8eecf73ae3ffe4760b43a9cc383fec078b810a1c9f7ee2588991c6a`。
- 2026-11-23 21:35 CST，P2-01 COMPLETE：只读核对 V3 wrapper、canonical 9.16 `PanelGeoGSDModel`、dataset、geometry 与 loss。确认实际 final 是 `geo_only` 学习式条件回归（不是解析物理反演），条件张量为 256+2+36+9=303 维，xres heatmap 仅作辅助监督。逐项记录 epoch 1–20/21–80 loss 权重、GT 使用和反向路径。Train/Val 代码硬性禁止 0.15；`xres_gsd_ref=0.15` 是数值归一化常量而非样本泄漏。发现 V3 推理接口仍传 GT keypoint/mask：`kp_source=internal` 使 GT keypoint 不进入 geometry，GT mask 只影响未被 `geo_only` final 读取的置信度，因此当前不改变 `gsd_final`，但列为 P2 数值不变性测试与接口清理风险。交付 `reports/ORIGINAL_916_ARCHITECTURE_AUDIT.md` 和 `figures/916_actual_architecture.png`；未启动或干预任何训练。
- 2026-11-23 21:55 CST，P2-02 COMPLETE：预注册 `plans/ABLATION_PROTOCOL.md` 和 `configs/ablation_registry.json`。主受控矩阵为 full、pure image-only、no keypoint auxiliary supervision、no panel statistics、no satellite/pose condition、no xres auxiliary；另将 context-only 与 geometry-no-image 明确列为多因素诊断。所有输入消融以固定 303 维向量置零保持参数容量；记录三种子、Val-only checkpoint selection、冻结后单次测试、状态组配对 bootstrap 与 Holm 校正。审计确认现有 `geo_input_mode=image_only` 仍保留 sat/pose，故准确重命名为 no-panel-stats。协议明确要求 P2-03 LOSO Gate 先于正式训练，本阶段没有启动训练。
- 2026-11-23 22:08 CST，P2-03 SPLIT GATE PASS / TRAINING PENDING：只读下载 canonical Train/Val CSV，不下载测试表；生成四个版本化 source-GSD LOSO folds。0.10/0.20 为 interpolation，0.05/0.25 为 extrapolation；各 fold optimization Train 与 held-out development 状态组交集均为 0，optimization/selection 均不含 held GSD。交付 `plans/SOURCE_GSD_LOSO_PROTOCOL.md`、`reports/P2_SOURCE_GSD_LOSO_AUDIT.json`、`reports/LOSO_DEVELOPMENT_RESULTS.md`、生成脚本和两项单元测试。当前结果文件明确标记 PENDING，未用随机权重或历史 0.15 数字填充；尚未启动任何训练。
- 2026-11-23 22:32 CST，P2 RUNTIME SAFETY GATES PASS：在 frozen seed42 9.16 checkpoint、Val 32 样本上验证 GT keypoint/mask 省略、全零和反序置乱，`gsd_final` 最大绝对差均为 0；证据 `evidence/ORIGINAL_916_GT_INVARIANCE.json`，未访问测试集。另在 Train 单 batch、epoch21 loss schedule 上只做 forward/backward、不做 optimizer step：总参数 16,232,377，其中 15,557,278 个参数（117/153 tensors）获得有限非零梯度；675,099 个 fusion/uncertainty/未选 head 参数在 canonical loss 路径中 inactive，证据 `evidence/ORIGINAL_916_ACTIVE_GRADIENTS.json`。新增独立 `benchmark_ablation/controls.py`，以固定 303 维二值掩码和可审计 loss multiplier 实现容量保持控制；新增三项测试，完整测试 `23 passed`。仍未启动训练。
- 2026-11-23 23:00 CST，P2 ABLATION IMPLEMENTATION/SMOKE GATE PASS：新增非侵入式 `benchmark_ablation/adapter.py`，只在 `geo_gsd_head` 303 维输入注册可移除 mask hook，并精确扣除 keypoint auxiliary term；不修改 canonical 源码或 state_dict。frozen checkpoint full-mask parity 对 `gsd_final/net/geo/hm` 与 total loss 的最大绝对差均为 0。六个主 arm 各完成 Train-only 20 个真实 AdamW steps，全部 loss/gradient finite，峰值分配显存约 1026–1039 MiB；未访问 Val/Test。证据 `evidence/ABLATION_FULL_PARITY.json`、`evidence/ABLATION_TRAIN_ONLY_SMOKE.json` 与 `reports/P2_ABLATION_IMPLEMENTATION_GATE.md`；完整测试 `26 passed`。smoke 数字只作可执行性验证，不用于方法优劣结论。
- 2026-11-23 23:18 CST，P2-03 LOSO RUNNER GATE PASS / INTERPOLATION QUEUE RUNNING：实现 `benchmark_ablation/loso_runner.py`，只允许 `source_loso_hold_*` 和 `train/selection_val/dev_heldout`，遇到 test-like 文件直接拒绝；支持逐 epoch `last_checkpoint`、config fingerprint 恢复、Val-only selection、frozen manifest、dev unlock 和单次 held-source 评价。1-epoch `abl_full/hold0.10` Gate 完整生成 FROZEN、unlock、108 行 dev prediction、summary 和 RUN_COMPLETE，均记录 `test_data_accessed=false`；该 1-epoch 数字仅作 runner Gate。新增可恢复队列和唯一 run-id 测试，完整测试 `29 passed`。正式 seed42 interpolation 队列已在物理 GPU 0 UUID `GPU-a58a46b7-6c97-4d31-b776-d107ba634ac8` 启动：queue PID `1546492`，首个 runner PID `1546592`，启动核验约占 1896 MiB；12 个 run = 2 folds（0.10/0.20）×6 arms，各 80 epochs。状态文件 `state/loso_interpolation_queue.json`，项目 PID 文件 `loso_queue.pid`。训练启动后遵守禁止自动停止/暂停/重启规则。
- 2026-11-24 01:29 CST，P2-03 INTERPOLATION 12/12 COMPLETE：队列自然完成并退出，所有 run 均有 frozen manifest、dev unlock、RUN_COMPLETE、80-epoch log 和逐样本 held-source prediction；没有读取 0.15 或任何 test split。下载排除 checkpoint 的轻量归档，SHA-256 `a30e84b0286ebf1023f2c3f4cafd00d9c352958c0a10d34d7dd71a6568add2a9`。生成 `tables/LOSO_DEVELOPMENT_METRICS.csv`、`tables/LOSO_PAIRED_COMPARISONS.csv` 与聚合审计。hold0.10 中 pure-image-only 相对 full MAE 差 `+0.002471`、95% CI `[+0.000924,+0.004026]`、Holm p=`0.0070`；hold0.20 中所有消融点估计更低，但校正后均不显著。方向跨折不一致且仅 seed42，故不宣称任一单模块稳定提升。下一步按预注册独立运行 0.05/0.25 boundary extrapolation folds。
- 2026-11-24 01:57 CST，P2-03 BOUNDARY EXTRAPOLATION QUEUE RUNNING：新增 0.05/0.25 × 6 arms 的可恢复队列及唯一 run-id 测试，完整测试 `32 passed`。启动前物理 GPU 0 被他人任务占用约 22.5 GiB 且利用率 99%，未对其作任何操作；选择完全空闲的物理 GPU 1 UUID `GPU-a3f23be1-c5c5-7d92-5e2b-551fced29a38` 启动。queue Python PID `1226777`，首个 runner PID `1226779`，本项目约占 2056 MiB；状态文件 `state/loso_extrapolation_queue.json`。12 个 run 各 80 epochs，只访问 source-GSD splits；训练启动后禁止自动停止/暂停/重启。
- 2026-11-24 04:08 CST，P2-03 COMPLETE：boundary 队列 12/12 自然完成并退出；四折 × 六 arms 共 24/24 均具备 frozen manifest、dev unlock、RUN_COMPLETE、80-epoch log 和逐样本预测。下载全部排除 checkpoint 的轻量归档，SHA-256 `81971d4c0f1ebc98a0594899b14e7f8d265bd5b6efdeb28b231797610d0cc6fa`；更新 24-run metrics、20 项配对比较与聚合审计。Full 在 0.05/0.25 边界折 MAE 为 0.043218/0.042122、五档准确率均 0%。No-sat/pose 在两个边界折都显著降低 MAE，提示条件分支可能造成源域依赖；但 pure-image 和 no-xres 在两个边界方向相反，关键点/面板统计也不一致。结论限定为 seed42 source-scale development：机制贡献随尺度位置变化，不据此修改 canonical，也不推断正式 0.15。完整测试 `32 passed`。
- 2026-11-24 04:55 CST，P2-04 COMPLETE：只读复核历史 P2/P6/P7 设计、三种子 Val 复算、32-batch 梯度余弦/范数和 UPGC/Geometry V2 可辨识性与 Oracle 证据，生成 `reports/GEOMETRY_EVIDENCE_BOUNDARY.md`。P7 判为 FAIL（微小 MAE 改善伴随 RMSE 与关键点显著退化），确定性解析反演判为 NO-GO，冻结 P6 反事实梯度预算仍 BLOCKED；明确横向等变、纵向不变和物理边假设的适用条件。未启动训练、未修改 Ours，也未把历史 Val/Oracle/LOSO 写成正式 0.15 提升。
- 2026-11-24 05:21–05:29 CST，P3-01 COMPLETE：新增 `scripts/analyze_generalization.py` 和 3 项测试，按 RED→GREEN 验证 gap、类别分层和源档计数；完整测试 `35 passed`。从六方法 seed42/43/44 共 10,152 行冻结预测生成 `tables/GENERALIZATION_GAP.csv`、Aura/TG 多种子明细、源档偏向表、`reports/AURA_TG_ERROR_ANALYSIS.md` 和两张经目视核验的分布/CDF 图。三种子均值中 Ours Seen/Unseen MAE 为 0.010388/0.017688，PatchMSDNet 为 0.018430/0.018230；Ours 的 absolute gap 为 0.007299，不能因 Patch 的 gap 约为 0 就解释成纯域偏移更小。Regression Tree 三个种子的 Unseen 最近 0.15 数均为 0/144；ResNet 为 0/28/54，支持“向源档聚集”的描述，但不作记忆机制因果断言。主表 SHA-256 `3f9ab73770050d503b1f584adc3425bd362f2c53e8b1da38873ec9d17ce0b038`，报告 SHA-256 `7fab92dde76009da42cc3782da955f75f55e82c37b8e5aed6144817c351286f6`，审计 SHA-256 `031475560957bfedb176fd9e1aeaa1016d60ff1b9c7aeaa7f2e64cb078c7c1fd`。未启动训练或推理基准。
- 2026-11-24 05:51–06:03 CST，P3-02 COMPLETE：启动前确认物理 GPU 1（L40，UUID `GPU-a3f23be1-c5c5-7d92-5e2b-551fced29a38`）空闲；GPU 2 的他人 vLLM 进程未触碰。六方法以逻辑 batch1、20 warmup、100 张 Val 输入完成无标签完整链路计时；目标标签未传入模型或用于计时/指标，未访问 Test。attempt1 因 9.16 输入描述含糊而保留；修正文案后 attempt2 自然完成，未改变模型或计时协议。最终 end-to-end ms/image：ResNet18 5.393、Regression Tree 10.597、PatchMSDNet 4.755、LISE 35.004、LEVIRDet 12.637、Ours 10.907；参数量分别为 11.171M、42.502M、0.011M、3.864M、24.260M、16.232M。FLOPs/MACs 因自定义 FFT/Patch/多任务算子缺少统一验证 profiler，明确留作 `NOT_MEASURED`。交付 `tables/EFFICIENCY_BENCHMARK.csv`（SHA `792c6b7e298065dd69f4eb17abb665d72850f325325f9d0db781b248a353137e`）、`reports/COMPUTE_FAIRNESS_AUDIT.md`（SHA `cb9388bd5f8fd0f9567d705780854b199eca50c83851f307ca912c76ad8a6242`）和原始 JSON/日志；完整测试 `38 passed`。
- 2026-11-24 06:21–06:35 CST，P3-03 COMPLETE：按任务书生成 `paper/PAPER_EXPERIMENTS_CN.md`、`paper/PAPER_EXPERIMENTS_EN.md` 和 `paper/FIGURE_CAPTIONS.md`。中英文稿均包含实验设置、对比方法、主结果、多种子、消融、统计检验、讨论/局限七节；明确 seed42 的 PatchMSDNet Unseen MAE 略低，而 9.16 的 RMSE/最近档准确率更优，并将三种子均值与单种子观察分开。方法身份统一为 Regression Tree partial/adapted、PatchMSDNet clean-room、LISE official-source port FIX2、LEVIRDet scratch；official initialization 单列且不计方法数。公开 0.15 单一中间档、结果曾被多次查看及外部预训练尺度暴露未知三项局限；没有 SOTA 或显著性夸称。统一图注覆盖 8 张现有图，表注区分五个外部方法与四篇不同来源论文。三文件 SHA-256 依次为 `fdb5d9172ea9f279f27a9ef8eab42d7eadad9f49971d93ea82bbc337e1529186`、`004f5f8b1f2ac5c92d15e0688017d1af4210ceb17a64c276f1776fb555101c1d`、`c366c18d2387edb687c391865eeae6b6926723d1c088b925191a053b7ba5dfca`；完整测试 `38 passed`。本阶段仅写作和校验，未启动、停止或重启任何训练。

- 2026-11-24 06:51–07:12 CST，P4-01 COMPLETE / METHOD BLOCKED：核验 QMRNet 2023 原论文与作者官方 iquaflow commit `a0972dbc4997c2c3c3f5e0c84d88d946aafa354d`。确认其原生 GSD 任务为 ImageNet-pretrained ResNet18 + 十区间 one-hot BCE，而非直接连续回归；最佳 1024 配置用 `resol=0.3` 与 `scale=linspace(1,2,10)` 合成 0.30–0.60 m/px，官方部署为 crop 内 argmax 档值再跨 crop 求均值。paper-faithful 尺度合成与 strict 0.15 隔离不能同时满足；禁用 modifier 和 soft weighted expectation 都属于额外 protocol modification。因此 QMRNet 不能作为忠实 strict 第五篇论文基线，状态从 OPTIONAL 改为 BLOCKED，所有指标保持空白，未启动训练。交付 `reports/QMRNET_METHOD_GATE.md`（SHA `7a556dbdf40b77391eb42b7b99810942b435acb54d69e6685caa8f424832e19d`）、`plans/QMRNET_ISAR_REPRODUCTION_PLAN.md`（SHA `fb973256cebe67d483fd4392ff74b3f770c9cda071a3652673a9a33e18759811`）和 `evidence/qmrnet_source_audit.json`（SHA `eec01b4228af0171a74d4a79ffa54e4b2e7a879a2d5295d1e5044522685ec11c`）；目录 JSON 校验与完整测试 `38 passed`。服务器未发现本项目训练进程；GPU 0/1 空闲，GPU 2 仅有他人 vLLM 进程，未作任何操作。官方代码列出五组 checkpoint URL，但受当前工具限制未验证二进制可下载性及哈希，明确标为待确认。

- 2026-11-24 07:12–07:24 CST，P4-02 COMPLETE：重新检查 SpatialSR arXiv 官方记录、NNA25 Math-Net 官方条目、SatDINO 官方 GitHub/Hugging Face，并用 GitHub 精确标题、arXiv ID、DOI 和作者组合检索代码。SpatialSR 仍为 v1 且未发现作者官方 SREM 代码/checkpoint；NNA25 仍无可核验源码/checkpoint，scale augmentation 隔离风险未解除；SatDINO 官方仓库仍只有 3 commits，最新仍为 `b033d3f5e6a01478a274368d47ac47c5c5363fb0`，官方模型页仍无 GSD head checkpoint。三者状态均保持 BLOCKED，未训练、未填指标。交付 `reports/P4_BLOCKED_METHODS_RECHECK.md`（SHA `fb3f3ec94a523ae00f84a1f4266efa66d94ce9de66ef6c448cc2ddc41cadc439`）和 `evidence/p4_blocked_methods_recheck.json`（SHA `992c0fe100bc981fd42ffc15355ba8a266eb6ec4a1f617994fcd7235780d3dd0`）；JSON 校验与完整测试 `38 passed`。

- 2026-11-24 07:24–08:06 CST，FINAL RELEASE ATTEMPT1：更新 `README.md`、`reports/FINAL_HANDOVER.md`、`reports/FINAL_REPRODUCTION_AUDIT.md` 和 `reports/FINAL_FAIL_BLOCKED.md`；首个轻量 ZIP 的解压后 payload 哈希与 `38 passed` 均通过，但服务器 `sha256sum -c` 复核发现外部 `SHA256SUMS` 为 Windows CRLF 且相对目录调用不正确。ZIP 内容本身未损坏；该版本保留为 superseded attempt，不作为最终交付。构建脚本已最小修复为强制 LF 并生成 V2，未启动、停止或修改任何训练进程。

- 2026-11-24 08:06–08:11 CST，FINAL V2 COMPLETE：构建脚本强制 `PAYLOAD_SHA256SUMS`、`RELEASE_INFO.json` 和外部 `SHA256SUMS` 使用 LF；生成 `releases/final_20261124/ISAR_GSD_P0_P4_FINAL_LIGHTWEIGHT_V2_20261124.zip`，4,278,399 bytes，SHA-256 `24b5b79ee5b76fb56ed715a61793cd6bb3cce7f304d0c6a65718f5de09220b21`。V2 解压后 667 项 payload 哈希失败数 0，包内独立 `pytest -q tests` 为 `38 passed`；外部 SHA256SUMS 检查 `HAS_CR=False` 且 expected/actual 完全一致。一次从根目录运行未限定 `tests` 时，因 attempt1 解压目录中的同名测试模块被 pytest 一并发现而出现 import mismatch；这不是代码失败，已在最终验证命令中固定为 `pytest -q tests`，原始现象保留记录。

## 下一动作

P0–P4 与最终冻结交付均已完成。默认停止启动新实验；只有用户明确授权 protocol-modified QMRNet 或提供新的官方证据时才重新开启相应 Gate。

## 自动继续规则

每次 Heartbeat 先读本文件和任务书，再检查本地新产物、服务器进程、GPU、日志与 run manifests。正在运行的训练只监控，不重复启动；不得因共享 GPU、已有外部进程或后来出现外部进程而 kill、TERM、暂停或重启本项目，也不得操作他人进程。只有程序自然退出、OOM、CUDA 错误或其他真实失败时才保留现场并作最小范围修复。只有出现完成、失败、资源异常、需用户决策或全部结束时通知用户。


---

## 文件：`reports/FINAL_HANDOVER.md`

# ISAR-GSD P0–P4 最终交接

冻结日期：2026-11-24（Asia/Shanghai）  
任务书：`spec/ISAR-GSD_Codex下一阶段详细任务书_2026-11-19.docx`  
任务书 SHA-256：`7cb79d36cea2ec74dc6fa61d9c6508d26b87297e847261a3c024614aea5d58c3`

## 总体状态

P0–P4 已按 Gate 执行完毕。六个正式主表模型都完成 seed42/43/44；所有冻结模型均只在完成 validation 选模后单次评价 Seen/Unseen。9.16 的 source-GSD LOSO 完成 4 folds × 6 arms × seed42 共 24 run。效率、泛化、统计、论文中英文结果稿和候选论文方法门均已完成。没有使用 0.15 训练、验证、选择 checkpoint 或调整超参数。

当前服务器没有本项目训练进程。所有已经启动过的长训均自然完成或在真实失败后按记录修复；从共享 GPU 启动后没有因为其他进程出现而停止、暂停、杀死或重启，也没有操作他人进程。

## 正式对比实验

| 方法 | 身份 | 种子 | 状态 |
|---|---|---:|---|
| ResNet18 Regression | 通用直接回归基线 | 42/43/44 | COMPLETE |
| Regression Tree CNN | 2019 partial/adapted | 42/43/44 | COMPLETE |
| PatchMSDNet | 2026 clean-room ISAR adaptation | 42/43/44 | COMPLETE |
| LISE FIX2 | 2021 official-source PyTorch port + 数值修复 | 42/43/44 | COMPLETE |
| LEVIRDet GSD scratch | 2026 independent GSD branch adaptation | 42/43/44 | COMPLETE |
| 9.16 Original | 本文 canonical Ours | 42/43/44 | COMPLETE |

五个外部方法只对应四篇不同来源论文：ResNet18 是通用架构基线；Regression Tree、PatchMSDNet、LISE、LEVIRDet 各来自一篇论文。Train Mean 只作 sanity。LEVIRDet official 是同一方法的外部初始化条件，不能重复计算为新方法或新论文。

三种子 Unseen MAE mean±std 中，9.16 Original 为 `0.017688±0.001019 m/px`，PatchMSDNet 为 `0.018230±0.000756 m/px`。Ours-Patch 的三种子均值差为 `-0.000543 m/px`，但每个单种子状态组 bootstrap 95% CI 都跨 0，因此不宣称统计显著优于。完整数值见 `tables/MULTISEED_METRICS.csv` 和 `reports/PAIRED_STATISTICAL_ANALYSIS.md`。

## 9.16 结构、消融和源尺度证据

- canonical 9.16 是 ResNet 图像特征与 satellite/pose、keypoint/panel statistics 组成的 303 维条件回归；最终 `geo_only` 是学习式回归，不是解析物理反演。
- 32-sample 数值不变性测试确认推理接口中 GT keypoint/mask 的省略、全零和反序置乱对 `gsd_final` 最大绝对差均为 0。
- 六个预注册受控 arms 的 Train-only smoke 全部 PASS；正式 source-GSD LOSO 完成 24/24。
- 0.10 fold 中 pure-image-only 比 full 更差且 Holm 校正后显著；0.20 fold 中方向相反但不显著。0.05/0.25 边界 fold 中 no-sat/pose 都显著降低 MAE，提示条件分支可能造成 source-domain dependence。
- 这些仅是 seed42 source-scale development 证据，方向跨 fold 不一致，不用于改写 canonical，也不外推成正式 0.15 改进。

关键文件：`reports/ORIGINAL_916_ARCHITECTURE_AUDIT.md`、`plans/ABLATION_PROTOCOL.md`、`plans/SOURCE_GSD_LOSO_PROTOCOL.md`、`reports/LOSO_DEVELOPMENT_RESULTS.md`、`reports/GEOMETRY_EVIDENCE_BOUNDARY.md`。

## 泛化、效率和论文材料

- 泛化表与分层：`tables/GENERALIZATION_GAP.csv`、`reports/AURA_TG_ERROR_ANALYSIS.md`。
- 统一效率：同一 L40、batch1、20 warmup + 100 measurements；结果见 `tables/EFFICIENCY_BENCHMARK.csv`。9.16 为 10.907 ms/image、16.232M 参数；FLOPs/MACs 因缺少统一验证 profiler 明确标为 NOT_MEASURED。
- 中英文论文实验章节：`paper/PAPER_EXPERIMENTS_CN.md`、`paper/PAPER_EXPERIMENTS_EN.md`。
- 统一图注和表注：`paper/FIGURE_CAPTIONS.md`。

## BLOCKED 与限定条件

- SpatialSR-SREM：没有足够官方代码/checkpoint，独立 SREM 无法唯一实现。
- NNA25：无官方实现，SSL/FPN/relative loss 不完整，scale augmentation 无法证明不合成 0.15。
- SatDINO-GSD：paper-faithful crop 会重写 GSD 并可能合成 0.15；发布 checkpoint 无 GSD head。
- QMRNet：官方代码完整，但原生为区间 BCE + 合成 GSD；paper-faithful 尺度合成与 strict 0.15 隔离冲突。禁用合成或用 soft expectation 都属于 protocol-modified adaptation，当前未获授权训练。
- LEVIRDet official：外部预训练数据是否暴露等效 0.15 无法排除，只作 Tier 2 初始化诊断。

详见 `reports/FINAL_FAIL_BLOCKED.md`、四个方法 Gate 报告及 `reports/P4_BLOCKED_METHODS_RECHECK.md`。

## 已知失败与修复

原始失败日志均保留。主要包括 GPU index/UUID 映射错误、LISE 冻结 manifest seed 位置假设错误、P0 逐样本 ID 格式不一致、效率 attempt1 输入描述含糊，以及已记录的训练 attempt。修复均为最小范围，并通过回归测试；没有覆盖成功 run。详细路径见 `PROGRESS.md` 和 `reports/FINAL_FAIL_BLOCKED.md`。

## 交付与复核

最终轻量包不含 checkpoint、原始图像、Conda 环境和旧 ZIP，包含代码、配置、逐样本结果、报告、图表、日志、测试、任务书及失败证据。解压后执行：

```bash
python -m pytest -q
python -m json.tool configs/final_method_catalog.json
python -m json.tool evidence/qmrnet_source_audit.json
```

当前完整测试为 `38 passed`。`releases/final_20261124/SHA256SUMS` 是最终 ZIP 的权威哈希；`releases/final_20261124/PAYLOAD_SHA256SUMS` 是包内文件清单。

外部只读依赖仍位于服务器：

- `/home/lcwt/SSD1/hyj/z/11.9`
- `/home/lcwt/SSD1/hyj/z/11.8/benchmark_extension_v1`
- `/home/lcwt/SSD1/hyj/z/11.8/benchmark_extension_final`
- `/home/lcwt/SSD1/hyj/z/11.8/LEVIRDET_OFFICIAL_PRETRAINED_ONECLICK_20261118`

若以后新增训练，必须创建新 run_id，保持 0.15 隔离，并继续遵守“训练启动后不因共享 GPU 状态而中断”的规则。


---

## 文件：`reports/FINAL_REPRODUCTION_AUDIT.md`

# P0–P4 最终复现审计

核验时间：2026-11-24 CST。历史 seed42、canonical split、checkpoint 和前序工程保持只读；新实验只写入版本化 next-stage 目录及对应服务器路径。

## 验证证据

- 完整测试：`python -m pytest -q` → `38 passed`。
- 正式多种子：六方法 × seeds 42/43/44，预测表与冻结 summary 合同 PASS。
- source-GSD LOSO：四 folds × 六 arms × seed42，24/24 COMPLETE；训练/选择/开发评价均无 0.15/Test 访问。
- P3 分析：泛化、状态组 bootstrap、Aura/TG、源档偏向、统一 L40 效率均由冻结文件生成。
- P4 方法门：QMRNet 完成审计后 BLOCKED；SpatialSR/NNA25/SatDINO 复核后保持 BLOCKED。
- 逐任务真实命令、attempt、修复、SHA-256 和 NEXT_ACTION 见 `PROGRESS.md`。

## 最终状态

| 范围 | 状态 | 结论 |
|---|---|---|
| P0 来源、协议、逐样本对齐、seed42 复算 | PASS | 完整证据链和旧版冻结包保留。 |
| P1 六方法三种子 | PASS | 12 个新增 seed43/44 run 与既有 seed42 聚合完成。 |
| P2 9.16 结构/安全 Gate | PASS | 真实结构、GT 不变性、有效梯度和控制适配器均核验。 |
| P2 source-GSD LOSO | PASS with limits | 24/24 完成；仅 seed42 source-development，不外推 0.15。 |
| P2 P6/P7/解析反演 | BLOCKED / NO-GO | 历史证据不足或结论失败，不伪造正结果。 |
| P3 泛化/统计/效率/论文材料 | PASS | 统一冻结输入、无标签计时、无夸大显著性。 |
| SpatialSR-SREM | BLOCKED | 无充分官方实现与 checkpoint。 |
| NNA25 | BLOCKED | 无官方实现且尺度增强隔离风险未解除。 |
| SatDINO-GSD | BLOCKED | paper-faithful crop 与 strict 0.15 冲突，权重无 GSD head。 |
| QMRNet | BLOCKED | 原生区间 BCE + 合成 GSD；忠实性与 strict 隔离冲突。 |
| LEVIRDet official | WARN | 仅 Tier 2 初始化诊断，外部 0.15 暴露未知。 |

## 科研结论边界

三种子中 9.16 Original 的 Unseen MAE 均值略低于 PatchMSDNet，但状态组 bootstrap 不能支持显著优于。0.15 是单一公开中间档，不能代表任意连续尺度。LOSO 方向随 held source scale 改变，支持“模块作用依赖尺度位置”，不支持用已见结果重设计正式模型。论文稿已按这些边界措辞。

最终可移交状态、失败原因和外部依赖见 `reports/FINAL_HANDOVER.md` 与 `reports/FINAL_FAIL_BLOCKED.md`。


---

## 文件：`reports/FINAL_FAIL_BLOCKED.md`

# 最终 FAIL / BLOCKED / WARN 清单

冻结日期：2026-11-24

## 未解决的 BLOCKED

| 项目 | 状态 | 原因 | 结果列 |
|---|---|---|---|
| SpatialSR-SREM | BLOCKED | 无足够官方实现、checkpoint 和独立 SREM 训练定义 | 空白 |
| NNA25 | BLOCKED | 无官方实现；SSL/FPN/loss 不可唯一复现；尺度增强隔离风险 | 空白 |
| SatDINO-GSD | BLOCKED | paper-faithful crop 可合成 0.15；发布权重无 GSD head | 空白 |
| QMRNet | BLOCKED | paper-faithful GSD 合成与 strict 0.15 隔离冲突；连续 soft expectation 是额外适配 | 空白 |
| P6 冻结反事实梯度预算 | BLOCKED | 历史设计条件不足，不能把缺失的有效反事实梯度伪装成正式证据 | 不进入主表 |
| 解析几何反演 | NO-GO | 历史可辨识性/Oracle 证据不足以支持确定性反演 | 不实现 |

## 已解决失败（证据保留）

| 失败 | 最小修复 | 最终状态 |
|---|---|---|
| P0 official 对照 CSV 因 sample_id 带/不带类别目录而产生 0 行 | 统一以 basename 配对并新增回归测试 | RESOLVED |
| P1 smoke 首次 CUDA context 初始化顺序错误 | 修正物理 UUID 映射与初始化顺序 | RESOLVED |
| V3 queue 曾把 `CUDA_VISIBLE_DEVICES=0` 映射到物理 GPU1 | 改为稳定 UUID并由当前 PID 反查验证 | RESOLVED；旧现场保留 |
| LISE seed43 manifest 顶层无 seed，冻结后评价被错误拒绝 | 从 config 验 seed并核对 manifest hashes，安全 frozen resume | RESOLVED；未重训 seed43 |
| LISE seed44 首次在旧安全规则下停止且训练器无可靠 optimizer resume | 保留 attempt，从头新 run 训练 | RESOLVED |
| efficiency attempt1 对 9.16 输入定义表述含糊 | 仅修正文案和输入合同后重跑 | RESOLVED；attempt1 保留 |
| LEVIRDet official 首次单击任务受 GPU busy gate 拒绝 | 后续显式共享策略和 UUID Gate；启动后不中断 | RESOLVED |

## WARN / 结论边界

- LEVIRDet official 外部预训练尺度暴露未知，只能作 Tier 2 初始化诊断。
- 公开 Unseen 只有 0.15 一个中间尺度，且其结果已被多次观察；论文必须明确这一限制。
- 9.16 与 PatchMSDNet 的三种子差异没有状态组 bootstrap 显著证据。
- LOSO 仅 seed42 source-development，不等于正式 0.15 test 证明。
- FLOPs/MACs 未用统一可靠 profiler 测得，保持 NOT_MEASURED。
- QMRNet 官方 checkpoint URL 已在代码中确认，但二进制当前可下载性与 SHA-256 待确认。

当前没有未解决的本项目运行时 FAIL；未完成项均是有明确科学或证据原因的 BLOCKED/NO-GO，而不是静默失败。


---

## 文件：`reports/SOURCE_OF_TRUTH_20261119.md`

# ISAR GSD 事实台账

核验时间：2026-11-20 00:58 CST。本文只记录从本地文件和服务器只读检查得到的状态；历史 seed42、11.9 V3、benchmark_extension_v1 和冻结 checkpoint 均未修改。

## 真实来源

- V3 canonical：`/home/lcwt/SSD1/hyj/z/11.9`。
- LISE FIX2 与 LEVIRDet scratch：`/home/lcwt/SSD1/hyj/z/11.8/benchmark_extension_v1`。
- 最终扩展代码和统一评价：`/home/lcwt/SSD1/hyj/z/11.8/benchmark_extension_final` 及其本地只读副本。
- LEVIRDet official：`/home/lcwt/SSD1/hyj/z/11.8/LEVIRDET_OFFICIAL_PRETRAINED_ONECLICK_20261118`。

路径、最后修改时间、关键本地文件哈希及 split 哈希见 `manifests/FILE_INVENTORY.json`。

## 方法状态

| 方法 | 状态 | 身份 |
|---|---|---|
| ResNet18 Regression | COMPLETE | 通用连续回归基线 |
| Regression Tree CNN | COMPLETE | partial inspired adaptation |
| PatchMSDNet | COMPLETE | clean room adaptation |
| LISE FIX2 | COMPLETE | official source PyTorch port |
| LEVIRDet GSD scratch | COMPLETE | 独立 GSD 分支 scratch 条件 |
| 9.16 Original | COMPLETE | Ours |
| LEVIRDet official pretrained | COMPLETE | Tier 2 初始化消融，不计为独立论文方法 |
| SpatialSR SREM | BLOCKED | 无足够官方代码和独立实现证据 |
| NNA25 | BLOCKED | 关键实现不可核验且存在尺度增强风险 |
| SatDINO GSD | BLOCKED | paper faithful crop 与严格 0.15 隔离冲突 |
| QMRNet | OPTIONAL | 默认只审计，不训练 |

Train Mean 仅为 sanity reference。当前可用于主表的外部比较方法为五个，其中真正不同论文来源的方法为四个；official pretrained 仅是 LEVIRDet 的额外初始化条件。

## 当前服务器状态

本轮未发现本项目训练进程。GPU 0 和 GPU 2 空闲，GPU 1 有其他用户高负载任务；未启动训练，也未干预任何进程。下一阶段先完成 P0 审计和 P1 预注册，不因为 GPU 空闲提前训练。


---

## 文件：`reports/PAIRED_STATISTICAL_ANALYSIS.md`

# P1-04 多种子配对统计分析

## 结论边界

六个方法的 seed42/43/44 均真实完成。本报告区分两类不确定性：表中的 mean±std 是三个独立训练种子之间的变异；配对 bootstrap 是在单个种子内以状态组为抽样单位得到的样本层区间。二者不能互相替代，也不将 420/144 张图像当作独立训练重复。

## Unseen 三种子汇总

| 方法 | MAE mean±std (m/px) | RMSE mean±std | Bias mean±std | P90 mean±std | 五档准确率 mean±std |
|---|---:|---:|---:|---:|---:|
| ResNet18 Regression | 0.056159±0.012669 | 0.062841±0.008754 | 0.055554±0.013494 | 0.093046±0.002865 | 18.98%±18.75% |
| Regression Tree CNN adapted | 0.066472±0.009114 | 0.067237±0.008946 | 0.066472±0.009114 | 0.081488±0.006992 | 0.00%±0.00% |
| PatchMSDNet adapted | 0.018230±0.000756 | 0.024595±0.000784 | 0.012884±0.001149 | 0.040014±0.002105 | 73.84%±2.63% |
| LISE 2021 FIX2 | 0.026609±0.003038 | 0.033938±0.001774 | 0.008016±0.002717 | 0.053453±0.002551 | 54.86%±11.47% |
| LEVIRDet-GSD scratch | 0.026134±0.001749 | 0.034446±0.001989 | 0.011638±0.000655 | 0.059909±0.004370 | 63.19%±1.39% |
| 9.16 Original Ours | 0.017688±0.001019 | 0.023879±0.001172 | 0.009755±0.001168 | 0.035363±0.001582 | 77.31%±2.12% |

## Ours 与 PatchMSDNet 配对状态组 bootstrap

差值定义为 `Ours MAE - PatchMSDNet MAE`；负值表示 Ours 的 MAE 更低。每个区间使用 10,000 次有放回状态组抽样。Seen 的同一状态组包含多个 GSD，抽样时整组保留。

| Split | Seed | 图像数 | 状态组数 | MAE 差值 | 95% cluster-bootstrap CI |
|---|---:|---:|---:|---:|---:|
| test_seen | 42 | 420 | 144 | -0.009225 | [-0.010494, -0.007930] |
| test_seen | 43 | 420 | 144 | -0.007657 | [-0.009062, -0.006283] |
| test_seen | 44 | 420 | 144 | -0.007244 | [-0.008901, -0.005600] |
| test_unseen | 42 | 144 | 144 | 0.000283 | [-0.001859, 0.002401] |
| test_unseen | 43 | 144 | 144 | -0.000193 | [-0.002522, 0.002087] |
| test_unseen | 44 | 144 | 144 | -0.001717 | [-0.004189, 0.000635] |

## 解释

Unseen 上三个种子的 Ours-Patch MAE 差值均值为 -0.000543 m/px，种子间标准差为 0.001045 m/px。单种子 cluster-bootstrap 区间反映固定训练实例下的状态组抽样不确定性；三种子标准差反映训练随机性。除非二者共同支持且研究设计允许，不作‘显著优于’表述。seed42 的原始差距 0.000283 m/px 仅是一个种子的观察值。

完整逐种子数值及 Seen/Unseen 汇总见 `tables/MULTISEED_METRICS.csv`。


---

## 文件：`reports/AURA_TG_ERROR_ANALYSIS.md`

# P3-01 Seen 到 Unseen 泛化差距与类别误差分析

本报告只使用已冻结的 canonical 逐样本预测。Seen 有 420 张、覆盖四个源 GSD；Unseen 有 144 张且真值统一为 0.15 m/px。absolute gap 和 ratio 同时受 GSD 组成、样本量和难度影响，只作描述统计，不解释为纯域偏移或因果效应。

## 三种子泛化差距

| 方法 | Seen MAE | Unseen MAE | absolute gap | MAE ratio |
|---|---:|---:|---:|---:|
| ResNet18 Regression | 0.002782±0.000405 | 0.056159±0.012669 | 0.053377±0.012899 | 20.74±7.22 |
| Regression Tree CNN adapted | 0.003067±0.002291 | 0.066472±0.009114 | 0.063405±0.011255 | 35.18±29.41 |
| PatchMSDNet adapted | 0.018430±0.000842 | 0.018230±0.000756 | -0.000200±0.001367 | 0.99±0.07 |
| LISE 2021 FIX2 | 0.007320±0.001112 | 0.026609±0.003038 | 0.019289±0.004141 | 3.73±0.99 |
| LEVIRDet-GSD scratch | 0.009588±0.000421 | 0.026134±0.001749 | 0.016547±0.001644 | 2.73±0.18 |
| 9.16 Original Ours | 0.010388±0.000546 | 0.017688±0.001019 | 0.007299±0.000772 | 1.70±0.08 |

ratio 对 Seen MAE 很小的方法尤其敏感。例如一个方法 Seen 很准但 0.15 偏差明显时，ratio 会非常大；这不等于其跨域劣化由某个单一机制造成。论文主结论应以连续 Unseen MAE/RMSE、Bias、P90 和多种子稳定性为主。

## Aura 与 TG 的 Unseen 差异

| 方法 | Aura n/seed | Aura MAE | Aura Bias | Aura P90 | TG n/seed | TG MAE | TG Bias | TG P90 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ResNet18 Regression | 57 | 0.069955±0.008065 | 0.069700±0.008321 | 0.097609±0.004130 | 87 | 0.047120±0.015970 | 0.046286±0.017185 | 0.085344±0.005559 |
| Regression Tree CNN adapted | 57 | 0.067448±0.010848 | 0.067448±0.010848 | 0.079699±0.015328 | 87 | 0.065833±0.008072 | 0.065833±0.008072 | 0.082569±0.002195 |
| PatchMSDNet adapted | 57 | 0.024198±0.000719 | 0.022281±0.001473 | 0.053454±0.004215 | 87 | 0.014320±0.000961 | 0.006727±0.001726 | 0.030141±0.002285 |
| LISE 2021 FIX2 | 57 | 0.037139±0.000466 | 0.017595±0.003500 | 0.069907±0.004654 | 87 | 0.019710±0.005123 | 0.001741±0.002951 | 0.034877±0.005769 |
| LEVIRDet-GSD scratch | 57 | 0.034014±0.001827 | 0.025003±0.000653 | 0.078629±0.004429 | 87 | 0.020971±0.001730 | 0.002882±0.001430 | 0.040040±0.003682 |
| 9.16 Original Ours | 57 | 0.023418±0.000989 | 0.018474±0.000879 | 0.051828±0.001372 | 87 | 0.013934±0.001050 | 0.004043±0.001399 | 0.027096±0.001713 |

Aura 每个种子 57 张、TG 每个种子 87 张，类别数量不均衡；总 MAE 不是两类 MAE 的简单平均。Bias 的符号用于区分系统性高估和低估，P90 用于观察尾部，类别差异不能直接归因于卫星结构而不控制姿态、时刻与成像条件。

## 0.15 预测分布与源档偏向

| 方法 | Seed | 预测均值 | 标准差 | 最小值 | 最大值 | 最近源档比例 | 最近 0.15 数量 |
|---|---:|---:|---:|---:|---:|---:|---:|
| LEVIRDet-GSD scratch | 42 | 0.161722 | 0.033923 | 0.094719 | 0.249027 | 36.81% | 91/144 |
| LEVIRDet-GSD scratch | 43 | 0.162246 | 0.029756 | 0.096674 | 0.244772 | 35.42% | 93/144 |
| LEVIRDet-GSD scratch | 44 | 0.160945 | 0.033528 | 0.110102 | 0.245222 | 38.19% | 89/144 |
| LISE 2021 FIX2 | 42 | 0.155412 | 0.033747 | 0.095129 | 0.253505 | 45.83% | 78/144 |
| LISE 2021 FIX2 | 43 | 0.157805 | 0.031092 | 0.097233 | 0.249597 | 33.33% | 96/144 |
| LISE 2021 FIX2 | 44 | 0.160833 | 0.033891 | 0.101994 | 0.250585 | 56.25% | 63/144 |
| 9.16 Original Ours | 42 | 0.159844 | 0.021330 | 0.111404 | 0.241921 | 20.83% | 114/144 |
| 9.16 Original Ours | 43 | 0.158545 | 0.023703 | 0.103904 | 0.245702 | 25.00% | 108/144 |
| 9.16 Original Ours | 44 | 0.160877 | 0.020208 | 0.100391 | 0.230612 | 22.22% | 112/144 |
| PatchMSDNet adapted | 42 | 0.161825 | 0.020540 | 0.117613 | 0.224356 | 24.31% | 109/144 |
| PatchMSDNet adapted | 43 | 0.164106 | 0.020840 | 0.121216 | 0.227963 | 29.17% | 102/144 |
| PatchMSDNet adapted | 44 | 0.162721 | 0.021429 | 0.118634 | 0.238768 | 25.00% | 108/144 |
| Regression Tree CNN adapted | 42 | 0.205970 | 0.010324 | 0.200022 | 0.244407 | 100.00% | 0/144 |
| Regression Tree CNN adapted | 43 | 0.222321 | 0.007763 | 0.201903 | 0.243910 | 100.00% | 0/144 |
| Regression Tree CNN adapted | 44 | 0.221126 | 0.011569 | 0.203404 | 0.248013 | 100.00% | 0/144 |
| ResNet18 Regression | 42 | 0.219857 | 0.020140 | 0.180026 | 0.252233 | 100.00% | 0/144 |
| ResNet18 Regression | 43 | 0.203759 | 0.026276 | 0.161767 | 0.247067 | 80.56% | 28/144 |
| ResNet18 Regression | 44 | 0.193047 | 0.035794 | 0.136602 | 0.255134 | 62.50% | 54/144 |

ResNet18 与 Regression Tree 的部分种子显示大量预测更接近 0.10 或 0.20 等源档，seed42 的最近档准确率为 0% 只是其中一个冻结实例。多种子分布证明现象会随训练随机性变化，因此只能写成‘预测向训练源档聚集’，不能武断解释为网络只会记忆。

## 图表解释

`figures/unseen_prediction_distribution_multiseed.png` 展示每种方法 3×144 个冻结预测的箱线分布，并标出真值 0.15 与四个源档；`figures/unseen_error_cdf_multiseed.png` 展示绝对误差经验 CDF。两图将训练种子视为不同模型实例，不把重复图像当作独立训练重复。

## 结论边界

9.16 Original 与 PatchMSDNet 的三种子 Unseen MAE 接近，已有配对 bootstrap 区间不能支持显著优于表述。9.16 的优势更偏向 RMSE、P90/尾部和最近档表现，而不是所有指标上的最低 MAE。任何机制解释都必须结合 P2 消融与统计证据，不能由本报告的冻结预测分布单独推出。


---

## 文件：`reports/COMPUTE_FAIRNESS_AUDIT.md`

# P3-02 计算效率与资源公平性审计

## 结论

六种方法已在同一物理 NVIDIA L40、同一逻辑 batch=1、20 次 warmup 和 100 张 Validation 输入上完成无标签推理计时。计时使用每张图串行 wall time 并在每次输出后 CUDA synchronize；GPU pipeline 包含 CPU→GPU 传输、完整模型前向和最终输出解码。没有启动训练，目标标签未传入模型或用于任何计时/指标计算。

PatchMSDNet adapted 的完整串行链路最快（4.755 ms/image），其参数量约 0.011M；9.16 Original 的完整多任务前向为 10.907 ms/image、约 16.232M 参数。LISE 的模型本身不慢，但五个 299×299 crop 的串行预处理使完整链路达到 35.004 ms/image。不同输入通道、Patch 数和监督信息量必须与时延一起报告，不能只按 backbone 或单 Patch 计时排名。

## 统一协议

- GPU：NVIDIA L40，物理 UUID `GPU-a3f23be1-c5c5-7d92-5e2b-551fced29a38`。
- 逻辑 batch：1 张原图；warmup=20；measurements=100。
- 输入：只取 canonical Validation 图像；不使用标签；不访问测试集。
- GPU pipeline：预处理结果已在 CPU 内存中，计入传输、完整 forward 和后处理。
- Serial end-to-end：逐张重新读取、裁剪/缩放/归一化，再执行 GPU pipeline；文件系统缓存未清空。
- CPU preprocess 与 end-to-end 是两个独立计时阶段，受缓存热度影响，不应相加。
- FLOPs/MACs 未报告：六方法包含自定义 FFT、五 Patch、动态统计和多任务分支，当前没有经验证的统一 profiler；宁可留空也不混用不完整估算。

## 效率结果

| 方法 | 参数量 M | 输入 | Patch/图 | GPU pipeline ms | End-to-end ms | End-to-end img/s | Peak MiB |
|---|---:|---:|---:|---:|---:|---:|---:|
| ResNet18 Regression | 11.171 | 1x1x224x224 | 1 | 2.908 | 5.393 | 185.4 | 60.8 |
| Regression Tree CNN adapted | 42.502 | 1x1x224x224 | 1 | 8.230 | 10.597 | 94.4 | 307.7 |
| PatchMSDNet adapted | 0.011 | 1x1x224x224 | 5 | 1.863 | 4.755 | 210.3 | 106.3 |
| LISE 2021 FIX2 | 3.864 | 5x1x299x299 | 5 | 3.835 | 35.004 | 28.6 | 161.3 |
| LEVIRDet-GSD scratch | 24.260 | 1x5x3x224x224 | 5 | 5.820 | 12.637 | 79.1 | 259.9 |
| 9.16 Original Ours | 16.232 | 1x3x224x224 | 1 | 8.617 | 10.907 | 91.7 | 80.5 |

## 公平性边界

ResNet18 Regression、Regression Tree 和 PatchMSDNet 接收单通道 224×224 图像，其中 PatchMSDNet 在模型内部生成四角加中心共五个 Patch；表中已经按一张原图计时。LISE 显式生成五个单通道 299×299 crop 后分别前向并按冻结的 mean 规则聚合。LEVIRDet 输入五个 RGB 224×224 Patch，完整包含 CNN、FFT、edge、gate 和 attention。9.16 Original 输入 RGB 224×224，计时包含 Backbone、关键点/姿态/类别、多任务与学习式几何头的完整前向，而不是只测 Backbone。

训练监督也不完全相同：9.16 使用 GSD、类别、姿态、关键点和 x-res 辅助监督；外部基线主要使用 GSD/尺度目标。效率表不能被解释为同等训练信息下的纯架构速度比赛。

本次数字适用于该服务器、PyTorch 2.1.0+cu121、L40、逻辑 batch=1 和串行数据读取。它们可以用于同机相对比较，不应直接当作其他硬件或批量部署吞吐量。


---

## 文件：`reports/ORIGINAL_916_ARCHITECTURE_AUDIT.md`

# 9.16 Original（V3 Canonical）真实结构与损失审计

审计日期：2026-11-23  
任务：P2-01（只读代码理解）  
结论：`PASS WITH DOCUMENTED RISKS`。本文只描述 V3 canonical 实际运行路径，不把 Geometry V2、UPGC、P6、P7 或其他历史实验混入 9.16 Original。

## 1. 审计对象与证据边界

V3 实际入口是 `benchmark/train.py`，通过 `benchmark/original_adapter.py` 构建 `PanelGeoGSDModel` 并委托原始 `compute_loss`。canonical seed42 冻结配置见 `p1_seed42_refs/original_916/config.json`，模型参数量为 16,232,377，冻结 checkpoint SHA-256 为 `70dac34674597bfd3e4f55e8db3688cd0bbc9d17a5bf7c44312e09e2b1217c37`。

本地 `9.16/models.py` 与 V3 canonical `11.9/benchmark/original_916/models.py` 的 SHA-256 不同；因此本报告以 **V3 canonical 副本** 为准。canonical `models.py` SHA-256 为 `6292ddc378a80a499a3be5993d83a66ffafce785a2489ca5bdb404c535eab836`。训练包装器快照 `p1_seed42_refs/source_snippets/v3_train.py` SHA-256 为 `dc39e2ace2429a47e9db9dc7cb333bb19a7f8212c4d4c4fb9bfa240afe49a965`。

## 2. 实际冻结配置

| 项目 | 值 |
|---|---:|
| 输入 | 单通道 ISAR 图像，`B×1×224×224` |
| Backbone | ResNet18，`weights=None` |
| epoch / batch | 80 / 32 |
| optimizer | AdamW，lr `1e-4`，weight decay `1e-4` |
| scheduler | cosine |
| `exp_id` / warmup | `p4` / 20 epochs |
| `geo_input_mode` | `full` |
| `final_fusion_mode` | `geo_only` |
| `kp_source` | 默认 `internal` |
| x-resolution heatmap | 启用；`hm_in_final=False` |
| GSD 输出范围 | `[0.025, 0.375]` m/px |
| 类别数 | satellite 2；pose 36；GSD level 5 |
| GSD level 列表 | 0.05、0.10、0.15、0.20、0.25 |
| group sampler | 启用；axis constraint 未启用 |

配置规范化把输出上下界设为五档最小值的 0.5 倍和最大值的 1.5 倍（`v3_train.py:25-33`），因此模型输出上限不是 0.15。

## 3. 真实数据流与张量形状

1. `B×1×224×224` 图像进入无预训练 ResNet18；得到全局特征 `B×512` 和末级特征图约 `B×512×7×7`（`models.py:52-77, 426-434`）。
2. 全局特征分成 `scale_proj` 与 `geo_proj`，均输出 `B×256`（`models.py:256-257, 433-434`）。
3. `scale_proj` 产生连续 `gsd_net: B`、五类 logits `B×5`、四个 ordinal logits `B×4`（`models.py:259-261, 436-439`）。
4. `geo_proj` 产生 satellite logits `B×2` 和 pose logits `B×36`（`models.py:263-264, 441-444`）。
5. 特征图经关键点 heatmap decoder 得到 `B×8×64×64`，soft-argmax 得到内部关键点 `B×8×2`（`models.py:266-267, 290-299`）。
6. 内部关键点按 Aura/TG 面板布局计算 9 维统计量：x/y span、对角线、框面积、置信度样式量、PCA major/minor、`cos(2θ)`、`sin(2θ)`；predicted satellite probabilities 用来混合两种布局（`geometry.py:4-65`）。
7. `geo_input_mode=full` 将图像几何特征 256、satellite probabilities 2、pose probabilities 36、面板统计 9 拼为 `B×303`（`models.py:271, 483-494`）。
8. `geo_gsd_head` 对 303 维条件向量做**学习式 MLP 回归**并 sigmoid 映射到 `[0.025,0.375]`，得到 `gsd_geo: B`。它不是由像素长度和物理尺寸进行解析反演（`models.py:275, 492-494`）。
9. `exp_id=p4` 且 `final_fusion_mode=geo_only` 时，`gsd_final = gsd_geo`，权重固定为 net 0、geo 1、heatmap 0（`models.py:544-563`）。因此“融合”在该冻结配置中不是加权融合，而是只选几何条件回归头。
10. x-resolution heatmap 分支输出 `B×1×64×64` 和 `gsd_hm: B`，但 `hm_in_final=False` 且 `geo_only`，所以它只通过辅助损失参与训练，不直接参与最终推理值（`models.py:301-310, 477-482, 558-563`）。

完整结构图见 `figures/916_actual_architecture.png`。

## 4. 损失、系数与反向传播

所有连续 GSD 损失均在 log-GSD 上用 Smooth L1。`p4` 在 epoch 1–20 与 epoch 21–80 的实际权重如下（代码条件是 `epoch > warmup_epochs`；`train.py:100-118`）。

| 损失 | 目标 | epoch 1–20 | epoch 21–80 | 主要反向路径 |
|---|---|---:|---:|---|
| `loss_final` | `gsd_final` vs GT GSD | 1.0 | 1.0 | geo head、条件特征、Backbone、关键点/sat/pose 概率路径 |
| `loss_net` | `gsd_net` vs GT GSD | 0.5 | 0.5 | scale head、Backbone |
| `loss_geo` | `gsd_geo` vs GT GSD | 0 | 0.05 | 与 final 路径重叠；warmup 后额外监督 |
| satellite CE | GT satellite | 0.2 | 0.2 | sat head、geo feature、Backbone |
| pose CE | GT pose | 0.2 | 0.2 | pose head、geo feature、Backbone |
| keypoint | heatmap MSE + 0.5×coordinate Smooth L1 | 0.2 | 0.2 | keypoint decoder、Backbone |
| ordinal | GT GSD level | 0.1 | 0.1 | ordinal head、scale feature、Backbone |
| five-class CE | GT GSD level | 0.1 | 0.1 | class head、scale feature、Backbone |
| pose adversarial CE | GT pose，经 gradient reversal | 0 | 0.03 | adversarial head；反向抑制 scale feature 中姿态信息 |
| xres heatmap MSE | GT-derived xres heatmap | 0.1 | 0.1 | xres decoder、Backbone |
| `gsd_hm` log Smooth L1 | heatmap 解码值 vs GT GSD | 0.2 | 0.2 | xres decoder、Backbone |
| uncertainty | — | 0 | 0 | p4 不启用 |
| y-invariant / x-scale | — | 0 | 0 | canonical 未开 axis constraint |

`loss_final` 与 warmup 后的 `loss_geo` 在 `geo_only` 下监督同一个数值，后者相当于额外 0.05 权重，而不是独立输出。原始实现见 `train.py:133-260`，V3 adapter 逐项透传见 `original_adapter.py:58-76`。

## 5. GT 依赖与 0.15 泄漏审计

| 模块/信息 | 训练用 GT | 推理是否需要 GT 才能产生 `gsd_final` | 0.15 风险判断 |
|---|---|---|---|
| 连续 GSD | 是，主监督 | 否 | 正常监督；Train/Val 显式禁止 0.15（`dataset.py:19-22`） |
| satellite / pose | 是，辅助 CE | 否；推理用 predicted probabilities | 无测试标签输入 |
| keypoint coordinates/heatmaps | 是，辅助监督 | 否；`kp_source=internal` 使用模型预测关键点 | 无关键点 GT 直接进入 final 几何统计 |
| GT keypoint mask | 训练和 V3 `_predict` 均传入 | **接口中会传入，但只影响 `kp_conf`；`geo_only` final 路径不读取该置信度** | 不改变当前 `gsd_final`，但属实现卫生风险，P2 应增加 mask 不变性测试并在正式推理中停止传入 |
| xres heatmap target | 是；中心来自 GT keypoint，横向 sigma 使用 GT GSD | 否 | 仅训练辅助监督；不把测试 GSD 作为输入 |
| `xres_gsd_ref=0.15` | 固定数值常量 | 解码分支使用，但该分支不进入 final | 是归一化参考常量，不是 0.15 样本或标签；仍应在论文披露 |
| GSD five-class head | 训练用 level label | 不进入 `geo_only` final | 配置含未见类 0.15，但训练中没有该类样本；属于类别头定义不洁净/无正样本，并非测试标签泄漏 |
| Test Seen/Unseen | 否 | 仅冻结后评价 | V3 runner 在冻结后才解锁两测试集 |

关键事实：V3 `_predict` 调用时传入 `gt_keypoints` 和 `gt_kp_mask`（`v3_train.py:131-148`），但 model 默认 `kp_source=internal`；`gt_keypoints` 不被选作 `geo_keypoints`（`models.py:446-471`）。GT mask 仅用于 heatmap confidence（`models.py:290-299`），而 canonical `geo_only` 只读 `gsd_geo`。静态数据流因此支持“当前 final 输出无 GT 关键点依赖”，但 P2-02 前应补充运行时不变性测试，避免未来 fusion mode 改动后结论失效。

## 6. 已确认风险与解释限制

1. **不是解析物理反演。** 所谓 geometry branch 是“预测关键点统计 + predicted 类别/姿态条件 + 图像特征 → MLP GSD”，不能表述为由已知卫星尺寸解析求 GSD。
2. **辅助 GT 很多。** satellite、pose、keypoint、GSD class/ordinal 和 xres target 都在训练中使用 GT；论文必须称多任务辅助监督，不能称仅靠无监督几何。
3. **推理接口携带 GT mask。** 目前不影响 `geo_only` final，但应清理并做数值不变性测试。
4. **0.15 出现在配置和归一化常量。** Train/Val 样本仍被代码硬性禁止包含 0.15；数值常量不是数据泄漏，但会削弱“完全未知数值”的强表述。正确说法是“0.15 样本/标签未参与训练或调参”。
5. **五类 head 含无训练样本的 0.15 类。** 它不进入 final，但其损失仍参与共享 Backbone 训练。应在消融中把连续任务与五类辅助任务的作用分开。
6. **模型类包含很多未启用 fusion heads。** 它们计入总参数量/checkpoint，但 `geo_only` 下部分参数不在 final 或 loss 路径上，不能把“总参数量”直接理解为全部有效容量。

## 7. 与历史方法的边界

- **9.16 Original / V3 canonical：** 本报告描述的 ResNet18 + 多任务辅助监督 + learned panel-statistics conditional regressor，最终 `geo_only`。
- **Geometry V2、UPGC、P6、P7：** 历史或研究中辅助方案，不属于该 frozen architecture，不得用于解释 9.16 主表结果。
- SiConv、SESN、DISCO 等迁移 Backbone：不属于 canonical 9.16，也不属于本次独立论文横向对比主表。

## 8. P2-01 结论与下一步

P2-01 验收项已满足：真实结构、参数/张量形状、损失权重、反向路径、GT 依赖和泄漏边界均已映射，并区分了学习式几何回归与解析反演。

下一步 P2-02 只能先预注册受控消融，暂不训练。优先增加两个不改变论文结论的安全检查：

1. 冻结 checkpoint 下对 `gt_keypoints`/`gt_kp_mask` 做置零、置乱和不传入三组推理，要求 `gsd_final` 数值完全不变；
2. 记录各分支实际获得梯度的参数量，区分总参数量与 canonical 有效训练参数量。

## 9. 运行时补充验证（2026-11-23）

上述两个安全检查已在 frozen seed42 checkpoint 上执行，均未访问测试集：

- `evidence/ORIGINAL_916_GT_INVARIANCE.json`：对 Val 前 32 个样本，分别省略 GT keypoint/mask、全零、反序置乱，三种情况下 `gsd_final` 相对 baseline 的最大绝对差均为 **0.0**。这验证了 canonical `kp_source=internal + geo_only` 下 final 输出不依赖这些 GT 接口参数；结论不外推到其他 fusion mode。
- `evidence/ORIGINAL_916_ACTIVE_GRADIENTS.json`：epoch 21 loss schedule 的单个 Train batch 前向/反向（无 optimizer step）PASS。总参数 16,232,377；有有限非零梯度的参数 15,557,278（117/153 个 parameter tensors）。675,099 个参数不在 canonical 当前 loss 路径，主要属于 coord keypoint head、scale_x、未选 fusion heads 和 uncertainty heads。因此论文应同时报告总参数和 gradient-active 参数，不能暗示所有参数都参与该配置训练。


---

## 文件：`reports/LOSO_DEVELOPMENT_RESULTS.md`

# Source-GSD LOSO 开发结果

状态：`COMPLETE`  
日期：2026-11-24

本文件不包含正式 0.15 test_unseen 结果，也不把已有 test 结果用于结构选择。

## Split Gate

| split_id | held GSD | 类型 | split audit | 开发训练 | fold 指标 |
|---|---:|---|---|---|---|
| `source_loso_hold_0p05` | 0.05 | extrapolation | PASS | COMPLETE（seed42，6 arms） | COMPLETE |
| `source_loso_hold_0p10` | 0.10 | interpolation | PASS | COMPLETE（seed42，6 arms） | COMPLETE |
| `source_loso_hold_0p20` | 0.20 | interpolation | PASS | COMPLETE（seed42，6 arms） | COMPLETE |
| `source_loso_hold_0p25` | 0.25 | extrapolation | PASS | COMPLETE（seed42，6 arms） | COMPLETE |

审计证据：`reports/P2_SOURCE_GSD_LOSO_AUDIT.json`。四折 optimization 数据均不含 held GSD，optimization Train 与 held-out development 的状态组交集均为 0，且生成过程未访问任何 test split。

## Seed42 interpolation 指标

| arm | hold 0.10 MAE | hold 0.10 Acc | hold 0.20 MAE | hold 0.20 Acc |
|---|---:|---:|---:|---:|
| Full canonical | 0.020621 | 62.04% | 0.032682 | 37.33% |
| Pure image-only | 0.023092 | 57.41% | 0.030333 | 41.33% |
| No keypoint auxiliary | 0.020691 | 62.04% | 0.029595 | 41.33% |
| No panel statistics | 0.022642 | 56.48% | 0.030031 | 40.00% |
| No satellite/pose condition | 0.019669 | 68.52% | 0.031145 | 36.00% |
| No xres auxiliary | 0.020287 | 65.74% | 0.030504 | 37.33% |

完整指标见 `tables/LOSO_DEVELOPMENT_METRICS.csv`；同状态配对结果见 `tables/LOSO_PAIRED_COMPARISONS.csv`。

## 配对统计与解释

差值定义为 `ablation MAE - full MAE`；负数表示消融 arm 的 MAE 更低。每折按状态组配对 bootstrap 10,000 次，并对同折五项比较做 Holm 校正。

- hold 0.10：Pure image-only 比 full 差 `+0.002471 m/px`，95% CI `[+0.000924,+0.004026]`，Holm-adjusted p=`0.0070`。这支持“完全移除 predicted satellite/pose/panel 条件会损害 0.10 源尺度插值”的有限结论。
- hold 0.10：No panel statistics 的差值 `+0.002021`，原始 CI 不跨 0，但 Holm-adjusted p=`0.0640`，未达到校正后阈值。其余三项 CI 跨 0。
- hold 0.20：所有消融的点估计 MAE 都低于 full（差值约 `-0.001537` 至 `-0.003087`），但五项 Holm-adjusted p 均 ≥`0.1990`；没有校正后的稳定差异证据。
- 两个 interpolation folds 的方向并不一致，且当前只有 seed42。因此不能宣称关键点、面板统计、类别/姿态条件或 xres 辅助中的任一单项在所有源尺度上稳定提升。

这些结果只属于 source-GSD development，不得写成正式 0.15 Unseen 性能。

## Seed42 boundary extrapolation 指标

| arm | hold 0.05 MAE | hold 0.05 Acc | hold 0.25 MAE | hold 0.25 Acc |
|---|---:|---:|---:|---:|
| Full canonical | 0.043218 | 0.00% | 0.042122 | 0.00% |
| Pure image-only | 0.035828 | 11.01% | 0.044474 | 0.00% |
| No keypoint auxiliary | 0.043612 | 0.00% | 0.040536 | 0.00% |
| No panel statistics | 0.040833 | 0.92% | 0.042526 | 0.00% |
| No satellite/pose condition | 0.038621 | 5.50% | 0.035264 | 6.98% |
| No xres auxiliary | 0.045075 | 0.92% | 0.038504 | 0.00% |

边界折必须与 interpolation 分开解释：

- Full canonical 在两个边界折的最近五档准确率均为 0%，说明该训练协议对源尺度范围外推本身很弱；不能把边界数字与 0.10/0.20 插值折平均成一个“总体 LOSO 分数”。
- No satellite/pose condition 在 0.05 和 0.25 的 MAE 均低于 full：差值分别为 `-0.004597`（CI `[-0.005712,-0.003479]`）和 `-0.006858`（CI `[-0.008841,-0.004760]`），两折 Holm p 均接近 0。这提示 predicted class/pose condition 可能强化了源域相关性、损害边界外推；它是开发假设，不是正式 0.15 结论。
- Pure image-only 在 0.05 明显优于 full（`-0.007391`，CI 全负），但在 0.25 明显差于 full（`+0.002352`，Holm p=`0.0078`），再次证明方向依赖于所留尺度。
- No xres auxiliary 在 0.05 更差（`+0.001857`），在 0.25 更好（`-0.003618`），方向相反；不能称 xres 辅助稳定有益或稳定有害。
- 关键点辅助和面板统计也没有跨四折一致方向。结合只有 seed42，本阶段结论是“机制贡献高度依赖尺度位置”，而不是选出一个新模型替换 canonical。

## 证据

- 12/12 run 均有 FROZEN_MANIFEST、DEV_EVAL_UNLOCK、RUN_COMPLETE 和逐样本预测。
- 全部 24 run 轻量归档：`imports/p2_loso_all_light_20261124.tar.gz`，SHA-256 `81971d4c0f1ebc98a0594899b14e7f8d265bd5b6efdeb28b231797610d0cc6fa`。
- 聚合审计：`reports/LOSO_AGGREGATION_AUDIT.json`，24 runs / 4 folds / 6 arms，明确 `test_data_accessed=false`。


---

## 文件：`reports/GEOMETRY_EVIDENCE_BOUNDARY.md`

# P2-04 几何与尺度约束证据边界审计

审计日期：2026-11-24  
性质：历史证据只读复核；本阶段未启动训练、未重新打开正式 0.15 测试集，也未修改 V3 Canonical/Ours。

## 1. 结论先行

当前证据只支持以下有限结论：

1. **P6 的学习式几何辅助头可能改善共享表示，但不是解析物理反演。** 历史三种子已见尺度 Val 上，P6 相对 P2 的 MAE 有改善；但关键点误差没有同步改善，`geo_only` 也弱于 `net_only`，因此不能把收益归因于“物理尺寸被正确反演”。
2. **P7 的横向等变约束存在明确的局部梯度冲突，且最终验收失败。** P7 相对 P6 的 Val MAE 仅改善 0.374%，RMSE 恶化 1.875%，关键点像素误差恶化 13.254%，PCK@0.05 下降 34.363%。这些是历史 Val 结果，不是正式 Unseen 0.15 结果。
3. **UPGC/Geometry V2 证明了“理想且可观测样本上结构先验有信息”，但不具备部署条件。** 合成可观测率 69.51%、可观测样本 MAE 0.0280，均未过门槛；严格分组库外 GT 关键点 Oracle 仅覆盖 62.07%，且存在约 16%–20% 系统性低估。预测关键点误差远高于解析反演约 2 px 的可用区间。
4. **当前 P2 source-GSD LOSO 也没有支持稳定的单模块因果结论。** Full 在边界折 0.05/0.25 的 MAE 为 0.043218/0.042122、五档准确率均为 0%；消融方向随折变化。它只能作为 seed42 开发诊断，不能外推到正式 0.15。

因此，本阶段的总体判定是：

- 学习式几何辅助：`CONDITIONAL`，可保留为 Ours 的历史组成，但不得写成已验证物理反演。
- P7 横纵等变正则：`FAIL`，不进入当前 Ours；如重启研究，必须拆分 X/Y、重新限定权重并只在开发折验证。
- UPGC/Geometry V2 确定性解析反演：`NO-GO`。
- P6 冻结 checkpoint 的反事实梯度预算：`BLOCKED`，缺少当时完整 canonical 模块、数据与 checkpoint，不允许用随机权重补造。
- 正式 0.15 提升：`未建立证据`。

## 2. 协议是否可直接比较

| 证据 | 数据/用途 | 与当前 V3 Canonical 同协议 | 能否证明正式 0.15 提升 |
|---|---|---:|---:|
| 历史 P2/P6 | 335 张已见 GSD Val；三种子 | 否；旧模型/训练与选择链 | 否 |
| 历史 P7 | Train 配对正则 + 已见 GSD Val；三种子 | 否；P6 增量研究臂 | 否 |
| 32-batch 梯度诊断 | 固定 Train batches；seeds 42/43/44 | 否；机制诊断，不是性能评价 | 否 |
| UPGC/Geometry V2 | TG、GT/预测关键点、解析 Oracle；旧/严格分组协议 | 否；Oracle 与诊断性求解器 | 否 |
| 当前 P2 LOSO | 四个源 GSD 留一开发折；seed42 | 接近当前实现，但不是正式 Train/Val/Test 协议 | 否 |
| V3 Canonical 正式结果 | 严格 group-disjoint；冻结后 Seen/0.15 Unseen | 是 | 是，但只适用于已冻结方法 |

历史材料中出现的 `test_unseen` 数字属于 2026-11-02 前的旧协议/Oracle 归档；本次没有重新运行或借其选择当前方法。旧协议曾存在大量 `class+pose+time` 状态组重叠，因此不能与 V3 正式表混列。

## 3. 数学假设及适用条件

| 假设 | 数学形式/含义 | 必须满足的条件 | 已知失效风险 | 判定 |
|---|---|---|---|---|
| 横向尺度等变 | 同状态异 GSD 样本中，中心相对坐标近似满足 `g_i x_ik ≈ g_j x_jk` | 同一物理点；姿态/时刻与可见性一致；坐标中心与缩放定义一致；成像变化主要是横向比例变化 | 遮挡、散射中心漂移、关键点语义不一致、插值/裁剪、非理想 ISAR 成像 | `CONDITIONAL` |
| 纵向不变 | `y_ik ≈ y_jk` | 数据生成只改变横向 GSD，纵向 GSD、中心和成像几何不变 | 纵向重采样、配准误差、姿态或中心变化；它是数据规律而非一般物理定律 | `CONDITIONAL` |
| 面板统计对应物理边 | 关键点跨度/PCA/包围框能代表固定卫星结构 | 卫星身份正确；关键点点序与物理部件一致；同一边在不同姿态可见 | 语义审计未完成；不同散射中心不一定对应面板角点 | `BLOCKED` |
| 固定尺寸解析反演 | 已知面板 7 m×3 m、距离向 GSD 与投影模型后，可反解横向 GSD | 尺寸和点语义已审计；投影/坐标标定正确；问题可观测；关键点误差约不超过 2 px | 当前语义未审查、覆盖率低、系统性低估、预测关键点约 20–40 px | `NO-GO` |

P7 使用的 `r_x=(g_i*x_ik-g_j*x_jk)/0.10`、`r_y=y_ik-y_jk` 只约束网络预测关键点的一致性；真实关键点仅用于可见性 mask。它不估计绝对物理尺寸，也不等价于 UPGC 反演。

## 4. P6/P7 历史结果与梯度证据

### 4.1 P6 的真实含义

源码审计表明，P6 的 `gsd_geo` 是从图像特征、卫星/姿态概率和 9 维关键点统计组成的条件向量经 MLP 回归；`geo_input_mode=full` 仍保留直接图像特征。它没有调用 UPGC 的解析求解器。历史 P2→P6 已见 Val 平均 MAE 从 0.004976 降至 0.004590（约 7.75%），但关键点像素误差约 33.43→33.66 px，未改善。因此最稳妥的表述是“几何统计辅助监督可能正则化共享表征”。

### 4.2 P7 的性能验收

三种子历史 Val 复算：

| 指标 | P6 | P7 | P7-P6/相对变化 |
|---|---:|---:|---:|
| GSD MAE | 0.00459034 | 0.00457318 | -0.374% |
| GSD RMSE | 0.00966114 | 0.00984226 | +1.875% |
| 最近档准确率 | 0.963184 | 0.964179 | +0.103% |
| 关键点像素误差 | 33.6561 | 38.1170 | +13.254% |
| PCK@0.05 | 0.423541 | 0.278001 | -34.363% |

P7 不能因极小 MAE 改善而通过：尾部误差和关键点质量明显恶化。历史原始 P7 predictions/checkpoint 不完整，Bias、Median、P90 与独立重评仍为 `BLOCKED`。

### 4.3 32-batch 梯度诊断

该诊断在 L40、固定 32 个 Train batches、seeds 42/43/44 上完成，未读取 Val/Test。

- `equiv_x` 与关键点监督在 Backbone 上的余弦均值约 -0.11335，负方向比例约 63.54%。
- 在 Keypoint Head 上余弦均值约 -0.08940，负方向比例约 69.79%。
- X/Y 两约束彼此为正对齐：Backbone 约 0.15009，Keypoint Head 约 0.12823。
- Y 与关键点监督较弱且跨种子不稳定：Backbone 约 -0.00314，Keypoint Head 约 -0.06208；单种子甚至改变符号。
- `equiv_x/y` 确实向 Backbone 与 Keypoint Head 传播非零有限梯度；Geometry/Scale path 的 0 或 NA 是结构路径不相连，不可解释为“无冲突”或“无影响”。

负余弦仅说明局部优化方向冲突，不单独证明性能必然下降；但与 P7 的关键点退化共同构成停止联合约束的充分工程证据。缺少真实 P6 frozen checkpoint 的反事实梯度预算，因此不能批准 5%/10%/20% 权重或新的 lambda。

## 5. UPGC/Geometry V2 证据边界

UPGC Phase 1 不训练网络，而用 TG 两组四角点、7 m×3 m 尺寸、距离向 GSD=0.05 和各向异性投影网格搜索横向 GSD。

- 合成扫描 11,340 个条件：可观测率 69.51%（门槛 80%）、可观测 MAE 0.0280（门槛 0.020）；条件数 P95=18.84、多峰率 1.98% 虽通过，但不足以抵消前两项失败。
- 噪声 0/1/2/4/8/16/32 px 时，可观测率约 88.40/84.57/81.05/74.07/63.89/54.07/40.56%；2 px 后误差快速恶化。
- 现有关键点误差约为严格/旧库内 20.56 px、库外 40.20 px，远超解析反演工作区间。
- 严格 group-disjoint 的 GT Oracle：Seen 覆盖 60.83%、MAE 0.01711；旧归档中的 Unseen 覆盖 62.07%、MAE 0.02702。共同有效样本上优于简单反跨度基线，但不能隐去 38% 左右拒识样本。
- Oracle 几乎总是低估，预测约为真值的 80%–84%。在关键点语义清单仍未完成前，不能把比例直接拟合为“物理校准”。

故 Geometry V2 只能作为“可观测性感知的条件专家”研究依据，不能替代当前 Ours，也不能把 GT Oracle 写成可部署模型成绩。

## 6. 当前 P2 LOSO 对上述假设的补充

四个源 GSD 留一折都只使用 Train/Val 来源，未用 0.15/Test。Full 在 0.05/0.25 两个外推边界折均完全错档；去卫星/姿态条件在两折都降低 MAE，但纯图像、面板统计、关键点辅助和 xres 的方向不一致。由于只有 seed42、折间样本量不同且边界任务本身很难，该结果只提示“条件分支可能学习源尺度相关捷径”，不能据此删改 canonical。

## 7. 是否需要额外实验

本阶段不需要为了完成论文主表而新增训练；当前 Ours 保持冻结。若将几何机制作为下一篇方法研究，优先级如下：

1. **P0（必须先做，纯审计）：** 完成 TG 关键点物理语义、点序、左右翼与 7 m×3 m 对应关系的人工清单；未完成前解析反演保持 No-Go。
2. **P1（开发集单因素）：** 在 source-GSD folds 上把 X-only、Y-only、XY-low 分开，预注册梯度预算与停止门槛；不得使用 0.15 选权重。
3. **P1（稳定性）：** 若单因素通过，至少 seeds 42/43/44，报告状态组配对差、覆盖率与关键点质量，不只看 MAE。
4. **P2（物理专家）：** 只在语义与可观测性通过后研究带拒识的条件专家；校准仅在训练开发数据拟合，正式测试只评一次。
5. **禁止项：** 不用随机权重冒充 P6 反事实结果；不把旧 Val、旧重叠协议或 GT Oracle 写成正式 0.15 改善；不因本审计修改 V3 Canonical/Ours。

## 8. 证据来源

- 历史诊断：`_codex_pretraining_diagnostics_20261109/11.8_Codex_Pretraining_Diagnostics/results/codex_pretrain_diagnostics_20261109_165933/`
- P7 设计：同包 `reference/README_P7.md`、`BASELINE_FACTS.md`、`11.8_Source_Audit_Research_Conclusions.md`
- UPGC：`ISAR_GSD_GPT_HANDOFF_20261102/current_phase1_results/upgc_phase1_seed42/` 及 `context/GPT_CONTINUATION_CONTEXT_20261102.md`
- 当前 V3 架构：`reports/ORIGINAL_916_ARCHITECTURE_AUDIT.md`
- 当前 LOSO：`tables/LOSO_DEVELOPMENT_METRICS.csv`、`tables/LOSO_PAIRED_COMPARISONS.csv`、`reports/LOSO_AGGREGATION_AUDIT.json`

以上证据分层使用：历史结果用于界定机制和风险，当前 LOSO 用于开发诊断，只有 V3 冻结协议的正式结果可进入论文主表。


---

## 文件：`reports/METHOD_PROVENANCE_MATRIX.md`

# 方法来源与身份矩阵

## 正式数量口径

论文主表采用五个外部比较方法加 9.16 Original。五个外部方法中，ResNet18 是通用架构基线；Regression Tree、PatchMSDNet、LISE 和 LEVIRDet 来自四篇不同论文。Train Mean 只作 sanity reference。LEVIRDet official 与 scratch 是同一方法的不同初始化条件，不能重复计算为第六种方法或第五篇论文。

| 方法 | 年份 | 来源与复现等级 | 初始化 | 协议资格 | 状态 | 论文定位 |
|---|---:|---|---|---|---|---|
| ResNet18 Regression | 2016 | 通用直接回归项目基线 | 冻结项目配置 | strict | COMPLETE | 外部比较 |
| Regression Tree CNN | 2019 | partial paper inspired adaptation | scratch adaptation | strict with qualification | COMPLETE | 外部比较，必须标 adapted |
| PatchMSDNet | 2026 | clean room ISAR adaptation | scratch adaptation | strict with qualification | COMPLETE | 外部比较，必须标 clean room |
| LISE FIX2 | 2021 | official source PyTorch port，含已记录数值稳定修复 | scratch ISAR | strict with qualification | COMPLETE | 外部比较，必须标 FIX2/port |
| LEVIRDet GSD scratch | 2026 | independent GSD branch adaptation | 全模型随机初始化 | strict with qualification | COMPLETE | 外部比较，必须标 scratch |
| 9.16 Original | — | canonical Ours | 冻结配置 | strict | COMPLETE | 本文方法 |
| Train Mean | — | deterministic sanity | 无 | sanity only | COMPLETE | 不计方法数 |
| LEVIRDet official | 2026 | 同一 ISAR 分支，官方权重初始化 | 346/346 strict load | Tier 2，外部暴露未知 | COMPLETE | 初始化消融，不计方法数 |
| SiConv / SESN | 待确认 | historical backbone transfer | historical | supplement only | OPTIONAL | 迁移实验，不计独立复现 |
| SpatialSR SREM | 2026 | 官方实现细节不足 | unverified | blocked | BLOCKED | 审计附录，指标空白 |
| NNA25 | 2025 | 无官方实现，尺度增强风险 | unverified | blocked | BLOCKED | 审计附录，指标空白 |
| SatDINO GSD | 2025 | 源码可查但 paper faithful crop 破坏 0.15 隔离；发布权重无 GSD head | incomplete release | blocked strict | BLOCKED | 审计附录，指标空白 |
| QMRNet | 2023 | 官方 iquaflow 可审计；原生为 GSD 区间分类，paper-faithful 尺度合成与 strict 0.15 隔离冲突 | official checkpoint URL advertised，binary unverified | blocked | BLOCKED | 审计附录，指标空白 |

## BLOCKED 证据

- `reports/SPATIALSR_METHOD_GATE.md`，SHA-256 `094ada5aa42d189393cacbfe0da3d4e39f057ced7e6ea1f7680554dd8d3fd2e8`。
- `reports/NNA25_METHOD_GATE.md`，SHA-256 `08e214767d33e463742718f3aa6700ce83f2ca49b4c129906f02de961cee5672`。
- `reports/SATDINO_METHOD_GATE.md`，SHA-256 `ccb14257d0f6a81ae5cbc5ef51aaf18dd214d7fcd25c9ae2f9e04804d51be798`。
- `reports/QMRNET_METHOD_GATE.md`，SHA-256 见 `PROGRESS.md` 最新 P4-01 记录。

除非出现新的官方源码、可核实权重或完整公式并重新通过数据隔离门，上述 BLOCKED 状态不改变，结果列保持空白。QMRNet 已有官方源码，但其阻塞原因是方法忠实性与 strict 0.15 隔离不可同时满足；只有用户明确授权 protocol-modified adaptation 并重新预注册后才可重新 Gate。


---

## 文件：`reports/QMRNET_METHOD_GATE.md`

# QMRNet 方法门审计

审计日期：2026-11-24（Asia/Shanghai）  
方法：Berga et al., *QMRNet: Quality Metric Regression for EO Image Quality Assessment and Super-Resolution*, Remote Sensing 15(9), 2451, 2023。DOI: <https://doi.org/10.3390/rs15092451>

```text
PAPER_IDENTITY: PASS
OFFICIAL_CODE_AND_LICENSE: PASS
INDEPENDENT_ARCHITECTURE: PASS
NATIVE_CONTINUOUS_REGRESSION: FAIL
STRICT_0.15_ISOLATION_WITH_PAPER_FIDELITY: FAIL
UNIFIED_M/PX_EVALUATION: CONDITIONAL
FINAL_STATUS: BLOCKED
TRAINING_AUTHORIZED: NO
```

## 结论

QMRNet 是一篇独立论文，也有作者维护的 iquaflow 官方实现，因此方法身份和可审计性优于没有源码的候选方法。但是，论文 GSD 分支的核心不是原生连续回归，而是把合成的 GSD 区间作为类别，用 ResNet18 和 BCE 学习区间概率。官方 GSD 配置以 0.30 m/px 图像为基础，通过 10 个缩放因子生成 0.30–0.60 m/px 的连续区间监督。

这与本项目 strict 0.15 未见协议存在不可同时满足的冲突：若忠实保留尺度合成机制，把四个 source GSD 图像继续缩放，会产生新的连续 GSD 标签，无法保证 0.15 或其邻域未被合成；若完全禁用尺度合成、只保留 0.05/0.10/0.20/0.25 四个真实档位，则改变了论文的核心训练机制，只能称为 protocol-modified adaptation，不能称为忠实复现。连续软期望解码同样是额外适配，不是官方原生输出。

因此 QMRNet 当前不能作为第五篇“忠实且 strict”独立论文基线进入正式主表，也不启动训练。只有用户明确接受“协议改造版 QMRNet”，并重新预注册其身份与双解码报告方式后，才可作为带限定语的第五篇来源论文 adaptation；它仍不得被表述为 paper-faithful reproduction。

## 原论文与官方代码来源

- 论文：<https://www.mdpi.com/2072-4292/15/9/2451>；arXiv：<https://arxiv.org/abs/2210.06618>。
- 官方仓库：<https://github.com/satellogic/iquaflow>。
- 本次固定审计 commit：`a0972dbc4997c2c3c3f5e0c84d88d946aafa354d`。
- 仓库许可证：MIT；`LICENSE` blob SHA `24c8f276ee8aa5af3ece2499071afc441a80ed13`。
- 训练入口：`iquaflow/quality_metrics/script_run_gsd.sh`；blob SHA `7193dafba36b6bbfcd77181a4570452883d741eb`。
- 主训练器：`iquaflow/quality_metrics/regressor.py`；blob SHA `359f88ad2abf19a96be9df4cfbde9c82843c892f`。
- GSD modifier：`iquaflow/datasets/modifier_gsd.py`；blob SHA `2b1e110c790e2d7c383c482b3a5c8e85ab8bc6bf`。
- 网络工具：`iquaflow/quality_metrics/tools.py`；blob SHA `3ebd83f650e3b50d745fdbdb1ef9714ddd27ea81`。
- 部署封装：`iquaflow/quality_metrics/gsd_metrics.py`；blob SHA `0a4587215c159b1f587fa8ac68782580d3870120`。
- 官方默认 1024 配置 blob SHA `88c0bed61bb5d333bfef34af5a3a4ba7cd9f835a`。

仓库当前仍公开，并在 `GSDMetrics` 中列出 1024/512/256/128/64 五组官方 checkpoint URL。此次审计确认了官方代码中 URL 的存在，但执行环境不能直接读取二进制 S3 文件，因此 checkpoint 的当前网络可下载性、文件大小和 SHA-256 为“待确认”；没有把未下载权重当作已验证实验资产。

## 可确认的原始方法

| 项目 | 官方定义 |
|---|---|
| 输入 | EO 图像；按配置抽取多个固定大小 crop，尺寸不足时对称/循环式填充 |
| Backbone | torchvision ResNet18；默认 `pretrained=True`，最后全连接层替换为区间数输出 |
| 输出 | 每个质量参数的区间 logits；GSD 默认单 head、10 个区间 |
| 标签 | 每个合成 modifier 对应一个区间；训练时以 `bisect_right` 映射为 one-hot 区间目标 |
| 损失 | `BCELoss`；模型 logits 先 sigmoid 后与 one-hot 目标计算 BCE |
| 优化 | SGD；默认最佳 1024 GSD 配置为 200 epochs、batch 8、lr 0.001、momentum 0.9、weight decay 1e-5 |
| 合成监督 | `DSModifier_gsd` 先按 `1/scale` resize，再恢复原尺寸；标签为 `resol × scale` |
| 官方区间 | 最佳配置 `resol=0.3`、`scale=linspace(1.0,2.0,10)`，即 0.30–0.60 m/px 十档 |
| crop | 最佳 1024 配置每图 10 crops；其他官方配置随输入尺寸使用 20/50/100/200 crops |
| 模型选择 | 验证损失与 F-score共同约束；代码含 patience-based LR 调整/早停 |
| 论文指标 | medR、R@K、Accuracy@K 等有序区间/检索指标，不是本项目的连续 MAE/RMSE 原生协议 |

官方部署解码对每个 crop 取最大 logit 所在区间值，再对各 crop 的离散区间值求均值。它可能因 crop 平均而得到区间之间的数，但并不是对概率分布做连续期望，也不是直接回归一个 m/px 标量。`soft2hard` 的阈值多标签输出用于分类评价；正式适配时不能把它误写成连续回归头。

## strict 0.15 隔离审计

1. 官方方法依赖尺度 modifier 生成多区间监督，而不是只使用原始图像的既有 GSD 标签。
2. 对本项目 source 图像沿连续比例缩放会生成新的物理 GSD；只要缩放范围跨过 0.15，就会直接生成或逼近目标测试尺度。
3. 过滤恰好等于 0.15 仍不足够，因为测试目标已经被多次观察，按它设计排除带会产生后验协议偏置。
4. 使用官方外部 GSD checkpoint还存在外部数据尺度暴露不可排除问题，因此最多属于 Tier 2 初始化诊断，不能作为 strict scratch 主表条件。
5. 完全关闭 modifier 可保持隔离，但这使十区间合成任务退化为四个 source 档分类，属于明确的方法改造。

## Gate A–F

| Gate | 状态 | 证据与判断 |
|---|---|---|
| A 论文身份与相关性 | PASS | 独立 QMRNet 论文，直接包含 EO GSD quality metric。 |
| B 官方实现与许可证 | PASS | iquaflow 官方仓库、MIT 许可证、训练器、配置与部署封装均可审计。 |
| C 忠实结构/损失/训练 | PASS（原域） | ResNet18、区间 one-hot、BCE、SGD、crop 和尺度 modifier 可从代码唯一确定。 |
| D strict 0.15 数据隔离 | FAIL | paper-faithful 连续尺度合成无法保证不生成 0.15/邻域；禁用合成会改变核心机制。 |
| E 独立连续 m/px 输出 | CONDITIONAL | 官方仅为区间分类加 crop 均值；soft weighted expectation 是额外适配，必须单列。 |
| F 独立训练/无 9.16 复用 | PASS（计划层面） | 可独立使用 ResNet18，不需要也不允许接入 9.16 backbone、关键点、姿态或几何分支。 |

按任务书“任一关键 Gate 不通过即 BLOCKED”的规则，最终状态为 **BLOCKED**。该判定完全基于方法与协议，不使用 Seen/Unseen 测试成绩决定去留。

## 未决风险

- 官方 checkpoint 二进制当前可下载性与哈希：待确认。
- 原论文外部训练数据是否覆盖与本项目 0.15 等效的目标尺度：无法排除。
- 若仅四档训练，BCE one-hot 与有序连续 GSD 的归纳偏置是否合理：待开发集验证，但不得用 0.15 决定。
- 官方 argmax-crop-mean 与软期望两个解码器的公平比较必须在训练前固定，不能按测试结果选择。


---

## 文件：`reports/P4_BLOCKED_METHODS_RECHECK.md`

# P4-02 BLOCKED 方法新证据复核

复核日期：2026-11-24（Asia/Shanghai）  
范围：SpatialSR-SREM、NNA25、SatDINO-GSD  
结论：三者均保持 `BLOCKED`；没有启动训练，也没有填入任何指标。

## 复核原则

本轮只接受作者/论文官方页面、官方仓库和官方模型页作为改变 Gate 的证据。论文聚合站、第三方复现、搜索摘要和 CatalyzeX Request Code 不足以把 BLOCKED 改为可训练。检索不存在不能证明未来不会发布代码，因此结论限定为“截至本次复核未发现足以改变 Gate 的新官方证据”。

## SpatialSR-SREM

- arXiv 官方记录仍为 `2611.13046v1`，提交时间 2026-11-09；页面没有明确作者代码仓库链接。
- GitHub 对精确 arXiv ID、完整标题、`SpatialSR` + `SREM` 的检索只返回论文索引/聚合记录，没有作者官方实现仓库。
- 未发现官方 SREM checkpoint、独立训练入口、完整层定义、loss 或尺度采样代码。
- 原 Gate B/D/F 的缺口没有消失，状态保持 `BLOCKED`。

官方记录：<https://arxiv.org/abs/2611.13046>

## NNA25

- Math-Net 官方条目仍只给论文书目信息与摘要；摘要再次确认 ResNet18、relative loss、SSL/FPN 和为扩展 GSD 范围而使用的 scaling augmentations。