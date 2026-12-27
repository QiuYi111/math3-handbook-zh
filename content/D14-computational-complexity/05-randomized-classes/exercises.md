---
title: 练习
---

::: exercise exr:bppr-freivalds-error {level=1}
在弗雷伊瓦尔茨测试中，把$r$的元素均匀地取自$\{0, 1, \dots, 2^b - 1\}$，代替$\{0, 1\}$。

1. 证明一次测试漏检错误的概率至多为$2^{-b}$。
2. 比较一次测试取$b = 30$和$30$次测试取$b = 1$的情形，取$n = 1000$：每种各需要多少次乘法？
:::

::: exercise exr:bppr-rp-closure {level=1}
设 $A, B \in \mathrm{RP}$。证明 $A \cup B$ 和 $A \cap B$ 属于 $\mathrm{RP}$。
:::

::: exercise exr:bppr-bpp-complement {level=1}
证明$\mathrm{BPP}$和$\mathrm{ZPP}$对补集封闭。为什么同样的证明对$\mathrm{RP}$和$\mathrm{PP}$不成立？
:::

::: exercise exr:bppr-runs {level=1}
机器每运行一次，出错的概率至多为$\frac13$。根据霍夫丁不等式，需要运行多少次，才能使多数结果出错的概率不超过$10^{-9}$？用函数`VoteError`找出满足条件的最小奇数运行次数。
:::

::: exercise exr:bppr-weak-rp {level=2}
一台多项式时间机器从不接受$x \notin A$。它接受每个长度为$n \geq 1$的$x \in A$的概率至少为$\frac1n$，所以它的出错概率可能高达$1 - \frac1n$。

1. 证明 $A \in \mathrm{RP}$。
2. 以$n^{-c}$代替$\frac1n$，对整数$c \geq 1$证明同样的结论。
3. 用$2^{-n}$代替$\frac1n$会出什么问题？
:::

::: exercise exr:bppr-zpp-root {level=2}
设$p$为奇素数。在$1, \dots, p - 1$中，恰好有一半的数不是模$p$的平方；$z$是其中之一，当且仅当$z^{(p - 1)/2} \equiv -1 \pmod p$。存在一个确定性算法（Tonelli 算法），它在多项式时间内由$p$、一个平方数$a$和非平方数$z$，算出$a$模$p$的一个平方根。

1. 设$2^\tau$是满足$2^\tau \geq p$的最小的 2 的幂。从$\{0, \dots, 2^\tau - 1\}$中均匀地选取$z$。证明$z < p$，并且$z$不是模$p$的平方的概率至少为$\frac16$。
2. 设$p$为奇素数，$a$为模$p$的非零平方数。设$r$是它的两个平方根中在$\{1, \dots, p - 1\}$里较小的那个。设$A$是由所有这样的三元组$\langle p, a, i \rangle$组成的集合：其中$r$的二进制位数$i$等于$1$。证明$A \in \mathrm{ZPP}$。
3. 估计一台没有时钟的机器选择的$z$的期望个数。
:::

::: exercise exr:bppr-np-in-bpp {level=2}
证明：若$\mathrm{NP} \subseteq \mathrm{BPP}$，则$\mathrm{NP} = \mathrm{RP}$。（每次找一个变量，求出一个满足赋值。）
:::

::: exercise exr:bppr-pp-complement {level=2}
设$M$是判定$A \in \mathrm{PP}$的机器，在输入$x$上使用$m \geq 2$枚硬币。一台新机器先运行$M$，然后再抛$m$枚硬币。如果这些硬币全为$0$，它就拒绝；否则给出$M$的答案。

1. 证明：若$x \in A$，则新机器接受$x$的概率大于$\frac12$；若$x \notin A$，则接受概率小于$\frac12$。
2. 推出$\mathrm{PP}$对补集封闭。
:::

::: exercise exr:bppr-promise {level=2}
1. 证明命题@prop:bppr-promise-complete。
2. 命题中的集合$Y$是由字符串构成的集合。说明为什么这个证明并没有表明$Y \in \mathrm{BPP}$。
:::

::: exercise exr:bppr-bpp-bpp {level=2}
设$\mathrm{BPP}^{A}$为在预言机$A$（@def:phie-relativized）的帮助下，以$\mathrm{BPP}$的误差在多项式时间内判定的集合类。证明对每个$A \in \mathrm{BPP}$都有$\mathrm{BPP}^A = \mathrm{BPP}$。简言之，$\mathrm{BPP}^{\mathrm{BPP}} = \mathrm{BPP}$。
:::

::: exercise exr:bppr-mixing-same {level=2}
设$G$是$d$-正则图，有$n$个顶点，且$\lambda = \lambda(G)$。

