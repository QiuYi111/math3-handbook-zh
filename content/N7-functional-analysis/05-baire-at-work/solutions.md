---
title: 答案与解法
---

## 自我检测

::: answer chk:omap-examples
1. $|\delta_k f| = |f(1/k)| \le \lVert f \rVert_\infty$，当且仅当$f = 1$时取等。所以$\lVert \delta_k \rVert = 1$，且该族在每一点及范数意义下有界。
2. $T_k f = k \cdot \frac1k \sin k = \sin k$，有$1$为其上界。它不收敛。若$\sin k \to L$，则$2 \sin 1 \cos k = \sin(k + 1) - \sin(k - 1) \to 0$，所以$\cos k \to 0$。于是$\cos(k + 1) = \cos k \cos 1 - \sin k \sin 1 \to -L \sin 1$必为$0$，故$L = 0$，与$\sin^2 k + \cos^2 k = 1$矛盾。所以有界商式不一定收敛，且$f$在$0$处不可导。
3. 第二部分在$C[0, 1]$处失败：对于$f = \sqrt{x}$，数值$T_k f = \sqrt{k}$无界。因此统一有界原理无法产生矛盾。
:::

::: answer chk:omap-banach-steinhaus
1. $\lVert T_n x \rVert = |x_n| \to 0$，所以$T_n \to 0$在强意义下成立。由于$T_n e_n = e_1$，$\lVert T_n \rVert = 1$，而范数意义下不收敛。
2. 是的，@prop:omap-quadrature的第一个条件满足，其界为$3$。对于一个次数为$d$的多项式$p$，有$Q_n p = \int_0^1 p$对所有$n \ge d$成立，因此第二个条件也满足。
3. 不是。它的范数$n$无界，所以@prop:omap-weakly-bounded表明它不是弱有界的。直接地，$y_n = n^{-3/4}$可定义$y \in \ell^2$，且$\langle y, n e_n \rangle = n^{1/4}$成立。
:::

::: answer chk:omap-open-mapping
1. 不对。集合$x y = 1$是闭集，其像$\mathbb{R} \setminus \{0\}$不是闭集。
2. $\lVert x \rVert \le \sum_k \lVert x_k \rVert$，且总和小于 $\sum_k 2^{1-k} = 2$，因为每一项都小于 $2^{1-k}$。
3. $T(B_X)$是开椭圆$a^2 + (b/0.5)^2 < 1$。它包含$B(0, 0.5)$且不包含更大的球，因此$\delta = 0.5$和$c = 4/\delta = 8$。每个$y$都有一个前像$T^{-1} y$，且$\lVert T^{-1} \rVert = 2$。所以最小的$c$是$2$，证明中丢失了一个因子$4$。
:::

::: answer chk:omap-bounded-inverse
1. $V$不是到$L^2[0, 1]$上的满射，且其值域$R$不是闭的（@prop:bop-volterra-range）。所以定理的两部分都不适用。
2. $x = e_1 + \dots + e_n$有$\lVert x \rVert_\infty = 1$和$\lVert x \rVert_1 = n$。范数$\lVert \cdot \rVert_1$在$\ell^1$上是完备的，所以由@prop:omap-equivalent-norms可知，空间$(\ell^1, \lVert \cdot \rVert_\infty)$不完备。
3. $D x = 0$给出$x = 0$。值域包含$c_{00}$，因为$D (k y_k) = y$，所以值域稠密。它不是满射：否则$D^{-1} x = (k x_k)$将有界于@thm:omap-bounded-inverse，但$\lVert D^{-1} e_k \rVert = k$。
:::

::: answer chk:omap-closed-graph
1. 设$x_n \in \ker T$和$x_n \to x$。则$T x_n = 0 \to 0$，所以$x \in \operatorname{dom} T$和$T x = 0$。逆命题不成立。设$f$是$\ell^2$上的无界泛函（@exr:bop-unbounded-functional），并把它换成$f - f(e_1) \langle e_1, \cdot \rangle$，使$f(e_1) = 0$。设$T x = x + f(x) e_1$。若$T x = 0$，则$x = c e_1$和$f(x) = 0$，所以$x = 0$。但$T$在整个$\ell^2$上有定义且无界，所以由@thm:omap-closed-graph，它不闭。
2. 设$x^{(n)} \to x$和$M x^{(n)} \to y$在$\ell^2$中。在每个坐标下，$k x^{(n)}_k \to k x_k$和$k x^{(n)}_k \to y_k$。所以$y = (k x_k) \in \ell^2$，$x$在定义域内，且$M x = y$。由于$M e_k = k e_k$，$M$无界。
3. 每个$y \in H$都需要$T y$，以便将$T$移到内积中，而@thm:omap-closed-graph需要定义域为整个$H$。
:::

