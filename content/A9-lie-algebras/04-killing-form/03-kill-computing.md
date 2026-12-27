---
title: 计算 Killing 形式
---

本节中$k$是任意域，其特征在需要时予以说明。

## 一般线性代数

::: lemma lem:kill-sandwich (两侧乘积的迹) {lean="none: a trace computation over the basis of matrix units; Mathlib does not state the trace of the maps z to azb and z to azᵀb"}
设$a$和$b$是$k$上的$n \times n$矩阵。在$n \times n$矩阵上的线性映射$z \mapsto azb$的迹为$\operatorname{tr} a \operatorname{tr} b$。映射$z \mapsto az^{\mathsf T}b$的迹为$\operatorname{tr}(ab^{\mathsf T})$。
:::

::: proof
线性映射的迹，是对每个基，取该基向量在其自身像中的系数，再把这些系数相加。这里取的基是$E_{ij}$。矩阵$aE_{ij}b$的$(i, j)$元素是$a_{ii}b_{jj}$，对所有$i$和$j$求和得$\operatorname{tr} a \operatorname{tr} b$。矩阵$aE_{ji}b$的$(i, j)$元素是$a_{ij}b_{ij}$，求和得$\sum_{i,j} a_{ij}b_{ij} = \operatorname{tr}(ab^{\mathsf T})$。
:::

::: proposition prop:kill-sl-n ($\mathfrak{gl}_n$和$\mathfrak{sl}_n$的 Killing 形式) {lean="none: a computation of the Killing form in a basis; Mathlib does not state the Killing form of gl n or sl n"}
设$k$为任意域。

1. 在$\mathfrak{gl}_n$上，$\kappa(x, y) = 2n\operatorname{tr}(xy) - 2\operatorname{tr} x \operatorname{tr} y$。
2. 在$\mathfrak{sl}_n$上，$\kappa(x, y) = 2n\operatorname{tr}(xy)$。
:::

::: proof
对于$z \in \mathfrak{gl}_n$，
$$ \operatorname{ad} x \operatorname{ad} y \, z = x(yz - zy) - (yz - zy)x = xyz - xzy - yzx + zyx . $$
由@lem:kill-sandwich，四项的迹分别为$n\operatorname{tr}(xy)$、$\operatorname{tr} x \operatorname{tr} y$、$\operatorname{tr} y \operatorname{tr} x$和$n\operatorname{tr}(yx)$。配上符号，这就是第1部分。现在$\mathfrak{sl}_n$是$\mathfrak{gl}_n$的理想，所以由@prop:kill-ideal-restriction，它的 Killing 形式是第1部分形式的限制，其中$x$和$y$的迹为$0$。
:::

第1部分表明单位元在$\mathfrak{gl}_n$的根中：$\kappa(I, y) = 2n\operatorname{tr} y - 2n\operatorname{tr} y = 0$。在$\mathfrak{gl}_2$上，特征不等于$2$时，该形式的秩为$3$，它的根是$I$所在的直线（@fig:kill-gl2）。

::: figure fig:kill-gl2 {fig=a9-kill-gl2 width=0.85}
$\mathfrak{gl}_2$在$\mathbb{R}$上的 Killing 形式。左图：它在基$E_{11}$、$E_{12}$、$E_{21}$、$E_{22}$下的矩阵，其中六个非零项用阴影标出。右图：对角矩阵$\operatorname{diag}(a, d)$构成的平面，其中$\kappa(x, x) = 2(a - d)^2$。粗线是根基，即单位矩阵所在的直线。在两条细线$a - d = 1$和$a - d = -1$上，都有$\kappa(x, x) = 2$。
:::

::: example ex:kill-sl3 ($\mathfrak{sl}_3$的 Killing 形式)
在$\mathfrak{sl}_3$上，$\kappa(x, y) = 6\operatorname{tr}(xy)$。我们取六个$E_{ij}$（其中$i \neq j$）以及$h_1 = E_{11} - E_{22}$、$h_2 = E_{22} - E_{33}$为基。于是$\kappa(E_{ij}, E_{ji}) = 6$，$\kappa(h_1, h_1) = \kappa(h_2, h_2) = 12$，$\kappa(h_1, h_2) = -6$。其余值为$0$。因此，该矩阵对三对$E_{ij}$，$E_{ji}$各有一个块，对$h_1$，$h_2$有一个块（@fig:kill-gram-sl3），并且
$$ \det = \begin{vmatrix} 0 & 6 \\ 6 & 0 \end{vmatrix}^3 \begin{vmatrix} 12 & -6 \\ -6 & 12 \end{vmatrix} = (-36)^3 \cdot 108 = -5038848 = -3 \cdot 6^8 . $$
所以，$\kappa$非退化，当且仅当$k$的特征既不是$2$也不是$3$。
:::

