---
title: 施密特过程
---

前两节的公式在基正交归一时很简单。但实际中用到的基很少是正交归一的：矩阵的列、单项式$1, x, x^2$、线性方程组的特解。本节一次处理一个向量，把任意基变成同一空间的正交归一基。每一步是一次投影：从下一个向量中减去它在已构造向量的张成空间上的投影，再把剩下的部分缩放到长度 1。

## 三个向量的过程

在$\mathbb{R}^3$中取$\mathbf{a}_1 = (1, 1, 0)$、$\mathbf{a}_2 = (1, 0, 1)$和$\mathbf{a}_3 = (0, 1, 1)$。@fig:gram-schmidt-steps说明了这三个步骤。

第一步：将$\mathbf{a}_1$缩放至长度为1：$\mathbf{q}_1 = \mathbf{a}_1 / \sqrt2 = (1, 1, 0)/\sqrt2$。

第2步：从$\mathbf{a}_2$中减去它在$\mathbf{q}_1$上的投影。由于$\mathbf{a}_2 \cdot \mathbf{q}_1 = 1/\sqrt2$，
$$ \mathbf{v}_2 = \mathbf{a}_2 - (\mathbf{a}_2 \cdot \mathbf{q}_1)\mathbf{q}_1 = (1, 0, 1) - (\tfrac12, \tfrac12, 0) = (\tfrac12, -\tfrac12, 1) . $$
验证：$\mathbf{v}_2 \cdot \mathbf{q}_1 = 0$。然后 $\lVert \mathbf{v}_2 \rVert = \sqrt{3/2}$ 和 $\mathbf{q}_2 = \mathbf{v}_2 / \lVert \mathbf{v}_2 \rVert = (1, -1, 2)/\sqrt6$。

第3步：从$\mathbf{a}_3$中减去它在$\mathbf{q}_1$和$\mathbf{q}_2$所确定平面上的投影。由于$\mathbf{a}_3 \cdot \mathbf{q}_1 = 1/\sqrt2$和$\mathbf{a}_3 \cdot \mathbf{q}_2 = 1/\sqrt6$，该投影为$(\tfrac12, \tfrac12, 0) + \tfrac16(1, -1, 2) = (\tfrac23, \tfrac13, \tfrac13)$，且
$$ \mathbf{v}_3 = (0, 1, 1) - (\tfrac23, \tfrac13, \tfrac13) = (-\tfrac23, \tfrac23, \tfrac23) . $$
然后 $\lVert \mathbf{v}_3 \rVert = 2/\sqrt3$ 和 $\mathbf{q}_3 = (-1, 1, 1)/\sqrt3$。你可以验证三个向量 $\mathbf{q}_i$ 是正交归一的。

::: figure fig:gram-schmidt-steps {fig=a1-gram-schmidt-steps width=0.95}
对$\mathbf{a}_1 = (1, 1, 0)$、$\mathbf{a}_2 = (1, 0, 1)$、$\mathbf{a}_3 = (0, 1, 1)$施行格拉姆-施密特过程。（a）第一个向量被缩放为单位长度。（b）第二个向量去掉它在$\mathbf{q}_1$方向上的投影，剩下的部分与$\mathbf{q}_1$正交。（c）第三个向量去掉它在$\mathbf{q}_1$和$\mathbf{q}_2$张成的平面上的投影，剩下的部分与该平面正交。
:::

## 这个过程

::: algorithm alg:gram-schmidt (格拉姆-施密特)
1. 正交空间中的线性无关向量 $\mathbf{a}_1, \dots, \mathbf{a}_n$
2. 对每个$j = 1, \dots, n$：
3. | $\mathbf{v}_j \leftarrow \mathbf{a}_j$
4. | 对每个$i = 1, \dots, j - 1$：
5. | | $r_{ij} \leftarrow \langle \mathbf{a}_j, \mathbf{q}_i \rangle$
6. | | $\mathbf{v}_j \leftarrow \mathbf{v}_j - r_{ij}\mathbf{q}_i$
7. | $r_{jj} \leftarrow \lVert \mathbf{v}_j \rVert$
8. | $\mathbf{q}_j \leftarrow \mathbf{v}_j / r_{jj}$
9. 返回$\mathbf{q}_1, \dots, \mathbf{q}_n$和数字$r_{ij}$
:::

第3至第6步计算$\mathbf{v}_j = \mathbf{a}_j - \sum_{i<j} \langle \mathbf{a}_j, \mathbf{q}_i \rangle \mathbf{q}_i$，也就是$\mathbf{a}_j$减去它在$\operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_{j-1})$上的投影@eq:orth-projection。这就是**施密特过程**。

