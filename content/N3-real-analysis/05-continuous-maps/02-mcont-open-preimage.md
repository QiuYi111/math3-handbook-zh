---
title: 开集与连续性
---

对于映射$f \colon X \to Y$和集合$V \subseteq Y$，$V$的原像是集合
$$ f^{-1}(V) = \{ x \in X : f(x) \in V \} . $$
这个记号并不要求$f$有逆。原像保持集合上的运算：一个并集的原像是各个原像的并集，交集同样如此，且$f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$。像保持并集，但不一定保持交集或补集。

::: theorem thm:mcont-open-preimage (由开集定义的连续性)
对于度量空间之间的映射$f \colon X \to Y$，下列条件等价。

1. 映射$f$是连续的。
2. 对于$Y$的每个开集$V$，原像$f^{-1}(V)$在$X$中是开集。
3. 对于每个 $Y$ 中的闭集 $F$，其原像 $f^{-1}(F)$ 在 $X$ 中是闭集。
:::

::: proof
(1) 推出 (2)。设$V$在$Y$中是开集，并设$x \in f^{-1}(V)$。由于$f(x) \in V$，且$V$是开集，某个球$B(f(x), \varepsilon)$包含于$V$。由在$x$处的连续性，某个球$B(x, \delta)$的像包含于$B(f(x), \varepsilon)$，所以$B(x, \delta) \subseteq f^{-1}(V)$。因此$f^{-1}(V)$的每一点都有一个包含在$f^{-1}(V)$内的球，所以该集合是开集。

(2) 推出 (1)。设 $x \in X$ 和 $\varepsilon > 0$。球 $V = B(f(x), \varepsilon)$ 是开集，因此 $f^{-1}(V)$ 是包含 $x$ 的开集。存在一个球 $B(x, \delta)$ 位于其内部，这说明 $f(B(x, \delta)) \subseteq B(f(x), \varepsilon)$。

(2) 等价于 (3)。一个集合是闭集当且仅当它的补集是开集，且 $f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$。
:::

::: lean thm:mcont-open-preimage
:::

该定理提供了一种快速判断集合是开集还是闭集的方法：把它写成原像。对于连续函数 $g \colon X \to \mathbb{R}$ 和一个数 $c$，集合 $\{ x : g(x) < c \}$ 是开区间 $(-\infty, c)$ 的原像，因此它是开集。集合 $\{ x : g(x) \le c \}$ 和 $\{ x : g(x) = c \}$ 是闭集的原像，因此它们是闭集。特别地，连续函数的零点集是闭集。

::: example ex:mcont-preimage-sets (由不等式定义的集合)
1. 单位圆$\{ (x, y) : x^2 + y^2 = 1 \}$在$\mathbb{R}^2$中是闭集，集合$\{ (x, y) : xy > 1 \}$是开集，因为$x^2 + y^2$和$xy$是连续的。
2. 行列式为$0$的$2 \times 2$实矩阵全体，是$\mathbb{R}^4$中的闭集。可逆矩阵全体构成一个开集。
3. 在赋予 $d_\infty$ 的 $C[0, 1]$ 中，满足 $f(\tfrac12) > 0$ 的 $f$ 构成的集合是开集，由 @ex:mcont-evaluation 可知。在赋予 $d_1$ 的 $C[0, 1]$ 中，同一集合不是开集：设 $f(\tfrac12) > 0$ 和 $c = f(\tfrac12) + 1$，并设 $g_n$ 是 @ex:mcont-evaluation 关于 $t = \tfrac12$ 的帐篷函数。则 $d_1(f - c g_n, f) \le c/n$，因此以 $f$ 为中心的每个球都包含某个 $f - c g_n$，且 $(f - c g_n)(\tfrac12) = -1$。
:::

@fig:mcont-preimage展示了一个平面映射下的原像。该映射在复数中是$f(z) = z^2$，开集$V$是以$1$为中心的圆盘。其原像由两部分组成，因为$z$和$-z$的平方相同。这两部分都是开集。

