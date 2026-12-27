---
title: 导数说明了函数的哪些性质
---

中值定理把关于$f'$的事实转化为关于$f$的事实。如果我们知道$f'$在某个区间上的界或符号，那么@eq:mvt-mean-value就给出每条弦的同一界或符号，从而给出差值$f(y) - f(x)$的同一界或符号。

::: proposition prop:zero-derivative-constant (导数为零)
设$f$在区间$I$上连续，并在$I$的每个内点$x$可导，且$f'(x) = 0$。则$f$在$I$上是常数。
:::

::: proof
设$x < y$为$I$的点。位于$x$与$y$之间的所有点都是$I$的内点。由@thm:mean-value可知，存在一个$c \in (x, y)$满足$f(y) - f(x) = f'(c)(y - x) = 0$。因此，对所有$x, y \in I$都有$f(x) = f(y)$。
:::

::: lean prop:zero-derivative-constant
:::

::: corollary cor:mvt-same-derivative (相等的导数)
若$f$和$g$在区间$I$上可导且$f' = g'$成立，则$f - g$在$I$上为常数。
:::

::: proof
将@prop:zero-derivative-constant应用于$f - g$，其导数为$f' - g' = 0$。
:::

一个区间上的函数由其导数和一个函数值确定。如果$f'(x) = 3x^2$在$\mathbb{R}$上且$f(1) = 2$，则$f - x^3$为常数，该常数为$f(1) - 1 = 1$。因此$f(x) = x^3 + 1$。第11章利用这一点来计算积分。

::: pitfall pit:mvt-interval-needed
区间@prop:zero-derivative-constant不能被任何集合所替代。函数$f(x) = x/|x|$在区间$\mathbb{R} \setminus \{0\}$上每一点的导数为0，但$f(-1) = -1$且$f(1) = 1$。它的定义域由两个区间组成，且$f$在每个区间上为常数。
:::

$f'$的符号给出了$f$的方向。如果对所有$x, y \in I$，由$x < y$可以推出$f(x) \le f(y)$，我们就说$f$在$I$上递增；如果由$x < y$可以推出$f(x) \ge f(y)$，就说它递减。严格的形式见@def:strictly-monotone。

::: proposition prop:derivative-sign-monotone (导数的符号)
设$f$在区间$I$上连续，并在$I$的每个内点可导。

1. 若$f' \ge 0$在内点成立，则$f$在$I$上递增；若$f' > 0$在那里成立，则$f$在$I$上严格递增。
2. 若$f' \le 0$在内点成立，则$f$在$I$上递减；若$f' < 0$在那里成立，则$f$在$I$上严格递减。
3. 如果$f$在$I$上递增，则对每个内点$x$都有$f'(x) \ge 0$。
:::

::: proof
设$x < y$在$I$中。由@thm:mean-value知，存在内点$c \in (x, y)$，使得$f(y) - f(x) = f'(c)(y - x)$。若$f'(c) \ge 0$，则差值$\ge 0$；若$f'(c) > 0$，则差值$> 0$。这就证明了1；2的证明相同，只是符号相反。对于3，若$f$递增，则商$\big(f(x + h) - f(x)\big)/h$在$h > 0$和$h < 0$处都为$\ge 0$，因为分子与$h$同号。于是它的极限$f'(x)$为$\ge 0$。
:::

@fig:mvt-monotone-sign给出了三次多项式的这个命题。

::: figure fig:mvt-monotone-sign {fig=n1-monotone-sign width=0.8}
上面是$f(x) = \tfrac13 x^3 - x^2 - 3x$的图像。下面是它的导数$f'(x) = x^2 - 2x - 3 = (x + 1)(x - 3)$及其符号。在$f' > 0$的地方，即$(-\infty, -1)$和$(3, \infty)$上，函数$f$上升，那里它的图像用彩色画出。在$f' < 0$的地方，即$(-1, 3)$上，它下降。
:::

严格形式的逆命题不成立：$x^3$是严格递增的，但在0点导数为0。根据第3部分，严格递增函数具有$f' \ge 0$，且不再有更多性质。单个点上导数为正也并不足够：@exr:mvt-positive-at-point给出一个导数为$f'(0) > 0$的函数，该函数在0的任意邻域内都不递增。

这个命题可以找出临界点之间的局部极值。在@fig:mvt-monotone-sign中，$f$在$(-\infty, -1]$上上升，在$[-1, 3]$上下降，所以在$-1$处有局部极大值。它在$[-1, 3]$上下降，在$[3, \infty)$上上升，所以在3处有局部极小值。这就是一阶导数检验：在$f'$由$+$变为$-$的地方有局部极大值，在它由$-$变为$+$的地方有局部极小值。

::: example ex:mvt-bernoulli (伯努利不等式)
对每个整数$n \ge 1$和每个$x > -1$，都有$(1 + x)^n \ge 1 + nx$。设$g(x) = (1 + x)^n - 1 - nx$在$(-1, \infty)$上。则$g'(x) = n\big((1 + x)^{n - 1} - 1\big)$。当$-1 < x \le 0$时这是$\le 0$，当$x \ge 0$时这是$\ge 0$。所以$g$在$(-1, 0]$上递减，在$[0, \infty)$上递增，且对所有$x > -1$都有$g(x) \ge g(0) = 0$。
:::

$|f'|$的界给出了$f$变化快慢的界。

::: proposition prop:mvt-lipschitz (导数的界)
设$f$在区间$I$上连续，并在内点可导，且在这些点有$|f'(x)| \le M$。则对所有$x, y \in I$，$|f(x) - f(y)| \le M|x - y|$。
:::

::: proof
对于$x \ne y$，@thm:mean-value给出$x$与$y$之间的$c$，满足$|f(x) - f(y)| = |f'(c)|\,|x - y| \le M|x - y|$。
:::

例如，对$x, y \in [-1, 1]$有$|x^3 - y^3| \le 3|x - y|$，因为那里有$|3t^2| \le 3$。如果某个函数对某个$M$具有这个性质，就称它为利普希茨函数。由@exr:cont-lipschitz，它一致连续。第13章用这个界来证明牛顿法收敛。

::: check chk:mvt-consequences
1. 证明$x^3 + x$在$\mathbb{R}$上严格递增。
2. 找出函数$x^3 - 12x$在哪些区间上递增，在哪些区间上递减，以及它的局部极值。
3. 设$f'(x) = 2x + 1$在$\mathbb{R}$上成立，且$f(0) = 3$。求$f$。
:::
