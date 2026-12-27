---
title: 单调函数
---

一个增函数可以有可数多个跳跃，并且可以在零测集上上升，比如康托函数。勒贝格证明了它仍然几乎处处可导。我们用测度来证明：函数$F$的导数是测度$\mu_F$的密度，而测度$\mu_F$的奇异部分对其没有贡献。

::: proposition prop:ldiff-measure-derivative (直线上的测度的导数)
设$\nu$为$\mathbb{R}$上的博雷尔测度，它在有界集上有限，且有勒贝格分解$\nu = g \cdot m + \lambda$，其中$\lambda \perp m$（@thm:radn-lebesgue-decomposition，@thm:radn-radon-nikodym）。那么对几乎每个$x$，
$$ \lim_{k \to \infty} \frac{\nu(E_k)}{m(E_k)} = g(x) $$
对每个善于收缩到$x$的博雷尔集序列$E_k$，都有下式成立。
:::

::: proof
这里$g \ge 0$局部可积，因为$\nu$在有界集上有限。由@prop:ldiff-nicely，在$g$的每个勒贝格点处$\int_{E_k} g / m(E_k) \to g(x)$。若$E_k \subseteq B(x, r_k)$且$m(E_k) \ge \kappa \, m(B(x, r_k))$，则$\lambda(E_k) / m(E_k) \le \lambda(B(x, r_k)) / (2 \kappa r_k)$。所以只需证明：对几乎每个$x$，当$r \to 0$时$\lambda(B(x, r)) / 2r \to 0$。

存在零测集$Z$，满足$\lambda(\mathbb{R} \setminus Z) = 0$。固定$\alpha > 0$和有界开区间$J$，令$F_\alpha$为满足$\limsup_{r \to 0} \lambda(B(x, r)) / 2r > \alpha$的$x \in J \setminus Z$组成的集合。令$\varepsilon > 0$。由@thm:omeas-stieltjes和@thm:omeas-extension，有$\lambda = \mu_H$，其中$H$是递增的右连续函数，且$\lambda(J \setminus Z) = 0$是$\sum_i (H(b_i) - H(a_i))$在$J \setminus Z$的区间覆盖$(a_i, b_i]$上的下确界。取这样的覆盖，使其和小于$\varepsilon$，并把每个$(a_i, b_i]$扩大为$(a_i, b_i + \eta_i)$，使$H(b_i + \eta_i) - H(b_i) < 2^{-i} \varepsilon$。将并集截到$J$，得到开集$U \supseteq J \setminus Z$，满足$\lambda(U) < 2\varepsilon$。

每个$x \in F_\alpha$都是球$B(x, r) \subseteq U$的中心，其中$r \le 1$且$\lambda(B(x, r)) > 2 \alpha r$。@thm:ldiff-vitali-lemma的第2部分从中给出两两不交的球$B_1, B_2, \dots$，半径为$r_i$，满足$F_\alpha \subseteq \bigcup_i 5B_i$。所以
$$ m^*(F_\alpha) \le \sum_i 10 r_i \le \frac{5}{\alpha} \sum_i \lambda(B_i) \le \frac{5}{\alpha} \lambda(U) < \frac{10 \varepsilon}{\alpha} . $$
所以$F_\alpha$是零测集。$Z$与$F_\alpha$（$\alpha = 1, \frac12, \dots$，$J = (-j, j)$）的并是零测集，在其外$\lambda(B(x, r)) / 2r \to 0$。
:::

在$\lambda$是外正则时，$\mathbb{R}^n$上的证明相同。第12章说明，$\mathbb{R}^n$上在有界集上有限的每个博雷尔测度都是外正则的。

::: theorem thm:ldiff-monotone (勒贝格关于单调函数的定理)
1. 设$F : [a, b] \to \mathbb{R}$为递增函数。则$F$几乎处处可导，$F' \ge 0$可积，且
$$ \int_a^b F'(x) \, dx \le F(b) - F(a) . $$ {#eq:ldiff-monotone}
2. 每一个$F \in BV[a, b]$几乎处处可导，且具有$F' \in L^1[a, b]$。
:::

::: proof
先设$F$右连续。令$F = F(a)$在$a$左侧，$F = F(b)$在$b$右侧，并像@prop:ldiff-measure-derivative那样写$\mu_F = g \cdot m + \lambda$。对$h_k \downarrow 0$，区间$(x, x + h_k]$和$(x - h_k, x]$善于收缩到$x$（@sec:ldiff-nicely），$\mu_F$赋予它们的质量分别为$F(x + h_k) - F(x)$和$F(x) - F(x - h_k)$。所以对几乎每个$x$，两个单侧差商都趋于$g(x)$，且$F'(x) = g(x)$。还有$\int_a^b g \le \mu_F((a, b]) = F(b) - F(a)$。

对一般的递增$F$，令$G(x) = F(x^+)$（$a \le x < b$），且$G(b) = F(b)$。则$G$递增且右连续，所以$G$几乎处处可导。还有$F(y^-) = G(y^-)$和$F(y) \le G(y)$，所以
$$ G(y^-) \le F(y) \le G(y) \qquad (a < y < b) . $$
设点$x$是$F$连续的点，因此有$F(x) = G(x)$，且$G$可导。除一个零测集外的所有点都是这样的点，因为$F$仅有可数个间断点（@thm:bv-jumps）。已知$\varepsilon > 0$，在$z$接近$x$时有$|G(z) - G(x) - G'(x)(z - x)| \le \varepsilon |z - x|$，令$z \uparrow y$可得对$G(y^-)$也成立相同的上界。所以$F(y)$位于两个距离$G(x) + G'(x)(y - x)$不超过$\varepsilon |y - x|$的数之间，且$F'(x) = G'(x)$。于是有$\int_a^b F' \le G(b) - G(a) \le F(b) - F(a)$，因为$G(a) \ge F(a)$。

第2部分由第1部分和@thm:bv-jordan推出，因为$F = F(a) + F_+ - F_-$，且$F_+$和$F_-$递增。
:::

不等式@eq:ldiff-monotone可能严格成立，原因有两个：跳跃和奇异连续部分。对于康托函数，$\int_0^1 c' = 0 < 1$。@fig:ldiff-monotone展示了@ex:bv-jumps的跳跃。由@thm:ldiff-ftc可知，在每一个区间上，@eq:ldiff-monotone取等号当且仅当$F$是绝对连续的。

::: figure fig:ldiff-monotone {fig=n6-ldiff-monotone width=0.95}
左图：@ex:bv-jumps中的递增函数$F(x) = \frac{x}{2} + \sum 2^{-j}$，对满足$\frac1j \le x$的$j \ge 2$求和（黑色），以及其导数的积分$\frac{x}{2}$（强调色）。右图：$h = 0.01$时的差商$(F(x + h) - F(x)) / h$。它们除在跳跃左侧的短区间外都等于$\frac12$，在那些区间上很大（在$6$处截断）。所以几乎处处$F' = \frac12$，且$\int_0^1 F' = \frac12 < 1 = F(1) - F(0)$。
:::

::: check chk:ldiff-monotone
1. 设$F = \mathbf{1}_{[1/2, 1]}$在$[0, 1]$上。求几乎处处的$F'$，并比较$\int_0^1 F'$与$F(1) - F(0)$。
2. 设$F(x) = x + c(x)$在$[0, 1]$上，其中$c$是康托函数。求$\int_0^1 F'$。
3. 在证明@prop:ldiff-measure-derivative时，为何使用@thm:ldiff-vitali-lemma的第2部分而非第1部分？
:::
