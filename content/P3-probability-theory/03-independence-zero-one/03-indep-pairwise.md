---
title: 两两独立不等于相互独立
---

独立 σ-代数的定义要求对每个有限子族成立乘积法则，而不只是对两两成立。P1 用两枚硬币说明，两两成立的条件更弱（@prop:pairwise-not-mutual）。本节把这个例子变成一个工具。它从$k$个公平比特出发，构造出$2^k - 1$个两两独立的比特，而两两独立对某些计算已经够用。

::: example ex:indep-xor (两个比特的异或)
设$B_1$和$B_2$为相互独立的公平比特，设$B_3 = B_1 \oplus B_2$为其和对$2$取模，即异或。四种结果$(B_1, B_2) = (0, 0), (0, 1), (1, 0), (1, 1)$的概率均为$\frac14$，且$B_3$在这些结果上取值为$0, 1, 1, 0$。

考虑事件$E_1 = \{B_1 = 1\}$、$E_2 = \{B_2 = 1\}$和$E_3 = \{B_3 = 1\}$。每个事件包含四个可能结果中的两个，因此其概率为$\frac12$。每两个事件恰好共享一个结果，所以每两个事件的交集概率为$\frac14 = \frac12 \cdot \frac12$。但$E_1 \cap E_2 \cap E_3$是空集，因为$B_1 = B_2 = 1$导致了$B_3 = 0$。所以$\mathbb{P}(E_1 \cap E_2 \cap E_3) = 0 \ne \frac18$。事件“两枚硬币结果一致”是P1的补事件$E_3^c$。
:::

@fig:indep-xor在四个结果上画出了三个事件。

::: figure fig:indep-xor {fig=p3-indep-xor width=1.0 panels=3}
两个公平比特的四个结果。(a) 事件$E_1 = \{B_1 = 1\}$。(b) 事件$E_2 = \{B_2 = 1\}$。(c) 事件$E_3 = \{B_1 \oplus B_2 = 1\}$。每两个事件恰好共享一个结果，三个事件没有共同结果。
:::

所以$B_1$、$B_2$和$B_3$两两独立，并且每一个都是另外两个的函数。同样的构造对更多比特也适用。

::: definition def:indep-pairwise-family ($k$个两两独立的比特族)
设$B_1, \ldots, B_k$为相互独立的公平比特。对每个非空集合$S \subseteq \{1, \ldots, k\}$，令
$$ Y_S = \sum_{i \in S} B_i \bmod 2 . $$
这$2^k - 1$个比特$Y_S$构成$k$个两两独立的比特族。当$k = 2$时，它们是$B_1$、$B_2$和$B_1 \oplus B_2$。
:::

::: proposition prop:indep-xor (该族是两两独立的)
1. 每个$Y_S$都是公平比特。
2. 对于不同的非空集合$S$和$T$，比特$Y_S$和$Y_T$是独立的。
3. 当$k \ge 2$时，该族不是相互独立的：对不同的非空集合$S$和$T$，满足$U = S \mathbin{\triangle} T$时，有$Y_U = Y_S \oplus Y_T$，并且$\mathbb{P}(Y_S = Y_T = Y_U = 1) = 0$。
:::

::: proof
把种子写成$x = (B_1, \ldots, B_k)$，它是$\{0, 1\}^k$中的一个均匀点。共有$2^k$个种子，每个的概率为$2^{-k}$，所以每条断言都是种子数的计数。

第 1 部分：取$i \in S$。改变比特$B_i$的映射是$\{0, 1\}^k$上的双射，并且它改变$Y_S$。所以恰好有一半的种子满足$Y_S = 1$。

第 2 部分：两个集合不同，所以其中一个含有另一个没有的元素。不妨设$i \in S \setminus T$；另一种情形相同。对$Y_T$的每个取值$b$，满足$Y_T = b$的种子在改变$B_i$下封闭，因为$i \notin T$。在这些种子上，改变$B_i$会改变$Y_S$，所以其中一半满足$Y_S = 1$。由第 1 部分，满足$Y_T = b$的种子有$2^{k-1}$个，所以$(Y_S, Y_T)$的四个取值各有$2^{k-2}$个种子。这就是概率$\frac14 = \frac12 \cdot \frac12$。

第 3 部分：对每个满足$i \in S \cap T$的$B_i$，它在$Y_S + Y_T$中出现两次，所以$Y_S \oplus Y_T = Y_U$。如果$Y_S = Y_T = 1$，那么$Y_U = 0$。集合$U$非空，因为$S \ne T$。
:::

程序对$k = 2, \ldots, 6$通过数种子来检验第 2 部分，从而也检验第 1 部分。它在一个三重掩码集合$k = 3$上检验第 3 部分。对$k$个比特，程序使用$S$的掩码，即$1$到$2^k - 1$的一个数，以及$x$中位于$S$的那些比特的奇偶性。

::: algorithm alg:indep-pairwise-bits (两两独立的比特)
输入：种子$x \in \{0, 1\}^k$，编码为$0$到$2^k - 1$的数；以及掩码$s$，取值为$1$到$2^k - 1$。

1. 计算$x$在$s$各位上的值：$x$与$s$的按位与。
2. 数出其中等于$1$的比特个数。
3. 返回这个数除以$2$的余数，即比特$Y_S(x)$。

