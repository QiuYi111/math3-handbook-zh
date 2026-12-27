---
title: 练习
---

::: exercise exr:pspace-two-tosses {level=1}
在1.1节的三个模型中，分别求前两次抛掷结果$(d_1, d_2)$的分布。在二进制数字模型中，把四个事件$\{ d_1 = a, d_2 = b \}$各写成一个$[0, 1)$的区间。然后求$d_1 + d_2$的分布。
:::

::: exercise exr:pspace-sigma-heads {level=1}
抛一枚硬币两次，结果为$\Omega = \{ HH, HT, TH, TT \}$，设$X$为出现正面的次数。列出$\sigma(X)$的样本点及其对应事件。事件“第一次是正面”是否属于$\sigma(X)$？$\mathbf{1}\{X = 1\}$是否是$X$的函数？
:::

::: exercise exr:pspace-mixture-cdf {level=1}
设$F_1, F_2, F_3$为分布函数，设$p_1, p_2, p_3 \ge 0$满足$p_1 + p_2 + p_3 = 1$。

1. 证明$F = p_1 F_1 + p_2 F_2 + p_3 F_3$是分布函数。若$X_i$的分布为$F_i$，证明对任意有界博雷尔函数$g$或任意$g \ge 0$，有$\mathbb{E}[g(X)] = \sum_i p_i \mathbb{E}[g(X_i)]$；其中$X$的分布为$F$。
2. 对于1.5节的混合分布，求$F(1.5)$、$F(2.5)$、期望和方差。
:::

::: exercise exr:pspace-function-measurable {level=2}
设$X$为一个随机变量，$g \colon \mathbb{R} \to \mathbb{R}$为一个博雷尔函数。

1. 证明 $\sigma(g(X)) \subseteq \sigma(X)$。
2. 证明：若$g$是一一映射，且$g^{-1}$在$g$的值域上是博雷尔的，则等号成立。
3. 给出一个不是一一映射的博雷尔函数$g$和一个随机变量$X$，使得$\sigma(g(X)) = \sigma(X)$。
:::

::: exercise exr:pspace-intervals {level=2}
设$\mu$和$\nu$是$\mathbb{R}$的博雷尔集上的概率，且对所有$a < b$满足$\mu((a, b]) = \nu((a, b])$。证明$\mu = \nu$。如果它们只在$(a, b]$上一致，且$a$和$b$取有理数，这足够吗？如果它们对所有实数$a$都在$(a, a + 1]$上一致，这足够吗？
:::

::: exercise exr:pspace-exp-quantile {level=2}
设$F(x) = 1 - e^{-\lambda x}$定义在$x \ge 0$上，其中$\lambda > 0$。

1. 求$F^{-1}$，并证明：当$U$服从$(0, 1)$上的均匀分布时，$-\lambda^{-1} \log U$的分布为$F$。
2. 证明$\lceil -\lambda^{-1} \log U \rceil$服从几何分布，并求出它的参数。
3. 一个程序要用生成器产生的$U$来计算$-\log(1 - U)$，但生成器可能返回$0$，却永远不会返回$1$。这两个公式中，哪个是安全的？
:::

::: exercise exr:pspace-cantor-no-density {level=2}
设$C$服从康托尔分布，其分布函数为$G$。

1. 对每个$\varepsilon > 0$，求一个由有限个区间组成的并集，它的总长度小于$\varepsilon$，且在康托尔分布下的概率为$1$。由@def:pspace-singular-law说明该分布不是绝对连续的。
2. 证明$G(3^{-k}) = 2^{-k}$。由此可知，不存在常数$L$，使得$|G(x) - G(y)| \le L |x - y|$对所有$x, y$成立，所以该分布没有有界密度。
3. 证明：对每个$x$，由$G$的连续性可得$\mathbb{P}(C = x) = 0$。
:::

::: exercise exr:pspace-limits-measurable {level=2}
设$X_1, X_2, \ldots$为随机变量。

1. 证明$\sup_n X_n$和$\limsup_n X_n$是取值于$[-\infty, \infty]$的随机变量。
2. 设$T(\omega)$为具有$X_n(\omega) > 0$的最小$n$，若不存在则为$T(\omega) = \infty$。证明$T$是取值于$\{1, 2, \ldots, \infty\}$的随机变量。
3. 证明$X_T$——在$\{ T = \infty \}$上取值为$0$——是一个随机变量。
:::

::: exercise exr:pspace-cantor-self-similar {level=2}
设$C$服从康托尔定律。

1. 证明$C$服从分布$\tfrac12 \mu_0 + \tfrac12 \mu_1$，其中$\mu_0$是$C/3$服从的分布，$\mu_1$是$(2 + C)/3$服从的分布。
2. 利用第1部分求出$\mathbb{E}[C]$和$\mathbb{E}[C^2]$，不借助级数，并验证$\operatorname{Var}(C) = 1/8$。
3. 用同样的方法求$\mathbb{E}[C^3]$。
:::

::: exercise exr:pspace-completion {level=2}
设$(\Omega, \mathcal{F}, \mathbb{P})$是完备的概率空间。设$X$是随机变量，$Y \colon \Omega \to \mathbb{R}$是映射，且在某个零概率事件之外满足$Y = X$。证明$Y$是随机变量。再设$\Omega = \{1, 2, 3\}$，$\mathcal{F} = \{ \emptyset, \{1\}, \{2, 3\}, \Omega \}$，$\mathbb{P}(\{1\}) = 1$。找出一个映射$Y$，它在某个零概率事件之外等于$X = 0$，但不是随机变量。
:::

