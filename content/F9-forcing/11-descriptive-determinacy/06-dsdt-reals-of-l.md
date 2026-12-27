---
title: L中的实数
---

如果$\mathbf{V} = \mathbf{L}$，那么实数有一个可以写出来的良序。它有多复杂？本节我们数它的量词个数。然后用它构造一个简单的不可测集。本节在ZF中进行。

## 一个实数编码一个阶段

两个实数$x, y \in \mathbf{L}$在某个阶段$L_\delta$出现，且该阶段知道其中哪一个更小。该阶段是一个大集合，但可数阶段可以由一个实数编码。

设$\sigma$是@thm:cstr-recognition的句子，设$\sigma^+$是$\sigma$与@prop:gchl-order-absolute的有限公理列表的合取，它属于公式$\vartheta$，对应序$<_{\mathbf{L}}$。实数$z$编码$\omega$上的一个关系：令$m \mathrel{E_z} n$当且仅当$z(\langle m, n \rangle) = 1$。集合论的一个固定公式在结构$(\omega, E_z)$中只对$\omega$量化。所以“$(\omega, E_z) \models \varphi[i, j]$”是关于$z$的算术语句。

::: theorem thm:dsdt-l-wellorder (一个简单的良序)
1. 集合$\mathcal{N} \cap \mathbf{L}$是$\Sigma^1_2$。关系$x <_{\mathbf{L}} y$在$\mathcal{N} \cap \mathbf{L}$上是$\Sigma^1_2$。
2. 如果$\mathbf{V} = \mathbf{L}$，那么$<_{\mathbf{L}}$是$\mathcal{N}$的一个$\Delta^1_2$良序，序型为$\omega_1$。
:::

::: proof
1. 我们断言，$x <_{\mathbf{L}} y$成立当且仅当存在实数$z$和$r$以及数$i$和$j$，它们具有以下性质：

   - (a) $\omega$上的关系$E_z$良基且外延，并且$\sigma^+$在$(\omega, E_z)$中为真；
   - (b) $r(0)$是没有$E_z$-元素的元素，并且对每个$k$，$r(k + 1)$的$E_z$-元素是$r(k)$而那些是$r(k)$；
   - (c) 在$(\omega, E_z)$中，元素$i$和$j$是从$\omega$到$\omega$的函数，$r(k)$与$r(l)$的有序对属于$i$当且仅当$x(k) = l$，属于$j$当且仅当$y(k) = l$；
   - (d) $(\omega, E_z) \models \vartheta[i, j]$.

   *层数。* 只有“良基”需要对实数量词：对所有$w \in \mathcal{N}$，存在$n$使得$w(n + 1) \mathrel{E_z} w(n)$为假。所以这些条件合起来是$\Pi^1_1$，再加上对$z$和$r$的量词，就得到$\Sigma^1_2$。对$\mathcal{N} \cap \mathbf{L}$，我们省去$j$和(d)。

   *条件充分。* 设$\pi$是$(\omega, E_z)$到传递集的坍缩（@thm:tfr-mostowski）。由@thm:cstr-recognition，这个集合是某个$\delta$的$L_\delta$。由(b)有$\pi(r(k)) = k$，由(c)有$\pi(i) = x$和$\pi(j) = y$。所以$x, y \in L_\delta$，且$\vartheta^{L_\delta}(x, y)$成立。由@prop:gchl-order-absolute，$x <_{\mathbf{L}} y$。

   *条件必要。* 设$x <_{\mathbf{L}} y$。我们在$\mathbf{L}$中工作，其中选择公理成立。设$\kappa$是正则不可数基数，且$x, y \in L_\kappa$。由@prop:cstr-l-kappa的第2部分，句子$\sigma^+$在$L_\kappa$中为真。设$X$是$L_\kappa$的可数初等子模型，包含$x$、$y$以及它们传递闭包的所有元素。由@thm:gchl-condensation，$X$的坍缩是某个$L_\delta$，并且它不动$x$和$y$。阶段$L_\delta$可数且无限。从$\omega$到$L_\delta$的双射把$\in$映回$\omega$上的关系$E_z$。这就给出$z$、$r$、$i$和$j$。对于(d)，我们在$L_\delta$中使用@prop:gchl-order-absolute，其中$\sigma^+$为真。

2. 由@prop:gchl-order-basic可知，它是一个良序。由于它是线性的，$x <_{\mathbf{L}} y$恰好在$x = y$或$y <_{\mathbf{L}} x$时为假。因此其补集也是$\Sigma^1_2$，该关系是$\Delta^1_2$。根据第1部分的证明，每个实数$x$都出现在可数阶段$L_\delta$中。所有在$x$之前的实数也都在$L_\delta$中，因此只有可数多个。一个具有可数初始段的不可数良序的类型是$\omega_1$。
:::

