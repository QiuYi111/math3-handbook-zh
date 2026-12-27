---
title: 代数基本定理
---

实系数多项式$x^2 + 1$没有实数根。为了给它一个根，我们引入复数$i$。新的问题来了：对于$z^2 = i$，或者对于$z^5 + z + 1 = 0$，我们需要再发明新的数吗？第10章表明，$z^n = w$在$\mathbb{C}$中总有解。对所有多项式，答案都是一样的。

::: theorem thm:fta-fundamental (代数基本定理)
每一个次数为$n \ge 1$的复系数多项式至少有一个复根。
:::

这个命题就是**代数基本定理**。第3节用圆及其像的图来解释它为什么成立。这个解释用到关于连续函数的两个事实，后面的卷会证明它们。高斯在1816年发表了完整证明（见注释）。

::: lean thm:fta-fundamental
:::

该定理给出一个根。因式定理则可得到所有根。

::: corollary cor:fta-linear-factors (一次因式)
设$p$为一个次数为$n \ge 1$、具有复系数且首项系数为$a_n$的多项式，则存在复数$z_1, z_2, \dots, z_n$，它们不一定互不相同，使得
$$ p(z) = a_n\,(z - z_1)(z - z_2) \cdots (z - z_n). $$ {#eq:fta-linear-factors}
$p$的根是$z_1, \dots, z_n$，没有别的数。
:::

::: proof
我们对 $n$ 进行归纳。对于 $n = 1$，$a_1 z + a_0 = a_1\left(z - \left(-\frac{a_0}{a_1}\right)\right)$。设 $n \ge 2$。由 @thm:fta-fundamental，$p$ 有一个根 $z_1$，且由 @thm:fta-factor、$p(z) = (z - z_1)\,q(z)$，其中 $q$ 的次数为 $n - 1$，首项系数为 $a_n$。由归纳假设，$q(z) = a_n(z - z_2) \cdots (z - z_n)$。对于最后的结论，将 $z = c$ 代入 @eq:fta-linear-factors。乘积为 $0$ 当且仅当其中一个因子 $c - z_j$ 等于 $0$。
:::

::: lean cor:fta-linear-factors
:::

一个数可以在列表$z_1, \dots, z_n$中出现不止一次。例如：$z^3 - 3z + 2 = (z - 1)^2(z + 2)$。数$c$出现的次数，就是根$c$的[重数]{.idx}。这里，$1$是$2$重根，而$-2$是$1$重根。如果把每个根按它的重数来计数，那么次数为$n$的多项式恰好有$n$个根。

::: example ex:fta-z4-minus-1
$z^4 - 1$的根是单位根的四次方根 $1, i, -1, -i$。所以
$$ z^4 - 1 = (z - 1)(z - i)(z + 1)(z + i). $$
同样地，$z^n - 1 = (z - 1)(z - \omega)(z - \omega^2) \cdots (z - \omega^{n - 1})$对每一个$n \ge 1$成立。
:::

因数也显示了$p(z)$的大小。对@eq:fta-linear-factors两边取模：
$$ |p(z)| = |a_n|\,|z - z_1|\,|z - z_2| \cdots |z - z_n|. $$ {#eq:fta-distances}
每一个$|z - z_j|$是$z$到根$z_j$的距离。因此$|p(z)|$等于$|a_n|$乘以$z$到各个根的距离之积（@fig:fta-product）。它只在根处等于$0$，在根附近则很小。

::: figure fig:fta-product {fig=s23-fta-product width=0.5}
对于$p(z) = z^3 - z + 1$和$z = 1 + i$，到三个根的距离之积$d_1 d_2 d_3$为$|p(1 + i)| = |-2 + i| = \sqrt{5}$。
:::

## 实系数多项式

一个具有实系数的多项式也是具有复系数的多项式，因此它有$n$个复根。这些根具有对称性。

::: theorem thm:fta-conjugate-roots (共轭根)
设$p$为一个实系数多项式。若$c$是$p$的根，则$\overline{c}$也是$p$的根。
:::

::: proof
和的共轭等于共轭的和，积的共轭等于共轭的积（第七章）。实数$a$满足$\overline{a} = a$。所以
$$ \overline{p(c)} = \overline{a_n}\,\overline{c}^{\,n} + \dots + \overline{a_1}\,\overline{c} + \overline{a_0} = a_n\,\overline{c}^{\,n} + \dots + a_1\,\overline{c} + a_0 = p(\overline{c}). $$
如果 $p(c) = 0$，那么 $p(\overline{c}) = \overline{0} = 0$。
:::

::: lean thm:fta-conjugate-roots
:::

实系数多项式的根关于实轴对称。图@fig:fta-conjugate(a)显示了多项式$z^5 + z + 1$的五个根。其中两个是三次单位根$\omega$和$\overline{\omega}$，因为$z^5 + z + 1 = (z^2 + z + 1)(z^3 - z^2 + 1)$。

::: figure fig:fta-conjugate {fig=s23-fta-conjugate width=0.8}
(a) $z^5 + z + 1$的根成共轭对出现，另外还有一个实根。(b) $z^3 - i$的根是$-i$和$\pm\frac{\sqrt{3}}{2} + \frac{1}{2}\,i$。根$-i$的共轭$i$不是根。
:::

::: pitfall pit:fta-real-coefficients (系数必须是实数)
@thm:fta-conjugate-roots需要实系数。多项式$z - i$有根$i$，但没有根$-i$。图@fig:fta-conjugate的（b）部分显示了$z^3 - i$：根$-i$存在，但它的共轭根不存在。使用共轭根之前，请检查所有系数是否为实数。
:::

对于一对共轭根 $c$ 和 $\overline{c}$，两个因式的乘积是实数：
$$ (z - c)(z - \overline{c}) = z^2 - (c + \overline{c})\,z + c\,\overline{c} = z^2 - 2\operatorname{Re} c \; z + |c|^2. $$ {#eq:fta-real-quadratic}
这给出了仅包含实数的因式分解。

::: corollary cor:fta-real-factors (实系数因式)
每个次数为$n \ge 1$的实系数多项式，都能分解为一个实数、若干个实因式$x - r$和若干个满足$b^2 - 4d < 0$的实因式$x^2 + bx + d$的乘积。
:::

::: proof
对$n$归纳。若$p$有实根$r$，则$p(x) = (x - r)\,q(x)$。证明@thm:fta-factor所用的除法只用到$p$的系数和实数$r$，所以$q$是实系数多项式。否则，由@thm:fta-fundamental，$p$有一个非实根$c$，$\overline{c} \ne c$也是根。两次应用@thm:fta-factor，得$p(x) = (x - c)(x - \overline{c})\,q(x)$，前两个因式的积是@eq:fta-real-quadratic的实二次多项式$s(x)$。它没有实根，所以$b^2 - 4d < 0$。现在$q$也是实系数多项式。事实上，设$\overline{q}$的系数是$q$的系数的共轭。则$s\,\overline{q} = \overline{p} = p = s\,q$，所以$s\,(q - \overline{q})$是零多项式。若$q - \overline{q}$不是零多项式，那么乘积的首项系数就不是$0$。所以$q = \overline{q}$。对$q$应用归纳假设。
:::

::: lean cor:fta-real-factors
:::

::: example ex:fta-leibniz
将$x^4 + 1$分解为实数因式。

$z^4 = -1$的根是$\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$和$-\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$。对于第一组，是$2\operatorname{Re} c = \sqrt{2}$和$|c|^2 = 1$。对于第二组，是$2\operatorname{Re} c = -\sqrt{2}$和$|c|^2 = 1$。由@eq:fta-real-quadratic可知，
$$ x^4 + 1 = \left(x^2 - \sqrt{2}\,x + 1\right)\left(x^2 + \sqrt{2}\,x + 1\right). $$
验算：乘积为$(x^2 + 1)^2 - 2x^2 = x^4 + 1$。@fig:fta-real-factors显示了两对共轭根。
:::

::: figure fig:fta-real-factors {fig=s23-fta-real-factors width=0.55}
$x^4 + 1$的四个根。每对共轭根给出一个实二次因式。
:::

二次因式具有偶数次。因此，一个实系数奇数次多项式必有一个因式$x - r$。

::: corollary cor:fta-odd-degree (奇数次)
任何奇数次的实系数多项式至少有一个实根。
:::

::: proof
在@cor:fta-real-factors中，$p$的次数是$x - r$的个数加上二次因式的个数的两倍。如果次数是奇数，则$x - r$的个数是奇数，因此至少为$1$，且$r$是一个实根。
:::

::: lean cor:fta-odd-degree
:::

实函数图像也说明了这一点：次数为奇数且$a_n > 0$时，$p(x)$在$x$取大负值时是负的，在$x$取大正值时是正的，所以图像穿过$x$轴。图@fig:fta-opening(a)就是一个例子。次数为偶数时没有这样的规律：$x^4 + 1$没有实根。

::: check chk:fta-fundamental
1. 一个实系数多项式有根$3$和$2 - i$。请再写出一个根。
2. 将$z^2 + 2z + 5$分解为次数为$1$的因式，将$x^3 - 8$分解为实数因式。
3. 一个次数为$3$的实系数多项式，能否恰好有两个实根，且每个根的重数都是$1$？请说明理由。
:::
