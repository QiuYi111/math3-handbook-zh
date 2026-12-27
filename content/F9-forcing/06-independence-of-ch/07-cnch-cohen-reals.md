---
title: 科恩实数
---

表格中的一行是一个新实数$c$。它有哪些性质？它不最终为零，也不是$\pi$的二进制数字序列，因为这些数字在$M$中。它包含块$0110$无限多次。在每种情况下，$M$中都有一个“稀疏的”闭集，而$c$避开了它。本节把这些稀疏集列得更精确。然后它问这个新实数对旧实数做了什么：它们变成了零测集。

## 定义

在第4.5节中，我们用$G_x = \{p \in \operatorname{Fn}(\omega, 2) : p \subseteq x\}$表示点$x \in 2^\omega$的滤子。

::: definition def:cnch-cohen-real (Cohen 实数)
偏序集 $\operatorname{Fn}(\omega, 2)$称为 **Cohen forcing**。点 $x \in 2^\omega$是相对于 $M$的 **Cohen 实数**，如果 $G_x$在 $\operatorname{Fn}(\omega, 2)$上关于 $M$是通用的。则记 $M[x]$表示 $M[G_x]$。
:::

模型$M[x]$是包含$M$和元素$x$的最小传递ZF模型，依据@thm:fnam-extension，因为$x$和$G_x$可以互相定义。若$G$在$\operatorname{Fn}(\omega, 2)$上关于$c = \bigcup G$是泛的，则由@prop:fpos-generic-function得$G = G_c$。因此$c$是科恩实数，且$M[c] = M[G]$。

## 编码在模型中的闭集

设$2^{< \omega}$为所有零和一的有限序列的集合。这里的*树*是集合$T \subseteq 2^{< \omega}$，它包含其中每个序列的所有初始段。它的分支集是
$$ [T] = \{x \in 2^\omega : x \restriction n \in T \text{ for each } n\} . $$
一个集合$C \subseteq 2^\omega$是闭集当且仅当$C = [T]$对于其元素的所有初始片段的树而言成立。因此，一棵树是闭集的*编码*。这棵树是由有限对象构成的集合，它可能处于$M$中。那么$M$和$M[c]$都具有闭集$[T]$，各自拥有自己的点：$M$看到$[T] \cap M$中的点。

若一个集合的闭包不含非空开集，则称它为无处稠密的。对闭集来说，可以从编码看出这一点。

::: lemma lem:cnch-nowhere-dense (细树)
设$T \subseteq 2^{< \omega}$为一棵树。集合$[T]$在$2^\omega$中无处稠密，当且仅当对每个$s \in 2^{< \omega}$，都存在扩展$t \supseteq s$，使得$t \notin T$。关于$T$的这个条件是$\Delta_0$。因此，在所有包含$T$的ZFC传递模型中，它的真值相同。
:::

::: proof
对$s \in 2^{< \omega}$，令$N_s = \{x \in 2^\omega : s \subseteq x\}$。这些集合是开集的一个基。若$s$的所有扩展都在$T$中，则$N_s \subseteq [T]$，且$[T]$不是无处稠密的。现在假设每个$s$都有扩展$t \notin T$。则$N_t \subseteq N_s$，且$N_t$中的任何点都不在$[T]$中。因此闭集$[T]$不含任何$N_s$。

量词遍历$2^{< \omega}$和$T$，并且$2^{< \omega}$在所有传递ZFC模型中都是同一个集合。
:::

如果树$T$满足这一条件，就称它为*细树*。例如，令$T$为所有不含块$0110$的序列构成的树。它是细树：把$0110$加到$s$上。一个点避开$[T]$当且仅当它包含这个块。

::: theorem thm:cnch-cohen-real (哪些实数是科恩实数？)
对于$x \in 2^\omega$以下条件是等价的。

1. $x$是$M$上的科恩实数。
2. 对每棵细树$T \in M$，$x \notin [T]$。
3. 对每个细树序列$(T_n)_{n \in \omega} \in M$，$x \notin \bigcup_n [T_n]$。
:::

::: proof
*从1到2。*设$T \in M$是细树，并令
$$ D = \{p \in \operatorname{Fn}(\omega, 2) : \text{some } t \in 2^{< \omega} \text{ with } t \notin T \text{ satisfies } t \subseteq p\} . $$
这个集合在$M$中。它是稠密的：设$p$是一个条件。把它的空缺补上零，使它成为一个有限序列$s \supseteq p$。有某个$t \supseteq s$不在$T$中，且$t \in D$。所以$G_x$与$D$相交，并且存在一个$t \notin T$满足$t \subseteq x$。因此$x \notin [T]$。

