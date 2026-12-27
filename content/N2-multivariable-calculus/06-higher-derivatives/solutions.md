---
title: 答案与解法
---

## 自我检测

::: answer chk:hder-hessian
1. 函数$e^x \sin y$的所有二阶偏导数都是$\pm e^x \sin y$或$\pm e^x \cos y$：$f_{xx} = e^x \sin y$、$f_{xy} = f_{yx} = e^x \cos y$和$f_{yy} = -e^x \sin y$。在$(0, \pi/2)$处，这给出
$$ H_f(0, \pi/2) = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} . $$
2. $f_x = 2xy^3$ 和 $f_{xy} = 6xy^2$。另一种顺序是 $f_y = 3x^2 y^2$ 和 $f_{yx} = 6xy^2$。两者一致。
:::

::: answer chk:hder-schwarz
1. $S(h, k) = hk - 0 - 0 + 0 = hk$，所以 $S(h, k) / (hk) = 1$ 对所有 $h, k \ne 0$ 成立。这是 $f_{xy} = f_{yx} = 1$。
2. 设 $y \ne 0$。则 $\dfrac{f(h, y) - f(0, y)}{h} = \dfrac{y(h^2 - y^2)}{h^2 + y^2}$，当 $h \to 0$时，趋近于 $\dfrac{y \cdot (-y^2)}{y^2} = -y$。对于 $y = 0$，我们知道 $f_x(0, 0) = 0 = -0$。
:::

::: answer chk:hder-classes
1. 不对。对于$y \ne 0$，商$\big(f(h, y) - f(0, y)\big) / h = |h| y / h$在$y$处对$h > 0$和$-y$是$h < 0$，因此$f_x(0, y)$不存在。在半平面$x > 0$上，我们有$f(x, y) = xy$，这是一个多项式，所以$f$在该区域属于$C^\infty$类。
2. 仅由@prop:hder-order-free可知，$x$和$y$中导数的阶数才重要。因此共有四项：$f_{xxx}$、$f_{xxy}$、$f_{xyy}$和$f_{yyy}$。
:::

::: answer chk:hder-taylor
1. 在原点$f = 0$，$f_x = \cos(x + 2y) = 1$，$f_y = 2$，以及所有二阶偏导数都包含$\sin 0 = 0$。所以$T_2(x, y) = x + 2y$。
2. $\varphi(t) = (1 + t)^2 (1 + 2t) = 1 + 4t + 5t^2 + 2t^3$，所以$\varphi''(0) = 10$。另一方面，$f_{xx} = 2y$，$f_{xy} = 2x$和$f_{yy} = 0$，所以在$(1, 1)$处得到$\mathbf{h}^{\mathsf T} H_f \mathbf{h} = 2 \cdot 1^2 + 2 \cdot 2 \cdot 1 \cdot 2 + 0 = 10$。
:::

::: answer chk:hder-multi-index
1. 六个多重指标是$(2, 0, 0)$、$(0, 2, 0)$和$(0, 0, 2)$（对应阶乘 2），以及$(1, 1, 0)$、$(1, 0, 1)$和$(0, 1, 1)$（对应阶乘 1）。计数与$\binom{2 + 3 - 1}{3 - 1} = 6$一致。
2. 含$\alpha = (2, 2)$的项是$\dfrac{\partial^{(2, 2)} f(\mathbf{a})}{2! \, 2!} \, h^2 k^2$，所以它的系数是$\tfrac14 f_{xxyy}(\mathbf{a})$。
:::

::: answer chk:hder-laplacian
1. $\Delta(x^3 - 3xy^2) = 6x - 6x = 0$和$\Delta(e^y \sin x) = -e^y \sin x + e^y \sin x = 0$，所以这两个函数都是调和函数。$\Delta(x^3 + y^3) = 6x + 6y$，所以第二个不是调和函数。
2. 对于$u = v(r)$，项$v_{\theta\theta}$为 0，所以$u$是调和函数，当且仅当$v'' + v'/r = 0$，即$(r v')' = 0$。因此$r v'(r) = c$和$v(r) = c \ln r + d$对常数$c$和$d$成立。
:::

