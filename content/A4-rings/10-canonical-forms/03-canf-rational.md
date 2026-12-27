---
title: 有理标准形
---

现在我们将第9章的结构定理应用于$V_A$。环$F[x]$是主理想整环，而$V_A$是有限生成的，所以可以使用@thm:snf-structure。A2 中的有理标准形，就是该定理在其所建议的基下的结论。

::: definition def:canf-rational-form (矩阵的有理形式)
设$A$是域$F$上的$n \times n$矩阵，其不变因子为$d_1 \mid d_2 \mid \dots \mid d_s$，即$xI - A$的 Smith 标准形中次数至少为$1$的首一对角元。矩阵
$$ R(A) = C(d_1) \oplus C(d_2) \oplus \dots \oplus C(d_s) $$
是$A$的有理标准形。这里$C(d)$是 A2 中@def:rcf-companion的伴随矩阵，对角线下方的元素为1，最后一列为$d = x^k + a_{k-1}x^{k-1} + \dots + a_0$对应的$-a_0, \dots, -a_{k-1}$。
:::

::: lean def:canf-rational-form
:::

第一步是单个循环直和项的基。

::: lemma lem:canf-companion-basis (循环模及其伴随矩阵)
设$d = x^k + a_{k-1}x^{k-1} + \dots + a_0$是首一多项式，次数为$k \geq 1$，令$\bar f$是$f$在$F[x]/(d)$中的类。这些类$\bar 1, \bar x, \dots, \bar x^{k-1}$构成$F[x]/(d)$在$F$上的一组基。在此基下，乘以$x$所对应的矩阵为$C(d)$。
:::

::: proof
每一个$f$除以$d$时，余式$r$的次数小于$k$，且$\bar f = \bar r$，因此这些类张成。若$c_0 \bar 1 + \dots + c_{k-1}\bar x^{k-1} = 0$，则$d$整除一个次数小于$k$的多项式，因此该多项式是$0$，从而所有$c_i = 0$。乘以$x$将$\bar x^{i}$映到$\bar x^{i+1}$（当$i < k - 1$时）：这些就是对角线以下的1。它将$\bar x^{k-1}$映到$\bar x^k = -a_0 \bar 1 - \dots - a_{k-1}\bar x^{k-1}$，即最后一列。
:::

::: lean lem:canf-companion-basis
:::

::: theorem thm:canf-rational (有理标准形)
对域$F$上的$A$$n \times n$矩阵，设其不变因子为$d_1 \mid \dots \mid d_s$，则
$$ V_A \cong F[x]/(d_1) \oplus \dots \oplus F[x]/(d_s) $$
作为$F[x]$-模，且$A$与$R(A)$相似。若$A$与$C(e_1) \oplus \dots \oplus C(e_t)$相似，其中$e_i$是次数至少为$1$的首一多项式，且$e_1 \mid \dots \mid e_t$，则$t = s$，并且对每个$i$，有$e_i = d_i$。
:::

::: proof
由@thm:canf-presentation可知，$xI - A$给出$V_A$的一个表示。其Smith标准形$\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$同样给出$V_A$的一个表示（@prop:modh-change-presentation）。所以
$$ V_A \cong \big(F[x]/(1)\big)^{n - s} \oplus F[x]/(d_1) \oplus \dots \oplus F[x]/(d_s) , $$
并且 $F[x]/(1) = 0$。把各直和项的@lem:canf-companion-basis中的基合并起来。得到的是$V_A$在$F$上的一组基，且$x$在此基上的作用为$R(A)$。现在$x$在$V_A$上的作用为$A$，所以$A$和$R(A)$是同一算子在两组基下的矩阵，因而相似。

再证唯一性。设$A$与$B = C(e_1) \oplus \dots \oplus C(e_t)$相似。则$V_A \cong V_B$（由@prop:modh-operator-presentation，或直接：由$S$和$B = S^{-1}AS$得到从$V_B$到$V_A$的同构$v \mapsto Sv$）。由@lem:canf-companion-basis得$V_B \cong F[x]/(e_1) \oplus \dots \oplus F[x]/(e_t)$。由于各$e_i$的次数至少为$1$，它们都不是单位。所以两个列表都是同一个模的不变因子，由@thm:snf-uniqueness得$t = s$和$e_i = d_i$，因为两个列表都是首一的。
:::

这是A2中的@thm:rcf-rational-form。存在性部分就是A2的证明，只是改用模的语言表述。唯一性部分是新的：A2借助矩阵$xI - A$的余子式来证明，这里则借助模$V_A$的@thm:snf-uniqueness来证明，完全不涉及矩阵。用@thm:snf-elementary代替@thm:snf-structure作同样的论证，就得到A2的初等因子形式（@thm:rcf-elementary-form）：$A$相似于其各个初等因子$q$对应的$C(q)$的直和。

