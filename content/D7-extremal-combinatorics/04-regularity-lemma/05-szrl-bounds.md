---
title: 有多少部分？
---

## 二的幂塔

在证明的一步中，$k$个部分可以变成$k \, 2^{k+1}$个部分，所以每步都是指数增长。为了写出结果，我们使用*幂塔函数*，它由$t(0) = 1$和$t(j + 1) = 2^{t(j)}$定义，其中$j \ge 0$为任意整数。它的前几个值是$1, 2, 4, 16, 65536$，而$t(5) = 2^{65536}$有19729位数字。

::: proposition prop:szrl-tower (证明中的界)
设$0 < \varepsilon \le 1$。每个至少有一个顶点的图都有一个至多分成$t(\lfloor \varepsilon^{-5} \rfloor + 2)$个部分的$\varepsilon$-正则划分，其中$t$是幂塔函数。
:::

::: proof
@thm:szrl-regularity在$m_0 = 1$情形下的证明给出界$k_S$，其中$S = \lfloor \varepsilon^{-5} \rfloor$、$k_0 = 1$和$k_{s+1} = k_s \, 2^{k_s + 1}$。我们用归纳法证明$2 k_s + 2 \le t(s + 2)$。当$s = 0$时，两边都等于4。设$k = k_s$，并假设命题对$s$成立。由于$k \le 2^{k-1}$，有$k_{s+1} \le 2^{2k}$。于是$2 k_{s+1} + 2 \le 2^{2k + 2} \le 2^{t(s+2)} = t(s + 3)$。所以$k_S \le t(S + 2)$。
:::

::: example ex:szrl-tower (二分之一对应的数)
设$\varepsilon = \frac{1}{2}$。则$\varepsilon^{-5} = 32$，所以至多有32步。部分数的界依次从$k_0 = 1$、$k_1 = 4$、$k_2 = 4 \cdot 2^5 = 128$和$k_3 = 128 \cdot 2^{129} = 2^{136}$开始。数$k_3$有41位数字，而$k_4 = 2^{136} \cdot 2^{k_3 + 1}$的位数本身就是一个有41位数字的数。经过32步后，该界是一个约由32个2组成的幂塔；这只是粗略描述，允许密度有$\frac{1}{2}$的误差。
:::

对于顶点数少于$M$的图，该定理没有给出任何结论，因为单顶点划分是正则的。所以该引理是关于大图极限行为的定理。诸如“每个有$o(n^3)$个三角形的图在删除$o(n^2)$条边后变成无三角形图”这样的命题可由它推出，而且这些命题不依赖于$M$的大小。

这座塔不是证明中的缺陷。

::: remark rem:szrl-lower-bounds (需要一座塔)
我们不给出这些结果的证明。W. T. Gowers 对每个小的$\varepsilon$构造了一个图，使得每个$\varepsilon$-正则的均衡划分至少有$t(h)$个部分，其中$h$至少是$\frac{1}{\varepsilon}$的某个幂的常数倍 [@gowers1997]。J. Fox 和 L. M. Lovász 确定了该引理某个版本中高度的阶$\varepsilon^{-2}$[@foxlovasz2017]。本书中没有证明用到这些结果。
:::

## 半图

我们能否把划分选得足够好，使所有对都是规则的？下面的图表明不能。

::: definition def:szrl-half-graph (半图)
设 $n \ge 1$。**半图** $H_n$是具有 $2n$个顶点 $a_1, \dots, a_n$ 和 $b_1, \dots, b_n$ 的二部图，其中 $a_i$ 与 $b_j$ 相邻当且仅当 $i \le j$。
:::

@fig:szrl-half-graph展示了对$(A, B)$的矩阵，其中$A = \{a_1, \dots, a_n\}$和$B = \{b_1, \dots, b_n\}$。它是一个黑三角形。

::: figure fig:szrl-half-graph {fig=d7-szrl-half-graph width=0.9}
半图中对$(A, B)$的矩阵，其中$n = 24$。行从上到下是$a_1, \dots, a_{24}$，列从左到右是$b_1, \dots, b_{24}$。（a）300条边。（b）两边各分成6个区间，每个区间有4个顶点。对角线外的30个块密度为0或1。对角线上的6个块密度为$\frac{5}{8}$，当$\varepsilon \le \frac{1}{2}$时不是$\varepsilon$-正则的。
:::

::: example ex:szrl-half-graph (八个和八个顶点)
设 $n = 8$。顶点 $a_i$ 有 $9 - i$ 个邻点 $b_i, \dots, b_8$。因此共有 $8 + 7 + \dots + 1 = 36$ 条边，且 $d(A, B) = \frac{36}{64} = \frac{9}{16}$。现在将 $A$ 分成 $A_1 = \{a_1, \dots, a_4\}$ 和 $A_2 = \{a_5, \dots, a_8\}$，并将 $B$ 以相同方式处理。对于 $i \le 4 < j$ 恒有 $i \le j$，所以 $d(A_1, B_2) = 1$ 且 $d(A_2, B_1) = 0$。对角线上每块有 $4 + 3 + 2 + 1 = 10$ 条边，因此 $d(A_1, B_1) = d(A_2, B_2) = \frac{10}{16} = \frac{5}{8}$。四个密度的平均值为 $\frac{1}{4} \left( 1 + 0 + \frac{5}{8} + \frac{5}{8} \right) = \frac{9}{16}$，正如所必需的那样。

