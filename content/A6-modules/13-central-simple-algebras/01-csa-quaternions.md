---
title: 四元数代数
---

本章中$k$是一个域，未作说明时，代数指$k$（@def:tnsm-algebra）上的有限维代数。本节对每对非零的$a, b \in k$构造一个代数，类似于哈密顿四元数$\mathbb{H}$（@sec:rng-examples）。

## 代数 (a, b)

本节中$1 + 1 \neq 0$在$k$。A4 写出$k$表示哈密顿积$ij$。这里$k$是域，因此我们写出$ij$表示该积。

::: definition def:csa-quaternion-algebra (四元数代数)
设$a, b \in k$非零，令$q(x, y) = ax^2 + by^2$定义在$k^2$上。**四元数代数**$(a, b)_k$是 Clifford 代数$\operatorname{Cl}(k^2, q)$（@def:talg-clifford-algebra）。我们用$i$和$j$表示$k^2$的基向量$e_1$和$e_2$的像。
:::

::: lean def:csa-quaternion-algebra
:::

这里$B_q(e_1, e_2) = q(1, 1) - q(1, 0) - q(0, 1) = 0$，所以$e_1, e_2$是正交基。由@thm:talg-clifford-dimension，四个元素$1, i, j, ij$是$(a, b)_k$的一组基，而@eq:talg-clifford-rule给出
$$ i^2 = a, \qquad j^2 = b, \qquad ji = -ij . $$ {#eq:csa-quaternion-rules}
例如，$(ij)^2 = ijij = -i^2j^2 = -ab$和$(ij)i = -i^2 j = -aj$。@fig:csa-quaternion-table列出了全部内容。

::: figure fig:csa-quaternion-table {fig=a6-csa-quaternion-table width=0.72}
$(a, b)_k$在基$1, i, j, ij$下的乘法表。第$x$行第$y$列的项是乘积$xy$。非对角线上，$i$、$j$、$ij$中两两反交换。对角线上是平方$a$、$b$和$-ab$。
:::

对于$k = \mathbb{R}$和$a = b = -1$，规则是哈密顿规则@eq:rng-hamilton-rules，以及$(-1, -1)_{\mathbb{R}} \cong \mathbb{H}$由@prop:talg-clifford-quaternions得出。克利福德代数在@def:talg-clifford-algebra之后的性质给出了从$(a, b)_k$的映射。

::: lemma lem:csa-quaternion-maps (从四元数代数出发的映射)
设$B$是一个代数，$u, w \in B$满足$u^2 = a$、$w^2 = b$和$wu = -uw$。则存在唯一的代数同态$\varphi : (a, b)_k \to B$，满足$\varphi(i) = u$和$\varphi(j) = w$。
:::

::: proof
设$f : k^2 \to B$是线性映射，满足$f(e_1) = u$和$f(e_2) = w$。则$f(x, y)^2 = x^2u^2 + xy(uw + wu) + y^2w^2 = ax^2 + by^2 = q(x, y)$。因此$f$恰好延拓为唯一的同态$\operatorname{Cl}(k^2, q) \to B$。
:::

::: lean lem:csa-quaternion-maps
:::

## 范数

对于$x = x_0 + x_1 i + x_2 j + x_3 ij$，其共轭是$\bar x = x_0 - x_1 i - x_2 j - x_3 ij$，且**四元数的模**$x$是$N(x) = x \bar x$。将$x = x_0 + v$表示为$v = x_1 i + x_2 j + x_3 ij$。然后得到$\bar x = x_0 - v$和$x \bar x = x_0^2 - v^2 = \bar x x$。在$v^2$中，交叉项相互抵消，因为$i$、$j$、$ij$中的两个不同基向量彼此反交换。所以
$$ N(x) = x\bar x = \bar x x = x_0^2 - a x_1^2 - b x_2^2 + ab x_3^2 . $$ {#eq:csa-norm}
以坐标为变量时，$N$是$k^4$上的二次型，即$(a, b)_k$的范数型。

::: proposition prop:csa-quaternion-norm (四元数的范数) {lean="none: this library has stated only part 1, on products, not the units and the division ring"}
设 $x, y \in (a, b)_k$。

1. $\overline{xy} = \bar y \bar x$ 和 $N(xy) = N(x)N(y)$。
2. 元素$x$是单位当且仅当$N(x) \neq 0$，此时$x^{-1} = N(x)^{-1} \bar x$。
3. 代数$(a, b)_k$是除环当且仅当$N(x) = 0$仅对$x = 0$成立。
:::

::: proof
1. $\overline{xy} = \bar y \bar x$两边关于$x$和$y$都是双线性的，因此只需考虑基向量的情况。若$x$或$y$为$1$，则两边相等。设$x, y \in \{i, j, ij\}$，于是有$\bar x = -x$和$\bar y = -y$。若$x = y$，则有$x^2 \in k$和$\overline{x^2} = x^2 = \bar x \bar x$。若$x \neq y$，则$xy = -yx$是第三个基向量的倍数，故$\overline{xy} = -xy = yx = \bar y \bar x$。现在有$N(xy) = xy\bar y \bar x = x N(y) \bar x = N(x)N(y)$，因为$N(y) \in k$与$x$可交换。
2. 若$N(x) \neq 0$，则$x \cdot N(x)^{-1}\bar x = 1 = N(x)^{-1}\bar x \cdot x$由@eq:csa-norm得。若$xy = 1$，则$N(x)N(y) = N(1) = 1$由第1部分得，故$N(x) \neq 0$。
3. 这由第2部分得出。
:::

::: example ex:csa-hamilton (四元数中的逆元)
在$\mathbb{H} = (-1, -1)_{\mathbb{R}}$中，范数为$x_0^2 + x_1^2 + x_2^2 + x_3^2$，见@eq:rng-quaternion-norm。它仅在$x = 0$时为$0$，因此$\mathbb{H}$是除环。对$x = 1 + i + j$，我们得到$N(x) = 3$和
$$ (1 + i + j)^{-1} = \tfrac{1}{3}(1 - i - j) . $$
相同的范数表明$(-1, -1)_{\mathbb{Q}}$是一个除环。
:::

对于$(1, 1)_{\mathbb{R}}$，范数是$x_0^2 - x_1^2 - x_2^2 + x_3^2$，且$N(1 + i) = 0$。所以$1 + i$不是单位元，且$(1 + i)(1 - i) = 1 - i^2 = 0$。@fig:csa-norm比较了纯四元数$x_1 i + x_2 j + x_3 ij$上的两种范数形式。

::: figure fig:csa-norm {fig=a6-csa-norm width=0.9}
纯四元数上的范数$v = x_1 i + x_2 j + x_3 ij$。左图：在$(-1, -1)_{\mathbb{R}}$中，$N(v) = x_1^2 + x_2^2 + x_3^2$，且满足$N(v) = 1$的元素构成单位球面。右图：在$(1, 1)_{\mathbb{R}}$中，$N(v) = x_3^2 - x_1^2 - x_2^2$，且满足$N(v) = 0$的元素构成锥面。该锥面上的每个非零点都是零因子。
:::

## 除环或矩阵环

::: proposition prop:csa-quaternion-simple (两种四元数代数) {lean="none: the center, the simplicity and the split test need a case analysis on the standard basis, a long computation that is not in Lean yet"}
$(a, b)_k$的中心是$k$，且$(a, b)_k$是单环。它是除环，或同构于$M_2(k)$。它同构于$M_2(k)$当且仅当存在某个$x \neq 0$使$N(x) = 0$成立。
:::

::: proof
设$x = x_0 + x_1 i + x_2 j + x_3 ij$。由表可知，$ix - xi = 2x_2\, ij + 2ax_3\, j$和$jx - xj = -2x_1\, ij - 2bx_3\, i$。由于$2 \neq 0$、$a \neq 0$和$b \neq 0$，中心里的元素满足$x_1 = x_2 = x_3 = 0$。因此，中心是$k$。

为证明单性，参照@sec:artw-wedderburn中对$\mathbb{H}_p$的证明，取一般的$a, b$。设$J$为一个理想，且$0 \neq x \in J$。先用$i$共轭，再用$j$共轭，得$4x_0 \in J$。元素$xi$、$xj$和$x\,ij$在$1$处的系数分别为$ax_1$、$bx_2$和$-abx_3$，因此$4ax_1, 4bx_2, 4abx_3 \in J$。其中有一个非零，所以$J$包含一个单位元，从而$J = (a, b)_k$。

所以$(a, b)_k$是单环，维数为$4$，中心含$k$。由@sec:artw-wedderburn中的计数，它是除环或$M_2(k)$。由@prop:csa-quaternion-norm，除环对每个$x \neq 0$都满足$N(x) \neq 0$。在$M_2(k)$中，矩阵$E_{11} \neq 0$不是单位元。因此在情形$(a, b)_k \cong M_2(k)$下，映射到$E_{11}$的元素$x$不是单位元，且$N(x) = 0$。
:::

::: example ex:csa-one-b (代数$(1, b)_k$是矩阵环)
在$M_2(k)$中令
$$ I = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad J = \begin{bmatrix} 0 & b \\ 1 & 0 \end{bmatrix}, \qquad IJ = \begin{bmatrix} 0 & b \\ -1 & 0 \end{bmatrix} = -JI . $$
则$I^2 = 1$且$J^2 = b$，所以由@lem:csa-quaternion-maps得到$\varphi : (1, b)_k \to M_2(k)$，其中$\varphi(i) = I$、$\varphi(j) = J$。像包含$E_{11} = \frac{1}{2}(1 + I)$、$E_{22} = \frac{1}{2}(1 - I)$、$E_{12} = \frac{1}{2b}(J + IJ)$和$E_{21} = \frac{1}{2}(J - IJ)$。所以$\varphi$是满射；又因两边维数都是$4$，它是同构。元素$1 + i$的范数为$1 - 1 = 0$，且$\varphi(1 + i) = 2E_{11}$。
:::

## 模素数的四元数

设$p$为奇素数。@sec:artw-wedderburn表明，由零因子可知$\mathbb{H}_p = (-1, -1)_{\mathbb{F}_p}$是$M_2(\mathbb{F}_p)$。$x^2 + y^2 + 1$在$\mathbb{F}_p$中的零点给出显式矩阵；@sec:csa-little-wedderburn通过计数表明，对每个$p$都存在这样的零点。对于这样的$x, y$，由@eq:csa-norm，元素$x + yi + j$的范数为$0$。令
$$ I = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad J = \begin{bmatrix} x & y \\ y & -x \end{bmatrix}, \qquad IJ = \begin{bmatrix} -y & x \\ x & y \end{bmatrix} = -JI . $$ {#eq:csa-fp-matrices}
然后 $I^2 = -1$ 和 $J^2 = (x^2 + y^2) \cdot 1 = -1$。所以 @lem:csa-quaternion-maps 给出 $\varphi : (-1, -1)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$，由 @prop:csa-quaternion-simple 可知是单射，由于两边维数均为 $4$，故为同构。

对于$p = 3$取$x = y = 1$；对于$p = 5$取$x = 0$，$y = 2$；对于$p = 7$取$x = 2$，$y = 3$。这得到
$$ J_3 = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}, \qquad J_5 = \begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix}, \qquad J_7 = \begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix} . $$
@fig:csa-norm-mod-p标出这三个素数对应的$x^2 + y^2 + 1$的所有零点。当$p \equiv 1 \pmod 4$时，共有$p - 1$个；当$p \equiv 3 \pmod 4$时，共有$p + 1$个；@exr:csa-count-zeros要求给出证明。

