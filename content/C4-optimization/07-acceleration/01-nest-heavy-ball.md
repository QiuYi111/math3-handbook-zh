---
title: 重球法
---

梯度下降会忘记过去：从$x_k$的步长仅使用$\nabla f(x_k)$。在长谷底上，迭代值在墙壁间来回摆动，沿底部缓慢前进。Polyak 的想法是保留上一步的一部分@polyak1964。穿越山谷的步长改变符号并相互抵消，而沿底部的步长则相加。

## 方法

::: definition def:nest-heavy-ball (重球法)
设$f$可微，设$\alpha > 0$和$0 \le \beta < 1$，且设$x_0$为初始值。**重球法**定义$x_{-1} = x_0$，并对$k = 0, 1, 2, \dots$迭代计算。
$$ x_{k+1} = x_k - \alpha \nabla f(x_k) + \beta (x_k - x_{k-1}) . $$ {#eq:nest-heavy-ball}
$\beta (x_k - x_{k-1})$ 项是**动量**，$\beta$ 是其系数。
:::

::: lean def:nest-heavy-ball
:::

该方法也称为动量法。对于$\beta = 0$，它是带有步长$\alpha$的梯度下降法。其名称源于一个单位质量的小球在$f$函数图像上滚动，受到摩擦系数为$a > 0$的阻力：
$$ \ddot x(t) + a \dot x(t) + \nabla f(x(t)) = 0 . $$ {#eq:nest-heavy-ball-ode}
用时步$h$把导数换成差分$(x_{k+1} - 2x_k + x_{k-1})/h^2$和$(x_k - x_{k-1})/h$，并解出$x_{k+1}$。结果是@eq:nest-heavy-ball，其中$\alpha = h^2$，$\beta = 1 - ah$。@fig:nest-heavy-ball展示了单变量谷中的球。

::: figure fig:nest-heavy-ball {fig=c4-nest-heavy-ball width=1}
$f(x) = \frac12 x^2$上的重球，取$\alpha = 0.1$和$\beta = 0.7$，从$x_0 = x_{-1} = 2$出发。 (a) 重球在$f$图像上的位置$x_0, \dots, x_{10}$：$2$、$1.8$、$1.48$、$1.108$，等等。球在$x_6$和$x_7$之间经过最低点，上升到$x_{10} = -0.308$。(b) 在相同步长下，重球与梯度下降的对比，$x_k = 2 \cdot 0.9^k$。重球的振幅按$0.837^k$收缩。
:::

在@fig:nest-heavy-ball中，递推关系是$x_{k+1} = 1.6 x_k - 0.7 x_{k-1}$。其特征多项式$z^2 - 1.6 z + 0.7$有两个模为$\sqrt{0.7} \approx 0.837$的复根，所以$x_k$是阻尼振荡。

::: algorithm alg:nest-heavy-ball (重球法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$f$及其梯度，一个起始点$x_0$，一个步长$\alpha > 0$，一个动量$\beta \in [0, 1)$以及步数计数$n$。
1. 设定$x = x_0$和$x_{\text{prev}} = x_0$；记录$f(x)$和$\lVert \nabla f(x) \rVert$
2. 对于$k = 0, 1, \dots, n - 1$：
3. | 集合 $g = \nabla f(x)$
4. | 设置 $x_{\text{new}} = x - \alpha g + \beta (x - x_{\text{prev}})$，然后 $x_{\text{prev}} = x$ 和 $x = x_{\text{new}}$
5. | 记录 $f(x)$ 和 $\lVert \nabla f(x) \rVert$
6. 返回 $x$ 和记录
:::

每一步用一次梯度。`examples/C4/accel/`中的函数`HeavyBall`的循环体为

```go file=examples/C4/accel/accel.go region=heavy-ball
for i := range x {
    next := x[i] - alpha*g[i] + beta*(x[i]-prev[i]) // a gradient step plus the momentum β (x_k − x_{k−1})
    prev[i], x[i] = x[i], next
}
```

## 二次函数上的重球

设 $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，其中$A$对称，其特征值在$[\mu, L]$中，$0 < \mu \le L$。则 $\nabla f(x) = A (x - x^*)$，误差$e_k = x_k - x^*$满足$e_{k+1} = \big( (1 + \beta) I - \alpha A \big) e_k - \beta e_{k-1}$。在二元组$(e_k, e_{k-1})$中，这是一阶递推：
$$ \begin{pmatrix} e_{k+1} \\ e_k \end{pmatrix} = T \begin{pmatrix} e_k \\ e_{k-1} \end{pmatrix} , \qquad T = \begin{pmatrix} (1 + \beta) I - \alpha A & -\beta I \\ I & 0 \end{pmatrix} . $$ {#eq:nest-pair}
所以 $(e_k, e_{k-1}) = T^k (e_0, e_0)$，由格尔福德公式（@thm:man-gelfand）可知，收敛速率是谱半径 $\rho(T)$。

设$Q$与$Q^{\mathsf T} A Q = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$正交。将$T$以$\operatorname{diag}(Q, Q)$共轭，并将坐标$i$和$n + i$并列放置。结果是块对角矩阵，包含$2 \times 2$个块。
$$ M(\lambda_i) = \begin{pmatrix} 1 + \beta - \alpha \lambda_i & -\beta \\ 1 & 0 \end{pmatrix} , \qquad i = 1, \dots, n . $$ {#eq:nest-block}
$T$的特征值是特征多项式的根。
$$ z^2 - (1 + \beta - \alpha \lambda) z + \beta , \qquad \lambda = \lambda_1, \dots, \lambda_n . $$ {#eq:nest-char}
两个根的乘积是$\beta$。当$(1 + \beta - \alpha \lambda)^2 \le 4\beta$时，它们是一对共轭复根或相等，且模均为$\sqrt{\beta}$。

::: theorem thm:nest-heavy-ball-quadratic (重球在二次函数上的运动速率) {lean="none: the proof needs the spectral analysis of the iteration matrix, which Mathlib does not have for this method"}
设$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，其中$A$对称，其所有特征值都在$[\mu, L]$内，$0 < \mu \le L$，并设$\kappa = L / \mu$。用重球法迭代：
$$ \alpha = \frac{4}{(\sqrt{L} + \sqrt{\mu})^2} , \qquad \beta = \Big( \frac{\sqrt{L} - \sqrt{\mu}}{\sqrt{L} + \sqrt{\mu}} \Big)^2 . $$ {#eq:nest-heavy-ball-parameters}
则矩阵$T$的@eq:nest-pair的每一个特征值的模均为$\sqrt{\beta}$，所以
$$ \rho(T) = \sqrt{\beta} = \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} . $$
对于每一个$\varepsilon > 0$，都存在一个常数$C_\varepsilon$，它依赖于$A$和$\varepsilon$，但与$x_0$无关，使得$\lVert x_k - x^* \rVert \le C_\varepsilon (\rho(T) + \varepsilon)^k \lVert x_0 - x^* \rVert$对所有$k$成立。
:::

::: proof
写出$s = \sqrt{L} + \sqrt{\mu}$和$d = \sqrt{L} - \sqrt{\mu}$，使得$\alpha = 4/s^2$和$\beta = d^2/s^2$成立。由于$s^2 + d^2 = 2(L + \mu)$，@eq:nest-char的中间系数是
$$ c(\lambda) = 1 + \beta - \alpha \lambda = \frac{2(L + \mu) - 4\lambda}{s^2} . $$
它关于$\lambda$是线性的，其中$c(\mu) = 2(L - \mu)/s^2 = 2d/s = 2\sqrt{\beta}$，$c(L) = -2\sqrt{\beta}$。因此$c(\lambda)^2 \le 4\beta$在$[\mu, L]$上成立。若$c(\lambda)^2 = 4\beta$，则根为二重根$\pm\sqrt{\beta}$。否则，两根为$\frac12 \big( c(\lambda) \pm i \sqrt{4\beta - c(\lambda)^2} \big)$，其模的平方为$\frac14 \big( c(\lambda)^2 + 4\beta - c(\lambda)^2 \big) = \beta$。因此$\rho(T) = \sqrt{\beta} = d/s$，将$d$和$s$都除以$\sqrt{\mu}$，得$(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$。带$C_\varepsilon$的界由Gelfand公式得到；@exr:nest-heavy-ball-proof给出细节。
:::

在@fig:nest-spectral中，动量将特征值移离实轴，而梯度下降以其最佳步长$2/(\mu + L)$使其保持在@prop:gdes-optimal-step。

::: figure fig:nest-spectral {fig=c4-nest-spectral width=0.7}
$T$的特征值，其中$\mu = 1$，$L = 100$，$\alpha = \frac{4}{121}$，$\beta = \frac{81}{121}$，对应$\lambda$在$[1, 100]$中的$25$个取值（实心点）。它们以共轭对的形式，从$\lambda = 1$处的二重特征值$\frac{9}{11}$变到$\lambda = 100$处的$-\frac{9}{11}$。空心点是步长为$\frac{2}{101}$的梯度下降法的特征值，位于$[-\frac{99}{101}, \frac{99}{101}]$。实线圆的半径为$\frac{9}{11}$，单位圆为虚线。
:::

每降低一个十进制数量级的误差，重球法需要$\log 10 / \log \frac{11}{9} \approx 11.5$步，带最佳步长的梯度下降法需要$\log 10 / \log \frac{101}{99} \approx 115$步。当$\kappa$较大时，这两个因子约为$1 - 2/\sqrt{\kappa}$和$1 - 2/\kappa$：动量把$\kappa$换成了$\sqrt{\kappa}$。在$\kappa = 100$、从$(1, 1)$出发的谷中，重球法在$69$步内把$f$降到$10^{-6}$以下，而步长为$1/L$的梯度下降法需要$653$步（`TestCounts`）。当维数增大时，由下一节的下界@thm:nest-lower-strong可知，没有其他参数对$(\alpha, \beta)$能在$\mu$和$L$为任意常数的所有二次函数上都表现得更好。

## 一个重球法失效的函数

在二次函数中，矩阵$T$在每一步都相同。对于其他函数，该矩阵会变化，且每个矩阵的特征值无法控制乘积。Lessard、Recht 和 Packard 在一维情况下发现了一个例子[@lessard2016]。

::: proposition prop:nest-heavy-ball-fails (重球可能会循环) {lean="none: the claim needs a long analysis of the iterates on a piecewise quadratic function"}
设 $f : \mathbb{R} \to \mathbb{R}$ 为
$$ f(x) = \begin{cases} \frac{25}{2} x^2 , & x < 1 , \\ \frac12 x^2 + 24 x - 12 , & 1 \le x < 2 , \\ \frac{25}{2} x^2 - 24 x + 36 , & x \ge 2 . \end{cases} $$ {#eq:nest-lrp}
则$f$是强凸的，$\mu = 1$，是L-光滑的，$L = 25$，且$x^* = 0$。参数@eq:nest-heavy-ball-parameters为$\alpha = \frac19$和$\beta = \frac49$。用这些参数，重球法有一个周期为$3$的循环
$$ \frac{792}{1225} \;\to\; -\frac{2208}{1225} \;\to\; \frac{2592}{1225} \;\to\; \frac{792}{1225} \;\to\; \cdots $$
由$x_{-1} = \frac{2592}{1225}$和$x_0 = \frac{792}{1225}$可知，它并非从任意初始点收敛。采用步长$1/L$的梯度下降法可从任意初始点收敛。
:::

::: proof
导数在$x < 1$时为$f'(x) = 25x$，在$[1, 2)$上为$x + 24$，在$x \ge 2$时为$25x - 24$。各段在$1$和$2$处吻合，因此$f'$连续，斜率为$25$、$1$和$25$。因此$(f'(x) - f'(y))/(x - y) \in [1, 25]$对所有$x \ne y$成立。上界说明$f'$是Lipschitz的，常数为$25$。下界说明$f'(x) - x$单调不减，因此$f(x) - \frac12 x^2$是凸的。还有$f'(0) = 0$。由$\sqrt{L} = 5$和$\sqrt{\mu} = 1$得$\alpha = \frac{4}{36} = \frac19$和$\beta = (\frac46)^2 = \frac49$。

写$a = \frac{792}{1225}$、$b = -\frac{2208}{1225}$和$c = \frac{2592}{1225} \approx 2.116$。对于$x_k < 1$，步骤是$x_{k+1} = x_k - \frac{25}{9} x_k + \frac49 (x_k - x_{k-1}) = -\frac{12 x_k + 4 x_{k-1}}{9}$。

1. 由$(x_{k-1}, x_k) = (c, a)$得：$x_{k+1} = -\frac{12 \cdot 792 + 4 \cdot 2592}{9 \cdot 1225} = -\frac{19872}{9 \cdot 1225} = b$。
2. 由$(a, b)$得：$x_{k+1} = -\frac{12 \cdot (-2208) + 4 \cdot 792}{9 \cdot 1225} = \frac{23328}{9 \cdot 1225} = c$。
3. 由$(b, c)$，结合$c \ge 2$：$x_{k+1} = c - \frac{25c - 24}{9} + \frac49 (c - b) = \frac{-12c + 24 - 4b}{9} = \frac{-31104 + 29400 + 8832}{9 \cdot 1225} = \frac{7128}{9 \cdot 1225} = a$。

所以迭代值会永远重复$a, b, c$。对于梯度下降法，由@thm:gdes-strong-rate得$f(x_k) - f^* \le (1 - \frac{1}{25})^k (f(x_0) - f^*)$。
:::

从$x_0 = x_{-1} = 3.3$出发，迭代值经过大约$0.6465$、$-1.8024$、$2.1159$后趋近于同一个循环，而步长为$\frac{1}{25}$的梯度下降法收敛（`TestHeavyBallCycles`）。所以重球法的收敛速度只对二次函数成立，不能保证对强凸L-光滑函数类都成立。Nesterov的@sec:nest-method在动量到达的点处取梯度；作此改变后，对整个函数类都有加速。

::: check chk:nest-heavy-ball
设$f(x) = \frac12 \lambda x^2$，其中$\lambda > 0$，变量为一维，用步长$\alpha$和动量$\beta$运行重球法。写出$2 \times 2$迭代矩阵。对$\lambda = 4$、$\alpha = \frac14$、$\beta = \frac14$这三种情形，求其特征值和谱半径。与步长为$\frac14$的梯度下降法比较。
:::