::: answer chk:omap-complemented
1. $(x, y) = (x - y/2, 0) + (y/2, y)$，所以 $P(x, y) = (x - y/2, 0)$。对于 $|x|, |y| \le 1$，$|x - y/2| \le \frac32$，在 $(1, -1)$ 处取等。因此 $\lVert P \rVert = \frac32$。
2. $(I - P)^2 = I - 2P + P^2 = I - P$，且$I - P$有界。$P (I - P) = P - P^2 = 0$，因此其值域包含在$P$的核中。若$P x = 0$，则$x = (I - P) x$位于值域中。
3. @thm:omap-closed-graph是唯一需要用到的地方，而且需要$P$的图像构成巴拿赫空间。代数关系和图像的闭性在任意赋范空间中均成立。
:::

::: answer chk:omap-inverse-function
1. $G(a + h) - G(a) = h + V(3 a^2 h + 3 a h^2 + h^3)$，所以 $D G(a) h = h + 3 V(a^2 h)$。
2. $A(x) = c x$，所以 $w(x) = c \int_0^x e^{-2c(x - t)} k(t) \, dt$ 和 $h(x) = k(x) - 2c \int_0^x e^{-2c(x - t)} k(t) \, dt$。
3. 对$D f(a) \colon X \to Y$应用@thm:omap-bounded-inverse。
:::

::: solution exr:omap-difference-norm
$\lVert T_k \rVert \le 2k$成立，正如在@prop:omap-polynomials中一样。设$g(0) = -1$，设$g$在$[0, 1/k]$上线性，设$g = 1$在$[1/k, 1]$上取值。则$\lVert g \rVert_\infty = 1$，且$T_k g = k (1 + 1) = 2k$。因此，$\lVert T_k \rVert = 2k$在$C[0, 1]$上成立。在多项式空间中，设$\varepsilon > 0$，并选取多项式$p$，满足$\lVert p - g \rVert_\infty < \varepsilon$（@thm:sw-weierstrass）。则$\lVert p \rVert_\infty < 1 + \varepsilon$，且$T_k p \ge T_k g - 2k \varepsilon = 2k (1 - \varepsilon)$。因此，对每个$\varepsilon$，有$\lVert T_k \rVert \ge 2k (1 - \varepsilon)/(1 + \varepsilon)$，且$\lVert T_k \rVert = 2k$。
:::

::: solution exr:omap-projection-norms
$(x, y) = (x - y, 0) + (y, y)$，所以$P(x, y) = (x - y, 0)$，并且在每种范数下$\lVert P(x, y) \rVert = |x - y|$。

- $\lVert \cdot \rVert_2$：由柯西–施瓦茨不等式得$|x - y| \le \sqrt2 \, \lVert (x, y) \rVert_2$，当且仅当$(1, -1)/\sqrt2$时取等。因此$\lVert P \rVert = \sqrt2$。
- $\lVert \cdot \rVert_\infty$: $|x - y| \le 2$对于$|x|, |y| \le 1$，在$(1, -1)$处取等。因此$\lVert P \rVert = 2$。
- $\lVert \cdot \rVert_1$：$|x - y| \le |x| + |y|$，在$(1, 0)$处取等。因此$\lVert P \rVert = 1$。

范数取决于核，而不仅取决于值域。对于$\lVert \cdot \rVert_2$，沿轴的正交投影的范数为$1$，正如@exr:hahn-projection-norm所预测的，但它的核是第二轴。
:::

::: solution exr:omap-c1-norms
$|f(0)| \le \lVert f \rVert_\infty$给出$\lVert f \rVert_b \le \lVert f \rVert_a$。由$f(x) = f(0) + \int_0^x f'$得到$\lVert f \rVert_\infty \le |f(0)| + \lVert f' \rVert_\infty = \lVert f \rVert_b$，因此$\lVert f \rVert_a \le \lVert f \rVert_b + \lVert f' \rVert_\infty \le 2 \lVert f \rVert_b$。由于两种范数都是完备的，@prop:omap-equivalent-norms给出了$\lVert f \rVert_b \le \lVert f \rVert_a$中的等价关系。
:::

