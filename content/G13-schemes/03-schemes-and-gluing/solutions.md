---
title: 答案与解法
---

## 自我检测

::: answer chk:schm-opening
1. 该截面是$(9 : 4)$。在$2$上，它是$(1 : 0)$，即点$0$。在$3$上，它是$(0 : 1) = \infty$。在$5$上，它是$(4 : 4)$，即点$1$。在$7$上，它是$(2 : 4)$，即点$2$。
2. 向量是$(2, 1)$和$(3, 5)$，行列式为$2 \cdot 5 - 1 \cdot 3 = 7$。它们仅在$7$相交。
3. 一个全局函数是满足$f(t) = g(-t^{-1})$的一对，因此它又是一个整数。把第二条线的坐标$u$换成$-u$。这是$\mathbb{Z}[u]$的自同构，它把规则变成$u = 1/t$。所以结果同构于$\mathbb{P}^1_{\mathbb{Z}}$。
4. 不沿$D(t)$和$D(u)$。从$\mathbb{Z}[u]$到$\mathbb{Z}[t, t^{-1}]$的同态$u \mapsto 2/t$不把$u$映到单位元。它在$\mathbb{Z}[1/2]$上成立。在$\mathbb{Z}$上，我们可以使用较小的集合$D(2t)$和$D(2u)$，这时$2$上的纤维是两条不相交的直线。
:::

::: answer chk:schm-schemes
1. 它是$D(6)$，因此是仿射的，环是$\mathbb{Z}[1/6]$。
2. 该点有一个仿射开邻域，这个邻域就是$X$。这些环恰好只有一个素理想，例如域和$\mathbb{Z}/p^e$。
3. 由@thm:aff-adjunction，它们是$\Gamma(X, \mathcal{O}_X)$的元素，也是$\Gamma(X, \mathcal{O}_X)$的单位。
4. 它是$U$中使$f|_U$不为$0$的点集。所以它是$U$中的基本开集$f|_U$。
:::

::: answer chk:schm-points
1. 剩余域是$\mathbb{F}_3(t)$，闭包是$V(3)$，即$\mathbb{F}_3$上的直线。点$y$是$(3, t)$中的素理想：点$(3, t)$，点$(3)$和$(0)$，以及满足$3$整除$f(0)$的正次数不可约多项式$f \in \mathbb{Z}[t]$所对应的点$(f)$。
2. 有两个$\mathbb{F}_4$值点，因为$t^2 + t + 1$在$\mathbb{F}_4$中有两个零点。该概形有一个点，其剩余域是$\mathbb{F}_4$。
3. 像由$x = h(s)$和$y = h(\eta)$组成。由于$s \in \overline{\{\eta\}}$且$h$连续，所以$x \in \overline{\{y\}}$。两个点可能相等。
4. 在这个拓扑中，每个点的闭包都是整个空间。由@prop:schm-generic，概形中两个不同的点有不同的闭包。
:::

::: answer chk:schm-gluing
1. 两条互不相交的直线之并。它是仿射的，环为$k[t] \times k[t]$（@exr:aff-product）。
2. 环$A_{12}$由总次数为$0$且满足$e_0 \ge 0$的单项式$x^e$生成；其他下标也一样，但$1$和$2$除外。所以$x_1/x_0$不在其中。商$x_0/x_1$在其中，且不是单位。商$x_2/x_1$是单位。
3. 它是$\mathbb{Z}/6 \cong \mathbb{F}_2 \times \mathbb{F}_3$。它有一个不同于$0$和$1$的幂等元，所以该空间不连通（@prop:lrs-idempotents）。
4. $\varphi_{13} = \varphi_{23} \circ \varphi_{12}$由$t \mapsto (t^{-1})^{-1} = t$给出。所以它是恒等映射。
:::

