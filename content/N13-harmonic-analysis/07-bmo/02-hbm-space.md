---
title: 函数空间
---

::: definition def:hbm-bmo (有界平均振荡) {lean="none: Mathlib has no functions of bounded mean oscillation"}
对于$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$设
$$ \lVert f \rVert_{\mathrm{BMO}} = \sup_Q \frac{1}{|Q|} \int_Q |f - f_Q| \, dx , $$ {#eq:hbm-bmo}
其中$Q$遍历所有立方体。公式中的均值是$f$在$Q$上的平均振荡。若此数有限，则称$f$具有**有界平均振荡**。这些函数构成的空间记为 **BMO**，或$\mathrm{BMO}(\mathbb{R}^n)$。若$Q$只遍历二进立方体，则记作$\lVert f \rVert_{\mathrm{BMO}_d}$。
:::

这个数是一个半范数，且恰好对几乎处处为常数的函数成立$0$。因此它是商空间$f + \mathbb{C}$上的范数。我们说这些函数属于 BMO，但相差一个常数的两个函数是同一元素。

该半范数在$f \mapsto f(\cdot - h)$和$f \mapsto f(r \, \cdot)$下不变，因为这些映射把立方体映射为立方体。对$f \in L^\infty$，由 Cauchy–Schwarz 不等式可得
$$ \frac{1}{|Q|} \int_Q |f - f_Q| \, dx \le \Big( \frac{1}{|Q|} \int_Q |f|^2 \, dx - |f_Q|^2 \Big)^{1/2} \le \lVert f \rVert_\infty . $$ {#eq:hbm-bounded}
因此$L^\infty \subseteq \mathrm{BMO}$，且对每个常数$c$，$\lVert f \rVert_{\mathrm{BMO}} \le \lVert f - c \rVert_\infty$成立。

## 其他常数与其他集合

::: proposition prop:hbm-equivalent (等价的半范数) {lean="none: the comparison with any constant is new; Mathlib has no BMO"}
设 $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$。

1. 每个立方体 $Q$ 和每个常数 $c$
$$ \frac{1}{|Q|} \int_Q |f - f_Q| \, dx \le \frac{2}{|Q|} \int_Q |f - c| \, dx . $$ {#eq:hbm-any-constant}
2. 设$S = \sup_B \frac{1}{|B|} \int_B |f - f_B| \, dx$，其中$B$遍历所有球。存在只依赖于$n$的$C$，使得$\frac1C S \le \lVert f \rVert_{\mathrm{BMO}} \le C S$。
3. 若$Q \subseteq R$，则$|f_Q - f_R| \le \frac{|R|}{|Q|} \lVert f \rVert_{\mathrm{BMO}}$。当$j \ge 1$时，
$$ |f_{2^j Q} - f_Q| \le 2^n j \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-drift}
:::

::: proof
*第 1 部分。* 我们有$|f - f_Q| \le |f - c| + |c - f_Q|$，且$|c - f_Q|$不超过$|f - c|$的平均值。同样的证明对球也成立。

*第二部分.* 半径为 $r$ 的球 $B$ 位于边长为 $2r$ 的立方体 $Q$ 内。$|f - f_Q|$ 在 $B$ 上的平均值至多是其在 $Q$ 上平均值的 $\frac{|Q|}{|B|}$ 倍，且该比值仅依赖于 $n$。现在对 $B$ 和 $c = f_Q$ 使用第一部分的结果。一个立方体 $Q$ 以同样的方式位于一个半径为 $\frac12 \sqrt n \, \ell(Q)$ 的球内。

*第 3 部分。* 数$|f_Q - f_R|$不超过$|f - f_R|$在$Q$上的平均值。这又不超过其在$R$上平均值的$\frac{|R|}{|Q|}$倍。对于第二个结论，把关于$2^{i-1} Q \subseteq 2^i Q$各对的不等式（共$j$个）相加。
:::

每次将立方体加倍，均值的变化量都是有界的（@fig:hbm-chain）。对于$\log |x|$和$Q = [-r, r]$，每次均值恰好变化$\log 2$，因此@eq:hbm-drift中的因子$j$是必要的。

::: figure fig:hbm-chain {fig=n13-hbm-chain width=0.95}
左：一个正方形 $Q$，包含 $2Q$ 和 $4Q$。右：$\log |x|$ 在正方形 $2^j Q$ 上的平均值，其中 $Q$ 的边长为 $1$，中心为 $0$。它们位于一条斜率为 $\log 2$ 的直线上。
:::

衰减权重会将因子$j$变为常数。本章大多数证明使用下面这个引理。

::: lemma lem:hbm-tail (远立方体) {lean="none: new; Mathlib has no BMO"}
设$f \in \mathrm{BMO}(\mathbb{R}^n)$，设$Q$为一个中心为$z$的立方体，且设$\delta > 0$。存在$C$，它仅依赖于$n$和$\delta$。
$$ \int_{\mathbb{R}^n \setminus Q} \frac{|f(y) - f_Q|}{|y - z|^{n + \delta}} \, dy \le C \, \ell(Q)^{-\delta} \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-tail}
:::

::: proof
对于$j \ge 0$和$y \in 2^{j+1} Q \setminus 2^j Q$我们有$|y - z| \ge 2^{j-1} \ell(Q)$。由@eq:hbm-drift可知，$|f - f_Q|$在$2^{j+1} Q$上的积分至多为$|2^{j+1} Q| \, (1 + 2^n (j + 1)) \, \lVert f \rVert_{\mathrm{BMO}}$。因此左边至多为
$$ \sum_{j=0}^\infty \big( 2^{j-1} \ell(Q) \big)^{-n-\delta} \, 2^{(j+1)n} \ell(Q)^n \, (1 + 2^n (j + 1)) \, \lVert f \rVert_{\mathrm{BMO}} = \ell(Q)^{-\delta} \, \lVert f \rVert_{\mathrm{BMO}} \sum_{j=0}^\infty 2^{2n + \delta - j \delta} (1 + 2^n (j + 1)) , $$
最后一个级数收敛。
:::

对于中心为$0$、边长为$1$的立方体$Q$，这表明
$$ \int_{\mathbb{R}^n} \frac{|f(x)|}{(1 + |x|)^{n + \delta}} \, dx < \infty \qquad (f \in \mathrm{BMO}, \ \delta > 0) . $$ {#eq:hbm-growth}
特别地，$f$的泊松积分收敛。

::: proposition prop:hbm-complete (完备性) {lean="none: new; Mathlib has no BMO"}
以范数 $\lVert \cdot \rVert_{\mathrm{BMO}}$，类空间 $f + \mathbb{C}$、$f \in \mathrm{BMO}(\mathbb{R}^n)$构成一个巴拿赫空间。
:::

证明是 @exr:hbm-complete。

## 例子

::: example ex:hbm-log (所有维度中的对数)
函数$\log |x|$属于$\mathrm{BMO}(\mathbb{R}^n)$。由于$\log |rx| = \log r + \log |x|$，只需考虑边长为$\ell(Q) = 1$的立方体$Q$。设$z$为$Q$的中心。若$|z| \le 2 \sqrt n$，则$Q$位于球$|x| \le 3 \sqrt n$内。由@eq:hbm-any-constant（取$c = 0$）可知，平均振荡至多为$2 \int_{|x| \le 3 \sqrt n} \big| \log |x| \big| \, dx < \infty$。若$|z| > 2 \sqrt n$，则对$x \in Q$有$\big| |x| - |z| \big| \le \frac12 \sqrt n < \frac14 |z|$。因此$\log |x|$与$\log |z|$的差至多为$\log \frac43$，平均振荡至多为$2 \log \frac43$。
:::

在直线上，$\log |x|$的半范数大于区间$(0, r)$的取值$\frac2e$。数值上，最大的平均振荡是$0.9306$，例如在区间$(-0.1374, 1)$上。

设$\varphi \colon \mathbb{C} \to \mathbb{C}$满足$|\varphi(s) - \varphi(t)| \le L |s - t|$。由@eq:hbm-any-constant（取$c = \varphi(f_Q)$）
$$ \lVert \varphi \circ f \rVert_{\mathrm{BMO}} \le 2L \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-lipschitz}
所以$|f|$属于BMO；对实值$f$，截断$f_N = \max(-N, \min(f, N))$都属于BMO，并且对所有$N$有统一的界。对变量$x$的截断则不同。

::: pitfall
属于BMO的函数与指示函数的乘积可能不属于BMO。设$f(x) = \log x$对$x > 0$成立，$f(x) = 0$对$x \le 0$成立，并设$0 < r \le \frac1e$。在$[-r, r]$上，$f$的平均值是$m = -\frac12 (1 + \log \frac1r)$。满足$f > m$的点恰是$[-r, 0]$的点（除去一个零测集），因为在$(0, r)$上有$\log x < -\log \frac1r \le m$。因此平均振荡为
$$ \frac{1}{2r} \int_{-r}^r |f - m| \, dx = \frac{2}{2r} \int_{-r}^0 (0 - m) \, dx = \frac{1 + \log \frac1r}{2} , $$ {#eq:hbm-cut}
它没有界（@fig:hbm-cut）。
:::

::: figure fig:hbm-cut {fig=n13-hbm-cut width=0.95}
在$[-r, r]$上关于$\log \frac1r$的平均振荡，对$1_{\{x > 0\}} \log x$和对$\log |x|$。当$\log \frac1r \ge 1$时，第一个以斜率$\frac12$增长。第二个对每个$r$都是$\frac2e$。
:::

::: check chk:hbm-space
1. 设$f \in \mathrm{BMO}$，且$\lVert f \rVert_{\mathrm{BMO}} = 1$。由@eq:hbm-drift，$Q$上和$8Q$上的平均值最多能相差多少？
2. 为何@eq:hbm-any-constant表明平均值至多比最佳常数差$2$倍？
3. $1_{\{x > 0\}} \log x$在具有半范数$\lVert \cdot \rVert_{\mathrm{BMO}_d}$的空间中吗？
:::
