---
title: 答案与解法
---

## 检查题的答案

::: answer chk:ecz-opening
1. $\partial_{11} (xy \log r) = \frac{3xy}{r^2} - \frac{2x^3 y}{r^4}$和$\partial_{22} (xy \log r) = \frac{3xy}{r^2} - \frac{2xy^3}{r^4}$。两者都有界。只有混合导数无界。
2. 两者之和是$\frac{6xy}{r^2} - \frac{2xy}{r^2} = \frac{4xy}{r^2} = 2 \sin 2\theta$。在两条对角线上，其绝对值为$2$。
3. 两次分部积分得到$\int (\partial_{12} u)^2 = \int \partial_{11} u \, \partial_{22} u$，以及$4ab \le (a + b)^2$。所以$4 \int (\partial_{12} u)^2 \le \int (\Delta u)^2$。
4. 不对。集合$|\partial_{12} \Phi| > t$包含在$\{ r^2 < \frac{1}{2\pi t} \}$中，其测度至多为$\frac{1}{2t}$。但它上面的积分仍然是无穷大。
:::

::: answer chk:ecz-cubes
1. 在两个高度上各有一个区间，都是$(0, \frac12)$，平均值为$1$。在$(0, 1)$上的平均值$\frac12$不超过$\frac12$。
2. $(0, \frac18)$。在$(0, 2^{-k})$上的平均值是$2 \cdot 2^{k/2}$，而$k = 3$是使其超过$4$的第一个$k$。
3. 如果$Q_0$上的平均值高于$t$，立方体$Q_0$就无法停止，也没有更大的立方体能把它的平均值限制在$2^n t$以内。
4. 设$Q$停在高度$t$。它的平均值也高于$s$。因此，在从$Q_0$到$Q$的立方体链中，存在第一个平均值高于$s$的立方体。它停在高度$s$。对于$\mathbb{R}^n$，两个高度都使用同一个网格。
:::

::: answer chk:ecz-weak-bound
1. $\omega_2 = \pi$，因此公式给出$\frac{1}{2\pi} \cdot \frac{2xy}{r^4}$。梯度是$-3$次齐次的，并且在单位圆上有界。
2. 在极坐标下，它是集合$r^2 < \frac{|\cos\theta \sin\theta|}{\pi t}$。它的测度是$\frac{1}{\pi t}$。这是该定理允许的最大增长。
3. 在@lem:ecz-cancellation中对每个$b_k$，衰减从立方体$Q_k$开始度量。若只有$\int b \, dx = 0$，函数$T b_k$在$B_k$之外将不可积。
4. 乘子之和是$-\sum_i \xi_i^2 / |\xi|^2 = -1$。
:::

::: answer chk:ecz-inequality
1. 括号中的值是$6 + 12 = 18$。所以$\lVert Sf \rVert_{3/2} \le 18^{2/3} \lVert f \rVert_{3/2} \approx 6.87 \, \lVert f \rVert_{3/2}$。
2. 在每一点，由 Cauchy–Schwarz 不等式有$|\Delta u| \le \sqrt n \, |D^2 u|$。对于$p = 2$和$u \in W^{2,2}(\mathbb{R}^n)$，由@eq:ecz-l2知常数为$1$。
3. 不对。$u = x_1^2 - x_2^2$满足$\Delta u = 0$，而$D^2 u$是非$0$的常数。该定理从一开始就要求$D^2 u$属于$L^p$。
4. 奇延拓在平面处从$-1$跳到$1$。所以它不属于$W^{1,p}$。
:::

::: answer chk:ecz-variable
1. @thm:ecz-interior要求$A$一致连续且一致椭圆，$b$和$c$有界且可测。@thm:esc-interior要求它们都属于$C^{0,\gamma}$。
2. $D^2 |x|^\alpha = \alpha |x|^{\alpha-2} \big( I + (\alpha - 2) \frac{x \otimes x}{|x|^2} \big)$。与$I$相乘得到$n + \alpha - 2$，与$\beta \frac{x \otimes x}{|x|^2}$相乘得到$\beta(\alpha - 1)$。
3. $\alpha = 1 - \frac28 = \frac34$，且$p < \frac{3}{5/4} = \frac{12}{5}$。
4. 在半立方体中：对作用于$\mathbb{R}^n_+$的函数，@lem:ecz-small-support需要迹等于$0$。
:::

