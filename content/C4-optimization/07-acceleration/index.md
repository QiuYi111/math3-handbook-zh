---
title: 涅斯捷罗夫加速法
---

第六章以一种缓慢的方法结束。在谷底@eq:gdes-valley与$\kappa = 100$之间，即$f(x, y) = \frac12 (x^2 + 100 y^2)$，采用步长为$1/L$的梯度下降法，需要$653$步从$(1, 1)$降至$f$以下$10^{-6}$。每增加一位精度，大约需要$\kappa$步（@cor:gdes-iteration-count）。

1964年，B. T. Polyak 提出为迭代过程赋予记忆功能@polyak1964。一个滚动的球会保持其速度，只有斜率会改变速度。同样地，新的步长可以重复上一步长的一部分，$x_{k+1} - x_k \approx \beta (x_k - x_{k-1})$，并加上梯度步长。1983年，Yu. Nesterov 发现了这一思想的一个变体，该方法适用于所有光滑凸函数@nesterov1983。他的方法每位需要约$\sqrt{\kappa}$步，而不是$\kappa$步，如@fig:nest-opening所示。

::: figure fig:nest-opening {fig=c4-nest-opening width=0.8}
在山谷$\frac12 (x^2 + 100 y^2)$上，从$(1, 1)$出发的三种方法都使用大小为$1/L = 1/100$的梯度步长。这样的步长会一次消除$y$，因此图中画出第一坐标$x_k$，也就是沿山谷底部的位置，随$k$的变化。梯度下降进展缓慢：$x_{100} = 0.99^{100} = 0.366$。取固定动量$\frac{9}{11}$（见@sec:nest-strong）的涅斯捷罗夫方法快速而平稳地下降。取动量$(t_k - 1)/t_{k+1}$（见@sec:nest-method）的涅斯捷罗夫方法会越过最小值，在$k = 49$时降到$-0.107$，然后稳定下来。这三种方法分别经过$653$、$84$和$100$步，就把$f$降到$10^{-6}$以下（`TestCounts`）。
:::

接下来有两个问题。第一，只看梯度的方法最快能有多快？我们证明，在凸的$L$-光滑函数上，这类方法都达不到比$1/k^2$更快的阶，并构造出说明这一点的函数。第二，哪种方法能达到这个阶？涅斯捷罗夫的方法能达到，只差一个常数因子。

@sec:nest-heavy-ball 研究了 Polyak 的重球法。在二次函数上其收敛速率是 $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$，但在其他函数上可能无法收敛。@sec:nest-lower-bounds 定义了仅使用梯度的方法，并利用 Nesterov 的最坏函数证明了下界。@sec:nest-method 提出了 Nesterov 的方法及其收敛速率。@sec:nest-strong 讨论了具有常数动量的强凸函数。@sec:nest-restart 在 $f$ 上升时重启方法，讨论了梯度误差的影响，并将该方法与微分方程联系起来。@sec:nest-link-c1 通过 C1 的切比雪夫多项式解释了速率 $\sqrt{\kappa}$，并将这些方法与共轭梯度法进行比较。

程序位于`examples/C4/accel/`中，并复用了第6章的`examples/C4/gradient/`。每个图形均由位于`figs/C4/`中的程序绘制，该程序会检查其数值。

## 目标

学完本章后，你可以：

- 写出重球法和涅斯捷罗夫方法，并说明每一步的代价；
- 由$2 \times 2$矩阵的特征值求重球法在二次函数上的收敛速率，并选取其参数；
- 写出只看梯度的方法模型，并用涅斯捷罗夫的最坏函数证明下界$3L \lVert x_0 - x^* \rVert^2 / (32 (k + 1)^2)$；
- 证明涅斯捷罗夫方法的速率$2L \lVert x_0 - x^* \rVert^2 / (k + 1)^2$，证明中构造一个沿迭代序列下降的函数；
- 证明强凸函数的速率$(1 - 1/\sqrt{\kappa})^k$，并计算达到给定容差所需的步数；
- 当$f$上升时重启该方法，并解释为什么加速法对梯度误差敏感；
- 将动量与切比雪夫多项式及共轭梯度法联系起来。

## 预备知识

你需要第二章：$L$-光滑函数（@def:cvxf-l-smooth），强凸函数（@def:cvxf-strongly-convex），一阶条件（@thm:cvxf-first-order）以及下降引理（@thm:cvxf-descent-lemma）及其推论@eq:cvxf-sufficient-decrease。你需要第六章：固定步长的梯度下降法，其对凸函数的收敛速率$L \lVert x_0 - x^* \rVert^2 / (2k)$（@thm:gdes-convex-rate），以及在强凸性下的线性收敛速率（@thm:gdes-strong-rate）。从A2部分你需要谱半径和格尔福德公式（@thm:man-gelfand），以及克雷洛子空间（@def:nla-krylov-subspace）。链接部分使用N3中的切比雪夫多项式以及C1的界@thm:itm-cg-chebyshev。
