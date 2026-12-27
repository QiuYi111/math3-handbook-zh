---
title: 再看凯莱定理
---

两个经典结果将一个集合结构嵌入另一个集合结构之中。凯莱定理将一个群嵌入到一个置换群之中。偏序集可嵌入到其自身的子集构成的集合中，且子集间以包含关系为序。本节以范畴的语言重新表述这两个结果，并探讨这种情形是否对任意范畴都成立。

## 群

设$G$是一个群。对$g \in G$，左乘$\lambda_g \colon G \to G$是$h \mapsto g h$。凯莱定理（A3，@thm:act-cayley）说明，$g \mapsto \lambda_g$是从$G$到$G$的双射构成的群$S_G$的单同态。它是同态，因为$\lambda_g \lambda_k (h) = g k h = \lambda_{gk}(h)$；它是单射，因为$\lambda_g(1) = g$。@fig:yon-cayley画出了$S_3$中两个元素$s$和$t$的$\lambda_s$和$\lambda_t$。

$g \mapsto \lambda_g$的像有精确描述。对于$k \in G$，设$\rho_k \colon G \to G$为右乘$h \mapsto h k$。

::: theorem thm:yon-cayley (凯莱定理：精确形式)
设$G$是一个群。双射$\sigma \colon G \to G$与每个右乘可交换，即对所有$k \in G$都有$\sigma \circ \rho_k = \rho_k \circ \sigma$，当且仅当对某个$g \in G$有$\sigma = \lambda_g$。于是$g = \sigma(1)$。因此$G$同构于由$G$的所有与全部右乘可交换的双射构成的群。
:::

::: proof
首先，$\lambda_g(h k) = g h k = \lambda_g(h) k$，所以 $\lambda_g \circ \rho_k = \rho_k \circ \lambda_g$。反过来，设 $\sigma$ 与所有 $\rho_k$ 可交换，且设 $g = \sigma(1)$。对每个 $k \in G$，
$$ \sigma(k) = \sigma(\rho_k(1)) = \rho_k(\sigma(1)) = g k = \lambda_g(k) . $$
所以 $\sigma = \lambda_g$，而 $g$由 $\sigma$决定为 $\sigma(1)$。结合凯莱定理，$g \mapsto \lambda_g$是从 $G$到这个双射群的同构。
:::

::: lean thm:yon-cayley
:::

证明从一个值$\sigma$出发求出$\sigma(1)$，因为右乘可把$1$带到每个元素。这一步是Yoneda引理的核心。

## 偏序集

设 $(P, \le)$ 是一个偏序集。一个子集 $D \subseteq P$ 是一个*下集*，当 $y \le x$ 和 $x \in D$ 成立时，可推出 $y \in D$。对于 $x \in P$，集合 $\mathord{\downarrow} x = \{ y \in P : y \le x \}$ 是一个下集，即 $x$ 的下集。

::: proposition prop:yon-down-sets (下集嵌入)
设$P$是一个偏序集。对所有$x, x' \in P$，$x \le x'$当且仅当$\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$。因此$x \mapsto \mathord{\downarrow} x$是从$P$到$P$的下集（按包含关系排序）中的偏序同构。
:::

::: proof
设 $x \le x'$。若 $y \le x$，则 $y \le x'$由传递性得，故 $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$。反之，$x \in \mathord{\downarrow} x$因为 $x \le x$，所以 $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$得出 $x \le x'$。该映射是单射，因为 $\mathord{\downarrow} x = \mathord{\downarrow} x'$推出 $x \le x'$和 $x' \le x$，因而 $x = x'$。
:::

::: lean prop:yon-down-sets
:::

@fig:yon-down-sets展示了$12$的因数，按整除关系排序（@ex:cat-divisors）。这个偏序集有$10$个下集。其中六个形如$\mathord{\downarrow} x$，其余四个（例如$\{1, 2, 3\}$）不是。

::: figure fig:yon-down-sets {fig=f6-yon-down-sets width=0.85}
左：按整除关系排序的$12$的因数。右：这个偏序集的$10$个下集，按包含关系排序，每多一个元素的包含关系画一条边。六个用加重色标出的下集$\mathord{\downarrow} x$构成左侧偏序集的一个副本。程序列出所有下集，验证共有$10$个，并验证$x$整除$x'$当且仅当$\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$。
:::

## 问题

这两个结果都通过指向一个对象的态射来考察这个对象。在只有一个对象$\ast$的范畴$\mathsf{B}G$中，态射是$G$的元素，而$\lambda_g$是与$g$的左复合。在偏序集$P$对应的范畴中，存在态射$y \to x$当且仅当$y \le x$，因此$\mathord{\downarrow} x$是所有具有指向$x$的态射的对象构成的集合。

在一般范畴$\mathcal{C}$中，指向对象$X$的态射构成集合$\operatorname{Hom}(Y, X)$，每个对象$Y$对应一个这样的集合。根据第二章，它们构成同态函子$\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$（@def:fnt-hom-functors）。本章提出两个问题。

1. 在$X \mapsto \operatorname{Hom}(-, X)$下，$X$能否无损地映入函子范畴$\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$，正如$G$映入$S_G$，而$P$映入它的下集？
2. 在@thm:yon-cayley的证明中，与右乘可交换的映射由它在$1$处的值确定。这一步的一般形式是什么？

@sec:yon-lemma的Yoneda引理回答了第二个问题，@sec:yon-embedding的Yoneda嵌入回答了第一个问题：能。

::: check chk:yon-cayley
1. 在$\mathbb{Z}/4$中，用加法表示，将四个元素的排列$\lambda_1$写成一个循环。
2. 找出$S_3$的一个双射，它与每个左乘可交换，但本身不是左乘。
3. 在$12$的因数中，列出$\mathord{\downarrow} 6$，并找出一个不是形如$\mathord{\downarrow} x$的下集。
:::
