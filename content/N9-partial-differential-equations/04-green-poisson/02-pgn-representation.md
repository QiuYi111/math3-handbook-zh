---
title: 格林恒等式与格林函数
---

## 两个恒等式

本部分中$U$有界且边界光滑，因此成立散度定理@eq:plp-divergence。设$u$和$v$在包含$\bar U$的开集上属于类$C^2$。场$v \nabla u$的散度为$v \Delta u + \nabla v \cdot \nabla u$。散度定理给出格林第一恒等式。
$$ \int_U (v \Delta u + \nabla v \cdot \nabla u) \, dx = \int_{\partial U} v \, \partial_\nu u \, dS . $$ {#eq:pgn-green-first}
交换 $u$ 和 $v$ 并相减。含有两个梯度的项相互抵消，这就是格林第二恒等式。
$$ \int_U (v \Delta u - u \Delta v) \, dx = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS . $$ {#eq:pgn-green-second}

在一维情况下，第二个恒等式是$\int_a^b (v u'' - u v'') \, dx = [v u' - u v']_a^b$，这是N4建立其边值问题所依据的恒等式。

## 表示公式

我们将$v(y) = \Phi(y - x)$代入第二个恒等式。这个$v$在$y = x$处不调和。因此，我们移除以$x$为中心的一个小球，如@fig:pgn-excised所示。该小球的边界给出值$u(x)$。

::: theorem thm:pgn-representation (表示公式) {lean="none: needs the Green identities on a bounded domain with a C1 boundary, which Mathlib does not have"}
设$U$是$\mathbb{R}^n$中的有界开集，其边界光滑，且$u$在包含$\bar U$的某个开集中属于$C^2$类。则对每个$x \in U$
$$ u(x) = \int_U \Phi(y - x) \big( {-\Delta u}(y) \big) \, dy + \int_{\partial U} \Big( \Phi(y - x) \, \partial_\nu u(y) - u(y) \, \partial_\nu \Phi(y - x) \Big) \, dS(y) . $$ {#eq:pgn-representation}
这里$\partial_\nu \Phi(y - x)$是关于$y$的法向导数。
:::

::: figure fig:pgn-excised {fig=n9-pgn-excised width=0.6}
区域$U$挖去以$x$为中心的小球。剩余集合的外法向量在小球上指向球内。当半径$\varepsilon$趋于$0$时，小球上的积分趋于$-u(x)$。
:::

::: proof
*第一步：挖去一个球。* 设$\bar B(x, \varepsilon) \subset U$且令$V_\varepsilon = U \setminus \bar B(x, \varepsilon)$。这个集合的边界光滑，由$\partial U$和小球面组成。在包含$\bar V_\varepsilon$的开集上，函数$v(y) = \Phi(y - x)$属于$C^2$类，且$\Delta v = 0$。在$V_\varepsilon$上应用第二恒等式，得到
$$ \int_{V_\varepsilon} v \Delta u \, dy = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS + \int_{\partial B(x, \varepsilon)} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS . $$

*第二步：小球面。* 设$M$是$|\nabla u|$在$\bar U$上的上界。由于$v$在球面上为常数，那里的第一项绝对值至多为$M |\Phi(\varepsilon e_1)| \, n\omega_n \varepsilon^{n-1}$。它趋于$0$，正如@thm:pgn-newtonian的证明中那样。在第二项中，$\nu$指向$x$，所以由@eq:pgn-gradient得$\partial_\nu v = \frac{1}{n\omega_n \varepsilon^{n-1}}$。因此第二项为$-M_u(x, \varepsilon)$，且它趋于$-u(x)$。

*第3步：体积分。* 函数$\Delta u$在$\bar U$上有界，且$v$在$U$上可积。由控制收敛定理，$V_\varepsilon$上的积分趋于$U$上的积分。所以
$$ \int_U v \Delta u \, dy = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS - u(x) , $$
这就是结论。
:::

如果$u$在$\partial U$附近为零，则只剩下第一个积分，公式又成为@eq:pgn-delta。如果$u$是调和函数，则只剩下第二个积分。

::: pitfall pit:pgn-too-many-data (这个公式不是一个解)
对于调和函数$u$，公式需要边界上的$u$和$\partial_\nu u$。由@cor:plp-uniqueness，$u$的值已经确定了$u$，因而也确定了$\partial_\nu u$。现在把两个不相容的函数代入右边。结果在$U$内是调和的，但它在边界上的值和法向导数不都是给定的值。
:::

## 格林函数

为消除未知数$\partial_\nu u$，我们用一个具有相同奇点的函数替代$\Phi(y - x)$，该函数在边界上满足$0$。

::: definition def:pgn-green (拉普拉斯算子的格林函数)
设$U$为有界开集。假设对每个$x \in U$，存在函数$h_x$，它在$\bar U$上连续，在$U$上调和，且对$y \in \partial U$有$\Phi(y - x)$。则$U$的**拉普拉斯算子的格林函数**是
$$ G(x, y) = \Phi(y - x) - h_x(y) , \qquad x \in U , \ y \in \bar U , \ y \ne x . $$ {#eq:pgn-green}
:::

::: lean def:pgn-green
:::

确切地说，这是$-\Delta$的格林函数，在边界上取值为$0$。它表示边界保持为$0$时，位于$x$的单位源在$y$处产生的温度。在电学中，$\partial U$是电势为$0$的导体，而$-h_x$是$x$吸引到导体上的电荷所产生的电势。对每个$x$，函数$h_x$解一个具有连续数据的狄利克雷问题。所以，只要$U$上的狄利克雷问题对所有连续数据都可解，$U$就有格林函数。我们在@sec:pgn-ball中对球求出了$G$。@sec:pgn-perron讨论一般的区域，@cor:pgn-green-exists给出那里的条件。

::: example ex:pgn-interval (一维)
对于$n = 1$和$U = (0, 1)$，函数$-\frac12 |y - x|$起$\Phi(y - x)$的作用，因为它的导数在$x$处跳跃$-1$。调和函数是仿射函数，而$h_x(y) = -\frac12 (x + y) + xy$在$y = 0$和$y = 1$处取到正确的值。所以
$$ G(x, y) = \tfrac12 (x + y) - \tfrac12 |y - x| - xy = \min(x, y) - xy , $$
这就是N4的帐篷（@ex:bvp-green-tent）。
:::

现在设$\partial U$是光滑的，且假设$h_x$在包含$\bar U$的某个开集上属于类$C^2$。则$u$和$v = h_x$的第二个恒等式为
$$ 0 = -\int_U h_x \Delta u \, dy + \int_{\partial U} (h_x \, \partial_\nu u - u \, \partial_\nu h_x) \, dS . $$
我们从@eq:pgn-representation中减去它。在$\partial U$上，函数$h_x$等于$\Phi(y - x)$，所以含有$\partial_\nu u$的项抵消。对于$U$上的$-\Delta u = f$和$\partial U$上的$u = g$，结果为
$$ u(x) = \int_U G(x, y) f(y) \, dy - \int_{\partial U} g(y) \, \partial_\nu G(x, y) \, dS(y) . $$ {#eq:pgn-green-solution}

如果存在解$u$，它在$\bar U$周围的开集上属于$C^2$类，那么这个公式说明$u$必须是什么。它并未证明这样的解存在。对于球域和$f = 0$，我们将证明第二个积分对每个连续的$g$都是解。

::: proposition prop:pgn-symmetry (格林函数的性质) {lean="none: needs the Green identities on a bounded domain with a C1 boundary, which Mathlib does not have"}
设$U$为一个有界开集，且具有格林函数$G$。

1. 对于$U$而言，仅存在一个格林函数。
2. $G(x, y) \ge 0$。如果$U$连通，则对所有$x \ne y$∈$U$都有$G(x, y) > 0$。
3. 设$\partial U$光滑，且每个$h_x$在包含$\bar U$的开集上属于$C^2$类。则对所有$x \ne y$∈$U$都有$G(x, y) = G(y, x)$。
:::

@exr:pgn-symmetry要求证明。如果$U$不连通，一个连通分支中的源不会加热其他分支，并且对位于不同分支的$x$和$y$有$G(x, y) = 0$。

对称性具有一个令人惊讶的含义。位于$x$的热源使$y$变暖的程度，与相同热源位于$y$时使$x$变暖的程度相同。即使$x$处于一个狭窄的海湾内，而$y$位于中央，这一关系依然成立。

对于$n \ge 3$，函数$\Phi$在$\partial U$上为正，所以$h_x \ge 0$和
$$ 0 \le G(x, y) \le \Phi(y - x) . $$ {#eq:pgn-green-bound}
冷墙只能降低温度。

::: check chk:pgn-representation
1. 将$v = 1$代入@eq:pgn-green-first。它给出了$f$和$h$的什么条件，使得$U$上的$-\Delta u = f$和$\partial U$上的$\partial_\nu u = h$成立？
2. 设$u$在包含$\bar B(x, r)$的开集上是调和的。在$B(x, r)$上应用@eq:pgn-representation，再次证明平均值性质。
3. 设$U_1 \subset U_2$为有界集，格林函数分别为$G_1$和$G_2$。对$U_1$中的$x \ne y$，哪一个更大？
:::
