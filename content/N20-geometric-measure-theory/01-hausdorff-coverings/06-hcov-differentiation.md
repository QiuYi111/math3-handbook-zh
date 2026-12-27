---
title: 测度的导数
---

N6 对关于勒贝格测度的积分求导，用到了极大函数。这里两个测度都是一般的，填充定理取代了它。

## 小球上的商

设$\mu$和$\nu$是开集$\Omega \subset \mathbb{R}^n$上的 Radon 测度。*支集*$\operatorname{supp} \mu$是所有满足：对每个小的$r > 0$都有$\mu(\overline{B}(x, r)) > 0$的点$x \in \Omega$构成的集合。它的补集是可数个测度为$0$的球的可数并，因此对$\mu$而言是零测集。

::: definition def:hcov-derivative (测度的导数)
对于$x \in \operatorname{supp} \mu$设
$$ \overline{D}_\mu \nu(x) = \limsup_{r \to 0} \frac{\nu(\overline{B}(x, r))}{\mu(\overline{B}(x, r))} , \qquad \underline{D}_\mu \nu(x) = \liminf_{r \to 0} \frac{\nu(\overline{B}(x, r))}{\mu(\overline{B}(x, r))} . $$ {#eq:hcov-derivative}
如果二者相等，那么它们的公共值$D_\mu \nu(x) \in [0, \infty]$称为$\nu$关于测度$\mu$在$x$处的**测度导数**。
:::

开球给出相同的数值。开球是以相同中心、较小半径的闭球的并集。闭球是以相同中心、较大半径的开球的交集。

::: lemma lem:hcov-derivative-bounds (由商得到的界)
设$A \subset \operatorname{supp} \mu$为任意集合，设$0 < \alpha < \infty$。

1. 若 $\underline{D}_\mu \nu(x) \le \alpha$ 对所有 $x \in A$ 成立，则 $\nu(A) \le \alpha \, \mu(A)$。
2. 若 $\overline{D}_\mu \nu(x) \ge \alpha$ 对所有 $x \in A$ 成立，则 $\nu(A) \ge \alpha \, \mu(A)$。
:::

::: proof
*第一部分。* 设$\mu(A) < \infty$和$\varepsilon > 0$。取开集$U \supset A$满足$\mu(U) \le \mu(A) + \varepsilon$。每个$x \in A$都是任意小的球$\overline{B} \subset U$的球心，且这些球满足$\nu(\overline{B}) \le (\alpha + \varepsilon) \mu(\overline{B})$。由@thm:hcov-fill-radon*对测度*$\nu$应用，可数个互不相交的此类球$\overline{B}_j$覆盖$A$，只差一个$\nu$的零测集。所以
$$ \nu(A) \le \sum_j \nu(\overline{B}_j) \le (\alpha + \varepsilon) \sum_j \mu(\overline{B}_j) \le (\alpha + \varepsilon) \, \mu(U) \le (\alpha + \varepsilon) ( \mu(A) + \varepsilon ) . $$
设 $\varepsilon \to 0$。

*第二部分。* 设$\nu(A) < \infty$和$0 < \varepsilon < \alpha$。取开集$U \supset A$满足$\nu(U) \le \nu(A) + \varepsilon$，并使用满足$\nu(\overline{B}) \ge (\alpha - \varepsilon) \mu(\overline{B})$的球。对测度$\mu$填充$A$。同样可得$(\alpha - \varepsilon) \mu(A) \le \nu(A) + \varepsilon$。
:::

@eq:hcov-derivative中的两个函数都是$\operatorname{supp} \mu$上的 Borel 函数。对固定的$r$和$x_k \to x$，有$\limsup_k 1_{\overline{B}(x_k, r)} \le 1_{\overline{B}(x, r)}$。如同@eq:hcov-usc中那样，若这些球始终留在一个紧子集内（该子集含于$\Omega$），就得到$\limsup_k \mu(\overline{B}(x_k, r)) \le \mu(\overline{B}(x, r))$。所以球的测度作为其球心的函数是上半连续的；作为$r$的函数它是右连续的，因此在上下极限中只需取有理数的$r$。

## 定理

::: theorem thm:hcov-differentiation (Radon 测度的微分)
设$\mu$和$\nu$是开集$\Omega \subset \mathbb{R}^n$上的Radon测度。

1. 对$\mu$-几乎每一个$x$，导数$D_\mu \nu(x)$存在且有限。
2. 设$S$为满足$x \in \Omega \setminus \operatorname{supp} \mu$的点，以及$\operatorname{supp} \mu$中满足$D_\mu \nu(x) = \infty$的点构成的集合。则$\mu(S) = 0$，且对每个 Borel 集$B \subset \Omega$，
$$ \nu(B) = \int_B D_\mu \nu \, d\mu + \nu(B \cap S) . $$ {#eq:hcov-decomposition}
:::

所以$D_\mu \nu$是$\nu$的绝对连续部分的密度，而$\nu \llcorner S$是奇异部分。如果$\nu$对于$\mu$是绝对连续的，则$\nu(B) = \int_B D_\mu \nu \, d\mu$。

::: proof
空间$\Omega$是可数个开集$\Omega'$的可数并，这些开集在$\Omega$中有紧闭包。因此在所有关于零测集的陈述中，我们可以在一个$\Omega'$中工作，在其中$\mu$和$\nu$都有限。

*第一部分。* 设$A = \{ x \in \Omega' : \overline{D}_\mu \nu(x) = \infty \}$。由@lem:hcov-derivative-bounds，对每个$\alpha > 0$都有$\mu(A) \le \frac1\alpha \nu(\Omega')$，所以$\mu(A) = 0$。现在设$0 < a < b$是有理数，令$A_{ab}$为满足$\underline{D}_\mu \nu(x) \le a$和$\overline{D}_\mu \nu(x) \ge b$的点$x \in \Omega'$的集合。该引理给出$b \, \mu(A_{ab}) \le \nu(A_{ab}) \le a \, \mu(A_{ab}) < \infty$，所以$\mu(A_{ab}) = 0$。在这些零集的并之外（至多可数），导数存在且有限。

*第二部分，$\nu$绝对连续的情形。* 设$\nu \ll \mu$，记$f = D_\mu \nu$，并设$B \subset \Omega'$为 Borel 集。使$f$不存在或为无穷大的点构成$\mu$的零测集，因而也是$\nu$的零测集。由引理第一部分，对每个$\alpha > 0$都有$\nu(\{ f = 0 \} \cap B) \le \alpha \, \mu(\Omega')$，所以这个数是$0$。对$t > 1$和$m \in \mathbb{Z}$，令$B_m = \{ x \in B : t^m \le f(x) < t^{m+1} \}$。引理给出$t^m \mu(B_m) \le \nu(B_m) \le t^{m+1} \mu(B_m)$，所以$\frac1t \int_{B_m} f \, d\mu \le \nu(B_m) \le t \int_{B_m} f \, d\mu$。对$m$求和，再令$t \to 1$。这就是$\nu(B) = \int_B f \, d\mu$。

*第二部分，一般$\nu$的情形。* 由@thm:radn-lebesgue-decomposition，有$\nu = \nu_a + \nu_s$且$\nu_a \ll \mu$，并且存在 Borel 集$Z$满足$\mu(Z) = 0$和$\nu_s(\Omega \setminus Z) = 0$。令$E$为满足$\overline{D}_\mu \nu_s(x) \ge \alpha > 0$的点$x \in \Omega' \cap \operatorname{supp} \mu \setminus Z$的集合。引理给出$\alpha \, \mu(E) \le \nu_s(E) = 0$。所以$D_\mu \nu_s = 0$，且对$\mu$-几乎每个点有$D_\mu \nu = D_\mu \nu_a$，并有$\nu_a(B) = \int_B D_\mu \nu \, d\mu$。

还需证明$\nu_s = \nu \llcorner S$。由第一部分有$\mu(S) = 0$，所以$\nu_a(S) = 0$。对$k \ge 1$，令$E_k$为满足$\underline{D}_\mu \nu(x) \le k$的点$x \in \Omega' \cap Z \cap \operatorname{supp} \mu$的集合。则$\nu(E_k) \le k \, \mu(Z) = 0$。所有$E_k$的并是$(\Omega' \cap Z) \setminus S$，所以$\nu_s(\Omega' \setminus S) = 0$。
:::

::: example ex:hcov-point-mass (一个点质量和一个密度)
在直线上，令$\mu$为勒贝格测度，令$\nu = \delta_0 + f \, dx$，其中对$x < 0$有$f(x) = 1$，对$x \ge 0$有$f(x) = 3$。对$x \ne 0$和$r < |x|$，商为$f(x)$，所以$D_\mu \nu(x) = f(x)$。在$x = 0$处，商为$\frac{\nu([-r, r])}{2r} = \frac{1 + r + 3r}{2r} = 2 + \frac{1}{2r} \to \infty$。所以$S = \{ 0 \}$且$\nu \llcorner S = \delta_0$。去掉点质量后，在$0$处的导数为$2$，而非$f(0) = 3$。这在单一点上是允许的。
:::

::: corollary cor:hcov-lebesgue-points (Radon 测度的勒贝格点)
设$\mu$是定义在$\Omega$上的Radon测度，设$1 \le p < \infty$，且设$f \colon \Omega \to \mathbb{R}^N$是一个Borel函数，满足对每一个紧集$K \subset \Omega$都有$\int_K |f|^p \, d\mu < \infty$。则对$\mu$-几乎每一个$x$
$$ \lim_{r \to 0} \frac{1}{\mu(\overline{B}(x, r))} \int_{\overline{B}(x, r)} |f(y) - f(x)|^p \, d\mu(y) = 0 . $$ {#eq:hcov-lebesgue-points}
:::

::: proof
对$q \in \mathbb{Q}^N$，测度$\nu_q = |f - q|^p \mu$是满足$\nu_q \ll \mu$的 Radon 测度。由@thm:hcov-differentiation及@thm:radn-radon-nikodym中的唯一性，对$\mu$-几乎每一个$x$有$D_\mu \nu_q(x) = |f(x) - q|^p$。令$x$为使这一结论对可数多个$q$全部成立的点。由于$|f(y) - f(x)|^p \le 2^{p-1} \big( |f(y) - q|^p + |q - f(x)|^p \big)$，@eq:hcov-lebesgue-points中平均值的上极限至多为$2^p |f(x) - q|^p$。现在令$q \to f(x)$。
:::

对$f = 1_E$和 Borel 集$E \subset \Omega$，我们得到
$$ \lim_{r \to 0} \frac{\mu(E \cap \overline{B}(x, r))}{\mu(\overline{B}(x, r))} = 1_E(x) \qquad \text{for } \mu\text{-almost every } x \in \Omega . $$

::: check chk:hcov-differentiation
1. 设$\mu = \delta_0$，设$\nu$为直线上的勒贝格测度。求$\operatorname{supp} \mu$、$D_\mu \nu$和$S$。
2. 设$\mu$为$\mathbb{R}^2$上的勒贝格测度，并设$\nu = \mathcal{H}^1 \llcorner L$，其中$L$是一条直线。求所有$x$处的$D_\mu \nu(x)$。
3. 在@lem:hcov-derivative-bounds的第一部分中，我们对$\nu$填充$A$，而没有对$\mu$填充。否则，证明中的哪个不等式会失效？
:::
