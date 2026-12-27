---
title: 答案与解法
---

## 自我检测

::: answer chk:fpr-opening
1. 模$5$的平方数是$0, 1, 4$，解为$(\pm 1, 0)$和$(0, \pm 1)$。同样的四组解也是模$3$的解。根据中国剩余定理（@thm:rcrt-crt），模$15$的一个解是模$3$的一个解与模$5$的一个解的配对。因此共有$4 \cdot 4 = 16$个解。
2. 这里$x$是奇数，$y$是偶数。于是$x^2 = 1$模$8$，所以$y^2 = 0$和$y \in \{0, 4\}$。共有$4 \cdot 2 = 8$个解。
3. 模$4$有$17 \equiv 1$和$19 \equiv 3$。因此解的个数是$16$和$20$。
4. 态射$\operatorname{Spec}\mathbb{Z} \to C$是满足$x^2 + y^2 = 1$的一对整数。共有四个：$(\pm 1, 0)$和$(0, \pm 1)$。在$\mathbb{Q}$上这样的态射有无穷多个，因为对每个$t \in \mathbb{Q}$，@eq:fpr-circle-lines都给出一个不同的解。
:::

::: answer chk:fpr-base
1. 它们是$A$-代数同态$A[t] \to A[t]$，每一个由$t$在$F \in A[t]$中的像给出。因此，每个多项式$F$对应一个这样的同态。
2. 由$t \mapsto c$可知，每个$c \in \mathbb{C}$对应一个同态。这个同态的像是$\mathbb{R}[t] \to \mathbb{C}$的核。对实数$c$，像是$(t - c)$。对非实数$c$，像是多项式$(t - c)(t - \bar c)$的理想，所以$c$和$\bar c$给出同一个点。
3. 一个态射$T \to X \times_X Y$是具有$(a, b)$，且满足$a : T \to X$、$b : T \to Y$和$a = g \circ b$的有序对。因此，任何态射$b$都决定了$a$。故$Y$具有泛性质。
4. 是的。该图与第二投影$q$的复合是$u$。
:::

::: answer chk:fpr-existence
1. 在仿射情形中，@thm:aff-adjunction用于不必是仿射的概形$T$。在第1步中，即使$T$是仿射的，$T$的开子概形$T_i$也不必是仿射的。因此$P_i$的泛性质需要对所有概形成立。
2. 它是空集。乘积中的点$z$会在$S_1 \cap S_2 = \varnothing$中有一个像。
3. 它用了$mn$个仿射开集。
4. 乘积被$\operatorname{Spec} k[x, t]$和$\operatorname{Spec} k[x, t^{-1}]$覆盖，二者相交于$\operatorname{Spec} k[x, t, t^{-1}]$。整体函数是$k[x, t] \cap k[x, t^{-1}] = k[x]$中的元素。
:::

::: answer chk:fpr-points
1. 设$\alpha = \sqrt[3]{2}$，$K = \mathbb{Q}(\alpha)$。这个环是$K[x]/(x^3 - 2)$，且$x^3 - 2 = (x - \alpha)(x^2 + \alpha x + \alpha^2)$。第二个因子在$K \subseteq \mathbb{R}$中没有根，因为它的根不是实数。所以有两个点。它们的剩余域作为$\mathbb{Q}$上的扩张，次数分别为$3$和$6$。
2. $xy = 1$的泛点落在$(\eta, \eta)$上。因此这些点是平面的泛点，以及所有不是竖直或水平直线的不可约曲线的泛点。
3. 这个环是$k[x]/(x^2(x - 1)) = k[x]/(x^2) \times k$。对每个域$k$，有一个双点$x = 0$和一个单点$x = 1$。
4. 两个剩余域都是 $\mathbb{C}$，且 $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} = \mathbb{C} \times \mathbb{C}$。因此有两个点，$(x^2 + 1, y - x)$ 和 $(x^2 + 1, y + x)$。
:::

::: answer chk:fpr-base-change
1. 这些环是$\mathbb{F}_5[x]/(x^2)$、$(\mathbb{Z}/25)[x]/(x^2 - 5)$和$\mathbb{Q}(\sqrt{5})$。只有第三个是约化的。在第二个环中$x^4 = 25 = 0$，且$x \ne 0$。
2. 它们相等。两者都表示$S$上从$S'$-概形$T$出发的态射$T \to X$，并且每个这样的态射的像都在$X_U$中。
3. 一个例子是$\mathbb{A}^2$中$\mathbb{Z}_{(5)}$上的概形$x^2 - 5xy = 25$。在$\mathbb{Q}$上取$u = x$和$v = x - 5y$。则方程为$uv = 25$，一般纤维是$\operatorname{Spec}\mathbb{Q}[u, u^{-1}]$。模$5$时方程变为$x^2 = 0$，所以特殊纤维不是约化的。
:::

