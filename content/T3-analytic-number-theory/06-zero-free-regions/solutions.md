---
title: 答案与解法
---

## 自我检验

::: answer chk:anzr-opening
1. $10^{12 (\beta - 1)} = 10^{-1}$，所以 $\beta = 1 - \frac{1}{12} = 0.9166\ldots$
2. 所有波的幅度至多为$x^{\beta - 1} \le x^{-0.01}$。所以相对误差是$x^{-0.01}$（相差$\log x$的幂次），当$x$很大时，这比@eq:anzr-error-shape好得多。
3. 不会。这个零点给出$\frac12 \le 1 - \frac{c}{\log 14.1347}$，因此$c \le \frac12 \log 14.1347 = 1.324\ldots$
:::

::: answer chk:anzr-lemmas
1. 取$A = R = 1$和$r = \frac13$时，界为$\frac{2/3}{2/3} = 1$。函数$\frac{2z}{1 + z}$在$-\frac13$处的值为$-1$，因此$1$可以达到。
2. 在半径为$R$的圆上需要$|s - \rho| \ge |s_0 - \rho|$。这由$|s - \rho| \ge \frac R2 \ge |s_0 - \rho|$得出。若存在靠近圆的零点，则会出现因子$\frac{s_0 - \rho}{s - \rho}$，该因子在此处会很大。
3. 零点的项符号相同。若去掉一个零点，上界仍然成立，但下界不再成立。在零点附近$\rho$，当$s \to \rho$从右侧趋近时，值$-\operatorname{Re} \frac1{s - \rho}$趋于$-\infty$。
:::

::: answer chk:anzr-classical
1. 对于一个接近$\sigma = 1$的零点，$\cos(\gamma \log p)$必须接近$-1$，对大多数素数而言。在高度$2\gamma$处的函数值衡量了$\cos(2\gamma \log p)$，这将接近$1$，如同在极点处的情况。若没有这一项，我们仅有$1 + \cos\theta \ge 0$，从而得到$\frac{1}{\delta + 1 - \beta} \le \frac1\delta + \dots$，这总是成立的。
2. 它说的是$\frac{3}{\delta + 1 - \beta} < \frac3\delta + 32(\dots)$。这对所有$\beta < 1$都成立，因此得不到任何信息。我们需要$a_1 > a_0$。
3. 现在处理$M = O(\sqrt{\log|t|})$，其中$R = \frac12$。所以宽度是$\sqrt{\log|t|}$的常数倍。
:::

::: answer chk:anzr-bounds
1. 一个近零点可以有$\beta = 1 - \eta$，或与之接近，此时$\sigma - \beta$可以是$0$。商$\frac{|s' - \rho|}{|s - \rho|}$无界，且@eq:anzr-compare不成立。
2. 这个区间很短。它的长度最多为 $1.5 \eta = \frac{1.5 c}{\ell}$，被积函数是 $O(\ell)$。
:::

::: answer chk:anzr-characters
1. 最后一个。模$5$只有一个实数特征不同于$\chi_0$，即勒让德符号。
2. 令$\chi'$模$3q$由$\chi$诱导。由@eq:anch-l-induced知，$L(s, \chi')$是$L(s, \chi)$或$L(s, \chi) (1 - \chi(3) 3^{-s})$。因此$\beta_1$是它的零点。但极限现在是$1 - \frac{c}{\log 6q}$，它大于$1 - \frac{c}{\log 2q}$。所以也许$\beta_1$对模$3q$不是例外情况。
3. 在$s = \frac12$处的零点有$\sigma = \frac12$，因此它不违背假设。
:::

::: answer chk:anzr-rare
1. 是的。如果$\chi^*$模$f$有零点，那么它诱导的特征也有零点，这些特征的模为$f, 2f, 3f, \dots$。对于前几个倍数$\beta_1$，仍可能落在该区域内。
2. @thm:anzr-landau有$\log(q_1 q_2)$，而$q_1 q_2$可以接近$Q^2$。这使得分母中出现$2 \log Q$。
:::

