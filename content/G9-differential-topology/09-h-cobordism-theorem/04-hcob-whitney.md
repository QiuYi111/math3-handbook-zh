---
title: 惠特尼的技巧
---

纸上两条曲线相交于两点，它们之间围成一个类似透镜两面的小区域。你把其中一条曲线拉过这个区域，两个交点就消失了。@fig:hcob-disc展示了更高维度下两张曲面的相同情形。此时该区域变成一个维度为$2$的盘状区域，位于大空间中，而这两张曲面有许多方向并不在该区域内。我们何时仍能将一张曲面拉过这个盘？

::: figure fig:hcob-disc {fig=g9-hcob-disc width=1.0}
两张曲面交于$p$和$q$。图中$M$是一张曲面，$N$是一条曲线。(a) $M$中的弧$C$和$N$中的弧$C'$围出圆盘$D$。圆盘的其余部分与两张曲面都不相交。(b) $3$维的图会掩盖一个问题。圆盘可能还会在其他点穿过曲面。如果两张曲面的余维都至少为$3$，把圆盘稍微推一下就能去掉这些点。
:::

## 圆盘

设$P$为无边界的流形，$M$和$N$分别为维数为$r$和$s$的横截子流形，且满足$r + s = \dim P$。二者都是$P$的闭集，并在孤立点处相交。

