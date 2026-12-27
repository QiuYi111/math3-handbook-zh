---
title: 练习
---

::: exercise exr:smf-circle-graph {level=1}
圆$S^1$有四张图像坐标图：$\gamma_2^+(x, y) = x$定义在$y > 0$上，$\gamma_2^-(x, y) = x$定义在$y < 0$上，$\gamma_1^+(x, y) = y$定义在$x > 0$上，$\gamma_1^-(x, y) = y$定义在$x < 0$上。求转移映射$\gamma_1^+ \circ (\gamma_2^+)^{-1}$、它的定义域和它的导数，并验证它是到其像上的微分同胚。
:::

::: exercise exr:smf-circle-one-chart {level=1}
证明$S^1$不存在定义域为$S^1$的坐标图。给出两种证明：一种用紧致性，另一种在去掉一个点后用连通性。
:::

::: exercise exr:smf-gr-small {level=1}
求$\mathrm{Gr}(2, \mathbb{R}^4)$、$\mathrm{Gr}(3, \mathbb{R}^5)$和$\mathrm{Gr}(k, \mathbb{R}^n)$的维数，其中$k = n - 1$。每个有多少张坐标图？
:::

::: exercise exr:smf-odd-powers {level=2}
对奇数$k \ge 1$，令$\psi_k(t) = t^k$，这是$\mathbb{R}$上定义域为$\mathbb{R}$的一张坐标图。对哪些奇数$k$和$m$，$\psi_k$与$\psi_m$光滑相容？这些坐标图在$\mathbb{R}$上给出多少种不同的光滑结构？
:::

::: exercise exr:smf-stereo-sn {level=2}
证明： $S^n$ 的两个球极投影坐标卡 @eq:smf-stereo-n 的转移映射在 $\mathbb{R}^n \setminus \{ \mathbf{0} \}$ 上是 $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$。证明它的雅可比矩阵是 $\lVert \mathbf{u} \rVert^{-2} \big( I - 2\mathbf{u}\mathbf{u}^{\mathsf T}/\lVert \mathbf{u} \rVert^2 \big)$，其雅可比行列式是 $-\lVert \mathbf{u} \rVert^{-2n}$。
:::

::: exercise exr:smf-circle-charts {level=2}
证明角图$\alpha_\pi$（是$S^1$的逆，即$\theta \mapsto (\cos\theta, \sin\theta)$在$(-\pi, \pi)$上的逆）与球极投影图$\varphi_N(x, y) = x/(1 - y)$是光滑相容的。使用$\varphi_N(\cos\theta, \sin\theta) = \cos\theta/(1 - \sin\theta)$及恒等式$\cos\theta/(1 - \sin\theta) = \tan(\pi/4 + \theta/2)$。
:::

::: exercise exr:smf-rp1 {level=2}
设 $Q[x : y] = \big( (x^2 - y^2), \ 2xy \big)/(x^2 + y^2)$。

1. 证明$Q$是从$\mathbb{R}P^1$到$S^1$的一个良定义的双射。写出$x + iy = re^{i\theta}$，并描述$Q$为$\theta \mapsto 2\theta$。
2. 设$\varphi_1[x : y] = y/x$和$\varphi_2[x : y] = x/y$为仿射坐标图，设$\sigma_-(x, y) = y/(1 + x)$和$\sigma_+(x, y) = y/(1 - x)$分别为$S^1$从点$(-1, 0)$和点$(1, 0)$出发的球极投影图。证明$\sigma_- \circ Q \circ \varphi_1^{-1}(s) = s$和$\sigma_+ \circ Q \circ \varphi_2^{-1}(s) = s$。
3. 推得$Q$将$\mathbb{R}P^1$的光滑结构传递到$S^1$的光滑结构上。
:::

::: exercise exr:smf-torus-quotient {level=2}
设$T = \mathbb{R}^2/\mathbb{Z}^2$，带有商映射$q$。对于一点$\mathbf{a} \in \mathbb{R}^2$，令$W_{\mathbf{a}}$为以$\mathbf{a}$为中心、边长为$1$的开正方形，令$\chi_{\mathbf{a}}$为$q|_{W_{\mathbf{a}}}$的逆映射，这是一个从$q(W_{\mathbf{a}})$到$W_{\mathbf{a}}$的映射。

1. 证明坐标图$\chi_{\mathbf{a}}$构成$T$的一个光滑图册，其过渡映射在其定义域的每一部分上都是按$\mathbb{Z}^2$中的向量作平移。
2. 证明$E(q(s, t)) = (e^{2\pi i s}, e^{2\pi i t})$是$T$到$S^1 \times S^1$的双射，并且把这些坐标图变成与角坐标图的乘积相容的坐标图。因此$T$和$S^1 \times S^1$是同一个光滑流形。
:::

::: exercise exr:smf-hemisphere {level=2}
设$H = \{ (x, y, z) \in S^2 : z \ge 0 \}$。在赤道上的点处，找出$H$到$\mathbb{H}^2$的坐标图，证明这些坐标图与图形坐标图$\gamma_3^+$构成一个光滑图册，并证明$\partial H$就是赤道。
:::

::: exercise exr:smf-two-subspaces {level=2}
设$V$为实向量空间，$A, B$为真子空间。证明$A \cup B \ne V$。取$\mathbf{a} \in V \setminus A$；若$\mathbf{a} \notin B$，则证毕；否则对适当的$\mathbf{b}$，考察$\mathbf{a} + \mathbf{b}$。
:::

