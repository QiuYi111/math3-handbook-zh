---
title: 练习
---

::: exercise exr:asc-equicontinuous-or-not {level=1}
判断每个函数族在哪些点上等度连续，以及它是否一致等度连续。

1. 求函数$f_n(x) = x^n$的等度连续性；定义域为$[0, \tfrac12]$，其中$n \ge 1$。
2. 求函数$f_n(x) = \sin(nx)$的等度连续性；定义域为$[0, \pi]$，其中$n \ge 1$。利用$f_n$在$x$、$x \pm \frac{\pi}{2n}$和$x \pm \frac{\pi}{n}$处的函数值。
3. 求函数$f_n(x) = \arctan(nx)$的等度连续性；定义域为$\mathbb{R}$，其中$n \ge 1$。
:::

::: exercise exr:asc-lipschitz-bound {level=1}
1. 证明函数$f_c(x) = \sqrt{x + c}$在$[0, \infty)$上对于$c \ge 1$具有一个利普希茨常数，并求出最小的该常数。
2. 证明对于$u, v \ge 0$，有$|\sqrt{u} - \sqrt{v}| \le \sqrt{|u - v|}$。由此推出：函数$\sqrt{x + c}$在$[0, 1]$上（其中$c > 0$）构成一致等度连续族，尽管它们没有共同的利普希茨常数。
3. 求所有多项式$p(x) = \sum_{k = 0}^{d} a_k x^k$的利普希茨常数；这些多项式定义在$[0, 1]$上，且满足$|a_k| \le 1$。
:::

::: exercise exr:asc-sin-nx {level=1}
1. 证明：对于整数$n \ne m$，当$n, m \ge 1$时，$\int_0^{2\pi} (\sin nx - \sin mx)^2 \, dx = 2\pi$。
2. 由此推出：$\lVert \sin nx - \sin mx \rVert_\infty \ge 1$在$[0, 2\pi]$上成立（其中$n \ne m$），并且$(\sin nx)$的任何子列都不一致收敛。
3. 证明集合$\{ \sin nx : n \ge 1 \}$在$C[0, 2\pi]$中闭且有界，但不紧。
:::

::: exercise exr:asc-convergent-equicontinuous {level=2}
1. 设$K$为紧度量空间，且在$C(K)$中一致地有$f_n \to f$。直接证明$\{ f_n : n \ge 1 \}$是一致等度连续的。取$N$，使得当$n \ge N$时$\lVert f_n - f \rVert_\infty < \varepsilon/3$，并分别处理$f_1, \dots, f_{N-1}$和$f$。
2. 用@thm:asc-arzela-ascoli给出第二个证明，使用集合$\{ f \} \cup \{ f_n : n \ge 1 \}$。
3. 证明函数$f_n(x) = \max(0, 1 - n|x - \tfrac1n|)$在$[0, 1]$上逐点收敛于$0$但不一致收敛，并且在$0$处不等度连续。
:::

::: exercise exr:asc-unit-ball {level=2}
设$B$为$C[0, 1]$的闭单位球。

1. 设$f_n$是定义在$[\frac{1}{n+1}, \frac1n]$上、高为$1$的帐篷函数，在该区间外取值为零。证明当$n \ne m$时$\lVert f_n - f_m \rVert_\infty = 1$。由此推出$B$不紧。
2. 证明$B$在$0$处不等度连续，并求出其等度连续的点。
3. 证明满足$f(0) = 0$和$|f(x) - f(y)| \le |x - y|$的$f \in B$所成的集合是紧集。
:::

::: exercise exr:asc-sqrt-solutions {level=2}
设$y \colon \mathbb{R} \to \mathbb{R}$是$y' = \sqrt{|y|}$在$y(0) = 0$下的解。

