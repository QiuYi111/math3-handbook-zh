---
title: 双曲群的子群
---

本节中，对有限生成集$S$，$G$是$\delta$-双曲群，其词度量为$d(g, h) = |g^{-1}h|$。

## 有限子群

平面上的有限运动群会固定其轨道的最小圆盘的中心。在双曲空间中，这样的中心可能有很多个，但它们彼此接近。

::: lemma lem:hypg-quasi-centre (准中心)
设$X$是$\delta$-双曲的，并设$Y \subseteq X$有界且非空。设$r_Y$是所有满足以下条件的$r$的下确界：存在某个$x \in X$使$Y \subseteq B(x, r)$。对$\epsilon > 0$，集合$C_\epsilon(Y) = \{ x \in X : Y \subseteq B(x, r_Y + \epsilon) \}$非空，且其中任意两点的距离至多为$4\delta + 2\epsilon$。
:::

::: proof
设$x, x' \in C_\epsilon(Y)$，并设$m$是$[x, x']$的中点。设$y \in Y$。则$m$在距$[x, y]$或$[x', y]$中某个点$u$不超过$\delta$的地方，不妨认为该点是$[x, y]$。所以$d(x, u) \geq \frac12 d(x, x') - \delta$，并且
$$ d(m, y) \leq \delta + d(x, y) - d(x, u) \leq r_Y + \epsilon + 2\delta - \tfrac12 d(x, x') . $$
这对所有$y$成立，且没有半径小于$r_Y$的球能包含$Y$。所以$\epsilon + 2\delta - \frac12 d(x, x') \geq 0$。
:::

::: theorem thm:hypg-finite-subgroups (有限子群)
$G$的每个有限子群都共轭于球$B(4\delta + 1)$内的一个子群。所以$G$只有有限多个有限子群的共轭类。
:::

::: proof
设$H$为有限子群，设$\epsilon > 0$，并设$x$是凯莱图中的点，属于$C_\epsilon(H)$。对$h \in H$，有$hH = H$，所以$hx \in C_\epsilon(H)$也成立，并且$d(x, hx) \leq 4\delta + 2\epsilon$。设$g$为满足$d(g, x) \leq \frac12$的顶点。则$|g^{-1}hg| = d(g, hg) \leq 4\delta + 2\epsilon + 1$。长度都是整数，所以$\epsilon$足够小时，得到$|g^{-1}hg| \leq 4\delta + 1$。这对所有$h \in H$成立。该球是有限的，所以它只包含有限多个子群。
:::

对于自由群$\delta = 0$，$B(1)$只包含$\{ 1 \}$，不包含其他有限子群。所以自由群没有挠元素。

## 无穷阶元素

一条由长的测地线段组成的路径，只要不回头太多，就能稳步前进。

::: lemma lem:hypg-broken (折测地线)
设$X$是满足@eq:hypg-four-points的度量空间，且$\eta$在每个基点处成立。设$m \geq 0$，并设$x_0, \dots, x_n \in X$是满足$n \geq 1$的点，其中对$1 \leq i \leq n$有$d(x_{i-1}, x_i) > 2m + 2\eta$，对$1 \leq i < n$有$(x_{i-1} \mid x_{i+1})_{x_i} \leq m$。则
$$ d(x_0, x_n) \geq \sum_{i=1}^n d(x_{i-1}, x_i) - 2(n - 1)(m + \eta) > 0 . $$
:::

::: proof
我们用对$i$的归纳法证明：对$1 \leq i < n$，$(x_0 \mid x_{i+1})_{x_i} \leq m + \eta$成立。当$i = 1$时这是已知的。设它对$i - 1$成立。由于三角形两处的乘积相加等于它们之间的边的值，
$$ (x_0 \mid x_{i-1})_{x_i} = d(x_{i-1}, x_i) - (x_0 \mid x_i)_{x_{i-1}} > m + \eta . $$
由@eq:hypg-four-points$m \geq (x_{i-1} \mid x_{i+1})_{x_i} \geq \min\bigl( (x_{i-1} \mid x_0)_{x_i}, (x_0 \mid x_{i+1})_{x_i} \bigr) - \eta$可知。两个数中第一个大于$m + \eta$，因此第二个数至多为$m + \eta$。这是关于$i$的断言，它说明$d(x_0, x_{i+1}) \geq d(x_0, x_i) + d(x_i, x_{i+1}) - 2(m + \eta)$。对$i$求和得到结果。
:::

我们称$u \in G$为直的，当且仅当$|u| > 2(u \mid u^{-1})_1 + 6\delta$。对于点$x_i = u^i$，有$(u^{i-1} \mid u^{i+1})_{u^i} = (u^{-1} \mid u)_1$。由@prop:hypg-four-points可知，可在引理中取$\eta = 3\delta$。因此，一条直的$u$满足
$$ |u^n| \geq n \bigl( |u| - 2(u \mid u^{-1})_1 - 6\delta \bigr) \qquad \text{for } n \geq 1 , $$ {#eq:hypg-straight}
并且它有无限阶。

::: proposition prop:hypg-infinite-order (无穷阶元素)
设$G$是无限的，且是$\delta$-双曲的。则$G$中有一个直元素，也就是一个无限阶元素。
:::

::: proof
设 $\eta = 3\delta$，并设 $n \geq 1$ 为整数，满足 $n > 5\eta$。由于 $G$ 是无限的，而球是有限的，因此有某个元素的长度为 $2n$。把它写成测地词，令 $g^{-1}$ 为前半部分的值，$h$ 为后半部分的值。于是 $|g| = |h| = n$ 且 $|g^{-1}h| = 2n$，所以 $(g \mid h)_1 = 0$。本证明中的所有乘积都在 $1$ 处。

假设 $g$ 和 $h$ 不是直的。则 $(g \mid g^{-1}) \geq \frac n2 - \eta > \eta$，对 $h$ 也同样成立。由
$$ 0 = (g \mid h) \geq \min\bigl( (g \mid g^{-1}), (g^{-1} \mid h) \bigr) - \eta $$
我们得到$(g^{-1} \mid h) \leq \eta$，同样地，得到$(g \mid h^{-1}) \leq \eta$。我们证明$v = gh$是直线。首先，$|v| = d(g^{-1}, h) = 2n - 2(g^{-1} \mid h) \geq 2n - 2\eta$。接着，
$$ (v \mid g) = \tfrac12 \bigl( |v| + n - |h| \bigr) \geq n - \eta , \qquad (v^{-1} \mid h^{-1}) = \tfrac12 \bigl( |v| + n - |g| \bigr) \geq n - \eta . $$
由 $\eta \geq (g \mid h^{-1}) \geq \min( (g \mid v), (v \mid h^{-1}) ) - \eta$ 和 $n - \eta > 2\eta$ 得 $(v \mid h^{-1}) \leq 2\eta$。由 $2\eta \geq (v \mid h^{-1}) \geq \min( (v \mid v^{-1}), (v^{-1} \mid h^{-1}) ) - \eta$ 和 $n - \eta > 3\eta$ 得 $(v \mid v^{-1}) \leq 3\eta$。所以
$$ |v| \geq 2n - 2\eta > 8\eta \geq 2(v \mid v^{-1}) + 2\eta . $$
:::

第三章构造了一个由有限个生成元生成的无限群，其中每个元素都有有限阶。根据该命题，这样的群绝不是双曲群。

## 中心化子

对无穷阶的 $g \in G$，令
$$ E(g) = \{ x \in G : xg^mx^{-1} = g^n \text{ for some integers } m, n \neq 0 \} . $$
这是一个子群：如果$xg^mx^{-1} = g^n$和$yg^py^{-1} = g^q$，则$xyg^{mp}(xy)^{-1} = xg^{mq}x^{-1} = g^{nq}$。它包含$g$的中心化子群，元素$x$满足$xgx^{-1} = g$。

::: theorem thm:hypg-centralizer (双曲群中的中心化子)
设$G$为双曲群，$g \in G$为无穷阶元素。

1. 映射 $n \mapsto g^n$ 是准等距嵌入 $\mathbb{Z} \to G$。
2. $\langle g \rangle$在$E(g)$中具有有限指数，因此也在$g$的中心化子中。
3. 若 $xg^mx^{-1} = g^n$，其中 $x \in G$ 且 $m, n \neq 0$，则 $|m| = |n|$。
:::

::: proof
1. 我们有 $|g^n| \leq |n||g|$。若对某个 $p \geq 1$，$u = g^p$ 是直的，则由 @eq:hypg-straight 存在数 $\epsilon_0 > 0$ 满足 $|g^{pj}| \geq \epsilon_0 |j|$。对满足 $0 \leq i < p$ 的 $n = pj + i$，我们得到 $|g^n| \geq \epsilon_0|j| - p|g|$，这正是所要的。

假设对任何 $p \geq 1$，$g^p$ 都不是直的。设 $k$ 为 $B(8\delta)$ 的元素个数，设 $K$ 为 $|g^0|, |g^1|, \dots, |g^k|$ 中的最大值，设 $t$ 为满足 $K + 2\delta < t \leq K + 2\delta + 1$ 的整数。$g$ 的各次幂互不相同，所以对某个 $N \geq 1$，存在 $\ell = |g^N|$ 大于 $4K + 14\delta + 2$。设 $c \colon [0, \ell] \to \mathrm{Cay}(G, S)$ 为从 $1$ 到 $g^N$ 的测地线。

*$g^N$将测地线折叠。* 路径 $s \mapsto g^{-N}c(\ell - s)$ 是从 $1$ 到 $g^{-N}$ 的测地线。由于 $g^N$ 不直，$(g^N \mid g^{-N})_1 \geq \frac{\ell}{2} - 3\delta$。由 @lem:hypg-product 得
$$ d\bigl( g^Nc(s), c(\ell - s) \bigr) \leq 4\delta \qquad \text{for } 0 \leq s \leq \tfrac{\ell}{2} - 3\delta . $$

*$g^j$只将它移动少许。* 设 $0 \leq j \leq k$。测地线 $g^jc$ 从 $g^j$ 到 $g^{N+j}$。在四边形 $1, g^N, g^{N+j}, g^j$ 中，点 $c(t)$ 到另一边的距离不超过 $2\delta$。它不在两条短边上：短边上的点到 $1$ 或 $g^N$ 的距离都不超过 $|g^j| \leq K$，且 $K + 2\delta < t < \ell - K - 2\delta$。所以存在 $t'$，使 $d(c(t), g^jc(t')) \leq 2\delta$，且 $|t' - t| \leq K + 2\delta$。所以 $0 \leq t' \leq 2K + 4\delta + 1 \leq \frac{\ell}{2} - 3\delta$。现在应用 $g^N$，它与 $g^j$ 可交换，并对 $t$ 和 $t'$ 使用第一步的结论。这给出
$$ d\bigl( c(\ell - t), g^jc(\ell - t') \bigr) \leq 4\delta + 2\delta + 4\delta = 10\delta . $$
从$c(t)$到$c(\ell - t)$的距离是$\ell - 2t$，从$g^jc(t')$到$g^jc(\ell - t')$的距离是$\ell - 2t'$。这两者相差至多$12\delta$，所以$|t - t'| \leq 6\delta$和$d(c(t), g^jc(t)) \leq 8\delta$。

*矛盾。* 因为$t$是整数，所以$c(t)$是集合$v \in G$中的元素。这$k + 1$个不同的元素$v^{-1}g^jv$都属于$0 \leq j \leq k$，而$B(8\delta)$中仅有$k$个元素。

2. 由第1部分可知，映射$s \mapsto g^{\lfloor s \rfloor}$在$\mathbb{R}$上是拟测地线。设$R$是它对应的@thm:hypg-morse的数目。设$xg^mx^{-1} = g^n$，其中$m, n \neq 0$。对满足$0 \leq r < |m|$的$j = mi + r$，有$xg^{mi} = g^{ni}x$。因此$xg^j$与$g^{ni}$的距离不超过$T = |x| + |m||g|$。对$i \geq 1$，设$\sigma$是从$xg^{-i}$到$xg^i$的测地线，设$g^a$和$g^b$是$g$的幂，分别与它的两端相距不超过$T$。存在一点$u \in \sigma$与$x$相距不超过$R$，且$u$与四边形$xg^{-i}, xg^i, g^b, g^a$的另外三条边之一相距不超过$2\delta$。当$i$很大时，点$xg^{\pm i}$离$x$很远，所以这条边是$[g^a, g^b]$。这条边上的每一点都与$g$的某个幂相距不超过$R$。所以$d(x, \langle g \rangle) \leq 2R + 2\delta$。于是$E(g)$中每个陪集$\langle g \rangle x$都与有限球$B(2R + 2\delta)$相交，而陪集只有有限多个。

3. 群$E(g)$作用在它里面陪集$y\langle g \rangle$构成的有限集上。其核是$\langle g \rangle$中指数有限的的正规子群。因此它是某个$p \geq 1$的$\langle g^p \rangle$。对$x \in E(g)$，元素$xg^px^{-1}$也生成它，所以它是$g^p$或$g^{-p}$。因此$g^{np} = xg^{mp}x^{-1} = g^{\pm mp}$，从而$n = \pm m$。
:::

::: corollary cor:hypg-no-plane (没有平面)
一个双曲群没有同构于$\mathbb{Z}^2$的子群。
:::

::: proof
设$g \neq 1$属于一个同构于$\mathbb{Z}^2$的子群。该子群包含在$g$的中心化子中，且$\langle g \rangle$在其中的指数为无穷大。这与定理的第2部分矛盾。
:::

::: example ex:hypg-not-hyperbolic (两个非双曲群)
1. 在海森堡群 $H(\mathbb{Z})$ 中，元素 $x$ 和 $z$ 生成一个同构于 $\mathbb{Z}^2$ 的子群。所以 $H(\mathbb{Z})$ 不是双曲的。另一个理由来自定理的第1部分，因为 $|z^k| \leq 4\sqrt{k} + 4$（@prop:wmet-heisenberg-centre）。
2. 在 $BS(1, 2)$ 中，有 $tat^{-1} = a^2$，且 $a$ 具有无限阶（@prop:wmet-bs-normal）。由定理的第3部分，$BS(1, 2)$ 不是双曲群的子群。但它没有同构于 $\mathbb{Z}^2$ 的子群（@chk:hypg-subgroups）。
:::

::: check chk:hypg-subgroups
1. 证明：自由群中的每个元素 $u \neq 1$ 对某组基都是直的，且 $\delta = 0$。把它的约化词写成 $xvx^{-1}$，其中 $x$ 尽可能长。
2. 求 $E(g)$ 在 $g = a^2$ 中于 $F(a, b)$ 的值。
3. 何时映射 $u \mapsto 2^ku + d$ 与 $u \mapsto 2^lu + e$ 可交换？证明 $BS(1, 2)$ 没有同构于 $\mathbb{Z}^2$ 的子群。
:::
