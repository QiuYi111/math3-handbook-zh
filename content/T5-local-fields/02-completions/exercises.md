---
title: 练习
---

::: exercise exr:lcmp-digits {level=1}
求$\frac17$及$\mathbb{Q}_5$中$-1$的前六位数字，使用数字 0, 1, 2, 3, 4。
:::

::: exercise exr:lcmp-series-coefficients {level=1}
求$\frac{1}{1 + t + t^3}$在$\mathbb{F}_2[[t]]$中的前六个系数。所有系数构成的序列的周期是什么？
:::

::: exercise exr:lcmp-residue-field {level=1}
设$K$是$\mathbb{F}_2(t)$在$P = t^2 + t + 1$处的完备化。描述$K$的剩余域，给出一组代表元，并求出$t^3$的各位数字。$\lvert P \rvert_K$是什么？
:::

::: exercise exr:lcmp-which-converge {level=1}
哪些级数在$\mathbb{Q}_3$中收敛？
$$ \text{(a)} \;\; \sum_{n \geq 1} \frac{3^n}{n^2} \qquad \text{(b)} \;\; \sum_{n \geq 0} \bigl( 2^{3^n} + 1 \bigr) \qquad \text{(c)} \;\; \sum_{n \geq 1} \frac{1}{n(n + 1)} $$
:::

::: exercise exr:lcmp-exponential {level=2}
证明级数 $\sum_{n \geq 0} \frac{p^n}{n!}$在 $\mathbb{Q}_p$对每个奇素数 $p$收敛，在 $p = 2$处发散。
:::

::: exercise exr:lcmp-product {level=2}
设$K$完备且带有非阿基米德赋值，设$a_n \in K$满足$1 + a_n \neq 0$对所有$n \geq 0$成立。证明乘积$P_n = (1 + a_0)(1 + a_1) \cdots (1 + a_n)$收敛于非零极限当且仅当$a_n \to 0$。
:::

::: exercise exr:lcmp-density {level=2}
设 $x \in \mathbb{R}$, $y \in \mathbb{Q}_2$, $\varepsilon > 0$ 和 $N \geq 1$。求一个有理数 $r$，使其在 $\lvert r - x \rvert < \varepsilon$ 内且位于 $\mathbb{R}$ 与 $\lvert r - y \rvert_2 \leq 2^{-N}$ 之间。因此 $\mathbb{Q}$，由 $r \mapsto (r, r)$ 所嵌入，稠密于 $\mathbb{R} \times \mathbb{Q}_2$。提示：将 $r$ 用数字 $\frac{2^Nj}{3^M}$ 替换。然后给出适用于 $x = 1$, $y = 0$, $\varepsilon = \frac{1}{10}$ 和 $N = 3$ 的这样的 $r$。
:::

::: exercise exr:lcmp-compact-subgroup {level=2}
设$K$是一个带有非阿基米德绝对值的域，$H$是$K^\times$的一个紧子群。证明$H \subseteq U_K$。因此，对局部域$U_K$是$K^\times$中最大的紧子群。
:::

::: exercise exr:lcmp-index {level=2}
设$K$有一个离散赋值，其单位元为$\pi$，其剩余域有$q$个元素。证明$\mathcal{O}_K/\pi^n\mathcal{O}_K$有$q^n$个元素。由此可知，对于局部域$K$，$\lvert x \rvert_K^{-1}$是$x\mathcal{O}_K$在$\mathcal{O}_K$中的指数，对所有$x \in \mathcal{O}_K$满足$x \neq 0$。
:::

::: exercise exr:lcmp-not-isomorphic {level=2}
设$p$和$l$是不同的质数。

1. 设$p$为奇数。证明在$\mathbb{Q}_p$中的每一个单位根的阶整除$p - 1$。
2. 证明域$\mathbb{Q}_p$和$\mathbb{Q}_l$不相等。若两个素数均为奇数，使用@prop:padl-roots-of-unity；若其中一个为2，则使用@prop:padl-squares。
:::

::: exercise exr:lcmp-infinite-algebraic {level=3}
设$K$为局部域，$L$为包含$K$的域，其绝对值扩展了$K$的绝对值。假设$L$是局部紧致的。证明$L$是$K$的有限扩张。因此，$K$没有无穷的代数扩张是局部紧致的。
:::

::: exercise exr:lcmp-transcendental {level=3}
设$k$为一个域。证明级数$x = \sum_{i \geq 1} t^{i!}$在$k((t))$中不是$k(t)$上的代数元。对$k$有限或可数的情况，通过计数可知$k((t))$中有不可数多个元素不是$k(t)$上的代数元。
:::

::: exercise exr:lcmp-no-subsequence {level=3}
设$K$是一个带有非平凡非阿基米德绝对值的域。直接证明在以下两种情况下，$\mathcal{O}_K$在每种情形下均不紧致。

