---
title: 答案与解法
---

## 自我检测

::: answer chk:ext-critical
1. $\nabla f = (2x + y, \ x + 2y - 3)$。第一个方程给出$y = -2x$，第二个方程变为$x - 4x - 3 = 0$。所以$x = -1$，$y = 2$，从而$f(-1, 2) = 1 - 2 + 4 - 6 = -3$。
2. 该函数在开集$\mathbb{R}^2$上可微，其梯度$(2, -1)$永不为零。由@thm:fermat-rn可知，它没有局部极值。
:::

::: answer chk:ext-quadratic
1. $D = 10 - 9 = 1 > 0$和$a = 2 > 0$：正定。
2. $D = 4 - 4 = 0$：半正定但不正定。该形式为$h^2 + 4hk + 4k^2 = (h + 2k)^2$，在$(2, -1)$处等于 0。
3. $D = -1 < 0$：不定。该形式为$2hk$，在$(1, 1)$处为$2$，在$(1, -1)$处为$-2$。
:::

::: answer chk:ext-second-test
1. 海森矩阵是$\begin{bmatrix} 2 & 4 \\ 4 & 2 \end{bmatrix}$，其$D = 4 - 16 = -12 < 0$。原点是鞍点。
2. $\nabla f = (4x^3, 2y)$在原点处为零，且$H_f(\mathbf{0}) = \operatorname{diag}(0, 2)$，因此$D = 0$。该检验没有结论，但$f \ge 0 = f(\mathbf{0})$，且仅在原点处取等号。所以$f$在原点处有严格极小值。
:::

::: answer chk:ext-saddle
1. 梯度 $(4x^3, -4y^3)$ 在原点处为零。在 $x$ 轴上，$f = x^4 > 0$ 对应于 $x \ne 0$，而在 $y$ 轴上，$f = -y^4 < 0$ 对应于 $y \ne 0$。因此，原点周围的每个区域都包含比 $f(\mathbf{0}) = 0$ 大和小的值。
2. 梯度$(3x^2, 2y)$在原点处为零。在$x$轴上$f = x^3$，它在 0 附近取正负两种符号。因此原点是鞍点。该处的海森矩阵为$\operatorname{diag}(0, 2)$，因为$f_{xx} = 6x$、$f_{xy} = 0$和$f_{yy} = 2$。
:::

::: answer chk:ext-compact
1. 梯度$(1, 1)$永不为零，因此最大值和最小值都在圆上取得。在圆上$f = \cos\theta + \sin\theta = \sqrt2 \sin(\theta + \pi/4)$。最大值是$\sqrt2$，在$(1/\sqrt2, 1/\sqrt2)$处取得；最小值是$-\sqrt2$，在$(-1/\sqrt2, -1/\sqrt2)$处取得。
2. 第一个问题：不是，$f(0, y) = -y^2$趋近于$-\infty$。第二个问题：是，$x^2 + y^2 - 10x = \lVert (x, y) - (5, 0) \rVert^2 - 25$，且$\lVert (x, y) - (5, 0) \rVert \ge \lVert (x, y) \rVert - 5$，它趋近于$\infty$。
:::

::: answer chk:ext-least-squares
$E'(c) = 2\sum_{i=1}^{m} (c - y_i)$在$c = \bar y = (y_1 + \dots + y_m)/m$和$E'' = 2m > 0$处为零。所以取$\bar y$时$E$最小。这里$A$是全为 1 的$m \times 1$矩阵，$\mathbf{b} = (y_1, \dots, y_m)$。正规方程$A^{\mathsf T}A c = A^{\mathsf T}\mathbf{b}$化为$mc = y_1 + \dots + y_m$。
:::

::: answer chk:ext-convex
1. 海森矩阵$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$是常矩阵，且正定，因此由@prop:ext-convex-hessian，$f$是严格凸函数。由@thm:convex-critical-global可知，$(-1, 2)$是唯一的全局极小值点。最小值为$-3$。
2. 这里$A = \operatorname{diag}(1, 4)$，所以$\lambda_{\max} = 4$，当且仅当$0 < t < \tfrac12$时，该方法从任意起点都收敛。
:::

## 练习题

