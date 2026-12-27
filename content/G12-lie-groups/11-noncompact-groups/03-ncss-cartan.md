---
title: 卡坦分解
---

固定一个卡坦对合 $\theta$，及其特征空间 $\mathfrak{k}$ 和 $\mathfrak{p}$。设 $K$ 是 $G$ 的连通李子群，其李代数为 $\mathfrak{k}$（@thm:lcor-subgroup）。

::: theorem thm:ncss-cartan (群的卡坦分解) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设$G$是一个连通李群，其李代数$\mathfrak{g} \ne 0$是半单的。

1. $K$ 是闭的，包含中心 $Z(G)$，且映射 $K \times \mathfrak{p} \to G$，$(k, X) \mapsto k\exp X$，是微分同胚。
2. 存在唯一的 $G$ 的自同构 $\Theta$，其微分为 $\theta$。它满足 $\Theta(k\exp X) = k\exp(-X)$，且 $K = \{g : \Theta(g) = g\}$。
3. $K$ 是紧的，当且仅当 $Z(G)$ 是有限的。
:::

公式 $g = k\exp X$ 以及分拆 $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$ 都称为**卡坦分解**。对 $SL(n, \mathbb{R})$ 而言，它是极分解。

*计划：* 群 $\operatorname{Ad}(G)$ 由矩阵组成，对这些矩阵我们已有 @thm:gsub-polar。中心是 $\operatorname{Ad}$ 的核，所以可以把结果提升上来。

::: proof
*伴随群。* 取 $\mathfrak{g}$ 的一组基，它关于 $\kappa_\theta$ 是标准正交的。则 $\operatorname{Aut}(\mathfrak{g})$ 是可逆实矩阵的群，这些矩阵对基向量满足多项式方程 $\varphi[X, Y] = [\varphi X, \varphi Y]$。对 $\varphi \in \operatorname{Aut}(\mathfrak{g})$，有 $\kappa_\theta(\varphi X, Y) = -\kappa(X, \varphi^{-1}\theta Y) = \kappa_\theta(X, \theta\varphi^{-1}\theta Y)$，所以转置 $\varphi^T = \theta\varphi^{-1}\theta$ 属于 $\operatorname{Aut}(\mathfrak{g})$。$\operatorname{Aut}(\mathfrak{g})$ 的李代数由导子组成，所以它是 $\operatorname{ad}\mathfrak{g}$（@thm:kill-derivations-inner）。由 @lem:ncss-brackets，它的对称元素是 $\operatorname{ad}\mathfrak{p}$，反对称元素是 $\operatorname{ad}\mathfrak{k}$。现在 @thm:gsub-polar 给出微分同胚 $\widehat K \times \operatorname{ad}\mathfrak{p} \to \operatorname{Aut}(\mathfrak{g})$，$(k, x) \mapsto ke^x$，其中 $\widehat K$ 是正交自同构构成的紧群。

连通群 $\operatorname{Ad}(G)$ 的李代数是 $\operatorname{ad}\mathfrak{g}$，所以它是 $\operatorname{Aut}(\mathfrak{g})$ 的单位分支。设 $K_1$ 是 $\widehat K$ 的单位分支。则 $K_1$ 是连通的紧群，其李代数为 $\operatorname{ad}\mathfrak{k}$，且 $K_1 \times \operatorname{ad}\mathfrak{p} \to \operatorname{Ad}(G)$ 是微分同胚。还有 $K_1 = \operatorname{Ad}(G) \cap \widehat K$。

*第一部分。* 设 $K' = \operatorname{Ad}^{-1}(K_1)$。它是闭子群，包含 $\ker\operatorname{Ad} = Z(G)$，其李代数为 $\mathfrak{k}$。设 $g \in G$ 和 $\operatorname{Ad}(g) = k_1e^{\operatorname{ad} X}$ 满足 $X \in \mathfrak{p}$。则 $k = g\exp(-X)$ 满足 $\operatorname{Ad}(k) = k_1$，所以 $k \in K'$ 且 $g = k\exp X$。若 $g = k'\exp X'$ 是同类的另一表示，则 $\operatorname{Ad}(k')e^{\operatorname{ad} X'} = k_1e^{\operatorname{ad} X}$。所以 $X' = X$ 且 $k' = k$。这里 $X$ 是 $\operatorname{Ad}(g)$ 的光滑函数，$k = g\exp(-X)$ 也是光滑的。因此 $K' \times \mathfrak{p} \to G$ 是微分同胚。由于 $G$ 连通，$K'$ 连通，所以 $K' = K$。

