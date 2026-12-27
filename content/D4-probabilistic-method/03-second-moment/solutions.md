---
title: 答案与解法
---

## 自测

::: answer chk:smm-opening
1. @eq:smm-second-moment给出$\mathbb{P}(X = 0) \le 20/100 = 0.2$。取$\varepsilon = 1/2$，@eq:smm-concentration给出$\mathbb{P}(\lvert X - 10 \rvert \ge 5) \le 20/25 = 0.8$，因此$\mathbb{P}(5 < X < 15) \ge 0.2$。
2. 这些事件相互独立，因此允许空关系。于是$\mu = mq$且$\Delta = 0$，得到上界$\operatorname{Var} X \le mq$，所以$\mathbb{P}(X = 0) \le 1/(mq)$。真实的方差是$mq(1 - q)$。
3. 两个副本共享公共三角形的三条边。若$A_S$发生，则这三条边存在，所以$\mathbb{P}(A_T \mid A_S) = p^3$，而当$0 < p < 1$时它大于$\mathbb{P}(A_T) = p^6$。
:::

::: answer chk:smm-paley
1. 这里$\operatorname{Var} X = 18 - 9 = 9$。@eq:smm-second-moment给出$9/9 = 1$，这没有给出任何信息。@eq:smm-pz-zero给出$9/18 = 1/2$。
2. 最后一步对$(1 - \theta) \, \mathbb{E} X \le \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(B)}$进行平方。这需要$(1 - \theta) \, \mathbb{E} X \ge 0$成立，而由$X \ge 0$可知它成立。对于常数$X = -1$，不等式不成立：$\mathbb{P}(X > -\theta) = 0$。
3. $\mathbb{P}(A_1 \cap A_2) = 1/(n(n - 1))$，而$\mathbb{P}(A_1) \mathbb{P}(A_2) = 1/n^2$。如果$\sigma$固定1，则$\sigma(2)$在$n - 1$个值上是均匀的，而不是$n$。
:::

::: answer chk:smm-hardy-ramanujan
1. $360 = 2^3 \cdot 3^2 \cdot 5$，所以 $\omega(360) = 3$ 和 $\Omega(360) = 6$。$1024 = 2^{10}$，所以 $\omega(1024) = 1$ 和 $\Omega(1024) = 10$。
2. 协方差之和至多为$2K^2/N$，只有当$K$远小于$\sqrt{N}$时它才小。当$K = N^{1/10}$时，计数$X$与$\omega(n)$仍至多相差9。
3. $p$整除$n$的概率是$\lfloor N/p \rfloor / N$，而不是$1/p$。由于取整，$\lfloor N/(pq) \rfloor / N$并不恰好等于两个概率的乘积。证明把误差界定为不超过$2/N$。
:::

::: answer chk:smm-subset-sums
1. $\{2, 3, 4\}$的元素之和为 0、2、3、4、5、6、7 和 9，彼此不同，所以答案是肯定的。对于$\{2, 3, 5\}$，有$2 + 3 = 5$，所以答案是否定的。
2. 每个子集的概率是$2^{-k}$。由于和值不同，每个数值至多是一个子集的和。
3. 对于$k = 10$，该上界为$2045 / (3 \sqrt{30}) \approx 124.5$，而计数上界为$1023/10 = 102.3$。康威与古伊给出的集合共有309个，目前没有已知更好的集合。
:::

::: answer chk:smm-k4
1. 我们需要$\binom{1000}{4} p^6 = 1$。由$\binom{1000}{4} \approx 4.142 \cdot 10^{10}$得$p \approx 0.0170$，它等于$1.700 \, n^{-2/3}$，因为$n^{2/3} = 100$。
2. 两个最多只有一个公共顶点的4元集没有公共的边对。因此它们的事件依赖不相交的边集，相互独立，协方差为0。
3. 两项均为阶$n^{-3/2}$：第一项是$72 n^{-3/2}$，第二项约为$96 n^{-3/2}$。因此，共享一个三角形的配对给出较大的项。
:::

