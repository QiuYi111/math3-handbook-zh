---
title: 链接：计算轨道数与计算词数
---

## 从轨道到测度 {#sec:kse-link-n10 link=N10}

N10 计算一个连续映射中能被误差为$\varepsilon$的测量区分的轨道数。它证明：共轭映射有相同的熵（@thm:chao-entropy-conjugacy）；连续分段单调区间映射的熵是其折线段数的增长率（@thm:chao-misiurewicz-szlenk）。@thm:kse-variational把每个$h_\mu(T)$的下界转化为拓扑熵的下界，把 N10 的每个上界转化为对所有测度的界。对于猫映射，@prop:kse-cat给出$h(T) \ge 0.9624$，而不必计算轨道数。

## 从词到码 {#sec:kse-link-d5 link=D5}

D5 计算长度为$n$且至多有$pn$个1的词数，其中$0 < p \le \frac12$：约有$2^{n h_2(p)}$个，此处$h_2(p) = H(p, 1 - p) / \log 2$（@thm:chan-ball-entropy）。这是一枚硬币情形下的@cor:kse-typical，并给出了显式界。
