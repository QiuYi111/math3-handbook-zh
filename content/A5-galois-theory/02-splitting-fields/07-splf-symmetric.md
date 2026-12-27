---
title: 对称多项式
---

设$\alpha$和$\beta$是$x^2 + bx + c$的根。S15证明了$\alpha + \beta = -b$和$\alpha\beta = c$（韦达公式，@thm:vieta-formulas），也证明了$\alpha$和$\beta$的任何对称表达式，例如$\alpha^2 + \beta^2 = b^2 - 2c$，都可由$b$和$c$算出（@prop:vieta-symmetric）。拉格朗日发现，根无论有多少个这一点都成立，并以此作为他研究方程的出发点。由于K-自同构置换根，在根的任意置换下都不变的表达式，自然是$K$中元素的候选。本节证明事实确实如此。

## 对称多项式与初等对称多项式

设$R$是一个交换环，$R[x_1, \dots, x_n]$是$n$元多项式的环（A4，@sec:pring-several）。置换$\pi \in S_n$通过置换变量作用于它：
$$ (\pi p)(x_1, \dots, x_n) = p(x_{\pi(1)}, \dots, x_{\pi(n)}) . $$

::: definition def:splf-symmetric (对称多项式)
若一个多项式$p \in R[x_1, \dots, x_n]$对每个$\pi \in S_n$都满足$\pi p = p$，则称它为**对称多项式**。**初等对称多项式**是
$$ e_k = \sum_{i_1 < i_2 < \dots < i_k} x_{i_1}x_{i_2}\cdots x_{i_k}, \qquad k = 1, \dots, n , $$
其中$e_0 = 1$，且当$k > n$时$e_k = 0$。**幂和**是$p_k = x_1^k + x_2^k + \dots + x_n^k$，其中$k \geq 1$。
:::

::: lean def:splf-symmetric
:::

