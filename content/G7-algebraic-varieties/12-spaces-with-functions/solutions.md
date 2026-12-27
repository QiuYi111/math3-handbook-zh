---
title: 答案与解法
---

## 自我检测

::: answer chk:vspc-opening
1. 是的。由于$\operatorname{char} k \ne 2$，我们可以用第二页上的坐标$s' = s/2$。于是$s' = 1/t$，这正是$\mathbb{P}^1$的粘合。
2. 满足$f(t) = g(t)$的数对，其中$t \ne 0$都取遍。于是$f$和$g$是同一个多项式。
3. 函数$1/(1 + t)$在$t = 0$处的值为$1$。第二页中它是$s/(s + 1)$，在$s = 0$处的值为$0$。
:::

::: answer chk:vspc-spaces
1. 是的，没有需要测试的内容。两个这样的空间之间的每一个映射都是一个态射。
2. 这是@prop:vspc-to-affine中关于$Y = \mathbb{A}^1$的第1部分，其中$n = 1$。
3. 所有函数 $Z \to k$。$Z$中的每一个点在 $Z$中都是开点，且在任一点上，每个函数都是某个常数函数的限制。
:::

::: answer chk:vspc-affine
1. 两个点，例如$V(x^2 - x) \subseteq \mathbb{A}^1$。极大理想是$k \times 0$和$0 \times k$。
2. 双曲线 $xy = 1$。映射 $(x, y) \mapsto x$是到 $D(x) = \mathbb{A}^1 \setminus \{ 0 \}$的同构。
3. $x$的类不是$0$，但它的平方是$0$。满足$f^2 = 0$的函数据此只能取值$0$，所以$f = 0$。
:::

::: answer chk:vspc-gluing
1. $\varphi_{20}(u'', v'') = (v''/u'', 1/u'')$，其中$u'' \ne 0$。于是$\varphi_{20}(1/v, u/v) = (u, v)$。
2. 集合$\Gamma_{12}$是空集，因此是闭集，结果是分离的。它与$\mathbb{A}^2$中由$y(y - 1) = 0$给出的两条直线同构，所以是仿射的。
3. 关键在关于各部分的这一步。集合$\varphi_{ij}(V \cap U_{ij})$在$U_{ji}$中是开的，而我们需要它在$X_j$中也是开的。若不然，$\psi_i(X_i)$在$X$中未必是开的。
:::

::: answer chk:vspc-complete
1. 设 $X \subseteq \mathbb{A}^n$。$n$坐标是正则函数，因此由 @prop:vspc-complete可知它们是常数。
2. 由@prop:vspc-separated，乘积是簇。投影$X \times Y \times T \to T$是$X \times (Y \times T) \to Y \times T$与$Y \times T \to T$的复合。两者都把闭集映为闭集。
3. 由@prop:vspc-curves可知，可假设$C$是射影的。则由@cor:cdiv-affine知$C \setminus \{ p \}$是仿射的。它有无穷多个点，因此其中一个坐标不是常数。
:::

::: answer chk:vspc-normal
1. 曲线$xy = 0$是可约的，因此不是正规簇。曲线$y = x^2$与$\mathbb{A}^1$同构，因此是正规的。
2. 设$t = y/x^2$。于是曲线上有$t^2 = x$和$y = t^5$，因此$t$是整的，该环是$k[t^2, t^5]$，其分式域为$k(t)$。正规化是$\mathbb{A}^1$，正规化映射为$\nu(t) = (t^2, t^5)$。
3. 曲线$\tilde{C}$是正规的，所以由@prop:vspc-codimension-two它是光滑的。因此它与函数域为$k(C)$的光滑射影曲线同构。
:::

::: answer chk:vspc-quotients
1. 不变量是 $k[t^2]$，因此商是 $\mathbb{A}^1$，带有映射 $t \mapsto t^2$。
2. 单项式 $x^3$, $x^2y$, $xy^2$, $y^3$。
3. 次数为$d$的单项式乘以$c$的幂后，指数变为$\pm d$。由于$k$是无限的，只有常数是不变的。它们分不开任何两个轨道。
:::

::: answer chk:vspc-line-bundles
1. $s_1(s) = s^3 s_0(1/s) = s - s^2$。零点是$t = 0$、$t = 1$和$s = 0$。
2. 过渡函数$(x_j/x_i)^d$与$(x_j/x_i)^e$的乘积是$(x_j/x_i)^{d + e}$。
3. 设截面为$(s_i)$。则$g_{ij} = s_i \cdot 1 \cdot s_j^{-1}$，其中正则函数$s_i$没有零点。所以由@prop:vspc-transition的第2部分，该线丛是平凡的。
:::

## 练习题

