---
title: 一个通用对象能做什么
---

本节展示通用滤子能给出的三个新对象，然后给出定义的四种形式。

本节中$M$是ZFC的一个可数传递模型。这里的“实数”是指一个从$\omega$到$2$的函数，或属于这样一个函数$g$的集合$\{n : g(n) = 1\}$。

## 通用滤子的函数

取$\mathbb{P} = \operatorname{Fn}(\omega, 2)$和包含条件$\{(0, 1)\}$、$\{(0, 1), (1, 0)\}$、$\{(0, 1), (1, 0), (2, 0)\}$等的滤子$G$。它们的并是函数$g$，其中$g(0) = 1$，$g(1) = 0$，$g(2) = 0, \dots$。所以我们可以用函数$\bigcup G$来代替滤子。

::: proposition prop:fpos-generic-function (通用滤子的函数)
设$I, J \in M$，$J \ne \emptyset$，并设$\kappa$为$M$中的无限基数。设$\mathbb{P} = \operatorname{Fn}(I, J, \kappa)^M$，设$G$在$\mathbb{P}$上关于$M$是通用的，并设$g = \bigcup G$。

1. $g$是从$I$到$J$的函数，并且$G = \{p \in \mathbb{P} : p \subseteq g\}$。
2. 如果$|I| \ge \kappa$在$M$中成立，那么$g$取遍每个值$j \in J$。
3. 如果$|I| \ge \kappa$在$M$中成立，且$J$至少有两个元素，那么$g \notin M$。
:::

::: proof
*第一部分。* $G$中的任意两个元素都是相容的，因此它们在每个公共位置上取值相同，所以$g$是一个函数。对每个$i \in I$，集合$D_i = \{p \in \mathbb{P} : i \in \operatorname{dom}(p)\}$属于$M$。它是稠密的，因为我们可以在$i$处添加一个值。所以$G \cap D_i \ne \emptyset$，且$i \in \operatorname{dom}(g)$。

如果$p \in G$，那么$p \subseteq g$。现在设$p \in \mathbb{P}$满足$p \subseteq g$。集合$\{q \in \mathbb{P} : q \le p \text{ or } q \perp p\}$属于$M$，而且它是稠密的：一个不与$p$不相容的条件，都有一个在$p$之下的扩张。取$q \in G$在这个集合中。函数$q$和$p$都是$g$的一部分，因此它们相容。所以$q \le p$，且$p \in G$。

*第二部分。* 设$j \in J$。集合$\{p \in \mathbb{P} : p(i) = j \text{ for some } i \in \operatorname{dom}(p)\}$属于$M$。它是稠密的，因为每个条件都还留着某个$i \in I$未定。所以$G$与它相交。

*第三部分。* 这个偏序集是无原子的，所以由@prop:fpos-not-in-model得$G \notin M$。由第一部分，若$M$能由$g$定义出$G$，就会矛盾。所以$g \notin M$。
:::

## 三个对象

*一个新实数。* 取$I = \omega$和$J = 2$，我们得到一个函数$g: \omega \to 2$，它不属于$M$。它满足$M$中的每个要求。所以$\{n : g(n) = 1\}$就是第4.1节中的集合$b$。

*一个从$\omega$到某个大序数的满射。* 设$\lambda \in M$为无限序数，并取$\operatorname{Fn}(\omega, \lambda)$。条件是像$\{(0, \omega + 1), (3, 7)\}$这样的有限值列表。第2部分说明$g$是从$\omega$*到*$\lambda$的满射。设$\lambda$在$M$中不可数，例如$\lambda = \omega_1^M$。在$M$中不存在从$\omega$到$\lambda$的满射。但在每个包含$M$和$G$的所有元素的ZF传递模型中，都存在这样的满射，且$\lambda$在该模型中是可数的。所以$M$称为$\omega_1$的那个序数在更大的模型中不是基数。我们说$\operatorname{Fn}(\omega, \lambda)$*使$\lambda$坍缩*。

*一个由互不相同的实数组成的长列表。* 设$\lambda = \omega_2^M$，即$M$称为$\omega_2$的序数，并取$\operatorname{Fn}(\lambda \times \omega, 2)$。一个条件在由0和1组成的表中确定有限个条目：每一行对应一个$\alpha < \lambda$，每一列对应一个$n \in \omega$。通用函数$g: \lambda \times \omega \to 2$填满这个表。行号为$\alpha$的那一行就是实数$g_\alpha$，其中$g_\alpha(n) = g(\alpha, n)$。

两行不同。对$\alpha \ne \beta$，考虑
$$ D_{\alpha, \beta} = \{p : p(\alpha, n) \ne p(\beta, n) \text{ for some } n \text{ with } (\alpha, n), (\beta, n) \in \operatorname{dom}(p)\} . $$
这个集合属于$M$。它是稠密的：条件$p$是有限的，所以存在一列$n$，$p$对这一列没有任何决定。我们加上值$p(\alpha, n) = 0$和$p(\beta, n) = 1$。所以$G$与$D_{\alpha, \beta}$相交，从而$g_\alpha \ne g_\beta$。从$\omega_2^M$到实数的映射$\alpha \mapsto g_\alpha$是一一的。

::: pitfall
这还不足以说明连续统假设在更大的模型中不成立。集合$\omega_2^M$在$\mathbf{V}$中是一个可数序数。在更大的模型中，它至少对应$\omega_2^M$个实数，但$\omega_2^M$在那里还是第二个不可数基数吗？上面的例子$\operatorname{Fn}(\omega, \lambda)$表明，通用滤子可以破坏基数。第六章回答了关于$\operatorname{Fn}(\lambda \times \omega, 2)$的问题。
:::

