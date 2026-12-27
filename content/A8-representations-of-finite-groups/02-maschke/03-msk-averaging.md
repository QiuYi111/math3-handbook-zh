---
title: 平均算子
---

Maschke定理的证明在$G$上对线性映射取平均。最简单的平均是群元素本身的平均，它是$k[G]$中的一个元素。

::: definition def:msk-averaging (平均元素与平均算子)
设$\operatorname{char} k$不整除$|G|$。$k[G]$的**平均元素**是
$$ e = \frac{1}{|G|} \sum_{g \in G} g . $$
在表示$V$上，它通过**平均算子**$\rho(e) = \frac{1}{|G|}\sum_g \rho(g)$作用，这个算子也称为雷诺算子。
:::

::: lean def:msk-averaging
:::

元素$e$是$N/|G|$，其中$N$来自@prop:msk-converse。它有三个性质。

1. 对于每一个 $h \in G$，都有 $he = e = eh$，因为当 $g$ 运行时，$hg$ 和 $gh$ 都运行于 $G$ 上。因此，$e$ 与 $k[G]$ 中的每一个元素可交换，$e$ 是中心元素。
2. $e^2 = e$，所以 $e$是幂等元（A4，@def:rng-idempotent）：$e^2 = \frac{1}{|G|}\sum_h he = \frac{1}{|G|} \cdot |G|e = e$。
3. $\rho(e)$是$V$到不变向量$V^G$（@def:rgal-invariants）的投影，也是 intertwining 映射。事实上，$\rho(h)\rho(e)v = \rho(he)v = \rho(e)v$，所以$\rho(e)$将$V$映入$V^G$。对$v \in V^G$，每一项$\rho(g)v$都是$v$，所以$\rho(e)v = v$。又因为$e$是中心元，$\rho(e)$与每个$\rho(h)$可交换。

所以$V = V^G \oplus \ker\rho(e)$，且两部分都是子表示。这是对子表示$V^G$的Maschke定理，其中$\bar{\pi} = \rho(e)$。

::: example ex:msk-permutation-average (轨道和)
设$G$作用在有限集$X$上，$V = k^X$是置换表示。对$x \in X$，其轨道为$Gx$，稳定子为$G_x$；每个$y \in Gx$都恰好是$|G_x|$个元素$g$的像$gx$。所以
$$ \rho(e)e_x = \frac{1}{|G|}\sum_{g} e_{gx} = \frac{|G_x|}{|G|}\sum_{y \in Gx} e_y = \frac{1}{|Gx|}\sum_{y \in Gx} e_y . $$
轨道和$\sum_{y \in O} e_y$，每一个对应一个轨道$O$，其支持域互不相交，因此彼此独立，并且张成$\rho(e)$的像。因此$\dim V^G$是轨道的个数。
:::

## 利用迹计算不变量

投影的迹等于其秩。对$\rho(e)$取迹，可得$\dim V^G$关于$\operatorname{tr}\rho(g)$的表达式。

