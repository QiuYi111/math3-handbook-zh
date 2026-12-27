---
title: 不需压缩映射的不动点
---

压缩映射原理要求一个统一的常数$L < 1$，@ex:cmap-no-fixed-point说明较弱的条件$d(f(x), f(y)) < d(x, y)$在$\mathbb{R}$上不够。但在紧空间上就足够了。

::: proposition prop:cmap-edelstein (埃德尔斯坦定理)
设$X$为非空紧度量空间，且$f \colon X \to X$满足
$$ d(f(x), f(y)) < d(x, y) \qquad \text{for all } x, y \in X \text{ with } x \ne y . $$
则$f$恰有一个不动点$p$，并且对每个$x_0 \in X$，迭代点列$f^n(x_0)$都收敛到$p$。
:::

::: proof
映射$f$是利普希茨映射，常数为$1$，因此它连续，$g(x) = d(x, f(x))$也连续。由@thm:mcont-extreme-value，$g$在某点$p$处取得最小值。若$f(p) \ne p$，则
$$ g(f(p)) = d(f(p), f(f(p))) < d(p, f(p)) = g(p) , $$
这与$p$的选取矛盾。所以$f(p) = p$。若$q$是另一个不动点，则$d(p, q) = d(f(p), f(q)) < d(p, q)$，除非$p = q$。迭代点列的收敛性见@exr:cmap-edelstein-iterates。
:::

::: lean prop:cmap-edelstein
:::

该定理未给出收敛速度，迭代过程可能很慢。

::: example ex:cmap-sine (正弦函数的迭代点)
设 $f = \sin$ 在 $X = [0, 1]$ 上。由中值定理，$|\sin x - \sin y| = |\cos \xi| \, |x - y|$ 对某个位于 $x$ 与 $y$ 之间的 $\xi$ 成立，且 $|\cos \xi| < 1$ 除非 $\xi = 0$。因此 $|\sin x - \sin y| < |x - y|$ 对于 $x \ne y$ 成立，迭代序列收敛于不动点 $0$。由于 $\sin'(0) = 1$，正弦函数在 $[0, 1]$ 上不是压缩映射。由 $x_0 = 1$ 知，数值 $x_{10}$、$x_{100}$ 和 $x_{1000}$ 约为 $0.463$、$0.169$ 和 $0.0546$。它们接近 $\sqrt{3/n}$，误差以 $n^{-1/2}$ 的速度缩小，而非以 $L^n$ 的速度缩小。
:::

## 布劳威尔定理

第六章利用介值定理（@ex:mcon-fixed-point）为每个连续映射$f \colon [0, 1] \to [0, 1]$找到了一个不动点。无需对距离提出任何条件。代价是，不动点不一定唯一，例如对于恒等映射的情况；而且迭代过程也不一定能够找到它。对于$f(x) = 1 - x$，由$x_0 = 0$产生的迭代在$0$和$1$之间来回跳动，而不动点是$\tfrac12$。

这个区间是$\mathbb{R}$的闭单位球。布劳威尔证明了在每一维中都成立[@brouwer1911]。

::: theorem thm:cmap-brouwer (布劳威尔不动点定理)
设$\bar B$为$\mathbb{R}^n$中的闭单位球。每个连续映射$f \colon \bar B \to \bar B$都有一个不动点。
:::

$n \ge 2$的证明需要本卷没有建立的工具。拓扑学卷G1用基本群证明$n = 2$的情形，用同调证明一般情形。这个结果是球的一个拓扑性质（@def:mcont-topological-property），所以凡是与$\bar B$同胚的集合都成立，比如闭正方形或闭三角形。泛函分析卷N7把它推广到巴拿赫空间中的紧凸集，这就是肖德定理，并用它研究右端连续但不满足利普希茨条件的微分方程。布劳威尔定理只保证存在性，它的证明并不给出一般情况下快捷的求解方法。

::: check chk:cmap-beyond
1. $f(x) = \sqrt{x^2 + 1}$是否满足@prop:cmap-edelstein在$[0, 10]$上的条件？为何该命题不适用？
2. 给出一个将$[0, 1]$映射到自身的连续函数，且恰好有三个不动点。
3. 每个将圆映射到自身的连续函数是否有不动点？
:::

## R^n 中的收缩 {#sec:cmap-link-n2 link=N2}

N2 证明了$\mathbb{R}^n$中闭集上的压缩映射不动点定理（@thm:contraction-rn）。$\mathbb{R}^n$中的闭集是完备的，所以这就是@thm:cmap-banach的情形$X = E$，证明方法相同。N2 根据闭球上导数的界得到了压缩常数（@prop:inv-derivative-contraction），并用这个原理证明了反函数定理（@thm:inverse-function）。证明的方法是，把$f(x) = y$的解看作映射$x \mapsto x + Df(a)^{-1} (y - f(x))$在小球上的不动点。第11章对 Banach 空间之间的映射重复了这个证明，涉及的映射是@cor:cmap-invertible-open，它是导数的逆。
