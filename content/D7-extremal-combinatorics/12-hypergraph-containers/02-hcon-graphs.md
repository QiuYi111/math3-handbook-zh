---
title: 图的容器
---

## 克莱特曼与本提出的算法

我们从最简单的情况开始。禁止子集有两个元素，因此它们是图的边$G$，我们考察图$G$的独立集。1982年，D. 克莱特曼与K. 温斯顿发现了一种通过独立集的一个小部分来描述独立集$I$的方法[@kleitmanwinston1982]。

设$V = \{v_1, \dots, v_n\}$为$G$的顶点集合，按固定顺序排列，设$R \ge 0$为一个实数。该算法维持一个*未闭*顶点的集合$A$和一个*已选*顶点的集合$S \subseteq I$。

::: algorithm alg:hcon-graph-container (图中独立集的指纹)
输入：有序集合$V$上的图$G$，上限$R \ge 0$，以及$G$的独立集$I$。

1. 从$A = V$和$S = \emptyset$开始。
2. 如果$\lvert A \rvert \le R$，停止。输出是$S$和$A$。
3. 设$v \in A$为图$G[A]$中度数最大的顶点。若有多个，则按顺序取第一个。
4. 如果$v \in I$，把$v$放入$S$，并从$A$中移除$v$及其所有邻点。如果$v \notin I$，只从$A$中移除$v$。转到步骤2。
:::

第4步每次都至少移除一个顶点，所以算法会停止。我们把它输出的集合记为$S(I)$和$A(I)$。@fig:hcon-graph-algorithm展示了一次运行。

::: figure fig:hcon-graph-algorithm {fig=d7-hcon-graph-algorithm width=1}
在8圈上运行的算法：顶点为$1, \dots, 8$，上限$R = 4$，独立集为$I = \{1, 4, 7\}$（方块）。大的实心方块是被选中的，叉号是被排除的，其余顶点是开放的。左图：问过1之后，回答“是”。中图：问过4之后，回答“是”。此时有两个顶点是开放的，算法停止。右图：容器$\{1, 4\} \cup \{6, 7\}$。
:::

::: lemma lem:hcon-graph-container (图的容器)
设$G$是一个顶点数为$n \ge 1$且顶点顺序固定的图，设$R \ge 0$。

