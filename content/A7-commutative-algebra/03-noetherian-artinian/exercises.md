---
title: 练习
---

::: exercise exr:nart-zn-length {level=1}
证明 $\mathbb{Z}/n$ 对于 $n \ge 1$ 是阿廷环，且其作为自身模的长度等于 $n$ 的素因子个数（含重数）。求 $\ell(\mathbb{Z}/360)$。
:::

::: exercise exr:nart-cubic {level=1}
证明 $\mathbb{Q}[x]/(x^3 - x) \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}$，并找出每个因子作为至多次数为 $2$ 的多项式的幂等元。
:::

::: exercise exr:nart-chain {level=1}
证明 $k[x]/(x^n)$ 的理想就是 $0 \le i \le n$ 时得到的 $(x^i)$，且它们构成一条链。由此推出其长度为 $n$。
:::

::: exercise exr:nart-radical-power {level=2}
证明 @prop:nart-radical-power。若 $a_1, \dots, a_m$ 生成 $\operatorname{rad}(I)$ 和 $a_i^{n_i} \in I$，则 $N = n_1 + \dots + n_m - m + 1$ 成立。
:::

::: exercise exr:nart-primes-maximal {level=2}
直接证明 @prop:nart-primes-maximal。对阿廷整环 $A/\mathfrak{p}$ 中的 $x \neq 0$，利用链 $(x) \supseteq (x^2) \supseteq \cdots$ 找到满足 $x^n = x^{n + 1} y$ 的 $y$，并证明 $xy = 1$。
:::

::: exercise exr:nart-finite-algebra {level=2}
证明公式@eq:nart-finite-algebra。首先证明局部环$(B, \mathfrak{n})$上的简单模同构于$B/\mathfrak{n}$。
:::

::: exercise exr:nart-idempotents {level=2}
证明：有 $r$ 个极大理想的阿廷环恰好有 $2^r$ 个幂等元。对 $\mathbb{Z}/n$，验证 A4，@prop:rcrt-idempotents-zn 中的计数。将 $\mathbb{Z}/n$ 的幂等元与 $n$ 的素因子集合一一对应。
:::

::: exercise exr:nart-embedded {level=2}
设 $A = k[x, y]/(x^2, xy)$。证明 $A$ 是维数为 $1$ 的诺特环，并找出一个永不终止的下降理想链。
:::

::: exercise exr:nart-square-zero {level=2}
设 $A = k[x, y]/(x, y)^2$。证明 $A$ 的理想是 $A$，而 $k$-子空间是 $\mathfrak{m} = (x, y)$。列出 $k = \mathbb{F}_2$ 的（所有）理想，并找出 $A$ 的一个合成列。
:::

::: exercise exr:nart-product-primes {level=2}
设$A$是诺特环。用诺特归纳法证明：每个真理想$I$都包含素理想$\mathfrak{p}_1 \cdots \mathfrak{p}_n$的乘积，而这些素理想包含$I$。由此推得，无需第一章的拓扑知识，$I$的极小素理想只有有限个。
:::

::: exercise exr:nart-cohen {level=3}
完成@thm:nart-cohen的证明。证明一个链中所有不是有限生成的理想之并也不是有限生成的，并证明@eq:nart-cohen。
:::

::: exercise exr:nart-structure-unique {level=3}
证明@thm:nart-structure中的唯一性。若$A \cong B_1 \times \dots \times B_s$，其局部环为$B_j$，求$A$的极大理想，并证明在第$j$个极大理想处局部化得到$B_j$。
:::

::: exercise exr:nart-powers {level=3}
设$A$是诺特环，$\mathfrak{m}$是极大理想。证明对任意$n \ge 1$，$A/\mathfrak{m}^n$都是阿廷局部环。对于$A = k[x_1, \dots, x_d]$和$\mathfrak{m} = (x_1, \dots, x_d)$，证明$\ell(A/\mathfrak{m}^n) = \binom{n + d - 1}{d}$。
:::

::: exercise exr:nart-finite-residue {level=3}
证明：若阿廷环的每个剩余域都是有限域，则该环是有限环。
:::

::: exercise exr:nart-akizuki {level=4 source=akizuki1935}
阿基津证明：若一个交换环具有$1$，且其理想的下降链终止，则该环是诺特环。

1. 设$A$是一个阿廷环，$K$是其一个最小的非零理想。证明：对任意$a \neq 0$∈$K$，有$K = (a)$；且对极大理想$\mathfrak{m}$，有$K \cong A/\mathfrak{m}$。
2. 设$A$为一个阿廷环，$1$和$J$为其雅各布森根。取$N$，其中$J^N = J^{N + 1}$，并定义$I = J^N$。若$I \neq 0$，则选取一个理想$K$，使其满足$IK \neq 0$。证明$K = (a)$是主理想的，且$Ia = (a)$，从而与$a = ya$、$y \in J$矛盾。
3. A6，@exr:jrad-hopkins1939，说明没有$1$的环可以是阿廷环而不是诺特环。第2部分在哪里用到了$1$？
:::

::: exercise exr:nart-hopkins {level=4 source=hopkins1939}
霍普金斯和列维茨基证明了：左阿廷环（不必是交换环）是左诺特环 [@levitzki1940]。

1. 设$k$是域，$T$是$k$上的$2 \times 2$上三角矩阵环。求$T$作为其自身的左模的一个合成列及其长度。
2. 证明严格上三角矩阵构成$T$的雅各布森根，且其平方为$0$。
3. 设$R$是左阿廷环，雅各布森根为$J$，满足$J^n = 0$，且$R/J$是半单环。说明@lem:nart-chain-length的证明如何表明$R$具有有限长度。
:::

::: exercise exr:nart-compute {level=2 compute=true}
使用@alg:nart-split-zn和@alg:nart-split-poly。用幂等元将$\mathbb{Z}/360$分解为局部分量。然后验证$\mathbb{Q}[x]/(x^4 - 1)$的幂等元为$e_1 = \tfrac14 (x + 1)(x^2 + 1)$、$e_{-1} = -\tfrac14 (x - 1)(x^2 + 1)$和$e_i = \tfrac12 (1 - x^2)$，以及它们的和。将它们模$5$约化，并与$p = 5$的输出比较。模$2$时会怎样？
:::

::: exercise exr:nart-lean {level=2 lean=true}
在 Mathlib 中，维数为$0$的环是满足`Ring.KrullDimLE 0 R`的环。陈述@thm:nart-akizuki并在 Mathlib 中给出证明。

```lean
import Mathlib

example (R : Type*) [CommRing R] :
    IsArtinianRing R ↔ IsNoetherianRing R ∧ Ring.KrullDimLE 0 R := by
  sorry
```
:::