1. 证明：非空集合$S$中的每个顶点，平均至多有$\lambda + (d - \lambda) \frac{|S|}{n}$条边连到$S$中的顶点，自环只计一次。
2. 把这一结果与@ex:bppr-mixing中对满足$x = 0$的五个顶点的计数作比较。
3. 设$G$没有自环，也没有平行边。若$n > d - \lambda$，则完全子图的顶点数满足什么上界？
:::

::: exercise exr:bppr-diameter {level=2}
设$G$是$d$-正则图，有$n \geq 2$个顶点，并设$\sigma = \lambda(G)/d$，且$0 < \sigma < 1$。

1. 证明：若$\sigma^t < \frac1n$，则任意两个顶点之间都有一条恰好$t$步的游走。
2. 可得任意两个顶点之间的距离至多为$\frac{\ln n}{\ln (1/\sigma)} + 1$。
3. 对@sec:bppr-gabber-galil中具有一百万个顶点的图$G_{1000}$，你能得到什么上界？
:::

::: exercise exr:bppr-independent {level=2}
设$S$是$d$-正则图（有$n$个顶点）中的一个顶点集，且满足$e(S, S) = 0$。

1. 证明 $|S| \leq \frac{\lambda}{d + \lambda} \, n$。
2. 对@sec:bppr-gabber-galil中的图$G_5$，这给出什么上界？求出真正的最大值。（$G_5$中哪些顶点没有自环？）
:::

::: exercise exr:bppr-matching {level=3}
设$X$是$m \times m$的变量矩阵。对$k \leq m$，设$e_k$为$X$的$k$个不同特征值的乘积之和，并设$p_i$为$X^i$的迹。

1. 证明$k \, e_k = \sum_{i = 1}^k (-1)^{i - 1} e_{k - i} \, p_i$。（观察$\prod_j (1 + x_j t)$的对数导数。）
2. 找一个规模是$m$的多项式级别的算术电路，不用除法，来计算$m! \det X$。
3. 利用@thm:gmx-tutte-matrix和@thm:bppr-pit证明：具有完美匹配的图的集合属于$\mathrm{RP}$。与@alg:gmx-tutte-test相比，你看到哪些不同之处？
:::

::: exercise exr:bppr-gap-diameter {level=3}
设$G$是一个连通的$d$-正则图，有$n \geq 2$个顶点，设$\Delta$为两个顶点之间的最大距离。

1. 证明：矩阵$A$中除第一个特征值外，其他每个特征值$\mu$都满足$d - \mu \geq \frac{1}{n \Delta}$。
2. 假设每个顶点处都有一个自环。证明$d + \mu \geq 2$，并给出$\lambda(G)$的上界。
3. 小的$\Delta$并不会带来大的间隙。取$m \geq 4$，画两个各有$m$个顶点的完全图，从第一个中删去边$uv$，从第二个中删去边$u'v'$，再加上边$uu'$和$vv'$。证明$\Delta = 3$，但对某个不是第一个的特征值$\mu$，有$d - \mu \leq \frac4m$。
:::

::: exercise exr:bppr-lower-bound {level=4 source=nilli1991}
设$d \geq 3$固定，再设$G$是一个有$n$个顶点的$d$-正则图，允许有自环和平行边。证明
$$ \lambda(G) \geq 2 \sqrt{d - 1} \, \bigl( 1 - \varepsilon_n \bigr) $$
其中数字$\varepsilon_n$只依赖于$n$和$d$，并且当$n \to \infty$时趋于$0$。（数一数长度为$2k$且回到起点的游走，并与$A^{2k}$的迹作比较。）
:::

::: exercise exr:bppr-eigenvalues {level=2 compute=true}
对$n = 2, \dots, 40$中的@sec:bppr-gabber-galil里的图，计算$\lambda(G_n)$。这些值随$n$增大而增加吗？最大的值比$5 \sqrt 2$大多少？
:::

::: exercise exr:bppr-lean {level=2 lean=true}
在 Lean 中证明@thm:bppr-amplification里投票的界限。Mathlib 中有变量和的 Hoeffding 不等式，即`ProbabilityTheory.HasSubgaussianMGF.measure_sum_range_ge_le_of_iIndepFun`；还有一个有界变量的不等式`ProbabilityTheory.hasSubgaussianMGF_of_mem_Icc`。

```lean
import Mathlib.Probability.Moments.SubGaussian

open MeasureTheory ProbabilityTheory

theorem vote_error {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hind : iIndepFun X μ) (hm : ∀ i, Measurable (X i))
    (h01 : ∀ i ω, X i ω ∈ Set.Icc (0 : ℝ) 1) (p : ℝ) (hp : p ≤ 1 / 2)
    (hX : ∀ i, μ[X i] ≤ p) (k : ℕ) :
    μ.real {ω | (k : ℝ) / 2 ≤ ∑ i ∈ Finset.range k, X i ω} ≤
      Real.exp (-2 * k * (1 / 2 - p) ^ 2) := by
  sorry
```
:::
