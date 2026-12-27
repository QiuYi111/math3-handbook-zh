---
title: 答案与解法
---

## 检查你的理解

::: answer chk:hhs-opening
1. 积分是$1 - 4c$，所以只有当$c = \frac14$时才成立。
2. 取$s = \frac{\sqrt2}{2}$，有$(1 + s)(1 - s) = s^2$。由此得$\pi F(1 + s) = \log \frac{1 + s}{1 - s} = 2 \log (1 + \sqrt2)$，所以$\lVert Hf_1 \rVert_1 = \frac8\pi \log (1 + \sqrt2) = 2.2444$。
3. @eq:hhs-antiderivative中的商是$1 - \frac{N}{(x - 1)(x - N)}$。所以首项是$- \frac{N}{\pi x^2}$。
:::

::: answer chk:hhs-atoms
1. 函数$ca$是原子，因为三个条件仍然成立。一般说来，和不是原子。设$a_1 = \frac12 \operatorname{sgn}(x) 1_{\{|x| < 1\}}$，$a_2(x) = a_1(x - 4)$。则$a_1 + a_2$的模为$\frac12$，但包含其支集的区间长度至少为$6$。
2. 有限个原子倍数之和是有界的，且有紧支集。这类和的极限可能无界，例如$\sum_j 2^{-j} a_j$，其中原子$a_j$定义在区间$[0, 8^{-j}]$上，并且$|a_j| = 8^j$。因此，有限和全体不构成完备空间。
3. 在$Q$上的平均值是$0$，在每个较小的二进制区间上的平均值是$1$或$-1$。因此，在$Q$上成立$M_Q f = 1$。
:::

::: answer chk:hhs-singular
1. 只有远离立方体的地方，在$K(x, y) a(y)$的积分中需减去$K(x, z)$。在靠近立方体的地方，$L^2$的界就足够了。
2. 它说明在$A = 1$时$\lVert f \rVert_1 \le C \lVert f \rVert_{H^1}$成立。该核为$0$。这是@prop:hhs-complete的第1部分，常数更大。
3. 如$Hf \in L^1$，该积分由控制收敛定理趋于$0$。在$[-r, r]$上的原子其大小为$\frac rR$，对$R \ge 2r$成立。$f$的一个分解可在任意长的区间上存在原子，因此不存在共同的$r$。
:::

::: answer chk:hhs-maximal
1. 函数$f$等于$2$乘以$[0, 2]$上的一个原子，因此当$|x|$很大时，由@eq:hhs-atom-grand可得$\mathcal{G} f(x) \le \frac{C}{x^2}$。衰减不会更快。令$\varphi \in C_c^\infty$为在$|y| \le 2$上取值为$c y$的函数，其中$c > 0$满足$\lVert \varphi \rVert_{(L)} \le 1$。当$|x|$和$t = |x|$很大时，我们得到$f * \varphi_t(x) = \frac{c}{t^2} \int f(y) (x - y) \, dy = \frac{c}{x^2}$。
2. 在第2步中$\Lambda < \infty$成立。否则我们就无法除以$\Lambda^{1/2}$。在第1步中，$\varphi$的级数一致收敛，而由$f \in L^1$可将其与卷积交换。
3. 乘积$b_{k+1,i} \, \eta_{k,j}$的积分不是$0$。数字$c_{k,j,i}$使$\int A_{k,j} = 0$成立，而且由于$\sum_j c_{k,j,i} = 0$，它们不会改变关于$j$的和。
:::

::: answer chk:hhs-riesz
1. 极大算子在有界于$L^2$上，且$|h|^{1/2} \in L^2$。对于$|G|$，最后一步需要$\lVert M|h| \rVert_1 \le C \lVert h \rVert_1$，但这是错误的。另外，$W^{1/2}$是局部可积的，但$W$未必是。
2. 函数$f$不是，因为$\int f = \pi$。函数$g$是$- \frac12 f'$，且$Hf = \frac{x}{1 + x^2}$。由于$H$与导数可交换，故$Hg = - \frac12 \cdot \frac{1 - x^2}{(1 + x^2)^2}$。这是可积的，所以$g \in H^1(\mathbb{R})$。
3. $\frac52 - 2 + \frac12 = 1$。当$|x| > t$时，我们有$\pi P_t(x) = \frac{t}{x^2} - \frac{t^3}{x^4} + \dots$。这两个和分别是$\frac52 - 4 + \frac32 = 0$和$\frac52 - 16 + \frac{27}{2} = 0$。
:::