## 练习题

::: solution exr:hder-hessian-practice
1. $f_x = 2xy$和$f_y = x^2 + 3y^2$，所以$f_{xx} = 2y$，$f_{xy} = 2x$和$f_{yy} = 6y$。在$(1, 1)$处，$H_f = \begin{bmatrix} 2 & 2 \\ 2 & 6 \end{bmatrix}$。
2. $f_x = y \cos(xy)$和$f_y = x \cos(xy)$。然后$f_{xx} = -y^2 \sin(xy)$、$f_{xy} = \cos(xy) - xy \sin(xy)$和$f_{yy} = -x^2 \sin(xy)$。在原点处，$H_f = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$，函数$xy$的海森矩阵。
3. $\nabla f = (y + z, \ x + z, \ x + y)$，所以在每一点处有$H_f = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$。该函数是二次型，形式如@ex:hder-quadratic-hessian。
:::

::: solution exr:hder-mixed-practice
1. $f_x = (1 + xy) e^{xy}$，所以$f_{xy} = x e^{xy} + (1 + xy) x e^{xy} = (2x + x^2 y) e^{xy}$。按另一种顺序，$f_y = x^2 e^{xy}$，所以$f_{yx} = 2x e^{xy} + x^2 y e^{xy}$，是同一个函数。
2. $f_{xx} = 6xy^4$给出$f_{xxy} = 24xy^3$。$f_{xy} = 12x^2 y^3$给出$f_{xyx} = 24xy^3$。$f_{yx} = 12x^2 y^3$给出$f_{yxx} = 24xy^3$。该函数是多项式，因此属于$C^\infty$类，而@prop:hder-order-free指出导数的顺序无关紧要。
:::

::: solution exr:hder-taylor-practice
1. 在原点 $f = 1$ 和 $\nabla f = \mathbf{0}$。二阶偏导数为 $f_{xx} = -\cos x \cos y = -1$、$f_{xy} = \sin x \sin y = 0$ 和 $f_{yy} = -1$。所以 $T_2(x, y) = 1 - \tfrac12 (x^2 + y^2)$。
2. 令$w = 1 + x + 2y$，我们有$f_x = 1/w$，$f_y = 2/w$，$f_{xx} = -1/w^2$，$f_{xy} = -2/w^2$和$f_{yy} = -4/w^2$。在原点$w = 1$，所以
$$ T_2(x, y) = x + 2y - \tfrac12 (x^2 + 4xy + 4y^2) = x + 2y - \tfrac12 (x + 2y)^2 . $$
这是$\ln(1 + t)$在$t = x + 2y$处的多项式$t - t^2/2$。
3. 在$(1, 1)$：$f = 1$，$f_x = 1/y = 1$，$f_y = -x/y^2 = -1$，$f_{xx} = 0$，$f_{xy} = -1/y^2 = -1$和$f_{yy} = 2x/y^3 = 2$。所以
$$ T_2 = 1 + h - k + \tfrac12 (0 \cdot h^2 - 2hk + 2k^2) = 1 + h - k - hk + k^2 . $$
乘积$(1 + h)(1 - k + k^2) = 1 + h - k - hk + k^2 + hk^2$在三阶项以内与$hk^2$一致。
:::

::: solution exr:hder-multi-index-practice
1. $|\alpha| = 3$、$\alpha! = 2! \, 0! \, 1! = 2$和$\mathbf{h}^\alpha = 1^2 \cdot 2^0 \cdot 3^1 = 3$。$x$中有两个导数，$z$中有一个导数，得到$\partial^\alpha f = \partial_z (6xyz^2) = 12xyz$。
2. 共有$\binom{3 + 3 - 1}{3 - 1} = 10$个：$(3, 0, 0)$，$(0, 3, 0)$，$(0, 0, 3)$，$(2, 1, 0)$，$(2, 0, 1)$，$(1, 2, 0)$，$(0, 2, 1)$，$(1, 0, 2)$，$(0, 1, 2)$和$(1, 1, 1)$。
3. 对于$m = 2$，当$\alpha$有一个分量为 2 时，$m!/\alpha! = 1$；当$\alpha$有两个分量为 1 时，$m!/\alpha! = 2$。所以$(h_1 + h_2 + h_3)^2 = h_1^2 + h_2^2 + h_3^2 + 2h_1 h_2 + 2h_1 h_3 + 2h_2 h_3$。
:::

