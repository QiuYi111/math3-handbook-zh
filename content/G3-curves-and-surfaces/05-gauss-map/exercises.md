---
title: 练习
---

::: exercise exr:gmap-cylinder {level=1}
设$C$为具有向外法向量的柱体$x^2 + y^2 = r^2$。

1. 证明其高斯映射为$\mathbf{N}(x, y, z) = (x/r, y/r, 0)$，其像为$S^2$的赤道。
2. 求$d\mathbf{N}_{\mathbf{p}}$在$T_{\mathbf{p}}C$的向量$(-y, x, 0)/r$和$(0, 0, 1)$处的值，并证明其秩为$1$。
3. 求主曲率及其方向，以及在与平行线成$\theta$角的方向上的法曲率。
:::

::: exercise exr:gmap-graph {level=1}
设$h$是$\mathbb{R}^2$上的光滑函数，且$\mathbf{x}(u, v) = (u, v, h(u, v))$满足$w = \sqrt{1 + h_u^2 + h_v^2}$。

1. 证明切图法向量为$\mathbf{N} = (-h_u, -h_v, 1)/w$，且$e = h_{uu}/w$、$f = h_{uv}/w$、$g = h_{vv}/w$。
2. 使用@eq:gmap-det-trace证明$k_1 k_2 = (h_{uu}h_{vv} - h_{uv}^2)/w^4$。
3. 证明在$\nabla h = \mathbf{0}$处，矩阵$B$是$h$的海森矩阵，如@prop:gmap-height所示。
:::

::: exercise exr:gmap-sphere-radius {level=1}
设$S$为以$\mathbf{c}$为中心、半径为$r$的球面，其法向量指向外侧。

1. 证明$\mathbf{N}(\mathbf{p}) = (\mathbf{p} - \mathbf{c})/r$，证明$W_{\mathbf{p}} = -\frac{1}{r}\,\mathrm{id}$，并证明每一个点都是脐点，且具有$k_1 = k_2 = -1/r$。
2. 证明：每条位于$S$上的曲线在每一点处的曲率均为$\kappa \ge 1/r$。哪些位于$S$上的圆具有$\kappa = 1/r$？
:::

::: exercise exr:gmap-torus-meridian {level=2}
设$T$为半径为@eq:gmap-torus的环面，其法向量指向外侧。

1. 子午线$u = u_0$是一个半径为$R$的圆。求其主法线$\mathbf{n}$，以及$\mathbf{n}$与$\mathbf{N}$之间的夹角$\theta$，并证明其法曲率为$-1/R$。
2. 平行线$v = v_0$是一个半径为$A + R\cos v_0$的圆。使用@eq:gmap-kn证明其法曲率为$-\cos v_0/(A + R\cos v_0)$，并与@eq:gmap-torus比较。
3. 哪些纬线是渐近曲线？
:::

::: exercise exr:gmap-hyperbolic-paraboloid {level=2}
设$S$为双曲抛物面$z = x^2 - y^2$。

1. 求原点处的主曲率及渐近方向。
2. 使用@eq:gmap-asymptotic-equation证明$S$的渐近曲线是$x - y$或$x + y$为常数的曲线。
3. 证明这些曲线是直线。过$S$上的每一点，有两条直线位于$S$上。
:::

::: exercise exr:gmap-all-parabolic {level=2}
1. 设$h$是单变量的光滑函数，且满足$h'' \ne 0$。证明该曲面$\mathbf{x}(u, v) = (u, v, h(u))$上的所有点均为抛物点。
2. 设$C$为锥面$\mathbf{x}(u, v) = v\,(\cos u, \sin u, 1)$，$v > 0$。证明$\mathbf{N} = (\cos u, \sin u, -1)/\sqrt{2}$，$e = -v/\sqrt2$，且$f = g = 0$，并证明$C$上的所有点都是抛物点。
3. 求这两个曲面的渐近曲线。
:::

