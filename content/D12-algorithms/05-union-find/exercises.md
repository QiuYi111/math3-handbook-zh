---
title: 练习
---

::: exercise exr:dsu-hand {level=1}
从集合$\{1\}, \dots, \{8\}$开始。按照@alg:dsu-union执行$\mathrm{Union}(1, 2)$、$\mathrm{Union}(3, 4)$、$\mathrm{Union}(5, 6)$、$\mathrm{Union}(7, 8)$、$\mathrm{Union}(2, 4)$、$\mathrm{Union}(6, 8)$和$\mathrm{Union}(4, 8)$，其中查找操作用@alg:dsu-find。最后一次合并之后，画出带秩的森林。然后执行$\mathrm{Find}(6)$，再画一次森林。
:::

::: exercise exr:dsu-log-star-values {level=1}
计算$\log^{*} x$在$x = 2, 4, 5, 16, 17, 65536, 65537, 10^{100}$处的值，以及它在$2^{65536}$处的值。
:::

::: exercise exr:dsu-forest-ranks {level=1}
按秩合并但不做路径压缩，可以构建一棵根节点秩为 3 的树。画出节点最少的一棵这样的树，并在每个节点上写出它的秩。每种秩各有几个节点？把节点数分别与@lem:dsu-rank-count中$n = 8$的情形比较。
:::

::: exercise exr:dsu-union-by-size {level=2}
按大小合并时，把较小集合的根作为另一个根的子节点，如@alg:union-find所示。

1. 给出一系列合并操作，使得在“按大小合并”和“按秩合并”策略下选择不同的根节点。
2. 在按大小合并且带路径压缩时，设$h(x)$为$x$在由相同链接构建、但不做压缩的森林中的高度。证明$h$具有@prop:dsu-rank-properties的性质 1 和 2，并满足@lem:dsu-rank-count。由此得出，@thm:dsu-log-star对按大小合并成立。
:::

::: exercise exr:dsu-log-path {level=2}
设$n = 2^k$。给出$n - 1$次按秩合并且不做路径压缩的合并操作序列，使之后的一次查找访问$k + 1$个节点。由此得出：不做路径压缩时，$n - 1$次合并和$m$次查找可能耗费$\Theta(m \log n)$步。
:::

::: exercise exr:dsu-a2-closed {level=2}
1. 计算$A_2(j)$在$j = 0, 1, 2, 3$时的值，方法是把$A_1$作用于$j$，恰好$j + 1$次。再把结果与@prop:dsu-ackermann-values的闭式表达比较。
2. 证明对所有$x$，都有$A_2(x) \geq 2^x$；并对$j \geq 1$，证明$A_3(j) \geq t(j + 1)$。
:::

::: exercise exr:dsu-alpha-small {level=2}
1. 在不知道界限$10^{616}$的情况下，证明$\alpha(n) \le 4$对$n \le 10^{80}$成立，并说明由$10^{80} < 2^{266}$如何得到。
2. 证明$A_k(1) \geq t(k - 1)$对$k \geq 2$成立，并由此得出$\alpha(n) \le \log^{*} n + 1$对$n \geq 2$成立。
:::

::: exercise exr:dsu-rank-count-proof {level=3}
不用森林$F'$，再证明一次@lem:dsu-rank-count。对秩为$r$的节点$x$，设$T_x$为$x$刚获得秩$r$时，所有$x$组成的集合。证明$|T_x| \geq 2^r$，并证明对两个秩为$r$的不同节点$x$和$y$，$T_x$和$T_y$不相交。
:::

::: exercise exr:dsu-compression-only {level=3}
使用路径压缩，根之间可以随意连接，不使用秩。设$\mathrm{size}(x)$为$x$的子树中的节点数。在查找路径上，从$x$到其父节点$y$的一步称为轻步，如果满足$\mathrm{size}(y) \geq 2 \, \mathrm{size}(x)$；否则称为重步。

1. 证明查找路径上轻步不超过$\log_2 n$个。
2. 证明：只要$y$不是根，$\mathrm{size}(y)$就不会增大；如果从$x$到父节点$y$是重步，并且$y$不是根，那么$\mathrm{size}(y)$至少减半。
3. 推得$m$运算耗费$O(m \log n)$。
:::

::: exercise exr:dsu-halving-log-star {level=3}
使用按秩合并和路径减半（@alg:dsu-halving）。证明@prop:dsu-rank-properties和@lem:dsu-rank-count仍然成立，且$m$次操作共耗费$O(m \log^{*} n)$。像@thm:dsu-log-star的证明那样，把每个访问过的节点计入一次查找，或计入该节点本身。
:::

