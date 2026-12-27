---
title: 切向量作为速度
---

在定义流形上的切向量之前，我们先看一个已经知道答案的情形。球面$S^2$位于$\mathbb{R}^3$中，N2 通过曲线的速度定义了它的切空间。本节计算这个空间，然后追问：切向量到底做了什么？哪些事情不必借助$\mathbb{R}^3$就能说清楚？

## 球面上曲线的速度

N2 说，向量$\mathbf{v} \in \mathbb{R}^3$在$\mathbf{p}$处与$S^2$相切，是指它是$S^2$中一条满足$\boldsymbol{\gamma}(0) = \mathbf{p}$的曲线$\boldsymbol{\gamma}$在$\boldsymbol{\gamma}'(0)$处的速度。这些向量构成水平集的切空间$T_{\mathbf{p}}S^2$（@def:tangent-space-level-set）。

::: example ex:tgt-sphere-velocities (球面的切平面)
设 $\mathbf{p} \in S^2$。则 $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp = \{ \mathbf{v} \in \mathbb{R}^3 : \mathbf{p} \cdot \mathbf{v} = 0 \}$。

首先，每个速度都与$\mathbf{p}$正交。如果$\boldsymbol{\gamma}$是$S^2$中的曲线，则$\boldsymbol{\gamma}(t) \cdot \boldsymbol{\gamma}(t) = 1$对所有$t$成立。在$0$处的导数得到$2\boldsymbol{\gamma}(0) \cdot \boldsymbol{\gamma}'(0) = 0$，因此$\mathbf{p} \cdot \boldsymbol{\gamma}'(0) = 0$。

