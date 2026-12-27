---
title: 正交投影
---

站在田野里的点$\mathbf{b}$处，寻找一条经过原点的直路道路（此处原文为 a straight road through the origin）上最近的点。你沿着与道路垂直的方向走到路上。你走的路径的终点，就是道路上离$\mathbf{b}$最近的点$\mathbf{p}$，而路径$\mathbf{b} - \mathbf{p}$与道路正交。本章开头的图展示了用平面代替道路的同样情形。本节求任意维子空间的$\mathbf{p}$，并证明它就是最近的点。

## 在一条直线上的投影

设直线由一个非零向量$\mathbf{a}$张成。点$\mathbf{p}$是$\hat{t}\mathbf{a}$的倍数，且误差$\mathbf{e} = \mathbf{b} - \hat{t}\mathbf{a}$必须与$\mathbf{a}$正交：
$$ \langle \mathbf{b} - \hat{t}\mathbf{a}, \mathbf{a} \rangle = 0, \qquad \hat{t} = \frac{\langle \mathbf{b}, \mathbf{a} \rangle}{\langle \mathbf{a}, \mathbf{a} \rangle}, \qquad \mathbf{p} = \frac{\langle \mathbf{b}, \mathbf{a} \rangle}{\langle \mathbf{a}, \mathbf{a} \rangle}\mathbf{a} . $$ {#eq:orth-project-line}
这是@sec:dot-length-angle的投影，而数$\hat t$正是出现在@thm:orth-cauchy-schwarz证明中的那个数。在带点积的$\mathbb{R}^m$中，$\mathbf{p} = \mathbf{a}(\mathbf{a}^{\mathsf T}\mathbf{b}) / (\mathbf{a}^{\mathsf T}\mathbf{a}) = P\mathbf{b}$可以写成矩阵的形式
$$ P = \frac{\mathbf{a}\mathbf{a}^{\mathsf T}}{\mathbf{a}^{\mathsf T}\mathbf{a}} . $$ {#eq:orth-line-matrix}

::: example ex:orth-project-line (平面内到一条直线上的投影)
设$\mathbf{a} = (2, 1)$和$\mathbf{b} = (1, 3)$。则$\mathbf{a} \cdot \mathbf{b} = 5$，且$\mathbf{a} \cdot \mathbf{a} = 5$，所以$\hat t = 1$、$\mathbf{p} = (2, 1)$和$\mathbf{e} = (-1, 2)$。验证：$\mathbf{e} \cdot \mathbf{a} = -2 + 2 = 0$。矩阵是
$$ P = \frac15 \begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}, \qquad P\mathbf{b} = \frac15 \begin{bmatrix} 4 + 6 \\ 2 + 3 \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \end{bmatrix} . $$
@fig:projection-line画出了这三个向量。这条直线就是第1章中的@fig:dot-shadow，投影也是同一个。
:::

::: figure fig:projection-line {fig=a1-projection-line width=0.6}
$\mathbf{b} = (1, 3)$在过$\mathbf{a} = (2, 1)$的直线上的投影。误差$\mathbf{e} = \mathbf{b} - \mathbf{p} = (-1, 2)$在$\mathbf{p} = (2, 1)$处与直线成直角相交。
:::

## 投影到子空间上

::: definition def:orthogonal-projection (正交投影)
设$W$是内积空间$V$的子空间，$\mathbf{b}$在$V$中。当$\mathbf{p}$在$W$中且$\mathbf{b} - \mathbf{p}$在$W^{\perp}$中时，向量$\mathbf{p}$就是$\mathbf{b}$在$W$上的**正交投影**。
:::

这样的$\mathbf{p}$至多只有一个。如果$\mathbf{p}$和$\mathbf{p}'$都符合条件，那么$\mathbf{p} - \mathbf{p}' = (\mathbf{b} - \mathbf{p}') - (\mathbf{b} - \mathbf{p})$既在$W$中又在$W^{\perp}$中，所以由@prop:orth-complement-subspace可知它是$\mathbf{0}$。当$W$有正交归一基时，投影存在，而且有公式可以求出它。

::: proposition prop:orth-projection-formula (用正交归一基求投影)
设$\mathbf{q}_1, \dots, \mathbf{q}_k$是$V$中一个子空间$W$的正交归一基。对每个$\mathbf{b}$∈$V$，$\mathbf{b}$在$W$上的正交投影为
$$ \mathbf{p} = \langle \mathbf{b}, \mathbf{q}_1 \rangle \mathbf{q}_1 + \dots + \langle \mathbf{b}, \mathbf{q}_k \rangle \mathbf{q}_k . $$ {#eq:orth-projection}
:::

::: proof
向量$\mathbf{p}$是$\mathbf{q}_i$的线性组合，因此位于$W$中。对于每一个$j$，
$$ \langle \mathbf{b} - \mathbf{p}, \mathbf{q}_j \rangle = \langle \mathbf{b}, \mathbf{q}_j \rangle - \sum_{i=1}^{k} \langle \mathbf{b}, \mathbf{q}_i \rangle \langle \mathbf{q}_i, \mathbf{q}_j \rangle = \langle \mathbf{b}, \mathbf{q}_j \rangle - \langle \mathbf{b}, \mathbf{q}_j \rangle = 0 , $$
因为只剩下$i = j$这一项。因此$\mathbf{b} - \mathbf{p}$与每个$\mathbf{q}_j$正交，由@prop:orth-complement-subspace的第2部分可知，它在$W^{\perp}$中。
:::

@eq:orth-projection的每一项，都是$\mathbf{b}$在由一个$\mathbf{q}_i$所张成的直线上的投影。对于正交归一基，这些直线上的投影相加，就等于在子空间上的投影。如果$\mathbf{b}$在$W$中，那么$\mathbf{p} = \mathbf{b}$，并且@eq:orth-projection就是@eq:orth-coordinates。@sec:gram-schmidt说明每个有限维子空间都有正交归一基，所以在那里投影总是存在。

## 正规方程

在$\mathbb{R}^m$中，子空间$W$常常是列向量线性无关的$m \times n$矩阵$A$的列空间$C(A)$，而不是以正交归一基给出的。这时$\mathbf{p} = A\hat{\mathbf{x}}$，其中$\hat{\mathbf{x}}$是权重向量，而@prop:fundamental-orthogonality中的条件$\mathbf{b} - A\hat{\mathbf{x}} \in C(A)^{\perp} = N(A^{\mathsf T})$就变成$A^{\mathsf T}(\mathbf{b} - A\hat{\mathbf{x}}) = \mathbf{0}$：
$$ A^{\mathsf T}A\,\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b} . $$ {#eq:orth-normal-equations}
这就是[正规方程]{.idx}，即$n$个方程，意思是“误差与每一列都正交”。第11章会把它作为最小二乘法的方程再次遇到。

::: proposition prop:orth-gram-invertible (矩阵 $A^{\mathsf T}A$)
设$A$是$m \times n$矩阵。则$N(A^{\mathsf T}A) = N(A)$。所以如果$A$的列向量线性无关，$n \times n$矩阵$A^{\mathsf T}A$就可逆，$\mathbf{b}$在$C(A)$上的投影为
$$ \mathbf{p} = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b} . $$ {#eq:orth-projection-matrix}
:::

::: proof
如果 $A\mathbf{x} = \mathbf{0}$，那么 $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$。反之，如果 $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$，那么
$$ 0 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x})^{\mathsf T}(A\mathbf{x}) = \lVert A\mathbf{x} \rVert^2 , $$
所以$A\mathbf{x} = \mathbf{0}$。如果$A$的列向量线性无关，由@prop:independence-test可知$N(A) = \{\mathbf{0}\}$，因此方阵$A^{\mathsf T}A$只有零解，因而可逆。于是$\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$是@eq:orth-normal-equations的解，$A\hat{\mathbf{x}}$在$C(A)$中，而$\mathbf{b} - A\hat{\mathbf{x}}$在$C(A)^{\perp}$中。
:::

矩阵$P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$是$C(A)$上的**投影矩阵**。只有一列$\mathbf{a}$时，它就是@eq:orth-line-matrix。如果$A = Q$的列向量正交归一，则$Q^{\mathsf T}Q = I$，公式变成$P = QQ^{\mathsf T}$，也就是@eq:orth-projection的矩阵形式：$QQ^{\mathsf T}\mathbf{b} = \sum \mathbf{q}_i(\mathbf{q}_i^{\mathsf T}\mathbf{b})$。

::: proposition prop:orth-projection-matrix (投影矩阵)
设$P$是$\mathbb{R}^m$的子空间$W = C(A)$上的投影矩阵。则$P^2 = P$且$P^{\mathsf T} = P$。矩阵$I - P$是$W^{\perp}$上的投影矩阵，而$\mathbf{b} = P\mathbf{b} + (I - P)\mathbf{b}$是$\mathbf{b}$按$\mathbb{R}^m = W \oplus W^{\perp}$的分解。
:::

::: proof
取$G = A^{\mathsf T}A$，它是对称矩阵，此时$P^2 = AG^{-1}(A^{\mathsf T}A)G^{-1}A^{\mathsf T} = AG^{-1}A^{\mathsf T} = P$成立。由@prop:transpose-product得$P^{\mathsf T} = (A^{\mathsf T})^{\mathsf T}(G^{-1})^{\mathsf T}A^{\mathsf T} = AG^{-1}A^{\mathsf T}$，因为对称矩阵的逆也是对称矩阵。对于最后的结论，$(I - P)\mathbf{b} = \mathbf{b} - P\mathbf{b}$在$W^{\perp}$中，而$\mathbf{b} - (I - P)\mathbf{b} = P\mathbf{b}$在$W \subseteq (W^{\perp})^{\perp}$中。所以$(I - P)\mathbf{b}$是$\mathbf{b}$在$W^{\perp}$上的投影。
:::

$P^2 = P$说明，再做一次投影不会改变任何东西，因为$P\mathbf{b}$已经在$W$中了。

::: example ex:orth-project-plane (投影到平面上)
设$W$是$\mathbb{R}^3$中由$\mathbf{a}_1 = (1, 1, 0)$和$\mathbf{a}_2 = (0, 1, 1)$张成的平面，再设$\mathbf{b} = (2, 2, 3)$。以这些向量作为$A$的列向量，
$$ A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 4 \\ 5 \end{bmatrix} . $$
正规方程$2\hat x_1 + \hat x_2 = 4$、$\hat x_1 + 2\hat x_2 = 5$给出$\hat x_1 = 1$和$\hat x_2 = 2$。所以$\mathbf{p} = \mathbf{a}_1 + 2\mathbf{a}_2 = (1, 3, 2)$，$\mathbf{e} = \mathbf{b} - \mathbf{p} = (1, -1, 1)$。验证：$\mathbf{e} \cdot \mathbf{a}_1 = 0$和$\mathbf{e} \cdot \mathbf{a}_2 = 0$。投影矩阵是
$$ P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T} = \frac13 \begin{bmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{bmatrix}, \qquad I - P = \frac13 \begin{bmatrix} 1 & -1 & 1 \\ -1 & 1 & -1 \\ 1 & -1 & 1 \end{bmatrix} . $$
矩阵$I - P$是$\mathbf{n}\mathbf{n}^{\mathsf T}/3$与$\mathbf{n} = (1, -1, 1)$的乘积，即$W^{\perp}$上的投影。@fig:orthogonality-opening画出了$\mathbf{b}$、$\mathbf{p}$和$\mathbf{e}$。
:::

## 最近的点

::: theorem thm:best-approximation (最佳逼近)
设$W$是内积空间$V$的子空间，$\mathbf{b}$在$V$中，$\mathbf{p}$是$\mathbf{b}$在$W$上的正交投影。则对每个$\mathbf{w}$∈$W$，
$$ \lVert \mathbf{b} - \mathbf{w} \rVert^2 = \lVert \mathbf{b} - \mathbf{p} \rVert^2 + \lVert \mathbf{p} - \mathbf{w} \rVert^2 . $$
所以对于$\lVert \mathbf{b} - \mathbf{w} \rVert > \lVert \mathbf{b} - \mathbf{p} \rVert$中的每一个$\mathbf{w} \neq \mathbf{p}$在$W$中：投影是$W$上最接近$\mathbf{b}$的那个点。
:::

::: lean thm:best-approximation
:::

@fig:best-approximation展示了证明中的直角三角形。

::: proof
写出$\mathbf{b} - \mathbf{w} = (\mathbf{b} - \mathbf{p}) + (\mathbf{p} - \mathbf{w})$。第一部分属于$W^{\perp}$，第二部分属于$W$，因为$\mathbf{p}$和$\mathbf{w}$都属于。所以这两部分正交，由@prop:orth-pythagoras可得该方程。若$\mathbf{w} \neq \mathbf{p}$，则最后一项为正。
:::

::: figure fig:best-approximation {fig=a1-best-approximation width=0.6}
在$W$中，除$\mathbf{p}$以外的每个点$\mathbf{w}$到$\mathbf{b}$的距离都比$\mathbf{p}$到它的距离大。$\mathbf{b}$、$\mathbf{p}$和$\mathbf{w}$组成一个直角三角形，直角在$\mathbf{p}$处，斜边长为$\lVert \mathbf{b} - \mathbf{w} \rVert$。
:::

该定理在每个内积空间中成立，因此也能用来求最接近的函数。在区间$[0, 1]$上连续函数的空间中，最接近$f(x) = x$的常数是常数函数上的投影：常数函数 1 的长度为 1，所以$\mathbf{p} = \langle x, 1 \rangle \cdot 1 = \tfrac12$。没有哪个常数函数与$x$的均方差比$\tfrac12$更小。第11章把函数投影到多项式空间与三角级数空间。

## 计算一个投影

::: algorithm alg:projection (投影到列空间)
1. 将$A$的列向量正交归一化：$\mathbf{q}_1, \dots, \mathbf{q}_n$（@sec:gram-schmidt）
2. $\mathbf{p} \leftarrow \mathbf{0}$
3. 对于$i = 1, \dots, n$：
4. | $c \leftarrow \mathbf{q}_i \cdot \mathbf{b}$
5. | $\mathbf{p} \leftarrow \mathbf{p} + c\,\mathbf{q}_i$
6. 返回 $\mathbf{p}$
:::

包`qr`中的 Go 函数`Project`按以下步骤进行。它先用@sec:gram-schmidt中的函数`Modified`把各列化为标准正交列，再沿各$\mathbf{q}_i$把各部分加起来。它的测试把$\mathbf{b} = (2, 2, 3)$投影到@ex:orth-project-plane的平面上，得到$(1, 3, 2)$。

```go file=examples/A1/qr/project.go region=project
p := make([]float64, len(b))
for i := range q[0] {
    qi := Column(q, i)
    c := Dot(qi, b) // the coordinate of the projection along q_i
    for k := range p {
        p[k] += c * qi[k]
    }
}
return p, nil
```

你也可以用消元法解正规方程@eq:orth-normal-equations。对于规模很小的精确例子，这是最快的办法。在浮点运算中，当$A$的列接近线性相关时，精度会丢失，第@sec:householder章会解释原因。

::: pitfall pit:orth-sum-needs-orthogonal
把向量在各条直线上的投影相加，只有当基是正交基时，才等于在子空间上的投影。对于平面@ex:orth-project-plane，$\mathbf{b} = (2, 2, 3)$在直线$\mathbf{a}_1$和$\mathbf{a}_2$上的投影分别是$2\mathbf{a}_1 = (2, 2, 0)$和$\tfrac52\mathbf{a}_2 = (0, \tfrac52, \tfrac52)$。它们的和$(2, \tfrac92, \tfrac52)$不等于$(1, 3, 2)$。向量$\mathbf{a}_1$和$\mathbf{a}_2$不正交，因为$\mathbf{a}_1 \cdot \mathbf{a}_2 = 1$。
:::

::: pitfall pit:orth-projection-not-invertible
子空间$W \neq \mathbb{R}^m$上的投影矩阵$P$不可逆：每个$W^{\perp}$中的向量都映到$\mathbf{0}$。公式$P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$不能化简为$AA^{-1}(A^{\mathsf T})^{-1}A^{\mathsf T} = I$，因为不是方阵的矩阵$A$没有逆矩阵。
:::

::: check chk:projections
1. 把$\mathbf{b} = (1, 2, 3)$投影到过$\mathbf{a} = (1, 1, 1)$的直线上，并求误差。
2. 求过$(1, 2)$的直线的投影矩阵，并验证$P^2 = P$。
3. 当$\mathbf{b}$位于$W^{\perp}$中时，$\mathbf{b}$在$W$上的投影是什么？
:::
