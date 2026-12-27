---
title: 本章小结
---

- 从一个有$n + 1$个元素的集合到一个有$n$个元素的集合的映射不可能是单射（@thm:pigeonhole）。证明利用求和法则，累加各纤维的大小。该原理只说明两个对象在同一个盒子中，但并未指出是哪个盒子。
- 当$m$个物体放进$n$个盒子时，至少有一个盒子中放有$\lceil m/n \rceil$个或更多的物体（@thm:pigeonhole-general），并且这个界是最优的。对整数而言，这就是某个数至少为平均数（@prop:pig-average）这一事实。
- 关键在于如何选择盒子。余数给出一个和能被$n$整除的连续块（@prop:pig-block-sum）。奇数部分用于在$n + 1$个取自$\{1, \dots, 2n\}$的数中找出一对满足整除关系的数（@prop:divisor-pair）。小正方形给出两个相近的点（@ex:pig-square-points）。
- 对每个实数$\alpha$和每个$n \ge 1$，都存在$1 \le q \le n$和$p$满足$\lvert q\alpha - p \rvert \le 1/(n + 1)$（@thm:dirichlet-approximation）。因此，无理数有无穷多个分数$p/q$与它的差在$1/q^2$以内（@cor:pig-dirichlet-infinite），而有理数只有有限多个。
- 由$rs + 1$个互不相同的数组成的任何序列，要么有长度为$r + 1$的递增子序列，要么有长度为$s + 1$的递减子序列（@thm:erdos-szekeres）。证明给每一项标上一对长度作为标签，而递减块表明$rs$项是不够的。
- 耐心排序（Patience sorting）能在$O(N \log N)$时间内找到最长递增子序列：堆的个数就是它的长度（@alg:patience-sorting，@prop:patience-sorting）。$N$个数的随机排列，其最长递增子序列的长度约为$2\sqrt{N}$，而定理只保证$\sqrt{N}$。
- 若无穷多个物体放入有限多个盒子，则至少有一个盒子中有无穷多个物体（@thm:pigeonhole-infinite）。反复使用这一结论，可得每一个实数序列都含有单调子序列（@prop:pig-infinite-monotone），这正是第14章中无限Ramsey定理的模式。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lceil x \rceil$ | $x$的上取整，即不小于$x$的最小整数 | @sec:general-form |
| $\lfloor x \rfloor$ | $x$的下取整，即不超过$x$的最大整数 | @sec:dirichlet-approximation |