::: answer chk:fpr-immersions
1. 它们是$\operatorname{Spec}\mathbb{Z}/2^a3^b$，其中$a, b \ge 1$。
2. 它是$D(x)$的开浸入。它不是闭浸入，因为它的像不是闭集。同态$k[x] \to k[x, x^{-1}]$也不是满射。
3. 它的像是$X$中的开闭子集。反之，每个开闭子集都给出这样的一个$i$。对$X = \operatorname{Spec} A$，它们属于$A$的幂等元。
4. 环是$k[x, y]/(y - x^3, y) = k[x]/(x^3)$。它是一个点，且环作为$k$上的代数维数为$3$。直线$y = 0$是拐点处的一条切线。
:::

::: answer chk:fpr-reduced
1. 我们有$72 = 2^3 \cdot 3^2$。$\mathbb{Z}/72$的幂零根是$(6)$，所以$X_{\mathrm{red}} = \operatorname{Spec}\mathbb{Z}/6$。闭子概形是$\operatorname{Spec}\mathbb{Z}/d$，其中$d$取遍$72$的$12$因子。当$d = 1$时，它是空概形。
2. 它是$A \to A_f$的像的$\operatorname{Spec}$。如果$A$是整环且$f \ne 0$，则这个映射是单射，像是$\operatorname{Spec} A$。如果$f$是幂零元，则$A_f = 0$，像是空集。
3. 并非总是如此。$(X_{\mathrm{red}})_K$是$X_K$中包含所有点的闭子概形，因此包含$(X_K)_{\mathrm{red}}$。它们相等当且仅当$(X_{\mathrm{red}})_K$是约化的。对于满足$K = k(t^{1/p})$的$k = \mathbb{F}_p(t)$和$X = \operatorname{Spec} K$，这并不成立。
:::

::: answer chk:fpr-geometric
1. 对于$c \ne 0$，多项式在$\overline{\mathbb{Q}}$上分解为$(x - \sqrt{c}\,y)(x + \sqrt{c}\,y)$，有两个不同的因式。因此$X_{\overline{\mathbb{Q}}}$是约化的，它是两条不同直线的并。对于$c = 0$，它是$x^2 = 0$，不可约且非约化。因此它仅在$c = 0$时几何不可约，恰好当$c \ne 0$时几何约化。
2. 有三个，分别对应$x^3 - 2$的每个复根。该概形只有一个点。
3. 是的。$K$的扩域$L$也是$k$的扩域，且$(X_K)_L = X_L$。
4. 它用于@lem:vdim-separating，以找出$t_1, \dots, t_r$，使得$F$在$k(t_1, \dots, t_r)$上可分。对于$F = \mathbb{F}_p(t^{1/p})$在$k = \mathbb{F}_p(t)$上的情形，有$r = 0$，而$F$在$k$上不可分。
:::

::: answer chk:fpr-computing
1. 模 $3$有 $g = (x^2 + 1)^2$。对于 $d = 1$，得到 $\gcd(g, x^3 - x) = 1$。对于 $d = 2$，多项式 $x^2 + 1$整除 $x^9 - x$，所以 $h = x^2 + 1$。对于 $e = 1$：$g = x^2 + 1$且$h' = x^2 + 1$，所以$n_{2, 1} = 0$。对于 $e = 2$：$g = 1$且$h' = 1$，所以$n_{2, 2} = 1$。该纤维是一个点，剩余域为$\mathbb{F}_9$，重数为$2$。
2. 模 $2$时，多项式为 $-1$，纤维为空。模 $3$时，它为 $2x - 1 = 2(x - 2)$，纤维是一个点，剩余域为 $\mathbb{F}_3$。该环是 $\mathbb{Z}[1/2]$。
3. 这些点的剩余域是$\mathbb{F}_5$和$\mathbb{F}_{25}$。域$\mathbb{F}_{125}$不包含$\mathbb{F}_{25}$。因此，存在一个在$\mathbb{F}_{125}$中取值的点。在$\mathbb{F}_{25}$中取值的点有$1 + 2 = 3$个，因为$\mathbb{F}_{25}$有两个自同构。
4. $N(1000) = N(8)N(125) = 16 \cdot 25 \cdot 4 = 1600$.
:::

