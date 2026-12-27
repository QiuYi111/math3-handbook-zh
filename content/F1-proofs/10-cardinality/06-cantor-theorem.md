---
title: 康托尔定理
---

对角线论证并没有用到$\mathbb{N}$的任何特殊之处。在集合的版本中，它取$\mathbb{N}$的子集的一个列表$S_0, S_1, \dots$，构造出由满足$k \notin S_k$的$k$组成的集合$D$。把列表换成从任意集合$A$到其幂集的函数，同样的集合$D$就会出现。结论是：每个集合都小于它的幂集。

## 定理

::: theorem thm:cantor-power-set (康托尔定理)
设$A$是一个集合。没有任何函数$f \colon A \to \mathcal{P}(A)$是满射的。
:::

::: proof
设$f \colon A \to \mathcal{P}(A)$是任意一个函数，并令
$$ D = \{x \in A \mid x \notin f(x)\} . $$
那么$D$是$A$的子集，所以$D \in \mathcal{P}(A)$。假设$D = f(a)$对某个$a \in A$成立。如果$a \in D$，那么由$D$的定义，$a \notin f(a) = D$。如果$a \notin D$，那么$a \notin f(a)$，所以由$D$的定义，$a \in D$。两种情形都导致矛盾。因此$D$不是$f$的一个取值，所以$f$不是满射。
:::

::: lean thm:cantor-power-set
:::

@fig:cantor-set-d展示了含四个元素的集合的证明。每个元素$x$被映到一个子集$f(x)$；当元素$x$不在它自己的子集里时，它就在$D$中。对每个$x$，集合$D$都与集合$f(x)$在元素$x$处不同。

::: figure fig:cantor-set-d {fig=f1-cantor-set-d width=0.8}
一个从$A = \{a, b, c, d\}$到$\mathcal{P}(A)$的函数$f$。标了颜色的元素是那些不在自身像中的元素：$b \notin \{c\}$和$c \notin \varnothing$。它们组成$D = \{b, c\}$，并且没有箭头以$D$为终点。
:::

::: example ex:card-cantor-small (小函数对应的集合 D)
设$A = \{1, 2, 3\}$且$f(1) = \{1, 2\}$、$f(2) = \{1, 3\}$、$f(3) = \{2\}$。那么$1 \in f(1)$、$2 \notin f(2)$和$3 \notin f(3)$，所以$D = \{2, 3\}$。确实，$D$不等于这三个值中的任何一个。对于有限集合，这个定理并不令人意外，因为$A$有$n$个元素，而$\mathcal{P}(A)$有$2^n > n$个元素（@prop:sets-power-set-size）。关键在于证明不依赖计数，所以它对每个集合都成立。
:::

把这个证明与罗素悖论（@thm:russell）作比较。罗素的集合$R$是由所有满足$x$的$x \notin x$组成的集合，问题“$R \in R$吗？”没有一致的答案。康托尔的集合$D$是由所有满足$x$的$x \notin f(x)$组成的集合，问题“$D = f(a)$吗？”也没有一致的答案。1901 年，罗素读到康托尔的证明，并把它应用于所有集合组成的集合，从而发现了他的悖论。同样的论证表明不存在由所有集合组成的集合（@exr:card-no-universal-set）。

## 比较大小

等势的集合大小相同。要说一个集合至多与另一个集合一样大，就用单射。

::: definition def:card-at-most (至多一样大)
如果存在单射函数$A \to B$，我们记作$A \preceq B$，并说$A$至多与$B$一样大。如果$A \preceq B$且$A \not\approx B$，我们记作$A \prec B$，并说$A$小于$B$。
:::

关系$\preceq$由恒等映射满足自反性，并由@prop:comp-injective满足传递性。如果$A \subseteq B$，那么由包含映射$a \mapsto a$得$A \preceq B$。如果$A \approx B$，那么$A \preceq B$。由@prop:countable-iff-injection，集合$A$可数当且仅当$A \preceq \mathbb{N}$。对于有限集合，由@cor:card-pigeonhole，$A \preceq B$意味着$\lvert A \rvert \leq \lvert B \rvert$。

::: corollary cor:card-power-larger (每个集合都小于它的幂集)
对每个集合$A$，$A \prec \mathcal{P}(A)$。
:::

::: proof
函数$a \mapsto \{a\}$从$A$到$\mathcal{P}(A)$是单射，因为$\{a\} = \{a'\}$推出$a = a'$。所以$A \preceq \mathcal{P}(A)$。如果存在从$A$到$\mathcal{P}(A)$的双射，那它会是满射，而@thm:cantor-power-set排除了这一点。所以$A \not\approx \mathcal{P}(A)$。
:::

不断应用这个推论：
$$ \mathbb{N} \prec \mathcal{P}(\mathbb{N}) \prec \mathcal{P}(\mathcal{P}(\mathbb{N})) \prec \mathcal{P}(\mathcal{P}(\mathcal{P}(\mathbb{N}))) \prec \cdots $$
由$\preceq$的传递性，这条链中每个集合都至多与它后面的每个集合一样大。它是否严格小一些呢？由$A \prec B$和$B \prec C$得$A \preceq C$，但由$C \approx A \preceq B$可以从$A \approx C$得$C \preceq B$。下一节的施罗德-伯恩斯坦定理进而给出$B \approx C$，而这是错误的。所以这条链中每个集合都小于它后面的每个集合，并且无限集合有无限多种不同的大小。@fig:cardinal-ladder画出了最初的几级。

::: figure fig:cardinal-ladder {fig=f1-cardinal-ladder width=0.62}
大小的阶梯。下方是有限的大小$0, 1, 2, \dots$。在它们之上，可数集合$\mathbb{N}$、$\mathbb{Z}$和$\mathbb{Q}$有相同的大小，而$\mathcal{P}(\mathbb{N})$和$\mathbb{R}$有相同的更大一点的大小（@ex:card-reals-power-set）。每个幂集都向上跨一级，而且这个阶梯没有顶端。
:::

::: pitfall pit:card-power-set-map
康托尔定理说的是，没有从$A$到$\mathcal{P}(A)$的函数是满射。它并没有说没有从$\mathcal{P}(A)$到$A$的函数是满射。对于一个非空的$A$，从$\mathcal{P}(A)$到$A$的满射有很多：固定$a_0 \in A$，把每个$\{a\}$映到$a$，再把其余每个子集映到$a_0$。
:::

::: pitfall pit:card-prec-strict
$A \prec B$的含义比“存在从$A$到$B$的单射，而且它不是满射”更强。单射$n \mapsto n + 1$把$\mathbb{N}$映入$\mathbb{N}$，它不是满射，但$\mathbb{N} \not\prec \mathbb{N}$仍然成立。要证明$A \prec B$，你必须证明根本不存在双射。
:::

::: check chk:card-cantor
1. 对于$A = \{1, 2\}$和$f(1) = \varnothing$，$f(2) = \{1, 2\}$，求$D$。
2. 设$f \colon \mathbb{N} \to \mathcal{P}(\mathbb{N})$，$f(n) = \{0, 1, \dots, n\}$。求$D$，并检验它不在$f$的取值中。
3. 为什么$\mathbb{N} \preceq \mathbb{Q}$成立？
:::
