---
title: 练习
---

::: exercise exr:omap-difference-norm {level=1}
设$T_k p = k \big( p(1/k) - p(0) \big)$如@prop:omap-polynomials。证明在$C[0, 1]$上$\lVert T_k \rVert = 2k$，其中$g$是分段线性函数，满足$g(0) = -1$，且在$[1/k, 1]$上$g = 1$。再证明对多项式也有$\lVert T_k \rVert = 2k$，依据@thm:sw-weierstrass。
:::

::: exercise exr:omap-projection-norms {level=1}
设$P$是$\mathbb{R}^2$沿直线$y = x$到第一个坐标轴上的投影。求$P(x, y)$的公式，并证明对欧几里得范数有$\lVert P \rVert = \sqrt2$。再求范数$\lVert \cdot \rVert_\infty$和$\lVert \cdot \rVert_1$下的$\lVert P \rVert$。与@exr:hahn-projection-norm比较，那里对每条直线都能找到范数为$1$的投影。
:::

::: exercise exr:omap-c1-norms {level=1}
在$C^1[0, 1]$上，定义$\lVert f \rVert_a = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$和$\lVert f \rVert_b = |f(0)| + \lVert f' \rVert_\infty$。证明$\lVert f \rVert_b \le \lVert f \rVert_a \le 2 \lVert f \rVert_b$。两个范数都是完备的。5.4 节的哪个结果只凭第一个不等式就能推出等价性？
:::

::: exercise exr:omap-trapezoid {level=2}
1. 具有$n$个区间的复合梯形法则有节点$j/n$和权重$\frac{1}{2n}, \frac{1}{n}, \dots, \frac{1}{n}, \frac{1}{2n}$。用@prop:omap-quadrature证明它对每个$f \in C[0, 1]$都收敛。
2. 把$[0, 1]$分成$n$个等长区间，在每个区间上用含$9$个节点的闭 Newton–Cotes 公式。证明这些复合公式对每个$f \in C[0, 1]$都收敛，尽管有些权重是负的。
:::

::: exercise exr:omap-derivative-closed {level=2}
证明@prop:omap-derivative-closed的第 1 部分。设$f_n \in C^1[0, 1]$，且$f_n \to f$，$f_n' \to g$一致成立。证明$f \in C^1[0, 1]$和$f' = g$，并用公式$f_n(x) = f_n(0) + \int_0^x f_n'$。
:::

::: exercise exr:omap-weakly-bounded {level=2}
证明@prop:omap-weakly-bounded。设$J \colon X \to X^{**}$为标准嵌入（@def:hahn-bidual），把@thm:baire-uniform-boundedness用于$J x$中的线性泛函，其中$x \in A$。证明中哪个空间必须是完备的？说明$X$不必完备。
:::

::: exercise exr:omap-inverse-closed {level=2}
1. 设$T \in B(X, Y)$是单射。证明$T^{-1}$是从$Y$到$X$的闭算子，其定义域为$T$的值域。
2. 推出$D F = F'$是$L^2[0, 1]$上的闭算子，其定义域为$R$，即@prop:bop-volterra-range；并说明它无界。
:::

::: exercise exr:omap-c0-multipliers {level=2}
1. 设$a$是实数列，使得对每个$x \in c_0$，$\sum_n a_n x_n$都收敛。证明$a \in \ell^1$。用线性泛函$f_N(x) = \sum_{n \le N} a_n x_n$和@thm:omap-banach-steinhaus。
2. 设$\sum_n a_n x_n$对每个$x \in \ell^1$收敛。证明$a \in \ell^\infty$。
:::

::: exercise exr:omap-hamel-graph {level=2}
设$X$是无限维巴拿赫空间，$f$是@exr:bop-unbounded-functional上的无界线性泛函。证明$f$的图在$X \times \mathbb{R}$中不闭。再证明它稠密，因为它是$X \times \mathbb{R}$上线性泛函的核。
:::

::: exercise exr:omap-bilinear-c00 {level=2}
在$c_{00}$上取上确界范数，设$b(x, y) = \sum_k k x_k y_k$。证明$b$对每个变量分别有界，但在$(0, 0)$处不连续。@prop:omap-bilinear的哪条假设不成立？
:::

::: exercise exr:omap-partial-sums {level=2}
设 $E_n x = (x_1, \dots, x_n, 0, 0, \ldots)$。

1. 证明$E_n \to I$在$\ell^2$上强收敛，并且对每个$n$都有$\lVert E_n - I \rVert = 1$。
2. $E_n x \to x$对$c_0$中的每一个$x$成立吗？在$\ell^\infty$中呢？
:::

::: exercise exr:omap-l1-incomplete {level=2}
用@prop:omap-equivalent-norms证明$C[0, 1]$在范数$\lVert f \rVert_1 = \int_0^1 |f|$下不完备。然后给出$\lVert \cdot \rVert_1$中一个显式的柯西序列，它在$C[0, 1]$中没有极限。
:::

