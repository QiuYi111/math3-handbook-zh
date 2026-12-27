---
title: 答案与解法
---

## 自我检测

::: answer chk:cov-linear
1. 设$u = x - y$，$v = x + 3y$。平行四边形是在矩阵$M = \begin{bmatrix} 1 & -1 \\ 1 & 3 \end{bmatrix}$的作用下像落在矩形$R = [0, 2] \times [0, 4]$内的点的集合，因此它是$M^{-1}(R)$。由@eq:cov-linear-volume可知，其面积为$|\det M^{-1}| \, v(R) = \frac{8}{4} = 2$。
2. 绕原点的旋转把圆盘$D$映到自身，并且$|\det A| = |\cos^2\alpha + \sin^2\alpha| = 1$。所以@eq:cov-linear-integral可写成$\iint_D f = \iint_D f \circ A$。
:::

::: answer chk:cov-theorem
1. 雅可比矩阵是 $\begin{bmatrix} 2u & -2v \\ 2v & 2u \end{bmatrix}$，因此 $\partial(x, y)/\partial(u, v) = 4u^2 + 4v^2$。
2. 在@ex:cov-hyperbolas的变量$y/x = v$下，积分是$\int_1^2 \int_1^2 v \cdot \frac{1}{2v} \, du \, dv = \frac12$。
3. 左边是$\int_0^1 1 \, du = 1$，右边是$\int_{-1}^1 2|u| \, du = 2$。该映射在内部$(-1, 1)$上不是单射，因为$u$和$-u$有相同的像，且它将$[0, 1]$覆盖了两次。它的导数在$u = 0$处也为0。
:::

::: answer chk:cov-polar
1. 在极坐标下 $x^2 + y^2 = r^2$，因此积分是 $\int_0^{2\pi} \int_0^2 r^3 \, dr \, d\theta = 2\pi \cdot 4 = 8\pi$。
2. 面积是 $\int_{-\pi/4}^{\pi/4} \int_0^{\cos 2\theta} r \, dr \, d\theta = \frac12 \int_{-\pi/4}^{\pi/4} \cos^2 2\theta \, d\theta = \frac12 \cdot \frac{\pi}{4} = \frac{\pi}{8}$。
3. $\int_0^\pi \int_0^1 r\sin\theta \cdot r \, dr \, d\theta = \frac13 \cdot 2 = \frac23$，这是@ex:mult-half-disc的值。这里的积分是单变量两个积分的乘积。
:::

::: answer chk:cov-spherical
1. 这个立体在单位圆盘上是$r^2 \le z \le 1$，因此其体积为$\int_0^{2\pi} \int_0^1 (1 - r^2) \, r \, dr \, d\theta = 2\pi \big( \frac12 - \frac14 \big) = \frac{\pi}{2}$。
2. $\int_0^{2\pi} \int_0^\pi \int_0^1 \rho^2 \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac15 = \frac{4\pi}{5}$.
3. $\int_0^{2\pi} \int_0^{\pi/2} \int_1^2 \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 1 \cdot \frac73 = \frac{14\pi}{3}$. 这是半径为 2 和 1 的球的体积差的一半。
:::

::: answer chk:cov-ball
1. $\omega_4 = \frac{2\pi}{4} \omega_2 = \frac{\pi^2}{2} \approx 4.935$ 和 $\omega_5 = \frac{2\pi}{5} \omega_3 = \frac{8\pi^2}{15} \approx 5.264$。
2. 由@eq:cov-ball-scaling可知，半径为$\frac12$的球体体积为$2^{-10} \omega_{10}$，因此其份额为$2^{-10} \approx 0.001$，约为千分之一。几乎全部体积都集中在表面附近。
:::

