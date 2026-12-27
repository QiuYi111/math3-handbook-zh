---
title: 答案与解法
---

## 自我检测

::: answer chk:inv-local
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 1 \\ y & x \end{bmatrix}$，行列式为$x - y$。它恰好只在直线$y = x$上为零。由于$x + y$和$xy$在$x$和$y$互换时不变，所以$\mathbf{f}(x, y) = \mathbf{f}(y, x)$。以点$(c, c)$为中心的任何一个小圆盘都包含两点$(c + t, c - t)$和$(c - t, c + t)$（当$t > 0$很小时），而$\mathbf{f}$把这两个点映到同一个点。因此$\mathbf{f}$在$(c, c)$附近不是一一映射。
2. 由@prop:inverse-derivative-rn，$D\mathbf{g}(\mathbf{f}(\mathbf{a})) = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}^{-1} = -\frac12 \begin{bmatrix} 4 & -2 \\ -3 & 1 \end{bmatrix} = \begin{bmatrix} -2 & 1 \\ 1.5 & -0.5 \end{bmatrix}$。
:::

::: answer chk:inv-contraction
1. 由@prop:operator-norm-bound得$\lVert A \rVert \le (0.09 + 0.16 + 0.09)^{1/2} = \sqrt{0.34} \approx 0.583 < 1$。所以$\mathbf{g}$是$\mathbb{R}^2$上的压缩映射，因为$\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert = \lVert A(\mathbf{x} - \mathbf{y}) \rVert$。不动点满足$(I - A)\mathbf{x} = \mathbf{b}$，即$0.7x - 0.4y = 1$和$0.7y = 1$。所以$y = \tfrac{10}{7}$，$x = \tfrac{110}{49}$。
2. 这个上界是$0.5^k \cdot 2/0.5 = 4 \cdot 2^{-k}$。当$2^k > 4000$时，它小于$10^{-3}$，因此对于$k \ge 12$。
:::

::: answer chk:inv-inverse
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 2y \\ 2x & 1 \end{bmatrix}$在原点处是恒等映射。由@thm:inverse-function可知，在$(0, 0)$附近存在局部反函数$\mathbf{g}$，且$D\mathbf{g}(0, 0) = I$。因此$\mathbf{g}(0.01, 0.02) \approx (0.01, 0.02)$。用方程$x = 0.01 - y^2$和$y = 0.02 - x^2$做一次修正，得到$(0.0096, 0.0199)$。
2. 集合$V$必须是开集，且$\mathbf{f}$必须将$V$映射到$W$。我们在开球内定义$V$，为此需要每个满足$\mathbf{f}(\mathbf{x})$在$W$中的解$\mathbf{x}$都位于开球内。位于球面$\lVert \mathbf{x} - \mathbf{a} \rVert = r$上的解将会丢失。
:::

::: answer chk:inv-implicit-two
1. 对于$F(x, y) = y^5 + y - x$，$F_y = 5y^4 + 1 > 0$。对每个$x$，函数$y \mapsto y^5 + y$严格递增，极限为$\pm\infty$，所以它恰好取一次值$x$，在$y = \varphi(x)$处取到。在曲线上每一点的附近，@thm:implicit-function-two-variables给出一个$C^1$函数，它的图像就是这条曲线，而且这个函数与$\varphi$一致。所以$\varphi$在$\mathbb{R}$上属于$C^1$类，并且$\varphi'(2) = -F_x/F_y = 1/(5 + 1) = \tfrac16$。
2. 对于$F(x, y) = e^y + xy - 1$，在$(0, 0)$处有$F_x = y = 0$和$F_y = e^y + x = 1$。斜率是$-0/1 = 0$。
:::

::: answer chk:inv-implicit
1. 对于$F = xyz + \sin(x + y + z)$，在原点处$F_z = xy + \cos(x + y + z) = 1 \ne 0$，所以$z$在原点附近是$C^1$函数，是$(x, y)$的函数。在那里还有$F_x = yz + \cos(x + y + z) = 1$和$F_y = 1$。所以$\partial z / \partial x = -1$，$\partial z / \partial y = -1$。
2. 有两个未知量是自由的，其余三个是它们的函数：$n - m = 5 - 3 = 2$。
:::