::: theorem thm:gram-schmidt (格拉姆-施密特)
设$\mathbf{a}_1, \dots, \mathbf{a}_n$是内积空间中的线性无关向量。则@alg:gram-schmidt的每一个$r_{jj}$均为正数，向量$\mathbf{q}_1, \dots, \mathbf{q}_n$是标准正交的，
$$ \operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_j) = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_j) \quad\text{for } j = 1, \dots, n . $$ {#eq:orth-gs-span}
:::

::: proof
我们先设$j = 1$时结论成立：列表为空，且$S = \{\mathbf{0}\}$。设$\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$正交归一，它们的张成空间$S$等于$\operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_{j-1})$。对这样的$j$，

向量$\mathbf{v}_j$不是$\mathbf{0}$。否则$\mathbf{a}_j = \sum_{i<j} r_{ij}\mathbf{q}_i$落在$S = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_{j-1})$中，而$\mathbf{a}$线性相关，这与@prop:independence-criterion矛盾。所以$r_{jj} = \lVert \mathbf{v}_j \rVert > 0$，$\mathbf{q}_j$是单位向量。

对于$k < j$，求和式中仅剩下$i = k$一项。
$$ \langle \mathbf{v}_j, \mathbf{q}_k \rangle = \langle \mathbf{a}_j, \mathbf{q}_k \rangle - \sum_{i<j} \langle \mathbf{a}_j, \mathbf{q}_i \rangle \langle \mathbf{q}_i, \mathbf{q}_k \rangle = \langle \mathbf{a}_j, \mathbf{q}_k \rangle - \langle \mathbf{a}_j, \mathbf{q}_k \rangle = 0 . $$
所以$\mathbf{q}_j$与$\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$正交，而$\mathbf{q}_1, \dots, \mathbf{q}_j$是标准正交的。

再看张成空间：$\mathbf{q}_j = (\mathbf{a}_j - \sum_{i<j} r_{ij}\mathbf{q}_i)/r_{jj}$是$\mathbf{a}_j$与$S$中向量的线性组合，所以落在$\operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_j)$中。反过来，$\mathbf{a}_j = r_{1j}\mathbf{q}_1 + \dots + r_{j-1,j}\mathbf{q}_{j-1} + r_{jj}\mathbf{q}_j$落在$\operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_j)$中。两个张成空间互相包含，因此相等。
:::

::: lean thm:gram-schmidt
:::

这个证明比命题本身要多说一些：该过程还能检测出相关性。如果输入向量线性相关，就有某个$\mathbf{v}_j$等于$\mathbf{0}$，而最先满足这一点的是第一个落在前面向量张成空间中的$\mathbf{a}_j$，此时的$j$就是那个位置。

::: corollary cor:orth-basis-exists (正交归一基存在)
每一个有限维的内积空间$V$都有一个正交归一基。每一个正交归一的向量组$V$都可以扩充为$V$的一个正交归一基。
:::

::: proof
对$V$的一个基施行该过程。由@thm:gram-schmidt，结果是一个张成空间仍为$V$的正交归一组，因此它是正交归一基。对第二个结论，设$\mathbf{q}_1, \dots, \mathbf{q}_k$正交归一。由@thm:orthogonal-independent，这组向量线性无关；由@thm:basis-exists，它可以扩充成$V$的一个基$\mathbf{q}_1, \dots, \mathbf{q}_k, \mathbf{a}_{k+1}, \dots, \mathbf{a}_n$。再施行该过程。当$j \le k$时，向量$\mathbf{q}_j$与前面的向量正交，所以$\mathbf{v}_j = \mathbf{q}_j$，过程中该向量保持不变。结果是一个以$\mathbf{q}_1, \dots, \mathbf{q}_k$开头的正交归一基。
:::

现在@thm:complement从$\mathbb{R}^n$推广到每一个有限维内积空间。

::: corollary cor:orth-complement-any (任意有限维空间中的补子空间)
设$W$是有限维内积空间$V$的子空间。那么$V$中的每个$\mathbf{b}$在$W$上都有正交投影，并且
$$ V = W \oplus W^{\perp}, \qquad \dim W + \dim W^{\perp} = \dim V, \qquad (W^{\perp})^{\perp} = W . $$
:::

