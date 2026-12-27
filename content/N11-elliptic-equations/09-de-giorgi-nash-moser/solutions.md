---
title: 答案与解法
---

## 检查题的答案

::: answer chk:edg-opening
1. $\alpha = \sqrt{a_1 / a_0} \ge 1$。这并不矛盾。最后一句说的是证明中用到的矩阵，它沿射线方向取值较大。问题中的矩阵是另一个矩阵，它的解更光滑。
2. 梅耶斯定理给出一些$p > 2$，而这个$p$取决于$a_0$和$a_1$。这里$|\nabla u|$位于$r^{\alpha - 1}$的两个倍数之间，所以$\nabla u \in L^p(B_1)$恰好对$(1 - \alpha) p < 2$成立。极限$\frac{2}{1 - \alpha}$大于$2$。对于$a_1 = 4a_0$，它是$4$。
3. $G''(p) = (1 + p^2)^{-3/2}$。右边的不等式在$a_1 = 1$时成立。左边的不等式对每个$a_0 > 0$都不成立，因为$G''(p) \to 0$当$|p| \to \infty$时成立。
:::

::: answer chk:edg-bounded
1. 两边都乘以$3$。对于$u(2x)$，两边保持不变：如果球也缩放，上确界和均值都不会改变。
2. 一步从$L^2$到幂$\frac{2n}{n - 2}$，或在$n = 2$时到任意有限次幂。它达不到上确界。我们必须重复这一步，为此需要针对新函数的卡乔波利不等式：这里取$(u - k_j)_+$，或在@sec:edg-harnack中取$u$的幂。
3. $m_2(u_+, B_R) \le \sqrt\varepsilon$，所以在$B_{R/2}$中$u \le C \sqrt\varepsilon$。一小部分值较大的点在小球中无法保留。@lem:edg-oscillation用到了这一点。
4. 我们需要$f \in L^{q/2}$对某个$q > 3$成立。这意味着$\frac{sq}{2} < 3$对某个$q > 3$成立，因此$s < 2$。
:::

::: answer chk:edg-oscillation
1. $|P| = |Q| = 1 - \frac\varepsilon2$，所以左边是$(l - k)(1 - \frac\varepsilon2)^2$。$|u'|$在$M$上的积分是$l - k$。在极限$\varepsilon \to 0$下，两边相等。
2. 它不在$W^{1,2}(B_R)$中，因此不满足层级不等式。跃变具有无穷能量。
3. $\omega(4^{-j}) \le 2^{-j} \omega(1)$，以及$2^{-j} = (4^{-j})^{1/2}$。指数是$\frac12$。
4. 在符号的选择上，如果$\{ w \le 0 \}$很小，我们使用$-w$，它也必须是一个亚解。初始时刻$|u - m|$的界同时使用了正负两种符号。亚解不必连续。
:::

::: answer chk:edg-harnack
1. 第2和第3部分。在第1部分中，当$s = p = 1$时，因子$s - 1$是$0$。对$p = 1$的估计也成立，但还需要一步。
2. $u$在$B_{R/2}$上的平均值至少为$\frac12$。取$p = 1$时的@eq:edg-weak-harnack给出$\inf_{B_{R/2}} u \ge \frac{1}{2C}$。
3. $u = 0$在$B_R$中。对每个$r < R$用$K = \bar B_r$代入@eq:edg-harnack。
4. $u$是线性的。这个商在$u = 1 + x$和$u = 1 - x$时最大，此时为$\frac{3/2}{1/2} = 3$。
:::

::: answer chk:edg-boundary
1. 两者都是凸的。在切线之外或在边线之外，每个圆盘中的$B_r(x)$都有一半。因此$\theta = \frac\pi2$对两者都成立，对所有$r$也成立。
2. 在中心处，$B_r(0) \setminus U$只是一个点。由@exr:esb-point-capacity可知，$H_0^1(U)$中的函数感受不到这个点。如果$g(0) = 1$且$g = 0$在球面上，则解为$u = 0$，并且在$0$处不取值$1$。
3. 这一论断是：$\eta w_j$在$U$的一个紧子集之外为零。如果没有这一点，$w$可能在$\partial U$处跃变，从而不属于$H^1(B_r)$。
4. 左边保持不变。函数$u(2x)$满足一个含$4 V(2x)$的方程，所以$\Lambda^{n/4}$乘以$4^{n/4} = 2^{n/2}$。范数乘以$2^{-n/2}$。右边也保持不变。
:::

