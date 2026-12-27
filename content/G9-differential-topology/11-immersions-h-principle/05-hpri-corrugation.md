---
title: 波纹化
---

一条环路有了正确的平均值。怎样作出一个导数沿着这条环路走的映射呢？我们给映射加上一个小波，并让这个波快速地振荡。

## 一个有两个斜率的函数

::: example ex:hpri-zigzag (在给定函数附近，斜率为 $1$ 和 $-1$)
设 $f \colon [0, 1] \to \mathbb{R}$ 是 $C^1$ 函数，且 $|f'| < 1$。我们要找一个在 $f$ 附近的分段线性函数 $f_N$，它的斜率始终为 $1$ 或 $-1$。由中值定理，在每个区间 $[i/N, (i + 1)/N]$ 上，函数 $f$ 的增长量为 $\sigma/N$，其中 $|\sigma| < 1$。让 $f_N$ 从 $f(i/N)$ 出发。它在区间的前一段、长度为 $(1 + \sigma)/2N$ 的部分以斜率 $1$ 上升，在剩余长度为 $(1 - \sigma)/2N$ 的部分下降。总共增长 $\sigma/N$，因此对所有 $i$ 都有 $f_N(i/N) = f(i/N)$。

每个 $x$ 都有一个距离不超过 $1/2N$ 的点 $i/N$。两个函数在 $x$ 与 $i/N$ 之间的变化都不超过这个距离。所以 $|f_N - f| \leq 1/N$。函数 $f_N$ 可以任意接近 $f$，但它的导数根本不接近 $f'$。它在小区间上的导数的*平均*接近 $f'$。

这里导数在 $1$ 和 $-1$ 之间跳跃。集合 $\{1, -1\}$ 不连通，因此光滑函数做不到这一点。在 $\mathbb{R}^2$ 中，单位圆是连通的，所以光滑波是可能的。
:::

## 公式

