---
title: 堆与堆排序
---

选择排序找出最大的关键字，放到末尾，再对剩下的部分重复。每次寻找最大关键字最多需要$n - 1$次比较，所以这种方法需要$\Theta(n^2)$次比较。堆排序重复同样的步骤，但它把关键字放在一棵树里，最大的关键字位于根部。这样每一步只需$O(\log n)$次比较。这棵树不需要指针：它就存储在数组本身中。

## 堆

给一棵每个节点最多有两个子节点的有根树的位置编号：从根开始记为 0，逐层从左到右编号。如果除最后一层外各层都是满的，且最后一层从左往右填充，那么位置$i$的两个子节点是位置$2i + 1$和$2i + 2$。所以数组$a_0, \dots, a_{n-1}$就是这样的树：位置$i \ge 1$的父节点是$\lfloor (i - 1)/2 \rfloor$，且$i$有子节点当且仅当$2i + 1 < n$。

::: definition def:srt-heap (二叉堆)
**二叉堆**是一个关键字的数组$a_0, \dots, a_{n-1}$，看作上面的树，其中每个关键字都不小于其子节点的关键字：
$$
a_{\lfloor (i-1)/2 \rfloor} \ge a_i \quad \text{for } 1 \le i < n .
$$
一个节点的[高度]{.idx}是从此节点到叶节点的最长路径上的边数，堆的高度是其根节点的高度。
:::

::: lean def:srt-heap
:::

这是一个最大堆。最小堆的顺序相反，下面的一切把顺序反过来也同样成立。@fig:srt-heap以树形和数组两种形式展示了一个含十个关键字的堆。沿着从根往下的每条路径，关键字递减或保持不变，因此根$a_0$存的是最大的关键字。除此之外，顺序很松：90 在位置 2，85 在位置 6，而 80 在位置 1。

::: figure fig:srt-heap {fig=d12-srt-heap width=0.8}
包含十个键的二叉堆。在这棵树中，每个键都不小于它的子节点。每个节点下方的较小数字，是该节点在下面数组中的索引。索引为 1 的节点（键 80）的两个子节点在位置$2 \cdot 1 + 1 = 3$和$2 \cdot 1 + 2 = 4$，键值分别是 40 和 75。
:::

$i$的左子节点是$2i + 1 = 2(i + 1) - 1$，并且由归纳法可知：$i$下方第$h$层最左边的后代是$2^h(i + 1) - 1$。树的最后一层从左向右填满，所以$i$在下方第$h$层有后代，当且仅当$2^h(i + 1) \le n$。因此，节点$i$的高度是使$2^h(i + 1) \le n$成立的最大的$h$，整个堆的高度是$\lfloor \log_2 n \rfloor$。

## 下沉

假设节点$i$下面的两棵子树都是堆，但键$a_i$可能太小。下沉可以修复：它把$a_i$与较大的那个子节点交换，直到该键不小于它的子节点，或者到达叶子节点。

::: algorithm alg:srt-sift-down (下沉)
1. 给定堆的大小$m \le n$和一个位置$i < m$，并且该位置的子节点都是$a_0, \dots, a_{m-1}$中各个堆的根
2. 循环
3. | 让 $b = i$
4. | 若$2i + 1 < m$且$a_{2i+1} > a_b$，则$b = 2i + 1$
5. | 若$2i + 2 < m$且$a_{2i+2} > a_b$，则$b = 2i + 2$
6. | 若 $b = i$，停止
7. | 交换 $a_i$ 和 $a_b$，并令 $i = b$
:::

称$i_0$为调用开始的位置。循环不变式包含两部分。$i_0$子树中的每一个节点（除当前$i$外）都至少不小于其子节点。若$i \ne i_0$，则$i$的父节点$p$至少不小于$i$的子节点。初始时，第一部分成立，因为各子树均为堆，第二部分为空。

