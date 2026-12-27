---
title: 没有公共元素的族
---

星形族是一个相交的理由很自然的集族：所有成员都有一个公共元素。如果没有这样的理由，相交族能有多大？对于$k = 2$，我们在@sec:sset-opening中看到了答案：三个两两相交但没有公共元素的对子构成一个三角形，所以对于每个$n$，大小都是3。对于更大的$k$，答案随$n$增长，但当$n$很大时，它仍远小于星形族。

下面是一个具有这种性质的集族。设$K = \{2, \dots, k + 1\}$，并取
$$ \mathcal{M} = \{ F \in \tbinom{[n]}{k} : 1 \in F, \; F \cap K \ne \emptyset \} \cup \{ K \} . $$ {#eq:sset-hm-family}
含1的成员两两在1处相交，而它们按照定义在$K$处相交。没有一个元素属于所有成员：元素1不在$K$中，并且对于每个$z \in K$，都存在一个包含1但不包含$z$的成员，只要$k \ge 2$成立。有$\binom{n-1}{k-1}$个集合包含1，其中$\binom{n-k-1}{k-1}$个不含$K$。

::: theorem thm:sset-hilton-milner (希尔顿与米勒)
设$k \ge 2$和$n > 2k$。设$\mathcal{F}$是一个非空的、由$[n]$中的$k$-集构成的相交族，使得没有任何元素属于它的所有成员。则
$$ \lvert \mathcal{F} \rvert \le \binom{n-1}{k-1} - \binom{n-k-1}{k-1} + 1 . $$ {#eq:sset-hilton-milner}
族$\mathcal{M}$表明这个上界是可能达到的最优值。
:::

对于$k \ge 2$和$n > 2k$，有$\binom{n-k-1}{k-1} \ge \binom{k}{k-1} = k \ge 2$。所以这个上界比$\binom{n-1}{k-1}$小。这就给出了第二个证明：在@thm:sset-ekr中，只有星形族能达到等号。

::: example ex:sset-hm-numbers (比星形族小多少？)
对于$n = 7$和$k = 3$，星形族有$\binom{6}{2} = 15$个成员，希尔顿-米勒上界是$15 - \binom{3}{2} + 1 = 13$。对于$n = 8$和$k = 3$，这两个数是21和$21 - \binom{4}{2} + 1 = 16$。对于$n = 9$和$k = 4$，它们是56和$56 - \binom{4}{3} + 1 = 53$。对于固定的$k = 3$，星形族大约有$n^2/2$个成员，上界为$\binom{n-1}{2} - \binom{n-4}{2} + 1 = 3n - 8$。@fig:sset-hilton-milner给出了$n = 7$和$k = 3$时的这两个族。

对于$k = 3$，还有另一个族，大小为$3n - 8$：由$\{1, 2, 3\}$中至少含两个元素的三元组组成。这些是三元组$123$，以及另外$3(n-3)$个三元组。
:::

::: figure fig:sset-hilton-milner {fig=d7-sset-hilton-milner width=1}
$[7]$中的两个相交三元组族。每一行是一个三元组，用实心点表示其元素。（a）以1为中心的星形族有15个成员，所有行都含点1。（b）族$\mathcal{M}$有13个成员。它从星形族出发，去掉三元组$156, 157, 167$，加入$K = 234$而得到。
:::

## 证明

我们沿用 P. Frankl 和 Z. Füredi 的证明方法。计划是：只要集族仍保持没有公共元素这一性质，我们就一直做变换。到最后，任意两个成员都在一个只有$2k$个元素的集合$Y$内相交。然后我们按成员在$Y$上的迹来计数。大小为$i < k$的迹是较小集合上的相交族，所以可以对$k$用归纳法。

其中有一处可能出问题：做变换可能产生一个公共元素。这只在特殊情形下发生，而在那种情形下我们用的变换更少。

::: pitfall pit:sset-shift-trivial (平移可以产生一个公共元素)
族$123, 145, 246$是相交的，也没有一个元素属于全部三个三元组。但是$S_{12}$把$246$替换成$146$，新族$123, 145, 146$就有了公共元素1。所以做完所有变换后的最终族可能只是某个星形族的一部分，那样它对@eq:sset-hilton-milner就给不出任何信息。
:::

::: proof {of=thm:sset-hilton-milner}
我们对$k$用归纳法。设$k \ge 2$，并假设对满足$2 \le i < k$的所有$i$定理都成立。对于$k = 2$，不做任何假设。设$\mathcal{F}$是$[n]$中所有没有公共元素的$k$-集相交族里大小最大的一个。

*第一步：做变换。* 只要结果没有公共元素，我们就做$S_{ij}$的变换，其中$i < j$，并且变换确实改变了集族。由@prop:sset-shift，集族仍保持相交，大小不变，而且过程会停止。有两种情况。

*情况1。* 最后得到的集族对所有变换都是稳定的。我们令$Y = [2k]$。

*情况2。* 最后得到的集族，我们仍记为$\mathcal{F}$，它没有公共元素，但某个$S_{ij}(\mathcal{F})$有公共元素$z$。我们证明$z = i$。如果$z$既不是$i$也不是$j$，那么$z$属于$\mathcal{F}$的所有成员，因为变换只改变$i$和$j$。如果$z = j$，那么没有成员失去$j$，所以$S_{ij}(\mathcal{F}) = \mathcal{F}$。这两种情况都不可能。因此$S_{ij}(\mathcal{F})$的所有成员都包含$i$，而$\mathcal{F}$的每个成员都包含$i$或$j$。

我们保持$\mathcal{F}$不变，并记$x = i$和$y = j$。每个成员都与$\{x, y\}$相交。所以每个同时包含$x$和$y$的$k$-集都与所有成员相交。我们可以把所有这些集合加进去，集族仍然相交，而且没有公共元素。由于$\mathcal{F}$的大小最大，它们已经都在$\mathcal{F}$中了。

现在我们只做满足$a, b \notin \{x, y\}$的变换$S_{ab}$。它们不改变成员在$\{x, y\}$上的迹。所有包含$x$和$y$的$k$-集都已在族中，所以它们都不移动。由于$n > k$，它们仅有的公共元素是$x$和$y$。有的成员不含$x$，有的成员不含$y$，而且这一点始终成立。所以不会出现公共元素。最后，集族在所有这些变换下都稳定。我们令$Y$由$x$、$y$以及$[n] \setminus \{x, y\}$中最小的$2k - 2$个元素组成。

*第二步：所有成员都在$Y$内相交。* 我们断言
$$ F \cap F' \cap Y \ne \emptyset \quad \text{for all } F, F' \in \mathcal{F} . $$ {#eq:sset-meet-in-y}
假设这是错的，取$F, F'$和$F \cap F' \cap Y = \emptyset$使得$\lvert F \cap F' \rvert$尽可能小。这里允许$F = F'$。集族是相交的，所以存在元素$j \in F \cap F'$，并且$j \notin Y$。因此$F$和$F'$在$Y$中各自至多有$k - 1$个元素。

我们寻找一个元素$i \in Y$满足$i \notin F \cup F'$。在情形1中它存在，因为$2(k-1) < 2k$。在情形2中，我们希望在$i$中找到$Y \setminus \{x, y\}$，它有$2k - 2$个元素。$F$和$F'$都至少将其在$Y$中的一个位置用于$x$或$y$。因此$2(k-2)$中至多有$Y \setminus \{x, y\}$个元素位于$F \cup F'$，并且$i$存在。

在两种情况下都有$i < j$，因为$Y$是用最小的元素构造的，而且集族在$S_{ij}$下稳定。所以$F'' = (F \setminus \{j\}) \cup \{i\}$属于$\mathcal{F}$。由$i \notin F'$，有$F'' \cap F' = (F \cap F') \setminus \{j\}$。这个集合更小，而且不含$Y$中的元素。这与$F$和$F'$的选取矛盾。

*第三步：迹。* 对$0 \le i \le k$，令$\mathcal{A}_i$为由满足$F \in \mathcal{F}$和$\lvert F \cap Y \rvert = i$的集合$F \cap Y$组成的族。由@eq:sset-meet-in-y，$\mathcal{A}_0 \cup \dots \cup \mathcal{A}_k$中任意两个集合都相交。我们需要三个上界。

- $\mathcal{A}_0 = \emptyset$，而且$\mathcal{A}_1 = \emptyset$。因为如果$\{z\} \in \mathcal{A}_1$，那么$z$就在每个迹中，因而在$\mathcal{F}$的每个成员中。
- $\lvert \mathcal{A}_k \rvert \le \binom{2k-1}{k-1}$。这正是在有$2k$个元素的集合$Y$中，关于$k$-集的@thm:sset-ekr。
- 对于$2 \le i \le k - 1$，有$\lvert \mathcal{A}_i \rvert \le \binom{2k-1}{i-1} - \binom{k-1}{i-1}$。

第三个上界分两种情况，如果$\mathcal{A}_i$为空则很简单。第一种情况：设$\mathcal{A}_i$中没有任何元素属于所有集合。由对有$2k > 2i$个元素的$Y$中$i$-集的归纳假设，有$\lvert \mathcal{A}_i \rvert \le \binom{2k-1}{i-1} - \binom{2k-i-1}{i-1} + 1$。这里$2k - i - 1 \ge k$，且
$$ \binom{2k-i-1}{i-1} \ge \binom{k}{i-1} = \binom{k-1}{i-1} + \binom{k-1}{i-2} \ge \binom{k-1}{i-1} + 1 . $$
第二种情况：设$z$属于$\mathcal{A}_i$的所有集合。设$\mathcal{F}$中某个成员$F$不含$z$。令$T = F \cap Y$，于是$\lvert T \rvert \le k$。$\mathcal{A}_i$中的每个集合都含$z$并与$T$相交。在含$z$的$Y$中的$i$个集合里，至少有$\binom{2k - 1 - k}{i-1} = \binom{k-1}{i-1}$个不与$T$相交。由此得到上界。

*第四步：求和。* 满足$\lvert F \cap Y \rvert = i$的成员$F$由它的迹和位于$Y$之外的$k - i$个元素确定。第三个上界也给出了$0$在$i = 1$和$i = k$处相应的上界，即分别有$\binom{2k-1}{k-1} = \binom{2k-1}{k-1} - \binom{k-1}{k-1} + 1$。所以
$$ \lvert \mathcal{F} \rvert \le \sum_{i=1}^{k} \lvert \mathcal{A}_i \rvert \binom{n-2k}{k-i} \le 1 + \sum_{i=1}^{k} \left( \binom{2k-1}{i-1} - \binom{k-1}{i-1} \right) \binom{n-2k}{k-i} . $$
我们两次使用范德蒙恒等式，得到$\sum_i \binom{2k-1}{i-1} \binom{n-2k}{k-i} = \binom{n-1}{k-1}$和$\sum_i \binom{k-1}{i-1} \binom{n-2k}{k-i} = \binom{n-k-1}{k-1}$。这就是@eq:sset-hilton-milner。
:::

## 超过一个公共元素

如果要求任意两个成员至少有$t$个公共元素，会怎样？一个自然的候选是包含$[t]$的所有$k$-集构成的族。但它并不总是最好的。对于满足$t + 2r \le n$的$0 \le r \le k - t$，令
$$ \mathcal{F}_r = \{ F \in \tbinom{[n]}{k} : \lvert F \cap [t + 2r] \rvert \ge t + r \} . $$ {#eq:sset-ak-family}
$\mathcal{F}_r$中两个成员在$[t + 2r]$中至少有$2(t + r) - (t + 2r) = t$个公共元素。第一个候选是$\mathcal{F}_0$。

::: theorem thm:sset-ahlswede-khachatrian (Ahlswede 与 Khachatrian 的结果（不予证明）)
设$1 \le t \le k \le n$，并设$\mathcal{F}$是$[n]$中由$k$-集构成的族，使得任意两个成员至少有$t$个公共元素。则$\lvert \mathcal{F} \rvert$不超过数$\lvert \mathcal{F}_r \rvert$中的最大值，其中$0 \le r \le k - t$且$t + 2r \le n$。
:::

@ahlswedekhachatrian1997中的证明使用了变换和一种新的交换论证。对于$t < k < n$，族$\mathcal{F}_0$恰好对$n \ge (t+1)(k-t+1)$是最优的，这个范围内的界属于 R. M. Wilson@wilson1984。对于$t = 1$，这就是$n \ge 2k$。

::: example ex:sset-ak (两个公共元素)
设 $n = 8$，$k = 4$，$t = 2$。集合族 $\mathcal{F}_0$ 有 $\binom{6}{2} = 15$ 个成员。集合族 $\mathcal{F}_1$ 由 $[4]$ 中至少有 3 个元素的 4 元集组成，共有 $1 + 4 \cdot 4 = 17$ 个。集合族 $\mathcal{F}_2$ 由 $[6]$ 中的 4 元集组成，共有 15 个。所以最大规模是 17。这里 $(t+1)(k-t+1) = 9$，所以 $n = 8$ 低于 $\mathcal{F}_0$ 的范围。
:::

::: check chk:sset-hilton-milner
1. @eq:sset-hilton-milner对$k = 2$说了什么？
2. 证明的第一步在哪里用到了$\mathcal{F}$的规模最大？
3. 对于$n = 9$、$k = 4$和$t = 2$，计算$\lvert \mathcal{F}_0 \rvert$和$\lvert \mathcal{F}_1 \rvert$。
:::