::: answer chk:cov-gaussian
1. 这里 $A = \begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$，所以由 @eq:cov-gauss-rn可知，该积分是 $\pi / \sqrt6 \approx 1.283$。它也是单变量两个积分 $\sqrt{\pi/2}$ 和 $\sqrt{\pi/3}$ 的乘积。
2. 指数是$-\big( (x + y)^2 + z^2 \big)$，且二次型矩阵的行列式为 0，因此@prop:gaussian-integral-rn不适用。积分发散。在直线$x = -y$上，当$z = 0$时被积函数为 1。令新变量$u = x + y$、$w = x - y$、$z$，其雅可比行列式的绝对值为$\frac12$。区域$|w| \le L$上的积分为$\frac12 \cdot 2L \cdot \sqrt\pi \cdot \sqrt\pi = \pi L$，它随着$L$趋于无穷大。
:::

## 习题

::: solution exr:cov-polar-practice
1. $\int_0^{2\pi} \int_1^2 \frac{1}{r^2} \, r \, dr \, d\theta = 2\pi \ln 2 \approx 4.355$.
2. $\int_0^{2\pi} \int_0^1 r \cdot r \, dr \, d\theta = \frac{2\pi}{3}$.
3. 该区域是$0 \le x \le 1$，$0 \le y \le \sqrt{1 - x^2}$，即第一象限中的单位圆盘的四分之一。在极坐标下，它表示为$0 \le r \le 1$，$0 \le \theta \le \frac{\pi}{2}$，被积函数是$r^3$。因此，积分是$\int_0^{\pi/2} \int_0^1 r^3 \cdot r \, dr \, d\theta = \frac{\pi}{2} \cdot \frac15 = \frac{\pi}{10}$。
:::

::: solution exr:cov-space-practice
1. 该立体在圆盘$r \le 2$上是$r^2 \le z \le 4$。它的体积是$\int_0^{2\pi} \int_0^2 (4 - r^2) \, r \, dr \, d\theta = 2\pi (8 - 4) = 8\pi$。
2. $\int_0^{2\pi} \int_0^\pi \int_0^2 \rho^4 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac{32}{5} = \frac{128\pi}{5}$.
3. $\iiint_H z \, dV = \int_0^{2\pi} \int_0^{\pi/2} \int_0^1 \rho\cos\varphi \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot \frac12 \cdot \frac14 = \frac{\pi}{4}$。$H$的体积为$\frac{2\pi}{3}$。由对称性，质心位于$z$轴上，高度为$\frac{\pi/4}{2\pi/3} = \frac38$。
:::

::: solution exr:cov-linear-practice
矩阵$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$将$(1, 0)$、$(0, 1)$和$(1, 1)$分别映到$(2, 1)$、$(1, 2)$和$(3, 3)$，因此$T = A([0, 1]^2)$，并且$\det A = 3$。对于$(x, y) = A(u, v)$，我们有$x + y = 3u + 3v$。由@eq:cov-linear-integral，
$$ \iint_T (x + y) \, dA = 3 \int_0^1 \int_0^1 3(u + v) \, du \, dv = 9 \cdot 1 = 9 . $$
:::

::: solution exr:cov-jacobian-practice
1. 雅可比矩阵是 $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$，其行列式为 $-2$。该变换将面积乘以 2。
2. 雅可比矩阵是 $\begin{pmatrix} a\cos\theta & -a r \sin\theta \\ b \sin\theta & b r \cos\theta \end{pmatrix}$，其行列式为 $ab r(\cos^2\theta + \sin^2\theta) = abr$。
3. 雅可比矩阵是$\begin{pmatrix} e^u \cos v & -e^u \sin v \\ e^u \sin v & e^u \cos v \end{pmatrix}$，其行列式为$e^{2u} > 0$。该映射在$\mathbb{R}^2$上不是单射，因为$(u, v)$和$(u, v + 2\pi)$的像相同。在条带区域上它是单射：$e^u$是像点到原点的距离，因此给出$u$，而$v$是像点的角度，在$(-\pi, \pi)$中唯一确定。雅可比行列式处处不为零，只保证映射在每个点附近是单射，并不保证在整个集合上是单射。
:::

