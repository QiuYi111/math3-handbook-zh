---
title: 等度连续族
---

$C[0, 1]$中有界闭集不一定紧（@cor:nsp-compact-ball）。函数$x^n$说明了原因。它们都在闭单位球内，并且逐点收敛：在$[0, 1)$上收敛到$0$，在$1$处收敛到$1$。这个极限不连续，因此没有子列一致收敛。@fig:asc-power-functions说明了原因：在$x = 1$附近，图像随$n$增大而变得越来越陡。

::: figure fig:asc-power-functions {fig=n3-asc-power-functions width=0.55}
函数$x^n$定义在$[0, 1]$上，其中$n = 2, 5, 12, 30$且$80$。它们在$x = 1$处都取值为$1$。在阴影带$[1 - \delta, 1]$（其中$\delta = 0.1$）上，后面的函数从几乎为$0$上升到$1$。当$n$更大时，更小的$\delta$会以同样的方式失效。
:::

在$1$处，给定$\varepsilon$的$\delta$随着$n$的增大而缩小。禁止这一现象的条件是：要求存在一个$\delta$，能同时适用于族中的所有函数。

## 定义

设$X$和$Y$为度量空间，设$\mathcal{F}$为一组映射$X \to Y$。我们称$\mathcal{F}$为映射族。

