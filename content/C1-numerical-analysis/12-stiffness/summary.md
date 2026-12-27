---
title: 本章小结
---

- *刚性。* 若限制显式方法步长的是稳定性而非精度，以致隐式方法能用少得多的工作量求解，则称该问题为刚性的。其雅可比矩阵的特征值中，存在实部为很大负数的特征值，与变化缓慢的特征值并存，如罗伯逊问题@eq:stf-robertson所示。
- *稳定性函数。* 在测试方程$y' = \lambda y$（@def:stf-test-equation）上，龙格-库塔方法给出$y_1 = R(z) y_0$，其中$z = h \lambda$（@def:stf-stability-function）。$R$对显式方法是多项式，对隐式方法是有理函数（@thm:stf-stability-function）。对可对角化的线性系统，若每个$h \lambda_k$都落在该区域内，则方法是稳定的（@prop:stf-linear-system）。
- *稳定区域。* 绝对稳定区域$\mathcal{S}$是指使得测试方程的解保持有界的$z$的集合（@def:stf-region）。对多步方法，它的边界位于边界轨迹上（@prop:stf-boundary-locus）。Adams方法的区域小而有限，BDF方法的区域则是有界集合的外部。
- *A-稳定性。* 当方法的区域包含左半平面（@def:stf-a-stable）时，称它为A-稳定的；当还满足$R(\infty) = 0$（@def:stf-l-stable）时，称它为L-稳定的；当区域包含负实轴附近的一个扇形（@def:stf-a-alpha）时，称它为A（$\alpha$）-稳定的。显式方法的区域有界，因此永远不是A-稳定的（@thm:stf-explicit-not-a-stable）。对于在左半平面没有极点的有理函数$R$，虚轴起决定作用（@prop:stf-maximum-principle）。
- *第二道障碍。* A-稳定的线性多步法阶数不超过2；而阶数为2时，其误差常数满足$C \le -\frac{1}{12}$，梯形方法取等号（@thm:stf-second-barrier）。用阶星可以换一个视角来看这个结果。
- *隐式龙格-库塔方法。* 当$M$与次数低于$r$的多项式正交时（@def:stf-collocation，@thm:stf-collocation-order），配置法的稳定性函数为$N/D$，阶数为$s + r$。高斯方法阶数为$2 s$，且是A-稳定的（@thm:stf-gauss-a-stable）；Radau IIA方法阶数为$2 s - 1$，且是L-稳定的（@prop:stf-radau-l-stable）。每一步用简化牛顿法求解一个规模为$s n$的方程组。
- *练习。* 在罗伯逊问题上，五阶Radau IIA方法需要23步，BDF2方法需要393步，显式Dormand-Prince方法需要36140步。刚性问题的程序采用可变换阶数的BDF方法，或Radau IIA这类隐式龙格-库塔方法。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R(z)$ | 方法的稳定性函数，其在测试方程 $y' = \lambda y$上的因子为 $y_1 = R(z) y_0$，$z = h\lambda$ | @sec:stf-regions |
| $\mathcal{S}$ | 方法的绝对稳定区域，指在$\mathbb{C}$中使得其对$y' = \lambda y$的$h \lambda = z$的解保持有界的$z$集合 | @sec:stf-regions |
