---
title: 模式及其递归树
---

分治算法分三步。先把输入分成更小的部分，再递归调用自身求解每一部分，最后把各部分的答案合并成输入的答案。小输入直接求解。归并排序（@alg:merge-sort）把数组分成两半，分别排序，再合并两个已排序的半部分。本节把这类算法的调用画成树，从树读出运行时间，并用归并排序来统计逆序数。

## 递归树

设一个算法在规模为$n$的输入上，调用规模为$n_1, \dots, n_a$的子问题，再做$f(n)$步来划分和合并。它的最坏情况代价满足递推关系
$$
T(n) = T(n_1) + \dots + T(n_a) + f(n) ,
$$
小规模时$T(n) = \Theta(1)$。这棵树说明了递推式中的代价来自哪里。

::: definition def:dac-recursion-tree (递归树)
上述递推式在规模$n$时的**递归树**，是一棵节点用规模标记的有根树。根节点的规模是$n$。规模为$m$且不是小规模的节点，对$m_1, \dots, m_a$的每个调用各有一个孩子，规模依次为$m$；小规模节点是叶节点。规模为$m$的节点代价是$f(m)$，叶节点的代价是$T(m)$。
:::

::: lean def:dac-recursion-tree
:::

对$n$做强归纳可知，$T(n)$是树中所有节点代价之和。根的树就是根加上各棵子树，各节点代价相加的方式与递推式相同。最好逐层求和。第$j$层由深度为$j$的节点组成，层和就是这些节点代价之和。

设$T(n) = aT(n/b) + f(n)$且$n = b^k$。当$j < k$时，第$j$层有$a^j$个大小为$n/b^j$的节点；第$k$层有$a^k$个叶节点。层和分别是$a^j f(n/b^j)$和$a^k T(1)$。对@fig:dac-opening中的递推式$T(n) = 3T(n/2) + n$，层和是$3^j \cdot n/2^j = (\frac32)^j n$。层和构成公比为$\frac32$的等比数列，所以最后一层占主导，从而$T(n) = \Theta(3^k) = \Theta(n^{\log_2 3})$。

D1（@thm:master-theorem）的主定理就是这样求解$T(n) = aT(n/b) + cn^d$的。层和为$c n^d r^j$，其中$r = a/b^d$如@eq:asy-master-sum所示。若$r < 1$，层和按几何级数递减，根节点占主导：$T(n) = \Theta(n^d)$。若$r = 1$，全部$\log_b n$层做同样的工作：$T(n) = \Theta(n^d \log n)$。若$r > 1$，层和按几何级数递增，叶节点占主导：$T(n) = \Theta(n^{\log_b a})$。没有定理适用时，递归树很有用。它给出猜测，再用归纳法证明这个猜测。

## 计算逆序数

序列$a_1, \dots, a_n$的一个逆序是满足$i < j$且$a_i > a_j$的一对（@def:srt-inversion）。两组偏好列表（例如对同一组电影的两种排名）可以这样比较：按其中一种排名排列另一种，数出逆序的个数。逐一检查所有对需要$\Theta(n^2)$步。归并排序用$O(n \log n)$步数出它们。

把序列分成左半$L$和右半$R$。一个逆序可能两项都在$L$，都在$R$，或各在一半。递归调用统计前两种。第三种在合并时统计。合并把$R$中的元素$y$移出时，仍在$L$中等待的元素恰好是$L$中大于$y$的元素。所以$y$和它们各自构成一个逆序。

::: algorithm alg:dac-count-inversions (计算逆序数)
1. 给定一个数组$a_1, \dots, a_n$；该算法对其进行排序并返回其逆序对的数量。
2. 如果 $n \le 1$，返回 0
3. 令$m = \lfloor n/2 \rfloor$，$L = a_1, \dots, a_m$和$R = a_{m+1}, \dots, a_n$
4. 令$c$为$L$和$R$的计数之和，并排序这两个半部分
5. 合并$L$和$R$为$a$，两项相等时取$L$的项
6. | 每当$R$的一个元素在$L$仍有$t$个元素等待时移出，把$t$加到$c$上
7. 返回 $c$
:::

```go file=examples/D12/divide/inversions.go region=count-inversions
func CountInversions(a []int) int {
    if len(a) < 2 {
        return 0
    }
    m := len(a) / 2
    left, right := slices.Clone(a[:m]), slices.Clone(a[m:])
    c := CountInversions(left) + CountInversions(right)
    i, j := 0, 0
    for k := range a {
        if j == len(right) || (i < len(left) && left[i] <= right[j]) {
            a[k] = left[i]
            i++
        } else {
            // right[j] is less than the len(left)-i keys left[i:]
            a[k] = right[j]
            j++
            c += len(left) - i
        }
    }
    return c
}
```

::: proposition prop:dac-inversions (归并排序中的逆序数) {lean="none: this library has not stated merge sort with a count of the inversions as a program with a count of its steps"}
@alg:dac-count-inversions返回输入的逆序数，并且用$O(n \log n)$步把它排好序。
:::

::: proof
对$n$做强归纳。当$n \le 1$时没有逆序。否则，由归纳假设，递归调用返回$L$内部和$R$内部的逆序，并使两半都有序。设$x$在$L$中、$y$在$R$中，它们是逆序当且仅当$x > y$。若$x \le y$，第 5 行会先取$y$再取$x$，因此当$y$移出时$x$仍在等待，这恰好发生在$x > y$时。所以第 6 行把每个这样的对恰好加一次，而且排序不改变跨两半的对。各步满足$T(n) = T(\lfloor n/2 \rfloor) + T(\lceil n/2 \rceil) + \Theta(n)$，与归并排序相同，所以由@prop:asy-merge-cost得$T(n) = O(n \log n)$。
:::

对$2, 4, 1, 3, 5$，两半是$2, 4$和$1, 3, 5$，各半内部都没有逆序。合并时移出 1，2 和 4 在等待；移出 3，4 在等待。所以计数为 3：这些对是$(2, 1)$、$(4, 1)$和$(4, 3)$。

::: check chk:dac-pattern
1. 写出$T(n) = 2T(n/2) + n^2$在$n = 2^k$时的各层和，哪一层占主导？
2. $T(n) = 4T(n/2) + n$在$n = 2^k$时的递归树有多少个叶节点？
3. 在$3, 1, 2$上运行@alg:dac-count-inversions。当$R$的每个元素移出时，哪些元素在等待？
:::