::: answer chk:smm-clique
1. $f(10) = f(9) \cdot 91 / (10 \cdot 2^9) = 27.68 \cdot 91 / 5120 \approx 0.492$.
2. 两个$k$元集若至多有一个公共顶点，就没有公共的边对，因此它们是团这两个事件相互独立。
3. $G(n, 1/2)$的补图的分布与$G(n, 1/2)$相同，因为每一对顶点之间是非边的概率为$1/2$，且相互独立。$G$的独立集是它的补图中的团。所以$\alpha(G(n, 1/2))$的分布与$\omega(G(n, 1/2))$相同。
:::

::: answer chk:smm-limits
1. 指数是$5 - 7 \cdot 0.7 = 0.1$和$4 - 6 \cdot 0.7 = -0.2$。
2. 不存在这样的带状图。$H'$有4个顶点和4条边，所以$\mathbb{E} X_{H'}$的阶为$(np)^4$，而三角形的均值阶为$(np)^3$。两者的阈值都是$1/n$，因为三角形与$H'$的密度相同。
3. 由@eq:smm-pz-zero得$\mathbb{E}[X^2] / (\mathbb{E} X)^2 \ge 1/\mathbb{P}(X > 0)$，它的值趋于无穷大。两边减去1。
:::

## 练习题

::: solution exr:smm-triangle-variance
1. 任意两个$\{1, 2, 3, 4\}$中的三元组共享两个顶点，因此它们的三角形共享一条边。结合$p = 1/2$：$\mu = 4p^3 = 0.5$，12个有序对得到$\Delta = 12 p^5 = 0.375$。方差的精确值是
$$ \operatorname{Var} T = 4 p^3 (1 - p^3) + 12 (p^5 - p^6) = 0.4375 + 0.1875 = 0.625 . $$
2. $K_5$有10个三角形。两个三角形共享一条边，当且仅当它们共享两个顶点。每条边包含于3个三角形中，所以得到$3 \cdot 2 = 6$个有序对；共有10条边，所以有60个有序对。于是$\mu = 1.25$、$\Delta = 60/32 = 1.875$和$\operatorname{Var} T = 10 \cdot (1/8)(7/8) + 60 (1/32 - 1/64) = 2.03125$。
3. 两个界分别是$0.875 \ge 0.625$和$3.125 \ge 2.03125$。比值$\operatorname{Var} T / \mu^2$为$2.5$和$1.3$，所以@thm:smm-second-moment对这些小的$n$不提供任何信息。
:::

::: solution exr:smm-fixed-points-small
这个恒等排列有3个不动点，三个对换各有1个，两个3-循环都没有。所以$\mathbb{E} F = (3 + 1 + 1 + 1)/6 = 1$、$\mathbb{E}[F^2] = (9 + 1 + 1 + 1)/6 = 2$和$\mathbb{P}(F \ge 1) = 4/6 = 2/3$。由于$D_3 = 2$，还有$1 - D_3/3! = 2/3$。@prop:smm-fixed-points中的界$1/2$成立。
:::

::: solution exr:smm-clique-f100
$f(8) \approx 693.2$、$f(9) \approx 27.68$和$f(10) \approx 0.492$，所以$k_0 = 9$。比值为$(100 - 9)/(10 \cdot 2^9) = 91/5120 \approx 0.0178$，且$27.68 \cdot 0.0178 \approx 0.492$。一阶矩给出$\mathbb{P}(\omega \ge 10) \le 0.492$，这说明以至少约二分之一的概率有$\omega \le 9$。它还给出$\mathbb{P}(\omega \ge 11) \le f(11) \approx 0.0039$。
:::