::: solution exr:omap-trapezoid
1. 权重为正，总和为$1$，因此满足@prop:omap-quadrature中的条件 1。该规则是使用$n$个区间的左、右黎曼和的平均值，因此对每个多项式都有$Q_n p \to \int_0^1 p$，满足条件 2。
2. 在长度为$\frac1n$的区间$I$上，$9$点法则的权重为$\frac1n w_j$，其绝对值之和为$\frac1n \cdot 1.4512$。因此，对所有$n$都有$\sum_j |w_{n, j}| \le 1.4512$。对于条件 2，设$p$为多项式，设$c \in I$，并设$\omega$为$p$的连续模。该法则在$I$上可精确积分常数$p(c)$，因此它在$I$上的误差至多为$(1.4512 + 1) \frac1n \, \omega(\frac1n)$。在$n$个区间上的总和至多为$2.4512 \, \omega(\frac1n) \to 0$。对每个连续函数$f$，同样的估计成立。
:::

::: solution exr:omap-derivative-closed
设$x \in [0, 1]$。则$f_n(x) = f_n(0) + \int_0^x f_n'$，且$\big| \int_0^x f_n' - \int_0^x g \big| \le \lVert f_n' - g \rVert_\infty \to 0$。取极限得$f(x) = f(0) + \int_0^x g$。由于$g$连续，由微积分基本定理得$f \in C^1[0, 1]$和$f' = g$。因此，$D$的图像是闭集。
:::

::: solution exr:omap-weakly-bounded
每个 $J x$ 都是对偶 $X^*$ 上的有界泛函，而由 @prop:bop-dual-complete 可知，它是一个 Banach 空间。对于每个 $f \in X^*$，$\sup_{x \in A} |(J x)(f)| = \sup_{x \in A} |f(x)| < \infty$。因此，$X^*$ 上的 @thm:baire-uniform-boundedness 给出 $\sup_{x \in A} \lVert J x \rVert < \infty$。由 @prop:hahn-bidual-isometry 可知，$\lVert J x \rVert = \lVert x \rVert$，所以 $A$ 是有界的。该证明需要 $X^*$ 的完备性，由于 $\mathbb{R}$ 是完备的，这一性质成立。Baire 论证是在 $X^*$ 中进行的，因此 $X$ 不必是完备的。@thm:hahn-norming 的赋范泛函通过等式 $\lVert J x \rVert = \lVert x \rVert$ 进入。
:::

::: solution exr:omap-inverse-closed
1. $T^{-1}$的图像为$\{ (T x, x) : x \in X \}$，它是$\Gamma_T$在$X \times Y$到$Y \times X$的等距同构$(x, y) \mapsto (y, x)$下的像。由于$T$有界，$\Gamma_T$是闭集，因此$T^{-1}$的图像也是闭集。
2. $V$有界且为单射，且由@prop:bop-volterra-range，$V^{-1} F = F'$在$R$上成立。因此，由第 1 部分，$D$是闭集。对于$f_n(x) = \sqrt2 \cos(n \pi x)$，$F_n = V f_n$满足$\lVert F_n \rVert = 1/(n \pi)$和$\lVert D F_n \rVert = 1$，所以$D$无界。
:::

::: solution exr:omap-c0-multipliers
1. $f_N$是$c_0$上的有界泛函，且$|f_N(x)| \le \sum_{n \le N} |a_n| \, \lVert x \rVert_\infty$，在$x = (\operatorname{sign} a_1, \dots, \operatorname{sign} a_N, 0, \ldots)$处取等。因此，$\lVert f_N \rVert = \sum_{n \le N} |a_n|$。由假设，$f_N(x)$对每个$x$收敛，因此由@thm:omap-banach-steinhaus得$\sup_N \sum_{n \le N} |a_n| < \infty$，且$a \in \ell^1$。
2. 在$\ell^1$上，$\lVert f_N \rVert = \max_{n \le N} |a_n|$，在最大$|a_n|$对应的单位向量$e_n$处取等。同样的论证给出$\sup_n |a_n| < \infty$。
:::

