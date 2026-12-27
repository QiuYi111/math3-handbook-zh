---
title: 双曲空间
---

球面是$\mathbb{R}^{n+1}$中的集合$x \cdot x = 1$。现在把点积中的一个符号改变：
$$ \langle x, y \rangle_{\mathrm{L}} = x_1 y_1 + \dots + x_n y_n - x_{n+1} y_{n+1} . $$ {#eq:rmet-lorentz}
这是符号为$(n, 1)$（@def:form-signature）的对称双线性型。集合$\langle x, x \rangle_{\mathrm{L}} = -1$是一个双叶双曲面，由$x_{n+1} \ge 1$和$x_{n+1} \le -1$构成。我们用$x = (x', x_{n+1})$表示$x' \in \mathbb{R}^n$。

::: definition def:rmet-hyperbolic-space (双曲空间)
**双曲空间** $\mathbb{H}^n$是上半部分，即所有满足 $x$且 $\langle x, x \rangle_{\mathrm{L}} = -1$与 $x_{n+1} > 0$的点的集合，其度量是 $\langle \cdot, \cdot \rangle_{\mathrm{L}}$在切空间上的限制。
:::

形式@eq:rmet-lorentz在$\mathbb{R}^{n+1}$上不是正的，因此必须检查它在切空间上是正的。该曲面是$x_{n+1} = \sqrt{1 + |x'|^2}$的图像，是$n$维流形。在$x$处的切向量$v$满足$\langle x, v \rangle_{\mathrm{L}} = 0$，所以$x' \cdot v' = x_{n+1} v_{n+1}$。由柯西–施瓦茨不等式，$x_{n+1}^2 v_{n+1}^2 \le |x'|^2 |v'|^2 = (x_{n+1}^2 - 1) |v'|^2$。若$v' \ne 0$，则$v_{n+1}^2 < |v'|^2$；若$v' = 0$，则$v_{n+1} = 0$。因此，对$v \ne 0$有$\langle v, v \rangle_{\mathrm{L}} > 0$。

映射$(r, \omega) \mapsto (\sinh r \, \omega, \cosh r)$覆盖$\mathbb{H}^n$。它在$r$处的导数是$(\cosh r \, \omega, \sinh r)$，满足平方$\cosh^2 r - \sinh^2 r = 1$。与$S^{n-1}$相切的向量乘以$\sinh r$。所以
$$ g = dr^2 + \sinh^2 r \, ds^2 , $$ {#eq:rmet-hyperbolic-polar}
对$n \ge 2$，度量为旋转度量，其$f = \mathrm{sn}_{-1}$为@sec:rmet-warped。对$n = 1$，曲线$(\sinh r, \cosh r)$的速度为$1$。因此$r$是到$e_{n+1}$的距离。

## 球与半空间

设$e = (0, \dots, 0, 1) \in \mathbb{R}^n$。球模型是$\mathbb{R}^n$的单位球$\{ |b| < 1 \}$，半空间模型是$\{ y \in \mathbb{R}^n : y_n > 0 \}$，其度量为
$$ g_{\mathrm{ball}} = \frac{4 (db_1^2 + \dots + db_n^2)}{(1 - |b|^2)^2} , \qquad g_{\mathrm{half}} = \frac{dy_1^2 + \dots + dy_n^2}{y_n^2} . $$

::: proposition prop:rmet-hyperbolic-models (三个模型)
从$\mathbb{H}^n$到球的映射$\sigma(x) = \frac{x'}{1 + x_{n+1}}$，以及从球到半空间的映射$\kappa(b) = -e + \frac{2(b + e)}{|b + e|^2}$，都是等距变换。
:::

::: proof
*映射$\sigma$。* 它是从$(0, -1)$到超平面$x_{n+1} = 0$的投影。用极坐标表示，为$\sigma(\sinh r \, \omega, \cosh r) = \rho \omega$，其中$\rho = \frac{\sinh r}{1 + \cosh r} = \tanh \frac{r}{2}$，且$0 \le \rho < 1$。$\sigma$的逆映射是
$$ b \mapsto \Big( \frac{2b}{1 - |b|^2}, \frac{1 + |b|^2}{1 - |b|^2} \Big) , $$ {#eq:rmet-sigma-inverse}
所以$\sigma$是微分同胚。现在计算$d\rho = \frac{dr}{2\cosh^2(r/2)} = \frac{1 - \rho^2}{2} dr$和$\sinh r = \frac{2\rho}{1 - \rho^2}$。于是在远离中心$dr^2 + \sinh^2 r \, ds^2 = \frac{4}{(1 - \rho^2)^2} ( d\rho^2 + \rho^2 ds^2 )$处，括号内是平直度量。在中心处，等式由连续性成立。

*映射$\kappa$。* 设$\iota(z) = \frac{2z}{|z|^2}$，其中$z \ne 0$。其导数是
$$ d\iota_z v = \frac{2}{|z|^2} \Big( v - 2 \frac{z \cdot v}{|z|^2} z \Big) , \qquad |d\iota_z v| = \frac{2|v|}{|z|^2} , $$ {#eq:rmet-inversion}
因为括号内是$v$关于超平面$z^\perp$的反射。有$\kappa(b) = \iota(b + e) - e$和$\iota \circ \iota = \mathrm{id}$，所以$\kappa \circ \kappa = \mathrm{id}$，其中两边都有定义。$\kappa(b)$的最后一个坐标是
$$ \kappa(b)_n = -1 + \frac{2(b_n + 1)}{|b + e|^2} = \frac{1 - |b|^2}{|b + e|^2} . $$ {#eq:rmet-kappa-height}
所以$\kappa(b)$位于半空间当且仅当$b$位于球内。由于$\kappa$是其自身的逆映射，它是从球到半空间的微分同胚。由@eq:rmet-inversion和@eq:rmet-kappa-height可知，$\frac{|d\kappa_b v|}{\kappa(b)_n} = \frac{2|v|}{1 - |b|^2}$。左边是$d\kappa_b v$在$g_{\mathrm{half}}$中的长度，右边是$v$在$g_{\mathrm{ball}}$中的长度。
:::

对$n = 2$，半空间模型是@def:ccs-hyperbolic-plane的双曲平面，曲率为$K = -1$（@thm:ccs-hyperbolic-curvature）。@fig:rmet-models展示了每个模型中的三条测地线（@thm:ccs-hyperbolic-geodesics）。

::: figure fig:rmet-models {fig=g8-rmet-models width=1.0}
在$\mathbb{H}^2$的三种模型中，三条测地线（实线、虚线、点线）如图所示。（a）双曲面上，每条测地线都位于过$0$的平面内。（b）圆盘中，是两条直径和一条与单位圆成直角相交的弧。（c）半平面中，是一条竖直线和两个圆心在$x$轴上的半圆。
:::

::: example ex:rmet-half-plane-distance (一条不是最短的线段)
在半平面中，设$p = (-1, 1)$，$q = (1, 1)$。水平线段的高度为$1$，所以长度为$2$。两点也在半圆$x = \sqrt2\cos\theta$，$y = \sqrt2\sin\theta$上。其速度为$\frac{1}{\sin\theta}$，原函数为$\ln\tan\frac{\theta}{2}$。所以从$\frac{\pi}{4}$到$\frac{3\pi}{4}$的弧长为$2\ln(1 + \sqrt2) = 1.76275$。由下一节的@eq:rmet-half-space-distance，这就是距离。
:::

::: check chk:rmet-hyperbolic
1. $\sigma$把$(\sinh 1, 0, \dots, 0, \cosh 1)$映到球上的哪一点？
2. $\kappa$把球的中心映到哪里？
3. 从$(0, 1)$到$(0, 5)$在半平面内的垂直线段长度是多少？
:::