::: solution exr:cov-triangle
线性映射的逆由$x = \frac{u + v}{2}$、$y = \frac{v - u}{2}$给出，其行列式为$\frac12$。条件$x \ge 0$、$y \ge 0$和$x + y \le 1$变为$u \ge -v$、$u \le v$和$v \le 1$。因此，在$T$中满足$x + y \ge \delta$的部分$T_\delta$，是梯形$\delta \le v \le 1$、$-v \le u \le v$的像，在该梯形上被积函数$e^{u/v}$连续。由@eq:cov-linear-integral及富比尼定理，
$$ \iint_{T_\delta} e^{(x - y)/(x + y)} \, dA = \frac12 \int_\delta^1 \int_{-v}^{v} e^{u/v} \, du \, dv = \frac12 \int_\delta^1 v \big( e - e^{-1} \big) \, dv = \frac{e - e^{-1}}{4} \big( 1 - \delta^2 \big) . $$
在面积为$\delta^2/2$的三角形区域$T$的其余部分上，被积函数介于$e^{-1}$与$e$之间，因此其贡献趋于 0。由@thm:mult-integrable-content-zero，该函数在$T$上可积，因为它有界且除一点外连续。所以积分值为$\frac{e - e^{-1}}{4} \approx 0.588$。
:::

::: solution exr:cov-rotated-square
逆映射由$x = \frac{u + v}{2}$、$y = \frac{v - u}{2}$给出，其中$\frac{\partial(x, y)}{\partial(u, v)} = \frac14 + \frac14 = \frac12$。四个顶点映到$(u, v) = (\pi, \pi)$、$(\pi, 3\pi)$、$(-\pi, 3\pi)$和$(-\pi, \pi)$，因此$R$是矩形$[-\pi, \pi] \times [\pi, 3\pi]$的像。由@thm:linear-change-volume，
$$ \iint_R (x - y)^2 \sin^2(x + y) \, dA = \frac12 \int_{-\pi}^{\pi} u^2 \, du \int_{\pi}^{3\pi} \sin^2 v \, dv = \frac12 \cdot \frac{2\pi^3}{3} \cdot \pi = \frac{\pi^4}{3} . $$
:::

::: solution exr:cov-ellipsoid
1. 映射$\boldsymbol{\Phi}(r, \theta) = (ar\cos\theta, \, br\sin\theta)$的雅可比行列式为$abr$。它将矩形$[0, 1] \times [0, 2\pi]$映到椭圆上，并满足@cor:cov-boundary的条件，因此面积为$\int_0^{2\pi} \int_0^1 abr \, dr \, d\theta = \pi ab$，如@ex:cov-ellipse所示。
2. 对角矩阵$a, b, c$将单位球映到椭球，因为$(au, bv, cw)$满足椭球的不等式，当且仅当$u^2 + v^2 + w^2 \le 1$。由@thm:linear-change-volume可知，体积为$abc \cdot \frac43 \pi = \frac43 \pi abc$。
3. 写出$A = Q \Lambda Q^{\mathsf T}$，其中$Q$是正交矩阵，$\Lambda$是对角矩阵，其特征值为$\lambda_1, \lambda_2 > 0$，并令$B = Q \Lambda^{-1/2}$。对于$\mathbf{x} = B\mathbf{u}$，得到$\mathbf{x} \cdot A\mathbf{x} = \mathbf{u} \cdot \Lambda^{-1/2} \Lambda \Lambda^{-1/2} \mathbf{u} = \lVert \mathbf{u} \rVert^2$。因此$B$将单位圆盘映到椭圆上，面积为$|\det B| \, \pi = \pi / \sqrt{\lambda_1 \lambda_2} = \pi / \sqrt{\det A}$。
:::

