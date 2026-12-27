---
title: 格拉斯曼流形
---

## 从一个子空间到一个点

设$0 < r < n$，并设$e_0, \dots, e_{n - 1}$为$k^n$的标准基。我们从$0$开始编号，因此$\mathbb{P}^{n - 1}$中的点$[x_0 : \dots : x_{n - 1}]$是$k^n$的一维子空间。如同 A2 中所述，$\mathrm{Gr}(r, n)$是$k^n$的$r$维子空间的集合。这样的子空间等同于$\mathbb{P}^{n - 1}$中维数为$r - 1$的线性子空间。所以$\mathrm{Gr}(1, n) = \mathbb{P}^{n - 1}$，而$\mathrm{Gr}(2, 4)$是$\mathbb{P}^3$的直线集合。对于$r = 0$和$r = n$，该集合只有一个元素，我们不考虑这些情况。

我们用一个$r \times n$矩阵$M$来描述子空间$W$，它的各行是$W$的一组基。取另一组基，得到的矩阵为$gM$，其中$g \in \mathrm{GL}_r(k)$。对于由$r$个列号组成的集合$I$，令$p_I(M)$为$M$中取列号属于$I$的列（按递增顺序）所得的余子式。则$p_I(gM) = \det(g) \, p_I(M)$。这些是$W$的普吕克坐标（@def:wedge-decomposable；在那里基向量是列）。对于两行$u$和$v$，我们记$p_{ij} = u_iv_j - u_jv_i$。这对所有$i$和$j$都有意义，其中$p_{ji} = -p_{ij}$。

::: example ex:grsm-line (直线的坐标)
设$L$为经过$[1 : 0 : 2 : 3]$和$[0 : 1 : 4 : 5]$的$\mathbb{P}^3$中的直线。该矩阵是
$$ M = \begin{pmatrix} 1 & 0 & 2 & 3 \\ 0 & 1 & 4 & 5 \end{pmatrix} , \qquad (p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (1, 4, 5, -2, -3, -2) . $$
这六个数并不独立：$p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12} = -2 + 12 - 10 = 0$。另外两个点$[1 : 1 : 6 : 8]$和$[1 : -1 : -2 : -2]$属于$L$，它们给出的数是这些数的$-2$倍，因为基变换的行列式是$-2$。
:::

由@prop:wedge-subspace可知，点$[p_I(W)]$决定$W$。对于$r = 2$，@thm:wedge-decomposable描述了由二次方程产生的点。下一个证明为每一个$r$找出更高次的方程。