::: answer chk:anzr-siegel-zero
1. $1 - \beta \ge \frac{1}{355 \cdot 1000 \cdot 13.8155^3} = 1.07 \cdot 10^{-9}$，而$\frac{1}{\log q} = 0.0724$。这个界小了约$7 \cdot 10^7$倍。
2. $L(1, \chi) > 0$是正数$L(\sigma, \chi)$当$\sigma \to 1$时的极限，且它不等于$0$。由于$L(\beta, \chi) = 0$，函数在$\beta$和$1$之间有一个正的平均斜率。
:::

::: answer chk:anzr-general
1. 取 $\varphi(t) = \log\log t + C'$。则其宽度为 $\frac{c \theta}{\log\log t}$。这将远超已知内容。
2. 证明在高度$2\gamma$的圆盘中也用到了$\zeta$。那里$\varphi$较大，$\theta$较小。两个圆盘上的点都在$2\gamma + 1$以下。
:::

::: answer chk:anzr-computing
1. 每个含有零点的区间都会使测试$|\zeta(m)| > Dr + 3\varepsilon$失败，因为$\zeta$在那里可以任意接近$0$。算法不断把这些区间对半分割。程序在长度$2 \cdot 10^{-9}$时停止，不返回结果。
2. 对于$n = 1, \dots, 8$，数值为$1, 0, 1, 0, -1, 0, -1, 0$，和为$1, 1, 2, 2, 1, 1, 0, 0$。没有负值，且第一个值为正。因此积分@eq:anzr-l-integral在$\sigma > 0$上为正。
3. 是的，除非有舍入误差。模$q \le 10^4$的实特征$\chi \neq \chi_0$由某个$\chi_D$诱导，其中$1 < |D| \le q$（@thm:anch-real-characters），新增的零点满足$\sigma = 0$。例外零点大于$\frac12$，因为$c \le \frac{1}{4100}$。
:::

## 练习题

::: solution exr:anzr-borel-shift
设$g = f - f(a)$。则$g(a) = 0$，且在圆上$\operatorname{Re} g \le A + |f(a)|$。由第1部分，对$|z - a| \le r$，
$$ |f(z)| \le |f(a)| + \frac{2r (A + |f(a)|)}{R - r} = \frac{2r A}{R - r} + \frac{R + r}{R - r} |f(a)| . $$
第一部分中的$g$如果其边界为负，则该命题将不成立。这种情况并未发生：$\operatorname{Re} f(a)$是$\operatorname{Re} f$在圆上的平均值，因此得到$\operatorname{Re} f(a) \le A$和$A + |f(a)| \ge 0$。在第一部分的证明中，这是$2\pi A \ge 0$步，涉及$A - \operatorname{Re} f$的积分。
:::

::: solution exr:anzr-borel-equality
1. $|2A - f|^2 - |f|^2 = 4A (A - \operatorname{Re} f) \ge 0$，且$2A - f$没有零点，因为$\operatorname{Re} f \le A < 2A$。所以$|F| \le 1$，且$F(0) = 0$。由$z \mapsto F(Rz)$的施瓦茨引理，得$|F(z)| \le \frac{|z|}{R}$。（如果某点处$|F| = 1$，则由最大模原理$F$是常数，但$F(0) = 0$。）由$f = \frac{2A F}{1 + F}$得
$$ |f(z)| \le \frac{2A |F|}{1 - |F|} \le \frac{2A |z|}{R - |z|} . $$
2. 这里$2A - f = \frac{2AR}{R + z}$，所以$F(z) = \frac zR$和$\operatorname{Re} f \le A$。在$z = -r$处有$f = -\frac{2Ar}{R - r}$。导数是$\frac{2AR}{(R + z)^2}$，在$-r$处为$\frac{2AR}{(R - r)^2}$。该函数在半径为$R$的圆上有一个极点，但每个较小圆的界以及取极限也覆盖了这种情况。
:::

