---
title: 曲线的指标
---

$1/(z - a)$沿闭合曲线的积分是$2\pi i$乘以一个整数。这个整数表示曲线绕$a$转了多少圈，它就是N2第12章中的环绕数。在复分析中，它被称为指标。

## 定义

::: definition def:cint-index (闭合曲线的指标)
设$\gamma$为一条闭合的分段光滑曲线，设$a \in \mathbb{C} \setminus \gamma^*$。闭合曲线$\gamma$关于点$a$的**指标**定义为
$$ n(\gamma, a) = \frac{1}{2\pi i} \oint_\gamma \frac{dz}{z - a} . $$ {#eq:cint-index}
:::

::: lean def:cint-index
:::

由@prop:cint-circle-powers可知，$n(C(a, r), a) = 1$。对整数$k$，曲线$a + r e^{ikt}$在区间$[0, 2\pi]$上的指标关于$a$为$k$。反向曲线的指标相反，而两条闭合曲线连接后的指标等于两者指标之和，这由@prop:cint-reparametrization可知。

沿曲线记$z - a = X + iY$。则$\frac{dz}{z - a} = \frac{X \, dX + Y \, dY}{X^2 + Y^2} + i \, \frac{X \, dY - Y \, dX}{X^2 + Y^2}$。实部是$\log |z - a|$的梯度，因此由@thm:gradient-theorem，它沿闭合曲线的积分为$0$。虚部是N2中以$a$为心的角场（@def:angle-field）。因此
$$ n(\gamma, a) = w(\gamma, a) , $$ {#eq:cint-index-winding}
其中$w$是@def:winding-number的环绕数，且索引为整数（由@thm:winding-integer可知）。以下证明不需要N2。

## 三个性质

::: theorem thm:cint-index-integer (索引的性质) {lean="none: Mathlib has no winding number of a closed curve in the plane"}
设$\gamma$是一条闭合的分段光滑曲线。

1. 对每个$a \notin \gamma^*$，指标$n(\gamma, a)$是一个整数。
2. 函数$a \mapsto n(\gamma, a)$在开集$\mathbb{C} \setminus \gamma^*$的每个连通分支上为常数。
3. 它在$\mathbb{C} \setminus \gamma^*$的无界连通分支上是$0$。
:::

::: proof
第一部分：设$\gamma \colon [\alpha, \beta] \to \mathbb{C}$，并设
$$ h(t) = \int_\alpha^t \frac{\gamma'(s)}{\gamma(s) - a} \, ds , \qquad \varphi(t) = e^{-h(t)} \big( \gamma(t) - a \big) . $$
函数$h$是连续的，并且在每一段光滑部分上满足$h' = \gamma'/(\gamma - a)$。于是
$$ \varphi'(t) = e^{-h(t)} \big( -h'(t) (\gamma(t) - a) + \gamma'(t) \big) = 0 . $$
所以$\varphi$在每一段上是常数；又由于它连续，它在$[\alpha, \beta]$上也是常数。于是$e^{-h(\beta)} (\gamma(\beta) - a) = \gamma(\alpha) - a$。因为$\gamma(\beta) = \gamma(\alpha) \ne a$，可得$e^{h(\beta)} = 1$。由@thm:cps-exp-periodic，$h(\beta) \in 2\pi i \mathbb{Z}$，因此$h(\beta) = 2\pi i \, n(\gamma, a)$。

第二部分：集合$V = \mathbb{C} \setminus \gamma^*$是开集，因为$\gamma^*$是紧集。设$a \in V$，并设$\delta$为点$a$到$\gamma^*$的距离，该距离为正。当$|b - a| < \delta/2$且$z \in \gamma^*$时，有$|z - b| > \delta/2$，并且
$$ \Big| \frac{1}{z - b} - \frac{1}{z - a} \Big| = \frac{|b - a|}{|z - b| \, |z - a|} \le \frac{2 |b - a|}{\delta^2} . $$
由长度估计，$|n(\gamma, b) - n(\gamma, a)| \le \frac{L(\gamma)}{2\pi} \cdot \frac{2|b - a|}{\delta^2}$。因此指标是$V$上的连续函数，且取整数值。$V$的一个连通分支$E$是连通的（@thm:mcon-components）。若指标在$E$上取两个不同值，它就会取两者之间的某个非整数值（@cor:mcon-ivt）。所以它在$E$上为常数。

第三部分：设$\gamma^* \subseteq D(0, R)$。集合$\{ |a| > R \}$是连通的，并且包含在$V$中，所以它属于一个连通分支，即无界分支。其他每个分支都位于$D(0, R)$中。当$|a| > R$时，在$\gamma^*$上有$|z - a| \ge |a| - R$，并且
$$ |n(\gamma, a)| \le \frac{L(\gamma)}{2\pi (|a| - R)} \to 0 \qquad (|a| \to \infty) . $$
在一个连通分支上保持不变且趋于$0$的整数是$0$。
:::

在证明中，除常数$\log(\gamma(\alpha) - a)$外，函数$h$是$\gamma(t) - a$沿曲线连续变化的对数。其虚部是角度的一种连续选取，总变化量为$2\pi$乘以指标。@fig:cint-index展示了一条曲线及其补集各连通分支的指标。

::: figure fig:cint-index {fig=n5-cint-index width=0.5}
曲线$\gamma(t) = e^{2it} + 0.8 \, e^{it}$，$0 \le t \le 2\pi$，绕$0$转两圈。它的补集有三个连通分支。在包含$0$的小内环上指标为$2$，在两环之间的区域上为$1$，在无界分支上为$0$。阴影越深，指标越大。
:::

::: example ex:cint-index-circle (圆的指标)
对于圆$C(c, r)$，开圆盘$D(c, r)$是补集中的一个连通子集，并且包含$c$。因此当$|a - c| < r$时，$n(C(c, r), a) = n(C(c, r), c) = 1$。集合$|a - c| > r$是无界分支，其中指标为$0$。所以对圆内每个$a$，都有$\oint_{C(c, r)} \frac{dz}{z - a} = 2\pi i$，不只是对圆心。
:::

对于简单闭合曲线，若尔当曲线定理（@thm:jordan-curve）指出，其补集恰有两个连通分支。此时外部指标为$0$，内部为$1$或$-1$；本卷不需要用到这一事实。对于我们例子中的曲线，可以直接从图中读出指标。从$a$出发画一条射线，使它只与曲线相交于有限个点，并且不沿切线方向。从$a$看，曲线从右向左穿过射线时记为$+1$，其余记为$-1$。这些数的总和就是指标。

## 多边形的指标

对于不经过$a$的闭合多边形$[v_0, v_1, \dots, v_{m-1}, v_0]$，其索引可以无需积分来计算。在边段$[v_j, v_{j+1}]$上，$z - a$的角度变化绝对值小于$\pi$。因此，该变化即为主辐角。
$$ \theta_j = \operatorname{Arg} \frac{v_{j+1} - a}{v_j - a} \in (-\pi, \pi) . $$
指标是$\frac{1}{2\pi} \sum_j \theta_j$，它是一个整数。

::: algorithm alg:cint-index (用转角求多边形指标)
1. 已知一个闭合多边形的顶点$v_0, \dots, v_{m-1}$和一个点$a$
2. 令$s = 0$
3. 对$j = 0, 1, \dots, m - 1$，其中$v_m = v_0$
4. | 若$a$位于$[v_j, v_{j+1}]$上，则报错停止
5. | 将$\operatorname{Arg} \big( (v_{j+1} - a)/(v_j - a) \big)$加到$s$上
6. 返回最接近$s / 2\pi$的整数
:::

循环中用`cmplx.Phase`计算辐角主值。

```go file=examples/N5/contour/contour.go region=index
total := 0.0
for j := 0; j < n; j++ {
    p, q := v[j]-a, v[(j+1)%n]-a
    if onSegment(p, q) {
        return 0, ErrOnCurve
    }
    total += cmplx.Phase(q / p)
}
return int(math.Round(total / (2 * math.Pi))), nil
```

最后的取整消除了求和中的舍入误差。一条曲线可以用经过其许多点的多边形代替。如果这个多边形与曲线的距离处处小于$a$，则由@exr:cint-close-curves，两者的指标相同。对于@fig:cint-index中的曲线，一个有$400$个顶点的多边形在点$0$、$1.2$和$3$处的指标分别为$2$、$1$和$0$。

::: check chk:cint-index
1. 求$n(\gamma, 0)$，其中$\gamma(t) = 2e^{-3it}$，$0 \le t \le 2\pi$。
2. 设$\gamma = C(0, 1)$。不借助参数化，计算$\oint_\gamma \frac{dz}{z - \frac12}$和$\oint_\gamma \frac{dz}{z - 2}$。
3. 对于正方形多边形$[1, i, -1, -i, 1]$和$a = 0$，列出@alg:cint-index的四个角$\theta_j$。
:::