::: solution exr:vspc-two-origins
在$X$上的正则函数是一对多项式$f(t)$和$g(s)$，满足对所有$t \ne 0$都有$f(t) = g(t)$，因此$f = g$。故$\mathcal{O}_X(X) = k[t]$。具有该环的代数簇是$\mathbb{A}^1$，而$\varepsilon : X \to \mathbb{A}^1$由函数$t$给出。它把两个原点都映射到$0$。所以$\varepsilon$不是单射，且由@prop:vspc-affine-test可知$X$不是仿射的。
:::

::: solution exr:vspc-o-two
我们有$g_{01} = t^2$和$g_{10} = s^2$。形式$x_0^2$、$x_0x_1$、$x_1^2$给出配对$(s_0, s_1)$的基$(1, s^2)$、$(t, s)$、$(t^2, 1)$。令$s_0 = a + bt + ct^2$和$s_1 = as^2 + bs + c$。该截面在$t = 0$处为$0$当且仅当$a = 0$，在$t = \infty$处当且仅当$c = 0$。因此它在$b \ne 0$时为$b \, (t, s)$，且该截面没有其他零点。
:::

::: solution exr:vspc-swap
设$e_1 = x + y$和$e_2 = xy$。一个多项式是不变量，当且仅当$x^ay^b$和$x^by^a$的系数始终相等。因此，不变量是$(xy)^b$和$(xy)^b(x^m + y^m)$的线性组合，其中$m \ge 1$。令$p_m = x^m + y^m$。则$p_1 = e_1$、$p_2 = e_1^2 - 2e_2$，且对$m \ge 3$有$p_m = e_1p_{m - 1} - e_2p_{m - 2}$。所以所有不变量都在$k[e_1, e_2]$中。

元素$x$和$y$是$T^2 - e_1T + e_2$的零点。因此$k(x, y)$在$k(e_1, e_2)$上是代数的，而$e_1, e_2$代数无关。不变量环是两个变量的多项式环，商是$\mathbb{A}^2$，映射为$(x, y) \mapsto (x + y, xy)$。
:::

::: solution exr:vspc-not-prevariety
所有集合都是开集，所有函数都是正则的，所以三个条件都成立。若$p_1, p_2, \dots$是$X$中不同的点，则集合$X \setminus \{ p_1, \dots, p_m \}$是闭集，并构成严格递减的无穷链。由@lem:vspc-prevariety的第 3 部分可知，$X$不是预流形。

对于第二个例子，设$X$为无穷集，给定开集，并把常函数称为正则的。第一个条件显然成立。对第二个条件，任意两个非空开集都相交，所以在每个$U_i$上为常数的函数在整个并集上也为常数。对第三个条件，$D(f)$是空集或整个集合。假设$X$是预流形，并设$U$是非空仿射开子集。它的环是$k$，所以由@thm:vspc-affine可知$U$是一个点。于是$X$是有限个点的并集，矛盾。
:::

::: solution exr:vspc-affine-intersection
由@prop:vspc-products可知，$U \times V$是$X \times X$的仿射开子集，其环由乘积$f(p)g(q)$生成，其中$f \in k[U]$且$g \in k[V]$。映射$\delta : U \cap V \to U \times V$，$p \mapsto (p, p)$，是态射。它的像$Z = \Delta_X \cap (U \times V)$是闭集，因为$X$是分离的。第一投影是态射$Z \to U \cap V$，也是$\delta$的逆。所以$U \cap V$同构于某个仿射簇的闭子集，因而是仿射的。

在仿射簇$U \times V$的闭子集$Z$上的正则函数，是$k[U \times V]$中某个元素的限制。这个元素是有限个乘积$f(p)g(q)$的和。在$U \cap V$上，它成为乘积$f|_{U \cap V} \cdot g|_{U \cap V}$的和。
:::

::: solution exr:vspc-plane-two-origins
两张页面$X_1$和$X_2$是仿射开集。它们的交集同构于$\mathbb{A}^2 \setminus \{ (0, 0) \}$，由@prop:mrat-punctured可知它不是仿射的。所以该结果不是簇，不满足的条件是分离性。我们也可以直接看出：$\Gamma_{12}$是所有满足$p \ne (0, 0)$的数对$(p, p)$构成的集合，它的闭包包含两个原点组成的数对。
:::

::: solution exr:vspc-same-morphisms
*1 和 2.* 两个条件都说明：$\varphi$是连续的，且对每个开集$V$上的正则函数$f$，$f \circ \varphi$在$\varphi^{-1}(V)$上是正则的。所以它们相同。