对于$n = 3$，变量为$x, y, z$：
$$ e_1 = x + y + z, \qquad e_2 = xy + xz + yz, \qquad e_3 = xyz . $$
对称多项式的和与积仍是对称的，因此对称多项式构成一个子环。它包含每一个关于$e_1, \dots, e_n$的多项式。初等对称多项式是根为$x_1, \dots, x_n$的多项式的系数。展开乘积得
$$ (t - x_1)(t - x_2)\cdots(t - x_n) = t^n - e_1t^{n-1} + e_2t^{n-2} - \dots + (-1)^n e_n , $$ {#eq:splf-vieta}
由于$t^{n-k}$的系数收集了$k$个$x_i$的乘积，对应每一种$k$因子的选择。这是$n$个根的韦达公式。对于一个首一$f = x^n + a_{n-1}x^{n-1} + \dots + a_0$，若其分解为$\prod(x - \alpha_i)$，则有$e_k(\alpha_1, \dots, \alpha_n) = (-1)^k a_{n-k}$。

## 基本定理

证明对单项式进行排序。写$x^a = x_1^{a_1}\cdots x_n^{a_n}$为$a = (a_1, \dots, a_n)$。按字典序排列指数：当$a - b$的第一个非零项为正时，$a > b$。因此$x^3 > x^2y^5 > x^2y > xyz$。这是一个全序，且保持乘积关系：若$a > b$，则$a + c > b + c$。非零$p$的首项是其具有最大$a$的项$c\,x^a$。乘积的首项是各首项的乘积。这需要首项系数的乘积非零，当$R$是整环，或其中一个为首项系数为1时成立。

两个关于首项的事实推动了证明。

1. 若$p$以$c\,x^a$为最高次项且对称，则$a_1 \geq a_2 \geq \dots \geq a_n$。确实，若$a_i < a_{i+1}$，则交换$x_i$与$x_{i+1}$可得$p$中的一项$c\,x^{a'}$，其中$a_i$与$a_{i+1}$被交换。于是得到$a' > a$，这与$a$的选择矛盾。
2. $e_k$的首项是$x_1x_2\cdots x_k$。所以$e_1^{b_1}e_2^{b_2}\cdots e_n^{b_n}$的首项是
$$ x_1^{b_1 + b_2 + \dots + b_n}\, x_2^{b_2 + \dots + b_n} \cdots x_n^{b_n} . $$

给定$a_1 \geq \dots \geq a_n$，选择$b_i = a_i - a_{i+1}$（带$a_{n+1} = 0$）使这一主导项变为$x^a$。因此，从$p$中减去$c\,e_1^{b_1}\cdots e_n^{b_n}$会消除其主导项。

::: theorem thm:splf-symmetric-fundamental (对称多项式的根本定理)
每一个对称多项式$p \in R[x_1, \dots, x_n]$都是以$e_1, \dots, e_n$为变量、系数在$R$中的多项式：存在$q \in R[y_1, \dots, y_n]$使得$p = q(e_1, \dots, e_n)$。多项式$q$是唯一的。
:::

::: proof
存在性。设$p \neq 0$为总次数为$d$的对称多项式，其首项为$c\,x^a$。由事实1得，$a_1 \geq \dots \geq a_n$。由$b_i = a_i - a_{i+1}$，令$p' = p - c\,e_1^{b_1}\cdots e_n^{b_n}$。由事实2知，$p'$中不含项$x^a$，因此该项为零或其主次幂小于$a$。该式为对称式，且其总次数不超过$d$，因为$e_1^{b_1}\cdots e_n^{b_n}$是次数为$b_1 + 2b_2 + \dots + nb_n = a_1 + \dots + a_n \le d$的齐次式。总次数不超过$d$的指数有有限个，因此重复此步骤后，经过有限步可得0。将所减去的各项相加，可将$p$表示为关于$e_k$的多项式。

唯一性。只需证明 $q(e_1, \dots, e_n) \neq 0$ 对于 $q \neq 0$ 成立。设 $q = \sum c_b\,y^b$。由事实2可知，$b \mapsto (b_1 + \dots + b_n, b_2 + \dots + b_n, \dots, b_n)$ 是 $e^b = e_1^{b_1}\cdots e_n^{b_n}$ 的主导指数，且该映射是单射的。因此，乘积 $e^b$ 与 $c_b \neq 0$ 具有不同的主导指数。其中最大的一个仅出现在一个 $e^b$ 中，其系数为 $c_b \neq 0$，且没有其他项抵消它。
:::

::: lean thm:splf-symmetric-fundamental
:::

证明是一个算法。@fig:splf-symmetric-reduction在$x^3 + y^3 + z^3$上运行它。

::: algorithm alg:splf-symmetric-reduce (关于基本对称多项式的对称多项式)
1. 设 $q = 0$
2. 当 $p \neq 0$
3. | 让$c\,x^a$为$p$的首项，具有$a_1 \geq \dots \geq a_n$
4. | 设置 $b_i = a_i - a_{i+1}$ 为 $i = 1, \dots, n$，其中 $a_{n+1} = 0$
5. | 把$c\,y_1^{b_1}\cdots y_n^{b_n}$加到$q$上，再从$p$中减去$c\,e_1^{b_1}\cdots e_n^{b_n}$
6. 返回 $q$
:::

::: example ex:splf-sum-cubes (三个立方数的和)
设 $p = x^3 + y^3 + z^3$。其首项为 $x^3$，具有 $a = (3, 0, 0)$ 和 $b = (3, 0, 0)$。由于 $e_1^3 = p + 3\sum x^2y + 6xyz$，其中 $\sum x^2y$ 是六个项 $x^2y, x^2z, y^2x, y^2z, z^2x, z^2y$ 的和。
$$ p - e_1^3 = -3\textstyle\sum x^2y - 6xyz . $$
它的首项是 $-3x^2y$，包含 $a = (2, 1, 0)$ 和 $b = (1, 1, 0)$。由于 $e_1e_2 = \sum x^2y + 3xyz$，
$$ p - e_1^3 + 3e_1e_2 = 3xyz = 3e_3 . $$
所以 $x^3 + y^3 + z^3 = e_1^3 - 3e_1e_2 + 3e_3$。
:::

::: figure fig:splf-symmetric-reduction {fig=a5-splf-symmetric-reduction width=0.95}
$x^3 + y^3 + z^3$上的首项算法。按字典序从左到右列出三次项的指数 $(a_1, a_2, a_3)$，其中包含 $a_1 \geq a_2 \geq a_3$：$(3,0,0)$, $(2,1,0)$, $(1,1,1)$。每一步去掉首项，下一项的值更小。三次步骤分别减去 $e_1^3$、$-3e_1e_2$ 和 $3e_3$。
:::

`symmetric`包中的函数`Reduce`使用精确有理系数运行算法，并记录每一步。

```go file=examples/A5/symmetric/symmetric.go region=reduce
for !p.IsZero() {
    a, c := Lead(p) // a_1 >= a_2 >= ... >= a_n, since p is symmetric
    b := make([]int, n)
    term := Monomial(c, make([]int, n))
    for i := 0; i < n; i++ {
        b[i] = a[i]
        if i+1 < n {
            b[i] -= a[i+1]
        }
        term = Mul(term, Pow(es[i], b[i]))
    }
    out.add(b, c)
    steps = append(steps, Step{Lead: a, Coeff: new(big.Rat).Set(c), Exps: b})
    p = Add(p, big.NewRat(-1, 1), term) // the leading term cancels
}
```

该定理的后果是拉格朗日所使用的。

::: corollary cor:splf-symmetric-roots (根的对称函数) {lean="none: the proof is long and is left to a later pass"}
设$f \in K[x]$为首一多项式，次数为$n$，且在$L$上分解为$\prod(x - \alpha_i)$。若$p \in K[x_1, \dots, x_n]$是对称的，则$p(\alpha_1, \dots, \alpha_n) \in K$。
:::

::: proof
用 @thm:splf-symmetric-fundamental 将 $p = q(e_1, \dots, e_n)$ 和 $q$ 除以 $K$。由 @eq:splf-vieta 知，每个 $e_k(\alpha_1, \dots, \alpha_n) = (-1)^k a_{n-k}$ 都在 $K$ 中，因此 $p(\alpha_1, \dots, \alpha_n) = q(-a_{n-1}, a_{n-2}, \dots)$ 在 $K$ 中。
:::

例如，$x^3 - 2$的根具有$e_1 = e_2 = 0$和$e_3 = 2$。因此，它们的立方和为$0 - 0 + 3 \cdot 2 = 6$，这也可由$\alpha^3 = 2$对每个根得出。

## 牛顿恒等式

幂和是对称的，因此每个$p_k$都是$e_i$的多项式。牛顿发现了一个关于它们的递推关系，现在称为**牛顿恒等式**，它避免了通用算法。

::: proposition prop:splf-newton-identities (牛顿恒等式)
在$R[x_1, \dots, x_n]$中，对每一个$m \geq 1$，
$$ p_m - e_1p_{m-1} + e_2p_{m-2} - \dots + (-1)^{m-1}e_{m-1}p_1 + (-1)^m m\,e_m = 0 , $$
用$e_k = 0$表示$k > n$。
:::

::: proof
设 $E(t) = \prod_{i=1}^n (1 - x_it)$。将乘积展开如 @eq:splf-vieta 得 $E(t) = \sum_{k=0}^n (-1)^k e_k t^k$。其在 $t$ 处的导数为
$$ -E'(t) = \sum_{i=1}^n x_i \prod_{j \neq i}(1 - x_jt) . $$
固定 $m$，并计算模 $t^{m+1}$。由于 $(1 - x_it)(1 + x_it + \dots + x_i^m t^m) = 1 - x_i^{m+1}t^{m+1}$，
$$ \prod_{j \neq i}(1 - x_jt) \equiv E(t)\,(1 + x_it + \dots + x_i^mt^m) \pmod{t^{m+1}} . $$
乘以$x_it$并对$i$求和。这得到
$$ -tE'(t) \equiv E(t)\,(p_1t + p_2t^2 + \dots + p_mt^m) \pmod{t^{m+1}} . $$
左边$t^m$的系数是$-m(-1)^m e_m$。右边的系数是$\sum_{k=0}^{m-1}(-1)^k e_k p_{m-k}$。将所有项移到一边得到恒等式。
:::

::: lean prop:splf-newton-identities
:::

$m = 1, 2, 3$的情形如下
$$ p_1 = e_1, \qquad p_2 = e_1p_1 - 2e_2 = e_1^2 - 2e_2, \qquad p_3 = e_1p_2 - e_2p_1 + 3e_3 = e_1^3 - 3e_1e_2 + 3e_3 . $$
最后一个与@ex:splf-sum-cubes一致。对于$m > n$，最后一项为0，且每一个$p_m$都是前面$n$个项的组合。反过来读，这些恒等式在我们可以将$m$除以$R$时，从$p_1, \dots, p_m$得到$e_m$，如$\mathbb{Q}$所示。

::: algorithm alg:splf-newton (由基本对称多项式表示的幂和)
1. 设 $p_0 = n$
2. 对于$m = 1, 2, \dots, k$
3. | 集合 $p_m = \sum_{i=1}^{m-1} (-1)^{i-1}e_ip_{m-i} + (-1)^{m-1}m\,e_m$，带有 $e_i = 0$ 用于 $i > n$
4. 返回 $p_1, \dots, p_k$
:::

函数`PowerSums`接受多项式的系数$e_1, \dots, e_n$，其符号如@eq:splf-vieta所示，并返回其根的幂和，而无需求出根。

```go file=examples/A5/symmetric/symmetric.go region=newton
for m := 1; m <= k; m++ {
    s := new(big.Rat)
    for i := 1; i <= m && i <= n; i++ {
        t := new(big.Rat)
        if i == m {
            t.Mul(big.NewRat(int64(m), 1), e[i])
        } else {
            t.Mul(e[i], p[m-i])
        }
        if i%2 == 0 {
            t.Neg(t)
        }
        s.Add(s, t)
    }
    p[m] = s
}
```

::: example ex:splf-newton-123 (1的幂次和、2的幂次和、3的幂次和)
根$1, 2, 3$的$(x - 1)(x - 2)(x - 3) = x^3 - 6x^2 + 11x - 6$具有$e_1 = 6$、$e_2 = 11$和$e_3 = 6$。牛顿恒等式给出
$$ p_1 = 6, \quad p_2 = 36 - 22 = 14, \quad p_3 = 84 - 66 + 18 = 36, \quad p_4 = 216 - 154 + 36 = 98 . $$
直接地，$1 + 4 + 9 = 14$、$1 + 8 + 27 = 36$和$1 + 16 + 81 = 98$。函数`Elementaries`将这些恒等式倒过来，从$6, 14, 36$恢复出$6, 11, 6$。
:::

## 结果式

根的对称函数可以判断两个多项式是否有公共根，并求出一个关于$\alpha + \beta$的多项式。

::: definition def:splf-resultant (结果式)
设$f = a\prod_{i=1}^m(x - \alpha_i)$和$g = b\prod_{j=1}^n(x - \beta_j)$的次数为$m, n \geq 1$，所有根均在域$L \supseteq K$中。$f$与$g$的**结果式**为
$$ \operatorname{Res}(f, g) = a^n\prod_{i=1}^m g(\alpha_i) = a^nb^m\prod_{i=1}^m\prod_{j=1}^n(\alpha_i - \beta_j) . $$
:::

::: lean def:splf-resultant
:::

乘积$\prod_i g(\alpha_i)$是关于$\alpha_i$的对称多项式，其系数属于$K$。因此$\operatorname{Res}(f, g)$位于$K$中，由@cor:splf-symmetric-roots应用于$f/a$得出。它恰好为0当且仅当某个$\alpha_i$等于某个$\beta_j$，即当$f$与$g$有公共根时。例如$\operatorname{Res}((x - 1)(x - 2), x^2 + 1) = g(1)g(2) = 2 \cdot 5 = 10$。

结果可以不通过根来计算。$f = \sum_0^m a_ix^i$与$g = \sum_0^n b_jx^j$的萨尔维斯特矩阵是一个大小为$m + n$的方阵。其前$n$行包含多项式$a_m, \dots, a_0$的系数$f$，每一行相对于上一行向右平移一位。其后$m$行包含$b_n, \dots, b_0$，方式相同。对于$m = n = 2$：
$$ S(f, g) = \begin{pmatrix} a_2 & a_1 & a_0 & 0 \\ 0 & a_2 & a_1 & a_0 \\ b_2 & b_1 & b_0 & 0 \\ 0 & b_2 & b_1 & b_0 \end{pmatrix} . $$
然后 $\operatorname{Res}(f, g) = \det S(f, g)$（@exr:splf-sylvester）。因此，结果是一个关于 $f$ 和 $g$ 的系数的多项式，且具有整数系数，当这些系数属于像 $K[y]$ 这样的环时，该多项式是有意义的。

::: proposition prop:splf-resultant-sum (两个根之和的多项式）{lean="none: f(x) 与 g(y - x) 的结果式乘积公式) is long and left to a later pass"}
设$f, g \in K[x]$为首一多项式，次数为$m$和$n$，根为$\alpha_1, \dots, \alpha_m$和$\beta_1, \dots, \beta_n$。则
$$ h(y) = \operatorname{Res}_x\bigl(f(x), g(y - x)\bigr) = \prod_{i=1}^m\prod_{j=1}^n(y - \alpha_i - \beta_j) . $$
它是一个关于$K[y]$的首一多项式，次数为$mn$，每个和$\alpha_i + \beta_j$都是它的根。
:::

::: proof
在有理函数域$L(y)$中，工作于一个域$L$，其中$f$和$g$可分解。作为$x$的多项式，$G(x) = g(y - x)$的次数为$n$，其根为$y - \beta_j$。由于$f$是首一多项式，定义给出
$$ \operatorname{Res}_x(f, G) = \prod_{i=1}^m G(\alpha_i) = \prod_{i=1}^m g(y - \alpha_i) = \prod_{i=1}^m\prod_{j=1}^n(y - \alpha_i - \beta_j) . $$
右边是关于 $y$ 的次数为 $mn$ 的首一多项式，其系数是关于 $\alpha_i$ 和 $\beta_j$ 的 $K$ 上的多项式，分别在每组变量中对称。使用 @thm:splf-symmetric-fundamental 一次处理 $\beta_j$，系数位于 $K[x_1, \dots, x_m]$ 中。由唯一性可知结果仍关于 $x_i$ 对称，因此定理再次适用，用于 $\alpha_i$。然后每个系数是关于 $K$ 的 $f$ 和 $g$ 的系数的多项式，因此它属于 $K$。
:::

::: example ex:splf-resultant-sqrt23 (√2 + √3 的一个多项式)
取 $f = x^2 - 2$ 和 $g = x^2 - 3$。然后
$$ h(y) = \prod_{\pm, \pm}(y \mp \sqrt 2 \mp \sqrt 3) = \bigl((y - \sqrt 2)^2 - 3\bigr)\bigl((y + \sqrt 2)^2 - 3\bigr) = (y^2 - 1)^2 - 8y^2 = y^4 - 10y^2 + 1 , $$
与@ex:fext-minpoly-examples对应的$\sqrt 2 + \sqrt 3$的最小多项式。Sylvester 行列式给出同一个多项式，全程不用出现平方根。
:::

函数 `ResultantY` 把 $\operatorname{Res}_x(f(x), g(x, y))$ 写成关于 $y$ 的多项式。它在 $y$ 上的次数至多为 $D = \deg f \cdot \deg_y g$。于是，函数在 $y = 0, 1, \dots, D$ 处计算 $\mathbb{Q}$ 上的 Sylvester 行列式，再做插值。

::: algorithm alg:splf-resultant (在 ℚ[y] 上取值，求结果式)
1. 设 $D = \deg f \cdot \deg_y g$
2. 对于$k = 0, 1, \dots, D$
3. | 构造$g(x, k) \in \mathbb{Q}[x]$，若其在$x$中的次数降低则停止
4. | 用高斯消元法计算 $r_k = \det S(f, g(x, k))$
5. 求经过点 $(k, r_k)$ 的次数不超过 $D$ 的多项式
:::

```go file=examples/A5/symmetric/symmetric.go region=resultant
for k := 0; k <= d; k++ {
    y := big.NewRat(int64(k), 1)
    gy := g.at(y)
    if gy.Degree() != n {
        return nil, fmt.Errorf("symmetric: the degree of g in x drops at y = %d", k)
    }
    xs = append(xs, y)
    vs = append(vs, Resultant(f, gy))
}
```

@exr:splf-resultant-sextic在$\sqrt 2 + \sqrt[3]{3}$上运行。

::: pitfall pit:splf-resultant-not-minimal (结果不必是不可约的)
$h$的@prop:splf-resultant-sum次多项式有根$\alpha + \beta$，但它可能有重因式或额外因式。对于$f = g = x^2 - 2$来说，它是$y^2(y^2 - 8)$，其根为$0, 0, \pm 2\sqrt 2$。$\sqrt 2 + \sqrt 2$的最小多项式是因式$y^2 - 8$。
:::

::: check chk:splf-symmetric
1. 当$n = 2$时，用$e_1$和$e_2$表示$x^2y + xy^2$。
2. $x^3 - x - 1$的根有$e_1 = 0$、$e_2 = -1$、$e_3 = 1$。计算$p_2$和$p_3$。
3. 根据定义计算 $\operatorname{Res}(x^2 - 1, x^2 - 4)$。
4. $x^2 + y^2 + z^2 - xy$是否对称？
:::