为什么这不能得到$\Sigma^1_1$？“良基”这个词需要对实数使用量词。没有它，$(\omega, E_z)$可能是一个错误的阶段，带有无限递减的“序数”序列，而这样的结构会对其中的实数作出错误断言。

## 一个简单的集合表现不佳

::: proposition prop:dsdt-l-bad-set (一个简单的不可测集合)
假设$\mathbf{V} = \mathbf{L}$。那么存在一个$\Delta^1_2$集$A \subseteq \mathcal{C}$，它不可测，也不具有贝尔性质。
:::

::: proof
对$x \in \mathcal{C}$和有限集$F \subseteq \omega$，设$x + F$是把$x$在$F$所给位置上的比特改变后得到的序列。如果两个序列只在有限多个位置上不同，就称它们*等价*，因此$x$所在的类是$\{x + F : F \subseteq \omega \text{ finite}\}$。设$A$是各类中关于$<_{\mathbf{L}}$最小的元素组成的集合。

*层级。* 设$F_0, F_1, \dots$是$\omega$的所有有限子集的可计算列表。那么
$$ x \in A \iff \text{for all } m \in \omega : \ \neg \, (x + F_m <_{\mathbf{L}} x) . $$ {#eq:dsdt-bad-set}
这是一个放在$\Delta^1_2$关系前面的数词量词。由@prop:dsdt-closure可知，$A$是$\Delta^1_2$。

*副本。* 对有限集$F$，设$A + F = \{x + F : x \in A\}$。这些可数多个集合覆盖$\mathcal{C}$，因为每个类都有最小元素。它们两两不交：如果$x + F = x' + F'$且$x, x' \in A$，那么$x$和$x'$等价，所以$x = x'$且$F = F'$。

*测度。* 映射$x \mapsto x + F$置换每个足够长长度的基本集$[s]$。所以它保持$\mu$。如果$A$可测，那么所有集合$A + F$的测度都是$c$，而它们的和会是$1$。但无穷多个相等的数$c$的和是$0$或无穷大。

*范畴。* 假设$A$具有贝尔性质。如果$A$是贫集，那么所有副本都是贫集，于是$\mathcal{C}$也是贫集。所以$A$不是贫集，并且存在$s$，使得$[s] \setminus A$是贫集。设$k \ge \operatorname{len}(s)$且$F = \{k\}$。映射$x \mapsto x + F$把$[s]$映到它自身。所以$[s] \setminus (A + F)$也是贫集。由于$A$和$A + F$不交，$[s]$是这两个贫集的并。这与@thm:baire-category矛盾。
:::

我们从选择公理中知道这样的集合：从每一类中选取一个点。新的是，没有人需要去选择，且该集合仅比解析集高一个层次。

所以@thm:dsdt-baire-property是ZFC中的最佳结果。如果ZF一致，那么ZFC加上$\mathbf{V} = \mathbf{L}$（@cor:cstr-v-equals-l）也是一致的。因此，如果ZF一致，ZFC无法证明所有$\Delta^1_2$集都是可测的，或者具有Baire性质。

完美集性质提早一层失效。

::: proposition prop:dsdt-l-thin-set (哥德尔)
假设$\mathbf{V} = \mathbf{L}$。则存在一个不可数的$\Pi^1_1$集，不含完美子集。
:::

想法：一个每个元素均可定义的阶段$L_\delta$可以由一个实数编码，即由该阶段中为真的句子集合来表示。这个实数是这种编码的唯一形式，因此我们无需量词来选择它。这些编码构成一个不可数的$\Pi^1_1$集合。一个完备的编码集合会使集合$\mathrm{WO}$成为@prop:dsdt-wo分析集。@exr:dsdt-coanalytic-thin分步给出了证明。

::: check chk:dsdt-reals-of-l
1. 证明@thm:dsdt-l-wellorder中哪一部分对实数$x \notin \mathbf{L}$不成立？
2. 集合$A$中的@prop:dsdt-l-bad-set恰好包含每一类的一个点。它是可数的吗？
3. 是否存在一个点之间没有等价关系的完美集 $P \subseteq \mathcal{C}$？不要使用 $\mathbf{V} = \mathbf{L}$。
4. 设$M$是ZFC的一个可数传递模型，且$\mathbf{V} = \mathbf{L}$，设$c$是$M$上的科恩实数。取$x <_{\mathbf{L}} y$在$M[c]$中的$\Sigma^1_2$公式。所有实数是否存在良序？
:::
