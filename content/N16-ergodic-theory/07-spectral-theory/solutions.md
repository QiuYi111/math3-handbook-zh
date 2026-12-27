---
title: 答案与解法
---

## 自我检测

::: answer chk:kpm-opening
1. 我们有 $s_{k+n}s_k = (-1)^n$，所以 $\gamma(n) = (-1)^n$。该测度是位于 $\frac12$ 的点质量。
2. $8, \dots, 15$ 这些数在进制 $2$ 下有 $1, 2, 2, 3, 2, 3, 3, 4$ 个 1。各项是 $-1, 1, 1, -1, 1, -1, -1, 1$。
3. 1. 取长度相等的项块，其长度为$1, 2, 3, \dots$，符号交替。具有$s_{k+1} \ne s_k$的项所占位置的份额趋于$0$，因此$\gamma(1) = 1$。
:::

::: answer chk:kpm-koopman
1. 因为 $\frac34 = -\frac14$ 在 $\mathbb{T}$中。映射 $\varphi(x) = -x$ 是一个同构。
2. 不对。两者都有特征值 $1, i, -1, -i$。对于圆，特征值 $1$ 的特征函数包含所有 $e_{4k}$，因此该空间是无限维的。在四个点上，其维数为 $1$。
3. 第一个是，由于$W U_S W^{-1}$在$U_S$为单位算子时也是单位算子。对于标准空间，$T$在模零集意义下可逆，当且仅当$U_T$是单位算子（@prop:mps-koopman），因此在这些空间中，第二个性质也是一种谱性质。一般情况下并非如此：@prop:mps-koopman之后的例子中有一个常值映射，其具有$U_T = 1$。
:::

::: answer chk:kpm-herglotz
1. 质点 $\delta_0$。
2. 对每一个度量 $\lvert \hat\sigma(n) \rvert \le \int 1 \, d\sigma = \hat\sigma(0)$。
3. 由于$U^nf = e_{2^n} + e_{2^{n+1}}$，系数对$n = 0$为$2$，对$n = \pm 1$为$1$，对其余部分为$0$。因此$\sigma_f$的密度为$2 + 2 \cos 2\pi x = \lvert 1 + e_1(x) \rvert^2$。
:::

::: answer chk:kpm-cyclic
1. 取 $f = (1, 1)$。则 $f$ 和 $Uf = (1, -1)$ 张成 $\mathbb{C}^2$。我们有 $\langle U^nf, f \rangle = 1 + (-1)^n$，所以 $\sigma_f = \delta_0 + \delta_{1/2}$。
2. 不，$Z(f)$是经过$f$的直线。在定理中，$\sigma_{f_1}$和$\sigma_{f_2}$的空集为$\delta_0$，其余向量是$0$。
3. 在密集序列$d_1, d_2, \dots$中，对于最大类型向量以及证明其和填满$H$。
:::

::: answer chk:kpm-dictionary
1. 它是一个质量为 $1$ 的质点。根据 @thm:kpm-wiener，原子质量的平方之和为 $1$。这些质量之和最多为 $\hat\sigma(0) = 1$。若 $p_j \le 1$ 和 $\sum p_j \le 1 = \sum p_j^2$，则一个 $p_j$ 等于 $1$，其余的为 $0$。
2. $P_0f$是$f$在$\frac j4$的四个平移下的平均值，且在处处等于$\frac14$。因此$\sigma_f(\{0\}) = \frac1{16} = \big( \int f \, dm \big)^2$。
3. 第2题显示了这一点。该方程对$f$成立，但绕$\frac14$的旋转不是遍历的。
:::

::: answer chk:kpm-discrete
1. $T^{-1}$的特征函数是$T$的特征函数，对应的特征值互为倒数。因此$T^{-1}$具有离散谱。由于$\Lambda$是一个群，两者具有相同的特征值。$T^{-1}$在零测集上定义，因为$T$同构于一个旋转。
2. 特征值是$q$次单位根。一个同态由其在$e^{2\pi i/q}$处的取值决定，而该取值是一个$q$次单位根。因此$G_\Lambda$是阶为$q$的循环群，且$a$是生成元。
3. 对于可分空间$L^2(\mu)$，对于分离点的集合$B_n$，以及在@lem:mps-inverse中。
:::

