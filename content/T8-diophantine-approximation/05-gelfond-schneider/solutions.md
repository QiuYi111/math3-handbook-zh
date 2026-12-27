---
title: 答案与解法
---

## 自我检测

::: answer chk:dgsc-opening
1. 数值为$e^{2\pi ik\sqrt2}$与$k \in \mathbb{Z}$。对于$k = 0$，其值为$1$。对于$k \neq 0$，它是由@prop:dgsc-logarithms得出的超越数。
2. 可以，因为$\sqrt3 \neq 0, 1$是代数数，且$1/\sqrt3$是代数无理数。但$8^{\log_23} = 27$。这里指数是超越数，所以定理不适用。
3. 是的，底数$i$是代数数，而不是$0$或$1$，且$\sqrt[3]{2}$是代数数且无理。该定理涉及所有数值。
:::

::: answer chk:dgsc-sizes
1. 共轭是 $\pm\sqrt2/6$，所以房子是 $\sqrt2/6 = 0.23570\ldots$。数 $m\sqrt2/6$是 $x^2 - m^2/18$的一个根。因此 $18$必须整除 $m^2$，最小的这样的 $m$是 $6$。
2. 这里$d = 2$中，分母是$1$，房子是$(1 + \sqrt2)^{10} = 6725.99985\ldots$，界限是$1/\operatorname{house}(x)$，而$x = (\sqrt2 - 1)^{10}$等于它。这个不等式在二次单位的较小共轭处取等号。
3. 积是 $1$，分母是 $1$。$\sqrt2$与$\sqrt2/2$的分母分别是 $1$和$2$。所以分母的乘积是 $2$。仅存在整除关系。
:::

::: answer chk:dgsc-siegel
1. 存在一个解，满足 $\lvert x\rvert_\infty \leq (3 \cdot 100)^{1/2} = 17.3\ldots$，因此其坐标的绝对值至多为 $17$。
2. 解是盒子两个点的差。在第一个盒子里，其坐标最多为$B$，在第二个盒子里，其坐标最多为$2B$。
3. 我们有$S = \begin{pmatrix} 1 & \sqrt2 \\ 1 & -\sqrt2 \end{pmatrix}$，而$S^{-1}$的行是$(\frac12, \frac12)$和$(\frac{1}{2\sqrt2}, -\frac{1}{2\sqrt2})$。绝对值的和是$1$和$\frac{1}{\sqrt2}$。所以$c_0 = 1$、$W = \sqrt2$和$c_K = 2\sqrt2$。
:::

::: answer chk:dgsc-real
1. 次数分别是 $2$、$1$ 和 $0$，因此 $D = 3 + 2 + 1 = 6$。至多有 $5$ 个实数零点（计重数）。
2. 在@lem:dgsc-nonzero中，零点的计数适用于具有实指数的实值函数$j\log\alpha$，以及实点$s + t\beta$。
3. 于是 $L = S^2$，且 $T_1S = S^2$。收益 $L/2$ 与代价 $eT_1R\lvert\log\alpha\rvert$ 具有相同的量级 $S^2$，而代价中的常数可以大于 $\frac12$。
:::

::: answer chk:dgsc-gelfond
1. $m = 6$, $q = 36$, $n = 108$。有$mn = 648$个方程和$q^2 = 1296$个未知数。
2. 系数必须属于一个数域，这样我们才能乘以分母并使用@cor:dgsc-siegel-number-field。数$\lambda$是超越数。
3. 指数$a + \frac b2$对于$(1, 3)$和$(2, 1)$相等，也对于$(2, 3)$和$(3, 1)$相等。值为$\frac52$和$\frac72$。
:::

::: answer chk:dgsc-proof
1. 在上界情形中，所有$m$点都必须是至少$r$阶的零点，以便函数$T$是整函数。
2. 因子 $r^{-mr/2}$ 来自距离 $mr/q$，该距离随 $r$ 增大。在固定的圆上，每个商都被一个常数所界，我们只能得到 $C^{-r}$。这并不能胜过 $r!$。
3. 下界具有指数$0$，上界具有$-\frac12$。对于$d = 1$，数$\beta$在$\mathbb{Q}$中，但这一点被假设所排除。
:::

