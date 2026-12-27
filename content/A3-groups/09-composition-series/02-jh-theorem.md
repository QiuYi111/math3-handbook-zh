---
title: Jordan-Hölder 定理
---

群$\mathbb{Z}/60$有12个合成列。@fig:jh-opening画出了其中两个，一个的因子顺序是$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$，另一个是$\mathbb{Z}/5, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$。其余十个合成列含有相同的四个因子，只是顺序不同。本节的定理说明，每个有限群的所有合成列，其因子表都相同。

## 等价级数

::: definition def:jh-equivalent-series (等价级数)
群$G$的两个正规列$G = G_0 \supseteq \dots \supseteq G_m = \{e\}$和$G = H_0 \supseteq \dots \supseteq H_n = \{e\}$**等价**，是指$m = n$，并且存在双射$\sigma$，定义在$\{0, 1, \dots, n - 1\}$上，且
$$ G_i / G_{i+1} \cong H_{\sigma(i)} / H_{\sigma(i)+1} \qquad \text{for } i = 0, 1, \dots, n - 1 . $$
:::

换句话说，两个合成列等价，是指它们有相同的因子，只有顺序和同构可以不同，每个因子按它出现的次数计数。合成列的等价关系是一种等价关系：依次取$\sigma$为恒等映射、再取$\sigma^{-1}$，以及两个双射的复合。在@fig:jh-z12-paths中，$\mathbb{Z}/12$的三个合成列彼此等价。

## 定理

::: theorem thm:jh-jordan-holder (Jordan-Hölder 定理)
有限群的任意两个合成列都等价。
:::

::: proof
我们对$|G|$进行归纳。若$|G| = 1$，两个合成列的长度都是0。设$|G| > 1$，并设
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_m = \{e\}, \qquad G = H_0 \supseteq H_1 \supseteq \dots \supseteq H_n = \{e\} $$
是合成列。于是$m, n \geq 1$。

*情形 $G_1 = H_1$。* $G_1 \supseteq \dots \supseteq G_m$和$H_1 \supseteq \dots \supseteq H_n$都是$G_1$的合成列，且$|G_1| < |G|$。由归纳假设，它们等价，所以$m = n$。在两者前面都加上公共因子$G/G_1$，就得到$G$的两个合成列等价。