::: answer chk:ecz-solvability
1. 对于$p < \frac32$，解是$u = -\log |x|$，因为$\Delta \log |x| = |x|^{-2}$在$\mathbb{R}^3$中成立。
2. 若一个集合远离$0$且远离整个边界，则它到边界的距离为正。因此@thm:ecz-interior在它上面适用，且$u$有界。
3. $u \in L^6(U)$，所以$u^4 \in L^{3/2}(U)$和$u \in W^{2,3/2}(U)$。这个空间对所有满足$q < \infty$的指标都包含在$L^q(U)$中。
:::

::: answer chk:ecz-oscillation
1. $|w - w_Q| \le |w - m| + |m - w_Q|$，且$|m - w_Q|$至多是$|m - w|$的平均值。
2. 平均值是$\frac12$，并且处处有$|w - \frac12| = \frac12$。所以它是$\frac12$。对于平均值为$\lambda$的指示函数，它是$2\lambda(1 - \lambda) \le \frac12$。
3. 是的。取$x = a e^{-s}$和$\ell = \log \frac1a$，我们得到$\sqrt{\ell + s} - \sqrt\ell \le \sqrt s$。因此$|w - \sqrt\ell|$的平均值至多为$\int_0^\infty \sqrt s \, e^{-s} \, ds < 1$。
4. $c_1 = \frac14 \log 2$和$c = \frac18 \log 2 \approx 0.087$。
:::

::: answer chk:ecz-meyers
1. 在同一个球上，$\big( \frac{1}{|B|} \int_B g \, dx \big)^q \le \frac{1}{|B|} \int_B g^q \, dx$。
2. $s = 1$和$q = 2$用于$n = 2$，$s = \frac65$和$q = \frac53$用于$n = 3$。
3. $\sqrt2 \cdot \frac34 \approx 1.061$ 和 $4^{1/3} \cdot \frac34 \approx 1.191$。
4. $1 - \sqrt{a_0/a_1} = \frac23$，所以$\frac{a_1}{a_0} = 9$。
:::

::: answer chk:ecz-computing
1. 平均值是$3 \le 4$。切一刀之后，各部分都是单个格子，值为$9$的那个格子停止。单个格子上的平均值就是它的值。所以$g = f$和$b = 0$。
2. 在一个周期上，由分部积分知$\Delta u$的积分是$0$。
3. 对于每个平均值为$0$的$f$，它介于$-\int f^2 \, dx$和$0$之间。
4. $6.1179 + 2 \log 2 \approx 7.504$.
:::

## 练习题的解答

::: solution exr:ecz-symbol
1. $|m| = |\cos\theta \sin\theta| = \frac12 |\sin 2\theta| \le \frac12$。由 Plancherel 定理得$\lVert T_{12} f \rVert_2 \le \frac12 \lVert f \rVert_2$。如果$\hat f$在对角线$\theta = \frac\pi4$及其对角扇区附近的小扇形之外为$0$，则商可以任意接近$\frac12$。
2. 乘子是$-\frac{4\pi^2 \xi_1 \xi_2}{1 + 4\pi^2 |\xi|^2}$。它的上确界也是$\frac12$，在对角线方向上趋于无穷时取得。所以范数相同。项$u$只改变低频部分。
:::

::: solution exr:ecz-circle-mean
在半径为$r$的球面上，当$i \ne j$时，由反射$x_i \mapsto -x_i$可知$x_i x_j$的积分为$0$。当$i = j$时，$x_1^2, \dots, x_n^2$的积分相等，其和为$r^2 \cdot |\partial B_r|$。因此$\frac{n x_i^2}{r^{n+2}} - \frac{1}{r^n}$的积分为$|\partial B_r| \, \big( \frac{1}{r^n} - \frac{1}{r^n} \big) = 0$。
:::

