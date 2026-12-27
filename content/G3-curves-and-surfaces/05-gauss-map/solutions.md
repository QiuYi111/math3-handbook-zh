---
title: 答案与解法
---

## 自我检测

::: answer chk:gmap-gauss-map
1. 平面是$z - 2x + y$的零点集，梯度为$(-2, 1, 1)$。因此在所有点上都有$\mathbf{N} = (-2, 1, 1)/\sqrt6$，高斯映射的像就是这个单点。
2. 在满足$x^2 + y^2 = 3$的点处，法向量$(-x, -y, 1)/\sqrt{1 + x^2 + y^2}$的$z$坐标为$1/2$。因此像是圆$z = 1/2$，它在$S^2$上，与北极成$60^\circ$角。
:::

::: answer chk:gmap-shape-operator
1. $h = 3x^2 - xy + y^2$在原点处的梯度是$\mathbf{0}$，因此@prop:gmap-height成立，$B$是Hessian矩阵。所以$e = 6$，$f = -1$，$g = 2$。
2. 图表$r\,\mathbf{x}$与图表$\mathbf{x}$具有相同的单位法向量以及导数$r\,\mathbf{x}_\theta$、$r\,\mathbf{x}_\varphi$。因此$E = r^2\cos^2\varphi$、$F = 0$、$G = r^2$，且由@ex:gmap-forms得$e = -r\cos^2\varphi$、$f = 0$、$g = -r$。这是$B = -M/r$。
:::

::: answer chk:gmap-normal-curvature
1. 螺旋线具有$\boldsymbol{\alpha}'' = (-r\cos t, -r\sin t, 0)$，速度为$\sqrt{r^2 + c^2}$，向外法向量是$(\cos t, \sin t, 0)$。因此$k_n = \langle \boldsymbol{\alpha}'', \mathbf{N} \rangle/(r^2 + c^2) = -r/(r^2 + c^2)$。
2. 单位球的$k_n = \pm 1$在所有方向上成立，因此$2\lvert\cos\theta\rvert = 1$，从而$\theta = 60^\circ$或$120^\circ$。密切平面包含$\mathbf{n}$，$\mathbf{n}$与法线成$60^\circ$角。
:::

::: answer chk:gmap-principal
1. $k_n = 3\cos^2 60^\circ + \sin^2 60^\circ = 3/4 + 3/4 = 3/2$。方程$3\cos^2\theta + \sin^2\theta = 2$给出$\cos^2\theta = 1/2$，因此这些方向与$\mathbf{e}_1$成$\pm 45^\circ$角。
2. 由欧拉公式$k_n(\theta) = m + a\cos 2\theta$，其中$a = (k_1 - k_2)/2 \ge 0$。若$a > 0$，函数$\cos 2\theta$在$[0, \pi)$中每个值至多在两个$\theta$处取到，所以$k_n$不可能在三个不同方向上取同一个值。因此$a = 0$且$k_1 = k_2$。
:::

::: answer chk:gmap-lines
1. 由@prop:gmap-asymptotic，$\tan^2\theta_0 = 3$，因此渐近方向与$\mathbf{e}_1$的夹角为$\pm 60^\circ$。
2. 由@exr:gmap-graph，$k_1k_2$的符号与$h_{xx}h_{yy} - h_{xy}^2 = 2 \cdot 6y - 0 = 12y$的符号相同。因此，满足$y > 0$的点是椭圆型的，满足$y < 0$的点是双曲型的。在直线$y = 0$上，矩阵$B$的元素为$e = 2/w \ne 0$，所以这些点是抛物型的，不存在平面点。
:::

::: answer chk:gmap-coordinates
1. 由@ex:gmap-forms、$E = r^2$、$F = 0$、$G = 1$和$e = -r$可知，$f = g = 0$。因此，@eq:gmap-principal-equation等于$r^2k^2 + rk = 0$，其根为$k = 0$和$k = -1/r$。
2. 由@eq:gmap-torus可知，平行线具有$-\cos v/(A + R\cos v)$，子午线具有$-1/R$。当$R\cos v = A + R\cos v$时，二者相等，即为$A = 0$。由于$A > 0$，二者永不相等，因此环面没有脐点。
:::

## 练习题