::: solution exr:smm-binomial-zero
$\mathbb{E} X = 5$、$\operatorname{Var} X = 100 \cdot 0.05 \cdot 0.95 = 4.75$和$\mathbb{E}[X^2] = 29.75$。@eq:smm-second-moment给出$4.75/25 = 0.19$，@eq:smm-pz-zero给出$4.75/29.75 \approx 0.160$。真实值是$0.95^{100} \approx 0.0059$。两个界都与它相差很远。它们只用了二阶矩，而真实值在均值下呈指数小。
:::

::: solution exr:smm-zero-bound
1. 由于$X \ge 0$，有$X = X \mathbf{1}[X > 0]$。柯西—施瓦茨不等式给出$\mathbb{E} X \le \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(X > 0)}$。两边非负，同时平方，再除以$\mathbb{E}[X^2]$。
2. 如果$\mathbb{P}(X = a) = q$和$\mathbb{P}(X = 0) = 1 - q$，那么$\mathbb{E} X = aq$和$\mathbb{E}[X^2] = a^2 q$，所以$(\mathbb{E} X)^2 / \mathbb{E}[X^2] = q = \mathbb{P}(X > 0)$。
3. $\mathbb{P}(X = 0) \le 1 - (\mathbb{E} X)^2 / \mathbb{E}[X^2] = \operatorname{Var} X / \mathbb{E}[X^2]$，且$\mathbb{E}[X^2] = \operatorname{Var} X + (\mathbb{E} X)^2$。它至多为$\operatorname{Var} X / (\mathbb{E} X)^2$，并且小于1。
:::

::: solution exr:smm-pz-fourth
1. 对$i \ne j$有$\mathbb{E}[\varepsilon_i \varepsilon_j] = 0$，所以$\mathbb{E}[S^2] = \sum_i a_i^2 = s^2$。在$\mathbb{E}[S^4]$中，只有每个下标都出现偶数次的乘积保留：$\mathbb{E}[S^4] = \sum_i a_i^4 + 3 \sum_{i \ne j} a_i^2 a_j^2 = 3 s^4 - 2 \sum_i a_i^4 \le 3 s^4$。
2. 将@thm:smm-paley-zygmund应用于$X = S^2$与$\theta = 1/4$：$\mathbb{P}(S^2 > s^2/4) \ge (3/4)^2 s^4 / \mathbb{E}[S^4] \ge (9/16)/3 = 3/16$。事件$S^2 > s^2/4$是事件$\lvert S \rvert > s/2$。
:::

::: solution exr:smm-two-cycles
1. 一个对$\{i, j\}$是一个$\sigma$循环，当$\sigma(i) = j$且$\sigma(j) = i$，概率为$(n - 2)!/n!$。共有$\binom{n}{2}$个这样的对，因此$\mathbb{E} C = \binom{n}{2} / (n(n - 1)) = 1/2$。数字$C(C - 1)$表示不同且不相交的2-循环的有序对数。共有$\binom{n}{2} \binom{n - 2}{2}$个不相交对的有序组合，每个组合的概率为$(n - 4)!/n!$，因此$\mathbb{E}[C(C - 1)] = 1/4$。
2. $\mathbb{E}[C^2] = 1/4 + 1/2 = 3/4$，所以$\mathbb{P}(C \ge 1) \ge (1/4)/(3/4) = 1/3$。@thm:smm-second-moment给出$\operatorname{Var} C / (\mathbb{E} C)^2 = (1/2)/(1/4) = 2$，但这说明不了什么。真正的极限是$1 - e^{-1/2} \approx 0.393$。
:::

::: solution exr:smm-triangle-threshold
平均值是$\mu = \binom{n}{3} p^3 \le (np)^3/6$，当$np \to 0$时，它趋近于0。然后$\mathbb{P}(T > 0) \le \mu \to 0$。

