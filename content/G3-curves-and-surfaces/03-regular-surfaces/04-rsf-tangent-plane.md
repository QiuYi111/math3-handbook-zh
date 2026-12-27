---
title: 切平面与微分
---

正则曲面的每一点上都有一个切向量平面，即该曲面上经过该点的所有曲线的速度向量的集合。在坐标图中，它由$\mathbf{x}_u$和$\mathbf{x}_v$张成；对于等值集，它是与梯度正交的平面。曲面之间的光滑映射有微分，即切平面之间的线性映射，并且对它成立反函数定理。

## 切向量

表面上的曲线$S$是具有所有值在$S$内的光滑映射$\boldsymbol{\alpha} \colon (-\varepsilon, \varepsilon) \to \mathbb{R}^3$。

::: definition def:rsf-tangent-plane (切平面)
设$S$是正则曲面，$\mathbf{p} \in S$。如果对$S$上的一条曲线$\boldsymbol{\alpha}$，有$\boldsymbol{\alpha}(0) = \mathbf{p}$，且$\mathbf{w} = \boldsymbol{\alpha}'(0)$，那么向量$\mathbf{w} \in \mathbb{R}^3$是$S$在点$\mathbf{p}$处的[切向量]{.idx}。点$\mathbf{p}$处的切向量的全体称为**切平面**$T_{\mathbf{p}}S$。
:::

::: lean def:rsf-tangent-plane
:::

这就是N2中的切空间（@def:tangent-space-level-set），只是把$C^1$类曲线换成了光滑曲线。下一个定理说明“平面”这个名称是对的。

::: theorem thm:rsf-tangent-plane (坐标图中的切平面) {lean="none: this library has only the inclusion of the image of the differential in the tangent plane, not the equality"}
设$\mathbf{x} \colon U \to S$为一参数化映射，且$\mathbf{x}(\mathbf{q}) = \mathbf{p}$。则$T_{\mathbf{p}}S = d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2)$，即过$\mathbf{0}$、由$\mathbf{x}_u(\mathbf{q})$和$\mathbf{x}_v(\mathbf{q})$张成的平面。它与坐标图的选择无关。
:::

::: proof
取$(a, b) \in \mathbb{R}^2$。曲线$\boldsymbol{\alpha}(t) = \mathbf{x}(\mathbf{q} + t(a, b))$对小的$t$有定义，位于$S$上，由链式法则得$\boldsymbol{\alpha}'(0) = a\,\mathbf{x}_u + b\,\mathbf{x}_v$。因此$d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2) \subseteq T_{\mathbf{p}}S$。

反之，设$\boldsymbol{\alpha}$是$S$上的曲线，且$\boldsymbol{\alpha}(0) = \mathbf{p}$。取@lem:rsf-smooth-inverse中的邻域$W$和映射$\mathbf{G}$。当$t$很小时，点$\boldsymbol{\alpha}(t)$在$W \cap S$中，因此$\boldsymbol{\beta}(t) = \mathbf{G}(\boldsymbol{\alpha}(t))$是$U$中的光滑曲线，且$\mathbf{x}(\boldsymbol{\beta}(t)) = \boldsymbol{\alpha}(t)$。若$\boldsymbol{\beta}(t) = (u(t), v(t))$，则由链式法则可得
$$ \boldsymbol{\alpha}'(0) = u'(0)\,\mathbf{x}_u(\mathbf{q}) + v'(0)\,\mathbf{x}_v(\mathbf{q}) \in d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2) . $$ {#eq:rsf-velocity}
$T_{\mathbf{p}}S$的定义没有用到坐标图，所以每个坐标图给出的都是同一个平面。
:::

@fig:rsf-tangent-plane画出了曲面上的一条曲线以及它在切平面中的速度。证明中的曲线$\boldsymbol{\beta} = (u(t), v(t))$是曲线$\boldsymbol{\alpha}$在坐标中的表示，而@eq:rsf-velocity说明它的速度在$T_{\mathbf{p}}S$的基$\mathbf{x}_u$、$\mathbf{x}_v$下的坐标为$(u'(0), v'(0))$。仿射平面$\mathbf{p} + T_{\mathbf{p}}S$是在$\mathbf{p}$处与$S$相切的平面。它也是 N2 中函数图象的切平面，也是曲面片的@def:surf-tangent-plane。

