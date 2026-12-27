---
title: 本章小结
---

- 算子 $Lu = -\operatorname{div}(A \nabla u) + b \cdot \nabla u + cu$ 若满足 $A \xi \cdot \xi \ge a_0 |\xi|^2$ 和 $|A \xi| \le a_1 |\xi|$（@def:ewk-elliptic），则称为一致椭圆的。弱解对所有 $v \in H_0^1(U)$ 满足 $a(u, v) = \ell(v)$（@def:ewk-weak-solution）。
- 在 $A$ 发生跳跃的曲面上，弱方程包含两个条件：$u$ 和通量 $A \nabla u \cdot \nu$ 都连续（@prop:ewk-transmission）。
- 右端是 $H^{-1}(U)$ 中形如 $f_0 - \operatorname{div} F$ 的元，其中 $f_0, F$ 属于 $L^2$（@prop:ewk-dual）。曲面上的电荷就是其中一个（@ex:ewk-surface-charge）。
- 该形式加上 $\lVert u \rVert^2$ 的倍数后是强制的（@lem:ewk-energy）。所以当 $\mu$ 很大时，$Lu + \mu u = \ell$ 在 $H_0^1(U)$ 中恰有一个解。当 $U$ 有界且 $b = 0$、$c \ge 0$ 时，不需要平移（@thm:ewk-existence）。
- 当 $U$ 有界时，唯一性推出存在性。一般地，$Lu = \ell$ 有解当且仅当 $\ell$ 在有限维空间 $N^*$ 上恒为零（@thm:ewk-fredholm）。$Lu = \mu u$ 的例外数 $\mu$ 没有有限的聚点（@cor:ewk-spectrum）。
- 狄利克雷条件已包含在空间的定义中。诺伊曼条件和罗宾条件是自然条件：它们来自对 $H^1(U)$ 中所有函数作检验（@thm:ewk-neumann，@prop:ewk-robin）。诺伊曼问题要求数据的总和为 $0$。
- 当 $A$ 对称时，解是能量（@prop:ewk-minimum）的最小值。
- 若$A_k \to A$几乎处处成立且具有相同的上下界，则解在$H^1(U)$（@prop:ewk-stability）中收敛。若系数振荡，极限会具有其他系数：薄层在层间起作用，其取调和平均值（@prop:ewk-harmonic-mean）。
- 同样的方法可解$H_0^2(U)$中的$\Delta^2 u = f$，因为在那里$\int_U |D^2 u|^2 \, dx = \int_U |\Delta u|^2 \, dx$（@lem:ewk-hessian，@prop:ewk-plate）。
- 线性有限元的能量误差最多为$C h \lVert D^2 u \rVert$，若$u \in H^2(U)$且角度远离$0$。对于每一个弱解（@thm:ewk-fem），误差趋于$0$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L$ | 二阶椭圆算子 | @sec:ewk-definition |
| $a_0$, $a_1$ | 均匀椭圆矩阵的下界和上界 $A$ | @sec:ewk-definition |
| $a(u, v)$ | 椭圆算子的双线性型 | @sec:ewk-definition |
| $\ell$ | 有界线性泛函，弱方程右边的项 | @sec:ewk-definition |
| $D(u, v)$ | $u$与$v$梯度乘积的积分 | @sec:ewk-definition |
| $H^{-1}(U)$ | $H_0^1(U)$的对偶空间，其上的有界线性泛函 | @sec:ewk-dual |
| $\Sigma$ | 实数集 $\mu$ 中使得 $Lu = \mu u$ 存在非零弱解的那些数 | @sec:ewk-fredholm |
| $J(v)$ | $v$的能量，其最小值是弱解 | @sec:ewk-energy |
| $D^2 u$ | 二阶导数的矩阵 $u$ | @sec:ewk-plate |
| $\mathcal{T}$ | 一个多边形的三角剖分 | @sec:ewk-fem |
| $V_\mathcal{T}$ | 在三角剖分的每个三角形上是线性的、在边界上为零的连续函数 | @sec:ewk-fem |