::: exercise exr:pspace-doob-dynkin-vector {level=3}
证明@thm:pspace-doob-dynkin对取值于$\mathbb{R}^n$的$Y$成立：若$Y$的每个坐标都是$\sigma(X)$-可测的，则$Y = g(X)$，且$g \colon E \to \mathbb{R}^n$可测。再设$X$和$Y$是随机变量，满足$\sigma(Y) = \sigma(X)$。证明$Y = g(X)$和$X = h(Y)$，其中$g$和$h$是Borel函数。那么，$g$是否必须在整个$\mathbb{R}$上是一一对应的？
:::

::: exercise exr:pspace-decomposition-unique {level=3}
证明@thm:pspace-lebesgue-decomposition-law的唯一性部分。假设$\mu_d + \mu_{ac} + \mu_{sc} = \mu_d' + \mu_{ac}' + \mu_{sc}'$，其中两边的三部分各属于三种类型。

1. 通过考察两边的原子，证明$\mu_d = \mu_d'$。
2. 设$N$和$N'$分别是$\mu_{sc}$和$\mu_{sc}'$所在的零测集。在$N \cup N'$及其补集的Borel子集上比较两边。证明$\mu_{sc} = \mu_{sc}'$和$\mu_{ac} = \mu_{ac}'$。
:::

::: exercise exr:pspace-cylinder-sigma {level=3}
设$\Omega = \{0, 1\}^{\mathbb{N}}$，配以乘积σ-代数$\mathcal{C}$，它由柱集生成。

1. 证明：柱集与空集一起构成一个π系。
2. 设$\mathbb{P}$和$\mathbb{Q}$是定义在$\mathcal{C}$上的概率，且在所有柱集上一致。证明$\mathbb{P} = \mathbb{Q}$。
3. 设$D \colon [0, 1) \to \Omega$是到二进制数字的映射。证明：集合$A \subseteq \Omega$属于$\mathcal{C}$，当且仅当$D^{-1}(A)$是Borel集。提示：$D$是从$[0, 1)$到不以全1结尾的序列集合$\Omega'$的双射，且$\Omega \setminus \Omega'$是可数集。
:::

::: exercise exr:pspace-flip-vitali {level=3}
设$\Omega = \{0, 1\}^{\mathbb{N}}$。对有限集$J \subseteq \mathbb{N}$，令$\phi_J$为翻转$J$中坐标的映射。证明：不存在在$\Omega$的所有子集上定义的概率$\mathbb{P}$，使得对一切$A$和一切有限集$J$都有$\mathbb{P}(\phi_J(A)) = \mathbb{P}(A)$。提示：若两个序列只在有限个位置不同，就称它们等价；并仿照P1中@thm:no-uniform-all-subsets的维塔利论证。
:::

::: exercise exr:pspace-kolmogorov-grundbegriffe {level=4 source=kolmogorov1933}
阅读 Kolmogorov 1933年出版的《概率论的基本概念》（*Grundbegriffe der Wahrscheinlichkeitsrechnung*）第1章和第2章。第1章给出有限事件域的公理，第2章增加连续性公理。证明：对事件域上的概率，连续性公理等价于可数可加性。解释为什么 Kolmogorov 需要σ-代数而不仅仅是一个域，才能谈论无限次试验序列的随机变量。
:::

::: exercise exr:pspace-borel-block {level=4 source=borel1909}
1909年，Borel证明了$[0, 1)$中几乎每个数在$2$进制下都是正规的：每个$k$位数字块出现的极限频率为$2^{-k}$。对数字块$1$证明这一情形，即数字的强律，使用四阶矩估计以及Borel和Cantelli的第一引理，如P1第10章所述。然后把证明推广到数字块$11$，其中位置$j$和$j + 1$处的指示变量不独立。提示：把位置分成偶数和奇数两类。
:::

::: exercise exr:pspace-cantor-compute {level=2 compute=true}
@alg:pspace-cantor的抽样器使用$k$次抛掷，因此它抽取一个具有$2^k$个原子的离散分布。用`examples/P3/laws`中的`CantorSample`和`SupDistance`抽取$n = 100000$个值，$k = 3, 5, 8, 30$。比较$D_n$与$2^{-k}$，以及与$1/\sqrt{n}$。解释当$k$固定且$n$增大时，$D_n$为什么不趋于$0$，以及对于大小为$n$的样本，$k$必须多大。
:::

::: exercise exr:pspace-lean {level=2 lean=true}
在 Mathlib 中，`MeasurableSpace.comap X inferInstance`是函数$X \colon \Omega \to \mathbb{R}$生成的σ-代数$\sigma(X)$，而`Measurable[m] Y`表示$Y$关于$\Omega$上的σ-代数`m`可测。对实值变量证明@thm:pspace-doob-dynkin的两个方向。

```lean
open MeasureTheory

example {Ω : Type*} (X Y : Ω → ℝ)
    (hY : Measurable[MeasurableSpace.comap X inferInstance] Y) :
    ∃ g : ℝ → ℝ, Measurable g ∧ Y = g ∘ X := by
  sorry

example {Ω : Type*} (X : Ω → ℝ) {g : ℝ → ℝ} (hg : Measurable g) :
    Measurable[MeasurableSpace.comap X inferInstance] (g ∘ X) := by
  sorry
```
:::
