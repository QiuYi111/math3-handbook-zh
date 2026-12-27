---
title: 不变积分
---

在 @fig:erg-two-integrals 中，$0.45$ 的轨道对每个 $\varphi$ 给出 $A_n \varphi(0.45) \to \varphi(0)$，而 $0.55$ 的轨道给出 $\varphi(1)$。每个极限都是一个把函数变成数的规则。它是线性的，对函数 $\ge 0$ 有 $\ge 0$，对常数 $1$ 给出 $1$，并且由 @eq:erg-shift，当 $\varphi$ 换成 $\varphi \circ f$ 时它不变。起作用的正是这四个性质。

::: definition def:erg-invariant-integral (不变积分)
**不变积分**$f$是线性映射$J \colon C(X) \to \mathbb{R}$，使得
1. 当 $\varphi \ge 0$ 时 $J(\varphi) \ge 0$，并且 $J(1) = 1$；
2. $J(\varphi \circ f) = J(\varphi)$ 对应每一个 $\varphi \in C(X)$。
:::

由于 $\|\varphi\| \pm \varphi \ge 0$，第一个条件给出 $|J(\varphi)| \le \|\varphi\|$，所以 $J$ 是连续的。黎曼积分是典型例子：在圆上，$J(\varphi) = \int_0^1 \varphi(x) \, dx$ 在任意旋转下不变，因为周期函数的平移不改变其积分。链接部分解释了这个名称。这里我们只讨论 $C(X)$ 上的泛函。

::: proposition prop:erg-periodic-integral (周期轨道的积分)
设$x$为周期为$p$的周期点。则
$$ J_x(\varphi) = \frac1p \sum_{k=0}^{p-1} \varphi\bigl(f^k(x)\bigr) $$
是 $f$ 的不变积分，并且对每个 $\varphi \in C(X)$ 有 $A_n \varphi(x) \to J_x(\varphi)$。不变积分的每个凸组合 $\sum_j t_j J_j$，其中 $t_j \ge 0$ 且 $\sum_j t_j = 1$，仍是不变积分。
:::

::: proof
$J_x$是线性的、正的且$J_x(1) = 1$。将$\varphi$替换为$\varphi \circ f$会使循环中的每个点移动到下一个点，且$f^p(x) = x$，因此总和保持不变。对于$n = qp + r$与$0 \le r < p$，总和$n A_n \varphi(x)$等于$q p J_x(\varphi)$加上$r$项，每项至多为$\|\varphi\|$。所以$|A_n \varphi(x) - J_x(\varphi)| \le 2p \|\varphi\| / n$。最后一个结论成立，因为@def:erg-invariant-integral的每一个条件在凸组合下都保持不变。
:::

所以 @fig:erg-two-integrals 的映射 $S$ 有不变积分 $(1 - t) \varphi(0) + t \varphi(1)$，其中 $t \in [0, 1]$；此外还有 $\varphi(\frac12)$。倍增映射对每个周期都有一个，另外还有积分 $\int_0^1 \varphi \, dx$。在 $[0, 1]$ 的每一半上，作代换 $u = 2x$ 或 $u = 2x - 1$，得到
$$ \int_0^1 \varphi(D x) \, dx = \frac12 \int_0^1 \varphi(u) \, du + \frac12 \int_0^1 \varphi(u) \, du = \int_0^1 \varphi(u) \, du . $$
同样的分割也适用于帐篷图 $T(y) = 1 - |2y - 1|$，其两个分支的斜率是 $\pm 2$。

@fig:erg-histogram的直方图表明还有一个。

::: proposition prop:erg-logistic-density (逻辑斯蒂映射的不变密度)
反常积分
$$ J(\varphi) = \int_0^1 \frac{\varphi(x)}{\pi \sqrt{x(1 - x)}} \, dx $$
是 $L(x) = 4x(1 - x)$ 的不变积分。它给出 $J(x) = \frac12$ 和 $J(\cos 2\pi x) = -J_0(\pi) = 0.30424$。
:::

