---
title: 本章小结
---

- 要两种方式计算同一个集合，可以把它写成表格中的1，然后分别把各行和各列相加。集合系统的关联矩阵中，各行给出各集合的大小，各列给出通过每个点的集合个数（@eq:dbc-rows-columns）。一行中1的对数统计集合内部的点对数（@eq:dbc-pairs）。
- 一个正则集系在$n$个点上有$m$个集合，每个集合有$k$个点，每个点属于$r$个集合，每对点属于$\lambda$个集合，则满足$nr = mk$、$\lambda \binom{n}{2} = m \binom{k}{2}$和$\lambda (n - 1) = r (k - 1)$（@prop:dbc-design）。当这些式子给出分数时，这样的集系不存在，例如从十人中选四人的委员会（@ex:dbc-committees）。
- 在总和固定时，当$x_i$彼此相等时，和$\binom{x_i}{2}$最小（@lem:dbc-convex）。这样就把点对的计数转化为上界。在有$b = 2m + 1$名评委时，每位选手至少贡献$m^2$个一致的评委对，因此$k/a \ge (b - 1)/(2b)$（@prop:dbc-judges）。
- 表格也可以带有权重。排列与不动点的配对数等于$n \cdot (n - 1)! = n!$，所以$\sum_k k \, p_n(k) = n!$（@prop:dbc-fixed-points），而随机的排列平均有一个不动点。期望的线性性正是同一种交换求和次序的做法。
- 在图中，按中点和按端点统计樱桃得到$\sum_v \binom{\deg(v)}{2} = \sum_{\{u, w\}} \lvert N(u) \cap N(w) \rvert$（@eq:dbc-cherries）。图中没有三角形时，每条边上有$\deg(u) + \deg(v) \le n$，于是有$e \le n^2/4$（@ex:dbc-mantel）。图中没有4圈时，每对顶点至多有一个公共邻点，于是有$e \le \frac{n}{4} (1 + \sqrt{4n - 3})$（@prop:dbc-no-c4）。
- 大小为$k$的集合位于$n!$条极大链中的$k! \, (n - k)!$条上，而一条链至多包含反链中的一个集合。因此对反链有$\sum_{A} 1/\binom{n}{\lvert A \rvert} \le 1$（@thm:dbc-lym），由此得到Sperner上界$\binom{n}{\lfloor n/2 \rfloor}$。
- 一个$k$元集是$(n - 1)!$个循环排列中某个排列上的长为$k! \, (n - k)!$的弧，并且当$n \ge 2k$时，一个相交族在同一循环排列上至多包含$k$条这样的弧（@lem:dbc-katona）。因此，由$k$元集组成的相交族至多有$\binom{n - 1}{k - 1}$个集合（@thm:dbc-ekr）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p_n(k)$ | $1, \dots, n$的排列中恰好有$k$个不动点的个数 | @sec:dbc-weights |