*2 推出 3.* 设$p \in X$。由@prop:mrat-affine-basis知存在$\varphi(p)$的仿射开邻域$V$。设$\iota : V \to \mathbb{A}^m$是同构到某闭子集上的映射，并设$U = \varphi^{-1}(V)$。$\iota$的坐标是$V$上的正则函数。所以它们与$\varphi$的复合在$U$上是正则的。

*3 推出 2.* 由@prop:vspc-to-affine的第 1 部分，映射$\varphi : U \to V$是态射，因此它也是到$Y$的态射。对每个点$p$，集合$U$构成$X$的开覆盖。所以$\varphi$是态射。
:::

::: solution exr:vspc-ufd
1. 由@prop:intx-ufd-normal可知，环$k[X]$是整闭的。由@prop:intx-normal-local可知，它在极大理想处的局部化是整闭的，这些正是$X$的局部环。
2. 环是$A = k[s^2, st, t^2]$，且由@ex:vspc-cone-normal可知该代数簇是正规的。$A$的每个元素只含偶次项。设$st = fg$，其中$f, g \in A$。$f$和$g$的次数都是偶数，其和为$2$，所以其中一个是常数。因此$st$在$A$中不可约，同理$s^2$和$t^2$也不可约。方程$(st)^2 = s^2 \cdot t^2$给出两种分解，而$st$不是$s^2$或$t^2$的常数倍。所以$A$不是唯一分解整环。
:::

::: solution exr:vspc-quartic
多项式$x^3(x + 1)$在$k[x]$中不是平方，因此$y^2 - x^3(x + 1)$不可约。设$A$为该曲线的环，且$w = y/x$。则$w^2 = x^2 + x$，所以$w$在$A$上是整的。令$z = w - x$。则$z^2 + 2zx = x$，因此
$$ x = \frac{z^2}{1 - 2z} , \qquad w = z + x , \qquad y = xw . $$
所以这个域是$k(z)$。我们证明$k[x, w] = k[x, z]$是形如$f/(1 - 2z)^m$的分数构成的环$R$，其中$f \in k[z]$。包含关系$k[x, z] \subseteq R$是显然的。若$\operatorname{char} k = 2$，则$R = k[z]$。若$\operatorname{char} k \ne 2$，令$e = 1 - 2z$。则$4z^2 = 1 - 2e + e^2$且$4x = 1/e - 2 + e$，所以$1/e \in k[x, z]$。

环$R$是$k[z]$的局部化，因此是整闭的。它在$A$上由整元素$w$生成。所以$R = \overline{A}$。正规化是坐标为$z$的直线；若$\operatorname{char} k \ne 2$，则去掉点$z = 1/2$，而$\nu$由这些公式给出。

在特征$2$时，它是$\mathbb{A}^1$，其中$\nu(z) = (z^2, z^3 + z^4)$。在其他所有特征下，它都不与$\mathbb{A}^1$同构，因为$1 - 2z$是一个非常数的单位。点$x = y = 0$的唯一原像是$z = 0$。
:::

::: solution exr:vspc-products
*说明。* 设$P$是集合$X' \times Y'$上的预簇，具有该命题的性质，并设$U \subseteq X'$和$V \subseteq Y'$为开集。集合$U \times V$在$P$中是开集，因为它是$U$和$V$在两个投影下的原像的交。映射$T \to U \times V$是态射，当且仅当它是到$P$的态射。所以$U \times V$作为$P$的开子集，对$U$和$V$具有该性质。

*构造。* 设$X = \bigcup_i X_i$和$Y = \bigcup_j Y_j$是有限仿射开覆盖，并设$P_{ij} = X_i \times Y_j$是仿射积。集合$(X_i \cap X_l) \times (Y_j \cap Y_m)$在$P_{ij}$和$P_{lm}$中都是开集。由说明，它上面的两个结构都具有该性质，所以由唯一性它们相等。因此我们可以用这些集合上的恒等映射把$P_{ij}$粘合起来。条件@eq:vspc-inverse和@eq:vspc-triple是显然的。由@thm:vspc-gluing得到集合$X \times Y$上的一个预簇，其中每个$P_{ij}$都是开子集，并带有其结构。

*性质。* 投影在每个$P_{ij}$上都是态射，所以它们都是态射。设$\alpha : T \to X$和$\beta : T \to Y$是态射。集合$\alpha^{-1}(X_i) \cap \beta^{-1}(Y_j)$构成$T$的开覆盖。在每个集合上，$(\alpha, \beta)$都是到$P_{ij}$的态射。所以$(\alpha, \beta)$是态射。

*仿射开集。* 设$U \subseteq X$和$V \subseteq Y$是仿射开集。由说明，$X \times Y$的开子集$U \times V$对$U$和$V$具有该性质。由唯一性，它是仿射积，其环为$k[U] \otimes_k k[V]$。