::: definition def:asc-equicontinuous-at (在一点处等度连续)
当对每个$\varepsilon > 0$，都存在一个$\delta > 0$使得（接下来这一条件成立）时，称映射族$\mathcal{F}$在点$x_0 \in X$处**等度连续**。
$$ d_Y(f(x), f(x_0)) < \varepsilon \qquad \text{for all } f \in \mathcal{F} \text{ and all } x \in X \text{ with } d_X(x, x_0) < \delta . $$ {#eq:asc-equicontinuous-at}
:::

::: lean def:asc-equicontinuous-at
:::

::: definition def:asc-equicontinuous (等度连续族)
如果映射族$\mathcal{F}$在$X$的每一点处都等度连续，那么它是一个**等度连续族**。
:::

::: lean def:asc-equicontinuous
:::

@eq:asc-equicontinuous-at中的$\delta$可能依赖于$\varepsilon$和$x_0$，但不依赖于$f$。等度连续族中的每个映射都是连续的。当函数族$\{ f_n : n \ge 1 \}$等度连续时，称序列$(f_n)$等度连续。当$\delta$也不依赖于$x_0$时，就得到一致形式。

::: definition def:asc-uniformly-equicontinuous (一致等度连续族)
当对每个$\varepsilon > 0$，都存在一个$\delta > 0$使得（接下来这一条件成立）时，称映射族$\mathcal{F}$是**一致等度连续**的。
$$ d_Y(f(x), f(x')) < \varepsilon \qquad \text{for all } f \in \mathcal{F} \text{ and all } x, x' \in X \text{ with } d_X(x, x') < \delta . $$ {#eq:asc-uniformly-equicontinuous}
:::

::: lean def:asc-uniformly-equicontinuous
:::

用@def:mcont-modulus的说法，当且仅当$\sup_{f \in \mathcal{F}} \omega_f(\delta) \to 0$（当$\delta \to 0$时）时，该函数族是一致等度连续的。因此，这些映射共享同一个连续模。@fig:asc-equicontinuous-delta展示了三个斜率不超过$1$的函数。宽为$2\delta$、高为$2\varepsilon$的矩形（满足$\delta = \varepsilon$）在每一点处都能容纳每条图像。

::: figure fig:asc-equicontinuous-delta {fig=n3-asc-equicontinuous-delta width=0.7}
三个函数$0.6 \sin(1.5 x + c) + 0.9 c$，其中$c = 0, 1, 2$，斜率不超过$1$。在点$x_0$和$x_1$处，每条图像周围都有一个宽为$2\delta$、高为$2\varepsilon$的矩形，并满足$\varepsilon = 0.3$和$\delta = \varepsilon$。每条图像都从两条竖直边离开其矩形。同一个$\delta$适用于每个函数和每个点。
:::

::: example ex:asc-equicontinuous (等度连续与不等度连续的族)
1. 一个有限的连续映射族是等度连续的。在$x_0$处，取该族中各映射对应的数$\delta$的最小值。
2. 函数$f_n(x) = x^n$在$[0, 1]$上在每个点$x_0 < 1$处等度连续，但在$1$处不等度连续。设$q = (1 + x_0)/2$。在$[0, q]$上，中值定理给出$|x^n - x_0^n| \le n q^{n-1} |x - x_0|$。数$n q^{n-1}$趋于$0$，因此它们有界，设界为$C$。对于$\delta = \min(\varepsilon/C, q - x_0)$，条件@eq:asc-equicontinuous-at对所有$n$成立。在$x_0 = 1$处，令$\delta > 0$，取$n > 1/\delta$和$x = 1 - \tfrac1n$。则$|x - 1| < \delta$且$1 - x^n \ge 1 - e^{-1} > \tfrac12$，因为$(1 - \tfrac1n)^n \le e^{-1}$。所以$\varepsilon = \tfrac12$不存在$\delta$。
3. 函数$f_n(x) = \sin(nx)$在$[0, \pi]$上的任何点处都不等度连续（@exr:asc-equicontinuous-or-not）。函数$\sin(x + n)$在$\mathbb{R}$上的斜率不超过$1$，因此由下一个命题，它们是一致等度连续的。
:::

## 利普希茨族

例子表明可以采用斜率检验。

::: proposition prop:asc-lipschitz-family (具有同一个利普希茨常数的族)
设$L \ge 0$，且每个映射$f \in \mathcal{F}$对所有$x, x' \in X$都满足$d_Y(f(x), f(x')) \le L \, d_X(x, x')$。则$\mathcal{F}$是一致等度连续的。特别地，若区间上的可导函数族对每个$f$都满足$|f'| \le L$，则该函数族是一致等度连续的。
:::

::: proof
设 $\varepsilon > 0$ 和 $\delta = \varepsilon/(L + 1)$。若 $d_X(x, x') < \delta$，则对每个 $f \in \mathcal{F}$ 有 $d_Y(f(x), f(x')) \le L\delta < \varepsilon$。对于定义在区间上的可导函数，中值定理给出 $|f(x) - f(x')| \le L |x - x'|$。
:::

::: lean prop:asc-lipschitz-family
:::

对每个满足$\lVert g \rVert_\infty \le 1$的$g \in C[a, b]$，函数$F_g(x) = \int_a^x g$满足$|F_g(x) - F_g(x')| \le |x - x'|$。因此，由函数$F_g$构成的族是一致等度连续的。又，满足$y' = f(t, y)$和$|f| \le M$的解的斜率不超过$M$，所以同一个这样的方程的解构成一致等度连续族。@sec:asc-peano运用了这一点。

## 紧空间

在紧致空间上，每个连续映射都一致连续（@thm:mcont-heine-cantor）。同样的证明也适用于映射族。

::: theorem thm:asc-uniform-equicontinuity (紧致空间上的等度连续性是一致的)
设$K$为紧致度量空间，$\mathcal{F}$为映射$K \to Y$构成的等度连续族。则$\mathcal{F}$是一致等度连续的。
:::

::: proof
假设不是这样。那么存在一个$\varepsilon > 0$，使得没有任何$\delta$满足@eq:asc-uniformly-equicontinuous。取$\delta = \tfrac1n$，得到点$x_n, x_n' \in K$和映射$f_n \in \mathcal{F}$，使得
$$ d(x_n, x_n') < \tfrac1n \qquad \text{and} \qquad d(f_n(x_n), f_n(x_n')) \ge \varepsilon . $$
空间$K$是序列紧致的（@thm:cpt-sequential-equivalence），因此存在子序列$x_{n_k}$收敛于点$x \in K$。于是$x_{n_k}' \to x$也成立。在$x$处的等度连续性给出一个$\delta > 0$，使得对所有$f \in \mathcal{F}$和所有满足$d(z, x) < \delta$的$z$，都有$d(f(z), f(x)) < \varepsilon/2$。当$k$充分大时，$x_{n_k}$和$x_{n_k}'$都在$x$的$\delta$范围内，由三角不等式得$d(f_{n_k}(x_{n_k}), f_{n_k}(x_{n_k}')) < \varepsilon$。这与前面的结论矛盾。
:::

::: lean thm:asc-uniform-equicontinuity
:::

::: check chk:asc-equicontinuous
1. 在$\mathbb{R}$上定义的所有常值函数构成的族是否等度连续？是否有界？
2. $\mathbb{R}$上的函数族$\{ x \mapsto cx : |c| \le 3 \}$是否一致等度连续？函数族$\{ x \mapsto cx : c \in \mathbb{R} \}$是否在$0$处等度连续？
3. 证明函数$f_n(x) = x/n$在$\mathbb{R}$上构成一个一致等连续族，尽管不存在单一数值能有界地限制所有函数的值。
:::
