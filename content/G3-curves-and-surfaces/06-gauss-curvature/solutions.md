---
title: 答案与解法
---

## 自我检测

::: answer chk:gcv-definitions
1. $K = 3 \cdot (-1) = -3$和$H = (3 - 1)/2 = 1$。法向量的反向会改变两个主曲率的符号，因此$K = -3$再次成立且$H = -1$也成立。
2. 由@eq:gcv-principal-from-kh，$k_{1,2} = -2 \pm \sqrt{4 - 4} = -2$。所以$k_1 = k_2$，该点是脐点，且$W_{\mathbf{p}} = -2I$。
:::

::: answer chk:gcv-graphs
1. $h$在原点处的梯度为$\mathbf{0}$，其海森矩阵的行分别为$(2, 1)$和$(1, 4)$。由@prop:gcv-graph可知，$K = 8 - 1 = 7$和$H = (2 + 4)/2 = 3$。由于$K > 0$和$H > 0$，由@thm:gcv-local-shape可知，图形在原点附近位于其切平面$z = 0$的向上法线一侧，高于该切平面。
2. 梯度$(\cos x\sin y, \ \sin x\cos y)$在这两点处都是$\mathbf{0}$。在$(\pi/2, \pi/2)$处，Hessian矩阵为$-I$，所以$K = 1$，图形在那里有一个顶点。在$(0, 0)$处，Hessian矩阵的两行是$(0, 1)$和$(1, 0)$，所以$K = -1$，图形在那里有一个鞍点。
:::

::: answer chk:gcv-revolution
1. 帽子的曲率是$\varphi(v) = \cos v$，对于$v_0 \le v \le \pi/2$。通过@eq:gcv-revolution-total可知其总曲率为$-2\pi\big(-\sin(\pi/2) + \sin v_0\big) = 2\pi(1 - \sin v_0)$。这是它在@ex:ffm-cap中的面积，因为$K = 1$。
2. 函数$x \mapsto 0.5x/(1.2 + 0.5x)$递增，因此$K$在$\sin s = 1$处最大，位于$s = \pi/2$，即隆起部分最宽的圆圈上。那里$K = 0.5/1.7 \approx 0.294$。
:::

::: answer chk:gcv-area-ratio
1. 半径为$2$的球面具有$K = 1/4$。由@thm:gcv-area-ratio和@lem:gcv-normal-cross可知，高斯像的面积为$\iint K\,dA = 0.1/4 = 0.025$。
2. 由@prop:gcv-torus-total的证明可知，总曲率是$\int_0^{2\pi}\!\int_0^{\pi/2}\cos v\,dv\,du = 2\pi$。在$\mathbf{x}(u, v)$处的外法向量是$(\cos v\cos u, \ \cos v\sin u, \ \sin v)$。对于$0 \le v \le \pi/2$，这些点填满上半部分的$S^2$一次，其面积为$2\pi$。
:::

::: answer chk:gcv-compact
1. 最远的点是$(\pm a, 0, 0)$，与$r = a$，而@thm:gcv-compact-elliptic得到$K \ge 1/a^2$。该公式给出$K = a^2/(b^2c^2)$，且$a^2/(b^2c^2) \ge 1/a^2$因为$a^4 > b^2c^2$。
2. 最远的点是外赤道上的点$v = 0$，具有$r = A + R$。那里@eq:gcv-torus给出$K = 1/(R(A + R))$，这大于$1/(A + R)^2$，因为$R < A + R$。
:::

::: answer chk:gcv-parallel
1. 圆柱具有$k_1 = -1/r$和$k_2 = 0$，所以$K = 0$和$H = -1/(2r)$。由@eq:gcv-parallel，$K^t = 0$和$H^t = H/(1 - 2Ht) = -1/(2(r + t))$适用于$t > -r$。平行曲面是同一轴线上半径为$r + t$的圆柱。
2. 由$\iint H\,dA = -4\pi r$和$\iint K\,dA = 4\pi$，@eq:gcv-steiner-volume得$V(t) = 4\pi r^2t + 4\pi rt^2 + \frac{4\pi}{3}t^3 = \frac{4\pi}{3}\big((r + t)^3 - r^3\big)$。这是对所有$t > 0$的壳体体积，因为球面的法线不会在其外部相交。
:::

