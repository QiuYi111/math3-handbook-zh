---
title: 答案与解法
---

## 自测

::: answer chk:aps-opening
1. $\Sigma = \frac12 \cdot 4 e_1 e_1^{\mathsf T} = 2 e_1 e_1^{\mathsf T}$。均值为$e_1$，因此协方差矩阵为$e_1 e_1^{\mathsf T}$。
2. 至多为$k$，因为$\Sigma$的值域由$k$个值张成。
3. 依@ex:aps-two-measurements，第一个向量需要$\lvert \beta \rvert < \lvert \alpha \rvert$。同样地，第二个向量需要$\lvert \alpha \rvert < \lvert \beta \rvert$。
:::

::: answer chk:aps-covariance
1. 数$\log 9$来自网的$9^n$个点。常数$8$的一个因子$2$来自从网到球的过程。
2. 一个随机符号的$\psi_2$范数$1/\sqrt{\log 2}$，且$X$是各向同性的。因此，由@prop:rvd-product的证明可得$K = \frac{4}{\sqrt{3 \log 2}} \le 2.78$。
3. 用$X$代替$Z$。于是$\mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^2 (\sqrt{n/N} + n/N)$，不含因子$\lVert \Sigma \rVert$。因此，误差不是相对于$\Sigma$来衡量的。
:::

::: answer chk:aps-general
1. @thm:aps-covariance，因为$X$的$\psi_2$范数有不依赖于$n$的上界。其中没有对数。
2. 这里$XX^{\mathsf T} = vv^{\mathsf T} = \Sigma$，所以误差是$0$。这个界带有$K = 1$和$r = 1$，并且为正。
3. @cor:mci-expectation要求各项的均值为$0$。另外，$\mathbb{E} Y^2 = \mathbb{E} (XX^{\mathsf T})^2 - \Sigma^2$使用了$\mathbb{E} XX^{\mathsf T} = \Sigma$。
:::

::: answer chk:aps-components
1. 如果$v_N$是特征向量，那么$-v_N$也是。没有规则能选出其中一个。
2. 于是$\Sigma = I$且$\gamma = 0$。每个单位向量都是$\Sigma$的第一特征向量，因此$v_N$估计不了任何东西。
3. 这里$r \le k$。按其证明的第 1 步，@eq:aps-covariance在把$n$换成$k$后也成立。数$r$可以比$k$小得多，但它的界中是$K^4$而不是$K^2$。
:::

::: answer chk:aps-recovery
1. $D_x = \{ h : h \le 0 \}$。一次测量$b = \alpha x$（其中$\alpha \ne 0$）就够了，因为它的核是$\{0\}$。
2. @thm:gcp-escape是关于闭集的命题。如果核漏掉了较大的锥，它也漏掉了$D_x$。
3. 它说明$w(T)^2 \le \frac54 n$。球面上的每个子集都有$w(T)^2 \le n$，而$n$次测量无需任何程序就能确定$x$。
:::

::: answer chk:aps-isometry
1. 两个$s$-稀疏向量的差可以有$2s$个非零坐标，且$A$不得把它映到$0$。证明还把$h$在$J$中的情况与后面的块作了比较。
2. $A_J$的各行是各向同性的，因为一行中的两个元素协方差为$0$，而@prop:rvd-product要求坐标独立。
3. 不对。列数超过$m$个时，这些列线性相关，因此存在一个$2s$-稀疏的$x \ne 0$，满足$Ax = 0$。
:::

::: answer chk:aps-noise
1. 该界为$C w(T)/\sqrt m$。事实上$\ker A = \{0\}$几乎必然成立，且$\Delta_A(T) = 0$。
2. 当$m \le n/2$时，核中包含一个单位向量，所以$\Delta_A(T) = 2$。该界的数量级为$\sqrt{n/m}$。只有当$m$是$n$的一个固定部分时，这个数量级才正确。
3. 我们只知道$x \in T$。于是，$T$中落在$x + \ker A$内的所有点都符合数据，而项$w(T)/\sqrt m$限制了它们的距离。
:::

::: answer chk:aps-low-rank
1. $n$，$\sqrt n$和$1$。
2. 对于$D = \{ a e_1 : a \ge 0 \}$，有$\Pi_D g = (g_1)_+ e_1$，而平方的均值是$\frac12$。
3. 不对。当$n_1 = n_2 = r$时，该界为$3r^2$，而$r^2$次测量就能确定每个矩阵。
:::