1. 余域是无限的。在$\mathcal{O}_K$中找出一个没有收敛子列的序列，以及一个不有界的连续函数$\mathcal{O}_K \to \mathbb{R}$。
2. 这个估值不是离散的。找出一个位于$\mathfrak{m}_K$中的序列，它没有收敛的子列；并找出一个连续函数$\mathcal{O}_K \to \mathbb{R}$，该函数有界但没有最大值。
:::

::: exercise exr:lcmp-finite-index {level=3}
1. 设$K$为特征为0的局部域。证明$K$的加法群除了$K$外，没有有限指数的子群。
2. 证明加法群$\mathbb{F}_q((t))$有无穷多个指数为$q$的开子群。
:::

::: exercise exr:lcmp-closed-subgroups {level=3}
证明$\mathbb{Z}_p$的加法群中的每个闭子群都是$\mathbb{Z}_p$的理想，并列出所有这些闭子群。找出$\mathbb{F}_p[[t]]$的一个不是理想的闭子群。
:::

::: exercise exr:lcmp-rational-exponents {level=4 source=hahn1907}
设$k$为一个域。我们考虑形式和$x = \sum_{r \in \mathbb{Q}} a_rt^r$，其中$a_r \in k$。$x$的*支撑集*是所有满足$r$的$a_r \neq 0$组成的集合。对于$x \neq 0$，若存在最小元素，则令$v(x)$为支撑集中的最小元素，否则令$\lvert x \rvert = c^{-v(x)}$满足$c > 1$。

1. 设$K$为所有支撑集在每一界限以下仅有有限个元素的和的集合。证明$K$是一个域，它是完备的，其值群在正实数中是稠密的，且其残差域是$k$。
2. 找出一个属于$K$但不属于任何域$k((t^{1/n}))$的元素。
3. 一个有理数集合如果每个非空子集都有最小元素，则称该集合是良序的。Hahn研究了良序集合上的求和 [@hahn1907]。证明两个具有良序支撑集的求和的乘积是有定义的，并且其支撑集也是良序的。
4. 设 $k$ 具有特征 $p > 0$，且 $y = \sum_{n \geq 1} t^{-1/p^n}$。证明 $y^p - y = \frac1t$，且 $y \notin K$。
:::

::: exercise exr:lcmp-thousand-digits {level=2 compute=true}
设$x \in \mathbb{Z}_7$在第$0, 1, 4, 9, 16, \ldots$位（平方数位）上是数字1，在其他所有位上是数字0。设$y \in \mathbb{F}_7[[t]]$具有相同的数字。用@alg:lcmp-inverse计算$\frac1x$和$\frac1y$的前1,000位数字，并用乘法检验。给出前10位数字和后5位数字。其中有多少位数字是0？
:::

::: exercise exr:lcmp-lean {level=2 lean=true}
证明 Lean 中@prop:lcmp-series的第一部分：在具有非阿基米德绝对值的完备域中，若各项趋于 0，则部分和收敛。在 Mathlib 中，绝对值的假设为`IsUltrametricDist`。

```lean
import Mathlib

open Filter Topology

example {K : Type*} [NormedField K] [IsUltrametricDist K] [CompleteSpace K]
    (a : ℕ → K) (h : Tendsto a atTop (𝓝 0)) :
    ∃ s, Tendsto (fun n => ∑ i ∈ Finset.range n, a i) atTop (𝓝 s) := by
  sorry
```
:::

::: lean exr:lcmp-lean
:::

## 谈谈它

1. 在$\mathbb{Q}_p$中，若一个级数的项趋于0，则该级数收敛。哪些关于实数级数课程的事实变得更容易理解，哪些变得不再成立？
2. 环$\mathbb{Z}_2$和$\mathbb{F}_2[[t]]$是同一个度量空间。哪些关于环的问题只靠度量就能回答？哪些问题需要用进位？
3. 一个局部域有无穷多个统一化元，且它们彼此并无优劣。这与选择长度单位或向量空间的一组基相比如何？本章哪些公式依赖于这种选择？
4. 局部域的定义要求残差域是有限的。如果我们允许$\mathbb{C}((t))$，我们会失去什么？
5. *教学*。用铅笔，不使用极限公式，向朋友解释为什么和 $1 + 2 + 4 + 8 + \cdots$ 等于 $-1$ 在 $\mathbb{Q}_2$ 中。使用圆盘的图示，让朋友自己找出和 $1 + 3 + 9 + \cdots$ 在 $\mathbb{Q}_3$ 中的值。

一个小项目：取$\mathbb{Q}$在$\sqrt{-1}$、$\sqrt2$、$\sqrt{-2}$、$\sqrt3$、$\sqrt{-3}$、$\sqrt5$和$\sqrt7$上的二次扩张。对每个素数$p \leq 13$，求出该域在$p$上方各点处的完备化。列一张表，显示对于哪些$p$有两个点，并找出$p$的剩余类中的规律。
