---
title: 自由李代数
---

## 构造

一个在集合$X$上的自由李代数包含$X$中元素的括号，除了公理所强制的关系外，没有任何其他关系。设$B_1 = X$，对于$m \ge 2$，令$B_m$为所有满足$(u, v)$的对$u \in B_p$$v \in B_q$和$p + q = m$的集合。$B_m$中的元素是具有$m$个叶子的二元树，且每个叶子携带一个$X$中的元素（@fig:pbw-brackets）。令$N(X)$为以$\bigcup_m B_m$为基的向量空间，并在基元素上定义$u \cdot v = (u, v)$。这可以扩展为$N(X)$上的双线性乘积，该乘积不具备结合性。

::: definition def:pbw-free (自由李代数)
设$R$是$N(X)$的子空间，由所有来自
$$ a \cdot a , \qquad a \cdot (b \cdot c) + b \cdot (c \cdot a) + c \cdot (a \cdot b) \qquad (a, b, c \in N(X)) $$ {#eq:pbw-free-relators}
以及用$N(X)$中元素从左或从右乘任意多次所得的元素。集合$X$上的**自由李代数**是商代数$\mathcal{L}(X) = N(X)/R$，括号为$[a + R, b + R] = a \cdot b + R$。
:::

::: lean def:pbw-free
:::

括号是良定义的，因为$R$在$N(X)$的乘法下封闭。它是反对称的，并满足雅可比恒等式，因为元素@eq:pbw-free-relators属于$R$。所以$\mathcal{L}(X)$是李代数，并且由$X$中元素的类生成。

分次保持不变。设$N_m$是$B_m$的张成空间。对满足$a_i \in N_i$的$a = \sum_i a_i$，$a \cdot a$等于$a_i \cdot a_i$加上$a_i \cdot a_j + a_j \cdot a_i$的和，其中$i < j$。这里$a_i \cdot a_j + a_j \cdot a_i = (a_i + a_j)^2 - a_i^2 - a_j^2$既在$R$中，也在$N_{i+j}$中。雅可比和分别关于$a$、$b$、$c$是线性的。乘以$N(X)$中的元素，等于乘以它的各个齐次部分再相加。所以$R$由齐次元素张成，并且
$$ \mathcal{L}(X) = \bigoplus_{m \ge 1} \mathcal{L}_m(X) , \qquad [\mathcal{L}_p(X), \mathcal{L}_q(X)] \subseteq \mathcal{L}_{p+q}(X) , $$ {#eq:pbw-free-grading}
其中$\mathcal{L}_m(X)$是$N_m$的像。如果$X$有限，则每个$B_m$都有限，所以每个$\mathcal{L}_m(X)$都是有限维的。

::: figure fig:pbw-brackets {fig=a9-pbw-brackets width=0.95}
$x$与$y$的括号作为二叉树。八棵二叉树构成次数为$1$到$4$的$\mathcal{L}(\{x, y\})$的组成部分的基础。这些树的数量分别为$2$、$1$、$2$、$3$。
:::

::: proposition prop:pbw-free-universal (普遍性质)
设$M$为一个李代数，$g \colon X \to M$为任意一个映射。存在且仅存在一个李代数同态$\mathcal{L}(X) \to M$，使得对每个$x \in X$，将$x$的类映射到$g(x)$。
:::

::: proof
在树上定义$G$，通过$G(x) = g(x)$和$G((u, v)) = [G(u), G(v)]$，按叶子数进行归纳，并将其线性扩展到$N(X)$。然后有$G(a \cdot b) = [G(a), G(b)]$。$M$的公理说明$G$将元素@eq:pbw-free-relators映射到$0$。因此它将$R$的所有元素映射到$0$，并在$\mathcal{L}(X)$上给出一个同态。它是唯一的，因为$X$生成了$\mathcal{L}(X)$。
:::

::: lean prop:pbw-free-universal
:::

## 在自由结合代数内部

在这个定义中，很难看出某个元素是否是$0$。PBW定理给出了更清晰的图景。在自由代数$k\langle X \rangle$（@def:talg-free-algebra）中，字构成一组基，因此我们可以在其中进行计算。

::: theorem thm:pbw-free-envelope (自由李代数的包络代数)
1. 存在一个代数同构$U(\mathcal{L}(X)) \cong k\langle X \rangle$，它将每个$x \in X$的$x$类映射到$x$。
2. 自由李代数$\mathcal{L}(X)$同构于李代数$k\langle X \rangle$中由$X$生成的子代数，其中括号运算是$[u, v] = uv - vu$。
:::

::: proof
1. 由@prop:pbw-free-universal可知，存在一个李代数同态$j \colon \mathcal{L}(X) \to k\langle X \rangle$，且满足$x \mapsto x$。由@thm:pbw-universal可知，它可推广为一个代数同态$F \colon U(\mathcal{L}(X)) \to k\langle X \rangle$。在另一方向上，$k\langle X \rangle$是具有基底$X$的空间的张量代数。因此由@thm:talg-universal可知，存在一个同态$G \colon k\langle X \rangle \to U(\mathcal{L}(X))$，且满足$x \mapsto \iota(x)$。代数$U(\mathcal{L}(X))$由$\iota(\mathcal{L}(X))$生成。由于$\iota$是李代数的同态，因此它由元素$\iota(x)$生成，且满足$x \in X$。两者$G \circ F$和$F \circ G$都固定了生成元，因此它们是恒等式。
2. 我们有 $j = F \circ \iota$。这里 $\iota$由 @cor:pbw-injective可知是单射，而 $F$是双射。因此 $j$是单射。它的像就是由 $X$生成的子代数。
:::

::: lean thm:pbw-free-envelope
:::

因此我们可以将$[x, [x, y]]$读作$k\langle x, y \rangle$的$xxy - 2xyx + yxx$。

::: example ex:pbw-degree-four (四次方的两字母式)
代入$w = [x, y]$。由雅可比恒等式
$$ [x, [y, w]] - [y, [x, w]] = [[x, y], w] = [w, w] = 0 . $$
所以$\mathcal{L}_4$由$[x, [x, w]]$、$[y, [x, w]]$和$[y, [y, w]]$张成：一个括号$[u, v]$带有$u, v$，次数为$2$，是$0$，在次数$3$处仅有$[x, w]$和$[y, w]$。这三个元素的字母个数不同$x$。它们都不是$0$：其中$xxxy$、$xxyy$和$xyyy$的系数分别为$1$、$-1$和$1$，顺序如此。因此$\dim \mathcal{L}_4 = 3$。
:::

## Witt 的公式

设$X$有$n$个元素，设$\ell_m = \dim \mathcal{L}_m(X)$。计算有序单项式可得所有$\ell_m$。莫比乌斯函数$\mu(d)$在$d$是$s$个不同素数的乘积时为$(-1)^s$，因此$\mu(1) = 1$；当素数的平方整除$d$时为$0$。

::: proposition prop:pbw-witt (Witt 的公式) {lean="none: needs the PBW theorem for free Lie algebras and Möbius inversion; Mathlib does not state Witt's formula"}
设$X$有$n \ge 1$个元素，关于任意域$k$。在整数系数的幂级数中
$$ \prod_{d \ge 1} \frac{1}{(1 - t^d)^{\ell_d}} = \frac{1}{1 - nt} . $$ {#eq:pbw-witt-product}
每项$m \ge 1$
$$ \sum_{d \mid m} d\,\ell_d = n^m \qquad \text{and} \qquad \ell_m = \frac1m \sum_{d \mid m} \mu(d)\, n^{m/d} . $$ {#eq:pbw-witt}
:::

::: proof
*乘积。* 为每个$\mathcal{L}_d(X)$选取一个基。它们共同构成$\mathcal{L}(X)$的一个基，并以任意顺序排列。通过@thm:pbw-theorem，这些有序单项式构成$U(\mathcal{L}(X))$的一个基。与$k\langle X \rangle$的同构将$\mathcal{L}_d(X)$中的元素映射为长度为$d$的词的线性组合。因此，因子次数之和为$m$的有序单项式构成长度为$m$的词的张成空间的一个基。该空间的维数为$n^m$，即@eq:pbw-witt-product右边$t^m$的系数（参见@prop:talg-hilbert-series）。一个有序单项式在每个基元素$b$的指数$a_b \ge 0$处被固定。因此，这类单项式的个数等于$t^m$的系数。
$$ \prod_b (1 + t^{\deg b} + t^{2 \deg b} + \cdots) = \prod_{d \ge 1} \frac{1}{(1 - t^d)^{\ell_d}} . $$
只有形如$d \le m$的有限多个因子对这个系数有影响。

*除数之和。* 对一个幂级数 $F$，其常数项为 $1$，令 $D(F) = tF'/F$。则 $D(FG) = D(F) + D(G)$。我们有 $D(1/(1 - t^d)) = d\,t^d/(1 - t^d)$。将 $D$ 应用于 @eq:pbw-witt-product。模 $t^{m+1}$ 时，仅含 $d \le m$ 的因子有意义，所以
$$ \sum_{d \ge 1} \ell_d\, d\,(t^d + t^{2d} + t^{3d} + \cdots) = nt + n^2t^2 + n^3t^3 + \cdots . $$
左边$t^m$的系数是$d\,\ell_d$在$d$整除$m$时的和。

*反演。* 对于$r > 1$，若具有$s$个不同的质因数，则$\sum_{d \mid r} \mu(d) = \sum_{i=0}^{s} \binom si (-1)^i = (1 - 1)^s = 0$。对于$r = 1$，其和为$1$。所以
$$ \sum_{d \mid m} \mu(d)\, n^{m/d} = \sum_{d \mid m} \mu(d) \sum_{e \mid m/d} e\,\ell_e = \sum_{e \mid m} e\,\ell_e \sum_{d \mid m/e} \mu(d) = m\,\ell_m . $$
:::

对于$n = 2$，这得到$\ell_4 = \tfrac14(16 - 4) = 3$和$\ell_6 = \tfrac16(64 - 8 - 4 + 2) = 9$。在度数$1$到$6$之间的维度是$2, 1, 2, 3, 6, 9$（@fig:pbw-free-dims）。

::: figure fig:pbw-free-dims {fig=a9-pbw-free-dims width=0.8}
二字母自由李代数的齐次部分的维数$\ell_m$为$m = 1, \dots, 6$。每条横线下方的数字$d\,\ell_d$之和是$m$的所有因数$d$的和，即$2^m$。
:::

@eq:pbw-witt中的第一个公式依次找到$\ell_m$，而不需要$\mu$。

::: algorithm alg:pbw-witt (自由李代数的维数)
字母的数量$n$及一个上界$T$。输出：$\ell_1, \dots, \ell_T$。

1. 对于$m = 1, \dots, T$，从$r = n^m$开始。
2. 对每个$m$的约数$d < m$，用$r$减去$d\,\ell_d$。
3. 填入$\ell_m = r/m$。
:::

```go file=examples/A9/pbw/pbw.go region=witt
l := make([]*big.Int, top+1)
power := big.NewInt(1)
for m := 1; m <= top; m++ {
    power.Mul(power, big.NewInt(n)) // n^m, the number of words
    rest := new(big.Int).Set(power)
    for d := 1; d < m; d++ {
        if m%d == 0 { // take away d l_d for the proper divisors
            rest.Sub(rest, new(big.Int).Mul(big.NewInt(int64(d)), l[d]))
        }
    }
    l[m] = rest.Div(rest, big.NewInt(int64(m)))
}
return l
```

::: check chk:pbw-free
1. 当$X$只有一个元素时，$\mathcal{L}(X)$是什么？
2. 求 $\ell_1, \ell_2, \ell_3$ 对 $n = 3$ 的导数。
3. 将$[y, [x, y]]$用$k\langle x, y \rangle$中的词语组合表示出来。
:::