::: answer chk:gcv-discrete
1. 四个等边三角形在每个顶点相遇，所以$D_i = 2\pi - 4\pi/3 = 2\pi/3$。六个顶点的总和是$4\pi$。
2. 六个中心角都是 $\pi/3$，所以 $D_i = 0$。所有三角形的角都是 $\pi/3$，因此每条边的权重是 $\frac12(\cot\frac\pi3 + \cot\frac\pi3) = 1/\sqrt3$。然后 $\mathbf{L}_i = \frac{1}{\sqrt3}\sum_j(\mathbf{x}_j - \mathbf{x}_i)$，而这等于 $\mathbf{0}$，因为正六边形六个外顶点的中心$\mathbf{x}_i$是它们的平均值。
:::

## 练习题

::: solution exr:gcv-ellipsoid-vertices
1. 用$s = x^2/a^2 + y^2/b^2$写出$h = c\sqrt{1 - s}$。在原点$h_x = h_y = 0$、$h_{xx} = -c/a^2$、$h_{yy} = -c/b^2$和$h_{xy} = 0$处。
2. 法向量朝上的是外法向量在$(0, 0, c)$处。由@prop:gcv-graph、$K = c^2/(a^2b^2)$和$H = -\frac{c}{2}\big(\frac{1}{a^2} + \frac{1}{b^2}\big)$可知。反射$z \mapsto -z$将椭球映射到自身，并将外法向量映射为外法向量，因此$(0, 0, -c)$具有相同的值。由相同论证，但坐标轴互换，可知$(\pm a, 0, 0)$具有$K = a^2/(b^2c^2)$和$H = -\frac{a}{2}\big(\frac{1}{b^2} + \frac{1}{c^2}\big)$，而$(0, \pm b, 0)$具有$K = b^2/(a^2c^2)$和$H = -\frac{b}{2}\big(\frac{1}{a^2} + \frac{1}{c^2}\big)$。
:::

::: solution exr:gcv-hyperbolic-paraboloid
1. 这里 $h_x = y$、$h_y = x$、$h_{xx} = h_{yy} = 0$ 和 $h_{xy} = 1$，以及 $w^2 = 1 + x^2 + y^2$。由 @eq:gcv-graph、$K = -1/w^4$ 和 $H = -2xy/(2w^3) = -xy/w^3$ 得。
2. $\lvert K \rvert = 1/(1 + x^2 + y^2)^2$ 在原点处最大，其值为 $1$；当 $x^2 + y^2 \to \infty$ 时，它趋于 $0$。远离原点处，曲面接近其渐近线。
:::

::: solution exr:gcv-cylinder-mean
1. $\mathbf{x}_u = (-r\sin u, r\cos u, 0)$ 和 $\mathbf{x}_v = (0, 0, 1)$，所以 $E = r^2$、$F = 0$、$G = 1$，且图表的单位法向量 $(\cos u, \sin u, 0)$ 指向外侧。$\mathbf{x}_{uu} = (-r\cos u, -r\sin u, 0)$ 和 $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$ 得 $e = -r$、$f = g = 0$。由 @eq:gcv-formulas，得 $K = 0$ 和 $H = -r/(2r^2) = -1/(2r)$。
2. 设 $D = \sqrt{a^2\sin^2 u + b^2\cos^2 u}$。则 $\mathbf{x}_u \times \mathbf{x}_v = (b\cos u, a\sin u, 0)$ 的长度为 $D$，且 $E = D^2$、$F = 0$、$G = 1$，以及 $e = \langle (-a\cos u, -b\sin u, 0), \mathbf{N} \rangle = -ab/D$、$f = g = 0$。所以 $K = 0$ 和 $H = e/(2E) = -ab/(2D^3)$。椭圆 $(a\cos u, b\sin u)$ 的曲率是 $ab/D^3$，所以 $H$ 是横截面曲率的一半，如同圆的情形。
:::