::: answer chk:inv-level-sets
1. $\nabla F = (3x^2 - 3, \ -2y)$在$(\pm 1, 0)$处为零，此时$F(1, 0) = -2$，$F(-1, 0) = 2$。临界值是$\pm 2$。当$c \ne \pm 2$时，这个值是正则值，水平集在每个点处都是光滑曲线。
2. 除非$x = y = 0$，$D\mathbf{F} = \begin{bmatrix} 2x & 2y & -2z \\ 0 & 0 & 1 \end{bmatrix}$的秩为$2$。如果点同时满足$x = y = 0$和$\mathbf{F} = (0, \sqrt2)$，就会有$z = \sqrt2$和$-z^2 = 0$，这是不可能的。所以$(0, \sqrt2)$是正则值。在$(1, 1, \sqrt2)$处，核由$2v_1 + 2v_2 - 2\sqrt2 v_3 = 0$和$v_3 = 0$给出。切空间是由$(1, -1, 0)$张成的直线。水平集是平面$z = \sqrt2$中的圆$x^2 + y^2 = 2$。
:::

::: answer chk:inv-newton
1. $\mathbf{F}(1, 0) = (-3, -1)$和$D\mathbf{F}(1, 0) = \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$。该步骤求解了$2s_1 = 3$、$s_2 = 1$，因此得到$\mathbf{x}_1 = (2.5, 1)$。
2. 一步。因为$A\mathbf{x} - \mathbf{b}$的仿射近似就是映射本身，所以第一步就落到解$A^{-1}\mathbf{b}$上。
:::

## 练习题

::: solution exr:inv-exp-map
1. $D\mathbf{f}(x, y) = \begin{bmatrix} e^x \cos y & -e^x \sin y \\ e^x \sin y & e^x \cos y \end{bmatrix}$，以及$\det D\mathbf{f} = e^{2x}(\cos^2 y + \sin^2 y) = e^{2x} > 0$。由@thm:inverse-function可知，$\mathbf{f}$在每一点都是局部微分同胚。
2. $\mathbf{f}(x, y + 2\pi) = \mathbf{f}(x, y)$.
3. $D\mathbf{f}(0, \pi/2) = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$，所以$D\mathbf{g}(0, 1) = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$。作为验证，在$(0, 1)$附近，逆函数是$\mathbf{g}(u, v) = (\ln \sqrt{u^2 + v^2}, \theta)$，其中极角$\theta$接近$\pi/2$；它在$(0, 1)$处的偏导数也一致。
:::

::: solution exr:inv-implicit-apply
1. $F_x = 3x^2 - 3y = \tfrac{27}{4} - \tfrac92 = \tfrac94$和$F_y = 3y^2 - 3x = \tfrac94$。由于$F_y \ne 0$，定理适用，并且$\varphi'(\tfrac32) = -1$。
2. $F_x = F_y = 0$在原点，因此定理对此无能为力。事实上，这条曲线（笛沙格叶形线）在原点处自交。在原点附近，它有一条分支接近 $y = x^2/3$，另一条接近 $x = y^2/3$。因此，在略高于一个很小的 $x > 0$ 处，它在原点附近有三个点，它不是 $x$ 的函数图像。
3. $F = xe^y + y$在$(0, 0)$处有$F_y = xe^y + 1 = 1$和$F_x = e^y = 1$。所以$\varphi'(0) = -1$。
:::

::: solution exr:inv-regular-values
1. $\nabla F = (2x, -2y)$仅在原点为零，原点是唯一的临界点。唯一的临界值是$F(0, 0) = 0$，每一个$c \ne 0$都是正则值。
2. $F = 1$是双曲线，有两个分支，分别向左和向右开口。$F = -1$是上下开口的双曲线。$F = 0$是两条直线$y = \pm x$。水平集$\pm 1$在每一点都是光滑曲线。水平集$0$在原点不光滑，因为两条直线在此相交。
3. $\nabla F(\sqrt2, 1) = (2\sqrt2, -2)$，所以切空间是$\{\mathbf{v} : 2\sqrt2 v_1 - 2v_2 = 0\}$，即由$(1, \sqrt2)$张成的直线。切线是$(\sqrt2, 1) + t(1, \sqrt2)$。
:::

