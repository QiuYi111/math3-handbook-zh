---
title: 直到边界
---

## 反射

设$B_R^+(y) = \{ x \in B_R(y) : x_n > 0 \}$，其中$y$是平面$\{ x_n = 0 \}$上的点，$u = 0$在这个半球的平直侧。问：$u$在平直侧附近有多光滑？对调和函数，答案是反射：$u$的奇延拓在整个球内调和。所以衰减引理在半球中也成立。只需看反射对梯度做了什么（@fig:esc-reflection）。

::: figure fig:esc-reflection {fig=n11-esc-reflection width=0.9}
调和函数$v = x_2 (1 + x_1 + \frac12 x_1^2 - \frac16 x_2^2)$在上半圆盘内的等值线，及其奇延拓到下半圆盘后的等值线。（a）$v$；正等值线为实线，负等值线为虚线。（b）$\partial_1 v$，它仍是奇函数。（c）$\partial_2 v$，它是偶函数，所以在平直侧不必很小。
:::

图中在平直侧$\partial_1 v = 0$，但$\partial_2 v$不为零。因此适合与$\nabla v$比较的常数应是$e_n$的倍数。设$g \in L^2(E)$取值于$\mathbb{R}^n$，令
$$ J_n(g, E) = \min_{m \in \mathbb{R}} \int_E |g - m e_n|^2 \, dx = \sum_{i<n} \int_E g_i^2 \, dx + J(g_n, E) . $$ {#eq:esc-oscillation-flat}
则$J(g, E) \le J_n(g, E)$，并且规则@eq:esc-oscillation-rules对$J_n$也成立。

::: lemma lem:esc-half-decay (半球中的衰减)
设$A_0$是如@lem:esc-comparison中所说的常数对称矩阵。设$F \in L^2(B_R^+)$取值于$\mathbb{R}^n$，设$w \in H^1(B_R^+)$在平直侧有迹$0$，并在$B_R^+$中满足$-\operatorname{div}(A_0 \nabla w) = -\operatorname{div} F$。则对$0 < r \le R$
$$ J_n(\nabla w, B_r^+) \le C \Big( \frac rR \Big)^{n+2} J_n(\nabla w, B_R^+) + C \, J(F, B_R^+) , $$ {#eq:esc-half-decay}
其中$C$仅依赖于$n$、$a_0$和$a_1$。
:::

::: proof
*没有右端项的拉普拉斯算子。* 设$A_0 = I$，$F = 0$，定义函数$v$。用$v(x', -x_n) = -v(x', x_n)$将其延拓。由于迹为$0$，延拓属于$H^1(B_R)$。对$\varphi \in C_c^\infty(B_R)$，设$\varphi^*(x) = \varphi(x', x_n) - \varphi(x', -x_n)$。它在平直侧为$0$，所以属于$H_0^1(B_R^+)$，且
$$ \int_{B_R} \nabla v \cdot \nabla \varphi \, dx = \int_{B_R^+} \nabla v \cdot \nabla \varphi^* \, dx = 0 . $$
所以$v$在$B_R$上调和。对$i < n$，函数$\partial_i v$关于$x_n$为奇，因此它在每个球$B_r$上的平均为$0$，且$\int_{B_r^+} |\partial_i v|^2 \, dx = \frac12 J(\partial_i v, B_r)$。函数$\partial_n v$为偶，因此它在$B_r$和$B_r^+$上的平均相等，且$J(\partial_n v, B_r^+) = \frac12 J(\partial_n v, B_r)$。现对$\nabla v$用@lem:esc-decay得到@eq:esc-half-decay，并满足$F = 0$。

*没有右端项的一般矩阵。* 存在线性映射$S$满足$S A_0 S^T = I$，把半空间$\{ x_n > 0 \}$映到自身：先取$A_0^{-1/2}$，再做旋转。所以$S^T e_n = \sigma e_n$，其中$\sigma > 0$。设$v(x) = \tilde v(Sx)$。则$\tilde v$由@eq:edq-transformed调和，且$\nabla v - m e_n = S^T \big( \nabla \tilde v - \frac m\sigma e_n \big)$。映射$S$及其逆的范数至多为$\frac1\kappa$，其中 $\kappa \in (0, 1)$ 仅依赖于$a_0$和$a_1$。所以$B_{\kappa r}^+ \subset S(B_r^+) \subset B_{r/\kappa}^+$。对$r \le \kappa^2 R$，在$B_{r/\kappa}^+ \subset B_{\kappa R}^+$上关于$\tilde v$的结果给出$v$的结果。对$r > \kappa^2 R$，结论成立，其中$C = \kappa^{-2(n+2)}$。

*有右端项。* 用$z \in H_0^1(B_R^+)$和$v = w - z$重复@lem:esc-comparison的证明。函数$v$在平直侧的迹为$0$。
:::

## 半球

::: lemma lem:esc-half-ball (半球中的 Schauder 估计)
设$L$在$B_1^+$上有界，界为$a_0$、$\Lambda$，并设$f \in C^{0,\gamma}(\bar B_1^+)$。设$u \in C^2(\bar B_1^+)$在$B_1^+$中满足$Lu = f$，在平直侧满足$u = 0$。则$u \in C^{2,\gamma}(\bar B_{1/2}^+)$，且
$$ \lVert u \rVert_{C^{2,\gamma}(\bar B_{1/2}^+)} \le C \big( \sup |u| + \lVert f \rVert_{C^{0,\gamma}(\bar B_1^+)} \big) , $$
其中$C$仅依赖于$n$、$\gamma$、$a_0$和$\Lambda$。
:::

::: proof
我们沿用@thm:esc-interior的证明，取$\frac12 \le s < t \le \frac78$、$N_t = \sup_{B_t^+} (|u| + |\nabla u| + |D^2 u|)$，并令$Q = [f]_\gamma + N_t$。证明方法与那里相同：
$$ [D^2 u]_{\gamma; B_s^+} \le C_1 (t - s)^{-\gamma} \, Q . $$ {#eq:esc-one-pair-half}
然后“吸收”这一步完全成立，因为@lem:esc-interpolation在半球上成立。

*平直侧的切向导数。* 设$k < n$，$w = \partial_k u$。则$w = 0$在平直侧成立。设$y$是$B_s^+$的平直侧上的点，并把系数冻结在$y$处。如同@thm:esc-interior中，$w$在$B_R^+(y)$中满足@lem:esc-half-decay的方程，其中$J(F, B_R^+(y)) \le C R^{n+2\gamma} Q^2$在$R \le R_0 = t - s$上成立。由@lem:esc-iteration
$$ J_n \big( \nabla w, B_r^+(y) \big) \le C \, \frac{r^{n+2\gamma}}{R_0^{2\gamma}} \, Q^2 \qquad (r \le R_0) . $$ {#eq:esc-flat-point}

*其他点处的切向导数。* 设$x_0 \in B_s^+$到平直侧的距离为$d$，$y$是它在平直侧上的投影，并设$r \le \frac12 R_0$。若$d \le r$，则$B_r(x_0) \cap B_1^+ \subset B_{2r}^+(y)$，且@eq:esc-flat-point把$J(\nabla w, B_r(x_0) \cap B_1^+)$界为$C r^{n+2\gamma} R_0^{-2\gamma} Q^2$。若$r < d$，令$\rho = \min(d, \frac12 R_0)$。球$B_\rho(x_0)$位于半球内。在这个球上用内部论证得到
$$ J \big( \nabla w, B_r(x_0) \big) \le C \Big( \frac r\rho \Big)^{n+2\gamma} J \big( \nabla w, B_\rho(x_0) \big) + C r^{n+2\gamma} Q^2 . $$
若$\rho = d$，则$B_d(x_0) \subset B_{2d}^+(y)$成立，且$2d \le R_0$，而@eq:esc-flat-point给出第一项的界。若$\rho = \frac12 R_0$，则用$J \le C R_0^n Q^2$。在所有情形下都有$J(\nabla w, B_r(x_0) \cap B_1^+) \le C r^{n+2\gamma} R_0^{-2\gamma} Q^2$。集合$U = B_1^+$是凸集，所以@thm:esc-campanato可应用于$V = B_s^+$，并给出：对所有满足$k < n$的$\partial_{ik} u$，有@eq:esc-one-pair-half。

*最后一个导数。* 方程给出
$$ \partial_{nn} u = -\frac{1}{a_{nn}} \Big( f + \sum_{(i,j) \ne (n,n)} a_{ij} \, \partial_{ij} u - b \cdot \nabla u - cu \Big) , \qquad a_{nn} \ge a_0 . $$ {#eq:esc-last}
由@prop:esc-rules可知，在$B_s^+$上右边的半范数至多为$C (t - s)^{-\gamma} Q$。
:::

## 全局估计

对于$n \ge 2$，设$U$有界。若@def:esb-lipschitz-domain中的函数$\psi$可取为类$C^{m,\gamma}$，则边界称为*类$C^{m,\gamma}$*。对于$n = 1$，每个有界区间都具有这一性质。

::: theorem thm:esc-global (全局Schauder估计)
设$U$有界，边界为$C^{2,\gamma}$类，且设$L$在$U$上有界$a_0$、$\Lambda$。设$f \in C^{0,\gamma}(\bar U)$和$G \in C^{2,\gamma}(\bar U)$，并设$u \in C^2(\bar U)$满足
$$ Lu = f \ \text{ in } U , \qquad u = G \ \text{ on } \partial U . $$
则$u \in C^{2,\gamma}(\bar U)$成立，且
$$ \lVert u \rVert_{C^{2,\gamma}(\bar U)} \le C \big( \sup_U |u| + \lVert f \rVert_{C^{0,\gamma}(\bar U)} + \lVert G \rVert_{C^{2,\gamma}(\bar U)} \big) , $$ {#eq:esc-global}
其中$C$只依赖于$U$、$\gamma$、$a_0$和$\Lambda$。若$c \ge 0$成立，则可删去项$\sup_U |u|$。
:::

证明用两类小集合覆盖$\bar U$，如@fig:esc-cover所示。

::: figure fig:esc-cover {fig=n11-esc-cover width=0.6}
证明中的覆盖。半球的像覆盖了边界的一个邻域，$U$内部的球覆盖其余部分。每个集合都按一半大小画出，估计在这个大小下成立；每种集合中各取一个，用虚线围出它们的全尺寸。
:::

::: proof
*边界值为 0 的情形。* 函数$u - G$满足右端为$f - LG$的方程。由@prop:esc-rules，右端在$C^{0,\gamma}(\bar U)$中的范数至多为$\lVert f \rVert + C \lVert G \rVert_{C^{2,\gamma}}$，因为由@thm:esm-embedding，$G$和$\nabla G$都属于$C^{0,\gamma}(\bar U)$。所以不妨设$G = 0$。

*展平。* 设$x_0 \in \partial U$。映射$\Phi$（见@eq:edq-flatten）及其逆$\Psi = \Phi^{-1}$都属于$C^{2,\gamma}$类。经过平移和尺度变换后，$\Phi$定义在$\bar B_1$上，且$\Phi(0) = x_0$，它把$\bar B_1^+$映入$\bar U$，并把平坦的一边映到$\partial U$。设$w = u \circ \Phi$，则$u = w \circ \Psi$。由链式法则
$$ \partial_{ij} u = \sum_{k,l} (\partial_{kl} w \circ \Psi) \, \partial_i \Psi_k \, \partial_j \Psi_l + \sum_k (\partial_k w \circ \Psi) \, \partial_{ij} \Psi_k . $$ {#eq:esc-chain}
所以有$\tilde L w = f \circ \Phi$，其中
$$ \tilde a_{kl} = \Big( \sum_{i,j} a_{ij} \, \partial_i \Psi_k \, \partial_j \Psi_l \Big) \circ \Phi , \qquad \tilde b_k = \Big( \sum_i b_i \, \partial_i \Psi_k - \sum_{i,j} a_{ij} \, \partial_{ij} \Psi_k \Big) \circ \Phi , \qquad \tilde c = c \circ \Phi . $$ {#eq:esc-flat-operator}
这里可以看出为什么边界必须是$C^{2,\gamma}$类的：$\Psi$的二阶导数出现在系数中。由@prop:esc-rules，$\tilde L$有界$\tilde a_0$、$\tilde \Lambda$，且这些界只依赖于$U$、$a_0$和$\Lambda$。由@lem:esc-half-ball，$w$在$C^{2,\gamma}(\bar B_{1/2}^+)$中的范数不超过$C (\sup |u| + \lVert f \rVert_{C^{0,\gamma}})$。由@eq:esc-chain，$u$在$\Phi(B_{1/2}^+)$上同样如此。

*覆盖。* 有限个集合$\Phi(B_{1/2})$覆盖紧集$\partial U$，再加上球$B_{R/2}(x)$、$B_R(x) \subset U$即可覆盖$\bar U$。在球上用@eq:esc-interior-scaled。存在数$\delta > 0$，使得$\bar U$中距离小于$\delta$的两点落在覆盖的同一个集合中。对这种点，$D^2 u$的半范数由局部估计给出界。对$|x - y| \ge \delta$用$|D^2 u(x) - D^2 u(y)| \le 2 \delta^{-\gamma} \sup |D^2 u| \, |x - y|^\gamma$。这就证明了@eq:esc-global。

*$c \ge 0$的情形。* 由@prop:emx-bound，$\sup_U |u| \le \sup_{\partial U} |G| + C \sup_U |f|$成立，其中$C$只依赖于$U$、$a_0$和$\Lambda$。
:::

项$\sup |u|$对任意$c$都不能省去。如果$\lambda_1$是$-\Delta$的第一特征值，$u_1$是它的特征函数，那么对所有$t$，$-\Delta u - \lambda_1 u = 0$都有解$t u_1$（见@exr:esc-uniqueness-needed）。一般说来，该项恰恰在齐次问题有非$0$解时才需要保留。

::: check chk:esc-boundary
1. 为什么@lem:esc-half-ball的证明只用衰减引理处理$k < n$情形下的$\partial_k u$？
2. 在平坦的一边设$u = 0$。在那里，二阶导数$\partial_{ij} u$中哪些等于$0$？
3. 有一个区域，其边界是$C^{1,1}$类的，但不是$C^2$类的。$\tilde L$中哪些系数不 Hölder 连续？
4. 写出$n = 1$、$L u = -u''$时的@eq:esc-global，并直接证明它。
:::
