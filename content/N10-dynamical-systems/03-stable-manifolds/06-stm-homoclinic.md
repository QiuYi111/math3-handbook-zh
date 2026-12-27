---
title: 同宿点
---

鞍点的稳定流形和不稳定流形是不变的，而且它们可以相交。在平面流中，它们只能沿整条轨道相交，所以要么沿一条闭轨道重合，要么不相交。对映射而言，它们可以只在一点相交，而且必定在无穷多个点相交。庞加莱于1889年修订其关于三体问题的论文[@poincare1890]时发现了这一点；由此产生的图形就是同宿缠结。

## 同宿点与异宿点

::: definition def:stm-homoclinic-point (同宿点与异宿点)
设$p$和$q$是微分同胚$f$的双曲不动点。$W^u(p) \cap W^s(p)$中满足$x \ne p$的点称为$p$的**同宿点**。$W^u(p) \cap W^s(q)$中满足$p \ne q$的点称为从$p$到$q$的**异宿点**。同样的术语也用于周期点（把$f^k$换成$f$），以及流的平衡点和周期轨道。
:::

同宿点的轨道在时间正、负两个方向上都趋近于$p$；异宿点的轨道离开$p$，到达$q$。这两种轨道都是不变的，所以如果$x$是同宿点，那么每个$f^k(x)$也都是同宿点。

::: definition def:stm-transverse (横截相交)
$\mathbb{R}^n$的两个$C^1$子流形$M$和$N$在$x \in M \cap N$处横截相交，如果它们的切空间张成$\mathbb{R}^n$：$T_x M + T_x N = \mathbb{R}^n$。同宿点$x$是*横截的*，如果$W^u(p)$和$W^s(p)$在$x$处横截相交。这样的点是这两个流形的**横截相交**。
:::

在平面上，两条曲线横截相交，是指它们在$x$处的切线方向不同，因此两条曲线以一定角度相交。横截相交在小扰动下会保留：由隐函数定理，只要两条曲线分别$C^1$接近$M$和$N$，它们仍在$x$附近相交。而相切点可能消失。

对单摆$\theta'' + \sin\theta = 0$，从鞍点$(-\pi, 0)$到鞍点$(\pi, 0)$的分界线（这两点在圆柱面上是同一点）是流的一条同宿轨道。沿这条轨道，$W^u$和$W^s$重合，所以分界线上的点是时间$2\pi$映射的同宿点，但它们不是横截的。一个小的周期性力可以把分界线劈开，这时庞加莱映射的两个流形就会相交。

::: proposition prop:stm-homoclinic-accumulates (同宿点的聚积)
设$x$是平面上的一个$C^1$微分同胚$f$的鞍点$p$的横截同宿点。那么对每个$k \in \mathbb{Z}$，$f^k(x)$都是横截同宿点；这些点两两不同；并且当$k \to \infty$时和当$k \to -\infty$时，都有$f^k(x) \to p$。特别地，$p$的每个邻域都包含无穷多个横截同宿点。
:::

::: proof
集合$W^s(p)$和$W^u(p)$都是不变的，所以$f^k(x)$同时属于这两个集合。在$f^k(x)$附近，映射$f^k$把经过$x$的两条曲线映成经过$f^k(x)$的两条曲线，并用可逆矩阵$Df^k(x)$把它们的切线映为切线；该矩阵把两条不同的直线映为两条不同的直线。所以$f^k(x)$是横截的。若$f^j(x) = f^k(x)$且$j < k$，则$x$是周期点，其轨道是有限点集，其中的点趋向于$p$，因此$x = p$，而同宿点不具备这个性质。两个极限成立，是因为$x \in W^s(p)$和$x \in W^u(p)$。
:::

这个命题对两个流形的形状有一个推论。设$J$是$W^u(p)$经过$x$的一段短弧。像$f^k(J)$是$W^u(p)$上经过点$f^k(x)$的弧，这些点沿$W^s_{\mathrm{loc}}(p)$趋近于$p$。每条$f^k(J)$都以一定角度穿过$W^s_{\mathrm{loc}}(p)$，并沿不稳定方向被拉伸。*lambda 引理*说明了这一点：弧$f^k(J)$中包含一些弧，它们在$C^1$意义下收敛到局部不稳定流形 [@palis1982]。因此，$W^u(p)$会返回并聚积到自身上。在相邻两次相交之间，它进行的来回越来越长，反复折叠穿过$W^s(p)$；$W^s(p)$也以同样方式在$W^u(p)$上来回折叠。两条曲线合在一起的图形称为**同宿缠结**（@fig:stm-homoclinic，@fig:stm-tangle）。第9章将说明，在横截同宿点附近，$f$的某次迭代具有马蹄形，因此存在行为像抛硬币一样随机的轨道。