::: solution exr:inv-contraction-practice
1. $D\mathbf{g}(x, y) = \tfrac14 \begin{bmatrix} 0 & -\sin y \\ \cos x & 0 \end{bmatrix}$. 对于 $\mathbf{h} = (h_1, h_2)$，$\lVert D\mathbf{g}\,\mathbf{h} \rVert^2 = \tfrac{1}{16}(h_2^2 \sin^2 y + h_1^2 \cos^2 x) \le \tfrac{1}{16} \lVert \mathbf{h} \rVert^2$。因此 $\lVert D\mathbf{g} \rVert \le \tfrac14$，并且在凸集 $\mathbb{R}^2$上由中值不等式可知，$\mathbf{g}$是一个压缩映射，其压缩常数为 $L = \tfrac14$。
2. $\mathbf{x}_1 = \mathbf{g}(0, 0) = (\tfrac12, \tfrac12)$和$\mathbf{x}_2 = \big(\tfrac14(1 + \cos 0.5), \ \tfrac14 \sin 0.5 + \tfrac12\big) \approx (0.46940, 0.61986)$。固定点约为$(0.45493, 0.60985)$。
3. $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = \sqrt2/2$，因此上界是$4^{-k} (\sqrt2/2)/(3/4) \approx 0.9428 \cdot 4^{-k}$。当$4^k > 942809$时，它小于$10^{-6}$，所以当$k \ge 10$时成立。
:::

::: solution exr:inv-newton-one-step
1. $\mathbf{F}(2, 0) = (0, -1)$和$D\mathbf{F}(2, 0) = \begin{bmatrix} 4 & 0 \\ 0 & 2 \end{bmatrix}$，所以$\mathbf{s} = (0, 0.5)$和$\mathbf{x}_1 = (2, 0.5)$，与从$(2, 1)$出发在@ex:inv-newton-circle中得到的点相同。
2. $D\mathbf{F}(1, 1) = \begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$是奇异的，所以@alg:newton-rn的线性方程组没有唯一解。在直线$y = x$上，两个分量的梯度$(2x, 2y)$和$(y, x)$平行。所以在这条直线的每一点，经过该点的圆$x^2 + y^2 = r^2$与双曲线$xy = c$彼此相切，两个仿射近似的零线也平行。它们要么不相交，要么处处重合。半径为$2$的圆与双曲线$xy = 1$分别在直线$y = x$上的不同点$(\sqrt2, \sqrt2)$和$(1, 1)$与这条直线相交；它们的四个公共点都在直线之外，并成对关于该直线对称。
:::

::: solution exr:inv-second-derivative
1. 由@eq:inv-implicit-derivative得$\varphi'(x) = -F_x(x, \varphi(x))/F_y(x, \varphi(x))$。由于$F$是$C^2$类，$\varphi$是$C^1$类，根据链式法则，右边是$C^1$类，所以$\varphi$是$C^2$类。$x \mapsto F_x(x, \varphi(x))$和$x \mapsto F_y(x, \varphi(x))$的导数分别是$F_{xx} + F_{xy}\varphi'$和$F_{xy} + F_{yy}\varphi'$。由商法则得
$$ \varphi'' = -\frac{(F_{xx} + F_{xy}\varphi') F_y - F_x (F_{xy} + F_{yy}\varphi')}{F_y^2} . $$
代入$\varphi' = -F_x/F_y$：分子变为$(F_{xx}F_y^2 - 2F_{xy}F_xF_y + F_{yy}F_x^2)/F_y$，公式即得。
2. 在$(0.6, 0.8)$处：$F_x = 1.2$，$F_y = 1.6$，$F_{xx} = F_{yy} = 2$，$F_{xy} = 0$。该公式给出$-(2 \cdot 2.56 + 2 \cdot 1.44)/4.096 = -8/4.096 = -1.953125$。由$\varphi(x) = \sqrt{1 - x^2}$得$\varphi''(x) = -(1 - x^2)^{-3/2}$，又得$\varphi''(0.6) = -1/0.512 = -1.953125$。
:::

::: solution exr:inv-not-c1
1. 当$x \ne 0$时，由乘积法则和链式法则，$f$可导。在$0$处，$\big(f(h) - f(0)\big)/h = 1 + 2h\sin(1/h)$，且$|2h \sin(1/h)| \le 2|h| \to 0$。所以$f'(0) = 1$。
2. 当$x \ne 0$时，$f'(x) = 1 + 4x\sin(1/x) - 2\cos(1/x)$。在$x = 1/(2\pi k)$处，$\sin(1/x) = 0$，且$\cos(1/x) = 1$，所以$f'(x) = -1$。在$x = 1/((2k + 1)\pi)$处，$\cos(1/x) = -1$，所以$f'(x) = 3$。
3. 假设$f$在$(-\delta, \delta)$上一一对应。它连续，所以在其上严格单调（@prop:int-injective-monotone）。如果递增，则区间内每一点都有$f' \ge 0$，但对每个满足$1/(2\pi k) < \delta$的$k$，有$f'(1/(2\pi k)) = -1$。如果递减，则$f'(0) \le 0$，但有$f'(0) = 1$。所以$f$不是一一对应的。不成立的假设是$C^1$类：$f'$在任意接近$0$的点取值为$-1$，所以它在$0$处不连续。
:::

