---
title: 练习
---

::: exercise exr:bder-linear-bilinear-maps {level=1}
求每个映射在$C[0, 1]$处以最大范数的导数，并给出余项的上界。

1. $L(f) = \int_0^1 x f(x) \, dx$.
2. $Q(f) = f(0) f(1)$.
3. $P(f, g) = \int_0^1 f g \, dx$，定义在$C[0, 1] \times C[0, 1]$上。
:::

::: exercise exr:bder-cube-integral {level=1}
设$F(f) = \int_0^1 f(x)^3 \, dx$定义在$C[0, 1]$上。

1. 证明$DF(f) h = 3 \int_0^1 f^2 h \, dx$，且余项的范数至多为$(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$。
2. 证明 $\lVert DF(f) - DF(g) \rVert \le 3 (\lVert f \rVert_\infty + \lVert g \rVert_\infty) \lVert f - g \rVert_\infty$，因此 $F$ 是 $C^1$。
3. 求满足$DF(f) = 0$的函数$f$。
:::

::: exercise exr:bder-gateaux-examples {level=1}
1. 设当$(x, y) \ne 0$时$f(x, y) = x^2 y / (x^4 + y^2)$，且$f(0) = 0$。证明：当$v = (u, w)$满足$w \ne 0$时$\partial_v f(0) = u^2 / w$，当$w = 0$时$\partial_v f(0) = 0$。$v \mapsto \partial_v f(0)$是线性的吗？$f$在$0$处连续吗？
2. 设$f(x) = \lVert x \rVert_\infty = \max(|x_1|, |x_2|)$定义在$\mathbb{R}^2$上。证明$f$在$(1, 0)$处有 Gâteaux 导数$h \mapsto h_1$。在$(1, 1)$处，证明当$t \to 0^+$时商式$(f(a + t v) - f(a))/t$趋于$\max(v_1, v_2)$，当$t \to 0^-$时趋于$\min(v_1, v_2)$。在哪些方向上$\partial_v f(1, 1)$存在？
:::

::: exercise exr:bder-chain-examples {level=1}
使用链式法则和@ex:bder-square-integral对$C[0, 1]$上的这些映射求导。

1. $f \mapsto \sin \big( \int_0^1 f^2 \big)$.
2. $f \mapsto \big( \int_0^1 f \big)^2$.
3. $f \mapsto \int_0^1 e^{f(x)} \, dx$. 使用 @prop:bder-superposition.
:::

::: exercise exr:bder-square-inverse {level=2}
设$X$为巴拿赫空间，记$L(X)$为$L(X, X)$。

1. 证明$f(A) = A^2$在$L(X)$上具有$Df(A) H = AH + HA$。何时成立此$2AH$？
2. 证明$A \mapsto A^n$的导数为$H \mapsto \sum_{k = 0}^{n - 1} A^k H A^{n - 1 - k}$。
3. 对恒等式$A \, A^{-1} = I$使用乘积法则求导，并重新得到@eq:bder-inverse-derivative。为什么这不能证明$A \mapsto A^{-1}$是可导的？
:::

::: exercise exr:bder-gateaux-discontinuous {level=2}
当$y = x^2$且$x \ne 0$时，设$f(x, y) = 1$；否则设$f(x, y) = 0$。

1. 证明每条过原点的直线与抛物线$y = x^2$在原点以外至多有一个交点。
2. 推导出对每个$v$，有$\partial_v f(0) = 0$，因此$f$在原点处具有Gâteaux导数$0$。
3. 证明$f$在原点处不连续。
:::

::: exercise exr:bder-mean-value-bound {level=2}
1. 设$f(x, y) = \big( \tfrac12 \sin(x + y), \tfrac12 \cos(x - y) \big)$定义在带有欧几里得范数的$\mathbb{R}^2$上。证明$\lVert Df(x, y) \rVert \le 1/\sqrt2$，并推出$f$是$\mathbb{R}^2$上的压缩映射。
2. 设 $f(t) = (t^2, t^3)$。证明不存在 $\xi \in (0, 1)$ 满足 $f(1) - f(0) = f'(\xi)$，并验证 @thm:bder-mean-value 在 $[0, 1]$ 上成立。
3. 设$f \colon U \to Y$在开凸集$U$上可微，且$\lVert Df(x) - I \rVert \le \frac12$，其中$Y = X$。证明$\frac12 \lVert x - x' \rVert \le \lVert f(x) - f(x') \rVert \le \frac32 \lVert x - x' \rVert$。
:::

::: exercise exr:bder-superposition-l1 {level=2}
在$C[0, 1]$上取范数$\lVert h \rVert_1 = \int_0^1 |h|$，并设$N(f) = \sin \circ f$。

