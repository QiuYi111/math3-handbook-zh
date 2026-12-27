---
title: 函数方程还没有解决的问题
---

本章的程序在三条竖直线上计算$|\zeta(\sigma + it)|$。

| $t$ | $\sigma = 2$ | $\sigma = \frac12$ | $\sigma = -1$ | $(t/2\pi)^{3/2}$ |
|---|---|---|---|---|
| $10$ | $1.2006$ | $1.5492$ | $2.4226$ | $2.0078$ |
| $100$ | $1.1920$ | $2.6927$ | $75.6882$ | $63.4936$ |
| $1000$ | $0.9597$ | $0.9978$ | $1926.8716$ | $2007.8451$ |

第一列靠近 $1$。对于 $\sigma = 2$，级数中的每一项都有 $|n^{-s}| = n^{-2}$，因此 $|\zeta(2 + it)| \le \zeta(2) = 1.6449\ldots$欧拉乘积给出了一个下界。每个因子都有 $|1 - p^{-s}|^{-1} \ge (1 + p^{-2})^{-1}$，这些数的乘积是 $\zeta(4)/\zeta(2) = 0.6579\ldots$，因为 $(1 + p^{-2})^{-1} = (1 - p^{-2})/(1 - p^{-4})$。

第三列的增长方式与最后一列相同，这是函数方程所致。中间一列没有规律。本章讲述的就是这一列。

## 函数方程作为因式

将@eq:gz-asymmetric中的$s$换成$1 - s$。然后
$$ \zeta(s) = X(s) \, \zeta(1 - s) , \qquad X(s) = 2 (2\pi)^{s - 1} \sin\Big( \frac{\pi s}{2} \Big) \Gamma(1 - s) . $$ {#eq:anzf-factor}
对称形式@eq:gz-functional-equation以另一种形式给出了相同的因子。
$$ X(s) = \pi^{s - 1/2} \, \frac{\Gamma\big( \frac{1 - s}{2} \big)}{\Gamma\big( \frac s2 \big)} , $$ {#eq:anzf-factor-symmetric}
它表明 $X(s) X(1 - s) = 1$。

::: example ex:anzf-minus-one (左边的一个值)
在$s = -1$处，该因子是$X(-1) = 2 (2\pi)^{-2} \sin(-\frac\pi2) \, \Gamma(2) = -\frac{1}{2\pi^2}$。因此$\zeta(-1) = -\frac{1}{2\pi^2} \cdot \frac{\pi^2}{6} = -\frac1{12}$。在直线$\sigma = -1$上，因子$|\zeta(2 - it)|$介于$0.65$和$1.65$之间。因此第三列显示了$X(-1 + it)$的大小。第2.4节证明它接近$(t/2\pi)^{3/2}$。
:::

对于$\sigma > 1$我们有该级数，对于$\sigma < 0$我们有@eq:anzf-factor。在两者之间的带状区域里，$s$和$1 - s$均位于级数的半平面之外。

## 临界带及其零点

::: definition def:anzf-critical-strip (临界带，临界线)
**临界带**是集合$s$中满足$0 < \operatorname{Re} s < 1$的部分。**临界线**是直线$\operatorname{Re} s = \frac12$。数字$-2, -4, -6, \dots$是函数$\zeta$的**平凡零点**。函数$\zeta$在临界带内的零点称为**非平凡零点**，记作$\rho = \beta_\rho + i\gamma_\rho$。
:::

这些都是全部零点，N5 第 12.7 节给出了大部分证明。我们将其归纳为一个命题。

::: proposition prop:anzf-zeros (零点的位置在哪里)
1. $\zeta$在临界带外的零点称为平凡零点，且每个平凡零点都是单零点。
2. 如果$\rho$是一个非平凡零点，则$\bar\rho$、$1 - \rho$和$1 - \bar\rho$都是相同阶数的非平凡零点。
:::

::: proof
由@thm:gz-euler-product可知，在$\sigma > 1$时没有零点；由@thm:gz-no-zeros-line可知，在$\sigma = 1$时也没有零点。设$\sigma \le 0$且$s \neq 0$。在@eq:anzf-factor中，数$1 - s$的实部满足$1 - \sigma \ge 1$，且不等于$1$。因此$\zeta(1 - s)$有限且不为$0$，而$\Gamma(1 - s)$有限且不为$0$，这是由@cor:gz-gamma-no-zeros得出的。因此，$\zeta(s) = 0$当且仅当$\sin\frac{\pi s}{2} = 0$，即在$s = -2, -4, \dots$时成立，并且正弦函数的零点是单零点。在$s = 0$时，其值为$\zeta(0) = -\frac12$。

对于第二部分，$\overline{\zeta(\bar s)}$和$\zeta(s)$在$s \neq 1$时全纯，并且在$s > 1$时相等，所以它们相等。由此得到$\bar\rho$及其阶数。在临界带内，$X(s)$全纯且不为$0$，因为在其中$\sin\frac{\pi s}{2} \neq 0$，并且$\Gamma(1 - s)$有限且不为$0$。所以$\zeta(s)$和$\zeta(1 - s)$在$\rho$处有相同阶数的零点。
:::

在@fig:anzf-opening中，临界带内的所有零点都位于临界线上。在该线上，$1 - \bar\rho = \rho$，所以一个零点总伴随着另一个零点。如果零点不在临界线上，就会伴随另外三个零点。黎曼猜想认为这种情况不会发生。本章的结论都不依赖于黎曼猜想。

::: check chk:anzf-opening
1. 由$\zeta(4) = \frac{\pi^4}{90}$和@eq:anzf-factor求出$\zeta(-3)$。
2. 假设$0.7 + 100i$是$\zeta$的一个零点，那么还有哪三个其他的零点？
3. 为什么@eq:anzf-factor对$\zeta(\frac12 + it)$没有界？
:::