为下节使用，我们允许参数。设$U \subseteq \mathbb{R}^d \times \mathbb{R}^m$为开集，包含点$q = (p, x)$，且$f \colon U \to \mathbb{R}^n$为光滑函数。我们用$\partial_i$表示在方向$x_i$上的导数。固定一个方向$j \in \{1, \dots, m\}$。对每个$q \in U$，令$\gamma_q$为位于$\mathbb{R}^n$中的闭合曲线，其随$(q, s)$变化是光滑的，并具有平均值
$$ \overline{\gamma_q} = \partial_j f(q) . $$ {#eq:hpri-mean}
设 $\chi \colon U \to [0, 1]$ 是光滑的。对自然数 $N$，令
$$ f_N(q) = f(q) + \frac{\chi(q)}{N} \, \Gamma(q, N x_j) , \qquad \Gamma(q, u) = \int_0^u \bigl( \gamma_q(s) - \partial_j f(q) \bigr) \, ds . $$ {#eq:hpri-corrugation}
这是 Theillière [@theilliere2022] 给出的公式。我们说 $f_N$ 是由 $f$ 沿方向 $j$ 经过*波纹化*得到的。

::: proposition prop:hpri-corrugation (波纹化) {lean="none: Mathlib has the derivatives and the integrals that the proof uses, but no corrugation; the Lean project on the sphere eversion has it outside of Mathlib"}
设 $K \subset U$ 是紧集。令 $c_0 = \max |\chi(q) \Gamma(q, u)|$，并对 $1 \leq i \leq m$ 令 $c_i = \max |\partial_i (\chi \Gamma)(q, u)|$，其中各最大值取自 $q \in K$ 和 $u \in [0, 1]$。那么对所有 $q \in K$ 和所有 $N \geq 1$，

1. $|f_N(q) - f(q)| \leq c_0 / N$;
2. 对每个 $i \neq j$，有 $|\partial_i f_N(q) - \partial_i f(q)| \leq c_i / N$；
3. $\bigl| \partial_j f_N(q) - \bigl( (1 - \chi(q)) \, \partial_j f(q) + \chi(q) \, \gamma_q(N x_j) \bigr) \bigr| \leq c_j / N$.
:::

::: proof
@eq:hpri-corrugation 中的被积函数关于 $s$ 的周期为 $1$，并由 @eq:hpri-mean 知其平均值为 $0$。因此对所有 $q \in U$ 有 $\Gamma(q, u + 1) = \Gamma(q, u)$，对导数 $\partial_i \Gamma$ 也成立。所以 $[0, 1]$ 上的最大值是对所有 $u \in \mathbb{R}$ 的上界。这就证明了第一个论断。$\frac{1}{N} (\chi\Gamma)(q, N x_j)$ 沿方向 $i \neq j$ 的导数是 $\frac{1}{N} \partial_i(\chi\Gamma)(q, N x_j)$。这就给出了第二个论断。沿方向 $j$ 求导时，链式法则多出一项，其中因子 $N$ 抵消了：
$$ \partial_j f_N = \partial_j f + \frac{1}{N} \partial_j(\chi\Gamma)(q, N x_j) + \chi(q) \bigl( \gamma_q(N x_j) - \partial_j f(q) \bigr) . $$
这就是第三个论断。
:::

所以在 $\chi = 1$ 处，沿方向 $j$ 的导数沿环路 $\gamma_q$ 取值，误差为 $1/N$ 的量级。其他导数和映射本身都可以任意小。在 $\chi = 0$ 处，什么也不变。当 $\chi$ 介于 $0$ 和 $1$ 之间时，该导数接近线段上的一点，这个线段连接 $\partial_jf(q)$ 与环路上的一点。这个点可能落在允许导数的集合 $\Omega$ 之外。我们必须在下一节中处理这个问题。

旧方法不用 $f_N$，而是取 $f$ 在 $x_j = 0$ 处的值，再加上 $\int_0^{x_j} \gamma_{(\dots, s, \dots)}(Ns) \, ds$。这样，误差在一个周期上不会抵消，反而会累加起来。而在 @eq:hpri-corrugation 中，有界函数 $\Gamma$ 只是除以 $N$，不需要对长区间积分。

## 细管中的长曲线

::: example ex:hpri-long-curve (三倍长)
设 $c \colon S^1 \to \mathbb{R}^2$ 是一条正则闭曲线，其单位切向量为 $T(s)$，单位法向量为 $n(s)$，且对所有 $s$ 有 $\ell > |c'(s)|$。我们找一条在 $c$ 附近的曲线，其速度恒为 $\ell$。导数必须留在半径为 $\ell$ 的圆上。我们使用环路
$$ \gamma_s(u) = \ell \Bigl( \cos\bigl( \alpha(s) \cos 2\pi u \bigr) T(s) + \sin\bigl( \alpha(s) \cos 2\pi u \bigr) n(s) \Bigr) , $$ {#eq:hpri-bessel-loop}
这些环路沿圆弧来回摆动。平均值沿 $n$ 的分量是 $0$，因为把 $u$ 平移 $1/2$ 会改变正弦的符号。因此 $\overline{\gamma_s} = \ell J(\alpha(s)) \, T(s)$，其中
$$ J(\alpha) = \int_0^1 \cos(\alpha \cos 2\pi u) \, du . $$
这就是贝塞尔函数 $J_0$。我们有 $J(0) = 1$，且对 $0 < \alpha < \pi$ 有 $J'(\alpha) < 0$，因为当 $0 < |y| \leq 1$ 时 $y \sin(\alpha y) > 0$。$J$ 的第一个零点是 $\alpha \approx 2.4048$。因此存在光滑的 $\alpha(s)$，满足 $J(\alpha(s)) = |c'(s)|/\ell$，且 @eq:hpri-mean 成立。

对单位圆 $c(s) = e^{2\pi i s}$，取 $\ell = 6\pi$。于是 $J(\alpha) = 1/3$，且 $\alpha \approx 1.8114$。波纹化后的曲线 $c_N$ 的长度接近 $6\pi \approx 18.850$，是圆周长的三倍。程序计算了长度以及到圆的最大距离：

| $N$ | $c_N$ 的长度 | 最大 $\lvert c_N - c \rvert$ |
| --- | --- | --- |
| $10$ | 18.870 | 0.370 |
| $30$ | 18.852 | 0.123 |
| $100$ | 18.850 | 0.037 |

距离约为 $3.7/N$。由 @prop:hpri-corrugation 可知，长度的误差至多为 $1/N$ 的量级，而这里的误差还要更小。@fig:hpri-corrugation 展示了这些曲线。
:::

::: figure fig:hpri-corrugation {fig=g9-hpri-corrugation width=1.0}
单位圆附近三条长度几乎相同的曲线，单位圆用虚线表示。(a) $N = 10$。(b) $N = 30$。(c) $N = 100$。波越来越小，但斜率不变。
:::

曲线$c_N$趋近于圆，但它们的长度并不趋近于圆的长度。因此，曲线的长度不连续地依赖于曲线在点之间的距离。它依赖于导数。

::: pitfall pit:hpri-c0 (距离近，并不表示导数也近。)
在@prop:hpri-corrugation中，映射$f_N$一致收敛于$f$。沿方向$j$的导数不收敛，除非循环是常量。像“$f_N$接近$f$”这样的说法必须说明在何种拓扑意义下成立。本章中，这表示值之间的距离。
:::

::: check chk:hpri-corrugation
1. 设$f = 0$在$\mathbb{R}$，$\chi = 1$和$\gamma(s) = \cos 2\pi s$。计算$f_N$和$c_0$。
2. 设 $n = 1$，且所有循环 $\gamma_q$ 的值都在 $(0, \infty)$ 中。@eq:hpri-mean 对 $f$ 说了什么？
3. $f_N$（@ex:hpri-zigzag）来自不连续的环路。是哪些环路？对$0 \leq u \leq 1$，$\Gamma(q, u)$是什么？
:::
