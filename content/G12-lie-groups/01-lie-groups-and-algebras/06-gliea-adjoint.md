---
title: 伴随表示
---

A9给出了李代数的映射$\operatorname{ad} X = [X, \cdot\,]$（@prop:lalg-adjoint）。这里新出现的是它所属群的映射。它把关于$G$中乘积的问题转化为$\mathfrak{g}$上的线性代数问题。

对于$g \in G$设$C_g(h) = ghg^{-1}$。这是$G$的一个自同构，且它固定$e$。

::: definition def:gliea-adjoint (李群的伴随表示) {lean="none: Mathlib has the Lie algebra of a Lie group, but not the adjoint representation"}
**李群的伴随表示**$G$是映射$\operatorname{Ad} \colon G \to GL(\mathfrak{g})$，其中$\operatorname{Ad}(g) = d(C_g)_e$。
:::

对于矩阵群，$C_g$是线性映射的限制，因此$\operatorname{Ad}(g)X = gXg^{-1}$。

::: example ex:gliea-ad-so3 (旋转)
设$R \in SO(3)$和$\mathbf{w} \in \mathbb{R}^3$。对每个$\mathbf{v}$，$R\hat{\mathbf{w}}R^{-1}\mathbf{v} = R(\mathbf{w} \times R^{-1}\mathbf{v}) = (R\mathbf{w}) \times \mathbf{v}$，因为$R$保持叉积。所以$\operatorname{Ad}(R)\hat{\mathbf{w}} = (R\mathbf{w})^\wedge$。在$\mathfrak{so}(3) = \mathbb{R}^3$上，$\operatorname{Ad}(R)$就是$R$本身。如果$\hat{\mathbf{w}}$生成绕某轴的转动，那么$\operatorname{Ad}(R)\hat{\mathbf{w}}$生成绕旋转后的轴的转动（@fig:gliea-adjoint）。
:::

::: figure fig:gliea-adjoint {fig=g12-gliea-adjoint width=1.0}
$SO(3)$的伴随表示。(a) 向量$\mathbf{w}$以及一个圆，绕$\mathbf{w}$的转动使圆上的点移动。(b) 绕竖直轴旋转$R$角度$70^\circ$后的同一情形。向量变成$R\mathbf{w}$，绕它的转动是$R \, e^{t\hat{\mathbf{w}}} R^{-1}$。
:::

::: theorem thm:gliea-ad (Ad 的导数是 ad) {lean="none: Mathlib has no adjoint representation of a Lie group"}
设$G$是一个李群。

