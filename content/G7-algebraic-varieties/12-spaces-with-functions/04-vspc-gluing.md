---
title: 粘合
---

## 预簇

::: definition def:vspc-prevariety (预簇) {lean="none: the Lean files define spaces with functions, but Mathlib has no affine open subsets of them as affine varieties, so prevarieties have no statement there"}
**预簇**是一个带函数的空间，它是有限多个仿射开子集的并。
:::

开子集称为仿射的，如果它是仿射簇，并且使用整个空间的函数。每个拟射影簇都是预簇：它有有限个仿射开集的覆盖。

::: lemma lem:vspc-prevariety (基本性质) {lean="none: Mathlib has no prevarieties as spaces with functions, so these first properties have no statement there"}
设$X$是一个预簇。

1. 仿射开集构成$X$的拓扑基，且点是闭集。
2. $X$的开子集和闭子集都是预簇。
3. $X$的闭集构成的每个严格递减链都是有限的。所以$X$有有限多个不可约分支。
:::

::: proof
设 $X = X_1 \cup \dots \cup X_r$，其上的仿射开集为 $X_i$。

1. 开集$W$是集合$W \cap X_i$的并，而每个集合都是$X_i$的若干主开集的并，这些主开集是仿射的。对每个$i$，集合$\{ p \} \cap X_i$在$X_i$中是闭集，所以$\{ p \}$是闭集。
2. $X_i$的一个开子集是$X_i$的有限多个主开集的并。这就证明了对开集的陈述。闭子集$Z$是各$X_i$的闭子集$Z \cap X_i$的并，而这些闭子集都是仿射的，并且在$Z$中是开的。
3. $X$中的递减链在每个$X_i$中都给出一个递减链，而每条这样的链都变为常数（@thm:avar-dictionary及希尔伯特基定理）。分支的求法与第1章相同。
:::

因此，预簇的*维数*、*稠密*集以及*不可约*预簇，定义方式与拟射影簇相同。设$X$是不可约的，$U \subseteq X$是开集、仿射且非空。函数域$k(X)$就是域$k(U)$。它不依赖于$U$，因为两个非空开集相交。局部环$\mathcal{O}_{X,p}$和光滑点是通过$p$的仿射开邻域来定义的。

## 粘合定理

粘合数据是有限多个仿射簇$X_1, \dots, X_r$、开子集$U_{ij} \subseteq X_i$（满足$U_{ii} = X_i$）以及同构$\varphi_{ij} : U_{ij} \to U_{ji}$。映射$\varphi_{ij}$说明了第$i$页上的一个给定点与第$j$页上的哪个点是同一个点。对所有$i, j, l$，我们要求

