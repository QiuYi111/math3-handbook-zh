---
title: Runge-Lenz 向量
---

在开普勒问题中，轨道的最近点保持固定。指向该点的矢量是一个新的守恒量，它能直接给出轨道而无需积分 [@goldsteinpoolesafko2002, 第3章]。

## 向量及其不变性

::: definition def:nwtn-runge-lenz (Runge-Lenz 向量)
对于角动量$\mathbf{M} = m\,\mathbf{x} \times \mathbf{x}'$的开普勒问题的运动，其**Runge-Lenz 向量**是
$$ \mathbf{A} = \mathbf{x}' \times \mathbf{M} - k \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert} . $$
它也称为 Laplace-Runge-Lenz 向量；除以$k$后，称为离心率向量。
:::

::: lean def:nwtn-runge-lenz
:::

::: theorem thm:nwtn-runge-lenz (Runge-Lenz 向量是常向量)
在开普勒问题的每一条运动中：

1. 向量$\mathbf{A}$是常向量；
2. $\mathbf{A} \cdot \mathbf{M} = 0$，因此对于$\mathbf{M} \ne \mathbf{0}$，向量$\mathbf{A}$位于轨道平面内。
:::

::: proof
第1部分是@exr:nwtn-runge-lenz。第2部分：$(\mathbf{x}' \times \mathbf{M}) \cdot \mathbf{M} = 0$由@prop:cross-orthogonal得到，而$\mathbf{x} \cdot \mathbf{M} = m\,\mathbf{x} \cdot (\mathbf{x} \times \mathbf{x}') = 0$以同样的理由成立。
:::

::: lean thm:nwtn-runge-lenz
:::

::: corollary cor:nwtn-orbit-from-a (由 Runge-Lenz 向量求轨道)
设 $M > 0$，且设 $p$ 和 $e$ 如 @eq:nwtn-p-e 所述。则：

1. 沿运动，$\mathbf{A} \cdot \mathbf{x} = M^2/m - k\lvert\mathbf{x}\rvert$；
2. $\lvert \mathbf{A} \rvert = k e$;
3. 若$e > 0$（即离心率非零），则$\mathbf{A}$从中心指向轨道最近点；以从$\mathbf{A}$量起的角$\theta$计，轨道为$r = p/(1 + e\cos\theta)$。
:::

::: proof
1. 由@prop:triple-product，$(\mathbf{x}' \times \mathbf{M}) \cdot \mathbf{x} = \mathbf{M} \cdot (\mathbf{x} \times \mathbf{x}') = \mathbf{M} \cdot \mathbf{M}/m$。亦有$\mathbf{x} \cdot \mathbf{x}/\lvert\mathbf{x}\rvert = \lvert\mathbf{x}\rvert$。

2 和 3。如果 $\mathbf{A} = \mathbf{0}$，第一部分给出圆 $r = p$，且 $e = 0$由 @thm:nwtn-kepler-orbit得到。如果 $\mathbf{A} \ne \mathbf{0}$，令 $\theta$为从 $\mathbf{A}$到 $\mathbf{x}$在轨道平面内的角度。第一部分说明 $\lvert\mathbf{A}\rvert r\cos\theta = M^2/m - kr$，所以
$$ r = \frac{p}{1 + (\lvert\mathbf{A}\rvert/k)\cos\theta} . $$
由@thm:nwtn-kepler-orbit也得$r = p/(1 + e\cos(\theta - \theta_0))$。所以在某个角度区间上$e\cos(\theta - \theta_0) = (\lvert\mathbf{A}\rvert/k)\cos\theta$。两个一次三角多项式若在一个区间上相等，就处处相等，因此$e = \lvert\mathbf{A}\rvert/k$；又因$e > 0$，有$\theta_0 = 0$。于是$r$在$\theta = 0$处最小，方向为$\mathbf{A}$。
:::

::: lean cor:nwtn-orbit-from-a
:::

所以 $\lvert\mathbf{A}\rvert^2 = k^2 + 2EM^2/m$ 由 @eq:nwtn-p-e 得出，七个常数 $E$、$\mathbf{M}$、$\mathbf{A}$ 不是独立的。

::: example ex:nwtn-orbit-from-a (两行写出运行轨道)
对于运行轨道，$\mathbf{x}_0' \times \mathbf{M} = (0, 1.2, 0) \times (0, 0, 1.2) = (1.44, 0, 0)$，所以$\mathbf{A} = (0.44, 0, 0)$。则@cor:nwtn-orbit-from-a的第一部分为$0.44\,r\cos\theta = 1.44 - r$，即$r = 1.44/(1 + 0.44\cos\theta)$，其最近点在正$x$轴上。
:::

@fig:nwtn-runge-lenz在运行轨道上的八个时刻画出$\mathbf{A}$。

::: figure fig:nwtn-runge-lenz {fig=c8-nwtn-runge-lenz width=0.8}
运行轨道上的 Runge-Lenz 向量，在每个等时间间隔从动点引出（用撇号表示）。它始终为$(0.44, 0)$，指向最近点。在某一点，两个项$\mathbf{x}' \times \mathbf{M}$和$-\mathbf{x}/\lvert\mathbf{x}\rvert$以灰色画出。程序检查在整个龙格-库塔运行中$\mathbf{A}$保持常值，误差在$10^{-8}$以内。
:::

## 由一个状态确定轨道元素

Go 软件包`kepler`把引力场写成每单位质量的$-\mathrm{gm}\,\mathbf{x}/\lvert\mathbf{x}\rvert^3$，因此$k = \mathrm{gm} \cdot m$。