::: answer chk:dgsc-consequences
1. $\log_49 = \log3/\log2$由唯一分解定理可知是无理数，因此是超越数。$\log_927 = \frac32$不是。
2. 取$\lambda = i\pi$和$\beta = -i\sqrt3$。然后$\beta\lambda = \pi\sqrt3$，且$\beta$是代数数而非有理数。
3. 这些角分别是$\frac\pi4$、$\frac\pi4$和$\frac\pi2$。所有商都是有理数。
:::

::: answer chk:dgsc-six
1. 数 $\pi$是无理数。取 $x = (1, \pi)$ 和 $y = (\log2, \log3, \log5)$。数 $2, 3, 5$是代数数，因此其余三个数中有一个不是。
2. 因为$t$是无理数，而$2^t$是整数，所以$3^t$和$5^t$中至少有一个是超越数。该定理并未说明是哪一个。
3. 六个数是 $2, 4, 8, 3, 9, 27$，且都是整数。$y_j$是$\log2$的倍数，因此它们在$\mathbb{Q}$上线性相关。
:::

## 练习题

::: solution exr:dgsc-i-to-i
$i$的对数是$\lambda = i\pi(\frac12 + 2k)$，带有$k \in \mathbb{Z}$。因此$i^i$的值是$e^{i\lambda} = e^{-\pi(\frac12 + 2k)}$，且这些值是实数。$k = 0$的值是$0.20787\ldots$。底数$i$是代数数，不是$0$或$1$，指数$i$是代数数且不是有理数。所以所有值都是超越数，依据@thm:dgsc-main。
:::

::: solution exr:dgsc-house-sum
$\sqrt2 + \sqrt3$的共轭是$\pm\sqrt2 \pm \sqrt3$，包含四种符号选择，因此这个房子是$\sqrt2 + \sqrt3$。第二个数是$1$，其房子是$1$。

对于不等式写出 $x = (x + y) + (-y)$。$-y$的共轭是$y$共轭的相反数，因此 $\operatorname{house}(-y) = \operatorname{house}(y)$。由 @lem:dgsc-sizes得 $\operatorname{house}(x) \leq \operatorname{house}(x + y) + \operatorname{house}(y)$。
:::

::: solution exr:dgsc-siegel-sharp
数$A$和$A - 1$互素。由$Ax_1 = (A-1)x_2$可知$A$整除$x_2$。若$x_2 = 0$，则$x_1 = 0$。因此对于$x \neq 0$，有$\lvert x_2\rvert \geq A$。解$(A - 1, A)$具有$\lvert x\rvert_\infty = A$。带有$N = 2$和$M = 1$的引理给出上界$2A$。因此对于这些方程，其结果最多相差因子$2$。
:::

::: solution exr:dgsc-tower
对于正底数和实数指数，有 $(u^v)^w = u^{vw}$。因此该数为 $\sqrt2^{\,2} = 2$。不存在矛盾。底数 $\sqrt2^{\sqrt2}$是超越数，所以定理的假设不成立。计算表明，超越数的无理代数指数的幂可以是代数数。
:::

::: solution exr:dgsc-log-elementary
若$\log3/\log2 = p/q$为正整数，则$3^q = 2^p$。左边是奇数，右边是偶数。

设$\log a/\log b = p/q$与$p, q \geq 1$互素。则$a^q = b^p$。对每个素数$\ell$，令$u$和$v$分别为$\ell$在$a$和$b$中的指数。我们有$qu = pv$，所以$p$整除$u$，且$q$整除$v$，并且$u/p = v/q$。因此$a = g^p$与$b = g^q$是同一个整数$g \geq 2$的幂。反之，这样的数会得到$p/q$。所以商是有理数当且仅当$a$与$b$是同一个整数的幂。在所有其他情况下，它由@cor:dgsc-quotient可知是超越数。
:::

