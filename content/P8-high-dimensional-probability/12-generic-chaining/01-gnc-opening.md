---
title: 每个点一个网
---

再考虑点 $t_k = e_k/\sqrt{1 + \log k}$ 和过程 $X_k = \langle g, t_k \rangle$。由 @prop:chn-gap 知，$\sup_k \lvert X_k \rvert$ 的均值至多为 $2.1$，且熵积分无穷大。我们寻找链式方法失效的步骤。设 $a_k = \lvert t_k \rvert = 1/\sqrt{1 + \log k}$。

## 给定大小的网

第十章固定了网的半径并计算其点数。现在我们固定点的数量并测量距离。第$m$层得到一个集合$T_m$，其中最多包含$2^{2^m}$个点。对长度为$\delta$的$2^{2^m}$条链应用并集界，代价约为$\delta \, 2^{m/2}$。因此，经过最接近$t$的点的链，其代价至多为（差一个常数因子）
$$ \sum_{m \ge 0} 2^{m/2} d(t, T_m) , \qquad d(t, T_m) = \min_{s \in T_m} d(s, t) . $$ {#eq:gnc-one-point}
在@thm:chn-dudley的证明中，每一层的最长链节出现在这个和中。因此该界具有如下大小
$$ \sum_{m \ge 0} \sup_{t} 2^{m/2} d(t, T_m) . $$ {#eq:gnc-sup-inside}
这个数能比@eq:gnc-one-point在$t$上的上确界大得多吗？

::: example ex:gnc-first-points (前$n$个点)
设$T_0 = \{t_n\}$。对于$m \ge 1$，令$T_m$包含$t_n$以及前$2^{2^m} - 1$个点，或者如果点数更少则包含所有点。

一个点。设$2 \le k < n$。若$t_k \notin T_m$，则$k \ge 2^{2^m}$，所以$2^m \le \log_2 k$。点$t_k$到点$T_m$的距离至多为$\lvert t_k - t_n \rvert \le \sqrt2 \, a_k$。对所有满足$2^m \le \log_2 k$的$m$求和，$2^{m/2}$之和至多为$\frac{\sqrt2}{\sqrt2 - 1} \sqrt{\log_2 k}$。因此
$$ \sum_{m \ge 0} 2^{m/2} d(t_k, T_m) \le \frac{2}{\sqrt2 - 1} \cdot \sqrt{\frac{\log k}{\log 2 \, (1 + \log k)}} < 5.8 . $$ {#eq:gnc-first-points}
对于$k = 1$，只剩下一项$m = 0$，且它至多为$\sqrt2$。对于$k = n$，所有项都是$0$。因此，界$5.8$对每个点和每个$n$都成立。

*同时考虑所有点。*设$V_0, V_1, \ldots$为这些点的任意一组集合，满足$\lvert V_m \rvert \le 2^{2^m}$。若$2^{2^m} < n$成立，则某个$k \le 2^{2^m} + 1$满足$t_k \notin V_m$，且它到其他每个点的距离都大于$a_k$。因此，@eq:gnc-sup-inside中第$m$层的项至少为$2^{m/2} (1 + \log(2^{2^m} + 1))^{-1/2} \ge 0.69$。这些层次的数量为$\log \log n$阶。所以，对任意选取的集合组，当$n$时，和@eq:gnc-sup-inside趋于$\infty$。
:::

@fig:gnc-opening展示了这两个和。靠近$M$的层次承担了$k \approx 2^{2^M}$的点的大部分代价。

靠近$0$的点是必要的。如果$T_m$中只有前$2^{2^m}$个点，那么每个点的贡献至少约为$2^{-m/2}$。因此，在$t_k$之前的每一层都至少需要常数代价，而$t_k$的和以$\log \log k$的速度增长。

## 两步的顺序

并界对所有层次的所有链接同时成立，只有一个小概率的例外情况。在例外情况之外，我们加上一个点$t$的链接。只有在这之后，我们才对$t$取上确界。这个顺序就是**通用链式方法**。

对每个集合$T$，我们现在可以问：哪个集合序列$T_m$使@eq:gnc-one-point的上确界最小？这个值从上方给出$\mathbb{E} \sup_t X_t$的界，最多相差一个常数。这对高斯过程总是成立吗？Talagrand于1987年证明了确实如此。

::: check chk:gnc-opening
1. 在@ex:gnc-first-points中，当$n = 100$时，哪些点属于$T_1$，哪些点属于$T_2$？
2. 当$n = 100$时，计算$t_1$和$t_4$各自的和@eq:gnc-one-point。
:::
