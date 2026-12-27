---
title: 答案与解法
---

## 自我检测

::: answer chk:bsp-examples
1. $\lVert x \rVert_1 = \sum_{k \ge 1} 2^{-k} = 1$，$\lVert x \rVert_2 = \big( \sum_{k \ge 1} 4^{-k} \big)^{1/2} = 1/\sqrt3$和$\lVert x \rVert_\infty = \frac12$。
2. $x_k = 1/k$: $\sum k^{-2}$收敛，$\sum k^{-1}$发散。
3. $\lVert f \rVert_\infty = f(0) = 1$，而$\lVert f \rVert_1$是底为$1/n$、高为$1$的三角形面积，所以它是$1/(2n)$。当$n \to \infty$时，$f \to 0$按$\lVert \cdot \rVert_1$趋于0，但不按$\lVert \cdot \rVert_\infty$趋于0。两种范数给出不同的极限。
:::

::: answer chk:bsp-complete
1. $\lVert u_k \rVert_\infty = 1/k!$和$\sum 1/k! = e$，所以该级数绝对收敛。@thm:nsp-absolute-series中的尾项估计给出$\lVert e^x - s_n \rVert_\infty \le \sum_{k > n} 1/k! \le 2/(n + 1)!$，因为每一项至多是前一项的一半。
2. 不对。序列$(1, \frac12, \dots, \frac1N, 0, \ldots)$关于$\lVert \cdot \rVert_2$构成柯西序列，因为$\sum_{k > n} 1/k^2 < 1/n$。它在$\ell^2$中的极限$(1/k)$不在$c_{00}$中，也不在$\ell^1$中。完备化是$\ell^2$，因为$c_{00}$在巴拿赫空间$\ell^2$中稠密：对任意$x \in \ell^2$，尾部$\sum_{k > n} |x_k|^2$趋于$0$。
3. 对于固定的$K$，$k \le K$上的求和是有限的，因此可以逐项取极限$L \to \infty$，极限为$y_k - s^N_k$。于是该界对每个$K$成立，且$K \to \infty$是递增极限。而在另一种顺序下，我们需要在$\ell^p$上收敛，而这正是我们希望证明的。
:::

::: answer chk:bsp-finite-dim
1. $a = 1$和$b = \sqrt n$。$\lVert x \rVert_2 \le \lVert x \rVert_1$这个估计在$x = e_1$时取等号。柯西-施瓦茨不等式给出$\lVert x \rVert_1 \le \sqrt n \, \lVert x \rVert_2$，在$x = (1, \dots, 1)$时取等号。
2. $\lVert (1, 1) - t (2, 1) \rVert_1 = |1 - 2t| + |1 - t|$。在$t = \frac12$和$t = 1$两个端点之间，它是线性的，端点处的值为$\frac12$和$1$。所以距离是$\frac12$，在点$(1, \frac12)$处取得。
3. 证明把$c_{00}$写成$e_1, \dots, e_n$的张成空间的并集。在$\ell^2$中，这些张成空间不能覆盖整个空间：$(1/k)$不在其中任何一个里。因此单位向量不是$\ell^2$的 Hamel 基，Baire 定理也不会给出矛盾。
:::

::: answer chk:bsp-quotient
1. 对每个$t \in [0, 2]$，都有$\inf_t \big( |2 - t| + |t| \big) = 2$。所以范数是$2$。
2. 由$L = \lim x_n$得$|x_n - L| \le 2 \lVert x \rVert_\infty$，所以$\lVert P \rVert \le 2$。对于$x = (-1, 1, 1, \ldots)$，$L = 1$，而$P x = (-2, 0, 0, \ldots)$的范数为$2 = 2 \lVert x \rVert_\infty$。
3. 若$M$不闭，取$x$在$M$的闭包中但不在$M$中。则$\lVert [x] \rVert = 0$但$[x] \ne 0$，因此商范数仅是半范数。例如$c_{00}$在$c_0$中。
:::