::: proposition prop:msk-invariants-dim (不变量的维数)
设$k$的特征为$0$，且$V$是$G$在$k$上的一个表示。则
$$ \dim V^G = \frac{1}{|G|}\sum_{g \in G} \operatorname{tr}\rho(g) . $$ {#eq:msk-invariants-dim}
:::

::: proof
由第三个性质，$\rho(e)$是投影，像为$V^G$。取$V^G$的一个基，再接上$\ker\rho(e)$的一个基作为基，其矩阵是对角矩阵：前$\dim V^G$个对角元为1，其余为0。因此$\operatorname{tr}\rho(e) = \dim V^G$，且它是$k$中的元素。迹是线性的，所以$\operatorname{tr}\rho(e) = \frac{1}{|G|}\sum_g \operatorname{tr}\rho(g)$。在特征$0$下，整数$\dim V^G$由它在$k$中的像决定。
:::

::: lean prop:msk-invariants-dim
:::

在特征$p \nmid |G|$下，同样的证明给出该公式，但它是$k$中的等式，所以只能给出$\dim V^G$模$p$的值。函数$g \mapsto \operatorname{tr}\rho(g)$是$\rho$的特征，这是它在本书中首次出现。第三章表明，它决定了$V$在$\mathbb{C}$上的等价类。

在置换表示中，$\operatorname{tr}\rho(g)$是$g$所固定的点数$|X^g|$，而$\dim V^G$是@ex:msk-permutation-average的轨道数。所以@eq:msk-invariants-dim变为
$$ |X/G| = \frac{1}{|G|}\sum_{g \in G} |X^g| , $$
这就是Burnside引理，A3，@thm:act-burnside。

::: example ex:msk-count-invariants (三角形的不变量)
三角形所在的平面$V$在$1, r, r^2, s_1, s_2, s_3$处的迹为$2, -1, -1, 0, 0, 0$。克罗内克积的迹等于迹的乘积，所以$V \otimes V$的迹是$4, 1, 1, 0, 0, 0$，$V \otimes V \otimes V$的迹是$8, -1, -1, 0, 0, 0$。由@eq:msk-invariants-dim，
$$ \dim V^G = \frac{2 - 1 - 1}{6} = 0, \qquad \dim(V \otimes V)^G = \frac{4 + 1 + 1}{6} = 1, \qquad \dim(V^{\otimes 3})^G = \frac{8 - 1 - 1}{6} = 1 . $$
$V \otimes V$中的不变量来自平面的内积，每个对称变换都保持这个内积。
:::

同样的计数也适用于 intertwining 映射。由@thm:rgal-hom-invariants，$\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$；由@exr:rgal-dual-tensor-hom，$g$在$\operatorname{Hom}(V, W)$上的迹为$\operatorname{tr}\sigma(g) \operatorname{tr}\rho(g^{-1})$。所以在特征$0$下，
$$ \dim\operatorname{Hom}_G(V, W) = \frac{1}{|G|}\sum_{g \in G} \operatorname{tr}\sigma(g)\operatorname{tr}\rho(g^{-1}) . $$ {#eq:msk-hom-dim}
对三角形所在的平面，$\dim\operatorname{End}_G(V) = (4 + 1 + 1)/6 = 1$，正如Schur引理所预言的$\mathbb{C}$上的不可约表示。

## 计算不变量

::: algorithm alg:msk-average (平均算子)
输入：对所有$g \in G$的矩阵$\rho(g)$，定义在$\mathbb{Q}$上，或在$p \nmid |G|$成立时的$\mathbb{F}_p$上。输出：$\rho(e)$的矩阵。

1. 将这些矩阵$\rho(g)$相加。
2. 将和乘以$1/|G|$。
3. 返回结果。它的列张成$V^G$，然后由`Rank`经行化简得到$\dim V^G$。
:::

由$e$的三个性质，输出是正确的。代价是$|G|n^2$次加法和一次行化简。

```go file=examples/A8/maschke/maschke.go region=average
e := zeros(n, n)
for _, M := range mats {
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            e[i][j].Add(e[i][j], big.NewRat(int64(M[i][j]), 1))
        }
    }
}
for i := range e {
    for j := range e[i] {
        e[i][j] = norm(e[i][j].Mul(e[i][j], c), p)
    }
}
```

测验用克罗内克积构建三角形平面的矩阵$V$、$V \otimes V$和$V^{\otimes 3}$，并求出它们的秩$0, 1, 1$。在$\mathbb{F}_5$和$\mathbb{F}_7$上，该平面的平均矩阵的秩也是$0$。四面体$6$条边对应的秩为$1$。测验还对$\operatorname{Hom}(V, V)$上的矩阵$g \mapsto \rho(g) \otimes \rho(g^{-1})^{\mathsf{T}}$作平均（这些矩阵对应各条边），得到$\dim\operatorname{End}_G(V) = 3$，这一点由@sec:msk-isotypic解释。

::: check chk:msk-averaging
1. 求$S_3$的符号表示的$\rho(e)$，条件为$\operatorname{char} k = 0$。
2. 设$S_4$作用于$12$个对$(i, P)$，其中$i \in \{1, 2, 3, 4\}$，且$P$是把$\{1, 2, 3, 4\}$分成两个对的$3$种方式之一。在$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$和$(1\ 2\ 3\ 4)$处，不动对的个数分别为$12$、$2$、$0$、$0$和$0$。共有多少个轨道？
3. 为什么在$\mathbb{C}$上，每个非平凡不可约表示都满足$\rho(e) = 0$？
:::
