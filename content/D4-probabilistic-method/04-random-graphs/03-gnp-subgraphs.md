---
title: 子图的阈值
---

$G(n, p)$中三角形的平均数量约为$n^3 p^3 / 6$，第三章利用方差求出了$K_4$的阈值$n^{-2/3}$。对于一般图$H$，平均值可能造成误导，正确的量是$H$中最稠密部分的密度。

## 密度与平衡图

一个图 $H$ 有 $v_H$ 个顶点和 $e_H$ 条边。

::: definition def:gnp-max-density (最大密度)
设 $H$ 是一个包含 $v_H \ge 1$ 的图。它的*密度*是 $d(H) = e_H / v_H$，它的*最大密度*是
$$ m(H) = \max \Big\{ \frac{e_{H'}}{v_{H'}} : H' \subseteq H, \ v_{H'} \ge 1 \Big\} . $$ {#eq:gnp-max-density}
:::

::: lean def:gnp-max-density
:::

所以 $m(H) \ge d(H)$，以及 $m(H)$ 是在非空顶点集 $S$ 上最大的 $e_H(S)/\lvert S \rvert$，其中 $e_H(S)$ 是集合 $S$ 内部的边数。

::: definition def:gnp-balanced (平衡图与严格平衡图)
设$H$是一个至少包含一条边的图。

1. $H$是一个**平衡图**，如果$m(H) = d(H)$，也就是说，没有子图的密度大于$H$。
2. $H$是**严格平衡图**，如果$d(H') < d(H)$对每一个子图$H' \ne H$满足$v_{H'} \ge 1$。
:::

::: lean def:gnp-balanced
:::

::: example ex:gnp-balanced-families (树、环与完全图)
这三个家庭是严格平衡的。

1. 一棵有 $k \ge 2$ 个顶点的树 $T$ 有 $d(T) = (k - 1)/k$ 条边。一个含 $j < k$ 个顶点的真子图最多有 $j - 1$ 条边，且为 $(j - 1)/j < (k - 1)/k$；当顶点数为 $j = k$ 时，边数更少。
2. 一个环$C_k$有$d(C_k) = 1$。一个包含$j$个顶点的恰当子图是森林，其密度至多为$(j - 1)/j < 1$。
3. $K_k$与$k \ge 2$有$d(K_k) = (k - 1)/2$。一个包含$j < k$个顶点的子图其密度至多为$(j - 1)/2 < (k - 1)/2$；具有$j = k$的真子图边数更少。
:::

## 子图的阈值

$H$的一个副本是与$H$同构的子图。如果$H$有$a_H$个自同构，那么$K_n$中的每一个副本都来源于$a_H$的$V(H) \to [n]$个单射映射，因此$K_n$包含
$$ N_H = \frac{n^{\underline{v_H}}}{a_H} $$
个副本，其中$n^{\underline{v}} = n (n - 1) \cdots (n - v + 1)$。对于$n \ge 2 v_H$，每个因子至少为$n/2$，且$a_H \le v_H!$，所以
$$ \frac{n^{v_H}}{2^{v_H} \, v_H!} \le N_H \le n^{v_H} . $$ {#eq:gnp-copies-count}
设$X_H$为$G(n, p)$中$H$的个数。则$\mathbb{E} X_H = N_H \, p^{e_H}$。

::: theorem thm:gnp-subgraph-threshold (子图的阈值) {lean="none: G(n, p) 中子图计数的第一矩与第二矩")`; the proof is long"}
设$H$是一个至少包含一条边的图，且设$m = m(H)$。则$n^{-1/m}$是性质“$G(n, p)$包含$H$的一个副本”的阈值函数：

1. 如果 $p \, n^{1/m} \to 0$，那么 $\mathbb{P}(X_H > 0) \to 0$；
2. 如果 $p \, n^{1/m} \to \infty$，那么 $\mathbb{P}(X_H > 0) \to 1$。
:::

::: proof
这里$p \, n^{1/m} \to 0$或$\infty$成立当且仅当$n p^m$成立。

第一部分，一阶矩。设 $H' \subseteq H$ 具有 $e_{H'} = m \, v_{H'}$。$H$ 的一个副本包含 $H'$ 的一个副本，因此由 @thm:markov-inequality 和 @eq:gnp-copies-count 可得，
$$ \mathbb{P}(X_H > 0) \le \mathbb{P}(X_{H'} > 0) \le \mathbb{E} X_{H'} \le n^{v_{H'}} p^{e_{H'}} = (n p^m)^{v_{H'}} \to 0 . $$

第二部分，二阶矩。把$X_H = \sum_A I_A$写成$K_n$中$A$个$H$的副本的和。如果$A$和$B$没有公共边，则$I_A$和$I_B$独立。否则协方差至多为$\mathbb{E}[I_A I_B]$。记$K$为公共边构成的图，
$$ \operatorname{Var} X_H \le \sum_{A, B \text{ share an edge}} \mathbb{E}[I_A I_B] = \sum_{A, B \text{ share an edge}} p^{2 e_H - e_K} . $$
设$s \ge 2$为公共顶点的个数。$K$是$H$的一个子图，其顶点数至多为$s$，因此为$e_K \le m s$和$p^{-e_K} \le p^{-ms}$。

由$v = v_H$知，有$N_H$种$A$的选择，因而至多有$\binom{v}{s} n^{v - s}$个$B$的顶点集，每个顶点集至多有$v!$个副本。由@thm:chebyshev-inequality知，
$$ \mathbb{P}(X_H = 0) \le \frac{\operatorname{Var} X_H}{(\mathbb{E} X_H)^2} \le \sum_{s = 2}^{v} \frac{N_H \binom{v}{s} n^{v - s} v! \, p^{2 e_H - ms}}{N_H^2 \, p^{2 e_H}} = \sum_{s = 2}^{v} \binom{v}{s} \frac{v! \, n^{v - s}}{N_H \, p^{ms}} . $$
对于$n \ge 2v$，由@eq:gnp-copies-count得$N_H \ge n^v / (2^v v!)$，其和至多为
$$ \sum_{s = 2}^{v} \binom{v}{s} \, 2^v (v!)^2 \, (n p^m)^{-s} \to 0 , $$
因为$v$是固定的且$n p^m \to \infty$。
:::

对于平衡图，阈值$n^{-v_H / e_H}$是$\mathbb{E} X_H$从0变为无穷大时所处的点。所以环在$1/n$处出现，有$k$个顶点的树在$n^{-k/(k - 1)}$处出现，$K_k$在$n^{-2/(k - 1)}$处出现。

::: example ex:gnp-unbalanced (非平衡图)
设$H$为@fig:gnp-density的图。则$d(H) = 4/3$且$m(H) = 3/2$，因此阈值为$n^{-2/3}$，即其$K_4$的阈值。在$p = n^{-0.7}$时，$H$的平均副本数为阶$n^6 p^8 = n^{0.4} \to \infty$。但$K_4$的平均数量为阶$n^4 p^6 = n^{-0.2} \to 0$，因此以高概率不存在$H$的副本。一个稀有的$K_4$携带约$(np)^2 = n^{0.6}$条悬挂路径。
:::

::: figure fig:gnp-density {fig=d4-gnp-density width=1}
(a) $H$是$K_4$加一条含两条边的路径。(b) 顶点集$S$对应的点$(\lvert S \rvert, e_H(S))$，以及斜率为$d(H) = 4/3$和$m(H) = 3/2$的直线；没有点位于第二条直线上方。
:::

::: pitfall pit:gnp-mean-count (平均值大不代表有副本)
$\mathbb{E} X \to \infty$并不推出$\mathbb{P}(X > 0) \to 1$：一个小概率事件可能带来很大的计数。在用平均值确定阈值之前，先检查是否有子图的密度比整个图更大。
:::

## 在阈值处

::: remark rem:gnp-poisson-copies (阈值处的泊松极限)
设$H$严格平衡，具有$v = v_H$和$e = e_H$，且设$p = c \, n^{-v/e}$带有常数$c > 0$。则$\mathbb{E} X_H \to \lambda = c^e / a_H$成立，且$X_H$依分布收敛于均值为$\lambda$的泊松分布。证明使用了@prop:gnp-factorial-moments，正如@prop:gnp-cycles-poisson对循环情形所做的一样；此处不予给出。若$H$不严格平衡，则极限未必是泊松分布。
:::

对于一个严格平衡的$H$，重叠的副本很少，因此这些副本的行为类似于独立的稀有事件。

::: check chk:gnp-subgraphs
1. 求 $m(H)$ 及具有 4 个顶点和 3 条边的路径 $P_4$ 的阈值。
2. $K_{2,3}$是否严格平衡？找出其出现的阈值。
3. 在$p = n^{-1/2}$处，$G(n, p)$是否以高概率包含一个$K_4$？是否包含一个$K_5$？
:::