::: solution exr:gcv-catenoid-helicoid
1. $\mathbf{x}_u \times \mathbf{x}_v = \cosh v\,(\cos u, \sin u, -\sinh v)$，所以$\mathbf{N} = (\cos u, \sin u, -\sinh v)/\cosh v$。由$\mathbf{x}_{uu} = (-\cosh v\cos u, -\cosh v\sin u, 0)$、$\mathbf{x}_{uv} = (-\sinh v\sin u, \sinh v\cos u, 0)$和$\mathbf{x}_{vv} = (\cosh v\cos u, \cosh v\sin u, 0)$可得$e = -1$、$f = 0$、$g = 1$。由$E = G = \cosh^2 v$和$F = 0$，@eq:gcv-formulas得出$K = -1/\cosh^4 v$和$H = (-\cosh^2 v + \cosh^2 v)/(2\cosh^4 v) = 0$。
2. $\mathbf{y}_u = (-w\sin u, w\cos u, 1)$和$\mathbf{y}_w = (\cos u, \sin u, 0)$得出$E = 1 + w^2$、$F = 0$、$G = 1$和$\mathbf{y}_u \times \mathbf{y}_w = (-\sin u, \cos u, -w)$。然后得到$e = 0$、$f = 1/\sqrt{1 + w^2}$和$g = 0$。因此得到$K = -f^2/(EG) = -1/(1 + w^2)^2$和$H = (eG - 2fF + gE)/(2EG) = 0$。
3. 在 $w = \sinh v$ 处，$1 + w^2 = \cosh^2 v$，所以螺旋面在 $\mathbf{y}(u, \sinh v)$ 处有 $K = -1/\cosh^4 v$，其值等于悬链面在 $\mathbf{x}(u, v)$ 处的值。由 @prop:ffm-helicoid-catenoid，这两个曲面局部等距，但悬链面是旋转面，螺旋面是直纹面。第7章证明局部等距保持 $K$ 不变。
:::

::: solution exr:gcv-level-set
1. 在 $S$ 上靠近 $\mathbf{p}$ 处，$F(x, y, h(x, y)) = c$。$x$ 方向的导数是 $F_x + F_zh_x = 0$，且在 $\mathbf{p}$ 处 $F_x = 0$，所以 $h_x = 0$；同理 $h_y = 0$。对 $x$ 的二阶导数是 $F_{xx} + 2F_{xz}h_x + F_{zz}h_x^2 + F_zh_{xx} = 0$，所以在 $\mathbf{p}$ 处 $h_{xx} = -F_{xx}/F_z$。混合导数与 $y$ 方向的导数相同。
2. 由临界点处的 @prop:gcv-graph 得 $K = h_{xx}h_{yy} - h_{xy}^2 = (F_{xx}F_{yy} - F_{xy}^2)/F_z^2$。公式右边是 $F_z^2$ 乘以伴随矩阵的 $(3, 3)$ 项，该项等于 $F_{xx}F_{yy} - F_{xy}^2$，再除以 $F_z^4$。所以两者相等。对旋转 $Q$，令 $G(\mathbf{y}) = F(Q\mathbf{y})$。则 $\nabla G = Q^{\mathsf T}\nabla F$ 和 $D^2G = Q^{\mathsf T}(D^2F)Q$，且由 $\operatorname{adj}Q = Q^{-1} = Q^{\mathsf T}$ 得 $\operatorname{adj}(Q^{\mathsf T}D^2F\,Q) = Q^{\mathsf T}(\operatorname{adj}D^2F)\,Q$。所以分子与 $\lVert \nabla F \rVert$ 不变，而 $K$ 是 $S$ 的一个性质。因此该公式在所有坐标轴下都成立。
3. $\nabla F = 2(x/a^2, y/b^2, z/c^2)$ 和 $D^2F = \operatorname{diag}(2/a^2, 2/b^2, 2/c^2)$，其伴随矩阵为 $4\operatorname{diag}(1/(b^2c^2), 1/(a^2c^2), 1/(a^2b^2))$。分子是 $\frac{16}{a^2b^2c^2}\big(\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2}\big) = \frac{16}{a^2b^2c^2}$ 在 $S$ 上的值，分母是 $16\big(x^2/a^4 + y^2/b^4 + z^2/c^4\big)^2$。
:::

