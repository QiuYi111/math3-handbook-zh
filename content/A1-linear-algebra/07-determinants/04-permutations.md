---
title: 用排列表示的公式
---

消元法能计算行列式，但它依赖选择：交换哪些行、用哪些主元。要证明三条规则总有解，我们需要一个不含选择的公式。我们通过把每一行按标准基向量展开来找到它，就像@eq:det-two中的$2 \times 2$情形一样。展开时要考虑把$n$个数排成顺序的所有方式。

## 排列及其符号

$\{1, 2, \dots, n\}$的一个[排列]{.idx}$\sigma$是一个列表$\sigma(1), \sigma(2), \dots, \sigma(n)$，其中每个数$1, \dots, n$恰好出现一次。共有$n!$个排列：$\sigma(1)$有$n$种选法，$\sigma(2)$有$n - 1$种选法，依此类推。列表$1, 2, \dots, n$是[恒等排列]{.idx}。排列也可以看作从$\{1, \dots, n\}$到自身的函数，其中每个值恰好出现一次；第3章中行依次为$\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}$的排列矩阵就对应这个排列。

$\sigma$的一个[逆序]{.idx}是一对位置$i < j$，满足$\sigma(i) > \sigma(j)$：较大的数排在较小的数前面。列表$3, 1, 2$有两个逆序：$3 > 1$和$3 > 2$。列表$3, 2, 1$有三个逆序。

::: definition def:permutation-sign (排列的符号)
设$N(\sigma)$为排列$\sigma$的逆序数。$\sigma$的**符号**是
$$ \operatorname{sgn} \sigma = (-1)^{N(\sigma)} . $$
排列若其符号为$1$则称为偶排列，若其符号为$-1$则称为奇排列。
:::

恒等排列没有逆序，是偶排列。把排列画成$n$条弦：弦从上行中的数$1, \dots, n$连到下行中的位置$\sigma(1), \dots, \sigma(n)$。两条弦交叉，当且仅当它们对应的两个数构成逆序。所以符号表明交叉次数的奇偶，正如@fig:permutation-sign对$n = 3$所示。

::: figure fig:permutation-sign {fig=a1-permutation-sign width=1.0}
$1, 2, 3$的六个排列用弦表示。从上行$i$出发的弦在下行终止于$\sigma(i)$，每个交叉都是一个逆序。有0个或2个交叉的三个排列是偶排列，符号为$+1$；有1个或3个交叉的三个排列是奇排列，符号为$-1$。
:::

::: lemma lem:sign-exchange (交换两个元素会改变符号)
如果列表$\sigma(1), \dots, \sigma(n)$中的两个元素互换位置，排列的符号就会改变。
:::

::: proof
设这两个元素现在位于相邻的位置$i$和$i + 1$。这两个位置构成的那一对，在交换前是逆序，当且仅当交换后不是逆序。其他所有元素对都保持原来的先后顺序。因此$N(\sigma)$改变1，符号也随之改变。

设各元素现在位于位置$i < j$，并设$k = j - i$。把位置$i$的元素向右移，依次越过相邻元素，共交换$k$次相邻元素。它落到位置$j$，而原来在位置$j$的元素现在位于位置$j - 1$。再把那个元素向左移，交换$k - 1$次相邻元素，到达位置$i$。其余元素都回到原位。一共交换了$2k - 1$次相邻元素，是奇数，所以符号改变了奇数次。
:::

所以，无论用哪种交换方式把列表$\sigma(1), \dots, \sigma(n)$排成$1, \dots, n$，当$\sigma$为偶数时，交换次数都是偶数；当$\sigma$为奇数时，交换次数都是奇数。

## 公式

::: theorem thm:det-formula (用排列表示的公式)
一个$n \times n$阶矩阵$A$的行列式是
$$ \det A = \sum_{\sigma} \operatorname{sgn} \sigma \; a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)} , $$ {#eq:det-formula}
其中求和遍历$\{1, \dots, n\}$的全部$n!$个排列$\sigma$。这个函数满足@def:determinant的三条规则。
:::

::: proof
首先设$D$为任意一个行列式函数。矩阵$A$的第$i$行是$a_{i1}\mathbf{e}_1 + \dots + a_{in}\mathbf{e}_n$。按规则1，逐行把$D(A)$展开。每一项在每一行$i$中选取一列$f(i)$：
$$ D(A) = \sum_{f} a_{1f(1)} \cdots a_{nf(n)}\, D(\mathbf{e}_{f(1)}, \dots, \mathbf{e}_{f(n)}) , $$
其中$f$遍历所有$n^n$个列号列表。如果$f$中有两个元素相等，矩阵就有两行相同，由规则2，其值为0。所以只剩下排列$\sigma$。把各行依次排成$\sigma$的顺序，就能通过行交换把行依次为$\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}$的矩阵变为$I$。每次交换都会改变$D$的符号（@prop:axiom-consequences），并且由@lem:sign-exchange，当且仅当$\sigma$为偶数时，交换次数为偶数。所以$D(\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}) = \operatorname{sgn} \sigma \cdot D(I) = \operatorname{sgn} \sigma$。因此$D$满足@eq:det-formula，这也再次证明了行列式函数最多只有一个。