1. 对$G$的每个独立集$I$，都有$S(I) \subseteq I \subseteq S(I) \cup A(I)$，集合$S(I)$和$A(I)$不相交，且$\lvert A(I) \rvert \le R$。
2. 如果$I$和$I'$是独立集，且$S(I) = S(I')$，则$A(I) = A(I')$。
3. 设$0 < \beta \le 1$，设$R > 0$，且设$q \ge 0$为一个整数，满足$n e^{-\beta q} \le R$。假设
$$ e(G[U]) \ge \beta \binom{\lvert U \rvert}{2} \qquad \text{for each } U \subseteq V \text{ with } \lvert U \rvert > R . $$ {#eq:hcon-dense}
那么对$G$的每个独立集$I$，都有$\lvert S(I) \rvert \le q$。
:::

::: proof
*第一部分*。算法只把$I$中的点放入$S$。它从$A$中移除顶点$u$的情形有三种。要么$u$被放入$S$；要么$u$是第3步取到的顶点$v$，且$u \notin I$；要么$u$是某顶点$v \in I$的邻点。在最后一种情形中$u \notin I$，因为$I$是独立集。所以$I$的每个点最后要么在$S$中，要么仍在$A$中。在$S$中的点已不在$A$中，第2步给出了$\lvert A \rvert$的上界。

*第二部分*。集合$I$只在第4步用到，用在问题“$v \in I$吗？”中。若回答“是”，则$v \in S(I)$。若回答“否”，则$v \notin S(I)$，因为$S(I) \subseteq I$。所以第3步中每个顶点$v$得到的回答，就是问题“$v \in S(I)$吗？”的回答。现在设$S(I) = S(I')$，比较两次运行。它们开始时的集合相同。只要集合$A$相同，第3步在两次运行中就会取同一个顶点，因为并列时按固定顺序选。于是回答相同，新的集合$A$也相同。所以两次运行相同，结果也相同。

*第三部分*。假设第3步在集合$A$开始执行。那么$\lvert A \rvert > R$，并且由@eq:hcon-dense，$G[A]$的平均度为
$$ \frac{2 e(G[A])}{\lvert A \rvert} \ge \beta \big( \lvert A \rvert - 1 \big) . $$
所以$v$在$A$中至少有$\beta(\lvert A \rvert - 1)$个邻点。如果$v \in I$，第4步至少移除$1 + \beta(\lvert A \rvert - 1) \ge \beta \lvert A \rvert$个顶点。所以新集合至多有$(1 - \beta)\lvert A \rvert \le e^{-\beta} \lvert A \rvert$个点。回答为$v \notin I$的步骤也会使$A$变小。在$q$次回答“是”之后，有$\lvert A \rvert \le n e^{-\beta q} \le R$，算法停止。因此不会再有回答“是”。
:::

由第二部分，我们可以写出$f(S(I)) = S(I) \cup A(I)$。这个集合由$S(I)$确定，并且包含$I$。它是$I$的容器。在第三部分的情形中，设$I$是有$m$个点的独立集。那么$S(I)$有$s \le q$个点，而$I$的另外$m - s$个点在$A(I)$中。这个集合至多有$R$个点，并且只依赖于$S(I)$。所以$G$中有$m$个点的独立集至多有
$$ \sum_{s=0}^{\min(q, m)} \binom ns \binom{\lfloor R \rfloor}{m - s} . $$ {#eq:hcon-kw-count}

::: example ex:hcon-cycle (8圈的独立集)
设$G$是以$1, 2, \dots, 8$为顶点、按这个顺序排列的圈，并设$R = 4$。$C_8$中超过4个点的集合一定包含两个相邻顶点，所以对某个$\beta > 0$有@eq:hcon-dense。

第一步中所有度数都是2，所以我们先问1。如果$1 \in I$，则移除$1, 2, 8$，顶点$3, \dots, 7$是开放的。第一个有两个开放邻点的顶点是4，依此类推。这些运行一共给出六对。

| $S(I)$ | $A(I)$ | 满足$I$的独立集的个数 |
| --- | --- | --- |
| $\emptyset$ | $\{2, 4, 6, 8\}$ | 16 |
| $\{1\}$ | $\{3, 5, 6, 7\}$ | 10 |
| $\{3\}$ | $\{5, 6, 7, 8\}$ | 8 |
| $\{5\}$ | $\{2, 7, 8\}$ | 6 |
| $\{7\}$ | $\{2, 4\}$ | 4 |
| $\{1, 4\}$ | $\{6, 7\}$ | 3 |

例如，指纹为$\{3\}$的集合是$\{3\}$加上路径$5, 6, 7, 8$的一个独立子集，共有8个这样的子集。总和为47，即$C_8$的所有独立集的个数。因此，有47个集合分布在六个容器中，每个容器至多包含5个元素。
:::

::: pitfall pit:hcon-order (顶点的选择必须由$S$确定)
假设在第3步中，我们优先选择不在$I$中的度数最大的顶点，以保持$S$较小。那么第2部分将不成立。设$G$包含两个顶点1和2且无边，设$R = 1$。对于$I = \{1\}$我们询问顶点2，对于$I = \{2\}$我们询问顶点1，两者的回答都是“否”。两个集合都有相同的指纹$\emptyset$，但第一个情况中的开放顶点是1，第二个情况中的开放顶点是2。
:::

## 不含4圈的图

$[n]$上有多少个不含4圈的图？由@thm:tur-c4可知$\operatorname{ex}(n, C_4) = \big( \frac12 + o(1) \big) n^{3/2}$。一个极值图的子图就给出了至少$2^{(1/2 + o(1)) n^{3/2}}$个这样的图。另一方面，至多有
$$ \sum_{m \le \operatorname{ex}(n, C_4)} \binom{\binom n2}{m} \le 2^{C' n^{3/2} \log n} $$
个这样的图，其中$C'$为常数，因为每个图至多有$\operatorname{ex}(n, C_4)$条边。两个指数相差一个因子$\log n$。克菜特曼和温斯顿发明这个算法，正是为了证明能去掉这个因子的那一定理。

::: theorem thm:hcon-c4-free (克菜特曼和温斯顿)
存在常数$C$，使得对每个$n \ge 1$，在$[n]$上不含4圈的图至多有$2^{C n^{3/2}}$个。
:::

证明的思路如下。我们逐个顶点地构造图。新顶点与一组旧顶点相连，这组旧顶点是集合$I$，并且$I$中任意两个点都不能在旧顶点中有共同邻点。所以$I$是某个图的独立集。我们选择顶点的顺序，使得旧顶点的度数都很大。这样，这个图在每个大集合中都有很多边，而@lem:hcon-graph-container给出了集合$I$的个数的上界。

::: proof
*顺序*。设$F$是$[n]$上不含4圈的图。设$u_n$是$F$中度数最小的顶点，设$u_{n-1}$是$F - u_n$中度数最小的顶点，依此类推。这样我们得到顶点的顺序$u_1, \dots, u_n$，使得对每个$m < n$，顶点$u_{m+1}$在$F_{m+1} = F[\{u_1, \dots, u_{m+1}\}]$中的度数最小。这样的顺序共有$n!$个。如果顺序和图$F_m$给定，那么$F_{m+1}$就由$u_{m+1}$在$F_m$中的邻点集合$I$确定。对$m \ge 1$，设$g(m)$是对一个图$F_m$可能的集合$I$的最大个数。那么图$F$的个数至多为
$$ n! \prod_{m=1}^{n-1} g(m) . $$ {#eq:hcon-c4-product}
我们将证明，对所有的$m \ge 1$，$g(m) \le e^{c \sqrt m}$成立，其中$c$是常数。由于$\sum_{m < n} \sqrt m \le n^{3/2}$和$n! \le n^n = e^{n \log n}$，这就证明了定理。

*集合$I$是独立的。* 设$m \ge 1$，给定$F_m$，并设$d = \lvert I \rvert$。$u_{m+1}$在$F_{m+1}$中的度数为$d$，并且这是最小的度数。所以$F_m$的每个顶点在$F_{m+1}$中的度数至少为$d$，在$F_m$中的度数至少为$d - 1$。令$G$是以$F_m$的顶点为顶点的图，如果两个顶点在$F_m$中有共同邻点就把它们连起来。如果$I$中的两个点$x, y$在$F_m$中有共同邻点$z$，那么$u_{m+1}, x, z, y$就会是$F$中的一个4圈。所以$I$是$G$的独立集，有$d$个点。

$d$的度并不大。$F_m$中的顶点$x$在$F_m$中至少有$d - 1$个邻居。若$d \ge 2$，则它的每个邻居除$x$之外还至少有$d - 2$个邻居。这些顶点互不相同，因为$x$的两个邻居除$x$外没有公共邻居。所以$m \ge 1 + (d-1)(d-2) \ge (d-2)^2$，且$d \le \sqrt m + 2 \le 3 \sqrt m$。

*小$d$。* 若$d \le \sqrt m / \log (m+1)$，则满足$d$的$I$至多有$(m+1)^d \le e^{\sqrt m}$个。

*大$d$。* 现在令$d > \sqrt m / \log(m+1)$且$d \ge 4$。取$D = d - 1$，于是$D \ge \frac34 d$。对图$F_m$的顶点集$U$，令$d_U(z)$表示$z$在$U$中的邻居数，它的邻居都在$F_m$中。$U$中的任意两个顶点在$F_m$中至多有一个公共邻居。所以，$G[U]$的边对应于$U$中在$z$处有公共邻居的点对，且
$$ e(G[U]) = \sum_z \binom{d_U(z)}{2} , \qquad \sum_z d_U(z) = \sum_{u \in U} d_{F_m}(u) \ge D \lvert U \rvert . $$
假设$\lvert U \rvert > R = 2m/D$。则这$m$个数$d_U(z)$的平均值$a$至少为$D \lvert U \rvert / m \ge 2$。函数$x(x-1)/2$是凸函数，且在$x \ge \frac12$上递增。所以
$$ e(G[U]) \ge m \cdot \frac{a(a-1)}{2} \ge \frac{m a^2}{4} \ge \frac{D^2 \lvert U \rvert^2}{4m} \ge \frac{D^2}{2m} \binom{\lvert U \rvert}{2} . $$
所以对每个元素超过$R$个的$U$，@eq:hcon-dense成立，其中$\beta = D^2/(2m)$。若$R \ge m$，则$D \le 2$，但并非如此。因此$U = V(F_m)$就是这样的集合，由$e(G[U]) \le \binom{\lvert U \rvert}2$得$\beta \le 1$。取$q = \lceil \beta^{-1} \log(m + 1) \rceil$。则$m e^{-\beta q} < 1 < R$，因为$D \le m - 1$。@eq:hcon-kw-count说明至多有
$$ \sum_{s=0}^{q} \binom ms \cdot \max_{x \le d} \binom{\lfloor R \rfloor}{x} \le (m+1)^q \max_{x \le d} \binom{\lfloor R \rfloor}{x} $$
个含$d$个元素的集合$I$。该不等式成立，是因为每个至多含$q$个元素的集合都对应$q$种选择，每种选择从$m$个元素和“无”中取。我们来估计这两个因子。

首先，$\beta^{-1} = 2m/D^2 \le 4m/d^2 < 4 \log^2(m+1)$。所以$q \le 1 + 4 \log^3(m+1)$，且$(m+1)^q \le e^{\log(m+1) + 4\log^4(m+1)}$。指数至多为$c_1 \sqrt m$，其中$c_1$是常数。

其次，$R = 2m/D \le 3m/d$。若$R \le d$，则第二个因子至多为$2^R \le 2^d \le e^{3 \sqrt m}$。若$R > d$，我们对$x \ge 1$使用$\binom{\lfloor R \rfloor}{x} \le (eR/x)^x$。函数$x \mapsto (eR/x)^x$在$0 < x \le R$上递增。所以第二个因子至多为
$$ \Big( \frac{eR}{d} \Big)^d \le \Big( \frac{3em}{d^2} \Big)^d = \exp \Big( 2d \log \frac{\sqrt{3em}}{d} \Big) \le \exp \Big( \frac 2e \sqrt{3em} \Big) \le e^{3 \sqrt m} . $$
这里我们用了$x \log (b/x)$在$x = b/e$处取得最大值$b/e$。

*求和。* 所以对每个$d \ge 4$，含$d$个元素的集合$I$至多有$e^{(c_1 + 3) \sqrt m}$个；对$d \le 3$，至多有$(m+1)^3$个。$d$至多有$3\sqrt m + 1$个取值。所以对某个常数$c$和所有$m \ge 1$，$g(m) \le e^{c \sqrt m}$。
:::

对大$d$的处理说明了为什么对数消失了。指纹至多包含$\log^3 m$个元素（差一个常数），所以每个元素可能带来$\log m$的因子。其余$d - s$个元素从含$2m/D$个成员的集合中选取，而不是从全部$m$个顶点中选取。当$d$接近$\sqrt m$时，这个集合只有约$2 \sqrt m$个成员。

::: check chk:hcon-graphs
1. 在@ex:hcon-cycle中，点对$S(I)$、$A(I)$中哪一个属于$I = \{5, 8\}$？沿路径一步步走。
2. 设$G$是$n$个顶点的完全图，且$R = 1$。可能有哪些指纹？
3. @thm:hcon-c4-free的证明在哪里用到了新顶点的度数最小？
:::
