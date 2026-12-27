---
title: 射影空间中的次数
---

## 希尔伯特多项式

一个一般平面与扭三次曲线相交于$3$个点。扭三次曲线$C$是点集$[s^3 : s^2t : st^2 : t^3]$。代入将次数为$m$的型映射到二元次数为$3m$的型，其核为$I(C)_m$。因此，其齐次坐标环的各部分维数为$1, 4, 7, 10, \dots$，即$3m + 1$。因子$m$就是一般平面上的点数。由此我们定义了每一项目性变种的次数，并证明了一个类似@thm:bzt-bezout的计数结果。

设 $S = k[x_0, \dots, x_n]$，设 $X \subseteq \mathbb{P}^n$为一个非空的射影簇，可能不可约。它的齐次坐标环 $S(X) = S/I(X)$是一个带结构的环。数 $\dim_k S(X)_m$计算的是次数为 $m$的形，除去在 $X$上消失的那些形。由 @thm:hsam-hilbert可知，存在唯一一个多项式 $P_X \in \mathbb{Q}[m]$，使得对所有充分大的 $m$都有 $\dim_k S(X)_m = P_X(m)$。

::: definition def:bzt-hilbert-polynomial (希尔伯特多项式)
多项式$P_X$是**射影变种的希尔伯特多项式**$X \subseteq \mathbb{P}^n$。
:::

::: lean def:bzt-hilbert-polynomial
:::

::: proposition prop:bzt-hilbert-dimension (维数与首项系数) {lean="none: the Lean files define the Hilbert polynomial, but Mathlib has no relation between its degree and the dimension of a projective variety"}
设$X \subseteq \mathbb{P}^n$为一个非空的射影代数簇，维数为$r$。则$P_X$的次数为$r$，其首项系数为$\delta/r!$，其中$\delta \ge 1$为整数。
:::

::: proof
我们比较$S(X)$与一个多项式环。由@thm:vdim-projection可知，在$X$上存在没有公共零点的线性形式$L_0, \dots, L_r$，且映射$[L_0 : \dots : L_r] : X \to \mathbb{P}^r$是满射的。让$T = k[t_0, \dots, t_r]$通过$t_i \mapsto L_i$作用于$S(X)$。

*有限模。* 理想$I(X) + (L_0, \dots, L_r)$在$\mathbb{P}^n$中没有零点，因此它包含某个$S_c$，对某个$c$（@thm:pvar-nullstellensatz）。故当$m \ge c$时$S(X)_m = \sum_i L_iS(X)_{m - 1}$，且次数低于$c$的各部分在$T$上生成$S(X)$。若一个形式$P \in T$的作用为$0$，则$P(L_0, \dots, L_r)$在$X$上为零。由满射性，$P$在$\mathbb{P}^r$上为零，所以$P = 0$。因此$T \to S(X)$是单射。

*计数。* 设$\delta$为$S(X)$中关于$T$线性无关的齐次元的最大个数。它至少为$1$，因为$1$线性无关。它至多等于生成元的个数。设$u_1, \dots, u_\delta$为这样一组元素，次数为$a_1, \dots, a_\delta$，并设$N$是以它们为基的自由子模。对每个齐次元$v \in S(X)$，存在$T$中的形式$q \ne 0$，满足$qv \in N$。我们把这一点用于有限多个生成元。于是存在一个形式$q \ne 0$，使得$S(X)/N$被它消去；并且该模在$T/(q)$上有限生成。现在$\dim T_m = \binom{m + r}{r}$，而对充分大的$m$，$\dim (T/(q))_m$是次数小于$r$的多项式，或者是$0$。因此
$$ \dim_k S(X)_m = \sum_{j = 1}^{\delta} \binom{m - a_j + r}{r} + (\text{at most a constant times } m^{r - 1}) , $$
首项是 $\delta m^r/r!$。对于 $r = 0$，当 $m$ 很大时，末项是 $0$。
:::

