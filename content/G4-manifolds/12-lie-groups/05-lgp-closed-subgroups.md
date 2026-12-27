---
title: 同态与闭子群
---

行列式$\det \colon \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$是光滑的且满足乘法性，它在$I$处的导数是迹（@sec:sie-level-sets）。从$S^1$到$SO(2)$的映射$e^{i\theta} \mapsto R_\theta$也是光滑的且满足乘法性。这类映射保持着本章的全部结构，本节说明如何做到。随后回答@sec:lgp-matrix-groups留下的问题：$\mathrm{GL}_n(\mathbb{R})$的哪些子群是子流形。

::: definition def:lgp-homomorphism (李群同态)
**李群同态**是李群之间的光滑映射$F \colon G \to H$，对一切$g, h \in G$满足$F(gh) = F(g) F(h)$。如果$F$也是微分同胚，它就是李群的同构。
:::

::: lean def:lgp-homomorphism
:::

单参数子群是李群同态$\mathbb{R} \to G$。映射$\mathbb{R} \to S^1$，$t \mapsto e^{it}$，是到$S^1$上的同态，核为$2\pi\mathbb{Z}$。对每个$g \in G$，共轭$C_g(h) = g h g^{-1}$是$G$到自身的同构。

::: theorem thm:lgp-homomorphism (同态及其导数) {lean="none: the statement uses the exponential map of a Lie group, which this library has not defined yet"}
设$F \colon G \to H$为李群同态，且设$\varphi = dF_e \colon \mathfrak{g} \to \mathfrak{h}$。

1. 对每个$v \in \mathfrak{g}$，$F(\exp v) = \exp\big( \varphi(v) \big)$。
2. $\varphi$是李代数的同态：$\varphi([v, w]) = [\varphi(v), \varphi(w)]$。
3. 如果$G$连通，则$F$由$\varphi$决定。
:::

::: proof
1. 曲线$t \mapsto F(\exp tv)$是$H$的单参数子群，因为它是两个同态的复合。它在$0$处的速度是$dF_e(v) = \varphi(v)$。由@thm:lgp-exponential知它是$t \mapsto \exp\big( t\varphi(v) \big)$。令$t = 1$。
2. 因为$F$是同态，所以$F \circ L_g = L_{F(g)} \circ F$。在$e$处求导，并将其应用于$v$：
$$ dF_g \big( v^L(g) \big) = d(L_{F(g)})_e \, \varphi(v) = \varphi(v)^L\big( F(g) \big) . $$
所以$v^L$与$F$有关于$\varphi(v)^L$，且$w^L$与$\varphi(w)^L$有关。根据@thm:vff-bracket-jacobi的第4项，$[v^L, w^L] = [v, w]^L$与$F$有关于$[\varphi(v)^L, \varphi(w)^L] = [\varphi(v), \varphi(w)]^L$。在$e$处求值：$\varphi([v, w]) = [\varphi(v), \varphi(w)]$。
3. 设$F_1$和$F_2$是同态，且在$e$处导数相同。由第1部分，它们在$\exp(\mathfrak{g})$上相同，因而在其生成的子群上相同。由@lem:lgp-generated，该子群是$G$。
:::

第3部分并未说明每个李代数同态都来自群同态。恒等映射$\mathbb{R}$是$\mathbb{R} \to S^1$，$t \mapsto e^{it}$的导数，但没有同态$S^1 \to \mathbb{R}$以恒等映射为导数。紧群在$\mathbb{R}$中的像会是紧子群，因此只能是$\{0\}$。@sec:lgp-su2-so3在$SO(3)$中也有同样的失败。

第一个推论是一个由同态定理直接给出的公式。

