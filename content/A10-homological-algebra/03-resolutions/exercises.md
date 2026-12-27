---
title: 练习
---

::: exercise exr:resl-z6-z36 {level=1}
求$\mathbb{Z}/6$在$\mathbb{Z}/36$上的一个自由分解，并证明$\operatorname{pd} \mathbb{Z}/6 = \infty$在此环上成立。
:::

::: exercise exr:resl-zn-over-z {level=1}
证明@ex:resl-z-injective的序列$0 \to \mathbb{Z}/n \to \mathbb{Q}/\mathbb{Z} \xrightarrow{n} \mathbb{Q}/\mathbb{Z} \to 0$对$n \geq 1$正合。对$m \geq 1$，把$\operatorname{Hom}(\mathbb{Z}/m, -)$作用在两个单射项上，并求得上同调。
:::

::: exercise exr:resl-lift-three {level=1}
设$P$是$\mathbb{Z}/4$的分解$\mathbb{Z} \xrightarrow{4} \mathbb{Z}$。求$\mathbb{Z}/4$上乘以$3$到$P$的所有提升，并求任意两个提升之间的同伦。
:::

::: exercise exr:resl-pd-sum {level=1}
证明：在有足够多投射对象的阿贝尔范畴中，$\operatorname{pd}(M \oplus N) = \max(\operatorname{pd} M, \operatorname{pd} N)$成立。
:::

::: exercise exr:resl-unique {level=2}
由@thm:resl-comparison证明@cor:resl-unique。
:::

::: exercise exr:resl-schanuel {level=2}
证明 @prop:resl-schanuel。（提示：令 $W$ 为 $(f, -f')\colon P \oplus P' \to M$ 的核。通过覆盖证明 $W \to P'$ 是满射，其核为 $K$。）
:::

::: exercise exr:resl-finite-groups {level=2}
证明$0$是有限阿贝尔群范畴中唯一的投射对象。（提示：对每个$m$，将非零映射$P \to \mathbb{Z}/p$经$\mathbb{Z}/p^m$提升。）
:::

::: exercise exr:resl-product {level=2}
设$I$是阿贝尔范畴中一族对象$I_j$的积，并假设它存在。证明：若所有$I_j$都是单射的，则$I$是单射的；若$I$是单射的，则所有$I_j$都是单射的。
:::

::: exercise exr:resl-zn-injective {level=2}
用 Baer 判别法证明$\mathbb{Z}/n$是$\mathbb{Z}/n$上的单射模。$\mathbb{Z}/2$在$\mathbb{Z}/4$上是单射的吗？在$\mathbb{Z}/6$上呢？
:::

::: exercise exr:resl-finite-index {level=2}
设$A$是无挠阿贝尔群，$B$是有限指数的子群。证明$A$的单射包也是$B$的单射包。给出一个带挠的群$A$，使这个结论不成立。
:::

::: exercise exr:resl-minimal-summand {level=3}
证明 @prop:resl-minimal-injective。

1. 设$\varphi\colon I \to J$和$\psi\colon J \to I$都是$1_M$的提升。对$n$作归纳，证明$\psi^n\varphi^n$是同构。
2. 由此推出：对单射模复形$T$，有$J \cong I \oplus T$，且$T$是可缩的。
3. 证明：若$T = 0$，则$J$也是极小的，且$I$的长度为$\operatorname{id} M$。
:::

::: exercise exr:resl-pid {level=3}
设$R$为主理想整环。证明：对每一个$R$-模$M$，有$\operatorname{id} M \leq 1$。对于哪些有限生成的$M$，有$\operatorname{id} M = 0$？
:::

::: exercise exr:resl-truncated-hull {level=3}
设$k$是域，$n \geq 1$，且$R = k[x]/(x^n)$。证明$R$是单射$R$-模，且$x^{n-1}R \subseteq R$使它成为$k$的单射包。求$k$的极小单射分解。
:::

::: exercise exr:resl-finite-space {level=3}
设$X$是有限拓扑空间，$U_x$是包含$x$的最小开集。证明$\mathsf{Sh}(X, \mathsf{Ab})$有足够多的投射对象。（提示：对@sec:resl-enough-injectives的层$\mathbb{Z}_{U_x}$，证明$\operatorname{Hom}(\mathbb{Z}_{U_x}, \mathcal{F}) \cong \mathcal{F}(U_x) = \mathcal{F}_x$。）
:::

::: exercise exr:resl-finitistic {level=4 source=cummings2024}
设 $R$ 是一个域 $k$ 上的有限维代数。$R$ 的*有限维数*是所有满足 $\operatorname{pd} M < \infty$ 的有限生成模 $M$ 对应的数 $\operatorname{pd} M$ 的上确界。

1. 证明对$R = k[x]/(x^n)$，它为$0$。
2. 设$R$是$k$上的$2 \times 2$上三角矩阵环。证明它有性质$1$。（提示：对两个不可分解投射模$P$中的每一个，$\operatorname{rad} P$都是投射的。）
3. 项目。对每个$R$，有限维数都是有限的吗？查阅这个问题，即有限维数猜想，并报告哪些代数类已经知道答案。
:::

::: exercise exr:resl-perfect {level=4 source=bass1960}
环$R$称为*左完美环*，如果每个左$R$-模都有投射覆盖（@sec:resl-hulls）。

1. 证明$\mathbb{Z}/2$在$\mathbb{Z}$上没有投射覆盖。因此$\mathbb{Z}$不是完美的。
2. 设$R = k[x]/(x^2)$，其中$k$是域。证明$R$是完美的。
3. 项目。Bass 的论文@bass1960的标题宣布了半主环的同调推广。阅读这篇论文或关于完美环的教材，并证明你找到的某个刻画的一个方向。
:::

::: exercise exr:resl-ranks {level=2 compute=true}
设$R = \mathbb{F}_2[x, y]/(x^2, y^2)$。计算$\mathbb{F}_2$在$R$上的极小自由分解的前十项的秩。然后证明你观察到的公式。（提示：在$\mathbb{F}_2$上张量两个分解。）
:::

::: exercise exr:resl-lean {level=2 lean=true}
在 Lean 中证明：阿贝尔范畴中一个对象的任意两个投射分解是同伦等价的。

```lean
import Mathlib

open CategoryTheory

example {C : Type*} [Category C] [Abelian C] {X : C}
    (P Q : ProjectiveResolution X) :
    Nonempty (HomotopyEquiv P.complex Q.complex) := by
  sorry
```
:::

::: lean exr:resl-lean
:::
