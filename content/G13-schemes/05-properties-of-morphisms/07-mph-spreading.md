---
title: 摊开
---

## 几乎对所有素数成立的一个方程

取方程 $x^3 = 2$ 和方案 $X = \operatorname{Spec}\mathbb{Z}[x]/(x^3 - 2)$ 在 $\operatorname{Spec}\mathbb{Z}$ 上。一般纤维是域 $\mathbb{Q}(\sqrt[3]{2})$ 的谱。在 $\mathbb{Q}$ 的代数闭包上，它变为三个点。素理想的纤维是什么？

模 $2$时有 $x^3$，模 $3$时有 $x^3 - 2 = (x + 1)^3$。这两个纤维都是三重点。对其他素数 $p$，导数 $3x^2$ 和 $x^3 - 2$ 没有公共零点。因此在 $\overline{\mathbb{F}_p}$ 上，纤维变为三个不同的点，如同一般纤维的情况。这三个点在 $\mathbb{F}_p$ 上如何分组，会随 $p$（@fig:mph-spreading）而变化。

::: figure fig:mph-spreading {fig=g13-mph-spreading width=0.95}
$x^3 = 2$在$\operatorname{Spec}\mathbb{Z}$上的纤维。在$2$和$3$处的纤维是三重点。在每个其他素数上，代数闭包上有三个点。一个框架包含共轭点，即纤维中的一个点。右边的通用纤维决定了除有限多个素数外的所有情况。
:::

对于$x^n = 2$与$n \ge 2$，不良素数是那些整除$2n$的素数。如果$p$不能整除$2n$，则$nx^{n - 1}$与$x^n - 2$没有公共零点，且在$\overline{\mathbb{F}_p}$上有$n$个不同的点。在$2$上，该多项式为$x^n$。如果$p$整除$n$，且满足$n = pm$，则模$p$下它等于$(x^m - 2)^p$。因此，良素数是开集$\operatorname{Spec}\mathbb{Z}[1/2n]$的闭点。

关于一般纤维的陈述，若使用有限个多项式，则在对有限个分母取逆之后成立。该证明方法及每类结果都称为**展开**。

## 定理

设$S$为一个积分方案，其一般点为$\eta$，函数域为$K = \kappa(\eta)$。对于一个$S$-方案$X$和一个开集$V \subseteq S$，令$X_V$为$V$的原像。对于一个$S$-态射$f : X \to Y$，记作$f_\eta : X_\eta \to Y_\eta$和$f_V : X_V \to Y_V$。

::: proposition prop:mph-spreading (摊开) {lean="none: the proof is long and is left to a later pass"}
设$S$为一个整环诺特方案，设$X$和$Y$为$S$上的有限型方案，设$f : X \to Y$为一个$S$-态射。若$f_\eta$具有下列任一性质，则存在一个非空开集$V \subseteq S$，使得$f_V$也具有该性质：

1. 满射的；
2. 有限的；
3. 一个同构。
:::

::: proof
我们可以将$S$替换为一个非空的仿射开集$\operatorname{Spec} A$。那么$A$是一个诺特域，其分式域为$K$。“缩小$S$”是指将$A$替换为$A_a$，其中$a \in A$是非零元素。我们可以如此操作有限次。所有方案都是诺特的，且$f$是有限型的。

*对三部分的说明。* 让$q : Y \to S$为结构态射，$C \subseteq Y$为一个构造集，且不包含$Y_\eta$中的任何点。由@thm:mph-chevalley知集合$q(C)$是构造集，且不包含$\eta$。$q(C)$的补集是构造集，并包含$\eta$，因此包含一个非空开集$V$，如同@cor:mph-generic-image的证明所示。在缩小$S$之后，集合$C$变为为空集。

*满射。* 集合$f(X)$在$Y$中是可构造的。它的补集$C$不含$Y_\eta$的点，因为$f_\eta$是满射。由备注，$C$变空。

*有限的*。方案 $Y$ 是若干个仿射开集 $Y_j$ 的有限并。只需处理每一个 $Y_j$，并取这些集合 $V$ 的交集。因此设 $Y = \operatorname{Spec} C$。那么 $X_\eta$ 是仿射的，因为 $f_\eta$ 是有限的。