## 练习题

::: solution exr:fpr-quadratic-fibres
在$2$上，多项式是$x^2 + 1 = (x + 1)^2$，在$3$上是$x^2$。两个纤维都是一个点，重数为$2$，剩余域为$\mathbb{F}_p$。在$5$上，元素$3$不是平方数，因此纤维是一个点，剩余域为$\mathbb{F}_{25}$。在$11$上，有$5^2 = 25 = 3$，纤维是两个点$x = \pm 5$。在$13$上，有$4^2 = 16 = 3$，纤维是两个点$x = \pm 4$。在$5$、$11$和$13$上的点是单点，而在$11$和$13$上的点的剩余域为$\mathbb{F}_p$。
:::

::: solution exr:fpr-characteristics
$\operatorname{Spec}\mathbb{Q}$在$\operatorname{Spec}\mathbb{Z}$中的像是泛点，$\operatorname{Spec}\mathbb{F}_p$的像是$(p)$。乘积中的一个点将同时以这两个点为像。在$\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{F}_p$中有$a \otimes b = (a/p) \otimes pb = 0$。因此该环是$0$，其谱为空。
:::

::: solution exr:fpr-basic-intersection
积是$A_f \otimes_A A_g$的谱。由万有性质，从该环到$B$的同态，等价于一个$A \to B$的同态，它将$f$和$g$映射为单位元。这等价于将$fg$映射为单位元。因此$A_f \otimes_A A_g = A_{fg}$，积是$D(fg) = D(f) \cap D(g)$，如@ex:fpr-open-intersection所示。
:::

::: solution exr:fpr-gaussian-field
有$\mathbb{C} \otimes_{\mathbb{Q}} \mathbb{Q}[x]/(x^2 + 1) = \mathbb{C}[x]/((x - i)(x + i)) = \mathbb{C} \times \mathbb{C}$。有两个点，它们的剩余域都是 $\mathbb{C}$。
:::

::: solution exr:fpr-sum-ideals
1. 由@lem:fpr-affine可知，乘积是$A/I \otimes_A A/J$的谱。从这个环到$B$的同态是同态$A \to B$，在$I$和$J$上满足$0$，即在$I + J$上满足。因此该环是$A/(I + J)$。
2. 概形$Z \sqcup Z'$是$A/I \times A/J$的谱，$A \to A/I \times A/J$的核是$I \cap J$。由@prop:fpr-image可知，像为$\operatorname{Spec} A/(I \cap J)$。
3. $L_1$与$L_2$的并的理想是$(x) \cap (y) = (xy)$。它与$D$的交的环是$k[x, y]/(xy, x - y) = k[x]/(x^2)$。交集$D \cap L_1$和$D \cap L_2$的理想都是$(x, y)$。因此它们的并是原点，环为$k$。两个子概形有相同的点但互不相同：$(I_1 \cap I_2) + J$小于$(I_1 + J) \cap (I_2 + J)$。
:::

::: solution exr:fpr-graph
我们使用取值于概形 $T$ 的点，以及 @eq:fpr-functor。

1. 基变换的一个$T$值点是$(x, y) \in (X \times_S Y)(T)$和$y' \in Y(T)$组成的一对，且满足$(u \circ x, y) = (y', y')$。因此$y = y' = u \circ x$，而该点由$x \in X(T)$决定，它是任意的。所以$X$是基变换。它到$X \times_S Y$的投影是$x \mapsto (x, u \circ x)$，即图像。
2. $E$的一个$T$值点是$h \in X(T)$和$y \in Y(T)$组成的一对，且满足$(u \circ h, v \circ h) = (y, y)$。因此，态射$T \to E$就是满足$u \circ h = v \circ h$的$h$。
3. 设 $S = \operatorname{Spec} R$ 和 $Y = \operatorname{Spec} B$。对角线属于 $B \otimes_R B \to B$、$b \otimes b' \mapsto bb'$，且是满射。因此 $\Delta_Y$ 是一个闭 immersing，其基变换 $E \to X$（@prop:fpr-immersions）也是闭浸入。对于线 $Y$ 在 $k$ 上有两个原点，取 $X = \mathbb{A}^1_k$，令 $u$ 和 $v$ 为两个包含映射。点 $x \ne 0$ 有一个开邻域 $D(t)$，在此邻域上 $u = v$。在 $x = 0$ 处，像不同。因此 $E$ 是开子概形 $\mathbb{A}^1_k \setminus \{0\}$，它不是闭的。
:::

