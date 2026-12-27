---
title: 列空间和零空间
---

每一矩阵都携带两个子空间。一个存在于右端项的空间$\mathbf{b}$中，说明哪些方程组$A\mathbf{x} = \mathbf{b}$有解。另一个存在于未知数的空间$\mathbf{x}$中，说明解的个数。第二章曾遇到这两个子空间，但未命名。本节为它们命名，并通过消元法计算它们。

::: definition def:column-space (列空间)
设$A$为一个$m \times n$矩阵，其列向量为$\mathbf{a}_1, \dots, \mathbf{a}_n$。矩阵$A$的**列空间**是其列向量的张成空间。
$$ C(A) = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_n), $$
$\mathbb{R}^m$的一个子集。
:::

::: definition def:null-space (零空间)
设$A$为一个$m \times n$矩阵。矩阵$A$的**零空间**是方程$A\mathbf{x} = \mathbf{0}$的解的集合。
$$ N(A) = \{\, \mathbf{x} \in \mathbb{R}^n : A\mathbf{x} = \mathbf{0} \,\}, $$
$\mathbb{R}^n$的一个子集。
:::

由@eq:matrix-vector可知，$A\mathbf{x} = x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n$是以$\mathbf{x}$的各元素为权重的列的线性组合。当$\mathbf{x}$取遍$\mathbb{R}^n$时，权重取遍由$n$个实数组成的所有数组，因此
$$ C(A) = \{\, A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n \,\}. $$ {#eq:column-space-image}
用语言来说，列空间是$A$的所有输出组成的集合。一个系统$A\mathbf{x} = \mathbf{b}$有解，当且仅当$\mathbf{b}$是这些输出之一。
$$ A\mathbf{x} = \mathbf{b} \text{ has a solution} \iff \mathbf{b} \in C(A). $$ {#eq:solvable-column-space}

::: theorem thm:null-space-subspace (矩阵的两个子空间)
设$A$为一个$m \times n$矩阵。零空间$N(A)$是$\mathbb{R}^n$的一个子空间，列空间$C(A) = \{A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n\}$是$\mathbb{R}^m$的一个子空间。
:::

::: proof
零空间包含$\mathbf{0}$，因为$A\mathbf{0} = \mathbf{0}$，并且对加法和@prop:homogeneous-closed的倍数封闭。所以由@thm:subspace-test可知它是子空间。列空间是一个张成，所以由@thm:span-smallest可知它是子空间。直接看：$\mathbf{0} = A\mathbf{0}$在其中，而由@prop:mulvec-linear可知$A\mathbf{x} + A\mathbf{y} = A(\mathbf{x} + \mathbf{y})$和$c(A\mathbf{x}) = A(c\mathbf{x})$也在其中。
:::

这两个子空间回答了一个方程组的两个问题。由@eq:solvable-column-space可知，$C(A)$说明哪些右端项$\mathbf{b}$能使方程组有解。由@thm:solution-structure可知，若$\mathbf{x}_p$是$A\mathbf{x} = \mathbf{b}$的一个解，则所有解都是$\mathbf{x}_p + \mathbf{x}_h$，其中$\mathbf{x}_h$在$N(A)$中。所以$N(A)$说明解离唯一解有多远：解唯一，当且仅当$N(A) = \{\mathbf{0}\}$。

## 计算两个子空间

消元同时找出两个子空间。再次考虑矩阵 $A$ 的 @eq:free-example，
$$ A = \begin{bmatrix} 1 & 3 & 0 & 2 \\ 2 & 6 & 1 & 7 \\ 1 & 3 & 2 & 8 \end{bmatrix}. $$

::: example ex:four-columns (一个 3×4 矩阵的两个子空间)
零空间是$\mathbb{R}^4$的子空间。$\mathbf{s}_1 = (-3, 1, 0, 0)$和$\mathbf{s}_2 = (-2, 0, -3, 1)$是@sec:row-reduction找到的特解，由@thm:rank-nullity可知，$A\mathbf{x} = \mathbf{0}$的每个解都是它们的线性组合。所以
$$ N(A) = \operatorname{span}(\mathbf{s}_1, \mathbf{s}_2). $$
列空间是$\mathbb{R}^3$的子空间。@sec:homogeneous把特解解读为$\mathbf{a}_2 = 3\mathbf{a}_1$和$\mathbf{a}_4 = 2\mathbf{a}_1 + 3\mathbf{a}_3$。把@eq:span-extra用两次，就可以从列表中删去$\mathbf{a}_2$和$\mathbf{a}_4$：
$$ C(A) = \operatorname{span}(\mathbf{a}_1, \mathbf{a}_2, \mathbf{a}_3, \mathbf{a}_4) = \operatorname{span}(\mathbf{a}_1, \mathbf{a}_3), \qquad \mathbf{a}_1 = (1, 2, 1), \ \mathbf{a}_3 = (0, 1, 2). $$
求此平面的方程，将$[A \mid \mathbf{b}]$用一般$\mathbf{b} = (b_1, b_2, b_3)$进行行化简。步骤$R_2 \to R_2 - 2R_1$、$R_3 \to R_3 - R_1$和$R_3 \to R_3 - 2R_2$得出
$$ \left[\begin{array}{rrrr|c} 1 & 3 & 0 & 2 & b_1 \\ 0 & 0 & 1 & 3 & b_2 - 2b_1 \\ 0 & 0 & 0 & 0 & 3b_1 - 2b_2 + b_3 \end{array}\right]. $$
最后一行是$0 = 3b_1 - 2b_2 + b_3$。所以$\mathbf{b}$在$C(A)$中当且仅当$3b_1 - 2b_2 + b_3 = 0$。向量$(1, 4, 5)$通过，因为$3 - 8 + 5 = 0$；而$(1, 4, 6)$不通过，因为$3 - 8 + 6 = 1$。这正是@sec:general-solution中的两个右端项。
:::

这个例子给出了每个子空间的两种描述。零空间是方程组的解集，由特解张成。列空间是一个张成，消元后的$[A \mid \mathbf{b}]$中的零行给出了它的方程。第五章会说明，特解和主元列是尽可能短的一组张成向量。要判断给定的$\mathbf{b}$是否在$C(A)$中，不必带着一般的$\mathbf{b}$做消元。

::: algorithm alg:column-space-test (判断是否属于列空间)
1. 用$n + 1$列构造增广矩阵$[A \mid \mathbf{b}]$
2. 用@alg:gauss-jordan计算$R = \operatorname{rref}([A \mid \mathbf{b}])$及其主元列$p_1, \dots, p_r$
3. 如果列$n + 1$是主元列
4. | 返回"$\mathbf{b}$不在$C(A)$中"
5. 在$\mathbb{R}^n$中设$\mathbf{x} = \mathbf{0}$
6. 对$i = 1, \dots, r$，设$x_{p_i} = r_{i, n+1}$
7. 返回"$\mathbf{b}$在$C(A)$中"以及$\mathbf{x}$
:::

若最后一列有主元，就是形如$0 = 1$的一行，如@cor:consistency所示。否则，步骤5和6给出所有自由变量取0的解，而$A\mathbf{x} = \mathbf{b}$把$\mathbf{b}$写成列的线性组合，权重为$x_1, \dots, x_n$。Go 函数`InColumnSpace`用@sec:row-reduction中的函数`RREF`做同样的事。容差决定哪些元素算作0，与第2章相同。它的测试用@ex:four-columns中的矩阵和两个右端项运行。

```go file=examples/A1/rref/colspace.go region=member
aug := make(Matrix, m) // the m by (n+1) matrix [a | b]
for i := range a {
    aug[i] = append(append([]float64(nil), a[i]...), b[i])
}
r, pivots := RREF(aug, tol)
if len(pivots) > 0 && pivots[len(pivots)-1] == n {
    return false, nil // a pivot in the last column: 0 = 1
}
x := make([]float64, n) // free variables 0
for i, p := range pivots {
    x[p] = r[i][n] // row i reads x_p + (free terms) = r[i][n]
}
return true, x
```

@fig:column-space展示了一个列空间，它在$\mathbb{R}^3$中是一个平面。该矩阵的两列是$\mathbf{a}_1 = (1, 1, 0)$和$\mathbf{a}_2 = (0, 1, 1)$，它们张成的平面是$x - y + z = 0$。向量$\mathbf{b} = (1, 2, 1)$是$\mathbf{a}_1 + \mathbf{a}_2$，因此$A\mathbf{x} = \mathbf{b}$有解$\mathbf{x} = (1, 1)$。向量$\mathbf{c} = (1, 0, 0)$计算出$1 - 0 + 0 = 1$，所以不在平面上，且$A\mathbf{x} = \mathbf{c}$无解。第11章将找出最接近的$\mathbf{x}$。

::: figure fig:column-space {fig=a1-column-space width=0.7}
$A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{bmatrix}$的列空间是由它的各列张成的平面$x - y + z = 0$。点$\mathbf{b} = \mathbf{a}_1 + \mathbf{a}_2$在这个平面内。点$\mathbf{c}$（空心点）在平面之上；虚线从$\mathbf{c}$连到平面上的最近点。
:::

## 零空间与行

零空间有自己的图形。矩阵$A$第$i$行的每个元素，与$\mathbf{x}$做点积，就得到$A\mathbf{x}$的第$i$个分量。所以$A\mathbf{x} = \mathbf{0}$说明：$\mathbf{x}$与$A$的每一行都正交（@def:orthogonal）：
$$ N(A) = \{\, \mathbf{x} \in \mathbb{R}^n : \mathbf{x} \text{ is orthogonal to each row of } A \,\}. $$
对于$1 \times 3$矩阵$A = \begin{bmatrix} 1 & 2 & -1 \end{bmatrix}$，零空间是@fig:null-plane中的平面$x + 2y - z = 0$，行$\mathbf{r} = (1, 2, -1)$是该平面的法向量。@fig:null-space-plane画出了这个平面，并让行向量直立在平面上。

::: figure fig:null-space-plane {fig=a1-null-space-plane width=0.6}
$A = \begin{bmatrix} 1 & 2 & -1 \end{bmatrix}$的零空间是过原点、垂直于行$\mathbf{r} = (1, 2, -1)$的平面。特殊解$\mathbf{s}_1 = (-2, 1, 0)$和$\mathbf{s}_2 = (1, 0, 1)$张成这个平面。
:::

::: example ex:rank-one-spaces (秩为1的矩阵)
设$A = \begin{bmatrix} 1 & 2 & -1 \\ 2 & 4 & -2 \end{bmatrix}$。第二行是第一行的2倍，所以与第一行正交的向量也与第二行正交，$N(A)$与上面的$x + 2y - z = 0$是同一个平面。列$(1, 2)$、$(2, 4)$和$(-1, -2)$都是$(1, 2)$的倍数，所以$C(A)$是$\mathbb{R}^2$中经过$(1, 2)$的直线。零空间是$\mathbb{R}^3$中的平面，列空间是$\mathbb{R}^2$中的直线。两个子空间所在的空间不同，这里它们的大小也不同。
:::

::: pitfall pit:row-ops-column-space
行变换不改变零空间，但会改变列空间。由@thm:row-operations-preserve，$A$和$\operatorname{rref}(A)$的方程$A\mathbf{x} = \mathbf{0}$有相同的解，所以$N(A) = N(\operatorname{rref}(A))$。列空间一般不同。例如$A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$，矩阵为@fig:singular-collapse，步骤$R_2 \to R_2 - 2R_1$得到$R = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$。这里$C(A)$是过$(1, 2)$的直线，$C(R)$是过$(1, 0)$的直线。矩阵$R$的主元列表明$A$中哪些列张成$C(A)$，但$R$的各列一般不在$C(A)$中。
:::

本书的Lean库把$C(A)$定义为`A`各列的Mathlib张成，把$N(A)$定义为满足`A *ᵥ x = 0`的`x`组成的集合。它把@eq:column-space-image和@eq:solvable-column-space作为无标签定理证明，并证明下面这条绑定的定理。

::: lean thm:null-space-subspace
:::

::: check chk:column-null
1. 对$A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$，求$N(A)$和$C(A)$。在平面上画出两者。
2. 对可逆的$n \times n$矩阵$A$，$N(A)$和$C(A)$是什么？
3. @fig:column-space中那个矩阵的列空间里是否包含$(2, 3, 4)$？用平面方程判断。
:::
