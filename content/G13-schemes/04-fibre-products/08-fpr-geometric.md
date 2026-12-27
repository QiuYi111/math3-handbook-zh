---
title: 几何点
---

## 一个实点和两条复直线

多项式$x^2 + y^2$在$\mathbb{R}$上不可约。所以$X = \operatorname{Spec}\mathbb{R}[x, y]/(x^2 + y^2)$是整方案。在$\mathbb{C}$上它是$(x + iy)(x - iy)$，而$X_{\mathbb{C}}$是两条直线的并。这两条直线在原点相交，这是$X$中唯一剩余域为$\mathbb{R}$的点（@fig:fpr-geometric）。复共轭交换这两条直线。所以在$\mathbb{R}$上它们是一条曲线。

::: figure fig:fpr-geometric {fig=g13-fpr-geometric width=0.9}
方案$x^2 + y^2 = 0$。下方：在$\mathbb{R}$上是一条不可约曲线，有一个实点。上方：在$\mathbb{C}$上有两条直线，共轭$\sigma$交换它们。空心点是$X$的一个闭点，其剩余域为$\mathbb{C}$，以及它上面的两个点。
:::

一个在所有域扩张中都保持的性质，更多地反映方程，而较少反映域。我们把这样的性质称为*几何*性质。点也可以取自一个足够大的域。

::: definition def:fpr-geometric-point (几何点)
方案$X$的一个**几何点**是从代数闭域$\Omega$出发的态射$\operatorname{Spec}\Omega \to X$。
:::

::: lean def:fpr-geometric-point
:::

几何点是点$x \in X$，带有一个同态$\kappa(x) \to \Omega$（@prop:schm-points）。设$k$是一个域，其代数闭包为$\overline{k}$；设$X$是一个$k$-概形，它可以被有限生成$k$-代数的谱所覆盖。由@eq:fpr-base-change，$k$-态射$\operatorname{Spec}\overline{k} \to X$是$X_{\overline{k}}$的$\overline{k}$-有理点。由@prop:nlst-residue-fields，它们是$X_{\overline{k}}$各仿射部分的闭点。对于$X = \operatorname{Spec} k[x_1, \dots, x_n]/(F_1, \dots, F_r)$，它们是$\overline{k}^n$中的解。闭点$x$是$X$的至多$[\kappa(x) : k]$个这样的点的像，每个$k$-同态$\kappa(x) \to \overline{k}$对应一个。

## 几何性质

::: definition def:fpr-geometrically (几何不可约，约化，连通)
设$X$是域$k$上的概形。如果对$k$的每个扩域$K$，$X_K$都不可约，就称它是在$k$上的**几何不可约概形**。如果每个$X_K$都是约化的，就称它是*几何约化的*；如果每个$X_K$都是连通的，就称它是*几何连通的*。如果每个$X_K$都是整的，就称它是*几何整的*。
:::

::: lean def:fpr-geometrically
:::

域$k$是定义的一部分。概形$\operatorname{Spec}\mathbb{C}$在$\mathbb{C}$上几何不可约，但在$\mathbb{R}$上并非几何不可约。定义要求所有域$K$。我们证明，$K = \overline{k}$已足够。代数内容来自 G7。

::: lemma lem:fpr-domain (代数闭域上的整环) {lean="none: the proof is long and is left to a later pass"}
设$k$是一个代数闭域，$A$和$B$是$k$-代数且均为整环。则$A \otimes_k B$是整环。
:::

::: proof
令$uv = 0$在$A \otimes_k B$中。有限多个来自$A$和$B$的元素出现在$u$和$v$中。它们生成子代数$A_0$和$B_0$，且$A_0 \otimes_k B_0 \to A \otimes_k B$是单射，因为域上的模是平坦的（@prop:injf-projective-flat）。所以$uv = 0$在$A_0 \otimes_k B_0$中。由@cor:avar-tensor-domain，这个环是整环。因此$u = 0$或$v = 0$。
:::

