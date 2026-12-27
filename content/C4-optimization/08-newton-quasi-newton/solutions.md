---
title: 答案与解法
---

## 自我检测

::: answer chk:qnwt-newton
这里 $\nabla f(x, y) = (4x^3, 2y)$ 和 $\nabla^2 f(x, y) = \operatorname{diag}(12x^2, 2)$。在 $(1, 1)$ 处，梯度是 $(4, 2)$，海森矩阵是 $\operatorname{diag}(12, 2)$，因此牛顿步是 $p = (-\frac{4}{12}, -\frac22) = (-\frac13, -1)$，且 $x_1 = (\frac23, 0)$。在满足 $x \ne 0$ 的点 $(x, 0)$ 处，第一个坐标的步长是 $-4x^3 / (12x^2) = -\frac{x}{3}$，第二个坐标不变，仍为 $0$。所以对 $k \ge 1$，有 $x_{k+1} = \frac23 x_k$ 和 $x_k = ((\frac23)^k, 0)$。误差 $\lVert x_k - 0 \rVert = (\frac23)^k$ 每步缩小固定的倍数 $\frac23$：这是线性收敛，不是二次收敛。海森矩阵在每个球上都是利普希茨的，所以这个假设成立。不成立的假设是带 $\mu > 0$ 的 $\nabla^2 f(x^*) \succeq \mu I$：这里 $\nabla^2 f(0) = \operatorname{diag}(0, 2)$ 是奇异的。在第一个坐标上，模型拟合的是 $x^4$，它在极小值点的曲率为零，所以每步只前进三分之一。
:::

::: answer chk:qnwt-damped
这里 $f'(x) = 1 - \frac1x$ 和 $f''(x) = \frac{1}{x^2}$。在 $x_0 = 3$ 处得到 $f'(3) = \frac23$ 和 $f''(3) = \frac19$，所以牛顿步为 $p = -f'(3) / f''(3) = -6$，且 $\lambda(x_0)^2 = f'(3)^2 / f''(3) = \frac49 \cdot 9 = 4$，因此 $\lambda(x_0) = 2$。回溯从 $t = 1$ 开始，在点 $3 - 6 = -3$ 处，有 $f = +\infty$，所以测试失败。步长 $t = \frac12$ 得到点 $0$，此时仍有 $f = +\infty$。步长 $t = \frac14$ 得到 $x_1 = \frac32$。测试要求 $f(\frac32) \le f(3) - \alpha t \lambda^2 = f(3) - \frac14 \cdot \frac14 \cdot 4 = f(3) - \frac14$。由于 $f(3) = 3 - \log 3 \approx 1.901388$ 且 $f(\frac32) = \frac32 - \log \frac32 \approx 1.094535 \le 1.651388$，线搜索接受 $t = \frac14$。在 $x_1 = \frac32$ 处得到 $f'(x_1) = \frac13$ 和 $f''(x_1) = \frac49$，所以 $\lambda(x_1)^2 = \frac19 \cdot \frac94 = \frac14$ 和 $\frac12 \lambda(x_1)^2 = 0.125$。最优解是 $x^* = 1$，对应值为 $f^* = 1$，因此真实间隙为 $f(x_1) - f^* \approx 0.094535$。估计值 $\frac12 \lambda^2$ 比实际大约 $30$ 百分比，但大小正确。它所花费的成本不超过牛顿步本身，且无需计算 $f^*$ 的值。
:::

::: answer chk:qnwt-modified
这里$g = (-1.5, -2)$、$\lVert g \rVert = 2.5$和$B = \operatorname{diag}(1, 4)$。由于$\lVert p^U \rVert = 0.856 \ge 0.5 = \Delta$，狗腿法取Cauchy点$p^C = -0.5 \, g / 2.5 = (0.3, 0.4)$。其模型值为$g^{\mathsf T} p^C + \frac12 (p^C)^{\mathsf T} B p^C = -1.25 + 0.365 = -0.885$。下降量$0.885$大于@eq:qnwt-cauchy-decrease的界$\frac12 \cdot 2.5 \cdot \min(0.5, 2.5/4) = 0.625$。
:::

::: answer chk:qnwt-bfgs
由@eq:qnwt-bfgs-b得$b_{k+1} = 2 - 4/2 + 9/3 = 3 = y_k / s_k$。由带$\sigma_k = \frac13$和$h_k = \frac12$的@eq:qnwt-bfgs-h得$h_{k+1} = (1 - 1)^2 \cdot \frac12 + \frac13 = \frac13 = 1 / b_{k+1}$。若$y_k = -1$，则$b_{k+1} = 2 - 2 - 1 = -1 < 0$：$-f'(x_{k+1}) / b_{k+1}$会向上走。曲率条件@eq:qnwt-curvature给出$s_k y_k > 0$，从而避免这种情况。
:::

