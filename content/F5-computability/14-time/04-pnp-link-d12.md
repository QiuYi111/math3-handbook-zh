---
title: 链接：D12 中的 P 与 NP
---

## D12 的类 {#sec:pnp-link-classes link=D12}

本节与D12的第11章和第12章相关联。P 是D12中的类P（@def:npc-class-p）。@def:pnp-np的验证器是D12的验证器（@def:npc-verifier），其输入为$x \# y$，因此NP是D12中的类NP（@def:npc-class-np）。$\le_p$是@def:npc-reduction在多项式时间内的一种归约，NP完全表示为@def:npc-complete。

在@fig:pnp-opening的表格中，P 对应可判定集，NP 对应 c.e. 集（由@prop:pnp-np-sigma-one），coNP 对应 co-c.e. 集。库克与莱文的定理（@thm:ckl-cook-levin）对应于$K$的完备性（@exr:rice-k-complete）。但对角线论证证明$K$不可判定，而 P 与 NP 的关系仍是未决问题。

Fischer 与 Rabin 的界也适用于会猜测的机器 [@fischer1974]，所以普雷斯堡算术不属于 NP（@fig:pnp-classes）。

::: figure fig:pnp-classes {fig=f5-pnp-classes width=1.0}
P 包含于 NP，NP 包含于可判定集合，可判定集合包含于 c.e. 集合。回文和$\mathrm{BH}$属于 P。SAT 是 NP-完全的。普雷斯堡算术是可判定的，但不属于 NP。$K$是 c.e. 的且不可判定，其补集不是 c.e. 的。
:::