::: proposition prop:lgp-det-exp (行列式与迹) {lean="none: Mathlib has the matrix exponential, but not this formula"}
对每个$A \in M(n, \mathbb{R})$，
$$ \det e^A = e^{\operatorname{tr} A} . $$ {#eq:lgp-det-exp}
:::

::: proof
映射$\det \colon \mathrm{GL}_n(\mathbb{R}) \to \mathrm{GL}_1(\mathbb{R}) = \mathbb{R}^{\times}$是李群同态，且满足$d\det_I = \operatorname{tr}$（@sec:sie-level-sets）。$\mathbb{R}^{\times}$的指数映射是普通的$e^x$，由@prop:lgp-exp-local应用于$1 \times 1$矩阵得出。@thm:lgp-homomorphism的第一部分给出$\det e^A = e^{\operatorname{tr} A}$。
:::

对对角矩阵$A$，公式为$\prod e^{a_{ii}} = e^{\sum a_{ii}}$；对三角矩阵$A$，$e^A$的对角线为$e^{a_{ii}}$。上面的证明不需要这些。它再次表明$\exp$把迹为$0$的矩阵映到$SL(n, \mathbb{R})$中，并且$\det e^A > 0$，所以$e^A$总在$\mathrm{GL}_n(\mathbb{R})$的恒等分支中。

把第1部分用于矩阵群的共轭$C_g$。它在$I$处的导数是$X \mapsto gXg^{-1}$，记作$\operatorname{Ad}(g)$，第1部分给出$g e^X g^{-1} = e^{gXg^{-1}}$。这也可以由级数得到。在$SO(3)$中，$\operatorname{Ad}(R) \hat{\mathbf{w}} = R \hat{\mathbf{w}} R^{\mathsf{T}} = \widehat{R\mathbf{w}}$（@chk:lgp-closed-subgroups）。所以$R \, R(\mathbf{n}, \theta) R^{\mathsf{T}} = R(R\mathbf{n}, \theta)$：共轭旋转会改变它的轴，但不改变它的角。

## 闭子群定理

@prop:lgp-dimensions中的每个矩阵群都是$\mathrm{GL}_n(\mathbb{R})$的闭子集，由方程界定，并且每个都是子流形。下面的定理说，只要有第一个性质，第二个性质就自动成立，不需要对方程求导。矩阵群的情形由 von Neumann 给出[@vonneumann1929]，一般情形由 Cartan 给出[@cartan1930]。

::: theorem thm:lgp-closed-subgroup (矩阵群的闭子群) {lean="none: Mathlib has no closed subgroup theorem"}
设$H$是$\mathrm{GL}_n(\mathbb{R})$的子群，并且是闭子集。则$H$是嵌入子流形，因此是矩阵李群，其李代数是
$$ \mathfrak{h} = \{ X \in M(n, \mathbb{R}) : e^{tX} \in H \text{ for all } t \in \mathbb{R} \} . $$ {#eq:lgp-closed-algebra}
:::

这个结论称为**闭子群定理**。对任意李群的闭子群，证明相同，只需用@def:lgp-exponential中的指数映射代替$e^X$。证明中$\lVert \cdot \rVert$是$M(n, \mathbb{R})$上的范数，$\log$是$\exp$在$I$附近（在$\mathrm{GL}_n(\mathbb{R})$中）的逆映射，来自@prop:lgp-exp-local。

::: proof
*第一步：$\mathfrak{h}$是$M(n, \mathbb{R})$的李子代数。* 若$X \in \mathfrak{h}$，则对每个$s$都有$sX \in \mathfrak{h}$。设$X, Y \in \mathfrak{h}$。当$k$足够大时，
$$ e^{X/k} e^{Y/k} = \Big( I + \frac{X}{k} + O(k^{-2}) \Big) \Big( I + \frac{Y}{k} + O(k^{-2}) \Big) = I + \frac{X + Y}{k} + O(k^{-2}) , $$
该式落在$\log$的定义域内，并且$\log(e^{X/k} e^{Y/k}) = (X + Y)/k + O(k^{-2})$。所以
$$ \big( e^{X/k} e^{Y/k} \big)^k = \exp\big( k \log(e^{X/k} e^{Y/k}) \big) = \exp\big( X + Y + O(k^{-1}) \big) \longrightarrow e^{X + Y} . $$ {#eq:lgp-lie-product}
左边对每个$k$都属于$H$，而$H$是闭的，所以$e^{X + Y} \in H$。$tX$与$tY$同理可得$X + Y \in \mathfrak{h}$。所以$\mathfrak{h}$是线性子空间，也是$M(n, \mathbb{R})$的闭子集。对括积而言，$e^{tX} e^{sY} e^{-tX} = e^{s \, e^{tX} Y e^{-tX}}$对所有$s$都属于$H$，所以$e^{tX} Y e^{-tX} \in \mathfrak{h}$。于是差商$\frac{1}{t}\big( e^{tX} Y e^{-tX} - Y \big)$都属于$\mathfrak{h}$，当$t \to 0$时它们的极限$XY - YX$也是如此。

*第二步：不在$\mathfrak{h}$中的小指数会避开$H$。* 选取补空间$\mathfrak{m}$，使$M(n, \mathbb{R}) = \mathfrak{h} \oplus \mathfrak{m}$。我们断言：存在某个$\varepsilon > 0$，使对满足$0 < \lVert Y \rVert < \varepsilon$的$Y \in \mathfrak{m}$，都有$e^Y \notin H$。否则，存在$Y_k \in \mathfrak{m}$、$Y_k \ne 0$、$Y_k \to 0$和$e^{Y_k} \in H$。取子列使$Y_k / \lVert Y_k \rVert \to Y$，于是$Y \in \mathfrak{m}$且$\lVert Y \rVert = 1$。固定$t$，令$m_k$为$t / \lVert Y_k \rVert$的整数部分。则$e^{m_k Y_k} = (e^{Y_k})^{m_k} \in H$，且$m_k Y_k \to tY$，因为$\big| m_k \lVert Y_k \rVert - t \big| \le \lVert Y_k \rVert$。由于$H$是闭的，$e^{tY} \in H$。这对每个$t$成立，所以$Y \in \mathfrak{h} \cap \mathfrak{m} = \{0\}$，与$\lVert Y \rVert = 1$矛盾。

*第 3 步：切片坐标卡。* 设$\Phi \colon \mathfrak{h} \times \mathfrak{m} \to \mathrm{GL}_n(\mathbb{R})$，$\Phi(X, Y) = e^X e^Y$。它在$(0, 0)$处的导数是$(X, Y) \mapsto X + Y$，是到$M(n, \mathbb{R})$的同构。由反函数定理，$\Phi$把$(0, 0)$的邻域$U_{\mathfrak{h}} \times U_{\mathfrak{m}}$微分同胚地映到开集$W \ni I$上；取$U_{\mathfrak{m}}$包含在步骤 2 中半径为$\varepsilon$的球内。设$g = e^X e^Y \in W$，其中$X \in U_{\mathfrak{h}}$，$Y \in U_{\mathfrak{m}}$。若$g \in H$，则$e^Y = e^{-X} g \in H$，由步骤 2 得$Y = 0$。反过来，$e^X \in H$。所以
$$ H \cap W = \Phi(U_{\mathfrak{h}} \times \{0\}) . $$
取$\mathfrak{h}$和$\mathfrak{m}$的基，$\Phi^{-1}$是$H$在$I$处的切片卡（@def:sie-slice-chart）。对$h \in H$，左平移$L_h$是$\mathrm{GL}_n(\mathbb{R})$的微分同胚，把$H$映到$H$上，所以$L_h \circ \Phi$给出$h$处的切片卡。由@thm:sie-slice-chart，$H$是嵌入子流形，它在$I$处的切空间是$d\Phi_{(0, 0)}$在$\mathfrak{h} \times \{0\}$上的像，即$\mathfrak{h}$。
:::

极限@eq:lgp-lie-product是**李积公式**。它说明，沿$X + Y$的流动是沿$X$和$Y$的短交替流动的极限，与@prop:vff-bracket-gap中流动平方的思想相同。

有些结论值得指出。$SU(2)$的中心、在$SO(3)$下保持向量不变的稳定子群，以及与给定矩阵可交换的矩阵群，都是闭子群，因此都是李群。

闭性不能去掉。在环面$T^2 = S^1 \times S^1$中，把它看作$\mathrm{GL}_2(\mathbb{C})$中的对角矩阵$\operatorname{diag}(e^{it}, e^{is})$，集合$\{ (e^{it}, e^{i\sqrt{2}t}) : t \in \mathbb{R} \}$是一个子群。它是@prop:sie-dense-line的稠密直线，是一条浸入子流形，但不是嵌入的。它的闭包是整个$T^2$，这是一个维数更大的闭子群。相比之下，斜率为$2/3$的直线会闭合成一个圆（@fig:lgp-dense-subgroup）。

::: figure fig:lgp-dense-subgroup {fig=g4-lgp-dense-subgroup width=1.0}
环面$T^2$的两个一参数子群。（a）斜率$2/3$：曲线$(e^{3it}, e^{2it})$在$t = 2\pi$后闭合，形成一个闭子群，因此是嵌入在$T^2$中的圆。（b）斜率$\sqrt{2}$：曲线$(e^{it}, e^{i\sqrt{2}t})$在$0 \le t \le 40$范围内永不闭合，最终会接近$T^2$中的每一点。
:::

## 由子代数得到子群

闭子群有李子代数，@thm:lgp-homomorphism部分2指出，包含映射把括号变为括号。反过来，可以由第11章的弗罗贝尼乌斯定理推出，该定理曾预言了这一点。

::: proposition prop:lgp-subalgebra (子代数给出子群) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
设$G$为李群，$\mathfrak{h} \subseteq \mathfrak{g}$为李子代数。则分布$D_g = \{ v^L(g) : v \in \mathfrak{h} \}$过$e$的叶是子群$H$，它是一个浸入子流形，也是以$\mathfrak{h}$为李代数的李群。
:::

我们给出一个概要。分布$D$由$v^L$张成，其中$v$遍历$\mathfrak{h}$的一组基，且$[v^L, w^L] = [v, w]^L$，其中$[v, w] \in \mathfrak{h}$，所以$D$是对合的。@thm:frb-global-frobenius给出各叶。每个$L_g$把$D$映到自身，所以它把叶映到叶。对$h \in H$，$L_{h^{-1}}$把叶$H$映到过$h^{-1}h = e$的叶，而后者仍是$H$。所以对每个$h \in H$有$h^{-1}H = H$，且$H$是子群。叶上群运算的光滑性需要第11章没有证明的一个关于叶的性质[@lee2013]。在$T^2$中，若$\mathfrak{h}$由$(1, \sqrt{2})$张成，则各叶是@prop:frb-kronecker-leaves中的直线，而$H$是那条稠密直线。

::: check chk:lgp-closed-subgroups
1. 由$R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b}$证明当$R \in SO(3)$时的$R \hat{\mathbf{w}} R^{\mathsf{T}} = \widehat{R\mathbf{w}}$。
2. 用@eq:lgp-closed-algebra求$\mathrm{GL}_2(\mathbb{R})$中上三角矩阵闭子群的李代数，这些矩阵的对角元为$1$。
3. $e^{i\theta} \mapsto R_{2\theta}$是从$S^1$到$SO(2)$的李群同态吗？它在$1$处的导数是什么？它的核是什么？
:::
