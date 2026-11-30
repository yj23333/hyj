# zongshu 工作区完整交接上下文

> 更新时间：2026-11-08（Asia/Shanghai）  
> 工作区：`C:\Users\11236\Desktop\zongshu`  
> 主要服务器根目录：`/home/lcwt/SSD1/hyj/z/`  
> 信息来源：旧聊天“zongshu 项目旧主线”的52页历史、当前项目文件、CSV/JSON结果、README、周报和交接包。无法从现存文件确认的内容均标为“待确认”。

## 0. 给下一位 AI 的最短说明

这个目录不是一个单一、整洁的代码仓库，而是卫星 ISAR 研究的长期工作区，混合了开发代码、实验结果、论文资料、部署压缩包、交接副本和核验解压目录。最重要的研究主线是：**从 Aura/TG 卫星 ISAR 图像估计横向 GSD，重点泛化到训练未见的 GSD=0.15，并把尺度等变特征、关键点几何、物理先验、多时刻和泛化训练方法结合起来。**

当前最值得继续的路线不是再添加一个新 Backbone，而是：

```text
严格 group-disjoint 协议
  → 完整 SiConv 多任务几何模型公平基线
  → BMC 与 PCGrad 的同协议迁移
  → UPGC Phase 1.1 语义/比例/风险覆盖率审计
  → 可拒识的物理专家 + SiConv 主专家
  → 最优方案三随机种子正式验证
```

建议新 AI 先读：

1. 本文件；
2. `ISAR_GSD_GPT_HANDOFF_20261102/README_FIRST.md`；
3. `ISAR_GSD_GPT_HANDOFF_20261102/context/GPT_CONTINUATION_CONTEXT_20261102.md`；
4. `weekly_report_2026-11-02_fewshot_zero_gsd.md`；
5. `11.2/README_UPGC_PHASE1.md`；
6. `fewshot_zero_gsd/README.md`。

不要直接在 `_verify_*`、`_stage_*`、`_inspect_*` 中开发；这些大多是解压核验、打包暂存或只读结果目录。正式代码入口见下文。

## 1. 工作区项目总览

| 项目线 | 正式位置 | 状态 | 结论/用途 |
|---|---|---|---|
| 6.15.1 完整多任务几何模型 | `6.15.1/` | 历史基线 | 奠定 `gsd_net/gsd_hm/gsd_geo`、关键点、姿态、卫星和融合结构 |
| 9.1 尺度泛化 Backbone 对比 | `9.1/`；完整结果归档在 `9.1 all/` | 已完成历史矩阵 | SiConv + geo_only 历史协议最佳，库外89.89% |
| 9.16 几何依赖与五帧时序 | `9.16/` | 几何消融完成；时序负结果/原型 | center/mean三种子完成，简单均值未稳定提升；residual/gated待筛选 |
| 10.12 CLISAR/ADRISAR复现迁移 | `10.12/` | 已跑通 | CLISAR可作对比；ADRISAR效果差；控制矩阵已做 |
| 独立关键点修复 | `keypoint_repair_v1/` | 已完成第一版 | 关键点明显改善，但GSD只小幅提升，说明关键点不是唯一瓶颈 |
| 10.26 PCGrad | `10.26/` | seed42有正向结果 | 历史协议库外84.49%，需严格协议与多种子 |
| 11.2 CNN坐标关键点 | `11.2/cnn_coord_keypoints/` | 已完成基线 | 库外均值误差40.20 px，长尾严重 |
| 11.2 UPGC物理几何 | `11.2/upgc_phase1/` | Phase 1完成，No-Go | 物理几何在可解样本上有用，但覆盖、语义、抗噪和系统偏差未过门槛 |
| 11.3 未见GSD泛化 | `fewshot_zero_gsd/` | ERM/BMC/RNC seed42完成 | BMC库外收益明显但损伤库内；MLDG/组合待确认 |
| 9.7开放世界持续学习 | 根 `README.md`、`incremental/` | 仅模板/原型 | 未知记忆、聚类、新类写入、Replay骨架，未形成完整系统 |
| D4RT参考实现 | `d4rt/` | 独立参考原型 | 提供动态4D查询式建模思想；未接入GSD正式模型 |
| MTAN/MLoRE/CTAL历史适配 | 主要记录在 `_github_hyj_readonly/2026/` 和周报 | 有实验记录，完整实现待确认 | MTAN/MLoRE未改善未见GSD；CTAL几何支路仍强但最终融合不足 |

