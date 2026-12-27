---
title: 积分公式
---

第三章的柯西定理指出，解析函数在圆盘内一条闭合曲线上的积分是$0$。将该定理应用于商函数，则可得出更深刻的结果：函数在圆内的值由其在圆周上的值唯一确定。本章的所有结论都源于这个公式。

## 盘上的公式

第一步是关于开集的一个事实。若$U$是开集，且闭圆盘$\bar D(a, r)$包含在$U$中，则存在一个稍大的开圆盘$D(a, R)$，其半径满足$R > r$，也包含在$U$中。闭圆盘是紧集，$U$的补集是闭集，而紧集与不相交的闭集之间的距离为正（@cor:mcont-nearest-point）。若该距离为$\delta$，则任何满足$R < r + \delta$的都可行。

::: theorem thm:cif-integral-formula (柯西积分公式)
设$U$为开集，设$f$是$U$上的全纯函数，并设$\bar D(a, r) \subseteq U$。那么对每个满足$|z - a| < r$的$z$，
$$ f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$ {#eq:cif-formula}
:::

::: proof
选择满足$D(a, R) \subseteq U$的$R > r$，并固定满足$|z - a| < r$的$z$。在$D(a, R)$上定义$g$为
$$ g(\zeta) = \frac{f(\zeta) - f(z)}{\zeta - z} \quad (\zeta \neq z), \qquad g(z) = f'(z) . $$
由@prop:hol-rules可知，函数$g$在$D(a, R) \setminus \{z\}$上全纯；它在$z$处连续，因为$f$在那里复可微。对@thm:cint-cauchy-disc应用只有一个例外点$p = z$的情形，得到函数$g$沿$C(a, r)$的积分等于$0$。所以
$$ \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta = f(z) \oint_{C(a, r)} \frac{d\zeta}{\zeta - z} = 2\pi i \, n\big(C(a, r), z\big) f(z) . $$
指标$n(C(a, r), z)$在圆盘$D(a, r)$上恒定；该圆盘连通且不包含圆周（@thm:cint-index-integer）。在圆心处，由@prop:cint-circle-powers可知它为$1$。因此它在$z$处为$1$，公式得证。
:::

::: lean thm:cif-integral-formula
:::

公式@eq:cif-formula是**柯西积分公式**。它在实函数中没有类似物。区间上的可微函数不由其两端的值唯一确定，但圆盘上的全纯函数由其边界圆周上的值唯一确定。公式赋予圆周上各点值的权重是@fig:cif-opening的模$1/|\zeta - z|$。

对于闭圆盘外的点$z$，同一个积分等于$0$。此时$\zeta \mapsto f(\zeta)/(\zeta - z)$在圆盘$D(a, R')$上全纯，其中$R' = \min(R, |z - a|) > r$，因而适用@thm:cint-cauchy-disc。在圆周本身上，该积分一般不存在。

::: example ex:cif-integrals (利用公式求积分)
该公式将积分转化为数值。对于圆 $|\zeta| = 2$ 和点 $1$，
$$ \oint_{|\zeta| = 2} \frac{e^\zeta}{\zeta - 1} \, d\zeta = 2\pi i \, e . $$
对于$\oint_{|\zeta| = 2} \frac{d\zeta}{\zeta^2 + 1}$，写出$\frac{1}{\zeta^2 + 1} = \frac{1}{2i} \big( \frac{1}{\zeta - i} - \frac{1}{\zeta + i} \big)$。取$f = 1$时，公式对每一项都给出$2\pi i$，因此积分为$0$。对于圆周$|\zeta| = 1$，因子$\frac{1}{\zeta + i}$没有问题，但$\frac{1}{\zeta - i}$的极点在圆周上，因此积分不存在。
:::

::: pitfall
该公式要求闭圆盘包含在$U$内，而不仅是开圆盘。函数$f(z) = 1/(1 - z)$在$\mathbb{D}$上全纯，但在圆周$C(0, 1)$上它甚至在$1$处没有定义。取一个满足$r < 1$的圆周$C(0, r)$，并且只在公式应用之后才让$r$增大。
:::

## 平均值

在中心，$z = a$，参数化$\zeta = a + re^{it}$给出$d\zeta = i r e^{it} \, dt = i(\zeta - a) \, dt$。因子$\zeta - a$被约去，公式变为一个平均值。

::: proposition prop:cif-mean-value (平均值性质)
设$f$在包含$\bar D(a, r)$的开集上是全纯的。则
$$ f(a) = \frac{1}{2\pi} \int_0^{2\pi} f(a + re^{it}) \, dt . $$ {#eq:cif-mean-value}
同样的结论适用于$f$的实部$u$和虚部$v$。
:::

::: proof
将$z = a$代入@eq:cif-formula，并使用$d\zeta = i(\zeta - a) \, dt$。积分的实部和虚部分别是实部和虚部的积分。
:::

::: lean prop:cif-mean-value
:::

所以圆心处的值是圆周上各值的平均值。@fig:cif-mean-value给出了$e^z$在单位圆上的十二个值。它们的平均值是@eq:cif-mean-value的一个梯形和，与$e^0 = 1$相符到八位数字。@sec:cif-computing解释了为什么这么少的点能给出这么多位数字。

::: figure fig:cif-mean-value {fig=n5-cif-mean-value width=1}
(a) 单位圆上十二个等距的点$z_k = e^{2\pi i k/12}$。(b) 圆周在$e^z$下的像以及十二个值$e^{z_k}$。它们的平均值为$1 + 1/12! + 1/24! + \dots$，与$e^0 = 1$相差约$2 \cdot 10^{-9}$。
:::

对于实部，@eq:cif-mean-value说明$u(a)$是$u$在$a$附近的每一个圆上的平均值。第八章将研究所有调和函数都具有这一性质。这里它有一个直接推论：实部不可能在$U$的某点处取得严格最大值，因为如果这样，小圆上的平均值就会小于中心点的值。

::: check chk:cif-formula
1. 计算$\oint_{|\zeta| = 3} \frac{\cos \zeta}{\zeta - \pi} \, d\zeta$和$\oint_{|\zeta| = 3} \frac{\zeta^2}{\zeta - 4} \, d\zeta$。
2. 设$f$为整函数，且对所有$t$有$f(e^{it}) = e^{2it}$。求$f(0)$和$f(1/2)$。
3. 证明$\frac{1}{2\pi} \int_0^{2\pi} \cos(\cos t) \cosh(\sin t) \, dt = 1$。使用$f(z) = \cos z$。
:::