::: solution exr:gmap-cylinder
1. 在$(x, y, z)$处的法线垂直于母线和圆周，因此它是指向外侧的单位向量$(x, y, 0)/r$。其像集是$(\cos u, \sin u, 0)$，即赤道。
2. 在圆上，法线随点的移动而转动：$d\mathbf{N}_{\mathbf{p}}((-y, x, 0)/r) = (-y, x, 0)/r^2$。在直线上，法线保持不变，因此$d\mathbf{N}_{\mathbf{p}}(0, 0, 1) = \mathbf{0}$。$d\mathbf{N}_{\mathbf{p}}$的像是一条直线，所以其秩为$1$。
3. $W = -d\mathbf{N}$在平行线上的特征值为$-1/r$，在直线上为$0$。因此，沿直线方向为$k_1 = 0$，沿平行线方向为$k_2 = -1/r$，且由欧拉公式，在平行线与直线夹角为$\theta$时，结果为$k_n = -\cos^2\theta/r$。
:::

::: solution exr:gmap-graph
1. $\mathbf{x}_u = (1, 0, h_u)$和$\mathbf{x}_v = (0, 1, h_v)$得出$\mathbf{x}_u \times \mathbf{x}_v = (-h_u, -h_v, 1)$，其长度为$w$。二阶导数$(0, 0, h_{uu})$、$(0, 0, h_{uv})$、$(0, 0, h_{vv})$得出$e$、$f$、$g$，由@eq:gmap-efg得到。
2. 由@eq:gmap-det-trace，得$k_1k_2 = (eg - f^2)/(EG - F^2)$。此处$eg - f^2 = (h_{uu}h_{vv} - h_{uv}^2)/w^2$，且由@eq:ffm-gram得$EG - F^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2 = w^2$。
3. 在$\nabla h = \mathbf{0}$处我们有$w = 1$，因此$B$是$h$的二阶导数矩阵。
:::

::: solution exr:gmap-sphere-radius
1. 向量$\mathbf{p} - \mathbf{c}$在$\mathbf{p}$处与$S$正交，且长度为$r$，因此$\mathbf{N}(\mathbf{p}) = (\mathbf{p} - \mathbf{c})/r$。这是仿射映射的限制，所以$d\mathbf{N}_{\mathbf{p}} = \frac{1}{r}\,\mathrm{id}$和$W_{\mathbf{p}} = -\frac{1}{r}\,\mathrm{id}$。每一个向量都是特征值为$-1/r$的特征向量。
2. 由@eq:gmap-kn得$\kappa\cos\theta = -1/r$，因此$\kappa = 1/(r\lvert\cos\theta\rvert) \ge 1/r$。当$\lvert\cos\theta\rvert = 1$时，$S$上的圆满足$\kappa = 1/r$，即其所在平面包含法线，该法线经过$\mathbf{c}$。这些圆就是大圆。
:::

::: solution exr:gmap-torus-meridian
1. 经线$u = u_0$是关于点$A(\cos u_0, \sin u_0, 0)$、半径为$R$的圆，位于$z$轴与该点所确定的平面内。其主法线指向中心，因此$\mathbf{n} = -\mathbf{N}$且$\theta = \pi$。所以$k_n = \kappa\cos\theta = -1/R$。
2. 平行线$v = v_0$是以点$(0, 0, R\sin v_0)$为圆心、半径为$A + R\cos v_0$的圆，且$\mathbf{n} = -(\cos u, \sin u, 0)$。因此$\cos\theta = \langle \mathbf{n}, \mathbf{N} \rangle = -\cos v_0$和$k_n = -\cos v_0/(A + R\cos v_0)$。这是$e/E$在@eq:gmap-torus中的情形。
3. 平行线的法曲率是$0$当且仅当$\cos v_0 = 0$。因此上圆$v = \pi/2$和下圆$v = -\pi/2$是渐近曲线。
:::