*不可约性。* 设$X$和$Y$不可约，并取所有非空的$X_i$和$Y_j$。它们不可约，所以由@thm:avar-product可知$P_{ij}$不可约。两个集合$P_{ij}$和$P_{lm}$相交，因为$X_i \cap X_l$和$Y_j \cap Y_m$非空。设$W$和$W'$是$X \times Y$的非空开子集。则$W$与某个$P = P_{ij}$相交，且$W'$与某个$P' = P_{lm}$相交。在不可约集合$P$中，开集$W \cap P$和$P \cap P'$相交，所以$W$与$P'$相交。在不可约集合$P'$中，开集$W \cap P'$和$W' \cap P'$相交。所以$W \cap W' \ne \emptyset$。
:::

::: solution exr:vspc-cyclic-three
*环。* 由于$\omega^2 = \omega^{-1}$，单项式$x^ay^b$是不变量，当且仅当$a \equiv b \pmod 3$。此时它是$xy$的幂乘以$x^3$的幂，或乘以$y^3$的幂。所以不变量是$k[x^3, y^3, xy]$。

设$\alpha : k[u, v, w] \to k[x, y]$是满足$u \mapsto x^3$、$v \mapsto y^3$、$w \mapsto xy$的同态。多项式$uv - w^3$在核中。模$uv - w^3$，每个多项式都是单项式$u^aw^c$（其中$a \ge 0$）和单项式$v^bw^c$（其中$b \ge 1$）的线性组合。它们的像$x^{3a + c}y^c$和$x^cy^{3b + c}$是不同的单项式，所以线性无关。因此核由$uv - w^3$生成，商是曲面$uv = w^3$。

*奇点。* 核是曲面的理想，所以我们使用$uv - w^3$的导数。它们分别是$v$、$u$和$-3w^2$。由于$\operatorname{char} k \ne 3$，这三个导数只在原点处为$0$，而原点在曲面上。所以原点是唯一的奇点。

*正规性。* 平面是正规的，并且我们在@thm:vspc-quotient之后证明了正规仿射簇的商是正规的。
:::

::: solution exr:vspc-picard-pn
这个映射是同态，因为$\mathcal{O}(d)$和$\mathcal{O}(e)$的过渡函数的乘积给出$\mathcal{O}(d + e)$。

*单射。* 设$\mathcal{O}(d)$是平凡的。则$\mathcal{O}(-d)$也是平凡的。常数$1$是平凡丛的一个截面，所以两个丛都有一个不是$0$的截面。由@prop:vspc-sections知$d \ge 0$且$-d \ge 0$，所以$d = 0$。

*形式的阶。* 设$P$是不可约形式。非零的$g \in k(\mathbb{P}^n)$是两个同次、无公共因子的形式之商$a/b$。设$v_P(g)$为$P$在$a$中的指数减去$P$在$b$中的指数。则$v_P(gg') = v_P(g) + v_P(g')$。若$g$在一个与$V(P)$相交的开集上正则且无零点，则$v_P(g) = 0$，因为$a$和$b$在该集合的每一点都非零。反之，若对所有使$V(P)$与开集$U$相交的$P$，都有$v_P(g) = 0$，则$a$和$b$在$U$上无零点。所以$g$在$U$上正则且无零点。

*满射。* 设$\mathcal{L}$在覆盖$U_1, \dots, U_r$下的过渡函数为$g_{ij}$。它们是$k(\mathbb{P}^n)$中的非零元素。设$P$是不可约形式，且$U_i$与$U_j$都与$V(P)$相交。由于$V(P)$不可约，$U_i \cap U_j$也与$V(P)$相交。所以$v_P(g_{ij}) = 0$，且由$g_{i1} = g_{ij}g_{j1}$得$v_P(g_{i1}) = v_P(g_{j1})$。设$n_P$为对所有使$U_i$与$V(P)$相交的$i$取的这一公共值。只有有限多个$n_P$不等于$0$。令
$$ F = \prod_P P^{n_P} , \qquad d = \sum_P n_P \deg P . $$
现在使用由集合$U_i \cap \{ x_a \ne 0 \}$（$a = 0, \dots, n$）构成的覆盖，以及函数$h_{ia} = g_{i1} \, x_a^d/F$。它们的度为$0$。若$V(P)$与$U_i \cap \{ x_a \ne 0 \}$相交，则$P$不是$x_a$的倍数，且$v_P(h_{ia}) = v_P(g_{i1}) - n_P = 0$。所以$h_{ia}$在该集合上正则且无零点。在重叠部分
$$ g_{ij} = \frac{g_{i1}}{g_{j1}} = h_{ia} \Bigl( \frac{x_b}{x_a} \Bigr)^d h_{jb}^{-1} . $$
中间因子是$\mathcal{O}(d)$的过渡函数。所以由@prop:vspc-transition得$\mathcal{L} \cong \mathcal{O}(d)$。
:::

