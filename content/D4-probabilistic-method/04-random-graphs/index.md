---
title: 随机图 G(n, p) 及其首次阈值
---

独立地以概率$p$连接100个顶点中的每一对顶点。当$p = 0.005$时，你看到的是短路径和许多没有边的顶点；当$p = 0.06$时，图是连通的。@fig:gnp-opening展示了中间的四个阶段。随机图在多大的密度下变得连通？在这之前发生了什么？

::: figure fig:gnp-opening {fig=d4-gnp-opening width=1}
$G(100, p)$在$p$的四个取值下的图，用每对顶点上的同一个均匀随机数决定边（种子为1），所以每个图都包含前一个图。最大的连通分量（强调色）分别有8、76、95和100个顶点。
:::

对$p = (\ln n + c)/n$，$G(n, p)$连通的概率趋于$e^{-e^{-c}}$，最后的障碍是一个没有边的顶点。之前，在$p = c/n$处图的样子发生变化：当$c < 1$时所有连通分量都很小，当$c > 1$时一个巨型连通分量包含比例为$\beta(c)$的顶点。

工具是一阶矩方法、方差、耦合与分支过程。

## 目标

学完本章后，你可以：

- 将单调性质从$G(n, p)$移到$G(n, m)$；
- 证明每一个单调性质都有一个阈值函数；
- 求固定图$H$从$m(H)$中的阈值；
- 证明连通性的精确阈值$\ln n / n$。
- 证明$G(n, c/n)$在$c < 1$时具有小连通分量，在$c > 1$时具有一个巨大的连通分量；
- 在$O(n + pn^2)$时间内对$G(n, p)$抽样，并统计它的连通分量；
- 证明可数随机图是拉多图。

## 先决条件

从第1章回顾的D1和P1：@thm:linearity-expectation-finite和@thm:markov-inequality。从P1得：@thm:chebyshev-inequality，二项分布与泊松分布，@thm:poisson-limit和@thm:chernoff-bound。另外从P1得：耦合（@def:coupling），@thm:borel-cantelli-second以及分支过程（@thm:extinction-probability）。从D1和D3得：连通分量、树，@thm:cayley-formula和@thm:bonferroni。第2章统计了短环（@prop:altr-short-cycles）。