::: solution exr:gmap-hyperbolic-paraboloid
1. 在原点，$\nabla h = \mathbf{0}$，海森矩阵为$\begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}$。因此，沿$x$轴为$k_1 = 2$，沿$y$轴为$k_2 = -2$，由@prop:gmap-asymptotic可知渐近方向为$(1, \pm 1, 0)/\sqrt2$。
2. 由@exr:gmap-graph、$e = 2/w$、$f = 0$、$g = -2/w$可得。所以@eq:gmap-asymptotic-equation即为$u'^2 - v'^2 = 0$，也就是$u' = v'$或$u' = -v'$。解是使$u - v$或$u + v$为常数的曲线。
3. 在曲线$x - y = c$上，有$z = (x - y)(x + y) = c(x + y)$。由$y = t$可知，它是$(t + c, \ t, \ c(2t + c))$，这在$t$上是线性的，因此是一条直线。曲线$x + y = c$也是以同样的方式为直线。每一点$(x_0, y_0, z_0)$都经过斜率为$c = x_0 - y_0$的直线和斜率为$c = x_0 + y_0$的直线。
:::

::: solution exr:gmap-all-parabolic
1. 由@exr:gmap-graph、$e = h''/w \ne 0$和$f = g = 0$可知。所以$eg - f^2 = 0$与$B \ne 0$成立，且每一个点都是抛物点。
2. $\mathbf{x}_u = v(-\sin u, \cos u, 0)$和$\mathbf{x}_v = (\cos u, \sin u, 1)$得出$\mathbf{x}_u \times \mathbf{x}_v = v(\cos u, \sin u, -1)$，其长度为$v\sqrt2$。二阶导数分别为$\mathbf{x}_{uu} = -v(\cos u, \sin u, 0)$、$\mathbf{x}_{uv} = (-\sin u, \cos u, 0)$和$\mathbf{x}_{vv} = \mathbf{0}$。因此$e = -v/\sqrt2$和$f = g = 0$成立，且每一个点都是抛物型的。
3. 在两种情况下，@eq:gmap-asymptotic-equation是$e\,u'^2 = 0$，其中$e \ne 0$，因此$u$为常数。渐近曲线是$v \mapsto (u_0, v, h(u_0))$直线和锥面的母线$v \mapsto v(\cos u_0, \sin u_0, 1)$。
:::

::: solution exr:gmap-meusnier-circle
1. 平面不与$S$相切，因此它截取$S$形成一个通过$\mathbf{p}$的圆，并具有切线$\mathbf{T}$。该圆所在的平面包含$\mathbf{n}$，所以$\mathbf{n}$与$\mathbf{N}$或与$-\mathbf{N}$成角$\theta$。由@thm:gmap-meusnier和@exr:gmap-sphere-radius得$\kappa\lvert\cos\theta\rvert = \lvert k_n \rvert = 1$。因此半径为$1/\kappa = \cos\theta$。
2. 设$\boldsymbol{\nu}$为平面的单位法向量。该平面与$\mathbf{N}(\mathbf{p}) = \mathbf{p}$成角$\theta$，因此$\lvert\langle \mathbf{p}, \boldsymbol{\nu} \rangle\rvert = \sin\theta$。这是从中心$\mathbf{0}$到平面的距离，圆的半径为$\sqrt{1 - \sin^2\theta} = \cos\theta$。
3. 圆$t \mapsto (\cos\varphi\cos t, \cos\varphi\sin t, \sin\varphi)$的半径为$\cos\varphi$，因此$\kappa = 1/\cos\varphi$，且$\mathbf{n} = -(\cos t, \sin t, 0)$指向$z$轴。法线是该点本身，所以$\cos\theta = \langle \mathbf{n}, \mathbf{N} \rangle = -\cos\varphi$，且$\kappa\cos\theta = -1$。
:::

::: solution exr:gmap-revolution-lines
1. 由@ex:gmap-revolution可知$F = f = 0$，所以由@sec:gmap-coordinates可知坐标曲线是曲率线。它们是平行线（$v$为常数）和子午线（$u$为常数）。
2. 当平行线的主曲率$e/E = -\psi'/\varphi$为$0$时，该平行线是渐近曲线，即当$\psi' = 0$时。
3. 一条子午线在某个区间上是渐近曲线，当且仅当在该区间上$g = \varphi''\psi' - \varphi'\psi'' = 0$。这是单位速度轮廓曲线的有向曲率的相反数，而若一条平面曲线在某个区间上的曲率为$0$，则它在该区间上是一条直线段。
:::