::: solution exr:dgsc-two-logarithms
假设 $\beta_1\lambda_1 + \beta_2\lambda_2 = 0$，其中代数数 $\beta_1, \beta_2$ 不全为零。两个 $\lambda_i$ 都非零，因为它们线性无关。因此两个 $\beta_i$ 都非零，并且 $\lambda_1/\lambda_2 = -\beta_2/\beta_1$ 是代数数。由 @cor:dgsc-quotient，它是有理数。于是 $\lambda_1$ 与 $\lambda_2$ 在 $\mathbb{Q}$ 上线性相关，矛盾。

反向证明设$\lambda \neq 0$中$e^\lambda$为代数数，且$\beta$为代数但无理数。假设$e^{\beta\lambda}$为代数数。则对数$\lambda_1 = \beta\lambda$与$\lambda_2 = \lambda$在$\mathbb{Q}$上的线性无关性成立，因为$\beta \notin \mathbb{Q}$。但$\lambda_1 - \beta\lambda_2 = 0$是一个具有代数系数的关系式。这与前述结论矛盾。因此，包含对数@prop:dgsc-logarithms的形式成立，且这等价于该定理。
:::

::: solution exr:dgsc-integer-triangle
设 $\theta = \pi p/q$ 和 $\zeta = e^{i\theta}$。则 $\zeta^{2q} = 1$，所以 $\zeta$ 和 $\zeta^{-1}$ 是代数整数，且 $2\cos\theta = \zeta + \zeta^{-1}$ 也是代数整数。由余弦定理可知它是有理数。因此它是有理整数（@prop:nfld-fractions）。由于 $0 < \theta < \pi$，我们有 $-2 < 2\cos\theta < 2$。所以 $\cos\theta$ 是 $\frac12$、$0$ 或 $-\frac12$，角度为 $60$、$90$ 或 $120$ 度。三种情况均出现：在边长为 $1, 1, 1$、则 $3, 4, 5$ 和 $3, 5, 7$ 的三角形中，对应角为 $9 + 25 - 49 = -15 = 2 \cdot 3 \cdot 5 \cdot (-\frac12)$。
:::

::: solution exr:dgsc-three-terms
这个函数有三个常数多项式，所以$D = 3$在@lem:dgsc-real-zeros中。实数零点最多有两个（含重数）。在$x = 0$处的值是$1 - 2 + 1 = 0$，在$x = 1$处的值是$3 - 4 + 1 = 0$。因此，零点是$0$和$1$，且均为单零点。

对于$x + 1 - 2^x$，多项式是$x + 1$和$-1$。所以$D = 2 + 1 = 3$，至多有两个零点。再次$0$和$1$是零点。
:::

::: solution exr:dgsc-siegel-minkowski
重新编号未知数，使得$D$属于最后$M$列。置入$c = \lvert D\rvert^{1/(N-M)} \geq 1$。考虑$N$个线性形式$x_1, \dots, x_{N-M}$和$\sum_ja_{ij}x_j$，针对$1 \leq i \leq M$。矩阵具有块形式$\begin{pmatrix} I & 0 \\ * & B \end{pmatrix}$，其中包含$\det B = D$，因此其行列式为$D$。边界值$c, \dots, c, 1, \dots, 1$的乘积为$c^{N-M} = \lvert D\rvert$。由@prop:geon-linear-forms可知存在$x \in \mathbb{Z}^N$、$x \neq 0$，满足$\lvert x_j\rvert \leq c$对$j \leq N - M$成立，且对所有$i$满足$\lvert\sum_ja_{ij}x_j\rvert < 1$。最后的数值是整数，因此它们为零。故$x$是一个解。

还需估计最后几个$M$的坐标。克拉默法则给出每个坐标的值为$\sum_{j \leq N-M}e_jx_j$，其中$e_j$在符号上最多是两个余子式之商，分母为$D$。余子式$D$的绝对值最大，因此$\lvert e_j\rvert \leq 1$。所以这些坐标绝对值至多为$(N - M)c$。