::: solution exr:hder-laplacian-practice
1. $\Delta = 2 + 2 + 2 = 6$。不是调和函数。
2. $f_{xx} = 12x^2 - 12y^2$和$f_{yy} = -12x^2 + 12y^2$，所以$\Delta f = 0$和$f$是调和的。
3. $f_{xx} = a^2 f$和$f_{yy} = -b^2 f$，所以$\Delta f = (a^2 - b^2) e^{ax} \sin(by)$。该函数是调和函数，当且仅当$a^2 = b^2$或$b = 0$（此时$f = 0$）。
:::

::: solution exr:hder-second-counterexample
1. 对于$(x, y) \ne (0, 0)$，商法则给出
$$ \begin{gathered} f_x = \frac{3x^2 y (x^2 + y^2) - x^3 y \cdot 2x}{(x^2 + y^2)^2} = \frac{x^2 y (x^2 + 3y^2)}{(x^2 + y^2)^2} , \\[6pt] f_y = \frac{x^3 (x^2 + y^2) - x^3 y \cdot 2y}{(x^2 + y^2)^2} = \frac{x^3 (x^2 - y^2)}{(x^2 + y^2)^2} . \end{gathered} $$
在原点 $f(x, 0) = 0$ 和 $f(0, y) = 0$，所以 $f_x(0, 0) = f_y(0, 0) = 0$。
2. 设$r^2 = x^2 + y^2$。由于$x^2 \le r^2$和$x^2 + 3y^2 \le 3r^2$，得$|f_x| \le |y| \cdot r^2 \cdot 3r^2 / r^4 = 3|y|$。由于$|x^2 - y^2| \le r^2$和$x^2 \le r^2$，得$|f_y| \le |x| \cdot x^2 \cdot r^2 / r^4 \le |x|$。在原点以外，$f_x$和$f_y$是连续函数的商。在原点处，由这些界得$f_x \to 0$和$f_y \to 0$，即该处的值。所以$f$属于$C^1$类。
3. $f_x$的公式含有因子$x^2$，所以$f_x(0, y) = 0$对所有$y$成立，且$f_{xy}(0, 0) = 0$。对于$x \ne 0$，$f_y(x, 0) = x^5 / x^4 = x$，且$f_y(0, 0) = 0$，所以$f_y(x, 0) = x$对所有$x$成立，且$f_{yx}(0, 0) = 1$。由@thm:schwarz可知，两个混合偏导数在原点不可能都连续。
:::

::: solution exr:hder-harmonic-examples
1. 由链式法则$\partial_i u = g'(r) \, x_i / r$，因为$\partial_i r = x_i / r$。再次由乘积法则和链式法则，
$$ \partial_i^2 u = g''(r) \frac{x_i^2}{r^2} + g'(r) \Big( \frac1r - \frac{x_i^2}{r^3} \Big) . $$
对$i$求和时用到$\sum x_i^2 = r^2$，得到$g''(r) + g'(r) (n - 1)/r$。
2. 对于$n = 2$和$g(r) = \ln r^2 = 2\ln r$：$g' = 2/r$和$g'' = -2/r^2$，所以$\Delta u = -2/r^2 + 2/r^2 = 0$。对于$n \ge 3$和$g(r) = r^{2 - n}$：$g' = (2 - n) r^{1 - n}$和$g'' = (2 - n)(1 - n) r^{-n}$，所以$\Delta u = (2 - n) r^{-n} \big( (1 - n) + (n - 1) \big) = 0$。
3. $\partial_i (uv) = (\partial_i u) v + u \, \partial_i v$，再求一次导数得$\partial_i^2 (uv) = (\partial_i^2 u) v + 2 \, \partial_i u \, \partial_i v + u \, \partial_i^2 v$。对$i$求和即得该公式。若$u$和$v$是调和函数，则$\Delta(uv) = 2 \nabla u \cdot \nabla v$，所以$uv$是调和函数当且仅当$\nabla u \cdot \nabla v = 0$在每一点成立。对于$x$和$y$，梯度$(1, 0)$和$(0, 1)$互相垂直，且$xy$是调和函数。对于$x$和$x$，得到$\Delta(x^2) = 2 \cdot 1 = 2$。
:::