::: algorithm alg:nwtn-orbit-elements (由状态确定轨道元素)
1. 输入：常数$\mathrm{gm} > 0$和$m > 0$，位置$\mathbf{x}$和速度$\mathbf{v}$，满足$\mathbf{x} \times \mathbf{v} \ne \mathbf{0}$
2. 设定$r = \lvert\mathbf{x}\rvert$、$k = \mathrm{gm} \cdot m$和$E = \frac12 m\lvert\mathbf{v}\rvert^2 - k/r$
3. 设定$\mathbf{M} = m\,\mathbf{x} \times \mathbf{v}$和$\mathbf{A} = \mathbf{v} \times \mathbf{M} - k\,\mathbf{x}/r$
4. 设定$p = \lvert\mathbf{M}\rvert^2/(mk)$、$e = \lvert\mathbf{A}\rvert/k$和$r_{\min} = p/(1 + e)$
5. 如果 $E < 0$：
6. $\quad$设$a = -k/(2E)$，$T = 2\pi\sqrt{a^3/\mathrm{gm}}$和$r_{\max} = p/(1 - e)$
7. 返回 $E$、$\mathbf{M}$、$\mathbf{A}$、$p$、$e$、$r_{\min}$，以及对于 $E < 0$ 也返回 $a$、$T$ 和 $r_{\max}$。
:::

步骤遵循@thm:nwtn-kepler-orbit、@cor:nwtn-orbit-from-a和@prop:nwtn-third-law。第4步使用$\lvert\mathbf{A}\rvert/k$，因为在$e = 0$附近，@eq:nwtn-p-e中的平方根会丢失有效数字。这些`OrbitElements`行完成了第2至第6步。

```go file=examples/C8/kepler/kepler.go region=elements
r := x.Norm()
var el Elements
el.E = m*v.Dot(v)/2 - gm*m/r
el.M = x.Cross(v).Scale(m)
el.A = v.Cross(el.M).Add(x.Scale(-gm * m / r))
el.P = el.M.Dot(el.M) / (gm * m * m)
el.Ecc = el.A.Norm() / (gm * m)
el.RMin = el.P / (1 + el.Ecc)
if el.E < 0 {
    el.Axis = -gm * m / (2 * el.E)
    el.Period = 2 * math.Pi * math.Sqrt(el.Axis*el.Axis*el.Axis/gm)
    el.RMax = el.P / (1 - el.Ecc)
}
```

在运行轨道上，程序返回$E = -0.28$、$e = 0.44$、$a = 1.785714$、$T = 14.993321$、$r_{\min} = 1$和$r_{\max} = 2.571429$。该软件包还包含@alg:foe-rk4的龙格-库塔步，@exr:nwtn-compute使用了它。

## 伯特兰定理

在一般的中心场中，设一个有界轨道有两个转向点$r_{\min} < r_{\max}$，如@sec:nwtn-central所示。那么$r$在两点之间来回摆动，每次摆动角度增加$\Phi$。只有当$\Phi$是$2\pi$的有理倍数时，轨道才会闭合。在@fig:nwtn-rosette的场中，由@exr:nwtn-rosette得到$\Phi = 2\pi\sqrt{72/67}$，它是$2\pi$的无理倍数，因此轨道永不闭合。

::: figure fig:nwtn-rosette {fig=c8-nwtn-rosette width=1.0}
（a）单位质量在$U = -1/r - 0.05/r^2$中从$(1, 0)$出发，以速度$(0, 1.2)$运动，直到时间$70$。其轨道在圆周$r = 1$与$r = 67/33$之间来回绕行，每绕一圈最近点偏转$0.230229$，如@exr:nwtn-rosette所示。（b）从相同初始条件出发的开普勒轨道，周期结束后闭合。
:::

只有两个场能使每个有界轨道（$\mathbf{M} \ne \mathbf{0}$）闭合：开普勒场和弹簧场$U = ar^2$，后者的轨道是以原点为中心的椭圆。伯特兰证明了不存在其他这样的场@bertrand1873。

::: theorem thm:nwtn-bertrand (伯特兰定理) {lean="none: the book states the theorem without a proof, and Mathlib does not have it"}
设$U$是定义在$r > 0$上的光滑函数，并假设势能为$U$的中心场有满足$\mathbf{M} \ne \mathbf{0}$的有界轨道。如果所有这些轨道都闭合，那么除一个相加常数外，有$U = ar^2$且$a > 0$，或$U = -k/r$且$k > 0$。
:::

这是**贝特朗定理**，此处不加证明。@exr:nwtn-bertrand按照[@arnold1989, §8]的提示进行。

::: pitfall pit:nwtn-a-other-fields (该向量只对 1/r 势特殊。)
向量$\mathbf{A}$只在势函数为$-k/r$时是常量。在@fig:nwtn-rosette的场中，它随最近点一起旋转，每转一圈转过$0.230229$。
:::

::: check chk:nwtn-runge-lenz
1. 对单位质量，取$k = 1$，位置为$(1, 0, 0)$，速度为$(0, 1, 0)$，计算$\mathbf{A}$。轨道是什么？
2. 取$m = k = 1$，初始位置$(1, 0, 0)$，速度$(0, 1.6, 0)$，计算$\mathbf{A}$，并读出$e$。
3. 在$m = 1$时的场$U = r^2$中，是否存在使$\mathbf{x}' \times \mathbf{M} - k\mathbf{x}/\lvert\mathbf{x}\rvert$为常数的$k$？
:::
