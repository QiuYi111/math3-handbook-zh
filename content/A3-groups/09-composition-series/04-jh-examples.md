---
title: 常见群的合成因子
---

要找群的合成因子，可以先沿一个正规子群把群分开。

::: proposition prop:jh-normal-factors (正规子群及其商群的因子)
设$N$是有限群$G$的正规子群。$G$的合成因子由$N$的合成因子和$G/N$的合成因子组成，按重数计算。
:::

::: proof
取$G/N$的一条合成列$G/N = Q_0 \supseteq Q_1 \supseteq \dots \supseteq Q_k = \{N\}$（@prop:jh-existence）。由对应定理（@thm:hom-correspondence），对$G$的一个包含$N$的子群$G_i$有$Q_i = G_i/N$，其中$G_0 = G$且$G_k = N$。群$G_i$及其正规子群$N$的对应定理表明，由于$G_{i+1}/N$是$G_i/N$的正规子群，$G_{i+1}$是$G_i$的正规子群。第三同构定理（@thm:hom-third-isomorphism）给出
$$ G_i / G_{i+1} \cong (G_i/N) / (G_{i+1}/N) = Q_i / Q_{i+1} , $$
这很简单。在$G_0 \supseteq \dots \supseteq G_k = N$之后接上$N$的复合级数，则得到$G$的一个复合级数，其因子先是$G/N$的因子，然后是$N$的因子。由@thm:jh-jordan-holder可知，$G$的每一个复合级数都具有这些因子。
:::

::: corollary cor:jh-product-factors (乘积)
对于有限群$G$和$H$，$G \times H$的合成因子是$G$和$H$的合成因子合在一起。
:::

::: proof
投影$(g, h) \mapsto h$是$G \times H$到$H$的同态，核为$G \times \{e\}$（@sec:sdp-external）。因此$G \times \{e\}$是正规子群，同构于$G$，并且由第一同构定理（@thm:hom-first-isomorphism），商群同构于$H$。再用@prop:jh-normal-factors。
:::

## 循环群

设$n = p_1^{a_1} \cdots p_r^{a_r}$，其中$p_i$是互不相同的素数，并令$k = a_1 + \dots + a_r$。像@ex:jh-z60中的$\mathbb{Z}/60$一样，$\mathbb{Z}/n$的合成列每一步都把阶除以一个素数。因此合成因子是群$\mathbb{Z}/p_i$，每个出现$a_i$次，合成长度为$k$。素数列表的每一种顺序对应一个合成列，所以共有
$$ \frac{k!}{a_1! \, a_2! \cdots a_r!} $$
个合成列。对于$n = 60 = 2^2 \cdot 3 \cdot 5$，这给出$4!/(2! \, 1! \, 1!) = 12$。@fig:jh-opening画出了其中两个。

## 对称群与交错群

::: example ex:jh-s4 ($S_4$的合成列)
@fig:jh-s4-series画出了合成列
$$ S_4 \supseteq A_4 \supseteq V \supseteq \langle (1\ 2)(3\ 4) \rangle \supseteq \{e\} , $$
其中$V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$。这里$A_4$在$S_4$中的指数为2，群$V$在$A_4$中是正规子群（@ex:alt-classes-a4），商群的阶为3，最后两步的指数都是2。$S_4$的合成因子是$\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$。@sec:jh-series中的程序发现，$A_4$是$S_4$的唯一极大正规子群，$V$是$A_4$的唯一极大正规子群。所以$S_4$恰好有三个合成列，$V$中每个阶为2的子群对应一个。
:::

::: figure fig:jh-s4-series {fig=a3-jh-s4-series width=0.9}
$S_4$的合成列，各步的因子标在图上，子群的阶标在下方。最后两步的指数为2，并且在前一项中是正规的。子群$\langle (1\ 2)(3\ 4) \rangle$在$S_4$中不是正规子群。
:::

对$n \geq 5$，$S_n$的正规子群只有$\{e\}$、$A_n$和$S_n$（@cor:alt-normal-sn），且$A_n$是单群（@thm:alt-an-simple）。所以$S_n \supseteq A_n \supseteq \{e\}$是$S_n$的唯一合成列，它的因子是$\mathbb{Z}/2$和$A_n$。群可以很大，合成列却可以很短：$S_5$的阶是120，合成长度只有2。

## 二面体群

旋转$\langle r \rangle$组成$D_n$中指数为2的一个子群，所以它是正规子群，且$D_n / \langle r \rangle \cong \mathbb{Z}/2$。由@prop:jh-normal-factors知，$D_n$的合成因子是$\mathbb{Z}/2$和$\langle r \rangle \cong \mathbb{Z}/n$的合成因子。对于阶为12的$D_6$，它们是$\mathbb{Z}/2$、$\mathbb{Z}/2$和$\mathbb{Z}/3$。

## 素数幂阶群

::: proposition prop:jh-p-group-series (p群的级数)
设$G$是一个阶为$p^n$的群，且$p$为质数。存在正规子群
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
用$G$除以$|G_i| = p^{n-i}$。特别地，$G$的每一个composition factor都是$\mathbb{Z}/p$。
:::

::: proof
我们对$n$作归纳。当$n = 0$时无需证明。设$n \geq 1$。中心$Z(G)$不止一个元素（@prop:act-p-group-center），其阶是$p$的幂，所以由柯西定理（@thm:act-cauchy），它有一个阶为$p$的元素$z$。子群$N = \langle z \rangle$在$G$中正规，因为$z$与每个元素都可交换。商群$G/N$的阶为$p^{n-1}$。由归纳假设，它有正规子群$G/N = Q_0 \supseteq \dots \supseteq Q_{n-1} = \{N\}$，满足$|Q_i| = p^{n-1-i}$。由对应定理，$Q_i = G_i/N$，其中$G_i$是$G$的正规子群且包含$N$，并有$|G_i| = p \cdot |Q_i| = p^{n-i}$。令$G_n = \{e\}$。每个因子的阶都是$p$，所以它是$\mathbb{Z}/p$，而后者是单群。
:::

对于阶为8的$D_4$，证明从中心$\langle r^2 \rangle$出发，可以得到@fig:jh-p-group-series中的列。三步都在$D_4$中正规，而不只是在前一项中正规。

::: figure fig:jh-p-group-series {fig=a3-jh-p-group-series width=0.9}
$D_4$的正规子群列$D_4 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$，画成围绕八个元素的嵌套方框。每一步的指数都是2。子群$\langle r^2 \rangle$是$D_4$的中心。
:::

## 因子并不决定群

@fig:jh-factor-bars表明，不同的群可以有相同的合成因子。群$S_4$和$\mathbb{Z}/24$的因子都是$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$；由@prop:jh-p-group-series知，每个阶为8的群的因子都是$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2$。合成因子是群的组成部分，它们如何组合在一起是更多的信息。找出所有具有给定因子的群，就是@sec:sdp-extensions中的扩张问题。

::: figure fig:jh-factor-bars {fig=a3-jh-factor-bars width=0.95}
八个群的合成因子画成堆叠条形图。每一块的高度是因子阶的$\log_2$，所以整条的高度是$\log_2 |G|$，而阶$|G|$标在顶部。$S_4$和$\mathbb{Z}/24$的因子相同，$Q_8$、$D_4$和$\mathbb{Z}/8$的因子也相同。
:::

::: check chk:jh-examples
1. 求$D_5$和$\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$的合成因子。
2. $\mathbb{Z}/72$有多少个合成列？
3. 求$A_4 \times \mathbb{Z}/5$和$S_5 \times S_3$的合成因子。
:::
