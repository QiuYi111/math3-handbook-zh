---
title: 希尔伯特定理
---

锥上的计数$2n + 1$是$n$的多项式。希尔伯特证明了这并非偶然。我们以长度来度量这些部分，而非维度，因此度数为$0$的部分可能是一个阿廷环，例如$A/\mathfrak{m}^2$，不必是域。在域$k$上，长度等于对$k$的维数（A6，@prop:flen-vector-space）。

::: definition def:hsam-hilbert-function (希尔伯特函数与希尔伯特级数)
设$S$是诺特分次环，$S_0$是阿廷环，$M$是有限生成的分次$S$模。$M$的**希尔伯特函数**是$H_M(n) = \ell_{S_0}(M_n)$，其中$n \ge 0$。$M$的**希尔伯特级数**是幂级数$\operatorname{HS}_M(t) = \sum_{n \ge 0} H_M(n) t^n$。
:::

::: lean def:hsam-hilbert-function
:::

这些长度是有限的。由@prop:hsam-graded-noetherian可知，每个$M_n$在Artin环$S_0$上都是有限生成的，因此其长度有限，依据A6，@cor:flen-finitely-generated和@thm:flen-finite-length。

## 多项式的差分

在整数上的函数$n \ge 0$若与某个关于$\mathbb{Q}[n]$的多项式在所有大$n$处一致，则称为对大$n$的多项式。此时该多项式是唯一的，因为两个在无穷多个点上相等的多项式必定相同。我们将零多项式的次数规定为$-\infty$。

::: lemma lem:hsam-difference (求多项式的和)
设$h$是從整數$n \ge 0$到$\mathbb{Z}$的函數，且假設對於大的$n$，$h(n + 1) - h(n)$是次數為$e$的多項式。則對於大的$n$，$h$也是多項式。其次數為$e + 1$當$e \ge 0$成立，否則至多為$0$當$e = -\infty$成立。
:::

::: proof
写出$\binom{n}{j} = n(n - 1) \cdots (n - j + 1)/j!$，这是一个次数为$j$的$n$次多项式。多项式$\binom{n}{0}, \dots, \binom{n}{e}$的次数不同，为$0, \dots, e$。因此当$n$很大时，其差值为$\sum_{j \le e} b_j \binom{n}{j}$，其中包含$b_j \in \mathbb{Q}$和$b_e \ne 0$。由帕斯卡法则得$\binom{n + 1}{j + 1} - \binom{n}{j + 1} = \binom{n}{j}$。所以当$n$很大时，$h(n) - \sum_j b_j \binom{n}{j + 1}$为常数，这证明了结论。
:::

::: lean lem:hsam-difference
:::

## 定理

::: theorem thm:hsam-hilbert (希尔伯特定理)
设$S$为一个带格的环，其中$S_0$是阿廷环，作为$S_0$-代数由$r$个$S_1$中的元素生成。设$M$为一个有限生成的带格$S$-模。

1. 存在一个多项式 $N \in \mathbb{Z}[t]$ 有 $\operatorname{HS}_M(t) = \dfrac{N(t)}{(1 - t)^r}$。
2. 存在一个唯一的多项式 $P_M \in \mathbb{Q}[n]$，对所有足够大的 $n$ 满足 $H_M(n) = P_M(n)$，且当 $P_M \ne 0$ 时满足 $\deg P_M \le r - 1$。
3. 若$P_M \ne 0$，约去因子$1 - t$，得到$\operatorname{HS}_M(t) = g(t)/(1 - t)^c$，其为$g(1) \ne 0$。然后$c \ge 1$，$\deg P_M = c - 1$，$P_M$的首项系数为$g(1)/(c - 1)!$。
:::

::: proof
环$S$由@prop:hsam-graded-noetherian可知是诺特环，因为阿廷环由@thm:nart-akizuki可知是诺特环。