::: solution exr:ext-critical-practice
1. 由@chk:ext-critical可知，唯一的临界点是$(-1, 2)$。海森矩阵$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$满足$D = 3 > 0$和$f_{xx} = 2 > 0$：是严格局部极小值点，其值为$-3$。
2. $\nabla f = (3x^2 - 3y, \ 3y^2 - 3x)$。所以$y = x^2$，进而$x = y^2 = x^4$，得到$x = 0$或$x = 1$。临界点是$(0, 0)$和$(1, 1)$。海森矩阵是$\begin{bmatrix} 6x & -3 \\ -3 & 6y \end{bmatrix}$。在$(0, 0)$，$D = -9 < 0$：鞍点。在$(1, 1)$，$D = 36 - 9 = 27 > 0$和$f_{xx} = 6 > 0$：严格局部极小值点，其值为$1 + 1 - 3 = -1$。
3. $\nabla f = (3x^2 - 12, \ 2y + 4)$，它在$(2, -2)$和$(-2, -2)$处为零。海森矩阵为$\operatorname{diag}(6x, 2)$。在$(2, -2)$，$D = 24 > 0$和$f_{xx} = 12 > 0$：严格局部极小值点，其值为$8 - 24 + 4 - 8 = -20$。在$(-2, -2)$，$D = -24 < 0$：鞍点，其值为 12。
:::

::: solution exr:ext-definiteness-practice
1. $D = 6 - 1 = 5 > 0$和$a = 3 > 0$：正定。
2. $D = 5 - 4 = 1 > 0$和$a = -1 < 0$：负定。
3. $D = 4 - 9 = -5 < 0$：不定。
4. 各阶顺序主子式为$2$、$4 - 1 = 3$和$2(4 - 1) - 1(2 - 1) + 1(1 - 2) = 4$，均为正：正定。事实上，该矩阵是$I + J$，其中$J$的所有元素都是 1，其特征值为$4, 1, 1$。
:::

::: solution exr:ext-compact-practice
1. 梯度$(2x - 2, 2y)$在圆盘内部的$(1, 0)$处为零，那里$f = -1$。在圆周上，取$x = 2\cos\theta$，$y = 2\sin\theta$，得到$f = 4 - 4\cos\theta$，其值从$(2, 0)$处的 0 到$(-2, 0)$处的 8。所以最小值是$-1$，在$(1, 0)$处取得；最大值是 8，在$(-2, 0)$处取得。
2. 梯度$(1, 2)$永不为零。在圆上，由柯西-施瓦茨不等式，$f = (1, 2) \cdot (x, y) \le \sqrt5$，等号在$(1, 2)/\sqrt5$处成立。同理，$f \ge -\sqrt5$，等号在$-(1, 2)/\sqrt5$处成立。这就是最大值和最小值。
:::

::: solution exr:ext-convex-practice
1. 海森矩阵$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$是正定的：函数严格凸。
2. 海森矩阵$e^{x + y} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$是半正定的：函数是凸的。它不是严格凸的，因为在每条直线$x + y = s$上函数值都相同。
3. 非凸：在$y$轴上它是$-y^2$，这不具有凸性。
4. 是凸函数，由三角不等式可知，如@sec:ext-convex所示。它不是严格凸的：在点$(s, 0)$构成的射线上，当$s \ge 0$时，它等于$s$，因此从$(0, 0)$到$(2, 0)$的弦在$(1, 0)$处与图像相交。它在原点不可微，所以海森矩阵检验在那里不适用。
:::

::: solution exr:ext-descent-practice
1. $\nabla f = (2x, 6y)$。第一步得到$(1 - 0.2, \ 1 - 0.6) = (0.8, 0.4)$，第二步得到$(0.8 \cdot 0.8, \ 0.4 \cdot 0.4) = (0.64, 0.16)$。
2. 坐标分别乘以$1 - 2t$和$1 - 6t$。两个因子都在$(-1, 1)$内，当且仅当$0 < t < \tfrac13$。
3. 这里$f = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$，其中$A = \operatorname{diag}(2, 6)$。最佳步长是$t = 2/(2 + 6) = \tfrac14$，收缩因子是$(6 - 2)/(6 + 2) = \tfrac12$。
:::

::: solution exr:ext-triangle
*内部。*$f_x = y(4 - 2x - y)$和$f_y = x(4 - x - 2y)$。在$T$内部有$x, y > 0$，所以临界点满足$2x + y = 4$和$x + 2y = 4$。由此得到$x = y = \tfrac43$，此时$f = \tfrac{16}{9} \cdot \tfrac43 = \tfrac{64}{27}$。

