---
title: 大围长与大色数
---

一个围长较大的图在每个顶点附近看起来像一棵树：当围长大于$2r + 1$时，以该顶点为中心、半径为$r$的球是一棵树。树只需要两种颜色。1959 年，P. Erdős 证明：一个图可以在每个顶点附近都像树一样，却仍需要很多种颜色[@erdos1959]。他的证明兑现了 D1 第 13 章笔记中的承诺。证明使用随机图，只用到了 D1 第 15 章中的有限概率。

::: theorem thm:vcol-erdos-girth (Erdős 关于围长与色数的定理）{lean="none: Mathlib 有随机图 G(V, p), but not the bounds on short cycles and independent sets in it"}
对所有整数$k \ge 1$和$g \ge 3$，都存在一个围长大于$g$且色数大于$k$的图。
:::

## 随机图

固定$n$和一个数$p$，满足$0 < p < 1$。令$N = \binom{n}{2}$。空间$\mathcal{G}(n, p)$由顶点集$\{1, \dots, n\}$上的全部$2^N$个图组成，其中有$m$条边的图的权重为
$$ p^m (1 - p)^{N - m} . $$
可以想象对每一对顶点抛一次硬币，使这对顶点成为边的概率为$p$。由二项式定理，所有权重之和为$(p + (1 - p))^N = 1$，所以这是一个像 D1 中那样的有限概率空间。

::: lemma lem:vcol-random-pairs (随机图中的固定点对）{lean="none: Mathlib 有随机图 G(V, p) and the probability of one graph, but not the probability that all pairs of a set are edges"}
设$F$是$f$个顶点对的集合。在$\mathcal{G}(n, p)$中，所有$F$对都是边的概率是$p^f$，而$F$中没有一对是边的概率是$(1 - p)^f$。
:::

::: proof
包含$F$中所有对的图，就是$F$再添上其余$N - f$对中的一组$E'$。它的权重是$p^f \cdot p^{\lvert E' \rvert} (1 - p)^{N - f - \lvert E' \rvert}$。对所有$E'$求和，得到$p^f (p + 1 - p)^{N - f} = p^f$。第二个结论的证明类似。
:::

## 证明

证明思路分为两步。第一步，取具有适当$p$的随机图，它以正概率只含少量短圈，并且没有大的独立集。第二步，从每个短圈中删去一个顶点。这就是[删除法]{.idx}。@fig:vcol-girth用小例子展示了第二步。

::: figure fig:vcol-girth {fig=d3-vcol-girth width=1.0}
在含 14 个顶点且$p = 0.2$的随机图上使用删除法。(a) 粗边构成 3-圈和 4-圈，每个这样的圈上选定一个空心顶点。(b) 去掉这些空心顶点后，图的围长为 5。
:::

::: proof
固定一个数$\theta$，满足$0 < \theta < 1/g$，并令$p = n^{\theta - 1}$。我们取$n$足够大，并在每一步中说明它必须有多大。

*短圈。* 设$X$为随机图中长度不超过$g$的圈的个数。长度为$i$的圈在$K_n$中由一串$i$个不同顶点给出，所以$K_n$中这样的圈至多有$n^i$个。由@lem:vcol-random-pairs，每个圈出现在随机图中的概率是$p^i$。由期望的线性性（@thm:linearity-expectation-finite，形式如@eq:dp-count-mean），
$$ \mathbb{E}[X] \le \sum_{i=3}^{g} n^i p^i = \sum_{i=3}^{g} n^{\theta i} \le g \, n^{\theta g} . $$
由马尔可夫不等式（@prop:dp-markov），
$$ \mathbb{P}\left( X \ge \frac{n}{2} \right) \le \frac{2 \, \mathbb{E}[X]}{n} \le 2 g \, n^{\theta g - 1} . $$
由于$\theta g < 1$，右边趋于 0。所以当$n$很大时，它小于$1/2$。

*独立集。* 令$a = \lceil 3 \ln n / p \rceil$，并设$Y$为大小为$a$的独立集的个数。如果$a$个顶点的所有$\binom{a}{2}$对都不是边，那么这个顶点集是独立集。利用@lem:vcol-random-pairs、$\binom{n}{a} \le n^a$和$1 - p \le e^{-p}$，
$$ \mathbb{E}[Y] = \binom{n}{a} (1 - p)^{\binom{a}{2}} \le n^a e^{-p a (a - 1)/2} = \left( n \, e^{-p (a - 1)/2} \right)^a . $$
这里$p(a - 1)/2 \ge (3 \ln n - p)/2 \ge \tfrac{3}{2} \ln n - \tfrac{1}{2}$，所以底数至多为$e^{1/2} n^{-1/2}$。当$n \ge 3$时，底数小于 1，因此$\mathbb{E}[Y] \le e^{1/2} n^{-1/2}$，并且当$n$很大时，它小于$1/2$。由马尔可夫不等式，$\mathbb{P}(\alpha \ge a) = \mathbb{P}(Y \ge 1) \le \mathbb{E}[Y] < 1/2$。

*删除。* 两个坏事件各自的概率都小于$1/2$，所以存在正概率使两者都不发生。固定一个图$G$，满足$X < n/2$和$\alpha(G) < a$。从每个长度不超过$g$的圈中删去一个顶点。剩下的图$G'$有多于$n/2$个顶点，且不含长度不超过$g$的圈。$G'$在$G$中仍是独立集，所以$\alpha(G') < a$。由@eq:vcol-bounds，
$$ \chi(G') \ge \frac{\lvert V(G') \rvert}{\alpha(G')} > \frac{n/2}{a} \ge \frac{n}{2 (3 n^{1 - \theta} \ln n + 1)} \ge \frac{n^\theta}{8 \ln n} , $$
其中最后一步在$n \ge 3$时成立。右边趋于无穷，所以当$n$很大时，它大于$k$。于是$G'$的围长大于$g$，且$\chi(G') > k$。
:::

当$n$很大时，$\mathcal{G}(n, p)$中的大多数图都能给出好的$G'$，但证明并未说明如何构造它。

::: remark rem:vcol-local-global (着色不是局部性质)
在围长大于$2r + 1$的图中，每个半径为$r$的球都是树，因而可用 2 种颜色着色。但由@thm:vcol-erdos-girth，整个图可能需要超过$k$种颜色。所以任何局部信息都不能决定色数。
:::

::: check chk:vcol-erdos-girth
1. 证明中哪里用到了$\theta < 1/g$？
2. 为什么证明中删去的是顶点而不是边？如果删去边，可能出现什么问题？
3. 为什么证明中把两个事件的概率都降到小于$1/2$，而不是小于 1？
:::
