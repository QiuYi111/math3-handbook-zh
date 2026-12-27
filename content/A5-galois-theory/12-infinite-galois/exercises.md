---
title: 练习
---

::: exercise exr:igal-family-values {level=1}
求出$e$族中@ex:igal-not-power的$e_{14}$、$e_{18}$和$e_{36}$。验证$e_{36}$对18取模约化为$e_{18}$，对12取模约化为$e_{12}$，对9取模约化为$e_9$。
:::

::: exercise exr:igal-three-adic {level=1}
把3进整数$-1$和$1/2$写成模$3, 9, 27, 81$的剩余序列。解释为什么3在$\mathbb{Z}_3$中没有逆元。
:::

::: exercise exr:igal-fixed-fields {level=1}
在$\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \cong \widehat{\mathbb{Z}}$中，求$\operatorname{Fr}^6$的不动域，以及由$\operatorname{Fr}^4$和$\operatorname{Fr}^6$生成的子群的不动域。求这两个子群的闭包。
:::

::: exercise exr:igal-count-3 {level=1}
求$\mathbb{F}_3$上次数从1到4的首一不可约多项式的个数$N_1, N_2, N_3, N_4$。验证公式$\sum_{d \mid n} d\,N_d = 3^n$对$n = 4$成立。
:::

::: exercise exr:igal-sign-vector {level=1}
设$\varepsilon$是$\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5, \dots)/\mathbb{Q})$中改变$\sqrt 2$和$\sqrt 5$的符号、固定其他每个$\sqrt p$的元素。它固定$\sqrt 6$、$\sqrt{10}$、$\sqrt{15}$和$\sqrt{30}$中的哪些？当$d$取这四个值时，@prop:igal-square-roots的子群$H_d$中哪些包含它？
:::

::: exercise exr:igal-compute {level=2 compute=true}
使用包 `examples/A5/profinite`。用 `Compatible` 检查族 `Odd` 在 1000 级以内是否相容。对层级 $1, \dots, n$ 上的 $n = 1, \dots, 15$ 运行 `Match`，并记录最小幂 $k$ 在何处增长。为 $n \leq 12$ 制作 `CountIrreducible(2, n)` 表，将其与 $n \leq 8$ 下的 `BruteIrreducible` 进行比较，并检查 $\sum_{d \mid 12} d\,N_d = 2^{12}$。在 $\mathbb{F}_2$ 上，分别为 $x^4 + x + 1$ 和 $x^5 + x^4 + 1 = (x^2 + x + 1)(x^3 + x + 1)$ 求出 `FrobOrder`，并解释第二个结果。
:::

::: exercise exr:igal-lean {level=2 lean=true}
在Lean中证明：伽罗瓦扩张的每个中间域都等于其固定该域的群的固定域，即具有相同固定子群的两个中间域相等。这是@thm:igal-fundamental的单射部分，对每一个伽罗瓦扩张都成立。Mathlib将$L^{\operatorname{Gal}(L/F)} = F$表述为`InfiniteGalois.fixedField_fixingSubgroup`。

```lean
import Mathlib.FieldTheory.Galois.Infinite

example {k K : Type*} [Field k] [Field K] [Algebra k K] [IsGalois k K]
    (L M : IntermediateField k K) (h : L.fixingSubgroup = M.fixingSubgroup) : L = M := by
  sorry
```
:::

::: lean exr:igal-lean
:::

::: exercise exr:igal-finite-closed {level=2}
设 $L/K$ 是伽罗瓦扩张。证明 $\operatorname{Gal}(L/K)$ 的每个有限子群 $H$ 在Krull拓扑下都是闭集。（对于 $\sigma \notin H$，每个 $h^{-1}\sigma$（其中 $h \in H$）都会移动 $L$ 的某个元素。）由此推出 $\{1\}$ 是闭集，并且 $\{\sigma\}$ 的闭包是 $\{\sigma\}$。
:::

::: exercise exr:igal-orders-two {level=2}
求 2 模 3、9、27 和 81 的阶。解释为什么：对每个 3 的幂次单位根 $\zeta$，都有 $\sigma_2(\zeta) = \zeta^2$；满足这一条件的 $\sigma_2$ 的幂在 $\operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$ 中稠密。$\langle\sigma_2\rangle$ 是整个群吗？
:::

::: exercise exr:igal-sign-subgroup {level=2}
在@prop:igal-square-roots的符号序列群中，设$H$是由满足$\varepsilon_1 = \varepsilon_2 = \varepsilon_3$的$\varepsilon$组成的集合，即$\sqrt 2$、$\sqrt 3$和$\sqrt 5$的符号一致。证明$H$是开集，求它的指数，并求它的固定域。
:::

::: exercise exr:igal-three-part {level=2}
在@prop:igal-zhat-product下，设$f \in \widehat{\mathbb{Z}}$是在$\mathbb{Z}_3$中为 1、在所有其他$\mathbb{Z}_\ell$中为 0 的元素。求$f_n$在$n = 1, \dots, 9$处的值。求$\sigma_f$在$\overline{\mathbb{F}}_p$中的固定域，以及$\langle\sigma_f\rangle$的闭包。
:::

