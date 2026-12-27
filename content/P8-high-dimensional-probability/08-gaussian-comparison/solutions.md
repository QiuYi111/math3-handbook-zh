---
title: 答案与解法
---

## 自测

::: answer chk:gcp-opening
1. $\max(X_1, X_2) = \frac12 (X_1 + X_2) + \frac12 \lvert X_1 - X_2 \rvert$，以及$X_1 - X_2 \sim N(0, a^2)$。所以均值是$\frac a2 \sqrt{2/\pi} = a/\sqrt{2\pi}$。
2. 第一个均值是$0$。第二个是$\mathbb{E} \lvert \langle g, t \rangle \rvert = \lvert t \rvert \sqrt{2/\pi}$。
:::

::: answer chk:gcp-interpolation
1. 取$f(x) = x^3$，得到$\mathbb{E} g^4 = 3 \, \mathbb{E} g^2$；取$f(x) = x$，得到$\mathbb{E} g^2 = 1$。因此$\mathbb{E} g^4 = 3$。
2. $\mathbb{E} f(X)$至少是$\mathbb{E} f(Y)$。函数$f$的二阶导数矩阵$H$是半正定的，$D = \Sigma^X - \Sigma^Y$也是半正定的。因此$\sum_{i,j} D_{ij} H_{ij} = \operatorname{tr}(D^{1/2} H D^{1/2}) \ge 0$，且$\phi' \ge 0$。
:::

::: answer chk:gcp-slepian
1. @thm:gcp-slepian的假设成立，因此概率至少为$\mathbb{P}(Y_i \le \tau \text{ for all } i) = \Phi(\tau)^n$。
2. 我们可以交换$X$和$Y$，因此@eq:gcp-slepian对所有$\tau_i$都取等号。两者的分布相同，这是必然的，因为协方差矩阵相等。
:::

::: answer chk:gcp-sudakov-fernique
1. 变量$\frac a{\sqrt2} g_i$的距离为$a$。因此$\mathbb{E} \max_i X_i \le \frac a{\sqrt2} \mathbb{E} \max_i g_i$。
2. 把$p_i$写成$\sum_j p_i p_j$。这样对角项$D_{ii} p_i$就变成成对的项，只剩下距离。
:::

::: answer chk:gcp-gordon
1. 表$-X$和表$-Y$满足同样的假设，且$\min_i \max_j (-X_{ij}) = - \max_i \min_j X_{ij}$。因此$\mathbb{E} \max_i \min_j X_{ij} \ge \mathbb{E} \max_i \min_j Y_{ij}$。
2. 设$X_{11} \sim N(0, \sigma^2)$，$Y_{11} \sim N(0, \eta^2)$。若$\sigma > \eta$，则@eq:gcp-gordon-law对每个$\tau > 0$都不成立。若$\sigma < \eta$，则它对每个$\tau < 0$都不成立。
:::

::: answer chk:gcp-matrices
1. 两个标准基。它们都在单位球面上，所以最大项的平均值至多为$\mathbb{E} \max_{j \le n} g_j + \mathbb{E} \max_{i \le m} h_i \le \sqrt{2 \log n} + \sqrt{2 \log m}$。$\sqrt{2 \log(mn)}$是$mn$个独立变量的界，比它更好。
2. 证明对两个球面都取最大值，从不取最小值。另外$s_1(G) = s_1(G^{\mathsf T})$，所以$m$和$n$的作用相同。
:::

::: answer chk:gcp-sudakov
1. 所有距离都是$\sqrt2$。因此半径为$1$的球只包含它的中心，且$N(T, d, 1) = \infty$。
2. 不对。球内有一个无穷正交归一序列，其距离为$\sqrt2$。由@prop:rmn-packing得$N(B, \varepsilon) = \infty$，其中$\varepsilon \le \frac1{\sqrt2}$。
:::

