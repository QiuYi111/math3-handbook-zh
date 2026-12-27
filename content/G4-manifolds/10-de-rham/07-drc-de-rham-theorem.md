---
title: 德拉姆定理
---

在环面上，闭的$1$形式$\omega$的类由两个数$\int_a \omega$和$\int_b \omega$确定（@prop:drc-torus）。回路$a$和$b$与任何形式都无关。它们是环面的两个独立回路，即不围成区域的闭曲线。德拉姆定理说，这在每个流形上都成立。德拉姆群与由回路构成的群对偶，而后者只依赖拓扑。

## 链上的积分

N2对奇异立方体和立方体链上的形式进行了积分（@def:singular-cube），并为它们证明了斯托克斯定理（@thm:stokes-cube）。同样的定义在流形$M$上仍然适用。流形$M$中的光滑奇异$k$维立方体是一个光滑映射$c \colon [0, 1]^k \to M$，而$k$维链是这种立方体的实系数形式和。一个$k$维形式在立方体上的积分是$\int_c \omega = \int_{[0,1]^k} c^*\omega$，边界$\partial c$是各面的交错和。由于$c^*$与$d$可交换，立方体的斯托克斯定理给出
$$ \int_c d\eta = \int_{\partial c} \eta $$ {#eq:drc-chain-stokes}
对于每个链 $c$ 在 $M$ 中。一个链 $z$ 是一个循环，当且仅当 $\partial z = 0$；是一个边界，当且仅当 $z = \partial c$。在立方理论中，还去除退化立方体，即那些不依赖于其任一变量的立方体。它们的积分是 $0$。

设$\omega$为闭合的，$z$为一个循环。由@eq:drc-chain-stokes、$\int_z (\omega + d\eta) = \int_z \omega + \int_{\partial z} \eta = \int_z \omega$和$\int_{z + \partial c} \omega = \int_z \omega + \int_c d\omega = \int_z \omega$可知，因此积分仅依赖于类$[\omega]$以及类$z$在光滑奇异同调$H_k(M; \mathbb{R})$中的情况，即循环对边界的等价类。积分$\int_z \omega$在循环上的值是$\omega$（@fig:drc-chains）的周期。

::: figure fig:drc-chains {fig=g4-drc-chains width=1.0}
torus 上的周期。（a）带有两个循环 $a$ 和 $b$，以及一个在两个方向各绕一圈的第三路径 $a + b$ 的 torus，所有路径均画在同调位置上。（b）角度的平方 $[0, 2\pi]^2$，其中路径为线段。对于闭合形式 $\omega = (2 + \cos\theta) \, d\theta - d\varphi$，其周期为 $4\pi$ 在 $a$ 上，$-2\pi$ 在 $b$ 上，且其和为 $2\pi$ 在 $a + b$ 上。
:::

## 德·拉姆映射

配对给出了de Rham映射
$$ I \colon H^k(M) \to \operatorname{Hom}\big( H_k(M; \mathbb{R}), \mathbb{R} \big), \qquad I[\omega](z) = \int_z \omega . $$ {#eq:drc-de-rham-map}
在$S^1$上，同调$H_1$由圆生成，且$I$是同构@eq:drc-circle。在$T^2$上，它由$a$和$b$生成，且$I$是@prop:drc-torus的同构。一般情形的证明使用了所有部分及其重叠都如同球体一样简单的覆盖。

::: definition def:drc-good-cover (好的封面)
流形$M$（维数为$n$）的一个**好覆盖**，是$M$的一个开覆盖$\{U_\alpha\}$，其中每个非空的有限交$U_{\alpha_1} \cap \dots \cap U_{\alpha_r}$都微分同胚于$\mathbb{R}^n$。
:::

::: lean def:drc-good-cover
:::

每个流形都有一个良覆盖。选择一个黎曼度量，并用小的测地凸球覆盖$M$。这样的球的交集仍然是测地凸的，且测地凸的开集同胚于$\mathbb{R}^n$[@bott1982, 定理5.1]。紧致流形具有有限良覆盖。圆周可以用三个弧构成良覆盖，但不能用两个弧，因为两个弧的交集由两部分组成。

::: theorem thm:drc-de-rham (德拉姆定理) {lean="none: Mathlib has no de Rham cohomology"}
对于每个流形$M$和每个$k$，德拉姆映射@eq:drc-de-rham-map是同构。它将楔积@eq:drc-wedge映射到奇异上同调的杯积。
:::

这是**de Rham定理**。我们不证明它[@lee2013, 第18章]。其思想是按一个良覆盖中开集的个数进行归纳。左右两边都有Mayer-Vietoris序列，且$I$在两个序列之间在符号上成立。左右两边在度$0$和$0$上对于$\mathbb{R}^n$都是$\mathbb{R}$，左边由@thm:drc-poincare-lemma保证，右边由锥构造保证。同调代数中的五项引理将同构从$U$、$V$和$U \cap V$移动到$U \cup V$。

相同的 Mayer-Vietoris 归纳法可证明该定理的一部分。如果$M$具有有限好的覆盖，则每个$H^k(M)$具有有限维，因为@eq:drc-mayer-vietoris给出$\dim H^k(U \cup V) \le \dim H^k(U) + \dim H^k(V) + \dim H^{k-1}(U \cap V)$。因此紧致流形具有有限的 betti 数。奇异同调以连续映射定义，并且对同胚空间相同。所以由@thm:drc-de-rham可知，紧致流形的 betti 数是拓扑不变量：同胚的流形具有相同的 betti 数，即使其光滑结构不同。

## 庞加莱对偶

@fig:drc-betti-table中的贝蒂数对于可定向流形是对称的：$1, 0, 1$对应于$S^2$，$1, 2, 1$对应于$T^2$，$1, 0, 0, 1$对应于$SO(3)$。楔积解释了这一点。

::: proposition prop:drc-poincare-duality (庞加莱对偶) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$M$为一个无边界的紧致连通定向流形，其维数为$n$。则该配对
$$ H^k(M) \times H^{n-k}(M) \to \mathbb{R}, \qquad \big( [\omega], [\eta] \big) \mapsto \int_M \omega \wedge \eta $$ {#eq:drc-poincare-pairing}
是良定义且非退化的。因此，对每个$k$，有$b_k(M) = b_{n-k}(M)$。
:::

这个配对由@eq:drc-wedge和@prop:stk-exact-zero良好定义。其非退化性是**庞加莱对偶**，我们不证明[@bott1982, 第5节]。证明使用良好的覆盖上的Mayer-Vietoris方法，如同@thm:drc-de-rham，在开集上使用具有紧支撑的微分形式。在$S^2$上，常数$1$与面积形式配对。在$T^2$、$\int_{T^2} d\theta \wedge d\varphi = 4\pi^2$上，虽然$d\theta \wedge d\theta = 0$，因此$[d\theta]$与$[d\varphi]$配对。对于$\mathbb{R}P^2$，对偶失效，因为$b_0 = 1$和$b_2 = 0$。需要定向。

若$n$为奇数，则@eq:drc-euler-characteristic的第$(-1)^k b_k$和第$(-1)^{n-k} b_{n-k}$项相消，因此对每个奇维紧致定向流形有$\chi(M) = 0$。对于$\mathbb{R}P^3$和$T^3$，这与上述数值一致。

## 电脑计算贝蒂数

德拉姆定理也提供了一种有限的方法来求得贝蒂数。设$M$是三角剖分的，如同G3的表面一样。单纯链的基由单纯形构成，边界映射是整数矩阵。其在$\mathbb{R}$上的同调等于奇异同调@hatcher2002，定理2.27。因此，$b_k(M)$是度数为$k$的循环模边界的维数，该维数由秩和零度给出。

::: algorithm alg:drc-betti (从边界矩阵求贝蒂数)
一个有限单纯复形的维数为$d$的上单纯形；一个域，即有理数或模$2$的整数。

1. 列出所有单纯形的面，并按每个$k$对$k$-单纯形进行排序。设$n_k$为其数量。
2. 对于$1 \le k \le d$，构建边界矩阵$\partial_k$，在不包含顶点$v_i$的面的行中，填入元素$(-1)^i$。
3. 用高斯消元法在域上计算$r_k = \operatorname{rank} \partial_k$，使用$r_0 = r_{d+1} = 0$。

$b_k = n_k - r_k - r_{k+1}$等于$0 \le k \le d$。
:::

```go file=examples/G4/cohomology/cohomology.go region=betti
// Boundary is the matrix of the boundary map from the k-chains to the (k-1)-chains, for k >= 1. The column of the
// k-simplex [v0, ..., vk] has the entry (-1)^i in the row of the face without vi, and 0 elsewhere.
func (c Complex) Boundary(k int) [][]int {
    row := map[string]int{}
    for i, f := range c.Faces[k-1] {
        row[key(f)] = i
    }
    m := make([][]int, len(c.Faces[k-1]))
    for i := range m {
        m[i] = make([]int, len(c.Faces[k]))
    }
    for j, s := range c.Faces[k] {
        for i := range s {
            face := append(append(Simplex(nil), s[:i]...), s[i+1:]...)
            m[row[key(face)]][j] = 1 - 2*(i%2)
        }
    }
    return m
}

// Betti returns b_0, ..., b_d over the field of the rank function: b_k = n_k - r_k - r_(k+1), where n_k is the
// number of k-simplices, r_k is the rank of the boundary matrix of degree k, and r_0 = r_(d+1) = 0.
func (c Complex) Betti(rank func([][]int) int) []int {
    d := len(c.Faces) - 1
    r := make([]int, d+2)
    for k := 1; k <= d; k++ {
        r[k] = rank(c.Boundary(k))
    }
    b := make([]int, d+1)
    for k := 0; k <= d; k++ {
        b[k] = len(c.Faces[k]) - r[k] - r[k+1]
    }
    return b
}
```

秩与零度的公式是：循环的维数为$n_k - r_k$，边界的空间维数为$r_{k+1}$。在$\mathbb{Q}$上，四面体的测试结果为$1, 0, 1$，带$9$个顶点的环面的结果为$1, 2, 1$，带$16$个顶点的克莱因瓶的结果为$1, 1, 0$，带$6$个顶点的$\mathbb{R}P^2$的结果为$1, 0, 0$。这些是德拉姆贝蒂数。在整数模$2$下，后两个数值变为$1, 2, 1$和$1, 1, 1$。非定向曲面的边界矩阵在模$2$下有项相互抵消，秩下降。德拉姆上同调在$\mathbb{R}$上成立，因此无法察觉这种差异。

::: check chk:drc-de-rham-theorem
1. 求$\omega = (2 + \cos\theta) \, d\theta - d\varphi$在@fig:drc-chains上、$a$、$b$和$a + b$的周期。
2. 为什么$S^2$的封面不能被两个集合$S^2 \setminus \{N\}$和$S^2 \setminus \{S\}$良好覆盖？
3. 一个维度为$4$的紧致连通定向流形具有$b_1 = 0$和$b_2 = 5$。求$b_3$、$b_4$和$\chi$。
:::