::: exercise exr:igal-factorial-limit {level=2}
证明：当 $k \geq n$ 时，$\operatorname{Fr}^{k!}$ 与恒等映射在 $\mathbb{F}_{p^n}$ 上一致。由此推出：每个包含单位元的开集都包含 $\operatorname{Fr}^{k!}$（对所有足够大的 $k$）。整数 $k!$ 在 $\widehat{\mathbb{Z}}$ 中以什么意义趋于 0？整数 $k! - 1$ 又如何趋于 $-1$？
:::

::: exercise exr:igal-chain {level=3}
设 $L/K$ 是伽罗瓦扩张，且 $L$ 可数。证明 $L$ 是 $K$ 的一列有限伽罗瓦扩张 $E_1 \subseteq E_2 \subseteq \cdots$ 的并。由此推出 $\operatorname{Gal}(L/K) \cong \varprojlim \operatorname{Gal}(E_n/K)$，其中整数按通常的次序排列。写出 $\overline{\mathbb{F}}_p$ 和 $\mathbb{Q}^{\mathrm{ab}}$ 的链。
:::

::: exercise exr:igal-finite-index {level=3}
证明投影 $\widehat{\mathbb{Z}} \to \mathbb{Z}/n$ 的核是 $n\widehat{\mathbb{Z}}$。（给定满足 $a_n = 0$ 的 $a$，令 $b_m = a_{mn}/n$ 模 $m$。）证明 $\widehat{\mathbb{Z}}$ 的每个有限指数子群都包含某个 $n\widehat{\mathbb{Z}}$，从而是开集。与 @prop:igal-index-two 中的 $(\mathbb{Z}/2)^{\mathbb{N}}$ 作比较。
:::

::: exercise exr:igal-units-2 {level=3}
证明：当 $k \geq 3$ 时，5 模 $2^k$ 的阶为 $2^{k-2}$；并且 $-1$ 不是 5 模 8 的幂。由此推出 $(\mathbb{Z}/2^k)^\times = \{\pm 1\} \times \langle 5\rangle$，并且 $a \mapsto 5^a$ 可延拓为同构 $\mathbb{Z}_2 \to 1 + 4\mathbb{Z}_2$。得出 $\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$。
:::

::: exercise exr:igal-units-3 {level=3}
证明 4 模 $3^k$ 的阶为 $3^{k-1}$，且 $a \mapsto 4^a$ 可延拓为群同构 $\mathbb{Z}_3 \to 1 + 3\mathbb{Z}_3$。为 $\mathbb{Z}_3$ 赋予拓扑，使其基本开集为陪集 $a + 3^k\mathbb{Z}_3$。然后证明 $\mathbb{Z}_3$ 的闭子群是 $\{0\}$ 以及 $k \geq 0$ 所对应的 $3^k\mathbb{Z}_3$。（对于 $H \neq \{0\}$，取 $x \in H$ 为能被 3 的最小幂整除的数，并利用 $\mathbb{Z}$ 在 $\mathbb{Z}_3$ 中稠密。）
:::

::: exercise exr:igal-two-power-field {level=3}
设 $F = \mathbb{F}_{p^{2^\infty}}$ 是域 $\mathbb{F}_{p^{2^j}}$ 的并。证明 $F$ 的每个真子域都是某个有限域 $\mathbb{F}_{p^{2^j}}$（$F$ 除外）。证明 $F$ 中没有元素在 $\mathbb{F}_p$ 上的次数为 3，因此当 $p \equiv 1 \pmod 3$ 时，对某个 $a \in \mathbb{F}_p$，$x^3 - a$ 在 $F$ 中没有根。
:::

::: exercise exr:igal-krull1928 {level=4 source=krull1928}
阅读 Krull 的论文@krull1928。Krull 通过单位元的邻域来定义伽罗瓦群上的拓扑，这些邻域是固定某个有限扩张的子群。将他的定义与@def:igal-krull对照，并找出他关于闭子群与中间域对应关系的表述。然后将他的证明与@thm:igal-fundamental的证明进行比较。我们的证明假设$L$可数。当$L$不可数时，哪一步需要更多内容？需要什么？
:::

::: exercise exr:igal-steinitz {level=4 source=steinitz1910}
Steinitz@steinitz1910用形式乘积$\prod_\ell \ell^{k_\ell}$来描述$\mathbb{F}_p$的代数扩张，其中$0 \leq k_\ell \leq \infty$，这些乘积现在称为Steinitz数。证明$\overline{\mathbb{F}}_p$的子域与Steinitz数一一对应，并且 $F \subseteq F'$ 当且仅当 $F$ 的每个指数都不超过 $F'$ 的相应指数。求出Steinitz数为$2^\infty \cdot 3$时，$\widehat{\mathbb{Z}} = \prod_\ell \mathbb{Z}_\ell$的闭子群。由此推出$\overline{\mathbb{F}}_p$有不可数多个子域。
:::