::: answer chk:schm-projective-points
1. 有四个，分别对应$\mathbb{F}_3$上的每个点：$(0 : 1)$、$(4 : 3)$、$(4 : 1)$和$(4 : 5)$。模$2$时，它们是$(0 : 1)$；模$3$时，它们是$(0 : 1)$、$(1 : 0)$、$(1 : 1)$和$(1 : 2)$。
2. $(6, 10, 15)$和$(0, -1)$是单模的。$(2, 4)$生成理想$(2)$。
3. 像位于满足$t = 3/5$的$U_0$中。它是同态$\mathbb{Z}[t] \to \mathbb{Q}$、$t \mapsto 3/5$的核，即$(5t - 3)$。该点不是闭点。其闭包是$3/5$的截面，并且在每个素数上都有一个点。
4. 由@eq:schm-count，共有$4 \cdot 7 = 28$个点，其中$4$个约化到$\mathbb{F}_2$上$7$个点中的每一个。要看出这一点，把向量缩放，使一个分量为$1$。另外两个分量各有两种提升。
:::

::: answer chk:schm-local-properties
1. 两者都成立。把$A_0 = 0$在元素$0$处局部化，所得不是整环。对$A = k \times k$，元素$(1, 0)$和$(0, 1)$生成$A$，并两次得到整环$k$，但$A$不是整环。
2. 向下成立，因为$A_f$的素理想是$A$的部分素理想。向上对$A = k^{11}$和$11$个单位向量不成立。
3. 是的。它是约化的，且是不可约的，因为每个非空开集都包含一般点。函数域是$k(t)$。
4. $\operatorname{Spec}\mathbb{Z}/12$不是约化的，因为$6^2 = 0$；它有两个点都是开点，所以不可约。$\operatorname{Spec}\mathbb{Z}/8$只有一个点，所以不可约，但它不是约化的。两者都不是整的。
:::

::: answer chk:schm-qcqs
1. 这里$f = a \in A$，而$X_a$是$D(a) \subseteq \operatorname{Spec} A$的原像。它由$A_a$上的直线粘合而成，所以是$\mathbb{P}^1_{A_a}$。
2. 左边是$k[t]_t = k[t, t^{-1}]$。集合$X_t$是$X$去掉两个原点，即每条直线上的$D(t)$，其环也是$k[t, t^{-1}]$。
3. 它将第一部分应用于方案$U_i \cap U_j$，而第一部分需要一个准紧致方案。
4. 并集是整个平面去掉点$(0, 1)$。平移$y \mapsto y + 1$把它变成有孔平面，所以它不是仿射的（@prop:aff-punctured）。
:::

::: answer chk:schm-varieties
1. 非闭点：一般点$(0)$，以及每个不可约多项式$f$（相差常数因子）对应的一个点$(f)$。
2. 闭点是$\infty$和点$c \in k$。还有一个点，即一般点，其剩余域是$k(t)$。
3. 我们用到了幂零函数是$0$。在$Y = \operatorname{Spec} k[x]/(x^2)$中，函数$x$在唯一的一点取值为$0$，但$x \ne 0$。
4. $\mathbb{A}^2$中两条坐标轴的并集。它的概形是约化且可约的，所以不是整的。
:::

::: answer chk:schm-computing
1. $(0, 1)$、$(1, 0)$、$(1, 1)$和$(1, 2)$。向量$(0, 2)$由$(0, 1)$标记，以$2$开头的向量由最后三个标记。
2. $v \ne 0$.
3. 向量是$(3, 1)$和$(1, 3)$，其中$\delta = 8$。它们在$2$上相交，阶为$3$。
4. $8$和$9$整除$\delta$，所以$72$整除$\delta$。包含$\delta = 0$的情形，此时两段相等。
:::

## 练习题

::: solution exr:schm-closed-points-p1
闭点是$\infty$以及$\operatorname{Spec}\mathbb{F}_2[t]$的闭点，即不可约多项式。次数就是多项式的次数。次数$1$：点$t$、$t + 1$和$\infty$。次数$2$：$t^2 + t + 1$。次数$3$：$t^3 + t + 1$和$t^3 + t^2 + 1$。共有$6$个点。

