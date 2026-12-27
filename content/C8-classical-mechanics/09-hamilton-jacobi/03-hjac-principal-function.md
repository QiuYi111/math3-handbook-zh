---
title: 作用作为终点的函数
---

哈密顿-雅可比方程有一个具有明确意义的解。它是第三章中的作用量，沿真实运动计算，并视为终点的函数 [@landau1976, 第七章]，[@arnold1989, §46]。

## 哈密顿主函数

设 $L(q, v, t)$ 是定义在 $\mathbb{R}^n$ 中位置开集上的超正则拉格朗日量（@def:hmec-hyperregular），$H$ 是其哈密顿函数。固定一个初始点 $(q_0, t_0)$。从 $q_0$ 出发的运动由其初始动量 $p_0$ 决定。其在时间 $t$ 的位置是 $p_0$ 和 $t$ 的光滑函数。

::: definition def:hjac-principal-function (哈密顿主函数)
设$V$是满足$t > t_0$的点$(q, t)$组成的开集。对每个$(q, t) \in V$，令$\gamma_{q, t}$是$[t_0, t]$上从$q_0$到$q$的一条运动，其初动量是$(q, t)$的光滑函数。这个运动族的**哈密顿主函数**是
$$ \mathcal{S}(q, t) = \int_{t_0}^tL\bigl( \gamma_{q, t}(s), \gamma_{q, t}'(s), s \bigr)\,ds . $$ {#eq:hjac-principal}
:::

::: lean def:hjac-principal-function
:::

在第三章中，字母$S$表示任意曲线的作用（@def:varp-action）。这里只允许运动，而$\mathcal{S}$是$V$上的函数，不是曲线空间上的函数。

这样的族在什么时候存在？如果终点$q$对$p_0$的导数在某条运动处可逆，那么@thm:inverse-function就在它附近给出一个族。时间很短时就是这种情况。确实，$q = q_0 + (t - t_0)\,\partial H/\partial p(q_0, p_0, t_0) + O((t - t_0)^2)$，而且对$p_0$的导数也是如此，并且在$p_0$的紧子集上一致成立。矩阵$\partial^2H/\partial p^2$可逆，因为$L$是超正则的。所以$q$对$t - t_0 > 0$的导数是可逆的。在$t = t_0$本身，所有运动都位于$q_0$，而$\mathcal{S}$在那里有奇点。

::: theorem thm:hjac-principal-function (主函数满足方程)
在$V$上函数$\mathcal{S}$是光滑的，且
$$ d\mathcal{S} = p\,dq - H\,dt , $$ {#eq:hjac-dprincipal}
其中$p$是$\gamma_{q, t}$的末动量，$H$在$(q, p, t)$处取值。所以$\mathcal{S}$满足哈密顿-雅可比方程@eq:hjac-time。
:::

::: lean thm:hjac-principal-function
:::

你将在@exr:hjac-principal-function中证明这一点。$\partial\mathcal{S}/\partial q$的公式来自终点移动时的第一变分（@thm:varp-first-variation）。对运动而言，@eq:varp-first-variation-parts中的积分是$0$，只剩下终点项$L_v \cdot h = p \cdot h$。

::: example ex:hjac-principal-free (两个主函数)
设 $m = 1$ 和 $t_0 = 0$。

- 对于自由粒子，到$(q, t)$的运动具有恒定速度$(q - q_0)/t$，所以$\mathcal{S} = \lvert q - q_0 \rvert^2/(2t)$。于是$\partial\mathcal{S}/\partial q = (q - q_0)/t$是动量，$-\partial\mathcal{S}/\partial t = \lvert q - q_0 \rvert^2/(2t^2)$是能量。
- 对于谐振子$H = \frac12(p^2 + \nu^2q^2)$，满足$q(0) = q_0$和$q(t) = q$的运动在$0 < \nu t < \pi$时存在且唯一，并且
$$ \mathcal{S}(q, t) = \frac{\nu}{2\sin\nu t}\Bigl( (q^2 + q_0^2)\cos\nu t - 2qq_0 \Bigr) . $$ {#eq:hjac-principal-oscillator}
当$q_0 = 0$，$q = \nu = 1$时，这就是@ex:varp-oscillator的值$\frac12\cot t$。
:::

## 运动轨迹相交之处

在$\nu t = \pi$处，公式@eq:hjac-principal-oscillator失效。从$q_0$出发的运动是$q(t) = q_0\cos\nu t + \frac{p_0}\nu\sin\nu t$，而在$t = \pi/\nu$时，对每个$p_0$（@fig:hjac-principal），这些运动全都在$-q_0$处。这一点有无数条运动到达，而该时刻的其他任何点都没有运动到达。所以$\mathcal{S}$在那里不能定义为$q$的函数。在第三章中，同一时刻作为作用量取最小值的区间终点出现过（@prop:varp-short-minimum）。

::: figure fig:hjac-principal {fig=c8-hjac-principal width=0.85}
谐振子$\nu = 1$从$t = 0$时的$q_0 = \frac12$出发、初动量从$-2$到$2$的运动。在$q$轴与虚线之间，每个点$(q, t)$恰好位于一条运动上。在$t = \pi$处，所有运动都相交于$q = -\frac12$。
:::

## 特征

我们也可以从任意一组初始值$S(q, t_0) = \sigma(q)$出发。让每个点$q$以动量$p = \partial\sigma/\partial q$开始运动，并按哈密顿方程运动，同时让$S$沿运动以速率$p \cdot q' - H = L$增长。只要从初始点$q$到时刻$t$的位置的映射是微分同胚，这样就为每个点给出一个值，得到的结果满足@eq:hjac-time。这些运动是偏微分方程的特征线。因此，哈密顿方程和哈密顿-雅可比方程是同一个问题的两种形式[@evans2010, 第3.3节]。

## 特征函数

设$L$和$H$不依赖于$t$，并设$t_0 = 0$。那么我们可以不指定时间，而指定能量$E$，问从$q_0$到$q$的运动是怎样的。

::: definition def:hjac-characteristic-function (哈密顿特征函数)
假设在$V$的某一点，有$\partial^2\mathcal{S}/\partial t^2 \ne 0$。在该点附近，由$-\partial\mathcal{S}/\partial t(q, t) = E$解出$t = t(q, E)$。**哈密顿特征函数**是
$$ W(q, E) = \mathcal{S}(q, t(q, E)) + E\,t(q, E) . $$ {#eq:hjac-characteristic}
:::

::: lean def:hjac-characteristic-function
:::

由@eq:hjac-dprincipal可知，数$E = -\partial\mathcal{S}/\partial t$是运动的能量。因此，$W$由$-\mathcal{S}$得到，所用的步骤与由$L$得到$H$的步骤相同，只是现在作用于变量对$(t, E)$。由$dW = d\mathcal{S} + E\,dt + t\,dE$我们得到
$$ dW = p\,dq + t\,dE , \qquad \text{so} \qquad H\Bigl( q, \frac{\partial W}{\partial q} \Bigr) = E , \qquad \frac{\partial W}{\partial E} = t . $$ {#eq:hjac-dw}
沿运动有$L + H = p \cdot q'$，因此$W = \int_0^tp \cdot q'\,ds$。这就是沿运动取的@def:varp-reduced-action的约化作用量。

::: example ex:hjac-characteristic-free (自由粒子)
对于$\mathcal{S} = \lvert q - q_0 \rvert^2/(2t)$，能量为$E = \lvert q - q_0 \rvert^2/(2t^2)$。于是$t = \lvert q - q_0 \rvert/\sqrt{2E}$，并且$W = \sqrt{2E}\,\lvert q - q_0 \rvert$。它对$E$的导数是$\lvert q - q_0 \rvert/\sqrt{2E} = t$。
:::

::: pitfall pit:hjac-three-s (三个函数)
生成函数$S(q, P)$可以是满足@eq:hjac-mixed的任意函数。完全积分也是生成函数，并且还满足哈密顿-雅可比方程。主函数$\mathcal{S}(q, t)$是单个解，对应一组初始值。
:::

::: check chk:hjac-principal
1. 计算质量为$m$的自由粒子的$\mathcal{S}(q, t)$，并验证@eq:hjac-time。
2. 由@eq:hjac-principal-oscillator验证$\partial\mathcal{S}/\partial q$是运动的末动量。
3. 对于振动系统，已知$\nu = 1$、$q_0 = \frac12$，在时间$\frac{3\pi}2$内，从$q_0$到$q$的运动有多少条？
:::
