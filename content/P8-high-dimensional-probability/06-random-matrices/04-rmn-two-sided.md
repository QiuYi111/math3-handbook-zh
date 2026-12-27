---
title: 从两边
---

对于最小奇异值，我们需要向量$\lvert Ax \rvert$本身的长度。现在各行的坐标不必独立。我们要求各行$A_1, \ldots, A_m$是独立的等距向量（@def:rvd-isotropic）。那么$\lvert Ax \rvert^2 = \sum_i \langle A_i, x \rangle^2$是若干独立项的和，每项对单位向量$x$的期望值为$m$。

::: theorem thm:rmn-two-sided (从两侧求奇异值) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设$A$为一个$m \times n$矩阵，其行是相互独立的各向同性行$A_i$，且对每个$i$有$\lVert A_i \rVert_{\psi_2} \le K$。那么对任意$t \ge 0$，以至少$1 - 2e^{-t^2}$的概率成立，
$$ \sqrt m - C K^2 ( \sqrt n + t ) \le s_n(A) \le s_1(A) \le \sqrt m + C K^2 ( \sqrt n + t ) . $$ {#eq:rmn-two-sided}
更确切地说，结合$\delta = C K^2 ( \sqrt n + t ) / \sqrt m$以及相同的概率
$$ \Big\lVert \frac1m A^{\mathsf T} A - I_n \Big\rVert \le \max(\delta, \delta^2) . $$ {#eq:rmn-gram}
常数$C = 12$已足够。
:::

::: proof
设 $\eta = \max(\delta, \delta^2)$ 和 $S = \frac1m A^{\mathsf T} A - I_n$。

*第一步：@eq:rmn-gram得出@eq:rmn-two-sided。* 设$x$为单位向量且$z = \lvert Ax \rvert / \sqrt m \ge 0$。由@eq:rmn-gram得$\lvert z^2 - 1 \rvert = \lvert \langle Sx, x \rangle \rvert \le \eta$。若$\lvert z - 1 \rvert > \delta$，则$\lvert z^2 - 1 \rvert = \lvert z - 1 \rvert (z + 1) \ge \lvert z - 1 \rvert \max(1, \lvert z - 1 \rvert) > \eta$，矛盾。因此$\big\lvert \lvert Ax \rvert - \sqrt m \big\rvert \le \delta \sqrt m$对所有单位向量$x$成立，且@eq:rmn-extreme得出结论。

*第二步：一个方向。* 对单位向量$x$，令$Y_i = \langle A_i, x \rangle^2 - 1$。这些变量相互独立。由于各行具有各向同性，它们的均值为$0$。由@lem:sgv-product可知，其平方的$\psi_1$范数至多为$K^2$，中心化至多使其加倍（@sec:sgv-psi1），所以$\lVert Y_i \rVert_{\psi_1} \le 2K^2$。又因$1 = \mathbb{E} \langle A_i, x \rangle^2 \le K^2$（@prop:sgv-norm），有$K \ge 1$。权重为$\frac1m$的 Bernstein 不等式@eq:sgv-bernstein-weights给出，对$u \ge 0$，
$$ \mathbb{P}\big( \lvert \langle Sx, x \rangle \rvert \ge u \big) \le 2 \exp\Big( - \min\Big( \frac{m u^2}{16 K^4} , \frac{mu}{4 K^2} \Big) \Big) \le 2 \exp\Big( - \frac{m}{16 K^4} \min(u^2, u) \Big) . $$ {#eq:rmn-one-direction}

*第三步：所有方向。* 设$\mathcal N$是$S^{n-1}$的一个$\frac14$-网，至多有$9^n$个点。由@eq:rmn-net-symmetric可知，只要对一切$x \in \mathcal N$都有$\lvert \langle Sx, x \rangle \rvert < \eta/2$就足够了。对$u = \eta/2$有$\min(u^2, u) \ge \frac14 \min(\eta^2, \eta) = \frac14 \delta^2$，无论在$\delta \le 1$还是$\delta > 1$的情况下都成立。因此，条件不满足的概率至多为
$$ 9^n \cdot 2 \exp\Big( - \frac{m \delta^2}{64 K^4} \Big) = 2 \exp\Big( n \log 9 - \frac{C^2}{64} (\sqrt n + t)^2 \Big) \le 2 e^{-t^2} \quad \text{for } C = 12 , $$
因为 $144/64 = 2.25 > \log 9 > 1$。
:::

定理只在$m$大于$C^2 K^4 n$时才说明$s_n(A)$的性质。如果$m$远大于该值，那么$A / \sqrt m$使任何长度改变都不超过一个小因子。我们由$\delta = C K^2 (\sqrt n + t)/\sqrt m$解出$m$。

::: corollary cor:rmn-isometry (高大的随机矩阵几乎是等距变换。) {lean="none: rests on thm:rmn-two-sided"}
设$A$如@thm:rmn-two-sided所述，设$0 < \delta \le 1$和$t \ge 0$。若$m \ge 144 K^4 (\sqrt n + t)^2 / \delta^2$，则以至少$1 - 2e^{-t^2}$的概率成立。
$$ (1 - \delta) \lvert x \rvert \le \frac{1}{\sqrt m} \lvert Ax \rvert \le (1 + \delta) \lvert x \rvert \qquad \text{for all } x \in \mathbb{R}^n . $$ {#eq:rmn-isometry}
:::

与第3章的随机投影不同之处在于"all"一词：那里只保留有限多个长度（@cor:cms-few-dimensions），这里保留整个$n$维空间中的所有长度。第C5卷用这种子空间嵌入来做快速最小二乘。在@fig:rmn-ellipse中，单位圆展示了$n = 2$时的效果。

::: figure fig:rmn-ellipse {fig=p8-rmn-ellipse width=0.85 panels=2}
单位圆在$A/\sqrt m$下的像，对五个独立的$m \times 2$高斯矩阵$A$而言；通过把主轴转回平面，即在矩阵$(\frac1m A^{\mathsf T} A)^{1/2}$下得到。虚线是单位圆。（a）$m = 10$。（b）$m = 200$。
:::

对于高斯分布的条目以及$m \ge n$，常数为$1$。以至少$1 - 2e^{-t^2/2}$的概率，所有奇异值位于$\sqrt m - \sqrt n - t$与$\sqrt m + \sqrt n + t$之间[@davidsonszarek2001]。这些界限$\mathbb{E} s_1 \le \sqrt m + \sqrt n$和$\mathbb{E} s_n \ge \sqrt m - \sqrt n$的推导需要在第8章中比较高斯过程。

范数$K$不能省略。

::: example ex:rmn-coupon (基中的行)
设各行是$\sqrt n \, e_J$的独立副本，其中$J$在$\{1, \ldots, n\}$上均匀分布，如@ex:rvd-basis中那样。它们具有各向同性，且$K^2 = n/\log(n + 1)$。若没有一行等于$\sqrt n \, e_k$，则$A e_k = 0$且$s_n(A) = 0$。这样的$k$的期望个数是$n (1 - \frac1n)^m$。两个数同时被遗漏的概率是$(1 - \frac2n)^m \le (1 - \frac1n)^{2m}$，所以方差至多等于均值。由 Chebyshev 不等式（@thm:chebyshev-inequality），$s_n(A) > 0$的概率至多是均值的倒数。当$m = an$时，这约为$e^a/n$。所以对所有的各向同性分布，$n$的任何常数倍都不够。
:::

::: check chk:rmn-two-sided
1. 写出$n = 1$的定理。它是哪一章的不等式？
2. $A$的行是相互独立且在半径为$\sqrt n$的球面上均匀分布的。你可以使用哪个$K$？
3. 设各行具有各向同性，但都等于同一个随机向量$X$。$A$的奇异值是什么？
:::