由@prop:schm-points，从$\operatorname{Spec}\mathbb{F}_8$出发的态射是点$x$连同同态$\kappa(x) \to \mathbb{F}_8$。它只当$x$的次数整除$3$时才存在。$1$次的$3$个点各有一个，$3$次的$2$个点各有三个。所以有$3 + 6 = 9$个态射。这正是$\mathbb{P}^1$在域$\mathbb{F}_8$上的点数。
:::

::: solution exr:schm-z9
如果$a$是$(a : b)$中的单位，我们就令它为$1$。这给出$(1 : b)$，其中$b$取遍$9$个元素。如果$a$不是单位，则$b$是单位，我们得到$(0 : 1)$、$(3 : 1)$和$(6 : 1)$。所以有$12$个点，与@eq:schm-count一致。

三个点分别约化为$\mathbb{F}_3$上每个$4$点：$(1 : b)$、$(1 : b + 3)$和$(1 : b + 6)$约化为$(1 : b)$，其中$b = 0, 1, 2$；后三个点约化为$(0 : 1)$。
:::

::: solution exr:schm-disjoint
1. 这是重叠为空时的@thm:schm-glue。这些族没有条件，所以$\Gamma(X \sqcup Y, \mathcal{O}) = \Gamma(X, \mathcal{O}_X) \times \Gamma(Y, \mathcal{O}_Y)$。
2. 若$X = \operatorname{Spec} A$且$Y = \operatorname{Spec} B$，则$X \sqcup Y \cong \operatorname{Spec}(A \times B)$（@exr:aff-product）。反之，设$Z = X \sqcup Y$是仿射的。函数$e = (1, 0)$在$X$上的值为$1$，在$Y$上的值为$0$。所以$X = Z_e$是仿射概形的一个基本开集，因而是仿射的。$Y = Z_{1 - e}$也是如此。
:::

::: solution exr:schm-axes
$A = k[x, y]/(xy)$的极小素理想是$(x)$和$(y)$，因为素理想包含$xy = 0$，所以它包含$x$或$y$，而$A/(x) = k[y]$和$A/(y) = k[x]$是整环。它们是坐标轴$x = 0$和$y = 0$的泛点（@cor:prsp-minimal-components）。在$(x)$处的局部环中，元素$y$是可逆元，因此在该处$x = 0$，该环是$k[y]_{(0)} = k(y)$。在$(y)$处，它是$k(x)$。

对于$B = \mathbb{Z}[x]/(6x)$，素理想包含$2$、$3$或$x$。商环分别是$\mathbb{F}_2[x]$、$\mathbb{F}_3[x]$和$\mathbb{Z}$，它们都是整环，且这三个理想两两互不包含。所以有三个连通分支：$2$上和$3$上的直线，以及截面$x = 0$。在$(2)$处，元素$3$和$x$都是可逆元，所以$2 = 0$，局部环是$\mathbb{F}_2(x)$。同样，在$(3)$处它是$\mathbb{F}_3(x)$。在$(x)$处，数$6$是可逆元，所以$x = 0$，局部环是$\mathbb{Q}$。
:::