*第二部分.* 两个这样的自同构在$\exp\mathfrak{g}$上一致，且该集合生成$G$。为证明存在性，令$p \colon \widetilde G \to G$为万有覆叠群，$D = \ker p$和$\widetilde K$为群$K$的$\widetilde G$。由@thm:lcor-integrate可知，$\theta$是$\widetilde G$的自同构$\widetilde\Theta$的微分。在由$\exp\mathfrak{k}$生成的$\widetilde K$上，它是恒等映射。由@thm:lcor-universal-cover-group及第一部分可知，$D \subseteq Z(\widetilde G) \subseteq \widetilde K$。因此，$\widetilde\Theta$在$D$上是恒等映射，从而定义了$G = \widetilde G/D$的一个自同构$\Theta$。它满足$\Theta(k\exp X) = k\exp(-X)$，而这一性质仅当$X = 0$时才对$k\exp X$成立。

*第三部分.* 映射$\operatorname{Ad} \colon K \to K_1$是满射，其核是离散群$Z(G)$，因此它是覆叠映射（@lem:lcor-covering-hom）。如果$Z(G)$是有限的，则$K$是紧空间的一个有限层覆叠，因此是紧的。如果$K$是紧的，则它的闭离散子集$Z(G)$是有限的。
:::

所以$G$微分同胚于$K \times \mathbb{R}^{\dim\mathfrak{p}}$，而$G$的所有拓扑都包含在$K$中。

::: example ex:ncss-groups (测试用例)
1. 对于$SL(2, \mathbb{R})$我们有$K = SO(2)$和$\dim\mathfrak{p} = 2$，因此该群是一个开实心环面。
2. 在$\widetilde{SL}(2, \mathbb{R})$中，群$K$是$SO(2)$的万有覆叠$\mathbb{R}$。中心包含于$K$，并且是无限循环群（@exr:lcor-center-sl2）。由第3部分可知，这与$K$不是紧的相符。该群微分同胚于$\mathbb{R}^3$。
3. 如果$\mathfrak{g}$是紧致的，则$\mathfrak{p} = 0$和$K = G$。
4. 对于$SL(n, \mathbb{C})$我们有$K = SU(n)$，所以$SL(n, \mathbb{C})$是单连通的，就像$SU(n)$一样。
:::

## 紧致子群 {#sec:ncss-compact-subgroups}

矩阵的紧致群$C$保持某个内积的平均值。这能将$C$共轭到正交群中，但共轭矩阵不一定属于$G$。我们需要一个停留在群内的平均值。

::: theorem thm:ncss-maximal-compact (紧致子群) {lean="none: the proof needs the Cartan decomposition of a group, which this library has not stated yet"}
设$C$是$G$的一个紧致子群。存在$g \in G$满足$g^{-1}Cg \subseteq K$。若$Z(G)$是有限的，则$G$的极大紧致子群恰好是群$gKg^{-1}$。
:::

*思路：*$P = \{AA^T : A \in \operatorname{Ad}(G)\}$的点对应于$K$的共轭。我们在$P$上找一个$C$保持不变、且恰好有一个最小值的函数。然后$C$固定这个点。

::: proof
*集合$P$。* 我们用上一个证明中的基下的矩阵。设$G_1 = \operatorname{Ad}(G)$。映射$A \mapsto A^T = \theta A^{-1}\theta$保持恒等分量$G_1$。每个$A \in G_1$都可写成$e^{\operatorname{ad} Y}k$，其中$k \in K_1$且$Y \in \mathfrak{p}$，因为$ke^{\operatorname{ad} X} = e^{\operatorname{ad} kX}k$。所以$AA^T = e^{2\operatorname{ad} Y}$，且$P = \{e^{\operatorname{ad} Y} : Y \in \mathfrak{p}\}$。集合$P$在正定矩阵空间中是闭集。因为对数在该处连续，而$\operatorname{ad}\mathfrak{p}$是闭线性子空间。群$G_1$通过$p \mapsto BpB^T$作用在$P$上，且该作用是传递的。由于$\theta Y = -Y$对$Y \in \mathfrak{p}$成立，所以$\theta p\theta = p^{-1}$对$p \in P$成立。

