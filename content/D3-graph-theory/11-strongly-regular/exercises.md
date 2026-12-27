---
title: 练习
---

::: exercise exr:srg-check-parameters {level=1 compute=true}
判断下列哪些图是强正则图，并给出是强正则图的那些图的参数：圈$C_6$、立方体图$Q_3$、完全二部图$K_{4,4}$，以及$K_{3,3}$的线图。用`Parameters`在`examples/D3/srg`中验证你的答案。
:::

::: exercise exr:srg-degree-two {level=1}
找出所有度数为2的连通强正则图。
:::

::: exercise exr:srg-squares-29 {level=1 compute=true}
列出模 29 的平方数，并给出 $P(29)$的参数及其特征值。用程序验证参数。
:::

::: exercise exr:srg-rook-line-graph {level=2}
证明$m \times m$棋盘的车图是$K_{m,m}$的线图。哪个图的线图是$T(m)$？
:::

::: exercise exr:srg-clebsch {level=2 compute=true}
兰兰图的顶点是长度为4的16个二进制词，两个词相邻当且仅当它们在恰好一个位置上不同，或在所有四个位置上都不同。

1. 证明其参数为$(16, 5, 0, 2)$的强正则性。
2. 证明一个顶点的邻居所诱导的图中没有边，并且距离为2的10个顶点诱导出彼得森图。
3. 用程序验证这两个事实。
:::

::: exercise exr:srg-families-spectra {level=2}
1. 证明$m \times m$棋盘的车图的特征值为$2(m - 1)$、$m - 2$和$-2$，重数分别为$1$、$2(m - 1)$和$(m - 1)^2$。
2. 证明$T(m)$的特征值为$2(m - 2)$、$m - 4$和$-2$，重数分别为$1$、$m - 1$和$m(m - 3)/2$。
:::

::: exercise exr:srg-disconnected {level=2}
设$G$为强正则图，其参数为$(n, k, a, c)$。

1. 证明$G$连通当且仅当$c > 0$，且此时它的直径为2。
2. 证明：若$c = 0$，则$G$是若干个互不相交的$K_{k + 1}$的并。
3. 证明：$G$的补图连通当且仅当$c < k$。描述当$c = k$时$G$的情形。
:::

::: exercise exr:srg-minus-one {level=2}
设 $p$ 为质数，且 $p \equiv 3 \pmod 4$ 成立。证明 $-1$ 不是模 $p$ 的平方数。使用费马小定理（@thm:fermat-little）。
:::

::: exercise exr:srg-converse {level=3}
设$G$是一个连通的$k$-正则图，且恰好有三个不同的特征值。证明$G$是强正则图。从@exr:gmx-three-eigenvalues的第二部分出发。
:::

::: exercise exr:srg-paley-tournament {level=3}
设$p$为素数，且$p \equiv 3 \pmod 4$。若$y - x$是模$p$的非零平方，则从$x$向$y$画一条弧。

1. 证明这得到一个锦标赛，其中每个顶点的出度都是$(p - 1)/2$。
2. 证明：对任意两个顶点$x$和$y$，恰有$(p - 3)/4$个顶点$z$，使$x$和$y$都向它发出弧。
:::

::: exercise exr:srg-infinite-friendship {level=3}
设 $G_0 = C_5$。对于 $i \ge 0$，以如下方式从 $G_i$ 构造 $G_{i + 1}$：对 $G_i$ 中任意两个没有公共邻居的顶点，在 $G_i$ 中添加一个新顶点，使其与这两个顶点相邻。设 $G$ 为所有 $G_i$ 的并集。证明 $G$ 是一个无限友谊图，且不是风车图。
:::

::: exercise exr:srg-hs-girth {level=3 compute=true}
由@sec:srg-moore中的五边形和五角星构建霍夫曼-辛顿图。用程序验证该图具有参数$(50, 7, 0, 1)$且圈长为5。再利用界@eq:gmx-ratio-bound证明其不存在超过15个顶点的独立集。
:::

::: exercise exr:srg-hs-paper {level=4}
A. J. Hoffman和R. R. Singleton也研究了直径为3的Moore图[@hoffmansingleton1960]。这样的图是$k$-正则的，直径为3，围长为7，有$1 + k + k(k - 1) + k(k - 1)^2$个顶点。阅读他们关于唯一一个是$C_7$的证明，并把它对特征值的使用与@thm:srg-hoffman-singleton比较。
:::

::: exercise exr:srg-bose-paper {level=4}
R. C. Bose引入了“强正则图”这一术语[@bose1963]。找出他的定义和参数关系@eq:srg-relation的形式，并解释部分几何如何给出强正则图。
:::

::: exercise exr:srg-huneke-paper {level=4}
C. Huneke给出了一个不使用特征值的友谊定理证明[@huneke2002]。设$G$是$k$-正则友谊图，且$k \ge 3$，所以$A^2 = (k - 1)I + J$，$n = k^2 - k + 1$。

1. 设$p$为一个整除$k - 1$的素数。证明$A^p \equiv J \pmod p$逐项成立，并推导出$\operatorname{tr} A^p \equiv 1 \pmod p$。
2. 证明长度为$p$的闭途径的个数是$p$的倍数，方法是将每条途径旋转。
3. 推出$k - 1$没有素因子，并完成证明。
:::

::: exercise exr:srg-ers-paper {level=4}
P. Erdős、A. Rényi和V. T. Sós以另一种形式给出了友谊定理[@erdos1966]。如果一个有限图中任意两个顶点都由一条长度为2的途径相连，且图中没有4圈，那么该图由若干个共用一个顶点的三角形组成。证明这种形式等价于@thm:srg-friendship。然后在他们的论文中找到该定理，并把他们的证明与我们的证明比较。
:::
