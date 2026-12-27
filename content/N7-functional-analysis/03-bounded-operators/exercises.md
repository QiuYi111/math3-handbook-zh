---
title: 练习
---

::: exercise exr:bop-mult-square {level=1}
设$g(x) = x^2$。求$\lVert M_g \rVert$在$L^2[0, 1]$上的值，并证明不存在$f \ne 0$能达到它。求$f = 1$和$f = \sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$的$\lVert M_g f \rVert / \lVert f \rVert$。
:::

::: exercise exr:bop-volterra-small {level=1}
计算 $V^2 1$、$V^3 1$ 和 $V^2 x$。在 $L^2[0, 1]$ 中求出 $\lVert V^3 1 \rVert$，并将其与 @prop:bop-volterra-powers 的界 $\lVert V^3 \rVert \le 1/3!$ 比较。
:::

::: exercise exr:bop-functional-norm {level=1}
求泛函$u \mapsto u(0) + u(1) - 2 \int_0^1 u(x) \, dx$在$C[0, 1]$上的测度和范数。范数是否达到？找出一个满足$\lVert u \rVert_\infty = 1$的$u$，使其取值大于$3.9$。
:::

::: exercise exr:bop-matrix-norm {level=1}
设矩阵$A$的行向量为$(1, 2)$和$(0, 1)$。在$\mathbb{R}^2$上求$\lVert A \rVert$并采用欧氏范数。然后求$A$在最大范数下的范数，以及在$\mathbb{R}^2$上取范数$\lVert \cdot \rVert_1$时的范数；可分别利用行和与列和计算。
:::

::: exercise exr:bop-dual-c {level=2}
设$c$为收敛序列空间，配备上确界范数，设$\lim x$为$x \in c$的极限。

1. 对于$a = (a_0, a_1, a_2, \ldots) \in \ell^1$设$f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$。证明$\lVert f_a \rVert = \sum_{k \ge 0} |a_k|$。
2. 证明每个$f \in c^*$恰好等于一个$f_a$，其中的$a$唯一。将$x = (\lim x) \mathbf{1} + y$写成$y \in c_0$，其中$\mathbf{1} = (1, 1, \ldots)$。
3. 所以$c^* \cong \ell^1 \cong c_0^*$，而$c$和$c_0$不是等距同构的（@prop:bsp-c-c0）。这说明从对偶空间恢复原空间时有什么问题？
:::

::: exercise exr:bop-resolvent-lambda {level=2}
由数学归纳法证明$\sum_{n = 1}^N \lambda^n V^n$在$y < x$上的核为$\sum_{n = 1}^N \lambda^n (x - y)^{n-1}/(n - 1)!$。然后用@thm:bop-volterra-inverse求解$f - 2 V f = x$，并用$F = V f$的微分方程验证答案。
:::

::: exercise exr:bop-schur-hilbert-kernel {level=2}
在$L^2(0, \infty)$上定义$(T f)(x) = \int_0^\infty f(y)/(x + y) \, dy$。使用Schur判别法，结合$p(x) = q(x) = x^{-1/2}$，证明$\lVert T \rVert \le \pi$。使用证明@thm:bop-hilbert-inequality中的积分$\int_0^\infty y^{-1/2}/(y + c) \, dy = \pi/\sqrt{c}$。
:::

::: exercise exr:bop-mult-range {level=2}
设 $g \in L^\infty[0, 1]$。

1. 证明$M_g$可逆当且仅当存在$c > 0$，使$|g| \ge c$几乎处处成立，且此时$M_g^{-1} = M_{1/g}$。
2. 证明$M_g$是单射当且仅当$g \ne 0$几乎处处成立，且此时它的值域是稠密的。
3. 对于$g(x) = x - \frac12$，描述$M_g$的值域，并证明它不是闭集。
:::

::: exercise exr:bop-weighted-shift {level=2}
设$w = (w_1, w_2, \ldots)$为有界序列，在$\ell^2$上定义$T x = (0, w_1 x_1, w_2 x_2, \ldots)$。

1. 证明 $\lVert T \rVert = \sup_k |w_k|$，并证明 $\lVert T^n \rVert = \sup_k |w_k w_{k+1} \cdots w_{k+n-1}|$。
2. 对于$w_k = 1/k$，证明$\lVert T^n \rVert = 1/n!$，并证明$I - \lambda T$对每一个实数$\lambda$都是可逆的。
3. 当$w_k = 1/k$时，求$(I - \lambda T)^{-1} e_1$。
:::

::: exercise exr:bop-unbounded-functional {level=2}
设$X$为无限维的赋范空间。

1. 选取线性无关的向量$x_1, x_2, \ldots$，使$\lVert x_n \rVert = 1$。把它们扩充为$X$的哈梅尔基（@thm:fld-basis-exists）。定义线性泛函$f$，使$f(x_n) = n$，而在基的其余向量上$f = 0$。证明$f$无界。
2. 证明$f$的核不是闭集。证明它在$X$中是稠密的。
:::

::: exercise exr:bop-k-norm {level=2}
证明$K \sin(\pi x) = \sin(\pi x)/\pi^2$。取$p = q = \sin(\pi x)$，用 Schur 检验证明$\lVert K \rVert = 1/\pi^2$。与@prop:bop-kernel-bound的界$1/\sqrt{90}$比较。
:::

