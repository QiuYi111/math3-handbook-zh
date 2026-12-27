---
title: 可接受序列
---

设$T$为非空集合，带有距离$d$，如第10章所述。对有限集合$V \subseteq T$，记$d(t, V) = \min_{s \in V} d(s, t)$。

::: definition def:gnc-gamma (可接受序列和$\gamma_2$) {lean="none: a new tie, planned for this chapter"}
$T$的一个**容许序列**是$T$的一个子集列$T_0 \subseteq T_1 \subseteq T_2 \subseteq \cdots$，满足
$$ \lvert T_0 \rvert = 1 , \qquad 1 \le \lvert T_n \rvert \le 2^{2^n} \quad (n \ge 1) . $$
$T$的**$\gamma_2$泛函**是数
$$ \gamma_2(T, d) = \inf \, \sup_{t \in T} \, \sum_{n=0}^\infty 2^{n/2} d(t, T_n) \in [0, \infty] , $$ {#eq:gnc-gamma}
其中下确界取遍$T$的所有容许序列。
:::

指标$2$属于尾部$e^{-u^2}$。由$2^{2^n} \cdot 2^{2^n} = 2^{2^{n+1}}$可知，第$n + 1$层有足够空间容纳第$n$层的所有对，而指标平移$1$只需付出因子$\sqrt2$的代价。@fig:gnc-sequence展示了一个带有细长部分的区域的初始集合。

::: figure fig:gnc-sequence {fig=p8-gnc-sequence width=1.0 panels=3}
平面区域的一个容许序列中的集合$T_0$、$T_1$和$T_2$，分别有$1$、$4$和$16$个点。每条线段连接区域中的一个小点到相应集合中最近的点。图中只显示了该区域的部分点。
:::

若$T_0 = \{t_0\}$，则和的第$n = 0$项为$d(t, t_0)$。两点间的距离至多是它们到$t_0$的距离之和，所以
$$ \Delta(T) \le 2 \, \gamma_2(T, d) . $$ {#eq:gnc-diameter}
如果所有距离都是 $0$，那么 $\gamma_2(T, d) = 0$。

## 上界

::: theorem thm:gnc-upper (用通用链式方法给出界) {lean="none: it needs the sub-Gaussian norm, which Mathlib does not have"}
设$(X_t)_{t \in T}$对距离$d$具有子高斯增量，常数为$K$。则
$$ \mathbb{E} \sup_{s, t \in T} \lvert X_s - X_t \rvert \le 7 K \, \gamma_2(T, d) . $$ {#eq:gnc-upper-pairs}
若过程是中心化的，则
$$ \mathbb{E} \sup_{t \in T} X_t \le 3.5 \, K \, \gamma_2(T, d) . $$ {#eq:gnc-upper}
若@eq:chn-exponential成立，则在两个界中$K$可以用$\sqrt2$代替。
:::

对于一个无限的$T$，在@eq:gnc-upper-pairs中的上确界遵循规则@eq:chn-sup-finite：左边是$T$的所有有限子集上均值的上确界。对于可分过程，它是上确界的均值。

思路：第$n$层至多有$2^{(3/2) 2^n}$条链接，而阈值中的因子$2^{n/2}$以一个共同的因子$u$对所有$n$都超过这个数。

::: proof
可设$\gamma_2(T, d) < \infty$。取一个容许序列，使$S = \sup_t \sum_n 2^{n/2} d(t, T_n) < \infty$。对$t \in T$，取$T_n$中的一点$\pi_n(t)$，使$d(t, \pi_n(t)) = d(t, T_n)$。于是对所有$t$都有$\pi_0(t) = t_0$。

*好事件。*设$u > 0$。第$n \ge 1$层的一条链接是一个对$(v, w) \in T_n \times T_{n-1}$。这样的对至多有$2^{2^n} \cdot 2^{2^{n-1}} = 2^{(3/2) 2^n}$个。由@thm:sgv-equivalence
$$ \mathbb{P}\big( \lvert X_v - X_w \rvert > u K 2^{n/2} d(v, w) \big) \le 2 e^{-u^2 2^n} . $$
对$d(v, w) = 0$，这成立是因为$X_v = X_w$几乎必然成立。因此，某个层次某条链接的某条不等式不成立的概率至多为
$$ G(u) = 2 \sum_{n=1}^\infty 2^{(3/2) 2^n} e^{-u^2 2^n} = 2 \sum_{n=1}^\infty \exp\Big( - 2^n \big( u^2 - \tfrac32 \log 2 \big) \Big) . $$ {#eq:gnc-failure}

*一个点。*假设没有链接失效。对$t \in T$和$m \ge 1$
$$ \lvert X_{\pi_m(t)} - X_{t_0} \rvert \le \sum_{n=1}^m \lvert X_{\pi_n(t)} - X_{\pi_{n-1}(t)} \rvert \le u K \sum_{n=1}^m 2^{n/2} \big( d(t, T_n) + d(t, T_{n-1}) \big) \le (1 + \sqrt2) \, u K S , $$ {#eq:gnc-chain}
因为$2^{n/2} = \sqrt2 \cdot 2^{(n-1)/2}$。右边不依赖于$t$或$m$。

*极限。*当$d(t, T_m) \le 2^{-m/2} S$时，有$\mathbb{P}( \lvert X_t - X_{\pi_m(t)} \rvert > 2^{-m/4} K S ) \le 2 \exp(-2^{m/2})$。由@thm:borel-cantelli-first，对每个固定的$t$，$X_{\pi_m(t)} \to X_t$几乎必然成立。

*均值。*设$F \subseteq T$有限，并设$Z = \max_{t \in F} \lvert X_t - X_{t_0} \rvert$。由最后两步得$\mathbb{P}(Z > (1 + \sqrt2) u K S) \le \min(1, G(u))$。数值积分给出
$$ \mathbb{E} Z \le (1 + \sqrt2) K S \int_0^\infty \min(1, G(u)) \, du < 3.4 \, K S . $$
对$s, t \in F$，有$\lvert X_s - X_t \rvert \le 2Z$。在中心化情形下，$\mathbb{E} \max_F X_t = \mathbb{E} \max_F (X_t - X_{t_0}) \le \mathbb{E} Z$。先对$F$取上确界，再对容许序列取下确界。

若@eq:chn-exponential成立，则Chernoff界给出证明中的尾部界，其中用$\sqrt2$代替$K$。
:::

对@ex:gnc-first-points中的点，这给出$\mathbb{E} \max_k X_k \le 3.5 \cdot \sqrt2 \cdot 5.8 < 29$，对所有$n$成立。由@prop:chn-gap的并界得到$2.1$。

如同@thm:chn-tails中那样，大偏差只需付出直径的代价。

::: corollary cor:gnc-tail (尾部与二阶矩) {lean="none: it rests on thm:gnc-upper"}
设$(X_t)_{t \in T}$为可分过程，对距离$d$具有子高斯增量，常数为$K$，并设$\gamma_2(T, d) < \infty$，$Y = \sup_{s, t} \lvert X_s - X_t \rvert$。对每个$u \ge 0$，除概率至多为$2 e^{-u^2}$的例外情况外，
$$ Y \le 9 K \big( \gamma_2(T, d) + u \, \Delta(T) \big) . $$ {#eq:gnc-tail}
此外，$( \mathbb{E} Y^2 )^{1/2} \le 40 K \, \gamma_2(T, d)$。
:::

前几层的链接，其中$2^n < u^2$，用一个来自$t_0$的链接代替（@exr:gnc-tail）。

## 与熵积分的比较

::: proposition prop:gnc-dudley ($\gamma_2$被熵积分所界住) {lean="none: a tie would need covering numbers with open balls"}
对每个非空集合$T$，带有距离$d$
$$ \gamma_2(T, d) \le 9 \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$
:::

证明是@exr:gnc-dudley。所以，在不计常数因子的意义下，@thm:chn-dudley蕴含@thm:gnc-upper。由@ex:gnc-first-points，逆命题不成立。

::: example ex:gnc-equal ($N$个距离相等的点)
设$T$有$N \ge 2$个点，且任意两点间的距离都是$a$。熵积分为$a \sqrt{\log N}$。在第$0$层以及之后满足$2^{2^n} < N$的每一层中，都有某个点到$T_n$的距离为$a$。因此，$\gamma_2(T, d)$等于$a$乘以$2^{n/2}$在这些层次上的和，其阶为$a \sqrt{\log N}$（@exr:gnc-equal）。对$a = \sqrt2$，具有这些距离的高斯过程是$g_1, \ldots, g_N$。对$N = 1{,}000$，熵积分为$3.72$，$\gamma_2(T, d) = 10.24$，$\mathbb{E} \max_i g_i = 3.24$。
:::

::: example ex:gnc-tree (各叶子深度不同的树)
设$h \ge 1$。一棵树有内节点$v_0, \ldots, v_h$，且$v_{k+1}$是$v_k$的子节点。此外，$v_k$有$2^{2^k}$个叶子作为子节点，而$v_h$再多一个叶子$x$。设$T$为所有叶子的集合。若两个叶子从根出发的路径在$v_k$处分开，则它们之间的距离为$2^{-k/2}$。

设$T_0 = \{x\}$，且对$n \ge 1$，令$T_n$包含$x$以及$v_0, \ldots, v_{n-1}$的叶子。则$\lvert T_n \rvert \le 1 + 2^{2^0} + \cdots + 2^{2^{n-1}} \le 2^{2^n}$。一个属于$v_k$的叶子到$x$的距离为$2^{-k/2}$，且它属于$T_n$当且仅当$n > k$。所以它的和为$\sum_{n \le k} 2^{n/2} \, 2^{-k/2} < 3.42$。因此，对每个$h$，$\gamma_2(T, d) < 3.42$。由@eq:gnc-diameter，它至少为$\frac12$，所以任何序列都不能比它好超过因子$7$。熵积分随$h$增长：对$2^{-k/2} < \varepsilon \le 2^{-(k-1)/2}$，$v_{k-1}$的每个叶子都需要它自己的球。所以每个$k \le h$至少增加$\sqrt{\log 2} \, (1 - 2^{-1/2}) = 0.24$。
:::

@fig:gnc-two-sums展示了本例中的数$2^{n/2} d(t, T_n)$。熵界把各列的最大值相加。通用链式方法取最大的行和。

::: figure fig:gnc-two-sums {fig=p8-gnc-two-sums width=0.8}
表中是@ex:gnc-tree中各叶子$t$属于$v_k$的数$2^{n/2} d(t, T_n)$，其中$h = 3$。表的下方是各列的最大值，其和为$4$。右边是各行之和，其中最大者为$2.56$。
:::

## 划分

第12.5节的下界把$T$分割成越来越小的集合。为此，下面的形式更好。$T$的一个*容许划分序列*是$T$的划分$\mathcal{A}_0, \mathcal{A}_1, \ldots$，满足$\mathcal{A}_0 = \{T\}$和$\lvert \mathcal{A}_n \rvert \le 2^{2^n}$，并且$\mathcal{A}_{n+1}$的每一块都包含在$\mathcal{A}_n$的一块中。记$A_n(t)$为$\mathcal{A}_n$中包含$t$的那一块。

::: proposition prop:gnc-partitions (点与划分) {lean="none: a tie is possible after the one for def:gnc-gamma"}
存在一个通用常数$C$，使得
$$ \gamma_2(T, d) \le \inf \, \sup_{t \in T} \, \sum_{n=0}^\infty 2^{n/2} \Delta(A_n(t)) \le C \, \gamma_2(T, d) , $$ {#eq:gnc-partitions}
其中下确界取遍$T$的所有容许划分序列。
:::

对于左边的不等式，在每一块中选一个点。$\mathcal{A}_n$中包含所选点$s$的那一块被$\mathcal{A}_{n+1}$的块细分，而包含$s$的那一块保留$s$。因此被选集合增大，并且$d(t, T_n) \le \Delta(A_n(t))$。右边的不等式是@exr:gnc-partitions。

::: check chk:gnc-gamma
1. 求直线上三个点$0, 1, 3$的$\gamma_2(T, d)$。
2. 在@thm:gnc-upper的证明中，$\lvert T_n \rvert \le 2^{2^n}$用在哪里？对$\lvert T_n \rvert \le 2^{4^n}$，哪里会失败？
:::