::: answer chk:qnwt-lbfgs
这里$\sigma_1 = \frac12$和$\gamma = 2/5$。第一个循环得到$a_1 = \frac12 s_1^{\mathsf T} g = \frac12$和$q_0 = (1, 1) - \frac12 (2, 1) = (0, \frac12)$。然后得到$r_0 = (0, 0.2)$、$\sigma_1 y_1^{\mathsf T} r_0 = 0.1$和$r_1 = (0, 0.2) + 0.4 \, (1, 0) = (0.4, 0.2)$。显式地，$V = I - \sigma_1 y_1 s_1^{\mathsf T}$的行是$(0, 0)$和$(-\frac12, 1)$，而$H = 0.4 \, V^{\mathsf T} V + \frac12 s_1 s_1^{\mathsf T}$的行是$(0.6, -0.2)$和$(-0.2, 0.4)$。所以$H g = (0.4, 0.2) = r_1$，且$H y_1 = (1, 0) = s_1$符合割线方程的要求。
:::

::: answer chk:qnwt-gauss-newton
在$x_0 = 1$处，有$r = (-3, -1)$和$J = (2, 1)^{\mathsf T}$，所以$J^{\mathsf T} J = 5$和$J^{\mathsf T} r = -7$。高斯-牛顿步为$d = 7/5$，得到$x_1 = 2.4$，此时$f = \frac12 (1.76^2 + 0.4^2) = 1.6288$。莱文伯格-马夸特步为$d = 7/(5 + 5) = 0.7$，得到$x_1 = 1.7$，此时$f = \frac12 (1.11^2 + 0.3^2) = 0.66105$。两者都使$f(1) = 5$减小；这里较短的步使它减小得更多，因为高斯-牛顿步冲过了$x^* = 2$。在$x^* = 2$处残差为零，所以在@thm:qnwt-gauss-newton的条件下$\nu = 0$成立，收敛是二次的。
:::

::: answer chk:qnwt-link-systems
这里$f'(x) = x^3 - 1$和$f''(x) = 3x^2$成立，最小值点为$x^* = 1$。过$f'$的割线连接$f'(2) = 7$和$f'(1.5) = 2.375$，斜率为$9.25$，因此$x_2 = 1.5 - 2.375/9.25 \approx 1.2432$。从$1.5$出发的牛顿步使用$f''(1.5) = 6.75$，得到$1.5 - 2.375/6.75 \approx 1.1481$，更接近$1$。针对$n = 10^5$的稠密BFGS矩阵有$n^2 = 10^{10}$个元素，占$8 \cdot 10^{10}$字节，即$80$GB（利用对称性可减半）。采用$m = 10$的L-BFGS存储$2mn = 2 \cdot 10^6$个数值，占$16$MB。
:::

## 练习题

::: solution exr:qnwt-one-step
这里$f'(x) = 4x^3 - 3$和$f''(x) = 12x^2$，所以$x_1 = 1 - 1/12 = 11/12 \approx 0.91667$。最小值点为$x^* = (3/4)^{1/3} \approx 0.90856$，误差从$0.091$降到$0.0081$。函数值从$f(1) = -2$降到$f(11/12) = 14641/20736 - 11/4 \approx -2.04393$，接近$f^* \approx -2.04426$。由$x_0 = 0$得$f''(0) = 0$：模型是线性的，没有最小值点，牛顿步无定义。由$x_0 = -1$得迭代值$-5/12$、$1.1622$、$0.9599$、$0.91126$、$0.90857$。在$0$附近，曲率$12x^2$很小，所以第二步很长。之后的收敛是二次的。
:::

::: solution exr:qnwt-quadratic-one-step
这里 $\nabla f(x) = Ax - b$ 和 $\nabla^2 f(x) = A$。所以 $x_1 = x_0 - A^{-1}(A x_0 - b) = A^{-1} b = x^*$。第7章的下界对模型 @def:nest-first-order-model 的方法成立，其迭代点位于 $x_0$ 加上到目前为止的梯度张成空间内。牛顿步适用于 $A^{-1}$，这通常不在该张成空间中。它需要约 $n^3/3$ 次浮点运算的因式分解，因此一步与梯度步不可比。
:::

::: solution exr:qnwt-decrement-quadratic
由@def:qnwt-decrement得$\lambda(x)^2 = (Ax - b)^{\mathsf T} A^{-1} (Ax - b) = \lVert Ax - b \rVert_{A^{-1}}^2$。由于$Ax - b = A(x - x^*)$，所以这等于$(x - x^*)^{\mathsf T} A (x - x^*)$。另外$f(x) - f^* = \frac12 (x - x^*)^{\mathsf T} A (x - x^*)$，因为对于以$x^*$为最小值点的二次函数，$f(x) = f^* + \frac12 (x - x^*)^{\mathsf T} A (x - x^*)$成立。所以$\lambda(x)^2/2 = f(x) - f^*$：模型是精确的。
:::

::: solution exr:qnwt-sqrt-diverge
我们有$f'(x) = x (1 + x^2)^{-1/2}$和$f''(x) = (1 + x^2)^{-3/2}$，所以$x - f'(x)/f''(x) = x - x(1 + x^2) = -x^3$。因此$\lvert x_k \rvert = \lvert x_0 \rvert^{3^k}$。当$\lvert x_0 \rvert < 1$时，迭代点收敛到$x^* = 0$，收敛阶为$3$，因为$\lvert x_{k+1} \rvert = \lvert x_k \rvert^3$。当$\lvert x_0 \rvert = 1$时，它们在$1$和$-1$之间循环；当$\lvert x_0 \rvert > 1$时，它们发散。