::: figure fig:kill-gram-sl3 {fig=a9-kill-gram-sl3 width=0.55}
$\kappa$在$\mathfrak{sl}_3$上的$8 \times 8$矩阵（基为$E_{12}$、$E_{13}$、$E_{21}$、$E_{23}$、$E_{31}$、$E_{32}$、$h_1$、$h_2$）。十个非零项用阴影标出并印出，其余$54$项都是$0$。
:::

## 正交代数与辛代数

记$\mathfrak{so}_n$为$n \times n$反对称矩阵构成的空间，$\mathfrak{sp}_{2n}$为满足$x^{\mathsf T}J + Jx = 0$的$2n \times 2n$矩阵$x$构成的空间。这里，$J$的上两行为$0$、$I_n$，下两行为$-I_n$、$0$。所以$J^{\mathsf T} = -J = J^{-1}$。

::: proposition prop:kill-classical ($\mathfrak{so}_n$和$\mathfrak{sp}_{2n}$的 Killing 形式) {lean="none: a computation of the Killing forms of so n and sp 2n in a basis; Mathlib does not state them"}
设$k$的特征不同于$2$。

1. 在$\mathfrak{so}_n$上，$\kappa(x, y) = (n - 2)\operatorname{tr}(xy)$。
2. 在$\mathfrak{sp}_{2n}$上，$\kappa(x, y) = (2n + 2)\operatorname{tr}(xy)$。
:::

::: proof
设$N$为矩阵的阶数，于是第1部分中$N = n$，第2部分中$N = 2n$。第1部分取$\sigma(z) = -z^{\mathsf T}$，第2部分取$\sigma(z) = Jz^{\mathsf T}J$。则$\sigma$是线性的，由$J^{\mathsf T} = -J$和$J^2 = -I$可得$\sigma(\sigma(z)) = z$。每一部分的代数$L$都是满足$\sigma(z) = z$的$z$的空间：将$z^{\mathsf T}J = -Jz$左乘$J$。

设$x, y \in L$，并令$T$为在$\mathfrak{gl}_N$上的映射$\operatorname{ad} x \operatorname{ad} y$。映射$P = \tfrac12(\mathrm{id} + \sigma)$将$\mathfrak{gl}_N$映到$L$上，且在$L$上是恒等的。所以$TP$将$\mathfrak{gl}_N$映入$L$，且在$L$上与$T$一致，并且
$$ \kappa_L(x, y) = \operatorname{tr}(T|_L) = \operatorname{tr}(TP) = \tfrac12\operatorname{tr} T + \tfrac12\operatorname{tr}(T\sigma) . $$
$L$中任意元素的迹为$0$，因为$\operatorname{tr} \sigma(z) = -\operatorname{tr} z$。在第2部分中用到$\operatorname{tr}(Jz^{\mathsf T}J) = \operatorname{tr}(z^{\mathsf T}J^2)$。所以由@prop:kill-sl-n得$\operatorname{tr} T = 2N\operatorname{tr}(xy)$。

第一部分，$T\sigma(z) = -xyz^{\mathsf T} + xz^{\mathsf T}y + yz^{\mathsf T}x - z^{\mathsf T}yx$。由@lem:kill-sandwich可知其迹为$-\operatorname{tr}(xy) + \operatorname{tr}(xy^{\mathsf T}) + \operatorname{tr}(yx^{\mathsf T}) - \operatorname{tr}((yx)^{\mathsf T})$。结合$x^{\mathsf T} = -x$和$y^{\mathsf T} = -y$，此式为$-4\operatorname{tr}(xy)$。所以$\kappa_L(x, y) = \tfrac12(2n - 4)\operatorname{tr}(xy)$。

