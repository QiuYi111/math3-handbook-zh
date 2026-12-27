---
title: 阿贝尔范畴中的复形
---

## 复形的范畴

在本书中，$\mathcal{A}$是一个阿贝尔范畴，例如环的左模。第一个定义要求更少。

::: definition def:chcx-complex (复形与复形的态射)
设$\mathcal{A}$为一个加法范畴。在$\mathcal{A}$中的**余链复形**$C$是一族对象$C^i$和态射$d^i\colon C^i \to C^{i+1}$，对所有$i \in \mathbb{Z}$，满足$d^{i+1} d^i = 0$（对每一个$i$）。这些$d^i$称为*微分*。**复形之间的态射**$f\colon A \to B$是一族态射$f^i\colon A^i \to B^i$，满足$f^{i+1} d_A^i = d_B^i f^i$（对每一个$i$）。$\mathcal{A}$中的复形及其态射构成一个范畴$\mathsf{Ch}(\mathcal{A})$。
:::

::: lean def:chcx-complex
:::

我们用$d$表示每一个微分，此时两个条件写成$d^2 = 0$和$fd = df$。当次数有影响时，我们用$C^\bullet$表示$C$。微分将次数提高$1$。链复形（如A6所示）满足$d_i\colon C_i \to C_{i-1}$，并降低次数。通过如下规则可将其读作余链复形：
$$ C^i = C_{-i} . $$ {#eq:chcx-index}
所以填满的三角形，其面在$-2$度，其边在$-1$度，其顶点在$0$度。从这里开始，一个*复形*是一个余链复形。

一个复形是*从下有界*的，当且仅当对所有足够小的$i$，$C^i = 0$成立；是*从上有界*的，当且仅当对所有足够大的$i$，$C^i = 0$成立；是*有界的*，当且仅当两者都成立。完整的子范畴是$\mathsf{Ch}^+(\mathcal{A})$、$\mathsf{Ch}^-(\mathcal{A})$和$\mathsf{Ch}^b(\mathcal{A})$。$\mathcal{A}$中的对象$M$也是一个复形，它在$0$度为$M$，在其余所有度处为$0$。

## 上同调

::: definition def:chcx-cohomology (复形的上同调)
设$C$是阿贝尔范畴中的一个复形。次数为$i$的*余循环*和*上边缘*是子对象
$$ Z^i(C) = \ker d^i, \qquad B^i(C) = \operatorname{im} d^{i-1} $$
的$C^i$。由于$d^i d^{i-1} = 0$，$B^i(C) \subseteq Z^i(C)$。$C$在$i$度上的*上同调*是$H^i(C) = Z^i(C)/B^i(C)$。当$H^i(C) = 0$对每一个$i$成立时，复形$C$是**无环复形**。
:::

::: lean def:chcx-cohomology
:::

所以$C$是无环的，当且仅当它是正合序列。对于链复形，$H_i(C) = H^{-i}(C)$。态射$f\colon A \to B$将$Z^i(A)$映射到$Z^i(B)$，并将$B^i(A)$映射到$B^i(B)$，因此它诱导出$H^i(f)\colon H^i(A) \to H^i(B)$，而$H^i$是加法函子$\mathsf{Ch}(\mathcal{A}) \to \mathcal{A}$。@fig:chcx-anatomy展示了各个部分如何相互包含。它们通过短正合序列连接
$$ 0 \to Z^i(C) \to C^i \to B^{i+1}(C) \to 0, \qquad 0 \to B^i(C) \to Z^i(C) \to H^i(C) \to 0 . $$ {#eq:chcx-two-sequences}

::: figure fig:chcx-anatomy {fig=a10-chcx-anatomy width=0.95}
一个复形的三个项。每根条都是一个对象$C^i$。上边缘$B^i$位于余循环$Z^i$内部，两者之间的彩色部分是上同调$H^i$。微分消去$Z^i$，并将其余的$C^i$映射到$B^{i+1}$。
:::

上同调也是一个核。微分诱导出一个态射 $C^i/B^i(C) \to Z^{i+1}(C)$，且该序列
$$ 0 \to H^i(C) \to C^i/B^i(C) \to Z^{i+1}(C) \to H^{i+1}(C) \to 0 $$ {#eq:chcx-four-term}
是精确的。中间态射的核是$Z^i(C)/B^i(C)$，它的像是$B^{i+1}(C)$，它的余核是$Z^{i+1}(C)/B^{i+1}(C)$。在反范畴中，核与余核互换位置。所以$H^i(C)$无论是在$\mathcal{A}$还是在$\mathcal{A}^{\mathrm{op}}$中计算，都是同一个对象，关于上同调的每一个陈述都有其对偶。

::: example ex:chcx-small (三项复形)
设$C$为在$0, 1, 2$度中的$0 \to \mathbb{Z} \to \mathbb{Z}^2 \to \mathbb{Z} \to 0$，满足$d(n) = (2n, 2n)$和$d(u, v) = 3u - 3v$。那么$d^2 = 0$。$Z^0 = 0$，因此$H^0 = 0$。$Z^1$由$(2n, 2n)$的$(u, u)$和$B^1$组成，因此$H^1 \cong \mathbb{Z}/2$。在$2$度上，$H^2 = \mathbb{Z}/3$。
:::

## 每一度的核与精确性

::: proposition prop:chcx-abelian (复形构成一个阿贝尔范畴。)
设$\mathcal{A}$是阿贝尔的，则$\mathsf{Ch}(\mathcal{A})$也是阿贝尔的。核、余核和双积都在每个度中取。复形序列$A \to B \to C$是正合的，当且仅当$A^i \to B^i \to C^i$对每一个$i$都是正合的。
:::

::: proof
态射在每个度中相加，双积的项为$A^i \oplus B^i$。设$f\colon A \to B$为一个态射，设$k^i\colon K^i \to A^i$为$f^i$的核。则$f^{i+1} d k^i = d f^i k^i = 0$，因此存在唯一的$d_K\colon K^i \to K^{i+1}$满足$k^{i+1} d_K = d k^i$。由于$k\, d_K d_K = d^2 k = 0$和$k$在每一度中是单态射，$K$是一个复形。一个态射$h\colon X \to A$满足$fh = 0$，它在每一度中都可经由一个$u^i\colon X^i \to K^i$分解。这些$u^i$与微分交换，因为$k$是单态射。所以$K$是$f$的核。对偶论证可得余核。

若$f$在$\mathsf{Ch}(\mathcal{A})$中是单态射，则其核为$0$，因此每个$f^i$都是单态射，且$f^i$是其余核的核。由于两者都在每一度中取，$f$是其余核的核。对满态射也有对偶结论。所以$\mathsf{Ch}(\mathcal{A})$是阿贝尔的。像是余核的核，因此也在每一度中取，而正合性将像与核进行比较。
:::

::: lean prop:chcx-abelian
:::

## 欧拉示性数与计算

有些数不需要上同调本身。让$\lambda$把$\mathcal{A}$中的每个对象对应到一个阿贝尔群的元素，使得$\lambda(M) = \lambda(M') + \lambda(M'')$对每个短正合序列$0 \to M' \to M \to M'' \to 0$成立。例子有有限维向量空间上的维数，以及有限生成阿贝尔群上的秩。

::: proposition prop:chcx-euler (欧拉示性数) {lean="none: the statement uses the Euler characteristic of a complex, which Mathlib does not have"}
设$C$为一个有界复形。则$\sum_i (-1)^i \lambda(C^i) = \sum_i (-1)^i \lambda(H^i(C))$。
:::

::: proof
由@eq:chcx-two-sequences，得$\lambda(C^i) = \lambda(B^i) + \lambda(H^i) + \lambda(B^{i+1})$。在交错和中，每一项$\lambda(B^i)$分别以符号$(-1)^i$和符号$(-1)^{i-1}$出现一次。这些项相互抵消。
:::

对于三角形，这表示为$3 - 3 + 1 = 1$。对于整数矩阵，A6的@prop:exsq-homology-smith变为这个算法。

::: algorithm alg:chcx-cohomology (自由群构成的复形的上同调)
输入：一个有界复形，其中$C^i = \mathbb{Z}^{n_i}$，整数矩阵为$d^i$。输出：群$H^i(C)$。

1. 对每个$i$，求$d^i$的Smith标准形的秩$r_i$和所有非零对角元$s_1, \dots, s_{r_i}$。
2. 每$i$返回$H^{i+1}(C) = \mathbb{Z}^{\,n_{i+1} - r_{i+1} - r_i} \oplus \mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_i}$。
:::

```go file=examples/A10/chcx/chcx.go region=cohomology
h := make(map[int]Group)
rank, torsion := 0, []int64(nil) // of the differential into degree i
for i := c.Low; i <= c.High(); i++ {
    r, t := smithData(c.D(i))
    h[i] = Group{Rank: c.Dim(i) - r - rank, Torsion: torsion}
    rank, torsion = r, t
}
```

::: check chk:chcx-complexes
1. 一个链复形满足$C_2 = \mathbb{Z}$、$C_1 = \mathbb{Z}^2$和$C_0 = \mathbb{Z}$。当我们把它读作余链复形时，这些群位于哪些度？
2. 一个向量空间构成的复形的项为$k^2 \to k^5 \to k^2$，位于度$0, 1, 2$，并且$H^0 = H^2 = 0$。$H^1$的维数是多少？
3. 为什么$H^i(C)$是$Z^i(C)$的商且是$C^i/B^i(C)$的子对象？
:::
