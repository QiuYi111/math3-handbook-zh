---
title: 密度
---

一个小球的质量与$r^s$相比有多大？这对$\mathcal{H}^s$说明了什么？

## 定义

::: definition def:hcov-density (测度的密度)
设$\mu$是开集$\Omega \subset \mathbb{R}^n$上的 Radon 测度，设$s \ge 0$和$x \in \Omega$。$\mu$在$x$处的$s$维上密度和下密度为
$$ \Theta^{*s}(\mu, x) = \limsup_{r \to 0} \frac{\mu(\overline{B}(x, r))}{\omega_s r^s} , \qquad \Theta_*^s(\mu, x) = \liminf_{r \to 0} \frac{\mu(\overline{B}(x, r))}{\omega_s r^s} . $$ {#eq:hcov-density}
如果它们相等，那么共同的值$\Theta^s(\mu, x)$是测度在$x$处的**密度**。
:::

开球给出相同的数值，如同@sec:hcov-differentiation中那样，且两种密度都是$x$的 Borel 函数。对 Borel 集$E \subset \mathbb{R}^n$，测度$\mathcal{H}^s \llcorner E$由$(\mathcal{H}^s \llcorner E)(B) = \mathcal{H}^s(E \cap B)$定义。若对每个紧集$K$都有$\mathcal{H}^s(E \cap K) < \infty$，它就是 Radon 测度。对满足同样界的$\mathcal{H}^s$-可测集$E$也成立，因为此时$E$与某个 Borel 集只差一个零集。

::: example ex:hcov-segment-density (一条线段和一个角)
设$E \subset \mathbb{R}^2$为一条线段，且$\mu = \mathcal{H}^1 \llcorner E$。这里$\omega_1 r = 2r$。在内点处，一个小球截出的部分长度为$2r$，所以密度为$1$。在端点处，截出部分的长度为$r$，密度为$\frac12$。在$E$之外，密度为$0$。

现在在端点处再接一条线段。公共点是新曲线的角，两段长度为$r$的线段在此相接；对任意夹角，密度仍为$1$。@fig:hcov-density画出了所有$r$的商。
:::

::: figure fig:hcov-density {fig=n20-hcov-density width=0.95}
(a) 曲线$E$，由长度为$2$和$1$的两条线段组成。标出的点是端点$a$、内点$b$和角点$c$。(b) 对$x = a, b, c$，商$\mathcal{H}^1(E \cap \overline{B}(x, r)) / (2r)$关于$r$的图像。当$r$趋于$0$时，数值分别为$\frac12$、$1$和$1$。
:::

## 与 Hausdorff 测度的比较

::: theorem thm:hcov-density-comparison (用密度作比较)
设$\mu$是$\Omega$上的Radon测度，$A \subset \Omega$是Borel集，$s \ge 0$且$0 < t < \infty$。

1. 若 $\Theta^{*s}(\mu, x) \ge t$ 对所有 $x \in A$ 成立，则 $\mu(A) \ge t \, \mathcal{S}^s(A) \ge t \, \mathcal{H}^s(A)$。
2. 若对每个$x \in A$都有$\Theta^{*s}(\mu, x) \le t$，则$\mu(A) \le 2^s t \, \mathcal{H}^s(A)$。
:::

::: proof
*第一部分.* 设$\mu(A) < \infty$，$0 < t' < t$且$\delta, \varepsilon > 0$。取开集$U$，使$A \subset U \subset \Omega$且$\mu(U) \le \mu(A) + \varepsilon$。每个$x \in A$都是任意小球$\mu(\overline{B}(x, r)) \ge t' \omega_s r^s$的球心。由@thm:hcov-fill-radon，可数多个互不相交的小球$\overline{B}(x_j, r_j) \subset U$满足$2r_j \le \delta$，并覆盖$A$，至多除去一个满足$\mu(Z) = 0$的集合$Z$。因此
$$ \mathcal{S}^s_\delta(A \setminus Z) \le \sum_j \omega_s r_j^s \le \frac{1}{t'} \sum_j \mu(\overline{B}(x_j, r_j)) \le \frac{\mu(A) + \varepsilon}{t'} . $$
对集合$Z$，取开集$V$，使$Z \subset V \subset \Omega$且$\mu(V) \le \varepsilon$。每个$x \in Z$都是某个*开球*$B(x, r) \subset V$的球心，且$10r \le \delta$、$\mu(B(x, r)) \ge t' \omega_s r^s$。由@thm:ldiff-vitali-lemma的第2部分，其中有可数多个互不相交的球$B(z_i, \rho_i)$，使球$B(z_i, 5\rho_i)$覆盖$Z$。因此$\mathcal{S}^s_\delta(Z) \le \sum_i \omega_s (5\rho_i)^s \le \frac{5^s}{t'} \, \mu(V) \le \frac{5^s \varepsilon}{t'}$。令$\varepsilon \to 0$，则$\delta \to 0$，进而$t' \to t$。这就得到$t \, \mathcal{S}^s(A) \le \mu(A)$，其余部分由@prop:hcov-spherical给出。

*第二部分.* 设$\mathcal{H}^s(A) < \infty$，$t' > t$且$\varepsilon > 0$。对$k \ge 1$，设$A_k$为所有到$\mathbb{R}^n \setminus \Omega$的距离大于$\frac1k$、且对一切$0 < r \le \frac1k$满足$\mu(\overline{B}(x, r)) \le t' \omega_s r^s$的$x \in A$组成的集合。$A_k$都是Borel集，随$k$增大而增大，其并为$A$。用直径不超过$d_j \le \frac1k$的集合$U_j$覆盖$A_k$，使$\frac{\omega_s}{2^s} \sum_j d_j^s \le \mathcal{H}^s(A) + \varepsilon$。可设每个$U_j$含有点$x_j \in A_k$。若$d_j > 0$，则$U_j \subset \overline{B}(x_j, d_j)$，所以
$$ \mu(A_k \cap U_j) \le t' \omega_s d_j^s = 2^s t' \cdot \frac{\omega_s}{2^s} d_j^s . $$ {#eq:hcov-two-to-s}
若$d_j = 0$，则对所有充分小的$r$有$\mu(\{ x_j \}) \le t' \omega_s r^s$，于是又得到@eq:hcov-two-to-s，对$s = 0$也成立。对$j$求和：$\mu(A_k) \le 2^s t' (\mathcal{H}^s(A) + \varepsilon)$。令$\varepsilon \to 0$，$k \to \infty$且$t' \to t$。
:::

如同@prop:hcov-spherical，因子$2^s$来自直径不超过$d$的集合外半径为$d$的球。@exr:hcov-cantor-densities给出了康托集的两个界。

::: pitfall pit:hcov-density-zero (密度为0并不表示测度为0)
设$\mu$为直线上的勒贝格测度，$s = \frac12$。则对每个$x$都有$\Theta^{*s}(\mu, x) = 0$，但$\mu$并不为$0$。第二部分允许任意$t > 0$，它只给出：若集合$A$满足$\mu(A) > 0$，则$\mu(A) \le 2^s t \cdot \infty$。若$A$是可数个具有有限$\mathcal{H}^s$测度的集合之并，则$\Theta^{*s}(\mu, x) = 0$在$A$上确实给出$\mu(A) = 0$。
:::

::: corollary cor:hcov-density-bounds (一个集合的密度)
设$E \subset \mathbb{R}^n$是Borel集，且对每个紧集$K$都有$\mathcal{H}^s(E \cap K) < \infty$。则
$$ 2^{-s} \le \Theta^{*s}(\mathcal{H}^s \llcorner E, x) \le 1 \quad \text{for } \mathcal{H}^s\text{-almost every } x \in E , $$ {#eq:hcov-density-bounds}
且对$\mathcal{H}^s$-几乎每个$x \in \mathbb{R}^n \setminus E$，都有$\Theta^s(\mathcal{H}^s \llcorner E, x) = 0$。
:::

::: proof
设$\mu = \mathcal{H}^s \llcorner E$且$t > 0$。对$A = \{ x \notin E : \Theta^{*s}(\mu, x) \ge t \}$应用第1部分，得$t \, \mathcal{H}^s(A) \le \mu(A) = 0$。对所有$k$取$t = \frac1k$。这就是最后一条命题。

设$t > 1$，设$A$是$\{ x \in E : \Theta^{*s}(\mu, x) \ge t \}$被一个球截出的有界部分。则$t \, \mathcal{H}^s(A) \le \mu(A) = \mathcal{H}^s(A) < \infty$，因此$\mathcal{H}^s(A) = 0$。设$0 < t < 2^{-s}$，设$A$是$\{ x \in E : \Theta^{*s}(\mu, x) \le t \}$的有界部分。第二部分给出$\mathcal{H}^s(A) = \mu(A) \le 2^s t \, \mathcal{H}^s(A)$，其中$2^s t < 1$，因此$\mathcal{H}^s(A) = 0$。可数多个$t$和可数多个球就够了。
:::

第四章表明，在可求长集上，密度几乎处处为$1$。

## 容度的密度

该推论需要局部有限测度和Borel集。对容度则都不需要。第11章用这种方法估计奇异集的大小。

::: proposition prop:hcov-content-density (容度的密度)
设$s > 0$，设$A \subset \mathbb{R}^n$为任意集合。则对$\mathcal{H}^s$-几乎每个$x \in A$，
$$ \limsup_{r \to 0} \frac{\mathcal{H}^s_\infty(A \cap \overline{B}(x, r))}{\omega_s r^s} \ge 2^{-s} . $$ {#eq:hcov-content-density}
:::

::: proof
设$0 < t < 2^{-s}$且$k \ge 1$。设$E$为所有满足$|x| < k$、且对一切$0 < r \le \frac1k$有$\mathcal{H}^s_\infty(A \cap \overline{B}(x, r)) \le t \, \omega_s r^s$的$x \in A$组成的集合。$A$中使@eq:hcov-content-density不成立的点都落在这样的集合中，对某个$k$和$m \ge 2$，有$t = 2^{-s} (1 - \frac1m)$。所以只需证明$\mathcal{H}^s(E) = 0$。

设$0 < \delta \le \frac1k$和$\varepsilon > 0$。数$\mathcal{H}^s_\delta(E)$是有限的，因为$E$有界且可被有限多个小立方体覆盖。用非空集合$U_j \subset E$覆盖$E$，这些集合的直径为$d_j \le \delta$和$\omega_s 2^{-s} \sum_j d_j^s \le \mathcal{H}^s_\delta(E) + \varepsilon$。我们断言
$$ \mathcal{H}^s_\delta(U_j) \le 2^s t \cdot \omega_s 2^{-s} d_j^s . $$ {#eq:hcov-recover}
当$d_j = 0$时，两边都是$0$，因为$s > 0$。当$d_j > 0$时，取$x_j \in U_j$。则$U_j \subset A \cap \overline{B}(x_j, d_j)$，所以$\mathcal{H}^s_\infty(U_j) \le t \, \omega_s d_j^s$。在$U_j$的覆盖中，可把每个集合换成它与$U_j$的交集，其直径不超过$d_j \le \delta$。于是$\mathcal{H}^s_\delta(U_j) = \mathcal{H}^s_\infty(U_j)$，断言成立。

对$j$求和@eq:hcov-recover。则$\mathcal{H}^s_\delta(E) \le 2^s t \, (\mathcal{H}^s_\delta(E) + \varepsilon)$，再由$\varepsilon \to 0$得$\mathcal{H}^s_\delta(E) \le 2^s t \, \mathcal{H}^s_\delta(E)$。因子$2^s t$小于$1$，且该数有限，所以$\mathcal{H}^s_\delta(E) = 0$。这对所有充分小的$\delta$都成立。
:::

::: check chk:hcov-densities
1. 若$E$由$m$条从$0$出发、除此之外没有其他公共点的线段组成，求$\Theta^1(\mathcal{H}^1 \llcorner E, 0)$。为什么这不与@eq:hcov-density-bounds矛盾？
2. 设$\mu$为$\mathbb{R}^n$上的勒贝格测度。求$\Theta^s(\mu, x)$在$s < n$、$s = n$和$s > n$时的值。
3. @thm:hcov-density-comparison在$s = 0$时说明了什么？
:::