::: solution exr:gcv-torus-regions
1. $K = c/(R(A + Rc))$与$c = \cos v$，以及$\frac{d}{dc}\frac{c}{A + Rc} = \frac{A}{(A + Rc)^2} > 0$。所以$K$在$v = 0$，即外赤道，达到最大值$K = 1/(R(A + R))$，在$v = \pi$，即内赤道，达到最小值$K = -1/(R(A - R))$。
2. 由 @eq:gcv-torus 得，当 $\cos v = -A/(2R)$ 时 $H = 0$。这有解当且仅当 $A/(2R) \le 1$。此时这些点是内侧半上的两个圆 $v = \pm\arccos(-A/(2R))$；当 $A = 2R$ 时，它们合为一个圆，即内赤道。
3. $\int_0^{2\pi}\!\int_0^{\pi/2}\cos v\,dv\,du = 2\pi$，由 @prop:gcv-torus-total 的证明可得。
:::

::: solution exr:gcv-revolution-flat
1. $K = 0$ 表示 $\varphi'' = 0$，所以 $\varphi(v) = \alpha v + \beta$ 与 $\lvert\alpha\rvert \le 1$，且 $\psi' = \pm\sqrt{1 - \alpha^2}$ 为常数。若 $\alpha = 0$，则 $\varphi$ 为常数，曲面是圆柱面。若 $\lvert\alpha\rvert = 1$，则 $\psi$ 为常数，曲面是平面 $z = \psi$ 的一部分。否则，轮廓是 $(0, \pi/2)$ 内一条与轴成角的线段，曲面是圆锥的一部分。
2. 当 $\varphi'' = \psi'' = 0$ 时，@eq:gcv-revolution 给出 $H = -\psi'/(2\varphi)$，且在圆锥上有 $\psi' \ne 0$。
3. 两端都有 $\varphi' = \alpha$，所以 $-2\pi(\alpha - \alpha) = 0$。
:::

::: solution exr:gcv-polyhedron-corners
1. 立方体的一个顶点处有三个正方形，所以 $D = 2\pi - 3\pi/2 = \pi/2$。四面体的一个顶点处有三个等边三角形，所以 $D = 2\pi - \pi = \pi$。
2. 棱柱的每个顶点处有一个三角形和两个正方形，所以 $D = 2\pi - \pi/3 - \pi = 2\pi/3$。
3. $8 \cdot \pi/2 = 4 \cdot \pi = 6 \cdot 2\pi/3 = 4\pi$。第10章证明，对每个凸多面体，这个和都是 $4\pi$。
:::

::: solution exr:gcv-area-ratio-proof
1. 设 @eq:gmap-matrix 的矩阵 $M^{-1}B$ 的列为 $(a, c)$ 和 $(b, d)$，所以 $W\mathbf{x}_u = a\mathbf{x}_u + c\mathbf{x}_v$ 和 $W\mathbf{x}_v = b\mathbf{x}_u + d\mathbf{x}_v$。于是 $\mathbf{N}_u \times \mathbf{N}_v = (a\mathbf{x}_u + c\mathbf{x}_v) \times (b\mathbf{x}_u + d\mathbf{x}_v) = (ad - bc)\,\mathbf{x}_u \times \mathbf{x}_v$，且 $ad - bc = \det W = K$。
2. $S^2$ 在 $\mathbf{N}$ 处的单位法向量是 $\mathbf{N}$。因此由第1部分可知，当 $\mathbf{N}$ 在 $R_n$ 上是一对一的时，$\mathbf{N}(R_n)$ 的有向面积是 $\iint_{Q_n} \langle \mathbf{N}_u \times \mathbf{N}_v, \mathbf{N} \rangle\,du\,dv = \iint_{Q_n} K\sqrt{EG - F^2}\,du\,dv$。$\iint_{Q_n}\sqrt{EG - F^2}\,du\,dv$ 的比值介于 $K$ 在 $R_n$ 上的最小值与最大值之间，且由连续性两者都趋于 $K(\mathbf{p})$。
3. $\lVert \mathbf{N}_u \times \mathbf{N}_v \rVert = \lvert K \rvert\sqrt{EG - F^2}$，所以该比值介于 $0$ 与 $\lvert K \rvert$ 在 $R_n$ 上的最大值之间，而后者趋于 $\lvert K(\mathbf{p}) \rvert = 0$。积分至少是 $\mathbf{N}(R_n)$ 的面积，所以这个面积除以 $A(R_n)$ 趋于 $0$。
:::

