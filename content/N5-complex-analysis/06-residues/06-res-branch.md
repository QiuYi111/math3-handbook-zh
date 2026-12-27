---
title: 分支割线
---

$\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx$这样的积分，当指数$a$不是整数时，会用到幂 $z^{a-1}$。这个幂只在割平面上全纯。积分就在这个割平面上进行，而且幂在割线两侧的值相差一个常数因子。

## 割平面上的幂

设$\log$为$\mathbb{C} \setminus [0, \infty)$上的对数分支，满足$0 < \arg z < 2\pi$（@def:cps-branch-log），于是$\log z = \ln |z| + i \arg z$。在同一集合上定义$z^{a-1} = e^{(a-1) \log z}$（@def:cps-power）。对$x > 0$，取割线两侧的极限，得到
$$ \lim_{y \to 0^+} (x + iy)^{a-1} = x^{a-1} , \qquad \lim_{y \to 0^-} (x + iy)^{a-1} = x^{a-1} e^{2\pi i (a - 1)} = x^{a-1} e^{2\pi i a} , $$ {#eq:res-two-edges}
因为从上边逼近时$\arg z \to 0$，从下边逼近时$\arg z \to 2\pi$。

**锁孔围道**沿割线的上边从$\varepsilon$到$R$，逆时针绕$C(0, R)$一周，再沿下边从$R$回到$\varepsilon$，然后顺时针绕$C(0, \varepsilon)$一周。图@fig:res-keyhole把两条边之间的间隙画成宽度$2\delta$。当$\delta > 0$时，它是割平面内的一条闭合曲线。幂函数从各自一侧连续延拓到每条边，所以当$\delta \to 0$时，沿两条边的积分趋于沿$[\varepsilon, R]$的积分，这两个积分分别对应@eq:res-two-edges的两个边值。该曲线关于$\varepsilon < |z| < R$中每一点的绕数为$1$。

::: figure fig:res-keyhole {fig=n5-res-keyhole width=0.5}
具有$\varepsilon = 0.35$、$R = 2$，以及围绕割线$[0, \infty)$宽度为$2\delta = 0.16$的间隙，和$\frac{z^{a-1}}{1 + z}$的极点$-1$。在上边沿$z^{a-1}$接近$x^{a-1}$，在下边沿接近$x^{a-1} e^{2\pi i a}$。
:::

::: proposition prop:res-keyhole (一个贝塔积分) {lean="none: needs a change of variables in an improper integral from the beta function of Mathlib; the proof is long"}
若$0 < a < 1$，则
$$ \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a} . $$ {#eq:res-keyhole}
:::

::: proof
该积分收敛，因为被积函数在$0$附近约为$x^{a-1}$，在$\infty$附近约为$x^{a-2}$。令$f(z) = \frac{z^{a-1}}{1 + z}$，$0 < \varepsilon < 1 < R$。唯一的极点是$-1 = e^{i\pi}$，由@prop:res-simple-pole得其留数为$e^{i\pi(a-1)} = -e^{i\pi a}$。由留数定理和极限$\delta \to 0$得
$$ \big( 1 - e^{2\pi i a} \big) \int_\varepsilon^R \frac{x^{a-1}}{1 + x} \, dx + \oint_{C(0, R)} f \, dz - \oint_{C(0, \varepsilon)} f \, dz = -2\pi i \, e^{i\pi a} . $$
在$C(0, R)$上，$|f| \le \frac{R^{a-1}}{R - 1}$，所以积分至多为$\frac{2\pi R^a}{R - 1} \to 0$，因为$a < 1$。在$C(0, \varepsilon)$上，$|f| \le \frac{\varepsilon^{a-1}}{1 - \varepsilon}$，所以积分至多为$\frac{2\pi \varepsilon^a}{1 - \varepsilon} \to 0$，因为$a > 0$。因此
$$ \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{-2\pi i \, e^{i\pi a}}{1 - e^{2\pi i a}} = \frac{-2\pi i}{e^{-i\pi a} - e^{i\pi a}} = \frac{-2\pi i}{-2i \sin \pi a} = \frac{\pi}{\sin \pi a} . $$
:::

当$a = \frac12$时，其值为$\pi$，代换$x = t^2$可验证：$\int_0^\infty \frac{2 \, dt}{1 + t^2} = \pi$。N1中的伽马函数（@def:gamma-function）也给出这个积分，其值为$\Gamma(a) \Gamma(1 - a)$，从而得到第12章的反射公式$\Gamma(a) \Gamma(1 - a) = \frac{\pi}{\sin \pi a}$。@exr:res-gamma-reflection证明了这一点。

当积分收敛时，同样的方法也适用于$\int_0^\infty x^{a-1} R(x) \, dx$，其中有理函数$R$在$[0, \infty)$上没有极点。答案为$\frac{2\pi i}{1 - e^{2\pi i a}}$乘以$z^{a-1} R(z)$（@exr:res-prove-keyhole）的留数之和。

## 对数函数

被积函数中的对数带来不同的跳跃，并且常伴随另一个未知积分。于是一条围道同时给出两个积分。

::: example ex:res-log-integral (求$\ln x/(1 + x^2)$的值)
我们计算$I = \int_0^\infty \frac{\ln x}{1 + x^2} \, dx$。设$\log$是从$\mathbb{C}$去掉负虚轴后得到的区域上的分支，满足$-\frac{\pi}{2} < \arg z < \frac{3\pi}{2}$。当$x > 0$时，它给出$\log x = \ln x$和$\log(-x) = \ln x + i\pi$。沿@fig:res-indented中有小凹口的围道对$f(z) = \frac{\log z}{1 + z^2}$积分。内部唯一的极点是$i$，其留数为$\frac{\log i}{2i} = \frac{i\pi/2}{2i} = \frac{\pi}{4}$。两条线段合起来给出
$$ \int_\varepsilon^R \frac{\ln x}{1 + x^2} \, dx + \int_\varepsilon^R \frac{\ln x + i\pi}{1 + x^2} \, dx = \int_\varepsilon^R \frac{2\ln x + i\pi}{1 + x^2} \, dx . $$
在$S_R$上，$|f| \le \frac{\ln R + 3\pi/2}{R^2 - 1}$；弧长为$\pi R$的圆弧所给的项趋于$0$。在小半圆上，$|f| \le \frac{|\ln \varepsilon| + 3\pi/2}{1 - \varepsilon^2}$，其弧长$\pi \varepsilon$也使该项趋于$0$。所以
$$ \int_0^\infty \frac{2 \ln x + i\pi}{1 + x^2} \, dx = 2\pi i \cdot \frac{\pi}{4} = \frac{i\pi^2}{2} . $$
实部给出$2I = 0$。虚部给出$\pi \int_0^\infty \frac{dx}{1 + x^2} = \frac{\pi^2}{2}$，正是第二个积分的已知值$\frac{\pi}{2}$。
:::

值$I = 0$也可由代换$x \mapsto \frac1x$得出，它将$I$映为$-I$。围道方法还可推广到没有这种对称性的情形，例如@exr:res-mitrinovic中的$\int_0^\infty \frac{\ln x}{(x + 1)(x + 2)} \, dx$。

::: check chk:res-branch
1. 用@eq:res-two-edges中的分支，计算$i^{1/2}$，并求$z^{1/2}$在$4$处从割线下侧逼近的极限。
2. 为什么@prop:res-keyhole需要$0 < a < 1$？
3. 当$a = \frac13$时，求@eq:res-keyhole的值。
:::
