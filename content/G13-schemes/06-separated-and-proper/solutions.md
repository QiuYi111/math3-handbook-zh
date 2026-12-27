---
title: 答案与解法
---

## 自我检测

::: answer chk:vlc-opening
1. 第一个的极限是$1$。第二个是$1 + 1/t$，它不在$k[t]_{(t)}$中，所以没有极限。第三个是$1/(1 + t)$，极限为$1$。
2. 在平面中，第一次运动的极限是$(0, 0)$，这个点不在$X$中。所以在$X$中没有极限。第二次的极限是$(0, 1)$，它在$X$中。
3. 这是射影直线。运动$t$在第一个片上的极限是$0$。在第二个片上它是$u = 1/t$，在那里没有极限。对于有两个原点的直线，该运动在两个片上的坐标都是$t$。
4. 对所有$p$，除了$2$和$3$。模$5$，有$7/12 = 2/2 = 1$。
:::

::: answer chk:vlc-separated
1. 对于$\operatorname{Spec} A \to \operatorname{Spec} R$，对角线由$A \otimes_R A \to A$，$a \otimes a' \mapsto aa'$给出。这是满射，所以对角线是闭浸入。
2. 闭包包含所有原点对$(o_i, o_j)$。一共有$9$个，其中$3$个位于对角线上。所以缺少$6$个点。
3. 是的。对角线的像是闭的，由@prop:vlc-diagonal可知这就足够了。
4. 恒等态射的对角线是同构$S \to S \times_S S$。所以恒等态射是分离的。由@ex:vlc-two-gluings可知，第二个态射不是分离的。
:::

::: answer chk:vlc-consequences
1. 是的，对于$n \ge 1$。由归纳法，它是仿射开集$U_1 \cap \dots \cap U_{n - 1}$和$U_n$的交，而@prop:vlc-affine-intersection适用。
2. 图的理想是$(y - x^2)$。直线的子概形$E$的理想是$(x^2 - x)$。它由点$0$和$1$组成。
3. 概形$\operatorname{Spec}\mathbb{Z}$是整的，它在一般点处的剩余域是$\mathbb{Q}$。所以这是@prop:vlc-agree的第 2 部分。
4. 它用到了$E$是闭的这一点。在非分离的概形中，两个态射相等的点集可以稠密且不等于$T$，如@ex:vlc-agree-fails所示。
:::

::: answer chk:vlc-specialization
1. 对所有$\mathfrak{p}$的配对$(\mathfrak{p}, \mathfrak{p})$，以及对所有素数$p$的配对$((0), (p))$。
2. 像为$\{(0), (3)\}$。点$(5)$是$(0)$的特化，但不在像中。所以它不是稳定的，也不是闭的。
3. 像为$\{(0)\}$，它的闭包是$\operatorname{Spec}\mathbb{Z}$。每个点都是$(0)$的特化，正如定理所述。
4. 环$R$包含$k[t]_{(t)}$并支配它。如果$R$还包含另一个元素，那么因为$k(t)$的每个非零元素都是$t$的幂乘以一个单位，它就会对某个$m \ge 1$包含$t^{-m}$。但$t$在$R$的极大理想中。所以$R = k[t]_{(t)}$。
:::

::: answer chk:vlc-valuative-separated
1. 设$X = \operatorname{Spec} B$。提升是一个同态$B \to R$，它与$R \to K$的复合是已知的。映射$R \to K$是单射，所以至多有一个提升。
2. 在$z$处的局部环是一个局部整环，它有合适的分式域，但它不一定是赋值环。假设只涉及赋值环。所以我们需要一个更大的环，它支配这个局部环。
3. 来自$U \to S$带两个提升的图，给出$X \to S$带两个提升的图。两者不同，因为$U \to X$是开浸入，所以是单态射。
4. 在乘积$\operatorname{Spec} A \times_k \operatorname{Spec} A$中，$X$的对角线由点$(n, n)$组成。它的闭包是整个对角线再加上一个新点$(\infty, \infty)$。
:::

