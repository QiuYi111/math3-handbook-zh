---
title: 练习
---

::: exercise exr:kumm-cardano-example {level=1}
用卡尔丹公式（@prop:kumm-cardano）解$x^3 - 6x - 9$。验证三个解与因式分解$(x - 3)(x^2 + 3x + 3)$一致。
:::

::: exercise exr:kumm-pure-degree {level=1}
域$K = \mathbb{Q}(\omega)$包含六次本原单位根$-\omega^2$。求@thm:kumm-pure相对于$K$的次数$d$，并求$x^6 - 8$和$x^6 - 9$的伽罗瓦群。每种情况下，把多项式在$\mathbb{Q}$上分解，并对根$\alpha$验证$\alpha^d \in K$。
:::

::: exercise exr:kumm-ferrari-exercise {level=1}
用费拉里法（@alg:kumm-ferrari）解$x^4 - 4x^2 + 8x - 4$。求@thm:kumm-quartic的三次方程$R$及其根，两个二次因式和四个根。
:::

::: exercise exr:kumm-norm-examples {level=1}
1. 在$\mathbb{Q}(\sqrt 2)/\mathbb{Q}$中，证明$17 + 12\sqrt 2$的范数为1，并求出$\gamma$，其中$17 + 12\sqrt 2 = \gamma/\sigma(\gamma)$成立。
2. 在$\mathbb{Q}(i)/\mathbb{Q}$中，对$(-7 + 24i)/25$做同样的处理。
:::

::: exercise exr:kumm-cyclic-quartic {level=2}
设 $\beta = \sqrt{2 + \sqrt 2}$ 和 $L = \mathbb{Q}(\beta)$。证明 $L$ 是 $\mathbb{Q}$ 的四次根扩域。证明 $\sqrt{2 - \sqrt 2} \in L$，并推得 $L/\mathbb{Q}$ 是伽罗瓦扩张，其伽罗瓦群为阶为 4 的循环群。为何 @thm:kumm-cyclic 不能写成 $L$ 的形式 $\mathbb{Q}(\sqrt[4]{a})$？
:::

::: exercise exr:kumm-x6-minus-2 {level=2}
证明 $x^6 - 2$ 在 $\mathbb{Q}$ 上的分裂域的度为 12。证明其伽罗瓦群是由映射 $k \mapsto ak + b$ 构成的 $\mathbb{Z}/6$ 上的全体映射组成的群，其中 $a \in (\mathbb{Z}/6)^\times$。给出一个商群均为阿贝尔群的子群链。
:::

::: exercise exr:kumm-x7-minus-3 {level=2}
求 $x^7 - 3$ 在 $\mathbb{Q}$ 上的伽罗瓦群的阶及其导出列。哪个子群的不变域是 $\mathbb{Q}(\zeta_7)$？哪个子群的不变域是 $\mathbb{Q}(\sqrt[7]{3})$？
:::

::: exercise exr:kumm-pythagorean-triples {level=2}
1. 找出互质的 $m, n$，使得由 @prop:kumm-pythagorean 在忽略两条直角边顺序的意义下得到三元组 $(5, 12, 13)$、$(8, 15, 17)$ 和 $(20, 21, 29)$。
2. 证明：若 $m, n$ 互素且 $m - n$ 为奇数，则 $m^2 - n^2$、$2mn$ 和 $m^2 + n^2$ 没有公因数。
:::

::: exercise exr:kumm-casus-x3-3x-1 {level=2}
对 $x^3 - 3x + 1$ 应用卡尔丹公式。证明 $u^3 = \omega$，因此 $u$ 是单位根的立方根。选择 $u = e^{2\pi i/9}$，求出三个根。与 @ex:kumm-cyclic-cubic 比较。
:::

::: exercise exr:kumm-norm-f9 {level=2}
设 $\mathbb{F}_9 = \mathbb{F}_3[i]$与 $i^2 = -1$，设 $\sigma$为 $\mathbb{F}_3$上的弗罗贝尼乌斯自同构。证明 $N(\beta) = \beta^4$，并列出范数为 1 的元素。对每一个这样的元素，找出 $\gamma$满足 $\beta = \gamma/\sigma(\gamma)$，正如 @thm:kumm-hilbert90所承诺的。
:::

::: exercise exr:kumm-artin-schreier-fp {level=2}
设 $p$为素数，$a \in \mathbb{F}_p$含 $a \neq 0$。证明 $x^p - x - a$在 $\mathbb{F}_p$上不可约，且其分裂域为 $\mathbb{F}_{p^p}$。证明 @prop:kumm-artin-schreier中生成元 $\beta \mapsto \beta + 1$是弗罗贝尼乌斯自同构的幂，并求出该幂。
:::

