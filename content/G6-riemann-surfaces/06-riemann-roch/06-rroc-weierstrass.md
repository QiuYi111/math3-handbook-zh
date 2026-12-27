---
title: 韦伊斯特拉斯点
---

当$n$很大时，存在一个函数，其唯一的极点位于$p$，阶为$n$。当$n$较小时，某些阶会缺失。哪些阶缺失可能取决于$p$，这将挑出$X$上有限多个点。

## 空缺

::: definition def:rroc-gap (差距)
设 $p \in X$。若 $l(np) = l((n - 1)p)$，即不存在 $X$ 上的亚纯函数在 $p$ 处有恰好 $n$ 阶的极点而没有其他极点，则称整数 $n \geq 1$ 是 $p$ 处的一个 **魏尔斯特拉斯间隙**。在 $p$ 处，按递增顺序排列的间隙称为 $p$ 处的 **间隙序列**。
:::

::: lean def:rroc-gap
:::

在 $p$ 处分别有 $m$ 阶和 $n$ 阶极点的函数之积，有 $m + n$ 阶极点。所以不是间隙的数 $n \geq 0$ 对加法封闭。它们构成 $p$ 处的*极点阶半群*。在 $y^2 = x^5 - 1$ 上 $\infty$ 处，这个半群由 $2$ 和 $5$ 生成，它们是 $x$ 和 $y$ 的极点阶（@fig:rroc-semigroup）。

::: figure fig:rroc-semigroup {fig=g6-rroc-semigroup width=0.85}
$y^2 = x^5 - 1$ 上无其他极点的函数在 $\infty$ 处的极点阶。实心点是出现的阶，每种阶对应一个函数。两个空心点是间隙 $1$ 和 $3$。
:::

::: proposition prop:rroc-gaps (间隙与微分) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
设 $p \in X$。

1. 一个整数$n \geq 1$在$p$处是一个间隙，当且仅当在$X$上存在一个全纯微分，该微分在$p$处的阶为$n - 1$。
2. 在 $p$ 处恰好有 $g$ 个间隙，它们介于 $1$ 和 $2g - 1$ 之间。若 $g \geq 1$，则 $1$ 是间隙。
:::