::: answer chk:hhs-duality
1. 由于$b$有界，因此$\ell_b(f) = \int fb = 1 + 1 = 2$。
2. 第一部分的最后一段表明，对每个$f \in H^1$都有$\ell_{b_N}(f) \to \ell_b(f)$，且$\ell_{b_N}(f) = \int fb_N$成立。在例子中，$b_N$是偶数，所有$a_j$都是奇数。因此$\int f b_N = \sum_j 2^{-j} \int a_j b_N = 0$，且$\ell_b(f) = \sum_j 2^{-j} \int a_j b = 0$。
3. 在$X_Q$上的界$|\ell(f)| \le C |Q|^{1/2} \lVert f \rVert_2$中，$H^1$个原子只给出$|\ell(f)| \le \lVert \ell \rVert \, |Q| \, \lVert f \rVert_\infty$，而$L^\infty$的子空间上的有界泛函未必来自一个函数。
:::

::: answer chk:hhs-div-curl
1. 在选择$s$时。对于$n = 1$，条件$\frac1n < \frac1s < 1$无解，且不存在$r$满足$1 < r < n$。
2. 条件是$\frac12 < \frac1s < 1$，所以$1 < s < 2$。对于$s = \frac43$，我们得到$\frac1r = \frac32 - \frac34 = \frac34$和$r = \frac43$。
3. 设$u \in C_c^\infty(\mathbb{R}^2)$为实值函数且不等于$0$，并设$E = B = (\partial_2 u, - \partial_1 u)$。则$\operatorname{div} E = 0$且$E \cdot B = |\nabla u|^2$。其积分值为正，因此它不属于$H^1$。
:::

::: answer chk:hhs-interpolation
1. 由$q = 1$，各部分$b_k$仅满足$\frac{1}{|Q_k|} \int |b_k| \le C \beta \alpha$。由@ex:hhs-not-hardy可知，这样的函数未必属于$H^1$。
2. 在直线上，条件是$\gamma \le 1$，给出$2$个矩。在平面上，条件是$|\gamma| \le 2$，给出$1 + 2 + 3 = 6$个矩。
3. 我们有$A_2 = 1$和$A_1 \le 1$，因为$\lVert f \rVert_1 \le \lVert f \rVert_{H^1}$。这个界限是$\lVert f \rVert_p \le C \lVert f \rVert_p$。
:::

::: answer chk:hhs-computing
1. 我们有$K = 2$和$g_2 = f$。对于$k = 1$，只选取$[0, \frac12)$，因为它的前半部分的值为$3$。它的均值为$1$，所以$g_1 = 1, 1, -1, -1$，该部分是$2, -2$，且$c = \frac12 \cdot 2 = 1$。对于$k = 0$，选取同一区间，该部分是$0$。对于$k = -1$，选取整个$Q$，该部分是$1, 1, -1, -1$，且$c = 1$。
2. 对于小的$2^k$，选取区间$Q$，且$g_k = f_Q \ne 0$。因此步骤4中的条件永远不会成立。各部分相加得到$f - f_Q$。
3. 我们有$\sum_j s_j = 0$和$\sum_j s_j x_j = - \int f$。所以$\pi F(x) = (\log |x| + 1) \int f + o(1)$，且$|F|$趋近于$\infty$如同$\log |x|$。
:::

## 练习题

::: solution exr:hhs-which
函数$f_2$和$f_4$分别在$[-1, 1]$和$[0, 4)$上是原子函数。对于$f_1$，包含支撑集的区间长度至少为$2$，且在$|f_1| = 1 > \frac12$处成立。对于$f_3$，积分值为$\frac12 \ne 0$。
:::

