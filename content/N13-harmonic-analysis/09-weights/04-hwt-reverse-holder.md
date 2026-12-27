---
title: 反向霍尔德不等式
---

由霍尔德不等式，$w$在$Q$上的平均值至多为$\big( \frac{1}{|Q|} \int_Q w^{1+\varepsilon} \, dx \big)^{1/(1+\varepsilon)}$。对$A_p$权，存在常数，使得对一切立方体和某个$\varepsilon > 0$，反向不等式成立。这就是$w$的**反向霍尔德性质**。

::: theorem thm:hwt-reverse-holder (反向霍尔德不等式) {lean="none: new; the stopping argument is not in Mathlib"}
设$1 \le p < \infty$和$w \in A_p$。令$\eta = 1 - \frac{2^{-p}}{[w]_{A_p}}$，并令$\varepsilon > 0$由$2^{(n+1) \varepsilon} = \eta^{-1/2}$定义。则对每个立方体$Q$，
$$ \Big( \frac{1}{|Q|} \int_Q w^{1 + \varepsilon} \, dx \Big)^{1/(1 + \varepsilon)} \le D \, w_Q , \qquad D = 2^{p + 2} \, [w]_{A_p} . $$ {#eq:hwt-reverse-holder}
:::

证明对$w$在高度$\alpha_k = 2^{(n+1)k} w_Q$处使用停止立方体。它们覆盖$Q$中的集合$U_0 \supseteq U_1 \supseteq \dots$。在每个$U_k$的立方体中，集合$U_{k+1}$至多占据测度$dx$的一半。由@eq:hwt-share，它至多占据测度$w \, dx$的份额$\eta < 1$。所以$w(U_k)$按$\eta^k$衰减。若$\varepsilon$很小（@fig:hwt-stopping），这胜过$w^\varepsilon \approx \alpha_k^\varepsilon$的增长。

::: figure fig:hwt-stopping {fig=n13-hwt-stopping width=0.95}
单位正方形中停止立方体的图示，权的形式为到两点的距离的幂的乘积。为便于观察，高度取$\alpha_0 = w_Q$和$\alpha_1 = 3 w_Q$。左图：$U_0$的立方体。右图：$U_0$的立方体中属于$U_1$的立方体。
:::

::: proof
设$\mathcal{D}(Q)$为$Q$及其$2^n$个子立方体、子立方体的子立方体等构成的族。对$k \ge 0$，令$U_k$为$\mathcal{D}(Q)$中$w$的平均值高于$\alpha_k$的极大立方体$Q_1, Q_2, \dots$的并。$Q$上的平均值为$\alpha_0$，所以$Q$不在其中，且每个$Q_j$在$\mathcal{D}(Q)$中有一个父立方体，其平均值至多为$\alpha_k$。因此
$$ \alpha_k < w_{Q_j} \le 2^n \alpha_k . $$ {#eq:hwt-stopping}
如同@eq:hmx-stopping-outside，$w \le \alpha_k$在$Q \setminus U_k$上几乎处处成立。

*一步。* 对$\alpha_{k+1}$的停止立方体$R$满足$w_R > \alpha_k$。所以它位于$U_k$的一个立方体$Q_j$中。固定$j$，对所有立方体$R \subseteq Q_j$求和得
$$ |Q_j \cap U_{k+1}| = \sum_R |R| \le \frac{1}{\alpha_{k+1}} \int_{Q_j} w \, dx \le \frac{2^n \alpha_k}{\alpha_{k+1}} \, |Q_j| = \frac12 |Q_j| . $$
设 $E = Q_j \setminus U_{k+1}$。则 $|E| \ge \frac12 |Q_j|$，且 @eq:hwt-share得 $w(E) \ge \frac{2^{-p}}{[w]_{A_p}} \, w(Q_j)$。所以 $w(Q_j \cap U_{k+1}) \le \eta \, w(Q_j)$。我们对 $j$求和。由归纳法可知 $|U_k| \le 2^{-k} |Q|$ 和 $w(U_k) \le \eta^k \, w(Q)$ 对于 $k \ge 0$ 成立。

*和.* 集合$\bigcap_k U_k$是零集。在$Q \setminus U_0$上几乎处处有$w \le w_Q$，在$U_k \setminus U_{k+1}$上几乎处处有$w \le \alpha_{k+1}$。因此
$$ \int_Q w^{1 + \varepsilon} \, dx \le w_Q^\varepsilon \, w(Q) + \sum_{k=0}^\infty \alpha_{k+1}^\varepsilon \, w(U_k) \le w_Q^\varepsilon \, w(Q) \Big( 1 + \sum_{k=0}^\infty 2^{(n+1)(k+1) \varepsilon} \eta^k \Big) . $$
由$\varepsilon$的选取，最后一个和为$\eta^{-1/2} \sum_k \eta^{k/2} = \frac{\eta^{-1/2}}{1 - \eta^{1/2}} \le \frac{2 \eta^{-1/2}}{1 - \eta}$。这里$\frac{1}{1 - \eta} = 2^p [w]_{A_p}$。由于$p \ge 1$和$[w]_{A_p} \ge 1$，有$\eta \ge \frac12$。所以括号至多为$1 + 2 \sqrt2 \cdot 2^p [w]_{A_p} \le 4 \cdot 2^p [w]_{A_p} = D$。除以$|Q|$，可知$w^{1 + \varepsilon}$的平均值至多为$D \, w_Q^{1 + \varepsilon}$。由于$D \ge 1$，取$1 + \varepsilon$次方根得@eq:hwt-reverse-holder。
:::

这个界是一个显式级数，因此我们从不减去可能为无穷的积分。证明只对满足$|E| \ge \frac12 |Q|$的集合使用@eq:hwt-share。如果在$\eta$、$\varepsilon$和$D$中把$[w]_{A_p}$换成更大的数$A$，证明仍成立。所以$\varepsilon$和$D$只依赖于$n$、$p$以及$[w]_{A_p}$的一个上界。之后的所有常数也具有同样的性质。

## Muckenhoupt 的定理

::: theorem thm:hwt-muckenhoupt (Muckenhoupt 的定理) {lean="none: new; Mathlib has no weighted bound of a maximal function"}
设 $1 < p < \infty$，设 $w$ 为一个权重。

1. 若$w \in A_p$，则存在$q$，满足$1 < q < p$且$w \in A_q$。
2. 存在一个常数 $C$，对所有 $f \in L^p(w)$都有 $\lVert Mf \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)}$，当且仅当 $w \in A_p$。

