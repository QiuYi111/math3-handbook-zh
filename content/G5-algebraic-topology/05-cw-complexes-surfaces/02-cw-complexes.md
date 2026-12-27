---
title: CW复形
---

环面和@sec:cw-examples中的球面是分阶段构造的：先取点，再附$1$-胞，然后附$2$-胞。本节把这些阶段形式化为一个定义。接着给射影空间一个每一维只有一个胞的结构，并构造两个在所有维度上都有胞的空间。

## 定义

::: definition def:cw-complex (CW复形)
一个**CW复形**是一个空间$X$，带有一列子空间$X^0 \subseteq X^1 \subseteq X^2 \subseteq \cdots$，并满足三个条件。

1. $X^0$是一个离散空间。
2. 对于每一个$n \ge 1$，空间$X^n$由$X^{n-1}$通过沿映射$\varphi_\alpha \colon S^{n-1} \to X^{n-1}$附加上$n$-胞腔$D^n_\alpha$得到，其中$\alpha$属于一个集合$J_n$。
3. $X$是各$X^n$的并，并且集合$F \subseteq X$是闭集，当且仅当对每个$n$，$F \cap X^n$在$X^n$中是闭集。

空间$X^n$是$X$的**$n$-骨架**。若对某个$n$有$X = X^n$，则最小的这样的$n$是$X$的*维数*。若总共只有有限个胞，则称该复形是*有限的*。
:::

条件3的拓扑是各骨架的*弱拓扑*。若$X = X^n$，则条件3自动成立，因为$F \cap X^n = F$。所以只有当$X$在所有维度上都有胞时，这个条件才有作用。

构建CW复形时，我们逐维选择集合$J_n$和映射$\varphi_\alpha$，然后给这些集合的并集赋予弱拓扑。@sec:cw-examples上的环面有$J_0$、$J_1$和$J_2$，分别含$1$、$2$和$1$个元素。球面$S^n$有两种结构：一种是一个$0$-胞和一个$n$-胞；另一种是直到$n$为止每一维都有两个胞。拓扑图（@def:svk-graph）是维数不超过$1$的CW复形。

::: definition def:cw-characteristic-map (特征映射与附着映射)
设$X$是CW复形，并设$\alpha \in J_n$。胞$\alpha$的**特征映射**$\Phi_\alpha \colon D^n \to X$是附着映射$D^n_\alpha \to X^n$，再复合以$X^n$在$X$中的包含映射。它限制在$S^{n-1}$上，就是映射$\varphi_\alpha \colon S^{n-1} \to X^{n-1}$，即该胞的**附着映射**。像$e_\alpha = \Phi_\alpha(\operatorname{int} D^n)$称为*开胞*，$\Phi_\alpha(D^n)$称为*闭胞*。对于$0$-胞$x \in X^0$，开胞、闭胞以及$\Phi_x \colon D^0 \to X$的像都是点$x$。
:::

由@lem:cw-attach，映射$\Phi_\alpha$将$\operatorname{int} D^n$同胚地映到$e_\alpha$上，并且$e_\alpha$在$X^n$中是开集。但$e_\alpha$在$X$中不必是开集，因为更高维的胞附着在它上面。例如，环面的$1$-胞$a$在$T^2$中不是开集，因为$a$中任一点周围的每个圆盘都与$2$-胞相交。闭胞是紧集的像，所以它是紧集（@thm:tcpt-image）。由连续性，它位于$e_\alpha$的闭包中。

::: lemma lem:cw-topology (CW复形的拓扑) {lean="none: this library has parts 2 and 3 in another form, but not part 1"}
设$X$是一个CW复形。

1. 每个骨架$X^n$都是$X$的一个闭子集，$X^n$的拓扑是其子空间拓扑。
2. $X$是其所有维度的开胞的不相交并集。
3. 集合$F \subseteq X$是闭集，当且仅当对每个维度$n$的每个胞$\alpha$，$\Phi_\alpha^{-1}(F)$在$D^n$中是闭集。因此，$X$具有其特征映射（@def:tmap-final）的终拓扑；从$X$到任一空间的映射$f$连续，当且仅当每个$f \Phi_\alpha$都连续。
:::