## 2. 核心研究任务与术语

### 2.1 任务定义

输入是单帧或同目标多时刻卫星 ISAR 图像，输出横向 GSD（Ground Sampling Distance，连续物理尺度）。训练尺度为 `0.05、0.10、0.20、0.25`，主要库外尺度为 `0.15`。任务更准确的表述是“连续标签空间中的未见尺度泛化/零目标标注的持出尺度泛化”，不是经典未见类别零样本分类。

类别目前只有 Aura、TG。姿态作为36类离散标签；时刻有19个取值。目标状态通常用：

```text
group_key = class_name + pose_raw + time_raw
```

### 2.2 评价指标

- 主要指标：连续 GSD 的 MAE、RMSE、Bias。
- 辅助指标：`nearest_acc`，把连续预测映射到最近 GSD 档位后统计准确率；不能把它当成精确连续恢复率。
- 关键点：平均/中位/P90像素误差、PCK。
- 物理专家：覆盖率/可观测率、条件数、熵、可信区间宽度、多峰比例、边界命中、左右翼一致性。
- 正式论文结果应至少使用 seed 42、43、44，报告均值、标准差和同种子配对差值。

## 3. 数据集与数据处理

### 3.1 原始数据

本地：`data/images/{Aura,TG}/`；服务器：`/home/lcwt/SSD1/hyj/z/data/images/`。

- 总图像：2896张；Aura 1400张，TG 1496张。
- GSD：0.05、0.10、0.15、0.20、0.25。
- 姿态：36类；时刻：19个。
- 关键点：1401个四点样本、1495个八点样本。Aura一般4点，TG一般8点；数据中存在1个TG四点样本。
- 坐标契约：原图512×512，以 `(256,256)` 为中心原点，标签保存相对中心的原始像素坐标；图像载入后再按模型输入尺寸缩放。
- `data/images.zip` 是较小的归档文件；`data/keypoints/` 与各类别目录中的关键点TXT是原始标注来源。

### 3.2 单帧CSV结构

典型清单位于 `10.12/prepared/`，字段为：

```text
image_name,image_path,class_name,pose_raw,time_raw,
gsd,base_gsd,name_gsd,num_keypoints,
kp1_x,kp1_y,...,kp8_x,kp8_y,
sat_label,pose_label,time_label,gsd_label,
group_key,group_id
```

关系：一张图片一行；`group_key`把同一卫星类别、姿态和时刻下的不同GSD图像关联起来；`group_id`是数值化组编号；`sat_label/pose_label/time_label/gsd_label`为训练用离散标签。Aura没有的第5至第8关键点为空，由mask控制。

处理链：

```text
类别目录图片 + 关键点TXT
  → prepare_data.py解析文件名、GSD和关键点
  → metadata.csv
  → train/val/test_seen/test_unseen.csv
  → Dataset重映射image_path
  → 模型训练/验证选模
  → summary.json + 逐图预测CSV + checkpoint + train_log.csv
```

CSV里有些路径是历史Windows绝对路径。服务器加载时必须按 `IMAGE_ROOT/class_name/image_name` 重映射，或重新执行准备脚本，不能直接相信CSV中的盘符。

### 3.3 历史划分

`10.12/prepared/`：

| split | 行数 | GSD |
|---|---:|---|
| train | 1524 | 0.05/0.10/0.20/0.25 |
| val | 328 | 0.05/0.10/0.20/0.25 |
| test_seen | 322 | 0.05/0.10/0.20/0.25 |
| test_unseen | 722 | 0.15 |

文件路径不重复，但相同 `class+pose+time` 状态组会跨训练和测试出现。训练与val/test_seen/test_unseen分别重叠约254/249/694个组。历史80%～90%库外准确率反映“相同/相近目标状态下的未见尺度泛化”，不能直接声称对全新姿态、时刻或目标状态泛化。

### 3.4 严格 group-disjoint 划分

`fewshot_zero_gsd/data/group_prepared/`：

| split | 行数 | 状态组 | GSD |
|---|---:|---:|---|
| train | 1419 | 470 | 0.05/0.10/0.20/0.25 |
| val | 335 | 109 | 0.05/0.10/0.20/0.25 |
| test_seen | 420 | 144 | 0.05/0.10/0.20/0.25 |
| test_unseen | 144 | 144 | 0.15 |

