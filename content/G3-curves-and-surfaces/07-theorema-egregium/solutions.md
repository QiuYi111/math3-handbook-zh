---
title: 答案与解法
---

## 自我检测

::: answer chk:egr-christoffel
1. 两个图表都有$E = G = 1$和$F = 0$，且系数为常数。因此@eq:egr-christoffel-systems的右边为零，所有六个符号对两者而言都是$0$。对于圆柱面，$\mathbf{x}_{uu} = (-\cos u, -\sin u, 0)$是法向量，$\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$与此一致。
2. 由@eq:egr-christoffel-orthogonal与$E = G = \lambda$得：$\Gamma^1_{11} = \lambda_u/(2\lambda)$，$\Gamma^2_{11} = -\lambda_v/(2\lambda)$，$\Gamma^1_{12} = \lambda_v/(2\lambda)$，$\Gamma^2_{12} = \lambda_u/(2\lambda)$，$\Gamma^1_{22} = -\lambda_u/(2\lambda)$和$\Gamma^2_{22} = \lambda_v/(2\lambda)$。
:::

::: answer chk:egr-compatibility
1. 唯一不为零的符号是$\Gamma^2_{12} = 1/r$和$\Gamma^1_{22} = -r$。@eq:egr-gauss左边是$(1/r)_r + (1/r)^2 = -1/r^2 + 1/r^2 = 0$，右边是$-E \cdot 0 = 0$。
2. 所有克里斯托费尔符号都为零，因此@eq:egr-codazzi表示$e_v = f_u$和$f_v = g_u$。
:::

::: answer chk:egr-theorem
1. 这里$\sqrt{EG} = r$、$E_v = 0$和$G_u/\sqrt{EG} = 2r/r = 2$。$2$的导数是$0$，所以$K = 0$，关于极坐标平面。
2. 由$\lambda = e^{2\mu}$、$\log\lambda = 2\mu$和@eq:egr-isothermal可得$K = -e^{-2\mu}\Delta\mu$。因此$K = 0$当且仅当$\Delta\mu = 0$，即当且仅当$\mu$是调和函数。
:::

::: answer chk:egr-consequences
1. 不。根据@eq:gcv-torus，在环面上仅在两条曲线$v = \pm\pi/2$上成立$K = 0$。因此，环面上每个开集都包含具有$K \ne 0$的点，但圆柱面上所有点都不存在$K = 0$。局部等距会保持$K$。
2. $k_1k_2 = 0$，所以其中一个为$0$，另一个为$k_1 + k_2 = 2H$。
:::

::: answer chk:egr-bonnet
1. 设$\rho$是关于过原点的平面的反射。对于正交矩阵$Q$，有$Q\mathbf{a} \times Q\mathbf{b} = (\det Q)\,Q(\mathbf{a} \times \mathbf{b})$。因此，图表$\rho \circ \mathbf{x}$具有与$\mathbf{x}$相同的$E$、$F$、$G$，其法向量为$-\rho\mathbf{N}$，系数为$-e$、$-f$、$-g$。由@thm:egr-bonnet-unique可知，第二个图表是刚体运动$T$的$T \circ \rho \circ \mathbf{x}$：它是第一个图表的镜像，并在空间中平移。
2. 证明中的集合$A$仍然是既开又闭的，但它可以是两个圆盘之一。在每个圆盘上都有一个刚体运动，且这两个运动可能不同。例如，设$\mathbf{x}(u, v) = (u, v, 0)$在两个圆盘上成立，设$\bar{\mathbf{x}} = \mathbf{x}$在第一个圆盘上，$\bar{\mathbf{x}} = \mathbf{x} + (0, 0, 1)$在第二个圆盘上。
:::

::: answer chk:egr-intrinsic
1. 两者都是内在的。边界是一条曲线，曲线的长度是内在的。积分是$\iint K\sqrt{EG - F^2}\,du\,dv$，而$K$和$E$，$F$，$G$在局部等距下保持不变。
2. 对于$E = 1$和$F = 0$，@eq:egr-orthogonal变为$K = -(\sqrt G)_{uu}/\sqrt G$，因为$G_u/\sqrt G = 2(\sqrt G)_u$。代入$\sqrt G = \cosh u$可得$K = -1$，代入$\sqrt G = \sin u$可得$K = 1$。
:::

## 练习题

