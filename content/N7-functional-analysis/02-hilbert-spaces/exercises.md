---
title: 练习
---

::: exercise exr:hilb-dist-x2 {level=1}
在$L^2[0, 1]$中：

1. 求$x^2$在常数上的投影，以及$x^2$到常数的距离。
2. 求$x^2$在直线$a + b x$上的投影，利用@sec:hilb-projection的法线方程，以及$x^2$到直线的距离。
:::

::: exercise exr:hilb-exp-line {level=1}
在$L^2[0, 1]$中，求$e^x$在直线$a + b x$和$\lVert e^x - p \rVert$上的投影$p$，并与在$0$处泰勒多项式的误差$\lVert e^x - (1 + x) \rVert$进行比较。
:::

::: exercise exr:hilb-riesz-x {level=1}
1. 在$L^2[0, 1]$上定义$\ell(f) = \int_0^1 f(x) \, x \, dx$。按@thm:hilb-riesz-frechet的意义，求$\ell$的向量$g$，并求$\lVert \ell \rVert$。
2. 在$H_0^1$上定义$\ell(v) = \int_0^1 x v(x) \, dx$。求向量$u$的$\ell$，并求$\lVert \ell \rVert$。验证$u = K f$对$f(t) = t$成立，其中核为@sec:hilb-riesz。
:::

::: exercise exr:hilb-legendre-p3 {level=1}
再进行一步@alg:hilb-gram-schmidt的运算，从$v_0 = 1$、$v_1 = x$和$v_2 = x^2 - \frac13$出发，求出$v_3$和$\lVert v_3 \rVert^2$。然后求出$P_3 = v_3 / v_3(1)$。
:::

::: exercise exr:hilb-dense-perp {level=2}
1. 证明多项式 $p$ 与 $p(0) = 0$ 在 $L^2[0, 1]$ 中是稠密的。使用 @prop:hilb-perp-perp 和 @prop:hilb-legendre，移至 $[0, 1]$。
2. 证明它们在$C[0, 1]$中按上确界范数不稠密。
:::

::: exercise exr:hilb-basel-four {level=2}
求$x^2$在$[-\pi, \pi]$上的傅里叶系数，内积为@thm:hilb-trig-complete。利用帕塞瓦尔恒等式证明$\sum_{n \ge 1} 1/n^4 = \pi^4/90$。
:::

::: exercise exr:hilb-even-odd {level=2}
在$L^2[-1, 1]$中，令$E$为偶函数，$O$为奇函数。

1. 证明$E$是闭集且$E^\perp = O$。
2. 证明 $P_E f(x) = \frac12 \big( f(x) + f(-x) \big)$。
3. 求$e^x$到$E$的距离。
:::

::: exercise exr:hilb-weak-minus {level=2}
弱解$u \in H_0^1$ of $-u'' = f$、$u(0) = u(1) = 0$，是具有$u$且对所有$v \in H_0^1$成立的$\langle u, v \rangle = \int_0^1 f v$。

1. 设 $f = 1$。求弱解 $u$ 和 $u(\frac12)$。
2. 设 $f = \mathbf{1}_{[0, 1/2]}$。求弱解 $u$ 和 $u(\frac12)$。$u$ 在 $\frac12$ 处是否有二阶导数？
:::

::: exercise exr:hilb-projection-char {level=2}
1. 设$Q$是希尔伯特空间$H$上的有界线性算子，对所有$x, y$有$Q^2 = Q$和$\langle Q x, y \rangle = \langle x, Q y \rangle$。证明$Q$的像空间$M$是闭的且满足$Q = P_M$。
2. 在$\mathbb{R}^2$上定义$Q(a, b) = (a + b, 0)$。证明$Q^2 = Q$，求$Q$的范数，并证明$Q$不是正交投影。
:::

::: exercise exr:hilb-perp-perp {level=2}
证明 @prop:hilb-perp-perp。将 @thm:hilb-decomposition 应用于 $M$ 的闭包 $N$，首先证明 $N^\perp = M^\perp$。
:::

::: exercise exr:hilb-galerkin-two {level=2}
用手解$-u'' + u = 1$、$u(0) = u(1) = 0$，用@alg:hilb-galerkin结合$n = 2$求解，再与$u(\frac13) \approx 0.100836$比较节点值。
:::

::: exercise exr:hilb-cosine {level=3}
1. 证明$1$以及函数$\sqrt2 \cos n \pi x$、$n \ge 1$构成$L^2[0, 1]$的一个完备正交系。将$f$延拓为在$[-1, 1]$上的偶函数，并使用@thm:hilb-trig-complete。
2. 同样地，可证明函数 $\sqrt2 \sin n \pi x$、$n \ge 1$构成 $L^2[0, 1]$ 的完备正交系。
:::

::: exercise exr:hilb-separable-converse {level=3}
1. 证明：在可分希尔伯特空间中，每个正交归一族都是可数的。
2. 证明函数 $s_n(x) = \sqrt2 \sin(n \pi x) / (n \pi)$、$n \ge 1$构成 $H_0^1$ 的完备正交系。使用 @exr:hilb-cosine。
:::

::: exercise exr:hilb-lax-milgram-second {level=3}
1. 使用@exr:hilb-separable-converse证明$\int_0^1 u^2 \le \pi^{-2} \lVert u \rVert^2$对$u \in H_0^1$成立，当且仅当$u = \sin \pi x$时取等。
2. 设 $c < \pi^2$。证明 $a_c(u, v) = \int_0^1 (u' v' - c u v)$是定义在 $H_0^1$ 上的强双线性型，并且对每个 $f \in L^2[0, 1]$，方程组 $-u'' - c u = f$、$u(0) = u(1) = 0$ 恰好有一个弱解。
:::