::: answer chk:gcp-width
1. 平移$y$会给每个变量加上同样的$\langle g, y \rangle$，其均值为$0$。绝对值使这一步无法进行。例如取$\{0\}$和$\{y\}$，得到$0$和$\lvert y \rvert \sqrt{2/\pi}$。
2. 我们需要$a_m - 5 \ge \sqrt{2 \log 100} = 3.035$。由于$a_{65} = 8.031$且$a_{66} = 8.093$，这对$m \ge 66$成立。
:::

::: answer chk:gcp-computing
1. $K \ge 2 \log(200) \cdot 10^4$，所以有$K = 105{,}967$个样本。
2. 平均值仍是$w(T)$，因为$\mathbb{E} \langle g, y \rangle = 0$。但此时误差条需要把$r$换成$\max_i \lvert t_i \rvert$。对远离$0$的点，公共项$\langle g, y \rangle$带来的误差量级为$\lvert y \rvert / \sqrt K$。
:::

## 习题

::: solution exr:gcp-segment
线段上的线性函数在端点取最大值。因此由上一题的解答，两个集合的宽度都是$\mathbb{E} \max(\langle g, x \rangle, \langle g, y \rangle) = \lvert x - y \rvert/\sqrt{2\pi}$。
:::

::: solution exr:gcp-opposite
两种情况下上确界都是$\lvert \langle g, x \rangle \rvert$，均值为$\lvert x \rvert \sqrt{2/\pi}$。这与距离为$2 \lvert x \rvert$时@exr:gcp-segment的结论一致。
:::

::: solution exr:gcp-two
当$a \ge b$时，右边等于$\frac12(a + b) + \frac12(a - b) = a$，且关于$a$和$b$对称。由于$g_1 - g_2 \sim N(0, 2)$，最大值的均值为$\frac12 \sqrt2 \sqrt{2/\pi} = 1/\sqrt\pi$。
:::

::: solution exr:gcp-sum
1. $\sup_{s, t} \langle g, s + t \rangle = \sup_s \langle g, s \rangle + \sup_t \langle g, t \rangle$，因为$s$和$t$相互独立。两个上确界都大于$-\infty$，且下方都有可积变量作界。所以均值可以相加，即使它们是无穷大。
2. 这个集合是从$-v_i$到$v_i$的各线段之和。由第1部分和@exr:gcp-opposite，宽度为$\sqrt{2/\pi} \sum_i \lvert v_i \rvert$。标准基给出立方体，其宽度为$n \sqrt{2/\pi}$。
:::

::: solution exr:gcp-parts
1. $f$与$f'$的乘积分别和$\varphi$、$x \varphi$的乘积都可积，且$f(x) \varphi(x) \to 0$对$x \to \pm\infty$成立，因为$f$和$f'$增长适度。因此$\int x f(x) \varphi(x) \, dx = - \int f(x) \varphi'(x) \, dx = \int f'(x) \varphi(x) \, dx$。
2. 固定$g$的所有坐标，只留下编号为$i$的那个坐标。第1部分对关于这个坐标的函数成立。再对其余坐标积分。所有积分绝对收敛，因为这些函数增长适度，所以由富比尼定理（@thm:fub-fubini）得到结论。
3. 设$A = \Sigma^{1/2}$，$h(z) = f(Az)$。由于$\lvert Az \rvert \le \lVert A \rVert \lvert z \rvert$，函数$h$及其导数$\partial_l h(z) = \sum_j A_{jl} \, \partial_j f(Az)$增长适度。向量$X$服从$Ag$的分布（@prop:lind-gaussian-linear）。由第2部分
$$ \mathbb{E} X_i f(X) = \sum_l A_{il} \, \mathbb{E} g_l h(g) = \sum_l \sum_j A_{il} A_{jl} \, \mathbb{E} \, \partial_j f(Ag) = \sum_j \Sigma_{ij} \, \mathbb{E} \, \partial_j f(X) , $$
因为$A A^{\mathsf T} = \Sigma$。
:::

