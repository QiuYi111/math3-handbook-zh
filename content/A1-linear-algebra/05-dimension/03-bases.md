---
title: 基
---

生成列表能表示空间中的每一个向量。线性无关列表没有多余的向量。同时具有这两个性质的列表叫做基，它是描述整个空间的最短列表。

::: definition def:basis (基)
向量空间$V$的一个**基**是$V$中一组线性无关、且张成$V$的向量列表$\mathbf{v}_1, \dots, \mathbf{v}_n$。
:::

向量的顺序不影响定义，但我们把基仍看作列表，因为@sec:coordinate-vectors的坐标取决于顺序。零空间$\{\mathbf{0}\}$的基是空列表：空列表线性无关，它的张成是$\{\mathbf{0}\}$。

::: definition def:standard-basis (标准基)
**标准基**为$\mathbb{R}^n$，即列表$\mathbf{e}_1, \dots, \mathbf{e}_n$，其中$\mathbf{e}_i$在第$i$位处为1，其余位置为0。
:::

向量$\mathbf{e}_i$是单位矩阵$I_n$的各列。线性组合$x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n$就是向量$(x_1, \dots, x_n)$，因此当且仅当所有$x_i$都是0时，它才是$\mathbf{0}$；而$\mathbb{R}^n$中的每个向量都是这样的组合。所以这一列表是一组基。同样地，对于任意域$\mathbb{F}$，该结论对$\mathbb{F}^n$也成立。

::: example ex:bases (第4章各空间的基)
1. 单项式$1, x, \dots, x^n$构成$\mathcal{P}_n$的一组基。按$\mathcal{P}_n$的定义，它们张成整个空间。@ex:independent-polynomials又说明它们线性无关。
2. $mn$矩阵$E_{ij}$，在位置$(i, j)$处为1，其余位置为0，构成$\mathbb{R}^{m \times n}$的一个基。一个组合$\sum c_{ij}E_{ij}$是具有 entries $c_{ij}$的矩阵。
3. $\mathbb{R}^3$中的平面$x + y + z = 0$是$\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$的零空间。它的两个特解$(-1, 1, 0)$和$(-1, 0, 1)$是该平面的一组基。
4. 可逆矩阵的列$(1, 2)$和$(3, 4)$是$\mathbb{R}^2$的一组基。$(1, 0)$和$(1, 1)$也是。
:::

例3是一个一般结论的特例。如@sec:homogeneous所示，$A\mathbf{x} = \mathbf{0}$的特解张成$N(A)$。这些特解也是线性无关的：自由变量$x_j$对应的特解在位置$j$处的元素为1，在其他自由变量位置处的元素为0。因此，特解的线性组合在位置$x_j$处的系数就是$x_j$的特解的系数；当且仅当所有系数都为0时，这个组合才是$\mathbf{0}$。所以，这些特解是$N(A)$的一组基。

定义的两部分分别说明了线性组合$c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$的两种情况：张成说的是每个向量都是这样的组合，而线性无关说的是这种组合是唯一的。

::: proposition prop:unique-combination (每一个向量对应一种组合)
列表 $\mathbf{v}_1, \dots, \mathbf{v}_n$是$V$的一个基，当且仅当$V$中的每一个向量$\mathbf{x}$都可以表示为恰好一组权重$c_1, \dots, c_n$的线性组合$\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$。
:::

::: proof
设该列表为一组基。每一个$\mathbf{x}$都是一个组合，因为该列表张成$V$。若$\mathbf{x} = \sum c_i\mathbf{v}_i = \sum d_i\mathbf{v}_i$，则相减得$\sum (c_i - d_i)\mathbf{v}_i = \mathbf{0}$，且独立性给出$c_i = d_i$对每个$i$。反之，若每个$\mathbf{x}$恰好以一种方式是组合，则该列表张成$V$。对于$\mathbf{x} = \mathbf{0}$，唯一的方式是平凡组合，因此该列表是线性无关的。
:::

