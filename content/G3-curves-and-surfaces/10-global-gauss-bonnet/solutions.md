---
title: 答案与解法
---

## 自我检测

::: answer chk:ggb-triangulations
1. 两者都是。圆盘是紧致的，它在平面中的边界是单位圆，是一条没有顶点的简单闭曲线。正方形是紧致的，它的边界是一条简单闭曲线，有四条光滑边和四个顶点，每个顶点的外角为$\frac{\pi}{2}$。
2. 对每种符号的选择，顶点为$\pm\mathbf{e}_1$、$\pm\mathbf{e}_2$、$\pm\mathbf{e}_3$的面都映到$S^2$在一个卦限中的部分，例如$x, y, z \ge 0$。它的边是大圆的四分之一，每个角为$\frac{\pi}{2}$，面积为$\frac{4\pi}{8} = \frac{\pi}{2}$。
3. 当$m = 2$时，一行矩形中的两个下边是不同的边，但它们连接相同的两个顶点。包含这些边的两个三角形在两个顶点处相交，@exr:ggb-torus-grid表明此时条件2不成立。
:::

::: answer chk:ggb-euler-characteristic
1. $V = 5$、$E = 8$和$F = 5$，所以$V - E + F = 2$。
2. 每个$4$三角形都得到一个顶点和三条边，并变成三个三角形。所以$V = 4 + 4 = 8$、$E = 6 + 12 = 18$和$F = 12$，$V - E + F = 2$再次成立。
3. 每个面有 $3$ 条边，每条边位于 $2$ 个面，因此计算面-边对得到 $3F = 2E$。将 $F = \frac{2E}{3}$ 代入 $V - E + F = 2$：则 $V - \frac{E}{3} = 2$，所以 $E = 3V - 6$ 和 $F = 2V - 4$。
:::

::: answer chk:ggb-theorem
1. 顶点是北极和赤道上的四个点，所以$V = 5$。边是四条四分之一子午线和四段赤道弧，所以$E = 8$，且$F = 4$。所以$\chi = 1$。面积是$2\pi$，赤道是测地线，并且它没有角，所以@eq:ggb-gauss-bonnet-region的左边是$0 + 2\pi + 0 = 2\pi = 2\pi\chi$。
2. $V - E + F = 0$，所以 $\iint_S K\,dA = 0$。
3. @eq:ggb-gauss-bonnet-region左边的三项都是$0$，所以$\chi(\mathcal{T}) = 0$。例如，一个圆柱面上两条平行圆之间的带。
:::

::: answer chk:ggb-consequences
1. $2\pi\chi(S) = 4\pi$，所以 $\chi(S) = 2$。
2. 在单位球面上$K = 1$，所以该定理给出$-\pi + A = 2\pi \cdot 0$，面积$A$是$\pi$。
3. 当$\chi(S) = 2$时，总曲率是$4\pi > 0$，而总曲率为正并不需要$K$取负值。论证用到：若总曲率$\le 0$，且某点满足$K > 0$，则必有一点满足$K < 0$。球面处处有$K > 0$。
:::

::: answer chk:ggb-genus
1. $2\pi\chi = -12\pi$，所以 $\chi = -6 = 2 - 2g$ 和 $g = 4$。
2. 球面是区域$P_3$与三个圆盖的并集。它们在三个光滑的边界圆上相接，每个圆盖都是满足$\chi = 1$的简单区域。所以@lem:ggb-gluing给出$2 = \chi(P_3) + 3$，以及$\chi(P_3) = -1$。
3. 该命题假设$K > 0$处处成立。环面存在满足$K < 0$的点，由@prop:ggb-torus-total可知，它不与球面微分同胚。
:::