::: solution exr:gcv-local-shape-proof
1. $f_u = \langle \mathbf{x}_u, \mathbf{N}(\mathbf{p}) \rangle$ 和 $f_v = \langle \mathbf{x}_v, \mathbf{N}(\mathbf{p}) \rangle$ 在 $(u_0, v_0)$ 处为 $0$。二阶导数为 $\langle \mathbf{x}_{uu}, \mathbf{N}(\mathbf{p}) \rangle$，依此类推，在 $(u_0, v_0)$ 处分别为 $e$、$f$ 和 $g$。
2. $\det B = \det M \det(M^{-1}B) = (EG - F^2)\,K(\mathbf{p})$。若 $K(\mathbf{p}) > 0$，则 $eg > f^2 \ge 0$，所以 $B$ 是定的：当 $e > 0$ 时正定，当 $e < 0$ 时负定。矩阵 $M^{-1}B$ 的特征值就是 $M^{-1/2}BM^{-1/2}$ 的特征值，后者与 $B$ 同号定。因此 $2H = k_1 + k_2$ 的符号与 $e$ 相同。
3. 若 $K(\mathbf{p}) > 0$ 且 $H(\mathbf{p}) > 0$，则由 @thm:second-derivative-test-rn，$f$ 有严格局部极小值。所以在 $(u_0, v_0)$ 附近，除 $(u_0, v_0)$ 外处处 $f > 0$，且这些点位于 $P$ 上 $\mathbf{N}(\mathbf{p})$ 所指的一侧。该图表把 $(u_0, v_0)$ 的一个邻域映到 $S$ 中 $\mathbf{p}$ 的一个邻域上。情形 $H(\mathbf{p}) < 0$ 同理，只是取极大值。若 $K(\mathbf{p}) < 0$，则 $\det B < 0$，所以 $(u_0, v_0)$ 是 $f$ 的鞍点，且 $f$ 在其附近取正、负两种符号。
:::

::: solution exr:gcv-total-at-least
1. 在$\mathbf{p}$点处，$\mathbf{N}$的微分是$-W_{\mathbf{p}}$，其行列式为$K(\mathbf{p}) \ne 0$。根据坐标图中的反函数定理，@thm:rsf-inverse-function，$\mathbf{N}$在$\mathbf{p}$附近是微分同胚。
2. 由第1部分可知，$\mathbf{N}(S)$ 中每一点在 $\mathbf{N}(S)$ 中都有一个邻域，所以 $\mathbf{N}(S)$ 是开集。它是紧集的连续像，所以是紧的、闭的。由于 $S^2$ 连通而 $\mathbf{N}(S)$ 非空，故 $\mathbf{N}(S) = S^2$。
3. 每一点都有一个邻域，$\mathbf{N}$ 在其上是一对一的；由紧致性，有限多个这样的邻域覆盖 $S$。沿曲线将 $S$ 剪成若干块 $R_1, \ldots, R_m$，每块都落在其中一个邻域内。由 @thm:change-of-variables 和 @exr:gcv-area-ratio-proof 的第1部分，$\iint_{R_k} K\,dA$ 是 $\mathbf{N}(R_k)$ 的面积。各集合 $\mathbf{N}(R_k)$ 覆盖 $S^2$，所以它们面积的和至少为 $4\pi$。
4. 由 @prop:gcv-graph 得 $K = 4/(1 + 4x^2 + 4y^2)^2 > 0$。法向量 $(-2x, -2y, 1)/w$ 确定了 $(x, y)$，所以 $\mathbf{N}$ 是一对一的，其像为 $S^2$ 的开上半部分。所以总曲率是 $2\pi$。这里第2部分不成立：抛物面不是紧的，其高斯像不是闭的。
:::