::: answer chk:edg-hilbert
1. 起初我们只知道$\nabla u \in L^2$。函数$\partial_k u$可能没有导数，这时@eq:edg-linearized就没有意义。
2. 关于$v_h$的霍尔德半范数的界。它在$h$上不是一致的，因此阿尔泽拉-阿斯科利定理无法给出极限。
3. 不对。它属于$H^1(B_1)$，而由@thm:edg-smooth所有解都是光滑的。但$|x|$在$0$处不可导。
4. $\nabla u$是霍尔德连续的，并且对每个$V \Subset U$有$u \in H^2(V)$；$\partial_k u$满足@eq:edg-linearized，其中的矩阵连续。要得到$\partial_k u$的$C^{1,\gamma}$，需要$D^2 G$是霍尔德连续的。
:::

::: answer chk:edg-green
1. $\sqrt{\det A} = 8$且$(A^{-1} x \cdot x)^{-1/2} = \frac{2}{|x|}$。所以$\Phi_A = \frac14 \Phi$，由$-4 \Delta \Phi_A = -\Delta \Phi$可直接看出。
2. 当$x$趋于正则边界点时，$G_A(x, y) \to 0$；而$|x - y|^{2 - n}$不趋于$0$。该条件使$x$远离边界。
3. $(E^{-2/3})' = \frac23 c$，所以$E$的变化规律与$t^{-3/2}$相同。
4. 是的。由@eq:edg-capacity可知，$\operatorname{cap}_A$的维纳级数在$\operatorname{cap}$的级数收敛时收敛，且维纳准则对$A$成立，依据@littman1963。
:::

