---
title: 黎曼不等式
---

第4.7节通过计算微分来寻找函数。我们重复这一计算，并追踪其中的损失部分。

## 具有零残差的微分

设$D = \sum_{i} n_i \, p_i$是$X$上的一个有效除子，包含不同的点$p_i$和$n_i \geq 1$。设$W(D)$是定义在$X$上的亚纯微分形式$\sigma$的集合，这些微分形式在$p_i$之外是全纯的，并且在每个$p_i$处满足两个条件：留数为$0$，且$\sigma$没有极点或至多有阶为$n_i + 1$的极点。微分形式$0$属于$W(D)$。对于$D = 0$，这等于$\Omega(X)$。若$f \in L(D)$，则$df \in W(D)$，因为$z^{-n}$的导数是$-n z^{-n - 1}$，而恰当微分形式的留数为零。

每一$\sigma \in W(D)$在$H^1(X; \mathbb{C})$中有一个类。如同@eq:hodg-smooth-representative，设$G_i$是$\sigma$在$p_i$附近的原函数，$\chi_i$是一个截断函数，在$p_i$附近满足$1$。则$\tilde\sigma = \sigma - \sum_i d(\chi_i G_i)$在$X$上是光滑且闭合的，类$[\tilde\sigma]$仅依赖于$\sigma$。其周期是$\sigma$沿避开$p_i$的环路的积分。

::: lemma lem:rroc-second-kind (计算微分) {lean="none: the proof needs differentials with given singularities and the count of harmonic differentials, which Mathlib does not have"}
设 $D \geq 0$。

1. $\dim W(D) = \deg D + g$.
2. 映射$d \colon L(D) \to W(D)$是线性的，核为$\mathbb{C}$，其像等于映射$W(D) \to H^1(X; \mathbb{C})$的核，$\sigma \mapsto [\tilde\sigma]$。
:::

::: proof
1. 对于$1 \leq m \leq n_i$，设$\sigma_{i, m}$是一个仅在$p_i$处有极点的微分，在以$p_i$（@thm:hodg-singularities）为中心的坐标图$z_i$中，其主部为$dz_i/z_i^{m + 1}$。设$\sigma \in W(D)$。它在$p_i$处的主部是$dz_i/z_i^{m + 1}$与$1 \leq m \leq n_i$的组合，因为留数为$0$。所以$\sigma - \sum c_{i, m} \sigma_{i, m}$在$X$上是全纯的，当且仅当选择一组特定的数值$c_{i, m}$。因此，$\deg D$个微分$\sigma_{i, m}$以及$\Omega(X)$的一个基构成$W(D)$的一个基。现在由@thm:hodg-dimension得$\dim \Omega(X) = g$。
2. $d$的核由常数构成。若$\sigma = df$与$f \in L(D)$，我们可取$G_i = f$在$p_i$附近。则$\tilde\sigma = d(f - \sum_i \chi_i G_i)$，且括号内的函数在$X$上是光滑的，因为它在每个$p_i$附近是$0$。所以$[\tilde\sigma] = 0$。反之，若$[\tilde\sigma] = 0$，则$\sigma = df$与$f \in L(D)$，由@thm:hodg-functions-exist证明的最后一步可得。
:::

::: theorem thm:rroc-riemann-inequality (黎曼不等式) {lean="none: the proof needs the meromorphic functions that the Hodge decomposition gives, and the genus, and Mathlib has neither"}
设$D$是亏格为$g$的紧黎曼曲面$X$上的有效除子。那么 **黎曼不等式**
$$ l(D) \geq \deg D + 1 - g $$ {#eq:rroc-riemann-inequality}
成立。更精确地说，如果$r(D)$是映射$W(D) \to H^1(X; \mathbb{C})$的秩，则
$$ l(D) = \deg D + 1 - g + (2g - r(D)) . $$ {#eq:rroc-inequality-rank}
:::

::: proof
由@lem:rroc-second-kind的第2部分可知，$l(D) - 1$是從$W(D)$到某線性映射的核的維度。由第1部分可知，它是$\deg D + g - r(D)$。這就是@eq:rroc-inequality-rank。由@thm:hodg-dimension、$\dim H^1(X; \mathbb{C}) = 2g$，所以$r(D) \leq 2g$。
:::

证明需要$D \geq 0$，因为$W(D)$仅在此时被定义。该不等式对每一个除子都成立，第6.3节证明了这一点。在此之前，我们仅将其用于有效除子。

::: example ex:rroc-torus-rank (环面上的秩)
设$X = \mathbb{C}/\Lambda$和$D = n [0]$。空间$W(0)$由$dz$张成，其周期是$\Lambda$中的元素，并非全部$0$。因此$r(0) = 1$，且@eq:rroc-inequality-rank得出$l(0) = 0 + 1 - 1 + (2 - 1) = 1$。对于$n \geq 1$，空间$W(n [0])$以$dz, \wp \, dz, \wp' \, dz, \dots, \wp^{(n - 1)} \, dz$为基。微分$\wp^{(k)} \, dz = d \wp^{(k - 1)}$具有$k \geq 1$，其类为$0$。没有任何组合$a \, dz + b \wp \, dz$与$(a, b) \neq (0, 0)$是恰当的，因为它的原函数将是一个仅有单极点的函数，或一个无奇点的非常数函数。所以$r(n [0]) = 2$对$n \geq 1$，且$l(n [0]) = n$。
:::

## 盈余永远不会增加

若$D \leq E$，则$W(D) \subseteq W(E)$，所以$r(D) \leq r(E)$。因此添加点时，@eq:rroc-excess的超额量$2g - r(D)$从不增加。对一个点$p$，这些数
$$ l(n p) - (n + 1 - g) , \qquad n = 0, 1, 2, \dots $$
构成一个永不增加、永不为负的整数序列。它从$l(0) - (1 - g) = g$开始，所以当$n$很大时它保持不变。在第 6.1 节的表格中，最终值是$0$，即当$n$很大时$l(np) = n + 1 - g$。等价地说，当$n$很大时，$W(n p)$中的微分具有所有可能的周期。我们还不知道这在每个曲面上是否成立。由黎曼–罗赫定理可知这是成立的，正如@prop:rroc-large-degree所示，而$n \geq 2g - 1$已经足够。

::: check chk:rroc-inequality
1. 在$y^2 = x^5 - 1$中，使用第6.1节的表格求出$r(n \infty)$，对应$n = 0, 1, 2, 3, 4$。
2. 设 $g \geq 1$ 和 $p \in X$。证明 $r(p) = r(0) + 1$。利用 $l(p) = 1$ 由 @cor:brc-simple-pole。
3. 在$\mathbb{P}^1$中求$W(D)$关于$D = 2 [0]$的导数，并验证@lem:rroc-second-kind的第一部分。
:::
