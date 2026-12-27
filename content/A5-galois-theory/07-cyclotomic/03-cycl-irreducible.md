---
title: 有理数上的不可约性
---

A4用艾森斯坦判别法在平移后证明了$\Phi_p$对素数$p$不可约（@prop:irrt-cyclotomic-prime）。同样的平移也处理了素数幂的情形（@lem:rcc-prime-power）。对于$n = 15$，任何平移$x \mapsto x + a$都不能得到艾森斯坦型多项式，A4曾许诺另一种证明。这里给出这个证明。它逐个模许多素数约化，并在每一步使用弗罗贝尼乌斯映射。

::: theorem thm:cycl-irreducible (分圆多项式不可约)
对每个$n \geq 1$，多项式$\Phi_n$在$\mathbb{Q}$上不可约。因此，$\Phi_n$是每个本原$n$次单位根的最小多项式，且$[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$。
:::

::: lean thm:cycl-irreducible
:::

证明分为三个步骤。设 $\zeta$ 是一个原始的 $n$ 阶单位根，$f$ 是其关于 $\mathbb{Q}$ 的最小多项式。第一步将 $f$ 映射到 $\mathbb{Z}[x]$。第二步表明，对每个素数 $p \nmid n$，$\zeta^p$ 都是 $f$ 的根。第三步通过一系列这样的 $p$ 次幂，达到每一个原始根。

::: proof
*第一步。* 因为$\Phi_n(\zeta) = 0$，在$\mathbb{Q}[x]$中$f$整除$\Phi_n$。写$\Phi_n = fg$，其中$g \in \mathbb{Q}[x]$是首一多项式。由@thm:cycl-integer-coeffs和@prop:pring-irreducible-over-fraction-field，对某个$a \in \mathbb{Q}$，有$\Phi_n = (af)(a^{-1}g)$，且两个因式都在$\mathbb{Z}[x]$中。首项系数$a$和$a^{-1}$都是整数，所以$a = \pm 1$，且$f, g \in \mathbb{Z}[x]$。

*第二步。* 设$p$是一个素数，且$p \nmid n$。我们证明$f(\zeta^p) = 0$。假设它不是这样。数$\zeta^p$是一个本原$n$次单位根，所以它是$\Phi_n = fg$的根，且$g(\zeta^p) = 0$。于是$\zeta$是$g(x^p)$的根，所以$f$整除$g(x^p)$。由于$f$是首一多项式，其商属于$\mathbb{Z}[x]$。

模$p$约化，用$\bar h$表示$h$在$\mathbb{F}_p[x]$中的像。对于$\bar g = \sum c_i x^i$，弗罗贝尼乌斯映射（@prop:idom-frobenius-hom）和$c_i^p = c_i$（@cor:idom-fermat）给出
$$ \bar g(x)^p = \sum c_i^p x^{ip} = \bar g(x^p) . $$
因此 $\bar f$ 整除 $\bar g^p$。设 $h$ 是 $\bar f$ 的不可约因式，其次数为 $\deg f \geq 1$。于是 $h$ 整除 $\bar g$，所以 $h^2$ 整除 $\bar f\bar g = \bar\Phi_n$，它整除 $\mathbb{F}_p[x]$ 中的 $x^n - 1$。由 @lem:irrt-squarefree，$h$ 整除导数 $nx^{n-1}$。但 $n \neq 0$ 在 $\mathbb{F}_p$ 中，因此 $nx^{n-1}$ 的唯一不可约因式是 $x$，并且 $x$ 不整除 $x^n - 1$。这是一个矛盾。

*第三步。* 设$\zeta^a$是任一满足$\gcd(a, n) = 1$的本原$n$次单位根。将$a = p_1 p_2 \cdots p_r$写成若干素数之积，其中没有素数整除$n$。由第二步，$\zeta^{p_1}$是$f$的根。它是本原$n$次单位根，最小多项式为$f$，所以第二步适用于它，于是$\zeta^{p_1p_2}$是$f$的根。经过$r$步，$\zeta^a$是$f$的根。因此，$f$包含$\Phi_n$的全部$\varphi(n)$个根，从而$f = \Phi_n$。
:::

证明从未把$\Phi_n$本身约化为模$p$的不可约多项式。这是不可能的，因为有些$\Phi_n$可以模每个素数分解。

::: pitfall pit:cycl-mod-p-test (模 p 的检验不适用)
@thm:irrt-mod-p的判别法说明：若$f$模某个不整除其首项系数的素数不可约，则$f \in \mathbb{Z}[x]$在$\mathbb{Q}$上不可约。对$\Phi_8 = x^4 + 1$来说没有这样的素数，因为$x^4 + 1$模每个素数都可分解（@exr:ffld-x4-plus-1）。上面的证明对每个素数用的是另一件事：弗罗贝尼乌斯映射把$\zeta$送到$\zeta^p$。
:::

::: example ex:cycl-phi15 (十五次单位根生成的域)
由该定理，$\Phi_{15}$不可约，次数为$\varphi(15) = 8$，且$[\mathbb{Q}(\zeta_{15}) : \mathbb{Q}] = 8$。该域包含$\zeta_{15}^5 = \zeta_3$和$\zeta_{15}^3 = \zeta_5$，所以包含次数为2的$\mathbb{Q}(\zeta_3)$和次数为4的$\mathbb{Q}(\zeta_5)$。反过来，由于$2 \cdot 5 - 3 \cdot 3 = 1$，$\zeta_{15} = \zeta_{15}^{10}\zeta_{15}^{-9} = \zeta_3^2\zeta_5^{-3}$。所以$\mathbb{Q}(\zeta_{15})$是复合域$\mathbb{Q}(\zeta_3)\mathbb{Q}(\zeta_5)$，其次数$8 = 2 \cdot 4$等于两个次数之积。
:::

::: check chk:cycl-irreducible
1. $\zeta_{12}$在$\mathbb{Q}$上的次数是多少？$\zeta_{20}$呢？
2. 在第2步中，为什么一旦我们知道$\zeta^p$是$f$的根，它与$\zeta$就有相同的最小多项式？
3. 证明在哪里使用了$p \nmid n$？
:::