::: exercise exr:gmap-meusnier-circle {level=2}
设$S$为带外法向的单位球面，设$\mathbf{p} \in S$，设$\mathbf{T}$为$\mathbf{p}$处的单位切向量。

1. 一个通过直线$\mathbf{p} + t\mathbf{T}$的平面与$\mathbf{N}(\mathbf{p})$成角$\theta < \pi/2$。利用梅尼欧尔定理证明该平面与$S$的交线是一个半径为$\cos\theta$的圆。
2. 用球心$S$到该平面的距离来验证结果。
3. 求纬线$\varphi$的$\kappa$、$\mathbf{n}$和$\theta$，并验证$\kappa\cos\theta = -1$。
:::

::: exercise exr:gmap-revolution-lines {level=2}
设$S$为曲面@ex:gmap-revolution绕某轴旋转所得的旋转曲面。

1. 证明经线和纬线都是曲率线。
2. 证明纬线是渐近曲线，当且仅当轮廓的切线水平，即$\psi' = 0$。
3. 证明：一条子午线在某个区间上是渐近曲线，当且仅当轮廓在该区间上是一段直线。
:::

::: exercise exr:gmap-umbilical-proof {level=3}
分以下几步证明@thm:gmap-umbilical。

1. 设$\mathbf{x}$是定义在连通区域$U$上的坐标图。证明对光滑函数$\lambda$在$U$上，有$\mathbf{N}_u = -\lambda\,\mathbf{x}_u$和$\mathbf{N}_v = -\lambda\,\mathbf{x}_v$。
2. 将$v$中的第一个方程和$u$中的第二个方程求导，推出$\lambda_v\,\mathbf{x}_u = \lambda_u\,\mathbf{x}_v$。再得出$\lambda$在$U$上为常数。
3. 证明：$\mathbf{x}(U)$位于一个平面内，若$\lambda = 0$，且位于半径为$1/\lvert\lambda\rvert$、以定点$\mathbf{x} + \mathbf{N}/\lambda$为球心的球面上，若$\lambda \ne 0$.
4. 证明$\lvert k_1 \rvert$在$S$上为常数。若它不是$0$，则证明中心$\mathbf{p} + \mathbf{N}(\mathbf{p})/k_1(\mathbf{p})$在所有点处相同，并完成证明。
:::

::: exercise exr:gmap-rodrigues-proof {level=3}
1. 证明@thm:gmap-rodrigues。
2. 设$\boldsymbol{\alpha}$是曲率线，其主曲率$k$为常数$k \ne 0$。证明$\boldsymbol{\alpha}$位于半径为$1/\lvert k \rvert$的球面上。
3. 设$\boldsymbol{\alpha}$是$S$上的正则曲线，且$(\mathbf{N} \circ \boldsymbol{\alpha})' \ne \mathbf{0}$。证明：$\boldsymbol{\alpha}'(t)$是主方向，当且仅当存在数$s$，使$\boldsymbol{\alpha}'(t) + s\,(\mathbf{N} \circ \boldsymbol{\alpha})'(t) = \mathbf{0}$。由此可知，点$\boldsymbol{\alpha}(t + h) + s\,\mathbf{N}(\boldsymbol{\alpha}(t + h))$与$\boldsymbol{\alpha}(t) + s\,\mathbf{N}(\boldsymbol{\alpha}(t))$之差为$O(h^2)$。因此邻近点处的法线在一阶意义下相交。
:::

::: exercise exr:gmap-joachimsthal {level=3}
设$S_1$和$S_2$为带有方向的曲面，它们沿一条正则曲线$\boldsymbol{\alpha}$相交，且在$\boldsymbol{\alpha}$上的每一点，它们的法向量$\mathbf{N}_1$和$\mathbf{N}_2$线性无关。