::: solution exr:fpr-pasting
1. 复合$\operatorname{Spec}\kappa(s') \to S' \to S$等于$\operatorname{Spec}\kappa(s') \to \operatorname{Spec}\kappa(s) \to S$（@prop:schm-points）。由粘贴，$X$沿第一条路径的基变换是$(X_{S'})_{s'}$，沿第二条路径的基变换是$X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(s')$。
2. 将第1部分应用于$S' = Y$。以$s$为$y$的像，则纤维是$X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(y)$。
3. 由粘贴，态射$u \times \mathrm{id}_Y : X \times_S Y \to X' \times_S Y$是$u$沿投影$X' \times_S Y \to X'$的基变换。同样地，$\mathrm{id}_{X'} \times v$是$v$的基变换。现在$u \times v = (\mathrm{id}_{X'} \times v) \circ (u \times \mathrm{id}_Y)$。
:::

::: solution exr:fpr-chart-of-blowup
设 $\kappa = \kappa(P)$。纤维是 $\kappa[x, y]/(x - a, xy - b) = \kappa[y]/(ay - b)$ 的谱。

若$a \ne 0$，则为一个剩余域为$\kappa$的点，其中$y = b/a$。若$a = 0$且$b \ne 0$，该环是$0$，纤维为空。若$a = b = 0$，则$P$是原点，纤维是直线$\mathbb{A}^1_k$。

所以像是 $D(x) \cup \{o\}$，原点为 $o$。它不是闭集，因为它包含平面的泛点且不是整个平面。它也不是开集：其补集是直线 $x = 0$ 去掉原点。这条直线的泛点的闭包包含 $o$，因此其补集不是闭集。
:::

::: solution exr:fpr-surjective
1. 设$X \to S$是满射，且$s' \in S'$的像是$s$。存在$x \in X$在$s$之上。由@prop:fpr-points可知，存在$X \times_S S'$中的一个点在配对$(x, s')$之上。
2. 设 $s \in S$。取 $s' \in S'$ 在 $s$ 之上，以及 $X_{S'}$ 的一个点 $z$ 在 $s'$ 之上。$z$ 在 $X$ 中的像位于 $s$ 之上。
3. 取$\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}$，它是单点空间之间的映射。它到$\operatorname{Spec}\mathbb{C}$的基变换为$\operatorname{Spec}(\mathbb{C} \times \mathbb{C}) \to \operatorname{Spec}\mathbb{C}$。唯一的纤维有两个点。
:::

::: solution exr:fpr-universally-injective
1. 这是@exr:fpr-surjective的第3部分。
2. *由（a）到（b）。* 设$\alpha, \beta : \operatorname{Spec} K \to X$与$f$的复合相同。它们给出$X_K = X \times_S \operatorname{Spec} K \to \operatorname{Spec} K$的两个截面。该态射是单射，因此两个截面有相同的像$z$，且$\kappa(z)$是一个域，其中$K \to \kappa(z) \to K$是恒等映射。所以$\kappa(z) = K$，并且每个截面都是典范态射$\operatorname{Spec}\kappa(z) \to X_K$。因此$\alpha = \beta$。

   *由（b）到（c）。* 设$f(x) = f(x') = s$。设$K$是$\kappa(x) \otimes_{\kappa(s)} \kappa(x')$的一个剩余域，且不为$0$。我们得到$X(K)$中的两个点，像为$x$和$x'$，且在$S(K)$中像相同。所以$x = x'$，且$f$是单射。

   设 $k = \kappa(s)$，并假设 $a \in \kappa(x)$ 没有 $a^{q^n}$ 落在 $k$ 中。我们断言 $k(a)$ 到某个域有两个不同的 $k$-同态，它们在 $a$ 处取值不同。若 $a$ 在 $k$ 上超越，取 $a \mapsto T$ 和 $a \mapsto T + 1$ 映到 $k(T)$。设 $a$ 是代数的，其极小多项式为 $m(T) = m_1(T^{q^n})$，其中若 $q > 1$，则 $n$ 尽可能大；若 $q = 1$，则 $m_1 = m$。于是 $m_1$ 不可约，且 $m_1' \ne 0$，因此可分。其次数不为 $1$，因为 $a^{q^n} \notin k$。所以 $m_1$ 在 $\overline{k}$ 中有两个不同的根，$m$ 也有两个不同的根。这证明了断言。因此 $w = a \otimes 1 - 1 \otimes a$ 在从 $k(a) \otimes_k k(a)$ 到域的某个同态下的像非零，且 $w$ 不幂零。环 $k(a) \otimes_k k(a)$ 是 $\kappa(x) \otimes_k \kappa(x)$ 的子环。所以 $w$ 在那里不幂零，且 $\kappa(x) \otimes_k \kappa(x)$ 的某个素理想不含 $w$。其剩余域 $K$ 给出 $X(K)$ 中两个不同的元素，它们在 $S(K)$ 中像相同。

   从（c）到（a）。设$S' \to S$是一个态射，且$s' \in S'$的像为$s$。若$X$上不存在$s$上的点，则$s'$处的纤维为空。否则存在唯一的这样的点$x$。由@prop:fpr-points可知，$s'$上的点是$B = \kappa(x) \otimes_{\kappa(s)} \kappa(s')$的素理想。设$u = \sum_i a_i \otimes b_i \in B$。若$q > 1$，则对充分大的$n$有$u^{q^n} = \sum_i a_i^{q^n} \otimes b_i^{q^n} \in \kappa(s')$。若$q = 1$，则$\kappa(x) = \kappa(s)$且$B = \kappa(s')$。因此$B$中的每个元素是单位或幂零元，且$B$恰好有一个素理想。
