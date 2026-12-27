---
title: 靠近边界
---

## 一个不薄的补集

在边界点附近，解可能取不到边界值。@ex:pgn-spine 的尖峰就是拉普拉斯算子的一个例子。@sec:edg-oscillation 的证明说明了我们需要什么。在那里，球的一半必须没有大值。若在 $\partial U$ 上 $u = 0$，并把 $u$ 用 $0$ 延拓，则 $U$ 的补集没有大值。所以只需补集具有固定的大小。

我们说有界开集$U$具有厚补集，如果存在$\theta > 0$和$r_0 \in (0, 1]$使得
$$ |B_r(x) \setminus U| \ge \theta \, r^n \qquad \text{for all } x \in \partial U \text{ and } 0 < r \le r_0 . $$ {#eq:edg-density}
所有利普希茨域都具有这一性质，所有凸域也是如此（@fig:edg-density）。

::: figure fig:edg-density {fig=n11-edg-density width=0.9}
域 $U$ 的三个边界点 $x$，域已涂色。(a) 在角点处，补集占据每个小球的固定部分。(b) 在指向 $U$ 外的尖点顶端，补集几乎占满整个小球。(c) 若尖点指向 $U$ 内，补集所占的部分趋于 $0$，且 @eq:edg-density 不成立。
:::

::: lemma lem:edg-boundary-levels (跨越边界的水平集不等式)
设$U$有界，$f \in L^{q/2}(U)$和$F \in L^q(U; \mathbb{R}^n)$均按$0$延拓。设$u, g \in H^1(U)$，设$g$在$\bar U$上连续，且满足$u - g \in H_0^1(U)$和$-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$，其中$U$。设$B_r$是一个球，且$k_0 \ge g$在$\bar U \cap B_r$上成立。则该函数
$$ w = (u - k_0)_+ \ \text{ in } B_r \cap U , \qquad w = 0 \ \text{ in } B_r \setminus U , $$
属于$H^1(B_r)$，并且在$B_r$上满足层级不等式@eq:edg-levels，其中数值为$N_r$。
:::

::: proof
设$\eta \in C_c^\infty(B_r)$。我们先证明$\eta (u - k_0)_+ \in H_0^1(U)$。设$\varphi_j \in C_c^\infty(U)$，且$\varphi_j \to u - g$在$H^1(U)$中成立，并设$w_j = (\varphi_j + g - k_0)_+$。在$B_r$中，只要$\varphi_j = 0$成立，就有$w_j = 0$，因为那里$g \le k_0$。因此$\eta w_j$在$U$的某个紧致子集之外等于零，并且由@prop:esb-local-approximation的第 2 部分可知它在$H_0^1(U)$中。该序列在$H^1(U)$中有界，并且在$L^2(U)$中趋于$\eta (u - k_0)_+$。闭子空间$H_0^1(U)$中的有界序列有一个弱收敛子列，其弱极限属于$H_0^1(U)$（@thm:wtop-reflexive-ball），而这个极限就是$\eta (u - k_0)_+$。

用$0$对$H_0^1(U)$中的函数作延拓，所得函数属于$H^1(\mathbb{R}^n)$。因此对每个$\eta$，有$\eta w \in H^1(\mathbb{R}^n)$，并且$\nabla w$在$\{ u > k_0 \} \cap U$上等于$\nabla u$，在其余处为$0$。它属于$L^2(B_r)$，因此$w \in H^1(B_r)$成立。对$k \ge 0$，用$k_0 + k$作同样的论证，可知$v = \eta^2 (w - k)_+$属于$H_0^1(U)$。因此$v$在@eq:edg-subsolution中是允许的，并且@lem:edg-caccioppoli的证明逐字成立。
:::

::: theorem thm:edg-boundary (闭包上的霍尔德连续性)
设$U$的补集是厚的，并设$0 < \sigma \le 1$。设$g \in H^1(U)$在$\bar U$上连续，且满足$|g(x) - g(y)| \le L |x - y|^\sigma$。设$q > n$、$f \in L^{q/2}(U)$、$F \in L^q(U; \mathbb{R}^n)$，并设$u \in H^1(U)$是$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$在$U$中的弱解，且满足$u - g \in H_0^1(U)$。则$u$在$\bar U$上连续，$u = g$在$\partial U$上成立，并且
$$ |u(x) - u(y)| \le C S \, |x - y|^\gamma \quad \text{on } \bar U , \qquad S = \lVert u \rVert + \max_{\bar U} |g| + L + \lVert f \rVert_{L^{q/2}(U)} + \lVert F \rVert_{L^q(U)} . $$ {#eq:edg-boundary}
数$\gamma \in (0, 1)$和$C$只依赖于$n$、$q$、$a_0$、$a_1$、$\sigma$、$\theta$和$r_0$。
:::

::: proof
*有界性。* 对于半径为$1$的球，且$k_0 = \max |g|$成立时，@lem:edg-boundary-levels和@thm:edg-bounded给出半径为$\frac12$的球上的$w \le C (\lVert u \rVert + N_1)$。对$-u$也有同样结论。因此$|u| \le CS$在$U$中成立。

*在边界上。* 设$x_0 \in \partial U$，所有球的球心都取为$x_0$，并设$r \le r_0$。设$M(r) = \sup_{B_r \cap U} u$和$k_0 = \sup_{\bar U \cap B_r} g$，使得$g(x_0) \le k_0 \le g(x_0) + L r^\sigma$。先假设$h = M(r) - k_0 > 0$。函数$\frac wh$（关于@lem:edg-boundary-levels）至多为$1$，在$B_{r/2} \setminus U$上为$0$，并且满足数值为$\frac{N_r}{h}$的层级不等式。由@eq:edg-density，@lem:edg-oscillation适用。它在$N_r \le \eta h$成立时给出一个满足$M(\frac r4) - k_0 \le (1 - \eta) h$的$\eta$。若$N_r > \eta h$，则$M(\frac r4) - k_0 \le h < \frac1\eta N_r$。在所有情形下，包括$h \le 0$的情形，
$$ M(\tfrac r4) \le k_0 + (1 - \eta) \big( M(r) - k_0 \big)_+ + \tfrac1\eta N_r . $$
设$\omega(r) = (M(r) - g(x_0))_+$。我们减去$g(x_0)$，并对$k_0$使用两个界：
$$ \omega(\tfrac r4) \le (1 - \eta) \, \omega(r) + L r^\sigma + \tfrac1\eta N_r , \qquad N_r \le S r^\delta . $$
@lem:edg-decay与$\min(\sigma, \delta)$结合得$\omega(r) \le C S r^\gamma$。对$-u$和$-g$也有同样结论，于是得到
$$ |u(x) - g(x_0)| \le C S \, |x - x_0|^\gamma \qquad \text{for almost all } x \in U \text{ with } |x - x_0| < r_0 . $$ {#eq:edg-boundary-decay}

*两者合起来。* 我们可以在这里和在@thm:edg-holder中取相同的$\gamma$，且满足$\gamma \le \delta$。设$x, y \in U$，设$t = |x - y|$，设$d$为$x$到$\partial U$的距离，并设$y$的距离至多为$d$。由$|u|$的界，可以假设$t \le \frac{r_0}{8}$。

若$t \ge \frac d2$，选取靠近$x$和$y$的边界点$x_0$和$y_0$。它们之间的距离至多为$5t$。由@eq:edg-boundary-decay
$$ |u(x) - u(y)| \le |u(x) - g(x_0)| + |g(x_0) - g(y_0)| + |g(y_0) - u(y)| \le C S \, t^\gamma . $$
若$t < \frac d2$，在$B_d(x) \subset U$中使用@eq:edg-holder。对$d < \frac{r_0}{2}$取$m = g(x_0)$。由@eq:edg-boundary-decay得$m_2(u - m, B_d(x)) \le C S d^\gamma$，并且$N_d \le S d^\delta$。因此$|u(x) - u(y)| \le C (\frac td)^\gamma \, S d^\gamma = C S t^\gamma$。对$d \ge \frac{r_0}{2}$取$m = 0$和一个半径为$\min(d, 1)$的球。因此$u$在$U$上一致连续。它可以延拓到$\bar U$，并且由@eq:edg-boundary-decay可知，该延拓在$\partial U$上是$g$。
:::

条件@eq:edg-density是充分的，但不是必要的。在平面上，取去掉从$0$到$e_1$的线段的圆盘。在该线段的内点附近，补集的测度为$0$。但@exr:pgn-exterior-cone表明，该线段上的所有点对拉普拉斯算子都是正则的。@sec:edg-green将回到这个问题。

## 特征函数

N9 留下了一个未解决的问题：$-\Delta$的特征函数是否连续到边界？当$U$光滑时，第四章给出了答案。现在我们不需要光滑性。

::: proposition prop:edg-eigenfunctions (特征函数是有界的)
设$U$有界，设$V \colon U \to \mathbb{R}$可测且满足$|V| \le \Lambda$，设$u \in H_0^1(U)$是$-\operatorname{div}(A \nabla u) = V u$的弱解。则
$$ \sup_U |u| \le C \Lambda^{n/4} \, \lVert u \rVert , $$ {#eq:edg-eigenfunctions}
其中$C$只依赖于$n$和$a_0$。若$U$的补集是厚的，则$u$在$\bar U$上霍尔德连续，并且$u = 0$在$\partial U$上成立。
:::

::: proof
设$k > 0$，设$w_k = (u - k)_+$，并设$S_k = \{ u > k \}$。取检验函数$w_k$，得到
$$ a_0 \lVert \nabla w_k \rVert^2 \le \Lambda \int_{S_k} (w_k + k) \, w_k \, dx \le \Lambda \big( \lVert w_k \rVert^2 + k |S_k|^{1/2} \lVert w_k \rVert \big) . $$
由@lem:edg-volume取$s = 2$得$\lVert w_k \rVert^2 \le C_1 \Lambda |S_k|^{2/n} \big( \lVert w_k \rVert^2 + k |S_k|^{1/2} \lVert w_k \rVert \big)$。若$C_1 \Lambda |S_k|^{2/n} \le \frac12$，则右边的第一项移到左边，并且
$$ \lVert w_k \rVert \le 2 C_1 \Lambda \, k \, |S_k|^{\frac12 + \frac2n} . $$ {#eq:edg-level-measure}
设$k_j = k (2 - 2^{-j})$和$y_j = |S_{k_j}|$。在$S_{k_{j+1}}$上有$w_{k_j} > 2^{-j-1} k$。因此由@eq:edg-level-measure得$y_{j+1} \le C \Lambda^2 \, 4^j \, y_j^{1 + 4/n}$。由@lem:edg-fast-convergence得$y_j \to 0$，只要$y_0 \le c \Lambda^{-n/2}$，其中小量$c$只依赖于$n$和$a_0$。这也给出对所有$j$成立的$C_1 \Lambda |S_{k_j}|^{2/n} \le \frac12$。现在$y_0 = |S_k| \le k^{-2} \lVert u \rVert^2$，所以$k = c^{-1/2} \Lambda^{n/4} \lVert u \rVert$足够大，并且$u \le 2k$。对$-u$也有同样结论。对最后一个结论，使用@thm:edg-boundary，取$f = Vu$和$g = 0$。
:::

::: example ex:edg-corner (在向内的角点处的特征函数)
设$U$是去掉一个闭象限的单位圆盘。在中心附近，第一个特征函数的行为像$r^{2/3} \sin \frac{2\theta}{3}$，即@prop:edq-corner的角函数。它在$\bar U$上以指数$\frac23$霍尔德连续，但不是利普希茨连续的。这就是为什么在@prop:edg-eigenfunctions中我们不能要求更多，即使当$A = I$时也不能。
:::

::: check chk:edg-boundary
1. 对平面中的正方形和圆盘，各找出一个满足@eq:edg-density的$\theta$。
2. 设$U$是$\mathbb{R}^3$中去掉球心后的球。@eq:edg-density在哪里失效？那里会发生什么？
3. @lem:edg-boundary-levels的证明中在哪里用到了$k_0 \ge g$？
4. 若从$u(x)$变为$u(2x)$，@eq:edg-eigenfunctions的两边分别如何变化？
:::
