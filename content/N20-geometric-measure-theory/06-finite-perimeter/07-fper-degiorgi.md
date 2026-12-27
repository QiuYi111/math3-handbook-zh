---
title: 德·吉奥尔吉结构定理
---

在约化边界的一点上，法向量在小球内一致。本节说明：这时集合本身看起来像一个半空间，并且测度$|D1_E|$就是约化边界的面积。

对$x \in U$和$r > 0$，令$E_{x,r} = \{ \frac{y - x}{r} : y \in E \}$。它是在$x$处用放大镜观察到的$E$，并且是$\frac{U - x}{r}$的子集。对单位向量$\nu$，令$H_\nu = \{ z \in \mathbb{R}^n : z \cdot \nu < 0 \}$，并令$\nu^\perp$为其边界平面。

::: theorem thm:fper-degiorgi (德·吉奥尔吉)
设 $n \ge 2$，且 $E$在开集 $U \subset \mathbb{R}^n$中具有局部有限周长。

1. 设$x \in \partial^*E$和$\nu = \nu_E(x)$。当$r \to 0$时，在$L^1_{\mathrm{loc}}(\mathbb{R}^n)$中$E_{x,r} \to H_\nu$成立，且
$$ r^{1-n} \int_U \varphi \Big( \frac{y - x}{r} \Big) \, d|D1_E|(y) \to \int_{\nu^\perp} \varphi \, d\mathcal{H}^{n-1} \qquad \text{for all } \varphi \in C_c(\mathbb{R}^n) . $$ {#eq:fper-blow-up}
特别是 $\frac{P(E; B(x, r))}{\omega_{n-1} r^{n-1}} \to 1$。
2. 约化边界是$(n-1)$-可求长的，并且
$$ |D1_E| = \mathcal{H}^{n-1} \llcorner \partial^*E , \qquad D1_E = -\nu_E \, \mathcal{H}^{n-1} \llcorner \partial^*E . $$ {#eq:fper-structure}
在每一个$x \in \partial^*E$处，平面$\nu_E(x)^\perp$是$\partial^*E$的近似切平面。
:::

这是**德·吉奥尔吉结构定理**。有限周长集合的约化边界，除一个零测集外（@thm:rcfb-c1），可被可数个$C^1$类曲面覆盖。其面积等于周长。@fig:fper-blowup展示了第一部分。

::: figure fig:fper-blowup {fig=n20-fper-blowup width=0.95}
@ex:fper-bubbles在$0$附近的单位圆盘内，分别放大$1$、$4$、$16$倍的集合。这些是$E_{0,r}$，其中$r = 1, \frac14, \frac1{16}$。最后一幅图是半平面$H_\nu$带$\nu = (0, 1)$。前三幅图中每幅在$0$附近都有小圆盘，但它们相对于画面越来越小。
:::

*证明思路。*集合$E_{x,r}$在每个球内都有有界周长，因此有极限。在极限中法向量是常向量$\nu$，这迫使其成为半空间。密度界使$0$位于其边界上。然后第4章给出可求长性。

::: proof
*第1步：缩放。*设$x \in \partial^*E$、$\nu = \nu_E(x)$，并记$F_r = E_{x,r}$。对$X \in C_c^1(\frac{U - x}{r}; \mathbb{R}^n)$，令$Y(y) = X(\frac{y - x}{r})$。则$\operatorname{div} Y = \frac1r (\operatorname{div} X)(\frac{y - x}{r})$，变量替换给出$\int_{F_r} \operatorname{div} X \, dz = r^{1-n} \int_E \operatorname{div} Y \, dy$。所以对每个紧包含的博雷尔集$A$，当$r$很小时
$$ D1_{F_r}(A) = r^{1-n} D1_E(x + rA) , \qquad |D1_{F_r}|(A) = r^{1-n} |D1_E|(x + rA) . $$ {#eq:fper-scaling}
@eq:fper-blow-up的左边是$\int \varphi \, d|D1_{F_r}|$。

*第2步：取极限。*设$r_j \to 0$。由@lem:fper-density，对每个$R$和所有充分大的$j$有$P(F_{r_j}; B(0, R)) \le 2n \omega_n R^{n-1}$。所以由@thm:fper-compactness，$F_{r_j}$的一个子列在$L^1_{\mathrm{loc}}(\mathbb{R}^n)$中收敛到局部有限周长集合$F$，且弱*收敛有$D1_{F_{r_j}} \to D1_F$。由@thm:hcov-weak-compactness，还可假设对某个拉东测度$\lambda$有弱*收敛$|D1_{F_{r_j}}| \to \lambda$。

设$K = \overline{B}(0, R)$且$\lambda(\partial K) = 0$，其中$R$至多可数例外。由@prop:hcov-weak-limits得$D1_{F_{r_j}}(K) \to D1_F(K)$，由$|D1_{F_{r_j}}|(K) \to \lambda(K)$。由@eq:fper-scaling和@eq:fper-normal-limit，$-\nu \cdot D1_{F_{r_j}}(K)$与$|D1_{F_{r_j}}|(K)$之商趋于$1$。因此
$$ \lambda(K) = -\nu \cdot D1_F(K) \le |D1_F|(K) \le \lambda(K) . $$ {#eq:fper-no-loss}
最后一个不等式是@prop:hcov-weak-limits的第3部分，它说明对所有博雷尔集有$|D1_F| \le \lambda$。所以等号成立。由于$R$可任意大，故$\lambda = |D1_F|$。又有$\int_K (1 - \nu \cdot \nu_F) \, d|D1_F| = 0$，所以关于$|D1_F|$几乎处处有$\nu_F = \nu$，且$D1_F = -\nu \lambda$。

*步骤3：常数法向量对应一个半空间。* 由$u_\varepsilon = 1_F * \rho_\varepsilon$，结合@eq:fper-parts与$\nabla u_\varepsilon(z) = -\nu \int \rho_\varepsilon(z - y) \, d\lambda(y)$可知，$u_\varepsilon$在垂直于$\nu$的方向上不变，且在$\nu$方向上不增加。它是$u_\varepsilon(z) = g_\varepsilon(z \cdot \nu)$加上一个递减函数$g_\varepsilon$。对于一个序列$\varepsilon \to 0$，几乎处处有$u_\varepsilon \to 1_F$。因此，几乎处处有$1_F(z) = g(z \cdot \nu)$，其中$g$是一个递减函数，其取值仅为$0$和$1$。故存在某个$a \in [-\infty, \infty]$使得$F = \{ z \cdot \nu < a \}$成立。

*第4步：平面包含$0$。*对$E$，当$j$大时，在$B(x, r_j R)$中不等式@eq:fper-volume-density成立。缩放后取极限，对每个$R > 0$有$|F \cap B(0, R)| \ge c R^n$和$|B(0, R) \setminus F| \ge c R^n$。若$a > 0$，则第二个不等式在$R < a$处不成立。若$a < 0$，则第一个不等式在$R < |a|$处不成立。因此$a = 0$、$F = H_\nu$，而@prop:fper-lipschitz给出$\lambda = \mathcal{H}^{n-1} \llcorner \nu^\perp$。

每个序列$r_j \to 0$都有一个子列具有同一极限。所以对$r \to 0$收敛成立。球面$\partial B(0, 1)$是$\lambda$的零测集，@prop:hcov-weak-limits的第2部分给出$r^{1-n} P(E; B(x, r)) \to \mathcal{H}^{n-1}(\nu^\perp \cap B(0, 1)) = \omega_{n-1}$。

*第5步：测度。*由@prop:fper-reduced-full及第1部分，测度$\mu = |D1_E|$满足@thm:rcfb-measure的假设条件，取$m = n - 1$、$T_x = \nu_E(x)^\perp$和$\Theta(x) = 1$。正如@sec:rcfb-area所述，该定理对开集上的拉东测度也成立。所以存在$(n-1)$-可求长的博雷尔集$M \subset U$，满足$\mu = \mathcal{H}^{n-1} \llcorner M$。我们比较$M$和$\partial^*E$。首先，$\mathcal{H}^{n-1}(M \setminus \partial^*E) = \mu(M \setminus \partial^*E) = 0$。其次，令$N = \partial^*E \setminus M$。则$\mu(N) = 0$。在每点$x \in N$处，由第1部分，密度$\Theta^{n-1}(\mu, x)$等于$1$。所以@thm:hcov-density-comparison的第1部分给出$\mathcal{H}^{n-1}(N) \le \mu(N) = 0$。从而$\mu = \mathcal{H}^{n-1} \llcorner \partial^*E$，且$\partial^*E$可求长。现在@eq:fper-blow-up说明，在每点$x \in \partial^*E$处，$\nu_E(x)^\perp$是近似切平面。
:::

第2步是约化边界起作用的地方。一般地，测度的极限会丢失变差，就像像素集合所示。这里没有丢失任何变差，因为法向量一致。

当$n = 1$时，定理对$\mathcal{H}^0$（计数测度）成立。由@prop:fper-line，在$\partial^*E$的一点附近，集合是半直线。

::: example ex:fper-bubbles (许多靠近一点的小圆盘)
设$E \subset \mathbb{R}^2$为$\{ y < \frac{x^2}{2} \}$与若干圆盘$D_j$的并集，这些圆盘的圆心为$(0, 2^{-j})$，半径为$\frac12 4^{-j}$，对应$j \ge 1$。这些圆盘互不相交，且不与抛物线相交。$0 \in \partial^*E$吗？

圆盘$D_j$与$\overline{B}(0, r)$相交当且仅当$2^{-j} - \frac12 4^{-j} \le r$，即当且仅当$2^{-j} \le 2r$。这些圆周的长度之和为
$$ \sum_{2^{-j} \le 2r} \pi 4^{-j} \le \tfrac43 \pi (2r)^2 = \tfrac{16}{3} \pi r^2 . $$
测度$D1_E$是各部分测度之和，因为有限并收敛到$E$，且所有长度之和有限。圆盘内抛物线弧的长度为$2r + O(r^3)$，其法向量趋于$(0, 1)$。所以@eq:fper-normal-limit中的商趋于$(0, 1)$，且$0 \in \partial^*E$，其中$\nu_E(0) = (0, 1)$。但$0$的任何邻域的边界都不是一条曲线。约化边界在每一点附近都不是曲面。它只是在测度的意义下看起来像一个曲面。
:::

::: check chk:fper-degiorgi
1. 证明在哪一步在正方形的角落处失效？在该角落处$E_{x,r}$的极限是什么？
2. 求点 $x \in \partial^*E$ 处 $E$ 的密度。
3. 设$E$为@ex:fper-bubbles的集合。定理的第2部分关于$P(E; B(0, 1))$说了什么？
:::
