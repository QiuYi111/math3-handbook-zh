---
title: 乘法使图形旋转并拉伸
---

在第六章中，我们用规则$i^2 = -1$将$a + bi$和$c + di$相乘。结果$(ac - bd) + (ad + bc)i$没有清晰的图像。以极坐标形式表示时，乘积变得简单。

::: theorem thm:polar-product (极坐标形式下的乘积)
设 $z = r(\cos\alpha + i\sin\alpha)$ 和 $w = s(\cos\beta + i\sin\beta)$。则
$$ zw = rs\big(\cos(\alpha + \beta) + i\sin(\alpha + \beta)\big). $$ {#eq:polar-product}
:::

证明思路：展开乘积，找出实部和虚部中的两个加法公式 @eq:polar-addition。

::: proof
根据乘积法则，
$$ zw = rs\big[(\cos\alpha\cos\beta - \sin\alpha\sin\beta) + i(\sin\alpha\cos\beta + \cos\alpha\sin\beta)\big]. $$
由@eq:polar-addition可知，括号内的实部是$\cos(\alpha + \beta)$，虚部是$\sin(\alpha + \beta)$。
:::

::: lean thm:polar-product
:::

所以要乘两个复数，只需将模相乘、将辐角相加。由于$rs > 0$，@eq:polar-product是$zw$的极坐标形式，我们可以读出两个事实。

::: corollary cor:polar-mod-arg (乘积的模与辐角)
对于复数 $z \ne 0$ 和 $w \ne 0$：

1. $|zw| = |z|\,|w|$;
2. 如果$\alpha$是$z$的一个辐角，且$\beta$是$w$的一个辐角，那么$\alpha + \beta$是$zw$的一个辐角。
:::

::: lean cor:polar-mod-arg
:::

第一个事实对$z = 0$或$w = 0$也成立，因为两边都变为$0$。

## 图片

固定$w = s(\cos\beta + i\sin\beta)$，并将每个复数$z$乘以$w$。复数$z$的模乘以$s$，其辐角增加$\beta$。因此，乘以$w$使平面绕$0$旋转角度$\beta$，并将每个点到$0$的距离放大$s = |w|$倍（@fig:polar-product）。

::: figure fig:polar-product {fig=s23-polar-product width=0.95}
乘以$w = 1 + \sqrt{3}\,i$，其中$|w| = 2$且$\arg w = \pi/3$，作用于$z = 1 + i$。（a）两个数。（b）将$z$绕$0$旋转$\pi/3$。（c）将结果拉伸$2$倍。终点是$zw = (1 - \sqrt{3}) + (1 + \sqrt{3})i$。
:::

::: example ex:polar-product
设 $z = 1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$ 和 $w = 1 + \sqrt{3}\,i = 2\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$。由 @thm:polar-product，
$$ zw = 2\sqrt{2}\left(\cos\frac{7\pi}{12} + i\sin\frac{7\pi}{12}\right). $$
展开后，$zw = 1 + \sqrt{3}\,i + i - \sqrt{3} = (1 - \sqrt{3}) + (1 + \sqrt{3})i$。比较实部：$2\sqrt{2}\cos\frac{7\pi}{12} = 1 - \sqrt{3}$。因此我们得到了精确值$\cos 105^\circ = \frac{1 - \sqrt{3}}{2\sqrt{2}} = \frac{\sqrt{2} - \sqrt{6}}{4}$。
:::

数$i = \cos\frac{\pi}{2} + i\sin\frac{\pi}{2}$的模是$1$。所以乘以$i$相当于绕$0$转四分之一圈，没有伸缩（@fig:polar-times-i）。在分量上，$i(a + bi) = -b + ai$。这正是第3章中把$(a, b)$从@sec:angle旋转到$(-b, a)$的旋转。同样地，乘以$-1$是半圈旋转，乘以$-i$是顺时针的四分之一圈旋转。

::: figure fig:polar-times-i {fig=s23-polar-times-i width=0.5}
乘以$i$是四分之一转：$z = 3 + i$、$iz = -1 + 3i$、$i^2 z = -3 - i$和$i^3 z = 1 - 3i$。四个四分之一转得到$i^4 z = z$。
:::

乘以正实数$s$只产生拉伸，因为$\arg s = 0$。乘以模为$1$的数只产生旋转。

::: remark rem:polar-similar
乘以$z$将$0$映射到$0$，将$1$映射到$z$，并将$w$映射到$zw$。由于它旋转并拉伸整个平面，顶点为$0$、$1$、$w$的三角形与顶点为$0$、$z$、$zw$的三角形相似（@fig:polar-similar-triangles）。这给出了用直尺和圆规构造乘积的方法：在从$0$到$z$的线段上，作一个与三角形$0$、$1$、$w$相似的三角形。
:::

::: figure fig:polar-similar-triangles {fig=s23-polar-similar-triangles width=0.45}
当$w = 1 + i$时，三角形$0$、$1$、$w$及其在乘以$z = 2 + i$下的像$0$、$z$、$zw$。每条边都旋转了$\theta = \arg z$，并拉伸为$|z| = \sqrt{5}$倍。
:::

## 商

除法是乘以逆元，因此它将模相除，并将辐角相减。

::: proposition prop:polar-quotient (极坐标形式下的商)
设 $z = r(\cos\alpha + i\sin\alpha)$ 和 $w = s(\cos\beta + i\sin\beta)$。则
$$ \frac{1}{w} = \frac{1}{s}\big(\cos(-\beta) + i\sin(-\beta)\big) \quad\text{and}\quad \frac{z}{w} = \frac{r}{s}\big(\cos(\alpha - \beta) + i\sin(\alpha - \beta)\big). $$
:::

::: proof
由@thm:polar-product知，$w$乘以第一个等式右边得$s \cdot \frac{1}{s}(\cos 0 + i\sin 0) = 1$。因此第一个等式右边为$1/w$。然后$z/w = z \cdot (1/w)$，且@thm:polar-product得出第二个公式。
:::

::: lean prop:polar-quotient
:::

例如，$\dfrac{1 + \sqrt{3}\,i}{1 + i} = \dfrac{2}{\sqrt{2}}\left(\cos\left(\dfrac{\pi}{3} - \dfrac{\pi}{4}\right) + i\sin\left(\dfrac{\pi}{3} - \dfrac{\pi}{4}\right)\right) = \sqrt{2}\left(\cos\dfrac{\pi}{12} + i\sin\dfrac{\pi}{12}\right)$。

## 乘积的主辐角

@cor:polar-mod-arg表明$\arg z + \arg w$是$zw$的一个辐角。它并未说明这是主辐角。

::: remark rem:polar-arg-product
设 $z = w = -1 + i$。则 $\arg z + \arg w = 3\pi/4 + 3\pi/4 = 3\pi/2$，大于 $\pi$。积为 $zw = (-1 + i)^2 = -2i$，且 $\arg(zw) = -\pi/2$（@fig:polar-arg-sum）。两个角相差 $2\pi$。正确的规则是
$$ \arg(zw) = \arg z + \arg w + 2\pi k, $$
其中整数$k$为$-1$、$0$或$1$之一，选择它使得右边落在$(-\pi, \pi]$内。和$\arg z + \arg w$介于$-2\pi$与$2\pi$之间，因此这三个$k$值中总有一个适用。
:::

::: figure fig:polar-arg-sum {fig=s23-polar-arg-sum width=0.45}
对于$z = w = -1 + i$，主辐角之和为$3\pi/2$，乘积$zw = -2i$的主辐角为$\arg(zw) = -\pi/2$。这两个角的终边在同一条射线上。
:::

在 Mathlib 中，对于模$2\pi$的角度，同一个结论表述为：乘积的辐角等于各辐角的和，但这是作为角度的和，而不是实数的和。

::: check chk:polar-product
1. 计算 $2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) \cdot 3\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$。
2. 不进行乘法展开，求 $|(3 + 4i)(5 - 12i)|$。
3. 把乘以$-2$和乘以$3i$分别描述为旋转和拉伸。
4. 设 $z = w = -i$。求 $\arg z + \arg w$ 和 $\arg(zw)$。
:::
