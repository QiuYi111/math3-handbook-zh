---
title: 完备化是平坦的
---

设 $\hat{A}$ 是环 $A$ 的 $I$-进完备化（@def:acmp-completion）。对于诺特环上的有限生成模 $M$，第8章证明了两件事：完备化保持有限生成模的短正合列正合（@thm:acmp-exact），且 $\alpha_M : \hat{A} \otimes_A M \to \hat{M}$ 是同构（@prop:acmp-tensor）。这两件事都不能推广到所有模。例如，取 $A = \mathbb{Z}$ 和 $I = (p)$。则 $\hat{A} \otimes \mathbb{Q} = \mathbb{Z}_p \otimes \mathbb{Q} \ne 0$，而 $\hat{\mathbb{Q}} = 0$，因为 $p^n\mathbb{Q} = \mathbb{Q}$。不过，$\hat{A} \otimes_A -$ 对所有模都正合，因为平坦性只需在理想上检验。

::: proposition prop:flt-completion (完备化是平坦的)
设 $A$ 是诺特环，$I$ 是理想，$\hat{A}$ 是 $A$ 的 $I$-进完备化。

1. $\hat{A}$ 在 $A$ 上是平坦的。
2. $\hat{A}$ 在 $A$ 上是忠实平坦的，当且仅当 $I$ 属于 $A$ 的雅各布森根，即属于每个极大理想。
:::

::: proof
1. 设 $J$ 是 $A$ 的理想。由于 $A$ 是诺特环，它由有限个元素生成。对 $0 \to J \to A \to A/J \to 0$ 应用 @thm:acmp-exact 的第2部分，映射 $\hat{J} \to \hat{A}$ 是单射。方图
$$ \begin{array}{ccc} \hat{A} \otimes_A J & \longrightarrow & \hat{A} \otimes_A A \\ \downarrow & & \downarrow \\ \hat{J} & \longrightarrow & \hat{A} \end{array} $$ {#eq:flt-completion-square}
交换，且其垂直映射 $\alpha_J$ 和 $\alpha_A$ 由 @prop:acmp-tensor 都是同构。所以 $\hat{A} \otimes_A J \to \hat{A}$ 是单射，由 @thm:flt-ideal-criterion，$\hat{A}$ 是平坦的。
2. 设$\mathfrak{m}$为一个极大理想。由A6中的@thm:tnsm-quotient及@prop:acmp-tensor，$\hat{A}/\mathfrak{m}\hat{A}$是$A/\mathfrak{m}$的$I$-进完备化。若$I \subseteq \mathfrak{m}$，则$I^n(A/\mathfrak{m}) = 0$对$n \ge 1$成立，且完备化为$A/\mathfrak{m} \neq 0$。若$I \not\subseteq \mathfrak{m}$，则$I(A/\mathfrak{m}) = A/\mathfrak{m}$，且完备化为$0$。因此，$\mathfrak{m}\hat{A} \ne \hat{A}$对所有$\mathfrak{m}$成立当且仅当$I$包含于其中每一个之中。应用@thm:flt-faithful。
:::

::: lean prop:flt-completion
:::

对 $A = \mathbb{Z}$ 和 $I = (p)$，这两部分如下。$\mathbb{Z}_p$ 是 $p$-进整数环，它在 $\mathbb{Z}$ 上是平坦的，这也可由它无挠得到。它不是忠实平坦的，因为对每个素数 $\ell \neq p$，$\ell\mathbb{Z}_p = \mathbb{Z}_p$。映射 $\mathbb{Z}_{(p)} \to \mathbb{Z}_p$ 是忠实平坦的。所以，一个系数在 $\mathbb{Z}_{(p)}$ 中的线性方程组若在 $\mathbb{Z}_p$ 中有解，则在 $\mathbb{Z}_{(p)}$ 中也有解，见 @eq:flt-contract 后的注记。非线性方程则不同：由亨泽尔引理，$x^2 = 2$ 在 $\mathbb{Z}_7$ 中有解，而在 $\mathbb{Z}_{(7)}$ 中无解。同样，对 $(x)$-进完备化，$k[x] \to k[[x]]$ 是平坦的，且 $k[x]_{(x)} \to k[[x]]$ 是忠实平坦的。

设 $(A, \mathfrak{m})$ 是诺特局部环，$\hat{A}$ 是它的 $\mathfrak{m}$-进完备化。它是诺特局部环，极大理想为 $\mathfrak{m}\hat{A}$（@thm:acmp-noetherian，@prop:acmp-local）。所以 $A \to \hat{A}$ 是平坦的局部同态，其纤维环 $\hat{A}/\mathfrak{m}\hat{A}$ 是域。因此由 @eq:flt-dimension 得 $\dim \hat{A} = \dim A$，这是第9章用希尔伯特-萨缪尔函数证明的（@cor:hsam-completion）。由 @eq:flt-contract 再次得：对每个理想 $J$，$J\hat{A} \cap A = J$（@cor:acmp-embeds）。

证明需要诺特环来支持@thm:acmp-exact，这基于Artin-Rees引理，也适用于@prop:acmp-tensor。

::: check chk:flt-completion
1. 设 $A = \mathbb{Z}/6$ 和 $I = (2)$。求 $\hat{A}$，并验证 @prop:flt-completion 的两部分。
2. $k[x, y] \to k[[x, y]]$ 是忠实平坦的吗？
3. 为什么 $\hat{\mathbb{Q}} = 0$ 不与“$\mathbb{Z}_p$ 在 $\mathbb{Z}$ 上平坦”矛盾？
:::
