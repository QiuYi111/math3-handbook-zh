---
title: 紧致连通群的结构
---

群$U(2)$不是环面与$SU(2)$的乘积，但几乎是的。每个酉矩阵都可写成$zk$，其中$z$是标量，$k \in SU(2)$；只有数对$(z, k)$和$(-z, -k)$给出同一个矩阵。因此$U(2) = (U(1) \times SU(2))/\{\pm(1, I)\}$。本节证明每个紧连通群都有这样的形式。关键一步是韦伊定理：若紧连通群的李代数的中心为$0$，则其单连通覆盖群是紧的。

## 两个引理

::: lemma lem:ccls-pi1-generated (有限生成的基本群) {lean="none: Mathlib has the fundamental group of a space, but not this result for compact manifolds"}
设$M$为一个紧致连通流形。则群$\pi_1(M)$是有限生成的。
:::

::: proof
设$p \colon \widetilde M \to M$为universal covering，其deck变换群为$\Gamma \cong \pi_1(M)$。该群使每条纤维上的点作传递排列（@thm:covr-deck-group）。$\widetilde M$中的每个点都有一个邻域，其闭包是紧致的。这些邻域的像为开集，并覆盖$M$，因此其中有限多个足以覆盖。令$U$为这些有限个邻域的并集。则$\overline U$是紧致的，$p(U) = M$，且集合$\gamma U$与$\gamma \in \Gamma$覆盖$\widetilde M$。令$S = \{\gamma \in \Gamma : \gamma U \cap U \ne \varnothing\}$。

*$S$是有限的。* 假设$\gamma_n \in S$有无穷多个不同的元素。选取$x_n \in U$，使$\gamma_nx_n \in U$。取子列后，在$\overline U$中，$x_n \to x$且$\gamma_nx_n \to y$。由于$p(\gamma_nx_n) = p(x_n)$，我们得到$p(x) = p(y)$，所以$y = \delta x$，其中$\delta \in \Gamma$。设$V$为$x$的一个开邻域，在此邻域上$p$是单射。当$n$充分大时，点$x_n$和$\delta^{-1}\gamma_nx_n$都在$V$中，并且$p$在这两点取相同的值。所以$\delta^{-1}\gamma_nx_n = x_n$。有不动点的覆盖变换是恒等变换，因此对所有充分大的$n$，$\gamma_n = \delta$。这是矛盾的。