::: answer chk:aps-computing
1. 第一步计算$x = 0$和$y = P(0) = 0$。它返回$0$，即正确答案。
2. $x = 0$，且$y = P(0) = \frac{3}{10} (3, 1) = (0.9, 0.3)$，这也是新的$z$。
3. 不对，如果它仅以小的$\lvert y - x \rvert$停止。由@eq:aps-stopping，此时$\lVert y \rVert_1$已接近最小值，而且实验中的向量并不是唯一范数这么小的点。
:::

## 习题

::: solution exr:aps-halves
迹是$2 - 2^{1-n}$，范数是$1$，所以$r = 2 - 2^{1-n} < 2$。对每个$n$，该界至多为$C K^4 \big( \sqrt{2/N} + 2/N \big)$。
:::

::: solution exr:aps-accuracy
误差缩小 10 倍，需要多 100 倍的点，即$N = 1{,}000{,}000$。
:::

::: solution exr:aps-corner
由@eq:aps-cone-l1，$D_x$是半平面$h_1 + h_2 \le 0$。一个$1 \times 2$矩阵的核包含一条过$0$的直线，而每条这样的直线在由过$0$的直线界定的某个半平面内都有非零点。因此，这样的矩阵都不能恢复$(1, 1)$。
:::

::: solution exr:aps-dependent
存在 $h \ne 0$、$Ah = 0$ 和至多 $2s$ 个非零坐标。写出 $h = p - q$，使其由 $s$-稀疏向量 $p$ 和 $q$ 构成，例如使得 $p$ 和 $-q$ 是 $h$ 的两个支持不相交的部分。然后写出 $Ap = Aq$ 和 $p \ne q$，使得无法区分 $p$ 和 $q$。若 $m < 2s$，则任意 $2s$ 列都是线性相关的。
:::

::: solution exr:aps-unknown-mean
1. 令$Y_i = X_i - \mu$，$\bar Y = \bar X - \mu$。则$\frac1N \sum_i (Y_i - \bar Y)(Y_i - \bar Y)^{\mathsf T} = \frac1N \sum_i Y_i Y_i^{\mathsf T} - \bar Y \bar Y^{\mathsf T}$，因为$\frac1N \sum_i Y_i = \bar Y$。
2. $\bar Y \bar Y^{\mathsf T}$的范数是$\lvert \bar Y \rvert^2$，均值为$\frac1N \mathbb{E} \lvert Y_1 \rvert^2 = \frac1N \operatorname{tr} \Sigma \le \frac nN \lVert \Sigma \rVert$。第一部分的第一个矩阵是$\Sigma_N$用于$X - \mu$。若$\Sigma \ne 0$，则$K \ge 1$，因此新项至多等于@eq:aps-covariance的第二项乘以$C = 1$。故$C + 1$足够。
3. $\mathbb{E} \bar Y \bar Y^{\mathsf T} = \frac1N \Sigma$，所以$\mathbb{E} \hat\Sigma = \frac{N-1}N \Sigma$。比例因子是$\frac1{N-1}$，条件为$N \ge 2$。
:::

::: solution exr:aps-kernel
*存在解。* 满足$Az = Ax$和$f(z) \le f(x)$的$z$所构成的集合包含$x$。它是闭集，因为$f$连续；它也是有界的，因为$f(z) \ge c \lvert z \rvert$，其中$c > 0$。因此，$f$在该集合上取得最小值，这也是它在$x + \ker A$上的最小值。

*唯一性。* 设$z \ne x$是另一个解，并令$h = z - x$。则$Ah = 0$且$f(x + h) \le f(x)$，所以$h \in \ker A \cap D_x$且$h \ne 0$。反过来，设$h \ne 0$属于$\ker A \cap D_x$。存在$\tau > 0$使$f(x + \tau h) \le f(x)$。点$x + \tau h$满足$Az = Ax$，且它不是$x$。所以$x$不是唯一的解。
:::