::: solution exr:cov-ball-mass
1. $m = \int_0^{2\pi} \int_0^\pi \int_0^R \delta_0 \big( 1 - \frac{\rho}{R} \big) \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi\delta_0 \Big( \frac{R^3}{3} - \frac{R^3}{4} \Big) = \frac{\pi \delta_0 R^3}{3}$.
2. 到$z$轴的平方距离是$x^2 + y^2 = \rho^2 \sin^2\varphi$，且$\int_0^\pi \sin^3\varphi \, d\varphi = \frac43$。所以
$$ I = 2\pi \cdot \frac43 \cdot \delta_0 \int_0^R \Big( 1 - \frac{\rho}{R} \Big) \rho^4 \, d\rho = \frac{8\pi\delta_0}{3} \Big( \frac{R^5}{5} - \frac{R^5}{6} \Big) = \frac{4\pi\delta_0 R^5}{45} , $$
并且$k = I / (mR^2) = \frac{4}{45} \cdot 3 = \frac{4}{15} \approx 0.267$。这小于$\frac25$，因为更多的质量靠近中心，接近轴。地球核心的密度更大，其测得的$k$约为$0.33$。
3. 由对称性，质心位于$z$轴上。如同@exr:cov-space-practice，$\iiint z \, dV = 2\pi \cdot \frac12 \cdot \frac{R^4}{4} = \frac{\pi R^4}{4}$，并且体积为$\frac{2\pi R^3}{3}$。所以$\bar z = \frac38 R$。
:::

::: solution exr:cov-half-disc
1. 由对称性 $\bar x = 0$。面积为 $A = \frac{\pi R^2}{2}$，在极坐标下为 $\iint_H y \, dA = \int_0^\pi \int_0^R r \sin\theta \cdot r \, dr \, d\theta = \frac{R^3}{3} \cdot 2 = \frac{2R^3}{3}$。因此 $\bar y = \frac{2R^3/3}{\pi R^2/2} = \frac{4R}{3\pi}$。
2. $2\pi \bar y A = 2\pi \cdot \frac{4R}{3\pi} \cdot \frac{\pi R^2}{2} = \frac43 \pi R^3$，球的体积（@ex:cov-ball-volume）。
3. 使用坐标$(x, r, \theta) \mapsto (x, r\cos\theta, r\sin\theta)$，即以$x$轴为轴的柱坐标。其雅可比行列式为$r$，相当于把@eq:cov-cylindrical的映射中的坐标轴角色互换。立体$S$是$D \times [0, 2\pi]$的像，其中$(x, r)$在$D$上取值，而$r$起$y$的作用。所以
$$ v(S) = \int_0^{2\pi} \iint_D r \, dA \, d\theta = 2\pi \iint_D y \, dA = 2\pi \bar y \, v(D) . $$
该映射在$r = 0$处以及在$\theta \in \{0, 2\pi\}$处不是单射，但这些点位于$D \times [0, 2\pi]$的边界上，而该边界是测度为零的集合，因此@cor:cov-boundary适用。
:::

::: solution exr:cov-ball-recursion
1. 对$-1 \le t \le 1$，单位球在$x_n = t$处的截面是$\mathbb{R}^{n-1}$中半径为$\sqrt{1 - t^2}$的球，由@eq:cov-ball-scaling知其体积为$\omega_{n-1} (1 - t^2)^{(n-1)/2}$。以$x_n$为外层变量应用富比尼定理，得到$\omega_n = \omega_{n-1} W_n$。
2. 由$t = \sin s$，$W_n = \int_{-\pi/2}^{\pi/2} \cos^n s \, ds = 2 I_n$与$I_n = \int_0^{\pi/2} \cos^n s \, ds$。由$I_0 = \frac{\pi}{2}$、$I_1 = 1$和$I_n = \frac{n-1}{n} I_{n-2}$，得$W_2 = \frac{\pi}{2}$、$W_3 = \frac43$、$W_4 = \frac{3\pi}{8}$和$W_5 = \frac{16}{15}$。因此$\omega_2 = 2 \cdot \frac{\pi}{2} = \pi$、$\omega_3 = \frac43 \pi$、$\omega_4 = \frac43 \pi \cdot \frac{3\pi}{8} = \frac{\pi^2}{2}$和$\omega_5 = \frac{\pi^2}{2} \cdot \frac{16}{15} = \frac{8\pi^2}{15}$，即@thm:volume-ball的值。
3. 当$n = 1$时：$\Gamma(\frac32) = \frac12 \Gamma(\frac12) = \frac{\sqrt\pi}{2}$，因此公式给出$\sqrt\pi / \frac{\sqrt\pi}{2} = 2$。当$n = 2$时：$\pi / \Gamma(2) = \pi$。如果公式对$n - 2$成立，则由@eq:cov-ball-recursion
$$ \omega_n = \frac{2\pi}{n} \cdot \frac{\pi^{(n-2)/2}}{\Gamma\big( \frac{n}{2} \big)} = \frac{\pi^{n/2}}{\frac{n}{2} \, \Gamma\big( \frac{n}{2} \big)} = \frac{\pi^{n/2}}{\Gamma\big( \frac{n}{2} + 1 \big)} . $$
$\Gamma(\frac12) = \int_0^\infty t^{-1/2} e^{-t} \, dt$的值，经$t = s^2$变为$2\int_0^\infty e^{-s^2} \, ds = \sqrt\pi$，依据是@prop:gaussian-integral-polar。
4. 由$s = r^2$，$\int_0^\infty e^{-r^2} r^{n-1} \, dr = \frac12 \int_0^\infty e^{-s} s^{n/2 - 1} \, ds = \frac12 \Gamma\big( \frac{n}{2} \big)$。所以@eq:cov-gauss-standard给出$\pi^{n/2} = n\omega_n \cdot \frac12 \Gamma\big( \frac{n}{2} \big) = \omega_n \Gamma\big( \frac{n}{2} + 1 \big)$，即同一公式。
:::

