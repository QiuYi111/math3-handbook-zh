---
title: 亚高斯向量
---

各向同性控制每个投影的二阶矩。现在我们关心对尾部的控制。

::: definition def:rvd-sub-gaussian (亚高斯向量) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$\mathbb{R}^n$中随机向量$X$的亚高斯范数为
$$ \lVert X \rVert_{\psi_2} = \sup_{\lvert x \rvert = 1} \big\lVert \langle X, x \rangle \big\rVert_{\psi_2} . $$ {#eq:rvd-psi2}
如果这个范数有限，则$X$是一个**亚高斯向量**。
:::

由齐次性 $\lVert \langle X, x \rangle \rVert_{\psi_2} \le \lVert X \rVert_{\psi_2} \lvert x \rvert$ 对任意 $x$ 成立。若每个坐标均为子高斯分布，且范数至多为 $K$，则三角不等式（@prop:sgv-norm）以及柯西-施瓦茨不等式给出
$$ \big\lVert \langle X, x \rangle \big\rVert_{\psi_2} \le \sum_{i=1}^n \lvert x_i \rvert \, \lVert X_i \rVert_{\psi_2} \le K \sqrt n \qquad (\lvert x \rvert = 1) , $$ {#eq:rvd-crude}
所以每一个有界的向量都是子高斯的。问题在于范数如何随 $n$ 增长。对于高斯向量，它不会增长：$\langle g, x \rangle$ 的分布为 $N(0, 1)$，对每个单位向量 $x$，因此在每个维度上都有 $\lVert g \rVert_{\psi_2} = \sqrt{8/3}$。独立性一般会消除因子 $\sqrt n$。

::: proposition prop:rvd-product (独立坐标) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设$X_1, \ldots, X_n$相互独立且是亚高斯的，均值为$0$。则
$$ \max_i \lVert X_i \rVert_{\psi_2} \le \lVert (X_1, \ldots, X_n) \rVert_{\psi_2} \le C \max_i \lVert X_i \rVert_{\psi_2} . $$
:::

::: proof
下界用单位向量$x = e_i$得到。对于上界，设$K$是最大值，并设$\lvert x \rvert = 1$。变量$x_i X_i$相互独立且均值为$0$，所以由@prop:sgv-sum可得$\lVert \sum x_i X_i \rVert_{\psi_2}^2 \le \frac{16}{3} \sum x_i^2 \lVert X_i \rVert_{\psi_2}^2 \le \frac{16}{3} K^2$。因此$C = 4/\sqrt3$就够了。
:::

对于符号立方体，$\lVert \varepsilon_i \rVert_{\psi_2} = 1/\sqrt{\log 2}$，所以它的范数至多为$2.78$。球面上一个点的坐标不独立，因为它们的平方和为$1$。这里高斯分布起了作用。由@lem:rvd-direction，$g$的长度与方向独立，而关于长度的平均只会使指数矩增大。

::: theorem thm:rvd-sphere (球是亚高斯的) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设$\theta$在$S^{n-1}$上均匀分布。则$\lVert \sqrt n \, \theta \rVert_{\psi_2} \le C$。常数$C = \sqrt{8/3}$是标准高斯向量的范数，它对每个$n$都足够。因此对每个单位向量$x$和每个$t \ge 0$，
$$ \mathbb{P}\big( \lvert \langle \theta, x \rangle \rvert \ge t \big) \le 2 e^{-3 n t^2 / 8} . $$ {#eq:rvd-sphere-tail}
:::

::: proof
设$x$是单位向量。设$r = \lvert g \rvert$和$\theta = g / \lvert g \rvert$。由@lem:rvd-direction，$\theta$在球面上均匀分布，且与$r$独立。令$s^2 = 8/3$。变量$\langle g, x \rangle = r \langle \theta, x \rangle$服从分布$N(0, 1)$，范数为$s$，所以由@eq:sgv-attained和 Tonelli 定理
$$ 2 \ge \mathbb{E} \exp\Big( \frac{r^2 \langle \theta, x \rangle^2}{s^2} \Big) = \int_{S^{n-1}} \mathbb{E} \exp\Big( \frac{r^2 \langle \xi, x \rangle^2}{s^2} \Big) \, d\sigma_{n-1}(\xi) . $$
对固定的$\xi$，函数$u \mapsto \exp(u \langle \xi, x \rangle^2 / s^2)$是凸的。在 Jensen 不等式（@prop:lsp-jensen）中取$u = r^2$和$\mathbb{E}[r^2] = n$，可把内层均值从下方估计为$\exp(n \langle \xi, x \rangle^2 / s^2)$。所以
$$ 2 \ge \int_{S^{n-1}} \exp\Big( \frac{n \langle \xi, x \rangle^2}{s^2} \Big) \, d\sigma_{n-1}(\xi) = \mathbb{E} \exp\Big( \frac{\langle \sqrt n \, \theta, x \rangle^2}{s^2} \Big) , $$
这表示$\lVert \langle \sqrt n \, \theta, x \rangle \rVert_{\psi_2} \le s$。马尔可夫不等式给出@eq:rvd-sphere-tail。
:::

这个常数不能对所有$n$同时更小。由@thm:rvd-maxwell，变量$Y_n = \langle \sqrt n \, \theta, x \rangle$依分布收敛到服从分布$N(0, 1)$的变量$Z$。假设对所有$n$都有$\lVert Y_n \rVert_{\psi_2} \le s$。对每个$m$，函数$\min(e^{y^2/s^2}, m)$有界且连续，所以它在$Z$下的均值是$Y_n$下均值的极限，并且至多为$2$。当$m \to \infty$时，单调收敛定理（@thm:mct-monotone）给出$\mathbb{E} \, e^{Z^2/s^2} \le 2$，因此$s \ge \lVert Z \rVert_{\psi_2} = \sqrt{8/3}$。

一组例子中的第四个分布表现不同。

::: example ex:rvd-basis (基中的随机向量)
设$X = \sqrt n \, e_J$。对$x = e_1$，变量$\langle X, x \rangle$以概率$\frac1n$取$\sqrt n$，否则取$0$。$\exp(\langle X, x \rangle^2 / s^2)$的均值为$1 + \frac1n (e^{n/s^2} - 1)$，而当$e^{n/s^2} = n + 1$时它等于$2$。所以
$$ \lVert X \rVert_{\psi_2} \ge \sqrt{\frac{n}{\log(n + 1)}} , $$ {#eq:rvd-basis-norm}
而@exr:rvd-basis-norm表明这里取等号。对$n = 10{,}000$，范数是$33.0$。长度为$\sqrt n$的向量，其范数不会超过$\sqrt{n/\log 2} = 120$。
:::

原因是基只有很少的点。设$X$在$\mathbb{R}^n$的$N$个点上均匀分布且是各向同性的，并设$K = \lVert X \rVert_{\psi_2}$。由于$\mathbb{E} \lvert X \rvert^2 = n$，其中有一个点$a$满足$\lvert a \rvert \ge \sqrt n$。向$a$的方向投影得到$2 \ge \frac1N e^{\lvert a \rvert^2/K^2} \ge \frac1N e^{n/K^2}$，所以
$$ N \ge \tfrac12 \, e^{n/K^2} . $$ {#eq:rvd-few-points}
所以范数有界需要指数多个点。

::: check chk:rvd-sub-gaussian
1. 设$X = (X_1, X_1, \ldots, X_1)$，其中随机取符号$X_1$。$\lVert X \rVert_{\psi_2}$ 是什么？
2. 在维度$1{,}000$中，当@eq:rvd-sphere-tail给出的概率至多为$10^{-6}$时，$t$是多少？
3. 向量$\xi g$在@ex:rvd-mixture中是否是亚高斯的，且其范数与$n$无关？
:::
