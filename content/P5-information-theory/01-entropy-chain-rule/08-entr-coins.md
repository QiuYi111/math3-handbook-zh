---
title: 用抛硬币生成一个分布
---

你有一枚公平硬币，需要生成一个随机字母：$a$的概率为$\frac13$，$b$的概率为$\frac23$。抛掷固定次数做不到这一点，因为$n$次抛掷只能得到$2^{-n}$的倍数作为概率。但你可以选择在随机时刻停止。平均需要抛掷多少次？

## 抛掷树

这类方法是一棵树。每个节点要么是叶子，要么有两个子节点，分别对应一次抛掷的两种结果。树可以是无限的。游走从根出发，在每个节点处抛硬币，直到到达某个叶子。节点的深度是从根出发走过的步数，因此游走到达深度为$d$的某个节点的概率是$2^{-d}$。我们始终假设游走以概率1到达某个叶子。游走最多到达一个叶子，因此这意味着
$$ \sum_{\ell} 2^{-d(\ell)} = 1 , $$
其中求和遍历所有叶子$\ell$，而$d(\ell)$是叶子的深度。在每个深度$d$上至多有$2^d$个叶子，因此所有叶子构成可数集。

::: lemma lem:entr-tree (叶子的熵) {lean="none: planned"}
设树中的游走以概率1到达某个叶子。设$L$是这个叶子，$N$是抛掷次数。则$H(L) = \mathbb{E}[N]$。当两者都为无穷时，这也成立。
:::

::: proof
叶子$\ell$的概率是$2^{-d(\ell)}$，在那里$N = d(\ell)$。所以
$$ H(L) = \sum_\ell 2^{-d(\ell)} \log 2^{d(\ell)} = \sum_\ell 2^{-d(\ell)} d(\ell) = \mathbb{E}[N] . $$
这是同一个非负项的级数。
:::

现在在每个叶子上写一个字母。如果对每个$x$，写有字母$x$的叶子概率总和为$p(x)$，那么这棵树就生成分布$p$。在@fig:entr-coins中，字母$a$和$b$沿着一条无限路径交替出现。字母$b$的概率为$\frac12 + \frac18 + \frac1{32} + \cdots = \frac23$，而$a$的概率为$\frac14 + \frac1{16} + \cdots = \frac13$。每个深度$k \ge 1$上都恰好有一个叶子，所以平均抛掷次数为$\sum k \, 2^{-k} = 2$。字母的熵是$h(\frac13) = 0.918$，叶子的熵是2。叶子知道的信息比字母多。

::: figure fig:entr-coins {fig=p5-entr-coins width=0.85}
一棵树，生成$a$的概率为$\frac13$，生成$b$的概率为$\frac23$。这棵树无限延伸，每个深度上都有一个叶子。$\frac13 = 0.010101\ldots$和$\frac23 = 0.101010\ldots$的二进制数字告诉我们每个深度上写的是哪个字母。
:::

## 分布所需的代价

::: theorem thm:entr-coins (用抛硬币生成分布) {lean="none: planned"}
设$p$是有限或可数集合上的一个分布。

1. 对于每一棵生成$p$的树，平均抛掷次数至少为$H(p)$。
2. 若$H(p) < \infty$，则存在一棵树生成$p$，且平均抛掷次数小于$H(p) + 2$。
:::

这是唐纳德·克努斯与安德鲁·尧的定理@knuthyao1976。第2部分的树来自二进制数字。将每个概率写成$p(x) = \sum_{k \ge 0} b_k(x) 2^{-k}$，使用0和1这两个数字。如果$p(x)$是某个$2^{-k}$的倍数，则采用有限形式，即$\frac12 = 0.1$而非$0.0111\ldots$。数字$b_0(x)$仅在$p(x) = 1$时为1。树在深度$k$处为每个数字$b_k(x) = 1$生成一个带有字母$x$的叶子。

::: proof
*第1部分.* 设$\ell$是写有字母$x$的叶子。它的概率是字母$x$概率的一部分，因此$2^{-d(\ell)} \le p(x)$，从而$d(\ell) \ge \log(1/p(x))$。对所有叶子求平均，先对写有字母$x$的叶子求：
$$ \mathbb{E}[N] = \sum_x \sum_{\ell \text{ has } x} 2^{-d(\ell)} d(\ell) \ge \sum_{x : p(x) > 0} p(x) \log \frac1{p(x)} = H(p) . $$

*第2部分：这棵树存在。* 设$n_k = \sum_x b_k(x)$为深度$k$处所需的叶子数。所有项都是非负的，所以
$$ \sum_{k \ge 0} n_k 2^{-k} = \sum_x p(x) = 1 , $$
每个$n_k$都是有限的。若$n_0 = 1$，则有一个字母的概率为1。树只有根，无需抛掷。设$n_0 = 0$。我们逐层构造这棵树。假设低于$k$的各深度都已处理完毕，深度$k - 1$处有$r$个节点不是叶子。那么在深度$k$处有$2r$个节点。到达深度$k$的概率是$2r \cdot 2^{-k}$，这正是上面各叶子剩余的概率：
$$ 2 r \cdot 2^{-k} = 1 - \sum_{j < k} n_j 2^{-j} = \sum_{j \ge k} n_j 2^{-j} \ge n_k 2^{-k} . $$
所以$n_k \le 2r$，足以容纳这$n_k$个叶子。深度$k$处的其余节点各有两个子节点。若没有剩余节点，树就完成了。所有叶子的概率总和为1，所以游走以概率1结束。字母$x$的概率为$\sum_k b_k(x) 2^{-k} = p(x)$。

