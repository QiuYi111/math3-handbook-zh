---
title: 圆盘与球面
---

如何辨认一个圆盘？每个只有一个0-柄而没有其他柄的紧致流形都是一个圆盘。但这样的分解从哪里来？h-配边定理从同调得到它。

## 圆盘

::: theorem thm:hcob-disc (辨认圆盘) {lean="none: Mathlib has no handle decompositions"}
设$M$是一个带边界的$n \geq 6$维紧致流形。设$M$和$\partial M$是单连通的，且设$M$具有与一个点相同的同调。那么$M$微分同胚于$D^n$。
:::

::: proof
设$B$是$M$内部的一个闭合圆盘，且$W = M \setminus \operatorname{int} B$。这是一个从$V = \partial B \cong S^{n-1}$到$V' = \partial M$的cobordism。两个端面都是单连通的。流形$W$是$M$去掉$B$中心后的变形退化。一个点的余维数为$n \geq 3$，因此$\pi_1(W) \cong \pi_1(M) = 1$在$M$内部由@prop:trnv-complement给出。通过割补（@thm:exc-excision，以稍大的圆盘为准）得$H_*(W, V) \cong H_*(M, B)$，且这等于$0$，因为$M$和$B$具有点的同调。所以@thm:hcob-h-cobordism给出了从$W$到$S^{n-1} \times [0, 1]$的微分同胚，且在$V$上恒等。因此$M$是$B$加上一个外侧边带，而这就是一个圆盘。
:::

对$\partial M$的条件是必要的，并且不能由其他条件推出。对于$n \geq 3$，圆盘的边界是单连通的。在$4$维中，存在边界不是单连通的紧致可缩流形（@exr:hcob-mazur），所以它们不是圆盘。下一个例子说明因子$[0, 1]$对这样的流形的影响。

