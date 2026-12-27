---
title: 练习
---

::: exercise exr:dyp-lcs-hand {level=1}
为$x = \text{STONE}$和$y = \text{LONGEST}$填写@thm:dyp-lcs的表格$c(i, j)$。从右下角往回走，找出一条最长公共子序列。它是否唯一？
:::

::: exercise exr:dyp-knapsack-hand {level=1}
容量为7，物品为$(3, 4)$、$(4, 5)$、$(2, 3)$、$(1, 1)$（写成 (重量, 价值) 的形式），填写@thm:dyp-knapsack的表格。按照@alg:dyp-knapsack的回溯过程，找出一个最优物品集合。
:::

::: exercise exr:dyp-edit-hand {level=1}
用@alg:dyp-edit-distance计算$d(\text{intention}, \text{execution})$，并写出一个最优对齐。
:::

::: exercise exr:dyp-stairs {level=2}
一个孩子爬$n$级台阶，每次爬一级或两级。证明爬法的种数是斐波那契数$F_{n+1}$。如果孩子每次也可以爬三级台阶，共有多少种爬法？给出$n \le 10$的表格。
:::

::: exercise exr:dyp-rod-cutting {level=2}
一根长度为$n$的杆可以切成整数长度的段，长度为$i$的一段售价为$p_i$。写出最佳收益$r_n$的递推关系，并证明计算它需要$O(n^2)$步。对价格$1, 5, 8, 9, 10, 17, 17, 20$计算$r_1, \dots, r_8$。
:::

::: exercise exr:dyp-palindrome {level=2}
回文是从两端读都相同的字符串。给出一个以区间$x_i \cdots x_j$为子问题的动态规划，在$O(n^2)$步内找出$x$的最长回文子序列。将它应用于“character”。证明答案等于$\operatorname{lcs}(x, x^R)$，其中$x^R$是$x$的逆序。
:::

::: exercise exr:dyp-coin-change {level=2}
硬币面值为$c_1, \dots, c_k$，每种可取任意枚，设$N(W)$为恰好支付$W$所需的最少硬币数。给出$N(W)$的递推关系，它需要$O(kW)$步。对@sec:grd-failures中的硬币$1, 3, 4$计算$N(6)$。另外统计恰好支付$W$的方式数，不考虑硬币的次序。
:::

::: exercise exr:dyp-path-independent {level=2}
1. 求包含$n$个顶点的路径的最大独立集的大小。
2. 路径的顶点$1, \dots, n$的权重为$w_i \ge 0$。证明在$1, \dots, j$中独立集的最大权重$M_j$满足$M_j = \max(M_{j-1}, w_j + M_{j-2})$。
3. 举例说明，奇数编号的顶点集或偶数编号的顶点集不一定是最优的。
4. 扩展@prop:dyp-tree-independent，求出树的最小顶点覆盖。
:::

::: exercise exr:dyp-longest-path {level=2}
在四个顶点的环$a, b, c, d$中，找出从$a$到$b$以及从$a$到$d$的最长简单路径。说明最长简单路径的一部分不必是最长简单路径，而且两条最长简单路径也不必连接成一条简单路径。这对像@prop:dyp-optimality那样以端点为索引的表格意味着什么？
:::

::: exercise exr:dyp-bst-weights {level=3}
在 Knuth 的问题中，失败的搜索也有权重。对键$i, \dots, j$构造一棵二叉搜索树，它的$j - i + 2$个空位作为叶子，编号为$i - 1, \dots, j$，其中叶子$t$代表键$t$与键$t + 1$之间的值。对这种值的失败搜索需要$\operatorname{depth}(\text{leaf } t) - 1$次比较。设叶子的权重为$q_{i-1}, \dots, q_j \ge 0$，总代价为$\sum_k p_k \operatorname{depth}(k) + \sum_t q_t (\operatorname{depth}(\text{leaf } t) - 1)$。证明@thm:dyp-optimal-bst的类似结论，其中使用$w(i, j) = q_{i-1} + p_i + q_i + \dots + p_j + q_j$和$e(i, i - 1) = 0$。
:::

