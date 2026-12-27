---
title: 答案与解法
---

## 自我检测

::: answer chk:krel-opening
1. 在极坐标下，$\lVert \psi \rVert^2 = 4\pi \int_0^\infty r^2 e^{-r} \, dr = 8\pi$。函数$\frac1r \psi$属于$L^2$，因为$4\pi \int_0^\infty r^{-2} e^{-r} r^2 \, dr = 4\pi$。所以$\Delta \psi = (\frac14 - \frac1r) \psi \in L^2$；由普朗歇尔定理得$(1 + 4\pi^2 |\xi|^2) \hat\psi \in L^2$，该定理为$\psi \in H^2(\mathbb{R}^3)$。是的，$\psi / |x| \in L^2$，其范数为$2\sqrt\pi$。
2. $\frac{2}{\sqrt\pi \, s} = \frac{3}{2s^2}$给出$s = \frac{3\sqrt\pi}{4} \approx 1.33$。比值为$\frac{2}{\sqrt\pi \, s} \cdot \frac{2s^2}{3} = \frac{4s}{3\sqrt\pi}$，当$s \to 0$时趋于$0$。
:::

::: answer chk:krel-relative
1. $B (A - i\mu)^{-1} = \lambda f(A)$与$f(t) = t/(t - i\mu)$结合，得$c(\mu) = \lambda \sup_{t \in \sigma(A)} |t| / \sqrt{t^2 + \mu^2}$由@prop:ston-calculus-rules。由于$A$无界，$\sigma(A)$也无界，上确界为$1$。因此$c(\mu) = \lambda$对每一个$\mu$成立，相对界由@prop:krel-relative-resolvent的第3部分得$\lambda$。
2. $B (A - i\mu)^{-1}$是乘以$|t|^{1/2} / (t - i\mu)$的乘法算子，其范数为$\sup_t (|t| / (t^2 + \mu^2))^{1/2}$。函数$s / (s^2 + \mu^2)$（其中$s = |t|$）在$s = |\mu|$处取到最大值$1/(2|\mu|)$。所以$c(\mu) = (2|\mu|)^{-1/2}$，它趋于$0$。
:::

::: answer chk:krel-kato-rellich
1. $\lVert V_1 \rVert_2^2 = 4\pi \int_0^R r^{-2} r^2 \, dr = 4\pi R$，所以$\lVert V_1 \rVert_2 = 2\sqrt{\pi R}$，且$\lVert V_2 \rVert_\infty = 1/R$。
2. $\lVert B x \rVert \le 0 \cdot \lVert A x \rVert + \lVert B \rVert \lVert x \rVert$，所以$a = 0$且$b = \lVert B \rVert$。第三部分给出$A + B \ge m - \lVert B \rVert$，这是基本界。
:::

::: answer chk:krel-klmn
1. 对$u \in H^1(\mathbb{R})$和$\varepsilon = 1/|\alpha|$，有$q_\alpha(u) \ge \lVert u' \rVert^2 - |\alpha| \big( \varepsilon \lVert u' \rVert^2 + \frac{1}{4\varepsilon} \lVert u \rVert^2 \big) = -\frac{\alpha^2}{4} \lVert u \rVert^2$。只要$\varepsilon < 1/|\alpha|$，就得到形式界$a = |\alpha| \varepsilon < 1$，因此KLMN定理适用，且对$u \in D(H_\alpha)$，$\langle u, H_\alpha u \rangle = q_\alpha(u) \ge -\frac{\alpha^2}{4} \lVert u \rVert^2$成立。由@ex:krel-delta-bound-state可知，该界可以达到。
2. 在$\mathbb{R}^5$中，@eq:krel-hardy的常数是$\frac{4}{9}$，所以$|\beta(u)| \le \frac{4|c|}{9} \lVert \nabla u \rVert^2$。KLMN定理对$|c| < \frac94$适用。
:::

::: answer chk:krel-riesz
1. $R(z) = \operatorname{diag}((z - 1)^{-1}, (z - 2)^{-1}, (z - 5)^{-1})$。点$1$和$2$在$\Gamma$内部，而$5$在外部，所以$P_\Gamma = \operatorname{diag}(1, 1, 0)$。
2. 由@thm:krel-kato-rellich，$A_n$在$D(A)$上是自伴的。对$y \in \mathcal{H}$，设$x = (A - i)^{-1} y$。则$(A_n - i) x = y + \frac1n K x$，所以$(A_n - i)^{-1} y - (A - i)^{-1} y = -\frac1n (A_n - i)^{-1} K (A - i)^{-1} y$。两个预解式的范数都不超过$1$，由此得到该界。
:::

