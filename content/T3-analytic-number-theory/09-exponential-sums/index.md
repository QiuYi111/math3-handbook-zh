---
title: 指数和
---

在平面上以步长1行走。第$n$步的方向是角度$2\pi x_n$，其中$x_1, x_2, \dots$是实数序列。走完$N$步后，你位于点$\sum_{n \le N} e(x_n)$，其中$e(x) = e^{2\pi i x}$。@fig:anex-opening展示了三条这样的路径，每条1000步。三条路径都取同一个数$\alpha = \frac{\sqrt 5 - 1}{2}$。

::: figure fig:anex-opening {fig=t3-anex-opening width=0.98}
$e(n\alpha)$、$e(n^2\alpha)$和$e(p\alpha)$分别在前1000个整数$n$和前1000个素数$p$上的部分和。黑点是起点，空心点是终点。三图比例不同：左侧线段长度为1，另两图中长度为10。
:::

第一条路径始终留在半径小于1的圆盘内。另外两条看起来像随机步长的行走：走完1000步后，第二条距起点32.8，且$\sqrt{1000} = 31.6$。但这里没有任何随机性，我们要证明路径始终靠近其起点。

数论中有许多误差项都是这类和：狄利克雷除数问题的误差项、$\zeta(\frac12 + it)$的大小，以及数列$p\alpha$模1的分布。对$N$项，平凡界是$N$；对它每改进一点，就得到一个定理。

## 目标

学完本章后，你可以：

- 用韦伊差分法和范德科普导数判别法估计和式；
- 证明$\zeta(\frac12 + it) = O(t^{1/6} \log t)$、利特尔伍德的无零点区域，以及除数问题和圆问题中的指数$\frac13$；
- 用沃恩恒等式估计素数上的和，并证明对无理数$\alpha$，$p\alpha$模1均匀分布；
- 估计一个克卢斯特曼和与一个不完全和；
- 用一百万项计算这类和。

## 预备知识

第1、2、6章用到部分求和（@thm:ands-partial-summation）、关于$\zeta(s)$的一个有限和（@lem:anzf-approximation）以及@thm:anzr-general-region。第9.7节用到第8章的西格尔–瓦尔菲什定理。T1中用到算术函数的卷积（@def:arf-convolution）、切比雪夫界（@thm:cheb-bounds）和渐近分数（@thm:cfr-error）。

用$\lVert x \rVert$表示实数$x$到最近整数的距离。于是$0 \le \lVert x \rVert \le \frac12$、$\lVert -x \rVert = \lVert x \rVert$和$\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$。
