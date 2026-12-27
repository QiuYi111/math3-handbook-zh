---
title: 小角度
---

对于@fig:rad-opening中的摆，角$\frac{\pi}{9} \approx 0.349$和它的正弦$\sin\frac{\pi}{9} \approx 0.342$很接近。角更小时，两者更接近。在本节中，我们证明正角的正弦小于这个角的弧度数，并看看近似式$\sin x \approx x$有多精确。

## 三个面积

::: theorem thm:rad-squeeze (正弦、角度和正切)
对每一个实数$x$，满足$0 < x < \frac{\pi}{2}$，
$$ \sin x < x < \tan x . $$
:::

::: proof
设$A = (1, 0)$，并设$P = P(x) = (\cos x, \sin x)$，它位于第一象限。射线$OP$与直线$x = 1$相交于点$T$。把点$P$的坐标乘以$\frac{1}{\cos x}$，得到$T = (1, \tan x)$。观察@fig:rad-squeeze中的三个图形。

三角形$OAP$的底是$OA = 1$，高是$\sin x$，所以它的面积是$\frac12\sin x$。单位圆的扇形$OAP$的面积是$\frac12 \cdot 1^2 \cdot x = \frac12 x$，依据是@prop:rad-arc-sector。三角形$OAT$的底是 1，高是$\tan x$，所以它的面积是$\frac12\tan x$。

三角形$OAP$在扇形内，扇形又在三角形$OAT$内。每个图形比外面一个图形小出来的部分都有正面积。所以$\frac12\sin x < \frac12 x < \frac12\tan x$。两边乘以 2。
:::

::: figure fig:rad-squeeze {fig=s19-rad-squeeze width=1}
(a) 三角形$OAP$的面积为$\frac12\sin x$。(b) 扇形$OAP$的面积为$\frac12 x$。(c) 三角形$OAT$的面积为$\frac12\tan x$。每个图形都位于下一个图形之内。
:::

证明需要把角用弧度表示，因为它用到了扇形的面积$\frac12 x$。用度数时，这个命题不成立：$\sin 30^\circ = 0.5$，这比 30 小得多。

::: corollary cor:rad-sin-bound (正弦不超过角的大小)
对每一个实数$x$，$|\sin x| \le |x|$，当且仅当$x = 0$时取等。
:::

::: proof
对于$x = 0$，两边都是 0。对于$0 < x < \frac{\pi}{2}$，用@thm:rad-squeeze。对于$x \ge \frac{\pi}{2}$，有$|\sin x| \le 1 < \frac{\pi}{2} \le x$。对于$x < 0$，由@prop:rad-symmetry得$|\sin x| = |\sin(-x)|$，且$-x > 0$。
:::

余弦也有类似的界。设$0 < x < \pi$。单位圆的弦$AP$是等腰三角形$OAP$的底边，顶角$x$在$O$处。这个角的角平分线垂直于$AP$，并把它平分。每一半都是直角三角形中角$\frac{x}{2}$的对边，这个直角三角形的斜边是 1。所以$AP = 2\sin\frac{x}{2}$，而它比$x$小，依据是@thm:rad-squeeze。距离公式@eq:pyt-distance给出$AP^2 = (\cos x - 1)^2 + \sin^2 x = 2 - 2\cos x$，因为对单位圆上的点$P$有$\cos^2 x + \sin^2 x = 1$。所以$2 - 2\cos x < x^2$。

::: proposition prop:rad-cos-bound (余弦的界)
对每一个实数 $x \ne 0$，
$$ 1 - \frac{x^2}{2} < \cos x \le 1 . $$
:::

::: proof
右边的不等式成立，因为$\cos x$是单位圆上某点的坐标。对于$0 < x < \pi$，左边的不等式就是上面$2 - 2\cos x < x^2$的结果。对于$x \ge \pi$，有$1 - \frac{x^2}{2} \le 1 - \frac{\pi^2}{2} < -1 \le \cos x$。对于$x < 0$，用$\cos(-x) = \cos x$。
:::

## 小角度近似

@thm:rad-squeeze将$x$置于$\sin x$与$\tan x$之间，且@fig:rad-small展示了它们在0附近的三个图像。表格显示了它们之间的接近程度。

| $x$ | $\sin x$ | $\tan x$ | $\cos x$ | $1 - \frac{x^2}{2}$ |
| --- | --- | --- | --- | --- |
| 0.5 | 0.479426 | 0.546302 | 0.877583 | 0.875000 |
| 0.2 | 0.198669 | 0.202710 | 0.980067 | 0.980000 |
| 0.1 | 0.099833 | 0.100335 | 0.995004 | 0.995000 |
| 0.05 | 0.049979 | 0.050042 | 0.998750 | 0.998750 |
| 0.01 | 0.010000 | 0.010000 | 0.999950 | 0.999950 |

::: figure fig:rad-small {fig=s19-rad-small width=0.45}
$\sin x$、$x$和$\tan x$在$0 \le x \le 1.2$时的图像。直线$y = x$位于两条曲线之间，且在0附近，这三个图像几乎重合。
:::

对于以弧度为单位的小角度 $x$，我们可以使用 **小角度近似**
$$ \sin x \approx x, \qquad \tan x \approx x, \qquad \cos x \approx 1 - \frac{x^2}{2} . $$
对于$x = 0.1$，$\sin x \approx x$的误差小于$x$的0.2%；对于$x = 0.01$，其误差小于0.002%。表中显示误差$x - \sin x$接近$\frac{x^3}{6}$。这是正确的，N1证明了这一点。

::: example ex:rad-moon (月亮的大小)
月亮的直径为3474公里，它到地球的距离约为384 400公里。从地球上看，月亮的直径几乎是一个半径为384 400公里的圆的弧。因此，月亮所占据的角度是$\theta \approx \frac{3474}{384\,400} \approx 0.00904$，约等于$0.52^\circ$。太阳所占据的角度也几乎相同。这就是为什么月亮能在日食时遮住太阳。
:::

::: example ex:rad-thumb (拇指的宽度)
一根拇指约宽2厘米。在离眼睛约60厘米的臂长处，它所张的角度约为$\frac{2}{60} = \frac{1}{30}$，约$1.9^\circ$。假设一座2公里外的建筑张同样的角度。其宽度$w$满足$\frac{w}{2000} \approx \frac{1}{30}$，所以$w \approx 67$米。
:::

这些例子说明了为什么弧度是自然的单位。在弧度制下，当$x$很小时，$\frac{\sin x}{x}$接近1。在角度制下，$\sin 1^\circ \approx 0.017452$，它接近于$\frac{\pi}{180} \approx 0.017453$但不接近1。在N1中，这一事实变成了这样的说法：函数$y = \sin x$的图像在原点处的斜率为1，但仅当$x$用弧度表示时才成立。

::: pitfall pit:rad-small-large (大角度的近似)
规则$\sin x \approx x$只适用于用弧度表示的小角度。对于$x = 1$，它给出1，但$\sin 1 \approx 0.841$，误差约为16%。对于$x = 3$，它给出3，而正弦函数从不取这个值。
:::

::: check chk:rad-small
1. 用小角度近似估算$\sin 0.02$、$\tan 0.03$和$\cos 0.1$。用计算器验证。
2. 一座塔距离1公里，其塔顶在水平线以上$2^\circ$处被看到。用$\tan x \approx x$估算它的高度。
3. 证明当$x = 1$、$x = 2$和$x = 10$时，由@cor:rad-sin-bound可得$\sin x < x$，并用计算器验证。
:::