::: solution exr:inv-polar-inverse
1. $D\mathbf{P}(r, \theta) = \begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix}$，行列式为$r$。局部逆$(x, y) \mapsto (r, \theta)$的雅可比矩阵是它的逆矩阵：
$$ \begin{bmatrix} \partial r/\partial x & \partial r/\partial y \\ \partial \theta/\partial x & \partial \theta/\partial y \end{bmatrix} = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta/r & \cos\theta/r \end{bmatrix} = \begin{bmatrix} x/r & y/r \\ -y/r^2 & x/r^2 \end{bmatrix} . $$
2. $\partial \sqrt{x^2 + y^2}/\partial x = x/\sqrt{x^2 + y^2} = x/r$.
3. $\partial x/\partial \theta = -r\sin\theta = -y$，所以$1/(\partial x/\partial \theta) = -1/y$，而$\partial \theta/\partial x = -y/r^2$。它们仅在$y^2 = r^2$时相等，即$x = 0$。两个偏导数保持不同的变量不变：$\partial \theta/\partial x$保持$y$不变，而$\partial x/\partial \theta$保持$r$不变。逆规则适用于整个雅可比矩阵，而不适用于单个元素。
:::

::: solution exr:inv-space-curve
1. $D\mathbf{F}(1, 1, 1) = \begin{bmatrix} 2 & 2 & 2 \\ 2 & -2 & 1 \end{bmatrix}$。各行不成比例，所以秩为$2$。
2. 核由行向量的叉积张成，即$(2, 2, 2) \times (2, -2, 1) = (6, 2, -8)$，也可由$(3, 1, -4)$张成。切线是$(1, 1, 1) + t(3, 1, -4)$。
3. 列$(y, z)$、$(x, z)$、$(x, y)$的$2 \times 2$阶子式是$6$、$-2$和$-8$，都不为零。所以$x$、$y$、$z$中的任一个都可作参数。沿切向量$(3, 1, -4)$，有$dy/dx = \tfrac13$和$dz/dx = -\tfrac43$。公式$-B^{-1}A$取$A = \begin{bmatrix} 2 \\ 2 \end{bmatrix}$和$B = \begin{bmatrix} 2 & 2 \\ -2 & 1 \end{bmatrix}$也给出相同结果。
:::

::: solution exr:inv-one-variable
导数$f'$连续且不为零，所以由介值定理，它保持同一符号。设$f' > 0$。由中值定理，$f$严格递增，所以是一一对应的。它的像$J$是一个区间（@cor:int-image-interval）。它没有最大元素，因为$f(x + 1) > f(x)$；也没有最小元素，所以$J$是开区间。反函数$g \colon J \to \mathbb{R}$连续（@thm:continuous-inverse），可导且$g'(y) = 1/f'(g(y))$（@thm:inverse-derivative），这个导函数也连续。所以$f$是$\mathbb{R}$到$J$的微分同胚。

在平面上，辐角无从谈起。$f'$的符号说明$f$沿直线向哪个方向移动，中值定理把它变成全局结论。$\det D\mathbf{f}$的符号只说明$\mathbf{f}$在每一点附近保持定向。指数映射处处有$\det D\mathbf{f} > 0$，并且它让每条竖直线绕原点无限次旋转。
:::

::: solution exr:inv-cusp
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 0 \\ y & 3y^2 + x \end{bmatrix}$，所以$\det D\mathbf{f} = 3y^2 + x$。它在抛物线$x = -3y^2$上为零，这条抛物线向左开口。
2. $\mathbf{f}(-t^2, y) = (-t^2, \ y(y - t)(y + t))$，所以三个点$(-t^2, 0)$和$(-t^2, \pm t)$的像是$(-t^2, 0)$。当$t \to 0$时，它们趋于原点，所以原点附近的每个圆盘里都有三个点，它们的像是同一点。
3. 若$\mathbf{f}(x, y) = \mathbf{f}(x', y')$，则$x = x'$且$y^3 + xy = y'^3 + xy'$。对于$x > 0$，函数$y \mapsto y^3 + xy$的导数为$3y^2 + x > 0$，因此它是严格递增的，且$y = y'$。
:::

