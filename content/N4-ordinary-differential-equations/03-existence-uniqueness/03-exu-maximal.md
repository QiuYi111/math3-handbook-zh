---
title: 极大解
---

局部定理给出一个依赖于矩形区域的解区间。较大的矩形区域，或围绕解曲线上较晚一点的矩形区域，能给出更长的区间。本节将这些部分整合成一个在最大可能区间上的解。整个过程中，$\mathbf{f} \colon U \to \mathbb{R}^n$在$\mathbf{x}$上连续且局部利普希茨。

## 粘合

::: lemma lem:exu-gluing (解粘合)
设$\mathbf{x}$和$\mathbf{y}$是方程@eq:exu-system在区间$J_1$和$J_2$上的解，且对某个$\mathbf{x}(\tau) = \mathbf{y}(\tau)$有$\tau \in J_1 \cap J_2$。则$\mathbf{z}$在$J_1 \cup J_2$上定义良好，因为当$\mathbf{z} = \mathbf{x}$时它等于$J_1$，当$\mathbf{z} = \mathbf{y}$时它等于$J_2$；并且它是该方程的一个解。
:::

::: proof
由@lem:exu-uniqueness知，在$\mathbf{x} = \mathbf{y}$上$J_1 \cap J_2$，所以$\mathbf{z}$定义良好。两个区间相接，所以$J_1 \cup J_2$是一个区间。令$\mathbf{x}_0 = \mathbf{z}(\tau)$，再令$t \in J_1 \cup J_2$。若$t \in J_1$，则$\tau$与$t$之间的区间含于$J_1$，其中$\mathbf{z} = \mathbf{x}$，而$\mathbf{x}$的积分方程给出
$$ \mathbf{z}(t) = \mathbf{x}_0 + \int_\tau^t \mathbf{f}(s, \mathbf{z}(s)) \, ds . $$
若$t \in J_2$，对$\mathbf{y}$也有同样的结论。所以$\mathbf{z}$在$J_1 \cup J_2$上满足积分方程。在$\tau$与点$t$之间的每一段区间上，映射$\mathbf{z}$等于$\mathbf{x}$或$\mathbf{y}$，所以它在这段区间上连续，从而在$J_1 \cup J_2$上连续。由@lem:ode-integral-equation知，$\mathbf{z}$是一个解。
:::

@fig:exu-gluing用$y' = y^2 - t$演示了该引理，这就是第一章中一直使用的例子。两个重叠区间上的解在$t = 0$处取相同的值，合起来就是两个区间之并上的一个解。

::: figure fig:exu-gluing {fig=n4-exu-gluing width=0.75}
方程$y' = y^2 - t$在初始条件$y(0) = 0.5$下的两个解：一个定义在$[-2, 0.5]$上（蓝色，实线），一个定义在$[-0.5, 4]$上（橙色，虚线）。坐标轴下方的粗条表示这两个区间。在阴影标出的重叠区间$[-0.5, 0.5]$上，两个解取值相同，合起来构成$[-2, 4]$上的一个解。
:::

## 最大解

::: definition def:exu-maximal (极大解)
如果不存在定义在区间$\tilde J \supsetneq J$上与$\mathbf{x}$在$J$上一致的解，那么@eq:exu-system的解$\mathbf{x} \colon J \to \mathbb{R}^n$称为**极大解**。此时$J$称为这个解的**极大区间**。
:::

::: lean def:exu-maximal
:::

所以极大解不能再延长。下一个定理说明，$U$中的每一个点都恰好落在一条极大解的图像上，而经过该点的其他任何解都是这条极大解的一部分。

::: theorem thm:exu-maximal (极大解)
设$\mathbf{f}$在开集$U$上连续，且关于$\mathbf{x}$局部利普希茨，并设$(t_0, \mathbf{x}_0) \in U$。则：

1. 存在唯一一条极大解$\mathbf{x}$，满足$\mathbf{x}(t_0) = \mathbf{x}_0$。
2. 它的极大区间是开区间：$J = (\omega_-, \omega_+)$，其中$-\infty \le \omega_- < t_0 < \omega_+ \le \infty$。
3. 问题@eq:exu-system、@eq:exu-initial的每一个解，都是$\mathbf{x}$限制在$J$的某个子区间上得到的。
:::