由行列式公式$\lvert D\rvert \leq M!A^M$。因此该上界中$A$的指数$M/(N - M)$与@lem:dgsc-siegel相同。
:::

::: solution exr:dgsc-gaussian
用整数$u_j, v_j$和$a_{ij} = r_{ij} + is_{ij}$写出$x_j = u_j + iv_j$。方程号$i$等价于两个方程。
$$ \sum_j(r_{ij}u_j - s_{ij}v_j) = 0, \qquad \sum_j(s_{ij}u_j + r_{ij}v_j) = 0 . $$
这些是$2M$个方程、$2N$个未知数的方程组。系数的绝对值最多为$A$。@lem:dgsc-siegel给出一个非零解，其具有$\lvert u_j\rvert, \lvert v_j\rvert \leq (2NA)^{2M/(2N-2M)}$。因此$\lvert x_j\rvert = \sqrt{u_j^2 + v_j^2} \leq \sqrt2(2NA)^{M/(N-M)}$。
:::

::: solution exr:dgsc-ramanujan
取$\lambda = i\pi$和$\beta = -i\sqrt{163}$。然后取$e^\lambda = -1$和$\beta\lambda = \pi\sqrt{163}$。数$\beta$是代数数且不是有理数。由@prop:dgsc-logarithms可知，数$e^{\pi\sqrt{163}}$是超越数。

它到整数$262537412640768744$的距离约为$7.5 \cdot 10^{-13}$。如果计算有已证明的误差界，这说明该数不是整数。但它不排除分母很大的分数或更高次的代数数。这类数是稠密的，因此有限位数字无法排除它们。（小距离的原因在于复乘法理论，这需要本卷之外的方法。）
:::

::: solution exr:dgsc-beta-rational
在@prop:dgsc-real-case中，第一个错误的步骤出现在开头。对于$S \geq 3$，点$s + \frac t2$并不互不相同，例如$0 + \frac22 = 1 + \frac02$。因此行列式的两列相等，$\Delta = 0$，利奥维尔不等式不适用。对于$S = 2$，四个点仍然互不相同，但证明需要较大的$S$。

在@thm:dgsc-main的证明中，函数$R$是存在的。但指数$a + \frac b2$不互不相同，所以@lem:dgsc-first-order不成立。例如，取$\eta_{13} = 1$和$\eta_{21} = -1$，其余所有系数为$0$，便得到$R = 0$。于是不存在$r$阶，也不存在数$\rho \neq 0$。
:::

::: solution exr:dgsc-rational-power
取$u = \sqrt2$和$v = 2\log_23$，则$u^v = 2^{\log_23} = 3$。数$\sqrt2$是无理数，而$\log_23 = \log3/\log2$根据@exr:dgsc-log-elementary也是无理数。所以$v$是无理数。

如果$u$和$v$都是代数数，那么$u \neq 0, 1$成立，且$v$是无理数。因此$u^v$由@thm:dgsc-main可知是超越数。故$u$和$v$不能都是代数数。
:::

::: solution exr:dgsc-integer-power
由$2^t > 0$可知，解为$t = \log_2N$，其中$N \geq 1$是整数。若$t = p/q$写成最简形式，且$q \geq 1$，则$N^q = 2^p$。所以$N = 2^j$是 2 的幂，且$jq = p$，于是$t = j$是整数。若$N$不是 2 的幂，则$t$是无理数。它是两个对数之商，因此根据@cor:dgsc-quotient，它是超越数。没有$t$既是有理数又是无理数。
:::

::: hint exr:dgsc-derivatives
第1部分中，将$f(z) = \sum_na_nz^n$行写成$\sum_na_nz^nv_n$的形式，其中向量$v_n$与行无关。
:::