::: solution exr:egr-sphere-symbols
1. 由$\mathbf{x}_u = r\cos v\,(-\sin u, \cos u, 0)$和$\mathbf{x}_v = r(-\sin v\cos u, -\sin v\sin u, \cos v)$得$E = r^2\cos^2 v$，$F = 0$，$G = r^2$。这些导数中只有$E_v = -2r^2\sin v\cos v$不为零。由@eq:egr-christoffel-orthogonal得$\Gamma^2_{11} = -E_v/(2G) = \sin v\cos v$，再由$\Gamma^1_{12} = E_v/(2E) = -\tan v$得其余四个符号为$0$。
2. @eq:egr-gauss的左边是$-(\sin v\cos v)_v + (-\tan v)\sin v\cos v = -\cos^2 v + \sin^2 v - \sin^2 v = -\cos^2 v$。所以$-\cos^2 v = -r^2\cos^2 v\,K$，且$K = 1/r^2$。
3. $\sqrt{EG} = r^2\cos v$、$E_v/\sqrt{EG} = -2\sin v$和$G_u = 0$。所以$K = -\frac{1}{2r^2\cos v}(-2\cos v) = 1/r^2$。
:::

::: solution exr:egr-half-plane-symbols
1. 这里$\lambda = v^{-2}$，$\lambda_u = 0$和$\lambda_v/\lambda = -2/v$。由@chk:egr-christoffel得$\Gamma^2_{11} = 1/v$，$\Gamma^1_{12} = -1/v$，$\Gamma^2_{22} = -1/v$，$\Gamma^1_{11} = \Gamma^2_{12} = \Gamma^1_{22} = 0$。
2. @eq:egr-gauss的左边是$-(1/v)_v + (-1/v)(1/v) - (1/v)(-1/v) = 1/v^2$。所以$1/v^2 = -K/v^2$，且$K = -1$。
3. 由$E = 1$、$F = 0$和$\sqrt G = e^u$，可知@chk:egr-intrinsic得出$K = -e^u/e^u = -1$。若$w = e^{-u}$，则$dw = -w\,du$，因此$du^2 = dw^2/w^2$，且$e^{2u} = 1/w^2$。度量变为$(dw^2 + dv^2)/w^2$，当$u$遍历$\mathbb{R}$时，$w$遍历全部的$(0, \infty)$。
:::

::: solution exr:egr-parabolic
1. $\mathbf{x}_u = (2u, 2v, 0)$ 和 $\mathbf{x}_v = (-2v, 2u, 0)$，所以 $E = G = 4(u^2 + v^2)$ 和 $F = -4uv + 4uv = 0$。
2. 设$\rho = u^2 + v^2$。则$\lambda = 4\rho$，$\lambda_u/(2\lambda) = u/\rho$和$\lambda_v/(2\lambda) = v/\rho$。由@chk:egr-christoffel得$\Gamma^1_{11} = \Gamma^2_{12} = u/\rho$，$\Gamma^1_{22} = -u/\rho$，$\Gamma^1_{12} = \Gamma^2_{22} = v/\rho$和$\Gamma^2_{11} = -v/\rho$。它们在$U$上都不恒为零，尽管该曲面是平面。
3. $\log\lambda = \log 4 + \log\rho$，以及$(\log\rho)_{uu} = 2(v^2 - u^2)/\rho^2$，$(\log\rho)_{vv} = 2(u^2 - v^2)/\rho^2$。所以$\Delta(\log\lambda) = 0$和$K = 0$，这正是平面片应有的性质。
:::

