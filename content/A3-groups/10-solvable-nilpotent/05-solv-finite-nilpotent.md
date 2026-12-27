---
title: 有限幂零群
---

取$G = Q_8 \times (\mathbb{Z}/3)^2$，其阶为$72 = 8 \cdot 9$。阶为2的幂的元素是八个对$(q, 0)$，阶为3的幂的元素是九个对$(1, v)$。因此每个Sylow子群都唯一，从而是正规的，且每个元素都是各因子中各取一个元素的乘积，如@fig:solv-sylow-product的网格所示。两个因子都是幂零群，$G$也是幂零群。本节证明，有限幂零群恰好就是这样构造出来的群。

::: figure fig:solv-sylow-product {fig=a3-solv-sylow-product width=0.85}
$Q_8 \times (\mathbb{Z}/3)^2$的72个元素排列在8行9列的网格中。阴影列是Sylow 2-子群$P_2 = Q_8 \times \{0\}$，阴影行是Sylow 3-子群$P_3$。每个元素等于其所在行的阴影元素与所在列的阴影元素的乘积。
:::

## 正规化子扩张

在阿贝尔群中，每个子群都是正规的，所以它的正规化子是整个群。幂零群保留了这种性质的一种弱形式。

::: proposition prop:solv-normalizers-grow (正规化子扩张)
设$G$为一个幂零群，设$H$是$G$的子群且满足$H \neq G$。则$H \subsetneq N_G(H)$。
:::

::: proof
设$Z_0 \subseteq Z_1 \subseteq \dots \subseteq Z_c = G$为上中央列。由于$Z_0 = \{e\} \subseteq H$和$Z_c = G \not\subseteq H$，存在最大的$i < c$满足$Z_i \subseteq H$。选取$x \in Z_{i+1}$满足$x \notin H$。对每一个$h \in H$，有$[x, h] \in Z_i \subseteq H$，因而$x h x^{-1} = [x, h] \, h \in H$。故$x$正规化$H$（@def:act-centralizer），且$x \in N_G(H)$但$x \notin H$。
:::

## 幂零群的Sylow子群

::: theorem thm:solv-finite-nilpotent (有限幂零群)
设$G$为有限群，设$p_1, \dots, p_k$为整除$|G|$的不同的质数。下列条件等价。

1. $G$是幂零的。
2. 每一个子群$H \neq G$满足$H \subsetneq N_G(H)$。
3. 每一个$G$的Sylow子群都是正规的。
4. $G$同构于$P_1 \times \dots \times P_k$，其中$P_j$是$G$的一个Sylow$p_j$-子群。
:::

::: proof
*1 推出 2。* 这由@prop:solv-normalizers-grow得到。

*2 推出 3。* 设$P$为一个Sylow子群，且$N = N_G(P)$。由@prop:syl-normalizer-self得$N_G(N) = N$。根据条件2，$N$不能是真子群，所以$N = G$，且$P$在$G$中是正规的。

*3 推出 4。* 每个$P_j$都是正规的，所以它是唯一的Sylow$p_j$-子群（@cor:syl-normal-iff-unique）。设$M_j = P_1 P_2 \cdots P_j$。我们对$j$归纳，证明$M_j$是阶为$|P_1| \cdots |P_j|$的正规子群，且$M_j \cong P_1 \times \dots \times P_j$。当$j = 1$时，这显然成立。设$j > 1$。$M_{j-1}$的阶与$p_j$互素，所以由拉格朗日定理得$M_{j-1} \cap P_j = \{e\}$。两者都是正规的，所以$M_j = M_{j-1} P_j$是$M_{j-1}$与$P_j$的内部直积（@def:sdp-internal-direct），且@thm:sdp-internal-direct给出$M_j \cong M_{j-1} \times P_j$。它作为正规子群的乘积，也是正规的。当$j = k$时，$M_k$的阶为$|G|$，所以$M_k = G$。

*4 推出 1。* 每个$P_j$由@prop:solv-p-group-nilpotent知是幂零群。还需要证明幂零群的直积$H \times K$也是幂零群。在$H \times K$中，交换子按坐标计算：$[(h, k), (h', k')] = ([h, h'], [k, k'])$。对$i$归纳可得$\gamma_i(H \times K) \subseteq \gamma_i(H) \times \gamma_i(K)$。若$\gamma_{c+1}(H)$和$\gamma_{c+1}(K)$都是平凡的，则$\gamma_{c+1}(H \times K)$也是平凡的。
:::

::: corollary cor:solv-coprime-commute (互素阶元素)
在有限幂零群中，阶互素的两个元素可交换。
:::

::: proof
将$G = P_1 \times \dots \times P_k$写成@thm:solv-finite-nilpotent中的形式。设$x$的阶为$m$。$x$在$P_j$中的坐标的阶整除$m$，并且是$p_j$的幂，所以它是$e$，除非$p_j$整除$m$。若$y$的阶与$m$互素，则$x$和$y$不同于$e$的坐标位于不同的因子中。不同因子中的元素可交换，所以$xy = yx$。
:::

这个定理提供了一个快速判别法。在$S_3$中有三个Sylow 2-子群，所以$S_3$不是幂零群。在阶为12的$D_6$中，对$j = 0, 1, 2$的三个子群$\{e, r^3, r^j s, r^{j+3} s\}$是三个不同的Sylow 2-子群，所以$D_6$不是幂零群，这与我们在@ex:solv-dihedral中看到的一致。在$A_4$中，阶为2的元素$(1\ 2)(3\ 4)$和阶为3的元素$(1\ 2\ 3)$不可交换，所以$A_4$也不是幂零群。本章遇到的四类群是逐层包含的，如@fig:solv-nested-classes所示。

::: figure fig:solv-nested-classes {fig=a3-solv-nested-classes width=0.85}
四类有限群，每一类都包含在下一类中：阿贝尔群、幂零群、可解群、所有有限群。群$\mathbb{Z}/6$是阿贝尔群，$Q_8$是幂零群但不是阿贝尔群，$S_3$是可解群但不是幂零群，$A_5$不可解。
:::

::: check chk:solv-finite-nilpotent
1. $\mathbb{Z}/4 \times S_3$是幂零群吗？用Sylow子群来判断。
2. 一个有限幂零群的阶为45。证明它是阿贝尔群。
3. 在$S_4$中找出两个阶互素且不交换的元素。
:::