::: solution exr:gcv-steiner-polyhedron
1. $P_t$中位于$P$之外的每一点$\mathbf{q}$在$P$中都有唯一最近点$\mathbf{q}'$，因为$P$是凸集。若$\mathbf{q}'$位于某个面内部，则$\mathbf{q}$位于该面上方的棱柱内。若$\mathbf{q}'$位于某条棱内部，则$\mathbf{q} - \mathbf{q}'$垂直于该棱，并位于两个面的法向量之间，因此$\mathbf{q}$位于楔形内。若$\mathbf{q}'$是顶点，则$\mathbf{q}$位于以该顶点为球心、半径为$t$的球内，且位于方向锥内，这些方向与该顶点出发的所有棱所成的角为钝角或直角。
2. $e$ 处两个面的法向量成角 $\pi - \beta_e$。楔形是半径为 $t$、长为 $\ell_e$ 的圆柱位于这两个法向量之间的部分，体积为 $\frac{\pi - \beta_e}{2\pi}\,\pi t^2\ell_e$。
3. 除去一个体积为$0$的集合，每个方向$\mathbf{d}$都恰好落在一个角的第1部分锥体内。在所有角中，这个角上的函数$\langle \mathbf{x}, \mathbf{d} \rangle$在$P$上取最大值。因此，把这些角块移到同一个中心后，它们恰好填满一个半径为$t$、体积为$\frac{4\pi}{3}t^3$的球。三个部分$P$、棱柱、楔形块和角块的体积之和，就是该公式。
4. 单位立方体有$V = 1$、$A = 6$，以及十二条长度为$1$的边，且$\beta_e = \pi/2$。因此$\operatorname{vol}(P_t) = 1 + 6t + 3\pi t^2 + \frac{4\pi}{3}t^3$。在@eq:gcv-steiner-volume中，$t^2$的系数$-\iint H\,dA$变为$\frac12\sum_e\ell_e(\pi - \beta_e)$：多面体的平均曲率存在于其棱上。总曲率$4\pi$存在于其顶点处，每个顶点对应单位球面上的一块区域，其面积为$D_i$。
:::

::: solution exr:gcv-gauss1827
1. 由$t = h_x$、$u = h_y$、$T = h_{xx}$、$U = h_{xy}$、$V = h_{yy}$、@eq:gcv-graph可得$K = (TV - U^2)/(1 + t^2 + u^2)^2$，这是高斯的$k$。
2. 类似的位置意味着$\mathbf{N}$保持小图形的方向，而相反的位置使其反转。由@lem:gcv-normal-cross，$\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$，所以方向在$K > 0$处被保持，在$K < 0$处被反转。若将$\mathbf{N}$替换为$-\mathbf{N}$，则图形（像）变为其对跖图形，且$(-\mathbf{N})_u \times (-\mathbf{N})_v = \mathbf{N}_u \times \mathbf{N}_v$。像的方向与曲面的方向同时改变，因此符号相同。
3. 在原点$t = u = U = 0$。由$xz$平面截得的曲线为$z = \frac12 Tx^2 + \cdots$，其在$x = 0$处的曲率是$T$，半径为$1/T$；由$yz$平面得到$V$和$1/V$。由于在原点处$U = 0$且$M = I$，$B = \operatorname{diag}(T, V)$是$W$的矩阵，因此$T$和$V$是主曲率，且$k = TV$。
:::

::: solution exr:gcv-steiner1840
1. 以$k_i = -1/r_i$、$(1 + h/r)(1 + h/r_1) = (1 - hk_1)(1 - hk_2) = 1 - 2Hh + Kh^2$，在距离$h$处的@eq:gcv-parallel-area因子。
2. 立方体有十二条边，每条边长为$1$，外角为$\pi/2$，因此$k = 6\pi$。它的八个顶点具有极立体角$4\pi/8 = \pi/2$，所以$e = 4\pi$，且$B = 6 + 6\pi h + 4\pi h^2$。这是$1 + 6h + 3\pi h^2 + \frac{4\pi}{3}h^3$的导数，即@exr:gcv-steiner-polyhedron的体积。
3. $H = 0$由@eq:gcv-steiner-area给出$A(S^h) = A(S) + h^2\iint K\,dA$，而此时平行曲面是正则的。由于$K = -k_1^2 \le 0$，$A(S^h) \le A(S)$，所以$S$在其平行曲面中面积最大。该公式关于$h$是偶函数，因此在$h$和$-h$处的面积相等。
:::