::: answer chk:krel-analytic
1. 这里$\lambda_0 = 0$，$\psi_0 = e_1$，$\lambda_1 = 1$，$\psi_1 = e_2$，$B e_1 = e_2$。所以$E_1 = \langle e_1, B e_1 \rangle = 0$且$E_2 = -|\langle e_2, B e_1 \rangle|^2 / 1 = -1$。精确特征值是$\frac12 (1 - \sqrt{1 + 4\beta^2}) = \frac12 (1 - 1 - 2\beta^2 + 2\beta^4 - \cdots) = -\beta^2 + \beta^4 - \cdots$，其前几项相同。
2. 半径是$\gamma$，所以该级数对实数$|\beta| < \gamma$收敛，对$|\beta| > \gamma$发散。在$\beta = \pm\gamma$处它仍收敛，因为$(1 + x)^{1/2}$的二项式级数在$|x| = 1$时收敛。
:::

::: answer chk:krel-anharmonic
1. $\langle g_0, H_{osc} g_0 \rangle = \lVert g_0' \rVert^2 + \lVert x g_0 \rVert^2 = \frac12 + \frac12 = 1$，所以能量是$1 + \beta \langle g_0, x^4 g_0 \rangle = 1 + \frac34 \beta$。它是$1$阶部分和，也是$E(\beta)$的上界，与$E_2 < 0$一致。
2. 各项为$0.075$、$0.0131$、$0.00520$、$0.00302$和$0.00224$，所以对$k \le 5$，最小的是最后一项，即$k = 5$。相邻两项的比约为$\frac32 k \beta$，当$k > 2/(3\beta) \approx 6.7$时它大于$1$。取@alg:krel-bender-wu时，各项为$0.00200$（在$k = 6$）和$0.00208$（在$k = 7$），并从此开始增长。
:::

::: answer chk:krel-convergence
1. $R_n(i) = (i - n)^{-1} I$的范数为$(1 + n^2)^{-1/2} \to 0$。预解式$(i - A)^{-1}$是单射的，因为它是$i - A$的逆，所以在$\mathcal{H} \ne \{ 0 \}$上不为$0$。
2. 对$L \ge 1$，$\varphi$的支集是$(-L, L)$的紧子集，所以$\varphi \in D(H_L)$且$H_L \varphi = -\varphi'' = A \varphi$。对更小的$L$，这仅当$\varphi$的支集已经包含在$(-L, L)$中时才成立。
:::

::: solution exr:krel-bounded
$D(A) \subset \mathcal{H} = D(B)$且$\lVert B x \rVert \le 0 \cdot \lVert A x \rVert + \lVert B \rVert \lVert x \rVert$，因此每个$a > 0$以及$a = 0$本身都适用，相对界为$0$。若$A$在$D(A) = \mathcal{H}$上有界，则@eq:krel-relative在$\mathcal{H}$上给出$\lVert B x \rVert \le (a \lVert A \rVert + b) \lVert x \rVert$，所以$B$有界。
:::