::: example ex:canf-rational (同一矩阵的两个分块形式)
设$\mathbb{Q}$上的$B = I_2 \oplus \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$是$4$阶的，则$xI - B$是$\operatorname{diag}(x - 1, x - 1)$并排一个行列式为$x^2 + 1$的$2 \times 2$分块，该分块含有一个单位元。因此$xI - B$等价于$\operatorname{diag}(1, x - 1, x - 1, x^2 + 1)$。这个对角阵还不是Smith标准形，因为$x - 1$不整除$x^2 + 1$。由@prop:snf-crt-split可得，
$$ V_B \cong \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x^2 + 1) \cong \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/\big((x - 1)(x^2 + 1)\big) . $$
所以初等因子是$x - 1$、$x - 1$、$x^2 + 1$，不变因子是$d_1 = x - 1$和$d_2 = (x - 1)(x^2 + 1) = x^3 - x^2 + x - 1$。@fig:canf-companion-blocks画出了这两种形式：
$$ R(B) = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 1 & 0 & -1 \\ 0 & 0 & 1 & 1 \end{pmatrix} , \qquad C(x - 1) \oplus C(x - 1) \oplus C(x^2 + 1) = B . $$
:::

::: figure fig:canf-companion-blocks {fig=a4-canf-companion-blocks width=0.9}
@ex:canf-rational中矩阵$B$的两个分块形式。左图：有理标准形$C(x - 1) \oplus C(x^3 - x^2 + x - 1)$，每个不变因子对应一个分块。右图：初等因子形式$C(x - 1) \oplus C(x - 1) \oplus C(x^2 + 1)$，每个初等因子对应一个分块。
:::

这个证明也是一种算法。用@alg:snf-smith在$F[x]$上计算$xI - A$的Smith标准形，保留次数至少为$1$的对角元，再写出它们的伴随矩阵。

::: algorithm alg:canf-rational (有理标准形)
输入：$\mathbb{Q}$上的$n \times n$矩阵$A$。输出：$A$的不变因子$d_1 \mid \dots \mid d_s$和矩阵$R(A)$。

1. 在$\mathbb{Q}[x]$上构造矩阵$xI - A$
2. 用@alg:snf-smith求它的Smith标准形$\operatorname{diag}(e_1, \dots, e_n)$，其中各$e_i$都是首一的
3. 按顺序设$d_1, \dots, d_s$为次数至少为$1$的各个$e_i$
4. 对每个$i$，写出$C(d_i)$
5. 返回 $d_1, \dots, d_s$ 和 $C(d_1) \oplus \dots \oplus C(d_s)$
:::

程序包`examples/A4/canonical`实现了这个算法。它在第2步调用第9章中的环`smith.QX`上的`smith.Smith`。它的测试取随机矩阵$A$和随机的可逆矩阵$S$，并检验$SAS^{-1}$与$A$具有相同的不变因子，它们的乘积为$\det(xI - A)$，且$A$与$R(A)$相似。

```go file=examples/A4/canonical/canonical.go region=rational
// InvariantFactors returns the invariant factors d_1 | d_2 | ... | d_s of a:
// the monic diagonal entries of degree at least 1 of the Smith normal form
// of x I - a over Q[x].
func InvariantFactors(a Matrix) []smith.Poly {
    var ds []smith.Poly
    for _, d := range smith.Smith[smith.Poly](smith.QX{}, CharMatrix(a)).Diagonal() {
        if d.Deg() >= 1 {
            ds = append(ds, d)
        }
    }
    return ds
}

// Companion returns the companion matrix of a monic polynomial p of degree
// d >= 1: ones below the diagonal and -a_0, ..., -a_{d-1} in the last column.
func Companion(p smith.Poly) Matrix {
    d := p.Deg()
    c := Zero(d)
    for i := 1; i < d; i++ {
        c[i][i-1].SetInt64(1)
    }
    for i := range d {
        c[i][d-1].Neg(p[i])
    }
    return c
}

// BlockDiagonal returns the block diagonal matrix with the given blocks.
func BlockDiagonal(blocks []Matrix) Matrix {
    n := 0
    for _, b := range blocks {
        n += len(b)
    }
    m := Zero(n)
    at := 0
    for _, b := range blocks {
        for i := range b {
            for j := range b {
                m[at+i][at+j].Set(b[i][j])
            }
        }
        at += len(b)
    }
    return m
}

// Rational returns the rational canonical form of a, the block diagonal
// matrix C(d_1) + ... + C(d_s) of the companion matrices of its invariant
// factors.
func Rational(a Matrix) Matrix {
    var blocks []Matrix
    for _, d := range InvariantFactors(a) {
        blocks = append(blocks, Companion(d))
    }
    return BlockDiagonal(blocks)
}
```

::: check chk:canf-rational
1. 写出一个具有不变因子$x - 2$、$x - 2$和$(x - 2)(x^2 + 3)$的$5 \times 5$矩阵$A$的$R(A)$。
2. 矩阵$A$满足$R(A) = A$。关于$A$，你能得出什么结论？
3. $F$上哪些$2 \times 2$矩阵有两个不变因子？
:::