::: solution exr:dgsc-derivatives
(1) 设 $f_\nu(z) = \sum_na_{\nu n}z^n$。则
$$ z^kf_\nu^{(k)}(z\xi_\mu) = \sum_{n \geq k}a_{\nu n}\,n(n-1)\cdots(n-k+1)\,\xi_\mu^{n-k}z^n . $$
所以第$\nu$行是$\sum_na_{\nu n}z^nv_n$。向量$v_n$的分量为$n(n-1)\cdots(n-k+1)\xi_\mu^{n-k}$（当$k > n$时为零），且它与$\nu$无关。由对行的线性性，$\Psi$中$z^m$的系数是若干个数$a_{1n_1} \cdots a_{Ln_L}\det(v_{n_1}, \dots, v_{n_L})$之和，其中$n_1 + \dots + n_L = m$。若两个$n_\nu$相等，则行列式为零。否则$m \geq L(L-1)/2$。又$\Psi(1) = \Delta$，所以像前面一样，@cor:cif-maximum-boundary是$\Delta$的界。

(2) 若$\Delta = 0$，则存在系数不全为零的组合$F = \sum c_{ij}x^i\alpha^{jx}$，使得对所有$\mu$和所有$k < K$，都有$F^{(k)}(\xi_\mu) = 0$。因此$F$按重数计至少有$nK = L$个实零点。由@lem:dgsc-real-zeros可知，它至多有$T_0T_1 - 1 = L - 1$个。

(3) 当$T_0 = 1$时，函数是$\alpha^{jx}$，其$k$阶导数为$j^k(\log\alpha)^k\alpha^{jx}$。因子$(\log\alpha)^k$在整列中都相同，所以可以把它提出。若$\alpha^\beta$是代数数，则其余部分$j^k\alpha^{jx}$在$x = s + t\beta$处也是代数数。对于$T_0 \geq 2$和$k \geq 1$，$i = 1$的项是$j^k(\log\alpha)^kx\alpha^{jx} + kj^{k-1}(\log\alpha)^{k-1}\alpha^{jx}$。当$j \geq 1$时，它含有$\log\alpha$的两个不同幂次。除以$(\log\alpha)^k$后，剩下超越数$1/\log\alpha$。所以只有$T_0 = 1$成立。当$T_0 = 1$时，要像格尔丰德的函数那样使用两个指数。
:::

::: hint exr:dgsc-six-proof
取$q = 4n^3$和$N = 2n^2$，并设$F$在满足$1 \leq k_1, k_2, k_3 \leq N$的点处为零。设$M$是使$F$在所有满足$1 \leq k_i \leq M$的点处为零的最大整数。考察一个非零值，满足$\max k_i = M + 1$。在半径为$8YM$的圆上，当$Y = \lvert y_1\rvert + \lvert y_2\rvert + \lvert y_3\rvert$时，最大模原理给出因子$2^{-M^3}$。
:::

::: solution exr:dgsc-six-proof
假设六个数$e^{x_iy_j}$属于次数为$d$的数域$K \subset \mathbb{C}$。字母$C_1, C_2, \dots$是至少为$1$的常数，只依赖于$x_i$、$y_j$和$K$。对于$k = (k_1, k_2, k_3)$，令$z_k = k_1y_1 + k_2y_2 + k_3y_3$。当整数向量$k$不同时，这些点互不相同。

*辅助函数。* 对于$n \geq 1$，令$q = 4n^3$和$N = 2n^2$。则$q^2 = 16n^6 = 2N^3$。我们要找$p_{ab} \in \mathcal{O}_K$、$0 \leq a, b < q$，不全为零，使得$F(z) = \sum p_{ab}e^{(ax_1 + bx_2)z}$在所有满足$1 \leq k_i \leq N$的$z_k$处为零。我们有
$$ F(z_k) = \sum_{a,b}p_{ab}\prod_{j=1}^3(e^{x_1y_j})^{ak_j}(e^{x_2y_j})^{bk_j} . $$
这是$N^3$个方程，$2N^3$个未知数。若$c \geq 1$是六个数的一个公分母，则$c^{6qN}$使系数成为代数整数，且它们的 house 至多为$C_1^{qN}$。由@cor:dgsc-siegel-number-field取指数$1$，存在一个解，满足$\operatorname{house}(p_{ab}) \leq C_2^{qN}$。