::: answer chk:vlc-proper
1. 第一个是有限态射，所以是 proper（恰当）的。第二个的像是$D(2)$，它不是闭的。所以它不是 proper（恰当）的。
2. 具有两个原点的直线$X$是两个$\mathbb{A}^1_k$的并集，因此它关于$\mathbb{A}^1_k$是有限型的。基变换到$T$后，它是$T$的两个副本$T_1$和$T_2$的并集。闭集$Z$有闭部分$Z \cap T_i$，其像为$T$中两个闭集的并集。该态射不是分离的。
3. 若$X = \operatorname{Spec} A$，则由@exr:vlc-proper-affine可知，$A$关于$k$是有限的。因此$X$是有限且离散的。它连通，所以只有一个点。
4. 我们利用$X$是拟紧的，来取有限仿射覆盖。第一部分只用到$X$是普遍闭的。
:::

::: answer chk:vlc-valuative-proper
1. 取$a = \mathrm{id}$和$b = \mathrm{id}$。提升将是一个同态$K \to R$，它与$R \to K$的复合是$K$的恒等映射。因此$R = K$，但并非如此。
2. 选取互不相同的元素$a_n \in k$，在编号为$n$的$\mathbb{A}^1_k$的副本中取点$a_n$。这些点构成的集合是闭集。它的像是一个无限闭点集，但这个像不是闭集。
3. 这些值是$-1$、$0$和$-2$。所以我们乘以$9$，得到$(3 : 18 : 5)$，其极限为$(0 : 0 : 1)$。
4. 在断言$O = R$处。对局部整环$R$，元素$e \in O \setminus R$的逆元不一定在$\mathfrak{m}_R$中。
:::

::: answer chk:vlc-curves
1. 我们有$(t^2 : t^3 : t) = (t : t^2 : 1)$。在$t = 0$处，这给出$(0 : 0 : 1)$。取$s = 1/t$，它变为$(s : 1 : s^2)$，因此$\infty$映到$(0 : 1 : 0)$。
2. 函数域中的元素$f$是非空开集$U$上的截面，因此是态射$U \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$。它由@thm:vlc-extend延拓。取值为$\infty$的常值态射不来自函数。对其他任何态射，其$\mathbb{A}^1_k$的原像非空，因此它来自函数。
3. 这里$h$是$\operatorname{Spec} k[t]_{(t)}$的恒等映射。设在$0$的邻域$V \supseteq D(g)$上有态射$V \to X$，满足$g(0) \ne 0$，则每个满足$q(0) \ne 0$的多项式$q$在$k[t]_g$中成为单位。但只有$g$的素因子在那里成为单位，而不可约多项式有无限多个。环$k[t]_{(t)}$不是$k$上的有限型。
4. 不是。集合$X(\mathbb{Z})$是空集，而$X(\mathbb{Q})$只有一个点$1/2$。该概型是$\operatorname{Spec}\mathbb{Z}[1/2]$，且它关于$\mathbb{Z}$不是proper的（真闭）。
:::

::: answer chk:vlc-computing
1. 在$t = 0$处，最小指数是$1$，极限是$(1 : 3 : 0)$。在$t = \infty$处，最大指数起作用。它是$4$，极限是$(0 : 0 : 1)$。
2. 在$2$处的值是$-1$、$0$和$-2$，因此约化为$(0 : 0 : 1)$。在$3$处的值是$0$、$-1$和$0$，因此约化为$(0 : 1 : 0)$。公共向量是$(6 : 4 : 3)$，其约化相同。
3. 设$M(t)$为对角矩阵，对角元为$t$和$1$，并设$f = (1, t)$。$f$的极限是$(1 : 0)$，且$M(0)$将$(1, 0)$映为零向量。这不是一个点。$M(t)f = (t, t)$的极限是$(1 : 1)$。
4. 设$\lambda(2, 1 + \sqrt{-5})$是幺模的，且$\lambda \in K^\times$。则对理想$I = (2, 1 + \sqrt{-5})$有$\lambda I = A$，因此$I = \lambda^{-1}A$是主理想。生成元的范数整除$4$和$6$，所以范数为$1$或$2$。方程$a^2 + 5b^2 = 2$无解。范数$1$将给出$I = A$。但$A/I = \mathbb{F}_2$，所以$I \ne A$。
:::

## 练习题

::: solution exr:vlc-limits
在$t = 0$处，第一个点的极限是$(0 : 0 : 1)$。第二个点乘以$t^2$后为$(t : 1 : t^2)$，因此它的极限是$(0 : 1 : 0)$。在$t = \infty$处，第一个点是$(1 : 1/t : 1/t^2)$，极限为$(1 : 0 : 0)$；第二个点的极限是$(0 : 0 : 1)$。
:::

