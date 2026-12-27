---
title: 希尔伯特合冲定理
---

## 极小分次分解

设$k$是域，$S = k[x_1, \dots, x_n]$，其中每个变量的次数为$1$。一个*分次*$S$-模是模$M = \bigoplus_{j \in \mathbb{Z}} M_j$，满足$x_iM_j \subseteq M_{j+1}$。分次模的同态保持次数。模$S(-a)$是$S$，其生成元在次数$a$处，因此$S(-a)_j = S_{j-a}$。设$\mathfrak{m} = (x_1, \dots, x_n)$，于是$k = S/\mathfrak{m}$。

::: definition def:exto-graded-resolution (分次自由分解) {lean="none: Mathlib has no graded free resolutions"}
分次模$M$的一个**分次自由分解**是由分次模同态构成的正合序列$F \to M$，其中每个$F_i$都是若干个$S(-a)$的直和。当对所有$i \geq 1$都有$d(F_i) \subseteq \mathfrak{m}F_{i-1}$时，它是*极小的*。
:::

设$M$是有限生成的分次模。若$M = \mathfrak{m}M$，则$M = 0$：$M$中次数最小的元素不可能在$\mathfrak{m}M$中。这是中山引理的分次形式。把它应用于$M/M'$，其中$M'$由齐次元生成，这些元的类构成$M/\mathfrak{m}M$的一组基。由此可知，这些元生成$M$。

::: proposition prop:exto-minimal-graded (极小分次分解与 Tor) {lean="none: the statement uses graded free resolutions, which Mathlib does not have"}
设$M$是有限生成的带$S$-模。

