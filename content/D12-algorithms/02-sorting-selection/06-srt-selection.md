---
title: 选择
---

求$n$个键的中位数，可以将其排序后取中间那个，共需$O(n \log n)$步。选择算法不需要完整的排序列表，且耗时更少。使用随机基准值时，平均需要$O(n)$步，若精心选择基准值，则最坏情况下需要$O(n)$步。

::: definition def:srt-order-statistic (顺序统计量)
设$a_1, \dots, a_n$为关键字，设$b_1 \le b_2 \le \dots \le b_n$为这些关键字的有序排列。对于$1 \le k \le n$，关键字$b_k$是**顺序统计量**，其秩为$k$，即第$k$小的关键字。最小值的秩为1，最大值的秩为$n$，下中位数的秩为$\lceil n/2 \rceil$。选择问题是在给定关键字和$k$的情况下求$b_k$。
:::

::: lean def:srt-order-statistic
:::

## 最小值与最大值

一次扫描始终保存迄今为止的最小键，可经过$n - 1$次比较找出最小值。没有任何比较方法能更优。除最小值外的每个键都必须输掉一次比较，否则该方法无法区分它与最小值，而每次比较只有一个输方。要同时找出最小值和最大值，两次扫描共需$2n - 3$次比较。将键成对处理效果更佳：先比较每对中的两个键，然后将较小的键与当前最小值比较，较大的键与当前最大值比较。

```go file=examples/D12/sorting/sorting.go region=min-max
func MinMax(a []int) (lo, hi, c int) {
    n, i := len(a), 0
    if n%2 == 1 {
        lo, hi, i = a[0], a[0], 1
    } else {
        c++
        lo, hi, i = min(a[0], a[1]), max(a[0], a[1]), 2
    }
    for ; i+1 < n; i += 2 {
        x, y := a[i], a[i+1]
        c += 3
        if x > y {
            x, y = y, x
        }
        lo, hi = min(lo, x), max(hi, y)
    }
    return lo, hi, c
}
```

::: proposition prop:srt-min-max (最小值与最大值) {lean="none: the lower bound is an adversary argument on the comparisons of an algorithm, and this library has no model of such algorithms yet"}
$n \ge 2$个键的最小值和最大值可以一起通过$\lceil 3n/2 \rceil - 2$次比较找到，且没有任何比较方法能在最坏情况下少于这次数。
:::

::: proof
上述配对方法所进行的比较次数为@exr:srt-min-max。对于下界，为每个关键字赋予一个状态。若关键字尚未进行比较，则其状态为N；若它已赢得所有比较，则其状态为W；若它已输掉所有比较，则其状态为L；若它既赢又输，则其状态为WL。最后，除最大值外的所有关键字都处于输的状态，除最小值外的所有关键字都处于赢的状态。因此，除了两个关键字外，其余所有关键字均处于WL状态。

对状态为 N 的键计 2 个单位，对状态为 W 或 L 的键计 1 个单位，对状态为 WL 的键计 0 个单位。计数从$2n$开始，最多达到 2，因此比较必须至少移除$2n - 2$个单位。对手的回答方式是：除非两个键都处于状态 N，否则每次比较最多只移除一个单位。从未输过的键可能比其他所有键的值都大，而早期的答案仍然成立。同样地，从未赢过的键可能获得更小的值。因此，当一个键从未输过，另一个键从未赢过时，对手会说前者获胜。此时，状态为 N 的键转为 W 或 L，状态为 W 的键保持在 W，状态为 L 的键保持在 L。在其他情况下，两个键都处于 W，或都处于 L，或其中一个处于 WL。此时，对手首先将处于状态 N、W 或 L 的键之一的值调整到所有其他值之上或之下（在允许范围内），然后给出该值。这样的比较最多移除一个单位。每一对状态为 N 的键之间的比较移除 2 个单位，这样的比较最多有$\lfloor n/2 \rfloor$次，因为每次使用两个处于状态 N 的键。因此，比较的总次数至少为
$$
\lfloor n/2 \rfloor + (2n - 2 - 2 \lfloor n/2 \rfloor) = 2n - 2 - \lfloor n/2 \rfloor = \lceil 3n/2 \rceil - 2 .
$$
:::

该证明归功于波尔[@pohl1972]。它是一种对抗性论证，类似于@prop:srt-merge-lower-bound，并通过计算每个答案所能提供的信息单位来进行分析。

## 随机选择