::: proof
先证第 1 点。根据 @lem:cw-attach，$X^{m-1}$ 是 $X^m$ 的闭子空间。用归纳法可知，当 $n \le m$ 时，$X^n$ 是 $X^m$ 的闭子空间。设 $C \subseteq X^n$ 在 $X^n$ 中闭。当 $m \le n$ 时，集合 $C \cap X^m$ 在 $X^n$ 的子空间 $X^m$ 中闭。当 $m > n$ 时，集合 $C$ 在 $X^n$ 中闭，后者又在 $X^m$ 中闭，所以 $C$ 在 $X^m$ 中闭。根据 @def:cw-complex 的条件 3，$C$ 在 $X$ 中闭。结合 $C = X^n$，就得到 $X^n$ 在 $X$ 中闭。反过来，若 $F$ 在 $X$ 中闭，根据条件 3，$F \cap X^n$ 在 $X^n$ 中闭。因此，$X^n$ 的闭集恰好是 $X$ 的闭集在这个子空间上的迹。

对于第2部分，设$x \in X$，并令$n$为使$x \in X^n$成立的最小数。若$n = 0$，则$x$是$0$-胞。若$n \ge 1$，则$x \in X^n \setminus X^{n-1}$。由@lem:cw-attach的第2部分，这个集合是不相交的开$n$-胞之并。因此每个点恰好位于一个开胞中。

第3部分中，若$F$是闭集，则每个$\Phi_\alpha^{-1}(F)$都是闭集，因为$\Phi_\alpha$是连续的。反之，设所有这些原像都是闭集。我们通过归纳法对$n$证明$F \cap X^n$在$X^n$中是闭集。对于$n = 0$，这成立，因为$X^0$是离散的。对于$n \ge 1$，第3部分的@lem:cw-attach说明当$F \cap X^{n-1}$在$X^{n-1}$中是闭集，且每个$\Phi_\alpha^{-1}(F)$与$\alpha \in J_n$在$D^n$中是闭集时，$F \cap X^n$是闭集。这两点由归纳假设和题设条件满足。因此，由条件3可知$F$是闭集。最后的结论是@thm:tmap-final-universal。
:::

第3部分是CW复形拓扑中最常用的形式。从CW复形出发的映射可以逐个胞构造，只要它在每个闭球$D^n_\alpha$上连续，它就是连续的。对同伦$H \colon X \times I \to Z$也有同样结论。由第3部分，从闭球$D^n_\alpha$的不交并到$X$的映射是商映射。因此由@lem:htpy-quotient-product，$H$连续，当且仅当每个在$D^n_\alpha \times I$上的映射$H \circ (\Phi_\alpha \times \mathrm{id})$都连续。

@fig:cw-skeleta展示了环面上另一种结构的骨架。给每个因子圆加上两个$0$-胞和两个$1$-胞，如@sec:cw-examples所示。胞的乘积是$4$个点、$2 \cdot 2 + 2 \cdot 2 = 8$个开区间和$4$个开正方形。交错计数为$4 - 8 + 4 = 0$，与具有$1$、$2$和$1$个胞的结构相同。

::: figure fig:cw-skeleta {fig=g5-cw-skeleta width=0.95}
环面上更精细的结构，即两个圆的乘积，每个圆有两个$0$-胞和两个$1$-胞。正方形代表环面，对边被粘合。(a) $0$-骨架，有$4$个点。(b) $1$-骨架，有$8$条边。(c) 环面，有$4$个正方形作为$2$-胞。
:::

## 子复形

::: definition def:cw-subcomplex (子复形)
CW复形$X$的一个**子复形**是闭子集$A \subseteq X$，它是$X$的一些开胞之并。于是（$(X, A)$）是一对*CW对*。
:::

由@lem:cw-topology，每个骨架$X^n$都是子复形。在$S^n$上每维有两个胞的结构中，对$k \le n$的每个$S^k$都是子复形。图中的顶点与一条开边合在一起不是子复形，因为它不是闭的：这条边的另一个端点位于它的闭包中。

