---
title: 本章小结
---

- 动态规划对每个子问题只求解一次并保存答案，可以自顶向下用记忆化，也可以自底向上用表格。子问题及其依赖关系构成有向无环图，总成本是各子问题工作量之和（@def:dyp-subproblem-graph，@prop:dyp-memo-cost）。
- 将加权区间按结束时间排序，得到递推式$\mathrm{OPT}(j) = \max(\mathrm{OPT}(j-1), v_j + \mathrm{OPT}(p(j)))$，用$O(n \log n)$步求解（@prop:dyp-weighted-intervals，@alg:dyp-weighted-intervals）。
- 最长递增子序列用普通表需$O(n^2)$步，用最小末端表需$O(n \log n)$步，后者就是耐心排序的顶端（@alg:dyp-lis，@prop:dyp-lis-patience）。
- 最长公共子序列和编辑距离都用$O(mn)$步填充前缀对的表格（@def:dyp-lcs，@thm:dyp-lcs，@alg:dyp-lcs，@def:dyp-edit-distance，@thm:dyp-edit-distance，@alg:dyp-edit-distance）。Hirschberg 的方法保持时间，只用线性空间。
- 背包表需$O(nW)$步，子集和则是一张真值表。这些界是伪多项式的，不是输入位数的多项式（@def:dyp-knapsack，@thm:dyp-knapsack，@alg:dyp-knapsack，@def:dyp-pseudo-polynomial）。
- 矩阵链乘法和最优二叉搜索树以区间为子问题，需$O(n^3)$步；顺序共有卡塔兰数个（@prop:dyp-matrix-chain，@alg:dyp-matrix-chain，@thm:dyp-optimal-bst，@alg:dyp-optimal-bst）。Knuth 的单调根给出$O(n^2)$。
- 在树中，每个顶点存两个值，可在$O(n)$步内求出最大独立集（@prop:dyp-tree-independent）。按子集和最后一个城市建的旅行商表需$O(2^n n^2)$步，而路线共有$(n-1)!$条（@thm:dyp-held-karp，@alg:dyp-held-karp）。
- 贝尔曼-福特算法和弗洛伊德-沃舍尔算法是动态规划，其额外参数切断了子问题图中的环。最短路径的子路径也是最短的（@prop:dyp-optimality），但该原理对最长简单路径不成立。
- 在 Lean 中，`Nat.fib`、`Nat.choose`和`catalan`都带有各自的递推式；一个传递数对的函数可在线性时间内计算斐波那契数，并附带证明它等于`Nat.fib`。