兰兰和本这一对是$(A_2, B_1)$的见证，说明$(A, B)$不是$\frac{1}{2}$-正则的，因为$\left\lvert 0 - \frac{9}{16} \right\rvert > \frac{1}{2}$。块$(A_1, B_1)$和$(A_2, B_2)$在较小尺度上显示出同样的情形。
:::

::: proposition prop:szrl-half-graph (不规则配对无法避免)
设$0 < \varepsilon < \frac{1}{8}$，设$k \ge 1$，且设$n \ge \frac{2k}{1 - 8 \varepsilon}$。那么对于半图$H_n$的顶点集的任意一个至多分为$k$个部分的划分，都存在一个有序的两部分，可能为同一个部分两次，它不是$\varepsilon$-正则的。
:::

::: proof
计划：我们寻找一个数 $x$，它将部分 $P$ 的 $a$-顶点和部分 $Q$ 的 $b$-顶点分开，其中许多点应位于切割的两侧。然后 $(P, Q)$ 包含一个黑块和一个白块，且这两个块都很大。

对于一个部分 $P$，设 $I_P$ 为所有满足 $a_x \in P$ 的 $x$ 的集合，使得 $P$ 包含至少 $\varepsilon \lvert P \rvert$ 个顶点 $a_i$ 满足 $i \le x$，以及至少 $\varepsilon \lvert P \rvert$ 个顶点 $a_i$ 满足 $i > x$。按递增顺序列出数字 $x$ 与 $a_x \in P$。前一个条件对其中少于 $\varepsilon \lvert P \rvert$ 个数成立，后一个条件对其中少于 $\varepsilon \lvert P \rvert + 1$ 个数成立，最后几个。不同部分的集合 $I_P$ 互不相交。各部分共有 $2n$ 个顶点，因此所有 $I_P$ 的并集 $I$ 包含超过 $n - 2 \varepsilon \cdot 2n - k$ 个元素。

同样地，设$J_Q$为所有$x$的集合，其中$b_x \in Q$满足$Q$包含至少$\varepsilon \lvert Q \rvert$个顶点$b_j$具有$j \ge x$，且包含至少$\varepsilon \lvert Q \rvert$个顶点$b_j$具有$j < x$。所有$J_Q$的并集$J$也含有超过$n - 4 \varepsilon n - k$个元素。现在$\lvert I \rvert + \lvert J \rvert > 2n - 8 \varepsilon n - 2k = n + \big( (1 - 8 \varepsilon) n - 2k \big) \ge n$。这两个集合都是$\{1, \dots, n\}$的子集，因此有公共元素$x$。设$x \in I_P$和$x \in J_Q$。考虑这些集合
$$ X = \{ a_i \in P : i \le x \}, \quad Y = \{ b_j \in Q : j \ge x \}, \quad X' = \{ a_i \in P : i > x \}, \quad Y' = \{ b_j \in Q : j < x \} . $$
对于$a_i \in X$和$b_j \in Y$，我们有$i \le x \le j$，所以$d(X, Y) = 1$。对于$a_i \in X'$和$b_j \in Y'$，我们有$i > x > j$，所以$d(X', Y') = 0$。这两个数中有一个与$d(P, Q)$的差至少为$\frac{1}{2} > \varepsilon$。由于$\lvert X \rvert, \lvert X' \rvert \ge \varepsilon \lvert P \rvert$和$\lvert Y \rvert, \lvert Y' \rvert \ge \varepsilon \lvert Q \rvert$，数对$(P, Q)$不是$\varepsilon$-正则的。
:::

@def:szrl-regular-partition中的例外是必要的。证明表明更多内容：对于小的$\varepsilon$和大的$n$，大多数数$x$会生成不规则对。由@exr:szrl-half-graph-count可知，至少存在一个与$k$成正比的不规则对，且某些划分至多包含$k$个这样的不规则对。

::: pitfall pit:szrl-all-pairs (所有配对或几乎所有的配对)
不要写“将$G$分成若干部分，使得所有配对都是规则的”。一个正确的基于规则性的证明说明不规则配对的情况。通常它删除这些不规则配对的边，并将其计入@prop:szrl-cleaning。
:::

::: check chk:szrl-bounds
1. 计算$k_1, k_2$在@thm:szrl-regularity的证明中对$m_0 = 2$的结果。
2. 求半图$H_n$中每对$n$的密度$(A, B)$。它的极限是多少？
3. 在具有$n = 24$和@fig:szrl-half-graph的12个部分的半图中，对角线上的12个部分有序对的总权重是多少？
:::