为了检验两个掩码$s \ne t$的两两独立性，对所有$2^k$个种子分别统计$(Y_S, Y_T)$的四个取值。每个计数都必须等于$2^{k-2}$。
:::

```go file=examples/P3/zeroone/zeroone.go region=pairwise
return bits.OnesCount(s&x) & 1 // the parity of the bits of x in S
```

## 方差仍然相加

和的方差只需要变量两两之间的项。

::: proposition prop:indep-variance-pairwise (两两独立时方差可加)
设$X_1, \ldots, X_n$两两独立且具有有限方差，则
$$ \operatorname{Var}(X_1 + \cdots + X_n) = \operatorname{Var}(X_1) + \cdots + \operatorname{Var}(X_n) . $$
:::

::: proof
由@thm:variance-of-sum，和的方差为$\sum_i \operatorname{Var}(X_i) + 2 \sum_{i < j} \operatorname{Cov}(X_i, X_j)$。当$i \ne j$时，变量$X_i$和$X_j$独立，所以由@prop:indep-mean-product得$\mathbb{E}[X_i X_j] = \mathbb{E}[X_i] \, \mathbb{E}[X_j]$，而每个协方差为$0$。
:::

因此，切比雪夫不等式，以及 P1 的弱大数定律（@thm:weak-law），对两两独立变量也成立。Etemadi 于 1981 年证明了：对具有相同分布、均值有限的变量，即使是强大数定律也成立；N6 给出了他的证明（@thm:fub-strong-law）。

::: example ex:indep-sum-pairwise (两两独立但分布奇特的求和)
取$k = 3$，以及$7$个比特的和$Z = \sum_S Y_S$。由@prop:indep-variance-pairwise，有$\mathbb{E}[Z] = \frac72$和$\operatorname{Var}(Z) = 7 \cdot \frac14 = \frac74$。对于$7$个相互独立的公平比特，其和服从二项分布，均值和方差相同，取值为$0$到$7$。

$Z$的分布与二项分布相差甚远。当种子$x = 0$时，所有比特都是$0$。当种子$x \ne 0$时，在$\{1, 2, 3\}$的$8$个子集$S$中，恰好一半含有奇数个满足$x$为$1$的位置，且空集不在其中。所以$Z = 4$。$Z$的分布为$\mathbb{P}(Z = 0) = \frac18$和$\mathbb{P}(Z = 4) = \frac78$。其方差为$16 \cdot \frac78 - \frac{49}{4} = \frac74$，与命题一致。程序对$k = 2, \ldots, 5$求出了分布$\mathbb{P}(Z = 0) = 2^{-k}$和$\mathbb{P}(Z = 2^{k-1}) = 1 - 2^{-k}$。两两独立保留了均值和方差，却丢掉了分布的形状。
:::

## 更少的随机比特

一个只用随机比特两两组合的随机算法，可以用两两独立的比特族来运行。这样，生成$2^k - 1$个比特只需要$k$个真正的随机比特，而且$2^k$个种子可以依次尝试。最好的种子至少和平均值一样好。这种方法消除了算法中的随机性，称为去随机化。

::: example ex:indep-max-cut (彼得森图的大割)
对图的一个割是对其顶点进行两种颜色的着色，其大小是两端颜色不同的边的数量。给每个顶点赋予一个公平的随机比特。当一条边的两个比特不同时，这条边就被割开，此时概率为$\frac12$，前提是这两个比特相互独立。因此，割的平均大小是边数的一半，这只需要成对独立性即可。

彼得森图有 $10$ 个顶点和 $15$ 条边。在 $k = 4$ 中有 $15$ 位 $Y_S$，顶点 $v$ 获取位 $Y_S$，掩码为 $s = v + 1$。在 $16$ 个种子上，割的大小为
$$ 0, 11, 9, 8, 10, 7, 7, 8, 7, 8, 6, 7, 5, 8, 8, 11 , $$
其平均值为$\frac{120}{16} = 7.5 = \frac{15}{2}$。因此某些种子会产生至少$8$的割。最优种子产生$11$，对所有$2^{10}$种着色进行搜索发现，最大的割是$12$。具有$10$个独立比特的随机着色需要$10$个随机比特；成对独立族需要$4$，而对种子的搜索不需要任何比特。
:::

```go file=examples/P3/zeroone/zeroone.go region=cut
cuts := make([]int, 1<<k)
for x := uint(0); x < 1<<k; x++ {
    for _, e := range edges {
        a := PairwiseBit(uint(e[0]+1), x)
        b := PairwiseBit(uint(e[1]+1), x)
        cuts[x] += a ^ b // the edge is cut when the colours differ
    }
}
return cuts
```

::: check chk:indep-pairwise
1. 对于$k = 3$，列出种子$x = (1, 0, 1)$的七个比特$Y_S$，并检查其中四个是$1$。
2. 设$X_1, \ldots, X_n$两两独立，均值为$\mu$，方差为$\sigma^2$。给出$\mathbb{P}(|\bar X_n - \mu| \ge \varepsilon)$的界限。
3. 在@ex:indep-max-cut中，为何不同顶点的掩码必须不同？
:::