::: solution exr:hder-hessian-gradient
1. $f(\mathbf{x}) = \tfrac12 \sum_{i, j} a_{ij} x_i x_j + \sum_i b_i x_i$. 变量$x_k$出现在含$i = k$的项和含$j = k$的项中，所以
$$ \partial_k f = \tfrac12 \Big( \sum_j a_{kj} x_j + \sum_i a_{ik} x_i \Big) + b_k = \tfrac12 \big( (A + A^{\mathsf T}) \mathbf{x} \big)_k + b_k . $$
这是$\mathbf{x}$的线性函数再加上一个常数，所以$\partial_l \partial_k f = \tfrac12 (a_{kl} + a_{lk})$，且$H_f = \tfrac12 (A + A^{\mathsf T})$。只有$A$的对称部分起作用，因为$\mathbf{x}^{\mathsf T} A \mathbf{x} = \mathbf{x}^{\mathsf T} A^{\mathsf T} \mathbf{x}$。
2. 设 $r = \lVert \mathbf{x} \rVert$。则 $\partial_i r = x_i / r$ 和
$$ \partial_j \partial_i r = \frac{\delta_{ij}}{r} - \frac{x_i x_j}{r^3} = \frac1r (\delta_{ij} - u_i u_j) , $$
这就是$\frac1r (I - \mathbf{u}\mathbf{u}^{\mathsf T})$中的$(i, j)$项。由于$\mathbf{u}^{\mathsf T} \mathbf{u} = 1$，我们得到$H_f \mathbf{u} = \frac1r (\mathbf{u} - \mathbf{u}) = \mathbf{0}$；对于$\mathbf{v} \perp \mathbf{u}$，我们得到$H_f \mathbf{v} = \mathbf{v} / r$。锥面沿每条射线是一条直线，因此在方向$\mathbf{u}$上的二阶导数为0。跨过射线，锥面的弯曲类似于半径为$r$的圆，其二阶导数为$1/r$。
:::

::: solution exr:hder-taylor-error
1. 该函数属于$C^\infty$类。由@thm:taylor-higher-order-rn结合$\mathbf{a} = \mathbf{0}$，$\mathbf{h} = (x, y)$和$k = 2$，
$$ f(x, y) - T_2(x, y) = \sum_{|\alpha| = 3} \frac{\partial^\alpha f(\mathbf{c})}{\alpha!} \, \mathbf{h}^\alpha $$
对于线段从$\mathbf{0}$到$(x, y)$上的点$\mathbf{c}$。$e^x \cos y$的每个三阶偏导数都是$\pm e^x \cos y$或$\pm e^x \sin y$。$\mathbf{c}$的第一个坐标至多为$0.1$，所以$|\partial^\alpha f(\mathbf{c})| \le e^{0.1}$。再由@eq:hder-multinomial取$m = 3$，$|x|$和$|y|$，得到
$$ |f(x, y) - T_2(x, y)| \le e^{0.1} \sum_{|\alpha| = 3} \frac{|x|^{\alpha_1} |y|^{\alpha_2}}{\alpha!} = \frac{e^{0.1}}{3!} (|x| + |y|)^3 . $$
2. 在正方形上$|x| + |y| \le 0.2$，所以误差界是$1.10517 \cdot 0.008 / 6 = 0.001474 \le 0.00148$。在顶点处，$f(0.1, 0.1) = 1.105171 \cdot 0.995004 = 1.099650$和$T_2(0.1, 0.1) = 1.1$，所以误差是$0.00035$。这个误差界大约大了四倍：它把三阶项都取成同一符号和最大数值。
:::