::: theorem thm:grsm-embedding (子空间构成一个射影簇) {lean="none: this library has only the Plücker relations for r = 2, not the injectivity and the closed image"}
设$0 < r < n$和$N = \binom{n}{r} - 1$。映射
$$ \mathrm{Gr}(r, n) \to \mathbb{P}^N , \qquad W \mapsto [p_I(W)]_I , $$ {#eq:grsm-embedding}
是单射，且其像在$\mathbb{P}^N$中是闭集。对于$r = 2$，像是由$p_{ab}p_{cd} - p_{ac}p_{bd} + p_{ad}p_{bc}$定义的（其中$a < b < c < d$）各型的零点集。
:::

::: proof
设$V = k^n$。数$p_I$是$\Lambda^r V$中向量$w_1 \wedge \dots \wedge w_r$在楔积基$e_I$下的坐标，其中$w_1, \dots, w_r$是$W$的一组基（@eq:wedge-coords）。由@prop:wedge-subspace可知该映射是单射。其像由可分解的$\omega \ne 0$所对应的点$[\omega]$组成。最后一句是@thm:wedge-decomposable。对于$r = 2$和$n = 3$，不存在这样的型，且$\mathbb{P}^2$的每个点都在像中。

为了证明像集是闭集，我们研究$\omega$何时可分解。设$\omega \in \Lambda^r V$与$\omega \ne 0$，并考虑线性映射
$$ \mu_\omega : V \to \Lambda^{r + 1}V , \qquad v \mapsto v \wedge \omega . $$
选取$V$的一组基$v_1, \dots, v_n$，使其前$m$个向量是$\ker \mu_\omega$的一组基。把$\omega = \sum_J c_J v_J$写成基向量的楔积$v_J$的线性组合。令$i \le m$。乘积$v_i \wedge v_J$（其中$i \notin J$）是$\Lambda^{r + 1}V$中互不相同的基向量（至多相差一个符号）。因此$v_i \wedge \omega = 0$对每个不包含$i$的$J$给出$c_J = 0$。所以$\omega$中只出现满足$\{ 1, \dots, m \} \subseteq J$的集合$J$。由于$\omega \ne 0$，我们得到$m \le r$。若$m = r$，则$\omega = c \, v_1 \wedge \dots \wedge v_r$，所以$\omega$可分解。反之，若$\omega = w_1 \wedge \dots \wedge w_r \ne 0$，则$r$个线性无关的向量$w_i$位于核中，所以$m = r$。

所以$\omega$可分解当且仅当$\dim \ker \mu_\omega \ge r$，即当且仅当$\mu_\omega$的秩至多为$n - r$。矩阵$\mu_\omega$的元素是$0$或$\omega$的坐标（相差一个符号）。秩的条件说明该矩阵的所有$n - r + 1$阶子式均为$0$。这些子式是$\omega$坐标的多项式，因此像是射影簇。
:::

::: definition def:grsm-variety (格拉斯曼簇)
设$0 < r < n$。映射@eq:grsm-embedding的像是 **格拉斯曼簇** $\mathrm{Gr}(r, n)$，它是$\mathbb{P}^N$中的一个射影簇。该映射本身称为 **普吕克嵌入**。
:::

::: lean def:grsm-variety
:::

从现在起，我们不区分子空间$W$及其点$[p_I(W)]$。$k^n$的另一个基通过$\Lambda^r k^n$的可逆线性映射改变坐标$p_I$。因此它只通过$\mathbb{P}^N$的射影映射改变这个簇，并且每个矩阵$g \in \mathrm{GL}_n(k)$都给出簇$\mathrm{Gr}(r, n)$的一个自同构$W \mapsto g(W)$。我们常用这一点把子空间放到一个合适的位置。

## 坐标图

在$\mathbb{P}^{n - 1}$附近，我们除以一个非$0$的坐标。对于$\mathrm{Gr}(r, n)$，我们乘以一个可逆的$r \times r$块的逆。

::: example ex:grsm-chart (具有$p_{01} \ne 0$的直线)
令$W \in \mathrm{Gr}(2, 4)$，其中$p_{01}(W) \ne 0$。矩阵$M$的$W$的前两列构成可逆矩阵$g$，并且$g^{-1}M$是$W$中唯一具有如下形式的矩阵
$$ \begin{pmatrix} 1 & 0 & a & b \\ 0 & 1 & c & d \end{pmatrix} , \qquad (p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (1, c, d, -a, -b, ad - bc) . $$ {#eq:grsm-chart}
所以$a, b, c, d$是集合$p_{01} \ne 0$上的坐标，且$\mathbb{A}^4$中的每一个点都出现。这四个数又是普吕克坐标，仅相差符号，最后一个坐标$p_{23} = ad - bc$由其他坐标决定。@fig:grsm-chart展示了这个图表以及另一个图表。
:::

::: figure fig:grsm-chart {fig=g7-grsm-chart width=0.9}
$\mathrm{Gr}(2, 4)$的坐标图$p_{01} \ne 0$和$p_{13} \ne 0$。阴影部分是单位矩阵，其余四个元素是自由的。若一条直线的两个余子式$p_{01}$和$p_{13}$都不为$0$，则该直线的矩阵具有上述两种形式。
:::

::: proposition prop:grsm-charts (格拉斯曼簇的坐标图) {lean="none: Mathlib has no Grassmannian as a projective variety with its charts, so the isomorphism of G_I with affine space has no statement there"}
设 $0 < r < n$。对于含有 $r$ 个元素的集合 $I \subset \{ 0, \dots, n - 1 \}$，令 $G_I$ 为所有 $W \in \mathrm{Gr}(r, n)$ 的集合，其中包含 $p_I(W) \ne 0$。

1. 这些集合$G_I$是开集，并且覆盖$\mathrm{Gr}(r, n)$，每个$G_I$都同构于$\mathbb{A}^{r(n - r)}$。
2. $\mathrm{Gr}(r, n)$是一个维数为$r(n - r)$的不可约光滑簇。它是一个有理簇。
:::

::: proof
1. 集合$G_I$是标准仿射片段$\mathbb{P}^N$中集合$\mathrm{Gr}(r, n)$的一部分，因此是开集。$W$的某个余子式不是$0$，所以这些集合构成覆盖。

   设$i_1 < \dots < i_r$为$I$的元素。如同例子所示，每个$W \in G_I$恰好对应一个矩阵$X$，其在$I$中的各列构成单位矩阵。反之，每个这样的矩阵的秩为$r$，并给出$G_I$中的一个点。其余元素$x_{lj}$，在$1 \le l \le r$和$j \notin I$条件下是任意的。这给出了$G_I$与$\mathbb{A}^{r(n - r)}$之间的一一对应。我们证明该对应在两个方向上都是态射，依据@prop:mrat-to-affine。

   从$X$到$W$：我们有$p_I = 1$，其他坐标$p_J/p_I$是$X$的余子式，因此它们是$x_{lj}$的多项式。从$W$到$X$：令$J$为集合$I$，其中$i_l$被替换为$j \notin I$。在列$I$处取单位矩阵，并把列$j$放在位置$l$。新矩阵的行列式为$x_{lj}$。它包含$J$的各列（顺序可能不同），所以$x_{lj} = \pm p_J/p_I$。这是$G_I$上的正则函数。

2. 任意两个坐标图相交。设$I \ne J$，并选取一个双射$\sigma : I \setminus J \to J \setminus I$。设$W$由向量$e_i$张成，其中$i \in I \cap J$和$e_i + e_{\sigma(i)}$分别对应$i \in I \setminus J$。在列$I$中，这些向量构成单位矩阵，列顺序可能不同；在列$J$中也是如此。因此$p_I(W) \ne 0$和$p_J(W) \ne 0$。

   *不可约性。* 设$O$和$O'$是$\mathrm{Gr}(r, n)$中的非空开子集。则$O$与某个$G_I$相交，$O'$与某个$G_J$相交。集合$G_I \cap G_J$是开集且非空。坐标图$G_I$不可约，所以$O$与$G_I \cap G_J$相交。同理，$O'$与$G_I \cap G_J$相交。该集合在$G_I$中是开集，因此不可约，且它的两个非空开子集相交。故$O \cap O' \ne \emptyset$。

   *其余部分。* 不可约簇的非空开子集具有相同的维数（@thm:vdim-trdeg），所以维数是$r(n - r)$。每个点都有一个邻域同构于仿射空间，所以它是光滑点（@def:tspc-smooth）。坐标图$G_I$也同构于$\mathbb{P}^{r(n - r)}$的一个开子集。所以$\mathrm{Gr}(r, n)$与这个射影空间双有理等价。
:::

对于$r = 1$，这些坐标图就是$\mathbb{P}^{n - 1}$的标准仿射块。$\mathbb{P}^3$中的直线构成的簇维数是$2 \cdot 2 = 4$，正如我们在@sec:grsm-opening中所猜测的那样。

::: pitfall pit:grsm-charts (一张坐标图不能展示所有直线)
一条位于平面$x_0 = 0$内、位于平面$x_1 = 0$内或与直线$x_0 = x_1 = 0$相交的直线，均未出现在图@eq:grsm-chart中。所有这些直线都满足$p_{01} = 0$。它们位于图的无穷远处。由于图是稠密的，在一个图中进行维数计数是安全的。但特殊直线的列表则不然。
:::

## 线与坐标之间

@prop:grsm-charts的证明也给出了一种求该子空间的方法。

::: algorithm alg:grsm-plucker (普吕克坐标及其反向)
*输入：*域中的六个元素$p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}$，不全为$0$。*输出：*张成具有这些普吕克坐标的直线的两个点，或者回答不存在这样的直线。

1. 如果$p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12} \ne 0$，则回答“无直线”并停止。
2. 选择满足$p_{ab} \ne 0$的$a < b$。令$p_{ii} = 0$并令$p_{ji} = -p_{ij}$。
3. 返回点$[p_{a0} : p_{a1} : p_{a2} : p_{a3}]$和点$[p_{b0} : p_{b1} : p_{b2} : p_{b3}]$。
:::

这两行在列$a$和$b$上是单位矩阵，只差因子$p_{ab}$以及行的顺序和符号。所以这就是图$p_{ab} \ne 0$的矩阵。对于@ex:grsm-line和$a = 0$的取值$b = 1$，我们得到$(0, 1, 4, 5)$和$(-1, 0, -2, -3)$。这两行张成该例子中的直线。函数`Line`（位于`examples/G7/grassmannian`）在$\mathbb{F}_p$上完成这一步。

```go file=examples/G7/grassmannian/grassmannian.go region=line
if Q(q, p) != 0 {
    return u, v, false
}
for n, ab := range pairs {
    if q[n] == 0 {
        continue
    }
    for i := range 4 {
        u[i] = mod(at(q, ab[0], i), p)
        v[i] = mod(at(q, ab[1], i), p)
    }
    return u, v, true
}
return u, v, false // all six numbers are 0
```

::: check chk:grsm-variety
1. 在$\mathbb{P}^3$中找一条直线，使它的六个坐标$p_{ij}$中恰好有一个不等于$0$。这样的直线有多少条？
2. 哪条直线的坐标是$(p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (0, 1, 1, 1, 1, 0)$？
:::
