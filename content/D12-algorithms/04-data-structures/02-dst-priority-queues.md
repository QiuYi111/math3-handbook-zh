---
title: 优先队列
---

第2章的二叉堆是键的最大堆。做优先队列时，我们把顺序反过来，再加上 DecreaseKey 操作。这样，堆用$O(\log n)$步完成@def:dst-priority-queue的每个操作。二项堆增加了 Union，斐波那契堆让 DecreaseKey 的开销更低。

## 二叉堆的DecreaseKey操作

设元素是数字$0, \dots, N - 1$。最小堆把它们存成数组$h_0, \dots, h_{n-1}$，像@def:srt-heap那样，只是顺序反过来：每个元素的键不大于它子元素的键，所以$h_0$的键最小。为了找到某个元素，堆另外保存一个数组：$\mathrm{pos}(v)$记录元素$i$存放的位置，即$h_i = v$。堆里每移动一个元素，也更新$\mathrm{pos}$。

::: algorithm alg:dst-decrease-key (二叉最小堆中的 DecreaseKey 操作)
输入：堆中的元素$v$，以及键$k \le \kappa(v)$。

1. 令$\kappa(v) = k$，并令$i = \mathrm{pos}(v)$
2. 当$i > 0$且$\kappa(h_p) > k$时，其中$p = \lfloor (i - 1)/2 \rfloor$：
3. $\quad$令$h_i = h_p$，并令$\mathrm{pos}(h_i) = i$，然后令$i = p$
4. 令$h_i = v$，并令$\mathrm{pos}(v) = i$
:::

循环让$v$向上，越过每个键更大的父元素。它在每一层都不写$v$。它把父元素移到空出的位置，最后只写一次$v$。Insert($v, k$)把$v$放在位置$n$，键为$\infty$，然后调用 DecreaseKey($v, k$)。ExtractMin 把$h_{n-1}$移到根，再对@alg:srt-sift-down做顺序相反的下滤，每次交换都更新$\mathrm{pos}$。

```go file=examples/D12/dict/heap.go region=decrease-key
func (q *Heap) DecreaseKey(v, k int) {
    q.key[v] = k
    i := q.pos[v]
    for i > 0 {
        p := (i - 1) / 2
        q.Comparisons++
        if q.key[q.h[p]] <= k {
            break
        }
        q.h[i] = q.h[p] // move the parent down
        q.pos[q.h[i]] = i
        i = p
    }
    q.h[i] = v
    q.pos[v] = i
}
```

::: proposition prop:dst-heap-ops (二叉最小堆的开销) {lean="none: this library has not stated the operations of a binary heap as programs with a count of their steps"}
含$n$个元素的二叉最小堆，Min 用$O(1)$步；Insert 和 DecreaseKey 最多比较$\lfloor \log_2 n \rfloor$次键；ExtractMin 最多比较$2 \lfloor \log_2 n \rfloor$次。每次操作都保持堆序和数组$\mathrm{pos}$正确。
:::

::: proof
把@alg:dst-decrease-key中的循环看成$v$一直在位置$i$上。循环不变式有两部分。除$i$和它的父元素$p$这一对之外，每一对父元素和子元素都有序。若$i > 0$，则$\kappa(h_p)$不大于$i$各子元素的键。开始时第一部分成立，因为把$v$的键改小后，它仍不大于它子元素的键。第二部分也成立，因为$h_p$不大于$v$原来的键，而那个键又不大于它子元素的键。

设第3行执行了，于是$\kappa(h_p) > k$。元素$h_p$移到$i$，按第二部分，它与$i$的子元素有序。键$k$现在在$p$，小于$\kappa(h_p)$。所以$p$与它的两个子元素都有序，因为$p$的另一个子元素的键至少为$\kappa(h_p)$。$p$的父元素不大于原来的$h_p$，也不大于$p$的另一个子元素，所以第二部分在新位置仍成立。循环停止时，$i = 0$，或者$i$的父元素不大于$k$，堆就有序了。每轮循环上升一层，堆高为$\lfloor \log_2 n \rfloor$，所以最多比较$\lfloor \log_2 n \rfloor$次。Insert 调用一次 DecreaseKey。ExtractMin 从根做一次下滤，每层最多比较2次，见@thm:srt-heapsort。
:::

`examples/D12/dict`的测试在一个堆和一个 Go map 上同时运行 20 万次随机操作。每次操作后，它检查堆序、数组`pos`和@prop:dst-heap-ops给出的界。

## 迪杰斯特拉算法配合堆

迪杰斯特拉算法（@alg:dijkstra）在一个有$n$个顶点、$m$条边、边权为$w(e) \ge 0$的图中，求从顶点$s$出发的最短路径。第3行选出$F$之外$D(u)$最小的顶点$u$，第5行降低$D(v)$。用一个最小堆保存$v \notin F$中满足$D(v) < \infty$的顶点，以$D(v)$为键：第3行就是一次 ExtractMin。第5行在$D(v)$为$\infty$时是一次 Insert，否则是一次 DecreaseKey。每个顶点最多被取出一次，每条边最多被松弛两次，从两端各一次。所以算法最多调用$n$次 ExtractMin，其他两种操作最多调用$2m$次，每次$O(\log n)$步。用邻接表存储每个顶点的边时，迪杰斯特拉算法运行需$O((n + m) \log n)$步；当每个顶点都能从$s$到达时，只需$O(m \log n)$步。若改用扫描所有顶点来找第3行的顶点，这部分要$O(n)$步，总共要$O(n^2)$步。当$m$远小于$n^2 / \log n$时，堆更快。Go 函数`Dijkstra`按这个方案实现，它的测试在随机图上把所得距离与贝尔曼–福特慢速方法的结果作比较。

