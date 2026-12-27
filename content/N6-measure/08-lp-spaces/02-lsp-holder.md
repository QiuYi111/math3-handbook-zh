---
title: 杨不等式、霍尔德不等式和闵可夫斯基不等式
---

两个指数 $p, q \in [1, \infty]$ 满足 $\frac1p + \frac1q = 1$，其中 $\frac1\infty = 0$，称为**共轭指数**。因此 $1$ 与 $\infty$ 互为共轭，$2$ 与自身共轭，$3$ 与 $\frac32$ 互为共轭。对于 $1 < p < \infty$，其共轭为 $q = \frac{p}{p - 1}$，且 $(p - 1)(q - 1) = 1$。

## 乘积的杨不等式

@fig:lsp-young画出了 $p = 3$ 时的曲线 $y = x^{p - 1}$。由于 $(p - 1)(q - 1) = 1$，同一条曲线也是 $x = y^{q - 1}$。

::: figure fig:lsp-young {fig=n6-lsp-young width=0.85}
曲线 $y = x^{p - 1}$，其中 $p = 3$，$a = 1.2$。曲线下方在 $[0, a]$ 上的面积是 $\frac{a^p}{p}$（蓝色），曲线左侧到高度 $b$ 的面积是 $\frac{b^q}{q}$（橙色）。两者一起覆盖矩形 $[0, a] \times [0, b]$。左：$b = 1 < a^{p - 1}$。右：$b = 2 > a^{p - 1}$。矩形外的部分是 @eq:lsp-young-ab 中的缺口。
:::

