---
title: 不等式
---

在@eq:mci-master-tail中，只剩矩阵$\log \mathbb{E} e^{\lambda X_i}$需要估计。数字的每个经典不等式都用更简单的函数来界定函数$e^{\lambda x}$，而@lem:mci-order-rules的第3部分把这一界推广到矩阵。

::: theorem thm:mci-bernstein (矩阵伯恩斯坦不等式) {lean="none: rests on Lieb's concavity theorem"}
设$X_1, \ldots, X_N$为相互独立的随机对称$n \times n$矩阵，几乎必然有$\mathbb{E} X_i = 0$和$\lVert X_i \rVert \le M$。设$S = \sum_i X_i$，$\sigma^2 = \lVert \sum_i \mathbb{E} X_i^2 \rVert > 0$。则对每个$t \ge 0$
$$ \mathbb{P}\big( \lambda_{\max}(S) \ge t \big) \le n \exp\Big( - \frac{t^2}{2(\sigma^2 + Mt/3)} \Big) , $$ {#eq:mci-bernstein-one}
并且
$$ \mathbb{P}\big( \lVert S \rVert \ge t \big) \le 2n \exp\Big( - \frac{t^2}{2(\sigma^2 + Mt/3)} \Big) . $$ {#eq:mci-bernstein}
:::

这是**矩阵伯恩斯坦不等式**。如果$\sigma = 0$，则对每个$i$有$\mathbb{E} \operatorname{tr} X_i^2 = 0$，且几乎必然$S = 0$。当$n = 1$时，界@eq:mci-bernstein-one就是@thm:sgv-bernstein-bounded。

::: proof
设$0 < \lambda < 3/M$，$g = \frac{\lambda^2/2}{1 - \lambda M/3}$。由于对$k \ge 2$有$k! \ge 2 \cdot 3^{k-2}$，任意满足$\lvert x \rvert \le M$的数$x$满足
$$ e^{\lambda x} \le 1 + \lambda x + \frac{\lambda^2 x^2}{2} \sum_{k \ge 2} \Big( \frac{\lambda M}{3} \Big)^{k-2} = 1 + \lambda x + g x^2 . $$
所以$e^{\lambda X_i} \preceq I + \lambda X_i + g X_i^2$。序由二次型定义，因此对均值保持不变。利用$1 + x \le e^x$，
$$ \mathbb{E} e^{\lambda X_i} \preceq I + g \, \mathbb{E} X_i^2 \preceq e^{g \mathbb{E} X_i^2} , \qquad \log \mathbb{E} e^{\lambda X_i} \preceq g \, \mathbb{E} X_i^2 , $$
其中最后一步是 @thm:mci-log-monotone。设 $V = \sum_i \mathbb{E} X_i^2$。我们对 $i$求和，并在 @thm:mci-master中使用 @prop:mci-trace-monotone：
$$ \mathbb{E} \operatorname{tr} e^{\lambda S} \le \operatorname{tr} e^{gV} \le n e^{g \sigma^2} . $$ {#eq:mci-bernstein-moment}
取$\lambda = t/(\sigma^2 + Mt/3)$，其中$t > 0$。则$1 - \lambda M/3 = \sigma^2/(\sigma^2 + Mt/3)$，$g \sigma^2 = \lambda t/2$，所以@prop:mci-laplace给出界$n e^{-\lambda t/2}$，即@eq:mci-bernstein-one。矩阵$-X_i$满足同样的假设，由并界（@thm:union-bound）得到@eq:mci-bernstein。当$t = 0$时，两个界都至少为$1$。
:::

现在$\sigma^2$是和的范数，而不是范数的和。在@ex:mci-aw-loss中是$1$，而不是$n$。

::: corollary cor:mci-expectation (范数的均值) {lean="none: rests on Lieb's concavity theorem"}
设$X_1, \ldots, X_N$如@thm:mci-bernstein所述，其中允许$\sigma = 0$。则
$$ \mathbb{E} \lVert S \rVert \le \sigma \sqrt{2 \log(2n)} + \frac M3 \log(2n) . $$ {#eq:mci-expectation}
对于$\mathbb{E} \lambda_{\max}(S)$，把$2n$换成$n$后，同样的界成立。
:::

::: corollary cor:mci-rectangular (矩形矩阵) {lean="none: rests on Lieb's concavity theorem"}
设$X_1, \ldots, X_N$为独立的随机$m \times n$矩阵，几乎必然满足$\mathbb{E} X_i = 0$和$\lVert X_i \rVert \le M$。令$\sigma^2$为$\lVert \sum_i \mathbb{E} X_i X_i^{\mathsf T} \rVert$与$\lVert \sum_i \mathbb{E} X_i^{\mathsf T} X_i \rVert$中较大的一个。则对$\sigma > 0$，@eq:mci-bernstein成立；且@eq:mci-expectation对$S = \sum_i X_i$成立，其中以$m + n$代替$2n$。
:::

证明见@exr:mci-expectation和@exr:mci-rectangular。第二个证明把$X$和$X^{\mathsf T}$放入一个$m + n$阶对称矩阵，其两个对角块都为零。@fig:mci-bernstein用模拟比较了这两个界。

::: figure fig:mci-bernstein {fig=p8-mci-bernstein width=0.85}
图中是随机符号和随机配对$j \ne k$下$1{,}000$个矩阵$\pm(e_j e_k^{\mathsf T} + e_k e_j^{\mathsf T})$的和，其中$n = 50$。实线表示$2{,}000$次抽样中满足$\lVert S \rVert \ge t$的比例，虚线表示@eq:mci-bernstein，在$1$处截断，点线标出界@eq:mci-expectation。
:::

对于随机符号，无需包含$M$项。

::: theorem thm:mci-khinchin (矩阵青钦不等式) {lean="none: rests on Lieb's concavity theorem"}
设$A_1, \ldots, A_N$为对称$n \times n$矩阵且$\sigma^2 = \lVert \sum_i A_i^2 \rVert > 0$。则对每一个$t \ge 0$
$$ \mathbb{P}\Big( \Big\lVert \sum_i \varepsilon_i A_i \Big\rVert \ge t \Big) \le 2n \, e^{-t^2/(2\sigma^2)} , \qquad \mathbb{E} \Big\lVert \sum_i \varepsilon_i A_i \Big\rVert \le \sigma \sqrt{2 \log(2n)} . $$ {#eq:mci-khinchin}
用独立的$N(0, 1)$变量代替符号，结论同样成立。
:::

这就是关于算子范数的**矩阵青钦不等式**。@exr:mci-khinchin中给出了证明。对于正半定的项，第三个函数可以同时给出谱两端的界。

::: theorem thm:mci-chernoff (矩阵切尔诺夫不等式) {lean="none: rests on Lieb's concavity theorem"}
设$X_1, \ldots, X_N$为相互独立的随机正半定$n \times n$矩阵，几乎必然满足$\lVert X_i \rVert \le M$，其中$M > 0$。设$S = \sum_i X_i$，并设$\mu_+$和$\mu_-$分别为$\mathbb{E} S$的最大和最小特征值。则
$$ \begin{aligned} \mathbb{P}\big( \lambda_{\max}(S) \ge (1 + \delta) \mu_+ \big) &\le n \Big( \frac{e^{\delta}}{(1 + \delta)^{1 + \delta}} \Big)^{\mu_+/M} & &(\delta > 0) , \\ \mathbb{P}\big( \lambda_{\min}(S) \le (1 - \delta) \mu_- \big) &\le n \Big( \frac{e^{-\delta}}{(1 - \delta)^{1 - \delta}} \Big)^{\mu_-/M} & &(0 < \delta < 1) . \end{aligned} $$ {#eq:mci-chernoff}
:::

这是**矩阵切尔诺夫不等式**。

::: proof
设 $\lambda \ne 0$ 和 $\varphi = (e^{\lambda M} - 1)/M$。凸函数 $e^{\lambda x}$ 在 $[0, M]$ 上位于其弦之下，因此 $e^{\lambda x} \le 1 + \varphi x$ 成立。如同上一证明，$\log \mathbb{E} e^{\lambda X_i} \preceq \varphi \, \mathbb{E} X_i$ 和 $\mathbb{E} \operatorname{tr} e^{\lambda S} \le \operatorname{tr} e^{\varphi \mathbb{E} S}$。

对于$\lambda = \frac1M \log(1 + \delta)$，有$\varphi = \delta/M > 0$，迹至多为$n e^{\varphi \mu_+}$。由@prop:mci-laplace，第一个概率至多为$n \exp\big( - \lambda (1 + \delta) \mu_+ + \delta \mu_+/M \big)$。对于$\lambda = \frac1M \log(1 - \delta)$，有$\varphi = -\delta/M < 0$，迹至多为$n e^{\varphi \mu_-}$。对$-S$使用@prop:mci-laplace，参数为$-\lambda > 0$，水平为$-(1 - \delta) \mu_-$。
:::

::: example ex:mci-coupons (收集优惠券)
设$J_1, \ldots, J_N$相互独立，且在$\{1, \ldots, n\}$上均匀分布，令$X_i = e_{J_i} e_{J_i}^{\mathsf T}$。则$S$是对角矩阵，其第$j$个元素统计优惠券$j$被抽到的次数。这里$M = 1$和$\mathbb{E} S = \frac Nn I$。当$\lambda_{\min}(S) > 0$时，收集完成。由@eq:mci-chernoff中的$\delta \to 1$，底数趋于$e^{-1}$，所以
$$ \mathbb{P}\big( \lambda_{\min}(S) = 0 \big) \le n e^{-N/n} . $$
对于$N \ge n (\log n + 3)$，这个概率至多为$e^{-3} \approx 0.050$。固定$\eta > 0$，抽取$N \le (1 - \eta) n \log n$次时，收集不完整的概率趋于$1$（@exr:mci-coupons）。
:::

::: check chk:mci-bernstein
1. 设所有$X_i$同分布。$\sigma^2$是多少？$S/N$的界@eq:mci-expectation是多少？
2. 为什么界@eq:mci-bernstein对于$t \le \sigma \sqrt{2 \log(2n)}$没有用？
3. 如果所有$X_i$都是$0$，那么@eq:mci-chernoff的第一行是什么？
:::
