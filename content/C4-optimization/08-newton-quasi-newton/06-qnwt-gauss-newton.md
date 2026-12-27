---
title: 非线性最小二乘法
---

参数为$x \in \mathbb{R}^n$的模型预测$N \ge n$个测量值。偏差构成残差映射$r : \mathbb{R}^n \to \mathbb{R}^N$，我们最小化$f(x) = \frac12 \lVert r(x) \rVert^2$。设$J(x)$为$r$的$N \times n$雅可比矩阵，其行向量为$\nabla r_i(x)^{\mathsf T}$。链式法则给出
$$ \nabla f(x) = J(x)^{\mathsf T} r(x) , \qquad \nabla^2 f(x) = J(x)^{\mathsf T} J(x) + \sum_{i=1}^N r_i(x) \, \nabla^2 r_i(x) . $$ {#eq:qnwt-ls-hessian}
第一项仅需一阶导数。第二项在残差较小时或当$r$接近仿射时较小。

## 高斯-牛顿法

::: definition def:qnwt-gauss-newton (高斯-牛顿法)
写出$r_k = r(x_k)$和$J_k = J(x_k)$，并假设$J_k$具有满列秩。**高斯-牛顿法**设定$x_{k+1} = x_k + d_k$，其中
$$ J_k^{\mathsf T} J_k \, d_k = -J_k^{\mathsf T} r_k . $$ {#eq:qnwt-gn}
:::

::: lean def:qnwt-gauss-newton
:::

这是牛顿方程@eq:qnwt-newton-system去掉@eq:qnwt-ls-hessian中的第二项。由@thm:normal-equations可知，@eq:qnwt-gn是线性最小二乘问题$\min_d \lVert J_k d + r_k \rVert^2$的正规方程。因此$d_k$最小化$r(x_k + d)$的线性化$r_k + J_k d$；实践中用QR分解求解此问题（@thm:least-squares-qr）。

矩阵$J_k^{\mathsf T} J_k$是正定的（@thm:ata-invertible），即使$\nabla^2 f$不是正定的。若$\nabla f(x_k) \ne 0$，则$\nabla f(x_k)^{\mathsf T} d_k = -d_k^{\mathsf T} J_k^{\mathsf T} J_k d_k < 0$，且$d_k$是下降方向（@def:gdes-descent-direction）。

## 局部收敛

::: theorem thm:qnwt-gauss-newton (高斯-牛顿法的局部收敛性) {lean="none: Mathlib has no convergence results for the Gauss Newton method"}
设 $r$ 在包含以 $x^*$ 为中心的闭球 $B$ 的开集上连续可微，且设 $J(x^*)^{\mathsf T} r(x^*) = 0$。假设对所有 $x, y \in B$
$$ J(x)^{\mathsf T} J(x) \succeq s^2 I , \quad \lVert J(x) - J(y) \rVert \le L \lVert x - y \rVert , \quad \lVert J(x) \rVert \le \beta , \quad \lVert (J(x) - J(x^*))^{\mathsf T} r(x^*) \rVert \le \nu \lVert x - x^* \rVert , $$
其中$s > 0$和$\nu < s^2$。则对于$x \in B$，高斯-牛顿点$x_+ = x + d$满足
$$ \lVert x_+ - x^* \rVert \le \frac{\nu}{s^2} \lVert x - x^* \rVert + \frac{\beta L}{2 s^2} \lVert x - x^* \rVert^2 . $$ {#eq:qnwt-gn-rate}
:::

::: proof
记$J = J(x)$、$r = r(x)$和$e = x - x^*$。由@eq:qnwt-gn得$x_+ - x^* = (J^{\mathsf T} J)^{-1} J^{\mathsf T} (J e - r)$。由于$J(x^*)^{\mathsf T} r(x^*) = 0$，有$J^{\mathsf T} r(x^*) = (J - J(x^*))^{\mathsf T} r(x^*)$，因此
$$ J^{\mathsf T} (J e - r) = J^{\mathsf T} \bigl( r(x^*) - r(x) + J e \bigr) - (J - J(x^*))^{\mathsf T} r(x^*) . $$
从$x$到$x^*$的线段位于$B$内，且$r(x^*) - r(x) + J e = \int_0^1 \bigl( J(x - te) - J \bigr) (-e) \, dt$。由利普希茨界，其范数至多为$\int_0^1 L t \lVert e \rVert^2 \, dt = \frac{L}{2} \lVert e \rVert^2$。最后一项的范数至多为$\nu \lVert e \rVert$，且$\lVert (J^{\mathsf T} J)^{-1} \rVert \le 1/s^2$。由$\lVert J^{\mathsf T} \rVert \le \beta$可得@eq:qnwt-gn-rate。
:::

若$r$二阶可导，那么在$x^*$附近最好的$\nu$大约等于被舍去项$S = \sum_i r_i(x^*) \nabla^2 r_i(x^*)$的范数。在$x^*$附近，@eq:qnwt-gn-rate的右端不超过$q \lVert x - x^* \rVert$（其中满足$q < 1$），迭代收敛。共有三种情况 [@nocedal2006，第10.3节]。

- 残差为零，$r(x^*) = 0$：此时$\nu = 0$，收敛是二次的。
- 小残差，$\nu \ll s^2$：快速线性收敛，每次约缩小为原来的$\nu/s^2$倍。
- 残差较大，$\nu \ge s^2$：即使接近$x^*$，该方法也可能无法收敛，牛顿法或拟牛顿法更佳。

### 圆拟合

我们用圆心为$c$、半径为$R$的圆来拟合平面上的点$p_1, \dots, p_N$。未知数是$x = (c_1, c_2, R)$，而$r_i(x) = \lVert p_i - c \rVert - R$是$p_i$到圆的有符号距离。A1中对@ex:lsq-circle的拟合衡量的是另一种误差，它关于其余未知数是线性的。

点$(4, 2)$、$(1, 5)$、$(-2, 2)$和$(1 + 3\cos 1, 2 + 3\sin 1)$在以$(1, 2)$为圆心、$3$为半径的圆上，因此解处的残差为零。由$(0, 0, 1)$可知，$f$的值依次为$25.04$、$2.854$、$0.04366$、$7.86 \cdot 10^{-6}$、$5.6 \cdot 10^{-13}$、$6 \cdot 10^{-27}$和$0$。指数每一步大约翻倍，该方法把参数→$(1, 2, 3)$的误差恢复到→$10^{-10}$以内（`TestCircle`）。

@fig:qnwt-circle-fit有14个带噪声的数据点，在拟合时最大的$\lvert r_i \rvert$是$0.226$。误差$\lVert x_k - x^* \rVert$从$3.0$逐步下降到$2.7 \cdot 10^{-12}$，共经历六步。从$k = 3$开始，每一步大约是前一步的$0.003$倍：线性但快速收敛。在$x^*$时，我们得到$s^2 = 1.604$和$\lVert S \rVert / s^2 = 0.012$，因此@eq:qnwt-gn-rate使得因子$0.012$成立。

::: figure fig:qnwt-circle-fit {fig=c4-qnwt-circle-fit width=0.8}
兰兰用高斯-牛顿法拟合一个圆到14个带噪声的点。虚线圆是初始值$x_0 = (0, 0, 1)$，点划线圆是$x_1$，实线圆是拟合结果$x^*$，其中心为$c = (1.034, 1.987)$，半径为$3.004$。
:::

## Levenberg-Marquardt 法

远离$x^*$时，或当$J_k$接近秩亏时，高斯-牛顿步可能过长得离谱。Levenberg [@levenberg1944] 和 Marquardt [@marquardt1963] 在$J_k^{\mathsf T} J_k$上加上一个单位矩阵的倍数。

::: proposition prop:qnwt-levenberg-marquardt (Levenberg-Marquardt 步) {lean="none: the properties of the damped step need long matrix algebra that Mathlib does not have"}
设$J \in \mathbb{R}^{N \times n}$和$r \in \mathbb{R}^N$满足$J^{\mathsf T} r \ne 0$。对$\lambda > 0$，令
$$ d(\lambda) = -(J^{\mathsf T} J + \lambda I)^{-1} J^{\mathsf T} r . $$ {#eq:qnwt-lm}
1. $d(\lambda)$是$\lVert J d + r \rVert^2 + \lambda \lVert d \rVert^2$的唯一极小点。
2. $d(\lambda)$是在球$\lVert d \rVert \le \lVert d(\lambda) \rVert$上使$\lVert J d + r \rVert^2$最小的点。
3. $\lVert d(\lambda) \rVert$随$\lambda$严格递减，且当$\lambda \to \infty$时$\lambda d(\lambda) \to -J^{\mathsf T} r$。若$J$列满秩，则当$\lambda \to 0$时$d(\lambda)$趋于高斯-牛顿步。
:::

::: proof
(1) 函数$\lVert J d + r \rVert^2 + \lambda \lVert d \rVert^2$是一个二次函数，其矩阵为$J^{\mathsf T} J + \lambda I$，其特征值至少为$\lambda > 0$。因此它是严格凸的，且其梯度$2 (J^{\mathsf T} J + \lambda I) d + 2 J^{\mathsf T} r$仅在$d(\lambda)$处为零。

(2) 设 $\lVert d \rVert \le \lVert d(\lambda) \rVert$。由 (1)，
$$ \lVert J d + r \rVert^2 \ge \lVert J d(\lambda) + r \rVert^2 + \lambda \bigl( \lVert d(\lambda) \rVert^2 - \lVert d \rVert^2 \bigr) \ge \lVert J d(\lambda) + r \rVert^2 . $$

(3) 由@thm:spectral-real知，$J^{\mathsf T} J = Q \operatorname{diag}(\theta_1, \dots, \theta_n) Q^{\mathsf T}$，其中$Q$正交，且对所有$\theta_i \ge 0$。令$c = Q^{\mathsf T} J^{\mathsf T} r \ne 0$。则
$$ \lVert d(\lambda) \rVert^2 = \sum_{i=1}^n \frac{c_i^2}{(\theta_i + \lambda)^2} , \qquad \lambda d(\lambda) = -Q \operatorname{diag}\Bigl( \frac{\lambda}{\theta_i + \lambda} \Bigr) c . $$
求和的每一项都随$\lambda$递减，当$c_i \ne 0$时严格递减。当$\lambda \to \infty$时，$\lambda d(\lambda) \to -Q c = -J^{\mathsf T} r$。若列满秩，则所有$\theta_i > 0$，且$d(\lambda) \to -Q \operatorname{diag}(1/\theta_i) c = -(J^{\mathsf T} J)^{-1} J^{\mathsf T} r$。
:::

由式 (2)，$d(\lambda)$是@sec:qnwt-modified中针对模型$\frac12 \lVert J d + r \rVert^2$、半径为$\lVert d(\lambda) \rVert$的信赖域步。该方法控制$\lambda$而不是半径。由式 (3)，$\lambda$大时得到短步，接近梯度步$-\nabla f / \lambda$；$\lambda$小时得到 Gauss-Newton 步。**Levenberg-Marquardt 方法**采用步@eq:qnwt-lm。若某一步使$f$下降，它就减小$\lambda_k$；若某一步没有减小，它就增大$\lambda_k$，然后重试。

::: algorithm alg:qnwt-gauss-newton (Levenberg-Marquardt 法，当$\lambda_0 = 0$时用高斯-牛顿步) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$r$和$J$、起点$x_0$、参数$\lambda_0 \ge 0$，以及步数$n$。
1. 令$x = x_0$，$\lambda = \lambda_0$
2. 对$k = 0, 1, \dots, n - 1$：
3. | 令$g = J(x)^{\mathsf T} r(x)$和$A = J(x)^{\mathsf T} J(x) + \lambda I$
4. | 用 Cholesky 分解解$A d = -g$；若$A$不是正定矩阵则停止
5. | 若$\lambda_0 = 0$或$f(x + d) < f(x)$：令$x = x + d$和$\lambda = \lambda/10$
6. | 否则：令$\lambda = 10 \lambda$
7. 返回 $x$
:::

`examples/C4/newton/`中的函数`LevenbergMarquardt`实现了该算法。其循环体为

```go file=examples/C4/newton/newton.go region=gauss-newton
for i := range A { // A = J^T J + λ I
    for j := range A {
        for l := range J {
            A[i][j] += J[l][i] * J[l][j]
        }
    }
    A[i][i] += lambda
}
L, ok := Cholesky(A)
if !ok {
    break // J has dependent columns and λ = 0
}
d := CholSolve(L, axpy(make([]float64, len(g)), -1, g))
y := axpy(x, 1, d)
ry := p.R(y)
if lambda0 == 0 || half(ry) < half(r) {
    x, r = y, ry // take the step
    lambda /= 10
} else {
    lambda *= 10 // reject it and move toward a short gradient step
}
```

### 指数衰减

设$t_i = i$对$i = 0, \dots, 9$，且$y_i = 2 e^{-t_i/2} + \epsilon_i$，噪声项为$\epsilon = (0.03, -0.02, 0.04, -0.01, 0.02, -0.03, 0.01, 0, -0.02, 0.01)$。我们拟合$x_1 e^{x_2 t}$，因此$r_i(x) = x_1 e^{x_2 t_i} - y_i$。

- 由$(1, 0)$出发，高斯-牛顿法和取$\lambda_0 = 10^{-3}$的 Levenberg-Marquardt 法都收敛到$x^* = (2.02261179, -0.50265704)$，此时$f(x^*) = 0.00212862354$（`TestExpFit`）。
- 由$(1, -1)$出发，高斯-牛顿法失效。第一步直奔约$(2.00, 0.599)$，这是一个急剧增长的指数，此时$f \approx 1.4 \cdot 10^5$。到第六步，$f$跳到约$10^{29}$，后面的步骤发生溢出。
- 由$(1, -1)$出发，Levenberg-Marquardt 法拒绝了三个试探步，并把$\lambda$增大到$1$。此后每一步都被接受，直到$f$不再变化。值$f$从$1.204$依次降到$0.220$、$0.0203$、$0.00228$和$0.0021286$，该方法到达同一个$x^*$（`TestExpFit`）。

::: check chk:qnwt-gauss-newton
设$r(x) = (x^2 - 4, \, x - 2)$，其中$x \in \mathbb{R}$。由$x_0 = 1$，计算高斯-牛顿步和取$\lambda = 5$的 Levenberg-Marquardt 步，并比较两个新点处的$f$。在$x^* = 2$附近，@thm:qnwt-gauss-newton给出哪一种收敛速率？为什么？
:::