::: definition def:hcob-whitney-disc (兰兰碟) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$p$和$q$是$M \cap N$上的两个点。设$C$是$M$中的一个嵌入弧，$C'$是$N$中的一个弧，两者均从$p$到$q$，且不包含$M \cap N$的其他点。$p$和$q$的一个**怀特尼盘**是光滑嵌入$g$的一个开邻域$O$，该邻域包含棱镜
$$ L = \{ (a, b) \in \mathbb{R}^2 : a^2 - 1 \leq b \leq 0 \} $$ {#eq:hcob-lens}
在$P$中，满足下列性质：它把$L$的下边$b = a^2 - 1$映到$C$，把上边$b = 0$映到$C'$。在$O$中，令$\gamma$为抛物线$b = a^2 - 1$，$\gamma'$为直线$b = 0$。则$g^{-1}(M) = \gamma$，$g^{-1}(N) = \gamma'$，并且$g$沿这两条曲线与$M$和$N$横截。
:::

$L$的两个角是$(-1, 0)$和$(1, 0)$，它们分别映到$p$和$q$。这里*沿$\gamma$横截*的意思是：$g$沿$\gamma$的横向与$M$不相切。

::: lemma lem:hcob-disc-exists (当存在一个威滕盘时) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$r \geq 2$，$s \geq 3$，且设$p$，$q$，$C$和$C'$如@def:hcob-whitney-disc所述。假设下列条件之一成立。

1. $r \geq 3$，以及沿着$C$前行再沿$C'$返回的环路，在$P$中是可缩的。
2. $P \setminus N$是单连通的。

于是存在$p$和$q$的一个惠特尼盘，其边为$C$和$C'$。
:::

::: proof
*思路。* 我们沿这两条弧作一条窄带。它的内边界是位于两张曲面之外的一个闭路。由假设，这个闭路可用一个圆盘填充，而一般位置使该圆盘成为嵌入。

*角点。* 在$p$附近，流形$M$和$N$分别是光滑映射到$\mathbb{R}^s$和$\mathbb{R}^r$的零点集；因为$M \pitchfork N$，这些映射合起来构成一个坐标卡。因此存在坐标$(x, y) \in \mathbb{R}^r \times \mathbb{R}^s$，满足$M = \{ y = 0 \}$和$N = \{ x = 0 \}$。经过对坐标$x$和坐标$y$的变换后，弧$C$成为$\mathbb{R}^r$第一个轴的正半轴，$C'$成为$\mathbb{R}^s$第一个轴的正半轴。由这两个轴张成的平面，坐标为$x_1$和$y_1$，在$p$附近包含这条带。在$q$处同样成立。在两个角点处，我们固定映射$(a, b) \mapsto (x_1, y_1) = (-b, \, b - a^2 + 1)$，其余坐标都取$0$。它的行列式为$-2a$，所以它在$(-1, 0)$处和$(1, 0)$处都是到该平面的局部微分同胚。它把$\gamma$映到直线$y_1 = 0$，把$\gamma'$映到直线$x_1 = 0$，把$L$映入象限$x_1, y_1 \geq 0$。我们分别用$\gamma$和$\gamma'$参数化$C$和$C'$，使这一点在角点附近成立。

*带。* 沿$C$选取光滑向量场$X$，使它处处不与$M$相切。在端点附近，它是$\partial/\partial b$在角点映射下的像，其中$y_1$分量为$1$。这样的场是存在的，因为$M$沿这段弧的法丛是平凡的，而且对$s \geq 2$来说$\mathbb{R}^s \setminus 0$是连通的。同样，沿$C'$选取向量场，使它不与$N$相切。这需要$r \geq 2$。存在光滑映射$g_0$，定义在$\partial L$的邻域上，取值于$P$，它在$\gamma$和$\gamma'$上取给定的值，沿这两条曲线的导数是给定的，并且在两个角点附近就是角点映射。构造它时，把定义在小片上的映射与单位分解以及@lem:trnv-retraction的收缩放在一起。在$\partial L$上，映射$g_0$是单射，它的导数也是单射，所以它在$\partial L$附近是嵌入。在$\gamma$的一点处，定义$M$的函数中有一个，与$g_0$复合后，其沿$\gamma$的导数不为$0$。它在这一点的零集附近是一条曲线。它包含$\gamma$和集合$g_0^{-1}(M)$，所以$g_0^{-1}(M) = \gamma$在此处成立。$C'$中远离$p$和$q$的点与$M$有一个距离。所以在$\partial L$的小邻域$O_1$上，$g_0^{-1}(M) = \gamma$成立，且$g_0^{-1}(N) = \gamma'$在此处成立。

*圆盘。* 设$L_1 \subset \operatorname{int} L$是稍小一些的光滑圆盘，$L \setminus \operatorname{int} L_1 \subset O_1$；设$L_0 \subset \operatorname{int} L_1$又稍小一些，也有$L \setminus \operatorname{int} L_0 \subset O_1$。闭路$g_0(\partial L_0)$在$P$中同伦于闭路$C \cup C'$，且不与$M \cup N$相交。在条件1下，它在$P$中可缩；在条件2下，在$P \setminus N$中可缩。因此存在连续映射$f$，定义在$O_1 \cup L_1$上，在$L_0$之外等于$g_0$，在第二种情形下还有$f(L_1) \cap N = \emptyset$。设$L_2$是$O_1 \cup L_1$中的光滑圆盘，内部包含$L$。在维数$r + s \geq 5$下，我们对$L_2$上的$f$应用@prop:trnv-discs。其证明只在某个截断函数不为$0$的地方修改映射。在任何紧集上，只要$f$，且该紧集包含边界的一个邻域，这个函数都可以取为$0$。我们让它在$L_2 \setminus \operatorname{int} L_1$上取$0$。于是得到嵌入$g$，它在$L_2 \setminus L_1$上等于$g_0$。在被修改的部分上，它避开给定的余维至少为$3$的子流形。在条件1下，取$M$和$N$，余维分别为$s$和$r$。在条件2下，只取$M$。在那里，$N$的余维可能是$2$，但$g$可以任意接近$f$，所以$g(L_1)$不与$N$相交。因此$g^{-1}(M) = \gamma$和$g^{-1}(N) = \gamma'$。
:::

## 符号

单靠圆盘还不够。我们还必须知道两张曲面朝哪些方向离开它。这是困难的部分，符号正是在这里起作用的。设$E = g^* TP / TO$为$g$在$O$上的法丛，秩为$r + s - 2$。沿$\gamma$，$M$的切空间在$E$中的像为$\xi$，秩为$r - 1$。沿$\gamma'$，$N$的切空间在$E$中的像为$\zeta$，秩为$s - 1$。在角点处有$E = \xi \oplus \zeta$。

::: lemma lem:hcob-bundle (星形集上的束) {lean="none: Mathlib has no statement that a vector bundle over a contractible base is trivial"}
设$L \subset \mathbb{R}^i$是紧致且关于$\mathbf{0}$星形的，设$E$是$O \times \mathbb{R}^K$在开集$O \supset L$上的光滑向量子丛。则$E$在$L$的邻域上具有光滑框架。
:::

::: proof
设$\pi_o$是$\mathbb{R}^K$在纤维$E_o$上的正交投影。它关于$o$光滑变化。由于$L$是紧致的，存在一个$m$，使得对所有接近$L$的$o$以及所有的$l < m$，都有$\| \pi_{o'} - \pi_{o''} \| < 1$，其中$o' = \frac{l}{m} o$且$o'' = \frac{l+1}{m} o$。若$\mathbf{e} \in E_{o'}$且$\pi_{o''}\mathbf{e} = \mathbf{0}$，则$|\mathbf{e}| = |(\pi_{o'} - \pi_{o''}) \mathbf{e}| < |\mathbf{e}|$除非$\mathbf{e} = \mathbf{0}$成立。因此$\pi_{o''} \colon E_{o'} \to E_{o''}$是同构映射。复合映射$\pi_o \circ \pi_{(m-1)o/m} \circ \dots \circ \pi_{o/m}$将$E_{\mathbf{0}}$的一个基映射到$E_o$的一个基，并且关于$o$光滑变化。
:::

下面的向量丛是平凡向量丛的子丛：将$P$嵌入$\mathbb{R}^K$，并用正交补代替商。透镜关于$(0, -\frac12)$是星形的，因为它是凸集。

::: lemma lem:hcob-frame (圆盘上的标架) {lean="none: Mathlib has no normal bundle of a submanifold"}
设$g$是一个 Whitney 圆盘，满足$r \geq 2$和$s \geq 3$。设$M$、$N$和$P$有定向，并且在$p$和$q$处的交数相反。那么，把$O$缩小之后，$E$有一个光滑标架$(\mathbf{v}_1, \dots, \mathbf{v}_{r-1}, \mathbf{w}_1, \dots, \mathbf{w}_{s-1})$，使得

- $\mathbf{v}_1, \dots, \mathbf{v}_{r-1}$沿$\gamma$张成$\xi$，并且
- $\mathbf{w}_1, \dots, \mathbf{w}_{s-1}$沿$\gamma'$张成$\zeta$。
:::

::: proof
*计划。* 我们在透镜的两侧定义$\mathbf{v}_i$。符号决定这两个定义能否在角$q$处相容。然后我们把$\mathbf{v}_i$延拓到透镜上，这里只需考虑维数。最后处理$\mathbf{w}_j$，它们不会造成麻烦。

*沿边。* 选取$\xi$沿$\gamma$的标架$\mathbf{v}$，以及$\zeta$沿$\gamma'$的标架$\mathbf{w}$，它们在角坐标卡中为常值。沿$\gamma'$，我们还需要$E$中$\zeta$的一个补空间$\xi'$，它在角附近等于$\xi$。这样的补空间存在：在每一点上，$E$到$\zeta$的投影构成一个凸集。因此，接近角的那些投影可以用单位分解延拓，而$\xi'$就是它的核。把标架$\mathbf{v}$从$p$沿$\gamma'$延拓为$\xi'$的标架$\mathbf{v}'$。现在，在$q$处，$\xi$有两个标架：沿$\gamma$得到的$\mathbf{v}$，以及沿$\gamma'$得到的$\mathbf{v}'$。

*符号。* 设$\dot{C}$和$\dot{C}'$分别是两条弧从$p$到$q$的速度。$TM$沿$C$的基$(\dot{C}, \mathbf{v})$和$TN$沿$C'$的基$(\dot{C}', \mathbf{w})$的定向都不变。因此，对某个固定的符号$\varepsilon$，
$$ I_p = \varepsilon \cdot \operatorname{or}( \dot{C}, \mathbf{v}, \dot{C}', \mathbf{w} )_p , \qquad I_q = \varepsilon \cdot \operatorname{or}( \dot{C}, \mathbf{v}, \dot{C}', \mathbf{w} )_q , $$ {#eq:hcob-corner-signs}
其中$\operatorname{or}$是$TP$的一个基的符号。我们把$\dot{C}'$移到第二个位置，这样两个角得到相同的因子。平面的定向与$P$的定向给出$E$的一个定向。在平面$(\dot{C}, \dot{C}')$中，$(-1, 0)$处是正基，由$\dot{C} = (1, -2)$和$\dot{C}' = (1, 0)$组成。在$(1, 0)$处是负基，由$\dot{C} = (1, 2)$和$\dot{C}' = (1, 0)$组成。所以
$$ I_p = - I_q \quad \Longleftrightarrow \quad \operatorname{or}(\mathbf{v}, \mathbf{w})_p = \operatorname{or}(\mathbf{v}, \mathbf{w})_q . $$ {#eq:hcob-sign-frame}
$E$的标架$(\mathbf{v}', \mathbf{w})$在整个$\gamma'$上有定义，所以它在两端有相同的定向。在$p$处它为$(\mathbf{v}, \mathbf{w})$。于是，当$\mathbf{v}$和$\mathbf{v}'$的符号相反时，它们在$\xi$中的$q$处有相同的定向。行列式为正的$(r-1) \times (r-1)$阶矩阵构成的群是道路连通的（@lem:tubn-gl）。所以我们可以改变$q$附近的$\mathbf{v}'$，直到它在该处等于$\mathbf{v}$。现在$\mathbf{v}$定义在$\partial L$上。它光滑延拓到$\partial L$的一个邻域，因为它在角坐标卡中是常值。

*$\mathbf{v}$的推广。* 由@lem:hcob-bundle可知，$E$在 Lens 上是平凡的。在平凡化中，$\mathbf{v}$是$r - 1$个线性无关向量构成的$\mathbb{R}^m$中的闭合曲线，$m = r + s - 2$。我们断言，$i$个线性无关向量构成的$\mathbb{R}^m$中的闭合曲线可延拓到盘$L$，当且仅当$m - i \geq 2$。这里$m - (r - 1) = s - 1 \geq 2$。证明通过$i$的归纳法进行。第一个向量是$\mathbb{R}^m \setminus 0$中的一个闭合曲线。由于$m \geq 3$，该空间是单连通的（@prop:fgrp-sphere），因此$\mathbf{v}_1$可无零点地延拓到$L$。$\mathbf{v}_1$的正交补是一个秩为$m - 1$的平凡丛，覆盖$L$。在$\partial L$上，$\mathbf{v}_2, \dots, \mathbf{v}_i$到它的投影是线性无关的，且由归纳法可知其可延拓至$m - 1 - (i - 1) \geq 2$。在$\partial L$上，$\mathbf{v}_j$与其投影之差是某个函数乘以$\mathbf{v}_1$，我们将此函数任意延拓到$L$。这样就完成了$\mathbf{v}_1, \dots, \mathbf{v}_i$的延拓。我们对稍小的盘进行上述操作，使得在$\partial L$附近延拓得到的函数是光滑的$\mathbf{v}$。再通过一个在$\partial L$附近不变的近似，使其在整个区域上光滑（@thm:trnv-whitney-approximation）。

*标架$\mathbf{w}$。* 沿$\gamma'$，空间$\zeta$是$\mathbf{v}$的张成空间的补空间。和前面一样，在每一点上，到$\mathbf{v}$的张成空间的投影构成一个凸集。所以在整个$L$上存在这个张成空间的补空间$\zeta^+$，在较小的$O$上也存在这样的补空间，并且它沿$\gamma'$等于$\zeta$。它是平凡丛，我们取它的一个标架。
:::

若符号相同，则在$q$处两个标架的定向相反，无论怎样选择圆盘都无法修正。这是必然的，因为符号之和在同痕下不变。

## 同痕

::: theorem thm:hcob-whitney-trick (Whitney 技巧) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$P$为无边界的定向流形。设$M$和$N$是横截相交的定向子流形，维数分别为$r \geq 2$和$s \geq 3$，作为子集是闭的，且$r + s = \dim P$。设$p$和$q$是$M \cap N$中的两点，它们的交数相反。设$C \subset M$和$C' \subset N$是从$p$到$q$的嵌入弧，它们不含$M \cap N$的其他点。假设

1. $r \geq 3$，并且环路$C \cup C'$在$P$中可缩，或者
2. $P \setminus N$是单连通的。

那么存在$P$的一个具有紧支集的环绕同痕$\Phi$，使得$\Phi_1(M)$与$N$横截相交，并且
$$ \Phi_1(M) \cap N = (M \cap N) \setminus \{ p, q \} . $$ {#eq:hcob-whitney}
它在$M \cap N$的其他点附近是常值。
:::

用这个同痕移动$M$，就是**Whitney 技巧**。

::: proof
*计划。* 我们取坐标，使两张片在圆盘内都是直的。在这个圆盘内，同痕是平面上一条曲线的运动，在其他方向上被衰减。

*圆盘附近的坐标。* 取一个从@lem:hcob-disc-exists出发的 Whitney 圆盘$g \colon O \to P$，以及@lem:hcob-frame的标架。我们想要一个从$O \times \{ |x| < \theta \} \times \{ |y| < \theta \}$到$P$的光滑嵌入$\Phi^{\circ}$，满足$x \in \mathbb{R}^{r-1}$和$y \in \mathbb{R}^{s-1}$。它应当满足$\Phi^\circ(o, 0, 0) = g(o)$以及
$$ (\Phi^\circ)^{-1}(M) = \{ (o, x, 0) : o \in \gamma \} , \qquad (\Phi^\circ)^{-1}(N) = \{ (o, 0, y) : o \in \gamma' \} . $$ {#eq:hcob-straight-sheets}
设$P \subseteq \mathbb{R}^K$，并设$\rho$、$\rho_M$和$\rho_N$分别是到$P$、$M$和$N$的光滑收缩（@lem:trnv-retraction）。把标架提升为$TP$中沿$g$的向量，在$\gamma$上取$\mathbf{v}_i \in TM$，在$\gamma'$上取$\mathbf{w}_j \in TN$。对$o \in \gamma$，令
$$ \mathbf{c}(o, x) = \rho_M\Bigl( g(o) + \sum x_i \mathbf{v}_i \Bigr) - \Bigl( g(o) + \sum x_i \mathbf{v}_i \Bigr) . $$ {#eq:hcob-correction}
它在$x = 0$处等于$\mathbf{0}$，并且在该处的导数是$0$，因为$\mathbf{v}_i$与$M$相切。用截断函数把$\mathbf{c}$光滑地延拓到整个$o \in O$上，使其在横跨$\gamma$的短线段上为常值。同样，$\rho_N$给出修正项$\mathbf{c}'(o, y)$，它在$o \in \gamma'$处取初始值。令
$$ \Phi^\circ(o, x, y) = \rho\Bigl( g(o) + \sum x_i \mathbf{v}_i(o) + \sum y_j \mathbf{w}_j(o) + \mathbf{c}(o, x) + \mathbf{c}'(o, y) \Bigr) . $$ {#eq:hcob-tube-map}
当$o \in \gamma$且$y = 0$时，括号中的点属于$M$，因为$\mathbf{c}'(o, 0) = \mathbf{0}$。当$o \in \gamma'$且$x = 0$时，它属于$N$。在$(o, 0, 0)$处，$\Phi^\circ$的导数是同构。所以把$O$取小，并对小的$\theta$，该映射是嵌入。集合$(\Phi^\circ)^{-1}(M)$的维数是$r$，并且包含维数相同的集合$\{ (o, x, 0) : o \in \gamma \}$。所以在$\gamma$附近，两者相等。在$\gamma$之外，圆盘与$M$有一段距离。因此，对小的$\theta$和更小的$O$，@eq:hcob-straight-sheets的第一个等式成立；第二个等式同理成立。

*平面内的运动。* 设$\kappa$是$O$中具有紧支集的光滑函数，满足：在$L$上$\kappa \geq 0$和$\kappa > 0$。设$G_t$是向量场$\kappa \, \partial/\partial b$的流，见@fig:hcob-model。它把$\gamma$的每个点向上移动，或者不动。满足$|a| \leq 1$的点从$L$出发。由于$\kappa$在$L$上有正的最小值，该点在时间$T$之前穿过直线$b = 0$，并且这个时间对所有这类点都相同。满足$|a| > 1$的点属于$\gamma$，它从一开始就有$b > 0$。所以$G_T(\gamma) \cap \gamma' = \emptyset$。

*在$P$中的运动。* 设$\chi \colon [0, \infty) \to [0, 1]$光滑，满足$\chi(0) = 1$，并且当$a \geq \theta^2/2$时$\chi(a) = 0$。定义
$$ \Phi_t\bigl( \Phi^\circ(o, x, y) \bigr) = \Phi^\circ\bigl( G_{t T \chi(|x|^2 + |y|^2)}(o) , x, y \bigr) , $$ {#eq:hcob-whitney-isotopy}
并设$\Phi_t$在$\Phi^\circ$的像之外为恒等映射。这是一个具有紧支集的环绕同痕。在像之外，$M$和$N$都不变。在像内部，$\Phi_1(M)$的点就是满足$o \in \gamma$的点$\Phi^\circ(G_{T\chi(|x|^2)}(o), x, 0)$。这样的点属于$N$，只有当$x = 0$且$G_T(o) \in \gamma'$，而这不会发生。在运动之前，$\Phi^\circ$的像从$M \cap N$起包含的是满足$x = 0$、$y = 0$和$o \in \gamma \cap \gamma'$的点，也就是$p$和$q$。所以@eq:hcob-whitney成立。该像是$D$的一个小邻域，所以$M \cap N$的其他点各有邻域不移动。
:::

::: figure fig:hcob-model {fig=g9-hcob-model width=1.0}
平面内的模型。(a) 曲线$\gamma$和$\gamma'$之间有透镜$L$，区域$\kappa \, \partial/\partial b$在虚线之外为$0$。(b) 流动将$\gamma$带过了直线$\gamma'$。在与$x \neq 0$平行的平面内，曲线$M$仍可能穿过直线$b = 0$。但其中$N$没有点。
:::

## 点的计数

::: corollary cor:hcob-whitney-count (尽可能少的点) {lean="none: Mathlib has no intersection numbers of submanifolds"}
在@thm:hcob-whitney-trick的情形下，设$M$和$N$紧致且连通。假设$P$单连通，且$r \geq 3$；或假设$P \setminus N$单连通。那么，$P$有一个具有紧支集的环境同痕，可将$M$移到一个子流形，它与$N$横截相交，且交点恰好为$|I(M, N)|$个。
:::

::: proof
如果点的个数多于$|I(M, N)|$，则其中有两个点符号相反。由于$r, s \geq 2$，去掉有限集合$M \cap N$中的其他点后，流形$M$和$N$仍连通。因此存在弧$C$和$C'$，如定理所述，我们取它们为光滑且嵌入的。定理移除了这两个点。条件不变，因为$N$的位置没有变。经过有限步后，所有点的符号都相同。
:::

::: example ex:hcob-s2-s3 (球面积中的三个点)
设$P = S^2 \times S^3$为维度为$5$的流形。用经度$\vartheta$和从北极量起的角$\tau \in [0, \pi]$来表示$S^2$中的点。对于$a \geq 0$，令
$$ f_a(\vartheta, \tau) = (\vartheta, m_a(\tau)) , \qquad m_a(\tau) = \tau + a \sin 2\tau , $$ {#eq:hcob-latitude}
一个光滑映射$S^2 \to S^2$，其中$a \leq 1$。设$x_0$是满足$\vartheta = 0$且$\tau = \frac{\pi}{2}$的点，并设$N = \{ x_0 \} \times S^3$。球面
$$ M_a = \{ (f_a(x), x) : x \in S^2 \} \subset S^2 \times S^3 , $$
其中$S^2$是$S^3$在第二个因子中的赤道，对每个$a$都是嵌入的，因为第二个坐标是单射。

*点。* $M_a \cap N$中的点同时属于$\vartheta = 0$和$m_a(\tau) = \frac{\pi}{2}$。对于$a = 1$，该方程的解为$\tau = \frac{\pi}{2}$和$\tau = \frac{\pi}{2} \pm u$，其中$\sin 2u = u$，$u \approx 0.948$。导数$m_1'(\tau) = 1 + 2\cos 2\tau$在中点处为$-1$，在另外两点处为正。因此，在适当的取向下，符号依次为$+$、$-$、$+$。

*圆盘。* 设$C$为$M_1$中满足$\vartheta = 0$且$\frac{\pi}{2} \leq \tau \leq \frac{\pi}{2} + u$的部分。它连接符号为$-$的点和符号为$+$的点。设$C' \subset N$为第二坐标相同的弧。满足$((0, b), (0, \tau))$、$\frac{\pi}{2} \leq \tau \leq \frac{\pi}{2} + u$且$m_1(\tau) \leq b \leq \frac{\pi}{2}$的点构成一个圆盘$D$，位于$C$和$C'$之间。第二坐标表明，$D$与$M_1$只交于$C$；第一坐标表明，它与$N$只交于$C'$。所以$D$是怀特尼圆盘。$N$的补集与$\mathbb{R}^2 \times S^3$微分同胚，且单连通。这是@thm:hcob-whitney-trick的条件2，其中$r = 2$且$s = 3$。

*同痕。* 这里也立即看到一个同痕：令$a$从$1$变到$0$。对于$a < \frac12$，函数$m_a$递增，且$M_a$与$N$交于一点。在$a = \frac12$时，三个点重合。
:::

## 技巧到此为止

在维度$r + s = 4$且$r = s = 2$时，这三个步骤都失效。维度为$4$的流形中的圆盘一般有自交点，微小移动不能消除它们。圆盘还与曲面$M$和$N$有更多交点。标架$\mathbf{v}$是$\mathbb{R}^2$中单向量构成的圈，它只有在缠绕数为$0$时才能延拓到圆盘上。在维度$5$及以上时，这三个步骤才有余地。

::: pitfall pit:hcob-isotopy-of-one (哪张纸在移动？)
该同痕移动$M$，保持$N$不动。如果还有其他子流形是$M$不能穿过的，定理对它们不作说明。下一节中，一个柄的附着球越过带球移动，可能撞上其他附着球。解决办法是用同一个环境同痕移动所有球。
:::

::: check chk:hcob-whitney
1. 在证明@lem:hcob-disc-exists的过程中，维度$5$出现在哪一步，以及$M$的余维数$3$出现在哪一步？
2. 设$r = 2$和$s = 3$。$\xi$和$\zeta$的秩是多少？必须延拓到圆盘上的向量有多少个？
3. 在@fig:hcob-model(b)中，平行平面内的曲线仍穿过该直线。为什么这不是$\Phi_1(M)$与$N$的交点？
4. 圆盘在没有此条件时也存在，为什么定理还需要符号相反？
:::
