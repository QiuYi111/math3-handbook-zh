---
title: 存在性与唯一性
---

@sec:ffld-order中的域取决于所选的不可约多项式。本节说明，这个选择并不影响域。每个含$q$个元素的域都是多项式$x^q - x$在$\mathbb{F}_p$上的分裂域。

## 每个元素都是 \(x^q - x\) 的根

::: proposition prop:ffld-roots-xq (有限域的元素是 \(x^q - x\) 的根)
设$F$是一个含$q$个元素的有限域。那么对每个$a \in F$，都有$a^q = a$，并且
$$ x^q - x = \prod_{a \in F} (x - a) \quad \text{in } F[x] . $$
:::

::: proof
这个群$F^\times$的阶是$q - 1$。根据拉格朗日定理，每个$a \in F^\times$的阶都整除$q - 1$，所以$a^{q-1} = 1$和$a^q = a$。另外$0^q = 0$。因此，$F$中的每个$q$个元素都是$x^q - x$的根，且对每个$a$，$x - a$整除它。这些因式互异且为首一多项式，所以它们的乘积整除$x^q - x$。两边都是首一多项式，次数为$q$，因此它们相等。
:::

::: lean prop:ffld-roots-xq
:::

当$F = \mathbb{F}_p$时，该命题就是费马小定理$a^p = a$（@cor:idom-fermat）。对于$\mathbb{F}_4$中的@ex:ffld-f4，它说明$x^4 - x = x(x + 1)(x + \alpha)(x + \alpha + 1)$，这一点可以展开验证。

## 存在性

::: theorem thm:ffld-existence (存在一个含 pⁿ 个元素的域。)
设$p$是素数，$n \geq 1$且$q = p^n$。设$L$是$x^q - x$在$\mathbb{F}_p$上的分裂域。那么$x^q - x$在$L$中的根互不相同，并构成一个子域，这个子域就是$L$。所以$L$是一个恰含$q$个元素的域。
:::

::: proof
设 $f = x^q - x$。其形式导数为 $f' = qx^{q-1} - 1 = -1$，因为 $q = 0$在 $\mathbb{F}_p$中成立。所以 $\gcd(f, f') = 1$，且 $f$在 $L$中有 $q$个互异的根，由 @thm:sepn-multiple-root可知。设 $R$为这些根的集合。

$R$是$L$的子域。映射$\psi(a) = a^q$是A4上的弗罗贝尼乌斯映射$a \mapsto a^p$作用$n$次所得，因此由@prop:idom-frobenius-hom可知，它是环同态。集合$R$由所有满足$\psi(a) = a$的$a$组成。若$a, b \in R$，则$\psi(a \pm b) = a \pm b$且$\psi(ab) = ab$。若$a \neq 0$，则$\psi(a^{-1}) = \psi(a)^{-1} = a^{-1}$。此外，$0, 1 \in R$。

所以$R$是包含$\mathbb{F}_p$的域，且$f$在$R$上分裂。分裂域由根生成，因此$L = R$，且$L$有$q$个元素。
:::

::: lean thm:ffld-existence
:::

证明在不选取次数为$n$的不可约多项式的情况下找到了该域。代价是元素无法用坐标表示。要进行计算，仍需选取一个次数为$n$的不可约多项式$f$，并在$\mathbb{F}_p[x]/(f)$中运算。

## 唯一性

::: theorem thm:ffld-uniqueness (元素个数相同的域是同构的。)
设$F$和$F'$为元素个数相同、都为$q$的有限域。则$F \cong F'$。
:::

::: proof
两个域的特征都是$p$，其中$q = p^n$，且都包含素域$\mathbb{F}_p$。由@prop:ffld-roots-xq可知，$x^q - x$在$F$上分裂，根都是$F$的元素。因此，$F$由这些根在$\mathbb{F}_p$上生成，$F$是$x^q - x$在$\mathbb{F}_p$上的分裂域。$F'$也是如此。同一个多项式在$\mathbb{F}_p$上的两个分裂域同构（@cor:splf-unique-over-k）。
:::

::: lean thm:ffld-uniqueness
:::

我们可以谈论具有$q$个元素的域，并写作$\mathbb{F}_q$。旧书写作$\mathrm{GF}(q)$，称为伽罗瓦域。这种同构并不唯一。例如，$\mathbb{F}_4$具有自同构$\alpha \mapsto \alpha + 1$，而@sec:ffld-frobenius找出所有自同构。

::: example ex:ffld-f9-two-ways (九元域的两种描述)
在@ex:ffld-f9中，$\mathbb{F}_3[x]/(x^2 + 1)$和$\mathbb{F}_3[x]/(x^2 + x + 2)$都有九个元素，因此由@thm:ffld-uniqueness可知它们同构。@thm:splf-uniqueness的证明是这样构造同构的：把第二个域中$x$所在的类映到第一个域中$x^2 + x + 2$的一个根。根$1 + i$给出映射$a + bx \mapsto a + b(1 + i)$，另一个根给出第二个同构。另一个根是$1 + 2i$，因为两个根之和为$-1 = 2$。
:::

@fig:ffld-xq-factor预示了后面的内容。由于$\mathbb{F}_{16}$是$x^{16} - x$的根的集合，每个元素的最小多项式都整除$x^{16} - x$。按最小多项式对元素分组，就得到$\mathbb{F}_2$上$x^{16} - x$的因式分解。

::: figure fig:ffld-xq-factor {fig=a5-ffld-xq-factor width=0.95}
$x^{16} - x$在$\mathbb{F}_2$上的十六个根，按最小多项式分组：两个一次、一个二次、三个四次，且$2 + 2 + 12 = 16$。$\mathbb{F}_{16}$的元素就是这些根，@sec:ffld-irreducible证明了这种分组给出了所有一次、二次和四次不可约多项式的因式分解。
:::

::: check chk:ffld-exist
1. 验证$\mathbb{F}_4[x]$中的恒等式$x^4 - x = x(x + 1)(x + \alpha)(x + \alpha + 1)$。
2. 为什么$x^q - x$在$\mathbb{F}_p$上可分，而$x^q - 1$不可分？
3. 利用@prop:ffld-roots-xq证明：有8个元素的域没有含4个元素的子域。
:::