::: definition def:bzt-degree (度数)
设$X \subseteq \mathbb{P}^n$为一个非空的射影变种，其维数为$r$。射影变种$X$的**次数**为$\deg X = r!$乘以$P_X$的最高次项系数。
:::

::: lean def:bzt-degree
:::

::: example ex:bzt-degrees (一些度数)
1. $\mathbb{P}^n$有$P(m) = \binom{m + n}{n}$，且次数为$1$。
2. 设$F$为一个次数为$d$、无重因式的形，满足$n \ge 1$和$X = V(F)$。由唯一分解性可知，$(F)$是素理想，因此$I(X) = (F)$（@thm:pvar-nullstellensatz），且$P_X(m) = \binom{m + n}{n} - \binom{m - d + n}{n}$的首项为$dm^{n - 1}/(n - 1)!$。所以$\deg X = d$。对于平面曲线$P_X(m) = dm - \frac{1}{2}d(d - 3)$。
3. 对于$s$个点且大$m$时，存在一种次数为$m$的型，它在其中一个点上不$0$，而在其余点上$0$：取若干一次形式的乘积。因此$P_X = s$，其次数等于点的个数。
4. 扭歪三次曲线$C$有$P_C(m) = 3m + 1$和次数$3$（@fig:bzt-hilbert）。
:::

::: figure fig:bzt-hilbert {fig=g7-bzt-hilbert width=0.6}
扭三次曲线（实心）与平面三次曲线的齐次坐标环中，次数为$m$的部分的维数。希尔伯特多项式$3m + 1$与$3m$有相同的首项系数$3$，即度数。对平面三次曲线，在$m = 0$处的值是$1$，而不是$0$。
:::

## 长度

如果用超曲面切割$X$，切割后的一个分支$Z$可能会被算多次。这个数是一个长度，也就是一条子模链中具有单商的商的个数（A6，@def:flen-length）。为了求出它，我们把分次模分解为若干部分$S/P$，它们的素理想是$P$。对分次模$M$，设$M(-a)$为平移次数后的模：$M(-a)_m = M_{m - a}$。

这是一个简单例子。在$\mathbb{P}^3$中，以坐标$x, y, z, w$切割锥面$xy = z^2$，用平面$x = 0$进行切割。切割所得的环是$S/(x, z^2)$，其零点集是理想$P = (x, z)$所定义的直线。$z$的类生成一个子模，该子模同构于$(S/P)(-1)$，商模为$S/P$。因此有两部分，这条直线计数两次。