::: solution exr:gmap-umbilical-proof
1. 在每一点，$W = \lambda\,\mathrm{id}$，其中数$\lambda$为共同的主曲率。因此$\mathbf{N}_u = -W(\mathbf{x}_u) = -\lambda\,\mathbf{x}_u$且$\mathbf{N}_v = -\lambda\,\mathbf{x}_v$。由于$\lambda = -\langle \mathbf{N}_u, \mathbf{x}_u \rangle/E$，它是光滑的。
2. 我们得到$\mathbf{N}_{uv} = -\lambda_v\,\mathbf{x}_u - \lambda\,\mathbf{x}_{uv}$和$\mathbf{N}_{vu} = -\lambda_u\,\mathbf{x}_v - \lambda\,\mathbf{x}_{vu}$。两边左端相等，所以$\lambda_v\,\mathbf{x}_u = \lambda_u\,\mathbf{x}_v$。由于$\mathbf{x}_u$和$\mathbf{x}_v$线性无关，因此$\lambda_u = \lambda_v = 0$，且$\lambda$在连通集$U$上为常数。
3. 若$\lambda = 0$，则$\mathbf{N}$为常数$\mathbf{N}_0$，且$\langle \mathbf{x}, \mathbf{N}_0 \rangle$具有导数$\langle \mathbf{x}_u, \mathbf{N}_0 \rangle = \langle \mathbf{x}_v, \mathbf{N}_0 \rangle = 0$。因此它是常数，且$\mathbf{x}(U)$位于一个平面内。若$\lambda \ne 0$，则$(\mathbf{x} + \mathbf{N}/\lambda)_u = \mathbf{x}_u - \mathbf{x}_u = \mathbf{0}$，且也在$v$中。所以$\mathbf{x} + \mathbf{N}/\lambda$是一个点$\mathbf{c}$，且$\lVert \mathbf{x} - \mathbf{c} \rVert = 1/\lvert\lambda\rvert$。
4. 改变法向量会改变$\lambda$的符号，但不改变$\lvert\lambda\rvert$。由第2部分，$\lvert k_1 \rvert$在每个点的邻域内为常数，因此在连通曲面$S$上为常数。若其为$0$，则由第3部分可知，过$\mathbf{p}$且垂直于$\mathbf{N}(\mathbf{p})$的平面局部为常数，故对所有$\mathbf{p}$都是同一平面。否则，点$\mathbf{p} + \mathbf{N}(\mathbf{p})/k_1(\mathbf{p})$不随$\mathbf{N}$的符号而变，并由第3部分知其局部为常数。所以它是同一个点$\mathbf{c}$，且$S$位于以$\mathbf{c}$为球心、半径为$1/\lvert k_1 \rvert$的球面上。
:::

::: solution exr:gmap-rodrigues-proof
1. 由链式法则可知，$(\mathbf{N} \circ \boldsymbol{\alpha})'(t) = d\mathbf{N}(\boldsymbol{\alpha}'(t)) = -W(\boldsymbol{\alpha}'(t))$。因此方程$(\mathbf{N} \circ \boldsymbol{\alpha})' = \lambda\boldsymbol{\alpha}'$表示为$W(\boldsymbol{\alpha}') = -\lambda\boldsymbol{\alpha}'$。当$\boldsymbol{\alpha}'(t)$是$W$的特征向量时，该式成立，即为主方向，对应的主曲率是$-\lambda(t)$。
2. 由第1部分可知，$(\mathbf{N} \circ \boldsymbol{\alpha})' = -k\boldsymbol{\alpha}'$。因此$(\boldsymbol{\alpha} + \mathbf{N}/k)' = \boldsymbol{\alpha}' - \boldsymbol{\alpha}' = \mathbf{0}$，且$\boldsymbol{\alpha} + \mathbf{N}/k$是点$\mathbf{c}$。然后$\lVert \boldsymbol{\alpha} - \mathbf{c} \rVert = 1/\lvert k \rvert$。
3. 若$\boldsymbol{\alpha}' + s(\mathbf{N} \circ \boldsymbol{\alpha})' = \mathbf{0}$，则由于$\boldsymbol{\alpha}' \ne \mathbf{0}$，有$s \ne 0$，且$(\mathbf{N} \circ \boldsymbol{\alpha})' = -\boldsymbol{\alpha}'/s$，所以由第1部分可知$\boldsymbol{\alpha}'$是主方向。反之，若$\boldsymbol{\alpha}'$是主方向，曲率为$k$，则由于$(\mathbf{N} \circ \boldsymbol{\alpha})' = -k\boldsymbol{\alpha}' \ne \mathbf{0}$，有$k \ne 0$，且$s = 1/k$成立。由泰勒公式，两点之差为$h(\boldsymbol{\alpha}' + s(\mathbf{N} \circ \boldsymbol{\alpha})')(t) + O(h^2) = O(h^2)$。公共点$\boldsymbol{\alpha}(t) + \mathbf{N}/k$是法截线的曲率中心。
:::