::: solution exr:omap-hamel-graph
若图像是闭的，则@thm:omap-closed-graph将使得$f$有界。该图像是$X \times \mathbb{R}$上的线性泛函$\varphi(x, t) = f(x) - t$的核，而该泛函由于$f(x) = \varphi(x, 0)$而是无界的。核$K$的闭包是一个包含$K$的子空间。由于$K$的余维数为$1$，该闭包要么是$K$，要么是整个$X \times \mathbb{R}$。如果它是$K$，那么$K$将是闭的。选取满足$\varphi(z) = 1$的$z$，并令$d > 0$为$z$到$K$的距离。每个满足$\varphi(w) \ne 0$的$w$都有$z - w/\varphi(w) \in K$，因此$\lVert w \rVert / |\varphi(w)| \ge d$，并且$\varphi$将有界。所以该图像是稠密的。
:::

::: solution exr:omap-bilinear-c00
对于固定的$y \in c_{00}$，当$k > N$时$y_k = 0$，因此$|b(x, y)| \le \big( \sum_{k \le N} k |y_k| \big) \lVert x \rVert_\infty$；对于固定的$x$，同理。因此，$b$对每个变量都有界。但$u_k = e_k / \sqrt{k}$满足$\lVert u_k \rVert_\infty \to 0$和$b(u_k, u_k) = 1$，所以$b$在$(0, 0)$处不连续。空间$c_{00}$不完备，因此@prop:omap-bilinear不适用。
:::

::: solution exr:omap-partial-sums
1. $\lVert E_n x - x \rVert^2 = \sum_{k > n} x_k^2 \to 0$。又有$\lVert (I - E_n) x \rVert \le \lVert x \rVert$，且$(I - E_n) e_{n+1} = e_{n+1}$，所以$\lVert I - E_n \rVert = 1$。
2. 在$c_0$中，$\lVert E_n x - x \rVert_\infty = \sup_{k > n} |x_k| \to 0$，所以是。在$\ell^\infty$中，$x = (1, 1, \ldots)$对所有$n$满足$\lVert E_n x - x \rVert_\infty = 1$，所以不是。
:::

::: solution exr:omap-l1-incomplete
如果$\lVert \cdot \rVert_1$完备，那么$\lVert f \rVert_1 \le \lVert f \rVert_\infty$和@prop:omap-equivalent-norms将使范数等价。函数$x^n$满足$\lVert x^n \rVert_\infty = 1$和$\lVert x^n \rVert_1 = 1/(n + 1)$，所以范数不等价。作为显式序列，令$f_n = 0$在$[0, \frac12 - \frac1n]$上，$f_n = 1$在$[\frac12, 1]$上，且在两者之间令$f_n$线性，其中$n \ge 3$。则$\lVert f_n - f_m \rVert_1 \le 1/\min(m, n)$，所以该序列是柯西序列。它在$L^1[0, 1]$中的极限是$[\frac12, 1]$的指示函数。连续极限$f$将几乎处处等于该函数，因此$f = 0$在$[0, \frac12)$上，且$f = 1$在$(\frac12, 1]$上，这是不可能的。
:::

::: solution exr:omap-lebesgue-compute
1. $D_1(t) = 1 + 2 \cos t$在$\frac{2\pi}{3}$处有零$[0, \pi]$。所以$\pi L_1 = \big[ t + 2 \sin t \big]_0^{2\pi/3} - \big[ t + 2 \sin t \big]_{2\pi/3}^{\pi} = \frac{\pi}{3} + 2\sqrt3$，且$L_1 = \frac13 + \frac{2 \sqrt3}{\pi} = 1.435991$。程序给出相同的值。
2. $L_{10} = 2.223357$、$L_{100} = 3.138780$和$L_{1000} = 4.070164$。差$L_n - \frac{4}{\pi^2} \log n$分别为$1.2902$、$1.2724$和$1.2706$。它们像$1/n$一样递减，趋近于$1.2703$附近的极限。
3. 对于$n = 1000$，该程序给出$4.070187$（$m = 16$）、$4.070165$（$m = 32$）和$4.070164$（$m = 64$）。因此$m = 32$给出六位正确数字。当$m$加倍时，误差缩小到约原来的 1/$16$，与辛普森法则相同。
:::

