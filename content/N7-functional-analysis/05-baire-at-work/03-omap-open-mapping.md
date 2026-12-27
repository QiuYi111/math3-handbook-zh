---
title: 开映射定理
---

连续映射把开集的原像映为开集。开映射则相反：它把开集映为开集。投影$(x, y) \mapsto x$从$\mathbb{R}^2$到$\mathbb{R}$是开的，线性映射从$\mathbb{R}^n$到$\mathbb{R}^m$也是开的。N3的注记答应，贝尔定理会把这一点推广到巴拿赫空间。全文记$B_X$为$X$的开单位球，$B(y, r)$为$Y$中以$y$为球心、$r$为半径的开球。

::: theorem thm:omap-open-mapping (开映射定理)
设$X$和$Y$为巴拿赫空间，且$T \in B(X, Y)$是满射的。

1. $T$将$X$的每一个开集映射到$Y$的一个开集。
2. 存在常数$c$，使得每个$y \in Y$都可写成某个$x$的$T x$，且满足$\lVert x \rVert \le c \lVert y \rVert$。
:::

::: lean thm:omap-open-mapping
:::

这是**巴拿赫空间的开映射定理**。证明分三步。第一步用$Y$的完备性和贝尔定理。第二步用$X$的完备性。

::: proof
*第一步：$T(B_X)$的闭包包含一个球。* 设$K$为$T(B_X)$的闭包。集合$T(B_X)$是凸且对称的，$-y \in T(B_X)$对每个$y \in T(B_X)$成立，其闭包$K$也是凸的。由于$T$是满射，$Y = \bigcup_n T(n B_X) \subseteq \bigcup_n n K$成立。每个$n K$都是闭集，且$Y$是完备的。根据@cor:baire-category的第3部分，某个$n K$包含一个球$B(y_0, r)$。由对称性可知，$n K$也包含$B(-y_0, r)$。每个$y$在$\lVert y \rVert < r$成立时，是$n K$中两个点的中点$\frac12 (y_0 + y) + \frac12 (-y_0 + y)$，因此由凸性得$y \in n K$。结合$\delta = r/n$可得$B(0, \delta) \subseteq K$，如@fig:omap-baire-step所示。通过缩放，对每个$t > 0$，$T(t B_X)$的闭包都包含$B(0, t \delta)$。