::: proof
由@prop:subspace-dimension，子空间$W$是有限维的；$V$的内积在$W$上也是一个内积。由@cor:orth-basis-exists，$W$有正交归一基；由@prop:orth-projection-formula，每个$\mathbf{b}$都有投影$\mathbf{p}$。又$\mathbf{b} = \mathbf{p} + (\mathbf{b} - \mathbf{p})$，其中$\mathbf{p}$在$W$中，$\mathbf{b} - \mathbf{p}$在$W^{\perp}$中，所以$W + W^{\perp} = V$。这个和是直和，因为$W \cap W^{\perp} = \{\mathbf{0}\}$，由@thm:direct-sum-criterion可知；再由@thm:dimension-of-sum得$\dim W + \dim W^{\perp} = \dim V$。最后一个结论由第二个结论仿照@thm:complement的证明得到。
:::

## 因式分解 $A = QR$

设向量$\mathbf{a}_j$是$m \times n$矩阵$A$的各列，并使用点积。@thm:gram-schmidt的证明的最后一行说，$A$的第$j$列是前$j$列$\mathbf{q}_i$的线性组合：
$$ \mathbf{a}_j = r_{1j}\mathbf{q}_1 + r_{2j}\mathbf{q}_2 + \dots + r_{jj}\mathbf{q}_j . $$
写成矩阵形式就是$A = QR$。其中$Q$的列是$\mathbf{q}_j$；$R$的第$j$列包含权重$r_{1j}, \dots, r_{jj}$，其余位置为零，如@fig:qr-columns所示。

::: definition def:qr-factorization (QR 分解)
$m \times n$矩阵$A$的**QR 分解**是一个乘积$A = QR$，其中$m \times n$矩阵$Q$的列正交归一，$n \times n$矩阵$R$是上三角矩阵。
:::

::: figure fig:qr-columns {fig=a1-qr-columns width=0.8}
$A = QR$中各矩阵的形状适用于$5 \times 3$矩阵。$A$的第2列是$r_{12}\mathbf{q}_1 + r_{22}\mathbf{q}_2$：它只用到$Q$的前两列，因为$R$对角线以下的元素是 0。
:::

::: theorem thm:qr (QR分解)
设$A$是一个列向量线性无关的$m \times n$矩阵。则恰好存在一种分解$A = QR$，其中$Q$是一个列向量正交归一的$m \times n$矩阵，$R$是一个对角元为正的$n \times n$上三角矩阵。对$A$的列向量施行格拉姆–施密特过程，就得到这一分解。
:::

::: proof
@thm:gram-schmidt给出列向量正交归一的$Q$，并给出$i \le j$对应的数$r_{ij}$；其中$r_{jj} > 0$。上述方程给出$A = QR$。

为证明唯一性，设$A = QR$是这样的分解，$Q$的列向量为$\mathbf{q}_j$。我们对$j$作归纳，证明$Q$和$R$的第$j$列就是该过程得到的向量。由$A = QR$的第$j$列可得$\mathbf{a}_j = \sum_{i \le j} r_{ij}\mathbf{q}_i$。假设$\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$是该过程得到的向量。用$\mathbf{q}_i$与$i < j$作点积，得到$r_{ij} = \mathbf{a}_j \cdot \mathbf{q}_i$，即第5步中的那个数。于是$r_{jj}\mathbf{q}_j = \mathbf{a}_j - \sum_{i<j} r_{ij}\mathbf{q}_i = \mathbf{v}_j$。满足$r_{jj}\mathbf{q}_j = \mathbf{v}_j$的单位向量$\mathbf{q}_j$和数$r_{jj} > 0$只能是$r_{jj} = \lVert \mathbf{v}_j \rVert$和$\mathbf{q}_j = \mathbf{v}_j / \lVert \mathbf{v}_j \rVert$。
:::

::: lean thm:qr
:::

::: example ex:orth-qr (例题的QR分解)
对于列$(1, 1, 0)$、$(1, 0, 1)$、$(0, 1, 1)$，上面三步得到的数给出
$$ \begin{bmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} = \begin{bmatrix} 1/\sqrt2 & 1/\sqrt6 & -1/\sqrt3 \\ 1/\sqrt2 & -1/\sqrt6 & 1/\sqrt3 \\ 0 & 2/\sqrt6 & 1/\sqrt3 \end{bmatrix} \begin{bmatrix} \sqrt2 & 1/\sqrt2 & 1/\sqrt2 \\ 0 & \sqrt{3/2} & 1/\sqrt6 \\ 0 & 0 & 2/\sqrt3 \end{bmatrix} . $$
检查第2列：$\tfrac{1}{\sqrt2}\mathbf{q}_1 + \sqrt{\tfrac32}\,\mathbf{q}_2 = (\tfrac12, \tfrac12, 0) + (\tfrac12, -\tfrac12, 1) = (1, 0, 1)$。由于$Q^{\mathsf T}Q = I$，一旦已知$Q$，也可以通过$R = Q^{\mathsf T}A$得到$R$。
:::