::: solution exr:anzr-polynomials
1. $\cos 2\theta = 2x^2 - 1$和$\cos 3\theta = 4x^3 - 3x$。和是$5 + 8x + 8x^2 - 4 + 4x^3 - 3x = 1 + 5x + 8x^2 + 4x^3 = (1 + x)(1 + 4x + 4x^2)$。这里$1 + x \ge 0$。
2. @eq:anzr-choice中的因子现在是$(\sqrt8 - \sqrt5)^2 = 0.35088\ldots$，代替了$0.07179\ldots$。误差的权重是$8 + 4 + 1 = 13$，代替了$4 + 1 = 5$。因此比值为$\frac{0.35088}{13} : \frac{0.07179}{5} = 1.88$，大高度时的常数为$\frac{975}{1.88} = 519$。（我们还需要在高度$3\gamma$处使用局部公式，且所有零点项都去掉。）
:::

::: solution exr:anzr-low-heights
1. 对于$|t| \le 14$，区域位于$\sigma \ge 1 - \frac{c}{\log 2} > 0$内。满足$\sigma > 0$的零点是非平凡零点，由@prop:anzf-no-low-zero它们满足$|\gamma| > 14$。
2. 以$\frac{17}{16} + i\gamma$为圆心的圆盘包含极点$1$，所以@lem:anzr-local不适用于$\zeta$。而$-\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + 2i\gamma)$可以约为$\frac1\delta$，使右边变成$\frac4\delta + \dots$，此时不等式什么也说明不了。
3. 函数$(s - 1) \zeta(s)$在区间$\sigma = 1$、$|t| \le 14$（@thm:gz-no-zeros-line）上连续且不为零。该线段是紧的，所以对某个$\varepsilon > 0$，函数在$1 - \varepsilon \le \sigma \le 1$、$|t| \le 14$上都不为零。令$c = \varepsilon \log 2$。这个证明没有给出$c$的数值。
:::