::: answer chk:kpm-kronecker
1. 一个点系统：猫映射是弱混的，因此$\mathcal{K}$的测度仅包含测度为$0$或$1$的集合。
2. 旋转。对于在环面上的函数$g$，若其积分$0$，则测度$f(x, y) = e_k(x)g(y)$的系数为$e^{2\pi i nk\alpha} \hat\sigma_g(n)$。它$\sigma_g$，经$k\alpha$平移后，无原子。因此，特征函数仅是$x$的函数。
3. 每个函数都是对应特征值$1$的特征函数。所以$H_d = L^2(\mu)$和$\mathcal{K} = \mathcal{B}$。
:::

::: answer chk:kpm-lebesgue
1. 我们可以取 $\sigma_{f_n} = m$ 代表所有 $n$。由于类@queffelec2010的唯一性，每一种选择都给出与 $m$ 具有相同零测集的测度。
2. 是的，函数$f_j$和$Uf_j$共同充当了$f_j$在$U^2$中的角色。
3. 最大公因数对于$k$、$Bk$和$B^{-1}k$是相同的。因此，该集合是若干轨道的并集。命题@thm:kpm-lebesgue的证明利用了这一点。
:::

::: answer chk:kpm-morse
1. $\gamma(18) = \gamma(9) = \frac16$ 和 $\gamma(19) = -\frac12 \big( \gamma(9) + \gamma(10) \big) = -\frac1{12}$。
2. $I_4(x) = 4 \sin^2(\pi x) \sin^2(2\pi x)$，所以 $I_4(\frac12) = 0$ 和 $I_4(\frac13) = \frac94$。
3. 这个和有$N$项，模为$1$，所以$I_N(x) \le \frac{N^2}{N}$。它恰好是$N$当且仅当所有项$s_ke^{-2\pi i kx}$相等。对于$N \ge 2$和$s_k = \pm 1$，这意味着$x = 0$的常数序列，或$x = \frac12$的交错符号。
:::

## 解法

::: solution exr:kpm-three-points
函数$U^nf$是$-n$的指示函数。所以$\langle U^nf, f \rangle$等于$\frac13$当$3$整除$n$，否则等于$0$。该测度是
$$ \sigma_f = \tfrac19 \big( \delta_0 + \delta_{1/3} + \delta_{2/3} \big) , $$
因为$1 + e^{2\pi i n/3} + e^{4\pi i n/3}$在这些情况下是$3$或$0$。
:::

::: solution exr:kpm-mass
质量是$\hat\sigma_f(0) = \langle f, f \rangle = \lVert f \rVert^2$。一个测量是$0$精确的，当且仅当它的质量是$0$，这意味着$f = 0$在$L^2(\mu)$中。
:::

::: solution exr:kpm-half
它们是$e^{2\pi i n/2} = (-1)^n$，并且满足$\frac12(1 + (-1)^n)$，该式对偶数$n$为$1$，对奇数$n$为$0$。
:::

::: solution exr:kpm-geometric
数字的和是有限的，因此密度是 $\sum_n 2^{-\lvert n \rvert} e^{-2\pi i nx}$。如同 @eq:kpm-markov-density 中所示，它等于
$$ \frac{1 - \frac14}{1 - \cos 2\pi x + \frac14} = \frac{3}{5 - 4\cos 2\pi x} . $$
最小值是 $\frac13$ 在 $x = \frac12$，最大值是 $3$ 在 $x = 0$。
:::

::: solution exr:kpm-two-functions
我们展开$\langle U^n(f \pm g), f \pm g \rangle = \langle U^nf, f \rangle + \langle U^ng, g \rangle \pm \big( \langle U^nf, g \rangle + \langle U^ng, f \rangle \big)$。两式相加可得所有系数的第一个结论，由@thm:kpm-herglotz可得测度部分的结论。若$Z(f) \perp Z(g)$成立，则最后一个括号为$0$，从而得到第二个结论。

