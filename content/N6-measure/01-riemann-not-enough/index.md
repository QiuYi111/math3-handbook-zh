---
title: 为什么黎曼积分不够
---

把曲线下的面积加起来有两种方法。@fig:riem-opening对$[0, 1]$上的同一函数展示了这两种方法。黎曼把定义域切成小段，在每段上放一根柱子。勒贝格把值域切成薄层，对每一层问：使函数图像到达这一层的$x$组成的集合有多大。在右图中，满足$0.6 \le f < 0.8$的集合已经是三个区间的并；对不那么规则的函数，它可能是一个任何区间列表都描述不了的集合。要把各层加起来，就必须知道这类集合的大小。本卷建立这个概念，以及随之而来的积分。

::: figure fig:riem-opening {fig=n6-riem-opening width=0.95}
函数$f(x) = \frac12 + \frac14 \sin 2\pi x + 0.17 \sin(6\pi x + \frac12)$在$[0, 1]$上。左图：黎曼把定义域分成十段，在每段上放一个高度等于左端点处$f$的矩形。右图：勒贝格用水平线$0.2$、$0.4$、$0.6$和$0.8$把值域切开。在每一层中，阴影矩形立在满足$f$达到该层顶端的集合上。轴上的粗线标出集合$\{0.6 \le f < 0.8\}$，它由三个区间组成。
:::

N1 中的黎曼积分在极限方面很弱。N3 修补了区间上的极限，但它只能度量区间。

本章从黎曼积分所丧失的极限（@sec:riem-limits、@sec:riem-n3）出发。对值域切片（@sec:riem-slicing）引出一个愿望清单：为$\mathbb{R}$的所有子集规定长度（@sec:riem-length）；而维塔利集（@sec:riem-vitali）和巴拿赫–塔斯基悖论（@sec:riem-paradoxes）说明这是做不到的。出路是只度量部分集合，@sec:riem-plan给出了通往勒贝格微分定理的路线。

## 目标

学完本章后，你可以：

- 给出黎曼可积函数列的极限，但极限不是黎曼可积的；
- 证明可数个实数组成的集合测度为零；
- 由水平集的大小计算勒贝格和；
- 列出包含$\mathbb{R}$的所有子集的长度清单。
- 构造一个维塔利集，并证明没有任何长度能对所有子集满足愿望清单；
- 陈述巴拿赫-塔斯基悖论，并绘制其背后的自由群。

## 预备知识

从 N1 中你需要黎曼积分（@def:riemann-integrable，@thm:riemann-criterion）、狄利克雷函数（@prop:ri-dirichlet）以及一致极限的积分（@thm:uniform-limit-integral）。从 N3 中你需要零测集（@def:leb-measure-zero，@prop:leb-countable-union，@thm:leb-interval-not-null）、勒贝格准则（@thm:leb-criterion）、胖康托集（@prop:leb-fat-cantor）、距离 $d_1$ 及其不完备性（@eq:leb-d1，@prop:leb-l1-not-complete），以及瑞斯积分（@def:leb-integral）。从 F1 中你需要可数集（@def:countable，@thm:rationals-countable）和等价类，从 F3 中你需要选择公理（@def:zfc-choice）。
