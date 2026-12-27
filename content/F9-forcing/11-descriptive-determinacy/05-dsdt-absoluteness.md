---
title: 强迫无法改变什么
---

强迫会改变$2^{\aleph_0}$的值。它也能否定黎曼猜想吗？本节表明不能。本节在ZF中论证，并明确指出哪里用到了选择公理。

## 一个关于实数的量词

设$M$是传递类，在其中ZF去掉幂集公理后的公理成立；设$a \in M$是实数。则$\omega \in M$。程序的一次计算是有限对象，所以$M$中的人得到的结果与我们相同。关于数的量词作用于同一个集合$\omega$。所以，关于$M$中实数的一个算术陈述在$M$中为真，当且仅当它在$\mathbf{V}$中为真。这是绝对性的简单情形（@cor:absm-sigma-one）。

量词“存在一个实数$y$”则不同。在$M$中，它只遍历$\mathcal{N} \cap M$，而这个集合可能是可数的。见证$y$是否可能在$M$之外？

::: theorem thm:dsdt-mostowski (莫斯托夫斯基：一个量词是绝对的)
设$M$是传递类，在其中ZF去掉幂集公理后的公理成立；设$a, x \in M$是实数。设$A$是由程序给出的$\Sigma^1_1(a)$集或$\Pi^1_1(a)$集。则“$x \in A$”在$M$中为真，当且仅当$x \in A$。
:::

::: proof
设$T$是$A$的树（@lem:dsdt-tree-form）。程序由$x$和$a$判定$T_x$，所以$T_x \in M$，且$M$计算出同一棵树。由@prop:absm-well-founded，“$T_x$是良基的”在$M$中为真，当且仅当它在$\mathbf{V}$中为真。$\omega$上非良基的树有一条分支：我们总取保持树的其余部分仍非良基的最小的下一个数。这一证明在去掉幂集公理的ZF中成立，所以对$M$也成立。因此，$T_x$在$M$中有分支，当且仅当它在$\mathbf{V}$中有分支。
:::

如果在$y$某处有证人，那么在$M$也存在一个证人。这可能是另一个证人。这里只需要一个有限的公理列表，下一个定理中也同样如此。我们所需要的只是两个证明所使用的实例（@rem:absm-finite-list）。

## 两个量词

设$A$是$\Sigma^1_2(a)$集。由余解析集的正规形式，存在$\omega \times \omega \times \omega$上的树$T$，它可由$a$判定，且