由$x_0 = 2$可知，牛顿步为$p = -2 - 8 = -10$和$\lambda^2 = -f'(2) p = 20/\sqrt5 \approx 8.944$，且$f(2) = \sqrt5 \approx 2.236$。线搜索拒绝$t = 1$（$f(-8) \approx 8.06$）和$t = \frac12$（$f(-3) \approx 3.16 > 2.236 - 1.118$）。它接受$t = \frac14$：$f(-0.5) \approx 1.118 \le 2.236 - 0.559$。从$-0.5$出发，到$0.125$的完整步通过检验，之后的完整步也都通过。于是迭代点以$3$阶收敛。该函数在$\mathbb{R}$上是凸的，但不是强凸的，所以@thm:qnwt-damped不适用；线搜索依然有效。
:::

::: solution exr:qnwt-bfgs-positive-b
写 $B = B_k$、$s = s_k$、$y = y_k$。对于 $z \ne 0$，@eq:qnwt-bfgs-b给出
$$ z^{\mathsf T} B_{k+1} z = \Bigl( z^{\mathsf T} B z - \frac{(s^{\mathsf T} B z)^2}{s^{\mathsf T} B s} \Bigr) + \frac{(y^{\mathsf T} z)^2}{y^{\mathsf T} s} . $$
由$\langle u, v \rangle = u^{\mathsf T} B v$的柯西-施瓦茨不等式得$(s^{\mathsf T} B z)^2 \le (s^{\mathsf T} B s)(z^{\mathsf T} B z)$。因此括号内的表达式至少为$0$，并且仅当$z = c s$且$c \ne 0$时等于$0$。此时最后一项为$c^2 (y^{\mathsf T} s)^2 / (y^{\mathsf T} s) = c^2 y^{\mathsf T} s > 0$。其余情况下，最后一项至少为$0$，而括号内为正。所以$z^{\mathsf T} B_{k+1} z > 0$。反之，若$B_{k+1}$正定，且$B_{k+1} s = y$且$s \ne 0$，则$s^{\mathsf T} y = s^{\mathsf T} B_{k+1} s > 0$。
:::

::: solution exr:qnwt-secant-one-dim
在一元情况下，$B_{k+1}$是一个数$b_{k+1}$，而@eq:qnwt-secant确定了它：$b_{k+1} = (f'(x_{k+1}) - f'(x_k))/(x_{k+1} - x_k)$。单位步长为
$$ x_{k+2} = x_{k+1} - f'(x_{k+1}) \frac{x_{k+1} - x_k}{f'(x_{k+1}) - f'(x_k)} , $$
对函数$f'$而言，它就是@eq:nle-secant。将@thm:nle-secant-order用于$f'$。在$x^*$附近，它要求$f'$二次连续可微，即要求$f$属于$C^3$。它要求$\lvert f'' \rvert \ge m > 0$和$\lvert f''' \rvert \le M$在$x^*$附近的一个区间$I$上成立，并要求起点在$I$中，且满足$\frac{M}{2m} \max(\lvert e_0 \rvert, \lvert e_1 \rvert) < 1$。在满足$f''(x^*) > 0$的最小值点处，这些条件在小区间上成立，收敛阶为$(1 + \sqrt5)/2$。
:::

::: solution exr:qnwt-sr1
1. $B_{k+1} s_k = B_k s_k + v (v^{\mathsf T} s_k)/(v^{\mathsf T} s_k) = B_k s_k + v = y_k$.
2. 如果$(B_k + c u u^{\mathsf T}) s_k = y_k$，则$c (u^{\mathsf T} s_k) u = v$。如果$v \ne 0$，则$u = \alpha v$对于某个$\alpha \ne 0$成立，且$c \alpha^2 (v^{\mathsf T} s_k) v = v$得出$c \alpha^2 = 1/(v^{\mathsf T} s_k)$。所以$c u u^{\mathsf T} = v v^{\mathsf T} / (v^{\mathsf T} s_k)$。
3. 在一元情况下，只要$y_k \ne b_k s_k$成立，割线斜率$b_{k+1} = b_k + (y_k - b_k s_k)^2 / ((y_k - b_k s_k) s_k) = y_k/s_k$。例如，$b_k = 1$、$s_k = 1$和$y_k = 2$给出$b_{k+1} = 1 + 1/1 = 2$。在二元情况下，取$B_k = I$、$s_k = (1, 0)$和$y_k = (\frac12, 2)$。于是$s_k^{\mathsf T} y_k = \frac12 > 0$、$v = (-\frac12, 2)$和$v^{\mathsf T} s_k = -\frac12$，因此
$$ B_{k+1} = I - 2 v v^{\mathsf T} = \begin{bmatrix} 1/2 & 2 \\ 2 & -7 \end{bmatrix} , $$
其行列式为$-7.5 < 0$。它是不定的，尽管$s_k^{\mathsf T} y_k > 0$。这是因为$v^{\mathsf T} s_k < 0$。
:::