::: solution exr:vspc-line-quotient
设$\pi : \mathbb{P}^1 \to Y = \mathbb{P}^1/G$是@exr:vspc-orbit-space的商。簇$Y$是$\mathbb{P}^1$的像。所以它是不可约的，且由@prop:vspc-complete知它是完备的。它被仿射商$W/G$覆盖，其中$W \subseteq \mathbb{P}^1$是开集。环$k[W]$在$k[W]^G$上是有限的，所以$\dim Y = 1$。由于$W$是正规的，$W/G$也是正规的，且由@prop:vspc-codimension-two知$Y$是光滑的。由@prop:vspc-curves知$Y$同构于一条光滑射影曲线。

态射$\pi$是支配的，且$Y$不是单点。由@cor:mrat-luroth知$Y$与$\mathbb{P}^1$双有理，所以$k(Y) \cong k(\mathbb{P}^1)$。由@cor:cdiv-fields的第3部分得$Y \cong \mathbb{P}^1$。

对于$t \mapsto \omega t$，该群把$\mathbb{P}^1$的两页都映到自身。两页上的不变量分别是$k[t^n]$和$k[s^n]$，其中$s = 1/t$。所以$Y$是由两条直线按坐标$T = t^n$和$S = s^n$经$S = 1/T$粘合而成的。商映射是$[x_0 : x_1] \mapsto [x_0^n : x_1^n]$。
:::

::: solution exr:vspc-bijective
设$V \subseteq Y$是非空仿射开集，使得$U = \varphi^{-1}(V)$是仿射的，且$B = k[U]$在$A = k[V]$上是有限的。只需证明$U \to V$是同构，因为这样的集合$V$覆盖$Y$。映射$A \to B$是单射，因为$\varphi$是满射。设$K \subseteq L$是域扩张。该扩张是有限的，且由于$\operatorname{char} k = 0$而是可分离的。

根据原始元素定理（A5，@thm:sepn-primitive-element）$L = K(b)$，乘以$A$中的一个元素后，可取$b \in B$。$b$关于$K$的最小多项式$f$的系数在$A$中，因为$A$是整闭的（@lem:intx-minpoly）。设$m$为次数，$c \in A$为其判别式，且判别式不等于$0$。$B$关于$A$的有限多个生成元是$b$的多项式，其系数在$K$中。因此存在$h \in A$、$h \ne 0$，满足$B_h = A_h[b] \cong A_h[T]/(f)$。

取$q \in V$，使$c(q)h(q) \ne 0$。$q$上$U$的点就是延拓$q$处的赋值映射$A_h \to k$的同态$B_h \to k$。它们对应于多项式$f_q \in k[T]$的零点，该多项式的系数是$q$处的取值。$f_q$的判别式是$c(q) \ne 0$，所以有$m$个点。由于$\varphi$是双射，$m = 1$且$L = K$。所以$B$在$A$上整，且包含于$K$。由于$A$是整闭的，$B = A$，于是$U \to V$是同构。

*例子。* 正规化$\mathbb{A}^1 \to V(y^2 - x^3)$，$t \mapsto (t^2, t^3)$，是有限双射的，源是正规的，但它不是同构。在特征$p$下，映射$\mathbb{A}^1 \to \mathbb{A}^1$，$t \mapsto t^p$，是正规簇之间的有限双射。它不是同构，因为$k[t^p] \ne k[t]$。
:::

::: solution exr:vspc-hironaka
1. 在页$u_1 = 1$上令$b = u_2$。方程为$a_2 = a_1b$，所以该页是坐标为$(a_1, b, a_3)$的空间上的图。在页$u_2 = 1$上令$c = u_1$。于是$a_1 = a_2c$，坐标为$(a_2, c, a_3)$。两页通过$c = 1/b$、$a_2 = a_1b$粘合。在直线$[u_1 : u_2] = [a_1 : a_2]$之外，所以$\beta$在那里有逆映射$a \mapsto (a, [a_1 : a_2])$。在直线上的一点上，任意$[u_1 : u_2]$都可以。

