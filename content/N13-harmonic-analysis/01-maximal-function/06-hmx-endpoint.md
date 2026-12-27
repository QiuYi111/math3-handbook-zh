---
title: 终点与两个权重
---

对于$f \ne 0$，最大函数在无穷远处仅衰减如$|x|^{-n}$，因此它在$\mathbb{R}^n$上不可积。下一个例子表明，这并非唯一原因。

令 $f(x) = \frac{1}{x \log^2 x}$ 在 $(0, \frac12)$ 上成立，在其余地方有 $f = 0$。$f$ 的一个原函数是 $\frac{1}{|\log x|}$，所以 $\lVert f \rVert_1 = \frac{1}{\log 2}$。由 @exr:ldiff-maximal-log，对 $0 < x < \frac14$ 有 $Mf(x) \ge \frac{1}{2x \, |\log x|}$，而该函数在 $(0, \frac14)$ 上的积分是无穷大。所以 $Mf$ 在 $0$ 附近不可积，尽管 $f$ 可积。这里差的是一个对数：在 $0$ 附近，$f \log f$ 的积分也是无穷大。

## 球上的可积性

对 $t > 0$，记 $\log^+ t = \max(\log t, 0)$，并规定 $0 \cdot \log^+ 0 = 0$。

::: theorem thm:hmx-llogl ($L \log L$以及最大函数) {lean="none: Mathlib has no Hardy-Littlewood maximal function"}
设$f \in L^1(\mathbb{R}^n)$在球$B$外等于$0$。则$Mf$在$B$上可积当且仅当$|f| \log^+ |f|$可积。
:::

