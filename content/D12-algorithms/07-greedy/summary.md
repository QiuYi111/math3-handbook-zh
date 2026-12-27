---
title: 本章小结
---

- 贪心算法按一条局部规则每次只做一个选择，并且从不撤销。证明表明，第一个选择是安全的，剩下的部分是同类的一个更小问题。
- 最早完成时间算法用$O(n \log n)$步（@alg:grd-interval-scheduling）找出一组最多的互不重叠区间。证明表明贪心集合始终不落后：它的第$r$个区间最先结束（@thm:grd-interval-scheduling）。
- 把区间按开始时间排序，再用一个堆来分配房间，这样需要的房间数恰好等于深度（@alg:grd-interval-partitioning，@prop:grd-interval-partitioning）。
- 交换论证通过一系列不使解变差的交换，把一个最优解变成贪心解。最早截止时间优先法使最大延迟最小（@def:grd-lateness、@alg:grd-edf、@thm:grd-lateness）；按$p_j / w_j$排序的史密斯规则使$\sum_j w_j C_j$最小（@prop:grd-smith）。
- 前缀码是一棵二叉树，其码长满足克拉夫特不等式$\sum_i 2^{-\ell_i} \le 1$，该条件也是充分的（@def:grd-prefix-code，@prop:grd-kraft）。霍夫曼算法用堆合并两棵最轻的树，用$O(n \log n)$步（@alg:grd-huffman）。两个最稀有的字母在某个最优树中是兄弟节点（@lem:grd-siblings），因此该编码是最优的（@thm:grd-huffman），并且$H \le L < H + 1$。
- 最小生成树具有割性质和环性质（@prop:grd-cycle-property），当权值互不相同时，它唯一（@prop:grd-mst-unique）。波鲁瓦卡算法每次为每个连通分量添加最轻的出边，最多需要$\log_2 n$个阶段和$O(m \log n)$步（@alg:grd-boruvka，@thm:grd-boruvka）。
- 拟阵是满足交换公理的独立系统（@def:grd-matroid）。森林构成图拟阵（@def:grd-graphic-matroid，@prop:grd-graphic-is-matroid），所有基的大小相同，都等于秩（@def:grd-matroid-base）。贪心算法对每一种权值都能找到权值最大的独立集，当且仅当该系统是拟阵（@alg:grd-matroid-greedy，@thm:grd-rado-edmonds）。
- 对硬币$1, 3, 4$，贪心算法会失败；对0-1背包问题和集合覆盖问题，它也会失败，此时它的解不超过最优解的$H_n$倍。对分数背包问题，它是最优的（@prop:grd-fractional-knapsack）。
- 在Lean中，`Matroid`、`Matroid.Indep`和`Matroid.IsBase`给出公理，`IndepMatroid.ofFinset`由其独立集构造出均匀拟阵。