::: solution exr:inv-perturbation
1. 对每个$\mathbf{h}$，$\mathbf{h} = A^{-1}N\mathbf{h} - A^{-1}(N - A)\mathbf{h}$，所以$\lVert \mathbf{h} \rVert \le \lVert A^{-1} \rVert \, \lVert N\mathbf{h} \rVert + \theta \lVert \mathbf{h} \rVert$，并且
$$ \lVert \mathbf{h} \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \theta} \, \lVert N\mathbf{h} \rVert . $$
若$N\mathbf{h} = \mathbf{0}$，则$\mathbf{h} = \mathbf{0}$，所以$N$可逆（@thm:invertible-matrix）。由$\mathbf{h} = N^{-1}\mathbf{k}$可得$\lVert N^{-1} \rVert$的界。
2. $N^{-1} - A^{-1} = N^{-1}(A - N)A^{-1}$，展开相乘即可看出。由@prop:rn-operator-norm-rules和第一部分，$\lVert N^{-1} - A^{-1} \rVert \le \lVert N^{-1} \rVert \, \lVert A - N \rVert \, \lVert A^{-1} \rVert \le \lVert A^{-1} \rVert^2 \lVert N - A \rVert/(1 - \theta)$。若$N \to A$，右边趋于$0$，当$N$接近$A$时$\theta = \tfrac12$成立。所以$N^{-1} \to A^{-1}$。
:::

::: solution exr:inv-newton-compute
1. 从$(2, 2, 0)$出发，迭代收敛到$(1, 2, 1)$。从$(2, 1, 1)$出发，迭代收敛到另一个解，约为$(1.94823, 0.80282, 1.24895)$：它的坐标之和为$4$，平方和为$6$，且$1.24895^3 \approx 1.94823$。
2. 误差如下：

| $k$ | 从$(2, 2, 0)$出发 | 从$(2, 1, 1)$出发 |
| --- | --- | --- |
| 0 | $1.414$ | $3.218 \cdot 10^{-1}$ |
| 1 | $1.871$ | $1.683 \cdot 10^{-1}$ |
| 2 | $7.071 \cdot 10^{-1}$ | $1.706 \cdot 10^{-2}$ |
| 3 | $1.700 \cdot 10^{-1}$ | $1.969 \cdot 10^{-4}$ |
| 4 | $1.539 \cdot 10^{-2}$ | $2.577 \cdot 10^{-8}$ |
| 5 | $1.496 \cdot 10^{-4}$ | |
| 6 | $1.446 \cdot 10^{-8}$ | |

从$(2, 2, 0)$出发，第一步误差反而增大：起点离@thm:newton-rn太远。此后，每一步误差的指数大约翻倍，$\log_{10} e_k$的图形向下弯，与@fig:inv-newton-rn-steps中的一样。
3. 在$(1.5, 1.5, 1.5)$处，雅可比矩阵的各行是$(3, 3, 3)$、$(1, 1, 1)$和$(1, 0, -6.75)$。前两行成比例，所以矩阵奇异，Go 函数返回零主元的错误信息。
:::

