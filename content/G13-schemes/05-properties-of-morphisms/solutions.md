---
title: 答案与解法
---

## 自我检测

::: answer chk:mph-opening
1. 在第一种情形下，$(a, b)$上的纤维在$a \ne 0$时是一个点，在$a = 0$和$b \ne 0$时为空集，在原点处是一条直线。所以像又是$D(u) \cup V(u, v)$。在第二种情形下设$xy = a$和$xy^2 = b$，则$b = ay$。当$a \ne 0$时，得到$y = b/a$；$xy = a$要求$y \ne 0$，所以$b \ne 0$。当$a = 0$时，得到$b = 0$。像是$D(uv) \cup V(u, v)$。
2. $x$有$p$个取值，其中$(p + 1)/2$个是平方数，所以有$p(p + 1)/2$对。这个概形态射是满射：在每个点$P$上，纤维是$\operatorname{Spec}\kappa(P)[y]/(y^2 - b)$，而这个环不是$0$。
3. 我们有 $6x^2 - 2x = 2x(3x - 1)$。纤维始终包含点 $x = 0$。因此该态射是满射。在 $2$处，纤维是一整条直线；在 $3$处，纤维是一个点；在所有其他点处，纤维是两个点。
4. 不是。像是$\{(0), (2)\}$。正如正文所说，包含$(0)$的局部闭集是无限集。
:::

::: answer chk:mph-permanence
1. 若$f$与$g$都是单射，则$g \circ f$也是单射。取$S$的一个开覆盖：若$X$中的两个点具有相同的像$s$，则对每个包含$s$的$V_i$，它们都属于$f^{-1}(V_i)$。所以单射性可以在各个$V_i$上检验。$g \circ f$在$s$上的纤维是$f$在$g^{-1}(s)$的各点上的纤维之并。所以纤维有限这一性质被保持。
2. 它不是仿射的。$\operatorname{Spec}\mathbb{Z}$的原像是$\mathbb{P}^1_{\mathbb{Z}}$，由@prop:schm-projective-functions可知这个概形不是仿射的。它是拟紧致的，因为它的原像可以被两个仿射开集覆盖。
3. 概形$Y$是有限多个仿射开集$V_i$的并。所以$X$是仿射集$f^{-1}(V_i)$的有限并，而这些仿射集都是拟紧致的。
4. 不对。这条直线本身是一个仿射开集。它的原像是具有两个原点的直线，而这不是仿射的，由@ex:schm-two-origins可知。
:::

::: answer chk:mph-finite-type
1. $\mathbb{Z}[1/10]$由$1/10$生成，$\mathbb{Z}[\sqrt{2}]$由$\sqrt{2}$生成。环$\mathbb{Z}_{(5)}$不是有限型的，因为有限多个元素的分母中仅包含有限多个素数。环$\mathbb{F}_2(t)$是一个无限域，而作为环有限生成的域是有限的（@prop:nlst-z-residue）。因此它不是有限型的。
2. 它是一个开嵌入，因此是局部有限呈现的。它不是准紧致的，因此不是有限型的。
3. 设 $B = \mathbb{Z}[x]/(6x - 3)$。对于 $Z = \operatorname{Spec}\mathbb{Z}$，有 $B \otimes \mathbb{Q} = \mathbb{Q}$。将 $6$取逆后，代数变为 $\mathbb{Z}[1/6]$ 本身，带有 $e = 0$。因此 $W = D(6)$位于像中。点 $(2)$ 和 $(3)$ 剩下。对于 $Z = \{(2)\}$，环是 $\mathbb{F}_2[x]/(1) = 0$，所以该点不在像中。对于 $Z = \{(3)\}$，它是 $\mathbb{F}_3[x]$ 且带有 $e = 1$，所以该点在像中。像为 $D(2)$。
4. 不存在。设$C$是可构造的。若它包含一般点，则它包含一个非空开集$U$。那么它的补集是有限个闭点，且$C$是开集。若它不包含一般点，则其补集包含一般点，且$C$由同样的论证是闭集。
:::

::: answer chk:mph-finite
1. 第一个态射是拟有限的，每个纤维中至多有一个点。它不是有限的，因为它的像不是闭集。第二个是闭浸入。所以它是有限的，也是拟有限的。
2. 环$k[\varepsilon]$以$1, \varepsilon$为$k$上的基，并且只有一个素理想。因此该态射是有限且双射的。它不是同构，因为$k \to k[\varepsilon]$不是满射。
3. 对于$n \ge 1$而言是有限的：$1, t, \dots, t^{n - 1}$是$k[t]$关于$k[t^n]$的基。因此每个纤维至多有$n$个点。对于$n = 0$，该态射是常数且具有无限纤维，所以它不是有限的。
4. 是的，有限态射是有限型的，且@prop:mph-finite-type-permanence的第4部分适用。
:::