::: exercise exr:smf-gr-dual {level=2}
设$D(S) = S^\perp$，其中平面$S$过$\mathbb{R}^3$中的点$0$。证明$D$是$\mathrm{Gr}(2, \mathbb{R}^3)$到$\mathbb{R}P^2$的双射。利用平面$z = ax + by$的坐标图，它来自这样的分解：其中$P$是$xy$-平面，$Q$是$z$-轴。在仿射坐标图$\varphi_3$中表示$D$，并证明它是光滑的，且具有光滑的逆。
:::

::: exercise exr:smf-chart-lemma-conditions {level=3}
证明@thm:smf-chart-lemma中的条件4和条件5不能被省略。

1. 将$\mathbb{R}$的两个副本沿$\mathbb{R} \setminus \{ 0 \}$用恒等映射粘合，如同带两个原点的直线。验证条件1至4，并说明条件5不成立。
2. 将两个副本沿$\mathbb{R} \setminus \{ 0 \}$按照映射$t \mapsto 1/t$粘合。证明对于两个坐标卡的族，条件5仍然不成立，而在添加两个坐标卡对$(-1, 1)$的原像的限制后，条件5成立。结果是$S^1$及其立体投影坐标卡。
3. 找出一个带有坐标图的集合，使其满足条件 1、2、3 和 5，但不满足条件 4。
:::

::: exercise exr:smf-gr-atlas {level=3}
在$\mathrm{Gr}(2, \mathbb{R}^4)$中，取由$I = \{ 1, 2 \}$和$J = \{ 1, 3 \}$给出的坐标图。坐标图$I$把由$X = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ a & b \\ c & d \end{pmatrix}$的列张成的平面映到$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$。求在这些坐标下从坐标图$I$到坐标图$J$的过渡映射的定义域，并计算该过渡映射。
:::

::: exercise exr:smf-gr-compact {level=3}
设$\mathcal{V}$为满足$X^{\mathsf T} X = I$的$n \times k$阶矩阵$X$的集合，并设$\pi(X)$为$X$的列空间。证明$\mathcal{V}$是紧的，$\pi$把它映入$\mathrm{Gr}(k, \mathbb{R}^n)$，并且$\pi$在坐标图中是连续的。由此得出$\mathrm{Gr}(k, \mathbb{R}^n)$是紧的。
:::

::: exercise exr:smf-log-chart {level=3}
设$B$为半径为$\pi$的开球，$F$为@prop:smf-so3-ball中定义的映射。证明$F$是$B$到由旋转角小于$\pi$的旋转构成的集合$V$的同胚，并且$c \circ F(\mathbf{v}) = -\tan(\lVert \mathbf{v} \rVert/2) \, \mathbf{v}/\lVert \mathbf{v} \rVert$。证明该映射是$B$到$\mathbb{R}^3$的微分同胚。由此得出$(V, F^{-1})$是$SO(3)$的一个光滑坐标图。
:::

::: exercise exr:smf-product-boundary {level=3}
设$M$为一个无边界的光滑$n$维流形。证明$M \times [0, 1]$是一个带边界的光滑流形，其边界为$\partial(M \times [0, 1]) = M \times \{ 0, 1 \}$。然后解释为何相同的乘积坐标图不能使$[0, 1] \times [0, 1]$成为一个带边界的光滑流形。
:::

::: exercise exr:smf-riemann {level=4 source=riemann1868}
阅读黎曼1854年关于几何学假设的讲座第一部分@riemann1868。他如何从一个较低维的流形构造一个$n$维扩展流形？又如何把位置的确定归结为$n$个数？@def:smf-smooth-manifold中哪些部分没有出现？黎曼还提到了一些需要无穷多个数来确定位置的流形，请给出他的例子。
:::

::: exercise exr:smf-whitney {level=4 source=whitney1936}
阅读怀特尼1936年论文@whitney1936的引言和第1节。怀特尼用一个集合$M$以及从开单位球到$M$的映射$\phi_i$来定义$C^r$类流形，并给出四个假设$(\alpha)$至$(\delta)$。把他的假设与@thm:smf-chart-lemma中的条件对应起来，并解释他的假设$(\gamma)$的作用。他称什么为“第一基本定理”？他在脚注中提到了本章的哪个例子？
:::

::: exercise exr:smf-compute {level=2 compute=true}
软件包`examples/G4/atlas`包含@thm:smf-sphere的八个坐标图，即$S^2$。

1. 证明从北坐标图$\varphi_N$到上方图形坐标图$\gamma_3^+$的过渡映射在集合$\lVert \mathbf{u} \rVert > 1$上是$\mathbf{u} \mapsto 2\mathbf{u}/(\lVert \mathbf{u} \rVert^2 + 1)$，并且其雅可比行列式为$4(1 - \lVert \mathbf{u} \rVert^2)/(1 + \lVert \mathbf{u} \rVert^2)^3$。
2. 将这两个闭式与`Transition`和`Jacobian`在$[-3, 3]^2$中$1000$个随机点处比较，并检验当$\lVert \mathbf{u} \rVert > 1$成立时，`Transition`是否恰好报告重叠。$\mathbf{u} = (2, 0)$处的行列式是多少？
3. 在八个图表的所有有序对上运行`Check`。哪些配对不重叠？
:::

::: exercise exr:smf-lean {level=2 lean=true}
Mathlib 把单位球面`EuclideanSpace ℝ (Fin 3)`变成一个以$\mathbb{R}^2$为模型的光滑流形，并使用球极投影坐标图。完成两个证明：球面是光滑流形，并且每个点都在其坐标图`chartAt`的定义域内。

```lean
open Manifold in
example : IsManifold (𝓡 2) ⊤ (Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) := by
  sorry

example (p : Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) :
    p ∈ (chartAt (EuclideanSpace ℝ (Fin 2)) p).source := by
  sorry
```
:::

::: lean exr:smf-lean
:::