train、val、test三大状态分区互斥。`test_seen`和`test_unseen`**有意共享同一批144个测试状态组**，目的是在相同的新目标状态上比较已见尺度与未见0.15；这不是泄漏。旧周报中“四份CSV完全互斥”的表述不够准确，以 `docs/superpowers/plans/2026-11-02-upgc-isar-phase1.md` 的设计为准。

训练标签数量不均衡：0.05=470、0.10=470、0.20=294、0.25=185，这是BMC的直接动机。

### 3.5 五帧序列数据

`9.16/prepared_sequence/` 从同一 `class_name+pose_raw+gsd` 的连续时刻构造滑动窗口，预期时间步长300。字段：

```text
window_id,sequence_key,class_name,pose_raw,gsd,
sat_label,pose_label,center_time,
image_path_0..4,time_raw_0..4
```

共154个完整序列状态、2283个五帧窗口：train/val/test_seen/test_unseen=`1185/234/294/570`。划分按完整 `sequence_key` 隔离，避免同一序列或图片跨集合。

## 4. GSD主线的技术结构

完整模型的大致信息流：

```text
ISAR图像
  → ResNet18或尺度方法Backbone（SiConv/SESN/DISCO/ScaleChannel/论文Backbone）
  → 共享全局特征与空间特征
  ├─ gsd_net：有界log-GSD连续回归
  ├─ gsd_cls：已见GSD离散分类/序数辅助
  ├─ xres heatmap：横向分辨率热图 → gsd_hm
  ├─ 关键点heatmap → soft-argmax坐标 → 九维几何特征 → gsd_geo
  ├─ satellite分类
  └─ pose分类（以及部分版本的GRL姿态对抗）
  → net/hm/geo固定或可靠性融合
  → 最终GSD
```

九维几何特征包括横向跨度、纵向跨度、对角尺度、外接框面积、横向展开比例、PCA主轴/副轴跨度、方向余弦/正弦。早期 `gsd_geo` 仍包含可学习MLP、图像特征和类别/姿态概率，因此不是纯解析物理模型；这正是UPGC重新审计物理几何的原因。

正式关键点源：`internal`（在线热图预测）；`external`只做独立关键点诊断；`gt`只做上限/调试，不能作为可部署结果。

## 5. 各项目详细状态

### 5.1 6.15.1：多任务几何与融合基线

位置：`6.15.1/`。服务器：`/home/lcwt/SSD1/hyj/z/6.15.1/`。

这是后续项目的结构母体。实现内部关键点、`gsd_net/gsd_hm/gsd_geo`、卫星/姿态辅助任务和多种融合。重点模式：

- `geo_main_fixed`：以0.7/0.8/0.9固定几何权重融合；
- `seen_aware_geo_main`：用GSD分类置信度和net/hm一致性动态提高库外样本的几何权重；
- `net_hm_gated`：网络与横向热图一致性门控。

历史周报记录未见准确率：net+hm约72.02%，geo_only约85.60%，90%geo+10%net约87.95%，90%geo+10%net/hm约87.81%，动态几何融合约86.70%。这些不是本轮重新训练结果。

继续开发建议：不要回到此目录新增方法；它应作为结构参考。新公平实验应在严格划分下从10.12完整模型或新统一工程启动。

### 5.2 9.1：尺度泛化Backbone比较

位置：代码 `9.1/`；完整输出和大权重归档 `9.1 all/`（约7.7GB）。

在相同完整多任务结构下比较 Original、SESN、SiConv、DISCO适配、ScaleChannel。所有尺度方法都保留一个项目特定的软尺度坐标再注入，使网络既能利用尺度等变性，又不把GSD所需尺度线索完全池化掉。这是项目适配，不是各论文官方架构的完整复现。

历史CSV中最佳结果为 SiConv + `04_geo_only`：库内 `95.96%/MAE 0.00740`，库外 `89.89%/MAE 0.01222`。SiConv + `15_geo_main_fixed_geo90`库外88.64%；Original + geo_only 87.12%；SESN + geo_only 86.15%。因此SiConv成为后续默认工程基线。

风险：这些全部使用历史状态重叠协议；不能与11.3严格结果直接排名。`9.1 all/`主要用于结果追溯，不建议直接修改。

### 5.3 9.16：几何依赖消融

位置：`9.16/`；说明 `README_9_16.md`。