::: solution exr:anzr-product
设$s = \sigma + it$，其中$1 < \sigma \le 2$且$t \ge 14$。取@eq:anzf-log-derivative的实部。由@eq:anzf-b-sum，常数$B$和$\operatorname{Re} \frac1\rho$的和相消。由@eq:anzf-digamma，得$\operatorname{Re} \frac{\Gamma'}{\Gamma}(\frac s2 + 1) \le \log t + O(1)$。于是对某个绝对常数$C$
$$ -\operatorname{Re} \frac{\zeta'}{\zeta}(s) \le \tfrac12 \log t + C - \sum_\rho \operatorname{Re} \frac{1}{s - \rho} , $$
且求和中的所有项都是正的，因为$\beta \le 1 < \sigma$。设$\beta + i\gamma$是满足$\gamma > 14$的零点。把@eq:anzr-three-four-one用于$\sigma = 1 + \delta$和$t = \gamma$。在高度$\gamma$保留一个零点，在高度$2\gamma$不保留零点：
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 4 \cdot \tfrac12 \log\gamma + \tfrac12 \log 2\gamma + 5C = \frac3\delta + \tfrac52 \log\gamma + C' . $$
取@eq:anzr-choice，用$E = \frac52 \log\gamma + C'$代替$288U$，得$1 - \beta > \frac{(2 - \sqrt3)^2}{E}$。当$\gamma$很大时，它的值大于每个$c < \frac{(2 - \sqrt3)^2}{5/2}$对应的$\frac{c}{\log(\gamma + 2)}$。在任何固定高度以下只有有限个零点，且都满足$\beta < 1$。所以更小的$c$对所有高度都适用。
:::

::: solution exr:anzr-log-zeta
设$\ell$、$\eta$和$s'$如@prop:anzr-bounds的证明所示。对于$\sigma \ge 1 + \eta$，欧拉乘积给出$|\log \zeta(s)| \le \log \zeta(\sigma) \le \log(1 + \frac1\eta) = O(\log \ell)$，因为$\ell \ge \log 4 > 1$推出$\log \ell \ge 0.32$。对于$1 - \frac\eta2 \le \sigma \le 1 + \eta$，
$$ |\log \zeta(s) - \log \zeta(s')| = \Big| \int_\sigma^{1 + \eta} \frac{\zeta'}{\zeta}(x + it) \, dx \Big| \le 1.5 \, \eta \cdot O(\ell) = O(1) . $$
合起来有$\log \zeta(s) = O(\log \ell)$。该线段既不含零点也不含极点，所以这个分支是良定义的。
:::

::: solution exr:anzr-complex
1. 先设$\chi$是本原特征，所以$q \ge 3$。在@eq:anch-log-derivative-real中取$s = \sigma$时，数$\frac{\sigma + a}{2}$至多为$1.1$。由@thm:anzf-stirling，对$x > 0$有$\frac{\Gamma'}{\Gamma}(x) < \log x - \frac{1}{2x}$，因为$R(x)$递减。右边随$x$增大，在$1.1$处等于$-0.35\ldots$。所以这项有帮助，并且
$$ -\operatorname{Re} \frac{L'}{L}(\sigma, \chi) \le \tfrac12 \log \frac q\pi - \sum_\rho \operatorname{Re} \frac{1}{\sigma - \rho} . $$
现在设$\chi^*$模$f > 1$诱导$\chi$模$q$，并设$r$为素数$p$的乘积，其中$p \mid q$且$p \nmid f$。各因子$1 - \chi^*(p) p^{-s}$的贡献至多为$\sum_{p \mid r} \frac{\log p}{p - 1} \le \frac12 \log r + \frac12 \log 2$，因为对$p \ge 3$有$\frac{1}{p - 1} \le \frac12$。我们有$fr \le q$和$2 < \pi$。所以界$\frac12 \log q$成立。满足$0 < \sigma < 1$的零点对$\chi$和$\chi^*$是相同的。
2. 设$\beta$是$L(s, \chi)$的实零点。不妨设$\beta > 0$。在$t = 0$处使用@eq:anzr-three-characters，取$\sigma = 1 + \delta$、$\delta \le 0.2$。第一项小于$\frac3\delta$，而$\chi^2 \neq \chi_0$使第三项可用第1部分：
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 4 \cdot \tfrac12 \log q + \tfrac12 \log q = \frac3\delta + \tfrac52 \log q . $$
取$\delta = \frac{u}{2.5 \log q}$，其中$u = \sqrt{12} - 3$。复特征满足$q \ge 5$，所以$\delta < 0.12$。与@eq:anzr-choice相同，$1 - \beta > \frac{(2 - \sqrt3)^2}{2.5 \log q} > \frac{1}{35 \log q}$。
:::

::: solution exr:anzr-entire
由于$f$没有零点，$f = e^g$，其中$g$是整函数。阶为$1$意味着对所有大的$|z|$有$\operatorname{Re} g(z) = \log|f(z)| \le |z|^{3/2}$。使用@lem:anzr-borel-caratheodory的第2部分，取半径$r$和$2r$，以及$A = (2r)^{3/2}$。当$r$很大时，在$|z| \le r$上得到$|g(z)| \le 2 (2r)^{3/2} + 3 |g(0)|$。由@eq:cif-estimates，$g$中$z^n$的系数对所有大的$r$都是$O(r^{3/2 - n})$。当$n \ge 2$时，这随$r \to \infty$趋于$0$。所以$g(z) = a + bz$。这是@thm:ent-hadamard无零点的情形。
:::

::: solution exr:anzr-powers
由于$q_2 > q_1$，两个零点都大于$1 - \frac{c'}{\log q_1}$。由@thm:anzr-landau，其中至多一个满足$1 - \frac{c}{\log(q_1 q_2)}$。所以$\frac{c}{\log(q_1 q_2)} < \frac{c'}{\log q_1}$，即$\log q_1 + \log q_2 > (A + 1) \log q_1$。因此$q_2 > q_1^A$。当$A = 2$时，第三个这样的模大于$q_1^4$，下一个大于$q_1^8$，依此类推。
:::

::: solution exr:anzr-coefficients
1. 该方法给出$\frac{a_1}{\delta + 1 - \beta} \le \frac{a_0}{\delta} + E$，其中$E \ge 0$。如果$a_1 \le a_0$，则它对每个$\beta < 1$和每个$\delta > 0$都成立。
2. $T(\theta)(1 - \cos\theta)$在$[0, 2\pi]$上的积分是$2\pi a_0 - \pi a_1$。被积函数连续且非负。如果积分是$0$，则对$0 < \theta < 2\pi$有$T(\theta) = 0$，所以$T = 0$且$a_0 = 0$。因此$a_1 < 2a_0$。
3. 取费耶尔和$T(\theta) = 1 + 2 \sum_{k = 1}^n \big( 1 - \frac{k}{n + 1} \big) \cos k\theta = \frac{1}{n + 1} \big| \sum_{j = 0}^n e^{ij\theta} \big|^2 \ge 0$。这里$\frac{a_1}{a_0} = 2 - \frac{2}{n + 1}$。但其他系数也会很大，它们会乘上误差。
:::

::: solution exr:anzr-partial-sums
1. 如果$S(n)$都不为负，积分@eq:anzr-l-integral的被积函数非负，且在$1 \le x < 2$上为正。所以对所有$\sigma > 0$有$L(\sigma, \chi_D) > 0$，并且没有实零点$\beta > 0$。
2. 对于$D > 0$，这个特征为偶特征，且$\chi_D(D - m) = \chi_D(m)$，以及$S(D - 1) = 0$。所以$S(D - 2) = -\chi_D(D - 1) = -1$。
3. 按五项一组相加。包含$n = 5k + 1, \dots, 5k + 4$的那一组给出$\big( (5k + 1)^{-\sigma} - (5k + 2)^{-\sigma} \big) - \big( (5k + 3)^{-\sigma} - (5k + 4)^{-\sigma} \big)$。函数$x^{-\sigma}$递减且严格凸，所以一阶差分大于二阶差分。各项趋于$0$，所以各组之和为$L(\sigma, \chi_5)$，且为正数。但$S(3) = -1$。
:::

::: solution exr:anzr-small-l-one
令$r(n) = \sum_{d \mid n} \chi(d)$。这个函数是积性的，并且对$p \le y$，$r(p^k) = 1 - 1 + 1 - \dots$，其值对偶数$k$为$1$，对奇数$k$为$0$。所以对$n \le y$，若$n$是完全平方数，则$r(n) = 1$，否则$r(n) = 0$。因此$\sum_{n \le y} r(n) \le \sqrt y$。

现在用第二种方法计数。令$P = 2 \sqrt q \log q$。由@thm:anch-polya-vinogradov，$\chi$在任何区间上的和，其绝对值至多为$P$。令$U > 0$，并写出$n = dm$。满足$d \le U$的项给出
$$ \sum_{d \le U} \chi(d) \Big\lfloor \frac yd \Big\rfloor = y L(1, \chi) - y \sum_{d > U} \frac{\chi(d)}{d} + E , \qquad |E| \le U , $$
由分部求和，$d > U$上的和绝对值至多为$\frac PU$。在满足$d > U$的项中，有$m < \frac yU$；而对每个$m$，$d$上的和绝对值至多为$P$。所以$\big| \sum_{n \le y} r(n) - y L(1, \chi) \big| \le U + \frac{2yP}{U}$，而取$U = \sqrt{2yP}$得到误差$2 \sqrt{2yP}$。合起来
$$ L(1, \chi) \le \frac{1 + 2 \sqrt{2P}}{\sqrt y} = \frac{1 + 4 \sqrt{\sqrt q \log q}}{\sqrt y} \le \frac{5}{A} , $$
因为$\sqrt y \ge A \sqrt{\sqrt q \log q}$且$\sqrt q \log q \ge 1$。

对于$q = 163$，有$\sqrt q \log q = 65.03$；符号为$-1$的素数到$37$为止。所以该命题不适用于它。
:::

::: solution exr:anzr-littlewood
我们可以假设$C \ge 1$。令$v = \log\log t$，于是$\theta = v^2 e^{-v}$，并设$\varphi = 5v + \log C$。令$t_0 = e^{e^3}$，于是当$t \ge t_0$时，有$v \ge 3$。

- $\varphi$是递增的，并且至少为$15$。
- $v^2 e^{-v}$的导数是$v (2 - v) e^{-v} < 0$，所以$\theta$是递减的。在$v = 3$处它为$0.448\ldots$，因此$\theta \le \frac12$。
- $\log\frac1\theta = v - 2 \log v \le \varphi$.
- 界@eq:anzr-growth是假设。

所以$\zeta$在区域@eq:anzr-general-region内当$t \ge t_0 + 1$时没有零点。它的宽度是$\frac{1}{5600} \cdot \frac{w^2 e^{-w}}{5w + \log C}$，其中$w = \log\log(2t + 1)$。这至少为$\frac{1}{5600 (5 + \log C)} \, w e^{-w}$。而$w \ge v$，且$e^w = \log(2t + 1) \le 2 \log t$。所以宽度至少为$\frac{c \log\log t}{\log t}$，其中$c = \frac{1}{11200 (5 + \log C)}$。当$3 \le t \le t_0 + 1$时只有有限个零点，且都满足$\beta < 1$。所以对$t \ge 3$，较小的$c > 0$就行。
:::

::: solution exr:anzr-l-one-lower
1. 由@prop:anzr-bounds-l第1部分在$s = 1$处的结论，$\frac{1}{L(1, \chi)} = O(\log 2q) = O(\log q)$。且$L(1, \chi) > 0$。
2. 由@eq:anzr-bounds-l在$s = 1$处的结论，$\frac{1}{L(1, \chi)} = O\big( \log 2q + \frac{1}{1 - \beta_1} \big)$。由于$1 - \beta_1 \le \frac{c}{\log 2q}$，第一项至多是第二项的常数倍。这是下界。上界为$L(1, \chi) = (1 - \beta_1) L'(\xi, \chi)$，其中@eq:anzr-derivative-l，与@prop:anzr-effective的证明相同。点$\xi > \beta_1$是允许的，因为$\frac{c}{\log 2q} < \frac{1}{\log q}$。
3. 如果@thm:anzr-page存在，就把它略去。如果$L(s, \chi)$没有例外零点，第1部分给出$L(1, \chi) \ge \frac{c'}{\log q} \ge \frac{c'}{\log Q}$。如果有一个例外零点，那么$1 - \beta_1 \ge \frac{c}{2 \log Q}$，而第2部分的下界给出该结论。那个下界不需要$q \ge 8$。
:::

::: solution exr:anzr-vallee-poussin
在达文波特的形式中，论证用的是@exr:anzr-product。它需要$(s - 1) \zeta(s)$是阶为$1$的整函数，需要它对所有零点的乘积、函数方程，以及$\frac{\Gamma'}{\Gamma}$的大小。我们的证明只需要在$\sigma = 1$附近的圆盘内对$\zeta(s)$的一个界，以及欧拉乘积。乘积给出更优的常数，因为它在某高度处的误差为$\frac12 \log t$，而我们的误差为$32 \cdot \frac{7}{16} \log t = 14 \log t$。局部公式更容易推广：@thm:anzr-general-region只需要一个界，并且每有一个更好的界都会受益。乘积不能这样受益，因为项$\frac12 \log t$来自伽马因子。
:::

::: solution exr:anzr-page-paper
1. 令$\beta_1$为零点。由@thm:anzr-page和@prop:anzr-effective
$$ \frac{c_1}{\sqrt{q_1} \, \log^3 q_1} \le 1 - \beta_1 < \frac{c}{2 \log Q} , \qquad \text{so} \qquad \sqrt{q_1} \, \log^3 q_1 > \frac{2 c_1}{c} \log Q . $$
若$q_1 \ge \log^2 Q = \log x$，则该命题成立。否则$\log q_1 < 2 \log\log Q$，且$q_1 \ge \big( \frac{c_1}{4c} \big)^2 \frac{\log^2 Q}{(\log\log Q)^6}$。此处$\log^2 Q = \log x$和$\log\log Q = \frac12 \log\log x$。
2. 以达文波特第20章和第8.2节的形式：对所有$q \le e^{c' \sqrt{\log x}}$和$\gcd(a, q) = 1$，$\psi(x; q, a)$等于$\frac{x}{\varphi(q)}$，误差为$O(x e^{-c'' \sqrt{\log x}})$。只有$q_1$的倍数才得到@eq:anzr-two-terms的第二项。所有常数都是有效的。在对$q \le Q$求和时，把$q_1$的倍数略去，或把它们单独估计。由第1部分，这样的项很少，至多为$\frac{Q}{q_1}$。
:::

::: solution exr:anzr-compute
在`examples/`文件夹中运行命令`go test ./T3/regions -run RealZeros -timeout 5h -v -args -limit 10000`。耗时约十一分钟，共三个进程。无一例失败。

| $\lvert D \rvert \le$ | 判别式 | 第一步已足够 | $L$的值 | 最多一个$D$ | $L$的最小值 |
|---|---|---|---|---|---|
| $200$ | $122$ | $42$ | $346$ | 在$-163$处的$30$ | 在$-163$处的$0.0671$ |
| $1000$ | $607$ | $158$ | $2074$ | 在$-163$处的$30$ | 在$-163$处的$0.0671$ |
| $2000$ | $1218$ | $287$ | $4660$ | $-1411$时的$67$ | $-1411$时的$0.0237$ |
| $10000$ | $6086$ | $1157$ | $27299$ | $7213$时的$80$ | $-2787$时的$0.0223$ |

最小值缓慢下降。值小意味着$L(\frac12 + it, \chi_D)$在实轴附近有一个零点，如@ex:anzr-minus-163所示，步长也很小。文中的界已得到证明。舍入误差由容许量$10^{-10}$覆盖，但该容许量未经证明。
:::

::: solution exr:anzr-lean
Mathlib 中以 $\|z\|$替代 $r$的界限。表达式 $\frac{x}{R - x}$在 $[0, R)$上随 $x$增长，而战术 `gcongr`证明了这一步。

```lean
import Mathlib

open Metric

theorem real_part_bounds {f : ℂ → ℂ} {r R A : ℝ} {z : ℂ} (hr : 0 < r) (hrR : r < R)
    (hA : 0 < A) (hf : DifferentiableOn ℂ f (ball 0 R)) (hf0 : f 0 = 0)
    (hre : ∀ w ∈ ball (0 : ℂ) R, (f w).re ≤ A) (hz : ‖z‖ ≤ r) :
    ‖f z‖ ≤ 2 * r * A / (R - r) := by
  have hzR : z ∈ ball (0 : ℂ) R := mem_ball_zero_iff.mpr (hz.trans_lt hrR)
  have h : ‖f z‖ ≤ 2 * A * ‖z‖ / (R - ‖z‖) :=
    Complex.borelCaratheodory_zero hA hf hre (hr.trans hrR) hzR hf0
  calc ‖f z‖ ≤ 2 * A * ‖z‖ / (R - ‖z‖) := h
    _ ≤ 2 * A * r / (R - r) := by
      have : 0 < R - r := sub_pos.mpr hrR
      gcongr
    _ = 2 * r * A / (R - r) := by ring
```
:::