设$A$是一个子复形，并设$e_\alpha \subseteq A$是一个开的$n$维胞腔。闭胞腔$\Phi_\alpha(D^n)$包含在$e_\alpha$的闭包中，而这个闭包包含在$A$中，因为$A$是闭集。特别地，黏贴映射$\varphi_\alpha$的值都落在$A^{n-1} = A \cap X^{n-1}$中。因此，$A$中的胞腔都是黏贴到$A$中的胞腔上的。下一个结果表明，$A$本身就是一个 CW 复形。

::: proposition prop:cw-subcomplex-complex (子复形是一个CW复形)
设$A$是CW复形$X$的一个子复形，且$A^n = A \cap X^n$。那么以骨架$A^n$、位于$A$中的$X$的胞，以及它们的附着映射，$A$构成一个CW复形。它作为复形的拓扑就是$X$的子空间拓扑。
:::

::: proof
集合$A^0$作为$X^0$的子集是离散的。设定$n \ge 1$，并令$J'_n \subseteq J_n$为$A$中的$n$-胞之集。由上一段，商映射$q \colon X^{n-1} \sqcup \bigsqcup_{J_n} D^n_\alpha \to X^n$将$A^{n-1} \sqcup \bigsqcup_{J'_n} D^n_\alpha$映到$A^n$上。在这个子集上，它恰好粘合了把胞$J'_n$附着到$A^{n-1}$上时所粘合的点。剩下的只需比较拓扑。设$F \subseteq A^n$与$A^{n-1}$以及每个$\alpha \in J'_n$的$D^n_\alpha$相交成闭集。对$n$归纳可知，集合$A^{n-1}$带有子空间拓扑，并在$X^{n-1}$中闭合，所以$F \cap A^{n-1}$在$X^{n-1}$中闭合。对$\beta \in J_n \setminus J'_n$，开胞$e_\beta$避开$A$。所以$F$在$D^n_\beta$中的原像落在$S^{n-1}$中，在那里是闭集$\varphi_\beta^{-1}(F \cap A^{n-1})$。由@lem:cw-attach的第3部分，$F$在$X^n$中闭合。因此$A^n$是黏合空间，带有子空间拓扑，并且在$X^n$中闭合。

对于弱拓扑，设$F \subseteq A$与每个$A^n$在$A^n$中相交于一个闭集。由于$A^n$在$X^n$中是闭集，集合$F \cap X^n = F \cap A^n$在$X^n$中也是闭集。因此$F$在$X$中是闭集。
:::

## 射影空间

G1 把实射影空间$\mathbb{R}P^n$定义为轨道空间$S^n / \{ \pm 1 \}$，即$\mathbb{R}^{n+1}$中过原点的直线所成的空间。我们用$[x]$表示单位向量$x$的类，所以$[x] = [-x]$。映射$\mathbb{R}^n \to \mathbb{R}^{n+1}$，$x \mapsto (x, 0)$，把$S^{n-1}$映入$S^n$，并诱导映射$\mathbb{R}P^{n-1} \to \mathbb{R}P^n$。它是单射，我们把$\mathbb{R}P^{n-1}$看作$\mathbb{R}P^n$的子集。有两个事实使这些空间符合@lem:cw-recognize。$\mathbb{R}P^n$是紧的，它是$S^n$的像。它又是豪斯多夫的。到对称矩阵的映射$[x] \mapsto x x^{\mathsf{T}}$是连续的，这由@thm:spq-quotient-universal可得。它是单射：如果$x x^{\mathsf{T}} = y y^{\mathsf{T}}$，把两边都作用在$x$上得到$x = (y^{\mathsf{T}} x) \, y$，所以$y = \pm x$。存在到豪斯多夫空间的连续单射的空间是豪斯多夫的。