::: exercise exr:kumm-compute-formulas {level=2 compute=true}
使用包`examples/A5/radicals`中的 `Cubic` 和 `Ferrari` 求三次方程 $x^3 + x^2 - 2x + 5$ 和 $x^3 - 3x^2 + 7$ 以及四次方程 $x^4 + x^3 + x^2 + x + 1$ 和 $x^4 + 5x^2 + 4$ 的根。将结果与 `NewtonRoots` 比较，就像测试 `TestAgainstNewton` 所做的那样。对于第一个四次方程，验证它的四个根是五次本原单位根。
:::

::: exercise exr:kumm-lean-x5-minus-2 {level=2 lean=true}
Mathlib 证明了：在任意域上，$x^n - a$ 的伽罗瓦群可解，见引理 `gal_X_pow_sub_C_isSolvable`。用它证明 $x^5 - 2$ 在 $\mathbb{Q}$ 上的伽罗瓦群可解，即 $F_{20}$，也就是 @prop:kumm-x5-minus-2 的伽罗瓦群。

```lean
open Polynomial in
example : Group.IsSolvable ((X ^ 5 - C (2 : ℚ)).Gal) := by
  sorry
```
:::

::: lean exr:kumm-lean-x5-minus-2
:::

::: exercise exr:kumm-xp-minus-a {level=3}
设$K$为特征为0的域，设$p$为素数，且$a \in K$。证明$x^p - a$要么在$K$上不可约，要么在$K$中有根。（设$\alpha$是分裂域中的一个根。若$g$是首一因子，次数为$d$，且$0 < d < p$，则其常数项为$\pm\eta\alpha^d$，其中$p$是单位根$\eta$。使用$ud + vp = 1$。）
:::

::: exercise exr:kumm-same-field {level=3}
设$p$为素数，设$K$的特征为0，且包含一个原始$p$次单位根，设$a, b \in K$非零且在$K$中不是$p$次幂。设$\alpha^p = a$和$\beta^p = b$在某个扩张域中。证明：$K(\alpha) = K(\beta)$当且仅当$b = a^kc^p$对某些$c \in K$和某些$k$成立，其中$1 \leq k < p$成立。
:::

::: exercise exr:kumm-casus {level=3}
设$K \subseteq \mathbb{R}$为一个域，设$f \in K[x]$为一个不可约三次多项式，且有三个实根。证明$f$的任一根都不在由$R \subseteq \mathbb{R}$构成的根式扩张$R/K$中。因此，对于像$x^3 - 3x + 1$这样的不可约三次多项式（如@exr:kumm-casus-x3-3x-1所示），卡丹诺必须通过$\mathbb{C}$这一途径。而对于像@ex:kumm-bombelli这样的可约三次多项式，这是可以避免的，因为它的根位于$\mathbb{Q}(\sqrt 3)$中。（先附上$\delta$。在$\mathbb{R}$中构造一个素数次幂的根式塔，使得$f$在此扩张中有根。使用@exr:kumm-xp-minus-a。）
:::

::: exercise exr:kumm-prime-degree {level=3}
设 $p \geq 5$ 为素数，设 $f \in \mathbb{Q}[x]$ 为次数为 $p$ 的不可约多项式，且恰有 $p - 2$ 个实根。证明：$p$-循环与一个对换生成 $S_p$，正如 @exr:solv-generate-s5 中 $p = 5$ 的情形。由此推出 $f$ 的伽罗瓦群是 $S_p$，并且 $f$ 不能由根式求解。将其应用于 $x^5 - 6x + 3$。
:::

::: exercise exr:kumm-ars-magna {level=4 source=cardano1545}
在《大术》[@cardano1545]中，卡尔达诺提出了一个只有费拉里方法才能解决的问题。将 10 分成三个成连比例的部分，使前两项的乘积为 6。

1. 利用中间部分$x$，证明各部分为$6/x$、$x$和$x^3/6$，并证明$x^4 + 6x^2 + 36 = 60x$。
2. 求费拉里方法中的三次方程 $m$，其实根 $m$（精确到小数点后四位），以及两个实数解 $x$。
:::

::: exercise exr:kumm-lagrange-quartic {level=4 source=lagrange1771}
拉格朗日 [@lagrange1771] 利用 $x_1x_2 + x_3x_4$ 在根的置换下的三个值解出了四次方程。设 $f = x^4 + px^2 + qx + r$ 的根为 $x_1, \dots, x_4$，并令 $\varphi_1 = x_1x_2 + x_3x_4$、$\varphi_2 = x_1x_3 + x_2x_4$ 和 $\varphi_3 = x_1x_4 + x_2x_3$。

1. 证明 $\varphi_i = p - \theta_i$，其中 $\theta_i$ 如 @thm:kumm-quartic 所示。
2. 由此推出 $\varphi_i$ 是 $z^3 - pz^2 - 4rz + 4pr - q^2$ 的根。
3. 证明$\varphi_1$在$S_4$中的稳定子是一个阶为8的二面体群。
:::
