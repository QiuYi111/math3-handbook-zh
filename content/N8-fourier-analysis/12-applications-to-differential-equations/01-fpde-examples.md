---
title: 变成代数的方程
---

变换将$\partial_j$变为乘以$2\pi i \xi_j$（@prop:tdis-rules）。因此，它将拉普拉斯算子$\Delta = \partial_1^2 + \dots + \partial_n^2$变为乘以$\sum_j (2\pi i \xi_j)^2 = -4\pi^2 |\xi|^2$。

## 四个方程

设$u(x, t)$依赖于$x \in \mathbb{R}^n$和时间$t$。我们只对$x$取变换（对每个固定的$t$），并把结果记作$\hat u(\xi, t)$。下表列出本章的四个方程。第三个方程里$n = 1$，第二个空间变量$y > 0$代替了时间。

| 公式 | 在频率 $\xi$时 | $\hat f(\xi)$的因子 |
| --- | --- | --- |
| 热量，$u_t = \Delta u$ | $\hat u_t = -4\pi^2 \lvert\xi\rvert^2 \hat u$ | $e^{-4\pi^2 t \lvert\xi\rvert^2}$ |
| 波，$u_{tt} = \Delta u$ | $\hat u_{tt} = -4\pi^2 \lvert\xi\rvert^2 \hat u$ | $\cos(2\pi t \lvert\xi\rvert)$ |
| 兰兰，$u_{xx} + u_{yy} = 0$ | $\hat u_{yy} = 4\pi^2 \xi^2 \hat u$ | $e^{-2\pi y \lvert\xi\rvert}$ |
| 薛定谔，$i u_t + \Delta u = 0$ | $\hat u_t = -4\pi^2 i \lvert\xi\rvert^2 \hat u$ | $e^{-4\pi^2 i t \lvert\xi\rvert^2}$ |

每一行中，$f$是函数$u$在$t = 0$处或在$y = 0$处的值。波动方程对$t$是二阶的，所以还需要初速度$u_t = g$，在$t = 0$处。表中给出$g = 0$时的解。拉普拉斯方程对每个$\xi \ne 0$有两个解。另一个解$e^{2\pi y |\xi|}$比$|\xi|$的任何幂增长都快，我们舍弃它。@sec:fpde-half-plane说明了什么关于$u$的条件允许这样做。

::: example ex:fpde-transport (纯输运)
设$c \in \mathbb{R}$，并在直线上设$u_t + c \, u_x = 0$，其中$u(x, 0) = f(x)$。在频率$\xi$处，这是$\hat u_t = -2\pi i c \xi \, \hat u$，所以$\hat u(\xi, t) = e^{-2\pi i c t \xi} \hat f(\xi)$。由平移法则（@prop:tdis-rules），这是$u(x, t) = f(x - ct)$的变换。函数$f$的图像以速度$c$移动，形状不变。
:::

## 什么是解

对$f \in \mathcal{S}(\mathbb{R}^n)$，我们在经典意义下检验方程。对更粗糙的数据，我们让$u(t)$对每个$t$是缓增分布。若存在$C$和$N$，使得对所有$t \in J$和所有$\psi \in \mathcal{S}(\mathbb{R}^n)$都有$|u(t)(\psi)| \le C q_N(\psi)$，则称一族$u(t)$（$t$在区间$J$中）是*有界的*。这里$q_N$是由@eq:tdis-qn给出的半范数之和。导数$u'(t)$是在配对之后取的：$u'(t)(\psi)$是数$u(t)(\psi)$的导数。

::: lemma lem:fpde-product (乘积法则) {lean="none: Mathlib has no differentiable families of tempered distributions"}
设$v(t) \in \mathcal{S}'(\mathbb{R}^n)$对$t \in J$构成有界族。设对每个$\psi \in \mathcal{S}(\mathbb{R}^n)$，$t \mapsto v(t)(\psi)$在$J$上连续，并在$s \in J$处可导，导数为$v'(s)(\psi)$。设当$t \to s$时，在$\mathcal{S}(\mathbb{R}^n)$中有$\varphi_t \in \mathcal{S}(\mathbb{R}^n)$$\frac{\varphi_t - \varphi_s}{t - s} \to \varphi_s'$。则$t \mapsto v(t)(\varphi_t)$在$s$处有导数$v'(s)(\varphi_s) + v(s)(\varphi_s')$。
:::

::: proof
对于$t \ne s$我们有
$$ \frac{v(t)(\varphi_t) - v(s)(\varphi_s)}{t - s} = v(t) \Big( \frac{\varphi_t - \varphi_s}{t - s} - \varphi_s' \Big) + v(t)(\varphi_s') + \frac{v(t)(\varphi_s) - v(s)(\varphi_s)}{t - s} . $$
第一项至多是某个函数的$C q_N(\cdot)$，该函数在$\mathcal{S}(\mathbb{R}^n)$中趋于$0$。第二项由连续性趋于$v(s)(\varphi_s')$，第三项趋于$v'(s)(\varphi_s)$。
:::

对每个方程，我们用函数$\varphi_t$检验$\hat u(t)$；该函数在每个频率上反向求解方程。于是导数为$0$，数据确定$\hat u(t)$。

::: check chk:fpde-examples
1. 求直线上$u_t = u_{xxx}$对应的$\hat f(\xi)$的因子。它的绝对值是多少？
2. 表中哪些因子对所有$\xi$的绝对值都是$1$？哪些因子在$|\xi| \to \infty$时趋于$0$？
3. 对$u_t = \Delta u - u$关于$x$取变换，并求解。
:::
