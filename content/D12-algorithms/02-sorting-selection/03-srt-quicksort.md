---
title: 快速排序
---

归并排序不看键值，直接把数组从中间分成两半，分别排序，剩下的工作在合并中完成。快速排序先做主要的工作。它选一个键$x$，叫作[基准]{.idx}，把小于等于$x$的键移到数组左边，较大的键移到右边。然后分别排好这两部分，不需要合并。Hoare 在 1961 年发表了这个方法，并在 1962 年的一篇较长的论文@hoare1962中分析了它。

## 划分

::: algorithm alg:srt-partition (以最后一个键为基准进行划分)
1. 给定$lo \le hi$，令$x = a_{hi}$，再令$i = lo - 1$
2. $j = lo$到$hi - 1$
3. | 若$a_j \le x$
4. || 令$i = i + 1$，并交换$a_i$和$a_j$
5. 交换$a_{i+1}$和$a_{hi}$，并返回$q = i + 1$
:::

::: lemma lem:srt-partition (划分) {lean="none: this library has not stated the partition step as a program on an array with a count of its comparisons"}
@alg:srt-partition把$a_{lo}, \dots, a_{hi}$重新排列，恰好进行$hi - lo$次比较，并返回一个位置$q$，满足
$$
a_k \le a_q \text{ for } lo \le k < q, \qquad a_q = x, \qquad a_k > a_q \text{ for } q < k \le hi .
$$
:::

::: proof
该算法仅通过交换来改变数组，因此它对数组进行重排。第3行对每个$j$执行一次，因此共有$hi - lo$次比较。在$j$的趟开始时，保持不变的性质是：键值$a_{lo}, \dots, a_i$至多为$x$，键值$a_{i+1}, \dots, a_{j-1}$大于$x$，且$a_{hi} = x$。该性质在初始时成立，因为两个区间均为空。若$a_j > x$，则第二区间扩展了$a_j$个元素。若$a_j \le x$，则第4行将$a_j$与$a_{i+1}$（即第二区间的第一个键值，若该区间为空，则与自身）交换。因此，第一区间最多增加一个键值$x$，第二区间向右移动一位。结束时$j = hi$，第5行将$x$放置在两个区间之间。若存在较大的键值位于$i + 1$，则其将移至末尾。
:::

@fig:srt-partition展示了一次运行中的四个区域。键$a_j, \dots, a_{hi-1}$还没有看过。

::: figure fig:srt-partition {fig=d12-srt-partition width=0.75}
对$3, 9, 6, 1, 8, 2, 7, 5$以$x = 5$为基准进行划分。上面是第$j = 5$轮之前的数组：直到$i$的键都不大于$x$，从$i + 1$到$j - 1$的键较大，其余未知。下面是结果：基准在它的最终位置$q = 3$。
:::

```go file=examples/D12/sorting/sorting.go region=partition
func Partition(a []int, lo, hi int) (int, int) {
    x, i := a[hi], lo-1
    for j := lo; j < hi; j++ {
        // a[lo..i] <= x < a[i+1..j-1]
        if a[j] <= x {
            i++
            a[i], a[j] = a[j], a[i]
        }
    }
    a[i+1], a[hi] = a[hi], a[i+1]
    return i + 1, hi - lo
}
```

## 快速排序及其最坏情况

::: algorithm alg:srt-quicksort (随机化快速排序)
1. 对$a_{lo}, \dots, a_{hi}$排序：若$lo \ge hi$，则返回
2. 从$lo, \dots, hi$中均匀等概率地选取$k$，并交换$a_k$与$a_{hi}$。
3. 令$q$为@alg:srt-partition在$a_{lo}, \dots, a_{hi}$上的结果。
4. 将$a_{lo}, \dots, a_{q-1}$和$a_{q+1}, \dots, a_{hi}$用相同的方法排序。
:::

```go file=examples/D12/sorting/sorting.go region=quicksort
func Quicksort(a []int, rnd *rand.Rand) int {
    return quicksort(a, 0, len(a)-1, rnd)
}

func quicksort(a []int, lo, hi int, rnd *rand.Rand) int {
    if lo >= hi {
        return 0
    }
    k := lo + rnd.Intn(hi-lo+1)
    a[k], a[hi] = a[hi], a[k]
    q, c := Partition(a, lo, hi)
    return c + quicksort(a, lo, q-1, rnd) + quicksort(a, q+1, hi, rnd)
}
```

该方法用对长度的强归纳法可证其正确。长度为0或1的部分是有序的。否则，由@lem:srt-partition，$q$左边的每个键都不大于$a_q$，$q$右边的每个键都更大。这两部分更短，所以由归纳，第4行将它们排好序，于是整个范围就有序了。该算法不使用第二个数组，只用一个栈来保存递归调用。如果递归时先排较短的部分、用循环处理较长的部分，栈中最多有$\log_2 n$个调用。所以**快速排序**是原地排序。

每一次比较都是在枢轴与同一轮调用中的另一个关键字之间进行，且在该调用结束后，枢轴不会出现在后续任何一轮中。因此，每对关键字至多被比较一次，快速排序最多进行$\binom{n}{2} = n(n-1)/2$次比较。当每个枢轴都是其调用中最大或最小的关键字时，这个上界就会达到：此时一部分为空，另一部分包含其余所有关键字。如果没有第2行，枢轴是最后一个关键字。那么，已排序的输入会达到最坏情况，反向排序的输入也会达到最坏情况。

