---
title: 最小化问题的牛顿法
---

设$f \colon \mathbb{R}^n \to \mathbb{R}$二次连续可微。梯度下降法在$x_k$附近将$f$替换为它的切平面加上一个固定的碗$\frac{1}{2t} \lVert p \rVert^2$。牛顿法使用$f$本身在$x_k$处所具有的碗，由海森矩阵给出。

## 牛顿步

由二阶泰勒公式，在$x_k$附近，函数$f(x_k + p)$接近二次模型
$$ m_k(p) = f(x_k) + \nabla f(x_k)^{\mathsf T} p + \frac12 p^{\mathsf T} \nabla^2 f(x_k) p . $$ {#eq:qnwt-model}
误差是$o(\lVert p \rVert^2)$。如果$\nabla^2 f(x_k)$正定，则该模型严格凸，其最小值点是满足$\nabla f(x_k) + \nabla^2 f(x_k) p = 0$的点。

::: definition def:qnwt-newton-step (牛顿步)
设$\nabla^2 f(x_k)$为正定矩阵。在$x_k$处的**牛顿步**是线性方程组$p_k$的解。
$$ \nabla^2 f(x_k) \, p = - \nabla f(x_k) , $$ {#eq:qnwt-newton-system}
也就是说，它是模型@eq:qnwt-model的最小化点。**最小化问题的牛顿法**从$x_0$开始，对$k = 0, 1, 2, \dots$设$x_{k+1} = x_k + p_k$。
:::

::: lean def:qnwt-newton-step
:::

所以这就是把 N1（@alg:newton）和 N2（@alg:newton-rn）中的牛顿法应用于$\nabla f = 0$，其雅可比矩阵就是海森矩阵。在一维时，步长为$x_{k+1} = x_k - f'(x_k) / f''(x_k)$。最小化问题增加了三点：海森矩阵对称；在严格最小值点附近正定（@prop:kkt-second-order-unconstrained）；$f$的值可以用来判断一步的好坏。

例如，设$f(x) = x - \log x$，定义域为$x > 0$。则$f'(x) = 1 - 1/x$，$f''(x) = 1/x^2$，所以$f$严格凸，最小值为$x^* = 1$。在$x_0 = 0.5$处，$f'(0.5) = -1$，$f''(0.5) = 4$，所以模型是$f(0.5) - (x - 0.5) + 2 (x - 0.5)^2$，其最小值点为$x_1 = 0.5 + \frac14 = 0.75$。@fig:qnwt-model展示了模型与函数。

::: figure fig:qnwt-model {fig=c4-qnwt-model width=0.8}
函数$f(x) = x - \log x$（实线）及其在$x_0 = 0.5$处的二次模型$m_0$（虚线）。两条曲线在$x_0$处二阶相切。模型的弯曲增长更快，所以其最小值点$x_1 = 0.75$位于$x_0$与$f$的最小值点$x^* = 1$之间。数值$f(x_1) \approx 1.038$低于$f(x_0) \approx 1.193$。
:::

若$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，且$A$正定，则模型精确，从任意点出发走一步牛顿步就落到$x^* = A^{-1} b$。在山谷@eq:gdes-valley上，这一步大约相当于每得一位数字所需的$\kappa$次梯度步。

## 仿射不变性

梯度下降依赖于坐标：取$z = \sqrt{\kappa} \, y$，山谷就变为圆形碗$\frac12 (x^2 + z^2)$，梯度下降一步即可求解。牛顿法不受这种坐标变化影响。

::: proposition prop:qnwt-affine-invariance (仿射不变性) {lean="none: the proof needs the chain rule for the Hessian, which Mathlib does not give in matrix form"}
设$A$为可逆的$n \times n$矩阵，$b \in \mathbb{R}^n$，并设$g(y) = f(Ay + b)$。设$y_0 \in \mathbb{R}^n$，$x_0 = A y_0 + b$。如果$f$从$x_0$出发的牛顿迭代$x_k$有定义，那么$g$从$y_0$出发的牛顿迭代$y_k$也有定义，且对所有$k$有$x_k = A y_k + b$。
:::

::: proof
由链式法则，$\nabla g(y) = A^{\mathsf T} \nabla f(Ay + b)$，$\nabla^2 g(y) = A^{\mathsf T} \nabla^2 f(Ay + b) A$。记$x_k = A y_k + b$，并写$H = \nabla^2 f(x_k)$，$p_k = -H^{-1} \nabla f(x_k)$。那么$A^{\mathsf T} H A$正定，因为对$z \ne 0$有$(Az)^{\mathsf T} H (Az) > 0$。$g$在$y_k$处的牛顿步是
$$ q_k = - (A^{\mathsf T} H A)^{-1} A^{\mathsf T} \nabla f(x_k) = - A^{-1} H^{-1} \nabla f(x_k) = A^{-1} p_k . $$
所以$A y_{k+1} + b = A y_k + b + A q_k = x_k + p_k = x_{k+1}$。由对$k$的归纳法可得结论。
:::

梯度步$g$在$f$的坐标中变为$-t A A^{\mathsf T} \nabla f(x_k)$；除非$A$正交，否则这是不同的步。所以第6章的条件数$\kappa$对牛顿法不起作用。下面的定理仍使用范数，而范数依赖于坐标；@sec:qnwt-damped会再讨论这一点。

## 二次收敛

下面的矩阵范数是算子范数$\lVert H \rVert = \max_{\lVert v \rVert = 1} \lVert H v \rVert$。对于对称矩阵$H$，它是$H$的特征值$\lambda$中$\lvert \lambda \rvert$的最大值。

::: theorem thm:qnwt-local-quadratic (局部二次收敛) {lean="none: Mathlib has no convergence results for the Newton method in several variables"}
设$\mu > 0$和$L > 0$，设$x^* \in \mathbb{R}^n$，设$f$在包含闭球$\bar B = \{ x : \lVert x - x^* \rVert \le \mu / (2L) \}$的开集上属于类$C^2$。假设$\nabla f(x^*) = 0$，假设$\nabla^2 f(x^*) \succeq \mu I$，且
$$ \lVert \nabla^2 f(x) - \nabla^2 f(y) \rVert \le L \lVert x - y \rVert \qquad \text{for all } x, y \in \bar B . $$
若$x_k \in \bar B$，则$\nabla^2 f(x_k) \succeq \frac{\mu}{2} I$，在$x_k$处的牛顿步有定义，且
$$ \lVert x_{k+1} - x^* \rVert \le \frac{L}{\mu} \lVert x_k - x^* \rVert^2 . $$ {#eq:qnwt-quadratic}
所以如果$x_0 \in \bar B$，那么每一个$x_k$都在$\bar B$中，且$\frac{L}{\mu} \lVert x_k - x^* \rVert \le \big( \frac{L}{\mu} \lVert x_0 - x^* \rVert \big)^{2^k} \le 2^{-2^k}$。
:::

证明分两步，@exr:qnwt-local-quadratic-proof要求写出细节。记$e = x_k - x^*$，$A_k = \nabla^2 f(x_k)$。

1. 对于单位向量$v$，Lipschitz界给出$v^{\mathsf T} A_k v \ge v^{\mathsf T} \nabla^2 f(x^*) v - L \lVert e \rVert \ge \mu - \frac{\mu}{2}$。因此$A_k \succeq \frac{\mu}{2} I$，且$\lVert A_k^{-1} \rVert \le 2/\mu$。
2. 由于$\nabla f(x^*) = 0$，从$x^*$到$x_k$的线段上的微积分基本定理给出
$$ x_{k+1} - x^* = e - A_k^{-1} \nabla f(x_k) = A_k^{-1} \int_0^1 \big( A_k - \nabla^2 f(x^* + s e) \big) e \, ds . $$
被积函数的范数至多为$L (1 - s) \lVert e \rVert^2$，其积分为$\frac{L}{2} \lVert e \rVert^2$。由步骤1可得@eq:qnwt-quadratic。其余由归纳法得出，因为$\frac{L}{\mu} \lVert e \rVert \le \frac12$在$\bar B$中。

对于$n = 1$，这是方程$f' = 0$在N1中的@thm:newton-quadratic，具有$m = \mu/2$和$M_2 = L$；@thm:bder-newton是N3在巴拿赫空间中的版本。该方法的收敛阶为$2$：在$x^*$附近，每一步正确数字的位数大约翻倍。

对于$f(x) = x - \log x$，这一步是$x_{k+1} = x_k - (1 - 1/x_k) x_k^2 = 2 x_k - x_k^2$。所以
$$ 1 - x_{k+1} = (1 - x_k)^2 $$
的确如此。从$x_0 = 0.5$可知，迭代值为$0.75$、$0.9375$、$0.99609375$、$0.9999847412109375$，误差$1 - x_k$为$0.5^{2^k}$（`TestXMinusLog`）。@fig:qnwt-quadratic绘制了该图。

::: figure fig:qnwt-quadratic {fig=c4-qnwt-quadratic width=0.8}
在对数尺度上，对于$f(x) = x - \log x$从$x_0 = 0.5$出发的情况，$1 - x_k$的误差如图所示。对于牛顿法，$\log_{10} (1 - x_k)$在$k = 1, \dots, 5$处依次为$-0.6$、$-1.2$、$-2.4$、$-4.8$、$-9.6$。步长为$\frac14 = 1/L$的梯度下降法，其中$L = 4$在$[0.5, \infty)$上给出$f''$的界，每步获得接近$\frac34$的因子，在$k = 12$处仍为$0.0076$。
:::

这个定理是保守的。这里$\mu = f''(1) = 1$，而$L = \max \lvert f''' \rvert = 2/(1 - r)^3$在$[1 - r, 1 + r]$上，所以$r = \mu/(2L)$给出$r \approx 0.152$。但精确公式表明，从每一个$x_0 \in (0, 2)$出发都收敛。

## 远离最小值点的失败情况

远离$x^*$时，这个模型可能给出不好的指导，有三种情况。首先，如果海森矩阵不是正定的，@eq:qnwt-newton-system的解可能是模型的极大值点或鞍点。@sec:qnwt-modified给出了一个例子，并修正了海森矩阵。

其次，即使$f$是严格凸的，该方法也可能发散。对于$f(x) = \sqrt{1 + x^2}$，牛顿映射是$x \mapsto -x^3$，因此从$\lvert x_0 \rvert > 1$出发，迭代值会无界增长（@exr:qnwt-sqrt-diverge）。远离$0$时，模型是一个平坦的碗，碗底远在他处。

第三，即使路径上的每一个海森矩阵都是正定的，一步仍可能使$f$增大。从$(-1.2, 1)$出发对罗森布罗克函数使用纯牛顿法，得到的值为
$$ 24.2, \; 4.73, \; 1411.8, \; 0.056, \; 0.313, \; 1.85 \cdot 10^{-11}, \; 3.4 \cdot 10^{-20} . $$
第二步从$x_1 = (-1.175, 1.381)$跃出山谷，到达$x_2 = (0.763, -3.175)$。然后方法侥幸恢复，$x_6$与$(1, 1)$的距离在$10^{-8}$以内（`TestPureRosenbrock`）。根据$f$的取值做线搜索可以阻止这次跳跃，而@sec:qnwt-damped增加了一条。

## 一步的代价

一个牛顿步需要梯度、海森矩阵的$n(n + 1)/2$个不同元素，以及求解@eq:qnwt-newton-system。Cholesky 分解$\nabla^2 f(x_k) = L_k L_k^{\mathsf T}$（@def:cholesky-factorization）用约$n^3/3$次运算和两次三角求解来解这个方程组。该分解也检验假设：矩阵不是正定时，分解恰好失败。`examples/C4/newton/`中的函数`Pure`使用它。当$n$较大时，这个代价太高，而@sec:qnwt-bfgs的拟牛顿法把它降到每步$n^2$的阶。

::: check chk:qnwt-newton
设 $f(x, y) = x^4 + y^2$。由 $(1, 1)$计算牛顿步，并求迭代序列 $x_k$。证明它们仅以线性速度收敛于极小值点 $0$，并指出 @thm:qnwt-local-quadratic中失效的假设条件。
:::