::: solution exr:omap-lean
```lean
import Mathlib.Analysis.Normed.Operator.Banach

variable {E F : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
  [NormedAddCommGroup F] [NormedSpace ℝ F] [CompleteSpace F]

example (T : E →L[ℝ] F) (h : Function.Surjective T) : IsOpenMap T :=
  T.isOpenMap h

example (T : E →L[ℝ] F) (hinj : Function.Injective T) (hsurj : Function.Surjective T) :
    ∃ S : F →L[ℝ] E, ∀ y, T (S y) = y :=
  ⟨(ContinuousLinearEquiv.ofBijective T (LinearMap.ker_eq_bot.mpr hinj)
      (LinearMap.range_eq_top.mpr hsurj)).symm.toContinuousLinearMap,
    fun y => ContinuousLinearEquiv.ofBijective_apply_symm_apply T _ _ y⟩
```

`ContinuousLinearMap.isOpenMap`是开映射定理，而`ContinuousLinearEquiv.ofBijective`将一个有界双射转化为具有有界逆的同构。
:::

::: solution exr:omap-open-from-inverse
1. $\tilde T$有定义，因为$T$在$M$上是$0$的，且它是线性的。它满射，因为$T$是满射，且单射，因为它的核是$\pi(M) = \{0\}$。它有界：对所有$m \in M$都有$\lVert T x \rVert = \lVert T(x - m) \rVert \le \lVert T \rVert \lVert x - m \rVert$，所以$\lVert \tilde T [x] \rVert \le \lVert T \rVert \lVert [x] \rVert$。由@thm:bsp-quotient-banach可知，$X/M$是巴拿赫空间。
2. $\lVert [x] \rVert \le \lVert x \rVert$，所以$\pi$把$B_X$映入$X/M$的开单位球。若$\lVert [x] \rVert < 1$，则存在$m \in M$使$\lVert x - m \rVert < 1$，且$\pi(x - m) = [x]$。因此，$\pi(B_X)$是开单位球。若$U$是开集且$x + \varepsilon B_X \subseteq U$，则$\pi(U)$包含以$[x]$为中心、半径为$\varepsilon$的球。因此，$\pi$是开集。
3. 由@thm:omap-bounded-inverse的第 1 部分，$\tilde T^{-1}$有界。因此，$\tilde T$把开集映为开集，且对每个开集$U$，$T(U) = \tilde T(\pi(U))$是开集。
:::

::: solution exr:omap-hellinger-ubp
$|f_x(y)| = |\langle x, T y \rangle| \le \lVert x \rVert \lVert T y \rVert \le \lVert T y \rVert$。每个$f_x$都是有界泛函，由 Cauchy-Schwarz 不等式和$y = T x$的选择，有$\lVert f_x \rVert = \lVert T x \rVert$。族$(f_x)_{\lVert x \rVert \le 1}$在 Banach 空间$H$的每一点$y$处有界，所以@thm:baire-uniform-boundedness给出$\sup_{\lVert x \rVert \le 1} \lVert T x \rVert < \infty$。
:::

::: solution exr:omap-fourier-injective
1. $G$是可积函数的积分，因此在$G' = f$几乎处处（@thm:ldiff-lebesgue-differentiation）上是绝对连续的。$G(-\pi) = 0$和$G(\pi) = \int f = \pi a_0(f) = 0$。对于$k \ge 1$，分部积分得到
$$ a_k(G) = \frac{1}{\pi} \Big[ G(t) \frac{\sin k t}{k} \Big]_{-\pi}^{\pi} - \frac{1}{k \pi} \int_{-\pi}^{\pi} f(t) \sin k t \, dt = -\frac{b_k(f)}{k} = 0 , $$
同样地，$b_k(G) = a_k(f)/k = 0$，因为边界项$G(\pm \pi) = 0$为零。
2. 对于$n \ge 1$，$\int (G - c) e^{i n x} \, dx = \pi \big( a_n(G) + i b_n(G) \big) = 0$；情形$n \le -1$是复共轭。另外，$\int (G - c) = \pi a_0 - 2 \pi c = 0$。由@thm:hilb-trig-complete，$G - c = 0$在$L^2$中，又因为$G$连续，所以$G = c$处处成立。于是$c = G(-\pi) = 0$。
3. $f = G' = 0$ 几乎处处成立。
:::