*边界。*在边$x = 0$和$y = 0$上，$f = 0$。在边$x + y = 6$上，当$0 \le x \le 6$时，$f = xy(-2) = -2x(6 - x)$。它在两端为 0，在$x = 3$处最小，其值为$-18$。

*比较。*这些值是$\tfrac{64}{27}$、$0$和$-18$。所以最大值是$\tfrac{64}{27}$，在$(\tfrac43, \tfrac43)$处取得；最小值是$-18$，在$(3, 3)$处取得。
:::

::: solution exr:ext-two-by-two-from-general
1. 特征值是$\det(H - \lambda I) = (a - \lambda)(c - \lambda) - b^2 = \lambda^2 - (a + c)\lambda + (ac - b^2)$的根。所以它们的乘积是$ac - b^2$，和是$a + c$。由谱定理（@thm:spectral-real），它们是实数。
2. 若$D > 0$，则$ac > b^2 \ge 0$，所以$a$和$c$都不为零，且同号。于是$\lambda_1 \lambda_2 = D > 0$，所以两个特征值同号，其和$a + c$与$a$同号。因此两个特征值都与$a$同号。
3. 若$D > 0$且$a > 0$，两个特征值都是正的，所以$H$正定，由@thm:second-derivative-test-rn可知是严格局部极小值点。若$D > 0$且$a < 0$，两个特征值都是负的，是严格局部极大值点。若$D < 0$，则$\lambda_1 \lambda_2 < 0$，所以两个特征值异号，$H$不定，没有极值。
:::

::: solution exr:ext-degenerate
1. $\nabla f = (2xy^2, 2x^2y)$和$H_f(\mathbf{0}) = 0$。由于$x^2y^2 \ge 0 = f(\mathbf{0})$，原点是局部极小值点。它不是严格的，因为在两个坐标轴上都有$f = 0$。
2. $\nabla f = (4x^3 - 8x, 4y^3)$和$H_f(\mathbf{0}) = \operatorname{diag}(-8, 0)$。在$x$轴上$f = x^2(x^2 - 4) < 0$对应$0 < |x| < 2$，在$y$轴上$f = y^4 > 0$对应$y \ne 0$。一个鞍点。
3. $H_f(\mathbf{0}) = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}$。该函数$\ge 0$，并且仅当$y = 0$且$x + y = 0$时等于0，即在原点处为零。这是一个严格局部极小值。
4. $\nabla f = (3x^2, 3y^2)$和$H_f(\mathbf{0}) = 0$。在$x$轴$f = x^3$上，可正可负。一个鞍点。
:::

::: solution exr:ext-descent-quadratic
1. 因为$A\mathbf{x}^* = \mathbf{b}$，所以$\nabla f(\mathbf{x}) = A\mathbf{x} - \mathbf{b} = A(\mathbf{x} - \mathbf{x}^*)$。因此$\mathbf{x}_{k+1} - \mathbf{x}^* = \mathbf{x}_k - \mathbf{x}^* - tA(\mathbf{x}_k - \mathbf{x}^*) = (I - tA)(\mathbf{x}_k - \mathbf{x}^*)$。
2. 将$\mathbf{x}_k - \mathbf{x}^*$用$A$的特征向量的正交归一基表示。每一步中，沿特征值$\lambda$对应的特征向量方向的坐标乘以$1 - t\lambda$。从任意初始值出发，所有坐标都趋于0，当且仅当对每个特征值都有$|1 - t\lambda| < 1$。由于$\lambda > 0$和$t > 0$，故$1 - t\lambda < 1$恒成立；而$1 - t\lambda > -1$意味着$t < 2/\lambda$。最严格的条件是$t < 2/\lambda_{\max}$。若$t \ge 2/\lambda_{\max}$，取初始值$\mathbf{x}^* + \mathbf{q}$，其中$\mathbf{q}$是$\lambda_{\max}$的特征向量，则每一步的因子为$1 - t\lambda_{\max} \le -1$，误差不趋于0。
3. 特征值为 2 和 8，因此该方法在 $0 < t < \tfrac14$时收敛。最佳步长是 $t = 2/10 = \tfrac15$，因子为 $(8 - 2)/(8 + 2) = \tfrac35$。当 $(3/5)^k \le 10^{-6}$时，误差被 $10^{6}$除，即 $k \ge 6\ln 10 / \ln(5/3) \approx 27.05$，所以需要 28 步。
:::

