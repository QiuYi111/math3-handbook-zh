---
title: 列正交性
---

## 第二正交关系

表的各行在第3章的内积下是标准正交的，该内积用类的大小对每个类加权。用共轭类$C_1, \dots, C_r$和$g_k \in C_k$写出时，@thm:chor-orthogonality表示
$$ \sum_{k=1}^{r} |C_k|\,\chi_i(g_k)\overline{\chi_j(g_k)} = |G|\,\delta_{ij} . $$
列满足一种没有权重的类似关系，称为**列正交关系**。

::: theorem thm:ctab-column-orthogonality (列正交性) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
设 $g, h \in G$。则
$$ \sum_{\chi \in \operatorname{Irr}(G)} \chi(g)\overline{\chi(h)} = \begin{cases} |C_G(g)| & \text{if } h \text{ is conjugate to } g, \\ 0 & \text{otherwise.} \end{cases} $$
:::

::: proof
设$X$为表格，设$D$为对角矩阵，其对角线元素为$|C_1|, \dots, |C_r|$，并设$X^*$为$X$的共轭转置。上面的行关系表明$XDX^* = |G|I$。所以$X$可逆，且$|G|^{-1}DX^*$是$X$的右逆。方阵的右逆也是左逆，所以$DX^*X = |G|I$。该等式中第$(k, l)$个元素为
$$ |C_k|\sum_{i=1}^{r}\overline{\chi_i(g_k)}\chi_i(g_l) = |G|\,\delta_{kl} . $$
由@prop:act-class-size，得$|G|/|C_k| = |C_G(g_k)|$。取$g = g_l$和$h = g_k$。由于两边仅依赖于$g$和$h$的类，此即证得定理。
:::

证明有更简洁的形式。设$U$为$r \times r$矩阵，其元素为
$$ U_{\chi C} = \chi(g_C)\sqrt{|C|/|G|} , $$
每行对应一个$\chi \in \operatorname{Irr}(G)$，每列对应一个共轭类$C$。行关系表示$UU^* = I$，列关系表示$U^*U = I$。对方阵而言，二者中任一个都蕴含另一个。所以加权表$U$是酉矩阵。@exr:ctab-column-proof借助类函数的基给出了另一个证明。

## 由各列求中心化子

取$h = g$。该定理说，$g$这一列中各元素的模平方$|\chi(g)|^2$之和为$|C_G(g)|$。所以表格给出了每个中心化子的阶，从而也给出了每个共轭类的大小$|G|/|C_G(g)|$。第一列给出$|C_G(1)| = |G| = \sum_\chi \chi(1)^2$，即@cor:chor-sum-squares的公式。@fig:ctab-columns对$S_4$说明了这一点。

::: figure fig:ctab-columns {fig=a8-ctab-columns width=0.95}
列正交性对$S_4$成立。五列各自的模平方和依次为$24, 4, 8, 3, 4$，它们等于$24/|C|$，即各中心化子的阶。括号所连的两列，其乘积之和为$0$。右侧的加权表$U$是酉矩阵。
:::

$(1\ 2)$列给出$1 + 1 + 0 + 1 + 1 = 4$。$(1\ 2)$的中心化子是$\{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$，其共轭类有$24/4 = 6$个元素。$(1\ 2)(3\ 4)$列给出$1 + 1 + 4 + 1 + 1 = 8$，其中心化子是一个阶为$8$的二面体群。$(1\ 2\ 3)$列给出$3$，其中心化子是$\langle (1\ 2\ 3) \rangle$。

不同列是正交的。对于$(1\ 2)$和$(1\ 2\ 3\ 4)$，其和为$1 \cdot 1 + (-1)(-1) + 0 \cdot 0 + 1 \cdot (-1) + (-1) \cdot 1 = 0$。有两个结论值得说明。

- 不同类的列互不相同，因为它们正交且不等于$0$。所以表格能区分各个类。
- 由@prop:chor-basic可知，$g^{-1}$的列是$g$的列的复共轭。所以$g$与$g^{-1}$共轭，当且仅当它的列是实数。

第二点表明，$S_4$中的每个元素都与它的逆共轭，这一点我们在第4.1节中已直接看出。在$A_4$中，$(1\ 2\ 3)$的列不是实数，所以在$A_4$中$(1\ 2\ 3)$不与$(1\ 3\ 2)$共轭。

## 完成一张特征标表

假设除一行外其余各行都已知。把缺少的特征标记为$\psi$。它的次数由第一列求得，因为$\psi(1)^2 = |G| - \sum_{\chi \ne \psi}\chi(1)^2$。至于$g \ne 1$，$1$与$g$两列正交，这给出
$$ \psi(g) = -\frac{1}{\psi(1)}\sum_{\chi \ne \psi}\chi(1)\chi(g) . $$
这正是第4.1节中求得$\chi_2$的那一步。当缺少两行或更多行时，各列仍能给出缺失行上的值$\sum \chi(g)\overline{\chi(h)}$，而这些值往往只留下少数几种可能。@exr:ctab-s3-last-row正是以这种方式要求求出$S_3$的最后一行。

这个公式并不能证明缺少的那一行是某个特征标。它只是说：如果其余各行都是不可约特征标，而表中还要多一行，那么这一行就是$\psi$。行数等于共轭类数，所以我们总知道还缺几行。

::: check chk:ctab-columns
1. 利用$(1\ 2\ 3\ 4)$的列求出它在$S_4$中的中心化子的阶，并指出这个中心化子是什么。
2. 利用第一列证明：有限群是阿贝尔群，当且仅当它的每个不可约特征标的次数都是$1$。
3. 一个阶为$8$的群有五个共轭类。它的不可约特征标度数是多少？
:::