::: figure fig:csa-norm-mod-p {fig=a6-csa-norm-mod-p width=0.95}
$\mathbb{F}_p^2$中满足$x^2 + y^2 + 1 = 0$的点$(x, y)$，分别对应$p = 3$、$5$和$7$。它们分别有$4$、$4$和$8$个。每个点都给出$(-1, -1)_{\mathbb{F}_p}$的范数形式的一个零点$x + yi + j$，以及矩阵@eq:csa-fp-matrices。带圈的点是正文所用的那个。
:::

## 在四元数代数中计算

::: algorithm alg:csa-quaternion (四元数代数中的运算)
输入：坐标满足$1 + 1 \neq 0$的非零$a, b \in k$，以及按基$1, i, j, ij$的坐标给出的$x, y \in (a, b)_k$。输出：$xy$、$N(x)$，以及$N(x) \neq 0$时的$x^{-1}$。

1. 令$xy = \sum_{s, t} x_s y_t\, e_s e_t$，其中$e_0, \dots, e_3$是基$1, i, j, ij$，每个$e_s e_t$由@fig:csa-quaternion-table查得
2. 令$N(x) = x_0^2 - ax_1^2 - bx_2^2 + abx_3^2$，并用步骤1检验$x\bar x = N(x)$
3. 若$N(x) = 0$，停止：$x$不是单位；否则置$x^{-1} = N(x)^{-1}\bar x$，检验$xx^{-1} = x^{-1}x = 1$，并返回
:::