::: solution exr:cov-gaussian-matrix
1. 指数为$-\mathbf{x} \cdot A\mathbf{x}$，其中$A = \begin{bmatrix} 2 & 1 \\ 1 & 5 \end{bmatrix}$。这个矩阵是正定的，因为$2 > 0$且$\det A = 9 > 0$。由@eq:cov-gauss-rn，积分为$\pi / \sqrt9 = \pi/3$。
2. 设$\mathbf{c} = \frac12 A^{-1}\mathbf{b}$，使$2A\mathbf{c} = \mathbf{b}$，并令$\mathbf{x} = \mathbf{y} + \mathbf{c}$。由于$A$是对称矩阵，
$$ -\mathbf{x} \cdot A\mathbf{x} + \mathbf{b} \cdot \mathbf{x} = -\mathbf{y} \cdot A\mathbf{y} - 2\mathbf{c} \cdot A\mathbf{y} - \mathbf{c} \cdot A\mathbf{c} + \mathbf{b} \cdot \mathbf{y} + \mathbf{b} \cdot \mathbf{c} = -\mathbf{y} \cdot A\mathbf{y} + \tfrac12 \mathbf{b} \cdot \mathbf{c} , $$
因为$2\mathbf{c} \cdot A\mathbf{y} = \mathbf{b} \cdot \mathbf{y}$且$\mathbf{c} \cdot A\mathbf{c} = \frac12 \mathbf{b} \cdot \mathbf{c}$。这里$\frac12 \mathbf{b} \cdot \mathbf{c} = \frac14 \mathbf{b} \cdot A^{-1}\mathbf{b}$。平移$\mathbf{y} \mapsto \mathbf{y} + \mathbf{c}$不改变正函数在$\mathbb{R}^n$上的积分。事实上，以$\mathbf{c}$为中心、半径为$R$的球夹在以原点为中心、半径分别为$R - \lVert \mathbf{c} \rVert$和$R + \lVert \mathbf{c} \rVert$的两个球之间，因此这两族球上的积分极限相等。再由@eq:cov-gauss-rn即得结论。
3. 密度是$\varphi(\mathbf{x}) = (2\pi)^{-n/2} (\det\Sigma)^{-1/2} e^{-\mathbf{x} \cdot \Sigma^{-1}\mathbf{x}/2}$。把第2部分用于$A = \frac12 \Sigma^{-1}$和$\mathbf{b} = \mathbf{t}$。于是$A^{-1} = 2\Sigma$且$\sqrt{\det A} = 2^{-n/2} (\det\Sigma)^{-1/2}$，所以
$$ \int e^{\mathbf{t} \cdot \mathbf{x}} \varphi(\mathbf{x}) \, d\mathbf{x} = \frac{1}{(2\pi)^{n/2} \sqrt{\det\Sigma}} \cdot \pi^{n/2} \, 2^{n/2} \sqrt{\det\Sigma} \cdot e^{\mathbf{t} \cdot 2\Sigma\mathbf{t}/4} = e^{\mathbf{t} \cdot \Sigma\mathbf{t}/2} . $$
:::