::: answer chk:bsp-convexity
1. $\lVert (\frac34, \frac14) \rVert_4 = ((81 + 1)/256)^{1/4} = (41/128)^{1/4} \approx 0.752$。在$\ell^1$中，这个点的范数为$1$，从$x$到$y$的线段上每个点的范数也都是这个值。
2. 在$\ell^2$中，$\delta = 1 - \sqrt{1 - \frac1{16}} = 1 - \sqrt{15/16} \approx 0.0318$。在$\ell^4$中，$\delta = 1 - (1 - (\frac14)^4)^{1/4} = 1 - (255/256)^{1/4} \approx 0.00098$。
3. 第一步需要$\frac12 (c_m + c_n) \in C$，第三步需要$\frac12 (c + c') \in C$。
:::

::: answer chk:bsp-bases
1. $f(0) = 1$和$f(1) - f(0) = 0$。在第$0$层，$a_{0,0} = f(\frac12) - \frac12 (f(0) + f(1)) = -1$。当$j \ge 1$时，$f$在每个帽函数的每个区间上都是线性的，所以$a_{j,k} = 0$。因此$f = 1 - h_{0,0}$。
2. 前$n$个位置全为1的序列共有$2^n$个，构成一个有限集。所讨论的集合是这些集合对$n$的并，因此可数。@prop:bsp-ellinfty-nonseparable的证明用到了所有由0和1组成的序列，而这些序列构成一个不可数集。
3. 是的。令 $s_n = e_1 + \dots + e_n$。对于 $x \in c_0$，设 $a_n = x_n - x_{n+1}$。项 $k$ 在 $\sum_{n \le N} a_n s_n$ 中，当 $k \le N$ 时为 $x_k - x_{N+1}$，当 $k > N$ 时为 $0$。因此它到 $x$ 的距离至多为 $\sup_{k > N} |x_k|$，而该距离趋于 $0$。若 $\sum a_n s_n = 0$，则项 $k$ 对每个 $k$ 给出 $\sum_{n \ge k} a_n = 0$，所以每个 $a_k = 0$。
:::

::: answer chk:bsp-isomorphism
1. $L = 1$，因此 $T x = (1, 1, \frac12, \frac13, \ldots)$。
2. $(1, 0, 0, \ldots)$ 是单位球中 $(1, 1, 0, \ldots)$ 和 $(1, -1, 0, \ldots)$ 的中点，而这两点是 $c$ 的单位球中的不同点。
3. 设$T \colon X \to Y$是同构，且$X$完备。若$(y_n)$是$Y$中的柯西序列，则$(T^{-1} y_n)$是$X$中的柯西序列，因为$\lVert T^{-1} y_n - T^{-1} y_m \rVert \le \lVert T^{-1} \rVert \, \lVert y_n - y_m \rVert$。它收敛于某个$x$，且$y_n \to T x$，因为$T$连续。所以$Y$是完备的。
:::

## 练习

::: solution exr:bsp-harmonic
由欧拉求和式 $\sum 1/k^2 = \pi^2/6$，得 $\lVert x \rVert_2 = \pi/\sqrt6 \approx 1.283$。最大的是 $x_1$，因此 $\lVert x \rVert_\infty = 1$。调和级数 $\sum 1/k$ 发散，故 $x \notin \ell^1$。由于 $\sum k^{-p}$ 恰好当 $p > 1$ 时收敛，所以 $x \in \ell^p$ 对 $1 < p \le \infty$ 成立。
:::

::: solution exr:bsp-pnorm-limit
利用$m = \lVert x \rVert_\infty$，该算法返回$\lVert x \rVert_p = m \, s^{1/p}$，而$1 \le s \le n$给出$m \le \lVert x \rVert_p \le n^{1/p} m$。由于$n^{1/p} \to 1$，因此$\lVert x \rVert_p \to m$。对于$(3, 4)$，其值分别为$7$、$5$和$337^{1/4} \approx 4.285$，且它们趋于$4$。
:::

::: solution exr:bsp-faber-parabola
$f(0) = 0$和$f(1) - f(0) = 0$。在$0$层，$a_{0,0} = f(\frac12) = \frac14$。在$1$层，$a_{1,0} = f(\frac14) - \frac12 (f(0) + f(\frac12)) = \frac3{16} - \frac18 = \frac1{16}$，以及$a_{1,1} = \frac1{16}$也是如此。由于$f = x - x^2$，系数关于$f$是线性的，且$x$没有帽子系数，因此@ex:bsp-faber-square对所有$j$和$k$给出$a_{j,k} = 4^{-j-1}$。
:::

::: solution exr:bsp-quotient-axis
用最大范数时，$\inf_t \max(|1 - t|, 2) = 2$，在每个$t \in [-1, 3]$处取得。用$\lVert \cdot \rVert_1$，$\inf_t (|1 - t| + 2) = 2$，仅在$t = 1$处取得。在两种情况下，$\lVert [x] \rVert = |x_2|$，且$[x] \mapsto x_2$是$\mathbb{R}^2 / M$到$\mathbb{R}$的等距同构。
:::

::: solution exr:bsp-l1-dense-l2
对于$x \in \ell^1$，$\sum |x_k|^2 \le \big( \sup_k |x_k| \big) \sum |x_k| \le \lVert x \rVert_1^2$。因此$\ell^1 \subseteq \ell^2$与$\lVert x \rVert_2 \le \lVert x \rVert_1$。子空间$c_{00} \subseteq \ell^1$在$\ell^2$中是稠密的，因为$x \in \ell^2$的后项趋于$0$。序列$(1/k)$位于$\ell^2$中但不在$\ell^1$中，所以$\ell^1$在$\ell^2$中不是闭集。

如果在$\ell^1$上范数等价，它们将具有相同的柯西序列和相同的极限。那么$\ell^1$结合$\lVert \cdot \rVert_2$将完备，因此在$\ell^2$中闭合，这与事实不符。对于$x = e_1 + \dots + e_n$，$\lVert x \rVert_1 / \lVert x \rVert_2 = \sqrt n$。
:::

::: solution exr:bsp-c1-norm
1. $N$ 是两个半范数之和，故满足三角不等式且 $N(\lambda f) = |\lambda| N(f)$。由中值定理，$|f(x) - f(0)| \le \lVert f' \rVert_\infty$，因此 $\lVert f \rVert_\infty \le N(f)$。所以 $N(f) = 0$ 推出 $f = 0$，并且 $\lVert f \rVert_{C^1} \le 2 N(f)$。又因 $|f(0)| \le \lVert f \rVert_\infty$，故 $N(f) \le \lVert f \rVert_{C^1}$。
2. 映射$\Phi f = (f(0), f')$是线性的，并且保持范数，这是由$N$的定义可知。因此它是单射的。对于$(a, g)$，函数$f(x) = a + \int_0^x g(t) \, dt$位于$C^1[0, 1]$中，且满足$\Phi f = (a, g)$，根据微积分基本定理。所以$\Phi$是等距同构。$\mathbb{R} \times C[0, 1]$中的柯西序列在每一部分都是柯西序列，因此该空间是完备的。那么$C^1[0, 1]$在$N$下是完备的，也在等价范数$\lVert \cdot \rVert_{C^1}$下是完备的。
:::

::: solution exr:bsp-basis-c
设 $x \in c$ 且 $L = \lim x_n$。部分和 $L \mathbf{1} + \sum_{n \le N} (x_n - L) e_n$ 与 $x$ 相差 $(0, \dots, 0, x_{N+1} - L, x_{N+2} - L, \ldots)$，其范数 $\sup_{n > N} |x_n - L|$ 趋于 $0$。因此系数为 $L$、$x_1 - L$、$x_2 - L$，依此类推。

为证唯一性，设$a \mathbf{1} + \sum b_n e_n = 0$，其中级数按范数收敛。于是$\sum b_n e_n = -a \mathbf{1}$。部分和属于闭集$c_0$，故$-a \mathbf{1} \in c_0$且$a = 0$。由此项$k$得$b_k = 0$。
:::

::: solution exr:bsp-c-c0-norms
1. $T_a$ 是线性的，且因 $x_n - L \to 0$ 有 $T_a x \in c_0$。由 $|a L| \le a \lVert x \rVert_\infty$ 和 $|x_n - L| \le 2 \lVert x \rVert_\infty$ 得 $\lVert T_a \rVert \le \max(a, 2)$。序列 $x = (-1, 1, 1, \ldots)$ 的范数为 $1$ 且 $L = 1$，而 $T_a x = (a, -2, 0, 0, \ldots)$ 的范数为 $\max(a, 2)$。所以 $\lVert T_a \rVert = \max(a, 2)$。对 $y \in c_0$，令 $(R y)_n = y_{n+1} + y_1/a$。则 $R y$ 收敛于 $y_1/a$，且 $T_a R y = (y_1, y_2, \ldots) = y$。对 $x \in c$，$T_a x$ 满足 $y_1 = a L$ 和 $y_{n+1} = x_n - L$，所以 $R T_a x = x$。因此 $T_a$ 是双射，且 $T_a^{-1} = R$。又 $\lVert R y \rVert_\infty \le (1 + 1/a) \lVert y \rVert_\infty$，而 $y = (1, 1, 0, 0, \ldots)$ 给出 $(R y)_1 = 1 + 1/a$。所以 $\lVert T_a^{-1} \rVert = 1 + 1/a$。
2. 乘积为 $\max(a, 2) (1 + 1/a)$。当 $a \le 2$ 时，它为 $2 + 2/a \ge 3$，在 $a = 2$ 处取等号；当 $a \ge 2$ 时，它为 $a + 1 \ge 3$。由 $d$ 作为下确界的定义，有 $d(c, c_0) \le 3$。
3. 对每个 $x$，$\lVert x \rVert \le \lVert S^{-1} \rVert \, \lVert S x \rVert \le \lVert S^{-1} \rVert \, \lVert S \rVert \, \lVert x \rVert$。若 $\lVert S \rVert \, \lVert S^{-1} \rVert = 1$，两处都是等号，所以 $\lVert S x \rVert = \lVert S \rVert \, \lVert x \rVert$。于是 $S / \lVert S \rVert$ 是 $c$ 到 $c_0$ 上的等距同构，这与 @prop:bsp-c-c0 矛盾。
:::

::: solution exr:bsp-dist-c0
设 $l = \limsup_n |x_n|$。对 $y \in c_0$，有 $|x_n - y_n| \ge |x_n| - |y_n|$ 和 $y_n \to 0$，故 $\lVert x - y \rVert_\infty \ge \limsup_n |x_n| = l$。反之，设 $\varepsilon > 0$，取 $N$，使 $|x_n| \le l + \varepsilon$ 对 $n > N$ 成立。则 $y = (x_1, \dots, x_N, 0, \ldots) \in c_0$ 且 $\lVert x - y \rVert_\infty \le l + \varepsilon$，因此距离为 $l$。由 @def:bsp-quotient-norm，这个距离就是 $[x]$ 的范数。
:::

::: solution exr:bsp-quotient-open
若 $\lVert x \rVert < 1$，则 $\lVert \pi x \rVert \le \lVert x \rVert < 1$。反之，设 $\xi = [x]$ 且 $\lVert \xi \rVert < 1$。因 $\lVert \xi \rVert$ 是下确界，存在 $m \in M$，使 $\lVert x - m \rVert < 1$ 且 $\pi(x - m) = \xi$。由线性性，$\pi$ 把开球 $B(x, r)$ 映成以 $\pi x$ 为心、半径为 $r$ 的开球。因此若 $U$ 是开集，$x \in U$ 且 $B(x, r) \subseteq U$，则 $\pi(U)$ 包含以 $\pi x$ 为心、半径为 $r$ 的球，所以 $\pi(U)$ 是开集。
:::

::: solution exr:bsp-completion-proof
1. 若 $(x_n)$ 是柯西序列，则 $|\lVert x_n \rVert - \lVert x_m \rVert| \le \lVert x_n - x_m \rVert$，所以 $\lim \lVert x_n \rVert$ 存在。若 $\lVert x_n - x'_n \rVert \to 0$，两极限一致。和 $(x_n + y_n)$ 与倍数 $(\lambda x_n)$ 都是柯西序列，且 $\lVert (x_n + y_n) - (x'_n + y'_n) \rVert \le \lVert x_n - x'_n \rVert + \lVert y_n - y'_n \rVert$。所以等价的序列给出等价的份和，倍数也一样。
2. 向量空间的各条规则逐项成立，其中 $(0, 0, \ldots)$ 的类是零元。三角不等式和 $\lVert \lambda x_n \rVert = |\lambda| \, \lVert x_n \rVert$ 对极限保持不变。若 $\lim \lVert x_n \rVert = 0$，则 $(x_n)$ 与 $0$ 等价。这个范数的度量为 $\lim \lVert x_n - y_n \rVert$，即 @thm:cmpl-completion-exists 的度量 $\widehat{d}$。因此 $\widehat{X}$ 完备，而 $\iota(X)$ 在其中稠密。把 $x$ 映到 $(x, x, \ldots)$ 的类的映射 $\iota$ 是线性的，并且保持范数。
3. 设 $z = \lim \iota x_n$ 和 $w = \lim \iota y_n$ 属于 $\widehat{X}$。映射 $\varphi$ 是等距映射，故连续，而 $\varphi \circ \iota = j$ 关于 $j$ 是线性的。所以 $\varphi(z + w) = \lim \varphi(\iota(x_n + y_n)) = \lim (j x_n + j y_n) = \varphi(z) + \varphi(w)$。同样有 $\varphi(\lambda z) = \lambda \varphi(z)$。
:::

::: solution exr:bsp-quotient-proof
设 $\xi_k \in X/M$ 且 $\sum \lVert \xi_k \rVert < \infty$。由于 $\lVert \xi_k \rVert$ 是所有 $\xi_k$ 的范数的下确界，存在 $x_k \in \xi_k$ 使 $\lVert x_k \rVert < \lVert \xi_k \rVert + 2^{-k}$。则 $\sum \lVert x_k \rVert \le \sum \lVert \xi_k \rVert + 1 < \infty$。由于 $X$ 完备，@thm:nsp-absolute-series 给出 $X$ 中的和 $x = \sum x_k$。现在 $\pi$ 是线性的，且 $\lVert \pi \rVert \le 1$，所以
$$ \Big\lVert \sum_{k \le n} \xi_k - \pi x \Big\rVert = \Big\lVert \pi \Big( \sum_{k \le n} x_k - x \Big) \Big\rVert \le \Big\lVert \sum_{k \le n} x_k - x \Big\rVert \to 0 . $$
所以$X/M$中的每一个绝对收敛级数都收敛，且$X/M$由@thm:nsp-absolute-series可知是完备的。
:::

::: solution exr:bsp-faber-rates
1. 设 $t$ 是 $[l, r]$ 的中点，且 $t - l = r - t = 2^{-j-1}$。则 $a_{j,k} = \frac12 (f(t) - f(l)) + \frac12 (f(t) - f(r))$，所以 $|a_{j,k}| \le L 2^{-j-1}$。在宽度为 $w = 2^{-n}$ 的单元 $[u, v]$ 上，
$$ L_n f(x) - f(x) = \frac{(v - x)(f(u) - f(x)) + (x - u)(f(v) - f(x))}{w} , $$
所以 $|L_n f(x) - f(x)| \le 2 L (x - u)(v - x)/w \le L w / 2 = L 2^{-n-1}$。
2. 设 $g = L_n f - f$，在单元 $[u, v]$ 上，并固定 $x \in (u, v)$。函数 $\phi(t) = g(t) - c \, (t - u)(v - t)$，其中 $c = g(x)/((x - u)(v - x))$，它在 $u$、$x$ 和 $v$ 处都为零。两次应用罗尔定理，得 $\phi''(\xi) = -f''(\xi) + 2c = 0$，其中 $\xi$。所以 $g(x) = \frac12 f''(\xi)(x - u)(v - x)$，且 $|g(x)| \le \lVert f'' \rVert_\infty w^2/8 = \lVert f'' \rVert_\infty 4^{-n}/8$。对 $f = x^2$，$f'' = 2$，界为 $4^{-n-1}$，这就是 @ex:bsp-faber-square 的误差。
:::

::: solution exr:bsp-l1-nearest
从$(1, 0)$到$(t, t)$的距离是$|1 - t| + |t| \ge |(1 - t) + t| = 1$，当且仅当$0 \le t \le 1$时取等号。因此，从$(0, 0)$到$(1, 1)$的线段上的所有点都是最近点。以$(1, 0)$为球心、半径为$1$的球是一个正方形，它的一条边在这条直线上。关于$\lVert \cdot \rVert_1$的平面不是严格凸的（@prop:bsp-not-strictly-convex），所以该定理不适用。使用$\lVert \cdot \rVert_2$时，最近点是正交投影$(\frac12, \frac12)$，距离为$1/\sqrt2$。使用$\lVert \cdot \rVert_\infty$时，$\max(|1 - t|, |t|)$只在$t = \frac12$处取得最小值，最小值为$\frac12$。所以，对于这个点和这条直线，即使没有一致凸性，也能有唯一的最近点。
:::

::: solution exr:bsp-banach-1922
1. $F(0) = F(0 + 0) = 2 F(0)$，所以$F(0) = 0$且$F(-x) = -F(x)$。由归纳法，对任意整数$n \ge 0$，有$F(n x) = n F(x)$。对于$q \ge 1$，有$F(x) = F(q \cdot x/q) = q F(x/q)$。所以对所有整数$p$和$q \ge 1$，有$F(\frac{p}{q} x) = \frac{p}{q} F(x)$。
2. 若$\lVert x \rVert \le 1/n$，则$\lVert n x \rVert \le 1$，且$\lVert F(x) \rVert = \lVert F(n x) \rVert / n \le B/n$。所以当$x_k \to 0$时，$F(x_k) \to 0$。由$y \to x$可知$\lVert F(y) - F(x) \rVert = \lVert F(y - x) \rVert \to 0$，因此$F$是连续的。
3. 对于实数$\lambda$，取有理数$r_n \to \lambda$。则$r_n x \to \lambda x$，由第1部分及$F$的连续性得$F(\lambda x) = \lim F(r_n x) = \lim r_n F(x) = \lambda F(x)$。所以$F$是线性的。单位球上有界的加性映射由第2部分知是连续的，因此是线性的；连续线性映射是有界的（@thm:nsp-bounded-continuous）。
:::

::: solution exr:bsp-clarkson-1936
1. 如果$X$不是一致凸的，则存在$\varepsilon > 0$和满足$\lVert x_n - y_n \rVert \ge \varepsilon$、$\lVert \frac12 (x_n + y_n) \rVert > 1 - \frac1n$的$x_n$、$y_n$在单位球内。单位球是紧致的（@cor:nsp-finite-dim），所以存在子列使$x_n \to x$且$y_n \to y$。那么$\lVert x - y \rVert \ge \varepsilon$且$1 = \lVert \frac12 (x + y) \rVert \le \frac12 (\lVert x \rVert + \lVert y \rVert) \le 1$。于是$\lVert x \rVert = \lVert y \rVert = 1$，而$x \ne y$，这与严格凸性矛盾。
2. 由@exr:bsp-l1-dense-l2得$\lVert x \rVert_2 \le \lVert x \rVert_1$，所以$\lVert x \rVert_1 \le N(x) \le 2 \lVert x \rVert_1$。作为两个范数之和，$N$是一个范数。设$N(x) = N(y) = N(\frac12 (x + y)) = 1$。则两个三角不等式都取等号，特别地有$\lVert x + y \rVert_2 = \lVert x \rVert_2 + \lVert y \rVert_2$。两边平方得$\langle x, y \rangle = \lVert x \rVert_2 \lVert y \rVert_2$，由Cauchy-Schwarz不等式得$y = \lambda x$，其中$\lambda > 0$。于是$N(y) = \lambda N(x)$推出$\lambda = 1$和$x = y$。
3. $\lVert x \rVert_1 = \lVert y \rVert_1 = 1$且$\lVert x \rVert_2 = \lVert y \rVert_2 = n^{-1/2}$。设$a = 1 + n^{-1/2}$，$u = x/a$且$v = y/a$，所以$N(u) = N(v) = 1$。则$N(u - v) \ge \lVert u - v \rVert_1 = 2/a \ge 1$。向量$\frac12 (x + y)$有$2n$项，每项为$\frac1{2n}$，所以$N(\frac12 (u + v)) = (1 + (2n)^{-1/2})/(1 + n^{-1/2}) \to 1$。因此，对$\varepsilon = 1$，没有任何$\delta > 0$成立。
:::

::: solution exr:bsp-compute
对于$x^2$，`Faber`在每一层给出$a_0 = 0$、$a_1 = 1$和$a_{j,k} = -4^{-j-1}$，如@ex:bsp-faber-square所示。对于$e^x$，它给出$a_0 = 1$、$a_1 = e - 1 \approx 1.71828$、$a_{0,0} \approx -0.21042$，以及$a_{1,0} \approx -0.04034$、$a_{1,1} \approx -0.06650$。在第$j$层，系数接近$-e^t 4^{-j}/8$，其中$t$是帽函数的中点。

`SupError` 在 $2^{22} + 1$ 点网格上的计算得到这些误差。

| $n$ | $e^x$ | 比例 | $x^2$ |
|---|---|---|---|
| 1 | $6.6617 \cdot 10^{-2}$ | | $6.2500 \cdot 10^{-2}$ |
| 2 | $1.8774 \cdot 10^{-2}$ | $3.548$ | $1.5625 \cdot 10^{-2}$ |
| 4 | $1.2866 \cdot 10^{-3}$ | $3.878$ | $9.7656 \cdot 10^{-4}$ |
| 6 | $8.2310 \cdot 10^{-5}$ | $3.969$ | $6.1035 \cdot 10^{-5}$ |
| 8 | $5.1746 \cdot 10^{-6}$ | $3.992$ | $3.8147 \cdot 10^{-6}$ |
| 10 | $3.2389 \cdot 10^{-7}$ | $3.998$ | $2.3842 \cdot 10^{-7}$ |
| 12 | $2.0250 \cdot 10^{-8}$ | $3.9995$ | $1.4901 \cdot 10^{-8}$ |

比值是第$n - 1$层的误差除以第$n$层的误差。对于$x^2$，比值恰好为$4$，误差为$4^{-n-1}$。对于$e^x$，比值上升到$4$。@exr:bsp-faber-rates的第2部分把误差界为$e \cdot 4^{-n}/8$；在$n = 12$时，误差恰好等于这个界（四位数字）。最大的间隙在最后一格，那里$e^x$最大。
:::

::: solution exr:bsp-lean
在 Mathlib 中，`lp E p`是由函数`f`构成的空间，其中`f i`在`E i`中，且范数的$p$次方可求和。当每个`E i`完备且$1 \le p$时，实例`lp.completeSpace`使该空间完备。

```lean
import Mathlib.Analysis.Normed.Lp.lpSpace

open scoped ENNReal

example (p : ℝ≥0∞) [Fact (1 ≤ p)] :
    CompleteSpace (lp (fun _ : ℕ => ℝ) p) :=
  inferInstance
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