::: example ex:hcob-contractible-product (可缩流形与区间的乘积)
设$M$是一个$m \geq 5$维紧致可缩流形。把$M \times [0, 1]$的棱角磨光（@prop:tubn-corners）。所得结果是可缩的。它的边界由$M \times 0$、$M \times 1$以及它们之间的领圈$\partial M \times [0, 1]$组成，所以它是$M$的两份沿$\partial M$粘合而成。由@exr:hcob-contractible，边界$\partial M$具有与$S^{m-1}$相同的同调，所以它是连通的。由 van Kampen 定理（@thm:svk-van-kampen），这个并的基本群由$M$的两份的基本群生成，而这些都是平凡的。因此无论$\partial M$的基本群是什么，边界都是单连通的。维数$m + 1$至少为$6$，由@thm:hcob-disc，
$$ M \times [0, 1] \cong D^{m+1} . $$ {#eq:hcob-times-interval}
所以，$M$位于$S^m = \partial D^{m+1}$中。如果$\partial M$不是单连通的，那么$M$不是圆盘，但$M \times [0, 1]$是圆盘。
:::

## 球面

::: definition def:hcob-homotopy-sphere (同伦球面) {lean="none: Mathlib states the conjecture for manifolds that are homotopy equivalent to a sphere and has no name for them"}
设$n \geq 2$。$n$维**同伦球面**是一个闭的、单连通的$n$维流形，它的同调群与$S^n$相同。
:::

这个名字是有理由的，我们不予证明地说明。由 Hurewicz 和 Whitehead 定理，这样一个流形同伦等价于$S^n$[@hatcher2002，第4.2节]。它是否甚至同胚于$S^n$的问题就是**广义庞加莱猜想**。对于$n = 3$，这要追溯到庞加莱[@poincare1904]。

下一个定理来自切去两个圆盘，如图@fig:hcob-two-discs所示。

::: theorem thm:hcob-poincare (斯梅尔) {lean="none: Mathlib has the statement of the conjecture as a wanted result, without a proof"}
设$\Sigma$是一个$n \geq 6$维同伦球面。

1. 对于每个光滑嵌入$f \colon D^n \to \Sigma$，补集$\Sigma \setminus f(\operatorname{int} D^n)$微分同胚于$D^n$。
2. 存在$S^{n-1}$的一个微分同胚$\varphi$，使得$\Sigma \cong D^n \cup_\varphi D^n$。
3. $\Sigma$同胚于$S^n$。
:::

::: proof
*第一部分.* 补集 $M$ 是一个带边界的紧致流形，其边界 $S^{n-1}$ 是单连通的。由 @exr:hcob-minus-disc 可知 $M$ 是单连通的，且同调群与一个点相同。因此 @thm:hcob-disc 成立。

*第2部分。* 由@cor:tubn-cut，$\Sigma$由$f(D^n)$和$M$沿它们的边界粘合而成。两者都是圆盘。由@prop:tubn-isotopic-gluing的第2部分，到$D^n$的微分同胚把粘合映射变成$S^{n-1}$的一个微分同胚$\varphi$。

*第3部分。* 球面$S^n$是$D^n \cup_{\mathrm{id}} D^n$，即两个半球。定义
$$ D^n \cup_\varphi D^n \to D^n \cup_{\mathrm{id}} D^n , \qquad x \mapsto x \ \text{ on the first disc,} \qquad \rho u \mapsto \rho \, \varphi^{-1}(u) \ \text{ on the second,} $$ {#eq:hcob-cone}
其中$0 \leq \rho \leq 1$和$u \in S^{n-1}$。第一个圆盘上的点$u$粘到第二个圆盘的$\varphi(u)$上，并且两者都映到$u$。所以这个映射是良定义的。它是连续的双射，而且这些空间是紧致豪斯多夫空间。因此它是同胚。
:::

::: figure fig:hcob-two-discs {fig=g9-hcob-two-discs width=1.0}
一个同伦球面。(a) 两个小圆盘$B_1$和$B_2$以及它们边界之间的配边$W$。(b) $W$是一个圆柱，所以球面在下方是一个圆盘，在中间是一个圆柱，在上方是一个圆盘。(c) 把这个圆柱加到其中一个圆盘上。这两个圆盘通过球面$S^{n-1}$的一个微分同胚$\varphi$粘合在一起。
:::

同胚@eq:hcob-cone把射线映成射线。在第二个圆盘的中心处，它可微仅当$\varphi^{-1}$是某个线性映射的限制。因为在$\mathbf{0}$处的导数将是一个线性映射，且它在单位球面上等于$\varphi^{-1}$。我们可以寻找另一个光滑的映射。但微分同胚$\varphi$可能属于一种根本无法延拓为圆盘微分同胚的类型。第10章表明，$n = 7$时就是这种情况。所以第3部分用“同胚”是正确的。

*第五维。* 该证明对$n = 5$不成立，因为$W$的维数是$5$。结果仍然成立，甚至更进一步：每一个维度为$5$的同伦球都与$S^5$微分同胚。我们不给出完整证明。Kervaire 和 Milnor 证明这样的$\Sigma$是某个紧致合同可缩 6 维流形的边界 [@kervairemilnor1963]。由@thm:hcob-disc可知该流形是$D^6$，所以$\Sigma \cong S^5$。缺失的步骤是关于边界的定理，它需要手术理论以及关于球面同伦群的事实。

## h-配边且微分同胚

::: corollary cor:hcob-diffeomorphic (流形的类) {lean="none: Mathlib has no cobordism relation"}
设$V$和$V'$是同维数的闭单连通流形，维数至少为$5$。

1. $V$和$V'$是h-配边的，当且仅当它们微分同胚。
2. 设二者都是定向的。存在从$\partial W = V' - V$出发的定向h-配边$W$，当且仅当存在保持定向的微分同胚$V \to V'$。
:::

::: proof
*第1部分。* 如果$W$是h-配边，则$\pi_1(W) \cong \pi_1(V) = 1$，且$H_*(W, V) = 0$。$W$的维数至少为$6$。所以由@thm:hcob-h-cobordism得$V \cong V'$。现在设$g \colon V \to V'$是微分同胚。柱体$[0, 1] \times V$是h-配边，两端为$0 \times V$和$1 \times V$，且$(1, x) \mapsto g(x)$把第二端与$V'$等同起来。

*第2部分。* 给$[0, 1] \times V$赋予乘积定向。在$1 \times V$处，外向方向是第一个基向量，所以这一端具有$V$的定向。另一端的定向相反。因此，对于保持定向的微分同胚$g$，柱体是定向的h-配边。反之，设$W$是这样的h-配边。微分同胚$\Psi \colon W \to [0, 1] \times V$在$V$上是$x \mapsto (0, x)$。在那里，两个定向都给出$-V$，而$W$是连通的，所以$\Psi$保持定向。于是它保持另一端的定向，并把$V'$映到$1 \times V$。
:::

这就是h-配边的用处。构造微分同胚很困难，但h-配边可以用手术来构造，并用同调来检验。第10章中，同一维数的同伦球构成一个群，以h-配边作为等价关系。由这个推论可知，从维数$5$起，该群在同伦球的微分同胚分类上给出了分类。

## 为什么需要基本群

::: example ex:hcob-homology-sphere (去掉两个圆盘的同调球面)
*一个3维流形。* 正二十面体的旋转构成群$A_5$，它有$60$个元素。单位四元数$S^3$到$\mathbb{R}^3$的旋转是一个二对一映射，它的原像是一个有$120$个元素的群$\Gamma$。我们断言：$\Gamma$等于它的换位子群$[\Gamma, \Gamma]$。群$A_5$是单群且不可交换，所以$[\Gamma, \Gamma]$满射到$A_5$上。绕三条两两垂直的轴的三次半周转属于$A_5$，它们的原像$\pm\mathbf{i}$、$\pm\mathbf{j}$、$\pm\mathbf{k}$属于$\Gamma$。$\mathbf{i}$和$\mathbf{j}$的换位子是$-1$。所以$[\Gamma, \Gamma]$包含每个元素的两个原像，它等于$\Gamma$。（我们把正二十面体转动到使这些轴就是坐标轴的位置。）

在$S^3$上左乘$\Gamma$的元素没有不动点，并且保持定向。所以$P = S^3/\Gamma$是一个闭的定向3维流形，具有$\pi_1(P) \cong \Gamma$（@thm:covr-orbit）。于是$H_1(P) = \Gamma/[\Gamma, \Gamma] = 0$，且$H_2(P) \cong H^1(P) = 0$。因此$P$与$S^3$有相同的同调，不是球面。它是庞加莱流形。

*更高维。* 设$P^\circ$是$P$去掉一个开球，并设$k \geq 3$。将$P^\circ \times D^k$的棱角磨光，取其边界
$$ \Sigma = P^\circ \times S^{k-1} \ \cup \ S^2 \times D^k , \qquad \dim \Sigma = k + 2 . $$ {#eq:hcob-thick-poincare}
由配对$(P, P^\circ)$的正合序列可知，流形$P^\circ$的同调与一点相同。所以$P^\circ \times D^k$也一样，由@exr:hcob-contractible可知$\Sigma$有球面的同调。它的基本群来自 van Kampen 定理。两块$S^2 \times D^k$和$S^2 \times S^{k-1}$都是单连通的，且$\pi_1(P^\circ \times S^{k-1}) \cong \pi_1(P^\circ) \cong \pi_1(P) = \Gamma$。所以$\pi_1(\Sigma) \cong \Gamma$。

*配边。* 从$\Sigma$中去掉两个不相交的开圆盘。剩下的$W$是从$S^{k+1}$到$S^{k+1}$的配边。对于$k \geq 4$，维数至少为$6$，两端单连通，且$H_*(W, V) = 0$，如同@thm:hcob-disc的证明中那样。@thm:hcob-h-cobordism只有一个假设不成立：$\pi_1(W) \cong \Gamma$。而$W$不是柱体，因为球面上的柱体是单连通的。所以$\Sigma$是一个同调球面，但它不是由两个圆盘组成的。
:::

::: check chk:hcob-spheres
1. 设$M$是一个具有$\partial M = S^5$和$H_3(M) = \mathbb{Z}^2$的紧致单连通6维流形。证明@thm:hcob-disc的哪一步失败了？
2. 设$\varphi$是线性映射的限制。为何@eq:hcob-cone在第二个圆盘上是光滑的？
3. @cor:hcob-diffeomorphic在哪里使用了维度$5$？
4. 在@ex:hcob-homology-sphere中，为何在计算$\pi_1(\Sigma)$时取$k \geq 3$？
:::