::: proposition prop:fpr-geometric-test (只需代数闭包) {lean="none: the proof is long and is left to a later pass"}
设$X$是定义在域$k$上的方案。若$X_{\overline{k}}$是不可约的，则$X$是几何不可约的。
:::

::: proof
*统一到同一个域。* 设$K$是$k$的扩张域。环$\overline{k} \otimes_k K$不是$0$。设$L$是它的剩余域。则$L$包含$\overline{k}$和$K$。我们有$X_L = (X_K)_L$，且由@prop:fpr-points，投影$X_L \to X_K$是满射。不可约空间的像是不可约的。因此只需证明$X_L$不可约。事实上它是$(X_{\overline{k}})_L$。所以我们可以假设$k = \overline{k}$，并且$X$不可约。

*化为既约的情形。* 闭浸入$X_{\mathrm{red}} \to X$的基变换是$(X_{\mathrm{red}})_L \to X_L$。这是一个闭浸入，且由@prop:fpr-points它是满射。因此它是同胚，我们可以把$X$换成$X_{\mathrm{red}}$。这个概形是整的（@prop:schm-integral）。

*整的仿射片。* 设$U = \operatorname{Spec} A$是$X$的非空仿射开集。则$A$是整环，且$U_L = \operatorname{Spec}(A \otimes_k L)$是$X_L$的开子集，由@lem:fpr-domain它是不可约的。两个这样的片$U_L$和$V_L$相交，因为$U \cap V \ne \varnothing$非空，且$X_L \to X$是满射。设$O$和$O'$是$X_L$的非空开集。则$O$与某个$U_L$相交，$O'$与某个$V_L$相交。在不可约空间$U_L$中，非空开集$O \cap U_L$和$U_L \cap V_L$相交。所以$O$与$V_L$相交。在$V_L$中，非空开集$O \cap V_L$和$O' \cap V_L$相交。所以$O \cap O' \ne \varnothing$。
:::

同样的结论也适用于连通方案。公式@exr:fpr-rational-connected的最后一步证明了这一点。对于约化方案，它是下一结果的一部分。

## 在完美域上约化

::: proposition prop:fpr-perfect (完美域上的约化方案) {lean="none: the proof is long and is left to a later pass"}
设$X$是定义在域$k$上的方案。

1. 如果$k$是完美域，且$X$是既约的，则$X$是几何既约的。
2. 对于每个域$k$：若$X_{\overline{k}}$是约化的，则$X$是几何约化的。
:::

回忆一下，如果$k$上的每个不可约多项式都是可分的（@def:sepn-perfect），那么$k$是完美域。这在特征$0$时总成立；在特征$p$时，当且仅当每个元素都是$p$次幂时成立（@thm:sepn-perfect-fields）。

