---
title: 本章小结
---

- $[n]$的子集族中，上集包含其中每个集合的所有超集，下集包含其中每个集合的所有子集。
- Harris 不等式：在乘积测度$\mu_p$下，两个递增函数或两个递减函数满足$\mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g]$。一个递增函数和一个递减函数满足相反的不等式。
- $[n]$的两个上集或两个下集满足$2^n \, |\mathcal{A} \cap \mathcal{B}| \ge |\mathcal{A}| \, |\mathcal{B}|$，并且$k$个相交族的并至多有$2^n - 2^{n-k}$个集合。
- 四函数定理：若$\alpha(S) \, \beta(T) \le \gamma(S \cup T) \, \delta(S \cap T)$对所有$S, T$成立，则$\alpha(\mathcal{A}) \, \beta(\mathcal{B}) \le \gamma(\mathcal{A} \vee \mathcal{B}) \, \delta(\mathcal{A} \wedge \mathcal{B})$。当四个函数均等于$1$时，得到$|\mathcal{A}| \, |\mathcal{B}| \le |\mathcal{A} \vee \mathcal{B}| \, |\mathcal{A} \wedge \mathcal{B}|$。
- FKG不等式将Harris不等式推广到对数超模测度，例如具有正相互作用的伊辛模型；在没有此条件时，该不等式可能失效，如$G(3, 2)$所示。Holley不等式比较两个测度。
- 凡在不相交的点集上发生的两个递增事件，其同时发生的概率小于这两个事件各自概率的乘积，大等于它们的乘积；这是 van den Berg 和 Kesten 不等式的结论。
- 均匀生成树的边是负相关的，而随机完美匹配的边没有固定的关联符号。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu_p$ | $[n]$的子集上的乘积测度，各点的概率为$p_i$ | @sec:corr-opening |
| $\mathcal{A} \vee \mathcal{B}$ | 所有并集$S \cup T$组成的族，其中$S \in \mathcal{A}$，$T \in \mathcal{B}$ | @sec:corr-four-functions |
| $\mathcal{A} \wedge \mathcal{B}$ | 所有交集$S \cap T$组成的族，其中$S \in \mathcal{A}$，$T \in \mathcal{B}$ | @sec:corr-four-functions |
| $\square$ | 两个集合族的互不相交出现 | @sec:corr-bk |
