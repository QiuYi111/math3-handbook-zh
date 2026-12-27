---
title: 因子上的函数作为标量
---

第11章使用线性代数，其中因子上的函数扮演数的角色。这些空间是标准空间，$\pi$是因子映射，$\mathcal{Y} = \pi^{-1}\mathcal{C}$，$\lambda = \mu \times_{\mathcal{Y}} \mu$。函数都是复值函数。

对于$f, g \in L^2(\mu)$，乘积$f \overline{g}$可积。函数$\mathbb{E}[f \overline{g} \mid \mathcal{Y}]$是$f$与$g$的**条件标量积**。它在$x$处的值是$L^2(\mu_x)$中的标量积，其积分是$\langle f, g \rangle$。对于有界的$\mathcal{Y}$-可测函数$h$，有$\mathbb{E}[h f \overline{g} \mid \mathcal{Y}] = h \, \mathbb{E}[f \overline{g} \mid \mathcal{Y}]$，所以$h$是标量。

::: proposition prop:edc-conditional-cs (Cauchy-Schwarz 不等式的条件形式)
设$\mathcal{Y}$为任意概率空间的子σ-代数，设$f, g \in L^2(\mu)$。则几乎处处
$$ \big\lvert \mathbb{E}[f \overline{g} \mid \mathcal{Y}] \big\rvert^2 \le \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}] \; \mathbb{E}[\lvert g \rvert^2 \mid \mathcal{Y}] . $$ {#eq:edc-cs}
:::

::: proof
令$a = \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}]$，$b = \mathbb{E}[\lvert g \rvert^2 \mid \mathcal{Y}]$，$c = \mathbb{E}[f \overline{g} \mid \mathcal{Y}]$。对每个复数$s$，几乎处处
$$ 0 \le \mathbb{E}[\lvert f - s g \rvert^2 \mid \mathcal{Y}] = a - 2 \operatorname{Re}(\overline{s} c) + \lvert s \rvert^2 b . $$
一个零测集就足以涵盖实部和虚部均为有理数的所有$s$。右边关于$s$连续，所以在这个零测集之外，对所有$s \in \mathbb{C}$，它至少为$0$。取这样的一个点。若$b > 0$，令$s = \frac cb$。这得到$a - \frac{\lvert c \rvert^2}{b} \ge 0$。若$b = 0$，则对所有$s$有$2 \operatorname{Re}(\overline{s} c) \le a$，所以$c = 0$。
:::

和数的情况一样，由此可得$f \mapsto \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}]^{1/2}$的三角不等式。

定义在一条纤维上两个点处的函数，在每条纤维上像矩阵一样作用。

::: definition def:edc-convolution (沿因子卷积)
设$H$是定义在$X \times X$上的有界可测函数，且$f \in L^2(\mu)$。则
$$ (H * f)(x) = \int H(x, x') \, f(x') \, d\mu_x(x') . $$ {#eq:edc-convolution}
:::

只有$H$在$X \times_Y X$上的值是重要的。对于$H = 1$，我们得到$\mathbb{E}[f \mid \mathcal{Y}]$。对于映射@ex:edc-skew在其第一个坐标和$H = e^{2\pi i(y - y')}$上的函数$H * f$，它是$e^{2\pi i y} \int_0^1 f(x, t) \, e^{-2\pi i t} \, dt$，即每个圆上傅里叶级数的一项。

::: proposition prop:edc-convolution (卷积的规则)
令$\lVert H \rVert_\infty$为$H$在$L^\infty(\lambda)$中的范数。

1. $H * f$几乎处处有定义且可测，且$\lvert H * f \rvert^2 \le \lVert H \rVert_\infty^2 \, \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}]$。在$\lambda$的零测集上改变$H$，在$\mu$的零测集上改变$f$，只会使$H * f$在一个零测集之外发生改变。
2. 对每个有界的$\mathcal{Y}$-可测函数$h$，$H * (hf) = h \, (H * f)$几乎处处成立。
3. 若$T$和$S$可逆，则$U(H * f) = \big( H \circ (T \times T) \big) * (Uf)$几乎处处成立。
:::

::: proof
*第1部分.* 对几乎每个$x$，有$f \in L^2(\mu_x)$。若$H = 0$对$\lambda$几乎处处成立，则由@prop:edc-relative得$\int \int \lvert H(x, x') \rvert \, d\mu_x(x') \, d\mu(x) = 0$。所以对几乎每个$x$，对$\mu_x$-几乎每个$x'$有$H(x, x') = 0$，且$H * f = 0$。对$f$，用@lem:edc-constant的第1部分。所以可设$\lvert H \rvert \le \lVert H \rVert_\infty$处处成立。$L^2(\mu_x)$中的柯西-施瓦茨不等式给出上界。对$H = 1_{A \times B}$和有界的$f$，该函数为$1_A(x) \int_B f \, d\mu_x$，它可测。由 π-λ 定理和一致极限，得到所有有界$H$的情形。一般的$f$是有界函数$f 1_{\{\lvert f \rvert \le n\}}$的极限，在$L^1(\mu_x)$中用控制收敛。

*第2部分.* 由@lem:edc-constant，对几乎每个$x$，对$\mu_x$-几乎每个$x'$有$h(x') = h(x)$。

