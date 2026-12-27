---
title: 弱混合扩张
---

一个系统是弱混合的，当且仅当$T \times T$对$\mu \times \mu$（@thm:wmx-forms）是遍历的。相对于一个因子，我们选取同一纤维上的两个点。设$\mathcal{Y}$是一个不变的σ-代数。它属于某个因子（@thm:edc-factors），因此可以定义@def:edc-relative的测度$\lambda = \mu \times_{\mathcal{Y}} \mu$。由@eq:edc-relative-integral可知，该测度仅依赖于$\mathcal{Y}$，而$T \times T$保持了这一性质。

::: definition def:fmr-weakly-mixing-extension (弱混合扩张)
系统$(X, \mathcal{B}, \mu, T)$是$\mathcal{Y}$的**弱混合扩展**，或是$\mathcal{Y}$所属因子的弱混合扩展，如果$T \times T$对于$\mu \times_{\mathcal{Y}} \mu$是遍历的。
:::

由于这里的$T$是遍历的，所以还有第二种表述：*在$X \times X$上的每个有界$H$，若在$T \times T$下关于$\lambda$几乎处处不变，就是该因子的函数*。也就是说，对某个$\mathcal{Y}$-可测的$h$，$H(x, x') = h(x)$几乎处处成立。若$T \times T$是遍历的，则$H$是常数。反过来，对不变的$H(x, x') = h(x)$，$\lambda$的第一投影是$\mu$，所以关于$\mu$，$h \circ T = h$几乎处处成立，于是$h$是常数。第二种表述适用于$T$是遍历映射的情形。

两个极端情况：在平凡的σ-代数上，这是弱混合。对于$\mathcal{Y} = \mathcal{B}$，测度$\lambda$位于对角线上，因此$\mathcal{B}$是它自身的弱混合扩张。

::: example ex:fmr-product (旋转乘以硬币平移)
设$R$为圆上的由无理数$\alpha$产生的旋转，设$\sigma$为在$\{0, 1\}^{\mathbb{Z}}$上以公平硬币测度定义的平移。设$T = R \times \sigma$，设$\mathcal{Y}$为第一个坐标的σ-代数。由@exr:fmr-product知，$T$是$\mathcal{Y}$的一个弱混合扩张。设$A$为满足$(x, y)$且具有$x \in [0, 0.1)$与$y_0 = 1$的集合。对于$n \ge 1$，符号$y_0, y_n, y_{2n}$相互独立。因此，由$c$可得@eq:fmr-rotation。
$$ \mu(A \cap T^{-n}A \cap T^{-2n}A) = \tfrac18 \, c(n\alpha) , \qquad \text{and the means tend to } \tfrac18 \cdot 0.005 = 0.000625 . $$
我们有 $\mathbb{E}[1_A \mid \mathcal{Y}] = \frac12 1_{[0, 0.1)}(x)$。如果将这个函数代入 $1_A$，我们会得到相同的数值 $\frac18 c(n\alpha)$。$\mu(A) = 0.05$的立方仅是 $0.000125$。
:::

这个例子说明了普遍成立的事实：在平均值中，我们可以将每个函数替换成其条件期望。首先我们需要考虑两个函数在纤维上的情况。

::: lemma lem:fmr-fiber-correlations (纤维上的相关性)
设$(X, \mathcal{B}, \mu, T)$是$\mathcal{Y}$的弱混合扩张，设$f$和$g$有界，且$\mathbb{E}[f \mid \mathcal{Y}] = 0$。则
$$ \frac1N \sum_{n=0}^{N-1} \int \big\lvert \mathbb{E}[g \cdot U^n f \mid \mathcal{Y}] \big\rvert^2 \, d\mu \to 0 . $$ {#eq:fmr-fiber-correlations}
:::

::: proof
设 $F(x, x') = f(x) \overline{f(x')}$ 和 $G(x, x') = g(x) \overline{g(x')}$。由 @eq:edc-correlation 知，该积分等于 $\int G \cdot F \circ (T \times T)^n \, d\lambda$。由于 $T \times T$ 对 $\lambda$ 是遍历的，平均遍历定理说明这些平均值趋近于 $\int G \, d\lambda \int F \, d\lambda$。由 @eq:edc-relative-integral 得 $\int F \, d\lambda = \int \lvert \mathbb{E}[f \mid \mathcal{Y}] \rvert^2 \, d\mu = 0$。
:::

::: theorem thm:fmr-weak-mixing-extension (弱混合扩张)
设$(X, \mathcal{B}, \mu, T)$为标准的、可逆的且是ergodic的，并且是不变σ-代数$\mathcal{Y}$的弱混合扩展。

