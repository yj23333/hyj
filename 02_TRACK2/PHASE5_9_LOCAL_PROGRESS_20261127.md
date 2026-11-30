# Phase 5-9 | 历史 PatchMSDNet adaptation 源码身份初核
日期：2026-11-27。状态：本地静态快照审查 COMPLETE；历史正式运行身份 PARTIAL。

## 输入验收
成功重新核对 Phase5 batch3 18 项本地与 ZIP 内容哈希，读交接入口、Artifact Index、P0-3 V2 实际报告并验证 ZIP 报告字节与本地一致。没有全量解包。来源 `ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART2_OF_2.zip`：仅白名单路径 `03_MODEL_SOURCE/11.9/benchmark/{models,data,objectives,registry}.py` 和 `configs/benchmark.json`。AST 解析 model 声明，配置仅取 image_size=224、channels=24；`source_identity.json` 记录精确字节 SHA256。另只读静态 `runner.py` 及 `multiseed_registry.json` 的必要配置身份片段；不读取其指向预测/数据。Registry 明确命名 clean-room adaptation。归档未找到三个 seed 同名独立 JSON 配置，因此尚无运行级源码链闭合；这不是训练失败或结果不可信的证明。

## 发现的结构差异（仅静态归档配置，未声明实际正式运行配置）
| 层面 | Gitee 当前实现 | 归档 11.9 clean-room 快照 |
|---|---|---|
| 图像 | 原像素整数切片，自身采样不缩放 | 灰度化、224×224 bilinear resize、除255 |
| 采样 | 规则16块，固定32px（可配置48） | 四角+中心5块，边长为输入最短边一半 |
| 表示 | 按位置拼接到通道轴；双方向独立编码 | 逐块共享单干，块间均值 |
| 卷积 | 按通道分组的方向核，64默认通道 | 各方向核作用全通道，8并行分支，24通道 |
| 输出 | 两方向非负标量 | 单标量，线性区间 sigmoid |
| 目标 | 默认直接相对误差 | log GSD smooth L1 |

图像预处理的具体比较仅针对上述代码路径；需从 seed config 和 run hashes 确认是否用于历史主表。不得用本审查推断两种方法的相对精度，也不以任何正式结果选择结构。发表措辞应继续为 PatchMSDNet-inspired clean-room adaptation，在正式 run identity 证实前不冒充官方实现。对比原模型与适配版属于后续单独预注册的实验问题，需要另行授权，现时不执行。

## 参数和计算量解析核对
`verify_and_count.py` 无 torch 导入、无 forward、无数据。按观察到的各层维度计 conv/linear 权重 MAC（一次乘加为1 MAC；不计 BN、pool、bias、活化、I/O），参数含注册 BN 及 bias。公开实现默认 C=64、4×4 grid、p=32：灰度 194,498 参数、85,004,544 MAC；RGB 198,594 参数、89,198,848 MAC。p=48 灰度 191,137,024 MAC。归档本地 224/C24：11,461 参数、688,665,624 MAC。属于解析值而非工具 profile；不能以 MAC 与出版社 GFLOPs 硬等同。RGB 参数约0.20M 与摘要量级相符是旁证，并非论文版本认证。局部块重复覆盖与在全尺寸特征图上运行8个方向支路解释了本地快照少参数而较高理论 MAC 的现象。

## Gate
原始实现查找得到实质进展；历史 baseline adaptation 身份核验仍需三个实际 run 的配置、源哈希、训练前处理合同与发布说明（只要静态/非样本材料）。其他 baseline 仍缺 exact V3 版本。Phase5 gate PARTIAL，Track1 冻结。不读正式预测或测试样本。