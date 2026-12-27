---
title: 内侧估计
---

## 固定系数

设$u$解$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$，其中矩阵$A$是变矩阵。固定一点$x_0$，记$A_0 = A(x_0)$。则$A \nabla u = A_0 \nabla u - (A_0 - A) \nabla u$，因此
$$ -\operatorname{div}(A_0 \nabla u) = f - \operatorname{div} \big( F + (A_0 - A) \nabla u \big) . $$ {#eq:esc-frozen}
这就是**冻结系数**。方程现在具有常数矩阵，代价是右边出现一个新的项。这一项含有$\nabla u$，而我们并不知道它。但它在球$B_R(x_0)$上有因子$|A_0 - A| \le C R^\gamma$，这个因子就好比数据（@fig:esc-freezing）。

::: figure fig:esc-freezing {fig=n11-esc-freezing width=0.95}
在区间$(-R, R)$上冻结系数，取$R = \frac12$。(a) 系数$a(x) = 1 + |x|^{1/2} \operatorname{sign}(x) \cdot 0.8$及其冻结值$a(0) = 1$。(b) 方程$(a u')' = 0$在边界条件$u(\pm R) = \pm R$下的解，以及解冻结方程的直线。
:::

::: theorem thm:esc-divergence (梯度是 Hölder 连续的)
设$A$在$B_1$上满足$A \xi \cdot \xi \ge a_0 |\xi|^2$，其元素属于$C^{0,\gamma}(\bar B_1)$，且范数至多为$\Lambda$。设$f \in L^\infty(B_1)$，并设$F \in C^{0,\gamma}(\bar B_1)$取值于$\mathbb{R}^n$。若$u \in H^1(B_1)$是$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$在$B_1$中的弱解，则$u \in C^{1,\gamma}(\bar B_{1/2})$，且
$$ \lVert u \rVert_{C^{1,\gamma}(\bar B_{1/2})} \le C \big( \lVert u \rVert_{L^2(B_1)} + \sup |f| + \lVert F \rVert_{C^{0,\gamma}(\bar B_1)} \big) . $$ {#eq:esc-divergence}
常数$C$仅依赖于$n$、$\gamma$、$a_0$和$\Lambda$。矩阵$A$不必是对称的。
:::

计划是用$C r^{n+2\gamma}$控制$J(\nabla u, B_r(x_0))$，再利用@thm:esc-campanato。起初我们只知道$\nabla u \in L^2$。因此分三步进行：先估计$|\nabla u|^2$在小球上的积分，再以较小的损失得到$|\nabla u|$的界，最后得到完整的指数。

::: proof
*能量。* 用$\zeta^2 u$检验，其中$\zeta \in C_c^\infty(B_1)$，且$\zeta = 1$在$B_{7/8}$上，与@prop:edq-caccioppoli的证明相同。这里多出一项$\int F \cdot \nabla (\zeta^2 u) \, dx$，它至多为$\frac{a_0}{4} \int \zeta^2 |\nabla u|^2 \, dx + C \int_{B_1} (|F|^2 + u^2) \, dx$。因此$\int_{B_{7/8}} |\nabla u|^2 \, dx \le C K^2$，其中$K$是@eq:esc-divergence右边括号中的量。

现在设$x_0 \in B_{3/4}$和$0 < r \le R \le R_0 \le \frac18$，其中$R_0$待定。所有球都以$x_0$为中心。在@eq:esc-frozen中令$F_1 = F + (A_0 - A) \nabla u$。按$J$的规则
$$ J(F_1, B_R) \le 2 J(F, B_R) + 2 \int_{B_R} |A_0 - A|^2 |\nabla u|^2 \, dx \le C K^2 R^{n+2\gamma} + C R^{2\gamma} \int_{B_R} |\nabla u|^2 \, dx . $$ {#eq:esc-frozen-error}
另外还有$R^2 \int_{B_R} f^2 \, dx \le C K^2 R^{n+2} \le C K^2 R^{n+2\gamma}$。

*第一步。* 设$\varphi(r) = \int_{B_r} |\nabla u|^2 \, dx$。由@eq:esc-comparison-size得
$$ \varphi(r) \le C \Big( \Big( \frac rR \Big)^n + R_0^{2\gamma} \Big) \varphi(R) + C K^2 R^{n+2\gamma} . $$
设$\delta = \frac{\gamma}{4}$。则$0 < n - 2\delta < n$，且$R^{n+2\gamma} \le R^{n-2\delta}$。选取足够小的$R_0$，使$R_0^{2\gamma} \le \varepsilon_0$在@lem:esc-iteration中成立，其中取$a = n$和$b = n - 2\delta$。该引理给出：对$r \le R_0$有$\varphi(r) \le C K^2 r^{n - 2\delta}$。从现在起，$R_0$固定，且仅依赖于$n$、$\gamma$、$a_0$和$\Lambda$。

*第二步。* 设$\psi(r) = J(\nabla u, B_r)$。由@eq:esc-comparison、@eq:esc-frozen-error及第一步得
$$ \psi(r) \le C \Big( \frac rR \Big)^{n+2} \psi(R) + C K^2 R^{n + 2\gamma - 2\delta} . $$
对@lem:esc-iteration取$a = n + 2$、$b = n + 2(\gamma - \delta)$和$\varepsilon = 0$。由于$\psi(R_0) \le \varphi(R_0) \le C K^2$，得到$\psi(r) \le C K^2 r^{n + 2(\gamma - \delta)}$。这对所有$x_0 \in B_{3/4}$成立。由@thm:esc-campanato（取$U = B_{7/8}$和$V = B_{3/4}$），$\nabla u$在$B_{3/4}$上连续，且$\sup_{B_{3/4}} |\nabla u| \le C K$。

*第三步。* 设$x_0 \in B_{1/2}$。当$R \le R_0$时，球$B_R$位于$B_{3/4}$内，因此现在有$\varphi(R) \le C K^2 R^n$。于是@eq:esc-frozen-error的右端是$C K^2 R^{n+2\gamma}$。取$\delta = 0$重复第二步；这是允许的，因为$n + 2\gamma < n + 2$。所以对$r \le R_0$有$\psi(r) \le C K^2 r^{n+2\gamma}$。由@thm:esc-campanato，对$x, y \in B_{1/2}$有$|\nabla u(x) - \nabla u(y)| \le C K |x - y|^\gamma$，其中$|x - y| \le \frac12 R_0$。距离更大时，左边至多为$2 C K$，而它至多为$C K |x - y|^\gamma$，只要再取一个合适的$C$。

$\sup_{B_{1/2}} |u|$的界由$\sup |\nabla u| \le CK$和$\lVert u \rVert_{L^2(B_1)} \le K$得到。
:::

低阶项也可以纳入。若$u \in H^1(B_1)$与$\nabla u$都有界，则$b \cdot \nabla u + cu$中的系数$b$和$c$有界，这些项可移到$f$中。我们不需要一般情形。

## 二阶导数

对于非发散形式的算子，我们对冻结方程进行求导。其解为$u$，引理中的函数是$w = \partial_k u$，右边变为一个霍尔德连续场的散度。

::: theorem thm:esc-interior (内部 Schauder 估计)
设$L$在$B_1$上的界为$a_0$、$\Lambda$，设$f \in C^{0,\gamma}(\bar B_1)$，且设$u \in C^2(B_1)$为$Lu = f$在$B_1$内的有界解。则$u \in C^{2,\gamma}(\bar B_{1/2})$且
$$ \lVert u \rVert_{C^{2,\gamma}(\bar B_{1/2})} \le C \big( \sup_{B_1} |u| + \lVert f \rVert_{C^{0,\gamma}(\bar B_1)} \big) , $$ {#eq:esc-interior}
其中$C$仅依赖于$n$、$\gamma$、$a_0$和$\Lambda$。
:::

这是内部 **Schauder 估计**。证明还需要一个小引理，用来在更大的球上吸收一项。

::: lemma lem:esc-absorb (在更大的球上吸收)
设$h \colon [\frac12, \frac34] \to [0, \infty)$有界，设$m > 0$、$K \ge 0$，且对$\frac12 \le s < t \le \frac34$有$h(s) \le \frac12 h(t) + K (t - s)^{-m}$。则$h(\frac12) \le C K$，其中$C$仅依赖于$m$。
:::

::: proof
设$\tau \in (0, 1)$，$\tau^{-m} = \frac32$，设$s_0 = \frac12$、$s_{j+1} = s_j + \frac14 (1 - \tau) \tau^j$。则$s_j < \frac34$。利用假设$k$次：
$$ h(s_0) \le 2^{-k} h(s_k) + K \Big( \frac{4}{1 - \tau} \Big)^m \sum_{j=0}^{k-1} \Big( \frac34 \Big)^j , $$
因为$2^{-j} \tau^{-jm} = (\frac34)^j$。设$k \to \infty$。
:::

::: proof {of=thm:esc-interior}
*导数的方程。* 固定 $x_0 \in B_1$，写出 $A_0 = A(x_0)$。方程 $Lu = f$表示
$$ -\sum_{i,j} a_{ij}(x_0) \, \partial_{ij} u = g , \qquad g = f + \sum_{i,j} \big( a_{ij} - a_{ij}(x_0) \big) \partial_{ij} u - b \cdot \nabla u - cu . $$ {#eq:esc-frozen-second}
设 $w = \partial_k u$。对于 $\varphi \in C_c^\infty(B_1)$，乘以 $-\partial_k \varphi$ 并积分。因为 $A_0$ 是常数，可以进行两次分部积分，同样适用于 $u$ 的$C^2$类（在 $\varphi$ 的支撑邻域内，可将 $u$ 近似为光滑函数）：
$$ \int A_0 \nabla w \cdot \nabla \varphi \, dx = \int \sum_{i,j} a_{ij}(x_0) \, \partial_{ij} u \, \partial_k \varphi \, dx = -\int g \, \partial_k \varphi \, dx . $$
所以 $-\operatorname{div}(A_0 \nabla w) = -\operatorname{div} F$与$F = -g e_k$在@eq:esc-divergence-source意义下成立。

*一对球。* 设$\frac12 \le s < t \le \frac78$，$N_t = \sup_{B_t} (|u| + |\nabla u| + |D^2 u|)$。它有限，因为$u \in C^2(B_1)$。设$x_0 \in B_s$，$R_0 = t - s$。在$B_R(x_0)$上，$R \le R_0$处，函数$u$和$\nabla u$的变化至多为$R N_t$。所以
$$ |g(x) - g(x_0)| \le C R^\gamma \big( [f]_\gamma + N_t \big) , \qquad J(F, B_R(x_0)) \le C R^{n + 2\gamma} \big( [f]_\gamma + N_t \big)^2 . $$
将此式代入@eq:esc-comparison，对$k$求和，并使用@lem:esc-iteration结合$a = n + 2$、$b = n + 2\gamma$和$\varepsilon = 0$。关于$r \le R_0$
$$ J \big( D^2 u, B_r(x_0) \big) \le C \Big( \frac{r}{R_0} \Big)^{n+2\gamma} R_0^n N_t^2 + C r^{n+2\gamma} \big( [f]_\gamma + N_t \big)^2 \le C \, \frac{r^{n + 2\gamma}}{R_0^{2\gamma}} \big( [f]_\gamma + N_t \big)^2 , $$
因为$J(D^2 u, B_{R_0}(x_0)) \le C R_0^n N_t^2$。由@thm:esc-campanato，取$B_t$、$B_s$，$U$可用在$V$上，而$|x - y| > \frac12 R_0$可直接处理，
$$ [D^2 u]_{\gamma; B_s} \le \frac{C_1}{(t - s)^\gamma} \big( [f]_\gamma + N_t \big) . $$ {#eq:esc-one-pair}

*吸收。* 由@eq:esc-one-pair取$t = \frac78$，函数$h(s) = [D^2 u]_{\gamma; B_s}$在$[\frac12, \frac34]$上有界。特别地，$u \in C^{2,\gamma}(\bar B_{3/4})$，且@lem:esc-interpolation适用于满足$t \le \frac34$的$B_t$。对$\delta \le \frac14$，它给出$N_t \le C_2 \delta^\gamma h(t) + C \delta^{-2} \sup |u|$。取足够小的常数$c$，令$\delta = c (t - s)$，使$C_1 (t - s)^{-\gamma} \, C_2 \delta^\gamma \le \frac12$。然后
$$ h(s) \le \frac12 h(t) + C (t - s)^{-2-\gamma} \big( \sup |u| + \lVert f \rVert_{C^{0,\gamma}} \big) . $$
@lem:esc-absorb控制$h(\frac12)$，@lem:esc-interpolation控制$B_{1/2}$上的低阶导数。
:::

证明一举给出两个结果。定性部分说明：属于$C^2$类的解属于$C^{2,\gamma}$类。定量部分是一个只含$\sup |u|$和数据项的估计。

::: example ex:esc-root-coefficient (一个带有根号的系数)
考虑单位圆盘内$-(1 + |x|^{1/2}) \, \Delta u = 1$，在圆周上满足$u = 0$。解是径向的，且$(r u')' = -\frac{r}{1 + r^{1/2}}$。在接近$0$时有$\frac{r}{1 + r^{1/2}} = r - r^{3/2} + \dots$，因此
$$ \frac{u'}{r} = -\frac12 + \frac25 \, r^{1/2} + \dots , \qquad u'' = -\frac12 + \frac35 \, r^{1/2} + \dots . $$
二阶导数是 Hölder 连续的，指数为$\frac12$，且不能更大了。这就是系数的指数。该定理给的就是这么多，例子表明不能更多。
:::

## 其他球，其他集合

由缩放，该估计在每个球上成立。设$R \le 1$中$u$在$B_R(x_0)$上，令$v(y) = u(x_0 + Ry)$。则$v$满足一个方程，其系数$a_{ij}$、$R b_i$和$R^2 c$在点$x_0 + Ry$处与原方程相同，范数仍至多为$\Lambda$，右端项为$R^2 f$。所以
$$ R \sup_{B_{R/2}} |\nabla u| + R^2 \sup_{B_{R/2}} |D^2 u| + R^{2+\gamma} [D^2 u]_{\gamma; B_{R/2}} \le C \big( \sup_{B_R} |u| + R^2 \sup_{B_R} |f| + R^{2+\gamma} [f]_{\gamma; B_R} \big) $$ {#eq:esc-interior-scaled}
以$x_0$周围的球为基准。若$V \Subset U$和$L$在$U$上被限制于$a_0$、$\Lambda$，则用半径为$R = \min(1, \frac12 \operatorname{dist}(V, \partial U))$的球覆盖$\bar V$，并结合估计。距离超过$\frac R2$的点通过上确界进行比较。所以
$$ \lVert u \rVert_{C^{2,\gamma}(\bar V)} \le C \big( \sup_U |u| + \lVert f \rVert_{C^{0,\gamma}(\bar U)} \big) . $$ {#eq:esc-interior-set}
现在$C$也取决于$V$与$\partial U$之间的距离。

::: check chk:esc-interior
1. 在证明@thm:esc-divergence的第一步中，为什么不能取$\delta = 0$？
2. @thm:esc-interior 的证明中使用了 $a_{ij}(x_0)$ 不依赖于 $x$ 这一事实吗？
3. 设$L = -\Delta$定义在$\mathbb{R}^n$上，令$R \to \infty$，沿@eq:esc-interior-scaled。如果$u$和$f$有界，还剩下什么？
4. 这个估计在右边有$\sup |u|$。给出一个例子，其中$f = 0$成立，但左边不是$0$。
:::
