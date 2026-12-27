---
title: Janson 不等式与 G(n, 1/2) 的团数
---

图 $G(100, 0.03)$ 平均包含 $\binom{100}{3} \cdot 0.03^3 \approx 4.37$ 个三角形。它一个三角形都没有的概率有多大？如果这 $161700$ 个三元组相互独立，答案应为 $e^{-4.37} \approx 0.0127$。程序算得约为 $0.0190$。这些三元组并不独立：共享一条边的两个三角形更可能同时出现，这也使得“没有三角形”更可能发生。

::: figure fig:jsn-opening {fig=d4-jsn-opening width=1}
$G(100, p)$没有三角形的概率随$pn$变化，其中$p = 0.003, 0.006, \dots, 0.03$。每个点表示$20000$个样本中没有三角形的比例（种子为2026）。曲线为$e^{-\mu}$，其中$\mu = \binom{100}{3} p^3$。当$pn = 1.5$时，点在$0.5894$，曲线在$0.5794$；当$pn = 3$时，它们分别在$0.0190$和$0.0127$。
:::

第八章给出了这类概率的下界：“三元组构成三角形”是递增事件，因此由哈里斯不等式，不构成三角形的概率至少与独立事件时一样大。本章证明一个形式相同的上界。S. Janson 于 1990 年发现了它@janson1990。当相互依赖的事件对影响较小时，没有事件发生的概率接近$e^{-\mu}$，其中$\mu$是发生事件个数的均值。

本章证明 Janson 不等式及其推广形式，并用 Brun 筛法求出计数的泊松极限。本章随后讨论$G(n, 1/2)$。团数小于$k_0 - 3$的概率至多为$e^{-n^{2 - o(1)}}$。这个界给出$G(n, 1/2)$的色数，这是 B. Bollobás 的一个定理。最后几节研究不含长度为$3$的等差数列的随机整数集，以及上尾。

## 目标

学完本章后，你可以：

- 计算一族事件$\{B_i \subseteq R\}$的两个和$\mu$和$\Delta$，并从上下两侧估计没有任何事件发生的概率；
- 用 Boppana 和 Spencer 的论证证明 Janson 不等式，用随机子族证明其推广形式；
- 用 Brun 筛法证明泊松极限，例如严格平衡图的副本在阈值处的泊松极限；
- 证明$\omega(G(n, 1/2)) < k_0 - 3$的概率至多为$e^{-n^{2 - o(1)}}$。
- 证明$\chi(G(n, 1/2)) = (1 + o(1)) \, n / (2 \log_2 n)$以高概率成立；
- 用程序估计这些概率，并与界进行比较。

## 预备知识

来自 P1：泊松分布（@def:poisson）、总变差距离（@def:total-variation）和并集界（@thm:union-bound）。来自 D1：团与独立集（@def:col-clique-independent）、色数（@def:chromatic-number）、容斥原理（@thm:inclusion-exclusion）和 Bonferroni 不等式（@thm:bonferroni）。来自第3章：依赖对的和$\Delta$（@def:smm-delta、@prop:smm-variance-indicators）以及$G(n, 1/2)$的团数（@thm:smm-clique-two-point）。来自第4章：随机图$G(n, p)$（@def:gnp-model）、严格平衡图（@def:gnp-balanced）和阶乘矩（@prop:gnp-factorial-moments）。来自第8章：上集（@def:corr-up-set）和哈里斯不等式（@thm:corr-harris、@cor:corr-harris-product）。