设$np \to \infty$。则$\mu \ge (n - 2)^3 p^3 / 6 \to \infty$。两个三角形共享一条边时相关，共享一条边也就共享两个顶点，此时它们的并集有5条边。这样的有序对共有$\binom{n}{3} \cdot 3 \cdot (n - 3)$个。所以
$$ \frac{\Delta}{\mu^2} = \frac{3 (n - 3)}{\binom{n}{3} p} = \frac{18 (n - 3)}{n (n - 1)(n - 2) \, p} \le \frac{18}{n^2 p} , $$
因为$n (n - 3) \le (n - 1)(n - 2)$。这里$n^2 p = n \cdot np \to \infty$。由@prop:smm-variance-indicators，得$\mathbb{P}(T = 0) \le 1/\mu + \Delta/\mu^2 \to 0$。
:::

::: solution exr:smm-lambda-best
1. 证明对每个$\lambda > 1$给出$1 - 1/\lambda^2 \le (\lambda n \sqrt{k} + 1)/2^k$。解出$n$。
2. 设 $g(\lambda) = \lambda^{-1} - \lambda^{-3}$。则 $g'(\lambda) = -\lambda^{-2} + 3 \lambda^{-4}$，在 $\lambda^2 = 3$处为 0，之前为正，之后为负。最大值为 $g(\sqrt{3}) = 2/(3\sqrt{3}) \approx 0.385$。当 $k$很大时，项 $-1$相对于 $2^k$很小，因此 $\lambda = \sqrt{3}$给出了最佳界。
:::

::: solution exr:smm-subset-sums-search
搜索@alg:smm-subset-sums或运行程序`MinLargest`，得到最大元素为 1、2、4、7、13、24 和 44。分别以这些数为最大元素的集合为$\{1\}$、$\{1, 2\}$、$\{2, 3, 4\}$、$\{3, 5, 6, 7\}$、$\{6, 9, 11, 12, 13\}$、$\{11, 17, 20, 22, 23, 24\}$和$\{20, 31, 37, 40, 42, 43, 44\}$。对于$k = 5$，最大元素为13的集合恰好有两个：$\{3, 6, 11, 12, 13\}$和$\{6, 9, 11, 12, 13\}$。
:::

::: solution exr:smm-lean-chebyshev
$X = 0$属于$\mathbb{E} X \le \lvert X - \mathbb{E} X \rvert$的集合中，因为存在$\lvert 0 - \mathbb{E} X \rvert = \mathbb{E} X$。Chebyshev不等式以$c = \mathbb{E} X$为界，限制了较大集合的测度。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} [IsFiniteMeasure μ]
    {X : Ω → ℝ} (hX : MemLp X 2 μ) (hpos : 0 < μ[X]) :
    μ {ω | X ω = 0} ≤ ENNReal.ofReal (variance X μ / (μ[X]) ^ 2) := by
  calc μ {ω | X ω = 0} ≤ μ {ω | μ[X] ≤ |X ω - μ[X]|} := by
        apply measure_mono
        intro ω hω
        simp only [Set.mem_setOf_eq] at hω ⊢
        rw [hω, zero_sub, abs_neg, abs_of_pos hpos]
    _ ≤ ENNReal.ofReal (variance X μ / (μ[X]) ^ 2) := meas_ge_le_variance_div_sq hX hpos
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:smm-prime-set
沿用@thm:smm-hardy-ramanujan的证明，取$K = N^{1/10}$和$X = \sum_{p \in P, \, p \le K} X_p$。与那里一样，$\omega_P(n) - 9 \le X \le \omega_P(n)$。均值为$\mathbb{E} X = S(K) + O(1)$，由@eq:smm-mertens得$S(N) - S(K) \le \sum_{K < p \le N} 1/p = \ln 10 + o(1)$，所以$\mathbb{E} X = S(N) + O(1)$。协方差的界与之前相同，所以$\operatorname{Var} X \le S(K) + 2 N^{-4/5} = S(N) + O(1)$。如果$\lvert \omega_P(n) - S(N) \rvert > g \sqrt{S(N)}$，则当$N$很大时有$\lvert X - \mathbb{E} X \rvert > \frac12 g \sqrt{S(N)}$，切比雪夫不等式把概率界为$4 (S(N) + O(1)) / (g^2 S(N)) \to 0$。对于素数$p \equiv 1 \pmod 4$，与梅滕斯定理同类的定理给出$S(x) = \frac12 \ln \ln x + O(1)$。
:::