::: solution exr:omap-quotient-isometric
1. 证明表明，$T(B_{\ell^1})$的闭包包含$B_X$。乘以$t$，因为$T$是线性的。
2. 由第1部分可知存在$b_1$，满足$\lVert b_1 \rVert_1 < 1$和$\lVert y - T b_1 \rVert < \eta$。于是存在$b_2$，满足$\lVert b_2 \rVert_1 < \eta$和$\lVert y - T b_1 - T b_2 \rVert < \eta/2$。由归纳法，对$k \ge 2$存在$b_k$，满足$\lVert b_k \rVert_1 < \eta \, 2^{2-k}$，且误差小于$\eta \, 2^{1-k}$。和$b = \sum_k b_k$在$\ell^1$中收敛，且$T b = y$、$\lVert b \rVert_1 < 1 + 2 \eta$。
3. 设$y = T a \ne 0$和$s > \lVert y \rVert$。对$y/s$用第2部分，得到$b$，满足$T(s b) = y$和$\lVert s b \rVert_1 < s (1 + 2\eta)$。于是$s b - a \in M$，所以$\lVert [a] \rVert \le \lVert s b \rVert_1$。令$s \to \lVert y \rVert$、$\eta \to 0$，得$\lVert [a] \rVert \le \lVert T a \rVert$。证明给出了$\lVert T a \rVert \le \lVert [a] \rVert$，所以$\lVert \tilde T [a] \rVert = \lVert [a] \rVert$。
:::

::: solution exr:omap-condensation-1927
1. 对每个$m$，@thm:baire-uniform-boundedness的第2部分表明，满足$\sup_n \lVert T_{m, n} x \rVert = \infty$的$x$组成的集合$R_m$是剩余集。$\bigcap_m R_m$的补集是各个$R_m$的补集之并，是可数个稀疏集之并，因此是稀疏集。所以$\bigcap_m R_m$是剩余集，且由@cor:baire-category可知它稠密。
2. 令$r_1, r_2, \ldots$列出$[-\pi, \pi]$中$\pi$的有理倍数，并在$X = C_{2\pi}$上令$T_{m, n} f = S_n f(r_m)$。平移$f \mapsto f(\cdot + r_m)$以$2\pi$为周期，是$C_{2\pi}$的等距变换，且$S_n f(r_m)$是平移后的部分和在$0$处的值。所以由@prop:baire-lebesgue-constants得$\lVert T_{m, n} \rVert = L_n$，且$\sup_n L_n = \infty$。第1部分给出一个剩余集，它是函数集，且非空，其中函数的各部分和在每个$r_m$处无界。
:::

::: solution exr:omap-polya-1933
1. $\ell_j$的次数为$n - 1$，因此$\ell_j^2$的次数为$2n - 2 < 2n$，且该规则对其成立。由于$\ell_j(x_i) = 1$对$i = j$成立，而对$0$则不然，故为$\int_0^1 \ell_j^2 = \sum_i w_i \ell_j(x_i)^2 = w_j$。函数$\ell_j^2$是连续的，至少具有$0$阶连续性且不具有$0$阶连续性，因此为$w_j > 0$。该规则对$1$成立，因此为$\sum_j |w_j| = \sum_j w_j = 1$，且@prop:omap-quadrature的第一个条件成立。一个次数为$d$的多项式被精确积分一次$2n > d$，因此满足条件2，高斯规则收敛。
2. 设$|f| \le C$。由黎曼积分的定义，存在阶梯函数$s \le f \le S$，满足$\int_0^1 (S - s) < \varepsilon/2$。在$s$有限个跳跃点附近，把$s$在长度为$\eta$的区间上换成一段先降到$-C$再返回的线性函数。这样得到连续函数$g \le s$，当$\eta$很小时满足$\int (s - g) < \varepsilon/4$。同理存在连续函数$h \ge S$，满足$\int (h - S) < \varepsilon/4$。权重为正，所以$Q_n g \le Q_n f \le Q_n h$。当$n \to \infty$时，$Q_n g \to \int g > \int f - \varepsilon$且$Q_n h \to \int h < \int f + \varepsilon$。因此$Q_n f$的所有极限点都在$\int_0^1 f$的$\varepsilon$范围内，对每个$\varepsilon > 0$。
:::
