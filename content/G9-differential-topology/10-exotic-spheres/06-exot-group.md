---
title: 同伦球面构成的群
---

有多少个奇异球面？一张列表本身没有结构。但两个球面可以取连通和，结果仍是一个球面。凯尔瓦伊和米尔诺发现，这使得同一维的所有同伦球面构成一个群 [@kervairemilnor1963]。

连通和依赖于定向。因此现在所有同伦球面都是定向的，且$-\Sigma$是$\Sigma$取反向定向。$\Sigma$到$\Sigma'$的*定向 h-配边*是定向 h-配边$W$，满足$\partial W = \Sigma' - \Sigma$。

::: definition def:exot-theta (群$\Theta_n$) {lean="none: Mathlib has no cobordism relation and no connected sum"}
设$n \geq 3$。$\Theta_n$是所有维数为$n$的定向同伦球面在定向 h-配边下的集合。在连通和下，它是维数为$n$的**同伦球面群**。
:::

::: theorem thm:exot-group (凯尔瓦伊与米尔诺) {lean="none: Mathlib has no cobordism relation and no connected sum"}
设 $n \geq 3$。

1. $[\Sigma] + [\Sigma'] = [\Sigma \# \Sigma']$在$\Theta_n$上是良定义的。它使$\Theta_n$成为交换群，幺元为$[S^n]$，并且$-[\Sigma] = [-\Sigma]$。
2. $[\Sigma] = 0$，当且仅当$\Sigma$是紧致单连通流形的边界，且该流形具有一点的上同调。
3. 对于$n \geq 5$，两个定向同伦球面属于同一个类，当且仅当存在保持定向的微分同胚。对于$n \geq 5$，类$[\Sigma]$为$0$，当且仅当$\Sigma$微分同胚于$S^n$。
:::

证明占本节的大部分。步骤是：关系、配边之和、群律和逆元。

## 两个配边之和

*同伦球面的连通和仍是同伦球面。* $\Sigma \# \Sigma'$的两部分都由@exr:hcob-minus-disc单连通，且交于$S^{n-1}$。所以$\Sigma \# \Sigma'$是单连通的。由@prop:tubn-sum-homology，它具有$S^n$的上同调；由对偶性，具有$S^n$的同调。