::: solution exr:ecz-scaling
1. $D^2 v(x) = \lambda^2 D^2 u(\lambda x)$，而变量代换$y = \lambda x$得到因子$\lambda^{-n/p}$。对$\Delta v$也同样成立。
2. 对于$v$不等式是$\lambda^{2 - n/p} \lVert D^2 u \rVert_p \le C \lambda^{2 - n/q} \lVert \Delta u \rVert_q$。若$p \ne q$，令$\lambda \to 0$或$\lambda \to \infty$，使得$\lambda^{n/p - n/q} \to 0$。这得到$D^2 u = 0$对所有$u$成立，这是错误的。
:::

::: solution exr:ecz-indicator
$(0, 1)$、$(0, \frac12)$、$(0, \frac14)$、$(0, \frac18)$上的平均值是$\frac18, \frac14, \frac12, 1$。

对于$t = \frac12$，区间$(0, \frac18)$终止，别的区间都不终止。所以$g = f$和$b = 0$。对于$t = \frac25$，区间$(0, \frac14)$终止。于是$g = \frac12$在它上面成立，$0$在它外面成立，$b = \frac12$在$(0, \frac18)$上成立，$b = -\frac12$在$(\frac18, \frac14)$上成立。
:::

::: solution exr:ecz-weak-not-strong
1. 由@eq:ecz-off-support$Tf(x) - K(x) = \int_{(0,1)^2} (K(x - y) - K(x)) \, dy$。对于$|y| \le \sqrt2$和$|x| \ge 4$，从$x - y$到$x$的线段位于$B_{|x|/2}$之外。因此差值最多为$C|x|^{-3}$，这对$|x| \ge 4$是可积的。但$\int_{|x| > 4} |K| \, dx = \frac2\pi \int_4^\infty \frac{dr}{r} = \infty$。
2. $\{ |K| > t \}$的测度是$\frac{1}{2\pi t} \int_0^{2\pi} |\cos\theta \sin\theta| \, d\theta = \frac{1}{\pi t}$。设$0 < \delta < 1$。对于$|x| \ge R = \big( \frac{C}{\delta t} \big)^{1/3}$，我们有$|Tf - K| \le \delta t$。因此在$B_R$之外，集合$\{ |Tf| > t \}$夹在$\{ |K| > (1 + \delta) t \}$和$\{ |K| > (1 - \delta) t \}$之间。由于$t \, |B_R|$是$t^{1/3}$的倍数，它趋于$0$，而$t \, |\{ |Tf| > t \}|$的极限在$\frac{1}{\pi (1 + \delta)}$和$\frac{1}{\pi (1 - \delta)}$之间。
:::

::: solution exr:ecz-cubes-maximal
1. 设$x \in Q_k$，令$s$为边长。以$x$为中心、半径为$s \sqrt n$的球$B$包含$Q_k$。因此$Mf(x) \ge \frac{|Q_k|}{|B|} \, |f|_{Q_k} > \frac{t}{\omega_n n^{n/2}}$。
2. 设 $x$ 在所有 $3Q_k$ 之外，且设 $B = B_r(x)$。若 $Q_k$ 与 $B$ 相交，则其边长至多为 $r$，因为 $x$ 到 $Q_k$ 的距离至少为该值。因此，$Q_k$ 位于半径为 $(1 + \sqrt n) r$ 的球内。在 $|f| \le t$ 之外，所以
$$ \int_B |f| \, dx \le t |B| + \sum_{Q_k \cap B \ne \emptyset} 2^n t \, |Q_k| \le \big( 1 + 2^n (1 + \sqrt n)^n \big) \, t \, |B| . $$
3. 由@eq:ecz-stop-volume得$|\{ Mf > Ct \}| \le \sum_k 3^n |Q_k| \le \frac{3^n}{t} \lVert f \rVert_1$。
:::

