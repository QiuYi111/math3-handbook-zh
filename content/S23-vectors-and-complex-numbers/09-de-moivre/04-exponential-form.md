---
title: 指数形式
---

这个数$\cos\theta + i\sin\theta$出现在本章的每一个公式中。它的运算规则类似幂的规则：相乘时角度相加，$n$次方时角度乘以$n$。对于正实数底数$a > 0$，我们有同样的规则$a^x a^y = a^{x + y}$和$(a^x)^n = a^{nx}$。这提示我们把$\cos\theta + i\sin\theta$写成以$i\theta$为指数的幂。

## 定义

::: definition def:moivre-exp-i-theta (这个数 $e^{i\theta}$)
对于一个实数$\theta$，设
$$ e^{i\theta} = \cos\theta + i\sin\theta. $$ {#eq:moivre-euler}
一个非零复数写成$z = re^{i\theta}$的形式，其中$r > 0$，$\theta$为实数，这样的形式叫做**指数形式**。
:::

::: lean def:moivre-exp-i-theta
:::

指数形式就是极坐标形式的简称。所以$r = |z|$，且$\theta$是$z$的一个辐角。数$e^{i\theta}$本身就是单位圆上角度为$\theta$的点（@fig:moivre-unit-circle-exp）。这里的@eq:moivre-euler是一个定义。我们并没有计算$e$的$i\theta$次幂，因为复数指数幂目前还没有定义。这样定义的一些理由在本节末尾说明。

::: figure fig:moivre-unit-circle-exp {fig=s23-moivre-unit-circle-exp width=0.55}
单位圆上的点$e^{i\theta}$，两条直角边为$\cos\theta$和$\sin\theta$，这里$\theta = 55^\circ$。它关于实轴的对称点是$e^{-i\theta}$。
:::

例如：$e^{i \cdot 0} = 1$，$e^{i\pi/2} = i$，$e^{i\pi} = -1$和$e^{2\pi i} = 1$。方程$e^{i\pi} + 1 = 0$包含五个数：$0$，$1$，$i$，$\pi$和$e$。

## 指数形式的法则

::: proposition prop:moivre-exp-rules ($e^{i\theta}$的规则)
对于实数$\alpha$，$\beta$，$\theta$和任意整数$n$：

1. $e^{i\alpha} e^{i\beta} = e^{i(\alpha + \beta)}$;
2. $|e^{i\theta}| = 1$ 和 $\dfrac{1}{e^{i\theta}} = e^{-i\theta} = \overline{e^{i\theta}}$；
3. $(e^{i\theta})^n = e^{in\theta}$;
4. $e^{i\alpha} = e^{i\beta}$当且仅当对某个整数$\alpha - \beta = 2\pi k$，有$k$。
:::

::: proof
规则1就是模为$1$的两个数适用的@thm:polar-product。对于规则2，$|e^{i\theta}|^2 = \cos^2\theta + \sin^2\theta = 1$，而$e^{-i\theta} = \cos\theta - i\sin\theta$是共轭复数。由规则1，$e^{i\theta} e^{-i\theta} = e^{0} = 1$。规则3是@thm:moivre-formula。规则4是模为$1$的两个数适用的@prop:polar-equal。
:::

::: lean prop:moivre-exp-rules
:::

有了这些规则，我们就能像对实数幂那样，用指数形式进行计算：
$$ re^{i\alpha} \cdot se^{i\beta} = rs\, e^{i(\alpha + \beta)}, \qquad \frac{re^{i\alpha}}{se^{i\beta}} = \frac{r}{s} e^{i(\alpha - \beta)}, \qquad (re^{i\theta})^n = r^n e^{in\theta}. $$

::: example ex:moivre-exp-compute
我们有$1 + i = \sqrt{2}e^{i\pi/4}$，所以$(1 + i)^{20} = 2^{10} e^{5\pi i} = 1024 e^{i\pi} = -1024$，正如本章开头所示。另外还有$-2 + 2i = 2\sqrt{2}\, e^{3\pi i/4}$和$2e^{i\pi/3} \cdot 3e^{i\pi/6} = 6e^{i\pi/2} = 6i$。
:::

如果把$e^{i\theta}$与$e^{-i\theta}$相加和相减，就得到$n = 1$的另一种形式@prop:moivre-z-plus-inverse：
$$ \cos\theta = \frac{e^{i\theta} + e^{-i\theta}}{2}, \qquad \sin\theta = \frac{e^{i\theta} - e^{-i\theta}}{2i}. $$ {#eq:moivre-cos-sin-exp}

::: pitfall pit:moivre-exp-equal (相同的幂，不同的角)
由$e^{i\alpha} = e^{i\beta}$不能推出$\alpha = \beta$。例如，$e^{0} = e^{2\pi i} = 1$。对于实数，$e^x = e^y$能推出$x = y$，但对$e^{i\theta}$不成立。@prop:moivre-exp-rules的规则4给出正确的结论：对某个整数$k$有$\alpha = \beta + 2\pi k$。解像$e^{3i\theta} = e^{i\pi/2}$这样的方程时，一定要写出$2\pi k$。
:::

## 为何使用字母 $e$

定义@eq:moivre-euler符合实函数$e^{x}$的两个性质。

::: remark rem:moivre-euler-limit (一个极限)
对于实数$x$，当$n$增大时，$(1 + x/n)^n$趋近于$e^x$。现在用$x = i\theta$来试一试。数$1 + i\theta/n$的模是$\sqrt{1 + \theta^2/n^2}$，接近$1$，它的辐角接近$\theta/n$。由@thm:moivre-formula可知，$(1 + i\theta/n)^n$的模接近$1$，辐角接近$\theta$。所以它趋近于$\cos\theta + i\sin\theta$（@fig:moivre-euler-limit）。
:::

::: figure fig:moivre-euler-limit {fig=s23-moivre-euler-limit width=0.95}
$w = 1 + i\pi/n$的幂，从$1$起按顺序连到$w^n$。(a) $n = 4$。(b) $n = 16$。(c) $n = 64$。当$n$增大时，$w^n$趋近于$-1 = e^{i\pi}$，这条路径趋近于单位圆的上半圆。
:::

::: remark rem:moivre-derivative (导数)
对于实数 $k$，函数 $e^{kt}$ 的导数为 $ke^{kt}$。现在令 $f(t) = e^{it} = \cos t + i\sin t$，并对实部和虚部分别求导：
$$ f'(t) = -\sin t + i\cos t = i(\cos t + i\sin t) = ie^{it}. $$
因此，该法则成立于$k = i$。作为一种运动，$e^{it}$绕单位圆运动，其速度$ie^{it}$是位置旋转了直角（@fig:moivre-velocity）。
:::

::: figure fig:moivre-velocity {fig=s23-moivre-velocity width=0.5}
点$e^{it}$沿着单位圆运动，速度为$ie^{it}$。速度是位置绕四分之一圈所得，因此与圆相切，长度为$1$。
:::

大学教材对每一个复数$w$通过幂级数定义$e^{w}$，然后将@eq:moivre-euler作为定理证明。Mathlib 也如此处理。其定理`Complex.exp_mul_I`指出$e^{x i} = \cos x + i\sin x$。

::: check chk:moivre-exp
1. 写出$-3i$和$1 - \sqrt{3}i$的指数形式。
2. 计算$\left(e^{i\pi/12}\right)^{8}$的直角坐标形式。
3. 求所有实数 $\theta$ 满足 $e^{3i\theta} = i$。
:::
