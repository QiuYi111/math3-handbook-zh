---
title: 练习
---

::: exercise exr:smm-triangle-variance {level=1}
设$T$为$G(n, p)$中的三角形个数。

1. 对于$n = 4$，证明$K_4$的4个三角形中任意两个共享一条边。对$p = 1/2$，在“共享一条边”的关系下，计算$\mu$、$\Delta$和$\operatorname{Var} T$。
2. 对$n = 5$和$p = 1/2$做同样的处理。
3. 在两种情况下比较$\operatorname{Var} T$与@prop:smm-variance-indicators的界$\mu + \Delta$。@thm:smm-second-moment的界在这里有用吗？
:::

::: exercise exr:smm-fixed-points-small {level=1}
列出$\{1, 2, 3\}$的6个排列及其不动点个数。计算$\mathbb{E} F$、$\mathbb{E}[F^2]$和$\mathbb{P}(F \ge 1)$，并与@prop:smm-fixed-points和值$1 - D_3/3!$核对。
:::

::: exercise exr:smm-clique-f100 {level=1}
设 $n = 100$。计算 $f(k) = \binom{100}{k} 2^{-\binom{k}{2}}$ 对于 $k = 8$、9 和 10 的值，并求出 $k_0$。检查 @eq:smm-clique-ratio 在 $f(9)$ 与 $f(10)$ 之间的比值。一阶矩对 $\mathbb{P}(\omega(G(100, 1/2)) \ge 10)$ 有何说明？
:::

::: exercise exr:smm-binomial-zero {level=1}
设$X$服从二项分布$B(100, 0.05)$。计算@eq:smm-second-moment和@eq:smm-pz-zero在$\mathbb{P}(X = 0)$上的界限，并与真实值$0.95^{100}$比较。
:::

::: exercise exr:smm-zero-bound {level=2}
设 $X \ge 0$ 与 $0 < \mathbb{E}[X^2] < \infty$。

1. 写$X = X \mathbf{1}[X > 0]$，并使用柯西不等式直接证明$\mathbb{P}(X > 0) \ge (\mathbb{E} X)^2 / \mathbb{E}[X^2]$。
2. 证明当$X$只取0和$a > 0$两个值时，此界取等号。
3. 推导出$\mathbb{P}(X = 0) \le \operatorname{Var} X / (\operatorname{Var} X + (\mathbb{E} X)^2)$，并与@eq:smm-second-moment进行比较。
:::

::: exercise exr:smm-pz-fourth {level=2}
设$a_1, \dots, a_m$为实数，不全为0，且设$\varepsilon_1, \dots, \varepsilon_m$为独立符号，每个$+1$或$-1$的概率为$1/2$。设$S = \sum_i \varepsilon_i a_i$和$s^2 = \sum_i a_i^2$。

1. 证明 $\mathbb{E}[S^2] = s^2$ 和 $\mathbb{E}[S^4] \le 3 s^4$。
2. 将@thm:smm-paley-zygmund应用于$S^2$，证明$\mathbb{P}(\lvert S \rvert > s/2) \ge 3/16$。
:::

::: exercise exr:smm-two-cycles {level=2}
设$C$为一个均匀随机排列中长度为2的循环个数，其排列长度为$[n]$，且有$n \ge 4$。

1. 证明$\mathbb{E} C = 1/2$和$\mathbb{E}[C (C - 1)] = 1/4$。
2. 用@thm:smm-paley-zygmund证明$\mathbb{P}(C \ge 1) \ge 1/3$。@thm:smm-second-moment给出什么？
:::

::: exercise exr:smm-triangle-threshold {level=2}
设$T$为$G(n, p)$中的三角形个数。证明：当$np \to 0$时，$T = 0$以高概率成立；当$np \to \infty$时，$T > 0$以高概率成立。按@thm:smm-k4-threshold的证明方法，估计$\Delta / \mu^2$。
:::

::: exercise exr:smm-lambda-best {level=2}
在证明@thm:smm-subset-sums时，让$\lambda > 1$保持任意。

1. 证明 $n \ge \bigl( 2^k (1 - 1/\lambda^2) - 1 \bigr) / (\lambda \sqrt{k})$。
2. 证明函数$(1 - 1/\lambda^2)/\lambda$在$\lambda = \sqrt{3}$处取得最大值，因此对于大的$k$，该证明中的取法是最好的一种。
:::

