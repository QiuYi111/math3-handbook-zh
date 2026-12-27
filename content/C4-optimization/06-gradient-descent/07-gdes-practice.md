---
title: 低阶效应与停止
---

@sec:gdes-convex和@sec:gdes-strong的收敛速度在精确算术中进行步数计数。程序还必须决定何时停止，它可以改变变量以使$\kappa$变小，并在浮点数上进行计算。本节讨论这些内容，然后介绍一种每次仅改变一个坐标的方法。

## 停止规则

误差$f(x_k) - f^*$在运行过程中是未知的，但梯度是已知的。对于凸函数$f$，它在极小点处恰好为零。因此，通常的检验在第一个满足下式的$k$处停止：
$$ \lVert \nabla f(x_k) \rVert \le \varepsilon . $$ {#eq:gdes-stop}
对于一个$\mu$-强凸的$f$，梯度同时限制了两个误差：
$$ f(x) - f^* \le \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2 , \qquad \lVert x - x^* \rVert \le \frac{1}{\mu} \lVert \nabla f(x) \rVert . $$ {#eq:gdes-stop-bounds}
第一个是@eq:cvxf-pl。对于第二个，把@eq:cvxf-strong-lower写两次：一次从$x$到$x^*$，一次从$x^*$到$x$，并取$\nabla f(x^*) = 0$：
$$ f^* \ge f(x) + \langle \nabla f(x), x^* - x \rangle + \frac{\mu}{2} \lVert x - x^* \rVert^2 , \qquad f(x) \ge f^* + \frac{\mu}{2} \lVert x - x^* \rVert^2 . $$
将两个不等式相加。由此由柯西-施瓦茨不等式得$\mu \lVert x - x^* \rVert^2 \le \langle \nabla f(x), x - x^* \rangle \le \lVert \nabla f(x) \rVert \, \lVert x - x^* \rVert$。除以$\lVert x - x^* \rVert$。

所以检验@eq:gdes-stop使函数值与$f^*$的差在$\varepsilon^2 / (2\mu)$以内，使点与$x^*$的距离在$\varepsilon / \mu$以内。两个界都可以取到。在@eq:gdes-valley中，以步长$1/L$从$(10, 1)$出发，第一步之后的迭代点为$(10 \cdot 0.9^k, 0)$；取$\mu = 1$时，两个界都取等号。

缺乏强凸性时，小梯度提供的信息较少。迭代点停留在以$x^*$为中心、半径为$R = \lVert x_0 - x^* \rVert$的球内，由@prop:gdes-monotone-distance保证，而凸性给出$f(x) - f^* \le \langle \nabla f(x), x - x^* \rangle \le R \, \lVert \nabla f(x) \rVert$。该界包含未知量$R$。

- 当$f$乘以一个常数时，相对检验$\lVert \nabla f(x_k) \rVert \le \varepsilon \lVert \nabla f(x_0) \rVert$不会改变。程序通常同时使用这两种检验，并限制步数。
- 对于投影梯度法，检验使用由@def:gdes-gradient-mapping定义的梯度映射$G_t(x_k)$。弗兰克-沃尔夫间隙@eq:gdes-fw-gap直接给出$f(x_k) - f^*$的一个上界。

## 缩放

常数$\kappa$与变量的选取有关。令$x = Dz$，其中$D$是可逆矩阵，并令$h(z) = f(Dz)$。则$\nabla h(z) = D^{\mathsf T} \nabla f(Dz)$和$\nabla^2 h(z) = D^{\mathsf T} \nabla^2 f(Dz) D$。关于$h$的梯度下降的一步，写成变量$x = Dz$的形式，就是
$$ x_{k+1} = x_k - t \, D D^{\mathsf T} \nabla f(x_k) . $$ {#eq:gdes-scaled}
当$\nabla f(x_k) \ne 0$时，这是@def:gdes-descent-direction意义下的下降方向，且步长$t$必须使用$h$中的常数。在@eq:gdes-valley上，$D = \mathrm{diag}(1, \kappa^{-1/2})$给出$h(z) = \frac12 (z_1^2 + z_2^2)$，取$t = 1$时一步就到达最小值。对于二次函数，若$DD^{\mathsf T} = A^{-1}$，则@eq:gdes-scaled就是第8章的牛顿法，它需要求解以$A$为系数的线性方程组。

对角矩阵$D$的作用无需计算代价。通常的选择$D = \mathrm{diag}(A)^{-1/2}$使$DAD$的对角元都等于$1$。我们称之为[雅可比缩放]{.idx}。它修正了单位选取不当的问题，但不能消除变量之间的耦合。对于$A = \mathrm{diag}(1, \kappa)$，它给出条件数$1$。对于下文的矩阵$A$（见@fig:gdes-coordinate），其特征值为$1$和$10$，主轴旋转了$30$度，它只把$\kappa$从$10$降到$7.95$。对于最小二乘问题，对$A^{\mathsf T} A$的雅可比缩放就是把$A$的每一列除以其范数。

## 舍入误差

在浮点运算中，一步计算的$T(x) = x - t \nabla f(x)$带有误差：$\hat x_{k+1} = T(\hat x_k) + e_k$，其中$\lVert e_k \rVert \le \delta$。设$T$是收缩因子为$q < 1$的压缩映射，不动点为$x^*$，如@prop:gdes-contraction所述。则$\lVert \hat x_{k+1} - x^* \rVert \le q \lVert \hat x_k - x^* \rVert + \delta$，从而由归纳法可得
$$ \lVert \hat x_k - x^* \rVert \le q^k \lVert x_0 - x^* \rVert + \delta (1 + q + \dots + q^{k-1}) \le q^k \lVert x_0 - x^* \rVert + \frac{\delta}{1 - q} . $$ {#eq:gdes-rounding}
误差不会累积：在每个后续步骤中，已有的误差都会乘以$q$。如果$T$仅在关于$x^*$的意义下是非扩张的，例如由@prop:gdes-monotone-distance可知，对凸函数$f$就是这样，那么同样的论证给出$\lVert x_0 - x^* \rVert + k\delta$，它随$k$增长。

$\delta$有多大？设$u = \varepsilon_{\mathrm{mach}} / 2$为单位舍入误差，即机器精度的一半。对于步长$t = 1 / \lVert A \rVert_2$的二次函数，在$x^*$附近计算出的梯度误差为$u \lVert A \rVert_2 \lVert x^* \rVert$量级，所以$\delta$为$u \lVert x^* \rVert$量级。当$q = 1 - 1/\kappa$时，@eq:gdes-rounding给出
$$ \frac{\lVert \hat x_k - x^* \rVert}{\lVert x^* \rVert} \lesssim q^k \frac{\lVert x_0 - x^* \rVert}{\lVert x^* \rVert} + c \, \kappa u , $$
其中常数$c$不大。求解$Ax = b$的向后稳定求解器给出的相对误差同样是$\kappa u$，所以迭代除了问题本身的误差之外不引入额外误差。

## 坐标下降法

**坐标下降法**每一步只改变一个坐标：它选择一个指标$i$，让$x$沿$e_i$方向移动[@wright2015]。对于二次函数$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，若$A$对称正定，则沿$e_i$方向的最小值是显式的。令$g_i = \partial f / \partial x_i = (Ax - b)_i$。则$f(x - s e_i) = f(x) - s g_i + \frac12 s^2 A_{ii}$，它在$s = g_i / A_{ii}$时最小，并且
$$ f\Bigl( x - \frac{g_i}{A_{ii}} e_i \Bigr) = f(x) - \frac{g_i^2}{2 A_{ii}} . $$ {#eq:gdes-coordinate-decrease}
每一步只需要$A$的一行，所以$n$步坐标步（一次扫描）的代价与一步梯度下降大致相同。

::: algorithm alg:gdes-coordinate (二次函数上的坐标下降法) {lean="none: the routine may draw random coordinates and works with floating point numbers, so its output has no exact value to prove"}
输入：一个对称正定的$n \times n$矩阵$A$、向量$b$、起点$x_0$、步数$N$，以及一个顺序（循环或随机）。
1. 设定$x \leftarrow x_0$和$k \leftarrow 0$
2. 如果 $k = N$：停止
3. 循环顺序：$i \leftarrow (k \bmod n) + 1$；随机顺序：从$\{1, \dots, n\}$中独立且均匀地抽取$i$
4. $g_i \leftarrow (Ax)_i - b_i$
5. $x_i \leftarrow x_i - g_i / A_{ii}$，设定 $k \leftarrow k + 1$，转到步骤 2
:::

函数`Coordinate`的第4步和第5步：

```go file=examples/C4/gradient/gradient.go region=coordinate
gi := convex.Dot(q.A[i], x) - q.B[i] // the partial derivative of f in x_i
x[i] -= gi / q.A[i][i]               // the minimum of f along the coordinate i
```

涅斯捷罗夫证明了随机顺序下的这类收敛速度[@nesterov2012]。

::: proposition prop:gdes-coordinate (随机坐标下降法的收敛速度) {lean="none: the claim is about expected values for random coordinates, which needs probability that Mathlib does not link to this method"}
设$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$中$A$为对称正定矩阵，$\mu = \lambda_{\min}(A)$且$L_{\max} = \max_i A_{ii}$。坐标下降法在随机顺序下满足
$$ \mathbb{E} \bigl[ f(x_{k+1}) - f^* \bigm| x_k \bigr] \le \Bigl( 1 - \frac{\mu}{n L_{\max}} \Bigr) \bigl( f(x_k) - f^* \bigr) , $$ {#eq:gdes-coordinate-rate}
所以 $\mathbb{E} \bigl[ f(x_k) - f^* \bigr] \le \bigl( 1 - \mu / (n L_{\max}) \bigr)^k \bigl( f(x_0) - f^* \bigr)$。
:::

::: proof
固定$x_k = x$和$g = \nabla f(x)$。每个指标被选中的概率为$1/n$，所以由@eq:gdes-coordinate-decrease，
$$ \mathbb{E} \bigl[ f(x_{k+1}) \bigm| x_k = x \bigr] = f(x) - \frac1n \sum_{i=1}^n \frac{g_i^2}{2 A_{ii}} \le f(x) - \frac{1}{2 n L_{\max}} \lVert g \rVert^2 . $$
$f$的海森矩阵是$A \succeq \mu I$，所以由@prop:cvxf-hessian-bounds可知，$f$是$\mu$-强凸的，并且@eq:cvxf-pl给出$\lVert g \rVert^2 \ge 2\mu \bigl( f(x) - f^* \bigr)$。代入并减去$f^*$，得到@eq:gdes-coordinate-rate。对两边取期望，去掉条件，再对$k$用归纳法。
:::

由于$A_{ii} \le \lambda_{\max} = L \le \operatorname{tr} A \le n L_{\max}$，我们有$L_{\max} \le L \le n L_{\max}$。一次含$n$个随机步的扫描，使期望间隙最多乘以$e^{-\mu / L_{\max}} \le e^{-\mu / L}$；而代价相近的一步梯度下降则使其乘以$1 - \mu / L$（@thm:gdes-strong-rate）。当$\kappa$较大时，若$L_{\max} = L$，两个上界很接近；当$L$接近$n L_{\max}$时，如对$A = I + \mathbf{1} \mathbf{1}^{\mathsf T}$那样，扫描可获得$n$数量级的增益。

在循环顺序下，一次扫描就是高斯-赛德尔迭代的一步，如@sec:gdes-link-c1所述；它对任意对称正定矩阵$A$都收敛（@prop:itm-gauss-seidel-spd）。循环顺序的已知界较弱，尽管它在实际中往往更快[@wright2015]。

当@eq:gdes-valley时，对任意$\kappa$，坐标下降在完成一次完整扫描后就会结束，因为$x$中的最小值与$y$无关。坐标下降算法只能通过变量之间的耦合来感知条件数。因此，@fig:gdes-coordinate通过旋转$30$度，把具有$\kappa = 10$的狭长谷形扭转过来，此处取$b = 0$。循环顺序使迭代沿着$x^* = 0$方向呈阶梯状收敛，第一次之后的每一步都把$f$乘以$A_{12}^2 / (A_{11} A_{22}) \approx 0.603$。随机顺序的均值在每一步都下降$0.801$。步长为$1/L$的梯度下降算法在每一步都下降$0.81$，而一次梯度下降步骤的代价相当于两次坐标步骤。

::: figure fig:gdes-coordinate {fig=c4-gdes-coordinate width=0.95}
在 $f(x) = \frac12 x^{\mathsf T} A x$ 上进行坐标下降，其中 $A$ 的特征值为 $1$ 和 $10$，坐标轴旋转了 $30$ 度。（a）从 $x_0 = (-2.5, -1)$ 开始的前 $10$ 个循环步骤，沿通过 $x_0$ 和 $x_2$ 的等高线。（b）$f(x_k)$ 对于循环顺序、随机顺序的平均值以及 @prop:gdes-coordinate 的上界。
:::

::: check chk:gdes-practice
对$f(x, y) = \frac12 (x^2 + 100 y^2)$的梯度下降运行在$\lVert \nabla f(x_k) \rVert \le 10^{-3}$时停止。@eq:gdes-stop-bounds为$f(x_k) - f^*$和$\lVert x_k - x^* \rVert$提供了什么保证？求Hessian的雅可比缩放，并说明在缩放函数上使用$t = 1$的梯度下降会如何运作。
:::
