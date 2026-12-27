---
title: 本章小结
---

- 一个线性泛函在$V$上是线性映射$V \to F$。泛函构成对偶空间$V^{*} = \operatorname{Hom}(V, F)$。在$F^n$上，泛函是一行，点值、积分和迹都是泛函。非零泛函的核的余维数为1。
- $V$的基$b_1, \dots, b_n$有对偶基$\varphi_1, \dots, \varphi_n$，满足$\varphi_i(b_j) = \delta_{ij}$，因此$\dim V^{*} = \dim V$（@thm:dual-basis）。$\varphi_i$读出坐标，而在$F^n$中它们是$B^{-1}$的各行（@alg:dual-basis）。每个$\varphi_i$都依赖于整个基。
- 迹在乘以一个因子后，是唯一满足$f(XY) = f(YX)$（@prop:dual-trace-unique）的矩阵函数。
- 评价值映射$E(v) = \operatorname{ev}_v$从$V$到双对偶$V^{**}$在任意维度下是一一对应的。它不需要基，而在有限维情况下是同构（@thm:dual-double-dual）。在无限维情况下它不是满射。
- 子空间$W$的零化子$W^0$是在$W$上为零的线性泛函的集合。它是$V/W$的对偶，并且$\dim W + \dim W^0 = \dim V$（@thm:dual-annihilator-dimension）。映射$W \mapsto W^0$把$V$的子空间与$V^{*}$的子空间一一对应，并且反转包含关系。
- $T \colon V \to W$的对偶映射是$T'(\psi) = \psi \circ T$，从$W^{*}$到$V^{*}$。它在对偶基下的矩阵是转置（@thm:dual-map-matrix），以及$(ST)' = T'S'$。
- $\ker T' = (\operatorname{im} T)^0$和$\operatorname{im} T' = (\ker T)^0$。所以$\operatorname{rank} T' = \operatorname{rank} T$，即行秩与列秩相等（@thm:dual-map-rank）。
- 码维为1的子空间是非零线性泛函的核。$m$个线性无关齐次方程的解集的维数是$n - m$。
- 对于互异节点$t_0, \dots, t_n$，$\mathcal{P}_n$的拉格朗日基满足：其求值泛函$\operatorname{ev}_{t_i}$构成对偶基（@prop:dual-lagrange）。因此$p = \sum_i p(t_i) l_i$，而每个泛函（例如积分）都是$\sum_i \Lambda(l_i) \operatorname{ev}_{t_i}$。这就给出了求积法则的权重，例如辛普森法则的$\frac16, \frac23, \frac16$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V^{*}$ | 向量空间的对偶空间 | @sec:dual-functionals |
| $\operatorname{ev}_{t}$ | 在某点或某向量处的取值，作为函数泛函 | @sec:dual-functionals |
| $V^{**}$ | 一个向量空间的二重对偶 | @sec:dual-double-dual |
| $W^0$ | 一个子空间的消去算子 | @sec:dual-annihilators |
| $T'$ | 一个线性映射的对偶映射 | @sec:dual-map |