::: solution exr:ecz-best-l2
1. $\partial_{ij} u$的变换是$-4\pi^2 \xi_i \xi_j \hat u$。平方和是$16\pi^4 |\xi|^4 |\hat u|^2$，即$\Delta u$的变换的平方。
2. 乘数 $\frac{\xi_1^2}{|\xi|^2}$ 至多为 $1$。若 $\hat u$ 是实数且为偶数，且 $0$ 位于 $\xi_1$ 轴附近的一个小锥体之外，则商接近 $1$。等式成立需要 $\big( 1 - \frac{\xi_1^4}{|\xi|^4} \big) |\xi|^4 |\hat u|^2 = 0$ 几乎处处成立。括号仅在轴上为 $0$，而轴是一个零测集。因此 $\hat u = 0$。
:::

::: solution exr:ecz-gradient-product
将$\mathbb{R}^n$切成边长为$2\varepsilon$的立方体，并在每个立方体上使用@lem:ecz-tiling，取$r = \varepsilon$。$p$次幂之和与闵可夫斯基不等式给出$\lVert \nabla u \rVert_p \le \varepsilon \lVert D^2 u \rVert_p + \frac C\varepsilon \lVert u \rVert_p$，对每个$\varepsilon > 0$成立。若$D^2 u = 0$，令$\varepsilon \to \infty$。若不然，取$\varepsilon^2 = \lVert u \rVert_p / \lVert D^2 u \rVert_p$。这给出$\lVert \nabla u \rVert_p^2 \le (1 + C)^2 \lVert u \rVert_p \lVert D^2 u \rVert_p$。现在使用@thm:ecz-inequality。

对于$p = 2$：$\int |\nabla u|^2 \, dx = -\int u \, \Delta u \, dx \le \lVert u \rVert_2 \lVert \Delta u \rVert_2$。
:::

::: solution exr:ecz-reverse-power
*$|y| \ge 2r$.* 在$B$上有$\frac12 |y| \le |x| \le \frac32 |y|$。所以$g$在$B$上的最大值至多是最小值的$3^a$倍，$M = 3^{aq}$就够了。

*$|y| < 2r$.* 然后是 $B \subset B_{3r}(0)$。因此，$g^q$ 对 $B$ 的平均值至多是 $3^n$ 乘以它对 $B_{3r}(0)$ 的平均值，即 $\frac{n}{n - aq} (3r)^{-aq}$。$g$ 对 $B$ 的平均值至少是 $(3r)^{-a}$。所以 $M = \frac{3^n n}{n - aq}$ 是足够的。

对于$aq \ge n$，每个包含$0$的球的左边都是无穷的。对于$a < n$，右边是有限的，因此没有$M$。
:::

::: solution exr:ecz-helmholtz
1. 设$w = -\Phi * \operatorname{div} F$。它是光滑的，且$\Delta w = \operatorname{div} F$。由@prop:ecz-operator的第2部分，$\partial_i w = -\sum_j \partial_{ij} (\Phi * F_j) = -\sum_j T_{ij} F_j = G_i$。因此$\operatorname{div} H = \operatorname{div} F - \Delta w = 0$。其界为@eq:ecz-operator-lp。
2. $h = \nabla w_1 - G = H - H_1$是$w_1 - w$的梯度，散度为$0$。因此由韦伊引理，$w_1 - w$是调和的，且$h$的各分量在$L^p$中是调和函数。由平均值性质和 Hölder 不等式，当$r \to \infty$时$|h(x)| \le |B_r|^{-1/p} \lVert h \rVert_p \to 0$。
3. 映射$F \mapsto G$在一个稠密集上于$L^p$中连续，因此可以延拓。在$L^p$中，梯度序列的极限是$W^{1,p}_{\mathrm{loc}}$中某个函数的梯度：减去$B_1$上的平均值，并在大球上使用@cor:esm-sobolev-poincare。方程$\operatorname{div} H = 0$按弱意义成立。当$p = 2$时，乘子矩阵$\frac{\xi_i \xi_j}{|\xi|^2}$对每个$\xi$都是正交投影。因此$\int G \cdot H \, dx = 0$，而$F \mapsto G$的范数为$1$。
:::

