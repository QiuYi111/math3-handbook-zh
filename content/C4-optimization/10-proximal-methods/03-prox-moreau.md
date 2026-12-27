---
title: 非扩张映射与 Moreau 包络
---

向闭凸集的投影不会增大距离（@prop:cvxs-nonexpansive）。每个邻近算子都有这一性质，且形式更强。本节证明这一点，并用$f$构造一个光滑函数，使其最小点与原函数相同。

## 牢固非扩张映射

::: definition def:prox-firmly-nonexpansive (非扩张映射与牢固非扩张映射)
映射$T \colon \mathbb{R}^n \to \mathbb{R}^n$若对所有$x, y$都有$\lVert Tx - Ty \rVert \le \lVert x - y \rVert$，则称为**非扩张的**。若下式成立，则称为**牢固非扩张的**：
$$ \lVert Tx - Ty \rVert^2 \le \langle Tx - Ty, x - y \rangle \qquad \text{for all } x, y \in \mathbb{R}^n . $$ {#eq:prox-firmly}
:::

::: lean def:prox-firmly-nonexpansive
:::

非扩张映射是 Lipschitz 映射，其常数为 $1$。压缩映射（@def:cmap-contraction）的常数小于 $1$，因此恰好有一个不动点（@thm:cmap-banach）。非扩张映射可能没有不动点（$x \mapsto x + 1$），也可能有多个不动点（如恒等映射），因此巴拿赫不动点定理不适用于这种情况。

牢固非扩张映射是非扩张映射：由柯西-施瓦茨不等式，@eq:prox-firmly推出$\lVert Tx - Ty \rVert^2 \le \lVert Tx - Ty \rVert \lVert x - y \rVert$。记$u = Tx - Ty$和$w = x - y$。由于$\lVert w - u \rVert^2 = \lVert w \rVert^2 - 2 \langle u, w \rangle + \lVert u \rVert^2$，条件@eq:prox-firmly等价于
$$ \lVert Tx - Ty \rVert^2 + \lVert (x - Tx) - (y - Ty) \rVert^2 \le \lVert x - y \rVert^2 . $$ {#eq:prox-firmly-sum}
所以，当$T$成立时，映射$I - T$是牢固非扩张的。在一维情况下，映射$T$对所有$x \ne y$都满足$0 \le (Tx - Ty)/(x - y) \le 1$，当且仅当它是牢固非扩张的：它不减小，且斜率至多为$1$。向$[a, b]$的投影$x \mapsto \max(a, \min(b, x))$就是一个例子。

::: theorem thm:prox-firmly-nonexpansive (邻近算子是牢固非扩张的)
设$f$是恰当的、凸的且闭的，并设$\lambda > 0$。则$\operatorname{prox}_{\lambda f}$是牢固非扩张的，因此也是非扩张的。
:::

::: lean thm:prox-firmly-nonexpansive
:::

证明的思路很短，细节留给@exr:prox-firmly-nonexpansive-proof。设$p = \operatorname{prox}_{\lambda f}(x)$，$q = \operatorname{prox}_{\lambda f}(y)$。

1. 由@prop:prox-characterization得$(x - p)/\lambda \in \partial f(p)$，并得$(y - q)/\lambda \in \partial f(q)$。
2. 在$p$处对$q$写出次梯度不等式，在$q$处对$p$写出次梯度不等式，再把两式相加。$f$的取值相互抵消，剩下的是$\langle (x - p) - (y - q), p - q \rangle \ge 0$，即@eq:prox-firmly。

第 2 步的不等式$\langle g_p - g_q, p - q \rangle \ge 0$对次梯度$g_p \in \partial f(p)$和$g_q \in \partial f(q)$表明：次微分是单调映射。若$C$是闭凸的，@prop:prox-indicator-projection把该定理加强为@prop:cvxs-nonexpansive的更强形式：$P_C$是牢固非扩张的。@fig:prox-firmly在多边形上验证了这一点。

::: figure fig:prox-firmly {fig=c4-prox-firmly width=0.8}
多边形$C$来自@fig:cvxs-projection，其顶点依次为$(0, 0)$、$(3, 0)$、$(4, 2)$、$(2, 3)$和$(0, 2)$。点$y = (\frac{18}{5}, \frac{37}{10})$投影到边上的一点$P(y) = (3, \frac52)$，点$y' = (-\frac45, -\frac{9}{10})$投影到顶点$P(y') = (0, 0)$。这里$\lVert P(y) - P(y') \rVert^2 = \frac{61}{4}$，$\langle P(y) - P(y'), y - y' \rangle = \frac{247}{10}$，正如@eq:prox-firmly所述。在形式@eq:prox-firmly-sum中，两次移动$y - P(y)$与$y' - P(y')$之差是一个向量，其长度平方为$\frac{637}{100}$，且$\frac{61}{4} + \frac{637}{100} = \frac{1081}{50} \le \lVert y - y' \rVert^2 = \frac{1013}{25}$。
:::

## Moreau 包络

@eq:prox-operator中的最小值本身是$v$的一个有用函数。

::: definition def:prox-moreau-envelope (Moreau包络)
设$f$为恰当、凸且闭合的，且设$\lambda > 0$。函数$f$关于参数$\lambda$的**Moreau包络**是
$$ M_{\lambda f}(v) = \min_{x \in \mathbb{R}^n} \Big( f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2 \Big) = f(p) + \frac{1}{2\lambda} \lVert p - v \rVert^2 , \qquad p = \operatorname{prox}_{\lambda f}(v) . $$ {#eq:prox-envelope}
:::

::: lean def:prox-moreau-envelope
:::

选择$x = v$得到$M_{\lambda f}(v) \le f(v)$。包络在每处都是有限的，即使在$f = +\infty$处也是如此。对于闭凸集$C$的指示函数，它等于$\frac{1}{2\lambda} d(v, C)^2$，其中$d(v, C)$是$v$到$C$的距离。

::: theorem thm:prox-moreau-smooth (Moreau包络是光滑的) {lean="none: the proof of differentiability needs a long two sided estimate that Mathlib does not have"}
设$f$是恰当、凸且闭的，且设$\lambda > 0$。则$M_{\lambda f}$在$\mathbb{R}^n$上是凸且可微的，且
$$ \nabla M_{\lambda f}(v) = \frac{1}{\lambda} \big( v - \operatorname{prox}_{\lambda f}(v) \big) , $$ {#eq:prox-envelope-gradient}
这个梯度是$\frac{1}{\lambda}$-Lipschitz的，因此$M_{\lambda f}$是$\frac{1}{\lambda}$-光滑的。函数$M_{\lambda f}$和$f$有相同的最小值和相同的最小值点。
:::

证明的步骤有三个，其中@exr:prox-moreau-smooth-proof要求详细说明。写出$p = \operatorname{prox}_{\lambda f}(v)$和$g = (v - p)/\lambda$。

1. *凸性。* 函数$(x, v) \mapsto f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$是联合凸函数，而$M_{\lambda f}$是它关于变量$x$的最小值（部分最小值）。应用@prop:cvxf-partial-min。
2. *梯度。* 在$M_{\lambda f}(w)$的定义中令$x = p$，得到上面的上界$M_{\lambda f}(w) \le M_{\lambda f}(v) + \langle g, w - v \rangle + \frac{1}{2\lambda} \lVert w - v \rVert^2$。将$v$和$w$互换，并由@eq:prox-firmly-sum知$I - \operatorname{prox}_{\lambda f}$是强非扩张的，就得到下方那个符号相反的同样上界。因此$M_{\lambda f}(w) - M_{\lambda f}(v) - \langle g, w - v \rangle = O(\lVert w - v \rVert^2)$，而$g$就是梯度。
3. *常数与最小值点。* 映射$I - \operatorname{prox}_{\lambda f}$是非扩张的，所以由@eq:prox-envelope-gradient可知它是$\frac{1}{\lambda}$-Lipschitz的。梯度恰好在算子的不动点处为零；由@prop:prox-fixed-points可知，这些不动点正是$f$的最小值点。在这样的点上，$M_{\lambda f}(v) = f(v)$。

因此，我们可以用一个与$f$有相同最小值点的光滑函数来代替这个非光滑函数。在包络上以步长$\lambda$做一步梯度下降，得到$v - \lambda \nabla M_{\lambda f}(v) = \operatorname{prox}_{\lambda f}(v)$，这就是近端点法。统计学用绝对值的包络来拟合含有离群值的数据。

::: proposition prop:prox-huber (绝对值的包络)
对于$\lambda > 0$，函数$f(x) = \lvert x \rvert$的莫罗包络是Huber函数
$$ M_{\lambda f}(v) = \begin{cases} \dfrac{v^2}{2\lambda} , & \lvert v \rvert \le \lambda , \\[1ex] \lvert v \rvert - \dfrac{\lambda}{2} , & \lvert v \rvert > \lambda , \end{cases} $$ {#eq:prox-huber}
导数为$\max(-1, \min(1, v/\lambda))$。
:::

::: proof
把@prop:prox-soft-thresholding中的$p = S_\lambda(v)$代入@eq:prox-envelope。若$\lvert v \rvert \le \lambda$，则$p = 0$，且$M_{\lambda f}(v) = v^2/(2\lambda)$。若$v > \lambda$，则$p = v - \lambda$，且$M_{\lambda f}(v) = v - \lambda + \lambda^2/(2\lambda) = v - \lambda/2$；由对称性，$v < -\lambda$也一样。由@eq:prox-envelope-gradient，导数为$(v - S_\lambda(v))/\lambda$，它在$[-\lambda, \lambda]$上等于$v/\lambda$，在闭区间外等于$\pm 1$。
:::

::: lean prop:prox-huber
:::

Huber函数在$0$附近是二次的，在远处像$\lvert v \rvert$一样增长。它位于$\lvert v \rvert$下方，最多低$\lambda/2$；这个差距在$\lvert v \rvert \ge \lambda$时达到。@fig:prox-huber画出了$\lambda$取三个值时的图像。

::: figure fig:prox-huber {fig=c4-prox-huber width=0.8}
绝对值$\lvert v \rvert$（实线）及其在$\lambda = \frac12$、$1$和$2$时的莫罗包络。每条包络在$[-\lambda, \lambda]$上是抛物线$v^2/(2\lambda)$，在区间外是直线$\lvert v \rvert - \lambda/2$，两者在点$(\lambda, \lambda/2)$处相接，斜率同为$1$。$\lambda$越大，函数越光滑，梯度恒为$1/\lambda$，并且位置越低，越远离$\lvert v \rvert$。
:::

## 莫罗分解

$f$及其共轭$f^*$（@def:cvxf-conjugate）的邻近算子，把每个向量分成两部分。

::: proposition prop:prox-moreau-decomposition (莫罗分解) {lean="none: the proof needs subdifferentials of the conjugate function, which Mathlib does not have"}
设$f$为恰当、凸且闭合的。则对每一个$v \in \mathbb{R}^n$
$$ v = \operatorname{prox}_f(v) + \operatorname{prox}_{f^*}(v) . $$ {#eq:prox-moreau-decomposition}
:::

::: proof
共轭 $f^*$是凸且闭合的（@sec:cvxf-conjugate），并且由@prop:prox-well-defined的证明第一步可知它是恰当的。因此$\operatorname{prox}_{f^*}$有定义。设$p = \operatorname{prox}_f(v)$和$q = v - p$。由@prop:prox-characterization得$q \in \partial f(p)$。由@eq:cvxf-inverse-subgradient可知这等于$p \in \partial f^*(q)$，即$v - q \in \partial f^*(q)$。由@prop:prox-characterization对$f^*$成立，这意味着$q = \operatorname{prox}_{f^*}(v)$。
:::

对于$f = \lvert x \rvert$，共轭是$[-1, 1]$的指示函数，所以分解写作$v = S_1(v) + \max(-1, \min(1, v))$：软阈值化加上对$[-1, 1]$的投影。对于子空间$V$，$\iota_V$的共轭是$\iota_{V^\perp}$，分解为$v = P_V v + P_{V^\perp} v$，这就是线性代数中的正交分解。范数的共轭是其对偶范数单位球的指示函数，所以范数的邻近算子等于$v$减去一个球上的投影。

::: check chk:prox-moreau
对于$f(x) = \lvert x \rvert$和$\lambda = 1$，由@eq:prox-envelope-gradient计算$M_{\lambda f}(3)$、$M_{\lambda f}(0.5)$和它们在该处的导数。在$v = 3$和$v = 0.5$处验证@eq:prox-moreau-decomposition。然后判断$\mathbb{R}$上的映射$x \mapsto 2x$、$x \mapsto -x$和$x \mapsto \frac12 x$中哪些是非扩张的，哪些是强非扩张的。
:::