::: solution exr:hder-stencil-error
1. $u(\pm h, 0) = u(0, \pm h) = h^4$和$u(\mathbf{0}) = 0$，所以商是$4h^4 / h^2 = 4h^2$。由于$\Delta u = 12x^2 + 12y^2$在原点处为0，误差是$4h^2$。
2. $u_{xxxx} = u_{yyyy} = 24$，所以$M = 24$且$M h^2 / 6 = 4h^2$。对每个$h$这个上界都能取到，所以对$C^4$类函数，没有更小的常数成立。
:::

::: solution exr:hder-taylor-unique
1. 记$P = \sum_{m = 0}^k P_m$，其中$P_m$是$P$中次数为$m$的项之和。则$P(t\mathbf{v}) = \sum_m t^m P_m(\mathbf{v})$。固定$\mathbf{v} \ne \mathbf{0}$，假设有某个$P_m(\mathbf{v}) \ne 0$。令$m_0 \le k$为满足条件的最小$m$。那么当$t \to 0$时，$P(t\mathbf{v}) / t^{m_0} \to P_{m_0}(\mathbf{v}) \ne 0$。但
$$ \frac{|P(t\mathbf{v})|}{|t|^{m_0}} = \frac{|P(t\mathbf{v})|}{\lVert t\mathbf{v} \rVert^k} \, \lVert \mathbf{v} \rVert^k \, |t|^{k - m_0} \to 0 , $$
由于第一个因子趋于 0，这导致矛盾，因此对所有 $m$有 $P_m(\mathbf{v}) = 0$，所以对所有 $\mathbf{v} \ne \mathbf{0}$有 $P(\mathbf{v}) = 0$，且 $P(\mathbf{0}) = \lim P(t\mathbf{v}) = 0$也成立。因此 $P$是零函数。它的系数是 $\partial^\alpha P(\mathbf{0}) / \alpha! = 0$，所以 $P$是零多项式。
2. 设$T_k$为泰勒多项式。由@eq:hder-taylor-k-peano知，$f(\mathbf{a} + \mathbf{h}) = T_k(\mathbf{h}) + o(\lVert \mathbf{h} \rVert^k)$。相减得：$P - T_k$是次数至多为$k$的多项式，且为$o(\lVert \mathbf{h} \rVert^k)$。由第1部分知，$P = T_k$。
3. 从 N1 出发，$e^x = p(x) + r_1(x)$与$p(x) = 1 + x + x^2/2 + x^3/6$和$r_1(x) = o(|x|^3)$，以及$\sin y = q(y) + r_2(y)$与$q(y) = y - y^3/6$和$r_2(y) = o(|y|^3)$。然后得到$e^x \sin y = pq + p r_2 + q r_1 + r_1 r_2$。乘积$pq$是$P(x, y) = y + xy + \tfrac12 x^2 y - \tfrac16 y^3$加上次数为 4 到 6 的项，即$O(\lVert \mathbf{h} \rVert^4)$。由于$p$和$q$在 0 附近有界，且$|x|, |y| \le \lVert \mathbf{h} \rVert$，其余三项为$o(\lVert \mathbf{h} \rVert^3)$。因此$e^x \sin y = P(x, y) + o(\lVert \mathbf{h} \rVert^3)$，由第 2 部分可知，三次泰勒多项式为$y + xy + \tfrac12 x^2 y - \tfrac16 y^3$。
4. 设 $\mathbf{a} = \mathbf{0}$ 和 $\mathbf{h} \in \mathbb{R}^n$。线段 $[\mathbf{0}, \mathbf{h}]$ 位于 $\mathbb{R}^n$ 内，所以 @eq:hder-taylor-k-lagrange 成立。最后一个和式等于 0，因为 $k + 1$ 阶偏导数全部为零。因此对每个 $\mathbf{h}$ 都有 $f(\mathbf{h}) = \sum_{|\alpha| \le k} \partial^\alpha f(\mathbf{0}) \, \mathbf{h}^\alpha / \alpha!$，而且它是次数至多为 $k$ 的多项式。
:::

