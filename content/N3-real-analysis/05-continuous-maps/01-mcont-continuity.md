---
title: 一点处的连续性
---

本章中，$X$和$Y$是度量空间，度量分别为$d_X$和$d_Y$。当无歧义时，两者都记作$d$。映射$f \colon X \to Y$把$X$中的每个点对应到$Y$中的一个点。

::: definition def:mcont-continuous (连续映射)
映射$f \colon X \to Y$在点$x \in X$处连续，是指对每个$\varepsilon > 0$，都存在一个$\delta > 0$，使得
$$ d_Y(f(x'), f(x)) < \varepsilon \quad \text{for all } x' \in X \text{ with } d_X(x', x) < \delta . $$
映射$f$在$X$的每一点连续时，是一个**连续映射**。
:::

::: lean def:mcont-continuous
:::

在球的语言中，当每个球$B(f(x), \varepsilon)$都包含关于$x$的某个球的像$f(B(x, \delta))$时，称$f$在$x$处连续。对于定义在实数集上的函数，以距离$|x - y|$为度量，这便是N1（@def:continuous-at）的定义。数$\delta$可能依赖于$\varepsilon$以及点$x$。

在$x$处的连续性只考察$x$附近的点。因此，当$x$是$X$（@def:mtop-isolated-point）的孤立点时，$X$上的每个映射都在$x$处连续：对每个$\varepsilon$，一个只包含$x$的球$B(x, \delta)$就可以。特别地，具有离散度量的空间上的每个映射都是连续的。每个常值映射都是连续的，$X$的恒等映射也是连续的。

## 序列形式

在 N1 中，函数在$x$处连续，当且仅当它把每个收敛于$x$的数列都映成收敛于$f(x)$的数列（@cor:cont-sequential）。证明只用到距离，因此可以照搬过来。

::: proposition prop:mcont-sequential (序列的连续性)
一个映射$f \colon X \to Y$在$x \in X$处连续，当且仅当$f(x_n) \to f(x)$对于每一个序列$(x_n)$的$X$，满足$x_n \to x$。
:::

::: proof
设$f$在$x$处连续，设$x_n \to x$，并设$\varepsilon > 0$。按@def:mcont-continuous选取$\delta$，再取$N$，使得对$n \ge N$有$d(x_n, x) < \delta$。当$n \ge N$时，得到$d(f(x_n), f(x)) < \varepsilon$。因此$f(x_n) \to f(x)$。

反过来，设$f$在$x$处不连续。那么存在某个$\varepsilon > 0$，使得没有$\delta$。因此对每个$n$，$\delta = 1/n$都不成立，于是存在点$x_n$，满足$d(x_n, x) < 1/n$和$d(f(x_n), f(x)) \ge \varepsilon$。序列$(x_n)$收敛于$x$，而$(f(x_n))$不收敛于$f(x)$。
:::

::: lean prop:mcont-sequential
:::

序列形式使组合连续映射的规则变得简洁。

::: proposition prop:mcont-composition (复合与运算)
1. 设$f \colon X \to Y$在$x$处连续，且$g \colon Y \to Z$在$f(x)$处连续，其中$Z$是度量空间。则$g \circ f$在$x$处连续。因此，两个连续映射的复合仍是连续的。
2. 设$f, g \colon X \to \mathbb{R}$在$x$处连续。则$f + g$、$fg$、$\max(f, g)$和$\min(f, g)$在$x$处连续，当$g$无零点时，$f/g$也连续。
:::

::: proof
1. 设$x_n \to x$。由@prop:mcont-sequential得$f(x_n) \to f(x)$，再由@prop:mcont-sequential得$g(f(x_n)) \to g(f(x))$。
2. 设 $x_n \to x$。则 $f(x_n) \to f(x)$ 和 $g(x_n) \to g(x)$，且实数列的极限运算法则可得 $f(x_n) + g(x_n)$、$f(x_n) g(x_n)$ 和 $f(x_n)/g(x_n)$ 的极限。对于最大值，使用 $\max(a, b) = \tfrac12 (a + b + |a - b|)$ 和绝对值的连续性。
:::

::: lean prop:mcont-composition
:::

## 例子

第一批例子来自度量本身。它们都满足形如$d(f(x), f(y)) \le L\, d(x, y)$的不等式。这样的映射连续，在每一点都可取$\delta = \varepsilon / L$。@sec:mcont-uniform称这些映射为 Lipschitz 映射。

::: example ex:mcont-distance (距离)
设$A$是$X$的非空子集。映射$x \mapsto d(x, A)$从$X$到$\mathbb{R}$连续，因为由@prop:ms-distance-to-set-lipschitz得$|d(x, A) - d(y, A)| \le d(x, y)$。当$A = \{ p \}$时，映射$x \mapsto d(x, p)$连续。因此，开球$B(p, r)$和闭球分别是该连续函数小于$r$和至多$r$的点集。
:::

::: example ex:mcont-coordinates (坐标与映入$\mathbb{R}^m$的映射)
坐标映射$x \mapsto x_j$从$\mathbb{R}^m$到$\mathbb{R}$连续，因为$|x_j - y_j| \le d_2(x, y)$。由@prop:mcont-composition，$x_1, \dots, x_m$中的每个多项式都是$\mathbb{R}^m$上的连续函数，每个多项式的商在分母不为零处也是连续函数。从$X$到$\mathbb{R}^m$的映射$f = (f_1, \dots, f_m)$连续，当且仅当每个$f_j$都连续。一个方向由与坐标映射的复合得到，另一个方向由$d_2(f(x), f(y)) \le \sum_j |f_j(x) - f_j(y)|$得出。
:::

接下来的两个例子是空间$C[a, b]$上的映射，该空间由$[a, b]$上的连续函数组成。其中的点是函数，下面每个映射都把函数对应到一个数。第 1 章给这个空间两种度量：一致距离$d_\infty$和积分距离$d_1$（@thm:ms-uniform-distance、@prop:ms-l1-distance和@eq:ms-l1-uniform）。

::: example ex:mcont-evaluation (某点处的取值)
固定$t \in [a, b]$，令$e_t(f) = f(t)$，其中$f \in C[a, b]$。对于一致距离，$|e_t(f) - e_t(g)| = |f(t) - g(t)| \le d_\infty(f, g)$，所以$e_t$连续。

对于积分距离$d_1$，映射$e_t$在任何点都不连续。设$g_n$为帐篷函数：它在$g_n(t) = 1$处取值为 1，之后线性下降到$t \pm 1/n$处的$0$，并且在两端之外取值为$0$。于是$d_1(g_n, 0) \le 1/n$，所以当$d_1$时$g_n \to 0$，而对每个$n$都有$e_t(g_n) = 1$。因此$e_t$在$0$处不连续；在$g_n$上加一个固定的$f$，就说明在$f$处也是如此。
:::

所以同一个映射可能对一种度量连续，对另一种度量不连续。$d_1(f, g)$很小，仍可以允许一个高而窄的$f - g$尖峰，而在$t$处取值就能看到这个尖峰。

::: example ex:mcont-integral (积分)
设$I(f) = \int_a^b f(t)\, dt$，其中$f \in C[a, b]$。那么
$$ |I(f) - I(g)| \le \int_a^b |f(t) - g(t)|\, dt = d_1(f, g) \le (b - a)\, d_\infty(f, g) . $$
所以$I$对两种度量都连续。对$d_\infty$的积分连续性，是 N1 中一致极限的积分定理的一种形式（@thm:uniform-limit-integral）。
:::

::: check chk:mcont-continuity
1. 证明从$\mathbb{R}^2$到$\mathbb{R}$的映射$(x, y) \mapsto x^2 y - \sin(xy)$是连续的。
2. 设$f(x) = 1$，其中$x \ge 0$；设$f(x) = 0$，其中$x < 0$。求数列$x_n \to 0$，使$f(x_n) \not\to f(0)$。$f$限制在$\mathbb{Z}$上是否连续？
3. 证明从带有$d_\infty$的$C[a, b]$到$\mathbb{R}$的映射$f \mapsto \max_{[a, b]} f$连续。
:::
