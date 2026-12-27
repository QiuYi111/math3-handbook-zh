---
title: 根
---

极大环面$T$通过$\operatorname{Ad}$作用在$G$的李代数上。这个作用的权就是根。A9 用代数的方法求出它们，而这里的根则来自群本身。

::: definition def:mtor-roots (根) {lean="none: the definition uses the adjoint representation of a Lie group, which Mathlib does not have"}
设$T$是紧连通李群$G$的一个极大圆子群。对于$\lambda \in X^*(T)$，令$\mathfrak{g}_\lambda$为所有满足$\operatorname{Ad}(t)Z = e^\lambda(t)Z$（对所有$t \in T$成立）的$Z \in \mathfrak{g}_{\mathbb{C}}$的空间。紧李群$G$关于$T$的**根**是权重$\alpha \ne 0$，满足$\mathfrak{g}_\alpha \ne 0$。根的集合是$\Phi$。
:::

算子$\operatorname{Ad}(t)$在$\mathfrak{g}_{\mathbb{C}}$（@thm:lhaa-averaging）上的埃尔米特标量积下是幺正的，并且它们可交换。由@thm:spec-commuting可知，存在一组公共特征向量基。对每一个算子而言，其特征值是连续同态$T \to U(1)$，因此是某个$e^\lambda$。$\lambda = 0$的空间由具有$[\mathfrak{t}, Z] = 0$的$Z$构成。它的实部与虚部均与$\mathfrak{t}$可交换，且$\mathfrak{t}$是极大阿贝尔子代数。因此该空间是$\mathfrak{t}_{\mathbb{C}}$，且
$$ \mathfrak{g}_{\mathbb{C}} = \mathfrak{t}_{\mathbb{C}} \oplus \bigoplus_{\alpha \in \Phi} \mathfrak{g}_\alpha , \qquad [H, Z] = \alpha(H)Z \;\; \text{for } H \in \mathfrak{t}_{\mathbb{C}} , \; Z \in \mathfrak{g}_\alpha . $$ {#eq:mtor-root-spaces}
根在$i\mathfrak{t}$上为实数。令$\sigma(X + iY) = X - iY$对于$X, Y \in \mathfrak{g}$成立。映射$\operatorname{Ad}(t)$与$\sigma$相容，且$\overline{e^\alpha(t)} = e^{-\alpha}(t)$。因此$\sigma\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$，并且结合$\alpha$，也得$-\alpha$是根。

元素$t \in T$是中心元素，当且仅当$\operatorname{Ad}(t) = 1$（@cor:gliea-center）。由@cor:mtor-center，根决定了中心：$Z(G) \subseteq T$。
$$ Z(G) = \{ t \in T : e^\alpha(t) = 1 \text{ for all } \alpha \in \Phi \} . $$ {#eq:mtor-center-roots}

::: example ex:mtor-su3-roots (酉群)
设 $G = U(n)$，所以 $\mathfrak{g}_{\mathbb{C}} = M(n, \mathbb{C})$（@eq:gliea-skew-hermitian）。设 $E_{jk}$为在位置 $(j, k)$处有元素 $1$、其余位置为零的矩阵。对于 $t = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$，有 $tE_{jk}t^{-1} = e^{i(\theta_j - \theta_k)}E_{jk}$。因此根是满足 $j \ne k$的 $\theta_j - \theta_k$。共有 $n(n - 1)$个。同样的结论适用于 $SU(n)$，其中 $\mathfrak{g}_{\mathbb{C}}$是由迹为 $0$的矩阵构成的。对于 $SU(3)$，有六个根（@fig:mtor-roots），且 $\dim SU(3) = 2 + 6$。
:::

::: figure fig:mtor-roots {fig=g12-mtor-roots width=1.0}
$SU(3)$、$Sp(2)$和$SO(4)$的根。每一对$\pm\alpha$属于一个子群，该子群是$SU(2)$的像。因此有三个、四个和两个这样的子群。两对$SO(4)$互相正交，它们的子群可交换。
:::

## A9 的根

A9 研究半单复李代数。紧群的中心可以是正维的，例如$U(n)$所示。因此我们将其分离出来。由@thm:lhaa-compact-algebra
$$ \mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s} , \qquad \mathfrak{s} = [\mathfrak{g}, \mathfrak{g}] , $$ {#eq:mtor-split}
其中$\mathfrak{z}$是$\mathfrak{g}$的中心，且理想$\mathfrak{s}$的李氏形式为负定。

::: proposition prop:mtor-roots-a9 (与A9的根进行比较) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设$G$为一个紧致连通李群，其中$\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$如@eq:mtor-split所述。

1. $G$是一个环面当且仅当$\mathfrak{s} = 0$成立，当且仅当$\Phi$为空。
2. 设 $\mathfrak{s} \ne 0$。则 $\mathfrak{s}_{\mathbb{C}}$是半单的，$\mathfrak{t} = \mathfrak{z} \oplus \mathfrak{t}_{\mathfrak{s}}$与$\mathfrak{t}_{\mathfrak{s}} = \mathfrak{t} \cap \mathfrak{s}$，且$(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$是$\mathfrak{s}_{\mathbb{C}}$的一个极大对合子代数。$G$的每一个根都在$\mathfrak{z}$上是$0$的。限制到$(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$是从$\Phi$到$\mathfrak{s}_{\mathbb{C}}$在@def:rtsp-root意义下的根的双射，且根空间相同。
3. 每一个$\mathfrak{g}_\alpha$的维度是$1$，$\Phi$中$\alpha$的唯一倍数是$\pm\alpha$和$\dim G = \dim T + |\Phi|$。
:::

::: proof
*第一部分.* 如果 $\mathfrak{s} = 0$，那么 $\mathfrak{g}$是阿贝尔群，因此 $G$是阿贝尔群，由 @cor:gliea-center可知，且是一个环面。如果 $G$是一个环面，那么 $T = G$和 $\Phi$为空，由 @eq:mtor-root-spaces可知。如果 $\Phi$为空，那么 $\mathfrak{g} = \mathfrak{t}$是阿贝尔群且 $\mathfrak{s} = 0$。

*第二部分.* $\mathfrak{s}_{\mathbb{C}}$的杀形式是$\mathfrak{s}$的复双线性扩展，因此是非退化的。由@thm:kill-cartan-semisimple可知$\mathfrak{s}_{\mathbb{C}}$是半单的。子代数$\mathfrak{t} + \mathfrak{z}$是阿贝尔的，所以$\mathfrak{z} \subseteq \mathfrak{t}$。若$H = Z + S \in \mathfrak{t}$且$Z \in \mathfrak{z}$与$S \in \mathfrak{s}$，则$S = H - Z \in \mathfrak{t}$。因此$\mathfrak{t} = \mathfrak{z} \oplus \mathfrak{t}_{\mathfrak{s}}$。

由@eq:mtor-root-spaces可知，$\mathfrak{t}_{\mathfrak{s}}$的元素通过可对角化算子作用于$\mathfrak{s}_{\mathbb{C}}$，且它们相互交换。因此，$(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$是toral（@prop:rtsp-commuting-toral）。一个更大的toral子代数是阿贝尔的（@prop:rtsp-toral-abelian），所以它与$\mathfrak{t}_{\mathfrak{s}}$相容，也与$\mathfrak{z}$相容。由@eq:mtor-root-spaces可知，它包含于$\mathfrak{t}_{\mathbb{C}} \cap \mathfrak{s}_{\mathbb{C}} = (\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$。因此，这个子代数是最大的。

设 $Z \in \mathfrak{g}_\alpha$ 与 $\alpha \in \Phi$。由于 $[\mathfrak{z}, Z] = 0$，根 $\alpha$ 在 $\mathfrak{z}$ 上是 $0$。因此它不在 $\mathfrak{t}_{\mathfrak{s}}$ 上是 $0$，且不同根有不同的限制。选取 $H \in \mathfrak{t}$ 与 $\alpha(H) \ne 0$。则 $Z = \alpha(H)^{-1}[H, Z] \in \mathfrak{s}_{\mathbb{C}}$。所以分解 @eq:mtor-root-spaces，在 $\mathfrak{s}_{\mathbb{C}}$ 上的限制，是 @prop:rtsp-decomposition 的分解。

*第三部分。* 这是@thm:rtsp-dim-one，@eq:mtor-root-spaces中的维度数量。
:::

## 根的群 $SU(2)$

固定$\mathfrak{g}$上一个被$\operatorname{Ad}(G)$保持的数量积，设$B$是它到$\mathfrak{g}_{\mathbb{C}}$上的复双线性延拓。所以$B([X, Y], Z) = -B(Y, [X, Z])$。在$i\mathfrak{t}$上，形式$B$是负定的。因此我们在那里使用
$$ (H, H') = -B(H, H') , $$ {#eq:mtor-form}
这是一个标量积，且$W$保持它。对于$\alpha \in \Phi$，设$H_\alpha \in i\mathfrak{t}$是满足对所有$H \in i\mathfrak{t}$都有$(H_\alpha, H) = \alpha(H)$的元素。$\alpha$的余根与$\alpha$的反射是
$$ \alpha^\vee = \frac{2H_\alpha}{(H_\alpha, H_\alpha)} , \qquad s_\alpha(H) = H - \alpha(H)\alpha^\vee . $$ {#eq:mtor-coroot}
所以 $\alpha(\alpha^\vee) = 2$，而 $s_\alpha$是超平面 $\alpha = 0$上的正交反射。

::: theorem thm:mtor-su2-root (根的同态 $SU(2) \to G$) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设 $\alpha \in \Phi$。

1. 存在一个$E \in \mathfrak{g}_\alpha$，使得$F = -\sigma E$满足$[E, F] = \alpha^\vee$。所以$[\alpha^\vee, E] = 2E$和$[\alpha^\vee, F] = -2F$。
2. 存在一个李群同态 $\varphi_\alpha \colon SU(2) \to G$，其导数延拓到 $\mathfrak{sl}(2, \mathbb{C})$后，将 @eq:lgp-sl2-brackets 的矩阵 $H, E, F$ 映射到 $\alpha^\vee, E, F$。它满足
$$ \varphi_\alpha(d(t)) = \exp(it\alpha^\vee) . $$ {#eq:mtor-phi-torus}
   所以 $\alpha^\vee \in X_*(T)$。
3. 对于$J$如@eq:mtor-j所述，元素$n_\alpha = \varphi_\alpha(J)$属于$N(T)$，其在$W$中的类作用于$i\mathfrak{t}$为$s_\alpha$。
4. 对于$\beta \in \Phi$，数$\beta(\alpha^\vee)$是整数，且$s_\alpha\beta = \beta - \beta(\alpha^\vee)\alpha$是根。
:::

::: proof
*第一部分.* 设$E = Y + iZ \ne 0$属于$\mathfrak{g}_\alpha$且满足$Y, Z \in \mathfrak{g}$。则$\sigma E = Y - iZ \in \mathfrak{g}_{-\alpha}$，且$c = B(E, \sigma E) = \langle Y, Y \rangle + \langle Z, Z \rangle > 0$。元素$D = [E, \sigma E]$与$\mathfrak{t}$可交换，因此它属于$\mathfrak{t}_{\mathbb{C}}$。又$\sigma D = [\sigma E, E] = -D$，所以$D \in i\mathfrak{t}$。对于$H \in i\mathfrak{t}$
$$ B(H, [E, \sigma E]) = -B([E, H], \sigma E) = \alpha(H)B(E, \sigma E) = c\,\alpha(H) . $$
所以$(H, D) = -c\,\alpha(H)$，这意味着$D = -cH_\alpha$。由$F = -\sigma E$可得$[E, F] = cH_\alpha$和$c > 0$。若将$E$乘以实数$r$，则$c$乘以$r^2$。所以可以得到$c = 2/(H_\alpha, H_\alpha)$。另外两个括号成立是因为$\pm\alpha(\alpha^\vee) = \pm2$。

*第二部分.* 由第一部分可知，存在一个复李代数同态$\psi \colon \mathfrak{sl}(2, \mathbb{C}) \to \mathfrak{g}_{\mathbb{C}}$，它取这些值。$\mathfrak{su}(2)$的一组基是$iH$、$E - F$、$i(E + F)$，它们是标准矩阵。它们的像为
$$ i\alpha^\vee \in \mathfrak{t} , \qquad E + \sigma E = 2Y \in \mathfrak{g} , \qquad i(E - \sigma E) = -2Z \in \mathfrak{g} . $$
所以$\psi$把$\mathfrak{su}(2)$映射到$\mathfrak{g}$。因为$SU(2) \cong S^3$是单连通的，所以由@thm:lcor-integrate得到$\varphi_\alpha$。现在$d(t) = \exp(itH)$映到$\exp(it\alpha^\vee)$。对于$t = 2\pi$，这就是$\varphi_\alpha(I) = e$，所以$\alpha^\vee \in X_*(T)$。

*第三部分.* 矩阵$J$的各次幂是$J^2 = -I$、$J^3 = -J$，所以$\exp(sJ) = \cos s\,I + \sin s\,J$且$J = \exp(\frac\pi2J)$。另外$J = E - F$。故在$G$中成立$n_\alpha = \exp\big( \frac\pi2(E - F) \big)$。令$H \in i\mathfrak{t}$满足$\alpha(H) = 0$。则$H$与$E$和$F$可交换，所以$\operatorname{Ad}(n_\alpha)H = H$。在$SU(2)$中有$J\operatorname{diag}(1, -1)J^{-1} = -\operatorname{diag}(1, -1)$，所以$\operatorname{Ad}(n_\alpha)\alpha^\vee = -\alpha^\vee$。这些$H$和$\alpha^\vee$张成$i\mathfrak{t}$，而$s_\alpha$在它们上的取值相同。所以在$i\mathfrak{t}$上成立$\operatorname{Ad}(n_\alpha) = s_\alpha$。特别地，$\operatorname{Ad}(n_\alpha)\mathfrak{t} = \mathfrak{t}$，且$n_\alpha \in N(T)$。

*第四部分.* 我们有$\beta \in X^*(T)$和$\alpha^\vee \in X_*(T)$，所以$\beta(\alpha^\vee)$是整数。对$n \in N(T)$中属于类$w$的元素，映射$\operatorname{Ad}(n)$把$\mathfrak{g}_\beta$映到$\mathfrak{g}_{w\beta}$。所以$W$置换根。最后$(s_\alpha\beta)(H) = \beta(s_\alpha H) = \beta(H) - \alpha(H)\beta(\alpha^\vee)$。
:::

共根不依赖于标量积：它位于直线$[\mathfrak{g}_\alpha, \mathfrak{g}_{-\alpha}]$上，且$\alpha(\alpha^\vee) = 2$。因此，它是A9中的元素$h_\alpha$。

还有另一种方式来看第4部分。群$SU(2)$通过$\operatorname{Ad} \circ \varphi_\alpha$作用于$\mathfrak{g}_{\mathbb{C}}$，而$d(t)$通过$e^{i\beta(\alpha^\vee)t}$作用于$\mathfrak{g}_\beta$。因此$\beta(\alpha^\vee)$是某个$V_m$（@thm:sutw-irreducible）的权。$V_m$的权都是整数，并且关于$0$对称。这就给出了A9的根串。

::: example ex:mtor-coroots (因子的两个检验)
*$U(n)$.* 对于$\alpha = \theta_j - \theta_k$取$E = E_{jk}$。然后$\sigma E = -E_{kj}$，因为$\sigma Z = -Z^*$。所以$F = E_{kj}$和$\alpha^\vee = E_{jj} - E_{kk}$。映射$\varphi_\alpha$将一个$SU(2)$的矩阵放入行和列$j, k$中。它是单射的，并且$n_\alpha$交换了$T$中元素的$j$和$k$个条目。

*$SO(3)$.* 设$X_1, X_2, X_3$是$\mathfrak{so}(3)$的一组基，它由$[X_1, X_2] = X_3$及其循环像构成，所以$\exp(sX_3)$是绕$z$轴旋转$s$。则$H_1 = -iX_3$是$X_*(T)$的一组基，因为$\exp(2\pi iH_1) = \exp(2\pi X_3) = e$。元素$E = X_1 - iX_2$满足$[X_3, E] = X_2 + iX_1 = iE$，所以$[H_1, E] = E$。因此根$\alpha$满足$\alpha(H_1) = 1$，且$\alpha^\vee = 2H_1$。所以$\varphi_\alpha(d(t)) = \exp(2tX_3)$是旋转$2t$。映射$\varphi_\alpha$是@thm:lgp-su2-so3的二重覆盖，其核为$\{\pm I\}$。共根不是$X_*(T)$的一组基，而是一个基元素的两倍。
:::

::: check chk:mtor-roots
1. 证明：$\Phi$生成$i\mathfrak{t}^*$当且仅当$G$的中心是有限的。
2. 群$SU(2)$和$SO(3)$有相同的李代数。比较根$\alpha$与两者中$X^*(T)$的基元素。
3. 求$U(2)$和$SO(3)$的$n_\alpha^2$。
:::