::: solution exr:smm-subset-vectors
设$Y = \sum_i \varepsilon_i v_i$，其中$\varepsilon_i \in \{0, 1\}$相互独立且等概率。每个坐标$Y_c$的方差为$\sigma_c^2 = \frac14 \sum_i v_{i,c}^2 \le k n^2 / 4$。由切比雪夫不等式和并集界，存在某个$c$使$\lvert Y_c - \mathbb{E} Y_c \rvert > \lambda \sigma_c$的概率至多为$d/\lambda^2$。当$\sigma_c = 0$时这也成立，因为此时$Y_c$为常数。取$\lambda = \sqrt{2d}$，于是该概率至多为$1/2$。闭盒子$\{ y : \lvert y_c - \mathbb{E} Y_c \rvert \le \lambda \sigma_c \text{ for all } c \}$的概率至少为$1/2$。它至多包含$\prod_c (2 \lambda \sigma_c + 1) \le (\sqrt{2dk} \, n + 1)^d$个整数点，而$Y$取每个值的概率为$2^{-k}$或0。所以$1/2 \le 2^{-k} (\sqrt{2dk} \, n + 1)^d$。
:::

::: solution exr:smm-c4-threshold
每个4元集包含3个长度为4的循环，所以$\mu = 3 \binom{n}{4} p^4 \le (np)^4/8$。当$np \to 0$时，它趋于0。

设 $np \to \infty$。则 $\mu \to \infty$。两个不同的4圈 $C$ 和 $C'$ 若共享一条边，则称它们相关。设 $F$ 为它们的公共子图，有 $v_F$ 个顶点和 $e_F \ge 1$ 条边。并集有 $8 - v_F$ 个顶点和 $8 - e_F$ 条边。$F$ 的类型有两种：一条边（$v_F = 2$，$e_F = 1$），以及有一条包含第三个公共顶点的边（$3$，$1$）。其余的是由两条边构成的路径（$3$，$2$），以及当 $C$ 和 $C'$ 具有相同的4个顶点时的两条对边（$4$，$2$）。每种类型的配对数都是 $O(n^{8 - v_F})$，所以它在 $\Delta / \mu^2$ 中所占的部分为 $O(n^{8 - v_F} p^{8 - e_F} / (n^8 p^8)) = O(1 / (n^{v_F} p^{e_F}))$。每种情形下 $e_F \le v_F$，因此 $n^{v_F} p^{e_F} \ge (np)^{e_F} \to \infty$，用到了 $n \ge 1$。所以 $\Delta = o(\mu^2)$，且 $Y > 0$ 以高概率成立。
:::

::: solution exr:smm-clique-p
设 $b = 1/p$。比值为 $f_p(k + 1)/f_p(k) = (n - k) p^k / (k + 1)$，当 $k \ge \frac32 \log_b n$ 时最多为 $n^{-1/2}$。如同 @prop:smm-clique-k0 中的情形，$k_0 = 2 \log_b n - O(\log \log n)$。在引理中，$h(i) = \binom{k}{i} \binom{n - k}{k - i} \binom{n}{k}^{-1} b^{\binom{i}{2}}$。对于 $i \le k/2$，当 $k \le 2 \log_b n + 1$ 时有 $b^{(i - 1)/2} \le n^{1/2}$，且和为 $O(k^4/n)$。对于 $i > k/2$，令 $j = k - i$，底数至多为 $k n \, b^{-(2k - j - 1)/2} \le \sqrt{b} \, k \, n^{-1/8}$，且当 $n$ 很大时和至多为 $1/f_p(k)$。因此 $\mathbb{P}(\omega < k) \le 2/f_p(k) + O(k^4/n)$。于是 @thm:smm-clique-two-point 的证明中的两种情形无需改动即可成立，且 $k_0 / (2 \log_b n) \to 1$。
:::

