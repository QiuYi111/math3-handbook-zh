---
title: Killing 场
---

黎曼流形上构成流的等距变换有一个速度场。这些场就是 Killing 场。本节在平面上、圆球面上以及@sec:tlie-metrics中的两个环面上找出全部 Killing 场。它们的个数和括号描述了每种度量的对称性。

## Killing 方程

::: definition def:tlie-killing (Killing 场) {lean="none: the definition uses the Lie derivative, which this library has not defined yet"}
黎曼流形$(M, g)$上的 **Killing 场** 是满足$\mathcal{L}_X g = 0$的光滑向量场$X$。
:::

由@thm:tlie-invariance，$X$是 Killing 场，当且仅当它的流中每个映射$\theta_t$都是从其定义域到其像的等距变换。在投影图中，@eq:tlie-lie-2-tensor把定义化为 Killing 方程，这是关于分量$X^k$的线性偏微分方程组：
$$ \sum_k \Big( X^k \, \frac{\partial g_{ij}}{\partial x^k} + g_{kj} \, \frac{\partial X^k}{\partial x^i} + g_{ik} \, \frac{\partial X^k}{\partial x^j} \Big) = 0 \qquad \text{for all } i, j . $$ {#eq:tlie-killing-equation}
该方程关于$X$是线性的，因此 Killing 场构成向量空间。@exr:tlie-killing-bracket表明两个 Killing 场的括号仍是 Killing 场，因此它们构成李代数。

对于欧几里得度量$\bar{g} = \sum_i (dx^i)^2$，分量$g_{ij} = \delta_{ij}$是常数，方程变为
$$ \frac{\partial X^j}{\partial x^i} + \frac{\partial X^i}{\partial x^j} = 0 \qquad \text{for all } i, j . $$ {#eq:tlie-killing-euclid}
所以矩阵$DX$在每一点上都是反对称的。

::: proposition prop:tlie-killing-plane (欧几里得空间的 Killing 场) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
设$U \subseteq \mathbb{R}^n$是带有欧几里得度量的连通开集。$U$上的 Killing 场是形如$X(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$的场，其中$n \times n$矩阵$A$是反对称的，向量$\mathbf{b} \in \mathbb{R}^n$。它们构成维数为$n(n + 1)/2$的李代数。
:::

::: proof
若$X = A\mathbf{x} + \mathbf{b}$，则$DX = A$，且@eq:tlie-killing-euclid说明$A + A^{\mathsf T} = 0$。反过来，设$X$是一个 Killing 场，并令$T_{ijk} = \partial_i \partial_j X^k$。则$T_{ijk} = T_{jik}$，因为混合偏导数相等。$\partial_i$作用在@eq:tlie-killing-euclid上给出$T_{ijk} = -T_{ikj}$。依次使用这两条规则：
$$ T_{ijk} = -T_{ikj} = -T_{kij} = T_{kji} = T_{jki} = -T_{jik} = -T_{ijk} . $$
所以 $T = 0$，且 $DX$ 的每一项在 $U$ 上的导数为 $0$。由于 $U$ 是连通的，$DX$ 是一个常数矩阵 $A$，该矩阵是反对称的。则 $X - A\mathbf{x}$ 的导数为 $0$，因此它是常数 $\mathbf{b}$。反对称矩阵的维数为 $n(n - 1)/2$，且 $n(n - 1)/2 + n = n(n + 1)/2$。
:::

$A\mathbf{x}$的流是$\mathbf{x} \mapsto e^{tA}\mathbf{x}$，且$e^{tA}$是正交矩阵，因为$(e^{tA})^{\mathsf T} = e^{-tA}$。$\mathbf{b}$的流是沿$t\mathbf{b}$的平移。因此，$\mathbb{R}^n$的 Killing 场就是旋转和平移的速度。对于$n = 2$，这个空间的维数是$3$，基为$\partial_x$、$\partial_y$和$-y \, \partial_x + x \, \partial_y$。

## 圆球面

第五章的旋转场$V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$与$S^2$相切。它的流由绕轴$\mathbf{a}$的旋转构成，由@ex:tlie-sphere-isometries可知，这些旋转是圆度量（round metric）的等距变换。因此，由@thm:tlie-invariance可知，每个$V_{\mathbf{a}}$都是$S^2$上的 Killing 场。@fig:tlie-killing-sphere展示了这三个场$L_x$、$L_y$和$L_z$。下一个定理说明不存在其他 Killing 场。

::: theorem thm:tlie-killing-sphere (圆球面（round sphere）的 Killing 场) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
带有圆度量的$S^2$的 Killing 场恰好是满足$\mathbf{a} \in \mathbb{R}^3$的场$V_{\mathbf{a}}$。它们构成维数为$3$的李代数，其括号为$[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$。
:::

::: proof
设$X$是$S^2$上的 Killing 场。由于$S^2$紧致，由@thm:vff-compact-complete可知，它的流$\theta$在$\mathbb{R} \times S^2$上有定义。由@thm:tlie-invariance可知，每个$\theta_t$都是等距变换。

映射$\Phi(r, \mathbf{p}) = r\mathbf{p}$是从$(0, \infty) \times S^2$到$\mathbb{R}^3 \setminus \{\mathbf{0}\}$的微分同胚，其逆为$\mathbf{x} \mapsto (|\mathbf{x}|, \mathbf{x}/|\mathbf{x}|)$。对$\mathbf{v} \in T_{\mathbf{p}}S^2$，它的微分是$d\Phi(s, \mathbf{v}) = s\mathbf{p} + r\mathbf{v}$，且$\mathbf{v} \perp \mathbf{p}$。因此$|s\mathbf{p} + r\mathbf{v}|^2 = s^2 + r^2|\mathbf{v}|^2$，即
$$ \Phi^* \bar{g} = dr^2 + r^2 g . $$
令$\Psi_t(r, \mathbf{p}) = (r, \theta_t(\mathbf{p}))$。则$\Psi_t^*(dr^2 + r^2 g) = dr^2 + r^2 \, \theta_t^* g = dr^2 + r^2 g$。因此，把$r\mathbf{p}$映到$r\theta_t(\mathbf{p})$的映射$\Phi \circ \Psi_t \circ \Phi^{-1}$是$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上$\bar{g}$的等距变换。它们构成场$\tilde{X}(r\mathbf{p}) = r X(\mathbf{p})$的流，所以这个场是$\bar{g}$的 Killing 场。

集合$\mathbb{R}^3 \setminus \{\mathbf{0}\}$是连通的，所以由@prop:tlie-killing-plane得$\tilde{X}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$，其中$A$是反对称的。由定义，$\tilde{X}(2\mathbf{x}) = 2\tilde{X}(\mathbf{x})$，所以$2A\mathbf{x} + \mathbf{b} = 2A\mathbf{x} + 2\mathbf{b}$，且$\mathbf{b} = \mathbf{0}$。每个反对称的$3 \times 3$矩阵都可写成$A\mathbf{x} = \mathbf{a} \times \mathbf{x}$，其中$\mathbf{a}$是某个向量。因此在$S^2$上有$X(\mathbf{p}) = \tilde{X}(\mathbf{p}) = \mathbf{a} \times \mathbf{p}$。映射$\mathbf{a} \mapsto V_{\mathbf{a}}$是线性的且是单射，@prop:vff-rotation-brackets给出括号。
:::

::: figure fig:tlie-killing-sphere {fig=g4-tlie-killing-sphere width=1.0}
圆球面的三个 Killing 场$L_x$、$L_y$和$L_z$。每个场都使球面绕一个轴旋转，并且在轴与球面的两个交点处为$0$。$S^2$的每个 Killing 场都是这三个场的线性组合。
:::

@thm:tlie-killing-sphere的李代数就是旋转群$\mathrm{SO}(3)$的李代数，第12章会研究它。球面具有曲面所能有的最大对称性：@exr:tlie-killing表明，连通$n$维流形的 Killing 场构成的空间维数至多为$n(n + 1)/2$，也就是$\mathbb{R}^n$的维数。当$n = 2$时，这个上界为$3$。

## 两个环面

环面@sec:tlie-metrics上的两个度量具有大小不同的 Killing 代数。@fig:tlie-killing-torus展示了它们的 Killing 场。

::: example ex:tlie-killing-tori (两个环面的 Killing 场)
设$u$和$v$是环面$T^2$上的角度坐标。

1. 在平直环面上，取$g = du^2 + dv^2$时，Killing 场是形如$c_1 \, \partial_u + c_2 \, \partial_v$的场，其中$c_1$和$c_2$是常数。它们构成维数为$2$的空间。
2. 在旋转环面上，取$g = (a + b\cos v)^2 \, du^2 + b^2 \, dv^2$且$a > b > 0$时，Killing 场是形如$c \, \partial_u$的场。它们构成维数为$1$的空间。
:::

::: proof
1. 场$\partial_u$和$\partial_v$具有常数分量，$g$也是如此。由@eq:tlie-killing-equation可知，它们是 Killing 场。反过来，Killing 场$X$在坐标$(u, v)$下的分量是$\mathbb{R}^2$上的光滑函数，并且关于每个变量的周期都是$2\pi$。它们在$\mathbb{R}^2$上满足@eq:tlie-killing-euclid，所以由@prop:tlie-killing-plane得$X = A\mathbf{x} + \mathbf{b}$。周期性给出$A(2\pi\mathbf{e}_i) = \mathbf{0}$，对$i = 1, 2$成立，所以$A = 0$。
2. $g$的分量不依赖于$u$，所以由@eq:tlie-killing-equation可知$\partial_u$是 Killing 场。反过来，设$X$是 Killing 场。它的流由$\mathbb{R}^3$中曲面的等距变换构成。由绝妙定理（@thm:egr-theorema-egregium）可知，这些等距变换保持高斯曲率$K = \cos v/(b(a + b\cos v))$。所以$XK = 0$。其导数是$dK/dv = -a\sin v/(b(a + b\cos v)^2)$，所以$XK = X^v \, dK/dv$，且当$\sin v \ne 0$时$X^v = 0$。由连续性，$X^v = 0$处处成立，且$X = f \, \partial_u$。现在@eq:tlie-killing-equation在$(i, j) = (u, u)$处给出$2(a + b\cos v)^2 \, \partial_u f = 0$，在$(i, j) = (u, v)$处给出$(a + b\cos v)^2 \, \partial_v f = 0$。因此$f$是常数。
:::

::: figure fig:tlie-killing-torus {fig=g4-tlie-killing-torus width=1.0}
两个环面上的 Killing 场。（a）平直环面，画成正方形并对边粘合：常向量场$\partial_u$和$\partial_v$是 Killing 场。（b）旋转环面：$\partial_u$这个场使环面绕其轴旋转，并且除一个常数因子外，它是唯一的 Killing 场。
:::

平直环面的流使每个点沿两个独立方向移动。旋转环面的流只使它绕轴转动，并保持每个圆$v = \text{const}$不变。这与曲率一致：$K$在内圆$v = \pi$上为负，在外圆$v = 0$上为正。球面和两个环面的 Killing 代数的维数$3$、$2$和$1$在等距变换下不变。这给出了第二个证明：环面上的两个度量不是等距的；@exr:tlie-tori-not-isometric则用曲率证明了这一点。

::: check chk:tlie-killing
1. 场$\partial_x$、$x \, \partial_x$、$-y \, \partial_x + x \, \partial_y$和$y \, \partial_x + x \, \partial_y$中，哪些是$\mathbb{R}^2$上$dx^2 + dy^2$的 Killing 场？
2. 圆球面$S^2$的哪些 Killing 场在北极$(0, 0, 1)$处为$0$？
3. $\mathbb{R}^4$的 Killing 场构成的空间的维数是多少？
:::
