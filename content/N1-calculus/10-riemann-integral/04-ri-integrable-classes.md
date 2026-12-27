---
title: 单调且连续的函数是可积的。
---

黎曼准则要求找到一个间隙很小的划分。对两大类函数，这样的划分很容易找到：单调函数和连续函数。两种证明都用等分。对正整数$n$，设$P_n$是把$[a, b]$分成$n$等份的划分，每份宽度为$h = (b - a)/n$，划分点为$x_k = a + kh$。

## 单调函数

::: theorem thm:monotone-integrable (单调函数是可积的)
$[a, b]$上的每个单调函数在$[a, b]$上都可积。
:::

::: proof
设$f$在$[a, b]$上是递增的；对于递减的$f$，证明过程相同，只需交换端点。则$f(a) \le f(x) \le f(b)$对所有$x$成立，因此$f$有界。在区间$[x_{k-1}, x_k]$上，左端点的值最小，右端点的值最大，所以$m_k = f(x_{k-1})$且$M_k = f(x_k)$。因而
$$ U(f, P_n) - L(f, P_n) = \sum_{k=1}^{n} \big( f(x_k) - f(x_{k-1}) \big) h = h \big( f(b) - f(a) \big) = \frac{(b - a)(f(b) - f(a))}{n} , $$
因为求和可以相消。给定$\varepsilon > 0$，由阿基米德性质选取$n > (b - a)(f(b) - f(a))/\varepsilon$（@thm:reals-archimedean）。则间隙小于$\varepsilon$，由@thm:riemann-criterion得到结论。
:::

::: lean thm:monotone-integrable
:::

@fig:ri-monotone-telescoping把相消求和画成了图。组成间隙的条带沿图像摆放，每一块上方一条。把它们向右平移，就会叠成一列，宽为$h$，高等于总上升量$f(b) - f(a)$。

::: figure fig:ri-monotone-telescoping {fig=n1-monotone-telescoping width=1}
增函数$f(x) = 0.3 + 0.3x + 0.15x^2$在$[0, 3]$上有六段，每段宽为$h = 0.5$。每段上，下矩形与上矩形之间的条带高度为$f(x_k) - f(x_{k-1})$。把条带向右移，它们叠成一列，宽为$h$，高为$f(b) - f(a) = 2.25$，所以$U - L = 2.25 \cdot 0.5 = 1.125$。
:::

这个证明给出了一个可用的界：把区间等分成$n$份，单调函数的下和与上和之差不超过$(b - a)|f(b) - f(a)|/n$，所以它们与积分之差也都不超过这个值。对于$[0, 1]$上的$x^2$，界是$\tfrac1n$，如@ex:ri-x-squared所示。

证明从未使用连续性。单调函数可以跳跃，而且可以无限次跳跃。

::: example ex:ri-infinitely-many-jumps (有无限多级的楼梯)
在$[0, 1]$上定义$f$，当$\frac{1}{n + 1} < x \le \frac1n$时，由$f(0) = 0$和$f(x) = \frac1n$给出，对$n = 1, 2, 3, \dots$成立。每个$x \in (0, 1]$恰好属于一个这样的区间，因此$f$处处有定义。它是一个递增函数，并且在每个点$\tfrac1n$处跳跃，跳跃量为$n \ge 2$。由@thm:monotone-integrable可知它是可积的。第五章表明，单调函数至多在可数个点处不连续（@prop:monotone-discontinuities-countable），而这个例子在无穷多个点处不连续。
:::

## 连续函数

连续函数不一定是单调的；它在$[a, b]$上可以无限次地上升和下降。连续函数的证明改用：在很短的一段上，$f$的取值变化很小，而且对所有段都用同一个变化量。这就是一致连续，第6章的海涅-康托定理保证它在闭区间上成立。

::: theorem thm:continuous-integrable (连续函数是可积的)
$[a, b]$上的每个连续函数在$[a, b]$上都可积。
:::

