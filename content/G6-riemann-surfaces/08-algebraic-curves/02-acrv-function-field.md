---
title: 函数域
---

## 函数域

::: definition def:acrv-function-field (函数域)
设$X$为一个紧致黎曼面。黎曼面$X$的**函数域**$\mathcal{M}(X)$是$X$上所有亚纯函数构成的集合，并带有函数的加法和乘法运算。
:::

::: lean def:acrv-function-field
:::

这是一个域。如果$f \neq 0$，则$f$的零点被@prop:rsurf-identity孤立，所以$1/f$是亚纯函数。常数构成$\mathcal{M}(X)$的一个子域$\mathbb{C}$。由@prop:rsurf-sphere-functions可知，$\mathcal{M}(\mathbb{P}^1) = \mathbb{C}(z)$是$\mathbb{C}[z]$的分式域（@def:idom-field-of-fractions）。

设$f \in \mathcal{M}(X)$不是常数。它在$\mathbb{C}$（@prop:rsurf-onto）中取遍所有值，因此对每个非零多项式$q$都有$q(f) \neq 0$。所以$r \mapsto r(f)$是从$\mathbb{C}(t)$到$\mathcal{M}(X)$的单射同态。它的像是$f$的有理式构成的域$\mathbb{C}(f)$。我们将$\mathcal{M}(X)$与$\mathbb{C}(f)$比较。

函数$f$是一个全纯映射$X \to \mathbb{P}^1$，其次数为某个$n$。除有限多个纤维外，每个纤维有$n$个不同的点（@thm:brc-degree）。另一个函数$h$在这样的纤维上取$n$个值。这些值的顺序并不确定，但它们的对称函数是确定的（@fig:acrv-fibre）。

::: figure fig:acrv-fibre {fig=g6-acrv-fibre width=0.72}
一个次数为$3$的函数$f$。在上方曲面上标出了三个点$p_1, p_2, p_3$对应$t$，每个点都有一个值$h$。这三个值的和及其他对称函数仅依赖于$t$。在分支点$t_0$处，两个分支相接。
:::

::: lemma lem:acrv-symmetric (纤维的对称函数) {lean="none: the proof uses the fibres of a holomorphic map of degree n, and Mathlib has no degree of such a map"}
设$X$为一个紧致黎曼面，设$f \in \mathcal{M}(X)$的次数为$n \geq 1$，并设$h \in \mathcal{M}(X)$。对有限集之外的$t \in \mathbb{C}$，令$c_j(t)$为$f^{-1}(t)$中各点处的值$h(p_1), \dots, h(p_n)$的第$j$个初等对称函数。