::: lean alg:csa-quaternion
:::

第2步和第3步是@prop:csa-quaternion-norm。函数`Mul`、`Norm`和`Inv`来自`examples/A6/quaternion`，它们在$\mathbb{Q}$上和$\mathbb{F}_p$上满足该结论。按坐标收集的乘积为

```go file=examples/A6/quaternion/quaternion.go region=mul
ab := m(a, b)
c0 := f.Add(f.Add(m(x[0], y[0]), m(a, m(x[1], y[1]))),
    f.Sub(m(b, m(x[2], y[2])), m(ab, m(x[3], y[3]))))
c1 := f.Add(f.Add(m(x[0], y[1]), m(x[1], y[0])),
    m(b, f.Sub(m(x[3], y[2]), m(x[2], y[3]))))
c2 := f.Add(f.Add(m(x[0], y[2]), m(x[2], y[0])),
    m(a, f.Sub(m(x[1], y[3]), m(x[3], y[1]))))
c3 := f.Add(f.Add(m(x[0], y[3]), m(x[3], y[0])),
    f.Sub(m(x[1], y[2]), m(x[2], y[1])))
return Q[E]{c0, c1, c2, c3}
```

在求出$N(x)$并求逆后，逆为

```go file=examples/A6/quaternion/quaternion.go region=inv
c := h.Conj(x)
var y Q[E]
for t := range 4 {
    y[t] = h.F.Mul(c[t], ninv)
}
one := h.Elem(1, 0, 0, 0)
if !h.Equal(h.Mul(x, y), one) || !h.Equal(h.Mul(y, x), one) {
    return Q[E]{}, errors.New("quaternion: the inverse does not check")
}
```

::: check chk:csa-quaternions
1. 在$(2, 3)_{\mathbb{Q}}$中，求$(i + j)^2$和$N(1 + i + j)$。
2. 求$2 + ij$在$\mathbb{H}$中的逆元。
3. $(-1, 1)_{\mathbb{Q}}$是一个除环吗？
:::
