---
title: 根与半单代数
---

在举例之前，域 $k$ 是任意的；举例中的代数在 $\mathbb{C}$ 上。

::: definition def:nsol-semisimple (半单李代数)
有限维李代数 $L$ 是**半单李代数**，如果 $L \ne 0$ 且 $\operatorname{Rad} L = 0$。
:::

::: lean def:nsol-semisimple
:::

::: example ex:nsol-semisimple-examples (是否半单？)
1. 设 $L$ 是单的，如第1章所定义：$L$ 不是阿贝尔的，它只有 $0$ 和 $L$ 两个理想。于是 $[L, L]$ 是非零理想，所以 $[L, L] = L$，并对所有 $i$ 都有 $L^{(i)} = L$。因此 $L$ 不可解，且 $\operatorname{Rad} L$ 是 $0$。所以每个单李代数都是半单的。特别地，当 $k$ 的特征不是 $2$ 时，$\mathfrak{sl}_2$ 是半单的。
2. 一个可解代数$L \ne 0$，例如$\mathfrak{b}_n$或$\mathfrak{n}_n$，具有$\operatorname{Rad} L = L$，因此它不是半单的。
3. 标量矩阵$kI$构成$\mathfrak{gl}_n$的一个阿贝尔理想，因此$\mathfrak{gl}_n$不是半单的。
:::

::: pitfall
第1项中的假设很重要。若 $k$ 的特征为 $2$，则在 $\mathfrak{sl}_2$ 中 $[h, e] = 2e = 0$ 且 $[h, f] = -2f = 0$，又有 $[e, f] = h$。所以 $h$ 是中心元，$\mathfrak{sl}_2$ 是海森堡代数。它是幂零的，且 $\operatorname{Rad} \mathfrak{sl}_2 = \mathfrak{sl}_2$。
:::

::: proposition prop:nsol-quotient-semisimple (对根取商) {lean="none: Mathlib has the radical but does not state that the quotient by it is semisimple"}
设$L$为一个有限维且不可解的李代数，则$L/\operatorname{Rad} L$是半单的。
:::

::: proof
记 $R = \operatorname{Rad} L$。由于 $L$ 不可解，$R \ne L$，因此 $L/R \ne 0$。设 $\bar{J}$ 是 $L/R$ 的可解理想。由第1章理想的对应关系，$\bar{J} = J/R$，其中 $J$ 是 $L$ 中包含 $R$ 的理想。 $R$ 和 $J/R$ 都可解，所以由 @prop:nsol-solvable-closed 的第3部分知 $J$ 可解。于是 $J \subseteq R$，且 $\bar{J} = 0$。
:::

::: proposition prop:nsol-no-abelian (没有阿贝尔理想)
设$L \ne 0$为有限维李代数。则$L$是半单的，当且仅当$L$没有非零阿贝尔理想。
:::

::: proof
阿贝尔理想是可解的，所以它包含于 $\operatorname{Rad} L$。因此若 $L$ 是半单的，每个阿贝尔理想都是 $0$。反过来，设 $R = \operatorname{Rad} L \ne 0$。由于 $R$ 可解，存在某个导出项 $R^{(m)}$ 不等于 $0$，而 $R^{(m+1)} = 0$。由对 $i$ 的归纳，每个 $R^{(i)}$ 都是 $L$ 的理想，因为当 $I$ 和 $J$ 是理想时，$[I, J]$ 是 $L$ 的理想（@sec:nsol-solvable）。所以 $R^{(m)}$ 是 $L$ 的非零理想，而 $[R^{(m)}, R^{(m)}] = R^{(m+1)} = 0$ 表明它是阿贝尔的。
:::

::: lean prop:nsol-no-abelian
:::

@exr:nsol-no-abelian 中用幂零理想代替阿贝尔理想。

::: example ex:nsol-radical-gl2 (一般线性代数的根)
设 $k = \mathbb{C}$。定义 $\pi \colon \mathfrak{gl}_2 \to \mathfrak{sl}_2$ 如下：

$$
\pi(x) = x - \frac{\operatorname{tr} x}{2} I.
$$

