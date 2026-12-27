---
title: 无穷小特征
---

卡西米尔元与$\mathfrak{g}$对易，并在$V(m)$上作为常数作用。我们现在考察所有与$\mathfrak{g}$对易的$U(\mathfrak{g})$中的元素。

## 中心作用于数量。

设 $Z(\mathfrak{g})$ 为环 $U(\mathfrak{g})$ 的中心，即所有满足以下条件的 $z$ 的集合：对所有 $u \in U(\mathfrak{g})$ 都有 $zu = uz$。第一章中同一字母表示李代数的中心。李代数 $\mathfrak{g}$ 的中心是 $0$，所以这里不需要它。

因为 $\mathfrak{g}$ 生成 $U(\mathfrak{g})$，所以与所有 $x \in \mathfrak{g}$ 交换的元素都属于 $Z(\mathfrak{g})$。@prop:ssla-casimir-commutes 的证明对 $U(\mathfrak{g})$ 成立，其中乘积取为 $U(\mathfrak{g})$ 的乘积 $x_iy_i$。因此，非退化对称不变形式的卡西米尔元属于 $Z(\mathfrak{g})$。

::: proposition prop:wchf-center-scalar (最高权重模的中心) {lean="none: needs the center of the enveloping algebra acting on highest weight modules; Mathlib does not have it"}
设 $\lambda \in H^*$。恰有一个代数同态 $\chi_\lambda : Z(\mathfrak{g}) \to \mathbb{C}$，使得每个 $z \in Z(\mathfrak{g})$ 在每个最高权为 $\lambda$ 的最高权模上都作用为数 $\chi_\lambda(z)$。
:::

::: proof
设 $z \in Z(\mathfrak{g})$，并设 $v_\lambda$ 为 $M(\lambda)$ 的生成元。对 $h \in H$，有 $hzv_\lambda = zhv_\lambda = \lambda(h)zv_\lambda$。所以 $zv_\lambda \in M(\lambda)_\lambda = \mathbb{C}v_\lambda$（@thm:hwm-structure），且对某个数 $\chi_\lambda(z)$ 有 $zv_\lambda = \chi_\lambda(z)v_\lambda$。对 $u \in U(\mathfrak{g})$，$zuv_\lambda = uzv_\lambda = \chi_\lambda(z)uv_\lambda$。所以 $z$ 作用在 $M(\lambda)$ 上就相当于 $\chi_\lambda(z)$。最高权为 $\lambda$ 的最高权模同构于 $M(\lambda)$（@prop:hwm-verma-universal）的一个商模，所以 $z$ 在它上面作用为同一个数。乘积 $zz'$ 作用为 $\chi_\lambda(z)\chi_\lambda(z')$，和与数乘也是同样的情形。所以 $\chi_\lambda$ 是同态。它唯一，因为 $M(\lambda) \neq 0$。
:::

::: definition def:wchf-infinitesimal (无穷小特征) {lean="none: needs highest weight modules and the center of the enveloping algebra, which Mathlib does not have"}
@prop:wchf-center-scalar 的同态 $\chi_\lambda : Z(\mathfrak{g}) \to \mathbb{C}$ 是 $M(\lambda)$ 的**无穷小特征**，也是 $L(\lambda)$ 的，以及每个最高权为 $\lambda$ 的其他最高权模的。
:::

这个对象与形式特征不同。它是中心上的一个函数，且不反映重数。

无穷小特征限制模之间的映射。如果存在非零同态 $M(\mu) \to M(\lambda)$，那么 $\chi_\mu = \chi_\lambda$。因为 $z$ 在两个像上都作用为相应的数。

## $\mathfrak{sl}_2$的情况