::: proposition prop:lsp-young-ab (乘积的杨不等式)
设$1 < p < \infty$，设$q$为其共轭，设$a, b \ge 0$。则
$$ ab \le \frac{a^p}{p} + \frac{b^q}{q} , $$ {#eq:lsp-young-ab}
当且仅当$b = a^{p - 1}$时取等。
:::

::: proof
面积分别为 $\int_0^a x^{p - 1} \, dx = \frac{a^p}{p}$ 和 $\int_0^b y^{q - 1} \, dy = \frac{b^q}{q}$。矩形 $[0, a] \times [0, b]$ 中的每一点 $(x, y)$ 都满足 $y \le x^{p - 1}$，所以它在曲线下方；或者满足 $y > x^{p - 1}$，即 $x < y^{q - 1}$，所以它在曲线左侧。因此 $ab \le \frac{a^p}{p} + \frac{b^q}{q}$。两个区域只在曲线上相交，曲线的面积为 $0$，所以两边之差等于两区域在矩形外的部分的面积。若 $b = a^{p - 1}$，曲线经过角点 $(a, b)$。此时曲线下的区域都在高度 $b$ 以下，曲线左侧的区域都在 $x = a$ 左侧，所以差为 $0$。若 $b < a^{p - 1}$，则 $b^{q - 1} < a$，曲线下的区域包含满足 $b^{q - 1} < x < a$ 和 $b < y < x^{p - 1}$ 的点。这个集合有正面积，且在矩形上方。若 $b > a^{p - 1}$，曲线左侧的区域同样包含矩形右侧一个正面积的集合。两种情形下不等式都是严格的。
:::

## 霍尔德不等式

例如，设 $[0, 1]$ 上的 $f(x) = x$ 和 $g(x) = x^2$。则 $\int f g = \frac14$，而 $\lVert f \rVert_2 \lVert g \rVert_2 = (\frac13 \cdot \frac15)^{1/2} \approx 0.258$。该定理说明，第一个数从不超过第二个数。

::: theorem thm:lsp-holder (霍尔德不等式)
设$p$和$q$为共轭指数，设$f$和$g$为函数。则
$$ \lVert f g \rVert_1 \le \lVert f \rVert_p \, \lVert g \rVert_q . $$ {#eq:lsp-holder}
当 $1 < p < \infty$ 且 $0 < \lVert f \rVert_p, \lVert g \rVert_q < \infty$ 时，等号成立当且仅当 $|f|^p / \lVert f \rVert_p^p = |g|^q / \lVert g \rVert_q^q$ 几乎处处成立。
:::

::: proof
对于 $p = 1$，$|f g| \le |f| \, \lVert g \rVert_\infty$ 几乎处处成立；积分即可。情形 $p = \infty$ 相同。设 $1 < p < \infty$。若 $\lVert f \rVert_p = 0$，则 $f = 0$ 几乎处处成立，且两边都为 $0$。$g$ 同理。若一个范数为 $\infty$，另一个不为 $0$，则无需证明。否则令 $F = |f| / \lVert f \rVert_p$，$G = |g| / \lVert g \rVert_q$，使得 $\int F^p = \int G^q = 1$。由逐点成立的 @eq:lsp-young-ab，
$$ \int F G \, d\mu \le \frac1p \int F^p \, d\mu + \frac1q \int G^q \, d\mu = 1 , $$
于是 @eq:lsp-holder 成立。等号成立当且仅当函数 $\frac{F^p}{p} + \frac{G^q}{q} - F G \ge 0$ 的积分为 $0$，因此它几乎处处为 $0$。由 @prop:lsp-young-ab，这意味着 $G = F^{p - 1}$，即 $G^q = F^p$，几乎处处成立。
:::

这是**霍尔德不等式**。对于$p = q = 2$，它就是柯西-施瓦茨不等式$\int |f g| \le \lVert f \rVert_2 \lVert g \rVert_2$。在上面的例子中，$g / f = x$不是常数，因此不等式是严格的。

## 闵可夫斯基不等式

::: theorem thm:lsp-minkowski (闵可夫斯基不等式)
设$1 \le p \le \infty$和$f, g \in L^p(\mu)$。则$\lVert f + g \rVert_p \le \lVert f \rVert_p + \lVert g \rVert_p$。
:::

::: proof
对于 $p = 1$，积分 $|f + g| \le |f| + |g|$ 即可。对于 $p = \infty$，这是 @sec:lsp-norms 中的界。设 $1 < p < \infty$。由 @eq:lsp-sum-bound 得 $\lVert f + g \rVert_p < \infty$。由于 $(p - 1) q = p$，霍尔德不等式给出
$$ \int |f| \, |f + g|^{p - 1} \le \lVert f \rVert_p \Big( \int |f + g|^p \Big)^{1/q} = \lVert f \rVert_p \, \lVert f + g \rVert_p^{p - 1} , $$
对 $g$ 代替 $f$ 的情形也一样。把两式相加，并利用 $|f + g|^p \le (|f| + |g|) \, |f + g|^{p - 1}$：
$$ \lVert f + g \rVert_p^p \le \big( \lVert f \rVert_p + \lVert g \rVert_p \big) \lVert f + g \rVert_p^{p - 1} . $$
如果$\lVert f + g \rVert_p > 0$，除以$\lVert f + g \rVert_p^{p - 1}$。
:::

这是**闵可夫斯基不等式**，即范数 $\lVert \cdot \rVert_p$ 的三角不等式。所以 $L^p(\mu)$ 对 $1 \le p \le \infty$ 是赋范空间，距离为 $\lVert f - g \rVert_p$。对于 $p = 1$，只要 $f g \ge 0$ 就取等号。所以 @fig:lsp-unit-balls 中 $p = 1$ 的单位球有平直的边。

## 詹森不等式

在概率空间上，积分就是平均值。凸函数在平均值处的值，不超过该凸函数本身的平均值。取 $\varphi(t) = t^2$ 时，这就是 $(\int f)^2 \le \int f^2$。

::: proposition prop:lsp-jensen (詹森不等式)
设$\mu(X) = 1$，设$\varphi$在开区间$I$上是凸函数，且$f$在$I$中可积。则$\int f \, d\mu \in I$，且
$$ \varphi\Big( \int f \, d\mu \Big) \le \int \varphi \circ f \, d\mu , $$ {#eq:lsp-jensen}
右边可能为$\infty$。
:::

::: proof
设 $t_0 = \int f$。若 $I$ 有左端点 $\alpha$，则 $f - \alpha > 0$，由 @prop:lint-zero-ae 得 $\int (f - \alpha) > 0$，且 $t_0 > \alpha$。右端点同理，所以 $t_0 \in I$。由 @lem:mvt-three-chords，$\varphi$ 上 $t_0$ 左侧任意弦的斜率，都不超过右侧任意弦的斜率。因此存在数 $c$ 介于两者之间，使得
$$ \varphi(t) \ge \varphi(t_0) + c \, (t - t_0) \qquad (t \in I) . $$
这些斜率界还使 $\varphi$ 连续，所以 $\varphi \circ f$ 可测。它位于可积函数 $\varphi(t_0) + c (f - t_0)$ 之上，所以积分有定义，积分得 $\int \varphi \circ f \ge \varphi(t_0) + c (t_0 - t_0) = \varphi(t_0)$。
:::

这是**詹森不等式**。P1 对期望的形式陈述了它（@thm:jensen），@sec:lsp-link-p1对两者作了比较。

## 包含关系

在 $(0, 1)$ 上，函数 $x^{-a}$（其中 $a > 0$）属于 $L^p$ 当且仅当 $a p < 1$，因为 $\int_0^1 x^{-ap} \, dx$ 恰好在这时有限。在 $(1, \infty)$ 上，它属于 $L^p$ 当且仅当 $a p > 1$。在 $0$ 附近，指数越大，峰值越大。在 $\infty$ 附近，指数越大，尾部越小。@fig:lsp-inclusions 画出了这两种情形。

::: figure fig:lsp-inclusions {fig=n6-lsp-inclusions width=0.95}
左图：在 $(0, 1]$ 上的 $x^{-1/2}$（蓝色）面积为 $2$，但其平方 $x^{-1}$（橙色）的面积为无穷大，所以 $x^{-1/2}$ 属于 $L^1(0, 1)$，不属于 $L^2(0, 1)$。右图：在 $[1, \infty)$ 上的 $x^{-1}$（蓝色）的面积为无穷大，但其平方 $x^{-2}$（橙色）的面积为 $1$，所以 $x^{-1}$ 属于 $L^2(1, \infty)$，不属于 $L^1(1, \infty)$。
:::

$L^1(\mathbb{R})$ 和 $L^2(\mathbb{R})$ 互不包含。有限测度没有尾部，计数测度没有峰值，所以这两种情形各有一个包含关系成立。

::: proposition prop:lsp-inclusions (包含关系)
设 $1 \le p < r \le \infty$。

1. 若 $\mu(X) < \infty$，则 $\lVert f \rVert_p \le \mu(X)^{1/p - 1/r} \lVert f \rVert_r$，所以 $L^r(\mu) \subseteq L^p(\mu)$。
2. 对于 $\mathbb{N}$ 上的计数测度，有 $\lVert x \rVert_r \le \lVert x \rVert_p$，所以 $\ell^p \subseteq \ell^r$。
:::

::: proof
1. 对于$r = \infty$，$\int |f|^p \le \lVert f \rVert_\infty^p \, \mu(X)$。对于$r < \infty$，将霍尔德不等式应用于$|f|^p \cdot 1$，指数为$\frac{r}{p}$及其共轭指数$\frac{r}{r - p}$：
$$ \int |f|^p \le \Big( \int |f|^r \Big)^{p/r} \mu(X)^{1 - p/r} . $$
两边取幂 $\frac1p$。
2. 两边都按 $x$ 缩放，因此设 $\lVert x \rVert_p = 1$。则每个 $|x_k| \le 1$，所以 $|x_k|^r \le |x_k|^p$ 且 $\sum_k |x_k|^r \le 1$。对于 $r = \infty$，每个 $|x_k| \le \lVert x \rVert_p$。
:::

在概率空间上，第一部分说明 $\lVert f \rVert_p$ 随 $p$ 增大，就像 @fig:lsp-opening 中的 $f$ 那样。

::: check chk:lsp-holder
1. 求$4$和$\frac54$的共轭。
2. 对 $p = 2$、$a = 3$ 和 $b = 1$ 检验 @eq:lsp-young-ab。$a = 3$ 时何时取等号？
3. 对于哪些 $p$，$x^{-1/3}$ 属于 $L^p(0, 1)$？
:::