::: answer chk:mph-closed-points
1. 由$3 = N_1$、$9 = N_1 + 2N_2$和$27 = N_1 + 3N_3$可得$N_1 = 3$、$N_2 = 3$和$N_3 = 8$。
2. 该概形是一条不可约曲线，所以除一般点外所有点都是闭点。闭点的剩余域是$\mathbb{R}$的有限扩张，所以它等于$\mathbb{R}$或同构于$\mathbb{C}$。剩余域为$\mathbb{R}$的点会是$x^2 + y^2 = -1$的一个实解。所以所有闭点的剩余域都同构于$\mathbb{C}$。
3. 闭包是$V(2x - 1)$。它包含点$(3, x - 2)$，因为$2x - 1 = 2(x - 2) + 3$。
4. 理想$(px - 1)$的商环是$\mathbb{Z}_{(p)}[1/p] = \mathbb{Q}$，所以它是极大的。它在$\mathbb{Z}_{(p)}$中的原像是$(0)$。该命题处理的是域上或$\mathbb{Z}$上局部有限型的概形，而$\mathbb{Z}_{(p)}$既不是域，也不是$\mathbb{Z}$上的有限型。
:::

::: answer chk:mph-dimension
1. 维数是$2$。由@thm:kpit-polynomial得$\dim\mathbb{Z}[x, y] = 3$，且$(xy - 5)$是非零素理想。所以商环中的链至多有$2$步。链$(0) \subset (x - 1) \subset (x - 1, 2)$有$2$步，因为模$x - 1$的商是$\mathbb{Z}$。当$p \ne 5$时和一般点处的纤维都是$\operatorname{Spec}\kappa[x, x^{-1}]$。当$p = 5$时，纤维是两条直线的并。所有纤维的维数都是$1$。
2. 对于直线$x = y = 0$，链是：直线，平面$x = 0$，空间。由@prop:mph-dimension的第3部分可知，余维数是$3 - 1 = 2$。
3. 设$P$是坐标为$(a, b)$的点。若$P$不是原点，则在纤维上$z \ne 0$，$x = a/z$且$y = b/z$。所以纤维是一条去掉一个点的直线，维数为$1$。在原点上方，纤维是平面$z = 0$和直线$x = y = 0$的并，维数为$2$。点处的纤维维数至少为$2$，当且仅当该点位于平面$z = 0$上。
4. 设$y$是$Y$的一个分量的泛点，该分量的维数为$\dim Y$，并设$x \in X$是一个满足$f(x) = y$的点。那么$\kappa(y) \subseteq \kappa(x)$。所以$\dim Y = \operatorname{trdeg}_k\kappa(y) \le \operatorname{trdeg}_k\kappa(x) = \dim\overline{\{x\}} \le \dim X$。
:::

::: answer chk:mph-spreading
1. 导数$2x$和$x^2 - 5$模$p$有共同零点，当且仅当为$p = 2$和$p = 5$。这两个素数在表中对应于二重点。
2. 该方案是$\operatorname{Spec}\mathbb{Z}[1/3]$，其一般纤维是$\operatorname{Spec}\mathbb{Q}$。在$D(3)$上，该态射是同构。点$(3)$不在像中，因此$D(3)$是最大的这样的$V$。
3. 对所有除$2$和$3$以外的素数成立。此时$6$是单位，且在$\mathbb{F}_p$上的态射是$D(x)$到直线的包含。在$2$和$3$上，方程是$xy = 0$，而在$x = 0$上的纤维是一条直线。
4. 这是对的。方案$X$是有限个仿射开集$\operatorname{Spec} B_i$的并，且满足$B_i \otimes \mathbb{Q} = 0$。所以存在整数$m_i \ge 1$，它在$B_i$中为$0$。对于$m_i$的乘积$m$，每个$B_i$都是$\mathbb{Z}/m$-代数，所以$X \to \operatorname{Spec}\mathbb{Z}$通过$\operatorname{Spec}\mathbb{Z}/m$分解。由@prop:mph-finite-type-permanence的第3部分可知，到$\operatorname{Spec}\mathbb{Z}/m$的态射是有限型的。
:::

