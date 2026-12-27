---
title: 柄
---

本节中，$W$是一个$n$维流形，其边界紧致，并且$0 \leq \lambda \leq n$。我们用$x$表示$D^\lambda$中的点，用$y$表示$D^{n-\lambda}$中的点。砖块沿一个光滑嵌入粘合。
$$ \varphi \colon S^{\lambda-1} \times D^{n-\lambda} \to \partial W , \qquad A = \varphi(S^{\lambda-1} \times D^{n-\lambda}) , \qquad C = \varphi(S^{\lambda-1} \times S^{n-\lambda-1}) . $$ {#eq:hndl-attaching-map}
作为空间，$W \cup_\varphi (D^\lambda \times D^{n-\lambda})$是$W$与砖块的不交并，其中每个满足$|x| = 1$的点$(x, y)$与$\varphi(x, y)$等同。

## 沿一条边粘合

@prop:tubn-gluing沿边界的整个连通分支粘合。这里$A$只是$\partial W$的一部分，带有边$C$。在$C$的一点处，$W$的光滑边界与砖块的角相遇，如@fig:hndl-corner所示。在平面截面上，$W$在该处的角是$\pi$，而砖块的角是$\pi/2$。因此二者之合的角度为$3\pi/2$。我们将这个角压到$\pi$，方法与@prop:tubn-corners将角$\pi/2$张开到$\pi$相同。

::: figure fig:hndl-corner {fig=g9-hndl-corner width=0.95}
在$C$的某点附近的平面截面。(a) 流形$W$是集合$s \leq 0$，砖块是集合$s \geq 0$，$t \leq 0$。它们沿边$A$相接，其中$s = 0$和$t \leq 0$。并集的边界有一个角为$3\pi/2$的角点。(b) 在映射$e$下的像，它把角度$\psi$乘以$2/3$。细曲线是@eq:hndl-height的高度$h_0$的等值线。
:::

*坐标。* 在砖块上，我们使用$s = 1 - |x|^2$和$t = |y|^2 - 1$。对于$u \in S^{\lambda-1}$和$w \in S^{n-\lambda-1}$，点
$$ \bigl( \sqrt{1 - s} \, u, \ \sqrt{1 + t} \, w \bigr) , \qquad 0 \leq s < 1 , \quad -1 < t \leq 0 , $$ {#eq:hndl-brick-coordinates}
的角坐标是$(u, w, s, t)$。边$S^{\lambda-1} \times D^{n-\lambda}$是$s = 0$，而$s \mapsto (\sqrt{1-s}\, u, y)$是这条边在砖块中的一个领，且在边的附近也适用。

在$W$上选取一个领口$\kappa \colon \partial W \times [0, 1) \to W$（@thm:tubn-collar），以及边的一条管状邻域$\tau \colon C \times (-\beta, \beta) \to \partial W$，它延拓了$A$的坐标$t$：
$$ \tau\bigl( \varphi(u, w), t \bigr) = \varphi\bigl( u, \sqrt{1 + t} \, w \bigr) \qquad \text{for } t \leq 0 . $$ {#eq:hndl-edge-tube}
这样的$\tau$存在。将紧致流形$\partial W$嵌入到空间$\mathbb{R}^N$（@prop:pou-compact-embedding）中。嵌入$\varphi$在边界处是光滑的，因此可延拓为$S^{\lambda-1} \times \{ |y| < 1 + \beta' \}$到$\mathbb{R}^N$的光滑映射。当$\beta'$足够小时，@lem:trnv-retraction的光滑收缩会将其值拉回$\partial W$。当$\beta'$足够小时，新映射是嵌入，因为它在紧致集上是一一对应的，并且该区域上的导数可逆。

*坐标图。* 并集$Z = W \cup_\varphi (D^\lambda \times D^{n-\lambda})$有三种坐标图。

1. $W \setminus A$的坐标图，以及远离$s = 0$和角点的砖块的坐标图。
2. 沿开边$A \setminus C$，双领口如@eq:tubn-bicollar所示：当$s \leq 0$时用$(\varphi(u, y), s) \mapsto \kappa(\varphi(u, y), -s)$，当$s \geq 0$时用砖块中的点$(\sqrt{1 - s}\, u, y)$。
3. 沿边$C$，令$L = \{ (s, t) : s \leq 0 \text{ or } t \leq 0 \}$。映射
$$ G(c, s, t) = \kappa(\tau(c, t), -s) \ \text{ for } s \leq 0 , \qquad G(c, s, t) = \bigl( \sqrt{1-s} \, u, \sqrt{1+t} \, w \bigr) \ \text{ for } s \geq 0 , t \leq 0 , $$ {#eq:hndl-edge-chart}
其中$c = \varphi(u, w)$，是从$C \times \{(0, 0)\}$在$C \times L$中的一个邻域到$C$在$Z$中的一个邻域的同胚。由@eq:hndl-edge-tube，两个公式在$s = 0$处一致。用$0 \leq \psi \leq 3\pi/2$表示$(s, t) = (-\rho \sin \psi, \rho \cos \psi)$。该坐标图是从$G$反向映射，然后
$$ e(s, t) = \bigl( \rho \cos \tfrac{2\psi}{3} , \ \rho \sin \tfrac{2\psi}{3} \bigr) , $$ {#eq:hndl-press}
一个从$L$到闭上半平面的同胚。

::: lemma lem:hndl-side (沿一条边粘合) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
1. 这些坐标图在$Z$上构成一个光滑结构，$Z$是一个带边界的$n$维流形。
$$ \partial Z = \bigl( \partial W \setminus \varphi(S^{\lambda-1} \times \operatorname{int} D^{n-\lambda}) \bigr) \cup \bigl( D^\lambda \times S^{n-\lambda-1} \bigr) . $$ {#eq:hndl-new-boundary}
两部分沿$C$粘合，如@prop:tubn-gluing所示。在$C$之外，$W$和砖块都是有边界的$Z$的光滑子流形。
2. 对$(\kappa, \tau)$的两种选择以及$A$的一个邻域$U$，存在同胚$\Theta \colon Z \to Z$，它把第一种结构映到第二种结构，是微分同胚。它在砖块上以及$U$之外是恒等映射，并把$W$映到$W$。
3. 若$\alpha \colon W \to W'$是微分同胚，则$W \cup_\varphi (D^\lambda \times D^{n-\lambda}) \cong W' \cup_{\alpha\varphi} (D^\lambda \times D^{n-\lambda})$，由$\alpha$在$W$上的作用加上砖块上的恒等映射给出，其中适当选取$(\kappa, \tau)$在$W'$上。
4. 若$\varphi_0$和$\varphi_1$是同痕嵌入，则两个结果微分同胚，同胚映射在砖块上及$\partial W$的给定邻域之外是恒等映射，并把$W$映到$W$。
5. 设$W$和砖块都有定向。则$Z$有一个定向，它同时限制到两者，当且仅当$\varphi$保持该定向，其中$S^{\lambda-1} \times D^{n-\lambda}$作为砖块边界的一部分来定向。
:::

::: proof
*第一部分。* 去掉$C$。则$A \setminus C$是$W \setminus C$边界的一些分支之并，砖块的开侧也同样如此。因此@prop:tubn-gluing适用于$W \setminus C$以及去掉角点的砖块：$Z \setminus C$是豪斯多夫且第二可数的，图1和图2构成一个光滑结构。在$G$与第二种图相交的点处，我们在$0$附近有$s$，且有$t < 0$。在那里$G$是双领口，用$A$的坐标$(u, w, t)$写出。在$G$与$W \setminus A$或砖块相交处，它到其像上是微分同胚，且$e$在$\rho = 0$之外成立。因此第三种图与其他图相容。现在令$p \in C$和$q \neq p$。若$q \in C$，图$G$给出不相交的邻域。若$q \notin C$，取$L$中$(0, 0)$的一个小紧邻域$L_0$，满足$q \notin G(C \times L_0)$。这个集合是$p$的一个邻域。它是紧的，且它在$W$中和砖块中的部分在那里是闭的。因此它在$Z$中是闭的，其补集是$q$的一个邻域。

边界点是满足$\psi = 0$的点、满足$\psi = 3\pi/2$的点，以及两个边界上远离$A$的点。在$C$处的坐标图中，边界是坐标$\rho = t$取在$\partial W$一侧、坐标$-\rho = -s$取在$D^\lambda \times S^{n-\lambda-1}$一侧的那条线。这就是双领口@eq:tubn-bicollar，对应$C$的领口$\tau$和领口$s \mapsto (\sqrt{1-s}\, u, w)$。

*第二部分，不同的领口。* 令$\tau$不变，令$\kappa$、$\kappa'$是两个领口。@thm:tubn-collar的第二部分给出$W$上的微分同胚$\Phi_r$，它们固定$\partial W$中的点，从恒等映射开始，并在$\partial W$附近满足$\Phi_1 \circ \kappa = \kappa'$。它们是某个依赖于时间的向量场的流。将该向量场乘以一个在$U$中紧支撑、在$A$附近等于$1$的函数。$A$中的点保持不动，因此在$A$附近新流仍满足$\Phi_1 \circ \kappa = \kappa'$。令$\Theta = \Phi_1$在$W$上成立，并在砖块上取恒等映射。在两种结构的图2和图3中，$\Theta$在$A$附近是恒等映射，因此它是微分同胚。

*第二部分，不同的管状邻域。* 令$\kappa$不变，令$\tau$、$\tau'$是两个管状邻域。在$C \times \{0\}$附近可以写出$\tau'^{-1} \circ \tau = (p, q)$。对$t \leq 0$，这是恒等映射。所以$p(c, 0) = c$和$\frac{\partial q}{\partial t}(c, 0) = 1$，因为该导数可以从$t \leq 0$一侧算出。由@lem:tubn-microscope，映射
$$ f_r(c, t) = \bigl( p(c, rt), \tfrac1r q(c, rt) \bigr) \quad (0 < r \leq 1) , \qquad f_0 = \mathrm{id} $$ {#eq:hndl-edge-microscope}
在$(c, t, r)$上光滑，当$t$很小时是嵌入，且它们在$t \leq 0$上是恒等映射。$\tau' \circ f_r$的速度是$\partial W$中靠近$C$的一个场，它在$A$上为零。将它按$0$延拓到$A$上，并乘以一个在$C$附近等于$1$、支集在$C$附近的函数。它的流$\Psi_r$在$A$上是恒等映射，并满足$\Psi_1 \circ \tau' = \tau$在$C$附近成立。把它延拓到$W$：令$\Theta(\kappa(p, s)) = \kappa(\Psi_{\chi(s)}(p), s)$，其中$\chi$光滑，它在$s = 0$附近等于$1$，在$s \geq \delta$上等于$0$，并令$\Theta$在其他地方为恒等映射。在$\partial W$附近，这个$\Theta$与$\kappa$可交换，而在砖块上是恒等映射。所以它是从$(\kappa, \tau')$的结构到$(\kappa, \tau)$的结构的微分同胚。

*第三部分。* 取$\kappa' = \alpha \circ \kappa \circ (\alpha^{-1} \times \mathrm{id})$和$\tau' = \alpha \circ \tau \circ (\alpha^{-1} \times \mathrm{id})$。则该映射在所有坐标图中都是恒等映射。

*第四部分。* 由流形$\partial W$中的@thm:tubn-isotopy-extension，存在$\partial W$的环境同痕$\Phi$，满足$\Phi_1 \circ \varphi_0 = \varphi_1$。把映射$\alpha(\kappa(p, s)) = \kappa(\Phi_{\chi(s)}(p), s)$按恒等映射延拓，得到$W$的微分同胚，对应$\alpha \circ \varphi_0 = \varphi_1$。对$W' = W$用第3部分，然后用第2部分。

*第五部分。* 对$Z \setminus C$，结论就是@prop:tubn-gluing的第4部分。$Z \setminus C$的定向可延拓到$C$：在$C$某点处的坐标图中，边的余维是$2$，所以去掉边的小半球是连通的。它的定向是该坐标图的定向或相反定向，两者都可延拓。
:::

该引理同样适用于有限多个砖块，只要它们的边$A_1, \dots, A_k$互不相交，且$\lambda$的值可能不同。由于第2部分只需$A_i$附近的点，逐个粘合与同时粘合没有区别。若$C$为空，即$\lambda = n$，则只需要图1和图2。

关于反射与旋转的两个事实立即得出。对$P \in \mathrm{O}(\lambda)$和$Q \in \mathrm{O}(n - \lambda)$，映射$\varphi$和$\varphi \circ (P \times Q)$给出微分同胚的结果：在$W$上用恒等映射，在砖块上用$P \times Q$。函数$s$和$t$在$P \times Q$下不变。

## 定义

::: definition def:hndl-handle (柄、核心、余核) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$W$是带紧边界的$n$维流形，设$\varphi$是@eq:hndl-attaching-map中的粘附映射。我们说，带@lem:hndl-side的结构的$W \cup_\varphi (D^\lambda \times D^{n-\lambda})$是由$W$粘附一个**指标为$\lambda$的柄**，或一个$\lambda$柄而得到的。在柄$h = D^\lambda \times D^{n-\lambda}$中，

- *核心*是$D^\lambda \times 0$，*余核*是$0 \times D^{n-\lambda}$；
- **粘附球面**是核心的边界$\varphi(S^{\lambda-1} \times 0)$，它位于$\partial W$中；
- **带球面**是余核的边界$0 \times S^{n-\lambda-1}$，它位于新边界中。
:::

@fig:hndl-parts展示了各部分。有两种情形需要单独看。对$\lambda = 0$，粘附球面为空，$W \cup h$是$W$与一个球的互不相交的并。它的带球面就是整个球面$S^{n-1}$。对$\lambda = n$，核心是整个柄，带球面为空，而$\partial W$的若干分支之并若是一个球面$S^{n-1}$，则它就是一个带一个球的闭集。

::: figure fig:hndl-parts {fig=g9-hndl-parts width=0.9}
$3$维中的一个1柄和$3$维中的一个2柄，标出了核心、余核、粘附球面和带球面。在（a）中，粘附球面是两个点，带球面是一个圆。在（b）中正好相反。
:::

同伦型只看到核心。

::: lemma lem:hndl-core (一个柄收缩到它的核心) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$D = D^\lambda \times 0$是核心。则$W \cup D$是$W \cup_\varphi h$的形变收缩。所以在同伦意义下，粘附一个$\lambda$柄就是沿映射$\varphi|_{S^{\lambda-1} \times 0}$粘附一个$\lambda$维胞腔。
:::

::: proof
集合$D^\lambda \times \{0\} \cup S^{\lambda-1} \times [0, 1]$是$D^\lambda \times [0, 1]$的形变收缩：将$(0, 2)$发出的射线上的每个点沿该射线移动。设$r_a(x, b) = (\xi_a(x, b), \eta_a(x, b))$为此形变。对$w \in S^{n-\lambda-1}$和$b \in [0, 1]$，令$R_a(x, bw) = (\xi_a(x, b), \eta_a(x, b) w)$。点$(x, 0)$保持不动，因此$R_a$在$b = 0$处有定义且连续。将柄形变为核心与$S^{\lambda-1} \times D^{n-\lambda}$侧的并集，并保持该并集上的每一点不动。再将其延拓为$W$上的恒等映射。
:::

## 流形内的柄

有时一个柄已经位于某个流形中，我们想说明该流形是由一个更小的流形附上这个柄得到的。以下引理说明这一点：它用一个从各处都指向外侧的向量场代替了角点。

::: lemma lem:hndl-recognition (识别一个柄) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$X$是无边界的$n$维流形，设$W \subseteq Y$是$X$的闭子集，且是$n$维的带紧致边界的子流形。设$h$是将$D^\lambda \times D^{n-\lambda}$在$\mathbb{R}^n$中的一个开邻域$O$嵌入到$X$中的嵌入。
$$ h^{-1}(W) = \{ (x, y) \in O : |x| \geq 1 \} , \qquad Z = W \cup h(D^\lambda \times D^{n-\lambda}) \subseteq Y \setminus \partial Y . $$ {#eq:hndl-inside}
设$K = \overline{Y \setminus Z}$紧致。假设在$K$的某邻域上，光滑向量场$\eta$与光滑函数$g$满足$\eta g > 0$。再假设$\eta$沿$W$指向$\partial W \cap K$的外侧，沿$Y$指向$\partial Y$的外侧，并且沿$h(D^\lambda \times S^{n-\lambda-1})$指向柄的外侧，即$|y|$沿$\eta$增大。于是
$$ Y \cong W \cup_\varphi (D^\lambda \times D^{n-\lambda}) , \qquad \varphi = h|_{S^{\lambda-1} \times D^{n-\lambda}} , $$
该微分同胚在给定的$K$的某邻域之外是恒等映射。对有限多个像互不相交的柄（指数也可不同），同样成立。若$W$与$Y$有共同的边界分支，且这些分支不碰到$K$或这些柄，也成立。
:::

::: proof
证明分三步。在边缘之外，$Z$上的抽象结构就是$X$的结构。在$\partial Z$附近，高度函数的一个水平集在$X$内部围出一个与$Z$光滑同胚的图形。$\eta$的流填满缺口，直至$\partial Y$。我们把$h(O)$的点写成$O$的点。

*第一步.* 在$A$侧附近的邻域上，函数$s = 1 - |x|^2$和$t = |y|^2 - 1$定义在$X$中，在那里$W$就是集合$s \leq 0$。选取$\partial W$的领状邻域$\kappa$，使其满足：对$u \in S^{\lambda-1}$、$|y| < 1 + \beta$和小的$s$，有$\kappa(h(u, y), s) = h(\sqrt{1 + s}\, u, y)$。它来自$W$上某个向量场的流，该场沿$\partial W$指向内侧，并在$A$附近有指定值。选取$\tau(h(u, w), t) = h(u, \sqrt{1 + t}\, w)$。于是双领状邻域与@eq:hndl-edge-chart的映射$G$在极坐标下为$h$。所以在$Z \setminus C$上，@lem:hndl-side的结构就是$X$的结构。我们记$Z_e$为$Z$赋予引理中的结构。

*第二步.* 在@eq:hndl-press所表示的半平面中，第二个坐标就是高度。把它看作$L$上的函数，它是
$$ h_0(s, t) = \rho \sin \tfrac{2\psi}{3} , \qquad (s, t) = (-\rho \sin\psi, \rho\cos\psi) . $$ {#eq:hndl-height}
它在$Z_e$上靠近$C$处光滑，在$\partial Z$上等于$0$且内部为正，并且在$Z_e$上微分不等于$0$。对$\rho > 0$，它对$X$的结构也光滑，并且在$\theta = \psi/3$下，用极坐标计算可得
$$ \frac{\partial h_0}{\partial s} = -\sin 2\theta \sin 3\theta - \tfrac23 \cos 2\theta \cos 3\theta = - \tfrac16 \bigl( 5 \cos \theta - \cos 5\theta \bigr) . $$ {#eq:hndl-height-derivative}
这里 $0 \leq \theta \leq \pi/2$。设 $\theta' = \pi/2 - \theta$。则 $\cos\theta = \sin\theta'$ 和 $\cos 5\theta = \sin 5\theta'$。由于 $|\sin 5\theta'| \leq 5 \sin\theta'$，仅当 $\theta' = 0$ 时取等号，导数在 $\psi < 3\pi/2$ 和 $0$ 处为负，在 $\psi = 3\pi/2$ 处为正。反射 $\psi \mapsto 3\pi/2 - \psi$ 交换了 $s$ 和 $t$，并保持 $h_0$。因此 $\partial h_0/\partial t$ 在 $\psi > 0$ 和 $0$ 处为负，在 $\psi = 0$ 处为正。场 $\eta$ 指向 $W$ 以及把手外部，所以在 $\eta s > 0$ 和 $\eta t > 0$ 靠近 $C$。因此 $\eta h_0 < 0$ 在靠近 $C$ 处，位于 $C$ 外部。

在$\partial Z$的其他点上，一个在$\partial Z$上等于$0$、在$Z$内部为正且没有临界点的函数，沿$\eta$的导数为负。用单位分解，由这些函数和$h_0$可得$Z_e$上$\partial Z$附近的光滑函数$H$，它在$C$附近等于$h_0$。它在$\partial Z$上等于$0$且内部为正，沿$\partial Z$有$dH \neq 0$，沿$\partial Z \setminus C$有$\eta H < 0$。由于$\partial Z$紧致，存在$\delta > 0$，使得在$\{ 0 \leq H \leq \delta \}$上对$Z_e$的结构有$dH \neq 0$，且在$C$之外有$\eta H < 0$。令$Z_\delta$为$Z$去掉$\{ H < \delta \}$。它不交$C$，因此是$X$的带边子流形，并且$\eta$从它指向外侧。在$Z_e$中，集合$\{ H \leq \delta \}$是乘积$\partial Z \times [0, \delta]$与@thm:mrse-regular-interval的乘积，对应函数$-H$。把稍大的领状邻域$\partial Z \times [0, 2\delta']$压到它的$\partial Z \times [\delta, 2\delta']$部分上。这是一个微分同胚$Z_e \cong Z_\delta$，它在$\partial Z$之外是恒等映射。

*第三步.* 令$K_\delta = \overline{Y \setminus Z_\delta}$，其中$\delta$足够小，使得$\eta$和$g$在它附近有定义且$\eta g > 0$成立。它是紧致的。从$K_\delta$的一点出发，沿$\eta$的流线反向追踪。沿流线$g$下降，其速度在$K_\delta$上有正的下界，所以流线在有限时间内离开$K_\delta$。它不能从$\partial Y$离开，因为$\eta$指向外侧。所以它经由$\partial Z_\delta$进入$Z_\delta$。同样，从$\partial Z_\delta$出发的每条流线都向前到达$\partial Y$，所用时间$T > 0$是光滑的，因为流线横截于$\partial Y$。已经进入$K_\delta$的流线不会再回到$Z_\delta$，因为$\eta$指向$Z_\delta$的外侧。因此$(q, r) \mapsto \theta_{rT(q)}(q)$连同$\eta$的流$\theta$，是从$\partial Z_\delta \times [0, 1]$到$K_\delta$的微分同胚，并可延拓到小的负$r$。把$(-\varepsilon, 1]$压到$(-\varepsilon, 0]$上，就得到$Y \cong Z_\delta$。
:::

在这个证明的第二步中，我们可以在$C$的一个小邻域之外，沿$\eta$的流线压缩。于是除$C$附近外，该微分同胚沿$\eta$的流线移动点。特别地，$\partial Z$中的腰球面沿流线移动到$\partial Y$中的一个球面。

::: example ex:hndl-ball-pair (一个球和一个管不改变任何东西)
设$W$是带紧致边界的$n$维流形，$n \geq 1$。先给$W$附上一个0柄$B$，再附上一个连接$\partial W$和$\partial B$的1柄。所得流形与$W$微分同胚。

*标准形式.* 设1柄沿$\varphi$附着，其中$\varphi(-1, \cdot) \colon D^{n-1} \to \partial W$和$\varphi(1, \cdot) \colon D^{n-1} \to \partial B = S^{n-1}$成立。第一个映射可延拓为更大圆盘的嵌入，因此我们可以在$\partial W$的一个开部分上选取坐标$v \in \mathbb{R}^{n-1}$、$|v| < 5$，使得$\varphi(-1, y) = \tfrac12 y$成立。第二个映射在经过$S^{n-1}$的同痕与$B$的一个反射后，就是映射$y \mapsto (\tfrac12 y, -\sqrt{1 - |y|^2/4})$，它由@thm:tubn-disc映入单位球面的南半球。对$n = 1$，球面$S^0$只有两个点，一个反射就够了。由@lem:hndl-side，这些变化无关紧要。

*图示.* 把外领状邻域$\partial W \times [0, 5]$粘到$W$上，所得流形记为$Y$。于是$Y \cong W$。在坐标$(v, a)$中，设$|v| < 5$和$0 \leq a \leq 5$，令$B$为以$(0, 3)$为中心、半径为$1$的球，并令1柄$h$为从$a = 0$竖直向上到该球的圆管$|v| \leq \tfrac12$。它的摆放如@eq:hndl-inside所示，其中用$W \sqcup B$代替$W$。我们需要在$Y$的其余部分上定义向量场$\eta$。设$m(a) \geq 0$光滑，在$[1, 3]$上满足$m = 0$，在其他地方满足$m > 0$；并设$0 \leq \chi(|v|) \leq 1$光滑，对$|v| \leq 2$有$1$，对$|v| \geq 4$有$0$。定义
$$ \eta = \chi \cdot v \, \frac{\partial}{\partial v} + (\chi m + 1 - \chi) \frac{\partial}{\partial a} , $$
并且在该坐标卡之外有$\eta = \partial/\partial a$。该向量场在$a = 0$和$a = 5$处指向上方，并从管的外部指出。在绕$(0, 3)$的单位球面上，它与外法向的内积为$|v|^2 + m(a)(a - 3)$。对$a > 3$，这个值为正。对$a \leq 3$，球面上的点满足$a \geq 2$，因此$m = 0$，并且在管外有$|v| > 0$。令$g = \gamma(|v|) + a$，其中对$0 < |v| < 4$有$\gamma' > 0$，对$|v| \geq 4$有常数$\gamma$，而在坐标卡之外有$g = \gamma(4) + a$。于是$\eta g > 0$在管和球之外成立。所以@lem:hndl-recognition给出$Y \cong (W \sqcup B) \cup h$。
:::

## 哪些数据重要

嵌入$\varphi$由两部分决定：附着球面，以及圆盘$D^{n-\lambda}$立在它上面的方式。

::: definition def:hndl-framing (框架) {lean="none: Mathlib has no normal bundle of a submanifold"}
设$S$是流形$N$的子流形，其法丛$\nu_S$的秩为$k$，且该法丛平凡。一个平凡化$S \times \mathbb{R}^k \cong \nu_S$称为$\nu_S$的*标架*，而$S$的*标架化*是指平凡化的同伦类。一个**附着球面的标架化**是指$\varphi(S^{\lambda-1} \times 0)$在$\partial W$中的标架化。附着映射$\varphi$定义了一个标架化：在点$\varphi(u, 0)$处，标架是$y \mapsto \varphi(u, y)$在$0$处的导数。
:::

::: proposition prop:hndl-isotopy (球面与标架化决定一切) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$\varphi_0, \varphi_1 \colon S^{\lambda-1} \times D^{n-\lambda} \to \partial W$是两个附着映射。

1. 如果它们同痕，则$W \cup_{\varphi_0} h \cong W \cup_{\varphi_1} h$。
2. 如果对所有$u$都有$\varphi_0(u, 0) = \varphi_1(u, 0)$，并且两者定义相同的标架化，那么它们同痕。
3. 固定$S = \varphi_0(S^{\lambda-1} \times 0)$的一个标架化，以及它的一个平凡化。那么$S$的标架化对应于映射$S^{\lambda-1} \to \mathrm{O}(n - \lambda)$的同伦类。
:::

::: proof
*第一部分*是@lem:hndl-side的第4部分。

*第二部分。* 代入 $k = n - \lambda$。当 $k = 0$ 时无需证明。映射 $\varphi_i$ 可延拓到稍大的开圆盘上；通过纤维的径向变换，得到 $S$ 的管状区域 $e_0, e_1 \colon S^{\lambda-1} \times \mathbb{R}^k \to \partial W$，当 $|y|$ 足够小时满足 $e_i(u, y) = \varphi_i(u, y)$。$e_i$ 在 $S$ 上的法向导数是两个标架。因此 $A_{e_1}^{-1} \circ A_{e_0}$ 是 $(u, y) \mapsto (u, M(u)y)$ 与光滑映射 $M \colon S^{\lambda-1} \to \mathrm{GL}_k(\mathbb{R})$ 的复合，且假设给出了 $\mathrm{GL}_k(\mathbb{R})$ 中从 $M_0 = M$ 到 $M_1 = I$ 的光滑同伦 $M_r$。

通过改变大小，当 $i = 0, 1$ 时，$\varphi_i$ 同伦/同痕于带有小 $\varepsilon > 0$ 的 $(u, y) \mapsto e_i(u, \varepsilon y)$。由 @thm:tubn-uniqueness，$e_0(u, \varepsilon y)$ 同伦/同痕于 $e_1(u, \varepsilon M(u) y)$。映射 $e_1(u, \varepsilon M_r(u) y)$ 由此引到 $e_1(u, \varepsilon y)$。

*第三部分。* 两个平凡化相差一个映射 $S^{\lambda-1} \to \mathrm{GL}_k(\mathbb{R})$；同伦的平凡化相差同伦的映射。极分解 $M = OP$ 以及经过正矩阵从 $P$ 到 $I$ 的路径，将 $\mathrm{GL}_k(\mathbb{R})$ 形变到 $\mathrm{O}(k)$。
:::

因此，一个柄是边界中的一个带标架球面，只差同痕。当 $\lambda = 1$ 且 $n \geq 2$ 时，该球面是一对点，每个点处有两个标架（同伦意义下）。把两者同时按 $D^{n-1}$ 的一个反射改变，结果不变。因此，用 1-柄连接两个给定位置的方式有两种。如果 $W$ 有定向，则恰好其中一种方式得到 $W \cup h$，其定向延拓了 $W$ 的定向（@lem:hndl-side 的第 5 部分）。

::: pitfall pit:hndl-framing (标架是数据的一部分。)
附着球面的图不能确定流形。$S^3 = \partial D^4$ 中的无结圆周是无穷多个 2-柄的附着球面，而由 @ex:hndl-framed-unknot，所得结果有不同的边界。链环的图需要在每个分支上标一个数。
:::

## 结的标架是整数。

对于 $\lambda = 2$ 和 $n = 4$，附着球面是 3-维流形 $\partial W$ 中的一个结 $K$。设 $\partial W$ 有定向，并给 $K$ 定向。我们只使用 $\nu_K$ 的标架 $(e_1, e_2)$，使得 $(e_1, e_2, \dot K)$ 为正，因为反射把其他标架变为这样的标架。由第 3 部分，这些标架对应于 $\pi_1(\mathrm{SO}(2)) = \mathbb{Z}$ 的元素：它计数标架绕 $K$ 转了多少圈。但哪一个标架是类 $0$？一般没有答案。在 $S^3$ 中有一个答案。

*球面中的环绕数。* 设 $K$ 和 $K'$ 是 $S^3$ 中两个不相交的有向结。去掉一个不在它们上的点 $q$。从剩余部分到 $\mathbb{R}^3$ 的保定向微分同胚，由 @def:oint-linking-number 定义 $\operatorname{lk}(K, K')$。

这个数与选择无关。由 @prop:oint-linking-bound，它带符号地计数 $K'$ 与一个圆盘的交点，该圆盘映到 $\mathbb{R}^3$，边界为 $K$。因此 $\mathbb{R}^3$ 的保定向微分同胚不改变它。$K \cup K'$ 在 $S^3$ 中的补集是连通的（@prop:trnv-complement）。所以由 @lem:oint-move-points，$S^3$ 的一个在 $K \cup K'$ 附近为恒等的微分同胚，把 $q$ 移到补集中的任意其他点。

*标架的整数。* 标架的向量 $e_1$ 给出一个平行结 $K' = \varphi(S^1 \times w_0)$，其中 $w_0 \in S^1$。标架得到数
$$ m = \operatorname{lk}(K, K') . $$ {#eq:hndl-framing-number}
如果$K$的方向改变，那么$K'$的方向也改变，而$m$保持不变。

::: example ex:hndl-unknot-framings (平凡结的框架)
设 $S^3 = \{ (z_1, z_2) \in \mathbb{C}^2 : |z_1|^2 + |z_2|^2 = 1 \}$，其定向为球的边界定向，且 $K = \{ (z, 0) \}$。对 $m \in \mathbb{Z}$ 和小的 $r > 0$，令
$$ \varphi_m(z, y) = \bigl( \sqrt{1 - r^2|y|^2} \, z , \ r y z^m \bigr) , \qquad |z| = 1 , \ y \in \mathbb{C} , |y| \leq 1 . $$ {#eq:hndl-unknot-framing}
$\varphi_m$ 的标架与 $\varphi_0$ 的标架相差 $m$ 个整转。我们证明它的数 @eq:hndl-framing-number 是 $m$。

*沿圆周。* 平行结 $K' = \varphi_m(S^1 \times 1)$ 是 $z \mapsto (\sqrt{1 - r^2} \, z, r z^m)$。让 $r$ 增大到 $1$。第二个坐标从不为 $0$，所以曲线在此过程中不与 $K$ 相交。它的终点是 $z \mapsto (0, z^m)$，该曲线绕圆周 $C$ 转 $m$ 圈，$z \mapsto (0, z)$。环绕数是一个度，所以 $\operatorname{lk}(K, K') = m \operatorname{lk}(K, C)$。

*符号*。结 $K$ 是盘 $F = \{ (z_1, b) : b \geq 0 \}$ 的边界，其中 $b = \sqrt{1 - |z_1|^2}$，以坐标 $z_1$ 及其通常方向。圆 $C$ 仅在 $(0, 1)$ 处与 $F$ 相交，速度为 $\partial/\partial y_2$。在 $(\partial/\partial x_1, \partial/\partial y_1)$ 处，$F$ 有一个正基，且 $\partial/\partial x_2$ 是球的外法向量。$(\partial/\partial x_2, \partial/\partial x_1, \partial/\partial y_1, \partial/\partial y_2)$ 是 $\mathbb{C}^2$ 的正基。因此交叉的符号为 $+1$，且 $\operatorname{lk}(K, C) = 1$ 由 @prop:oint-linking-bound 得出。这是 @ex:oint-hopf-link 的霍普夫链，其方向给出数值 $1$。
:::

因此对平凡结，标架是整数，而标架 $0$ 是由 $K$ 所围圆盘定义的标架。对 $S^3$ 中的每个结也一样：标架多转一整圈时，平行结 $K'$ 绕 $K$ 再多转一圈，这使 $\operatorname{lk}(K, K')$ 改变 $1$。图 @fig:hndl-framing 展示了三个标架。

::: figure fig:hndl-framing {fig=g9-hndl-framing width=1.0}
一个平凡结 $K$，带平行结 $K'$ 及它们之间的带，对应标架 $0$、$1$ 和 $2$。该带转 $0$、$1$ 和 $2$ 个整圈。
:::

::: check chk:hndl-handles
1. 在维数 $4$ 中，1-柄、2-柄和 3-柄的附着球面和带球分别是什么？
2. 为什么在维数 $2$ 中，@prop:tubn-gluing 对指数为 $1$ 的柄不够用？
3. 倒圆之前，从内部看，$W \cup h$ 的边界在棱 $C$ 处一点的角度是多少？
4. 在证明 @lem:hndl-recognition 的哪一步中，我们用到 $\eta$ 指向柄外？
5. 维数 $3$ 中，指数为 $2$ 的柄沿曲面上一个圆周附着。该圆周有多少个标架？它们会给出不同的结果吗？
:::
