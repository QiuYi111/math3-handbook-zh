---
title: 有 t 个公共元素的族
---

## 用核代替太阳花

太阳花也是一种工具。如果一个族有一个花瓣很多的太阳花，那么一个小集合无法与所有花瓣相交。因此，小集合只接触到核，我们可以把所有花瓣替换成核。

::: lemma lem:sunf-kernel (小集合漏掉一个花瓣)
设$B_1, \dots, B_s$是一个有$s \ge 2$个花瓣、核为$K$的太阳花，设$C$是点数少于$s$的集合。则对某个$i$，有$C \cap B_i = C \cap K$。
:::

::: proof
花瓣$B_i \setminus K$两两不相交，因此$C$中的每个点至多属于其中一个花瓣。由于$\lvert C \rvert < s$，某个花瓣不包含$C$中的任何点。
:::

如果族中任意两个成员至少有$t$个公共点，就称这个族是*$t$-相交*的。我们要求$[n]$中所有$t$-相交的$k$元族里最大的一类。一个候选是*星形族*：所有包含一个固定$t$元集的$k$元集。它有$\binom{n-t}{k-t}$个成员。当$n$较大时，没有比它更大的族。在定理中，$n$至少等于下面的显式数值
$$ n_0(k, t) = t + 1 + (k - t) \, S , \qquad S = \sum_{j=t+1}^{k} j! \, k^j . $$ {#eq:sunf-n-zero}

::: theorem thm:sunf-t-intersecting (任意两个成员有 t 个公共点)
设$1 \le t \le k$和$n \ge n_0(k, t)$。设$\mathcal{F}$是$[n]$中由$k$元集组成的$t$-相交族。则
$$ \lvert \mathcal{F} \rvert \le \binom{n - t}{k - t} , $$
且等号仅在$\mathcal{F}$是由$[n]$中所有包含一个固定$t$元集的$k$元集组成的族时成立。
:::

::: proof
思路：用一个小族$\mathcal{B}$来刻画$\mathcal{F}$。只要$\mathcal{B}$中有一个$k + 1$瓣太阳花，就把这些花瓣替换成它的核。最后，$\mathcal{B}$的大小可以只用$k$来界定，然后我们统计$\mathcal{F}$中包含$\mathcal{B}$中某个集合的成员数。

可以假设$\mathcal{F}$非空。称点集不超过$k$个的族$\mathcal{B}$为*基*，如果

- $\mathcal{F}$中的每个成员都包含$\mathcal{B}$中的一个成员，并且
- 对所有$B, B' \in \mathcal{B}$，有$\lvert B \cap B' \rvert \ge t$，其中允许$B = B'$。

第二个条件说明，对于$B = B'$而言，每个基中的元素至少包含$t$个点。家族$\mathcal{F}$是一个基，因为$k \ge t$。

*第1步，替换。* 设基$\mathcal{B}$包含一个太阳花$B_1, \dots, B_{k+1}$，其核为$K$。把这$k + 1$个集合从$\mathcal{B}$中删去，加入$K$。新族仍是基。$\mathcal{F}$中包含$B_i$的成员也包含$K$。因此有$\lvert K \rvert = \lvert B_1 \cap B_2 \rvert \ge t$。设$C$是另一个成员。它至多有$k$个点，所以由@lem:sunf-kernel，对某个$i$有$C \cap K = C \cap B_i$。因此$\lvert C \cap K \rvert \ge t$。

新基的成员更少，因为$k + 1 \ge 2$个集合最多被一个集合替代。经过有限步后，我们得到一个不含$k + 1$瓣太阳花的基$\mathcal{B}$。由定理@thm:kkc-erdos-rado（取$r = k + 1$），对每个$j$，该基至多有$j! \, k^j$个大小为$j$的成员。

*第2步，含$t$个点的基元素。* 假设某个$D \in \mathcal{B}$有$t$个点。每个$B \in \mathcal{B}$都满足$\lvert B \cap D \rvert \ge t$，所以$D \subseteq B$。于是$\mathcal{F}$的每个成员都包含$D$。所以$\mathcal{F}$是$D$的星形的一部分，定理成立，并且只有在整个星形时等号成立。

*第3步，所有基元素都更大。* 现在设$\mathcal{B}$的每个成员至少$t + 1$个点。则$k > t$，因为$\mathcal{B}$非空。一个$j$元集包含在$[n]$的$k$元集之中，这样的集合有$\binom{n-j}{k-j}$个。这个数不随$j$增大，因为$\binom{n-j-1}{k-j-1} = \frac{k-j}{n-j} \binom{n-j}{k-j}$。所以
$$ \lvert \mathcal{F} \rvert \le \sum_{j=t+1}^{k} j! \, k^j \binom{n-j}{k-j} \le S \binom{n-t-1}{k-t-1} = \frac{(k-t) \, S}{n - t} \binom{n-t}{k-t} . $$
由@eq:sunf-n-zero，$n - t > (k-t) S$。因此$\lvert \mathcal{F} \rvert < \binom{n-t}{k-t}$。
:::

用核替换太阳花的方法称为**delta-system 方法**，因为太阳花也称为 delta-system。它把大基础集上的族转化为一个基，基的大小只依赖于$k$。@fig:sunf-kernel显示了两种情形的最后一步。

::: figure fig:sunf-kernel {fig=d7-sunf-kernel width=1}
$k = 3$和$t = 1$时证明的结尾。(a) 基包含集合$\{1\}$，$\mathcal{F}$的所有成员都经过点1，这样的成员大约有$\frac{n^2}{2}$个。(b) 基为$12$、$13$、$23$。每个成员包含其中一对点和另一个点，所以至多有$3(n - 2)$个。
:::

情形$k = t$已包含在定理中。两个不同的$k$元集不能有$k$个公共点，所以$\mathcal{F}$至多有一个成员，而这个成员是含$k$个点的集合的星形。

::: example ex:sunf-base (两种大小)
设$k = 3$和$t = 1$，设$\mathcal{F}$是$[n]$中所有至少含$\{1, 2, 3\}$中两个点的三元组组成的族。任意两个成员都相交。族$\{12, 13, 23\}$是一个基，并且不含$4$瓣太阳花。没有一个点属于所有成员。成员数为$3(n - 3) + 1$。它随$n$增长，而一个点的星形有$\binom{n-1}{2}$个成员，随$\frac{n^2}{2}$增长。当$n = 10$时，这两个数分别是22和36。
:::

::: pitfall pit:sunf-petals (为什么是 k+1 个花瓣，而不是 k 个)
只有$k$个花瓣时替换可能失败。设$k = 2$和$t = 1$，看基$12$、$13$、$23$。集合$12$和$13$构成一个有2个花瓣、核为$\{1\}$的太阳花。把它们换成$\{1\}$后，新族包含$\{1\}$和$\{2, 3\}$，它们不相交。集合$C = \{2, 3\}$有$k$个点，并且与每个花瓣相交；花瓣共$k$个。
:::

## n 至少要多大？

数$n_0(k, t)$远非最佳。当$k = 2$和$t = 1$时，有$S = 2! \cdot 2^2 = 8$和$n_0 = 1 + 1 + 1 \cdot 8 = 10$。实际上，当$n = 4$时界限成立。当$n = 3$时，三角形的三条边太多了，因为星形只有两条边。当$n = 4$时，三角形和星形都有三条边，所以从$n = 5$起只有星形达到界限。当$k = 3$和$t = 1$时，有$S = 2! \cdot 3^2 + 3! \cdot 3^3 = 180$和$n_0 = 2 + 2 \cdot 180 = 362$，而 Erdős、Ko 和 Rado 的定理（@thm:sset-ekr）只需$n \ge 6$就能得到这个界限。一般地，@thm:sset-ahlswede-khachatrian对所有$n$给出最大值。当$t < k < n$时，恰好是在$n \ge (t+1)(k-t+1)$时，星形最大。

但该方法对许多其他条件也适用，而这些条件还没有类似的精确定理。P. Frankl 和 Z. Füredi 把它用于禁止某一种交集大小的族。

::: theorem thm:sunf-frankl-furedi (Frankl 和 Füredi 的定理（不加证明）)
设$l \ge 0$和$k \ge 2l + 2$。存在一个数$n_1(k)$，具有如下性质：设$n \ge n_1(k)$，设$\mathcal{F}$是$[n]$中的$k$元集族，使得任意两个不同的成员不恰好有$l$个公共点。则$\lvert \mathcal{F} \rvert \le \binom{n-l-1}{k-l-1}$[@franklfuredi1985]。
:::

含$l + 1$个点的集合的星形表明该界限是最优的。定理中的族里，两个成员可以只有少于$l$个公共点。所以这个条件允许的情况比$(l+1)$-相交族多得多，但当$n$较大时，最大值相同。

::: check chk:sunf-delta-systems
1. 计算$n_0(3, 2)$。
2. 设$k = 2$，$t = 1$，设$\mathcal{F}$是以$\{1, x\}$（其中$2 \le x \le 10$）为成员的配对族。说明第一次替换是什么。证明是在第2步结束，还是在第3步结束？
3. @thm:sunf-t-intersecting的证明在哪里用到了基的成员至多有$k$个点这一点？
:::
