---
title: 伯恩斯坦不等式
---

上界$\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$仅在$|\lambda| \le \frac{1}{K}$时成立，这解释了@sec:sgv-opening中的两种情形。切尔诺夫方法希望$\lambda$与偏差$t$成正比。当$t$较小时，这样的$\lambda$是允许的，结果为$e^{-ct^2}$。当$t$较大时，允许的最佳取值是区间端点，它不依赖于$t$，结果为$e^{-ct}$。

## 次指数项

::: theorem thm:sgv-bernstein (和的伯恩斯坦不等式) {lean="none: Mathlib has no Orlicz norm"}
设$X_1, \ldots, X_n$相互独立，均值为0，且$\lVert X_i \rVert_{\psi_1} \le K_i$，其中$K_i > 0$。令$V = \sum_i K_i^2$和$M = \max_i K_i$。则对每个$t \ge 0$
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\min\Big(\frac{t^2}{4V}, \frac{t}{2M}\Big)\Big) . $$ {#eq:sgv-bernstein}
如果所有$K_i \le K$，那么对每个满足$a \ne 0$的向量$a \in \mathbb{R}^n$
$$ \mathbb{P}\Big(\Big|\sum_{i=1}^n a_iX_i\Big| \ge t\Big) \le 2\exp\Big(-\min\Big(\frac{t^2}{4K^2|a|^2}, \frac{t}{2K\max_i|a_i|}\Big)\Big) . $$ {#eq:sgv-bernstein-weights}
:::

这个定理以及下一个定理都是**伯恩斯坦关于和的不等式**。

::: proof
令$S = \sum_i X_i$。由@prop:sgv-psi1，对$0 \le \lambda \le \frac{1}{M}$有$\mathbb{E}[e^{\lambda X_i}] \le e^{K_i^2\lambda^2}$，因为$\frac{1}{M} \le \frac{1}{K_i}$。由独立性和切尔诺夫界得
$$ \mathbb{P}(S \ge t) \le e^{V\lambda^2 - \lambda t} \qquad \text{for } 0 \le \lambda \le \frac{1}{M} . $$
若$t \le 2V/M$，则可取$\lambda = t/(2V)$，指数为$-t^2/(4V)$。若$t > 2V/M$，取$\lambda = \frac{1}{M}$。则$V < tM/2$，指数为$\frac{V}{M^2} - \frac{t}{M} < \frac{t}{2M} - \frac{t}{M} = -\frac{t}{2M}$。两种情况下指数都不超过$-\min(t^2/(4V), t/(2M))$。

对于第二个界，对变量$a_iX_i$（其中$a_i \ne 0$）以及$-a_iX_i$应用第一个界，它们的范数都不超过$|a_i|K$。
:::

两项在$t = 2V/M$处相等；当$n$项的范数都为$K$时，该值为$2nK$。如果每项的方差量级为$K^2$，则钟形曲线延伸到约$\sqrt{n}$个标准差处。如果已知矩母函数，直接估计能得到更好的常数。

::: example ex:sgv-chi-squared (卡方分布)
令$Y = g_1^2 + \cdots + g_n^2$，其中各标准高斯变量相互独立。则$Y$服从自由度为$n$的卡方分布（@def:cl-chi-squared），均值为$n$，方差为$2n$。对于$0 \le \lambda \le \frac{1}{4}$
$$ \log\mathbb{E}\big[e^{\lambda(g^2 - 1)}\big] = -\lambda - \frac{1}{2}\log(1 - 2\lambda) = \sum_{k \ge 2} \frac{(2\lambda)^k}{2k} \le \frac{1}{4}\sum_{k \ge 2}(2\lambda)^k = \frac{\lambda^2}{1 - 2\lambda} \le 2\lambda^2 . $$
同样的上界对$-\frac{1}{4} \le \lambda < 0$也成立，因为此时级数不超过它的第一项$\lambda^2$。因此定理的证明在$K_i^2 = 2$和$M = 4$下依然成立，并给出
$$ \mathbb{P}(|Y - n| \ge t) \le 2\exp\Big(-\min\Big(\frac{t^2}{8n}, \frac{t}{8}\Big)\Big) . $$ {#eq:sgv-chi-squared}
特别地，对$0 \le \delta \le 1$，有$\mathbb{P}(|Y - n| \ge \delta n) \le 2e^{-\delta^2n/8}$。

对于$n = 100$和$t = 10$，精确的尾部$0.232$接近方差为200的高斯尾部$0.240$。对于$t = 100$，两个数值分别为$1.2 \cdot 10^{-8}$和$7.7 \cdot 10^{-13}$。@fig:sgv-two-regimes展示了两种情形。
:::

::: figure fig:sgv-two-regimes {fig=p8-sgv-two-regimes width=1.0 panels=2}
两种情形。（a）伯恩斯坦不等式在$V = 1$和$M = 1$下的指数$\min(t^2/(4V), t/(2M))$（实线）。它先沿抛物线增长到$t = 2V/M = 2$，之后沿直线增长；虚线部分未使用。（b）自由度为100的卡方分布的尾概率$\mathbb{P}(Y \ge 100 + t)$（点线）、同方差的高斯尾概率（虚线）以及上界$\exp(-\min(t^2/800, t/8))$（实线），采用对数刻度。
:::

## 方差较小的有界项

霍夫丁不等式用于有界变量，没有利用方差，因此对稀有事件给出的界很松。伯恩斯坦的第二个定理在均值附近利用方差，只在远离均值处利用每项的界。

::: theorem thm:sgv-bernstein-bounded (有界项的伯恩斯坦不等式) {lean="none: not in Mathlib"}
设$X_1, \ldots, X_n$相互独立，均值为0，且几乎必然满足$|X_i| \le M$，并令$\sigma^2 = \sum_i \mathbb{E}[X_i^2] > 0$。则对每个$t \ge 0$
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\frac{t^2}{2(\sigma^2 + Mt/3)}\Big) . $$ {#eq:sgv-bernstein-bounded}
:::

::: proof
对$k \ge 2$，有$\mathbb{E}[X_i^k] \le M^{k-2}\,\mathbb{E}[X_i^2]$和$k! \ge 2 \cdot 3^{k-2}$。由于$X_i$有界，级数一致收敛。所以对$0 \le \lambda < 3/M$
$$ \mathbb{E}[e^{\lambda X_i}] = 1 + \sum_{k \ge 2} \frac{\lambda^k\,\mathbb{E}[X_i^k]}{k!} \le 1 + \frac{\lambda^2\,\mathbb{E}[X_i^2]}{2}\sum_{k \ge 2}\Big(\frac{\lambda M}{3}\Big)^{k-2} \le \exp\Big(\frac{\lambda^2\,\mathbb{E}[X_i^2]}{2(1 - \lambda M/3)}\Big) . $$
令$D = \sigma^2 + Mt/3$和$\lambda = t/D$。则$\lambda M/3 < 1$和$1 - \lambda M/3 = \sigma^2/D$。将$n$个界相乘，并使用切尔诺夫界。指数不超过
$$ \frac{\lambda^2\sigma^2}{2(1 - \lambda M/3)} - \lambda t = \frac{\lambda^2D}{2} - \lambda t = \frac{t^2}{2D} - \frac{t^2}{D} = -\frac{t^2}{2D} . $$
:::

当$t$较小时，该界接近$e^{-t^2/(2\sigma^2)}$；当$t$较大时，接近$e^{-3t/(2M)}$。关于$-X_i$的定理给出下尾的界。

::: check chk:sgv-bernstein
1. 设$X_i = \xi_i - 1$，其中$\xi_i$是$n$个相互独立的均值为1的指数变量。对哪些$t$，满足$\lVert X_i \rVert_{\psi_1} \le 4$的@eq:sgv-bernstein会用到$t/(2M)$这一项？
2. 10000个相互独立的变量之和，每个变量均值为0、取值在$[-1, 1]$中、方差为$0.01$：对$t = 50$比较霍夫丁不等式和伯恩斯坦不等式的界。
:::
