---
title: 平坦且光滑
---

在第十章中，若一个态射局部由$r$个方程给出，且其某个$r \times r$子式可逆，则称该态射是光滑的。这样的态射的纤维是光滑的，但仅有光滑纤维还不够：直线中把原点包含进去的映射也有光滑纤维。现在我们来证明，平坦性正是缺少的条件。

## 除以一个函数

假设一个族是平坦的，且某个函数在一个纤维上是非零因子。那么这个函数的零点在这个纤维附近仍构成一个平坦族。

::: lemma lem:flm-slicing (平坦族的切片) {lean="none: the proof is long and is left to a later pass"}
设$(A, \mathfrak{m}) \to (B, \mathfrak{n})$是Noether局部环的局部同态，并设$M$是平坦于$A$上的有限生成$B$-模。设$b \in B$使得乘以$b$在$M/\mathfrak{m}M$上是单射。那么它在$M$上也是单射，并且$M/bM$在$A$上平坦。
:::

::: proof
在$M$上是单射的。由于$M$是平的，包含映射$\mathfrak{m}^n \to A$给出$\mathfrak{m}^n \otimes_A M \cong \mathfrak{m}^nM$，因此
$$ \mathfrak{m}^nM/\mathfrak{m}^{n + 1}M \cong \mathfrak{m}^n/\mathfrak{m}^{n + 1} \otimes_{A/\mathfrak{m}} M/\mathfrak{m}M . $$
这是$M/\mathfrak{m}M$的若干个直和项，所以$b$在它上面是单射的。设$u \in M$满足$bu = 0$。若$u \in \mathfrak{m}^nM$，则$u \in \mathfrak{m}^{n + 1}M$。所以$u \in \bigcap_n \mathfrak{m}^nM \subseteq \bigcap_n \mathfrak{n}^nM$。由@thm:acmp-krull-intersection，这个交为$0$。

*模一个理想的情形也一样。* 设$I \subseteq \mathfrak{m}$是一个理想。那么$M/IM$在$A/I$上是平坦的（@prop:flt-base-change），它作为$B/IB$上的模是有限生成的，并且它的商为$M/\mathfrak{m}M$。由第一步，$b$在$M/IM$上是单射的。

*平坦性。* 我们用理想准则（@thm:flt-ideal-criterion）。设$I \subseteq \mathfrak{m}$是一个理想，$z \in I \otimes_A M/bM$是一个元素，它在$M/bM$中的像为$0$。把$z$提升为$w \in I \otimes_A M$。$w$在$M$中的像属于$IM$，且等于某个$u \in M$对应的$bu$。由第二步，$u \in IM$。所以$u$是某个$w' \in I \otimes_A M$的像。元素$w$和$bw'$在$M$中有相同的像$bu$。由于$M$是平坦的，$I \otimes_A M \to M$是单射的，所以$w = bw'$。因此$z = 0$。
:::

假设是对纤维提的，而不是对$M$提的。对于$A = k[t]_{(t)}$，$B = M = k[t, x]_{(t, x)}$和$b = tx$，乘以$b$在$M$上是单射的。但在纤维上$b = 0$，并且$M/bM$有挠。

## 光滑态射是平坦的

::: theorem thm:flm-smooth (光滑意味着平坦且纤维光滑)
设$S$为局部诺特方案，$f : X \to S$为局部有限型态射。设$x \in X$和$s = f(x)$。则$f$在$x$处光滑，当且仅当$f$在$x$处平坦，且纤维$X_s$在域$\kappa(s)$上于$x$处光滑。此时，$f$与$X_s$在$x$处的相对维数一致。
:::

::: proof
我们可以假设$S = \operatorname{Spec} A$，其中$A$是诺特的，并且$X = \operatorname{Spec} P/J$，其中$P = A[x_1, \dots, x_n]$。设$\mathfrak{q} \supseteq J$是$x$在$P$中的素理想，$\mathfrak{p}$是$s$在$A$中的素理想。环$R = P_{\mathfrak{q}}$在$A_{\mathfrak{p}}$上是平坦的，因为$P$在$A$上是自由的。环$\bar{R} = R/\mathfrak{p}R$是$\mathbb{A}^n_{\kappa(s)}$在$x$处的局部环，并且它是正则的（@prop:rlr-polynomial）。我们用$\bar{g} \in \bar{R}$表示$g \in R$的像。

*一串方程。* 设$f_1, \dots, f_r \in \mathfrak{q}$满足：$(\partial f_i/\partial x_j)$的某个$r \times r$子式在$\kappa(x)$中不为$0$。我们断言$R/(f_1, \dots, f_r)R$在$A_{\mathfrak{p}}$上是平坦的。和@thm:smo-regular的证明一样，在$x$处的导数向量只依赖于$\bar{f}_i$在$\bar{\mathfrak{m}}/\bar{\mathfrak{m}}^2$中的类，其中$\bar{\mathfrak{m}}$是$\bar{R}$的极大理想。所以这些类是线性无关的。由@prop:rlr-quotient，每个环$\bar{R}/(\bar{f}_1, \dots, \bar{f}_i)$都是正则的，因此是整环（@thm:rlr-domain），并且$\bar{f}_{i + 1}$在它里面不为$0$。我们应用@lem:flm-slicing，共$r$次。在第$i + 1$步，我们取环$R$、模$R/(f_1, \dots, f_i)R$和元素$f_{i + 1}$。

光滑蕴含平坦。设$f$在$x$处光滑。在缩小$X$和$S$之后，我们得到标准形式$J = (f_1, \dots, f_r)$，其$r \times r$型部分在$x$处不$0$。由命题$\mathcal{O}_{X,x} = R/JR$可知，$A_{\mathfrak{p}}$上是平坦的。纤维光滑由@prop:smo-permanence得出，且相对维数为$n - r$。