::: solution exr:gcv-meyer2003
1. 设$O$为外接圆的圆心，由于没有钝角，它在三角形内部。点$P$的 Voronoi 胞腔是以$P$、边$PQ$的中点、$O$和边$PR$的中点为顶点的四边形。角$POQ$等于$2\angle R$，所以点$O$到点$PQ$的距离为$\frac12\lVert PQ \rVert\cot\angle R$，三角形（$P$、该中点、$O$）的面积为$\frac18\lVert PQ \rVert^2\cot\angle R$。三个顶点的胞腔铺满这个三角形，其面积之和为$\frac14(a^2\cot\alpha + b^2\cot\beta + c^2\cot\gamma)$。由余弦定理，$\cot\alpha = (b^2 + c^2 - a^2)/(4\,\mathrm{area})$，再由海伦公式$16\,\mathrm{area}^2 = 2(a^2b^2 + b^2c^2 + c^2a^2) - a^4 - b^4 - c^4$可得该恒等式。
2. 对于边$s$和$\cot\frac\pi3 = 1/\sqrt3$，该胞腔的面积为$\frac18 \cdot 2s^2/\sqrt3 = s^2/(4\sqrt3)$。这个三角形的面积为$\sqrt3 s^2/4 = 3s^2/(4\sqrt3)$。
3. 五个三角形相交于一个顶点，所以$D_i = 2\pi - 5\pi/3 = \pi/3 \approx 1.0472$。边长为$4/\sqrt{10 + 2\sqrt5} \approx 1.05146$，因此一个面的面积是$0.47873$，且$A_i = 5 \cdot 0.47873/3 \approx 0.79788$。于是$D_i/A_i \approx 1.3125$，约比$K = 1$大$31\%$，因为$20$个平面（上的）面比球面面积小。总和是$12 \cdot \pi/3 = 4\pi$，与球面完全相同。
:::

::: solution exr:gcv-torus-mesh-compute
1. @sec:gcv-discrete的表格再次出现，当$n$加倍时，误差约减小到原来的$4$分之一。在每一块网格中，$K$的最大误差出现在内赤道$v = \pi$，那里$\lvert K \rvert$最大。
2. 有四个三角形的顶点在$n = 32$、$64$和$128$时误差最大，为$0.521$。有八个三角形的顶点的误差为$0.28$、$0.265$和$0.262$。两者都不趋于$0$。
3. 最大的误差是$0.0171$、$0.00441$和$0.00111$，与规则网格相同。和$D_i + D_j$及$A_i + A_j$是小区域总曲率和面积的一部分。交替网格将区域的曲率过多地分配给一种顶点类型，而对另一种则分配过少，但不会丢失任何部分。因此，离散曲率在平均意义上是正确的，但在个别顶点上是错误的，而整个环面的总曲率始终为$0$，无论使用何种网格。
:::

::: solution exr:gcv-lean
展开行列式$2 \times 2$，其元素为$1 - ta$、$-tb$、$-tc$、$1 - td$，并与$1 - t(a + d) + t^2(ad - bc)$比较。第二部分中，$(H + s)(H - s) = H^2 - s^2$和$s^2 = H^2 - K$由`Real.sq_sqrt`得出，因为$H^2 - K \ge 0$。

```lean
example (a b c d t H K : ℝ) (hK : K ≤ H ^ 2) :
    Matrix.det (1 - t • !![a, b; c, d])
        = 1 - t * Matrix.trace !![a, b; c, d] + t ^ 2 * Matrix.det !![a, b; c, d] ∧
      (H + Real.sqrt (H ^ 2 - K)) * (H - Real.sqrt (H ^ 2 - K)) = K := by
  constructor
  · rw [Matrix.det_fin_two, Matrix.trace_fin_two, Matrix.det_fin_two_of]
    simp
    ring
  · have h := Real.sq_sqrt (sub_nonneg.mpr hK)
    linear_combination (-1 : ℝ) * h
```
:::
