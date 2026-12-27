---
title: 答案与解法
---

## 自我检测

::: answer chk:ston-opening
1. 由@eq:ston-free-gaussian，$|U(t) u (0)|^2 = (1 + 16\pi^2 t^2)^{-1/2}$，在$t = 0$处为$1$。当$1 + 16\pi^2 t^2 = 4$时它为$\frac12$，即在$t = \sqrt3 / 4\pi \approx 0.138$处。
2. $e^{-tH} u$的变换是$e^{-\pi (1 + 4\pi t) \xi^2}$，所以由普朗歇尔定理$\lVert e^{-tH} u \rVert^2 = \int e^{-2\pi (1 + 4\pi t) \xi^2} \, d\xi = (2 + 8\pi t)^{-1/2}$，而$\lVert u \rVert^2 = 2^{-1/2}$。因此对$t > 0$，$\lVert e^{-tH} u \rVert = (1 + 4\pi t)^{-1/4} \lVert u \rVert < \lVert u \rVert$成立，且$e^{-tH}$不是等距算子。
:::

::: answer chk:ston-calculus
1. 这两个函数都连续，所以@prop:ston-spectral-mapping给出了$[0, \infty)$的像的闭包：$\sigma(e^{-A})$是$(0, 1]$的闭包，即$[0, 1]$；以及$\sigma(A^{1/2}) = [0, \infty)$。
2. 谱是闭的，且包含于$[0, \infty)$中，所以$a$存在。由第1部分，$\lVert e^{-A} \rVert = \lVert e^{-\lambda} \rVert_{E, \infty}$。由于$\mathbb{R} \setminus \sigma(A)$是$E$-零测集（@prop:spub-spectrum-support），且在$\sigma(A)$上满足$e^{-\lambda} \le e^{-a}$，范数至多为$e^{-a}$。对$\varepsilon > 0$，$E((a - \varepsilon, a + \varepsilon)) \ne 0$，因为$a$位于$E$的支撑集$\sigma(A)$中，且在该处$e^{-\lambda} > e^{-a - \varepsilon}$，所以范数至少为$e^{-a - \varepsilon}$。
:::

::: answer chk:ston-groups
1. $\lVert (A - \lambda) x \rVert^2 = \int |s - \lambda|^2 \, d\mu_x(s) = 0$，所以$\mu_x$位于$\{ \lambda \}$和$\lVert x - E(\{ \lambda \}) x \rVert^2 = \mu_x(\mathbb{R} \setminus \{ \lambda \}) = 0$上。因此$x = E(\{ \lambda \}) x$，而@prop:spub-integral的第3部分给出$e^{itA} x = (e^{its} \chi_{\{\lambda\}})(A) x = e^{it\lambda} E(\{ \lambda \}) x = e^{it\lambda} x$。
2. 对每个$x$有$(e^{iat} x - x)/t \to i a x$，所以生成元是$a I$，定义域为$\mathcal{H}$。
:::

::: answer chk:ston-stone
1. $(V(t) x - x)/t = c \, (U(ct) x - x)/(ct)$。由于$c \ne 0$，$ct \to 0$当且仅当$t \to 0$，因此左边有极限当且仅当$x \in D(A)$，且极限为$c \, i A x = i (cA) x$。
2. 这个积分是$(1 - e^{-(1 - i\lambda) T})/(1 - i\lambda)$。它与$1/(1 - i\lambda)$的差是$e^{-(1 - i\lambda) T}/(1 - i\lambda)$，模为$e^{-T}/\sqrt{1 + \lambda^2}$。
:::