1. 每一个$c_j$都是$t$的有理函数，且在$\mathcal{M}(X)$中
$$ h^n - c_1(f) \, h^{n - 1} + c_2(f) \, h^{n - 2} - \dots + (-1)^n c_n(f) = 0 . $$ {#eq:acrv-characteristic}
2. 若$h$的每一个极点都是$f$的极点，则每一个$c_j$都是多项式。若此外$h/f$在$f$的极点附近有界，则$\deg c_j \leq j$。
:::

::: proof
设$B \subset \mathbb{P}^1$为有限集：它由$\infty$、函数$f$的分支点以及$h$的极点之像组成。设$t_1 \notin B$。由@thm:rsurf-local-normal-form可知，$f$在$t_1$附近的一个圆盘上有全纯逆映射$s_i$，把它映到$t_1$上方的$n$个点$p_i$各自的邻域。当$t$接近$t_1$时，这些点$s_i(t)$互不相同，所以它们就是整个纤维。于是$c_j$是全纯函数$h \circ s_i$的多项式，并且在$\mathbb{P}^1 \setminus B$上全纯。

*$B$中的有限点。* 设$t_0 \in B$，$t_0 \neq \infty$。存在某个$N \geq 0$，使得函数$(f - t_0)^N h$在$f^{-1}(t_0)$的某个邻域$U$上被数$M$界住。集合$f(X \setminus U)$是紧的，且不包含$t_0$。所以当$t$接近$t_0$时，整个纤维落在$U$中，并且在其中$|h(p_i)| \leq M |t - t_0|^{-N}$。由此得$|c_j(t)| \leq \binom{n}{j} M^j |t - t_0|^{-jN}$。由@thm:laur-riemann-removable可知，$c_j$在$t_0$处至多有极点。

该点 $\infty$。同样地，对某个 $N \geq 0$，$h/f^N$ 在 $f$ 的极点附近有界，并且在 $|t|$ 较大时，$|c_j(t)| \leq \binom{n}{j} M^j |t|^{jN}$也有界。因此，$c_j$ 在 $\mathbb{P}^1$ 上是亚纯的，并且它是有理的（@prop:rsurf-sphere-functions）。在满足 $f(p) \notin B$ 的点 $p$ 处，数 $h(p)$ 是 $\prod_i (T - h(p_i))$ 的一个根，该根在 $p$ 处为 @eq:acrv-characteristic。@eq:acrv-characteristic 的左端是一个在有限集之外取值为零的亚纯函数，因此它是 $0$。

*第二部分.* 若$h$在$t_0 \in \mathbb{C}$上无极点，则可取$N = 0$，且$c_j$在$t_0$附近有界。因此$c_j$在$\mathbb{C}$内无极点，是多项式。若$h/f$在$f$的极点附近有界，则$N = 1$在$\infty$处成立，且$|c_j(t)| \leq \binom{n}{j} M^j |t|^j$给出$\deg c_j \leq j$。
:::

所以每一个$h$满足一个关于$\mathbb{C}(f)$的次数为$n$的多项式方程。这尚不足以限制$\mathcal{M}(X)$关于$\mathbb{C}(f)$的维数，因为一个$h$的幂次未必能张成该域。为此我们需要一个函数，它在纤维上取$n$个不同的值。

::: lemma lem:acrv-values (在给定的点上取不同值) {lean="none: the proof needs meromorphic functions that separate points, which come from the Hodge decomposition that Mathlib does not have"}
设$p_1, \dots, p_m$是紧致黎曼面$X$上的不同点。存在一个$w \in \mathcal{M}(X)$，它在所有$p_i$处全纯，并且在这些点处取$m$个不同的值。
:::

::: proof
设$g$为$X$的亏格。取一点$q$，不同于$p_i$，并令$D = (2g + 1) q$。$L(D)$中的函数在$p_i$处全纯。对$i \neq j$，@prop:rroc-large-degree的第3部分给出$l(D - p_i - p_j) = l(D) - 2$。去掉一个点至多使维数降低$1$，因此$l(D - p_j) = l(D) - 1$。故$L(D)$中存在一个函数，它在$p_j$处为零，在$p_i$处不为零。所以$\ell_{ij}(w) = w(p_i) - w(p_j)$是$L(D)$上的一个线性形式，且不恒为$0$。将所有满足$i < j$的有限多个形式$\ell_{ij}$相乘，得到$L(D)$的坐标中的若干非零多项式的乘积。这是一个非零多项式，所以它在某个$w \in L(D)$处不为$0$。这个$w$具有所要求的值。
:::

我们再次使用最后一步：有限维的$\mathbb{C}$上的向量空间中，有限个非零线性形式有公共点，使它们在该点都不为零。

## 扩域的次数

::: theorem thm:acrv-finite-extension (函数域是一个有限扩张) {lean="none: the proof uses the degree of a holomorphic map and functions that separate points, which Mathlib does not have"}
设$X$为一个紧致黎曼面，且$f \in \mathcal{M}(X)$的次数为$n \geq 1$。则$[\mathcal{M}(X) : \mathbb{C}(f)] = n$。若$w \in \mathcal{M}(X)$在某个纤维$f^{-1}(t_1)$（其中$t_1 \in \mathbb{C}$）的各点上取$n$个不同的有限值，则$1, w, \dots, w^{n - 1}$是一组基。这样的$w$存在。
:::

::: proof
*存在性。* 设$t_1 \in \mathbb{C}$不是分支点，并对它的纤维应用@lem:acrv-values。

*线性无关。* 设$w$如定理中所述。位于$t_1$上方的$n$个点互不相同，所以$f$在每个点处都是局部坐标。当$t$接近$t_1$时，由连续性，$w$在$f^{-1}(t)$上的$n$个值仍然互不相同。设$\sum_{k < n} b_k(f) w^k = 0$，其中$b_k \in \mathbb{C}(t)$不全为$0$。存在某个接近$t_1$的$t$，使得这些数$b_k(t)$都是有限的且不全为$0$。多项式$\sum_k b_k(t) T^k$的次数小于$n$，却在$n$个不同的数处为零，矛盾。

*张成。* 设$h \in \mathcal{M}(X)$。对有限集之外的$t$，设$f^{-1}(t) = \{ p_1, \dots, p_n \}$，令
$$ T_k(t) = \sum_{i = 1}^n w(p_i)^k , \qquad S_k(t) = \sum_{i = 1}^n h(p_i) \, w(p_i)^k . $$
这些是$c_1$关于@lem:acrv-symmetric取$w^k$和$h w^k$时的函数，因此它们是有理函数。我们寻找关于$t$的有理函数$b_0, \dots, b_{n - 1}$，使得
$$ \sum_{k = 0}^{n - 1} T_{j + k} \, b_k = S_j , \qquad j = 0, \dots, n - 1 . $$ {#eq:acrv-cramer}
这个矩阵是$V^T V$，其中$V = (w(p_i)^k)$。所以它的行列式是一个范德蒙德行列式的平方，即$\prod_{i < j} (w(p_i) - w(p_j))^2$；当$t$接近$t_1$时，它不为$0$。因此@eq:acrv-cramer在$\mathbb{C}(t)$中只有一个解。对有限集之外的$t$，设$r_i = \sum_k b_k(t) w(p_i)^k - h(p_i)$。于是@eq:acrv-cramer说明，对所有$j < n$都有$\sum_i r_i w(p_i)^j = 0$，即$V^T r = 0$。所以$r = 0$，并且$h = \sum_k b_k(f) w^k$在有限集之外成立，从而在$X$上成立。
:::

这里，次数是@def:fld-extension-degree的维数。因此，$f$的片数就是域扩张的次数。

::: theorem thm:acrv-primitive (两个函数和一个方程) {lean="none: the proof uses that the function field is a finite extension, which rests on the degree of a holomorphic map that Mathlib does not have"}
设$f$、$n$和$w$如@thm:acrv-finite-extension所述。则$\mathcal{M}(X) = \mathbb{C}(f, w)$。存在不可约多项式$P \in \mathbb{C}[x, y]$，除一个常数因子外唯一，且$P(f, w) = 0$。它在$y$中的次数为$n$。每个满足$R(f, w) = 0$的$R \in \mathbb{C}[x, y]$都是$P$的倍数，且$x \mapsto f$、$y \mapsto w$给出一个同构。
$$ \mathbb{C}(x)[y]/(P) \cong \mathcal{M}(X) . $$ {#eq:acrv-field-quotient}
:::

::: proof
第一个结论由基得出。由@eq:acrv-characteristic取$h = w$，存在$Q \in \mathbb{C}(x)[y]$，其首项为$y^n$，且$Q(f, w) = 0$。若$Q = AB$在$y$中分解为次数都小于$n$的因子的乘积，则在域中$A(f, w) B(f, w) = 0$，所以有一个因子是$0$。这与$1, \dots, w^{n - 1}$的线性无关性矛盾。所以$Q$在$\mathbb{C}(x)[y]$中不可约。由@prop:pring-content-fraction得$Q = c P$，其中$c \in \mathbb{C}(x)$且$P$在$\mathbb{C}[x][y]$中本原；再由@prop:pring-irreducible-over-fraction-field，$P$在$\mathbb{C}[x, y]$中不可约。

设$R \in \mathbb{C}[x, y]$且$R(f, w) = 0$。在$\mathbb{C}(x)[y]$中用$Q$作除法，余式次数小于$n$，且在$(f, w)$处为零，所以余式为$0$。因此$P$在$\mathbb{C}(x)[y]$中整除$R$，再由@lem:pring-divides-primitive，在$\mathbb{C}[x, y]$中也整除。若$R$不可约，则它是$P$的常数倍。同样的除法表明，$\mathbb{C}(x)[y] \to \mathcal{M}(X)$的核为$(P)$，且由基可知该映射是满射。
:::

::: example ex:acrv-fields (这三个域)
在$y^2 = x^5 - 1$上，函数$x$的次数为$2$，且$y$在一般$t$上取两个值$\pm \sqrt{t^5 - 1}$。因此$\mathcal{M}(X) = \mathbb{C}(x) + \mathbb{C}(x) \, y$。在$\mathbb{C}/\Lambda$上取$f = \wp$和$w = \wp'$，这是奇函数：这又得到@thm:ell-rational-in-wp。在克莱因四次曲线上，$1, y, y^2$是$\mathcal{M}(X)$在$\mathbb{C}(x)$上的一个基。
:::

函数$w$必须能分离纤维。在$y^2 = x^5 - 1$上，函数$f = x$和$w = x^2$满足$w = f^2$，而它们只生成$\mathbb{C}(x)$。

## 求方程

如果$f$和$w$在同一点处有极点，则可通过线性代数求出该方程，如同第8.1节前两个例子所示。

::: algorithm alg:acrv-relation (只有一个极点的两个函数之间的关系) {lean="none: the proof that the method is correct is a long argument on the pole orders of truncated Laurent expansions, and it is not in Mathlib"}
输入：一个整数$N \geq 0$，以及紧黎曼曲面上的函数$f$和$w$，它们在$p$处有极点，阶数分别为$a, b \geq 1$，且没有其他极点。这些函数由以$p$为中心的坐标卡中其洛朗级数的前$N + 1$项系数给出，从$z^{-a}$和$z^{-b}$项起。

输出：满足$a i + b j \leq N$的单项式$f^i w^j$，以及它们之间线性关系的一组基。

1. 按极点阶数列出满足$a i + b j \leq N$的单项式$f^i w^j$。
2. 对于每一个单项式，计算其洛朗级数中$z^{-N}, \dots, z^{-1}, z^0$的系数。
3. 设$A$为矩阵，每一项$N + 1$次项对应一列。通过行化简，输出$A$的核的一个基。
:::

*正确性。* 级数$z^{ai + bj} f^i w^j$已知到$z^N$项，因此第2步的系数是精确的。线性关系给出核中的一个向量。反之，设$h$为按核中向量的系数组合的单项式。它在$p$处的极点阶数至多为$N$，且直到常数项的系数都是$0$。所以$h$在$X$上全纯，满足$h(p) = 0$，由@thm:rsurf-compact-constant得$h = 0$。函数`Relations`使用精确的有理数。`Series`保存极点阶数和系数，而`Monomials`执行第1步。

```go file=examples/G6/curves/curves.go region=relation
// Relations returns the monomials of pole order at most n and a basis of the
// linear relations between them. Each series needs n + 1 coefficients.
func Relations(f, g Series, n int) ([]Monomial, [][]*big.Rat, error) {
    if f.Pole < 1 || g.Pole < 1 || len(f.C) <= n || len(g.C) <= n {
        return nil, nil, errors.New("curves: no pole or too few coefficients")
    }
    ms := Monomials(f.Pole, g.Pole, n)
    rows := make([][]*big.Rat, n+1) // rows[k] holds the coefficients of z^(k-n)
    for k := range rows {
        rows[k] = make([]*big.Rat, len(ms))
    }
    for c, m := range ms {
        s := power(f.C, m.I, power(g.C, m.J, one(n)))
        shift := n - f.Pole*m.I - g.Pole*m.J
        for k := range rows {
            rows[k][c] = new(big.Rat)
            if k >= shift {
                rows[k][c].Set(s[k-shift])
            }
        }
    }
    return ms, kernel(rows, len(ms)), nil
}
```

对于$\wp$和$\wp'$，有$a = 2$，$b = 3$，$N = 6$，而@prop:ell-wp-laurent给出每个级数的七个系数：
$$ \wp = z^{-2} (1 + 3 G_4 z^4 + 5 G_6 z^6 + \cdots) , \qquad \wp' = z^{-3} (-2 + 6 G_4 z^4 + 20 G_6 z^6 + \cdots) . $$ {#eq:acrv-wp-series}
核的维数为$1$，输出为$\wp'^2 - 4 \wp^3 + 60 G_4 \wp + 140 G_6 = 0$。当$G_4 = \frac{1}{15}$且$G_6 = 0$时，输出为$\wp'^2 = 4 \wp^3 - 4 \wp$。在$y^2 = x^5 - 1$上，$\infty$处有坐标卡$s$，其中$x = s^{-2}$且$y = s^{-5} (1 - s^{10})^{1/2} = s^{-5} (1 - \frac{1}{2} s^{10} - \cdots)$。取$N = 10$时，输出是唯一的关系$y^2 - x^5 + 1 = 0$。取$N = 9$时，没有关系。

::: check chk:acrv-function-field
1. 对$y^2 = x^5 - 1$上的$f = x$和$h = x + y$，求@lem:acrv-symmetric中的$c_1$和$c_2$。
2. 设 $X = \mathbb{P}^1$ 和 $f = z^2$。求 $[\mathcal{M}(X) : \mathbb{C}(f)]$，函数 $w$ 以及它的多项式 $P$。
3. 在$y^2 = x^5 - 1$上，$[\mathcal{M}(X) : \mathbb{C}(y)]$是什么？
:::