::: solution exr:ext-hessian-necessary
1. 由@thm:fermat-rn，$\nabla f(\mathbf{a}) = \mathbf{0}$。设$\mathbf{h} \in \mathbb{R}^n$，并对小的$|t|$令$\varphi(t) = f(\mathbf{a} + t\mathbf{h})$。则$\varphi$在0处有局部极小值，且由@eq:hder-second-along-segment得$\varphi'(0) = 0$和$\varphi''(0) = \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$。若$\varphi''(0) < 0$，N1（@thm:second-derivative-test）的检验给出在0处的严格局部极大值，因此对小$t \ne 0$有$\varphi(t) < \varphi(0)$。这与极小值矛盾。故对每个$\mathbf{h}$有$\mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h} \ge 0$。
2. 对$x^2 + y^3$，$\nabla f = (2x, 3y^2)$在原点处为零，且$H_f(\mathbf{0}) = \operatorname{diag}(2, 0)$是半正定的。但$y < 0$时$f(0, y) = y^3 < 0$，因此原点不是局部极小值。
:::

::: solution exr:ext-distance-lines
1. $t(1, 1, 0)$与$(1, s, s)$之间的距离的平方是
$$ g(s, t) = (t - 1)^2 + (t - s)^2 + s^2 . $$
于是$g_t = 2(t - 1) + 2(t - s)$和$g_s = -2(t - s) + 2s$。令它们为零，得$2t - s = 1$和$t = 2s$，所以$s = \tfrac13$和$t = \tfrac23$。距离的平方的最小值是$g = \tfrac19 + \tfrac19 + \tfrac19 = \tfrac13$，最小距离是$1/\sqrt3$。
2. 最近的点是 $P = (\tfrac23, \tfrac23, 0)$ 和 $Q = (1, \tfrac13, \tfrac13)$，以及 $Q - P = (\tfrac13, -\tfrac13, \tfrac13)$。它与 $(1, 1, 0)$ 和 $(0, 1, 1)$ 的点积均为 0。这并非偶然：$g_t = -2(Q - P) \cdot (1, 1, 0)$ 和 $g_s = 2(Q - P) \cdot (0, 1, 1)$，因此临界点的方程恰好说明 $Q - P$ 与这两条直线垂直。
3. 函数$g$是关于变量$(s, t)$的二次多项式，它的海森矩阵是常数矩阵$\begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix}$。该矩阵正定，所以由@prop:ext-convex-hessian知$g$严格凸，再由@thm:convex-critical-global知它的临界点是全局最小值。
:::

::: solution exr:ext-second-test-full
1. 由柯西-施瓦茨不等式及@prop:operator-norm-bound，得$|\mathbf{h}^{\mathsf T} B \mathbf{h}| = |\mathbf{h} \cdot B\mathbf{h}| \le \lVert \mathbf{h} \rVert \, \lVert B\mathbf{h} \rVert \le \lVert B \rVert_F \lVert \mathbf{h} \rVert^2$。
2. $f$的二阶偏导数在$\mathbf{a}$处连续，所以$H_f(\mathbf{c}) - H$的每个元素当$\mathbf{c} \to \mathbf{a}$时趋于0，$\lVert H_f(\mathbf{c}) - H \rVert_F$也趋于0。取$\delta > 0$，使$B(\mathbf{a}, \delta) \subseteq U$且对$\mathbf{c} \in B(\mathbf{a}, \delta)$有$\lVert H_f(\mathbf{c}) - H \rVert_F \le \tfrac{m}{2}$。由第1部分，
$$ \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h} = \mathbf{h}^{\mathsf T} H \mathbf{h} + \mathbf{h}^{\mathsf T} \big(H_f(\mathbf{c}) - H\big) \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2 - \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 = \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 . $$
3. 设$\lVert \mathbf{h} \rVert < \delta$。球是凸的，所以线段$[\mathbf{a}, \mathbf{a} + \mathbf{h}]$在球内。由@eq:hder-taylor-lagrange和$\nabla f(\mathbf{a}) = \mathbf{0}$，对线段上的某点$\mathbf{c}$有$f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) = \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$，再由第2部分得到至少$\tfrac{m}{4} \lVert \mathbf{h} \rVert^2$。
4. 可以取$\lVert \mathbf{u} \rVert = 1$。令$q = \mathbf{u}^{\mathsf T} H \mathbf{u} > 0$，并取$\delta$，使$\lVert H_f(\mathbf{c}) - H \rVert_F \le q/2$在$B(\mathbf{a}, \delta)$上成立。对$0 < |t| < \delta$，拉格朗日形式给出$\mathbf{a}$与$\mathbf{a} + t\mathbf{u}$之间的一点$\mathbf{c}$，满足
$$ f(\mathbf{a} + t\mathbf{u}) - f(\mathbf{a}) = \tfrac12 t^2 \, \mathbf{u}^{\mathsf T} H_f(\mathbf{c}) \mathbf{u} \ge \tfrac12 t^2 \big(q - \tfrac{q}{2}\big) = \tfrac14 q t^2 > 0 . $$
5. 由第2部分，$H_f(\mathbf{c})$在球$B(\mathbf{a}, \delta)$的每一点$\mathbf{c}$处都正定。球是开凸集，所以由@prop:ext-convex-hessian知$f$在其上严格凸。于是@thm:convex-critical-global再次表明$\mathbf{a}$是$f$在球上的唯一最小值点。
:::