$$ \varphi_{ii} = \mathrm{id} , \qquad \varphi_{ji} = \varphi_{ij}^{-1} , $$ {#eq:vspc-inverse}
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{and} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ on } U_{ij} \cap U_{il} . $$ {#eq:vspc-triple}

条件@eq:vspc-triple说明，从第$i$页经第$j$页到第$l$页的路径与直接路径到达同一个点。**沿这些数据粘合簇**得到的预簇，就是下一定理中的预簇。

::: theorem thm:vspc-gluing (粘合) {lean="none: Mathlib has gluing of schemes, but not of prevarieties as spaces with functions with the data of the book"}
给定满足@eq:vspc-inverse和@eq:vspc-triple的粘合数据。

1. 存在一个预簇$X$和映射$\psi_i : X_i \to X$，使得每个$\psi_i$都同构地映到$X$的一个开子集上，集合$\psi_i(X_i)$覆盖$X$，并且$\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$，在$U_{ij}$上$\psi_i = \psi_j \circ \varphi_{ij}$。
2. 设$Y$是带函数的空间，并设$\beta_i : X_i \to Y$是态射，对所有$i, j$在$U_{ij}$上都有$\beta_i = \beta_j \circ \varphi_{ij}$。那么存在唯一的态射$\beta : X \to Y$，使得对所有$i$都有$\beta \circ \psi_i = \beta_i$。
3. 如果$X'$以及映射$\psi_i'$也具有第1部分的性质，那么对所有$i$，存在唯一的同构$\theta : X \to X'$满足$\theta \circ \psi_i = \psi_i'$。
:::

::: proof
1. *集合。* 在$X_i$的不交并上，令$p \in X_i$与$q \in X_j$等价，当且仅当$p \in U_{ij}$且$q = \varphi_{ij}(p)$。由@eq:vspc-inverse可知，这个关系是自反且对称的。设$p \sim q$且$q \sim q'$，其中$q' \in X_l$。那么$q \in U_{ji} \cap U_{jl} = \varphi_{ij}(U_{ij} \cap U_{il})$；又因为$\varphi_{ij}$是单射，所以$p \in U_{il}$。由@eq:vspc-triple得$\varphi_{il}(p) = \varphi_{jl}(q) = q'$，所以$p \sim q'$。令$X$为等价类的集合，$\psi_i : X_i \to X$为映到其等价类的映射。它是单射，因为$\varphi_{ii} = \mathrm{id}$。关于$\psi_i$的两个公式由该关系的定义成立。

   *结构。* 称$W \subseteq X$为开集，如果对所有$i$，$\psi_i^{-1}(W)$在$X_i$中都是开集。称$f : W \to k$为正则的，如果对所有$i$，$f \circ \psi_i$在$\psi_i^{-1}(W)$上都是正则的。拓扑的条件和@def:vspc-space的三个条件对$X$都成立，因为它们对每个$X_i$都成立。映射$\psi_i$是态射。

   *各块。* 设$V \subseteq X_i$是开集。那么$\psi_j^{-1}(\psi_i(V)) = \varphi_{ij}(V \cap U_{ij})$在$U_{ji}$中是开集，因而在$X_j$中也是开集。因此$\psi_i(V)$在$X$中是开集。设$f$是$\psi_i(V)$上的函数，使得$f \circ \psi_i$在$V$上正则。在$\varphi_{ij}(V \cap U_{ij})$上有$f \circ \psi_j = (f \circ \psi_i) \circ \varphi_{ji}$，它是正则的。所以$f$在$\psi_i(V)$上正则。这表明$\psi_i$是从$X_i$到开子集$\psi_i(X_i)$的同构。特别地，$X$是预簇。
2. 唯一可能的映射是$\beta(\psi_i(p)) = \beta_i(p)$。它是良定义的，因为等价点的像是相同的。在开集$\psi_i(X_i)$上，它是态射$\beta_i \circ \psi_i^{-1}$。所以$\beta$是态射。
3. 由于在$U_{ij}$上$\psi_i' = \psi_j' \circ \varphi_{ij}$，第2部分给出唯一的态射$\theta : X \to X'$，满足$\theta \circ \psi_i = \psi_i'$。第2部分的证明对$X'$也同样适用，并给出一个态射$\theta' : X' \to X$。这些复合映射固定了所有$\psi_i$和$\psi_i'$的像，所以它们是恒等映射。
:::

该证明仅利用了每个$X_i$都是预概形这一事实，因此预概形可以以相同的方式粘合。

::: example ex:vspc-atlas (由三页拼成的平面)
射影平面有三个仿射部分，分别为$x_i \ne 0$，每一部分都是$\mathbb{A}^2$的一个副本。设第一页上的坐标为$(u, v) = (x_1/x_0, x_2/x_0)$，第二页上的坐标为$(u', v') = (x_0/x_1, x_2/x_1)$。重叠部分在第一页上是$u \ne 0$，在第二页上是$u' \ne 0$，并且
$$ \varphi_{01}(u, v) = \Bigl( \frac{1}{u}, \frac{v}{u} \Bigr) . $$ {#eq:vspc-atlas}
在第三页上，我们使用$(u'', v'') = (x_0/x_2, x_1/x_2)$。于是$\varphi_{12}(u', v') = (u'/v', 1/v')$和$\varphi_{02}(u, v) = (1/v, u/v)$。条件@eq:vspc-triple是一个计算：$\varphi_{12}(1/u, v/u) = (1/v, u/v)$。第一页上缺少的点构成直线$x_0 = 0$。在第二页上，这条直线是$u' = 0$（@fig:vspc-atlas）。
:::

::: figure fig:vspc-atlas {fig=g7-vspc-atlas width=0.95}
$\mathbb{P}^2$的三页，用实点画出。每一页都缺少平面中的一条直线，并显示出另外两条直线的一部分作为它的坐标轴。标出的点在三页上都出现。
:::

## 乘积

仿射簇的乘积是仿射簇，它的闭集不只是闭集的乘积。对于预簇，我们把仿射部分的乘积累粘合起来。

::: proposition prop:vspc-products (预簇的乘积) {lean="none: Mathlib has products of schemes, but not of prevarieties as spaces with functions with the universal property of the book"}
设$X$和$Y$为预簇。在$X \times Y$的点对上，存在唯一的预簇结构，满足以下性质：投影到$X$和$Y$的映射都是态射；对于任意从带有函数的结构$T$出发的态射$\alpha : T \to X$和$\beta : T \to Y$，映射$(\alpha, \beta) : T \to X \times Y$也是态射。若$U \subseteq X$和$V \subseteq Y$是仿射开集，则$U \times V$是仿射开子集，其坐标环为$k[U] \otimes_k k[V]$。若$X$和$Y$不可约，则$X \times Y$也不可约。
:::

::: proof
*唯一性。* 若有两种结构具有该性质，则因为恒等映射的各个分量都是投影，恒等映射在两个方向上都成为态射。

*仿射情形。* 设$X \subseteq \mathbb{A}^n$和$Y \subseteq \mathbb{A}^m$是闭集。取$X \times Y \subseteq \mathbb{A}^{n + m}$的仿射簇@def:avar-product。由@prop:vspc-to-affine的第1部分，到$X$、到$Y$或到$X \times Y$的映射是态射，当且仅当其坐标函数是正则函数。因此该性质成立。其环是张量积，由@prop:avar-product-ring给出。

一般情形是@exr:vspc-products。把仿射部分的乘积$X_i \times Y_j$粘合起来；由该性质可知，它们在重叠处一致。
:::

对于拟射影的$X$和$Y$，这就是第三章中的乘积。该乘积$P$是拟射影的，其投影是态射；对每个仿射开集$U$和$V$，$U \times V$也是拟射影的。由该性质，恒等映射$P \to X \times Y$是态射。由@prop:mrat-product的第3部分，对所有$U$和$V$，恒等映射$U \times V \to P$都是态射，因此恒等映射$X \times Y \to P$也是态射。

## 良好的粘合

在具有两个原点的直线上，$\mathbb{A}^1$的两个包含映射在$t = 0$之外一致，但在$0$处不一致。因此，两个态射可以在一个稠密集上一致，却仍不相同。下一个定义排除了这种情况。

::: definition def:vspc-variety (簇) {lean="none: Mathlib has no products of prevarieties as spaces with functions, which separated prevarieties need"}
一个预概形$X$若其对角线$\Delta_X = \{ (p, p) : p \in X \}$是$X \times X$中的闭子集，则称为**分离预概形**。一个**抽象概形**，或简称概形，是分离预概形。
:::

::: proposition prop:vspc-separated (什么分离能给出) {lean="none: Mathlib has no products of prevarieties and no separated prevarieties, so these statements have no statement there"}
1. 设$X$为簇，$T$为带有函数的空间，$\alpha, \beta : T \to X$为态射。则集合$\alpha = \beta$在$T$中是闭集。若$T$为预簇，则$\alpha$的图像在$T \times X$中是闭集。
2. 设$X$是$X_1, \dots, X_r$的粘合。则$X$是分离的，当且仅当对所有$i, j$，集合
$$ \Gamma_{ij} = \{ (p, \varphi_{ij}(p)) : p \in U_{ij} \} $$ {#eq:vspc-graph}
在$X_i \times X_j$中是闭集。
3. 拟射影簇都是簇。簇的开子集、闭子集和乘积也都是簇。
:::

::: proof
1. 集合$\alpha = \beta$是$\Delta_X$在态射$(\alpha, \beta) : T \to X \times X$下的原像。图像是$T \times X$中态射$(p, x) \mapsto \alpha(p)$和$(p, x) \mapsto x$相等的集合。
2. 乘积$X_i \times X_j$是$X \times X$的一个开覆盖。一对$(p, q) \in X_i \times X_j$位于对角线上，当且仅当$q = \varphi_{ij}(p)$。因此$\Gamma_{ij}$是$\Delta_X$在$X_i \times X_j$中的部分。
3. 对于拟射影的$X$，这是@prop:mrat-graph的第1部分。设$Z$是簇$X$的子集，开集或闭集均可。包含映射$Z \times Z \to X \times X$是态射，且$\Delta_Z$是$\Delta_X$的原像。在$X \times Y$中，对角线是态射$(X \times Y)^2 \to X$与态射$(X \times Y)^2 \to Y$各自相等之处。
:::

::: example ex:vspc-diagonal (两个粘合的检验)
对于由$s = 1/t$给出的粘合，集合$\Gamma_{12}$是双曲线$ts = 1$，它是$\mathbb{A}^2$的闭子集。因此$\mathbb{P}^1$是分离的，正如我们所知。对于由$s = t$给出的粘合，集合$\Gamma_{12}$是去掉原点的直线$s = t$。它在$\mathbb{A}^2$中不是闭集，因为其闭包包含$(0, 0)$。这个点是点对$(o_1, o_2)$（@fig:vspc-diagonal）。因此，具有两个原点的直线是预簇而不是簇。由第3部分，它不是拟射影的。
:::

::: figure fig:vspc-diagonal {fig=g7-vspc-diagonal width=0.95}
图中显示对角线在块$X_1 \times X_2$中的部分，并画出实点。左侧对应$s = 1/t$，它是闭集。右侧对应$s = t$，它缺少闭包中的点$(0, 0)$。
:::

若$T$不可约，且$\alpha = \beta$在一个非空开集上成立，则当目标空间分离时，$\alpha = \beta$处处成立。我们将在下一节使用它。在簇中，两个仿射开集的交是仿射的（@exr:vspc-affine-intersection）。具有两个原点的平面表明，这在预簇中可能不成立（@exr:vspc-plane-two-origins）。

::: check chk:vspc-gluing
1. 写出@ex:vspc-atlas中的$\varphi_{20}$，并验证它是$\varphi_{02}$的逆。
2. 将两个$\mathbb{A}^1$的副本沿空集粘合。结果是否分离？是否是仿射的？
3. 在@thm:vspc-gluing的证明中，我们哪里用到了集合$U_{ij}$是开的？
:::
