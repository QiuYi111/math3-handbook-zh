---
title: 从影子重建图片
---

X射线穿过物体时会变弱。其强度在入射前与穿过后的比值的对数，等于沿射线方向密度的积分。扫描仪测量平面内所有射线的这一值。能否计算出每个点的密度？

::: definition def:imgp-radon (Radon 变换)
对于角度$\varphi$，设$\theta = (\cos\varphi, \sin\varphi)$和$\theta^\perp = (-\sin\varphi, \cos\varphi)$。$f \in L^1(\mathbb{R}^2)$的**Radon变换**为
$$ Rf(\varphi, s) = \int_{-\infty}^{\infty} f(s\theta + t\theta^\perp) \, dt . $$ {#eq:imgp-radon}
对于固定的$\varphi$，函数$Rf(\varphi, \cdot)$是$f$在角度$\varphi$上的投影。
:::

::: lean def:imgp-radon
:::

这条直线由满足$\langle x, \theta \rangle = s$的点$x$组成。由@thm:fub-fubini可知，在坐标$(s, t)$下，积分对每个$\varphi$和几乎每个$s$都存在，且投影属于$L^1(\mathbb{R})$。角度$\varphi$和$\varphi + \pi$确定同一条直线，因此$0 \le \varphi < \pi$就足够了。

::: example ex:imgp-discs (一个圆盘和两个圆盘)
设$f$在以$0$为圆心、半径为$1$的圆盘上取值为$1$，在圆盘外取值为$0$。距离为$|s| < 1$的直线与圆盘相交成一条长度为$2\sqrt{1 - s^2}$的弦。所以每个投影在$|s| \le 1$上为$2\sqrt{1 - s^2}$。$0$处是什么？

若圆心移到$a$，投影就平移$\langle a, \theta \rangle$。两个半径为$1$、圆心在$(2, 0)$和$(-2, 0)$的圆盘，在角度$0$处的投影由以$s = 2$和$s = -2$为中心的两个半椭圆组成。在角度$90^\circ$时，两者重合，投影为$4\sqrt{1 - s^2}$。当$4 |\cos\varphi| \ge 2$时，阴影不重叠，即偏离圆心连线轴最多$60^\circ$。
:::

## 投影与傅里叶变换

::: theorem thm:imgp-fourier-slice (傅里叶切片定理) {lean="none: the Fourier slice theorem needs a rotation of the plane as a change of variables and Fubini for the Fourier transform of the projection, which has no short proof from Mathlib"}
设 $f \in L^1(\mathbb{R}^2)$。对每一个角度 $\varphi$ 和每一个 $\sigma \in \mathbb{R}$，投影的傅里叶变换为
$$ \int_{-\infty}^{\infty} Rf(\varphi, s) \, e^{-2\pi i s \sigma} \, ds = \hat f(\sigma \theta) . $$ {#eq:imgp-fourier-slice}
:::

::: proof
映射$(s, t) \mapsto x = s\theta + t\theta^\perp$是旋转，因此它保持面积，且$\langle x, \theta \rangle = s$。由@thm:fub-fubini
$$ \hat f(\sigma\theta) = \int_{\mathbb{R}^2} f(x) \, e^{-2\pi i \sigma \langle x, \theta \rangle} \, dx = \int_{-\infty}^{\infty} \Big( \int_{-\infty}^{\infty} f(s\theta + t\theta^\perp) \, dt \Big) e^{-2\pi i s \sigma} \, ds . $$
:::

所以投影决定了$\hat f$，从而几乎处处确定了$f$（@cor:ftr-injective）。对于定义在$\mathbb{R}$上的函数$w$，我们记作
$$ (B_w f)(x) = \int_0^\pi \int_{-\infty}^{\infty} |\sigma| \, w(\sigma) \, \hat f(\sigma\theta) \, e^{2\pi i \sigma \langle x, \theta \rangle} \, d\sigma \, d\varphi . $$ {#eq:imgp-back-projection}
由切片定理，$B_w f$只取决于$Rf$。内层积分用响应$|\sigma| \, w(\sigma)$对角度$\varphi$处的投影进行滤波，并取$s = \langle x, \theta \rangle$处的值。外层积分把通过$x$的所有直线上的值相加。合起来就是**滤波反投影**。

::: theorem thm:imgp-filtered-back-projection (滤波反投影) {lean="none: the filtered back-projection formula needs the Fourier slice theorem and Fourier inversion in polar coordinates, which Mathlib does not give in this form"}
设$f \in L^1(\mathbb{R}^2)$连续且可积。

1. 设$w \colon \mathbb{R} \to \mathbb{C}$可测且为偶函数，满足$\int |\sigma| \, |w(\sigma)| \, d\sigma < \infty$。则对每个$x$，二重积分@eq:imgp-back-projection绝对收敛，且$B_w f = W * f$，其中有界连续函数为
$$ W(x) = \int_{\mathbb{R}^2} w(|\xi|) \, e^{2\pi i x \cdot \xi} \, d\xi . $$ {#eq:imgp-point-spread}
2. 若$f$连续且$\hat f \in L^1(\mathbb{R}^2)$，则当$w = 1$时，对每个$x$，二重积分都绝对收敛，且$B_1 f(x) = f(x)$。
:::

::: proof
对于$\mathbb{R}^2$上的非负或可积 Borel 函数$G$，由@thm:cvar-polar以及把圆周分成两半，可得
$$ \int_{\mathbb{R}^2} G(\xi) \, d\xi = \int_0^\pi \int_{-\infty}^{\infty} G(\sigma\theta) \, |\sigma| \, d\sigma \, d\varphi . $$ {#eq:imgp-polar}

第1部分。我们可以在一测度为$0$的集合上改变$w$的取值，并把它取为 Borel 函数。由@eq:imgp-polar取$G = |w(|\xi|)|$，函数$w(|\xi|)$在$\mathbb{R}^2$上可积。所以$W$存在且有界，并由@thm:mct-dominated知它连续。由于$|\hat f| \le \lVert f \rVert_1$，函数$G(\xi) = w(|\xi|) \, \hat f(\xi) \, e^{2\pi i x \cdot \xi}$也可积。现在由@eq:imgp-polar和$\hat f$的定义可得
$$ (B_w f)(x) = \int_{\mathbb{R}^2} w(|\xi|) \Big( \int_{\mathbb{R}^2} f(y) \, e^{-2\pi i y \cdot \xi} \, dy \Big) e^{2\pi i x \cdot \xi} \, d\xi = \int_{\mathbb{R}^2} f(y) \, W(x - y) \, dy . $$
我们可以交换积分顺序，因为$|w(|\xi|)| \, |f(y)|$在$\mathbb{R}^2 \times \mathbb{R}^2$上可积。

第2部分。由@eq:imgp-polar取$G(\xi) = \hat f(\xi) e^{2\pi i x \cdot \xi}$，二重积分绝对收敛，且等于$\int \hat f(\xi) e^{2\pi i x \cdot \xi} d\xi$。由@thm:ftr-inversion的第2部分可知这是$f(x)$。
:::

在第2部分中，内层积分对几乎每个$\varphi$都存在。第1部分对$f$除$L^1$外别无要求，因此它适用于圆盘和其他有边缘的图像。代价是有一点模糊。

## 这个程序

假设我们有$M$个角度$\varphi_k = \frac{\pi k}{M}$，以及在$s = l d$处的取值。距离为$d$的样本其频率最高可达$\frac{1}{2d}$，因此我们取$w = 1$用于$|\sigma| \le \frac{1}{2d}$和$w = 0$以上的部分。在此频带上的滤波器$|\sigma|$具有核函数$K$，其中
$$ K(0) = \frac{1}{4d^2} , \qquad K(ld) = 0 \text{ for even } l \ne 0 , \qquad K(ld) = -\frac{1}{\pi^2 l^2 d^2} \text{ for odd } l $$ {#eq:imgp-ramp-kernel}
(@exr:imgp-ramp-kernel).

::: algorithm alg:imgp-back-projection (滤波反投影)
输入：`p[k][l+r]`，即角度$\varphi_k$处的投影在位置$ld$的值，其中$|l| \le r$。`Kernel(l, d)`等于$d \, K(ld)$，所以对`j`求和可近似卷积的积分。投影必须为$0$，当$|s| > rd$时。程序返回一个函数，当$|x| \le rd$时近似$f$。再往外，它会漏掉一些通过$x$的直线，其值是错的。

```go file=examples/C6/imaging/radon.go region=backprojection
q := New(angles, 2*r+1, func(k, l int) float64 { // filter each projection
    s := 0.0
    for j := range p[k] {
        s += Kernel(l-j, d) * p[k][j]
    }
    return s
})
return func(x, y float64) float64 {
    s := 0.0
    for k := range q { // add the value on the line through (x, y) with the angle phi
        phi := math.Pi * float64(k) / float64(angles)
        at := (x*math.Cos(phi)+y*math.Sin(phi))/d + float64(r)
        l := int(math.Floor(at))
        if l >= 0 && l < 2*r {
            s += q[k][l] + (at-float64(l))*(q[k][l+1]-q[k][l])
        }
    }
    return s * math.Pi / float64(angles)
}
```
:::

对于@ex:imgp-discs的圆盘，使用$180$个角度和$d = \frac1{64}$，程序在中心给出$0.9997$。@fig:imgp-back-projection在图片上展示了七个椭圆。

::: figure fig:imgp-back-projection {fig=c6-imgp-back-projection width=0.95}
从左到右：图片，其投影（从上到下为$\varphi$，从左到右为$s$），以及用$8$、$32$和$180$个角度得到的结果。
:::

角度少会留下条纹。在$64 \times 64$像素上，用$8$个角度时均方根误差为$0.393$，用$32$个角度时为$0.112$，用$180$个角度时为$0.063$。正方形的角位于圆盘$|x| \le 1$之外，占最终平方误差的$30$%。

因子$|\sigma|$放大高频，也放大噪声。设投影样本的噪声相互独立，标准差为$\sigma_0$。在中心不需要插值。由于对所有整数$l$有$\sum_l d^2 K(ld)^2 = \frac{1}{12 d^2}$，该处结果中的噪声约为
$$ \frac{\pi}{M} \sqrt{ \frac{M \sigma_0^2}{12 d^2} } = \frac{\pi \sigma_0}{d \sqrt{12 M}} . $$ {#eq:imgp-scan-noise}
当$\sigma_0 = 0.01$、$M = 180$和$d = \frac1{64}$时，此值为$0.043$。距离$d$减半，噪声加倍。

::: check chk:imgp-radon
1. $\int Rf(\varphi, s) \, ds$是什么，它如何依赖于$\varphi$？
2. 一个很小的密实球位于点$(1, 1)$。在角度$0^\circ$、$45^\circ$和$135^\circ$时，它的影子在哪里？
3. 如果去掉滤波器$|\sigma|$，@fig:imgp-back-projection的哪些部分会改变？
:::
