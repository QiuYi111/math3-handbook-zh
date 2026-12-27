---
title: 答案与解法
---

## 自我检测

::: answer chk:jsn-opening
1. $\mu = 20/8 = 2.5$ 和 $\Delta = 3 \cdot 3 \cdot \frac14 \cdot 2.5 = 5.625$。
2. 由 @eq:jsn-triangle-delta 可知，对 $p > 0$ 和 $n \ge 4$，$\Delta \ge \mu$ 成立当且仅当 $3(n - 3) p^2 \ge 1$ 成立。当$n = 3$或$p = 0$时，有$\Delta = 0$，而$\Delta \ge \mu$仅对$p = 0$成立。
3. $\mathbb{P}(A_1) = \mathbb{P}(A_2) = 1/4$，所以 $\mu = 1/2$。这两个集合相交，且 $\mathbb{P}(A_1 \cap A_2) = 1/8$，所以 $\Delta = 1/4$。于是 $\mathbb{P}(A_1^c \cap A_2^c) = 1 - (1/4 + 1/4 - 1/8) = 5/8$。
:::

::: answer chk:jsn-janson
1. 在第$\mathbb{P}(A_i \cap I) = \mathbb{P}(A_i) \, \mathbb{P}(I)$步中，得到$\mathbb{P}(I \mid A_i) = \mathbb{P}(I)$，并把分母含$\mathbb{P}(I)$的界转化为分母含$\mathbb{P}(D \mid A_i)$的界。
2. 由@chk:jsn-opening可知，$\mu = 1/2$和$\Delta = 1/4$成立，概率为$5/8 = 0.625$。该界为$e^{-1/2 + 1/8} = e^{-3/8} \approx 0.687$，且$0.625 \le 0.687$。
3. 对于$q = 1$，集合$S$就是整个$[m]$，其界为$e^{-\mu + \Delta/2}$。
:::

::: answer chk:jsn-poisson
1. $S_1 = 1$和$S_2 = 1/4$，且$\mathbb{P}(X = 0) = 1/4$。当$t = 0$时，@eq:jsn-bonferroni化为$1 - 1 \le 1/4 \le 1$。
2. 圈$C_4$是严格平衡的，满足$v = e = 4$和$a_H = 8$。所以$p = c/n$和$\lambda = c^4/8$，并且当$c = 8^{1/4} \approx 1.682$时$\lambda = 1$。
3. 图$H$不是严格平衡的：它的$K_4$的密度为$3/2 > 4/3$。共享$K_4$的两个副本给出$K_2 = K_4$，其中$v_{K_2} = 4$和$e_{K_2} = 6$，而$\varphi$的变化为$-4 + \frac34 \cdot 6 = \frac12 > 0$。所以$\varphi(F) < 0$不成立，和$S''_2$不必趋于$0$。
:::

::: answer chk:jsn-clique
1. 这是推广形式$e^{-\mu^2/(2\Delta)}$，因为当$\Delta \ge \mu$时，它至多与$e^{-\mu + \Delta/2}$一样大。
2. 补集恰好包含一对，当且仅当$G(n, 1/2)$不包含这一对。所以它以概率$1/2$独立地包含每一对，这就是$G(n, 1/2)$定律。
3. 由@eq:smm-clique-ratio，平均$f$从$k_0$向下每步的增长因子超过$n/(32 \log_2 n)$。因此$\mu = f(k_0 - 3)$大于$n^3/(32 \log_2 n)^3$，而$f(k_0)$可接近$1$。$\mu$和$\mu^2/\Delta$都进入指数部分。
:::

::: answer chk:jsn-chromatic
1. 一个至少有$m$个顶点的集合$U$包含一个$m$-集$W$。$G[W]$中的独立集在$G[U]$中也是独立集。
2. $m = \lfloor 2^{20}/400 \rfloor = 2621$，且$k = \lfloor 40 - 6 \log_2 20 - 7 \rfloor = 7$。该界是$2^{20}/7 + 2621 \approx 152418$，而$n/(2 \log_2 n) \approx 26214$。此规模下，该证明给出的界远不紧。
3. 不对。在路径$a, b, c, d$中，集合$\{a, d\}$是一个最大独立集。如果程序选取它，边$bc$将被留下，还需要两种颜色。结果有$3$种颜色，而$\chi = 2$。
:::