快速排序用一个基准值进行分区，并对两部分分别排序。为了选择，只需进入包含第$k$小的键的那一部分。这种方法称为霍尔算法 Find [@hoare1961]，也称为快速选择。

::: algorithm alg:srt-randomized-select (随机选择)
1. 给定$a_{lo}, \dots, a_{hi}$和一个秩为$k$的$1 \le k \le hi - lo + 1$
2. 当 $lo < hi$
3. | 在$\{lo, \dots, hi\}$中随机均匀地选$r$；交换$a_r$和$a_{hi}$
4. | 用@alg:srt-partition分区；设$q$为基准值的位置，且$m = q - lo + 1$
5. | 若 $k = m$，则返回 $a_q$
6. | 若$k < m$，令$hi = q - 1$；否则令$lo = q + 1$和$k = k - m$
7. 返回 $a_{lo}$
:::

循环保持如下性质：要找的键是$a_{lo}, \dots, a_{hi}$中秩为$k$的键。由@lem:srt-partition可知，基准值左侧的$m - 1$个键都不大于基准值，右侧的键都更大。因此第5行或第6行保持该性质，且$hi - lo$减小，这是一个变元（@def:amz-variant）。

```go file=examples/D12/sorting/sorting.go region=randomized-select
func RandomizedSelect(a []int, k int, rnd *rand.Rand) (int, int) {
    lo, hi, c := 0, len(a)-1, 0
    for {
        if lo == hi {
            return a[lo], c
        }
        r := lo + rnd.Intn(hi-lo+1)
        a[r], a[hi] = a[hi], a[r]
        q, d := Partition(a, lo, hi)
        c += d
        switch rank := q - lo + 1; {
        case k == rank:
            return a[q], c
        case k < rank:
            hi = q - 1
        default:
            lo, k = q+1, k-rank
        }
    }
}
```

::: theorem thm:srt-randomized-select (随机选择的平均时间是线性的) {lean="none: the proof needs a bound on the expected cost of a recursion with a random pivot, and it is long"}
对于每组$n$个键的输入和每一个秩$k$，@alg:srt-randomized-select在期望上所进行的比较次数少于$8n$次。
:::

::: proof
当当前部分有$m$个键，且满足$n (3/4)^{j+1} < m \le n (3/4)^j$时，称算法处于阶段$j$。对$m$个键做一次分区，在阶段$j$中进行$m - 1 < n (3/4)^j$次比较。如果分区后的两部分都至多有$3m/4$个键，就称这个基准值是好的。当$m/4 \le r \le 3m/4 + 1$时，秩为$r$的基准值是好的，并且至少有$m/2$个秩落在这个范围内。所以无论之前发生了什么，每个基准值是好的概率都至少为$1/2$。好的基准值之后，该部分至多有$3m/4$个键，阶段结束。因此，阶段$j$中的分区次数至多等于一个成功概率为$1/2$的几何分布试验的次数，其期望至多为2。由期望的线性性质，比较次数的期望小于
$$
\sum_{j \ge 0} 2 \cdot n \left(\tfrac34\right)^j = 8n .
$$
:::

更细致的计数见@exr:srt-quickselect-4n，期望至多为$4n$。如果每个基准值都是所在部分的最大键，最坏情况仍为$n(n-1)/2$，与快速排序相同。

## 线性最坏情况时间的选择

Blum、Floyd、Pratt、Rivest 和 Tarjan 找到了一个总是足够好的基准值 [@blum1973]。他们的方法取每五个一组键的**中位数的中位数**。

::: algorithm alg:srt-select (中位数的中位数法选择)
1. 给定$n$个键和秩$k$；若$n \le 5$，用插入排序排序，并返回秩为$k$的键
2. 将键分成$\lceil n/5 \rceil$组，每组五个；若5不能整除$n$，则最后一组的键较少
3. 按插入排序对每组进行排序，并取其中位数。
4. 用本算法求这$\lceil n/5 \rceil$个中位数的中位数$x$（对中位数调用本算法）
5. 将键分为小于$x$的键、等于$x$的键和大于$x$的键，分别包含$\ell$、$e$和$g$个键
6. 若$k \le \ell$，用本算法从较小的键中选秩为$k$的键
7. 否则若$k \le \ell + e$，返回$x$
8. 否则，用本算法从较大的键中选秩为$k - \ell - e$的键
:::

第5行把每个键与$x$比较。分成三部分后，即使键重复，方法仍然正确。Go 代码把这种三分测试计为一次比较。

