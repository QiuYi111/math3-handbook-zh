---
title: 实数的小集合的并集
---

分析中有两种关于实数集合“很小”的概念。一个渺小集是可数个没有内点的集合的并集（@def:baire-meagre）。一个测度为零的集合可以被开区间覆盖，且这些区间的总长度可以任意小（@def:leb-measure-zero）。这两种概念在可数并下都是封闭的，而整个实数轴在两种意义上都不是小集合（@thm:baire-category，@thm:leb-interval-not-null）。在$\mathrm{MA}(\kappa)$下，它们在$\kappa$集合的并下也是封闭的。

## $\kappa$的覆盖

我们先完成第9.1节的例子。设$\varepsilon > 0$，设$\mathbb{I}_\varepsilon$为所有端点为有理数的开区间有限并集的集合，这些区间的总长度小于$\varepsilon$，其中$p \le q$当且仅当$p \supseteq q$。最大的条件是$\emptyset$。

::: example ex:itma-intervals (有限个开集的并集构成的开集)
偏序集$\mathbb{I}_\varepsilon$是可数的，因此具有ccc性质。假设$\mathrm{MA}(\kappa)$，设$X$为至多$\kappa$个实数的集合。对于$x \in X$，集合$D_x = \{p : x \in p\}$是稠密的。设$G$为一个与每个$D_x$相交的滤子，并设$U = \bigcup G$。则$U$是开集且$X \subseteq U$。

$U$还涵盖什么？对于一个测度为零的紧集$C$，集合$D_C = \{p : C \subseteq p\}$也是稠密的。我们用总长度很小的开区间覆盖$C$，且有限个区间就足够了。因此，我们可以同时覆盖$\kappa$这类测度为零的紧集。但设$N$是稠密于$\mathbb{R}$的测度为零集合，正如$\mathbb{Q}$所示。没有任何条件包含$N$，因为包含稠密集的有限个区间的总长度是无限的。对$N = \mathbb{Q}$这没有害处，因为我们可以逐点处理。但对于具有$2^{\aleph_0}$个点的集合$N$，这是不允许的：这样的集合$D_x$太多了。
:::

对于一般测度为零的集合，我们需要更严格的条件。我们取区间序列的无限并集。此时偏序集不再是可数的，ccc 需要证明。

## 测度

对于一个开集$p \subseteq \mathbb{R}$和$\varepsilon > 0$，我们说$p$是*$\varepsilon$-小*的，如果它可以被开区间$J_0, J_1, \dots$覆盖，且满足$\sum_k |J_k| < \varepsilon$。（允许空区间。）在测度论的语言中，$p$的勒贝格测度小于$\varepsilon$。我们只需考虑覆盖。

::: lemma lem:itma-open-sets (具有小覆盖的开集)
设 $\varepsilon > 0$，设 $\mathbb{A}_\varepsilon$为所有 $\varepsilon$-小的开集的集合，其中 $p \le q$当且仅当 $p \supseteq q$。

1. $\mathbb{A}_\varepsilon$具有ccc。
2. 若$G$是$\mathbb{A}_\varepsilon$上的滤子，则$U = \bigcup G$可被总长度至多为$\varepsilon$的开区间覆盖。
:::

::: proof
*第一部分.* 设$(p_\alpha)_{\alpha < \omega_1}$为一组条件。对每个$\alpha$，选取$p_\alpha$的一个覆盖$(J^\alpha_k)_{k \in \omega}$，其总长度小于$\varepsilon$。我们可以稍微延长这些区间，从而假设它们的端点是有理数。对每个$n$，前$n$个区间的总长度为$\ell_n < \varepsilon$。当$n$增大时，$\varepsilon - \ell_n$始终大于一个正数，而其余区间的总长度趋于$0$。因此存在一个$n = n_\alpha$使得
$$ \sum_{k \ge n} |J^\alpha_k| < \tfrac{1}{2} \Bigl( \varepsilon - \sum_{k < n} |J^\alpha_k| \Bigr) . $$
有限的列表$(J^\alpha_k)_{k < n_\alpha}$由端点为有理数的区间组成。这样的列表只有可数多个。因此存在$\alpha \ne \beta$具有相同的列表。设$\ell$为其总长度。开集$p_\alpha \cup p_\beta$被该列表覆盖，其余部分属于$\alpha$，其余部分属于$\beta$。总长度小于
$$ \ell + \tfrac{1}{2} (\varepsilon - \ell) + \tfrac{1}{2} (\varepsilon - \ell) = \varepsilon . $$
所以$p_\alpha \cup p_\beta$是一个条件，而$p_\alpha$和$p_\beta$是相容的。

