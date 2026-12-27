---
title: 如何计算成本
---

算法是一份有限的指令列表，能将输入转化为输出。要比较完成同一任务的两个算法，我们需要一个与计算机或编程语言无关的成本度量标准。

## 步骤

我们以一个简单的计算机模型来计算步骤数。这台机器拥有编号的存储单元，每个单元存放一个中等大小的整数。一步是指对两个单元中的整数执行算术运算（加法、减法、乘法或除法），比较两个整数，读取或写入一个单元，或者跳转到另一条指令。现实中的计算机完成这些操作所需时间最多为固定值，如今大约只需几纳秒。因此，一个程序的运行时间最多是其步骤数的常数倍，该常数取决于机器本身，而与输入无关。

我们也不精确计算步骤数。例如程序中的一行代码如`a[j] = a[j-1]`会涉及若干步骤，而具体数目取决于其转化为机器指令的过程。我们对这类语句每执行一次计为一个单位，或者只统计某一种操作，比如输入元素之间的比较。第二章将精确说明为何此类计数仅损失一个常数因子。

成本取决于输入。输入越大，成本越高，因此我们把成本表示为输入规模$n$的函数：列表的长度，或图中顶点和边的数量。相同规模的输入仍可能有不同的成本，我们取最坏的情况。

::: definition def:running-time (运行时间)
设$A$是一个算法，并设$A$的每个输入都有一个规模，即一个自然数。$A$的**运行时间**是函数$T_A$，其中
$$ T_A(n) = \max \{ \text{number of steps of } A \text{ on } x : x \text{ an input of size } n \} . $$
:::

::: lean def:running-time
:::

这是最坏情况下的运行时间。最坏情况是一种保证：任何规模为$n$的输入都不会花更多时间。最好情况下的代价用最小值代替，但很少有用。平均情况下的代价需要对规模为$n$的输入指定概率，它是步骤数的期望值，如第15章所述。第4节计算了插入排序的这种平均值。

::: example ex:asy-linear-search (线性搜索)
要在列表$a_0, a_1, \dots, a_{n-1}$中找一个数$x$，先把$x$与$a_0$比较，再与$a_1$比较，以此类推，直到找到$x$或到达列表末尾。如果$x$不在列表中，这需要$n$次比较，因此最坏情况是$n$次比较。如果$x$在列表中的位置$i$是均匀随机选定的，则比较次数为$i + 1$，其期望值为
$$ \frac{1}{n} \sum_{i=0}^{n-1} (i + 1) = \frac{n + 1}{2} . $$
:::

::: example ex:asy-bfs-cost (广度优先搜索)
在具有$n$个顶点和$m$条边的图上进行广度优先搜索（@alg:bfs），图以邻接表存储。该搜索把每个顶点最多放入队列一次，也最多取出一次。取出顶点$u$时，读取$u$的邻居列表，该列表有$\deg(u)$项。因此由握手引理（@thm:handshake），内层循环的遍历次数至多为$\sum_u \deg(u) = 2m$。每次遍历和每个顶点都花费有界的步数，因此运行时间至多为$c (n + m)$，其中$c$为常数。
:::

## 二分查找

如果列表已排好序，我们可以比线性搜索做得好得多。把$x$与中间元素比较。如果$x$较大，那么$x$只可能在右半部分，否则只可能在左半部分。

::: algorithm alg:binary-search (二分查找)
输入数字 $a_0 \le a_1 \le \dots \le a_{n-1}$ 和一个数字 $x$。

1. 设定$\mathit{lo} = 0$和$\mathit{hi} = n$
2. 当$\mathit{lo} < \mathit{hi}$时：
3. $\quad$令$\mathit{mid} = \mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor$
4. $\quad$如果$a_{\mathit{mid}} = x$：返回$\mathit{mid}$
5. $\quad$如果$a_{\mathit{mid}} < x$：令$\mathit{lo} = \mathit{mid} + 1$；否则令$\mathit{hi} = \mathit{mid}$
6. 返回“未找到”
:::

::: lean alg:binary-search
:::

位置 $i$ 与 $\mathit{lo} \le i < \mathit{hi}$ 构成需要继续搜索的区间。@fig:binary-search 展示了在 16 个数字的列表中进行搜索的过程。函数 `Search` 的 `examples/D1/binsearch` 执行相同的步骤并统计轮数：

```go file=examples/D1/binsearch/binsearch.go region=search
lo, hi := 0, len(a) // invariant: if x is in a, then x is in a[lo:hi]
for lo < hi {
    rounds++
    mid := lo + (hi-lo)/2
    switch {
    case a[mid] == x:
        return mid, rounds
    case a[mid] < x:
        lo = mid + 1 // x is not in a[lo:mid+1]
    default:
        hi = mid // x is not in a[mid:hi]
    }
}
```

