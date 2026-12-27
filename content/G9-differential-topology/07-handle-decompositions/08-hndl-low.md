---
title: 第3维和第4维
---

在第$3$维中，柄分解是曲面上曲线的一张图。在第$4$维中，它是空间中一条链环的图，并带有整数。本节从这样的图中读出同调和相交形式。

## 两个手柄体

柄体$V_g$是一个球，上面有$g$个指标为$1$的柄（@ex:hndl-solid）。它的边界是亏格为$g$的曲面。

::: definition def:hndl-heegaard (海格尔分裂) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$M$为一个闭合的连通定向三维流形。$M$的一个**海格尔分裂**（Heegaard splitting）的亏格为$g$，是指一个闭合曲面$\Sigma \subset M$，它将$M$分割成两个亏格为$g$的柄体，且这两个柄体有相同的边界$\Sigma$。
:::

::: proposition prop:hndl-heegaard (海尔加德分裂存在) {lean="none: Mathlib has no Morse functions"}
每个闭的连通定向三维流形都有一个亏格分裂。
:::

::: proof
取一个分步构造，它含有一个0柄和一个3柄，按指标排序（@prop:hndl-one-zero-handle）。令$H_1 = W_{(1)}$为0柄连同所有$g$个指标为$1$的柄。它可定向，因为$M$可定向。所以由@ex:hndl-solid得$H_1 \cong V_g$。令$H_2$为其余部分，即2柄和3柄。在对偶分解（@prop:hndl-dual）中，这是一只含有$g'$个指标为$1$的柄的0柄。所以$H_2 \cong V_{g'}$。两者的边界相同，都是$\Sigma$，且$\chi(\Sigma) = 2 - 2g = 2 - 2g'$。因此$g = g'$。
:::

在$\Sigma$上的两组曲线描述了分裂：1-柄的带圈边界，这些边界在$H_1$中界定盘；以及2-柄的连接圈，这些圈在$H_2$中界定盘。对于$g = 1$，它们是位于环面上的两条曲线，如@fig:hndl-heegaard所示。

::: figure fig:hndl-heegaard {fig=g9-hndl-heegaard width=0.85}
一个亏格为$1$的分裂。正方形是环面$\Sigma$，其对边粘合在一起。竖线是1柄的腰圆$B$。另一条曲线是为透镜空间$L(5, 2)$的2柄的粘附圆$S$。这两条曲线在五个点相交。
:::

::: example ex:hndl-genus-one (亏格$1$)
由@ex:tubn-solid-tori，两个实心环面给出$S^3$、$S^2 \times S^1$或透镜空间$L(p, q)$，其中$p \geq 2$。对$S^3$我们有$D_2 = (1)$，对$S^2 \times S^1$我们有$D_2 = (0)$，对$L(p, q)$我们有$D_2 = (p)$，符号不计。这是$S \cap B$在@fig:hndl-heegaard中的点数，其中所有符号都相同。一对标准的指标$1$和$2$使每个分裂的亏格增加$1$（@prop:hndl-standard-pair）。
:::

## 手术

一个柄会改变边界。无需考虑下面的流形就能描述这种变化，这很有用。