当$w \in A_p$时，我们可以选取$q$，以及$[w]_{A_q}$和$C$的一个界，使它们只依赖于$n$、$p$和$[w]_{A_p}$的上界。
:::

::: proof
*第一部分.* 对偶权重$v = w^{1 - p'}$由@eq:hwt-dual知属于$A_{p'}$。设$\varepsilon$和$D$分别为$v$和$p'$对应的@thm:hwt-reverse-holder中的数。用$q - 1 = \frac{p - 1}{1 + \varepsilon}$定义$q$。于是$1 < q < p$，且$w^{-1/(q-1)} = w^{-(1 + \varepsilon)/(p - 1)} = v^{1 + \varepsilon}$。因此对每个立方体
$$ w_Q \Big( \frac{1}{|Q|} \int_Q w^{-1/(q-1)} \, dx \Big)^{q-1} = w_Q \Big( \frac{1}{|Q|} \int_Q v^{1 + \varepsilon} \, dx \Big)^{(p-1)/(1 + \varepsilon)} \le D^{p-1} \, w_Q \, (v_Q)^{p-1} . $$
因此 $[w]_{A_q} \le D^{p-1} [w]_{A_p}$。

*第二部分.* 若$M$在$L^p(w)$上有界，则马尔可夫不等式给出@eq:hwt-weak，且由@thm:hwt-weak得$w \in A_p$。现在令$w \in A_p$，并设$q$如第一部分所述。由@thm:hwt-weak知，$M$对测度$w \, dx$是弱型$(q, q)$。同时有$\lVert Mf \rVert_\infty \le \lVert f \rVert_\infty$，且$L^\infty(w) = L^\infty$。算子$M$在$L^q(w) + L^\infty(w)$上是次线性的，且几乎处处取有限值。因此@thm:hip-marcinkiewicz给出了$L^p(w)$上的界。
:::

