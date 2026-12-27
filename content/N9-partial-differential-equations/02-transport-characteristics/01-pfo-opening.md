---
title: 风中的云朵
---

最简单的输运方程具有常数速度 $b \in \mathbb{R}^n$：
$$ u_t + b \cdot \nabla u = 0 , \qquad x \in \mathbb{R}^n , \; t > 0 . $$ {#eq:pfo-constant}

::: definition def:pfo-transport (输运方程)
设 $b$ 是定义在 $\mathbb{R}^n$ 上的向量场。函数 $u(x, t)$ 的方程 $u_t + b(x) \cdot \nabla u = 0$ 是以速度 $b$ 为特征的**传输方程**。
:::

::: lean def:pfo-transport
:::

@sec:pcl-models 由一个平衡定律推导出 @eq:pfo-constant。它表述如下：@eq:pfo-constant 左边是 $u$ 在 $(b, 1)$ 方向上的方向导数（相对于 $\mathbb{R}^{n+1}$ 的 @prop:directional-from-gradient）。因此，该方程说明 $u$ 沿该方向的直线不会发生变化。一个从 $\xi$ 出发、以速度 $b$ 移动的观察者，在时间 $t$ 时到达 $\xi + bt$，始终读取的值为 $u(\xi, 0)$。

::: proposition prop:pfo-constant (匀速运动)
设$b \in \mathbb{R}^n$和$g \in C^1(\mathbb{R}^n)$。则@eq:pfo-constant在$\mathbb{R}^n \times [0, \infty)$上关于$u(x, 0) = g(x)$恰好有一个属于$C^1$类的解$u$，即
$$ u(x, t) = g(x - bt) . $$ {#eq:pfo-shift}
:::

::: proof
设$u$为一个解，固定$\xi \in \mathbb{R}^n$。由链式法则
$$ \frac{d}{dt} u(\xi + bt, t) = b \cdot \nabla u(\xi + bt, t) + u_t(\xi + bt, t) = 0 . $$
所以 $u(\xi + bt, t) = u(\xi, 0) = g(\xi)$ 对所有 $t \ge 0$ 成立。由 $\xi = x - bt$ 可知，这即是 @eq:pfo-shift。反之，设 $u(x, t) = g(x - bt)$。则 $u$ 属于类 $C^1$，$u(x, 0) = g(x)$，$\nabla u = \nabla g(x - bt)$ 和 $u_t = -b \cdot \nabla g(x - bt)$，因此 @eq:pfo-constant 成立。
:::

::: lean prop:pfo-constant
:::

一阶常微分方程的解中有一个自由常数。此处的解含有一个自由函数$g$，每条曲线对应一个常数。

## 阻尼与源项

烟雾也沉积在地面，并可能从路径上不断进入。设单位时间内损失一部分$cu$，设$f(x, t)$为供给量。则
$$ u_t + b \cdot \nabla u + cu = f(x, t) . $$ {#eq:pfo-source}
在直线$x = \xi + bt$上，函数$z(t) = u(\xi + bt, t)$满足线性方程$z' = -cz + f(\xi + bt, t)$。其解为
$$ z(t) = e^{-ct} g(\xi) + \int_0^t e^{-c(t - s)} f(\xi + bs, s) \, ds . $$

::: proposition prop:pfo-source (源与阻尼) {lean="none: Mathlib has no uniqueness for the transport equation with a source along the lines x + bt, and no differentiation of the parameter integral with the moving argument"}
设$b \in \mathbb{R}^n$，$c \in \mathbb{R}$和$g \in C^1(\mathbb{R}^n)$。设$f$在$\mathbb{R}^n \times [0, \infty)$上连续，其导数$\partial f/\partial x_i$在此区间上也连续。则@eq:pfo-source在$\mathbb{R}^n \times [0, \infty)$上恰有一个属于类$C^1$的解，且满足$u(x, 0) = g(x)$：
$$ u(x, t) = e^{-ct} g(x - bt) + \int_0^t e^{-c(t - s)} f\big( x - b(t - s), s \big) \, ds . $$ {#eq:pfo-source-solution}
:::

::: proof
上面的计算表明，解必须具有这种形式：代入$\xi = x - bt$。因此至多只有一个解。该@eq:pfo-source-solution属于类$C^1$，并满足方程@exr:pfo-source，其中我们对积分进行求导。
:::

将积分读作对烟雾进入时刻$s$的求和。在时刻$t$处于$x$的烟雾，此前在时刻$s$位于$x - b(t - s)$。因子$e^{-c(t - s)}$是尚未沉降的部分。

::: example ex:pfo-chimney (一座烟囱)
设 $n = 1$、$b > 0$、$c > 0$ 和 $g = 0$，且 $f(x, t) = q(x)$ 为稳定供应，其中包含 $q \ge 0$ 类的 $C^1$ 且在 $[-1, 0]$ 外部为零。将 $y = x - b(t - s)$ 代入 @eq:pfo-source-solution 得到
$$ u(x, t) = \frac{1}{b} \int_{x - bt}^{x} e^{-c(x - y)/b} q(y) \, dy . $$
对于$x \ge 0$，其值为$0$，而$x - bt \ge 0$，因为第一股烟尚未到达。当$x - bt \le -1$时，其值不再依赖于$t$，而是为$u(x) = u(0) e^{-cx/b}$。在锋面之后，浓度每单位长度衰减$e^{-c/b}$倍。强风将烟雾吹得更远，并使其变稀，衰减因子为$\frac1b$。
:::

::: pitfall pit:pfo-sign (位移的符号)
$g(x - bt)$的图像是由$g$向$+bt$平移得到的。对于$b > 0$，$u_t + bu_x = 0$的解向右移动。验证峰值：若$g$在$0$处取得最大值，则$g(x - bt)$在$x = bt$处取得最大值。
:::

::: check chk:pfo-opening
1. 用$u(x, 0) = \sin x$解$u_t - 2u_x = 0$。波向哪个方向传播？
2. 用$u(x, 0) = x^2$解$u_t + 3u_x + u = 0$，并将答案代入方程检验。
3. 在@ex:pfo-chimney中，设监测站位于$x = 6$，且$b = 2$。它首次检测到烟雾的时间是何时？从何时开始其读数保持不变？
:::