::: answer chk:ston-cores
1. $\langle f, D f \rangle = -i \int f (x f' + \frac12 f) \, dx$。分部积分得$\int x f f' \, dx = \frac12 \int x (f^2)' \, dx = -\frac12 \int f^2 \, dx$，所以积分等于零。
2. 若$f$在$[a, b]$上以$a > 0$为支撑，则$U(\theta) f$在$[e^{-\theta} a, e^{-\theta} b] \subset (0, \infty)$上有光滑支撑。翻译$f(x + s)$在$[a - s, b - s]$上有支撑，且与$(-\infty, 0)$在$s > a$处相交，因此当$f \ne 0$时不在该子空间中。
:::

::: answer chk:ston-rage
1. $\mu_x = \frac13 (\delta_{2\pi} + \delta_{6\pi} + \delta_{10\pi})$，所以极限是 $3 \cdot \frac19 = \frac13$。
2. 对于$K = I$，时间平均对每个$T$都是$\lVert x \rVert^2$。在无限维情形下，$I$不是紧算子；在有限维情形下，每个谱测度都是有限个原子之和，因此$\mathcal{H}_c = \{ 0 \}$。两种情形下，该定理都不适用于$K = I$和$x \ne 0$。
:::

::: answer chk:ston-trotter
1. 对角矩阵可交换，且$e^{itA/n}$、$e^{itB/n}$为对角矩阵，其元素分别为$e^{ita_j/n}$、$e^{itb_j/n}$。它们的乘积的元素为$e^{it(a_j + b_j)/n}$，其$n$次幂的元素为$e^{it(a_j + b_j)}$，这些元素与$e^{it(A + B)}$相同。
2. 忽略$\tau^3$阶及更高阶的项，有$e^{i\tau A} e^{i\tau B} = (1 + i\tau A - \frac{\tau^2}{2} A^2)(1 + i\tau B - \frac{\tau^2}{2} B^2) = 1 + i\tau (A + B) - \frac{\tau^2}{2} (A^2 + 2AB + B^2)$和$e^{i\tau(A + B)} = 1 + i\tau (A + B) - \frac{\tau^2}{2} (A^2 + AB + BA + B^2)$。差值为$-\frac{\tau^2}{2} (AB - BA)$。当$M = \lVert A \rVert + \lVert B \rVert$时，两边被忽略的项的范数至多为$\sum_{k \ge 3} (|\tau| M)^k / k! \le (|\tau| M)^3 e^{|\tau| M}$。
:::

::: answer chk:ston-computing
1. 矩阵$F_{jk} = e^{-2\pi i jk/N}/\sqrt N$的列正交归一，因为$\frac1N \sum_j e^{2\pi i j (k - l)/N} = \delta_{kl}$，所以它是酉矩阵。变换为$\sqrt N F$，逆变换除以$N$为$F^* / \sqrt N$，因此分裂步是$F$、$F^*$以及元素模为$1$的对角矩阵的乘积。所以它是酉矩阵，并保持$h \sum_j |u_j|^2$不变。
2. 平均值为$\frac14 + \frac14 + 2 \cdot \frac14 \operatorname{sinc}(T\delta) = \frac12 + \frac{\sin(T\delta)}{2T\delta}$。其极限为$\frac12$，当$T \ge 50/\delta$时，二者之差至多为$1/(2T\delta) \le \frac{1}{100}$。
:::

::: solution exr:ston-multiplication-generator
由于$|e^{itg}| = 1$，$U(t)$是等距算子，其逆为$U(-t)$，因此它是酉算子，且$U(s) U(t) = U(s + t)$逐点成立。$\lVert U(t) u - u \rVert^2 = \int |e^{itg} - 1|^2 |u|^2 \, d\mu$，其中被积函数趋于$0$，且不超过$4 |u|^2$，因此由控制收敛定理可得在$0$处的连续性，这就够了。

设$A$为生成元。若$g u \in L^2$，则$(e^{itg} - 1)/t \to i g$逐点成立，且$|(e^{itg} - 1)/t| \le |g|$因为$|e^{iy} - 1| \le |y|$。所以$|(e^{itg} - 1) u / t - i g u|^2 \le 4 |g u|^2$，且控制收敛定理给出$(U(t) u - u)/t \to i g u$。因此$M_g \subset A$。反之，设$u \in D(A)$，所以$(U(t) u - u)/t \to w$在$L^2$中。对于序列$t_k \to 0$，存在一个子列收敛于$w$几乎处处。逐点地，商趋近于$i g u$，所以$w = i g u$几乎处处成立。然后$g u = -i w \in L^2$，且$A u = g u$。所以$A = M_g$。
:::

::: solution exr:ston-weyl-relations
由@ex:spub-multiplication-pvm可知，$e^{itQ}$是乘以$e^{itx}$。由@ex:ston-translations可知，$(e^{isP} u)(x) = u(x + s)$。然后
$$ (e^{isP} e^{itQ} u)(x) = e^{it(x + s)} u(x + s) = e^{ist} (e^{itQ} e^{isP} u)(x) . $$
设 $u \in \mathcal{S}(\mathbb{R})$。对每个 $t$，$e^{itQ} u \in \mathcal{S} \subset D(P)$，在 $s$ 中的关系于 $s = 0$ 处求导，并利用 @prop:ston-exp 的第2部分，得 $i P e^{itQ} u = it e^{itQ} u + e^{itQ} i P u$，即
$$ P \, \frac{e^{itQ} u - u}{t} = e^{itQ} u + \frac{e^{itQ} P u - P u}{t} . $$
如$t \to 0$，左边的商依@exr:ston-multiplication-generator趋近于$i Q u$，右边趋近于$u + i Q P u$，因为$P u \in \mathcal{S} \subset D(Q)$。由于$P$是闭集，故有$i Q u \in D(P)$和$i P Q u = u + i Q P u$。乘以$-i$得$(P Q - Q P) u = -i u$。
:::

::: solution exr:ston-oscillator-period
由@prop:plch-hermite-transform及前文可知，$e_n$是$H_n(\sqrt{2\pi} x) e^{-\pi x^2}$的倍数，且$H_n(-y) = (-1)^n H_n(y)$，因此$\Pi e_n = (-1)^n e_n$。由@prop:spub-oscillator得$e^{-it\bar H} e_n = e^{-2\pi i t (2n + 1)} e_n$。在$t = \frac14$处，因子为$e^{-i\pi/2} e^{-i\pi n} = -i (-1)^n$，所以$e^{-i\bar H/4}$和$-i\Pi$在基$e_n$上一致。两者都有界，故相等。在$t = \frac12$处，因子为$e^{-i\pi(2n + 1)} = -1$，所以$e^{-i\bar H/2} = -I$，平方得$e^{-i\bar H} = I$。因此该群周期为$1$，且$e^{-i(t + 1/2)\bar H} = -e^{-it\bar H}$。最后$e^{-i\bar H/4} u = -i \Pi u = -i e^{-\pi(x + a)^2}$：经过四分之一周期后，高斯函数位于其镜像点。
:::

::: solution exr:ston-dilation-unitary
由$y = e^\theta x$、$dy = e^{n\theta} dx$可知$\int |e^{n\theta/2} f(e^\theta x)|^2 \, dx = \int |f(y)|^2 \, dy$，且$U(\theta)$是等距算子。接下来$(U(\theta) U(\varphi) f)(x) = e^{n\theta/2} e^{n\varphi/2} f(e^\varphi e^\theta x) = (U(\theta + \varphi) f)(x)$。由于$U(0) = I$，$U(-\theta)$是$U(\theta)$的双边逆，因此$U(\theta)$是满射且为酉算子。对于高斯函数，
$$ \langle g, U(\theta) g \rangle = e^{n\theta/2} \int e^{-\pi (1 + e^{2\theta}) |x|^2} \, dx = e^{n\theta/2} (1 + e^{2\theta})^{-n/2} , $$
又$\lVert g \rVert^2 = 2^{-n/2}$，所以比值为$(2 e^\theta / (1 + e^{2\theta}))^{n/2} = (\cosh \theta)^{-n/2}$。
:::

::: solution exr:ston-exp-multiplication
设$W$、$(X, \mu)$和$g$如@thm:spub-multiplication-form所述。则$W^{-1} e^{itA} W = M_{e^{itg}}$，且$W^{-1} D(A) = D(M_g)$。酉算子$W$把强连续性、群运算、酉性以及商的极限从一个空间传递到另一个空间：$(e^{itA} x - x)/t = W (M_{e^{itg}} W^{-1} x - W^{-1} x)/t$，它收敛当且仅当其中的商收敛。因此，$A$的第1、2部分就是$M_g$的第1、2部分，即@exr:ston-multiplication-generator。对于第3部分，$|e^{itg} g u| = |g u|$，所以$M_{e^{itg}}$把$D(M_g)$映到自身，并在其上逐点与$M_g$交换。共轭回来得$U(t) D(A) = D(A)$和$A U(t) x = U(t) A x$。于是$(U(t + h) x - U(t) x)/h = U(t) (U(h) x - x)/h \to U(t) i A x = i A U(t) x$。
:::

::: solution exr:ston-spectral-mapping
设$\Omega_\varepsilon = \{ \lambda : |f(\lambda) - z| < \varepsilon \}$。若$z$不在$E$-本质值域中，则对某个$\varepsilon > 0$有$E(\Omega_\varepsilon) = 0$。令$h = (f - z)^{-1}$在$\Omega_\varepsilon$外，$h = 0$在其上。则$|h| \le 1/\varepsilon$，所以$h(A)$有界，且$(f - z) h = 1$在$E$-零测集$\Omega_\varepsilon$外成立。由@prop:spub-integral的第3部分，得$(f(A) - z) h(A) = ((f - z) h)(A) = I$和$h(A) (f(A) - z) \subset I$，这里用到$f(A) - z = (f - z)(A)$。所以$f(A) - z$有有界逆$h(A)$，且$z \notin \sigma(f(A))$。

若$z$在$E$-本质值域中，令$\varepsilon > 0$，并在$E(\Omega_\varepsilon)$的值域中取单位向量$x$。则$\mu_x$集中在$\Omega_\varepsilon$上，其上$|f| < |z| + \varepsilon$，所以$x \in D(f(A))$且$\lVert (f(A) - z) x \rVert^2 = \int_{\Omega_\varepsilon} |f - z|^2 \, d\mu_x \le \varepsilon^2$。若有有界逆$R$，则对每个$\varepsilon$都有$1 = \lVert R (f(A) - z) x \rVert \le \lVert R \rVert \varepsilon$，这是不可能的。所以$z \in \sigma(f(A))$。

设$f$连续。若$z = f(\lambda_0)$且$\lambda_0 \in \sigma(A) = \operatorname{supp} E$（@prop:spub-spectrum-support），则$\Omega_\varepsilon$是包含$\lambda_0$的开集，因此$E(\Omega_\varepsilon) \ne 0$。所以$f(\sigma(A))$属于本质值域，而本质值域是闭集，因为由定义其补集是开集。反之，若$z$不在$f(\sigma(A))$的闭包中，则对某个$\varepsilon > 0$，$|f - z| \ge \varepsilon$在$\sigma(A)$上成立，所以$\Omega_\varepsilon \subset \mathbb{R} \setminus \sigma(A)$是$E$-零测集。

对于$L^2(\mathbb{R})$上的$A = M_x$，$E(\mathbb{Q})$是乘以$\chi_{\mathbb{Q}}$，它等于$0$，因为$\mathbb{Q}$是零测集。所以在$E$-零测集$\chi_{\mathbb{Q}}(A) = 0$外有$\chi_{\mathbb{Q}} = 0$，且$\sigma(\chi_{\mathbb{Q}}(A)) = \{ 0 \}$，尽管$\chi_{\mathbb{Q}}$在$\sigma(A) = \mathbb{R}$上取值为$0$和$1$。
:::

::: solution exr:ston-fractional
对于$\lambda > 0$，作代换$u = t\lambda$得$\int_0^\infty (1 - e^{-t\lambda}) t^{-1-s} \, dt = \lambda^s \int_0^\infty (1 - e^{-u}) u^{-1-s} \, du$。分部积分，其中边界项$(1 - e^{-u}) u^{-s}/s$在$0$和$\infty$处趋于$0$，把最后的积分化为$\frac1s \int_0^\infty e^{-u} u^{-s} \, du = \Gamma(1 - s)/s$。对于$\lambda = 0$，@eq:ston-subordination两边均为零。

由于对$\lambda \ge 0$有$0 \le 1 - e^{-t\lambda} \le \min(1, t\lambda)$，由@eq:spub-unbounded-norm得$\lVert x - e^{-tA} x \rVert \le \min(\lVert x \rVert, t \lVert A x \rVert)$。映射$t \mapsto e^{-tA} x$由@prop:ston-calculus-rules的第3部分可知连续；被积函数的范数在$0$附近至多为$\lVert A x \rVert t^{-s}$，在$\infty$附近至多为$\lVert x \rVert t^{-1-s}$，因此积分按范数收敛。

设$0 < a < b$且$h_{a, b}(\lambda) = \int_a^b (1 - e^{-t\lambda}) t^{-1-s} \, dt$，这是$[0, \infty)$上的有界函数。黎曼和$\sum_k (x - e^{-t_k A} x) t_k^{-1-s} \Delta t_k$是函数$r(\lambda) = \sum_k (1 - e^{-t_k \lambda}) t_k^{-1-s} \Delta t_k$的$r(A) x$。这些函数一致地（对充分细的分割）以$\sum_k t_k^{-1-s} \Delta t_k$为界，且逐点趋于$h_{a, b}$，所以由@prop:ston-calculus-rules的第3部分，黎曼和趋于$h_{a, b}(A) x$。因此$[a, b]$上的积分为$h_{a, b}(A) x$。当$a \to 0$且$b \to \infty$时，由@eq:ston-subordination，$h_{a, b}(\lambda)$递增到$\Gamma(1 - s) \lambda^s / s$，且$\lambda^s \le 1 + \lambda$，当$x \in D(A)$时它属于$L^2(\mu_x)$。由@prop:ston-calculus-rules的第3部分，取$F = \Gamma(1 - s)(1 + \lambda)/s$，得$h_{a, b}(A) x \to \frac{\Gamma(1 - s)}{s} A^s x$，即@eq:ston-fractional。

对于$A = -\Delta$，由@prop:ston-multiplier及$m(\lambda) = \lambda^s$得乘子$(4\pi^2 |\xi|^2)^s = (2\pi |\xi|)^{2s}$，作用在满足$|\xi|^{2s} \hat u \in L^2$的$u$的定义域上。由于对$r \ge 0$和$p > 0$有$(1 + r)^p \ge \max(1, r^p) \ge \frac12 (1 + r^p)$，$(1 + |\xi|^2)^{2s}$介于$\frac12 (1 + |\xi|^{4s})$和$2^{2s} (1 + |\xi|^{4s})$之间，所以该定义域为$H^{2s}(\mathbb{R}^n)$。
:::

::: solution exr:ston-weak-continuity
由于$U(t)$是等距变换，$\lVert U(t) x - x \rVert^2 = \lVert U(t) x \rVert^2 + \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, U(t) x \rangle = 2 \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, U(t) x \rangle$。因为$t \to 0$，$\langle x, U(t) x \rangle \to \langle x, x \rangle$，所以右边趋近于$0$，且在$0$处的连续性意味着处处连续。

对于压缩算子，恒等式变成不等式$\lVert T x - x \rVert^2 \le 2 \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, T x \rangle$，因此在$0$处的弱连续性仍能推出$T(t) x \to x$。对于由压缩算子构成的半群$T(t)$（$t \ge 0$），这给出了在$[0, \infty)$上的连续性，因为$0 < h \le t$时有$\lVert T(t + h) x - T(t) x \rVert \le \lVert T(h) x - x \rVert$和$\lVert T(t - h) x - T(t) x \rVert \le \lVert x - T(h) x \rVert$。压缩算子构成的群本身就是酉群：$T(t)$及其逆$T(-t)$的范数都不超过$1$，所以$T(t)$是可逆等距变换。
:::

::: solution exr:ston-ac-decay
设$y = x \in \mathcal{H}_{ac}$。则$\mu_x \ll \lambda$，由@thm:radn-radon-nikodym得$\mu_x = \rho \, d\lambda$，其中$0 \le \rho \in L^1(\mathbb{R})$。由@eq:ston-return得$\langle x, e^{-itA} x \rangle = \int e^{-it\lambda} \rho(\lambda) \, d\lambda = \hat \rho(t/2\pi)$，当$|t| \to \infty$时它趋于$0$，这是由@thm:ftr-riemann-lebesgue得到的。对于$y \in \mathcal{H}_{ac}$，@thm:ston-rage证明中的极化恒等式把$\langle y, e^{-itA} x \rangle$写成$\frac14 \sum_k i^k \langle v_k, e^{-itA} v_k \rangle$，其中$v_k = x + i^k y \in \mathcal{H}_{ac}$，且每一项都趋于$0$。对于一般的$y$，$e^{-itA} x \in \mathcal{H}_{ac}$，所以$\langle y, e^{-itA} x \rangle = \langle P_{ac} y, e^{-itA} x \rangle \to 0$，其中$P_{ac}$是到$\mathcal{H}_{ac}$上的投影。

对于$u = 2^{1/4} e^{-\pi x^2}$，$|\hat u|^2 = \sqrt2 e^{-2\pi \xi^2}$成立，$e^{-itH}$的乘子是$e^{-4\pi^2 i t \xi^2}$，所以$\langle u, e^{-itH} u \rangle = \sqrt2 \int e^{-\pi (2 + 4\pi i t) \xi^2} \, d\xi = (1 + 2\pi i t)^{-1/2}$成立。它的模为$(1 + 4\pi^2 t^2)^{-1/4} \sim |2\pi t|^{-1/2}$。
:::

::: solution exr:ston-half-line
$\int_t^\infty |u(x - t)|^2 \, dx = \lVert u \rVert^2$，所以$S(t)$是等距映射；它的值域包含于在$(0, t)$上为零的函数中，所以当$t > 0$时它不是满射。半群律逐点成立。对于$u \in C_c(0, \infty)$，$S(t) u \to u$在固定有界集上一致成立且支撑集固定，因此在$L^2$中；由于$S(t)$都是等距映射，这可以推广到所有$u$，而在$t > 0$处的连续性如@exr:ston-weak-continuity中那样可得。由$\langle v, S(t) u \rangle = \int_t^\infty \overline{v(x)} u(x - t) \, dx = \int_0^\infty \overline{v(y + t)} u(y) \, dy$得$(S(t)^* v)(x) = v(x + t)$。

对于$u \in D(B)$，$u$用$0$扩充得到的$\tilde u$属于$H^1(\mathbb{R})$，因为$u(0) = 0$，且$S(t) u$是$\tilde u(\cdot - t)$的限制。由@ex:ston-translations得$(\tilde u(\cdot - t) - \tilde u)/t \to -\tilde u'$在$L^2(\mathbb{R})$中成立，取限制得$(S(t) u - u)/t \to -u'$。$B$的图范数是$H^1$范数，由$|u(0)|^2 = -\int_0^\infty (|u|^2)' \, dx$得$|u(0)|^2 \le 2 \lVert u \rVert \lVert u' \rVert$，所以$D(B)$在$H^1(0, \infty)$中闭，$B$也是闭的。用$u(0) = v(0) = 0$分部积分可证$B$是对称的。用$\langle v, B u \rangle = \langle w, u \rangle$检验$u \in C_c^\infty(0, \infty)$可知，$v \in D(B^*)$有弱导数$i w$，所以$B^* = -i \frac{d}{dx}$在整个$H^1(0, \infty)$上成立，没有边界条件。于是$\ker(B^* - i)$由$e^{-x}$张成，而$\ker(B^* + i)$将由$e^x \notin L^2$张成，所以$(n_+, n_-) = (1, 0)$。如果某个酉群满足$U(t) = S(t)$对$t \ge 0$成立，那么$S(t)$将是酉的，但它不是。

设$T$自伴且$B \subset T$。因为$n_- = 0$，$\operatorname{ran}(B - i)$稠密；又因为$B$闭且$\lVert (B - i) u \rVert \ge \lVert u \rVert$，所以它也是闭的。因此$\operatorname{ran}(B - i) = L^2(0, \infty)$。对于$x \in D(T)$，取$y \in D(B)$使$(B - i) y = (T - i) x$。则$(T - i)(x - y) = 0$，且$T - i$是单射，所以$x = y$。故$T = B$。但$\operatorname{ran}(B + i) = K_+^\perp \ne L^2(0, \infty)$，所以$B$不是自伴的，矛盾。
:::

::: solution exr:ston-rage-pp
若$A x = \lambda x$，则$\mu_x = \lVert x \rVert^2 \delta_\lambda$（由@chk:ston-groups），所以特征向量都在闭子空间$\mathcal{H}_{pp}$中，它们的闭线性张成也在其中。反之，设$x \in \mathcal{H}_{pp}$，则$\mu_x$集中在可数集$\{ \lambda_k \}$上。则$\lVert x - \sum_{k \le m} E(\{ \lambda_k \}) x \rVert^2 = \mu_x(\mathbb{R} \setminus \{ \lambda_1, \dots, \lambda_m \}) \to 0$，且由@prop:spub-integral的第3部分，每个$E(\{ \lambda_k \}) x$都是特征值为$\lambda_k$的特征向量。它们两两正交，所以$x = \sum_k c_k \varphi_k$，其中特征向量是标准正交的。

则$e^{-itA} x = \sum_k c_k e^{-it\lambda_k} \varphi_k$属于$K = \{ \sum_k a_k \varphi_k : |a_k| = |c_k| \}$。$K$是闭的：若$\sum_k a_k^{(j)} \varphi_k \to v$，则系数收敛，且$v \in K$。$K$是完全有界的：给定$\varepsilon > 0$，取$m$使$\sum_{k > m} |c_k|^2 \le \varepsilon^2$；向量$\sum_{k \le m} a_k \varphi_k$在一个$m$维空间中构成紧集，被有限个$\varepsilon$-球覆盖，而$K$中每一点到这些球心的距离都不超过$2\varepsilon$。所以$K$是紧的，轨道也因此有紧的闭包。

设$A = H$、$f_R(v) = \lVert \chi_{\{|x| > R\}} v \rVert$、$K'$是轨道的闭包。每个$f_R$连续，$f_R$随$R$增大而减小，并且对每个$v$，由控制收敛得$f_R(v) \to 0$。在紧集$K'$上用Dini定理得$\sup_{K'} f_R \to 0$，这正是要证的。
:::

::: solution exr:ston-oscillator-core
$\Phi_k$位于$\mathcal{S}(\mathbb{R}^n)$中，且由一维方程$H e_m = 2\pi(2m + 1) e_m$得$H_n \Phi_k = \sum_j (-\partial_j^2 + 4\pi^2 x_j^2) \Phi_k = 2\pi (2|k| + n) \Phi_k$。设$\lambda_k = 2\pi(2|k| + n)$。对于$u \in \mathcal{S}(\mathbb{R}^n)$，分部积分得$\langle \Phi_k, H_n u \rangle = \lambda_k \langle \Phi_k, u \rangle$，所以$\sum_k \lambda_k^2 |\langle \Phi_k, u \rangle|^2 = \lVert H_n u \rVert^2 < \infty$。因此$u \in D(\bar H_n)$和$\bar H_n u = H_n u$，且$\bar H_n$是$H_n$的扩张。

$\Phi_k$张成的$D_0$稠密，属于$D(\bar H_n)$，且$e^{-it\bar H_n}$把每个$\Phi_k$乘以$e^{-it\lambda_k}$，所以$D_0$不变。在@thm:ston-core中把$t$换成$-t$，则$D_0$是$\bar H_n$的核心。由于$D_0 \subset \mathcal{S} \subset D(\bar H_n)$，$H_n$的闭包包含$\bar H_n$限制在$D_0$上的闭包，后者是$\bar H_n$，而它又包含在闭算子$\bar H_n$中。所以$\mathcal{S}$是核心，$\bar H_n$是$H_n$的闭包。

伸缩变换把$\mathcal{S}$映到自身；由@prop:ston-dilation，取$V = |x|^2$和$\beta = -2$，在$\mathcal{S}$上有$U(\theta) H_n U(\theta)^{-1} = e^{-2\theta} (-\Delta) + 4\pi^2 e^{2\theta} |x|^2$。对于$e^{2\theta} = 1/2\pi$，这等于$2\pi (-\Delta + |x|^2)$。所以$-\Delta + |x|^2$在$\mathcal{S}$上的作用为$\frac{1}{2\pi} U(\theta) H_n U(\theta)^{-1}$；它的闭包是$\frac{1}{2\pi} U(\theta) \bar H_n U(\theta)^{-1}$，是自伴的，以$\mathcal{S}$为核心，其特征向量$U(\theta) \Phi_k$的特征值为$\lambda_k / 2\pi = 2|k| + n$。
:::

::: solution exr:ston-euler-rate
设$a = n \log(1 + \frac sn)$，$b = s$，所以$0 \le b - a \le \frac{s^2}{2n}$，且$\delta_n$中的差为$e^{-a} - e^{-b} \in [0, e^{-a} (b - a)]$。对于$s \le \sqrt n$，$a \ge s - \frac{s^2}{2n} \ge s - \frac12$，所以差不超过$e^{1/2} \frac{s^2 e^{-s}}{2n} \le \frac{2 e^{-3/2}}{n} < \frac1n$，因为$s^2 e^{-s} \le 4 e^{-2}$。对于$s \ge \sqrt n$，差不超过$(1 + \frac sn)^{-n} \le (1 + \frac{1}{\sqrt n})^{-n}$，且$n \log(1 + \frac{1}{\sqrt n}) \ge \sqrt n - \frac12$。最后，$e^{1/2 - \sqrt n} \le \frac1n$意思是$r - \frac12 \ge 2 \log r$对$r = \sqrt n \ge 1$成立；函数$r - \frac12 - 2 \log r$的最小值$\frac32 - 2 \log 2 > 0$在$r = 2$处取到。所以$\delta_n \le \frac1n$，而@prop:ston-euler给出算子界。

对于固定的$s$，$a = s - \frac{s^2}{2n} + O(n^{-2})$，所以$n (e^{-a} - e^{-s}) \to \frac{s^2}{2} e^{-s}$，它的最大值是$2 e^{-2}$，在$s = 2$处取到。所以$\liminf n \delta_n \ge 2 e^{-2}$。对于$s \le n^{1/3}$，$n (e^{-a} - e^{-b}) \le e^{s^2/2n} \frac{s^2}{2} e^{-s} \le e^{n^{-1/3}/2} \, 2 e^{-2}$；对于$s \ge n^{1/3}$，它至多为$n (1 + n^{-2/3})^{-n} \le n e^{-n^{1/3} + n^{-1/3}/2} \to 0$。所以$\limsup n \delta_n \le 2 e^{-2}$。
:::

::: solution exr:ston-strang-order
略去阶为$\tau^3$的项，三个级数之积$S(\tau)$等于$1 + i\tau (A + B) + (i\tau)^2 c_2$，其中
$$ c_2 = \frac{A^2}{8} + \frac{B^2}{2} + \frac{A^2}{8} + \frac{A B}{2} + \frac{A^2}{4} + \frac{B A}{2} = \frac{(A + B)^2}{2} , $$
这就是$V(\tau)$中$(i\tau)^2$的系数。取$M = \lVert A \rVert + \lVert B \rVert$，$S(\tau)$和$V(\tau)$中次数不低于$3$的项，其范数之和至多为$\sum_{k \ge 3} (|\tau| M)^k / k! \le (|\tau| M)^3 e^{|\tau| M}$，所以$\lVert S(\tau) - V(\tau) \rVert \le 2 (|\tau| M)^3 e^{|\tau| M}$。@thm:ston-trotter的证明第2步中的叠缩求和，在使用酉因子时给出$\lVert S(t/n)^n - V(t) \rVert \le n \lVert S(t/n) - V(t/n) \rVert \le 2 M^3 e^M |t|^3 / n^2$，对$|t| \le 1$成立。

$S(-\tau) = e^{-i\tau A/2} e^{-i\tau B} e^{-i\tau A/2}$是$S(\tau)$的逆，因为中间的因子相消。当$|\tau|$小时，$\lVert S(\tau) - I \rVert < 1$；并且$L(\tau) = \log S(\tau)$（由对数的幂级数定义）是$\tau$的解析函数，满足$e^{L(\tau)} = S(\tau)$。在$I$附近，算子逆的对数是原对数的相反数，所以$L(-\tau) = -L(\tau)$，而$L$的幂级数只有奇次项：$L(\tau) = i\tau (A + B) + \tau^3 L_3 + \tau^5 L_5 + \dots$。所以$S(\tau) = e^{i\tau (A + B) + \tau^3 L_3 + O(\tau^5)}$，指数中没有$\tau^2$或$\tau^4$阶的项。
:::

::: solution exr:ston-stone-announcement
1. $\varphi_x$是连续的，且由于$U(t_k - t_j) = U(t_j)^* U(t_k)$，$\sum_{j, k} \overline{c_j} c_k \varphi_x(t_k - t_j) = \lVert \sum_k c_k U(t_k) x \rVert^2 \ge 0$。博chner定理给出$\mu_x$，以及$\mu_x(\mathbb{R}) = \varphi_x(0) = \lVert x \rVert^2$。
2. 设 $\mu_{y, x} = \frac14 \sum_k i^k \mu_{x + i^k y}$。由 @thm:ston-rage的证明中的极化恒等式，得 $\langle y, U(t) x \rangle = \int e^{it\lambda} \, d\mu_{y, x}$。有限复测度由其变换确定：$\overline \nu$的变换为 $\overline{\hat\nu(-t)}$，因此当 $\nu$成立时，$\nu$的实部与虚部的变换均为零，而实测度 $\nu^+ - \nu^-$在变换为零时满足 $\nu^+ = \nu^-$，这是由博chner定理的唯一性得出的。所以 $\mu_{y, x}$在 $(y, x)$上是半线性的，且 $|\mu_{y, x}(\Omega)| \le \frac14 \sum_k \lVert x + i^k y \rVert^2 = \lVert x \rVert^2 + \lVert y \rVert^2$。将 $x$、$y$替换为 $s x$、$y/s$得到 $|\mu_{y, x}(\Omega)| \le 2 \lVert x \rVert \lVert y \rVert$，因此 $E(\Omega)$是有界的。由 $\langle x, U(t) y \rangle = \overline{\langle y, U(-t) x \rangle}$及唯一性可知 $\mu_{x, y} = \overline{\mu_{y, x}}$，故 $E(\Omega)$是自伴的。
3. $\langle y, U(t) U(s) x \rangle = \langle y, U(t + s) x \rangle = \int e^{it\lambda} e^{is\lambda} \, d\mu_{y, x}$，所以$\mu_{y, U(s) x} = e^{is\lambda} \mu_{y, x}$。同样地，$\mu_{U(-s) y, x} = \overline{\mu_{x, U(-s) y}} = e^{is\lambda} \mu_{y, x}$，所以$\langle y, E(\Omega) U(s) x \rangle = \langle y, U(s) E(\Omega) x \rangle$。然后$\langle y, U(t) E(\Omega') x \rangle = \langle y, E(\Omega') U(t) x \rangle = \int_{\Omega'} e^{it\lambda} \, d\mu_{y, x}$，所以$\mu_{y, E(\Omega') x} = \chi_{\Omega'} \mu_{y, x}$，并在$\Omega$处求值得$E(\Omega) E(\Omega') = E(\Omega \cap \Omega')$。因此每个$E(\Omega)$都是正交投影，$E(\mathbb{R}) = U(0) = I$，且可数可加性在弱意义下成立，故对不相交集合的正交投影$E(\Omega_k)$也成立强可加性。
4. $A$是自伴的，由@prop:spub-integral和$\langle y, e^{itA} x \rangle = \int e^{it\lambda} \, d\mu_{y, x} = \langle y, U(t) x \rangle$可知，因此$U(t) = e^{itA}$。

这条路径仅利用 Bochner 定理中的 $t \mapsto \langle x, U(t) x \rangle$ 的连续性，先得到 $E$ 再得到 $A$。@thm:ston-stone 的证明利用强连续性构造向量积分 $x_\varphi$，使 $D(A)$ 密集，并给出 @eq:ston-resolvent-laplace 中的解析算子，且先得到 $A$。第二证明中手动进行的分析隐含在 Bochner 定理之中。
:::

::: solution exr:ston-ruelle
当$\lVert \chi_R e^{-itH} v \rVert^2$的时间平均值存在时，记为$M_R(v)$，并记为$N_R(v) = \sup_t \lVert (1 - \chi_R) e^{-itH} v \rVert$。

设 $x \in \mathcal{H}_c \cap D(H)$。由于 $P_c$与 $H$、$(H + i) x \in \mathcal{H}_c$和 $\chi_R e^{-itH} x = \chi_R (H + i)^{-1} e^{-itH} (H + i) x$可交换，因此 @thm:ston-rage与紧集 $K = \chi_R (H + i)^{-1}$相乘得到 $M_R(x) = 0$。集合 $P_c D(H) = \mathcal{H}_c \cap D(H)$在 $\mathcal{H}_c$中是稠密的。对于其中的 $x \in \mathcal{H}_c$和 $x'$，若满足 $\lVert x - x' \rVert \le \varepsilon$和 $\lVert \chi_R e^{-itH} x \rVert^2 \le 2 \lVert \chi_R e^{-itH} x' \rVert^2 + 2\varepsilon^2$，则平均值的上界至多为 $2\varepsilon^2$，且 $M_R(x) = 0$成立。对于 $x \in \mathcal{H}_{pp}$，@exr:ston-rage-pp给出 $N_R(x) \to 0$；其证明不依赖于 $\chi_R (H + i)^{-1}$的紧性。

现在令 $x = x_{pp} + x_c$ 与 $M_R(x) = 0$ 对每个 $R$ 成立。则 $x_{pp} = x - x_c$ 的时间意义表示趋近于 $0$，由 $\lVert a + b \rVert^2 \le 2 \lVert a \rVert^2 + 2 \lVert b \rVert^2$ 得出。选取 $R$ 与 $N_R(x_{pp}) \le \frac12 \lVert x_{pp} \rVert$。则对所有 $t$ 有 $\lVert \chi_R e^{-itH} x_{pp} \rVert \ge \lVert x_{pp} \rVert - \lVert (1 - \chi_R) e^{-itH} x_{pp} \rVert \ge \frac12 \lVert x_{pp} \rVert$，因此时间平均值至少为 $\frac14 \lVert x_{pp} \rVert^2$。故得 $x_{pp} = 0$ 和 $x \in \mathcal{H}_c$。

最后令 $N_R(x) \to 0$。由于 $N_R(x_{pp}) \to 0$，也得 $N_R(x_c) \le N_R(x) + N_R(x_{pp}) \to 0$。选取 $R$ 满足 $N_R(x_c) \le \frac12 \lVert x_c \rVert$。如前所述，对所有 $t$ 有 $\lVert \chi_R e^{-itH} x_c \rVert \ge \frac12 \lVert x_c \rVert$，而 $M_R(x_c) = 0$。因此 $x_c = P_c x = 0$ 且 $x \in \mathcal{H}_{pp}$。
:::

::: solution exr:ston-harmonic-split
`TestHarmonic`在`examples/N12/stone`中的测试执行了这一计算。在$t = \frac14$处，Lie步和Strang步在离散范数中的相对误差为：

| $n$ | 兰兰 | 斯特朗 |
|---|---|---|
| $50$ | $2.095 \cdot 10^{-3}$ | $2.093 \cdot 10^{-3}$ |
| $100$ | $5.234 \cdot 10^{-4}$ | $5.232 \cdot 10^{-4}$ |
| $200$ | $1.308 \cdot 10^{-4}$ | $1.308 \cdot 10^{-4}$ |
| $400$ | $3.270 \cdot 10^{-5}$ | $3.270 \cdot 10^{-5}$ |
| $800$ | $8.176 \cdot 10^{-6}$ | $8.176 \cdot 10^{-6}$ |

两种误差在每次加倍时都减少一个因子$4.00$，因此两步法的阶数均为$2$。在$t = \frac18$处，相对于参考解，Lie误差为$5.798 \cdot 10^{-2}$、$2.893 \cdot 10^{-2}$、$1.445 \cdot 10^{-2}$、$7.221 \cdot 10^{-3}$，Strang误差为$3.520 \cdot 10^{-4}$、$8.799 \cdot 10^{-5}$、$2.200 \cdot 10^{-5}$、$5.498 \cdot 10^{-6}$，对应于$n = 50, 100, 200, 400$：比值为$2.00$和$4.00$，因此在该点Lie步的阶数为$1$，Strang步的阶数为$2$。由于Strang步的阶数为$2$，具有$25600$步的参考解大约在$10^{-9}$范围内接近精确解。

由@eq:ston-lie-strang可知，李乘积是$P^{-1} S^n P$与$P = e^{-i\tau V/2}$的组合，其误差阶为$1$，大小为$\frac{i\tau}{2} [V, e^{-itH}]$。在$t = \frac14$处，$e^{-itH} = -i\Pi$由@exr:ston-oscillator-period得出，且$V = 4\pi^2 x^2$为偶数，因此$V$与$\Pi$对易，该项消失。在$t = \frac18$处，本征值给出$e^{-i\bar H/8} e_n = e^{-i\pi/4} (-i)^n e_n$，故由@prop:plch-hermite-transform得$e^{-i\bar H/8} = e^{-i\pi/4} \mathcal{F}$，它不与$V$对易。该处的精确解为$e^{-i\pi/4} e^{-\pi x^2 - 2\pi i x}$，即$u(0)$的变换，其对易项的量级为$\tau$。
:::

::: solution exr:ston-exp-unitary
`selfAdjoint.expUnitary`将自伴部分中的元素$a$映射到$\exp(i a)$，作为单位群中的一个元素，而`Commute.expUnitary_add`是$e^{i(a + b)} = e^{ia} e^{ib}$关于$a$与$b$交换的法则。希尔伯特空间上的有界算子构成一个C*-代数（在Mathlib中）。对于群运算，$s a$与$t a$由于都是$a$的倍数而可交换。

```lean
import Mathlib

open Complex NormedSpace

/-- For a bounded self-adjoint operator `a` on a complex Hilbert space, `exp (i a)` is unitary. -/
example {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H] [CompleteSpace H]
    (a : H →L[ℂ] H) (ha : IsSelfAdjoint a) :
    exp (I • a) ∈ unitary (H →L[ℂ] H) :=
  (selfAdjoint.expUnitary ⟨a, ha⟩).prop

/-- The group law `U(s + t) = U(s) U(t)` for `U(t) = exp (i t a)`, with `t a` self-adjoint. -/
example {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H] [CompleteSpace H]
    (a : H →L[ℂ] H) (ha : IsSelfAdjoint a) (s t : ℝ) :
    selfAdjoint.expUnitary ((s + t) • (⟨a, ha⟩ : selfAdjoint (H →L[ℂ] H))) =
      selfAdjoint.expUnitary (s • (⟨a, ha⟩ : selfAdjoint (H →L[ℂ] H))) *
        selfAdjoint.expUnitary (t • (⟨a, ha⟩ : selfAdjoint (H →L[ℂ] H))) := by
  rw [add_smul]
  exact Commute.expUnitary_add (((Commute.refl a).smul_left s).smul_right t)
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