::: solution exr:cov-improper
1. 被积函数为正，因此可以对圆盘取极限。在半径为$R$的圆盘上，积分是$2\pi \int_0^R \frac{r}{(1 + r^2)^p} \, dr = \pi \int_0^{R^2} (1 + s)^{-p} \, ds$。当$R \to \infty$时，该积分有限，当且仅当$p > 1$，此时它等于$\pi/(p - 1)$。
2. 在球坐标下，半径为$R$的球上的积分是$4\pi \int_0^R \frac{\rho^2}{(1 + \rho^2)^p} \, d\rho$。当$\rho$很大时，被积函数接近$\rho^{2 - 2p}$，所以积分有限当且仅当$2p - 2 > 1$，即$p > \frac32$。
3. 在极坐标下，$E$位于扇形$r \ge 1$，$0 \le \theta \le \frac{\pi}{4}$内，因为$x \ge 1$推出$r \ge 1$。它包含扇形$r \ge \sqrt2$，$0 \le \theta \le \frac{\pi}{4}$，因为在那里$x = r\cos\theta \ge \sqrt2 \cdot \frac{\sqrt2}{2} = 1$且$y \le x$。在扇形$r \ge a$，$0 \le \theta \le \frac{\pi}{4}$上，$r^{-2p}$的积分是$\frac{\pi}{4} \int_a^\infty r^{1 - 2p} \, dr$，它有限当且仅当$p > 1$。所以$E$上的积分有限当且仅当$p > 1$。
:::

::: solution exr:cov-ball-monte-carlo
文件`examples/N2/cubature/ball_test.go`计算了每维$N = 10^6$个点的表格，以及第20维。精确值来自@eq:cov-ball-recursion：

```go file=examples/N2/cubature/ball_test.go region=ballvolume
w := 1.0 // omega_0
if n%2 == 1 {
    w = 2 // omega_1
}
for k := 2 + n%2; k <= n; k += 2 {
    w *= 2 * math.Pi / float64(k)
}
return w
```
其输出内容如下。各列分别为$n$、估计值及其标准误差、精确值、相对误差和相对标准误差。
```text
n=2   3.1413 +- 0.0016  exact 3.1416  error  -0.0%  se/exact  0.1%
n=4   4.9395 +- 0.0074  exact 4.9348  error  +0.1%  se/exact  0.1%
n=6   5.1301 +- 0.0174  exact 5.1677  error  -0.7%  se/exact  0.3%
n=8   4.0438 +- 0.0319  exact 4.0587  error  -0.4%  se/exact  0.8%
n=10  2.5887 +- 0.0514  exact 2.5502  error  +1.5%  se/exact  2.0%
n=12  1.3189 +- 0.0735  exact 1.3353  error  -1.2%  se/exact  5.5%
n=20  0.0000 +- 0.0000  exact 0.0258  error -100.0%  se/exact  0.0%
```
1. 到$n = 12$为止，误差基本保持在两个标准误差以内。相对标准误差从平面上的0.1%增长到第12维的5.5%。在第20维，$10^6$个点没有一个落在球内，估计值为0。
2. 每个点落在球内的概率为$p = \omega_n / 2^n$。在立方体上，球上取1的函数均值为$p$，方差为$p(1 - p)$，因此估计的标准误差为$2^n \sqrt{p(1 - p)/N}$，相对标准误差为$\sqrt{(1 - p)/(pN)}$。由于$p$随$n$迅速减小，该值随之增大。第12维时，$p \approx 3.3 \cdot 10^{-4}$且$\sqrt{1/(pN)} \approx 0.055$，与表中一致。第20维时，$p \approx 2.5 \cdot 10^{-8}$，而10%的相对误差需要$N \approx 1/(0.01 \, p) \approx 4 \cdot 10^9$个点。更好的方法是从正态分布中抽样，或使用递推。
:::