::: exercise exr:hilb-lax-milgram-proof {level=3}
证明 @thm:hilb-lax-milgram。证明 $A$ 与 $\lVert A u \rVert \le C \lVert u \rVert$ 线性相关，并展开 $\lVert z - \rho A z \rVert^2$。
:::

::: exercise exr:hilb-separable {level=3}
证明 @thm:hilb-separable。
:::

::: exercise exr:hilb-trig-complete {level=3}
证明@thm:hilb-trig-complete，按照文中所述思路进行。
:::

::: exercise exr:hilb-haar-complete {level=3}
证明@prop:hilb-haar-complete。首先证明$P_{V_n} f$取$f$的平均值，然后证明$V_n$的并集是稠密的。
:::

::: exercise exr:hilb-haar-step {level=3}
令$0 < a < 1$和$f = \mathbf{1}_{[0, a)}$在$L^2[0, 1]$中。

1. 证明 $\lVert f - P_{V_n} f \rVert^2 \le 2^{-n}/4$，其中 $P_{V_n}$ 如 @prop:hilb-haar-complete 所示。
2. 证明：$f$ 的哈达玛系数仅有有限个非零当且仅当 $a$ 是二进制数 $m/2^n$。求 $a = \frac13$ 在水平 $j$ 上的系数。
:::

::: exercise exr:hilb-hilbert-forms {level=4 source=hilbert1906}
希尔伯特[@hilbert1906]研究了无限多个变量的双线性型。设$(b_{jk})_{j, k \ge 1}$为实数，$M \ge 0$满足
$$ \Big| \sum_{j, k \le n} b_{jk} x_j y_k \Big| \le M \lVert x \rVert \lVert y \rVert \qquad \text{for all } n \text{ and all } x, y \in \ell^2 . $$

1. 证明每一行 $(b_{jk})_{k \ge 1}$ 属于 $\ell^2$，其范数至多为 $M$。
2. 证明对所有$x, y \in \ell^2$，$B(x, y) = \lim_n \sum_{j, k \le n} b_{jk} x_j y_k$存在，且$|B(x, y)| \le M \lVert x \rVert \lVert y \rVert$。
3. 证明在$\ell^2$上存在且仅存在一个有界线性映射$A$，满足$B(x, y) = \langle A x, y \rangle$，且$(A x)_k = \sum_j b_{jk} x_j$。
:::

::: exercise exr:hilb-gram-determinants {level=4 source=schmidt1908}
Gram [@gram1883] 提出了用行列式表示函数的最小二乘法。Schmidt [@schmidt1908] 将相同的距离概念应用于 $\ell^2$ 的几何中，其中无穷多个向量的张成空间不必闭合。设 $\Gamma(u_1, \dots, u_n)$ 为 $u_1, \dots, u_n$ 在内积空间中 Gram 矩阵的行列式。

1. 证明 $\operatorname{dist}(x, \operatorname{span}\{u_1, \dots, u_n\})^2 = \Gamma(u_1, \dots, u_n, x) / \Gamma(u_1, \dots, u_n)$ 对线性无关的 $u_1, \dots, u_n$ 成立。
2. 推导出格拉姆-施密特过程不进行除法时的向量$v_n$具有$\lVert v_n \rVert^2 = \Gamma(u_1, \dots, u_n) / \Gamma(u_1, \dots, u_{n-1})$。
3. 检查第2部分中$L^2[-1, 1]$里的$1, x, x^2$。
4. 设$u_1, u_2, \dots$在希尔伯特空间$H$中线性无关，令$M$为其张成空间的闭包。对$x \in H$，令$p_n$为$x$在$\operatorname{span}\{u_1, \dots, u_n\}$上的投影，且$d_n = \lVert x - p_n \rVert$。证明$\lVert p_m - p_n \rVert^2 = d_n^2 - d_m^2$对所有$m > n$成立。推得$p_n \to P_M x$，且$d_n^2 = \Gamma(u_1, \dots, u_n, x) / \Gamma(u_1, \dots, u_n)$单调递减至$\operatorname{dist}(x, M)^2$。
:::

::: exercise exr:hilb-legendre-errors {level=2 compute=true}
使用@alg:hilb-best和@alg:hilb-gram-schmidt包，或自行编写精确代码。

1. 对$1, x, \dots, x^{10}$在$L^2[-1, 1]$中应用格拉姆-施密特过程，使用精确分数，求出$n \le 10$的勒让德多项式$P_n = v_n / v_n(1)$。验证$256 P_{10}$具有整数系数，且$P_{10}$与$x^8$正交。
2. 求$a_n$在$|x|$上的$P_n$的系数及$n = 0, 2, \dots, 20$的误差$\lVert |x| - p_n \rVert^2$，以精确分数表示。检验$n = 10$的误差是否符合@alg:hilb-best的检验标准。误差如何快速衰减？
:::

::: exercise exr:hilb-lean {level=1 lean=true}
在 Lean 中使用 Mathlib，设 `E`为一个实内积空间。证明 `x y : E`的平行四边形法则 `‖x + y‖ ^ 2 + ‖x - y‖ ^ 2 = 2 * (‖x‖ ^ 2 + ‖y‖ ^ 2)`。
:::