::: solution exr:inv-from-implicit
设$\mathbf{b} = \mathbf{f}(\mathbf{a})$。映射$\mathbf{F}(\mathbf{y}, \mathbf{x}) = \mathbf{f}(\mathbf{x}) - \mathbf{y}$在$\mathbb{R}^{2n}$的开集$\mathbb{R}^n \times U$上是$C^1$类，$\mathbf{F}(\mathbf{b}, \mathbf{a}) = \mathbf{0}$，其雅可比矩阵为$\begin{bmatrix} -I & D\mathbf{f}(\mathbf{x}) \end{bmatrix}$。$\mathbf{x}$在$(\mathbf{b}, \mathbf{a})$处的块是$D\mathbf{f}(\mathbf{a})$，它可逆。由@thm:implicit-function，存在$\mathbb{R}^n$的开集$V'$，满足$\mathbf{b} \in V'$；存在开集$W'$，满足$(\mathbf{b}, \mathbf{a}) \in W'$；以及$C^1$映射$\boldsymbol{\varphi} \colon V' \to \mathbb{R}^n$，使得
$$ \{ (\mathbf{y}, \mathbf{x}) \in W' : \mathbf{f}(\mathbf{x}) = \mathbf{y} \} = \{ (\mathbf{y}, \boldsymbol{\varphi}(\mathbf{y})) : \mathbf{y} \in V' \} . $$
设$V = \{\mathbf{x} \in U : (\mathbf{f}(\mathbf{x}), \mathbf{x}) \in W'\}$和$W = V'$。由于$V$是连续映射$\mathbf{x} \mapsto (\mathbf{f}(\mathbf{x}), \mathbf{x})$在$U$上对于$W'$的原像，所以它是开集，并且包含$\mathbf{a}$。

对于$V$中的$\mathbf{x}$，点$(\mathbf{f}(\mathbf{x}), \mathbf{x})$位于左边的集合中，因此$\mathbf{f}(\mathbf{x}) \in V'$，且$\mathbf{x} = \boldsymbol{\varphi}(\mathbf{f}(\mathbf{x}))$。所以$\mathbf{f}$在$V$上是一一对应的，且$\mathbf{f}(V) \subseteq W$。对于$W$中的$\mathbf{y}$，点$(\mathbf{y}, \boldsymbol{\varphi}(\mathbf{y}))$位于$W'$中，且$\mathbf{f}(\boldsymbol{\varphi}(\mathbf{y})) = \mathbf{y}$。因此$\boldsymbol{\varphi}(\mathbf{y})$位于$V$中，且$\mathbf{y} = \mathbf{f}(\boldsymbol{\varphi}(\mathbf{y}))$位于$\mathbf{f}(V)$中。所以$\mathbf{f}$将$V$一一对应地映到$W$上，其逆映射$\boldsymbol{\varphi}$属于$C^1$类。公式@eq:inv-implicit-jacobian给出$D\boldsymbol{\varphi}(\mathbf{y}) = -D\mathbf{f}(\mathbf{x})^{-1}(-I) = D\mathbf{f}(\mathbf{x})^{-1}$，其中$\mathbf{x} = \boldsymbol{\varphi}(\mathbf{y})$，如@eq:inv-ift-derivative所示。所以这两个定理等价：彼此可以推导。
:::

::: solution exr:inv-system-near
1. 在顺序$(x, y, z, u)$下，原点处的雅可比矩阵是$\begin{bmatrix} 1 & 1 & 1 & 0 \\ 1 & -1 & 1 & 1 \end{bmatrix}$。由$(x, y)$得到的分块是$B = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$，其中$\det B = -2$；由$(z, u)$得到的分块是$A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$。取$B^{-1} = \tfrac12 \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$，
$$ -B^{-1}A = -\frac12 \begin{bmatrix} 2 & 1 \\ 0 & -1 \end{bmatrix} = \begin{bmatrix} -1 & -\tfrac12 \\ 0 & \tfrac12 \end{bmatrix} . $$
所以 $\partial x/\partial z = -1$、$\partial x/\partial u = -\tfrac12$、$\partial y/\partial z = 0$ 和 $\partial y/\partial u = \tfrac12$。
2. 估计值为$x \approx -0.1 - 0.1 = -0.2$和$y \approx 0.1$。该方程组关于$x$和$y$是线性的：两式相加、相减，分别得到$x = -\tfrac12(2z + u + u^2 + z^3) = -0.2205$和$y = \tfrac12(u - u^2 + z^3) = 0.0805$。
3. 各列依次为：对应$x$的$(1, 1)$，对应$y$的$(1, -1)$，对应$z$的$(1, 1)$，对应$u$的$(0, 1)$。除$x$与$z$这一对相等外，其余每一对列都构成可逆矩阵。因此除$(x, z)$外，该定理适用于所有配对。假设$x = \psi_1(y, u)$与$z = \psi_2(y, u)$在原点附近是$C^1$的，且$\psi_1(0, 0) = \psi_2(0, 0) = 0$，然后解这个方程组。在原点处对两个方程关于$y$求导，此处$z = 0$：
$$ \partial_y \psi_1 + 1 + \partial_y \psi_2 = 0, \qquad \partial_y \psi_1 - 1 + \partial_y \psi_2 = 0 . $$
相减得$2 = 0$，矛盾。因此不存在这样的函数。
:::

::: solution exr:inv-global-lipschitz
1. 固定$\mathbf{y}$。方程$\mathbf{f}(\mathbf{x}) = \mathbf{y}$表示$\mathbf{x} = \mathbf{y} - \mathbf{g}(\mathbf{x})$。映射$\mathbf{x} \mapsto \mathbf{y} - \mathbf{g}(\mathbf{x})$是闭集$\mathbb{R}^n$上的压缩映射，压缩常数为$L$，因此由@thm:contraction-rn可知，它有且只有一个不动点。所以$\mathbf{f}$是双射。对所有$\mathbf{x}, \mathbf{x}'$，
$$ \lVert \mathbf{x} - \mathbf{x}' \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert + \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{x}') \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert + L \lVert \mathbf{x} - \mathbf{x}' \rVert , $$
所以 $\lVert \mathbf{x} - \mathbf{x}' \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert/(1 - L)$。结合 $\mathbf{x} = \mathbf{f}^{-1}(\mathbf{y})$ 和 $\mathbf{x}' = \mathbf{f}^{-1}(\mathbf{y}')$，这就是结论。
2. 对每个$\mathbf{h}$，$D\mathbf{g}(\mathbf{x})\mathbf{h}$是$\big(\mathbf{g}(\mathbf{x} + t\mathbf{h}) - \mathbf{g}(\mathbf{x})\big)/t$当$t \to 0^+$时的极限，且这些商的范数至多为$L\lVert \mathbf{h} \rVert$。所以$\lVert D\mathbf{g}(\mathbf{x}) \rVert \le L$。若$D\mathbf{f}(\mathbf{x})\mathbf{h} = \mathbf{h} + D\mathbf{g}(\mathbf{x})\mathbf{h} = \mathbf{0}$，则$\lVert \mathbf{h} \rVert \le L\lVert \mathbf{h} \rVert$，所以$\mathbf{h} = \mathbf{0}$，从而$D\mathbf{f}(\mathbf{x})$可逆。由@thm:inverse-function知，每个点$\mathbf{x}$的周围都有一个开集$V$，$\mathbf{f}$把它映到一个开集$W$上，且其逆映射属于$C^1$类。由于$\mathbf{f}$在$\mathbb{R}^n$上是一一对应的，这个局部逆就是$\mathbf{f}^{-1}$在$W$上的限制。因此$\mathbf{f}^{-1}$在每一点附近都有连续的偏导数，且$\mathbf{f}$是$\mathbb{R}^n$到$\mathbb{R}^n$的微分同胚。
:::

::: solution exr:inv-open-map
设$O \subseteq U$为开集，$\mathbf{a} \in O$，且$\mathbf{c} = \mathbf{F}(\mathbf{a})$。我们在$\mathbf{c}$周围找到一个包含在$\mathbf{F}(O)$中的球。若$m = n$，则矩阵$D\mathbf{F}(\mathbf{a})$可逆，且对$O$上的$\mathbf{F}$应用@thm:inverse-function，得到一个包含$\mathbf{c}$的开集$W \subseteq \mathbf{F}(O)$。

设$m < n$。重新给坐标编号，使$D\mathbf{F}(\mathbf{a})$的最后$m$列构成可逆矩阵，并写成$\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$。如同@thm:implicit-function的证明中一样，映射$\mathbf{G}(\mathbf{u}, \mathbf{w}) = (\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w}))$在$O$上于$\mathbf{a}$处的雅可比矩阵可逆。因此，它把含$\mathbf{a} \in W_0$的开集$W_0 \subseteq O$映到含$(\mathbf{b}, \mathbf{c})$的开集$W'$上。取$\varepsilon > 0$，使$B((\mathbf{b}, \mathbf{c}), \varepsilon) \subseteq W'$。对于$\mathbb{R}^m$中满足$\lVert \mathbf{z} - \mathbf{c} \rVert < \varepsilon$的$\mathbf{z}$，点$(\mathbf{b}, \mathbf{z})$在这个球内，所以$(\mathbf{b}, \mathbf{z}) = \mathbf{G}(\mathbf{x})$对某个$W_0$中的$\mathbf{x}$成立，进而$\mathbf{z} = \mathbf{F}(\mathbf{x})$。所以球$B(\mathbf{c}, \varepsilon)$包含在$\mathbf{F}(O)$中。由于$\mathbf{a}$是$O$中的任意一点，集合$\mathbf{F}(O)$是开集。
:::

