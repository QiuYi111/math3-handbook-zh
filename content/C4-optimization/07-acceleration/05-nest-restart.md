---
title: 重启以及加速的代价
---

在强凸函数上，@alg:nest-agd的速率$1/k^2$太慢，而且@alg:nest-agd-strong必须知道$\mu$。重启可以解决这个问题。本节随后讨论梯度中的误差和一个微分方程。

## 涟漪

在强凸函数上，$f(x_k)$一次又一次地上升。@fig:nest-ripples在谷底@alg:nest-agd上从$\frac12 (x^2 + 100 y^2)$出发运行，采用$L = 100$，即$(1, 1)$。第一步将$y$设为零，因此这次运行是$x$中带有$\lambda = \mu = 1$的问题。坐标$x_k$在$k = 36$、$68$、$100$和$131$之后改变符号，并且$f(x_k)$在$k = 37$、$69$、$100$、$132$和$163$处有局部极小值。我们有$f(x_{100}) = 2.05 \cdot 10^{-8}$，但是$f(x_{200}) = 6.70 \cdot 10^{-6}$和$f(x_{300}) = 2.13 \cdot 10^{-6}$。

::: figure fig:nest-ripples {fig=c4-nest-ripples width=0.85}
Nesterov 的方法 @alg:nest-agd 在 $\frac12 (x^2 + 100 y^2)$ 上从 $(1, 1)$ 开始，进行 300 步，以对数尺度表示。值 $f(x_k)$ 接近 $k = 100$ 时降至 $2 \cdot 10^{-8}$，随后回升至超过 $10^{-6}$。虚线表示 @thm:nest-convex-rate 的上界 $400/(k + 1)^2$。
:::

动量引起涟漪。在特征值为$\lambda$的特征向量上放置$h = \lambda/L$。当动量为常数$m$时，一步作用于坐标$u_k$上。
$$ u_{k+1} = (1 + m)(1 - h) u_k - m (1 - h) u_{k-1} . $$
当$m$接近$1$时，特征根满足$z^2 - 2(1 - h) z + (1 - h) = 0$。当$h$较小时，它们的模为$\sqrt{1 - h}$，辐角为$\theta \approx \sqrt{h}$，因此坐标每$\pi/\theta$步改变一次符号。对$\lambda = \mu$，这等于$\pi \sqrt{\kappa} \approx 31.4$步，接近测得的间隔$32$、$32$和$31$。@alg:nest-agd的动量趋于$1$，因此在强凸函数上它最终总是过大。

## 自适应重启

远离最小值点时，大动量有帮助，靠近最小值点时则有害，而$f$的上升是后一种情况的标志。

::: definition def:nest-restart (自适应重启)
**函数值驱动的自适应重启** 是对 @alg:nest-agd 的如下修改，源自 O'Donoghue 和 Candès [@odonoghue2015]。若某步得到 $f(x_{k+1}) > f(x_k)$，则该方法保持 $x_{k+1}$，设定 $t = 1$ 和 $y_{k+1} = x_{k+1}$，并继续执行。
:::

::: lean def:nest-restart
:::