*第3部分.* 由@thm:edc-disintegration，对几乎每个$x$有$\mu_{Tx} = T_*\mu_x$。所以$(H * f)(Tx) = \int H(Tx, Tx') \, f(Tx') \, d\mu_x(x')$。
:::

后两个结论是关于一个在$T \times T$下不变的核$H$。

::: lemma lem:edc-kernel-detects (核给出一个函数)
设$T$和$S$可逆，$T$遍历。设$H$有界，且对$\lambda$几乎处处有$H \circ (T \times T) = H$。假设$H$不几乎处处等于常数。则存在有界函数$g$使$F = H * g - \mathbb{E}[H * g \mid \mathcal{Y}] \ne 0$。此外，$F = H' * g$对某个有界$H'$成立，其中$H' \circ (T \times T) = H'$几乎处处成立。
:::

::: proof
令$k(x') = \int H(z, x') \, d\mu_{x'}(z)$。对几乎每个$x$，对$\mu_x$-几乎每个$z$有$\mu_z = \mu_x$（@lem:edc-constant）。所以由富比尼定理
$$ \mathbb{E}[H * g \mid \mathcal{Y}](x) = \int \int H(z, x') \, g(x') \, d\mu_x(x') \, d\mu_x(z) = \int k(x') \, g(x') \, d\mu_x(x') . $$
所以$F = H' * g$，其中$H'(x, x') = H(x, x') - k(x')$，且$\lvert H' \rvert \le 2 \lVert H \rVert_\infty$几乎处处成立。对几乎每个$x'$，@thm:edc-disintegration的第4部分和$H$的不变性给出
$$ k(Tx') = \int H(Tz, Tx') \, d\mu_{x'}(z) = \int H(z, x') \, d\mu_{x'}(z) = k(x') . $$
所以$H'$也不变。由于$T$遍历，$k$几乎处处为常数。

假设对所有有界$g$都有$H' * g = 0$。取$g$为$C(K)$中的可数稠密连续函数集，其中$K$是包含$X$的紧度量空间。则对几乎每个$x$，对所有这样的$g$有$\int H'(x, x') g(x') \, d\mu_x(x') = 0$，所以对$\mu_x$-几乎每个$x'$有$H'(x, x') = 0$。由@prop:edc-relative，对$\lambda$几乎处处有$H = k(x')$。这是常数，与假设矛盾。
:::

没有不变性，该引理不成立。取$H(x, x') = k(x')$时，对每个$g$，函数$H * g = \mathbb{E}[k g \mid \mathcal{Y}]$都属于因子。

::: lemma lem:edc-kernel-compact (每条纤维上的轨道是几乎有限的)
设$T$和$S$可逆，设$H$有界且在$\lambda$上几乎处处有$H \circ (T \times T) = H$，设$g$有界，$F = H * g$，$0 < \varepsilon < 1$。

1. 存在集合$B \in \mathcal{Y}$满足$\mu(B) > 1 - \varepsilon$，及有界函数$g_1, \dots, g_r$，使得对几乎每个$x \in B$，
$$ \min_{j \le r} \lVert U^n F - g_j \rVert_{L^2(\mu_x)} < \varepsilon \qquad \text{for all } n \in \mathbb{Z} . $$ {#eq:edc-net}
2. 若$T$是遍历的，则存在这样的函数，使得@eq:edc-net对几乎每个$x \in X$成立。
:::

::: proof
*第1部分.* 设$\lvert g \rvert \le c$，$c > 0$。具有有界$a_i, b_i$的有限和$K(x, x') = \sum_{i \le s} a_i(x) \, b_i(x')$在$L^2(\lambda)$中稠密。选一个满足$\int \lvert H - K \rvert^2 \, d\lambda < \frac{\varepsilon^3}{4c^2}$。令$q(x) = \int \int \lvert H - K \rvert^2 \, d\mu_x \, d\mu_x$，$B = \{ q \le \frac{\varepsilon^2}{4c^2} \}$。函数$q$是$\mathcal{Y}$-可测的，且$\int q \, d\mu = \int \lvert H - K \rvert^2 \, d\lambda$。所以由马尔可夫不等式得$\mu(B) > 1 - \varepsilon$。

由@prop:edc-convolution的第3部分，$U^n F = H * (U^n g)$。对$x \in B$和$\lvert f \rvert \le c$，柯西-施瓦茨不等式给出$\lVert (H - K) * f \rVert_{L^2(\mu_x)}^2 \le c^2 q(x) \le \frac{\varepsilon^2}4$。所以对几乎每个$x \in B$及所有$n$，函数$U^n F$与$K * (U^n g) = \sum_i a_i \, \mathbb{E}[b_i \, U^n g \mid \mathcal{Y}]$的距离至多为$\frac\varepsilon2$。这些系数在$\mu_x$上为常数，其上界只依赖于$c$和$b_i$。所以系数向量属于$\mathbb{C}^s$中的一个有界集。该集有一个有限网$v^{(1)}, \dots, v^{(r)}$，其精细程度足以使$g_j = \sum_i v^{(j)}_i a_i$具有所述性质。

*第2部分.* 由遍历性，对几乎每个$x$，存在最小的$m(x) \ge 0$满足$T^{m(x)} x \in B$。在零测集之外，$m$是$\mathcal{Y}$-可测的，所以对几乎每个$\mu_x$，它是常数。将$g_j$换为$g'_j(x) = g_j(T^{m(x)} x)$。令$m = m(x)$，则由@eq:edc-fiber-norm得$\lVert U^n F - g'_j \rVert_{L^2(\mu_x)} = \lVert U^{n - m} F - g_j \rVert_{L^2(\mu_{T^m x})}$，且对某个$j$，它小于$\varepsilon$。
:::

::: check chk:edc-module
1. 设$\mathcal{Y} = \{\emptyset, X\}$。@eq:edc-cs和@eq:edc-convolution说明了什么？
2. 设 $\mathcal{Y} = \mathcal{B}$。$H * f$是多少？
3. 设$H = e^{2\pi i (y - y')}$，取@ex:edc-skew的映射$(x, y) \mapsto (x + \alpha, y + x)$。证明$H$不变，并求出满足$H * g = e^{2\pi i y}$的$g$。
:::
