---
title: 几乎处处
---

积分看不见零测集。在$\mathbb{R}$的可数个点上改变函数值，勒贝格积分不变。因此，我们希望把在零测集外相等的两个函数视为同一个函数。本节说明这种处理何时对可测性是安全的。

## 函数几乎处处相等

设$(X, \mathcal{A}, \mu)$为测度空间。由@def:salg-null-set，当集合$\{f \ne g\}$包含于某个零测集时，称$f = g$$\mu$-几乎处处成立。对勒贝格测度而言，这就是N3中的几乎处处（@def:leb-almost-everywhere）。例如，狄利克雷函数$\mathbf{1}_{\mathbb{Q}}$在$\mathbb{R}$上$0$几乎处处成立，因为$\mathbb{Q}$可数。

几乎处处相等是一个等价关系。只需说明传递性：若 $f = g$ 在一个零测集之外与 $Z_1$ 相等，且 $g = h$ 在一个零测集之外与 $Z_2$ 相等，则 $f = h$ 在一个零测集之外与 $Z_1 \cup Z_2$ 相等，而该零测集是零测集。同样，$f_n \to f$ 几乎处处意味着对每个 $x$，除一个零测集外，都有 $f_n(x) \to f(x)$。

@ex:salg-not-complete显示了问题所在：几乎处处为$0$的函数不一定可测。解决方法是使用完备测度。

::: proposition prop:mfn-ae-change (在零测集上的变化)
设$(X, \mathcal{A}, \mu)$为一个完备测度空间。

1. 若$f : X \to \overline{\mathbb{R}}$可测且$g = f$几乎处处成立，则$g$可测。
2. 若$f_n$可测且$f_n \to f$几乎处处成立，则$f$可测。
:::

::: proof
1. 设$Z$是包含$\{f \ne g\}$的零测集。对每个$t$，
$$ \{g > t\} = \big(\{f > t\} \setminus Z\big) \cup \big(\{g > t\} \cap Z\big) . $$
第一个集合是可测的。第二个集合是零测集$Z$的子集，由$\mu$的完备性可知它可测。
2. 设$Z$是关于$f_n \to f$的零测集。函数$f_n \mathbf{1}_{X \setminus Z}$由@thm:mfn-operations可测，且在每一点收敛于$f \mathbf{1}_{X \setminus Z}$。该极限由@thm:mfn-limits可测，且等于$f$在$Z$上。第一部分完成证明。
:::

## 博雷尔可测函数与勒贝格可测函数

在$\mathbb{R}$中涉及两个σ-代数。当函数$f : \mathbb{R} \to \mathbb{R}$的集合$\{f > t\}$是Borel集时，该函数称为Borel可测函数；当这些集合是勒贝格可测集时（@def:omeas-lebesgue-measure），则称为勒贝格可测函数。每一个Borel可测函数都是勒贝格可测函数。勒贝格测度是完备的，因此@prop:mfn-ae-change适用于它，这也是使用它的主要原因。

逆命题不成立。由@exr:omeas-non-borel可知，存在测度为$0$的勒贝格可测集$A$，它不是博雷尔集。于是$\mathbf{1}_A$是勒贝格可测的，且几乎处处等于$0$，但不是博雷尔可测的。如下一结果所示，这是唯一可能的差别。

::: proposition prop:mfn-borel-version (每一类中的博雷尔函数)
设$f : \mathbb{R} \to \mathbb{R}$为勒贝格可测的。则存在一个博雷尔可测函数$g$，使得$f = g$几乎处处成立。
:::

::: proof
对每个有理数$q$，集合$\{f > q\}$是勒贝格可测的。由@cor:omeas-borel-modulo-null，它是$B_q \cup N_q$，其中$B_q$是博雷尔集，而$N_q$包含于博雷尔零测集$Z_q$。令$Z = \bigcup_q Z_q$，它是博雷尔零测集。在$Z$外令$g = f$，在$Z$上令$g = 0$。由于$N_q \subseteq Z$，有$\{f > q\} \setminus Z = B_q \setminus Z$。点$f(x) > t$成立，当且仅当对某个有理数$q > t$有$f(x) > q$。因此，对实数$t$，
$$ \{g > t\} = \bigcup_{q > t} \big(B_q \setminus Z\big) \ \cup \ \big(Z \text{ if } t < 0\big) , $$
其中$q$遍历有理数。这是博雷尔集，因此$g$是博雷尔可测的，且$\{f \ne g\} \subseteq Z$。
:::

因此，对看不见零测集的积分问题而言，博雷尔可测函数与勒贝格可测函数是一样的。差别出现在复合中。若$g$博雷尔可测，$f$勒贝格可测，则由@prop:mfn-composition可知$g \circ f$勒贝格可测，但$f \circ g$不必如此（@exr:mfn-composition-lebesgue）。这就是许多书要求复合的外层函数为博雷尔函数的原因。

::: check chk:mfn-ae
1. 设$\mathbb{R}$上$f = \mathbf{1}_{\mathbb{Q}}$，$g = \mathbf{1}_{\mathbb{Q} \cap [0, 1]} + 2 \cdot \mathbf{1}_{\{\sqrt 2\}}$。$f$和$g$在勒贝格意义下几乎处处相等吗？它们在$\delta_{\sqrt 2}$-意义下几乎处处相等吗？
2. 设 $f_n(x) = x^n$在 $[0, 1]$上。求一个函数，它几乎处处是 $f_n$的极限，且连续。
:::
