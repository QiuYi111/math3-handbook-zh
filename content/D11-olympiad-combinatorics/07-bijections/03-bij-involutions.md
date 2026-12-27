---
title: 对合
---

双射证明两个计数相等。像$1 - 4 + 6$这样的交错和是若干计数的差，而正项与负项之间的双射使大部分项相互抵消。剩下的就是该和的值。D1第1章曾用过一次这个思想：翻转元素1，把$[n]$的偶数子集与奇数子集配对，所以$\sum_k (-1)^k \binom{n}{k} = 0$（@prop:cnt-even-odd）。本节把这个思想发展成一种通用方法。

## 反号对合

设$X$是有限集，给每个$x \in X$赋予符号$\varepsilon(x)$，取值为$+1$或$-1$。$X$的对合是一个映射$\varphi \colon X \to X$，满足对所有$x$都有$\varphi(\varphi(x)) = x$。$\varphi$的不动点是一个满足$\varphi(x) = x$的$x$。

::: lemma lem:bij-involution (反号对合)
设$\varphi$是带符号有限集$X$上的对合，满足：只要$\varphi(x) \ne x$，就有$\varepsilon(\varphi(x)) = -\varepsilon(x)$。则
$$ \sum_{x \in X} \varepsilon(x) = \sum_{x \in X, \ \varphi(x) = x} \varepsilon(x) . $$ {#eq:bij-involution}
:::

::: proof
设$x$是满足$\varphi(x) \ne x$的元素，并设$y = \varphi(x)$。则$\varphi(y) = x \ne y$，所以$y$也不是不动点，并且$\varphi$把集合$\{x, y\}$映到自身。因此，非不动点的元素分成互不相交的二元对$\{x, \varphi(x)\}$。每一对中的两个元素符号相反，所以每一对对和的贡献为0。只剩下不动点。
:::

实际应用时，这个对合只改变对象的一个小特征，而符号记录的是某个大小的奇偶性。要做的是选取这个特征，使得改动总能进行，只有一小部分对象例外，而那些对象是我们数得过来的。

::: example ex:bij-partial-alternating (部分交错和)
我们再次证明D1第3章（@prop:bin-partial-alternating）中的恒等式：对$n \ge 1$和$m \ge 0$，
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n - 1}{m} . $$
设$X$是$[n]$的、至多有$m$个元素的子集$S$组成的集合，符号为$(-1)^{\lvert S \rvert}$。则左边是$\sum_{S \in X} \varepsilon(S)$。设$\varphi$翻转元素1，如同D1中那样，只要翻转结果仍在$X$中。唯一使翻转后仍留在$X$的集合，是不含1的、恰有$m$个元素的集合，因为加上1就会得到$m + 1$个元素。在这些集合上令$\varphi(S) = S$。翻转使大小改变1，所以它改变符号。有$\binom{n-1}{m}$个不动点，每个的符号为$(-1)^m$，而@eq:bij-involution给出该恒等式。@fig:bij-involution展示了$n = 4$和$m = 2$的情形。
:::

::: figure fig:bij-involution {fig=d11-bij-involution}
$\{1, 2, 3, 4\}$中至多有两个元素的子集，按元素个数分行排列，带的符号依次为$+$、$-$、$+$。每条连线连接一个集合和翻转其中1所得到的集合。三个阴影集合没有配对，因为加上1就会得到三个元素。所以$1 - 4 + 6 = 3 = \binom{3}{2}$。
:::

## 容斥原理

D1第5章（@thm:inclusion-exclusion）的容斥原理是一个交错和，而用它可由对合在几行内证明。回忆记号：$A_1, \dots, A_n$是有限集$U$的子集，$A_J$是$U$中属于所有$A_j$（$j \in J$）的元素组成的集合，其中$A_\varnothing = U$。

::: proof (@thm:inclusion-exclusion的另一种证明)
设$X$是满足$J \subseteq [n]$且$u \in A_J$的配对$(u, J)$组成的集合，符号为$(-1)^{\lvert J \rvert}$。对固定的$J$，有$\lvert A_J \rvert$个配对，所以$\sum_{X} \varepsilon = \sum_J (-1)^{\lvert J \rvert} \lvert A_J \rvert$，这正是@eq:ie-general的右边。

