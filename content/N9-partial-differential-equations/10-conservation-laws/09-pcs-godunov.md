---
title: Godunov 格式
---

如何计算一般凸通量问题带有激波的解？我们将直线分成区间$C_j = [jh, (j + 1)h]$，长度为$h$，并将时间分成步长$\tau$。设$U_j^k$为$u(\cdot, k\tau)$在$C_j$上的平均值的近似。我们从$g$的精确平均值出发。单元上的守恒@eq:pcs-balance说明了平均值如何变化：变化量等于流过两端的通量。因此格式应具有形式
$$ U_j^{k+1} = U_j^k - \frac\tau h \Big( F(U_j^k, U_{j+1}^k) - F(U_{j-1}^k, U_j^k) \Big) $$ {#eq:pcs-conservative}
其中函数$F(a, b)$取值分别为$a$和$b$的两个单元之间那一点上的通量，其中$F(a, a) = f(a)$。这样的格式称为[守恒格式]{.idx}。一个单元流出的东西会进入下一个单元。

这给出了激波的正确速度。假设对所有$U_j^k = u_-$，在远处左侧有$j$，在远处右侧有$U_j^k = u_+$。我们在很长一段单元上对@eq:pcs-conservative求和。所有内部通量相互抵消，而量$h\sum_j U_j$一步恰好增加$\tau(f(u_-) - f(u_+))$。速度为$s$的尖锐前沿使该量变化$\tau s(u_- - u_+)$。因此，平均而言，计算出的前沿对每个$h$都具有速度@eq:pcs-speed。

从形式$u_t + uu_x = 0$出发的格式行不通。对$u \ge 0$，@sec:pfo-upwind中的迎风思想提示
$$ U_j^{k+1} = U_j^k - \frac\tau h U_j^k \big( U_j^k - U_{j-1}^k \big) . $$ {#eq:pcs-wrong-scheme}
取$x < 0$上的数据$1$，$x > 0$上的数据$0$。在$U_j^k = 0$处，新值为$0$；所有值都为$1$的地方不变。因此对任意$h$和$\tau$，跳跃都不移动。对数据$1.2$和$0.4$，前沿会移动，但对$\tau = \frac h2$，它的速度是$0.692$而不是$0.8$，更小的单元也无济于事。@fig:pcs-godunov展示了这一点。

::: figure fig:pcs-godunov {fig=n9-pcs-godunov width=0.95}
Burgers 方程的两种格式，在时间$t = 2$时取$h = \frac{1}{20}$和$\tau = \frac h2$。实线是精确的激波，实心点是 Godunov 格式计算的结果，空心点是@eq:pcs-wrong-scheme计算的结果。(a) 数据$x < 0$上为$1$，$x > 0$上为$0$。(b) 数据$1.2$和$0.4$。
:::

## 来自黎曼问题的通量

我们该取哪个$F$？Godunov 的想法是：在很短的时间 [@godunov1959] 内精确求解。在每个单元上取$U_j^k$的函数，在两单元之间的每一点处都有一个黎曼问题。其解只依赖于$\frac xt$，因此该点处的值不随时间变化，通量也不变。**Godunov 格式**就是@eq:pcs-conservative，其中
$$ F(a, b) = f(w) , \qquad w = \text{the value at } x = 0 \text{ of the solution with } u_- = a , \; u_+ = b . $$ {#eq:pcs-godunov-flux}
设$f$严格凸且$f'(u_*) = 0$，故$u_*$是最小点。当$a > b$时，若$f(a) > f(b)$激波向右移动，若$f(a) < f(b)$向左移动，因此$f(w)$是$f(a)$和$f(b)$中较大者。当$a < b$时，若$u_* \le a$、$a \le u_* \le b$或$b \le u_*$，则值$w$分别为$a$、$u_*$或$b$。在所有情形下
$$ F(a, b) = \max\Big( f(\max(a, u_*)) , \; f(\min(b, u_*)) \Big) . $$ {#eq:pcs-godunov-formula}
如果$f' > 0$处处成立，则$F(a, b) = f(a)$；如果$f' < 0$处处成立，则$F(a, b) = f(b)$。这些是情形$u_* = -\infty$和$u_* = \infty$，下面的证明包含了它们。

::: algorithm alg:pcs-godunov (Godunov 格式的一步)
1. 输入：值$U_j$、比值$\frac\tau h$，以及函数$f$及其最小点$u_*$
2. 对每两个单元之间的点，由@eq:pcs-godunov-formula计算通量$F(U_j, U_{j+1})$
3. 将每个$U_j$替换为$U_j - \frac\tau h (F(U_j, U_{j+1}) - F(U_{j-1}, U_j))$，右边用旧值。
:::

```go file=examples/N9/conservation/conservation.go region=step
func (c Convex) Flux(a, b float64) float64 {
    return math.Max(c.F(math.Max(a, c.Low)), c.F(math.Min(b, c.Low)))
}

func (c Convex) Step(u []float64, mu float64) []float64 {
    n := len(u)
    v := make([]float64, n)
    left := c.Flux(u[0], u[0])
    for j := range v {
        right := c.Flux(u[j], u[min(j+1, n-1)])
        v[j] = u[j] - mu*(right-left)
        left = right
    }
    return v
}
```

::: proposition prop:pcs-godunov (Godunov 格式的性质) {lean="none: needs the monotonicity of the Godunov flux with the CFL condition and a total variation bound, a long computation not done here"}
设$f$严格凸，对所有$j$有$|U_j^0| \le B$，设$M$为数@eq:pcs-speed-bound，并设$\frac\tau h M \le 1$。

1. 该格式是单调的：若$V_j^0$是另一组数据，对所有$j$满足$|V_j^0| \le B$和$U_j^0 \le V_j^0$，则对所有$j$和$k$有$U_j^k \le V_j^k$。特别地，所有值都保持在$\inf_j U_j^0$和$\sup_j U_j^0$之间。
2. 总变差$\sum_j |U_{j+1}^k - U_j^k|$不会随$k$增长。
:::

::: proof
设 $\mu = \frac\tau h$。只需考虑一步。

第一部分。由于$f$在$[u_*, \infty)$上递增、在$(-\infty, u_*]$上递减，公式@eq:pcs-godunov-formula表明$F(a, b)$关于$a$不减、关于$b$不增。因此当$a$或$c$增大时，新值$b - \mu(F(b, c) - F(a, b))$不减。令$b$在$u_*$的一侧从$b_1$增到$b_2$。若$b_1 \ge u_*$，则$F(a, b)$不变，$F(b, c)$至多增加$M(b_2 - b_1)$。若$b_2 \le u_*$，则$F(b, c)$不变，$F(a, b)$至多减少$M(b_2 - b_1)$。两种情况下新值都不减，因为$\mu M \le 1$。若$b$越过$u_*$，就用这两步。这证明了第一个结论。常数值在一步中不变，与常数$\inf U_j^0$和$\sup U_j^0$比较即得第二个结论。

第二部分：对于$a \ne b$，设$p(a, b) = \frac{f(a) - F(a, b)}{b - a}$和$q(a, b) = \frac{f(b) - F(a, b)}{b - a}$，且$p = q = 0$对$a = b$成立。由于$F(a, a) = f(a)$和$F(b, b) = f(b)$，第一部分给出$p, q \ge 0$。我们有$p + q \le M$：若$F(a, b)$是$f(a)$$f(b)$之一，则$p + q = \frac{|f(b) - f(a)|}{|b - a|}$；否则$a < u_* < b$和$F(a, b) = f(u_*)$，然后$(b - a)(p + q) = (f(a) - f(u_*)) + (f(b) - f(u_*)) \le M(b - a)$。

设$d_j = U_{j+1} - U_j$、$p_j = p(U_j, U_{j+1})$和$q_j = q(U_j, U_{j+1})$。我们在两个通量之间插入$f(U_j)$，新的值为$U_j + \mu p_jd_j - \mu q_{j-1}d_{j-1}$。新的差值是
$$ d_j' = \big( 1 - \mu(p_j + q_j) \big) d_j + \mu p_{j+1}d_{j+1} + \mu q_{j-1}d_{j-1} . $$
所有系数都$\ge 0$。取绝对值并对$j$求和。在总和中，$|d_j|$的系数为$1 - \mu(p_j + q_j) + \mu p_j + \mu q_j = 1$。所以$\sum |d_j'| \le \sum |d_j|$。
:::

条件$\frac\tau h M \le 1$即第 2 章的条件，只是用最大速度$M$代替了$b$。一步内波最多跨越一个单元。

该格式还使距离$h\sum_j |U_j - V_j|$收缩，如同@thm:pcs-kruzkov（@exr:pcs-l1-scheme）中的解。对$[0, 1]$上的数据$1$，程序在时间$t = 4$时把激波放在$2\sqrt2$的两个单元以内。平均误差的衰减比$h$稍慢（@exr:pcs-order）。此类格式的收敛性证明见[@leveque2002]。

戈杜诺夫为气体方程建立了他的格式，即密度、动量和能量的守恒律系统。其中也存在激波和稀疏波，但没有解的比较，理论也不同。这是N22的内容。

::: check chk:pcs-godunov
1. 对Burgers方程使用Godunov格式，取$\frac\tau h = \frac12$和值$\dots, 1, 1, 0, 0, \dots$，计算一步。
2. $F(-1, 1)$代表$f(u) = \frac12 u^2$的什么？$F(1, -1)$呢？
3. @prop:pcs-godunov中哪一部分排除了@fig:pfo-upwind所示中心格式的摆动？
:::
