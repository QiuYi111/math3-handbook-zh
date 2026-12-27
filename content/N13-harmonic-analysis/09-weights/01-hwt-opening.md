---
title: 哪些是度量？
---

设$w > 0$是$\mathbb{R}^n$上的可测函数，并设$1 < p < \infty$。我们问：是否存在常数$C$，使得
$$ \int (Mf)^p \, w \, dx \le C \int |f|^p \, w \, dx \qquad \text{for all measurable } f . $$ {#eq:hwt-question}

## 两个测试函数

设$n = 1$、$p = 2$和$w(x) = |x|^a$。

::: example ex:hwt-test (在线上，$p = 2$的两个极限)
*在$0$处过于奇异。* 设$a \le -1$和$f = 1_{[1, 2]}$。当$|x| < 1$时，球$(x - 3, x + 3)$包含$[1, 2]$，因此$Mf(x) \ge \frac16$。式@eq:hwt-question的右边至多为$C$，因为在$[1, 2]$上有$|x|^a \le 1$。左边至少为$\frac{1}{36} \int_{-1}^1 |x|^a \, dx = \infty$。

太小在$0$。设$a \ge 1$，且设$f(x) = \frac{1}{|x| \log (1/|x|)}$在$|x| < \frac12$处，其余部分为$f = 0$。由于$|x|^{a - 2} \le |x|^{-1}$在那里，
$$ \int |f|^2 \, |x|^a \, dx \le 2 \int_0^{1/2} \frac{dx}{x \log^2 (1/x)} = \frac{2}{\log 2} . $$
但$\int_0^{1/2} f \, dx = \infty$，因为$-\log \log \frac1x$是$f$在$(0, \frac12)$上的一个原函数。所以对每个$x$，$Mf(x) = \infty$都成立，因此$Mf$不在$L^2(|x|^a \, dx)$中。可见$L^2(|x|^a \, dx)$中的函数不必局部可积。
:::

对于一般的$p$和$n$，答案形式相同。

::: proposition prop:hwt-power (权重幂) {lean="none: Mathlib has the integral of a power of the norm, but no weighted bound of a maximal function"}
设$1 < p < \infty$和$a \in \mathbb{R}$。算子$M$在$L^p(\mathbb{R}^n)$上关于测度$|x|^a \, dx$是有界的，当且仅当$-n < a < n(p - 1)$。
:::

这个例子说明了$p = 2$和$n = 1$的必要性。其余部分见@exr:hwt-power，其中用到@thm:hwt-muckenhoupt。

## 测函数共有的特性

设@eq:hwt-question对某个$w$成立。设$Q$是一个立方体，并设$f \ge 0$在$Q$外为零。当$x \in Q$时，以$x$为中心、半径为$\sqrt n \, \ell(Q)$的球除一个零测集外包含$Q$。所以
$$ Mf(x) \ge \frac{1}{\omega_n n^{n/2}} \, f_Q \qquad (x \in Q) . $$ {#eq:hwt-lower}
设$w(E) = \int_E w \, dx$为集合$E$的测度。由@eq:hwt-question可得
$$ (f_Q)^p \, w(Q) \le C \, (\omega_n n^{n/2})^p \int_Q f^p \, w \, dx . $$ {#eq:hwt-test-cube}
不等式在$f$较大而$w$较小时最难处理。我们选择$f$使得$f^p w = f$在$Q$上成立，即$f = w^{-1/(p - 1)}$。此时右边的积分是$|Q| f_Q$。若$f_Q$为有限值，则进行除法运算得
$$ \Big( \frac{1}{|Q|} \int_Q w \, dx \Big) \Big( \frac{1}{|Q|} \int_Q w^{-1/(p - 1)} \, dx \Big)^{p - 1} \le C \, (\omega_n n^{n/2})^p . $$ {#eq:hwt-necessary}
所以，对$M$的一个界给出了所有这些乘积在一切立方体上的一个界。对于$[0, 1]$上的$w = |x|^a$，当$a \le -1$时第一个因子为无穷，而当$a \ge p - 1$时第二个因子为无穷。这正是该命题的两个极限情形。

::: definition def:hwt-weight (重量) {lean="none: Mathlib uses measures with a density and has no name for these functions"}
**权函数**，或称权，是$w$上的局部可积函数$\mathbb{R}^n$，且对几乎每个$x$有$0 < w(x) < \infty$。$L^p(w)$是测度$w \, dx$所对应的空间$L^p$，其范数为$\lVert f \rVert_{L^p(w)} = \big( \int |f|^p \, w \, dx \big)^{1/p}$。
:::

测度$w \, dx$是Radon测度，且与$dx$有相同的零测集。在第一章中，权允许在某个集合上取$0$。从现在起，权几乎处处为正。特别地，$L^\infty(w) = L^\infty$，所以“几乎处处”只有一个含义。

::: check chk:hwt-opening
1. 对于哪些$a$，$M$在$L^3(\mathbb{R}^2)$上关于测度$|x|^a \, dx$是有界的？
2. 设$w = 1$在$[0, 1]$上，$w = 0$在其他地方。为什么这个$w$不满足@eq:hwt-question？
3. @eq:hwt-necessary在哪里使用了$f_Q$是有限的？如果不知道它是否有限，我们可以怎么做？
:::