目标是判断旧几何头究竟依赖显式关键点几何、直接图像特征，还是类别/姿态上下文。模式：`context_only/image_only/geometry_only/full`，对Original与SiConv、seed42/43/44形成受控矩阵。`geometry_only`仍通过图像预测关键点和类别/姿态，只是几何回归头不直接读取全局图像特征。

本地核验的SiConv full seed44：库内 `97.52%/MAE 0.00700`，库外 `85.87%/MAE 0.01308`。该结果是工程基线，仍受历史协议影响。

### 5.4 9.16/9.28：五帧时序与D4RT思想迁移

核心代码：`prepare_sequence_data.py`、`sequence_dataset.py`、`sequence_models.py`、`train_sequence.py`、`scripts_9_16/run_sequence_pilot.py`。服务器曾部署到 `/home/lcwt/SSD1/hyj/z/9.28/`。

已完成 center/mean × seed42/43/44，80轮：

| 方法 | 库外MAE均值 | 库外nearest_acc |
|---|---:|---:|
| center | 0.025999 | 45.96% |
| mean | 0.025901 | 42.75% |

mean的MAE仅改善约0.38%，准确率反而下降；seed42恶化18%，seed43/44分别改善约5.2%/13.2%，不稳定。已见尺度mean更好，说明多时刻信息可能有用，但简单平均不适合未见尺度。

后续原型：

- `gated`：关键点统计、有效点比例、相对时间编码生成帧可靠性权重，再以中心帧残差融合；
- `residual`：中心帧作为基准，在log-GSD空间预测小残差，gate初始接近0。

正式结果待确认。除非gated/residual在困难seed42先明显优于center，否则暂停该线。不要声称已完整复现D4RT。

### 5.5 10.12：CLISAR与ADRISAR迁移

位置：`10.12/paper_repro/{clisar,adrisar,full_gsd}/`；服务器 `/home/lcwt/SSD1/hyj/z/10.12/`。

- CLISAR：对比学习/尺度表征思路；
- ADRISAR：STN空间校正、局部/全局融合；
- `full_gsd`：用论文Backbone替换共享编码器，但保留原GSD回归、分类、关键点、热图、几何和融合。

v8代表结果：

| 模型 | 库内acc/MAE | 库外acc/MAE |
|---|---|---|
| CLISAR-Full | 92.86% / 0.00775 | 53.60% / 0.02446 |
| ADRISAR-Full | 33.23% / 0.04619 | 5.82% / 0.03619 |

CLISAR几何支路一度好于最终融合，说明路由/融合仍是瓶颈。ADRISAR关键点误差大、卫星/姿态学习差、几何置信度接近0，且曾在高学习率下出现NaN；稳定版通过降低学习率和数值保护跑通，但不值得继续单独调参。

`all_controlled_inspect_20261018/`保存Original/SiConv/CLISAR/ADRISAR控制矩阵与融合消融结果；`v8_results_inspect/`是两种论文模型的结果检查副本。

### 5.6 独立关键点修复

位置：`keypoint_repair_v1/`。

结构：ResNet18多尺度特征、112×112关键点热图、Gaussian监督、积分坐标损失、卫星辅助分类；输出 `pred_x{i},pred_y{i},mask{i}`，可直接作为10.12的外部关键点。

周报第一轮：库外关键点均值32.29 px、中位15.36 px、PCK@0.10=78.03%。接入SiConv后，库外nearest_acc由约86.84%升至87.26%，MAE基本不变（约0.01293）。另一份交接汇总记录接入实验的关键点误差约库内24.81 px、库外45.57 px；二者属于不同运行/统计口径，正式引用前必须回到对应summary核对。

结论：关键点有改善，但GSD提升只有约0.42个百分点；瓶颈还包括几何映射、PCA/跨度特征、融合和多任务冲突。

### 5.7 10.26：PCGrad多任务优化

位置：`10.26/`；可信结果副本 `PCGRAD_GPT_HANDOFF_20261102/results/pcgrad_matrix/`。

PCGrad对任务损失的冲突梯度做投影，覆盖GSD回归、几何GSD、热图GSD、卫星、姿态、关键点和GSD分类；它不是少样本方法。

最终核验的seed42：

| 方法 | 库内acc | 库外acc | 库外MAE | 库外RMSE |
|---|---:|---:|---:|---:|
| SiConv baseline | 96.58% | 81.58% | 0.01571 | 0.01880 |
| SiConv+PCGrad | 95.96% | 84.49% | 0.01391 | 0.01729 |

