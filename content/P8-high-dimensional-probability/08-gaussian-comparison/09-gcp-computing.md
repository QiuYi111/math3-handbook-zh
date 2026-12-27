---
title: 计算一个宽度
---

大多数集合没有计算$w(T)$的公式。但若$T$是有限集，则对$g$的一次抽样，只需遍历各点一遍，就得到$\sup_{t \in T} \langle g, t \rangle$的一个值。许多这样的值的均值接近$w(T)$，而集中不等式给出误差的大小。

::: algorithm alg:gcp-width (有限集或多面体的宽度)
1. 给定点$t_1, \ldots, t_V \in \mathbb{R}^n$、样本数$K$以及$0 < \delta < 1$
2. 令$y$为包含所有$t_i$且各边平行于坐标轴的最小盒子的中心
3. 令$r = \max_i \lvert t_i - y \rvert$，并令$s = 0$
4. 重复 $K$ 次
5. | 抽取$\mathbb{R}^n$中的标准高斯向量$g$
6. | 将$\max_i \langle g, t_i - y \rangle$加到$s$上
7. 返回估计值 $s/K$ 和误差条 $r \sqrt{2 \log(2/\delta)/K}$
:::

这些点可以是一个多面体的顶点，因为多面体的宽度等于其顶点集合的宽度（@prop:gcp-width）。计算量约为$K V n$次乘法。

::: proposition prop:gcp-error-bar (误差界) {lean="none: rests on thm:lsi-herbst"}
以至少$1 - \delta$的概率，@alg:gcp-width的结果满足$\lvert s/K - w(T) \rvert \le r \sqrt{2 \log(2/\delta)/K}$。
:::

::: proof
对于$r = 0$所有点都一致，且两边均为$0$。设$r > 0$。函数$q(x) = \max_i \langle x, t_i - y \rangle$是$r$-Lipschitz的，并由@prop:gcp-width的规则2得出$\mathbb{E} q(g) = w(T)$。该估计是关于$(x_1, \ldots, x_K) \in \mathbb{R}^{nK}$的$\frac1K \sum_{k=1}^K q(x_k)$。将$x_k$改变$z_k$，其变化最多为$\frac rK \sum_k \lvert z_k \rvert \le \frac r{\sqrt K} \big( \sum_k \lvert z_k \rvert^2 \big)^{1/2}$。因此它是$\frac r{\sqrt K}$-Lipschitz的。由@thm:lsi-herbst可知，误差大于$\eta$的概率至多为$2 e^{-K \eta^2/(2 r^2)}$，这即是误差栏的$\delta$。
:::

误差界与点数、维数无关。下表是四组已知宽度的集合各做一次运行的结果，其中$K = 10{,}000$，$\delta = 0.01$。所有点的下界为@eq:gcp-separated，最小的距离为$\varepsilon$。上界由@prop:gcp-width-table得到，为$r \sqrt{2 \log V}$。

| 集合 | $V$ | 下界 | $w(T)$ | 估计值 | 误差区间 | 上界 |
|---|---|---|---|---|---|---|
| $\mathbb{R}^{10}$的标准正交基 | $10$ | $1.539$ | $1.539$ | $1.561$ | $0.051$ | $3.393$ |
| $\ell^1$球在$\mathbb{R}^{100}$中的顶点 | $200$ | $2.746$ | $2.747$ | $2.745$ | $0.033$ | $3.255$ |
| $[-1, 1]^{10}$的顶点 | $1{,}024$ | $4.594$ | $7.979$ | $7.980$ | $0.103$ | $11.774$ |
| 圆上具有相等角度的点 | $100$ | $0.111$ | $1.253$ | $1.262$ | $0.033$ | $3.035$ |

前两个下界是不错的，因为其中任意两点的距离都相同或几乎相同。圆上的点具有较小和较大的距离。其中三个点的距离至少为$1.72$，从而得到更好的下界$1.030$。

::: check chk:gcp-computing
1. 误差条$0.01$需要多少个样本用于$r = 1$和$\delta = 0.01$？
2. 一个程序在计算$\max_i \langle g, t_i \rangle$时省略了中心$y$。平均值是否仍为$w(T)$？远离$0$的点的误差棒会发生什么变化？
:::