::: solution exr:schm-sections-meet
1. 向量是$(1, 1)$和$(1, 7)$，行列式为$6$。它们在$2$上和$3$上相交，在两个纤维中都交于点$1$。
2. 由@ex:schm-integer-points可知，截面由互素的整数表示为$(a : b)$。在$2$上，它经过$\mathbb{F}_2$上$\mathbb{P}^1$的三个点之一。这三个点是$0$、$1$和$\infty$。所以它与$2$上的三个截面之一相交，或者与它相等。
3. 设$t = b/a$，其中整数互素。由$(a, b)$与$(1, 0)$、$(1, 1)$和$(0, 1)$的行列式分别为$-b$、$a - b$和$a$。若其中一个是$0$，则$t$是那三个截面之一，且在每个素理想上都与自身相交。所以$a$、$b$和$a - b$在差一个符号的意义下必须是$2$的幂。若$a$和$b$都是奇数，则它们都是$\pm 1$，且$a \ne b$，所以$t = -1$。若$a$是奇数而$b$是偶数，则$a$和$a - b$都是奇数，所以两者都是$\pm 1$，由$b \ne 0$得$a - b = -a$和$t = 2$。若$b$是奇数而$a$是偶数，则同样$t = 1/2$。三个数$-1$、$2$和$1/2$具有这一性质。
:::

::: solution exr:schm-open-noetherian
设$X = U_1 \cup \dots \cup U_r$，其中各仿射开集的环都是诺特环，且设$U \subseteq X$为开集。每个$U_i$都是诺特空间（@prop:prsp-noetherian-space）。所以开集$U \cap U_i$是拟紧的，并且是$U_i$中有限多个基本开集的并。这些基本开集的环是诺特环的局部化，所以是诺特环。因此$U$是有限多个环为诺特环的仿射开集的并。

设$S = k[x_1, x_2, \dots]$，并设$U = \operatorname{Spec} S \setminus \{o\}$，其中$o$是理想$(x_1, x_2, \dots)$对应的点。集合$D(x_i)$覆盖$U$。其中有限多个，即$D(x_1), \dots, D(x_N)$，其并集不包含素理想$(x_1, \dots, x_N)$对应的点，而该点属于$U$。所以$U$不是拟紧的，而$\operatorname{Spec} S$是拟紧的。
:::

::: solution exr:schm-quasi-compact
设$X$是拟紧的。它的仿射开集覆盖$X$，所以其中有限多个仿射开集也覆盖它。反之，设$X = U_1 \cup \dots \cup U_r$，其中各仿射开集，并给定$X$的一个开覆盖。每个$U_i$都是拟紧的（@prop:prsp-quasi-compact），所以开覆盖中有限多个集合的并包含$U_i$。这些集合合起来就是有限多个集合，覆盖$X$。

对$f \in \Gamma(X, \mathcal{O}_X)$，集合$X_f \cap U_i$是$f|_{U_i}$的基本开集，因此是仿射的。所以$X_f$是$r$个仿射开集的并。
:::

::: solution exr:schm-local-maps
1. 对于一对$(x, \varphi)$，取$\varphi$的态射与@prop:schm-points的态射$j_x$的复合$\operatorname{Spec} R \to \operatorname{Spec}\mathcal{O}_{X,x} \to X$。由于$\varphi$是局部的，闭点映到$\operatorname{Spec}\mathcal{O}_{X,x}$的闭点，而后者又映到$x$。

   反之，设$h : \operatorname{Spec} R \to X$是一个态射，且对闭点$s$有$h(s) = x$。$h$在$s$处的茎上的同态是一个局部同态$\varphi : \mathcal{O}_{X,x} \to R$。取一个仿射开集$U = \operatorname{Spec} A$，使得$x \in U$。由@eq:schm-local-in-affine可知，$h$是到$U$的态射，且由同态$\alpha : A \to R$给出。在$s$处的茎上，这说明$\alpha$是$A \to A_{\mathfrak{p}} = \mathcal{O}_{X,x}$与$\varphi$的复合。所以$h$是配对$(x, \varphi)$的态射。若从配对出发，则其态射在茎上的同态是$\varphi$，因为$j_x$在茎上是同构。所以这两个映射互为逆映射。
2. $\operatorname{Spec}(k \times k)$是两个点的不相交并，这两个点的剩余域都是$k$。我们把其中一个点送到一个原点，把另一个点送到另一个原点。假设两个原点都在某个仿射开集$U$中。$U$上的函数是一对有理函数$a(t)$和$b(t)$，它们在$k(t)$中相等。所以它在两个原点处取相同的值。但仿射概形的两个闭点是两个极大理想$\mathfrak{m} \ne \mathfrak{m}'$，而$\mathfrak{m}$中不在$\mathfrak{m}'$里的元素只在其中一个处取值为$0$。
:::