::: solution exr:qnwt-gn-exp
$J(x)$的第$i$行是$(e^{x_2 t_i}, \, x_1 t_i e^{x_2 t_i})$。在$(1, 0)$处，它是$(1, t_i)$，且$r_i = 1 - y_i$。$r_i(x + d)$的线性模型是$(1 + d_1) + d_2 t_i - y_i$。因此Gauss-Newton步最小化$\sum_i (a + b t_i - y_i)^2$，其中$a = 1 + d_1$、$b = d_2$，而$x_1 = (a, b)$是数据的回归直线。取$\sum t_i = 45$、$\sum t_i^2 = 285$、$\sum y_i \approx 5.07874$和$\sum t_i y_i \approx 7.39011$，
$$ J^{\mathsf T} J = \begin{bmatrix} 10 & 45 \\ 45 & 285 \end{bmatrix} , \qquad J^{\mathsf T} r \approx \begin{bmatrix} 4.92126 \\ 37.60989 \end{bmatrix} , $$
所以$d \approx (0.35138, -0.18745)$和$x_1 \approx (1.35138, -0.18745)$，其中$f$从$3.149$降到$0.604$。从$(1, -1)$出发，模型$e^{-t}$在$t \ge 2$时接近$0$。线性模型用$e^{x_2 t}(1 + t d_2)$代替$e^{(x_2 + d_2) t}$，只有在$t \lvert d_2 \rvert$较小时才准确。这一步要求$d_2 \approx 1.6$，所以当$t = 9$时模型严重偏离，新点呈增长的指数形式。
:::

::: solution exr:qnwt-affine-decrement
1. 记$H = \nabla^2 f(x)$，则$\nabla g(y) = A^{\mathsf T} \nabla f(x)$且$\nabla^2 g(y) = A^{\mathsf T} H A$。所以$\lambda_g(y)^2 = \nabla f^{\mathsf T} A (A^{\mathsf T} H A)^{-1} A^{\mathsf T} \nabla f = \nabla f^{\mathsf T} H^{-1} \nabla f = \lambda_f(x)^2$。
2. 由@prop:qnwt-affine-invariance的证明可知，牛顿步满足$q = A^{-1} p$，所以对所有$t$都有$g(y + tq) = f(x + tp)$。Armijo检验$f(x + tp) \le f(x) - \alpha t \lambda^2$是对$g$的同一不等式，因为$\lambda$相同。因此线搜索接受相同的$t$，停止检验$\lambda^2/2 \le \varepsilon$也相同，由归纳法得$x_k = A y_k + b$。
3. 不能：$\lVert \nabla g(y) \rVert = \lVert A^{\mathsf T} \nabla f(x) \rVert$，它一般不等于$\lVert \nabla f(x) \rVert$。对每个$f$都成立，需要对所有$v$都有$\lVert A^{\mathsf T} v \rVert = \lVert v \rVert$，即$A$是正交的。
:::

::: solution exr:qnwt-local-quadratic-proof
写出$e = x_k - x^*$和$A_k = \nabla^2 f(x_k)$，并假设$x_k \in \bar B$，所以$\lVert e \rVert \le \mu / (2L)$。对于对称矩阵$A$和单位向量$v$，我们有$\lvert v^{\mathsf T} A v \rvert \le \lVert A \rVert$。$x_k$和$x^*$均位于$\bar B$中，因此对于每个单位向量$v$
$$ v^{\mathsf T} A_k v = v^{\mathsf T} \nabla^2 f(x^*) v + v^{\mathsf T} \big( A_k - \nabla^2 f(x^*) \big) v \ge \mu - L \lVert e \rVert \ge \frac{\mu}{2} . $$
所以$A_k \succeq \frac{\mu}{2} I$。于是$A_k$可逆，在$x_k$处的牛顿步有定义，且$\lVert A_k^{-1} \rVert \le \frac{2}{\mu}$，因为$A_k^{-1}$的特征值位于$(0, \frac{2}{\mu}]$。

球$\bar B$是凸的，因此从$x^*$到$x_k$的线段位于$\bar B$内。由于$\nabla f(x^*) = 0$，微积分基本定理给出$\nabla f(x_k) = \int_0^1 \nabla^2 f(x^* + s e) \, e \, ds$。因此
$$ x_{k+1} - x^* = e - A_k^{-1} \nabla f(x_k) = A_k^{-1} \int_0^1 \big( A_k - \nabla^2 f(x^* + s e) \big) e \, ds . $$
点$x^* + s e$到$x_k$的距离为$(1 - s) \lVert e \rVert$，所以Lipschitz条件给出被积函数的范数不超过$L (1 - s) \lVert e \rVert^2$。该积分的范数至多为$L \lVert e \rVert^2 \int_0^1 (1 - s) \, ds = \frac{L}{2} \lVert e \rVert^2$。由$\lVert A_k^{-1} \rVert \le \frac{2}{\mu}$得
$$ \lVert x_{k+1} - x^* \rVert \le \frac{2}{\mu} \cdot \frac{L}{2} \lVert e \rVert^2 = \frac{L}{\mu} \lVert x_k - x^* \rVert^2 , $$
这就是@eq:qnwt-quadratic。