*第2部分：平均深度。* 字母$x$给平均深度增加$\nu(p(x))$，其中$\nu(p) = \sum_k k \, b_k 2^{-k}$，对$p = \sum_k b_k 2^{-k}$成立。我们断言
$$ \nu(p) < p \log \frac1p + 2p \qquad \text{for } 0 < p \le 1 . $$ {#eq:entr-digits}
当$p = 1$时，这是$0 < 2$。设$0 < p < 1$，并设第一个1出现在$m \ge 1$位。凡是有限形式存在之处，我们都采用了有限形式，所以$p < 2^{-(m-1)}$，且$p \log(1/p) > (m - 1) p$。因此
$$ \nu(p) - p \log \frac1p - 2p < \nu(p) - (m + 1) p = \sum_{k \ge m} (k - m - 1) \, b_k 2^{-k} . $$
第$k = m$位给出$-2^{-m}$，第$k = m + 1$位给出0。后面的各位$k = m + i$（$i \ge 2$）至多给出
$$ \sum_{i \ge 2} (i - 1) 2^{-m-i} = 2^{-m} \cdot \frac12 \sum_{j \ge 1} j \, 2^{-j} = 2^{-m} . $$
所以和至多为0，且@eq:entr-digits成立。

现在对$p$的支撑集求和@eq:entr-digits。右边是有限的总和$H(p) + 2$。两边的差对每个字母都是正的，所以它们的和也是正的，即使字母有无穷多个也是如此。因此$\mathbb{E}[N] = \sum_x \nu(p(x)) < H(p) + 2$。
:::

设$H(p)$为有限值。那么第1部分中取等号的充要条件是：支撑集中的每个字母恰有一个叶子，因为此时$2^{-d(\ell)} = p(x)$。这样的树存在，当且仅当每个正概率都具有形式$2^{-d}$，其中$d \ge 0$为整数。八匹马就是这种情况。在@exr:entr-optimal-tree中你证明：数字树对每一个分布都是最优的。所以最少平均抛掷次数是$\sum_x \nu(p(x))$。

::: example ex:entr-die-coins (用硬币掷出骰子)
一种方法是抛掷三次，使用八种结果中的六种，出现另外两种时重新开始。每轮成功的概率是$\frac34$，所以平均需要$3 \cdot \frac43 = 4$次抛掷。

数字树更好。我们有$\frac16 = 0.0010101\ldots$，其中数字1出现在第3、5、7等位置上。所以在这些深度的每一层都有六个叶子，并且
$$ \mathbb{E}[N] = 6 \Big( \frac38 + \frac5{32} + \frac7{128} + \cdots \Big) = \frac{11}3 = 3.667 . $$
熵是$\log 6 = 2.585$。节省来自第一种方法丢弃的两种结果：它们仍然是一个公平比特。
:::

定理中的数字2可以更小吗？不可以。对于分布$(2^{-n}, 1 - 2^{-n})$，$1 - 2^{-n}$的各位数字是$n$个1，最优树的平均值为$2 - 2^{1-n}$。当$n = 10$时，这个值是1.998，但熵只有$h(2^{-10}) = 0.011$。对于单个字母，代价可能远离熵。对于长词，情况就不是这样了。设$H(X)$为有限值。要在一棵树中生成$n$个相互独立的$X$的副本，平均需要少于$n H(X) + 2$次抛掷（@ex:entr-copies）。所以每个字母的代价小于$H(X) + \frac2n$。

## 程序

程序不存储这棵树。它保存`node`，即当前深度各节点中该节点的序号，并让叶子排在最前面。如果序号小于$n_k$，游走就已经到达一个叶子。

```go file=examples/P5/entropy/entropy.go region=walk
// Walk makes a letter x with the chance w[x]/total, where total is the sum
// of the weights, and says how many fair flips it used.
func Walk(w []int, flip func() int) (letter, flips int) {
    total := 0
    rest := make([]int, len(w))
    for x := range w {
        total += w[x]
        rest[x] = w[x]
    }
    node := 0 // our place among the free nodes and leaves of this depth
    for depth := 0; ; depth++ {
        for x := range rest {
            if rest[x] >= total { // the digit of p(x) at this place is 1
                rest[x] -= total
                if node == 0 {
                    return x, depth
                }
                node--
            }
            rest[x] *= 2
        }
        node = 2*node + flip()
    }
}
```

::: check chk:entr-coins
1. 画出分布$(\frac12, \frac14, \frac18, \frac18)$的最优树。它的平均深度是多少？
2. $\frac38$和$\frac58$的二进制数字分别是0.011和0.101。计算分布$(\frac38, \frac58)$的最少平均抛掷次数，并与$h(\frac38) = 0.954$比较。
3. 为什么证明需要二进制数字的有限形式？
:::