1. $\operatorname{Ad} \colon G \to GL(\mathfrak{g})$是李群的同态，每个$\operatorname{Ad}(g)$都是李代数$\mathfrak{g}$的自同构。
2. $\operatorname{Ad}$在$e$处的微分是$\operatorname{ad}$。这意味着对于$X, Y \in \mathfrak{g}$
$$ \frac{d}{dt}\Big|_{t=0} \operatorname{Ad}(\exp tX) \, Y = [X, Y] . $$ {#eq:gliea-ad}
3. 对于$g \in G$和$X \in \mathfrak{g}$，
$$ \operatorname{Ad}(\exp X) = e^{\operatorname{ad} X} , \qquad g \, (\exp X) \, g^{-1} = \exp(\operatorname{Ad}(g)X) . $$ {#eq:gliea-ad-exp}
:::

::: proof
1. 由于$C_{gh} = C_gC_h$，链式法则给出$\operatorname{Ad}(gh) = \operatorname{Ad}(g)\operatorname{Ad}(h)$。映射$c(g, h) = ghg^{-1}$在$G \times G$上是光滑的。由@prop:tgt-global-differential可知其全局微分是光滑的。在向量$(0, X)$处（位于$(g, e)$），其值为$\operatorname{Ad}(g)X$。因此$\operatorname{Ad}(g)X$关于$g$是光滑依赖的。由@thm:lgp-homomorphism应用于$C_g$，可知$\operatorname{Ad}(g)$保持括号结构。
2. 由@thm:lgp-exponential可知，$X^L$的流动为$\theta_t(g) = g\exp(tX)$。因此$\theta_{-t}$是右平移$\exp(-tX)$。场$Y^L$在$\exp(tX)$处取值为$d(L_{\exp tX})_eY$。两个平移的复合是$h \mapsto \exp(tX) \, h \exp(-tX)$。因此
$$ d(\theta_{-t})\big( Y^L_{\exp tX} \big) = d(C_{\exp tX})_eY = \operatorname{Ad}(\exp tX)Y . $$
由@prop:vff-lie-derivative在$p = e$处可知，左边的导数在$t = 0$处为$[X^L, Y^L](e) = [X, Y]$。
3. 将@thm:lgp-homomorphism的第一部分应用于同态$\operatorname{Ad}$和$C_g$。指数映射$GL(\mathfrak{g})$是矩阵的级数。
:::

对于矩阵，第二部分是$e^{tX}Ye^{-tX}$的导数，即$XY - YX$。设$\mathfrak{z}(\mathfrak{g}) = \{ X : [X, Y] = 0 \text{ for all } Y \}$为$\mathfrak{g}$的中心。

::: corollary cor:gliea-center (中心与李代数) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
设$G$是一个连通李群。

1. $\ker \operatorname{Ad} = Z(G)$。所以$Z(G)$是闭嵌入子流形，也是一个李群，其李代数为$\mathfrak{z}(\mathfrak{g})$。
2. $G$是阿贝尔群当且仅当$\mathfrak{g}$是阿贝尔群。
:::

::: proof
如果$g \in Z(G)$，那么$C_g$是恒等映射，并且$\operatorname{Ad}(g) = I$。反过来，设$\operatorname{Ad}(g) = I$。那么$C_g$和$G$的恒等映射是在$e$处微分相同的同态。由于$G$连通，由@thm:lgp-homomorphism可知它们相等，并且$g \in Z(G)$。第1部分的其余内容是：对$\operatorname{Ad}$有@prop:gliea-constant-rank，因为$\operatorname{ad}$的核是$\mathfrak{z}(\mathfrak{g})$。

如果$G$是阿贝尔群，则由第1部分得$\mathfrak{z}(\mathfrak{g}) = \mathfrak{g}$。如果$\mathfrak{g}$是阿贝尔群，那么$Z(G)$的维数为$G$，所以它是开子群。由@prop:gliea-components的第2部分，它是$G$。
:::

::: pitfall pit:gliea-ad-not-connected
没有连通性，两部分都不成立。每个有限群的李代数是$0$，它是阿贝尔的，而$\ker \operatorname{Ad}$就是整个群。在$O(2)$中，$\operatorname{Ad}$的核是$SO(2)$，中心是$\{I, -I\}$（@exr:gliea-ker-ad）。
:::

::: example ex:gliea-ad-affine (映射 $ax + b$)
令$(x, y)$表示$xv_1 + yv_2$，即第一行为$(x, y)$、第二行为$0$的矩阵。那么
$$ \begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix} \begin{pmatrix} x & y \\ 0 & 0 \end{pmatrix} \begin{pmatrix} a^{-1} & -a^{-1}b \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} x & ay - bx \\ 0 & 0 \end{pmatrix} . $$
$\operatorname{Ad}(a, b)(x, y) = (x, ay - bx)$的核是$\operatorname{Ad}$，中心也是$\{e\}$。$\operatorname{Ad}(a, b)$的特征值是$1$和$a$。所以$\operatorname{Ad}$的行列式不同于$1$，第5章说明了这对群中面积意味着什么。
:::

::: check chk:gliea-adjoint
1. 由@ex:gliea-ad-affine推导出$\operatorname{ad}(x, y)(x', y') = (0, xy' - yx')$。
2. 设 $X \in \mathfrak{g}$ 和 $g = \exp X$。证明 $\operatorname{Ad}(g)X = X$。
3. 群$SU(2)$按$\operatorname{Ad}$作用在$\mathfrak{su}(2)$上。核是什么？
:::
