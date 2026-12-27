---
title: 答案与解法
---

## 自我检测

::: answer chk:ubd-opening
1. 取$f(x) = e^{-x^2/2}$，则$P f = -i f' = i x f$，所以$Q P f = i x^2 f$，而$P Q f = -i (x f)' = -i f + i x^2 f$。两者之差是$-i f$。
2. 在不等式$\lVert P Q^n - Q^n P \rVert \le 2 \lVert P \rVert \lVert Q \rVert \lVert Q^{n-1} \rVert$中，需要各范数有限；在乘积$P Q^n$和$Q^n P$中，则需要$P$和$Q$在整个空间上有定义。
3. $B = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$，所以$Q_2 = \frac{1}{\sqrt 2} \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$P_2 = \frac{i}{\sqrt 2} \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。于是$P_2 Q_2 = \frac i2 \operatorname{diag}(-1, 1)$和$Q_2 P_2 = \frac i2 \operatorname{diag}(1, -1)$，而$P_2 Q_2 - Q_2 P_2 = -i \operatorname{diag}(1, -1)$，这与取$m = 2$时的公式一致。
:::

::: answer chk:ubd-domains
1. $\Gamma(A) \subseteq \Gamma(B)$表明每个$x \in D(A)$都满足$(x, A x) \in \Gamma(B)$，即$x \in D(B)$且$B x = A x$。这正是$A \subset B$。
2. 对$s > \frac14$，$(1 + x^2)^{-s}$属于$L^2(\mathbb{R})$；而$x (1 + x^2)^{-s}$在无穷远处表现得像$|x|^{1 - 2s}$，当$s > \frac34$时它是平方可积的。所以答案是$s > \frac34$。
3. $\sqrt x$在$[0, 1]$上是绝对连续的，但其导数$\frac{1}{2\sqrt x}$不属于$L^2(0, 1)$，所以$\sqrt x \notin H^1(0, 1)$。函数$x^{3/4}$的导数是$\frac34 x^{-1/4}$，其平方$\frac{9}{16} x^{-1/2}$可积，所以$x^{3/4} \in H^1(0, 1)$。
:::

::: answer chk:ubd-closed
1. $\ker A$是$\Gamma(A)$在连续映射$x \mapsto (x, 0)$下的原像。值域不必是闭集：$M_x$在$L^2(0, 1)$上是有界的，因此是闭集，其值域稠密但不包含$1$，因为$1/x \notin L^2$。
2. $\lVert e^x \rVert_{A_{max}}^2 = \int_0^1 e^{2x} \, dx + \int_0^1 e^{2x} \, dx = e^2 - 1$，所以图形范数是$\sqrt{e^2 - 1} \approx 2.53$。
:::

::: answer chk:ubd-closable
1. 不是。如果$A$是闭的，那么$\overline{A} = A$。
2. 闭包中包含$(0, h)$和$(0, 0)$这两对有序元素，它们的第一坐标相同。
3. 是的。设$f \in D(M_x)$。由控制收敛定理，$\mathbf{1}_{[-R, R]} f \to f$按图形范数收敛。对在$[-R, R]$之外为零的$f$，仿照@prop:ftr-schwartz-dense的方法作磨光，取半径小于$1$：这样得到在$[-R - 1, R + 1]$之外为零的$\varphi_n \in C_c^\infty$，满足$\varphi_n \to f$属于$L^2$，并且$\lVert x (\varphi_n - f) \rVert \le (R + 1) \lVert \varphi_n - f \rVert \to 0$。
:::

::: answer chk:ubd-spectrum
1. 不可闭的算子不是闭算子，所以由@prop:ubd-not-closed得$\sigma(A) = \mathbb{C}$。
2. $R(z)$是$z - A$从$D(A)$到$\mathcal{H}$的双射的逆，因此它是$\mathcal{H}$到$D(A)$的双射。
3. 对每个$z$，$z - (A_0 + 5) = (z - 5) - A_0$都是$D(A_0)$到$L^2$的双射，因为$\sigma(A_0) = \varnothing$。所以$\sigma(A_0 + 5) = \varnothing$。
:::

