---
title: 一个自由度的情形
---

一个仅依赖于位置的力作用在直线上的质点，是最简单的保守系统。N4 第11章绘制了该系统的相图。这里我们加入质量，并计算单摆的周期 [@arnold1989, §4]。中心场可归约为@sec:nwtn-central中的这一问题。

## 周期

设$U$在某个开区间上属于类$C^2$，一个质量为$m > 0$的质点运动由
$$ m x'' = -U'(x) . $$ {#eq:nwtn-one-degree}
这是@def:phpl-conservative中的保守系统，势能为$V = U/m$。因此能量$E = \frac12 m x'^2 + U(x)$保持不变，运动只发生在$U(x) \le E$处。

::: proposition prop:nwtn-period (一个闭合轨道的周期)
设$a < b$且$U(a) = U(b) = E$，对$a < x < b$有$U(x) < E$，且$U'(a) < 0 < U'(b)$。则@eq:nwtn-one-degree在能量为$E$、介于$a$与$b$之间的运动是周期性的，其周期为
$$ T = \sqrt{2m} \int_a^b \frac{dx}{\sqrt{E - U(x)}} . $$ {#eq:nwtn-period}
:::

::: proof
由$V = U/m$和$e = E/m$可知，@prop:phpl-period的假设成立。因此运动是周期性的，周期为
$$ T = 2 \int_a^b \frac{dx}{\sqrt{2(e - V(x))}} = 2 \int_a^b \frac{\sqrt{m} \, dx}{\sqrt{2(E - U(x))}} = \sqrt{2m} \int_a^b \frac{dx}{\sqrt{E - U(x)}} . $$
:::

::: lean prop:nwtn-period
:::

## 单摆

一个长为$\ell$的单摆，在重力$g$作用下，与最低位置的夹角为$q$，且满足$q'' = -(g/\ell) \sin q$。改变时间单位可使得$g/\ell = 1$：
$$ q'' = -\sin q , \qquad H(q, p) = \frac12 p^2 - \cos q , \qquad p = q' . $$ {#eq:nwtn-pendulum}
@fig:nwtn-pendulum-phase展示了$H$的等值线。水平集$H = -\cos A$对应一个振幅为$A$的摆动，其中$0 < A < \pi$。水平集$H = 1$是经过竖直位置$\pm\pi$的分界线。在其上方，单摆不断翻转。

::: figure fig:nwtn-pendulum-phase {fig=c8-nwtn-pendulum-phase width=1.0}
单摆的相图。振幅为$0.8$、$1.6$和$2.4$的摆动绕原点转圈。分界线$H = 1$（高亮显示）连接位于$\pm\pi$处的鞍点，振幅为$H = 1.5$和$2.4$的转动分别在其上方和下方运行。沿每条轨道进行龙格-库塔积分时，$H$保持为常数，误差在$10^{-8}$以内。
:::

线性方程$q'' = -q$对每个振幅都有周期$2\pi = 6.283185$。单摆较慢。设
$$ K(k) = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad 0 \le k < 1 , $$ {#eq:nwtn-k}
第一类完全椭圆积分。

::: proposition prop:nwtn-pendulum-period (单摆的周期)
@eq:nwtn-pendulum中振幅为$0 < A < \pi$的摆动，其周期为$T(A) = 4 K(\sin(A/2))$。特别地，$T(0.1) = 6.287115$、$T(1) = 6.699976$和$T(\pi/2) = 7.416299$。
:::

::: proof
该摆动具有能量$E = -\cos A$，在$\pm A$处转向，且$U'(\pm A) = \pm\sin A \ne 0$。由@prop:nwtn-period取$m = 1$，并利用$U$的对称性，
$$ T(A) = 2\sqrt{2} \int_0^A \frac{dq}{\sqrt{\cos q - \cos A}} . $$
设$k = \sin(A/2)$。则$\cos q - \cos A = 2(k^2 - \sin^2(q/2))$。代入$\sin(q/2) = k \sin\varphi$，其中$0 \le \varphi \le \pi/2$。于是得到$\cos q - \cos A = 2k^2 \cos^2\varphi$和$\frac12 \cos(q/2) \, dq = k \cos\varphi \, d\varphi$，其中$\cos(q/2) = \sqrt{1 - k^2 \sin^2 \varphi}$。因此被积函数变为$\sqrt2 \, d\varphi / \sqrt{1 - k^2\sin^2\varphi}$，且$T(A) = 4K(k)$。这些数值来自下一段。
:::

::: lean prop:nwtn-pendulum-period
:::

这是 N4 的@eq:phpl-pendulum-period。这些数值来自用$400$个等步长按梯形法则计算的@eq:nwtn-k，用$200$步也得到相同的打印数字。更快的方法使用算术-几何平均$M$：$K(\sin(A/2)) = \pi / (2 M(1, \cos(A/2)))$。这是高斯的一个定理，Go 包中有一个测试比较这两种方法。对于所有不超过$3$的振幅，五次求平均即可达到完整的双精度。Go 函数`PendulumPeriod`用这种方式计算$T$。

::: example ex:nwtn-pendulum-periods (三个振幅)
对于$A = 0.1$，$K = 1.571779$且$T = 6.287115$，只比$2\pi$高出$0.06$%；对于$A = 1$，$K = 1.674994$且$T = 6.699976$，高出$6.6$%；对于$A = \pi/2$，$k = 1/\sqrt2$、$K = 1.854075$且$T = 7.416299$，高出$18$%。@fig:nwtn-period展示了$T(A)$。当$A = 3$时，它为$16.155539$，且当$A \to \pi$时$T \to \infty$。
:::

::: figure fig:nwtn-period {fig=c8-nwtn-period width=0.85}
单摆的周期$T(A) = 4K(\sin(A/2))$随振幅的变化。它从$2\pi$（虚线）开始，并随$A \to \pi$无界增长。圆点标出$A = 0.1$、$1$和$\pi/2$。程序用积分法和龙格-库塔方法检验$T$。
:::

::: pitfall pit:nwtn-small-angle (小角度定律有其适用范围)
定律$T = 2\pi$属于$q'' = -q$，而不属于单摆。对于较小的$A$，有$T(A) \approx 2\pi(1 + A^2/16)$，它在$A = 0.1$时给出$6.287112$。一个振幅从$0.1$增大到$0.2$的时钟，每天慢大约$0.19$%，即约$2.7$分钟。
:::

::: check chk:nwtn-one-degree
1. 质量为2的质点在势场$U(x) = x^2$中运动。用@eq:nwtn-period计算其周期。
2. 单位质量的质点在$U(x) = x^4/4$中运动，能量$E = 1/4$。它在哪里折返？将其周期写成对$[0, 1]$的积分。
3. 当$k \to 1$时，$K(k)$会怎样？这对分界线上的运动说明了什么？
:::
