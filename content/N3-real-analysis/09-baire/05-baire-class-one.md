---
title: 连续函数的逐点极限
---

一致极限为连续函数（@thm:nsp-uniform-limit）。逐点极限未必是。在@fig:baire-class-one中，连续函数$f_n(x) = \tfrac{2}{\pi} \arctan(nx)$在每一点收敛到一个在$0$处跃变的函数。巴伊尔曾问这样的极限最糟糕的情况如何。他的答案是：它在余集的点上连续。

::: figure fig:baire-class-one {fig=n3-baire-class-one width=0.6}
连续函数$f_n(x) = \tfrac{2}{\pi} \arctan(nx)$，其中$[-1, 1]$为定义域、$n = 1, 4, 16, 64$为参数。在每一点上，它们收敛到一个函数：当$x < 0$时取$-1$，在$0$处取$0$，当$x > 0$时取$1$（粗线）。极限函数除$0$外处处连续。
:::

::: definition def:baire-class-one (第一类拜尔函数)
设$X$是度量空间。若存在连续函数$f_n \colon X \to \mathbb{R}$，使对每个$x \in X$都有$f_n(x) \to f(x)$，则称函数$f \colon X \to \mathbb{R}$属于**第一类拜尔函数**。
:::

::: lean def:baire-class-one
:::

巴伊尔将连续函数称为零类函数。一个连续函数也是第一类函数，对每个$n$有$f_n = f$。

::: example ex:baire-class-one (第一类拜尔函数)
1. @fig:baire-class-one的极限属于第一类拜尔函数。
2. 设$F$是度量空间$X$的闭集，并设$f_n(x) = \max(0, 1 - n \, d(x, F))$。每个$f_n$都连续，取值于$[0, 1]$。若$x \in F$，则$f_n(x) = 1$。若$x \notin F$，则$d(x, F) > 0$，因为$F$是闭集；当$n > 1/d(x, F)$时，$f_n(x) = 0$。所以示性函数$\mathbf{1}_F$属于第一类拜尔函数。例子之一是@ex:baire-continuity-sets中康托尔集的函数$\mathbf{1}_C$。
3. 设$f$在开区间$I$上可导，并设$[c, d] \subseteq I$，其中对某个$\delta > 0$有$d + \delta \in I$。若$n > 1/\delta$，则函数$g_n(x) = n \big( f(x + \tfrac1n) - f(x) \big)$在$[c, d]$上连续，且由@def:derivative可得$g_n(x) \to f'(x)$。所以$f'$在$[c, d]$上属于第一类拜尔函数。
:::

::: theorem thm:baire-class-one (巴伊尔关于连续函数极限的定理)
设$X$是完备度量空间，$f \colon X \to \mathbb{R}$属于第一类拜尔函数。则使$f$连续的点集，是$X$的稠密$G_\delta$集。特别地，它是余集。
:::

::: proof
设$G_n$是@thm:baire-continuity-points中的开集。连续点集是$\bigcap_n G_n$，它是一个$G_\delta$集。由@thm:baire-category知，只要每个$G_n$都稠密，它就是稠密的。固定$n$，令$\delta = \tfrac{1}{4n}$，并设$W$是非空开集。我们在$W$中找出$G_n$的一个点。

设在每一点都有$f_m \to f$，且每个$f_m$连续。对$N \ge 1$，令
$$ F_N = \{ x \in X : |f_m(x) - f_k(x)| \le \delta \text{ for all } m, k \ge N \} . $$
每个集合$\{ x : |f_m(x) - f_k(x)| \le \delta \}$都是闭集，因为$f_m - f_k$连续。所以$F_N$是闭集，它是闭集的交集。在每个$x$处，序列$(f_m(x))$收敛，因此是柯西序列，所以对某个$N$有$x \in F_N$。因此$X = \bigcup_N F_N$。由@cor:baire-category的第3部分，集合$\bigcup_N \operatorname{int} F_N$稠密，所以与$W$相交。选取$N$以及一个点$x_0$满足$x_0 \in W \cap \operatorname{int} F_N$，再取$r > 0$满足$B(x_0, r) \subseteq W \cap F_N$。

