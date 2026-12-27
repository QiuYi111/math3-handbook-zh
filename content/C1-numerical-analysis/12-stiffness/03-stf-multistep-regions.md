---
title: 多步法的区域
---

对测试方程@eq:stf-test应用线性多步法@eq:lmm-method，就变成线性差分方程。记$f_{n + j} = \lambda y_{n + j}$，$z = h \lambda$，
$$ \sum_{j = 0}^{k} (\alpha_j - z \beta_j) \, y_{n + j} = 0 , $$ {#eq:stf-lmm-test}
其特征多项式是稳定性多项式 $\rho(\zeta) - z \sigma(\zeta)$。由 @thm:lmm-difference-equation可知，所有解有界当且仅当该多项式满足根条件；这正是 $\mathcal{S}$ 在 @def:stf-region 中的定义。对于 $z = 0$，根条件针对的是 $\rho$，因此 $0 \in \mathcal{S}$ 成立当且仅当该方法是零稳定的。本章始终假设 $\rho$ 与 $\sigma$ 没有公共根；若有公因式，只会多出一个与 $z$ 无关的根。

对于小的 $z$，稳定性多项式有一个根跟随精确解。若方法的阶为 $p$，则由 @thm:lmm-order-conditions 取 $h = z$ 和 $y = e^{t}$，可得 $\rho(e^{z}) - z \sigma(e^{z}) = O(z^{p + 1})$。零稳定的相容方法中，$\rho$ 的根 1 是单根，因此隐函数定理给出一个根 $\zeta_1(z) = e^{z} + O(z^{p + 1})$，即主根。其余 $k - 1$ 个根从 $\rho$ 的其余根出发，称为寄生根。多步法在刚性问题上失效，是因为寄生根或主根离开了单位圆盘。

## 边界轨迹

若$z$位于$\mathcal{S}$的边界上，则$\rho - z \sigma$的某个根位于单位圆上，记为$\zeta = e^{i \theta}$。则$\rho(e^{i \theta}) = z \sigma(e^{i \theta})$，且$\sigma(e^{i \theta}) \ne 0$，否则$\rho$与$\sigma$将有公共根$e^{i \theta}$。因此$z$位于闭合曲线之上。
$$ \Gamma = \Big\{ \frac{\rho(e^{i \theta})}{\sigma(e^{i \theta})} : 0 \le \theta \le 2 \pi \Big\} , $$ {#eq:stf-locus}
即该方法的 **边界轨迹**。这条曲线把平面分成若干连通区域，每个区域内圆盘中的根的个数不变。

::: proposition prop:stf-boundary-locus (边界轨迹) {lean="none: the proof needs the connected components of the complement of a curve and a count of the roots of a polynomial on each component, and it is long"}
设$G$是$\mathbb{C} \setminus \Gamma$的一个连通分支，且当$z_\infty = \alpha_k/\beta_k$成立时有$\beta_k \ne 0$。那么要么$G$中除$z_\infty$外的所有点都在$\mathcal{S}$内，要么$G$中的所有点都不在其中。因此，$\mathcal{S}$的边界包含于$\Gamma$内。
:::

::: proof
对于$z \in G$，多项式$\pi_z(\zeta) = \rho(\zeta) - z \sigma(\zeta)$在圆$\lvert \zeta \rvert = 1$上没有根，因为这样的根会使$z$位于$\Gamma$上。由辐角原理可知，$\pi_z$在开圆盘内的根的个数（计重数）为
$$ N(z) = \frac{1}{2 \pi i} \oint_{\lvert \zeta \rvert = 1} \frac{\rho'(\zeta) - z \sigma'(\zeta)}{\rho(\zeta) - z \sigma(\zeta)} \, d\zeta . $$
被积函数在 $G$ 与圆周的乘积上关于 $z$ 和 $\zeta$ 连续，所以 $N$ 在 $G$ 上连续。它取整数值，因此在连通集 $G$ 上为常数。对于 $z \ne z_\infty$，多项式 $\pi_z$ 的次数为 $k$，且因为圆上没有根，所以 $z \in \mathcal{S}$ 当且仅当 $k$ 个根全在开圆盘内，即 $N(z) = k$。这对所有这样的 $z \in G$ 都成立，或都不成立。
:::

该区域通过两步求得：先画出$\Gamma$，然后在每一块中测试一个点。程序计算轨迹上的各点。

```go file=examples/C1/stiff/stiff.go region=boundary-locus
zs := make([]complex128, n+1)
for m := range zs {
    zeta := cmplx.Exp(complex(0, 2*math.Pi*float64(m)/float64(n)))
    rho, sigma, pw := complex(0, 0), complex(0, 0), complex(1, 0)
    for j := range alpha {
        rho += complex(alpha[j], 0) * pw
        sigma += complex(beta[j], 0) * pw
        pw *= zeta
    }
    zs[m] = rho / sigma
}
return zs
```

@fig:stf-boundary-locus 展示了二阶 Adams-Bashforth 方法的步骤，其中 $\rho(\zeta) = \zeta^{2} - \zeta$ 和 $\sigma(\zeta) = \frac{1}{2} (3 \zeta - 1)$。点 $\zeta = 1$ 对应 $z = 0$，点 $\zeta = -1$ 对应 $z = 2/(-2) = -1$。轨迹是一条经过这两个点的闭曲线。在 $z = -\frac{1}{2}$ 处（曲线内部），$\pi_z(\zeta) = \zeta^{2} - \frac{1}{4} \zeta - \frac{1}{4}$ 的根为 $0.640$ 和 $-0.390$，都在单位圆盘内。因此 $\mathcal{S}$ 是曲线内部，在实轴上为 $[-1, 0]$。

::: figure fig:stf-boundary-locus {fig=c1-stf-boundary-locus width=0.95}
AB2 的边界轨迹。(a) 单位圆，以及点 $\zeta = e^{i \theta}$，其中 $\theta = k \pi/3$。(b) 这些点的像 $z = \rho(\zeta)/\sigma(\zeta)$，标注相同；曲线经过 0 和 $-1$，阴影部分为 $\mathcal{S}$。
:::

## Adams 方法与 BDF

@fig:stf-adams-regions展示了第11章中阿当斯方法的区域。显式方法的区域较小，随着阶数增加而缩小：在实轴上，AB1到AB4分别终止于$-2$、$-1$、$-\frac{6}{11}$和$-0.3$。AB3的区域甚至延伸至右半平面，直至$\operatorname{Re} z = 0.1$。隐式方法的区域更大，AM3到AM5分别终止于$-6$、$-3$和$-1.84$，但这些区域仍有限制。AM1是隐式欧拉法，AM2是梯形法，其区域包含整个左半平面，如@sec:stf-a-stability所示。因此，阶数为3或更高的阿当斯方法在刚性问题上的表现，并不优于相同计算成本的显式龙格-库塔方法。

::: figure fig:stf-adams-regions {fig=c1-stf-adams-regions width=0.95}
(a) Adams-Bashforth 方法 AB1 到 AB4 的区域，它们在实轴上分别终止于 $-2$、$-1$、$-\frac{6}{11}$ 和 $-0.3$。(b) Adams-Moulton 方法 AM3 到 AM5 的区域，它们分别终止于 $-6$、$-3$ 和 $-1.84$，最高延伸到 $3.19$、$1.90$ 和 $1.51$。两幅子图的比例尺不同。
:::

反向差分公式的表现正好相反。它们的区域是有界集合的外部，如 @fig:stf-bdf-regions 所示。对 BDF1（即隐式欧拉法），不稳定集是圆盘 $\lvert z - 1 \rvert < 1$。阶数越高，不稳定集越大。在正实轴上，BDF1 到 BDF6 分别延伸到 2、4、$6.67$、$10.67$、$17.07$ 和 $27.73$；在这些地方精确解增长，本就不要求稳定。对这六种方法，整个负实轴都在 $\mathcal{S}$ 中。对 BDF3 到 BDF6，不稳定集在虚轴附近伸入左半平面，所以区域包含负实轴附近的一个扇形，但不包含整个左半平面。@sec:stf-a-stability 给出了这些扇形的大小。

::: figure fig:stf-bdf-regions {fig=c1-stf-bdf-regions width=0.95}
BDF1 到 BDF6 的区域（阴影），每个区域都是白色不稳定集的外部；不稳定集在正实轴上分别延伸到 2、4、$6.67$、$10.67$、$17.07$ 和 $27.73$。虚线射线围成区域内最大的扇形 $\lvert \arg(-z) \rvert \le \alpha$，其中 $\alpha = 90°$、$90°$、$86.03°$、$73.35°$、$51.84°$ 和 $17.84°$。各子图的比例尺不同。
:::

::: check chk:stf-multistep-regions
1. 把梯形法的稳定性多项式写成一个多步法的稳定性多项式，并求它的根。
2. 计算 AB2 的边界轨迹上 $\theta = \pi/2$ 对应的点。
3. 为什么$z = 3$不在BDF2的区域中，而$z = 5$在呢？
:::
