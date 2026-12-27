---
title: 度量空间中的柯西序列
---

数列的项都接近某一点时，称这个数列收敛。柯西数列的定义要求更少：各项必须彼此接近。它没有提到极限，因此我们不必知道候选点，就能在空间内检查。本章中$(X, d)$是一个度量空间。

::: definition def:cmpl-cauchy (柯西序列)
一个序列$(x_n)$在$X$中是**柯西序列**，当且仅当对每一个$\varepsilon > 0$，都存在一个$N$，使得
$$ d(x_m, x_n) < \varepsilon \quad \text{for all } m, n \ge N . $$
:::

::: lean def:cmpl-cauchy
:::

对$\mathbb{R}$上的通常距离，这就是N1中的定义（@def:cauchy-sequence）。用文字说，数列从$N$开始的后段直径不超过$\varepsilon$。特别地，所有满足$n \ge N$的项$x_n$都位于以$x_N$为球心、半径为$\varepsilon$的球内，如@fig:cmpl-cauchy-tail所示。

::: figure fig:cmpl-cauchy-tail {fig=n3-cmpl-cauchy-tail width=0.6}
平面上的一个柯西数列。各项绕一个点转动并逐渐靠近它。从下标$N$起，所有项都位于以$x_N$为球心、半径为$\varepsilon$的阴影球内；对更小的$\varepsilon$，有更靠后的$N$满足要求。
:::

关于实数柯西数列的初步结论，在每个度量空间中都成立，证明也相同。

::: proposition prop:cmpl-cauchy-bounded (柯西序列与极限)
设$(x_n)$是$X$中的一个数列。

1. 若$(x_n)$收敛，则它是一个柯西序列。
2. 若$(x_n)$是柯西数列，则它的各项组成的集合有界。
3. 若$(x_n)$是柯西序列，且它的某个子列收敛于$x$，则$x_n \to x$。
:::

::: proof
对于第1部分，设$x_n \to x$，$\varepsilon > 0$。存在一个$N$，使得当$n \ge N$时$d(x_n, x) < \varepsilon/2$。对于$m, n \ge N$，三角不等式给出$d(x_m, x_n) \le d(x_m, x) + d(x, x_n) < \varepsilon$。

对于第2部分，取$\varepsilon = 1$，并取对它成立的$N$。于是当$n \ge N$时，$d(x_n, x_N) < 1$。令$r$大于$1$，也大于所有满足$n < N$的有限多个数$d(x_n, x_N)$。所有项都位于$B(x_N, r)$中。

对于第3部分，设$x_{n_k} \to x$，$\varepsilon > 0$。选择$N$，使得当$m, n \ge N$时$d(x_m, x_n) < \varepsilon/2$；再选择$k$，使得$n_k \ge N$且$d(x_{n_k}, x) < \varepsilon/2$。对于$n \ge N$，得到$d(x_n, x) \le d(x_n, x_{n_k}) + d(x_{n_k}, x) < \varepsilon$。
:::

::: lean prop:cmpl-cauchy-bounded
:::

第1部分的逆命题在许多空间中不成立，这种失效正是本章的主题。