:::

::: solution exr:fpr-dvr-ideal
1. $X$的开集是$\varnothing$、$\{\eta\}$和$X$。$X$的一个开覆盖包含$X$本身，而$\{\eta\}$的一个开覆盖包含$\{\eta\}$。因此，每个在$\varnothing$上取值为$0$的预层都是层。限制映射$\mathcal{I}(X) = 0 \to K$是$\mathcal{O}_X$的限制，且对每个$U$，$\mathcal{I}(U)$是$\mathcal{O}_X(U)$的理想。
2. $x$处的茎是$X$上的值，即$x$的最小邻域。因此有$(\mathcal{O}_X/\mathcal{I})_x = R/0 = R$和$(\mathcal{O}_X/\mathcal{I})_\eta = K/K = 0$。故得$Z = \{x\}$，且层的限制是作用在一个点上的环$R$。若这是个方案，则它是仿射的，因为$x$的一个仿射邻域就是整个$Z$。所以它将是$\operatorname{Spec} R$。但$\operatorname{Spec} R$有两个点。
3. 由@thm:fpr-closed-affine可知，对理想$I$有$Z = \operatorname{Spec} R/I$。核在$X$上有截面$I$，在$\{\eta\}$上有截面$I_K = I \cdot K$。因此它是满足$\mathcal{I}(X) = I$和$\mathcal{I}(\{\eta\}) = I \cdot K$的层之一。对于$I = 0$，这是零层。对于$I = (\pi^n)$$n \ge 0$，在$\{\eta\}$上的值为$K$。
:::

::: solution exr:fpr-separable
*可分推出约化。* 由@thm:sepn-primitive-element可知，对可分不可约的$f$有$K = k[x]/(f)$。因此$K \otimes_k \overline{k} = \overline{k}[x]/(f)$，且$f$是不同一次因式的乘积。由@thm:tnsm-fields可知该环是$\overline{k}^{[K : k]}$。

*约化推出可分。* 设$a \in K$的极小多项式为$f$，且该多项式不可分。则$f$有一个重根$\alpha \in \overline{k}$，因此$\overline{k}[x]/(f)$有非零的幂零元$f/(x - \alpha)$。该环是$k(a) \otimes_k \overline{k}$。它是$K \otimes_k \overline{k}$的子环，因为$\overline{k}$在$k$上是平坦的。所以$K \otimes_k \overline{k}$不是约化的。

*点。* 环$B = K \otimes_k \overline{k}$在$\overline{k}$上是有限维的。因此每个素理想都是极大理想，其剩余域是$\overline{k}$的有限扩张，故为$\overline{k}$。素理想对应于$\overline{k}$-同态$B \to \overline{k}$，由核决定。这些是$k$-同态$K \to \overline{k}$。它们的个数是$[K : k]_s$，由@def:sepn-separable-degree得出。

