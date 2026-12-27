---
title: 极限与后续工作
---

## 退化二部图

一个图是$r$-退化的，如果它的每个子图都有一个度至多为$r$的顶点（@def:vcol-degenerate）。若二部图其中一部分的每个顶点度都至多为$r$，则该图是$r$-退化的。设$H'$是它的子图。若$H'$含有这一部分的顶点，则该顶点在$H'$中的度至多为$r$。否则$H'$没有边。逆命题不成立：两个不相交的星$K_{1,3}$，中心分属不同部分，构成一个 1-退化森林。

Erdős 在 1967 年猜想：对每个$r$-退化的二部图$H$，都有$\operatorname{ex}(n, H) = O(n^{2 - 1/r})$[@erdos1967]。@thm:drch-turan-bipartite证明了当一部分的顶点度至多为$r$时该猜想成立。对于一般情形，Alon、Krivelevich 和 Sudakov 用依赖随机选择证明了$\operatorname{ex}(n, H) \le h^{1/(2r)} n^{2 - 1/(4r)}$，其中$h$是$H$的顶点数[@alonkrivelevichsudakov2003]。Fox 和 Sudakov 的综述给出：当$n > h^{10}$时，$\operatorname{ex}(n, H) < n^{2 - 1/(8r)}$[@foxsudakov2011，定理 7.5]。指数$2 - 1/r$至今仍未确定。

Erdős 和 Simonovits 猜想：对每个含圈的二部图$H$，$\operatorname{ex}(n, H)$的阶为$n^{\alpha}$，其中有理数$\alpha$满足$1 < \alpha < 2$。该方法只能给出上界；下界需要@sec:drch-turan的范数图等构造。

## 退化图的Ramsey数

Burr 和 Erdős 还猜想，对每个有$n$个顶点的$r$-退化图$H$，都有$r(H) \le c(r) \, n$[@burrerdos1975]。这比@sec:drch-ramsey中有界度的猜想更强，因为最大度为$\Delta$的图是$\Delta$-退化的。Kostochka 和 Rödl 证明了第一个多项式界$r(H) \le c(r) \, n^2$。Kostochka 和 Sudakov 证明了：对每个固定的$\varepsilon > 0$，都有$r(H) \le c(r, \varepsilon) \, n^{1 + \varepsilon}$。Fox 和 Sudakov 得到了$r(H) \le 2^{c(r) \sqrt{\log n}} \, n$[@foxsudakov2011, 第7.2节]。

Lee 在 2017 年证明了 Burr 和 Erdős 的猜想 [@lee2017]。他的证明把依赖随机选择用作工具之一。立方体$Q_d$是$d$-退化的，所以由 Lee 的定理可得$r(Q_d) \le c(d) \, 2^d$。但$c(d)$随$d$增大，因此这不能证明@sec:drch-ramsey中的猜想$r(Q_d) = O(2^d)$。

## 方法失效之处

这个引理需要很多条边。设$r = 2$，设$n \ge 6$，并假设$d < \sqrt{n}$。当$t \ge 2$时，@eq:drch-condition的第一项至多为$d^2/n < 1$。当$t = 1$时，第二项至少为$(n - 1)/2$，大于$d$。因此，对每个$t$，该条件都不成立，引理对边数少于$n^{3/2}/2$的图没有说明。

集合$U$也是小的。在@thm:drch-lemma中，集合$U$的大小和公共邻居的数量$m$不可能同时与$n$呈线性关系。Kostochka 和 Sudakov 构造了具有$n$个顶点和至少$n (n - 2)/4$条边的图，其中每一个线性规模的顶点集都包含一对具有$o(n)$个公共邻居的顶点[@foxsudakov2011，命题4.1]。它们的顶点是长度为$\log_2 n$的二进制词，当两个词在至多一半的位置上不同的时候，它们之间相邻。

Fox 和 Sudakov 的综述 [@foxsudakov2011] 中介绍了该方法更多的应用：Ramsey–Turán 问题、加法组合学中的和集，以及超图情形的版本。

::: check chk:drch-limits
1. 证明$C_6$是 2-退化的，并说明本章中的哪个定理给出了$\operatorname{ex}(n, C_6)$的界。
2. 为什么一个最大度为$\Delta$的图没有最小度大于$\Delta$的子图？
3. @cor:drch-cube对$Q_6$给出了什么界？为什么 Lee 的定理不能证明$r(Q_d) = O(2^d)$？
:::
