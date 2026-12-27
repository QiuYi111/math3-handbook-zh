---
title: 练习
---

::: exercise exr:foe-classify {level=1}
指出每个方程属于哪些类别：可分离、线性、恰当、齐次、伯努利或黎卡提。有些方程属于多个类别。

1. $y' = t^2 + y^2$.
2. $x' = 1 - \dfrac{4x}{100 + t}$，容积为@sec:foe-models的水箱，每分钟流出$4$升。
3. $y' = t y + t y^3$.
4. $(y + 2t) + (t + 1) y' = 0$.
5. $y' = \dfrac{t + y}{t - y}$.

然后用$x(0) = 0$解方程2，求浓度$x/(100 + t)$的极限。
:::

::: exercise exr:foe-isoclines-linear {level=1}
画出微分方程$y' = t - y$中斜率为$-1$、$0$、$1$和$2$的等斜线，每条线上用短线段表示。其中一条等斜线是解。是哪一条？为什么其他所有解都趋近于它？用公式@eq:foe-linear-solution验证答案。
:::

::: exercise exr:foe-sine {level=1}
画出$y' = \sin y$在$[-2\pi, 2\pi]$上的相线。用@prop:foe-sign-test对每个平衡点进行分类，并用$y(0) = 1$、$3$和$-4$绘制解曲线。当$t \to \infty$趋于无穷时，每条解的极限是什么？
:::

::: exercise exr:foe-cooling {level=1}
有人在午夜发现一具尸体，尸体温度为$30^\circ$，房间温度为$20^\circ$。一小时后，尸体温度为$28^\circ$。取死亡时的体温为$37^\circ$，并用牛顿冷却定律@eq:foe-cooling，估计死亡时间。
:::

::: exercise exr:foe-solve-exact {level=2}
证明方程
$$ \big( y e^{ty} + 2t \big) + \big( t e^{ty} + 2y \big) y' = 0 $$
在平面上是恰当的，求一个势函数，形式为@eq:foe-rectangle-potential，并用$y(0) = 1$求出隐式解。在哪个区间$t$上它是函数？
:::

::: exercise exr:foe-mu-t {level=2}
求微分方程$(t^2 + y^2 + t) + t y \, y' = 0$的积分因子$\mu(t)$，利用@prop:foe-integrating-factor求势函数，再用$y(1) = 1$解方程。
:::

::: exercise exr:foe-bernoulli-solve {level=2}
在$t > 0$上求解伯努利方程$y' + y/t = t y^2$。对于哪些初值$y(1) = y_0 > 0$，解在整个$[1, \infty)$上存在？
:::

::: exercise exr:foe-homogeneous {level=2}
在$t > 0$上求解齐次方程$y' = (y^2 + 2ty)/t^2$，满足@prop:foe-homogeneous。哪些解是射线$y = ct$？证明满足$y(1) = 1$的解在有限的$t$处趋于无穷大，并求出它。
:::

::: exercise exr:foe-riccati-t {level=2}
证明$y = t$满足黎卡提方程$y' = y^2 - t^2 + 1$。利用@thm:foe-riccati-linear求出关于$v$的线性方程，并用积分写出其解。哪个解满足$y(0) = 0$？哪个解满足$y(0) = 1$？对于后一个解，证明$y$在某个点$t^* \in (0, \infty)$处趋于无穷大，并对$t^*$给出下界和上界。
:::

::: exercise exr:foe-transcritical {level=2}
对于$y' = ry - y^2$，对每个$r$求出平衡点及其类型，并画出分岔图。证明$r = 0$是分岔值，并说明为什么@prop:foe-saddle-node不适用。然后加上一个常数：证明$y' = ry - y^2 + \varepsilon$在$\varepsilon > 0$时没有分岔，在$\varepsilon < 0$时有两个鞍结分岔。
:::

::: exercise exr:foe-exact-test-proof {level=3}
设$M$和$N$在包含$(t_0, y_0)$的开矩形$R$上属于$C^1$类，且在$R$上$M_y = N_t$。证明由@eq:foe-rectangle-potential定义的函数$F$，在$R$上满足$F_t = M$和$F_y = N$。可以对积分号下求导。这就证明了@thm:foe-exact-test在矩形上成立，用不着庞加莱引理。
:::

::: exercise exr:foe-continuous-f {level=3}
考虑$y' = -2\sqrt{|y|}$，$y(0) = 1$。

