---
title: 本章小结
---

- 商环、局部化、有限生成代数以及Noetherian环的有限积仍是Noetherian环（@prop:nart-stability）。在Noetherian环中，Noetherian归纳法可对所有理想逐步证明某一性质（@prop:nart-noetherian-induction）。
- 在诺特环中，$\operatorname{rad}(I)$的某个幂属于$I$，且幂零根是幂零的（@prop:nart-radical-power）。这在$k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$中不成立。
- Cohen 定理：若一个环的素理想都是有限生成的，则该环是诺特环（@thm:nart-cohen）。若一个环的素理想都是主理想，则该环是主理想环（@prop:nart-principal-primes）。
- 在阿廷环中，每一个素理想都是极大理想（@prop:nart-primes-maximal），极大理想的个数是有限的（@prop:nart-finite-maximal），它们的交集，即nilradical，是幂零的（@cor:nart-artinian-radical）。
- 若极大理想的乘积为$0$，则环是诺特环当且仅当它是阿廷环，此时它具有有限长度（@lem:nart-chain-length）。
- Akizuki 定理：一个环是阿廷环，当且仅当它是诺特环且每个素理想都是极大理想（@thm:nart-akizuki）。
- 一个阿廷环是其有限多个极大理想处局部化的直积，并且这种分解为局部环的方式是唯一的（@thm:nart-structure）。它有$2^r$个幂等元，其中$r$是极大理想的个数。
- 一个阿廷局部环$(A, \mathfrak{m}, k)$满足$\mathfrak{m}^n = 0$和$\ell(A) = \sum_i \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1}$（@prop:nart-local-length）。
- 域$k$上的有限代数$\dim_k A = \sum_i \ell(A_{\mathfrak{m}_i}) [A/\mathfrak{m}_i : k]$满足@prop:nart-finite-algebra。
- 一个诺特环是阿廷环，当且仅当它的谱是有限且离散的（@cor:nart-discrete）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\ell(M)$ | 模 $M$ 的长度，即合成列的长度 | @sec:nart-akizuki |
| $(P : a)$ | $x$ 在 $P$ 中关于 $xa$ 的理想 | @sec:nart-cohen |
| $(A, \mathfrak{m}, k)$ | 局部环 $A$，其极大理想为 $\mathfrak{m}$，剩余域为 $k$ | @sec:nart-local |
