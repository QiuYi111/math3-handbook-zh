---
title: Frattini引理
---

第二定理有一个简短而用途广泛的推论。设$H$是$G$的正规子群，$P$是$H$的Sylow子群。用$G$中的元素共轭会把$P$移到$H$的另一个Sylow子群，而$H$中的元素可以把它移回来。因此$G$中的每个元素都可写成$H$中一个元素与一个正规化$P$的元素之积。

::: proposition prop:syl-frattini (Frattini引理)
设$G$是有限群，$H$是$G$的正规子群，$P$是$H$的Sylow $p$-子群。则
$$ G = H \, N_G(P) = \{ hx : h \in H, \ x \in N_G(P) \} . $$ {#eq:syl-frattini}
:::

::: proof
设$g \in G$。由于$H$是正规子群，$gPg^{-1} \subseteq gHg^{-1} = H$。它与$P$的阶相同，因此是$H$的Sylow $p$-子群。在群$H$中应用@thm:syl-second，存在$h \in H$使得$gPg^{-1} = hPh^{-1}$。于是$(h^{-1}g) P (h^{-1}g)^{-1} = P$，所以$x = h^{-1}g$属于$N_G(P)$，且$g = hx$。
:::

::: example ex:syl-frattini-s4 (S4中的Frattini引理)
令 $G = S_4$，并令 $H = A_4$，它是正规的，指数为 2。取 $P = \langle (1\ 2\ 3) \rangle$，是 $A_4$ 的一个 Sylow 3-子群。它在 $S_4$ 中的正规化子是固定 4 的那些置换构成的 $S_3$ 的拷贝，因为正规化 $P$ 的置换必须保持 $P$ 所移动的点构成的集合 $\{1, 2, 3\}$。交集 $A_4 \cap S_3$ 就是 $P$ 本身，阶为 3。由乘积公式（@prop:cos-product-formula），
$$ |A_4 \, S_3| = \frac{12 \cdot 6}{3} = 24 = |S_4| , $$
所以 $S_4 = A_4 \, N_{S_4}(P)$，正如弗拉蒂尼引理所述（@fig:syl-frattini）。
:::

::: figure fig:syl-frattini {fig=a3-syl-frattini width=0.55}
Frattini引理中的子群。正规子群$H$与正规化子$N_G(P)$一起给出整个$G$。它们的交集是$N_H(P)$，而$P$同时属于两者。对于$G = S_4$，$H = A_4$和$P = \langle (1\ 2\ 3) \rangle$，正规化子是$S_3$的一个副本，且$|A_4 S_3| = 12 \cdot 6 / 3 = 24$。
:::

## Sylow子群的正规化子

::: proposition prop:syl-normalizer-self (一个正规化子的正规化子)
设$P$是有限群$G$的一个Sylow $p$-子群，且设$N = N_G(P)$。则$N_G(N) = N$。
:::

::: proof
设$M = N_G(N)$。则$N$是$M$的正规子群，且$P$是$N$的Sylow $p$-子群，因为$P \subseteq N$且$|N|$整除$|G|$。对群$M$及其正规子群$N$应用@prop:syl-frattini，得$M = N \, N_M(P)$。但$N_M(P) \subseteq N_G(P) = N$。所以$M = N N \subseteq N$，又因$N \subseteq M$恒成立，故$M = N$。
:::

因此Sylow子群的正规化子等于自身的正规化子。在$S_4$中，Sylow 2-子群的正规化子就是该子群本身，即$D_4$的一个副本；而$\langle (1\ 2\ 3) \rangle$的正规化子是$S_3$，它的正规化子又是$S_3$。@exr:syl-normalizer-overgroup把这一结论推广到包含$N_G(P)$的每个子群。

这个论证以[Giovanni Frattini]{.idx}命名，他在1885年的一篇论文中使用了它。只要出现正规子群的Sylow子群，它就是有限群研究中的标准步骤。

::: check chk:syl-frattini
1. 在@ex:syl-frattini-s4中，把换位$(1\ 4)$写成$hx$，其中$h \in A_4$且$x \in S_3$。
2. 设$H$是$G$的正规子群，且有正规Sylow $p$-子群$P$。证明$P$是$G$的正规子群。
3. 当$H = G$时，@prop:syl-frattini说的是什么？
:::
