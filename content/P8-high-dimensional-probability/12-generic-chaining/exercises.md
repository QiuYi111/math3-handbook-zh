---
title: 练习
---

::: exercise exr:gnc-two-points {level=1}
设$T = \{s, t\}$，$d(s, t) = a$。求$\gamma_2(T, d)$。把它与以$d$为典范度量的中心化高斯过程的$\mathbb{E} \max(X_s, X_t)$作比较。
:::

::: exercise exr:gnc-sizes {level=1}
1. 对$n \le 4$，计算$2^{2^n}$、$\sqrt{\log 2^{2^n}}$和$2^{n/2}$。
2. 另一个递增集合序列满足$\lvert V_n \rvert \le 2^n$，且和为$d(t, V_0) + \sum_{n \ge 1} \sqrt n \, d(t, V_n)$。取$2^k$个点，使所有两两距离都等于$1$。这个和的最小上确界是多大数量级？与$\gamma_2(T, d)$比较。
:::

::: exercise exr:gnc-lipschitz {level=1}
设$f : T \to T'$对所有$s, t \in T$都满足$d'(f(s), f(t)) \le L \, d(s, t)$。证明$\gamma_2(f(T), d') \le L \, \gamma_2(T, d)$。由此对集合$T \subset \mathbb{R}^n$到子空间的投影可推出什么？
:::

::: exercise exr:gnc-cardinality {level=1}
设$T$有$N \ge 2$个点。证明$\gamma_2(T, d) \le 4.2 \, \Delta(T) \sqrt{\log N}$。
:::

::: exercise exr:gnc-dudley {level=2}
证明@prop:gnc-dudley。设$I < \infty$为熵积分，设$\varepsilon_n$为所有满足$N(T, d, \varepsilon) \le 2^{2^n}$的$\varepsilon > 0$的下确界。

1. 用常数倍的$I$来界定$\Delta(T)$和$\sum_{n \ge 0} 2^{n/2} \varepsilon_n$。
2. 用半径略大于$\varepsilon_0, \varepsilon_1, \ldots$的网构造一个容许序列。
:::

::: exercise exr:gnc-partitions {level=2}
证明@prop:gnc-partitions中的右不等式。取容许序列$(T_n)$，满足$S = \sup_t \sum_n 2^{n/2} d(t, T_n) < \infty$。

1. 按$T_n$中最近的点，以及$d(t, T_n)$的大小按因子$2$分档，把$T$划分成单元。所有小于$2^{-n} \Delta(T)$的距离都归入同一类。证明$t$所在的单元直径至多为$4 d(t, T_n) + 2 \cdot 2^{-n} \Delta(T)$。
2. 用这些单元构造容许的划分序列，并求出$C$。
:::

::: exercise exr:gnc-equal {level=2}
设$T$有$N \ge 2$个点，且对所有$s \ne t$都有$d(s, t) = a$。证明$\gamma_2(T, d) = a \sum_n 2^{n/2}$，其中求和遍历$n = 0$和所有满足$2^{2^n} < N$的$n \ge 1$。由此推出$0.7 \, a \sqrt{\log N} \le \gamma_2(T, d) \le 4.2 \, a \sqrt{\log N}$。
:::

::: exercise exr:gnc-union {level=2}
设$d$是$T \cup S$上的距离，且$T \cap S \ne \emptyset$。证明$\gamma_2(T \cup S, d) \le (2 + \sqrt2) \max( \gamma_2(T, d), \gamma_2(S, d) )$。为什么共同的点是必要的？
:::

::: exercise exr:gnc-tail {level=2}
证明 @cor:gnc-tail。对于 $u \ge 0$，设 $m \ge 0$为满足 $2^m \ge u^2$的最小整数。

1. 把第$n \le m$层的连线换成从$t_0$到$T_m$中每个点的一条连线，并证明@eq:gnc-tail。
2. 对尾部积分，得到$\mathbb{E} Y^2$的界。
:::

::: exercise exr:gnc-chevet {level=2}
证明@cor:gnc-chevet。设$X_{x,y} = \langle Ax, y \rangle$定义在$T \times S$上。

1. 证明 $\lVert X_{x,y} - X_{x',y'} \rVert_{\psi_2} \le C K \big( r(S) \lvert x - x' \rvert + r(T) \lvert y - y' \rvert \big)$。
2. 与推论之后的高斯过程比较。
:::

::: exercise exr:gnc-subset {level=2}
一个可容许的$T$序列可以有位于子集$S$外的点。

1. 设$S \subseteq T$有限且非空。证明$\gamma_2(S, d) \le 2 \gamma_2(T, d)$。
2. 用一条直线上的三个点说明因子$2$是最好的一个。
:::

::: exercise exr:gnc-hull {level=3}
用至多差一个因子$2$的最优容许序列证明@prop:gnc-hull。

1. 证明链$t$的各条连线用某个数$\theta \le CM$满足$\sum_{n \ge 1} 2^{n/2} d(\pi_n(t), \pi_{n-1}(t)) \le \theta$。
2. 把第$n$层的各段按$L^2$范数$\theta \, 2^{-n/2}$缩放，放进同一个序列，并证明@eq:gnc-hull。
3. 将$X_t$表示为凸组合的极限。
:::

::: exercise exr:gnc-measure {level=3}
证明 @prop:gnc-measure。

1. 对右不等式，把集合$T_n$上的均匀测度按权重$2^{-n-1}$混合。
2. 对左不等式，设$r_n(t)$为所有满足$\mu(B(t, \varepsilon)) \ge 2^{-2^n}$的$\varepsilon > 0$的下确界。用@eq:gnc-measure中的上确界界定$\sum_n 2^{n/2} r_n(t)$。
3. 取关于点$t$的极大集合，满足$r_n(t) \le 2^{-j} \Delta(T)$，且相互距离至少为$4 \cdot 2^{-j} \Delta(T)$，并完成证明。
:::

::: exercise exr:gnc-ellipsoid {level=3}
证明@prop:gnc-ellipsoid中的右不等式，不使用高斯变量。把坐标分块：令$2^k \le i < 2^{k+1}$，设$x^{(k)}$为$x$在块$k$中的部分。

1. 设$\alpha_k = a_{2^k}$。估计$\sum_k 2^k \alpha_k^2$和$\lvert x^{(k)} \rvert$，对$x \in \mathcal{E}$成立。
2. 对每个$l$，用块$k < l$中的网构造集合$V_l$。网的半径可以依赖于$\lvert x^{(k)} \rvert$的大小。
3. 估计$\sum_l 2^{l/2} d(x, V_l)$，并用@exr:gnc-subset完成证明。
:::

::: exercise exr:gnc-escape {level=3}
设$A$为如@lem:gnc-increments中的矩阵，设$T \subseteq S^{n-1}$是闭的且非空的。

1. 用通用常数$c, C > 0$证明：若$m \ge C K^4 (w(T) + 1)^2$，则$\mathbb{P}(\ker A \cap T \ne \emptyset) \le 2 \exp(-cm/K^4)$。
2. 将此与高斯矩阵的@thm:gcp-escape作比较。
3. 设$A$具有独立的随机符号，且$n \ge 2$。求一个含两个点的集合$T$，使第1部分中的概率为$2^{1-m}$。
:::

::: exercise exr:gnc-bernoulli {level=4 source=bednorzlatala2014}
设$T \subseteq \ell^2$非空。

1. 证明@eq:gnc-bernoulli-easy，并证明若$T \subseteq T_1 + T_2$，则$b(T) \le \sup_{t \in T_1} \sum_i \lvert t_i \rvert + \sqrt{\pi/2} \, w(T_2)$。
2. 假设对所有由有限序列组成的有限集，@thm:gnc-bernoulli以常数$C$成立。证明对可数集$T = \{t^1, t^2, \ldots\}$（$b(T) < \infty$）以同一个常数$C$成立。在坐标$k$之后截断$t^1, \ldots, t^k$，并求这些分解的极限。
3. 将结果推广到所有 $T$。
:::

::: exercise exr:gnc-computing {level=2 compute=true}
绘制$50$组$10$到$200$个标准高斯点，在$\mathbb{R}^n$中以$1 \le n \le 30$为参数，每个点乘以$10^{-2U}$，且乘数服从均匀分布$U \in [0, 1]$。由@alg:gnc-partition和从$2{,}000$个样本得到的$w(T)$的估计值计算$Q$。$Q/w(T)$的极值是多少？哪些值无法通过@eq:gnc-computing实现？
:::

::: exercise exr:gnc-lean-sums {level=2 lean=true}
用 Lean 证明本章的两个计数事实。

```lean
open Finset

example (m : ℕ) :
    ∑ n ∈ range (m + 1), (√2 : ℝ) ^ n ≤ 4 * √2 ^ m := by
  sorry

example {α : Type*} (T : Finset α) (n : ℕ) (h : #T ≤ 2 ^ 2 ^ n) :
    #(T ×ˢ T) ≤ 2 ^ 2 ^ (n + 1) := by
  sorry
```
:::

## 讨论

- **教一位同学。** 用@fig:gnc-two-sums说明列最大值之和可能远大于最大的行和。
- **讨论。** 主定理的常数较大。这样的定理对哪些问题是有用的？
- **项目。** 修改 @alg:gnc-partition，使其一部分依照 @lem:gnc-cut 的规则进行切割，并从样本中估算 $F(H)$。比较结果。