*函数并非处处为零。* 这些数$ax_1 + bx_2$互不相同，因为$x_1$和$x_2$线性无关。若$F = 0$，则在$0$处的所有导数都为零，而@lem:dgsc-first-order的论证表明所有$p_{ab}$都为零。

*第一个非零值。* 固定$n$。我们断言：存在$k$，满足$k_i \geq 1$，使得$F(z_k) \neq 0$。假设不然。令$w \in \mathbb{C}$，并令$M$是一个整数，满足$YM \geq \lvert w\rvert$，其中$Y = \sum\lvert y_j\rvert$。函数$F(z)\prod_k\frac{w - z_k}{z - z_k}$，乘积取遍$1 \leq k_i \leq M$，是整函数，它在$w$处的值为$F(w)$。在$\lvert z\rvert = 5YM$上，这$M^3$个商的绝对值都不超过$\frac{2YM}{4YM} = \frac12$。（若$w$是某个$z_k$，则无论如何$F(w) = 0$。）因此$\lvert F(w)\rvert \leq 2^{-M^3}\max_{\lvert z\rvert = 5YM}\lvert F(z)\rvert \leq 2^{-M^3}B^M$，其中$B$只依赖于$F$，与$M$无关。当$M \to \infty$时，对每个$w$都有$F(w) = 0$，矛盾。

所以存在最大的$M \geq N$，使得对所有满足$1 \leq k_i \leq M$的$k$，都有$F(z_k) = 0$。存在$k'$，满足$\max k_i' = M + 1$，所有$k_i' \geq 1$都满足，且$\xi = F(z_{k'}) \neq 0$。

*小。* 我们有$\lvert z_{k'}\rvert \leq Y(M+1) \leq 2YM$。在圆$\lvert z\rvert = 8YM$上，商$\frac{z_{k'} - z_k}{z - z_k}$都不超过$\frac{3YM}{7YM} < \frac12$。所以
$$ \lvert\xi\rvert \leq 2^{-M^3}\max_{\lvert z\rvert = 8YM}\lvert F(z)\rvert \leq 2^{-M^3} \cdot q^2C_2^{qN}e^{8YMq(\lvert x_1\rvert + \lvert x_2\rvert)} \leq 2^{-M^3}C_3^{qM} . $$

*大。* 数$c^{6q(M+1)}\xi$是代数整数，并且$\operatorname{house}(\xi) \leq q^2C_2^{qN}C_4^{q(M+1)} \leq C_5^{qM}$。由@lem:dgsc-liouville可知，$\lvert\xi\rvert \geq C_6^{-qM}$。

*矛盾。* 我们得到$2^{M^3} \leq (C_3C_6)^{qM}$。由于$q^2 = 2N^3 \leq 2M^3$，有$qM \leq \sqrt2M^{5/2}$。所以$M^{1/2} \leq \sqrt2\log(C_3C_6)/\log2$。但$M \geq N = 2n^2$，而$n$是任意的。当$n$很大时，这就得出矛盾。
:::

::: hint exr:dgsc-lower-bound
设$\theta = \log2/\log3$。比较数$(s + t\theta)^i3^{js}2^{jt}$和数$(s + t\beta)^i3^{js}2^{jt}$的行列式。第一个是函数$x^i3^{jx}$的插值行列式，第二个在$\mathbb{Q}(\beta)$中。对于点的选取，要证明：没有非零多项式$\sum c_{ij}X^iY^j$在大盒子$(s + t\beta, 3^s2^t)$的所有点处都为零。
:::

