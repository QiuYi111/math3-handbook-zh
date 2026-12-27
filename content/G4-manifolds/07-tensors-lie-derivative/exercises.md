---
title: 练习
---

::: exercise exr:tlie-dtheta-components {level=1}
设 $\eta = x \, dy - y \, dx$ 定义在 $\mathbb{R}^2$ 上。求向量 $\eta$ 在极坐标 $(r, t)$ 中的分量，其中 $x = r\cos t$ 和 $y = r\sin t$。对旋转场 $X = -y \, \partial_x + x \, \partial_y$ 和缩放场 $x \, \partial_x + y \, \partial_y$ 计算 $\eta(X)$。$\eta$ 是不是某个函数的微分？
:::

::: exercise exr:tlie-equator-length {level=1}
使用立体投影图中的球面度量@eq:tlie-round-metric，计算曲线$c(t) = (\cos t, \sin t)$（$0 \le t \le 2\pi$）的长度。它是$S^2$上的哪条曲线？然后计算$c_\rho(t) = (\rho\cos t, \rho\sin t)$的长度，并找出使长度最大的$\rho$。
:::

::: exercise exr:tlie-lie-function {level=1}
设 $X = x \, \partial_x + 2y \, \partial_y$ 在 $\mathbb{R}^2$ 上，且 $f = x^2 y$。求$X$的流，计算$\theta_t^* f = f \circ \theta_t$，并验证它在$t = 0$处的导数为$Xf$。然后计算$\theta_t^*(dx \otimes dy)$和$\mathcal{L}_X(dx \otimes dy)$。
:::

::: exercise exr:tlie-polar-metric {level=1}
在平面去掉一条射线后，欧几里得度量是@eq:tlie-polar-metric给出的$dr^2 + r^2 \, dt^2$。

1. 在这些坐标下求音乐同构：计算 $(\partial_r)^\flat$、$(\partial_t)^\flat$、$(dr)^\sharp$ 和 $(dt)^\sharp$。
2. 使用@eq:tlie-gradient-coordinates证明$\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$。
3. 计算 $\operatorname{grad} t$，并与角度的欧几里得梯度公式比较。
:::

::: exercise exr:tlie-round-stereo {level=2}
$S^2$的南图$\varphi_S$满足$\varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \mathbf{u}/|\mathbf{u}|^2$。

1. 证明南图的球面度量仍然是$4(dw_1^2 + dw_2^2)/(1 + |\mathbf{w}|^2)^2$。利用$S^2$的对称变换$(x, y, z) \mapsto (x, y, -z)$。
2. 用公式@eq:tlie-change-of-components检验逆变换$\mathbf{w} = \mathbf{u}/|\mathbf{u}|^2$的结果。
:::

::: exercise exr:tlie-torus-metric {level=2}
设 $\mathbf{x}(u, v) = ((a + b\cos v)\cos u, (a + b\cos v)\sin u, b\sin v)$，其中 $a > b > 0$。

1. 推导旋转环面的度量@eq:tlie-torus-metric。
2. 图表中一个区域的面积是$\int \sqrt{\det(g_{ij})} \, du \, dv$。证明环面的面积是$4\pi^2 ab$。
3. 计算外圈$v = 0$、内圈$v = \pi$以及各圆$u = \text{const}$的长度。
:::

::: exercise exr:tlie-angle-closed {level=2}
设$\omega$和$\iota$如@prop:tlie-angle-form所述，并设$c(t) = (\cos t, \sin t)$，其中$t \in [0, 2\pi]$。

1. 证明$S^1$上的每个光滑余向量场$\eta$都是$h \, \iota^*\omega$，其中$h$是$S^1$上的一个光滑函数。
2. 令$k = \frac{1}{2\pi} \int_c \eta$。证明：对$S^1$上的光滑函数$f$，有$\eta - k \, \iota^*\omega = df$。
3. 由此可得：对于光滑的$f$，$\eta$ 是 $df$ 当且仅当 $\int_c \eta = 0$。
:::