设$T$为猫映射，$f = e_k$与$k \ne 0$及$g = Uf$。则$f \perp g$和$\sigma_f = \sigma_g = m$。由@exr:kpm-shifted可知，$\sigma_{f+g}$的密度为$\lvert 1 + e_1 \rvert^2 = 2 + 2\cos 2\pi x$，且这并非$2m$。
:::

::: solution exr:kpm-shifted
对于$n \ge 0$我们有$\langle U^nUf, Uf \rangle = \langle UU^nf, Uf \rangle = \langle U^nf, f \rangle$。所以系数相等。令$a(n) = \hat\sigma_f(n)$。由于$\langle U^jf, U^kf \rangle = a(j - k)$，
$$ \langle U^n(f + Uf), f + Uf \rangle = 2a(n) + a(n + 1) + a(n - 1) = \int e_n \big( 2 + e_1 + \overline{e_1} \big) \, d\sigma_f . $$
密度是$2 + 2\cos 2\pi x = \lvert 1 + e_1(x) \rvert^2$。
:::

::: solution exr:kpm-two-atoms
我们有 $\lvert \hat\sigma(n) \rvert^2 = \lvert pe^{2\pi i na} + qe^{2\pi i nb} \rvert^2 = p^2 + q^2 + 2pq \cos 2\pi n(a - b)$。设 $z = e^{2\pi i(a - b)} \ne 1$。余弦的平均值是 $\frac1N \sum_{n<N} z^n = \frac{1 - z^N}{N(1 - z)}$ 的实部。由于 $\lvert 1 - z \rvert = 2 \lvert \sin \pi(a - b) \rvert$，$\lvert \hat\sigma(n) \rvert^2$ 的平均值与 $p^2 + q^2$ 相差至多
$$ \frac{2pq}{N \lvert \sin \pi(a - b) \rvert} . $$
:::

::: solution exr:kpm-two-rotations
若$\beta = \alpha$，则这个同态是同构；若$\beta = -\alpha$，则映射$x \mapsto -x$是同构。现设这两个旋转在零测集意义下同构。由@prop:kpm-spectral-properties，它们有相同的特征值，故$\{ n\alpha \bmod 1 \} = \{ n\beta \bmod 1 \}$，其中$n \in \mathbb{Z}$。于是存在整数$k$和$l$，满足$\beta = k\alpha$和$\alpha = l\beta$（模$1$）。那么$(kl - 1)\alpha$是整数。由于$\alpha$是无理数，故$kl = 1$，于是$k = 1$或$k = -1$。
:::

::: solution exr:kpm-morse-limit
由@eq:kpm-morse-rules知，对每个$k$都有$\gamma(2^k) = \gamma(1) = -\frac13$。同理，$\gamma(5 \cdot 2^k) = \gamma(5) = -\frac12 \big( \gamma(2) + \gamma(3) \big) = 0$。
:::

::: solution exr:kpm-riemann-lebesgue
1. 设$\rho$为密度，$\varepsilon > 0$。连续函数在$L^1(\mathbb{T})$中稠密（@thm:rmk-cc-dense），三角多项式在$C(\mathbb{T})$中一致稠密（@cor:sw-trigonometric）。因此存在三角多项式$p$，满足$\int \lvert \rho - p \rvert \, dm \le \varepsilon$。当$\lvert n \rvert$很大时，$e_np$的积分为$0$，所以$\lvert \hat\sigma(n) \rvert \le \int \lvert \rho - p \rvert \, dm \le \varepsilon$。
2. 设$h \in L^2_0(\mu)$。则$\sigma_h \ll \sigma_f \ll m$，因为$f$是最大型的。由@thm:radn-radon-nikodym知$\sigma_h$有密度，且由第1部分知它的系数趋于$0$。由@prop:kpm-dictionary的第4部分知$T$是混合的。
:::

::: solution exr:kpm-multiplicative
设系统为$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$。