::: solution exr:schm-noetherian-qs
设$U$和$V$是局部诺特概形的拟紧开子集。则$U$是有限多个仿射开集的并，且它们的环都是诺特环。所以$U$是诺特概形。由@exr:schm-open-noetherian知，它的开子集$U \cap V$也是诺特概形，因此是拟紧的。

不。具有两个原点的平面（@ex:schm-two-origins）是两个仿射平面的并，所以是诺特概形。这两个平面交于去心平面，而去心平面不是仿射的。
:::

::: solution exr:schm-two-origins-plane
设 $P = \operatorname{Spec} S$ 和 $W = P \setminus \{o\}$。$P$ 的两个副本 $P_1$ 和 $P_2$ 是 $X$ 的仿射开集，且 $P_1 \cap P_2 = W$。

1. 环$S$是诺特环，所以$X$是诺特环。使用@exr:schm-noetherian-qs。
2. $P_1$和$P_2$是准紧致的，而$W$不是，由@exr:schm-open-noetherian的解可知。
3. 我们先证明对每个$f \in S$都有$\mathcal{O}(W_f) = S_f$。设$W' = D(x_1) \cup D(x_2) \subseteq W$。由@exr:aff-punctured-ring，对包含其余变量的系数环，限制映射$S \to \mathcal{O}(W')$是同构。集合$W'$是两个仿射开集的并，这两个仿射开集交于一个仿射开集。所以由@lem:schm-qcqs得$\mathcal{O}(W'_f) = S_f$。环$S$是整环，所以从$W_f$到$W'_f$的限制映射是单射。复合映射$S_f \to \mathcal{O}(W_f) \to \mathcal{O}(W'_f) = S_f$是恒等映射，所以$\mathcal{O}(W_f) = S_f$。

   $X$上的函数是一对函数$a, b \in S$，分别定义在$P_1$和$P_2$上，并在$W$上一致，所以$a = b$且$\Gamma(X, \mathcal{O}_X) = S$。集合$X_f$是$D(f)$在$P_1$中的部分与$P_2$中的部分的并，这两部分交于$W_f$。所以$X_f$上的函数是一对$S_f$中的元素，它们在$\mathcal{O}(W_f) = S_f$中一致。因此$\mathcal{O}_X(X_f) = S_f = \Gamma(X, \mathcal{O}_X)_f$。我们没有用到变量个数有限这一点。
:::

::: solution exr:schm-stalks
1. 约化环的局部化是约化环。证明与@lem:schm-examples中的相同。所以约化概形的茎都是约化的。反之，设所有茎都是约化的，令$a \in \mathcal{O}_X(U)$是幂零的。它在每个点处的芽都是$0$，所以$a = 0$。
2. $\operatorname{Spec}(k \times k)$有两个点，茎都是$k$，而$k \times k$不是整环。
3. 由第1部分，$X$是约化的。它的拓扑空间是诺特空间且非空，所以它有有限多个不可约分支$Z_1, \dots, Z_r$，且$r \ge 1$。设$\eta_i$是$Z_i$的泛点。假设$x \in Z_1 \cap Z_2$，则$\eta_1$和$\eta_2$是$\operatorname{Spec}\mathcal{O}_{X,x}$（@prop:schm-points）中的点，且各自是其中的极小素理想，因为分支在不可约集里是极大的。整环只有一个极小素理想，所以$\eta_1 = \eta_2$且$Z_1 = Z_2$。因此各分支两两不交。每个分支都是闭集，其补集是有限多个闭集的并，所以每个分支也是开集。因为$X$是连通的，所以$r = 1$。因此$X$是不可约且约化的，而由@prop:schm-integral知它是整环。
:::