$S$生成$\Gamma$。设$\Gamma'$是$S$生成的子群。开集$\bigcup_{\gamma \in \Gamma'}\gamma U$和$\bigcup_{\gamma \notin \Gamma'}\gamma U$覆盖$\widetilde M$。若它们有公共点，则$\gamma'u = \gamma u'$与$\gamma' \in \Gamma'$、$\gamma \notin \Gamma'$及$u, u' \in U$。于是$\gamma'^{-1}\gamma \in S$，故$\gamma \in \Gamma'$，矛盾。所以这两个集合不相交。由于$\widetilde M$是连通的，且第一个集合非空，第二个集合为空。因此$\Gamma' = \Gamma$。
:::

对于第二个引理，设$T$是紧连通群$G$的一个极大 torus。设$\mathbb{Z}\Phi \subseteq X^*(T)$是根所生成的晶格，且
$$ P = \{ \lambda \in i\mathfrak{t}^* : \lambda(\alpha^\vee) \in \mathbb{Z} \text{ for all } \alpha \in \Phi \} . $$ {#eq:ccls-weight-lattice}
若$\mathfrak{g}$的中心为$0$，则$\Phi$是$\mathfrak{g}_{\mathbb{C}}$（@prop:mtor-roots-a9）的根系，而$P$是其权重格（@def:hwm-weight-lattice）。

::: lemma lem:ccls-center-bound (中心与格) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设$G$是紧致连通李群，$T$是它的一个极大环面。

1. $Z(G)$同构于群$\operatorname{Hom}(X^*(T)/\mathbb{Z}\Phi, U(1))$。
2. $\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$。若$\mathfrak{g}$的中心是$0$，则$\mathbb{Z}\Phi$在$P$中的指数有限，且$|Z(G)|$是$\mathbb{Z}\Phi$在$X^*(T)$中的指数。因此$|Z(G)| \le [P : \mathbb{Z}\Phi]$。
:::

::: proof
*第一部分。* 元素$t \in T$给出从$X^*(T)$到$U(1)$的同态$\lambda \mapsto e^\lambda(t)$。当$T = U(1)^r$时，有$X^*(T) \cong \mathbb{Z}^r$，而$t = (t_1, \dots, t_r)$对应到在基上取值为$t_1, \dots, t_r$的同态。于是得到从$T$到$\operatorname{Hom}(X^*(T), U(1))$的同构。由@eq:mtor-center-roots可知，$t$是中心元素，当且仅当对所有$\alpha \in \Phi$都有$e^\alpha(t) = 1$。这意味着$t$对应的同态在$\mathbb{Z}\Phi$上取值为$1$。这样的同态正是商群$X^*(T)/\mathbb{Z}\Phi$的同态。

*第二部分。* 按定义，根是$X^*(T)$中的元素。由@thm:mtor-su2-root可知，每个$\alpha^\vee$都在$X_*(T)$中，而$X^*(T)$的元素在$X_*(T)$上取整数值。因此$X^*(T) \subseteq P$。若$\mathfrak{g}$的中心是$0$，则由@prop:hwm-index可知该指数有限。有限阿贝尔群$A$是若干循环群的直和，因此$\operatorname{Hom}(A, U(1))$有$|A|$个元素。
:::

## 韦伊的有限覆盖定理

::: theorem thm:ccls-weyl-finite (韦伊的万有覆盖定理) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
设$G$是一个紧致连通李群，其李代数的中心为$0$。则$\pi_1(G)$和$Z(G)$是有限的，且万有覆叠群$\widetilde G$是紧致的。
:::

::: proof
@lem:ccls-center-bound的界限适用于每个具有代数$\mathfrak{g}$的紧连通群。如果$\pi_1(G)$为无限，则存在中心大小任意的此类群。

设$\Gamma \subseteq \widetilde G$是覆盖$\widetilde G \to G$的核。它是离散的中心子群，同构于$\pi_1(G)$（@thm:lcor-universal-cover-group）。由@lem:ccls-pi1-generated，阿贝尔群$\Gamma$是有限生成的。所以它是循环群的有限和（@thm:snf-structure）。假设$\Gamma$是无限的。那么其中一个循环群是$\mathbb{Z}$，于是对每个$m \ge 1$都存在指数为$m$的子群$\Gamma_m \subseteq \Gamma$。群$G_m = \widetilde G/\Gamma_m$是连通李群，其李代数为$\mathfrak{g}$，而$G_m \to G$是$m$层覆盖。到紧空间有有限层覆盖映射的空间是紧的。所以$G_m$是紧的，并且它的中心包含有$m$个元素的$\Gamma/\Gamma_m$。

固定$\mathfrak{g}$的一个极大阿贝尔子代数$\mathfrak{t}$。由@prop:mtor-maximal可知，它是每个$G_m$中极大环面的李代数。根、余根以及$P$只依赖于$\mathfrak{t} \subseteq \mathfrak{g}$，所以数值$[P : \mathbb{Z}\Phi]$对所有$m$都相同。由@lem:ccls-center-bound可得，对所有$m$都有$m \le [P : \mathbb{Z}\Phi]$。这是矛盾。因此$\Gamma$是有限的，且$\widetilde G$是紧致的，因为它以$|\Gamma|$个层覆盖$G$。由@lem:ccls-center-bound可知$G$的中心是有限的。
:::

对$U(1)$而言定理不成立：它的万有覆盖群是$\mathbb{R}$。因此中心必须是$0$。

## 结构定理

::: theorem thm:ccls-structure (紧致连通群的结构) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
设$G$为一个紧致连通李群，其中$\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$如@eq:mtor-split所述。设$A$为$Z(G)$的恒等分量，$\widetilde S$为具有李代数$\mathfrak{s}$的单连通李群。

1. $A$是一个具有李代数$\mathfrak{z}$的环面，且$\widetilde S$是紧致的。
2. 设$p \colon \widetilde S \to G$是具有导数$\mathfrak{s} \subseteq \mathfrak{g}$的同态。映射$m \colon A \times \widetilde S \to G$、$m(a, k) = a\,p(k)$是满同态且是覆叠映射。其核$\Gamma$是有限的且位于中心。所以
$$ G \cong (A \times \widetilde S)/\Gamma . $$ {#eq:ccls-structure}
3. $p(\widetilde S)$是换位子群$[G, G]$。因此$[G, G]$是闭连通子群，其李代数为$\mathfrak{s}$，且$G = A \cdot [G, G]$。
:::

::: proof
*第一部分。* $Z(G)$在$G$中闭，其李代数为$\mathfrak{z}$（@cor:gliea-center）。因此$A$是紧致连通阿贝尔李群，也就是环面。$\mathfrak{s}$的基灵型是负定的。由@thm:lhaa-compact-algebra可知，存在一个李代数为$\mathfrak{s}$的紧致李群，我们取它的单位连通分支。其李代数的中心是$0$。因此由@thm:ccls-weyl-finite可知，它的万有覆盖群$\widetilde S$是紧致的。

*第二部分。* 由@thm:lcor-integrate可知同态$p$存在。由于$A$是中心元素，$m$是群同态。其微分是从$\mathfrak{z} \oplus \mathfrak{s}$到$\mathfrak{g}$的映射$(Z, X) \mapsto Z + X$，它是双射。由@lem:lcor-covering-hom可知，$m$是满射，且是以离散中心群为核的覆盖映射。紧群$A \times \widetilde S$的离散闭子群是有限的。

*第三部分.* 设 $K = p(\widetilde S)$。它紧致，因此闭合，其李代数为 $\mathfrak{s}$。由第2部分可知 $G = AK$，其中 $A$ 是中心的，故 $[G, G] = [K, K] \subseteq K$。对于另一包含关系，我们证明 $K$ 由交换子生成。像 $\varphi_\alpha(SU(2))$ 中的元素满足 $\alpha \in \Phi$（@thm:mtor-su2-root）属于 $K$。它们的李代数张成 $\mathfrak{s}$，因为元素 $i\alpha^\vee$ 在 $\mathbb{R}$ 上张成 $\mathfrak{t}_{\mathfrak{s}}$，根空间则提供其余部分。设 $X_1, \dots, X_d$ 为 $\mathfrak{s}$ 的一组基，来自这些代数。映射 $(t_1, \dots, t_d) \mapsto \exp(t_1X_1) \cdots \exp(t_dX_d)$ 在 $0$ 处的导数是双射，因此其像包含 $e$ 附近的某个邻域在 $K$ 中。由于 $K$ 连通，子群 $\varphi_\alpha(SU(2))$ 生成 $K$。$SU(2)$ 中的任一元素与某个 $d(2t)$ 共轭。利用 @eq:mtor-j 的矩阵 $J$，有 $Jd(t)^{-1}J^{-1} = d(t)$，所以 $d(2t) = d(t)Jd(t)^{-1}J^{-1}$ 是一个交换子。故 $K \subseteq [G, G]$。
:::

::: corollary cor:ccls-semisimple (紧致半单群) {lean="none: the proof needs the theorem of Weyl on the universal covering, which this library has not stated yet"}
对紧致连通李群$G$，下列条件等价：$\mathfrak{g}$的中心是$0$；$Z(G)$是有限的；$\pi_1(G)$是有限的；$G = [G, G]$。这样的群称为半单群。
:::

::: proof
若$\mathfrak{z} = 0$，则由@thm:ccls-weyl-finite可知中心与$\pi_1(G)$都是有限的，由@thm:ccls-structure可得$G = [G, G]$。现设$\mathfrak{z} \ne 0$。则$Z(G)$包含环面$A \ne \{e\}$。群$[G, G]$的维数比$G$小。而$\mathfrak{z} \times \widetilde S$是覆盖$G$的单连通群，且不紧致。所以该覆盖有无穷多个层，因此$\pi_1(G)$是无限的。
:::

依此约定，平凡群是半单群。

::: example ex:ccls-unitary-structure (酉群)
对$G = U(n)$，有$\mathfrak{z} = i\mathbb{R}I$和$\mathfrak{s} = \mathfrak{su}(n)$。因此$A$是标量群，且$\widetilde S = SU(n)$。$m(z, k) = zk$的核由满足$\zeta^n = 1$的数对$(\zeta^{-1}, \zeta I)$组成。因此$U(n) \cong (U(1) \times SU(n))/(\mathbb{Z}/n)$。对$n = 2$，我们从@fig:ccls-structure的格中可以看出覆盖关系。在$i\mathfrak{t}$中，把$\operatorname{diag}(x, y)$记作$(x, y)$。$U(2)$的余特征是$\mathbb{Z}^2$中的点。$U(1) \times SU(2)$的余特征是$(1, 1)$与$(1, -1)$的整系数线性组合。它们构成指数为$2$的子格，而$2$是核的阶。
:::

::: figure fig:ccls-structure {fig=g12-ccls-structure width=1.0}
$U(2)$的平面$i\mathfrak{t}$中的余特征。左图：万有覆盖群$\mathbb{R} \times SU(2)$只有余根$(1, -1)$的倍数，即实心点。中图：$U(1) \times SU(2)$。右图：$U(2)$，包含$\mathbb{Z}^2$的所有点。点越多，群越小。
:::

::: check chk:ccls-structure
1. 将$SO(4)$写成@eq:ccls-structure的形式。$A$、$\widetilde S$和$\Gamma$是什么？
2. 为什么@lem:ccls-pi1-generated要求$M$是紧致的？举出一个基本群不是有限生成的连通曲面。
3. $[G, G]$对于$G = U(n)$是什么？
:::