::: solution exr:smm-longest-run
1. 设 $m = \lceil (1 + \varepsilon) \log_2 n \rceil$。连续出现 $m$ 个正面的一段从至多 $n$ 个位置之一开始，每个起始位置的概率为 $2^{-m} \le n^{-1 - \varepsilon}$。这样的位置数的期望至多为 $n^{-\varepsilon} \to 0$。
2. 对于$1 \le i \le n - k$，设$I_i$为第$i$次抛掷是尾、第$i + 1, \dots, i + k$次抛掷是头的指示变量，且设$Y = \sum_i I_i$。则$\mathbb{P}(I_i = 1) = 2^{-k - 1}$，且$\mu = (n - k) 2^{-k - 1} \ge (n - k) n^{\varepsilon - 1}/2 \to \infty$。若$\lvert i - j \rvert > k$，则$I_i$和$I_j$依赖于互不相交的抛掷结果。若$1 \le j - i \le k$，则第$j$次抛掷必须是头以满足$I_i$，是尾以满足$I_j$，所以$\mathbb{P}(I_i I_j = 1) = 0$。因此$\Delta = 0$，$\operatorname{Var} Y \le \mu$和$\mathbb{P}(Y = 0) \le 1/\mu \to 0$。若$Y > 0$，则$R_n \ge k$。
:::

::: solution exr:smm-normal-order
设$S = \sum_{p \le N} 1/p = \ln \ln N + O(1)$和$L = \ln \ln N$。按质数计数：$\sum_{n \le N} \omega(n) = \sum_{p \le N} \lfloor N/p \rfloor \ge N S - N$，因为至多有$N$个质数不超过$N$，且每层损失少于1。并且
$$ \sum_{n \le N} \omega(n)^2 = \sum_{p \le N} \Bigl\lfloor \frac{N}{p} \Bigr\rfloor + \sum_{p \ne q, \, pq \le N} \Bigl\lfloor \frac{N}{pq} \Bigr\rfloor \le N S + N S^2 . $$
所以
$$ \sum_{n \le N} (\omega(n) - L)^2 \le N S + N S^2 - 2L (NS - N) + N L^2 = N (S - L)^2 + N S + 2 N L = O(N L) . $$
:::

::: solution exr:smm-clique-k0
当 $k$ 接近 $2 \log_2 n$ 时，$\binom{n}{k} = (1 + o(1)) \, n^k / k!$，因为 $k^2/n \to 0$。由斯特林公式 $k! = (1 + o(1)) (k/e)^k \sqrt{2 \pi k}$，
$$ \log_2 f(k) = k \Bigl( \log_2 n - \log_2 k + \log_2 e - \frac{k - 1}{2} \Bigr) - \frac12 \log_2 (2 \pi k) + o(1) . $$
令 $k = d(n) + x$。则 $\log_2 k = 1 + \log_2 \log_2 n + o(1)$ 且 $(k - 1)/2 = \log_2 n - \log_2 \log_2 n + \log_2 (e/2) + x/2$。括号内变为 $-x/2 + o(1)$，所以 $\log_2 f(k) = -k x/2 + o(k)$。当 $x = \varepsilon$ 时它趋于 $-\infty$，当 $x = -\varepsilon$ 时它趋于 $+\infty$。由于在这个范围内 $f$ 随 $k$ 递减，$k_0 = \lfloor d(n) + o(1) \rfloor$。$d(n)$ 在 $n = 100$、200、1000 和 $10^6$ 时的值分别为 $9.71$、$11.30$、$15.18$ 和 $33.11$，而 $k_0$ 分别为 9、11、15 和 33。
:::
