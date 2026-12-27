---
title: 练习
---

::: exercise exr:kpit-heights-xyz {level=1}
设$k$为一个域。求理想$(x)$和$(x, y)$在$k[x, y, z]$中的高度，以及商环的维数。验证@eq:kpit-height-dim。
:::

::: exercise exr:kpit-heights-z {level=1}
求$(6)$在$\mathbb{Z}$中的高度，以及$(2, x)$在$\mathbb{Z}[x]$中的高度。
:::

::: exercise exr:kpit-principal-prime {level=1}
由@thm:kpit-principal证明@prop:kpit-principal-prime。
:::

::: exercise exr:kpit-avoidance {level=2}
证明@prop:kpit-avoidance的下述加强形式。设$I_1, \dots, I_n$是$A$的理想，除$I_1$和$I_2$之外都是素理想。若一个理想$I$包含于$I_1 \cup \dots \cup I_n$，则它包含于某个$I_j$。
:::

::: exercise exr:kpit-avoidance-fails {level=2}
设$A = \mathbb{F}_2[x, y]/(x, y)^2$，$\mathfrak{m} = (x, y)$。证明：$\mathfrak{m}$是三个理想$(x)$、$(y)$和$(x + y)$的并，且不包含于其中任何一个。哪个@prop:kpit-avoidance的假设不成立？
:::

::: exercise exr:kpit-local-finite {level=2}
证明 @cor:kpit-local-finite。
:::

::: exercise exr:kpit-height-dim {level=2}
1. 设$A$是$k[x, y, z]/(xy, xz)$在$(x, y, z)$处的局部化，$I = (y, z)$。求$\operatorname{ht}(I)$、$\dim A/I$和$\dim A$，并证明@eq:kpit-height-dim中的不等式是严格的。
2. 设$A$是维数为$1$的诺特局部整环。证明对每个真理想$I$，@eq:kpit-height-dim都取等号。
:::

::: exercise exr:kpit-xy-zw {level=2}
证明$xy - zw$在$k[x, y, z, w]$中不可约，且$(xy - zw)$是高度为$1$的素理想。
:::

::: exercise exr:kpit-nonzerodivisor {level=3}
设$A$是诺特环，$x \in A$既不是$0$，也不是单位，也不是零因子。

1. 设$\mathfrak{p}$是$A$的一个极小素理想。证明$\mathfrak{p}$中的每一个非零元素都是零因子。利用$\mathfrak{p}A_{\mathfrak{p}}$是$A_{\mathfrak{p}}$的唯一素理想这一事实。
2. 由此推出，每个在$(x)$上极小的素理想，其高度都恰好为$1$，于是$\operatorname{ht}((x)) = 1$。
:::

::: exercise exr:kpit-height-quotient {level=3}
设$A$是诺特环，$\mathfrak{p}$是素理想，$x_1, \dots, x_n \in \mathfrak{p}$。令$I = (x_1, \dots, x_n)$。

1. 对$n = 1$，证明$\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/I) + 1$。将@thm:kpit-converse应用于$A/I$中的$\mathfrak{p}/I$，然后应用于$A$中的@thm:kpit-height。
2. 对$n$作归纳，证明$\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/I) + n$。
:::

::: exercise exr:kpit-converse-ideals {level=3}
设$A$为诺特环，$I$为真理想且满足$\operatorname{ht}(I) = n$。证明对每个$i \le n$，存在$x_1, \dots, x_n \in I$使得$\operatorname{ht}((x_1, \dots, x_i)) = i$成立。沿@thm:kpit-converse的证明进行。
:::

::: exercise exr:kpit-ufd {level=3}
证明@prop:kpit-ufd。对于从高度为$1$的素理想到唯一分解性这一方向，先证明：诺特整环的每个非零非单位元都是不可约元的乘积。
:::

::: exercise exr:kpit-polynomial-bound {level=3}
设$A \neq 0$为一个环，不必是诺特环。

1. 证明$A[x]$中素理想链里，至多有两个素理想在$A$中的收缩相同。使用@thm:lclz-fibre。
2. 由此推出$\dim A + 1 \le \dim A[x] \le 2 \dim A + 1$。
3. @thm:kpit-polynomial的证明在何处用到了$A$是诺特环这一条件？
:::