::: solution exr:gcp-mean-length
1. $a_k a_{k+1} = 2 \, \Gamma(\frac k2 + 1)/\Gamma(\frac k2) = k$。由詹森不等式，$a_k^2 \le \mathbb{E} \lvert g^{(k)} \rvert^2 = k$。多加一个坐标会使向量更长，所以对$k \ge 2$有$a_{k-1} \le a_k$和$a_k^2 \ge a_{k-1} a_k = k - 1$。当$k = 1$时，下界是$0$。
2. 令$x = k - \frac12$，$y = k + \frac12$。则$b_k = x + \frac1{8x}$，$b_{k+1} = y + \frac1{8y}$，$xy = k^2 - \frac14$，$x^2 + y^2 = 2xy + 1$。所以
$$ b_k b_{k+1} = xy + \frac{x^2 + y^2}{8xy} + \frac1{64xy} = k^2 - \frac14 + \frac14 + \frac18 \cdot \frac1{xy} + \frac1{64xy} = k^2 + \frac9{64k^2 - 16} . $$
所以$q_k q_{k+1} = k^2/(b_k b_{k+1}) = \big( 1 + \frac9{k^2(64k^2 - 16)} \big)^{-1}$。这个数随$k$增大而增大，因此$q_{k+1} q_{k+2} > q_k q_{k+1}$且$q_{k+2} > q_k$。由第1部分，$a_k^2/k \to 1$，所以$q_k \to 1$。递增序列$q_k, q_{k+2}, q_{k+4}, \ldots$的极限为$1$，其每一项都小于$1$。所以$a_k^2 < b_k$。
3. 由第1部分，$a_{k+1} - a_k = (k - a_k^2)/a_k$。它大于$(k - b_k)/\sqrt{b_k}$。取$x = k - \frac12$，有$k - b_k = \frac12 - \frac1{8x} = \frac{4x - 1}{8x}$。另一方面，$\sqrt{k+1} - \sqrt k = 1/(\sqrt{k+1} + \sqrt k)$和$(\sqrt{k+1} + \sqrt k)^2 \ge 4k + 1 = 4x + 3$。所以只需$(4x - 1)^2 (4x + 3) \ge 64 x^2 b_k = 64x^3 + 8x$，即$16x^2 - 28x + 3 \ge 0$。这对$x \ge \frac52$成立，也就是对$k \ge 3$成立。当$k = 1, 2, 3$时，$\sqrt k - a_k$的值为$0.202$，$0.161$和$0.136$。
:::

::: solution exr:gcp-width-rules
1. 集合越大，上确界越大。对每个$g$，函数$t \mapsto \langle g, t \rangle$连续，所以它在$T$上和在闭包上的上确界相同。对凸组合，有$\sum_i \lambda_i \langle g, t_i \rangle \le \max_i \langle g, t_i \rangle$，所以凸包不会给出更大的值。
2. $\sup_{t \in T} \langle g, Ut + y \rangle = \sup_{t \in T} \langle U^{\mathsf T} g, t \rangle + \langle g, y \rangle$。向量$U^{\mathsf T} g$服从$g$的分布，且$\mathbb{E} \langle g, y \rangle = 0$。对$a \ge 0$，在$aT$上的上确界是$a \sup_T \langle g, t \rangle$；对$a < 0$，则是$\lvert a \rvert \sup_T \langle -g, t \rangle$，其中$-g$服从$g$的分布。
3. 在$s$和$t$上取上确界，得到$\sup_t \langle g, t \rangle + \sup_s \langle -g, s \rangle$。两者的均值都是$w(T)$。
4. 对于两点$s, t \in T$，由规则1和$w(T) \ge w(\{s, t\}) = \lvert s - t \rvert/\sqrt{2\pi}$得@exr:gcp-segment。再取上确界。由规则3和$\langle g, s - t \rangle \le \lvert g \rvert \Delta(T)$得$w(T) \le \frac12 \Delta(T) \, \mathbb{E} \lvert g \rvert \le \frac{\sqrt n}2 \Delta(T)$。
5. 设$g'$是$\mathbb{R}^k$中的标准高斯向量。过程$\langle g', \psi(t) \rangle$和$\langle g, t \rangle$在$T$上的标准度量分别是$\lvert \psi(s) - \psi(t) \rvert$和$\lvert s - t \rvert$。所以该结论就是@thm:gcp-sudakov-fernique。
:::