::: answer chk:ubd-multiplication
1. $g$在长度为$1$的区间上分别取$0, 1, 2$。因此$\sigma(M_g) = \{ 0, 1, 2 \}$，每个点都是特征值，对应的特征空间是$L^2$，维数为无穷。
2. $0$属于本质值域$[0, 1]$，所以$0 \in \sigma(M_x)$。它不是特征值，因为$\{ x = 0 \}$是零测集。
3. 不能。$g(x) = x$在$(0, 1)$上的谱为$\operatorname{Re} g > 0$，且$0 \in \sigma(M_g) = [0, 1]$。此时预解式$1/(0 - g)$将是无界的。
:::

::: answer chk:ubd-algebra
1. $(x_n, (A + 3i) x_n)$收敛当且仅当$(x_n, A x_n)$收敛，且两者的极限相对应。因此$\Gamma(A + 3i)$是闭算子，其图为$\Gamma(A)$。
2. 不是。常数$1$同时属于两个定义域，其导数为$0$。
3. $D(A_0 T) = \{ x : 0 \in D(A_0) \} = L^2(0, 1)$，且在整个$L^2(0, 1)$上$A_0 T = 0$。
:::

::: answer chk:ubd-computing
1. 矩阵的特征多项式在$\mathbb{C}$中有根。对$A_0$则不存在这样的多项式，并且对每个$z$，$z - A_0$都可逆。
2. $\lambda_k = 4 (1 - i^k)$，即$0$、$4 - 4i$、$8$和$4 + 4i$。
3. 它们位于以$N$为圆心、半径为$N e^{1/N}$的圆上。对固定的$k$，$\lambda_k = N (1 - e^{(1 + 2\pi i k)/N}) \to -1 - 2 \pi i k$，因此它们趋近于$-1 + 2 \pi i \mathbb{Z}$。这就是@exr:ubd-boundary-spectrum上算子$A_e$的谱，即满足$u(0) = e \, u(1)$的导数算子。
:::

## 解法

::: solution exr:ubd-one-over-x
$\int_0^1 x^{2s - 2} \, dx$有限，当且仅当$2s - 2 > -1$，即$s > \frac12$。如果在$(0, \delta)$上$f = 0$，那么$|f(x)/x| \le |f(x)|/\delta$，所以$f/x \in L^2$。函数$1/x$不属于$L^2(0, 1)$，因此$1 \notin D(M_g)$。由@prop:ubd-multiplication-dense知$D(M_g)$是稠密的，但它不等于整个$L^2$，所以不是闭的。
:::

::: solution exr:ubd-c1-not-closed
由于$\sqrt{t^2 + \varepsilon^2} - |t| \le \varepsilon$，$u_n \to u = |x - \frac12|$一致成立。导数$u_n'(x) = (x - \frac12) / \sqrt{(x - \frac12)^2 + n^{-2}}$的绝对值不超过$1$，且当$x \ne \frac12$时趋于$\operatorname{sgn}(x - \frac12)$，因此由控制收敛定理，它们在$L^2$中收敛。极限$u$不属于$C^1[0, 1]$，所以$B$不是闭的。它是可闭的，因为$B \subset A_{max}$且$A_{max}$是闭的。事实上$\overline{B} = A_{max}$：用连续函数$v_n$逼近$u'$，再积分。
:::

