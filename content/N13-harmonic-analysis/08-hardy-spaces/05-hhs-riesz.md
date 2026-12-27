---
title: Riesz变换决定
---

@def:hcz-riesz-transform的Riesz变换$R_j$也告诉我们$f$是否属于$H^1$。

::: theorem thm:hhs-riesz (Riesz变换与$H^1$) {lean="none: new; Mathlib has no singular integrals and no Hardy spaces"}
设$f \in L^1(\mathbb{R}^n)$。则$f \in H^1(\mathbb{R}^n)$当且仅当$R_1 f, \dots, R_n f$均属于$L^1(\mathbb{R}^n)$。存在仅依赖于$n$的$C$，使得
$$ \frac1C \lVert f \rVert_{H^1} \le \lVert f \rVert_1 + \sum_{j=1}^n \lVert R_j f \rVert_1 \le C \lVert f \rVert_{H^1} . $$ {#eq:hhs-riesz}
当$n = 1$时，条件为$Hf \in L^1(\mathbb{R})$。
:::

第二个不等式是@thm:hhs-singular。对于第一个不等式，我们给出$n = 1$时的证明。当$n \ge 2$时，该定理由Fefferman和Stein给出[@feffermanstein1972]，[@stein1993，第III章]中给出了证明。

$n = 1$的思路：对于实数$f$，函数$f + i Hf$是上半平面内解析函数$G$的边界值。在每个点$|G|^{1/2}$处，其值不超过其在小圆上的平均值。因此我们可以用$|f + i Hf|^{1/2} \in L^2$的最大值定理代替$|f + i Hf| \in L^1$。

::: lemma lem:hhs-square-root (解析函数的平方根) {lean="none: new; Mathlib has subharmonic functions, but no statement on powers of analytic functions"}
设$G$是开集$U \subseteq \mathbb{C}$上的全纯函数。对每个$z_0 \in U$及所有足够小的$r > 0$，有
$$ |G(z_0)|^{1/2} \le \frac{1}{2\pi} \int_0^{2\pi} |G(z_0 + r e^{is})|^{1/2} \, ds . $$ {#eq:hhs-square-root}
:::

::: proof
若$G(z_0) = 0$，则左边为$0$。若$G(z_0) \ne 0$，则$G$在围绕$z_0$的某个圆盘$D$内无零点。由@cor:cint-log-simply-connected可知，在$D$上存在一个全纯函数$g$，满足$g^2 = G$。因此$|G|^{1/2} = |g|$成立于$D$。由@prop:cif-mean-value知，$g(z_0)$是围绕$z_0$在$D$内的每一个圆周上$g$的平均值，且$|g(z_0)|$至多不超过$|g|$的平均值。
:::

@fig:hhs-subharmonic画出了围绕$G$的一个零点的圆，以及它附近的一个圆。

::: figure fig:hhs-subharmonic {fig=n13-hhs-subharmonic width=0.95}
圆$|z - z_0| = r$上关于$r = 0.4$和两个中心的函数$G(z) = z (z + 2)$：左侧为零点$z_0 = 0$，右侧为$z_0 = 0.3$。曲线$|G|$和$|G|^{1/2}$以角度为自变量，虚线表示其平均值，点表示其在$z_0$处的取值。
:::

::: proof (@thm:hhs-riesz的证明)
*$n = 1$时的第一个不等式。* 算子$H$把实函数映射为实函数。因此$\operatorname{Re} f$和$\operatorname{Im} f$的变换也可积，故只需处理实$f$。设$f, Hf \in L^1(\mathbb{R})$和$h = f + i Hf$。对$x \in \mathbb{R}$和$t > 0$，令
$$ G(x + it) = \frac i\pi \int_{\mathbb{R}} \frac{f(y)}{x + it - y} \, dy = (P_t * f)(x) + i \, (Q_t * f)(x) , \qquad Q_t(x) = \frac{x}{\pi (x^2 + t^2)} . $$
所以$G$在$t > 0$上是全纯的。对每个$\varepsilon > 0$和$t \ge \varepsilon$，有$|G(x + it)| \le \frac{1}{\pi \varepsilon} \lVert f \rVert_1$。由控制收敛定理，$G(x + it) \to 0$对满足$t \ge \varepsilon$的$|x| + t \to \infty$成立。

*边界值。* 由@thm:hmx-fatou可知，几乎处处有$P_\varepsilon * f \to f$。令$q = Q_1 - \frac{1}{\pi x} 1_{\{|x| > 1\}}$。此函数为奇函数，且$|q| \le P_1$，因为对$|x| > 1$有$q(x) = - \frac{1}{\pi x (x^2 + 1)}$。因此$Q_\varepsilon * f = H_\varepsilon f + f * q_\varepsilon$，其中$H_\varepsilon f$是@eq:hht-pointwise中的积分。当$\int q = 0$时，
$$ |f * q_\varepsilon(x)| = \Big| \int \big( f(x - y) - f(x) \big) \, q_\varepsilon(y) \, dy \Big| \le \int P_\varepsilon(y) \, |f(x - y) - f(x)| \, dy . $$
@thm:hmx-fatou的证明表明，在$f$的每个勒贝格点$x$处，右边趋于$0$。由@eq:hht-pointwise得$H_\varepsilon f \to Hf$几乎处处成立。因此对几乎每个$x$，$G(x + i\varepsilon) \to h(x)$成立。此外，取$W = H^* f + 2 Mf$时$|G(x + i\varepsilon)| \le W(x)$成立，且由@cor:hht-pointwise和@thm:ldiff-maximal-inequality得$|\{W > \alpha\}| \le \frac C\alpha \lVert f \rVert_1$。

*调和上界。* 固定$\varepsilon > 0$。函数$x \mapsto |G(x + i\varepsilon)|^{1/2}$连续，并在无穷远处趋于$0$。令$u$为其泊松延拓。由@thm:fpde-half-plane可知，它在$t > 0$上调和，在$t \ge 0$上连续。它在无穷远处也趋于$0$。对于紧支集的边界值，这一点由$P_t(x) \le \frac{1}{\pi \sqrt{x^2 + t^2}}$得出；其余边界值可以一致地很小。

对$t \ge 0$，令$V(x, t) = |G(x + i(t + \varepsilon))|^{1/2} - u(x, t)$。$V$连续，在$t = 0$处为$0$，并在无穷远处趋于$0$。若$V$在某处为正，则它有最大值$m > 0$。集合{$V = m$}在半平面$t > 0$中是闭集。由@lem:hhs-square-root和$u$的平均值性质（@thm:harm-mean-value），$V$不超过它在小圆上的平均值，所以该集合也是开集。于是对所有$t > 0$有$V = m$，这与$t = 0$时的$V = 0$矛盾。因此$V \le 0$，即
$$ |G(x + i(t + \varepsilon))|^{1/2} \le \int P_t(x - y) \, |G(y + i\varepsilon)|^{1/2} \, dy . $$ {#eq:hhs-majorant}

*极限$\varepsilon \to 0$。* 被积函数至多为$P_t(x - y) W(y)^{1/2}$。该函数可积：在$W \le 1$上它至多为$P_t(x - y)$，且集合$\{W > 1\}$的测度有限，因此由@prop:hmx-kolmogorov可知$W^{1/2}$在其上可积。由控制收敛定理，
$$ |(P_t * f)(x)| \le |G(x + it)| \le \Big( \int P_t(x - y) \, |h(y)|^{1/2} \, dy \Big)^2 \le \big( M(|h|^{1/2})(x) \big)^2 . $$
最后一步是@prop:hmx-poisson的第3部分，用于$|h|^{1/2} \in L^2$。由于$M$在$L^2$上有界，
$$ \Big\lVert \sup_{t > 0} |P_t * f| \Big\rVert_1 \le C \int |h| \, dx \le C \big( \lVert f \rVert_1 + \lVert Hf \rVert_1 \big) . $$ {#eq:hhs-poisson-maximal}

*从泊松核到$M_\Phi$。* 核$P_1$的衰减只有$x^{-2}$。但三个尺度之和衰减得更快：
$$ \Phi = \frac52 P_1 - 2 P_2 + \frac12 P_3 = \frac{60}{\pi (1 + x^2)(4 + x^2)(9 + x^2)} . $$
这里$L = 5$，所以$\lVert \Phi \rVert_{(L)} < \infty$，且$\int \Phi = 1$。我们有$\Phi_t = \frac52 P_t - 2 P_{2t} + \frac12 P_{3t}$，所以$M_\Phi f \le 5 \sup_t |P_t * f|$。由@thm:hhs-maximal和@eq:hhs-poisson-maximal得$f \in H^1$和$\lVert f \rVert_{H^1} \le C (\lVert f \rVert_1 + \lVert Hf \rVert_1)$。
:::

对实$f$这一步是必要的。对于复$f$，函数$f + i Hf$不能控制$f$：当且仅当对所有$\xi > 0$都有$\hat f(\xi) = 0$时，它为$0$。

::: corollary cor:hhs-hilbert ($H^1$上的希尔伯特变换) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
希尔伯特变换把$H^1(\mathbb{R})$映到自身，且对$f \in H^1(\mathbb{R})$有$H(Hf) = -f$。
:::

::: proof
设$f_m \to f$在$H^1$中成立，其中$f_m$是原子倍数的有限和。由@thm:hhs-singular得$Hf_m \to Hf$在$L^1$中成立，故$H(Hf_m) \to H(Hf)$几乎处处成立。由于$f_m \in L^2$，有$H(Hf_m) = -f_m$。因此$H(Hf) = -f$。现在$Hf$和$H(Hf)$属于$L^1$，而@thm:hhs-riesz给出$Hf \in H^1$。
:::

特别地，若$f$和$Hf$属于$L^1(\mathbb{R})$，则$\int f = \int Hf = 0$。

::: check chk:hhs-riesz
1. 证明在哪里用到$|G|^{1/2}$？为什么$|G|$不行？
2. $f(x) = \frac{1}{1 + x^2}$是否属于$H^1(\mathbb{R})$？$g(x) = \frac{x}{(1 + x^2)^2}$呢？
3. 对$\Phi = \frac52 P_1 - 2P_2 + \frac12 P_3$验证$\int \Phi = 1$，并求出$\Phi$在无穷远处的$x^{-2}$项和$x^{-4}$项。
:::
