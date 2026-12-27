---
title: 离原点较远的点
---

当$n$很大时，为什么$\lvert g \rvert$几乎是常数？长度的平方是若干独立项之和，
$$ \lvert g \rvert^2 = g_1^2 + \cdots + g_n^2 , \qquad \mathbb{E} \lvert g \rvert^2 = n , \qquad \operatorname{Var} \lvert g \rvert^2 = n \operatorname{Var}(g_1^2) = n (3 - 1) = 2n . $$ {#eq:rvd-square-moments}
这样的和与它的平均值的差是一个$\sqrt n$量级的项。在$n$附近，$\lvert g \rvert^2$改变$s$时，$\lvert g \rvert$约改变$s / (2 \sqrt n)$。所以平方量改变$\sqrt n$的量级时，长度改变$1$的量级。

::: example ex:rvd-gaussian-length (长度的均值和方差)
由@prop:cvar-sphere-area及极坐标（@thm:cvar-polar）可知，$\lvert g \rvert$具有密度$p_n$，
$$ p_n(r) = \frac{\sigma(S^{n-1})}{(2\pi)^{n/2}} \, r^{n-1} e^{-r^2/2} = \frac{r^{n-1} e^{-r^2/2}}{2^{n/2 - 1} \, \Gamma(n/2)} \qquad (r > 0) . $$ {#eq:rvd-length-density}
$r \, p_n(r)$的积分，就是把$n$换成$n + 1$后的同类积分。所以
$$ \mathbb{E} \lvert g \rvert = \sqrt2 \; \frac{\Gamma\big(\frac{n+1}{2}\big)}{\Gamma\big(\frac n2\big)} , \qquad \operatorname{Var} \lvert g \rvert = n - \big( \mathbb{E} \lvert g \rvert \big)^2 . $$ {#eq:rvd-mean-length}

| $n$ | $\sqrt n$ | $\mathbb{E} \lvert g \rvert$ | $\operatorname{Var} \lvert g \rvert$ | 标准差 |
| --- | --- | --- | --- | --- |
| $3$ | $1.732$ | $1.596$ | $0.4535$ | $0.673$ |
| $100$ | $10$ | $9.975$ | $0.4987$ | $0.706$ |
| $1{,}000$ | $31.623$ | $31.615$ | $0.4999$ | $0.707$ |

方差趋于$\frac12$（@exr:rvd-variance-half）。在任何维数下它都小于$1$。
:::

$g$的密度在原点最大，但半径在$r$与$r + dr$之间的球壳，其体积按$r^{n-1}$增长。@eq:rvd-length-density中两个因子的乘积在$r = \sqrt{n - 1}$处最大。当$n$很大时，球内的体积几乎全部集中在球的边界附近。

::: example ex:rvd-ball-shell (球的体积接近其边界)
设$B$为$\mathbb{R}^n$的单位球。半径为$1 - \frac1n$的球体体积为$(1 - \frac1n)^n \, m(B)$。因此，位于边界处厚度为$\frac1n$的壳层占有体积的$1 - (1 - \frac1n)^n$，该值趋近于$1 - \frac1e = 0.632$。对于$n = 1{,}000$，厚度为$0.001$的层占有球体的$63.2$%。
:::

两个独立的高斯向量$g$和$h$的夹角：固定$h$。乘积$\langle g, h \rangle$是若干独立正态变量之和，这个和的方差为$\lvert h \rvert^2$，所以它的量级为$\lvert h \rvert$。余弦是这个乘积除以$\lvert g \rvert \lvert h \rvert$，所以量级为$1/\sqrt n$。当$n = 1{,}000$时，这个量级为$0.032$，夹角为$90$度，标准差为$1.8$度。下一节把高斯分布换成坐标相互独立、服从任意亚高斯分布的随机向量。

::: check chk:rvd-opening
1. 多厚的球壳$1 - t < \lvert x \rvert \le 1$（厚度为$t$）的体积才等于$1{,}000$维单位球体积的一半？
2. 当$n = 2$时，$\lvert g \rvert$最可能取什么值？固定一块很小的区域，$g$最可能出现在哪里？
:::