$$ x \in A \iff \text{there is a } y \in \mathcal{N} \text{ such that } T_{x, y} \text{ is well-founded} , $$ {#eq:dsdt-sigma-two}

其中$T_{x, y}$是由满足$(x \restriction \operatorname{len}(t), y \restriction \operatorname{len}(t), t) \in T$的$t$组成的集合。集合$T_{x, y}$是$\omega$上的树。要说明它是良基的，我们又需要用到所有实数。技巧是对此也使用一个见证：一个把树映入序数的映射，节点越长映射到的序数越小。这样的映射是一个序数序列。因此，我们可以在一棵树中同时寻找$y$和这个映射（@fig:dsdt-shoenfield）。

设$t_0, t_1, t_2, \dots$是$\omega^{<\omega}$的一个可计算排列，其中元素互不重复，且对所有$i$都有$\operatorname{len}(t_i) \le i$。设$\delta \ge 1$是一个序数。如果$S^\delta_x$在$\omega \times \delta$上的树包含一对长度均为$n$的序列$(u, h)$，则

$$ h(i) < h(j) \quad \text{for all } i, j < n \text{ such that } t_i, t_j \in T_{x, u} \text{ and } t_i \text{ properly extends } t_j . $$ {#eq:dsdt-shoenfield-tree}

这里“$t_i \in T_{x, u}$”指$(x \restriction \operatorname{len}(t_i), u \restriction \operatorname{len}(t_i), t_i) \in T$。这有意义，因为$\operatorname{len}(t_i) \le i < n$。

::: figure fig:dsdt-shoenfield {fig=f9-dsdt-shoenfield width=0.95}
序数上的树。左图：一棵良基树$T_{x, y}$的有限部分，以及其节点的名称$t_i$。右图：同样这些节点位于其序数$h(i)$所示的高度。分支$S^\delta_x$会依次写出$y$和所有这些序数。
:::

::: lemma lem:dsdt-shoenfield-tree (新树的分支)
1. 若$(y, h)$是$S^\delta_x$的一条分支，则$T_{x, y}$是良基的。
2. 若$T_{x, y}$是良基的，且其所有秩都小于$\delta$，则存在一个$h$，使得$(y, h)$是$S^\delta_x$的一条分支。
:::

::: proof
1. $T_{x, y}$的一条无穷分支会给出一个无穷递减的序数序列$h(i)$。
2. 设$h(i)$是$t_i$在$T_{x, y}$中的秩，即使$t_i$在$T_{x, y}$中的所有真扩张的秩都小于它的最小序数。若$t_i \notin T_{x, y}$，则令$h(i) = 0$。
:::

::: theorem thm:dsdt-shoenfield (肖恩菲尔德)
设$M \subseteq N$是传递类，在其中ZF去掉幂集公理后的公理成立。假设在$N$中可数的每个序数都是$M$的元素。设$a, x \in M$是实数，设$A$是由程序给出的$\Sigma^1_2(a)$集或$\Pi^1_2(a)$集。则“$x \in A$”在$M$中为真，当且仅当它在$N$中为真。
:::

::: proof
只需研究一个 $\Sigma^1_2(a)$ 集合 $A$。设 $T$ 为其在 @eq:dsdt-sigma-two 中的树。

*从$M$到$N$。* 设$y \in M$是$M$中的见证。于是“$T_{x, y}$是良基的”在$M$中为真。由@prop:absm-well-founded，它在$\mathbf{V}$中为真，因此在$N$中也真。所以$y$是$N$中的见证。

*从$N$到$M$。* 设$y \in N$使得$T_{x, y}$是良基的。我们在$N$中论证。$T_{x, y}$中节点的秩构成一个序数$\delta$：与每个秩同时出现的，还有所有更小的序数作为秩。（若树为空，则取$\delta = 1$。）树是可数的，所以$\delta$在$N$中可数。由@lem:dsdt-shoenfield-tree，树$S^\delta_x$有分支。

由假设得$\delta \in M$。因此$S^\delta_x \in M$，因为$M$可以从$x$、$a$和$\delta$构造出同一有限序列集，并得到相同结果。这棵树在$N$中有一条分支，所以它不是良基的。由@prop:absm-well-founded知，这在$M$中同样成立。节点是良序集元素的有限序列。所以在$M$中，如果我们总是选取最小的可能下一步，并使树的其余部分保持非良基，就会找到一条分支。设$(y', h')$为这条分支。则$y' \in M$，并且由@lem:dsdt-shoenfield-tree在$M$中，树$T_{x, y'}$在$M$中是良基的。因此$y'$是$M$中的一个见证。
:::

这个事实称为**谢恩菲尔德绝对性**。$M$中的人不知道$y$。但她有那个序数$\delta$，所以可以搜索树$S^\delta_x$，并找到*另一个*见证$y'$。

序数假设在我们经常遇到的两种情况下成立：

- $N = \mathbf{V}$且$M$是内模型，例如$M = \mathbf{L}$；
- $M$是一个可数传递模型，且$N = M[G]$，因为$M$和$M[G]$有相同的序数。

对于可数传递模型$M$和$N = \mathbf{V}$，它不成立。那里证明的前半部分仍然有效，所以$\Sigma^1_2$语句从$M$上升到$\mathbf{V}$。它们不必下降。假设ZFC有一个可数传递模型，并设$M$是序数$M \cap \mathbf{Ord}$尽可能小的一个。句子“存在一个实数，它编码了一个域为$\omega$的良基ZFC模型”是$\Sigma^1_2$，且在$\mathbf{V}$中为真。在$M$中它是假的：这样一个模型的坍缩将是$M$中一个ZFC的可数传递模型，而且它的序数更小。

## 推论

::: corollary cor:dsdt-arithmetic (带有额外公理的证明)
设$\psi$是一个算术句子，或一个$\Sigma^1_2$句子，或一个$\Pi^1_2$句子，且不含参数。

1. 若ZFC加上$\mathbf{V} = \mathbf{L}$可证明$\psi$，则ZF可证明$\psi$。
2. 若ZFC加上$\neg \mathrm{CH}$可证明$\psi$，则ZFC可证明$\psi$。
:::

::: proof
1. ZFC和$\mathbf{V} = \mathbf{L}$的句子是ZF中关于$\mathbf{L}$的定理（@thm:cstr-minimal，@thm:gchl-choice）。所以ZF证明$\psi$在$\mathbf{L}$中为真。由作用于$\mathbf{L}$和$\mathbf{V}$的@thm:dsdt-shoenfield，它证明$\psi$。对于算术的$\psi$，我们不需要这个定理：$\mathbf{L}$和$\mathbf{V}$有相同的自然数。
2. 对$\psi$的一个证明用到ZFC公理的一个有限列表$\Delta$，以及$\neg \mathrm{CH}$。我们在ZFC中工作，并假设$\psi$为假。对每个有限的公理列表，都有可数传递模型$M$，其中这些公理为真而$\psi$为假（@cor:absm-ctm-parameters）。如果这个列表足够长，就有一般扩张$M[G]$，其中$\Delta$和$\neg \mathrm{CH}$为真（@thm:fnam-zfc，@thm:cnch-not-ch）。所以$\psi$在$M[G]$中为真。模型$M$和$M[G]$有相同的序数。由@thm:dsdt-shoenfield，$\psi$在$M$中为真，矛盾。
:::

第二部分对我们可以强制的其他命题同样适用，例如马丁公理。由于GCH在$\mathbf{L}$中为真（@thm:gchl-gch），第一部分也把GCH从证明中去掉。分析中的许多命题是$\Pi^1_2$：它们说对每个实数$x$，存在实数$y$具有某个算术性质。

::: example ex:dsdt-riemann (费马与黎曼)
费马定理说，对所有整数$x^n + y^n \ne z^n$和$x, y, z \ge 1$，$n \ge 3$成立。所以它说一个可计算的检验永远不会失败。它是一个算术命题，只有一个量词“对所有”。

黎曼猜想说的是一个函数的复零点。它也与一个这样的命题等价。设$d(n)$为$n$的因数和，设$H_n = 1 + \tfrac{1}{2} + \dots + \tfrac{1}{n}$，设$R_n = H_n + e^{H_n} \log H_n$。由拉加里亚斯的一个定理，黎曼猜想成立当且仅当
$$ d(n) \le R_n \quad \text{for all } n \ge 1 $$ {#eq:dsdt-riemann}
[@lagarias2002]。一个程序对每个$n$和$k$计算一个有理数$r_{n, k}$，满足$|r_{n, k} - R_n| \le 2^{-k}$。所以@eq:dsdt-riemann说的是：对所有$n$和$k$，都有$d(n) \le r_{n, k} + 2^{-k}$。

*这能推出什么。* 如果有人用$\mathbf{V} = \mathbf{L}$、或用CH、或用一般滤子证明了黎曼猜想，那么ZF中存在一个证明。没有力迫论证能说明ZFC不能判定它，因为$M$和$M[G]$对此总是意见一致。*这不能推出什么。* 我们对它是否可证一无所知。如果它为假，那么某个$n$和$k$会说明这一点，并且ZF证明它为假。
:::

::: example ex:dsdt-changes (三个量词太多了)
句子“每个实数都在$\mathbf{L}$中”是$\Pi^1_3$（@exr:dsdt-real-in-l）。设$M$是ZFC的可数传递模型，$\mathbf{V} = \mathbf{L}$。该句子在$M$中为真。设$G$在$\operatorname{Fn}(\omega, 2)$上相对于$M$是一般滤子。那么$M[G]$包含@ex:fnam-cohen-name的新实数，并且$\mathbf{L}^{M[G]} = \mathbf{L}^M = M$，因为$M$和$M[G]$有相同的序数。所以该句子在$M[G]$中为假。力迫会改变一个$\Pi^1_3$句子的真值。
:::

::: check chk:dsdt-absoluteness
1. 关于实数$x$的语句“$x$是可计算序列”：它对ZF的传递模型是绝对的吗？
2. 设$M$为可数传递模型，设$B$为在$M$中有编码的博雷尔集。哪个定理说明$M$和$M[G]$对“$B$为空”这个语句意见一致？
3. 在证明@thm:dsdt-shoenfield时，为何不说$S^{\omega_1}_x$在$M$和$N$中是同一棵树？
4. CH 在 ZFC 中等价于一个$\Pi^1_2$句，如果 ZFC 一致呢？
:::
