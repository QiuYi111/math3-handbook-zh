---
title: 刚体运动
---

弯曲的导线无论放在桌面上何处，或如何旋转，看起来都一样。因此，描述其形状的曲率和扭率，在导线移动时不应改变。本节将移动过程精确化，并验证这一说法。它还发现了一个例外：镜面保持曲率不变，但会改变扭率的符号，因为镜面会将右旋螺钉变为左旋螺钉。

## 空间的刚体运动

在 S12 中，如果一个平面映射保持任意两点间的距离（@def:mov-rigid），就称它为刚体运动。同样的定义适用于空间：若对一切$\mathbf{x}, \mathbf{y}$，都有$\lVert M(\mathbf{x}) - M(\mathbf{y}) \rVert = \lVert \mathbf{x} - \mathbf{y} \rVert$，则称映射$M : \mathbb{R}^3 \to \mathbb{R}^3$为刚体运动。平面内的旋转、平移和反射都是刚体运动，它们的任意复合也是刚体运动。

::: proposition prop:scv-rigid-form (刚体运动的形式)
映射$M : \mathbb{R}^3 \to \mathbb{R}^3$是刚体运动，当且仅当存在正交矩阵$Q$和向量$\mathbf{b}$，使$M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$成立。矩阵$Q$和向量$\mathbf{b}$都是唯一的。
:::

::: proof
若$M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$，则$M(\mathbf{x}) - M(\mathbf{y}) = Q(\mathbf{x} - \mathbf{y})$，并且由@prop:orthogonal-matrix，$Q$保持长度。

反过来，设$M$为刚体运动，令$\mathbf{b} = M(\mathbf{0})$，并令$F(\mathbf{x}) = M(\mathbf{x}) - \mathbf{b}$。那么$F$保持距离，且$F(\mathbf{0}) = \mathbf{0}$，所以$\lVert F(\mathbf{x}) \rVert = \lVert \mathbf{x} \rVert$。展开两边的$\lVert F(\mathbf{x}) - F(\mathbf{y}) \rVert^2 = \lVert \mathbf{x} - \mathbf{y} \rVert^2$，消去平方长度，得到$F(\mathbf{x}) \cdot F(\mathbf{y}) = \mathbf{x} \cdot \mathbf{y}$。因此标准基向量$\mathbf{f}_i = F(\mathbf{e}_i)$构成一组标准正交基，以$\mathbf{f}_1, \mathbf{f}_2, \mathbf{f}_3$为列向量的矩阵$Q$是正交矩阵。对每个$\mathbf{x}$，$F(\mathbf{x})$在这组基下的坐标是$F(\mathbf{x}) \cdot \mathbf{f}_i = \mathbf{x} \cdot \mathbf{e}_i = x_i$。所以$F(\mathbf{x}) = \sum x_i\mathbf{f}_i = Q\mathbf{x}$。唯一性：由$\mathbf{b} = M(\mathbf{0})$得$Q\mathbf{x} = M(\mathbf{x}) - \mathbf{b}$对所有$\mathbf{x}$成立。
:::

::: lean prop:scv-rigid-form
:::

由@prop:orth-matrix-group，$\det Q = \pm 1$。这个符号将刚体运动分为两类。

::: definition def:scv-rigid-motion (刚体运动的恰当形式与不恰当形式)
若$\det Q = 1$且$\det Q = -1$，则$\mathbb{R}^3$的刚体运动$M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$称为**恰当刚体运动**，或称为**不恰当刚体运动**。
:::

::: lean def:scv-rigid-motion
:::

平移和旋转是正常运动。关于平面$x = 0$的反射$(x, y, z) \mapsto (-x, y, z)$是不正常运动，映射$\mathbf{x} \mapsto -\mathbf{x}$也是，因为$\det(-I) = (-1)^3$。由行列式的乘积法则，两个正常运动的复合或两个不正常运动的复合都是正常运动。在@exr:scv-rigid-matrix中，你可以找到把一个标架变成另一个标架的刚体运动。

## 正交矩阵下的叉积

旋转把两个向量的叉积变成它们像的叉积。反射则使其反向，因为叉积依赖于空间的定向。

::: lemma lem:scv-cross-orthogonal (叉积与正交矩阵)
对于正交$3 \times 3$矩阵$Q$和向量$\mathbf{u}, \mathbf{v}$，
$$ Q\mathbf{u} \times Q\mathbf{v} = (\det Q)\, Q(\mathbf{u} \times \mathbf{v}) . $$
:::

