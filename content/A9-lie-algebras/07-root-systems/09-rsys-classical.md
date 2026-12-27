---
title: 经典根系
---

秩$2$的根系有四种。对每个秩$n \geq 1$，都有来自整数向量的根系，它们属于经典代数。

## 四个系列

::: proposition prop:rsys-classical (根系$A_n$、$B_n$、$C_n$、$D_n$) {lean="none: Mathlib does not construct the root systems of types A, B, C and D"}
对类型$B_n$、$C_n$和$D_n$，设$E = \mathbb{R}^n$。对于$A_n$，设$E$为$\mathbb{R}^{n+1}$中坐标和为$0$的向量空间。以下集合是秩为$n$的根系，并具有给定的基。在列表中$i \neq j$，各种符号选择都会出现。

| 类型 | 根 | 数量 | 基 |
| --- | --- | --- | --- |
| $A_n$, $n \geq 1$ | $\varepsilon_i - \varepsilon_j$ | $n(n + 1)$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_n - \varepsilon_{n+1}$ |
| $B_n$, $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$和$\pm\varepsilon_i$ | $2n^2$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_n$ |
| $C_n$, $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$和$\pm2\varepsilon_i$ | $2n^2$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, 2\varepsilon_n$ |
| $D_n$, $n \geq 2$ | $\pm\varepsilon_i \pm \varepsilon_j$ | $2n(n - 1)$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_{n-1} + \varepsilon_n$ |

$B_n$的对偶是$C_n$，$C_n$的对偶是$B_n$。所有这些根系都是不可约的，除了$D_2$，它是$A_1 \times A_1$。
:::