::: answer chk:ggb-poincare-hopf
1. 沿$(\cos t, \sin t)$，场$(y, x)$是$(\sin t, \cos t) = \big( \cos(\frac{\pi}{2} - t), \sin(\frac{\pi}{2} - t) \big)$。它的角$\frac{\pi}{2} - t$减少了$2\pi$，所以指标是$-1$。场$(-y, -x)$的角是$\frac{3\pi}{2} - t$，指标也是$-1$。
2. 指标之和是$\chi = 2 - 2 \cdot 2 = -2$，所以有两个零点。
3. 该证明表明，没有零点的场满足$\chi(S) = 0$。环面满足$\chi = 0$，所以没有矛盾，@ex:ggb-torus-field给出了一个没有零点的环面场。
:::

::: answer chk:ggb-discrete
1. 在八面体的一个顶点处，四个角$\frac{\pi}{3}$相交，所以角亏是$2\pi - \frac{4\pi}{3} = \frac{2\pi}{3}$，$6 \cdot \frac{2\pi}{3} = 4\pi$。在十二面体的一个顶点处，三个角$\frac{3\pi}{5}$相交，所以角亏是$2\pi - \frac{9\pi}{5} = \frac{\pi}{5}$，$20 \cdot \frac{\pi}{5} = 4\pi$。
2. 每个角亏都是$2\pi - 6 \cdot \frac{\pi}{3} = 0$，所以$2\pi\chi = 0$和$\chi = 0$。
3. 这个立体是方体$[0, 3] \times [0, 2g + 1] \times [0, 1]$去掉$g$个单位柱体，厚度为$1$。所以方体中每个整数格点都在顶面或底面上，是该面上一个单位正方形的顶点。这个方体共有$4 \cdot (2g + 2) \cdot 2 = 16(g + 1)$个这样的点。
:::

## 练习题

::: solution exr:ggb-polyhedra-chi
1. 立方体有 $V = 8$、$E = 12$、$F = 6$，因此 $V - E + F = 2$。
2. 正八面体有 $V = 6$，$E = 12$，$F = 8$，因此 $V - E + F = 2$。
3. 三棱柱有$V = 6$，$E = 9$，$F = 5$。n$n$棱柱有$2n$个顶点，顶面有$n$条边，底面有$n$条，侧面竖边有$n$条，再加上顶面和底面，共有$n$个面。所以$V - E + F = 2n - 3n + (n + 2) = 2$。

对角线增加了$6$条边，每条对角线将一个面分成两个面，因此$V = 8$、$E = 18$、$F = 12$和$V - E + F = 2$再次成立。
:::

::: solution exr:ggb-ellipsoid
1. 线性映射$(x, y, z) \mapsto (x/a, y/b, z/c)$是$\mathbb{R}^3$上的微分同胚，将$S$映射到单位球面上。因此$\chi(S) = 2$由@thm:ggb-chi-invariant得出，而@thm:ggb-gauss-bonnet给出$\iint_S K\,dA = 4\pi$。
2. $S$ 在 $(x, y, z)$ 处的法向量平行于梯度 $(2x/a^2, 2y/b^2, 2z/c^2)$。在 $z = 0$ 上，它的第三个分量是 $0$，所以 $\mathbf{N}$ 落在平面 $z = 0$ 内。设 $\boldsymbol{\gamma}$ 具有单位速度。那么 $\boldsymbol{\gamma}'$ 和 $\boldsymbol{\gamma}''$ 都在这个平面内，并且 $\boldsymbol{\gamma}'' \perp \boldsymbol{\gamma}'$。在平面内，垂直于 $\boldsymbol{\gamma}'$ 的向量构成一条直线，而 $\mathbf{N}$ 在这条直线上。所以 $\boldsymbol{\gamma}''$ 平行于 $\mathbf{N}$，它的切向部分是 $\mathbf{0}$，并且 $\boldsymbol{\gamma}$ 是一条测地线（@def:geo-geodesic）。
3. 反射$z \mapsto -z$将$S$映射到自身，并且是等距变换，因此它保持$K$和面积。它交换两个半部分，所以每部分都有$\frac{4\pi}{2} = 2\pi$。同样地，三个坐标平面的反射将八个卦限部分相互映射，因此每个部分都有$\frac{4\pi}{8} = \frac{\pi}{2}$。

