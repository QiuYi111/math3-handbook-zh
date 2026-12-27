---
title: 交换论证
---

## 区间划分

现在大厅中有许多房间，每个请求都需要一个房间。同一个房间内的两个请求必须相容。需要多少个房间？一组区间的深度是包含同一时间点的最大区间数量。如果 $d$ 区间包含时间 $t$，则需要 $d$ 个不同的房间，因此至少需要深度数量的房间。@fig:grd-opening 区间的深度为 4：所有区间 $3, 5, 6, 7$ 都包含时间 $6.5$。贪心策略可以达到这个下界。

::: algorithm alg:grd-interval-partitioning (区间划分)
输入：区间$[s_1, f_1), \dots, [s_n, f_n)$。

1. 将区间排序，使$s_1 \le s_2 \le \dots \le s_n$，并令$H$为一个空的最小堆，用来存放房间，键为房间中最后一个区间的结束时间。
2. 对于$i = 1, \dots, n$：
3. $\quad$若$H$非空，且它的最小键不大于$s_i$：从$H$中取出该房间，把$i$放入该房间，再以$f_i$为键将它插回
4. $\quad$否则：开一个新房间，把$i$放入其中，再以$f_i$为键将它插入$H$
5. 返回房间
:::

::: proposition prop:grd-interval-partitioning (房间等于深度) {lean="none: the proof follows the greedy assignment of rooms in the order of the start times, and it is long"}
@alg:grd-interval-partitioning为每个区间分配一个房间，使每个房间内的区间两两相容。房间数等于深度$d$，这是所有分配中最少的。该算法运行需要$O(n \log n)$步。
:::

::: proof
房间的键是该房间最后一个区间的结束时间。在第3行，新区的开始时间不早于这个结束时间，所以它与该房间的最后一个区间相容。房间中的区间按开始时间递增的顺序放入，所以更早的区间结束得也更早。因此，每个房间中的区间都两两相容。

假设第4行为区间$i$新开第$k + 1$个房间。那么多已有的$k$个房间的键都大于$s_i$。按开始时间的顺序，每个房间的最后一个区间都不晚于$s_i$开始，并且在$s_i$之后结束。因此这$k$个区间和区间$i$都包含时间$s_i$，所以$k + 1 \le d$。于是该算法最多开$d$个房间。每个房间中的区间两两相容，所以包含深度$d$对应的时间点的$d$个区间，每个房间至多占一个。因此至少有$d$个房间。排序需要$O(n \log n)$步，循环的每一步做$O(1)$次堆操作，每次用时$O(\log n)$步（@prop:dst-heap-ops）。
:::

@fig:grd-rooms展示了@fig:grd-opening中各区间的四个房间。在 Go 函数`Partition`中，堆中保存的是由结束时间和房间号组成的数对。

::: figure fig:grd-rooms {fig=d12-grd-rooms width=0.95}
@alg:grd-interval-partitioning为@fig:grd-opening中的十二个区间分配房间，每个房间占一行。虚线在时间$6.5$处与四个区间相交，所以深度为 4，算法开了四个房间。
:::

```go file=examples/D12/greedy/intervals.go region=partition
assign := make([]int, len(iv))
h := &rooms{}
for _, i := range idx { // the intervals by increasing start time
    if h.Len() > 0 && (*h)[0].free <= iv[i].S { // the room that frees first is free
        r := heap.Pop(h).(room)
        assign[i] = r.id
        heap.Push(h, room{iv[i].F, r.id})
    } else { // open a new room
        assign[i] = h.Len()
        heap.Push(h, room{iv[i].F, h.Len()})
    }
}
```

区间划分就是区间图的着色：顶点是区间，两个区间重叠时对应的顶点相邻。该算法就是按开始时间顺序进行的贪心着色（@alg:greedy-coloring），而深度是最大团的大小。因此，区间图需要的颜色数等于其最大团的大小。

## 延迟

一台机器必须依次运行$n$个作业，且不能中断。作业$j$需要时间$p_j > 0$，其截止时间为$d_j$。一个调度是作业的排列顺序。它从时间0开始，作业$j$在时间$C_j$完成，即前至包括作业$j$的所有作业所用时间之和。

::: definition def:grd-lateness (延迟)
作业$j$在调度中的延迟是$L_j = \max(0, C_j - d_j)$。该调度的最大延迟是$L_{\max} = \max_j L_j$。如果$i$在$j$之前执行但$d_i > d_j$，则称这对作业为一个逆序。
:::

::: lean def:grd-lateness
:::

最早截止时间优先（EDF）规则按截止时间从小到大的顺序运行作业，不考虑时间$p_j$。排序需要$O(n \log n)$步。

::: algorithm alg:grd-edf (最早截止时间优先)
有时间$p_j$和截止时间$d_j$的工作。

1. 按$d_1 \le d_2 \le \dots \le d_n$排序作业。
2. 从时间0开始，按此顺序运行作业，不中断。
:::

