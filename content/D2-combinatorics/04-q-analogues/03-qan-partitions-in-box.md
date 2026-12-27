---
title: 盒子中的分拆
---

D1 第3章把$W(n, k)$中的词画成格路，D1 第7章把分拆画成 Ferrers 图。本节把这两幅图结合起来。一个词的逆序变成 Ferrers 图中的格子，而高斯二项式系数计算能放进一个矩形里的分拆的数量。

## 词、路径和图

从左到右读一个词$u \in W(n, k)$，并画出从$(0, 0)$出发的一条[格路]{.idx}：1 表示向右走一步 E，0 表示向上走一步 N。路径的终点是$(k, n - k)$。路径始终在顶点为$(0, 0)$和$(k, n - k)$的矩形内。这个矩形有$n - k$行、$k$列单位格子。我们称这个矩形为盒子。

路径把盒子分成两部分。看路径上方的格子。在第$j$步 E 所在的列中，路径上方的格子都在这一步的高度之上，而高度是这一步的 1 之前的 0 的个数。所以，这一列中路径上方的格子数，等于这个 1 后面的 0 的个数。于是，路径上方的格子总数，就是“1 在前、0 在后”的数对个数：
$$ \#\{\text{cells above the path of } u\} = \operatorname{inv}(u) . $$ {#eq:qan-area}
@fig:qan-box-paths展示了带有9个逆序的单词$u = 010011010$及其路径上方的9个格子。

::: figure fig:qan-box-paths {fig=d2-qan-box-paths width=1.0}
(a) 词$u = 010011010$作为盒子中的一条路径，盒子有 5 行 4 列。路径上方的 9 个格子涂了色；从上往下数，这些格子所在的行分别有$4, 3, 1, 1$个格子。(b) 到角点的路径，按最后一步排序，最后一步涂了色。最后一步是 E，就剩下一个少一列的盒子里的路径。最后一步是 N，就把整个顶行放在路径上方，这给出了@eq:qan-pascal-1中的因子$q^k$。
:::

从上方路径的行开始，由上到下逐行读取单元格。高度较高的方框行位于路径之上更多的部分，因此位于路径之上的单元格行从底部到顶部逐渐增加。每一行都从方框的左边缘开始。因此，这些单元格构成了一个分区$\lambda$的Ferrers图，位于左上角，最长的行在最上方。该分区最多有$n - k$个部分，每个对应一行，且每个部分的长度不超过$k$，即方框的宽度。我们说$\lambda$[能放入方框]{.idx}$a \times b$，当它至多有$a$个部分，且每个部分的长度不超过$b$。

反过来，一个能放进方框$(n - k) \times k$中的划分$\lambda$，其图示沿右下边缘有一条从$(0, 0)$到$(k, n - k)$的唯一路径。因此，方框内的单词、路径和划分是同一个家族的三种表现形式。