::: solution exr:schm-no-qc
1. 在$k[t]/(t^n)$中，元素$t$是幂零的。所以$X_f = \varnothing$，且$a = 1$限制到$X_f$上就是$0$。但$f^m \cdot 1 = f^m$不是$0$，因为在满足$n = m + 1$的分支里$t^m \ne 0$。
2. 集合$X_f$是集合$D(t)$的不交并。取$b = (1/t^n)_n$。若$f^mb$能延拓到$c \in \Gamma(X, \mathcal{O}_X)$，则对所有$n$有$t^m/t^n \in k[t]$。这对$n = m + 1$不成立。对于第1部分，设$a = (a_n)$满足$a|_{X_f} = 0$。则$a_n = 0$在$k[t, t^{-1}]$中，所以对所有$n$有$a_n = 0$，且$a = 0$。
:::

::: solution exr:schm-class-group
1. 集合$D(2)$和$D(3)$覆盖$\operatorname{Spec} B$，因为$3 - 2 = 1$。在$B_2$上，向量$(2, w)$是幺模的，因为$2$是可逆元。在$B_3$上，向量$(\bar{w}, 3)$是幺模的。在$B_6$中，元素$\bar{w}$是可逆元，因为$w\bar{w} = 6$。所以$v = \bar{w}/2$是$B_6$的可逆元，且$v \cdot (2, w) = (\bar{w}, w\bar{w}/2) = (\bar{w}, 3)$。由@lem:schm-vector-map可知，这两个态射在$D(6)$上一致，并粘合为$h$。
2. 假设$h = [(a, b)]$有一个单模向量$(a, b) \in B^2$。在$B_2$上，向量$(a, b)$和$(2, w)$相差一个单位。所以$aw = 2b$在$B_2$中成立，这在整环$B$中也成立。对于理想$I = (2, w)$，我们得到
$$ aI = (2a, aw) = (2a, 2b) = 2 \, (a, b) = 2B . $$
   所以 $a \ne 0$，且 $2 = ac$对某个 $c \in I$成立。然后 $aI = acB$，且 $I = cB$是主理想。这与 @prop:dede-class-z-sqrt-5矛盾，因为这说明 $I$类非平凡。
:::

::: solution exr:schm-finite-not-affine
设$s_1$和$s_2$为闭点，$\eta$为开点，$v_1$和$v_2$分别为$R_1$、$R_2$在$K$上的赋值。由@thm:schm-glue$\Gamma(X, \mathcal{O}_X) = R_1 \cap R_2$，$K$为一个子环。

若$R_1 = R_2$，则一个函数是元素$a \in R_1$，且它在$s_1$处的值等于$0$当且仅当它在$s_2$处的值等于$0$。因此$u_X$将$s_1$和$s_2$映射到同一点，而$X$不是仿射的。

设$R_1 \ne R_2$。首先，$R_1 \not\subseteq R_2$。假设$R_1 \subseteq R_2$，并取$c \in R_2 \setminus R_1$。则$v_1(c) < 0$。$K$中的每个元素都具有形式$dc^m$，其中$d \in R_1$，且$m$很大。所以$K \subseteq R_2$，矛盾。同样地，$R_2 \not\subseteq R_1$。

取$a \in R_1 \setminus R_2$和$b \in R_2 \setminus R_1$，令$c = b/a$。则$v_1(c) < 0$，且$v_2(c) > 0$。设
$$ e = \frac{1}{1 + c} , \qquad 1 - e = \frac{c}{1 + c} . $$
我们有 $v_1(1 + c) = v_1(c)$ 和 $v_2(1 + c) = 0$。所以 $v_1(e) > 0$、$v_2(e) = 0$、$v_1(1 - e) = 0$ 和 $v_2(1 - e) > 0$。因此 $e \in R_1 \cap R_2$。函数 $e$ 在 $s_1$ 处是 $0$，不在 $s_2$ 处，而 $1 - e$ 在 $s_2$ 处是 $0$，不在 $s_1$ 处。两者在 $K$ 处均不为零。所以 $X_e = \{s_2, \eta\} = \operatorname{Spec} R_2$ 和 $X_{1 - e} = \operatorname{Spec} R_1$。这些是仿射的，且 $e + (1 - e) = 1$。由 @thm:schm-affine-criterion 可知 $X$ 是仿射的。
:::