其次，每一个$\mathbf{v} \perp \mathbf{p}$都是一个速度。对于$\mathbf{v} = \mathbf{0}$，取常曲线。对于$\mathbf{v} \ne \mathbf{0}$，取大圆。
$$ \boldsymbol{\gamma}(t) = \cos(t \lVert \mathbf{v} \rVert) \, \mathbf{p} + \sin(t \lVert \mathbf{v} \rVert) \, \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert} $$ {#eq:tgt-great-circle}
该大圆位于$S^2$中，因为$\mathbf{p}$和$\mathbf{v}/\lVert \mathbf{v} \rVert$是正交归一的。它有$\boldsymbol{\gamma}(0) = \mathbf{p}$和$\boldsymbol{\gamma}'(0) = \lVert \mathbf{v} \rVert \, \mathbf{v}/\lVert \mathbf{v} \rVert = \mathbf{v}$。
:::

所以，$S^2$在$\mathbf{p}$处的切空间是一个经过$\mathbf{0}$的平面，它的平移$\mathbf{p} + \mathbf{p}^\perp$在$\mathbf{p}$处与球面相切。@fig:tgt-velocities画出了经过同一点的三条曲线及其速度。许多曲线可以有相同的速度：大圆、小圆和一条弯曲的曲线都可能从$\mathbf{p}$出发，具有相同的$\mathbf{v}$。切向量只保留曲线的一阶行为。

::: figure fig:tgt-velocities {fig=g4-tgt-velocities width=0.9}
过$S^2$上点$\mathbf{p}$的三条曲线：一个大圆、一条纬线圈和第三条绕行的曲线。它们在$\mathbf{p}$处的速度位于平面$\mathbf{p}^\perp$中，该平面画在$\mathbf{p}$处。大圆和第三条曲线以相同的速度离开$\mathbf{p}$。
:::

同样的证明对$S^n \subseteq \mathbb{R}^{n+1}$也成立。这是 N2 中@prop:tangent-space-kernel的一个例子：$S^n$是$g(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$的水平集$g = 1$，并且$\ker Dg(\mathbf{p}) = \ker (2\mathbf{p}^{\mathsf T}) = \mathbf{p}^\perp$。

## 速度对函数的影响

速度可以对函数求导。设$f$在包含$S^2$的$\mathbb{R}^3$的某个开集上光滑，$\boldsymbol{\gamma}$是$S^2$中的一条曲线，满足$\boldsymbol{\gamma}(0) = \mathbf{p}$和$\boldsymbol{\gamma}'(0) = \mathbf{v}$。由链式法则，
$$ \frac{d}{dt} f\big( \boldsymbol{\gamma}(t) \big) \Big|_{t = 0} = \nabla f(\mathbf{p}) \cdot \mathbf{v} = D_{\mathbf{v}} f(\mathbf{p}) , $$ {#eq:tgt-velocity-derivative}
$f$在$\mathbf{p}$点沿$\mathbf{v}$（@def:directional-derivative）的方向导数。这个数值仅依赖于$\mathbf{v}$，而不依赖于曲线。它也仅依赖于$f$在球面上的值：在$S^2$上取值相同的两个函数，其沿$S^2$中每条曲线的方向导数相同。

::: example ex:tgt-height-velocity (沿曲线的高函数)
取$f(x, y, z) = z$以及赤道上的点$\mathbf{p} = (1, 0, 0)$。对于$\mathbf{v} = (0, a, b) \in \mathbf{p}^\perp$，@eq:tgt-velocity-derivative给出$D_{\mathbf{v}} f(\mathbf{p}) = b$。函数$g(x, y, z) = z + x^2 + y^2 + z^2 - 1$在$S^2$上与$f$取值相同，在$\nabla g(\mathbf{p}) \cdot \mathbf{v} = (2, 0, 1) \cdot (0, a, b) = b$上也是如此。但沿不是切方向的$\mathbf{w} = (1, 0, 0)$，$f$和$g$的导数分别为$0$和$2$。
:::

所以，在$\mathbf{p}$处的切向量$\mathbf{v}$给出一个映射$f \mapsto D_{\mathbf{v}} f(\mathbf{p})$，作用于$S^2$上的光滑函数。这个映射有两个性质：它关于$f$是线性的；它满足乘积法则
$$ D_{\mathbf{v}}(fg)(\mathbf{p}) = f(\mathbf{p}) \, D_{\mathbf{v}} g(\mathbf{p}) + g(\mathbf{p}) \, D_{\mathbf{v}} f(\mathbf{p}) . $$ {#eq:tgt-product-rule}
不同的向量对应不同的映射：坐标函数$x^i$在$S^2$上的限制，沿$\mathbf{v}$的导数为$v^i$，因此该映射恢复了$\mathbf{v}$的每一个坐标。

## 项目平面的问题

现在尝试对$\mathbb{R}P^2$做同样的事情。它的点是$\mathbb{R}^3$中经过$\mathbf{0}$的直线，且它并未被当作任何$\mathbb{R}^N$的子集给出。曲线$\gamma \colon (-\delta, \delta) \to \mathbb{R}P^2$作为向量没有导数$\gamma'(0)$，因为其点之间无法在向量空间中相减。我们可以选取一个坐标图，并使用$\varphi \circ \gamma$在$\mathbb{R}^2$中的速度。但此时答案依赖于坐标图，我们必须说明它在不同坐标图之间的变化情况。

有三条出路，三者在书中都出现过。

1. *坐标图中的速度。* 切向量是一类经过$p$的曲线，它们在某个坐标图中速度相同，因而在所有坐标图中速度都相同。这与直观图像最接近。
2. *坐标图中的向量。* 切向量是这样一条规则：它给每个在$p$处的坐标图$\varphi$指定一个向量$\mathbf{v}_\varphi \in \mathbb{R}^n$，并满足$\mathbf{v}_\psi = D(\psi \circ \varphi^{-1})(\varphi(p)) \, \mathbf{v}_\varphi$。这是物理书中的定义。
3. *导子。* 切向量是作用在光滑函数上的线性映射，在$p$处满足乘积法则@eq:tgt-product-rule。它只用到$C^\infty(M)$，不用坐标图，也不用曲线。

我们采用第三种途径，正如 Chevalley 所做的那样@chevalley1946，因为它不需要做任何选择。@sec:tgt-derivations定义了导子，并证明它们构成维数为$n$的向量空间。@sec:tgt-differential接着说明另外两条途径给出的是同一个空间。曲线的每个速度都是导子，而每个导子在每个坐标图中都有一个向量，按第二条途径的规则变化。对于$S^2$，我们得到平面$\mathbf{p}^\perp$。

::: check chk:tgt-velocities
1. 求圆 $x^2 + y^2 = 1$ 在 $(0, 1)$ 处的切空间，以及该点处速度为 $(3, 0)$ 的曲线。
2. 计算 $D_{\mathbf{v}} f(\mathbf{p})$ 对于 $f(x, y, z) = xy$、$\mathbf{p} = (0, 0, 1)$ 和 $\mathbf{v} = (1, 2, 0)$ 的值。$f(x, y, z) = xyz$ 的答案相同吗？
3. 设$\mathbf{p} \in S^2$，设$\mathbf{v} \in \mathbf{p}^\perp$为单位向量。@eq:tgt-great-circle在$t = 0$处的二阶导数是多少？
:::