::: exercise exr:smm-subset-sums-search {level=2 compute=true}
编写一个搜索程序：对于$k = 1, \dots, 7$，找出最小的$n$，使得$[n]$的某个$k$元子集具有互不相同的子集和，如@alg:smm-subset-sums所示。为每个$k$打印一个集合，并验证最大元素依次为 1、2、4、7、13、24 和 44。有多少个含 5 个元素且最大元素为 13 的集合？
:::

::: exercise exr:smm-lean-chebyshev {level=2 lean=true}
用 Mathlib 中的切比雪夫不等式`ProbabilityTheory.meas_ge_le_variance_div_sq`，证明@thm:smm-second-moment中的第一个结论。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} [IsFiniteMeasure μ]
    {X : Ω → ℝ} (hX : MemLp X 2 μ) (hpos : 0 < μ[X]) :
    μ {ω | X ω = 0} ≤ ENNReal.ofReal (variance X μ / (μ[X]) ^ 2) := by
  sorry
```
:::

::: exercise exr:smm-prime-set {level=3}
设$P$为一组素数，使得$S(x) = \sum_{p \in P, \, p \le x} 1/p$趋于无穷，例如素数$p \equiv 1 \pmod 4$。设$\omega_P(n)$为$P$中能整除$n$的素数个数。证明：对每个$g(N) \to \infty$，除了$o(N)$个之外，所有$n \le N$都满足$\lvert \omega_P(n) - S(N) \rvert \le g(N) \sqrt{S(N)}$。利用$S(N) - S(N^{1/10})$有界这一事实，它由@eq:smm-mertens推出。
:::

::: exercise exr:smm-subset-vectors {level=3}
设$v_1, \dots, v_k$为$\{0, 1, \dots, n\}^d$中的向量，其$2^k$个子集和两两不同。借鉴@thm:smm-subset-sums的证明：对随机子集和的每个坐标应用切比雪夫不等式，使用闭盒子，并用并集界。证明$2^{k - 1} \le (\sqrt{2d k} \, n + 1)^d$。
:::

::: exercise exr:smm-c4-threshold {level=3}
设$Y$为$G(n, p)$中长度为 4 的圈数。证明$n^{-1}$是$Y > 0$的阈值。列出两个不同的 4-圈共享边的各种方式，并分别估计$\Delta$中来自每种方式的部分。
:::

::: exercise exr:smm-clique-p {level=3}
设$0 < p < 1$固定，设$f_p(k) = \binom{n}{k} p^{\binom{k}{2}}$为$G(n, p)$中大小为$k$的团的平均个数。设$k_0$为满足$f_p(k) \ge 1$的最大$k$。调整@prop:smm-clique-k0、@lem:smm-clique-variance和@thm:smm-clique-two-point，证明$\omega(G(n, p))$以高概率只取两个值之一，且$\omega(G(n, p)) / (2 \log_{1/p} n) \to 1$依概率成立。
:::

::: exercise exr:smm-longest-run {level=3}
抛一枚均匀硬币$n$次，设$R_n$为最长连续正面序列的长度。设$\varepsilon > 0$。

1. 用一阶矩法证明$R_n \le (1 + \varepsilon) \log_2 n$以高概率成立。
2. 设$k = \lfloor (1 - \varepsilon) \log_2 n \rfloor$。统计所有位置$i$，其中$i$处是反面，紧跟着$k$个正面。用二阶矩法证明$R_n \ge k$以高概率成立。
:::

::: exercise exr:smm-normal-order {level=4 source=turan1934}
证明 Turán 界
$$ \sum_{n \le N} \bigl( \omega(n) - \ln \ln N \bigr)^2 = O(N \ln \ln N) $$
对所有$N \ge 3$成立，其中求和遍历所有素数$p \le N$，且在$N^{1/10}$处不截断。展开平方项。用素数的双重求和从上方估计$\sum_{n \le N} \omega(n)^2$，从下方估计$\sum_{n \le N} \omega(n)$，并使用弱形式的@eq:smm-mertens。
:::

::: exercise exr:smm-clique-k0 {level=4 source=bollobaserdos1976}
设$d(n) = 2 \log_2 n - 2 \log_2 \log_2 n + 2 \log_2 (e/2) + 1$。证明对每个固定的$\varepsilon > 0$，有$f(d(n) + \varepsilon) \to 0$和$f(d(n) - \varepsilon) \to \infty$，其中$f$通过伽马函数推广到实数。由此推出$k_0 = \lfloor d(n) + o(1) \rfloor$，并对$n = 100$、200、1000 和$10^6$进行验证。
:::
