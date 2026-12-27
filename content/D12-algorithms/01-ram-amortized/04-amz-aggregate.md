---
title: 聚合分析
---

一个二进制计数器从 0 开始，每次加 1。加 1 时，把末尾连续的 1 都变成 0，再把最低位的一个 0 变成 1。从 7 = 0111 到 8 = 1000 翻转了四位，从 15 到 16 翻转了五位。因此，有$k$位的计数器，一次加 1 最多翻转$k$位。现在统计前 16 次加 1 的翻转次数，如@fig:amz-counter所示。翻转次数依次为$1, 2, 1, 3, 1, 2, 1, 4, \dots$，总计 31，平均每次少于 2。

::: figure fig:amz-counter {fig=d12-amz-counter width=0.95}
二进制计数器在 16 次加 1 后每一位的情况，第 0 位在底部。阴影格表示该位在这次加 1 中被翻转，各列下方是翻转次数。第$j$位每$2^j$次加 1 翻转一次，所以总计为$16 + 8 + 4 + 2 + 1 = 31$。
:::

## 摊余成本

一个数据结构从状态$D_0$开始，经过一系列操作后变为状态$D_1, D_2, \dots$。设$c_i$为第$i$次操作的实际代价。对每个$c_i$单独设定一个上界可能过大，例如计数器的情况。程序真正需要的是对总代价的上界。

::: definition def:amz-amortized-cost (摊余成本)
为每个操作$i$赋予一个数$\hat{c}_i$，该数由操作类型及操作前的状态决定。每个$\hat{c}_i$称为操作$i$的**摊销成本**，如果从$D_0$开始的每一个操作序列都满足，对每个$m$成立。
$$ \sum_{i=1}^{m} c_i \le \sum_{i=1}^{m} \hat{c}_i . $$
:::

::: lean def:amz-amortized-cost
:::

增量操作的摊还代价为 2，意味着对每个序列：$m$次加 1 的开销至多为$2m$。单次加 1 的开销可能超过 2，但这时前面有些加 1 的开销会更小。摊还代价给出的是序列的最坏情况界，不用概率。

最简便的方法叫**聚合分析**：对任意$m$个操作组成的序列，界定总代价$T(m)$，并给每个操作分配摊还代价$T(m)/m$。接下来两节再介绍两种方法，它们可以给不同种类的操作分配不同的摊还代价。

## 二进制计数器

::: algorithm alg:amz-counter (二进制计数器的加 1 操作)
输入：计数器的各位$b_0, b_1, \dots, b_{k-1}$，其中$b_0$是最低位。

1. 设 $j = 0$
2. while $j < k$ 且 $b_j = 1$：
3. $\quad$令$b_j = 0$，并令$j = j + 1$
4. 若$j = k$：添加新位$b_k$，并令$k = k + 1$
5. 令$b_j = 1$
:::

::: theorem thm:amz-counter (统计翻转次数)
从 0 开始启动一个二进制计数器。然后 $n$ 将恰好翻转 $2n - s(n)$ 位，其中 $s(n)$ 是 $n$ 的二进制形式中 1 的个数。特别地，它们翻转的位数少于 $2n$ 位。
:::

::: proof
从$i - 1$到$i$的增量会翻转比特$0, 1, \dots, t$，其中$t$是$i - 1$末尾1的个数。这些1变为0，因此$i$末尾恰好有$t$个0。所以，增量会恰好翻转比特$j$当且仅当$2^j$整除$i$。在$1, \dots, n$中，有$\lfloor n/2^j \rfloor$个$2^j$的倍数，因此总数为$\sum_{j \geq 0} \lfloor n/2^j \rfloor$。

写出 $n = \sum_t d_t 2^t$ 的二进制数字 $d_t$。然后 $\lfloor n/2^j \rfloor = \sum_{t \geq j} d_t 2^{t-j}$。在对 $j$ 的求和中，数字 $d_t$ 有因子 $2^t + 2^{t-1} + \dots + 1 = 2^{t+1} - 1$。因此总和为 $\sum_t d_t (2^{t+1} - 1) = 2n - s(n)$。由于 $s(n) \geq 1$ 对于 $n \geq 1$，总和小于 $2n$。
:::

::: lean thm:amz-counter
:::

兰兰的方法`Increment`遵循@alg:amz-counter。它保持切片中的位，从最低位开始：