**复射影空间** $\mathbb{C}P^n$是过原点的复直线的空间。它是单位球面 $\mathbb{C}^{n+1}$在圆群作用下的轨道空间，其中 $S^{2n+1} \subseteq \mathbb{C}^{n+1}$由 $\lambda \in S^1$通过 $z \mapsto \lambda z$作用。我们记 $[z]$为 $z$的类，因此 $[z] = [\lambda z]$表示 $|\lambda| = 1$。同样的论证表明 $\mathbb{C}P^n$是紧致且满足豪斯多夫条件的：若 $z z^* = w w^*$为共轭转置 $w^*$，则 $z = (w^* z) \, w$且 $|w^* z| = 1$。再次有 $\mathbb{C}P^{n-1} \subseteq \mathbb{C}P^n$由 $[z] \mapsto [z, 0]$得到。空间 $\mathbb{C}P^0$是一个点。

::: proposition prop:cw-projective (射影空间) {lean="none: Mathlib has no CW structure on the projective spaces"}
1. $\mathbb{R}P^n$是一个CW复形，在每个维度$0, 1, \ldots, n$上有一个胞。它的$k$-骨架是$\mathbb{R}P^k$，$k$-胞的附着映射是商映射$S^{k-1} \to \mathbb{R}P^{k-1}$。
2. $\mathbb{C}P^n$是一个CW复形，在每个维度$0, 2, \ldots, 2n$上有一个胞。它的$2k$-骨架是$\mathbb{C}P^k$，$2k$-胞的附着映射是商映射$S^{2k-1} \to \mathbb{C}P^{k-1}$。
:::

::: proof
对于第1部分，对$n$归纳可知，只需证明$\mathbb{R}P^n$是由$\mathbb{R}P^{n-1}$沿商映射$\pi \colon S^{n-1} \to \mathbb{R}P^{n-1}$附上一个$n$-胞得到的。在$\mathbb{R}P^{n-1} \sqcup D^n$上定义$g$：在$\mathbb{R}P^{n-1}$上取包含映射，并
$$ g(x) = \bigl[ x, \sqrt{1 - |x|^2} \, \bigr] \qquad (x \in D^n) . $$
它是连续的，因为$x \mapsto (x, \sqrt{1 - |x|^2})$将$D^n$映射到$S^n$的闭上半球面上。每条过原点的直线都与闭上半球面相交，所以$g$是满射。满足$t \neq 0$的点$[y, t]$恰好有一个代表元满足$t > 0$，因此$g$在$\operatorname{int} D^n$上是单射，其像集与$\mathbb{R}P^{n-1}$不相交。对于$x \in S^{n-1}$，我们得到$g(x) = [x, 0] = \pi(x)$，这正是附贴的粘合关系。所以$g$恰好粘合了附贴粘合的点，而@lem:cw-recognize给出了结论。

对于第2部分，设$D^{2n}$是$\mathbb{C}^n = \mathbb{R}^{2n}$的单位球，并在其上定义$g(z) = [z, \sqrt{1 - |z|^2}]$，在$\mathbb{C}P^{n-1}$上取包含映射。满足$s \neq 0$的点$[w, s]$恰好有一个代表元满足$s$为实数且为正：乘以$\lambda = |s|/s$即可。满足$s = 0$的点构成$\mathbb{C}P^{n-1}$。第1部分证明的其余部分逐字适用。
:::

对于$n = 2$，附贴映射$S^1 \to \mathbb{R}P^1$把$x$粘到$-x$上。在G1的同胚$\mathbb{R}P^1 \cong S^1$下，它是复数形式下的映射$z \mapsto z^2$。所以$\mathbb{R}P^2$是把对径边界点粘合起来的圆盘，即由正方形$a b a b$诱导的@sec:svk-surfaces，也是由多边形$a a$诱导的@fig:cw-rp2。同样，$\mathbb{C}P^1$是一个点附上一个$2$-胞，所以由@ex:cw-sphere-one-cell得出$\mathbb{C}P^1 \cong S^2$。

::: figure fig:cw-rp2 {fig=g5-cw-rp2 width=0.85}
射影平面$\mathbb{R}P^2$作为CW复形。(a) 圆盘$D^2$，每个边界点$x$与$-x$粘合。边界的两半读作字母$a$，所以该词是$a a$。(b) 胞腔：一个点$v$，一个闭包为圆周$\mathbb{R}P^1$的$1$-胞$a$，以及一个沿回路$a a$附贴的$2$-胞。
:::