::: solution exr:aps-supports
由$\delta \le 1$得$m \ge s$。设$\tau = \sqrt{2s \log(en/s)} + u$。对于一组$J$的$s$列，@thm:gcp-gaussian-matrix说明矩阵$\frac1{\sqrt m} A_J$的奇异值介于$1 - \delta$与$1 + \delta$之间，概率不超过$2 e^{-\tau^2/2}$。其中$\tau^2 \ge 2s \log(en/s) + u^2$。至多有$(en/s)^s$组$J$，因此可应用并集界限。
$$ 2 \Big( \frac{en}s \Big)^s e^{-\tau^2/2} \le 2 e^{-u^2/2} . $$

当$n = 1{,}000$、$s = 30$时，括号内为$21.92 + u$，而$\delta = \frac16$需要$m \ge 36 \, (21.92 + u)^2$。当$u = 0$时这大于$17{,}000$，此时概率估计不起作用；当$u = 3$时这也大于$22{,}000$。
:::

::: solution exr:aps-few-samples
1. 由@cor:man-weyl，$\Sigma_N$的最小特征值至少为$\lambda_n - \lVert \Sigma_N - \Sigma \rVert > 0$。所以$\Sigma_N$的秩为$n$。它的秩至多为$N$，因此$N \ge n$。
2. 矩阵$S = \Sigma^{-1/2} \Sigma_N \Sigma^{-1/2}$的秩至多为$N < n$。所以存在单位向量$x$使$Sx = 0$，且$\lvert (S - I) x \rvert = 1$。
:::

::: solution exr:aps-components
对$S = \Sigma$、$T = \Sigma_N$和$k = 1$使用@thm:rmn-davis-kahan。$\lambda_1$与其他特征值的距离为$\lambda_1 - \lambda_2 = \gamma$，而@eq:rmn-davis-kahan的第二个界为@eq:aps-components。右边与$v_N$的选取无关。最大的左边是一个随机变量，依据是与@thm:aps-section的证明开头类似的子列论证。取均值，并使用@eq:aps-covariance。

例如，$S - \Sigma = \operatorname{diag}(-\gamma, \gamma)$的范数为$\gamma$。前两个特征向量是$\pm e_1$和$\pm e_2$，距离为$\sqrt2$。所以，大小与间隙相当的误差可以把第一个分量转过一个直角。
:::

::: solution exr:aps-width
1. 对于$u > 0$，$\lvert g_1 \rvert$的密度为$\frac2{\sqrt{2\pi}} e^{-u^2/2}$。令$u = \tau + v$，并使用$(\tau + v)^2 = \tau^2 + 2\tau v + v^2$。
2. 当$q = \tau^2/2 \ge 0$时，有$1 - \frac sn = 1 - e^{-q} \le \min(1, q) \le \sqrt q$。函数$a e^{-a}$在$a = 1$处取得最大值$\frac1e$；令$a = \tau v$。
3. 由$e^{-\tau^2/2} = \frac sn$以及第 1、2 部分，
$$ (n - s) \, \mathbb{E} ( \lvert g_1 \rvert - \tau )_+^2 \le s \cdot \frac{\tau}{\sqrt2} \cdot \frac2{\sqrt{2\pi}} \int_0^\infty v^2 e^{-\tau v - v^2/2} \, dv \le \frac s{e \sqrt\pi} \int_0^\infty v e^{-v^2/2} \, dv = \frac s{e \sqrt\pi} < \frac s4 . $$
也 $s(1 + \tau^2) = s + 2s \log(n/s)$。和小于@eq:aps-descent-width右边的值。
:::

::: solution exr:aps-lower
1. 向量$x = X_1/\lvert X_1 \rvert$与$X_2, \ldots, X_N$相互独立。所以
$$ \mathbb{E} L \ge \mathbb{E} \langle (\Sigma_N - I) x, x \rangle = \frac1N \mathbb{E} \lvert X_1 \rvert^2 + \frac1N \sum_{i=2}^N \mathbb{E} \langle X_i, x \rangle^2 - 1 = \frac{n + (N - 1)}N - 1 = \frac{n-1}N . $$
2. 令$z_j \in \mathbb{R}^N$为样本的第$j$个坐标所构成的向量。$z_j$是独立的标准高斯向量，而$\Sigma_N - I$的第一列的元素是对应于$j \ge 2$的$\frac1N \langle z_1, z_j \rangle$。对固定的$z_1$，这些元素是$\mathbb{R}^{n-1}$中标准高斯向量的坐标乘以$\frac1N \lvert z_1 \rvert$。因此$\mathbb{E} L \ge \frac1N a_N a_{n-1}$，且$a_k \ge \sqrt{2k/\pi}$，正如@thm:aps-section证明中那样。
3. 设 $W = \sum_i (X_i^2 - 1)$。各项的二阶矩为 $2$，四阶矩为 $60$。因此 $\mathbb{E} W^2 = 2N$ 和 $\mathbb{E} W^4 = 60N + 12N(N - 1) \le 60N^2$。霍尔德不等式给出 $\mathbb{E} W^2 \le (\mathbb{E} \lvert W \rvert)^{2/3} (\mathbb{E} W^4)^{1/3}$。故
$$ \mathbb{E} L = \frac1N \mathbb{E} \lvert W \rvert \ge \frac{(2N)^{3/2}}{N \sqrt{60} \, N} \ge \frac{0.36}{\sqrt N} . $$