## 定义的四种形式

::: proposition prop:fpos-equivalent (通用滤子必须与哪些集合相交？)
设$\mathbb{P} \in M$是一个力迫偏序集，设$G$是$\mathbb{P}$上的一个滤子。下列条件等价。

1. $G$与每个稠密集$D \in M$相交，所以$G$关于$M$是通用的。
2. $G$与每个开稠密集$D \in M$相交。
3. $G$与每个预稠密集$D \in M$相交。
4. $G$与每个极大反链$A \in M$相交。
:::

::: proof
*从1到2。* 开稠密集是稠密的。

*从2到3。* 设$D \in M$是预稠密的。它的向下闭包$\mathord{\downarrow} D$属于$M$，且是开稠密的（第4.2节）。取$q \in G \cap \mathord{\downarrow} D$。那么对某个$d \in D$，$q \le d$，并且由于$G$是向上闭的，$d \in G$。

*从3到4。* 根据@lem:fpos-maximal-antichain的第2部分，极大反链是预稠密的。

从4到1。设$D \in M$是稠密的。选择公理在$M$中成立，因此@lem:fpos-maximal-antichain在$M$中成立。其第3部分给出一个集合$A \in M$，满足$A \subseteq D$，它是$M$中的极大反链。该概念是绝对的，所以$A$是一个极大反链。取$p \in G \cap A$。则$p \in G \cap D$。
:::

第四种形式解释了“决策”一词。一个极大反链$A \in M$是一个问题，对每个$a \in A$都有一个答案。一个通用滤子恰好包含$A$中的一个元素：根据命题至少包含一个，但由于$A$中的两个成员相互矛盾，因此最多包含一个。例如，条件$\{(5, 0)\}$和$\{(5, 1)\}$是针对问题“什么是$g(5)$？”的两个答案。

## 某个条件下密集分布于其下。

有时一个集合仅在某个我们已知属于$G$的条件下是稠密的。这已经足够了。

::: proposition prop:fpos-dense-below (某成员之下密集)
设$G$在$\mathbb{P}$上关于$M$是通用的，且设$E \in M$具有$E \subseteq \mathbb{P}$。

1. 如果$E$在某个$p \in G$之下是稠密的，则$G \cap E \ne \emptyset$。
2. 要么$G \cap E \ne \emptyset$，要么存在一个$q \in G$，与每一个$e \in E$都不相容。
3. 若$G'$是$\mathbb{P}$上的滤子且满足$G \subseteq G'$，则$G' = G$。
:::

::: proof
*第一部分.* 设 $D = E \cup \{q \in \mathbb{P} : q \perp p\}$。这个集合属于 $M$。它是稠密的：任取 $q \in \mathbb{P}$。若 $q \perp p$，则 $q \in D$。若不然，取 $r \le p$，使其满足 $r \le q$，然后取 $e \in E$，使其满足 $e \le r$。因此 $G$与 $D$相交。$G$中的任意元素与 $p$均不矛盾，所以 $G$与 $E$相交。

*第二部分.* 设$D$为满足条件$q$的集合，使得$q \le e$对某个$e \in E$成立，或$q \perp e$对所有$e \in E$成立。它属于$M$且稠密：一个不属于第二种类型的条件与某个$e \in E$相容，因此存在第一种类型的扩展。取$q \in G \cap D$。若$q \le e$与$e \in E$成立，则$e \in G \cap E$成立。若不然，则$q$即为我们所求。

*第三部分.* 设 $p \in G'$。若 $p \notin G$，则第三部分对 $E = \{p\}$ 给出一个 $q \in G$，具有 $q \perp p$。但 $q$ 和 $p$ 都在滤子 $G'$ 中。这是一矛盾。
:::

::: example ex:fpos-generic-ultrafilter (一个通用滤子所取的边)
设 $\mathbb{P}$ 为属于 $M$ 的 $\omega$ 的无限子集构成的偏序集，按包含关系排序，且 $G$ 关于 $M$ 为广义的。假设偶数集合 $a$ 属于 $G$。设 $E$ 为所有满足 $x \subseteq a$ 且仅包含 4 的倍数或不含 4 的倍数的 $x \in \mathbb{P}$ 的集合。它在 $a$ 之下是稠密的，因为一个无限偶数集合的两部分中必有一部分是无限的。因此，$G$ 包含 4 的倍数集合或另一部分偶数集合。同样地，对于每个满足 $X \subseteq \omega$ 的 $X \in M$，滤子 $G$ 恰好包含 $X$ 或 $\omega \setminus X$ 中的一个。
:::

::: check chk:fpos-what-it-does
1. 设$g: \omega \to 2$是定义在$\operatorname{Fn}(\omega, 2)$上的一个通用滤子函数。证明对无穷多个$n$，有$g(n) = g(n + 1) = g(n + 2)$。
2. 设 $\lambda = \omega_1^M$，且设 $g: \omega \to \lambda$由 $\operatorname{Fn}(\omega, \lambda)$上的一个通用滤子给出。证明对每个 $\alpha < \lambda$，存在一个 $n$，使得 $g(n) = \alpha$且 $g(n + 1) = \alpha + 1$。
3. 在具有行$g_\alpha$的表中，令$\alpha \ne \beta$。证明对无穷多个$n$，有$g_\alpha(n) = g_\beta(n)$。
4. 设$E \in M$是$\mathbb{P}$的子集，且满足$G \cap E = \emptyset$。$E$可以是稠密的吗？
:::