1. 假设$\boldsymbol{\alpha}$是$S_1$的曲率线。它是$S_2$的曲率线，当且仅当$\langle \mathbf{N}_1, \mathbf{N}_2 \rangle$沿$\boldsymbol{\alpha}$为常数。这就是约阿希姆斯塔尔定理。
2. 由此推出：曲面与平面或球面以定角相交的曲线，是该曲面的曲率线。
3. 利用第2部分，再次证明旋转曲面的纬线是曲率线。
:::

::: exercise exr:gmap-ellipsoid-umbilics {level=3}
设$S$为椭球面$F(x, y, z) = x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$，具有$a > b > c > 0$及向外法向量$\mathbf{N} = \nabla F/\lVert \nabla F \rVert$。

1. 设$\boldsymbol{\alpha}$为位于$S$上的曲线，具有$\boldsymbol{\alpha}(0) = \mathbf{p}$和$\boldsymbol{\alpha}'(0) = \mathbf{w}$。对$F(\boldsymbol{\alpha}(t)) = 1$求二阶导数，并证明$II_{\mathbf{p}}(\mathbf{w}) = -2Q(\mathbf{w})/\lVert \nabla F(\mathbf{p}) \rVert$满足$Q(\mathbf{w}) = w_1^2/a^2 + w_2^2/b^2 + w_3^2/c^2$。
2. 证明$\mathbf{p}$是脐点，当且仅当$Q = \mu\,\lVert \mathbf{w} \rVert^2$在$T_{\mathbf{p}}S$上对某个数$\mu$成立。利用瑞利商可得$\mu = 1/b^2$。
3. 证明$Q(\mathbf{w}) - \lVert \mathbf{w} \rVert^2/b^2$只在过$y$轴的两个平面上为零。由此推出，$S$的脐点是以下四点：
$$ \Big( \pm a\sqrt{\frac{a^2 - b^2}{a^2 - c^2}}, \ 0, \ \pm c\sqrt{\frac{b^2 - c^2}{a^2 - c^2}} \Big) . $$
:::

::: exercise exr:gmap-euler1767 {level=4 source=euler1767b}
欧拉在他的论文《关于曲面曲率的研究》中以过曲面上一点法线的平面截曲面；该文载于1760年的柏林论文集，1767年出版[@euler1767b]。在第23节中，他得出与方向成角$\phi$的截线半径$r$形如$1/r = L + M\cos 2\phi + N\sin 2\phi$。在第25节中，他指出三个截线可确定其余所有截线。在第三篇《思考》中，他断言最大和最小曲率的截线互相垂直。在第六篇中他写道$r = 2fg/(f + g + (f - g)\cos 2\phi)$，其中$f$为最大半径，$g$为最小半径。

1. 设$\mathbf{u}_1$、$\mathbf{u}_2$为$T_{\mathbf{p}}S$的一个标准正交基，且$II$在此基下的矩阵为$\begin{pmatrix} \ell & m \\ m & n \end{pmatrix}$。证明$k_n(\cos\phi\,\mathbf{u}_1 + \sin\phi\,\mathbf{u}_2) = L + M\cos 2\phi + N\sin 2\phi$，并求出$L$、$M$、$N$。
2. 证明当$(M, N) \ne (0, 0)$时，最大值和最小值出现在两个互相垂直的方向上。证明第六篇《思考》中的欧拉公式为@eq:gmap-euler，其中$f = 1/k_2$，$g = 1/k_1$，适用于$k_1 > k_2 > 0$。
3. 在角度$0^\circ$、$60^\circ$、$120^\circ$处的三个法截线，其曲率分别为$c_0$、$c_1$、$c_2$。求$L$、$M$和$N$关于它们的表达式。
:::

::: exercise exr:gmap-meusnier1785 {level=4 source=meusnier1785}
梅尼埃于1776年2月向巴黎科学院宣读了他的《关于曲面曲率的论文》，该论文于1785年出版[@meusnier1785]。在第18条中，他把斜平面截曲面所得的截线与通过同一切线的法截线进行比较。他得出$R = R'\sin\omega$，其中$R$和$R'$是这两个截线的曲率半径，$\omega$是斜平面与切平面之间的夹角。

