---
title: 广义积分与勒贝格积分
---

本章的积分要求函数有界、集合有界。像 N1（@def:improper-integral）中那样，我们可以借助极限走得更远。我们只对非负函数这样做，因为这样是安全的，并且只作简要说明。

## 广义积分

设$f \ge 0$在$\mathbb{R}^2$上连续。函数$f$在正方形$Q_a = [-a, a]^2$上的积分随$a$增大而增大。若这些积分有界，则当$a \to \infty$时它们有极限，我们定义
$$ \iint_{\mathbb{R}^2} f \, dA = \lim_{a \to \infty} \iint_{Q_a} f \, dA . $$
圆盘给出相同的极限。以原点为圆心、半径为$a$的圆盘$D_a$包含于$Q_a$，而$Q_a$包含于$D_{a\sqrt2}$。由于$f \ge 0$，
$$ \iint_{D_a} f \, dA \le \iint_{Q_a} f \, dA \le \iint_{D_{a\sqrt2}} f \, dA , $$
所以圆盘上和正方形上的积分有相同的极限，或者两者都趋于无穷大。同样的论证适用于任意两个递增的平面区域族，只要它们都填满平面，并且每个族中的区域都包含在另一个族的某个区域中。

::: example ex:mult-gaussian (平面上的高斯函数)
设$f(x, y) = e^{-x^2 - y^2} = e^{-x^2} e^{-y^2}$。在正方形$Q_a$上，由@ex:mult-product得
$$ \iint_{Q_a} e^{-x^2 - y^2} \, dA = \Big( \int_{-a}^a e^{-x^2} \, dx \Big)^2 \to \big( \sqrt{\pi} \big)^2 = \pi , $$
由 N1 的高斯积分（@thm:gaussian-integral）可得。所以$\iint_{\mathbb{R}^2} e^{-x^2 - y^2} \, dA = \pi$。第11章用极坐标计算了圆盘$D_a$上的同一积分，那里很容易算，从而给出$\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$的第二个证明。
:::

同样的极限可以处理在某一点附近无界的函数。例如对单位圆盘去掉原点后的$f(x, y) = (x^2 + y^2)^{-p/2}$，我们挖去一个小圆盘$D_\varepsilon$，并令$\varepsilon \to 0$。第11章表明，极限有限恰好当$p < 2$时成立。

::: pitfall pit:mult-improper-sign
对正负皆有的函数，极限可能依赖于所用的区域，累次积分也可能不同，正如@pit:mult-fubini-unbounded所示。安全的情形是函数绝对值的广义积分有限。这时函数本身的广义积分与所用区域无关，累次积分也一致。在@pit:mult-fubini-unbounded中，绝对值在原点附近的积分是无穷大。
:::

## 勒贝格积分带来的变化

本章的积分就是多元黎曼积分。它足够处理边界较薄的区域上的连续函数，也适用于本卷的内容。但它在分析和概率中的一些极限问题上有局限，勒贝格积分消除了这些局限。N6 卷《测度》会建立它。以下是它带来的变化。

::: remark rem:mult-lebesgue (勒贝格积分)
勒贝格测度用可数多个盒子而不是有限多个盒子来度量集合。每个零测集（@rem:mult-measure-zero）都可忽略，所以正方形上有理点处取值为1、其余为0的函数积分为0。更多集合有体积，更多函数可积。上面那个函数就是一例：它有界，但在正方形上处处不连续，所以按@rem:mult-measure-zero的判别准则，它在黎曼意义下不可积。极限的性质良好：若在每一点都有$f_k \to f$且$|f_k| \le g$，其中$\int g$有限，则$\int f_k \to \int f$。无界函数和无界集合不需要另设极限。菲比尼定理对$\mathbb{R}^{m+k}$上的每个可积函数都成立，而托内利定理允许对非负函数任意交换积分顺序。Mathlib 用的就是这种积分。在那里，菲比尼定理是`MeasureTheory.integral_prod`，交换积分顺序是`MeasureTheory.integral_integral_swap`。对于盒子上的连续函数，两种积分给出相同的数值，所以本章的所有计算依然有效。
:::

::: check chk:mult-improper
1. 使用$\iint_{\mathbb{R}^2} e^{-x^2 - y^2} \, dA = \pi$求$\iint_{\mathbb{R}^2} e^{-(x^2 + 4y^2)} \, dA$。
2. 证明$\iint_{[1,\infty)^2} \frac{dA}{x^2 y^2}$是有限的，并求出其值。
:::