1. 对于$m \ge 1$和有界$f_1, \dots, f_m$
$$ \frac1N \sum_{n=0}^{N-1} \Big( \prod_{j=1}^{m} U^{jn} f_j - \prod_{j=1}^{m} U^{jn} \mathbb{E}[f_j \mid \mathcal{Y}] \Big) \to 0 \quad \text{in } L^2(\mu) . $$ {#eq:fmr-replace}
2. 如果$\mathcal{Y}$是SZ，则$\mathcal{B}$是SZ。
:::

::: proof
*第一部分，一个函数在纤维上的平均值为$0$。* 我们考虑以下关于$m \ge 1$的命题：若$\mathbb{E}[f_i \mid \mathcal{Y}] = 0$对某个$i \le m$成立，则$u_n = \prod_{j \le m} U^{jn} f_j$的平均值趋近于$0$在$L^2(\mu)$中。关于$m$的命题蕴含了第一部分对$m$的结论。对于@eq:fmr-replace的差值是若干个相同形式的$m$乘积之和，如同@lem:fmr-telescope的证明所示。每个乘积都包含因子$U^{jn}(f_j - \mathbb{E}[f_j \mid \mathcal{Y}])$。我们通过关于$m$的归纳法来证明该命题。我们可以假设对所有$j$都有$\lvert f_j \rvert \le 1$成立。

一个因子。对于$m = 1$我们有$\int f_1 \, d\mu = \int \mathbb{E}[f_1 \mid \mathcal{Y}] \, d\mu = 0$。由于$T$是遍历的，$U^n f_1$的平均值依遍历定理趋近于$0$。

*差值。* 设 $m \ge 2$，且假设该命题对 $m - 1$ 个因子成立。设 $h \ge 0$ 和 $F_j = U^{jh} f_j \cdot \overline{f_j}$。则 $u_{n+h} \overline{u_n} = \prod_j U^{jn} F_j$。映射 $T^n$ 保持积分，所以
$$ \langle u_{n+h}, u_n \rangle = \int F_1 \cdot \prod_{j=2}^{m} U^{(j-1)n} F_j \, d\mu . $$ {#eq:fmr-extension-differences}
该乘积有$m - 1$个因子，乘以$n, 2n, \dots, (m-1)n$。由$m - 1$的第一部分可知，可将$F_2, \dots, F_m$替换为$F'_j = \mathbb{E}[F_j \mid \mathcal{Y}]$：这仅改变$n$上的平均值，且其变化趋向于$0$。新的乘积是$\mathcal{Y}$-可测的，因此也可将$F_1$替换为$F'_1 = \mathbb{E}[F_1 \mid \mathcal{Y}]$，积分值不变。所有这些函数的绝对值至多为$1$。因此，新积分的绝对值至多为$\int \lvert F'_i \rvert \, d\mu \le \lVert F'_i \rVert$，对每个$n$成立。故数$\gamma_h$满足@lem:wmx-van-der-corput。
$$ \gamma_h \le b_{ih}^{1/2} \qquad \text{with} \qquad b_l = \int \big\lvert \mathbb{E}[\overline{f_i} \cdot U^l f_i \mid \mathcal{Y}] \big\rvert^2 \, d\mu . $$ {#eq:fmr-gamma}

*对差值求平均。* 由@lem:fmr-fiber-correlations可知，$b_l$的平均值趋近于$0$。数值$b_l$非负。根据柯西-施瓦茨不等式有
$$ \frac1H \sum_{h=0}^{H-1} b_{ih}^{1/2} \le \Big( \frac1H \sum_{h=0}^{H-1} b_{ih} \Big)^{1/2} \le \Big( i \cdot \frac{1}{iH} \sum_{l=0}^{iH-1} b_l \Big)^{1/2} \to 0 \qquad (H \to \infty) . $$
所以@lem:wmx-van-der-corput给出了$m$的结论。

*第二部分.* 设 $\mu(A) > 0$ 和 $f = \mathbb{E}[1_A \mid \mathcal{Y}]$。则 $0 \le f \le 1$ 和 $\int f \, d\mu = \mu(A) > 0$。对于 $k = 1$，无需证明。对于 $k \ge 2$，取第一部分，并对所有 $j$ 使用 $m = k - 1$ 和 $f_j = 1_A$，再与 $1_A$ 取数量积。均值之差为
$$ \mu\big( A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A \big) \qquad \text{and of} \qquad \int 1_A \cdot U^n f \cdots U^{(k-1)n} f \, d\mu $$
趋近于 $0$。乘积 $U^n f \cdots U^{(k-1)n} f$是 $\mathcal{Y}$-可测的，因此最后一个积分是 $\int f \cdot U^n f \cdots U^{(k-1)n} f \, d\mu$。由 @eq:fmr-sz-functions可知其下限的期望为正。
:::

对于平凡情形$\mathcal{Y}$，1 是@thm:wmx-multiple。

::: check chk:fmr-weak-mixing-extensions
1. 斜积$F(x, y) = (x + \alpha, y + x)$是否是其第一个坐标的一个弱混合扩张？
2. 为什么第一部分不能直接从@lem:fmr-fiber-correlations推导出$m = 2$？
3. 证明需要沿$i$的倍数使用$b_l$。数字$i$从哪里来？
:::