::: solution exr:ecz-neumann
1. 令 $\tilde u$ 为 $u$ 的偶延拓。如同 @lem:ecz-half-space 的证明一样，它属于 $W^{1,p}(\mathbb{R}^n)$。其导数 $\partial_i \tilde u$ 是 $\partial_i u$ 的偶延拓，对于 $i < n$，而 $\partial_n \tilde u$ 是 $\partial_n u$ 的奇延拓。偶延拓始终属于 $W^{1,p}$，而奇延拓也属于，因为 $\partial_n u$ 的迹是 $0$。因此 $\tilde u \in W^{2,p}(\mathbb{R}^n)$，且 $\Delta \tilde u$ 是 $\Delta u$ 的偶延拓。使用 @eq:ecz-inequality。
2. 条件是$A_0 \nabla u \cdot e_n = 0$。设$u(x) = v(Sx)$，其中$S A_0 S^T = I$。则$A_0 \nabla u(x) = A_0 S^T \nabla v(Sx) = S^{-1} \nabla v(Sx)$。由于$S$把平面$\{ x_n = 0 \}$映到自身，$S^{-T} e_n$是$e_n$的倍数。于是条件化为$\partial_n v = 0$。这是弱形式的自然条件。对于$\partial_n u = 0$，若$A_0 e_n$不是$e_n$的倍数，反射就不成立。
:::

