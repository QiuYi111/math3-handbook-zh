---
title: 练习
---

::: exercise exr:gcv-ellipsoid-vertices {level=1}
设$S$为具有外法向量的椭球体$x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$。

1. 在$(0, 0, c)$附近，$S$是$h(x, y) = c\sqrt{1 - x^2/a^2 - y^2/b^2}$的图像。求$h$在原点处的海森矩阵。
2. 使用@prop:gcv-graph求出$K$和$H$在$(0, 0, c)$处的值，然后在其余五个顶点处求出。
:::

::: exercise exr:gcv-hyperbolic-paraboloid {level=1}
设$S$为双曲抛物面$z = xy$。

1. 证明$K = -1/(1 + x^2 + y^2)^2$和$H = -xy/(1 + x^2 + y^2)^{3/2}$对于向上的法向量成立。
2. $S$上$\lvert K \rvert$在哪里最大？证明远离原点时$K \to 0$。
:::

::: exercise exr:gcv-cylinder-mean {level=1}
1. 使用参数化$\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$和@thm:gcv-formulas，求半径为$r$的圆柱的$K$和$H$。
2. 椭圆柱面 $\mathbf{x}(u, v) = (a\cos u, b\sin u, v)$具有 $K = 0$。证明 $H = -ab/\big(2(a^2\sin^2 u + b^2\cos^2 u)^{3/2}\big)$，并将 $H$与椭圆的曲率联系起来。
:::

::: exercise exr:gcv-catenoid-helicoid {level=2}
设$\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$为悬链面，$\mathbf{y}(u, w) = (w\cos u, w\sin u, u)$为螺旋面。

1. 证明悬链面具有$K = -1/\cosh^4 v$和$H = 0$。
2. 证明螺旋面具有$K = -1/(1 + w^2)^2$和$H = 0$。
3. 在@ex:ffm-catenoid中，坐标卡$\mathbf{x}(u, v)$和$\mathbf{y}(u, \sinh v)$的系数$E$、$F$、$G$相同。证明在点$\mathbf{x}(u, v)$和$\mathbf{y}(u, \sinh v)$处，$K$相同。第七章对此有说明。
:::

::: exercise exr:gcv-level-set {level=2}
设$S$为光滑函数在$S$上的水平集$F(x, y, z) = c$，且满足$\nabla F \ne \mathbf{0}$，如@thm:rsf-level-set所示。设$\operatorname{adj} D^2F$为函数$F$的Hessian矩阵的伴随矩阵，即其余子式矩阵的转置。

1. 旋转坐标轴，使得$\nabla F(\mathbf{p}) = (0, 0, F_z)$且$F_z > 0$。在$\mathbf{p}$附近，$S$是函数图像$z = h(x, y)$。证明在$\mathbf{p}$处$h_x = h_y = 0$，且在该点处有$h_{xx} = -F_{xx}/F_z$、$h_{xy} = -F_{xy}/F_z$和$h_{yy} = -F_{yy}/F_z$。
2. 推导出
$$ K = \frac{\nabla F^{\mathsf T}\,(\operatorname{adj} D^2F)\,\nabla F}{\lVert \nabla F \rVert^4} , $$
并说明坐标轴旋转时等式两边都不变。高斯在[@gauss1827]第9节中发现了这个公式。
3. 将其应用于椭球面$F = x^2/a^2 + y^2/b^2 + z^2/c^2$，并证明@exr:gmap-ellipsoid-compute中的公式$K = 1/\big(a^2b^2c^2\,(x^2/a^4 + y^2/b^4 + z^2/c^4)^2\big)$。
:::

::: exercise exr:gcv-torus-regions {level=2}
设$T$为半径为@eq:gmap-torus、孔径为$A > R > 0$的环面。

1. 求$K$在$T$上的最大值和最小值，以及它们出现的点。
2. 证明：$T$上存在点使$H = 0$，当且仅当$A \le 2R$；并求出这些点。
3. 证明$T$的区域$0 \le v \le \pi/2$的总曲率为$2\pi$，且对所有$A$和$R$成立。
:::

::: exercise exr:gcv-revolution-flat {level=2}
使用@prop:gcv-revolution。

1. 求所有在每一点处满足$K = 0$的旋转曲面。证明每个这样的曲面都是平面的一部分、圆柱面或圆锥面。
2. 证明圆锥面在所有点处都有$H \ne 0$。
3. 使用@eq:gcv-revolution-total证明圆锥面的每一块$a \le v \le b$的总曲率为$0$。
:::