::: proof
设$J$为所有解的区间之并。由@thm:exu-picard-lindelof知至少存在一个解，所以$J$是一个区间，它包含$t_0$且不止包含一个点。对每个$t \in J$，令$\mathbf{x}(t) = \mathbf{y}(t)$，其中$\mathbf{y}$是问题在$t$处定义的任意一个解。这样的两个解在$t_0$处取值相同，所以由@lem:exu-uniqueness知它们在$t$处也相同，因此$\mathbf{x}$定义良好。

对每个$t \in J$，取一个在$t$处定义的问题的解$\mathbf{y}$。它的区间同时包含$t_0$和$t$，并且在两者之间的区间上$\mathbf{x} = \mathbf{y}$。所以$\mathbf{x}$在$t_0$与$J$的每个点之间的区间上都连续，从而在$J$上连续，并且在$t$处满足积分方程@eq:exu-integral。由@lem:ode-integral-equation知，$\mathbf{x}$是$J$上的一个解。问题的每个解的区间都含于$J$，并且在那里与$\mathbf{x}$一致，这就是第3部分。

解$\mathbf{x}$是极大的：如果一个更大的区间上有一个与$\mathbf{x}$一致的解，它就是这个问题的解，并且它的区间含于$J$。问题的另一个极大解是$\mathbf{x}$的限制（由第3部分），而由于它是极大的，它就等于$\mathbf{x}$。这就证明了第1部分。

对于第2部分，假设$J$包含其右端点$\omega_+$。于是，$(\omega_+, \mathbf{x}(\omega_+)) \in U$和@thm:exu-picard-lindelof在$[\omega_+ - h, \omega_+ + h]$上给出一个满足$\mathbf{y}(\omega_+) = \mathbf{x}(\omega_+)$的解$\mathbf{y}$。由@lem:exu-gluing，$\mathbf{x}$和$\mathbf{y}$可拼接成该问题在$J \cup [\omega_+, \omega_+ + h]$上的一个解，该解大于$J$。这与$J$的定义矛盾。左端相同。
:::

两端$\omega_-$和$\omega_+$依赖于初始点。需要强调这一点时，我们把极大区间记为$J(t_0, \mathbf{x}_0)$。该定理在$U$的每一点都给出一个函数值：每个点恰好有一条极大解经过。两条极大解的图像要么相同，要么不相交，因为一旦有公共点，它们就是同一个初值问题的解。所以极大解的图像填满$U$且互不交叉，就像第一章方向场中的解一样。

::: example ex:exu-quadratic-maximal ($y' = y^2$的最大解)
对于$y' = y^2$在$U = \mathbb{R}^2$和$y(0) = c$上，分离变量得到$y = c/(1 - ct)$对$c \ne 0$。对于$c > 0$，这是在$(-\infty, 1/c)$上的一个解，当$t \to 1/c$时它趋近于$\infty$，因此无法延续到$1/c$之外。它的最大定义区间是$(-\infty, 1/c)$。对于$c < 0$，最大定义区间是$(1/c, \infty)$，而对于$c = 0$，解$y = 0$存在于$\mathbb{R}$上。公式$c/(1 - ct)$对$c > 0$也定义了一个在$(1/c, \infty)$上的函数。该函数是一个不同的最大解，例如经过点$(2/c, -c)$。
:::

这个例子说明了解析公式误导人的两种方式。只有找出解在哪里终止，公式才告诉我们区间；它还可能把两条极大解合成一个表达式，正如@pit:foe-general-solution所提醒的。

::: check chk:exu-maximal
1. 求$y' = -y^2$、$y(0) = 1$的最大解及其最大定义区间。
2. 设$\mathbf{x}$是$(\omega_-, \omega_+)$（其中$t_1 \in (\omega_-, \omega_+)$）上的极大解。为什么$\mathbf{x}$也是经过$(t_1, \mathbf{x}(t_1))$的极大解？
3. 为何最大区间不能是$(\omega_-, \omega_+]$的形式？
:::
