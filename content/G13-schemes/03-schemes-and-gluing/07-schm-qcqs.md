---
title: 分母含函数
---

## 两个有限性条件

在仿射概形$\operatorname{Spec} A$上，$D(f)$上的函数都是形如$a/f^n$的分数。在一般概形上，$X_f$上的函数在每个仿射部分上都有分母。要找到一个对所有这些部分都通用的分母，各部分必须只有有限个，而且它们在交集处的部分也要只有有限个。

::: definition def:schm-qcqs (准紧致与准分离)
概形$X$称为*拟紧*的，是指$X$的每个开覆盖都有有限子覆盖。它称为**拟分离概形**，是指$X$的任意两个拟紧开子集的交集都是拟紧的。
:::

::: lean def:schm-qcqs
:::

一个方案是准紧致的，当且仅当它是有限个仿射开集的并（@exr:schm-quasi-compact）。一个仿射方案是准分离的：$\operatorname{Spec} A$中任意一个准紧致开集都是基本开集$D(f)$的有限并，且$D(f) \cap D(g) = D(fg)$。对于其他方案，一个有限覆盖就足以作为检验标准。

::: lemma lem:schm-qs-test (一道关于一个封面的测试题) {lean="none: the proof is long and is left to a later pass"}
设$X = U_1 \cup \dots \cup U_r$是有限个仿射开集的覆盖，且对所有$i, j$，$U_i \cap U_j$都是拟紧的。则$X$是拟紧且拟分离的。
:::

::: proof
$X$是有限个拟紧集的并，因此是拟紧的。设$V$是一个拟紧开集。它是有限个形如$W$的集合的并，其中每个集合都是某个$U_i$中的基本开集。集合$U_i \cap U_j$既拟紧又开，包含在仿射概形$U_i$中。所以$W \cap U_j = W \cap (U_i \cap U_j)$是$U_i$中两个拟紧开集的交，因而拟紧。因此对每个$j$，$V \cap U_j$都是拟紧的。

