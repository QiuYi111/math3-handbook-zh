---
title: 不动点与零点
---

$f \colon M \to M$的不动点，就是$f$的图像与对角线相交的点。向量场的零点是其流的不动点。因此，同一个相交数同时计算这两者，而上同调可以算出它。

## 对角线的类

设$M$是一个紧致、连通、定向的无边界流形，维数为$m \geq 1$。流形$M \times M$取乘积定向，对角线$\Delta$取流形$M$的定向。用$H^q(M)$表示德拉姆上同调。设$a_1, a_2, \dots$是$H^*(M)$的一组基，其中$a_i$的次数为$q_i$。由庞加莱对偶（@prop:drc-poincare-duality），存在一组对偶基$b_1, b_2, \dots$，其中$b_j$的次数为$m - q_j$，且
$$ \int_M a_i \wedge b_j = \delta_{ij} . $$ {#eq:oint-dual-basis}
当次数不同时$q_i \neq q_j$，形式$a_i \wedge b_j$的次数不是$m$，按定义积分$0$为零。设$\pi_1, \pi_2 \colon M \times M \to M$为两个投影。由@thm:pou-triangulation可知，流形$M$是有限CW复形。第6章给出了这种没有三角剖分的复形的同伦型。由Künneth公式（@thm:cup-kunneth）和德拉姆定理（@thm:drc-de-rham），乘积$\pi_1^*a_k \wedge \pi_2^*b_l$构成$H^*(M \times M)$的一组基。在这组基下
$$ [\eta_\Delta] = \sum_i (-1)^{q_i m} \, \pi_1^* b_i \wedge \pi_2^* a_i . $$ {#eq:oint-diagonal-class}

我们来验证这个公式。由@prop:oint-dual-form，只需对次数为$m$的形式$\omega = \pi_1^*a_k \wedge \pi_2^*b_l$验证规则@eq:oint-dual-rule，即只需对$q_k = q_l = q$验证。在对角线上，两个投影都是$M$的恒等映射。因此$\int_\Delta \omega = \int_M a_k \wedge b_l = \delta_{kl}$。另一边
$$ \pi_1^* b_i \wedge \pi_2^* a_i \wedge \pi_1^*a_k \wedge \pi_2^*b_l = (-1)^{q_i q} \, \pi_1^*(b_i \wedge a_k) \wedge \pi_2^*(a_i \wedge b_l) . $$
在$M \times M$上的积分是$(-1)^{q_i q} \int_M b_i \wedge a_k \int_M a_i \wedge b_l$。当$i \neq l$时，它是$0$。当$i = l$时，有$q_i = q$和$b_i \wedge a_k = (-1)^{(m - q)q} a_k \wedge b_i$，所以积分是$(-1)^{q^2 + (m - q)q} \delta_{kl} = (-1)^{qm} \delta_{kl}$。@eq:oint-diagonal-class中的因子$(-1)^{q_i m}$恰好使它成为$\delta_{kl}$，正如规则所要求的。

## 计算不动点

光滑映射$f$的不动点$x$是非退化的，如果$\det(1 - df_x) \neq 0$，即$1$不是$df_x \colon T_xM \to T_xM$的特征值。莱夫谢茨数$L(f)$是$f$在各同调群上的迹的交错和（@def:lef-number）。**莱夫谢茨不动点公式**说明，$L(f)$带符号地计算了$f$的不动点。

::: theorem thm:oint-lefschetz-count (莱夫谢茨不动点公式) {lean="none: Mathlib has no Lefschetz number and no intersection theory"}
设$M$是一个紧致、连通、定向的无边界流形，维数为$m \geq 1$。设$f \colon M \to M$是连续映射，其图像映射为$\gamma_f(x) = (x, f(x))$。

1. $I(\gamma_f, \Delta) = L(f)$.
2. 如果$f$光滑，且它的所有不动点都是非退化的，那么不动点只有有限个，且
$$ \sum_{f(x) = x} \operatorname{sign} \det(1 - df_x) = L(f) . $$ {#eq:oint-lefschetz}
:::

::: proof
1. 两边只依赖于$f$的同伦类，因此可以设$f$是光滑的。由@thm:oint-intersection-form和@eq:oint-diagonal-class
$$ I(\gamma_f, \Delta) = \int_M \gamma_f^* \eta_\Delta = \sum_i (-1)^{q_i m} \int_M b_i \wedge f^* a_i . $$
设$f^*a_i = \sum_j c_{ji} a_j$，其中只出现满足$q_j = q_i$的$j$。则$\int_M b_i \wedge f^*a_i = c_{ii} (-1)^{(m - q_i) q_i}$。符号$(-1)^{q_i m + (m - q_i) q_i}$等于$(-1)^{q_i}$。所以和为$\sum_q (-1)^q \operatorname{tr}(f^* | H^q(M))$。空间$H^q(M)$与$H_q(M; \mathbb{R})$对偶，而$f^*$是$f_*$的转置（@thm:drc-de-rham，@thm:coh-uct）。因此迹就是$f_*$的迹，在$\mathbb{Q}$上也是如此，和就是$L(f)$。

2. 设$A = df_x$为$T_xM$的一组正基中的矩阵。由@eq:oint-sign，$\gamma_f$与$\Delta$在$x$处的交叉符号，与下面的符号相同：
$$ \det \begin{pmatrix} I & I \\ A & I \end{pmatrix} = \det \begin{pmatrix} I & I \\ 0 & I - A \end{pmatrix} = \det (I - A) . $$ {#eq:oint-graph-det}
所以$\gamma_f \pitchfork \Delta$当且仅当所有不动点都是非退化的。式@eq:oint-lefschetz的左边是$I(\gamma_f, \Delta)$。
:::

结果@thm:lef-lefschetz表明，如果$L(f) \neq 0$，那么$f$有不动点。对不动点非退化的光滑映射，我们现在知道了不动点有多少个，并知道它们的符号。

::: example ex:oint-fixed-points (三个映射)
*$S^2$的一个旋转*，旋转角$s$不是$2\pi$的整数倍，它固定两个极点。在极点处，$df$是角度为$\pm s$的旋转，并且$\det(1 - df) = 2 - 2\cos s > 0$。这个和是$2$，并且$L = 1 + 1 = 2$。

*$T^2$上矩阵为$A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$的映射。* 这里$\det(1 - A) = (-1) \cdot 0 - 1 = -1$。由@thm:lef-torus，只有一个不动点$\mathbf{0}$，符号为$-1$。在$H_0$、$H_1$、$H_2$上的迹分别是$1$、$3$、$1$，所以$L = 1 - 3 + 1 = -1$。

*$S^1$上的映射$z \mapsto z^d$。* 迹是$1$和$d$，所以$L = 1 - d$。当$d \neq 1$时，有$|d - 1|$个不动点，满足$df = d$。每个不动点的符号都是$1 - d$。
:::

## 向量场的流

设$V$是紧致、无边界流形上的光滑向量场，$\theta_t$是它的流，它对所有$t$都有定义（@thm:vff-compact-complete）。$V$的零点是每个$\theta_t$的不动点。周期为$t$的闭轨道也由$\theta_t$的不动点组成，但当$t \neq 0$很小时不存在这样的轨道。@fig:oint-flow展示了最小的例子。

::: figure fig:oint-flow {fig=g9-oint-flow width=0.95}
(a) 圆$\mathbb{R}/\mathbb{Z}$上的场$v(x) = \frac{1}{2\pi}\sin(2\pi x)$。它从$0$出发，到达$\frac{1}{2}$。(b) 当$t = 0.8$时，$\theta_{-t}$的图像$\Gamma$与对角线$\Delta$只在两个零点处相交。在$0$处，$\Gamma$的斜率小于$1$，所以$1 - \theta_{-t}' > 0$。在$\frac{1}{2}$处，斜率大于$1$。这些符号是这些指数。
:::

::: lemma lem:oint-short-time (短时间内流的不动点) {lean="none: Mathlib has no index of a zero of a vector field"}
设$M$是$m \geq 1$维的无边界紧流形，$V$是光滑向量场，其所有零点都是非退化的，其流为$\theta_t$。存在$\varepsilon > 0$使得

1. 当$0 < |t| < \varepsilon$时，$\theta_t$的不动点恰好是$V$的零点；
2. 对于$0 < t < \varepsilon$及每一个零点$p$，$\det \bigl( 1 - d(\theta_{-t})_p \bigr)$的符号为$\operatorname{ind}_p(V)$。
:::

::: proof
设$x_0 \in M$，并在$x_0$的坐标卡中讨论。当$|t|$较小且$x$在$x_0$附近时
$$ \theta_t(x) - x = \int_0^1 \frac{\partial}{\partial s} \theta_{st}(x) \, ds = t \, G(t, x) , \qquad G(t, x) = \int_0^1 V(\theta_{st}(x)) \, ds . $$ {#eq:oint-quotient}
函数$G$是光滑的，且$G(0, x) = V(x)$。当$t \neq 0$时，点$x$是$\theta_t$的不动点，当且仅当$G(t, x) = \mathbf{0}$。

*在零点$p$附近。* 映射$(t, x) \mapsto (t, G(t, x))$在$(0, p)$处的导数是可逆的，因为$dV_p$可逆。因此，当$|t| < \varepsilon_p$且$x$属于邻域$O_p$内时，该映射是单射（@thm:tgt-inverse-function）。对所有这些$t$都有$G(t, p) = \mathbf{0}$，所以没有其他$x \in O_p$满足$G(t, x) = \mathbf{0}$。

*远离零点。* 若$V(x_0) \neq \mathbf{0}$，则在$(0, x_0)$附近的所有$(t, x)$都有$G(t, x) \neq \mathbf{0}$。集合$M \setminus \bigcup_p O_p$是紧的，所以有限多个这样的邻域就能覆盖它。零点也只有有限多个，因此存在一个公共的$\varepsilon$适用于第一部分。

*符号。* 在点$p$处，用$-t$代替$t$，对@eq:oint-quotient求导，得到$1 - d(\theta_{-t})_p = t \, D_xG(-t, p)$。行列式为$t^m \det D_xG(-t, p)$。当$t > 0$较小时，它的符号与$\det D_xG(0, p) = \det dV_p$相同，根据@lem:oint-index-diffeo，这就是指数。
:::

时间$-t$是正确的。对于时间$t > 0$，$\det(1 - d\theta_t)$的符号是$(-1)^m \operatorname{ind}_p(V)$。

## 庞加莱-霍普夫定理

现在把这个公式应用于向量场的流。所得结果就是**流形上的庞加莱-霍普夫定理**。

::: theorem thm:oint-poincare-hopf (流形上的庞加莱-霍普夫定理) {lean="none: Mathlib has no index of a zero of a vector field"}
设$M$为无边界的紧流形，$V$是$M$上的连续向量场，且只有有限多个零点。则
$$ \sum_{V(p) = 0} \operatorname{ind}_p(V) = \chi(M) . $$ {#eq:oint-poincare-hopf}
:::

::: proof
当$m = 0$时，两边都是点的个数。设$m \geq 1$。两边对连通分支具有可加性，所以设$M$是连通的。由@thm:pou-triangulation，$\chi(M)$有定义；由@prop:lef-homotopy-invariance，它等于$L(\mathrm{id}_M)$。

*$M$是可定向的。* 证明@thm:oint-index-sum的第1步给出了一个光滑向量场，其零点非退化，且指数之和相同。所以设$V$为这样的场，并按@lem:oint-short-time所述选取$t$，使$0 < t < \varepsilon$成立。由$\theta_{-st}$和$s \in [0, 1]$，映射$\theta_{-t}$同伦于恒等映射。因此
$$ \chi(M) = L(\theta_{-t}) = \sum_{\theta_{-t}(p) = p} \operatorname{sign} \det \bigl( 1 - d(\theta_{-t})_p \bigr) = \sum_{V(p) = 0} \operatorname{ind}_p(V) . $$

*$M$不可定向。* 设$\pi \colon \widetilde{M} \to M$为定向双覆盖（@prop:stk-double-cover）。它是紧致的有向流形，且$\pi$是局部微分同胚。场$\widetilde{V}(q) = d\pi_q^{-1}(V(\pi(q)))$在$V$的每个零点$p$上方有两个零点，由@lem:oint-index-diffeo，这两个零点的指数都是$\operatorname{ind}_p(V)$。所以$V$的指数和的2倍等于$\widetilde{V}$的指数和，即$\chi(\widetilde{M})$。由@prop:cell-covering-euler得$\chi(\widetilde{M}) = 2\chi(M)$。
:::

对于有向曲面，这是G3中的一个定理。G5证明了一般情形下的一个推论：满足$\chi(M) \neq 0$的闭流形上不存在没有零点的场（@thm:lef-euler）。现在，每个只有有限多个零点的场都算出$\chi(M)$。

## 无零点的向量场

若$\chi(M) = 0$，向量场仍可能有零点，但它们的指数会相互抵消。度定理让我们可以去掉这些零点。

::: theorem thm:oint-hopf-field (无零点的向量场) {lean="none: Mathlib has no index of a zero of a vector field"}
设$M$为无边界的紧连通流形，维数为$m \geq 1$。则$M$上存在无零点的光滑向量场，当且仅当$\chi(M) = 0$。
:::

::: proof
若存在无零点的向量场，则由@thm:oint-poincare-hopf得$\chi(M) = 0$。现在设$\chi(M) = 0$。对$m = 1$，该流形是圆，它有向量场$\partial_\theta$。设$m \geq 2$。如同@thm:oint-index-sum证明的第2步，选取光滑向量场$w_i$，使它们在每个$x$处张成$T_xM$。由@thm:trnv-parametric，某个向量场$V = \sum_i s_i w_i$横截于零截面，故其零点是退化的。由@lem:oint-move-points，存在$M$的微分同胚$\phi$，把所有零点移入一个坐标卡中的闭球$B$的内部。把$V$换成向量场$\phi_*V$，其指标不变。在$B$上它是映射$v \colon B \to \mathbb{R}^m$。由@lem:oint-direction，$v/|v|$在$\partial B$上的次数等于指标之和，即$\chi(M) = 0$。于是，如同@thm:oint-hopf-degree证明的第1步，存在无零点的连续映射$g \colon B \to \mathbb{R}^m$，且在$\partial B$上$g = v$。在$B$上取$g$、在$B$外取$V$的向量场连续且无零点。它的长度在$M$上取到正的最小值，因此与它足够接近的光滑向量场也没有零点。
:::

在$0$维时，唯一的场是零场，且$\chi(M) > 0$。因此，在所有闭连通曲面中，只有环面和克莱因瓶存在无零点的场。由@prop:pdual-odd-euler，每个奇维数的闭流形都存在这样的场。对于$S^1$和$S^3$，我们可以写出它；而对于一般的$3$维流形，定理只给出它的存在性，没有给出公式。

::: check chk:oint-poincare-hopf
1. 闭合曲面上的场有三个零点，它们的指标分别为$2$、$-1$和$-3$。可能是哪些曲面？
2. @fig:oint-flow中圆上的场为什么其和为$0$？@eq:oint-lefschetz对它的流说了什么？
3. 是否存在次数为$1$且没有不动点的映射$f \colon S^2 \to S^2$？次数为$-1$的呢？
:::
