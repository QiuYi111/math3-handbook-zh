---
title: 停止立方体
---

## 切、看、停

本章中的“立方体”其边与坐标轴平行。对于一个立方体$Q$，设$f_Q = \frac{1}{|Q|} \int_Q f \, dx$为$f$的平均值。

设$f$在立方体$Q_0$上可积，设$t$为$|f|$的平均值之上的高度。将$Q_0$切成$2^n$个相等的小立方体。观察每一个小立方体：若其$|f|$的平均值高于$t$，则停止并保留该小立方体；否则，继续切割它。如此不断进行。

一个停止的立方体均值高于$t$，但不会高出太多。切出它的立方体没有停止，所以那里的均值至多为$t$，而体积中最多有$\frac{1}{2^n}$的部分可以把它提高到至多$2^n t$。在不在任何停止立方体中的点处，极限下所有均值至多为$t$，所以 $|f| \le t$。停止的立方体是 **$f$ 在高度$t$处的停止立方体**。@fig:ecz-cubes展示了平面中的这种情况。

::: figure fig:ecz-cubes {fig=n11-ecz-cubes width=0.95}
一个函数在单位正方形上于两个高度处的停止立方体。该函数在两个点及一条弧附近较大；深色表示值大。（a）$t = 2$。（b）$t = 5$。每个在较高高度的立方体都包含在一个较低高度的立方体中。
:::

::: lemma lem:ecz-stopping-cubes (停止立方体)
设$Q_0$为一个立方体，$f \in L^1(Q_0)$、$t > 0$和$t \ge |f|_{Q_0}$，或设$Q_0 = \mathbb{R}^n$、$f \in L^1(\mathbb{R}^n)$和$t > 0$。在$Q_0$中存在可数多个立方体$Q_1, Q_2, \dots$，它们之间没有公共的内部点，且满足
$$ t < |f|_{Q_k} \le 2^n t \quad \text{for all } k , \qquad |f| \le t \quad \text{almost everywhere outside } \textstyle\bigcup_k Q_k . $$ {#eq:ecz-stop}
特别地
$$ \sum_k |Q_k| \le \frac1t \int_{\bigcup Q_k} |f| \, dx \le \frac{\lVert f \rVert_1}{t} . $$ {#eq:ecz-stop-volume}
此外$f = g + b$，其中$g = f$，$g = f_{Q_k}$ 在$Q_k$ 上。这些函数满足
$$ |g| \le 2^n t \ \text{ almost everywhere} , \qquad \lVert g \rVert_1 \le \lVert f \rVert_1 , \qquad \int_{Q_k} b \, dx = 0 , \qquad \lVert b \rVert_1 \le 2 \lVert f \rVert_1 . $$ {#eq:ecz-split}
:::

::: proof
*开始。* 对于$Q_0 = \mathbb{R}^n$，用体积至少为$\lVert f \rVert_1 / t$的等大立方体覆盖空间。每个立方体上$|f|$的平均值至多为$t$。所以我们可以把每个立方体当作$Q_0$来处理。

*立方体。* 按上述方法切割并停止。每个停止的立方体$Q$都切自一个立方体$Q'$，其中$|f|_{Q'} \le t$。所以
$$ t < |f|_Q \le \frac{1}{|Q|} \int_{Q'} |f| \, dx = 2^n |f|_{Q'} \le 2^n t . $$
所有步骤中一共只有可数多个立方体，且任意两个停止的立方体没有公共内部点。

*外部。* 设$x$不在任何停止立方体中。那么对于每一步$m$，$x$都位于某个立方体$Q^{(m)}$中，且$|f|_{Q^{(m)}} \le t$。这些立方体很好地收缩到$x$。若$x$是$|f|$的勒贝格点，则由@prop:ldiff-nicely，这些均值收敛到$|f(x)|$，所以$|f(x)| \le t$。几乎每个点都是勒贝格点（@thm:ldiff-lebesgue-differentiation）。

*体积与分解。* 对 $k$ 求和 $|Q_k| < \frac1t \int_{Q_k} |f| \, dx$。在$Q_k$上，$|g| = |f_{Q_k}| \le |f|_{Q_k} \le 2^n t$，且$\int_{Q_k} |g| \, dx \le \int_{Q_k} |f| \, dx$。$b = f - f_{Q_k}$在$Q_k$上的积分是$0$。
:::

$g$部分是*好*的部分。它有界，且仍可积，所以它属于$L^2$，且
$$ \lVert g \rVert_2^2 \le 2^n t \, \lVert f \rVert_1 . $$ {#eq:ecz-good-l2}
$b$部分是*坏*的部分。它可能很大，但只生活在一个测度很小的集合上，并且在每个立方体上均值为$0$（@fig:ecz-split）。好的部分归入$L^2$中的理论。对于坏的部分，我们利用：一个均值为$0$的函数与光滑核做乘积后，大部分会相互抵消。

::: figure fig:ecz-split {fig=n11-ecz-split width=0.95}
函数在$(0, 1)$上、高度为$t = 1$时的分解（虚线）。(a) $f$，其停止区间加了阴影。(b) 好的部分$g$，至多为$2t$。(c) 坏的部分$b$，在每个停止区间上的积分为$0$。
:::

::: example ex:ecz-root (一个区间)
设$f(x) = x^{-1/2}$，定义在$Q_0 = (0, 1)$上，且$t = 2$。$f$在$(0, a)$上的均值是$2 a^{-1/2}$。对于$a = 1$，它是$2 = t$，所以可以开始。第一次切割得到$(0, \frac12)$，其均值为$2\sqrt2 \approx 2.83 > 2$。这个区间停止。在$(\frac12, 1)$中，$f \le \sqrt2$，所以那里什么都不会停止。只有一个停止区间，即$(0, \frac12)$。好的部分在它上面为$2\sqrt2$，在其余部分为$x^{-1/2}$，且$2\sqrt2 \le 2t = 4$。
:::

在例子中，$|f| > t$ 的集合是$(0, \frac14)$，而停止区间有两倍长。这是普遍情形。停止立方体覆盖$\{ |f| > t \}$（差一个零测集），而且它们可能更大，因为立方体必须留出空间，使均值接近$t$。在相差常数的意义下，它们就是$f$的极大函数取值大的集合（@exr:ecz-cubes-maximal）。

::: check chk:ecz-cubes
1. 求$(0, \frac12)$的指示函数在$(0, 1)$上、高度为$\frac12$和$\frac34$时的停止区间。
2. 在@ex:ecz-root中取$t = 4$。哪一个区间停止？
3. 为什么立方体$Q_0$需要@lem:ecz-stopping-cubes才能满足$t \ge |f|_{Q_0}$？
4. 设 $s < t$。证明在高度 $t$ 处的每一个停止立方体都位于高度 $s$ 处的某个停止立方体中。
:::