::: exercise exr:gcv-polyhedron-corners {level=2}
1. 证明立方体的每个顶点角亏为$\pi/2$，正四面体的每个顶点角亏为$\pi$。
2. 三棱柱有两个等边三角形面和三个正方形面。求它的六个顶点的角亏。
3. 在所有三种情况下，求出所有顶点处角亏的总和。
:::

::: exercise exr:gcv-area-ratio-proof {level=3}
本题完成@thm:gcv-area-ratio的证明。

1. 将$\mathbf{N}_u$和$\mathbf{N}_v$用基$\mathbf{x}_u$、$\mathbf{x}_v$表示，其中@thm:gmap-weingarten，并计算$\mathbf{N}_u \times \mathbf{N}_v$。这给出了@lem:gcv-normal-cross的第二个证明。
2. 规定$S^2$上区域的面积为：$\mathbf{N}$保持定向时取$+$，反向时取$-$。证明有向面积之比趋于$K(\mathbf{p})$。
3. 设 $K(\mathbf{p}) = 0$。证明 $\frac{1}{A(R_n)}\iint_{Q_n} \lVert \mathbf{N}_u \times \mathbf{N}_v \rVert\,du\,dv \to 0$。
:::

::: exercise exr:gcv-local-shape-proof {level=3}
本题证明@thm:gcv-local-shape，而不把$S$当作函数图像。设$\mathbf{x}$为坐标卡，满足$\mathbf{x}(u_0, v_0) = \mathbf{p}$，并令$f(u, v) = \langle \mathbf{x}(u, v) - \mathbf{p}, \mathbf{N}(\mathbf{p}) \rangle$，即到切平面的高度。

1. 证明$(u_0, v_0)$是$f$的临界点，且$f$在该点处的Hessian矩阵就是$B$，即@eq:gmap-matrix。
2. 证明 $\det B = K(\mathbf{p})\,(EG - F^2)$，当 $K(\mathbf{p}) > 0$时，$e$的符号与 $H(\mathbf{p})$的符号相同。
3. 由@thm:second-derivative-test-rn推出@thm:gcv-local-shape。
:::

::: exercise exr:gcv-total-at-least {level=3}
设$S$为一个紧致、连通且定向的曲面，其上每一点处均有$K > 0$。

1. 证明高斯映射在每一点处是局部微分同胚。
2. 证明$\mathbf{N}(S)$在$S^2$中是开集也是闭集，并推导出$\mathbf{N}(S) = S^2$。
3. 将$S$切成有限多块，使$\mathbf{N}$在每块上是一对一的。由此推出$\iint_S K\,dA \ge 4\pi$。
4. 证明抛物面$z = x^2 + y^2$在所有点处有$K > 0$，且总曲率为$2\pi$。证明中哪一步对它不成立？
:::

::: exercise exr:gcv-steiner-polyhedron {level=3}
设$P$为一个凸多面体，体积为$V$，表面积为$A$，设$P_t$为距离$P$不超过$t$的所有点的集合。

1. 证明$P_t$是$P$与三类部分的并集：每个面上高为$t$的棱柱、每条棱上的柱面楔块，以及每个顶点上的球面块。
2. 设棱$e$的长度为$\ell_e$，二面角为$\beta_e$。证明在$e$处的楔体体积为$\frac12 \ell_e(\pi - \beta_e)\,t^2$。
3. 证明各顶点处的球面块可以拼成一个完整的球。由此推出
$$ \operatorname{vol}(P_t) = V + At + \frac{t^2}{2}\sum_e \ell_e(\pi - \beta_e) + \frac{4\pi}{3}t^3 . $$
4. 凸起$\operatorname{vol}(P_t)$。两种颜色表示高斯曲率的符号。帽部曲率为正，这些点是椭圆型的。裙部曲率为负，这些点是双曲型的。在两部分的交圆（粗线）上@eq:gcv-steiner-volume，这些点是抛物型的。
:::

::: exercise exr:gcv-gauss1827 {level=4 source=gauss1827}
高斯在1827年的《一般研究》（@gauss1827）第6条中，把一块区域的积分曲率定义为球面上对应图形的面积。一点的曲率测度是对应小块的面积之比。当球面上的图形与原来朝向相同（相似）时，这个测度为正；朝向相反时，为负。在第7条中，他求得曲面$z = z(x, y)$的$k = (TV - U^2)/(1 + t^2 + u^2)^2$，其中$t = \partial z/\partial x$，$u = \partial z/\partial y$，而$T$、$U$、$V$是$z$的二阶导数。在第8条中，他转动坐标轴，使得$z = \frac12 Tx^2 + \frac12 Vy^2 + \Omega$，其中$\Omega$是高于二次的项。