一个$d$叉堆让每个节点有$d$个孩子，分别放在$di + 1, \dots, di + d$处。它的高度约为$\log_d n$。DecreaseKey 需要$O(\log_d n)$步，ExtractMin 需要$O(d \log_d n)$步，因为每一层下滤时都要比较$d$个孩子。当$m$远大于$n$时，Dijkstra 算法调用 DecreaseKey 的次数远多于调用 ExtractMin 的次数，这时$d$较大就要付出代价（@exr:dst-d-ary）。

## 二项堆

二叉堆合并两个堆，不能比重新构建一个包含所有键的新堆更快，需要$O(n)$步。Vuillemin@vuillemin1978提出的二项堆只需$O(\log n)$步就能完成合并。二项树$B_0$只有一个节点。对于$k \ge 1$，树$B_k$由两个$B_{k-1}$组成，其中一个副本的根成为另一个副本根的最左孩子。对$k$用归纳法可得：树$B_k$有$2^k$个节点，高度为$k$，其根节点有$k$个孩子，它们分别是$B_{k-1}, B_{k-2}, \dots, B_0$的副本的根。

一个包含$n$个键的**二项堆**是一串二项树，每个$k$至多有一棵$B_k$，每个节点存放一个键。在每棵树中，每个键都不大于其子节点的键。树$B_k$出现，当且仅当$n$的权重为$2^k$的二进制位是 1。因此，包含$n \ge 1$个键的二项堆最多有$\lfloor \log_2 n \rfloor + 1$棵树，其中最小的键是某个根节点上的键。

两个堆有序的$B_k$通过一次比较连接成一个$B_{k+1}$：键值较大的根节点成为另一个根节点的最左子节点。两个二项堆的合并过程按照顺序$k = 0, 1, 2, \dots$进行，类似于二进制数的相加。在顺序$k$中，可能有零到三棵树：每堆各提供一棵树，以及来自顺序$k - 1$的进位。若有两棵或三棵树，则其中两棵被合并为顺序$k + 1$的进位，剩下的树（如有）则保留在顺序$k$。

::: proposition prop:dst-binomial-union (二项堆的并集) {lean="none: this library has no binomial heaps yet"}
两个二项堆拥有$n_1$和$n_2$个键，合并后得到一个拥有$n_1 + n_2$个键的二项堆，共需$O(\log(n_1 + n_2))$步。因此，二项堆的插入、取最小值和提取最小值操作均需$O(\log n)$步。
:::

::: proof
连接操作保持堆序，因为较大的根会放在较小的根下面，它把两个$B_k$的副本连成一个$B_{k+1}$。最后，每种阶至多有一棵树，节点总数为$n_1 + n_2$。每一阶需要$O(1)$步，最大的阶至多为$\log_2(n_1 + n_2)$。插入就是与一个只含一个键的堆求并。取最小值需要扫描至多$\lfloor \log_2 n \rfloor + 1$个根。提取最小值会从其树$B_k$中删去键最小的根。该根的孩子是$B_{k-1}, \dots, B_0$的根，它们构成一个二项堆。把它们与堆中其余部分求并需要$O(\log n)$步。
:::

@fig:dst-binomial-heap展示了一次合并。堆$H_1$有$7$个键，树为$B_2, B_1, B_0$；$H_2$有$6$个键，树为$B_2, B_1$。在第 0 阶，以 41 为根的树保持不变。在第 1 阶，以 28 和 8 为根的两棵树连接成一个根为 8 的$B_2$，作为进位。在第 2 阶，共有三棵树。进位保持不变，以 7 和 3 为根的两棵树连接成一个根为 3 的$B_3$。结果有$13 = 1101_2$个键，树为$B_3, B_2, B_0$。

::: figure fig:dst-binomial-heap {fig=d12-dst-binomial-heap width=0.9}
两个二项堆的合并。上方是$H_1$，其键为 12、7、25、15、28、33、41，树为$B_2, B_1, B_0$；以及$H_2$，其键为 18、3、37、10、8、29，树为$B_2, B_1$。下方是它们的合并结果，有 13 个键，树为$B_3, B_2, B_0$。根节点用阴影标出，最小的键 3 在一个根节点上。
:::

在二项堆中，DecreaseKey 沿树向上移动键，如@alg:dst-decrease-key所示，需要$O(\log n)$步。Fredman 和 Tarjan 用[斐波那契堆]{.idx}@fredman1987降低了它的代价。斐波那契堆的 Insert、Min、Union 和 DecreaseKey 均摊需要$O(1)$步，ExtractMin 均摊需要$O(\log n)$步。它的分析使用@thm:amz-potential-method的势能法，并用斐波那契数界定其树的大小。使用斐波那契堆时，Dijkstra 算法调用$n$次 ExtractMin，并至多进行$2m$次廉价调用，因此运行时间为$O(m + n \log n)$步@fredman1987。

::: check chk:dst-priority-queues
1. 最小堆以如下顺序保存键值 $2, 5, 3, 9, 6, 4, 8$。将键值 6 降低到 1，使用 @alg:dst-decrease-key。给出数组及比较次数。
2. 一个包含 100 个键的二项堆包含多少棵树？这些树的阶数分别是多少？
3. Dijkstra 算法在含有$n = 1000$个顶点、$m = 5000$条边的图上用二叉堆运行。估计每种堆操作的调用次数上界。
:::