::: solution exr:ecz-gradient-continuous
1. 由@thm:esm-embedding取$k = 2$，得$W^{2,p}(U) \subset C^{1,\gamma}(\bar U)$，其中$\gamma = 1 - \frac np$；再由@eq:ecz-solvability，其范数至多为$C \lVert u \rVert_{W^{2,p}(U)} \le C \lVert f \rVert_{L^p(U)}$。
2. 设$s = -\log r$，$g = s^\beta$。由@exr:esc-product-laplacian取$H = x_1$，得$\Delta u = x_1 \big( g'' + \frac{n+1}{r} g' \big)$。由于在$0$附近$|g'| \le C r^{-1} s^{\beta-1}$且$|g''| \le C r^{-2} s^{\beta-1}$，$u$的所有二阶导数至多为$C r^{-1} s^{\beta - 1}$。$n$次幂的积分是$\int s^{-n(1-\beta)} \frac{dr}{r} = \int s^{-n(1 - \beta)} \, ds$的倍数，由于$n(1 - \beta) > 1$而有限。但是$\partial_1 u = s^\beta + O(1)$。若$0 \in U$，用截断函数取$\zeta u$，它就是$f = -\Delta(\zeta u) \in L^n(U)$的解。
:::

::: solution exr:ecz-corner-coefficients
1. 在$\theta = \frac\pi2$处，数值为$\cos \frac{\alpha\pi}{4}$和$c \sin \frac{\alpha\pi}{4}$。$A$与$\varphi'$的乘积分别为$-a \alpha \sin \frac{\alpha\pi}{4}$和$-b c \alpha \cos \frac{\alpha\pi}{4}$。所以$c = \cot \frac{\alpha\pi}{4}$和
$$ \tan^2 \frac{\alpha\pi}{4} = \frac ba , \qquad \alpha = \frac4\pi \arctan \sqrt{b/a} . $$
在$\theta = \pi$中我们得到相同的两个方程，因为$\varphi(\pi) = -\varphi(0)$。
2. 在每个象限中$\varphi'' = -\alpha^2 \varphi$，所以$u$在那里是调和的。对$\eta \in C_c^\infty(B_1)$，在$B_\varepsilon$之外的四个扇区中分部积分。在坐标轴上，由于$A$与$\varphi'$的乘积连续，各项$A \, \partial_\nu u \, \eta$相互抵消。圆周$\partial B_\varepsilon$贡献至多$C \varepsilon^{\alpha - 1} \cdot \varepsilon \to 0$。由于$|\nabla u| \le C r^{\alpha-1}$属于$L^2$，极限为$\int A \nabla u \cdot \nabla \eta \, dx = 0$。同理，逐点梯度就是弱梯度，因此$u \in H^1(B_1)$。
3. 当$(1 - \alpha) p < 2$时成立。对$a = 4$和$b = 1$，我们有$\alpha = 0.5903$，极限为$4.88$。在@eq:ecz-meyers-limit中，同样的比值给出$4$。这相符：在$[0, 1]$上$\arctan x \ge \frac\pi4 x$，所以$\alpha \ge \sqrt{b/a}$。
4. 若$u \in W^{2,p}(B_1)$，则$\nabla u \in W^{1,p}$在$x_2$轴的每一段上都有一个迹。但$\frac1r \partial_\theta u = r^{\alpha-1} \varphi'$从两侧得到的值的商为$\frac ba \ne 1$，且它们不等于$0$。
:::

::: solution exr:ecz-meyers-limit
1. 设$v(x_1, x_2)$是@ex:ecz-radial和$u(x) = v(x_1, x_2)$的函数。对前两个变量取例中的矩阵，其余变量在行列式对角线上取$a_0$。则$u$是$B_1$中的弱解，且$f = 0$，而当$p \ge 2 / (1 - \sqrt{a_0/a_1})$时$\nabla u$不在$L^p(B_{1/2})$中。因此$2 < p_0 < 2 / (1 - \sqrt{a_0/a_1})$，且右端趋于$2$。
2. $\frac{1}{a_1} A$的特征值在$\frac{a_0}{a_1}$和$1$之间。因此$|E\xi| \le \big( 1 - \frac{a_0}{a_1} \big) |\xi|$。映射$G \mapsto P(EG) + \frac{1}{a_1} PF$在$L^2$中是压缩，因为$C_2 = 1$，并在$L^p$中由假设也是压缩。从$0$出发的迭代在两个空间中都收敛。因此极限是同一个函数$G \in L^2 \cap L^p$。它是梯度，即$G = \nabla w$。对$\varphi \in C_c^\infty$，有$\int P(V) \cdot \nabla \varphi \, dx = \int V \cdot \nabla \varphi \, dx$。因此$\int (G - EG) \cdot \nabla \varphi \, dx = \frac{1}{a_1} \int F \cdot \nabla \varphi \, dx$，这正是$\operatorname{div}(A \nabla w) = \operatorname{div} F$的弱形式。当$F$时，$w$的梯度属于$L^p$，对接近$2$的$p$成立。增益只依赖于$\frac{a_0}{a_1}$和$C_p$。
:::

::: solution exr:ecz-principal-value
1. 我们有 $|K(x)| \le C|x|^{-n}$ 和 $|\nabla K(x)| \le C |x|^{-n-1}$。对于 $\xi = 0$，变换为 $0$。设 $\xi \ne 0$ 和 $\rho = \frac{1}{|\xi|}$。包含 $|x| < \rho$ 的部分是
$$ \Big| \int_{\varepsilon < |x| < \min(\rho, R)} K(x) \big( e^{-2\pi i x \cdot \xi} - 1 \big) \, dx \Big| \le \int_{|x| < \rho} C |x|^{-n} \, 2\pi |x| |\xi| \, dx = C \rho |\xi| = C . $$
对于部分$D = \{ \varepsilon' < |x| < R \}$与$\varepsilon' = \max(\varepsilon, \rho)$，设$z = \frac{\xi}{2|\xi|^2}$。则$e^{-2\pi i (x - z) \cdot \xi} = -e^{-2\pi i x \cdot \xi}$，因此积分$I$在$D$上满足
$$ 2I = \int_D K(x) \, e^{-2\pi i x \cdot \xi} \, dx - \int_{D + z} K(x - z) \, e^{-2\pi i x \cdot \xi} \, dx . $$
在$D \cap (D + z)$上，核函数之差最多为$C |z| |x|^{-n-1}$，因为$|z| = \frac\rho2 \le \frac12 |x|$，其积分最多为$\frac{C|z|}{\rho} = C$。其余部分位于半径为$\varepsilon'$和$R$、厚度为$|z|$的壳层中，这两个半径均至少为$\rho$。在这些位置上，$|K| \le C r^{-n}$成立，且每个壳层的体积最多为$C r^{n-1} |z|$。因此，它最多贡献$C$。
2. 设 $f \in C_c^\infty$。对于 $\varepsilon' < \varepsilon$，平均值 $0$ 给出 $\big| \int_{\varepsilon' < |y| < \varepsilon} K(y) (f(x - y) - f(x)) \, dy \big| \le C \varepsilon \sup |\nabla f|$，且在某个固定球外成立 $0$。对于 $R' > R$，$K$ 在 $R < |y| < R'$ 中的部分具有上确界 $C R^{-n}$，且在 $L^2$ 中的范数至多为 $C R^{-n/2}$。因此，其与 $f$ 的卷积在统一意义下且在 $L^2$ 中都很小。故卷积在统一意义下且在 $L^2$ 中收敛。根据第一部分，它们在 $L^2$ 上的算子范数均小于一个常数。用 $C_c^\infty$ 中的函数逼近 $f \in L^2$ 即可得出结论。
3. 极限$T$在$L^2$上有界。若$f \in L^2$在开集$V$上是$0$的，则对$x \in V$，积分$K_{\varepsilon,R} * f(x)$收敛于$\int K(x - y) f(y) \, dy$。因此@eq:ecz-off-support成立。而@eq:ecz-kernel-difference由$\nabla K$的有界性得出。所以@thm:ecz-weak-bound的证明成立。@lem:ecz-interpolation给出$1 < p < 2$。对于$p > 2$，使用对偶性：伴随算子的核为$K(-x)$，它满足相同的假设条件。
:::

::: solution exr:ecz-quasiconformal
1. 设$s_1 \ge s_2$为$Df$在$J > 0$点处的奇异值。则$J = s_1 s_2$，且$A$的特征值为$\frac{s_1 s_2}{s_1^2} = \frac{s_2}{s_1}$和$\frac{s_1}{s_2}$。假设为$s_1^2 \le \kappa s_1 s_2$，所以$\frac{s_1}{s_2} \le \kappa$。
2. $Df^T$的列是$\nabla u$和$\nabla v$。所以$A \nabla u = J \, Df^{-1} Df^{-T} Df^T e_1 = J \, Df^{-1} e_1 = (\partial_2 v, -\partial_1 v)$。同样地$A \nabla v = (-\partial_2 u, \partial_1 u)$。在$J = 0$处，假设给出$Df = 0$，且两边都是$0$。对于$\varphi \in C_c^\infty(B_1)$，我们得到$\int A \nabla u \cdot \nabla \varphi \, dx = \int (\partial_2 v \, \partial_1 \varphi - \partial_1 v \, \partial_2 \varphi) \, dx = \int v \, (\partial_{12} \varphi - \partial_{12} \varphi) \, dx = 0$。
3. 使用@thm:ecz-meyers来表示$u$和$v$，并结合$a_0 = \frac1\kappa$与$a_1 = \kappa$。由霍尔德不等式得$\int_E J \, dx \le \int_E |Df|^2 \, dx \le \lVert Df \rVert_{L^p(B_{1/2})}^2 \, |E|^{1 - 2/p}$。函数$J$在$E$上的积分等于$f(E)$的面积，如果$f$是光滑的单射映射。因此，$f$最多以幂的形式扭曲面积。
4. 奇异值是$r^{\alpha-1}$和$\alpha r^{\alpha-1}$。所以$\kappa = \frac1\alpha$。且$r^{\alpha - 1} \in L^p(B_1)$恰好对$(1 - \alpha) p < 2$成立，即$p < \frac{2\kappa}{\kappa - 1}$。人们曾猜想，这对所有此类映射都是极限。阿斯塔拉证明了这一点[@astala1994]。
:::

::: solution exr:ecz-power-bound
1. 设 $g = r^{-\beta}$ 与 $0 < \beta < \frac2p$。由 @eq:esc-product-laplacian 得 $\Delta (xy \, g) = xy \big( g'' + \frac5r g' \big) = -\frac12 \beta (4 - \beta) r^{-\beta} \sin 2\theta$。计算得 $\partial_{12} (xy \, g) = r^{-\beta} \big( 1 - \beta + \beta(\beta + 2) \frac{x^2 y^2}{r^4} \big)$，且 $\frac{x^2y^2}{r^4} = \frac14 \sin^2 2\theta$。设 $\zeta \in C_c^\infty(\mathbb{R}^2)$ 在 $\zeta = 1$ 上满足 $B_1$，且 $v = \zeta \, xy \, g$。由于 $\beta p < 2$，有 $v \in W^{2,p}(\mathbb{R}^2)$ 和 $T_{12}(\Delta v) = -\partial_{12} v$。$p$ 次幂在 $B_1$ 上的积分等于角度积分乘以 $\int_0^1 r^{1 - \beta p} \, dr = \frac{1}{2 - \beta p}$。在 $B_1$ 外的部分随着 $\beta \to \frac2p$ 趋于无穷时保持有界。因此，范数之比趋于 @eq:ecz-power-bound 的右边。
2. 对于$u = r^{2-\beta}$我们有$\Delta u = (2 - \beta)^2 r^{-\beta}$和$\partial_{12} u = -\frac12 \beta (2 - \beta) r^{-\beta} \sin 2\theta$。商趋向于$\frac{\beta}{2(2 - \beta)} \, \mu_p$随着$\beta = \frac2p$，且$\frac{\beta}{2 - \beta} = \frac{1}{p-1}$。
3. 数值为：

| $p$ | $1.1$ | $2$ | $4$ | $16$ |
| --- | --- | --- | --- | --- |
| 第一部分 | $0.438$ | $0.433$ | $0.997$ | $4.172$ |
| 第二部分 | $3.228$ | $0.354$ | $0.130$ | $0.030$ |
| 规范 | $5$ | $0.5$ | $1.5$ | $7.5$ |

对于$p$接近$1$时，指数$\beta$接近$2$。在第二部分中，拉普拉斯算子为正且接近点质量，而$\partial_{12} u$接近$\partial_{12} \Phi$的倍数。这是@prop:ecz-endpoint在$p = 1$情况下的坏情形。在第一部分中，当$p$较大时，我们接近$xy \log r$，这是$p = \infty$的坏情形。对于$p < 2$，第二部分的界是范数乘以$\mu_p$，且$\frac2\pi < \mu_p < \frac{1}{\sqrt2}$。
:::

::: solution exr:ecz-lean-cubes
一半的部分的均值至多等于整体的均值，因为另一部分的均值非负。这得到$m \le 2t$，其余部分通过树的归纳法完成。

```lean
import Mathlib

namespace Stopping

inductive Tree where
  | leaf : ℚ → Tree
  | node : Tree → Tree → Tree

def mean : Tree → ℚ
  | .leaf v => v
  | .node l r => (mean l + mean r) / 2

def Nonneg : Tree → Prop
  | .leaf v => 0 ≤ v
  | .node l r => Nonneg l ∧ Nonneg r

def stops (t : ℚ) : Tree → List ℚ
  | .leaf _ => []
  | .node l r =>
      (if t < mean l then [mean l] else stops t l) ++
      (if t < mean r then [mean r] else stops t r)

theorem mean_nonneg : ∀ s, Nonneg s → 0 ≤ mean s
  | .leaf _, h => h
  | .node l r, h => by
      have hl := mean_nonneg l h.1
      have hr := mean_nonneg r h.2
      simp only [mean]
      linarith

theorem stops_bound (t : ℚ) : ∀ s, Nonneg s → mean s ≤ t →
    ∀ m ∈ stops t s, t < m ∧ m ≤ 2 * t
  | .leaf _, _, _, m, hm => by simp [stops] at hm
  | .node l r, h, hs, m, hm => by
      have hl := mean_nonneg l h.1
      have hr := mean_nonneg r h.2
      simp only [mean] at hs
      rw [stops, List.mem_append] at hm
      rcases hm with hm | hm
      · split_ifs at hm with c
        · rw [List.mem_singleton] at hm
          subst hm
          exact ⟨c, by linarith⟩
        · exact stops_bound t l h.1 (not_lt.mp c) m hm
      · split_ifs at hm with c
        · rw [List.mem_singleton] at hm
          subst hm
          exact ⟨c, by linarith⟩
        · exact stops_bound t r h.2 (not_lt.mp c) m hm

example : stops 2 (.node (.node (.leaf 5) (.leaf 1)) (.node (.leaf 0) (.leaf 1))) = [3] := by
  norm_num [stops, mean]

end Stopping
```
:::
