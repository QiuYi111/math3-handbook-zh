---
title: 强凸情形
---

对于$\mu$-强凸的$f$，梯度下降法的因子是$1 - 1/\kappa$（@thm:gdes-strong-rate），但采用$t_k$的方法只有界$1/k^2$。取由$\kappa$决定的常数动量，得到因子$1 - 1/\sqrt{\kappa}$。本节中$f$是$\mu$-强凸且 L-光滑的，$\kappa = L/\mu$，而$x^*$是极小值点。

## 动量恒定

::: algorithm alg:nest-agd-strong (采用常数动量的内斯特罗夫方法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$f$及其梯度，常数$L$和$\mu$，起始值$x_0$以及步数$n$。
1. 设$\beta = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$，其中$\kappa = L/\mu$，并$x = y = x_0$；记录$f(x)$
2. 对于$k = 0, 1, \dots, n - 1$：
3. | 集合 $x^+ = y - \nabla f(y)/L$
4. | 令$y = x^+ + \beta (x^+ - x)$和$x = x^+$；记录$f(x)$
5. 返回 $x$ 和记录
:::

在公式中，由$x_{-1} = x_0$，
$$ x_{k+1} = y_k - \frac1L \nabla f(y_k) , \qquad y_{k+1} = x_{k+1} + \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \big( x_{k+1} - x_k \big) . $$ {#eq:nest-agd-strong}
当$\kappa = 100$时，动量是$\beta = 9/11 \approx 0.818$；@thm:nest-heavy-ball-quadratic中的重球法用它的平方。函数`AGDStrong`在`examples/C4/accel/`中按该算法执行。其循环体是

```go file=examples/C4/accel/accel.go region=agd-strong
for i := range x {
    next := y[i] - g[i]/L
    y[i] = next + beta*(next-x[i]) // constant momentum
    x[i] = next
}
```

## 线性速率

::: theorem thm:nest-strong-rate (内斯特罗夫方法用于强凸函数的收敛速率) {lean="none: Mathlib has no convergence rates for accelerated methods"}
设$f$为$\mu$-强凸且L-光滑，最优解为$x^*$，从$x_{-1} = x_0$出发运行@eq:nest-agd-strong。则对每个$k \ge 0$
$$ f(x_k) - f^* \le \Big( 1 - \frac{1}{\sqrt{\kappa}} \Big)^k \Big( f(x_0) - f^* + \frac{\mu}{2} \lVert x_0 - x^* \rVert^2 \Big) . $$ {#eq:nest-strong-rate}
:::

内斯特罗夫用估计序列证明了这一速率［@nesterov2018，定理 2.2.3］。我们像@sec:nest-method中那样，用该方法的李雅普诺夫函数给出证明。记$q = 1/\sqrt{\kappa} = \sqrt{\mu/L}$，于是$\beta = (1 - q)/(1 + q)$和$q^2 = \mu/L$。令
$$ z_k = x_k + (\sqrt{\kappa} - 1)(x_k - x_{k-1}) , \qquad \Phi_k = f(x_k) - f^* + \frac{\mu}{2} \lVert z_k - x^* \rVert^2 . $$ {#eq:nest-strong-energy}
则$z_0 = x_0$，而$\Phi_0$是@eq:nest-strong-rate大括号中的数。由@eq:nest-agd-strong通过代入可得两个恒等式：
$$ (1 + q) y_k = x_k + q z_k , \qquad z_{k+1} = (1 - q) z_k + q y_k - \frac{q}{\mu} \nabla f(y_k) . $$ {#eq:nest-strong-identities}
第一个得到$x_k - y_k = q (y_k - z_k)$。@exr:nest-strong-rate-proof写出证明的代数过程。

::: proof
固定 $k$，写出 $y = y_k$、$z = z_k$ 和 $g = \nabla f(y)$。

Step 1. 充分下降条件@eq:cvxf-sufficient-decrease给出$f(x_{k+1}) \le f(y) - \frac{1}{2L} \lVert g \rVert^2$。

Step 2. 用第二个恒等式和$\lVert (1 - q) a + q b \rVert^2 = (1 - q) \lVert a \rVert^2 + q \lVert b \rVert^2 - q (1 - q) \lVert a - b \rVert^2$展开$\frac{\mu}{2} \lVert z_{k+1} - x^* \rVert^2$，其中$a = z - x^*$和$b = y - x^*$。项$\frac{q^2}{2\mu} \lVert g \rVert^2 = \frac{1}{2L} \lVert g \rVert^2$与第1步的项抵消，交叉项为$-q \langle g, (y - x^*) + (1 - q)(z - y) \rangle$。

Step 3. 在$y$处向$x^*$使用强凸性@eq:cvxf-strong-lower，把$-q \langle g, y - x^* \rangle$界为$q (f^* - f(y)) - \frac{q\mu}{2} \lVert y - x^* \rVert^2$。由第一个恒等式以及向$x_k$使用凸性，得$-q(1 - q) \langle g, z - y \rangle = (1 - q) \langle g, x_k - y \rangle \le (1 - q)(f(x_k) - f(y))$。

将三步相加。数值$f(y)$和$\lVert y - x^* \rVert^2$中的项消去，且
$$ \Phi_{k+1} \le (1 - q) \Phi_k - \frac{\mu}{2} q (1 - q) \lVert z - y \rVert^2 \le (1 - q) \Phi_k . $$
所以 $f(x_k) - f^* \le \Phi_k \le (1 - q)^k \Phi_0$。
:::

## 步数计数

由于$1 - q \le e^{-q}$，一旦$k \ge \sqrt{\kappa} \log(\Phi_0/\varepsilon)$，界@eq:nest-strong-rate就低于$\varepsilon$。梯度下降需要约$\kappa \log(1/\varepsilon)$步（@cor:gdes-iteration-count）。由@thm:nest-lower-strong可知，任何一阶方法所需的步数都不少于常数倍的$\sqrt{\kappa} \log(1/\varepsilon)$，因此@alg:nest-agd-strong在相差常数因子的意义下是最优的。

在从$(1, 1)$出发的谷底$\frac12 (x^2 + 100 y^2)$上，该方法经过$84$步后达到$f < 10^{-6}$，其中带有$\Phi_0 = 51.5$的界从$k = 169$起低于$10^{-6}$。步长为$1/L$的梯度下降需要$653$步（`TestCounts`）。

对于$\kappa = 10$、$100$、$1000$和$10^4$，梯度下降需要$63$、$653$、$6558$和$65609$步，而Nesterov方法需要$23$、$84$、$275$和$880$步（`TestCountsKappa`、@fig:nest-counts）。条件数百倍时，梯度下降的步数约增加百倍，而Nesterov方法的步数约增加十倍。

::: figure fig:nest-counts {fig=c4-nest-counts width=0.85}
从$(1, 1)$出发在$\frac12 (x^2 + \kappa y^2)$上达到$f(x_k) < 10^{-6}$所需的步数，随$\kappa$的变化曲线，使用对数坐标轴。以步长$1/L$的梯度下降位于斜率为$1$的直线上，以恒定动量@alg:nest-agd-strong的Nesterov方法位于斜率接近$\frac12$的直线附近。
:::

## 估计序列

Nesterov通过另一条思路发现了该方法[@nesterov2018，第2.2节]。对$f$的一个**估计序列**是满足$\lambda_k \to 0$的函数序列$\phi_k$，使得
$$ \phi_k(x) \le (1 - \lambda_k) f(x) + \lambda_k \phi_0(x) \qquad \text{for all } x \text{ and } k . $$ {#eq:nest-estimate}
如果一种方法保持$f(x_k) \le \min \phi_k$，则
$$ f(x_k) \le \phi_k(x^*) \le (1 - \lambda_k) f^* + \lambda_k \phi_0(x^*) , $$
所以$f(x_k) - f^* \le \lambda_k \big( \phi_0(x^*) - f^* \big)$。Nesterov将$\phi_k$构造为二次函数，每个都是$\phi_{k-1}$与新点处下界@eq:cvxf-strong-lower的混合，并且他选择这些点使得$f(x_k) \le \min \phi_k$始终成立。取$\phi_0(x) = f(x_0) + \frac{\mu}{2} \lVert x - x_0 \rVert^2$和$\lambda_k = (1 - 1/\sqrt{\kappa})^k$时，这给出@eq:nest-strong-rate。

::: check chk:nest-strong
设$\kappa = 400$。给出@alg:nest-agd-strong的动量$\beta$和@thm:nest-strong-rate的因子$1 - 1/\sqrt{\kappa}$。要按因子$10^{-6}$缩小$\Phi_0$，这个界需要多少步？与梯度下降的因子$1 - 1/\kappa$相比如何？
:::