::: solution exr:hder-mean-value-property
1. 闭合圆盘是开集$U$的一个紧致子集，因此一个稍大的闭合圆盘，半径为$R' > R$，也包含在$U$中。设$J = (-R', R')$、$\mathbf{e}(\theta) = (\cos\theta, \sin\theta)$和$h(r, \theta) = u(\mathbf{a} + r\mathbf{e}(\theta))$。其中$\mathbf{a} + r\mathbf{e}(\theta)$位于半径为$R'$的闭合圆盘内，对$r \in J$成立。由链式法则
$$ \dot h(r, \theta) = \nabla u(\mathbf{a} + r\mathbf{e}) \cdot \mathbf{e} , \qquad \ddot h(r, \theta) = \mathbf{e}^{\mathsf T} H_u(\mathbf{a} + r\mathbf{e}) \, \mathbf{e} , $$
其中点号表示对$r$求导。函数$u$的二阶偏导数在半径为$R'$的闭圆盘上连续，因此在该圆盘上有界，且$\ddot h$在$J \times [0, 2\pi]$上有界。由@lem:tech-differentiate-under得$m'(r) = \frac{1}{2\pi} \int_0^{2\pi} \dot h(r, \theta) \, d\theta$。对$\dot h$代替$h$的同一引理，需要对$r$中的三阶导数有上界。它是$u$的三阶偏导数与$\cos\theta$、$\sin\theta$的乘积之和，同样有界，因为$u$属于$C^3$类。所以$m''(r) = \frac{1}{2\pi} \int_0^{2\pi} \ddot h(r, \theta) \, d\theta$。
2. 在$\mathbf{a}$周围的极坐标中，有$v(r, \theta) = h(r, \theta)$，因此$v_r = \dot h$和$v_{rr} = \ddot h$。函数$u(\mathbf{a} + \mathbf{x})$的拉普拉斯为$\Delta u(\mathbf{a} + \mathbf{x}) = 0$，所以由@eq:hder-polar-laplacian得$\ddot h + \dot h / r + v_{\theta\theta} / r^2 = 0$对$0 < r < R'$成立。对$\theta \in [0, 2\pi]$积分并除以$2\pi$。最后一项给出$\big( v_\theta(r, 2\pi) - v_\theta(r, 0) \big) / (2\pi r^2) = 0$，因为$v$关于$\theta$的周期为$2\pi$。所以$m'' + m'/r = 0$，即$(r m')' = r m'' + m' = 0$，再由N1的零导数定理得在$(0, R')$上$r m'(r) = C$。
3. 设$G$在半径为$R$的圆盘上对$\lVert \nabla u \rVert$有界。则由柯西-施瓦茨不等式得$|\dot h| \le G$，所以$|m'(r)| \le G$，且对任意足够小的$r > 0$有$|C| = |r m'(r)| \le rG$。因此$C = 0$，$m' = 0$在$(0, R')$上成立，且$m$在此区域为常数。函数$m$在$J$上可导，故在0点连续，且$m(0) = u(\mathbf{a})$。于是对$0 < r \le R$有$m(r) = u(\mathbf{a})$。
:::

::: solution exr:hder-mixed-zero
1. 固定$x$。函数$y \mapsto f_x(x, y)$的导数为$f_{xy}(x, y) = 0$，所以它是常数：$f_x(x, y) = f_x(x, 0)$。令$F(x, y) = f(x, y) - f(x, 0)$。则$F_x(x, y) = f_x(x, y) - f_x(x, 0) = 0$，所以对固定的$y$，函数$x \mapsto F(x, y)$是常数，且$F(x, y) = F(0, y) = f(0, y) - f(0, 0)$。因此$f(x, y) = g(x) + h(y)$，其中$g(x) = f(x, 0)$，$h(y) = f(0, y) - f(0, 0)$。
2. 映射$(\xi, \eta) \mapsto (x, t)$是线性的，所以$w$属于$C^2$类，且$\partial x / \partial \xi = \partial x / \partial \eta = \tfrac12$，$\partial t / \partial \xi = \tfrac{1}{2c}$，$\partial t / \partial \eta = -\tfrac{1}{2c}$。由@eq:chain-classical得$w_\xi = \tfrac12 u_x + \tfrac{1}{2c} u_t$，再一次得到
$$ w_{\xi\eta} = \tfrac12 \big( \tfrac12 u_{xx} - \tfrac{1}{2c} u_{xt} \big) + \tfrac{1}{2c} \big( \tfrac12 u_{tx} - \tfrac{1}{2c} u_{tt} \big) = \frac{1}{4c^2} \big( c^2 u_{xx} - u_{tt} \big) = 0 , $$
其中@prop:hessian-symmetric得出$u_{xt} = u_{tx}$。由第1部分可知，$w(\xi, \eta) = F(\xi) + G(\eta)$。逆映射为$\xi = x + ct$、$\eta = x - ct$，因此$u(x, t) = F(x + ct) + G(x - ct)$：两个向左和向右传播、速度为$c$的波。
:::