::: solution exr:ext-least-squares-line
1. $\partial E/\partial c = 2\sum (c + dt_i - y_i)$ 和 $\partial E/\partial d = 2\sum t_i (c + dt_i - y_i)$。将它们设为零得到
$$ 4c + 6d = 9, \qquad 6c + 14d = 18 , $$
由于$\sum t_i = 6$、$\sum t_i^2 = 14$、$\sum y_i = 9$和$\sum t_i y_i = 0 + 2 + 4 + 12 = 18$。对于具有行$(1, t_i)$、$A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}$和$A^{\mathsf T}\mathbf{y} = (9, 18)$的矩阵$A$。这些是相同的方程。
2. 由第一个方程得$c = (9 - 6d)/4$。第二个方程变为$13.5 - 9d + 14d = 18$，所以$d = 0.9$和$c = 0.9$。直线是$y = 0.9 + 0.9t$。误差$y_i - (0.9 + 0.9t_i)$为$0.1$、$0.2$、$-0.7$和$0.4$，最小值是$E = 0.01 + 0.04 + 0.49 + 0.16 = 0.7$。
3. $E$的海森矩阵是$2A^{\mathsf T}A = \begin{bmatrix} 8 & 12 \\ 12 & 28 \end{bmatrix}$，其中$D = 224 - 144 = 80 > 0$且$E_{cc} = 8 > 0$。所以该点是严格局部极小值点。由@prop:least-squares-minimum，或因为$E$是凸函数（@thm:convex-critical-global），它也是全局最小值点。
4. 这里$\bar t = 1.5$和$\bar y = 2.25$。然后$\sum (t_i - \bar t)(y_i - \bar y) = \sum t_i y_i - 4\bar t \bar y = 18 - 13.5 = 4.5$和$\sum (t_i - \bar t)^2 = 14 - 9 = 5$。公式@prop:regression-line给出$\hat d = 4.5/5 = 0.9$和$\hat c = 2.25 - 0.9 \cdot 1.5 = 0.9$，如前所述。
:::

::: solution exr:ext-one-critical-point
1. $f_x = 2x + 3y^2(1 + x)^2$和$f_y = 2y(1 + x)^3$。当$y = 0$或$x = -1$时，第二式为零。若$y = 0$，则由$f_x = 2x = 0$得原点。若$x = -1$，则$f_x = -2 \ne 0$。所以原点是唯一的临界点。在该点，$f_{xx} = 2 + 6y^2(1 + x) = 2$、$f_{xy} = 6y(1 + x)^2 = 0$和$f_{yy} = 2(1 + x)^3 = 2$。所以$D = 4 > 0$且$f_{xx} > 0$：这是一个严格局部极小值点，其值为0。
2. $f(-2, 3) = 4 + 9 \cdot (-1) = -5 < 0 = f(0, 0)$.
3. 假设对某些$b > c$有$g(b) \le g(c)$。由于$c$是严格局部极小值点，存在$s \in (c, b)$使$g(s) > g(c)$。在$[c, b]$上，$g$取得最大值（由@thm:extreme-value），它至少为$g(s)$。所以它大于$g(c)$和$g(b)$，并在$(c, b)$内某点取得。在$g$处，该函数有局部极大值，所以由@thm:fermat-extremum得$g' = 0$。这是第二个临界点，矛盾。情形$b < c$相同。在平面中，这个论证失效，因为可以沿绕过山丘的路径到达值更小的点，而没有哪一个区间必须跨过这个山丘。这里对所有$y$都有$f(-1, y) = 1$，所以$f$不是强制函数，因而@exr:ext-mountain-pass不适用。
:::

