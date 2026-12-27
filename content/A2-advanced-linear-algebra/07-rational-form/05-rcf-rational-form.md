---
title: 有理标准形
---

现在我们来证明：不变因子决定相似。证明从矩阵$xI - A$读出模$V_A$。由$n$个多项式组成的列向量空间$F[x]^n$是$F[x]$上的模，多项式乘列向量按分量逐一计算。它是$F$上的无限维向量空间，以$x^k e_i$为基。

::: lemma lem:rcf-presentation ($V_A$的一个表现) {lean="none: Mathlib has the module over F[x] given by an operator, but not this presentation by the matrix x I minus A"}
设$A$是$F$上的$n \times n$矩阵，并定义$\varphi: F[x]^n \to F^n$如下：
$$ \varphi(f_1, \dots, f_n) = f_1(A) e_1 + \dots + f_n(A) e_n . $$
则$\varphi$是线性的且是满射，$\varphi(x f) = A \varphi(f)$，而$\varphi$的核是$(xI - A) F[x]^n$，即由满足$g$的列$(xI - A) g$组成的集合，其中列向量属于$F[x]^n$。因此$V_A$作为模与商模$F[x]^n / (xI - A) F[x]^n$同构。
:::

::: proof
线性和$\varphi(xf) = A\varphi(f)$是显然的，常数列被映到$F^n$上。矩阵$xI - A$的第$j$列是$x e_j - \sum_i a_{ij} e_i$，而$\varphi$将它映到$A e_j - \sum_i a_{ij} e_i = 0$。由于$\varphi(xf) = A\varphi(f)$，$\varphi$也使这些列的每个多项式倍数为零，因此$(xI - A)F[x]^n \subseteq \ker \varphi$。

反向地，设 $K = (xI - A)F[x]^n$。模 $K$，我们可以将 $x e_j$ 替换为常数列 $\sum_i a_{ij} e_i$。对最高次项重复此操作。则每个 $f$ 模 $K$ 同余于常数列 $c$，且 $\varphi(f) = \varphi(c) = c$。所以若 $\varphi(f) = 0$，则 $c = 0$ 和 $f$ 属于 $K$。第一个同态基本定理（@thm:quo-first-isomorphism）给出同构，且它保持 $x$，因为 $\varphi$ 保持。
:::

所以矩阵$xI - A$描述了这个模：$F[x]^n$给出了生成元$e_1, \dots, e_n$，而矩阵$xI - A$的列给出了这些生成元之间的关系。初等运算会改变生成元和关系，但不会改变这个模。

::: definition def:rcf-rational-form (有理标准形)
如果一个矩阵是$C(d_1) \oplus C(d_2) \oplus \dots \oplus C(d_s)$，其中$d_1, \dots, d_s$是次数至少为$1$的首一多项式，且$d_1 \mid d_2 \mid \dots \mid d_s$，就称它具有**有理标准形**。
:::

::: lean def:rcf-rational-form
:::

::: theorem thm:rcf-rational-form (有理标准形) {lean="none: Mathlib has the structure theorem for finitely generated torsion modules over a principal ideal domain, but not the invariant factors of a matrix or the rational canonical form"}
设$A$是$F$上的$n \times n$矩阵，其不变因子为$d_1 \mid \dots \mid d_s$。则$A$与$C(d_1) \oplus \dots \oplus C(d_s)$相似，且不与任何其他有理标准形矩阵相似。此外$m_A = d_s$和$\chi_A = d_1 \cdots d_s$。
:::

::: proof
设$P(xI - A)Q = D = \operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$。映射$f \mapsto Pf$是$F[x]^n$到自身的模同构，其逆映射为$f \mapsto P^{-1} f$。它将$(xI - A)F[x]^n$映到$P(xI - A)F[x]^n = P(xI - A)Q F[x]^n = D F[x]^n$，因为$Q$把$F[x]^n$映到自身。所以由@lem:rcf-presentation，
$$ V_A \cong F[x]^n / D F[x]^n . $$
列$Dg$是指其第$i$个分量是$D$的对角元$i$的倍数的那些列。因此商模按分量分裂为商模$F[x]/(1) = 0$和$F[x]/(d_i)$的直和。由@prop:quo-polys-mod-p知，$F[x]/(d_i)$有基$1, x, \dots, x^{k-1}$，其中$k = \deg d_i$。乘以$x$把每个基向量映到下一个，并把$x^{k-1}$映到$x^k$，它在模$d_i$下等于$-a_0 - a_1 x - \dots - a_{k-1} x^{k-1}$。所以它的矩阵是$C(d_i)$，且
$$ V_A \cong V_{C(d_1)} \oplus \dots \oplus V_{C(d_s)} = V_R, \qquad R = C(d_1) \oplus \dots \oplus C(d_s). $$
由@prop:rcf-dictionary的第3部分可知，$A$与$R$相似。