现在令$x_0 \in \bar B$，并设$r_k = \frac{L}{\mu} \lVert x_k - x^* \rVert$。用归纳法证明：对所有$k$，$x_k \in \bar B$成立。若$x_k \in \bar B$，则$r_k \le \frac12$，且由@eq:qnwt-quadratic得$\lVert x_{k+1} - x^* \rVert \le r_k \lVert x_k - x^* \rVert \le \frac12 \lVert x_k - x^* \rVert$，所以$x_{k+1} \in \bar B$。给@eq:qnwt-quadratic乘以$\frac{L}{\mu}$，得到$r_{k+1} \le r_k^2$。由归纳假设$r_k \le r_0^{2^k}$，再结合$r_0 \le \frac12$得$r_k \le 2^{-2^k}$。
:::

::: solution exr:qnwt-damped-proof
固定步长$k$，记$x = x_k$、$g = \nabla f(x)$、$H = \nabla^2 f(x)$和$p = -H^{-1} g$，于是$\lambda^2 = g^{\mathsf T} H^{-1} g = p^{\mathsf T} H p$和$g^{\mathsf T} p = -\lambda^2$。$H^{-1}$的特征值位于$[\frac1M, \frac1\mu]$内，所以
$$ \frac{\lVert g \rVert^2}{M} \le \lambda^2 \le \frac{\lVert g \rVert^2}{\mu} , \qquad \lVert p \rVert \le \frac{\lVert g \rVert}{\mu} , \qquad \lVert p \rVert^2 \le \frac{p^{\mathsf T} H p}{\mu} = \frac{\lambda^2}{\mu} . $$
若$g = 0$，则$p = 0$，检验接受$t = 1$，且两部分均成立。因此假设$g \ne 0$。

第一部分。由界$\nabla^2 f \preceq M I$，如同下降引理（@thm:cvxf-descent-lemma）中那样，得
$$ f(x + t p) \le f(x) + t g^{\mathsf T} p + \frac{M}{2} t^2 \lVert p \rVert^2 \le f(x) - t \lambda^2 + \frac{M}{2\mu} t^2 \lambda^2 . $$
当$t \le 2 (1 - \alpha) \mu / M$时，右边至多为$f(x) - \alpha t \lambda^2$。由于$\alpha < \frac12$，这对每个$t \le \mu / M$都成立。所以线搜索会停止。若它接受$t = 1$，则$t \ge \beta \mu / M$。否则，最后一个被拒绝的$t / \beta$大于$\mu / M$，所以同样有$t > \beta \mu / M$。被接受的步长给出
$$ f(x_{k+1}) \le f(x) - \alpha t \lambda^2 \le f(x) - \alpha \beta \frac{\mu}{M} \cdot \frac{\lVert g \rVert^2}{M} \le f(x) - \alpha \beta \eta^2 \frac{\mu}{M^2} = f(x) - \gamma $$
当$\lVert g \rVert \ge \eta$时。

第二部分：设$\lVert g \rVert < \eta$，并令$\varphi(t) = f(x + t p)$。则有$\varphi(0) = f(x)$、$\varphi'(0) = g^{\mathsf T} p = -\lambda^2$和$\varphi''(t) = p^{\mathsf T} \nabla^2 f(x + t p) \, p$。对于$t \ge 0$，Lipschitz条件给出
$$ \varphi''(t) \le p^{\mathsf T} H p + \lVert \nabla^2 f(x + t p) - H \rVert \, \lVert p \rVert^2 \le \lambda^2 + t L \lVert p \rVert^3 \le \lambda^2 + t \frac{L \lambda^3}{\mu^{3/2}} . $$
两次从$0$积分得到$\varphi'(t) \le -\lambda^2 + t \lambda^2 + t^2 \frac{L \lambda^3}{2 \mu^{3/2}}$，然后
$$ \varphi(1) \le f(x) - \frac{\lambda^2}{2} + \frac{L \lambda^3}{6 \mu^{3/2}} . $$
$t = 1$的测试要求$\varphi(1) \le f(x) - \alpha \lambda^2$。根据上述上界，当$\frac{L \lambda^3}{6 \mu^{3/2}} \le (\frac12 - \alpha) \lambda^2$时成立，即当$\lambda \le 3 (1 - 2\alpha) \mu^{3/2} / L$时成立。这是正确的，因为
$$ \lambda \le \frac{\lVert g \rVert}{\sqrt{\mu}} < \frac{\eta}{\sqrt{\mu}} \le 3 (1 - 2\alpha) \frac{\mu^2}{L \sqrt{\mu}} = 3 (1 - 2\alpha) \frac{\mu^{3/2}}{L} . $$
所以线搜索采用 $t = 1$ 和 $x_{k+1} = x + p$。由于 $g + H p = 0$，
$$ \nabla f(x + p) = \nabla f(x + p) - g - H p = \int_0^1 \big( \nabla^2 f(x + s p) - H \big) p \, ds , $$
被积函数的范数至多为 $L s \lVert p \rVert^2$。因此 $\lVert \nabla f(x_{k+1}) \rVert \le \frac{L}{2} \lVert p \rVert^2 \le \frac{L}{2\mu^2} \lVert g \rVert^2$。乘以 $\frac{L}{2\mu^2}$ 得到第2部分的平方上界。由于 $\eta \le \mu^2 / L$，故有 $\frac{L}{2\mu^2} \lVert g \rVert < \frac12$，所以 $\lVert \nabla f(x_{k+1}) \rVert < \frac12 \lVert g \rVert < \eta$。