::: solution exr:ext-strongly-convex
1. 放入 $\mathbf{h} = \mathbf{y} - \mathbf{x}$。由 @eq:hder-taylor-lagrange可知，线段上存在一点 $\mathbf{c}$，与 $f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot \mathbf{h} + \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$相关，且最后一项至少为 $\tfrac{m}{2} \lVert \mathbf{h} \rVert^2$。
2. 第1部分取$\mathbf{x} = \mathbf{0}$，结合柯西-施瓦茨不等式，得$f(\mathbf{y}) \ge f(\mathbf{0}) - \lVert \nabla f(\mathbf{0}) \rVert \, \lVert \mathbf{y} \rVert + \tfrac{m}{2} \lVert \mathbf{y} \rVert^2$，它趋于$\infty$。所以$f$是强制函数，由@prop:ext-coercive-min知它有最小值点。海森矩阵处处正定，所以$f$严格凸（@prop:ext-convex-hessian），并由@thm:convex-critical-global知最小值点唯一。
3. 令$d = \lVert \mathbf{x} - \mathbf{x}^* \rVert$。在$\mathbf{x}^*$处应用第1部分，此处$\nabla f = \mathbf{0}$，得$f(\mathbf{x}) \ge f(\mathbf{x}^*) + \tfrac{m}{2} d^2$。在$\mathbf{x}$处应用第1部分，得$f(\mathbf{x}^*) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{x}^* - \mathbf{x}) + \tfrac{m}{2} d^2$。两式相加：$0 \ge \nabla f(\mathbf{x}) \cdot (\mathbf{x}^* - \mathbf{x}) + m d^2 \ge -\lVert \nabla f(\mathbf{x}) \rVert d + m d^2$。对$d > 0$，两边除以$d$。
4. 在原点处，海森矩阵$\operatorname{diag}(12x^2, 12y^2)$为零，所以对每个$m > 0$和$\mathbf{h} \ne \mathbf{0}$有$\mathbf{h}^{\mathsf T} H_f(\mathbf{0}) \mathbf{h} = 0 < m\lVert \mathbf{h} \rVert^2$。在$\mathbf{x} = (s, 0)$处，有$\nabla f = (4s^3, 0)$和$\mathbf{x}^* = \mathbf{0}$。对$0 < |s| < \sqrt{m}/2$，界$|s| \le 4|s|^3/m$不成立。所以在原点附近，梯度远小于到最小值点的距离。
:::

::: solution exr:ext-mountain-pass
1. 一个严格局部最小值给出一个$r_0 > 0$，使得对$0 < \lVert \mathbf{x} - \mathbf{p} \rVert \le r_0$有$f(\mathbf{x}) > f(\mathbf{p})$；取$r < \min(r_0, \lVert \mathbf{q} - \mathbf{p} \rVert)$。对于$\boldsymbol{\gamma} \in \Gamma$，连续函数$s \mapsto \lVert \boldsymbol{\gamma}(s) - \mathbf{p} \rVert$在$s = 0$处为0，在$s = 1$处大于$r$。根据介值定理，它在某处等于$r$。以$\mathbf{p}$为中心、半径为$r$的球面$S_r$是紧集，因此$f$在其上取得最小值$\mu$，且$\mu > f(\mathbf{p})$。所以对每条路径，有$\max f \circ \boldsymbol{\gamma} \ge \mu$，且$c \ge \mu > f(\mathbf{p})$。对$\mathbf{q}$作同样的论证，得到$c > f(\mathbf{q})$。从$\mathbf{p}$到$\mathbf{q}$的线段是一条路径，因此$c$是有限的。
2. 集合$K$是闭集，因为它是连续函数（@prop:top-preimages）下$(-\infty, c + 1]$的原像。由于$f$是强制函数，存在一个$R$，使得在$B(\mathbf{0}, R)$之外有$f > c + 1$，因此$K$是有界的。由@thm:heine-borel可知它是有界闭集，因而是紧的。一条满足$\max f \circ \boldsymbol{\gamma} \le c + 1$的路径，其所有点都在$K$内，这正是$K$的定义。
3. 如果不是这样，存在点 $\mathbf{x}_k$ 满足 $|f(\mathbf{x}_k) - c| \le 1/k$ 和 $\lVert \nabla f(\mathbf{x}_k) \rVert < 1/k$。这些点位于 $K$ 中，因此由 @thm:bolzano-weierstrass-rn 可知存在一个子列收敛于一点 $\bar{\mathbf{x}}$。由连续性可知 $f(\bar{\mathbf{x}}) = c$ 和 $\nabla f(\bar{\mathbf{x}}) = \mathbf{0}$，与假设矛盾。我们也可以取 $\varepsilon \le 1$ 和 $c - \varepsilon > \max\big(f(\mathbf{p}), f(\mathbf{q})\big)$。
4. 设$G$是$\lVert \nabla f \rVert$在$K$上的上界，设$K'$是到$K$的距离不超过1的所有点构成的集合。它是紧集，因此$\nabla f$在其上一致连续。选取$\tau > 0$，使得$\tau G \le 1$成立，并且每当$\mathbf{x} \in K$、$\mathbf{z} \in K'$和$\lVert \mathbf{z} - \mathbf{x} \rVert \le \tau G$时，有$\lVert \nabla f(\mathbf{z}) - \nabla f(\mathbf{x}) \rVert \le \alpha/2$。再取$\tau \alpha^2 / 16 < \varepsilon/2$。然后令$\eta = \min(\varepsilon, \tau\alpha^2/2)$，并取一条路径$\boldsymbol{\gamma}$，满足$\max f \circ \boldsymbol{\gamma} < c + \eta$。它位于$K$内。

