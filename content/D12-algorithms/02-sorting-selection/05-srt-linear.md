---
title: 线性时间排序
---

@sec:srt-lower-bound中的下界适用于只通过比较来获知关键字的方法。许多关键字是较小的整数，如年龄、成绩或较长关键字的各位数字。算法可以把关键字用作数组索引，这样一步可能有$k$种结果，而不只是两种。本节用这种方法在线性时间内排序整数，并用线性期望时间排序随机实数。

## 计数排序

假设关键字是$\{0, 1, \dots, k - 1\}$中的整数。数一数每个关键字对应多少条记录。然后，关键字为$v$的记录放在所有关键字较小的记录之后。

::: algorithm alg:srt-counting-sort (计数排序)
1. 给定记录$a_0, \dots, a_{n-1}$，其关键字在$\{0, \dots, k - 1\}$中。令$c_0 = c_1 = \dots = c_k = 0$。
2. 对$i = 0$到$n - 1$，将$c_{v+1}$加 1，其中$v$是$a_i$的关键字。
3. 对$v = 1$到$k$，将$c_{v-1}$加到$c_v$上。
4. 对$i = 0$到$n - 1$，按此顺序：
5. | 令$v$为$a_i$的关键字；将$a_i$放入$b_{c_v}$，并将$c_v$加 1。
6. 返回 $b_0, \dots, b_{n-1}$
:::

第3行之后，$c_v$是关键字小于$v$的记录数，也就是关键字$v$在输出中的首个位置。第5行按输入顺序，从左向右填入每个关键字的位置。所以，**计数排序**返回按关键字排好序的记录，而且是稳定的。它完全不比较关键字。第1行和第3行需要$O(k)$步，第2、4、5行需要$O(n)$步，所以方法运行$O(n + k)$步。它需要数组$b$和$k + 1$个计数器，所以不是原地排序。当$k = O(n)$时，它很快。

```go file=examples/D12/sorting/sorting.go region=counting-sort
func CountingSort(a []Item, k int) []Item {
    count := make([]int, k+1)
    for _, x := range a {
        count[x.Key+1]++
    }
    for v := 1; v <= k; v++ {
        count[v] += count[v-1] // count[v] = number of keys < v
    }
    out := make([]Item, len(a))
    for _, x := range a {
        out[count[x.Key]] = x
        count[x.Key]++
    }
    return out
}
```

稳定性是该方法的要点，而不是附带效果。如果第4行从$i = n - 1$向下到0，且第5行从右边填入位置，方法仍然是稳定的。如果第4行向下，而第5行从左边填入，就会颠倒关键字相等的记录的顺序。下面没有稳定排序时，基数排序会失败。

## 基数排序

$b$进制的$d$位关键字形如$x = x_{d-1} b^{d-1} + \dots + x_1 b + x_0$，各位为$0 \le x_t < b$。它的范围是$\{0, \dots, b^d - 1\}$；当$d$很大时，这个范围对计数排序来说太大了。**基数排序**改为一次只排一位数字，从最后一位开始，也就是最不重要的那一位。这个顺序看起来是反的，但每一趟都是稳定的，所以能保留前面各趟的成果。

::: algorithm alg:srt-radix-sort (基数排序)
1. 给定记录，其关键字是$b$进制的$d$位数：
2. 对$t = 0$到$d - 1$：
3. | 用计数排序（@alg:srt-counting-sort）按第$x_t$位数字排序记录，取$k = b$
:::

::: proposition prop:srt-radix-correct (基数排序是正确的) {lean="none: the proof needs radix sort as a sequence of stable sorts on the digits, which this library has not stated yet"}
第$t$趟@alg:srt-radix-sort结束后，记录按最后$t + 1$位数字排序，即按$x \bmod b^{t+1}$排序。所以$d$趟后就排好序了。该方法运行$O(d(n + b))$步。
:::

::: proof
我们对$t$用归纳法。第$t = 0$趟结束后，记录按$x_0 = x \bmod b$排序。设$t \ge 1$，并设$x$和$y$是两个关键字，且$x \bmod b^{t+1} < y \bmod b^{t+1}$。若$x_t < y_t$，第$t$趟把$x$排在$y$前面。若$x_t = y_t$，则$x \bmod b^t < y \bmod b^t$，由归纳假设，第$t - 1$趟后$x$就在$y$前面。第$t$趟是稳定的，且两位数字$x_t$和$y_t$相等，所以$x$仍在$y$前。两种情况下$x$都在$y$前。由计数排序的分析，每趟需要$O(n + b)$步，共$d$趟。
:::

@fig:srt-radix展示了三位数的十个数经过三趟排序的情况。第一趟后，末位是 1 的三个数保持输入顺序。第二趟按中间位排序，中间位相同的数保持原来的顺序。

::: figure fig:srt-radix {fig=d12-srt-radix width=0.75}
十进制 radix sort 对十个三位数进行排序。每列是完成一次稳定排序后的列表，按粗体数字进行排序：最后一位数字，然后是中间一位数字，再是首位数字。在对中间位数字进行排序后，列表按最后两位数字排序；经过第三次排序后，列表完全有序。
:::