*第二部分.* 开集$U$是可数多个两两不相交的开区间$I_0, I_1, \dots$的并集，这些区间称为它的连通分支。我们证明$\sum_{i < n} |I_i| \le \varepsilon$对每个$n$成立。于是$I_i$就是我们想要的覆盖。

设$K_i \subset I_i$为一个闭有界区间，对$i < n$。紧集$K = \bigcup_{i < n} K_i$被$G$中的开集覆盖。因此，其中有限多个开集即可覆盖它。由于$G$是滤子，存在某个$p \in G$包含这些有限个开集。所以$K \subseteq p$，且$K$可被一组开区间$J_0, J_1, \dots$覆盖，这些区间的总长度小于$\varepsilon$。我们断言$\sum_{i < n} |K_i| < \varepsilon$。设$[a, b]$为包含$K$的最小闭区间。它被$J_k$以及相邻集合之间的开间隙$K_i$所覆盖。由@thm:leb-interval-not-null知，这些间隙的长度之和至少为$b - a$，而$b - a$是$|K_i|$与这些间隙之和。间隙相互抵消，断言得证。$K_i$的长度可以任意接近$|I_i|$（或若$I_i$无界，则可以任意大）。所以$\sum_{i < n} |I_i| \le \varepsilon$。
:::

其余部分的休止符，在有限列表之后，可以长达自由长度的一半。因此，两个休止符可以相互衔接。@fig:itma-null展示了两个具有相同列表的条件。

::: figure fig:itma-null {fig=f9-itma-null width=0.95}
两个条件的总长度小于 $\varepsilon$。它们共享长区间，这些长区间来自一个可数列表集。短间歇则不同。每个短间歇都短于自由长度的一半，因此这两个条件的并仍然是一个条件。
:::

::: theorem thm:itma-null (MA 与零测集)
假设$\mathrm{MA}(\kappa)$。则$\kappa$个实数测度为零的集合的并集的测度为零。
:::

::: proof
设$N_\xi$与$\xi < \kappa$的测度为零，且设$\varepsilon > 0$。对于$\xi < \kappa$，设
$$ D_\xi = \{p \in \mathbb{A}_\varepsilon : N_\xi \subseteq p\} . $$
这个集合是稠密的。设$q \in \mathbb{A}_\varepsilon$有一个总长度为$t < \varepsilon$的覆盖。由于$N_\xi$的测度为零，它能被一组开区间覆盖，且这些区间的总长度小于$\varepsilon - t$。设$r$为这些区间的并集。则$q \cup r$是$q$的一个条件，且位于$D_\xi$中。

由@lem:itma-open-sets可知，偏序集$\mathbb{A}_\varepsilon$具有ccc性质。因此$\mathrm{MA}(\kappa)$给出一个滤子$G$，它与每个$D_\xi$相交。集合$U = \bigcup G$包含每个$N_\xi$，且可以被总长度至多为$\varepsilon$的开区间覆盖。这对每个$\varepsilon > 0$都成立。所以$\bigcup_\xi N_\xi$测度为零。
:::

一个点构成的集合测度为零。因此，在$\mathrm{MA}(\kappa)$下，每一个$\kappa$个实数的集合测度都为零，因此第9.1节的问题1在MA下成立且不满足CH。该定理回答了问题2。

## 类别

对于处处稀疏的集合，承诺的形式有所不同。我们构建可数多个稠密开集 $U_0, U_1, \dots$。一个条件表示某些区间属于相应的 $U_n$，并承诺某些 $U_n$ 将永远不会与某些闭集相交。

::: theorem thm:itma-meager (MA 与范畴)
假设$\mathrm{MA}(\kappa)$。则实数集上的$\kappa$个微集的并仍是微集。
:::

::: proof
一个处处稠密集的闭包仍是处处稠密的。因此，每一个微集都包含在一个可数个闭的处处稀疏集的并集中。由于$\kappa \cdot \aleph_0 = \kappa$，只需证明：若$N_\xi$与$\xi < \kappa$是闭的处处稀疏集，则$\bigcup_\xi N_\xi$包含在一个微集中。

