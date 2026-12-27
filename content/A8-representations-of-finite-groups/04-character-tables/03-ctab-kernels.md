---
title: 核与正规子群
---

## 特征标的核

一个表示$\rho$有核$\ker\rho$，它是$G$的正规子群。特征标不必借助矩阵就能求出这个核。

::: definition def:ctab-kernel (特征标的核)
$G$的**特征标的核** $\chi$ 是$\ker\chi = \{g \in G : \chi(g) = \chi(1)\}$。若特征标的核为$\{1\}$，则称该特征标是忠实的。
:::

::: lean def:ctab-kernel
:::

::: proposition prop:ctab-kernel (核可以从行中读出)
设$\chi$为表示$\rho$的特征。

1. $\ker\chi = \ker\rho$。特别地，$\ker\chi$是正规子群，并且是若干个共轭类的并。
2. 若$\chi = \sum_i a_i\chi_i$，其中特征$\chi_i$不可约、整数$a_i > 0$，则$\ker\chi = \bigcap_i \ker\chi_i$。
:::

::: proof
1. 若$\rho(g) = I$，则$\chi(g) = \operatorname{tr} I = \chi(1)$。反之，设$\chi(g) = \chi(1)$。则$|\chi(g)| = \chi(1)$，所以由@prop:chor-basic的第4部分，对某个标量$c$有$\rho(g) = cI$。取迹得$c\chi(1) = \chi(1)$，所以$c = 1$且$\rho(g) = I$。本部分也可由@exr:chor-kernel得到。
2. 由Maschke定理，对每个$i$，$\rho$等价于$a_i$个具有特征$\chi_i$的表示$\rho_i$的直和。分块对角矩阵等于$I$当且仅当每个块都等于$I$。所以$\ker\rho = \bigcap_i \ker\rho_i$，再由第1部分即得结论。
:::

::: lean prop:ctab-kernel
:::

表中$\chi$这一行标出了$\chi$取值$\chi(1)$的类。这些类的并是$\ker\chi$，它们的大小之和为$|\ker\chi|$。对$S_4$，由行$\chi_2 = 2, 0, 2, -1, 0$可知，它在$1$的类和$(1\ 2)(3\ 4)$的类上取值$2$。所以$\ker\chi_2$有$1 + 3 = 4$个元素。它是Klein群$V_4$。

## 提升特征

设$N$是$G$的正规子群，并设$\pi: G \to G/N$为商映射。$G/N$的表示$\sigma$给出$G$的表示$\sigma \circ \pi$。

::: definition def:ctab-lift (特征的提升)
**特征标从$G/N$提升到$G$**是指特征标$\psi$提升为$\tilde{\chi} = \psi \circ \pi$，其中$\tilde{\chi}(g) = \psi(gN)$。
:::

::: lean def:ctab-lift
:::

::: proposition prop:ctab-lift (提升是双射) {lean="none: the proof needs that a representation of G/N is irreducible exactly when its lift to G is, which is left to a later pass"}
映射$\psi \mapsto \psi \circ \pi$是从$\operatorname{Irr}(G/N)$到满足$N \subseteq \ker\chi$的$\chi \in \operatorname{Irr}(G)$的集合上的双射。它保持次数。
:::