计数。函数$f$是强凸的，因此由@eq:cvxf-strong-lower可知，当$\lVert x \rVert$很大时，它至少以$\frac{\mu}{2} \lVert x \rVert^2$的速度增长，并且存在最小值点，其值为$f^*$。由第2部分可知，一旦$\lVert \nabla f(x_k) \rVert < \eta$成立，此性质对所有后续步骤依然成立。因此，具有$\lVert \nabla f(x_k) \rVert \ge \eta$的步骤是$k = 0, \dots, K - 1$，其中$K \ge 0$为某个常数。由第1部分可知，每个这样的步骤至少使$f$减少$\gamma$，所以$K \gamma \le f(x_0) - f(x_K) \le f(x_0) - f^*$，且$K \le (f(x_0) - f^*) / \gamma$。

对于$l \ge 0$代入$r_l = \frac{L}{2\mu^2} \lVert \nabla f(x_{K + l}) \rVert$。然后由第2部分得$r_0 < \frac12$和$r_{l+1} \le r_l^2$，所以$r_l < 2^{-2^l}$。由@eq:cvxf-pl得，
$$ f(x_{K + l}) - f^* \le \frac{1}{2\mu} \lVert \nabla f(x_{K + l}) \rVert^2 = \frac{1}{2\mu} \Big( \frac{2\mu^2}{L} \Big)^2 r_l^2 = \varepsilon_0 \, r_l^2 < \varepsilon_0 \, 2^{-2^{l+1}} . $$
右边至多为$\varepsilon$当$2^{l+1} \ge \log_2 (\varepsilon_0 / \varepsilon)$，即当$l \ge \log_2 \log_2 (\varepsilon_0 / \varepsilon) - 1$。条件$\varepsilon \le \varepsilon_0 / 2$使得$\log_2 \log_2 (\varepsilon_0 / \varepsilon) \ge 0$。现在设$k$至少为数@eq:qnwt-count。则$k \ge K$，且$l = k - K \ge \log_2 \log_2 (\varepsilon_0 / \varepsilon)$，所以$f(x_k) - f^* \le \varepsilon$。
:::

::: solution exr:qnwt-wolfe-exists-proof
设 $\varphi(t) = f(x + tp)$。它在区间上连续可微，且具有 $\varphi'(t) = \nabla f(x + tp)^{\mathsf T} p$ 和 $\varphi'(0) < 0$。设 $\ell(t) = \varphi(0) + c_1 t \varphi'(0)$ 和 $h = \varphi - \ell$。

第一步：我们有$h(0) = 0$和$h'(0) = (1 - c_1) \varphi'(0) < 0$，所以存在$\delta > 0$，在$(0, \delta]$上满足$h < 0$。由于$\varphi$有下界且$\ell(t) \to -\infty$，因此$h(T) > 0$对某个$T > \delta$成立。由介值定理可知集合$Z = \{ t > 0 : h(t) = 0 \}$非空。它是一个闭集，并位于$(\delta, \infty)$内，因此存在最小元素$t'$。在$(0, t')$上函数$h$没有零点且$h(\delta) < 0$，所以在$(0, t')$上$h < 0$成立。

步骤2. 根据中值定理，存在$t'' \in (0, t')$使得
$$ \varphi'(t'') = \frac{\varphi(t') - \varphi(0)}{t'} = \frac{\ell(t') - \varphi(0)}{t'} = c_1 \varphi'(0) . $$
由于$c_1 < c_2$和$\varphi'(0) < 0$，得到$c_2 \varphi'(0) < \varphi'(t'') < 0$，所以$\lvert \varphi'(t'') \rvert < c_2 \lvert \varphi'(0) \rvert$。

第3步：在$t''$处，强沃尔夫条件严格成立：$h(t'') < 0$由第1步得出，且$\lvert \varphi'(t'') \rvert < c_2 \lvert \varphi'(0) \rvert$由第2步得出。函数$h$和$\lvert \varphi' \rvert$是连续的，因此存在$\varepsilon > 0$，使得在$(t'' - \varepsilon, t'' + \varepsilon) \subset (0, t')$上两个严格不等式均成立。每个这样的$t$也满足沃尔夫条件，因为$\varphi'(t) \ge -\lvert \varphi'(t) \rvert \ge -c_2 \lvert \varphi'(0) \rvert = c_2 \varphi'(0)$。
:::

