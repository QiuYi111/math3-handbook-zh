---
title: 绳子的两端
---

## 反射法

半直线 $x \ge 0$ 上的弦在 $x = 0$ 处有一个固定端。当$x \ge ct$时，达朗贝尔公式使用$[x - ct, x + ct] \subseteq [0, \infty)$上的数据给出解。当$x < ct$时，它要用到负半轴上$g$和$h$的值，而那里没有弦。我们利用对称性延拓数据，使端点保持静止。若$\varphi$是$\mathbb{R}$上的函数且满足$\varphi(-x) = -\varphi(x)$，则它是奇函数，而奇函数的解关于$x$也是奇函数。所以它在$x = 0$处取值为$0$。

::: proposition prop:pwv-reflection (固定端) {lean="none: needs the uniqueness of the solution of the wave equation with fixed ends, which Mathlib does not have"}
设 $c > 0$。

1. 设 $g$ 属于 $C^2$ 类，$h$ 属于 $C^1$ 类，且在 $[0, \infty)$ 上。考虑问题
$$ u_{tt} = c^2 u_{xx} \ (x > 0, \, t > 0), \quad u(x, 0) = g(x), \quad u_t(x, 0) = h(x), \quad u(0, t) = 0 $$ {#eq:pwv-half-line}
在$[0, \infty) \times [0, \infty)$上存在属于$C^2$类的解，当且仅当
$$ g(0) = 0 , \qquad h(0) = 0 , \qquad g''(0) = 0 . $$ {#eq:pwv-corner}
则这样的解恰有一个。当$x \ge ct$时，它由@eq:pwv-dalembert给出；当$0 \le x \le ct$时，由下式给出
$$ u(x, t) = \frac{g(ct + x) - g(ct - x)}{2} + \frac{1}{2c} \int_{ct - x}^{ct + x} h(y) \, dy . $$ {#eq:pwv-reflected}
2. 设$L > 0$，且设$g \in C^2([0, L])$和$h \in C^1([0, L])$。在$[0, L]$上考虑带有边界条件$u(0, t) = u(L, t) = 0$的同一问题，它在$[0, L] \times [0, \infty)$上存在属于$C^2$类的解，当且仅当$g$、$h$和$g''$在两端都取值为$0$。此时解唯一。它由@eq:pwv-dalembert给出，其中$g$和$h$取周期为$2L$的奇延拓。它满足$u\big( x, t + \frac{2L}{c} \big) = u(x, t)$。
:::

::: proof
*这些条件是必要的。* 设$u$是至边界处属于$C^2$类的解。由于$u(0, t) = 0$对所有$t \ge 0$成立，所以还有$u_t(0, t) = 0$和$u_{tt}(0, t) = 0$。在$t = 0$处，这给出$g(0) = 0$、$h(0) = 0$和$c^2 g''(0) = c^2 u_{xx}(0, 0) = u_{tt}(0, 0) = 0$。在$L$处同样成立。

*这些条件是充分的。* 设@eq:pwv-corner成立，$\tilde g$和$\tilde h$为奇延拓。由于$g(0) = 0$，$\tilde g$连续。它的导数是$g'$的偶延拓，该延拓在$0$处从两侧连续可导，且两侧的值都为$\pm g''(0) = 0$。二阶导数是$g''$的奇延拓，由于$g''(0) = 0$，它连续。所以$\tilde g \in C^2(\mathbb{R})$，同理$\tilde h \in C^1(\mathbb{R})$。设$u$是方程@thm:pwv-dalembert在这些数据下的解。则$-u(-x, t)$是相同数据下的解，由唯一性，它等于$u(x, t)$。因此$u(0, t) = 0$。当$0 \le x \le ct$时，有$\tilde g(x - ct) = -g(ct - x)$，而$\tilde h$在$[x - ct, ct - x]$上的积分为$0$。这等于@eq:pwv-reflected。

*唯一性。* 设$u$是$[0, \infty) \times [0, \infty)$上属于$C^2$类的解，并按$u(-x, t) = -u(x, t)$延拓。由于$u$、$u_t$、$u_{tt}$和$u_{xx} = c^{-2}u_{tt}$在$x = 0$处取值为$0$，它们的奇延拓连续。导数$u_x$和$u_{xt}$的偶延拓也连续。所以延拓后的函数在$\mathbb{R} \times [0, \infty)$上属于$C^2$类，并且是方程在数据$\tilde g$和$\tilde h$下的解。由@thm:pwv-dalembert可知，这样的函数只有一个。

*区间。* 延拓后的函数关于$0$是奇的，并且以$2L$为周期，因此关于$L$也是奇的。三个步骤相同，两端都适用。当$t$增加$\frac{2L}{c}$时，$\tilde g$的值不变。积分区间在两端各扩展一个周期，而奇函数$\tilde h$在一个周期上的积分为$0$。所以$u$不变。
:::

若条件不成立，该公式仍给出具有$g(0) = 0$的数据的广义解。缺陷从角落开始，并向弦内传播。对于$c = 1$、$g(x) = x^2$和$h = 0$，该公式给出$u = x^2 + t^2$对应于$x \ge t$，以及$u = 2xt$对应于$x \le t$。这两个函数在直线$x = t$上具有相同的值和相同的首阶导数。但$u_{xx}$在此处从$2$跃变到$0$。

在@fig:pwv-reflection处，脉冲到达固定端后，翻转返回。整条线上，这是两个波的相遇。脉冲离开半直线，其反向的镜像以相反符号进入。它们每时每刻在$x = 0$处相遇并相互抵消。

::: figure fig:pwv-reflection {fig=n9-pwv-reflection width=0.9}
脉冲$u = \big( 1 - (x + t - 4)^2 \big)_+^3$以速度$1$向左传播，并在固定端$x = 0$反射。表示$x < 0$的细虚线是镜像。
:::

如果末端可以沿轴自由滑动，则该处不受力，且$u_x(0, t) = 0$。此时应作偶延拓，脉冲以相同符号返回（@exr:pwv-free-end）。

## 被拨动的弦在八个时刻的形状

::: example ex:pwv-plucked (一根两端固定的弦)
设$L = 1$和$c = 1$。弦在$x = \frac14$处被拉到高度$1$，并从静止开始，因此$h = 0$且
$$ g(x) = 4x \ \text{ for } 0 \le x \le \tfrac14 , \qquad g(x) = \tfrac43 (1 - x) \ \text{ for } \tfrac14 \le x \le 1 . $$
则$u(x, t) = \frac12 \big( \tilde g(x + t) + \tilde g(x - t) \big)$，其中$\tilde g$是周期为$2$的奇延拓。例如，取$x = \frac12$和$t = 1$时，$\tilde g(\frac32) = -g(\frac12) = -\frac23$和$\tilde g(-\frac12) = -\frac23$。因此$u = -\frac23$。下面给出八个时刻的高度。

| $t$ | $0$ | $\frac14$ | $\frac12$ | $\frac34$ | $1$ | $\frac54$ | $\frac32$ | $\frac74$ |
|---|---|---|---|---|---|---|---|---|
| $x = \frac14$ | $1$ | $\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $\frac13$ |
| $x = \frac12$ | $\frac23$ | $\frac23$ | $0$ | $-\frac23$ | $-\frac23$ | $-\frac23$ | $0$ | $\frac23$ |
| $x = \frac34$ | $\frac13$ | $\frac13$ | $\frac13$ | $-\frac13$ | $-1$ | $-\frac13$ | $\frac13$ | $\frac13$ |

在$t = 2$处，弦恢复最初的形状。在$t = 1$处，弦的形状绕中点旋转，$u(x, 1) = -g(1 - x)$。此时折角位于$x = \frac34$，在轴下方。
:::

$g$的折角分裂为两个强度减半的折角，它们以速度$1$相互分开。两者之间，斜率是$4$和$-\frac43$的平均值，即$\frac43$。这就是@fig:pwv-opening中间的那段直线。当折角到达端点时，它会转向。

周期$\frac{2L}{c}$与弦的形状和拉力大小都无关。因此，弦只有一个音高，而形状$g$只决定音色。第七章把$u$写成驻波$\sin \frac{m\pi x}{L} \cos \frac{m\pi ct}{L}$（$m = 1, 2, \dots$）的和，并从$g$求出各驻波的强度。

::: check chk:pwv-reflection
1. 条件@eq:pwv-corner中哪一个被$g(x) = \sin x$和$h(x) = \cos x$在$[0, \infty)$上破坏？为什么不存在属于类$C^2$的解？
2. 在@ex:pwv-plucked中，求$u(\frac14, \frac18)$的值。
3. 一根长度为$L$的弦满足$g = 0$。求一个时间$t > 0$，使得对任意初速度$h$都有$u(\cdot, t) = 0$。
:::
