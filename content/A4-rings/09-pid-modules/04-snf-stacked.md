---
title: 堆叠基底
---

$F^n$的子空间$W$有一组基可扩充为$F^n$的基。但$R^n$的子模不一定如此：$2\mathbb{Z}$的基$2$不能扩充为$\mathbb{Z}$的基。史密斯标准形给出了实际能做到的最好结果。$R^n$的基和该子模的基可以这样选取：第二个基中的每个向量都是第一个基中某个向量的倍数。

::: definition def:snf-stacked (堆叠基底)
设$N$是$R^n$的子模。若$d_1 \mid d_2 \mid \dots \mid d_r$，且$d_1 e_1, \dots, d_r e_r$是$N$的基，则$R^n$的基$e_1, \dots, e_n$与$R$中非零元素$d_1, \dots, d_r$（满足$r \leq n$）构成$N \subseteq R^n$的**堆叠基**。
:::

::: proposition prop:snf-stacked (存在堆叠基底)
设$R$是一个主理想整环。$R^n$的每个子模$N$都有堆叠基。
:::

::: proof
由@thm:snf-submodule-free可知，$N$有一组基$c_1, \dots, c_r$，满足$r \leq n$。设$A$是以$c_j$为列向量的$n \times r$矩阵。由@thm:snf-smith可知，存在可逆矩阵$P$和$Q$，使得$PAQ = D$为史密斯标准形。

设$e_1, \dots, e_n$为$P^{-1}$的列向量。它们构成$R^n$的基，因为$v \mapsto P^{-1}v$是$R^n$的自同构，把它映成这些列向量。$AQ$的列向量张成$N$，因为$Q$可逆。它们也线性无关：若$AQv = 0$，则$Qv = 0$，因为$A$的列向量线性无关，所以$v = 0$。因此，$AQ = P^{-1}D$的列向量构成$N$的基。$D$的第$j$列是$d_j$倍的第$j$个标准基向量，所以$P^{-1}D$的第$j$列是$d_j e_j$。基中没有零向量，所以$d_1, \dots, d_r$都不为零；它们又依次整除，因为$D$是史密斯标准形。
:::

在堆叠基中，包含映射$N \to R^n$的矩阵是$D$：它把$N$的第$j$个基向量映到$d_j e_j$。两边各选好基后，这个包含映射就是对角形的。这正是A2对子空间所叙述的定理形式，其中所有$d_j = 1$。

::: example ex:snf-stacked (平面上的堆叠基底)
设$N \subseteq \mathbb{Z}^2$由$(4, 2)$和$(2, 4)$张成。矩阵$A = \begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix}$的史密斯标准形是$\operatorname{diag}(2, 6)$：这些元素的最大公因数是$2$，且$\det A = 12$。@alg:snf-smith的一次运行先交换列，再从第$2$行减去$2$倍的第$1$行，然后清除第$1$行。在最后一次变号之前，它有
$$ P = \begin{pmatrix} 1 & 0 \\ -2 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 \\ 0 & -6 \end{pmatrix}, \qquad P^{-1} = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix} . $$
所以$e_1 = (1, 2)$和$e_2 = (0, 1)$是$\mathbb{Z}^2$的基，$2e_1 = (2, 4)$和$-6e_2$是$N$的基。$2e_1, 6e_2$也是基，其中$6e_2 = (0, 6)$。事实上$(4, 2) = 2 \cdot (2, 4) - (0, 6)$。@fig:snf-stacked展示了旧的基和堆叠基。$N$中的两个平行四边形面积都是$12$，即$N$在$\mathbb{Z}^2$中的指数，并且$\mathbb{Z}^2 / N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6$。
:::

::: figure fig:snf-stacked {fig=a4-snf-stacked width=0.85}
兰兰所考虑的子格$N$，由$(4, 2)$和$(2, 4)$张成。大点是$N$的点。左图：$\mathbb{Z}^2$的标准基与给定的$N$的基及其构成的平行四边形。右图：$\mathbb{Z}^2$的基$e_1 = (1, 2)$、$e_2 = (0, 1)$，以及$N$的基$2e_1$、$6e_2$。第二个基的每一个向量都是第一个基的一个向量的倍数。
:::

基并不唯一。在例子中，$e_1$和$e_2 + e_1 = (1, 3)$也成立，以$2e_1$和$6(e_2 + e_1)$作为$N$的基，因为$6e_1 = 3 \cdot 2e_1$位于$N$之中。元素$d_j$在单位意义下是唯一的，如@sec:snf-uniqueness所示，因为它们由模$R^n / N$决定。

::: corollary cor:snf-quotient-of-stacked (堆叠子模的商)
如果$e_1, \dots, e_n$和$d_1, \dots, d_r$是$N \subseteq R^n$的堆叠基底，那么
$$ R^n / N \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} . $$
:::

::: proof
映射$\varphi: R^n \to R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r}$，其中
$$ \varphi(a_1 e_1 + \dots + a_n e_n) = (a_1 + (d_1), \dots, a_r + (d_r), a_{r+1}, \dots, a_n) $$
是良定义的，因为$e_i$构成基，并且它是满同态。它的核由满足以下条件的$\sum a_i e_i$组成：当$i \leq r$时$d_i \mid a_i$，当$i > r$时$a_i = 0$。这些正是$d_1 e_1, \dots, d_r e_r$的组合，即$N$。第一同构定理（@thm:modh-isomorphism-theorems）给出结论。
:::

在$r = n$的$\mathbb{Z}$上，商有$|d_1 d_2 \cdots d_n|$个元素；对任何列向量构成$N$的基的矩阵$A$，由@prop:snf-minors可知，这也是$|\det A|$。这就是A3的@prop:fab-index-det。

::: check chk:snf-stacked
1. 设$N \subseteq \mathbb{Z}^2$由$(2, 0)$和$(0, 3)$张成。证明$e_1 = (2, 3)$、$e_2 = (1, 1)$与$d_1 = 1$、$d_2 = 6$是$N$的堆叠基。
2. 求$N = 2\mathbb{Z}^2$的堆叠基底。哪些$\mathbb{Z}^2$的基底可作为$e_1, e_2$？
3. 对于秩为$n$的子模$N \subseteq \mathbb{Z}^n$，证明$|\mathbb{Z}^n / N| = |d_1 \cdots d_n|$。
:::