::: solution exr:ubd-graph-norm-h2
由普朗歇尔定理，结合$t = \xi^2$、$\lVert u \rVert_A^2 = \int (1 + 16 \pi^4 t^2) |\hat u|^2 \, d\xi$和$\lVert u \rVert_{H^2}^2 = \int (1 + t)^2 |\hat u|^2 \, d\xi$。设$r(t) = (1 + 16 \pi^4 t^2)/(1 + t)^2$。其导数的符号为$16 \pi^4 t - 1$，因此最小值为$r(t_0) = 16\pi^4/(1 + 16\pi^4)$，出现在$t_0 = 1/(16 \pi^4)$，上确界为$\lim_{t \to \infty} r(t) = 16 \pi^4 > r(0)$。两者都是最优的：取$\hat u$集中在$|\xi| = \sqrt{t_0}$附近，或集中在大的$|\xi|$附近。
:::

::: solution exr:ubd-rationals-range
$\mathbf{1}_{\mathbb{Q}} = 0$几乎处处成立，因此它的本质值域就是$0$的本质值域，即$\{ 0 \}$。其乘法算子为$0$，谱为$\{ 0 \}$。对于第二部分，对每个$\varepsilon$，$\{ |g - z| < \varepsilon \} \supseteq \{ g = z \}$都具有正测度。
:::

::: solution exr:ubd-closed-inverse
$\Gamma(A^{-1})$ 是 $\Gamma(A)$ 在等距同构 $(x, y) \mapsto (y, x)$ 下的像，该等距同构作用于 $\mathcal{H} \oplus \mathcal{H}$，因此它是闭的。如果 $\operatorname{ran} A$ 是闭的，它就是希尔伯特空间，而 $A$ 是希尔伯特空间 $(D(A), \lVert \cdot \rVert_A)$ 到它之上（即 @prop:ubd-closed-graph-norm）的有界双射。由 @thm:omap-bounded-inverse，其逆也是有界的，所以有 $\lVert x \rVert \le \lVert x \rVert_A \le C \lVert A x \rVert$。这涵盖了 $\operatorname{ran} A = \mathcal{H}$。例：在 $\ell^2$ 上令 $A e_k = k e_{k+1}$，其中 $D(A) = \{ x : \sum k^2 |x_k|^2 < \infty \}$。它是闭的，因为 $A = S M$，其中 $M$ 是闭对角算子 $M e_k = k e_k$，而 $S$ 是等距右移算子。它的值域是 $\{ y : y_1 = 0 \}$，且 $A^{-1} y = \sum_k y_{k+1} e_k / k$ 的范数为 $1$。
:::

::: solution exr:ubd-closed-sum
$\lVert \Phi(x, y) \rVert \le (1 + \lVert T \rVert) \lVert (x, y) \rVert$，且$\Phi^{-1}(x, y) = (x, y - T x)$以相同方式有界。根据定义$\Phi(\Gamma(A)) = \{ (x, A x + T x) : x \in D(A) \} = \Gamma(A + T)$。同胚把闭集映为闭集，把闭包映为闭包。若$A$可闭，则$\overline{\Gamma(A + T)} = \Phi(\overline{\Gamma(A)}) = \Phi(\Gamma(\overline{A})) = \Gamma(\overline{A} + T)$是一个图，因此$A + T$可闭，其闭包为$\overline{A} + T$。关于范数，有$\lVert x \rVert_{A + T}^2 \le \lVert x \rVert^2 + 2 \lVert A x \rVert^2 + 2 \lVert T \rVert^2 \lVert x \rVert^2 \le (2 + 2 \lVert T \rVert^2) \lVert x \rVert_A^2$，反向不等式由$A = (A + T) + (-T)$得出。
:::