::: solution exr:schm-origins-automorphisms
设$X_1$和$X_2$为$X$中$u = u_X : X \to \operatorname{Spec} k[t]$的两条直线。对于$a \in k^\times$，自动同构$t \mapsto at$使这两条直线各自不变，并保持不变粘合规则$u = t$。因此它给出$X$的一个自动同构$\sigma_a$，且固定两个原点。交换这两条直线是阶为$2$的自动同构$\tau$。我们有$\sigma_a\tau = \tau\sigma_a$，且$\tau$不是$\sigma_a$。因此这些自动同构构成一个群，同构于$k^\times \times \mathbb{Z}/2$。

设$\sigma$为任意$k$-线性自同构。它给出$k$-线性自同构作用于$\Gamma(X, \mathcal{O}_X) = k[t]$，因此$t \mapsto at + b$与$a \in k^\times$及$b \in k$。该直线上的自同构保持$u$不可单射的点集不变。唯一的此类点是$t = 0$，所以$b = 0$。我们将$\sigma$替换为其与$\sigma_a^{-1}$的复合，得到$u \circ \sigma = u$。然后$\sigma$交换两个原点。在需要时，与$\tau$复合后，它固定两个原点。在原点之外，$u$是单射的，因此$\sigma$固定所有点，并将$X_1$和$X_2$映射到自身。$u$在$X_i$上的限制是同构，因此$u \circ \sigma = u$给出$\sigma|_{X_i} = \mathrm{id}$。故$\sigma = \mathrm{id}$。
:::

::: solution exr:schm-no-closed-point
1. 设$X \ne \varnothing$是拟紧的。用仿射开集写成$X = U_1 \cup \dots \cup U_r$，并取尽可能小的$r$。则$r \ge 1$，且闭集$Z = X \setminus (U_2 \cup \dots \cup U_r)$非空。它在$U_1$中，是仿射概型$U_1$的非空闭集。所以它是$V(J)$，其中理想$J \ne \mathcal{O}_X(U_1)$，并且它包含一个极大理想：一点$x$，它是$U_1$中的闭点。于是$x$是$Z$中的闭集，$Z$是$X$中的闭集。所以$x$是$X$中的闭集。
2. $G$上的序是保持加法的全序。$x_i$中每个单项式$x^\alpha$都有指数$\alpha \in G$。对多项式$f \ne 0$，令$v(f)$为$f$中出现的单项式的最小指数。令$x^\alpha$和$x^\beta$分别为$f$和$g$中的最小单项式。对于$f$和$g$中其他任意一对单项式$x^{\alpha'}$、$x^{\beta'}$，有$\alpha' + \beta' > \alpha + \beta$。因此$x^{\alpha + \beta}$出现在$fg$中，且是最小的。这就给出$v(fg) = v(f) + v(g)$。$f + g$的单项式出现在$f$或$g$中，所以$v(f + g) \ge \min(v(f), v(g))$。现在令$v(f/g) = v(f) - v(g)$。由第一条规则，它定义明确。取公分母时，第二条关于分数的规则随之成立。因此$v$是一个赋值，且$v(x_i)$是第$i$个单位向量。
3. $V$由$0$以及具有$v \ge 0$的元素组成。它是一个赋值环，且$\mathfrak{m}$由$0$以及具有$v > 0$的元素组成。对于$n \ge 0$，令$\tau_n : G \to \mathbb{Z}^n$取前$n$个项，并按$\mathbb{Z}^n$进行字典序排列。若$\alpha \ge 0$，则$\tau_n(\alpha) \ge 0$。设定
$$ \mathfrak{p}_n = \{0\} \cup \{ c \in V : c \ne 0, \ \tau_n(v(c)) > 0 \} . $$
   这是一个理想：对$c, d \in \mathfrak{p}_n$和$e \in V$，$v(ce)$和$v(c + d)$的前$n$个分量在$\mathbb{Z}^n$中为正，或者该元素是$0$。它是素理想：如果$c$和$d$都不在其中，则$\tau_n(v(c)) = \tau_n(v(d)) = 0$，所以$\tau_n(v(cd)) = 0$，于是$1$不在其中。元素$x_{n+1}$在$\mathfrak{p}_{n+1}$中，但不在$\mathfrak{p}_n$中。所以