*例子。* 用$u = t^{1/p} \in \overline{k}$时，这个环是$\overline{k}[x]/(x^p - t) = \overline{k}[x]/((x - u)^p)$。它有一个点，重数为$p$。
:::

::: solution exr:fpr-rational-connected
*第1步：投影是开映射。* 设$K$是$k$的一个扩张域。该问题在$X$上是局部的，因此可设$X = \operatorname{Spec} A$。我们证明对每个$u \in A \otimes_k K$，$D(u)$的像都是开集。元素$u$属于$A \otimes_k K_0$，其中$K_0$是$k$的一个有限生成扩张域。集合$D(u)$在$X_K$中是$D(u)$在$X_{K_0}$中的原像，且$X_K \to X_{K_0}$由@prop:fpr-points可知是满射。因此两者在$X$中的像相同，可假设$K = K_0$。则$K$在某个$E = k(t_1, \dots, t_r)$上是有限的，且$X_K \to X$是复合映射$X_K \to X_E \to X$。只需两个映射都是开映射即可。

*域 $E$。* 设$u \in A \otimes_k E$。乘以$k[t_1, \dots, t_r]$中的一个单位后，有$u \in A[t_1, \dots, t_r]$。$D(u)$中位于$\mathfrak{p} \in X$上的点是$\kappa(\mathfrak{p}) \otimes_k E$中不包含$u$的像$\bar u$的素理想。这个环是整环，是$\kappa(\mathfrak{p})[t_1, \dots, t_r]$的分式环。因此存在这样的素理想当且仅当$\bar u \ne 0$，即$u$的某个系数不在$\mathfrak{p}$中。所以$D(u)$的像是集合$D(c)$的并集，其中$c$取遍$u$的系数。

*有限扩张.* 设 $B = A \otimes_k E$ 和 $u \in B \otimes_E K$。这个环是一个自由的 $B$-模，秩为 $n = [K : E]$。设 $T^n + c_1T^{n - 1} + \dots + c_n$，其中 $c_i \in B$，是乘以 $u$ 的特征多项式。设 $\mathfrak{q}$ 是 $B$ 的一个素理想。则 $D(u)$ 在 $\mathfrak{q}$ 上没有点，当且仅当 $\bar u$ 在 $\kappa(\mathfrak{q}) \otimes_E K$ 中的像为幂零元。这成立当且仅当所有 $c_i$ 在 $\kappa(\mathfrak{q})$ 中均为 $0$。一方面，域上幂零矩阵的特征多项式为 $T^n$。另一方面，利用凯利—哈密顿定理。因此，$D(u)$ 在 $\bigcup_i D(c_i)$ 中的像为幂零元。

*第2步：当$K$是代数的时，投影是闭映射。* 仍设$X = \operatorname{Spec} A$。环$A \otimes_k K$在$A$上是整的，因为它由元素$1 \otimes b$、$b \in K$生成。对于它的一个理想$J$，其在$A$中的原像为$I$，则环$(A \otimes_k K)/J$在$A/I$上是整的。由@thm:intx-lying-over可知，$V(J)$的像为$V(I)$。

*第3步：方案$X_{\overline{k}}$是连通的。* 它是非空的。设$X_{\overline{k}} = U \cup V$是由两个不相交的非空开集构成。两者都是闭集。因此它们在$X$中的像都是开集、闭集且非空。由于$X$是连通的，这两个像都是$X$。所以$U$和$V$都包含$x_0$上的一个点。但根据@prop:fpr-points，$x_0$上的点仅属于$\operatorname{Spec}(k \otimes_k \overline{k})$，且只有一个点。这产生了矛盾。

*第4步：其他所有情形。* 设$K$是$k$的一个扩张域。如同在@prop:fpr-geometric-test的证明中一样，存在一个包含$\overline{k}$和$K$的域$L$，且$X_L \to X_K$是满射的。连通空间的像仍是连通的。因此，只需$X_L = (X_{\overline{k}})_L$是连通的即可。设$Y = X_{\overline{k}}$，并设$Y_L = U \cup V$为两个不相交的开集。$Y_L$中位于$y \in Y$上的点就是$\operatorname{Spec}(\kappa(y) \otimes_{\overline{k}} L)$中的点。由@lem:fpr-domain可知该环是整环，因此这些点的集合是不可约的。故它位于$U$或$V$之中。所以$U$和$V$在$Y$中的像互不相交。它们在第1步中是开集（该步骤对每个域都成立），并且覆盖了$Y$。由于$Y$是连通的，其中一个像为空。因此$U$或$V$为空。此步骤未使用$x_0$。它表明，若一个方案$X$的$X_{\overline{k}}$是连通的，则该方案是几何连通的。
:::