::: example ex:cmpl-cauchy-examples (有极限与无极限的柯西序列)
1. 在$\mathbb{Q}$中以通常距离定义，设$a_n$为$\sqrt 2$从下方的十进制近似值，其小数点后有$n - 1$位，如@fig:cmpl-opening所示。则$a_n \le a_m < a_n + 10^{1 - n}$成立于$m \ge n$，因此$|a_m - a_n| < 10^{1-n}$，且$(a_n)$是$\mathbb{Q}$中的柯西序列。在$\mathbb{R}$中，它收敛于$\sqrt 2$。若它在$\mathbb{Q}$中有极限$q$，则$q$也将是其在$\mathbb{R}$中的极限，由极限的唯一性得$q = \sqrt 2$。这与@thm:no-rational-square-two矛盾。所以$(a_n)$在$\mathbb{Q}$中没有极限。
2. 在离散空间中，取$\varepsilon = 1$。于是柯西数列满足当$m, n \ge N$时$d(x_m, x_n) < 1$，即$x_m = x_n$。所以柯西数列是最终为常数的数列，这种数列都在空间中收敛。
3. 在$\mathbb{Q}$中取2进距离，@ex:ms-2-adic-series的部分和$s_n = 2^n - 1$满足当$m > n$时$|s_m - s_n|_2 = |2^n (2^{m - n} - 1)|_2 = 2^{-n}$。所以$(s_n)$是柯西数列，并收敛于$-1$。
4. 在$\mathbb{R}$上取度量$d(x, y) = |\arctan x - \arctan y|$。数列$x_n = n$满足当$m, n \ge N$时$d(x_m, x_n) \le \tfrac{\pi}{2} - \arctan N$，所以它是关于$d$的柯西数列。它没有极限：若极限$x$存在，就需要$\arctan n \to \arctan x$，而$\arctan n \to \tfrac{\pi}{2}$，$\arctan x < \tfrac{\pi}{2}$。
:::

第4部分说明，柯西数列依赖于度量，而不只依赖于其开集。其中的度量$d$等价于通常度量（@exr:mtop-arctan-metric），所以两个度量有相同的收敛数列，但$x_n = n$只对$d$是柯西数列。可比的度量性质更好。若$c\, d \le d' \le C\, d$，如@eq:ms-comparable所示，则由$d(x_m, x_n) < \varepsilon / C$推出$d'(x_m, x_n) < \varepsilon$。所以对$d$的每个柯西数列也是对$d'$的柯西数列，反过来也一样。特别地，$d_1$、$d_2$和$d_\infty$在$\mathbb{R}^m$上有相同的柯西数列。

若数列的步长按等比数列的速度缩小，它便是柯西数列。这个判别法往往是证明该性质最快的方法，它还会在@sec:cmpl-reals-padics的5进数以及第8章的压缩映射中再次出现。

::: proposition prop:cmpl-geometric-steps (几何步长)
设$C \ge 0$和$0 \le r < 1$，且对每个$n$有$d(x_n, x_{n+1}) \le C r^n$。则$(x_n)$是柯西数列，且当$m > n$时$d(x_n, x_m) \le C r^n / (1 - r)$。
:::

::: proof
当$m > n$时，把三角不等式应用$m - n - 1$次，再用等比级数的和，得到
$$ d(x_n, x_m) \le \sum_{k=n}^{m-1} d(x_k, x_{k+1}) \le C \sum_{k=n}^{m-1} r^k \le \frac{C r^n}{1 - r} . $$
当$n \to \infty$时，右边趋于$0$。所以对每个$\varepsilon > 0$，存在某个$N$，使$C r^N / (1 - r) < \varepsilon$，于是当$m > n \ge N$时$d(x_n, x_m) < \varepsilon$。
:::

::: lean prop:cmpl-geometric-steps
:::

这个判别法要求步长的和有界，且和为有限数。步长小还不够：调和级数的部分和$1 + \tfrac12 + \dots + \tfrac1n$的步长为$\tfrac{1}{n+1} \to 0$，它们不是$\mathbb{R}$中的柯西数列。

::: check chk:cmpl-cauchy
1. $x_n = \sqrt n$是$\mathbb{R}$中的柯西数列吗？它的步长$\sqrt{n+1} - \sqrt n$趋于$0$。
2. 在$\mathbb{Q}$中取3进距离，$x_n = 3^n$是柯西数列吗？$y_n = 3^{-n}$呢？
3. 在$C[0, 1]$中取一致距离，证明$f_n(x) = \sum_{k=1}^n x^k / k!$是柯西数列，可用@prop:cmpl-geometric-steps或直接估计。
:::