::: figure fig:binary-search {fig=d1-binary-search width=1.0}
在包含16个数字的有序列表中，对$x = 37$进行二分查找。每行显示剩余搜索区间$\mathit{lo}$到$\mathit{hi} - 1$，环形标记中间元素。搜索将$x$与29、50、41和37进行比较，并在第四轮找到$x$。每一轮至少将搜索区间减半。
:::

二分查找为什么正确？代码注释说明了循环始终保持的一个性质。这样的性质是证明循环实现预期功能的主要工具。

::: definition def:loop-invariant (循环不变式)
一段循环的**循环不变式**，是关于该算法所用变量的一个陈述，具有两个性质。循环开始时它成立。如果在某次循环之前它成立，那么在这次循环之后它仍然成立。
:::

::: lean def:loop-invariant
:::

对已完成的循环次数进行归纳可知：每完成一次循环，循环不变式都仍成立。因此循环终止时它仍然成立。要证明一个循环是正确的，我们选取一个不变式，使它和终止循环的条件一起，推出我们想要的结果。

::: proposition prop:asy-binary-search (二分查找既正确又快速)
在长度为$n \ge 1$的有序列表中，二分查找若$x$存在于列表中，则返回其位置$x$，否则返回“未找到”。它最多进行$\lfloor \log_2 n \rfloor + 1$轮操作。
:::

::: proof
不变量是：如果$x$在列表中，则$x = a_i$对某个$i$成立，且$\mathit{lo} \le i < \mathit{hi}$成立。初始时，$\mathit{lo} = 0$和$\mathit{hi} = n$成立。假设在一轮不返回的操作前该不变量成立。若$a_{\mathit{mid}} < x$，则对所有$i \le \mathit{mid}$都有$a_i \le a_{\mathit{mid}} < x$，因为列表已排序。因此$x$不在位置$\mathit{mid}$之前，新的区间从$\mathit{mid} + 1$到$\mathit{hi}$仍包含$x$的所有位置。若$a_{\mathit{mid}} > x$，则同样地，$x$不在位置$\mathit{mid}$及之后的任何位置上，设置$\mathit{hi} = \mathit{mid}$后仍保持该不变量。

该算法仅在$a_{\mathit{mid}} = x$时返回$\mathit{mid}$，因此返回的位置是正确的。如果循环终止，则$\mathit{lo} \ge \mathit{hi}$，没有位置$i$满足$\mathit{lo} \le i < \mathit{hi}$，而不变式说明$x$不在列表中。

现在我们来计算轮次。设$L = \mathit{hi} - \mathit{lo}$为一轮开始前区间的长度，设$h = \lfloor L/2 \rfloor$，因此有$\mathit{mid} = \mathit{lo} + h$。左部分的长度是$h$，右部分的长度是$L - h - 1 \le h$。所以一轮之后，长度最多为$\lfloor L/2 \rfloor$。经过$k$轮后，长度最多为$\lfloor n / 2^k \rfloor$，因为$\lfloor \lfloor m/2 \rfloor / 2 \rfloor = \lfloor m/4 \rfloor$，依此类推。设$k = \lfloor \log_2 n \rfloor + 1$。则有$2^k > n$，因此经过$k$轮后，长度变为0，循环停止，除非在此之前已返回。
:::

::: lean prop:asy-binary-search
:::

对于一个百万个名字的有序列表，二分查找最多需要$\lfloor \log_2 10^6 \rfloor + 1 = 20$次比较，而线性查找可能需要一百万次。在@exr:asy-binary-cost中你证明了某些搜索需要全部$\lfloor \log_2 n \rfloor + 1$轮。

::: pitfall pit:asy-mid-overflow (计算中点)
第3行计算的是$\mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor$而非$\lfloor (\mathit{lo} + \mathit{hi})/2 \rfloor$。在数学中，两者相等。但在固定大小整数的程序中，当列表较长时，和$\mathit{lo} + \mathit{hi}$可能超过最大整数，而$\mathit{hi} - \mathit{lo}$不会。
:::

## 步骤与秒数

步骤数量可以预测时间的增长情况，但无法确定具体的时间。第四节测量了两个Go程序的运行时间，并将测量结果与步骤数量进行比较。对于大规模输入，步骤数量的增长决定了哪个算法更快，第二、三节提供了比较增长速度的工具。

::: check chk:asy-cost
1. 线性搜索在最好情况下需要多少次比较？当$x$在列表中时，最坏情况下的比较次数是多少？
2. 在 @fig:binary-search 的列表上对 $x = 40$ 执行二分查找。它与 $x$ 比较哪些元素，以及它返回什么结果？
3. 在证明@prop:asy-binary-search时，为何区间右侧部分永远不超过左侧部分？
:::