1. 证明$\sin\omega = \lvert\cos\theta\rvert$，其中$\theta$是$\mathbf{n}$与$\mathbf{N}$之间的夹角，并由@thm:gmap-meusnier推导出梅松尼尔公式。
2. 过圆柱面$x^2 + y^2 = r^2$的一条纬线的切线的平面与切平面成角$\omega$。证明该平面截圆柱面所得是一个椭圆，其半轴为$r$和$r/\sin\omega$。利用椭圆地长轴端点处的曲率验证梅尼埃公式。
3. 梅尼埃还证明，唯一在每一点处两个主曲率半径都相等的曲面是球面。这是本章的哪个结果？该结论遗漏了哪种情况？
:::

::: exercise exr:gmap-dupin1813 {level=4 source=dupin1813}
迪潘在1813年的《几何学发展》[@dupin1813]中引入指示线。他指出，法截线的曲率半径与其方向上指示线的直径的平方成正比。他把沿指示线共轭直径方向的两个切向量称为共轭的。他发现，沿两个共轭切向量，曲率半径之和总是不变的。在本习题中，当$\langle W\mathbf{w}_1, \mathbf{w}_2 \rangle = 0$时称$\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$共轭。

1. 使用@prop:gmap-dupin证明曲率半径$1/\lvert k_n(\mathbf{T}) \rvert$等于从$\mathbf{0}$到指示线沿$\mathbf{T}$方向的距离的平方。
2. 证明主方向是共轭的，并且在双曲点处，每个渐近方向与其自身共轭。
3. 设$\mathbf{p}$为椭圆型，且$k_1, k_2 > 0$成立，设$\mathbf{w}_1$、$\mathbf{w}_2$为共轭单位向量。证明：$1/k_n(\mathbf{w}_1) + 1/k_n(\mathbf{w}_2) = 1/k_1 + 1/k_2$。
:::

::: exercise exr:gmap-ellipsoid-compute {level=2 compute=true}
对半轴为$a = 3$、$b = 2$、$c = 1$的椭球，使用程序包`examples/G3/surface`中的`Ellipsoid`和`Principal`。在$(0, 2\pi) \times (-\pi/2, \pi/2)$上取步长$h = 10^{-4}$的网格，并取其中$400 \times 200$个中点。

1. 在所有网格点上比较$k_1 k_2$与$K = 1/\big(a^2b^2c^2\,(x^2/a^4 + y^2/b^4 + z^2/c^4)^2\big)$。第六章证明了这一公式。
2. 找出使$k_1 - k_2$最小的网格点，并与@exr:gmap-ellipsoid-umbilics的脐点比较。
3. 在网格上找出$k_2$的最小值和$k_1$的最大值。用坐标轴两端的法截线解释这些极限。
:::

::: exercise exr:gmap-lean {level=2 lean=true}
主曲率是实数，因为对称$2 \times 2$矩阵的判别式非负。由欧拉公式，两个互相垂直方向上的法曲率之和为$k_1 + k_2$。完成这两个结论的证明。引理`Matrix.trace_fin_two_of`、`Matrix.det_fin_two_of`、`Real.cos_add_pi_div_two`和`Real.sin_add_pi_div_two`有帮助。

```lean
example (a b c k₁ k₂ θ : ℝ) :
    0 ≤ (Matrix.trace !![a, b; b, c]) ^ 2 - 4 * Matrix.det !![a, b; b, c] ∧
      (k₁ * Real.cos θ ^ 2 + k₂ * Real.sin θ ^ 2)
        + (k₁ * Real.cos (θ + Real.pi / 2) ^ 2 + k₂ * Real.sin (θ + Real.pi / 2) ^ 2) = k₁ + k₂ := by
  sorry
```
:::

::: lean exr:gmap-lean
:::