PCGrad库外+2.91个百分点、MAE约降11.45%，库内略降0.62个百分点。当前只有历史协议seed42；必须在严格划分、相同初始化和预算下与完整SiConv公平重跑，再决定是否补seed43/44。

交接压缩包 `PCGRAD_GPT_HANDOFF_20261102.zip` 已解压、78个文件SHA256零错误。

### 5.8 11.2：CNN坐标关键点

位置：`11.2/cnn_coord_keypoints/`，入口 `run_cnn_coord_11_2.sh`。

三层CNN直接回归关键点坐标，Smooth L1结果：

| split | 均值px | 中位px | P90 | PCK@25.6px |
|---|---:|---:|---:|---:|
| val | 20.94 | 10.41 | 50.66 | 77.77% |
| test_seen | 20.56 | 9.71 | 45.49 | 79.80% |
| test_unseen | 40.20 | 15.94 | 115.75 | 63.85% |

中位数远小于均值，说明少数严重失败样本形成长尾。距离“几像素级”物理反演要求仍很远。

### 5.9 11.2：UPGC Phase 1物理几何审计

位置：`11.2/upgc_phase1/`；说明 `11.2/README_UPGC_PHASE1.md`；可信结果 `_upgc_results_inspect_20261102/results/upgc_phase1_seed42/`。

动机：旧 `gsd_geo`仍是可学习头，不能证明模型真的利用物理几何。UPGC Phase 1不训练图像网络，仅使用TG两组四角GT关键点、公开假设的7m×3m矩形面板、审计得到的距离向GSD `g_y=0.05`，网格搜索横向GSD，输出可观测性诊断。

合成11340例：可观测率69.51%（门槛80%，失败）；可观测样本MAE 0.0280（门槛0.020，失败）；条件数P95 18.84、多峰1.98%通过。噪声0/1/2/4/8/16/32 px时，可观测率约88.40/84.57/81.05/74.07/63.89/54.07/40.56%，MAE约0/0.0109/0.0179/0.0276/0.0402/0.0603/0.0833。

严格分组Oracle：库内MAE 0.01711、覆盖60.83%；库外MAE 0.02702、覆盖62.07%。在共同有效的54个库外样本上，最强简单基线MAE 0.03273，Oracle相对改善约17.4%。因此物理信息不是无效，而是只覆盖部分样本。

关键阻塞：

- 77张关键点语义覆盖图的人工清单为空；关键点是否真对应7m×3m面板待确认；
- Oracle几乎总低估真实GSD约16%～20%，可能来自尺寸、点语义、坐标比例、距离向GSD或投影模型；
- 物理反演超过约2 px噪声快速退化，而现有关键点误差20～40 px；
- `phase1_decision.json`明确 `recommend_phase2=false`。

下一步只能先做Phase 1.1只读诊断：在训练集拟合、严格测试集冻结评估 `true_gsd/oracle_gsd`比例；按GSD/姿态/时刻/左右翼分箱；bootstrap置信区间；风险—覆盖率曲线；左右翼一致性。不要直接用MLP掩盖不可辨识性。

旧聊天中最终验证：`python -m pytest 11.2/tests_upgc -q` → `52 passed in 18.74s`。

### 5.10 11.3：BMC/RNC/MLDG未见尺度泛化

正式源目录：`fewshot_zero_gsd/`；完整检查副本 `_inspect_fewshot_zero_gsd_11.3_20261102/`；服务器包 `fewshot_zero_gsd_11.3_20261102_v2_server_ready.zip`。

本阶段故意只用 SiConv 编码器+单log-GSD回归头，以低成本筛选训练方法：

- ERM：Smooth L1基线；
- BMC/Balanced MSE：缓解连续标签数量不均衡和向小GSD偏移；
- RNC：连续标签排序对比学习，使特征随GSD有序；
- MLDG：轮流持出源GSD，模拟未见尺度；
- RNC+MLDG：组合候选。

seed42严格协议：

| 方法 | 库内acc | 库内MAE | 库外acc | 库外MAE | 库外Bias |
|---|---:|---:|---:|---:|---:|
| ERM | 95.00% | 0.00647 | 29.17% | 0.03327 | -0.02012 |
| BMC | 80.71% | 0.01517 | 45.83% | 0.02700 | -0.00959 |
| RNC | 95.24% | 0.00641 | 30.56% | 0.03286 | -0.01680 |