1. 证明高斯第7节中的$k$就是@prop:gcv-graph的$K$。
2. 证明他在第6节中的符号法则就是@lem:gcv-normal-cross之后的符号法则。为什么符号与法向量从曲面的哪一侧引出无关？
3. 在第8篇文章的坐标轴中，证明$1/T$和$1/V$分别是$xz$-平面和$yz$-平面内的法截线曲率半径。证明$k = TV$是主曲率的乘积。
:::

::: exercise exr:gcv-steiner1840 {level=4 source=steiner1840}
在1840年5月14日向柏林科学院宣读的《论平行曲面》（@steiner1840）中，施泰纳把半径为$h$的球在凸多面体$A$上滚动。球心描出平行曲面$B$，它由平面片、沿棱的柱面片和顶角处的球面片组成。他求得$B = A + hk + h^2e$，其中$k$是各棱长乘其外角之和，$e$是各顶角曲率之和。对于主半径为$r$和$r_1$的光滑曲面，他把$B$的面积元写成$a\,(1 + h/r)(1 + h/r_1)$，其中$a$是$A$的面积元。

1. 证明对于具有外法向量的凸曲面，斯坦纳面积元为@eq:gcv-parallel-area，其中$k_1 = -1/r$且$k_2 = -1/r_1$。
2. 求单位立方体的$k$和$e$，并用@exr:gcv-steiner-polyhedron中的体积导数验证$B = A + hk + h^2e$。
3. 兰兰指出，高斯仅将总曲率赋予$\iint a/(rr_1)$，即角部部分$e$。对于一个最小曲面$r_1 = -r$，所以$k = 0$。证明则有$B = A + h^2\iint K\,dA \le A$，且距离为$h$和$-h$的平行曲面具有相同的面积。
:::

::: exercise exr:gcv-meyer2003 {level=4 source=meyer2003}
梅耶、德布伦、施罗德和巴尔[@meyer2003]将余切公式推导为围绕一个顶点的三角形面积的梯度。他们将离散高斯曲率定义为$2\pi$减去该顶点处角度之和，再除以面积。对于没有钝角的三角形，他们取该顶点在三角形$PQR$中的维诺胞的面积$P$，其值为$\frac18\big( \lVert PR \rVert^2\cot\angle Q + \lVert PQ \rVert^2\cot\angle R \big)$。

1. 证明三角形三个顶点的Voronoi胞填充整个三角形。为此，证明对于一个三边分别为$a$、$b$、$c$，分别对角为$\alpha$、$\beta$、$\gamma$的三角形，有$a^2\cot\alpha + b^2\cot\beta + c^2\cot\gamma = 4\,\mathrm{area}$。
2. 证明：对于等边三角形，顶点的Voronoi区域面积是三角形面积的三分之一，如@alg:gcv-discrete所示。
3. 一个正二十面体内接于单位球。求顶点处的角亏量及$D_i/A_i$，并与$K = 1$比较。求所有角亏量的和。
:::

::: exercise exr:gcv-torus-mesh-compute {level=2 compute=true}
使用包`examples/G3/mesh`中的`Torus`和`Curvatures`，配合$A = 2$和$R = 0.8$，以及$n \times n/2$点的网格。

1. 复制@sec:gcv-discrete表用于规则网格，并找出在$K$中误差最大的环面圆。
2. 在交替网格上，找出$K$在具有四个三角形的顶点以及具有八个三角形的顶点处的最大误差。
3. 在交替网格上，将$D_i/A_i$替换为$(D_i + D_j)/(A_i + A_j)$，其中$j$是$u$方向上的下一个顶点。求$n = 32$、$64$、$128$的最大误差，并解释结果。
:::

::: exercise exr:gcv-lean {level=2 lean=true}
@eq:gcv-parallel-area的因子是$I - tW$的行列式，主曲率是$H \pm \sqrt{H^2 - K}$。完成矩阵恒等式的证明以及两个根的乘积的证明。引理`Matrix.det_fin_two`、`Matrix.trace_fin_two`、`Matrix.det_fin_two_of`和`Real.sq_sqrt`有助于证明。

```lean
example (a b c d t H K : ℝ) (hK : K ≤ H ^ 2) :
    Matrix.det (1 - t • !![a, b; c, d])
        = 1 - t * Matrix.trace !![a, b; c, d] + t ^ 2 * Matrix.det !![a, b; c, d] ∧
      (H + Real.sqrt (H ^ 2 - K)) * (H - Real.sqrt (H ^ 2 - K)) = K := by
  sorry
```
:::

::: lean exr:gcv-lean
:::