假设第 7 行把$a_i$与较大的子节点$a_b$交换。此时$i$处的新键是原来的$a_b$，它大于原来的$a_i$，并且不小于另一个子节点，所以$i$现在符合要求。它的父节点$p$仍然符合要求，因为根据第二部分，$a_p$不小于原来的$a_b$。原来的$a_i$移到了$b$，它在那里可能太小。但它的新父节点$i$持有原来的$a_b$，而该值不小于$b$的子节点，因为$b$的子树原来是堆。所以两部分又都成立了，只是当前的节点变成了$b$，当前的索引变成了$i$。循环在第 6 行停止时，$a_i$不小于它的子节点，$i_0$的子树是堆。每一轮都把$i$下移一层，所以循环一定停止，而且每一层最多进行 2 次比较。在高度为$h$的节点上调用时，最多进行$2h$次比较。

仓库`examples/D12/sorting`中的 Go 函数`SiftDown`实现了这个算法，并返回比较次数：

```go file=examples/D12/sorting/sorting.go region=sift-down
func SiftDown(a []int, i, n int) int {
    c := 0
    for {
        l, r, big := 2*i+1, 2*i+2, i
        if l < n {
            c++
            if a[l] > a[big] {
                big = l
            }
        }
        if r < n {
            c++
            if a[r] > a[big] {
                big = r
            }
        }
        if big == i {
            return c
        }
        a[i], a[big] = a[big], a[i]
        i = big
    }
}
```

## 建堆

叶子节点本身就是一个堆。位置$\lfloor n/2 \rfloor, \dots, n - 1$是叶子节点，因为$2i + 1 \ge n$。按顺序对位置$\lfloor n/2 \rfloor - 1, \dots, 1, 0$做下沉，可以把任意数组变成堆。在对$i$调用之前，所有大于$i$的位置，它们的子树都是堆，而这些子树包括$i$的子节点。在位置 0 调用之后，整个数组就是堆。这种自底向上的方法源于 Floyd@floyd1964，它比往不断增大的堆里插入$n$次要快。

::: proposition prop:srt-build-heap (线性时间建堆) {lean="none: this library has heaps as a property of an array, but not the program that builds a heap with a count of its comparisons"}
自底向上的构造方法把一个含$n$个键的数组变成二叉堆，最多需要$2(n - 1)$次比较。
:::

::: proof
由上面的上界，代价最多为$2 \sum_i h(i)$，其中$h(i)$是节点$i$的高度。我们按高度来数节点。节点$i$的高度至少为$h$，当且仅当$2^h(i + 1) \le n$，也就是$i \le \lfloor n/2^h \rfloor - 1$。所以恰好有$\lfloor n/2^h \rfloor$个节点的高度至少为$h$。高度为$h$的节点，对每个$1, \dots, h$都被数一次，所以
$$
\sum_{i=0}^{n-1} h(i) = \sum_{h \ge 1} \left\lfloor \frac{n}{2^h} \right\rfloor < n \left( \frac12 + \frac14 + \frac18 + \cdots \right) = n .
$$
左边是一个小于$n$的整数，所以最多是$n - 1$，代价最多是$2(n - 1)$。
:::

这个证明说明，树中大多数节点都在较低的位置。大约有$n/2$个叶子节点，大约有$n/4$个节点的高度为 1；一般地，高度为$h$的节点约有$n/2^{h+1}$个。从高度$h$做一次下沉要花$O(h)$，所以总代价约为$\sum_h h \cdot n/2^{h+1} = \frac{n}{2} \sum_h h/2^h = n$，这里用到求和$\sum_{h \ge 1} h/2^h = 2$。@fig:srt-build-heap展示了$n = 20$时的计数。自顶向下地插入$n$次来建堆，最坏情况下要花$\Theta(n \log n)$，因为这时大多数节点都离根很远，而每次插入都从根开始。

::: figure fig:srt-build-heap {fig=d12-srt-build-heap width=1.0}
一棵有$n = 20$个节点的堆，每个节点都标出了它的高度。十个节点是叶子节点，五个节点的高度为 1，三个节点的高度为 2，一个节点的高度为 3，根节点的高度为 4。所有高度加起来是 18。按表格，在自底向上的构造中，每个节点的比较次数不超过$2h$，总共不超过 36，也就是最多$2(n - 1) = 38$次。
:::