::: solution exr:ubd-closure-cc
$A_{00}$是闭算子，理由同@ex:ubd-derivative-closed：点值在图范数下收敛，因此$u_n(0) = u_n(1) = 0$可以取极限。由于$A_c \subset A_{00}$，故$\overline{A_c} \subset A_{00}$。反之，设$u \in D(A_{00})$且$w = u'$，则$\int_0^1 w = u(1) - u(0) = 0$。由@ex:ubd-dense-domains可知存在$\psi_n \in C_c^\infty(0, 1)$，使得$\psi_n \to w$在$L^2$中成立。固定$\theta \in C_c^\infty(0, 1)$，满足$\int \theta = 1$，并令$\varphi_n = \psi_n - (\int \psi_n) \theta$。由于$\int \psi_n \to \int w = 0$，故$\varphi_n \to w$在$L^2$中成立，且$\int \varphi_n = 0$。令$v_n(x) = \int_0^x \varphi_n$。它光滑，在$0$附近为零，在$1$附近等于$\int_0^1 \varphi_n = 0$，所以$v_n \in C_c^\infty(0, 1)$。于是$v_n' = \varphi_n \to u'$，且$|v_n - u| \le \lVert \varphi_n - w \rVert_1 \to 0$一致成立。因此$(u, u') \in \overline{\Gamma(A_c)}$。
:::

::: solution exr:ubd-boundary-spectrum
$A_\alpha$是闭算子，理由同@ex:ubd-derivative-closed，因为点值收敛。若$(z - A_\alpha) u = 0$，则$u = c e^{z x}$，且条件给出$c = \alpha c e^z$。因此，$z$是特征值当且仅当$\alpha e^z = 1$成立。设$\alpha e^z \ne 1$，并设$R_0$为$A_0$在@eq:ubd-volterra-resolvent处的预解式。方程$(z - A_{max}) u = f$的解为$u = R_0 f + c e^{z x}$，其中$u(0) = c$且$u(1) = (R_0 f)(1) + c e^z$。条件$u(0) = \alpha u(1)$恰对一个$c$成立：
$$ R(z) f = R_0 f + \frac{\alpha (R_0 f)(1)}{1 - \alpha e^z} \, e^{z x} . $$
所以$z - A_\alpha$是双射，且$z \in \rho(A_\alpha)$。当$\alpha \to 0$时，谱的实部$-\log |\alpha|$趋于$+\infty$，条件趋于$u(0) = 0$，从而得到$A_0$，其谱为空。当$|\alpha| \to \infty$时，谱移至$-\infty$，条件趋于$u(1) = 0$。该算子的谱也为空，由@prop:ubd-spectrum-examples第1部分的论证可知，只需将$\int_x^1$换成$\int_0^x$。
:::

::: solution exr:ubd-square-domain
由魏尔斯特拉斯定理（@thm:sw-weierstrass），多项式在最大范数下稠密于$C[0, 1]$；又$C[0, 1]$在$L^2(0, 1)$中稠密，因此$D$稠密。若$e^x p = 0$，则$p = 0$。现在$p \in D(A^2)$意味着对某个多项式$q$，有$e^x p = q$成立。两边都由在$\mathbb{R}$上收敛的幂级数给出，且在$(0, 1)$上相等，因此在$\mathbb{R}$上也相等。若$p \ne 0$，则对充分大的$x$有$|q(x)/p(x)| = e^x$，这不可能成立，因为$e^x$的增长速度比任何有理函数都快。因此$D(A^2) = \{ 0 \}$。算子$A$是有界乘法算子$M_{e^x}$（作用在$L^2(0, 1)$上）限制在$D$上的结果，因此它可闭，且$\overline{A} = M_{e^x}$，并有$D(\overline{A}^2) = L^2(0, 1)$。
:::

::: hint exr:ubd-closable-graph
如果$(x, y)$和$(x, y')$属于同一个子空间$G$，则$(0, y - y') \in G$成立。因此，$G$是图当且仅当它与$\{ 0 \} \oplus \mathcal{H}$的交只有$0$。如果$B$是$A$的闭延拓，则$\overline{\Gamma(A)} \subseteq \Gamma(B)$，且它与$\{ 0 \} \oplus \mathcal{H}$的交只有$0$。反之，如果$\overline{\Gamma(A)}$是图，则其算子是闭算子，并且延拓$A$。
:::