设$B_0, B_1, \dots$为所有非空开区间构成的列表，这些区间的端点均为有理数。一个条件是一对$p = (s, F)$。其中$s$是有限个自然数对$(n, m)$的集合，而$F$是有限个满足$n \in \omega$和$\xi < \kappa$的自然数对$(n, \xi)$的集合，使得
$$ \text{if } (n, m) \in s \text{ and } (n, \xi) \in F, \text{ then } B_m \cap N_\xi = \emptyset . $$ {#eq:itma-promise}
$(n, m) \in s$ 表示“$B_m$ 是 $U_n$ 的一部分”。$(n, \xi) \in F$ 表示“$U_n$ 不与 $N_\xi$ 相交”。$(s', F') \le (s, F)$ 当且仅当 $s \subseteq s'$ 且 $F \subseteq F'$。最大的条件是 $(\emptyset, \emptyset)$。

*ccc*。若$(s, F)$和$(s, F')$是具有相同$s$的条件，则$(s, F \cup F')$是一个条件，且它同时扩展了这两个条件。有限集$s$只有可数多个。因此，在不可数多个条件中，必有两个是相容的。

每个$N_\xi$都得到一个承诺。对于$\xi < \kappa$，令$D_\xi$为满足条件$(s, F)$且具有$(n, \xi) \in F$的某些$n$的集合。它是稠密的：给定$(s, F)$，取一个不在$s$中出现的$n$，并将$(n, \xi)$加入$F$。那么@eq:itma-promise不会提出新的问题。

每一个$U_n$都是稠密的。对于$n, k \in \omega$，设$E_{n, k}$是满足条件$(s, F)$且具有$(n, m) \in s$和$B_m \subseteq B_k$的某些$m$的集合。该集合是稠密的。给定$(s, F)$，设$\xi_1, \dots, \xi_r$是满足$(n, \xi_i) \in F$的序数集合。集合$N_{\xi_1}$是闭集且处处疏朗，因此$B_k \setminus N_{\xi_1}$是开集且非空。我们继续考虑$N_{\xi_2}$，经过$r$步后，$B_k \setminus (N_{\xi_1} \cup \dots \cup N_{\xi_r})$是开集且非空。因此它包含某个$B_m$，而$(s \cup \{(n, m)\}, F)$是一个条件。

设$G$是一个滤子，它与这些$\kappa + \aleph_0 = \kappa$个稠密集都相交。令$U_n$为所有满足$(n, m) \in s$对某个$(s, F) \in G$成立的$B_m$的并。它是开集，而且是稠密的，因为$G$与每个$E_{n, k}$都相交。设$\xi < \kappa$。则存在一个$(s, F) \in G$，它对某个$n$满足$(n, \xi) \in F$。我们断言$U_n \cap N_\xi = \emptyset$。设$(n, m) \in s'$满足$(s', F') \in G$。$(s, F)$与$(s', F')$的一个公共扩张同时包含这两个对，因此由@eq:itma-promise得$B_m \cap N_\xi = \emptyset$。

所以每个$N_\xi$都包含在$\mathbb{R} \setminus U_n$中的一个里。这样的集合有可数个，都是闭的且处处不稠密，它们的并是贫集。
:::

该证明只用到了$\mathbb{R}$有一个可数的开集基。因此该定理在任何具有可数基的度量空间中都成立，例如在$2^\omega$和$\omega^\omega$中。

::: remark rem:itma-baire (一个更强的纲定理)
由@thm:baire-category知，直线不是贫集。所以在$\mathrm{MA}(\kappa)$下，直线不是$\kappa$个贫集的并。但它是$2^{\aleph_0}$个点的并。我们再次得到$\kappa < 2^{\aleph_0}$。
:::

::: check chk:itma-category-measure
1. 若以完整覆盖而非仅有限列表作为公共部分，证明$\mathbb{A}_\varepsilon$具有ccc的论证在哪里失效？
2. 在证明@thm:itma-meager时，我们为什么不构造一个稠密开集$U$，使它避开每个$N_\xi$？
3. 假设$\mathrm{MA}(\kappa)$。设$X$是$\kappa$个实数组成的集合。下列哪些成立：$X$是贫集；$X$是处处不稠密集；$X$测度为零；$\mathbb{R} \setminus X$是稠密集？
4. 在证明@lem:itma-open-sets的第1部分时，如果没有因子$\frac{1}{2}$，最后的求和会出什么问题？
:::
