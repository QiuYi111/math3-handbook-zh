---
title: 颜色的随机划分
---

在列表着色中，每个顶点$v$有自己的允许颜色列表$L(v)$，相邻的顶点颜色不同。选择数$\operatorname{ch}(G)$是最小的$k$，使得当每个顶点分到的列表大小为$k$时，图$G$都有这样的着色。二部图的色数至多为2，但D3表明它的选择数可以很大（@thm:lcol-bipartite-not-choosable）。本节求出$\operatorname{ch}(K_{n,n})$，误差因子为$1 + o(1)$。

## 上界

在$K_{n,n}$中，每个左顶点都与每个右顶点相邻。因此，一个着色是合法的，当且仅当没有颜色同时用于两侧。这提示我们首先决定哪些颜色可以用于左侧，哪些可以用于右侧。

::: theorem thm:fmm-list-knn (Erdős、Rubin 和 Taylor) {lean="none: list colorings are not in Mathlib, and the proof needs a random split of the colors"}
设$k \ge 1$且$n < 2^{k-1}$。则$K_{n,n}$是 k-可选的。所以对每个$n \ge 1$都有$\operatorname{ch}(K_{n,n}) \le \log_2 n + 2$。
:::

::: proof
设$L$给每个顶点分配至少含$k$种颜色的列表。把列表缩短只会让着色更难找，所以可假设每个列表恰有$k$种颜色。对所有列表的并集中的每一种颜色，独立地抛一枚均匀硬币，决定把它分到左边还是右边。如果左顶点的列表里没有颜色分到左边，就称它为坏顶点；如果右顶点的列表里没有颜色分到右边，也称之为坏顶点。每个顶点是坏顶点的概率为$2^{-k}$。设$X$为坏顶点的个数。由@eq:fmm-mean-count，
$$
\mathbb{E} X = 2n \, 2^{-k} < 1.
$$
由@eq:fmm-first-moment可知，某种划分没有坏顶点。给每个左顶点选它列表里分到左边的一种颜色，给每个右顶点选它列表里分到右边的一种颜色。相邻的两个顶点位于不同侧，所以颜色不同。这是一个合法的$L$-着色。

对于第二个结论，设$k = \lfloor \log_2 n \rfloor + 2$。则$2^{k-1} = 2 \cdot 2^{\lfloor \log_2 n \rfloor} > n$，所以$\operatorname{ch}(K_{n,n}) \le k \le \log_2 n + 2$。
:::

这个证明给出一个快速的随机算法：不断随机划分，直到找到一次可行。每次划分成功的概率至少为$1 - 2n 2^{-k}$。包`examples/D4/propertyb`中的函数`Split`实现这一点。

@fig:fmm-list给出了定理边缘的一个情形。对于$K_{4,4}$，顶点列表有3种颜色，坏顶点数的平均值为$8/8 = 1$，所以证明什么也得不到。不过，6种颜色的64种划分中仍有19种没有坏顶点。

::: figure fig:fmm-list {fig=d4-fmm-list width=0.95}
$K_{4,4}$中颜色的随机划分，列表为取自$\{0, \dots, 5\}$的3种颜色。（a）左侧列表为$\{0,1,2\}$、$\{0,3,4\}$、$\{1,3,5\}$、$\{2,4,5\}$，右侧列表为$\{0,1,3\}$、$\{0,2,5\}$、$\{1,4,5\}$、$\{2,3,4\}$，划分把$0, 1, 2$分到左边。每个顶点在这一侧找到一种颜色，得到左侧的颜色$0, 0, 1, 2$和右侧的颜色$3, 5, 4, 3$。（b）64种划分按坏顶点个数统计：分别为19、30、13、0和2种，对应0到4个坏顶点。平均值（虚线）恰为1。
:::

## 下界

不具有性质B的超图给出了能让每种划分都失败的列表。

::: proposition prop:fmm-list-lower (超图的列表) {lean="none: needs list colorings, which are not in Mathlib"}
设$H$是$k$-一致超图，有$m$条边且不具有性质B。则$K_{m,m}$不是$k$-可选的。所以对每个$n \ge m(k)$都有$\operatorname{ch}(K_{n,n}) > k$。
:::

::: proof
设$E_1, \dots, E_m$是$H$的边，用$H$的点作为颜色。给第$i$个左顶点$u_i$、第$i$个右顶点$w_i$分配列表$E_i$。假设$c$是合法着色，且对所有$i$都有$c(u_i), c(w_i) \in E_i$，并设$R$是左侧所用颜色的集合。

每条边$E_i$都包含颜色$c(u_i) \in R$。每个右顶点$w_j$都与所有左顶点相邻，所以$c(w_j) \notin R$，于是$E_j$含有$R$之外的一个点。那么，把$H$中点为$R$的点染红、其余染蓝的这个着色没有单色边，这与$H$的选取矛盾。因此不存在来自这些列表的合法着色。

对于$n \ge m(k)$，图$K_{n,n}$包含$K_{m(k),m(k)}$。给这个子图的顶点分配上述列表，给其余顶点分配任意$k$种颜色。若从这些列表能对$K_{n,n}$合法着色，也就给这个子图着了色。所以$K_{n,n}$不是$k$-可选的。
:::

完全的$k$-均匀超图在$2k - 1$个点上给出了D3的例子，即$K_{m,m}$与$m = \binom{2k-1}{k}$（@thm:lcol-bipartite-not-choosable）。在@prop:fmm-m3的情形下，芬诺平面给出的$k = 3$更好：$K_{7,7}$不是3-可选的，而D3需要$K_{10,10}$。

## $K_{n,n}$的列表染色数

现在把这两个界合在一起。由@thm:fmm-property-b-upper，得$m(k) < k^2 2^k$。对给定的较大$n$，取满足$k^2 2^k \le n$的最大整数$k$。那么$n \ge m(k)$，而由@prop:fmm-list-lower得$\operatorname{ch}(K_{n,n}) > k$。由于$(k+1)^2 2^{k+1} > n$，可得$k + 1 + 2\log_2(k + 1) > \log_2 n$，因此当$n$很大时$k \ge \log_2 n - 3 \log_2 \log_2 n$。代入@thm:fmm-list-knn，
$$
\log_2 n - 3 \log_2 \log_2 n < \operatorname{ch}(K_{n,n}) \le \log_2 n + 2,
$$
于是 $\operatorname{ch}(K_{n,n}) = (1 + o(1)) \log_2 n$。这回答了 D3 在 @thm:lcol-bipartite-not-choosable[@erdos1979] 之后留下的问题。

::: check chk:fmm-list
1. @thm:fmm-list-knn给出了$\operatorname{ch}(K_{3,3})$的什么界？
2. 在证明@thm:fmm-list-knn时，为什么可以将每一份列表缩减为恰好$k$种颜色？
3. 在@fig:fmm-list中，哪些颜色划分有4个坏顶点？
:::
