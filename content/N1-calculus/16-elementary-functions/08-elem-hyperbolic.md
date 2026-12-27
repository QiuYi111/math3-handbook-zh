---
title: 双曲函数
---

正弦和余弦的级数分别是指数级数的奇部和偶部，正负号交替出现。若保持符号不变，就得到另外两个函数。

::: definition def:sinh (双曲正弦)
**双曲正弦**是函数 $\sinh : \mathbb{R} \to \mathbb{R}$ 与
$$ \sinh x = \frac{e^x - e^{-x}}{2} = \sum_{k=0}^\infty \frac{x^{2k+1}}{(2k+1)!} = x + \frac{x^3}{6} + \frac{x^5}{120} + \cdots . $$ {#eq:elem-sinh}
:::

::: definition def:cosh (双曲余弦)
**双曲余弦**是函数 $\cosh : \mathbb{R} \to \mathbb{R}$ 与
$$ \cosh x = \frac{e^x + e^{-x}}{2} = \sum_{k=0}^\infty \frac{x^{2k}}{(2k)!} = 1 + \frac{x^2}{2} + \frac{x^4}{24} + \cdots . $$ {#eq:elem-cosh}
:::

这些级数由@eq:elem-exp-series得到：在$e^x + e^{-x}$中，奇次幂相消，偶次幂加倍；在$e^x - e^{-x}$中则反过来。因此$\cosh$是偶函数，$\sinh$是奇函数，$\cosh 0 = 1$和$\sinh 0 = 0$成立。另外$\cosh x + \sinh x = e^x$。

::: proposition prop:elem-hyperbolic
对所有实数$x$和$y$：

1. $\sinh' = \cosh$ 和 $\cosh' = \sinh$。
2. $\cosh^2 x - \sinh^2 x = 1$.
3. $\sinh(x + y) = \sinh x \cosh y + \cosh x \sinh y$ 和 $\cosh(x + y) = \cosh x \cosh y + \sinh x \sinh y$。
4. $\cosh x \ge 1$，且$\sinh$是$\mathbb{R}$到$\mathbb{R}$的严格递增双射。
:::

::: proof
第1部分由$\exp' = \exp$和链式法则得出：$(e^{-x})' = -e^{-x}$。第2部分：$(\cosh x - \sinh x)(\cosh x + \sinh x) = e^{-x} e^x = 1$。第3部分，用定义展开右边；对第一个公式，
$$ \tfrac14 \big[(e^x - e^{-x})(e^y + e^{-y}) + (e^x + e^{-x})(e^y - e^{-y})\big] = \tfrac14 \big[2 e^{x+y} - 2 e^{-x-y}\big] = \sinh(x + y) , $$
第二个是同样的工作。第4部分，$\cosh x = 1 + x^2/2 + \dots \ge 1$因为所有项都至少为0，所以$\sinh' = \cosh > 0$。另外$\sinh x \ge x$对于$x \ge 0$，且$\sinh$是奇数，所以$\sinh x \to \pm\infty$作为$x \to \pm\infty$，而@thm:intermediate-value取遍所有实数值。
:::

::: lean prop:elem-hyperbolic
:::

与@prop:sin-sq-add-cos-sq作比较。点$(\cos t, \sin t)$在圆$x^2 + y^2 = 1$上；点$(\cosh t, \sinh t)$在双曲线$x^2 - y^2 = 1$上，因为$\cosh t \ge 1$，它在右支上。这就是"双曲"这一名称的由来；@fig:elem-sinh-cosh展示了这两种图形。当$t$取遍$\mathbb{R}$时，由命题第4部分，该点恰好绕右支一周。

::: figure fig:elem-sinh-cosh {fig=n1-sinh-cosh width=1}
(a) 双曲余弦（U 形曲线）与双曲正弦在$[-2.2, 2.2]$上的图像。当$x$很大时，两者都接近$e^x/2$（虚线），因为它们与它的差为$\pm e^{-x}/2$。(b) 点$(\cosh t, \sinh t)$沿双曲线$x^2 - y^2 = 1$的右支移动；$t = 1$对应的点是$(1.5431, 1.1752)$。渐近线$y = \pm x$用虚线表示。
:::

若干数值：$\cosh 1 = 1.5430806$，$\sinh 1 = 1.1752012$，$\cosh 2 = 3.7621957$。链子悬挂成$\cosh$的图像，只是经过缩放；在第17章，作为方程$y'' = y$的解，双曲函数还会再次出现，与方程$y'' = -y$的解$\sin$和$\cos$并列。

$\sinh$的逆具有闭式解。为求解$\sinh x = y$，代入$u = e^x > 0$。则得$u - 1/u = 2y$，因此$u^2 - 2yu - 1 = 0$，正根为$u = y + \sqrt{y^2 + 1}$。所以
$$ \operatorname{arsinh} y = \ln\big(y + \sqrt{y^2 + 1}\big) , $$ {#eq:elem-arsinh}
例如$\operatorname{arsinh} 1 = \ln(1 + \sqrt 2) = 0.8813736$。而正弦函数的反函数，在实数轴上不能用$\exp$和$\ln$这样表示。

::: check chk:elem-hyperbolic
1. 证明$\tanh x = \sinh x / \cosh x$满足$\tanh' = 1 - \tanh^2$，并求其在$\pm\infty$处的极限。
2. 精确计算$\cosh(\ln 2)$和$\sinh(\ln 2)$。
3. 由@eq:elem-arsinh求$\operatorname{arsinh} y$的导数，并用@thm:inverse-derivative检验。
:::