::: solution exr:egr-torus-brioschi
1. 设$\varphi = A + R\cos v$。则$\sqrt{EG} = R\varphi$，$E_v = 2\varphi\varphi' = -2R\varphi\sin v$和$G_u = 0$。所以$E_v/\sqrt{EG} = -2\sin v$，而由@eq:egr-orthogonal得$K = -\frac{1}{2R\varphi}(-2\cos v) = \cos v/(R\varphi)$。这就是@eq:gcv-torus。
2. 当$F = 0$、$E_u = 0$和$G$为常数时，第一个行列式的行是$(-\frac12E_{vv}, 0, -\frac12E_v)$、$(0, E, 0)$、$(0, 0, G)$，其值为$-\frac12E_{vv}EG$。第二个行列式的行是$(0, \frac12E_v, 0)$、$(\frac12E_v, E, 0)$、$(0, 0, G)$，其值为$-\frac14E_v^2G$。所以$K = -E_{vv}/(2EG) + E_v^2/(4E^2G)$。取$E_v = 2\varphi\varphi'$和$E_{vv} = 2\varphi'^2 + 2\varphi\varphi''$，这等于$-(\varphi'^2 + \varphi\varphi'')/(\varphi^2G) + \varphi'^2/(\varphi^2G) = -\varphi''/(\varphi G)$。由于$\varphi'' = -R\cos v$和$G = R^2$，又得到第1部分。
3. 恰好当$\cos v = 0$时$K = 0$，即在顶部圆$v = \pi/2$和底部圆$v = -\pi/2$上。在圆$v = 0$上，$K = 1/(R(A + R)) > 0$，由连续性，在其附近$K > 0$。若存在到平面开集的局部等距，则由@eq:egr-keeps-k在那里可得$K = 0$。
:::

::: solution exr:egr-codazzi-revolution
1. $\mathbf{x}_u = \varphi(-\sin u, \cos u, 0)$和$\mathbf{x}_v = (\varphi'\cos u, \varphi'\sin u, \psi')$得出$\mathbf{x}_u \times \mathbf{x}_v = \varphi(\psi'\cos u, \psi'\sin u, -\varphi')$，其长度为$\varphi$。因此$\mathbf{N} = (\psi'\cos u, \psi'\sin u, -\varphi')$。利用$\mathbf{x}_{uu} = -\varphi(\cos u, \sin u, 0)$、$\mathbf{x}_{uv} = \varphi'(-\sin u, \cos u, 0)$和$\mathbf{x}_{vv} = (\varphi''\cos u, \varphi''\sin u, \psi'')$，可得$e = -\varphi\psi'$、$f = 0$和$g = \varphi''\psi' - \varphi'\psi''$。
2. 利用$\Gamma^1_{12} = \varphi'/\varphi$和$\Gamma^2_{11} = -\varphi\varphi'$，第一行变为
$$ -\varphi'\psi' - \varphi\psi'' = -\varphi'\psi' + \varphi\varphi'(\varphi''\psi' - \varphi'\psi'') . $$
除以$\varphi$并利用$1 - \varphi'^2 = \psi'^2$，它变为$-\psi'^2\psi'' = \varphi'\varphi''\psi'$，即$\psi'(\varphi'\varphi'' + \psi'\psi'') = 0$。它成立是因为$\varphi'\varphi'' + \psi'\psi''$是$\varphi'^2 + \psi'^2 = 1$的导数的一半。
3. $f = 0$，$g$与$u$无关，且$\Gamma^1_{22} = \Gamma^2_{12} = 0$。所以第二行两边都是$0$。
:::

::: solution exr:egr-flat-metrics
1. $E$、$F$、$G$为常数，所以所有克里斯托费尔符号都是$0$，由@eq:egr-gauss得$-EK = 0$。该坐标图有$\mathbf{x}_u = (1, 0, 0)$和$\mathbf{x}_v = (\cos\alpha, \sin\alpha, 0)$，所以$E = 1$，$F = \cos\alpha$，$G = 1$。
2. 由@chk:egr-theorem，得$K = 0$。设$w = v/\sin a$。则$\mathbf{x}_u = (\sin a\cos w, \sin a\sin w, \cos a)$且$\mathbf{x}_v = u(-\sin w, \cos w, 0)$。所以$E = \sin^2 a + \cos^2 a = 1$，$F = 0$和$G = u^2$。这些点满足$z = \cot a\,\sqrt{x^2 + y^2}$，是一个半顶角为$a$的锥面。
3. $\log\lambda = 2u$是调和的，所以由@eq:egr-isothermal得$K = 0$。该坐标图有$\mathbf{x}_u = e^u(\cos v, \sin v, 0)$和$\mathbf{x}_v = e^u(-\sin v, \cos v, 0)$，所以$E = G = e^{2u}$和$F = 0$。它就是极坐标下的平面，其中$r = e^u$。
:::

::: solution exr:egr-log-helicoid
1. $h_x = x/r^2$，$h_y = y/r^2$，$h_{xx} = (y^2 - x^2)/r^4$，$h_{yy} = (x^2 - y^2)/r^4$和$h_{xy} = -2xy/r^4$。所以$h_{xx}h_{yy} - h_{xy}^2 = -(x^2 + y^2)^2/r^8 = -1/r^4$，和$w^2 = 1 + 1/r^2$。由@prop:gcv-graph，得$K = -1/(r^4(1 + 1/r^2)^2) = -1/(1 + r^2)^2$。
2. $\mathbf{y}_u \times \mathbf{y}_v = (\sin v, -\cos v, u)$的长度是$\sqrt{1 + u^2}$。利用$\mathbf{y}_{uu} = \mathbf{0}$、$\mathbf{y}_{uv} = (-\sin v, \cos v, 0)$和$\mathbf{y}_{vv} = -u(\cos v, \sin v, 0)$，可得$e = 0$、$f = -1/\sqrt{1 + u^2}$和$g = 0$。利用$EG - F^2 = 1 + u^2$，@eq:gcv-formulas得到$K = -f^2/(1 + u^2) = -1/(1 + u^2)^2$。
3. 在$S_1$上，长度为$\int_1^2 \sqrt{1 + 1/u^2}\,du = \big[\sqrt{1 + u^2} - \operatorname{arsinh}(1/u)\big]_1^2 = (\sqrt5 - \operatorname{arsinh}\tfrac12) - (\sqrt2 - \operatorname{arsinh}1) \approx 1.2220$。在螺旋面上，$E = 1$，所以长度为$1$。局部等距保持曲线的长度，所以它不能把第一条曲线映成长度为$1$的曲线。
:::

::: solution exr:egr-isothermal-gauss
1. 这就是@eq:egr-christoffel-orthogonal，取$E = G = \lambda$，如@chk:egr-christoffel中那样。
2. @eq:egr-gauss的左边是
$$ a_u - (-b)_v + b(-b) + a^2 - a \cdot a - (-b)\,b = a_u + b_v . $$
由于$a = \frac12(\log\lambda)_u$和$b = \frac12(\log\lambda)_v$，得$a_u + b_v = \frac12\Delta(\log\lambda)$。高斯方程给出$\frac12\Delta(\log\lambda) = -\lambda K$，即@eq:egr-isothermal。
3. @eq:egr-gauss-f的左边是$b_u - a_v + ab - (-b)(-a) = b_u - a_v$。$b_u$和$a_v$都是$\frac12(\log\lambda)_{uv}$，所以左边是$0$，$FK$也是。
4. 这里$\log\lambda = \log 4 - 2\log(1 - r^2)$，其中$r^2 = u^2 + v^2$。如同@ex:egr-sphere-stereo中那样，$\Delta\log(1 - r^2) = \frac1r\big( -2r^2/(1 - r^2) \big)' = -4/(1 - r^2)^2$。所以$\Delta(\log\lambda) = 8/(1 - r^2)^2$，且$K = -\frac{8}{(1 - r^2)^2} \cdot \frac{(1 - r^2)^2}{8} = -1$。从$1 + r^2$到$1 - r^2$的变换把$K = 1$变为$K = -1$。这就是庞加莱圆盘；第12章称之为@ex:egr-half-plane半平面的第二种图像。
:::

::: solution exr:egr-gradient-k
1. 记$\nabla K = \alpha\mathbf{x}_u + \beta\mathbf{x}_v$。由于$dK(\mathbf{x}_u) = K_u$和$dK(\mathbf{x}_v) = K_v$，有$E\alpha + F\beta = K_u$和$F\alpha + G\beta = K_v$。所以$\alpha = (GK_u - FK_v)/D$和$\beta = (EK_v - FK_u)/D$，其中$D = EG - F^2$，于是
$$ \lVert \nabla K \rVert^2 = \langle \nabla K, \alpha\mathbf{x}_u + \beta\mathbf{x}_v \rangle = \alpha K_u + \beta K_v = \frac{GK_u^2 - 2FK_uK_v + EK_v^2}{D} . $$
若$\boldsymbol{\varphi}$是局部等距且$\mathbf{x}$是坐标图，则$\boldsymbol{\varphi} \circ \mathbf{x}$有相同的$E$、$F$、$G$，并且由@eq:egr-keeps-k有相同的函数$K(u, v)$。所以该公式在对应点处给出相同的值。
2. 在两张曲面上都有$K = -(1 + u^2)^{-2}$，$K_u = 4u/(1 + u^2)^3$，$K_v = 0$和$F = 0$，所以$\lVert \nabla K \rVert^2 = K_u^2/E$。在$S_1$上，$E = (1 + u^2)/u^2$和$\lVert \nabla K \rVert^2 = 16u^4/(1 + u^2)^7$。在$S_2$上，$E = 1$和$\lVert \nabla K \rVert^2 = 16u^2/(1 + u^2)^6$。
3. 如同@prop:egr-same-k-not-isometric的证明，局部等距把$\mathbf{x}(u, v)$映到一点$\mathbf{y}(u, b)$，该点具有相同的$u$，因为它保持$K$。由第1部分，它还保持$\lVert \nabla K \rVert^2$，所以$16u^4/(1 + u^2)^7 = 16u^2/(1 + u^2)^6$，即$u^2 = 1 + u^2$。这在每一点都不成立。
:::

::: solution exr:egr-constant-principal
1. 由@ex:egr-codazzi-lines得$0 = (k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$，又有$k_2 \ne k_1$。所以$E_v = 0$。
2. 由@thm:gmap-weingarten取$F = f = 0$，有$a_{11} = -e/E = -c$和$a_{21} = 0$，所以$\mathbf{N}_u = -c\,\mathbf{x}_u$。于是$(\mathbf{x} + \mathbf{N}/c)_u = \mathbf{x}_u - \mathbf{x}_u = \mathbf{0}$。
3. 由于$E$只依赖于$u$，$s = \int\sqrt{E}\,du$是一个新坐标，以$s$、$v$为坐标的图有$E = 1$，$F = 0$，$f = 0$，并且仍有$e/E = c$。现在$E_u = E_v = 0$，所以由@eq:egr-christoffel-orthogonal得$\Gamma^1_{11} = \Gamma^2_{11} = 0$，而@eq:egr-frame给出$\mathbf{x}_{uu} = e\mathbf{N} = c\mathbf{N}$。由第2部分，$\mathbf{N} = c(\mathbf{m} - \mathbf{x})$，所以$\mathbf{x}_{uu} = -c^2(\mathbf{x} - \mathbf{m})$。设$\mathbf{y} = \mathbf{x} - \mathbf{m}$沿曲线。则$\mathbf{y}'' = -c^2\mathbf{y}$，所以$\mathbf{y}(u) = \mathbf{y}_0\cos cu + (\mathbf{y}_0'/c)\sin cu$。这里$\mathbf{y}_0 = -\mathbf{N}/c$的长度为$1/\lvert c \rvert$，$\mathbf{y}_0' = \mathbf{x}_u$是与它正交的单位向量。所以$\mathbf{y}$在以$\mathbf{0}$为圆心、半径为$1/\lvert c \rvert$的圆上运动，而$\mathbf{x}$在以$\mathbf{m}$为圆心的圆上运动。
4. 由@eq:gmap-torus可知，$g/G = -1/R$是常数，且$e/E = -\cos v/(A + R\cos v)$永不等于它，因为$A > 0$。当$u$和$v$的角色互换时，第3部分给出半径为$R$的圆$u = u_0$，即子午线。它们的中心$\mathbf{x} - R\mathbf{N}$位于$xy$平面内半径为$A$的圆上。
:::

::: solution exr:egr-normal-mixed
1. 将$\langle \mathbf{N}_u, \mathbf{x}_u \rangle = -e$对$v$求导，将$\langle \mathbf{N}_v, \mathbf{x}_u \rangle = -f$对$u$求导：
$$ \langle \mathbf{N}_{uv}, \mathbf{x}_u \rangle = -e_v - \langle \mathbf{N}_u, \mathbf{x}_{uv} \rangle , \qquad \langle \mathbf{N}_{vu}, \mathbf{x}_u \rangle = -f_u - \langle \mathbf{N}_v, \mathbf{x}_{uu} \rangle . $$
由@eq:egr-frame和$\langle \mathbf{N}_u, \mathbf{N} \rangle = 0$得$\langle \mathbf{N}_u, \mathbf{x}_{uv} \rangle = -e\Gamma^1_{12} - f\Gamma^2_{12}$和$\langle \mathbf{N}_v, \mathbf{x}_{uu} \rangle = -f\Gamma^1_{11} - g\Gamma^2_{11}$。两者之差即为所称的表达式。
2. 同理，由$\langle \mathbf{N}_u, \mathbf{x}_v \rangle = -f$和$\langle \mathbf{N}_v, \mathbf{x}_v \rangle = -g$得
$$ \langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_v \rangle = g_u - f_v + e\,\Gamma^1_{22} + f\,(\Gamma^2_{22} - \Gamma^1_{12}) - g\,\Gamma^2_{12} . $$
3. 对$\langle \mathbf{N}_u, \mathbf{N} \rangle = 0$在$v$中求导：$\langle \mathbf{N}_{uv}, \mathbf{N} \rangle = -\langle \mathbf{N}_u, \mathbf{N}_v \rangle$。同样地，$\langle \mathbf{N}_{vu}, \mathbf{N} \rangle = -\langle \mathbf{N}_v, \mathbf{N}_u \rangle$，相同的数值。由于$\mathbf{x}_u$，$\mathbf{x}_v$，$\mathbf{N}$构成一组基底，$\mathbf{N}_{uv} - \mathbf{N}_{vu} = \mathbf{0}$成立当且仅当第1部分和第2部分的表达式均为零，而这正是@eq:egr-codazzi中的两条方程。因此，@thm:schwarz对于$\mathbf{N}$再次给出柯达齐-马因达方程，并无更多内容。
:::

::: solution exr:egr-gauss1827
1. 当$F = 0$时，高斯公式为$4E^2G^2k = E(E_qG_q + G_p^2) + G(E_pG_p + E_q^2) - 2EG(E_{qq} + G_{pp})$。两边除以$4E^2G^2$，并令$p = u$、$q = v$：
$$ k = -\frac{E_{vv} + G_{uu}}{2EG} + \frac{E_vG_v + G_u^2}{4EG^2} + \frac{E_uG_u + E_v^2}{4E^2G} . $$
这是@thm:egr-orthogonal证明中的第二个式子，只是括号已经展开。
2. 令$D = EG - F^2$。将@eq:egr-brioschi的第一个行列式沿第一行展开：
$$ \big( -\tfrac12E_{vv} + F_{uv} - \tfrac12G_{uu} \big)D - \tfrac12E_u\big( (F_v - \tfrac12G_u)G - \tfrac12FG_v \big) + (F_u - \tfrac12E_v)\big( (F_v - \tfrac12G_u)F - \tfrac12EG_v \big) . $$
第二个行列式是$-\frac14E_v^2G + \frac12FE_vG_u - \frac14EG_u^2$。两者之差的四倍为
$$ \begin{aligned} &{-2}D(E_{vv} - 2F_{uv} + G_{uu}) + E(E_vG_v - 2F_uG_v + G_u^2) \\ &\quad + G(E_uG_u - 2E_uF_v + E_v^2) + F(E_uG_v - E_vG_u - 2E_vF_v + 4F_uF_v - 2F_uG_u) . \end{aligned} $$
利用$p = u$和$q = v$，这是高斯公式右边各项的逐项结果。
3. 设$\boldsymbol{\varphi}$是在图表$\mathbf{x}$中区域$R = \mathbf{x}(Q)$上的一一对应的局部等距映射。则$\boldsymbol{\varphi}(R) = (\boldsymbol{\varphi} \circ \mathbf{x})(Q)$，且图表$\boldsymbol{\varphi} \circ \mathbf{x}$具有相同的$E$、$F$、$G$。由@eq:egr-keeps-k可知，它也具有相同的函数$K(u, v)$。因此，$\iint_R K\,dA$和$\iint_{\boldsymbol{\varphi}(R)} \bar K\,dA$是同一个积分$\iint_Q K\sqrt{EG - F^2}\,du\,dv$。
:::

::: solution exr:egr-brioschi1852
1. 图表的法线为$\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v/\sqrt{EG - F^2}$，所以$e = \langle \mathbf{x}_{uu}, \mathbf{x}_u \times \mathbf{x}_v \rangle/\sqrt{EG - F^2} = D/\sqrt{EG - F^2}$；$f$和$g$同理。于是$(DD_1 - D'^2)/(EG - F^2)^2 = (eg - f^2)/(EG - F^2)$，由@eq:gcv-formulas知它等于$K$。曲率半径为$1/\lvert k_i \rvert$，而$1/(R_1R_2)$与$K$同号。
2. 对于$\mathbf{x} = (u, v, h)$，第$\mathbf{x}_u = (1, 0, h_u)$行和第$\mathbf{x}_v = (0, 1, h_v)$行以及二阶导数$(0, 0, h_{uu})$、$(0, 0, h_{uv})$、$(0, 0, h_{vv})$得到$D = h_{uu}$、$D' = h_{uv}$、$D_1 = h_{vv}$。另外$EG - F^2 = (1 + h_u^2)(1 + h_v^2) - h_u^2h_v^2 = 1 + h_u^2 + h_v^2 = w^2$。因此$K = (h_{uu}h_{vv} - h_{uv}^2)/w^4$。
3. 由于$s_u = s_v = 1/\sqrt2$和$t_u = -t_v = 1/\sqrt2$，平面图表的$\mathbf{x}_u = (1, 1, 0)/\sqrt2$和$\mathbf{x}_v = (1, -1, 0)/\sqrt2$，圆柱图表的$\mathbf{y}_u = (-\sin s, \cos s, 1)/\sqrt2$和$\mathbf{y}_v = (-\sin s, \cos s, -1)/\sqrt2$。两者都有$E = G = 1$和$F = 0$。平面图表的二阶导数全为零，所以$\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle = \lvert \mathbf{x}_{uv} \rvert^2 = 0$。圆柱图表有$\mathbf{y}_{uu} = \mathbf{y}_{uv} = \mathbf{y}_{vv} = -\frac12(\cos s, \sin s, 0)$，所以两个数值都是$\frac14$。两个图表的差都是$0$，与公式$-\frac12E_{vv} + F_{uv} - \frac12G_{uu} = 0$所述一致。
:::

::: solution exr:egr-codazzi1868
1. 由@eq:egr-christoffel-orthogonal可知，@eq:egr-codazzi第一行右边的表达式是
$$ e\frac{E_v}{2E} + f\Big( \frac{G_u}{2G} - \frac{E_u}{2E} \Big) + g\frac{E_v}{2G} , $$
这正是第一条待证方程。第二行右边是$-e\frac{G_u}{2E} + f\big( \frac{G_v}{2G} - \frac{E_v}{2E} \big) - g\frac{G_u}{2G}$，而第二条待证方程是这个方程乘以$-1$得到的。
2. 用$f = 0$时，直线是$e_v = \frac{E_v}{2}(k_1 + k_2)$和$g_u = \frac{G_u}{2}(k_1 + k_2)$。用$e = k_1E$和$g = k_2G$时，它们变为$(k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$和$(k_2)_u = \frac{G_u}{2G}(k_1 - k_2)$。
3. 由于$k_1$和$k_2$都是常数，第2部分给出$E_v(k_2 - k_1) = 0$和$G_u(k_1 - k_2) = 0$，所以$E_v = G_u = 0$。于是@eq:egr-orthogonal的两项均为零，从而$k_1k_2 = K = 0$。因此一个主曲率是$0$，另一个是常数$c \ne 0$。现在$E$只依赖于$u$，$G$只依赖于$v$，所以新坐标$\int\sqrt E\,du$和$\int\sqrt G\,dv$使$E = G = 1$和$F = 0$成立。记$k_2 = 0$。则$e = c$和$f = g = 0$，这就是半径为$1/\lvert c \rvert$的圆柱面（@exr:egr-bonnet1867）的形式。由@thm:egr-bonnet-unique可知，这样的坐标图是圆柱面的一部分。
:::

::: solution exr:egr-bonnet1867
1. $E$、$F$、$G$都是常数，所以所有克里斯托费尔符号均为零，且$eg - f^2 = 0$。因此@eq:egr-gauss的两边都是$0$。柯达齐-马因达方程化为$e_v = f_u = 0$和$f_v = g_u$，两式都成立。所以它们成立当且仅当$e_v = 0$，即当$e$只依赖于$u$时，因为圆盘与每条直线$u = u_0$相交于一条线段。
2. 由@thm:gmap-weingarten得$a_{11} = -c$和$a_{12} = a_{21} = a_{22} = 0$。所以标架满足$\mathbf{x}_{uu} = c\mathbf{N}$、$\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$、$\mathbf{N}_u = -c\,\mathbf{x}_u$和$\mathbf{N}_v = \mathbf{0}$。由于$\mathbf{x}_v$的两个导数均为零，$\mathbf{x}_v = \mathbf{b}$是常数，且$\lvert \mathbf{b} \rvert^2 = G = 1$。另外$\mathbf{x}_{uuu} = c\mathbf{N}_u = -c^2\mathbf{x}_u$，且$\mathbf{x}_u$只依赖于$u$。所以$\mathbf{x}_u = \mathbf{p}\cos cu + \mathbf{q}\sin cu$，其中$\mathbf{p}$和$c\mathbf{q}$分别是$\mathbf{x}_u$和$\mathbf{x}_{uu} = c\mathbf{N}$在$u = 0$处的值。于是$\mathbf{p}$、$\mathbf{q}$、$\mathbf{b}$两两正交且为单位向量，且
$$ \mathbf{x}(u, v) = \mathbf{m} + \frac1c\big( \mathbf{p}\sin cu - \mathbf{q}\cos cu \big) + v\,\mathbf{b} $$
其中$\mathbf{m}$是常点。这是半径为$1/\lvert c \rvert$、轴线为$\mathbf{m} + v\mathbf{b}$的圆柱面。
3. 与第2部分一样，$\mathbf{x}_v = \mathbf{b}$是常单位向量，$\mathbf{x}_u = \mathbf{T}(u)$只依赖于$u$，$\mathbf{N}$只依赖于$u$，且$\mathbf{T}' = e\mathbf{N}$、$\mathbf{N}' = -e\mathbf{T}$。所以$\mathbf{x}(u, v) = \boldsymbol{\gamma}(u) + v\mathbf{b}$，其中$\boldsymbol{\gamma}(u) = \mathbf{x}(u, 0)$。由于$\langle \boldsymbol{\gamma}, \mathbf{b} \rangle' = \langle \mathbf{T}, \mathbf{b} \rangle = F = 0$，曲线$\boldsymbol{\gamma}$位于垂直于$\mathbf{b}$的平面内。它以单位速率运动，且$\mathbf{T}' = e\mathbf{N}$，其中$\mathbf{N}$是该平面内的单位向量，所以它的曲率是$\lvert e(u) \rvert$。对于$e(u) = u$，弧长$u$处的曲率是$\lvert u \rvert$，该曲线就是回旋曲线。
:::

::: solution exr:egr-brioschi-compute
1. 错误是：

| $v$ | $h = 10^{-3}$ | $h = 10^{-4}$ | $h = 10^{-3}v$ |
|---|---|---|---|
| $1$ | $3.00 \cdot 10^{-6}$ | $3.16 \cdot 10^{-8}$ | $3.00 \cdot 10^{-6}$ |
| $0.1$ | $3.00 \cdot 10^{-4}$ | $3.00 \cdot 10^{-6}$ | $3.00 \cdot 10^{-6}$ |
| $0.01$ | $3.13 \cdot 10^{-2}$ | $3.00 \cdot 10^{-4}$ | $3.00 \cdot 10^{-6}$ |

它们与$3(h/v)^2$相符。映射$(u, v) \mapsto (cu, cv)$把$E$和$G$都乘以$1/c^2$，并保持度量的形式。在$(0, cv)$处步长为$ch$的九个样本，就是在$(0, v)$处步长为$h$的样本除以$c^2$得到的，而`BrioschiK`的公式对两者给出相同的数值，仅在舍入上有差别。所以误差只依赖于$h/v$。在边缘$v = 0$附近，步长必须随$v$缩小。

2. 精确值是 $K = 0.2633693$。误差为：

| $h_1$ | $h_2 = 10^{-2}$ | $h_2 = 10^{-3}$ | $h_2 = 10^{-4}$ |
|---|---|---|---|
| $10^{-3}$ | $2.1 \cdot 10^{-6}$ | $5.7 \cdot 10^{-8}$ | $8.1 \cdot 10^{-7}$ |
| $10^{-5}$ | $2.0 \cdot 10^{-6}$ | $5.1 \cdot 10^{-6}$ | $9.4 \cdot 10^{-4}$ |
| $10^{-7}$ | $3.4 \cdot 10^{-6}$ | $3.2 \cdot 10^{-4}$ | $5.5 \cdot 10^{-3}$ |

最佳配对是$h_1 = h_2 = 10^{-3}$。`Induced`用中心差分计算$\mathbf{x}_u$和$\mathbf{x}_v$，所以度量的误差包括随点光滑变化的$h_1^2$阶误差和不随点变化的$\varepsilon/h_1$阶舍入误差。`BrioschiK`的二阶差分把第二部分除以$h_2^2$，所以其误差为$\varepsilon/(h_1h_2^2)$阶，并随两个步长缩小而增大。对于$h_2 = 10^{-2}$，二阶差分的误差$h_2^2$比这还要大。@alg:gcv-curvatures的形状算子只对图表求两次导，该点处的误差为$4.9 \cdot 10^{-9}$。诱导度量的`BrioschiK`实际上对图表求了三次导，因此失去了精度。
:::

::: solution exr:egr-lean
在第一个例子中，把两边都通分到分母$D = EG - F^2$，用`field_simp`，再把分子与`ring`比较。这就是@thm:egr-gauss-equation证明中的计算，以及其后的恒等式$e\,a_{12} - f\,a_{11} = FK$。在第二个例子中，`Matrix.det_fin_three`展开两个行列式，`ring`完成计算。

```lean
example (E F G e f g : ℝ) (hD : E * G - F ^ 2 ≠ 0) :
    e * ((f * F - g * E) / (E * G - F ^ 2)) - f * ((e * F - f * E) / (E * G - F ^ 2))
        = -E * ((e * g - f ^ 2) / (E * G - F ^ 2)) ∧
      e * ((g * F - f * G) / (E * G - F ^ 2)) - f * ((f * F - e * G) / (E * G - F ^ 2))
        = F * ((e * g - f ^ 2) / (E * G - F ^ 2)) := by
  constructor
  · field_simp
    ring
  · field_simp
    ring

example (E G Eu Ev Gu Gv Evv Guu : ℝ) :
    Matrix.det !![-Evv / 2 - Guu / 2, Eu / 2, -Ev / 2; -Gu / 2, E, 0; Gv / 2, 0, G]
        - Matrix.det !![0, Ev / 2, Gu / 2; Ev / 2, E, 0; Gu / 2, 0, G]
      = -(Evv + Guu) * E * G / 2 + (Eu * Gu * G + Ev * Gv * E + Ev ^ 2 * G + Gu ^ 2 * E) / 4 := by
  simp [Matrix.det_fin_three]
  ring
```
:::
