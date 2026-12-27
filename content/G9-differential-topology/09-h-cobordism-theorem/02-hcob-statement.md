---
title: 该陈述
---

::: definition def:hcob-h-cobordism (h-配边) {lean="none: Mathlib has no cobordism relation"}
设$W$是一个从$V$到$V'$的配边：一个紧致流形，且$\partial W = V \sqcup V'$。如果包含映射$V \to W$和$V' \to W$都是同伦等价，那么它就是一个 **h-配边**。如果存在这样一个配边，就称$V$和$V'$是 *h-配边的*。
:::

字母 h 表示同伦。和前面一样，$n$是$W$的维数，因此$V$和$V'$的维数为$n - 1$。圆柱是一个 h-配边。如果$V = \emptyset$，那么 h-配边$W$是空的，$V'$也是空的。我们不讨论这种情况。按照定义，*单连通*空间是非空且道路连通的。

对于 h-配边，$H_*(W, V) = 0$和$H_*(W, V') = 0$，这由配对（@prop:exc-pair-sequence）的正合序列得到。这是我们可以计算的条件。当基本群平凡时，它等价于定义。

::: proposition prop:hcob-homology-form (同调已足够) {lean="none: Mathlib has no relative homology of a pair of manifolds"}
设$W$为一个紧致流形，带有$\partial W = V \sqcup V'$，且$W$、$V$和$V'$均为单连通的。则下列条件等价。

1. $W$是一个 h-配边。
2. $H_*(W, V) = 0$.
3. $H_*(W, V') = 0$.
:::

上面已经说明，1 推出 2 和 3。2 和 3 等价是@exr:hcob-other-side。从 2 和 3 回到 1 用到怀特海德的一个定理，我们不证明它。在单连通空间之间、且这两个空间同伦等价于CW复形的映射，如果它在所有同调群上诱导出同构，那么它就是同伦等价 [@hatcher2002, 第4.2节; @whitehead1949]。我们只在“h-配边”这个词上用到它。下一个定理的假设是关于同调的，它的证明不需要怀特海德定理。

::: theorem thm:hcob-h-cobordism (斯梅尔) {lean="none: Mathlib has no handle decompositions"}
设$W$是一个$n \geq 6$维的紧致流形，且$\partial W = V \sqcup V'$。设$W$、$V$和$V'$都是单连通的，且设$H_*(W, V; \mathbb{Z}) = 0$。那么存在一个微分同胚
$$ W \to V \times [0, 1] $$ {#eq:hcob-cylinder}
将每个$x \in V$映射到$(x, 0)$。特别地，$V'$与$V$微分同胚。
:::

这就是斯梅尔的 **h-配边定理** [@smale1962]。证明占接下来的四节，在@sec:hcob-matrix结束。下表说明每个假设用在哪里。读完证明后再回来看它。

| 假设 | 用在哪里 | 作用 |
| --- | --- | --- |
| $W$是紧致的 | @cor:hndl-existence | 有限个柄 |
| $W$、$V$和$V'$连通 | @prop:hndl-one-zero-handle | 没有指标为$0$和$n$的柄 |
| $\pi_1(W) = 1$ | @prop:hcob-index-0-1 | 1-柄交换为3-柄 |
| $\pi_1(V) = 1$ | @lem:hcob-levels | belt 球的补集是单连通的，因此存在惠特尼圆盘 |
| $\pi_1(V') = 1$ | 同上，从上方看 | 最后两个指标 |
| $H_*(W, V) = 0$ | @thm:hcob-basis | 矩阵变为单位矩阵 |
| $n \geq 6$ | @thm:hcob-second-cancellation | 一个维数至少为$5$的水平，并为指标$2$和$3$留出空间 |

如果缺少一个假设会怎样？对$H_*(W, V) \neq 0$，结论不成立，因为圆柱的相对同调是$0$。关于基本群的反例在@sec:hcob-spheres和@sec:hcob-limits。在$5$维时，该定理对光滑流形不成立。

::: pitfall pit:hcob-only-ends (两端相等并不足够)
$V$和$V'$微分同胚并不够。取$S^5 \times [0, 1]$，再与$S^3 \times S^3$作连通和。它是一个从$S^5$到$S^5$的配边，单连通，两端也单连通。但$H_3(W, V) = \mathbb{Z}^2$，并且$W$不是圆柱。
:::

::: check chk:hcob-statement
1. 设$V$是单连通的且$W = V \times [0, 1]$。检验@thm:hcob-h-cobordism中的每一个假设。
2. $D^n$内部去掉一个开球后，是 h-配边吗？从什么到什么？
3. 如果配边的两端$V$和$V'$各有两个连通分支，需要用到表中的哪一行？
:::
