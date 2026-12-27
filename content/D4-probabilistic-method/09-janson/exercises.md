---
title: 练习
---

::: exercise exr:jsn-triangle-sums {level=1}
计算$G(10, 0.2)$中三角形的$\mu$和$\Delta$。判断@thm:jsn-extended是否适用，并给出@sec:jsn-janson中关于无三角形概率的最佳界。
:::

::: exercise exr:jsn-harris-20 {level=1}
对于$G(20, 0.1)$，用精确的乘积计算哈里斯下界@eq:jsn-harris，并计算无三角形概率的詹森上界。
:::

::: exercise exr:jsn-k0-1000 {level=1}
用程序或计算器求$n = 1000$时的$k_0$。然后对$n = 1000$计算@eq:jsn-clique-tail的右边。它说明了什么？
:::

::: exercise exr:jsn-k4-pairs {level=1}
在@ex:jsn-k4中，解释与一个固定$4$元集共享$2$或$3$个顶点的$4$元集个数$6 \binom{n-4}{2}$和$4(n - 4)$，以及指数$11$和$9$。
:::

::: exercise exr:jsn-c4 {level=2}
设$p > 0$且$p \, n^{2/3} \to 0$。证明$G(n, p)$中没有$4$圈的概率是$\exp\big( -(1 + o(1)) \, 3 \binom{n}{4} p^4 \big)$。
:::

::: exercise exr:jsn-alpha-p {level=2}
设$0 < p < 1$固定，且设$b = 1/(1 - p)$。证明$\alpha(G(n, p)) < 2 \log_b n + 1$以高概率成立。
:::

::: exercise exr:jsn-colorings {level=2}
设 $\varepsilon > 0$ 和 $k \le (1 - \varepsilon) \, n / (2 \log_2 n)$。对 $G(n, 1/2)$ 的恰当着色数 $V \to [k]$ 的平均值给出上界，并在不考虑 @cor:jsn-independence-number 的情况下，推出 @thm:jsn-chromatic 的下界。
:::

::: exercise exr:jsn-degree-one {level=2}
设$c$为实常数，且$p = (\ln n + \ln \ln n + c)/n$。利用@thm:jsn-brun证明：在$G(n, p)$中，度数为$1$的顶点个数依分布收敛于均值为$e^{-c}$的泊松分布。
:::

::: exercise exr:jsn-fixed-points {level=2}
设$X_n$是$[n]$上的均匀随机置换的不动点个数。精确计算$S_r$，并由@thm:jsn-brun推出$X_n$依分布收敛于均值为$1$的泊松分布。
:::

::: exercise exr:jsn-four-term {level=2}
设 $p > 0$ 和 $p \, n^{1/3} \to 0$。证明：随机集合 $R \subseteq [n]$ 是 @sec:jsn-arithmetic 的子集时，它不含长度为$4$的等差数列的概率为 $\exp\big( -(1 + o(1)) \, n^2 p^4 / 6 \big)$。
:::

::: exercise exr:jsn-compute {level=2 compute=true}
对于$n = 100$和$p = 0.003, 0.006, \dots, 0.030$，估计$G(n, p)$不含三角形的概率，用$20000$次采样、固定随机种子，估计这个概率。打印每个估计值、其标准误差，以及@alg:jsn-bounds给出的界。
:::

::: exercise exr:jsn-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，声明并证明：图的团数不超过其色数，其中用`SimpleGraph.cliqueNum`和`SimpleGraph.chromaticNumber`表示团数和色数。使用`SimpleGraph.cliqueNum_le_chromaticNumber`。
:::

::: exercise exr:jsn-lower-tail {level=3}
在@def:jsn-setting的设定下，设$X$为事件$A_i$中发生的个数，设$\mu > 0$，并设$0 \le t \le 1$。证明
$$ \mathbb{P}\big( X \le (1 - t) \mu \big) \le \exp\Big( -\frac{t^2 \mu^2}{2 (\mu + \Delta)} \Big) . $$
:::

::: exercise exr:jsn-k4-extended {level=3}
证明存在常数$c > 0$，使得对所有充分大的$n$和$n^{-2/5} \le p \le 1$，有$\mathbb{P}(G(n, p) \text{ has no } K_4) \le e^{-c n^2 p}$成立。证明指数项的阶$n^2 p$对$p \le 1/2$是正确的。
:::

::: exercise exr:jsn-clique-p {level=3}
设$0 < p < 1$为固定值，设$f(k) = \binom{n}{k} p^{\binom{k}{2}}$，并设$k_0$为满足$f(k) \ge 1$的最大$k$。证明$\mathbb{P}(\omega(G(n, p)) < k_0 - 3) \le e^{-n^{2 - o(1)}}$。
:::

::: exercise exr:jsn-chromatic-p {level=3}
设$0 < p < 1$为固定值，且设$b = 1/(1 - p)$。证明$\chi(G(n, p)) = (1 + o(1)) \, n / (2 \log_b n)$以高概率成立。
:::

::: exercise exr:jsn-bollobas {level=4 source=bollobas1988}
阅读 Bollobás 的论文。设$k = k_0 - 4$，并设$Y$为$G(n, 1/2)$中大小为$k$的团的最大个数，要求任意两个团至多有一个公共顶点。证明$\mathbb{E} Y \ge n^{2 - o(1)}$，并由@cor:expo-graph-lipschitz推得$\mathbb{P}(\omega(G(n, 1/2)) < k) \le e^{-n^{2 - o(1)}}$。
:::

::: exercise exr:jsn-laplace {level=4 source=jansonluczakrucinski2000}
阅读 Janson、Łuczak 和 Ruciński 的书第2章。利用$\mu > 0$和函数$\Psi(s) = \mathbb{E} e^{-sX}$，证明$\mathbb{P}(X = 0) \le e^{-\mu^2/(\mu + \Delta)}$：用@thm:corr-harris给出 $-(\ln \Psi)'(s)$ 的下界，积分，再令$s \to \infty$。由这个界推出@eq:jsn-combined。
:::