BMC库外+16.67个百分点、MAE降18.87%，但牺牲14.29个百分点库内准确率；RNC保住库内，库外只小幅改善。MLDG、RNC+MLDG是否在服务器正式完成：**待确认**；本地没有找到正式 `all_runs.csv`。

下一步不是继续在简化头上调0.15测试结果，而是先做源GSD伪持出交叉验证冻结配置，再迁移到完整SiConv；看过0.15后禁止继续用它选超参数。

### 5.11 MTAN、MLoRE、CTAL历史多任务适配

主要证据在 `_github_hyj_readonly/2026/7.10.md`、`7.27.md`、`8.28.md` 与 `项目阅读笔记_ISAR_GSD.md`。当前工作区未确认到独立完整实现目录，视为“历史实验记录”，不是现行代码主线。

- MTAN-style：已见拟合改善、未见下降；任务注意力可能筛掉横向尺度和几何信息。
- MLoRE：任务专化更强，已见分支很好，但未见最终GSD下降更明显；六配置未见平均原版78.53%、MTAN 74.95%、MLoRE 40.54%。
- CTAL-style：完成六组记录；未见最终准确率63.16/65.79/50.83/83.24/82.69/77.01%。某些模型几何支路很强但最终选择输出很差，继续说明融合是瓶颈。

结论：不要把“再加复杂多任务模块”当作尚未尝试的新方向。

## 6. 其他项目

### 6.1 9.7开放世界/持续学习原型

入口：根 `README.md`、`incremental/`、`run_incremental_demo.sh`、`memory/`。

目标是在9.6开放集识别基础上，实现未知目标保存、特征记忆、未知类别发现、新类增量学习和重新识别。现有文件只是模板：

- `collect_unknown.py`：把图片、feature、原预测和距离追加到 `memory/unknown_meta.json`；
- `discover_cluster.py`：读取记忆，只打印数量；注释建议HDBSCAN，但未实现聚类；
- `replay_train.py`：仅把旧/新列表相加；
- `update_class.py`：只写一个 `{new_class:name}` JSON。

没有接入9.6的 `model.py/dataset.py/inference.py`，没有完整特征提取、阈值、HDBSCAN、类别映射、Replay训练或评估。状态：概念骨架，不可声称完成。若继续，应先找到9.6正式开放集模型和Shuttle拒识结果，再设计持久化契约与可复现实验。

### 6.2 D4RT参考实现

位置：`d4rt/`。包含配置、GSR视频编码器、查询编码器、交叉注意力解码器、多输出头、损失、查询构造、推理封装和合成动态场景。API支持视频只编码一次，再查询深度、点云、3D轨迹、2D对应和相机相对位姿。

它是对 D4RT（代码内标注 arXiv:2512.08924）思想的轻量实现/参考，当前没有README、独立训练入口、checkpoint或正式测试结果；也没有直接接入ISAR数据。五帧项目只借鉴“跨时刻联合表征”，并明确暂未实现D4RT式3D查询解码。若继续此方向，必须先证明轻量五帧在严格未见尺度上稳定有益，再设计针对GSD的查询，不应直接投入完整4D重建。

### 6.3 论文、周报和资料

- 根目录多份“卫星ISAR横向定标与尺度估计”综述/周报Word、两份周报PDF：论文写作材料。
- `识别/`：18篇目标识别、小样本、极化/序列ISAR相关PDF，属于文献库。
- `2026-06/07/08/09/`：大量论文/资料归档，不是代码项目。
- `_github_hyj_readonly/`：HYJ仓库只读镜像和周报，适合追溯历史结论。
- `.reading/`：文档提取缓存；`.pptx_build/`、`CTAL_ISAR_GSD_pptx/`、`weekly_report*_render/`：汇报文档构建/渲染产物。

## 7. 目录角色与去重规则

### 7.1 应继续开发的目录

`9.16/`、`10.12/`、`10.26/`、`11.2/`、`fewshot_zero_gsd/`、`keypoint_repair_v1/`。其中当前最高优先级是 `11.2/` 和 `fewshot_zero_gsd/`，但严格完整SiConv可能需要以 `10.12/paper_repro/full_gsd/` 为母体建立新的统一实验入口。

### 7.2 可信结果/归档目录

- `9.1 all/`：9.1完整结果与大模型权重；
- `outputs_9_16_siconv_full_seed44/`：9.16代表结果；
- `all_controlled_inspect_20261018/`：10.12受控矩阵；
- `v8_results_inspect/`：CLISAR/ADRISAR v8结果；
- `_upgc_results_inspect_20261102/`：UPGC服务器结果；
- `PCGRAD_GPT_HANDOFF_20261102/`：PCGrad结果与上下文。