::: solution exr:vlc-reduction
这些项是没有公因子的整数。因此我们约化：$(0 : 0 : 1)$模$2$，$(0 : 1 : 0)$模$3$，$(1 : 0 : 0)$模$5$。第二部分对每个项解同余式。向量$(3, 1, 4)$模$2$等于$(1, 1, 0)$，模$3$等于$(0, 1, 1)$。
:::

::: solution exr:vlc-diagonal-line
1. 对角线由$k[x, y] \to k[x]$给出，其中$x, y \mapsto x$。核是$(x - y)$：模$x - y$，每个多项式都是关于$x$的多项式。
2. 由@prop:fpr-points知，这些点是$\operatorname{Spec}(\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}) = \operatorname{Spec}(\mathbb{C} \times \mathbb{C})$的点。共有两个，即$(x^2 + 1, y - x)$和$(x^2 + 1, y + x)$。只有第一个包含$x - y$。因此，一对点$(P, P)$不一定位于对角线上。
:::

::: solution exr:vlc-closed-immersion
闭浸入$f$是仿射的，因此由@prop:vlc-examples和@prop:vlc-separated-rules可知它是分离的。在仿射部分上它是$\operatorname{Spec} A/I \to \operatorname{Spec} A$，因此是有限型的。它是闭的，因为它是到闭集上的同胚。每个基变换都是闭浸入（@prop:fpr-immersions），所以它也是闭的。

开浸入$U \to X$是proper的（真闭的）当且仅当$U$在$X$中是闭的。若它是proper的，则其像是闭的。若$U$既开又闭，则$U \to X$也是闭浸入。
:::

::: solution exr:vlc-composition
$X$关于$Z$的对角线是如下复合：
$$ X \xrightarrow{\ \Delta_{X/Y}\ } X \times_Y X \xrightarrow{\ i\ } X \times_Z X . $$
在取值为$T$的点上，集合$(X \times_Y X)(T)$由$(X \times_Z X)(T)$中满足$f(a) = f(a')$的对$(a, a')$组成。因此$i$是$\Delta_{Y/Z} : Y \to Y \times_Z Y$沿$X \times_Z X \to Y \times_Z Y$的基变换。它是闭浸入，因为$g$是分离的。第一个态射是闭浸入，因为$f$是分离的。闭浸入在复合下保持不变（@prop:fpr-immersions）。
:::

::: solution exr:vlc-two-planes
1. 交集是不含原点的平面。它的函数是$k[x, y]$，如同平面一样。如果它是仿射的，那么它嵌入平面的映射将是同构，但原点缺失了。在$k$上的分离方案中，两个仿射开集的交集是仿射的（@prop:vlc-affine-intersection）。所以$X$不是分离的。
2. 设$R = k[t]_{(t)}$，并设$a$为$U_1 \cap U_2$中取值为$k(t)$的点$(t, t)$。它有一个提升到$U_1$，有一个提升到$U_2$。它们把闭点映到不同的原点。
3. 是的。概型$X$是诺特的，因此从$X$出发的每个态射都是拟分离的。
:::

::: solution exr:vlc-open-point
设$\pi$为一致化元。则$K = R[1/\pi]$由一个元素生成。纤维有一个点或无点，因此该态射是拟有限的。像是泛点，其闭包是$\operatorname{Spec} R$。所以该态射不是闭的。

对一般的$R$，答案是否定的。设$K$在$R$上由有限多个元素生成。它们有公共分母$g \in R$，所以$K = R_g$。那么$R$的每个非零素理想都包含$g$。因此只需找到一个赋值环，其中非零素理想的交为$(0)$。

设$K = k(x_1, x_2, x_3, \dots)$中有无穷多个变量。单项式的指数是只有有限个非零项的整数序列。比较两个这样的序列时，看它们最后一个不同的位置。对多项式$f \ne 0$，令$v(f)$为$f$中出现的最小指数，并令$v(f/g) = v(f) - v(g)$。这是赋值，如@ex:dede-lex中所示，因为$f$与$g$的最小项之积是$fg$的最小项。设$R$为其赋值环。

