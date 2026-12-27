---
title: Riemann–Hurwitz 公式
---

一个具有$n$片的覆叠映射会将欧拉示性数乘以$n$（@prop:cell-covering-euler）。一个分支覆叠也是如此，只是每个分支点$p$会从纤维中移除$e_p - 1$个点。本节将这一计数转化为亏格的公式。

## 公式

::: theorem thm:brc-riemann-hurwitz (黎曼-赫尔维茨) {lean="none: Mathlib has no genus or Euler characteristic of a surface and no degree of a holomorphic map"}
设$f \colon X \to Y$是度数为$n$的分支覆盖，其中$X$的亏格为$g$，$Y$的亏格为$h$。则**黎曼-赫尔维茨公式**
$$ 2g - 2 = n (2h - 2) + \sum_{p \in X} (e_p - 1) $$ {#eq:brc-riemann-hurwitz}
成立。总和是有限的，因为只有分叉点有贡献。
:::

::: proof
证明分为三个步骤。

1. 将$Y$三角化，使得分支点为顶点，且每个三角形都很小。
2. 将每个三角形提升到$n$个$X$的三角形。
3. 数一数$X$中的格子。

设$B$为分支点集。对每个$b \in B$，选取一个圆盘$D_b$，如@eq:brc-over-disc所示，且这些圆盘两两不相交。

*$Y$的三角剖分。* 由@prop:rsurf-orientable知，$Y$是紧致光滑曲面，因此有有限三角剖分（@thm:pou-triangulation）。若$b \in B$位于某个三角形内部，则将它和三个顶点连接，把这个三角形分成三个小三角形。若$b$位于某条边内部，则将它和这条边上两个三角形的对顶点连接。经过这些步骤，$B$的每一点都是顶点。重心剖分保持顶点不变，并把单纯形变小（@lem:exc-diameter）。$Y$有开覆盖，覆盖的集合为$Y \setminus B$及圆盘$D_b$（@thm:cpt-lebesgue-number）；由覆盖的Lebesgue数可知，经过足够多次剖分后，每个闭三角形都包含在其中一个集合中。闭三角形与$B$只在顶点处相交。所以，含顶点$b \in B$的闭三角形包含在$D_b$中，其余的闭三角形包含在$Y \setminus B$中。

*提升单纯形。* 设$T$为闭三角形或闭边，没有任何顶点在$B$中。它单连通，且包含在$Y \setminus B$中，因此由@prop:brc-covering-off-branch和@cor:covr-simply-connected-lift知，$T$的包含映射有$n$个到$X$的提升，每个提升都通过$T$中某一点上方的一个点。一个提升在紧集$T$上连续且单射，所以它是到其像的同胚。现在设$T$有顶点$b \in B$。集合$T \setminus \{ b \}$单连通，且包含在$D_b \setminus \{ b \}$中。由@eq:brc-over-disc知，$f^{-1}(D_b \setminus \{ b \})$是穿孔圆盘$U_i \setminus \{ p_i \}$的并，在每个穿孔圆盘上，$f$是覆盖映射$z_i \mapsto z_i^{k_i}$。所以$T \setminus \{ b \}$有$k_i$个提升映入$U_i$，共有$n$个提升。由$b \mapsto p_i$知，每个提升都可连续延拓到$T$，因为当$w$时，$|z_i| = |w|^{1/k_i}$趋于$0$。每个提升仍是单射（@fig:brc-lifted-triangulation）。

计数。被提升的顶点、开边和开三角形是$X$的一个有限的CW结构的胞，其中被提升的闭合三角形是闭合$2$-胞。设$Y$有$V$个顶点、$E$条边和$F$个三角形。每条开边和每个开三角形都有$n$个提升。位于$B$之外的顶点有$n$个点在它上面，而$b \in B$有
$$ |f^{-1}(b)| = n - \sum_{p \in f^{-1}(b)} (e_p - 1) . $$
因此，由@thm:cell-euler-invariance得$\chi(X) = n V - n E + n F - \sum_{p} (e_p - 1) = n \chi(Y) - \sum_p (e_p - 1)$。代入@eq:rsurf-euler-genus中的$\chi = 2 - 2g$，即得@eq:brc-riemann-hurwitz。
:::

::: figure fig:brc-lifted-triangulation {fig=g6-brc-lifted-triangulation width=0.8}
右图是$Y$中的三角形绕分支点$b$，画成由六个三角形组成的六边形。左图是它在某个映射下的提升，这个映射在$b$上有$e_p = 2$：十二个三角形绕$p$，因为每个三角形有两个提升，而顶点$b$只有一个。
:::

由@prop:brc-monodromy-product的第1部分，分支点$b$的贡献是$n$减去其局部单值化置换的循环个数。Go 程序包`monodromy`实现了这一点。

::: algorithm alg:brc-genus (由单值性求亏格)
输入：次数$n$，$Y$的亏格$h$，以及分支覆盖在$b \in B$中各点的局部单值化$\sigma_b \in S_n$，使得$X$连通。

1. 对每个$b$，计算$\sigma_b$的循环个数$c(\sigma_b)$（包括不动点）。
2. 令$R = \sum_b (n - c(\sigma_b))$。
3. 如果$R$是奇数，停止：这些数据不是分支覆盖的数据。否则输出$g = 1 + n (h - 1) + R/2$。
:::

::: lean alg:brc-genus
:::

该算法不检验连通性。当$h = 0$时，各$\sigma_b$必须生成一个传递群：例如在$S_3$中取列表$(1 \, 2)$、$(1 \, 2)$，会得到$g = -1$。

```go file=examples/G6/monodromy/genus.go region=genus
// Genus returns the genus g of a branched covering of degree n of a surface
// of genus h with the local monodromies sigmas, by the Riemann-Hurwitz
// formula 2g - 2 = n(2h - 2) + R with R = sum of n - cycles(sigma).
func Genus(n, h int, sigmas [][]int) (int, error) {
    if n < 1 || h < 0 {
        return 0, fmt.Errorf("monodromy: degree %d and genus %d", n, h)
    }
    R := 0
    for _, s := range sigmas {
        if len(s) != n {
            return 0, fmt.Errorf("monodromy: %v is not in S_%d", s, n)
        }
        c, err := Cycles(s)
        if err != nil {
            return 0, err
        }
        R += n - c
    }
    if R%2 != 0 {
        return 0, fmt.Errorf("monodromy: R = %d is odd", R)
    }
    return 1 + n*(h-1) + R/2, nil
}
```

对于环面和$\wp$，@prop:brc-wp-degree给出$n = 2$、$h = 0$以及四个分支指数为$e = 2$的点。公式给出$2g - 2 = 2(-2) + 4 = 0$，所以$g = 1$，符合预期。对于$z \mapsto z^n$，公式给出$-2 = n(-2) + 2(n - 1)$。因为@eq:brc-riemann-hurwitz中的和不是负数，公式给出每个分支覆盖都有$g \ge h$。

## 超椭圆曲面

::: definition def:brc-hyperelliptic (超椭圆曲面) {lean="none: the definition uses the genus of a compact surface, which Mathlib does not have"}
亏格$g \ge 2$的紧黎曼面称为**超椭圆黎曼面**，如果它有次数为$2$、到$\mathbb{P}^1$的分支覆盖。
:::

设$h \in \mathbb{C}[x]$的次数为$N \ge 1$，有$N$个互异根，并令$m = \lceil N/2 \rceil$。设$X$为仿射曲线$y^2 = h(x)$，它与仿射曲线$v^2 = k(u)$（其中$k(u) = u^{2m} h(1/u)$）沿$x \ne 0$、$u \ne 0$通过$u = 1/x$和$v = y/x^m$粘合。这就是在$x^5 - 1$上对@eq:rsurf-second-chart所用的构造。

::: proposition prop:brc-hyperelliptic-genus ($y^2 = h(x)$的亏格), and Mathlib has neither"}
曲面$X$是紧致的；函数$x$是次数为$2$的分支覆盖$X \to \mathbb{P}^1$，有$2m$个分支点；$X$的亏格为$m - 1$。因此，当$N = 2g + 1$或$N = 2g + 2$且$g \ge 2$时，$X$是亏格为$g$的超椭圆曲面。
:::

::: proof
多项式$k$的根为$1/a$，其中$a \ne 0$遍历$h$的根；当$N$为奇数时，还有单根$0$。因此$k$的根互异，第二条仿射曲线光滑，且由第1.7节知$X$紧致。它连通，因为两条仿射曲线通过@prop:rsurf-hyperelliptic-chart相连，并且有重叠。在$x_0 \in \mathbb{C}$上，若$h(x_0) \ne 0$，则有两个点。由第2.1节的计算，在$h$的每个根上方有一点，且$e = 2$。若$N$为偶数，则$k(0)$是$h$的首项系数，所以$u = 0$给出两个点$v = \pm \sqrt{k(0)}$，没有分支。若$N$为奇数，则$u = 0$是$k$的单根，所以在$\infty$上方有一点，且$e = 2$。两种情况下，都有$2m$个分支指数为$e = 2$的分支点。于是@eq:brc-riemann-hurwitz给出$2g - 2 = 2(-2) + 2m$，所以$g = m - 1$。
:::

$y^2 = x^5 - 1$的曲面亏格为$2$。情形$N = 3$和$N = 4$给出亏格$1$；@thm:ell-differential-equation中的三次曲线$y^2 = 4x^3 - g_2 x - g_3$是其中一例。@fig:brc-hyperelliptic-cuts把两个剪开的球面粘合，得到同一曲面。每个超椭圆曲面都是由这种方程给出的曲面，但证明需要第2.6节存在定理的代数形式，这一点将在第8章证明。

::: figure fig:brc-hyperelliptic-cuts {fig=g6-brc-hyperelliptic-cuts width=0.85}
两张$\mathbb{P}^1$的副本，各自沿三条弧剪开。这些弧把$y^2 = x^5 - 1$的六个分支点两两相连，其中一条弧的端点是$\infty$。标有相同字母的边交叉粘合。结果是由三根管子连接的两个球面，是亏格为$2$的曲面。
:::

::: check chk:brc-riemann-hurwitz
1. 对$z \mapsto z^2 + 1/z^2$验证@eq:brc-riemann-hurwitz，其中分支点取为@chk:brc-degree的分支点。
2. 求表面$y^2 = x^7 - x$的亏格，以及其在$\infty$上的点数。
3. 一个亏格为$1$的曲面能否有分支覆盖，覆盖度为$3$，映射到亏格为$2$的曲面？
:::