### 7.3 不应直接修改的副本

`_verify_ISAR_GSD_GPT_HANDOFF_*`、`_verify_PCGRAD_*`、`_stage_*`、`_deploy_*`、`_inspect_*`、`ISAR_GSD_GPT_HANDOFF_20261102/`。这些用于打包、核验、部署或快照；修改它们容易造成源代码与交接包不一致。

### 7.4 压缩包

根目录有多个版本号ZIP。默认优先：

- 总交接：`ISAR_GSD_GPT_HANDOFF_20261102_v2_fewshot.zip`；
- 11.3服务器：`fewshot_zero_gsd_11.3_20261102_v2_server_ready.zip`；
- PCGrad：`PCGRAD_GPT_HANDOFF_20261102.zip`；
- UPGC：`upgc_isar_phase1_11.2_20261102.zip`；
- 五帧组会：`isar_gsd_9_28_meeting.zip`。

旧v1/v2/v3包仅用于历史追溯，上传服务器前应核对README、MANIFEST和文件日期。

## 8. 服务器环境与常用命令

约定环境：`conda activate hyj`；GPU常用 `CUDA_VISIBLE_DEVICES=2`。服务器路径：

```text
项目根：/home/lcwt/SSD1/hyj/z/
数据：/home/lcwt/SSD1/hyj/z/data/
9.16：/home/lcwt/SSD1/hyj/z/9.16/
五帧历史部署：/home/lcwt/SSD1/hyj/z/9.28/
10.12：/home/lcwt/SSD1/hyj/z/10.12/
10.26：/home/lcwt/SSD1/hyj/z/10.26/
11.2：/home/lcwt/SSD1/hyj/z/11.2/
11.3：/home/lcwt/SSD1/hyj/z/11.3/
```

先检查环境：

```bash
python --version
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())"
nvidia-smi
```

11.3两轮冒烟：

```bash
cd /home/lcwt/SSD1/hyj/z/11.3
EPOCHS=2 BATCH_SIZE=8 NUM_WORKERS=0 DEVICE=cuda bash run_seed42_screen.sh
```

11.3 seed42后台：

```bash
nohup env CUDA_VISIBLE_DEVICES=2 EPOCHS=80 BATCH_SIZE=32 NUM_WORKERS=4 DEVICE=cuda \
  bash run_seed42_screen.sh > seed42_screen.log 2>&1 &
echo $!
tail -f seed42_screen.log
```

UPGC：

```bash
cd /home/lcwt/SSD1/hyj/z/11.2
python -m pytest tests_upgc -v
bash -n run_upgc_phase1.sh
```

PCGrad：

```bash
cd /home/lcwt/SSD1/hyj/z/10.26
EPOCHS=2 bash run_all_10_26.sh   # 先冒烟
# 正式默认80轮；可用RUN_GSD=0或RUN_SEQUENCE=0裁剪
```

五帧：

```bash
cd /home/lcwt/SSD1/hyj/z/9.28
bash scripts_9_16/run_meeting_gated.sh
```

后台运行后：`Ctrl+C`只退出 `tail`，不会停止训练。用 `ps -ef | grep ...`、`watch -n 2 nvidia-smi`、结果目录中的 `summary.json`判断状态。不要仅凭进程消失认定成功。

## 9. 当前问题与风险

1. **协议混用风险**：历史80%～90%与严格29%～46%来自不同数据隔离和不同模型，不能同表排名。
2. **测试集调参风险**：11.3已经看过0.15结果，后续超参数只能用源GSD伪持出交叉验证选择。
3. **关键点语义风险**：UPGC的7m×3m面板与标注跨度尚未人工确认。
4. **系统偏差风险**：物理Oracle约低估16%～20%；未经来源解释不能简单乘校正系数后宣称物理模型成立。
5. **覆盖率选择偏差**：只报告Oracle有效样本会夸大效果；任何几何结果必须同时报告覆盖率。
6. **关键点精度风险**：预测误差20～40 px，而解析反演容忍约2 px，当前无法直接部署。
7. **单种子风险**：PCGrad、BMC/RNC、部分关键点和UPGC诊断仅seed42或单次运行。
8. **融合失效**：多次出现某支路很好但最终路由选错，尤其CLISAR/ADRISAR/CTAL；必须分别报告分支和最终输出。
9. **副本污染**：大量复制目录和ZIP可能导致在旧版本上修改；开发前先确定canonical源目录。
10. **路径问题**：Windows CSV路径上传Linux后需重映射；shell脚本可能有CRLF，服务器可执行 `find . -name '*.sh' -type f -exec sed -i 's/\r$//' {} +`。
11. **断言边界**：CLISAR/ADRISAR/MTAN/MLoRE/CTAL均为项目适配，不能声称完整复现论文官方指标。
12. **缺失结果**：MLDG/RNC+MLDG正式输出、gated/residual五帧正式输出、严格完整SiConv结果均待确认。