::: proof
设$\mathbf{w}$为任一向量。三重积是一个行列式（@prop:triple-product），因此由乘积法则可得
$$ (Q\mathbf{u} \times Q\mathbf{v}) \cdot Q\mathbf{w} = \det(Q\mathbf{u}, Q\mathbf{v}, Q\mathbf{w}) = \det Q \, \det(\mathbf{u}, \mathbf{v}, \mathbf{w}) = (\det Q)\,(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{w} . $$
由于$Q$保持点积，右边是$(\det Q)\, Q(\mathbf{u} \times \mathbf{v}) \cdot Q\mathbf{w}$。因此，引理中的两个向量与每一个向量$Q\mathbf{w}$的点积相同。当$\mathbf{w}$遍历$\mathbb{R}^3$时，$Q\mathbf{w}$也遍历，而具有相同点积的两个向量是相等的。
:::

::: lean lem:scv-cross-orthogonal
:::

## 曲率与挠率的不变性

::: proposition prop:scv-invariance (刚体运动下的曲率与挠率)
设$\boldsymbol{\gamma}$为一类$C^3$的正则曲线，且具有$\kappa > 0$，设$M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$为刚体运动，且$\tilde{\boldsymbol{\gamma}} = M \circ \boldsymbol{\gamma}$。则$\tilde{\boldsymbol{\gamma}}$具有与$\boldsymbol{\gamma}$相同的速率和相同的曲率，其挠率为$\tilde\tau = (\det Q)\,\tau$，其框架为
$$ \tilde{\mathbf{T}} = Q\mathbf{T} , \qquad \tilde{\mathbf{N}} = Q\mathbf{N} , \qquad \tilde{\mathbf{B}} = (\det Q)\,Q\mathbf{B} . $$
:::

::: proof
对$k = 1, 2, 3$，导数为$\tilde{\boldsymbol{\gamma}}^{(k)} = Q\boldsymbol{\gamma}^{(k)}$，因为$\mathbf{b}$是常向量。因此$\lVert \tilde{\boldsymbol{\gamma}}' \rVert = \lVert \boldsymbol{\gamma}' \rVert$；由@lem:scv-cross-orthogonal得$\tilde{\boldsymbol{\gamma}}' \times \tilde{\boldsymbol{\gamma}}'' = (\det Q)\,Q(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'')$，它是长度相同的向量。挠率公式中的行列式得到因子$\det Q$。再由@eq:scv-frame-any和@eq:scv-kappa-tau-any可得全部结论，并且$\tilde{\mathbf{N}} = \tilde{\mathbf{B}} \times \tilde{\mathbf{T}} = (\det Q)^2\, Q(\mathbf{B} \times \mathbf{T}) = Q\mathbf{N}$。
:::

::: lean prop:scv-invariance
:::

::: example ex:scv-mirror-helix (螺线的镜像)
反射$(x, y, z) \mapsto (-x, y, z)$把满足$c > 0$的螺线$(r\cos t, r\sin t, ct)$变为$(-r\cos t, r\sin t, ct)$。由@prop:scv-invariance，其曲率为$r/(r^2 + c^2)$，挠率为$-c/(r^2 + c^2) < 0$。从上方看，新螺线在上升时顺时针旋转：它是左旋螺纹。@fig:scv-rigid展示了一条螺线，以及它的一个旋转副本和一个镜像副本。
:::

::: figure fig:scv-rigid {fig=g3-scv-rigid width=0.85}
一条螺线（中），它在恰当刚体运动下的像（右），以及它关于平面的反射像（左，平面用虚线表示）。前两个的挠率相同。镜像反向旋转，挠率也相反。
:::

所以$\kappa$是取决于曲线形状的性质，而$\tau$同时取决于曲线形状和空间定向。挠率也不依赖于曲线的走向。若$\tilde{\boldsymbol{\beta}}(s) = \boldsymbol{\beta}(-s)$，则$\tilde{\mathbf{T}} = -\mathbf{T}$、$\tilde{\mathbf{N}} = \mathbf{N}$、$\tilde{\mathbf{B}} = -\mathbf{B}$，并且$\tilde{\mathbf{B}}' = \mathbf{B}'(-s) = -\tau\mathbf{N}$表明$\tilde\tau = \tau$。螺线从两端看都是右旋的，就像螺钉一样。

::: check chk:scv-rigid-motions
1. 映射$(x, y, z) \mapsto (y, x, z)$是恰当刚体运动还是不恰当刚体运动？那么$(x, y, z) \mapsto (-x, -y, z + 1)$呢？
2. 设映射$M$对所有$\mathbf{x}$都满足$\lVert M(\mathbf{x}) \rVert = \lVert \mathbf{x} \rVert$。它一定是刚体运动吗？
3. 不经过计算，求曲线$(-t, t^2, t^3)$在$t = 0$处的挠率。
:::