*集合。* 函数$u = W1$对所有有界$g$满足$u \cdot Wg = Wg$。函数$Wg$就是所有有界函数，所以$u = 1$。对$C \in \mathcal{C}$，函数$h = W1_C$满足$h^2 = h$，所以存在集合$\Phi(C) \in \mathcal{B}$，使$h = 1_{\Phi(C)}$成立。又有$\mu(\Phi(C)) = \langle W1_C, W1 \rangle = \nu(C)$。乘积的计算给出：在零测集意义下，$\Phi(C \cap C') = \Phi(C) \cap \Phi(C')$。

*点的映射。* 设$C_1, C_2, \dots$是分离$Y$中各点的博雷尔集。设$\kappa(y) = (1_{C_i}(y))_i$和$\psi(x) = (1_{\Phi(C_i)}(x))_i$，取值于$\{0, 1\}^{\mathbb{N}}$。由第一步，测度$\kappa_*\nu$和$\psi_*\mu$在$F$有限的集合$\{ z : z_i = 1 \text{ for } i \in F \}$上一致。这些集合构成一个π系，它生成博雷尔集，故$\kappa_*\nu = \psi_*\mu$。映射$\kappa$是一一的。由@lem:mps-inverse，存在博雷尔集$Y_1$，使它的测度为$1$，$\kappa(Y_1)$是博雷尔集，且$\kappa^{-1}$在其上可测。令$\varphi = \kappa^{-1} \circ \psi$为所述的值，其中$\psi^{-1}(\kappa(Y_1))$的测度为$1$。则$\varphi_*\mu = \nu$，且对每个$i$，$1_{C_i} \circ \varphi = W1_{C_i}$几乎处处成立。

*对所有$g \in L^2(\nu)$有$Wg = g \circ \varphi$。* 这对$1_{C_i}$的乘积成立，因此对$C_i$的有限交集的指示函数也成立。这些集合构成一个π系。满足该等式的集合的指示函数构成一个λ系，这由线性性和极限可得。因此等式对由$C_i$生成的σ代数中的所有集合成立（@thm:salg-pi-lambda）。在$Y_1$上，这个σ代数包含所有博雷尔集，因为$\kappa^{-1}$可测。故等式对所有指示函数成立，再由线性性和连续性，对所有$g$成立。

*映射可交换。* 对每个$i$，$1_{C_i} \circ \varphi \circ T = U_TW1_{C_i} = WU_S1_{C_i} = 1_{C_i} \circ S \circ \varphi$几乎处处成立。由于$C_i$能分离点，$\varphi \circ T = S \circ \varphi$几乎处处成立。

*一一对应。* 对$W^{-1}$作同样的构造，得到$\varphi'$，满足$W^{-1}f = f \circ \varphi'$。于是对每个$f \in L^2(\mu)$，$f = WW^{-1}f = f \circ \varphi' \circ \varphi$几乎处处成立。对分离$X$中各点的集合取指示函数，便得：对几乎每个$x$，$\varphi'(\varphi(x)) = x$。

*收尾。* 设$X_0$为所有这样的$x$组成的集合：对一切$n \ge 0$，等式$\varphi(T^{n+1}x) = S\varphi(T^nx)$和$\varphi'(\varphi(T^nx)) = T^nx$都成立。它有博雷尔子集$X_0'$，其测度为$1$，且在该子集上$\varphi$是一一的。按@lem:mps-inverse选取$X_1 \subseteq X_0'$，并令$X_2 = \bigcap_{n \ge 0} T^{-n}X_1$。如同@thm:kpm-halmos-von-neumann的证明中那样，$\varphi : X_2 \to \varphi(X_2)$在零测集意义下是同构。
:::