::: hint exr:ubd-given-spectrum
对于$K = \varnothing$，取$A_0$。否则，设$z_1, z_2, \dots$是一个序列，其值集是$K$的稠密子集；并设$A$为$\ell^2$上的对角算子$A e_n = z_n e_n$，满足$D(A) = \{ x : \sum |z_n x_n|^2 < \infty \}$。这是$\mathbb{N}$上带计数测度的乘法算子$M_g$，其中$g(n) = z_n$。每个集合$\{ n \}$的测度都是$1$，因此本质值域是$\{ z_n \}$的闭包，即$K$，并且每个$z_n$都是特征值。
:::

::: hint exr:ubd-resolvent-norm
1. 令$z = a + i b$，则$R(z) = U R(a) U^{-1}$，其中$U$是乘以$e^{i b x}$的乘法算子。
2. $R(a)^* g(x) = -\int_x^1 e^{a (s - x)} g(s) \, ds$与$u = R(a) f$及$v = R(a)^* u = \mu f$结合，可得$u' = a u - v/\mu$、$u(0) = 0$、$v' + a v = u$和$v(1) = 0$。对第三个方程求导，并利用第一个方程。
3. $R(a)$有有界核，因此$R(a)^* R(a)$是紧算子且自伴，而$\lVert R(a) \rVert^2$是它的最大特征值。对于$a^2 - 1/\mu = \kappa^2 > 0$，解为$v = \sinh(\kappa (1 - x))$，在$0$处的条件为$\tanh \kappa = \kappa / a$，该条件仅在$a > 1$时有正根。对于$a^2 - 1/\mu = -k^2$，解为$v = \sin(k (1 - x))$且$a \sin k = k \cos k$，由此得到更小的$\mu = 1/(a^2 + k^2)$。在$a = 1$处，$v = 1 - x$且$\mu = 1$。数值上，当$\operatorname{Re} z = 2$时$\lVert R(z) \rVert = 1.73358$；当$\operatorname{Re} z = 3$时$3.30520$。
4. 写$\kappa = a - \delta$。然后$\tanh \kappa = 1 - 2 e^{-2\kappa} + \cdots = 1 - \delta / a$得到$\delta \approx 2 a e^{-2a}$，且$a^2 - \kappa^2 \approx 2 a \delta \approx 4 a^2 e^{-2a}$。
:::

::: hint exr:ubd-wielandt-banach
1. @thm:ubd-wielandt的证明只用到范数不等式$\lVert x y \rVert \le \lVert x \rVert \lVert y \rVert$和单位元，因此它在$\mathcal{A}$中逐字成立；其中$Q = x$和$P = y$至多相差$c$的符号。
2. 将$x$替换为$x / \lambda$。
3. $\operatorname{tr}(x y) = \operatorname{tr}(y x)$，而$\operatorname{tr} 1 = n \ne 0$。在$\ell^2$上，恒等式没有有限迹，而且迹并不对所有有界算子有定义。
:::

::: hint exr:ubd-sum-not-closable
1. 对$x \in (0, \delta)$中的$u(0) = u(x) - \int_0^x u'$取平均，并在$(0, \delta)$上使用柯西-施瓦茨不等式。
2. 选取$\delta$，使$\lVert h \rVert \delta^{1/2} \le \frac12$成立。于是$\lVert N u \rVert \le \frac12 \lVert u' \rVert + C \lVert u \rVert$，所以$A_{max}$和$A_{max} + N$的图范数在$H^1(0, 1)$上等价，从而@prop:ubd-closed-graph-norm适用。
3. 在$H^1(0, 1)$上$A + B = N$。帐篷函数$u_n(x) = \max(0, 1 - n x)$属于$H^1(0, 1)$，在$L^2$中趋于$0$，且满足$N u_n = h$。
:::

