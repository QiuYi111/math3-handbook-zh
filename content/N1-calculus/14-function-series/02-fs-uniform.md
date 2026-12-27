---
title: 一致收敛
---

对于$f_n(x) = x/n$在$[0, 1]$上，一个界对所有点都适用：$|f_n(x) - 0| \le 1/n$对每个$x \in [0, 1]$成立。所以对$\varepsilon > 0$，每个$N > 1/\varepsilon$都同时在所有点成立。对于$x^n$在$[0, 1)$上，@pit:fs-n-depends-on-x已表明没有单一的$N$能对所有点成立。区别仍然是量词的顺序，如同第六章中的一致连续性。

::: definition def:uniform-convergence (一致收敛)
设$f_n, f : D \to \mathbb{R}$。序列$(f_n)$**一致收敛**到$f$（在$D$上），是指：对每个$\varepsilon > 0$，存在一个$N$，使得
$$ |f_n(x) - f(x)| < \varepsilon \quad\text{for all } n \ge N \text{ and all } x \in D . $$ {#eq:fs-uniform}
:::

这里$N$只依赖于$\varepsilon$。一致收敛意味着逐点收敛到同一个$f$：固定$x$在@eq:fs-uniform中。从图形上看，对所有$n \ge N$，$f_n$的图像都落在以$f$的图像为中心、半高为$\varepsilon$的带状区域内，覆盖整个$D$。@fig:fs-uniform-band展示了一个最终进入每个带状区域的序列，以及一个对每个$n$都离开该带状区域的序列。

::: figure fig:fs-uniform-band {fig=n1-uniform-band width=1}
(a) 在$[-1, 1]$上，以$|x|$的图像为中心、半高为$\varepsilon = 0.25$的带状区域，其中画出了$n = 2$时的$f_n(x) = \sqrt{x^2 + 1/n^2}$（虚线）和$n = 5$。误差至多为$1/n$，所以$f_5$留在带状区域内；$f_2$在 0 附近离开它。(b) 以$x^n$在$[0, 1)$上的极限 0 为中心、半高为$0.2$的带状区域。$x^n$的图像在$x = 0.2^{1/n}$处离开这个带状区域；当$n = 5$时在$0.7248$处离开，当$n = 20$时在$0.9227$处离开。无论$n$多大，每个$x^n$都会离开它。
:::

$D$的最大误差决定了问题的结论，所以我们为它命名。

::: definition def:uniform-norm (一致范数)
设$g : D \to \mathbb{R}$有界。$g$在$D$上的**一致范数**是
$$ \lVert g \rVert_D = \sup_{x \in D} |g(x)| . $$
当$D$明确时，我们写作$\lVert g \rVert$。
:::

上述上确界由完备性公理（@def:reals-supremum）保证存在，因为$\{|g(x)| : x \in D\}$有界且非空。对于在$[a, b]$上连续的$g$，由@thm:extreme-value知其最大值存在，也就是这个上确界。范数衡量函数之间的距离：$\lVert f - g \rVert_D$是两个图像在$D$上的最大垂直距离；如果没有最大距离，就是这些距离的上确界。

::: proposition prop:fs-norm-rules (一致范数的法则)
设$g, h : D \to \mathbb{R}$有界且$c \in \mathbb{R}$。则$\lVert g \rVert_D \ge 0$，等号成立当且仅当$g = 0$；$\lVert cg \rVert_D = |c|\,\lVert g \rVert_D$；以及
$$ \lVert g + h \rVert_D \le \lVert g \rVert_D + \lVert h \rVert_D . $$
:::

::: proof
前两条法则由每一点处$|g(x)|$的同名法则推出。对第三条，由@thm:reals-triangle可得，对每个$x \in D$都有$|g(x) + h(x)| \le |g(x)| + |h(x)| \le \lVert g \rVert_D + \lVert h \rVert_D$。所以右边是集合$\{|g(x) + h(x)| : x \in D\}$的一个上界，上确界不超过这个上界。
:::

::: lean prop:fs-norm-rules
:::

::: proposition prop:fs-uniform-norm (用范数刻画一致收敛)
设$f_n, f : D \to \mathbb{R}$。则$f_n \to f$在$D$上一致成立，当且仅当对所有充分大的$n$，$f_n - f$都有界，并且$\lVert f_n - f \rVert_D \to 0$。
:::

::: proof
设$f_n \to f$一致成立，并设$\varepsilon > 0$。按@eq:fs-uniform取$N$。当$n \ge N$时，数$\varepsilon$是$|f_n(x) - f(x)|$在$D$上的上界，所以$f_n - f$有界，且$\lVert f_n - f \rVert_D \le \varepsilon$。因此$\lVert f_n - f \rVert_D \to 0$。反之，设$\lVert f_n - f \rVert_D < \varepsilon$在$n \ge N$时成立。则对所有$x \in D$和$n \ge N$，$|f_n(x) - f(x)| \le \lVert f_n - f \rVert_D < \varepsilon$成立。
:::

这就给出了判断给定序列的方法。先求逐点极限$f$，再计算或估计$M_n = \lVert f_n - f \rVert_D$。若$M_n \to 0$，则收敛一致；若$M_n \not\to 0$，则不一致。要证明不一致，只需找到点$x_n \in D$和$\varepsilon > 0$，使得对无穷多个$n$都有$|f_n(x_n) - f(x_n)| \ge \varepsilon$。

::: example ex:fs-uniform (判断一致收敛)
1. $x^n$在$[0, a]$上，其中$0 < a < 1$。极限为 0，且$\lVert x^n \rVert_{[0, a]} = a^n \to 0$，因为$x^n$递增。所以收敛一致。在$[0, 1)$上，每个$n$的范数都是 1，所以那里的收敛不一致。
2. $f_n(x) = \sqrt{x^2 + 1/n^2}$在$[-1, 1]$上，极限为$|x|$。分子分母同乘$\sqrt{x^2 + 1/n^2} + |x| \ge 1/n$：
$$ 0 \le f_n(x) - |x| = \frac{1/n^2}{\sqrt{x^2 + 1/n^2} + |x|} \le \frac{1/n^2}{1/n} = \frac1n , $$
等号在$x = 0$处成立。所以$\lVert f_n - |x| \rVert = 1/n \to 0$，收敛一致。
3. $h_n(x) = \dfrac{nx}{1 + n^2x^2}$在$[0, 1]$上。在$x = 0$处，所有取值都是 0；当$x > 0$时，$0 \le h_n(x) \le nx/(n^2x^2) = 1/(nx) \to 0$。所以$h_n \to 0$逐点成立。但$h_n(1/n) = \tfrac12$对每个$n$都成立，所以点$x_n = 1/n$和$\varepsilon = \tfrac12$表明收敛不一致。在$[a, 1]$上，当$a > 0$时，界$1/(nx) \le 1/(na)$给出$\lVert h_n \rVert_{[a, 1]} \le 1/(na) \to 0$，所以那里的收敛一致。
:::

在第三个例子中，极限 0 连续，但收敛仍不一致：一个固定高度的隆起会移到点 0。若不知道极限，要证明一致收敛，我们使用柯西准则，如同第四章中的级数一样。

::: proposition prop:uniform-cauchy (一致收敛的柯西准则)
函数序列$f_n : D \to \mathbb{R}$在$D$上一致收敛到某个函数，当且仅当：对每个$\varepsilon > 0$，存在一个$N$，使得
$$ |f_n(x) - f_m(x)| < \varepsilon \quad\text{for all } m, n \ge N \text{ and all } x \in D . $$ {#eq:fs-uniform-cauchy}
:::

::: proof
设$f_n \to f$一致成立，取$N$使得$|f_n(x) - f(x)| < \varepsilon/2$对$n \ge N$和所有$x$成立。当$m, n \ge N$时，$|f_n(x) - f_m(x)| \le |f_n(x) - f(x)| + |f(x) - f_m(x)| < \varepsilon$。

反之，假设@eq:fs-uniform-cauchy。对每个固定的$x \in D$，数列$(f_n(x))$是柯西数列，所以由@thm:cauchy-criterion，它有极限；记为$f(x)$。令$\varepsilon > 0$，并按@eq:fs-uniform-cauchy取$N$使得$\varepsilon/2$成立。固定$n \ge N$，当$x \in D$时，对所有$m \ge N$，有$|f_n(x) - f_m(x)| < \varepsilon/2$。令$m \to \infty$：由@prop:limit-preserves-le，有$|f_n(x) - f(x)| \le \varepsilon/2 < \varepsilon$。这对所有$n \ge N$和所有$x \in D$成立，所以$f_n \to f$一致。
:::

::: pitfall pit:fs-uniform-pieces
在每个集合上都一致收敛，并不保证在这些集合的并集上一致收敛。幂函数$x^n$在每个满足$a < 1$的$[0, a]$上一致收敛，但在这些区间的并集$[0, 1)$上不一致：当$a$趋近 1 时，界$a^n$越来越差。对于两个集合或有限个集合的并集，上述结论成立；取这些$N$中最大的一个即可。
:::

::: check chk:fs-uniform
1. 计算 $\lVert x - x^2 \rVert_{[0, 1]}$。
2. $f_n(x) = \dfrac{x}{1 + nx}$在$[0, \infty)$上是否一致地趋于0？
3. $f_n(x) = x/n$是否在$\mathbb{R}$上一致趋于0？在$[-5, 5]$上呢？
:::