*函数。* 设$C_1 = \operatorname{Ad}(C)$，它是$G_1$的一个紧致子群，其哈尔测度为$\mu$，总质量为$1$。矩阵$S = \int_{C_1} cc^T \, d\mu(c)$是对称正定的，且对每个$b \in C_1$都有$bSb^T = S$，这是由$\mu$的不变性得到的。设$f(p) = \operatorname{tr}(Sp^{-1})$对$p \in P$成立。对$c \in C_1$，我们得到$f(cpc^T) = \operatorname{tr}(c^{-1}S(c^{-1})^Tp^{-1}) = f(p)$。

*最小值存在。* 设$s > 0$是$S$的最小特征值。则$f(p) \ge s\operatorname{tr}(p^{-1})$。若$f(p) \le r$，则$p^{-1}$的特征值至多为$r/s$。由于$\theta p\theta = p^{-1}$，矩阵$p$有相同的特征值。所以$p$的特征值都在$[s/r, r/s]$中。集合$\{f \le r\}$是闭且有界的，并且与奇异矩阵保持距离。所以它是紧的，$f$有最小值。

*只有一个。* 设$p = AA^T$和$q \ne p$是$P$中的点。点$A^{-1}q(A^{-1})^T$是$P$中的点，它是$e^{\operatorname{ad} Y}$，其中$Y \in \mathfrak{p}$且$Y \ne 0$。曲线$p_t = Ae^{t\operatorname{ad} Y}A^T$在$P$中，从$p$连到$q$。设$S' = A^{-1}S(A^{-1})^T$，它是正定的。取对称映射$\operatorname{ad} Y$的特征向量的正交基，其特征值为$y_j$。那么
$$ f(p_t) = \operatorname{tr}(S'e^{-t\operatorname{ad} Y}) = \sum_j S'_{jj}e^{-ty_j} , \qquad S'_{jj} > 0 . $$ {#eq:ncss-convex}
二阶导数$\sum_j S'_{jj}y_j^2e^{-ty_j}$为正，因为$\operatorname{ad} Y \ne 0$。所以$t \mapsto f(p_t)$是严格凸的，且$f(p_{1/2}) < \max(f(p), f(q))$。因此$p$和$q$不可能同时是最小值。

*不动点。* 设$p_0 = AA^T$是最小值，且$A = \operatorname{Ad}(g)$。对$c \in C_1$，点$cp_0c^T$也是最小值，因此它就是$p_0$。这说明$A^{-1}cA$是正交的，所以它属于$G_1 \cap \widehat K = K_1$。因此$\operatorname{Ad}(g^{-1}Cg) \subseteq K_1$，且$g^{-1}Cg \subseteq \operatorname{Ad}^{-1}(K_1) = K$。

*极大子群。* 设$Z(G)$有限，于是$K$是紧的。若$C \supseteq K$是紧的，则对某个$g$，有$K \subseteq C \subseteq gKg^{-1}$。连通群$K$和$gKg^{-1}$维数相同，所以它们相等，于是$C = K$。因此$K$及其共轭是极大的。反过来，极大紧子群$C$包含在某个$gKg^{-1}$中，而后者是紧的，所以它等于后者。
:::

对于有限群，@fig:ncss-convex展示了该函数（@exr:ncss-order-three）。在$\widetilde{SL}(2, \mathbb{R})$中，定理说明紧子群共轭于$\mathbb{R}$的一个紧子群。所以它只能是平凡的。

::: figure fig:ncss-convex {fig=g12-ncss-convex width=0.66}
$p \mapsto \operatorname{tr}(Sp^{-1})$是行列式为$1$的正定矩阵上的函数，由一个阶为$3$的群作用在$SL(2, \mathbb{R})$上，画在圆盘上。点表示矩阵$cc^T$。曲线是等值集，叉号标出最小值。
:::

::: remark rem:ncss-stay-in-p (为什么函数定义在$P$上)
在所有行列式为$1$的正定$m \times m$矩阵构成的空间上，函数$\operatorname{tr}(Sp^{-1})$在$S/(\det S)^{1/m}$处取得最小值。这个矩阵可能落在$P$之外，这时它不能告诉我们关于$G$的任何信息。
:::

::: check chk:ncss-cartan
1. 把$\begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix}$写成$k\exp X$。
2. 哪些连通半单群满足$K = G$？
3. 为什么$SL(2, \mathbb{R})$的有限子群必须是循环群？
:::