1. 证明：若$N$在$0$处可微，则$DN(0) h = h$。利用方向导数来证明。
2. 设$h_n$为以$h_n(\tfrac12) = \pi$为顶点的帐篷函数，它在$[\tfrac12 - \tfrac1n, \tfrac12]$和$[\tfrac12, \tfrac12 + \tfrac1n]$上是线性的，在其余地方为零。证明$\lVert h_n \rVert_1 = \pi/n$和$\lVert \sin \circ h_n - h_n \rVert_1 = (\pi^2 - 4)/(n \pi)$。
3. 推得在该范数下，$N$于$0$处不可导。
:::

::: exercise exr:bder-strict-needed {level=2}
设 $f(x) = x + 2 x^2 \sin(1/x)$ 对于 $x \ne 0$，且 $f(0) = 0$。

1. 证明 $f'(0) = 1$。
2. 证明当$n$较大时，$f'(x) < 0$等于$x = 1/(2\pi n)$，并推得$f$在包含$0$的任意区间上不是单射的。
3. 证明$f$在$0$处不是严格可微的。@thm:bder-inverse-function的哪一条假设不成立？
:::

::: exercise exr:bder-newton-compute {level=2 compute=true}
使用@sec:bder-newton中的程序`newtonbvp`，或自己编写程序。

1. 对于$\lambda = 1$和$n = 99$，从$u = 0$开始运行牛顿法。打印每步的最大范数以及比值$\lVert s_{k+1} \rVert / \lVert s_k \rVert^2$。
2. 对$n = 49$和$n = 199$重复计算，并将$u(\tfrac12)$与精确值$0.140539$进行比较。误差如何随$h$变化？
3. 从初始点$c x(1 - x)$出发，求出$\lambda = 1, 2, 3$的上解，并记录$u(\tfrac12)$。哪些$c$值会得到它？
4. 证明该方法在$\lambda = 4$处不收敛，并找出位于$3.51$附近的$\lambda$值，使得两个解相交。
:::

::: exercise exr:bder-lean {level=2 lean=true}
在 Mathlib 中，有界双线性映射`b : E × F → G`满足`IsBoundedBilinearMap 𝕜 b`，它在`p`处的导数为`h.deriv p`。在 Lean 中陈述并证明：有界双线性映射在每一点处的导数为@eq:bder-bilinear，再把它应用于实数的乘积。使用`IsBoundedBilinearMap.hasFDerivAt`和`isBoundedBilinearMap_mul`。
:::

::: lean exr:bder-lean
:::

::: exercise exr:bder-global-inverse {level=3}
设$X$和$Y$为巴拿赫空间，设$A \in L(X, Y)$可逆且满足$\beta = \lVert A^{-1} \rVert$，并设$f \colon X \to Y$为$C^1$，对所有$x \in X$有$\lVert Df(x) - A \rVert \le 1/(2\beta)$。

1. 证明：对每个$y \in Y$，$\varphi_y(x) = x + A^{-1}(y - f(x))$是$X$上的压缩映射。
2. 推导出$f$是$X$到$Y$的双射，且其逆映射$g$是利普希茨连续的，利普希茨常数为$2\beta$。
3. 证明$g$是$C^1$。
4. 将结果用于$\mathbb{R}$上的$f(x) = 2x + \sin x$，以及从$\{ u \in C^1[0, 1] : u(0) = 0 \}$到$C[0, 1]$的$u \mapsto u' + \frac14 \sin u$。
:::

::: exercise exr:bder-inverse-from-implicit {level=3}
由@thm:bder-implicit-function推导出@thm:bder-inverse-function的第一部分。在$(f(a), a)$附近对$F(y, x) = f(x) - y$应用隐函数定理，证明由此得到的映射$g$是$f$的一个局部反函数。然后从@eq:bder-implicit-derivative求出$Dg$。
:::

::: exercise exr:bder-newton-schulz {level=3}
设$X$为巴拿赫空间，且$A \in L(X)$可逆。

1. 证明牛顿法对可逆算子的$f(B) = B^{-1} - A$具有步长$N(B) = 2B - BAB$。
2. 设 $B_{k+1} = 2B_k - B_k A B_k$。证明 $I - A B_{k+1} = (I - A B_k)^2$。
3. 推导出当$\lVert I - A B_0 \rVert < 1$时，有$B_k \to A^{-1}$，并估计$\lVert I - A B_k \rVert$。为何此方法无需逆运算？
:::

::: exercise exr:bder-bratu-contraction {level=3}
设$K$为@ex:bder-integral-equation中的算子，且$\lVert K \rVert = 1/8$，并设$T(u) = K(e^u)$定义在$C[0, 1]$上。