*情形 $G_1 \neq H_1$。* $G_1$和$H_1$都是$G$的正规子群，所以$G_1 H_1$是$G$的正规子群，且包含$G_1$。若$G_1 H_1 = G_1$，则$H_1 \subseteq G_1 \subsetneq G$，而$H_1$的极大性（@lem:jh-maximal-simple）推出$H_1 = G_1$，这是错的。所以$G_1 \subsetneq G_1 H_1$，由$G_1$的极大性得$G_1 H_1 = G$。令$K = G_1 \cap H_1$，它是$G$的正规子群。由第二同构定理（@thm:hom-second-isomorphism）得
$$ G/G_1 = G_1 H_1 / G_1 \cong H_1 / K, \qquad G/H_1 = H_1 G_1 / H_1 \cong G_1 / K . $$ {#eq:jh-diamond}
所以$G_1/K$和$H_1/K$都是单群。由@prop:jh-existence可知，$K$有合成列$K = K_0 \supseteq \dots \supseteq K_r = \{e\}$。于是
$$ G_1 \supseteq K_0 \supseteq K_1 \supseteq \dots \supseteq K_r $$
它是$G_1$的合成列，长度为$r + 1$。由归纳假设，它等价于$G_1 \supseteq G_2 \supseteq \dots \supseteq G_m$，所以$m - 1 = r + 1$。同理可得$n - 1 = r + 1$，且$H_1 \supseteq K_0 \supseteq \dots \supseteq K_r$与$H_1 \supseteq H_2 \supseteq \dots \supseteq H_n$等价。因此下面$G$的四个合成列依次两两等价：

1. $G \supseteq G_1 \supseteq G_2 \supseteq \dots \supseteq G_m$;
2. $G \supseteq G_1 \supseteq K_0 \supseteq \dots \supseteq K_r$，由$G_1$的归纳假设；
3. $G \supseteq H_1 \supseteq K_0 \supseteq \dots \supseteq K_r$，因为由@eq:jh-diamond可知，合成列2的前两个因子$G/G_1$和$G_1/K$分别与合成列3的第二个和第一个因子$H_1/K$和$G/H_1$同构；
4. $G \supseteq H_1 \supseteq H_2 \supseteq \dots \supseteq H_n$，由$H_1$的归纳假设得出。

第一个级数等价于最后一个。
:::

@fig:jh-proof-diamond展示了证明中的这一步。取$G = \mathbb{Z}/6$、$G_1 = \langle 2 \rangle$和$H_1 = \langle 3 \rangle$时，菱形中有$K = \{0\}$，因子是$G/G_1 \cong H_1 \cong \mathbb{Z}/2$和$G/H_1 \cong G_1 \cong \mathbb{Z}/3$。

::: figure fig:jh-proof-diamond {fig=a3-jh-proof-diamond width=0.6}
证明中的这一步。极大正规子群$G_1$和$H_1$的交是$K$。菱形相对的两边上有同构的因子，用相同的颜色标出：$G/G_1 \cong H_1/K$和$G/H_1 \cong G_1/K$。虚线是三个合成列余下的部分，一直到$\{e\}$。
:::

由@thm:jh-jordan-holder可知，有限群$G$的合成列长度和因子表（含重数）只取决于$G$。我们称它们为$G$的合成长度和合成因子。@sec:jh-refinement对每个有合成列的群（有限或无限）重新证明了这一定理。

::: example ex:jh-z60 ($\mathbb{Z}/60$的合成列)
$\mathbb{Z}/60$的子群是阶为$d$的子群$\langle 60/d \rangle$，60的每个因数$d$对应一个。合成列从阶60开始，每步把阶除以一个素数，直到阶为1。所以它把阶除以2、2、3和5，顺序任意，每种顺序对应一个合成列。列表$2, 2, 3, 5$共有$4!/2! = 12$种排列，所以有12个合成列，它们的因子都是$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$。
:::

## 再次看唯一分解

整数给出了该定理的第一个例子。F1 证明：每个整数$n \geq 2$写成素数的乘积只有一种方式（不计顺序）（@thm:fundamental-theorem-arithmetic）。唯一性也可以由@thm:jh-jordan-holder推出。

::: corollary cor:jh-fta (唯一分解)
若$n = p_1 p_2 \cdots p_k = q_1 q_2 \cdots q_l$，其中素数为$p_i$和$q_j$，则$k = l$，并且$q_j$就是$p_i$，只是顺序可能不同。
:::

::: proof
在$\mathbb{Z}/n$中，对于$n$的因子$d$，子群$\langle d \rangle$的阶为$n/d$。因此在链中
$$ \mathbb{Z}/n \supseteq \langle p_1 \rangle \supseteq \langle p_1 p_2 \rangle \supseteq \dots \supseteq \langle p_1 \cdots p_k \rangle = \{0\} $$
因子$\langle p_1 \cdots p_{i-1} \rangle / \langle p_1 \cdots p_i \rangle$的阶为$p_i$。素数阶群是循环群，也是单群，所以这条链是合成列，其因子为$\mathbb{Z}/p_1, \dots, \mathbb{Z}/p_k$。$q_j$给出另一条合成列，其因子为$\mathbb{Z}/q_1, \dots, \mathbb{Z}/q_l$。由@thm:jh-jordan-holder可知$k = l$，并且两个列表在顺序不计、同构意义下一致。由于$\mathbb{Z}/p \cong \mathbb{Z}/q$可推出$p = q$，这两个素数列表在顺序不计时一致。
:::

::: check chk:jh-theorem
1. 列出$\mathbb{Z}/36$的合成因子，并数出其合成列的个数。
2. 有限群$G$有一条合成列，其因子为$\mathbb{Z}/2$、$\mathbb{Z}/3$、$\mathbb{Z}/2$。求$|G|$。$G$可以有长度为 2 的合成列吗？
3. 证明：有限群是单群，当且仅当它的合成长度为 1。
:::
