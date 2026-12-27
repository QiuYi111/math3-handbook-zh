---
title: 练习
---

::: exercise exr:fmm-triangles-k6 {level=1}
用公平硬币将$K_6$的所有 15 条边染成红色或蓝色。求单色三角形的期望个数。这个期望是否证明了$K_6$的每一种染色都包含一个单色三角形？
:::

::: exercise exr:fmm-three-players {level=1}
在一个$n$名选手的随机锦标赛中，求某个固定的 3 人组没有共同胜者的概率。对于$n = 19$，求没有共同胜者的 3 人组的平均个数。锦标赛$Q_{19}$具有性质$S_3$。这说明并界有什么不足之处？
:::

::: exercise exr:fmm-count-ksets {level=1}
证明：一个含$n$个元素的集合有$\binom{n}{k}$个含$k$个元素的子集，并且有$\binom{n}{k} \le n^k/k! \le (en/k)^k$。对$n = 21$和$k = 2$分别计算这两个界。
:::

::: exercise exr:fmm-ramsey-ten {level=1}
计算@prop:fmm-ramsey-sharper在$k = 10$时的界，并将它与@thm:erdos-lower-bound的界$2^{k/2}$进行比较。
:::

::: exercise exr:fmm-size-sk {level=2}
设$T$是一个有$n$名选手且具有性质$S_k$的锦标赛，其中$k \ge 2$。选一名至多被$(n-1)/2$名选手击败的选手$v$，令$W$为击败$v$的所有选手组成的集合。证明$W$上的锦标赛具有性质$S_{k-1}$。由此推出：具有性质$S_k$的锦标赛至少有$2^{k+1} - 1$名选手。
:::

::: exercise exr:fmm-r-colors {level=2}
设$r \ge 2$。证明：每个边数少于$r^{k-1}$的$k$一致超图，都能把其顶点染成$r$种颜色，使其中没有单色边。这推广了@thm:fmm-property-b-lower。
:::

::: exercise exr:fmm-m-k-strict {level=2}
证明：对$k \ge 2$，有$m(k) \ge 2^{k-1} + 1$。*提示：* 若$|E| = 2^{k-1}$，则单色边的平均个数为 1；考虑把所有点都染成红色的染色。
:::

::: exercise exr:fmm-cyclic-triangles {level=2}
锦标赛中的循环三角形是指 3 名选手组成的三元组，其中每名选手都击败另一人中的某一人。用@prop:fmm-szele中的方法证明：存在一个含$n$名选手的锦标赛，它至少有$\binom{n}{3}/4$个循环三角形。
:::

::: exercise exr:fmm-bipartite-half {level=2}
证明：每个有$m$条边的图都有一个至少含$m/2$条边的二部子图。把你的证明与@prop:large-cut比较。
:::

::: exercise exr:fmm-sum-free-real {level=2}
用随机实数给出@thm:fmm-sum-free的一个版本的第二种证明。在$[0, 1)$中均匀选取$\alpha$，保留这样的$b \in B$：$\alpha b$的小数部分落在开区间$(1/3, 2/3)$内。证明存在某个$\alpha$，使得这样的元素组成的集合是至少含$n/3$个元素的无和集。
:::

::: exercise exr:fmm-property-b-best-v {level=3}
重做@thm:fmm-property-b-upper的证明，考虑任意个数$v \ge 2k$的点，无论奇数还是偶数。证明$m(k) \le \lfloor v \ln 2/p_v \rfloor + 1$，其中$p_v$是$\big(\binom{a}{k} + \binom{v-a}{k}\big)/\binom{v}{k}$在$0 \le a \le v$上的最小值。对于$k = 3$，找出能给出最佳上界的$v \le 12$。
:::

::: exercise exr:fmm-critical-graphs {level=3}
图的顶点覆盖是指能与每条边相交的顶点集合。设$G$是一个最小顶点覆盖只有$b + 1$个顶点的图，且删去任意一条边后，剩余图的最小顶点覆盖都有$b$个顶点。用@thm:fmm-set-pairs证明$G$至多有$\binom{b+2}{2}$条边，并找出一个恰好达到该上界的图。
:::

::: exercise exr:fmm-multipartite {level=3}
设$r \ge 2$，并设$K_{r \times n}$是每部分各有$n$个顶点的完全$r$部图。证明：当$r n (1 - 1/r)^k < 1$时，$K_{r \times n}$是$k$可选的。这对$r = 2$给出什么？
:::

::: exercise exr:fmm-transitive {level=3}
证明：对于每一个 $n \ge 2$，存在一个包含 $n$ 名选手的竞赛图，其中不存在长度超过 $2 \log_2 n + 1$ 的传递子竞赛图。与事实对比：每个包含 $n$ 名选手的竞赛图中，必存在一个长度为 $\lfloor \log_2 n \rfloor + 1$ 的传递子竞赛图。
:::

::: exercise exr:fmm-tournament-constant {level=4}
sharpen 第二部分的@thm:fmm-erdos-tournament。证明对每一个$\varepsilon > 0$，存在$k_0$，使得对$k \ge k_0$中的每一个$n \ge (1 + \varepsilon) (\ln 2) k^2 2^k$，都满足@eq:fmm-tournament-bound。（来源：@erdos1963）
:::

::: exercise exr:fmm-local-coloring {level=4}
设$H$是一个$k$-正则超图，其中每条边至多与$d$条其他边相交，且满足$e (d + 1) 2^{1-k} \le 1$。证明$H$具有性质B，尽管$H$可能拥有远多于$2^{k-1}$条边。（来源：@erdoslovasz1975）
:::

::: exercise exr:fmm-compute-s2 {level=2 compute=true}
用@alg:fmm-tournament-search检验：6 名选手的$2^{15}$个锦标赛中，没有一个具有性质$S_2$。然后用@alg:fmm-property-sk检验：二次剩余锦标赛$Q_7$具有性质$S_2$而不具有性质$S_3$，并且任意两名选手恰有一个共同胜者。
:::

::: exercise exr:fmm-lean-union {level=2 lean=true}
在 Mathlib 中，`MeasureTheory.measure_biUnion_finset_le`指出有限并集的测度不超过各部分测度之和。用它证明本章所用的并界的另一种形式：若事件$A_i$（$i \in s$）的测度都不超过$q$，则它们的并集的测度不超过$|s| \, q$。

```lean
open MeasureTheory

example {Ω ι : Type*} [MeasurableSpace Ω] (μ : Measure Ω) (s : Finset ι) (A : ι → Set Ω)
    (q : ENNReal) (h : ∀ i ∈ s, μ (A i) ≤ q) :
    μ (⋃ i ∈ s, A i) ≤ s.card * q := by
  sorry
```
:::