::: solution exr:hhs-scaling
若$a$是$Q$上的原子，则$r^n a(rx - h)$是立方体$\frac1r (Q + h)$上的原子：它具有积分$0$，且$r^n / |Q|$是该立方体测度的倒数。因此分解$f = \sum_j c_j a_j$给出$g = \sum_j r^{-n} c_j \cdot r^n a_j(rx - h)$和$\lVert g \rVert_{H^1} \le r^{-n} \lVert f \rVert_{H^1}$。逆映射$f(x) = g(\frac{x + h}{r})$给出另一个不等式。
:::

::: solution exr:hhs-integral
积分在$L^1$上是连续泛函，级数@eq:hhs-decomposition在$L^1$中收敛。因此$\int f = \sum_j c_j \int a_j = 0$。若$f \ge 0$且$\int f = 0$，则$f = 0$几乎处处成立。对于最后一个题目$\int f = 2 - c$，所以只有$c = 2$是可能的。对于$c = 2$，该函数在$[0, 1]$上是$-1$，在$(1, 2]$上是$1$。这是$2$倍的原子。
:::

::: solution exr:hhs-constant
如果$cf$是$Q$上的原子，则$|Q| \ge 2$且$|c| \le \frac12$。如果$|c| \le \frac12$，则$cf$是$[0, 2)$上的原子。因此$f = 2 \cdot \frac12 f$推出$\lVert f \rVert_{H^1} \le 2$。下界是$\lVert f \rVert_{H^1} \ge \lVert f \rVert_1 = 2$。
:::

::: solution exr:hhs-bounded
设$f \ne 0$且$c = |Q| \, \lVert f \rVert_\infty$。则$\frac fc$是$Q$上的一个原子，因此$\lVert f \rVert_{H^1} \le c$。对于两个块，$Q = [0, N + 1)$给出$N + 1$。当$N$很大时，@ex:hhs-telescoping对$N = 2^m - 1$的界为$2 \log_2(N + 1)$，这个界要小得多。一个原子在大立方体上的每处都必须很小，但$f$只在两个小区间上较大。
:::

::: solution exr:hhs-tail
如$\int_e^\infty \frac{dx}{x \log^2 x} = 1$，$f$在$\int f = 0$上可积。设$x = -X$满足$X > e$。如同@eq:hhs-tail
$$ \pi Hf(-X) = - \int \frac{f(y)}{X + y} \, dy = \int_0^1 \frac{dy}{X + y} - \int_e^\infty \frac{1}{X + y} \cdot \frac{dy}{y \log^2 y} . $$
第一个积分至少为$\frac{1}{X + 1} \ge \frac1X - \frac{1}{X^2}$。在第二个积分中，我们写出$\frac{1}{X + y} = \frac1X - \frac{y}{X(X + y)}$。它等于$\frac1X - \frac1X \int_e^\infty \frac{dy}{(X + y) \log^2 y}$。对于$y > X$，我们有$X + y \le 2y$，所以最后一个积分至少为$\int_X^\infty \frac{dy}{2y \log^2 y} = \frac{1}{2 \log X}$。合起来，
$$ \pi Hf(-X) \ge \frac{1}{2 X \log X} - \frac{1}{X^2} . $$
右端在$X > e$上的积分是无穷大。所以$Hf \notin L^1(\mathbb{R})$，且$f \notin H^1(\mathbb{R})$由@thm:hhs-singular得出。
:::

::: solution exr:hhs-fourier
$L^1$中函数的变换是连续的，且$\hat f(0) = \int f = 0$。设$a \ne 0$为一个原子。则由傅里叶逆变换得$\hat a \ne 0$，所以对某个$\xi_1$有$\hat a(\xi_1) \ne 0$，且$\xi_1 \ne 0$。选取可逆矩阵$S$，满足$S \xi_0 = \xi_1$，并令$f(x) = a(S^{-T} x)$，其中$S^{-T}$是转置矩阵的逆。代换$x = S^T y$给出$\hat f(\xi) = |\det S| \, \hat a(S \xi)$，所以$\hat f(\xi_0) \ne 0$。函数$f$有界且紧支撑，且$\int f = 0$。由@exr:hhs-bounded可得$f \in H^1$。
:::