*命题。* 当$n \ge 2$时，有$n - 1 \ge \frac n2$。两个界的平均给出$\mathbb{E} L \ge \frac{n}{4N} + 0.22 \sqrt{n/N}$。当$n = 1$时，有$\frac1N \le \frac1{\sqrt N}$，且第 3 部分给出$0.18$的结论。所以$c = 0.18$就够了。
:::

::: solution exr:aps-low-rank
1. 设 $Y = UV^{\mathsf T} + W$。对于 $p \in \mathbb{R}^{n_2}$，向量 $UV^{\mathsf T} p$ 和 $Wp = W(I - VV^{\mathsf T}) p$ 互相垂直。因此 $\lvert Yp \rvert^2 \le \lvert V^{\mathsf T} p \rvert^2 + \lvert (I - VV^{\mathsf T}) p \rvert^2 = \lvert p \rvert^2$，且 $\lVert Y \rVert \le 1$。由 $U^{\mathsf T} W = 0$ 得到 $\langle W, X \rangle = 0$ 和 $\langle Y, X \rangle = \sum_k \sigma_k = \lVert X \rVert_*$。若 $\lVert X + \tau H \rVert_* \le \lVert X \rVert_*$ 与 $\tau > 0$，则由 @eq:aps-nuclear
$$ \lVert X \rVert_* \ge \langle Y, X + \tau H \rangle = \lVert X \rVert_* + \tau \langle Y, H \rangle . $$
所以$\langle Y, H \rangle \le 0$，并且这对这类$H$的极限也成立。
2. 映射$G \mapsto G_\perp$是将矩阵空间$W$上的正交投影，该空间满足$U^{\mathsf T} W = 0$和$WV = 0$。此空间的维数为$(n_1 - r)(n_2 - r)$。标准高斯向量的两个正交部分相互独立，且$G_1$在维数为$n_1 n_2 - (n_1 - r)(n_2 - r) = r(n_1 + n_2 - r)$的空间中服从标准高斯分布。
3. 由第1部分的$\langle Z, H \rangle \le 0$对$H \in T$：若$\tau > 0$，则取$W = G_\perp/\tau$；若$\tau = 0$，则取$Z = 0$。所以$\langle G, H \rangle \le \langle G - Z, H \rangle \le \lVert G_1 - \tau UV^{\mathsf T} \rVert_F$。由于$G_1$的均值为$0$且与$\tau$独立，
$$ w(T)^2 \le \mathbb{E} \lVert G_1 \rVert_F^2 + \mathbb{E} \tau^2 \lVert UV^{\mathsf T} \rVert_F^2 = r (n_1 + n_2 - r) + r \, \mathbb{E} \tau^2 . $$
若$r = n_1$或$r = n_2$，则$\tau = 0$。否则$\tau$是一个$(n_1 - r) \times (n_2 - r)$高斯矩阵的范数，是$1$-Lipschitz 函数。由@thm:gcp-gaussian-matrix和@thm:lsi-poincare
$$ \mathbb{E} \tau^2 \le \big( \sqrt{n_1 - r} + \sqrt{n_2 - r} \big)^2 + 1 \le 2 (n_1 + n_2 - 2r) + 1 . $$
其和至多为$r \, (3(n_1 + n_2) - 5r + 1)$，而由$1 \le 2r$得到@eq:aps-low-rank。
:::