::: solution exr:dgsc-lower-bound
设$\theta = \log2/\log3$，$\varepsilon = \lvert\beta - \theta\rvert$，$h = \log H > 1$。若$\varepsilon \geq 1$，则无需证明。所以设$\varepsilon < 1$，于是$\lvert\beta\rvert < 2$。字母$C_1, C_2, \dots$是至少为$1$的常数，只依赖于$d$。设$\kappa \geq 2$是一个整数，其数值在最后作为$d$的函数来选定，并设
$$ g = \lceil h\rceil, \quad T_0 = \kappa^3g, \quad T_1 = \kappa g, \quad L = T_0T_1 = \kappa^4g^2, \quad S_1 = \kappa g, \quad S_2 = \kappa^2g, \quad S = 2\kappa^2g . $$

*第一步：一个非零的行列式。* 对于$0 \leq s, t < S$，考虑由$L$个数$(s + t\beta)^i3^{js}2^{jt}$组成的列，其中$0 \leq i < T_0$且$0 \leq j < T_1$。我们断言，这些列张成维数为$L$的空间。若不是这样，则存在多项式$P(X, Y) = \sum_jP_j(X)Y^j \neq 0$，满足$\deg P_j < T_0$和$j < T_1$，它在所有点$(s + t\beta, 3^s2^t)$处都为零。

设$J$是满足$P_j \neq 0$的$j$的集合。满足$0 \leq s, t < S_1$的数$3^s2^t$互不相同，共有$S_1^2 \geq T_1 \geq \lvert J\rvert$个。选取$\lvert J\rvert$对数$(s_\nu, t_\nu)$，并令$x_\nu = s_\nu + t_\nu\beta$和$y_\nu = 3^{s_\nu}2^{t_\nu}$。考虑多项式
$$ A(X) = \det\bigl(P_j(X + x_\nu)y_\nu^j\bigr)_{\nu,\,j \in J} . $$
它的次数至多为$\lvert J\rvert(T_0 - 1) < L$。最高次项的系数是$P_j$的首项系数之积再乘以$\det(y_\nu^j)$。这个行列式不为零。若它为零，则存在系数不全为零的函数$\sum_{j \in J}c_je^{jx}$，它在$\lvert J\rvert$个不同的实数$\log y_\nu$处为零，这与@lem:dgsc-real-zeros矛盾。所以$A \neq 0$。

现在取$s', t'$，满足$0 \leq s', t' < S_2$。我们有$s_\nu + s' < S$和$t_\nu + t' < S$。因此，对$x' = s' + t'\beta$和$y' = 3^{s'}2^{t'}$，对所有$\nu$都有$\sum_{j \in J}P_j(x' + x_\nu)y_\nu^jy'^j = 0$。数$y'^j$不为零，所以矩阵的各列线性相关，从而$A(x') = 0$。因为$\beta$是无理数，这$S_2^2 = L$个数$x'$互不相同。所以$A$的零点个数比它的次数多，矛盾。

因此，有$L$对数$(s, t)$，使得数$(s + t\beta)^i3^{js}2^{jt}$的行列式$\Delta_\beta$不为零。设$\Delta_\theta$是把$\beta$换成$\theta$后，对相同的数对所得的行列式。

*第二步：$\Delta_\beta$不算太小。* 设$a \leq H$为极小多项式的首项系数。则$a\beta$是代数整数，所以$a^{LT_0}\Delta_\beta$也是代数整数。该多项式任一根的绝对值至多为$1 + H$。因此，$s + t\beta$的每个共轭的绝对值至多为$S(2 + H) \leq 2SH$，且$\operatorname{house}(\Delta_\beta) \leq L^L(2SH)^{T_0L}6^{T_1SL}$。结合$E_1 = T_0(h + \log S) + T_1S + \log L$，由@lem:dgsc-liouville可得
$$ \log\lvert\Delta_\beta\rvert \geq -C_1LE_1 . $$