::: proof
1. @eq:rroc-riemann-roch对于$np$与$(n - 1)p$的差值是
$$ \big( l(np) - l((n - 1)p) \big) + \big( l(K - (n - 1)p) - l(K - np) \big) = 1 . $$ {#eq:rroc-gap-step}
两个括号都是 $0$ 或 $1$。因此，当且仅当第二个括号为 $1$ 时，$n$ 是间隙。由 @eq:rroc-omega-dimension 可知，$\Omega((n - 1)p) \neq \Omega(np)$。由于 $n \geq 1$，属于第一个空间而不属于第二个空间的微分是全纯的，并且在 $p$ 处的阶为 $n - 1$。
2. 如同 @lem:rroc-products，$\Omega(X)$ 的非零元素在 $p$ 处恰好有 $\dim \Omega(X) = g$ 个不同的阶。每个阶至少为 $0$，至多为 $2g - 2$，因为一个非零全纯微分有 $2g - 2$ 个零点（计重数）。对于 $g \geq 1$，阶 $0$ 由 @prop:rroc-canonical 出现。
:::

例如，在 $y^2 = x^5 - 1$ 上的 $\infty$ 处，微分 $x \, dx/y$ 的阶为 $0$，而由 @ex:rroc-pairing，$dx/y$ 的阶为 $2$。这再次给出间隙 $1$ 和 $3$。

预期的间隙列表是 $1, 2, \dots, g$。

::: definition def:rroc-weierstrass-point (魏尔斯特拉斯点) {lean="none: the definition compares the gaps with the numbers 1 to g, where g is the genus, which Mathlib does not have"}
一个点$p \in X$是**魏尔斯特拉斯点**，如果它的缺项不是数字$1, 2, \dots, g$。
:::

::: definition def:rroc-weight (重量)
设 $n_1 < n_2 < \dots < n_g$ 是 $p$ 处的间隙。*$p$ 的权重*为
$$ w(p) = \sum_{i = 1}^{g} (n_i - i) = \sum_{i = 1}^{g} n_i - \frac{g(g + 1)}{2} . $$ {#eq:rroc-weight}
:::

::: lean def:rroc-weight
:::

由于 $n_i \geq i$、$w(p) \geq 0$，且 $w(p) > 0$ 当且仅当 $p$ 是魏尔斯特拉斯点。对于 $g = 0$，没有间隙；对于 $g = 1$，唯一的间隙是 $1$。因此，亏格为 $0$ 和 $1$ 的曲面没有魏尔斯特拉斯点。对于 $g \geq 2$，$p$ 是魏尔斯特拉斯点当且仅当 $l(gp) \geq 2$，即存在一个非常数函数，它在 $p$ 处有唯一的极点，阶数至多为 $g$。在其他每一点，@thm:hodg-functions-exist 的阶 $g + 1$ 都是最好的。

## 总权重

::: theorem thm:rroc-weierstrass-weight (魏尔斯特拉斯点的总权重) {lean="none: the proof uses the Riemann-Roch theorem and a Wronskian of holomorphic differentials, which Mathlib does not have"}
在亏格为 $g$ 的紧黎曼面 $X$ 上，只有有限多个点是魏尔斯特拉斯点，并且
$$ \sum_{p \in X} w(p) = g^3 - g . $$ {#eq:rroc-total-weight}
特别地，每个亏格为$g \geq 2$的曲面都有一个魏尔斯特拉斯点。
:::

::: proof
对于$g = 0$两边都是$0$。设$g \geq 1$，且设$\omega_1, \dots, \omega_g$是$\Omega(X)$的一个基。在坐标图$z$中，设$\omega_j = h_j \, dz$，且设
$$ W_z = \det \big( h_j^{(i - 1)} \big)_{1 \leq i, j \leq g} , $$ {#eq:rroc-wronskian}
$h_1, \dots, h_g$ 的朗斯基行列式，其中导数是对 $z$ 求的。它是坐标图定义域上的全纯函数。换另一组基，它会被乘以一个非零常数。

*第一步：$W_z$ 在 $p$ 处的阶为 $w(p)$。* 设 $z$ 以 $p$ 为中心。由 @prop:rroc-gaps，可选一组基，使得 $h_j$ 在 $p$ 处的阶为 $n_j - 1$，且以 $z^{n_j - 1}$ 开始。则
$$ h_j^{(i - 1)} = z^{n_j - i} \, e_{ij}(z) , \qquad e_{ij}(0) = (n_j - 1)(n_j - 2) \cdots (n_j - i + 1) , $$
其中 $e_{ij}$ 是全纯的。对于 $n_j < i$，乘积为 $0$，该命题只是说 $h_j^{(i - 1)}$ 是全纯的。从各行和各列提出 $z$ 的幂，得到
$$ W_z = z^{\sum n_j - \sum i} \det(e_{ij}(z)) = z^{w(p)} \det(e_{ij}(z)) . $$
数$e_{ij}(0)$是次数为$i - 1$、首项系数为$1$的多项式在$n_j$处的取值。通过行变换，$\det(e_{ij}(0))$是范德蒙德行列式$\prod_{j < k} (n_k - n_j)$，它不是$0$。因此，$W_z$在$p$处的阶为$w(p)$。特别地，$W_z$不是函数$0$，它的零点是图表中的韦伊尔斯特拉斯点。这些点没有极限点，而$X$是紧集，因此这样的点是有限个。

*第二步：坐标图的变换。* 设 $t$ 是另一张坐标图，设 $\omega_j = k_j \, dt$，并设 $t' = dt/dz$。则 $h_j = k_j \, t'$ 和 $\frac{d}{dz} = t' \, \frac{d}{dt}$。由归纳法
$$ h_j^{(i - 1)} = (t')^i \, \frac{d^{\,i - 1} k_j}{dt^{\,i - 1}} + (\text{terms with lower derivatives of } k_j) , $$
其中，低次项的系数不依赖于$j$。行变换可消除这些项。所以
$$ W_z = (t')^N \, W_t , \qquad N = 1 + 2 + \dots + g = \frac{g(g + 1)}{2} . $$ {#eq:rroc-wronskian-change}

*第三步：计数。* 设 $\omega_0$ 是 $X$ 上的非零亚纯微分，在坐标图 $z$ 中写作 $\omega_0 = h_0 \, dz$。在另一坐标图 $\omega_0 = k_0 \, dt$ 中写作 $h_0 = k_0 \, t'$。所以 $W_z/h_0^N = W_t/k_0^N$，这些商合起来定义 $X$ 上的一个亚纯函数，且不为 $0$。它的除子度为 $0$。结合第一步和 @thm:sdf-degree
$$ \sum_{p \in X} w(p) = N \sum_{p \in X} \operatorname{ord}_p \omega_0 = \frac{g(g + 1)}{2} \, (2g - 2) = g^3 - g . $$
对于$g \geq 2$这是正数，因此某些$w(p)$是正数。
:::

用第五章的语言，$W$是线丛$O(NK)$的一个全纯截面，其度为$N(2g - 2)$。

## 超椭圆曲面

::: proposition prop:rroc-genus-two (亏格 2) {lean="none: the proof uses the Riemann-Roch theorem and the hyperelliptic equation of a surface of genus 2, which Mathlib does not have"}
设 $X$ 是亏格为 $2$ 的紧黎曼面，$\omega_1, \omega_2$ 是 $\Omega(X)$ 的一组基。亚纯函数 $f = \omega_1/\omega_2$ 是度为 $2$ 的全纯映射 $X \to \mathbb{P}^1$。因此 $X$ 是超椭圆的。映射 $f$ 有六个分歧点。它们是 $X$ 的魏尔斯特拉斯点，每个点的间隙为 $1, 3$，权重为 $1$，并且 $f$ 在这六个点上取六个不同的值，这些值就是它的分支值。
:::

::: proof
设 $K = \operatorname{div} \omega_2$。由 @prop:rroc-canonical，$\omega_1$ 和 $\omega_2$ 没有公共零点。因此 $f$ 不是常数，并且在 $\omega_2$ 的每个零点 $p$ 处有 $\operatorname{ord}_p \omega_2$ 阶的极点。所以 $\deg f = \deg K = 2$。其余情形是下一个命题中 $g = 2$ 的情形。这些分支值互不相同，因为 $f$ 的每个纤维至多含有一个分歧点。
:::

@fig:rroc-genus-two 给出了映射 $f$ 和这六个点。

::: figure fig:rroc-genus-two {fig=g6-rroc-genus-two width=0.9}
从亏格为 $2$ 的曲面到 $\mathbb{P}^1$ 的映射 $f = \omega_1/\omega_2$。它把关于虚线轴旋转半周互换的点等同起来。轴上的六个不动点（上方）是 $f$ 的分歧点，它们就是魏尔斯特拉斯点。它们的像（下方）是六个分支值。
:::

::: proposition prop:rroc-hyperelliptic-weierstrass (超椭圆曲面的魏尔斯特拉斯点) {lean="none: 证明用到黎曼-罗赫定理，以及 y² = h(x 上的函数的一组基) with poles only at infinity, which Mathlib does not have"}
设 $f \colon X \to \mathbb{P}^1$ 是从亏格为 $g \geq 2$ 的曲面出发的度为 $2$ 的全纯映射。$X$ 的魏尔斯特拉斯点是 $f$ 的 $2g + 2$ 个分歧点。在每个分歧点处，间隙为 $1, 3, 5, \dots, 2g - 1$，权重为 $g(g - 1)/2$。
:::

::: proof
由黎曼-赫尔维茨公式，$2g - 2 = 2 \cdot (-2) + b$，其中 $b$ 是分歧点的个数，因为每个分歧点的重数为 $2$。所以 $b = 2g + 2$。设 $p$ 是其中一个分歧点。函数 $1/(f - f(p))$（若 $f(p) = \infty$，则为 $f$ 本身）只在 $p$ 处有极点，阶为 $2$。因此 $2$ 不是间隙，任何偶数也都不是间隙。由 @prop:rroc-gaps，$g$ 个间隙都在 $1$ 和 $2g - 1$ 之间的 $g$ 个奇数之中，所以它们就是所有这些奇数。权重为
$$ (1 + 3 + \dots + (2g - 1)) - \frac{g(g + 1)}{2} = g^2 - \frac{g(g + 1)}{2} = \frac{g(g - 1)}{2} . $$
这些分歧点的权重之和为 $(2g + 2) \, g(g - 1)/2 = g^3 - g$。这就是总权重，因此没有其他魏尔斯特拉斯点。
:::

所以在 $y^2 = x^5 - 1$ 上，魏尔斯特拉斯点是 $\infty$ 以及满足 $y = 0$ 的五个点。在其他每一点，间隙都是 $1, 2$，并且没有其他极点的非常数函数在该点的阶数至少为 $3$，正如第 4.7 节所预告的那样。

## 两条平面四次曲线

设 $C$ 是光滑平面四次曲线，因此 $g = 3$，总权重为 $24$。设 $p \in C$，选取坐标使得 $p$ 位于仿射部分 $Z \neq 0$ 内。由 @prop:rroc-plane-differentials，全纯微分是 $P \, dx/f_y$，其中 $\deg P \leq 1$。由于 $dx/f_y$ 在仿射部分无零点，$P \, dx/f_y$ 在 $p$ 处的阶等于 $P$ 在 $C$ 上 $p$ 处的阶。若 $P$ 是常数，或直线 $P = 0$ 不经过 $p$，则该阶为 $0$。若直线与 $C$ 交于 $p$ 但不相切，则阶为 $1$。对于切线，它等于接触阶 $m \geq 2$。因此，间隙和权重为
$$ 1, \ 2, \ m + 1 , \qquad w(p) = m - 2 . $$ {#eq:rroc-quartic-weight}
$C$ 的魏尔斯特拉斯点是它的*拐点*，即满足 $m \geq 3$ 的点。

::: example ex:rroc-fermat (费马四次曲线)
设 $C$ 是曲线 $x^4 + y^4 + z^4 = 0$。在 $C$ 上的点 $(0 : b : c)$ 处，切线为 $b^3 y + c^3 z = 0$。其上的点为 $(x : t c^3 : -t b^3)$，而在那里 $x^4 + y^4 + z^4 = x^4 + t^4 (c^{12} + b^{12}) = x^4$，因为 $c^4 = -b^4$。所以 $m = 4$，权重为 $2$。这样的点有四个，由对称性，还有一个坐标等于 $0$ 的 $12$ 个点。它们的权重之和为 $24$。所以费马四次曲线恰好有 $12$ 个魏尔斯特拉斯点，每个权重为 $2$。
:::

::: example ex:rroc-klein (克莱因四次曲线)
设 $C$ 是曲线 $x^3 y + y^3 z + z^3 x = 0$。在 $(0 : 1 : 0)$ 处，在坐标图 $y = 1$ 中有 $z = -x^3 + \cdots$，所以切线 $z = 0$ 满足 $m = 3$。由 @eq:brc-klein-maps 的对称性 $\beta$，三个坐标点是权重为 $1$ 的拐点。其余点的总权重为 $21$。

双全纯映射保持重量。由@prop:brc-klein-automorphisms可知，$C$有一个阶为$G$的$21$自同构群，它由阶为$7$的$\alpha$和阶为$3$的$\beta$生成，且满足$\beta \alpha \beta^{-1} = \alpha^4$。除单位元外，$\langle \alpha \rangle$中的元素只固定坐标点。由$\alpha^k \beta \alpha^{-k} = \alpha^{-3k} \beta$可知，其余$14$个元素分别与$\beta$或$\beta^{-1}$共轭，而这两者有相同的固定点。$\beta$在$C$上的固定点是满足$\lambda^2 + \lambda + 1 = 0$的$(1 : \lambda : \lambda^2)$。在该点处，方程的梯度为$(1 + 3 \lambda)(1, 1, 1)$，因此切线为$x + y + z = 0$。代入$z = -x - y$后，方程变为$-(x^2 + xy + y^2)^2 = 0$。因此这条直线在$m = 2$的两个固定点处都与$C$相切，这两个点都不是拐点。

因此，除单位元外，$G$中的任何元素都不固定坐标点之外的拐点，因为$G$把拐点映射为拐点。这些拐点组成若干轨道，每个轨道含$21$个重量相同的点。由于总重量为$21$，所以只有一个轨道，其重量为$1$。克莱因四次曲线恰好有$24$个魏尔斯特拉斯点，每个点的重量为$1$（@fig:rroc-flexes）。
:::

::: figure fig:rroc-flexes {fig=g6-rroc-flexes width=0.6}
平面$x + y + z = 1$上克莱因四次曲线的实点；作图时使旋转$\beta$对应三分之一圈的旋转。这些圆点是六个实拐点，由计算机根据二阶导数求出。其中三个是坐标点，并已画出切线。其余$18$个拐点不是实数。
:::

## 用计算机寻找空缺的方法

::: algorithm alg:rroc-semigroup (由极点阶数求空缺与重量)
输入：正整数$s_1, \dots, s_k$，其最大公约数为$1$，它们生成$p$处极点阶数的半群。

输出：$p$处的空缺以及$p$的重量。

1. 令$0$被到达。对于$n = 1, 2, \dots$，若对某个$s_i \leq n$有$n - s_i$被到达，则称$n$被到达；否则称$n$为空缺。
2. 当连续$\min_i s_i$个整数都被到达时停止。
3. 设$g$为空缺的个数。重量是这些空缺之和减去$g(g + 1)/2$。
:::

::: lean alg:rroc-semigroup
:::

第二步是正确的，因为每个更大的数都是某个连续整数加上$\min_i s_i$的倍数。对于$2$和$5$，输出是$1, 3$，重量为$1$。

::: algorithm alg:rroc-table (定理的表格)
输入：亏格$g \geq 0$和整数$N$。

输出：对$n = 0, 1, \dots, N$，$y^2 = h(x)$上$D = n \infty$的$l(D)$、$l(K - D)$和$\deg D + 1 - g$，其中$h$有不同的根，且$\deg h = 2g + 1$。

1. 求由$2$和$2g + 1$生成的半群的空缺，使用@alg:rroc-semigroup。
2. 对$m \geq 0$，设$l(m)$为从$0$到$m$之间不是空缺的整数个数。对$m < 0$，设$l(m) = 0$。
3. 对每个$n$，输出$l(n)$、$l(2g - 2 - n)$和$n + 1 - g$。
:::

::: lean alg:rroc-table
:::

第三步使用了$K = (2g - 2) \infty$，即$dx/y$的除子。对于$g = 0$，生成元是$2$和$1$，而$x$和$y$是$\mathbb{P}^1$上的函数，其极点阶数分别为上述两个阶数。Go 包`riemannroch`中的函数`Gaps`和`Table`实现了这一过程。

```go file=examples/G6/riemannroch/riemannroch.go region=gaps
// Gaps returns the gaps of the semigroup generated by the positive integers
// gens, whose greatest common divisor must be 1, in increasing order.
func Gaps(gens []int) []int {
    least := slices.Min(gens)
    reached := []bool{true}
    var gaps []int
    for n, run := 1, 1; run < least; n++ {
        ok := false
        for _, s := range gens {
            ok = ok || s <= n && reached[n-s]
        }
        reached = append(reached, ok)
        if ok {
            run++
        } else {
            run = 0
            gaps = append(gaps, n)
        }
    }
    return gaps
}

// Weight returns the sum of the gaps minus g(g+1)/2, where g is their number.
func Weight(gaps []int) int {
    w := 0
    for i, n := range gaps {
        w += n - (i + 1)
    }
    return w
}
```

::: check chk:rroc-weierstrass
1. 求极点阶数半群由$3$和$4$生成之点处的空缺和重量。这是哪个亏格的情形？
2. 证明：$n = 2g - 1$在$p$处为空缺，当且仅当$K \sim (2g - 2) p$。
3. $y^2 = x^7 - 1$有多少个魏尔斯特拉斯点，每个点的权重是多少？
:::