*这个关系是等价关系。* 柱体$[0, 1] \times \Sigma$说明$\Sigma \sim \Sigma$。若$W$从$\Sigma$到$\Sigma'$，则$-W$从$\Sigma'$到$\Sigma$。设$W$从$\Sigma$到$\Sigma'$，而$W'$从$\Sigma'$到$\Sigma''$。则由 van Kampen 定理，$W \cup_{\Sigma'} W'$是单连通的。由切除有$H_*(W \cup W', W) \cong H_*(W', \Sigma') = 0$，并且$H_*(W, \Sigma) = 0$。所以$H_*(W \cup W', \Sigma) = 0$，而@prop:hcob-homology-form说明这个并是 h-配边。

::: lemma lem:exot-sum-cobordism (h-配边加一个球面) {lean="none: Mathlib has no cobordism relation and no connected sum"}
设$n \geq 3$，设$W$是从$\Sigma_0$到$\Sigma_1$的定向 h-配边，设$\Sigma'$是定向同伦球面。所有球面的维数都是$n$。则存在从$\Sigma_0 \# \Sigma'$到$\Sigma_1 \# \Sigma'$的定向 h-配边。
:::

::: proof
*计划。* 连通和就是挖去一个圆盘，再粘入$\Sigma'$的其余部分。我们沿一条穿过$W$的弧，对所有时间$t \in [0, 1]$同时这样做。

*管子。* $W$连通，维数为$n + 1 \geq 4$。因此存在一条光滑嵌入弧$c \colon [0, 1] \to W$，从$\Sigma_0$的一点到$\Sigma_1$的一点，两端垂直于边界，其余部分位于内部。因为可以取一条路径，它在两端的领域内是直的；且当维数至少为$3$时，一般位置的路径没有自交点。弧的法丛是平凡的。所以弧的一个管邻域是一个嵌入。
$$ A \colon D^n \times [0, 1] \to W , \qquad A(\mathbf{0}, t) = c(t) , \qquad A(D^n \times i) \subset \Sigma_i \ \text{ for } i = 0, 1 . $$ {#eq:exot-tube}
选择$A$，使得$t$的方向后接$D^n$的正向标架，在$W$中为正向。由于$\partial W = \Sigma_1 - \Sigma_0$，$A(\cdot, 0)$和$A(\cdot, 1)$都保持定向。

*粘合。* 设$g \colon D^n \to \Sigma'$是反转定向的嵌入。设$V$是$X = W \setminus c([0, 1])$与$Y = (\Sigma' \setminus g(\mathbf{0})) \times [0, 1]$按下列方式粘合的并集：
$$ A(\rho u, t) \sim \bigl( g((1 - \rho)u), \, t \bigr) , \qquad 0 < \rho < 1 , \ u \in S^{n-1} . $$ {#eq:exot-sum-gluing}
用$t$的方向后接$\Sigma'$的定向来给$Y$定向。我们用微分同胚粘合开集，所以没有角点。它保持定向，因为$g$和$\rho \mapsto 1 - \rho$都反转定向。$V$是两个紧致部分的并，其中第一部分$\rho \geq \frac12$，第二部分$\rho \leq \frac12$，它们在$\rho = \frac12$处相交。所以$V$是紧致 Hausdorff 空间。对于$t = 0$和$t = 1$，由@cor:tubn-cut可知两端是$V_0 = \Sigma_0 \# \Sigma'$和$V_1 = \Sigma_1 \# \Sigma'$。因此$\partial V = V_1 - V_0$。@fig:exot-sum-tube展示了各部分。

*$V$是单连通的。* 该弧的余维数为$n \geq 3$。所以由@prop:trnv-complement的第2部分，$X$的内部是单连通的；加上一个领域后，$X$也是单连通的。由@exr:hcob-minus-disc，$Y$是单连通的。集合$Z = X \cap Y$为$S^{n-1} \times (0, 1) \times [0, 1]$，它是道路连通的。由@thm:svk-van-kampen，$V$是单连通的。

*同调。* 我们用$X_0$、$Y_0$、$Z_0$记$X$、$Y$、$Z$中满足$t = 0$的部分，即$V_0$中的部分。包含映射$Y_0 \to Y$和$Z_0 \to Z$是同伦等价。我们比较两个 Mayer-Vietoris 序列对。

首先，$W$是$X$与开管的并，交集为$Z$。同样，$\Sigma_0$是$X_0$与一个开圆盘的并，交集为$Z_0$。该包含映射对$\Sigma_0 \to W$、对圆盘与管、以及对$Z_0 \to Z$诱导同构。由五引理，它诱导同构$H_*(X_0) \cong H_*(X)$。

其次，$V = X \cup Y$与$V_0 = X_0 \cup Y_0$，交集为$Z$和$Z_0$。现在已知$X$、$Y$和$Z$的同构。由五引理，$H_*(V_0) \cong H_*(V)$。所以$H_*(V, V_0) = 0$，而由@prop:hcob-homology-form，$V$是 h-配边。
:::

## 群律与逆元

::: proof of="thm:exot-group"
*和是良定义的。* 设$\Sigma_0 \sim \Sigma_1$且$\Sigma'_0 \sim \Sigma'_1$。由@lem:exot-sum-cobordism和@thm:tubn-connected-sum的第2部分
$$ \Sigma_0 \# \Sigma'_0 \sim \Sigma_1 \# \Sigma'_0 \cong \Sigma'_0 \# \Sigma_1 \sim \Sigma'_1 \# \Sigma_1 \cong \Sigma_1 \# \Sigma'_1 . $$ {#eq:exot-sum-defined}
这里，保持定向的微分同胚$\alpha \colon \Sigma \to \Sigma'$给出一个 h-配边：柱体$[0, 1] \times \Sigma$，其中通过$\alpha$把端面$1 \times \Sigma$与$\Sigma'$等同起来。

*运算法则。* 由@thm:tubn-connected-sum，和是可交换且结合的，并且$\Sigma \# S^n \cong \Sigma$。

*第2部分。* 设$\Sigma = \partial P$，其中$P$是紧致的、单连通的，其同调群与一个点相同。从$P$的内部移去一个小圆盘$D$的内部。剩下的部分$V$由@prop:trnv-complement知是单连通的，因为一个点的余维数是$n + 1 \geq 3$。由割补法得$H_*(V, \partial D) \cong H_*(P, D) = 0$。我们给$P$定向，使得$\partial V = \Sigma - \partial D$。于是$V$是从$S^n$到$\Sigma$的h-配边，且$[\Sigma] = 0$。反之，设$V$是从$S^n$到$\Sigma$的h-配边。那么$P = D^{n+1} \cup V$是单连通的，且$H_*(P, D^{n+1}) \cong H_*(V, S^n) = 0$。

*逆映射。* 设$f \colon D^n \to \Sigma$是一个保持定向的嵌入，并设$\Sigma^\circ = \Sigma \setminus f(\operatorname{int} D^n)$。设$P$是$\Sigma^\circ \times [0, 1]$带光滑角点的乘积，如@prop:tubn-corners所述。它的边界由$\Sigma^\circ$的两个副本和它们之间的条带$\partial\Sigma^\circ \times [0, 1]$组成。该条带是一个边界领。所以由@cor:tubn-cut知，$\partial P$是$\Sigma^\circ$的对合。这两个副本中有一个具有相反的定向。

同一个对合就是$\Sigma \# (-\Sigma)$：作为嵌入到$-\Sigma$中，映射$f$反转定向，所以我们可以取$g = f$于@eq:tubn-connected-sum中，此时粘合映射$g \circ f^{-1}$是恒等映射。由@exr:hcob-minus-disc知，$\Sigma^\circ$是单连通的，其同调群与一个点相同，因此$P$也是如此。由第2部分知$[\Sigma \# (-\Sigma)] = 0$。

*第3部分。* 这是@cor:hcob-diffeomorphic的第2部分。一个在$\Sigma$与$S^n$之间反转定向的微分同胚，在对$S^n$作反射后，就变成保持定向的微分同胚。
:::

::: figure fig:exot-sum-tube {fig=g9-exot-sum-tube width=1.0}
@lem:exot-sum-cobordism的证明，图中画的是球面的一维情形。(a) h-配边$W$，其中有弧$c$和管状区域$A$。(b) $\Sigma'$去掉一个圆盘后与$[0, 1]$的乘积。(c) 得到的结果$V$，它从$\Sigma_0 \# \Sigma'$到$\Sigma_1 \# \Sigma'$。
:::

*第七维。* 由于$\Omega_7 = 0$，正如我们在@sec:exot-invariant中所述，每个定向同伦7-球面都有一个定义好的数$\ell$。由@cor:hcob-diffeomorphic知，同一类中的两个这样的球面通过一个保持定向的映射微分同胚，因此它们有相同的$\ell$。由@thm:exot-milnor-invariant知，$\ell$是一个同态$\Theta_7 \to \mathbb{Z}/7$。满足$h + j = 1$和$[\Sigma_E]$的元素$[M_{h,j}]$位于$\Theta_7$中。

*小维数。* 当$n = 2$时，由@thm:hndl-surfaces知每个同伦球面都是$S^2$。当$n = 3$时，由佩雷尔曼定理[@perelman2002]知每个同伦球面都是$S^3$。所以$\Theta_3 = 0$。当$n = 4$时，Kervaire和Milnor证明了$\Theta_4 = 0$[@kervairemilnor1963]。这说明每个同伦4-球面都与$S^4$h-配边。这并没有说它与$S^4$微分同胚，因为h-配边定理要求$\dim W \geq 6$。

## 扭曲球面

根据斯马尔定理，同伦球由两个盘构成。因此所有信息都包含在粘合映射中。

::: definition def:exot-twisted-sphere (扭曲球面) {lean="none: Mathlib has no gluing of manifolds with boundary"}
设$\varphi$是$S^{n-1}$上保持定向的微分同胚，$n \geq 2$。这个带定向的闭流形
$$ \Sigma_\varphi = D^n \cup_\varphi (-D^n) $$ {#eq:exot-twisted}
就是$\varphi$的**扭曲球面**。第一个圆盘边界上的点$x$与第二个圆盘上的点$\varphi(x)$视为同一点。
:::

$-D^n$的边界是$-S^{n-1}$。所以$\varphi$反转边界定向，由@prop:tubn-gluing的第4部分可知两个圆盘的定向相配。

::: proposition prop:exot-twisted (扭曲球面) {lean="none: Mathlib has no gluing of manifolds with boundary"}
1. $\Sigma_\varphi$同胚于$S^n$。
2. 存在保持定向的微分同胚$\Sigma_\varphi \to S^n$，当且仅当$\varphi$能延拓为$D^n$的微分同胚。
3. 设$n \geq 6$。对于每个维数为$n$的定向同伦球面$\Sigma$，都存在一个$\varphi$和一个保持定向的微分同胚$\Sigma \cong \Sigma_\varphi$。
:::

::: proof
*第1部分。* 这就是@eq:hcob-cone。

*第2部分。* 设$\Phi$是$D^n$上延拓了$\varphi$的微分同胚。它保持定向，因为$\varphi$保持定向。第一个圆盘上的恒等映射与第二个圆盘上的$\Phi^{-1}$拼合在一起，由@prop:tubn-isotopic-gluing的第2部分得到从$\Sigma_\varphi$到$\Sigma_{\mathrm{id}} = S^n$的微分同胚。

反之，设$F \colon \Sigma_\varphi \to S^n = D^n \cup_{\mathrm{id}} (-D^n)$是保持定向的微分同胚。$F$在第一个圆盘上的限制，以及$S^n$中第一个圆盘的包含映射，都是保持定向的嵌入$D^n \to S^n$。由@thm:tubn-disc知，$S^n$的一个微分同胚把其中一个变为另一个。我们将$F$与它复合。于是可以假定$F$是从第一个圆盘到第一个圆盘的恒等映射。那么$F$通过$D^n$的一个微分同胚$\beta$把第二个圆盘映到第二个圆盘。设$x \in S^{n-1}$是第一个边界上的点。在$\Sigma_\varphi$中它是第二个圆盘上的点$\varphi(x)$，而在$S^n$中它是第二个圆盘上的点$x$。所以$\beta(\varphi(x)) = x$，且$\beta^{-1}$延拓了$\varphi$。

*第3部分。* 设$f \colon D^n \to \Sigma$是保持定向的嵌入。由@thm:hcob-poincare的第1部分，存在微分同胚$g$，把$D^n$映满$\Sigma \setminus f(\operatorname{int} D^n)$。如果$g$也保持定向，就把它与$D^n$的反射复合。于是$g$反转定向。在$S^{n-1}$上定义$\varphi = g^{-1} \circ f$。由@cor:tubn-cut知，$\Sigma$是两个圆盘的并，粘合映射为$\varphi$，第二个圆盘的定向来自$-D^n$。
:::

@fig:exot-twisted展示了第2部分的两面。当$n = 5$时，第3部分也成立，因为每个同伦5-球面都微分同胚于$S^5$，如我们在@sec:hcob-spheres中所述。

::: figure fig:exot-twisted {fig=g9-exot-twisted width=1.0}
一个扭曲球面。(a) 两个圆盘及其边界之间的微分同胚$\varphi$。(b) 若$\varphi$能延拓为圆盘上的微分同胚$\Phi$，则$\Phi^{-1}$消除第二个圆盘上的扭曲。(c) 从中心发出的射线总能给出延拓。它是同胚，但一般中心处没有导数。
:::

::: corollary cor:exot-diffeomorphism-s6 ($S^6$的一个微分同胚) {lean="none: it needs an exotic sphere, and Mathlib has none"}
存在一个保持定向的$S^6$的微分同胚，它不能延拓为$D^7$的微分同胚。
:::

::: proof
由@prop:exot-twisted的第3部分，$M_{2,-1} \cong \Sigma_\varphi$对$S^6$的某个微分同胚$\varphi$成立。如果$\varphi$能延拓到$D^7$，那么$M_{2,-1}$将与$S^7$微分同胚。这与@thm:exot-seven-spheres矛盾。
:::

由@exr:hcob-linear-gluing的第3部分，这样的$\varphi$也不同伦于恒等映射。所以维数为$n$的奇异球面能告诉我们关于$S^{n-1}$的微分同胚的信息。@exr:exot-mapping-class更进一步。

::: check chk:exot-group
1. 设$\Sigma$是一个维数为$7$的定向同伦球面，它有一个到自身的反转定向的微分同胚。这对$[\Sigma] \in \Theta_7$意味着什么？
2. @lem:exot-sum-cobordism的证明在哪里用到$n \geq 3$？
3. 证明 $[M_{2,-1}] + [M_{4,-3}]$ 的数值是 $\ell = 0$。是否可以推断其和为 $S^7$？
4. 设$\varphi$和$\psi$是$S^{n-1}$上保持定向的微分同胚，且$\psi$能延拓到$D^n$。证明$\Sigma_{\varphi\psi} \cong \Sigma_\varphi$。
:::
