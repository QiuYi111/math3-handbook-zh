---
title: 半直线
---

## 反射法

一根长杆沿$x > 0$放置，起点为$g$，其端点$x = 0$保持在温度$0$。把$g$延拓到整个直线，使其为奇函数，满足$g(-y) = -g(y)$。这样，$y > 0$处的每个热点，在它的反射点$-y$处都有一个冷点，而在$x = 0$处两者的作用相互抵消。

::: proposition prop:pht-half-line (固定温度的墙) {lean="none: needs the solution of the Cauchy problem for the heat equation with odd extension, which Mathlib does not have"}
设$g$在$(0, \infty)$上有界且可测，对于$x \ge 0$和$t > 0$有
$$ u(x, t) = \int_0^\infty \big( K_t(x - y) - K_t(x + y) \big) g(y) \, dy . $$ {#eq:pht-half-line}
然后 $u$在 $[0, \infty) \times (0, \infty)$上连续，具有 $u(0, t) = 0$。它在 $(0, \infty) \times (0, \infty)$上光滑，并在那里满足 $u_t = u_{xx}$。如果 $g$在 $x_0 > 0$处连续，则 $u(x, t) \to g(x_0)$趋近于 $(x, t) \to (x_0, 0)$。对于 $g = 1$，
$$ u(x, t) = \operatorname{erf}\Big( \frac{x}{\sqrt{4t}} \Big) . $$ {#eq:pht-wall}
:::

::: proof
设对$y > 0$，$\tilde g(y) = g(y)$；对$y < 0$，$\tilde g(y) = -g(-y)$；又设$\tilde g(0) = 0$。则$\tilde g$有界且可测，并且
$$ (K_t * \tilde g)(x) = \int_0^\infty K_t(x - y) g(y) \, dy - \int_{-\infty}^0 K_t(x - y) g(-y) \, dy . $$
在最后一个积分中作替换$y \to -y$，得@eq:pht-half-line。所以$u$是@thm:pht-cauchy以数据$\tilde g$为初值的解的限制，该定理的第1、2部分给出光滑性、满足的方程以及极限。对$x = 0$，两个核函数相等，所以$u(0, t) = 0$。

对于$g = 1$，该积分是$\int_{-\infty}^x K_t(z) \, dz - \int_x^\infty K_t(z) \, dz$。由于$K_t$是偶函数，这等于$\int_{-x}^x K_t(z) \, dz = \operatorname{erf}\big( \frac{x}{\sqrt{4t}} \big)$。
:::

函数@eq:pht-wall是满足$\alpha = 0$的相似解。由线性性，若物体的初始温度为$T_0$，从$t = 0$起壁面温度保持为$T_1$，则其温度为
$$ T_1 + (T_0 - T_1) \operatorname{erf}\Big( \frac{x}{\sqrt{4kt}} \Big) , $$ {#eq:pht-wall-general}
现在扩散系数为$k$。它在壁面处的梯度为$\frac{T_0 - T_1}{\sqrt{\pi k t}}$，因为$\operatorname{erf}'(0) = \frac{2}{\sqrt\pi}$。对于绝热的端点，即$u_x(0, t) = 0$的情形，采用偶延拓，取两个核函数之和（@exr:pht-odd）。

## 地球的年龄

在矿井中，温度随深度增加而升高。热量从地球流出，所以地球在冷却。1862年，威廉·汤姆森（即后来的开尔文勋爵）把这一现象变成了一个用来计时的钟表@thomson1862。他假设地球曾经处处是处于熔点的固态岩石，从那时起地表一直是冷的。

::: example ex:pht-kelvin (开尔文对地球年龄的估计)
设岩石的初始温度比地表温度高$T_0 = 3900 \, \mathrm{K}$，扩散系数为$k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$。地表附近测得的梯度为$G = 1 \, \mathrm{K}$，以$27.4 \, \mathrm{m}$为单位。我们把地球看作半空间，取$T_1 = 0$。则由壁面梯度公式，$G = T_0/\sqrt{\pi k t}$，所以
$$ t = \frac{T_0^2}{\pi k G^2} = \frac{(3900 \cdot 27.4)^2}{\pi \cdot 1.2 \cdot 10^{-6}} \, \mathrm{s} = 3.03 \cdot 10^{15} \, \mathrm{s} , $$
这等于$96$百万年。在这段时间内，长度$\sqrt{4kt}$等于$121 \, \mathrm{km}$，与地球半径$6371 \, \mathrm{km}$相比很小。所以半空间是很好的近似。

地球大约有$4.5$亿年的历史，比这差不多老$50$倍。算术没有错，错的是模型。它漏掉了岩石中放射性元素放出的热，这是一个热量来源$f > 0$，1862年时无人知晓。它还忽略了下方的炽热岩石会缓慢流动，把热量带向地表附近的冷层。这使地表附近的梯度保持较大。经过$4.5$亿年后，该模型给出的梯度每公里只有$5.3 \, \mathrm{K}$，而实测值是$36.5$。
:::

## 一个地窖

地表温度随季节升降。这种变化向下能传到多深？

::: proposition prop:pht-cellar (一个周期性表面温度)
设$B$为实数，设$\omega, k > 0$，并令$\beta = \sqrt{\frac{\omega}{2k}}$。函数
$$ u(x, t) = B e^{-\beta x} \cos(\omega t - \beta x) $$ {#eq:pht-cellar}
在$[0, \infty) \times \mathbb{R}$上有界，满足$u_t = k u_{xx}$，且在地表取值为$u(0, t) = B \cos \omega t$。
:::

::: proof
寻找形如$e^{i\omega t - \mu x}$的解，其中$\mu$是复数。方程成立当且仅当$i\omega = k\mu^2$。由于$(1 + i)^2 = 2i$，实部为正的根是$\mu = (1 + i)\beta$。方程是实系数线性方程，所以$B e^{i\omega t - (1 + i)\beta x}$的实部也是解，且等于@eq:pht-cellar。
:::

::: lean prop:pht-cellar
:::

在深度$x$处，振幅变为原来的$e^{-\beta x}$倍，并推迟时间$\frac{\beta x}{\omega}$。

::: example ex:pht-cellar (年周期波)
再取$k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$，并设$\frac{2\pi}{\omega}$为一年。振幅在深度$\frac1\beta = 3.5 \, \mathrm{m}$处衰减为原来的$e$倍。

设地表在其平均值附近上下摆动$12 \, \mathrm{K}$。在深度$\frac{\pi}{2\beta} = 5.5 \, \mathrm{m}$处，振幅为$12 \, e^{-\pi/2} = 2.5 \, \mathrm{K}$，并滞后四分之一年。在$\frac{\pi}{\beta} = 10.9 \, \mathrm{m}$处振幅为$0.5 \, \mathrm{K}$，且滞后半年：地窖在最冷的冬天最暖和。对于日周期波，$\frac1\beta$只有$0.18 \, \mathrm{m}$。@fig:pht-cellar显示年周期波。
:::

::: figure fig:pht-cellar {fig=n9-pht-cellar width=0.95}
年周期波@eq:pht-cellar，其中$B = 1$，$\frac1\beta = 3.5 \, \mathrm{m}$。(a) 深度为$0$、$3.5$、$7$米处在两年内的温度变化。(b) 一年内在时刻$0$、$\frac14$、$\frac12$、$\frac34$时温度随深度的变化。这些时刻地表温度为$1$、$0$、$-1$、$0$；各曲线介于$\pm e^{-\beta x}$之间。深度向下增大。
:::

傅里叶在其1822年的著作中讨论过这个问题 [@fourier1822]。

::: check chk:pht-half-line
1. 一块厚壁初始温度为$20$度，从$t = 0$起其表面被冷却到$0$度。设$k = 10^{-6} \, \mathrm{m^2/s}$。问$10^4$秒后，在深度$0.1 \, \mathrm{m}$处的温度是多少？使用$\operatorname{erf}(0.5) = 0.5205$。
2. 兰兰的年龄与$T_0$的某次幂成正比。是哪一次幂？由$T_0 = 1950 \, \mathrm{K}$可得出哪个年龄？
3. 在哪个时间段内，阻尼长度$\frac1\beta$等于$35 \, \mathrm{m}$？其中$k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$。
:::