::: solution exr:hhs-two-blocks
设$m \ge 1$是满足$2^{m-1} < N + 1 \le 2^m$的整数。$[0, 2^m)$中每个长度至多为$\ell \le 2^{m-1}$的区间，都包含在$[0, 2^m)$中一个长为$2 \ell$的区间里。因此存在区间$I_0 = [N, N + 1) \subset I_1 \subset \dots \subset I_m = [0, 2^m)$，满足$|I_j| = 2^j$。函数$2^{-j} 1_{I_j} - 2^{-j-1} 1_{I_{j+1}}$在$I_j$上取值为$2^{-j-1}$，在$I_{j+1}$的其余部分取值为$-2^{-j-1}$。这是$I_{j+1}$上的一个原子。对$j < m$求和得到$1_{I_0} - 2^{-m} 1_{[0, 2^m)}$，所以它的范数至多为$m$。由@ex:hhs-telescoping，$1_{[0, 1)} - 2^{-m} 1_{[0, 2^m)}$的范数也至多为$m$。差的范数至多为$2m \le 2 + 2 \log_2 (N + 1)$。
:::

::: solution exr:hhs-l2-atoms
尺度变换把$Q$映到$[0, 1)^n$，然后用二进极大函数得到$M_Q a \le M_d a$。所以$\lVert M_Q a \rVert_{L^q(Q)} \le q' \lVert a \rVert_q$成立：当$q < \infty$时，由@eq:hmx-dyadic-lp得到；当$q = \infty$时，因为没有均值大于$\lVert a \rVert_\infty$。霍尔德不等式给出
$$ \int_Q M_Q a \, dx \le |Q|^{1/q'} \, q' \, \lVert a \rVert_q \le q' \, |Q|^{1/q'} \, |Q|^{1/q - 1} = q' . $$
现在@lem:hhs-dyadic给出$\lVert a \rVert_{H^1} \le 6 \cdot 2^n q'$。每个$H^1$原子都满足$L^q$原子的条件，因为$\lVert a \rVert_q \le |Q|^{1/q} \cdot \frac{1}{|Q|}$。所以用$L^q$原子表示的范数至多为$\lVert f \rVert_{H^1}$。反过来，设$f = \sum_j c_j a_j$，其中是$L^q$原子。该级数在 Banach 空间$H^1$中绝对收敛，且$\lVert f \rVert_{H^1} \le 6 \cdot 2^n q' \sum_j |c_j|$。
:::

::: solution exr:hhs-hardy-inequality
设$a$是区间$I$上的一个原子，该区间长为$\ell$，中心为$z$。由于$\int a = 0$，
$$ |\hat a(\xi)| = \Big| \int a(x) \big( e^{-2\pi i x \xi} - e^{-2 \pi i z \xi} \big) \, dx \Big| \le 2 \pi |\xi| \int_I \frac{|x - z|}{\ell} \, dx = \frac{\pi \ell}{2} \, |\xi| . $$
所以 $\int_{|\xi| \le 1/\ell} \frac{|\hat a|}{|\xi|} \, d\xi \le \frac{\pi \ell}{2} \cdot \frac2\ell = \pi$。由柯西-施瓦茨不等式和普朗歇尔定理
$$ \int_{|\xi| > 1/\ell} \frac{|\hat a|}{|\xi|} \, d\xi \le \lVert a \rVert_2 \Big( \int_{|\xi| > 1/\ell} \frac{d\xi}{\xi^2} \Big)^{1/2} \le \ell^{-1/2} (2 \ell)^{1/2} = \sqrt2 . $$
若$f = \sum_j c_j a_j$，则对每个$\xi$有$|\hat f(\xi)| \le \sum_j |c_j| \, |\hat a_j(\xi)|$，因为级数在$L^1$中收敛。因此$f$的积分至多为$(\pi + \sqrt2) \sum_j |c_j|$。取下确界。
:::

::: solution exr:hhs-llogl
设$Q$为一个包含球体的立方体，设$B$为一个包含$Q$的球体。由@thm:hmx-llogl对$B$的函数$Mf$在$B$上可积。若$x \in R \in \mathcal{D}(Q)$，则$R$位于半径为$r = \sqrt n \, \ell(R)$的球体$B_r(x)$内，几乎处处成立，且$|B_r(x)| = C |R|$。因此$M_Q f \le C Mf$在$Q$上成立，且$\int_Q M_Q f < \infty$。由@lem:hhs-dyadic得$f \in H^1$。
:::