在$B(x_0, r)$上，对所有$m \ge N$都有$|f_m - f_N| \le \delta$。设$m \to \infty$：则$|f - f_N| \le \delta$在$B(x_0, r)$上成立。函数$f_N$在$x_0$处连续，因此存在一个$r' \le r$，使得对$y \in B(x_0, r')$有$|f_N(y) - f_N(x_0)| < \delta$。对于$y, z \in B(x_0, r')$，
$$ |f(y) - f(z)| \le |f(y) - f_N(y)| + |f_N(y) - f_N(x_0)| + |f_N(x_0) - f_N(z)| + |f_N(z) - f(z)| < 4 \delta = \tfrac1n . $$
所以$x_0 \in G_n \cap W$，而$G_n$是稠密的。
:::

证明只在@cor:baire-category处用到完备性，所以定理在每个贝尔空间中成立。把它用于$X$的闭子集，可得到第一类函数的判别法（@exr:baire-class-one-closed）。

## 导数

上面第三个例子给出一个关于导数的事实，该事实不涉及极限。

::: corollary cor:baire-derivative (导数的连续点)
设$f$在开区间$I$上可导。则$f'$在$I$的一个稠密$G_\delta$集的每一点连续。特别地，$f'$在每个子区间上不可数多个点处连续。
:::

::: proof
把@thm:baire-continuity-points用于$f' \colon I \to \mathbb{R}$，可知$f'$的连续点构成$I$的一个$G_\delta$集。设$(c', d')$是$I$内的开区间，满足$c' < d'$，并选$c < d$使$[c, d] \subseteq (c', d')$。由@ex:baire-class-one的第3部分，$f'$限制在$[c, d]$上属于第一类贝尔函数，且$[c, d]$完备。由@thm:baire-class-one，这个限制在$[c, d]$的一个稠密集上连续，因此在$(c, d)$中某一点连续。在开区间$(c, d)$的点上，限制的连续就是$f'$的连续。所以每个子区间都含有$f'$的一个连续点，这些点构成稠密集。由@exr:baire-dense-g-delta知，它在每个子区间中不可数。
:::

::: example ex:baire-derivatives (导数及其连续点)
1. 设$f(x) = x^2 \sin(1/x)$（$x \ne 0$），并设$f(0) = 0$，如@pit:fs-chord-straddle所示。则$f'(0) = 0$，且当$x \ne 0$时$f'(x) = 2x \sin(1/x) - \cos(1/x)$。导数在每一点都存在，但在$0$处不连续，因为$\cos(1/x)$在$0$附近取$1$和$-1$。它在每个$x \ne 0$处连续，与@cor:baire-derivative一致。
2. 狄利克雷函数$\mathbf{1}_{\mathbb{Q}}$处处不连续（@prop:cont-dirichlet）。由@thm:baire-class-one，它在$\mathbb{R}$上不属于第一类贝尔函数。所以它不是连续函数的逐点极限；再由@cor:baire-derivative，它不是$\mathbb{R}$上任何函数的导数。
:::

达布定理给出导数的另一个性质：导数取它任意两个值之间的所有值（@prop:darboux）。狄利克雷函数也通不过这个检验。本节的推论允许导数在许多点处不连续，但只能在一个稀疏集上不连续。

狄利克雷函数是连续函数的极限的极限。对于每个 $x$，
$$ \mathbf{1}_{\mathbb{Q}}(x) = \lim_{m \to \infty} \lim_{n \to \infty} \big( \cos(m! \, \pi x) \big)^{2n} . $$
若$x = p/q$，则当$m \ge q$时$m! \, x$是整数，内层极限为$1$。若$x$是无理数，则$m! \, x$从不是整数，$|\cos(m! \, \pi x)| < 1$，内层极限为$0$。贝尔把这类函数归为第二类，这些类一直延续到所有可数序数[@kechris1995]。

::: check chk:baire-class-one
1. 找出在 $\mathbb{R}$ 上连续的函数 $f_n$，使得在每一点都收敛到在 $0$ 处为 $1$、在其他地方为 $0$ 的函数。
2. 在证明@thm:baire-class-one时，为何集合$F_N$是闭集？
3. 函数$\mathbf{1}_{\mathbb{Z}}$是$\mathbb{R}$上某个函数的导数吗？用@prop:darboux。
:::
