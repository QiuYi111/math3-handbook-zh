---
title: 反链
---

一个**Sperner族**是指集合族$\mathcal{F}$，其中$\mathcal{F}$的任何成员都不是另一个成员的子集。它也称为[反链]{.idx}，因为它的成员不能在包含关系的链中一前一后出现。每一层$\binom{[n]}{k}$都是Sperner族。空族也是，任何只有一个成员的族也是。

$\mathcal{P}([n])$中的一个*极大链*是一个集合序列
$$ \emptyset = C_0 \subset C_1 \subset \dots \subset C_n = [n] \quad \text{with } \lvert C_i \rvert = i \text{ for each } i . $$
它和一个由$n$个元素构成的排列是一回事：第$i$个元素就是属于$C_i \setminus C_{i-1}$的那个。因此共有$n!$条极大链。下一个不等式从两种方式来数这些链。

::: theorem thm:sset-lym (Lubell–Yamamoto–Meshalkin 不等式)
设$n \ge 1$，并设$\mathcal{F}$是$[n]$的Sperner子集族。则
$$ \sum_{F \in \mathcal{F}} \binom{n}{\lvert F \rvert}^{-1} \le 1 . $$ {#eq:sset-lym}
等号成立当且仅当每条极大链都恰好包含$\mathcal{F}$的一个成员。
:::

::: proof
设$F$是含$k$个元素的集合。经过$F$的极大链先以某种顺序加入$F$的$k$个元素，再以某种顺序加入其余$n - k$个元素。因此恰好有$k! \, (n-k)!$条极大链包含$F$。

一条链不能包含$\mathcal{F}$的两个成员，因为其中一个会是另一个的子集。因此，经过不同成员的链互不相交，它们总共有至多$n!$条链：
$$ \sum_{F \in \mathcal{F}} \lvert F \rvert! \, (n - \lvert F \rvert)! \le n! . $$
两边除以$n!$，得到@eq:sset-lym。等号成立意味着没有链被剩下。
:::

这就是**LYM不等式**，以Lubell、Yamamoto和Meshalkin的名字命名。@fig:sset-lym画出了$\mathcal{P}([4])$中经过一个Sperner族两个成员的极大链。

::: figure fig:sset-lym {fig=d7-sset-lym width=1}
$\mathcal{P}([4])$中的极大链，画成从$\emptyset$到$[4]$的路径。集合$\{1, 2\}$和$\{3\}$互不包含。(a) 经过$\{1, 2\}$的$2! \cdot 2! = 4$条链。(b) 经过$\{3\}$的$1! \cdot 3! = 6$条链。没有一条链同时出现在两幅图中。它们合起来用了24条链中的10条，所以$\frac{1}{6} + \frac{1}{4} = \frac{10}{24}$。
:::

还有第二个证明，用D4中关于集合对的等式。设$F_1, \dots, F_h$是$\mathcal{F}$的成员，并设$B_i = [n] \setminus F_i$。那么$F_i \cap B_j = \emptyset$等价于$F_i \subseteq F_j$。在Sperner族中，这恰好发生在$i = j$时。因此配对$(F_i, B_i)$满足@eq:fmm-lym的假设。由$\lvert F_i \rvert + \lvert B_i \rvert = n$，这个等式变为@eq:sset-lym。D4中的证明取元素的随机顺序，而$F_i$排在$B_i$之前这个事件，就是这条顺序对应的链包含$F_i$这个事件。所以两个证明思想相同，但集合对的等号不需要公共的全集。

## 最大的Sperner族

数$\binom{n}{k}$在$k = \lfloor n/2 \rfloor$时最大。当$n$为偶数时，这是唯一取最大值的位置。当$n$为奇数时，最大值出现两次，在$k = \frac{n-1}{2}$和$k = \frac{n+1}{2}$处。两种情形下，原因都是比值$\binom{n}{k+1}/\binom{n}{k} = \frac{n-k}{k+1}$在$k < \frac{n-1}{2}$时大于1，在$k = \frac{n-1}{2}$时等于1，在$k > \frac{n-1}{2}$时小于1。

::: theorem thm:sset-sperner (Sperner（斯珀纳）)
设 $n \ge 1$，设 $\mathcal{F}$是 $[n]$的子集族。则
$$ \lvert \mathcal{F} \rvert \le \binom{n}{\lfloor n/2 \rfloor} . $$
等号成立当且仅当$\mathcal{F}$是最大的那一层：当$n$为偶数时是$\binom{[n]}{n/2}$，当$n$为奇数时是$\binom{[n]}{(n-1)/2}$或$\binom{[n]}{(n+1)/2}$。
:::

::: proof
设$N = \binom{n}{\lfloor n/2 \rfloor}$。@eq:sset-lym中的每一项至少为$1/N$，所以$\lvert \mathcal{F} \rvert / N \le 1$。这就是上界。定理中的每一层都是Sperner族，含有$N$个成员。

现在设$\lvert \mathcal{F} \rvert = N$。那么每一项都等于$1/N$，所以每个成员都位于最大的那一层。如果$n$为偶数，这样的层只有一个，而$\mathcal{F}$就是它。

设$n = 2m + 1$为奇数。成员有$m$个或$m + 1$个元素。又有@eq:sset-lym中等号成立，所以每条极大链都包含$\mathcal{F}$的一个成员。假设$\mathcal{F}$包含某个$m$元集$A$，但没有包含全部$m$元集。那么存在一个$m$元集$B \notin \mathcal{F}$。从$A$到$B$逐次换掉一个元素。途中的集合都是$m$元集，相邻两个只差一次交换。因此途中存在相邻的$A' \in \mathcal{F}$和$B' \notin \mathcal{F}$。集合$D = A' \cup B'$有$m + 1$个元素。

取经过$B'$和$D$的一个极大链。该链包含$\mathcal{F}$的一个元素。在这个链中，仅存在大小为$m$和$m + 1$的集合，分别是$B'$、$D$和$B' \notin \mathcal{F}$。所以$D \in \mathcal{F}$。但$A' \subset D$和$A' \in \mathcal{F}$，矛盾。

所以$\mathcal{F}$要么包含全部$m$元集，要么一个也不含。如果全部包含，它就不含任何$(m+1)$元集，因为每个$(m+1)$元集都含有一个$m$元集。如果一个也不含，它的$N$个成员就都是$(m+1)$元集，而这样的集合恰好有$N$个。
:::

这就是**Sperner定理**。对$n = 4$它给出第一节中的6个二元组，对$n = 5$它给出10个集合。这个界与全部$2^n$个子集相比有多大？由Stirling公式，商$\binom{n}{\lfloor n/2 \rfloor} / 2^n$在$n$很大时接近$\sqrt{2/(\pi n)}$。因此，当$n = 100$时，一个Sperner族至多有全部子集的约8%。

::: example ex:sset-mixed (含两种大小的族)
设$n = 5$，取二元组$12, 13, 14, 15$。我们加入三元组，使这个族仍是Sperner族。含元素1的三元组包含上述某个二元组。因此只有$\{2, 3, 4, 5\}$中的三元组可行，而这四个三元组都可以加入。这个族有8个成员，@eq:sset-lym中的和是$\frac{4}{10} + \frac{4}{10} = \frac{4}{5}$。

哪些链被剩下了？这些链不含这个族的任何成员。设这样的链中大小为2和3的集合为$C_2$和$C_3$。如果$1 \in C_2$，则$C_2$是四个二元组之一。如果$1 \notin C_3$，则$C_3$是四个三元组之一。所以元素1必须在第三个位置。这样的链有$4! = 24$条，占120条的五分之一。
:::

::: pitfall pit:sset-lym-converse (这个不等式不能用来检验一个族是不是Sperner族。)
LYM不等式是必要条件，它并不保证总和小的那些大小都能实现。对$n = 3$，大小$1, 2, 2$给出和$\frac{1}{3} + \frac{2}{3} = 1$。但在Sperner族中，单元素集$\{x\}$只允许一个二元组，就是不含$x$的那个。而且总和小的族也可能含有包含关系，例如$[4]$中的$\{1\}$和$\{1, 2\}$。
:::

::: check chk:sset-sperner
1. $[n]$的哪些子集能与$\emptyset$一起构成Sperner族？此时LYM不等式说明了什么？
2. 求$[7]$的Sperner子集族的最大规模。这样的族有多少个？
3. $[6]$的一个Sperner子集族中有5个大小为2的成员。由@eq:sset-lym，最多还能有多少个大小为3的成员？
:::
