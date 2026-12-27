---
title: 映射的一致收敛
---

N1对集合$D \subseteq \mathbb{R}$上的实函数定义了[一致收敛]{.idx}。这个定义只用到两个值之间的距离$|f_n(x) - f(x)|$，所以它也适用于从任意集合到任意度量空间的映射，例如$\mathbb{R}^m$中的曲线，或以函数空间为值的映射。

::: definition def:nsp-uniform-convergence (一致收敛)
设$X$为一个集合，设$(Y, d)$为一个度量空间，设$f_n, f \colon X \to Y$。序列$(f_n)$在$X$上**一致收敛**到$f$，当且仅当对每一个$\varepsilon > 0$，都存在一个$N$，使得
$$ d\big( f_n(x), f(x) \big) < \varepsilon \quad \text{for all } n \ge N \text{ and all } x \in X . $$
当对每个$x \in X$都有$Y$中的$f_n(x) \to f(x)$时，它就[逐点收敛]{.idx}到$f$。
:::

::: lean def:nsp-uniform-convergence
:::

如同N1中所述，$N$依赖于$\varepsilon$而并非依赖于$x$，且一致收敛意味着对同一极限的逐点收敛。对于映射到赋范空间$Y$的情形，该条件表达为$\sup_{x \in X} \lVert f_n(x) - f(x) \rVert \to 0$。对于有界实值函数，它表示$f_n \to f$在第一章中的空间$B(X)$中成立，因而也在@ex:nsp-normed-spaces中的范数空间$B(X)$中成立。

在有界函数空间中，以上确界范数定义时，一致收敛即为点的收敛，球$B(f, \varepsilon)$有图示。它是所有图像位于以函数$f$的图像为中心、半宽为$\varepsilon$的带状区域内的函数的集合，意思是$\sup |g - f| < \varepsilon$。图@fig:nsp-function-ball展示了$C[0, 1]$中的球。

::: figure fig:nsp-function-ball {fig=n3-nsp-function-ball width=0.6}
半径为$\varepsilon = 0.15$、以$f$为中心、在$C[0, 1]$中的球体是关于$f$图像的管状区域。函数$g$位于该球体内。虚线函数$h$在$x = 0.7$附近离开该管状区域，因此$\lVert h - f \rVert_\infty > \varepsilon$，尽管$h$在大多数点上接近$f$。
:::

下面两个例子以两种不同方式失败。第一个例子中，极限发生跳跃。第二个例子中，极限是连续的，但函数远离该极限。

::: example ex:nsp-two-failures (逐点的，而非一致的)
1. 在$[0, 1]$上定义$f_n(x) = x^n$。极限在$x < 1$处为$0$，在$x = 1$处为$1$，如@fig:nsp-power-functions所示。对每一个$n$，接近$1$的点$x$满足$x^n > \tfrac12$，因此$\sup_{x < 1} |f_n(x) - 0| = 1$成立。收敛在$[0, 1]$上不一致，也不在$[0, 1)$上一致。在$[0, a]$上，当$a < 1$成立时，上确界为$a^n \to 0$，该处的收敛是均匀的。
2. 设$b$为高为$1$的帐篷，在$[0, 1]$处有$b(x) = 1 - |2x - 1|$，在其他位置有$b = 0$，且设$f_n(x) = b(x - n)$在$\mathbb{R}$上。在固定$x$时，对所有$n > x$都有$f_n(x) = 0$，因此$f_n \to 0$处处成立。但$f_n(n + \tfrac12) = 1$，所以对每个$n$都有$\lVert f_n - 0 \rVert_\infty = 1$。突起向右移动且永不变平，如图@fig:nsp-moving-bump所示。
:::

::: figure fig:nsp-power-functions {fig=n3-nsp-power-functions width=0.55}
$x$、$x^2$、$x^4$、$x^8$ 和 $x^{32}$ 在 $[0, 1]$ 上。它们的逐点极限是 $0$ 在 $[0, 1)$ 和 $1$ 上，位于 $1$ 处，以粗线段和实心点表示。每个幂在 $x$ 达到 $1$ 之前均高于 $\tfrac12$。
:::

::: figure fig:nsp-moving-bump {fig=n3-nsp-moving-bump width=0.8}
移动的凸起 $f_n(x) = b(x - n)$ 对应 $n = 0, 1, 2, 3$。在虚线点 $x = 2.3$ 处，数值为 $0$ 对应 $n \ge 3$。每个 $f_n$ 的高度为 $1$，因此从 $f_n$ 到 $0$ 的均匀距离为 $1$。
:::