## 随机快速排序

第2步随机选择枢轴。这改变了我们对代价所提出的问题。对于一个固定的输入，比较次数现在是一个随机变量，我们对其在最坏输入下的期望值进行界定。**随机化算法**是做出随机选择（如同抛硬币）的算法，其在某个输入上的期望代价是这些选择的平均值（@sec:amz-expected）。随机化快速排序没有坏输入，但每个输入都有很小的概率导致一次糟糕的运行。

::: theorem thm:srt-quicksort-expected (快速排序的期望代价)
对包含$n$个不同键的每个输入，随机快速排序平均进行
$$
2(n + 1) H_n - 4n \le 2 n \ln n
$$
次比较，其中$H_n = 1 + \frac12 + \cdots + \frac1n$。
:::

::: proof
设$z_1 < z_2 < \dots < z_n$为按升序排列的键。对于$i < j$，设$X_{ij}$为事件$z_i$与$z_j$被比较的指示变量。每一对至多比较一次，因此比较的总次数为$X = \sum_{i < j} X_{ij}$。

固定$i < j$，令$Z_{ij} = \{z_i, z_{i+1}, \dots, z_j\}$。在$Z_{ij}$中的某个键成为枢轴之前，$Z_{ij}$中的键始终留在同一个调用中。每个不在$Z_{ij}$中的枢轴要么比$Z_{ij}$中所有键都大，要么比它们都小。考虑第一个枢轴落在$Z_{ij}$中的调用。该调用包含$Z_{ij}$的全部$j - i + 1$个键，并以相同的概率选其中每个键为枢轴。所以，已知枢轴在$Z_{ij}$中，$Z_{ij}$中每个键成为该枢轴的概率为$1/(j - i + 1)$。如果枢轴是$z_i$或$z_j$，这两个键就在这个调用中被比较。如果枢轴是它们之间的某个键，它们就分到不同部分，永不被比较。所以
$$
\mathbb{P}(X_{ij} = 1) = \frac{2}{j - i + 1} .
$$
由期望的线性性质（@thm:linearity-expectation-finite），令$k = j - i + 1$，
$$
\mathbb{E}[X] = \sum_{i < j} \frac{2}{j - i + 1} = \sum_{k=2}^{n} (n - k + 1) \frac{2}{k} = 2(n + 1) \sum_{k=2}^{n} \frac1k - 2(n - 1) = 2(n + 1) H_n - 4n ,
$$
因为对每个$k$，都有$n - k + 1$对满足$j - i + 1 = k$。由@prop:harmonic-log，$H_n \le 1 + \ln n$，所以当$n \ge 1$时$\mathbb{E}[X] \le 2n \ln n + 2 \ln n + 2 - 2n \le 2n \ln n$。
:::

::: lean thm:srt-quicksort-expected
:::

证明从未使用输入的顺序，只用了随机选取的基准值，因此该界限对每个输入都成立。@fig:srt-quicksort-pairs展示了$n = 10$时的概率。在排序顺序中相邻的键总是被比较，而$z_1$和$z_{10}$只有在它们是十个键中最早被选为基准的那个时才会被比较。

::: figure fig:srt-quicksort-pairs {fig=d12-srt-quicksort-pairs width=0.6}
按照第$i$行第$j$列单元格的颜色深浅，可以读出随机快速排序比较十个键中第$i$个和第$j$个最小键的概率$2/(j - i + 1)$。紧挨对角线的单元格是1，同一条对角线上的概率相同。45个概率之和为$2 \cdot 11 \cdot H_{10} - 40 \approx 24.44$。
:::

由于$\ln n = \ln 2 \cdot \log_2 n$，平均值约为$2 \ln 2 \cdot n \log_2 n \approx 1.39 \, n \log_2 n$。这比下一节中大$n$时的下限高出39%。项$-4n$在@fig:srt-opening的规模下使差距变小。快速排序的变体仍被实际应用，例如在Go库的排序中。分区的内循环很短，并且按顺序读取数组，这符合机器的缓存特性。

同一个数值是快速排序在平均情况下的代价（@def:amz-average-case），其中以最后一个键作为枢轴，且输入是均匀随机排列的。此时枢轴是一个均匀随机的键。两部分再次处于均匀随机的顺序中，因为划分过程仅根据键相对于$x$的大小关系来处理它们。随机输入与随机枢轴具有相同的期望值。但只有随机枢轴为每个输入提供了界限，正如@pit:srt-random-input所警示的那样。

::: pitfall pit:srt-equal-keys (许多相等的键)
@thm:srt-quicksort-expected假设键互不相同。如果$n$个键全部相等，那么无论选择哪个枢轴，@alg:srt-partition都会把每个键放入左半部分，快速排序都会进行$n(n-1)/2$次比较。解决方法是把区间分成三部分：小于$x$的键、等于$x$的键、大于$x$的键，就像@alg:amz-dutch-flag中的荷兰国旗分区那样。这样相等的键在一次划分后就处理完了。
:::

::: check chk:srt-quicksort
1. 以$4, 8, 1, 6, 3, 7, 2, 5$的最后一个关键字为中心进行划分。$q$是什么？
2. 对$n = 2$和$n = 3$计算$2(n + 1) H_n - 4n$，并用枢轴的所有顺序验证这些值。
3. 随机快速排序比较$n$个元素中最小和最大的元素的概率是多少？
:::