它是线性的，且是满射，核为 $\mathbb{C}I$。它保持括号：因为 $I$ 是中心元，$[\pi(x), \pi(y)] = [x, y]$，而 $[x, y]$ 的迹为 $0$，所以 $\pi([x, y]) = [x, y]$。因此 $\mathfrak{gl}_2/\mathbb{C}I \cong \mathfrak{sl}_2$。现在由 @prop:nsol-solvable-closed 知，$\pi(\operatorname{Rad} \mathfrak{gl}_2)$ 是 $\mathfrak{sl}_2$ 的可解理想，所以它是 $0$。因此 $\operatorname{Rad} \mathfrak{gl}_2 \subseteq \mathbb{C}I$。直线 $\mathbb{C}I$ 是阿贝尔理想，所以 $\operatorname{Rad} \mathfrak{gl}_2 = \mathbb{C}I$（@fig:nsol-radical）。这里作为向量空间，$\mathfrak{gl}_2 = \mathfrak{sl}_2 \oplus \mathbb{C}I$；且 $\mathfrak{sl}_2$ 是一个满射到商代数上的子代数。
:::

::: figure fig:nsol-radical {fig=a9-nsol-radical width=0.9}
把代数 $\mathfrak{gl}_2$ 看成一个 $4$ 维的盒子，分成 $1$ 维的根 $\mathbb{C}I$ 和 $3$ 维的子代数 $\mathfrak{sl}_2$。标记为 $\pi$ 的箭头把 $\mathfrak{gl}_2$ 满射到 $\mathfrak{sl}_2$ 上，并把 $\mathbb{C}I$ 送到 $0$。
:::

$\mathfrak{gl}_2$ 的分解是利维一般定理的一个特例。设 $L$ 是特征为 $0$ 的域上的有限维李代数。利维定理断言：$L$ 有一个子代数 $S$，使得作为向量空间 $L = S \oplus \operatorname{Rad} L$。这样的 $S$ 满射到 $L/\operatorname{Rad} L$ 上，核为 $S \cap \operatorname{Rad} L = 0$，所以 $S$ 同构于 $L/\operatorname{Rad} L$。由 @prop:nsol-quotient-semisimple 知，$S$ 是 $0$ 或半单的。这里不给出证明，证明见[@jacobson1962]。第5章将借助韦伊完全可约定理再次讨论它。

子代数$S$不一定与$\operatorname{Rad} L$可交换，如下例所示。因此$L$不一定作为李代数是$S$与$\operatorname{Rad} L$的直和。

::: example ex:nsol-levi-affine (不是直积的李维分解)
在 $\mathbb{C}$ 上的 $\mathfrak{gl}_3$ 中，设 $L$ 是左上角块为 $a \in \mathfrak{sl}_2$ 的矩阵组成的集合。对角线上方第 $3$ 列的元素任意，其余元素都是 $0$。设 $V$ 是 $E_{13}$ 和 $E_{23}$ 的张成空间，设 $S$ 是该块中 $\mathfrak{sl}_2$ 的副本。对 $a \in S$，括号 $[a, E_{i3}]$ 是把列 $a e_i$ 放在第 $3$ 列，且 $[E_{13}, E_{23}] = 0$。所以 $V$ 是阿贝尔理想，且 $L/V \cong \mathfrak{sl}_2$。与 @ex:nsol-radical-gl2 一样，$\operatorname{Rad} L = V$ 且 $L = S \oplus V$。但 $[E_{11} - E_{22}, E_{13}] = E_{13}$，所以 $S$ 在 $V$ 上的作用与在自然模 $\mathbb{C}^2$ 上相同，且 $[S, V] = V$。
:::

::: check chk:nsol-semisimple
1. 代数$L_\mu$是否是@prop:nsol-dim-three的半单代数？求它的根。
2. 设 $L = \mathfrak{sl}_2 \oplus \mathbb{C}z$以 $z$为中心。求 $\operatorname{Rad} L$。
3. 证明一个半单$L$具有$Z(L) = 0$。
:::