高斯-博内公式给出相同的值。半区域是一个简单区域，只有一条边界曲线，没有顶点，所以$\iint K\,dA = 2\pi$。卦限部分是一个三角形，根据第2项，它的边都是测地线。在$(a, 0, 0)$处，切平面是$x = a$，两条边的切线分别是$\mathbf{e}_2$和$\mathbf{e}_3$，因此该角为$\frac{\pi}{2}$。另外两个顶点处同样成立。所以$\iint K\,dA = 2\pi - 3 \cdot \frac{\pi}{2} = \frac{\pi}{2}$。
:::

::: solution exr:ggb-saddle-index
1. 沿$\boldsymbol{\beta}(t) = (\cos t, \sin t)$，向量场是$(\cos t, -\sin t) = (\cos(-t), \sin(-t))$。角度$-t$减少了$2\pi$，所以指标是$-1$。
2. $x^2 - y^2$的梯度是$(2x, -2y) = 2(x, -y)$。正因子不改变角度，因此根据第1项，指数是$-1$。$xy$的梯度是$(y, x)$。沿$\boldsymbol{\beta}$方向时，其值为$(\sin t, \cos t)$，角度为$\frac{\pi}{2} - t$，因此指数是$-1$。
3. $x^2 + y^2$的梯度是$2(x, y)$，角度为$t$，所以指标是$1$。$-x^2 - y^2$的梯度是$-2(x, y)$，角度为$t + \pi$，所以指标也是$1$。最大值和最小值具有相同的指标。
:::

::: solution exr:ggb-torus-grid
1. 正方形的格点在环面上给出$mn$个顶点，因为右边的点与左边的点相同，顶部的点与底部的点相同。每个小正方形贡献其下边和左边，因此$E = 2mn$，且$F = mn$。所以$V - E + F = 0$。
2. 对角线增加$mn$条边，并将每个正方形分成两个部分，因此$V = mn$，$E = 3mn$，$F = 2mn$，再有$V - E + F = 0$。
3. 首先，条件2不允许有两条不同的边$e \ne e'$连接相同的两个顶点$\mathbf{p}$和$\mathbf{q}$。假设有两条这样的边。设$T$含有$e$，$T'$含有$e'$。三角形的每两个顶点之间都有一条边，所以$T \ne T'$。集合$T \cap T'$含有$\mathbf{p}$和$\mathbf{q}$，所以根据条件2，它只对每一对端点保留一条边，端点是$\mathbf{p}$和$\mathbf{q}$。这条边在$T$中是$e$，在$T'$中是$e'$，所以$e = e'$，矛盾。

当$m = 2$时，矩形$[0, \pi] \times [v_j, v_{j+1}]$的下边和$[\pi, 2\pi] \times [v_j, v_{j+1}]$的下边都连接$(0, v_j)$和$(\pi, v_j)$的像。它们是不同的边，所以条件2不成立。情形$n = 2$与左边的情况相同。

现在设$m, n \ge 3$。用$i \in \mathbb{Z}_m$给矩形的列编号。第$i$列有竖直线$i$和$i + 1$，由于$m \ge 3$，两个不同的列至多共有一条竖直线。行的情况也一样。因此，两个相交的矩形位于一个由$2 \times 2$个矩形组成的块中，含有$3 \times 3$个格点。由于$m, n \ge 3$，这$9$个格点映到环面上$9$个不同的点，并且坐标图把这个块一一映到它的像上。在平面上，这个块中的三角形满足条件2，所以它们的像也满足。每条边属于两个三角形，分别在边两侧，这就是条件3。
:::