::: solution exr:gcp-sparse
1. 对于固定的$J$，在单位向量中，那些在$J$之外满足$0$的向量上，$\langle g, x \rangle$的上确界是$\lvert g_J \rvert$。一个非零坐标更少的向量也属于某个$J$。
2. 对于$0 < q \le 1$，二项式公式给出$\binom ns q^s \le (1 + q)^n \le e^{nq}$。令$q = s/n$。这就得到了所需的界。函数$g \mapsto \lvert g_J \rvert$是$1$-Lipschitz 的，均值为$a_s \le \sqrt s$。由@thm:lsi-herbst可知，变量$\lvert g_J \rvert - a_s$满足@prop:sgv-maximum的假设，其中$\sigma = 1$。因此$w(T_s) \le a_s + \sqrt{2 \log \tbinom ns} \le \sqrt s + \sqrt{2 s \log(en/s)}$。
3. 由于$s \le n$，有$\log(en/s) \ge 1$和$\sqrt s \le \sqrt{s \log(en/s)}$。所以取$C = 1 + \sqrt2$就够了。
:::

::: solution exr:gcp-cross-cover
1. 由@thm:gcp-sudakov和@prop:gcp-width-table的第3部分得$c \, \varepsilon \sqrt{\log N(K, \varepsilon)} \le \sqrt{2 \log(2n)}$，所以$\log N(K, \varepsilon) \le 2 \log(2n)/(c \varepsilon)^2$。集合$\frac12 K$的直径为$1$，有$2n$个顶点，且$N(K, \varepsilon) = N(\frac12 K, \frac\varepsilon2)$。因此由@lem:gcp-maurey得$\log N(K, \varepsilon) \le \lceil 4/\varepsilon^2 \rceil \log(2n)$。这两个界的形式相同。
2. 两个不同的顶点之间的距离至少为$\sqrt2 \ge 2 \varepsilon$。因此@prop:rmn-packing得出$N(K, \varepsilon) \ge P(K, 2\varepsilon) \ge 2n$。
:::

::: solution exr:gcp-maurey
令$x = \sum_i \lambda_i v_i$，并令$Z$以概率$\lambda_i$取$v_i$，从而$\mathbb{E} Z = x$。对独立的副本$Z'$，$\langle Z - x, Z' - x \rangle$的均值为$0$，所以$\mathbb{E} \lvert Z - Z' \rvert^2 = 2 \, \mathbb{E} \lvert Z - x \rvert^2$。直径至多为$1$，所以$\mathbb{E} \lvert Z - x \rvert^2 \le \frac12$。令$k = \lceil 1/\varepsilon^2 \rceil$，并令$Z_1, \ldots, Z_k$为$Z$的独立副本。交叉项的均值仍为$0$，所以
$$ \mathbb{E} \Big\lvert \frac1k \sum_{i=1}^k Z_i - x \Big\rvert^2 = \frac1k \, \mathbb{E} \lvert Z - x \rvert^2 \le \frac1{2k} \le \frac{\varepsilon^2}2 < \varepsilon^2 . $$
所以，对顶点的某种选取，其中$k$个顶点的平均值与$x$的距离小于$\varepsilon$。任意$k$个顶点的平均值都是$K$中的点，这样的点至多有$V^k$个。它们不依赖于$x$，所以它们是$K$的一个覆盖的中心。
:::