::: proof
1. 概形$X$被仿射开集覆盖，所以设$X = \operatorname{Spec} A$，其中$A$是既约的$k$-代数，并设$K$是$k$的扩张域。我们证明$A \otimes_k K$是既约的。我们多次用到：映射$M \mapsto M \otimes_k N$在域$k$上保持单射。

   *有限生成代数。* $A \otimes_k K$中的幂零元是若干张量的有限和。因此它属于$A_0 \otimes_k K$，其中$A_0$是$A$的一个有限生成子代数。这是一个子环，且$A_0$是约化代数。所以我们可以假设$A$是有限生成的。

   *域。* 现在$A$是诺特环，所以它有有限多个极小素理想$\mathfrak{p}_1, \dots, \mathfrak{p}_m$（@thm:prsp-components）。它们的交是幂零根$(0)$。设$F_i$是$A/\mathfrak{p}_i$的分式域。则$A \to F_1 \times \dots \times F_m$是单射，$A \otimes_k K \to \prod_i F_i \otimes_k K$也是单射。因此只需证明：对$k$的某个有限生成扩张域$F$，$F \otimes_k K$是既约的。

   *可分扩张。* 因为$k$是完美域，由@lem:vdim-separating，存在$F$中的元素$t_1, \dots, t_r$，它们在$k$上代数无关，且使得$F$在$E = k(t_1, \dots, t_r)$上有限可分。由@thm:sepn-primitive-element，$F = E[y]/(G)$，其中$G$是可分的不可约多项式。环$E \otimes_k K$是$k[t_1, \dots, t_r] \otimes_k K = K[t_1, \dots, t_r]$的分式环，分母非零。所以它是$M = K(t_1, \dots, t_r)$的子环。现在$F$是自由$E$-模。所以
   $$ F \otimes_k K = F \otimes_E (E \otimes_k K) \subseteq F \otimes_E M = M[y]/(G) . $$ {#eq:fpr-separable}
   多项式$G$和$G'$在$E$上的最大公因式是$1$，所以在$M$上也是（@thm:sepn-multiple-root）。因此$G$在$M$上没有重的不可约因子。由@thm:tnsm-fields，环$M[y]/(G)$是域的乘积，因而是既约的。
2. 设$K$是$k$的扩张域，设$L$是包含$\overline{k}$和$K$的域，如@prop:fpr-geometric-test的证明所示。域$\overline{k}$是完美的。由第1部分可知，方案$X_L = (X_{\overline{k}})_L$是约化的。对于$X$的一个仿射开集$\operatorname{Spec} A$，环$A \otimes_k K$是$A \otimes_k L$的子环。因此$X_K$是约化的。
:::

非完美域上，第 1 部分总有反例。设$a \in k$中$p$-次根不在$k$中，并设$K = k(u)$，其中$u^p = a$。因为$a$没有$p$-次根，所以$x^p - a$不可约；计算与@ex:fpr-fields的第 2 部分相同：$K \otimes_k K = K[\varepsilon]/(\varepsilon^p)$。因此$\operatorname{Spec} K$是既约的，但在$k$上不是几何既约的。

::: example ex:fpr-geometric (有理数上的曲线)
1. 圆$C_{\mathbb{Q}}$是几何整的。在$\overline{\mathbb{Q}}$上令$u = x + iy$，$v = x - iy$。则$x^2 + y^2 - 1 = uv - 1$，而该环是$\overline{\mathbb{Q}}[u, u^{-1}]$，是整环。所以$C_{\overline{\mathbb{Q}}}$不可约且既约，这两个命题都适用。
2. 概形$x^2 - 2y^2 = 0$在$\mathbb{Q}$上整。在$\mathbb{Q}(\sqrt{2})$上它是两条直线的并。它是几何连通的，因为两条直线都经过原点。
3. $\mathbb{A}^2_{\mathbb{Q}}$中的概形$x^2 = 2$是整的，环为$\mathbb{Q}(\sqrt{2})[y]$。在$\mathbb{Q}(\sqrt{2})$上它是两条直线的不交并。它不是几何连通的。
:::

在第三个例子中，没有剩余域为$\mathbb{Q}$的点。这并非偶然：带$k$-有理点的连通$k$-概形必几何连通（@exr:fpr-rational-connected）。

::: check chk:fpr-geometric
1. 对于哪些$c \in \mathbb{Q}$，$\mathbb{A}^2_{\mathbb{Q}}$中的概形$x^2 - cy^2 = 0$是几何不可约的？对于哪些$c$，它几何既约？
2. 有多少个几何点具有$\Omega = \mathbb{C}$的$\operatorname{Spec}\mathbb{Q}[x]/(x^3 - 2)$？该方案有多少个点？
3. 设$X$是定义在$k$上的几何不可约方案，$K$是$k$的一个扩张域。$X_K$是否在$K$上几何不可约？
4. @prop:fpr-perfect的证明中，哪里用到了$k$是完美域？
:::
