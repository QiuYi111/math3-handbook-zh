---
title: 点
---

## 把点看作映射

在G7中，点是函数取得值的位置$k$。在一种方案中，值$f(x)$位于剩余域$\kappa(x)$中，该剩余域依赖于$x$。我们将此转化为从一点方案$\operatorname{Spec}\kappa(x)$出发的态射。局部环$\mathcal{O}_{X,x}$给出了一个更大的测试方案。

::: proposition prop:schm-points (一个点的两个标准映射) {lean="none: the proof is long and is left to a later pass"}
设$X$为一个方案，且$x \in X$。设$U = \operatorname{Spec} A$为包含$x$的一个仿射开集，设$\mathfrak{p} \subseteq A$为$x$中的素理想。

1. 同态 $A \to A_{\mathfrak{p}} = \mathcal{O}_{X,x}$ 给出一个态射 $j_x : \operatorname{Spec}\mathcal{O}_{X,x} \to X$。它不依赖于 $U$。它是将点集 $y \in X$ 上带有 $x \in \overline{\{y\}}$ 的子集拓扑下的同胚，并且在茎上是同构的。
2. $j_x$与$\operatorname{Spec}\kappa(x) \to \operatorname{Spec}\mathcal{O}_{X,x}$的复合是一个映射$i_x : \operatorname{Spec}\kappa(x) \to X$，其像为$x$。函数$f$沿$i_x$的拉回是其值$f(x)$。
3. 设$K$为一个域。映射$\operatorname{Spec} K \to X$是点$x \in X$与域同态$\sigma : \kappa(x) \to K$的有序对$(x, \sigma)$。$(x, \sigma)$的映射是$\operatorname{Spec} K \to \operatorname{Spec}\kappa(x)$与$i_x$的复合。
:::

::: proof
1. *独立性。* 设$V$为包含$x$的另一个仿射开集。由@prop:schm-basis可知，存在一个基本开集$W = U_f = V_g$，满足$x \in W$。从$\mathcal{O}_X(U)$和$\mathcal{O}_X(V)$到茎的同态均通过$\mathcal{O}_X(W)$。因此，两个指向$X$的态射都等于由$W$给出的态射。

   *图像。* $A_{\mathfrak{p}}$的素元是$\mathfrak{q} \subseteq \mathfrak{p}$的素元$A$（@thm:lclz-prime-correspondence），这些是具有$x \in \overline{\{y\}}$的点$y \in U$。具有$x \in \overline{\{y\}}$的点$y \in X$位于包含$x$的每一个开集中，因此它位于$U$。对于$a \in A$和$s \notin \mathfrak{p}$，集合$D(a/s)$是$D(a)$的原像。所以$\operatorname{Spec} A_{\mathfrak{p}}$具有$U$的一个子集的拓扑结构。在$\mathfrak{q}$处的层上，同态是$A_{\mathfrak{q}} \to (A_{\mathfrak{p}})_{\mathfrak{q}A_{\mathfrak{p}}}$。两个环都是以$A$为分子、分母不在$\mathfrak{q}$中的分式环，因此是同构的。
2. $A \to \kappa(x)$的核是$\mathfrak{p}$，因此像点是$x$。其余部分是值的定义。
3. 设$h : \operatorname{Spec} K \to X$是一个态射，设$x$为其像，取$U = \operatorname{Spec} A$如上所述。则$h$是到$U$的态射，因此由一个同态$A \to K$给出。其核为$\mathfrak{p}$。它可扩展至分母在$\mathfrak{p}$之外的分数，并以唯一方式通过$A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}} = \kappa(x)$。反之，每一个$\sigma$都给出这样的同态。
:::

满足$x \in \overline{\{y\}}$的点$y$称为$x$的*泛化*，而$x$称为$y$的*特化*。对不可约曲线的一个闭点，$\operatorname{Spec}\mathcal{O}_{X,x}$有两个点：$x$以及该曲线的泛点。如果这个局部环是离散赋值环，那么它的谱称为*特征*。它是一条曲线上能让点移动的最小的一块（@fig:schm-point-maps）。

::: figure fig:schm-point-maps {fig=g13-schm-point-maps width=0.95}
三种测试概形及其到曲面$X$的映射。点$\operatorname{Spec}\kappa(x)$映到$x$。局部概形$\operatorname{Spec}\mathcal{O}_{X,x}$包含$x$、所有经过$x$的曲线的泛点，以及$X$的泛点。一个特征$\operatorname{Spec} R$有一个闭点$s$和一个泛点$\eta$。
:::

## 从局部概形出发的映射