::: solution exr:inv-kantorovich
1. 设$\mathbf{d} = \mathbf{y} - \mathbf{x}$和$\mathbf{R} = \mathbf{F}(\mathbf{y}) - \mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x})\mathbf{d}$。若$\mathbf{R} = \mathbf{0}$，则无需证明。否则取$\mathbf{w} = \mathbf{R}/\lVert \mathbf{R} \rVert$。从$\mathbf{x}$到$\mathbf{y}$的线段在凸集$\bar B$内。由链式法则得$\psi'(t) = \mathbf{w} \cdot \big(D\mathbf{F}(\mathbf{x} + t\mathbf{d}) - D\mathbf{F}(\mathbf{x})\big)\mathbf{d}$，它连续；又由柯西-施瓦茨不等式得$|\psi'(t)| \le \gamma t \lVert \mathbf{d} \rVert^2$。所以
$$ \lVert \mathbf{R} \rVert = \psi(1) - \psi(0) = \int_0^1 \psi'(t) \, dt \le \int_0^1 \gamma t \lVert \mathbf{d} \rVert^2 \, dt = \frac{\gamma}{2} \lVert \mathbf{d} \rVert^2 . $$
2. $\lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \rVert \, \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x}_0) \rVert \le \beta\gamma t = Kt < 1$. @exr:inv-perturbation与$A = D\mathbf{F}(\mathbf{x}_0)$及$\theta = Kt$结合可得该结论。
3. $p$的根为$(1 \pm \sqrt{1 - 2h})/K$，所以$0 < t^* \le 1/K$，且$p'(t) = Kt - 1 < 0$对于$t < 1/K$成立。令$t_k < t^*$。则$p(t_k) > p(t^*) = 0$，因为$p$在$[t_k, t^*]$上是递减的，且$p'(t_k) < 0$，所以$t_{k+1} = t_k - p(t_k)/p'(t_k) > t_k$。切线$\ell(t) = p(t_k) + p'(t_k)(t - t_k)$满足$p(t) - \ell(t) = \tfrac{K}{2}(t - t_k)^2$，所以$\ell(t^*) < p(t^*) = 0$。由于$\ell$随$\ell(t_{k+1}) = 0$递减，我们得到$t_{k+1} < t^*$。因此$(t_k)$是递增的，并且被$t^*$所限制，其极限为$s \le t^*$。由$p(t_k) = (t_{k+1} - t_k)(1 - Kt_k)$和$t_{k+1} - t_k \to 0$可得$p(s) = 0$，所以$s = t^*$，即较小的根。另请注意恒等式$p(t_{k+1}) = p(t_{k+1}) - p(t_k) - p'(t_k)(t_{k+1} - t_k) = \tfrac{K}{2}(t_{k+1} - t_k)^2$。
4. 我们有$t_1 = \eta$和$\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = \lVert D\mathbf{F}(\mathbf{x}_0)^{-1}\mathbf{F}(\mathbf{x}_0) \rVert \le \eta$，所以关于$k = 0$的结论成立，且$\mathbf{x}_1$在$\bar B$中。假设这些结论对一直到$\mathbf{x}_k$都成立，其中$k \ge 1$。由于$\lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_k < t^* \le 1/K$，第2部分说明$D\mathbf{F}(\mathbf{x}_k)$可逆，且$\lVert D\mathbf{F}(\mathbf{x}_k)^{-1} \rVert \le \beta/(1 - Kt_k)$，所以$\mathbf{x}_{k+1}$有定义。从$\mathbf{x}_{k-1}$出发作一步牛顿迭代，得到$\mathbf{F}(\mathbf{x}_{k-1}) + D\mathbf{F}(\mathbf{x}_{k-1})(\mathbf{x}_k - \mathbf{x}_{k-1}) = \mathbf{0}$，因此由第1部分
$$ \lVert \mathbf{F}(\mathbf{x}_k) \rVert = \lVert \mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{x}_{k-1}) - D\mathbf{F}(\mathbf{x}_{k-1})(\mathbf{x}_k - \mathbf{x}_{k-1}) \rVert \le \frac{\gamma}{2}(t_k - t_{k-1})^2 . $$
于是，利用第3部分的恒等式，
$$ \lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert \le \frac{\beta}{1 - Kt_k} \cdot \frac{\gamma}{2} (t_k - t_{k-1})^2 = \frac{p(t_k)}{1 - Kt_k} = t_{k+1} - t_k , $$
和 $\lVert \mathbf{x}_{k+1} - \mathbf{x}_0 \rVert \le \lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert + \lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_{k+1}$。
5. 当$j > k$时，$\lVert \mathbf{x}_j - \mathbf{x}_k \rVert \le t_j - t_k \le t^* - t_k \to 0$，所以$(\mathbf{x}_k)$是柯西序列。它收敛到一点$\mathbf{p}$（@prop:top-cauchy-complete），该点属于闭球$\bar B$，且$\lVert \mathbf{p} - \mathbf{x}_k \rVert \le t^* - t_k$。由第4部分，$\lVert \mathbf{F}(\mathbf{x}_k) \rVert \le \tfrac{\gamma}{2}(t_k - t_{k-1})^2 \to 0$；又$\mathbf{F}$连续，所以$\mathbf{F}(\mathbf{p}) = \mathbf{0}$。
:::