1. 证明 $y(s) \le y(t)$ 对于 $s \le t$，且集合 $Z = \{ t : y(t) = 0 \}$ 是一个闭区间，包含 $0$。
2. 在$y > 0$的区间上，证明$(2\sqrt{y})' = 1$。在$y < 0$的区间上，证明$(2\sqrt{-y})' = -1$。
3. 推出$y$是函数@eq:asc-sqrt-solutions之一，其中允许$c_1 = -\infty$或$c_2 = +\infty$。
:::

::: exercise exr:asc-euler-compute {level=2 compute=true}
使用包`examples/N3/peano`或自己的程序。

1. 在$[0, 2]$上，取$y(0) = 10^{-k}$和$k = 2, 4, 6, 8, 10, 12$，对$y' = \sqrt{|y|}$计算取$m = 10 \cdot 2^l$步（其中$l = 0, 4, 11$）的欧拉多边形。把所得终值与解的终值$(1 + 10^{-k/2})^2$比较。
2. 对于固定的$m$，当$k$增大时，终值减小。请从欧拉多边形最初几步说明原因。
3. 当$k \to \infty$时，$y(0) = 10^{-k}$的解的极限是方程$y' = \sqrt{|y|}$的哪一个解：$y(0) = 0$吗？
:::

::: exercise exr:asc-pointwise-uniform {level=2}
设$K$为一个紧度量空间，设$(f_n)$为$C(K)$中的等连续序列。

1. 假设在$K$的每一点处有$f_n \to f$。从定义直接证明$f$是连续的。
2. 借助@exr:asc-convergent-equicontinuous，说明@lem:asc-dense-convergence中等度连续的假设不能去掉。
3. 证明：$f_n(x) = \arctan(x - n)$在$\mathbb{R}$上构成一致等度连续的函数序列，它逐点收敛，但在$\mathbb{R}$上不一致收敛。
4. 假设$(f_n)$在每一点有界，并且每个一致收敛的子列都有同一个极限$f$。证明在$K$上一致地有$f_n \to f$。
:::

::: exercise exr:asc-lean {level=2 lean=true}
在Lean和Mathlib中，函数族$F \colon \iota \to (\beta \to \alpha)$在`UniformEquicontinuous F`成立时一致等度连续。

1. 叙述并证明：函数族$\mathbb{R} \to \mathbb{R}$如果有一个公共利普希茨常数$K$，则它一致等度连续。利用`LipschitzWith.uniformEquicontinuous`。
2. 将其应用于常数族 $n \mapsto \sin$，结合 `Real.lipschitzWith_sin`。
3. 找出`BoundedContinuousFunction.arzela_ascoli`的陈述，并将其假设与@thm:asc-arzela-ascoli的假设进行比较。
:::

::: lean exr:asc-lean
:::

::: exercise exr:asc-total-boundedness {level=3}
本题给出有界等度连续集$A \subseteq C(K)$全有界的第二种证明。设$|f| \le C$对$f \in A$成立，并设$\varepsilon > 0$。

1. 由@thm:asc-uniform-equicontinuity取$\delta$，使$\varepsilon$。再取$K$的一个有限$\delta$-网$\{ d_1, \dots, d_p \}$。对每个$f \in A$赋予整数$j_i = \lfloor f(d_i)/\varepsilon \rfloor$。证明只有有限多个元组$(j_1, \dots, j_p)$会出现。
2. 证明$A$中具有相同元组的两个函数，其距离小于$3\varepsilon$。
3. 推出$A$全有界，并因而相对紧。
:::

::: exercise exr:asc-tonelli {level=3}
设$f$、$R$、$M$和$h$如@thm:asc-peano所述。对$m \ge 1$，令$\tau = h/m$，并在$J = [a, a + h]$上按$y_m(t) = y_0$定义$y_m$，其中$t \le a + \tau$。
$$ y_m(t) = y_0 + \int_a^{t - \tau} f(s, y_m(s)) \, ds \qquad (a + \tau \le t \le a + h) . $$

