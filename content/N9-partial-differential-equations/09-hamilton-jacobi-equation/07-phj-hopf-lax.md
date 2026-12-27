---
title: 霍普夫-拉克斯公式
---

从时刻$0$的点$y$到时刻$t$的点$x$，速度恒定的路径，其速度为$q = \frac{x - y}{t}$。沿这条路径，函数值从$g(y)$开始，以速率$L(q)$增长。火会选取最优路径，所以我们对$y$取最小值。

在本节中，$H$是凸且超线性的，$L$是它的拉格朗日函数@eq:phj-lagrangian，$g$是利普希茨连续的，常数为$K$。**霍普夫-拉克斯公式**是
$$ u(x, t) = \min_{y \in \mathbb{R}^n} \Big\{ tL\Big( \frac{x - y}{t} \Big) + g(y) \Big\} \quad (t > 0) , \qquad u(x, 0) = g(x) . $$ {#eq:phj-hopf-lax}

::: theorem thm:phj-hopf-lax (霍普夫-拉克斯公式) {lean="none: Mathlib has no Hopf-Lax formula and no Legendre transform"}
设$H \colon \mathbb{R}^n \to \mathbb{R}$为凸且超线性，设$g$为利普希茨连续，利普希茨常数为$K$，且$u$由@eq:phj-hopf-lax定义。

1. 存在一个仅依赖于$H$和$K$的数$R$，使得最小值存在，且每一个最小值点$y$都满足$|x - y| \le Rt$。
2. 对于$0 \le s < t$和$x \in \mathbb{R}^n$
$$ u(x, t) = \min_{y \in \mathbb{R}^n} \Big\{ (t - s)L\Big( \frac{x - y}{t - s} \Big) + u(y, s) \Big\} . $$ {#eq:phj-steps}
3. 对于$x, x' \in \mathbb{R}^n$和$s, t \ge 0$，我们有$|u(x, t) - u(x', t)| \le K|x - x'|$和$|u(x, t) - u(x, s)| \le C|t - s|$，并满足$C = \max\big( |L(0)|, \max_{|p| \le K} |H(p)| \big)$。
4. 若$u$在$(x, t)$处可导且$t > 0$，则$u_t + H(\nabla u) = 0$在此点成立。
:::

第二部分是时间步长的性质：我们可以在时间$s$停止，将$u(\cdot, s)$作为新的数据继续进行。由第一部分可知，$(x, t)$处的值仅依赖于锥底上的数据，如@fig:phj-cone所示。

::: figure fig:phj-cone {fig=n9-phj-cone width=0.7}
$n = 1$时的霍普夫-拉克斯公式，其中 $H(p) = \frac12 p^2$、$K = 1$，所以 $R = 2$。这里 $g(y) = |y - 1|$、$x = 0$、$t = 1$、$s = \frac25$，最优点为 $y = 1$。$(x, t)$处的值，是从底面 $|x - y| \le Rt$ 上各点 $y$ 出发的直线路径的最小值。粗线路径是最优路径。它与时刻 $s$ 相交的地方，也是从数据 $u(\cdot, s)$ 出发的最优路径。
:::

::: proof
第一部分：设$q = \frac{x - y}{t}$。由于$g(y) \ge g(x) - Kt|q|$，$y$对应的值至少为$g(x) + t(L(q) - K|q|)$。$y = x$对应的值是$g(x) + tL(0)$。由于$L$是超线性的（@prop:phj-duality），存在一个$R$，使得当$|q| > R$时，$L(q) - K|q| > L(0)$成立。所以只需考虑球$|x - y| \le Rt$。$L$作为$\mathbb{R}^n$上的凸函数是连续的，因此在这个球上取得最小值。

第二部分：对于$s = 0$，这就是定义。设$s > 0$。先取任意点$y$，再设$w$是$u(y, s)$的最小点。由于
$$ \frac{x - w}{t} = \Big( 1 - \frac st \Big) \frac{x - y}{t - s} + \frac st \cdot \frac{y - w}{s} $$
而$L$是凸的，所以$tL\big( \frac{x - w}{t} \big) \le (t - s)L\big( \frac{x - y}{t - s} \big) + sL\big( \frac{y - w}{s} \big)$。两边加上$g(w)$，得到
$$ u(x, t) \le (t - s)L\Big( \frac{x - y}{t - s} \Big) + u(y, s) . $$ {#eq:phj-below}
现在设$w$是$u(x, t)$的最小点，设$q = \frac{x - w}{t}$，并在路径上取点$y = w + sq$。则$\frac{x - y}{t - s} = \frac{y - w}{s} = q$。因此@eq:phj-below的右边至多为$(t - s)L(q) + sL(q) + g(w) = u(x, t)$。故最小值存在且取等。

第三部分：设$t > 0$，设$y$是$u(x', t)$的最小点。我们把整条路径平移$x - x'$，也就是用$y + x - x'$代替$u(x, t)$。于是$u(x, t) \le tL\big( \frac{x' - y}{t} \big) + g(y + x - x') \le u(x', t) + K|x - x'|$。交换$x$和$x'$，得到第一个上界。

设 $0 \le s < t$。在@eq:phj-steps中取$y = x$，得$u(x, t) \le u(x, s) + (t - s)L(0)$。另一个方向则是在@eq:phj-steps中取$u(y, s) \ge u(x, s) - K|x - y|$。由此得到$u(x, t) \ge u(x, s) + (t - s) \min_q (L(q) - K|q|)$。这里$K|q| = \max_{|p| \le K} p \cdot q$，所以由@eq:phj-young得$L(q) - K|q| \ge -\max_{|p| \le K} H(p)$。两个界合起来给出常数$C$。

第四部分：设$q \in \mathbb{R}^n$和$h > 0$。对时间$t$和$t + h$应用@eq:phj-below，得$u(x + hq, t + h) \le hL(q) + u(x, t)$。两边除以$h$，再令$h \to 0$。由于$u$在$(x, t)$处可微，
$$ u_t + q \cdot \nabla u \le L(q) \qquad \text{for all } q . $$
由@prop:phj-duality，$q \cdot \nabla u - L(q)$在$q$上的最大值是$H(\nabla u)$。所以$u_t + H(\nabla u) \le 0$。

现在设$w$是$u(x, t)$的最小点，并令$q = \frac{x - w}{t}$。我们沿路径往回走。对于$0 < h < t$，点$x - hq$满足$\frac{(x - hq) - w}{t - h} = q$，所以$u(x - hq, t - h) \le (t - h)L(q) + g(w) = u(x, t) - hL(q)$。两边再除以$h$，并令$h \to 0$，得到$u_t + q \cdot \nabla u \ge L(q)$。由@eq:phj-young，$H(\nabla u) \ge q \cdot \nabla u - L(q) \ge -u_t$。所以$u_t + H(\nabla u) \ge 0$。
:::

::: example ex:phj-abs (再谈两个角点)
设$n = 1$和$H(p) = \frac12 p^2$，所以$L(q) = \frac12 q^2$和$u(x, t) = \min_y \big\{ \frac{(x - y)^2}{2t} + g(y) \big\}$。

对于$g(y) = |y|$，括号内的函数关于$y$是凸的。当$x > t$时，它的导数$\frac{y - x}{t} + 1$在$y = x - t > 0$处为$0$，对应的函数值是$\frac t2 + x - t = x - \frac t2$。$x < -t$的情形由对称性同理可得。当$|x| \le t$时，最小值在角点$y = 0$处取得，值为$\frac{x^2}{2t}$。这就是@eq:phj-ramp。

对于$g(y) = -|y| = \min(y, -y)$，我们可以逐个取数据$y$和$-y$的最小值。它们分别是$x - \frac t2$和$-x - \frac t2$，较小的一个是$-|x| - \frac t2$。这就是@eq:phj-corner。在$x = 0$处有两个极小点，分别是$y = t$和$y = -t$。
:::

## 几乎每一个点

有多少点处$u$是可微的？答案是Rademacher定理[@rademacher1919]。

::: proposition prop:phj-rademacher (拉德马赫定理)
设$f \colon \mathbb{R}^m \to \mathbb{R}$满足利普希茨条件，则$f$在$\mathbb{R}^m$的几乎每一个点上可导。
:::

::: proof
设$K$为利普希茨常数。

第一步：一个方向。固定一个单位向量$v$。所有使$D_vf(x) = \lim_{h \to 0} \frac{f(x + hv) - f(x)}{h}$不存在的$x$构成的集合是一个博雷尔集，因为$f$是连续的，而有理数$h$足以计算上极限和下极限。在方向$v$的每条直线上，$f$是关于一个变量的利普希茨函数。因此它是绝对连续的，并且几乎处处可导（@thm:ldiff-ftc）。经过旋转（@prop:cvar-rotation）后，托内利定理（@thm:fub-tonelli）表明该集合的测度为$0$。特别地，$\nabla f = (f_{x_1}, \dots, f_{x_m})$几乎处处存在，其各分量的绝对值不超过$K$。

步骤2：线性性。我们证明$D_vf = v \cdot \nabla f$几乎处处成立。设$\varphi$是具有紧支集的光滑函数。变量替换得到
$$ \int \frac{f(x + hv) - f(x)}{h} \varphi(x) \, dx = -\int f(x) \frac{\varphi(x) - \varphi(x - hv)}{h} \, dx . $$
当$h \to 0$时，被积函数几乎处处收敛。对于$|h| \le 1$，它们在某个固定的有界集外为零，并且在该集合上有界。由控制收敛定理（@thm:mct-dominated）可知$\int D_vf \, \varphi = -\int f \, v \cdot \nabla \varphi$。右边关于$v$是线性的。我们对单位向量$e_i$使用相同的公式，得到
$$ \int D_vf \, \varphi \, dx = -\sum_i v_i \int f \varphi_{x_i} \, dx = \int v \cdot \nabla f \, \varphi \, dx . $$
所以$w = D_vf - v \cdot \nabla f$有界，且$\int w\varphi = 0$对每一个这样的$\varphi$成立。当$\varphi$是围绕$x$的光滑化函数时，这表示$w * \varphi_\varepsilon = 0$。由于$w$在局部可积，故$w * \varphi_\varepsilon \to w$几乎处处成立（@prop:ldiff-approximate-identity），因此$w = 0$几乎处处成立。

第三步：同时考虑所有方向。设$v_1, v_2, \dots$是单位球面上的稠密序列。对几乎每一个$x$，梯度存在，且$D_{v_k}f(x) = v_k \cdot \nabla f(x)$对所有$k$成立。我们证明$f$在这样的$x$处可微。令$Q(v, h) = \frac1h (f(x + hv) - f(x)) - v \cdot \nabla f(x)$。则$|Q(v, h) - Q(v', h)| \le (K + |\nabla f(x)|)|v - v'|$。令$\varepsilon > 0$。由于球面是紧的，$v_k$中有有限多个满足：每个单位向量$v$都与其中一个的距离小于$\varepsilon$。对这有限多个$k$，当$0 < |h| < \delta$时，有$|Q(v_k, h)| < \varepsilon$。因此，对所有单位向量$v$和$0 < |h| < \delta$，有$|Q(v, h)| \le (1 + K + |\nabla f(x)|)\varepsilon$。这就是在$x$处的可微性。
:::

::: lean prop:phj-rademacher
:::

我们通过$u(x, -t) = u(x, t)$将@thm:phj-hopf-lax中的函数$u$延拓到$t < 0$。由第3部分可知，它在$\mathbb{R}^{n+1}$上是利普希茨连续的。因此，$u$在$\mathbb{R}^n \times (0, \infty)$的几乎每一个点处可导，且该式在这些点处成立。

::: check chk:phj-hopf-lax
1. 设$H(p) = \frac12 |p|^2$。证明在定理的第1部分中，$R = 2K$是允许的。
2. 对一般的$H$，计算$g(x) = b \cdot x$时的$u$，并与用特征线法求得的解比较。
:::