*第三步：$\Delta_\theta$很小。* 我们有$3^\theta = 2$，所以$3^{js}2^{jt} = 3^{j(s + t\theta)}$。因此，$\Delta_\theta$是函数$x^i3^{jx}$在点$s + t\theta$处的插值行列式，这些点的绝对值至多为$2S$。结合$E = e$和$R = 2S$，由@lem:dgsc-small可得
$$ \log\lvert\Delta_\theta\rvert \leq -\frac{L(L-1)}{2} + C_2LE_1 . $$

*第四步：作差。* 我们有$\lvert s + t\beta\rvert \leq 3S$和$\lvert s + t\theta\rvert \leq 3S$。因此，同一位置上的两个项之差至多为$\varepsilon ST_0(3S)^{T_0-1}6^{T_1S} \leq \varepsilon T_0(3S)^{T_0}6^{T_1S}$。对两个$L$项乘积之差，我们逐个改变因子。这样的乘积共有$L!$个，所以
$$ \lvert\Delta_\beta - \Delta_\theta\rvert \leq \varepsilon \cdot L! \cdot L \cdot T_0\bigl((3S)^{T_0}6^{T_1S}\bigr)^L \leq \varepsilon e^{C_3LE_1} . $$

*第五步：选取$\kappa$。* 我们有$h \leq g$、$T_0h/L \leq 1/\kappa$和$T_1S/L = 2/\kappa$。此外，当$\kappa$足够大时，$T_0\log S/L = \log(2\kappa^2g)/(\kappa g)$和$\log L/L$都很小，且对$g \geq 1$一致成立。因此，存在合适的$\kappa$，它只依赖于$d$，使得$(C_1 + C_2 + C_3)E_1 \leq L/16$且$L \geq 16$。于是
$$ \lvert\Delta_\beta\rvert \geq e^{-L^2/16}, \qquad \lvert\Delta_\theta\rvert \leq e^{-L^2/2 + L/2 + L^2/16} \leq e^{-L^2/4} \leq \tfrac12e^{-L^2/16} . $$
所以$\varepsilon e^{L^2/16} \geq \lvert\Delta_\beta - \Delta_\theta\rvert \geq \frac12e^{-L^2/16}$，且$\varepsilon \geq \frac12e^{-L^2/8} \geq e^{-L^2}$。这里$L^2 = \kappa^8g^4 \leq \kappa^8(2h)^4$。所以$\varepsilon \geq \exp(-16\kappa^8(\log H)^4)$。

所有常数均可计算，因此该界是有效的。更优的界$H^{-C}$中，指数$1$替代了$4$。这是贝克关于代数系数的定理的一个情形[@baker1975b, 第3章]。第6章给出了整数系数情形的该定理。
:::

::: solution exr:dgsc-lean
我们把该方程写成一个单行矩阵，并使用 Mathlib 中$m = 1$的引理。

```lean
import Mathlib.NumberTheory.SiegelsLemma

open Matrix
open scoped Matrix.Norms.Elementwise

example {n : ℕ} (hn : 2 ≤ n) (a : Fin n → ℤ) :
    ∃ x : Fin n → ℤ, x ≠ 0 ∧ ∑ j, a j * x j = 0 ∧
      ‖x‖ ≤ (n * max 1 ‖a‖) ^ ((1 : ℝ) / (n - 1)) := by
  have hA : ‖replicateRow (Fin 1) a‖ = ‖a‖ := norm_replicateRow a
  obtain ⟨x, hx, h0, hb⟩ :=
    Int.Matrix.exists_ne_zero_int_vec_norm_le (replicateRow (Fin 1) a)
      (by rw [Fintype.card_fin, Fintype.card_fin]; omega) (by rw [Fintype.card_fin]; omega)
  refine ⟨x, hx, congrFun h0 0, ?_⟩
  rw [hA, Fintype.card_fin, Fintype.card_fin, Nat.cast_one] at hb
  exact hb
```

第`hA`行说明：单行矩阵的范数等于该行的范数。Mathlib 的引理要求方程个数少于未知数个数，且至少有一个方程，而`omega`证明了这两点。
:::