::: solution exr:hder-laplacian-rotation
1. 设$A(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$，其中$J_A = Q$。由链式法则，$\nabla v(\mathbf{x})^{\mathsf T} = \nabla u(A\mathbf{x})^{\mathsf T} Q$，所以$\nabla v(\mathbf{x}) = Q^{\mathsf T} \nabla u(A\mathbf{x})$。这是先做映射$\nabla u \circ A$，再乘线性映射$Q^{\mathsf T}$。由@eq:hder-hessian-jacobian再用一次链式法则，得$H_v(\mathbf{x}) = Q^{\mathsf T} J_{\nabla u}(A\mathbf{x}) \, Q = Q^{\mathsf T} H_u(A\mathbf{x}) \, Q$。
2. 拉普拉斯算子是海森矩阵的迹，且$\operatorname{tr}(XY) = \operatorname{tr}(YX)$。所以$\Delta v(\mathbf{x}) = \operatorname{tr}(Q^{\mathsf T} H_u Q) = \operatorname{tr}(H_u Q Q^{\mathsf T}) = \operatorname{tr} H_u(A\mathbf{x}) = \Delta u(A\mathbf{x})$。
3. 设$Lu = u_{xx} + 2u_{yy}$，$u = x^2$，并设$Q$为转角$\pi/2$的旋转，$Q(x, y) = (-y, x)$。则$v(x, y) = u(-y, x) = y^2$，且$Lv = 4$，但$(Lu) \circ Q = 2$。
:::

::: solution exr:hder-maximum-principle
1. 在$U$上$\Delta v = \Delta u + 2n\varepsilon = 2n\varepsilon > 0$。集合$\overline U$是闭有界集，所以是紧集，连续函数$v$在$\overline U$上于一点$\mathbf{p}$处取到最大值。若$\mathbf{p}$在$U$中，它就是$v$在$U$中的局部最大值，这与@prop:hder-no-interior-max矛盾。因此$\mathbf{p} \in \overline U \setminus U$。由于$U$是开集，$\overline U \setminus U = \partial U$。
2. 对于$\mathbf{x} \in \overline U$，
$$ u(\mathbf{x}) \le v(\mathbf{x}) \le v(\mathbf{p}) = u(\mathbf{p}) + \varepsilon \lVert \mathbf{p} \rVert^2 \le \max_{\partial U} u + \varepsilon \rho^2 . $$
$\partial U$上的最大值存在，因为$\partial U$是闭有界集，且$u$连续。令$\varepsilon \to 0$：$\max_{\overline U} u \le \max_{\partial U} u$。另一个不等式成立，因为$\partial U \subseteq \overline U$。
3. 函数$-u$也是调和函数，所以$\max_{\overline U} (-u) = \max_{\partial U} (-u)$，这就是最小值的结论。
4. 两个函数之差$w$在$\overline U$上连续，在$U$上调和，在$\partial U$上为0。由第2和第3部分，它在$\overline U$上的最大值和最小值都是0，所以$w = 0$。

高斯于1840年证明，在没有质量存在的区域中，势函数没有最大值和最小值（@gauss1840）。用$\varepsilon \lVert \mathbf{x} \rVert^2$的论证是现代标准证明，见@evans2010。
:::