::: solution exr:gcp-variances
1. 当$n = 1$时没有条件。令$X_1 = 2 g_1$和$Y_1 = g_1$。则对$\tau > 0$有$\mathbb{P}(X_1 \le \tau) < \mathbb{P}(Y_1 \le \tau)$。当$n = 2$时，令$X = (2g_1, 2g_2)$和$Y = (g_1, g_2)$。这对向量的两个协方差都是$0$，最大值的均值分别是$2/\sqrt\pi$和$1/\sqrt\pi$。
2. 对于$i \ne j$我们有$\lVert X_i - X_j \rVert_{L^2}^2 = \mathbb{E} X_i^2 + \mathbb{E} X_j^2 - 2 \, \mathbb{E} X_i X_j \le \mathbb{E} Y_i^2 + \mathbb{E} Y_j^2 - 2 \, \mathbb{E} Y_i Y_j = \lVert Y_i - Y_j \rVert_{L^2}^2$。所以@thm:gcp-sudakov-fernique适用。
:::

::: solution exr:gcp-absolute
1. 第一个不等式成立，是因为$a \le \lvert a \rvert$。有$\sup_t \lvert \langle g, t \rangle \rvert = \max( \sup_t \langle g, t \rangle, \sup_t \langle -g, t \rangle )$。如果$0 \in T$，这两个数都至少为$0$，所以它们的最大值不超过它们的和。这个和的均值为$2 w(T)$。
2. 将第1部分应用于$T - t_0$，其宽度为$w(T)$，并使用$\lvert \langle g, t \rangle \rvert \le \lvert \langle g, t - t_0 \rangle \rvert + \lvert \langle g, t_0 \rangle \rvert$。
3. 设$T$为从$0$到$x \ne 0$的线段。则$w(T) = \lvert x \rvert/\sqrt{2\pi}$，且$\overline w(T) = \mathbb{E} \lvert \langle g, x \rangle \rvert = \lvert x \rvert \sqrt{2/\pi} = 2 w(T)$。
:::

::: solution exr:gcp-chevet-norms
1. 取单位球面$T = S^{n-1}$和$S = S^{m-1}$。则$r(T) = r(S) = 1$，而右边是$a_n + a_m \le \sqrt n + \sqrt m$。
2. 第$j$列是$G e_j$，其长度为$\max_{\lvert y \rvert \le 1} \langle G e_j, y \rangle$。设$T$是$\ell^1$在$\mathbb{R}^n$中的球，$S$是$\mathbb{R}^m$的单位球。两者都包含$0$，且$r(T) = r(S) = 1$。右边为$\mathbb{E} \max_j \lvert g_j \rvert + a_m \le \sqrt{2 \log(2n)} + \sqrt m$。左边的上确界至少是最长列的长度，因为$e_j \in T$。
3. 两个集合都是立方体，其$r(T) = \sqrt n$和$r(S) = \sqrt m$。这个界是$\sqrt m \, n \sqrt{2/\pi} + \sqrt n \, m \sqrt{2/\pi} = \sqrt{2/\pi} \, \sqrt{mn} \, (\sqrt n + \sqrt m)$。
:::

::: solution exr:gcp-polytope-volume
集合$\frac12 K$是$V$个点的凸包，其直径至多为$1$。对$\varepsilon > 0$，由@lem:gcp-maurey取$\frac\varepsilon2$和$\lceil 4/\varepsilon^2 \rceil \le 4/\varepsilon^2 + 1$可知，它包含在至多$V^{4/\varepsilon^2 + 1}$个半径为$\frac\varepsilon2$的球的并集中。因此$K$包含在同样多个半径为$\varepsilon$的球中，并且
$$ \frac{\operatorname{vol}(K)}{\operatorname{vol}(B)} \le V^{4/\varepsilon^2 + 1} \varepsilon^n = \exp\Big( \frac{4 \log V}{\varepsilon^2} + \log V + n \log \varepsilon \Big) . $$
选择$\varepsilon = 4 \sqrt{(\log V)/n}$。第一项是$\frac n4$，第二项最多为$\frac n4$（由假设可知）。因此右边最多为$(\sqrt e \, \varepsilon)^n$，即@eq:gcp-polytope-volume。
:::