::: solution exr:qnwt-two-loop-proof
写$V_i = I - \sigma_i y_i s_i^{\mathsf T}$、$H^{(0)} = \gamma I$和$H^{(i)} = V_i^{\mathsf T} H^{(i-1)} V_i + \sigma_i s_i s_i^{\mathsf T}$用于$i = 1, \dots, m$，使得$H = H^{(m)}$。将$W_i = V_{i+1} V_{i+2} \cdots V_m$代入$0 \le i \le m$，配合$W_m = I$，使得$V_i W_i = W_{i-1}$。

展开法。我们通过向下归纳于$j$来证明
$$ H = W_j^{\mathsf T} H^{(j)} W_j + \sum_{i=j+1}^m \sigma_i W_i^{\mathsf T} s_i s_i^{\mathsf T} W_i . $$
对于$j = m$这是$H = H^{(m)}$。如果它对$j$成立，将$H^{(j)} = V_j^{\mathsf T} H^{(j-1)} V_j + \sigma_j s_j s_j^{\mathsf T}$代入其中，并使用$V_j W_j = W_{j-1}$。这得到了对$j - 1$的结论。对于$j = 0$，
$$ H g = W_0^{\mathsf T} (\gamma W_0 g) + \sum_{i=1}^m \sigma_i (s_i^{\mathsf T} W_i g) \, W_i^{\mathsf T} s_i . $$

第一个循环。我们展示 $q_i = W_i g$ 和 $a_i = \sigma_i s_i^{\mathsf T} W_i g$ 对于 $i = m, \dots, 1$，以及 $q_0 = W_0 g$。首先 $q_m = g = W_m g$。如果 $q_i = W_i g$，那么 $a_i = \sigma_i s_i^{\mathsf T} q_i = \sigma_i s_i^{\mathsf T} W_i g$，并且
$$ q_{i-1} = q_i - \sigma_i y_i (s_i^{\mathsf T} q_i) = V_i q_i = V_i W_i g = W_{i-1} g . $$
因此 $H g = W_0^{\mathsf T} (\gamma q_0) + \sum_{i=1}^m a_i W_i^{\mathsf T} s_i$。

第二个循环。由于$V_j^{\mathsf T} r = r - \sigma_j (y_j^{\mathsf T} r) s_j$，第二个循环是$r_j = V_j^{\mathsf T} r_{j-1} + a_j s_j$。我们对$j$进行归纳证明，
$$ r_j = V_j^{\mathsf T} \cdots V_1^{\mathsf T} (\gamma q_0) + \sum_{i=1}^j a_i V_j^{\mathsf T} \cdots V_{i+1}^{\mathsf T} s_i . $$
对于$j = 0$这是$r_0 = \gamma q_0$。将$V_j^{\mathsf T}$应用于$r_{j-1}$的公式，并加上$a_j s_j$，得到$r_j$的公式。对于$j = m$我们有$V_m^{\mathsf T} \cdots V_1^{\mathsf T} = W_0^{\mathsf T}$和$V_m^{\mathsf T} \cdots V_{i+1}^{\mathsf T} = W_i^{\mathsf T}$。所以$r_m = H g$。

计数如下。给定$\sigma_i$和$\gamma$后，第一轮循环的一步中，计算$s_i^{\mathsf T} q_i$需要$n$次乘法，计算$a_i$需要 1 次，计算$a_i y_i$需要$n$次。第二轮循环的一步中，计算$y_i^{\mathsf T} r_{i-1}$需要$n$次，计算因子$\sigma_i$需要 1 次，计算$s_i$的倍数需要$n$次。缩放$\gamma q_0$需要$n$次。总数为$2m(2n + 1) + n = 4mn + n + 2m$，即$O(mn)$。
:::

::: solution exr:qnwt-four-papers
1. [@nocedal2006，第 6.1 节]的最小改变问题，是在满足$H y_k = s_k$的对称$H$上最小化$\lVert W^{1/2} (H - H_k) W^{1/2} \rVert_F$，其中$W$是任意对称正定矩阵，满足$W s_k = y_k$。其解为@eq:qnwt-bfgs-h。为验证割线方程，注意到$(I - \sigma_k y_k s_k^{\mathsf T}) y_k = y_k - \sigma_k y_k (s_k^{\mathsf T} y_k) = 0$。因此@eq:qnwt-bfgs-h的第一项把$y_k$映到$0$，于是$H_{k+1} y_k = \sigma_k s_k (s_k^{\mathsf T} y_k) = s_k$。
2. 同样地，$(I - \sigma_k s_k y_k^{\mathsf T}) s_k = 0$，所以$B^{\mathrm{DFP}} s_k = \sigma_k y_k (y_k^{\mathsf T} s_k) = y_k$。由@eq:qnwt-bfgs-b得$B^{\mathrm{BFGS}} s_k = B_k s_k - B_k s_k + y_k = y_k$。割线方程在矩阵上是线性的，因此每一个组合$\phi B^{\mathrm{DFP}} + (1 - \phi) B^{\mathrm{BFGS}}$都满足它。值$\phi = 0$对应于BFGS，值$\phi = 1$对应于DFP。这属于Broyden类[@nocedal2006，第6.3节]。
3. 步长为 $p_k = -H_k \nabla f(x_k)$。若 $H_k$ 条件不良，则梯度中的微小误差和舍入误差会使步长发生大幅变化，某些方向上的步长变短，其他方向上则变长。此时必须通过线搜索进行修正。沙诺通过比较这类族成员的矩阵条件来评估它们，并由此得到了相同的更新公式 [@shanno1970]。
:::