```go file=examples/D12/amortized/counter.go region=increment
i := 0
for i < len(c.bits) && c.bits[i] { // the trailing ones become zeros
    c.bits[i] = false
    i++
}
if i == len(c.bits) {
    c.bits = append(c.bits, false)
}
c.bits[i] = true // the lowest zero becomes a one
```

包装的检测会检查每一个$n \le 10^5$的精确数量$2n - s(n)$。

## 一个支持多弹出操作的栈

栈有 push、pop 两种操作，还有第三种操作 multipop($k$)，它弹出$\min(k, \text{size})$个元素。push 和 pop 的代价都是 1，multipop($k$)的代价等于它弹出的元素个数。$m - 1$次 push 之后，一次 multipop 可能需要$m - 1$的代价，所以单个操作的界约为$m$。

::: example ex:amz-multipop (具有多弹出操作的栈)
从空栈开始，执行任意$m$个操作。每个元素在被 push 之后最多被弹出一次，无论是被 pop 还是被 multipop 弹出。所以被弹出的元素个数不超过 push 的次数，而 push 的次数不超过$m$。总代价是 push 加上被弹出的元素数，至多为$2m$。因此每个操作的摊还代价为 2，尽管一次 multipop 可能需要$m - 1$的代价。
:::

## 动态数组

**动态数组**把元素放在一块固定大小$c$的内存中，这个大小称为容量；当内存块满时，它就扩大。对已满的块执行 append 时，会申请一块两倍大小的新块，并把$n$个元素复制进去。delete 会移除最后一个元素；如果块中元素少于容量的四分之一，就缩为原来的一半。每个被写入或复制的元素计一步，申请新块不计步数。在字长 RAM 上，申请新块需要$O(1)$步，并且伴随一次写入，所以计数最多相差一个常数因子。

::: algorithm alg:amz-dynamic-array (动态数组)
输入：一个块$A[1..c]$，存放元素$A[1], \dots, A[n]$，初始时$c = n = 0$。

1. 附上（$x$）：
2. $\quad$若$n = c$：把$A[1..n]$复制到大小为$\max(1, 2c)$的新块中，并把$c$设为该大小
3. $\quad$令$n = n + 1$，并令$A[n] = x$
4. Delete，要求$n \geq 1$：
5. $\quad$令$x = A[n]$，并令$n = n - 1$
6. $\quad$若$4n < c$：把$A[1..n]$复制到大小为$\lfloor c/2 \rfloor$的新块中，并把$c$设为该大小
7. $\quad$返回 $x$
:::

容量始终是 0 或 2 的幂。下面是 Go 中的追加实现：

```go file=examples/D12/amortized/array.go region=append
if d.n == len(d.block) { // full: move to a block twice as large
    d.move(max(1, 2*len(d.block)))
}
d.block[d.n] = x
d.n++
d.Steps++
```

::: theorem thm:amz-dynamic-array (向动态数组添加元素)
从一个空的动态数组开始。随后$n$次追加的成本少于$3n$步。
:::

::: proof
当只发生追加操作时，进行$i$次追加后的容量是不小于$i$的最小 2 的幂。因此，第$i$次追加恰好会在$i - 1$为 0 或 2 的幂时发现块已满，并复制$i - 1$个元素。第$n$次追加的复制成本为
$$ \sum_{0 \le j \le \log_2 (n-1)} 2^j = 2^{\lfloor \log_2 (n - 1) \rfloor + 1} - 1 < 2(n - 1) $$
当$n \geq 2$时，成本为若干步；当$n = 1$时，成本为 0 步。写入的成本为$n$步。总成本少于$3n$。
:::

::: lean thm:amz-dynamic-array
:::

@fig:amz-opening展示了 64 次追加：总成本为 127 步，前$i$次成本的平均值在$i = 33$处至多为$32/11 \approx 2.91$。上界 3 不需要翻倍因子 2。因子$g > 1$给出上界$(2g - 1)/(g - 1)$，如@exr:amz-growth-three-halves和@exr:amz-growth-compute所示。删除操作需要更小心地处理，@sec:amz-potential讨论了它们。

::: check chk:amz-aggregate
1. 从 0 递增到 100 的过程中，总共翻转了多少位？使用$100 = 1100100_2$。
2. 依次进行 6 次压栈、一次 multipop(4)、3 次压栈和一次 multipop(10)。这次操作序列的成本是多少？@ex:amz-multipop给出的上界是多少？
3. 在向一个空的动态数组中执行100次追加操作后，其容量是多少？共复制了多少个项目？
:::