::: figure fig:rsf-tangent-plane {fig=g3-rsf-tangent-plane width=0.75}
点$\mathbf{p}$附近的马鞍面$z = (x^2 - y^2)/2$、其上过$\mathbf{p}$的曲线$\boldsymbol{\alpha}$、速度$\boldsymbol{\alpha}'(0)$，以及由向量$\mathbf{x}_u$和$\mathbf{x}_v$张成的切平面$\mathbf{p} + T_{\mathbf{p}}S$。
:::

::: corollary cor:rsf-level-tangent (等值集的切平面)
设$S = F^{-1}(c)$如@thm:rsf-level-set中所示。则对每个满足$\mathbf{p} \in S$的点，有$T_{\mathbf{p}}S = \nabla F(\mathbf{p})^{\perp}$。
:::

::: proof
对于$S$上过$\mathbf{p}$的曲线$\boldsymbol{\alpha}$，对所有$t$都有$F(\boldsymbol{\alpha}(t)) = c$，因此$\nabla F(\mathbf{p}) \cdot \boldsymbol{\alpha}'(0) = 0$。所以$T_{\mathbf{p}}S \subseteq \nabla F(\mathbf{p})^\perp$。因为$\nabla F(\mathbf{p}) \ne \mathbf{0}$，两者都是平面，所以它们相等。这也就是@prop:tangent-space-kernel。
:::

::: lean cor:rsf-level-tangent
:::

