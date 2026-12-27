---
title: 任意数的n次方根
---

哪些数$z$满足$z^3 = 8i$？在实数范围内，这个问题没有意义，因为$8i$不是实数。在复数范围内，它有三个答案，极坐标形式能像第1节那样求出它们。

::: definition def:uni-nth-root (n次方根)
设$w$是一个复数，$n \ge 1$是一个整数。满足$z^n = w$的复数$z$叫做$w$的**n次方根**。当$n = 2$和$n = 3$时，我们也说平方根和立方根。
:::

::: lean def:uni-nth-root
:::

对于正实数$\rho$，我们用$\rho^{1/n}$表示它的正实$n$次方根，这在前面几册中已经用过。所以$8^{1/3} = 2$和$16^{1/4} = 2$。

::: theorem thm:uni-nth-roots (复数的n次方根)
设$w \ne 0$的极坐标形式为$w = \rho(\cos\varphi + i\sin\varphi)$，并设$n \ge 1$。那么$w$恰好有$n$个不同的$n$次方根，
$$ z_k = \rho^{1/n}\left(\cos\frac{\varphi + 2\pi k}{n} + i\sin\frac{\varphi + 2\pi k}{n}\right), \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-nth-roots}
它们是$z_k = z_0\,\omega^k$。当$n \ge 3$时，它们是以$0$为圆心、半径为$\rho^{1/n}$的圆内接正多边形的顶点。
:::

::: proof
由棣莫弗公式，$z_0^n = \rho\,(\cos\varphi + i\sin\varphi) = w$。所以$z_0$是$w$的一个$n$次方根，并且$z_0 \ne 0$。对每个复数$z$，
$$ z^n = w \iff z^n = z_0^n \iff \left(\frac{z}{z_0}\right)^n = 1. $$
由@thm:uni-roots-of-unity，最后一个方程成立当且仅当$\frac{z}{z_0} = \omega^k$，其中$k$是$0, 1, \dots, n - 1$中的一个数。所以$w$的$n$次方根是$n$个不同的数$z_0\,\omega^k$。

在极坐标形式下相乘，要把模相乘，把角度相加（第八章）。所以$z_0\,\omega^k$的模是$\rho^{1/n}$，角度是$\frac{\varphi}{n} + \frac{2\pi k}{n}$，它是@eq:uni-nth-roots中的数$z_k$。乘以$z_0$会使平面绕$0$旋转并拉伸。它把单位根的正多边形变成形状相同的正多边形。
:::

::: lean thm:uni-nth-roots
:::

数$0$只有一个$n$次方根，就是$0$本身，因为$z^n = 0$迫使$|z|^n = 0$。因此，@thm:uni-nth-roots和这个说明涵盖了所有复数。

这个定理给出一种简便方法：先找一个$n$次方根$z_0$，再把它乘以各个$n$次单位根，就得到其余的根（@fig:unity-copy）。

::: figure fig:unity-copy {fig=s23-unity-copy width=0.9}
(a) 四次单位根。(b) $-16$的四次方根是把同一个正方形乘以$z_0 = \sqrt{2} + \sqrt{2}\,i$得到的：它旋转了$\frac{\pi}{4}$，并拉伸为$2$倍。
:::

::: example ex:uni-cube-roots-8i
求 $8i$ 的所有立方根。

数 $8i$ 的模为 $8$，辐角为 $\frac{\pi}{2}$。由 @eq:uni-nth-roots 知，立方根的模为 $8^{1/3} = 2$，辐角为 $\frac{\pi/2 + 2\pi k}{3}$，即为 $\frac{\pi}{6}$、$\frac{5\pi}{6}$ 和 $\frac{3\pi}{2}$。所以
$$ z_0 = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = \sqrt{3} + i, \quad z_1 = -\sqrt{3} + i, \quad z_2 = -2i. $$
验证最后一个： $(-2i)^3 = -8\,i^3 = -8 \cdot (-i) = 8i$。这三个根是半径为$2$的圆内接等边三角形的顶点（@fig:unity-cube-roots-8i）。
:::

