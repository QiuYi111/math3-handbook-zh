---
title: 领圈与粘合
---

两块布可以沿边缘缝合在一起。两个流形可以在其边界上粘合，缝线就会消失。为此我们需要一条边界上的带状区域，看起来像一个乘积。

## 领圈

设$X$是带边界$\partial X$的流形，紧致与否均可。边界的**领圈**是$\partial X \times [0, 1)$到$X$中$\partial X$的一个开邻域上的微分同胚$\kappa$，且对所有$y \in \partial X$有$\kappa(y, 0) = y$。固定$y$时，曲线$s \mapsto \kappa(y, s)$从边界出发向内延伸，如@fig:tubn-collar所示。

::: figure fig:tubn-collar {fig=g9-tubn-collar width=0.35}
一个有两个边界圆的曲面及其领圈。曲线$s \mapsto \kappa(y, s)$是某个向量场的流线，该向量场沿边界指向内部。那些闭合曲线是$\partial X \times \{s\}$在$s$取两个值时的像。
:::

::: theorem thm:tubn-collar (领圈定理) {lean="none: Mathlib has no collar of the boundary of a manifold"}
设$X$是一个带边流形。

1. 边界有领圈。它的像可以选在$\partial X$的一个给定开邻域内。
2. 设$\partial X$是紧致的，设$\kappa_0$和$\kappa_1$是领圈，并设$U$是$\partial X$的一个开邻域。存在一个$\delta > 0$和一个光滑映射$\Phi \colon X \times \mathbb{R} \to X$，满足$\Phi_0 = \mathrm{id}$且$\Phi_1 \circ \kappa_0 = \kappa_1$在$\partial X \times [0, \delta]$上成立。每个$\Phi_t$都是$X$的微分同胚，它固定$\partial X$的各点，也固定$U$的某个紧子集之外的点。
:::

::: proof
*第 1 部分。* 我们需要$\partial X$附近的两个映射：一个投影到$\partial X$，一个表示在$\partial X$上方的高度。

*投影*。流形$\partial X$没有边界，因此由@thm:msrd-whitney可知它是某个$\mathbb{R}^K$的闭子流形。$\partial X$在$\mathbb{R}^K$中的包含关系可延拓为一个光滑映射$J \colon X \to \mathbb{R}^K$。在某一半空间坐标系中，将其在最后一个坐标方向上保持不变，并利用切分单位来拼接局部延拓。@sec:trnv-approximation说明了为何$X$具有边界。利用@lem:trnv-retraction上的收缩映射$\rho$，得到$r = \rho \circ J$。该映射在$\partial X$的一个开邻域$O$上定义且光滑，其值趋向于$\partial X$，并在$\partial X$上恒为恒等映射。

*高度。* 设$(U_i, \varphi_i)$是覆盖$X$的坐标卡，并设$(\psi_i)$是从属于它的单位分解。如果$U_i$与$\partial X$相交，令$b_i$为$\varphi_i$的最后一个坐标，否则令$b_i = 1$。于是
$$ b = \sum_i \psi_i b_i \colon X \to [0, \infty) $$ {#eq:tubn-height}
是光滑的，并且恰好在$\partial X$上满足$b = 0$。如果$v$是$\partial X$上某点处指向内部的向量，那么$db(v) = \sum \psi_i \, db_i(v) > 0$。

*局部微分同胚。* 设$G = (r, b) \colon O \to \partial X \times [0, \infty)$。在$y \in \partial X$处，$G$的微分在$T_y\partial X$上是恒等映射，并且它把指向内部的向量映为最后一个分量为正的向量，因此它是同构。在局部坐标中，$G$可以延拓为$\mathbb{R}^n$的两个开集之间的光滑映射。在$y$附近，延拓后的$b$只在半空间的边界上为零，在一侧为正，在另一侧为负。因此由反函数定理，$y$在$X$中有一个开邻域$W_y \subseteq O$，使得$G$把它微分同胚地映到$\partial X \times [0, \infty)$的一个开子集上。

*在边界附近是单射。* 选取覆盖$\partial X$的紧集$C_1, C_2, \dots$，使得每个点都有一个邻域只与其中有限多个集合相交。把这些集合取得足够小，使得每个$C_j$都包含在某个$W_y$中，并把这个集合称为$W_j$。设
$$ O' = \{ x \in O : x \in W_j \text{ for all } j \text{ with } r(x) \in C_j \} . $$ {#eq:tubn-injective-near}
$O'$在$O$中的补集是闭集$r^{-1}(C_j) \setminus W_j$的并集，且在每个点附近只有有限多个这样的闭集。因此$O'$是开集，并包含$\partial X$。若$G(x) = G(x')$与$x, x' \in O'$，则$y = r(x) = r(x')$位于某个$C_j$中，于是两个点都位于$W_j$中，其中$G$是单射的。故$x = x'$，且$G$是从$O'$到一个开集的微分同胚。

*领圈。* 由@lem:trnv-small-function知，在$\partial X$上存在一个光滑的$\varepsilon \colon \partial X \to (0, \infty)$，使得$G(O')$包含所有满足$0 \leq s < \varepsilon(y)$的$(y, s)$。当$0 \leq s < 1$时，令$\kappa(y, s) = (G|_{O'})^{-1}(y, \varepsilon(y) s)$。如果给定$\partial X$的一个邻域，就把$O$换成它与该邻域的交。