该分解以一种不需要求逆的形式给出了向$C(A)$的投影。由@eq:orth-gs-span可知，$Q$的列向量张成$C(A)$，所以投影矩阵是$QQ^{\mathsf T}$。正规方程@eq:orth-normal-equations变为$R^{\mathsf T}Q^{\mathsf T}QR\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$，即$R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$，这是一个可用回代求解的三角方程组。第11章会用到这一点。

## Go语言中的格拉姆–施密特过程

包`qr`中的Go函数`Classical`对矩阵的列向量执行@alg:gram-schmidt。它把向量$\mathbf{q}_j$作为`q`的列向量存储，把数$r_{ij}$存入`r`；如果某个$\mathbf{v}_j$恰好等于$\mathbf{0}$，它返回错误`ErrDependent`。

```go file=examples/A1/qr/gramschmidt.go region=classical
for j := 0; j < n; j++ {
    aj := Column(a, j)
    v := Column(a, j)
    for i := 0; i < j; i++ {
        qi := Column(q, i)
        r[i][j] = Dot(qi, aj) // the coordinate of a_j along q_i
        for k := range v {
            v[k] -= r[i][j] * qi[k]
        }
    }
    r[j][j] = Norm(v) // what is left of a_j is orthogonal to q_1, ..., q_{j-1}
    if r[j][j] == 0 {
        return nil, nil, ErrDependent
    }
    for k := range v {
        q[k][j] = v[k] / r[j][j]
    }
}
```

还有另一种方法可以算出同样的数。在第5步，把$\mathbf{q}_i$与该时刻的向量$\mathbf{v}_j$作内积，而不是与$\mathbf{a}_j$作内积。此时$\mathbf{v}_j = \mathbf{a}_j - \sum_{l<i} r_{lj}\mathbf{q}_l$，并且每个满足$l < i$的$\mathbf{q}_l$都与$\mathbf{q}_i$正交，因此$\langle \mathbf{v}_j, \mathbf{q}_i \rangle = \langle \mathbf{a}_j, \mathbf{q}_i \rangle$。在精确算术中，两种方法得到相同的$Q$和$R$。第二种方法是[修正格拉姆–施密特]{.idx}过程，函数`Modified`只改动了内循环：

```go file=examples/A1/qr/gramschmidt.go region=modified
r[i][j] = Dot(qi, v) // v, not a_j: the part along q_1, ..., q_{i-1} is gone
for k := range v {
    v[k] -= r[i][j] * qi[k]
}
```

在浮点运算中，两者有所不同。每个算出的$\mathbf{q}_i$只与其他向量在舍入误差范围内正交。经典版本一次性取$\mathbf{a}_j$对所有这类向量的坐标，这些向量不正交带来的误差会全部进入$\mathbf{v}_j$。修正版本则从剩余向量中逐个减去各部分，因此先前误差加回去的部分会被再次减掉。@fig:loss-of-orthogonality在@sec:householder中度量了这种差异。

::: pitfall pit:orth-gs-order
结果取决于向量的顺序。第一个向量$\mathbf{q}_1$总是$\mathbf{a}_1 / \lVert \mathbf{a}_1 \rVert$，而且该过程从不改变第一个向量的方向。对于$(1, 0, 1)$、$(1, 1, 0)$、$(0, 1, 1)$，向量$\mathbf{q}_1$是$(1, 0, 1)/\sqrt2$，它不是上面的$\mathbf{q}_i$之一。只有张成空间@eq:orth-gs-span由这个列表决定。
:::

::: pitfall pit:orth-gs-normalize
第5步中，向量$\mathbf{q}_i$的长度必须为1。如果你跳过第8步的缩放，改为向向量$\mathbf{v}_i$投影，就必须除以$\langle \mathbf{v}_i, \mathbf{v}_i \rangle$，如@prop:orth-coordinates所示。不除的话，结果就不正交。
:::

::: check chk:gram-schmidt
1. 对$\mathbb{R}^2$中的$(3, 4)$和$(1, 0)$施行该过程。
2. 对$1$和$x$施行该过程，其中内积为$\langle f, g \rangle = \int_0^1 f g \, dx$。
3. $A$的列向量已经是正交归一的。在$A = QR$中，$Q$和$R$分别是什么？
:::