设$R$为局部环，$s \in \operatorname{Spec} R$为其闭点，$h : \operatorname{Spec} R \to X$为一个态射。$\operatorname{Spec} R$中唯一包含$s$的开集是整个空间，因为每个非空闭集都包含$s$。所以，若$U \subseteq X$是包含$h(s) \in U$的开集，则$h^{-1}(U)$就是一切。
$$ h(\operatorname{Spec} R) \subseteq U . $$ {#eq:schm-local-in-affine}
所以，从一个局部概形出发的映射会落入一个仿射片，并由一个环同态来描述。在@exr:schm-local-maps中你能找到所有这样的映射：它们是一个点$x$和一个局部同态$\mathcal{O}_{X,x} \to R$的配对。

## 泛点

::: proposition prop:schm-generic (每个不可约闭集都有一个泛点。)
设$X$为一个方案，$Z \subseteq X$为一个不可约闭子集。存在唯一的点$\eta \in Z$满足$\overline{\{\eta\}} = Z$。若$U$是与$Z$相交的一个仿射开集，则$\eta \in U$，且$\eta$是$Z \cap U$的通用点。
:::

::: proof
令$U$为与$Z$相交的仿射开集。$Z \cap U$是$Z$的非空开子集，因此它在$Z$中稠密，并且是不可约的。由@thm:prsp-irreducible，它在$U$中恰有一个泛点$\eta$。$\{\eta\}$在$X$中的闭包包含$Z \cap U$，所以它就是$Z$。现在设$\eta'$为满足$\overline{\{\eta'\}} = Z$的任意一点。如果$\eta' \notin U$，那么$\{\eta'\}$落在闭集$Z \setminus U$中，而该闭集比$Z$小。这是不可能的。因此$\eta' \in U$，它是$Z \cap U$的一个泛点，并且$\eta' = \eta$。
:::

::: lean prop:schm-generic
:::

所以$x \mapsto \overline{\{x\}}$是将方案上的点映射到其不可约闭子集的双射。特别地，两个不同的点具有不同的闭包。在表面$\operatorname{Spec}\mathbb{Z}[t]$上，不可约闭子集是整个表面、不可约曲线和闭点。

## 取值于环的点

像$x^2 + y^2 = 1$这样的方程在每一个环中都有解。下一个定义将这些解归集起来。

::: definition def:schm-valued-point (取值于环的点)
设$X$为概形，$A$为一个环。**$X$的 A-值点**是一个态射$\operatorname{Spec} A \to X$。我们用$X(A)$表示所有这些点的集合。更一般地，$X(T)$是对于概形$T$，所有态射$T \to X$的集合。
:::

::: lean def:schm-valued-point
:::

设$k$为一个域。一个 *$k$-概形* 是带有态射$Y \to \operatorname{Spec} k$的概形$Y$，而一个 *$k$-态射* 是保持这些到$\operatorname{Spec} k$的态射的态射。对于一个$k$-概形$Y$，我们用$Y(k)$只表示$k$-态射$\operatorname{Spec} k \to Y$。

同态$A \to B$与$\operatorname{Spec} B \to \operatorname{Spec} A$复合，给出映射$X(A) \to X(B)$。态射$X \to Y$给出映射$X(A) \to Y(A)$。

::: example ex:schm-solutions (方程的解)
1. 设 $X = \operatorname{Spec}\mathbb{Z}[x_1, \dots, x_n]/(F_1, \dots, F_m)$。从这个环到 $A$的同态由 $x_i$的像 $a_i$给出，所以
$$ X(A) = \{ a \in A^n : F_1(a) = \dots = F_m(a) = 0 \} . $$
特别地，*仿射空间* $\mathbb{A}^n_{\mathbb{Z}} = \operatorname{Spec}\mathbb{Z}[x_1, \dots, x_n]$ 有 $\mathbb{A}^n_{\mathbb{Z}}(A) = A^n$。对任意环$B$，我们记$\mathbb{A}^n_B = \operatorname{Spec} B[x_1, \dots, x_n]$。
2. 仿射直线$\mathbb{A}^1_{\mathbb{Z}}$的$\mathbb{C}$-值点为$c \in \mathbb{C}$。由@prop:schm-points，每个$c$都是一个点$x$，带有一个同态$\kappa(x) \to \mathbb{C}$。数$\sqrt{2}$和$-\sqrt{2}$给出同一个点$(t^2 - 2)$，但带有两个同态。每个超越数对应一般点$(0)$，其剩余域为$\mathbb{Q}(t)$。
3. 方程$x^2 + y^2 = -1$在$\mathbb{R}$中无解，但它在$\mathbb{R}$上的概形仍有无穷多个点。在概形中，点和一个环中的解是不同的东西。
:::

::: check chk:schm-points
1. 求$\mathbb{A}^1_{\mathbb{Z}}$中点$(3)$的剩余域和闭包。哪些点$y$满足$(3, t) \in \overline{\{y\}}$？
2. $\operatorname{Spec}\mathbb{F}_2[t]/(t^2 + t + 1)$有多少个$\mathbb{F}_4$值点？它一共有多少个点？
3. 设$R$为一个离散赋值环。用$X$中的两个点，描述态射$\operatorname{Spec} R \to X$的像。
4. 为何一个至少包含两个点的方案不是具有最粗拓扑的空间，其中仅$\varnothing$和整个空间是开集？
:::