```go file=examples/D12/greedy/lateness.go region=edf
order := make([]int, len(jobs))
for i := range order {
    order[i] = i
}
slices.SortStableFunc(order, func(a, b int) int { return jobs[a].D - jobs[b].D })
```

证明 EDF 最优性用了一种新方法。取任意一个最优调度，将它一步步变成贪心调度。每一步交换两个作业，而且每一步都不会使调度变差。最后，贪心调度与最优调度一样好。这种证明方式叫作**交换论证**。

::: theorem thm:grd-lateness (最早截止时间优先是最佳策略。) {lean="none: this library has lateness and inversions, but not the exchange argument that removes the inversions"}
@alg:grd-edf得到的调度的最大延迟，是所有调度中最小的。
:::

::: proof
我们需要两个事实。第一，所有不含逆序的调度，最大延迟都相同。这类调度只在截止时间相同的作业的先后顺序上不同。截止时间同为$d$的作业连成一块执行，无论按什么顺序，这一块都在同一时刻结束。这一块内的最大延迟是其中最后一个作业的延迟，即对这块的结束时间$C$而言的$\max(0, C - d)$。因此$L_{\max}$相同。

其次，如果一个作业调度中有逆序，那么一定有两个相邻作业构成逆序。事实上，如果从$i$到$j$的每一步中截止时间都不减少，那么$d_i \le d_j$。设$i$紧接在$j$之前，且$d_i > d_j$，交换这两个作业。其他作业的完成时间不变。作业$j$现在完成得更早，因此它的延迟不会增加。作业$i$现在的完成时间是$C_j$，所以它的新延迟为$\max(0, C_j - d_i) \le \max(0, C_j - d_j)$，即$j$原来的延迟。因此$L_{\max}$不会增加，逆序数减少 1。

现在从一个最优调度开始，交换相邻的逆序，直到没有逆序为止。这最多需要$\binom{n}{2}$次交换，且结果仍然是最优的。最终调度没有逆序，EDF调度也没有逆序。根据第一条性质，两个调度的最大延迟相同。
:::

@fig:grd-lateness展示了一次交换。截止时间为 6 的作业$x$排在截止时间为 4 的作业$y$之前。交换后，$y$按时完成，而$x$在$y$原来的完成时间结束，这个时间不超过它的截止时间。

::: figure fig:grd-lateness {fig=d12-grd-lateness width=0.95}
作业$a$、$x$和$y$的处理时间为$1, 3, 2$，截止时间为$2, 6, 4$，都标在每行的上方。按顺序$a, x, y$时，$x, y$是一个逆序，并且$y$迟了 2 个单位。交换之后，顺序变为$a, y, x$，没有作业迟到。
:::

## 史密斯法则

现在每个作业有一个权重$w_j > 0$，目标是使完成时间的加权和$\sum_j w_j C_j$最小。当所有权重都为 1 时，这等于作业等待结果的平均时间，此时最短的作业应当先运行。一般情况下，由比值$p_j / w_j$决定。

::: proposition prop:grd-smith (史密斯法则) {lean="none: the proof needs an exchange argument on schedules with weights, which this library has not stated yet"}
一个调度方案的加权和$\sum_j w_j C_j$最小，当且仅当它按$p_j / w_j$递增的顺序运行作业，比值相等的作业之间顺序任意。
:::

::: proof
设在调度中$i$紧接在$j$之前，把它们交换。这一对作业之前和之后的作业，完成时间不变。$i$的完成时间增加$p_j$，$j$的完成时间减少$p_i$。因此总和的变化是$w_i p_j - w_j p_i$。它恰好当$p_i / w_i > p_j / w_j$时为负。

所以，最优调度中不存在$p_i / w_i > p_j / w_j$的相邻作业对，因此它按比值递增的顺序运行作业。按这一顺序排列的两个调度，只在比值相等的块内顺序不同。交换同一块中两个相邻且比值相等的作业不会改变总和，而通过这样的交换可以把块的一种顺序变成任意其他顺序。因此，所有按这一顺序排列的调度总和相同，这个总和就是最小值。
:::

Go 函数`SmithOrder`比较的是$p_a w_b$与$p_b w_a$的乘积，因此不需要除法。EDF 和史密斯法则都是用交换相邻作业对的方法来论证，但两个规则看的数据不同：EDF 不看处理时间，史密斯法则不看截止时间。@exr:grd-smith-exchange把同样的交换用到其他目标上。

::: check chk:grd-exchange
1. 求$[0, 4)$、$[1, 3)$、$[2, 5)$、$[3, 6)$、$[5, 7)$的深度，以及@alg:grd-interval-partitioning给出的房间。
2. 有三个作业，处理时间为$2, 1, 3$，截止时间为$4, 2, 3$。求 EDF 调度及其最大延迟。
3. 两个作业分别有$p = 3, w = 1$和$p = 1, w = 2$。按史密斯法则哪个先运行？加权和是多少？
:::