*从2到1。*集合$G_x$是一个滤子。设$D \in M$在$\operatorname{Fn}(\omega, 2)$中稠密，并令
$$ T = \{s \in 2^{< \omega} : \text{no } p \in D \text{ satisfies } p \subseteq s\} . $$
这是$M$中的一棵树。它是细的：序列$s$是一个条件，所以存在$p \in D$满足$p \supseteq s$。补上$p$的空缺，得到序列$t \supseteq p$。于是$t \supseteq s$且$t \notin T$。由2，$x \notin [T]$。所以对某个$n$，$x \restriction n \notin T$成立，并且存在一个$p \in D$满足$p \subseteq x \restriction n$。这个$p$在$G_x \cap D$中。

*2 和 3.* 序列中的每一项都在 $M$中。反之，取常数序列。
:::

用文字说：科恩实数是不属于任何编码在$M$中的贫集的点。这是分析学家使用的第4.5节中的泛性形式。正如@fig:cnch-nowhere-dense所示，$c$的有限一段已足以避开给定的细集。

::: figure fig:cnch-nowhere-dense {fig=f9-cnch-nowhere-dense width=0.85}
细树$T$（粗线）位于所有有限序列的树中。科恩实数$c$沿着彩色路径走。在某一步，路径离开$T$。从这一步起，没有扩展能再回来，且$c$不在闭集$[T]$中。
:::

::: example ex:cnch-rows-are-cohen (每一行是一个科恩实数)
设$G$在$\operatorname{Fn}(\kappa \times \omega, 2)$上关于$M$是泛的。则每一行$g_\alpha$都是关于$M$的科恩实数。设$T \in M$是一个细树。对一个条件$p$，令$p_\alpha$为它在第$\alpha$行中的部分。如同上面的证明，我们可以把$p_\alpha$扩展为一个序列$t \notin T$，并且让$p$的其他各行保持不变。因此，$G$中有一个成员，其第$\alpha$行包含一个序列$t \notin T$，且$g_\alpha \notin [T]$。现在使用@thm:cnch-cohen-real。

因此，前面各节中 Cohen 的模型包含$\kappa$个不同的、关于$M$的科恩实数。
:::

## 旧实数的测度为零

集合$N_s$的测度为$2^{-|s|}$：它是掷$|s|$次硬币得到$s$的概率。我们说$X \subseteq 2^\omega$具有*零测度*，如果对每个$\varepsilon > 0$，都存在有限序列$s_0, s_1, \dots$，使得$X \subseteq \bigcup_i N_{s_i}$且$\sum_i 2^{-|s_i|} < \varepsilon$。映射$x \mapsto \sum_n x(n) 2^{-n-1}$把$N_s$映到长度为$2^{-|s|}$的闭区间上。因此，它把零测集映到$[0, 1]$的子集上，这些子集在@def:leb-measure-zero的意义下具有零测度。

::: proposition prop:cnch-ground-null (旧的实数变得很小)
设$c$是$M$上的科恩实数。在$M[c]$中，集合$2^\omega \cap M$的测度为零。
:::

::: proof
把$\omega$切成块$I_0, I_1, I_2, \dots$，一个接一个，使得$I_n$有$n + 1$个元素。所以$I_0 = \{0\}$、$I_1 = \{1, 2\}$和$I_2 = \{3, 4, 5\}$。在$M[c]$中，令
$$ E_n = \{x \in 2^\omega : x \restriction I_n = c \restriction I_n\} , \qquad H_m = \bigcup_{n \ge m} E_n . $$
设$k$为$I_n$之前的数字个数。集合$E_n$是$2^k$个集合$N_s$的并集，其中$|s| = k + n + 1$：$I_n$之前的位置是自由的，而$I_n$中的位置由$c$给出。它们的测度之和为$2^k \cdot 2^{-(k + n + 1)} = 2^{-(n + 1)}$。因此，$H_m$被可数多个集合$N_s$覆盖，这些集合的测度之和为
$$ \sum_{n \ge m} 2^{-(n + 1)} = 2^{-m} . $$
我们证明了$2^\omega \cap M \subseteq H_m$对每一个$m$成立。然后结论得证，因为$2^{-m}$可以小到任意程度。

设 $x \in 2^\omega \cap M$。满足条件 $p$的集合中，存在一个 $n \ge m$，使得 $I_n \subseteq \operatorname{dom}(p)$和 $p \restriction I_n = x \restriction I_n$属于 $M$。该集合是稠密的：一个条件是有限的，因此在某个块 $I_n$中它不决定任何内容，而在该块 $n \ge m$中我们复制 $x$。所以 $G_c$与该集合相交，并且 $x \in E_n$对某个 $n \ge m$成立。
:::

::: example ex:cnch-block (集合 $E_2$)
设 $c$ 从 $1, 0, 1, 1, 0, 0$ 开始。那么 $c \restriction I_2$ 在位置 $3, 4, 5$ 处的取值为 $1, 0, 0$。集合 $E_2$ 由满足 $x(3) = 1$ 和 $x(4) = x(5) = 0$ 的 $x$ 构成。位置 $0, 1, 2$ 是自由的，因此 $E_2$ 是 $8$ 个满足 $|s| = 6$ 的集合 $N_s$ 的并集。其测度为 $8 / 64 = 1 / 8$。该命题指出：每个旧实数都在无穷多个块上与 $c$ 一致。
:::

