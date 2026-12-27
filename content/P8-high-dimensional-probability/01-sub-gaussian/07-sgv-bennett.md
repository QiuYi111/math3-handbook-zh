---
title: 稀有事件
---

许多稀有事件的独立指示变量之和近似服从泊松分布。它的上尾按$k^{-k}$的速度衰减，但当$t$较大时，伯恩斯坦不等式只给出$e^{-3t/(2M)}$的界。对同一矩母函数做更精确的估计，就能得到正确的尾概率。

## 本的不等式

本节的函数是
$$ h(u) = (1 + u)\log(1 + u) - u , \qquad u \ge 0 . $$ {#eq:sgv-h}
它满足$h(0) = h'(0) = 0$和$h''(u) = \frac{1}{1 + u}$。所以当$u$较小时，$h(u) \approx \frac{u^2}{2}$，而$h$的增长方式类似于$u\log u$。

::: theorem thm:sgv-bennett (本的不等式)
设$X_1, \ldots, X_n$相互独立，均值为0，且对某个$M > 0$几乎必然满足$X_i \le M$。假设$\sigma^2 = \sum_i \mathbb{E}[X_i^2]$有限且为正。则对每个$t \ge 0$
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\frac{\sigma^2}{M^2}\,h\Big(\frac{Mt}{\sigma^2}\Big)\Big) . $$ {#eq:sgv-bennett}
:::

这是**班尼特不等式**。它只需要上界。证明是把$e^x$与一条在0处相切的抛物线作比较。

::: proof
函数$\varphi(x) = (e^x - 1 - x)/x^2$在$\varphi(0) = \frac{1}{2}$时于$\mathbb{R}$上递增。事实上，泰勒公式给出$\varphi(x) = \int_0^1 (1 - s)e^{sx}\,ds$，且被积函数随$x$递增。因此对$\lambda \ge 0$，有$\varphi(\lambda X_i) \le \varphi(\lambda M)$，且
$$ e^{\lambda X_i} = 1 + \lambda X_i + \lambda^2X_i^2\,\varphi(\lambda X_i) \le 1 + \lambda X_i + X_i^2\,\frac{e^{\lambda M} - 1 - \lambda M}{M^2} . $$
取均值并使用$1 + x \le e^x$。对所有$i$求积得
$$ \mathbb{E}\Big[e^{\lambda\sum_i X_i}\Big] \le \exp\Big(\frac{\sigma^2}{M^2}\big(e^{\lambda M} - 1 - \lambda M\big)\Big) . $$ {#eq:sgv-bennett-mgf}
设 $u = Mt/\sigma^2$。由切尔诺夫界可知概率至多为 $\exp\big(\frac{\sigma^2}{M^2}(e^{\lambda M} - 1 - \lambda M - \lambda Mu)\big)$。最小值出现在 $\lambda M = \log(1 + u)$。在该点处括号内为 $u - (1 + u)\log(1 + u) = -h(u)$。
:::

本的不等式包含@thm:sgv-bernstein-bounded，因为
$$ h(u) \ge \frac{u^2}{2(1 + u/3)} \qquad (u \ge 0) . $$ {#eq:sgv-h-lower}
为看出这一点，令$f(u) = (6 + 2u)h(u) - 3u^2$。则$f(0) = f'(0) = 0$，且$f''(u) = 4\log(1 + u) - \frac{4u}{1 + u} \ge 0$，所以$f \ge 0$。

## 泊松分布

中心化的泊松变量无界，因此该定理不适用于它。但公式@eq:sgv-bennett-mgf对它成立，取$\sigma^2 = \mu$和$M = 1$时等号成立。所以泊松分布是该界的一个典型例子。

::: proposition prop:sgv-poisson (泊松分布的尾部) {lean="none: not in Mathlib"}
设$X$服从均值为$\mu > 0$的泊松分布，$k \ge \mu$为整数且$k \ge 1$。则
$$ \frac{1}{e\sqrt{k}}\exp\Big(-\mu\,h\Big(\frac{k}{\mu} - 1\Big)\Big) \le \mathbb{P}(X \ge k) \le \exp\Big(-\mu\,h\Big(\frac{k}{\mu} - 1\Big)\Big) . $$
:::

::: proof
矩生成函数是 $\mathbb{E}[e^{\lambda(X - \mu)}] = \exp(\mu(e^\lambda - 1 - \lambda))$。这是 @eq:sgv-bennett-mgf的右边代入 $\sigma^2 = \mu$和 $M = 1$得到的，因此上一证明的结尾给出了以 $u = \frac{k - \mu}{\mu}$为界的上界。对于下界，只需一项即可。由 @thm:stirling可知比值 $k!/(\sqrt{2\pi k}\,(k/e)^k)$在 $k$中递减。因此它至多等于在 $e/\sqrt{2\pi}$处的值 $k = 1$，且有 $k! \le e\sqrt{k}\,(k/e)^k$。因此
$$ \mathbb{P}(X = k) = \frac{e^{-\mu}\mu^k}{k!} \ge \frac{1}{e\sqrt{k}}\exp\Big(k - \mu - k\log\frac{k}{\mu}\Big) = \frac{1}{e\sqrt{k}}\exp\Big(-\mu\,h\Big(\frac{k}{\mu} - 1\Big)\Big) . $$
:::

::: example ex:sgv-poisson (多出一半)
服务器平均每秒收到100个请求，服从泊松分布。收到150个或更多请求的概率是多少？本给出的界是$e^{-100h(1/2)} = 2.0 \cdot 10^{-5}$。取$\sigma^2 = 100$和$M = 1$时，伯恩斯坦的界为$e^{-2500/(2 \cdot 116.7)} = 2.2 \cdot 10^{-5}$。精确概率是$1.9 \cdot 10^{-6}$。取相同方差的高斯尾界$2.9 \cdot 10^{-7}$，该界偏小。

两个界相差不大，因为$u = \frac{1}{2}$很小。对于均值1和阈值10，有$u = 9$。本给出$8.1 \cdot 10^{-7}$，伯恩斯坦给出$4.0 \cdot 10^{-5}$，精确值为$1.1 \cdot 10^{-7}$。@fig:sgv-bennett展示了这两种情况。
:::

::: figure fig:sgv-bennett {fig=p8-sgv-bennett width=1.0 panels=2}
泊松变量（点）的尾部$\mathbb{P}(X \ge k)$、本给出的界（实线）和伯恩斯坦的界（虚线），均取对数刻度。(a) 均值为100，$k$最大到200，并画出同为该方差的高斯尾（点线）。(b) 均值为1，$k$最大到16。
:::

## 随机图的度数

每一对$n$个顶点之间以概率$p$相连，各对是否相连相互独立，其中$0 < p < 1$。这个随机图记为$G(n, p)$。顶点$i$的度数$D_i$是与该顶点相连的边数，它是二项分布随机变量，有$n - 1$次试验，平均值为$d = (n - 1)p$。所有顶点的度数都差不多吗？

::: proposition prop:sgv-degrees (稠密图与稀疏图) {lean="none: not in Mathlib"}
1. 对于$0 < \delta \le 1$，有$\mathbb{P}(\max_{i \le n}|D_i - d| \ge \delta d) \le 2n\,e^{-\delta^2d/3}$。所以如果$d \ge 6\delta^{-2}\log n$，那么所有度数都在$(1 - \delta)d$和$(1 + \delta)d$之间的概率至少为$1 - \frac{2}{n}$。
2. 设$\mu > 0$固定，且$p = \mu/(n - 1)$，于是$d = \mu$。对任一固定的整数$k \ge 0$，存在某个顶点度数为$k$的概率在$n \to \infty$时趋于1。
:::

::: proof
1. 变量$D_i - d$是$n - 1$个独立变量之和，每个变量的平均值为0，取值在$[-1, 1]$内，总方差至多为$d(1 - p) \le d$。在@thm:sgv-bernstein-bounded中取$t = \delta d$和$M = 1$，它的两个尾概率都不超过
$$ \exp\Big(-\frac{\delta^2d^2}{2(d + \delta d/3)}\Big) \le \exp\Big(-\frac{3\delta^2d}{8}\Big) \le \exp\Big(-\frac{\delta^2d}{3}\Big) . $$
对$n$个顶点和两个尾部使用并集界，就得到所要的结论。若$d \ge 6\delta^{-2}\log n$，则这个界至多为$2n \cdot n^{-2}$。

2. @exr:sgv-sparse-degrees用切比雪夫不等式证明了这一点，证明针对的是度数为$k$的顶点数。
:::

对于常数$d$和很大的$n$，既有孤立顶点，也有度数超过平均度数十倍的顶点。当$n = 1000$和$d = 5$时，孤立顶点的平均个数是$1000\,(1 - p)^{999} = 6.65$，度数至少为13的顶点的平均个数是$1.96$。@fig:sgv-degrees比较了两个各有1000个顶点的图。

::: figure fig:sgv-degrees {fig=p8-sgv-degrees width=1.0 panels=2}
两个各有1000个顶点的随机图，图中每个点的纵坐标是度数除以平均度数$d$。每个点代表一个顶点，虚线位于1处。(a) $p = \frac{1}{2}$，所以$d = 499.5$：所有度数都在平均值的15%以内。(b) $d = 5$：度数从0一直延伸到超过平均值两倍。
:::

::: check chk:sgv-bennett
1. 一页平均出现一个印刷错误，服从泊松分布。用@prop:sgv-poisson给出至少出现5个印刷错误的概率的界。精确值是$3.7 \cdot 10^{-3}$。
2. 一个有$n = 10^6$个顶点的图中，要使所有度数都在$d$的10%以内且概率至少为$1 - 2 \cdot 10^{-6}$，根据上述命题，$d$至少要多大？
:::