::: proof
由极值定理（@thm:extreme-value），$f$有界。任取$\varepsilon > 0$。由海涅-康托定理（@thm:heine-cantor），$f$在$[a, b]$上一致连续，所以存在$\delta > 0$，使得
$$ |f(x) - f(y)| < \frac{\varepsilon}{b - a} \qquad\text{for all } x, y \in [a, b] \text{ with } |x - y| < \delta . $$
选取$n$，使$h = (b - a)/n < \delta$。在每一块$[x_{k-1}, x_k]$上函数连续，所以由@thm:extreme-value可知它取到最大值和最小值：存在这一块上的点$s_k, t_k$，使$M_k = f(s_k)$且$m_k = f(t_k)$。于是$|s_k - t_k| \le h < \delta$，所以$M_k - m_k < \varepsilon/(b - a)$。因此，
$$ U(f, P_n) - L(f, P_n) = \sum_{k=1}^{n} (M_k - m_k) \, h < \frac{\varepsilon}{b - a} \sum_{k=1}^{n} h = \varepsilon , $$
由@thm:riemann-criterion得到结论。
:::

@fig:ri-continuous-integrable画出了这一证明。每块上方的方框包住这一块上的图像，它的高度$M_k - m_k$小于给定的界。这些方框的总宽度是$b - a$，所以总面积小于这个界乘以$b - a$。

::: figure fig:ri-continuous-integrable {fig=n1-continuous-integrable width=0.8}
函数$f(x) = 1 + 0.8x - 0.35x^2 + 0.04x^3$在$[0, 4]$上有八段，每段宽为$\delta = 0.5$。每段上方的方框$[x_{k-1}, x_k] \times [m_k, M_k]$包住图像。由于$|f(x) - f(y)| \le 0.8|x - y|$在$[0, 4]$上成立，每个方框的高度都小于$0.4$，位于右边那条横条$\varepsilon = 0.5$的下方。
:::

::: example ex:ri-how-many-pieces (多少块就够了)
设$f(x) = x^2$在$[0, 3]$上，而我们想要$U - L < 0.01$。对$x, y \in [0, 3]$，
$$ |x^2 - y^2| = |x + y| \, |x - y| \le 6 |x - y| . $$
证明需要$|f(x) - f(y)| < 0.01/3$当$|x - y| < \delta$时成立，所以$\delta = 0.01/18$就可以。此时$n > 3/\delta = 5400$块就够。这个函数是递增的，所以@thm:monotone-integrable的证明也适用，它给出间隙$3 \cdot 9/n$；当$n > 2700$时，这个间隙小于$0.01$。连续函数的界更粗，因为它没有利用函数值的大小顺序。
:::

这两个定理涵盖了入门课程里的大多数函数：多项式、$\sqrt x$，以及第16章中的$\exp$、$\ln$、$\sin$和$\cos$，这里都限制在它们定义域中的闭区间上。它们还和下一节的法则一起使用。只有有限个间断跳跃的函数是可积的（@exr:ri-finitely-many-discontinuities），阶梯函数也是（@exr:ri-step-functions）。

::: pitfall pit:ri-continuity-needs-closed
@thm:continuous-integrable的证明要求$f$在闭区间$[a, b]$上连续，两端都包含在内。函数$1/x$在$(0, 1]$上连续；但如果把它定义在$[0, 1]$上，无论0处取什么值，它都无界，因而不可积。$(a, b)$上连续且有界的函数在$[a, b]$上可积，但这还需要进一步论证（@exr:ri-finitely-many-discontinuities）。
:::

::: check chk:ri-integrable-classes
1. 对$[0, 4]$上的$f(x) = \sqrt x$和$n$等份，用@thm:monotone-integrable的证明估计$U(f, P_n) - L(f, P_n)$。要使间隙小于$10^{-3}$，$n$至少要多大？
2. 对于$[-1, 1]$上的$f(x) = x^3$，为$\varepsilon = 0.1$找出@thm:continuous-integrable的证明中可用的$\delta$。
3. @ex:ri-infinitely-many-jumps中的函数在0处连续吗？它在$[0, 1]$上可积吗？
:::