现在定义$\varphi$。如果$u$属于某些$A_i$，令$i$为这些指标中最小的，并令$\varphi(u, J) = (u, J \triangle \{i\})$，即把$i$放入$J$或从中取出的配对。由于$u \in A_i$，元素$u$仍在$A_{J \triangle \{i\}}$中，而新配对的最小指标$i$不变，所以$\varphi$是对合。它使$\lvert J \rvert$改变1，因此反转符号。如果$u$不属于任何$A_i$，令$\varphi(u, J) = (u, J)$；则$J = \varnothing$，因为$u \in A_J$。所以不动点是那些$(u, \varnothing)$，其中$u$不属于任何$A_i$，每个的符号为$+1$。由@lem:bij-involution，带符号的和等于这些元素的个数。
:::

对于错排，设$U$是$[n]$的排列的集合，设$A_i$是固定$i$的排列的集合。一个排列如果固定$k$元集$J$，它就是其余$n - k$个元素的排列，所以$\lvert A_J \rvert = (n - k)!$。这个证明转化为关于配对$(\sigma, J)$的陈述，其中$J$是$\sigma$的不动点组成的集合：对合把$\sigma$的最小不动点放入$J$或移出。这个对合的不动点就是错排，且
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! = n! \sum_{k=0}^{n} \frac{(-1)^k}{k!} , $$
公式@thm:derangement-count。

## 用双射证明的递推关系

错排也满足一个含前两项的递推关系，而且这个递推有直接的双射证明。回忆：当$D_0 = 1$，$D_1 = 0$。

::: proposition prop:bij-derangement-recurrence (错排的递推关系)
当$n \ge 2$时，
$$ D_n = (n - 1) \bigl( D_{n-1} + D_{n-2} \bigr) . $$
:::

::: proof
设$\sigma$是$[n]$的一个错排，并设$j = \sigma(n)$。则$j \ne n$，所以$j$有$n - 1$种选择。我们证明：对每个$j$，满足$\sigma(n) = j$的错排有$D_{n-1} + D_{n-2}$个，它们按$\sigma(j)$的值分为两类。

第一类：$\sigma(j) = n$。然后$(j \, n)$是一个$\sigma$的循环，而$\sigma$在其余$n - 2$个元素上的限制是一个它们的错排。反过来，一个$[n] \setminus \{j, n\}$的错排加上循环$(j \, n)$就构成这种类型的错排。因此，这类错排共有$D_{n-2}$个。

第二类：$\sigma(j) \ne n$。把$n$从它的循环中取出：令$\tau(i) = \sigma(i)$对$i \ne \sigma^{-1}(n)$成立，且$\tau(\sigma^{-1}(n)) = j$。$n$所在的循环长度至少为 3，所以$\tau$是$[n - 1]$的一个错排。反过来，由$[n - 1]$的一个错排$\tau$，可以把$n$插入$j$的循环中，紧挨在$j$之前：$\sigma(\tau^{-1}(j)) = n$、$\sigma(n) = j$，并对其他$i$令$\sigma(i) = \tau(i)$。这样得到$\sigma$，于是$\sigma(j) = \tau(j) \ne n$，所以$\sigma$属于第二类，而且这两个映射互为逆映射。因此这类错排共有$D_{n-1}$个。
:::

::: lean prop:bij-derangement-recurrence
:::

例如，$D_2 = 1 \cdot (0 + 1) = 1$、$D_3 = 2 \cdot (1 + 0) = 2$和$D_4 = 3 \cdot (2 + 1) = 9$。D1 的递推式可由这个递推式推出。两边同时减去$n D_{n-1}$：
$$ D_n - n D_{n-1} = -\bigl( D_{n-1} - (n - 1) D_{n-2} \bigr) . $$
所以差值$D_n - n D_{n-1}$每走一步都改变符号，但绝对值不变。它从$D_1 - D_0 = -1$开始，因此$D_n = n D_{n-1} + (-1)^n$，即@prop:ie-derangement-step。这个双射也随排列的符号而变，而@exr:bij-even-derangements用它来比较偶数个部分的错排与奇数个部分的错排。

::: check chk:bij-involutions
1. 检验$n = 5$和$m = 2$时@ex:bij-partial-alternating的恒等式，并指出哪些集合没有配对。
2. 在$n = 3$的错排的对合中，配对 (恒等排列，$\{2, 3\}$) 的伙伴是什么？哪些配对是不动的？
3. 把$[4]$的 9 个错排按@prop:bij-derangement-recurrence的证明中的两种类型分类。
:::
