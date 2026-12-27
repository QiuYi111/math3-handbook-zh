---
title: 埃尔米特方程与艾里方程
---

两个具有多项式系数的方程显示了级数解所能做到的两件事。在埃尔米特方程中，对于参数的某些特殊值，级数会终止。在艾里方程中，级数永不终止，且解在$t = 0$处发生性质变化。

## 埃尔米特方程

这个方程
$$ y'' - 2t y' + 2\mu y = 0 $$ {#eq:frob-hermite}
带有实参数$\mu$的方程是**埃尔米特方程**。其系数是多项式，因此由@thm:frob-analytic可知，每个解在整个$\mathbb{R}$上都是其泰勒级数之和。各项在$t^k$处的贡献分别为$(k + 2)(k + 1) a_{k+2}$、$-2k a_k$和$2\mu a_k$，所以
$$ a_{k+2} = \frac{2(k - \mu)}{(k + 2)(k + 1)} \, a_k . $$ {#eq:frob-hermite-recurrence}
同样有偶解和奇解。若$\mu = n$为非负整数，则与$n$具有相同奇偶性的级数终止于$n$次。首项系数为$2^n$的多项式解是埃尔米特多项式$H_n$：
$$ H_0 = 1 , \quad H_1 = 2t , \quad H_2 = 4t^2 - 2 , \quad H_3 = 8t^3 - 12 t , \quad H_4 = 16 t^4 - 48 t^2 + 12 . $$
它们有罗德里格斯型的公式$H_n(t) = (-1)^n e^{t^2} \frac{d^n}{dt^n} e^{-t^2}$，并且在权重$e^{-t^2}$下关于$\mathbb{R}$正交，这一点由@exr:frob-hermite-recurrence和@exr:frob-hermite-orthogonal证明。

赫尔米特方程来源于量子力学中的谐振子。代入 $u = e^{-t^2/2} y$。则 $u' = e^{-t^2/2} (y' - t y)$ 和 $u'' = e^{-t^2/2} (y'' - 2t y' + (t^2 - 1) y)$，因此 @eq:frob-hermite 变为
$$ -u'' + t^2 u = (2\mu + 1) \, u . $$ {#eq:frob-oscillator}
在物理单位中，$-u'' + t^2 u$是粒子在势能$t^2$中的能量，而一个态是满足$u$且满足$\int u^2 < \infty$的解。函数$H_n e^{-t^2/2}$就是这样的态，其能量为$2n + 1$。@fig:frob-hermite展示了前四个。

::: figure fig:frob-hermite {fig=n4-frob-hermite width=0.9}
函数$H_n(t) \, e^{-t^2/2}$（其中$n = 0, 1, 2, 3$）除以$\sqrt{2^n n!}$，使所有函数的平方积分相同。第$n$个函数有$n$个零点。当$|t|$很大时，所有函数均按$e^{-t^2/2}$衰减。
:::

对于其他$\mu$，两个级数都不终止。此时当$k$很大时，@eq:frob-hermite-recurrence中的比值$a_{k+2}/a_k$接近$2/k$。这是$e^{t^2} = \sum_m t^{2m}/m!$中$t^k$系数的比值，由此可知解像$e^{t^2}$那样增长，而$u$像$e^{t^2/2}$那样增长。这一点可以严格证明。于是多项式是唯一给出态的解，谐振子的能量是奇数。

## 艾里方程

**艾里方程**$y'' = t y$是最简单的方程，它的解在一点的一侧振荡，在另一侧增长或衰减。对于在$Q$的简单零点附近的每个方程$y'' = Q(t) y$，它都是模型。第1节在@eq:frob-airy-series中求出了它的两个级数解$y_1$和$y_2$。

实践中使用的解是其他组合。设
$$ c_1 = \frac{3^{-2/3}}{\Gamma(\frac23)} = 0.355028\ldots , \qquad c_2 = \frac{3^{-1/3}}{\Gamma(\frac13)} = 0.258819\ldots , $$
其中用到了N1中的伽马函数。艾里函数为
$$ \mathrm{Ai} = c_1 y_1 - c_2 y_2 , \qquad \mathrm{Bi} = \sqrt{3} \, ( c_1 y_1 + c_2 y_2 ) . $$ {#eq:frob-ai-bi}
由反射公式$\Gamma(\frac13) \Gamma(\frac23) = 2\pi/\sqrt{3}$可得它们的朗斯基行列式$W(\mathrm{Ai}, \mathrm{Bi}) = 2\sqrt{3} \, c_1 c_2 = 1/\pi$。这些因子的选取是为了满足在$+\infty$处的行为：$\mathrm{Ai}$是在该处衰减的解，至多相差一个常数因子。$\mathrm{Bi}$是一个增长解，在$t < 0$的一侧其大小与$\mathrm{Ai}$相同。

两个区域可以从方程中读出。对于$t > 0$，正解是凸的，因此若在某个$t_0 > 0$处为正且递增，则它会持续保持正性并不断增长。对于$t < 0$，方程是$y'' + |t| y = 0$，是一个振荡系统，其频率$\sqrt{|t|}$向左增大，因此零点逐渐靠近，振幅减小。

精确形式来自渐近展开理论，N23对此有详细论述。令$\zeta = \frac23 t^{3/2}$，当$t \to +\infty$时，
$$ \mathrm{Ai}(t) \sim \frac{e^{-\zeta}}{2 \sqrt{\pi} \, t^{1/4}} , \qquad \mathrm{Bi}(t) \sim \frac{e^{\zeta}}{\sqrt{\pi} \, t^{1/4}} , $$ {#eq:frob-airy-plus}
并且
$$ \mathrm{Ai}(-t) \sim \frac{\cos(\zeta - \frac{\pi}{4})}{\sqrt{\pi} \, t^{1/4}} , \qquad \mathrm{Bi}(-t) \sim -\frac{\sin(\zeta - \frac{\pi}{4})}{\sqrt{\pi} \, t^{1/4}} , $$ {#eq:frob-airy-minus}
其中$f \sim g$表示$f/g \to 1$，而对振荡函数来说，其差异与$t^{-1/4}$相比很小[@olver2026, 9.7]。@fig:frob-airy将这些函数与上述形式作了比较。

::: figure fig:frob-airy {fig=n4-frob-airy width=0.9}
$\mathrm{Ai}$（实线）和$\mathrm{Bi}$（虚线），其中$-12 \le t \le 2.5$，并带有@eq:frob-airy-minus在$t < 0$时的包络$\pm 1/(\sqrt{\pi} \, |t|^{1/4})$（细线）。两个函数在包络线内振荡，并依次与其相切。对于$t > 0$，点线表示渐近形式@eq:frob-airy-plus，它们与函数的比值随$t$增大而趋于1；在$t = 2.5$处，这些形式的误差在4%以内。
:::

::: example ex:frob-airy-ratio (增长有多大？)
在$t = 2$处，@eq:frob-airy-plus的形式给出$\mathrm{Ai}(2) \approx 0.0360$和$\mathrm{Bi}(2) \approx 3.13$，而真实值为$0.0349$和$3.30$。在$t = 10$处，比值$\mathrm{Bi}/\mathrm{Ai}$约为$2 e^{2\zeta} = 2 e^{42.2}$，即约为$4 \cdot 10^{18}$。一个程序若以$\mathrm{Ai}$的初始值从$0$积分到$10$来求解$y'' = t y$，则初始值会产生大小为$10^{-16}$的误差，而误差按$\mathrm{Bi}$增长。这样算出的解就由增长部分主导。为计算大$t$时的$\mathrm{Ai}$，可以从右向左积分，此时$\mathrm{Ai}$是增长解；或者使用多取几项的@eq:frob-airy-plus。
:::

::: check chk:frob-hermite-airy
1. 由@eq:frob-hermite-recurrence求出$H_4$，并检验其首项系数。
2. 验证$u = e^{-t^2/2}$是否满足@eq:frob-oscillator，并求其能量。
3. 求$\mathrm{Ai}(-t)$由@eq:frob-airy-minus预测出的第一个零点，并与$2.33811$比较。
:::
