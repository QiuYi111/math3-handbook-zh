---
title: 克罗内克引理与柯尔莫哥洛夫强大数定律
---

@sec:slaw-random-series把强大数定律化为随机级数：若$\sum_k (X_k - \mu)/k$收敛，则平均值趋于$\mu$。这一步是纯粹关于实数的事实，不含任何随机性。我们先在带符号的调和级数的一条路径上看它。

::: example ex:slaw-kronecker-signs (从级数到平均值)
设$\varepsilon_k$为公平符号，$u_n = \sum_{k \le n} \varepsilon_k / k$，和$u_0 = 0$。每个符号均为$\varepsilon_k = k (u_k - u_{k-1})$，因此可运用分部求和法得
$$ \varepsilon_1 + \cdots + \varepsilon_n = \sum_{k \le n} k (u_k - u_{k-1}) = n u_n - \sum_{k=0}^{n-1} u_k . $$
除以$n$：
$$ \frac{\varepsilon_1 + \cdots + \varepsilon_n}{n} = u_n - \frac1n \sum_{k=0}^{n-1} u_k . $$
该级数几乎处处收敛，由@thm:slaw-variance-series可知。在这样的路径上$u_n \to u$，$u_0, \ldots, u_{n-1}$的平均值趋近于相同的$u$。因此，符号的平均值趋近于$0$。@fig:slaw-kronecker绘制了$u_n$，并计算了一条路径上的$u_k$的平均值：两条曲线相交，它们之间的差距即为符号的平均值。
:::

::: figure fig:slaw-kronecker {fig=p3-slaw-kronecker width=1.0 panels=2}
一条公平的路径，对抗$\log_{10} n$，直到$n$，达到$10^5$。（a）部分和$u_n = \sum_{k \le n} \varepsilon_k / k$（实线）及其运行平均值$\frac1n \sum_{k < n} u_k$（虚线）；两者最终趋于同一数值。（b）平均值赋予$u_0, \ldots, u_{n-1}$的权重$1/n$，在$n = 10$和$n = 40$之间：每个固定的$u_k$所获得的权重趋于$0$。
:::

## 克罗内克引理

::: lemma lem:slaw-kronecker (克罗内克引理)
设 $0 < b_1 \le b_2 \le \cdots$与 $b_n \to \infty$，设 $x_1, x_2, \ldots$为实数。若 $\sum_n x_n / b_n$收敛，则
$$ \frac{1}{b_n} \sum_{k \le n} x_k \to 0 . $$
:::

::: proof
设 $u_n = \sum_{k \le n} x_k / b_k$，且 $u_0 = 0$ 与 $b_0 = 0$，并设 $u = \lim_n u_n$。则 $x_k = b_k (u_k - u_{k-1})$，且利用分部求和得
$$ \sum_{k \le n} x_k = b_n u_n - \sum_{k \le n} (b_k - b_{k-1}) u_{k-1} . $$
令$w_k = (b_k - b_{k-1}) / b_n$，其中$k \le n$。这些权重至少为$0$，且总和为$1$。所以
$$ \frac{1}{b_n} \sum_{k \le n} x_k = u_n - \sum_{k \le n} w_k u_{k-1} = (u_n - u) - \sum_{k \le n} w_k (u_{k-1} - u) . $$
第一项趋于 $0$。对于第二项，固定 $\varepsilon > 0$，选取 $K$ 使得 $|u_{k-1} - u| < \varepsilon$ 成立于 $k > K$。令 $B = \max_k |u_k - u|$，由于 $(u_k)$ 收敛，故该值有限。然后
$$ \Big| \sum_{k \le n} w_k (u_{k-1} - u) \Big| \le \frac{b_K}{b_n} B + \varepsilon , $$
而右边在$n$很大时小于$2\varepsilon$，因为$b_n \to \infty$。
:::

证明表明：若每个固定项的权重都趋于$0$，则权重为$w_k$的加权平均保持极限。这就是**克罗内克引理**。@fig:slaw-kronecker的权重是$b_k = k$的情形，此时$w_k = 1/n$。

## 柯尔莫哥洛夫强大数定律

::: theorem thm:slaw-kolmogorov (柯尔莫哥洛夫强大数定律)
设$X_1, X_2, \ldots$相互独立，方差有限，并假设
$$ \sum_n \frac{\operatorname{Var}(X_n)}{n^2} < \infty . $$
则 $\frac1n \sum_{k \le n} (X_k - \mathbb{E}[X_k]) \to 0$ 几乎必然成立。
:::

::: proof
变量$(X_k - \mathbb{E}[X_k])/k$相互独立，均值为$0$，方差为$\operatorname{Var}(X_k)/k^2$。这些方差之和有限，所以由@thm:slaw-variance-series，$\sum_k (X_k - \mathbb{E}[X_k])/k$几乎必然收敛。在该事件上，@lem:slaw-kronecker连同$b_k = k$和$x_k = X_k - \mathbb{E}[X_k]$给出结论。
:::

这是**柯尔莫哥洛夫强定律**。它不需要独立同分布，方差可以增长。

::: example ex:slaw-growing-terms (增长项)
设$X_n = \varepsilon_n n^{0.4}$，其中为公平符号。方差$n^{0.8}$增大，但$\sum_n n^{0.8}/n^2 = \sum_n n^{-1.2} < \infty$。所以$S_n / n \to 0$几乎必然成立。对于$X_n = \varepsilon_n n^{a}$，当$a < \frac12$时条件成立。在$a = \frac12$时条件不成立，结论也不成立：$\operatorname{Var}(S_n / n) = (n+1)/(2n) \to \frac12$，而第七章说明$S_n / n$接近于方差为$\frac12$的正态分布。该条件仍非必要，@exr:slaw-not-necessary给出了一个反例：条件不成立但$S_n / n \to 0$。
:::

