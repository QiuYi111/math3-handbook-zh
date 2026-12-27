---
title: 两个固定中心
---

平面上的一个点受到两个固定中心的吸引。它的角动量不守恒，但问题仍可通过积分求解。正确的坐标是椭圆和双曲线，其焦点为这两个中心@arnold1989，§47；@jacobi1866，第29讲。

## 椭圆坐标

::: definition def:hjac-elliptic-coordinates (椭圆坐标)
设 $c > 0$。平面内一点的**椭圆坐标** $(\xi, \eta)$，以 $\xi > 0$ 和 $\eta$ 模 $2\pi$ 给出。
$$ x = c\cosh\xi\cos\eta , \qquad y = c\sinh\xi\sin\eta . $$ {#eq:hjac-elliptic}
:::

::: lean def:hjac-elliptic-coordinates
:::

曲线$\xi = \text{const}$是焦点为$(\pm c, 0)$的椭圆，曲线$\eta = \text{const}$是具有相同焦点的双曲线的弧。设$r_1$和$r_2$分别为$(-c, 0)$到焦点的距离和$(c, 0)$到焦点的距离。则
$$ r_1 = c(\cosh\xi + \cos\eta) , \qquad r_2 = c(\cosh\xi - \cos\eta) , $$ {#eq:hjac-elliptic-distances}
经平方验证可知。公式@eq:hjac-elliptic将$\xi > 0$一一映射到不含两中心连线段的平面上。在$\xi = 0$处失效：$\eta$与$-\eta$对应于线段上的同一点。

## 分离变量

设质量为 $1$，设中心 $(-c, 0)$ 和 $(c, 0)$ 的强度为 $k_1, k_2 > 0$。

::: proposition prop:hjac-two-centers (两个固定中心)
设 $H = \frac12(p_x^2 + p_y^2) - k_1/r_1 - k_2/r_2$。

1. 在椭圆坐标系中，远离两中心之间的线段处，
$$ H = \frac{p_\xi^2 + p_\eta^2 - 2c(k_1 + k_2)\cosh\xi + 2c(k_1 - k_2)\cos\eta}{2c^2(\cosh^2\xi - \cos^2\eta)} . $$ {#eq:hjac-two-centers-h}
2. 哈密顿-雅可比方程可分离。参数取$E$和$F$时，动量为
$$ \tfrac12p_\xi^2 = Ec^2\cosh^2\xi + c(k_1 + k_2)\cosh\xi - F , \qquad \tfrac12p_\eta^2 = F - c(k_1 - k_2)\cos\eta - Ec^2\cos^2\eta . $$ {#eq:hjac-two-centers-momenta}
3. 参数$F$是函数的值。
$$ F = \tfrac12\bigl( (xp_y - yp_x)^2 + c^2p_x^2 \bigr) + cx\Bigl( \frac{k_1}{r_1} - \frac{k_2}{r_2} \Bigr) , $$ {#eq:hjac-two-centers-f}
这在每一条不击中中心的运动过程中都是常量。
:::

::: lean prop:hjac-two-centers
:::

你将在@exr:hjac-two-centers中利用@prop:hjac-separation的第2种情形来证明这一点。公式@eq:hjac-two-centers-f在线段内部（远离端点处）也是光滑的。因此，当点穿过该线段时，$F$保持不变。

## 运动的区域

@eq:hjac-two-centers-momenta中两式的右端都必须至少为$0$。因此，共焦椭圆和共焦双曲线围出了运动区域。设$E < 0$。第一个右端是关�于$\cosh\xi$的二次多项式，其首项系数为$Ec^2 < 0$。所以$\cosh\xi$保持有界，任何运动都不会趋于无穷。

::: example ex:hjac-two-centers (两个轨道)
设$c = 1$、$k_1 = 0.2$、$k_2 = 1$。@fig:hjac-two-centers展示了两条运动轨迹。

（a）从$(2, 0)$出发，速度为$(0.4, 0.8)$。则$E = -2/3$、$F = -0.506667$。由@eq:hjac-two-centers-momenta得$\cosh\xi \le 2.152996$、$\cos\eta \ge 0.458301$。因此，物体始终在一个椭圆内部，并位于双曲线一支的一侧。

（b）从$(2.2, 0)$出发，速度为$(0, 1.1)$。则$E = -0.290833$、$F = 1.232367$。$\eta$的右端始终为正，且$1.926074 \le \cosh\xi \le 2.2$。物体在两条共焦椭圆之间绕两个中心运动。

沿龙格-库塔解，直到$t = 20$和$t = 40$为止，$E$和$F$的计算值保持不变，误差不超过$10^{-8}$。
:::

::: figure fig:hjac-two-centers {fig=c8-hjac-two-centers width=1.0}
围绕中心$(\pm1, 0)$的两条运动轨迹，强度分别为$0.2$和$1$。（a）运动保持在椭圆内部，并位于双曲线（均为虚线）右侧。（b）运动保持在两条共焦椭圆（虚线）之间。
:::

## 抛物坐标

若一个焦点趋于无穷远，椭圆和双曲线就变成抛物线。坐标为
$$ x = \tfrac12(\sigma^2 - \tau^2) , \qquad y = \sigma\tau , \qquad r = \tfrac12(\sigma^2 + \tau^2) . $$ {#eq:hjac-parabolic}
在其中，均匀场中的开普勒问题$U = -k/r + bx$可分离变量（@exr:hjac-parabolic）。@fig:hjac-parabolic展示了一条轨道。场使椭圆每一圈都发生变化，但物体始终在两个以焦点$0$为焦点的抛物线之内。

::: figure fig:hjac-parabolic {fig=c8-hjac-parabolic width=0.6}
一个单位质量，具有$k = 1$和$b = 0.03$，从$(1, 0)$出发，速度为$(0.2, 1.05)$，运动至$t = 25$。细实线为抛物线$\sigma = \text{const}$和$\tau = \text{const}$。虚线$\sigma = 1.444627$和$\tau = 1.770447$界定了运动区域。
:::

::: check chk:hjac-two-centers
1. 求$F$：对于静止在$(0, y)$、且$k_1 = k_2$的点，以及沿着$x$轴以$x > c$运动的点。
2. 对于$k_1 = k_2 = 0$，@eq:hjac-two-centers-h和@eq:hjac-two-centers-f是什么？
3. 在@ex:hjac-two-centers(b)中，为什么物体不能穿过两中心之间的线段？
:::