::: exercise exr:tlie-bracket-translation {level=2}
1. 设$X = \partial_x$在$\mathbb{R}^n$上，其流为$\theta_t(\mathbf{x}) = \mathbf{x} + t\mathbf{e}_1$。证明对每个向量场$Y$都有$(\theta_t^* Y)(\mathbf{x}) = Y(\mathbf{x} + t\mathbf{e}_1)$，从而$\mathcal{L}_X Y = \partial Y/\partial x$。用$[X, Y] = DY \cdot X - DX \cdot Y$检验这一结果。
2. 设$X = -y \, \partial_x + x \, \partial_y$和$Y = \partial_x$在$\mathbb{R}^2$上，如@fig:tlie-lie-derivative所示。计算$\theta_t^* Y$，在$t = 0$处求导，并与$[X, Y]$比较。
:::

::: exercise exr:tlie-sphere-gradient {level=2}
设$h(x, y, z) = z$在球面$S^2$上。把$h$写成立体投影图$\varphi_N$中的表达式，并用@eq:tlie-gradient-coordinates证明$\operatorname{grad} h = u \, \partial_u + v \, \partial_v$。在南极用@prop:tlie-gradient-height检验结果。
:::

::: exercise exr:tlie-metric-exists {level=3}
设$M$为一个紧致流形。

1. 用惠特尼定理（@thm:pou-whitney）把$M$嵌入某个$\mathbb{R}^N$中，并证明诱导度量是$M$上的黎曼度量。
2. 证明：任意流形上的黎曼度量构成一个凸锥：若$g_1$和$g_2$是度量，且$s, t \ge 0$并非同时为$0$，则$s g_1 + t g_2$是度量。
3. 所有在每个点都半正定的对称$2$-张量场组成的集合，对加法封闭吗？所有非退化的对称$2$-张量场组成的集合，对加法封闭吗？
:::

::: exercise exr:tlie-sphere-distance {level=3}
设$\mathbf{p}, \mathbf{q} \in S^2$。证明球面度量下$d_g(\mathbf{p}, \mathbf{q}) = \arccos(\mathbf{p} \cdot \mathbf{q})$成立。

1. 从$\mathbf{p}$到$\mathbf{q}$的大圆弧长为这个值，因此$d_g(\mathbf{p}, \mathbf{q}) \le \arccos(\mathbf{p} \cdot \mathbf{q})$。
2. 设$f(\mathbf{x}) = \arccos(\mathbf{p} \cdot \mathbf{x})$在$S^2 \setminus \{\pm\mathbf{p}\}$上。证明$\lvert \operatorname{grad} f \rvert_g = 1$。
3. 对从$\mathbf{p}$到$\mathbf{q}$的分段光滑曲线$\gamma$，证明$L_g(\gamma) \ge f(\mathbf{q}) - f(\mathbf{p})$。当$\gamma$经过$\pm\mathbf{p}$时要注意。
:::

::: exercise exr:tlie-killing-stereo {level=3}
在立体投影图中，球面度量是$g = \lambda \, (du^2 + dv^2)$，其中$\lambda = 4/D^2$，$D = 1 + u^2 + v^2$。设$X = uv \, \partial_u + \frac12 (1 - u^2 + v^2) \, \partial_v$，它在这张图中是$L_x$。

1. 证明 $DX = \begin{pmatrix} v & u \\ -u & v \end{pmatrix}$ 和 $X\lambda = -8v/D^2$。
2. 证明：对度量$\lambda \bar{g}$，基灵方程@eq:tlie-killing-equation为$(X\lambda) \, \delta_{ij} + \lambda (\partial_i X^j + \partial_j X^i) = 0$。
3. 由此可得$X$是基灵场，而不必使用@thm:tlie-killing-sphere。
:::

::: exercise exr:tlie-tori-not-isometric {level=3}
证明：平直环面@eq:tlie-flat-torus和旋转环面@eq:tlie-torus-metric对所有$a > b > 0$都不等距。

