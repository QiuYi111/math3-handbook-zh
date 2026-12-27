---
title: 汉氏不等式
---

在开头部分，三对变量各自的熵是三个变量合在一起时熵的两倍。对于$n$个变量，每次去掉一个变量。这样，每个变量都出现在$n$个较短的列表中，共$n - 1$个。

我们用 $X_{\setminus i}$ 表示 $X_{[n] \setminus \{i\}}$，即除 $X_i$ 外的所有变量的列表。

::: theorem thm:shea-han (汉氏不等式) {lean="none: not in Mathlib"}
设$n \ge 1$，并设$X_1, \ldots, X_n$的取值于有限字母表中。则
$$ (n - 1) \, H(X_1, \ldots, X_n) \le \sum_{i=1}^n H(X_{\setminus i}) . $$ {#eq:shea-han}
:::

这是**汉氏不等式**。当$n = 1$时，两边都是 0。当$n = 2$时，它就是次可加性。

::: proof
固定 $i$，并使用 @thm:shea-submodular的第2部分来处理 $S = [i]$ 和 $T = [n] \setminus \{i\}$。并集是 $[n]$，交集是 $[i - 1]$，所以
$$ H(X_{[n]}) + H(X_{[i-1]}) \le H(X_{[i]}) + H(X_{\setminus i}) . $$
把这$n$个不等式相加。$H(X_{[i]}) - H(X_{[i-1]})$对$i = 1, \ldots, n$求和，得到$H(X_{[n]}) - H(X_\emptyset) = H(X_{[n]})$。所以$n H(X_{[n]}) \le H(X_{[n]}) + \sum_i H(X_{\setminus i})$。
:::

::: example ex:shea-han-numbers (三个比特)
在@ex:shea-table中，三组每组的熵均为1.5，且$2 \cdot 2 \le 4.5$。对于比特$X_1$、$X_2$和$X_1 + X_2$模2而言，每组的熵为2，因此三比特组合的熵也为2。然后$2 \cdot 2 \le 6$。如果三个比特相互独立且公平，则两边均为6。
:::

## 按集合大小求平均

汉氏不等式比较大小为$n$的集合与大小为$n - 1$的集合。同样的步骤适用于任意两个相邻的大小。对$k = 1, \ldots, n$，令
$$ h_k = \frac1k \cdot \frac1{\binom nk} \sum_{|S| = k} H(X_S) , \qquad g_k = \frac1k \cdot \frac1{\binom nk} \sum_{|S| = k} H(X_S \mid X_{[n] \setminus S}) . $$ {#eq:shea-averages}
求和遍历所有满足$S \subseteq [n]$且含$k$个元素的集合。因此$h_k$是从$k$个变量中随机取一个集合时，平均每个变量的熵。数$g_k$是已知其余所有变量时的同样平均值。当$k = n$时，没有别的变量需要知道，并且$h_n = g_n = \frac1n H(X_1, \ldots, X_n)$。

::: theorem thm:shea-han-averages (集合上的平均值) {lean="none: not in Mathlib"}
设$X_1, \ldots, X_n$的取值在有限字母表中。则
$$ g_1 \le g_2 \le \cdots \le g_n = \frac{H(X_1, \ldots, X_n)}n = h_n \le h_{n-1} \le \cdots \le h_1 . $$
:::

::: proof
设$1 \le k < n$。我们比较大小为$k$的集合与大小为$k + 1$的集合。

*计算$h_k$的个数。* 设$W$有$k + 1$个元素。$X_i$满足$i \in W$的 Han 不等式为：$k H(X_W) \le \sum_{i \in W} H(X_{W \setminus \{i\}})$。对所有这样的$W$求和。大小为$k$的集合$S$作为$W \setminus \{i\}$恰好出现$n - k$次，每次对应$S$外的一个$i$。因此
$$ k \sum_{|W| = k+1} H(X_W) \le (n - k) \sum_{|S| = k} H(X_S) . $$
由@eq:shea-averages，左边是$k (k + 1) \binom n{k+1} h_{k+1}$，右边是$(n - k) \, k \binom nk h_k$。因子$(k + 1) \binom n{k+1}$和$(n - k) \binom nk$相等：它们都数的是集合$W$和元素$i \in W$组成的对。因此$h_{k+1} \le h_k$。

*数$g_k$。* 设$W$有$k + 1$个元素，并设$Z = X_{[n] \setminus W}$。对$i \in W$，链式法则给出$H(X_{W \setminus \{i\}} \mid X_i, Z) = H(X_W \mid Z) - H(X_i \mid Z)$。把上式对$i \in W$求和。带条件的次可加性在@cor:entr-subadditivity中是对两个变量给出的，归纳可推广到更多变量。它说的是$\sum_{i \in W} H(X_i \mid Z) \ge H(X_W \mid Z)$。所以
$$ \sum_{i \in W} H(X_{W \setminus \{i\}} \mid X_i, Z) \le (k + 1) H(X_W \mid Z) - H(X_W \mid Z) = k H(X_W \mid Z) . $$
条件$(X_i, Z)$是$W \setminus \{i\}$之外所有变量的列表。对所有$W$求和，并像之前一样计数。这给出$(n - k) \, k \binom nk g_k \le k (k + 1) \binom n{k+1} g_{k+1}$，所以$g_k \le g_{k+1}$。
:::

::: example ex:shea-averages (两张表)
对于@ex:shea-table，$h_1 = \frac13(0.811 + 1 + 0.811) = 0.874$，$h_2 = \frac12 \cdot 1.5 = 0.75$和$h_3 = \frac23 = 0.667$。从上方看，数降到$H(X_1, X_2, X_3)/3$。从下方看，$g_1 = 2 - 1.5 = 0.5$，$g_2 = \frac12 \cdot \frac13 (1.189 + 1 + 1.189) = 0.563$，$g_3 = 0.667$。

@fig:shea-averages展示了两个四比特分布的$h_k$和$g_k$。在第二个分布中，三个比特独立且均匀，第四个是它们的模 2 和。任取四个比特中的三个，看起来都像独立均匀的比特，而在数$h_k$中，只有$h_4 = 0.75$表明它们并非如此。
:::

::: figure fig:shea-averages {fig=p5-shea-averages width=1.0 panels=2}
四个比特的平均值$h_k$（实心点）和$g_k$（空心点）。左：由$0000$、$0001$、$0011$、$0111$、$1111$组成的均匀词。右：三个独立均匀的比特及其模 2 和。两幅图中，两条线都在$k = 4$处相交，交点值为$H(X_1, \ldots, X_4)/4$。
:::

这些平均值对文件说明了什么？把一段文本切成小块，设$X_i$是随机一块中第$i$个位置的字母。如果你只能从$n$个位置中随机保留$k$个，那么平均而言，你保留的熵至少是$\frac kn$的部分，因为$k h_k \ge \frac kn H(X_1, \ldots, X_n)$。如果你随即丢掉$k$个位置，那么在已知剩下的部分时，你丢掉的平均是$k g_k \le \frac kn H(X_1, \ldots, X_n)$。

`examples/P5/shearer`中的函数`Averages`从熵$H(X_S)$的列表`h`计算出$h_k$。函数`SubsetEntropies`从分布表给出`h`，其中数`s`的各位标记$S$的元素。

```go file=examples/P5/shearer/shearer.go region=averages
// Averages returns h_1, ..., h_n: the mean of H(X_S) over the sets S with k
// elements, divided by k. The number h[s] is the entropy of the set s.
func Averages(h []float64) []float64 {
    n := bits.Len(uint(len(h))) - 1
    sum := make([]float64, n+1)
    sets := make([]float64, n+1)
    for s, value := range h {
        k := bits.OnesCount(uint(s))
        sum[k] += value
        sets[k]++
    }
    for k := 1; k <= n; k++ {
        sum[k] /= sets[k] * float64(k)
    }
    return sum[1:]
}
```

::: check chk:shea-han
1. 四个变量对每个$i$都有$H(X_{\setminus i}) = 3$。$H(X_1, \ldots, X_4)$最大能是多少？
2. 设$X_1 = X_2$是一个公平的比特，设$X_3$是另一个与$X_1$独立的公平比特。求$h_1, h_2, h_3$和$g_1, g_2, g_3$。
3. 假设 $h_1 = h_n$。这说明了关于这些变量的什么情况？
:::