2. *$V_3$上的爆破。* 取$z = 1$和坐标$x, y, w$。第一次爆破有两页：
   - 页 I，坐标为$(x, y, w_1)$，且$w = xw_1$；
   - 页 II，坐标为$(w, y, x_1)$，且$x = wx_1$，其中$x_1 = 1/w_1$。

   $c_2$的点满足$y = w = 0$。对于$x \ne 0$，原像在第 I 页上，由$y = w_1 = 0$给出。闭包是第 I 页上的直线$y = w_1 = 0$，它与第 II 页不相交。第二次爆破把第 I 页替换为以下两页：
   - 页$\mathrm{I}'$，坐标为$(x, y, w_2)$，且$w_1 = yw_2$；
   - 页$\mathrm{I}''$，坐标为$(x, w_1, y_1)$，且$y = w_1y_1$，其中$y_1 = 1/w_2$。

   设$X_3$是所得结果，其各页为第 II 页、$\mathrm{I}'$和$\mathrm{I}''$；设$X_1$和$X_2$分别是$V_1$和$V_2$上方的结果。设$X_4$是页$V_4 = \{ w \ne 0 \}$，它不与任何直线相交。

   *粘合。* 我们在$V_3 \cap V_1$上比较$X_3$和$X_1$，其中$x \ne 0$且$z \ne 0$。三条直线中，只有$c_2$在该集合上有零点。在这个集合上，$X_3$是由满足$yv_2 = w_1v_1$的数对$(p, [v_1 : v_2])$组成的集合。这里$w = xw_1$且$x \ne 0$，所以经$[v_1' : v_2'] = [v_1 : xv_2]$变换后，方程是$yv_2' = wv_1'$。对$X_1$得到同样的方程，只是差一个这样的变换。所以在$V_3 \cap V_1$上存在同构，且它在$c_2$之外是恒等映射。这样的同构是唯一的，因为两边都是簇，且$c_2$之外的部分是稠密的。其余重叠处同理，而在$V_i \cap V_4$上没有做任何改动。条件@eq:vspc-triple成立，因为这些同构是唯一的。由@thm:vspc-gluing得到预簇$X$以及态射$\psi : X \to \mathbb{P}^3$。它的所有页都是$\mathbb{A}^3$的复制，并且彼此相交，所以$X$是不可约的，且光滑，维数为$3$。

   *分离。* $B$是$\mathbb{A}^3 \times \mathbb{P}^1$的闭子集，所以它是簇。我们用@thm:vspc-normalization中的论证：若预簇到簇的态射在开覆盖的每一部分上都是分离的，则该预簇是分离的。所以$X_1$、$X_2$、$X_3$都是簇，进而$X$也是簇。

   *完备。* 若对每个簇$T$，$M \times T \to N \times T$都把闭集映为闭集，则称簇之间的态射$M \to N$是*好*的。由于$\mathbb{P}^1$是完备的，投影$\mathbb{A}^3 \times \mathbb{P}^1 \to \mathbb{A}^3$是好的；$\beta$也是好的，因为$B$是闭的。好态射的复合仍是好的，且该性质可在$N$的开覆盖上检验。所以$\psi$是好的。由于$\mathbb{P}^3$是完备的，$X$是完备的。

3. 我们来描述$X_3$上纤维的各部分。点$q_3$是$x = y = w = 0$。在第 II 页上，它的纤维是$w = y = 0$，坐标为$x_1$。在页$\mathrm{I}'$上，它的纤维是$x = y = 0$，坐标为$w_2$。在页$\mathrm{I}''$上，它的纤维是$x = 0$和$w_1y_1 = 0$，这是两条相交的直线。所以纤维由两条曲线组成。
   - $l_1^0$在页$\mathrm{I}''$上是$x = y_1 = 0$，在第 II 页上是$w = y = 0$，其中$x_1 = 1/w_1$。
   - $m$在页$\mathrm{I}''$上是$x = w_1 = 0$，在页$\mathrm{I}'$上是$x = y = 0$，其中$w_2 = 1/y_1$。

   它们都是$\mathbb{P}^1$的复制。在$c_2$的点$x = e$（其中$e \ne 0$）上的纤维，在页$\mathrm{I}''$上是$x = e$、$w_1 = 0$，在页$\mathrm{I}'$上是$x = e$、$y = 0$。这是一条曲线$l_2$；而当$e = 0$时，同样的方程给出$m$。在$c_1$的点$y = e$（其中$e \ne 0$）上的纤维，在页$\mathrm{I}''$上是$x = 0$、$w_1y_1 = e$。这是一条曲线$l_1$；而当$e = 0$时，这些方程给出$l_1^0 \cup m$。