::: exercise exr:omap-lebesgue-compute {level=2 compute=true}
用@alg:omap-lebesgue。

1. 验证$L_1 = \frac13 + \frac{2 \sqrt3}{\pi}$，先手算，再用程序计算。
2. 对$n = 10, 100, 1000$计算$L_n$，以及差值$L_n - \frac{4}{\pi^2} \log n$。估计它们的极限。
3. 每段需要多少步$m$才能得到$L_{1000}$的六位正确数字？
:::

::: exercise exr:omap-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，设`E`和`F`为实巴拿赫空间，`T : E →L[ℝ] F`为满射。按@thm:omap-open-mapping证明`IsOpenMap T`。再设`T`也是单射，构造`S : F →L[ℝ] E`，使得对所有`y`都有`T (S y) = y`，如@thm:omap-bounded-inverse。
:::

::: exercise exr:omap-open-from-inverse {level=3}
假设@thm:omap-bounded-inverse的第 1 部分成立，由此推出@thm:omap-open-mapping。设$T \in B(X, Y)$为满射，$M$为它的核。

1. 证明$\tilde T [x] = T x$是$X/M$到$Y$上的有界双射，且$X/M$是巴拿赫空间（@thm:bsp-quotient-banach）。
2. 证明商映射$\pi$把$X$的开单位球映到$X/M$的开单位球上。推出$\pi$是开映射。
3. 证明$T = \tilde T \pi$是开映射。
:::

::: exercise exr:omap-hellinger-ubp {level=3}
用@thm:baire-uniform-boundedness代替闭图像定理证明@thm:omap-hellinger-toeplitz。对于$\lVert x \rVert \le 1$，令$f_x(y) = \langle T x, y \rangle$。证明$|f_x(y)| \le \lVert T y \rVert$，并求出$\lVert f_x \rVert$。
:::

::: exercise exr:omap-fourier-injective {level=3}
设$f \in L^1[-\pi, \pi]$的所有傅里叶系数为$0$，且$G(x) = \int_{-\pi}^x f$。

1. 证明$G$是绝对连续的，且$G(-\pi) = G(\pi) = 0$。用分部积分证明：对$k \ge 1$，$G$的系数$a_k$和$b_k$为$0$。
2. 设$c = a_0 / 2$，其中$a_0$是$G$的系数。证明$G - c$与每个$e^{i n x}$正交，并由@thm:hilb-trig-complete推出$G = c$。再证明$c = 0$。
3. 推出几乎处处有$f = 0$。
:::

::: exercise exr:omap-quotient-isometric {level=3}
在@prop:omap-quotient-ell1的证明中，证明对每个$a \in \ell^1$都有$\lVert \tilde T [a] \rVert = \lVert [a] \rVert$。

1. 证明：对每个$t > 0$，$T(t B_{\ell^1})$的闭包包含$t B_X$。
2. 设 $\lVert y \rVert < 1$ 和 $\eta > 0$。依照 @thm:omap-open-mapping 证明步骤 2，以半径 $1, \eta, \eta/2, \ldots$，可得 $b$，其满足 $T b = y$ 和 $\lVert b \rVert_1 < 1 + 2 \eta$。
3. 推导$\lVert [a] \rVert \le \lVert T a \rVert$，并完成证明。
:::

::: exercise exr:omap-condensation-1927 {level=4 source=banachsteinhaus1927}
Banach 和 Steinhaus 把这一现象称为奇点的凝聚。

1. 设$X$是巴拿赫空间。对每个$m \ge 1$，设$Y_m$是赋范空间，$T_{m, n} \in B(X, Y_m)$满足$\sup_n \lVert T_{m, n} \rVert = \infty$。证明：所有满足对每个$m$都有$\sup_n \lVert T_{m, n} x \rVert = \infty$的$x$构成$X$中的剩余集。
2. 证明存在$f \in C_{2\pi}$，其傅里叶级数在$[-\pi, \pi]$中每个$\pi$的有理数倍处，部分和都无界。
:::

::: exercise exr:omap-polya-1933 {level=4 source=polya1933}
Pólya 在 1933 年证明了@prop:omap-quadrature，以及下面两个事实。

1. 设$[0, 1]$上具有$n$个节点的 Gauss 规则的节点，是$n$次多项式的零点$x_1, \dots, x_n$，该多项式与所有低次多项式正交。其权重为$w_j = \int_0^1 \ell_j$，其中用到 Lagrange 多项式$\ell_j$。该规则对次数小于$2n$的多项式是精确的。证明$w_j = \int_0^1 \ell_j^2 > 0$，并由此推出 Gauss 规则对每个$f \in C[0, 1]$都收敛。
2. 设规则$Q_n$具有正权重且对每个$f \in C[0, 1]$收敛。证明对每个黎曼可积的$f$有$Q_n f \to \int_0^1 f$。对于$\varepsilon > 0$，找出满足$\int_0^1 (h - g) < \varepsilon$的连续函数$g \le f \le h$。
:::