*第二部分.* 我们沿$s$方向使用显微镜。对于小的$s$，有$\kappa_1^{-1}(\kappa_0(y, s)) = (p(y, s), q(y, s))$。则$p(y, 0) = y$和$q(y, 0) = 0$，且$a(y) = \frac{\partial q}{\partial s}(y, 0)$为正。如同在@lem:tubn-microscope中所述，这些映射
$$ f_t(y, s) = \bigl( p(y, ts) , \ \tfrac1t \, q(y, ts) \bigr) \quad (0 < t \leq 1) , \qquad f_0(y, s) = (y, a(y)s) $$ {#eq:tubn-collar-microscope}
在$(y, s, t)$上光滑，在$t = 0$处也光滑。对于某些$\delta_1 > 0$，它们分别是从$\partial X \times [0, \delta_1)$到开集上的微分同胚。映射$(y, s) \mapsto (y, ((1 - t) + t \, a(y)) s)$从恒等映射通向$f_0$。把$\delta_1$取得足够小，使两条路径上的高度都小于$1$，从而$\kappa_1$在那里有定义。我们沿这些路径从$f_1$走到恒等映射，每一段使用阶梯函数$h$。这得到映射$g_t$和$t \in \mathbb{R}$，它们关于所有变量都光滑，当$t \leq 0$时满足$g_t = f_1$，当$t \geq 1$时满足$g_t(y, s) = (y, s)$。所有$g_t$都固定点$(y, 0)$。

各点$\kappa_1(g_t(y, s))$的速度是一个光滑场$V_t$。它定义在$X \times \mathbb{R}$中紧集$\partial X \times [0, 1]$的一个开邻域上，因为映射$(y, s, t) \mapsto (\kappa_1(g_t(y, s)), t)$是到开集上的微分同胚。它在$\partial X$上为零。将该场$V_t$乘以一个在此邻域内具有紧支集、且在$U \times \mathbb{R}$内部等于$1$、在$\partial X \times [0, 1]$附近为零的光滑函数。由@lem:tubn-time-flow，新场有流$\Phi$。由$\partial X$的紧致性，从点$\kappa_0(y, s) = \kappa_1(g_0(y, s))$出发且$s$很小的曲线在时间$0 \leq t \leq 1$内停留在因子等于$1$的区域中。在那里它是$t \mapsto \kappa_1(g_t(y, s))$，因此对很小的$s$有$\Phi_1(\kappa_0(y, s)) = \kappa_1(y, s)$。
:::

证明展示了同一事物的两幅图像。由@eq:tubn-height定义的函数$b$是一个高度，它在$0$附近的水平集就是领圈中$\partial X$的复制品。@exr:tubn-collar-field用另一种方式构造领圈，从一个指向内部的向量场出发。

第一个应用：因为可以沿领圈把$X$推到它的内部，所以$X \setminus \partial X$到$X$的包含映射是同伦等价。

## 将两个流形粘合

设$X_1$和$X_2$为带边界的$n$维流形，设$B_1 \subseteq \partial X_1$和$B_2 \subseteq \partial X_2$为若干连通分支的并集。设$\varphi \colon B_1 \to B_2$为一个微分同胚。在$X_1$与$X_2$的不相交并集中，将每个$y \in B_1$与$\varphi(y) \in B_2$识别。商空间是
$$ X = X_1 \cup_\varphi X_2 , $$ {#eq:tubn-glued}
这就是由$\varphi$进行的**沿边界粘合**的结果。$B_1$和$B_2$的像是*接缝*$B$。

::: proposition prop:tubn-gluing (沿边界粘合) {lean="none: Mathlib has no collar of the boundary of a manifold"}
设$\kappa_1$和$\kappa_2$为$\partial X_1$和$\partial X_2$的领圈。

1. 空间$X$是豪斯多夫且第二可数的，$X_1$和$X_2$是闭子空间。
2. 在$X$上恰好存在一个光滑结构，使得$X_1 \setminus B_1$和$X_2 \setminus B_2$是开子流形且
$$ \kappa(y, s) = \kappa_1(y, -s) \text{ for } s \leq 0 , \qquad \kappa(y, s) = \kappa_2(\varphi(y), s) \text{ for } s \geq 0 $$ {#eq:tubn-bicollar}
它从$B_1 \times (-1, 1)$到某个开子集的微分同胚。$X$的边界是$(\partial X_1 \setminus B_1) \sqcup (\partial X_2 \setminus B_2)$，而$X_1$和$X_2$是带边界的光滑子流形。
3. 设$B_1$是紧的，设$U$是接缝的邻域。对于两种不同的领圈选择，存在一个同胚$\Theta \colon X \to X$，它从第一种光滑结构到第二种光滑结构是微分同胚。它把$X_1$映到$X_1$，把$X_2$映到$X_2$，并且在接缝上以及$U$之外是恒等映射。若$X$有定向，则$\Theta$保持该定向。
4. 设$X_1$和$X_2$是有向流形。那么$X$有某个定向，使其限制到这两个流形上恰好等于给定的定向，当且仅当$\varphi$反转边界定向。
:::

::: proof
*第一部分。* $X$的子集是开集，当且仅当它与$X_1$和$X_2$的交都是开集。由@eq:tubn-bicollar给出的映射$\kappa$是到$B$的一个邻域上的双射，并且是到这个开集上的同胚，因为它在$s \leq 0$和$s \geq 0$上的限制都是同胚。所以$X$沿$B$是局部欧几里得的。$B$外的两个点有不相交的邻域。对于点$\kappa(y, 0)$和点$x \notin B$，取一个集合$\kappa(N \times (-\varepsilon, \varepsilon))$，其闭包足够小，不包含$x$。接缝上的两个点由集合$\kappa(N \times (-1, 1))$分开。集合$X_1$是闭集，因为它的补集$X_2 \setminus B_2$是开集；同样，$X_2$也是闭集。三个开集$X_1 \setminus B_1$、$X_2 \setminus B_2$和$\kappa(B_1 \times (-1, 1))$的可数基给出$X$的一个可数基。

*第二部分。* 这三个开集覆盖$X$，并且每个都有光滑结构。第三个与第一个的交集是$\kappa(B_1 \times (-1, 0))$，两者的结构在那里一致，因为$\kappa_1$是微分同胚。第二个也一样。所以它们合起来给出一个光滑结构，没有别的选择。在这个光滑结构中，$X_1$在接缝附近是一个乘积中$s \leq 0$的那一部分。

*第三部分。* 设$\kappa_i'$是第二种选择。由@thm:tubn-collar知，存在$X_i$的微分同胚$\Theta_i$，使得$\Theta_i \circ \kappa_i = \kappa_i'$在$B_i$附近成立。它们固定$\partial X_i$中的点和$U$外的点。为此，把定理应用于$X_i$去掉其他边界分支后的开子流形，其边界就是紧集$B_i$。于是$\Theta_1$和$\Theta_2$可以拼成一个同胚$\Theta$。在接缝附近，它把$\kappa(y, s)$映到$\kappa'(y, s)$，所以它在那里是微分同胚。每个$\Theta_i$都是从恒等映射出发的流的末端，所以保持定向。

*第四部分。* 设$u$为在接缝上的点$y$处$s$增大的方向，设$w = (w_1, \dots, w_{n-1})$为$T_yB_1$的一个基。在$X_1$中，方向$u$指向外，所以由@def:stk-boundary-orientation知，$(u, w)$在$X_1$中为正，当且仅当$w$在$\partial X_1$中为正。在$X_2$中，向外的方向是$-u$。所以$(u, w)$在$X_2$中为正，当且仅当$d\varphi(w)$在$\partial X_2$中为负。两个定向在接缝两侧一致，当且仅当$\varphi$把正基映为负基。当$n = 1$时，同样成立，只是用点的符号代替基。
:::

同样的构造和证明也适用，当$B_1$和$B_2$是同一流形边界的各分支的不交并时。

光滑结构本身依赖于领圈，不依赖于领圈的只是它在微分同胚意义下的等价类。例如，把两个半圆柱$S^1 \times [0, \infty)$沿圆周用恒等映射粘起来，一边使用领圈$\kappa_2(y, s) = (y + s, s)$，角度为$y$。于是一条$y$为常数的直线在接缝处不是光滑曲线。映射$\Theta$可以把这个图形拉直。

如果我们把一个流形切成两部分，再粘合起来，就能还原成原来的流形。

::: corollary cor:tubn-cut (切开再粘回去) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$M$是一个$n$维无边流形，它是两个闭集$X_1$和$X_2$的并。设两者都是$n$维子流形，且边界相同，为$B = X_1 \cap X_2$，并设$B$是紧的。那么$M$与$X_1 \cup_{\mathrm{id}} X_2$微分同胚，这个微分同胚把每一块映到自身，并在$B$的一个给定邻域之外是恒等映射。如果$M$有向，则该映射保向，这里$X_1$和$X_2$的定向来自$M$。
:::

::: proof
在$B$的每一点处，指向$X_2$的向量构成一个凸集。所以一个单位分解给出一个沿$B$的向量场，它处处指向$X_2$，并且使$B$的法丛平凡化。由@thm:tubn-tubular知，存在一个管状邻域$e \colon B \times (-1, 1) \to M$，其曲线$s \mapsto e(y, s)$在$s = 0$处进入$X_2$。它们不再与$B$相交，所以$e(y, s)$在$X_2$中当且仅当$s \geq 0$，在$X_1$中当且仅当$s \leq 0$。因此$\kappa_1(y, s) = e(y, -s)$和$\kappa_2(y, s) = e(y, s)$是领圈。对于这些领圈，在@eq:tubn-bicollar中$\kappa = e$成立，并且恒等映射是从$M$到$X_1 \cup_{\mathrm{id}} X_2$的微分同胚。对于其他的领圈，再加上@prop:tubn-gluing中的映射$\Theta$。恒等映射和$\Theta$都保持定向。
:::

如果$M$的边界不与$B$相交，则相同的证明在$M \setminus \partial M$中也成立。

## 不同的粘合映射

::: proposition prop:tubn-isotopic-gluing (同痕粘合映射) {lean="none: Mathlib has no collar of the boundary of a manifold"}
设$X_1$、$X_2$、$B_1$和$B_2$如上所述，其中$B_1$是紧致的，并设$\varphi_0, \varphi_1 \colon B_1 \to B_2$为微分同胚。

1. 若$\varphi_0$和$\varphi_1$通过一族微分同胚同痕，则存在一个从$X_1 \cup_{\varphi_0} X_2$到$X_1 \cup_{\varphi_1} X_2$的微分同胚，它在$X_1$上以及$X_2$中给定的$B_2$的邻域之外都是恒等映射。
2. 设$X_1'$、$X_2'$、$B_1'$和$B_2'$是另一组这样的数据，并设$\varphi \colon B_1 \to B_2$和$\varphi' \colon B_1' \to B_2'$是微分同胚。设$\alpha \colon X_1 \to X_1'$和$\beta \colon X_2 \to X_2'$是微分同胚，满足$\alpha(B_1) = B_1'$和$\beta(B_2) = B_2'$。若在$B_1$上有$\varphi' \circ \alpha = \beta \circ \varphi$，则$X_1 \cup_\varphi X_2$和$X_1' \cup_{\varphi'} X_2'$微分同胚。若这两个流形都是定向的，且$\alpha$和$\beta$都保持定向，那么这个微分同胚也保持定向。
:::

::: proof
*第一部分。* 设$\varphi_t$为同痕，它在$t \leq 0$和$t \geq 1$时在$t$上是常值的。那么$\psi_t = \varphi_t \circ \varphi_0^{-1}$是$B_2$的一个从恒等映射到$\varphi_1 \circ \varphi_0^{-1}$的同痕。设$0 < \delta < 1$。在领圈上定义$\Psi \colon X_2 \to X_2$：
$$ \Psi(\kappa_2(y, s)) = \kappa_2\bigl( \psi_{2 - 3s/\delta}(y), \ s \bigr) \qquad \text{for } y \in B_2 , $$ {#eq:tubn-collar-twist}
而在其他地方为恒等映射。在每个$B_2$的副本上，当$s \leq \delta/3$时它是$\varphi_1 \circ \varphi_0^{-1}$；当$s \geq 2\delta/3$时它是恒等映射。于是$\Psi$是$X_2$的微分同胚。$X_1$和$\Psi$的恒等映射彼此吻合：点$y \in B_1$在左边与$\varphi_0(y)$视为同一点，而$\Psi(\varphi_0(y)) = \varphi_1(y)$在右边与$y$视为同一点。在粘合缝附近，这个映射把$\kappa_2(\varphi_0(y), s)$送到$\kappa_2(\varphi_1(y), s)$。因此它与映射@eq:tubn-bicollar相容，并且是光滑的。

*第二部分。* 若$y \in B_1$与$\varphi(y)$视为同一点，则$\alpha(y)$与$\varphi'(\alpha(y)) = \beta(\varphi(y))$视为同一点。因此$\alpha$和$\beta$拼合成一个同胚。若$X_1' \cup_{\varphi'} X_2'$带有由$B_1'$和$B_2'$的领圈$\alpha \circ \kappa_1 \circ (\alpha^{-1} \times \mathrm{id})$和$\beta \circ \kappa_2 \circ (\beta^{-1} \times \mathrm{id})$给出的光滑结构，则它是微分同胚。根据@prop:tubn-gluing的第3部分，这个结构与任何其他这样的结构通过保持定向的映射微分同胚。
:::

::: example ex:tubn-solid-tori (两个实心环面)
设$V = D^2 \times S^1$，其中有点$(z, w) \in \mathbb{C}^2$、$|z| \leq 1$、$|w| = 1$。它的边界是以$z$的$\alpha$角和$w$的$\beta$角为参数的环面。曲线$\beta = 0$是一条*经线*，它在$V$中围成一个圆盘。一个行列式为$\pm 1$的整数矩阵$A$给出环面的一个微分同胚，
$$ \varphi_A(\alpha, \beta) = (a\alpha + b\beta, \ c\alpha + d\beta) , \qquad A = \begin{pmatrix} a & b \\ c & d \end{pmatrix} . $$ {#eq:tubn-torus-matrix}
把$V$的两个副本$V_1$和$V_2$沿$\varphi_A \colon \partial V_1 \to \partial V_2$粘合成一个闭三维流形$M_A$。$V_1$的经线映到一条角度为$(a\alpha, c\alpha)$的曲线。

*只有$a$模$c$以及$|c|$是有意义的，最多相差$a$的符号。* 映射$(z, w) \mapsto (zw^m, w)$、$(\bar{z}, w)$和$(z, \bar{w})$都是$V$的微分同胚。在边界上它们分别是矩阵$\begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$、$\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$。由@prop:tubn-isotopic-gluing的第2部分，我们可以在两侧用它们乘$A$。从右侧乘，它们把第二列换成使$(a, c)$的行列式为$\pm 1$的任意其他列，并改变第一列的符号。从左侧乘，它们把$a$换成$a + mc$，并改变$a$和$c$的符号。因此可以取$c \geq 0$。

*$c = 0$。* 于是$a = \pm 1$，我们可以取$A = I$。$D^2 \times S^1$的两个副本按恒等映射粘合得到$S^2 \times S^1$，因为两个圆盘按圆周上的恒等映射粘合得到$S^2$。

*$c = 1$。* 我们可以取$a = 0$和$\varphi_A(\alpha, \beta) = (\beta, \alpha)$。满足$|z_1|^2 + |z_2|^2 = 1$的点对构成的球面$S^3$是实心环面$|z_1| \leq |z_2|$和$|z_2| \leq |z_1|$的并。第一个有坐标$z = z_1/|z_2|$和$w = z_2/|z_2|$，第二个有坐标$z = z_2/|z_1|$和$w = z_1/|z_1|$。在公共环面上，坐标变换交换两个角。所以由@cor:tubn-cut和@prop:tubn-isotopic-gluing的第2部分，有$M_A \cong S^3$。

*$c = m \geq 2$。* 设$\zeta = e^{2\pi i/m}$，设$r$与$m$互素，并设$rs \equiv 1$模$m$。透镜空间$L(m, r)$是$S^3$在映射$(z_1, z_2) \mapsto (\zeta^k z_1, \zeta^{kr} z_2)$（@prop:covr-lens）作用下的商空间。这些映射保持两个实心环面的结构。在第一个实心环面中，映射$(z, w) \mapsto (zw^{-s}, w^m)$恰好在一组轨道的点上取相同的值，因此它给出从该实心环面的商空间到$V$的微分同胚。在第二个实心环面中，群作用由$(z, w) \mapsto (\zeta^{kr}z, \zeta^k w)$给出，我们使用$(z, w) \mapsto (zw^{-r}, w^m)$。用$z_1$和$z_2$的角$\theta_1$和$\theta_2$，新的坐标是$(\alpha, \beta) = (\theta_1 - s\theta_2, m\theta_2)$和$(\alpha', \beta') = (\theta_2 - r\theta_1, m\theta_1)$。所以
$$ \begin{pmatrix} \alpha' \\ \beta' \end{pmatrix} = \begin{pmatrix} -r & (1 - rs)/m \\ m & s \end{pmatrix} \begin{pmatrix} \alpha \\ \beta \end{pmatrix} . $$ {#eq:tubn-lens-matrix}
因此，对每个 $A$，当 $c = \pm m$ 和 $a \equiv \pm r$ 模 $m$ 时，有 $M_A \cong L(m, r)$。

基本群证实了这一点。由 Seifert–van Kampen 定理，$\pi_1(M_A)$是$V_2$的基本群$\mathbb{Z}$添上一个关系后得到的群；这个关系来自$V_1$中的一个圆盘，它沿类为$c$的曲线粘上。所以它是$\mathbb{Z}/c$：平凡群、群$\mathbb{Z}$或群$\mathbb{Z}/m$。例如，取$A = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$时得到$L(2, 1) = \mathbb{R}P^3$。
:::

行列式具有如下意义。如果两个$V$的副本具有相同的定向，则行列式为$-1$的矩阵会反转边界定向，而部分@prop:tubn-gluing的第4项给出了$M_A$的定向。如果行列式为$1$，如同最后一个矩阵的情况，需给其中一个副本赋予相反的定向。

## 加倍

::: definition def:tubn-double (加倍) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
有边界的流形$X$的**加倍**是$D(X) = X \cup_{\mathrm{id}} X$，即把$X$的两个副本沿$\partial X$的恒等映射粘合起来。
:::

$X$的加倍是一个无边界的流形，而且如果$X$是紧致的，它也是紧致的。交换两个副本的映射是$D(X)$的一个微分同胚，它的不动点组成粘合缝（假设两个副本使用相同的领圈）。取$X$的一个定向，并在第二个副本上取相反的定向，就得到$D(X)$的定向。例如，$D(D^n) = S^n$；圆环$S^1 \times [0, 1]$的加倍是环面。莫比乌斯带的加倍是克莱因瓶（@exr:tubn-double-mobius）。加倍把每个带边界的流形嵌入到同维数的无边界的流形中。

::: check chk:tubn-gluing
1. 找出闭球$D^n$的领圈，以及如@eq:tubn-height所示的高程函数$b$。
2. 把$[0, 1] \times S^1$的两个端分别按$(1, w) \mapsto (0, w)$和按$(1, w) \mapsto (0, \bar{w})$粘合起来，得到哪些曲面？哪个粘合映射符合定向规则？
3. 当$A = \begin{pmatrix} 7 & 3 \\ 2 & 1 \end{pmatrix}$时，$M_A$在@ex:tubn-solid-tori中是哪个流形？
4. @prop:tubn-gluing的第3部分的证明在哪里用到了$B_1$是紧致的？
:::