::: solution exr:gcp-section
令$T = \{ x \in S^{n-1} : \sum_i \lvert x_i \rvert \le 1/\rho \}$。这个集合是闭集。如果它非空，那么$\rho T$是$K$的子集，所以
$$ w(T) \le \frac1\rho \, w(K) \le \frac{\sqrt{2 \log(2n)}}\rho = \frac{a_m}2 . $$
由@thm:gcp-escape可知，$E$以至少$1 - e^{-(a_m/2)^2/2} = 1 - e^{-a_m^2/8}$的概率不与$T$相交。如果$T$为空，这是显然的。假设$E$与$T$不相交，并令$x \in K \cap E$满足$x \ne 0$。那么$x/\lvert x \rvert \in E$不在$T$中，因此$\sum_i \lvert x_i \rvert > \lvert x \rvert/\rho$。左边至多为$1$，且$\lvert x \rvert < \rho$。
:::

::: solution exr:gcp-dvoretzky
1. $L$是闭半空间的交集，且$0 \in L$。对$y \in L$，有$\lvert y \rvert^2 = \langle y, y \rangle \le \lVert y \rVert \le b \lvert y \rvert$，所以$\lvert y \rvert \le b$。因此$L$是闭且有界的，因而是紧集。
2. 对$n \times k$矩阵$G$应用@lem:gcp-product，其中$\lvert x \rvert = 1$，$x \in \mathbb{R}^k$，$y \in L$。这里$g \in \mathbb{R}^k$，$h \in \mathbb{R}^n$，所以$A_{xy} = \langle Gx, y \rangle + \lvert y \rvert \gamma$和$B_{xy} = \lvert y \rvert \langle g, x \rangle + \langle h, y \rangle$。如同@thm:gcp-chevet的证明中那样
$$ \mathbb{E} \max_x \lVert Gx \rVert \le \mathbb{E} \max_{x, y} B_{xy} \le \mathbb{E} ( b \lvert g \rvert + \lVert h \rVert ) \le b \sqrt k + M . $$
为求最小值，有限集的情形由@thm:gcp-gordon给出，再像@thm:gcp-gaussian-matrix的证明中那样取极限，得到$\mathbb{E} \min_x \max_y B_{xy} \le \mathbb{E} \min_x \max_y A_{xy}$。右边至多为$\mathbb{E} \min_x \lVert Gx \rVert + b \, \mathbb{E} \max(\gamma, 0) = \mathbb{E} \min_x \lVert Gx \rVert + b/\sqrt{2\pi}$。在左边取满足$\langle h, y \rangle = \lVert h \rVert$的$y$。则对所有$x$有$B_{xy} \ge \lVert h \rVert - b \lvert g \rvert$，所以左边至少为$M - b \sqrt k$。由于$1/\sqrt{2\pi} < 1 \le \sqrt k$，结论成立。
3. 函数$G \mapsto \min_x \lVert Gx \rVert$和$G \mapsto \max_x \lVert Gx \rVert$是$b$-Lipschitz 的，因为$\big\lvert \lVert Gx \rVert - \lVert G'x \rVert \big\rvert \le b \lvert (G - G')x \rvert \le b \lVert G - G' \rVert_F$。由@thm:lsi-herbst取偏差$b \sqrt k$，除至多$2 e^{-k/2}$的概率外，有
$$ (1 - \varepsilon) M \le M - 3b \sqrt k \le \lVert Gx \rVert \le M + 2b \sqrt k \le (1 + \varepsilon) M \qquad (\lvert x \rvert = 1) . $$
还有$M \le b \, \mathbb{E} \lvert g \rvert \le b \sqrt n$，所以$\sqrt k \le \frac\varepsilon3 \sqrt n$和$k \le n$。由@thm:gcp-gaussian-matrix取$\tau = \sqrt k$，除至多$2 e^{-k/2}$的概率外，对所有单位向量$x$有$(1 - \varepsilon) \sqrt n \le \lvert Gx \rvert \le (1 + \varepsilon) \sqrt n$。由于$4 e^{-3/2} < 1$，存在一个矩阵$G$同时具有这两个性质。它的像$E$的维数是$k$。对$z = Gx \in E$，用第二行除第一行。
4. $\sum_i \lvert x_i \rvert \le \sqrt n \lvert x \rvert$，所以$b = \sqrt n$，且$M = n \sqrt{2/\pi}$。因此$k \le \frac{2}{9\pi} \varepsilon^2 n$是允许的。截面圆的维数与$n$成正比。
:::