与$T_{\mathbf{p}}S$正交的单位向量称为$S$在$\mathbf{p}$处的单位法向量。共有两个，在坐标图中它们是
$$ \pm \frac{\mathbf{x}_u \times \mathbf{x}_v}{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert} . $$ {#eq:rsf-unit-normal}
对于等值集，它们是$\pm \nabla F/\lVert \nabla F \rVert$。在球面$S^2$上，$\mathbf{p}$处的单位法向量是$\pm\mathbf{p}$，因为$\nabla(x^2 + y^2 + z^2) = 2\mathbf{p}$，且$T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$。

## 光滑映射的微分

::: definition def:rsf-differential (微分)
设$\boldsymbol{\varphi} \colon A \to S_2$是正则曲面$S_1$的开集$A$上的光滑映射，并设$\mathbf{p} \in A$。映射在$\mathbf{p}$处的**微分**是映射$d\boldsymbol{\varphi}_{\mathbf{p}} \colon T_{\mathbf{p}}S_1 \to T_{\boldsymbol{\varphi}(\mathbf{p})}S_2$，其中
$$ d\boldsymbol{\varphi}_{\mathbf{p}}(\boldsymbol{\alpha}'(0)) = (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) $$
对$S_1$上每条满足$\boldsymbol{\alpha}(0) = \mathbf{p}$的曲线$\boldsymbol{\alpha}$，
:::

::: lean def:rsf-differential
:::

::: proposition prop:rsf-differential (微分是线性映射)
微分是良定义的，而且是线性的。设$\mathbf{x}$是$\mathbf{p}$处的坐标图，$\mathbf{y}$是$\boldsymbol{\varphi}(\mathbf{p})$处的坐标图，并令$\boldsymbol{\psi} = \mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$。那么在基$\mathbf{x}_u, \mathbf{x}_v$和基$\mathbf{y}_u, \mathbf{y}_v$下，$d\boldsymbol{\varphi}_{\mathbf{p}}$的矩阵是$D\boldsymbol{\psi}$在$\mathbf{x}^{-1}(\mathbf{p})$处的雅可比矩阵。
:::

::: proof
在$t = 0$附近写成$\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$，其中$\boldsymbol{\beta}$如@thm:rsf-tangent-plane的证明中那样。于是$\boldsymbol{\varphi} \circ \boldsymbol{\alpha} = \mathbf{y} \circ \boldsymbol{\psi} \circ \boldsymbol{\beta}$，由链式法则得
$$ (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) = d\mathbf{y}\big( D\boldsymbol{\psi}\,\boldsymbol{\beta}'(0) \big) . $$
由@eq:rsf-velocity，向量$\boldsymbol{\beta}'(0)$是$\boldsymbol{\alpha}'(0)$在基$\mathbf{x}_u, \mathbf{x}_v$下的坐标向量。因此右端只依赖于$\boldsymbol{\alpha}'(0)$，它就是矩阵$D\boldsymbol{\psi}$所定义的线性映射作用于该向量的结果。
:::

若$\boldsymbol{\varphi}$是$\mathbb{R}^3$的开集上的光滑映射$\boldsymbol{\Phi}$的限制，则$(\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) = D\boldsymbol{\Phi}(\mathbf{p})\,\boldsymbol{\alpha}'(0)$。因此$d\boldsymbol{\varphi}_{\mathbf{p}}$是矩阵$D\boldsymbol{\Phi}(\mathbf{p})$在$T_{\mathbf{p}}S_1$上的限制。对于球面的旋转$R$，$dR_{\mathbf{p}}$在$\mathbf{p}^\perp$上就是$R$本身，并把$\mathbf{p}^\perp$映到$(R\mathbf{p})^\perp$上。定义在$S$上的光滑函数$f$是到直线的光滑映射，而$df_{\mathbf{p}} \colon T_{\mathbf{p}}S \to \mathbb{R}$是线性形式。链式法则成立：$d(\boldsymbol{\psi} \circ \boldsymbol{\varphi})_{\mathbf{p}} = d\boldsymbol{\psi}_{\boldsymbol{\varphi}(\mathbf{p})} \circ d\boldsymbol{\varphi}_{\mathbf{p}}$，因为两边都把$\boldsymbol{\alpha}'(0)$映为$(\boldsymbol{\psi} \circ \boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0)$。

::: example ex:rsf-height (球面上的高度函数)
设$h(x, y, z) = z$定义在$S^2$上。则$dh_{\mathbf{p}}(\mathbf{w}) = w_3$，即$\mathbf{w} \in \mathbf{p}^\perp$的第三个坐标。它恰好是零映射，当且仅当$\mathbf{p}^\perp$是平面$z = 0$，也就是在南北两极$\pm\mathbf{n}$处。这两点正是$h$取得最大值和最小值的地方。同样的论证表明：曲面上的光滑函数如果在某点取局部极值，则在该点有$df_{\mathbf{p}} = 0$。
:::

## 曲面上的反函数定理

如果光滑映射$\boldsymbol{\varphi}$把$S_1$的一个开集$A_1 \ni \mathbf{p}$微分同胚地映到$S_2$的一个开集上，那么称它在$\mathbf{p}$处是局部微分同胚。这样，N2中的局部微分同胚就推广到从$\mathbb{R}^n$的开集到曲面的情形。

::: theorem thm:rsf-inverse-function (曲面上的反函数定理)
设$\boldsymbol{\varphi} \colon A \to S_2$在$S_1$的开集$A$上光滑，并假设$d\boldsymbol{\varphi}_{\mathbf{p}}$是同构。则$\boldsymbol{\varphi}$在$\mathbf{p}$处是局部微分同胚。
:::

::: proof
在$\mathbf{p}$处的坐标图$\mathbf{x}$和$\boldsymbol{\varphi}(\mathbf{p})$处的坐标图$\mathbf{y}$中，由@prop:rsf-differential知，局部表示$\boldsymbol{\psi}$在$\mathbf{q} = \mathbf{x}^{-1}(\mathbf{p})$处的雅可比矩阵可逆。由 N2 的反函数定理，它把开集$U_1 \ni \mathbf{q}$微分同胚地映到开集$V_1$上。于是$\boldsymbol{\varphi} = \mathbf{y} \circ \boldsymbol{\psi} \circ \mathbf{x}^{-1}$把$S_1$的开集$\mathbf{x}(U_1)$映到$S_2$的开集$\mathbf{y}(V_1)$上，且其逆映射$\mathbf{x} \circ \boldsymbol{\psi}^{-1} \circ \mathbf{y}^{-1}$是光滑的，因为它的局部表示是$\boldsymbol{\psi}^{-1}$。
:::

::: check chk:rsf-tangent-plane
1. 求双曲面$x^2 + y^2 - z^2 = 1$在点$\mathbf{p} = (1, 1, 1)$处的$T_{\mathbf{p}}S$。
2. 设 $\boldsymbol{\varphi}(\mathbf{p}) = -\mathbf{p}$在 $S^2$上。$d\boldsymbol{\varphi}_{\mathbf{p}}$是什么？$\boldsymbol{\varphi}$处处是局部微分同胚吗？
3. 对于由$f$定义的图象，证明$T_{\mathbf{p}}S$由$(1, 0, f_x)$和$(0, 1, f_y)$张成。
:::
