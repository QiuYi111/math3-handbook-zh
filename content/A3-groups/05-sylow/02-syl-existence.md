---
title: 存在性
---

为了找到阶为$p^k$的子群，让$G$通过左乘作用于$G$中元素个数为$p^k$的子集。阶为$p^k$的子群$H$就是这样的一个子集，它的稳定子是$H$本身。证明反过来走：它找到一个稳定子阶为$p^k$的子集。计数需要关于二项式系数模$p$的一个事实。

## 二项式系数模 p

取$p = 3$，观察模3的帕斯卡三角形（@fig:syl-pascal-mod-p）。许多项是3的倍数。但在第$n = 3^k m$行，其中$3 \nmid m$，项$\binom{n}{3^k}$永远不是3的倍数。例如，$\binom{6}{3} = 20 \equiv 2$、$\binom{12}{3} = 220 \equiv 1$、$\binom{15}{3} = 455 \equiv 2$和$\binom{18}{9} = 48620 \equiv 2 \pmod 3$。每次余数都与$m$的余数相同。

::: figure fig:syl-pascal-mod-p {fig=a3-syl-pascal-mod-p width=0.75}
帕斯卡三角形第0行到第26行，每项按其对3的余数着色：0为白色，1为浅色，2为深色。在第$n = 3^k m$行，其中$3 \nmid m$，项$\binom{n}{3^k}$被圈出。它模3同余于$m$，所以永远不是白色。
:::

证明中我们使用系数为整数的$x$的多项式。当$f - g$的每个系数都是$p$的倍数时，记作$f \equiv g \pmod p$。如果$f \equiv g$，那么对每个这样的多项式$h$，都有$fh \equiv gh$，因为$(f - g)h$的每个系数都是若干乘积之和，其中有一个来自$f - g$的因子。所以多项式同余可以像整数同余那样相乘。

::: lemma lem:syl-binomial-mod-p (二项式系数模 p)
设$p$为素数，并设$k \geq 0$和$m \geq 1$。则
$$ \binom{p^k m}{p^k} \equiv m \pmod p . $$ {#eq:syl-binomial}
:::

::: proof
首先，对$0 < i < p$，$p$整除$\binom{p}{i}$。确实，$\binom{p}{i} \, i! \, (p - i)! = p!$，且$p$整除右边。$i!$和$(p - i)!$的因子都小于$p$，所以由欧几里得引理（@thm:euclid-lemma），$p$不整除$i! \, (p - i)!$。因此，$p$整除$\binom{p}{i}$。由二项式定理（@thm:binomial-theorem），这给出
$$ (1 + x)^p \equiv 1 + x^p \pmod p . $$
用$x^{p^{j}}$代替$x$，可得$(1 + x^{p^j})^p \equiv 1 + x^{p^{j+1}}$。对$j$进行归纳，可得对每个$j$成立的$(1 + x)^{p^j} \equiv 1 + x^{p^j}$：将$j$的同余式两边同时取$p$次幂，并利用上述同余式。现在将$j = k$的同余式两边同时取$m$次幂：
$$ (1 + x)^{p^k m} \equiv (1 + x^{p^k})^m \pmod p . $$
比较$x^{p^k}$的系数。左边是$\binom{p^k m}{p^k}$。右边中$x^{p^k}$仅出现在项$m \, x^{p^k}$中，因此其系数为$m$。
:::

当$p \nmid m$时，引理说明$p$不整除$\binom{p^k m}{p^k}$。这是存在性证明所需要的关于数的唯一事实。

## 第一个定理

::: theorem thm:syl-first (第一西罗定理)
设$G$是有限群，$p$是素数，且$|G| = p^k m$，$p \nmid m$。则$G$有一个阶为$p^k$的子群。
:::

::: proof
设$X$是$G$的那些含$p^k$个元素的子集组成的集合。对$g \in G$和$A \in X$，集合$gA = \{ga : a \in A\}$有$p^k$个元素，因为$a \mapsto ga$是一一映射。规则$g \cdot A = gA$是$G$在$X$上的作用：$eA = A$，$g(hA) = (gh)A$。

由@lem:syl-binomial-mod-p，$|X| = \binom{p^k m}{p^k} \equiv m \not\equiv 0 \pmod p$。轨道构成$X$的一个划分，所以各轨道的大小之和为$|X|$。因此，某个轨道的大小不是$p$的倍数。在这样的轨道中取$A$，令$H = G_A = \{g \in G : gA = A\}$为它的稳定子。它是子群（@prop:act-stabilizer-subgroup）。

由轨道-stabilizer定理（@thm:act-orbit-stabilizer），$|G| = |G \cdot A| \cdot |H|$。这里$p^k$整除$|G|$，而$p$不整除$|G \cdot A|$，所以由欧几里得引理，$p^k$整除$|H|$。特别地，$|H| \geq p^k$。

另一方面，取$a \in A$。对$h \in H$，有$ha \in hA = A$，且$h \mapsto ha$是一一映射。所以$|H| \leq |A| = p^k$。因此$|H| = p^k$。
:::

::: example ex:syl-first-s3 (S3 且 p = 2 时的证明)
设$G = S_3$，$p = 2$，所以$p^k = 2$，$m = 3$。$S_3$的2元子集组成的集合$X$有$\binom{6}{2} = 15$个元素，且$15 \equiv 1 \equiv 3 \pmod 2$。取$A = \{e, (1\ 2)\}$。它的稳定子包含$(1\ 2)$，因为$(1\ 2)A = A$，所以稳定子是$\{e, (1\ 2)\}$，而$A$的轨道有$6/2 = 3$个元素：即$\{e, (1\ 2)\}$的三个左陪集。这个轨道的大小是奇数，正如证明所要求的那样。同样，$\{e, (1\ 3)\}$和$\{e, (2\ 3)\}$又给出两个大小为3的轨道。集合$\{e, r\}$所在的轨道大小为6，因为只有$e$固定它。所以$15 = 3 + 3 + 3 + 6$，四个轨道中有三个大小为奇数。
:::

在证明中，集合$A$的稳定子$H$满足$HA = A$，所以$A$是若干右陪集$Ha$的并。当$|H| = |A|$时，集合$A$是一个右陪集$Ha$，于是$gA = (gHg^{-1})(ga)$是共轭子群$gHg^{-1}$的一个右陪集。所以，大小与$p$互素的轨道，由Sylow$p$子群的右陪集组成，如本例所示。这一证明归功于[赫尔穆特·维兰德特]{.idx}@wielandt1959。把同样的论证用于大小为$p^j$的子集，对任意整除$|G|$的$p^j$，可得一个阶为$p^j$的子群，如@exr:syl-wielandt-general所示。

第一定理包含柯西定理。若$P$是Sylow$p$子群，且$k \geq 1$，在$P$中取$x \neq e$。它的阶为$p^j$，且$j \geq 1$，所以$x^{p^{j-1}}$的阶为$p$。

::: check chk:syl-existence
1. 求$\binom{20}{4}$模2，以及$\binom{10}{5}$模5，用@lem:syl-binomial-mod-p。
2. 在$G = S_3$且$p = 3$的证明中，$X$有多少个元素？$A_3$的稳定子是什么？
3. 为什么$A$的稳定子是子群，而不仅仅是一个子集？
:::