::: solution exr:gcp-compute
1. $\sum_i X_i$的方差为$n + n(n-1) \rho \ge 0$，所以$\rho \ge -\frac1{n-1} = -\frac19$，且$\rho \le 1$。对这样的$\rho$，令$\bar g = \frac1n \sum_i g_i$，并令
$$ X_i = \sqrt{1 - \rho} \, (g_i - \bar g) + \sqrt{\tfrac{1 + (n-1)\rho}n} \; g_0 . $$
方差为$(1 - \rho)(1 - \frac1n) + \frac{1 + (n-1)\rho}n = 1$，协方差为$-\frac{1-\rho}n + \frac{1 + (n-1)\rho}n = \rho$。由于$\bar g$和$g_0$的均值为$0$，且对所有$i$都相同，所以最大值的均值为$\sqrt{1 - \rho} \; \mathbb{E} \max_i g_i$。
2. 公式给出$1.622$、$1.539$、$1.333$、$1.088$、$0.769$和$0$。最大值的方差至多为$1$（@thm:lsi-poincare），因此$100{,}000$个样本的平均值的标准差至多为$0.0032$。一次运行得到的估计值为$1.624$、$1.544$、$1.326$、$1.091$、$0.770$和$0.002$。
:::

::: solution exr:gcp-lean-smooth
数$M$是$x_i$中的一个，所以和至少为$e^{\beta M}$，且每一项至多为$e^{\beta M}$。取对数后这些不等式仍成立。

```lean
example {n : ℕ} (x : Fin n → ℝ) (β M : ℝ) (hβ : 0 < β)
    (hM : IsGreatest (Set.range x) M) :
    M ≤ 1 / β * Real.log (∑ i, Real.exp (β * x i)) ∧
      1 / β * Real.log (∑ i, Real.exp (β * x i)) ≤ M + Real.log n / β := by
  obtain ⟨⟨k, hk⟩, h⟩ := hM
  have hx : ∀ i, x i ≤ M := fun i => h ⟨i, rfl⟩
  have hn : (0 : ℝ) < n := by exact_mod_cast k.pos
  have h1 : Real.exp (β * M) ≤ ∑ i, Real.exp (β * x i) := by
    rw [← hk]
    exact Finset.single_le_sum (f := fun i => Real.exp (β * x i))
      (fun i _ => (Real.exp_pos _).le) (Finset.mem_univ k)
  have h2 : ∑ i, Real.exp (β * x i) ≤ n * Real.exp (β * M) := by
    calc ∑ i, Real.exp (β * x i) ≤ ∑ _i : Fin n, Real.exp (β * M) :=
          Finset.sum_le_sum fun i _ =>
            Real.exp_le_exp.2 (mul_le_mul_of_nonneg_left (hx i) hβ.le)
      _ = n * Real.exp (β * M) := by simp
  have h3 : β * M ≤ Real.log (∑ i, Real.exp (β * x i)) := by
    rw [← Real.log_exp (β * M)]
    exact Real.log_le_log (Real.exp_pos _) h1
  have h4 : Real.log (∑ i, Real.exp (β * x i)) ≤ Real.log n + β * M := by
    rw [← Real.log_exp (β * M), ← Real.log_mul hn.ne' (Real.exp_pos _).ne']
    exact Real.log_le_log ((Real.exp_pos _).trans_le h1) h2
  constructor
  · rw [one_div, ← div_eq_inv_mul, le_div_iff₀ hβ]; linarith
  · rw [one_div, ← div_eq_inv_mul, div_le_iff₀ hβ, add_mul,
      div_mul_cancel₀ _ hβ.ne']; linarith
```
:::