## 10. 建议执行路线（优先级）

### P0：先建立唯一可信的严格完整基线

1. 从 `10.12/paper_repro/full_gsd/` 或9.16完整SiConv抽取canonical版本；
2. 接入 `fewshot_zero_gsd/data/group_prepared/`；
3. 先跑严格完整SiConv seed42；
4. 保存 `run_manifest.json`，记录代码版本、数据哈希、环境、实际Backbone、参数和结果；
5. 将单回归头ERM与完整模型放在同一协议比较，分离“划分变严格”和“删掉多任务几何”的影响。

### P0：完成UPGC Phase 1.1

1. 完成77张关键点语义人工清单；
2. 统计 `true_gsd/oracle_gsd` 按GSD、pose、time、左右翼、分区的稳定性；
3. 仅在train拟合比例，在严格test冻结验证；
4. 绘制风险—覆盖率曲线，寻找可审计的拒识条件；
5. 若比例不稳定或语义不匹配，停止解析几何主输出，只保留物理一致性监督。

### P1：迁移已显示价值的方法

1. 将BMC接入完整SiConv主回归损失，优先解决库外偏差但监控库内损失；
2. 在同一严格协议运行PCGrad seed42；
3. MLDG只先跑seed42；若无明显、可解释收益则停止；
4. 选最好的1～2个方案补seed43/44，不要给所有方法盲目跑三种子。

### P1：设计可观测性感知混合专家

```text
SiConv视觉主专家
+ 概率关键点专家
+ 物理几何专家
+ 路由器（熵、可信区间、边界命中、左右翼一致性、关键点不确定性）
```

高可观测样本使用物理信息，低可观测样本回退视觉主专家。消融至少包括：无几何、无不确定性、无拒识、固定融合、学习路由。路由器不应读取测试真值或形成GSD类别捷径。

### P2：暂缓路线

- 五帧时序：只有gated/residual先在seed42明确胜出才继续；
- ADRISAR：暂停；
- CLISAR：保留论文对比，不作为主攻；
- MTAN/MLoRE/CTAL：不再重复堆叠；
- 开放世界持续学习：等用户重新指定为主任务并找到9.6正式工程后再推进；
- 完整D4RT查询解码：等轻量多时刻在严格协议证明有效后再考虑。

## 11. 研究诚信与交付约束

- 同时报告MAE/RMSE和nearest_acc，不只报离散准确率。
- 历史协议、严格协议分表；单回归头、完整多任务模型分表。
- GT关键点Oracle标为诊断上限；成功子集必须带覆盖率。
- 不使用test_unseen拟合比例、融合、loss权重或早停。
- 少样本实验只有在支持集/查询集含多个GSD且按状态组隔离时才有意义；单一0.15目标域给少量标签会泄露答案。
- 所有正式运行保留配置、环境、数据审计、逐图预测和checkpoint；结果数字必须能回到原始summary。
- 对“论文复现”使用“结构级/项目适配复现”措辞。

## 12. 仍待用户或服务器确认

- 服务器 `/home/lcwt/SSD1/hyj/z/11.3/results/` 中是否已有MLDG、RNC+MLDG和正式汇总；
- 五帧gated/residual正式输出是否在服务器，是否有seed42/43/44；
- 严格完整SiConv是否已由其他聊天启动；
- 77张UPGC语义清单是否有人在线下填写；
- 7m×3m面板尺寸的权威来源与标注关键点物理语义；
- MTAN/MLoRE/CTAL完整代码和原始summary是否在服务器但未复制到本地；
- 9.7开放集项目的9.6正式代码、Shuttle数据和拒识阈值文件位置。

如果这些状态没有服务器证据，不要依据旧聊天中的“计划命令”推断实验已经完成。