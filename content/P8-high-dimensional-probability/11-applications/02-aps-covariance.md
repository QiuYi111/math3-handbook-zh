---
title: 子高斯向量的协方差
---

我们将$X$的每个投影的尾部与它自身的大小作比较。假设对某个数$K \ge 1$
$$ \big\lVert \langle X, x \rangle \big\rVert_{\psi_2} \le K \, \big( \mathbb{E} \langle X, x \rangle^2 \big)^{1/2} \qquad \text{for all } x \in \mathbb{R}^n . $$ {#eq:aps-relative}
若我们用矩阵$B$将$X$替换为$BX$，情况不变。均值为$0$的高斯向量对每一个$\Sigma$都有$K = \sqrt{8/3}$。若$X$是各向同性的，则@eq:aps-relative表明$\lVert X \rVert_{\psi_2} \le K$。由@prop:sgv-norm可知，$X \ne 0$不可能取到任何数值$K < 1$。

::: theorem thm:aps-covariance (子高斯向量的协方差) {lean="none: not in Mathlib"}
设$X$满足@eq:aps-relative，且设$\Sigma_N$为矩阵@eq:aps-sample。对每个$t \ge 0$，其概率至少为$1 - 2e^{-t^2}$。
$$ \lVert \Sigma_N - \Sigma \rVert \le 8 K^2 \max\big( \sqrt a, a \big) \, \lVert \Sigma \rVert , \qquad a = \frac{n \log 9 + t^2}{N} . $$ {#eq:aps-covariance-tail}
存在一个常数 $C$ 使得
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^2 \Big( \sqrt{\frac nN} + \frac nN \Big) \lVert \Sigma \rVert . $$ {#eq:aps-covariance}
:::

::: proof
若$\Sigma = 0$，则$X = 0$几乎必然成立，证明完毕。设$\Sigma \ne 0$，令$E$为其值域，维数为$k \le n$。

*第一步：一个各向同性的向量。* 对于$x$在$E^\perp$的一个基底下，有$\mathbb{E} \langle X, x \rangle^2 = \langle \Sigma x, x \rangle = 0$。因此$X \in E$几乎必然成立。在$E$上，矩阵$\Sigma$的所有特征值均为正（@thm:spectral-real）。设$Z = \Sigma^{-1/2} X$和$Z_i = \Sigma^{-1/2} X_i$属于$E$，且$S_N = \frac1N \sum_i Z_i Z_i^{\mathsf T}$。则对于单位向量$x \in E$，有$\mathbb{E} \langle Z, x \rangle^2 = 1$和$\lVert \langle Z, x \rangle \rVert_{\psi_2} \le K$。由于$\Sigma_N - \Sigma = \Sigma^{1/2} (S_N - I) \Sigma^{1/2}$在$E$上成立，
$$ \lVert \Sigma_N - \Sigma \rVert \le \lVert \Sigma \rVert \, \lVert S_N - I \rVert . $$ {#eq:aps-reduction}

*步骤2：一个方向。* 固定一个单位向量$x \in E$。变量$\langle Z_i, x \rangle^2$的$\psi_1$范数至多为$K^2$（@lem:sgv-product），且其均值为$1$。中心化后的变量的$\psi_1$范数至多为$2K^2$（@sec:sgv-psi1）。由@eq:sgv-bernstein-weights，使用权重$\frac1N$
$$ \mathbb{P}\big( \lvert \langle (S_N - I) x, x \rangle \rvert \ge u \big) \le 2 \exp\Big( - N \min\Big( \frac{u^2}{16 K^4} , \frac{u}{4 K^2} \Big) \Big) . $$
对于$u = 4K^2 \max(\sqrt a, a)$，最小值中的两个数至少为$a$，因此上界最多为$2e^{-Na}$。

*步骤3：所有方向。* 设$\mathcal{N}$是$E$的单位球面的一个点数至多为$9^k \le 9^n$的$\frac14$-网（@prop:rmn-volume）。由@eq:rmn-net-symmetric得$\lVert S_N - I \rVert \le 2 \max_{x \in \mathcal{N}} \lvert \langle (S_N - I) x, x \rangle \rvert$。联合界给出
$$ \mathbb{P}\big( \lVert S_N - I \rVert \ge 2u \big) \le 9^n \cdot 2 e^{-Na} = 2 e^{-t^2} , $$
结合@eq:aps-reduction，这就是@eq:aps-covariance-tail。

*第4步：均值。* 由$\max(\sqrt a, a) \le \sqrt a + a$可知，变量$Y = \lVert S_N - I \rVert / (8K^2)$满足$\mathbb{P}(Y > f(t)) \le 2e^{-t^2}$，其中
$$ f(t) = \sqrt{\frac{n \log 9}{N}} + \frac{t}{\sqrt N} + \frac{n \log 9 + t^2}{N} . $$
所以 $\mathbb{E} Y \le f(0) + \int_0^\infty 2e^{-t^2} f'(t) \, dt = f(0) + \sqrt{\frac{\pi}{N}} + \frac2N$。右边至多为 $3.26 \sqrt{n/N} + 4.2 \, n/N$，而 $C = 34$已足够。
:::

对于固定的精度$\eta \le 1$，样本量约为$K^4 n / \eta^2$即可。高斯向量在$n$和$\eta$中需要这样的量级。

::: proposition prop:aps-covariance-lower (这个量级是正确的) {lean="none: not in Mathlib"}
设$X$是$\mathbb{R}^n$中的标准高斯向量。存在一个通用常数$c > 0$，使得对所有$n \ge 1$和$N \ge 1$成立。
$$ \mathbb{E} \lVert \Sigma_N - I \rVert \ge c \, \Big( \sqrt{\frac nN} + \frac nN \Big) . $$ {#eq:aps-covariance-lower}
:::

证明见@exr:aps-lower。对于其他矩阵$\Sigma$，数$n$可能太大，参见@sec:aps-components。

::: example ex:aps-gaussian ($\mathbb{R}^{100}$中的一个高斯向量)
设$n = 100$。对于$N = 1{,}000$，取$C = 34$时界限@eq:aps-covariance为$37.7$，这什么都说明不了。对于高斯向量，@thm:gcp-gaussian-matrix要精确得多。行向量为$X_i$的矩阵的所有奇异值都介于$\sqrt N - \sqrt n - \tau$与$\sqrt N + \sqrt n + \tau$之间，其概率至少为$1 - 2e^{-\tau^2/2}$。因此在$\delta = \sqrt{n/N} + \tau/\sqrt N \le 1$时
$$ \lVert \Sigma_N - I \rVert \le 2\delta + \delta^2 $$ {#eq:aps-gaussian}
以这个概率而言。对于$\tau = 0$，右边会是$0.73$对于$N = 1{,}000$，以及$0.21$对于$N = 10{,}000$。每种样本大小各取一个样本，得到的误差分别为$0.68$和$0.20$。
:::

在@fig:aps-covariance中，三维情况下的平均误差介于$0.65$到$1$倍的$2\sqrt{n/N} + n/N$之间。在两个对数尺度上，当$N$较大时，线条的斜率近似为$-\frac12$：每多一位数字，样本量增加一百倍。

::: figure fig:aps-covariance {fig=p8-aps-covariance width=0.75}
标准高斯向量在维度$n = 10$、$40$和$160$（由下至上）的误差$\lVert \Sigma_N - I \rVert$，相对于$N$。两个坐标轴均为对数刻度。点表示$10$个样本的平均值。线表示$2\sqrt{n/N} + n/N$。
:::

::: check chk:aps-covariance
1. 定理中的哪个数取决于$\frac14$-网的选择？
2. 设$X$在$\{-1, 1\}^n$上服从均匀分布。你可以使用哪一种$K$？
3. 假设我们只知道$\lVert X \rVert_{\psi_2} \le K$，而不知道@eq:aps-relative。步骤2到4给出的$\mathbb{E} \lVert \Sigma_N - \Sigma \rVert$的界是什么？
:::