::: solution exr:gmap-joachimsthal
1. 沿 $\boldsymbol{\alpha}$，$\langle \mathbf{N}_1, \mathbf{N}_2 \rangle' = \langle \mathbf{N}_1', \mathbf{N}_2 \rangle + \langle \mathbf{N}_1, \mathbf{N}_2' \rangle$。由 @thm:gmap-rodrigues，$\mathbf{N}_1' = \lambda_1\boldsymbol{\alpha}'$，及 $\boldsymbol{\alpha}'$与 $S_2$相切，因此第一项为 $0$。若 $\boldsymbol{\alpha}$是 $S_2$的测地线，则亦有 $\mathbf{N}_2' = \lambda_2\boldsymbol{\alpha}'$，第二项为 $0$。反之，若内积为常数，则 $\langle \mathbf{N}_1, \mathbf{N}_2' \rangle = 0$。又因 $\langle \mathbf{N}_2, \mathbf{N}_2' \rangle = 0$，因为 $\mathbf{N}_2$的长度为 $1$。所以 $\mathbf{N}_2'$垂直于 $\mathbf{N}_1$和 $\mathbf{N}_2$，$\boldsymbol{\alpha}'$也垂直于它们。两个法向量相互独立，故 $\mathbf{N}_2'$是 $\boldsymbol{\alpha}'$的倍数，且 @thm:gmap-rodrigues完成证明。
2. 由@ex:gmap-forms可知，平面或球面上的每条曲线都是平面或球面的曲率线。因此第一部分适用于平面或球面，其中$S_1$取平面或球面。
3. 水平面与旋转曲面的交线是纬线。由旋转对称性可知，同一条纬线上各点处两法向量的夹角相同。当水平面横截曲面时，第2部分表明这条纬线是曲率线。
:::

::: solution exr:gmap-ellipsoid-umbilics
1. $F(\boldsymbol{\alpha}(t)) = 1$的导数为$\langle \nabla F, \boldsymbol{\alpha}' \rangle = 0$和$\boldsymbol{\alpha}'^{\mathsf T} D^2F\,\boldsymbol{\alpha}' + \langle \nabla F, \boldsymbol{\alpha}'' \rangle = 0$，其中$D^2F = 2\,\mathrm{diag}(1/a^2, 1/b^2, 1/c^2)$。两边除以$\lVert \nabla F \rVert$。由@thm:gmap-meusnier得$\langle \boldsymbol{\alpha}''(0), \mathbf{N} \rangle = II_{\mathbf{p}}(\mathbf{w})$，因此$II_{\mathbf{p}}(\mathbf{w}) = -2Q(\mathbf{w})/\lVert \nabla F(\mathbf{p}) \rVert$。
2. 由第1部分可知，$II_{\mathbf{p}}$是$\lVert \mathbf{w} \rVert^2$的倍数，当且仅当$Q$是。商$Q(\mathbf{w})/\lVert \mathbf{w} \rVert^2$在$\mathbb{R}^3$上取值介于$1/a^2$与$1/c^2$之间。每一个通过$\mathbf{0}$的平面都与平面$w_3 = 0$和平面$w_1 = 0$相交，得到非零向量。在第一个平面上，商至多为$1/b^2$；在第二个平面上，商至少为$1/b^2$。若商在$T_{\mathbf{p}}S$上为常数，则迫使$\mu = 1/b^2$成立。
3. 有$Q(\mathbf{w}) - \lVert \mathbf{w} \rVert^2/b^2 = \gamma w_3^2 - \beta w_1^2$，其中$\beta = 1/b^2 - 1/a^2 > 0$，$\gamma = 1/c^2 - 1/b^2 > 0$。它是乘积$(\sqrt\gamma\,w_3 - \sqrt\beta\,w_1)(\sqrt\gamma\,w_3 + \sqrt\beta\,w_1)$，因此在过$y$轴的这两个平面的并集上为零。若某个切平面使其为零，则该切平面必为这两个平面之一，所以$\nabla F(\mathbf{p})/2 = (x/a^2, y/b^2, z/c^2)$是$t(\pm\sqrt\beta, 0, \sqrt\gamma)$的倍数。于是$y = 0$、$x = \pm a^2 t\sqrt\beta$、$z = c^2 t\sqrt\gamma$。$S$的方程给出$t^2(a^2\beta + c^2\gamma) = 1$，其中$a^2\beta + c^2\gamma = (a^2 - c^2)/b^2$。于是$x^2 = a^4\beta b^2/(a^2 - c^2) = a^2(a^2 - b^2)/(a^2 - c^2)$，同理$z^2 = c^2(b^2 - c^2)/(a^2 - c^2)$。反之，在这四个点处，$T_{\mathbf{p}}S$是这两个平面之一，因此该点是脐点。
:::