```go file=examples/D12/sorting/sorting.go region=radix-sort
func RadixSort(a []int, base, d int) []int {
    out, p := append([]int(nil), a...), 1
    for pass := 0; pass < d; pass++ {
        count := make([]int, base+1)
        for _, x := range out {
            count[x/p%base+1]++
        }
        for v := 1; v <= base; v++ {
            count[v] += count[v-1]
        }
        next := make([]int, len(out))
        for _, x := range out {
            g := x / p % base
            next[count[g]] = x
            count[g]++
        }
        out, p = next, p*base
    }
    return out
}
```

进制可自由选择。取$b = n$，则$\{0, \dots, n^c - 1\}$中的关键字有$c$位，基数排序运行$O(cn)$步。所以，不超过$n$的某个固定次幂的$n$个整数可以在线性时间内排序。这样的整数有$c \log_2 n$个二进制位，而 RAM 的一个字至少有$\log_2 n$位（@def:amz-word-ram），所以该整数至多占$c$个字。第10章在一个对字符串后缀排序的算法的每一趟中都用到这一点。

## 桶排序

现在假设关键字是$[0, 1)$中的实数，相互独立且均匀抽取。设$n$个桶，其中桶$i$存放$[i/n, (i + 1)/n)$中的关键字。把每个关键字$x$放入桶$\lfloor nx \rfloor$，用插入排序对各桶排序，再按顺序连接各桶。这就是**桶排序**。它对任何输入都正确，因为任一桶中的关键字都小于其后各桶中的所有关键字。其代价取决于各桶的大小。

```go file=examples/D12/sorting/sorting.go region=bucket-sort
func BucketSort(a []float64) ([]float64, []int) {
    n := len(a)
    b := make([][]float64, n)
    for _, x := range a {
        i := int(x * float64(n))
        b[i] = append(b[i], x)
    }
    out := make([]float64, 0, n)
    sizes := make([]int, n)
    for i, bucket := range b {
        for j := 1; j < len(bucket); j++ {
            for k := j; k > 0 && bucket[k-1] > bucket[k]; k-- {
                bucket[k-1], bucket[k] = bucket[k], bucket[k-1]
            }
        }
        sizes[i] = len(bucket)
        out = append(out, bucket...)
    }
    return out, sizes
}
```

::: proposition prop:srt-bucket-expected (桶排序的期望代价) {lean="none: this library has no bucket sort yet, and the proof needs the mean of the square of a binomial count"}
设$n$个关键字独立且在$[0, 1)$上均匀分布，令$n_i$为桶$i$中的关键字个数。则对每个$i$有$\mathbb{E}[n_i^2] = 2 - 1/n$。所以桶排序平均至多比较$(n - 1)/2$次，期望运行$O(n)$步。
:::

::: proof
令$X_j$为事件“关键字$j$落入桶$i$”的指示变量。它的概率是该桶区间的长度$1/n$。于是$n_i = \sum_j X_j$，并且
$$
n_i^2 = \sum_{j} X_j^2 + \sum_{j \ne l} X_j X_l = \sum_j X_j + \sum_{j \ne l} X_j X_l ,
$$
因为$X_j^2 = X_j$。当$j \ne l$时，关键字相互独立，所以$\mathbb{E}[X_j X_l] = \mathbb{P}(X_j = 1)\,\mathbb{P}(X_l = 1) = 1/n^2$。由期望的线性性质，
$$
\mathbb{E}[n_i^2] = n \cdot \frac1n + n(n - 1) \cdot \frac{1}{n^2} = 2 - \frac1n .
$$
插入排序对$m$个关键字至多比较$m(m - 1)/2$次。所以比较次数的期望至多为
$$
\sum_{i=0}^{n-1} \frac{\mathbb{E}[n_i^2] - \mathbb{E}[n_i]}{2} = n \cdot \frac{(2 - 1/n) - 1}{2} = \frac{n - 1}{2} .
$$
其他步骤，即把关键字放入桶和连接各桶，需要$O(n)$步。
:::

$n_i$的均值为1，$n_i^2$的均值小于2。所以各桶平均较小，尽管少数桶含多个关键字。Go 测试在 2000 次运行中检查了$n = 100$时的$\mathbb{E}[n_0^2]$。

::: pitfall pit:srt-bucket-uniform (桶排序需要分散的键值)
@prop:srt-bucket-expected是对随机输入取平均，并且利用了均匀分布。如果所有$n$个关键字都落入$[0, 1/n)$，它们全都进入桶0，插入排序至多比较$n(n-1)/2$次。如果关键字的分布已知，且桶可以据此设置，桶排序效果很好；但对于对手选定的关键字，它就不起作用。
:::

::: check chk:srt-linear
1. 对关键字$2, 0, 3, 2, 0, 1, 2$用$k = 4$运行计数排序。写出第3行之后的计数器。
2. 用基数排序（基数为10）对$47, 12, 40, 17, 42$进行排序，并写出每轮之后的列表。
3. 如果每一趟都用不稳定的排序，基数排序为什么会失败？举一个含两个关键字的例子。
:::
