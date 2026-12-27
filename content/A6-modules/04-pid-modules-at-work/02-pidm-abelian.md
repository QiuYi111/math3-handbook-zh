---
title: 由关系生成的阿贝尔群
---

## 从关系到不变因子

一个阿贝尔群通常由生成元和关系给出。取生成元$e_1, e_2$和关系
$$ 2e_1 + 2e_2 = 0, \qquad -2e_1 + 4e_2 = 0 . $$
将每个关系写成系数列的形式。该群是$G = \mathbb{Z}^2 / A\mathbb{Z}^2$与
$$ A = \begin{pmatrix} 2 & -2 \\ 2 & 4 \end{pmatrix} , $$
由于关系迫使成为整数线性组合的列元素是$a_1e_1 + a_2e_2$，这些元素是$0$。这里$\Delta_1 = 2$和$\Delta_2 = \det A = 12$，因此Smith标准形为$\operatorname{diag}(2, 6)$和$G \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6$。@fig:pidm-relations绘制了格点$A\mathbb{Z}^2$位于$\mathbb{Z}^2$内部。

::: figure fig:pidm-relations {fig=a6-pidm-relations width=0.9}
左图：晶格$\mathbb{Z}^2$，其中由关系$(2, 2)$和$(-2, 4)$生成的点$A\mathbb{Z}^2$被标出。由这两个关系张成的胞被着色，其$12$个顶点（含一个角点）构成集合$G = \mathbb{Z}^2 / A\mathbb{Z}^2$的元素。右图：相同的$12$元素以$2 \times 6$个胞组成的网格形式呈现，Smith标准形给出的群为$\mathbb{Z}/2 \oplus \mathbb{Z}/6$。
:::

任何 finitely generated abelian group 的步骤如下。

1. 选择生成元$e_1, \dots, e_n$，并将每个关系$\sum_i a_i e_i = 0$写成一列$(a_1, \dots, a_n)$。将$k$列放入一个$n \times k$矩阵$A$中。
2. 求矩阵 $A$ 的 Smith 正规形 $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$，使用 $d_i > 0$。
3. 读出 $G \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_r \oplus \mathbb{Z}^{n - r}$ 由 @eq:pidm-presented，并去掉含有 $d_i = 1$ 的项。

剩下的$d_i$是@cor:snf-abelian-groups的不变因子，$n - r$是秩。当$A$是方阵且具有$\det A \neq 0$时，该群是有限群，阶为$|\det A|$，如@prop:fab-index-det所示。

## 阶为360的阿贝尔群

由@cor:snf-abelian-groups第3部分可知，有限阿贝尔群是素数幂阶循环群的直和，且这些阶数由群本身决定。因此，阶为$p^e$的阿贝尔群对应于$e$的划分，而对于$n = p_1^{e_1} \cdots p_s^{e_s}$，我们为每个素数选择一个划分。

::: proposition prop:pidm-count-360 (阶为360的阿贝尔群) {lean="none: the count needs the classification of finite abelian groups with uniqueness and a count of partitions, a long argument that is not in Lean yet"}
恰好有六个阿贝尔群的阶为$360 = 2^3 \cdot 3^2 \cdot 5$，直到同构为止。它们的不变因子是
$$ [360], \quad [3, 120], \quad [2, 180], \quad [6, 60], \quad [2, 2, 90], \quad [2, 6, 30] , $$
它们元素阶数为$2$和阶数为$3$的个数依次是$(1, 2)$、$(1, 8)$、$(3, 2)$、$(3, 8)$、$(7, 2)$和$(7, 8)$。因此，这两个数字可以区分这六个群。
:::

::: proof
指数$3$的$2$有三个划分：$3$、$2 + 1$和$1 + 1 + 1$。指数$2$的$3$有两个划分：$2$和$1 + 1$，指数$1$的$5$有一个划分。这共得到$3 \cdot 2 \cdot 1 = 6$组。对于初等因数$2^2, 2, 3, 3, 5$，说@thm:snf-elementary将每个素数的最大幂次放入最后一个不变因子，其余的依次放入前一个因子：$d_2 = 4 \cdot 3 \cdot 5 = 60$和$d_1 = 2 \cdot 3 = 6$。其他五组列表也是这样得到的。

在$\mathbb{Z}/d$中，关于素数$p$的方程$px = 0$有$\gcd(p, d)$个解：$x$必须是$d/\gcd(p, d)$的倍数。在$G = \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$中，解是以元组形式出现的，因此共有$p^m$个，其中$m$是被$p$整除的$d_i$的个数。阶为$p$的元素是这些解中除去$0$以外的部分，因此共有$p^m - 1$个。对于$p = 2$，六个列表各有$m = 1, 1, 2, 2, 3, 3$个，而对于$p = 3$，它们各有$m = 1, 2, 1, 2, 1, 2$个。
:::

@fig:pidm-groups-360列出六个群。证明中的数$m$是$p$的划分的份数。因此，阶为素数的元素个数仅看到划分的份数，一般无法区分不同的群：$\mathbb{Z}/4 \oplus \mathbb{Z}/4$和$\mathbb{Z}/2 \oplus \mathbb{Z}/8$都有$3$个阶为$2$的元素。方程$4x = 0$的解则能区分这两个群：第一个群有$16$个，第二个有$8$个。

::: figure fig:pidm-groups-360 {fig=a6-pidm-groups-360 width=0.95}
六个阶为$360$的阿贝尔群，按@prop:pidm-count-360的顺序排列。每个群为素数$2$选择一个$3$的划分，为素数$3$选择一个$2$的划分。它们以最大部分在前的方式表示为列方框，每行对应一个素数。素数$5$在第一列添加一个方框。不变因子是各列的乘积。每个群下方的两个数字分别表示其阶为$2$和阶为$3$的元素个数。
:::

循环群 $\mathbb{Z}/360$ 有 $\varphi(360) = 360 \cdot \tfrac{1}{2} \cdot \tfrac{2}{3} \cdot \tfrac{4}{5} = 96$ 个阶为 $360$ 的元素。其余五个群都没有，因为在 $\mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$ 中，每个元素 $x$ 都满足 $d_t x = 0$，且 $d_t < 360$ 当 $t \geq 2$ 时。

::: check chk:pidm-abelian
1. 求具有生成元$e_1, e_2, e_3$及关系$2e_1 = 0$、$4e_2 = 0$、$6e_3 = 0$、$e_1 + e_2 + e_3 = 0$的群。
2. 列出阶为$16$的阿贝尔群的不变因子。
3. $\mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/30$ 中有多少个阶为 $2$ 的元素，以及有多少个阶为 $5$ 的元素？
:::
