---
title: 倍角公式
---

棣莫弗公式用两种方式表示同一个数。记$c = \cos\theta$和$s = \sin\theta$。于是
$$ \cos n\theta + i\sin n\theta = (c + is)^n. $$
左边以直角坐标形式表示。我们用二项式定理展开右边，并比较实部与虚部。这给出了$\cos n\theta$和$\sin n\theta$关于$c$和$s$的公式。

## $3\theta$的余弦和正弦

::: proposition prop:moivre-triple (三倍角)
对每个实数$\theta$，
$$ \cos 3\theta = 4\cos^3\theta - 3\cos\theta, $$ {#eq:moivre-cos3}
$$ \sin 3\theta = 3\sin\theta - 4\sin^3\theta. $$ {#eq:moivre-sin3}
:::

::: proof
由@thm:moivre-formula及二项式定理，结合$i^2 = -1$与$i^3 = -i$，
$$ \cos 3\theta + i\sin 3\theta = (c + is)^3 = c^3 + 3c^2(is) + 3c(is)^2 + (is)^3 = (c^3 - 3cs^2) + i(3c^2 s - s^3). $$
两个复数相等当且仅当它们的实部和虚部分别相等。所以 $\cos 3\theta = c^3 - 3cs^2$ 和 $\sin 3\theta = 3c^2 s - s^3$。由 $s^2 = 1 - c^2$ 可得 $c^3 - 3c(1 - c^2) = 4c^3 - 3c$。由 $c^2 = 1 - s^2$ 可得 $3(1 - s^2)s - s^3 = 3s - 4s^3$。
:::

::: lean prop:moivre-triple
:::

同样的方法对每个$n$都适用。$(c + is)^n$的展开式有$n + 1$项，其中$i$的偶次幂项是实数。

::: example ex:moivre-cos4
对于$n = 4$，
$$ (c + is)^4 = c^4 + 4ic^3 s - 6c^2 s^2 - 4ics^3 + s^4. $$
实部是 $\cos 4\theta = c^4 - 6c^2 s^2 + s^4$。结合 $s^2 = 1 - c^2$得
$$ c^4 - 6c^2(1 - c^2) + (1 - c^2)^2 = 8c^4 - 8c^2 + 1. $$
在$\theta = 0$处验证：两边都等于$1$。在$\theta = \pi/4$处验证：$\cos\pi = -1$且$8 \cdot \frac{1}{4} - 8 \cdot \frac{1}{2} + 1 = -1$。
:::

## 三次方程

@eq:moivre-cos3将一个关于角度的问题转化为一个三次方程。

::: example ex:moivre-cos20
设 $x = \cos 20^\circ$。由于 $\cos 60^\circ = \frac{1}{2}$，@eq:moivre-cos3与$\theta = 20^\circ$相乘得$4x^3 - 3x = \frac{1}{2}$，因此
$$ 8x^3 - 6x - 1 = 0. $$
角$100^\circ$和$140^\circ$也满足$\cos 3\theta = \frac{1}{2}$，因为$300^\circ$和$420^\circ$分别与$-60^\circ$和$60^\circ$的方向相同。所以，这个三次方程的三个根是$\cos 20^\circ$、$\cos 100^\circ$和$\cos 140^\circ$（@fig:moivre-triple-angle）。它们是三个不同的实数。
:::

::: figure fig:moivre-triple-angle {fig=s23-moivre-triple-angle width=0.7}
曲线$y = 4x^3 - 3x$与直线$y = \frac{1}{2}$相交于$x = \cos 20^\circ$、$\cos 100^\circ$和$\cos 140^\circ$，这三个点是方程$8x^3 - 6x - 1 = 0$的三个实根。
:::

这个三次方程有三个实根。第六章讲过，三次方程的求根公式只有通过复数才能得到这样的实根。在这里，我们却用余弦函数找到了这些根。

## 余弦的幂

我们也可以反过来，用$n\theta$、$(n - 2)\theta$等的余弦来表示$\cos^n\theta$。这类公式有助于在微积分中计算$\cos^n\theta$。要用到的工具是下面的命题。

::: proposition prop:moivre-z-plus-inverse (互为倒数的点之和)
设 $z = \cos\theta + i\sin\theta$。对每一个整数 $n$，
$$ z^n + \frac{1}{z^n} = 2\cos n\theta \quad\text{and}\quad z^n - \frac{1}{z^n} = 2i\sin n\theta. $$ {#eq:moivre-z-plus-inverse}
:::

::: proof
由@thm:moivre-formula，得$z^n = \cos n\theta + i\sin n\theta$和$z^{-n} = \cos(-n\theta) + i\sin(-n\theta) = \cos n\theta - i\sin n\theta$。将这两个等式相加并相减。
:::

::: lean prop:moivre-z-plus-inverse
:::

所以$z^n$和$z^{-n}$关于实轴对称，它们的和是实数（@fig:moivre-z-plus-inverse）。

::: figure fig:moivre-z-plus-inverse {fig=s23-moivre-z-plus-inverse width=0.55}
当$|z| = 1$时，点$z$和点$1/z = \bar z$关于实轴对称。它们的和是菱形的第四个顶点，即实数$2\cos\theta$。
:::

::: example ex:moivre-cos-cubed
设 $z = \cos\theta + i\sin\theta$，则 $2\cos\theta = z + z^{-1}$。由二项式定理，
$$ (z + z^{-1})^3 = z^3 + 3z + 3z^{-1} + z^{-3} = (z^3 + z^{-3}) + 3(z + z^{-1}). $$
由@eq:moivre-z-plus-inverse可知$8\cos^3\theta = 2\cos 3\theta + 6\cos\theta$，所以
$$ \cos^3\theta = \tfrac{1}{4}(\cos 3\theta + 3\cos\theta). $$
用同样的方法，由$(z + z^{-1})^4 = (z^4 + z^{-4}) + 4(z^2 + z^{-2}) + 6$可得
$$ \cos^4\theta = \tfrac{1}{8}(\cos 4\theta + 4\cos 2\theta + 3). $$
:::

::: check chk:moivre-multiple
1. 如果 $\cos\theta = \frac{1}{3}$，那么 $\cos 3\theta$是什么？
2. 用@eq:moivre-sin3计算$\theta = \pi/6$时的$\sin 3\theta$，并与$\sin(\pi/2)$比较。
3. 将$(z - z^{-1})^3$展开以得到$\sin^3\theta = \frac{1}{4}(3\sin\theta - \sin 3\theta)$。
:::