::: algorithm alg:nest-restart (带自适应重启的Nesterov方法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$f$及其梯度，常数$L$，起始值$x_0$以及步数$n$。
1. 设定$x = y = x_0$和$t = 1$；记录$f(x)$
2. 对$k = 0, 1, \dots, n - 1$：
3. | 设$x^+ = y - \nabla f(y)/L$
4. | 若 $f(x^+) > f(x)$：将 $k$记为一次重启，设定 $t = 1$和 $y = x^+$
5. | 否则：设$t^+ = (1 + \sqrt{1 + 4t^2})/2$、$y = x^+ + \frac{t - 1}{t^+} (x^+ - x)$和$t = t^+$
6. | 设$x = x^+$；记录$f(x)$
7. 返回$x$、记录以及重启时的步数
:::

函数`Restart`在`examples/C4/accel/`中遵循该算法。梯度步之后它运行

```go file=examples/C4/accel/accel.go region=restart
if p.F(next) > tr.F[len(tr.F)-1] { // f went up: forget the momentum
    restarts = append(restarts, k)
    t = 1
    copy(y, next)
} else {
    tn := NextT(t)
    m := (t - 1) / tn
    for i := range y {
        y[i] = next[i] + m*(next[i]-x[i])
    }
    t = tn
}
```

@fig:nest-restart 重复执行 @fig:nest-ripples 的运行过程并进行重启。该方法在 $k = 37$、$75$、$113$，依此类推至 $265$ 每隔 38 步后重启，每次重启均发生在涟漪的底部。它到达 $f(x_{300}) = 5.1 \cdot 10^{-27}$，但在 $2.1 \cdot 10^{-6}$ 处不进行重启（到达 `TestRateAndRestart`）。$f$ 的常用对数每步下降约 $0.086$，下降速率是梯度下降法的十倍 $0.0087$。

::: figure fig:nest-restart {fig=c4-nest-restart width=0.85}
带自适应重启@alg:nest-restart的@fig:nest-ripples的运行，使用对数坐标轴。点标记每次重启之后的步。函数值呈阶梯状下降，接近一条直线。虚线是不重启的运行。
:::

O'Donoghue和Candès还在$\langle \nabla f(y_k), x_{k+1} - x_k \rangle > 0$时重启。这个检验不需要知道$f$的值。

## 固定重启

兰兰和坎德斯分析了二次函数上的自适应重启。固定间隔重启具有线性收敛速度的简明证明。

::: proposition prop:nest-restart-linear (固定重启) {lean="none: the proof needs the convergence rate of the accelerated method, which Mathlib does not have"}
设$f$是$\mu$-强凸且 L-光滑的，最小值点为$x^*$，并设$K \ge 1$满足$K + 1 \ge \sqrt{8 \kappa}$。从$\hat x_0 = x_0$出发运行@alg:nest-agd$K$步，把最后的迭代点记为$\hat x_1$。从$\hat x_1$出发，令$t = 1$，再运行$K$步进行重启，如此继续。那么对每个$j \ge 0$
$$ f(\hat x_j) - f^* \le 2^{-j} \big( f(x_0) - f^* \big) . $$ {#eq:nest-restart-linear}
:::

::: proof
一个循环是从@alg:nest-agd开始的一段$\hat x_j$，因此@thm:nest-convex-rate与$k = K$相乘得到
$$ f(\hat x_{j+1}) - f^* \le \frac{2L \lVert \hat x_j - x^* \rVert^2}{(K + 1)^2} . $$
由于$\nabla f(x^*) = 0$，在$x^*$处的界@eq:cvxf-strong-lower给出$\lVert \hat x_j - x^* \rVert^2 \le \frac{2}{\mu} (f(\hat x_j) - f^*)$。合并起来可得
$$ f(\hat x_{j+1}) - f^* \le \frac{4 \kappa}{(K + 1)^2} \big( f(\hat x_j) - f^* \big) \le \frac12 \big( f(\hat x_j) - f^* \big) , $$
因为$(K + 1)^2 \ge 8 \kappa$。对$j$进行归纳得@eq:nest-restart-linear。
:::

所以约$\lceil \log_2 (1/\varepsilon) \rceil$个周期、每周期约$\sqrt{8 \kappa}$步，可将差距缩小为原来的$\varepsilon$倍。这约需$4.1 \sqrt{\kappa} \log(1/\varepsilon)$步，与下界@thm:nest-lower-strong同一量级。值$\mu$只出现在$K$的选择中：在谷底$K = 28$上由于$\sqrt{800} \approx 28.3$，而自适应重启无需$\mu$就能找到 38 步的间隔。

## 梯度中的误差

加速法比梯度下降对梯度误差更敏感。假设梯度按 Devolder、Glineur 和 Nesterov [@devolder2014] 的意义精确到水平$\delta$。那么梯度下降的误差保持在$\delta$的量级，而快速方法的误差可能像$k \delta$那样增长：动量会把旧误差向前传递。他们证明，在精确梯度上具有速率$1/k^2$的每个一阶方法都会以这种方式累积误差。

## 一个微分方程

当步长趋于$0$时，梯度下降跟随梯度流$X' = -\nabla f(X)$。Su、Boyd 和 Candès 找出了 Nesterov 方法的极限[@su2016]。

::: proposition prop:nest-ode (Nesterov方法的微分方程) {lean="none: the limit of the iterates to the solution of a differential equation is not in Mathlib"}
设$f$为凸且 L-光滑的函数，最小值点为$x^*$。运行@alg:nest-agd，步长取$s \le 1/L$代替$1/L$。当$s \to 0$时，迭代点$x_k$在时间$t = k \sqrt{s}$跟随解$X(t)$，该解满足
$$ X'' + \frac{3}{t} X' + \nabla f(X) = 0 , \qquad X(0) = x_0 , \quad X'(0) = 0 . $$ {#eq:nest-ode}
对于每一个$t > 0$，
$$ f(X(t)) - f^* \le \frac{2 \lVert x_0 - x^* \rVert^2}{t^2} . $$ {#eq:nest-ode-rate}
:::

为看出这个方程，将$x_{k+1} - x_k = m_{k-1} (x_k - x_{k-1}) - s \nabla f(y_k)$写成$m_{k-1} \approx 1 - 3/k = 1 - 3\sqrt{s}/t$，令$x_k = X(k \sqrt{s})$，保留$s$阶的项，再除以$s$。这给出@eq:nest-ode。所以摩擦项$3/t$来自@sec:nest-method的动量$1 - 3/(k + 3)$。重球的动量为常数$1 - c \sqrt{s}$，具有恒定摩擦$c$。Su、Boyd 和 Candès 证明了收敛到解；我们只用能量方法证明速率。

::: proof (@eq:nest-ode-rate的证明)
令$V(t) = X + \frac{t}{2} X' - x^*$，并取
$$ E(t) = t^2 \big( f(X(t)) - f^* \big) + 2 \lVert V(t) \rVert^2 . $$
由@eq:nest-ode，$V' = \frac32 X' + \frac{t}{2} X'' = -\frac{t}{2} \nabla f(X)$。所以
$$ E' = 2t (f(X) - f^*) + t^2 \langle \nabla f(X), X' \rangle - 2t \Big\langle X - x^* + \frac{t}{2} X', \nabla f(X) \Big\rangle = 2t \big( f(X) - f^* - \langle \nabla f(X), X - x^* \rangle \big) . $$
由在$X$处朝$x^*$方向的凸性@eq:cvxf-first-order，得$E' \le 0$。由于$X'(0) = 0$，有$t^2 (f(X(t)) - f^*) \le E(t) \le E(0) = 2 \lVert x_0 - x^* \rVert^2$。
:::

取$t = 2 t_{k-1} \sqrt{s}$和$s = 1/L$时，$E$的一半在首项意义下就是能量@eq:nest-energy，而速率$1/t^2$是@thm:nest-convex-rate的速率$L/k^2$。

::: check chk:nest-restart
取$\kappa = 100$。在@prop:nest-restart-linear中会选哪个$K$？保证把$f - f^*$缩小$10^{-6}$需要多少步？与@alg:nest-agd-strong的 84 步以及梯度下降在山谷上的 653 步进行比较。
:::
