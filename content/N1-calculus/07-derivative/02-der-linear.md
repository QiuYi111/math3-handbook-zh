---
title: 最佳线性近似
---

在$a$附近，可导函数的图像接近其切线。为了说明接近程度，将$f$在$a + h$处的值表示为切线值加上一个误差项：
$$ f(a + h) = f(a) + f'(a) h + E(h) . $$
对于$f(x) = x^2$的误差是$E(h) = (a + h)^2 - a^2 - 2ah = h^2$。当$h$较小时，误差不仅很小；它还相对于$h$很小，因为$E(h)/h = h$趋于0。这是导数的特征性质。

::: proposition prop:linear-approximation (线性近似)
设$f$在包含$a$的开区间上定义，设$L$为一个数。则$f$在$a$处可导，且导数为$f'(a) = L$，当且仅当存在一个函数$\varepsilon$，该函数在$h$上定义，且在该区间内满足$a + h$。
$$ f(a + h) = f(a) + L h + h \, \varepsilon(h) , \qquad \varepsilon(0) = 0 , \qquad \lim_{h \to 0} \varepsilon(h) = 0 . $$ {#eq:der-linear-approximation}
:::

::: proof
设$f'(a) = L$。对$h \ne 0$，令$\varepsilon(h) = \big(f(a + h) - f(a)\big)/h - L$，并令$\varepsilon(0) = 0$。由$\varepsilon$的定义，@eq:der-linear-approximation对$h \ne 0$成立；当$h = 0$时，两边都是$f(a)$。由@def:derivative得$\varepsilon(h) \to L - L = 0$。反之，设$\varepsilon$如@eq:der-linear-approximation所述。对$h \ne 0$，两边除以$h$得
$$ \frac{f(a + h) - f(a)}{h} = L + \varepsilon(h) , $$
这趋近于$L$。所以$f'(a) = L$。
:::

::: lean prop:linear-approximation
:::

条件$\varepsilon(0) = 0$和$\varepsilon(h) \to 0$共同说明$\varepsilon$在0处连续且值为0。公式@sec:der-rules中链式法则的证明使用了$\varepsilon$这一形式。误差项$h\,\varepsilon(h)$相对于$h$而言很小；第九章将其写作$o(h)$，读作“$h$的小o”。

该命题说明切线是$f$在$a$处的**线性近似**并说明了它为什么最佳。过$(a, f(a))$且斜率为$M$的直线，其误差为$f(a + h) - f(a) - Mh = (L - M)h + h\,\varepsilon(h)$。此误差除以$h$后趋于$L - M$。所以切线是唯一过$(a, f(a))$且误差比$h$小的直线。其他直线在$h$较小时误差都与$|L - M|\,|h|$同阶。@fig:der-linear-approximation展示了平方根函数的误差。

::: figure fig:der-linear-approximation {fig=n1-linear-approximation width=0.8}
$\sqrt x$的图像及其在$a = 4$处的切线，斜率为$\tfrac14$。在$x = 4 + h$处，切线上升了$h/4$，图像低于切线部分的误差为$|E(h)|$，已阴影标出。当$h$较小时，误差约为$h^2/64$，因此其衰减速度远快于$h$。
:::

::: example ex:der-estimates (用切线作估算)
1. 对于$\sqrt x$在$a = 4$处，导数为$1/(2\sqrt 4) = \tfrac14$，由@ex:der-from-definition得出。因此$\sqrt{4 + h} \approx 2 + h/4$。对于$h = 0.1$，得到$\sqrt{4.1} \approx 2.025$，而$\sqrt{4.1} = 2.0248457\dots$；误差约为$0.00015$。为给出误差的界，注意$(2 + h/4)^2 = 4 + h + h^2/16$，所以当$h > 0$时成立。
$$ 0 < 2 + \frac h4 - \sqrt{4 + h} = \frac{h^2/16}{2 + h/4 + \sqrt{4 + h}} < \frac{h^2}{64} . $$
2. 对于$(1 + h)^n$在$h = 0$处，函数$x^n$在1处的导数为$n$，由@prop:power-rule可知。因此$(1 + h)^n \approx 1 + nh$。对于$1.001^{10}$，得到$1.01$，而$1.001^{10} = 1.0100451\dots$。
3. 对于$1/x$在$a = 1$处，导数为$-1$，因此$1/(1 + h) \approx 1 - h$。误差为$1/(1 + h) - (1 - h) = h^2/(1 + h)$，与$h$相比很小。
:::

该近似在$a$附近效果良好，远离它时可能较差。在4处对$\sqrt x$求切线得到$\sqrt 9 \approx 2 + 5/4 = 3.25$，误差为$0.25$。第九章加入$h^2$、$h^3$及更高次项，并证明在距$a$给定距离处的误差界限。

形式@eq:der-linear-approximation是后续各卷所扩展的形式。对于两个变量的函数，单个斜率不够用；一点处的导数变成一个线性映射，而$Lh$变成这个映射作用于向量$h$的结果。商式@def:derivative在那里没有意义，因为我们不能除以向量，但“误差与$h$相比很小”这一条件仍然有意义。

另一种导数形式不含误差项。若$f$在$a$处可导，令$\varphi(x) = \big(f(x) - f(a)\big)/(x - a)$对$x \ne a$成立，并令$\varphi(a) = f'(a)$。那么
$$ f(x) - f(a) = \varphi(x)(x - a) \quad \text{for all } x , $$
且$\varphi$在$a$处连续。反之，若这样的$\varphi$在$a$处连续，则$f$在$a$处可导，且$f'(a) = \varphi(a)$。这是卡拉泰奥多里形式，@exr:der-caratheodory用它证明了链式法则。

::: check chk:der-linear
1. 用$1/x$在1处的切线估计$1/1.02$，并给出误差的界。
2. 对于$f(x) = x^2$在$a = 1$处，求@eq:der-linear-approximation中的$\varepsilon(h)$。
3. 证明：对于 0 处的$f(x) = |x|$，不存在满足@eq:der-linear-approximation的数$L$和函数$\varepsilon$。
:::
