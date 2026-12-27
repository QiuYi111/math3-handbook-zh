---
title: 纤维上的测度
---

设正测度的集合$A_1, \dots, A_r$构成一个生成$\mathcal{Y}$的划分。则$\mathbb{E}[f \mid \mathcal{Y}](x)$是关于测度$\mu(\,\cdot \mid A_i)$的$f$的积分，且带有$x \in A_i$。我们希望对每个$\mathcal{Y}$都存在这样的测度，即使得各部分为零测集时也成立。

::: definition def:edc-conditional-measures (条件测度)
设$(X, \mathcal{B}, \mu)$为标准概率空间，$\mathcal{Y} \subseteq \mathcal{B}$为一个σ-代数。对每个$x \in X$，定义在$\mathcal{B}$上的概率测度家族$\mu_x$是σ-代数$\mathcal{Y}$的**条件测度家族**，如果对每个有界可测函数$f$，函数$x \mapsto \int f \, d\mu_x$都是$\mathcal{Y}$-可测的，且
$$ \int f \, d\mu_x = \mathbb{E}[f \mid \mathcal{Y}](x) \qquad \text{for almost every } x . $$ {#eq:edc-conditional}
:::

@eq:edc-conditional的零测集可能依赖于$f$。关于实变量的命题 P3 给出了这样的测度（@thm:cexp-regular-exists），以及积分的公式，即分解公式。

::: theorem thm:edc-disintegration (条件测度)
设$(X, \mathcal{B}, \mu)$为标准概率空间，$\mathcal{Y} \subseteq \mathcal{B}$为一个σ-代数。

1. $\mu_x$的$\mathcal{Y}$存在。如果$\mu'_x$是$\mathcal{Y}$的条件测度，那么对于几乎每一个$x$，有$\mu'_x = \mu_x$。
2. 如果 $f$ 对 $\mu$ 可积，则对几乎每一个 $x$，$f$ 对 $\mu_x$ 可积，且 @eq:edc-conditional 成立。特别地，$\int f \, d\mu = \int \big( \int f \, d\mu_x \big) d\mu(x)$ 成立。
3. 设$\pi$是到标准空间上系统的因子映射，且设$\mathcal{Y} = \pi^{-1}\mathcal{C}$。则对每个$y \in Y$，存在概率测度$\mu_y$，满足对几乎每一个$x$有$\mu_x = \mu_{\pi(x)}$，且对$\nu$-几乎每一个$y$有$\mu_y(\pi^{-1}\{y\}) = 1$。对于每个$A \in \mathcal{B}$，函数$y \mapsto \mu_y(A)$是可测的。
4. 设$T$可逆且$\mathcal{Y}$不变。则对几乎每一个$x$有$T_* \mu_x = \mu_{Tx}$。对于第3部分的测度及一个可逆因子，这表示对$\nu$-几乎每一个$y$有$T_* \mu_y = \mu_{Sy}$。
:::

对于可数多个$f$，一个零测集就足够了。在其外部，数值$\mathbb{E}[f \mid \mathcal{Y}](x)$确定了一个正泛函，而里斯定理给出了测度。

::: proof
*存在性。* 设$X$是紧度量空间$K$的博雷尔子集。实值连续函数空间$C(K)$是可分的（@cor:sw-separable）。因此存在一个可数稠密子集$D$，它包含$1$，且是$\mathbb{Q}$上的向量空间。对于$f \in D$，选取$\mathbb{E}[f \mid \mathcal{Y}]$的一个$\mathcal{Y}$-可测版本，其中$f$限制在$X$上，并记其值为$L_x(f)$。由@thm:cexp-properties可知，存在零测集$N \in \mathcal{Y}$，使得对$x \notin N$
$$ L_x(1) = 1 , \qquad L_x(pf + qg) = p L_x(f) + q L_x(g) , \qquad \lvert L_x(f) \rvert \le \max_K \lvert f \rvert $$ {#eq:edc-functional}
对所有$f, g \in D$和$p, q \in \mathbb{Q}$，因为这些是可数个条件。对于$x \notin N$，映射$L_x$在$D$上一致连续。因此它可延拓为$C(K)$上的线性泛函，且界不变。它是正的：若$0 \le f \le 2c$，则$\lvert f - c \rvert \le c$，因此$\lvert L_x(f) - c \rvert \le c$且$L_x(f) \ge 0$。由@thm:rmk-riesz可知，存在$K$上的测度$\mu_x$，满足$L_x(f) = \int f \, d\mu_x$且$\mu_x(K) = L_x(1) = 1$。对于$x \in N$，令$\mu_x = \mu$。

*有界函数。* 设$\mathcal{H}$是$K$上有界博雷尔函数$f$的类，其中$x \mapsto \int f \, d\mu_x$是$\mathcal{Y}$-可测的，且几乎处处等于$\mathbb{E}[f \mid \mathcal{Y}]$。它包含$D$，且对线性组合封闭。若$f_n \in \mathcal{H}$一致有界且逐点收敛到$f$，则由控制收敛定理（@prop:cexp-convergence）可得$f \in \mathcal{H}$。因此$\mathcal{H}$包含$C(K)$。它也包含闭集$F$的$1_F$，因为$1_F = \lim_n \max(0, 1 - n \, d(\cdot, F))$。闭集构成一个π系，生成博雷尔集；而满足$1_B \in \mathcal{H}$的集合$B$构成一个 Dynkin 系。因此$\mathcal{H}$包含所有示性函数（@thm:salg-pi-lambda），进而包含所有有界博雷尔函数。对$f = 1_{K \setminus X}$，我们得到对几乎每一个$x$有$\mu_x(K \setminus X) = 0$。对其余的$x$，我们再次取$\mu_x = \mu$。所以这些$\mu_x$是$X$上的测度。

*唯一性*。对于几乎每一个$x$，都有$\int f \, d\mu'_x = \int f \, d\mu_x$对所有$f \in D$成立。由稠密性可知这对所有$f \in C(K)$成立，因此$\mu'_x = \mu_x$由@thm:rmk-riesz中的唯一性得出。

*第二部分。* 对于$f \ge 0$，令$f_n = \min(f, n)$。则$\int f_n \, d\mu_x$递增趋于$\int f \, d\mu_x$，且$\mathbb{E}[f_n \mid \mathcal{Y}]$递增趋于$\mathbb{E}[f \mid \mathcal{Y}]$，后者几乎处处有限。因此@eq:edc-conditional对$f$成立，由线性性对每个可积函数也成立。在$x$上积分。

*第 3 部分。* 对$f \in D$，由@thm:pspace-doob-dynkin，版本$L_x(f)$是$\pi(x)$的函数，记作$\varphi_f(\pi(x))$，其中$\varphi_f$是$Y$上的可测函数。现在用$\varphi_f(y)$代替$L_x(f)$重复此构造。它给出测度$\mu_y$，使得$\mu_y(A)$关于$y$可测，并且测度$\mu_{\pi(x)}$是$\mathcal{Y}$的条件测度。由第 1 部分，它们几乎处处等于$\mu_x$。关于纤维的结论由下面的@lem:edc-constant得出：$Y$是紧度量空间的子集，因此$Y$上有可数个连续函数$h_1, h_2, \dots$可以区分它的点。每个$h_k \circ \pi$都是$\mathcal{Y}$-可测的。因此对几乎每个$x$，方程$h_k(\pi(z)) = h_k(\pi(x))$对所有$k$成立，并且对$\mu_x$-几乎每个$z$成立，即$\pi(z) = \pi(x)$。满足$\mu_y(\pi^{-1}\{y\}) = 1$的$y$全体构成可测集，且$\nu = \pi_*\mu$。因此它的测度是$1$。

*第四部分。* 设$f \in D$。由@prop:edc-equivariance和@eq:edc-conditional，对几乎每一个$x$
$$ \int f \, d(T_* \mu_x) = \int f \circ T \, d\mu_x = \mathbb{E}[f \circ T \mid \mathcal{Y}](x) = \mathbb{E}[f \mid \mathcal{Y}](Tx) = \int f \, d\mu_{Tx} . $$ {#eq:edc-move}
由于$D$可数，一个零测集就足以对所有$f \in D$成立。因此，对几乎每一个$x$有$T_* \mu_x = \mu_{Tx}$。
:::

::: lemma lem:edc-constant ($\mathcal{Y}$的函数在各部分上为常数。)
设$\mu_x$为$\mathcal{Y}$在标准空间上的条件测度。

1. 如果$N$是$\mu$-零测集，则对几乎每一个$x$有$\mu_x(N) = 0$。
2. 设$g$几乎处处等于一个$\mathcal{Y}$-可测函数。则对几乎每一个$x$，对$\mu_x$-几乎每一个$z$有$g(z) = g(x)$。
3. 对几乎每一个$x$，对$\mu_x$-几乎每一个$z$有$\mu_z = \mu_x$。
:::

::: proof
第一部分是@eq:edc-conditional对$f = 1_N$的情形。对于第二部分，由第一部分，且由于我们可以把$g$替换为$\arctan g$，可以假设$g$是实值的、有界的且$\mathcal{Y}$-可测。于是$\mathbb{E}[g \mid \mathcal{Y}] = g$和$\mathbb{E}[g^2 \mid \mathcal{Y}] = g^2$。因此对几乎每一个$x$有$\int ( g(z) - g(x) )^2 \, d\mu_x(z) = g(x)^2 - 2 g(x)^2 + g(x)^2 = 0$。对于第三部分，对满足$f \in D$的函数$x \mapsto \int f \, d\mu_x$使用第二部分。
:::

该证明仅使用了定理的第1和第2部分。

::: example ex:edc-density (正方形上的密度)
设$\mu$在单位正方形上具有密度$x + y$，并设$\mathcal{Y}$为第一个坐标的σ-代数。过$x$的直线上的密度为$\int_0^1 (x + t) \, dt = x + \frac12$。对有界函数$f$和$A = C \times [0, 1]$，富比尼定理给出
$$ \int_A f \, d\mu = \int_C \Big( \int_0^1 f(x, t) \, \frac{x + t}{x + \frac12} \, dt \Big) \big( x + \tfrac12 \big) \, dx . $$
所以$\mu_x$是过$x$的直线上以$\frac{x + t}{x + 1/2}$为密度的测度。@fig:edc-fibers展示了其中五条。函数$y$在该直线上的均值是$\frac{3x + 2}{6x + 3}$。它从$x = 0$处的$\frac23$下降到$x = 1$处的$\frac59$。
:::

::: figure fig:edc-fibers {fig=n16-edc-fibers width=0.95 panels=2}
左图：在正方形上以$x + y$为密度的测度，以深色表示，以及五条竖直线。右图：五条竖直线上的条件测度的密度。每一条的积分均为$1$。
:::

对@sec:edc-opening和$\mathcal{Y} = \mathcal{I}$的映射，条件测度为$\delta_x \times m$，由@eq:edc-circles得证。第11章比较同一纤维上的函数，在$L^2(\mu_x)$范数下比较。定理的第4部分将这一范数沿轨道移动：
$$ \int \lvert f \circ T \rvert^2 \, d\mu_x = \int \lvert f \rvert^2 \, d\mu_{Tx} \qquad \text{for almost every } x . $$ {#eq:edc-fiber-norm}

::: pitfall pit:edc-atoms (所有答案相同的$x$的集合)
对于$\mathcal{Y} = \pi^{-1}\mathcal{C}$，测度$\mu_x$存在于$x$的纤维上。对于一般的$\mathcal{Y}$，它不一定存在于所有包含$x$的$\mathcal{Y}$集合的交集中。设$T$为无理旋转，且$\mathcal{Y} = \mathcal{I}$。$x$的双侧轨道是一个$\mathcal{I}$集合，其测度为$0$。但该系统是遍历的，因此对于几乎每一个$x$，有$\mu_x = m$。
:::

::: check chk:edc-disintegration
1. 设$\mu$是$[0, 1)$上的概率测度，且$\mathcal{Y} = \{\emptyset, [0, 1)\}$。那么$\mu_x$是什么？当$\mathcal{Y} = \mathcal{B}$时，它又是什么？
2. 在证明中，集合$D$是可数的。证明在$D = C(K)$时在哪里失效？
3. 计算单位正方形上密度为$4xy$的测度关于第一个坐标的条件测度。这个结果说明了$x$和$y$的什么关系？
:::