::: solution exr:fpr-circle-line
1. 设$\mathbb{P}^1_{\mathbb{Q}}$有$\operatorname{Spec}\mathbb{Q}[t]$和$\operatorname{Spec}\mathbb{Q}[w]$两部分，且$w = t^{-1}$。第一部分中的点$P = (t^2 + 1)$的剩余域是$\mathbb{Q}(i)$。在第二部分中它是$(w^2 + 1)$。所以它是$\mathbb{P}^1_{\mathbb{Q}}$的闭点，且$U = \mathbb{P}^1_{\mathbb{Q}} \setminus \{P\}$有$D(1 + t^2)$和$D(1 + w^2)$两部分。函数对
   $$ \Big( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \Big) , \qquad \Big( \frac{w^2 - 1}{w^2 + 1}, \frac{2w}{w^2 + 1} \Big) $$
   满足方程$C$且符合$w = t^{-1}$。因此它们给出一个态射$\psi : U \to C$。

   开集$C_{1 + x}$和$C_{1 - x}$覆盖$C$，因为$(1 + x) + (1 - x) = 2$是可逆元。在第一个开集上，$1 + x = 2/(1 + t^2)$是可逆元。在第二个开集上，$1 + x = 2w^2/(1 + w^2)$可逆当且仅当$w \ne 0$。所以$\psi^{-1}(C_{1 + x}) = D(1 + t^2)$。限制$D(1 + t^2) \to C_{1 + x}$的逆是$t = y/(1 + x)$。事实上，在$C_{1 + x}$上有$1 + t^2 = ((1 + x)^2 + y^2)/(1 + x)^2 = 2/(1 + x)$，它是可逆元。于是$1 - t^2 = 2x/(1 + x)$，并且这两个公式反过来给出$x$和$y$。反方向，$y/(1 + x) = t$。由对称性$x \mapsto -x$，$t \mapsto w$，限制$D(1 + w^2) \to C_{1 - x}$是同构，逆为$w = y/(1 - x)$。所以$\psi$是同构。
2. 设$A$为$C$和$F = \mathbb{Q}(i)$构成的环。由$u = x + iy$和$x - iy = u^{-1}$可知$A \otimes_{\mathbb{Q}} F = F[u, u^{-1}]$。因此$C_F$是直线的开子概形$\mathbb{A}^1_F \setminus \{0\}$。

   $F[u, u^{-1}]$的可逆元是满足$c \in F^\times$和$n \in \mathbb{Z}$的$cu^n$。共轭$F$作用在$A \otimes_{\mathbb{Q}} F$上，它固定$A$的元素，并把它$u$映到$u^{-1}$。所以$A$的可逆元$cu^n$满足$cu^n = \bar c u^{-n}$，且$n = 0$，$c \in \mathbb{Q}$。因此$A^\times = \mathbb{Q}^\times$。$\mathbb{A}^1_{\mathbb{Q}}$的一个非空真开子概形是正次数多项式$F_1$所定的$D(F_1)$，它有可逆元$F_1 \notin \mathbb{Q}$。所以$C$不与它同构。若$C$作为概形同构于$\mathbb{A}^1_{\mathbb{Q}}$，则$A \cong \mathbb{Q}[t]$，且这是$\mathbb{Q}$-代数的同构。所以$F[u, u^{-1}] \cong F[t]$。这是错的，因为$F[t]$的可逆元是$F^\times$的元素。
:::

::: solution exr:fpr-thickenings
$\mathbb{A}^1_k$的闭子概形由$k[x]$的理想$I$给出。态射$g$恰好当$I$在每个$k[x]/(x^n)$中都映到$0$时分解通过它。因此$I \subseteq \bigcap_n (x^n) = 0$，且该闭子概形是$\mathbb{A}^1_k$。$T$的所有点都映到点$0$，而该点是闭点。因此$g(T)$的闭包是$\{0\}$。

