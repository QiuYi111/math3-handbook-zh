---
title: 练习
---

::: exercise exr:cvar-three-matrices {level=1}
求图形$[0, 1]^2$在矩阵$\begin{pmatrix} 3 & 1 \\ 1 & 2 \end{pmatrix}$、$\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$和$\begin{pmatrix} 0 & 2 \\ -3 & 0 \end{pmatrix}$作用下的像的面积。
:::

::: exercise exr:cvar-image-ball {level=1}
设$T : \mathbb{R}^3 \to \mathbb{R}^3$为线性函数，且满足$\det T = -2$。求$m(T(B(0, 1)))$和$m(T^{-1}(B(0, 1)))$。
:::

::: exercise exr:cvar-ellipsoid {level=2}
求椭球体$\{ x^2 / a^2 + y^2 / b^2 + z^2 / c^2 \le 1 \}$的体积$a, b, c > 0$。
:::

::: exercise exr:cvar-power-ball3 {level=2}
对于哪些$a$，函数$|x|^{-a}$在$\mathbb{R}^3$的单位球上可积？求该积分。
:::

::: exercise exr:cvar-normal-ratio {level=2}
设$X$和$Y$相互独立且服从标准正态分布。求$X / Y$的密度函数。
:::

::: exercise exr:cvar-cantor-image {level=2}
设$c$为康托函数，$K$为康托集（@prop:ldiff-cantor）。证明$c(K) = [0, 1]$。为何这不与@thm:cvar-lipschitz-null矛盾？
:::

::: exercise exr:cvar-gaussian-moments {level=2}
设 $k \in \mathbb{R}$。证明当 $k > -n$ 时，有 $\int_{\mathbb{R}^n} |x|^k e^{-|x|^2} \, dm(x) = \pi^{n/2} \, \Gamma(\frac{n + k}{2}) / \Gamma(\frac n2)$，且当 $k \le -n$ 时，积分发散。求出当 $n = 3$ 和 $k = -1$ 时的值。
:::

::: exercise exr:cvar-lower-dimension {level=2}
设 $k < n$，设 $\psi : \mathbb{R}^k \to \mathbb{R}^n$为 $C^1$。证明 $m(\psi(\mathbb{R}^k)) = 0$。
:::

::: exercise exr:cvar-compute {level=2 compute=true}
使用实现了@alg:cvar-image-area的Go包`jacobian`，对$k = 10$、$100$和$1000$分别求`ImageArea(k)`和`Quadrature(k)`，并与$\frac{17}{3}$比较。
:::

::: exercise exr:cvar-lean {level=2 lean=true}
在Lean中使用Mathlib，对$f : \mathbb{R} \to \mathbb{R}$证明$\int f(2x) \, dx = \frac12 \int f(x) \, dx$。然后找出@thm:cvar-change-of-variables的陈述。
:::

::: exercise exr:cvar-fold {level=3}
设$\varphi(x, y) = (x, y^2)$为@ex:cvar-fold的折痕，且设$E = [0, 1] \times [-1, 1]$。比较$m(\varphi(E))$与$\int_E |\det D\varphi| \, dm$。然后证明$\int_E |\det D\varphi| \, dm = \int_{\mathbb{R}^2} N \, dm$，其中$N(u, v)$是$E$中被$\varphi$映射到$(u, v)$的点的个数。
:::

::: exercise exr:cvar-injective {level=3}
设$\varphi : U \to \mathbb{R}^n$为$C^1$且在开集$U$上是一一对应的。证明对$\varphi(U)$上的每一个可测函数$f \ge 0$，@eq:cvar-cov成立，即使$\det D\varphi$有零点。
:::

::: exercise exr:cvar-sphere-uniform {level=3}
设$X$在$\mathbb{R}^n$上具有密度$(2\pi)^{-n/2} e^{-|x|^2/2}$。证明对任一Borel集$A \subseteq S^{n-1}$有$\mathbb{P}(X / |X| \in A) = \sigma(A) / \sigma(S^{n-1})$，且$|X|$与$X / |X|$相互独立。
:::

::: exercise exr:cvar-sphere-moments {level=3}
利用 $\sigma$（@thm:cvar-polar）的旋转不变性，证明 $\int_{S^{n-1}} \xi_i \xi_j \, d\sigma(\xi)$ 等于 $0$（$i \ne j$）和 $\omega_n$ 等于 $i = j$。然后证明 $\int_{B(0, 1)} x_1^2 \, dm(x) = \frac{\omega_n}{n + 2}$，并验证 $n = 1$ 和 $n = 2$ 的情况。
:::

::: exercise exr:cvar-jacobi1841 {level=4 source=jacobi1841}
雅可比研究了$n$个$n$元函数的偏导数所组成的行列式。证明他的乘积法则$\det D(\varphi \circ \psi)(x) = \det D\varphi(\psi(x)) \det D\psi(x)$。然后假设 @eq:cvar-cov 对 $n = 1$ 成立，并利用托内利定理，对只改变一个坐标的微分同胚 $\varphi(x) = (x_1, \dots, x_{n-1}, h(x))$ 证明这一性质。
:::

::: exercise exr:cvar-lax1999 {level=4 source=lax1999}
拉克斯证明了在有界集外等于恒等映射的映射的公式，其中用 $\det$ 代替 $|\det|$。设 $\varphi : \mathbb{R} \to \mathbb{R}$ 是满足当 $|x| \ge R$ 时 $\varphi(x) = x$ 的 $C^1$ 映射。证明：对每个在有界集外为 $0$ 的连续函数 $f$，都有 $\int f(\varphi(x)) \varphi'(x) \, dx = \int f(y) \, dy$。对于在 $[-1, 1]$ 上是 $\varphi(x) = x - 3x(1 - x^2)^2$、其他处是 $\varphi(x) = x$ 的映射，找出满足 $\varphi(x) = 0$ 的点，以及这些点处 $\varphi'$ 的符号。
:::
