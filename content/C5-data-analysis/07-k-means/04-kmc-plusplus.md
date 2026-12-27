---
title: k-means++（k均值++）
---

均匀起点会把中心放在点密集的地方。好的起点还应该到达那些又小又远的组。Arthur 和 Vassilvitskii 提出，每个新中心被选中的概率随它到已选中心的距离增大而增大 [@arthur2007]。

::: definition def:kmc-plusplus (k-means++ 初始化)
设 $M$ 为非空的中心集合。对点 $x$，设 $D(x) = \min_{m \in M} \lVert x - m \rVert$。**k-means++** 初始化从这些点中选出 $k$ 个中心。第一个中心是均匀选出的一个点。只要选出的中心还不到 $k$ 个，下一个中心就选 $x_i$，其概率为
$$ \frac{D(x_i)^2}{\sum_{l=1}^{n} D(x_l)^2} , $$ {#eq:kmc-d2}
其中 $D$ 表示到目前为止所选的各中心。这种规则称为 $D^2$ 抽样。
:::

::: lean def:kmc-plusplus
:::

一个已作为中心的点具有$D = 0$，因此不会被选两次。如果所有$D(x_l)$都为0，点的数量少于$k$个不同的点，程序便会停止。随后，Lloyd算法从$k$个种子点开始。

::: algorithm alg:kmc-plusplus (k-means++ 初始化方法)
1. 从$\{1, \dots, n\}$中均匀地选取$c$，并设定$M \leftarrow (x_c)$
2. $d_i \leftarrow \lVert x_i - x_c \rVert^2$ 用于 $i = 1, \dots, n$
3. while $M$ 的中心数少于 $k$：
4. | 从 $[0, d_1 + \dots + d_n)$ 中均匀抽取 $u$
5. | $c \leftarrow$ 最小的索引具有 $d_1 + \dots + d_c > u$
6. | 把$x_c$追加到$M$中，并对每个$i$设$d_i \leftarrow \min(d_i, \lVert x_i - x_c \rVert^2)$
7. 返回 $M$
:::

第4行和第5行按@eq:kmc-d2的方式，通过$d_i$的累加和抽取$c$。第6行不断更新$d_i = D(x_i)^2$，所以初始化的代价为$O(nkp)$次运算，与Lloyd算法的一步相当。包`cluster`中的函数`SeedPlusPlus`按照这些步骤实现。

```go file=examples/C5/cluster/kmeans.go region=kmc-plusplus
n := len(X)
M := [][]float64{append([]float64(nil), X[r.Intn(n)]...)}
d2 := make([]float64, n)
for i, x := range X {
    d2[i] = SqDist(x, M[0])
}
cum := make([]float64, n)
for len(M) < k {
    total := 0.0
    for i := range d2 {
        total += d2[i]
        cum[i] = total
    }
    u, c := r.Float()*total, 0
    for c < n-1 && cum[c] <= u { // the first point with cum[c] > u
        c++
    }
    M = append(M, append([]float64(nil), X[c]...))
    for i, x := range X {
        d2[i] = math.Min(d2[i], SqDist(x, X[c]))
    }
}
```

## 保证

::: theorem thm:kmc-plusplus (Arthur和Vassilvitskii) {lean="none: Mathlib has no model of the k-means++ seeding as a random sequence of centres, over which the proof runs its induction; lem:kmc-uncovered-cluster is stated for one step"}
设$M$为k-means++初始化的$k$中心。则
$$ E \, \varphi(M) \le 8 (\ln k + 2) \, W_k . $$
:::

我们陈述该定理而不给出证明，@exr:kmc-plusplus中给出了证明。该界针对Lloyd算法开始前的种子。由@thm:kmc-lloyd-terminates的第1部分，Lloyd算法只能降低代价，因为种子的$\varphi$就是以种子为中心进行第一次划分的代价。Arthur和Vassilvitskii还给出了需要阶为$\log k$的因子的数据。均匀抽取的种子不具有这样的界。两个靠得很近的组和一个很远的点能使比值任意大（@chk:kmc-plusplus）。

证明依据关于最优划分中一个簇$A$的两个引理。对索引集$A$和中心集$M$，记$\varphi_A(M) = \sum_{i \in A} \min_{m \in M} \lVert x_i - m \rVert^2$为$\varphi(M)$中来自$A$的部分。第一个引理讨论第一个中心，它均匀选取。

::: lemma lem:kmc-first-centre (第一个中心)
设$A$为非空索引集，$a$从$A$中均匀选出。则$E \, \varphi_A(\{x_a\}) = 2 W(A)$。
:::

::: proof
由@eq:kmc-pairs，
$$ E \, \varphi_A(\{x_a\}) = \frac{1}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert^2 = 2 W(A) . $$
:::

::: lean lem:kmc-first-centre
:::

第二个引理表明，后选的中心效果几乎一样好，尽管它是按@eq:kmc-d2抽取而非均匀抽取。已知$D^2$抽样选到$A$中的一个点时，该点是$x_a$的概率为$D(x_a)^2 / \sum_{i \in A} D(x_i)^2$。

::: lemma lem:kmc-uncovered-cluster (没有中心的簇)
设$M$为中心集，$A$为索引集，且$\sum_{i \in A} D(x_i)^2 > 0$。以概率$D(x_a)^2 / \sum_{i \in A} D(x_i)^2$选取$a \in A$。则
$$ E \, \varphi_A(M \cup \{x_a\}) \le 8 W(A) . $$
:::

::: proof
$x_a$ 加入中心后，点 $x_i$ 的成本为 $\min \bigl( D(x_i), \lVert x_i - x_a \rVert \bigr)^2$。固定 $a$。对于每个 $l \in A$，三角不等式给出 $D(x_a) \le D(x_l) + \lVert x_l - x_a \rVert$，且 $(s + t)^2 \le 2 s^2 + 2 t^2$ 给出 $D(x_a)^2 \le 2 D(x_l)^2 + 2 \lVert x_l - x_a \rVert^2$。对 $l \in A$ 求平均值为
$$ D(x_a)^2 \le \frac{2}{|A|} \sum_{l \in A} D(x_l)^2 + \frac{2}{|A|} \sum_{l \in A} \lVert x_l - x_a \rVert^2 . $$
令$\Sigma = \sum_{l \in A} D(x_l)^2$。则
$$ E \, \varphi_A(M \cup \{x_a\}) = \sum_{a \in A} \frac{D(x_a)^2}{\Sigma} \sum_{i \in A} \min \bigl( D(x_i), \lVert x_i - x_a \rVert \bigr)^2 . $$
将$D(x_a)^2$代入其上界。在第一部分中，用$\lVert x_i - x_a \rVert^2$从下方界住最小值，第二部分中用$D(x_i)^2$界住。第一部分变为$\frac{2}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert^2$。在第二部分中，因子$\sum_{i \in A} D(x_i)^2 = \Sigma$被约去，变为$\frac{2}{|A|} \sum_{a \in A} \sum_{l \in A} \lVert x_l - x_a \rVert^2$。由@eq:kmc-pairs可知，每一部分均为$2 \cdot 2 W(A)$，因此总和至多为$8 W(A)$。
:::

::: lean lem:kmc-uncovered-cluster
:::

由各引理，对没有中心的最优簇数作归纳，定理得证。一次抽取可能落在已有中心的簇中，这些浪费的抽取用调和数$H_{k-1} = 1 + \frac12 + \dots + \frac{1}{k-1} \le 1 + \ln k$把因子8放大$1 + H_{k-1}$倍，由此得到$8 (\ln k + 2)$。

## 一个已知最优解的测试

为了比较初始化方法，我们需要已知最优解的数据。@fig:kmc-plusplus的模拟数据有九组，每组点数从10到50，步长为5，共270个点，均匀分布在以$(20 i, 20 j)$（$i, j = 0, 1, 2$）为圆心、半径为1的圆盘内。各组满足$W^* = 130.36$，不同组中的两点至少相距$\Delta = 18.13$。

这些组构成$k = 9$的最优划分。考虑一个至多9个簇的划分。如果每个簇都落在一个组内，那么每组都需要一个自己的簇，该划分就是这些组。否则某个簇$C$含有至少两个组的点。设$q$为它来自同一组的点的最大个数。至少有$|C|(|C| - q)$对来自不同组的点（均在$C$中），每对的距离平方至少为$\Delta^2$。由@eq:kmc-pairs，
$$ W(C) \ge \frac{1}{2 |C|} \, |C| (|C| - q) \, \Delta^2 \ge \frac{\Delta^2}{2} = 164.41 > W^* . $$

@fig:kmc-plusplus用均匀选取的种子运行Lloyd算法100次，用k-means++种子也运行100次。均匀种子有4次达到最优解，它与$W^*$之比的平均值为63.56，最差为176.34。k-means++种子有94次达到最优解，比值平均为2.16，最差为22.57。k-means++种子在Lloyd算法开始前的平均代价为$4.29 W^*$，远低于@thm:kmc-plusplus的界$8 (\ln 9 + 2) = 33.58$。均匀种子的平均代价为$243.65 W^*$。

::: figure fig:kmc-plusplus {fig=c5-kmc-plusplus width=0.8}
Lloyd算法最终代价与最优解之比$W / W^*$在对数尺度上的分布，基于100次均匀种子运行和100次k-means++种子运行。每个箱体跨度覆盖比值的中间一半，中位数画成一条线，须线伸到最小和最大比值。每个点是一个比值。中位数分别为57.67和1。
:::

::: check chk:kmc-plusplus
1. 目前的中心点是数轴上的 0 和 10，其他点是 1、4 和 9。求$D^2$抽样选取每个点的概率。
2. 为什么从种子运行Lloyd算法后，@thm:kmc-plusplus的界仍然成立？
3. 数据为 0 处的 $m$ 点、1 处的 $m$ 点以及一个 $L$ 点，$k = 2$ 和 $L$ 为大值。求 $W_2$。证明两个均匀种子遗漏 $L$ 处点的概率为 $(2m - 1)/(2m + 1)$，且这些种子的代价至少为 $(L - 1)^2$。
:::