如果 $w$ 包含于某个 $A_p$ 中，则由第1部分可知，所有这样的 $p$ 的集合是一个开区间 $(p_0, \infty)$，或者如果它包含 $1$，则是区间 $[1, \infty)$。

## 班级$A_\infty$与倍数

::: definition def:hwt-a-infinity ($A_\infty$ 权) {lean="none: new; Mathlib has no classes of weights"}
若一个权在某个满足$1 \le p < \infty$（@fig:hwt-classes）的$p$的$A_p$中，则它是一个**$A_\infty$权**。
:::

::: figure fig:hwt-classes {fig=n13-hwt-classes width=0.8}
直线上的权重类 $A_1 \subset A_2 \subset A_\infty$，每段含一个权重。权重 $e^x$ 不在其中任何一个类中。
:::

由@eq:hwt-share知，若集合$E$在$Q$中权重小，那么它在$Q$中所占的份额也小。反向 Hölder 不等式给出了另一个方向。对$E \subseteq Q$和$\theta = \frac{\varepsilon}{1 + \varepsilon}$，以指数$\frac1\theta$和$1 + \varepsilon$使用 Hölder 不等式得$w(E) \le |E|^\theta \big( \int_Q w^{1 + \varepsilon} \, dx \big)^{1/(1+\varepsilon)}$。因此，由@eq:hwt-reverse-holder的$D$，
$$ \frac{w(E)}{w(Q)} \le D \Big( \frac{|E|}{|Q|} \Big)^\theta \qquad (E \subseteq Q \text{ measurable}) . $$ {#eq:hwt-a-infinity}
每个$A_\infty$权都满足此式，对某个$D \ge 1$和$\theta > 0$成立。反之，若一个权对所有立方体满足@eq:hwt-a-infinity，且$D$和$\theta > 0$固定，则它是$A_\infty$权。我们不用这一结论，证明见[@stein1993，第 V 章]。

::: definition def:hwt-doubling (二倍测度) {lean="none: Mathlib has IsUnifLocDoublingMeasure, which asks for the bound at small radii only"}
$\mathbb{R}^n$上的一个 Radon 测度$\mu \ne 0$称为**二倍测度**，如果存在常数$C$，使得对所有立方体$Q$都有$\mu(2Q) \le C \mu(Q)$。
:::

设$w \in A_p$。则由@eq:hwt-share结合$Q \subset 2Q$得$w(2Q) \le 2^{np} [w]_{A_p} w(Q)$。所以对每个$A_\infty$权，$w \, dx$都是二倍的。

::: example ex:hwt-exponential (权$e^x$)
设$Q = [c - r, c + r]$和$w = e^x$。则$w(Q) = e^c (e^r - e^{-r})$，且$\frac{w(2Q)}{w(Q)} = \frac{e^{2r} - e^{-2r}}{e^r - e^{-r}} = e^r + e^{-r}$。这对$r \to \infty$没有界。所以$e^x \, dx$不是二倍测度，$e^x$不属于任何类$A_p$。
:::

二倍测度不足以保证$A_p$：Fefferman 和 Muckenhoupt 找到了不属于任何$A_p$、但其测度是二倍测度的权[@feffermanmuckenhoupt1974]。

椭圆方程解的梯度满足一个类似的不等式，右边使用更大的立方体，而盖林引理给出了更高的指数（N11，第7章）。

::: check chk:hwt-reverse-holder
1. 直线上的函数$w = |x|^{-1/2}$属于$A_1$。反向 Hölder 不等式对哪些$\varepsilon$成立？
2. 在证明@thm:hwt-reverse-holder时，为何在$\alpha_k$中取$2^{(n+1)k}$而不是$2^{nk}$？
3. 设 $w \in A_3$ 在直线上。$M$ 在 $L^4(w)$ 上有界吗？在 $L^{2.9}(w)$ 上有界吗？
:::
