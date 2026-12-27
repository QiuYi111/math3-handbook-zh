---
title: 本章小结
---

- $\mathbb{P}^n$中的点是$k^{n + 1}$中过$0$的直线（@def:pvar-space）。$n + 1$个标准仿射部分$x_i \ne 0$覆盖$\mathbb{P}^n$，每一部分都是$\mathbb{A}^n$的一个副本，并带有其拓扑（@prop:pvar-pieces）。椭圆、抛物线和双曲线是同一个圆锥曲线的三种视角（@prop:pvar-three-views）。
- 维数分别为$r$和$s$且满足$r + s \ge n$的线性子空间总是相交（@prop:pvar-linear）。
- 射影簇是若干次式的同时零点集，其理想是齐次的。关于射影簇的命题可由关于仿射锥的命题推出（@prop:pvar-cone）。
- 形式在$\mathbb{P}^n$中没有公共零点，当且仅当它们的理想包含某一固定次数的全部形式。否则$I(V(J)) = \operatorname{rad}(J)$（@thm:pvar-nullstellensatz）。
- 一条直线与一个次数为$d$的超曲面相交，若该超曲面不包含这条直线，则它们至少有一个、至多有$d$个交点（@prop:pvar-line-hypersurface）。
- $X$ 的射影闭包的理想由 $I(X)$ 中所有元素的齐次化生成（@thm:pvar-closure）。仅取一组生成元的齐次化可能不够（@ex:pvar-extra-line）。
- 若$\operatorname{char} k \ne 2$，则两个二次曲面射影等价，当且仅当它们的秩相同（@thm:pvar-quadrics）。
- 扭曲三次曲线是三个二次曲面的零点集，这三个二次曲面生成它的理想（@prop:pvar-twisted-cubic）。其中任意两个相交于该三次曲线和一条直线（@prop:pvar-two-quadrics）。
- 一个射影映射把处于一般线性位置的$n + 2$个点映到处于一般线性位置的$n + 2$个点（@prop:pvar-frames）。恰有一条圆锥曲线经过这样的五个点：其中任意四点都不共线（@prop:pvar-five-points）。
- $\mathbb{P}^n(\mathbb{F}_q)$有$1 + q + \dots + q^n$个点（@prop:pvar-count-space）。秩为$3$的二次曲线在$q$为奇数时有$q + 1$个点（@prop:pvar-count-conic）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{P}^n$ | 域$k$上的射影$n$空间；$\mathbb{P}^n(K)$是域$K$上的同类空间 | @sec:pvar-space |
| $[a_0 : \dots : a_n]$ | 这些齐次坐标所对应的点 | @sec:pvar-space |
| $U_i$ | 标准仿射片 $x_i \ne 0$，带有映到$\mathbb{A}^n$的映射 $\varphi_i$ | @sec:pvar-space |
| $H_\infty$ | 无穷远超平面 $x_0 = 0$ | @sec:pvar-space |
| $\mathbb{P}(W)$ | $W \subseteq k^{n + 1}$中各点构成的线性子空间 | @sec:pvar-space |
| $S_d$ | $S = k[x_0, \dots, x_n]$中次数为$d$的形式构成的空间 | @sec:pvar-varieties |
| $V_{\mathrm{aff}}(J)$ | $J$在$\mathbb{A}^{n + 1}$中的零点集；$V(J)$是它在$\mathbb{P}^n$中的零点集 | @sec:pvar-varieties |
| $C(X)$ | $X$上的仿射锥 | @sec:pvar-varieties |
| $f^{\mathrm{h}}$ | $f$的齐次化 | @sec:pvar-closure |
| $\overline{X}$ | $X$的射影闭包 | @sec:pvar-closure |