::: lemma lem:bzt-filtration (一个带分级子模的链）{lean="none: Mathlib 没有带商模 (S/P)(-a) by homogeneous prime ideals"}
设$I \subset S$为一个齐次理想，且$Y = V(I) \ne \emptyset$属于$\mathbb{P}^n$和$r = \dim Y$。对于$Y$的一个成分$Z$，令$\mu_Z$为局部化$(S/I)_{I(Z)}$在$S_{I(Z)}$上的长度。

1. 存在带权子模 $0 = M_0 \subset M_1 \subset \dots \subset M_l = S/I$ 与 $M_i/M_{i - 1} \cong (S/P_i)(-a_i)$，其中 $P_i \supseteq I$ 是一个齐次素理想。
2. $I(Z)$在$P_1, \dots, P_l$和$1 \le \mu_Z < \infty$中恰好出现$\mu_Z$次。
3. 当$m$很大时，$\dim_k (S/I)_m$是关于$m$的次数为$r$的多项式，首项系数为$\frac{1}{r!}\sum_{\dim Z = r} \mu_Z \deg Z$。
:::

::: proof
*第一部分.* 设$M \ne 0$是有限生成的带次数的$S$-模。在$M$的非零齐次元素的零化子中，选取一个极大的，记为$P = \operatorname{Ann}(u)$。它是齐次理想。若$a, b \notin P$是齐次的，则$bu \ne 0$。我们有$P \subseteq \operatorname{Ann}(bu)$，而且根据$P$的选法，二者相等。因此$abu \ne 0$，并且$ab \notin P$。于是$P$是素理想：对任意的$a, b \notin P$，考察不在$P$中的最高次数部分。子模$Su$是$(S/P)(-a)$，其中$a$是$u$的次数。再对$M/Su$重复此过程。这一过程会终止，因为$M$是诺特环。

*第二部分.* 将链在$Q = I(Z)$处局部化。令$P_i \subseteq Q$。由@thm:pvar-nullstellensatz，$P_i = I(W)$，其中$W = V(P_i)$不可约，且$Z \subseteq W \subseteq Y$。由于$Z$是成分，故$W = Z$，且$P_i = Q$。于是$(S/P_i)_Q$是域，长度为$1$。若$P_i \not\subseteq Q$，则$(S/P_i)_Q = 0$。长度可加（A6，@thm:flen-length-additive），所以$Q$出现$\mu_Z$次。由于$I \subseteq Q$，模$(S/I)_Q$不是$0$。

*第3部分。* $\dim_k(S/I)_m$是各数$\dim_k(S/P_i)_{m - a_i}$之和。若$V(P_i) = \emptyset$，则当$m$很大时，这个数为$0$。否则，存在不可约的$W \subseteq Y$，使得$P_i = I(W)$，此时该数为$P_W(m - a_i)$。由@prop:bzt-hilbert-dimension可知，它的次数为$\dim W$。维数$r$仅在如下情形成立：$W$是$Z$的一个分量，且维数为$r$。此时首项系数为$\deg Z/r!$，且由第2部分可知，这种情况出现$\mu_Z$次。
:::

对于$I = I(X)$，所有$\mu_Z$都为$1$，因为根理想在极小素理想处的局部化是极大理想。所以$\deg X$是最高维各成分的次数之和。

::: definition def:bzt-component-multiplicity (成分的重数)
设$X \subseteq \mathbb{P}^n$是不可约射影簇，且$\dim X \ge 1$，$F$是次数至少为$1$的齐次多项式，并且在$X$上不为$0$。对于$X \cap V(F)$的一个成分$Z$，令$i_Z(X, F)$为$S/(I(X) + (F))$在$I(Z)$处局部化的长度。
:::

::: lean def:bzt-component-multiplicity
:::

由引理可知，它是一个有限数 $\ge 1$。为了计算它，选取一个点 $p \in Z$ 和一个线性形式 $L$，满足 $L(p) \ne 0$。一个次数为 $h$ 的形式 $H$ 是 $(H/L^h)L^h$，而 $H/L^h$ 在 $p$ 附近是一个函数。所以
$$ S_{I(p)} \ \text{ is the localization of } \ \mathcal{O}_{\mathbb{P}^n, p}[L] \ \text{ at the prime ideal } \ \mathfrak{m}\mathcal{O}_{\mathbb{P}^n, p}[L] , $$ {#eq:bzt-cone-ring}
其中$\mathfrak{m}$是$\mathcal{O}_{\mathbb{P}^n, p}$的极大理想。该理想是素理想，因为对它取商环得到$k[L]$。它不含$L$，所以$L$成为单位。

在平面上设$X = V(F_1)$，其中$F_1$不可约，且$Z = \{ p \}$。在$S_{I(p)}$中，形式$F_1$与$G$仅相差单位$L$的幂，且它们在$p$附近生成$(F_1, G)_p$。环$\mathcal{O}_p/(F_1, G)_p$有一系列理想，其商同构于$k$，且具有$i_p(F_1, G)$个商。由于$\mathcal{O}_p[L]$在$\mathcal{O}_p$上是自由的，因此每个商在$\mathcal{O}_p[L]/(F_1, G)_p$中变为$k[L]$。没有非零多项式以$k$为系数位于该素理想中。因此所有商都变为单位，每个商成为域$k(L)$，其长度为$1$。故得$i_Z(X, G) = i_p(F_1, G)$，新的数扩展了旧的数。

::: theorem thm:bzt-hypersurface (用超曲面切割) {lean="none: Mathlib has no Hilbert polynomial of a projective variety with its degree, so the degree of a hypersurface section has no statement there"}
设$X \subseteq \mathbb{P}^n$是维数为$r \ge 1$的不可约射影簇，$F$是次数为$e \ge 1$的齐次多项式，且在$X$上不为$0$。则$X \cap V(F)$的每个成分$Z$的维数都是$r - 1$，且
$$ \sum_Z i_Z(X, F) \deg Z = e \cdot \deg X . $$
:::

::: proof
由@thm:vdim-hypersurface，割集非空，且它的所有成分的维数都是$r - 1$。令$I = I(X) + (F)$。环$S(X)$是整环，并且$F$在它里面不是$0$。所以对每个$m$，序列
$$ 0 \longrightarrow S(X)_{m - e} \xrightarrow{\ F\ } S(X)_m \longrightarrow (S/I)_m \longrightarrow 0 $$
是正合的，且当$m$很大时$\dim_k(S/I)_m = P_X(m) - P_X(m - e)$。令$P_X = \frac{\deg X}{r!}m^r + \cdots$，则差的主项是
$$ \frac{\deg X}{r!} \cdot re \cdot m^{r - 1} = \frac{e \deg X}{(r - 1)!}\,m^{r - 1} . $$
由@lem:bzt-filtration的第3部分，对$I$和维数$r - 1$，首项系数是$\frac{1}{(r - 1)!}\sum_Z i_Z(X, F)\deg Z$。
:::

对于$\mathbb{P}^2$中的不可约曲线$X$，这又是@thm:bzt-bezout。

## 切割到点

如果某性质对仿射空间$W = (k^{n + 1})^r$的某个非空开子集$(L_1, \dots, L_r)$中的所有点都成立，就称它对*一般*线性形式$L_1, \dots, L_r$成立。

::: proposition prop:bzt-linear-section (一般线性截面) {lean="none: Mathlib has no degree of a projective variety and no general linear sections, so this statement is not there"}
设$X \subseteq \mathbb{P}^n$是维数为$r \ge 1$的不可约射影簇。对一般的线性形式$L_1, \dots, L_r$，集合$X \cap V(L_1, \dots, L_r)$恰好由$\deg X$个点组成。这对任意特征都成立。
:::

::: proof
对$p \in X$，在$p$处为零的线性形式构成维数为$n$的空间$p^\perp$。设$p$在$X$上光滑，并令$\mathbb{T}_pX$为@def:tspc-projective的射影切空间，其维数为$r$。在$\mathbb{T}_pX$上为零的线性形式在$p^\perp$中的余维数为$r$。

*坏元组。* 设 $L_1, \dots, L_r \in p^\perp$。我们称元组在 $p$ 处为坏的，如果 $p$ 在 $X$ 上奇异，或者如果 $p$ 是光滑的，并且某个组合 $\sum c_iL_i$ 与 $c \ne 0$ 在 $\mathbb{T}_pX$ 上消失。我们证明，坏元组位于 $W$ 的一个真闭子集内，其中 $\dim W = (n + 1)r$。一个奇点 $p$ 和一个位于 $(p^\perp)^r$ 内的元组构成的对，其集合的维数至多为 $(r - 1) + nr$。一个光滑点 $p$、一个点 $[c] \in \mathbb{P}^{r - 1}$ 和一个位于 $(p^\perp)^r$ 内的元组，当满足 $\sum c_iL_i = 0$ 在 $\mathbb{T}_pX$ 上成立时，所形成的三元组集合的维数为 $r + (r - 1) + (nr - r)$，因为最后一个条件是 $r$ 个独立的线性方程。对于这两种计数，均对集合的每个连通分量及其在忽略元组后的投影闭包应用 @thm:vdim-fibres。一般纤维的维数等于分量的维数减去投影像的维数。因此，分量的维数至多等于底空间的维数加上纤维的最大维数。这两个数值均小于 $(n + 1)r$。所以，两种情形在 $W$ 中的闭包图像并非覆盖整个 $W$。

*局部环。* 设该元组位于这些闭包之外，并设$p \in X$，且对所有$i$有$L_i(p) = 0$。则$p$在$X$上光滑。选取$M$满足$M(p) \ne 0$，并令$l_i = L_i/M$。在仿射部分$M \ne 0$中，若$L_i$的某个线性组合在$X$于$p$处的切空间上为零，那么它在其闭包$\mathbb{T}_pX$上也为零（@lem:tspc-chart）。所以$l_i$在$p$处的微分在切空间上线性无关。因此$l_1, \dots, l_r$是$p$处的局部参数（@def:tspc-parameters），而且对每个$i$，环$\mathcal{O}_{X, p}/(l_1, \dots, l_i)$是维数为$r - i$的正则局部环（A7，@prop:rlr-quotient）。所以它是整环（A7，@thm:rlr-domain）。

*归纳法。* 设$X_i = X \cap V(L_1, \dots, L_i)$。我们断言$X_i$是纯维数$r - i$的，且其各成分的次数之和为$\deg X$。当$i = 0$时无需证明。假设它对$i - 1$成立，并设$Z'$是$X_{i - 1}$的一个成分。它的维数为$r - i + 1 \ge 1$。由@cor:vdim-many-equations，$Z' \cap V(L_i, \dots, L_r)$的每个成分的维数至少为$0$，且该集合包含一点$p$。$(l_1, \dots, l_{i - 1})$是$\mathcal{O}_{X, p}$的理想，而且是素理想。在$p$附近，它的零点集是$X_{i - 1}$。所以它就是$X_{i - 1}$在$p$处的理想，而$Z'$是经过$p$的唯一成分。在商环$\mathcal{O}_{Z', p}$中，函数$l_i$不是$0$，因为用它作商时维数下降$1$。所以$L_i$在$Z'$上不是$0$，我们可以对$Z'$和$L_i$使用@thm:bzt-hypersurface。

设$Z$是$Z' \cap V(L_i)$的一个成分。和前面一样，$Z$包含$V(L_1, \dots, L_r)$的一点$p$。环$\mathcal{O}_{Z', p}/(l_i) = \mathcal{O}_{X, p}/(l_1, \dots, l_i)$是整环。由@eq:bzt-cone-ring，$S/(I(Z') + (L_i))$在$I(p)$处的局部化也是整环。所以它在$I(Z)$处的局部化是域，并且$i_Z(Z', L_i) = 1$。另外，$Z$不属于$X_{i - 1}$的任何其他成分，因为$p$只包含在$Z'$中。所以$X_i$的成分就是各个集合$Z' \cap V(L_i)$的成分，每个恰好出现一次，并且它们的次数之和为$\sum_{Z'} \deg Z' = \deg X$。

当$i = r$时，成分为点，次数为$1$。所以一共有$\deg X$个。
:::

扭三次曲线与平面$\sum a_ix_i = 0$相交于满足$a_0s^3 + a_1s^2t + a_2st^2 + a_3t^3 = 0$的点。这些是三个点，除非该二元三次式有重因式。

::: check chk:bzt-degree
1. 一条不可约曲线$X \subset \mathbb{P}^3$具有$P_X(m) = 4m$。它的维数和次数是多少？它与一个一般平面有多少个公共点？
2. 设$X \subset \mathbb{P}^3$为光滑二次曲面，$H$为与它相交得两条直线的平面。验证@thm:bzt-hypersurface对$X$和$H$成立。
3. 平面$x_0 = x_3$与扭三次曲线相交于多少个点？为何在特征$3$下的答案不与@prop:bzt-linear-section矛盾？
:::