::: theorem thm:qan-partitions-in-box (盒子中的分拆) {lean="none: needs the bijection of partitions in a box with words; long"}
对整数$a, b \ge 0$，
$$ \sum_{\lambda \text{ fits in the box } a \times b} q^{|\lambda|} = \binom{a + b}{a}_q , $$ {#eq:qan-box}
其中$|\lambda|$是$\lambda$各部分之和。所以$\binom{a + b}{a}_q$中$q^m$的系数，就是把$m$分成最多$a$个部分、每部分都不超过$b$的分拆的数量。
:::

::: proof
取$n = a + b$和$k = b$。把词对应到路径上方分拆的映射，是从$W(n, k)$到能放进盒子$a \times b$的分拆的双射。由@eq:qan-area可知，它把$\operatorname{inv}(u)$对应到$|\lambda|$。所以@eq:qan-box的左边等于@eq:qan-words的左边，也就是$\binom{a + b}{b}_q = \binom{a + b}{a}_q$。
:::

盒子的对称性又给出了@prop:qan-symmetry的对称性。分拆的共轭变换@def:conjugate-partition把分拆的图关于对角线作反射，并把盒子$a \times b$变成盒子$b \times a$。把分拆的图在盒子中的补集旋转半圈，就得到盒子里另一个分拆的图，它有$ab - |\lambda|$个格子。

## 最后一步以及盒子的大小

@thm:qan-pascal的证明按词的最后一个字母给词分组。在盒子里，最后一个字母是路径的最后一步，如图@fig:qan-box-paths(b) 所示。最后一步是 E，表示最后一列在路径上方没有格子，所以$\lambda$能放进一个少一列的盒子。最后一步是 N，表示顶行是满的，所以$\lambda$的第一部分等于$k$。去掉这一行后，剩下的部分是一个盒子中的分拆，而且盒子少一行。

设盒子的宽度$b$增大。一个$m$的分拆，只要最多有$a$个部分，那么当$b \ge m$时，它就能放进盒子$a \times b$。所以，对每个$m$，当$b \ge m$时，$\binom{a + b}{a}_q$中$q^m$的系数等于把$m$分成最多$a$个部分的分拆的数量。由共轭可知，这也等于把$m$分成的各部分都不超过$a$的分拆的数量，D1 用乘积@eq:gf-partitions-at-most计算了这些数量。这就证明了下一个推论。

::: corollary cor:qan-box-limit (去掉右侧的盒子) {lean="none: rests on thm:qan-partitions-in-box"}
对每个$a \ge 0$，作为$q$的形式幂级数，
$$ \lim_{b \to \infty} \binom{a + b}{a}_q = \sum_{\lambda \text{ has at most } a \text{ parts}} q^{|\lambda|} = \frac{1}{(1 - q)(1 - q^2) \cdots (1 - q^a)} . $$ {#eq:qan-box-limit}
这个极限的意思是：对每个$m$，$q^m$的系数在所有$b \ge m$时都相同。
:::

## q-Vandermonde恒等式

范德蒙恒等式（@thm:vandermonde）从含有$m + n$个元素的集合中选出$k$个元素，方法是：从前面$m$个元素中选$j$个，再从后面$n$个元素中选$k - j$个。它的$q$-模拟在单词的第$m$个字母后面把它切开。

::: theorem thm:qan-q-vandermonde (q-Vandermonde恒等式)
对于整数 $m, n, k \ge 0$，
$$ \binom{m + n}{k}_q = \sum_{j} q^{j (n - k + j)} \binom{m}{j}_q \binom{n}{k - j}_q . $$ {#eq:qan-q-vandermonde}
求和是对所有满足$0 \le j \le m$和$0 \le k - j \le n$的$j$进行的。
:::

::: proof
设$u \in W(m + n, k)$，把它分成第一部分$u'$和第二部分$u''$，长度分别是$m$和$n$。如果$u'$中有$j$个 1，那么$u' \in W(m, j)$且$u'' \in W(n, k - j)$，每一对这样的词都对应一个$u$。$u$的一个逆序是一对“1 在前、0 在后”的数对。这两个字母要么都在$u'$中，要么都在$u''$中，要么 1 在$u'$中而 0 在$u''$中。$u'$中有$j$个 1，$u''$中有$n - (k - j)$个 0，所以
$$ \operatorname{inv}(u) = \operatorname{inv}(u') + \operatorname{inv}(u'') + j (n - k + j) . $$
把$q^{\operatorname{inv}(u)}$对具有给定$j$的词求和。由@thm:qan-inversions-of-words，这给出了@eq:qan-q-vandermonde右边的项$j$。再对$j$把各项相加。
:::

::: lean thm:qan-q-vandermonde
:::

在盒子里，切线是一条斜线。路径$u$走$m$步后，在点$(j, m - j)$穿过直线$x + y = m$。图@fig:qan-q-vandermonde显示了路径上方格子的三部分。路径第一部分上方的格子，构成一个盒子$(m - j) \times j$中的分拆，第二部分上方的格子，构成一个盒子$(n - k + j) \times (k - j)$中的分拆。两部分之间是一个$j$列、$n - k + j$行的矩形，这些格子都在路径上方。它的$j (n - k + j)$个格子给出了$q$的幂。

::: figure fig:qan-q-vandermonde {fig=d2-qan-q-vandermonde width=0.6}
词$01001010$，其中$m = n = 4$，$k = 3$。路径在$(1, 3)$处穿过虚线$x + y = 4$，所以$j = 1$。暗色矩形有$1 \times 2$个格子，无论哪种情况都在路径上方。路径两部分上方的浅色格子数分别是$\operatorname{inv}(0100) = 2$和$\operatorname{inv}(1010) = 3$。
:::

当$q = 1$时，@eq:qan-q-vandermonde变成范德蒙恒等式。$q$的幂取决于两部分的顺序。如果把词分成一个长度为$m$的后段和一个长度为$n$的前段，就会得到同样的和，只是用$q^{(m - j)(k - j)}$代替了$q^{j (n - k + j)}$（@exr:qan-vandermonde-proof）。

::: check chk:qan-partitions-in-box
1. 画出词$1100101$的路径，并找出它上方的分拆。检查这个分拆的大小是否等于逆序数。
2. 列出能放入框$2 \times 3$中的划分，并与$\binom{5}{2}_q$进行比较。
3. 对$m = n = 2$和$k = 2$检验@eq:qan-q-vandermonde。
:::