::: figure fig:unity-cube-roots-8i {fig=s23-unity-cube-roots-8i width=0.55}
$8i$的三个立方根。第一个的角度是$\frac{\pi}{6}$，即$8i$的角度$\frac{\pi}{2}$的三分之一；其余两个各相差$\frac{2\pi}{3}$。
:::

::: example ex:uni-fourth-roots
解 $z^4 = -16$。

数$-16$的模是$16$，辐角是$\pi$。一个四次方根是$z_0 = 2\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right) = \sqrt{2} + \sqrt{2}\,i$。四次单位根是$1, i, -1, -i$。所以四个解是
$$ \sqrt{2} + \sqrt{2}\,i, \quad -\sqrt{2} + \sqrt{2}\,i, \quad -\sqrt{2} - \sqrt{2}\,i, \quad \sqrt{2} - \sqrt{2}\,i. $$
:::

## 形如 a + bi 的平方根

求平方根还有第二种方法，不用角度。当$w$的角度不是常见角度时，这种方法能给出精确答案。

::: example ex:uni-square-root
求 $w = 3 + 4i$ 的平方根。

设$z = a + bi$，其中$a$和$b$是实数。则$z^2 = a^2 - b^2 + 2abi$，所以$z^2 = w$就是$a^2 - b^2 = 3$和$2ab = 4$。第三个方程来自模：$|z|^2 = |z^2| = |w| = 5$，所以$a^2 + b^2 = 5$。把第一个方程和第三个方程相加：$2a^2 = 8$，所以$a = 2$或$a = -2$。再由$b = \frac{2}{a}$得$b = 1$或$b = -1$。平方根是$2 + i$和$-2 - i$。

验算是一个简单的计算：$(2 + i)^2 = 4 + 4i + i^2 = 3 + 4i$。根$2 + i$的角度是$w$（@fig:unity-square-root）的一半。
:::

::: figure fig:unity-square-root {fig=s23-unity-square-root width=0.55}
$w = 3 + 4i$的平方根。根$2 + i$的角度是$w$的角度$\varphi$的一半，其模$\sqrt{5}$是$|w| = 5$的平方根。另一个根是$-2 - i$。
:::

## 具有复数系数的二次方程

设$a \ne 0$、$b$和$c$为复数。配方法与实数情况相同：
$$ az^2 + bz + c = 0 \iff \left(z + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$
设$s$为判别式$D = b^2 - 4ac$的一个平方根。则右边有两个平方根$\pm\frac{s}{2a}$，解为
$$ z = \frac{-b \pm s}{2a}. $$ {#eq:uni-quadratic}
这是二次公式，其中$s$代替了$\sqrt{D}$。由于每个复数都有平方根，每个二次方程在$\mathbb{C}$中都有解。有两个解，当$D = 0$时有一个解。

::: example ex:uni-quadratic
解 $z^2 - 2z + (1 - 2i) = 0$。

这里 $D = 4 - 4(1 - 2i) = 8i$。$8i$ 的平方根是 $s = 2 + 2i$，因为 $(2 + 2i)^2 = 4 + 8i - 4 = 8i$。由 @eq:uni-quadratic，得 $z = \frac{2 \pm (2 + 2i)}{2}$，所以 $z = 2 + i$ 或 $z = -i$。检验第二个解：$(-i)^2 - 2(-i) + 1 - 2i = -1 + 2i + 1 - 2i = 0$。

这两个解不是共轭复数。成对的共轭根来自具有实系数的方程，如第11章所示。
:::

::: pitfall pit:uni-root-sign (根号符号)
对于正实数$\rho$，$\sqrt{\rho}$是它的正平方根。对于其他复数，两个平方根没有哪个更特别，本书不用符号$\sqrt{\phantom{x}}$表示它们。规则$\sqrt{a}\,\sqrt{b} = \sqrt{ab}$对正的$a$和$b$成立，但一般情况下不成立：用$\sqrt{-1} = i$代入会得到$i \cdot i = \sqrt{(-1)(-1)} = \sqrt{1} = 1$，但实际上$i \cdot i = -1$。
:::

::: check chk:uni-nth-roots
1. 求 $-8$ 的立方根。
2. 求 $-5 + 12i$ 的平方根，形式为 $a + bi$。
3. 数$w$的一个六次方根是$1 + i$。不计算$w$，再写出$w$的两个六次方根。
:::