::: solution exr:aps-coupons
设$M$为满足$N_j = 0$的$j$的个数。由$\log(1 - \frac1n) \ge -\frac1{n-1}$和$N \le \frac12 n \log n$
$$ \mathbb{E} M = n \Big( 1 - \frac1n \Big)^N \ge n \exp\Big( - \frac{n \log n}{2(n-1)} \Big) = n^{\frac{n-2}{2(n-1)}} \ge 10^{4/9} > 2.78 , $$
由于指数和底数都随$n$增长。$M$的方差至多为其均值（@ex:rmn-coupon）。由切比雪夫不等式得$\mathbb{P}(M = 0) \le 1/\mathbb{E} M \le 0.36$。若$M \ge 1$，则误差至少为$1$。因此误差的均值至少为$0.64$。
:::

::: solution exr:aps-noise
设$a = a_m$和$w = w(T)$。若$\rho = 0$，则$w = 0$和$\eta = 0$，所以$T$只有一个点且$x = z$。设$\rho > 0$。若$V$为空，则$\lvert x - z \rvert < \rho$对所有$x, z \in T$成立。若$V$非空，则$w(V) \le 2w/\rho$如@thm:aps-section的证明所示。

函数$F(A) = \min_{v \in V} \lvert Av \rvert$在$\mathbb{R}^{mn}$上是$1$-Lipschitz 的，并且由@eq:gcp-escape-mean得$\mathbb{E} F(A) \ge a - 2w/\rho$。根据@thm:lsi-herbst，以至少$1 - e^{-a^2/8}$的概率，
$$ F(A) > \mathbb{E} F(A) - \frac a2 \ge \frac a2 - \frac{2w}\rho = \frac{a\rho - 4w}{2\rho} = \frac{2 \eta \sqrt m}\rho . $$
设$A$满足此条件，且$x$、$z$和$b$如推论所述，其中$h = x - z$成立。则$\lvert Ah \rvert \le 2\eta \sqrt m$成立。若$\lvert h \rvert \ge \rho$，则$\lvert Ah \rvert \ge \rho F(A) > 2\eta \sqrt m$，这为假。所以$\lvert h \rvert < \rho$。

由$a \ge \sqrt{2m/\pi}$得$\rho \le 4 \sqrt{\frac\pi2} \, \big( \frac w{\sqrt m} + \eta \big)$，其中因子小于$5.02$，且$a^2/8 \ge \frac m{4\pi} \ge \frac m{13}$。
:::

::: solution exr:aps-one-bit
设 $\gamma_i = \langle A_i, x \rangle$。这些是独立的 $N(0, 1)$ 变量，且 $A_i'$ 与所有 $\gamma_i$ 无关。

1. $b_i A_i = \lvert \gamma_i \rvert x + b_i A_i'$ 几乎必然成立。均值是 $\sqrt{2/\pi} \, x + \mathbb{E} b_i \, \mathbb{E} A_i' = \sqrt{2/\pi} \, x$。
2. $0 \le \langle z, \hat x - x \rangle = \langle z - x, \hat x - x \rangle + \langle x, \hat x - x \rangle$几乎必然成立。最后一项是$-\frac12 \lvert \hat x - x \rvert^2$，因为两点都是单位向量。
3. 对于$\gamma_i$的固定值，$b_i$为固定符号，向量$b_i A_i'$是$x^\perp$中的独立标准高斯向量。它们的和除以$\sqrt m$也是如此。
4. 设$g'$为第3部分的向量，$\xi = \sqrt{\frac\pi2} \frac1m \sum_i \lvert \gamma_i \rvert - 1$。则$z - x = \xi x + \sqrt{\frac\pi{2m}} \, g'$。$\xi$的方差为$\frac\pi{2m} (1 - \frac2\pi)$，因此$\mathbb{E} \lvert \xi \rvert \le \sqrt{(\frac\pi2 - 1)/m}$。此外，$\lvert \langle x, \hat x - x \rangle \rvert = \frac12 \lvert \hat x - x \rvert^2 \le \lvert \hat x - x \rvert \le \Delta(T) \le \sqrt{2\pi} \, w(T)$。$\sup_{p \in T} \langle g', p - x \rangle = \sup_{p \in T} \langle g', p \rangle$的均值为$T$在$x^\perp$上的投影的宽度，该宽度至多为$w(T)$（@prop:gcp-width）。由第2部分可知，均值至多为
$$ 2 \Big( \sqrt{\tfrac\pi2 - 1} \cdot \sqrt{2\pi} + \sqrt{\tfrac\pi2} \Big) \frac{w(T)}{\sqrt m} \le \frac{6.3 \, w(T)}{\sqrt m} . $$
:::

