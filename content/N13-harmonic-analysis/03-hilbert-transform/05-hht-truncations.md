---
title: 截断与某点处的值
---

到目前为止，$Hf$是在范数或测度意义下的极限。$Hf(x)$是否也是对几乎每个$x$的积分极限？我们略去积分中$|x - y| \le \varepsilon$的部分。对于块$f = 1_{[0,1]}$，若$x$到$0$和$1$的距离都大于$\varepsilon$，则由对称性，该部分为$0$，我们恰好得到$Hf(x)$。当$|x| < \varepsilon < \frac12$时，得到$\frac1\pi \log \frac{\varepsilon}{1 - x}$，所以$0$处的极点变成一段几乎平坦的部分（@fig:hht-truncation）。

::: definition def:hht-truncation (截断奇异积分)
设$K$是定义在$\mathbb{R}^n \setminus \{0\}$上的可测函数，满足$|K(x)| \le A |x|^{-n}$；设$\varepsilon > 0$；并设$f \in L^p(\mathbb{R}^n)$满足$1 \le p < \infty$。函数$f$以$K$为核的**截断奇异积分**为
$$ T_\varepsilon f(x) = \int_{|x - y| > \varepsilon} K(x - y) f(y) \, dy \qquad (x \in \mathbb{R}^n) . $$ {#eq:hht-truncation}
对于直线上的$K(x) = \frac{1}{\pi x}$我们写作$H_\varepsilon f$。$f$的**最大希尔伯特变换**是$H^* f(x) = \sup_{\varepsilon > 0} |H_\varepsilon f(x)|$。
:::

::: lean def:hht-truncation
:::

函数$|x|^{-n} 1_{\{|x| > \varepsilon\}}$在$L^{p'}$中对每个$p' > 1$成立，也对$p' = \infty$成立。因此由霍尔德不等式可知，该积分对每一个$x$绝对收敛。它是$x$的连续函数，因为平移在$L^p$中是连续的（@prop:lsp-translation）。所以$H^* f$是连续函数的上确界，集合$\{ H^* f > \alpha \}$是开集。@prop:plch-principal-value的截断也排除了$|x - y| \ge \frac1\varepsilon$。

::: figure fig:hht-truncation {fig=n13-hht-truncation width=0.8}
块$f = 1_{[0,1]}$在跃变点$0$附近的截断变换$H_\varepsilon f$，取$\varepsilon = 0.2, 0.05, 0.01$。在$|x| > \varepsilon$处，每个都等于$Hf$（细线）。在$x = 0$处，其值为$\frac1\pi \log \varepsilon = -0.512, -0.954, -1.466$。
:::

## Cotlar不等式

每个$H_\varepsilon$的界不足以保证对所有$\varepsilon$取上确界后有界。Cotlar不等式用N6（中心区间）的最大函数$M$作用于$f$和$Hf$，来控制这个上确界。

::: theorem thm:hht-cotlar (Cotlar不等式) {lean="none: Mathlib has no Hilbert transform"}
设$f \in L^p(\mathbb{R})$，$1 \le p < \infty$。则对每个$x \in \mathbb{R}$
$$ H^* f(x) \le 3 \, \big( M(|Hf|^{1/2})(x) \big)^2 + 220 \, Mf(x) . $$ {#eq:hht-cotlar}
特别地，$H^* f \le C ( M(Hf) + Mf )$，其中$C = 220$。
:::

我们将 $H_\varepsilon f(x)$ 与 $f$ 远场部分在靠近 $x$ 的点 $z$ 处的变换进行比较。远场部分在 $x$ 附近具有光滑的变换，因此差异很小。对于近场部分，我们使用弱估计。它控制着平方根的平均值。

::: proof
固定$x$和$\varepsilon$，并假设$Mf(x) < \infty$。令$f_1 = f$在$[x - \varepsilon, x + \varepsilon]$上，在别处$f_1 = 0$；并令$f_2 = f - f_1$。则$f_1 \in L^1 \cap L^p$，其中$\lVert f_1 \rVert_1 \le 2 \varepsilon Mf(x)$，且
$$ H_\varepsilon f(x) = \frac1\pi \int \frac{f_2(y)}{x - y} \, dy . $$

*远端部分。* 令$J = (x - \frac\varepsilon2, x + \frac\varepsilon2)$。由@lem:hht-away和@thm:hht-kolmogorov的第2部分可知，对几乎每个$z \in J$，值$H f_2(z)$等于把$z$换成$x$后的积分。对于$|x - y| > \varepsilon$，有$|z - y| \ge \frac12 |x - y|$，所以
$$ \Big| \frac{1}{x - y} - \frac{1}{z - y} \Big| = \frac{|z - x|}{|x - y| \, |z - y|} \le \frac{\varepsilon}{|x - y|^2} . $$
函数$\psi(y) = \min(\frac1\varepsilon, \frac{\varepsilon}{y^2})$在$|y|$上递减，且$\int \psi = 4$。于是由@thm:hmx-majorant得
$$ |H_\varepsilon f(x) - H f_2(z)| \le \frac1\pi \int \psi(x - y) |f(y)| \, dy \le \frac4\pi Mf(x) . $$

*在$J$上取平均。* 由$H f_2 = Hf - H f_1$可知，对几乎每个$z \in J$，
$$ |H_\varepsilon f(x)|^{1/2} \le |Hf(z)|^{1/2} + |H f_1(z)|^{1/2} + \big( \tfrac4\pi Mf(x) \big)^{1/2} . $$
我们对$z \in J$取平均值。第一项至多为$M(|Hf|^{1/2})(x)$。对于第二项，我们在测度为$\varepsilon$的集合$J$上，使用@prop:hmx-kolmogorov，指数为$1$和$\frac12$，并结合@eq:hht-weak：
$$ \frac1\varepsilon \int_J |H f_1|^{1/2} \, dz \le \frac1\varepsilon \cdot 2 \varepsilon^{1/2} \big( 9 \lVert f_1 \rVert_1 \big)^{1/2} \le 2 \big( 18 \, Mf(x) \big)^{1/2} . $$
现在由$(a + b + c)^2 \le 3 (a^2 + b^2 + c^2)$得@eq:hht-cotlar，因为$3 \big( 72 + \frac4\pi \big) < 220$。最后的结论由$(M(|g|^{1/2}))^2 \le Mg$得出，它是柯西-施瓦茨不等式用于平均数时的形式。
:::

::: corollary cor:hht-pointwise (最大界与某点处的值) {lean="none: Mathlib has no Hilbert transform"}
1. 对于$1 < p < \infty$，存在$C_p$，使得对所有$f \in L^p(\mathbb{R})$都有$\lVert H^* f \rVert_p \le C_p \lVert f \rVert_p$。存在$C_1$，使得对所有$f \in L^1(\mathbb{R})$和$\alpha > 0$都有$|\{ H^* f > \alpha \}| \le \frac{C_1}{\alpha} \lVert f \rVert_1$。
2. 对于$f \in L^p(\mathbb{R})$，其中$1 \le p < \infty$，
$$ Hf(x) = \lim_{\varepsilon \to 0} \frac1\pi \int_{|x - y| > \varepsilon} \frac{f(y)}{x - y} \, dy \qquad \text{for almost every } x . $$ {#eq:hht-pointwise}
对于$p > 1$，也有$\lVert H_\varepsilon f - Hf \rVert_p \to 0$。
:::

::: proof
*第一部分。* 对于$p > 1$，我们对$f$和$Hf$使用@prop:ldiff-maximal-lp，并使用@thm:hht-riesz。令$p = 1$，令$h = |Hf|^{1/2}$，$G = 9 \lVert f \rVert_1$。则对$t > 0$有$|\{ h > t \}| \le G t^{-2}$。对于$\beta > 0$，令$h_\beta = h$，其中在$h > \frac\beta2$处如此，在别处为$h_\beta = 0$。由@eq:hmx-power得
$$ \int h_\beta \, dx = \tfrac\beta2 \, |\{ h > \tfrac\beta2 \}| + \int_{\beta/2}^\infty |\{ h > t \}| \, dt \le \frac{4G}{\beta} . $$
由于$h \le \frac\beta2 + h_\beta$，$Mh > \beta$蕴含$M h_\beta > \frac\beta2$。由@thm:ldiff-maximal-inequality得$|\{ Mh > \beta \}| \le \frac{6}{\beta} \cdot \frac{4G}{\beta}$。所以$(Mh)^2$满足弱界，常数为$24 G$；$Mf$也满足弱界，常数为$3 \lVert f \rVert_1$。由@eq:hht-cotlar可知，$H^* f$也满足这样的弱界。

*第二部分。* 设$s$连续可微且具有紧支集。则由@prop:plch-principal-value可知，对几乎每个$x$都有$H_\varepsilon s(x) \to Hs(x)$，因为当$\varepsilon$足够小时，第二处截断在$x$处没有影响。由@prop:lsp-mollify和@thm:lsp-dense可知，此类函数在$L^p$中稠密。对于$f \in L^p$，令$\Lambda f(x) = \limsup_{\varepsilon \to 0} |H_\varepsilon f(x) - Hf(x)|$。则
$$ \Lambda f = \Lambda (f - s) \le H^*(f - s) + |H(f - s)| \qquad \text{almost everywhere.} $$
由第1部分及马尔可夫不等式，或由@eq:hht-weak可知，右边大于$\alpha$的集合的测度至多为$C \alpha^{-p} \lVert f - s \rVert_p^p$。我们可以使其任意小。因此$\Lambda f = 0$几乎处处成立。对于$p > 1$，函数$|H_\varepsilon f - Hf|$在$L^p$上以$H^* f + |Hf|$为上界，且由控制收敛定理得最后结论。
:::

::: pitfall
$H^*$这个符号不是$H$的伴随。根据@eq:hht-transpose，伴随是$-H$。
:::

::: check chk:hht-truncations
1. 求每个$\varepsilon > 0$的$H_\varepsilon 1_{[0,1]}(\frac12)$。
2. 证明@thm:hht-cotlar时在哪里用到了弱型界？为什么不用$L^p$上的界？
3. 设$f$是@eq:hht-not-integrable的函数。两种形式的@thm:hht-cotlar对$H^* f$说了什么？
:::
