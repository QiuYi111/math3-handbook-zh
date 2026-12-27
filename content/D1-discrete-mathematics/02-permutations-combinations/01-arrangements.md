---
title: 排列
---

排列是把一些物体排成一行。同一组物体，顺序不同就算不同的排列。开幕式的领奖台是 8 名跑步运动员中 3 名的排列。本节用第一章的乘法原理来数排列，并给出一个列出所有排列的程序。

## 排列与下降阶乘

::: definition def:permutation (排列)
设$A$是一个有限集合。$A$的一个**排列**是从$A$到$A$的双射。当$A = [n]$时，我们把排列$\sigma$写成词$\sigma(1)\sigma(2)\cdots\sigma(n)$，它恰好包含$[n]$中的每个元素一次。更一般地，设$0 \le k \le \lvert A \rvert$。$A$的一个$k$-排列是字母表$A$上长度为$k$的词，它的$k$个字母互不相同。
:::

::: lean def:permutation
:::

$[3]$的排列是六个词：123、132、213、231、312 和 321。它们是@fig:permutations-tree的叶子，其中$a, b, c$分别对应$1, 2, 3$。词 121 是字母表$[3]$上长度为 3 的词，但不是排列：字母 1 出现了两次，字母 3 一次也没出现。根据第一章中词与函数之间的双射，一个$k$-排列就是一个从$[k]$到$A$的单射函数。

::: definition def:falling-factorial (下降幂)
对于整数 $n$ 和 $k \ge 0$，**下降阶乘**是
$$ n^{\underline{k}} = n (n - 1) (n - 2) \cdots (n - k + 1) , $$
这是$k$个因数的乘积，第一个因数是$n$，之后每个因数比前一个少 1。当$k = 0$时，这个乘积是空的，于是$n^{\underline{0}} = 1$。
:::

::: lean def:falling-factorial
:::

例如，$8^{\underline{3}} = 8 \cdot 7 \cdot 6 = 336$，$5^{\underline{5}} = 120$，$3^{\underline{5}} = 3 \cdot 2 \cdot 1 \cdot 0 \cdot (-1) = 0$。一般地，$n^{\underline{n}} = n!$；当$0 \le n < k$时，$n^{\underline{k}} = 0$，因为此时有一个因式是 0。指数下加横线的记法出自[@graham1994]；其他书写作$(n)_k$或$P(n, k)$。

::: theorem thm:count-injections (计数单射函数)
设$A$和$B$是有限集合，$\lvert A \rvert = k$，$\lvert B \rvert = n$。从$A$到$B$的单射函数有$n^{\underline{k}}$个。特别地，$B$有$n^{\underline{k}}$个长度为$k$的排列。
:::

::: proof
把$A$的元素记为$a_1, \dots, a_k$。如@thm:count-functions的证明中所述，函数$f$就是列表$(f(a_1), \dots, f(a_k))$，而$f$是单射，当且仅当列表中各项互不相同。从左到右依次选各项。选定$i - 1$个不同的项之后，第$f(a_i)$项可以是$B$中除这$i - 1$项之外的任一元素，所以无论前面的项怎么选，它都有$n - (i - 1)$种选择。若$k \le n$，上述各数都至少为 1，由乘法原理（@thm:product-rule）得到$n (n - 1) \cdots (n - k + 1) = n^{\underline{k}}$个列表。若$k > n$，则第$n + 1$步没有任何选择，计数为 0，这也等于$n^{\underline{k}}$。
:::

::: lean thm:count-injections
:::

$k > n$的情形说明：不存在从较大的有限集到较小的有限集的单射。这就是第四章要讲的抽屉原理，这里以计数为 0 的形式出现。

::: theorem thm:count-permutations (排列计数)
含$n$个元素的有限集合恰好有$n!$个排列。
:::

::: proof
设$\lvert A \rvert = n$。从$A$到$A$的双射是单射，所以由@thm:count-injections，这样的双射至多有$n^{\underline{n}} = n!$个。反过来，设$f \colon A \to A$是单射。那么$f$是从$A$到它的像$f(A)$的双射，所以由@prop:cnt-same-size，$\lvert f(A) \rvert = n$。集合$f(A)$与$A \setminus f(A)$不相交，它们的并是$A$，所以由和法则，$\lvert A \setminus f(A) \rvert = n - n = 0$。因此$f(A) = A$，从而$f$是满射。所以$A$的排列恰好是从$A$到$A$的单射，共有$n!$个。
:::

::: lean thm:count-permutations
:::

