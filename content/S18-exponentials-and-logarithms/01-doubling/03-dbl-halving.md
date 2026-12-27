---
title: 减半与衰减
---

把一张正方形纸对折剪开，再把其中一半对折剪开，继续下去。这些碎片的面积是$\frac12, \frac14, \frac18, \dots$。每剪一次，面积乘以$\frac12$。介于0和1之间的因子会使数量缩小，而@sec:dbl-growth-factor的规则仍然成立。

## 衰减因子

::: definition def:dbl-decay (按固定因子衰减)
一个量的值为$Q_0, Q_1, Q_2, \dots$。如果对于每个$n$都有$Q_{n+1} = b \cdot Q_n$，它就是按固定因子$b$衰减，其中$0 < b < 1$。数$b$是**衰减因子**。这些值是$Q_n = a \cdot b^n$，其中$a = Q_0$是初始值，我们说这个量表现为**指数衰减**。
:::

公式$Q_n = a \cdot b^n$的证明和@prop:dbl-formula的证明完全一样：它不用到$b > 1$。同样，每一步减少$p$%，衰减因子就是$1 - \frac{p}{100}$，也就是百分数减少时的乘数。

@fig:dbl-halving显示了不断减半的正方形。它还以新的形式显示了@sec:dbl-chessboard的倍增求和：$\frac12 + \frac14 + \dots + \frac{1}{2^n} = 1 - \frac{1}{2^n}$。@exr:dbl-half-sum要求给出证明。

::: figure fig:dbl-halving {fig=s18-dbl-halving width=0.6}
一个单位正方形不断对折剪开。这些碎片的面积是$\frac12, \frac14, \frac18, \frac{1}{16}, \frac{1}{32}$和$\frac{1}{64}$。剪六次后剩下的那块面积也是$\frac{1}{64}$，所以这六块合起来填满了整个正方形，只差$\frac{1}{64}$。
:::

::: example ex:dbl-medicine
一名患者服用了200毫克药物。每小时身体会排出体内30%的药物。1小时、2小时和5小时后分别还剩多少？

衰减因子是 $b = 1 - 0.3 = 0.7$，所以经过 $n$ 小时后剩下 $200 \cdot 0.7^n$ 毫克。1 小时后为 140 毫克，2 小时后为 98 毫克，5 小时后为 $200 \cdot 0.7^5 = 200 \cdot 0.16807 \approx 33.6$ 毫克。@fig:dbl-medicine 显示了这些数量。
:::

::: figure fig:dbl-medicine {fig=s18-dbl-medicine width=0.8}
@ex:dbl-medicine的药物：经过$n$小时为$200 \cdot 0.7^n$毫克，其中$n = 0, 1, \dots, 8$。各点越来越接近时间轴，但永远不会碰到它。虚线表示20毫克的水平，药物量在第6到第7小时之间穿过这条线。
:::

## 永不为零，却始终低于任何水平

一个以固定因子衰减的量永远不会达到 0。如果$a > 0$和$b > 0$，那么$a \cdot b^n$是正数的乘积，因此为正数。它是否仍能保持在某个水平之上，比如高于初始值的 1%？对于减半的情况，答案是否定的。

::: proposition prop:dbl-halving-small (减半会低于任何水平)
对于每一个整数$n \ge 0$，我们有$2^n \ge n + 1$，因此$\left(\frac12\right)^n \le \frac{1}{n + 1}$。给定任意正数$\varepsilon$，存在一个步骤$n$，其满足$\left(\frac12\right)^n < \varepsilon$。
:::

::: proof
由@prop:dbl-sum，得$2^n = 1 + \left(1 + 2 + \dots + 2^{n-1}\right)$对于$n \ge 1$。括号内的每一个$n$项至少为1，因此$2^n \ge 1 + n$。对于$n = 0$，两边都等于1。对正数取倒数会反转不等式方向，因此$\left(\frac12\right)^n = \frac{1}{2^n} \le \frac{1}{n + 1}$。

现在设 $\varepsilon > 0$。选取一个整数 $n$，满足 $n + 1 > \frac{1}{\varepsilon}$。则 $\frac{1}{n + 1} < \varepsilon$，因此 $\left(\frac12\right)^n < \varepsilon$。
:::

界限$\frac{1}{n + 1}$较弱，但足以用于证明。真实值衰减得快得多：$\left(\frac12\right)^{10} = \frac{1}{1024}$，而该界限仅给出$\frac{1}{11}$。@sec:dbl-linear证明了对于介于0与1之间的每一个衰减因子，都成立这一事实。

::: pitfall pit:dbl-down-up (下降20%，然后上升20%)
价格100先下降20%，再上升20%。是否又回到100？不是。因子是$0.8$和$1.2$，所以价格变为$100 \cdot 0.8 \cdot 1.2 = 96$。20%的上涨是基于降低后的价格80的20%增长。要抵消衰减因子$b$，需乘以$\frac{1}{b}$：此处为$\frac{1}{0.8} = 1.25$，即上涨25%。
:::

::: check chk:dbl-halving
1. 一辆汽车每年贬值15%。它现在的价值是12000。写出它在$n$年后的价值。
2. 数列81、54、36、24是按固定因子衰减吗？给出规律。
3. 经过多少次减半后，一个数量会小于其初始值的$\frac{1}{1000}$？
4. 某价格下降 50%。要回到原来的价格，需要上涨百分之几？
:::