设$\mathfrak{p}_n$由$0$及所有满足$v(f) > m\,v(x_n)$的$f$组成，其中对每个整数$m$。这是$R$的素理想，且包含$x_{n + 1}$，因此它不是$0$。设$f \in R$满足$f \ne 0$，且$v(f)$在位置$n$之后的项全为$0$。则对某个$m$有$v(f) \le m\,v(x_n)$，因此$f \notin \mathfrak{p}_n$。所以所有$\mathfrak{p}_n$的交是$(0)$。
:::

::: solution exr:vlc-proper-affine
概型$\operatorname{Spec} A$关于$k$是有限型的，所以$A = k[a_1, \dots, a_m]$。设$a$为$a_i$之一。同态$k[x] \to A$满足$x \mapsto a$，给出$\operatorname{Spec} A \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$。由@prop:vlc-image，其像在$\mathbb{P}^1_k$中是闭的。它不含$\infty$，所以它是$\mathbb{A}^1_k$中的有限闭点集。设$g \in k[x]$为这些点的首一多项式的乘积。则$g(a)$属于$A$的每个素理想，所以对某个$N$有$g(a)^N = 0$。因此$a$在$k$上整。由有限多个整元素生成的代数是有限模。
:::

::: solution exr:vlc-image
1. 由@eq:vlc-graph，$u$是闭浸入与$X \to S$的基变换的复合，因此是拟紧的。由@thm:vlc-closed-image，只需$u(X)$在特化下稳定。设$x \in X$，并设$y'$是$u(x)$的特化。由@prop:vlc-valuation，存在$\kappa(x)$的赋值环$R$和$h : \operatorname{Spec} R \to Y$，使$h \circ j = u \circ i_x$成立，且$h$把闭点映到$y'$。设$b$为$h$与$Y \to S$的复合。则$(i_x, b)$是$X \to S$的一个图表，且它有提升$c$，因为$X \to S$是proper的（真闭的）。态射$u \circ c$与$h$在泛点处一致，且$Y$是分离的。所以由@prop:vlc-agree得$u \circ c = h$。于是$y'$是$u$把$X$中某点映到的像。
2. 由@prop:vlc-image，带约化结构的$u(X)$关于$k$是proper的（真闭的）。它在$Y$中是闭的，因此是仿射的。由@exr:vlc-proper-affine，它是有限维代数的谱，而这样的谱只有有限多个点。
:::

::: solution exr:vlc-cancel
如同@eq:vlc-graph，$f$是图像$X \to X \times_Z Y$与投影$X \times_Z Y \to Y$的复合。图像是一个闭浸入，因为$g$是分离的。投影是$g \circ f$的基变更，因此是恰当的。所以由@prop:vlc-proper-rules可知$f$是恰当的。

作为例子，令$Y$为有两个原点的直线，$g : Y \to \mathbb{A}^1_k$为态射$t$，$f$为其中一条直线的嵌入。则$g \circ f$是恒等态射。$f$的像是开且稠密的，但它不是$Y$。因此它不是闭的，$f$不是恰当的。
:::

::: solution exr:vlc-g7
1. 用仿射开集$V_i = \operatorname{Spec} A_i$覆盖$Y$。则$Y \times_k Y$被$\operatorname{Spec}(A_i \otimes_k A_j)$覆盖。环$A_j$嵌入到有限个域的乘积$K_l$中。因此$A_i \otimes_k A_j$嵌入到环的乘积$A_i \otimes_k K_l$中。由@prop:fpr-perfect可知这些环是约化的，因为$k$是完美域。闭点对就是两个闭点组成的对，因为在每个闭点处有$\kappa = k$。在 G7 中，乘积$Y_0 \times Y_0$被仿射簇$(V_i)_0 \times (V_j)_0$覆盖，其坐标环为$A_i \otimes_k A_j$。因此各片及其粘合都相同，由@thm:schm-varieties得$(Y \times_k Y)_0 = Y_0 \times Y_0$作为预代数簇成立。$Y_0 \times Y_0$的闭集是$Y \times_k Y$的闭集的闭点所构成的集合（@lem:schm-closed-points）。同样的论证适用于$Y \times_k T$，其中$T$是$k$上另一个有限型约化方案。

