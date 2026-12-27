---
title: 相空间中的例子
---

现在用变量$(q, p)$来读前面几章的系统。每个例子都用同样的步骤：求$p$，解出速度，写出$H$，再找不含$H$的坐标。

## 摆

由@ex:hmec-pendulum可知，圆柱$T^*S^1$上$H$的等值线就是轨道，因为这些等值线的维数为$1$。只有含鞍点的等值线上，同一个连通分支内才会有一条以上的轨道。在例子的单位中，鞍点$q = \pi$处有$H = 1$、$p = 0$。分界线为$\frac12p^2 = 1 + \cos q = 2\cos^2(q/2)$，即$p = \pm2\cos(q/2)$。其内部面积为
$$ \int_{-\pi}^{\pi}4\cos\frac q2\,dq = 8\Bigl[ \sin\frac q2 \Bigr]_{-\pi}^{\pi} = 16 , $$ {#eq:hmec-sixteen}
以$m\ell^2\nu$为单位。所以质量为$m$、长度为$\ell$的摆，其分界线内的面积为$16m\ell^2\nu$，这是一个作用量。其中任一状态区域，无论形状如何变化，都永远不可能再占据其中更大的一块。

## 中心场与开普勒问题

对于平面内质量为$m$、势能为$U(r)$的质点，@ex:hmec-polar-momentum和@eq:hmec-natural给出
$$ H = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} + U(r) . $$ {#eq:hmec-central}
角度$\theta$不出现，所以$p_\theta$是常数。对$p_\theta$的每个值$M$，对$(r, p_r)$构成一个单自由度系统，其哈密顿函数为$p_r^2/(2m) + U_M(r)$，其中
$$ U_M(r) = \frac{M^2}{2mr^2} + U(r) $$
是@prop:nwtn-effective-potential的有效势能。在$H$中可以把常数$M$代入$p_\theta$。若把$\theta' = M/(mr^2)$代入$L$，这一项就会得到错误的符号，正如@pit:hmec-express所解释的。

::: example ex:hmec-kepler (开普勒问题)
在空间中，$Q = \mathbb{R}^3$若不含$0$，且常数$k > 0$满足
$$ H(x, p) = \frac{\lvert p\rvert^2}{2m} - \frac{k}{\lvert x\rvert} . $$ {#eq:hmec-kepler}
哈密顿方程是 $x' = p/m$ 和 $p' = -kx/\lvert x\rvert^3$。在运动的平面内，极坐标形式为
$$ H = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} - \frac kr , \qquad r' = \frac{p_r}{m} , \quad \theta' = \frac{p_\theta}{mr^2} , \quad p_r' = \frac{p_\theta^2}{mr^3} - \frac{k}{r^2} , \quad p_\theta' = 0 . $$
第1章中的那条运行轨道有$m = k = 1$。它从距离$1$处出发，以与径向垂直的速度$1.2$运动。所以$p_r = 0$、$p_\theta = 1.2$，并且
$$ H = \frac{1.44}{2} - 1 = -0.28 . $$
当距离再次达到最大距离$p_r = 0$时，$0.72/r^2 - 1/r = -0.28$。解为$r = 1$和$r = 18/7 = 2.571429$，与第1章相同。

集合$\{H < E\}$无界，即使$E < 0$也是如此：在$x = 0$附近，它包含任意大的动量。所以@cor:hmec-recurrence-energy在这里什么都不说明。满足$E < 0$和$p_\theta \ne 0$的运动仍然会回来，因为它们都是周期的。
:::

## 磁场中的电荷

::: proposition prop:hmec-magnetic (电荷的哈密顿函数)
设一个质量为$m$、电荷为$e$的质点在势为$\phi$和$\mathbf{A}$的场中运动，场的势取自@eq:lagm-potentials，可能依赖于$t$。

1. @prop:lagm-lorentz的拉格朗日量是超正则的，且$p = m\mathbf{v} + e\mathbf{A}$，并且
    $$ H(t, x, p) = \frac{\lvert p - e\mathbf{A}(t, x)\rvert^2}{2m} + e\phi(t, x) . $$ {#eq:hmec-magnetic}
2. 设$\chi(t, x)$光滑。势$\mathbf{A} + \nabla\chi$和$\phi - \partial\chi/\partial t$给出相同的场。对每个$t$，映射$(x, p) \mapsto (x, p + e\nabla\chi)$保持$\omega$，并把第一种势的运动变成第二种势的运动。
:::

::: proof
1. 拉格朗日量为$L = \frac12m\lvert\mathbf{v}\rvert^2 + e\mathbf{A} \cdot \mathbf{v} - e\phi$。所以$p = m\mathbf{v} + e\mathbf{A}$，它在每个$t$处有光滑的逆$\mathbf{v} = (p - e\mathbf{A})/m$。于是$H = p \cdot \mathbf{v} - L = m\lvert\mathbf{v}\rvert^2 + e\mathbf{A} \cdot \mathbf{v} - L = \frac12m\lvert\mathbf{v}\rvert^2 + e\phi$，而它@eq:hmec-magnetic。
2. 这些场相同，因为$\nabla \times \nabla\chi = 0$和$-\nabla(-\partial\chi/\partial t) - \partial(\nabla\chi)/\partial t = 0$。$\omega$的拉回是
    $$ \sum_i dx^i \wedge \Bigl( dp_i + e\sum_j\frac{\partial^2\chi}{\partial x^i\partial x^j}\,dx^j \Bigr) = \omega , $$
    因为二阶导数关于$i$和$j$对称，并且乘积$dx^i \wedge dx^j$变号。由@prop:lagm-lorentz可知，运动$x(t)$是某个方程的解，这个方程只含场。所以两个拉格朗日量有相同的运动$x(t)$。在其中一个运动中，动量为$m\mathbf{v} + e\mathbf{A}$和$m\mathbf{v} + e\mathbf{A} + e\nabla\chi$。
:::

::: lean prop:hmec-magnetic
:::

所以$m\mathbf{v}$可以测量，而典范动量$p$依赖于$\mathbf{A}$的选择。磁场不做功，@eq:hmec-magnetic说明了这一点：$H$是动能加$e\phi$。

::: example ex:hmec-magnetic (一条运动的三条曲线)
设$e = m = 1$，场为沿第三轴方向的恒定场$1$，并设$\mathbf{A} = \frac12(-y, x, 0)$如@ex:lagm-magnetic所示。满足$x = 1 + \cos t$、且$y = -\sin t$的电荷在以$(1, 0)$为圆心、半径为$1$的圆上顺时针运动。它的速度是$m\mathbf{v} = (y, 1 - x)$，在以$0$为圆心的单位圆上运动。它的典范动量是$p = \frac12(y, 2 - x)$，在以$(0, \frac12)$为圆心、半径为$\frac12$的圆上运动。取$\chi = \frac12xy$时，新势是$(0, x, 0)$，新的典范动量是$(y, 1)$。它在一线段上来回运动。@fig:hmec-magnetic画出了这些曲线。这里$\lvert p\rvert$不是常数，但$\lvert p - e\mathbf{A}\rvert = 1$是常数。
:::

::: figure fig:hmec-magnetic {fig=c8-hmec-magnetic panels=2 width=1.0}
指向读者的恒定磁场中的电荷。（a）$x$和$y$平面内的轨道。（b）在同一个动量平面内，$m\mathbf{v}$的曲线和典范动量$p$的曲线。$p$的曲线依赖于势：对$\mathbf{A} = \frac12(-y, x)$是那个小圆，对$\mathbf{A} = (0, x)$是虚线段。各点对应同一时刻。
:::

## 球面单摆

质量为$m$的质点位于半径为$\ell$的球面上，它距最低点的角为$\theta$，绕竖直轴的角为$\varphi$，当$T = \frac12m\ell^2(\theta'^2 + \sin^2\theta\,\varphi'^2)$时（@ex:lagm-spherical-pendulum）。所以$p_\theta = m\ell^2\theta'$，$p_\varphi = m\ell^2\sin^2\theta\,\varphi'$。
$$ H = \frac{p_\theta^2}{2m\ell^2} + \frac{p_\varphi^2}{2m\ell^2\sin^2\theta} - m\ell^2\nu^2\cos\theta , $$ {#eq:hmec-spherical}
其中$\ell\nu^2$是重力加速度。角度$\varphi$没有出现，所以$p_\varphi$是常数。它是关于竖直轴的角动量。当$p_\varphi \ne 0$时，运动不会到达两极，因为$H$的第二项沿运动有界。两极也是$S^2$的点，和其他点一样。只是坐标卡$(\theta, \varphi)$在那里失效。相空间$T^*S^2$的维数是$4$，它的区域$\{H < E\}$有界。所以，在这样的区域的每个开集中，都有状态会返回，这由@thm:hmec-poincare-recurrence的论证和$T^*S^2$的体积得出。

本卷第八章研究像$p_\theta$和$p_\varphi$这样保持不变的函数；第十章把闭合轨道内部区域的面积用作坐标。

::: check chk:hmec-examples
1. 一个质量为$1$kg、长度为$1$m 的单摆，$\nu = 3.13$/s。求分界曲线内部的面积，并写出单位。
2. 对空间中质量为$m$的自由质点，用球坐标$r$、$\theta$、$\varphi$写出$H$，其中$\theta$从第三轴量起。
3. 证明：在@ex:hmec-magnetic中取$\mathbf{A} = (0, x, 0)$时，动量$p_y$是常数。这说明轨道的什么情况？
:::