如果$A$也与有理标准形矩阵$C(e_1) \oplus \dots \oplus C(e_t)$相似，则由@prop:rcf-similar-same和@prop:rcf-block-companion可知，$A$的不变因子为$e_1, \dots, e_t$。因此$t = s$，且$e_i = d_i$。

乘积公式为 @eq:rcf-product。块对角矩阵的最小多项式是其各块最小多项式的最小公倍数。由 @thm:rcf-cyclic-companion可知，各块具有 $m = d_i$。$d_1 \mid \dots \mid d_s$的最小公倍数是 $d_s$。
:::

因此，不变因子是相似性的完整不变量，有理标准形是每个相似类中选定的一个矩阵。

::: theorem thm:rcf-similarity (相似性检验) {lean="none: Mathlib has no invariant factors of a matrix and no rational canonical form"}
对于$F$上的$n \times n$矩阵$A$和$B$，下列条件等价：

1. $A$和$B$相似；
2. $xI - A \approx xI - B$在$F[x]$上等价；
3. $A$和$B$具有相同的不变因子；
4. $A$和$B$具有相同的有理标准型。
:::

::: proof
1 由@prop:rcf-similar-same推出 2。2 由Smith标准形的唯一性推出 3，3 由定义推出 4。若 4 成立，则$A$与$B$相似于同一矩阵，因而彼此相似（A1，@prop:similar-equivalence）。
:::

::: corollary cor:rcf-cyclic-test (循环算子) {lean="none: Mathlib has no invariant factors of an operator, and the proof needs the rational canonical form"}
一个算子$T$是循环的，当且仅当$m_T = \chi_T$，即当$T$只有一个不变因子。
:::

::: proof
如果$T$有一个不变因子$d_1$，则$T$在某个基下具有矩阵$C(d_1)$，因此该基下的$e_1$是循环向量。如果$T$是循环的，则$m_T = \chi_T$由@thm:rcf-cyclic-companion得出。如果$m_T = \chi_T$，则$d_s = d_1 \cdots d_s$，所以$s = 1$。
:::

::: example ex:rcf-rational-jordan (有理标准形)
$J = J_2(2) \oplus J_1(2)$具有不变因子$x - 2$和$(x - 2)^2 = x^2 - 4x + 4$（@ex:rcf-invariant-jordan）。所以
$$ J \sim C(x - 2) \oplus C(x^2 - 4x + 4) = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & -4 \\ 0 & 1 & 4 \end{bmatrix}. $$
它不是循环的：$m_J = (x - 2)^2$和$\chi_J = (x - 2)^3$。
:::

有了Smith标准形，算法就很简短。有理标准形把各不变因子的伴随矩阵放在对角线上。

::: algorithm alg:rcf-rational-form (有理标准形)
1. 用@alg:rcf-smith计算$xI - A$的Smith型。
2. 保留次数至少为$1$的对角元素：即不变因子
3. 返回它们的伴随矩阵的块对角矩阵
:::

```go file=examples/A2/smith/smith.go region=rational
var blocks []minpoly.Matrix
for _, f := range InvariantFactors(a) {
    blocks = append(blocks, Companion(f))
}
return BlockDiagonal(blocks)
```

相似性检验只比较两个多项式列表。它不会找矩阵$S$使$B = SAS^{-1}$成立。要找一个，需用$S_A^{-1} A S_A = R = S_B^{-1} B S_B$从循环向量出发计算$S_A$和$S_B$，如@ex:rcf-cyclic-three所示。然后$S = S_B S_A^{-1}$。

::: algorithm alg:rcf-similarity-test (相似性检验)
1. 如果大小不同，返回 false
2. 求$A$和$B$的不变因子。
3. 当且仅当两个列表相等时，返回 true。
:::

```go file=examples/A2/smith/smith.go region=similar
if len(a) != len(b) {
    return false
}
fa, fb := InvariantFactors(a), InvariantFactors(b)
if len(fa) != len(fb) {
    return false
}
for i := range fa {
    if !poly.Equal(fa[i], fb[i]) {
        return false
    }
}
return true
```

::: pitfall pit:rcf-same-min-char (相同的 m 与相同的 χ 并不够)
当$n \leq 3$时，$m_A$和$\chi_A$决定不变因子，因此也决定相似性。从$n = 4$起则不再如此。矩阵$J_2(0) \oplus J_2(0)$和$J_2(0) \oplus J_1(0) \oplus J_1(0)$都具有$m = x^2$和$\chi = x^4$。它们的不变因子是$x^2, x^2$和$x, x, x^2$。
:::

::: check chk:rcf-rational-form
求$\operatorname{diag}(1, 1, 2)$的不变因子及其有理标准型。它是否是循环矩阵？
:::