首先我们证明$X$变为仿射的。设$R = \Gamma(X, \mathcal{O}_X)$，令$X$为仿射开集$U_1, \dots, U_r$的并集。环$R$是从$\prod_i \mathcal{O}_X(U_i)$到有限个环$\mathcal{O}_X(U_{ijk})$的乘积的同态的核，其中$U_{ijk}$是覆盖$U_i \cap U_j$的有限多个仿射开集。局部化是精确的，因此$\Gamma(X_\eta, \mathcal{O}_{X_\eta}) = R \otimes_A K$。同样地，对于非零的$a \in A$，有$\Gamma(X_a, \mathcal{O}_X) = R_a$。仿射方案$X_\eta$被有限多个其基本开集$(X_\eta)_{h_1}, \dots, (X_\eta)_{h_m}$所覆盖，每个都包含于某个$(U_i)_\eta$中。因此存在$g_j \in R \otimes_A K$使得$\sum_j g_jh_j = 1$成立。我们将$S$缩小，使得所有$g_j$和$h_j$来自$R$，且方程在$R$中成立。对每个$j$，集合$X_{h_j} \setminus U_{i(j)}$是局部闭的，并且不包含$X_\eta$中的任何点。根据注记，以$X$代替$Y$时，我们可以将$S$缩小，使得对所有$j$都有$X_{h_j} \subseteq U_{i(j)}$。于是$X_{h_j}$是仿射方案$U_{i(j)}$的一个基本开集，因此是仿射的。由@thm:schm-affine-criterion可知$X$是仿射的。

设 $X = \operatorname{Spec} B$，其中 $B$由 $b_1, \dots, b_m$在 $C$上生成。在 $B \otimes_A K$中，每个 $b_j$满足一个首一多项式方程，其系数属于 $C \otimes_A K$。我们将 $S$缩小，使得系数来自 $C$，且方程在 $B$中成立。于是 $B$是 $C$上的有限扩张。

*同构。* 由第二部分，我们缩小$S$，使$f$成为有限的。再次令$Y = \operatorname{Spec} C$与$X = \operatorname{Spec} B$，其中$B$在$C$上是有限的。映射$C \to B$的核$I$与余核$M$都是有限生成$C$-模，因为$C$是诺特的。由假设，$I \otimes_A K = 0$且$M \otimes_A K = 0$。所以有限多个生成元中的每一个都被$A$的一个非零元素零化。这些元素的乘积$a$零化$I$与$M$。将$S$缩小到$D(a)$之后，同态$C \to B$是同构。
:::

开集$V$非空，因此对于$S = \operatorname{Spec}\mathbb{Z}$，它包含除有限多个素数外的所有素数。

::: pitfall pit:mph-spreading (需要有限类型)
设 $S = Y = \operatorname{Spec}\mathbb{Z}$ 和 $X = \operatorname{Spec}\mathbb{Q}$。则 $f_\eta$ 是同构，但 $f_V$ 对任何非空开集 $V$ 均不是满射。
:::

对于有限呈现代替诺特条件，以及更多性质，请参见@grothendieck1966，定理8.10.5。同样的方法表明，一个在域上有限型的方案可来源于一个在$\mathbb{Z}$上有限生成的环上的方案。在@exr:mph-ax中，你用此来证明关于具有有限域的复变种的定理。

::: check chk:mph-spreading
1. 求$x^2 = 5$的坏素数。与@ex:mph-root-five表中的内容比较。
2. 设 $f : \operatorname{Spec}\mathbb{Z}[x]/(3x - 1) \to \operatorname{Spec}\mathbb{Z}$。证明 $f_\eta$ 是一个同构。找出最大的 $V$，使得 $f_V$ 是一个同构。
3. $\mathbb{Z}$-态射 $\operatorname{Spec}\mathbb{Z}[x, y]/(xy - 6) \to \mathbb{A}^1_{\mathbb{Z}}$是投影到 $x$。在哪些素数处其所有纤维都是有限的？
4. 设$X$为$\mathbb{Z}$上的有限型，且$X_\eta = \varnothing$成立。证明：$X$是$\mathbb{Z}/m$上的有限型，对某个$m \ge 1$成立，或给出反例。
:::