::: figure fig:stm-homoclinic {fig=n10-stm-homoclinic width=1.0}
受迫摆$\theta'' + \sin\theta = 0.2 \cos t$从$t = 0$到$t = 2\pi$的庞加莱映射，位于上分界线附近。鞍点位于$\theta_s \approx 3.04$，靠近倒立位置$\theta = \pi$，并在$\theta_s - 2\pi$处再次出现，这是圆柱面上的同一点。不稳定流形的一支（斜体）从左侧离开鞍点，稳定流形的一支（灰色）从右侧到达鞍点。它们在两个同宿点处横截相交：$x$（空心圆）和另一个同宿点（小点）。鞍点的乘子约为$531$和$1/531$，所以$f(x)$和$f^{-1}(x)$已经落在鞍点的$0.06$范围内。较晚的点$f^k(x)$沿稳定流形进入鞍点，较早的点沿不稳定流形进入鞍点。
:::

## 梅尔尼科夫方法

流形是否相交，可以在扰动大小的一阶项上判定。设
$$ x' = f(x) + \varepsilon \, g(x, t) $$ {#eq:stm-forced}
为平面上的一个系统，其中$f$是哈密顿的，$f = (\partial_y H, -\partial_x H)$；$g$的周期为$T$，周期变量为$t$。设在$\varepsilon = 0$时，该系统有一个双曲鞍点$p_0$和一条同宿轨道$q_0(t)$，当$t \to \pm\infty$时，它趋于$p_0$。由隐函数定理，对小的$\varepsilon$，从$t = 0$到$t = T$的时间$T$映射$P_\varepsilon$在$p_0$附近有一个鞍点$p_\varepsilon$。记$a \wedge b = a_1 b_2 - a_2 b_1$。