::: example ex:sel-podium (领奖台与排成一行)
开幕颁奖台是指从集合{金牌，银牌，铜牌}到8名选手的单射，因此有$8^{\underline{3}} = 336$种颁奖台组合。如果无并列，选手们冲过终点线有$8! = 40\,320$种顺序。5个孩子站成一排拍照，相当于这5个孩子的一个排列，因此有$5! = 120$种站法。
:::

::: example ex:sel-distinct-letters (由不同字母组成的词)
单词 MATHS 有 5 个不同的字母，因此它有 $5! = 120$ 个排列，包括自身。长度为 3、由 26 个字母中的三个不同字母组成的单词共有 $26^{\underline{3}} = 15\,600$ 个，其中不包含数字的 @ex:cnt-plates 个。
:::

这些数字$n!$增长极快：$10! = 3\,628\,800$，而$20!$大约是$2.4 \cdot 10^{18}$。一个尝试排列20个物体的程序，若每秒处理十亿种排列，需运行约77年。一个计数能提前告诉我们，是否可能对所有情况逐一搜索。

::: pitfall pit:sel-repetition (有放回或无放回)
“由$n$个字母组成、长度为$k$的词”与“从$n$个中取出$k$个的排列”听起来相似，但并不相同。前者允许字母重复，计数为$n^k$；后者不允许字母重复，计数为$n^{\underline{k}}$。当$n = 26$且$k = 3$时，两者的计数分别为17,576和15,600。在相乘之前，先问问：已经用过的选项允许再次使用吗？
:::

## 列出排列

字典序是像字典一样比较两个词：在它们首次不同的位置上，字母较小的词排在前面。@fig:permutations-tree的叶子按此顺序排列。要按此顺序列出$[n]$的所有排列，从$12 \cdots n$开始，通过以下规则从每一个排列过渡到下一个排列。

::: algorithm alg:next-permutation (字典序中的下一个排列)
输入：一个排列$a_1 a_2 \cdots a_n$。

1. 找出满足$a_i < a_{i+1}$的最大的索引$i$。如果不存在，该排列就是$n \cdots 21$，即最后一个排列：停止。
2. 求最大的 $j$，满足 $a_j > a_i$。
3. 交换 $a_i$ 和 $a_j$。
4. 将$a_{i+1}, \dots, a_n$的顺序反转。
:::

::: lean alg:next-permutation
:::

对于 2431，第1步找出$i = 1$，因为$2 < 4$，而尾部 431 递减。第2步找出$a_3 = 3$，它是尾部中大于 2 的最后一个数字。交换后得到 3421，再把尾部反序得到 3124。在字典序中，没有排列位于 2431 和 3124 之间：以 2 开头的排列中最大的是 2431，而以 3 开头的排列中最小的是 3124。

这个例子的论证说明，该规则对每个排列都成立。尾部$a_{i+1} \cdots a_n$递减，因此它是这些字母能组成的最大排列，而开头$a_1 \cdots a_i$必须改变。最小的改变是：把尾部中下一个更大的字母放到第$i$位，再把其余字母按递增顺序排列，得到最小排列。交换$a_i$与$a_j$后，尾部仍然递减，因此把尾部反序后就变成递增。

```go file=examples/D1/permutations/permutations.go region=next
n := len(a)
i := n - 2
for i >= 0 && a[i] >= a[i+1] { // find the last ascent a[i] < a[i+1]
    i--
}
if i < 0 {
    return false // a is decreasing: the last permutation
}
j := n - 1
for a[j] <= a[i] { // the rightmost entry larger than a[i]
    j--
}
a[i], a[j] = a[j], a[i]
for l, r := i+1, n-1; l < r; l, r = l+1, r-1 { // reverse the tail
    a[l], a[r] = a[r], a[l]
}
return true
```

`examples/D1/permutations`中的检验会检查每个$n \le 7$的列表是否都有$n!$项，并且这些项互不相同、按递增顺序排列。同一个程序包还提供Heap算法@heap1963，它生成的排列中，每个排列都由前一个排列交换两个元素得到。它还按字典序列出$[n]$的所有$k$元子集。@knuth2011第7.2.1.2节研究了这些方法以及许多其他方法。

::: check chk:sel-arrangements
1. 一个由10名成员组成的俱乐部有多少种方式选出一名主席和一名秘书，且两人必须不同？
2. 计算 $6^{\underline{3}}$ 和 $7!/4!$。每个分别表示什么？
3. 在字典序中，哪个排列紧跟在 1432 之后？
:::
