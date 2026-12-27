---
title: 伴随算子与有界算子的谱
---

方阵$A$可逆当且仅当$A x = 0$仅对$x = 0$成立。因此，对除$A$的有限多个特征值以外的所有复数$z$，$z - A$都可逆。对于无限维空间上的算子$T$，$z - T$可以是一一的，却没有有界逆。使$z - T$没有有界逆的数$z$的集合，就是$T$的谱。@fig:sptr-opening画出了第3章四个算子的谱。

::: figure fig:sptr-opening {fig=n7-sptr-opening width=0.95}
第四章四个算子在复平面上的谱，以单位圆为参考。右移算子$S$作用于$\ell^2$：闭单位圆盘。乘法算子$M$作用于$L^2[0, 1]$：线段$[0, 1]$。Volterra算子$V$：点$0$。弦上的算子$K$：对应于$n = 1, 2, \ldots$的点$1/(n^2 \pi^2)$，以及它们的极限$0$。
:::

三个算子$S$、$M$和$V$没有特征值，但每个算子的谱均不为空。在复Banach空间上，有界算子$X \ne \{0\}$的谱是一个非空的紧集，其最大模是$\lVert T^n \rVert^{1/n}$的极限。在希尔伯特空间中，伴随算子$T^*$增加了更多的结构。自伴算子的谱是实数，位于单位球上$\langle x, T x \rangle$的下确界与上确界之间。

## 本章目标

学完本章后，你能够：

- 构造希尔伯特空间与巴拿赫空间上有界算子的伴随算子，并计算第三章各算子的伴随算子；
- 求算子的谱，并将其分为点谱、连续谱和残余谱。
- 借助预解恒等式及预解式在圆周上的平均值，证明谱是紧集且非空；
- 用盖尔凡德公式计算谱半径，并求多项式作用于$T$后所得算子的谱；
- 利用数值域定位自伴算子或正规算子的谱；
- 说明移位算子是在哈代空间上乘以$z$，并用布拉施克积分解有界全纯函数。

## 先决条件

从A2中你需要矩阵的伴随（@thm:cip-adjoint-exists）、自伴矩阵与正规矩阵（@thm:cip-self-adjoint-real、@def:spec-normal）以及矩阵的盖尔凡德公式（@thm:man-gelfand）。从N2中你需要格林定理（@thm:green-general），从N3中你需要诺伊曼级数（@prop:cmap-neumann、@cor:cmap-invertible-open）。从N5中你需要刘维尔定理（@thm:cif-liouville）与布拉施克积（@thm:ent-blaschke-condition）。从前几章中你需要里斯-弗雷歇定理（@thm:hilb-riesz-frechet）、第三章的四个算子（@sec:bop-examples）、第四章的范数泛函（@thm:hahn-norming）以及有界逆定理（@thm:omap-bounded-inverse）。

从本章起，标量为复数。空间$L^2[0, 1]$与$\ell^p$现在由复值函数和复值序列组成，$V$、$S$、$M$、$K$对它们的作用公式不变。第3章至第5章的结论对复标量同样成立，证明也相同。哈恩-巴拿赫定理的复数形式为@thm:hahn-complex，@thm:hahn-norming的复数形式为@exr:hahn-complex-real。内积$\langle x, y \rangle$关于$y$线性，关于$x$共轭线性，与A2中相同。巴拿赫空间$X$是复空间，且$X \ne \{0\}$；$I$是$X$上的恒等算子。我们记$z - T$表示$z I - T$。
