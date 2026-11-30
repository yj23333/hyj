<PARSED TEXT FOR PAGE: 1 / 2>
                        ISAR-GSD D2-F 数学设计审查
                          从点对差分到独立对比子空间
                             2026-11-26 | 只读数学设计 | 不训练、不修改冻结模型

本报告基于已完成 D2-C、D2-D、D2-E 的既有结果与数学推导，不构成新模型性能结论。



1. 证据基础
D2-C：输入幅值干预显著恶化绝对 GSD MAE，但部分干预下组内排序仍较高；强空间打乱导致输出塌缩。D2-D：预测 Aura
点对 CV(gΔx) 约 0.20–0.22，TG 约 0.77–0.93；归一化形状仍漂移。D2-E：Pairwise 消除共同平移，但独立点噪声与单点漂移
会恶化；Shape-only 丢弃尺度。



2. 完整点对图的冗余
K 个点有 K(K−1)/2 条无序边，但 d=Bx 的协方差为 Σ_d=BΣ_xBᵀ，边共享端点时相关。四点 panel 有 6 条边，但去除共同平移
后只有 K−1=3 个独立自由度。不能把所有边当独立观测。



3. 零均值对比子空间
选择 Q∈R^{K×(K−1)}，满足 QᵀQ=I、Qᵀ1=0。定义 z_x=Qᵀx、z_y=Qᵀy。共同平移 x→x+b1 不改变 z_x。若
x_b≈(g_a/g_b)x_a+b_x1，则 z_x,b≈s z_x,a，s=g_a/g_b；z_y,b≈z_y,a。



4. 相对尺度 GLS
简化加权最小二乘：ŝ=argmin_s(z_b−sz_a)ᵀW(z_b−sz_a)，闭式 ŝ=(z_aᵀWz_b)/(z_aᵀWz_a)。若 A/B 两边都存在误差，独立
误差下 Σ_r(s)=Σ_zb+s²Σ_za，可迭代 GLS；有相关误差需加交叉协方差项。ŝ 估计相对尺度比，不是单幅绝对 GSD。



5. 不确定性传播
Σ_z=QᵀΣ_xQ。固定权重、z_a 暂视为无误差时，Var(ŝ)≈[z_aᵀWΣ_zbWz_a]/(z_aᵀWz_a)²；Var(log ŝ)≈Var(ŝ)/ŝ²。必须校准
heatmap covariance；sigmoid peak 不能代替协方差。



6. 三类对象的职责
Shape-invariant descriptor 用于结构身份/点对应；zero-mean contrast/pairwise geometry 用于相对横向尺度；absolute
calibration/physical solver 才负责绝对 GSD，且必须有可靠物理锚点或训练校准。



7. 训练 Gate
A 坐标来源；B 物理语义；C 定位不确定性校准；D GT 与冻结预测的结构几何验证；E 相对/绝对尺度分离。Gate A–D 未通过
前不训练。




                         ISAR-GSD · D2-F mathematical design review · 2026-11-26 · No training
<PARSED TEXT FOR PAGE: 2 / 2>
8. 当前判断
不直接把 P7 改为完整 Pairwise；不让 Shape-only 直接回归绝对 GSD。Qᵀx 是统计表示候选，但依赖点对应、点序与
covariance 校准。当前预测形状漂移尚未解决，Geometry V2 因有效 gy 和物理点对应问题保持 No-Go。



9. 下一步只读实验
在坐标和语义 Gate 关闭后，仅用 Train/Validation：构造 Q；比较 GT 与冻结预测 z_x/z_y；分解共同平移与零均值形变；校
准 heatmap covariance；比较完整 pair graph、独立 contrast basis 和稳健 panel-span 的方差与异常敏感性。



10. 边界
本备忘录是候选研究设计，不是模型性能结果、训练批准或创新性结论。正式基线、checkpoint、Track 1 保持冻结；不访问
Test/0.15。




                      ISAR-GSD · D2-F mathematical design review · 2026-11-26 · No training