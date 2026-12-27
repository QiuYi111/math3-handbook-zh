---
title: 两次抛掷之间的时间间隔
---

三个方程有两个积分后，剩下一个只含一个未知数的方程。它说明这本书要过多久才翻转。

## 关于中间分量的一个方程

设$I_1 < I_2 < I_3$。从@eq:rigb-integrals中消去$\Omega_3$，再消去$\Omega_1$：
$$ \begin{aligned} I_1(I_3 - I_1)\Omega_1^2 &= 2EI_3 - \lvert\mathbf{M}\rvert^2 - I_2(I_3 - I_2)\Omega_2^2 , \\ I_3(I_3 - I_1)\Omega_3^2 &= \lvert\mathbf{M}\rvert^2 - 2EI_1 - I_2(I_2 - I_1)\Omega_2^2 . \end{aligned} $$ {#eq:rigb-eliminate}
定义$A, B \ge 0$：
$$ A^2 = \frac{2EI_3 - \lvert\mathbf{M}\rvert^2}{I_2(I_3 - I_2)} , \qquad B^2 = \frac{\lvert\mathbf{M}\rvert^2 - 2EI_1}{I_2(I_2 - I_1)} . $$ {#eq:rigb-ab}
所以$\Omega_1 = 0$时$\lvert\Omega_2\rvert = A$，$\Omega_3 = 0$时$\lvert\Omega_2\rvert = B$。第二个方程@eq:rigb-euler-components平方后变为
$$ \Omega_2'^2 = \sigma^2(A^2 - \Omega_2^2)(B^2 - \Omega_2^2) $$ {#eq:rigb-quadrature-ode}
其中$\sigma$是@eq:rigb-rate的符号。此外，$A^2 - B^2$的符号与$2EI_2 - \lvert\mathbf{M}\rvert^2$相同，因为
$$ A^2 - B^2 = \frac{(I_3 - I_1)(2EI_2 - \lvert\mathbf{M}\rvert^2)}{I_2(I_3 - I_2)(I_2 - I_1)} . $$ {#eq:rigb-difference}

::: proposition prop:rigb-quadrature (用椭圆积分表示的中间分量)
设 $I_1 < I_2 < I_3$，设 $\boldsymbol{\Omega}$为满足 $A, B > 0$的解。

1. 若$A \ne B$，记两者中较小者为$a$，较大者为$b$。则$\Omega_2$在$-a$和$a$之间振荡。它在相邻两个转向点之间单调变化，两转向点之间的时间为
$$ T_f = \int_{-a}^{a}\frac{dx}{\sigma\sqrt{(b^2 - x^2)(a^2 - x^2)}} = \frac{2}{\sigma b}\,K\!\Bigl(\frac ab\Bigr) . $$ {#eq:rigb-flip-time}
该解具有周期 $2T_f$。
2. 若$A = B$，即$\lvert\mathbf{M}\rvert^2 = 2EI_2$，且解不是常数解，则$\Omega_2(t) = \pm A\tanh\bigl(\sigma A(t - t_0)\bigr)$。它没有转向点，从$-A$到$A$需要无限长的时间。
:::

::: proof
第一部分。设$A > B$，则$a = B$，$b = A$；另一种情形只需互换$\Omega_1$和$\Omega_3$。由@eq:rigb-eliminate可知$\lvert\Omega_2\rvert \le a < b$，所以$\Omega_1$永不为零，且符号不变。令$\Omega_2 = a\sin\alpha$和$\Omega_3 = \pm\sqrt{I_2(I_2 - I_1)/(I_3(I_3 - I_1))}\;a\cos\alpha$。第二个方程@eq:rigb-eliminate说明，存在光滑的角度$\alpha(t)$使这成为可能。我们选择符号，使$\alpha' > 0$在某一时刻成立。再由@eq:rigb-euler-components得
$$ \alpha' = \sigma\sqrt{b^2 - a^2\sin^2\alpha} > 0 $$
始终成立。所以$\alpha$无界增长。当$\alpha$是$\pi/2$的奇数倍时，分量$\Omega_2$反向。两个这样的角度之间的时间为$\int_{-\pi/2}^{\pi/2}d\alpha/\alpha' = \frac{2}{\sigma b}K(a/b)$，其中$K$如@eq:nwtn-k所定义。作代换$x = a\sin\alpha$得到另一个积分。当$\alpha$增加$2\pi$之后，三个分量都回到原值。

第二部分。现在$\Omega_2' = \pm\sigma(A^2 - \Omega_2^2)$，只要$\Omega_1\Omega_3 \ne 0$，符号就不变。由@eq:rigb-eliminate，$\Omega_1\Omega_3 = 0$意味着$\lvert\Omega_2\rvert = A$和$\Omega_1 = \Omega_3 = 0$，这是常数解。所以符号永不变。因此该方程中满足$\lvert\Omega_2\rvert < A$的解就是前面给出的解。
:::

::: lean prop:rigb-quadrature
:::

若$A = 0$或$B = 0$成立，则解为绕第三轴或第一轴的稳态旋转。时间中的椭圆积分与第一章单摆的函数相同。

## 本书的数字

“翻转”指的是 $\Omega_2$ 从一个极值点移动到下一个极值点的过程，即从最大值移动到最小值，或反之。因此，$T_f$ 表示两个连续极值点之间的时间间隔。

::: example ex:rigb-flip (从中轴附近出发)
设$I = (1, 2, 3)$，$\boldsymbol{\Omega}(0) = (\varepsilon, 1, 0)$满足$\varepsilon > 0$。则$2E = \varepsilon^2 + 2$，$\lvert\mathbf{M}\rvert^2 = \varepsilon^2 + 4$。所以由@eq:rigb-ab，$A^2 = 1 + \varepsilon^2$，$B = 1$。由于$\Omega_3(0) = 0$，起点是转向点，取最大值$\Omega_2 = 1$。下一个转向点的$\Omega_2 = -1$。它出现在
$$ T_f = \frac{2\sqrt3}{\sqrt{1 + \varepsilon^2}}\,K\!\Bigl(\frac{1}{\sqrt{1 + \varepsilon^2}}\Bigr) . $$ {#eq:rigb-flip-example}
对于$\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$，分别为$12.76$、$20.75$和$28.73$。起点离轴近十倍，时间约增加$2\sqrt3\ln10 = 7.98$。在以$\Omega_2(0) = 1$为单位的时间中，转一圈需要$2\pi$。所以即使误差为$10^{-3}$，书翻转之前也转不到五圈。
:::

@fig:rigb-flip给出三个分量。大部分时间里，书几乎稳定地绕中轴转动，而从$1$变到$-1$的时间很短。

::: figure fig:rigb-flip {fig=c8-rigb-flip width=0.9}
对于$I = (1, 2, 3)$和$\boldsymbol{\Omega}(0) = (10^{-3}, 1, 0)$，$\boldsymbol{\Omega}$的分量如下。中间的分量在$1$和$-1$之间来回变化。它的转向点相距$T_f = 28.73$。
:::

::: check chk:rigb-quadrature
1. 对于$I = (1, 2, 3)$和$\boldsymbol{\Omega}(0) = (1, 1, 1)$求$A$和$B$。哪个分量永不为零？
2. 起点$(0, 1, \varepsilon)$也在中轴附近。现在$A$和$B$哪个更大？物体绕什么轴转动？
3. 为什么$T_f \to \infty$等于$\varepsilon \to 0$不会与中轴的不稳定性相矛盾？
:::