::: solution exr:kpm-odometer
对$k \ge 0$和$0 \le j < 2^k$，设$u_{j,k}(x) = e^{2\pi i j r_k(x)/2^k}$，其中$r_k(x) = x_0 + 2x_1 + \dots + 2^{k-1}x_{k-1}$。由于$r_k(\tau(x)) \equiv r_k(x) + 1$模$2^k$成立，我们有$u_{j,k} \circ \tau = e^{2\pi i j/2^k}u_{j,k}$。故阶为$2^k$的每个单位根都是特征值。对固定的$k$，这$2^k$个函数的特征值互不相同，所以它们线性无关。它们张成所有只依赖前$k$位数字的函数构成的空间，该空间的维数为$2^k$。这些空间合起来在$L^2(m)$中稠密，所以$\tau$具有离散谱。若特征函数的特征值是别的值，它就与所有$u_{j,k}$正交，所以不存在这样的特征函数。
:::

::: solution exr:kpm-factor
设$\varphi : X \to Y$是从$T$到$S$的因子映射，且$T$具有离散谱。映射$Vg = g \circ \varphi$是$L^2(\nu)$到$L^2(\mu)$的闭子空间$M$上的等距映射，且$U_TV = VU_S$。设$f = Vg$。由@thm:bkh-von-neumann，$P_af$是$\frac1N \sum_{n<N} e^{-2\pi i na}U_T^nf$的极限，而这些均值都在$M$中。所以$P_af \in M$，且$P_af = Vg_a$，其中$U_Sg_a = e^{2\pi i a}g_a$。

由于$T$具有离散谱，$f$是$P_af$之和，对可数多个满足$P_af \ne 0$的$a$求和。我们把$V^{-1}$作用上去，看到$g$是$g_a$之和。所以$S$的特征函数张成一个稠密子空间。这里并没有用到$T$的遍历性。
:::

::: solution exr:kpm-splitting
我们用@prop:kpm-dictionary中的$\sigma_f(\{a\}) = \lVert P_af \rVert^2$。

*1 给出 2。设 $f \in H_c$。则 $P_af \in H_d$，因此 $\lVert P_af \rVert^2 = \langle P_af, f \rangle = 0$ 对每个 $a$ 成立。

2 得到 1。设 $h$ 是属于特征值 $e^{2\pi i a}$ 的特征函数。则 $\langle f, h \rangle = \langle P_af, h \rangle = 0$，因为 $P_af = 0$。所以 $f$ 与 $H_d$ 正交。

*由3得2。* 取$g = f$，得到$\hat\sigma_f(n) \to 0$在密度意义下成立。这些数有界，故由@lem:wmx-density-one，$\lvert \hat\sigma_f(n) \rvert^2$的均值趋于$0$。由@thm:kpm-wiener知没有原子。

*由2得3。* 设$M$为满足$\frac1N \sum_{n<N} \lvert \langle U^nf, g \rangle \rvert \to 0$的所有$g$组成的集合。由@lem:wmx-density-one，这等价于在密度意义下收敛到$0$。$M$是线性子空间，而且是闭的，因为$\lvert \langle U^nf, g - g' \rangle \rvert \le \lVert f \rVert \lVert g - g' \rVert$。由@thm:kpm-wiener和引理，$f \in M$。对$k \ge 0$和$n \ge k$，有$\langle U^nf, U^kf \rangle = \langle U^{n-k}f, f \rangle$，所以$U^kf \in M$。若$g$与所有满足$n \ge 0$的$U^nf$正交，则$g \in M$也成立。所以$M$包含$U^kf$的张成闭包，也包含它的正交补，因此$M = L^2(\mu)$。
:::