::: solution exr:cov-disc-lean
证明通过`integral_comp_polarCoord_symm`换到极坐标。在目标上，函数$p.1 \cdot f(\mathbf{P}(p))$等于$r \cdot \mathbf{1}_{r < 1}$与常数1的乘积，因为$(r\cos\theta)^2 + (r\sin\theta)^2 = r^2$。关于乘积的富比尼定理，`setIntegral_prod_mul`，把积分拆成$\int_0^1 r \, dr = \frac12$与$(-\pi, \pi)$的长$2\pi$的乘积。本文件可用Mathlib编译：
```lean
import Mathlib.Analysis.SpecialFunctions.PolarCoord
import Mathlib.MeasureTheory.Integral.Prod
import Mathlib.MeasureTheory.Integral.IntervalIntegral.Basic
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic

open MeasureTheory Set Real

/-- The open unit disc in `ℝ × ℝ`, given by `x ^ 2 + y ^ 2 < 1`. -/
def disc : Set (ℝ × ℝ) := {p | p.1 ^ 2 + p.2 ^ 2 < 1}

example : ∫ p : ℝ × ℝ, disc.indicator (fun _ => (1 : ℝ)) p = π := by
  rw [← integral_comp_polarCoord_symm, polarCoord_target]
  have key : ∀ p ∈ Ioi (0 : ℝ) ×ˢ Ioo (-π) π,
      p.1 • disc.indicator (fun _ => (1 : ℝ)) (polarCoord.symm p)
        = (Iio (1 : ℝ)).indicator id p.1 * 1 := by
    rintro ⟨r, θ⟩ ⟨hr, -⟩
    have hr : 0 < r := hr
    have h : (r * cos θ) ^ 2 + (r * sin θ) ^ 2 = r ^ 2 := by
      nlinarith [sin_sq_add_cos_sq θ]
    by_cases h1 : r < 1
    · have : (r * cos θ, r * sin θ) ∈ disc := by
        show (r * cos θ) ^ 2 + (r * sin θ) ^ 2 < 1
        rw [h]; nlinarith
      simp [polarCoord_symm_apply, indicator_of_mem this, h1]
    · have : (r * cos θ, r * sin θ) ∉ disc := by
        show ¬ (r * cos θ) ^ 2 + (r * sin θ) ^ 2 < 1
        rw [h]; nlinarith
      simp [polarCoord_symm_apply, indicator_of_notMem this, h1]
  rw [setIntegral_congr_fun (measurableSet_Ioi.prod measurableSet_Ioo) key,
    Measure.volume_eq_prod,
    setIntegral_prod_mul (fun r : ℝ => (Iio (1 : ℝ)).indicator id r) (fun _ : ℝ => (1 : ℝ))]
  rw [setIntegral_indicator measurableSet_Iio, Ioi_inter_Iio, ← integral_Ioc_eq_integral_Ioo,
    ← intervalIntegral.integral_of_le zero_le_one, integral_id]
  simp [volume_real_Ioo_of_le (by linarith [pi_pos] : -π ≤ π)]
  ring
```
步骤`Measure.volume_eq_prod`是必要的，因为`ℝ × ℝ`上的测度写作`volume`，而`setIntegral_prod_mul`是针对乘积测度给出的。
:::

