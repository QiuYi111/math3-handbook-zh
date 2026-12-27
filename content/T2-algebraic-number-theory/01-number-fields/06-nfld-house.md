---
title: 有界的整数
---

有理整数有大小（就是它的绝对值），并且大小不超过$B$的有理整数只有有限多个。对于数域中的整数，一个绝对值是不够的，因为$\sqrt 2 - 1$的幂可以小到任意程度。我们用它的所有共轭来衡量一个整数的大小。

::: definition def:nfld-house (高度)
设$\alpha$是数域中的一个元素，它有共轭$\alpha_1, \dots, \alpha_d$∈$\mathbb{C}$。**代数整数（以及任意代数数）**的“高度”$\alpha$定义为
$$ \operatorname{house}(\alpha) = \max_{1 \leq i \leq d} \lvert \alpha_i \rvert . $$ {#eq:nfld-house}
:::

::: lean def:nfld-house
:::

许多书籍将房子画成一个小小的屋顶覆盖在字母$\alpha$上，因此得名。如果$\alpha$位于次数为$n$的数量域$K$中，则@prop:nfld-embeddings表明
$$ \operatorname{house}(\alpha) = \max_{1 \leq i \leq n} \lvert \sigma_i(\alpha) \rvert . $$ {#eq:nfld-house-embeddings}
右边看起来依赖于$K$，但左边并不依赖。例如，$\operatorname{house}(\sqrt 2 - 1) = 1 + \sqrt 2$在$\mathbb{Q}(\sqrt 2)$与$\mathbb{Q}(\sqrt 2, \sqrt 3)$中都是如此。

::: proposition prop:nfld-house (房子的法则)
设$\alpha$和$\beta$是数域$K$中的元素。

1. $\operatorname{house}(\alpha + \beta) \leq \operatorname{house}(\alpha) + \operatorname{house}(\beta)$，以及$\operatorname{house}(\alpha\beta) \leq \operatorname{house}(\alpha)\operatorname{house}(\beta)$。
2. $\operatorname{house}(\alpha^k) = \operatorname{house}(\alpha)^k$对于$k \geq 1$。
3. 如果$\alpha$是一个非零代数整数，则$\operatorname{house}(\alpha) \geq 1$。
:::

::: proof
第1和第2部分对每个$\lvert \sigma_i(\cdot) \rvert$成立，我们在@eq:nfld-house-embeddings中取最大值。对于第3部分，$\alpha$的共轭之积为$\pm m_\alpha(0)$。由@prop:nfld-minimal-polynomial知，这是一个有理整数，且不是$0$，因为$m_\alpha$不可约且$\alpha \neq 0$。因此，该乘积的绝对值至少为$1$，其某个因子也具有相同的绝对值。
:::

::: lean prop:nfld-house
:::

## 有限个整数

::: theorem thm:nfld-bounded (共轭有界的整数) {lean="none: this library has the statement only for the integers of one number field, not for all algebraic integers of bounded degree"}
设$n \geq 1$为整数，$B \geq 0$为实数。次数不超过$n$且所有共轭的绝对值都不超过$B$的代数整数只有有限多个。
:::

::: proof
设$\alpha$为这样的整数，次数为$d \leq n$，其共轭为$\alpha_1, \dots, \alpha_d$。它的最小多项式是
$$ m_\alpha(x) = \prod_{i=1}^{d} (x - \alpha_i) = x^d + a_1x^{d-1} + \dots + a_d , $$
其中$(-1)^ka_k$是所有不同下标对应的$k$个$\alpha_i$之积的和。这样的乘积共有$\binom{d}{k}$个，每个乘积的绝对值至多为$B^k$，所以
$$ \lvert a_k \rvert \leq \binom{d}{k}B^k \qquad (1 \leq k \leq d) . $$ {#eq:nfld-coefficient-bound}
由@prop:nfld-minimal-polynomial知，$a_k$都是有理整数。所以每个$a_k$只有有限多种取法，次数不超过$n$的多项式$m_\alpha$也只有有限多个。每个多项式至多有$n$个根。
:::

所有假设都是必需的。这些数$\sqrt[k]{2}$的绝对值都不超过$2$，但它们的次数不断增长。这个界必须对所有共轭成立：$\sqrt 2 - 1$的各次幂是无穷多个次数为$2$的整数，它们都落在区间$(0, 1)$内。$\alpha$也必须是整数，因为介于$0$与$1$之间的有理数有无穷多个。

如果我们能判断多项式的根是否落在某个圆盘内，这个证明就给出了一个算法。用带舍入误差的方法计算根，当一个根恰好落在圆周上时就会失败。下面的检验只用到有理数。

::: proposition prop:nfld-disc-test (圆盘的精确检验) {lean="none: the proof counts exactly the roots in a disc of the polynomial whose roots are the products of pairs of roots, and Mathlib has no resultants of this kind and no counting of roots in the manner of Sturm"}
设$f \in \mathbb{Q}[x]$为首一多项式，其复根为$\alpha_1, \dots, \alpha_d$（含重根），且设$B \geq 0$。定义
$$ P(y) = \prod_{i=1}^{d}\prod_{j=1}^{d} (y - \alpha_i\alpha_j) . $$ {#eq:nfld-products}
所有$\alpha_i$满足$\lvert \alpha_i \rvert \leq B$当且仅当$P(y + B^2)$的所有系数都大于或等于$0$。
:::

::: proof
$f$的根关于复共轭封闭，因此$P$的根也关于复共轭封闭，且$P$具有实系数。设$h$为$\lvert \alpha_i \rvert$的最大值。$P$的所有根的模都不超过$h^2$。若$\lvert \alpha_i \rvert = h$，则$\overline{\alpha_i}$也是$f$的根，因此$h^2 = \alpha_i\overline{\alpha_i}$是$P$的根。

设$h \leq B$。$P$的实根$\rho$给出$P(y + B^2)$的因式$y + (B^2 - \rho)$。一对共轭复根$\rho, \overline{\rho}$给出因式
$$ y^2 + 2(B^2 - \operatorname{Re}\rho)y + \lvert B^2 - \rho \rvert^2 . $$
由于$\lvert \rho \rvert \leq B^2$，所有这些系数都大于或等于$0$，乘积的系数也一样。

设$h > B$。则$h^2 - B^2$是$P(y + B^2)$的一个正根。这个多项式是首一的，而系数都大于或等于$0$的首一多项式在正数处取正值。所以必有某个系数为负。
:::

$P$的系数由$f$的系数去掉根而得到。如果$s_k = \sum_i \alpha_i^k$，那么$d^2$个乘积$\alpha_i\alpha_j$的$k$次幂之和为$s_k^2$。由牛顿恒等式（A5，@prop:splf-newton-identities），可以从$f$的系数得到$s_k$，再从这些数$s_k^2$回到$P$的系数。

::: algorithm alg:nfld-bounded (所有次数不超过$n$且 house 不超过$B$的整数) {lean="none: the algorithm keeps a polynomial by the exact test for a disc, whose proof needs a count of roots that Mathlib does not have"}
输入：$n \geq 1$和有理数$B \geq 0$。

1. 对于$d = 1, \dots, n$，列出$\mathbb{Z}[x]$中所有首一$f = x^d + a_1x^{d-1} + \dots + a_d$，使其对所有$k$满足$\lvert a_k \rvert \leq \binom{d}{k}B^k$。
2. 若所有根都满足$\lvert \alpha_i \rvert \leq B$，则保持$f$，依据@prop:nfld-disc-test的检验方法。
3. 去掉每个由两个较低次多项式乘积构成的$f$。
4. 返回剩余多项式的根
:::

第3步得到不可约多项式。如果$f \in \mathbb{Z}[x]$是首一的且在$\mathbb{Q}$上可约，则由高斯引理（A4，@thm:pring-gauss-lemma）可知，它可表示为$\mathbb{Z}[x]$中次数更小的首一多项式的乘积。这些多项式的根是$f$的根，因此第2步保留了它们。程序执行第2步如下。

```go file=examples/T2/nfld/nfld.go region=indisc
// InDisc reports whether all complex roots of the monic polynomial f lie in
// the disc |z| <= b, for a rational b >= 0. The test is exact.
func InDisc(f Poly, b *big.Rat) bool {
    n := len(f) - 1
    s := powerSums(f, n*n)
    for _, v := range s {
        v.Mul(v, v) // the power sums of the n^2 products of two roots
    }
    p := fromPowerSums(s)
    for _, c := range p.shift(new(big.Rat).Mul(b, b)) {
        if c.Sign() < 0 {
            return false
        }
    }
    return true
}
```

::: example ex:nfld-degree-two (次数为2且 house 至多为2)
对于$d = 2$和$B = 2$，界分别是$\lvert a_1 \rvert \leq 4$和$\lvert a_2 \rvert \leq 4$，所以要检验$81$个多项式。该算法留下$26$个不可约多项式，它们共有$52$个根。四个多项式$x^2 - 2$、$x^2 - 3$和$x^2 \pm x - 1$有实根，共$8$个实根。其余$44$个数不是实数，构成@fig:nfld-house中的模式。次数为$1$时，有五个整数$0, \pm 1, \pm 2$。
:::

::: figure fig:nfld-house {fig=t2-nfld-house width=0.75}
次数为$2$且所有共轭都落在半径为$2$的闭圆盘内的代数整数$52$。空心画出的单位圆上的六个数是单位根。
:::

## 最小的 house

取$B = 1$时，$d = 2$的界为$\lvert a_1 \rvert \leq 2$和$\lvert a_2 \rvert \leq 1$。在$15$个多项式中，只剩三个：$x^2 + 1$、$x^2 + x + 1$和$x^2 - x + 1$。它们的根是阶为$4$、$3$和$6$的单位根。次数为$2$、house 为$1$的整数没有别的。克罗内克证明了这在每个次数下都成立[@kronecker1857]。我们称之为**克罗内克关于共轭的定理**。

::: theorem thm:nfld-kronecker (克罗内克)
设$\alpha \neq 0$是代数整数，其所有共轭的绝对值都不超过$1$。则$\alpha$是单位根。
:::

::: proof
设$K = \mathbb{Q}(\alpha)$，次数为$n$。幂$\alpha, \alpha^2, \alpha^3, \dots$是$K$的整数次幂，因此它们的次数至多为$n$。由@prop:nfld-house得$\operatorname{house}(\alpha^k) = \operatorname{house}(\alpha)^k \leq 1$。由@thm:nfld-bounded及$B = 1$可知，这样的整数是有限的。所以有两个幂相等，设为$\alpha^k = \alpha^l$，其中$k < l$。由于$\alpha \neq 0$，可得$\alpha^{l-k} = 1$。
:::

::: lean thm:nfld-kronecker
:::

证明同时用到了 house 的两个性质：$\alpha$的幂的 house 等于它的 house 的幂，而小的整数不多。反过来，单位根的 house 为$1$，因为它的每个共轭仍是单位根。所以 house 为$1$的整数就是单位根，其他任何非零整数的 house 都大于$1$。它能离$1$多近？@exr:nfld-smallest-house探讨这个问题。

::: pitfall pit:nfld-kronecker (一个共轭还不够)
这个假设要求考虑一个代数整数的所有共轭。

1. 数 $(3 + 4i)/5$及其共轭的绝对值为 $1$。但最小多项式是 $x^2 - \tfrac65x + 1$，所以该数不是整数，也不是单位根。
2. 多项式$x^4 - 2x^3 + x^2 - 2x + 1$不可约，它在单位圆上有两个根。这两个根是绝对值为$1$的整数，但不是单位根，因为存在一个实共轭根，其值约为$1.883$。
:::

为验证第二个例子，除以$x^2$，并令$y = x + 1/x$。方程变为$y^2 - 2y - 1 = 0$，所以$y = 1 \pm \sqrt 2$。当取$y = 1 - \sqrt 2$时，它介于$-2$与$2$之间，此时两个解$x$都在单位圆上。当取$y = 1 + \sqrt 2 > 2$时，它们是实数，且其中一个大于$1$。数$\pm 1$都不是根，所以在$\mathbb{Q}$上没有一次因式。二次因式的根要么是那对共轭复数，要么是两个实数，但它们的和$1 - \sqrt 2$与$1 + \sqrt 2$都不是有理数。

::: check chk:nfld-house
1. $(1 + \sqrt 5)/2$的 house 是多少？它的倒数（乘法的逆）的 house 是多少？
2. @alg:nfld-bounded为$n = 1$和$B = 3/2$列出了哪些多项式，以及它返回哪些数？
3. 数$\alpha = (1 + \sqrt{-15})/4$及其共轭的绝对值都是$1$。$\alpha$是单位根吗？
:::