第4章的透镜空间在每个维度上也有一个胞，但它们的附贴映射不是商映射[@hatcher2002，例2.43]。设$n \ge 2$，$m \ge 2$，$\zeta = e^{2 \pi i / m}$，并设$r_1, \ldots, r_n$是与$m$互素的整数。设$L$是$k \cdot z = (\zeta^{k r_1} z_1, \ldots, \zeta^{k r_n} z_n)$作用在@exr:covr-lens-higher的$S^{2n-1} \subseteq \mathbb{C}^n$上的轨道空间，轨道映射为$\pi$。对于$n = 2$，$r_1 = 1$且$r_2 = r$，这就是@eq:covr-lens-action的透镜空间$L(m, r)$。对于$m = 2$，它是$\mathbb{R}P^{2n-1}$。对于$k \le n$，我们把$S^{2k-1}$视为$S^{2n-1}$中满足对$j > k$有$z_j = 0$的点的集合。

::: proposition prop:cw-lens (透镜空间的胞腔) {lean="none: Mathlib has no lens spaces"}
空间$L$是一个CW复形，在维度$0, 1, \ldots, 2n - 1$的每个维度上有一个胞。对于$1 \le k \le n$，以下结论成立。

1. $(2k-1)$-骨架是$\pi(S^{2k-1})$。
2. $(2k-2)$-胞的特征映射$\Phi_k(x) = \pi(x, \sqrt{1 - |x|^2})$定义在$\mathbb{C}^{k-1}$的球$D^{2k-2}$上。它的附贴映射是轨道映射$S^{2k-3} \to \pi(S^{2k-3})$。
3. 选择满足$b r_k \equiv -1 \pmod m$的$b$，并令$\rho(x) = (\zeta^{b r_1} x_1, \ldots, \zeta^{b r_{k-1}} x_{k-1})$。$(2k-1)$-胞在$S^{2k-2} \subseteq \mathbb{C}^{k-1} \times \mathbb{R}$中满足$u \le 0$、即形如$(x, u)$的点处通过$\Phi_k(x)$附贴，并在满足$u \ge 0$的点处通过$\Phi_k(\rho(x))$附贴。
:::