::: exercise exr:bop-hardy {level=3}
在$L^2(0, \infty)$上定义$(P f)(x) = \frac1x \int_0^x f(y) \, dy$，为$f$在$[0, x]$上的平均值。

1. 使用Schur判据结合$p(x) = q(x) = x^{-1/2}$证明$\lVert P \rVert \le 2$。
2. 对于$0 < \varepsilon < \frac12$，令$f_\varepsilon(x) = x^{-1/2 - \varepsilon}$，对于$x \ge 1$，且$f_\varepsilon(x) = 0$对于$x < 1$。求$\lVert f_\varepsilon \rVert$以及$\lVert P f_\varepsilon \rVert$的一个下界，并证明$\lVert P \rVert = 2$。
:::

::: exercise exr:bop-bounded-below-open {level=3}
设$X$和$Y$为巴拿赫空间。

1. 设$T \in B(X, Y)$满足$\lVert T x \rVert \ge c \lVert x \rVert$，且设$\lVert A - T \rVert < c$。证明$A$有下界。因此，在$B(X, Y)$中，有下界的算子构成一个开集。
2. 在$\ell^2$上，令$|\lambda| < 1$。证明$S - \lambda I$有下界，且其值域与$v = (1, \overline{\lambda}, \overline{\lambda}^2, \ldots)$正交。因此$S - \lambda I$的值域是闭的，且不是满射的。
3. 证明$S - \lambda I$当$|\lambda| > 1$时可逆。
:::

::: exercise exr:bop-dual-c0-attain {level=3}
1. 对于$a \in \ell^1$，证明$\varphi_a$在$c_0$的单位球上达到其范数，当且仅当仅有有限个$a_k$不满足$0$。
2. 对于$b \in \ell^\infty$，证明$\varphi_b$在$\ell^1$的单位球上达到它的范数当且仅当对某个$k$有$|b_k| = \lVert b \rVert_\infty$。
3. 证明每一个$\varphi_b$当$b \in \ell^q$时在$\ell^p$的单位球上都达到其范数，其中$1 < p < \infty$。
:::

::: exercise exr:bop-riesz-1909 {level=4 source=riesz1909}
赖斯（Riesz）1909年的笔记@riesz1909把$C[a, b]$上的每个有界线性泛函写成带$\alpha$的斯蒂尔杰斯积分$\int_a^b u \, d\alpha$。本题研究$\alpha$在多大程度上被确定。

1. 设$\alpha(\frac12) = 1$，且对$[0, 1]$上每个$x \ne \frac12$有$\alpha(x) = 0$。证明：对每个$u \in C[0, 1]$，$\int_0^1 u \, d\alpha = 0$，但$V_0^1(\alpha) = 2$。
2. 设$w$在$[0, 1]$上连续，且$\alpha(x) = \int_0^x w$。证明$\int_0^1 u \, d\alpha = \int_0^1 u w$，并证明这个泛函的范数为$V_0^1(\alpha) = \int_0^1 |w|$。
3. 证明在$C[0, 1]$上的有界泛函$\Lambda$由其在$k \ge 0$时的矩$\Lambda(x^k)$唯一确定。求@ex:bop-variation的泛函的矩。
:::

::: exercise exr:bop-schur-1911 {level=4 source=schur1911}
舒尔（Schur）于1911年证明了希尔伯特不等式中的常数$\pi$是最佳的[@schur1911]。设$\frac12 < s < 1$，设$\varepsilon = 2s - 1$，并设$a_k = k^{-s}$。

1. 证明 $\lVert a \rVert_2^2 \le 1 + 1/\varepsilon$。
2. 证明 $\langle H a, a \rangle \ge \int_1^\infty \! \int_1^\infty x^{-s} y^{-s} (x + y)^{-1} \, dy \, dx$。将每一项与单位正方形上的积分进行比较。
3. 令$y = x t$，并证明二重积分至少为$I(s)/\varepsilon - 1/(s (1 - s))$，其中$I(s) = \int_0^\infty t^{-s}/(1 + t) \, dt$。
4. 使用$I(\frac12) = \pi$和$I$的连续性来证明$\lVert H \rVert = \pi$。
:::

::: exercise exr:bop-compute {level=2 compute=true}
用@alg:bop-power包，借助$n$节$H_n$中$n$的希尔伯特矩阵截面，对$n = 10, 100, 1000$和$2000$计算其范数。与$\pi$比较，并估计误差$\pi - \lVert H_n \rVert$下降的快慢。再由@alg:bop-discretize计算$V$和$K$的矩阵在$n = 10, 100, 1000$时的范数，并与$2/\pi$和$1/\pi^2$比较。
:::

::: exercise exr:bop-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，设`E`和`F`为实赋范空间，`T : E →L[ℝ] F`。证明`‖T x‖ ≤ ‖T‖ * ‖x‖`，即算子范数的定义界。再对@def:bop-dual的对偶中的泛函`f : StrongDual ℝ E`证明同样的界`‖f x‖ ≤ ‖f‖ * ‖x‖`。
:::