## 具有有限基的空间

并非每个向量空间都有有限张成列表。所有多项式构成的空间$\mathcal{P}$就没有：@ex:exchange-uses的第三部分表明，任意$n$个多项式都不能张成$\mathcal{P}$。有有限张成列表的空间有一个名称。

::: definition def:finite-dimensional (有限维空间)
一个向量空间$V$是**有限维的**，当且仅当某些有限个向量能张成$V$。否则$V$是无限维的。
:::

空间$\mathbb{R}^n$、$\mathcal{P}_n$和$\mathbb{R}^{m \times n}$是有限维的。空间$\mathcal{P}$和$\mathcal{F}(\mathbb{R})$是无限维的。以$\mathcal{F}(\mathbb{R})$为例，假设$n$个函数张成它。则$n + 1$个单项式$1, x, \dots, x^n$是其张成空间中的线性无关函数，这与交换引理矛盾。本书几乎总在有限维空间中工作。下一个定理以两种方式为每个有限维空间给出基。

::: theorem thm:basis-exists (基的存在性)
设$V$为有限维向量空间。

1. 每一个能张成$V$的有限列表都包含$V$的一个基。
2. 每一个$V$的线性无关向量列表都可以扩充为$V$的一个基。
:::

::: proof
对于第一部分，设$\mathbf{w}_1, \dots, \mathbf{w}_n$张成$V$。按顺序遍历这个列表。当$\mathbf{w}_j$不在它之前保留下来的向量的张成空间中时，保留它；否则去掉它。由@prop:add-vector可知，每一步保留下来的向量都是线性无关的。被去掉的向量是保留下来的向量的线性组合，所以由@eq:span-extra可知，保留下来的向量张成的空间与到目前为止见过的所有向量张成的空间相同。最后，保留下来的向量线性无关，并且张成$V$。

对于第二部分，设$\mathbf{u}_1, \dots, \mathbf{u}_m$线性无关，并设$\mathbf{w}_1, \dots, \mathbf{w}_n$张成$V$。列表$\mathbf{u}_1, \dots, \mathbf{u}_m, \mathbf{w}_1, \dots, \mathbf{w}_n$张成$V$。对它应用第一部分的方法。由@prop:independence-criterion可知，每个$\mathbf{u}_j$都不在$\mathbf{u}_1, \dots, \mathbf{u}_{j-1}$的张成空间中，因此所有$\mathbf{u}_j$都被保留。最终得到的基以$\mathbf{u}_1, \dots, \mathbf{u}_m$开头。
:::

交换引理给出了线性无关列表长度的上界：当$n$个向量张成$V$时，$V$中的每个线性无关列表至多有$n$个向量。由此可知，有限维空间的每个子空间都是有限维的。要看清这一点，从子空间$W$中的一个线性无关列表出发，只要$W$中还有向量不在它的张成空间中，就把这样的一个向量添加进去。由@prop:add-vector可知，这个列表仍然线性无关；由交换引理可知，这个过程至多进行$n$步，最后得到一个张成$W$的列表。

## 消元法求基

在$\mathbb{R}^m$中，@thm:basis-exists的证明变成了一种计算。把$\mathbf{w}_1, \dots, \mathbf{w}_n$作为矩阵$A$的各列。那么，$\mathbf{w}_j$的张成空间就是列空间$C(A)$，而问题“$\mathbf{w}_j$是否在它前面各列的张成空间中？”的答案可以在$A$的行阶梯形中找到。

::: algorithm alg:pivot-columns-basis (列空间的一组基)
1. 将$A$化为其简化行阶梯形$R$
2. 设$j_1 < \dots < j_r$为$R$的主列。
3. 返回$A$的$j_1, \dots, j_r$列
:::