::: example ex:wchf-sl2-infinitesimal (具有同一无穷小特征的两个权重)
设 $\mathfrak{g} = \mathfrak{sl}_2$，并把数 $\lambda(h)$ 记为 $\lambda$。由 @prop:pbw-center-sl2，有 $Z(\mathfrak{g}) = \mathbb{C}[c]$，其中 $c = ef + fe + \tfrac12h^2$。在向量 $v_\lambda$ 上，我们得到 $fev_\lambda = 0$ 和 $efv_\lambda = \lambda v_\lambda$。所以
$$ \chi_\lambda(c) = \lambda + \tfrac12\lambda^2 = \tfrac12\lambda(\lambda + 2) = \tfrac12\bigl((\lambda + 1)^2 - 1\bigr) . $$ {#eq:wchf-sl2-scalar}
因为 $\mathbb{C}[c]$ 由 $c$ 生成，所以 $\chi_\lambda = \chi_\mu$ 当且仅当 $(\lambda + 1)^2 = (\mu + 1)^2$。因此权重 $\lambda$ 和 $-\lambda - 2$ 有相同的无穷小特征，且没有其他权重有这个特征。

这里 $\rho = 1$。两个权重通过 $\lambda \mapsto s(\lambda + \rho) - \rho$ 互相交换，其中 $s$ 是反射。对于整数 $m \geq 0$，模 $M(-m - 2)$ 是 $M(m)$ 的子模，我们将其商去得到 $V(m)$。
:::

元素$c$是形式$\operatorname{tr}(xy)$的$\mathbb{C}^2$的卡西米尔元素。$\mathfrak{sl}_2$的凯利形式为$4\operatorname{tr}(xy)$，因此其卡西米尔元素为$\tfrac14c$，其值为$\tfrac18\lambda(\lambda + 2)$（@ex:ssla-casimir-sl2）。在下一节中我们将使用凯利形式。

## 哈里斯–钱德拉定理

::: theorem thm:wchf-harish-chandra (哈里斯–钱德拉定理（不证明）) {lean="none: Mathlib has no theorem of Harish Chandra, and the book gives no proof"}
设$\mathfrak{g}$是定义在$\mathbb{C}$上的有限维半单李代数，且设$\lambda, \mu \in H^*$。则$\chi_\lambda = \chi_\mu$当且仅当
$$ \mu + \rho = w(\lambda + \rho) \quad \text{for some } w \in W . $$
:::

这是**哈里斯–钱德拉定理**［@harishchandra1951］。证明见［@etingof2024，定理 14.1］。它还说明更多：对每个 $z \in Z(\mathfrak{g})$，存在 $H^*$ 上的多项式函数 $f_z$，它在 $W$ 下不变，且对所有 $\lambda$ 有 $\chi_\lambda(z) = f_z(\lambda + \rho)$。映射 $z \mapsto f_z$ 是 $Z(\mathfrak{g})$ 到 $W$ 不变的多项式函数环上的同构。对 $\mathfrak{sl}_2$，函数 $\lambda \mapsto \chi_\lambda(z)$ 就是 $(\lambda + 1)^2$ 的多项式。

我们在任何证明中都不用这个定理。对特征公式，只需 $Z(\mathfrak{g})$ 中的一个元素——卡西米尔元就够了。它给出的条件比该定理更弱，如下例所示。@exr:wchf-linked 证明了该定理的一个方向。

::: example ex:wchf-casimir-weaker (卡西米尔元不能区分所有权重)
设 $\mathfrak{g} = \mathfrak{sl}_3$。模 $\mathbb{C}^3 = L(1, 0)$ 和 $(\mathbb{C}^3)^* = L(0, 1)$ 互为对偶，卡西米尔元在两者上取相同的值。因为在 $V^*$ 上，它作用为其在 $V$ 上作用的转置（另见 @eq:wchf-casimir-sl3）。但 $(1, 0) + \rho = (2, 1)$ 和 $(0, 1) + \rho = (1, 2)$ 是基本室中的两个不同点。所以它们不在同一个 $W$-轨道中（@prop:wgrp-fundamental-domain）。由哈里斯–钱德拉定理，$Z(\mathfrak{sl}_3)$ 中某个元素在两个模上作用为不同的数。
:::

::: check chk:wchf-infinitesimal
1. 对哪个 $\lambda \in \mathbb{C}$，$\lambda$ 不与 $\mathfrak{sl}_2$ 的其他权重共享无穷小特征？
2. 设$\mathfrak{g} = \mathfrak{sl}_3$和$\lambda = 0$。有多少个权重$\mu$具有$\chi_\mu = \chi_0$？与@ex:hwm-six比较。
:::