::: solution exr:cov-full-proof
1. 设$M$是$|h|$的上界，且令$\varepsilon > 0$。把$h$用0延拓到盒子$Q$，使$D$在其内部。由于$\partial D$容度为零，对足够小的$s$，网格中与$\partial D$相交的立方体的总体积小于$\varepsilon$。为此，用有限多个开盒覆盖$\partial D$，总容积小于$\varepsilon/2$，并取$s$小于从$\partial D$到这些开盒并集补集的距离除以$\sqrt n$。与$D$相交的立方体，要么位于$D$内部，要么与$\partial D$相交。在内部的立方体上，$h$一致连续，因此对足够小的$s$，在每个这样的立方体上有$\sup_C h - h \le \varepsilon$。于是$S_s$与$\int_D h$之差，在内部立方体上至多为$\varepsilon \, v(Q)$，在其余立方体上至多为$2M\varepsilon$。
2. 微分同胚是从$U$到开集$V$的同胚，因此它将$U$的开子集映射为开集。所以它将$D$的内部映射到$\boldsymbol{\Phi}(D)$的内部。集合$\boldsymbol{\Phi}(D)$是紧致的，因此它是闭集，且$\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(D) \setminus \operatorname{int} \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(D \setminus \operatorname{int} D) = \boldsymbol{\Phi}(\partial D)$，因为$\boldsymbol{\Phi}$是一一对应的。
3. 由@eq:cov-linear-volume，$v\big( T(C) \big) = |\det T| \, v(C)$。按$\mathbf{p}$平移把每个盒子映成边长相同的盒子。因此它把盒子的划分映成平移后盒子的划分，平移后指示函数的上下和相同，体积也不变。
4. @sec:cov-theorem中@thm:change-of-variables的证明分三步，而第1部分补上了唯一的缺口。对$f \ge 0$，用边长为$s$的网格立方体$C$覆盖$D$。由@lem:cov-near-parallelogram，对中心为$\mathbf{c}$、边长为$(1 + \varepsilon)s$的立方体$C'$，$\boldsymbol{\Phi}(C)$落在$\boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(C' - \mathbf{c})$内。由第3部分，其体积至多为$(1 + \varepsilon)^n |\det J_{\boldsymbol{\Phi}}(\mathbf{c})| \, v(C)$。把所有立方体的$\sup_{\boldsymbol{\Phi}(C)} f$乘以此上界并求和，再令$s \to 0$，然后令$\varepsilon \to 0$。对$h = (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$应用第1部分，并利用$\det J_{\boldsymbol{\Phi}}$的连续性，得到@eq:cov-half。反向不等式是@eq:cov-half，用于$\boldsymbol{\Phi}^{-1}$和函数$(f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$，并用到链式法则$\det J_{\boldsymbol{\Phi}^{-1}}(\boldsymbol{\Phi}(\mathbf{u})) \det J_{\boldsymbol{\Phi}}(\mathbf{u}) = 1$。第2部分与@lem:cov-lipschitz-content-zero表明$\boldsymbol{\Phi}(D)$是若尔当可测的。对任意符号的$f$，加上一个常数即可。
5. 像为$\boldsymbol{\Phi}(D) = [-1, 1]^2$，面积为4，且$\iint_D |3u^2| \, du \, dv = 2 \cdot 2 = 4$。把$D$切成$D_1 = [-1, 0] \times [-1, 1]$和$D_2 = [0, 1] \times [-1, 1]$。在每部分的内部$u \ne 0$，所以$\boldsymbol{\Phi}$是一一对应且$\det J_{\boldsymbol{\Phi}} = 3u^2 \ne 0$的，由@cor:cov-boundary在$D_1$和$D_2$上得到@eq:cov-formula。两个像$\boldsymbol{\Phi}(D_1)$和$\boldsymbol{\Phi}(D_2)$相交于一条线段，其容度为零，所以两个公式相加即为$D$上的公式。
:::

::: hint exr:cov-ball-recursion
在第二部分，递推关系$I_n = \frac{n-1}{n} I_{n-2}$来自分部积分，如同N1所示。在第三部分，先验证前两种情况，然后以步长为2进行数学归纳。
:::

::: hint exr:cov-gaussian-matrix
在第二部分，寻找一个平移$\mathbf{x} = \mathbf{y} + \mathbf{c}$，以消去关于$\mathbf{y}$的一次项。在第三部分，矩阵$A$是$\frac12 \Sigma^{-1}$。
:::

::: hint exr:cov-improper
对于正函数，过圆盘或球体的极限得到积分。第3部分，找出两个扇形，一个在$E$内部，另一个包含$E$。
:::

::: hint exr:cov-full-proof
在第1部分，与$D$相交但不位于$D$内部的立方体与$\partial D$相交。在第2部分，微分同胚把开集映射为开集。
:::
