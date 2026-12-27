---
title: 练习
---

::: exercise exr:lclz-z6 {level=1}
设$S = \{1, 2, 4\}$在$\mathbb{Z}/6$中。证明@thm:lclz-universal中的映射$S^{-1}(\mathbb{Z}/6) \to \mathbb{Z}/3$是同构。求$1/2$和$5/4$，作为$\mathbb{Z}/3$中的元素。
:::

::: exercise exr:lclz-odd {level=1}
设$S$为奇数集。证明$S^{-1}\mathbb{Z} = \mathbb{Z}_{(2)}$，并用@thm:lclz-prime-correspondence求出它的素理想。
:::

::: exercise exr:lclz-nilpotent {level=1}
证明$A_f = 0$当且仅当$f$是幂零的。
:::

::: exercise exr:lclz-residue {level=1}
求$\mathbb{Z}[x]$中素理想$(0)$、$(3)$、$(x)$和$(3, x)$的剩余域。
:::

::: exercise exr:lclz-away-quotient {level=2}
证明@prop:lclz-away-quotient。从映射$A[x] \to A_f$构建逆映射，该映射将$x$送至$1/f$。
:::

::: exercise exr:lclz-z12 {level=2}
证明当 $p \mid n$ 为素数时，$(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$ 成立，其中 $p^e$ 是能整除 $n$ 的最大的 $p$ 的幂。列出 $\mathbb{Z}/12$ 在其所有素数处的局部化。
:::

::: exercise exr:lclz-radical {level=2}
证明@prop:lclz-operations的第4部分：$S^{-1}\operatorname{rad}(I) = \operatorname{rad}(S^{-1}I)$。
:::

::: exercise exr:lclz-support-qz {level=2}
证明$\operatorname{Supp}_{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z})$是所有非零素数组成的集合，并且该集合在$\operatorname{Spec}\mathbb{Z}$中不闭。求$\operatorname{Ann}(\mathbb{Q}/\mathbb{Z})$。
:::

::: exercise exr:lclz-ann-local {level=2}
设$M$是有限生成的$A$-模。证明$S^{-1}\operatorname{Ann}(M) = \operatorname{Ann}(S^{-1}M)$。证明这对$M = \mathbb{Q}/\mathbb{Z}$和$S = \mathbb{Z} \setminus \{0\}$不成立。
:::

::: exercise exr:lclz-domain-not-local {level=2}
设$k$是一个域。证明$k \times k$在素理想处的局部化是域，且$k \times k$不是整环。因此，整环性不是局部性质。
:::

::: exercise exr:lclz-prime-correspondence {level=3}
证明@thm:lclz-prime-correspondence。对于不含$S$的素数$\mathfrak{p}$，证明$a/s \in S^{-1}\mathfrak{p}$蕴含$a \in \mathfrak{p}$，并证明$S^{-1}\mathfrak{p}$是素理想。
:::

::: exercise exr:lclz-fitting-generators {level=3}
按@prop:lclz-fitting-generators后面给出的两步证明它。
:::

::: exercise exr:lclz-product-fields {level=3}
设 $A = \prod_{n \ge 1} \mathbb{F}_2$。

1. 证明$A$中的每一个元素都是幂等的，且$A$不是诺特环。
2. 证明$A$的每个素理想都是极大的，并且对每个素理想$\mathfrak{p}$有$A_{\mathfrak{p}} \cong A/\mathfrak{p} \cong \mathbb{F}_2$。
:::

::: exercise exr:lclz-sqrt-5 {level=3}
求$\mathbb{Z} \to \mathbb{Z}[\sqrt{-5}]$在$2$、$3$和$5$处的纤维及其纤维环。哪些纤维包含非零幂零元？证明$2$处的点对应理想$(2, 1 + \sqrt{-5})$。
:::

::: exercise exr:lclz-krull {level=4 source=krull1938}
Krull 把只有一个极大理想的诺特环称为 Stellenring（处环），并以此类环为基础建立了维数理论。

1. 证明$\dim A = \sup_{\mathfrak{m}} \dim A_{\mathfrak{m}}$，其中$\mathfrak{m}$取遍$A$的所有极大理想。
2. 对于$A = k[x_1, \dots, x_n]$及点$a \in k^n$处的最大理想$\mathfrak{m}$，将$A_{\mathfrak{m}}$中的元素描述为在$a$附近的函数。说明该名称的合理性。
:::

::: exercise exr:lclz-chevalley {level=4 source=chevalley1943}
设$V$是代数闭域$k$上的仿射簇，其坐标环为$A$，$P$是一个点，极大理想为$\mathfrak{m}$。假设$A$是整环，其分式域为$K$。有理函数$f \in K$在$P$处有定义，当且仅当$f = g/h$，其中$g, h \in A$且$h(P) \neq 0$。

1. 证明$A_{\mathfrak{m}}$是在$P$处有定义的有理函数环。这是$V$在$P$处的局部环，Chevalley 把这类环称为局部环。
2. 证明：$\bigcap_{\mathfrak{m}} A_{\mathfrak{m}} = A$位于$K$中，一个在每一点都有定义的函数属于$A$。
:::

::: exercise exr:lclz-compute-360 {level=2 compute=true}
使用@alg:lclz-zn-local和@alg:lclz-fraction求$\mathbb{Z}/360$在其素理想处的局部化。验证映射$\mathbb{Z}/360 \to \prod_p (\mathbb{Z}/360)_{(p)}$是双射，并求$100$的像。
:::

::: exercise exr:lclz-lean {level=2 lean=true}
在 Mathlib 中，`R`在素数`P`处的局部化是`Localization.AtPrime P`。以该环是局部环的形式证明@prop:lclz-local。

```lean
import Mathlib

example (R : Type*) [CommRing R] (P : Ideal R) [P.IsPrime] :
    IsLocalRing (Localization.AtPrime P) := by
  sorry
```
:::