::: solution exr:ggb-genus-two-total
1. 由@prop:ggb-genus-chi，$\chi(S) = 2 - 2 \cdot 2 = -2$，所以$\iint_S K\,dA = -4\pi$。
2. 由@thm:gcv-compact-elliptic，$S$在某个点满足$K > 0$。由于$K$连续，所以在该点附近的一个小圆盘上$K > 0$成立，因此$A > 0$。$K = 0$成立的集合给积分增加不了什么，所以$A + B = -4\pi$，且$B = -4\pi - A$。
3. 由$A \ge 4\pi$得$B \le -4\pi - 4\pi = -8\pi$。对于亏格$g$，$A + B = 4\pi(1 - g)$，所以$B = 4\pi(1 - g) - A \le -4\pi g$。旋转环面有$B = -4\pi$（@exr:ggb-negative-genus），所以对$g = 1$而言，这个界是精确的。
:::

::: solution exr:ggb-hemisphere-geodesic
在单位球面上，$K = 1$，所以$\iint_R K\,dA$是$R$的面积。每个区域都是一个简单区域，因此$\chi = 1$，且其边是大圆弧，所以在这些弧上$\kappa_g = 0$。

1. 面积是 $2\pi$，赤道没有顶点，因此@eq:ggb-gauss-bonnet-region的左边是 $2\pi = 2\pi \cdot 1$。
2. 在每个顶点处，两条边成直角，所以每个外角是$\frac{\pi}{2}$，面积是$2\pi - \frac{3\pi}{2} = \frac{\pi}{2}$。
3. 月牙有两个顶点，即两极，每个顶点的角为$\varphi$，外角为$\pi - \varphi$。所以面积是$2\pi - 2(\pi - \varphi) = 2\varphi$。当$\varphi = \pi$时，这就是半球。
4. 外角分别为$\frac{\pi}{2}$、$\frac{2\pi}{3}$和$\frac{2\pi}{3}$，所以面积是$2\pi - \frac{11\pi}{6} = \frac{\pi}{6}$。这是角度和减去$\pi$，正如@thm:lgb-girard所述。
:::

::: solution exr:ggb-euler-from-descartes
1. 一个凸平面多边形有$k$条边，其内角和为$(k - 2)\pi$。设面$f$有$k_f$条边。每条边属于两个面，因此$\sum_f k_f = 2E$，所有面角的总和为$\sum_f (k_f - 2)\pi = 2\pi E - 2\pi F$。
2. 面角之和也是按顶点相加的各顶点处角之和。所以亏量之和为$\sum_v (2\pi - \text{angles at } v) = 2\pi V - 2\pi(E - F)$。笛卡尔定理说这个和是$4\pi$，所以$V - E + F = 2$。
3. 在立方体的一个顶点处，三个直角相遇，所以亏量是$2\pi - \frac{3\pi}{2} = \frac{\pi}{2}$，且$8 \cdot \frac{\pi}{2} = 4\pi$。在正八面体的一个顶点处，四个角$\frac{\pi}{3}$相遇，所以亏量是$\frac{2\pi}{3}$，且$6 \cdot \frac{2\pi}{3} = 4\pi$。
:::

