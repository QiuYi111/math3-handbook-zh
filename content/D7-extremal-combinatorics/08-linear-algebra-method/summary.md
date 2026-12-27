---
title: 本章小结
---

- 对关联向量$v_S \cdot v_T = \lvert S \cap T \rvert$（@eq:ldim-product）。关于交集的规则就变成关于$\mathbb{R}$或$\mathbb{F}_p$上内积的规则。
- $[n]$中大小为奇数、两两交集为偶数的集合族：至多$n$个（@thm:ldim-oddtown）。互不相同、大小为偶数、两两交集为偶数的集合族：至多$2^{\lfloor n/2 \rfloor}$个（@thm:ldim-eventown）。
- $[n]$中互不相同的子集，若任意两个恰有$\lambda \ge 1$个公共元素，则至多$n$个（@thm:ldim-fisher）。
- $K_n$的边不能分成少于$n - 1$个二部完全图（@thm:ldim-graham-pollak）。
- $\mathbb{R}^n$中只有两种距离的点集至多有$\binom{n+2}{2}$个点（@thm:ldim-two-distance）；当$n \ge 3$时，存在一个有$\binom{n+1}{2}$个点的这样的集合（@ex:ldim-pairs）。
- 一个在$[n]$中的$k$集族，其交集的大小为$s$，至多有$\binom ns$个成员（@thm:ldim-ray-chaudhuri-wilson）。同样的上界也适用于模素数$p$的$s$类，若$s \le k$成立且$k$类不是其中一类（@thm:ldim-frankl-wilson）。该上界在模6时不成立（@exr:ldim-mod-six）。
- $[p^3]$中大小为$p^2 - 1$的集合给出一个显式图，有$N$个顶点，不含多于$t$个顶点的团或独立集，其中$\log N$约为$\frac14 (\log t)^2 / \log \log t$（@thm:ldim-ramsey，@eq:ldim-ramsey-growth）。
- 对每个$d \ge 1325$，$\mathbb{R}^d$中都有某个有限集不能分成$d + 1$个直径更小的集合（@thm:ldim-borsuk）。$d = 1325$的集合来自$p = 13$和映射$x \mapsto x \otimes x$，它至少需要1562个部分。
- 对每个满足$0 < c < \frac12 (1 + \sqrt 2)$的$c$和所有大的$n$，都有$\chi(\mathbb{R}^n) \ge c^n$（@thm:ldim-chromatic-space）。
- 若$\lvert A_i \rvert = a$、$\lvert B_i \rvert = b$、$A_i \cap B_i = \emptyset$，且对$i < j$有$A_i \cap B_j \ne \emptyset$，则（有序）对至多有$\binom{a+b}{a}$个（@thm:ldim-skew-bollobas）。所以一个有$n \ge r$个顶点的弱$K_r$-饱和图至少有$\binom n2 - \binom{n-r+2}{2}$条边，而且这个边数可以达到（@cor:ldim-weak-saturation）。
- 消元法在 $\mathbb{F}_p$（@alg:ldim-rank）上求得秩，它是整数矩阵在 $\mathbb{Q}$ 上秩的一个下界。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $v_S$ | 集合$S \subseteq [n]$的关联向量 | @sec:ldim-oddtown |
| $x \cdot y$ | 任意域上的标量积$\sum_i x_i y_i$ | @sec:ldim-oddtown |
| $U^{\perp}$ | 所有满足$x \cdot y = 0$（对一切$x \in U$）的$y$构成的空间 | @sec:ldim-oddtown |
| $J$ | 全部元素为1的矩阵 | @sec:ldim-oddtown |
| $N_i$ | $i$-集与一个族的关联矩阵 | @sec:ldim-intersections |
| $G_p$ | $[p^3]$的$(p^2-1)$-子集上的图 | @sec:ldim-ramsey |
| $x_A$ | 半集的符号向量 $A$ | @sec:ldim-borsuk |
| $x \otimes x$ | 所有乘积的向量 $x_i x_j$ | @sec:ldim-borsuk |
| $\chi(\mathbb{R}^n)$ | 空间的色数 | @sec:ldim-borsuk |