该算法返回的是$A$的列，而不是$R$的列。由@thm:row-operations-preserve可知，行变换会改变列空间，但不会改变零空间。$N(A) = N(R)$中的向量$\mathbf{c}$既给出了$A$各列之间的线性关系，也给出了$R$各列之间的线性关系，且系数相同。所以，$A$各列之间的线性关系就是$R$各列之间的线性关系。在$R$中，主元列是互不相同的标准基向量，因此它们线性无关；其余每一列都是它左边各主元列的线性组合。$A$的各列也有同样的性质，因此$A$的主元列是$C(A)$的一组基。这就是证明第一部分的方法，只是所有步骤都由一次消元完成。

对于矩阵@ex:four-columns-independence，主元列是第1列和第3列。因此，$(1, 2, 1)$和$(0, 1, 2)$是列空间的一组基，构成$\mathbb{R}^3$中的一个平面。Go函数`PivotColumns`使用@sec:row-reduction的`RREF`函数来找出主元，并将这些列从$A$中复制出来。

```go file=examples/A1/rref/basis.go region=pivotcols
_, pivots := RREF(a, tol) // only the places of the pivots are needed
basis := make([][]float64, len(pivots))
for k, j := range pivots {
    col := make([]float64, len(a))
    for i := range a {
        col[i] = a[i][j] // column j of a itself, not of rref(a)
    }
    basis[k] = col
}
return pivots, basis
```

定理的第二部分也可以用同样的方式变成一种计算。把线性无关的向量放在前面，把标准基放在它们后面，然后保留主元列。

::: algorithm alg:extend-basis (扩充成基)
1. 设$A$为$m \times (k + m)$矩阵，其列向量为$\mathbf{u}_1, \dots, \mathbf{u}_k, \mathbf{e}_1, \dots, \mathbf{e}_m$
2. 返回$A$的主元列，由@alg:pivot-columns-basis求得
:::

由于$\mathbf{e}_i$张成$\mathbb{R}^m$，$A$的列向量也张成这个空间。因此，主元列构成$\mathbb{R}^m$的一组基。$\mathbf{u}_j$线性无关，所以其中任何一个都不能由它左边的列线性表示。它们都是主元列。

```go file=examples/A1/rref/basis.go region=extend
k := len(vs)
a := make(Matrix, m) // the columns v_1, ..., v_k, e_1, ..., e_m
for i := 0; i < m; i++ {
    a[i] = make([]float64, k+m)
    for j, v := range vs {
        a[i][j] = v[i]
    }
    a[i][k+i] = 1
}
_, basis := PivotColumns(a, tol)
return basis
```

::: example ex:extend-run (把$\mathbb{R}^3$中的两个向量扩充成基)
将$\mathbf{u}_1 = (1, 1, 0)$和$\mathbf{u}_2 = (0, 1, 1)$扩充为$\mathbb{R}^3$的一组基。对以$\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$为各列的矩阵进行消元，得到
$$ \begin{bmatrix} 1 & 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & 0 & 1 & -1 \\ 0 & 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & -1 & 1 \end{bmatrix} . $$
主元列是1、2和3，所以这组基是$\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_1$。交换@ex:exchange-run中所述的向量后得到的是$\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_3$。两者都是$\mathbb{R}^3$的基，并且都是在$\mathbf{u}_1, \mathbf{u}_2$的基础上扩充得到的。
:::

本书的Lean库按正文的定义定义基，即一个线性无关且能张成的列表`v : Fin n → V`，并证明每个这样的列表都给出一个Mathlib的`Basis`。它证明了这些列表满足@prop:unique-combination。它通过Mathlib证明了任意向量空间中任意向量集合的@thm:basis-exists：每个张成集都包含一个线性无关的张成集，而每个线性无关集都包含在某个这样的张成集中。

::: lean def:basis
:::

::: check chk:bases
1. $(1, 2)$、$(2, 4)$是$\mathbb{R}^2$的基吗？$(1, 2)$、$(2, 1)$、$(1, 1)$呢？
2. 求$\mathbb{R}^3$中平面$x - 2y + z = 0$的一组基。
3. 所有实数序列的空间$(a_1, a_2, \dots)$是有限维的吗？
:::
