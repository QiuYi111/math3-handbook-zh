---
title: 三角学
---

@thm:hyb-triangle-inequality中的余弦定理开启了完整的三角学。本节推导双曲三角形的定理，将它们与@sec:sph-trigonometry比较，并证明内角和小于$\pi$。

::: definition def:hyb-triangle (双曲三角形)
**双曲三角形**由$\mathbf{H}^2$中不共线的三个点$A$、$B$、$C$以及它们之间的三条线段组成。它的三条边是$a = d(B, C)$、$b = d(C, A)$和$c = d(A, B)$，在$A$、$B$、$C$处的角分别是$\alpha$、$\beta$、$\gamma$。
:::

::: lean def:hyb-triangle
:::

每个角位于$(0, \pi)$，且三角不等式是严格的。在证明中我们写出$x = \cosh a$、$y = \cosh b$和$z = \cosh c$。

::: theorem thm:hyb-law-cosines (余弦定理) {lean="none: the proof needs the hyperbolic triangle inequality, which this library has not stated yet"}
在双曲三角形中，$\cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma$。
:::

::: proof
在顶点$C$处应用@thm:hyb-triangle-inequality。
:::

用$i a$和$i b$代替$a$和$b$。由于$\cosh(i a) = \cos a$和$\sinh(i a) = i \sin a$，该法则就变成@thm:sph-law-cosines。双曲平面就像虚半径的球面。当$\gamma = \pi / 2$时，我们得到下面的事实。

::: theorem thm:hyb-pythagoras (直角三角形) {lean="none: the proof needs the hyperbolic law of cosines, which this library has not stated yet"}
如果 $\gamma = \pi / 2$，那么 $\cosh c = \cosh a \cosh b$。
:::

::: theorem thm:hyb-law-sines (正弦定理) {lean="none: the proof needs the hyperbolic law of cosines, which this library has not stated yet"}
在双曲三角形中，
$$\frac{\sin \alpha}{\sinh a} = \frac{\sin \beta}{\sinh b} = \frac{\sin \gamma}{\sinh c}.$$
:::

::: proof
根据余弦定理，$\cos \gamma = (x y - z) / (\sinh a \sinh b)$。然后
$$\sin^2 \gamma = \frac{(x^2 - 1)(y^2 - 1) - (x y - z)^2}{\sinh^2 a \sinh^2 b} = \frac{\Delta}{\sinh^2 a \sinh^2 b}, \qquad \Delta = 1 - x^2 - y^2 - z^2 + 2 x y z.$$
所以$\sin^2 \gamma / \sinh^2 c = \Delta / (\sinh^2 a \sinh^2 b \sinh^2 c)$，在$a$、$b$、$c$上对称。
:::

::: theorem thm:hyb-dual-law-cosines (角的余弦定理) {lean="none: this library has not stated it yet"}
在双曲三角形中，$\cos \gamma = -\cos \alpha \cos \beta + \sin \alpha \sin \beta \cosh c$。
:::

::: proof
@thm:hyb-law-sines的证明得到$\sin \alpha = \sqrt{\Delta} / (\sinh b \sinh c)$和$\sin \beta = \sqrt{\Delta} / (\sinh a \sinh c)$。将它们代入，并应用$\cos \alpha$和$\cos \beta$的余弦定理，再乘以$\sinh a \sinh b \sinh^2 c$。则命题变为
$$-(y z - x)(x z - y) + \Delta z = (z^2 - 1)(x y - z),$$
两边都展开为$x y z^2 - x y + z - z^3$。
:::

这条法则没有欧几里得几何的对应形式。角度决定边长，因此不存在不同大小的相似三角形（@exr:hyb-aaa）。

对于直角三角形，两直角边分别为$1$和$1$，$\cosh c = \cosh^2 1$和$c \approx 1.513$，其欧几里得值为$\sqrt{2} \approx 1.414$。小三角形几乎符合欧几里得几何，如同在球面上的情况（@prop:sph-small-triangles），但第三边计算出的长度更长。

::: theorem thm:hyb-angle-sum (角的和) {lean="none: the proof is long and is left to a later pass"}
一个双曲三角形的角满足 $\alpha + \beta + \gamma < \pi$。
:::

::: proof
插入余弦定理并使用 $\sinh 2a + \sinh 2b = 2 \sinh(a + b) \cosh(a - b)$:
$$\cos \alpha + \cos \beta = \frac{(y z - x) \sinh a + (x z - y) \sinh b}{\sinh a \sinh b \sinh c} = \frac{\sinh(a + b) (\cosh c - \cosh(a - b))}{\sinh a \sinh b \sinh c}.$$
由于$c > |a - b|$，这是正数。所以$\cos \alpha > \cos(\pi - \beta)$和$\alpha + \beta < \pi$。由于$\cosh c > 1$，@thm:hyb-dual-law-cosines得出$\cos \gamma > -\cos \alpha \cos \beta + \sin \alpha \sin \beta = \cos(\pi - \alpha - \beta)$。两个角都在$(0, \pi)$中，所以$\gamma < \pi - \alpha - \beta$。
:::

::: definition def:hyb-defect (缺陷)
**三角形的亏角**是$\mathbf{H}^2$中的数值$\delta = \pi - (\alpha + \beta + \gamma)$。
:::

::: lean def:hyb-defect
:::

缺陷是正数。在每一个希尔伯特平面中，角和至多为$\pi$（@thm:hax-saccheri-legendre），而在$\mathbf{H}^2$中它永远不会等于$\pi$。在球面上，角和超过$\pi$的部分为过剩（@def:sph-excess），即面积（@thm:sph-girard）。第11章证明了缺陷等于双曲三角形的面积。

::: example ex:hyb-equilateral (等边三角形)
设 $a = b = c = s$，因此所有角等于某个 $\alpha$。余弦定理给出
$$\cos \alpha = \frac{\cosh^2 s - \cosh s}{\sinh^2 s} = \frac{\cosh s}{1 + \cosh s}.$$
当$s \to 0$趋近于$1/2$时，所以$\alpha \to \pi / 3$。当$s \to \infty$趋近于$1$时，所以$\alpha \to 0$（@fig:hyb-trigonometry）。
:::

::: figure fig:hyb-trigonometry {fig=g2-hyb-trigonometry width=0.66}
等边三角形的角和$3 \alpha$，边长为$s$。它从$\pi$减小到$0$。与虚线$\pi$之间的差距是缺陷。
:::

::: check chk:hyb-trigonometry
1. 一个直角三角形的两条直角边是$1$和$1$。求它的斜边。
2. 是否存在一个双曲三角形，其三个角都是$\pi / 3$？
3. 当$s \to \infty$变化时，等边三角形的亏量如何变化？
:::