::: definition def:hndl-surgery (球面上的手术) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$M$是一个无边界的$m$维流形，$0 \leq \lambda \leq m + 1$，并设$\varphi \colon S^{\lambda-1} \times D^{m-\lambda+1} \to M$是一个嵌入。该流形
$$ M_\varphi = \bigl( M \setminus \varphi(S^{\lambda-1} \times \operatorname{int} D^{m-\lambda+1}) \bigr) \cup_{\varphi} \bigl( D^\lambda \times S^{m-\lambda} \bigr) , $$ {#eq:hndl-surgery}
沿$S^{\lambda-1} \times S^{m-\lambda}$粘合，它是由对$M$作$\lambda - 1$维球面上的**手术**得到的。**手术的迹**是$(m+1)$维流形$M \times [0, 1] \cup_\varphi (D^\lambda \times D^{m+1-\lambda})$，它带有一个柄粘在$M \times 1$上。
:::

所以一根管子消失了，另一根边界相同的管子进来了。对$\lambda = 0$，一个新的球面$S^m$出现在$M$旁边；对$\lambda = m + 1$，一个球面$S^m$消失。对$m = 2$和$\lambda = 1$，曲面的两个圆盘被一根管子替代。

::: proposition prop:hndl-trace (迹) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$M$和$M'$是闭的$m$维流形。

1. 从$M$到$M_\varphi$的一次手术的迹，其边界是$M \sqcup M_\varphi$。它有一个Morse函数，恰有一个临界点，指标为$\lambda$，该函数在$M$上和$M_\varphi$上都是常数。
2. 对腰球面$0 \times S^{m-\lambda} \subset M_\varphi$连同它的管子$D^\lambda \times S^{m-\lambda}$作手术，又得到$M$。它的迹就是第一次手术的迹，上下颠倒过来。
3. 存在紧流形$W$，使$\partial W \cong M \sqcup M'$成立，当且仅当$M'$可由$M$经有限次手术得到，在微分同胚意义下。
4. 设$M$有定向。对$\lambda \neq 1$，迹有定向，它在$M \times [0, 1]$上是积定向。对$\lambda = 1$，这成立当且仅当$\varphi$在两个圆盘$\pm 1 \times D^m$中的一个上保持定向，在另一个上反转定向。
:::

::: proof
*第1部分。* 由@lem:hndl-side的第1部分，上边界是$M_\varphi$，边缘处的领口如@prop:tubn-gluing那样。该函数就是@prop:hndl-function的函数，用于一个柄。

*第2部分。* 由@prop:hndl-dual，迹也是$M_\varphi$的领口，并带有一个指标为$m + 1 - \lambda$的柄。它的粘附球面是腰球面，其粘附映射是$D^\lambda \times S^{m-\lambda}$的包含映射。对这个柄应用第1部分可知，另一端，也就是$M$，是由$M_\varphi$经此次手术得到的。

*第3部分。* 如果有若干次手术，把它们的迹叠放在一起（@prop:tubn-gluing）。如果给定$W$，就取相对于$M$的柄分解（@cor:hndl-existence）。由第1部分，每个柄通过一次手术改变上边界。我们从$M$开始，到$M'$结束。

*第4部分。* 由@lem:hndl-side的第5部分，$\varphi$必须反转砖块侧面的定向。对$\lambda = 0$，没有侧面。对$\lambda \geq 2$，侧面是连通的，砖块的两种定向中有一种是正确的。对$\lambda = 1$，两个圆盘$\pm 1 \times D^m$的边界定向彼此相反，无论砖块取哪种定向。
:::

::: example ex:hndl-surgery-sphere (三维球面上的手术)
取$S^3$中的平凡结，其标架数为$0$，且$\lambda = 2$。其余部分$S^3 \setminus \varphi_0(S^1 \times \operatorname{int} D^2)$是围绕圆$z_1 = 0$的实心环面。由@eq:hndl-unknot-framing，它的经线是平行结$\varphi_0(S^1 \times w)$，标架数为$|w| = 1$。新部分$D^2 \times S^1$的经线是$S^1 \times w$，而$\varphi_0$把它们粘到这些曲线上。由@ex:tubn-solid-tori，结果就是$S^2 \times S^1$。
:::

## 带标架的链环

设$L = K_1 \sqcup \dots \sqcup K_c$是$S^3$中的链环，即若干个打结的圆的互不相交的并，每个都带有定向。给每个$K_i$一个标架。由@eq:hndl-framing-number，标架是一个整数$n_i = \operatorname{lk}(K_i, K_i')$。沿$L$把$c$个指标为$2$的柄按这些标架粘到$D^4$上，把结果记为$W_L$。它可定向，我们取延拓$D^4 \subset \mathbb{C}^2$定向的那个定向。它有一个分解，含有一个0柄和$c$个指标为$2$的柄。所以$H_2(W_L) = \mathbb{Z}^c$，以有向核心为基$e_i$，且$H_1(W_L) = H_3(W_L) = 0$。边界$\partial W_L$是闭的连通三维流形，它由$S^3$经$c$次手术得到。

带标架链环的*环绕矩阵*是如下对称矩阵
$$ Q_L = (q_{ij}) , \qquad q_{ij} = \operatorname{lk}(K_i, K_j) \ \text{ for } i \neq j , \qquad q_{ii} = n_i . $$ {#eq:hndl-linking-matrix}
@fig:hndl-link展示了一个例子。有两个工具把标架连接到相交形式上。

::: lemma lem:hndl-seifert (一个结界定一个曲面) {lean="none: Mathlib has no regular values of maps between manifolds"}
每个有向结$K \subset S^3$都是紧致定向曲面$F \subset S^3$的定向边界。在$K$的一个小管里，这个曲面是一个沿平行结的环带，其标架数为$0$。
:::

::: proof
结不经过球面上的一个点，所以我们可在$\mathbb{R}^3$中工作。只对第二条曲线$K$积分@eq:oint-gauss，得到$\mathbb{R}^3 \setminus K$上的一个$1$形式$\omega$，对每条闭曲线$\gamma$有$\int_\gamma \omega = \operatorname{lk}(\gamma, K)$。环绕数是同伦不变量，所以$\omega$是闭形式。它的所有周期都是整数。

*在结附近。* 取$K$的一根管子$S^1 \times D^2$，坐标为$(z, y)$，带有标架数为$0$的标架。曲线$S^1 \times w_0$和$z_0 \times S^1$上$\omega$的周期分别是$0$和$\pm 1$。这两条曲线生成$S^1 \times (D^2 \setminus 0)$的一维同调。所以在这个集合上$\omega = \pm \frac{1}{2\pi} d(\arg y) + dh$，其中$h$是一个光滑函数。令$\rho$是一个光滑函数，它在$K$附近等于$1$，且支集在这根管子内，并把$\omega$换成$\omega - d(\rho h)$。周期保持不变。

*映到圆上的映射。* 固定一个点$x_0$。由于周期是整数，$g(x) = \int_{x_0}^x \omega$是定义良好的光滑映射$\mathbb{R}^3 \setminus K \to \mathbb{R}/\mathbb{Z}$，满足$dg = \omega$。当$|x|$很大时，该形式被$|x|^{-2}$的一个倍数所界住。所以$g$在无穷远处有极限$g_\infty$。由@thm:pou-sard，存在一个正则值$c \neq g_\infty$。令$F = g^{-1}(c) \cup K$。这个集合有界且闭。在$K$之外，它是一个无边界的定向曲面；在$K$附近，它是$\arg y$取固定值的点集，再加上$K$。所以$F$是一个紧致定向曲面，其边界为$\pm K$。如果符号是$-1$，就改变$F$的定向。
:::

::: lemma lem:hndl-form-count (该形式计算交叉数) {lean="none: Mathlib has no intersection numbers of submanifolds"}
设$W$为紧致有向$4k$维流形，$k \geq 1$，且设$S, T \subset \operatorname{int} W$为维度为$2k$的闭有向子流形。设$a, b \in H^{2k}(W, \partial W)$包含$D(a) = [S]$与$D(b) = [T]$，且位于$H_{2k}(W)$中。则$Q_W(a, b) = S \cdot T$。
:::

::: proof
设$X$是$W$（@def:tubn-double）的双重，且为闭合的、有向的，使得$i \colon \operatorname{int} W \to X$保持方向。若$\partial W = \emptyset$，则$X = W$。零延拓是一个映射$e \colon H^{2k}(W, \partial W) \cong H^{2k}_c(\operatorname{int} W) \to H^{2k}(X)$。它在$\operatorname{int} W$上的限制是$j^*$，且由帽积的自然性可知$D_X(e(b)) = i_* D(b) = [T]$。

在$\mathbb{R}$上运算，并使用@thm:drc-de-rham。设$\eta_T$为$T$在$X$中的对偶形式。由@prop:oint-dual-form可知，对每个闭的$2k$-形式$\omega$，有$\langle \omega, [T] \rangle = \int_X \eta_T \wedge \omega = \langle \omega, D_X[\eta_T] \rangle$。因此$D_X[\eta_T] = [T]$，且由@thm:pdual-closed得$[\eta_T] = e(b)$在$H^{2k}(X; \mathbb{R})$中成立。由@prop:hndl-radical的第1部分以及形式的对称性，
$$ Q_W(a, b) = \langle j^*b, D(a) \rangle = \langle e(b), i_*[S] \rangle = \int_S \eta_T = S \cdot T , $$
其中最后一步用的是@thm:oint-intersection-form。
:::

::: proposition prop:hndl-linking-matrix (环绕矩阵) {lean="none: Mathlib has no intersection form of a manifold"}
设$L \subset S^3$为一个带框架的链环，其环绕矩阵为$Q_L$。

1. 在$H^2(W_L, \partial W_L)$的基$D^{-1}(e_1), \dots, D^{-1}(e_c)$下，$W_L$的相交形式的矩阵为$Q_L$。
2. $H_1(\partial W_L) \cong \mathbb{Z}^c / Q_L \mathbb{Z}^c$。所以这个群有限，当且仅当$\det Q_L \neq 0$，此时它有$|\det Q_L|$个元素。
3. $\partial W_L$的同调恰等于$S^3$的同调，当且仅当$\det Q_L = \pm 1$。
:::

::: proof
*第1部分.* 设$\overline{F}_i$是$S^3$中的一个紧致定向曲面，边界为$K_i$（@lem:hndl-seifert）。我们用三块构造一个闭曲面$\Sigma_i \subset W_L$。第一块是柄$h_i$的核心。第二块是$D^4$中满足$x \in K_i$且$r_i \leq r \leq 1$的点构成的环带$rx$。第三块是半径为$r_i < 1$的球面中的曲面$r_i \overline{F}_i$。我们沿边$r_iK_i$把它修圆。将$\Sigma_i$定向，使其在核心上的定向与核心一致。于是它在$H_2(W_L) \cong H_2(W_L, D^4)$中的类为$e_i$。在核心的边界上，核心的外法向量指向$D^4$。所以在环带上$(-\partial_r, \dot{K}_i)$为正。环带另一端的外法向量为$-\partial_r$，所以在此处$\Sigma_i$必须从$\overline{F}_i$一侧在$r_iK_i$上诱导出与其边界定向相反的定向。因此$\Sigma_i$在第三块上的定向与$\overline{F}_i$相反。

设$i \neq j$，选取$r_i < r_j$。两个核心不相交，两个结也不相交，且曲面$r_i \overline{F}_i$位于所有$\Sigma_j$的深处。因此$\Sigma_i$与$\Sigma_j$仅在半径为$r_j$的球面上相交，其中$K_i$上的环带经过$r_j \overline{F}_j$。我们可以假设$K_i$与$\overline{F}_j$横截相交。在交叉处，符号为基底
$$ \bigl( (-\partial_r, \dot{K}_i), \, -T\overline{F}_j \bigr) \ \sim \ \bigl( \partial_r, \dot{K}_i, T\overline{F}_j \bigr) , $$
其中两个符号相消。由于$S^3$是球的边界，这是$(\dot{K}_i, T\overline{F}_j)$在$S^3$中的符号。它等于$(T\overline{F}_j, \dot{K}_i)$的符号，因为$\overline{F}_j$的维数为偶数。由@prop:oint-linking-bound可知，和为$\operatorname{lk}(K_j, K_i)$。所以$\Sigma_i \cdot \Sigma_j = q_{ij}$。

对于$i = j$，设$\Sigma_i'$是按同样方式，由$h_i$中的平行盘$D^2 \times w_0$、平行结$K_i'$以及$K_i'$所围的曲面得到的曲面。它的类也是$e_i$，因为平行盘在柄中与核心同伦。同样的计数得到$\Sigma_i \cdot \Sigma_i' = \operatorname{lk}(K_i', K_i) = n_i$。现在使用@lem:hndl-form-count。

*第2部分.* 设$W = W_L$。该对的序列中包含
$$ H^2(W, \partial W) \xrightarrow{j^*} H^2(W) \to H^2(\partial W) \to H^3(W, \partial W) \cong H_1(W) = 0 . $$ {#eq:hndl-boundary-sequence}
由@thm:coh-uct可得$H^2(W) = \operatorname{Hom}(H_2(W), \mathbb{Z}) = \mathbb{Z}^c$，连同$e_i$的对偶基。由于$\langle j^*D^{-1}(e_j), e_i \rangle = Q_W(D^{-1}(e_j), D^{-1}(e_i)) = q_{ij}$，$j^*$的矩阵为$Q_L$。所以$H^2(\partial W) \cong \mathbb{Z}^c / Q_L\mathbb{Z}^c$，由@thm:pdual-closed得$H^2(\partial W) \cong H_1(\partial W)$。元素个数来自Smith标准形（@thm:fab-smith）。

*第3部分.* 若$\det Q_L = \pm 1$，则$H_1(\partial W) = 0$。由对偶性，$H_2(\partial W) \cong H^1(\partial W) = \operatorname{Hom}(H_1(\partial W), \mathbb{Z}) = 0$。另一方向见第2部分。
:::

::: figure fig:hndl-link {fig=g9-hndl-link width=0.95}
一个有三个分量的带框架链环及其环绕矩阵。链中相邻的分量环绕一次，第一个结与最后一个结不环绕。
:::

如果$h_i$以符号$m$滑过$h_j$，则$H_2(W_L)$的基元素$e_i$被替换为$e_i + m e_j$。所以
$$ Q_L' = P^{\mathsf{T}} Q_L P , \qquad n_i' = n_i + n_j + 2m \operatorname{lk}(K_i, K_j) . $$ {#eq:hndl-slide-form}
## 例

::: example ex:hndl-framed-unknot (框架为$n$的平凡结)
设$W_n$为$D^4$沿$\varphi_n$上的一个2柄加的@eq:hndl-unknot-framing。它的形式为$(n)$，且$H_1(\partial W_n) = \mathbb{Z}/n$。我们可以说得更多：$\partial W_n$是

- 当$n = 0$时为$S^2 \times S^1$，当$n = \pm 1$时为$S^3$；
- 当$|n| \geq 2$时为透镜空间$L(|n|, 1)$，取它的两个定向之一。

*证明.* 新的边界由$V_1 = D^2 \times S^1$构成，来自柄，坐标为$(x, y)$，以及实心环面$V_2 = S^3 \setminus \varphi_n(S^1 \times \operatorname{int} D^2)$。在$V_2$中，盘的坐标为$z_1$，相差一个因子，圆的坐标为$z_2/|z_2|$。点$(x, y)$带有$|x| = |y| = 1$，被粘合到$\varphi_n(x, y)$，在方向$x$上为$z_1$，在方向$yx^n$上为$z_2$。在角度上这是
$$ (\alpha, \beta) \mapsto (\alpha, \ \beta + n\alpha) , \qquad A = \begin{pmatrix} 1 & 0 \\ n & 1 \end{pmatrix} . $$ {#eq:hndl-unknot-gluing}
现在@ex:tubn-solid-tori给出这个列表，其中$c = n$，$a = 1$。由@eq:tubn-lens-matrix，$L(m, r)$模$m$等于$a \equiv \pm r$，所以$r = 1$。

*框架$1$.* 由@ex:mrse-cpn，去掉一个开球的$\mathbb{C}P^2$是$p_0$附近的一个球加一个2柄。柄的核心位于经过$p_0$和$p_1$的复直线$z_2 = 0$上。这条直线与$p_0$附近的小球面交于$\{(z, 0)\}$形状的圆，所以粘接球面是平凡结。闭曲面$\Sigma_1$与这条直线同调，由@ex:oint-projective-plane，在复定向下它的自交数为$1$。所以框架为$1$：去掉一个球的$W_1$就是$\mathbb{C}P^2$，而$W_{-1}$是同一流形取另一个定向。
:::

::: example ex:hndl-hopf-link (框架为$0$、$0$的Hopf链环)
将$S^2 \times S^2$的每个因子切成两个盘，$S^2 = D_- \cup D_+$。这样得到四块。其中一块$D_- \times D_-$是一个球（@ex:tubn-disc-product）。一块$D_+ \times D_-$是粘接球面为$\partial D_- \times 0$的2柄，而$D_- \times D_+$是粘接球面为$0 \times \partial D_-$的2柄。最后一块$D_+ \times D_+$是一个4柄。带框架链环需要不相交的管。所以我们把两个2柄的管稍微变细，并把其余部分交给4柄。因此，去掉一个开球的$S^2 \times S^2$是$W_L$，其中$L$是由边界$D_- \times D_-$中的两个圆圈$\{(z_1, 0)\}$和$\{(0, z_2)\}$组成的两个平凡结的链环。这就是@ex:hndl-unknot-framings中的Hopf链环。

我们从$W_L$中的曲面读出矩阵。球面$S^2 \times 0$是第一个柄的核心加上球中的盘$D_- \times 0$，所以它的类为$e_1$。对于$w \in \operatorname{int} D_-$、$w \neq 0$，球面$S^2 \times w$的类相同，并且与$S^2 \times 0$不相交。所以由@lem:hndl-form-count和@prop:hndl-linking-matrix得$n_1 = 0$，同理得$n_2 = 0$。球面$S^2 \times 0$和$0 \times S^2$横截地交于一点。所以$q_{12} = \pm 1$，并且我们给第二个圆定向，使其为$1$：
$$ Q = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$ {#eq:hndl-hopf-matrix}
边界是$S^3$，与$\det Q = -1$及第3部分一致。符号差为$0$。
:::

::: example ex:hndl-e8 (八个结与矩阵$E_8$)
图$E_8$是有八个顶点的树：一个顶点引出三条臂，长度分别为$1$、$2$和$4$。对每个顶点取一个框架为$2$的平凡结。从中间顶点开始，沿各臂向外走。每个新顶点的结是前一个顶点结周围的一个小圆，二者沿边构成一个小Hopf链环。所以若两个结的顶点由一条边连接，这两个结环绕一次；否则不环绕。由于图是树，我们可以依次给这些结定向，使得各边上的环绕数为$1$。那么$Q$的对角线元素为$2$，每条边对应元素为$1$，其余位置为$0$。

*行列式.* 从末端逐项消去一条臂。沿一条臂的主元依次为$2$、$2 - \frac12 = \frac32$、$2 - \frac23 = \frac43$、$\frac54$，所以长度为$k$的臂的乘积为$k + 1$，并从中间顶点的对角元素中减去$\frac{k}{k+1}$。最后一个主元是
$$ 2 - \tfrac12 - \tfrac23 - \tfrac45 = \tfrac{1}{30} , \qquad \det Q = 2 \cdot 3 \cdot 5 \cdot \tfrac{1}{30} = 1 . $$ {#eq:hndl-e8-determinant}
所有主元都为正。所以$Q$是正定的，4维流形$W$的符号差是$8$。由@prop:hndl-linking-matrix，3维流形$\partial W$与$S^3$同调。它不是$S^3$：这就是庞加莱1904年发现的流形，其基本群有$120$个元素[@gompfstipsicz1999]。练习@exr:hndl-poincare-sphere对此进行了讨论。@sec:hndl-computing的程序再次计算了行列式和余核。
:::

## 关于链环的两个定理

哪些闭的3维流形是这样的$W_L$的边界？何时两个带框架的链环给出同一个流形？

::: theorem thm:hndl-lickorish-wallace (Lickorish与Wallace) {lean="none: Mathlib has no surgery on manifolds"}
每个闭的、连通的定向3维流形都微分同胚于$\partial W_L$，其中$L$是$S^3$中的带框架链环。
:::

我们不证明它[@lickorish1962；@wallace1960]。Lickorish的证明从一个Heegaard分裂出发，把曲面的粘合映射写成沿曲线的扭转之积。每次扭转是沿一条框架为$\pm 1$的曲线做手术。这些扭转生成粘合映射群，这是关于曲面的一个定理，本书没有收录。

::: theorem thm:hndl-kirby (基比) {lean="none: Mathlib has no surgery on manifolds"}
设$L$和$L'$是$S^3$中的带边框的链环。若一个链环可通过同伦与有限次两种操作从另一个链环得到，则存在一个保持方向的微分同胚，将$\partial W_L$映射到$\partial W_{L'}$。第一类操作是添加或移除一个带有边框$\pm 1$的平凡结，该平凡结由一个将其与其他部分分离的球面所界定。第二类操作是将一个2-柄沿另一个2-柄滑动。
:::

我们已看到一个方向：滑动不会改变$W_L$，直到微分同胚。第一次移动是在边界连通和中添加一个$W_{\pm 1}$的@ex:hndl-framed-unknot，以及$\partial W_{\pm 1} = S^3$。我们不证明另一个方向@kirby1978。这需要临界点产生和消失的函数族，而我们目前尚无相关工具。

::: check chk:hndl-low
1. $S^3$的分裂的亏格是什么？当加入索引对$1$、$2$后呢？
2. 在$S^2$的两个点上做手术。可能的结果是什么？
3. 计算霍普夫链环在框架$2$和$3$下的$H_1(\partial W_L)$。
4. $W_L$的边界是$S^2 \times S^1$。什么是$\det Q_L$？
5. 滑动霍普夫链的一个组件，带着$0$、$0$的纽结框架，越过另一个组件。新的矩阵是什么？
:::
