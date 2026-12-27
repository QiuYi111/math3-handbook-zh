---
title: 三角形
---

把等边三角形放在平面上，使其中心在原点，顶点$1$在$(0, 1)$处，顶点$2$和$3$分别在角度$210^\circ$和$330^\circ$处。设$r$是旋转$120^\circ$，它把顶点$1$送到$2$，把$2$送到$3$，把$3$送到$1$。设$s_1$是关于竖直轴的反射，它保持顶点$1$不动，并交换$2$和$3$。它们在标准基下的矩阵是
$$ r = \begin{pmatrix} -\tfrac{1}{2} & -\tfrac{\sqrt{3}}{2} \\ \tfrac{\sqrt{3}}{2} & -\tfrac{1}{2} \end{pmatrix}, \qquad s_1 = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}. $$
其余的对称是这两个对称的乘积：$r^2$、$s_2 = s_1 r$和$s_3 = r s_1$，其中$s_i$保持顶点$i$不动。这六个对称组成群$S_3$，@fig:rgal-opening给出了全部六个矩阵。

关键在于：对称的乘积对应矩阵的乘积。要施加$gh$，先施加$h$，再施加$g$；线性映射复合的矩阵就是它们矩阵的乘积。所以$g \mapsto$（即$g$的矩阵）是从$S_3$到$\mathrm{GL}_2(\mathbb{R})$的同态。

同一个群置换三个顶点。设$P(g)$为$3 \times 3$矩阵，使得$P(g)e_i = e_{g(i)}$。则$P(gh)e_i = e_{g(h(i))} = P(g)P(h)e_i$，因此$g \mapsto P(g)$是从$S_3$到$\mathrm{GL}_3(\mathbb{R})$的第二个同态。这就是一个群通过矩阵作用的两种方式。本书的开篇问题是：这样的方式一共有多少种。

## 表示

::: definition def:rgal-representation (表示)
设$G$为一个群，$k$为一个域。群$G$在域$k$上的**表示**是一个$k$上的向量空间$V$，并带有一个同态$\rho: G \to \mathrm{GL}(V)$，从该群映入$V$的可逆线性映射构成的群中。该**表示的次数**为$\dim V$。
:::

::: lean def:rgal-representation
:::

当$\rho$明确时，我们说$V$是一个表示，并把$\rho(g)v$记作$gv$。同态给出$\rho(1) = I$和$\rho(g^{-1}) = \rho(g)^{-1}$（@exr:rgal-lean-inverse）。在本书中，除非另有说明，$G$是有限的，$V$是有限维的。取$V$的一个基$e_1, \dots, e_n$，就把每个$\rho(g)$转化为一个矩阵，从而给出一个同态$G \to \mathrm{GL}_n(k)$，即度数为$n$的矩阵表示。三角形给出$S_3$的一个度数为$2$的表示，顶点给出一个度数为$3$的表示。

## 基的变换

另一个基会给出同一线性映射的其他矩阵。如果$P$是坐标变换的矩阵，那么新的矩阵是$P\rho(g)P^{-1}$。对于三角形，取平面的一个基$v_1, v_2$，其中$v_i$是从中心指向顶点$i$的向量。则$v_3 = -v_1 - v_2$，且每个对称操作会置换$v_1, v_2, v_3$。所以
$$ r = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}, \quad r^2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}, \quad s_1 = \begin{pmatrix} 1 & -1 \\ 0 & -1 \end{pmatrix}, \quad s_2 = \begin{pmatrix} -1 & 0 \\ -1 & 1 \end{pmatrix}, \quad s_3 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
例如，$r v_1 = v_2$和$r v_2 = v_3 = -v_1 - v_2$，它们就是$r$的两列。这些矩阵的元素都是整数，因此也定义了$S_3$在$\mathbb{Q}$上、以及在每个域上的表示。@fig:rgal-matrices把它们和置换矩阵$P(g)$并列展示。

::: figure fig:rgal-matrices {fig=a8-rgal-matrices width=0.95}
$S_3$的六个元素重复出现两次。第一行展示顶点的$3 \times 3$置换矩阵，每个元素$1$处画一个实心方块。第二行展示基$v_1, v_2$下的$2 \times 2$矩阵。每个矩阵下方标注它的迹：上面一行是$3, 0, 0, 1, 1, 1$，下面一行是$2, -1, -1, 0, 0, 0$。
:::

迹不随基而改变，因为$\operatorname{tr}(PAP^{-1}) = \operatorname{tr}(A)$。图中还给出了两个表示的迹，它们在每个元素处相差$1$。@prop:rgal-sign-standard解释了这一点：度数为$3$的表示是平面与一条直线的和，$S_3$在这条直线上不起作用。在第三章中，函数$g \mapsto \operatorname{tr}\rho(g)$成为$\rho$的特征，这是本书的主要工具。

