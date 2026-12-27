---
title: 补充阅读
---

## 历史

1959 年，E. F. Moore 用广度优先搜索走迷宫 [@moore1959]，E. W. Dijkstra 在同一年发表了他的算法 [@dijkstra1959]。A. Schrijver 把重复松弛法追溯到 1956 年的 L. R. Ford、1958 年的 R. Bellman [@bellman1958] 以及 Moore [@schrijver2005]。1962 年，A. B. Kahn 通过移除源点对大型任务网络排序 [@kahn1962]。同年，R. W. Floyd 发表了求解所有点对的简短算法 [@floyd1962]，S. Warshall 证明了传递闭包背后的布尔矩阵定理 [@warshall1962]。1972 年，R. E. Tarjan 把深度优先搜索变成通用工具 [@tarjan1972]，给出了求强连通分量和双连通分量的线性算法。Cormen 等人把两遍算法归功于 S. R. Kosaraju（他没有发表）和 M. Sharir [@cormen2022; @sharir1981]。1977 年，D. B. Johnson 给出了稀疏图的重赋权方法 [@johnson1977]。1979 年，B. Aspvall、M. F. Plass 和 R. E. Tarjan 用强连通分量解决了 2-可满足性问题 [@aspvall1979]。1990 年，R. M. Karp 发现了随机有向图的大强连通分量 [@karp1990]。

## 后续走向

第 8 章把 Bellman–Ford 和 Floyd–Warshall 看作动态规划，而无环图中的路径是它的第一个例子。第 9 章用有向图上的广度优先搜索在残差网络中找增广路径。第 11 章问一个图是否有经过所有顶点的路径，这正是最长路径所引出的问题。第 12 章证明 3-SAT 是 NP 完全的，而 2-SAT 有本章的线性算法。D3 深入讨论有向图、竞赛图及其序。

## 其他书籍

T. H. Cormen、C. E. Leiserson、R. L. Rivest 和 C. Stein [@cormen2022，第 20、22、23 章] 以大致相同的水平讨论了深度优先搜索、强连通分量、单源最短路径、所有点对最短路径和差分约束。D. E. Knuth [@knuth1968，第 2.2.3 节] 给出了用链表做拓扑排序的方法，通过数每个元素的前驱个数来实现。