::: solution exr:hhs-positive
设$\delta = R - R'$，并设$h = f$在$B' = B_{R'}(z)$上，而在其他处$h = 0$。选取$\Phi \in C_c^\infty(\mathbb{R}^n)$，使其满足$\Phi \ge 0$，并有$\int \Phi = 1$，$\Phi = 0$在$B_1(0)$外成立，且$\Phi \ge c > 0$在$B_{1/2}(0)$上成立。设$x \in B'$。

若$0 < r < \frac\delta2$，则球$B_{2r}(x)$位于$B_R(z)$内，其中$f \ge 0$。在$B_r(x)$上，有$\Phi_{2r}(x - y) \ge c \, (2r)^{-n}$。所以
$$ \frac{1}{|B_r(x)|} \int_{B_r(x)} h \, dy \le C \int \Phi_{2r}(x - y) f(y) \, dy \le C \, M_\Phi f(x) . $$
若$r \ge \frac\delta2$，$h$的平均值至多为$C \delta^{-n} \lVert f \rVert_1$。因此，$Mh \le C M_\Phi f + C_\delta \lVert f \rVert_1$在$B'$上成立。由@thm:hhs-maximal，右端在$B'$上可积。由@thm:hmx-llogl的逆命题，$h \log^+ h$可积。
:::

::: solution exr:hhs-not-reflexive
$a_j$是原子，因此$\lVert a_j \rVert_{H^1} \le 1$。假设一个子列弱收敛于$f \in H^1(\mathbb{R})$。我们用函数$\ell_b$来检验。

设$b \in C_c(\mathbb{R})$。则$\int a_j b$是$b$在$(0, \frac1j)$与$(-\frac1j, 0)$上的平均值之差的一半，且趋于$0$。因此，对所有$b \in C_c(\mathbb{R})$，$\int fb = \ell_b(f) = 0$成立；并且几乎处处$f = 0$。现在设$b = \operatorname{sgn} \in \mathrm{BMO}$。则对所有$j$，$\ell_b(a_j) = \int |a_j| = 1$成立，但$\ell_b(f) = 0$。这是矛盾。

由@thm:wtop-reflexive-ball的第二部分，自反空间中的有界序列有弱收敛子列。因此，$H^1(\mathbb{R})$不是自反的。由@thm:hhs-duality，BMO 是$H^1$的对偶空间，所以 BMO 的对偶空间是$H^1$的双对偶空间。自然嵌入不是满射。
:::

::: solution exr:hhs-poincare-cubes
设$F = |\nabla v|$在$Q$上，而其他处$F = 0$。立方体是凸的，因此对$x, y \in Q$，从$x$到$y$的线段位于$Q$内，且$|x - y| \le \sqrt n \, \ell(Q)$。如同@lem:hhs-poincare的证明中那样
$$ |v(x) - v_Q| \le \frac{1}{|Q|} \int_0^{\sqrt n \, \ell(Q)} \rho^{n-1} \, d\rho \int_{|\theta| = 1} \int_0^\infty F(x + s\theta) \, ds \, d\sigma(\theta) = \frac{n^{n/2}}{n} \int \frac{F(w)}{|x - w|^{n-1}} \, dw . $$
由@thm:hip-hls$\lVert (v - v_Q) 1_Q \rVert_q \le C \lVert F \rVert_r$。我们除以$|Q|^{1/q}$，得$|Q|^{-1/q} = |Q|^{1/n} |Q|^{-1/r} = \ell(Q) \, |Q|^{-1/r}$。
:::

::: solution exr:hhs-riesz-higher
*第一部分.* 设$\lambda_0, \dots, \lambda_n$为特征值，$|\lambda_0|$为其最大模。则$|Ae|^2 \le \lambda_0^2$。由于$\lambda_0 = - \sum_{i \ge 1} \lambda_i$，由柯西-施瓦茨不等式得$\lambda_0^2 \le n \sum_{i \ge 1} \lambda_i^2 = n (\lVert A \rVert^2 - \lambda_0^2)$。因此$\lambda_0^2 \le \frac{n}{n+1} \lVert A \rVert^2$。

*第二部分。*$h$的二阶导数矩阵$A$是对称的，其迹为$\Delta h = 0$。由于$F$的各分量都是调和的，故$\Delta |F|^2 = 2 \lVert A \rVert^2$。函数$|F|^2$的梯度为$2AF$。在$F \ne 0$处，对$|F|^q = (|F|^2)^{q/2}$应用链式法则，得到
$$ \Delta |F|^q = q \, |F|^{q-2} \, \lVert A \rVert^2 + q (q - 2) \, |F|^{q-4} \, |AF|^2 . $$
当$q \ge 2$时，这不小于零。当$q < 2$时，将第一部分用于$e = F / |F|$，可得它至少为$q |F|^{q-2} \lVert A \rVert^2 \big( 1 - (2 - q) \frac{n}{n+1} \big)$。最后一个因子当且仅当$q \ge \frac{n-1}{n}$时$\ge 0$。

*第三部分.* 对于$t > 0$设
$$ h(x, t) = - \int \frac{\hat f(\xi)}{2\pi |\xi|} \, e^{2\pi i x \cdot \xi - 2\pi t |\xi|} \, d\xi , \qquad F = (\partial_t h, \partial_1 h, \dots, \partial_n h) . $$
该积分收敛，因为$\hat f$有界，且对$n \ge 2$，$\frac{1}{|\xi|}$在$0$附近可积。我们在积分号下求导。因此，$h$是实值调和的，$\partial_t h = P_t * f$，且由@prop:hcz-riesz-symbol，$\partial_j h = P_t * R_j f$。在$F$中，求导次序与第二部分中不同，但这不改变$|F|$。令$F_0 = (f, R_1 f, \dots, R_n f) \in L^1$和$q = \frac{n-1}{n} \ge \frac12$。

函数$|F|^q$连续，且在小球上不超过其平均值：在$F$的零点处这显然成立，其他处由$\Delta |F|^q \ge 0$可得。对$t \ge \varepsilon$，它当趋于无穷时趋于$0$，因为$F = P_t * F_0$和$F_0 \in L^1$。$t = \varepsilon$的边界值的泊松延拓在$t > 0$上是调和的，在$t \ge 0$及$0$处连续，因为$P_t(x) \le C (|x|^2 + t^2)^{-n/2}$。因此，用球代替圆，对@eq:hhs-majorant的论证给出
$$ |F(x, t + \varepsilon)|^q \le \int P_t(x - y) \, |F(y, \varepsilon)|^q \, dy . $$
当$\varepsilon \to 0$时，在$L^1$中有$F(\cdot, \varepsilon) = P_\varepsilon * F_0 \to F_0$。由$\big| |v|^q - |w|^q \big| \le |v - w|^q$，在$L^{1/q}$中有$|F(\cdot, \varepsilon)|^q \to |F_0|^q$。因此
$$ |P_t * f(x)| \le |F(x, t)| \le \big( M(|F_0|^q)(x) \big)^{1/q} . $$
由于$\frac1q > 1$，$M$在$L^{1/q}$上有界，且$\lVert \sup_t |P_t * f| \rVert_1 \le C \int |F_0| \, dx$。

还需将$P_1$替换为一个核函数$\Phi$，且满足$\lVert \Phi \rVert_{(L)} < \infty$。令$n + 1 + 2I \ge L$。对于$1 \le s \le 2$和$|x| \ge 4$，二项式级数给出
$$ P_s(x) = c_n \frac{s}{(s^2 + |x|^2)^{(n+1)/2}} = \sum_{i=0}^\infty \beta_i \, s^{2i+1} \, |x|^{-n-1-2i} . $$
多项式$1, s, s^3, \dots, s^{2I-1}$在$[1, 2]$上线性无关。对于$I + 1$个线性无关的函数，存在$I + 1$个点，使得值矩阵可逆。因此，存在有限多个$s_i \in [1, 2]$和$\kappa_i$，满足$\sum_i \kappa_i = 1$和$\sum_i \kappa_i s_i^{2k+1} = 0$，对$0 \le k < I$成立。于是$\Phi = \sum_i \kappa_i P_{s_i}$的积分是$1$。在其级数展开中，含$i < I$的项相互抵消。我们可以逐项对级数求导，因此$\Phi$及其各阶导数在$|x| \ge 4$上至多为$C |x|^{-L}$。故有$\lVert \Phi \rVert_{(L)} < \infty$和$M_\Phi f \le \sum_i |\kappa_i| \sup_t |P_t * f|$。现在由@thm:hhs-maximal可得结论。

对于$f \notin L^2$，论文[@feffermanstein1972]有证明。
:::

::: solution exr:hhs-latter
我们使用第 8.4 节中$3 \Rightarrow 1$的证明，并使用相同的集合、函数和数值。现在$|O_k| \le 2^{-kp} \lVert \mathcal{G} f \rVert_p^p < \infty$，因此有$O_k \ne \mathbb{R}^n$和 Whitney 立方体。不等式$|g_k| \le C 2^k$和$|A_{k,j}| \le C 2^k$的证明相同，仍然成立。

*收敛性。* 我们有$\int |f - g_k| \le \int_{O_k} |f| + C 2^k |O_k|$。当$\mathcal{G} f \le C Mf$时，由@eq:hmx-cut-bound得$2^k |O_k| \le C \int_{\{|f| > c 2^k\}} |f|$，而当$k \to \infty$时它趋于$0$。又有$|O_k| \to 0$。因此当$k \to \infty$时，在$L^1$中$g_k \to f$，而当$k \to -\infty$时，$g_k \to 0$一致成立。对固定的$k$，级数$\sum_j A_{k,j}$在$L^1$中收敛到$g_{k+1} - g_k$。因此在分布意义下，$f = \sum_k \sum_j A_{k,j}$。

*一个级数。* 对$\psi \in C_c^\infty$，数$\int A_{k,j} \psi$的双级数绝对收敛，因此各部分的次序无关紧要。事实上，由$\int A_{k,j} = 0$得
$$ \Big| \int A_{k,j} \, \psi \, dx \Big| \le C \, 2^k |Q_{k,j}| \, \min \big( \lVert \psi \rVert_\infty , \; \ell(Q_{k,j}) \, \lVert \nabla \psi \rVert_\infty \big) . $$
对于$k \ge 0$我们使用$2^k |O_k| \le C \lVert f \rVert_1$和$\ell(Q_{k,j}) \le |O_k|^{1/n} \le 2^{-kp/n} \lVert \mathcal{G} f \rVert_p^{p/n}$。对于$k < 0$和$p < 1$我们使用$2^k |O_k| \le 2^{k(1 - p)} \lVert \mathcal{G} f \rVert_p^p$。对于$p = 1$，所有$2^k |O_k|$的和至多为$2 \lVert \mathcal{G} f \rVert_1$。

*系数。* 设$Q = 12 Q_{k,j}$和$c = C 2^k |Q|^{1/p}$。则$A_{k,j} = c \, a$，其中$|a| \le |Q|^{-1/p}$，$\int a = 0$，且在$Q$外$a = 0$。该和为
$$ \sum |c|^p = C \sum_{k \in \mathbb{Z}} 2^{kp} \sum_j |Q_{k,j}| = C \sum_{k \in \mathbb{Z}} 2^{kp} |O_k| \le C \, \lVert \mathcal{G} f \rVert_p^p . $$
在最后一步中，对所有$k$满足$2^k < \mathcal{G} f(x)$的$2^{kp}$求和至多为$C \, \mathcal{G} f(x)^p$。

*逆命题。* 设这样的函数$a$定义在$Q$上，中心为$z$。如同@eq:hhs-atom-grand，$\mathcal{G} a \le C |Q|^{-1/p}$，且在$Q^*$外$\mathcal{G} a(x) \le C |Q|^{1 - 1/p} \, \ell(Q) \, |x - z|^{-n-1}$。函数的$p$次幂在$\mathbb{R}^n \setminus Q^*$上的积分有限，且其界不依赖于$Q$，这恰好当且仅当$p(n + 1) > n$时成立。因此$p > \frac{n}{n+1}$是充分的。它也是必要的。设$\int y_1 a(y) \, dy = m \ne 0$，并对$|y| \le 2$，令$\varphi \in C_c^\infty$为$c y_1$，其中$\lVert \varphi \rVert_{(L)} \le 1$。当$|x|$和$t = |x|$充分大时，得$a * \varphi_t(x) = - c m \, t^{-n-1}$。因此$\mathcal{G} a \ge c |m| \, |x|^{-n-1}$，且对$p \le \frac{n}{n+1}$而言，它在无穷远处不属于$L^p$。对这些$p$，第 8.8 节的原子需要更多矩，而@latter1978证明了它们的分解。
:::

::: solution exr:hhs-compute
对$|x| > 2N$，该变换不变号，因此此部分为$|F(-2N)| + |F(2N)|$。程序（见`TestTails`）找出

| $N$ | $1$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|---|---|
| $\lVert Hf_N \rVert_1$ | $2.2444$ | $5.0886$ | $8.0193$ | $10.9510$ | $13.8828$ | $16.8145$ | $19.7462$ |
| 来自$\lvert x \rvert > 2N$的部分 | $0.5494$ | $0.3555$ | $0.3502$ | $0.3498$ | $0.3497$ | $0.3497$ | $0.3497$ |

将$L(t) - L(t - 1) = \log |t| + 1 + o(1)$用于$|t| \to \infty$，得$\pi F(2N) \to \log 2$和$\pi |F(-2N)| \to \log \frac32$。因此极限为$\frac1\pi \log 3 = 0.3497$。增长出现在$|x| \le 2N$，此处两个块的尾部尚未抵消。
:::

::: solution exr:hhs-lean
有限和的积分等于积分的和。对于范数，我们在每一点上使用三角不等式。

```lean
import Mathlib.MeasureTheory.Integral.Bochner.Basic

open MeasureTheory

theorem sum_atoms {α ι : Type*} [MeasurableSpace α] {μ : Measure α}
    (s : Finset ι) (c : ι → ℂ) (a : ι → α → ℂ)
    (ha : ∀ j ∈ s, Integrable (a j) μ)
    (h0 : ∀ j ∈ s, ∫ x, a j x ∂μ = 0)
    (h1 : ∀ j ∈ s, ∫ x, ‖a j x‖ ∂μ ≤ 1) :
    ∫ x, ∑ j ∈ s, c j * a j x ∂μ = 0 ∧
      ∫ x, ‖∑ j ∈ s, c j * a j x‖ ∂μ ≤ ∑ j ∈ s, ‖c j‖ := by
  have hc : ∀ j ∈ s, Integrable (fun x => c j * a j x) μ :=
    fun j hj => (ha j hj).const_mul _
  constructor
  · rw [integral_finsetSum s hc]
    refine Finset.sum_eq_zero fun j hj => ?_
    rw [integral_const_mul, h0 j hj, mul_zero]
  · calc ∫ x, ‖∑ j ∈ s, c j * a j x‖ ∂μ
        ≤ ∫ x, ∑ j ∈ s, ‖c j * a j x‖ ∂μ :=
          integral_mono (integrable_finsetSum s hc).norm
            (integrable_finsetSum s fun j hj => (hc j hj).norm)
            fun x => norm_sum_le _ _
      _ = ∑ j ∈ s, ‖c j‖ * ∫ x, ‖a j x‖ ∂μ := by
          rw [integral_finsetSum s fun j hj => (hc j hj).norm]
          refine Finset.sum_congr rfl fun j _ => ?_
          simp_rw [norm_mul]
          exact integral_const_mul _ _
      _ ≤ ∑ j ∈ s, ‖c j‖ := Finset.sum_le_sum fun j hj =>
          mul_le_of_le_one_right (norm_nonneg _) (h1 j hj)
```

不能省略“可积”一词。设$a_1 = 1$在$\mathbb{R}$上取值，并设$a_2 = 1_{[0, 1]} - 1$。两个函数都不可积。在 Mathlib 中，$a_1$、$a_2$、$|a_1|$和$|a_2|$的积分都是$0$，而$a_1 + a_2 = 1_{[0, 1]}$的积分是$1$。

该代码已在 Lean 4.36.0 和 Mathlib 中检查过。
:::