*步骤2：逐次逼近。* 设$\lVert y \rVert < \delta$。由步骤1可知存在$x_1$，满足$\lVert x_1 \rVert < 1$和$\lVert y - T x_1 \rVert < \delta/2$。把步骤1用于$t = \frac12$，可知存在$x_2$，满足$\lVert x_2 \rVert < \frac12$和$\lVert y - T x_1 - T x_2 \rVert < \delta/4$。由归纳法可得$x_k$，满足
$$ \lVert x_k \rVert < 2^{1-k} , \qquad \lVert y - T s_k \rVert < \delta \, 2^{-k} , \qquad s_k = x_1 + \dots + x_k , $$ {#eq:omap-approximation}
如同@fig:omap-approximation。级数$\sum_k x_k$绝对收敛，因此在Banach空间$X$（@thm:nsp-absolute-series）中收敛到某个$x$。于是$\lVert x \rVert \le \sum_k \lVert x_k \rVert < 2$，且$T x = \lim_k T s_k = y$。这说明$B(0, \delta) \subseteq T(2 B_X)$，所以$B(0, \delta/2) \subseteq T(B_X)$。

*步骤3：开集。* 设$U \subseteq X$为开集，设$x \in U$且$x + \varepsilon B_X \subseteq U$。由步骤2知，$T(U)$包含$T x + \varepsilon T(B_X) \supseteq B(T x, \varepsilon \delta / 2)$。因此$T(U)$是开集。对于第2部分，设$y \ne 0$和$y' = \frac{\delta}{4 \lVert y \rVert} y$。由步骤2得$x' \in B_X$且$T x' = y'$，而$x = \frac{4 \lVert y \rVert}{\delta} x'$具有$T x = y$和$\lVert x \rVert \le \frac{4}{\delta} \lVert y \rVert$。
:::

::: figure fig:omap-baire-step {fig=n7-omap-baire-step width=0.95}
第一步证明。左：闭凸集$n K$覆盖$Y$，所以其中有一个包含一个球。右：由对称性与凸性，该球可移到原点。
:::

::: figure fig:omap-approximation {fig=n7-omap-approximation width=0.95}
证明的第二步，关于$T(a, b) = (a, 0.8 \, b)$在$\mathbb{R}^2$上。每个修正项$x_k$的长度是前一项的一半，部分和$s_k$收敛到$x$，而$T s_k$收敛到$y$。
:::

第一步仅在$T(B_X)$的闭包中找到一个球，因为巴拿赫分类定理适用于闭集，第二步则去掉闭包。闭单位球的像不必是闭集。对于$T a = \sum_k (1 - \frac1k) a_k$在$\ell^1$上，每个$a$若满足$\lVert a \rVert_1 \le 1$，就有$|T a| \le \sum_k (1 - \frac1k) |a_k| < 1$，而$T e_k = 1 - \frac1k \to 1$。因此，闭单位球的像是$(-1, 1)$。

第二步仅使用两个事实：$T(B_X)$的闭包包含一个以$0$为中心的球，且$X$是完备的。第5.4节再次使用了第二步，但没有用到Baire定理。

一个线性映射$T$若满足$T(B_X) \supseteq B(0, \delta)$，就是满射，因为它的像是一个包含$0$附近一个球的子空间。因此，开线性映射是满射的，且该定理的条件是必要的。如果没有完备性，该定理就不成立：从最大值范数到范数$\lVert f \rVert_1 = \int_0^1 |f|$的恒等映射$C[0, 1]$是有界的且满射的，但第5.4节表明它不是开映射。

## 可控解

第二部分指出，方程$T x = y$有一个解，其范数受$y$的范数控制。该定理给出了一个常数$c$，但没有给出具体公式。在简单例子中，我们可以找到最佳常数。设$X = C^1[0, 1]$，其范数为$\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$。这是一个巴拿赫空间，如第5.5节所示。从$X$到$C[0, 1]$的算子$D f = f'$是有界的，且满足$\lVert D \rVert \le 1$。它是满射的，因为对任意$(V g)(x) = \int_0^x g$，都有$D(V g) = g$。

$f' = g$的解是具有常数$C$的函数$V g + C$。设$m$和$M$分别为$V g$的最小值和最大值。则有$M - m \le \lVert g \rVert_\infty$，因为$|V g(x) - V g(t)| \le |x - t| \, \lVert g \rVert_\infty$。由$C = -\frac12 (m + M)$可得$\lVert V g + C \rVert_\infty \le \frac12 \lVert g \rVert_\infty$。因此第2部分成立，常数为$c = \frac32$。没有更小的常数可行。对于$g = 1$，每个解都是$f(x) = x + C$，且$\lVert x + C \rVert_\infty \ge \frac12$，所以$\lVert f \rVert_{C^1} \ge \frac32 \lVert g \rVert_\infty$。

第一部分说的是每一点附近的同样情形。如果$g$接近$f_0'$，那么$g = f'$对接近$f_0$的函数$f$成立，例如$f = f_0 + V(g - f_0')$，且满足$\lVert f - f_0 \rVert_{C^1} \le 2 \lVert g - f_0' \rVert_\infty$。

::: check chk:omap-open-mapping
1. $\mathbb{R}^2$上的投影$(x, y) \mapsto x$是否闭，即它是否把闭集映成闭集？考虑集合$x y = 1$。
2. 在第2步中，为什么$x$位于$2 B_X$之中，而不是仅仅位于它的闭包之中？
3. 设$T(a, b) = (a, 0.5 \, b)$在$\mathbb{R}^2$上，取欧几里得范数。求最大的$\delta$，使$B(0, \delta) \subseteq T(B_X)$成立。比较证明中的常数$c = 4/\delta$与可能的最小常数$c$。
:::