::: answer chk:mph-normal
1. 我们使用@prop:intx-quadratic。由于$-3 \equiv 1$模$4$，$\mathbb{Z}[\sqrt{-3}]$的整闭包包含$(1 + \sqrt{-3})/2$。因此第一个方案不是正规的。由于$-5 \equiv 3$模$4$，第二个方案是正规的。
2. 设$t = y/x^2$。则$t^2 = x$和$y = t^5$。该环为$k[t^2, t^5]$，其整闭包为$k[t]$，正规化为$t \mapsto (t^2, t^5)$。原点处的纤维为$\operatorname{Spec} k[t]/(t^2)$，是一个二重点。
3. 原点处的局部环具有 $xy = 0$ 与 $x \ne 0$ 和 $y \ne 0$，因此不是整环。该方案不可约，故没有函数域。一个自然的候选是两条直线 $x = 0$ 和 $y = 0$ 的不相交并集。
4. 它是$\operatorname{Spec}\mathbb{Z}[i]$。在$2$上方有一个点$(1 + i)$，在$3$上方有一个剩余域有$9$个元素的点，而在$5$上方有两个点$(2 + i)$和$(2 - i)$。
:::

::: answer chk:mph-computing
1. 格罗布纳基是$\{xu - 1\}$，其中$G' = \varnothing$，首项系数为$u$。第一组是$D(u)$。第二次调用对应的理想是$(xu - 1, u) = (1)$，返回空结果。像集为$D(u)$。
2. 基是$\{x - u,\ yu^2 - v\}$，首项系数为$1$和$u^2$。因此第一组是$D(u^2) = D(u)$。
3. 这个态射在$D(t - 1)$上由$t \mapsto (t^2 - 1, t^3 - t)$给出。在奇点之外，正规化是同构。在奇点上方有两个点$t = 1$和$t = -1$，只留下$-1$。所以这个态射是双射。我们可以取$\overline{X} = \mathbb{A}^1_k$，并令$g = \nu$。
4. 我们有$256 = N_1 + 2N_2 + 4N_4 = 4 + 12 + 4N_4$，所以$N_4 = 60$。
:::

## 习题

::: solution exr:mph-three-algebras
环$\mathbb{Q}$不是在$\mathbb{Z}$上有限生成的。因此第一个态射不是有限型的，从而也不是有限的和准有限的。

环$\mathbb{Z}[1/2]$由$1/2$生成。该态射是有限型的，且每个纤维中至多有一个点，因此它是准有限的。它的像$D(2)$不是闭集，所以它不是有限态射。

环$\mathbb{Z}[x]/(2x)$由$x$生成，因此第三个态射是有限型的。在$2$处的纤维是一条直线。所以该态射不是准有限的，也不是有限的。
:::

::: solution exr:mph-degree-two
它们是次数为$2$的首一不可约多项式。多项式$x^2 + bx + c$在其判别式$b^2 - 4c = b^2 - c$不是$\mathbb{F}_3$中的平方时不可约，也就是在其为$2$时不可约。这给出$x^2 + 1$、$x^2 + x + 2$和$x^2 + 2x + 2$。零点是$(-b \pm i)/2 = b \pm i$，因为在$\mathbb{F}_3$中$1/2 = -1$和$2 = -1$。所以配对为$\pm i$、$1 \pm i$和$2 \pm i$。这些是$\mathbb{F}_9$中位于$\mathbb{F}_3$之外的$6$个元素。
:::

::: solution exr:mph-image-localization
由@thm:lclz-prime-correspondence可知，像集是所有满足$\mathfrak{p} \cap T = \varnothing$的素数$\mathfrak{p}$的集合。在例子中，这些是$(0)$、$(2)$和$(5)$。$\operatorname{Spec}\mathbb{Z}$的局部闭子集若包含$(0)$，它就是非空开集，因此是无限的。所以像集不是可构造的。
:::

::: solution exr:mph-affine-source
1. 取@def:mph-affine中的$V = Y$。则$X = f^{-1}(Y)$是仿射的。
2. 如果包含是仿射的，则$U$也是仿射的（由第1部分可知）。如果$U$是仿射的，则包含是一个仿射方案间的态射，而这样的态射是仿射的。
3. 包含关系$U \to X$由第2部分可知是仿射的。仿射开集$V$的原像为$U \cap V$，因此它是仿射的。
:::