设路径上的点为$\mathbf{x}$，即$\mathbf{g} = \nabla f(\mathbf{x})$与$\mathbf{y} = \mathbf{x} - \tau\rho(\mathbf{x})\mathbf{g}$。由@prop:chain-mvt-scalar可知，线段$[\mathbf{x}, \mathbf{y}]$上存在一点$\mathbf{z}$，满足$f(\mathbf{y}) - f(\mathbf{x}) = -\tau\rho(\mathbf{x}) \nabla f(\mathbf{z}) \cdot \mathbf{g}$。此处$\nabla f(\mathbf{z}) \cdot \mathbf{g} \ge \lVert \mathbf{g} \rVert^2 - \tfrac{\alpha}{2} \lVert \mathbf{g} \rVert \ge -\alpha^2/16$，因此在所有情况下都有$f(\mathbf{y}) \le f(\mathbf{x}) + \tau\alpha^2/16$。若$f(\mathbf{x}) \le c - \varepsilon/2$，则得到$f(\mathbf{y}) < c$。若$f(\mathbf{x}) > c - \varepsilon/2$，则由第3部分得$\rho(\mathbf{x}) = 1$与$\lVert \mathbf{g} \rVert \ge \alpha$，故有$\nabla f(\mathbf{z}) \cdot \mathbf{g} \ge \lVert \mathbf{g} \rVert (\lVert \mathbf{g} \rVert - \alpha/2) \ge \alpha^2/2$。于是得$f(\mathbf{y}) \le f(\mathbf{x}) - \tau\alpha^2/2 < c + \eta - \tau\alpha^2/2 \le c$。

两端$\mathbf{p}$和$\mathbf{q}$满足$f < c - \varepsilon$，因此在$\rho = 0$处，它们保持不变。新路径是连续的，所以它位于$\Gamma$内，且其最大值小于$c$。这与$c$的定义矛盾。因此，某个临界点的值为$c$；又因为$c > f(\mathbf{p}), f(\mathbf{q})$，它既不是$\mathbf{p}$也不是$\mathbf{q}$。
5. $\nabla f = (4x(x^2 - 1), 2y)$在$(-1, 0)$、$(0, 0)$和$(1, 0)$处为零。该函数满足$\ge 0$，且在$(\pm 1, 0)$处为零，这两个点是极小值点。它是强制的，因为$f \ge y^2$和$f \ge (x^2 - 1)^2$。从$(-1, 0)$到$(1, 0)$的每条路径都会在某个$(0, y)$处穿过$y$轴，那里$f = 1 + y^2 \ge 1$，而沿$x$轴的路径具有最大值$f(0, 0) = 1$。因此$c = 1$，即原点处的值。在该处，$H_f = \operatorname{diag}(-4, 2)$是不定的，所以第三个临界点是鞍点：山口。
:::
