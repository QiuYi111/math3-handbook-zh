---
title: 结构定理
---

群图给出一个群和一棵树。现在我们从树上的一个群作用出发，读出群图。

## 从树回到群

设$G$无反转地作用在树$T$上，且$G$保持方向。设$Y = G \backslash T$。我们选三样东西。

- *顶点。*设$T_0$是@lem:bsth-lift中的一棵子树。它的像$Y_0$是$Y$的一个极大树。对$Y$的顶点$v$，令$\tilde{v}$为$T_0$中位于它上方的顶点，$G_v$为$\tilde{v}$的稳定子。
- *边。* 对于$Y$的边$e$，设$\tilde{e}$是$T$上位于其上方、以$T_0$为起点的边。对于$e$∈$Y_0$，我们取$T_0$中的对应边。设$G_e$为$\tilde{e}$的稳定子。
- *元素。* $\tilde{e}$的终点位于$\tilde{w}$在$w = e_+$下的轨道中。选取$t_e \in G$，使得它为$t_e\tilde{w}$，并且对于$Y_0$中的$e$，有$t_e = 1$。

现在$G_e$确定了$\tilde{e}$的起点，因此$\alpha_e \colon G_e \to G_{e_-}$可以作为包含关系。它也确定了$t_e\tilde{w}$，所以$\omega_e(c) = t_e^{-1}ct_e$位于$G_{e_+}$之中。这是一个图群$(\mathcal{G}, Y)$，其中关系@eq:bsth-relations在$G$中成立。因此存在一个同态$\Phi \colon \pi_1(\mathcal{G}, Y_0) \to G$，它在每个$G_v$上是包含关系，并将字母$t_e$映射到元素$t_e$。

::: theorem thm:bsth-structure (结构定理) {lean="none: Mathlib has no graphs of groups"}
$\Phi$是一个同构，且$T$与Bass-Serre树$T(\mathcal{G})$同构。特别地，若$G \backslash T$是一条两端不同的边$e$，则$G = G_{e_-} *_{G_e} G_{e_+}$。若它是环，则$G$是$G_v$的HNN扩张。
:::

::: proof
我们用$\pi$表示$\pi_1(\mathcal{G}, Y_0)$，并定义映射$f \colon T(\mathcal{G}) \to T$：$xG_v \mapsto \Phi(x)\tilde{v}$和$x\alpha_e(G_e) \mapsto \Phi(x)\tilde{e}$。它是良定义的，并保持起点。它也保持终点，因为$xt_eG_{e_+}$映到$\Phi(x)t_e\tilde{w}$，即$\Phi(x)\tilde{e}$的终点。另外，对$x \in \pi$，有$f(xy) = \Phi(x)f(y)$。

*$f$是单射。* 由@lem:bsth-local，只需考察一个顶点处的边，不妨取顶点$G_v$。从该顶点出发的两条边是$g\alpha_e(G_e)$和$g'\alpha_{e'}(G_{e'})$，其中$g, g' \in G_v$。若$g\tilde{e} = g'\tilde{e}'$，则$e = e'$且$g^{-1}g' \in G_e$，所以两条边相等。终止于该顶点的两条边是$gt_e^{-1}\alpha_e(G_e)$和$g't_{e'}^{-1}\alpha_{e'}(G_{e'})$，其中$g, g' \in G_v$。若它们的像相同，则$e = e'$且$t_eg^{-1}g't_e^{-1} \in G_e$。所以$g^{-1}g' \in \omega_e(G_e)$，两条边也相等。

*$f$是满射。* 假设不是。像包含$T_0$，所以$T$的某条边$d$不在像中，但它有一个端点在像中。用$\Phi(\pi)$中的一个元素平移后，这个端点是$\tilde{v} \in T_0$。设$d = g\tilde{e}$，其中$g \in G$。若$d$以$\tilde{v}$为起点，则$\tilde{e}$也以$\tilde{v}$为起点，且$g \in G_v \subseteq \Phi(\pi)$。若$d$终止于$\tilde{v} = gt_e\tilde{w}$，则$\tilde{w} = \tilde{v}$且$gt_e \in G_v$。所以又有$g \in \Phi(\pi)$。两种情形下$d$都在像中，矛盾。