设$V'$是另一个拟紧开集。则$V \cap V'$是这$r$个集合$(V \cap U_j) \cap (V' \cap U_j)$的并。每个集合都是仿射概形$U_j$中两个拟紧开集的交，因此拟紧。
:::

每个局部诺特概形都是拟分离的（@exr:schm-noetherian-qs）。对任意环$A$，空间$\mathbb{P}^n_A$都是拟紧且拟分离的，因为它的仿射部分在仿射开集中相交。一个不是拟分离的概形，必有一个仿射部分的环不是诺特环，例如@exr:schm-two-origins-plane。

## 所有部分的共同分母

::: lemma lem:schm-qcqs (f 可逆的开集上的函数)
设$X$为一个方案且$f \in \Gamma(X, \mathcal{O}_X)$。

1. 设$X$是准紧的，且$a \in \Gamma(X, \mathcal{O}_X)$满足$a|_{X_f} = 0$。则存在$n \ge 0$使得$f^na = 0$成立。
2. 设$X$是准紧致且准分离的，且设$b \in \mathcal{O}_X(X_f)$。则存在$n \ge 0$和$c \in \Gamma(X, \mathcal{O}_X)$，满足$c|_{X_f} = f^nb$。

所以，对于一个拟紧且拟分离的概形$X$，同态
$$ \Gamma(X, \mathcal{O}_X)_f \to \mathcal{O}_X(X_f) , \qquad a/f^n \mapsto a|_{X_f} \, f^{-n} $$ {#eq:schm-qcqs}
是一个同构。
:::

::: proof
设$X = U_1 \cup \dots \cup U_r$，其中$U_i$是仿射开集。集合$U_i \cap X_f$是$f|_{U_i}$在$U_i$中的基本开集，因此$\mathcal{O}_X(U_i \cap X_f) = \mathcal{O}_X(U_i)_f$。

1. $a$在$U_i$上的限制是$\mathcal{O}_X(U_i)_f$中的$0$。所以在$U_i$上有$f^{n_i}a = 0$，其中$n_i$。取$n$为各个$n_i$中最大的。于是在所有$U_i$上有$f^na = 0$，因此$f^na = 0$。
2. 在$U_i \cap X_f$上，我们有$b = c_i/f^m$，带有$c_i \in \mathcal{O}_X(U_i)$。我们对所有$i$取相同的$m$。在$U_i \cap U_j \cap X_f$上，$c_i$和$c_j$都等于$f^mb$，因此$c_i - c_j$在那里是$0$。方案$U_i \cap U_j$是准紧的，因为$X$是准分离的。根据该方案的第一部分，$f^s(c_i - c_j) = 0$在$U_i \cap U_j$上对于某个$s$成立，且我们对所有配对取相同的$s$。因此函数$f^sc_i$在交集上一致，并胶合成一个函数$c \in \Gamma(X, \mathcal{O}_X)$。在$X_f$上，它是$f^{s+m}b$。

在@eq:schm-qcqs中，单射性是第一部分：如果$a|_{X_f}f^{-n} = 0$，则存在$r$使得$f^ra = 0$，且$a/f^n = 0$。满射性是第二部分。
:::

::: lean lem:schm-qcqs
:::

拟紧性不能被去掉（@exr:schm-no-qc）。

## 何时一个方案是仿射的？

典范映射$u_X : X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$决定$X$是否仿射（@cor:aff-canonical-map），但它可能难以计算。下一个判别法只要求几个函数。

::: theorem thm:schm-affine-criterion (仿射方案的判据)
设$X$为一个方案且$A = \Gamma(X, \mathcal{O}_X)$。则$X$是仿射的，当且仅当存在有限多个$f_1, \dots, f_n \in A$生成理想$A$，且所有开集$X_{f_i}$均为仿射。
:::

::: proof
如果$X$是仿射的，则取$n = 1$和$f_1 = 1$。

反过来，设已给出这样的$f_i$。*它们构成一个覆盖。* 在$A$中把$1 = \sum_i c_if_i$写成和式。若某点$x$不落在任何一个$X_{f_i}$中，则在域$\kappa(x)$中有$1 = \sum_i c_i(x)f_i(x) = 0$。这是不可能的。所以$X = X_{f_1} \cup \dots \cup X_{f_n}$。

*方案 $X$是准紧致且准分离的。* 集合 $X_{f_i} \cap X_{f_j}$是$f_j|_{X_{f_i}}$在仿射方案$X_{f_i}$中的基本开集。因此它是仿射的，且是准紧致的。现在使用 @lem:schm-qs-test。

*典范映射是同构。* 由@eq:aff-preimage可知$u_X^{-1}(D(f_i)) = X_{f_i}$。限制$X_{f_i} \to D(f_i) = \operatorname{Spec} A_{f_i}$是仿射方案上的态射，且属于同态$A_{f_i} \to \mathcal{O}_X(X_{f_i})$。由@lem:schm-qcqs知这是环的同构，因此$X_{f_i} \to D(f_i)$是同构（@cor:aff-duality）。集合$D(f_i)$覆盖$\operatorname{Spec} A$，因为$f_i$生成$A$。所以$u_X$是同构。
:::

::: lean thm:schm-affine-criterion
:::

$f_i$生成$A$的条件是必需的。在去心平面$U$中，函数$x$和$y$具有仿射集$U_x$和$U_y$，它们覆盖$U$。但$x$和$y$不能生成$k[x, y]$，且$U$不是仿射的。

::: example ex:schm-product-of-fields (无穷多点对抗一个环)
令$X = \bigsqcup_p \operatorname{Spec}\mathbb{F}_p$为对所有素数$p$的取并。它的点就是各个素数，带有离散拓扑。$X$上的函数就是一族取值，所以$B = \Gamma(X, \mathcal{O}_X) = \prod_p \mathbb{F}_p$。空间$X$不是拟紧的，所以$X$不是仿射的，而$\operatorname{Spec} B$是另一个概形。

设$e_p \in B$是位于$p$处为$1$、其余位置均为$0$的元素。点$p$在$\operatorname{Spec} B$下的像为投影$B \to \mathbb{F}_p$的核，而$e_p$不在其中。仅有有限个非零项的族构成理想$I \ne B$。设$\mathfrak{m}$为包含$I \subseteq \mathfrak{m}$的最大理想，它包含所有$e_p$，因此不在$X$的像中。所以$\operatorname{Spec} B$的点数多于$X$。

$B/\mathfrak{m}$的特征是什么？对于素数$p$，元素$p + e_p$在$0$中没有逆元：在$p$处它是$1$，在$q \ne p$处它是$p \ne 0$在$\mathbb{F}_q$中。因此它是一个单位。由于$e_p \in \mathfrak{m}$，数$p$不在$\mathfrak{m}$中。这对所有$p$都成立，所以$B/\mathfrak{m}$是特征为$0$的域，由有限域构成。
:::

::: check chk:schm-qcqs
1. 设$X = \mathbb{P}^1_A$。对于$f \in \Gamma(X, \mathcal{O}_X)$，哪些开集具有$X_f$的形式？
2. 设$X$是$k$上带两个原点的直线，且$f = t$。计算@eq:schm-qcqs的两边。
3. @lem:schm-qcqs第2部分的证明在哪里用到了$X$是拟分离的？
4. 在$\operatorname{Spec} k[x, y]$中，两个仿射开集$D(x)$和$D(y - 1)$的并是仿射的吗？
:::
