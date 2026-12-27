---
title: 哈密顿-雅可比方程
---

我们想要一个函数$S(q, P)$，它将$H$转化为一个函数$K(P)$。由于$p = \partial S/\partial q$，这关于$S$是一个偏微分方程[@arnold1989, 第47节]，[@landau1976, 第七章]。

## 这个方程

::: definition def:hjac-equation (哈密顿-雅可比方程)
设$H(q, p, t)$为哈密顿函数。函数$S(q, t)$的**哈密顿-雅可比方程**是
$$ \frac{\partial S}{\partial t} + H\Bigl( q, \frac{\partial S}{\partial q}, t \Bigr) = 0 . $$ {#eq:hjac-time}
如果$H$与$t$无关，则函数$S(q)$和数$E$的静止方程是
$$ H\Bigl( q, \frac{\partial S}{\partial q} \Bigr) = E . $$ {#eq:hjac-stationary}
:::

::: lean def:hjac-equation
:::

若$S(q)$是@eq:hjac-stationary的解，则$S(q) - Et$是@eq:hjac-time的解。在力学中，动量通常以平方的形式出现在$H$中，因此方程不是线性的。方程中只出现$S$的导数。所以，对每个常数$c$，$S$也是$S + c$的一个解。

对于$\mathbb{R}^3$中的$H = \frac1{2m}\lvert p \rvert^2 + U(q)$，驻定方程给出$\lvert \nabla S \rvert^2 = 2m(E - U)$。

## 完全积分

::: definition def:hjac-complete-integral (完全积分)
@eq:hjac-time的一个**完全积分**，是定义在$\mathbb{R}^n \times \mathbb{R}^n \times \mathbb{R}$的某个开集上的光滑函数$S(q, P, t)$，它对每个固定的$P$都满足@eq:hjac-time，并且还满足
$$ \det\Bigl( \frac{\partial^2S}{\partial q^i\,\partial P_j} \Bigr) \ne 0 . $$ {#eq:hjac-complete}
驻定方程的完全积分是一个光滑函数$S(q, P)$，它满足@eq:hjac-complete，且存在函数$K$，使得
$$ H\Bigl( q, \frac{\partial S}{\partial q}(q, P) \Bigr) = K(P) . $$ {#eq:hjac-kp}
:::

::: lean def:hjac-complete-integral
:::

- 这个常数不在$n$个参数之中。如果$S = S_0 + P_n$，其中$S_0$与$P_n$无关，那么矩阵中有一列是$0$。
- 在@eq:hjac-kp中，能量$E = K(P)$是参数的函数。通常$E$本身就是一个参数，比如说$P_1 = E$。那么$K(P) = P_1$。
- 如果$S(q, P)$是驻定方程的完全积分，那么$S(q, P) - K(P)t$是@eq:hjac-time的一个解。两者有相同的矩阵@eq:hjac-complete。

完全积分不是通解。通解依赖于一个函数，而不只依赖于$n$个数。但对力学而言，$n$个数就够了。

## 雅可比定理

::: theorem thm:hjac-jacobi (雅可比定理)
1. 设$S(q, P, t)$为@eq:hjac-time的完全积分。设$P$和$Q$为常数，设$q(t)$为一条$C^1$曲线，且
$$ \frac{\partial S}{\partial P_i}(q(t), P, t) = Q^i , \qquad i = 1, \dots, n . $$ {#eq:hjac-jacobi}
那么$q(t)$和$p(t) = \frac{\partial S}{\partial q}(q(t), P, t)$是哈密顿方程的解。
2. 设$(q_0, P, t_0)$是使$S$有定义的点，并设$p_0 = \frac{\partial S}{\partial q}(q_0, P, t_0)$。那么满足$q(t_0) = q_0$和$p(t_0) = p_0$的运动，对$t_0$附近的$t$满足@eq:hjac-jacobi，其中$Q^i$为常数。
3. 设$S(q, P)$是驻定方程的完全积分，其中$K(P)$。那么由$S$生成的典范映射把$H$映到$K(P)$。沿每条运动，$P$保持不变，并且
$$ \frac{\partial S}{\partial P_i}(q(t), P) = Q^i(0) + \frac{\partial K}{\partial P_i}(P)\,t . $$ {#eq:hjac-jacobi-stationary}
:::

::: lean thm:hjac-jacobi
:::

你将在@exr:hjac-jacobi中证明这一点。思路是：@prop:hjac-time表明新的哈密顿函数是$H + \partial S/\partial t = 0$，所以所有新坐标都是常数。在第 3 部分中，这个函数是$K(P)$。于是新的方程为$P' = 0$和$Q' = \partial K/\partial P$。

所以，一个完全积分包含了所有初始动量为$\partial S/\partial q$这种形式的运动。$n$个方程@eq:hjac-jacobi根据@eq:hjac-complete，在完全积分的每个点附近确定$q(t)$。

::: example ex:hjac-free (自由粒子)
对于$\mathbb{R}^n$上的$H = \frac1{2m}\lvert p \rvert^2$，函数$S = q \cdot P - \frac1{2m}\lvert P \rvert^2t$是一个完全积分，其矩阵为$I$。方程@eq:hjac-jacobi为$q - \frac1mPt = Q$。因此$q(t) = Q + \frac1mPt$：参数$P$是动量，$Q$是$t = 0$时的位置。
:::

## 一个自由度

对于$n = 1$和$H = \frac12p^2 + U(q)$，驻定方程是$\frac12S'(q)^2 + U(q) = E$。它的解是一个积分：
$$ S(q, E) = \int_{q_0}^q\sqrt{2(E - U(s))}\,ds , \qquad \frac{\partial S}{\partial E} = \int_{q_0}^q\frac{ds}{\sqrt{2(E - U(s))}} . $$ {#eq:hjac-one-degree}
在整个积分区间上，$U < E$成立，并且$q_0$与$E$无关。$S$在$q$处的导数是微积分基本定理（@exr:hjac-lean）。混合导数是$1/\sqrt{2(E - U)} \ne 0$。取$P = E$和$K(E) = E$，@eq:hjac-jacobi-stationary就变成$\partial S/\partial E = t + \text{const}$，这就是导出@prop:nwtn-period的时间公式。

::: example ex:hjac-oscillator (谐振子)
设 $H = \frac12(p^2 + \nu^2q^2)$ 与 $\nu > 0$。对于 $p > 0$ 和 $\nu\lvert q \rvert < \sqrt{2E}$，
$$ S(q, E) = \int_0^q\sqrt{2E - \nu^2s^2}\,ds , \qquad \frac{\partial S}{\partial E} = \int_0^q\frac{ds}{\sqrt{2E - \nu^2s^2}} = \frac1\nu\arcsin\frac{\nu q}{\sqrt{2E}} . $$
由@eq:hjac-jacobi-stationary，最后一个值是$t - t_0$，其中$t_0$是常数。所以
$$ q(t) = \frac{\sqrt{2E}}{\nu}\sin\nu(t - t_0) , \qquad p(t) = \sqrt{2E}\cos\nu(t - t_0) . $$
这个推导涵盖了$p > 0$的那一半运动。另一半用$-S$。在@exr:hjac-oscillator中，用另一个参数代替$E$，得到$(\varphi, I)$这个对，它来自@ex:cano-polar。
:::

::: example ex:hjac-falling (自由下落的物体)
单位质量物体位于高度$q$时，有$U = bq$，其中$b > 0$是常数。在它上升期间，$S(q, E) = -(2(E - bq))^{3/2}/(3b)$，并且当$t < t_0$时，$\partial S/\partial E = -\sqrt{2(E - bq)}/b = t - t_0$。我们解出$q$，得到$q(t) = \frac Eb - \frac b2(t - t_0)^2$。物体在时刻$t_0$到达最高点$E/b$。当$t > t_0$时，函数$-S$给出同样的公式。
:::

::: pitfall pit:hjac-branch (平方根的符号)
这个方程确定的是$p^2$，而不是$p$。每种符号选择都给出一个各自的解$S$，定义在区域$U < E$上。在转折点$U = E$处，两个解相接，且作为$q$的函数，两者在那里都不光滑。
:::

通常，解哈密顿方程比解偏微分方程更容易。当能手算出完全积分时，哈密顿-雅可比方程就有用，例如在@sec:hjac-separation中。

::: check chk:hjac-equation
1. 写出平面内单位质量物体在坐标$x$、$y$下的驻定哈密顿-雅可比方程，其中$U = -1/r$。
2. $S(q, P) = P_1q^1 + P_1q^2$带参数$P_1$和$P_2$，它是平面内自由粒子的完全积分吗？
3. 设$H = \frac12p^2$，$n = 1$。分别求$K(P) = P$和$K(P) = \frac12P^2$时的完全积分。每种情况下，$Q$表示什么？
:::
