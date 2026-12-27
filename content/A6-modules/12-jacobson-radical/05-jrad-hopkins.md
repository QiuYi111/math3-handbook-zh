---
title: 霍普金斯-列维茨基定理
---

## 半单层

第9章曾指出，左阿廷环是左诺特环。其证明用$J$的幂把环切成若干层。每一层都是半单的，而对半单模，两个链条件一致。

::: lemma lem:jrad-semisimple-chains (半单模中的链)
设 $M = \bigoplus_{a \in A} S_a$ 是若干单模的直和。则 $M$ 是阿廷模当且仅当 $A$ 是有限的，并且是诺特模当且仅当 $A$ 是有限的。当 $A$ 有限时，$M$ 的长度为 $|A|$。
:::

::: proof
若$A$有限，则和式$S_{a_1} \oplus \dots \oplus S_{a_i}$构成长度为$|A|$的合成列，因此$M$具有有限长度，且满足两个链条件（@thm:flen-finite-length）。若$A$无限，则选取互不相同的$a_1, a_2, \ldots \in A$。和式$\bigoplus_{i \leq n} S_{a_i}$一直增大，和式$\bigoplus_{a \neq a_1, \dots, a_n} S_a$一直变小。
:::

::: lean lem:jrad-semisimple-chains
:::

## 定理

::: theorem thm:jrad-hopkins-levitzki (霍普金斯-列维茨基定理)
设$R$是一个左阿廷环，$M$是一个左$R$-模。则$M$是阿廷模当且仅当$M$是诺特模；此时$M$具有有限长度。特别地，$R$是左诺特环。
:::

::: proof
设 $J = J(R)$，其中 $J^k = 0$（@thm:jrad-artinian-nilpotent），并考虑
$$ M \supseteq JM \supseteq J^2 M \supseteq \dots \supseteq J^k M = 0 . $$
每一层$V_i = J^i M / J^{i+1} M$都被$J$零化，因此它是$R/J$上的模，其$R$-子模就是其$R/J$-子模。由于$R/J$是半单的（@thm:jrad-semisimple-quotient），$V_i$是半单模（@thm:ssm-ring-modules）。

假设 $M$ 是阿廷模。那么每个 $V_i$ 都是阿廷模，因为它是子模（@prop:flen-extension）的商模。由 @lem:jrad-semisimple-chains 知，每个 $V_i$ 具有有限长度。对 $i$ 从大到小做归纳，从 $J^kM = 0$ 出发并结合 @thm:flen-length-additive，可得每个 $J^iM$ 具有有限长度，因此 $M$ 也具有有限长度。于是 $M$ 是诺特模。如果 $M$ 是诺特模，将“阿廷模”替换为“诺特模”后可做同样的论证，得到有限长度，因此 $M$ 是阿廷模。取 $M = R$ 就得到最后一句话。
:::

::: lean thm:jrad-hopkins-levitzki
:::

证明给出了长度：$\ell(M) = \sum_i \ell(J^i M / J^{i+1} M)$。对于$R = T_3(k)$，观察左模$R$。左乘$E_{jj}$使第$j$行的元素保持不变，其余元素变为零。因此$R/J \cong S_1 \oplus S_2 \oplus S_3$，而$J/J^2$由$E_{12}$和$E_{23}$的像张成，是$S_1 \oplus S_2$，且$J^2 = kE_{13}$是$S_1$（@fig:jrad-filtration）。所以$\ell(R) = 3 + 2 + 1 = 6 = \dim_k R$。因子$S_1$出现三次，$S_2$出现两次，$S_3$出现一次。

::: figure fig:jrad-filtration {fig=a6-jrad-filtration width=0.9}
$R = T_3(k)$ 作为左模的滤过 $R \supset J \supset J^2 \supset 0$。每一层都是半单的：$R/J \cong S_1 \oplus S_2 \oplus S_3$、$J/J^2 \cong S_1 \oplus S_2$ 和 $J^2 \cong S_1$。元素 $E_{jl}$ 张成一个 $S_j$ 的副本，因为 $E_{jj}$ 是固定它的对角单位元。
:::

对于 $R = \mathbb{F}_2[C_4] \cong \mathbb{F}_2[u]/(u^4)$，结合 $u = g - 1$，四个层都是 $\mathbb{F}_2$ 的副本，因此 $\ell(R) = 4$（@fig:jrad-loewy）。每个 $f \neq 0$ 在 $R$ 中是 $u^i v$ 与 $i < 4$，而 $v$ 是一个单位。因此理想为 $0$、$(u^3)$、$(u^2)$、$(u)$ 和 $R$，它们构成一条链。

::: figure fig:jrad-loewy {fig=a6-jrad-loewy width=0.6}
$R = \mathbb{F}_2[C_4]$的层，带有$u = g - 1$。每个框都是平凡模$\mathbb{F}_2$的一个复本，由$u^i$在$J^i/J^{i+1}$中的像张成。乘以$u$将每个框移动到下方的框，最底层的框是$J^3 = \mathbb{F}_2 u^3$。
:::

## 模的版本不成立

在不是阿廷环的环上，阿廷模不一定是诺特模。普鲁弗群$\mathbb{Z}(p^\infty)$是一个阿廷$\mathbb{Z}$-模，但它不是诺特模（@prop:flen-prufer）。这并不违背定理，因为$\mathbb{Z}$不是阿廷环。环$\mathbb{Z}$是诺特环，因此反方向也不成立：诺特环可以有诺特模（例如$\mathbb{Z}$本身），却不是阿廷模。

::: check chk:jrad-hopkins
1. 从其层次$R/J$、$J/J^2$和$J^2$求$\mathbb{Z}/72$的长度。
2. 求$\mathbb{F}_3[C_6]$作为它自身的模时的长度。
3. $\mathbb{Z}(p^\infty)$是$\mathbb{Z}$上的有限长度模吗？
:::
