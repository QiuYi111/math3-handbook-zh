---
title: 解是有界的
---

## 每层高度上的卡西奥波利不等式

固定$q > n$。右边是$f - \operatorname{div} F$，其中$f \in L^{q/2}(U)$，$F \in L^q(U; \mathbb{R}^n)$。在有界$U$上，它属于$H^{-1}(U)$：对$F$用@prop:ewk-dual，对$f$用@lem:edg-volume。回顾@sec:emx-weak-solutions：$-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$在弱意义下表示
$$ \int_U A \nabla u \cdot \nabla v \, dx \le \int_U ( f v + F \cdot \nabla v ) \, dx \qquad \text{for all } v \in H_0^1(U) , \ v \ge 0 . $$ {#eq:edg-subsolution}
在球$B_R$上，我们用一个数来衡量数据：
$$ N_R = R^{\delta} \, \lVert F \rVert_{L^q(B_R)} + R^{2\delta} \, \lVert f \rVert_{L^{q/2}(B_R)} , \qquad \delta = 1 - \frac nq . $$ {#eq:edg-data}
$R$的幂次来自缩放。如果$u$在$B_R$中解方程，那么$\tilde u(x) = u(Rx)$在$B_1$中解一个方程，其中$\tilde f(x) = R^2 f(Rx)$，$\tilde F(x) = R F(Rx)$，且该数值不变。因此总可以取$R = 1$。对于同心的较小球，$N_r \le (r/R)^\delta N_R$。

::: lemma lem:edg-volume (带有体积的索伯列夫不等式)
设$1 \le s < \infty$，$\frac1s \ge \frac12 - \frac1n$。设$U$有界，$v \in H_0^1(U)$，$S = \{ v \ne 0 \}$。则
$$ \lVert v \rVert_{L^s(U)} \le C \, |S|^{\frac1s + \frac1n - \frac12} \, \lVert \nabla v \rVert , $$ {#eq:edg-volume}
其中$C$仅依赖于$n$和$s$。
:::

::: proof
先设$s \ge 2$，再设$\frac1p = \frac1s + \frac1n$。则$1 \le p \le 2$，$p < n$，$p^* = s$。由@thm:esm-sobolev得，把$v$以$0$延拓后，有$\lVert v \rVert_{L^s} \le C \lVert \nabla v \rVert_{L^p}$。由@lem:esb-truncation可知，在$S$外几乎处处有$\nabla v = 0$，因此由赫尔德不等式得$\lVert \nabla v \rVert_{L^p} \le |S|^{1/p - 1/2} \lVert \nabla v \rVert$。当$s < 2$时，用$\lVert v \rVert_{L^s} \le |S|^{1/s - 1/2} \lVert v \rVert$和$s = 2$的情形。
:::

$s = 2$的情形是@lem:emx-volume。定义在小集合上的函数，与它的梯度相比很小，这正是整个证明的关键。

::: lemma lem:edg-caccioppoli (高于某一水平集的 Caccioppoli 不等式)
设$u \in H^1(B_R)$在$B_R$中满足$-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$。存在常数$C_0$，它只依赖于$n$、$q$、$a_0$和$a_1$，具有如下性质：设$k \in \mathbb{R}$，$w = (u - k)_+$，且$\eta \in C_c^\infty(B_R)$，$0 \le \eta \le 1$。则
$$ \int_{B_R} |\nabla (\eta w)|^2 \, dx \le C_0 \int_{B_R} w^2 |\nabla \eta|^2 \, dx + C_0 \, R^{-2\delta} N_R^2 \, |S|^{1 - 2/q} , \qquad S = \{ \eta > 0 , \, u > k \} . $$ {#eq:edg-caccioppoli}
:::

::: proof
函数$v = \eta^2 w \ge 0$属于$H_0^1(B_R)$，并且在$\{ u > k \}$上几乎处处有$\nabla u = \nabla w$。把$v$代入@eq:edg-subsolution：
$$ a_0 \int \eta^2 |\nabla w|^2 \le 2 a_1 \int \eta w |\nabla w| |\nabla \eta| + \int_S |F| \big( \eta^2 |\nabla w| + 2 \eta w |\nabla \eta| \big) + \int |f| \, \eta w . $$
我们用左边的较小部分来估计每一项，并用允许的项进行估计。首先，
$$ 2 a_1 \eta w |\nabla w| |\nabla \eta| \le \frac{a_0}{8} \eta^2 |\nabla w|^2 + \frac{8 a_1^2}{a_0} w^2 |\nabla \eta|^2 , \qquad |F| \, \eta^2 |\nabla w| \le \frac{a_0}{8} \eta^2 |\nabla w|^2 + \frac{2}{a_0} |F|^2 , $$
且$2 |F| \eta w |\nabla \eta| \le |F|^2 + w^2 |\nabla \eta|^2$。由赫尔德不等式得$\int_S |F|^2 \le \lVert F \rVert_{L^q}^2 |S|^{1 - 2/q}$。对最后一项，用赫尔德不等式和@lem:edg-volume，其中$\frac1s = 1 - \frac2q$：
$$ \int |f| \, \eta w \le \lVert f \rVert_{L^{q/2}} \lVert \eta w \rVert_{L^s} \le C \lVert f \rVert_{L^{q/2}} |S|^{\frac12 + \frac1n - \frac2q} \lVert \nabla (\eta w) \rVert \le \frac{a_0}{8} \lVert \nabla (\eta w) \rVert^2 + C \lVert f \rVert_{L^{q/2}}^2 |S|^{1 + \frac2n - \frac4q} . $$
这里$\lVert \nabla(\eta w) \rVert^2 \le 2 \int \eta^2 |\nabla w|^2 + 2 \int w^2 |\nabla \eta|^2$。这些小部分相加得到$\frac{a_0}{2} \int \eta^2 |\nabla w|^2$，它是有限的，可以移到左边。$|S|$的幂次为$|S|^{1 - 2/q} \, |S|^{2\delta/n} \le C |S|^{1 - 2/q} R^{2\delta}$，因为$S \subset B_R$。两个数据项现在都不超过$C R^{-2\delta} N_R^2 |S|^{1 - 2/q}$。
:::

从这里开始，我们不再考虑方程本身。如果对所有$k \ge 0$和所有如前所述的$\eta$，都有下面这些不等式，我们就说$w \in H^1(B_R)$在$B_R$中以满足$N \ge 0$的数满足*水平不等式*：
$$ \int_{B_R} |\nabla (\eta (w - k)_+)|^2 \, dx \le C_0 \int_{B_R} (w - k)_+^2 |\nabla \eta|^2 \, dx + C_0 \, R^{-2\delta} N^2 \, |\{ \eta > 0 , \, w > k \}|^{1 - 2/q} . $$ {#eq:edg-levels}
由@lem:edg-caccioppoli，子解$u$具有这一性质，且$N = N_R$；对每个常数$c$，$u - c$也具有这一性质。之所以单独命名，是因为在边界处，@sec:edg-boundary要对一个不满足任何方程的函数使用同样的不等式。

## 两种幂次之间的较量

证明的每一步都把后一个数用前一个数的幂次来界定，这个幂次大于$1$，并乘以一个不断增大的因子。只要起始值足够小，幂次就会占上风。

::: lemma lem:edg-fast-convergence (快速收敛)
设$K > 0$，$b > 1$，$\beta > 0$，且$y_j \ge 0$对所有$j \ge 0$满足$y_{j+1} \le K b^j y_j^{1 + \beta}$。如果
$$ y_0 \le K^{-1/\beta} \, b^{-1/\beta^2} , $$ {#eq:edg-threshold}
那么对所有$j$有$y_j \le b^{-j/\beta} y_0$，因此$y_j \to 0$。
:::

这个证明是一个归纳证明，@exr:edg-sequence-proof要求给出这个证明。

::: example ex:edg-sequence (临界值)
设 $y_{j+1} = 2 \cdot 2^j \, y_j^2$。这里 $K = b = 2$ 和 $\beta = 1$，所以临界值为 $\frac14$。令 $y_j = \frac14 2^{-j} z_j$。于是 $z_{j+1} = z_j^2$。对于 $y_0 = \frac14$，有 $y_j = \frac14 2^{-j}$。对于 $y_0 < \frac14$，序列趋于 $0$，而且快得多；对于 $y_0 > \frac14$，它趋于 $\infty$（@fig:edg-sequence）。所以引理在这一点是尖锐的。
:::

::: figure fig:edg-sequence {fig=n11-edg-sequence width=0.7}
对于 $y_0 = 0.24$、$0.25$ 和 $0.26$，@ex:edg-sequence 的序列。纵轴采用对数刻度。
:::

## 估计

这个证明在高度递增、球半径递减的球中截断 $u$（@fig:edg-levels）。

::: theorem thm:edg-bounded (局部界)
设 $u \in H^1(B_R)$ 在 $B_R$ 中满足 $-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$。那么
$$ \sup_{B_{R/2}} u \le C \big( m_2(u_+, B_R) + N_R \big) , $$ {#eq:edg-bounded}
其中$C$仅依赖于$n$、$q$、$a_0$和$a_1$。若$u$是$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$的弱解，则$|u|$与$m_2(u, B_R)$具有相同的上界。该证明仅使用了@eq:edg-levels，因此该上界对每个满足水平不等式的$w$成立，其中$N$代替$N_R$。
:::

::: figure fig:edg-levels {fig=n11-edg-levels width=0.8}
函数 $u$ 在区间上迭代的最初几步。球 $B_{r_j}$ 的半径每次缩小一半，高度 $k_j$ 升到 $k$。阴影部分位于图像下方、在 $B_{r_1}$ 中 $k_1$ 的上方。取极限时什么也不剩。
:::

::: proof
*思路。* 在高度 $k_j$ 升到 $k$ 处截断 $u$，所用的球从 $B_1$ 缩小到 $B_{1/2}$。设 $y_j$ 为 $k_j$ 以上的平方积分。Caccioppoli 不等式用 $y_j$ 控制第 $j + 1$ 步的能量，而 @lem:edg-volume 给出体积的一个幂，它仍然不超过 $y_j$ 的一个幂。所以 $y_{j+1}$ 被 $1$ 以上 $y_j$ 的一个幂所界。

设 $R = 1$。对 $k > 0$ 和 $j \ge 0$，令
$$ k_j = k (1 - 2^{-j}) , \qquad r_j = \tfrac12 + 2^{-j-1} , \qquad w_j = (u - k_j)_+ , \qquad y_j = \frac{1}{k^2} \int_{B_{r_j}} w_j^2 \, dx . $$
设 $\eta_j \in C_c^\infty(B_{r_j})$，满足 $0 \le \eta_j \le 1$、$|\nabla \eta_j| \le C 2^j$，且 $\eta_j = 1$ 在 $B_{r_{j+1}}$ 上。令 $S_j = \{ x \in B_{r_j} : u > k_{j+1} \}$。在 $S_j$ 上有 $w_j > k_{j+1} - k_j = 2^{-j-1} k$，因此
$$ |S_j| \le \frac{4^{j+1}}{k^2} \int_{B_{r_j}} w_j^2 \, dx = 4^{j+1} y_j . $$ {#eq:edg-chebyshev}
对于 $\eta_j w_{j+1}$，我们取 $s = 2$ 使用 @eq:edg-volume，然后使用 @eq:edg-levels，再利用 $w_{j+1} \le w_j$：
$$ k^2 y_{j+1} \le \lVert \eta_j w_{j+1} \rVert^2 \le C |S_j|^{2/n} \lVert \nabla (\eta_j w_{j+1}) \rVert^2 \le C |S_j|^{2/n} \big( 4^j k^2 y_j + N^2 |S_j|^{1 - 2/q} \big) . $$
设 $k \ge N$ 且 $k \ge \lVert u_+ \rVert_{L^2(B_1)}$。那么 $y_j \le y_0 \le 1$。两边除以 $k^2$，再用 @eq:edg-chebyshev。对只依赖于 $n$ 的数 $b$，
$$ y_{j+1} \le C b^j \big( y_j^{1 + 2/n} + y_j^{1 + 2/n - 2/q} \big) \le 2 C b^j \, y_j^{1 + \beta} , \qquad \beta = \frac2n - \frac2q > 0 . $$
设 $y_*$ 为 @eq:edg-threshold 中对 $2C$、$b$ 和 $\beta$ 的临界值，并令 $k = \max(1, y_*^{-1/2}) \big( \lVert u_+ \rVert_{L^2(B_1)} + N \big)$。如果 $k = 0$，那么 $u \le 0$。否则 $y_0 = k^{-2} \lVert u_+ \rVert_{L^2(B_1)}^2 \le y_*$，所以 $y_j \to 0$。因为对所有 $j$ 都有 $y_j \ge k^{-2} \int_{B_{1/2}} (u - k)_+^2$，所以 $u \le k$ 在 $B_{1/2}$ 中几乎处处成立。对于解，对 $u$ 和 $-u$ 分别应用这一结论。
:::

这就是**德吉奥尔吉迭代**。$q > n$ 进入的地方是 $\beta > 0$。@exr:edg-loglog 表明这个条件是尖锐的：当 $f \in L^{n/2}$ 时，解可以无界。

::: check chk:edg-bounded
1. 设 $f = 0$ 和 $F = 0$ 在 @thm:edg-bounded 中成立。如果把 $u$ 换成 $3u$，两边怎样变化？如果在 $B_{R/2}$ 上把它换成 $u(2x)$，又怎样变化？
2. 为什么只用一次 @prop:edq-caccioppoli 并借助 Sobolev 不等式不够？
3. $u$ 是 $B_R$ 中的子解，满足 $u \le 1$。假设在测度为 $\varepsilon |B_R|$ 的集合之外有 $u \le 0$。如果 $N_R = 0$，定理在 $B_{R/2}$ 中说明了什么？
4. 设 $n = 3$、$f = |x|^{-s}$ 和 $F = 0$。对哪些 $s$ 定理适用？
:::
