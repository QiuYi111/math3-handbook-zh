---
title: 填一个周期
---

我们从变形定理得出两个推论。两者都用到一句简单的话：绝对值小于$1$的整数是$0$。

## 等周不等式

支集在$\partial T = 0$上的电流$T$称为*环*；支集为$\partial R = T$的电流$R$称为$T$的*填充*。@cor:curr-integral-cone的锥是一个填充，但它可能很大。取两个半径为$0.3$的圆，它们所在的平面平行，相距$4$，如图@fig:fefl-isoperimetric所示。以其连线的中点为顶点的锥，其面积为$3.81$，并随距离增大而增长。两个圆盘的总面积为$0.57$。

::: figure fig:fefl-isoperimetric {fig=n20-fefl-isoperimetric width=0.95}
两个相距很远的小圆和两个填充区域。（a）覆盖两个圆的锥。其面积随距离增大而增大。（b）两个圆盘。它们的面积只取决于圆的周长。
:::

::: theorem thm:fefl-isoperimetric (整数流的等周不等式) {lean="none: Mathlib has no currents"}
设 $2 \le m \le n$。存在常数 $c = c(n, m)$，使得每个在 $\mathbb{R}^n$ 上、维数为 $m - 1$、具有紧支集且满足 $\partial T = 0$ 的整数流 $T$，都有一个具有紧支集的整数填充 $R$，且
$$ \mathbf{M}(R)^{(m-1)/m} \le c \, \mathbf{M}(T) . $$ {#eq:fefl-isoperimetric}
:::

::: proof
对于$T = 0$，取$R = 0$。设$T \ne 0$，并设$c$为@thm:fefl-deformation在维数$m - 1$中的常数，它介于$1$和$n - 1$之间。选取$\varepsilon$满足$\varepsilon^{m-1} = 2c \, \mathbf{M}(T)$，并记$T = P + \partial R + S$。因为$\partial T = 0$，所以 $\mathbf{M}(S) = 0$。各数$p_F$都是整数，且每个面的测度都是$\varepsilon^{m-1}$。因此 $\mathbf{M}(P)$ 是 $\varepsilon^{m-1}$ 的整数倍。但 $\mathbf{M}(P) \le c \, \mathbf{M}(T) = \frac12 \varepsilon^{m-1}$。所以 $P = 0$ 且 $T = \partial R$，其中
$$ \mathbf{M}(R) \le c \, \varepsilon \, \mathbf{M}(T) = c \, (2c)^{1/(m-1)} \, \mathbf{M}(T)^{m/(m-1)} . $$
两边同时取$\frac{m-1}{m}$次幂。
:::

当$m = n$时，填充是$[\![\mathbb{R}^n]\!] \llcorner u$，其中函数$u$取自@thm:curr-codim-one；当$u = \mathbf{1}_E$时，这就是@cor:fper-isoperimetric中的周长不等式。

有两个情形被排除，且理由充分。当$m = 1$时，环$[\![q]\!] - [\![p]\!]$对一切$p \ne q$都有质量$2$。沿通过$p$和$q$的直线方向的坐标，把填充切成薄片，可以看出它的质量至少为$|p - q|$。所以不存在由$\mathbf{M}(T)$所束缚的上界。

对实数重数，这个不等式同样不成立。设$S_r$为平面上半径为$r$的圆，且$T = \delta [\![S_r]\!]$。平面内唯一的填充是$\delta [\![D_r]\!]$，其$\mathbf{M}(R)^{1/2} = \sqrt{\pi \delta} \, r$，而$\mathbf{M}(T) = 2 \pi \delta r$。当$\delta \to 0$时，这个比值无界增长。在证明中，小的$P$不必为$0$。

## 弱收敛就是平坦收敛

对闭球$B \subset \mathbb{R}^n$和$K > 0$，设$\mathcal{I}_m(B, K)$是由所有维数为$m$、满足$\operatorname{supp} T \subset B$和$\mathbf{M}(T) + \mathbf{M}(\partial T) \le K$的整数流$T$组成的集合。当$m = 0$时，第二项为$0$。整数平坦范数$\mathbf{F}_{\mathbb{Z}}$就是@def:curr-flat-norm中的平坦范数。

::: theorem thm:fefl-totally-bounded (有限多个电流就够了) {lean="none: Mathlib has no currents"}
设 $0 \le m \le n$。对每个 $\delta > 0$，都存在有限多个整数流 $P_1, \dots, P_N$，使得每个 $T \in \mathcal{I}_m(B, K)$ 都有某个 $i$ 满足 $\mathbf{F}_{\mathbb{Z}}(T - P_i) \le \delta$。
:::

::: proof
由@thm:fefl-deformation，以及其后关于$m = n$和$m = 0$的说明，我们得到整数流 $T = P + \partial R + S$。因此 $\mathbf{F}_{\mathbb{Z}}(T - P) \le \mathbf{M}(R) + \mathbf{M}(S) \le c \, \varepsilon K$。选取$\varepsilon \le 1$足够小，使这个量至多为$\delta$。链$P = \sum_F p_F [\![F]\!]$只用到与半径为$B$加$2 \sqrt n$的球相交的面，这样的面只有有限多个。因为 $\sum_F |p_F| \, \varepsilon^m = \mathbf{M}(P) \le cK$，每个整数$p_F$只有有限多个取值。所以 $P$ 只有有限多个。
:::

证明需要整数。一个面乘以倍数$s [\![F]\!]$，其中$0 \le s \le 1$，就已经取无穷多个值。对实数重数，仍然存在有限的$\delta$-网，因为$p_F$落在一个有界区间内。

::: corollary cor:fefl-weak-flat (弱收敛与平坦收敛一致) {lean="none: Mathlib has no currents"}
设 $T_j \in \mathcal{I}_m(B, K)$，并设 $T$ 是支集在 $B$ 内的整数流。如果 $T_j \to T$ 弱收敛，那么 $\mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0$。
:::

::: proof
只需找到一个子列满足$\mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0$，因为我们可以对$(T_j)$的每个子列都这样做。对每个$\delta$，在围绕$P_i$的有限多个半径为$\delta$的球中，有一个球包含无穷多个$T_j$。对$k = 1, 2, \dots$取$\delta = 2^{-k}$，再用对角线法取子列。于是可以假设$\mathbf{F}_{\mathbb{Z}}(T_{j+1} - T_j) < 2^{2-j}$。那么
$$ T_{j+1} - T_j = A_j + \partial B_j , \qquad \sum_j \big( \mathbf{M}(A_j) + \mathbf{M}(B_j) \big) < \infty $$ {#eq:fefl-telescope}
其中 $A_j$ 和 $B_j$ 都是整数流。最近点映射$\mathbb{R}^n \to B$的利普希茨常数为$1$，并固定$B$中的点。它的像把$T_j$保持不动，且不增大质量。因此可以假设$A_j$和$B_j$的支集都包含在$B$中。

固定$k$，并令$A = \sum_{j \ge k} A_j$和$Q = \sum_{j \ge k} B_j$。这些级数按质量收敛，所以$A$和$Q$是可求长的。@eq:fefl-telescope 对$j \ge k$求和，在弱意义下收敛，并且给出$T - T_k = A + \partial Q$。于是$\partial A = \partial T - \partial T_k$和$\partial Q = T - T_k - A$可求长，所以$A$和$Q$是整数流。因此对$k \to \infty$有$\mathbf{F}_{\mathbb{Z}}(T - T_k) \le \sum_{j \ge k} (\mathbf{M}(A_j) + \mathbf{M}(B_j)) \to 0$。
:::

另一个方向无需任何上界，由@eq:curr-flat-bound即可。所以在集合$\mathcal{I}_m(B, K)$上，弱收敛就是某个距离的收敛。整数流的弱极限总是整数流吗？推论假设了这一点。接下来三节将证明它。

::: check chk:fefl-isoperimetric
1. 设$T$是$\mathbb{R}^3$中半径为$r$的圆。对平面圆盘$R$计算$\frac{\mathbf{M}(R)^{1/2}}{\mathbf{M}(T)}$。它依赖于$r$吗？
2. @thm:fefl-isoperimetric的证明在哪里用到了$\partial T = 0$？
3. 设$T_j$是单位圆，经向量$j e_1$平移得到。它有子列弱收敛吗？这些电流存在像@thm:fefl-totally-bounded中那样的$\delta$-网吗？
:::