::: answer chk:jsn-arithmetic
1. 在$[6]$中有四个公差为$d = 1$的等差数列，两个公差为$d = 2$的等差数列，因此$N_3 = 6 = 6 \cdot 4/4$。
2. $\{2, 3, 4\}$和$\{2, 4, 6\}$。第三位候选人$\{0, 2, 4\}$不在$[7]$中。
3. 对$p \le 1/2$，空集给出$\mathbb{P}(X = 0) \ge (1 - p)^n \ge e^{-2np}$。对$p > n^{-1/2}$有$np < n^2 p^3$，所以概率远大于$e^{-n^2 p^3}$。
:::

::: answer chk:jsn-limits
1. $n^2 p = n^{5/3}$和$n^2 p^2 \ln n = n^{4/3} \ln n$。上尾的指数除以因子$n^{1/3}/\ln n$，因此上尾的可能性大得多。
2. $\binom{s}{3}$.
3. 该不等式给出$\bigcap_i A_i^c$（递减事件之交）的概率上界。事件$X \ge 2\mu$是递增事件，不是这种交，证明中也没有针对它的步骤。
:::

## 解与提示

::: solution exr:jsn-triangle-sums
$\mu = \binom{10}{3} \, 0.2^3 = 0.96$和$\Delta = 3 \cdot 7 \cdot 0.04 \cdot 0.96 = 0.8064$。由于$\Delta < \mu$，@thm:jsn-extended不适用。@thm:jsn-janson得出$e^{-0.96 + 0.4032} = e^{-0.5568} \approx 0.573$。
:::

::: solution exr:jsn-harris-20
$\mu = 1140 \cdot 0.001 = 1.14$和$\Delta = 3 \cdot 17 \cdot 0.01 \cdot 1.14 = 0.5814$。哈里斯的界限是$0.999^{1140} = e^{-1.1406} \approx 0.3196$，贾森的界限是$e^{-1.14 + 0.2907} \approx 0.4277$。测试`TestBoundsNumbers`检验这些数值。
:::

::: solution exr:jsn-k0-1000
$f(15) \approx 16.96$和$f(16) \approx 0.0319$，所以$k_0 = 15$，如第3章所述。这里$2 \log_2 1000 + 1 \approx 20.93$和$20.93^8 \approx 3.68 \cdot 10^{10}$，所以指数为$-10^6 / (2.21 \cdot 10^{11}) \approx -4.5 \cdot 10^{-6}$。该界约为$0.999995$，在$n = 1000$处什么也没说。该定理是关于大$n$的陈述。@fig:jsn-tail的精确和在这些规模下给出更好的界。
:::

::: solution exr:jsn-k4-pairs
与$S$共享两个顶点的$4$-集$T$，由公共的$2$个顶点决定（$\binom{4}{2} = 6$种选法），再由$2$个新顶点决定（$\binom{n-4}{2}$种选法）。两个$K_4$共享一对，所以它们的并集有$6 + 6 - 1 = 11$对。共享三个顶点时，这类顶点的选法有$4$种，新顶点有$n - 4$种选法，并集有$6 + 6 - 3 = 9$对。
:::

::: solution exr:jsn-c4
使用如下设置：$\Omega$为配对集合，$B_C$为$4$-圈$C$的四个配对。$K_n$有$3\binom{n}{4}$个这样的圈，因此$\mu = 3\binom{n}{4} p^4$。两个不同的$4$-圈若共享一对，则共享一个配对，并集中有$6$或$5$个顶点、$7$个配对；若共享两对，则有$5$或$4$个顶点、$6$个配对。三个共同配对确定该圈。所以$\Delta = O(n^6 p^7 + n^5 p^6 + n^4 p^6)$，且$\Delta/\mu = O(n^2 p^3 + n p^2 + p^2) \to 0$。取$\varepsilon = p^4 \to 0$，@eq:jsn-two-sides给出$\ln \mathbb{P} = -(1 + o(1)) \mu$。
:::

::: solution exr:jsn-alpha-p
设$k = \lceil 2 \log_b n + 1 \rceil$。独立$k$-集的期望个数为$\binom{n}{k} (1 - p)^{\binom{k}{2}} \le (n \, b^{-(k-1)/2})^k / k! \le 1/k!$，因为$b^{(k-1)/2} \ge n$。这个期望趋于$0$，所以$\alpha < k$以高概率成立，且$\alpha \le k - 1 < 2 \log_b n + 1$。
:::

