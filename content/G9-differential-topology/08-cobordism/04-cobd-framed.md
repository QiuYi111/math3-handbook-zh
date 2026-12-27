---
title: 带框架的流形
---

在第4章中，定向$n$维流形上的映射$M \to S^n$变成了带符号的有限点集。符号表示该映射在一点的充分小邻域内如何卷绕。当映射的目标是维数更小的球面时，一点的原像是一个子流形，而符号变成了一个框架。在本节中，$M$是$m$维闭流形，且$k \geq 1$。

## 框架与映射到球面

::: definition def:cobd-framed (带框架的子流形与带框架的配边) {lean="none: Mathlib has no normal bundle of a submanifold"}
$M$中余维数为$k$的**标架子流形**是一对$(S, v)$。这里$S \subseteq M$是维数为$m - k$的闭子流形，可以为空；$v = (v_1, \dots, v_k)$是沿$S$的光滑向量场$v_i(x) \in T_xM$，它们在每个$x \in S$处的类构成$T_xM / T_xS$的一组基。

一个从$(S_0, v)$到$(S_1, v')$的**带框架的同伦**是$(W, w)$。这里$W \subseteq [0, 1] \times M$是紧致子流形，其余维数为$k$，而$w = (w_1, \dots, w_k)$是上述的框架，现在用于$T([0, 1] \times M)/TW$。对于某些$\varepsilon > 0$，该对在$t \leq \varepsilon$和$([1 - \varepsilon, 1] \times S_1, v')$处对$t \geq 1 - \varepsilon$是$([0, \varepsilon] \times S_0, v)$的。$W$的边界是$W \cap (\{0, 1\} \times M)$。
:::

如果$S$与$S'$之间存在带框架配边，并且$S'$与$S''$之间也存在带框架配边，就把它们叠放在一起，并把区间缩短。两端的乘积正好接上。反射映射$t \mapsto 1 - t$给出从$S'$到$S$的一个配边。因此带框架配边是一个等价关系。只有$v_i(x)$模$T_xS$的类有意义。为了看清这一点，设$u_i(x) \in T_xS$。从$v$到$v + u$存在带框架配边$[0, 1] \times S$，其框架为$v + \eta(t) u$，其中$\eta$是光滑的，$0$在$0$附近成立，$1$在$1$附近成立。把框架同伦在两端附近变成光滑且为常值的之后，框架的同伦也以同样的方式给出一个带框架配边。

*从映射到框架。* 我们使用球面$S^k \subset \mathbb{R}^{k+1}$和点$p = (1, 0, \dots, 0)$。$T_pS^k$的基$b = (\mathbf{e}_2, \dots, \mathbf{e}_{k+1})$是正的，因为向外向量$\mathbf{e}_1$排在最前面。设$f \colon M \to S^k$是光滑的，设$y$是一个正则值，并设$b'$是$T_yS^k$的一个正基。那么$S = f^{-1}(y)$得到框架$v$，其中$df(v_i) = b_i'$。如果$M$是定向的，那么$S$具有第4章中的原像定向：$T_xM$的一个正基是以$v_1, \dots, v_k$开头、然后是$T_xS$的一个正基。定向流形的带框架子流形按此规则定向。