$$ 0 = \mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \mathfrak{p}_2 \subsetneq \cdots , \qquad \bigcup_n \mathfrak{p}_n = \mathfrak{m} . $$
   最后一个等式成立，因为一个正$\alpha \in G$在其第一个非零项出现在某个位置$n$，然后$\tau_n(\alpha) > 0$。没有$\mathfrak{p}_n$是$\mathfrak{m}$，因为这条链不会终止。

   设$U = \operatorname{Spec} V \setminus \{\mathfrak{m}\}$。它是开集，因为$\mathfrak{m}$是闭点，所以它是概型，并且包含点$(0)$。设$\mathfrak{q}$为$U$的一点。则$\mathfrak{q} \subsetneq \mathfrak{m}$，所以存在元素$c \in \mathfrak{m} \setminus \mathfrak{q}$，且对某个$n$有$c \in \mathfrak{p}_n$。所以$\mathfrak{p}_n \not\subseteq \mathfrak{q}$。赋值环的理想构成一条链（@prop:dede-valuation-local），所以$\mathfrak{q} \subsetneq \mathfrak{p}_n$。点$\mathfrak{p}_n$在$U$中，并且在$\mathfrak{q}$的闭包中，但它不是$\mathfrak{q}$。所以$\mathfrak{q}$在$U$中不是闭的。由第 1 部分，$U$不是拟紧的。
:::

::: solution exr:schm-count
1. 函数`Points`在`examples/G13/gluing/gluing.go`中是@alg:schm-points。它的检验将向量个数与所有$m \le 100$和$n = 1, 2$的乘积公式进行比较，两者相等。对所有$m \le 100$的求和在$\mathbb{P}^1$处为$7664$，在$\mathbb{P}^2$处为$592151$。
2. 对于$m = 90 = 2 \cdot 9 \cdot 5$有$3 \cdot 12 \cdot 6 = 216$个点，这是最多的。这个数是$m \prod_{p \mid m}(1 + 1/p)$，所以当$m$大且有许多小素因子时，它就很大。
3. 对于$m \ge 2$，向量$(1, b)$和$(0, 1)$给出$m + 1$个不同的点。所以$12$个点需要$m \le 11$。程序找到$m = 6, 8, 9, 11$。公式给出$3 \cdot 4$、$4 \cdot 3$、$3 \cdot 4$和$12$。
:::

::: solution exr:schm-lean
在 Mathlib 中，仿射开集具有类型`IsAffineOpen U`，它表示概型`U`是仿射的。如果$U$是整个空间，则由`Scheme.topIso`，该概型同构于$X$；而同构于仿射概型的概型是仿射的。

```lean
import Mathlib.AlgebraicGeometry.AffineScheme

open AlgebraicGeometry in
example (X : Scheme) (U : X.Opens) (hU : IsAffineOpen U) (h : U = ⊤) :
    IsAffine X := by
  subst h
  have : IsAffine (⊤ : X.Opens) := hU
  exact .of_isIso X.topIso.inv
```
:::