::: solution exr:kpm-wiener-wintner
1. 我们写出$1 + a_j\cos 2\pi n_jx = 1 + \frac{a_j}2(e_{n_j} + e_{-n_j})$并相乘。密度是各项$\prod_{j \le J} (\frac{a_j}2)^{\lvert \varepsilon_j \rvert} \, e_n$之和，是对所有$\varepsilon \in \{-1, 0, 1\}^J$求和，其中$n = \sum \varepsilon_j3^j$。不同的$\varepsilon$给出不同的$n$：设$j$是二者首次不同的位置。则这两个和模$3^{j+1}$不同。所以当$n = \sum_{j \le J} \varepsilon_j3^j$时$\hat\sigma_J(n) = \prod_j (\frac{a_j}2)^{\lvert \varepsilon_j \rvert}$成立，而对其余的$n$，它为$0$。特别地，总质量为$1$。对固定的$n$，系数从某个$J$起不再变化。这些极限构成一个正定序列，故由@thm:kpm-herglotz，它们是某个测度$\sigma$的系数。如同@prop:kpm-periodogram中那样，测度$\sigma_J$弱收敛到$\sigma$。
2. 若$\hat\sigma(n) \ne 0$，且$J$是满足$\varepsilon_J \ne 0$的最后一个位置，则$\lvert \hat\sigma(n) \rvert \le \frac{\lvert a_J \rvert}2$且$\lvert n \rvert \le 3^{J+1}$。当$\lvert n \rvert \to \infty$时，有$J \to \infty$，故$\hat\sigma(n) \to 0$。由@thm:kpm-wiener知$\sigma$没有原子。
3. 设$u_j(x) = \cos 2\pi n_jx$。对$j \ne k$，第1部分给出$\int u_j \, d\sigma = \frac{a_j}2$和$\int u_ju_k \, d\sigma = \frac{a_ja_k}4$。所以函数$v_j = u_j - \frac{a_j}2$在$L^2(\sigma)$中两两正交，每个范数至多为$1$。$u_j$在$L^2(m)$中两两正交，每个范数至多为$1$。

   不妨设$a_1 \ne 0$：否则把所有求和改为从第一个满足$a_j \ne 0$的$j$开始。设$A_j = a_1^2 + \dots + a_j^2$和$c_j = \frac{a_j}{A_j}$。则$\sum c_j^2 < \infty$，因为对$j \ge 2$有$c_j^2 \le \frac1{A_{j-1}} - \frac1{A_j}$。但$\sum c_ja_j = \infty$：对每个$i$，满足$i < j \le J$的项$\frac{a_j^2}{A_j}$之和至少为$\frac{A_J - A_i}{A_J}$，而这个和趋于$1$。

   所以$\sum c_ju_j$在$L^2(m)$中收敛，$\sum c_jv_j$在$L^2(\sigma)$中收敛。存在$J_1 < J_2 < \cdots$，使得第一个级数的部分和（到$J_i$为止）对$m$几乎处处收敛，第二个级数的部分和对$\sigma$几乎处处收敛。设$B$为第一组部分和收敛的点集，则$m(\mathbb{T} \setminus B) = 0$。两组部分和之差为$\frac12 \sum_{j \le J_i} c_ja_j \to \infty$。所以第二组在$B$中每一点都不收敛，故$\sigma(B) = 0$。因此$\sigma \perp m$。
4. 取 $a_j = j^{-1/2}$。设 $U$ 为 $L^2(\mathbb{T}, \sigma)$ 上乘以 $e_1$ 的乘法算子。我们有 $\langle U^n\varphi, \psi \rangle = \int e_n\varphi\overline{\psi} \, d\sigma$。对 $\varphi = e_j$ 和 $\psi = e_k$，它是 $\hat\sigma(n + j - k) \to 0$。这些函数张成一个稠密子空间，因此对所有 $\varphi$ 和 $\psi$，都有 $\langle U^n\varphi, \psi \rangle \to 0$。但 $\sigma_\varphi$ 关于 $\sigma$ 的密度是 $\lvert \varphi \rvert^2$，所以对每个 $\varphi$，它与 $m$ 都是奇异的。
:::

::: solution exr:kpm-every-group
设$G_\Lambda$为@sec:kpm-discrete中所述同态 $\Lambda \to \mathbb{S}^1$ 构成的群，设$a \in G_\Lambda$为包含映射。由@lem:uqe-closure，$\{ a^n : n \ge 1 \}$的闭包$G$是紧阿贝尔度量群，且包含$a$。由@thm:uqe-group-rotation，$G$的旋转$R_a$对$G$的哈尔测度是遍历的。