如果$M$成立，则旧的实数是$\aleph_1$点，且有$\aleph_2$行时，它们只是$M[G]$中实数的一小部分。当CH不成立时，每一个$\aleph_1$个实数的集合都具有测度零吗？第九章会再次探讨这类问题。

## 增长

对于函数$f, h: \omega \to \omega$，我们说$h$*支配*$f$，如果$f(n) \le h(n)$对所有但有限多个$n$成立。一个科恩实数给出一个函数，该函数不受任何旧函数的支配。但它并不给出一个支配所有旧函数的函数。

::: proposition prop:cnch-no-dominating (无界且不支配)
设$c$是$M$上的科恩实数。

1. 在$M[c]$中存在一个函数$d: \omega \to \omega$，它不被任何$f \in M$所支配。
2. 在$M[c]$中的函数$h: \omega \to \omega$并不支配在$M$中的所有函数$f: \omega \to \omega$。
:::

::: proof
*第一部分.* 实数$c$有无穷多个1，因为它不属于任何集合$[T]$，这些集合是至多包含$k$个1的序列的细树。因此我们可以将$c$读作
$$ c = 0^{d(0)}\, 1\, 0^{d(1)}\, 1\, 0^{d(2)}\, 1 \dots , $$
其中$0^{j}$是一个由$j$个零组成的块。这定义了$d \in M[c]$。设$f \in M$和$m \in \omega$。我们将一个条件扩展为一个有限序列$s$，该序列以$1$结尾，并包含$n \ge m$个1。然后添加$f(n) + 1$个零和一个$1$。如果新的条件属于$G_c$，则$d(n) = f(n) + 1$。因此，由密度可知存在一个$n \ge m$，其具有$d(n) > f(n)$。这对每个$m$都成立，且$f$不支配$d$。

*第二部分.* 设 $h = \dot{h}_G$ 与 $G = G_c$，且设 $p \in G$ 强制 $\dot{h}$ 是从 $\check{\omega}$ 到 $\check{\omega}$ 的函数。在 $M$ 中，只有可数多个条件。设 $(p_i)_{i \in \omega}$ 是 $M$ 中位于 $p$ 之下的那些条件的一个列表。对每个 $i, n \in \omega$，令 $v(i, n)$ 为满足某些 $q \le p_i$ 强制 $\dot{h}(\check{n}) = \check{v}$ 的最小数 $v$。由 @thm:fnam-definability 知函数 $v$ 属于 $M$。因此 $M$ 包含该函数。
$$ f(n) = 1 + \max \{v(i, n) : i \le n\} . $$ {#eq:cnch-escape}
设$m \in \omega$，令$D$为那些使$\dot{h}(\check{n}) < \check{f}(\check{n})$成立的$q \le p$的集合，对于某个$n \ge m$。我们证明$D$在$p$之下是稠密的。位于$p$之下的条件是$p_i$，对于某个$i$。令$n$为$i$和$m$中的较大者。某些$q \le p_i$迫使$\dot{h}(\check{n}) = \check{v}$与$v = v(i, n) < f(n)$成立，并且$q \in D$。因此$G$与$D$相交。故对每个$m$，存在一个$n \ge m$满足$h(n) < f(n)$，且$h$不支配$f$。
:::

第2部分的证明利用了科恩强迫是可数的。函数$f$在选择$f(n)$时考察的是条件$p_0, \dots, p_n$。因此，每个条件在它能够使$\dot{h}$低于$f$的几乎所有位置上都可以做到。

::: pitfall
“$c$ 是一个 Cohen 实数”是 $c$ 与一个模型之间的关系。同样的 $c$ 在 $M[c]$ 上不是 Cohen 实数，因为它属于 $M[c]$。在 $\mathbf{V}$ 中，不存在一个实数能避开所有无处稠密的闭集，因为 $\{x\}$ 就是其中之一。
:::

::: check chk:cnch-cohen-reals
1. 给出了三组序列。第一组包含至多含三个1的序列。第二组包含以$0$开头且为空序列的序列。第三组包含每个$1$后面都紧跟一个$0$的序列，但末尾除外。哪几组是薄树？
2. 设$c$是$M$上的科恩实数。由$c'$定义的$c'(n) = c(2n)$是否是$M$上的科恩实数？由$c''$和$c''(2n) = c(n)$定义的$c''(2n + 1) = 0$呢？
3. 在@prop:cnch-ground-null的证明中，集合$E_5$的测度是多少，证明为它用了多少个集合$N_s$？
4. 设$h_1, h_2 \in M[c]$为函数$\omega \to \omega$。证明存在一个$f \in M$，使得对无穷多个$n$，同时满足$f(n) > h_1(n)$和$f(n) > h_2(n)$。
:::
