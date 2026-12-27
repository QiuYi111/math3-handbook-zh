---
title: 向量的长度
---

设$X = (X_1, \ldots, X_n)$具有独立的坐标，且满足$\mathbb{E}[X_i^2] = 1$。如前所述，$\mathbb{E} \lvert X \rvert^2 = n$。在四阶矩有界的条件下，切比雪夫不等式已能给出厚度有界的壳层，但尾部较弱。亚高斯坐标则提供更强的性质。

::: theorem thm:rvd-norm (随机向量的长度) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设$X_1, \ldots, X_n$为相互独立的随机变量，对每个$i$，其分布分别为$\mathbb{E}[X_i^2] = 1$和$\lVert X_i \rVert_{\psi_2} \le K$。则
$$ \big\lVert \lvert X \rvert - \sqrt n \big\rVert_{\psi_2} \le C K^2 . $$ {#eq:rvd-norm}
对每个$t \ge 0$，
$$ \mathbb{P}\big( \big\lvert \lvert X \rvert - \sqrt n \big\rvert \ge t \big) \le 2 \exp\Big( - \frac{t^2}{25 K^4} \Big) . $$ {#eq:rvd-norm-tail}
:::

这些坐标不必服从相同的分布，均值也不必是$0$。平方$\lvert X \rvert^2$是只有指数尾的独立变量之和，所以伯恩斯坦不等式给出的上界有两个阶段。在均值附近，指数是$\lvert X \rvert^2$偏离均值的平方；远离均值时，指数是线性的。取平方根就没有这个问题：远离均值时，长度改变$t$只需要平方改变$t^2$的量级。

::: proof
首先，$K \ge 1$。由@eq:sgv-attained和$e^x \ge 1 + x$，得$2 \ge \mathbb{E} \exp(X_1^2/K^2) \ge 1 + 1/K^2$。

*各项。* 设$Y_i = X_i^2 - 1$。这些变量相互独立，均值为$0$。由@lem:sgv-product得$\lVert X_i^2 \rVert_{\psi_1} = \lVert X_i \rVert_{\psi_2}^2 \le K^2$。又因为对$s \ge 1/\log 2$有$e^{1/s} \le 2$，所以常数$1$的范数为$1/\log 2 < 1.5$。由范数的三角不等式（@sec:sgv-psi1）和$K \ge 1$得$\lVert Y_i \rVert_{\psi_1} \le K^2 + 1.5 \le L$，其中$L = \frac52 K^2$。

*伯恩斯坦不等式。* 设 $u \ge 0$。@thm:sgv-bernstein在$\sum Y_i$处关于$nu$的界具有$V \le n L^2$和$M \le L$。我们将其用于$Y_i$和$-Y_i$，并得到
$$ \mathbb{P}\Big( \Big\lvert \frac{\lvert X \rvert^2}{n} - 1 \Big\rvert \ge u \Big) \le 2 \exp\Big( - n \min\Big( \frac{u^2}{4 L^2} , \frac{u}{2L} \Big) \Big) . $$ {#eq:rvd-square-tail}

从平方到长度。对于$z \ge 0$和$\delta \ge 0$，$\lvert z - 1 \rvert \ge \delta$蕴含$\lvert z^2 - 1 \rvert \ge \max(\delta, \delta^2)$。事实上$\lvert z^2 - 1 \rvert = \lvert z - 1 \rvert (z + 1)$，且$z + 1$至少为$1$，至少为$\lvert z - 1 \rvert$。取$z = \lvert X \rvert / \sqrt n$和$u = \max(\delta, \delta^2)$。则$u^2 \ge \delta^2$和$u \ge \delta^2$，且$4L^2 \ge 2L$因为$L \ge 1$。所以@eq:rvd-square-tail中的最小值至少为$\delta^2 / (4L^2)$，
$$ \mathbb{P}\big( \big\lvert \lvert X \rvert - \sqrt n \big\rvert \ge \delta \sqrt n \big) \le 2 \exp\Big( - \frac{n \delta^2}{4 L^2} \Big) = 2 \exp\Big( - \frac{n \delta^2}{25 K^4} \Big) . $$
以$\delta = t / \sqrt n$此为@eq:rvd-norm-tail。从@thm:sgv-equivalence中的尾部到正态分布的步骤，从（1）到（3），损失了因子$\sqrt3$。因此@eq:rvd-norm在$C = 5 \sqrt3 < 9$下成立。
:::

这个界限没有$n$。在高斯情形下，$K = \sqrt{8/3}$，它具有正确的量级但数量不对：标准差低于$1$，且$C K^2$是$23$。第五章证明了$\mathbb{P}(\lvert g \rvert \ge \mathbb{E} \lvert g \rvert + t) \le e^{-t^2/2}$，并给出了最佳指数。在@fig:rvd-shell中，密度向右移动，伴随着$n$，并且保持其宽度。

::: figure fig:rvd-shell {fig=p8-rvd-shell width=0.9}
标准高斯向量在维度$n = 1$、$3$、$10$、$30$和$100$中的$\lvert g \rvert$密度。轴上的点是$\sqrt n$。
:::

定理也控制均值和方差。由@prop:sgv-norm的第3部分，变量$Z = \lvert X \rvert - \sqrt n$满足$\mathbb{E}[Z^2] \le \lVert Z \rVert_{\psi_2}^2$。于是，用定理中的常数$C$，
$$ \sqrt n - C K^2 \le \mathbb{E} \lvert X \rvert \le (\mathbb{E} \lvert X \rvert^2)^{1/2} = \sqrt n , \qquad \operatorname{Var} \lvert X \rvert \le \mathbb{E}[Z^2] \le C^2 K^4 . $$ {#eq:rvd-norm-mean}

::: example ex:rvd-sparse (为何该界必须依赖于 K)
兰兰以概率$1 - p$取$X_i = 0$，本以概率$\frac p2$取$X_i = \pm p^{-1/2}$，每个坐标都如此。则$\mathbb{E}[X_i^2] = 1$，且$\lvert X \rvert^2 = N/p$，其中$N$是非$0$坐标的个数。当$p = \frac1n$时，长度为$0$，概率为$(1 - \frac1n)^n$，接近$\frac1e$。这里$K$随$n$增长：条件$1 - p + p \, e^{1/(p K^2)} \le 2$推出$K^2 = n / \log(n + 1)$，而@eq:rvd-norm的右边大于$\sqrt n$。
:::

::: check chk:rvd-norm
1. 设$X$在$\{-1, 1\}^n$上服从均匀分布。$\lvert X \rvert - \sqrt n$是什么？该定理对此有何说明？
2. 如果坐标不独立，证明的哪一步会失败？
3. 坐标中以$\mathbb{E}[X_i^2] = \sigma^2$代替$1$。界限是什么？
:::