```go file=examples/D12/sorting/sorting.go region=select
func Select(a []int, k int) (int, int) {
    n := len(a)
    if n <= 5 {
        b := append([]int(nil), a...)
        c := insertion(b)
        return b[k-1], c
    }
    var meds []int
    c := 0
    for i := 0; i < n; i += 5 {
        g := append([]int(nil), a[i:min(i+5, n)]...)
        c += insertion(g)
        meds = append(meds, g[(len(g)-1)/2])
    }
    x, d := Select(meds, (len(meds)+1)/2)
    c += d
    var less, more []int
    eq := 0
    for _, y := range a {
        c++
        switch {
        case y < x:
            less = append(less, y)
        case y > x:
            more = append(more, y)
        default:
            eq++
        }
    }
    switch {
    case k <= len(less):
        v, d := Select(less, k)
        return v, c + d
    case k <= len(less)+eq:
        return x, c
    default:
        v, d := Select(more, k-len(less)-eq)
        return v, c + d
    }
}
```

在@fig:srt-median-of-medians中，各组竖直排成列，每列已排序，最小的键在底部。各列按其中位数排列。位于$x$下方和左侧的每个键都不大于$x$，位于$x$上方和右侧的每个键都不小于$x$。正是这两个区域使基准值足够好。

::: figure fig:srt-median-of-medians {fig=d12-srt-median-of-medians width=0.8}
四十五个键，分成九组，每组五个。每列是一个已排序的组，各列按其中位数排列，这些中位数构成中间一行。中位数的中位数$x$位于中间。左下块中的键都不大于$x$，右上块中的键都不小于$x$。
:::

::: theorem thm:srt-linear-select (线性时间选择) {lean="none: this library has not stated the median of medians algorithm as a program with a count of its comparisons"}
@alg:srt-select返回秩为$k$的键，最坏情况下需要进行$O(n)$次比较。
:::

::: proof
该方法是正确的，因为秩至多为 $\ell$ 的键小于 $x$，秩为 $\ell + 1$ 到 $\ell + e$ 的键等于 $x$，其余的键则更大。

设$m = \lceil n/5 \rceil$。至少有$\lceil m/2 \rceil$个中位数不大于$x$。不计$x$所在的那一组，以及最后一组（如果它不满五个）。其他每组中，中位数不大于$x$的组有三个键不大于$x$：中位数及其下面的两个键。所以至少有$3(\lceil m/2 \rceil - 2) \ge 3n/10 - 6$个键不大于$x$，且$g \le 7n/10 + 6$。同样，$\ell \le 7n/10 + 6$。

设$T(n)$为所有至多含$n$个键的输入中比较次数的最大值。第3行和第5行至多进行$an$次比较，其中$a$是常数，因为一组五个键至多需要10次比较。所以
$$
T(n) \le T(\lceil n/5 \rceil) + T(\lfloor 7n/10 \rfloor + 6) + an .
$$
我们关于$n$用归纳法证明$T(n) \le cn$，取$c = \max(20a, \max_{n < 140} T(n)/n)$。当$n < 140$时，这由$c$的选取成立。当$n \ge 140$时，$\lceil n/5 \rceil$和$\lfloor 7n/10 \rfloor + 6$都小于$n$，所以由归纳法
$$
T(n) \le c\left(\frac n5 + 1\right) + c\left(\frac{7n}{10} + 6\right) + an = cn - \left(c\left(\frac{n}{10} - 7\right) - an\right).
$$
对于$n \ge 140$我们有$n/10 - 7 \ge n/20$，所以最后一个括号至少为$(c/20 - a)n \ge 0$。因此$T(n) \le cn$。
:::

递推式的两部分大小分别为$n/5$和$7n/10$，且$1/5 + 7/10 < 1$。这就是它们的和为线性的原因。第三章用 Akra–Bazzi 方法一般地求解这类递推式。每组三个键不满足这一条件，每组七个键则满足，详见@exr:srt-groups。证明中的常数很大。更细致地分析，Blum 及其合作者证明至多$5.4305n$次比较就足够 [@blum1973]。实际中随机选择通常更快。

::: check chk:srt-selection
1. 用配对法求$3, 8, 1, 9, 4, 7$的最小值和最大值。它需要进行多少次比较？
2. 用@alg:srt-randomized-select对$5, 1, 4, 2, 3$运行$k = 2$，基准值依次取 3 和 2。
3. 分成每组五个且$n = 25$时，至少有多少个键一定不大于中位数的中位数？
:::