::: solution exr:krel-derivative
对$u \in H^2(\mathbb{R})$，$\widehat{u'} = 2\pi i \xi \hat u$且$\widehat{u''} = -4\pi^2 \xi^2 \hat u$。对$t \ge 0$，$t \le \varepsilon t^2 + \frac{1}{4\varepsilon}$，因为两者之差为$(\sqrt\varepsilon \, t - \frac{1}{2\sqrt\varepsilon})^2$。取$t = 2\pi |\xi|$，这给出逐点的$|2\pi \xi \hat u| \le \varepsilon \, 4\pi^2 \xi^2 |\hat u| + \frac{1}{4\varepsilon} |\hat u|$。取$L^2$范数，用三角不等式和普朗歇尔定理：$\lVert u' \rVert \le \varepsilon \lVert u'' \rVert + \frac{1}{4\varepsilon} \lVert u \rVert$。由于$\varepsilon$是任意的，相对界为$0$。

对$u_\lambda(x) = u(\lambda x)$，$\lVert u_\lambda^{(j)} \rVert = \lambda^{j - 1/2} \lVert u^{(j)} \rVert$。若$\lVert u' \rVert \le a \lVert u'' \rVert$对所有$u \in H^2$成立，则$\lambda^{1/2} \lVert u' \rVert \le a \lambda^{3/2} \lVert u'' \rVert$，即$\lVert u' \rVert \le a \lambda \lVert u'' \rVert$对所有$\lambda > 0$成立。由于$\lambda \to 0$，这给出对每个$u \in H^2$，$u' = 0$都成立，这是错误的。
:::

::: solution exr:krel-riesz-matrix
$$ R(z) = (z - A)^{-1} = \begin{pmatrix} \frac{1}{z - 1} & \frac{1}{(z - 1)(z - 2)} \\ 0 & \frac{1}{z - 2} \end{pmatrix} . $$
在$|z - 1| = \frac12$内，唯一的极点是$z = 1$。该处的留数为$1$、$\frac{1}{1 - 2} = -1$和$0$，所以
$$ P_\Gamma = \begin{pmatrix} 1 & -1 \\ 0 & 0 \end{pmatrix} . $$
直积给出$P_\Gamma^2 = P_\Gamma$。$P_\Gamma^* = \begin{pmatrix} 1 & 0 \\ -1 & 0 \end{pmatrix} \ne P_\Gamma$，所以该投影不是正交投影。其像空间由$e_1$张成，且$A e_1 = e_1$。其核空间由$(1, 1)$张成，且$A (1, 1) = (2, 2)$。这些分别是$1$和$2$的特征空间，且它们不正交。
:::

::: solution exr:krel-linear-series
这里$\lambda_k = 2k + 1$且$\psi_k = g_k$。由于$\langle g_{n-1}, x g_n \rangle = \sqrt{n/2}$，而$x$是三对角的，故$x g_0 = \frac{1}{\sqrt2} g_1$。所以$E_1 = \langle g_0, x g_0 \rangle = 0$，并且只有$k = 1$对@eq:krel-second-order有贡献：
$$ E_2 = - \frac{|\langle g_1, x g_0 \rangle|^2}{\lambda_1 - \lambda_0} = - \frac{1/2}{2} = - \frac14 . $$
:::

::: solution exr:krel-relative-resolvent
设$|\mu'| \ge |\mu| > 0$。算子$(A - i\mu)(A - i\mu')^{-1}$是$f(A)$（其中$f(t) = (t - i\mu)/(t - i\mu')$），且$|f(t)|^2 = (t^2 + \mu^2)/(t^2 + \mu'^2) \le 1$。所以由@prop:ston-calculus-rules，其范数至多为$1$。由于
$$ B (A - i\mu')^{-1} = B (A - i\mu)^{-1} \cdot (A - i\mu)(A - i\mu')^{-1} , $$
$c(\mu') \le c(\mu)$。对$\mu' = -\mu$，$|f| = 1$，所以$c(\mu) = c(-\mu)$，且$c$是$|\mu|$的非增函数。

设$c_\infty = \lim_{|\mu| \to \infty} c(\mu)$，它存在，因为$c$不增。设$a_0$为相对界。若$B$不是$A$-有界的，则由第2部分，对所有$\mu$有$c(\mu) = \infty$，且两边都为$\infty$。否则，由第1部分，对每一对可容许的$(a, b)$有$c(\mu) \le a + b/|\mu|$，所以$c_\infty \le a$，且$c_\infty \le a_0$。第2部分表明每个$c(\mu)$都是可容许的$a$，所以对所有$\mu$有$a_0 \le c(\mu)$，且$a_0 \le c_\infty$。
:::

::: solution exr:krel-sobolev-infinity
在极坐标中（@thm:cvar-polar），取$r = \gamma s / 2\pi$，
$$ \int_{\mathbb{R}^3} \frac{d\xi}{(4\pi^2 |\xi|^2 + \gamma^2)^2} = 4\pi \int_0^\infty \frac{r^2 \, dr}{(4\pi^2 r^2 + \gamma^2)^2} = \frac{4\pi}{8\pi^3 \gamma} \int_0^\infty \frac{s^2 \, ds}{(1 + s^2)^2} = \frac{1}{2\pi^2 \gamma} \cdot \frac{\pi}{4} = \frac{1}{8\pi\gamma} . $$
最后一个积分是$\frac{\pi}{4}$，由$s = \tan\theta$得出。对$u \in H^2(\mathbb{R}^3)$，柯西–施瓦茨不等式和普朗歇尔定理给出
$$ \lVert \hat u \rVert_1 = \int \frac{(4\pi^2 |\xi|^2 + \gamma^2) |\hat u|}{4\pi^2 |\xi|^2 + \gamma^2} \, d\xi \le \frac{\lVert \Delta u \rVert + \gamma^2 \lVert u \rVert}{\sqrt{8\pi\gamma}} . $$
所以$\hat u \in L^1$。由@thm:ftr-inversion，$u$几乎处处等于有界连续函数$\int \hat u(\xi) e^{2\pi i x \xi} \, d\xi$，且$\lVert u \rVert_\infty \le \lVert \hat u \rVert_1$。取$\gamma = 1/(8\pi a^2)$，使$(8\pi\gamma)^{-1/2} = a$。则$\gamma^{3/2} (8\pi)^{-1/2} = (8\pi)^{-2} a^{-3} = \frac{1}{64\pi^2 a^3}$，这是@eq:krel-sobolev-infinity。
:::

::: solution exr:krel-delta
*形式。* 由@prop:krel-delta之前的界，对每个$\varepsilon > 0$，$\beta(u) = \alpha |u(0)|^2$满足@eq:krel-form-bound，其中$a = |\alpha| \varepsilon$且$b = |\alpha| / 4\varepsilon$。取$\varepsilon < 1/|\alpha|$。在$H^1(\mathbb{R})$上的形式$\lVert u' \rVert^2$是$-\frac{d^2}{dx^2}$的闭形式，如@thm:krel-klmn之后对$n = 1$所示。所以$q_\alpha$是闭的，且下界为@thm:krel-klmn。

*算子。* 设$u \in D(H_\alpha)$且$f = H_\alpha u$，使得对一切$v \in H^1(\mathbb{R})$，$\int \bar v' u' + \alpha \bar v(0) u(0) = \int \bar v f$。对$v \in C_c^\infty(0, \infty)$，这表示$u'' = -f$在$(0, \infty)$上弱成立，所以$u|_{(0, \infty)} \in H^2(0, \infty)$，且在$(-\infty, 0)$上同样成立。对一般的$v \in H^1(\mathbb{R})$，在两条半轴上分别分部积分。函数$v$和$u'$在$\pm\infty$处趋于$0$，因为它们属于每条半轴的$H^1$，所以
$$ \int_{\mathbb{R}} \bar v' u' = -\bar v(0) \big( u'(0+) - u'(0-) \big) - \int_{\mathbb{R} \setminus \{0\}} \bar v u'' . $$
当$0$处$u'' = -f$时，该恒等式变为对一切$v$有$\bar v(0) \big( \alpha u(0) - u'(0+) + u'(0-) \big) = 0$，这就是跃变条件。反之，若$u$具有这些性质，同样的计算给出对一切$v \in H^1$有$q_\alpha(v, u) = \langle v, -u'' \rangle$，所以由@thm:qfrm-representation，$u \in D(H_\alpha)$且$H_\alpha u = -u''$（$0$处除外）。

*负特征值。* 设$H_\alpha u = -\kappa^2 u$，其中$\kappa > 0$且$u \ne 0$。在$0$处，$u'' = \kappa^2 u$，$L^2$中的解在$x > 0$时为$c_+ e^{-\kappa x}$，在$x < 0$时为$c_- e^{\kappa x}$。由于$u \in H^1$连续，故$c_+ = c_- = c \ne 0$，而跃变条件给出$-2\kappa c = \alpha c$。所以$\alpha < 0$且$\kappa = -\alpha/2$：唯一的负特征值是$-\frac{\alpha^2}{4}$，其特征函数@ex:krel-delta-bound-state，且该特征值是单重的。对于$\alpha \ge 0$，$\langle u, H_\alpha u \rangle = q_\alpha(u) \ge 0$，故$H_\alpha \ge 0$。
:::

::: solution exr:krel-hellmann-feynman
设$\beta, \beta_0 \in U$为实数，并记$\psi = \psi(\beta)$和$\psi_0 = \psi(\beta_0)$。两者都属于$D(A)$。由于$A + \beta_0 B$是自伴算子，且$E(\beta_0)$为实数，
$$ E(\beta) \langle \psi_0, \psi \rangle = \langle \psi_0, (A + \beta_0 B) \psi \rangle + (\beta - \beta_0) \langle \psi_0, B \psi \rangle = E(\beta_0) \langle \psi_0, \psi \rangle + (\beta - \beta_0) \langle \psi_0, B \psi \rangle . $$
除以$\beta - \beta_0$：
$$ \frac{E(\beta) - E(\beta_0)}{\beta - \beta_0} \langle \psi_0, \psi \rangle = \langle \psi_0, B \psi \rangle . $$
当$\beta \to \beta_0$时，$\psi \to \psi_0$在$\mathcal{H}$中。由@thm:krel-rellich后的注记，$\psi \to \psi_0$在$A + \beta_0 B$的图范数下成立，而该范数等价于$A$的范数，所以由@eq:krel-relative得$B \psi \to B \psi_0$。极限为$E'(\beta_0) \lVert \psi_0 \rVert^2 = \langle \psi_0, B \psi_0 \rangle$。
:::

::: solution exr:krel-strong-functions
设$\dot{\mathbb{R}} = \mathbb{R} \cup \{ \infty \}$，并设$\mathcal{A}$为$f \in C(\dot{\mathbb{R}})$的集合，即在$\mathbb{R}$上连续、在$\pm\infty$处有同一极限、且对每个$x$都满足$f(A_n) x \to f(A) x$的$f$。对有界Borel可测的$f, g$（@prop:ston-calculus-rules和@prop:spub-integral），我们用$\lVert f(A) \rVert \le \sup |f|$和$(fg)(A) = f(A) g(A)$表示。

$\mathcal{A}$包含常数，且对$z \notin \mathbb{R}$有$f_z(t) = (z - t)^{-1}$，因为$f_z(A_n) = R_n(z)$。它是线性空间，且$\overline{f_z} = f_{\bar z}$。对$f, g \in \mathcal{A}$，
$$ (fg)(A_n) x - (fg)(A) x = f(A_n) \big( g(A_n) x - g(A) x \big) + \big( f(A_n) - f(A) \big) g(A) x \to 0 , $$
因为$\lVert f(A_n) \rVert \le \sup |f|$。所以$\mathcal{A}$是对共轭封闭的代数。它在一致范数下封闭：如果$\sup |f_k - f| \to 0$，其中$f_k \in \mathcal{A}$，那么$\lVert f(A_n) x - f(A) x \rVert \le 2 \sup |f - f_k| \lVert x \rVert + \lVert f_k(A_n) x - f_k(A) x \rVert$。函数$f_i$分离$\dot{\mathbb{R}}$中的点，因为它在$\mathbb{R}$上是单射，在那里从不取$0$，并且在$\infty$处为$0$。$\mathcal{A}$处处不为零，因为它包含常数函数。由复 Stone-Weierstrass 定理（@thm:sw-complex），$\mathcal{A} = C(\dot{\mathbb{R}})$。这包含在无穷远处趋于零的连续函数。

设$f$有界且连续，$g_k(t) = g(t/k)$，其中$0 \le g \le 1$。则$f g_k$和$1 - g_k$都属于$C(\dot{\mathbb{R}})$，且
$$ f(A_n) x - f(A) x = \big( (f g_k)(A_n) x - (f g_k)(A) x \big) + f(A_n) (1 - g_k)(A_n) x - f(A) (1 - g_k)(A) x . $$
由控制收敛定理，$\lVert (1 - g_k)(A) x \rVert^2 = \int |1 - g_k|^2 \, d\mu_x \to 0$。给定$\varepsilon > 0$，取$k$使$\lVert (1 - g_k)(A) x \rVert < \varepsilon$。当$n$充分大时，$\lVert (1 - g_k)(A_n) x \rVert < 2\varepsilon$，且第一个括号内的项小于$\varepsilon$。所以当$n$充分大时，$\lVert f(A_n) x - f(A) x \rVert \le \varepsilon + 3 \sup |f| \, \varepsilon$。
:::

::: solution exr:krel-bender-wu
对$\psi = e^{-x^2/2} P$，$\psi'' = e^{-x^2/2} (P'' - 2x P' + (x^2 - 1) P)$，所以$(-\frac{d^2}{dx^2} + x^2 + \beta x^4) \psi = e^{-x^2/2} (L P + P + \beta x^4 P)$。将$P = \sum_k \beta^k P_k$和$E(\beta) = \sum_j E_j \beta^j$（其中$E_0 = 1$）代入$H(\beta) \psi = E(\beta) \psi$。$\beta^k$阶的各给出$L P_k + P_k + x^4 P_{k-1} = \sum_{j=0}^{k} E_j P_{k-j}$，而$j = 0$项抵消$P_k$。这就是@eq:krel-bender-wu-recursion，且$L x^{2m} = -2m(2m - 1) x^{2m-2} + 2x \cdot 2m x^{2m-1}$。

*1阶。* $L P_1 = E_1 - x^4$，其中$P_1 = c_1 x^2 + c_2 x^4$，且$L P_1 = 8 c_2 x^4 + (4 c_1 - 12 c_2) x^2 - 2 c_1$。所以$c_2 = -\frac18$、$c_1 = 3 c_2 = -\frac38$，以及$E_1 = -2 c_1 = \frac34$：
$$ P_1 = -\frac38 x^2 - \frac18 x^4 . $$

*2阶。* 右边是$E_1 P_1 - x^4 P_1 + E_2 = -\frac{9}{32} x^2 - \frac{3}{32} x^4 + \frac38 x^6 + \frac18 x^8 + E_2$。从$m = 4$起逐项向下，$16 c_4 = \frac18$、$12 c_3 - 56 c_4 = \frac38$、$8 c_2 - 30 c_3 = -\frac{3}{32}$和$4 c_1 - 12 c_2 = -\frac{9}{32}$给出$c_4 = \frac{1}{128}$、$c_3 = \frac{13}{192}$、$c_2 = \frac{31}{128}$和$c_1 = \frac{21}{32}$。所以$E_2 = -2 c_1 = -\frac{21}{16}$。

*3阶。* 右边$E_1 P_2 + E_2 P_1 - x^4 P_2 + E_3$有$r_0 = 0$，且
$$ r_1 = \tfrac{63}{64} , \quad r_2 = \tfrac{177}{512} , \quad r_3 = -\tfrac{155}{256} , \quad r_4 = -\tfrac{121}{512} , \quad r_5 = -\tfrac{13}{192} , \quad r_6 = -\tfrac{1}{128} . $$
递推式$c_m = (r_m + (2m + 2)(2m + 1) c_{m+1})/(4m)$给出$c_6 = -\frac{1}{3072}$、$c_5 = -\frac{17}{3072}$、$c_4 = -\frac{47}{1024}$、$c_3 = -\frac{271}{1024}$、$c_2 = -\frac{243}{256}$和$c_1 = -\frac{333}{128}$。所以$E_3 = -2 c_1 = \frac{333}{64}$，如@eq:krel-anharmonic-series所示。
:::

::: solution exr:krel-linear-exact
$x^2 + \beta x = (x + \frac\beta2)^2 - \frac{\beta^2}{4}$。设$(W f)(x) = f(x + \frac\beta2)$，它是一个酉算子，把$C_c^\infty(\mathbb{R})$映到自身，并与$\frac{d}{dx}$交换。在$C_c^\infty$上，$W H_{osc} W^{-1} = -\frac{d^2}{dx^2} + (x + \frac\beta2)^2 = H_{osc} + \beta x + \frac{\beta^2}{4}$。两边在$C_c^\infty$上都本质自伴：左边是因为$W$把$H_{osc}$的核心$C_c^\infty$映到自身，右边则由@thm:krel-kato-rellich的第2部分和@ex:krel-oscillator-x得到。所以它们的闭包相同，且$H_{osc} + \beta x = W H_{osc} W^{-1} - \frac{\beta^2}{4}$。特征值为$2n + 1 - \frac{\beta^2}{4}$，特征向量为$W g_n = g_n(\cdot + \frac\beta2)$。对于$n = 0$，$E(\beta) = 1 - \frac{\beta^2}{4}$：如同@exr:krel-linear-series中那样，$E_1 = 0$和$E_2 = -\frac14$，且对$k \ge 3$有$E_k = 0$。
:::

::: solution exr:krel-power
设 $V = |x|^{-p}$、$V_1 = V \chi_{\{|x| < 1\}}$ 和 $V_2 = V - V_1$，其被 $1$ 所包围。在极坐标下，$\lVert V_1 \rVert_2^2 = 4\pi \int_0^1 r^{2 - 2p} \, dr$，其值恰好在 $p < \frac32$ 时为有限值。对于 $p \ge \frac32$ 并无拆分：若 $V = W_1 + W_2$ 且满足 $\lVert W_2 \rVert_\infty = M$，则在区域 $V \ge 2M$ 内有 $|W_1| \ge V - M \ge \frac12 V$，而 $\int V^2$ 在围绕 $0$ 的每一个球内发散。因此，$|x|^{-p} \in L^2 + L^\infty$ 恰好在 $0 < p < \frac32$ 时成立。

对于这些$p$和每个实数$c$，@thm:krel-kato指出：$-\Delta + c |x|^{-p}$在$H^2(\mathbb{R}^3)$上自伴，在$C_c^\infty(\mathbb{R}^3)$上本质自伴，且有下界，这对$c$的两种符号都成立。情形$p = 2$不在这个范围内。@ex:krel-inverse-square用二次型处理它：当$c < \frac14$时，吸引势$-c/|x|^2$给出一个型之和；当$c > \frac14$时，该型无下界。相对界和KLMN条件只看到势的大小。它的符号通过型的下界起作用：排斥势$c/|x|^2$在$c > 0$时具有正的型，由@exr:qfrm-form-sum，它可以加到$-\Delta$的型上，对每个$c$都成立。
:::

::: solution exr:krel-half-line
对$u \in C_c^\infty(0, \infty)$，分部积分得$\int_0^\infty x^{-1} (|u|^2)' \, dx = \int_0^\infty x^{-2} |u|^2 \, dx$，无边界项。所以
$$ 0 \le \int_0^\infty \Big| u' - \frac{u}{2x} \Big|^2 dx = \int_0^\infty |u'|^2 + \frac14 \int_0^\infty \frac{|u|^2}{x^2} - \frac12 \int_0^\infty \frac{|u|^2}{x^2} , $$
这就是不等式。对于$c \le \frac14$，它给出$\langle u, (-\frac{d^2}{dx^2} - \frac{c}{x^2}) u \rangle = \lVert u' \rVert^2 - c \int |u|^2 x^{-2} \ge \min(1, 1 - 4c) \lVert u' \rVert^2 \ge 0$。

对$c > \frac14$，取$\varphi(x) = x^{1/2 + \varepsilon} (1 - x)$，在$(0, 1)$上，在别处$\varphi = 0$。如同@thm:krel-hardy的证明，$\int \varphi^2 x^{-2} = 1/(\varepsilon (2\varepsilon + 1)(2\varepsilon + 2))$和$\int \varphi'^2 = (\frac12 + \varepsilon)^2 / 2\varepsilon$加上一个有界项，所以比值趋于$\frac14$。当$\varepsilon$很小时，$\lVert \varphi' \rVert^2 < c \int \varphi^2 x^{-2}$。在$0$和$1$附近截断$\varphi$并光滑化它，由上面证明的不等式，两个积分改变很小，所以某个$u \in C_c^\infty(0, \infty)$满足$\lVert u' \rVert^2 - c \int |u|^2 x^{-2} < 0$。对$u_\lambda(x) = u(\lambda x)$，两个积分都乘以$\lambda$，而$\lVert u_\lambda \rVert^2$乘以$\lambda^{-1}$，所以商$\lVert u_\lambda \rVert^2$乘以$\lambda^2$，并趋于$-\infty$。

取$q = -c/x^2$，@eq:sadj-inverse-square-exponents变为$a_\pm = \frac12 \pm \sqrt{\frac14 - c}$，即$-u'' - c u / x^2 = 0$的解$x^a$的指数。它们恰好当$c \le \frac14$时为实数。对$c > \frac14$，解为$x^{1/2} \cos(\kappa \log x)$和$x^{1/2} \sin(\kappa \log x)$，其中$\kappa = \sqrt{c - \frac14}$，它们在$0$附近无穷多次振荡。这是同一个临界值。
:::

::: solution exr:krel-strong-not-spectrum
$R_n(z)$是乘以$(z - x/n)^{-1}$，它对每个$x$趋于$z^{-1}$，且被$1/|\operatorname{Im} z|$所界。由控制收敛，对每个$f \in L^2$有$R_n(z) f \to z^{-1} f = R(z) f$，所以$A_n \to 0$在强预解式意义下成立。$x/n$的本质值域是$\mathbb{R}$，所以$\sigma(A_n) = \mathbb{R}$，而$\sigma(0) = \{ 0 \}$。第1部分成立：$0 \in \sigma(A_n)$。第2部分不成立：$1 \notin \sigma(A)$，但对所有$n$有$1 \in \sigma(A_n)$。事实上，收敛不是范数收敛：$\lVert R_n(i) - R(i) \rVert = \sup_x |(i - x/n)^{-1} + i| = \sup_s |s| / \sqrt{1 + s^2} = 1$。
:::

::: solution exr:krel-atoms
*一个核项。* 由@thm:krel-kato，对每个$a > 0$存在$b$，使$\lVert V u \rVert \le a \lVert \Delta u \rVert + b \lVert u \rVert$对$V = -Z/|x|$和$u \in H^2(\mathbb{R}^3)$成立。设$u \in C_c^\infty(\mathbb{R}^{3N})$，并用$x'$表示除$x_j$外的变量。把该界用于$u(\cdot, x')$，并对$x'$取$L^2$范数，用闵可夫斯基不等式，得
$$ \lVert V(x_j) u \rVert \le a \lVert \Delta_j u \rVert + b \lVert u \rVert \le a \lVert \Delta u \rVert + b \lVert u \rVert , $$
因为$\Delta_j$和$\Delta$是乘子$4\pi^2 |\xi_j|^2 \le 4\pi^2 |\xi|^2$。

*一个相互作用项。* 正交变量变换$y = (x_j - x_k)/\sqrt2$、$w = (x_j + x_k)/\sqrt2$（其他变量固定）保持$L^2$范数，并与$\Delta$交换。在新变量下，$|x_j - x_k|^{-1} = (\sqrt2 |y|)^{-1}$，这是变量$y$中的一个第一类势。所以它的相对界也是$0$。

*和.* 这些项的有限和 $V$ 对每一个 $a > 0$ 都满足 @eq:krel-relative，这是由三角不等式得到的。通过 @sec:krel-relative 的闭包论证，以 $-\Delta$ 在 $H^2(\mathbb{R}^{3N})$（@prop:ubd-laplacian-core）上的核心 $C_c^\infty(\mathbb{R}^{3N})$ 为依据，该界在 $H^2(\mathbb{R}^{3N})$ 上成立。$V$ 是实数，因此 $M_V$ 是对称的。@thm:krel-kato-rellich 表明 $H$ 在 $H^2(\mathbb{R}^{3N})$ 上自伴，在 $C_c^\infty(\mathbb{R}^{3N})$ 上本质自伴，且有下界。
:::

::: solution exr:krel-divergence
1. 比例 $E_{k+1}/E_k$ 为 $-1.75$、$-3.96$、$-5.80$、$-7.42$（对应 $k = 1, \ldots, 4$），而 $-2.25$、$-3.75$、$-5.25$、$-6.75$ 则与之相对。两者的商在 $k = 10$ 处为 $1.024$，在 $k = 20$ 处为 $1.0041$，在 $k = 29$ 处为 $1.0018$，并趋于 $1$。方程 @eq:krel-bender-wu 的右端在 $k + 1$ 与 $k$ 情形下的比值恰好为 $-\frac32 (k + \frac12)$，依据 $\Gamma(k + \frac32) = (k + \frac12) \Gamma(k + \frac12)$。
2. 由@eq:krel-bender-wu可知，对每一个$\beta \ne 0$，$|E_{k+1} \beta^{k+1}| / |E_k \beta^k| \approx \frac32 (k + \frac12) |\beta| \to \infty$成立。因此各项不趋于$0$，该级数对每一个$\beta \ne 0$都发散。
3. 由$y = x - t$、$\lVert u_t' \rVert^2 = \lVert g_0' \rVert^2 = \frac12$和$\lVert x u_t \rVert^2 = \int (y + t)^2 g_0^2 \, dy = \frac12 + t^2$，由于$g_0^2$的奇数矩为零。也满足$\lVert x^2 u_t \rVert^2 = \int (y + t)^4 g_0^2 \, dy = \frac34 + 6 t^2 \cdot \frac12 + t^4$。由此得到该公式。对于$\beta < 0$，项$\beta t^4$占优，因为$t \to \infty$，且$\lVert u_t \rVert = 1$，所以形式无下界。
:::

::: solution exr:krel-ground-states
利用$60$函数，网格上的$E(\beta)$值与$80$函数的值在$9 \cdot 10^{-15}$上一致。例如$E(0.1) = 1.0652855095437$、$E(0.2) = 1.1182926543670$、$E(0.5) = 1.2418540596515$和$E(1) = 1.3923516415303$。阶数为$1$、$2$和$3$的部分和，在$10^{-3}$范围内保持与$E(\beta)$一致，直到$\beta = 0.02$、$0.06$和$0.08$，首次出现误差在$\beta = 0.04$、$0.08$和$0.10$。在$\beta = 0.1$处，误差分别为$9.7 \cdot 10^{-3}$、$3.4 \cdot 10^{-3}$和$1.8 \cdot 10^{-3}$。每一更高阶的函数略微扩展了有效范围，但在$\beta = 1$处，误差变为$0.36$、$0.95$和$4.2$，且随阶数增长而增大。
:::

::: solution exr:krel-lean-step
`Real.le_sqrt` 将 $x \le \sqrt{s}$ 转化为 $x^2 \le s$，对 $x \ge 0$ 和 $s \ge 0$ 适用。由 `nlinarith`，结合 $S = \sqrt{x^2 + \mu^2 y^2}$，可得两个界 $x \le S$ 和 $\mu y \le S$。随后得到 $a x + b y = a x + \frac{b}{\mu} (\mu y) \le a S + \frac{b}{\mu} S$。

```lean
import Mathlib

/-- The real step of part 1: `a x + b y ≤ (a + b / μ) √(x² + μ² y²)`. -/
theorem relative_step (a b x y μ : ℝ) (ha : 0 ≤ a) (hb : 0 ≤ b) (hx : 0 ≤ x)
    (hy : 0 ≤ y) (hμ : 0 < μ) :
    a * x + b * y ≤ (a + b / μ) * Real.sqrt (x ^ 2 + μ ^ 2 * y ^ 2) := by
  have hs : 0 ≤ x ^ 2 + μ ^ 2 * y ^ 2 := by positivity
  have h1 : x ≤ Real.sqrt (x ^ 2 + μ ^ 2 * y ^ 2) :=
    (Real.le_sqrt hx hs).2 (by nlinarith [sq_nonneg (μ * y)])
  have h2 : μ * y ≤ Real.sqrt (x ^ 2 + μ ^ 2 * y ^ 2) :=
    (Real.le_sqrt (mul_nonneg hμ.le hy) hs).2 (by nlinarith [sq_nonneg x])
  have h3 : b / μ * (μ * y) = b * y := by
    rw [div_mul_eq_mul_div, mul_comm μ y, ← mul_assoc, mul_div_assoc, div_self hμ.ne', mul_one]
  have hbm : 0 ≤ b / μ := div_nonneg hb hμ.le
  rw [← h3, add_mul]
  nlinarith [mul_le_mul_of_nonneg_left h1 ha, mul_le_mul_of_nonneg_left h2 hbm]
```

对 $u \in D(A)$，令 $x = \lVert A u \rVert$ 和 $y = \lVert u \rVert$。由 @eq:krel-relative 和该定理可得 $\lVert B u \rVert \le a x + b y \le (a + b/\mu) \sqrt{x^2 + \mu^2 y^2}$，并且由 @eq:krel-pythagoras 可得平方根为 $\lVert (A - i\mu) u \rVert$。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