::: exercise exr:kpit-nagata {level=4 source=nagata1962}
分步证明@sec:kpit-examples中关于 Nagata 环$B = S^{-1}A$的断言。

1. 设$J$是$A$的一个理想，且包含于$\bigcup_i \mathfrak{p}_i$。证明$J$属于某个$\mathfrak{p}_i$。取$f \neq 0$∈$J$，并在出现于$f$中的有限个变量以及$J$中若干其他元素所构成的多项式环中进行讨论。
2. 由此推出，$B$的极大理想是$\mathfrak{p}_i B$，而且$B$中的每个非零元素只属于有限多个这样的极大理想。
3. 证明$B_{\mathfrak{p}_i B} \cong A_{\mathfrak{p}_i}$是$i$个变量的多项式环在域上的局部化。因此它是诺特环，维数为$i$。
4. 设$R$是一个环，其中每一个极大理想处的局部环$R_{\mathfrak{m}}$都是诺特环，且每个非零元素都包含在有限多个极大理想中。证明$R$是诺特环。由此可得$B$是诺特环，且满足$\dim B = \infty$。
:::

::: exercise exr:kpit-not-noetherian {level=3}
设$k$为一个域，$K = k(t)$、$D = k[t]_{(t)}$和$A = \{ f \in K[s] : f(0) \in D \}$。

1. 证明$\mathfrak{q} = sK[s]$和$\mathfrak{m} = \{ f \in A : f(0) \in tD \}$是$A$的素理想，且$\mathfrak{m}$是极大的。
2. 证明 $\mathfrak{m} = tA$。因此 $\mathfrak{m}$是主理想上的极小值，而 $(0) \subsetneq \mathfrak{q} \subsetneq \mathfrak{m}$给出 $\operatorname{ht}(\mathfrak{m}) \ge 2$。
3. 哪一个@thm:kpit-principal的假设不成立？找出一个在$A$中不终止的理想递增链。
:::

::: exercise exr:kpit-krull-argument {level=4 source=beachyweakley1984}
@thm:kpit-principal的符号幂论证并不需要诺特条件。设$(A, \mathfrak{m})$为局部环，不一定是诺特环，且$x \in \mathfrak{m}$使得$A/(x)$作为$A$-模具有有限长度。设$\mathfrak{q} \subsetneq \mathfrak{m}$为素理想，使得对无穷多个$n$，$\mathfrak{q}^{(n)}$都是有限生成的。

1. 证明 $x \notin \mathfrak{q}$，且存在 $N$，使得对所有 $n \ge N$都有 $\mathfrak{q}^{(n)} + (x) = \mathfrak{q}^{(n + 1)} + (x)$。
2. 证明：对每一个$n \ge N$，若$\mathfrak{q}^{(n)}$是有限生成的，则成立$\mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)}$。
3. 推导 $\operatorname{ht}(\mathfrak{q}) = 0$。
4. 推导@thm:kpit-principal。对于在$\mathfrak{m}$处局部化的环$A$中的@exr:kpit-not-noetherian，可推得$\mathfrak{q}A_{\mathfrak{m}}$的仅有有限多个符号幂是有限生成的。
:::

::: exercise exr:kpit-compute {level=2 compute=true}
在$k[x, y, z]$中分别对$(xy, xz)$和$(xy, yz, xz)$运行@alg:kpit-monomial-height。列出极小素理想及其高度，并描述零点集。然后对行由$(x, y, z, w)$和$(y, z, w, v)$构成的矩阵运行@alg:kpit-minors，并数出子式的个数。
:::

::: exercise exr:kpit-lean {level=2 lean=true}
在 Mathlib 中，理想的高度是 `Ideal.height`，覆盖 $I$ 的极小素理想是 `I.minimalPrimes`。证明主理想定理。

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] (x : R) (p : Ideal R)
    (hp : p ∈ (Ideal.span {x}).minimalPrimes) : p.height ≤ 1 := by
  sorry
```
:::
