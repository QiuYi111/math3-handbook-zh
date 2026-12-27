---
title: 杆和弦
---

## 乘积

取一根杆$0 < x < L$，两端温度为$0$。是否存在$u_t = u_{xx}$的解，使其形状保持不变、仅改变大小？设$u(x, t) = X(x) T(t)$，其中$X$和$T$不为零。则$X T' = X'' T$，并在$u \ne 0$处可进行除法：
$$ \frac{T'(t)}{T(t)} = \frac{X''(x)}{X(x)} = -\lambda . $$ {#eq:psv-separated}
左边与$x$无关，右边与$t$无关，因此两者均为一个常数，我们称之为$-\lambda$。一个偏微分方程已变为两个常微分方程，即$-X'' = \lambda X$和$T' = -\lambda T$。边界条件要求$X(0) = X(L) = 0$。通过@prop:bvp-dirichlet-eigen，这便强制了
$$ \lambda = \Big( \frac{k\pi}{L} \Big)^2 , \qquad X(x) = \sin \frac{k\pi x}{L} , \qquad k = 1, 2, 3, \dots , $$ {#eq:psv-rod-modes}
至一个常数因子，且 $T = e^{-\lambda t}$。

::: definition def:psv-separation (分离变量法) {lean="none: an informal description of a method, not a definition to state"}
**分离变量法**用于具有齐次边界条件的线性方程，分为两步。首先找出所有可表示为较少变量函数乘积的解。然后将一般解写成这些乘积项的和，可以是有限个或无限个。
:::

@sec:pcl-models的另外两个模型方程以相同的方式分离，具有相同的函数$X$。

- 对于弦，$u_{tt} = c^2 u_{xx}$给出$T'' = -c^2 \lambda T$，因此$T = a \cos \omega t + b \sin \omega t$，其中$\omega = \frac{ck\pi}{L}$。
- 对于这块板子，$u_{xx} + u_{yy} = 0$与$u = X(x) Y(y)$相乘得到$Y'' = \lambda Y$，所以$Y = a \cosh \frac{k\pi y}{L} + b \sinh \frac{k\pi y}{L}$。

有限个乘积的和很容易验证。本章的工作在于方法的第二部分：哪些数据是乘积的和，以及无穷级数是否能解决这个问题？

## 一根杆中的热量

设$g$在$[0, L]$上连续，且$g(0) = g(L) = 0$。我们寻找满足下式的$u$：
$$ u_t = u_{xx} \ \ (0 < x < L, \ t > 0) , \qquad u(0, t) = u(L, t) = 0 , \qquad u(x, 0) = g(x) . $$ {#eq:psv-rod}
$g$的正弦系数以及乘积级数是
$$ b_k = \frac2L \int_0^L g(x) \sin \frac{k\pi x}{L} \, dx , \qquad u(x, t) = \sum_{k=1}^\infty b_k \, e^{-(k\pi/L)^2 t} \sin \frac{k\pi x}{L} \quad (t > 0) . $$ {#eq:psv-rod-series}
在$t = 0$处有一个困难。连续函数的级数$\sum_k b_k \sin \frac{k\pi x}{L}$未必在每一点都收敛。因此，我们不能在公式中取$t = 0$。最大值原理有帮助。

::: theorem thm:psv-rod (杆中的热) {lean="none: Mathlib has no solution of the heat equation on an interval by a Fourier sine series with differentiation term by term"}
设$g$在$[0, L]$上连续，且$g(0) = g(L) = 0$，并设$u$在$t > 0$时由@eq:psv-rod-series给出，在其他情况下由$u(x, 0) = g(x)$给出。

1. 函数$u$在$[0, L] \times (0, \infty)$上具有各阶连续导数。可以逐项求导，且$u_t = u_{xx}$。此外，当$x = 0$和$x = L$时，有$u = 0$。
2. 函数$u$在$[0, L] \times [0, \infty)$上连续。
3. 设$T > 0$。在连续于$[0, L] \times [0, T]$、并且$u_t$、$u_x$、$u_{xx}$在$(0, L) \times (0, T]$上连续的函数类中，问题@eq:psv-rod只有这个解。如果$u_1$和$u_2$分别属于数据$g_1$和$g_2$，那么$\max |u_1 - u_2| = \max |g_1 - g_2|$。
:::

::: proof
计划：对$t > 0$逐项求导。关于$t = 0$处的连续性，用正弦函数的有限和近似$g$，这些有限和没有疑问，再用最大原理把该近似推到以后的时间。

*第一部分.* 我们有$|b_k| \le 2M$和$M = \max |g|$。设$t \ge \tau > 0$。第$k$项的每个导数至多为$2M (k\pi/L)^m e^{-(k\pi/L)^2 \tau}$，其中$m$，且这些数对$k$求和是有限的。因此该级数及其所有导数级数在$[0, L] \times [\tau, \infty)$上一致收敛，可以逐项求导。每一项都满足方程，并在两端为$0$。

*第二部分，逼近。* 将$g$延拓为$[-L, L]$上的奇函数，再延拓为$\mathbb{R}$上周期为$2L$的函数$G$。由于$g(0) = g(L) = 0$，$G$连续。由费耶尔定理（@thm:fejr-fejer，在长度为$2L$的圆上），$G$的费耶尔平均一致收敛于$G$。函数$G$是奇函数，所以它的傅里叶级数只有正弦项，系数为$b_k$。它的费耶尔平均为
$$ g_N(x) = \sum_{k=1}^{N} \Big( 1 - \frac{k}{N+1} \Big) b_k \sin \frac{k\pi x}{L} . $$ {#eq:psv-fejer}
有限和$v_N(x, t) = \sum_{k \le N} \big( 1 - \frac{k}{N+1} \big) b_k \, e^{-(k\pi/L)^2 t} \sin \frac{k\pi x}{L}$在$\mathbb{R}^2$上是光滑的。它满足热方程，两端取值为$0$，初始值为$g_N$。

*第二部分，过渡到以后的时间。* 对每个$T > 0$，最大原理（@thm:pht-maximum）应用于$v_N - v_M$和$v_M - v_N$，给出
$$ \max_{[0, L] \times [0, T]} |v_N - v_M| \le \max_{[0, L]} |g_N - g_M| . $$
右边在$N, M \to \infty$时趋于$0$。所以$v_N$在$[0, L] \times [0, T]$上一致收敛，其极限$v$连续，且$v(x, 0) = \lim g_N(x) = g(x)$。固定$t > 0$和$x$。$v_N(x, t)$的第$k$项在$N \to \infty$时趋于@eq:psv-rod-series的第$k$项，且对所有$N$至多为$2M e^{-(k\pi/L)^2 t}$。这些上界之和有限，因此可以逐项取极限，得$v(x, t) = u(x, t)$。故$u = v$连续。

*第三部分.* 这是把@cor:pht-uniqueness-bounded用于$U = (0, L)$、应用于$u_1$和$u_2$。左边的最大值不小于右边的，因为$t = 0$包含在内。
:::

::: example ex:psv-ice (两端浸在冰中的杆)
设$L = 1$和$g(x) = 4x(1 - x)$，因此初始时刻的最高温度是$1$。两次分部积分给出：对奇数$k$，$b_k = \frac{32}{(k\pi)^3}$；对偶数$k$，$b_k = 0$。中间的温度为
$$ u\big( \tfrac12, t \big) = \frac{32}{\pi^3} \Big( e^{-\pi^2 t} - \frac{1}{27} e^{-9\pi^2 t} + \frac{1}{125} e^{-25\pi^2 t} - \cdots \Big) . $$
在$t = 0.1$时，第一项是$0.38465$，第二项约为$-5 \cdot 10^{-6}$。所以只需看第一项；当$e^{-\pi^2 t} = 0.01 \cdot \frac{\pi^3}{32}$时，中间已冷却到$0.01$，即$t = 0.470$时。在@ex:pht-rod中，最大原理不用级数就给出了安全上界$t \ge 2.01$。对于长为$1$米、扩散系数为$2.3 \cdot 10^{-5}$m²/s的铁棒，时间$0.470$相当于$0.470 / (2.3 \cdot 10^{-5}) = 20400$秒，即$5.7$小时。
:::

## 弦

一根长为$L$的弦两端固定。初始位移为$g$，初始速度为$h$：
$$ u_{tt} = c^2 u_{xx} , \qquad u(0, t) = u(L, t) = 0 , \qquad u(x, 0) = g(x) , \quad u_t(x, 0) = h(x) . $$ {#eq:psv-string}
这里没有一个因子能让各项在$k$大时变小，所以光滑性必须来自数据。

::: proposition prop:psv-string (数据光滑的弦) {lean="none: Mathlib has no solution of the wave equation on an interval by a Fourier sine series with differentiation term by term"}
设$g$在$[0, L]$上属于$C^2$类，$h$属于$C^1$类，且在$x = 0$和$x = L$处满足角点条件$g = g'' = h = 0$。设$a_k$和$b_k$分别是$g$和$h$的正弦系数，并设$\omega_k = \frac{ck\pi}{L}$。那么
$$ u(x, t) = \sum_{k=1}^\infty \Big( a_k \cos \omega_k t + \frac{b_k}{\omega_k} \sin \omega_k t \Big) \sin \frac{k\pi x}{L} $$ {#eq:psv-string-series}
在$[0, L] \times \mathbb{R}$上绝对一致收敛，在那里属于$C^2$类，并满足@eq:psv-string。
:::

::: proof
设$G$和$H$分别是$g$和$h$以$2L$为周期的奇延拓。由角点条件，$G$在$\mathbb{R}$上属于$C^2$类，$H$属于$C^1$类。分部积分（对$g$两次，对$h$一次）表明$k^2 a_k$和$k b_k$有界。所以$\sum |a_k|$和$\sum \frac{|b_k|}{\omega_k}$有限，@eq:psv-string-series绝对一致收敛。

一致收敛的傅里叶级数的和，是它所属的连续函数。所以在$\mathbb{R}$上$G(x) = \sum a_k \sin \frac{k\pi x}{L}$。设$P$为$H$的原函数，它在一个周期上的平均值为$0$。它是以$H$为奇函数所以是周期的，且$P(x) = -\sum b_k \frac{L}{k\pi} \cos \frac{k\pi x}{L}$。现在对每一项使用$2 \sin A \cos B = \sin(A + B) + \sin(A - B)$和$2 \sin A \sin B = \cos(A - B) - \cos(A + B)$：
$$ u(x, t) = \frac{G(x + ct) + G(x - ct)}{2} + \frac{P(x + ct) - P(x - ct)}{2c} . $$ {#eq:psv-dalembert}
右边属于$C^2$类。对$t$求两次导，得到$c^2$乘以对$x$的两次导数。在$t = 0$时它等于$G$，它对$t$的导数为$P' = H$。级数的每一项在两端都为$0$。
:::

角点条件不能省略。一个$C^2$解在两端有$u_{tt} = 0$，所以在那里$c^2 g'' = 0$。公式@eq:psv-dalembert就是达朗贝尔公式：弦是两列波的叠加，它们向右和向左传播，并从两端反射回来。每一项的频率都是$\frac{\omega_k}{2\pi} = k \cdot \frac{c}{2L}$，即最低频率的整数倍。所以弦的所有运动都有共同周期$\frac{2L}{c}$，我们听到的是一个音高清晰的音。

## 其他边界条件，其他杆

在绝热端没有热量流动，所以$u_x = 0$。两端绝热时，函数是$\cos \frac{k\pi x}{L}$，其中$k \ge 0$（@prop:bvp-dirichlet-eigen），且@exr:psv-insulated解出这一情形。对于材料随位置变化的杆，方程是$w u_t = (p u_x)_x - q u$。乘积形式引出一个正则的斯图姆-刘维尔问题
$$ -(p X')' + q X = \lambda w X $$
并在两端有边界条件。由@thm:strm-expansion，它的特征函数$\varphi_k$可以展开每个满足这些条件的$C^2$函数$g$，且绝对一致收敛，并有$u = \sum c_k e^{-\lambda_k t} \varphi_k(x)$。

::: check chk:psv-rod
1. 求所有乘积解：它们在$0 < x < \pi$上满足$u_t = u_{xx} - u$，两端满足$u = 0$。
2. 一根长为$L$的杆，其中间从$1$冷却到$0.01$需要时间$\tau$。长为$2L$的杆，若初始形状相同，需要多长时间？
3. @thm:psv-rod的证明中哪里用到了$g(0) = g(L) = 0$？
4. 当$g(x) = x(L - x)$和$h = 0$时，级数@eq:psv-string-series给出的是$C^2$解吗？
:::