*从框架到映射。* 设$s \colon [0, \infty) \to [0, 1]$是光滑的，使得$s(r) = r$在$0$附近成立，$s' > 0$在$[0, 1)$上成立，且$s = 1$在$[1, \infty)$上成立。映射
$$ c \colon \mathbb{R}^k \to S^k , \qquad c(\mathbf{x}) = \Bigl( \cos(\pi s(|\mathbf{x}|)) , \ \sin(\pi s(|\mathbf{x}|)) \, \frac{\mathbf{x}}{|\mathbf{x}|} \Bigr) $$ {#eq:cobd-collapse}
类似于@eq:oint-collapse中的那个，只是现在的中心在$p$处。它把开单位球微分同胚地映到$S^k \setminus \{-p\}$上，并把所有其他点送到$-p$。此外$c(\mathbf{0}) = p$，且$dc_{\mathbf{0}}$把标准基映到$\pi b$。现在设$(S, v)$是一个带框架子流形。由@thm:tubn-tubular和框架可知，存在微分同胚$e$，从$S \times \mathbb{R}^k$映到$S$的一个邻域上，使得$e(x, \mathbf{0}) = x$，并且在$(x, \mathbf{0})$处有$\partial e / \partial u_i = v_i$模$TS$。令
$$ f_{S, v}(e(x, \mathbf{u})) = c(\mathbf{u}) , \qquad f_{S, v} = -p \ \text{ outside the tube} . $$ {#eq:cobd-collapse-map}
这个映射是光滑的，因为集合$e(S \times \{ |\mathbf{u}| \leq 1 \})$是紧的。它把管子的补集压缩成一个点。我们有$f_{S,v}^{-1}(p) = S$，而框架在差一个因子$\pi$的意义下就是$v$。@fig:cobd-framed展示了曲面中点的情形。

::: figure fig:cobd-framed {fig=g9-cobd-framed width=0.95}
曲面上的三个带框架的点，以及映射$f$到$S^2$。每个圆盘把球面覆盖一次，其中心映到$p$，其边界映到$-p$。阴影的其余部分映到$-p$。$x_1$和$x_2$处的框架是正的，$x_3$处的框架是负的，度数为$1$。
:::

::: theorem thm:cobd-pontryagin (庞特里亚金定理) {lean="none: Mathlib has no regular values of maps between manifolds and no framed submanifolds"}
设$M$是闭流形，且$k \geq 1$。对于连续映射$M \to S^k$，在其同伦类中选取一个光滑映射$f$，选取$f$的一个正则值$y$，以及$T_yS^k$的一个正基。带框架的$f^{-1}(y)$的类不依赖于这些选择，这给出了如下两者之间的双射：

- 映射$M \to S^k$的同伦类，以及
- $M$的余维数为$k$的带框架子流形的带框架配边类。
:::

流形$M$不需要定向。证明的核心是下面的引理。它说明，一个映射在映射到同伦意义下由它在一个纤维上的一阶行为决定。

::: lemma lem:cobd-same-frame (一个带框架的纤维决定映射) {lean="none: Mathlib has no regular values of maps between manifolds"}
设$f, g \colon M \to S^k$是光滑的，具有正则值$p$和相同的纤维$S = f^{-1}(p) = g^{-1}(p)$。如果对所有$x \in S$都有$df_x = dg_x$，那么$f$和$g$同伦。
:::

::: proof
*在$S$附近。* 设$\zeta \colon S^k \setminus \{-p\} \to \mathbb{R}^k$是从$-p$出发的球极投影，使得$\zeta(p) = \mathbf{0}$成立。为$f$和$\zeta$定义的框架选取一个管状邻域$e \colon S \times \mathbb{R}^k \to M$，使得$\mathbf{u} \mapsto \zeta(f(e(x, \mathbf{u})))$在$\mathbf{0}$处的导数是恒等映射。如果数$\varepsilon > 0$足够小，那么对$|\mathbf{u}| \leq \varepsilon$有$f(e(x, \mathbf{u})) \neq -p$，因为$S$是紧的。对这样的$\mathbf{u}$和$0 < t \leq 1$，令
$$ F_t(x, \mathbf{u}) = \tfrac{1}{t} \, \zeta\bigl( f(e(x, t\mathbf{u})) \bigr) , \qquad F_0(x, \mathbf{u}) = \mathbf{u} . $$ {#eq:cobd-blow-up}
映射$F$在$(t, x, \mathbf{u})$处是光滑的，因为$\zeta(f(e(x, \mathbf{u}))) = A(x, \mathbf{u}) \mathbf{u}$，其中$A$是光滑矩阵且$A(x, \mathbf{0}) = I$。对$\mathbf{u} \neq \mathbf{0}$和所有$t$，它不等于$\mathbf{0}$，因为$f^{-1}(p) = S$。设$\eta \colon [0, \varepsilon] \to [0, 1]$在$[0, \varepsilon/2]$上连续并取值为$0$，且在$\varepsilon$处取值为$1$。把$f$在管子$|\mathbf{u}| \leq \varepsilon$中换成$\zeta^{-1}(F_{\eta(|\mathbf{u}|)}(x, \mathbf{u}))$。用$(1 - s) + s\eta$代替$\eta$（即$0 \leq s \leq 1$）所得的映射，构成从$f$到新映射$f'$的一个同伦。它在管子外为常值，并且$f'^{-1}(p) = S$。对$|\mathbf{u}| \leq \varepsilon/2$有$f'(e(x, \mathbf{u})) = \zeta^{-1}(\mathbf{u})$。对$g$也做同样的处理，用同一个管子和同一个$\varepsilon$。这是可行的，因为$dg = df$在$S$上成立。现在$f' = g'$在半径为$\varepsilon/2$的管子上成立。

*远离$S$处。* 在$M$的其余部分$M_0$上，两个映射都避开$p$。集合$S^k \setminus \{p\}$微分同胚于$\mathbb{R}^k$。在$\mathbb{R}^k$中，把$f'$与$g'$的值之间的线段[它们之间的线段]给出一个同伦，并且在$\partial M_0$上为常值，在那里两个映射一致。因此$f' \simeq g'$。
:::

::: proof (定理的证明)
*第1步：这个类是良定义的。* 设$f$和$g$光滑且同伦，二者都以$y$为正则值，并在$y$处取相同的基。由@cor:trnv-smooth-homotopy，存在光滑同伦$F \colon [0, 1] \times M \to S^k$，并且我们可以使它取常值于$t$，并在$t = 0$附近和$t = 1$附近也是如此。在那里，$F$与$y$横截相交。由@thm:trnv-extension，我们在远离两端处改变$F$，使得$F$和$\partial F$处处与$y$横截相交。由@thm:trnv-preimage-boundary，$W = F^{-1}(y)$是紧致子流形，满足$\partial W = W \cap (\{0,1\} \times M)$。以$F$映到该基所得的框架来看，它是一个带框架配边。

两个正则值在$y$处相连，通过一组基的路径连接。沿$[0, 1] \times f^{-1}(y)$，该路径给出框架的同伦。最后设$y'$为另一个正则值。存在一条光滑路径$R_t$在$SO(k+1)$中，从单位映射到一个具有$R_1(y) = y'$的旋转。映射$f$与$R_1 \circ f$同伦，且$(R_1 \circ f)^{-1}(y') = f^{-1}(y)$在基$dR_1(b')$上具有相同的框架。因此，$f$在$y'$处给出$R_1 \circ f$在该点所对应的类，而这正是$f$在$y$处的类。

*步骤2. 满射。* $(S, v)$这一类来自映射 $f_{S,v}$。

*步骤3. 一一对应。* 设$f$和$g$是光滑映射，其带框架的纤维是同伦的。通过步骤1中的旋转，可使在$p$处的两个纤维以基$b$为基准。称它们为$(S_0, v)$和$(S_1, v')$，并设$(W, w)$是带框架的同伦。将$(-\infty, 0] \times S_0$和$[1, \infty) \times S_1$加到$W$上。所得结果$W^+$是$\mathbb{R} \times M$的一个无边界的带框架子流形。它不紧致，但它是闭集。我们可在某些$\mathbb{R} \times \mathbb{R}^K$中看到$\mathbb{R} \times M$。设$e_0 \colon \nu_{W^+} \to \mathbb{R} \times M$是一个管状区域，具有@thm:tubn-tubular的两个性质，设$\bar{w}_i(x)$是$w_i(x)$中垂直于$W^+$的部分，并设
$$ e \colon W^+ \times \mathbb{R}^k \to \mathbb{R} \times M , \qquad e(x, \mathbf{u}) = e_0 \Bigl( x , \ \pi \sum_{i=1}^{k} u_i \bar{w}_i(x) \Bigr) . $$
在紧集$W^+$之外是乘积，在那里向量场$\bar{w}_i$与$t$无关。因此它们的长度有界，于是$e$把$\{ |\mathbf{u}| \leq 1 \}$映到闭管状邻域中的一个闭集上。由性质2，这个像在$\mathbb{R} \times M$中是闭的。因此@eq:cobd-collapse-map给出光滑映射$G \colon \mathbb{R} \times M \to S^k$，满足$G^{-1}(p) = W^+$。由性质1，$e$关于$u_i$在$(x, \mathbf{0})$处的导数是$\pi \bar{w}_i(x)$，且$dc_{\mathbf{0}}$把标准基映到$\pi b$。因此$dG(w_i) = dG(\bar{w}_i) = b_i$。

限制条件$G_0$和$G_1$对$\{0\} \times M$与$\{1\} \times M$是同伦的。向量$w_i = v_i$在$t = 0$处与$\{0\} \times M$相切。因此$G_0$在$p$处有正则值，其带框架的纤维为$(S_0, v)$，与$f$相同。由于$df$和$dG_0$在$TS_0$上是$0$，它们在$S_0$的点上相等。由@lem:cobd-same-frame得$f \simeq G_0$，同样地，$g \simeq G_1$也成立。所以$f \simeq g$。
:::

对于$k > m$，两个集合各有一个元素。对于$k = m$，带框架的子流形是带符号的点的有限集，如果$M$是连通且定向的。由@thm:oint-hopf-degree，该类是这些符号的和，即度数。如果$M$连通且无定向，一个点可以沿一条闭路绕行，使其框架转一圈。此时只剩下点的个数模$2$。@exr:cobd-points针对$m \geq 2$，从本节的定理证明了这两种情形。

::: pitfall pit:cobd-frame (帧是数据的一部分。)
空集与$S^3$中的一个圆能否带框架协边，取决于圆的框架，而圆的图示无法显示这一点。另外，一个紧致的$W$满足$\partial W = S$并不足以得到$[S, v] = 0$。流形$W$必须位于$[0, 1] \times M$中，并且框架必须能延拓到它上面。
:::

## 霍普夫不变是一个链接数

设$n \geq 2$，设$f \colon S^{2n-1} \to S^n$。两个正则值的纤维是球面维度$2(n-1) + 1$中的维度$n - 1$的无交带状子流形。这是两个流形相链接的维度。G5 对$f$有另一个数值：在空间$C_f = S^n \cup_f D^{2n}$中，生成元$a \in H^n(C_f)$的平方为$a \smile a = H(f) \, b$（@def:cup-hopf-invariant）。这两个数值相等。

*在球面上的链接。* 设$K, L \subset S^{2n-1}$为维度$n - 1$的不相交的闭定向子流形。选取一个点$z$，位于两个流形之外，并选择一个保持定向的微分同胚$S^{2n-1} \setminus \{z\} \to \mathbb{R}^{2n-1}$，通过从$z$进行立体投影，必要时加入反射。设$\operatorname{lk}(K, L)$为这两个像的链接数（@def:oint-linking-number）。另一个点$z'$也会得到相同的数值。事实上，$K \cup L$的余维数为$n \geq 2$，因此根据@prop:trnv-complement，其补集中的路径可将$z$连续地移动到$z'$。沿着这条路径旋转投影，定义中的度数不变。同样地，若$K$和$L$移动但始终保持不相交，则$\operatorname{lk}(K, L)$也不会改变。

*生成元 $b$。* $b$的符号是人为选定的。我们将 $D^{2n}$作为 $\mathbb{R}^{2n}$的子集进行定向，并将 $S^{2n-1}$视为它的边界。我们选取的生成元 $b \in H^{2n}(C_f) \cong \mathbb{Z}$在细胞 $D^{2n}$上具有这种定向下的 $1$。

::: proposition prop:cobd-hopf-linking (霍普夫不变量计算链的数目。) {lean="none: Mathlib has no Hopf invariant and no linking number"}
设$n \geq 2$，设$f \colon S^{2n-1} \to S^n$光滑，且设$y \neq y'$为正则值。采用上述预像的定向与生成元$b$，
$$ H(f) = \operatorname{lk}\bigl( f^{-1}(y), f^{-1}(y') \bigr) . $$ {#eq:cobd-hopf-linking}
:::

因此，这个链接数是一个同伦不变量。证明如下：设$\omega$和$\omega'$是定义在$n$上的$S^n$形式，且其积分值为$1$。由于$H^n(S^{2n-1}) = 0$，存在一个定义在$S^{2n-1}$上的$(n-1)$形式$\alpha$，满足$d\alpha = f^*\omega$。设
$$ J(\omega, \omega') = \int_{S^{2n-1}} \alpha \wedge f^*\omega' . $$ {#eq:cobd-hopf-integral}
另一个$\alpha$的选择相差一个闭式表达，由于$H^{n-1}(S^{2n-1}) = 0$，该表达式是精确的。根据斯托克斯定理，积分值不变。

::: proof (第一步，积分是 $H(f)$)
一个流形而非$C_f$。我们需要微分形式，而$C_f$不是流形。对于一个大的$N$，令$S^{2n-1} \subset S^{N-1}$为标准球面，并将$S^{2n-1}$嵌入$S^n \times S^{N-1}$中，通过$x \mapsto (f(x), x)$实现。图像的法向丛是$f^*TS^n$加上一个秩为$N - 2n \geq 1$的平凡丛。丛$TS^n$加上一个平凡线丛是平凡的，因此法向丛是平凡的。于是我们可以沿着这个球面在$S^n \times D^N$上附加上一个索引为$2n$的柄。由@lem:hndl-core可知，结果$X$同伦等价于$S^n \times D^N$加上核心。将$D^N$收缩至其中心：这给出一个同伦等价$C_f \simeq X$，且在$S^n$上是$i(y) = (y, \mathbf{0})$的。在$D^{2n}$上，它是映射$\Psi$，具有$\Psi|_{S^{2n-1}} = i \circ f$。由@thm:trnv-whitney-approximation，我们取$\Psi$为光滑的，且在边界附近无变化，其在边界处是$(f(x/|x|), r(|x|) \, x)$，并带有函数$r$，该函数在$1$附近是$0$的。

*正方形。* 设$A$是$X$内部的一个闭$n$-形式，其类对应$a$。它的限制$\omega = i^*A$的积分为$1$；$\beta = \Psi^*A$是$D^{2n}$上的闭形式，在边界上$\beta = f^*\omega$。de Rham定理（@thm:drc-de-rham）把$a \smile a$变为$A \wedge A$。在$H_{2n}(C_f)$中，使$b$取值为$1$的生成元，是由胞腔$D^{2n}$和$S^n$中一个$2n$-链组成的闭链的类。次数为$2n$的形式在$S^n$上为$0$。因此$H(f) = \int_{D^{2n}} \beta \wedge \beta$。由于$D^{2n}$可缩，$\beta = d\hat\alpha$。于是$\beta \wedge \beta = d(\hat\alpha \wedge \beta)$，并由斯托克斯定理得$H(f) = J(\omega, \omega)$。

*其他形式。* 设$\omega_1 = \omega + d\xi$。则$\alpha + f^*\xi$属于$\omega_1$，且$\int f^*\xi \wedge f^*\omega' = \int f^*(\xi \wedge \omega') = 0$，因为次数$2n - 1$大于$n$。因此$J$不依赖于第一个形式。由斯托克斯定理，$J(\omega, \omega') = (-1)^n \int f^*\omega \wedge \alpha'$，其中$d\alpha' = f^*\omega'$，且$J(\omega', \omega)$只差一个仅依赖于$n$的符号。因此$J$也不依赖于第二个形式，且$J(\omega, \omega') = H(f)$对所有$\omega$、$\omega'$成立，其中积分为$1$。
:::

::: proof (第二步：这个积分是一个链接数)
设$K = f^{-1}(y)$，$K' = f^{-1}(y')$。若其中之一为空，则一个在其点的小圆盘外为$0$的形式，其拉回为$0$，且两边都是$0$。设二者都非空。取分别围绕$y$和$y'$的两个不交小圆盘$B$和$B'$，以及形式$\omega$和$\omega'$，它们在$B$和$B'$外为$0$。若$B'$小，则$f^{-1}(B')$是$K'$的管状邻域，其上$f$是到$B'$的投影（@thm:tubn-ehresmann）。因此$f^*\omega'$是$K'$的对偶形式，含义见第4.6节。在这个管状邻域上$d\alpha = f^*\omega = 0$。对该管状邻域应用@prop:oint-dual-form，并令$\alpha \wedge f^*\omega' = (-1)^{n(n-1)} f^*\omega' \wedge \alpha = f^*\omega' \wedge \alpha$，得
$$ J(\omega, \omega') = \int_{K'} \alpha . $$ {#eq:cobd-period}

*两个同态。* 设$E = S^{2n-1} \setminus f^{-1}(\operatorname{int} B)$，其中$f^{-1}(B)$是$K$的闭管。在$E$上，形式$\alpha$是闭的，所以$z \mapsto \int_z \alpha$是一个同态$H_{n-1}(E) \to \mathbb{R}$。与$K$的链接数是另一个同态。为看出这一点，去掉一点（这不改变$H_{n-1}(E)$），并设$\mu$是$S^{2n-2}$上积分为$1$的形式。链接数是映射$\psi \colon K \times L \to S^{2n-2}$的度数（@def:oint-linking-number），因此它是$\int_{K \times L} \psi^*\mu$；这是因为@lem:oint-degree-homology在$K \times L$的每个连通分支上都成立。如果我们先对$K$积分，在$K$的补集上会剩下一个闭的$(n-1)$次形式，它不依赖于$L$。所以$\operatorname{lk}(K, L)$就是这个形式在$L$上的积分。

*只需在小球面上检验。* 群$H_{n-1}(E)$由法向圆盘的边界$\partial D_j$生成，每个$K$的分支对应一个。要看清这一点，看$(S^{2n-1}, E)$的正合序列。由于$H_{n-1}(S^{2n-1}) = 0$，映射$H_n(S^{2n-1}, E) \to H_{n-1}(E)$是满射。由切除（@thm:exc-excision），第一个群是$H_n(K \times (D^n, S^{n-1})) \cong H_0(K)$，以法向圆盘的类为基。

*测试。* 设$D_j$是$K$中的一个法向圆盘，其定向使得$f \colon D_j \to B$保持定向。则$\int_{\partial D_j} \alpha = \int_{D_j} f^*\omega = 1$。圆盘$D_j$与$K$交于一点$x$，且由原像规则，先$T_xD_j$后$T_xK$给出球面的定向。所以@prop:oint-linking-bound给出$\operatorname{lk}(\partial D_j, K) = (-1)^n$。由@eq:oint-linking-swap得$\operatorname{lk}(K, \partial D_j) = (-1)^{n \cdot n} (-1)^n = 1$。这两个同态在生成元上一致，所以相等。对$K'$，这说明$\int_{K'} \alpha = \operatorname{lk}(K, K')$。
:::

当$n$为奇数时，两边都是$0$。$a$的平方等于它的相反数，且$\operatorname{lk}(K', K) = -\operatorname{lk}(K, K')$；而$S^n$的一个旋转交换$y$和$y'$。

::: example ex:cobd-hopf (霍普夫映射)
令$h \colon S^3 \to S^2 = \mathbb{C}P^1$，$h(z_1, z_2) = [z_1 : z_2]$，这是@eq:cup-hopf-map中的映射。纤维是圆周$\{ e^{i\theta} (z_1, z_2) \}$。设$\nu$是点$x \in S^3$处的外向向量。复直线$x$有正基$(\nu, i\nu)$。导数$dh$把$\mathbb{C}^2$中该直线的补集映到$T\mathbb{C}P^1$，并保持复定向。因此，先取法向空间、再取纤维，就给出纤维上的方向$i\nu$：它沿$\theta$增大的方向。

取$K = \{ z_2 = 0 \}$和$K' = \{ z_1 = 0 \}$。令$z_1 = x_1 + ix_2$和$z_2 = x_3 + ix_4$。从点$\mathbf{e}_4$出发的投影$(x_1, x_2, x_3)/(1 - x_4)$保持定向。它把$K$映到平面上的单位圆，逆时针方向。$K'$映到第三根轴，方向向上，且点$\mathbf{e}_4$位于$K'$上。把$K'$移到它附近的一个纤维上。其像是穿过单位圆盘一次的大圆，方向向上。所以$\operatorname{lk}(K, K') = 1$。这是@ex:oint-hopf-link的链环，其中另一个圆的方向相反，@fig:cobd-hopf展示了这一点。因此$H(h) = 1$，与@thm:cup-hopf-map一致：该胞腔是$\mathbb{C}P^2$的一部分，带有复定向，其中$a \smile a$是正生成元。
:::

::: figure fig:cobd-hopf {fig=g9-cobd-hopf width=0.8}
两个霍普夫映射的纤维在球极投影后的情形。纤维$K$是单位圆，围成平圆盘$D$。纤维$K'$向上穿过$D$一次。所以环绕数是$1$。
:::

## 从球面到低一维球面的映射

我们现在求出$n \geq 2$时所有映射$S^{n+1} \to S^n$的同伦类。由@thm:cobd-pontryagin，它们是带标架链环的类：在$S^{n+1}$中互不相交的圆周的并，每个圆周带有由$n$个向量组成的标架。G10 定义了群$\pi_m(S^k)$，并证明当$k \geq 2$时，它的元素是映射$S^m \to S^k$的同伦类。这个群中两个带标架链环的和，是先把它们移到两个互不相交的球里，再取并。我们用记号$\pi_{n+1}(S^n)$表示这种和下的类的集合。

*标架的转动。* 设$K$是带有正标架$v$的圆周，使得$(v, \text{tangent vector})$为正。回路$g \colon K \to SO(n)$给出新标架$v \cdot g$。$v \cdot g$的同伦类取决于$g$在$\pi_1(SO(n))$中的类。我们需要这个群。

::: lemma lem:cobd-rotations (旋转回路) {lean="none: Mathlib has no fundamental group of the rotation groups"}
$\pi_1(SO(2)) = \mathbb{Z}$，且当$n \geq 3$时$\pi_1(SO(n)) = \mathbb{Z}/2$。包含映射$SO(n) \to SO(n+1)$在$\pi_1$上是满射，当$n \geq 2$时如此，且当$n \geq 3$时为同构。所以平面内转一整圈生成这些群中的每一个。
:::

::: proof
$SO(2)$是圆周。由@prop:covr-so3，$\pi_1(SO(3)) = \mathbb{Z}/2$，且非平凡类是绕某条轴转一整圈。因此$\pi_1(SO(2)) \to \pi_1(SO(3))$是满射。

设$n \geq 3$，并令$q \colon SO(n+1) \to S^n$把$A$映到$A\mathbf{e}_{n+1}$。这是淹没，且$q^{-1}(\mathbf{e}_{n+1}) = SO(n)$。在$S^n \setminus \{-\mathbf{e}_{n+1}\}$上有光滑截面$\sigma$：令$\sigma(y)$是在$\mathbf{e}_{n+1}$和$y$所在平面内把$\mathbf{e}_{n+1}$转到$y$的旋转，并令$\sigma(\mathbf{e}_{n+1}) = I$。所以$(y, B) \mapsto \sigma(y)B$是从$(S^n \setminus \{-\mathbf{e}_{n+1}\}) \times SO(n)$到$SO(n+1) \setminus Z$的微分同胚，且$Z = q^{-1}(-\mathbf{e}_{n+1})$。第一个因子可缩，所以$SO(n) \to SO(n+1) \setminus Z$在$\pi_1$上是同构。$Z$的余维数是$n \geq 3$。由@prop:trnv-complement，$SO(n+1) \setminus Z \to SO(n+1)$在$\pi_1$上也是同构。
:::

*标架可从除一个以外的所有圆周延拓。* 设$P \subset [0, 1] \times S^{n+1}$是从链环$K$到链环$K'$的紧致定向曲面，两端为乘积。假设$P$的每个分支都与$K'$相交。那么*$K$的每个正标架都可延拓为$P$的标架*。由于$P$有定向，其法丛的正标架有意义。若$P$的某个分支不与$K$相交，就在它上面挖去一个小圆盘，并在那里任意取标架。由@prop:hndl-one-zero-handle，其余部分来自$K$的领圈，以及这些小圆盘的圆周，通过指标为$1$的柄得到。圆盘有法标架。在柄$D^1 \times D^1$上，标架在两个端点给定，又因$SO(n)$连通，故可延拓。所以带标架配边容易构造。我们用*平凡圆*$U$，即$S^{n+1}$中的一个正圆。

::: lemma lem:cobd-one-circle (一个圆就够了) {lean="none: Mathlib has no framed submanifolds"}
设$n \geq 2$。$S^{n+1}$中每个带标架链环都与平凡圆$U$带某个正标架的情形带标架配边。
:::

::: proof
从空链环到$U$有配边，它是$[0, 1] \times S^{n+1}$中的一个圆盘。所以设$K \neq \emptyset$。由关于标架的说明，我们需要定向曲面$P$，从$K$到$U$，使得每个分支与$U$相交。

设$n \geq 3$。令$P$是去掉若干开圆盘的球面，$K$的每个分支对应一个边界圆周，另有一个对应$U$。由于$S^{n+1}$单连通，这些圆周的包含映射可延拓为映射$P \to S^{n+1}$。再配合一个到$[0, 1]$的函数，它在远离$\partial P$处取值于$(0, 1)$，就得到到$[0, 1] \times S^{n+1}$的映射。我们使它在两端附近成为嵌入的乘积。令$P_0$为$P$去掉两个薄领圈。该映射把$P_0$映到$(0, 1) \times S^{n+1}$，后者是无边界流形，维数为$n + 2 \geq 5$。由@prop:trnv-discs及其关于两个领圈的第二部分，把映射在$P_0$上、远离$\partial P_0$处作小改动，就使它成为不与领圈相交的嵌入。

设$n = 2$。首先用一条带连接两个分支$K_1$和$K_2$。在$S^3$中取一条嵌入弧，从$K_1$到$K_2$，不再与$K$相交，并沿它取窄带。带的两端分别沿$K_1$和$K_2$，一端顺着方向，另一端逆着方向。我们可以让带绕弧转动，使两端都满足这一点。把带在层$\tfrac12$处加到$[0, \tfrac12] \times K$上。新的上边界是少一个分支的链环。经过有限次加带后，$K$是一个结。由@lem:hndl-seifert，该结在$S^3$中围成紧致定向曲面。令$F$是该曲面中以此边界为边界的分支，并从$F$中挖去一个小圆盘。它的边界是小圆周，可以移到$U$。令$t$是$F$其余部分上的函数，它从$K$上的$0$上升到小圆周上的$1$，且在两者附近都没有临界点。经过端部附近的修改使其为乘积后，点$(t(x), x)$构成曲面$P$。
:::

固定$U$的一个正标架$u_0$，它可延拓到$[0, 1] \times S^{n+1}$中以$\{0\} \times U$为边界的圆盘上。所以$(U, u_0)$属于常值映射。由引理，每个带标架链环都与某个回路$g$下的$(U, u_0 \cdot g)$带标架配边，且其类只依赖于$[g] \in \pi_1(SO(n))$。@fig:cobd-twist画出了前两个标架。

::: figure fig:cobd-twist {fig=g9-cobd-twist width=0.95}
空间中平凡圆的两个标架。我们只画出第一根向量$v_1$和它的端点的平行曲线$U^+$。(a) 曲线$U^+$与$U$不相扣，该圆属于常值映射。(b) 标架转一圈，$\operatorname{lk}(U, U^+) = 1$，该圆属于霍普夫映射。
:::

::: theorem thm:cobd-hopf-classes (从高一维球面出发的映射) {lean="none: Mathlib has no higher homotopy groups of spheres"}
1. $\pi_3(S^2) \cong \mathbb{Z}$，由霍普夫不变量。带标架链环$K$的类是环绕数$\operatorname{lk}(K, K^+)$，其中$K^+$是$K$沿$v_1$稍微平移所得。霍普夫映射是生成元。
2. 当$n \geq 3$时$\pi_{n+1}(S^n) \cong \mathbb{Z}/2$。非零的类是圆周$U$，其标架转一圈。
:::

::: proof (第一部分)
设$f \colon S^3 \to S^2$光滑，$K = f^{-1}(y)$带有标架$v$。当$y'$在$y$附近沿$b_1'$方向时，纤维$f^{-1}(y')$是$K^+$，在$K$的补集中至多差一个小移动，因为$f$是$K$附近一个管$K \times D^2$的投影。所以由@prop:cobd-hopf-linking，$H(f) = \operatorname{lk}(K, K^+)$。这个数只依赖于$f$的同伦类，因而只依赖于$K$的带标架配边类。

由@lem:cobd-one-circle，只需找出$(U, u_0 \cdot g_d)$的个数，其中$g_d$转$d$圈。当$d = 0$时它是$0$，因为常值映射有$H = 0$。若$v_1$多转$d$圈，平行曲线$U^+$在$U$周围的小环面内就多绕$U$$d$次。它在$H_1(S^3 \setminus U)$中的类改变$d$乘以绕$U$的小圆周。在@prop:cobd-hopf-linking的证明中我们看到，$\operatorname{lk}(U, \cdot)$是同态，在这个圆周上取值$\pm 1$。所以这个数是$\pm d$，适当选取圈数的符号后就是$d$。因此$H$是一一的，并取遍每个整数。对于互不相交的球中的两个链环，这些数相加，因为互不相交的球中的曲线环绕数为$0$。霍普夫映射有$H = 1$。
:::

对于$n \geq 3$，该引理最多留下两个类。要看出它们是不同的，我们需要一个不变量。设$K$是$S^{n+1}$中的一个有框链环。取球面上一个不在$K$上的点$\infty$，在$\mathbb{R}^{n+1} = S^{n+1} \setminus \{\infty\}$中观察$K$。在分支$K_j$的每一点上，标架$v$与切向量一起构成$\mathbb{R}^{n+1}$的一个正基。用格拉姆-施密特方法，它成为一个$SO(n+1)$中的矩阵。设$\delta_j \in \pi_1(SO(n+1)) = \mathbb{Z}/2$为这个环的类，并且
$$ \delta(K, v) = \sum_j (\delta_j + 1) \in \mathbb{Z}/2 . $$ {#eq:cobd-delta}
$K$的补集由@prop:trnv-complement知是连通的，因此点$\infty$的选择不起作用。为什么每个圆都有$1$？平面内圆的切向量自身转一圈，这一圈与标架无关。

::: proof (第二部分)
*数$\delta$是一个不变量。* 设$(P, w)$是从$(K, v)$到$(K', v')$的有框配边。设$P$的维数为$2 < n + 1$，则由@cor:msrd-dense可知，对于$P$的内部和$\partial P$，存在$S^{n+1}$中的一个点不在$P$的像中。我们取它作为点$\infty$。于是$P \subset [0, 1] \times \mathbb{R}^{n+1}$。$P$的闭分支不起作用。用标架定向其余部分。设$r$为边界圆的个数。有非空边界的曲面$P$有$TP$的一个正基$(a_1, a_2)$，即切丛的一个标架：它是一个带1-柄的圆盘，并且$SO(2)$是连通的。基$(w, a_1, a_2)$给出映射$P \to SO(n+2)$。在定向边界$\partial P$上，其各环的类之和为$0$。事实上，$\pi_1(SO(n+2))$是阿贝尔群，所以它是$H_1(SO(n+2))$，并且$[\partial P]$在$H_1(P)$中是$0$。

在边界圆上，比较$(a_1, a_2)$与$(o, \tau)$，即外法向量与切向量。设$\rho_j$为$(o, \tau)$相对于$(a_1, a_2)$的转数。基$(w, o, \tau)$与基$(w, a_1, a_2)$在平面内相差$\rho_j$转。在端点处，$o = \pm \partial_t$是常值。因此，$(w, o, \tau)$在$SO(n+2)$中的环是$(v, \tau)$在$SO(n+1)$中的环的像，相差一个基的常值变换。由@lem:cobd-rotations知它的类是$\delta_j$，而$\tau$的方向在$\mathbb{Z}/2$中不起作用。因此$\sum_j \delta_j = \sum_j \rho_j$模$2$。

*转数。* 给$P$的每个边界圆粘上一个圆盘。这样得到一个闭的定向曲面$\hat P$。场$o$在$\partial P$上延拓为$\hat P$上带有孤立零点的场：在每个圆盘内用场$-\mathbf{x}$延拓，在$P$上借助$(a_1, a_2)$和@thm:trnv-extension延拓。在每个圆盘内指标为$1$。在$P$中，指标之和是在基$(a_1, a_2)$下写出的$o$在$\partial P$上的度数，由@thm:oint-boundary可知。这就是$\sum_j \rho_j$。由@thm:oint-poincare-hopf知$r + \sum_j \rho_j = \chi(\hat P)$，而对闭的定向曲面这是偶数。因此$\sum_j (\delta_j + 1) = 0$。$K$和$K'$的各圆合起来给出$\mathbb{Z}/2$中的$\delta(K, v) + \delta(K', v') = 0$。

*两个类。* 常值映射有$\delta = 0$，所以$\delta(U, u_0) = 0$。如果标架多转一圈，则由@lem:cobd-rotations知$\delta_j$改变一个生成元。因此$\delta(U, u_0 \cdot g_1) = 1$。对于位于不相交球内的链环，$\delta$是可加的。
:::

::: example ex:cobd-two-turns (两圈可以消去)
在$S^4$中取圆$U$，它带有三个向量组成的标架，并转两圈。由定理知它有边界：在$[0, 1] \times S^4$中存在一个以该圆为边界的有框曲面。在$S^3$中这不对，因为在那里转数为$\operatorname{lk}(U, U^+) = 2$。第三个法向量提供了消去两圈的空间。本章的项目用一条带子来检验这一点。
:::

下一个群更难。映射$S^{n+2} \to S^n$是一个有框曲面，而当$n \geq 4$时，@exr:cobd-arf找到了判定它是否有边界的不变量。

::: check chk:cobd-framed
1. $S^3$中余维为$2$的有框子流形中，哪一个属于常值映射？举出一个空的和一个非空的。
2. 映射$f \colon S^3 \to S^2$有一个纤维，它有两个分支$K_1$、$K_2$，并且$\operatorname{lk}(K_1, K_2) = 1$。标架对两者给出$\operatorname{lk}(K_i, K_i^+) = -1$。$f$是否同伦于常值映射？
3. 平面$\mathbb{R}^2 \subset \mathbb{R}^4$中的一个圆周具有标架$(\mathbf{x}, \mathbf{e}_3, \mathbf{e}_4)$。求它的$\delta_1$和它的$\delta$。哪个圆盘解释了第二个数？
:::
