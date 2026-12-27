---
title: k-means 与层次聚类
---

@fig:kmc-opening用喙长和喙深展示了第一章的342只企鹅，先隐藏物种，再分成三组。一个程序只根据四个标准化测量值找出这些组，它从未看过物种。

::: figure fig:kmc-opening {fig=c5-kmc-opening width=0.95}
342只企鹅按喙长和喙深（毫米）分布。左图：隐藏物种。右图：对四个标准化测量值做k-means得到的三个簇，每个簇标注与其最吻合的物种：阿德利企鹅用实心标记，帽带企鹅用空心标记，巴布亚企鹅用叉号标记。29只鸟所在的簇与其物种不符，用圆圈标出。三个簇分别有132、87和123只鸟。
:::

在342只鸟中，有313只鸟所在的组与其物种一致。该程序寻找三组各自靠近其中心的点，而物种恰好形成了这样的组。本章研究这类程序。

本章介绍两类方法。k-means问题要求找出$k$个中心，使平方距离之和最小，并用Lloyd算法求解。层次聚类每次合并最近的两个簇，而单链接法就是D1中最小生成树的另一种形式。

程序位于`examples/C5/cluster/`。

## 目标

学完本章后，你可以：

- 陈述k-means问题，证明均值和Voronoi划分分别解决了其两个部分，并说明完整问题为何困难；
- 运行Lloyd算法，证明它停止时达到局部极小值，并使用多次重启和k-means++初始化；
- 用单链接、全链接、平均链接和Ward链接及Lance-Williams更新公式做聚类，能读懂树状图，并能由最小生成树得到单链接结果；
- 通过肘部法则、轮廓系数和间隙统计量选择聚类数目，并利用调整后的兰德指数比较聚类结果与已知类别。
- 陈述Kleinberg的不可能性定理，并指出k-means无法发现的聚类形状。

## 先决条件

本卷第1章中的标准化数据（@def:dmx-standardized）和由Gram矩阵得到的平方距离（@def:dmx-gram、@thm:dmx-gram-distance），A1中的中心化数据和样本协方差（@def:centred-data、@def:sample-covariance），D1中的第二类Stirling数（@def:stirling-second）、最小生成树（@def:minimum-spanning-tree）和Kruskal算法（@alg:kruskal、@thm:kruskal-correct）。还需N2中的欧几里得距离、局部极小值（@def:local-minimum）（这里指关于多个中心的函数的局部极小值），以及随机变量的期望。