::: hint exr:ubd-von-neumann
1. 若$g \mapsto \langle f, x g \rangle$有界，则瑞斯表示给出$k$，其中$\langle f, x g \rangle = \langle k, g \rangle$对$g \in D(M_x)$成立。用$g = \mathbf{1}_{[-n, n]} \varphi$检验，可得在每个$[-n, n]$上成立$x f = k$。
2. $U$是等距变换，因此$(x_n, U A x_n)$收敛当且仅当$(x_n, A x_n)$收敛。并且$\langle y, U A x \rangle = \langle U^* y, A x \rangle$。
3. 这是文献[@vonneumann1929b]中的定理 18（Satz 18）。存在这样的$U$，使得$D(T) \cap D(T^*) = D(A) \cap U D(A) = \{ 0 \}$。
:::

::: hint exr:ubd-wintner
1. 展开$(1 - Q P)(1 + Q (1 - P Q)^{-1} P)$，并将$Q P Q (1 - PQ)^{-1} P$与$Q (1 - PQ)^{-1} P$合并。对于$z \ne 0$，$z - P Q = z (1 - (P/z) Q)$。
2. $z - P Q = (z - c) - Q P$设$K = \sigma(Q P)$，因此$(K + c) \cup \{ 0 \} = K \cup \{ 0 \}$。取$z \in K$中最大的$\operatorname{Re}(z \bar c)$和$w \in K$中最小的。则$z + c \in K \cup \{ 0 \}$导致$z = -c$，而$w - c \in K$或$w = 0$导致$w = 0$。但$\operatorname{Re}(-c \bar c) < 0$。
:::

::: solution exr:ubd-difference-compute
1. 这些距离分别是$2.42541$、$0.30834$、$0.03855$，而$2\pi^2/N$对应的三个距离是$2.46740$、$0.30843$、$0.03855$。该比值趋于$1$，正如@eq:ubd-periodic-error所预测的。
2. 当$\alpha = 0$时，根$r$为$0$，且每个$\lambda_k$都等于$N$。当$\alpha = 10^{-16}$且$N = 32$时，所有$32$个特征值到$32$的距离均为$32 \cdot 10^{-1/2} = 10.119$。
3. 这些范数是$0.677372$、$0.641609$、$0.637242$。它们到$2/\pi = 0.636620$的距离分别是$4.08$、$0.499$、$0.0622$倍的$10^{-2}$，而$1/(N\pi)$对应$3.98$、$0.497$、$0.0622$倍的$10^{-2}$。该范数从上方以速率$1/(N \pi)$趋于$2/\pi$。
:::

::: solution exr:ubd-lean-closable
闭包就是闭延拓。逆命题用到：可闭算子下方的算子也可闭。

```lean
import Mathlib.Topology.Algebra.Module.LinearPMap
import Mathlib.Analysis.InnerProductSpace.Basic

variable {E F : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E]
  [NormedAddCommGroup F] [InnerProductSpace ℂ F]

/-- A closable operator has a closed extension: its closure. -/
theorem closable_has_closed_extension (f : E →ₗ.[ℂ] F) (hf : f.IsClosable) :
    ∃ g : E →ₗ.[ℂ] F, g.IsClosed ∧ f ≤ g :=
  ⟨f.closure, hf.closure_isClosed, f.le_closure⟩

/-- Conversely, an operator with a closed extension is closable. -/
theorem closable_of_closed_extension (f g : E →ₗ.[ℂ] F) (hg : g.IsClosed) (h : f ≤ g) :
    f.IsClosable :=
  hg.isClosable.leIsClosable h

example (f : E →ₗ.[ℂ] F) :
    f.IsClosable ↔ ∃ g : E →ₗ.[ℂ] F, g.IsClosed ∧ f ≤ g :=
  ⟨closable_has_closed_extension f, fun ⟨g, hg, h⟩ => closable_of_closed_extension f g hg h⟩

example (f : E →ₗ.[ℂ] F) :
    f.IsClosable ↔ ∃ g : E →ₗ.[ℂ] F, g.IsClosed ∧ f ≤ g :=
  LinearPMap.isClosable_iff_exists_closed_extension
```

等价性的两个证明一致：Mathlib 的引理用了相同的两个项。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