4. *$\mathbb{A}^2$上的线丛是平凡的。* 设$g_{ij}$是$\mathbb{A}^2$的覆盖$U_1, \dots, U_r$的过渡函数。如同@exr:vspc-picard-pn的解答中那样，用不可约多项式$P$代替形式，可得$F = \prod P^{n_P}$，使得$h_i = g_{i1}/F$在$U_i$上正则且无零点。于是$g_{ij} = h_ih_j^{-1}$。

   *曲线$l_2$和$m$。* 设$S_2 \subseteq X_3$为闭曲面，它在第$\mathrm{I}''$页上是$w_1 = 0$，在第$\mathrm{I}'$页上是$y = 0$。它有两个页面，都是$\mathbb{A}^2$，坐标分别为$(x, y_1)$和$(x, w_2)$，且$w_2 = 1/y_1$。在每个页面上，$\mathcal{L}$都是平凡的。因此$\mathcal{L}|_{S_2}$由一个没有零点的函数给出，其中$w_2 \ne 0$。 $k[x, w_2, w_2^{-1}]$的单位是$\gamma w_2^b$，其中$\gamma \in k$，$\gamma \ne 0$。取$\mathrm{I}'$为第一个页面，$\mathrm{I}''$为第二个页面。过渡函数是$\gamma w_2^b$。对每条曲线$x = e$，其限制是$\mathcal{O}(b)$。所以所有这些$l_2$和$m$的次数都是$b$。

   *曲线$l_1$和$l_1^0$。* 设$S_1 \subseteq X_3$为闭曲面，它在第 II 页上是$w = 0$，在第$\mathrm{I}'$页和第$\mathrm{I}''$页上是$x = 0$。它的三个页面都是$\mathbb{A}^2$的副本，坐标分别为$(y, x_1)$、$(y, w_2)$和$(w_1, y_1)$，且$\mathcal{L}$在每个页面上都是平凡的。页面$\mathrm{I}''$和 II 在$w_1 \ne 0$处相交，所以
   $$ g_{\mathrm{I}'',\mathrm{II}} = \gamma_1 w_1^a , \qquad g_{\mathrm{I}',\mathrm{I}''} = \gamma_2 w_2^{b'} $$
   带有常数$\gamma_1, \gamma_2 \ne 0$。在$l_1^0$上，第一个函数是从$x_1 = 1/w_1$到$w_1$的过渡函数，因此次数为$a$。在$m$上，第二个函数给出次数$b'$，所以$b' = b$。现在$w_1 = yw_2$，且@eq:vspc-cocycle给出
   $$ g_{\mathrm{I}',\mathrm{II}} = \gamma_1\gamma_2 \, y^a \, w_2^{a + b} . $$
   带有$y = e \ne 0$的曲线$l_1$位于第$\mathrm{I}'$页和 II 页上，且$x_1 = 1/(ew_2)$。因此，对每个$e$，$\mathcal{L}$在该曲线上的次数为$a + b$。

   所以该公式对$V_3$中$c_1$的点成立。位于$c_2 \cap V_3$上方的曲线$l_2$包含所有$l_2$，因为$c_2$中不在其他直线上的点满足$x \ne 0$和$z \ne 0$。对$c_1$也一样，其中$y \ne 0$和$z \ne 0$。

5. 如果按循环方式置换指标$1, 2, 3$，这个构造不会改变。因此，在$c_2$和$c_3$的公共点上方有曲线$l_2^0$，在$c_3$和$c_1$的公共点上方有$l_3^0$。取$d_i = \deg(\mathcal{L}|_{l_i})$和$d_i^0 = \deg(\mathcal{L}|_{l_i^0})$，我们有
   $$ d_1 = d_1^0 + d_2 , \qquad d_2 = d_2^0 + d_3 , \qquad d_3 = d_3^0 + d_1 . $$
   所以对$X$上的每个线丛$\mathcal{L}$，都有$d_1^0 + d_2^0 + d_3^0 = 0$。

   假设$X$是某个$\mathbb{P}^N$的闭子簇，令$\mathcal{L}$为$\mathcal{O}(1)$的限制。设$l \subseteq X$是一条满足$l \cong \mathbb{P}^1$的曲线。存在一个线性形式，它在$l$的某一点为零，在另一点不为零。它给出$\mathcal{L}|_l$的一个截面，该截面有一个零点，且不是$0$。当$d < 0$时，丛$\mathcal{O}(d)$没有这样的截面；当$d = 0$时，截面都是常数。所以$\deg(\mathcal{L}|_l) \ge 1$。于是$d_1^0 + d_2^0 + d_3^0 \ge 3$，矛盾。因此$X$不是射影的。
:::

::: solution exr:vspc-orbit-space
*仿射开集中的轨道。* 设$X \subseteq \mathbb{P}^n$，闭包为$\overline{X}$；令$Z = \overline{X} \setminus X$，并令$O = \{ p_1, \dots, p_r \}$是一条轨道。集合$Z$是闭集。对每个$i$，点$p_i$不在闭集$Z \cup (O \setminus \{ p_i \})$中。因此存在一个形式$F_i$，它在这两个集合上为零，但在$p_i$处不为零。我们用线性形式乘以$F_i$，该线性形式在$p_i$处不为$0$，使所有$F_i$的次数相同，且至少为$1$。于是$F = F_1 + \dots + F_r$在$Z$上为零，但在$O$的任一点都不为零。由@prop:mrat-veronese，可以把$F$看作一个线性形式。所以$V(F)$在$\mathbb{P}^n$中的补集是仿射的，且$U = \overline{X} \setminus V(F)$也是仿射的。它是$X$中包含$O$的开子集。

集合$gU$包含$g \in G$，是仿射且开集，并包含$gO = O$。由@exr:vspc-affine-intersection知，$W = \bigcap_{g \in G} gU$是仿射的。它包含$O$，且$G$将其映射到自身。

*一个预簇。* 设$\pi : X \to X/G$是到轨道空间的映射。集合$V$是开集，当且仅当$\pi^{-1}(V)$是开集；$f : V \to k$是正则的，当且仅当$f \circ \pi$是正则的。@def:vspc-space的三个条件成立，因为它们在$X$上成立。$X$的每个开覆盖都有有限子覆盖，因此有有限多个如上所述的集合$W_1, \dots, W_r$覆盖$X$。由于$\pi^{-1}(\pi(W_i)) = W_i$，集合$\pi(W_i)$是开集。由@thm:vspc-quotient的第 3 部分，它是仿射簇$W_i/G$。所以$X/G$是一个预簇。

*分离的。* 设$\Delta$为$X/G$的对角线。它在$X \times X$中的原像是有限多个$g \in G$的图像的并，因此是闭集。映射$W_i \times W_j \to \pi(W_i) \times \pi(W_j)$是满射，且$k[W_i] \otimes_k k[W_j]$是$k[W_i]^G \otimes_k k[W_j]^G$上的有限代数。因此该映射是有限的，并把闭集映为闭集（@prop:vdim-finite）。$\Delta$在$\pi(W_i) \times \pi(W_j)$中的部分是它原像的像，因此是闭集。这些集合覆盖了乘积，且$\Delta$是闭集。

*第 4 部分。* @thm:vspc-quotient的第 4 部分的证明只用了纤维是轨道这一点和第 3 部分，而后者现在是定义。所以它在这里成立。
:::

::: solution exr:vspc-sign-invariants
输入是$n = (2, 2)$，行分别为$(1, 1, 0)$和$(0, 1, 1)$。程序返回$(2, 0, 0)$, $(0, 2, 0)$, $(0, 0, 2)$和$(1, 1, 1)$。取$u = x^2$, $v = y^2$, $w = z^2$和$m = xyz$，可得$m^2 = uvw$。环$k[x, y, z]$在不变量环上是有限的，因此它们的维数为$3$。从以$u, v, w, m$为变元的多项式环出发的映射，其核因此是高度为$1$的素理想。它包含$m^2 - uvw$是不可约的，因为$uvw$不是平方数。因此没有其他关系。

在所有符号变化下，生成元都是$x^2, y^2, z^2$，没有关系，且商为$\mathbb{A}^3$。
:::

::: solution exr:vspc-lean
多项式$\prod_{g \in G} (T - gb)$的首项系数为$1$，且$b$是因式$g = 1$的零点。元素$h \in G$置换这些因式，因此固定系数。

```lean
import Mathlib.RingTheory.Invariant.Basic

example {G B : Type*} [Group G] [Finite G] [CommRing B] [MulSemiringAction G B] (b : B) :
    ∃ f : Polynomial (FixedPoints.subring B G), f.Monic ∧ Polynomial.aeval b f = 0 := by
  have : Fintype G := Fintype.ofFinite G
  have hs : ((MulSemiringAction.charpoly G b).coeffs : Set B) ⊆ FixedPoints.subring B G := by
    intro c hc
    obtain ⟨n, -, rfl⟩ := Polynomial.mem_coeffs_iff.mp hc
    exact fun g => MulSemiringAction.smul_coeff_charpoly b n g
  refine ⟨(MulSemiringAction.charpoly G b).toSubring _ hs, ?_, ?_⟩
  · exact (Polynomial.monic_toSubring _ _ hs).mpr (MulSemiringAction.monic_charpoly G b)
  · have h : ((MulSemiringAction.charpoly G b).toSubring _ hs).map
        (algebraMap (FixedPoints.subring B G) B) = MulSemiringAction.charpoly G b :=
      Polynomial.map_toSubring _ _ hs
    rw [Polynomial.aeval_def, ← Polynomial.eval_map, h, MulSemiringAction.eval_charpoly]
```

在 Mathlib 中，该多项式名为`MulSemiringAction.charpoly`。陈述`hs`说明其所有系数都被$G$固定，因此`toSubring`可以把该多项式移入子环。
:::