在第二部分，$T\sigma(z) = xyJz^{\mathsf T}J - xJz^{\mathsf T}Jy - yJz^{\mathsf T}Jx + Jz^{\mathsf T}Jyx$。第一项有迹$\operatorname{tr}(xyJJ^{\mathsf T}) = \operatorname{tr}(xy)$。第二项有$-\operatorname{tr}(xJ(Jy)^{\mathsf T}) = -\operatorname{tr}(xJy^{\mathsf T}J^{\mathsf T}) = \operatorname{tr}(xJy^{\mathsf T}J) = \operatorname{tr}(xy)$，第三项有$\operatorname{tr}(yx)$，同样如此。第四项有$\operatorname{tr}(J(Jyx)^{\mathsf T}) = \operatorname{tr}((yx)^{\mathsf T}J^{\mathsf T}J) = \operatorname{tr}(yx)$。总和是$4\operatorname{tr}(xy)$，且$\kappa_L(x, y) = \tfrac12(4n + 4)\operatorname{tr}(xy)$。
:::

三个族的常数在@fig:kill-constants中。对于$n = 2$，$\mathfrak{so}_n$的常数是$0$，因为$\mathfrak{so}_2$是阿贝尔群。在$\mathfrak{so}_3$上，结合$[e_1, e_2] = e_3$、$[e_2, e_3] = e_1$和$[e_3, e_1] = e_2$，@exr:kill-so3得到$\kappa(u, v) = -2\, u \cdot v$，其行列式为$-8$。

::: figure fig:kill-constants {fig=a9-kill-constants width=0.8}
常数$c$与$\kappa(x, y) = c\operatorname{tr}(xy)$，对$n$从$2$到$6$：$2n$对应$\mathfrak{sl}_n$，$n - 2$对应$\mathfrak{so}_n$，$2n + 2$对应$\mathfrak{sp}_{2n}$。每个常数写在其对应点旁边。
:::

## 由结构常数求 Killing 形式

设$x_1, \dots, x_d$是$L$的一个基，且满足$[x_i, x_j] = \sum_l c_{ij}^l x_l$。$x_a$在$\operatorname{ad} x_i \operatorname{ad} x_j \, x_a$中的系数为$\sum_b c_{ja}^b c_{ib}^a$。对$a$求和得
$$ \kappa(x_i, x_j) = \sum_{a, b = 1}^{d} c_{ia}^{b}\, c_{jb}^{a}, $$ {#eq:kill-gram}
其中我们交换了名字$a$和$b$。

::: algorithm alg:kill-gram (Killing 形式的矩阵)
输入：李代数的结构常数$c_{ij}^l$，基为$x_1, \dots, x_d$。输出：$d \times d$矩阵，其（i, j）元为$\kappa(x_i, x_j)$。

1. 对每一对$(i, j)$，先将和设为$0$。
2. 对于每一对$(a, b)$，将$c_{ia}^{b} c_{jb}^{a}$加到和中。
3. 返回和的矩阵。
:::

Go 包在$\mathbb{Q}$上运行此操作，使用`c[i][a][b]`处理$c_{ia}^{b}$。

```go file=examples/A9/killing/killing.go region=gram
t := new(big.Rat)
for i := range d {
    for j := range d {
        for a := range d {
            for b := range d { // the entry (a, b) of ad x_j times the entry (b, a) of ad x_i
                k[i][j].Add(k[i][j], t.Mul(c[i][a][b], c[j][b][a]))
            }
        }
    }
}
return k
```

该包的测试求得：对$\mathfrak{sl}_2$为$-128$，对$\mathfrak{sl}_3$为$-5038848$，对$\mathfrak{so}_3$为$-8$；对$\mathfrak{so}_4$在由满足$i < j$的$E_{ij} - E_{ji}$构成的基下为$4096$。

::: check chk:kill-computing
1. 求 $\kappa(h, h)$ 在 $\mathfrak{sl}_n$ 中对于 $h = E_{11} - E_{22}$ 和 $n \ge 2$ 的值。
2. 对于哪些$n \ge 1$，$\mathfrak{sp}_{2n}$在$\mathbb{F}_5$上的李氏形式等于$0$？
3. 利用@eq:kill-gram，求代数中的$\kappa(x, x)$，其中基为$x$、$y$，且满足$[x, y] = y$。
:::