::: solution exr:ggb-negative-genus
1. 由@prop:ggb-genus-chi，$\iint_S K\,dA = 4\pi(1 - g) \le 0$。由@thm:gcv-compact-elliptic，在某个点有$K > 0$，因而在该点附近的一个小圆盘上也有。如果处处$K \ge 0$，那么积分会是$> 0$。所以在某个点有$K < 0$。
2. 依第1项，其亏格为$0$，且由@thm:ggb-classification可知，该曲面与球面微分同胚。
3. 对于$\mathbf{x}(u, v) = \big( (a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v \big)$，曲率是$K = \dfrac{\cos v}{r(a + r\cos v)}$，且$dA = r(a + r\cos v)\,du\,dv$。由于$a + r\cos v > 0$，$K < 0$恰好发生在$\cos v < 0$处，也就是$\frac{\pi}{2} < v < \frac{3\pi}{2}$，即环面朝向轴的那一半。它的面积是
$$ \int_0^{2\pi} \int_{\pi/2}^{3\pi/2} r(a + r\cos v)\,dv\,du = 2\pi r(\pi a - 2r) . $$
在这个集合上 $K\,dA = \cos v\,du\,dv$，因此 $\iint_{K < 0} K\,dA = 2\pi \cdot (-2) = -4\pi$。
:::

::: solution exr:ggb-refinement
提示：在重心细分中，每条旧边变成$2$条边，每个三角形内部新增$6$条新边，因此$V' = V + E + F$，$E' = 2E + 6F$，$F' = 6F$。在中点细分中，$V' = V + E$，$E' = 2E + 3F$，$F' = 4F$。对于第3项，可在每个三角形中先进行移动1，然后在每条旧边的中点进行移动2或移动3。移动永远不会移除边的某一部分，且在每个三角形内的第一次移动$T$会在$T$内添加一条连接到$T$顶点的边。在该顶点附近，中点细分中没有这样的边。
:::

::: solution exr:ggb-closed-geodesics-sharp
提示：在第1项中，在垂直线段上方的部分是圆柱面的一段，它的平行线是测地线，就像在圆柱面上一样；那里$K = 0$，所以假设$K > 0$不成立。在第2项中，平面$z = 0$和$y = 0$中的椭圆在$(\pm a, 0, 0)$处相交，依此类推。在第3项中，取外赤道$v = 0$和内赤道$v = \pi$，由@exr:ggb-ellipsoid的论证，它们是测地线。证明用到了：一条闭测地线把$S$分成两个简单区域，每个区域都有$\iint K\,dA = 2\pi$；而在环面上，两条赤道都不会把它分成两部分。
:::

::: solution exr:ggb-index-power
提示：在圆$z = \rho e^{it}$上，向量场$z^n$是$\rho^n e^{int}$，角度为$nt$。在单根$a$附近，$f(z) = f'(a)(z - a) + O(\lvert z - a \rvert^2)$，其中$f'(a) \ne 0$，小圆上看到的向量场是$f'(a)(z - a)$，至多相差一个小误差（@prop:li-winding-rules）。在大圆上$f(z) = c z^n (1 + o(1))$。如果$f$没有根，那么由格林定理，就像@lem:ggb-index-region中$K = 0$的情形，每个圆上的绕数都等于小圆上的绕数，即$0$。
:::

::: solution exr:ggb-genus-from-gb
提示：环面是$T_k$沿$k$条光滑圆与$k$个帽状部分粘合而成的，每个帽状部分有$\chi = 1$，所以$0 = \chi(T_k) + k$。微分同胚把三角剖分映射为计数相同的三角剖分，所以第2项中的各部分有$\chi = -1$和$\chi = -2$。逐个粘合它们：$2(-1) + (g - 2)(-2) = 2 - 2g$。然后$\iint K\,dA = 2\pi(2 - 2g)$。
:::

::: solution exr:ggb-bonnet1848
源：@bonnet1848。对于一个简单区域，@eq:lgb-gauss-bonnet变为$\int_C \kappa_g\,ds + \iint_R K\,dA + \sum \theta_l = 2\pi$，每个角贡献其外角。对于一个测地三角形$\kappa_g = 0$和$\theta_l = \pi - \alpha_l$，得到$\alpha_1 + \alpha_2 + \alpha_3 = \pi + \iint_R K\,dA$。对于一个带状区域以及一个紧致曲面，右边变为$2\pi\chi$，即$0$和$2\pi\chi(S)$，如@thm:ggb-gauss-bonnet-region所示。
:::

::: solution exr:ggb-poincare1885
来源：[@poincare1885]。向量场 $(x, y)$ 和 $(-x, -y)$ 分别是结点，对应的角是 $t$ 和 $t + \pi$。向量场 $(x - y, x + y)$ 沿单位圆为 $\sqrt{2}\big( \cos(t + \frac{\pi}{4}), \sin(t + \frac{\pi}{4}) \big)$，是一个指标为 $1$ 的焦点。向量场 $(x, -y)$ 是一个鞍点，它的指标为 $-1$（@exr:ggb-saddle-index）。所以 @thm:ggb-poincare-hopf 和 @prop:ggb-genus-chi 给出 $N + F - C = \chi(S) = 2 - 2p$。在侧放着的环面上，高度有一个最大值、一个最小值和两个在赤道内圈上的鞍点，并且 $2 - 2 = 0$。
:::

::: solution exr:ggb-hopf1927
来源：@hopf1927。这里$\mathbf{w}(\mathbf{x}) \cdot \mathbf{x} = -x_2 x_1 + x_1 x_2 - x_4 x_3 + x_3 x_4 = 0$和$\lvert \mathbf{w}(\mathbf{x}) \rvert = \lvert \mathbf{x} \rvert = 1$，因此$\mathbf{w}$是切向量场且无零点，霍普夫定理给出欧拉示性数$0$。在圆上取$(-x_2, x_1)$。该思想需要成对的坐标，而$S^2$有三个。在奇数维球面$n$上共有$n + 1$个坐标，为偶数，因此相同的场适用，且$1 + (-1)^n = 0$一致。对于偶数维$n$，欧拉示性数为$2 \ne 0$，因此每个切向量场必有零点。
:::

::: solution exr:ggb-rado1925
源：@rado1925。由@exr:ggb-torus-grid的论证可知，两个顶点至多有一条边相连，因此$E \le V(V - 1)/2$。由$3F = 2E$和$V - E + F = \chi$可得$V - \frac{E}{3} = \chi$，所以$E = 3(V - \chi)$。然后$6(V - \chi) \le V(V - 1)$，即$V^2 - 7V + 6\chi \ge 0$。对于球面而言，这是$(V - 3)(V - 4) \ge 0$，而$V = 3$是不可能的，因为$F = 2$个三角形会共享相同的三个顶点，无法满足条件2的要求。所以$V \ge 4$，四面体有$4$个面。对于环面，$V(V - 7) \ge 0$，因此$V \ge 7$，七顶点环面@fig:ggb-seven-vertex有$7$个面。
:::

::: solution exr:ggb-mesh-compute
1. 程序打印@sec:ggb-discrete的表格，包含和$12.566370614359$、$0.000000000000$、$-12.566370614359$与$-25.132741228718$。
2. 当`Slab(2)`的顶点被长度不超过$0.1$的随机向量移动时，某些缺陷的变化最多约为$0.46$。计数$V$、$E$和$F$不变，且其和为$-12.566370614359 = -4\pi$，精确到所有打印数字，因为@thm:ggb-discrete-gauss-bonnet的证明仅依赖于这些计数和三角形的角和。
3. 没有一个三角形，`Slab(0)`有$V = 16$，$E = 42$，$F = 27$，因此$V - E + F = 1$，且缺陷之和为$5\pi$。被移除的三角形的内角之和为$\pi$，它们在三个顶点上不再计入，因此总和从$4\pi$增加了$\pi$。网格已不再闭合，@thm:ggb-discrete-gauss-bonnet不再适用。在边界上的每一个顶点处，正确的量是$\pi$减去这些角度，如@eq:ggb-gauss-bonnet-region所示，其中包含角落处的转向。通过这三个项，总和为$5\pi - 3\pi = 2\pi = 2\pi \cdot 1$。
:::

::: solution exr:ggb-lean
由$3F = 2E$和$V - E + F = 0$得$3V - 3E + 2E = 0$，所以$E = 3V$，而`omega`得出此结果。然后$6V \le V(V - 1)$，所以$V(V - 7) \ge 0$，且由于$V > 0$，因此得到$V \ge 7$。策略`nlinarith`找到了它。

```lean
example (V E F : ℤ) (hV : 0 < V) (hF : 3 * F = 2 * E) (hχ : V - E + F = 0)
    (hK : 2 * E ≤ V * (V - 1)) : E = 3 * V ∧ 7 ≤ V := by
  have hE : E = 3 * V := by omega
  refine ⟨hE, ?_⟩
  subst hE
  nlinarith
```
:::