*逆命题.* 设$f$在$x$处是平坦的，且$X_s$在$x$处是光滑的。由@thm:smo-regular在纤维上的证明可知，存在$f_1, \dots, f_r \in J$，使得某个$r \times r$阶导数的子式在$x$处不是$0$的。
$$ J\bar{R} = (\bar{f}_1, \dots, \bar{f}_r) . $$ {#eq:flm-fibre-equations}
这里$n - r$是$X_s$在$x$处的相对维数。我们证明了$JR = (f_1, \dots, f_r)R$。设$R' = R/(f_1, \dots, f_r)R$和$J' = JR/(f_1, \dots, f_r)R$。因此$R'/J' = \mathcal{O}_{X,x}$是$A_{\mathfrak{p}}$上的平坦的。由@eq:flm-fibre-equations，得$J' \subseteq \mathfrak{p}R'$。

我们断言$J' = \mathfrak{p}J'$。设$g = \sum_i p_iu_i \in J'$，其中$p_i \in \mathfrak{p}A_{\mathfrak{p}}$，且$u_i \in R'$。则$\sum_i p_iu_i = 0$在$R'/J'$中。这个关系是平凡的（@thm:flt-equational）：存在$a_{ij} \in A_{\mathfrak{p}}$和$v_j \in R'$，使得对所有$j$和$u_i - \sum_j a_{ij}v_j \in J'$都有$\sum_i p_ia_{ij} = 0$。所以
$$ g = \sum_i p_i\Bigl( u_i - \sum_j a_{ij}v_j \Bigr) \in \mathfrak{p}J' . $$

理想$J'$在局部环$R'$上是有限生成的，且$\mathfrak{p}R'$位于极大理想中。因此，由中山引理得$J' = 0$。由于$J$是有限生成的，取逆一个元素$h \in P \setminus \mathfrak{q}$后，$J$与$(f_1, \dots, f_r)$一致。因此在$x$附近，方案$X$是$\operatorname{Spec} P/(f_1, \dots, f_r)$的开子方案，并且由@lem:smo-minor可知，$f$在$x$处光滑，相对维数为$n - r$。
:::

::: lean thm:flm-smooth
:::

当基环不是诺特环时，该定理对局部有限表示的态射成立 [@grothendieck1967, 命题17.5.1]。

对于相对维数$0$，该定理在许多书中给出了étale态射的定义：在上述$S$和$f$的条件下，$f$在$x$处是étale的，当且仅当它在$x$处平坦且无分歧。事实上，$\Omega_{X/S} \otimes \kappa(x)$只依赖于纤维，而在域上，无分歧与étale是相同的（@prop:smo-unramified）。

::: example ex:flm-smooth (两个条件都是必需的。)
1. 这族$xy = t$在$t$-直线上是平坦的。除$0$上方的纤维外，所有纤维都是光滑的；该纤维在原点处不光滑。因此$(x, y) \mapsto xy$恰好除原点外处处光滑（参见@exr:smo-product-map）。
2. 原点包含进$\mathbb{A}^1_k$所得态射的纤维是光滑的。它不是平坦的，因为$k = k[t]/(t)$有挠。
:::

## 推论

::: corollary cor:flm-smooth-locus (纤维光滑之处) {lean="none: this library has not stated the parts on the smooth locus yet"}
设$S$是局部诺特的，$f : X \to S$是局部有限型的。

1. 若$f$是光滑的，则$f$是平坦的，并且是开集。
2. 如果$f$是平坦的，那么所有满足$X_{f(x)}$在$x$处光滑的$x \in X$构成的集合在$X$中是开集。
3. 设$S$是整环且满足诺特条件，其一般点为$\eta$，设$f$为有限型，且$X_\eta$在$\kappa(\eta)$上光滑。则存在一个非空开集$V \subseteq S$，使得$X_V \to V$是光滑的。
:::

::: proof
1. 这就是定理@thm:flm-open。
2. 由该定理可知，这是$f$光滑的点的集合，而该集合根据定义是开集。
3. $S$在$\eta$处的局部环是一个域。因此$f$在$X_\eta$的每一点处都是平坦的，并且由该定理可知它在那里是光滑的。使$f$不光滑的点集$Z$是闭集，且与$X_\eta$不相交。将@cor:mph-generic-image的第2部分应用于$Z \to S$，可得$V$，且$Z \cap f^{-1}(V) = \varnothing$。
:::

第3部分是展开的一个例子，如@prop:mph-spreading所示：一般纤维的一个性质在某个开集上成立。对于由整系数方程定义且定义在$\mathbb{Q}$上的光滑曲线，它表示：除有限多个素数$p$外，对所有素数$p$，其上的纤维都是光滑的。第10章计算了平面曲线的这些素数（@alg:smo-bad-primes）。

::: check chk:flm-smooth
1. 设$A = k[t]_{(t)}$和$B = k[t, x]_{(t, x)}$。对于$b = x$、$b = x - t$、$b = t$中的哪一个，@lem:flm-slicing适用于$M = B$？
2. $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$是平的吗？在哪些点上它是光滑的？
3. 逆命题的证明在哪里用到了$f$在$x$处平坦？对于直线上的原点，会出什么问题？
4. 设$f$是$\mathbb{A}^1_k$上的平坦且有限型的，且其在$0$处的纤维是光滑的。靠近$0$处的纤维是否一定是光滑的？尝试$\operatorname{Spec} k[t, x]/(x(tx - 1)^2)$。
:::