1. 每个平坦环面的点都有一个邻域，该邻域与$\mathbb{R}^2$的一个开集等距。
2. 用高斯曲率定理（@thm:egr-theorema-egregium）证明：在旋转环面上，外圈$v = 0$上的点附近没有这样的邻域。
3. 解释为什么同样的论证对圆$v = \pm\pi/2$不成立。
:::

::: exercise exr:tlie-killing-bracket {level=3}
设$X$和$Y$为光滑向量场，$A$为光滑协变张量场。

1. 用@eq:tlie-lie-formula和@thm:vff-bracket-jacobi的雅可比恒等式证明$\mathcal{L}_{[X, Y]} A = \mathcal{L}_X \mathcal{L}_Y A - \mathcal{L}_Y \mathcal{L}_X A$。
2. 由此可得，两个基灵场的括号仍是基灵场。
3. 用$\mathbb{R}^2$中的基灵场$\partial_x$和$-y \, \partial_x + x \, \partial_y$检验这一结果。
:::

::: exercise exr:tlie-riemann {level=4 source=riemann1868}
阅读黎曼1854年所作、在他去世后才发表的讲座《关于几何学基础所依据的假设》[@riemann1868]。黎曼如何描述$n$维流形？他如何提出测量一条线的长度？为什么在微分中选择二次型的平方根？他对曲率的度量说了什么？每个点需要多少个数？
:::

::: exercise exr:tlie-killing {level=4 source=killing1892}
阅读基灵《关于几何学的基础》[@killing1892]中关于具有二次线元的空间运动的部分。无穷小运动满足哪组方程？它与@eq:tlie-killing-equation有何关系？然后证明下面的界的结论。在连通的黎曼$n$流形上，证明：若基灵场$X$在某坐标系中满足$X(p) = 0$和$DX(p) = 0$，且在$p$处成立，则该基灵场为$0$。由此可得，基灵场构成的空间维数至多为$n(n + 1)/2$。按照@prop:tlie-killing-plane的证明思路：$X$的二阶导数由$X$和$DX$决定。
:::

::: exercise exr:tlie-compute {level=2 compute=true}
程序包 `examples/G4/metric` 包含`Length`、`ImageLength`、`LieFormula`和`LieFlow`，以及度量`RoundStereo`和`Euclid`。

1. 曲线$c(t) = (\cos t, \frac12 \sin t)$的参数范围为$0 \le t \le 2\pi$，它在立体投影图中是一个椭圆。用`Length`计算它在$S^2$上的长度；再用`ImageLength`计算经过点$\psi(c(t_k))$（位于$\mathbb{R}^3$中）的多边形的长度。两者一致吗？
2. 两种方法收敛速度如何？当步数加倍时，误差降低的倍数是多少？
3. 在网格$[-2, 2]^2$上、步长为$0.5$，对$X = L_x$以及缩放场$u \, \partial_u + v \, \partial_v$，计算球面度量下$\mathcal{L}_X g$的最大元素。用`LieFormula`和`LieFlow`两种方法。哪个场是基灵场？
:::

::: exercise exr:tlie-lean {level=2 lean=true}
在 Mathlib 中，`Bundle.RiemannianMetric E`是向量丛的各纤维`E b`上的一族内积`g.inner b`。每个内积都是一个连续、对称且正定的双线性映射。有两个技术性假设要求它给出纤维的拓扑。证明黎曼度量的两倍仍是黎曼度量。

```lean
example {B : Type*} [TopologicalSpace B] {F : Type*} [NormedAddCommGroup F] [NormedSpace ℝ F]
    {E : B → Type*} [TopologicalSpace (Bundle.TotalSpace F E)]
    [∀ b, TopologicalSpace (E b)] [∀ b, AddCommGroup (E b)] [∀ b, Module ℝ (E b)]
    [∀ b, IsTopologicalAddGroup (E b)] [∀ b, ContinuousConstSMul ℝ (E b)]
    [FiberBundle F E] [VectorBundle ℝ F E] (g : Bundle.RiemannianMetric E) :
    ∃ g' : Bundle.RiemannianMetric E, ∀ b (v w : E b), g'.inner b v w = 2 * g.inner b v w := by
  sorry
```
:::

::: lean exr:tlie-lean
:::