1. 证明：满足$u = T(u)$的函数$u$属于$C^2$，并满足$-u'' = e^u$以及$u(0) = u(1) = 0$。
2. 设$E = \{ u : \lVert u \rVert_\infty \le 0.15 \}$。证明$T$把$E$映入$E$，并且是$E$上的压缩映射，压缩常数为$e^{0.15}/8 < 0.15$。
3. 推出该问题在$E$中有唯一解，并与@sec:bder-newton的值$u(\tfrac12) = 0.1405$比较。
4. 证明：满足$u \ge 0$和$\lVert u \rVert_\infty \le 0.15$的解$u$也满足$u \ge x(1 - x)/2$。
:::

::: exercise exr:bder-operator-exp {level=3}
设$X$为巴拿赫空间，设$\exp(A) = \sum_{k \ge 0} A^k / k!$在$L(X)$上成立。设$P_k(A) H = \sum_{j = 0}^{k - 1} A^j H A^{k - 1 - j}$，它是$A \mapsto A^k$从@exr:bder-square-inverse导出的导数。

1. 证明该级数绝对收敛，且$\lVert \exp(A) \rVert \le e^{\lVert A \rVert}$。
2. 设 $a = \lVert A \rVert$ 和 $t = \lVert H \rVert$。展开 $(A + H)^k$，并证明 $\lVert (A + H)^k - A^k - P_k(A) H \rVert \le (a + t)^k - a^k - k a^{k - 1} t$。推得 $\exp$ 可微，其导数为 $D\exp(A) = \sum_{k \ge 1} P_k(A)/k!$，余项的范数至多为 $e^{a + t} - e^a - t e^a$。
3. 证明当$\lVert A \rVert, \lVert B \rVert \le R$时$\lVert P_k(A) - P_k(B) \rVert \le k (k - 1) R^{k - 2} \lVert A - B \rVert$成立。推得$\exp$是$C^1$。
4. 推得存在开集$U_0 \ni 0$和$V_0 \ni I$，使得每个$B \in V_0$恰好等于一个$A \in U_0$所对应的$\exp(A)$。
5. 证明当$AH = HA$时$D\exp(A) H = \exp(A) H$。求具有$D\exp(A) H \ne \exp(A) H$的$2 \times 2$矩阵。
:::

::: exercise exr:bder-lyusternik-graves {level=4 source=graves1950}
设$X$和$Y$为 Banach 空间，$f \colon U \to Y$在$a$附近是$C^1$的，$Df(a)$有有界右逆$R \in L(Y, X)$，且$Df(a) R = I$。证明：以$a$为中心的每个球的像都包含以$f(a)$为中心的某个球。证明如下。

1. 选择满足$\lVert Df(x) - Df(a) \rVert \le 1/(2 \lVert R \rVert)$的$r$，其中$\bar B(a, r)$。对$f(a)$附近的$y$，令$x_0 = a$和$x_{k+1} = x_k + R(y - f(x_k))$。
2. 证明 $y - f(x_{k+1}) = -\big( f(x_{k+1}) - f(x_k) - Df(a)(x_{k+1} - x_k) \big)$，并推导出 $\lVert y - f(x_{k+1}) \rVert \le \frac12 \lVert y - f(x_k) \rVert$。
3. 证明：当$\lVert y - f(a) \rVert < r / (2 \lVert R \rVert)$时，$(x_k)$是$\bar B(a, r)$中的柯西序列，且其极限$x$满足$f(x) = y$。
4. 证明：$f(x) = x_1^2 + x_2^2 - x_3$在$\mathbb{R}^3$上取值的函数，把以$0$为中心的每个球映到一个集合，该集合包含以$0$为中心的区间，尽管$f$在$0$附近不是单射。
:::

::: exercise exr:bder-kantorovich {level=4 source=ortega2000}
证明@thm:bder-kantorovich。设$\gamma = \beta L$，$q(t) = \frac12 \gamma t^2 - t + \eta$和$t_0 = 0$，$t_{k+1} = t_k - q(t_k)/q'(t_k)$。

1. 证明 $t_k$ 趋近于 $q$ 的较小根 $t^*$。
2. 用归纳法证明$\lVert Df(x_k)^{-1} \rVert \le \beta / (1 - \gamma t_k) = -\beta / q'(t_k)$和$\lVert x_{k+1} - x_k \rVert \le t_{k+1} - t_k$。利用@prop:bder-inverse-operators和估计$\lVert f(x_{k+1}) \rVert \le \frac12 L \lVert x_{k+1} - x_k \rVert^2$。为得到这个估计，先对实$C^1$函数$\psi$，证明@lem:bder-mean-value-curve的一种形式：条件为$\lVert \varphi'(t) \rVert \le \psi'(t)$，结论为$\lVert \varphi(1) - \varphi(0) \rVert \le \psi(1) - \psi(0)$。
3. 推得$(x_k)$收敛于$\bar B(x_0, t^*)$内$f$的一个零点。
4. 对于$h = \frac12$，证明$t_k$的收敛性仅为线性收敛，收敛速率由$t^* - t_k = 2^{-k} t^*$决定。
:::