::: solution exr:jsn-colorings
映射$V \to [k]$，各类大小为$n_1, \dots, n_k$，以概率$2^{-\sum_j \binom{n_j}{2}}$是正常着色。由凸性，有$\sum_j \binom{n_j}{2} \ge k \binom{n/k}{2} = n(n/k - 1)/2$，所以正常着色的期望数量至多为$k^n 2^{-n(n/k - 1)/2}$。当$n/k \ge 2 \log_2 n / (1 - \varepsilon)$时，其$\log_2$至多为$n \log_2 n - n \log_2 n/(1 - \varepsilon) + n/2 = -n \big( \frac{\varepsilon}{1 - \varepsilon} \log_2 n - \frac12 \big) \to -\infty$。由一阶矩，$\chi > k$以高概率成立。
:::

::: hint exr:jsn-degree-one
设$A_u$为$u$的度为$1$的事件。对$r$-集$I$，按$I$内哪些顶点对是边，拆分$u \in I$中所有顶点的度均为$1$的事件。若没有这样的边对，则每个$u \in I$在$I$外有一个邻居，概率为$\big( (n - r) p (1 - p)^{n - r - 1} \big)^r (1 - p)^{\binom{r}{2}}$。证明其余情形对$S_r$的贡献为$o(1)$，且$\binom{n}{r} (np)^r e^{-rnp} \to e^{-cr}/r!$，因为$np = \ln n + \ln \ln n + c$和$np/\ln n \to 1$。
:::

::: solution exr:jsn-fixed-points
对一个$r$-集$I \subseteq [n]$，逐点固定$I$的排列有$(n - r)!$个。所以当$r \le n$时$S_r = \binom{n}{r} (n - r)!/n! = 1/r!$，当$r > n$时$S_r = 0$。对每个固定的$r$，当$n \ge r$时$S_r = 1/r!$成立，而@thm:jsn-brun的第2部分取$\lambda = 1$得到$\mathbb{P}(X_n = k) \to e^{-1}/k!$。
:::

::: solution exr:jsn-four-term
固定$d$，等差数列$\{a, \dots, a + 3d\}$共有$n - 3d$个，所以$N_4 = \sum_{3d < n} (n - 3d) = (1 + o(1)) n^2/6$，且$\mu = (1 + o(1)) n^2 p^4/6$。一个数最多出现在$4(n - 1)$个长度为$4$的等差数列中，两个数最多出现在$\binom{4}{2} = 6$个等差数列中，因为它们的两个位置决定了$a$和$d$。两个相关的等差数列共享$1$、$2$或$3$个数，它们的并集中包含$7$、$6$或$5$个数。所以有$\Delta \le \mu (16 n p^3 + 36 p^2 + 36 p)$，且有$\Delta/\mu \to 0$，因为$n p^3 \to 0$。借助$\varepsilon = p^4$，@eq:jsn-two-sides完成证明。
:::

::: solution exr:jsn-compute
测试`TestEstimateBetweenBounds`在`examples/D4/janson/janson_test.go`中用生成器`rand.NewPCG(9, 9)`做这项计算，并检查每个估计值都在两界之间，误差至多三个标准误差。数值如下。

| $p$ | 哈里斯 | 估计值 | 贾森 | 标准误差 |
| --- | --- | --- | --- | --- |
| 0.003 | 0.9956 | 0.9961 | 0.9956 | 0.0004 |
| 0.006 | 0.9657 | 0.9655 | 0.9659 | 0.0013 |
| 0.009 | 0.8888 | 0.8907 | 0.8900 | 0.0022 |
| 0.012 | 0.7562 | 0.7574 | 0.7607 | 0.0030 |
| 0.015 | 0.5794 | 0.5923 | 0.5899 | 0.0035 |
| 0.018 | 0.3894 | 0.4052 | 0.4071 | 0.0035 |
| 0.021 | 0.2237 | 0.2452 | 0.2462 | 0.0030 |
| 0.024 | 0.1070 | 0.1242 | 0.1290 | 0.0023 |
| 0.027 | 0.0415 | 0.0540 | 0.0581 | 0.0016 |
| 0.030 | 0.0127 | 0.0203 | 0.0225 | 0.0010 |

三个估计值在贾森界之上，分别在$p = 0.003$、$0.009$和$0.015$处；一个在哈里斯界之下，在$p = 0.006$处；各自相差不到$1.3$个标准误差。两界之差随$p$增大而增大，而估计值始终接近贾森界。
:::

