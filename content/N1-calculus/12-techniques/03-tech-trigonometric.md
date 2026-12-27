---
title: 三角积分与三角代换
---

我们需要关于正弦、余弦和$\pi$的四个事实，它们来自第16章：$\sin' = \cos$和$\cos' = -\sin$（@thm:sin-cos-derivatives），$\sin^2 x + \cos^2 x = 1$（@prop:sin-sq-add-cos-sq），和角公式@eq:elem-addition，以及值$\sin 0 = 0$、$\sin(\pi/2) = 1$、$\cos(\pi/2) = 0$、$\sin \pi = 0$和$\cos \pi = -1$（@prop:elem-periodic）。

## 正弦与余弦的幂

在$y = x$时，和角公式给出$\cos 2x = \cos^2 x - \sin^2 x$和$\sin 2x = 2 \sin x \cos x$。利用$\sin^2 x + \cos^2 x = 1$，第一个公式给出
$$ \sin^2 x = \frac{1 - \cos 2x}{2} , \qquad \cos^2 x = \frac{1 + \cos 2x}{2} . $$ {#eq:tech-half-angle}
这些公式用于化偶次幂。奇次幂会多出一个因子，可用于代换。

::: example ex:tech-sine-powers (正弦的幂)
1. 由@eq:tech-half-angle，$\int_0^\pi \sin^2 x \, dx = \Big[ \frac x2 - \frac{\sin 2x}{4} \Big]_0^\pi = \frac\pi2$。同样地，$\int_0^\pi \cos^2 x \, dx = \frac\pi2$。两者相加得$\int_0^\pi 1 \, dx = \pi$，正如应有的结果。
2. 对于奇次幂，写出 $\sin^3 x = (1 - \cos^2 x) \sin x$。用@sec:tech-table的规则3，取$g = \cos$，得到原函数 $-\cos x + \frac13 \cos^3 x$。所以 $\int_0^\pi \sin^3 x \, dx = \big( 1 - \tfrac13 \big) - \big( -1 + \tfrac13 \big) = \frac43$。
3. 对于$\sin^2 x \cos^3 x = \sin^2 x (1 - \sin^2 x) \cos x$，取$g = \sin$：原函数是$\frac13 \sin^3 x - \frac15 \sin^5 x$，且$\int_0^{\pi/2} \sin^2 x \cos^3 x \, dx = \frac13 - \frac15 = \frac{2}{15}$。
:::

乘积$\sin(mx) \cos(nx)$、$\sin(mx) \sin(nx)$和$\cos(mx) \cos(nx)$可以用和角公式化为和。例如$2 \sin(mx) \sin(nx) = \cos((m - n)x) - \cos((m + n)x)$。对整数$m, n \ge 1$，这给出
$$ \int_0^{2\pi} \sin(mx) \sin(nx) \, dx = \begin{cases} 0 & m \ne n , \\ \pi & m = n , \end{cases} $$ {#eq:tech-orthogonality}
因为 $\int_0^{2\pi} \cos(kx) \, dx = \big[ \sin(kx)/k \big]_0^{2\pi} = 0$ 对每个整数 $k \ne 0$。

## 分部积分两次

第11章说到了$e^x \sin x$的积分。两次分部积分会回到最初的积分，我们由此解出它。

::: example ex:tech-exp-sine (指数乘正弦的积分)
设 $I = \int_0^\pi e^x \sin x \, dx$ 和 $J = \int_0^\pi e^x \cos x \, dx$。由 @thm:integration-by-parts 结合 $g = \exp$（@thm:exp-derivative），
$$ I = \big[ e^x \sin x \big]_0^\pi - \int_0^\pi e^x \cos x \, dx = 0 - J , \qquad J = \big[ e^x \cos x \big]_0^\pi + \int_0^\pi e^x \sin x \, dx = -e^\pi - 1 + I . $$
所以$I = -J = e^\pi + 1 - I$，并且
$$ \int_0^\pi e^x \sin x \, dx = \frac{e^\pi + 1}{2} \approx 12.0703 . $$
对$[0, x]$采用相同的步骤可得原函数$\frac12 e^x (\sin x - \cos x)$。通过乘积法则检验：它的导数是$\frac12 e^x (\sin x - \cos x) + \frac12 e^x (\cos x + \sin x) = e^x \sin x$。
:::

## 代换 x = sin θ

半径为1的圆盘的四分之一面积是$\int_0^1 \sqrt{1 - x^2} \, dx$，这应等于$\pi/4$。被积函数在积分表中没有原函数。代换$x = \sin \theta$消去了平方根，因为$1 - \sin^2 \theta = \cos^2 \theta$。@fig:tech-trig-substitution展示了它背后的三角形。

::: figure fig:tech-trig-substitution {fig=n1-trig-substitution width=1}
(a) 单位圆上的点$(\cos \theta, \sin \theta)$，其中$\theta = 0.7$。在斜边为1的直角三角形中，$\theta$的对边是$x = \sin \theta \approx 0.644$，另一条边是$\sqrt{1 - x^2} = \cos \theta \approx 0.765$。(b) 四分之一圆盘是$[0, 1]$上$\sqrt{1 - x^2}$下方的区域。它的面积是$\int_0^1 \sqrt{1 - x^2} \, dx = \pi/4 \approx 0.785$。
:::

::: example ex:tech-quarter-disk (四分之一圆盘的面积)
对@thm:substitution取$g(\theta) = \sin \theta$，定义在$[0, \pi/2]$上，合并$[0, 1]$上的$f(x) = \sqrt{1 - x^2}$。函数$g$有连续的导数$\cos$，它把$[0, \pi/2]$映射到$[0, 1]$，并且$g(0) = 0$，$g(\pi/2) = 1$。在$[0, \pi/2]$上余弦非负（@prop:elem-periodic），所以$\sqrt{1 - \sin^2 \theta} = \cos \theta$。因此
$$ \int_0^1 \sqrt{1 - x^2} \, dx = \int_0^{\pi/2} \sqrt{1 - \sin^2 \theta} \, \cos \theta \, d\theta = \int_0^{\pi/2} \cos^2 \theta \, d\theta = \Big[ \frac\theta2 + \frac{\sin 2\theta}{4} \Big]_0^{\pi/2} = \frac\pi4 . $$
用@cor:ftc-linear-substitution可知，半径为$r$的圆的面积是$4 \int_0^r \sqrt{r^2 - x^2} \, dx = 4 r^2 \int_0^1 \sqrt{1 - u^2} \, du = \pi r^2$。因此，第16章中由余弦级数定义的数$\pi$，就是几何学中的那个数。
:::

其他的平方根需要其他代换。对于$1 + x^2$取$x = \tan \theta$，因为$1 + \tan^2 \theta = 1/\cos^2 \theta$由@eq:elem-tan-derivative得出。对于$x^2 - 1$取$x = \cosh t$，使用第16章的双曲函数，因为$\cosh^2 t - 1 = \sinh^2 t$（@prop:elem-hyperbolic）。

::: example ex:tech-tan-substitution (换元 x = tan θ)
取 $g(\theta) = \tan \theta$ 与 $[0, \pi/4]$，加上 $g(0) = 0$、$g(\pi/4) = 1$ 和 $g'(\theta) = 1/\cos^2 \theta$。对于 $f(x) = 1/(1 + x^2)^2$，我们得到 $f(\tan \theta) \, g'(\theta) = \cos^4 \theta / \cos^2 \theta = \cos^2 \theta$。所以
$$ \int_0^1 \frac{dx}{(1 + x^2)^2} = \int_0^{\pi/4} \cos^2 \theta \, d\theta = \Big[ \frac\theta2 + \frac{\sin 2\theta}{4} \Big]_0^{\pi/4} = \frac\pi8 + \frac14 \approx 0.6427 . $$
@exr:tech-quadratic-recursion利用分部积分法得到相同的结果。
:::

::: pitfall pit:tech-square-root-sign
等式$\sqrt{\cos^2 \theta} = \cos \theta$仅在$\cos \theta \ge 0$处成立。一般情况下$\sqrt{\cos^2 \theta} = \lvert \cos \theta \rvert$。在$x = \sin \theta$条件下于$[0, \pi]$上，函数$\sqrt{1 - \sin^2 \theta} \cos \theta$在$[0, \pi/2]$上等于$\cos^2 \theta$，在$[\pi/2, \pi]$上等于$-\cos^2 \theta$。它在$[0, \pi]$上的积分值为0，这与$\int_{\sin 0}^{\sin \pi} \sqrt{1 - x^2} \, dx = \int_0^0 = 0$一致。如果你在整个区间上写出$\cos^2 \theta$，会得到$\pi/2$，这是错误的。
:::

::: check chk:tech-trigonometric
1. 计算 $\int_0^{\pi/2} \cos^2 x \, dx$ 和 $\int_0^{\pi/2} \sin x \cos x \, dx$。
2. 计算 $\int_0^{\pi} \sin(2x) \sin(3x) \, dx$。
3. 使用$x = \sin \theta$计算$\int_0^{1/2} \frac{dx}{\sqrt{1 - x^2}}$，并与表格中$\arcsin$行进行比较。
:::