集合$\Delta(Y)$在$Y \times_k Y$中是局部闭的，由@prop:vlc-diagonal得出，其闭点是$Y_0 \times Y_0$的对角线。若$\Delta(Y)$是闭集，则$Y_0$的对角线是闭集。反之，设$Y_0$的对角线是闭集。令$W$为$\Delta(Y)$的闭包，令$F$为$Y \times_k Y$中的闭集，其闭点是$Y_0$的对角线。$\Delta(Y)$的闭点在其内是稠密的，所以$W \subseteq F$。集合$W \setminus \Delta(Y)$是闭集，因为$\Delta(Y)$在其闭包中是开集。$W$的所有闭点都在$F$中，因此它们是对角对，且位于$\Delta(Y)$中。所以闭集$W \setminus \Delta(Y)$没有闭点，它是空集。

2. 由第 1 部分，$Y_0$是一个代数簇。我们使用@sec:vspc-complete中完备代数簇的定义。令$T_0$是基础方案为$T$的代数簇，令$C_0$是$Y_0 \times T_0$的闭集。它由$Y \times_k T$中一个闭集$C$的闭点组成。$C$在$T$中的像$D$是闭的。$C$的闭点映到$T$的闭点。令$t$为$D$的闭点。$C$中位于$t$之上的点构成$Y \times_k T$的非空闭集，因此它有一个闭点。所以$C_0$的像就是$D$的闭点集，并且它在$T_0$中是闭的。
:::

::: solution exr:vlc-dvr-not-enough
1. 这些环$V_n = k[x^{1/n}]_{(x^{1/n})}$是离散赋值环，其一致化元为$x^{1/n}$。若$n$整除$m$，则$V_n \subseteq V_m$，且$V_m$支配$V_n$。每个$f \in K^\times$都落在某个$k(x^{1/n})$中，且$f$或$f^{-1}$落在$V_n$中。所以$V$是$K$的一个赋值环。令$v(f) = \operatorname{ord}(f)/n$，其中序取自$V_n$。这不依赖于$n$，并且它的值都是有理数。对于$f \in V$且$f \ne 0$，存在$N$使得$v(x^N) = N \ge v(f)$成立。所以$f$在$V$中整除$x^N$，并且$V$的每个非零素理想都包含$x$。又$1/f = (x^N/f)\,x^{-N}$属于$V[1/x]$，因此$K = V[1/x]$。所以$j$是$D(x)$的开浸入，并且是有限型的。
2. 设$D$是一个离散赋值环，赋值为$w$，分式域为$L$。图表就是一个同态$\varphi : K \to L$，满足$\varphi(V) \subseteq D$。对每个$n$，都有$w(\varphi(x)) = n \cdot w(\varphi(x^{1/n}))$。因此整数$w(\varphi(x))$能被所有$n$整除，且它是$0$。于是$\varphi(x)$是$D$中的单位，且$\varphi(K) = \varphi(V[1/x]) \subseteq D$。这是一个提升，并且是唯一的，因为$D \to L$是单射。
3. $j$的像是一般点，并且不是闭点。或者考虑带有环$V$和两个恒等同态的图表：它没有提升。环$V$不是诺特环，因为满足$v > 0$的元素构成的理想不是有限生成的。因此底空间不是局部诺特的。其余假设都成立。
:::

::: solution exr:vlc-plane
设$w$是一个扩张。在直线$\mathbb{A}^1_k \to \mathbb{A}^2_k$上，对$s \mapsto (s, 0)$且当$s \ne 0$时，该态射的值为$(1 : 0)$，并且是常值。由@prop:vlc-agree可知它在整条直线上是常值的，所以$w(0) = (1 : 0)$。在直线$s \mapsto (0, s)$上我们得到$w(0) = (0 : 1)$。这是一个矛盾。

该定理的证明在“每个缺失点处都有提升”这一步出错。原点处的局部环的维数为$2$。它不是赋值环，因为$x/y$和$y/x$都不属于它。
:::

::: solution exr:vlc-valuations
令$K = k(t)$。一般点处的局部环是$K$。在闭点处，局部环是$k[t]$或$k[1/t]$在某个非零素理想处的局部化，因此是一个离散赋值环，其分式域为$K$。

设$V$是$K$的一个赋值环，且$k \subseteq V$。一般点给出$a : \operatorname{Spec} K \to \mathbb{P}^1_k$。由于$\mathbb{P}^1_k$在$k$上是恰当的，因此存在唯一的提升$c : \operatorname{Spec} V \to \mathbb{P}^1_k$。令$x$为闭点的像。则$V$支配$O = \mathcal{O}_{\mathbb{P}^1_k, x}$。环$O$是赋值环，所以由@eq:vlc-domination之后的论证可得$V = O$。若$\mathcal{O}_{\mathbb{P}^1_k, x} = \mathcal{O}_{\mathbb{P}^1_k, y} = V$，则$x$和$y$的典范态射给出$V$的两个提升。它们相等，所以$x = y$。
:::