*$\Phi$是同构。* 对于$g \in G$，顶点$g\tilde{v}$是某个$x \in \pi$的$f(xG_v) = \Phi(x)\tilde{v}$。所以$g \in \Phi(x)G_v \subseteq \Phi(\pi)$。若$\Phi(x) = 1$，则$f(xG_v) = \tilde{v} = f(G_v)$，所以$x \in G_v$。在$G_v$上，映射$\Phi$是单射，所以$x = 1$。
:::

如果所有稳定子都是平凡的，那么这就是@thm:bsth-free。该定理也描述了子群。

::: corollary cor:bsth-subgroups (子群) {lean="none: Mathlib has no graphs of groups"}
设$G = \pi_1(\mathcal{G})$，并设$H \leq G$。则$H$是某个图群的基本群，其顶点群形如$H \cap gG_vg^{-1}$，边群形如$H \cap g\alpha_e(G_e)g^{-1}$。若对所有$g$和$v$，都有$H \cap gG_vg^{-1} = 1$，则$H$是自由的。
:::

::: proof
$H$作用于$T(\mathcal{G})$，这些是稳定子。最后一个结论是@thm:bsth-free。
:::

## 有限群

::: proposition prop:bsth-finite (有限群固定一个顶点) {lean="none: Mathlib has no actions on trees"}
在树上无反演作用的有限群固定一个顶点。因此，$\pi_1(\mathcal{G})$的每个有限子群都包含在某个顶点群的共轭中。
:::

::: proof
取一个顶点$v$。它的轨道中各点之间的简化路径构成一棵有限子树，群保持这棵子树。去掉所有度为$1$的顶点及其边，只要还剩至少三个顶点就重复。群保持得到的每棵树。最后剩下一个顶点或一条边。若没有反演，顶点是固定的。
:::

例如，$\mathbb{Z}/2 * \mathbb{Z}/3$中的有限阶元素共轭于$s$或$u$的某个幂。另外，无挠群的图的基本群无挠。

## 自由积

::: theorem thm:bsth-kurosh (库罗什子群定理) {lean="none: Mathlib has no theorem on the subgroups of a free product"}
设$G$是群$G_i$（$i \in I$）的自由积，且$H \leq G$。对每个$i$，设$R_i$是双陪集$HgG_i$的代表元集合，且$1 \in R_i$。则存在自由子群$F_0 \leq H$，使得$H$是$F_0$与群$H \cap gG_ig^{-1}$在$H$中的共轭的自由积，其中$i \in I$且$g \in R_i$。我们可以安排使群$H \cap G_i$本身也是因子之一。
:::

::: proof
$G$是下面这个图群的基本群。一个带平凡群的中心连接到每个$i$的一个顶点，该顶点的群为$G_i$。所有边群都是平凡群。设$T$为它的树，设$c$为位于中心上方、与所有顶点$G_i$相连的顶点。

我们对$H$在$T$上的作用应用@thm:bsth-structure。所有边群都是平凡的，所以仅有的关系是最大树的边上$t_e = 1$。因此$H$是各顶点群与在其余字母$t_e$上的自由群$F_0$的自由积。顶点群是$T_0$的顶点的稳定子。对$c$的平移，它们是平凡的。顶点$gG_i$的稳定子是$H \cap gG_ig^{-1}$。两个顶点$gG_i$和$g'G_i$恰好在$H$的同一轨道中，当且仅当$HgG_i = Hg'G_i$；这时它们的稳定子在$H$中共轭。

顶点$G_i$位于不同的轨道中，而$c$连接它们。所以这些顶点和$c$构成一棵子树，每个轨道至多在其中有一个顶点，并且我们可以选取$T_0$使它包含这些顶点。
:::

这是**库罗什子群定理**。例如，设$H$为映射$\mathbb{Z}/2 * \mathbb{Z}/3 \to \mathbb{Z}/2 \times \mathbb{Z}/3$的核。该映射在两个因子上都是单射，因此$H$仅与它们的所有共轭交于$1$。所以$H$是自由群。

::: check chk:bsth-structure
1. 设$G$作用在一棵树上，顶点只有一个轨道，边有两个轨道，且各边的稳定子都是平凡群。$G$具有什么形式？
2. 设$H$是映射$\mathbb{Z}/2 * \mathbb{Z}/2 * \mathbb{Z}/2 \to \mathbb{Z}/2$的核，且该映射在每个因子上是单射的。群$H$是什么？
3. $\mathbb{Z}^2$是否是有限群的自由积的一个子群？
:::