::: proof
作用由酉映射实现，因此保持距离。首先，$L$是豪斯多夫空间。设$\pi(y) \neq \pi(y')$。两个轨道都是有限且不相交的。设$\varepsilon$小于两轨道间最小距离的一半，并设$U$和$U'$分别为以两个轨道中各点为中心的开$\varepsilon$球的并。这些集合是开集、互不相交且不变的，因此$\pi(U)$和$\pi(U')$是互不相交的开集，把这两个点分开。每个集合$\pi(S^j)$都是紧的，因为它是紧集的像。

设$H_k$是$S^{2k-1}$中满足$z_k$为实数且$z_k \ge 0$的点集，于是$\pi(H_k) = \Phi_k(D^{2k-2})$。对$j = 0, \ldots, m - 1$，乘以$\zeta^{j r_k}$会使$z_k$旋转到所有$m$次单位根，因为$r_k$与$m$互素。所以，满足$z_k \neq 0$的点所在轨道中，恰好有一个点满足$0 \le \arg z_k < 2 \pi / m$。我们用归纳法证明：$\pi(H_k)$由$\pi(S^{2k-3})$附贴$(2k-2)$-胞得到，且$\pi(S^{2k-1})$由$\pi(H_k)$附贴$(2k-1)$-胞得到。对于$k = 1$，集合$\pi(H_1)$就是点$\pi(1, 0, \ldots, 0)$。每一步都用@lem:cw-recognize，因为这些空间都是紧豪斯多夫空间。

映射$\Phi_k$把$D^{2k-2}$映满$\pi(H_k)$。对于$|x| < 1$，$(x, \sqrt{1 - |x|^2})$的坐标$z_k$为正，所以其轨道中不含$H_k$的其他点，也不含$S^{2k-3}$中的点。对于$|x| = 1$，我们得到$\pi(x, 0)$。所以$\Phi_k$的粘合方式恰好与第2部分的附贴映射相同。

对于奇胞，记$t = \sqrt{1 - |x|^2}$为$(x, u) \in D^{2k-1}$，于是$|u| \le t$。令
$$ h(x, u) = \bigl( x, \ t \, e^{\pi i (1 + u / t) / m} \bigr) \quad (t > 0) , \qquad h(x, u) = (x, 0) \quad (t = 0) . $$
它是连续的，因为$|h(x, u) - (x, 0)| = t$，且它映入$S^{2k-1}$。当$u$从$-t$变到$t$时，$z_k$的辐角从$0$变到$2 \pi / m$。映射$\pi h$把$D^{2k-1}$的内部单射地映到满足$0 < \arg z_k < 2 \pi / m$的轨道上，这些轨道避开$\pi(H_k)$。再加上$\pi(H_k)$中的轨道，就得到全部$\pi(S^{2k-1})$。在$u = -t$处得到$\pi h(x, u) = \Phi_k(x)$。在$u = t$处，点$h(x, u) = (x, t \zeta)$与点$b \cdot (x, t \zeta) = (\rho(x), t)$在同一轨道，所以$\pi h(x, u) = \Phi_k(\rho(x))$。这些正是第3部分的粘合。归纳以$\pi(S^{2n-1}) = L$结束。
:::

对于$k = 2$，$2$-胞沿轨道映射$S^1 \to S^1 / (\mathbb{Z}/m)$附贴。在与$S^1$同胚的$S^1 / (\mathbb{Z}/m)$上用同胚$z \mapsto z^m$之后，这个回路绕圆周$m$圈。所以$2$-骨架是@ex:svk-cyclic上附有回路$z \mapsto z^m$的空间。于是，正如@prop:covr-lens中那样，@thm:cw-two-skeleton再次给出$\pi_1(L) \cong \mathbb{Z}/m$。

## 无限维复形

球面相互嵌套：$S^n \subseteq S^{n+1}$是最后一个坐标为$0$的点集。在每维有两个胞的结构中，$S^{n+1}$由$S^n$附贴两个$(n+1)$-胞（两个半球）得到。它们的并，在@def:cw-complex条件3的弱拓扑下，就是CW复形$S^\infty$。作为集合，$S^\infty$是只有有限多个非零项的真实数列$(x_1, x_2, \ldots)$全体，且满足$\sum x_i^2 = 1$。一个集合是闭集，当且仅当它与每个$S^n$的交都是闭集。

同样，$\mathbb{R}P^{n+1}$由$\mathbb{R}P^n$通过@prop:cw-projective附贴一个胞得到。它们的并，在弱拓扑下，是CW复形$\mathbb{R}P^\infty$，每个维度有一个胞。映射$x \mapsto -x$（来自$S^\infty$）交换每一维的两个胞，而$\mathbb{R}P^\infty$是$S^\infty$关于它的商空间，也作为空间成立。事实上，在两种拓扑中，集合$F$为闭集，当且仅当每个$F \cap \mathbb{R}P^n$在$S^n$中的原像都是闭集，因为$\mathbb{R}P^n = S^n / \{ \pm 1 \}$。复射影空间给出$\mathbb{C}P^\infty$，每个偶数维有一个胞。我们在@sec:cw-properties中证明$S^\infty$是可缩的，而任何球面$S^n$都不是可缩的。

::: check chk:cw-complexes
1. 给$S^1$赋予由三个$0$-胞和三个$1$-胞构成的结构。列出它所有的连通子复形。
2. 为什么$\mathbb{R}P^1$的开胞$e$不是$\mathbb{R}P^2$的子复形？包含它的最小子复形是什么？
3. 在@prop:cw-projective的证明中，作为$\mathbb{R}^3$中的直线，$g(\frac12, 0)$是$\mathbb{R}P^2$的哪个点？
:::