第一个例子不能一致收敛，因为连续映射的一致极限是连续的。N1的证明完全相同。

::: theorem thm:nsp-uniform-limit (连续映射的均匀极限)
设$X$和$Y$为度量空间，且$f_n \colon X \to Y$在$f$处一致收敛。若每个$f_n$在$a \in X$处连续，则$f$在$a$处连续。特别地，连续函数的一致极限仍是连续函数。
:::

::: proof
设 $\varepsilon > 0$。选取 $n$，使得对所有 $x \in X$都有 $d(f_n(x), f(x)) < \varepsilon/3$。由于 $f_n$在 $a$处连续，存在一个 $\delta > 0$，使得当 $d(x, a) < \delta$成立时有 $d(f_n(x), f_n(a)) < \varepsilon/3$。对于这样的 $x$，三角不等式给出
$$ d\big( f(x), f(a) \big) \le d\big( f(x), f_n(x) \big) + d\big( f_n(x), f_n(a) \big) + d\big( f_n(a), f(a) \big) < \varepsilon . $$
:::

::: lean thm:nsp-uniform-limit
:::

在$a$处的连续性只需考虑靠近$a$的值。因此，当每个$X$上的点都有一个球，使得$f_n \to f$在此球上一致成立时，该定理也成立。几何级数$\sum x^k$在每个$r < 1$上于$[-r, r]$上一致收敛，因为从第$x^n$项之后的余项在此区间内至多为$r^{n+1}/(1 - r)$。它在$(-1, 1)$上不一致收敛，因为其和$1/(1 - x)$在那里无界。$(-1, 1)$中的每个点都位于某个$[-r, r]$内部，因此其和在$(-1, 1)$上连续。

要不预先知道其极限，证明一个序列一致收敛，我们需要Cauchy条件。

::: definition def:nsp-uniformly-cauchy (一致柯西序列)
设$X$为一个集合，$(Y, d)$为一个度量空间。映射序列$f_n \colon X \to Y$是**一致柯西序列**，当且仅当对每一个$\varepsilon > 0$，存在一个$N$，使得
$$ d\big( f_n(x), f_m(x) \big) < \varepsilon \quad \text{for all } m, n \ge N \text{ and all } x \in X . $$
:::

::: lean def:nsp-uniformly-cauchy
:::

::: proposition prop:nsp-uniformly-cauchy (一致Cauchy序列收敛)
设$X$为一个集合，$Y$为一个完备度量空间。映射序列$f_n \colon X \to Y$均匀收敛于某个映射，当且仅当它是均匀柯西序列。
:::

::: proof
若$f_n \to f$一致地，取$N$以$d(f_n(x), f(x)) < \varepsilon/2$为$n \ge N$，并使用三角不等式。反之，设$(f_n)$为一致柯西序列。对每个$x$，序列$(f_n(x))$是$Y$中的柯西序列，因此它有极限$f(x)$，因为$Y$是完备的。令$\varepsilon > 0$，并取$N$如定义所示。固定$n \ge N$和$x \in X$。对每个$m \ge N$，
$$ d\big( f_n(x), f(x) \big) \le d\big( f_n(x), f_m(x) \big) + d\big( f_m(x), f(x) \big) < \varepsilon + d\big( f_m(x), f(x) \big) . $$
最后一项当$m \to \infty$时趋近于$0$，所以$d(f_n(x), f(x)) \le \varepsilon$。这对所有$n \ge N$和所有$x$都成立，因此$f_n \to f$一致成立。
:::

::: lean prop:nsp-uniformly-cauchy
:::

证明是@thm:cmpl-bounded-functions的证明，其中$\mathbb{R}$被$Y$所替代。这些映射不必有界，$Y$的完备性取代了$\mathbb{R}$的完备性。@exr:mcont-hilbert-curve的希尔伯特曲线是这种类型的映射的均匀极限，这些映射从$[0, 1]$映射到完备空间$\mathbb{R}^2$。

::: check chk:nsp-uniform
1. 设 $f_n(x) = x/(1 + n x^2)$ 在 $\mathbb{R}$ 上。求 $\lVert f_n \rVert_\infty$，并判断 $f_n \to 0$ 是否一致成立。
2. 设 $\gamma_n(t) = \big( t, \tfrac1n \sin(n t) \big)$对于 $t \in [0, 1]$，是一个映射到 $\mathbb{R}^2$的映射，具有 $d_2$。$\gamma_n$是否一致收敛？收敛到什么？
3. 兰兰的移动突起@ex:nsp-two-failures是等度柯西的吗？
:::