::: solution exr:mph-generic-open
设$U$为非空开集。若$\eta \notin U$，则闭集$X \setminus U$包含$\eta$的闭包，即$X$。所以$U = \varnothing$，矛盾。若$\eta \in f(X')$，则$f(X')$与每个非空开集相交，因此是稠密的。

逆命题不成立。令$k$为一个域，$X'$为所有$\operatorname{Spec}\kappa(x)$的不交并，其中$x$取遍$\mathbb{A}^1_k$的所有闭点。映射$X' \to \mathbb{A}^1_k$的像是所有闭点构成的集合。它是无限的，所以是稠密的，但它不包含泛点。
:::

::: solution exr:mph-closed-immersion-finite
1. 设$f : X \to Y$为闭浸入，$V = \operatorname{Spec} A$是$Y$的一个仿射开集。由@cor:fpr-closed-pieces知，对理想$I$有$f^{-1}(V) = \operatorname{Spec} A/I$。$A$-模$A/I$由$1$生成。
2. 这是闭浸入与有限态射的复合，而有限态射在复合下仍为有限。
3. 如果包含态射是有限的，那么由@prop:mph-finite-closed可知，它的像$U$是闭集。于是$Y$就是非空开集$U$和$Y \setminus U$的不交并。
:::

::: solution exr:mph-bijective
1. 环$k[t]$在$k[t^2, t^3]$上由$1$和$t$生成，因此该态射是有限的。它是尖点的正规化。由于$t = y/x$，它在$D(x)$上是同构。位于$D(x)$之外的点满足$x = 0$，于是$y^2 = 0$，所以它就是原点。原点处的纤维是$\operatorname{Spec} k[t]/(t^2, t^3)$，只有一个点。因此该态射是双射。但它不是同构，因为$t \notin k[t^2, t^3]$。
2. 以$1, t, \dots, t^{p - 1}$为$k[t]$在$k[t^p]$上的基。设$P$是目标空间中的点，其剩余域为$\kappa$，坐标为$a \in \kappa$。纤维是$\operatorname{Spec}\kappa[t]/(t^p - a)$。在扩域中，若元素$b$满足$b^p = a$，则有$t^p - a = (t - b)^p$。因此$t^p - a$在$\kappa$上的所有不可约因式都以$b$为零点。它们都等于$b$的最小多项式，所以纤维只有一个点。该态射不是同构，因为$t \notin k[t^p]$。
:::