::: theorem thm:stm-melnikov (梅尔尼科夫定理)
**Melnikov 函数**
$$ M(t_0) = \int_{-\infty}^{\infty} f\big( q_0(t) \big) \wedge g\big( q_0(t), t + t_0 \big) \, dt $$ {#eq:stm-melnikov}
的周期为$T$。若$M$有一个简单零点，即$M(t_0) = 0 \ne M'(t_0)$，则对所有足够小的$\varepsilon \ne 0$，$P_\varepsilon$的$p_\varepsilon$的稳定流形和不稳定流形都在轨环$q_0$附近横截相交。若$M$没有零点，则它们在轨环附近不相交。
:::

我们不证明这个定理；见 [@guckenheimer1983, 第4.5节] 和 Melnikov 的论文 [@melnikov1963]。其思路是：在$q_0(-t_0)$附近，两个流形之间的距离（沿法向$f^\perp$测量）是$\varepsilon M(t_0) / \lVert f(q_0(0)) \rVert + O(\varepsilon^2)$。由于$f \wedge g = \nabla H \cdot g$，被积函数是力改变能量$H$的速率，而积分是沿未扰动轨环的能量总变化。$M$的简单零点是距离变号的点，所以两条曲线相交。

::: example ex:stm-duffing (受迫杜芬方程)
方程$x'' = x - x^3 + \varepsilon(\gamma \cos\omega t - \delta x')$是系统@eq:stm-forced，其中$f(x, y) = (y, \, x - x^3)$、$H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$，且$g = (0, \gamma\cos\omega t - \delta y)$。鞍点是$0$，$q_0(t) = (\sqrt2 \operatorname{sech} t, \, -\sqrt2 \operatorname{sech} t \tanh t)$是一条同宿轨道。这里$f \wedge g = y(\gamma\cos\omega t - \delta y)$，因此在$y_0(t) = -\sqrt2 \operatorname{sech} t \tanh t$下
$$ M(t_0) = \gamma \int y_0(t) \cos\omega(t + t_0) \, dt - \delta \int y_0(t)^2 \, dt . $$
第二个积分是$2 \int \operatorname{sech}^2 t \tanh^2 t \, dt = \frac43$。在第一个积分中，$y_0$是奇函数，所以余弦项中只留下$-\sin\omega t \sin\omega t_0$这一项，并且由留数法得$\int \operatorname{sech} t \tanh t \sin\omega t \, dt = \pi\omega \operatorname{sech}(\pi\omega/2)$。因此
$$ M(t_0) = -\frac43 \delta + \sqrt2 \, \pi \gamma \omega \operatorname{sech}\frac{\pi\omega}{2} \, \sin\omega t_0 . $$ {#eq:stm-duffing-melnikov}
它有简单零点，当且仅当
$$ \frac{\gamma}{\delta} > \frac{4 \cosh(\pi\omega/2)}{3\sqrt2 \, \pi\omega} , $$ {#eq:stm-duffing-threshold}
当$\omega = 1$时，即为$\gamma/\delta > 0.7530$。在这个阈值之上，受迫的阻尼杜芬振子存在同宿缠结（@fig:stm-melnikov）。
:::

::: figure fig:stm-melnikov {fig=n10-stm-melnikov width=0.75}
受迫杜芬方程的梅尔尼科夫函数@eq:stm-duffing-melnikov（$\omega = 1$，$\delta = 0.25$），画出一个周期内的图像。对$\gamma = 0.3$（斜体），它高于阈值$\gamma = 0.188$，有两个简单零点（点）。对$\gamma = 0.15$（黑色），它低于阈值，没有零点。空心圆是用@alg:stm-melnikov计算出的值。
:::

该积分也可以沿同宿轨道数值计算，当$q_0$无解析表达式时，这是唯一的方法。

::: algorithm alg:stm-melnikov (梅尔尼科夫积分)
1. 输入：向量场$f$，扰动力$g$，同宿轨道$q_0$，相位$t_0$，截断时间$T_c$，以及每侧的辛普森分段数$n$
2. 设$w(t) = f(q_0(t)) \wedge g(q_0(t), t + t_0)$和$h = T_c / n$
3. 返回辛普森和$\frac h3 \big( w(-T_c) + 4 w(-T_c + h) + 2 w(-T_c + 2h) + \cdots + w(T_c) \big)$；$M$的零点通过在相位网格上用二分法在变号点之间查找。
:::

```go file=examples/N10/manifold/manifold.go region=melnikov
wedge := func(t float64) float64 {
    z := q(t)
    a, b := f(z), g(z, t+t0)
    return a[0]*b[1] - a[1]*b[0]
}
h := T / float64(n)
s := wedge(-T) + wedge(T)
for i := 1; i < 2*n; i++ {
    w := 2.0
    if i%2 == 1 {
        w = 4
    }
    s += w * wedge(-T+float64(i)*h)
}
return s * h / 3
```

被积函数沿闭合路径衰减如 $e^{-|t|}$，因为 $q_0(t)$以特征值速率趋近于鞍点，所以 $T_c = 40$使截断误差可忽略。借助 $n = 4000$，该软件将 @eq:stm-duffing-melnikov匹配至 $10^{-10}$，并找出零点 $t_0 = \arcsin s$ 和 $\pi - \arcsin s$，其中包含 $s = 0.6275$ 用于 $\gamma = 0.3$。对于受迫摆系统 @fig:stm-homoclinic，@exr:stm-pendulum-melnikov表明 $M$在任意非零驱动力下均有单零点，因此其分隔线始终分裂为纠缠结构（@fig:stm-tangle）。

::: figure fig:stm-tangle {fig=n10-stm-tangle width=1.0}
受迫摆@fig:stm-homoclinic的同宿缠结，画在圆柱面的一圈$\theta_s - 2\pi \le \theta \le \theta_s$上。图中画出了鞍点（点）的不稳定流形（斜体）和稳定流形（灰色）的较长线段，两条分界线都画了。每条分界线都有超过$40$次相交。每次相交都是一个同宿点；相邻两次相交之间的瓣片在接近鞍点时被拉伸和折叠。
:::

::: check chk:stm-homoclinic
1. 为什么平面流中鞍点的稳定流形和不稳定流形不能横截相交？
2. 证明$\int \operatorname{sech}^2 t \tanh^2 t \, dt = \frac23$在$\mathbb{R}$上成立，可作代换$u = \tanh t$。
3. 当$\omega = 2$时，@eq:stm-duffing-threshold要求比值$\gamma/\delta$是多少？
:::
