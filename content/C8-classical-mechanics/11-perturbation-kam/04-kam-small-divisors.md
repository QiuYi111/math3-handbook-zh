---
title: 小除数
---

平均法在时间$1/\varepsilon$内成立。对于更长的时间，我们希望通过变量替换来消除扰动。这导出一个线性方程。其解的分母可以小到任意程度，整个理论正是基于这一事实。

## 同调方程

我们寻找一个接近恒等映射的辛坐标变换，使$H_0 + \varepsilon H_1$只依赖作用量，误差项大小为$\varepsilon^2$。由@prop:hjac-generating，可取生成函数为$\langle\varphi, J\rangle + \varepsilon S(\varphi, J)$。于是$I = J + \varepsilon\,\partial S/\partial\varphi$，且
$$ H_0(I) + \varepsilon H_1(\varphi, I) = H_0(J) + \varepsilon\Bigl( \bigl\langle\nu(J), \tfrac{\partial S}{\partial\varphi}\bigr\rangle + H_1(\varphi, J) \Bigr) + O(\varepsilon^2) . $$ {#eq:kam-first-order}
括号必须不依赖于$\varphi$。其平均值是$H_1$的平均值。对固定的$J$，记$h(\varphi) = H_1(\varphi, J)$，其傅里叶系数为$h_z$。因此条件就是同调方程
$$ \Bigl\langle\nu, \frac{\partial S}{\partial\varphi}\Bigr\rangle = -(h - h_0) . $$ {#eq:kam-homological}
两边取傅里叶系数。指标为$z \in \mathbb{Z}^n$的系数对$z \ne 0$给出$i\langle z, \nu\rangle S_z = -h_z$。

::: proposition prop:kam-homological (同调方程的解)
设$\nu \in \mathbb{R}^n$，设$h$是$T^n$上的连续函数。

1. 设$h$是三角多项式。存在$C^1$类解$S$，当且仅当对每个$z \ne 0$有$\langle z, \nu\rangle \ne 0$，其中$h_z \ne 0$。此时一个解为
$$ S(\varphi) = -\sum_{z \ne 0,\, h_z \ne 0}\frac{h_z}{i\langle z, \nu\rangle}e^{i\langle z, \varphi\rangle} . $$ {#eq:kam-homological-series}

2. 假设对所有$z \ne 0$都有$\lvert\langle z, \nu\rangle\rvert \ge \gamma\lvert z\rvert^{-\tau}$，其中$\gamma > 0$和$\tau > 0$。再假设$\lvert h_z\rvert \le M(1 + \lvert z\rvert)^{-r}$，其中$r > \tau + n + 1$。则级数@eq:kam-homological-series收敛到一个$C^1$类解，且该解在相差一个常数的意义下唯一。
:::

::: proof
*命题1.* 设$S$是$C^1$类解。分部积分得到关于$\partial S/\partial\varphi_j$的系数$iz_jS_z$。所以对$z \ne 0$有$i\langle z, \nu\rangle S_z = -h_z$，而$h_z \ne 0$要求$\langle z, \nu\rangle \ne 0$成立。若条件成立，则@eq:kam-homological-series是有限和，可逐项求导。

*命题2.* 这里$\lvert z\rvert$是$\lvert z_j\rvert$这些数中最大的。级数及其一阶导数的每一项都不超过$\lvert z\rvert\cdot\lvert h_z\rvert\cdot\lvert z\rvert^\tau/\gamma \le (M/\gamma)\lvert z\rvert^{\tau + 1 - r}$。满足$\lvert z\rvert = m$的向量$z$至多有$2n\,3^{n - 1}m^{n - 1}$个。所以对所有$z$的求和至多是$\sum_mm^{\tau + n - r}$的常数倍，而由于$\tau + n - r < -1$，该级数收敛。由@prop:nsp-m-test，级数及其导数级数一致收敛，因此$S$是$C^1$类的，且具有我们期望的导数。函数$h$的傅里叶级数绝对收敛，所以它就是该级数之和。事实上，两者之差连续，且所有傅里叶系数为$0$，因此由@thm:sw-complex它是$0$。所以$S$满足该方程。

两个解之差$u$满足$\langle\nu, \partial u/\partial\varphi\rangle = 0$。所以$u$在每条轨道$\varphi + t\nu$上为常数。由于$\nu$非共振，由@prop:larn-weyl，每条轨道稠密，所以$u$为常数。
:::

::: lean prop:kam-homological
:::

::: example ex:kam-pendulum-first (二阶近似下的转动单摆)
设$n = 1$，$H = \frac12I^2 + \varepsilon\cos\varphi$，其中$I > 0$。这是一个翻转的单摆。这里$\nu(J) = J$，所以$J\,\partial S/\partial\varphi = -\cos\varphi$，$S = -\frac1J\sin\varphi$。把$I = J - \frac\varepsilon J\cos\varphi$代入$H$：
$$ H = \frac{J^2}2 - \varepsilon\cos\varphi + \frac{\varepsilon^2\cos^2\varphi}{2J^2} + \varepsilon\cos\varphi = \frac{J^2}2 + \frac{\varepsilon^2}{2J^2}\cos^2\varphi . $$ {#eq:kam-pendulum-first}
一阶项已消去。其余各项的平均表明，在更高阶意义下$E = \frac12J^2 + \varepsilon^2/(4J^2)$成立。真实的作用量证实了这一点：它是$\sqrt{2(E - \varepsilon\cos\varphi)}$对$\varphi$的平均，即$\sqrt{2E}\,\bigl( 1 - \varepsilon^2/(16E^2) + \cdots \bigr)$。分母是$J$。这些公式对小的$J$没有用，因为那时单摆只是摆动，并不翻转。
:::

$\langle z, \nu\rangle$这些数是该问题的**小分母**。对于非共振的$\nu$，它们永不为$0$。但它们会接近$0$，下一条命题说明了它们必须接近到什么程度。

@fig:kam-divisors将一个非共振向量与一个共振向量进行比较。

::: figure fig:kam-divisors {fig=c8-kam-divisors width=0.95}
$\lvert\langle z, \nu\rangle\rvert$在$0 < \lvert z\rvert \le m$上的最小值（对数尺度），$\nu = (1, \alpha)$。(a) 对黄金数$\alpha = (\sqrt5 - 1)/2$，最小值始终在直线$0.38/m$上方。(b) 对有理数$\alpha = 3/5$，从$m = 5$开始最小值为$0$，图形到那里为止。
:::

## 丢番图频率

::: definition def:kam-diophantine (丢番图条件)
向量$\nu \in \mathbb{R}^n$满足**丢番图条件**，常数为$\gamma > 0$和$\tau > 0$，如果
$$ \lvert\langle z, \nu\rangle\rvert \ge \frac\gamma{\lvert z\rvert^\tau} \qquad \text{for all } z \in \mathbb{Z}^n , \; z \ne 0 , $$ {#eq:kam-diophantine}
其中$\lvert z\rvert = \max_j\lvert z_j\rvert$。我们还说$\nu$是丢番图的。
:::

::: lean def:kam-diophantine
:::

从这里开始，$\tau$指的就是这个指数。它不是@sec:kam-averaging中的慢时间。

::: proposition prop:kam-dirichlet (狄利克雷：小除数总是存在)
设$n \ge 2$、$\nu \in \mathbb{R}^n$，且$\lvert\nu\rvert_1 = \lvert\nu_1\rvert + \cdots + \lvert\nu_n\rvert$。对每个整数$N \ge 1$，存在$z \in \mathbb{Z}^n$，满足$0 < \lvert z\rvert \le N$以及
$$ \lvert\langle z, \nu\rangle\rvert \le \frac{\lvert\nu\rvert_1}{N^{n - 1}} . $$ {#eq:kam-dirichlet}
所以，不存在满足@eq:kam-diophantine的向量，只要$\tau < n - 1$。
:::

::: proof
考虑$(N + 1)^n$个分量取自$\{0, 1, \dots, N\}$的向量$w$。数$\langle w, \nu\rangle$落在长度为$N\lvert\nu\rvert_1$的区间内。把这个区间等分为$(N + 1)^n - 1$份。两个不同的向量$w$和$w'$，它们的数落在同一份中。于是$z = w - w'$不等于$0$，也不等于$\lvert z\rvert \le N$，并且
$$ \lvert\langle z, \nu\rangle\rvert \le \frac{N\lvert\nu\rvert_1}{(N + 1)^n - 1} \le \frac{N\lvert\nu\rvert_1}{N^n} = \frac{\lvert\nu\rvert_1}{N^{n - 1}} . $$ {#eq:kam-pigeonhole}
若$\nu$满足@eq:kam-diophantine与$\tau < n - 1$，则$\gamma N^{-\tau} \le \lvert\nu\rvert_1N^{-(n - 1)}$对所有$N$成立。此结论对大的$N$不成立。
:::

::: lean prop:kam-dirichlet
:::

::: proposition prop:kam-diophantine-measure (大多数向量是丢番图的)
设$\tau > n - 1$。所有满足@eq:kam-diophantine的$\nu \in \mathbb{R}^n$所成的集合，如果其中没有哪个$\gamma > 0$能使它成立，那么其测度为零。
:::

::: lean prop:kam-diophantine-measure
:::

你将在@exr:kam-diophantine-measure中证明这一点。对于固定的$z$，坏向量位于某个超平面附近的薄层$\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$内。这些薄层有无穷多个，而且稠密，但它们在球内的总体积至多是$\gamma$的常数倍。图@fig:kam-diophantine展示了$n = 2$时的情形。

::: figure fig:kam-diophantine {fig=c8-kam-diophantine width=0.7}
在$n = 2$时，向量的单位正方形，坐标是$\nu$。每条灰色条带都包含满足$\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$的向量，其中$z$取某个值，且$\gamma = 0.1$、$\tau = 1.5$、$\lvert z\rvert \le 12$。这些条带都经过$0$，并随$\lvert z\rvert$增大而变细。剩下的部分是白色。强调线的斜率是黄金斜率，在远离$0$的地方，它走在白色区域里。
:::

所有条带的并集很奇特。它是开集，也是稠密的，因为其中包含了稠密的共振向量，但它的测度仍然很小。"大多数"这个词的两种含义在这里相差很大。

::: example ex:kam-golden (黄金数)
设$\nu = (1, \alpha)$，其中$\alpha = (\sqrt5 - 1)/2$。这个向量是丢番图的，取$\tau = n - 1 = 1$，这是@prop:kam-dirichlet所允许的最小值。你在@exr:kam-golden中证明$\gamma = (3 - \sqrt5)/2 \approx 0.382$是可以做到的。这些纪录来自斐波那契数。

| $\lvert z\rvert$ | 1 | 2 | 3 | 5 | 8 | 13 |
| --- | --- | --- | --- | --- | --- | --- |
| $z$ | $(1, -1)$ | $(-1, 2)$ | $(-2, 3)$ | $(-3, 5)$ | $(-5, 8)$ | $(-8, 13)$ |
| $\lvert\langle z, \nu\rangle\rvert$ | 0.3820 | 0.2361 | 0.1459 | 0.0902 | 0.0557 | 0.0344 |
| $\lvert z\rvert\cdot\lvert\langle z, \nu\rangle\rvert$ | 0.3820 | 0.4721 | 0.4377 | 0.4508 | 0.4458 | 0.4477 |
:::

## 林斯特德级数

单个频率时，丢番图条件不起作用。但林斯特德的想法已经在这里显现：把频率和解一起展开成$\varepsilon$的幂级数。

::: definition def:kam-lindstedt-series (林斯特德级数)
设$x'' + x = \varepsilon f(x, x')$。满足$x(0) = A$和$x'(0) = 0$的周期解的**林斯特德级数**是一对幂级数
$$ x = x_0(s) + \varepsilon x_1(s) + \varepsilon^2x_2(s) + \cdots , \qquad \nu = 1 + \varepsilon\nu_1 + \varepsilon^2\nu_2 + \cdots , \qquad s = \nu t , $$ {#eq:kam-lindstedt}
它们在$\varepsilon$的每一阶都满足方程，其中所有$x_k$都以$s$为周期，周期为$2\pi$。
:::

::: lean def:kam-lindstedt-series
:::

::: algorithm alg:kam-lindstedt (林斯特德级数的一步)
*输入：* 项$x_0, \dots, x_{k-1}$和$\nu_1, \dots, \nu_{k-1}$。

1. 把@eq:kam-lindstedt代入$\nu^2x_{ss} + x = \varepsilon f(x, \nu x_s)$，合并含$\varepsilon^k$的项。得到$x_k'' + x_k = r_k(s)$，其中$r_k$含有未知数$\nu_k$。
2. 选取$\nu_k$，使$r_k$中不含$\cos s$的项。若仍剩下含$\sin s$的项，就停止：这样的级数不存在。
3. 利用$x_k(0) = 0$和$x_k'(0) = 0$，逐项求解$x_k$，一个傅里叶项一个傅里叶项地解。

*输出：* $\nu_k$和$x_k$。
:::

第2步消去长期项。作用于频率为$1$的振子的力$\cos s$给出的解是$\frac12s\sin s$，它不周期。这就是@prop:kam-homological中$\langle z, \nu\rangle = 0$的情形换成另一种形式。

::: proposition prop:kam-lindstedt-duffing (杜芬振子的频率)
设$x'' + x + \varepsilon x^3 = 0$，且$x(0) = A$，$x'(0) = 0$，再设$\delta = \varepsilon A^2 \ge 0$。林斯特德级数从下式开始
$$ \nu = 1 + \tfrac38\varepsilon A^2 + O(\varepsilon^2) , \qquad x = A\cos s + \varepsilon\,\frac{A^3}{32}(\cos 3s - \cos s) + O(\varepsilon^2) . $$ {#eq:kam-duffing-series}
真实频率满足
$$ 1 + \tfrac38\delta - \tfrac{57}{256}\delta^2 \le \nu \le 1 + \tfrac38\delta . $$ {#eq:kam-duffing-bounds}
:::

::: lean prop:kam-lindstedt-duffing
:::

你将在@exr:kam-duffing中证明这一点。这些界很重要：它们把形式级数变成关于真实频率的结论。这个程序用@prop:phpl-period的周期积分来检验这些界。

```go file=examples/C8/kam/kam.go region=duffing
force := func(x float64) float64 { return -x - eps*x*x*x }
step := func(x, v, h float64) (float64, float64) {
    k1, l1 := v, force(x)
    k2, l2 := v+h/2*l1, force(x+h/2*k1)
    k3, l3 := v+h/2*l2, force(x+h/2*k2)
    k4, l4 := v+h*l3, force(x+h*k3)
    return x + h/6*(k1+2*k2+2*k3+k4), v + h/6*(l1+2*l2+2*l3+l4)
}
t, x, v := math.Pi/2/(1+3*eps*a*a/8), a, 0.0
for i := 0; i < m; i++ {
    x, v = step(x, v, t/float64(m))
}
for i := 0; i < 20 && math.Abs(x) > 1e-14*a; i++ {
    s := -x / v
    x, v = step(x, v, s)
    t += s
}
return math.Pi / 2 / t
```

| $\varepsilon$ | $A$ | $\nu$ | $1 + \frac38\varepsilon A^2$ | 差值 |
| --- | --- | --- | --- | --- |
| 0.01 | 1 | 1.003742 | 1.003750 | 0.000008 |
| 0.1 | 1 | 1.036717 | 1.037500 | 0.000783 |
| 0.1 | 2 | 1.138908 | 1.150000 | 0.011092 |
| 0.1 | 3 | 1.289811 | 1.337500 | 0.047689 |
| 1 | 1 | 1.317776 | 1.375000 | 0.057224 |

即使曲线远离简谐运动，第一阶对频率也仍然很好，如@fig:kam-duffing所示。

::: figure fig:kam-duffing {fig=c8-kam-duffing width=0.95}
杜芬振子$x'' + x + \varepsilon x^3 = 0$。(a) 频率随$\varepsilon A^2$的变化（强调线）、第一阶$1 + \frac38\varepsilon A^2$（虚线）以及@eq:kam-duffing-bounds的下界（浅色）。(b) 当$\varepsilon = 0.1$、 $A = 3$时，解（强调线）、频率用错的曲线$A\cos t$，其频率为$1$（浅色），以及$A\cos(\nu_*t)$，其中$\nu_* = 1 + \frac38\varepsilon A^2$（虚线）。
:::

有两个或更多频率时，林斯特德级数的每一阶都含有@prop:kam-homological中的分母。如果它们在一个开的作用量集上收敛，那么该系统就有$n$个积分。按照庞加莱的一个定理，一般情况下这是不可能的[@poincare1892]，你在@exr:kam-poincare中证明了其中一个情形。这样一来，还有问题：对一个固定的丢番图频率向量，它们收敛吗？

::: check chk:kam-small-divisors
1. 求解@eq:kam-homological，取$h = \cos\varphi_1 + \cos(\varphi_1 - \varphi_2)$和$\nu = (1, \alpha)$。对哪些$\alpha$无解？
2. $\nu = (1, \sqrt2, 1 + \sqrt2)$是丢番图向量吗？
3. 对于阻尼方程$x'' + x = -\varepsilon x'$，@alg:kam-lindstedt在哪里出问题？
:::