## 本书的问题

相差一个基变换的两个矩阵表示描述的是同一个作用，@sec:rgal-intertwiners称它们为等价的。本书的问题是找出有限群的所有表示（在等价意义下），并从中了解这个群。第二章把问题归结为不可约表示，第三章说明在$\mathbb{C}$上迹决定了一切。

## 群与表示的计算机实现

一个有限的置换群由若干生成元给出。要借助计算机检验一个表示，我们列出该群及其乘法表。

::: algorithm alg:rgal-perm-group (生成元的封闭性)
输入：$\{0, \dots, n - 1\}$上的置换$g_1, \dots, g_s$。输出：由它们生成的群$G$的元素列表，以及它的乘法表。

1. 列表中首先放入单位元。
2. 依次取列表中的每个元素$x$和每个生成元$g_k$，计算$g_k x$。如果是新元素，就把它加进列表，并记下$x$是它的父元素、$k$是它的步。
3. 到列表末尾后，对每一对$x, y$计算$xy$的索引。
:::

列表包含$1$，且对$x \mapsto g_k x$封闭，所以它包含生成元的所有乘积。每个$g_k^{-1}$都是$g_k$的幂，因此这些乘积构成整个群$G$。函数`Closure`保存一个映射`index`，把每个置换映到它在列表中的位置：

```go file=examples/A8/fingroup/fingroup.go region=perm-group
e := groups.Identity(len(gens[0]))
G.Elems, G.Parent, G.Via = []groups.Perm{e}, []int{-1}, []int{-1}
index[key(e)] = 0
for i := 0; i < len(G.Elems); i++ {
    for k, g := range gens {
        y := groups.Mul(g, G.Elems[i])
        if _, ok := index[key(y)]; !ok {
            index[key(y)] = len(G.Elems)
            G.Elems = append(G.Elems, y)
            G.Parent, G.Via = append(G.Parent, i), append(G.Via, k)
        }
    }
}
G.Table = make([][]int, len(G.Elems))
for i, x := range G.Elems {
    G.Table[i] = make([]int, len(G.Elems))
    for j, y := range G.Elems {
        G.Table[i][j] = index[key(groups.Mul(x, y))]
    }
}
```

::: algorithm alg:rgal-check-rep (检查一个表示)
输入：$g_1, \dots, g_s$ 作为 $G$ 的生成元，$A_1, \dots, A_s$ 上的矩阵，或在 $\mathbb{F}_p$ 上、或在 $\mathbb{Z}$ 上带有 $p = 0$。输出：是否存在一个表示 $\rho$ 与 $\rho(g_k) = A_k$，使得对所有 $k$ 成立。

1. 用@alg:rgal-perm-group构造$G$。设$M(1) = I$；当$y$是$x$的父元素、$k$是它的步时，设$M(x) = A_k M(y)$。
2. 检查对每个$k$是否有$M(g_k) = A_k$。
3. 对照乘法表，检查对所有$x, y$是否有$M(xy) = M(x)M(y)$。
:::

如果存在表示$\rho$满足$\rho(g_k) = A_k$，则$\rho(x) = A_k\rho(y)$，所以$\rho = M$，两项检查都会通过。反过来，如果两项检查都通过，则$M$是同态，而$M(x)M(x^{-1}) = M(1) = I$表明每个$M(x)$都可逆。第二步很重要，因为一个生成元也可能通过另一个词到达。函数`CheckRep`返回矩阵$M(x)$，连同答案：

```go file=examples/A8/fingroup/fingroup.go region=check-rep
M := make([]Mat, len(G.Elems))
M[0] = Identity(n)
for i := 1; i < len(G.Elems); i++ {
    M[i] = MulMod(mats[G.Via[i]], M[G.Parent[i]], p)
}
for k, g := range G.Gens {
    if !Equal(M[G.Index(g)], mats[k], p) {
        return M, false
    }
}
for i := range G.Elems {
    for j := range G.Elems {
        if !Equal(M[G.Table[i][j]], MulMod(M[i], M[j], p), p) {
            return M, false
        }
    }
}
```

测试程序从$(0\ 1)$和$(0\ 1\ 2\ 3)$构造$S_4$，得到$24$个元素；又从三个矩阵构造$\mathrm{GL}_2(\mathbb{F}_3)$，得到$48$。

::: check chk:rgal-opening
1. 用标准基下的矩阵计算$s_1 r$，并检查它保持顶点$2$。
2. 求每个$3 \times 3$矩阵$P(g)$的迹，并说明数的是什么。
3. $g \mapsto \det P(g)$是从$S_3 \to \mathbb{R}^{\times}$出发的同态吗？它取哪些值？
:::