一个方向对所有高度上的弱界求和。它收敛，因为高度$\alpha$处的界只需$f$中高于$\frac\alpha2$的部分，如@eq:hmx-cut-bound所示。另一个方向需要将弱界反向使用。在停止立方体上，$|f|$的平均值至多为$2^n \alpha$，这给出了
$$ \int_{\{|f| > \alpha\}} |f| \, dx \le 2^n \alpha \, |\{M_d f > \alpha\}| \qquad (f \in L^1(\mathbb{R}^n), \; \alpha > 0) . $$ {#eq:hmx-reverse}
@exr:hmx-llogl-converse证明了这个反向不等式。

::: proof
*若$|f| \log^+ |f|$可积。* 对勒贝格测度而言，$\frac\alpha2$处的截断以及N6中的常数$3^n$给出$|\{Mf > \alpha\}| \le \frac{2 \cdot 3^n}{\alpha} \int_{\{|f| > \alpha/2\}} |f| \, dx$。对于低于$1$的高度，我们使用界$|B|$。因此由@prop:fub-layer-cake及托内利定理
$$ \begin{aligned} \int_B Mf \, dx &\le |B| + \int_1^\infty |\{Mf > \alpha\}| \, d\alpha \le |B| + 2 \cdot 3^n \int |f| \int_{\{1 < \alpha < 2|f|\}} \frac{d\alpha}{\alpha} \, dx \\ &= |B| + 2 \cdot 3^n \int |f| \log^+(2|f|) \, dx . \end{aligned} $$
由于$\log^+(2t) \le \log 2 + \log^+ t$，最后一个积分是有限的。

*若 $Mf$ 在 $B$ 上可积。* 我们可以假设 $B = B_R(0)$。反向不等式涉及整个 $\mathbb{R}^n$ 上的 $M_d f$，所以我们先用 $Mf$ 来界 $M_d f$，再用 $B$ 内的 $Mf$ 来界 $B$ 外的 $Mf$。

一个边长为 $\ell$ 的二进立方体 $Q \ni x$ 落在以 $x$ 为中心、半径为 $\ell \sqrt n$ 的闭球内。因此 $M_d f \le c Mf$，其中 $c = \max(1, \omega_n n^{n/2})$。

当 $|x| > 2R$ 时，与 $B$ 相交的球 $B_r(x)$ 有 $r > R$，所以 $Mf(x) \le \beta_0 := \frac{\lVert f \rVert_1}{\omega_n R^n}$。对 $R < |x| \le 2R$，设 $x^* = R^2 x / |x|^2$，它是 $B$ 中的一点。满足 $|y - x^*| \le |y - x|$ 的点 $y$ 构成一个半空间。它包含 $B$，因为该半空间的边界与过 $0$ 和 $x$ 的直线相交于距 $0$ 为 $\frac12 \big( |x| + \frac{R^2}{|x|} \big) \ge R$ 处，且在 $x$ 的一侧。因此对每个 $r$ 有 $B_r(x) \cap B \subseteq B_r(x^*) \cap B$，从而 $Mf(x) \le Mf(x^*)$。

映射 $y \mapsto R^2 y / |y|^2$ 把点 $x^*$ 映回 $x$。它在 $y$ 处的导数是 $\frac{R^2}{|y|^2}$ 乘以一个反射，所以其行列式的绝对值为 $\big( \frac{R}{|y|} \big)^{2n}$。由 $|x^*| \ge \frac R2$ 可知，此值至多为 $4^n$。由 @thm:cvar-change-of-variables，对 $\beta \ge \beta_0$
$$ |\{Mf > \beta\}| \le (1 + 4^n) \, |\{x \in B : Mf(x) > \beta\}| . $$ {#eq:hmx-inside-outside}
球面 $|x| = R$ 的测度为 $0$，可以忽略。

现在令 $\alpha_0 = \max(1, c\beta_0)$。由托内利定理和 @eq:hmx-reverse
$$ \begin{aligned} \int |f| \log^+ \frac{|f|}{\alpha_0} \, dx &= \int_{\alpha_0}^\infty \frac1\alpha \int_{\{|f| > \alpha\}} |f| \, dx \, d\alpha \le 2^n \int_{\alpha_0}^\infty |\{M_d f > \alpha\}| \, d\alpha \\ &\le 2^n \int_{\alpha_0}^\infty \Big| \Big\{ Mf > \frac\alpha c \Big\} \Big| \, d\alpha \le 2^n c \, (1 + 4^n) \int_B Mf \, dx . \end{aligned} $$
最后一步中我们代入 $\alpha = c\beta$，并用到了 @eq:hmx-inside-outside。右边是有限的。由于 $\log^+ t \le \log^+ \frac{t}{\alpha_0} + \log \alpha_0$，函数 $|f| \log^+ |f|$ 可积。
:::

## 一个带权重的界

权重是定义在$w \ge 0$上的函数$L^1_{\mathrm{loc}}(\mathbb{R}^n)$。我们记作$w(E) = \int_E w \, dx$。第九章求出权重使得$M$在测度$L^p$的$w \, dx$上有界。若允许右边使用不同的权重，则对$w$无需附加条件。

::: theorem thm:hmx-weighted (费弗曼-斯坦因不等式) {lean="none: Mathlib has no Hardy-Littlewood maximal function"}
存在一个仅依赖于$n$的常数$C$，使得对每个权重$w$、每个可测函数$f$以及每个$\alpha > 0$，
$$ w(\{Mf > \alpha\}) \le \frac{C}{\alpha} \int |f| \, Mw \, dx , $$ {#eq:hmx-weighted-weak}
以及 $1 < p < \infty$
$$ \int (Mf)^p \, w \, dx \le 2^p C p' \int |f|^p \, Mw \, dx . $$ {#eq:hmx-weighted-strong}
:::

::: proof
若$w = 0$几乎处处成立，则无需证明。否则$Mw(x) > 0$对每个$x$成立。函数$Mw$是下半连续的，因为它是连续函数$x \mapsto |B_r|^{-1} \int_{B_r(x)} w$的上确界。因此它在每个紧集上具有正的最小值。我们可以假设右边是有限的，然后$f$在每个有界集合上可积。

*弱估计。* 首先假设 $f \in L^1(\mathbb{R}^n)$。设 $Q_j$ 为 $f$ 在高度 $\alpha$ 处的停止立方体。由 @prop:hmx-compare 知，集合 $\{M_c f > 4^n \alpha\}$ 位于立方体 $2Q_j$ 的并集中。令 $y \in Q_j$。立方体 $2Q_j$ 位于以 $y$ 为球心、半径为 $\frac32 \sqrt n \, \ell(Q_j)$ 的闭球内，因此 $w(2Q_j) \le c \, |2Q_j| \, Mw(y)$ 且 $c = \omega_n \big( \frac{3\sqrt n}{4} \big)^n$。

$|f|$除以$Q_j$的平均值大于$\alpha$。我们将$w(2Q_j)$写成常数乘以$|Q_j|$，用$\frac1\alpha \int_{Q_j} |f|$代替$|Q_j|$，并将常数移到积分号内：
$$ w(2Q_j) = 2^n |Q_j| \, \frac{w(2Q_j)}{|2Q_j|} \le \frac{2^n}{\alpha} \int_{Q_j} |f(y)| \, \frac{w(2Q_j)}{|2Q_j|} \, dy \le \frac{2^n c}{\alpha} \int_{Q_j} |f| \, Mw \, dy . $$
$Q_j$互不相交，所以$w(\{M_c f > 4^n \alpha\}) \le \frac{2^n c}{\alpha} \int |f| \, Mw \, dx$。由@eq:hmx-balls-cubes，得$Mf \le \frac{2^n}{\omega_n} M_c f$。这得到@eq:hmx-weighted-weak，其中$C = \frac{16^n c}{\omega_n} = (12 \sqrt n)^n$。

对于一个右端有限的通用$f$，设$f_i = |f| \, 1_{B_i(0)}$，它属于$L^1$。则$Mf_i$趋于$Mf$，单调收敛给出$f$的上界。

*强界。* 证明@thm:hmx-radon的第三部分，其在高度$\frac\alpha2$处的截断在此也成立。我们在左边将$w \, dx$代入$\mu$的位置，右边用$Mw \, dx$代替，将$C$代入$N_n$的位置。这样得到@eq:hmx-weighted-strong。
:::

@fig:hmx-weights展示了一个权重及其最大函数。从$w$到$Mw$的步骤，是以立方体$2Q_j$为代价的，该立方体能容纳质量$w$，而$Q_j$无法容纳。

::: figure fig:hmx-weights {fig=n13-hmx-weights width=0.95}
重量$w$在$[0, 1]$处取值$1$，在$[2, 2.5]$处取值$2$，阴影部分为$Mw$。在$x = 1.75$处的间隙中，重量为$0$，$Mw$为$\frac{2}{3}$。以$x$为中心、半径为$\frac34$的区间给出这个平均值。
:::

若$Mw \le C_1 w$几乎处处成立，则@thm:hmx-weighted在两边具有相同的权重给出界限。这样的权重构成第九章中的类$A_1$。

::: check chk:hmx-endpoint
1. $M(|x|^{-1/2} 1_{[-1, 1]})$在$[-1, 1]$上是否可积？使用@thm:hmx-llogl。
2. 求 $Mw$ 对于 $w = 1$。那么 @thm:hmx-weighted 会怎么说？
3. 在证明@thm:hmx-weighted时，使求和式$j$成立的停止立方体的什么性质？为什么仅知道$w(Q_j)$是不够的？
:::