::: proof
对$G/N$的类函数$\psi, \psi'$，$N$的每个陪集有$|N|$个元素，所以
$$ \langle \psi \circ \pi, \psi' \circ \pi \rangle_G = \frac{1}{|G|}\sum_{g \in G}\psi(gN)\overline{\psi'(gN)} = \frac{|N|}{|G|}\sum_{gN \in G/N}\psi(gN)\overline{\psi'(gN)} = \langle \psi, \psi' \rangle_{G/N} . $$
所以，$G/N$的不可约特征在提升后两两正交且范数为1。由@thm:chor-irreducibility知它们不可约，而且互不相同。提升在$N$上取值$\psi(N) = \psi(1)$，所以它的核包含$N$。反之，设$\chi \in \operatorname{Irr}(G)$有表示$\rho$，且$N \subseteq \ker\chi = \ker\rho$。则$\sigma(gN) = \rho(g)$是良定义的，它是$G/N$的表示，且$\sigma \circ \pi = \rho$。其特征$\psi$提升为$\chi$，并且$\langle \psi, \psi \rangle = \langle \chi, \chi \rangle = 1$，所以$\psi$不可约。
:::

所以$G/N$的特征标表包含在$G$的特征标表中。它的行正是核包含$N$的那些行。$G$的两个类属于$G/N$的同一个类，当且仅当这几行在它们上的值都相同，因为$G/N$的不同类对应不同的列（4.2节）。@exr:rgal-lift-s4把$S_3$的平面提升到$S_4$，这个提升就是$\chi_2$。

## 从表格中找出正规子群

::: theorem thm:ctab-normal-subgroups (从表格中找出正规子群) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
$G$的正规子群恰好是$S \subseteq \operatorname{Irr}(G)$的各个子集的交集$\bigcap_{\chi \in S}\ker\chi$，空交集等于$G$。
:::

::: proof
每个$\ker\chi$都是正规子群，正规子群的交仍是正规子群。反之，设$N$是正规子群。$G/N$的正则表示是忠实的，因为只要$gN = N$不成立，$gN$就会移动$N$的基向量。它提升到$G$后，核为$N$。由Maschke定理，其特征是$G$的不可约特征之和，且系数为正。由@prop:ctab-kernel知，$N$是这些不可约特征的核的交。
:::

表中把每个核写成了若干类的并，因此给出了每个正规子群及其阶。它还说明哪些正规子群包含哪些。@fig:ctab-kernels对$S_4$做了这样的说明。

::: figure fig:ctab-kernels {fig=a8-ctab-kernels width=0.95}
从表中读出$S_4$的正规子群。每个特征标指向它的核：$1$指向$S_4$，$\operatorname{sgn}$指向$A_4$，$\chi_2$指向$V_4$，忠实的$\chi_3$和$\chi_3'$指向$1$。这些核的交不会给出新的子群，所以$1 \subset V_4 \subset A_4 \subset S_4$就是全部正规子群，阶依次为$1, 4, 12, 24$。
:::

::: corollary cor:ctab-simple (由表判别单群) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
群$G \ne 1$是单群，当且仅当除$1$以外的每个不可约特征都是忠实的，即对所有$\chi \ne 1$和所有$g \ne 1$都有$\chi(g) \ne \chi(1)$。
:::

::: proof
若每个$\chi \ne 1$都是忠实的，则每个核的交是$1$或$G$，并且由@thm:ctab-normal-subgroups知，正规子群只有这两个。若某个$\chi \ne 1$满足$\ker\chi \ne 1$，则$\ker\chi$是不同于$1$的正规子群。它不是$G$，因为$\chi \ne 1$且$\langle \chi, 1 \rangle = 0$。
:::

## 中心与导出子群

表中还可读出两个子群。第一个利用列。

::: proposition prop:ctab-centre (表格中的中心) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
一个元素$g$属于$Z(G)$当且仅当$|\chi(g)| = \chi(1)$对每一个$\chi \in \operatorname{Irr}(G)$成立。
:::

::: proof
由@prop:chor-basic的第4部分，对每个$\chi$有$|\chi(g)|^2 \le \chi(1)^2$。对$\chi$求和，并对两边使用@thm:ctab-column-orthogonality：
$$ |C_G(g)| = \sum_\chi |\chi(g)|^2 \le \sum_\chi \chi(1)^2 = |G| . $$
等号成立当且仅当对所有$\chi$都有$|\chi(g)| = \chi(1)$。它等价于$C_G(g) = G$，即$g \in Z(G)$。
:::

中心也是所有大小为$1$的类的并，而类的大小可从各列读出。该命题说的更多：若$g$是中心元素，则对每个不可约表示$\rho$，$\rho(g)$是标量，且它等于@cor:rgal-center-scalar。

::: proposition prop:ctab-derived (由表读导出子群) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
导出子群是$G' = \bigcap_{\chi(1) = 1}\ker\chi$，即所有一维特征的核的交。指数$|G : G'|$等于一维特征的个数。
:::

::: proof
由@prop:rgal-linear-abelianization可知，每个一维特征的核都包含$G'$，且提升是从$G/G'$的一维特征到$G$的一维特征的双射。群$G/G'$是阿贝尔群，所以由@thm:rgal-abelian-degree-one知它的不可约特征全是一维的，由@cor:chor-sum-squares知共有$|G/G'|$个。这就证明了个数。把@thm:ctab-normal-subgroups用于群$G/G'$及其正规子群$1$，$G/G'$的特征$\psi$的核交于$1$（它们的全部交等于$1$）。若$\chi = \psi \circ \pi$，则$\ker\chi = \pi^{-1}(\ker\psi)$。所以$G$的一维特征的核交于$\pi^{-1}(1) = G'$。
:::

对$S_4$，一维特征是$1$和$\operatorname{sgn}$，所以$S_4' = A_4$且$|S_4 : S_4'| = 2$。行$\chi_3$仅在$g = 1$处有$|\chi_3(g)| = 3$，所以$Z(S_4) = 1$。

::: check chk:ctab-kernels
1. 从表格中读取$S_4$中$\operatorname{sgn} \cdot \chi_2$的核。
2. $S_4$表中哪些行是来自$S_4/V_4 \cong S_3$的提升？
3. 证明：若一个群有一个忠实的不可约特征标，则其中心是循环群。
:::