## 堆排序

一旦数组变成堆，最大的键是 $a_0$。将其与最后一个键 $a_{n-1}$交换，该键即为排序输出中的位置。数组 $a_0, \dots, a_{n-2}$现在除了根节点外都是堆，一次下滤操作即可修复它。

::: algorithm alg:srt-heapsort (堆排序)
1. $i = \lfloor n/2 \rfloor - 1$递减到 0：在大小为$n$的堆中对$i$下沉
2. $m = n - 1$递减到 1
3. | 交换$a_0$和$a_m$
4. | 在大小为$m$的堆中对 0 下沉
:::

```go file=examples/D12/sorting/sorting.go region=heapsort
func BuildHeap(a []int) int {
    c := 0
    for i := len(a)/2 - 1; i >= 0; i-- {
        c += SiftDown(a, i, len(a))
    }
    return c
}

// Heapsort sorts a in place: it builds a heap, then moves the maximum
// to the end of the heap and shrinks the heap by one, n - 1 times.
func Heapsort(a []int) int {
    c := BuildHeap(a)
    for n := len(a) - 1; n > 0; n-- {
        a[0], a[n] = a[n], a[0]
        c += SiftDown(a, 0, n)
    }
    return c
}
```

::: theorem thm:srt-heapsort (堆排序) {lean="none: this library has not stated heapsort as a program with a count of its comparisons"}
堆排序在原地对$n$个键排序，最多需要$2(n - 1)(\lfloor \log_2 n \rfloor + 1)$次比较。因此，它在最坏情况下运行$O(n \log n)$步。
:::

::: proof
由@prop:srt-build-heap及前面的讨论，执行第 1 行后，数组是堆。第 2 行循环的不变式是：$a_{m+1}, \dots, a_{n-1}$以排好的顺序存放着最大的$n - 1 - m$个键，而$a_0, \dots, a_m$是其余键构成的堆。第一轮之前它以$m = n - 1$成立。每一轮中，$a_0$是键$a_0, \dots, a_m$中最大的，所以第 3 行把下一个最大的键放到位置$m$。根的子节点仍然是$a_0, \dots, a_{m-1}$中两个堆的根，所以第 4 行使$a_0, \dots, a_{m-1}$成为堆。循环以$m = 0$结束时，数组已经排好序。

第 1 行最多进行$2(n - 1)$次比较。第 4 行的$n - 1$次调用，每次都从一个含$m < n$个键的堆的根开始，这个堆的高度是$\lfloor \log_2 m \rfloor \le \lfloor \log_2 n \rfloor$，所以最多进行$2 \lfloor \log_2 n \rfloor$次比较。总共最多$2(n - 1) + 2(n - 1)\lfloor \log_2 n \rfloor$次。这个方法只用数组和常数个额外的字，所以是原地算法。
:::

在@fig:srt-opening中，当$n = 2000$时，堆排序大约进行$1.7 \, n \log_2 n$次比较，接近上界$2 n \log_2 n$。从根开始的下沉通常一直走到叶子，因为第 3 行从数组末尾取上来的键很小。堆排序不稳定。两个相等的键$1$和$1'$按顺序$1, 1'$排好时是堆，第 3 行会把它们交换，所以输出是$1', 1$。

**堆排序**和二叉堆这两个词来自 Williams [@williams1964]，他用堆还做了另一件事。堆可以在$O(\log n)$步内完成两种操作。插入一个键：把它加在末尾，只要它比父节点大就往上移。取出最大的键：用第 3 行和第 4 行。具有这两种操作的结构叫做[优先队列]{.idx}。第 4 章会给堆增加一种降低键值的操作，Dijkstra 算法需要这个操作。

::: check chk:srt-heapsort
1. 数组$9, 7, 8, 3, 7, 8, 1, 2$是堆吗？如果不是，哪些位置违反了规则？
2. 用自底向上的方法由$2, 9, 4, 7, 5, 8$建堆，并数一数比较次数。
3. 一个由$n$个不同键组成的堆，最小的键可能在哪里？
:::
