---
title: 柯尼希定理
---

## 二分图中的匹配与覆盖

在@sec:matchings-covers中我们看到，对每一张图都有$\nu(G) \le \beta(G)$，而奇圈的两个数值不同。对二部图来说，它们相等。柯尼希在1931年[@konig1931]证明了这一点，埃盖尔瓦里同年给出了带权重的形式[@egervary1931]。

::: theorem thm:konig (柯尼希定理)
在二部图 $G$ 中，最大匹配的大小等于最小顶点覆盖的大小：$\nu(G) = \beta(G)$。
:::

::: lean thm:konig
:::

@fig:konig-cover展示了图@fig:matching的这两种对象。下面的证明从@thm:hall推出该定理。设$X$和$Y$是$G$的两边，并设
$$ d = \max_{S \subseteq X} \bigl( \lvert S \rvert - \lvert N(S) \rvert \bigr) , $$
一个集合的最大[亏缺]{.idx}。空集的亏缺是$0$，所以$d \ge 0$；霍尔条件恰好说的是$d = 0$。

::: figure fig:konig-cover {fig=d1-konig-cover width=0.75}
左：图@fig:matching中一个含四条边的匹配。右：顶点覆盖$\{x_1, x_3, y_1, y_3\}$，含四个顶点。由@prop:match-weak-duality，两者各自证明了另一个是最优的。
:::

::: proof
首先我们找出一个含$\lvert X \rvert - d$个顶点的顶点覆盖。设$S_0 \subseteq X$是一个满足$\lvert S_0 \rvert - \lvert N(S_0) \rvert = d$的集合，并设$C = (X \setminus S_0) \cup N(S_0)$。若边$xy$满足$x \in S_0$，则$y \in N(S_0)$；若一条边满足$x \notin S_0$，则$x \in C$。因此$C$是顶点覆盖，且$\lvert C \rvert = \lvert X \rvert - \lvert S_0 \rvert + \lvert N(S_0) \rvert = \lvert X \rvert - d$。

接下来我们找出一个含$\lvert X \rvert - d$条边的匹配。向$Y$添加$d$个新顶点，使每个新顶点都与$X$的所有顶点相邻，并把新图记作$G'$。由$d$的选取，任一非空集合$S \subseteq X$在$G'$中有$\lvert N(S) \rvert + d \ge \lvert S \rvert$个邻居。因此由@thm:hall，$G'$有一个覆盖$X$的匹配。它的边至多有$d$条以新顶点为端点。其余的边至少有$\lvert X \rvert - d$条，构成$G$的一个匹配。

所以 $\beta(G) \le \lvert X \rvert - d \le \nu(G)$。结合 $\nu(G) \le \beta(G)$ 中的 @prop:match-weak-duality，这三个数都相等。
:::

该证明给出了最大匹配大小的公式，也就是霍尔定理的[亏缺形式]{.idx}：
$$ \nu(G) = \lvert X \rvert - \max_{S \subseteq X} \bigl( \lvert S \rvert - \lvert N(S) \rvert \bigr) . $$ {#eq:match-defect}
在@fig:hall-violator中，集合$S = \{x_2, x_4, x_5\}$的亏缺是$3 - 2 = 1$，所以$\nu(G) = 5 - 1 = 4$，而证明得到的覆盖是$(X \setminus S) \cup N(S) = \{x_1, x_3, y_1, y_3\}$，即@fig:konig-cover的覆盖。

## 表格中的线条

柯尼希针对由0和1组成的表陈述了该定理。把二部图写成一个表：每行对应$X$中的一个顶点，每列对应$Y$中的一个顶点；当$xy$是一条边时，在单元格$(x, y)$中填1。匹配是一组1，其中任意两个都不在同一行或同一列。顶点覆盖是一组行和列，称为线，它们合起来包含所有的1。

::: example ex:match-lines (1与线)
图@fig:matching给出下面的表
$$ \begin{bmatrix} 1 & 1 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 0 & 1 & 1 \\ 1 & 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 \end{bmatrix} . $$
单元格$(1, 2)$、$(2, 3)$、$(3, 4)$和$(4, 1)$中的1位于不同的行和列。第1行和第3行，以及第1列和第3列包含所有的1。由@thm:konig，不可能有五个1分别位于不同的行和列，因为四条线就够了。
:::

该定理说：任意两个都不在同一条线上的1的最大个数，等于包含所有1的最少线条数。这是许多"最大装填数等于最小覆盖数"的定理中的第一个。另一个是后面卷中关于网络中流与割的定理。

::: pitfall pit:match-konig-bipartite (柯尼希需要二部图)
在三角形$K_3$中，匹配仅包含一条边，但顶点覆盖需要两个顶点。上述证明失败，因为三角形没有边$X$和$Y$。对于非二部图，@sec:tutte-theorem给出了不同的条件。
:::

::: check chk:match-konig
1. 求$\nu(K_{m,n})$以及一个大小相同的顶点覆盖。
2. 求路径 $P_6$ 的一个最大匹配和一个最小顶点覆盖。
3. 立方图$Q_3$是二部图且是3-正则的。求$\nu(Q_3)$和$\beta(Q_3)$。
:::
