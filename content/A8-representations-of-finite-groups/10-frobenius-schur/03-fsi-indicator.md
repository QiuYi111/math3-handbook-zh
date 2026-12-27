---
title: 弗罗贝尼乌斯-施图尔指标
---

## 指标

第 4.8 节指出，该表遗漏了幂映射，也就是把$g$的类映射到$g^2$的类（@sec:ctab-limits）的映射。下面的数字同时使用了该表和平方映射。

::: definition def:fsi-indicator (弗罗贝尼乌斯-施图尔指标)
设$\chi$是$G$的一个特征。它的**弗罗贝尼乌斯-施图尔指标**是
$$ \nu(\chi) = \frac{1}{|G|}\sum_{g \in G}\chi(g^2). $$
:::

::: lean def:fsi-indicator
:::

设各类为$C_1, \dots, C_r$和$g_t \in C_t$，且$\nu(\chi) = \frac{1}{|G|}\sum_t |C_t|\,\chi(g_t^2)$，则$\chi(g_t^2)$是$g_t^2$所在类那一列中的表项。

::: theorem thm:fsi-indicator (指标给出类型) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
设$\chi$是$G$的一个不可约特征。则
$$ \nu(\chi) = \begin{cases} 1 & \text{if } \chi \text{ has real type,} \\ 0 & \text{if } \chi \text{ has complex type,} \\ -1 & \text{if } \chi \text{ has quaternionic type.} \end{cases} $$
:::

::: proof
设$V$的特征为$\chi$，设$a$和$b$分别是$V$上不变对称形式空间和交错形式空间的维数。形式$B$是线性映射$\beta : V \otimes V \to \mathbb{C}$，满足$\beta(u \otimes v) = B(u, v)$。它是不变的，当且仅当$\beta$是到平凡表示的交错映射，并满足$g(u \otimes v) = gu \otimes gv$。

形式$B$对称，当且仅当$\beta$在张量$u \otimes v - v \otimes u$上取零；这些张量张成$\mathrm{Alt}$。由 A2，@prop:wedge-tensor-square、$V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$，且这两部分都是子表示，因为交换与$g$可交换。所以，不变的对称形式对应于交错映射$\mathrm{Sym} \to \mathbb{C}$。由于$\mathrm{Sym} \cong S^2 V$，由@prop:chor-hom-dim可得$a = \langle \chi_{S^2 V}, 1 \rangle$。同理可得$b = \langle \chi_{\Lambda^2 V}, 1 \rangle$。由@prop:chor-sym-alt，
$$ a - b = \frac{1}{|G|}\sum_{g \in G}\bigl(\chi_{S^2 V}(g) - \chi_{\Lambda^2 V}(g)\bigr) = \frac{1}{|G|}\sum_{g \in G}\chi(g^2) = \nu(\chi). $$
由@prop:fsi-form-type可知，数对$(a, b)$是$(0, 0)$、$(1, 0)$或$(0, 1)$。由@prop:fsi-self-dual可知，它是$(0, 0)$，当且仅当$\chi$是复型。由@thm:fsi-real-realizable可知，实型时为$(1, 0)$，四元数型时为$(0, 1)$。
:::

@fig:fsi-types并列展示了三种情况。四元数型的表示是$\mathbb{H}$上的模，所以它的次数为偶数（@exr:fsi-quaternionic-even）。因此，奇数次的实值不可约特征具有实型。

::: figure fig:fsi-types {fig=a8-fsi-types width=0.95}
三种类型，分别以$D_4$、$C_3$和$Q_8$中的例子说明。实型：$\nu = 1$及一个对称形式。复型：$\nu = 0$且没有形式。四元数型：$\nu = -1$，一个交错形式及$\mathbb{H}$的作用。
:::

## 算法

@sec:ctab-dixon的算法给出该表和平方映射，然后$\nu$是一个和。

::: algorithm alg:fsi-indicator (从表格中得到弗罗贝尼乌斯-施图尔指标)
输入：各类$C_t$及其大小，每个$t$对应的$g_t^2$所在的类，以及一个特征$\chi$。输出：$\nu(\chi)$。

1. 填入$s = 0$。
2. 对每个类$C_t$，把$\chi$在$g_t^2$所在类上的值乘以$|C_t|$，加到$s$上。
3. 返回 $s / |G|$。
:::

```go file=examples/A8/indicator/indicator.go region=indicator
s := characters.Int(chi[0].M, 0)
for c, size := range cl.Size {
    s = s.Add(chi[cl.Square(c)].Scale(big.NewRat(int64(size), 1)))
}
s = s.Scale(big.NewRat(1, int64(len(cl.G.Elems))))
```

这些值是$\mathbb{Q}(\zeta_e)$中的精确数值，如@alg:ctab-dixon所示。这些检测验证了：书中每个群的$\nu$都是整数，并且只有非实的行上$0$才不为零。

## 五张表

对于$S_3$，$1$、$(1\ 2)$和$(1\ 2\ 3)$所在类的大小分别为$1$、$3$、$2$，它们的平方分别属于$1$、$1$和$(1\ 2\ 3)$所在的类。所以
$$ \nu(\chi) = \tfrac{1}{6}\bigl(4\chi(1) + 2\chi((1\ 2\ 3))\bigr) , $$
这就是每个三个不可约特征所对应的$1$。对于$D_4$，$1$、$r^2$、$r$、$s$、$rs$的平方分别是$1$、$1$、$r^2$、$1$、$1$。因此$\nu(\chi) = \frac{1}{8}(6\chi(1) + 2\chi(r^2))$，且$D_4$的每一个不可约特征都有$\nu = 1$。对于$Q_8$，$1$、$-1$、$i$、$j$、$k$的平方分别是$1$、$1$、$-1$、$-1$、$-1$。因此$\nu(\chi) = \frac{1}{8}(2\chi(1) + 6\chi(-1))$。这是四个线性特征的$1$，以及$\psi$的$\frac{1}{8}(4 - 12) = -1$。

对于$A_4$（@sec:ctab-small），$(1\ 2)(3\ 4)$的平方是$1$，$(1\ 2\ 3)$的平方是$(1\ 3\ 2)$。于是$\nu(\chi) = \frac{1}{12}(4\chi(1) + 4\chi((1\ 2\ 3)) + 4\chi((1\ 3\ 2)))$。由此得到特征$1$、$\chi_2$、$\chi_3$和$\psi$的值为$1$、$0$、$0$、$1$，因为$1 + \omega + \omega^2 = 0$。对于$A_5$，每个不可约特征都有$\nu = 1$（@exr:fsi-a5）。@fig:fsi-indicator-tables展示了带有$\nu$列的五张表。

::: figure fig:fsi-indicator-tables {fig=a8-fsi-indicator-tables width=0.95}
$S_3$、$D_4$、$Q_8$、$A_4$和$A_5$的表：各列下方标出平方映射，右侧标出$\nu$。其中$\varphi = (1 + \sqrt 5)/2$，$\varphi' = 1 - \varphi$。
:::

::: check chk:fsi-indicator
1. 计算任意群的平凡特征对应的$\nu(1)$。
2. 证明 $\nu(\overline{\chi}) = \nu(\chi)$。
3. 对于不可约的$\chi$，证明$\sum_g \chi(g^2)$等于$|G|$，$0$或$-|G|$。
:::