*第一部分.* 我们对 $r$ 进行归纳。若 $r = 0$，则 $S = S_0$。有限个齐次元素在 $S_0$ 上生成 $M$，因此当 $n$ 足够大时，$M_n = 0$ 成立，该级数为多项式。

设$r \ge 1$，设$x \in S_1$为$r$个生成元中的最后一个，乘以$x$。设$K$为$x \colon M \to M$的核，设$L = M/xM$。对每个$n \ge 0$，该序列
$$ 0 \longrightarrow K_n \longrightarrow M_n \xrightarrow{\ x\ } M_{n + 1} \longrightarrow L_{n + 1} \longrightarrow 0 $$ {#eq:hsam-four-term}
是精确的，且$L_0 = M_0$。$K$和$L$都是有限生成的分次$S$-模，$K$因为$S$是诺特环。由于$x$在它们上作用为零，因此它们是$S/xS$上的模，由度为$1$的$r - 1$元素在$S_0$的一个商环上生成。该商环就是$S_0$本身，因为$xS$在度$0$上没有部分。由长度的可加性（A6，@thm:flen-length-additive），
$$ H_M(n + 1) - H_M(n) = H_L(n + 1) - H_K(n) . $$ {#eq:hsam-difference}
乘以$t^{n + 1}$，对$n \ge 0$求和，并加上$H_M(0) = H_L(0)$。结果是
$$ (1 - t)\operatorname{HS}_M(t) = \operatorname{HS}_L(t) - t\operatorname{HS}_K(t) . $$
由归纳法可知右边是一个多项式除以$(1 - t)^{r - 1}$，因此第1部分得证。

*第2和第3部分。* 如第3部分所示约去公因式。若$c \le 0$或$g = 0$，则该级数为多项式，因此对大的$n$和$P_M = 0$有$H_M(n) = 0$。令$c \ge 1$和$g = \sum_j g_j t^j$，且满足$g(1) \ne 0$。由@eq:hsam-free-series，
$$ H_M(n) = \sum_j g_j \binom{n - j + c - 1}{c - 1} \qquad \text{for } n \ge \deg g . $$ {#eq:hsam-expansion}
每个二项式系数都是关于$n$的次数为$c - 1$的多项式，首项系数为$1/(c - 1)!$。因此，该和是一个多项式，其$n^{c - 1}$项的系数为$\sum_j g_j/(c - 1)! = g(1)/(c - 1)! \ne 0$。最后$c \le r$。
:::

::: lean thm:hsam-hilbert
:::

多项式$P_M$是$M$的**希尔伯特多项式**。当$P_M \ne 0$成立时，其最高次项系数为正，因为值$H_M(n)$非负。对于小的$n$，值$H_M(n)$和$P_M(n)$可能不同。多项式$\binom{i + c - 1}{c - 1}$在$i$中为零，当$-c < i < 0$成立。因此@eq:hsam-expansion表明，它们对所有$n > \deg g - c$都一致。

关于生成元的次数的假设是必要的。如果$S = k[x]$以$x$在度$2$上分级，则Hilbert函数为$1, 0, 1, 0, \dots$，对于大的$n$而言它不是多项式。

## 三个例子

*一个超曲面。* 设$f \in k[x_1, \dots, x_r]$为次数$s \ge 1$的非零齐次多项式，且$S = k[x_1, \dots, x_r]/(f)$。乘以$f$是单射，并把次数提高$s$。因此，$(f)$中次数为$n$的齐次多项式的维数等于次数为$n - s$的齐次多项式的维数，且
$$ \operatorname{HS}_S(t) = \frac{1 - t^s}{(1 - t)^r} = \frac{1 + t + \dots + t^{s - 1}}{(1 - t)^{r - 1}} . $$ {#eq:hsam-hypersurface-series}
对于圆锥，$r = 3$和$s = 2$，以及$(1 + t)/(1 - t)^2$展开为$\sum_n (2n + 1)t^n$。@fig:hsam-series读出这个分数。

::: figure fig:hsam-series {fig=a7-hsam-series width=0.75}
锥的希尔伯特级数作为有理函数。极点阶数$2$给出希尔伯特多项式的次数$1$，分子在$t = 1$处的值$2$给出其首项系数。
:::

*扭曲三次曲线。* 设 $S = k[x, y, z, w]/I$，其中 $I$由矩阵 $\begin{pmatrix} x & y & z \\ y & z & w \end{pmatrix}$的三个大小为 $2$的余子式生成。它们给出关系式 $y^2 = xz$、$yz = xw$和 $z^2 = yw$。每次使用一个关系都会降低 $y$与 $z$的总次数。因此，单项式 $x^a w^b$、$x^a y w^b$和 $x^a z w^b$张成 $S$。在次数 $n$时，共有 $(n + 1) + n + n = 3n + 1$个这样的单项式。映射 $x \mapsto u^3$、$y \mapsto u^2 v$、$z \mapsto uv^2$、$w \mapsto v^3$保持这些关系不变，并将它们映射为 $v^{3b}$、$v^{3b + 1}$和 $v^{3b + 2}$倍的 $u$的幂。这些是次数为 $3n$的不同的 $u, v$的单项式。因此它们是线性无关的，且 $H_S(n) = 3n + 1$对所有 $n \ge 0$成立。

一条带额外点的直线。设$S = k[x, y]/(x^2, xy)$。次数$0$的基为$1$，次数$1$的基为$x, y$，次数$n \ge 2$的基为$y^n$。因此$H_S$是$1, 2, 1, 1, \dots$，且$P_S = 1$在$n = 1$处与$H_S$不同。该级数为$1 + 2t + t^2/(1 - t) = (1 + t - t^2)/(1 - t)$。@fig:hsam-hilbert-plots绘制了这三个函数。

::: figure fig:hsam-hilbert-plots {fig=a7-hsam-hilbert-plots width=0.9}
希尔伯特函数为锥面、扭曲三次曲线和$k[x, y]/(x^2, xy)$的点，希尔伯特多项式以线段表示。在第三个图中，位于$n = 1$处的空心点偏离了该线。
:::

## 机器计数

对于由单项式生成的理想$I$，位于$I$之外的单项式构成$k[x_1, \dots, x_r]/I$(A4, @prop:noeth-standard-basis)的一组基，因此希尔伯特函数是一个计数。

::: algorithm alg:hsam-monomial (单项式理想的希尔伯特函数)
变量的个数$r \ge 1$，生成$I$的单项式的次数，以及一个次数$n \ge 0$。输出：$H(n)$关于$k[x_1, \dots, x_r]/I$，次数为$n$的单项式中没有生成元整除的单项式的个数。

```go file=examples/A7/hilbert/hilbert.go region=monomial
// divides reports whether the monomial a divides the monomial b.
func divides(a, b Monomial) bool {
    for i := range a {
        if a[i] > b[i] {
            return false
        }
    }
    return true
}

// Function counts the monomials of degree n >= 0 in r >= 1 variables that
// no generator divides.
func Function(r int, gens []Monomial, n int) int {
    m, count := make(Monomial, r), 0
    var fill func(i, left int)
    fill = func(i, left int) {
        m[i] = left
        if i == r-1 {
            for _, g := range gens {
                if divides(g, m) {
                    return
                }
            }
            count++
            return
        }
        for a := 0; a <= left; a++ {
            m[i] = a
            fill(i+1, left-a)
        }
    }
    fill(0, n)
    return count
}
```
:::

这涵盖了每一个齐次理想 $I$。在单项式上固定一个全序，该顺序与乘积相容：$m > m'$蕴含$mp > m'p$，对每一个单项式$p$成立。设$J$由$I$中所有非零形式的首项单项式生成。若$m$是形式$F \in I$的首项单项式，则$mp$是形式$Fp \in I$的首项单项式。因此，$J$中的每一个单项式都是$I$中某个形式的首项单项式。

次数为$n$的单项式中，不在$J$里的构成商环在次数$n$部分的基，这里是对$I$取商。它们线性无关，因为它们的非零线性组合，其首项不在$J$中，所以不在$I$中。它们也张成：任取次数为$n$的齐次多项式，设$m$是其中不在$J$里的最大单项式。减去$I$中首项为$m$的齐次多项式的某个倍数。这样$J$中的最大单项式变小，或者一个也不剩。次数为$n$的单项式只有有限多个，所以这个过程会结束。因此，对$I$取商和对$J$取商，希尔伯特函数相同。

对于圆锥面和扭曲三次曲线，先按$y$和$z$的总次数比较，再按字典序比较。圆锥面的生成元$y^2 - xz$的首项是$y^2$。扭曲三次曲线的关系式$y^2 = xz$、$yz = xw$和$z^2 = yw$的首项分别是$y^2$、$yz$和$z^2$。在次数$n$时，理想$(y^2)$在@eq:hsam-cone-basis中留下$2n + 1$个单项式，而$(y^2, yz, z^2)$在第二个例子中留下$3n + 1$个单项式。这些就是前面已求出的由$I$作商所得的维数。更大的$J$留下的单项式会更少，因此圆锥面取$J = (y^2)$，扭曲三次曲线取$J = (y^2, yz, z^2)$。第13章把这个方法发展成一种算法。

这个级数来自一个递推关系。设$R = k[x_1, \dots, x_r]$，设$J$为一个单项式理想，$m$为一个次数为$s$的单项式。则$(J : m)$是$a$的理想，包含$am \in J$，乘以$m$给出从$R/(J : m)$到$R/J$再到$R/(J + (m))$的精确序列。第一个映射是单射的，并将次数提高$s$。因此，关于$(1 - t)^r$的分子满足
$$ N_{J + (m)}(t) = N_J(t) - t^s N_{(J : m)}(t) . $$ {#eq:hsam-numerator}
如果单项式$m_i$生成$J$，则单项式$m_i/\gcd(m_i, m)$生成$(J : m)$。因此，右边两个理想比$J + (m)$的列表少一个生成元，递归结束。

::: algorithm alg:hsam-series (希尔伯特级数的分子)
输入：生成$I$的单项式的指数。输出：$N(t)$的系数，其中$N(t)/(1 - t)^r$是$k[x_1, \dots, x_r]/I$的希尔伯特级数。

```go file=examples/A7/hilbert/hilbert.go region=series
// Numerator returns the coefficients of N(t), where N(t)/(1-t)^r is the
// Hilbert series of the quotient by the ideal of the generators.
func Numerator(gens []Monomial) []int {
    if len(gens) == 0 {
        return []int{1}
    }
    last, rest := gens[len(gens)-1], gens[:len(gens)-1]
    degree := 0
    for _, a := range last {
        degree += a
    }
    colon := make([]Monomial, len(rest)) // the ideal (rest : last)
    for i, g := range rest {
        colon[i] = make(Monomial, len(g))
        for j := range g {
            colon[i][j] = max(g[j]-last[j], 0)
        }
    }
    p, q := Numerator(rest), Numerator(colon)
    out := make([]int, max(len(p), len(q)+degree))
    copy(out, p)
    for i, c := range q {
        out[i+degree] -= c
    }
    return out
}
```
:::

::: check chk:hsam-hilbert
1. 求$k[x, y, z]/(f)$的希尔伯特级数与希尔伯特多项式，其中$f \ne 0$是次数为$3$的形式。
2. 对$(x^2, xy)$手算递推@eq:hsam-numerator，并与第三个例子比较。
3. 设 $S = k[x, y]/(x^2, y^2)$。求 $H_S$、$P_S$ 和极点阶数 $c$。
:::