::: example ex:slaw-varying-coins (偏差不同的硬币)
设$X_n$为相互独立的指示变量，且$\mathbb{P}(X_n = 1) = p_n$，其中$p_n \in [0, 1]$为任意数。则$\operatorname{Var}(X_n) \le \frac14$，所以
$$ \frac{X_1 + \cdots + X_n}{n} - \frac{p_1 + \cdots + p_n}{n} \to 0 \quad \text{almost surely.} $$
正面的频率趋近于平均偏差，即使偏差没有极限。
:::

## 独立同分布情形的截断法

对于均值有限但方差无限的独立同分布序列，@thm:slaw-kolmogorov不能直接适用。对第$n$项在水平$n$处截断可以弥补这一点。由此得到N6（@thm:fub-strong-law）中关于相互独立变量的强大数定律，这是第二种证明。

::: proposition prop:slaw-iid-truncation (截断法的强定律)
设$X_1, X_2, \ldots$独立同分布，满足$\mathbb{E}[|X_1|] < \infty$，均值为$\mu$。则$S_n / n \to \mu$几乎必然成立。
:::

::: proof
令$Y_n = X_n \mathbf{1}\{|X_n| \le n\}$，即在水平$n$处截断（@def:slaw-truncation）。

第一步，由N6的尾部公式（@prop:fub-tail-formula），
$$ \sum_{n \ge 1} \mathbb{P}(|X_n| > n) = \sum_{n \ge 1} \mathbb{P}(|X_1| > n) \le \int_0^\infty \mathbb{P}(|X_1| > t) \, dt = \mathbb{E}[|X_1|] < \infty . $$
由@thm:borel-cantelli-first，对一切充分大的$n$，$X_n = Y_n$几乎必然成立。所以$\frac1n \sum_{k \le n} (X_k - Y_k) \to 0$几乎必然成立。

第2步：$y > 0$时，有$\sum_{n \ge \max(y, 1)} 1/n^2 \le 2 / \max(y, 1)$。事实上，对$m \ge 1$，$\sum_{n \ge m} 1/n^2 \le 1/m^2 + 1/m \le 2/m$，而满足$2/m \le 2/\max(y, 1)$的最小非负整数$m \ge \max(y, 1)$。所以由@prop:mct-series（它把求和与期望交换），
$$ \sum_n \frac{\operatorname{Var}(Y_n)}{n^2} \le \sum_n \frac{\mathbb{E}[X_1^2 \mathbf{1}\{|X_1| \le n\}]}{n^2} = \mathbb{E}\Big[ X_1^2 \sum_{n \ge \max(|X_1|, 1)} \frac{1}{n^2} \Big] \le \mathbb{E}\Big[ \frac{2 X_1^2}{\max(|X_1|, 1)} \Big] \le 2 \, \mathbb{E}[|X_1|] . $$
由@thm:slaw-kolmogorov可知，$\frac1n \sum_{k \le n} (Y_k - \mathbb{E}[Y_k]) \to 0$几乎必然成立。

第3步。由控制收敛（@thm:mct-dominated）得$\mathbb{E}[Y_k] = \mathbb{E}[X_1 \mathbf{1}\{|X_1| \le k\}] \to \mu$，控制界为$|X_1|$。于是平均值$\frac1n \sum_{k \le n} \mathbb{E}[Y_k]$也趋于$\mu$，论证与@lem:slaw-kronecker证明末尾相同。三步合起来给出$S_n / n \to \mu$。
:::

::: example ex:slaw-pareto-means (均值为有限的帕累托分布)
设$X$服从帕累托分布，其中$\mathbb{P}(X > x) = x^{-1.5}$，x 满足$x \ge 1$。它的均值为$3$，方差为无穷大。在第1步中，$\sum_{n \ge 1} \mathbb{P}(X > n) = \sum_n n^{-1.5} = \zeta(1.5) = 2.612$，它小于$\mathbb{E}[X] = 3$。程序打印了随机种子$17$、$18$、$19$下运行均值的输出：

| 种子 | $n = 10^2$ | $10^4$ | $10^6$ |
| --- | --- | --- | --- |
| $17$ | $2.171$ | $2.993$ | $2.984$ |
| $18$ | $3.628$ | $2.838$ | $2.996$ |
| $19$ | $2.626$ | $2.933$ | $2.952$ |

平均值趋向于$3$，但速度很慢。当$n = 10^6$时，三者都略低于$3$：那些拉高平均值的罕见大值还没有全都出现。
:::

Etemadi 在 N6 中的证明只需要两两独立，而本证明的最大不等式需要相互独立。作为回报，级数方法对分布不同的变量给出了@thm:slaw-kolmogorov，这是 Etemadi 的方法无法涵盖的。

::: check chk:slaw-kolmogorov
1. 将@lem:slaw-kronecker与$b_n = n$和$x_n = (-1)^n$结合应用。它说明了什么？
2. 设$X_n$与均值$0$和$\operatorname{Var}(X_n) = \sqrt{n}$相互独立。$S_n / n \to 0$几乎必然成立吗？
3. 在@prop:slaw-iid-truncation的证明中，如果不在$n$处截断，而是在固定水平$c$处截断，会出什么问题？
:::
