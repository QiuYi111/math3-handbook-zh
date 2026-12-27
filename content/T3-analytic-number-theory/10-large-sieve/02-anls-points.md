---
title: 等距点
---

设 $\delta > 0$。实数 $\alpha_1, \dots, \alpha_R$ 是 **等距点**，间距为 $\delta$，若
$$ \lVert \alpha_r - \alpha_s \rVert \ge \delta \quad\text{for } r \ne s . $$ {#eq:anls-spaced}
这是圆上的距离。点$0.05$和$0.95$之间的距离是$0.1$，而不是$0.9$。若$R \ge 2$，则相邻点之间的$R$段弧的总长度为1，因此$R\delta \le 1$且$\delta \le \frac12$。对于$R = 1$没有条件，此时允许每个$\delta$满足$0 < \delta \le 1$。

主要例子是所有形如 $\frac aq$ 的分数，其中 $1 \le a \le q \le Q$ 且 $\gcd(a, q) = 1$（@fig:anls-farey）。在 0 和 $\frac12$ 附近存在较大的空隙，因为分母较小的分数会将其他分数隔开。

::: figure fig:anls-farey {fig=t3-anls-farey width=0.62}
长度为1的圆上分母不超过10的32个分数。点越大，分母越小。最小距离是$\frac19 - \frac1{10} = \frac1{90}$。
:::

## 一个值与平均值

一个点上的值怎么能用区间上的均值来控制？代价是导数的均值，如@fig:anls-gallagher所示。

::: lemma lem:anls-gallagher (Gallagher不等式)
设 $\delta > 0$，设 $I = [u - \frac\delta2, u + \frac\delta2]$。若 $f \colon I \to \mathbb C$具连续导数，则
$$ |f(u)| \le \frac1\delta \int_I |f(x)| \, dx + \frac12 \int_I |f'(x)| \, dx . $$ {#eq:anls-gallagher}
:::

::: proof
对于$x \in I$我们有$f(u) = f(x) + \int_x^u f'(t) \, dt$。对$x \in I$取平均值。第一项至多为$\frac1\delta \int_I |f|$。在第二项中，点$t < u$仅计为$x \in [u - \frac\delta2, t]$，点$t > u$仅计为$x \in [t, u + \frac\delta2]$。这些$x$的总长度至多为$\frac\delta2$。除以$\delta$后，$|f'(t)|$的权重至多为$\frac12$。
:::

::: figure fig:anls-gallagher {fig=t3-anls-gallagher width=0.9}
$f(x) = |S(x)|^2$在峰值附近的Gallagher不等式。点表示值$f(u)$。虚线是$f$在区间$I$上的均值，该区间长度为$\delta$，箭头是导数必须承担的部分。
:::

一个较长的区间会使第一项很小，而第二项很大。借助这个引理，大筛不等式只需几行即可写出 [@gallagher1967]。

::: proposition prop:anls-weak (第一个大筛不等式)
设$\alpha_1, \dots, \alpha_R$为等距点，间距为$\delta$。则
$$ \sum_{r = 1}^R |S(\alpha_r)|^2 \le \Big(\pi N + \frac1\delta\Big) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$
:::

::: proof
首先对频率作中心化。令$k = M + \lceil \frac N2 \rceil$和$T(\alpha) = e(-k\alpha) S(\alpha)$。则$|T(\alpha)| = |S(\alpha)|$，而$T$是各项$a_n e((n - k)\alpha)$之和，其中$|n - k| \le \frac N2$。

对每个点$\alpha_r$把@lem:anls-gallagher用于$f = T^2$，其中区间$I_r$是以$\alpha_r$为中心、长度为$\delta$的区间：
$$ |S(\alpha_r)|^2 \le \frac1\delta \int_{I_r} |T|^2 \, d\alpha + \int_{I_r} |T \, T'| \, d\alpha . $$
由@eq:anls-spaced，模1意义下这些区间中任意两个至多在端点处相交。对于$R = 1$，这个区间的长度至多为1。由于$T$的周期为1，对$r$求和至多为
$$ \frac1\delta \int_0^1 |T|^2 \, d\alpha + \int_0^1 |T \, T'| \, d\alpha . $$
由@eq:anls-parseval，第一个积分是$\sum |a_n|^2$。导数$T'$的系数为$2\pi i (n - k) a_n$，所以$\int_0^1 |T'|^2 \, d\alpha \le (\pi N)^2 \sum |a_n|^2$。柯西-施瓦茨不等式由和的极限得到，对连续函数的积分成立。它把第二个积分界为$\pi N \sum |a_n|^2$。
:::

若不进行$k$的平移，该界限将依赖于$M$。对于32个分数和$N = 100$，我们得到$100\pi + 90 = 404.2$而非3200。下一节消除了因子$\pi$。

## 一个矩阵及其转置

记$c_{rn} = e(n\alpha_r)$。@eq:anls-ls的左边是对矩阵$(c_{rn})$的各行求和。我们可以交换行和列。

::: lemma lem:anls-duality (对偶性)
设$(c_{rn})$为一个复矩阵，有$R$行和$N$列，且设$\Delta \ge 0$。下列两个命题等价。

1. 对于所有复数 $a_1, \dots, a_N$，我们有 $\sum_r \big| \sum_n c_{rn} a_n \big|^2 \le \Delta \sum_n |a_n|^2$。
2. 对于所有复数 $b_1, \dots, b_R$，我们有 $\sum_n \big| \sum_r c_{rn} b_r \big|^2 \le \Delta \sum_r |b_r|^2$。
:::

::: proof
假设1，并设$b_1, \dots, b_R$已知。令$a_n = \overline{\sum_r c_{rn} b_r}$，并设$E = \sum_n |a_n|^2$为2的左边部分。则
$$ E = \sum_n a_n \sum_r c_{rn} b_r = \sum_r b_r \sum_n c_{rn} a_n \le \Big(\sum_r |b_r|^2\Big)^{1/2} \Big(\sum_r \Big|\sum_n c_{rn} a_n\Big|^2\Big)^{1/2} $$
这里用到柯西-施瓦茨不等式。由1，最后一个因子至多为$(\Delta E)^{1/2}$。所以$E^2 \le \Delta E \sum_r |b_r|^2$；若$E > 0$，则除以$E$后可得2。对于$E = 0$，命题2成立。另一个方向是对转置矩阵作相同的论证。
:::

在对偶形式中，任意数都属于点$\alpha_r$，而对$n$的求和没有系数。这是一个等比级数，我们可以计算它。

::: check chk:anls-points
1. 哪一个$\delta$最适合点$0.1, 0.35, 0.9$？
2. 在证明@prop:anls-weak时，我们在哪里用到了$T$的周期为 1 这一性质？
:::