::: solution exr:gmap-euler1767
1. $k_n = \ell\cos^2\phi + 2m\cos\phi\sin\phi + n\sin^2\phi$。用倍角公式，它可写成$L + M\cos 2\phi + N\sin 2\phi$，其中$L = (\ell + n)/2$，$M = (\ell - n)/2$，$N = m$。
2. 写成$(M, N) = \rho(\cos 2\phi_0, \sin 2\phi_0)$，其中$\rho > 0$。于是$k_n = L + \rho\cos(2\phi - 2\phi_0)$，最大值在$\phi_0$处取到，最小值在$\phi_0 + \pi/2$处取到。在欧拉公式中，从最大曲率截面起量角$\phi$。于是$1/r = (f + g + (f - g)\cos 2\phi)/(2fg) = \cos^2\phi/g + \sin^2\phi/f$。这正是@eq:gmap-euler，其中$k_1 = 1/g$，$k_2 = 1/f$。
3. $2\phi$的值为$0^\circ$、$120^\circ$、$240^\circ$。在这些值上，$\cos 2\phi$、$\sin 2\phi$和$\cos 2\phi\sin 2\phi$各自的和分别为$0$；$\cos^2 2\phi$和$\sin^2 2\phi$的和为$3/2$。因此$L = (c_0 + c_1 + c_2)/3$，$M = (2c_0 - c_1 - c_2)/3$，$N = (c_1 - c_2)/\sqrt3$。
:::

::: solution exr:gmap-meusnier1785
1. 斜平面包含$\mathbf{T}$和$\mathbf{n}$。它与切平面的夹角，是$\mathbf{n}$与$T_{\mathbf{p}}S$中垂直于$\mathbf{T}$的直线之间的夹角，即$\pi/2 - \theta$或$\theta - \pi/2$。所以$\sin\omega = \lvert\cos\theta\rvert$。由@thm:gmap-meusnier得$\lvert k_n \rvert = \kappa\lvert\cos\theta\rvert$，即$1/R' = \sin\omega/R$，也就是$R = R'\sin\omega$。
2. 沿纬线方向的法平面是水平的，该法截面在斜平面水平线方向上的短半轴为$r$。斜平面与水平面成$\pi/2 - \omega$角，因此长半轴为$r/\cos(\pi/2 - \omega) = r/\sin\omega$。点$\mathbf{p}$是长轴的一个端点，因为该点处的切线与短轴平行。半轴为$\alpha > \beta$的椭圆，在其长轴端点处的曲率为$\alpha/\beta^2$，所以$R = \beta^2/\alpha = r\sin\omega$。法截面是半径为$R' = r$的圆，因此$R = R'\sin\omega$。
3. 这是@thm:gmap-umbilical。该命题省略了平面情况，在平面中两个半径都是无穷大。
:::