::: solution exr:qnwt-levenberg
写出$J^{\mathsf T} J = Q \operatorname{diag}(\theta_i) Q^{\mathsf T}$和$c = Q^{\mathsf T} J^{\mathsf T} r$，如同@prop:qnwt-levenberg-marquardt的证明一样，并写出$w_i = 1/(\theta_i + \lambda)$和$a_j = \sum_i c_i^2 w_i^j$。

1. 设 $\lambda_1 < \lambda_2$。由命题第3部分可知，$\lVert d(\lambda_2) \rVert \le \lVert d(\lambda_1) \rVert$。由第2部分知，$d(\lambda_1)$在半径为 $\lVert d(\lambda_1) \rVert$的球内最小化 $\lVert J d + r \rVert$，该球包含 $d(\lambda_2)$。因此，$\lVert J d(\lambda_1) + r \rVert \le \lVert J d(\lambda_2) + r \rVert$。
2. 这里 $-\nabla f = -Q c$ 和 $d(\lambda) = -Q \operatorname{diag}(w_i) c$，所以角度的余弦是 $a_1 / (\lVert c \rVert \sqrt{a_2})$。由于 $dw_i/d\lambda = -w_i^2$，我们得到 $a_1' = -a_2$ 和 $a_2' = -2 a_3$，和
$$ \frac{d}{d\lambda} \frac{a_1}{\sqrt{a_2}} = \frac{a_1 a_3 - a_2^2}{a_2^{3/2}} \ge 0 , $$
由柯西-施瓦茨不等式$a_2^2 = \bigl( \sum (c_i w_i^{1/2})(c_i w_i^{3/2}) \bigr)^2 \le a_1 a_3$可知，余弦值增大，角度减小。当$\lambda \to \infty$、$\lambda w_i \to 1$时，余弦趋于$\lVert c \rVert^2 / \lVert c \rVert^2 = 1$。当$\lambda \to 0$且列满秩时，$d(\lambda)$趋于高斯-牛顿步，角度趋于其对应角度。
3. 设 $x = S z$。$z$中的雅可比矩阵为 $J S$，梯度为 $S J^{\mathsf T} r$，$S J^{\mathsf T} J S$的对角线元素为 $S D S$。因此$z$中的步长为
$$ d_z = -(S J^{\mathsf T} J S + \lambda S D S)^{-1} S J^{\mathsf T} r = -S^{-1} (J^{\mathsf T} J + \lambda D)^{-1} J^{\mathsf T} r , $$
$S d_z$是$x$中的步骤。这需要$D$可逆，即$J$没有零列。用$I$代替$D$时，因子$S$不会抵消。
:::

::: solution exr:qnwt-rosenbrock-counts
对$\lVert \nabla f \rVert < 10^{-8}$，带回溯的梯度下降需要$19435$步，BFGS需要$33$步，阻尼牛顿法需要$21$步，狗腿信赖域法需要$24$步（`TestRosenbrock`）。阻尼牛顿法在其$21$步中使用$50$个$f$值。记录的BFGS运行继续进行$10^{-10}$，并使用$99$个值在$34$步中。这些计数包含代码中每次调用$f$的情况，包括同一位置的重复调用。在两个变量情况下，Hessian矩阵和一个$2 \times 2$的Cholesky分解的成本大约相当于一个梯度。因此时间取决于值的计数，梯度下降法最慢。对于大$n$，牛顿步约需$n^3/3$次浮点运算，BFGS步约需$O(n^2)$次，之后步数减少并不意味着时间减少。时间取决于机器。
:::

::: solution exr:qnwt-lbfgs-memory
利用记忆$m = 3$、$10$和$30$，L-BFGS 需要$74$、$59$和$49$步，以及$151$、$124$和$103$个$f$和梯度的值。带有回溯的梯度下降需要$6988$步（`TestLBFGSLogistic`）。所有方法都达到$f^* \approx 0.3039082522$。一个梯度大约需要两次与数据矩阵的乘法，该矩阵有$2000 \cdot 20 = 40\,000$个非零元素。两层递推约需$4mn$次乘法：$1.2 \cdot 10^5$次用于$m = 3$，$1.2 \cdot 10^6$次用于$m = 30$。对于$m = 30$，递推的成本远高于一次梯度计算，因此$49$步使用$m = 30$可能比$74$步使用$m = 3$耗时更长。耗时取决于机器。
:::

::: solution exr:qnwt-lean-newton-linear
消去分母，由于$a \ne 0$不为零，因此分母非零，然后比较多项式。

```lean
import Mathlib

theorem qnwt_newton_linear (a b x : ℝ) (ha : a ≠ 0) :
    x - (a * x - b) / a = b / a := by
  field_simp
  ring
```
:::
