---
title: 哪些直线相交
---

## 施莱夫利符号

设$S$为光滑三次曲面，按@thm:cubs-six-points的写法，将它表示为$\mathbb{P}^2$沿六个点的吹胀。它的直线是：对$1 \le i \le 6$，有$a_i$和$b_i$；对$1 \le i < j \le 6$，有$c_{ij} = c_{ji}$。这一记法源于施莱夫利。@fig:cubs-incidence展示了哪些直线相交。

::: proposition prop:cubs-meeting (哪些直线相交) {lean="none: this library has only the products of the 27 classes, not the lines on a cubic surface"}
$S$上两条不同的直线恰在下列情形相交。

- 当$i \ne j$时，$a_i$和$b_j$相交。
- 当$i \in \{j, k\}$时，$a_i$和$c_{jk}$相交；$b_i$和$c_{jk}$也是如此。
- 当$i, j, k, l$是四个不同的数时，$c_{ij}$和$c_{kl}$相交。
:::

::: proof
由@thm:blw-classes可知，我们需要计算这些类的乘积。这些类是
$$ a_i = (0; -e_i) , \qquad b_j = (2; e - e_j) , \qquad c_{ij} = (1; e_i + e_j) , $$ {#eq:cubs-classes}
其中$e_1, \dots, e_6$是$\mathbb{Z}^6$的标准基，$e$是它们的和。乘积@eq:blw-form给出$a_i \cdot a_j = 0$，而$a_i \cdot b_j$是$e - e_j$在位置$i$处的分量。同样，$a_i \cdot c_{jk}$是$e_j + e_k$在位置$i$处的分量。当$i \ne j$时，有$b_i \cdot b_j = 4 - 4 = 0$。最后，若$i \notin \{j, k\}$，则$b_i \cdot c_{jk}$为$2 - 2 = 0$，否则为$2 - 1 = 1$。还有$c_{ij} \cdot c_{kl} = 1 - |\{i, j\} \cap \{k, l\}|$。两条直线相交，当且仅当乘积为$1$。
:::

::: figure fig:cubs-incidence {fig=g7-cubs-incidence width=0.72}
$27$条直线的表格。若某行与某列的直线相交，则该格被填上。每行有十个填满的格。所有光滑三次曲面的表格都相同。
:::

所以所有光滑三次曲面的相交表都相同。我们称它为$27$条直线的*构型*。其中包含的数字比$27$多。

::: proposition prop:cubs-numbers (配置的数目) {lean="none: this library has only the counts 45 and 216 for a table of 27 symbols, not for the lines on a cubic surface"}
一个光滑三次曲面有$45$个三切平面和$216$对异面直线。它的直线包含$72$组六条两两异面的直线。
:::

::: proof
每条直线在$5$个三切平面内，每个这样的平面含$3$条直线。所以共有$27 \cdot 5/3 = 45$个平面。每条直线与$16$条其他直线异面，所以共有$27 \cdot 16/2 = 216$对。数$72$是证明@thm:cubs-group的一部分。
:::

一个*六线组*是$S$上六条两两异面的直线组成的集合。直线$a_1, \dots, a_6$是一个例子，$b_1, \dots, b_6$是另一个例子。

## 对称性

构型的一个*对称*，是$27$条直线的一个置换，它把相交的直线变为相交的直线，把异面的直线变为异面的直线。数$1, \dots, 6$的一个置换给出一个对称。一个不那么直观的对称会混合三种直线。对于类$v = (d; m_1, \dots, m_6)$，设$t = d - m_1 - m_2 - m_3$，并设
$$ s(v) = (d + t; \, m_1 + t, \, m_2 + t, \, m_3 + t, \, m_4, \, m_5, \, m_6) . $$ {#eq:cubs-reflection}

::: theorem thm:cubs-group (27条直线的对称性) {lean="none: this library has only part 1 and a case of the uniqueness, not the existence and the order of the group"}
1. 映射$s$给出一个对称，它交换六对直线中的各条直线，
$$ a_1, c_{23} \qquad a_2, c_{13} \qquad a_3, c_{12} \qquad b_4, c_{56} \qquad b_5, c_{46} \qquad b_6, c_{45} $$ {#eq:cubs-exchange}
并固定了其他$15$条线。
2. 对于两两有序的六线组，恰有一个对称把第一个按顺序送到第二个。
3. 对称群有$51840$个元素。共有$72$个六线组。
:::

::: proof
*第一部分。* 设$r = (1; 1, 1, 1, 0, 0, 0)$。则$r \cdot r = 1 - 3 = -2$和$s(v) = v + (v \cdot r) \, r$。所以
$$ s(v) \cdot s(v') = v \cdot v' + 2(v \cdot r)(v' \cdot r) - 2(v \cdot r)(v' \cdot r) = v \cdot v' . $$
对于@eq:cubs-classes中的类，数$t$对$a_1, a_2, a_3$和$c_{45}, c_{46}, c_{56}$为$1$，对$b_4, b_5, b_6$和$c_{12}, c_{13}, c_{23}$为$-1$。对其余直线，它为$0$。这给出配对@eq:cubs-exchange。所以$s$置换直线并保持乘积不变。

*第二部分，至多一个对称性。* 只需证明：固定$a_1, \dots, a_6$的对称性必为恒等变换。由@prop:cubs-meeting可知，满足以下条件的直线只有一条，即$b_j$：它与所有$a_i$相交（其中$i \ne j$），但不与$a_j$相交。满足以下条件的直线也只有一条，即$c_{ij}$：它与$a_i$和$a_j$相交，但不与任何其他直线$a_k$相交。因此，该对称性也固定这些直线。

*第二部分，至少一个对称性。* 设$N$是由$s$和数字的置换生成的群。我们证明$N$把每个有序六元组送到$(a_6, a_5, a_4, a_3, a_2, a_1)$。我们一条线一条线地移动。每一步中，我们使用$N$中保持前面各行不变的元素。

- 数字的排列将所有$a_i$、所有$b_i$和所有$c_{ij}$连接起来。映射$s$将三种类型联系在一起。因此，所有$27$条线都可以映射到$a_6$。
- *第二行。* 与$a_6$相斜交的$16$条线是$a_1, \dots, a_5$，接着是$b_6$，以及满足$i, j \le 5$的十个$c_{ij}$。$1, \dots, 5$和$s$的置换固定$a_6$。它们把这些线联系在一起，因为$s$交换$a_1$与$c_{23}$，并交换$b_6$与$c_{45}$。
- *第三行。* 与$a_6$和$a_5$都斜交的$10$条线是$a_1, \dots, a_4$，以及满足$i, j \le 4$的六个$c_{ij}$。$1, \dots, 4$和$s$的置换把它们联系在一起。
- *第四行。* 与$a_6$、$a_5$和$a_4$都斜交的$6$条线是$a_1, a_2, a_3, c_{12}, c_{13}, c_{23}$。$1, 2, 3$和$s$的置换把它们联系在一起。
- *最后两行。* 与$a_6, \dots, a_3$斜交的直线是$a_1$、$a_2$和$c_{12}$，其中$c_{12}$与另外两条相交。因此最后两行是$a_1$和$a_2$，按$2$种次序之一排列。交换$1$和$2$可以把这两种次序联系起来。

*第三部分。* 每一步中的选择数都不依赖于之前选过的直线，因为$N$把所有选择联系在一起。所以有序六元组的个数是
$$ 27 \cdot 16 \cdot 10 \cdot 6 \cdot 2 = 51840 . $$ {#eq:cubs-order}
由第2部分，这就是对称的个数。每个六元组有$6! = 720$种次序，且$51840/720 = 72$。
:::

由证明可知，数字的置换和$s$生成整个群。在A9中，这个群再次出现，是根系$E_6$的Weyl群。映射$s$有几何意义：它来自@prop:mrat-cremona的二次映射，其中涉及点$p_1, p_2, p_3$。

每个有序六元组也来自几何：它由某条合适的映射的直线$a_1, \dots, a_6$组成，如@thm:cubs-six-points（在@exr:cubs-monodromy的第1部分中）。因此，每个六元组都有一个态射$S \to \mathbb{P}^2$，它把该六元组的直线收缩。

## 双六

由定理的第2部分，对六元组$a_1, \dots, a_6$成立的事，对每个六元组都成立。对每个$j$，恰好有一条直线$b_j$，它与所有满足$i \ne j$的$a_i$相交，但不与$a_j$相交。直线$b_1, \dots, b_6$又构成一个六元组，用同样的规则可以从它们回到$a_1, \dots, a_6$。

::: definition def:cubs-double-six (双六)
**双六**是六元组$\{l_1, \dots, l_6\}$、$\{l_1', \dots, l_6'\}$组成的一对，使得$l_i$与$l_j'$相交，当且仅当满足$i \ne j$。
:::

::: lean def:cubs-double-six
:::

每个六元组恰好属于一个双六。因此共有$72/2 = 36$个双六（@fig:cubs-double-six）。

::: figure fig:cubs-double-six {fig=g7-cubs-double-six width=0.9}
一个双六是两行、每行六条直线。上行每条直线都与下行中不在它正下方的五条直线相交。
:::

::: example ex:cubs-double-six (第二个双六)
对称$s$把由$a_i$和$b_i$组成的双六送到下列各行
$$ \begin{array}{cccccc} c_{23} & c_{13} & c_{12} & a_4 & a_5 & a_6 \\ b_1 & b_2 & b_3 & c_{56} & c_{46} & c_{45} \end{array} $$ {#eq:cubs-second-six}
例如，$c_{23}$经过$b_2$、$b_3$，以及三条直线$c_{56}$、$c_{46}$、$c_{45}$，但不经过$b_1$。
:::

::: check chk:cubs-configuration
1. 找出所有与$a_1$和$a_2$都相交的直线。
2. 直线$c_{12}$与$c_{34}$相交。在它们所在的平面中，哪条直线是第三条？
3. 有多少个对称操作能保持直线$a_6$不变？
:::
