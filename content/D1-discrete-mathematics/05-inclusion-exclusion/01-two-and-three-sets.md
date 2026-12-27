---
title: 两集合与三集合
---

第一章的求和法则用于计算不相交集合的并集：$A \cap B = \varnothing$时，$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert$。当集合有重叠时，和$\lvert A \rvert + \lvert B \rvert$会把$A \cap B$中的每个元素数两次，一次在$A$中，一次在$B$中。本节先修正两个集合的求和，再修正三个集合的求和。

## 两个集合

::: proposition prop:ie-two-sets (两个集合)
设$A$和$B$为有限集合。则
$$ \lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert . $$ {#eq:ie-two}
:::

::: proof
并集$A \cup B$是$A$与$B \setminus A$的不相交并。由@thm:sum-rule，有$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \setminus A \rvert$。集合$B$是$B \setminus A$与$A \cap B$的不相交并，所以$\lvert B \rvert = \lvert B \setminus A \rvert + \lvert A \cap B \rvert$。将第二个等式中的$\lvert B \setminus A \rvert$代入第一个等式。
:::

::: lean prop:ie-two-sets
:::

常常问题会要求找出两个集合之外的元素。设$U$为一个有限集合，包含$A$和$B$；我们称它为全集。属于$U$但不属于$A$也不属于$B$的元素构成$A \cup B$在$U$中的补集，因此它们的个数是
$$ \lvert U \rvert - \lvert A \rvert - \lvert B \rvert + \lvert A \cap B \rvert . $$ {#eq:ie-two-none}
在@fig:ie-venn-two所示的班级中，这个数是$30 - 18 - 15 + 8 = 5$。

::: example ex:ie-two-or-three (能被2或3整除)
在$1, 2, \dots, 100$中有多少个数能被2或3整除？对正整数$d$，$[N]$中$d$的倍数是$d, 2d, \dots, qd$，其中$qd \le N < (q + 1) d$，因此共有$\lfloor N / d \rfloor$个，这里$\lfloor x \rfloor$表示不超过$x$的最大整数。设$A$为$[100]$中2的倍数的集合，$B$为3的倍数的集合。一个数属于$A \cap B$，当且仅当2和3都能整除它，也就是6能整除它。所以
$$ \lvert A \cup B \rvert = \lfloor 100/2 \rfloor + \lfloor 100/3 \rfloor - \lfloor 100/6 \rfloor = 50 + 33 - 16 = 67 , $$
而能被2和3都整除的数是$100 - 67 = 33$个。
:::

## 三个集合

对三个集合$A$、$B$、$C$，和$\lvert A \rvert + \lvert B \rvert + \lvert C \rvert$把恰好属于两个集合的元素计两次，把同时属于三个集合的元素计三次。减去三个两两交集，修正了前一类元素，但把后一类元素减了三次，因此还要把它再加回来一次。

::: proposition prop:ie-three-sets (三个集合)
设$A$、$B$和$C$为有限集合。则
$$ \lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert . $$ {#eq:ie-three}
:::

::: proof
将@eq:ie-two应用于两个集合$A \cup B$和$C$：
$$ \lvert A \cup B \cup C \rvert = \lvert A \cup B \rvert + \lvert C \rvert - \lvert (A \cup B) \cap C \rvert . $$
第一项由@eq:ie-two得到$\lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$。交集$(A \cup B) \cap C$是$A \cap C$与$B \cap C$的并集，而这两个集合的交集是$A \cap B \cap C$。所以由@eq:ie-two得到$\lvert (A \cup B) \cap C \rvert = \lvert A \cap C \rvert + \lvert B \cap C \rvert - \lvert A \cap B \cap C \rvert$。将两个结果合并。
:::

::: lean prop:ie-three-sets
:::

第二种证明考察图中的区域，如@fig:ie-venn-three所示。$A \cup B \cup C$中的每一个元素恰好位于七个区域中的一个，而@eq:ie-three右边的式子对每个区域中的元素恰好计数一次。

::: figure fig:ie-venn-three {fig=d1-venn-three width=0.7}
三个集合的七个区域，以及@eq:ie-three右边对每个区域中的元素计数的次数。元素属于一个集合时计数一次；属于两个集合时，被单个集合计数两次，被成对的交集计数一次；属于全部三个集合时，先计数三次，然后减去三次，最后再加上一次。
:::

::: example ex:ie-none-of-three (2、3、5 都不整除)
有多少个数$1, \dots, 100$不能被2、3和5中的任何一个整除？设$A$、$B$、$C$分别为$[100]$中2、3和5的倍数。能被两个质数整除的数也能被它们的乘积整除，因此两两交集分别是6、10和15的倍数，三者交集是30的倍数。由@eq:ie-three得，
$$ \lvert A \cup B \cup C \rvert = (50 + 33 + 20) - (16 + 10 + 6) + 3 = 74 , $$
且能被这三个数中任何一个整除的数有$100 - 74 = 26$个。
:::

::: pitfall pit:ie-intersections (仔细计算交集)
4 和 6 的公倍数是 12 的倍数，12 是最小公倍数，而不是$4 \cdot 6 = 24$的倍数。例如，12 同时是 4 和 6 的倍数。在@ex:ie-none-of-three中，2、3 和 5 的乘积成立，因为它们没有公因数。一般情况下，写出交集中元素必须满足的条件，并直接计算该集合的大小。
:::

::: check chk:ie-two-three
1. 在一组 40 人中，25 人喜欢茶，20 人喜欢咖啡，10 人两者都喜欢。有多少人两者都不喜欢？
2. 有多少个数$1, \dots, 60$能被 4 或 6 整除？
3. 三个集合都满足$\lvert A \rvert = \lvert B \rvert = \lvert C \rvert = 10$，每两个集合的交集有 4 个元素，且$\lvert A \cap B \cap C \rvert = 2$。求$\lvert A \cup B \cup C \rvert$。
:::