1. 证明$y(t) = (1 - t)^2$对于$0 \le t \le 1$和$y(t) = 0$对于$t \ge 1$在$[0, \infty)$上是一个解。
2. 解在$t = 1$达到平衡点$0$。@thm:foe-phase-line的哪条假设不成立？这条假设在其证明的哪里被用到？
3. 证明问题$y' = -2\sqrt{|y|}$、$y(1) = 0$在$[0, 2]$上不止一个解。
:::

::: exercise exr:foe-monotone {level=3}
设$f$在某个开区间上连续，且$y$是$y' = f(y)$在区间$J$上的一个解。未假设利普希茨条件，因此解不一定唯一。证明$y$在$J$上单调。提示：若$y(t_1) = y(t_2)$在$t_1 < t_2$与$y$之间不恒为常数，在区间$[t_1, t_2]$上考察$y$的最大值和最小值，并考察$f$在两者之间的某一点的符号。
:::

::: exercise exr:foe-normal-form {level=3}
考虑 $y' = r - y - e^{-y}$。

1. 用@prop:foe-saddle-node证明它在$(r, y) = (1, 0)$处发生鞍结分岔，并说明在$r = 1$的哪一侧存在两个平衡点。
2. 将$f$在$(1, 0)$处展开到二阶，并证明当$r$比$1$略大时，平衡点为$y \approx \pm\sqrt{2(r - 1)}$。
3. 用几步牛顿法求出$r = 1.02$时的平衡点，并与第2部分比较。
:::

::: exercise exr:foe-bernoulli-history {level=4 source=bernoulli1695}
1695年12月，雅各布·伯努利在《学人纪事》上征求$a \, dy = y p \, dx + b y^n q \, dx$的解，其中$p$和$q$是$x$的函数。莱布尼茨回答说，他可以把它化归为线性方程。说明这是怎么做的：找出$y$的哪个幂满足线性方程，写出这个方程，并用积分因子求解。然后与约翰·伯努利的代换$y = uv$比较：在这个代换中，$v$满足不含$y^n$项的方程，并证明$u$由可分离方程求出。
:::

::: exercise exr:foe-riccati-history {level=4 source=riccati1724}
黎卡提研究了形如$y' = a y^2 + b t^m$的方程，其中$a$、$b$和$m$是常数。

1. 对于$m = -2$，证明$y = v/t$给出了关于$v$、以$\ln t$为变量的可分离方程，并求解$y' = y^2 - 2/t^2$。
2. 对于$m = 0$，解这个方程。
3. 用@thm:foe-riccati-linear写出关于$y' = y^2 + t^m$的二阶线性方程。当$m = 1$且$a = 1$时，$b = -1$，这是本章的哪个方程？
:::

::: exercise exr:foe-pitchfork-compute {level=2 compute=true}
编写一个绘制$y' = ry - y^3$在$-1 \le r \le 1$中的分岔图的程序，采用两种方法。

1. 对网格上的每个$r$，在$[-2, 2]$上用二分法求$f(r, \cdot)$的零点，在$y$的网格上搜索，标出每个零点，并根据$f_y$的正负画实线或虚线。
2. 对每个$r$，从$[-2, 2]$中的$40$个初值出发，用龙格-库塔法求解方程直到$t = 50$，并画出终值随$r$变化的图。

解释为何第二种方法只能找到吸引点（sinks），以及为何在$r = 0$附近计算缓慢。然后对亚临界形式$y' = ry + y^3 - y^5$重复两种方法，并找出$r$的区间，在该区间内存在两个吸引点和一个吸引点$0$。
:::

::: exercise exr:foe-lean {level=2 lean=true}
陈述这些事实于 Lean 4 并使用 Mathlib 实现，其中`HasDerivAt g a t`说明$g$在$t$处的导数为$a$，并证明这些事实。

1. 函数$t \mapsto e^{2t}$解了$y' = 2y$：它在每个$t$处的导数是$2 e^{2t}$。
2. 它在$t = 0$处的值为$1$。
3. 对于每一个常数$c$，函数$t \mapsto c \, e^{2t}$满足$y' = 2y$。
4. 乘积 $e^{-t} \cdot e^{t}$ 在每个 $t$ 处的导数为 $0$，即积分因子 $e^{-t}$ 在 @prop:foe-integrating-factor 中的计算过程。
:::

::: lean exr:foe-lean
:::