::: solution exr:vlc-curves-isomorphic
令$K$为公共函数域。$C'$的一般点给出$k$上的一个态射$\operatorname{Spec} K \to C'$。$C$在其一般点处的局部环是$K$。由@lem:vlc-spread，该态射延拓到$C$的一个非空开集$U$上，并由@thm:vlc-extend延拓为态射$u : C \to C'$。同样地我们得到$u' : C' \to C$。复合$u' \circ u$在一般点处与$C$的恒等态射一致，所以由@prop:vlc-agree它是恒等态射。$u \circ u'$也同样成立。
:::

::: solution exr:vlc-quasi-finite
恰当态射是分离的，所以由@thm:mph-zariski得$f = g \circ j$，其中$j : X \to \overline{X}$是开浸入，$g$是有限态射。由于$g$是分离的且$f$是恰当的，由@exr:vlc-cancel可知$j$是恰当的。所以$j(X)$在$\overline{X}$中既开又闭，且$j$是闭浸入（@exr:vlc-closed-immersion）。闭浸入是有限的，而有限态射的复合仍是有限的。

作为例子，取$\mathbb{A}^1_k \setminus \{0\}$与$\mathbb{A}^1_k$的不交并，连同它到$\mathbb{A}^1_k$的态射。纤维有一个或两个点。部分$\mathbb{A}^1_k \setminus \{0\}$是闭的，但它的像不是闭的。因此该态射不是有限的。
:::

::: solution exr:vlc-random
通分后，除以最大公约数。

```go file=examples/G13/limits/limits.go region=primitive
// Primitive returns integers without a common factor that give the same point of projective space over Q as a.
func Primitive(a []*big.Rat) []*big.Int {
    d, g := big.NewInt(1), new(big.Int)
    for _, x := range a { // d becomes a common denominator
        d.Mul(d, new(big.Int).Div(x.Denom(), new(big.Int).GCD(nil, nil, d, x.Denom())))
    }
    z := make([]*big.Int, len(a))
    for i, x := range a {
        z[i] = new(big.Int).Mul(x.Num(), new(big.Int).Div(d, x.Denom()))
        g.GCD(nil, nil, g, new(big.Int).Abs(z[i]))
    }
    for i := range z {
        z[i].Quo(z[i], g)
    }
    return z
}
```

这个向量的约化对任何素数都不是$0$。测试`TestReduceCommonDenominator`进行$1000$次比较，未发现差异。这两个向量一般相差一个属于$\mathbb{F}_p^\times$的因子。第一个向量是第二个向量乘以一个有理数，该有理数是$\mathbb{Z}_{(p)}$中的单位。所以该测试在模$p$下比较乘积$a_ib_j$和$a_jb_i$，并检查两个向量都不等于$0$。
:::

::: solution exr:vlc-lean
在 Mathlib 中，`IsProper`扩展了三个类型类`IsSeparated`、`UniversallyClosed`和`LocallyOfFiniteType`。缺失的条件“拟紧”是第二个条件的推论。第一部分中，单态射的对角线是同构，见@prop:vlc-examples。第二部分中，每个基变更`f'`都是闭浸入，因此是闭映射。

```lean
import Mathlib.AlgebraicGeometry.Morphisms.Proper

open AlgebraicGeometry CategoryTheory Limits

theorem isProper_of_isClosedImmersion' {X Y : Scheme} (f : X ⟶ Y) [IsClosedImmersion f] :
    IsProper f := by
  have separated : IsSeparated f :=
    ⟨by
      -- a closed immersion is a monomorphism, so its diagonal is an isomorphism
      have : IsIso (pullback.diagonal f) := inferInstance
      infer_instance⟩
  have closed : UniversallyClosed f :=
    ⟨fun _ _ _ _ f' h ↦
      have : IsClosedImmersion f' := MorphismProperty.of_isPullback h.flip inferInstance
      f'.isClosedEmbedding.isClosedMap⟩
  have finiteType : LocallyOfFiniteType f := inferInstance
  exact { separated, closed, finiteType with }
```
:::