::: figure fig:mcont-preimage {fig=n3-mcont-preimage width=0.95}
平面的映射$f(z) = z^2$，用复数表示。右侧是中心为$1$、半径为$0.8$的开圆盘$V$。左侧是它的原像$f^{-1}(V)$，即所有满足$|z^2 - 1| < 0.8$的$z$的集合。它由两部分构成，一部分以$1$为中心，另一部分以$-1$为中心。
:::

开集的像不一定是开集，闭集的像不一定是闭集。函数$x \mapsto x^2$将开区间$(-1, 1)$映满$[0, 1)$，而它在$\mathbb{R}$中不是开集。函数$x \mapsto e^x$将闭集$\mathbb{R}$映满$(0, \infty)$，而它不是闭集。所以该定理只涉及原像。

## 连续性只取决于开集

@thm:mcont-open-preimage的条件（2）和（3）没有涉及度量，只涉及开集和闭集。因此，开集相同的两个度量给出相同的连续映射。

::: corollary cor:mcont-equivalent-metrics (等价的度量给出相同的连续映射)
设$d$和$d'$是定义在$X$（@def:mtop-equivalent-metrics）上的等价度量，设$e$和$e'$是定义在$Y$上的等价度量。映射$f \colon X \to Y$对$d$和$e$连续，当且仅当它对$d'$和$e'$连续。两个度量$d$和$d'$在$X$上等价，当且仅当从$(X, d)$到$(X, d')$的恒等映射及其逆映射都连续。
:::

::: proof
第一个结论由@thm:mcont-open-preimage的（2）得出，因为开集相同。对于第二个结论，从$(X, d)$到$(X, d')$的恒等映射是连续的，当且仅当每个$d'$-开集（它自身就是自己的原像）都是$d$-开集。再考虑逆映射，两种度量就有相同的开集。
:::

例如，度量 $d_1$、$d_2$ 和 $d_\infty$ 在 $\mathbb{R}^m$ 上给出相同的连续映射。在 $C[a, b]$ 上，度量 $d_1$ 和 $d_\infty$ 不等价。由 @eq:ms-l1-uniform 可知，从 $(C[a, b], d_\infty)$ 到 $(C[a, b], d_1)$ 的恒等映射是连续的。它的逆映射不连续，因为点处的取值在 $d_\infty$ 上连续，而在 $d_1$ 上不连续。

## 子空间上的映射

设 $A \subseteq X$ 带有子空间度量。连续映射 $f \colon X \to Y$ 限制到 $A$ 上仍是连续的，因为 $A$ 中的球就是 $X$ 中的球截取到 $A$ 上。用开集的语言说，开集 $V$ 在限制映射下的原像是 $A \cap f^{-1}(V)$，由 @prop:mtop-relatively-open 可知它在 $A$ 中是开集。

当映射 $f \colon X \to Y$ 限制到 $A$ 上是连续的时候，称它在集合 $A \subseteq X$ 上连续。这比在 $A$ 的每一点处连续要弱。在 $\mathbb{Q}$ 上等于 $1$、在其他地方等于 $0$ 的函数，在 $\mathbb{Q}$ 上连续（因为在那里是常数），但在 $\mathbb{R}$ 的每一点也不连续。

::: check chk:mcont-open-preimage
1. 证明点集：$\mathbb{R}^3$ 中满足 $x + y + z = 1$ 且满足 $x, y, z \ge 0$ 的 $(x, y, z)$ 构成的集合是闭集。
2. 求一个连续函数 $f \colon \mathbb{R} \to \mathbb{R}$ 和一个有界闭集 $F$，使得 $f^{-1}(F)$ 无界。
3. 满足 $\int_0^1 f > 0$ 的 $f \in C[0, 1]$ 构成的集合关于 $d_1$ 是开集吗？关于 $d_\infty$ 呢？
:::
