---
title: 向量场的零点
---

流形上的向量场是到随点而变的空间的映射。在某个零点附近取坐标图，场就变成到$\mathbb{R}^m$的映射。它在小球面上的方向有一个度。

## 指数

::: definition def:oint-index (零点的指标) {lean="none: Mathlib has no degree of maps between spheres of higher dimension"}
设$V$是维数为$m \geq 1$的流形$M$上的连续向量场。设$p \in M \setminus \partial M$是$V$的孤立零点。在$p$处的坐标图中，场是映射$v$，从$\mathbb{R}^m$的开子集到$\mathbb{R}^m$。设$B$是以$p$的像为中心、且$v$在其中没有其他零点的闭球。$p$的**孤立零点的指标**是
$$ \operatorname{ind}_p(V) = \deg \Bigl( \frac{v}{|v|} \colon \partial B \to S^{m-1} \Bigr) . $$ {#eq:oint-index}
若$V$在$p$附近光滑，且该点处的导数$dv$可逆，则称零点为*非退化的*。在$0$维流形上，每个点都是零点，且其指标为$1$。
:::

由@lem:oint-direction的第1部分，球的半径无关紧要。当$m = 1$时，球面$S^0$由两点组成。若$v$由负变正，指标为$1$；若由正变负，指标为$-1$；若不变号，指标为$0$。不需要$M$的定向。若反射坐标图，球面$\partial B$和目标$S^{m-1}$都被反射，度不变。但换坐标图不一定线性，所以这需要证明。

::: lemma lem:oint-index-diffeo (指标与坐标图无关) {lean="none: Mathlib has no degree of maps between spheres of higher dimension"}
设$p$是连续域$V$在开集$U \subseteq \mathbb{R}^m$、$m \geq 1$上的一个孤立零点。

1. 若$p$非退化，则$\operatorname{ind}_p(V)$是$\det dV_p$的符号。
2. 设$\phi \colon U \to U'$到$\mathbb{R}^m$的一个开集上是微分同胚，设$\phi_*V$是满足$(\phi_*V)(\phi(x)) = d\phi_x(V(x))$的场。则$\operatorname{ind}_{\phi(p)}(\phi_*V) = \operatorname{ind}_p(V)$，即使$\phi$反转定向也成立。
:::

::: proof
第1部分就是@lem:oint-direction的第2部分。对第2部分，先假设$p$非退化。对$(\phi_*V) \circ \phi = d\phi(V)$在$p$处求导。含$\phi$的二阶导数的那一项含有因子$V(p) = \mathbf{0}$。所以
$$ d(\phi_*V)_{\phi(p)} = d\phi_p \circ dV_p \circ d\phi_p^{-1} . $$ {#eq:oint-conjugate}
两个导数具有相同的行列式，且第一部分已得出该结论。

一般地，设$B \subset U$为以$p$为中心、不含其他零点的闭球，设$\delta > 0$为$|V|$在$\partial B$上的最小值。选取$B$附近的光滑函数$G$，使它在$B$上满足$|G - V| < \delta$，且$\mathbf{0}$是它的正则值：逼近$V$，再减去一个小正则值（@thm:pou-sard）。设$p_1, \dots, p_r$为$G$在$B$中的零点。它们在内部，且非退化。向量场$(1 - t)V + tG$在$\partial B$上无零点。所以由@lem:oint-direction
$$ \operatorname{ind}_p(V) = \sum_i \operatorname{sign} \det dG_{p_i} . $$ {#eq:oint-split}
现在将所有项移到$U'$。集合$\phi(B)$是$\mathbb{R}^m$中的一个带边紧致流形。场$\phi_*((1 - t)V + tG)$在$\partial \phi(B)$上没有零点。由@lem:oint-direction的第一部分可知，$\phi_*V$在$\partial \phi(B)$上的方向具有度数$\operatorname{ind}_{\phi(p)}(\phi_*V)$。由同伦及该引理的第二部分可知，此度数等于$\det d(\phi_*G)$在点$\phi(p_i)$处的符号之和。由@eq:oint-conjugate知，它等于@eq:oint-split中的和。
:::

::: example ex:oint-powers (平面上的场)
在$\mathbb{C} = \mathbb{R}^2$上定义$k \geq 1$。场$z^k$在单位圆上的点$e^{is}$处是$e^{iks}$，因此它在$0$处的索引为$k$。共轭场$\bar{z}^k$的索引为$-k$。场$(x^2, y)$在$\mathbf{0}$处有一个孤立零点。它从未具有方向$(-1, 0)$，所以其索引为$0$。@fig:oint-indices展示了六个这样的场。要从图中读取索引，需跟随箭头，同时让该点绕圆周运行一圈。
:::

::: figure fig:oint-indices {fig=g9-oint-indices width=0.95}
六个这样的场：中心是孤立零点，指标从$-2$到$3$。当箭尾沿圆周逆时针转一圈时，箭头按指标所示的次数逆时针旋转。
:::

::: example ex:oint-height (高程场)
设$f$为黎曼流形上的光滑函数，$p$为临界点，其海森矩阵$H$可逆。在坐标下，梯度为$v = g^{-1} \nabla f$，其中的$g$是度量的正定矩阵。因此$dv_p = g^{-1}H$，指标就是$\det H$的符号。当负特征值的个数为$\lambda$时，它为$(-1)^\lambda$。

*球面*。$S^2$上的高度函数有一个极大值，满足$\lambda = 2$；有一个极小值，满足$\lambda = 0$。两个指标分别为$1$和$1$，它们的和为$2$。

*环面*。侧立的环面的高度函数为$f(s, t) = (2 + \cos t) \cos s$。临界点为$s, t \in \{0, \pi\}$。在这些点处，海森矩阵是对角阵，对角元素为$-(2 + \cos t)\cos s$和$-\cos t \cos s$。其行列式为$(2 + \cos t) \cos t$，当$t = 0$时为$3$，当$t = \pi$时为$-1$。因此最顶点和最底点的指标为$1$，两个鞍点的指标为$-1$。总和为$0$。
:::

## 指数的和

退化的零点可以分裂。向量场$(x^2 - \varepsilon, y)$在$\varepsilon > 0$时有两个零点，指标分别为$1$和$-1$；在$\varepsilon < 0$时没有零点。总和始终等于$(x^2, y)$的指标$0$。下一个定理是这一结论的一般形式。它允许流形不可定向。

::: theorem thm:oint-index-sum (指数的和) {lean="none: Mathlib has no index of a zero of a vector field"}
设$M$为紧致流形，可以带边界，也可以不带边界。设$V_0$和$V_1$是$M$上的连续向量场，且在$\partial M$上满足$V_0 = V_1$。假设它们在$\partial M$上没有零点，并在$M$中只有有限个零点。则
$$ \sum_{p} \operatorname{ind}_p(V_0) = \sum_{p} \operatorname{ind}_p(V_1) . $$ {#eq:oint-index-sum}
:::

对于$m = 0$，两个求和都是点的个数。令$m \geq 1$，并在来自黎曼度量的空间$T_xM$上固定一个范数。

::: proof (第一步：具有非退化零点的光滑场)
令$V_t = (1 - t)V_0 + tV_1$。对所有的$t \in [0, 1]$，$V_t$的零点集在$M \times [0, 1]$中是紧的，并且与$\partial M \times [0, 1]$不相交。因此存在紧集$K \subset M \setminus \partial M$，其内部包含所有这些零点，也包含$B_i$围绕$V_0$零点的互不相交的小闭球，对$V_1$也有同样的结论。取$\delta > 0$小于$|V_t|$（在$K$内部以外）、$|V_0|$（在其球内部以外）和$|V_1|$（在其球内部以外）。

在坐标图中近似$V_0$，并用单位分解拼接各块。由此得到光滑场$W$，满足$|W - V_0| < \delta/2$。在$B_i$附近的一个坐标图中，取$c$为$W$的一个小的正则值，取$\beta$为截断函数，它在$B_i$附近等于$1$，在稍大的球外等于$0$。对每个$i$，在那里把$W$替换为$W - \beta c$。若值$c$很小，新场$W_0$满足$|W_0 - V_0| < \delta$。它的零点位于球$B_i$内部，且都是非退化的。由$\partial B_i$和@lem:oint-direction上的同伦$(1 - t)V_0 + tW_0$，以及引理：$W_0$在$B_i$中的指标之和等于它在中心的指标$\operatorname{ind}(V_0)$。同样地，由$V_1$得到$W_1$。在$K$内部以外，场$W_t = (1 - t)W_0 + tW_1$与$V_t$的差小于$\delta$，所以那里没有零点。
:::

::: proof (步骤2. 同伦的零点构成一条曲线)
设$U = M \setminus \partial M$和$X = U \times [0, 1]$。用坐标图对$K$的有限覆盖，存在支集含在$U$中的紧致光滑场$w_1, \dots, w_r$，它们在每个$x \in K$处张成$T_xM$。对中心在$\mathbf{0}$的小球$S \subset \mathbb{R}^r$中的$s$，令
$$ F(x, t, s) = W_t(x) + t(1 - t) \sum_i s_i w_i(x) \in T_xM . $$ {#eq:oint-field-family}
当$S$很小时，$F$的零点都在$x \in K$中。向量场的一个零点，就是该向量场作为到$TU$的映射与零截面相交的点。该零点是退化的，当且仅当向量场在那里与零截面横截。所以$F$在$t = 0$和$t = 1$处与零截面横截。在$0 < t < 1$处也横截，因为沿方向$s_i$的导数张成$T_xM$。由@thm:trnv-parametric可知，存在一个$s$，使$F_s = F(\cdot, \cdot, s) \colon X \to TU$在$X$和$\partial X$上与零截面横截。由@thm:trnv-preimage-boundary可知，其零点集$L$是维数为$1$的流形，且满足$\partial L = L \cap \partial X$。它是$K \times [0, 1]$的闭子集，所以是紧致的。
:::

::: proof (步骤3. 不用$M$的定向的符号)
设$q = (x, t) \in L$。在坐标图中，$F_s$在$q$处的导数是一个从$T_xM \oplus \mathbb{R} \partial_t$到$T_xM$的映射$D$，其核为$T_qL$。它与坐标图无关，因为$F_s(q) = \mathbf{0}$。选取$T_xM$的一个定向。如同@def:oint-preimage-orientation中那样，$D$给每个补空间$H$（即$T_qL$的正交补）定向，我们用$H \oplus T_qL = T_xM \oplus \mathbb{R}\partial_t$给$T_qL$定向。$T_xM$的另一个定向会改变$H$的定向以及和的定向，因此$T_qL$的定向不变。这就是为什么$M$不需要可定向。所以$L$是维数为$1$的紧致可定向流形。

在$L$的端点$q$处，设$A$为$W_1$或$W_0$在$x$处的导数，并设$e$为$T_qL$的一个正向量。我们可以取$H = T_xM$，使得$D|_H = A$。因此，$H$与$T_xM$同向，当且仅当$\det A > 0$，且$dt(e)$的符号为$\det A$，即$x$的指标。在$t = 1$处，向量$\partial_t$指向$X$的外部；在$t = 0$处，它指向$X$的内部。所以$q$作为$\partial L$上的点，其符号为$\operatorname{ind}_x(W_1)$或$-\operatorname{ind}_x(W_0)$。由@eq:oint-sum-zero可知，两个指标之和相等，步骤1给出对$V_0$和$V_1$的结论。
:::

如果$M$没有边界，则对于零点有限的场，该和是相同的。这是一个属于$M$的数。例子表明具体是哪一个：球面上为$2$，环面上为$0$。如果$M$是$\mathbb{R}^m$中的紧致区域，则由@lem:oint-direction可知，该和等于$V/|V|$在$\partial M$上的度。

::: check chk:oint-index
1. 如果维度为$m$的流形上$V$的指标为$i$，那么$-V$的零点指标是多少？
2. 闭圆盘上的一个向量场在单位圆周上等于$z^3$，且它的零点全是非退化的。它最少可能有多少个零点？举一个例子。
3. $\mathbb{C}$上的向量场$z^2$用坐标$w = 1/z$在$z = \infty$附近写出。我们得到的是什么向量场？它在$w = 0$处有零点吗？这里，向量场$a(z)\partial_z$变为$-w^2 a(1/w) \partial_w$。
:::