1. $M$具有一个极小的分次自由解析$F$，其具有有限生成的$F_i$。
2. 对于每个这样的$F$，$F_i$中直和项$S(-j)$的个数$\beta_{ij}$为
$$ \beta_{ij} = \dim_k \operatorname{Tor}_i^S(k, M)_j = \dim_k H_i(x_1, \dots, x_n; M)_j . $$ {#eq:exto-betti}
:::

::: proof
选取$M$中的齐次元$m_1, \dots, m_r$，使得它们的类构成$M/\mathfrak{m}M$的一组基。它们给出满射$F_0 = \bigoplus_l S(-\deg m_l) \to M$，该映射模$\mathfrak{m}$为同构。因此它的核包含于$\mathfrak{m}F_0$。核是分次的，并且是有限生成的，因为$S$是诺特环（@cor:noeth-polynomials）。对核重复此过程。

$k \otimes_S F$的微分是$0$，因此$\operatorname{Tor}_i^S(k, M) = k \otimes_S F_i$。它在次数$j$处有$\beta_{ij}$个基元。第二个等式是@cor:exto-koszul-tor，其中元素$e_i$的次数为$1$，因此所有同构都保持次数。
:::

$\beta_{ij}$ 是 $M$ 的*分次贝蒂数*。@eq:exto-betti 的右边在每一阶上只需线性代数，不必求分解。

::: algorithm alg:exto-betti (由 Koszul 同调得到的分次贝蒂数)
输入：一个素数$p$，一个理想$I$的若干齐次生成元，其中$S = \mathbb{F}_p[x_1, \dots, x_n]$；以及一个上界$D$。输出：对$j \leq D$，$S/I$的$\beta_{ij}$。

1. 对每个$d \leq D$，用高斯消元法约化单项式与次数为$d$的生成元的乘积。非主元的单项式构成$(S/I)_d$的一组基$B_d$。
2. 对$1 \leq i \leq j$，写出映射@eq:exto-koszul-d从$\Lambda^i(\mathbb{F}_p^n) \otimes (S/I)_{j-i}$到$\Lambda^{i-1}(\mathbb{F}_p^n) \otimes (S/I)_{j-i+1}$在基$e_S \otimes b$下的矩阵，并设$r_{ij}$为它的秩。
3. 用$r_{0j} = 0$返回$\beta_{ij} = \binom{n}{i}\,|B_{j-i}| - r_{ij} - r_{i+1,j}$。
:::

```go file=examples/A10/exto/betti.go region=betti
// Betti returns the numbers beta(i, j) of the summands S(-j) in the terms
// i = 0, ..., n of the minimal graded resolution of S/I.
func (q Quotient) Betti(j int) []int {
    beta := make([]int, q.n+1)
    r := 0 // the rank of the map that starts at i
    for i := 0; i <= min(q.n, j); i++ {
        next := q.rank(i+1, j)
        beta[i] = binomial(q.n, i)*len(q.basis[j-i]) - r - next
        r = next
    }
    return beta
}
```

## 该定理

::: theorem thm:exto-hilbert-graded (分次合冲定理) {lean="none: the statement uses graded free resolutions, which Mathlib does not have"}
设$M$是$S = k[x_1, \dots, x_n]$上的有限生成分次模。$M$的每个极小分次自由分解$F$都满足：对$i > n$，$F_i = 0$。
:::

::: proof
Koszul 复形在次数$-i$处没有项，其中$i > n$。因此@eq:exto-betti给出：对所有$j$，$\beta_{ij} = 0$。
:::

对于没有分次的模，由@thm:exto-polynomial-ring存在长度至多为$n$的投射分解。为了得到有限秩的自由模，我们增加一个变量，把模分次化。

::: theorem thm:exto-hilbert (希尔伯特合冲定理) {lean="none: the proof needs Hilbert's syzygy theorem, which Mathlib does not have"}
设$N$是$S = k[x_1, \dots, x_n]$上的有限生成模。则有正合序列
$$ 0 \to F_n \to \cdots \to F_1 \to F_0 \to N \to 0 $$
其中$F_i$是有限生成自由$S$-模。这就是**希尔伯特合冲定理**。
:::

::: proof
*一个关于$T = S[t]$的分次模。* 写出$N = S^r/U$。对于$v \neq 0$∈$S^r$，令$\deg v$为其条目的最大次数，令$v^h = t^{\deg v}v(x_1/t, \dots, x_n/t) \in T^r$。$v^h$的条目是次数为$\deg v$的齐次元，且$t = 1$将$v$还原回来。设$0^h = 0$。令$U^h \subseteq T^r$由所有满足$v \in U$的$v^h$生成，并设$M = T^r/U^h$。这是一个有限生成的分次$T$-模。代入$t = 1$将$T^r$映射到$S^r$，并将$U^h$映射到$U$。

*乘以$t$在$M$上是单射。* 设$tw \in U^h$。不妨设$w \neq 0$是齐次的，次数为$e$。将$t = 1$代入$tw$。由此得$v = w(x_1, \dots, x_n, 1)$属于$U$。这里$v \neq 0$且$\deg v \leq e$，并且$w = t^{e - \deg v}v^h$。所以$w \in U^h$。

*$M/(t - 1)M \cong N$。* 将$w \in T^r$映到$v \in U$。模$(t - 1)T^r$，有$w \equiv v \equiv v^h$，因此$w \in U^h + (t - 1)T^r$。

*乘以$t - 1$在每个分次$T$-模上都是单射。* 若$m \neq 0$在最低次数处有非零分量$m_j \neq 0$，那么$(t - 1)m$有次数为$j$的分量$-m_j$。

*分解。* 设$F \to M$是$T$上的极小分次自由分解，且$s$为$t$或$t - 1$。乘以$s$在$F$和$M$上都是单射。$0 \to F \xrightarrow{s} F \to F/sF \to 0$的长正合序列表明：对$i > 0$和$H_0(F/sF) = M/sM$，有$H_i(F/sF) = 0$。因此$F/sF$是$M/sM$在$T/(s) \cong S$上的自由分解。

对$s = t$，这个分解是分次的，并且是极小的，因为$d$中各矩阵的元素都在$(x_1, \dots, x_n, t)$中。由@thm:exto-hilbert-graded，对所有$i > n$，$F_i/tF_i = 0$，因此$F_i = 0$。对$s = t - 1$，我们得到$N$的一个长度至多为$n$的自由分解。
:::

在@fig:exto-homogenize中，分解为$T(-2) \to T$，其矩阵为$(x - t)(x - 2t)$。

::: figure fig:exto-homogenize {fig=a10-exto-homogenize width=0.95}
对$n = 1$和$N = k[x]/((x - 1)(x - 2))$的证明。以这两点为顶点的锥是分次模$k[x, t]/((x - t)(x - 2t))$。直线$t = 1$给出$N$，直线$t = 0$给出$k[x]/(x^2)$。同一个分解适用于这三种情况。
:::

由 Quillen 和 Suslin 的定理，$S$上的每个有限生成投射模都是自由的。我们不需要这个定理。

## 用分解计数

设$M$是有限生成的分次模。$M$的*希尔伯特级数*是$\sum_j \dim_k(M_j)\,u^j$。对$S(-a)$，它是$u^a/(1 - u)^n$。正合序列给出交错和（每个次数上见@prop:chcx-euler），所以
$$ \sum_j \dim_k(M_j)\,u^j = \frac{\sum_{i,j} (-1)^i\beta_{ij}u^j}{(1 - u)^n} . $$ {#eq:exto-hilbert-series}

::: example ex:exto-cubic (扭曲三次曲线)
设$S = k[x, y, z, w]$，并设$I$由下列元素生成：
$$ q_1 = xz - y^2, \qquad q_2 = xw - yz, \qquad q_3 = yw - z^2 . $$
我们断言$S/I$的极小分次自由分解是
$$ 0 \to S(-3)^2 \xrightarrow{\begin{pmatrix} z & w \\ -y & -z \\ x & y \end{pmatrix}} S(-2)^3 \xrightarrow{(q_1\ q_2\ q_3)} S . $$ {#eq:exto-cubic}

*它是一个复形。* 我们计算$zq_1 - yq_2 + xq_3 = 0$和$wq_1 - zq_2 + yq_3 = 0$。第一个矩阵的$2 \times 2$阶子式是$\pm q_1, \pm q_2, \pm q_3$。它们都不为$0$，因此这个映射是单射。

*$S/I$的大小。* 模$I$，我们可以把$y^2$替换为$xz$，把$yz$替换为$xw$，把$z^2$替换为$yw$。每一步都在$y$和$z$中降低次数。因此单项式$x^aw^b$、$x^ayw^b$和$x^azw^b$张成$S/I$，其中次数为$j$的有$(j + 1) + j + j = 3j + 1$个。由$x, y, z, w \mapsto s^3, s^2t, st^2, t^3$给出的同态$S \to k[s, t]$，在$I$上为$0$。在次数$j$处，它的像以所有次数为$3j$的$3j + 1$单项式为基。所以$\dim (S/I)_j = 3j + 1$。

*中间的正合性。* $S/I$的希尔伯特级数是$\sum_j (3j + 1)u^j = (1 + 2u)/(1 - u)^2$。三个自由模的交错和是$(1 - 3u^2 + 2u^3)/(1 - u)^4$，这两者相同，因为$1 - 3u^2 + 2u^3 = (1 - u)^2(1 + 2u)$。所以中间的同调在每个次数上的维数都是$0$。所有矩阵的元素都在$\mathfrak{m}$中，所以这个分解是极小的。
:::

秩为$1, 3, 2$，如@fig:exto-cubic所示。

::: figure fig:exto-cubic {fig=a10-exto-cubic width=0.95}
扭三次曲线分解中的次数。左图：$S$、$S(-2)^3$和$S(-3)^2$的生成元及其各自次数。右图：$S/I$的维数$3j + 1$，作为自由模维数的交错和。
:::

::: check chk:exto-hilbert
1. 设$f \in S$是次数为$a > 0$的齐次多项式。求$S/(f)$的最小分次自由分解及其希尔伯特级数。
2. 求 $k$ 在 $k[x, y, z]$ 上的分次贝蒂数。
3. $\beta_{ij}$在@ex:exto-cubic中的$S/I$哪些不是$0$？
:::
