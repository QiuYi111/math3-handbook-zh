---
title: 强最大值原理
---

## 连通集

::: theorem thm:plp-strong-maximum (调和函数的强最大值原理) {lean="none: Mathlib has the maximum principle only for complex differentiable functions, not for harmonic functions on R^n"}
设$U$为开集，且$u$在$U$上为调和函数。

1. 设 $U$ 连通。若存在点 $x_0 \in U$ 使得对所有 $x \in U$ 都有 $u(x_0) \ge u(x)$，则 $u$ 在 $U$ 上为常数。
2. 设$U$有界且非空（无论是否连通），并设$u$在$\bar U$上连续。则
$$ \max_{\bar U} u = \max_{\partial U} u . $$ {#eq:plp-weak-maximum}

两部分对极小值也成立。
:::

::: proof
*第一部分.* 设 $M = u(x_0)$ 和 $W = \{ x \in U : u(x) = M \}$。则 $W$ 非空，且在 $U$ 中是闭集，因为 $u$ 连续。我们证明 $W$ 是开集。设 $x \in W$ 和 $\bar B(x, r) \subseteq U$。由 @eq:plp-mean-value
$$ 0 = M - u(x) = \frac{1}{\omega_n r^n} \int_{B(x, r)} \big( M - u(y) \big) \, dy . $$
被积函数连续且至少为$0$。如果它在某一点为正，则在该点附近也为正，因此积分也为此正值。所以$u = M$在$B(x, r)$上成立，且$B(x, r) \subseteq W$。由于$U$是连通的，故$W = U$。

*第二部分.* 集合$\bar U$是紧集，所以连续函数 $u$ 在 $\bar U$ 上取得最大值 $M$，设最大值在点 $x_0$ 处取得。若 $x_0 \in \partial U$，结论已成立。否则，令 $V$ 为 $U$ 中包含 $x_0$ 的连通分支。它是开集，因为以 $V$ 中任一点为中心的球都在 $U$ 中且连通，从而包含于 $V$。由第一部分，$u = M$ 在 $V$ 上成立；由连续性，$u = M$ 在 $\bar V$ 上成立。

集合$V$有界且非空，所以它不是闭集：$\mathbb{R}^n$中既开又闭的子集只有$\emptyset$和$\mathbb{R}^n$。设$z \in \bar V \setminus V$。若$z$在$U$中，则以$z$为中心、位于$U$中的一个球将与$V$相交，从而推出$z \in V$。所以$z \in \partial U$，且$u(z) = M$。

求极小值时，使用$-u$。
:::

第一部分是**调和函数的强最大值原理**。第二部分不要求区域连通。它通常称为弱最大值原理。@fig:plp-maximum展示了第一部分的思想。

::: figure fig:plp-maximum {fig=n9-plp-maximum width=0.8}
一个位于连通集中的球链从 $U$ 到 $x_0$ 再到 $x$。每个球的中心位于前一个球内。如果 $u$ 在 $x_0$ 处取得最大值，那么 $u$ 在第一个球上为常数，因此其最大值出现在下一个中心，依此类推，直到 $x$。
:::

::: pitfall pit:plp-connected (内部的最大值并不使$u$恒定)
设$U$是两个开球的并集，这两个开球的闭包不相交，在第一个球上 $u = 1$，在第二个球上 $u = 0$。则 $u$ 在 $U$ 上是调和的，并且在第一个球的每一点处都取得最大值，而 $u$ 不是常数。原因是 $U$ 不连通。第一部分只在最大值点所在的连通分支上成立。第二部分成立：在第一个球的边界上 $u = 1$。
:::

::: pitfall pit:plp-unbounded (无界集合)
在半空间 $x_n > 0$ 中，函数 $u = x_n$ 是调和的，在边界上 $0$，但在内部并不满足不大于 $0$。第二部分需要有界集合，或者一个无穷远处的条件（@exr:plp-exterior）。
:::

## 狄利克雷问题至多有一个解

设$U$有界。带源的狄利克雷问题，就是求一个函数$u$，它在$U$上属于 $C^2$ 类，在$\bar U$上连续，并且满足
$$ -\Delta u = f \ \text{ on } U , \qquad u = g \ \text{ on } \partial U . $$ {#eq:plp-dirichlet}

::: corollary cor:plp-uniqueness (唯一性与对数据的依赖性) {lean="none: needs the maximum principle for harmonic functions on R^n, which Mathlib does not have"}
设$U$有界、开且非空。设$u_1$ 和 $u_2$ 在 $U$ 上属于 $C^2$ 类，在 $\bar U$ 上连续。它们满足 @eq:plp-dirichlet，其中函数 $f$ 在 $U$ 上相同，而边界值分别为 $g_1$ 和 $g_2$。则
$$ \max_{\bar U} |u_1 - u_2| = \max_{\partial U} |g_1 - g_2| . $$ {#eq:plp-dependence}
特别地，@eq:plp-dirichlet至多有一个解。
:::

::: proof
函数 $w = u_1 - u_2$ 在 $U$ 上是调和的，在 $\bar U$ 上连续，边界值为 $g_1 - g_2$。由 @thm:plp-strong-maximum 的第二部分，对 $w$ 和 $-w$，$\max w$ 与 $\max (-w)$ 都在 $\partial U$ 上取得。两者中较大的就是 $\max |w|$。若 $g_1 = g_2$，则它为 $0$。
:::

所以狄利克雷问题具有适定问题的三个性质中的两个（@def:pcl-well-posed）：唯一性和对数据的依赖。存在性更难证明。第四章先对球证明了存在性，然后推广到许多其他集合。

::: example ex:plp-hot-side (正方形的中心)
设 $Q = (0, 1)^2$。设 $u$ 是 $Q$ 上的有界调和函数，它可以连续延拓到 $\partial Q$ 但不包含角点，在上边取值为 $1$，在其余各边取值为 $0$。这样的函数是存在的：@fig:plp-opening 中的程序对其级数各项 $\sin(k\pi x) \sinh(k\pi y)$ 求和。$u$ 在中心 $c$ 处的值是多少？

把正方形旋转 $90$、$180$ 和 $270$ 度。这样得到另外三个调和函数，其中每个都在另一条边上取值为 $1$。四个函数之和 $s$ 在边界上取值为 $1$，角点除外。若 $4u(c) = s(c) = 1$ 且 $u(c) = \frac14$，则令 $s = 1$ 在 $Q$ 上 ……

@cor:plp-uniqueness 不能直接应用，因为 $s$ 在角点 $p_1, \dots, p_4$ 处没有值。令 $w = s - 1$，它是有界的；再令 $\varepsilon > 0$。函数 $q(x) = \sum_j \log \frac{2}{|x - p_j|}$ 在 $Q$ 上是调和的且为正，它在角点处趋于 $\infty$。因此，函数 $w - \varepsilon q$ 在非角点的边界点处上极限至多为 $0$，在角点处趋于 $-\infty$。

如果 $w - \varepsilon q$ 在 $Q$ 上取到正值，它就会在 $Q$ 内取到正的极大值。由强最大值原理，它将是正的常数，这与它在边界上的极限矛盾。因此对每个 $\varepsilon > 0$ 都有 $w \le \varepsilon q$，从而 $w \le 0$。对 $-w$ 重复同样的论证可得 $w = 0$。
:::

## 与源进行比较

对于$\Delta w \ge 0$，最大值也位于边界上。我们直接证明这一点，因为后续章节需要它。

::: lemma lem:plp-weak-maximum (弱最大值原理) {lean="none: Mathlib has no weak maximum principle for functions with a nonnegative Laplacian on R^n"}
设$U$有界、开且非空。设$w$在$U$上属于类$C^2$，并在$\bar U$上连续，且在$U$上满足$\Delta w \ge 0$。则$\max_{\bar U} w = \max_{\partial U} w$。
:::

::: proof
设 $\varepsilon > 0$ 和 $w_\varepsilon(x) = w(x) + \varepsilon |x|^2$。则 $\Delta w_\varepsilon \ge 2n\varepsilon > 0$。如果 $U$ 中有最大值，那么所有 $\partial^2 w_\varepsilon / \partial x_j^2$ 至多为 $0$，所以 $w_\varepsilon$ 在 $U$ 中没有最大值。它在紧集 $\bar U$ 上的最大值在 $\partial U$ 上取得。设 $|x| \le R$ 在 $\bar U$ 上。则对 $x \in \bar U$
$$ w(x) \le w_\varepsilon(x) \le \max_{\partial U} w_\varepsilon \le \max_{\partial U} w + \varepsilon R^2 . $$
设 $\varepsilon \to 0$。
:::

::: proposition prop:plp-bound (比较，以及由二次函数给出的界) {lean="none: needs the weak maximum principle for the Laplacian on R^n, which Mathlib does not have"}
设$U$有界、开且非空。设$u$和$v$在$U$上属于类$C^2$，并在$\bar U$上连续。

1. 如果$-\Delta u \le -\Delta v$在$U$上，且$u \le v$在$\partial U$上，那么$u \le v$在$U$上。
2. 设 $u$ 用 $|f| \le F$ 在 $U$ 上求解 @eq:plp-dirichlet，令 $U \subseteq \bar B(c, R)$。则对所有 $x \in U$
$$ |u(x)| \le \max_{\partial U} |g| + \frac{F}{2n} \big( R^2 - |x - c|^2 \big) . $$ {#eq:plp-bound}
:::

::: proof
*第一部分.* 设 $w = u - v$。则 $\Delta w \ge 0$在 $U$上成立，且 $w \le 0$在 $\partial U$上成立。由 @lem:plp-weak-maximum得 $w \le 0$。

*第二部分.* 设 $v(x)$ 为 @eq:plp-bound 的右端。则 $-\Delta v = \frac{F}{2n} \cdot 2n = F$，所以 $-\Delta(\pm u) = \pm f \le -\Delta v$。边界 $\partial U$ 位于 $\bar B(c, R)$ 中，所以 $v \ge \max |g| \ge \pm u$ 在 $\partial U$ 上成立。第一部分给出 $\pm u \le v$。
:::

::: example ex:plp-square (在两个二次函数之间)
设 $u$ 是在正方形 $Q = (0, 1)^2$ 上满足 $-\Delta u = 1$、在 $\partial Q$ 上满足 $u = 0$ 的函数。这是恒定载荷下膜的高度。设 $c = (\frac12, \frac12)$。则对所有 $x \in Q$
$$ \frac14 \Big( \frac14 - |x - c|^2 \Big) \le u(x) \le \frac14 \Big( \frac12 - |x - c|^2 \Big) . $$ {#eq:plp-square}
右边来自 @prop:plp-bound 的第二部分，因为 $Q$ 位于以 $c$ 为中心、$R^2 = \frac12$ 为半径的球内。对于左边，先由 $0$ 和 $u$ 的第一部分，在 $Q$ 上得 $u \ge 0$。函数 $v = \frac14(\frac14 - |x - c|^2)$ 满足 $-\Delta v = 1$，且在以 $c$ 为中心、半径为 $\frac12$ 的圆上取值为 $0$，其中 $u \ge 0$。所以在这个圆盘内 $v \le u$，而在圆盘外 $v \le 0 \le u$。

在中心，$0.0625 \le u(c) \le 0.125$。@sec:plp-discrete的五点方程给出$u(c) = 0.0737$。
:::

::: check chk:plp-maximum
1. 有界连通集 $U$ 上的调和函数在 $\bar U$ 上连续，在 $\partial U$ 上满足 $0 \le u \le 1$，且两个值都能取到。对某些 $x \in U$，$u(x) = 1$ 可能成立吗？
2. 两组边界数据至多相差 $0.01$。对应的两个调和函数在 $U$ 上至多能相差多少？
3. 设 $-\Delta u = f$，且 $|f| \le 1$。求 $\mathbb{R}^3$ 中一个集合上的解，这个集合位于半径为 $1$ 的球内，且该解在它的边界上满足 $u = 0$。这里需要对解作估计。
:::
