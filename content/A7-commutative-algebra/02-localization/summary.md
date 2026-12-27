---
title: 本章小结
---

- 任何环的局部化 $S^{-1}A$ 由分数 $a/s$ 组成：当某个 $u \in S$ 使 $u(at - bs) = 0$（@def:lclz-localization）成立时，有 $a/s = b/t$。映射 $A \to S^{-1}A$ 的核是被某个 $s \in S$ 零化的元素之集，而 $S^{-1}A$ 是使 $S$ 中元素成为单位元的泛环（@thm:lclz-universal）。
- 主要情形是：对某个素数 $\mathfrak{p}$ 的 $A_{\mathfrak{p}}$，以及 $A_f$，其中 $A_f \cong A[x]/(fx - 1)$（@prop:lclz-away-quotient）。例如 $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$（@prop:lclz-z12）。
- $S^{-1}A$ 的每个理想都是扩张理想，$S^{-1}A$ 的素理想与 $A$ 中不含 $S$ 的素理想一一对应（@thm:lclz-prime-correspondence）。因此 $\operatorname{Spec} A_f$ 是 $D(f)$，而 $\operatorname{Spec} A_{\mathfrak{p}}$ 是含于 $\mathfrak{p}$ 的素理想之集。
- 环 $A_{\mathfrak{p}}$是局部环，其极大理想为 $\mathfrak{p}A_{\mathfrak{p}}$（@prop:lclz-local），且 $\operatorname{ht}\mathfrak{p} = \dim A_{\mathfrak{p}}$（@prop:lclz-height）。
- 模的局部化是正合的，并与有限和、有限交、商和根运算可交换（@prop:lclz-operations）。诺特环的局部化仍是诺特环（@prop:lclz-noetherian）。
- 消失、单射、满射、正合和约化都是局部性质（@prop:lclz-exact-local，@prop:lclz-reduced-local）。是整环、是诺特环、是自由模则不是。
- 对有限生成模，$\operatorname{Supp} M = V(\operatorname{Ann}(M))$，它是闭集（@thm:lclz-support）。支撑在正合列中相加（@prop:lclz-support-exact）。
- 每个素理想都有剩余域 $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$，即 $A/\mathfrak{p}$ 的分式域。$\operatorname{Spec} B \to \operatorname{Spec} A$ 在 $\mathfrak{p}$ 上的纤维是 $B \otimes_A k(\mathfrak{p})$ 的谱（@thm:lclz-fibre）。
- 由中山引理，$M_{\mathfrak{p}}$ 需要 $\dim_{k(\mathfrak{p})} M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}}$ 个生成元（@prop:lclz-generators）。它至多需要 $j$ 个生成元，当且仅当 $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$（@prop:lclz-fitting-generators）。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $S^{-1}A$ | 环 $A$ 在乘法集 $S$ 处的局部化 | @sec:lclz-opening |
| $A_f$ | $A$ 在 $f$ 的幂处的局部化 | @sec:lclz-examples |
| $A_{\mathfrak{p}}$ | $A$ 在素理想 $\mathfrak{p}$ 的补集处的局部化 | @sec:lclz-examples |
| $\operatorname{Supp} M$ | 模 $M$ 的支撑，即满足 $M_{\mathfrak{p}} \ne 0$ 的素理想 $\mathfrak{p}$ 之集 | @sec:lclz-support |
| $k(\mathfrak{p})$ | 素理想 $\mathfrak{p}$ 的剩余域，$A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ | @sec:lclz-fibres |
