---
title: 微分
---

## 态射对应的线性映射

设$\varphi : X \to Y$是拟射影簇之间的态射，满足$\varphi(p) = q$。拉回$\varphi^* : \mathcal{O}_{Y,q} \to \mathcal{O}_{X,p}$把在$q$处为 0 的函数映成在$p$处为 0 的函数。因此它把$\mathfrak{m}_q$映入$\mathfrak{m}_p$，把$\mathfrak{m}_q^2$映入$\mathfrak{m}_p^2$，从而给出线性映射$\mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$。

::: definition def:tspc-differential (微分) {lean="none: this library has only the matrix of partial derivatives as a linear map, not the map between the tangent spaces of the varieties"}
**态射的微分**：态射$\varphi : X \to Y$在点$p$处的微分是线性映射$d_p\varphi : T_pX \to T_{\varphi(p)}Y$，它与$\varphi^*$上的映射$\mathfrak{m}_{\varphi(p)}/\mathfrak{m}_{\varphi(p)}^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$互为对偶。对推导来说，它就是$D \mapsto D \circ \varphi^*$。
:::

在坐标下就得到通常的矩阵。设$X \subseteq \mathbb{A}^m$和$Y \subseteq \mathbb{A}^n$都是仿射的，并设$\varphi = (\varphi_1, \dots, \varphi_n)$，其坐标由多项式$\varphi_j$给出。推导$D_v$把坐标$y_j$的拉回$\varphi_j$映为$d_p\varphi_j(v)$。所以
$$ d_p\varphi(v) = \big( d_p\varphi_1(v), \dots, d_p\varphi_n(v) \big) = \left( \frac{\partial \varphi_j}{\partial x_i}(p) \right) v . $$ {#eq:tspc-jacobian}
由定义可知，这个向量属于$T_{\varphi(p)}Y$，并且换一组多项式$\varphi_j$，在$T_pX$上得到的映射相同。当$Y = \mathbb{A}^1$而$f$是多项式时，由@eq:tspc-linear-part又可得到$d_pf$。

::: proposition prop:tspc-chain (链式法则) {lean="none: the Lean files define the differential of a list of polynomials, but Mathlib has no differential of a morphism of varieties on tangent spaces, which the chain rule needs"}
设$\varphi : X \to Y$和$\psi : Y \to Z$为态射，$p \in X$。则
$$ d_p(\psi \circ \varphi) = d_{\varphi(p)}\psi \circ d_p\varphi . $$
恒等映射的微分：簇$X$上恒等映射的微分，就是$T_pX$上的恒等映射。如果$\varphi$是同构，那么$d_p\varphi$也是同构。常值映射的微分是零映射$0$。
:::

证明很短，且它是@exr:tspc-chain。对于闭子集的包含，微分是上一节中$T_pY \subseteq T_pX$的包含。

::: proposition prop:tspc-product (乘积的切空间) {lean="none: Mathlib has no product of affine varieties with its ideal, so the tangent space of a product has no statement there"}
设$p \in X$和$q \in Y$。两个投影的微分给出同构
$$ T_{(p,q)}(X \times Y) \cong T_pX \times T_qY . $$
:::

当$X \subseteq \mathbb{A}^m$和$Y \subseteq \mathbb{A}^n$时，这个同构就是$k^{m + n}$的子空间之间的相等。证明见@exr:tspc-product。

## 纤维

设$F = \varphi^{-1}(q)$为通过$p$的纤维。在$F$上，该映射是常数。它的微分对$T_pF$做了什么？

::: proposition prop:tspc-fibre (纤维的切空间) {lean="none: Mathlib has no differential of a morphism of varieties and no ideal of a fibre, so this inclusion has no statement there"}
设$\varphi : X \to Y$是态射，且$p \in X$、$F = \varphi^{-1}(\varphi(p))$。则$T_pF \subseteq \ker d_p\varphi$。
:::

::: proof
设$i : F \to X$为包含映射。映射$\varphi \circ i$是常值的。因此由@prop:tspc-chain可知，其微分$d_p\varphi \circ d_pi$为$0$，包含映射$d_pi$的像为$T_pF$。
:::

两个空间不必相等。纤维是一个代数簇，因此在其上的所有消失函数都属于它的理想，而不仅限于来自$Y$的函数的拉回。

::: example ex:tspc-fibre (纤维与核)
- 设$\varphi : \mathbb{A}^1 \to \mathbb{A}^1$，映射$t \mapsto t^2$。过$0$的纤维就是点$0$，所以$T_0F = 0$。$d_0\varphi$的矩阵在$t = 0$处是$(2t)$，也就是$0$。因此核是全体常数$k$。
- 设 $\operatorname{char} k = p > 0$。弗罗贝尼乌斯映射 $\mathbb{A}^1 \to \mathbb{A}^1$、$t \mapsto t^p$ 是一个双射。它的每一纤维都是一个点。但 $d(t^p) = pt^{p - 1} = 0$，因此其微分在每一点处为 $0$。这是它不是同构的另一个证明（参见 @ex:avar-frobenius）。
- 设 $\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $(x, y) \mapsto xy$。过 $0$ 的纤维是两条坐标轴的并集。在原点处其切空间为 $k^2$，且为 $d_0\varphi = 0$。此处两个空间相等。
:::

在特征$0$下，第一种情形是特殊的：在一般点$q$处，纤维与核一致（@thm:tspc-generic-smooth）。

微分也说明了曲线的参数化方式。设 $\operatorname{char} k \ne 2$。映射 $t \mapsto (t^2 - 1, t^3 - t)$将点映射到节点 $y^2 = x^2 + x^3$，且 $t = 1$与 $t = -1$都映射到原点。其在 $t$处的微分为列向量 $(2t, 3t^2 - 1)$。在 $t = 1$处，它是 $(2, 2)$，在 $t = -1$处是 $(-2, 2)$。这些是图 @ex:tspc-orders中两条交叉弧的方向，它们共同张成 $T_0X = k^2$。

::: check chk:tspc-differential
1. 求$\mathbb{A}^2 \to \mathbb{A}^2$、$(x, y) \mapsto (x, xy)$在每一点的微分。将其核与纤维的切空间比较。
2. 设$\varphi : X \to Y$是一个态射，$p \in X$满足$d_p\varphi$不是单射。$\varphi$能否是映射到$Y$的一个闭子集上的同构？
3. 映射 $\mathrm{SL}_n(k) \to \mathrm{SL}_n(k)$、$A \mapsto A^2$在单位矩阵 $E$处可微。求其微分。
:::