::: solution exr:mph-quasi-compact-base-change
1. 用仿射开集$T_i$覆盖$S'$，使得$T_i$的像落在$S$的一个仿射开集$V_i$中。由@thm:mph-affine-local的第1部分，只需每个$T_i$在$X_{S'}$中的原像都是拟紧的。这个原像是$f^{-1}(V_i) \times_{V_i} T_i$（@lem:fpr-open）。集合$f^{-1}(V_i)$是拟紧的，所以它是有限多个仿射开集$U_1, \dots, U_n$之并。于是该原像是开集$U_j \times_{V_i} T_i$之并。由@lem:fpr-affine，这些开集是仿射的，因此它们的有限并是拟紧的。
2. *基变换。* 如第1部分，由@thm:mph-affine-local，我们可以假设$S = \operatorname{Spec} A$和$S' = \operatorname{Spec} A'$。设$X$是拟分离的，有仿射开覆盖$U_i$。集合$U_i' = U_i \times_S S'$是$X_{S'}$的仿射开覆盖。交集$U_i' \cap U_j' = (U_i \cap U_j) \times_S S'$是拟紧的，因为$U_i \cap U_j$是有限个仿射集的并。$X_{S'}$的任意两个拟紧开集都包含在有限个$U_i'$的并中。由@lem:schm-qs-test，这个有限并是拟分离的。所以它们的交集是拟紧的。

   *复合。* 令$f : X \to Y$与$g : Y \to S$都是拟分离的，并令$S$的一个仿射开集$V$。令$U$与$U'$是$X$的仿射开集，其像包含在$V$中。我们可以把$U$与$U'$写成更小的仿射开集的有限并。所以我们可以假设$f(U) \subseteq W$与$f(U') \subseteq W'$，其中$W$与$W'$是$g^{-1}(V)$的仿射开集。由于$g^{-1}(V)$是拟分离的，$W \cap W'$是有限多个仿射开集$N_c$之并。态射$U \to W$是仿射的，所以$U \cap f^{-1}(N_c)$是仿射的，$U' \cap f^{-1}(N_c)$也是仿射的。二者都位于拟分离概形$f^{-1}(N_c)$中，所以它们的交是拟紧的。集合$U \cap U'$是这些交的有限并。
:::

::: solution exr:mph-pairwise-products
设$P$是目标空间中的点，它在$\kappa = \kappa(P)$中的坐标为$a, b, c$。我们要求$xy = a$、$xz = b$、$yz = c$在$\kappa$的扩域中的解。

- 若$abc \ne 0$，在扩域中取$x$为$x^2 = ab/c$的零点，令$y = a/x$，$z = b/x$。则$yz = ab/x^2 = c$。所以$P$在像中。
- 如果恰好一个坐标是$0$，例如$c = 0$，那么$xy \ne 0$和$xz \ne 0$。所以$yz \ne 0$，矛盾。$P$不在像集中。
- 如果至少有两个坐标是 $0$，例如 $b = c = 0$，则取 $(x, y, z) = (a, 1, 0)$。所以 $P$在像中，其他情况类似。

像是目标坐标$u, v, w$下的$D(uvw) \cup V(u, v) \cup V(u, w) \cup V(v, w)$：即三个坐标平面之外的部分，并上三条坐标轴。

它不是局部闭集。它稠密，因此这种形式的局部闭集必为开集，如@ex:mph-opening所示。但平面$V(w)$的一般点不在像集中，其闭包包含原点，而原点在像集中。所以补集不是闭集。
:::

::: solution exr:mph-integral-not-finite-type
1. 扩张$L/\mathbb{Q}$是代数的，因此$L$在$\mathbb{Q}$上是整的。如果$L$是有限生成的$\mathbb{Q}$-代数，那么由@thm:nlst-zariski可知$[L : \mathbb{Q}]$是有限的。但$L$包含无穷多个不同的二次域$\mathbb{Q}(\sqrt{p})$，而有限可分扩张只有有限多个中间域。
2. 记$t_n = x^{1/2^n}$。 $R$的每个元素都属于某个$k[t_n]$，且$t_n$是首一多项式$T^{2^n} - x$的零点。所以$R$在$k[x]$上是整的。纤维是$F = R/xR$的谱。$\mathfrak{m}$是由所有$t_n$的类生成理想，其商为$k$，且每个$t_n$在$F$中都是幂零的。所以$\mathfrak{m}$是唯一的素理想，纤维是一个点。

   假设$\mathfrak{m}$是有限生成的。由于$t_n = t_{n + 1}^2$，存在一个$n$满足$\mathfrak{m} = (t_n)$。则$t_{n + 1} = t_nr + xs$在$R$中成立，且当$N$充分大时，所有项都属于$k[t_N]$。在那里$t_n$和$x$是$t_N$的幂，指数大于$t_{n + 1}$。所以右边不出现单项式$t_{n + 1}$，矛盾。
:::

::: solution exr:mph-normal-double-cover
1. 若$g$是$k(x)$中的平方，则其根在$k[x]$上是整的。因此该根位于$k[x]$中，而已被我们排除。故$y^2 - g$在$k(x)$上不可约，且$F = k(x)[y]/(y^2 - g)$是一个以$1, y$为基的域。环$A$以$1, y$为$k[x]$上的基，因此是$F$的子环。它的分式域是$F$。
2. 设$q^2$整除$g$，且$q$不是常数。元素$y/q$满足$(y/q)^2 = g/q^2 \in k[x]$，因此在$A$上是整的。它不在$A$中，因为它的坐标$1/q$不在$k[x]$中。

   现在假设不存在这样的$q$。设$w = u + vy$，其中$u, v \in k(x)$，在$A$上是整的，从而在$k[x]$上也是整的。那么由自同构$y \mapsto -y$可知，$w' = u - vy$在$k[x]$上也是整的。所以$w + w' = 2u$和$ww' = u^2 - v^2g$是$k(x)$中对$k[x]$为整的元素。它们属于$k[x]$。由于$2 \ne 0$，我们有$u \in k[x]$和$v^2g \in k[x]$。若不可约多项式$q$整除$v$的分母，则$q^2$整除$g$。所以$v \in k[x]$和$w \in A$。
3. 对于$g = x^3$，平方$x^2$整除$g$，所以由@prop:mph-normal-affine可知尖点不是正规的。唯一分解整环是整闭的（@prop:intx-ufd-normal），所以该环不是唯一分解整环。对于圆$g = 1 - x^2 = (1 - x)(1 + x)$，它有两个不相伴的因子，因为$2 \ne 0$。所以圆是正规的。
:::

::: solution exr:mph-count-images
1. $p = 2, 3, 5, 7, 11, 13$的配对数量是$3, 6, 18, 38, 102, 146$。
2. 我们有$v = x(u + 1)$。把该算法用于$(u - xy, v - x^2y - x)$，在$\mathbb{Q}$上得到若干集合，它们的并
   $$ D(v(u + 1)) \cup V(u, v) \cup V(u + 1, v) . $$
   手工计算：对于$u + 1 \ne 0$我们有$x = v/(u + 1)$。若$v \ne 0$，则$y = u/x$，且有一个解。若$v = 0$，则$x = 0$，因此$u = 0$，且$y$是自由变量。对于$u = -1$我们得到$v = 0$，解是满足$xy = -1$的数对。在每种有解的情况下，都存在一个坐标在$\mathbb{F}_p$中的解。这在每个$\mathbb{F}_p$上成立，因此模$p$下的分量还原对所有$p$都正确，这些数对是像的$\mathbb{F}_p$-点。它们的个数是$(p - 1)^2 + 2 = p^2 - 2p + 3$。
3. 像点集又是由$D(u) \cup V(u, v)$给出的，在$\mathbb{F}_p$上有$p^2 - p + 1$个点。当$p$为奇数时，你的程序找到$p(p - 1)/2 + 1$对，即当$p = 3, 5, 7, 11, 13$时得$4, 11, 22, 56, 79$。若$u$不是$\mathbb{F}_p$中的平方，则$(u, v)$上的纤维是一个点，其剩余域为$\mathbb{F}_{p^2}$。它在$\mathbb{F}_p$中没有点。这正是@pit:mph-rational-image。
:::

::: solution exr:mph-lean
在Mathlib中，有限态射按定义是仿射的。反过来，仿射开集$U$上的环同态是整的且是有限型的，所以它是有限的。Mathlib中有同样的陈述，名为`IsFinite.iff_isIntegralHom_and_locallyOfFiniteType`。

```lean
import Mathlib.AlgebraicGeometry.Morphisms.Finite

open AlgebraicGeometry CategoryTheory

theorem isFinite_iff_isIntegralHom {X Y : Scheme} (f : X ⟶ Y) :
    IsFinite f ↔ IsIntegralHom f ∧ LocallyOfFiniteType f := by
  constructor
  · exact fun _ ↦ ⟨inferInstance, inferInstance⟩
  · intro ⟨_, _⟩
    refine ⟨fun U hU ↦ RingHom.finite_iff_isIntegral_and_finiteType.mpr
      ⟨f.isIntegral_app U hU, ?_⟩⟩
    simpa [Scheme.Hom.app_eq_appLE] using f.finiteType_appLE hU (hU.preimage f) le_rfl
```
:::

::: hint exr:mph-normal-not-geometric
对于第2部分，设$u + vx$在$k[y]$上是整的，其中$u, v \in k(y)$。考虑范数$u^2 - v^2(y^3 + a)$。若$v$有分母，则存在不可约多项式$q$，使得$y^3 + a$模$q^2$是平方。求导。
:::

::: solution exr:mph-normal-not-geometric
1. *在$k$上。* 设$g = x^p - a$。在$K$上它是$(x - \alpha)^p$。若$g$在$k$上有一个次数为$i$、满足$0 < i < p$的首一因子，则它必为$(x - \alpha)^i$。它的$x^{i - 1}$项系数是$-i\alpha$，故$\alpha \in k$，矛盾。因此$g$不可约。由@exr:mph-normal-double-cover可知，概形$X$是正规的。

   *在$K$上。* 这个环是$K[x, y]/(y^2 - (x - \alpha)^p)$。由于$p$是奇数，$(x - \alpha)^p$不是平方。因此这个环是整环，且$X_K$是整的。由于$p \ge 3$，平方$(x - \alpha)^2$整除$(x - \alpha)^p$，所以$X_K$不是正规的。
2. *在$k$上。* 多项式$h = y^3 + a$的次数为奇数，因此它在$k(y)$中不是平方。与@exr:mph-normal-double-cover的证明一样，$A = k[x, y]/(x^2 - h)$是一个整环，以$1, x$为$k[y]$上的基，这也是其分式域在$k(y)$上的基。设$w = u + vx$，其中$u, v \in k(y)$，在$k[y]$上是整的。由于$2 = 0$，$w^2 = u^2 + v^2h$是$k(y)$中对$k[y]$为整的元素，所以它属于$k[y]$。写$u = u_1/d$和$v = v_1/d$，其中$u_1, v_1, d \in k[y]$无公因式。假设不可约多项式$q$整除$d$。则$q^2$整除$u_1^2 + v_1^2h$。若$q$整除$v_1$，则它也整除$u_1$，矛盾。因此$v_1$模$q^2$有逆元，且$h = s^2 + q^2r$，其中$r, s \in k[y]$。在特征$2$下，平方的导数是$0$。所以该方程的导数为$3y^2 = y^2 = q^2r'$，我们可以取$q = y$。当$y = 0$时，方程$h = s^2 + y^2r$给出$a = s(0)^2$。这是矛盾，因为$a$在$k$中不是平方。所以$d$是常数，从而$w \in A$。

   *在$K$上。* 方程是$(x + \alpha)^2 = y^3$，是一个尖点。由@ex:mph-cusp-node知它是整的，但不是正规的。
:::

::: solution exr:mph-specialization
1. 集合$C$是有限个非空集合$U_i \cap Z_i$的并，其中$U_i$开，$Z_i$闭。空间$Z_i$有有限多个不可约分支，因此可以假设每个$Z_i$都是不可约的。设$z_i$为其一般点。$Z_i$的非空开子集$U_i \cap Z_i$包含$z_i$。所以$z_i \in C$且$Z_i = \overline{\{z_i\}} \subseteq C$。因此$C$是有限个闭集$Z_i$的并。
2. 闭集包含其每个点的闭包。反过来，由@thm:mph-chevalley知$f(X)$是可构造的。用第1部分。
3. 取所有闭点的集合。该集合包含其每个点的闭包$\{x\}$$x$。多项式环$k[t]$有无穷多个首一不可约多项式，依据欧几里得论证。因此该集合是无限的，其闭包是整条直线。一般点缺失。
:::

::: solution exr:mph-dimension-closed-point
1. 由@thm:kpit-polynomial得$\dim\mathbb{Z}_{(p)}[x] = \dim\mathbb{Z}_{(p)} + 1 = 2$。模$(px - 1)$的商环是$\mathbb{Z}_{(p)}[1/p] = \mathbb{Q}$，这是一个域。所以$x_0$是闭的。由@prop:kpit-principal-prime，素理想$(px - 1)$的高度为$1$，这就是该局部环的维数。
2. 取$x_1 = (p, x)$，商为$\mathbb{F}_p$。链$(0) \subset (p) \subset (p, x)$有两步。
3. 两种情况下都有$\dim Z = 0$，且由@prop:mph-dimension-local知$\operatorname{codim}(Z, X)$等于$1$和$2$。概形$X$不可约，但它不是域上的有限型。
:::

::: solution exr:mph-finitely-many-points
1. 设$q = p^n$，并设$x$是$\kappa(x)$中一个闭点，有$q$个元素。则在$\kappa(x)$中$p = 0$。所以$x$位于纤维$X_p$中，这是$\mathbb{F}_p$上的有限型概形，且它是其中次数为$n$的闭点。由@prop:mph-count知这样的点只有有限多个。
2. 由@prop:mph-count的证明，每个这样的点属于$X_p(\mathbb{F}_q)$中$n$个元素，且不同点对应不同的元素。$X_p(\mathbb{F}_q)$的元素是$\mathbb{F}_q^m$中的向量。所以点的个数乘以$n$不超过$q^m$。
3. 对于$q = p$，这个数是$p$。所以当$q = 2, 3, 5, 7$时它是$2, 3, 5, 7$。对于$q = 4, 8$，它是$\mathbb{F}_2$上$N_2 = 1$和$N_3 = 2$的数目。对于$q = 9$，它是$\mathbb{F}_3$上$N_2 = 3$的数目。
:::

::: solution exr:mph-ax
1. *仿射情形。* 设$X = \operatorname{Spec} k[x_1, \dots, x_n]/(g_1, \dots, g_r)$，且设$f$由$x_i \mapsto P_i$给出。存在多项式$c_{lm}$满足$g_l(P_1, \dots, P_n) = \sum_m c_{lm}g_m$。设$A$是由$g_l$、$P_i$和$c_{lm}$的所有系数生成的环。则$X_0 = \operatorname{Spec} A[x_1, \dots, x_n]/(g_1, \dots, g_r)$和$x_i \mapsto P_i$具有所需性质。

   *一般情形。* 概形$X$由有限多个仿射概形粘合而成。每个交集都是有限个集合的并，这些集合在两部分中都是基本开集，并且$f$在有限多个基本开集上给出，这些基本开集映射到仿射部分。因此$X$和$f$由$k$上的有限多个多项式以及它们之间的有限多个恒等式描述。这些恒等式说明粘合映射互为逆，并满足余循环条件。它们还说明某些函数生成单位理想，且$f$的各部分一致。取由所有这些多项式和这些恒等式的所有系数生成的环$A$。在$A$上，同样的数据给出$X_0$和$f_0$。格罗滕迪克在[@grothendieck1966]第8节中一般地做了这件事。
2. 令$k$为$\mathbb{F}_p$的一个代数闭包。环$A$由$\mathbb{F}_p$上有限多个代数元生成，所以它是有限域$\mathbb{F}_q$。若$X_0$的$k$值点位于某个仿射开集中，而该开集只有有限多个坐标。所以$X(k)$是有限集$E_n = X_0(\mathbb{F}_{q^{n!}})$之并，且$E_n \subseteq E_{n + 1}$。映射$f$把$E_n$送到$E_n$，并且它在闭点集$X(k)$上是单射。有限集到自身的单射是满射。所以$X$的所有闭点都落在$f(X)$中。

   $f(X)$的补集是可构造的（@thm:mph-chevalley）。如果它非空，则包含一个非空的局部闭集，并由@prop:mph-closed-points可知它包含一个闭点。这导致矛盾。
3. 这里所有概形在 $A$ 上都是有限型的。根据希尔伯特基定理，底概形是诺特概形。由 @thm:mph-chevalley，对角态射的像在 $E$ 中是可构造集，它的补集 $C$ 也是。设 $\eta$ 是 $\operatorname{Spec} A$ 的泛点。假设 $C$ 有一点 $c$ 位于 $\eta$ 上方。把 $E$ 的基底换成 $k$，得到的 $E_k$ 就是 $X \times_{f, X, f} X$。根据 @prop:fpr-points，$E_k \to E_\eta$ 是满射。因此，$C$ 在 $E_k$ 中的原像 $C_k$ 是非空可构造集。与第 2 问一样，它包含 $E_k$ 的一个闭点。这个闭点对应于 $X$ 的一对闭点 $(x, x')$，满足 $f(x) = f(x')$。因为 $f$ 是单射，所以 $x = x'$。于是这对点落在 $X$ 的对角态射的像中。它在 $E$ 中的像也就落在 $X_0$ 的对角态射的像中，这与 $C$ 的选取矛盾。
4. 令$D = X_0 \setminus f_0(X_0)$，它是一个可构造集。由于$f$是$f_0$的基变换，且不是满射的，所以态射$f_0$在$\eta$上不是满射的（@exr:fpr-surjective）。因此$D$有一个在$\eta$上的点。$C$与$D$在$\operatorname{Spec} A$中的像都是可构造的。第一个不包含$\eta$，而第二个包含它。如同@cor:mph-generic-image的证明中那样，存在$\operatorname{Spec} A$的一个非空开集$V$，使得$C$在其上是空的，而$D$在该开集的每个纤维中都有一个点。由@prop:mph-closed-points，$V$包含$\operatorname{Spec} A$的一个闭点$s$，并且$\kappa(s)$是有限域。令$\overline{\kappa}$为它的一个代数闭包，并令$\bar f : \overline{X} \to \overline{X}$为$f_0$到$\overline{\kappa}$的基变换。

   态射$\bar f$在闭点上是单射的。设$\bar f(x) = \bar f(x')$。对$(x, x')$而言，它是态射$\operatorname{Spec}\overline{\kappa} \to E$，其点覆盖$s$。因此它是点$z \in X_0$在对角线下的像$e$。两个投影$E \to X_0$与对角线的复合都是恒等映射。所以两个同态$\kappa(z) \to \kappa(e)$都是同态$\kappa(e) \to \kappa(z)$的逆，因而相等。这意味着$x = x'$。第二部分仅使用了该映射在闭点上是单射这一条件，因此$\bar f$是满射的。但$D$有一个点覆盖$s$，这是$X_0$的纤维中不在$f_0$像中的点。$\overline{X}$中该点的像不在$\bar f$的像中。这导致矛盾。

逆命题不成立。直线上的态射$t \mapsto t^2 - t$是满射，并将$0$和$1$映射到$0$。
:::