::: solution exr:jsn-lean
Mathlib 证明了该不等式为`SimpleGraph.cliqueNum_le_chromaticNumber`。团数是自然数，而色数位于`ℕ∞`，所以该命题把前者强制转换。

```lean
import Mathlib.Combinatorics.SimpleGraph.Coloring.Vertex

open SimpleGraph

example {V : Type*} (G : SimpleGraph V) : (G.cliqueNum : ℕ∞) ≤ G.chromaticNumber :=
  G.cliqueNum_le_chromaticNumber
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: hint exr:jsn-lower-tail
对$s \ge 0$，设$\Psi(s) = \mathbb{E} e^{-sX}$。写出$X = Y_i + Z_i$，其中$Y_i$统计满足$j = i$或$j \sim i$的事件$A_j$。已知$A_i$，用@thm:corr-harris证明$\mathbb{E}[\mathbf{1}_{A_i} e^{-sX}] \ge \mathbb{P}(A_i) \, \mathbb{E}[e^{-sY_i} \mid A_i] \, \Psi(s)$。然后詹森不等式给出$-(\ln \Psi)'(s) \ge \mu \, e^{-s(\mu + \Delta)/\mu}$。从$0$积分到$s$，对$e^{-sX}$应用马尔可夫不等式，并选取$s$。
:::

::: hint exr:jsn-k4-extended
对于$p \ge n^{-2/5}$，当$n$很大时，有$3np^2 \ge 4$。因此，$\Delta$中$6\binom{n-4}{2} p^{11}$项在@ex:jsn-k4中占主导地位，$\Delta \ge \mu$，且$\Delta \le 6 n^2 \binom{n}{4} p^{11}$。然后$\mu^2/(2\Delta) \ge \binom{n}{4} p / (12 n^2) \ge c n^2 p$。对于下界，使用无边的图：当$p \le 1/2$时，有$(1 - p)^{\binom{n}{2}} \ge e^{-n^2 p}$。
:::

::: hint exr:jsn-clique-p
沿用@thm:jsn-clique-tail的证明，把$2$换成$1/p$。先重新推导@prop:smm-clique-k0和@lem:smm-clique-variance的证明以适用于$f(k) = \binom{n}{k} p^{\binom{k}{2}}$：现在$k_0 = 2 \log_{1/p} n - O(\log \log n)$，且$h(i)$带有因子$p^{-\binom{i}{2}}$。常数变了，但$\Delta/\mu^2 = O(k^8/n^2)$和$\mu \ge n^{3 - o(1)}$仍成立。
:::

::: hint exr:jsn-chromatic-p
下界来自@exr:jsn-alpha-p和$\chi \ge n/\alpha$。对上界，$G(n, p)$的独立集是补图的团，而补图服从$G(n, 1 - p)$的分布。对每个含$\lfloor n/(\log n)^2 \rfloor$个顶点的集合应用@exr:jsn-clique-p，其中取$1 - p$，并沿用@thm:jsn-chromatic的证明。
:::

::: hint exr:jsn-bollobas
随机选取一族$k$-团：每个团以概率$q$保留；对每一对共享两个或更多顶点的已保留团，两个团都删除。剩余团的期望个数至少为$q\mu - q^2\Delta$。把@thm:jsn-clique-tail的证明中的$k_0 - 3$换成$k_0 - 4$，即得$\Delta/\mu^2 = O(k^8/n^2)$和$\Delta \ge \mu$。取$q = \mu/(2\Delta)$时，期望值为$\mu^2/(4\Delta) = \Omega(n^2/k^8)$。改变一条边，$Y$的变化至多为$1$；@cor:expo-graph-lipschitz结合$\lambda = \mathbb{E} Y / \sqrt{N}$给出$\mathbb{P}(Y = 0) \le e^{-2 (\mathbb{E} Y)^2 / N}$，其中$N = \binom{n}{2}$。
:::

::: hint exr:jsn-laplace
依照@exr:jsn-lower-tail的提示做到$-(\ln \Psi)'(s) \ge \mu \, e^{-s(\mu + \Delta)/\mu}$。从$0$到$s$积分，得到$\ln \Psi(s) \le -\frac{\mu^2}{\mu + \Delta} \big( 1 - e^{-s(\mu + \Delta)/\mu} \big)$；令$s \to \infty$，因为$\Psi(s) \to \mathbb{P}(X = 0)$。比较时用$\mu + \Delta \le 2 \max(\mu, \Delta)$。
:::