方案$T$是无穷多个不相交的非空开集的并集，因此$g$不是准紧的。核在较小集合上不一致。对于$U = \mathbb{A}^1_k$，有$I_U = 0$。对于$U_x = D(x)$，原像为空，且$I_{U_x} = k[x, x^{-1}]$。失败的步骤是“$f'^ma' = 0$对某个$m$成立”：对于$f = x$和$a = 1$，$x$的任意次幂在$T$上都不$0$。
:::

::: solution exr:fpr-field-dimension
*纯粹超越域。* 设$M$和$N$是$K$和$L$关于$k$的超越基，分别有$m$和$n$个元素。设$K' = k(M)$和$L' = k(N)$。则$K \otimes_k L$由在$K'$和$L'$上代数的元素生成，因此它在$K' \otimes_k L'$上是整的。同态$K' \otimes_k L' \to K \otimes_k L$是单射，因为我们可以从$K'$到$K$，并从$L'$到$L$在域$k$上进行。由@cor:intx-dimension可知，这两个环具有相同的维数。设$K = k(M)$和$L = k(N)$。则$K \otimes_k L$是多项式环$k[M, N]$在分母$g h$、$0 \ne g \in k[M]$、$0 \ne h \in k[N]$下的分式环。

*上界。* 这个环是$L[M]$的分式环。如果$m$是有限的，则$\dim L[M] = m$（@thm:kpit-polynomial），而分式环的维数至多为这个数值。因此$\dim(K \otimes_k L) \le m$。同样地，它的维数至多为$n$。

*下界。* 设$r$是有限的，满足$r \le m$和$r \le n$。取互不相同的$s_1, \dots, s_r \in M$和$t_1, \dots, t_r \in N$。对$0 \le i \le r$，令$\mathfrak{p}_i = (s_1 - t_1, \dots, s_i - t_i) \subseteq k[M, N]$。商环模$\mathfrak{p}_i$是变量为$M$和$N \setminus \{t_1, \dots, t_i\}$的多项式环。所以$\mathfrak{p}_i$是素的。把$M$的元素送到不同的变量上，把$N$的元素也送到不同的变量上。因此$k[M]$和$k[N]$单射地映入这个商环，而该商环是整环，并且$\mathfrak{p}_i$不含非零元素的乘积$gh$。所以$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r$给出$K \otimes_k L$中的一条素理想链。包含是严格的，因为$s_{i + 1} - t_{i + 1} \notin \mathfrak{p}_i$。所以维数至少为$r$。

两个界给出$\min(m, n)$。对于$K = k(x)$和$L = k(y)$，维数是$1$。链$(0) \subset (x - y)$由平面和其对角线的生成点组成，二者都在$(\eta, \eta)$上。平面的维数是$2$，但它的闭点不落在这一对上。
:::

::: solution exr:fpr-frequencies
有$167$个这样的素数。测试`TestFrequencies`找出$25$个三点素数，$87$个具有一阶点且分别对应阶数为$1$和$2$的素数，以及$55$个具有一阶点且对应阶数为$3$的素数。频率约为$0.150$、$0.521$和$0.329$。在$S_3$中，有$1$个恒等变换，$3$个对换，以及$2$个长度为$3$的循环。比例分别为$1/6$、$1/2$和$1/3$。切博塔列夫定理指出，这些比例趋于上述分数。具有三点结构的前几个素数是$59$、$101$、$167$和$173$。
:::

::: solution exr:fpr-lean
函子`Spec`将环的推出变为方案的拉回。

```lean
import Mathlib.AlgebraicGeometry.Pullbacks

open CategoryTheory AlgebraicGeometry TensorProduct

universe u

example (R A B : Type u) [CommRing R] [CommRing A] [CommRing B]
    [Algebra R A] [Algebra R B] :
    IsPullback
      (Spec.map (CommRingCat.ofHom
        (Algebra.TensorProduct.includeLeftRingHom : A →+* A ⊗[R] B)))
      (Spec.map (CommRingCat.ofHom
        (Algebra.TensorProduct.includeRight : B →ₐ[R] A ⊗[R] B).toRingHom))
      (Spec.map (CommRingCat.ofHom (algebraMap R A)))
      (Spec.map (CommRingCat.ofHom (algebraMap R B))) :=
  isPullback_SpecMap_of_isPushout _ _ _ _ (CommRingCat.isPushout_tensorProduct R A B)
```
:::
