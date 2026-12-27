---
title: 标记与坎贝尔定理
---

地震有发生时间和震级，保险索赔有发生时间和金额。给每个点$X_i$附上一个随机标记$Y_i$，取值于第二个波兰空间$M$。标记的分布可能依赖于点的位置，由一个从$S$到$M$的概率核$K$给出（@def:cexp-kernel）。

::: theorem thm:ppp-marking (标记定理) {lean="none: the marking theorem needs the Laplace functional of a Poisson process, which is not in Lean yet"}
设$N$是定义在$S$上的泊松点过程，其点为$X_i$，强度为$\Lambda$。假设在给定$\kappa, X_1, X_2, \ldots$的条件下，标记$Y_1, Y_2, \ldots$条件独立，且$Y_i$服从分布$K(X_i, \cdot)$。则点对$(X_i, Y_i)$构成定义在$S \times M$上的泊松点过程，其强度$\hat\Lambda$由下式给出。
$$ \hat\Lambda(A \times B) = \int_A K(x, B) \, \Lambda(dx) . $$ {#eq:ppp-marked-intensity}
若对每个$x$都有$K(x, \cdot) = \nu$，则$\hat\Lambda = \Lambda \otimes \nu$。
:::

::: proof
对博雷尔集$C \subseteq S \times M$，令$\hat\Lambda(C) = \int K(x, \{y : (x, y) \in C\}) \, \Lambda(dx)$。这是一个测度，它满足@eq:ppp-marked-intensity，并且是 σ-有限的，因为$\hat\Lambda(S_n \times M) = \Lambda(S_n)$。对$S \times M$上可测的$g \ge 0$，积分为$\int g \, d\hat\Lambda = \int \int g(x, y) \, K(x, dy) \, \Lambda(dx)$；先对指示函数成立，再对简单函数成立，最后由单调收敛定理对所有$g \ge 0$成立。

设$\hat N$为这些点对构成的点过程，令$e^{-F(x)} = \int e^{-g(x, y)} \, K(x, dy) \in [0, 1]$，当积分$0$时取$F(x) = \infty$。给定各点的位置，标记相互独立，因此
$$ \mathbb{E}\Big[\exp\Big(-\int g \, d\hat N\Big) \Bigm| \kappa, X_1, X_2, \ldots\Big] = \prod_{i=1}^{\kappa} e^{-F(X_i)} = \exp\Big(-\int F \, dN\Big) . $$
对于$\kappa = \infty$，使用有限乘积和控制收敛定理。由@eq:ppp-laplace得，
$$ \begin{aligned} L_{\hat N}(g) &= \exp\Big(-\int (1 - e^{-F(x)}) \, \Lambda(dx)\Big) \\ &= \exp\Big(-\int \int (1 - e^{-g(x, y)}) \, K(x, dy) \, \Lambda(dx)\Big) \\ &= \exp\Big(-\int (1 - e^{-g}) \, d\hat\Lambda\Big) . \end{aligned} $$
由@prop:ppp-laplace可知，$\hat N$是一个强度为$\hat\Lambda$的泊松点过程。
:::

具有此类标记的过程称为**标记泊松过程**。减薄是$M = \{0, 1\}$的情形。对于给定的核，标记的存在性由@thm:kext-ionescu-tulcea给出。其第一项是整个序列$(\kappa, X_1, X_2, \ldots)$，它是波兰空间$D$中的一个元素。后面的各项是$M$中的$Y_1, Y_2, \ldots$，状态空间是$D$与$M$的不相交并集。

::: example ex:ppp-quake-marks (以震级为标记)
把开篇的地震作为时间上的点，把震级作为标记。假设标记与时间相互独立，并且都服从同一分布$\nu$。在$457$次地震中，有$30$次的震级达到$8$或以上，所以估计$\nu([8, \infty)) = 30/457$。由@thm:ppp-marking，大地震在时间上的强度为每年$\frac{457}{30} \cdot \frac{30}{457} = 1$次，并且它们与小地震相互独立。一年中没有大地震的概率为$e^{-1} = 0.368$。所以在$30$年中，预计有这样的年份$11.0$个，而记录中有$9$个。@fig:ppp-marks把标记画成高度。
:::

::: figure fig:ppp-marks {fig=p4-ppp-marks width=1.0 panels=2}
时间上的点，标记用高度表示。(a) 在$[0, 20]$上速率为$2$的模拟泊松过程，带有独立的指数标记，均值为$1$，使用 numpy 种子$4$。(b) $457$次地震及其震级。震级为$8$或以上的$30$次地震用较大的点表示。
:::

## 对各点的求和

**坎贝尔定理**给出了点上求和的分布，例如所有索赔的总和。

::: theorem thm:ppp-campbell (坎贝尔定理) {lean="none: this library has only the mean for a nonnegative function, not the integrable case and parts 2 to 4"}
设$N$为$S$上的点过程，强度为$\Lambda$，点为$X_i$，并设$f \colon S \to \mathbb{R}$可测。

1. 若$f \ge 0$或$\int \lvert f \rvert \, d\Lambda < \infty$，则$\mathbb{E}\big[\sum_i f(X_i)\big] = \int f \, d\Lambda$。在第二种情况下，级数几乎必然绝对收敛。

设$N$也是泊松点过程，强度$\Lambda$为 σ-有限。

2. 若$f$和$g$关于$\Lambda$可积且平方可积，则
$$ \operatorname{Var}\Big(\sum_i f(X_i)\Big) = \int f^2 \, d\Lambda , \qquad \operatorname{Cov}\Big(\sum_i f(X_i), \sum_i g(X_i)\Big) = \int f g \, d\Lambda . $$
3. 若$\int \min(\lvert f \rvert, 1) \, d\Lambda < \infty$，则级数几乎必然绝对收敛，且对每个实数$\theta$
$$ \mathbb{E}\Big[\exp\Big(i \theta \sum_i f(X_i)\Big)\Big] = \exp\Big(\int (e^{i \theta f} - 1) \, d\Lambda\Big) . $$ {#eq:ppp-campbell-chf}
若积分无穷大，则几乎必然有$\sum_i \lvert f(X_i) \rvert = \infty$。
4. 如果 $f \ge 0$，那么 $\mathbb{E}\big[\exp(-\sum_i f(X_i))\big] = \exp\big(-\int (1 - e^{-f}) \, d\Lambda\big)$。
:::

::: proof
第 4 部分由@prop:ppp-laplace给出。

*第 1 部分。* 对$f = \mathbf{1}_A$，这就是$\Lambda$的定义。由线性性，它推广到非负的简单函数$f \ge 0$；由单调收敛定理，它推广到所有$f \ge 0$，在期望内和期望外都成立。若$\int \lvert f \rvert \, d\Lambda < \infty$，则$\sum_i \lvert f(X_i) \rvert$的均值有限，因此几乎必然有限。将$f^+$和$f^-$的公式相减。

*第 2 部分。* 先设$f = \sum_j a_j \mathbf{1}_{A_j} \ge 0$为简单函数，各$A_j$互不相交且质量有限。计数$N(A_j)$相互独立，方差为$\Lambda(A_j)$，所以$\sum_j a_j N(A_j)$的方差为$\sum_j a_j^2 \Lambda(A_j) = \int f^2 \, d\Lambda$。结合第 1 部分，得$\mathbb{E}\big[\big(\int f \, dN\big)^2\big] = \int f^2 \, d\Lambda + \big(\int f \, d\Lambda\big)^2$。对于一般的$f \ge 0$，取简单函数$f_n \uparrow f$。因为$f$可积，$f_n$的每个正值都在一个质量有限的集合上取到。两边由单调收敛定理收敛，这就证明了$f$的公式。对实值的$f$，集合$\{f > 0\}$和$\{f < 0\}$互不相交。因此由@prop:ppp-restriction，$\int f^+ \, dN$和$\int f^- \, dN$相互独立，它们之差的方差为$\int (f^+)^2 \, d\Lambda + \int (f^-)^2 \, d\Lambda = \int f^2 \, d\Lambda$。再由$\operatorname{Cov}(U, V) = \frac14 (\operatorname{Var}(U + V) - \operatorname{Var}(U - V))$得到协方差。

*第 3 部分，收敛性。* 设$W = \sum_i \lvert f(X_i) \rvert \in [0, \infty]$。由于$\theta \downarrow 0$，有$e^{-\theta W} \to \mathbf{1}\{W < \infty\}$，所以由@eq:ppp-laplace和控制收敛定理得$\mathbb{P}(W < \infty) = \lim_{\theta \downarrow 0} \exp(-\int (1 - e^{-\theta \lvert f \rvert}) \, d\Lambda)$。对于$0 < \theta \le 1$和$a \ge 0$，有$1 - e^{-\theta a} \le \min(a, 1)$。若$\int \min(\lvert f \rvert, 1) \, d\Lambda < \infty$，控制收敛定理给出极限$e^0 = 1$。另一方面，$1 - e^{-\theta a} \ge (1 - e^{-\theta}) \min(a, 1)$：当$a \ge 1$时这显然成立；当$a \le 1$时，左边关于$a$是凹函数，在$a = 0$和$a = 1$处取等号。所以若$\int \min(\lvert f \rvert, 1) \, d\Lambda = \infty$，右边对每个$\theta$都等于$0$。

*第 3 部分，特征函数。* 设$f = \sum_j a_j \mathbf{1}_{A_j}$为简单函数，各$A_j$互不相交且质量有限。由@prop:chf-table和独立性，@eq:ppp-campbell-chf的左边为$\prod_j \exp(\Lambda(A_j)(e^{i \theta a_j} - 1))$，也就是右边。对一般的$f$，取简单函数$f_n \to f$，满足$\lvert f_n \rvert \le \lvert f \rvert$。因为$\int \min(\lvert f_n \rvert, 1) \, d\Lambda < \infty$，$f_n$取非零值的集合质量有限。在事件$W < \infty$上，对和用控制收敛定理，得$\sum_i f_n(X_i) \to \sum_i f(X_i)$。所以两边左边都收敛。右边为$\lvert e^{i \theta f_n} - 1 \rvert \le \min(2, \lvert \theta f_n \rvert) \le (2 + \lvert \theta \rvert) \min(\lvert f \rvert, 1)$，控制收敛定理再次适用。
:::

::: example ex:ppp-shot-noise (脉冲噪声)
电子到达电极的时刻$X_i$构成$\mathbb{R}$上速率为$\lambda$的齐次泊松过程。在时刻$x$到达的电子，在时刻$t$贡献电流$h(t - x)$，其中当$s < 0$时$h(s) = 0$。总电流为$I(t) = \sum_i h(t - X_i)$。若$h$可积且平方可积，则在@thm:ppp-campbell中取$f(x) = h(t - x)$，得到
$$ \mathbb{E}[I(t)] = \lambda \int_0^\infty h(s) \, ds , \quad \operatorname{Var}(I(t)) = \lambda \int_0^\infty h(s)^2 \, ds , \quad \operatorname{Cov}(I(t), I(t + u)) = \lambda \int_0^\infty h(s) h(s + u) \, ds $$
对于$u \ge 0$。对于$h(s) = e^{-s}$、$s \ge 0$和$\lambda = 5$，这些分别是$5$、$2.5$和$2.5 e^{-u}$。Go 函数`ShotNoise`在$10^4$次运行中模拟$(I(0), I(1))$，随机种子为$3$，从时间$-20$起使用这些电子数据。其均值为$5.034$，方差为$2.480$，协方差为$0.913$，分别与$5$、$2.5$和$0.920$对照。@fig:ppp-shot-noise展示了一条路径。
:::

::: figure fig:ppp-shot-noise {fig=p4-ppp-shot-noise width=1.0}
用$h(s) = e^{-s}$和速率$5$模拟的射流噪声，numpy 随机种子为$6$。刻度表示到达时刻。每次到达时，电流跳跃$1$，并在两次到达之间衰减。虚线为均值$5$，阴影带在均值两侧各为一个标准差$\sqrt{2.5}$。
:::

::: check chk:ppp-campbell
1. 在@ex:ppp-shot-noise中，令第$i$个电子贡献$Y_i h(t - X_i)$，其中各标记$Y_i$独立且服从分布$\nu$。求电流的均值和方差。
2. 设$N$为$[1, \infty)$上速率为$1$的齐次泊松过程。对于哪些$a > 0$，$\sum_i X_i^{-a}$几乎必然有限？对于哪些$a$，它的期望有限？
3. @thm:ppp-campbell的第2部分是否适用于由$n$个独立点构成的@ex:ppp-binomial-process过程？
:::