::: proof
设 $h(y) = \sin^2(\pi y/2)$ 为 $[0, 1]$ 的递增双射，由 @prop:orb-tent-logistic 有 $L \circ h = h \circ T$。对 $x = h(y)$，我们有 $dx = \pi \sin(\pi y/2) \cos(\pi y/2) \, dy = \pi \sqrt{x(1 - x)} \, dy$。所以对每个 $\psi \in C[0, 1]$
$$ \int_0^1 \frac{\psi(x)}{\pi \sqrt{x(1 - x)}} \, dx = \int_0^1 \psi\bigl(h(y)\bigr) \, dy , $$ {#eq:erg-change}
且反常积分收敛。取 $\psi = 1$ 得 $J(1) = 1$，而 $J$ 是线性且正的。取 $\psi = \varphi \circ L$ 得 $J(\varphi \circ L) = \int_0^1 \varphi(h(T y)) \, dy$。由 $\int_0^1 dy$ 在 $T$ 下的不变性，这就是 $\int_0^1 \varphi(h(y)) \, dy = J(\varphi)$。$J(x) = \frac12$ 的值可由 $\rho$ 的对称性 $x \mapsto 1 - x$ 推出。对余弦，$2 h(y) = 1 - \cos \pi y$，所以 @eq:erg-change 给出 $\int_0^1 \cos(\pi - \pi \cos \pi y) \, dy = -\frac1\pi \int_0^\pi \cos(\pi \cos t) \, dt = -J_0(\pi)$。
:::

本节中的每个映射都有不变积分。Krylov 和 Bogolyubov 证明了每个映射都有：只需取平均值的极限。

::: theorem thm:erg-krylov-bogolyubov (克雷洛夫与博戈留波夫)
设$x_1, x_2, \ldots$为$X$的点，且设$n_i \to \infty$。某子列$i_1 < i_2 < \cdots$具有如下性质：对每一个$\varphi \in C(X)$，$J(\varphi) = \lim_{j \to \infty} A_{n_{i_j}} \varphi(x_{i_j})$存在。每一个这样的极限都是$f$的不变积分。特别地，紧度量空间上的每一个连续映射都有不变积分。
:::

::: proof
由 @cor:sw-separable，空间 $C(X)$ 有一个稠密序列 $\varphi_1, \varphi_2, \ldots$。数 $A_{n_i} \varphi_1(x_i)$ 落在 $[-\|\varphi_1\|, \|\varphi_1\|]$ 中，所以它们有收敛的子列。从中再选一个子列，使 $\varphi_2$ 的平均值收敛，依此类推。对角序列，即第 $j$ 个子列的第 $j$ 项，最终是每个子列的子列。沿它，每个 $\varphi_m$ 的平均值都收敛。

写出对角线序列的平均值$a_j(\varphi)$。设$\varphi \in C(X)$和$\varepsilon > 0$，并选取$m$满足$\|\varphi - \varphi_m\| < \varepsilon$。则对所有$j$有$|a_j(\varphi) - a_j(\varphi_m)| < \varepsilon$，且$a_j(\varphi_m)$收敛。因此，$a_j(\varphi)$的上、下极限之差至多为$2\varepsilon$，对每一个$\varepsilon$成立，且$J(\varphi) = \lim a_j(\varphi)$存在。

每个 $a_j$ 都是线性的且正的，并且 $a_j(1) = 1$，所以 $J$ 具有这些性质。由 @eq:erg-shift，$|a_j(\varphi \circ f) - a_j(\varphi)| \le 2\|\varphi\|/n_{i_j}$，而它趋于 $0$。所以 $J(\varphi \circ f) = J(\varphi)$。对最后一个结论，任取 $x$，令 $x_i = x$，得 $n_i = i$。
:::

这个证明无法算出 $J$，而且不同的起点可能得到不同的极限，如 $S$ 那样。它还表明，只要对每个 $\varphi$ 都存在时间平均，它就是不变积分。下一节讨论什么时候只有一个。

::: check chk:erg-invariant-integrals
1. 求映射$x \mapsto x^2$的$[0, 1]$的所有不变积分。
2. 为何@thm:erg-krylov-bogolyubov的证明需要可数稠密集，而非一次性使用全部$C(X)$？
3. $\varphi \mapsto \varphi(\frac12)$是帐篷映射的不变积分吗？$L$呢？
:::