::: solution exr:aps-four-moments
1. 当$\lvert u \rvert \le R$时$u^2 - \psi(u)$为$0$，否则至多为$u^2 \le u^4/R^2$。所以$\mathbb{E} \psi(\langle X, x \rangle) \ge 1 - L/R^2$。$\psi$的斜率至多为$2R$。
2. 设$X_i'$为复制项。由詹森不等式得$\mathbb{E} D \le \frac1N \mathbb{E} \sup_x \sum_i ( \psi(\langle X_i', x \rangle) - \psi(\langle X_i, x \rangle) )$。各项相互独立且对称，因此可赋予它们独立的随机符号$\varepsilon_i$。上确界分解为两个具有相同期望的部分，且得$\mathbb{E} D \le \frac2N \mathbb{E} \sup_x \sum_i \varepsilon_i \psi(\langle X_i, x \rangle)$。现在$g_i$的分布如同$\varepsilon_i \lvert g_i' \rvert$加上一个独立的$N(0, 1)$变量$g_i'$，且满足$\mathbb{E} \lvert g_i' \rvert = \sqrt{2/\pi}$。对$g_i'$应用詹森不等式，得到因子$\sqrt{\pi/2}$。
3. 修正样本。对于两个单位向量$x$和$y$，过程的平方距离为$\sum_i ( \psi(\langle X_i, x \rangle) - \psi(\langle X_i, y \rangle) )^2 \le 4R^2 \sum_i \langle X_i, x - y \rangle^2$。右边属于过程$2R \sum_i g_i \langle X_i, x \rangle$，其上确界为$2R \, \lvert \sum_i g_i X_i \rvert$。由@thm:gcp-sudakov-fernique和$\mathbb{E} \lvert \sum_i g_i X_i \rvert^2 = Nn$
$$ \mathbb{E} D \le \frac2N \sqrt{\frac\pi2} \cdot 2R \sqrt{Nn} = 4R \sqrt{\frac{\pi n}{2N}} . $$
由于$u^2 \ge \psi(u)$，$\lambda_{\min}(\Sigma_N) \ge 1 - \frac L{R^2} - D$。对于$R = 2\sqrt L$，均值至少为$\frac34 - 8 \sqrt{\frac{\pi L n}{2N}}$。当$N \ge 512 \pi L n$时这至少为$\frac12$，且$512 \pi < 1{,}609$。
:::

::: solution exr:aps-table
该程序包的测试有如下计数，每对$(s, m)$使用一个新的随机种子，且最多$1{,}000$步。

| $m$ | $10$ | $20$ | $30$ | $40$ | $50$ | $60$ | $70$ | $80$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $s = 5$ | $0$ | $2$ | $16$ | $20$ | $20$ | $20$ | $20$ | $20$ |
| $s = 10$ | $0$ | $0$ | $0$ | $11$ | $19$ | $20$ | $20$ | $20$ |
| $s = 20$ | $0$ | $0$ | $0$ | $0$ | $0$ | $3$ | $16$ | $20$ |

对于$m = 90$到$120$的所有情况，计数都是$20$。第一个至少有$10$次成功的$m$依次为$30$、$40$和$70$，第一个有$20$次成功的$m$依次为$40$、$60$和$80$。该公式给出$43.1$、$72.4$和$117.1$。在这些运行中，所有向量都在少于公式所给测量次数的条件下被找到。这一改变接近于@eq:aps-width-tau中的最佳界$24.6$、$40.8$和$65.8$。
:::

::: solution exr:aps-lean-unique
使用关于$h = z - x$的假设。其像为$Az - Ax = 0$，且`simpa`把$x_i + (z_i - x_i)$变成$z_i$。

```lean
example {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (x : Fin n → ℝ)
    (hx : ∀ h : Fin n → ℝ, A.mulVec h = 0 → h ≠ 0 →
      ∑ i, |x i| < ∑ i, |x i + h i|)
    (z : Fin n → ℝ) (hz : A.mulVec z = A.mulVec x) (hne : z ≠ x) :
    ∑ i, |x i| < ∑ i, |z i| := by
  have h := hx (z - x) (by rw [Matrix.mulVec_sub, hz, sub_self])
    (sub_ne_zero.2 hne)
  simpa using h
```
:::