现在检验@eq:det-formula右端满足的这三条规则。规则1：每一项从第$i$行恰好取一个因子，所以每一项以及总和都关于第$i$行是线性的。规则3：当$A = I$时，一项非零仅当对每个$i$都有$\sigma(i) = i$，而恒等矩阵给出$1$。规则2：设$A$的第$i$行和第$k$行相同，其中$i \neq k$。把每个排列$\sigma$与交换了$\sigma(i)$和$\sigma(k)$的排列$\sigma'$配对。由@lem:sign-exchange，$\operatorname{sgn} \sigma' = -\operatorname{sgn} \sigma$。这两个乘积相等，因为当第$i$行和第$k$行相同时有$a_{i\sigma(k)} a_{k\sigma(i)} = a_{k\sigma(k)} a_{i\sigma(i)}$。所以各项两两抵消，总和为0。
:::

::: lean thm:det-formula
:::

书中把@eq:det-formula称为[莱布尼茨公式]{.idx}，注释里介绍了它的历史。每一项从每一行、每一列各取一个元素，就像棋盘上互不攻击的车。对于$n = 2$，排列是$1, 2$（偶）和$2, 1$（奇），得到$a_{11}a_{22} - a_{12}a_{21}$。对于$n = 3$，六个排列给出六项：
$$ \det A = a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32} - a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31} . $$ {#eq:det-three}
带加号的三项属于$1,2,3$、$2,3,1$和$3,1,2$；带减号的三项属于$1,3,2$、$2,1,3$和$3,2,1$。各行依次为$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$时，这就是@prop:triple-product的六项公式。所以
$$ \det \begin{bmatrix} \mathbf{u} \\ \mathbf{v} \\ \mathbf{w} \end{bmatrix} = \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) , $$ {#eq:det-triple}
正如第一章所预告的。

对于$n = 4$有24项，对于$n = 10$有$3\,628\,800$项。这个公式用于证明，而不是用于计算。

## 行与列

::: proposition prop:det-transpose (转置)
对每个方阵$A$，都有$\det A^{\mathsf T} = \det A$。
:::

::: proof
@eq:det-formula中对应于$A^{\mathsf T}$、【指标为$\sigma$】的项是$\operatorname{sgn} \sigma \; a_{\sigma(1)1} \cdots a_{\sigma(n)n}$。把它的因子按行号的顺序排列。来自第$i$行的因子是$a_{i\tau(i)}$，其中$\tau$是[逆排列]{.idx}：当$\sigma(j) = i$时，$\tau(i) = j$。所以该项是$\operatorname{sgn} \sigma \; a_{1\tau(1)} \cdots a_{n\tau(n)}$。一对位置$j < l$是$\sigma$的逆序，当且仅当对应的一对数值$\sigma(l) < \sigma(j)$是$\tau$的逆序。所以$\sigma$和$\tau$有相同的逆序数，因而符号也相同。当$\sigma$遍历所有排列时，$\tau$也遍历所有排列。$A^{\mathsf T}$的和等于$A$的和。
:::

所以，关于行的每条陈述对列也成立。行列式对每一列都是线性的，当两列相同或某一列为零时等于0。交换两列会改变符号，把一列的倍数加到另一列上则不会改变行列式。@sec:volume中由行或列构成的边所围成的面积相同。面积与取行还是列作边无关。

::: pitfall pit:sarrus
对于$3 \times 3$矩阵，有一个关于@eq:det-three的图像。把前两列复制到右边，沿向右下的三条对角线把乘积相加，再减去向右上的三条对角线的乘积。这个图像不能推广。对于$n = 4$矩阵，它给出8个乘积，而不是公式中的24个。
:::

::: check chk:permutations
1. 通过数逆序数求排列$2, 4, 1, 3$的符号。
2. @eq:det-formula的哪一项包含$a_{13}$、$a_{21}$和$a_{32}$，它的符号是什么？
3. 使用@eq:det-three计算$\det \begin{bmatrix} 1 & 0 & 2 \\ 3 & 1 & 0 \\ 0 & 2 & 1 \end{bmatrix}$。
:::