1. 证明：每一步都在区间$[a + j\tau, a + (j + 1)\tau]$上定义$y_m$，并满足$|y_m(t) - y_0| \le M (t - a)$，且斜率至多为$M$。
2. 证明$(y_m)$的一个子列在$J$上一致收敛到$y' = f(t, y)$、$y(a) = y_0$的一个解。
3. 证明对于$y' = \sqrt{|y|}$、$y(0) = 0$，每一个$y_m$都是$0$。哪一个解是极限？
:::

::: exercise exr:asc-volterra-compact {level=3}
设$(Vf)(x) = \int_0^x f(t) \, dt$在$C[0, 1]$上。

1. 证明$V$把闭单位球映射到这样一族函数：它们具有利普希茨常数$1$，且在$0$处的取值为$0$。由此可得$V$是紧集。
2. 证明$\lVert V^n \rVert = 1/n!$。
3. 证明$V$不是有限秩的，并且$V$是有限秩算子在算子范数下的极限。设$L_m g$为多边形，它在点$j/m$处与$g$一致。比较$L_m V$与$V$。
:::

::: exercise exr:asc-lp-compact {level=3}
设$1 \le p < \infty$。

1. 设$A \subseteq \ell^p$有界。假设对每个$\varepsilon > 0$，都存在一个$N$，使得对所有$x \in A$都有$\sum_{n > N} |x_n|^p < \varepsilon^p$。证明$A$是完全有界的。由此可得$A$是相对紧的。
2. 证明其逆命题：一个相对紧集$A \subseteq \ell^p$具有这一性质。
3. 判断满足$\sum_n n x_n^2 \le 1$的$x \in \ell^2$组成的集合在$\ell^2$中是否紧致。
:::

::: exercise exr:asc-no-inverse {level=3}
设$T$为作用于$C[0, 1]$上的积分算子，其核为$k(x, y) = \min(x, y) - xy$，如@fig:asc-integral-operator所示。

1. 证明$u = Tf$二阶可导，且具有$-u'' = f$和$u(0) = u(1) = 0$。由此推得$T$是单射的。
2. 计算$f_n(x) = \sin(n \pi x)$的$T f_n$。
3. 设$g = Tf$。求函数$g_n = T(f + f_n)$，使得$\lVert g_n - g \rVert_\infty \to 0$，而$\lVert (f + f_n) - f \rVert_\infty = 1$。说明为什么在有界映射$g \mapsto f$中，不存在一个能在$T$的值域上解出$Tf = g$的。
:::

::: exercise exr:asc-peano-rn {level=4 source=teschl2012}
设$f \colon R \to \mathbb{R}^n$在$R = [a, a + \alpha] \times \overline{B}(y_0, r)$上连续，其中$\overline{B}(y_0, r)$是半径为$\mathbb{R}^n$的闭球，且$|f| \le M$在$R$上成立。

1. 按@eq:asc-euler-step定义取值为$\mathbb{R}^n$中元素的欧拉多边形。证明当$t \le a + h$时，它们都落在球内，其中$h = \min(\alpha, r/M)$。
2. 证明初值问题$y' = f(t, y)$、$y(a) = y_0$在$[a, a + h]$上有解。利用@thm:asc-arzela-ascoli，并取函数值在$\mathbb{R}^n$中。
3. 假设$f$在$[a, b] \times \mathbb{R}^n$上连续且有界。证明在$[a, b]$上存在解。
:::

::: exercise exr:asc-compact-range {level=4 source=dieudonne1960}
设$X$和$Y$为紧致度量空间，设$C(X, Y)$为连续映射$X \to Y$的集合，配备距离$d(f, g) = \max_x d_Y(f(x), g(x))$。

1. 证明$C(X, Y)$是一个完备的度量空间。
2. 证明集合$A \subseteq C(X, Y)$相对紧当且仅当它是等度连续的。仿照对角线论证：紧空间$Y$中的序列有一个收敛子列。
3. 证明：满足$f \colon [0, 1] \to [0, 1]$和$|f(x) - f(y)| \le |x - y|$的映射组成的集合是紧的，并且这个集合上的连续函数能取到最大值。
:::