对$\lambda \in \Lambda$，设$\chi_\lambda(y) = y(\lambda)$为$G$上的函数。则$\chi_\lambda(ay) = a(\lambda)y(\lambda) = \lambda\chi_\lambda(y)$，所以$\lambda$是特征值。$\chi_\lambda$张成的空间包含$1$，对乘积和共轭封闭，并且能分离$G$中的点。由@thm:sw-complex，它在$C(G)$中稠密，从而在$L^2$中稠密。因此该系统具有离散谱。若特征函数的特征值不在$\Lambda$中，它就会与所有$\chi_\lambda$正交，所以$\Lambda$包含所有特征值。
:::

::: solution exr:kpm-rudin-shapiro
周期图的最大值是$2.00$，最大的 1% 的值占$2.0$% 的总和。因此曲线是平坦的。对于图埃-莫尔斯序列，这两个数值分别是$279$和$45$%（在`examples/N16/spectral`中为`RudinShapiro`和`ThueMorse`）。

*证明上界。* 设$z$为一个复数，满足$\lvert z \rvert = 1$和$P_m = \sum_{k<2^m} r_kz^k$。设$Q_m$是同一个和，其中具有$k \ge 2^{m-1}$的项符号相反，且$Q_0 = 1$。对于$j < 2^m$，数$2^m + j$中$11$出现的次数比$j$多，当且仅当$j \ge 2^{m-1}$。因此$\sum_{j<2^m} r_{2^m+j}z^j = Q_m$，且
$$ P_{m+1} = P_m + z^{2^m}Q_m , \qquad Q_{m+1} = P_m - z^{2^m}Q_m . $$
由平行四边形法则，$\lvert P_{m+1} \rvert^2 + \lvert Q_{m+1} \rvert^2 = 2 \lvert P_m \rvert^2 + 2 \lvert Q_m \rvert^2$。由于$\lvert P_0 \rvert^2 + \lvert Q_0 \rvert^2 = 2$，对每个$m$，该和式都等于$2^{m+1}$。因此对$N = 2^m$，$I_N = \frac{\lvert P_m \rvert^2}{2^m} \le 2$。

鲁丁于 1959 年证明了一个形如$c\sqrt N$的界，适用于所有长度为$N$的和 [@rudin1959]。
:::

::: solution exr:kpm-lean
Mathlib 中内积在第二个分量上是线性的。所以 $a(n)$ 是 `inner ℂ f ((U ^ n) f)`。

```lean
import Mathlib.Analysis.InnerProductSpace.Basic
import Mathlib.Analysis.InnerProductSpace.LinearMap

open scoped ComplexConjugate

variable {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H]

theorem correlation_shift (U : H ≃ₗᵢ[ℂ] H) (f : H) (i j : ℤ) :
    inner ℂ f ((U ^ (i - j)) f) = inner ℂ ((U ^ j) f) ((U ^ i) f) := by
  have h : (U ^ i) f = (U ^ j) ((U ^ (i - j)) f) := by
    have e : U ^ i = U ^ j * U ^ (i - j) := by
      rw [← zpow_add, add_sub_cancel]
    rw [e]
    rfl
  rw [h, LinearIsometryEquiv.inner_map_map]

theorem positive_definite (U : H ≃ₗᵢ[ℂ] H) (f : H) (s : Finset ℤ)
    (c : ℤ → ℂ) :
    ∑ i ∈ s, ∑ j ∈ s, c i * conj (c j) * inner ℂ f ((U ^ (i - j)) f)
      = (‖∑ i ∈ s, c i • (U ^ i) f‖ : ℂ) ^ 2 := by
  rw [← Complex.coe_algebraMap, ← inner_self_eq_norm_sq_to_K (𝕜 := ℂ),
    inner_sum]
  refine Finset.sum_congr rfl fun i _ => ?_
  rw [sum_inner]
  refine Finset.sum_congr rfl fun j _ => ?_
  rw [correlation_shift, inner_smul_left, inner_smul_right]
  ring
```

第一个定理将$U^j$从一个位置移到另一个位置。第二个定理展开$\sum_i c_i U^i f$范数的平方。该代码已使用 Lean 4.36.0 和 Mathlib 验证。
:::