::: exercise exr:dsu-lca-distance {level=3}
一棵有根树的每条边都有正长度。说明如何只遍历这棵树一次，就在$O((n + q) \, \alpha(n))$步内算出$q$个点对中每对节点之间的距离。证明每一对都恰好得到一个答案，即使这一对的两个节点相同，或这一对在列表中出现了两次。
:::

::: exercise exr:dsu-tarjan-ackermann {level=4 source=tarjan1975}
Tarjan 1975 年的论文中使用了如下形式的二元函数@tarjan1975：当$i \geq 1$时，有$A(0, x) = 2x$、$A(i, 0) = 0$和$A(i, 1) = 2$；当$i \geq 1$和$x \geq 2$时，有$A(i, x) = A(i - 1, A(i, x - 1))$。证明当$x \geq 1$时，$A(1, x) = 2^x$和$A(2, x) = t(x)$成立。计算$A(3, x)$在$x = 2, 3, 4$时的值，以及$A(4, 2)$和$A(4, 3)$。
:::

::: exercise exr:dsu-splitting {level=4 source=tarjan1984}
Tarjan 和 van Leeuwen 还分析了路径拆分@tarjan1984。仿照@alg:dsu-halving的写法，写出带路径拆分的 find。证明它会改变路径上除根节点及其子节点以外的每个节点的父节点。证明按秩合并加上路径拆分后，$m$次操作共耗费$O(m \log^{*} n)$。
:::

::: exercise exr:dsu-blocks {level=4 source=hopcroft1973b}
Hopcroft 和 Ullman [@hopcroft1973b]的证明也可以换成别的分块方式。取整数$1 \le b_0 < b_1 < \dots$，让第 0 个块包含秩 0 到$b_0$，第$j \geq 1$个块包含秩$b_{j-1} + 1$到$b_j$。

1. 设$J$为包含最大值不超过$\log_2 n$的秩的块数。证明$m$次操作在各自的查找路径上最多访问$2m(J + 1) + n (b_0 + \sum_{j \geq 1} b_j / 2^{b_{j-1}})$个节点。
2. 证明取$b_j = t(j)$时得到@thm:dsu-log-star，取$b_j = 2^{2^j}$时得到$O(m \log \log \log n)$。
3. 解释为什么像$b_j = 2^{2^{b_{j-1}}}$这样增长比塔函数更快的分块，在这个证明中不能给出更好的界限。
:::

::: exercise exr:dsu-ackermann-phi {level=4 source=ackermann1928}
阿克曼1928年的函数有三个参数@ackermann1928：当$n \geq 3$时，$\varphi(a, b, 0) = a + b$、$\varphi(a, 0, 1) = 0$、$\varphi(a, 0, 2) = 1$、$\varphi(a, 0, n) = a$；当$b \geq 1$时，$\varphi(a, b, n + 1) = \varphi(a, \varphi(a, b - 1, n + 1), n)$。证明$\varphi(a, b, 1) = ab$和$\varphi(a, b, 2) = a^b$，并证明$\varphi(a, b, 3)$是$b + 1$个$a$组成的塔。计算$\varphi(2, 1, 4)$，并证明$\varphi(2, 2, 4) = t(17)$。
:::

::: exercise exr:dsu-top-down {level=4 source=seidel2005}
塞德尔和沙里尔将秩分为低部分和高部分@seidel2005。使用按秩合并和路径压缩，令$R = \lfloor \log_2 n \rfloor$，其中$n \geq 4$，并在$s = \lceil \log_2 R \rceil$处划分秩。

1. 对每次 find，向它的根、根的子节点，以及秩小于$s$的最后一个节点计入费用。证明：秩小于$s$的其他每个节点总共至多计入$s$次费用。
2. 证明秩至少为$s$的节点至多有$n / 2^{s-1}$个，并且每个至多计入$R$次费用。
3. 由此得出，$m$次操作的代价为$O(m \log \log n)$。Seidel和Sharir对这些部分再次应用此类划分，从而得到$O(m \, \alpha(n))$。
:::

::: exercise exr:dsu-percolation-compute {level=2 compute=true}
使用 examples/D12/unionfind 的`Threshold`，对$L = 16$、$32$、$64$和$128$，计算在1000次运行中首次越过1时的比例的均值和标准差。将这些均值与$p_c \approx 0.59274621$比较。当$L$加倍时，标准差如何变化？
:::