::: solution exr:gmap-dupin1813
1. 由@prop:gmap-dupin可知，指标线与$\mathbf{T}$所在射线相交，交点到原点的距离为$1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$。其平方是法截线的曲率半径$1/\lvert k_n(\mathbf{T}) \rvert$。
2. 共轭是对称的，因为$W$是自伴的。对于主方向$\langle W\mathbf{e}_1, \mathbf{e}_2 \rangle = k_1\langle \mathbf{e}_1, \mathbf{e}_2 \rangle = 0$。一个渐近方向有$\langle W\mathbf{T}, \mathbf{T} \rangle = II(\mathbf{T}) = 0$。
3. 在$\mathbf{p}$处，形式$\langle \mathbf{a}, \mathbf{b} \rangle_{II} = \langle W\mathbf{a}, \mathbf{b} \rangle$是一个内积，因为$k_1, k_2 > 0$。向量$\mathbf{w}_i/\sqrt{k_n(\mathbf{w}_i)}$关于它是标准正交的，$\mathbf{e}_i/\sqrt{k_i}$也是。$W^{-1}$关于这个内积是自伴的，且$\langle W^{-1}\mathbf{a}, \mathbf{a} \rangle_{II} = \lVert \mathbf{a} \rVert^2$。$W^{-1}$的迹等于任一标准正交基$\mathbf{a}_1, \mathbf{a}_2$中$\langle W^{-1}\mathbf{a}_i, \mathbf{a}_i \rangle_{II}$之和。对这两个基，这给出$1/k_n(\mathbf{w}_1) + 1/k_n(\mathbf{w}_2) = 1/k_1 + 1/k_2$。
:::

::: solution exr:gmap-ellipsoid-compute
1. 网格上$k_1k_2$与$K$之间的最大差值是$1.7 \cdot 10^{-7}$。这是二阶差分与$h = 10^{-4}$之间的误差，正如@alg:gmap-principal所预测的。
2. 最小值$k_1 - k_2 \approx 0.0070$在$u \approx 6.2753$，$v \approx 0.6519$处取得，即点$(2.3848, -0.0125, 0.6067)$。脐点$(3\sqrt{5/8}, 0, \sqrt{3/8}) \approx (2.3717, 0, 0.6124)$处有$v \approx 0.6591$和$k_1 = k_2 = -0.375$。网格在$u$和$v$两个方向上的步长均为$0.0157$，因此不经过脐点，且$k_1 - k_2$随到脐点的距离线性增长。
3. 最小的$k_2$是$-2.99767$，最大的$k_1$是$-0.111114$。参数化的法向量指向外侧，因此两个曲率均为负。在最长轴的端点$(\pm 3, 0, 0)$处，$xz$平面内的法截面是半轴为$3$和$1$的椭圆，该端点处的曲率为$a/c^2 = 3$。在$(0, 0, \pm 1)$处，同一椭圆的曲率为$c/a^2 = 1/9$。网格接近这些点，但未取到这些点。
:::

::: solution exr:gmap-lean
对于对称矩阵，判别式为$(a + c)^2 - 4(ac - b^2) = (a - c)^2 + 4b^2$，因此`nlinarith`用这些平方项完成了第一个目标。对于第二个目标，$\cos(\theta + \pi/2) = -\sin\theta$和$\sin(\theta + \pi/2) = \cos\theta$，其余部分是$(k_1 + k_2)(\sin^2\theta + \cos^2\theta - 1) = 0$。

```lean
example (a b c k₁ k₂ θ : ℝ) :
    0 ≤ (Matrix.trace !![a, b; b, c]) ^ 2 - 4 * Matrix.det !![a, b; b, c] ∧
      (k₁ * Real.cos θ ^ 2 + k₂ * Real.sin θ ^ 2)
        + (k₁ * Real.cos (θ + Real.pi / 2) ^ 2 + k₂ * Real.sin (θ + Real.pi / 2) ^ 2) = k₁ + k₂ := by
  constructor
  · simp only [Matrix.trace_fin_two_of, Matrix.det_fin_two_of]
    nlinarith [sq_nonneg (a - c), sq_nonneg b]
  · rw [Real.cos_add_pi_div_two, Real.sin_add_pi_div_two]
    linear_combination (k₁ + k₂) * Real.sin_sq_add_cos_sq θ
```
:::