::: proof
*基底。* 每一行中，给定的基有$n$个元素。我们把每个根或其相反数写成的这些元素的整数系数线性组合$\geq 0$。对于$i < j$，
$$ \varepsilon_i - \varepsilon_j = (\varepsilon_i - \varepsilon_{i+1}) + \dots + (\varepsilon_{j-1} - \varepsilon_j) . $$ {#eq:rsys-sum-of-simple}
对于$A_n$，这就是全部。对于$B_n$，有$\varepsilon_i = (\varepsilon_i - \varepsilon_n) + \varepsilon_n$，而$\varepsilon_i + \varepsilon_j$是$\varepsilon_i$与$\varepsilon_j$之和。对于$C_n$，有$2\varepsilon_i = 2(\varepsilon_i - \varepsilon_n) + 2\varepsilon_n$和$\varepsilon_i + \varepsilon_j = (\varepsilon_i - \varepsilon_j) + 2\varepsilon_j$。对于$D_n$和$i < j < n$，有$\varepsilon_i + \varepsilon_j = (\varepsilon_i - \varepsilon_{n-1}) + (\varepsilon_j - \varepsilon_n) + (\varepsilon_{n-1} + \varepsilon_n)$。对于$i < n - 1$，有$\varepsilon_i + \varepsilon_n = (\varepsilon_i - \varepsilon_{n-1}) + (\varepsilon_{n-1} + \varepsilon_n)$。这些公式中的差$\varepsilon_i - \varepsilon_i$等于$0$。这证明了 (B2)。每组根都张成$E$：在$A_n$中，坐标和为$0$的向量$v$等于$\sum_{i=1}^n (v_1 + \dots + v_i)(\varepsilon_i - \varepsilon_{i+1})$；在其他类型中，$E$由$\varepsilon_i$张成，而这些正是根的组合。因此$n$个向量张成$E$，且$\dim E = n$，故 (B1) 成立。

*$A_n$、$B_n$和$D_n$的公理。* 设$M$为$E$中坐标均为整数的向量构成的集合。$M$中满足$(v, v) = 2$的向量有两个坐标为$\pm1$，其余为$0$；满足$(v, v) = 1$的向量有一个坐标为$\pm1$。所以
$$ A_n, D_n = \{v \in M : (v, v) = 2\}, \qquad B_n = \{v \in M : (v, v) \in \{1, 2\}\} . $$ {#eq:rsys-short-vectors}
这些集合是有限的，且不包含$0$，它们张成$E$。对于两个这样的向量，$(\beta, \alpha)$是整数，$(\alpha, \alpha)$为$1$或$2$，因此$\langle\beta, \alpha\rangle = 2(\beta, \alpha)/(\alpha, \alpha) \in \mathbb{Z}$。这即是 (R4)。所以$s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$在$M$中，且与$\beta$长度相同，故 (R3) 成立。设$\alpha$和$c\alpha$都在该集合中。它们的非零坐标是$\pm1$，因此$c = \pm1$。这即是 (R2)。

*$C_n$和对偶性。* 在$B_n$中，$\pm\varepsilon_i$的余根是$\pm2\varepsilon_i$，而$\pm\varepsilon_i \pm \varepsilon_j$的余根是同一个向量。因此$B_n^\vee = C_n$。由@prop:rsys-dual可知，$C_n$是根系，且$C_n^\vee = B_n$。

*数量。*$A_n$中有$(n + 1)n$个有序对$i \neq j$。有$\tfrac12n(n - 1)$个集合$\{i, j\}$，每个有四种符号选择，因此$D_n$有$2n(n - 1)$个根。对于$B_n$和$C_n$，加上$2n$，得到$2n^2$。

*不可约性。* 我们使用@prop:rsys-irreducible-base。在$A_n$、$B_n$和$C_n$中，基的每个元素都不与下一个元素正交。所以如果$\Delta$是两个正交子集的并集，那么$\Delta$的全部都在其中一个子集中，另一个为空。在$D_n$且$n \geq 3$时，前$n - 1$个元素也是如此，而$\varepsilon_{n-1} + \varepsilon_n$与$\varepsilon_{n-2} - \varepsilon_{n-1}$不正交。在$D_2$中，基的两个元素正交。
:::

## 经典代数再次出现

由@prop:rtsp-classical-roots和@eq:rtsp-classical-form可知，$\mathfrak{so}_{2n+1}$、$\mathfrak{sp}_{2n}$和$\mathfrak{so}_{2n}$的根是这些向量，且内积是标准内积的倍数。因此它们的根系为$B_n$、$C_n$和$D_n$。对于$\mathfrak{sl}_{n+1}$，由@ex:rtsp-hexagon的公式得$t_{\varepsilon_i - \varepsilon_j} = \tfrac{1}{2(n + 1)}(E_{ii} - E_{jj})$。所以两个根的内积是$\tfrac{1}{2(n+1)}$倍的标准内积，根系为$A_n$。除$\mathfrak{so}_2$外，这些代数都是半单的（@ex:kill-semisimple）。由@thm:rsys-simple-irreducible可知，$n \geq 1$时的代数$\mathfrak{sl}_{n+1}$、$\mathfrak{so}_{2n+1}$和$\mathfrak{sp}_{2n}$，以及$n \geq 3$时的$\mathfrak{so}_{2n}$，都是单的。

在低秩时，有些名称重合。$A_1$、$B_1$和$C_1$彼此同构；由@thm:rsys-rank-two可知，$B_2$和$C_2$也同构。此外，$A_3$和$D_3$也同构（@exr:rsys-a3-d3）。

::: example ex:rsys-rank-three (三维空间)
根系$A_3$有$12$个根，它们长度都相同。在$D_3$的坐标中，它们是$\mathbb{R}^3$中的向量$\pm\varepsilon_i \pm \varepsilon_j$。它们是顶点为$(\pm1, \pm1, \pm1)$的立方体的$12$条棱的中点。它们是具有$8$个三角形和$6$个正方形的多面体的顶点，即截半立方体（@fig:rsys-a3）。

边是夹角为$60^\circ$的根对组成的，因此内积为$1$。这样的根在一个非零坐标上相同，它们另一个非零坐标的位置不同。三个根$\varepsilon_1 + \varepsilon_2$、$\varepsilon_1 + \varepsilon_3$、$\varepsilon_2 + \varepsilon_3$在立方体的顶点$(1, 1, 1)$处构成一个三角形。四个根$\varepsilon_1 \pm \varepsilon_2$、$\varepsilon_1 \pm \varepsilon_3$在面$x_1 = 1$上构成一个正方形。其他顶点和面给出其他的三角形和正方形。每条边属于一个三角形和一个正方形，因此共有$8 \cdot 3 = 6 \cdot 4 = 24$条边。

如果加上立方体六个面心对应的六个向量$\pm\varepsilon_i$，就得到$B_3$的$18$个根（@fig:rsys-b3）。
:::

::: figure fig:rsys-a3 {fig=a9-rsys-a3 width=0.55}
在$D_3$的坐标下，$A_3$的$12$个根。它们是截半立方体的顶点，棱用灰色表示。@exr:rsys-a3-d3的基$\alpha_1 = \varepsilon_2 - \varepsilon_3$、$\alpha_2 = \varepsilon_1 - \varepsilon_2$、$\alpha_3 = \varepsilon_2 + \varepsilon_3$用彩色画出。
:::

::: figure fig:rsys-b3 {fig=a9-rsys-b3 width=0.55}
$B_3$的$18$个根：$12$条长根指向立方体各棱的中点，$6$条彩色短根指向各面的中心。
:::

还有五个不可约根系。$G_2$是其中之一。其余四个分别称为$F_4$、$E_6$、$E_7$和$E_8$，根的个数分别为$48$、$72$、$126$和$240$。第九章构造了它们，并证明这个列表是完整的。

::: check chk:rsys-classical
1. 求$B_3$关于基@prop:rsys-classical的正根，以及$\varepsilon_1 + \varepsilon_2$的高度。
2. $B_4$、$C_4$和$D_4$各有几个根？$C_4$的根中有多少个是长根？
3. 为什么$n \geq 2$时$B_n$与其对偶不相等？为什么$B_3$与$C_3$不同构？
:::