::: exercise exr:dyp-hirschberg {level=3}
设$m \ge 2$，设$h = \lfloor m/2 \rfloor$。令$c^{+}(j) = \operatorname{lcs}(x_{\le h}, y_{\le j})$，并令$c^{-}(j)$为$x_{h+1} \cdots x_m$和$y_{j+1} \cdots y_n$的最长公共子序列。
1. 证明$\operatorname{lcs}(x, y) = \max_{0 \le j \le n} \bigl(c^{+}(j) + c^{-}(j)\bigr)$。
2. 证明这两行都需要$O(mn)$步和$O(n)$空间。
3. 在最优的$j$处对两半递归，并证明总时间至多为$mn$的常数倍，而空间保持为$O(m + n)$[@hirschberg1975]。
:::

::: exercise exr:dyp-lis-fast {level=3}
扩展@alg:dyp-lis，使其不仅输出长度，还输出一个最长递增子序列。对每个$a_j$，记录$a_j$进入$T[k]$时$T[k - 1]$的索引。证明运行时间仍为$O(n \log n)$，并且从$T[L]$沿着这些索引回溯，能得到一个长度为$L$的递增子序列。
:::

::: exercise exr:dyp-tsp-table {level=3}
1. 证明@thm:dyp-held-karp的表格有$(n - 1) 2^{n-2}$个状态。
2. 每项占8字节，当$n = 30$时需要多少内存？
3. 为每个状态保存最佳的$i$，并说明如何在$O(n)$步内恢复一条最优巡回路线。
4. 对$n = 10, 20, 30$，比较$2^n n^2$和$(n-1)!$。
:::

::: exercise exr:dyp-subset-sum-pseudo {level=3}
1. 证明子集和表格需要$O(nt)$步。
2. 对满足$i = 1, \dots, n$的数$a_i = 2^{i-1}$和目标$t = 2^n - 1$，证明输入的位数为$O(n^2)$，而表格有$n 2^n$个条目。
3. 如果所有数都不超过$n^3$，并且这些数以一元形式写出，证明子集和可以在多项式时间内求解。
4. 解释为什么这个表格不能说明子集和属于 P。
:::

::: exercise exr:dyp-bellman-paper {level=4 source=bellman1954}
Bellman 的综述[@bellman1954]讨论了一类过程：其中做出一系列决策，每个决策都改变系统的状态。找出他为这类过程推导的函数方程，并指出它的状态和决策。然后把@thm:dyp-knapsack写成同样的形式，以剩余容量作为状态。
:::

::: exercise exr:dyp-wagner-paper {level=4 source=wagner1974}
Wagner 和 Fischer [@wagner1974]为每次插入、删除和替换字母分别指定代价，并定义了两个词之间的轨迹。阅读他们如何证明最佳编辑序列的代价等于最佳轨迹的代价。然后把@thm:dyp-edit-distance推广到这些代价，并陈述他们的证明所依赖的代价条件。
:::

::: exercise exr:dyp-needleman-paper {level=4 source=needleman1970}
Needleman 和 Wunsch [@needleman1970]用氨基酸配对矩阵来比较两个蛋白质。阅读他们的方法，并把它写成类似@thm:dyp-lcs的递推关系。证明当匹配得1分、不匹配得0分、空位不罚分时，它计算出$\operatorname{lcs}(x, y)$。
:::

::: exercise exr:dyp-held-karp-paper {level=4 source=held1962}
Held 和 Karp [@held1962]与 Bellman [@bellman1962]几乎同时发现了@thm:dyp-held-karp的表格。阅读这两篇论文。用各自的记号写出递推关系，并说明每篇论文报告的这种表格能解决的问题的规模。
:::

::: exercise exr:dyp-knuth-paper {level=4 source=knuth1971}
Knuth [@knuth1971]证明了最优树的根可以这样选取：$\rho(i, j - 1) \le \rho(i, j) \le \rho(i + 1, j)$。阅读这个证明。然后证明，在这些界的约束下，长度为$\ell = j - i + 1$的计算量为$\sum_i \bigl(\rho(i + 1, j) - \rho(i, j - 1) + 1\bigr)$，通过裂项求和可得$O(n)$，因此整个表格需要$O(n^2)$步。
:::

::: exercise exr:dyp-edit-compute {level=2 compute=true}
生成 1000 个由字母 a 到 z 组成的随机单词，长度为 5 到 12。用`EditDistance`计算所有单词对的编辑距离并计时。当长度加倍时，时间如何变化？制作一个表格，统计每个距离出现的频率，并找出距离为 1 或 2 的单词对。
:::