::: answer chk:edg-homogenization
1. 当$e = 1$时，$A(1 + \chi')$是常数$c$，所以$\chi' = \frac cA - 1$。$\chi'$的平均值是$0$，所以$c = \big( \int_0^1 \frac{dy}{A} \big)^{-1}$，且$\bar A = c$。
2. 通量是$\sigma_\varepsilon$和$\nabla w_\varepsilon$，第二个方程中是$\tau_\varepsilon$和$\nabla u_\varepsilon$。两个乘积是同一个函数，方程相减不会消去它。
3. $\bar A = 10 \, I$。调和平均是$\frac{200}{101} = 1.98$，算术平均是$50.5$。
4. 一般不会。如果会的话，那么$A(\frac x\varepsilon) \nabla u_\varepsilon$将弱收敛于$A$乘以$\nabla u$的算术平均值。但极限是$\bar A \nabla u$。
:::

::: answer chk:edg-computing
1. 当$s$较小时，有$\arctan s \approx s$，所以$\alpha \approx \frac4\pi \sqrt{b/a}$。这比$\sqrt{b/a}$大$1.27$倍。两者都趋于$0$。
2. 热量依次穿过两个半单元，而@ex:ewk-wall给出调和平均。对层状材料，这是精确的。算术平均在每个界面处给出过大的通量，误差的量级为$h$。
3. 球心处的单元中心到不了球的边缘。在小球中，缺失部分所占的比例更大。所以测得的振幅衰减过快。
4. 矩阵$A = kI$是对称的，因此$\bar A_{12} = \bar A_{21}$。这是$e = e_1$的平均垂直通量。将$k_{ij} (\chi_j - \chi_i)$对所有水平面求和，并乘以$h$。
:::

## 习题解答

::: solution exr:edg-hundred
*第一部分.* $\alpha = \sqrt{1/100} = 0.1$. 不等式 $|u| \le r^{0.1} \le \frac12$ 对 $r \le 2^{-10} = 0.00098$ 成立。因此，整个差值的一半包含在一个千分之一大小的圆盘内。

*第2部分。*$\frac4\pi \arctan \frac{1}{10} = 0.1269$。
:::

::: solution exr:edg-threshold
这里 $K = C$ 和 $\beta = 1$，所以阈值是 $\frac{1}{Cb}$。放入 $y_k = \frac{1}{Cb} \, b^{-k} z_k$。然后 $z_{k+1} = z_k^2$。在阈值处 $z_0 = 1$ 和 $y_k = \frac{1}{Cb} \, b^{-k} \to 0$。对于双值 $z_k = 2^{2^k}$，以及 $y_k \to \infty$。
:::

::: solution exr:edg-means
在层间，调和平均是$\frac{2}{1 + 1/9} = 1.8$；在层内，算术平均是$5$。棋盘是$\sqrt9 = 3$乘@prop:edg-checkerboard的。由@eq:edg-means，每种图案的数值为$1.8 \le \bar A e \cdot e \le 5$，且层状结构取到两端。
:::

::: solution exr:edg-liouville-bounded
*第2部分。*第1部分是$\beta = 0$的情形。固定$x$和$y$，对大的$R$，在$B_R(0)$中用$m = 0$代入@eq:edg-holder。平均值至多为$K (1 + R)^\beta$，所以对$R \to \infty$有$|u(x) - u(y)| \le C K |x - y|^\gamma R^{-\gamma} (1 + R)^\beta \to 0$。

*第3部分。*设$\beta \in (0, 1)$。函数$r^\beta \cos \theta$关于@prop:edg-sharp-exponent，在$a_0 = \beta^2$和$a_1 = 1$时是$\mathbb{R}^n$上的解。它不是常数，且至多为$|x|^\beta$。
:::

::: solution exr:edg-sequence-proof
阈值为 $K y_0^\beta \le b^{-1/\beta}$。该命题对 $j = 0$ 成立。若它对 $j$ 成立，则
$$ y_{j+1} \le K b^j \, b^{-j(1 + \beta)/\beta} \, y_0^{1+\beta} = b^{-j/\beta} \, K y_0^\beta \, y_0 \le b^{-(j+1)/\beta} y_0 . $$
若递推关系与阈值满足$=$，则两个不等式均为等式。
:::

::: solution exr:edg-positive-subsolution
*第一部分.* 函数 $\eta^2 u \ge 0$ 属于 $H_0^1(B_R)$。它给出 $\int \eta^2 A \nabla u \cdot \nabla u \le -2 \int \eta u \, A \nabla u \cdot \nabla \eta$。因此 $a_0 \int \eta^2 |\nabla u|^2 \le 2 a_1 \int \eta |\nabla u| \, u |\nabla \eta|$，且柯西-施瓦茨不等式得出该结论。

*第二部分.* 设 $\rho^{2-n} = k$。对于 $\varphi \ge 0$ 在 $C_c^\infty(B_R)$ 中，分部积分在 $B_\rho$ 外侧得到 $\int \nabla u_k \cdot \nabla \varphi = -(n - 2) \rho^{1-n} \int_{\partial B_\rho} \varphi \, dS \le 0$。因此 $u_k$ 是一个亚解。设 $\eta = 1$ 在 $B_{R/2}$ 上成立。右边对大的 $k$ 不依赖于 $k$。左边至少为
$$ \int_{B_{R/2} \setminus B_\rho} |\nabla |x|^{2-n}|^2 \, dx = (n - 2) \, n \omega_n \big( k - (R/2)^{2-n} \big) \to \infty . $$
:::

::: solution exr:edg-positive-part
*第一部分.* 由@lem:esb-truncation可知，测试函数属于$H_0^1(U)$，其梯度为$h_\varepsilon(u) \nabla \varphi + \frac{1}{\varepsilon} \varphi \, \mathbf{1}_{\{0 < u < \varepsilon\}} \nabla u$。第二部分给出一项$\ge 0$。因此$\int h_\varepsilon(u) \, A \nabla u \cdot \nabla \varphi \, dx \le 0$。对于$\varepsilon \to 0$，有$h_\varepsilon(u) \to \mathbf{1}_{\{u > 0\}}$，且控制收敛定理给出$\int A \nabla u_+ \cdot \nabla \varphi \, dx \le 0$。若$v \ge 0$属于$H_0^1(U)$且在$\varphi_j \to v$中满足$\varphi_j \in C_c^\infty(U)$，则$(\varphi_j)_+ \to v$属于$H^1(U)$，由@prop:esb-zero-rules得证。经过平滑处理后，这些均为测试函数$\ge 0$，因此该不等式也对$v$成立。

*第2部分。*$|u| = u_+ + (-u)_+$，且两部分都由第1部分满足该不等式。

*第三部分。* $\min(u, v) = u - (u - v)_+$，且$u - v$是一个解。因此最小值是一个超解。
:::

::: solution exr:edg-harnack-line
通量$c = a u'$是常数。设$c \ge 0$，否则作反射。则$u$是递增的。我们有
$$ u(-\tfrac12) \ge \int_{-1}^{-1/2} \frac{c}{a} \, dx \ge \frac{c}{2 a_1} , \qquad u(\tfrac12) - u(-\tfrac12) = \int_{-1/2}^{1/2} \frac ca \, dx \le \frac{c}{a_0} \le \frac{2 a_1}{a_0} \, u(-\tfrac12) . $$
$u(-1) = 0$、$a = a_1$ 在 $(-1, -\frac12)$ 上相等，$a = a_0$ 在 $(-\frac12, \frac12)$ 上相等。因此这里的常数增长类似于 $\frac{a_1}{a_0}$ 的一次幂。
:::

::: solution exr:edg-layers
设$k_h$为调和平均数。对$e = e_1$，令$\chi$仅依赖于$y_1$，且满足$\chi' = \frac{k_h}{k} - 1$。它的平均值为$0$，因此$\chi$是周期的。通量$k (e_1 + \nabla \chi) = k_h e_1$为常数，且@eq:edg-cell成立。所以$\bar A e_1 = k_h e_1$。对$j \ge 2$，令$\chi = 0$：$k(y_1) \, \partial_j \varphi$在$Y$上的积分为$0$，因为$\varphi$关于$y_j$是周期的。所以$\bar A e_j = \big( \int_0^1 k \, dt \big) e_j$。
:::

::: solution exr:edg-loglog
*第一部分.* 取$r = |x|$，则$u_r = -\frac{1}{rL}$成立，并且
$$ f = -u_{rr} - \frac{n - 1}{r} u_r = \frac{n - 2}{r^2 L} + \frac{1}{r^2 L^2} . $$
由于$L \ge 1$，有$0 \le f \le \frac{n - 1}{r^2 L}$。当$n \ge 3$时，作代换$s = L$，得
$$ \int_{B_1} \frac{dx}{r^n L^{n/2}} = n \omega_n \int_1^\infty s^{-n/2} \, ds < \infty . $$
当$n = 2$时，有$f = \frac{1}{r^2 L^2}$，且$\int_{B_1} f \, dx = 2\pi$。当$s > \frac n2$时，$r^{n - 1 - 2s} L^{-2s}$在$(0, 1)$上的积分是无穷大。

*第二部分.* 能量为$n \omega_n \int_0^1 r^{n-3} L^{-2} \, dr < \infty$。函数$(u - \varepsilon)_+$在$\partial B_1$附近为零，并在$H^1(B_1)$中趋于$u$，因此$u \in H_0^1(B_1)$。令$\varphi \in C_c^\infty(B_1)$。我们在$B_\varepsilon$之外分部积分。$\partial B_\varepsilon$上的积分至多为$C \varepsilon^{n-1} \cdot \frac{1}{\varepsilon} \to 0$。所以$\int \nabla u \cdot \nabla \varphi \, dx = \int f \varphi \, dx$。当$n \ge 3$时，有$\frac n2 \ge \frac{2n}{n+2}$，因此由@thm:esm-sobolev得$f \in H^{-1}(B_1)$，方程对所有$\varphi \in H_0^1(B_1)$成立。

*第三部分.* 条件是$q > n$。函数$u$无界，但在$q = n$处有$f \in L^{q/2}(B_1)$。当$q = n$时，指数$\beta = \frac2n - \frac2q$为$0$。于是$y_{j+1} \le C b^j y_j$，而这个不等式并不能推出$y_j \to 0$。
:::

::: solution exr:edg-turn
*第一部分.* 设$\psi \in H_{\mathrm{per}}^1$对所有$\varphi \in H_{\mathrm{per}}^1$满足$\int_Y \nabla \psi \cdot \nabla \varphi = \int_Y J\sigma \cdot \nabla \varphi$，并设$\rho = J\sigma - \nabla \psi$。则$\int_Y \rho \cdot \nabla \varphi = 0$。另外$\int_Y \rho \cdot J \nabla \varphi = 0$：有$\int_Y J\sigma \cdot J \nabla \varphi = \int_Y \sigma \cdot \nabla \varphi = 0$，且$\int_Y \nabla \psi \cdot J \nabla \varphi = 0$，因为二阶导数可交换。对光滑的$\varphi$，场$\nabla(\partial_1 \varphi) - J \nabla (\partial_2 \varphi)$等于$\Delta \varphi \, e_1$，所以$\int_Y \rho_1 \Delta \varphi = 0$。取$\varphi = e^{2\pi i m \cdot y}$，可看出$\rho_1$在$m \ne 0$时的傅里叶系数全为零。因此$\rho_1$是常数；同样地，$\rho_2$。这个常数是$J\sigma$的平均值，即$J \bar A e$。

*第二部分.* 由第一部分，该场$\frac1k (J \bar A e + \nabla \psi) = \frac1k J\sigma = J(e + \nabla \chi_e)$。它和$\nabla \varphi$的积分仍为$0$，同前。所以$\psi$是$\frac1k$沿方向$J \bar A e$的单元问题的解，平均通量为$\bar B J \bar A e = J e$。这对所有$e$都成立，所以$\bar B = J \bar A^{-1} J^{-1}$。

*第三部分.* $\frac1k$在白格上为$\frac{b}{ab}$，在黑格上为$\frac{a}{ab}$。它是$\frac{1}{ab} k$平移$\frac12 e_1$得到的。平移不改变平均通量，常数因子可以提到外面。

*第四部分.* 绕正方形中心旋转$90$度后，$k$不变。所以$J^{-1} \bar A J = \bar A$。与$J$可交换的矩阵是$cI + dJ$。因为$k I$对称，所以$\bar A$也对称，且$d = 0$。由第2和第3部分，$\frac1c = \frac{c}{ab}$，且$c = \sqrt{ab}$。
:::

::: solution exr:edg-hole-filling
设$x \in B_{R/2}$，$r \le \frac R2$。由$B_{R/2}(x)$中的@exr:edq-hole，得$\int_{B_r(x)} |\nabla u|^2 \le C (\frac rR)^{2\alpha} E$，其中$E = \int_{B_R} |\nabla u|^2$。再由@thm:esm-poincare-wirtinger缩放至$B_r(x)$，
$$ J(u, B_r(x)) \le C r^2 \int_{B_r(x)} |\nabla u|^2 \, dx \le C E R^{-2\alpha} \, r^{2 + 2\alpha} . $$
当$n = 2$时，上式就是$\gamma = \alpha$取为@eq:esc-campanato的情形。因此$u$在$B_{R/2}$中 Hölder 连续，指数为$\alpha$。

当$n \ge 3$时，需要$r^{2 + 2\alpha} \le C r^{n + 2\gamma}$，从而$\alpha > \frac{n - 2}{2}$。填洞只给出某个小的$\alpha > 0$。这就是平面情形更简单的原因，Morrey 也这样认为。
:::

::: solution exr:edg-removable
设$\xi_k$是@exr:esb-point-capacity中的函数：$0 \le \xi_k \le 1$，在$0$附近$\xi_k = 1$，在$L^2$中$\nabla \xi_k \to 0$，在收缩到$0$的球外$\xi_k = 0$。

*第一部分.* 设$\eta \in C_c^\infty(B_1)$在$B_{1/2}$上$\eta = 1$，并设$\zeta = \eta (1 - \xi_k)$。用$\zeta^2 u$检验，它在$0$附近为$0$。如同@exr:edg-positive-subsolution那样，
$$ \int \zeta^2 |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int u^2 |\nabla \zeta|^2 \, dx \le C \sup u^2 \Big( \int |\nabla \eta|^2 \, dx + \int |\nabla \xi_k|^2 \, dx \Big) . $$
设$k \to \infty$。由 Fatou 引理，$\nabla u \in L^2(B_{1/2})$。对$\varphi \in C_c^\infty(B_{1/2})$，有$\int u \, \partial_i ((1 - \xi_k) \varphi) = -\int \partial_i u \, (1 - \xi_k) \varphi$。由于$u$有界，且$\nabla \xi_k \to 0$在$L^2$中成立，取极限可知$\nabla u$是$B_{1/2}$中的弱梯度。

*第二部分.* 设$\varphi \in C_c^\infty(B_1)$。检验函数$(1 - \xi_k) \varphi$给出
$$ \int (1 - \xi_k) \, A \nabla u \cdot \nabla \varphi \, dx = \int \varphi \, A \nabla u \cdot \nabla \xi_k \, dx . $$
右边至多为$C \lVert \nabla u \rVert_{L^2(S)} \lVert \nabla \xi_k \rVert \to 0$，其中$S$是$\varphi$的支集。左边趋于$\int A \nabla u \cdot \nabla \varphi \, dx$。

*第三部分.* 取$a_0 = 1$、$a_1 = 100$以及@prop:edg-sharp-exponent的矩阵。函数$r^{-1/10} \cos \theta$对$r > 0$满足方程，因为$a_1 (-\alpha)^2 = a_0$再次成立。对$\Delta$，平面上的孤立奇点的大小为$\log r$，或至少为$\frac1r$，两者之间没有别的可能。系数粗糙的矩阵还可能给出像$r^{-1/10}$这样的幂。
:::

::: solution exr:edg-half-space
*第一部分.* 在$H$中取$w = u$，在其他地方取$w = 0$。对$k > 0$和$\zeta \in C_c^\infty(B_r)$，函数$\zeta^2 (u - k)_+$在$H \cap B_r$中有紧支集，因为$u$连续，且在$\partial H$上$u = 0$。因此它是检验函数，@lem:edg-caccioppoli的证明给出@eq:edg-levels，其中$N = 0$。对$k = 0$，令$k \to 0$。这也表明，对每个$\rho < r$，$w_+ \in H^1(B_\rho)$。若$M(r) > 0$，则$\frac{w}{M(r)}$在$B_r$中至多为$1$，在$B_{r/2}$的一半中至多为$0$。用@lem:edg-oscillation和$\theta = \frac12$可得结论。

*第二部分.* 若$M(1) = 0$，则由@thm:edg-harnack在$H$中得$u = 0$。否则令$(1 - \eta)^{-1} = 4^\gamma$。当$4^j \le r < 4^{j+1}$时，得到$M(r) \ge M(4^j) \ge 4^{j\gamma} M(1) \ge 4^{-\gamma} M(1) \, r^\gamma$。所以，在$\partial H$上$0$的正解不可能有界。

*第三部分.* 函数$r^\alpha \sin \theta$对应@prop:edg-sharp-exponent的矩阵，其中$a_0 = \alpha^2$和$a_1 = 1$。
:::

::: solution exr:edg-degiorgi
*第一部分.* 设$v = u - \eta w$，$S = \{ \eta > 0, \, u > k \}$。在$S$之外有$\nabla v = \nabla u$，且能量有限。所以$a_0 \int_S |\nabla u|^2 \le a_1 \int_S |\nabla v|^2$。在$S$中有$\nabla u = \nabla w$和$\nabla v = (1 - \eta) \nabla w - w \nabla \eta$。因此
$$ a_0 \int_S |\nabla w|^2 \, dx \le 2 a_1 \int_S (1 - \eta)^2 |\nabla w|^2 \, dx + 2 a_1 \int_S w^2 |\nabla \eta|^2 \, dx . $$
右边第一个积分是$0$在$B_\rho$上的积分。选取$\eta$，使$|\nabla \eta| \le \frac{C}{r - \rho}$。

*第二部分.* 设$\Phi(\rho) = \int_{B_\rho} |\nabla w|^2$，$W = \int_{B_r} w^2$。我们来填洞。取$\vartheta = \frac{C}{C + 1} < 1$，得$\Phi(\rho') \le \vartheta \, \Phi(r') + \frac{C W}{(r' - \rho')^2}$对所有$\rho \le \rho' < r' \le r$成立。令$\vartheta < \tau^2 < 1$，$\rho_0 = \rho$，$\rho_{i+1} = \rho_i + (1 - \tau) \tau^i (r - \rho)$。这些半径趋于$r$。我们依次对每对$\rho_i$，$\rho_{i+1}$使用该不等式：
$$ \Phi(\rho) \le \vartheta^m \Phi(r) + \frac{C W}{(1 - \tau)^2 (r - \rho)^2} \sum_{i=0}^{m-1} \Big( \frac{\vartheta}{\tau^2} \Big)^i . $$
当$m \to \infty$时，这就是$\int_{B_\rho} |\nabla w|^2 \le \frac{C}{(r - \rho)^2} \int_{B_r} w^2$。

*第三部分.* 函数$-u$对$g(x, -p)$有同样的性质。所以第2部分的不等式对$u$和$-u$在所有高度都成立。@thm:edg-bounded和@lem:edg-oscillation的证明只在如下情形用到@eq:edg-levels：$\eta$在某个球上为$1$，在更大的球外为$0$。对这些函数，取两球之间的一个球，由第2部分即可得到。所以@thm:edg-holder的证明在$N_R = 0$时对$u$也成立。

*第四部分.* 他对所有满足第2部分不等式的函数证明了该定理，对$u$和$-u$都成立，且对所有高度成立。方程的解是他的应用。@lem:edg-isoperimetric的不等式也在其中：他用两个集合的大小从下方估计两个高度之间$|\nabla u|$的积分。
:::

::: solution exr:edg-nash
*第一部分.* 有$|\hat v| \le \lVert v \rVert_{L^1}$，由@thm:plch-plancherel得$\int |2 \pi \xi|^2 |\hat v|^2 \, d\xi = \lVert \nabla v \rVert^2$。所以
$$ \lVert v \rVert^2 \le \omega_n \rho^n \lVert v \rVert_{L^1}^2 + \frac{1}{4 \pi^2 \rho^2} \lVert \nabla v \rVert^2 . $$
选$\rho^{n+2} = \lVert \nabla v \rVert^2 / \lVert v \rVert_{L^1}^2$，则$\lVert v \rVert^2 \le C \, \lVert \nabla v \rVert^{2n/(n+2)} \lVert v \rVert_{L^1}^{4/(n+2)}$。它的$\frac{n+2}{n}$次幂就是所证结论。

*第二部分.* 质量$m = \int u \, dx$不依赖于$t$。对$E = \lVert u(\cdot, t) \rVert^2$，得$E' = -2 \int A \nabla u \cdot \nabla u \le -2 a_0 \lVert \nabla u \rVert^2 \le -c \, m^{-4/n} E^{1 + 2/n}$。所以$(E^{-2/n})' \ge \frac{2c}{n} m^{-4/n}$，且$E \le C m^2 t^{-n/2}$。

*第三部分.* 对变号的数据，分别对正部和负部用第2部分。由对称性
$$ \Big| \int (S_t g) \, h \, dx \Big| = \Big| \int g \, (S_t h) \, dx \Big| \le \lVert g \rVert \, \lVert S_t h \rVert \le C t^{-n/4} \lVert g \rVert \, \lVert h \rVert_{L^1} . $$
所以$\sup |S_t g| \le C t^{-n/4} \lVert g \rVert$。现在$S_t = S_{t/2} S_{t/2}$，两个界合起来给出幂$t^{-n/2}$。

*第四部分.* 他用$\sqrt t$的倍数来界定第一矩$\int |x| \, u \, dx$，为此用到熵$-\int u \log u \, dx$。对于下界，他把$e^{-|x|^2}$作为权重，缩放至$t = 1$后取$\log(u + \delta)$的平均。Moser 在@sec:edg-harnack中的桥也用到了对数。
:::

::: solution exr:edg-random
对于每种尺寸的$40$个图案，每个单元格包含$4 \times 4$个细胞，程序给出

| $m$ | $16$ | $32$ | $64$ |
| --- | --- | --- | --- |
| 平均数 | $1.959$ | $1.971$ | $1.969$ |
| 离散程度 | $0.099$ | $0.038$ | $0.019$ |

其他硬币会给出别的数字。在$40$种图案下，离散程度本身的误差约为$11$%。平均值几乎不依赖于$m$，而离散程度大致按$\frac1m$的规律减小。原因是：$\bar A_{11}$是对$m^2$粒砂求的平均，而彼此相距很远的砂粒几乎是相互独立的。这种平均值的方差数量级为$m^{-2}$，离散程度就是它的平方根。

极限是$\sqrt{1 \cdot 4} = 2$。证明与棋盘格相同。如果交换两种材料，就会用$4 / k$代替$k$；由于硬币是公平的，图案仍服从同样的规律。旋转$90$度也不会改变这一规律。所以极限是$\frac1c = \frac c4$时的$c I$。计算出的平均值略低于$2$，因为各面上的调和平均使网格在角落附近的导电性过差。@ex:edg-cell显示了棋盘格的同样误差。
:::

::: solution exr:edg-lean-sequence
证明是归纳法。步骤需要 $2 \cdot 2^k \cdot (2^{-k} y_0)^2 = 2 y_0 \cdot 2^{-k} y_0 \le \frac12 \cdot 2^{-k} y_0$。

```lean
import Mathlib

/-- Fast convergence: the case K = b = 2 and beta = 1. -/
theorem fast_convergence (y : ℕ → ℝ) (h0 : ∀ k, 0 ≤ y k)
    (h : ∀ k, y (k + 1) ≤ 2 * 2 ^ k * y k ^ 2) (hy : y 0 ≤ 1 / 4) (k : ℕ) :
    y k ≤ (1 / 2) ^ k * y 0 := by
  induction k with
  | zero => simp
  | succ k ih =>
    have h1 : y k ^ 2 ≤ ((1 / 2) ^ k * y 0) ^ 2 := pow_le_pow_left₀ (h0 k) ih 2
    have h2 : (2 : ℝ) ^ k * (1 / 2) ^ k = 1 := by
      rw [← mul_pow]; norm_num
    have h3 : 0 ≤ (1 / 2 : ℝ) ^ k * y 0 := by
      have := h0 0
      positivity
    calc y (k + 1) ≤ 2 * 2 ^ k * y k ^ 2 := h k
      _ ≤ 2 * 2 ^ k * ((1 / 2) ^ k * y 0) ^ 2 := by gcongr
      _ = 2 * (2 ^ k * (1 / 2) ^ k) * y 0 * ((1 / 2) ^ k * y 0) := by ring
      _ = 2 * y 0 * ((1 / 2) ^ k * y 0) := by rw [h2]; ring
      _ ≤ 1 / 2 * ((1 / 2) ^ k * y 0) := by
        apply mul_le_mul_of_nonneg_right _ h3
        linarith
      _ = (1 / 2) ^ (k + 1) * y 0 := by ring
```
:::
