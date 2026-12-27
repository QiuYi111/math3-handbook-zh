---
title: 背包问题与子集和问题
---

## 0-1 背包

第 7 章说明过，按单位重量价值做贪心选择在 0-1 背包问题中并不奏效，而且没有任何交换步骤能补救（@sec:grd-failures）。当重量都是整数时，可以用物品和容量构成的表格来求解。

::: definition def:dyp-knapsack (背包问题)
**背包问题**的输入是 $n$ 个物品，第 $i$ 个物品有整数重量 $w_i \ge 1$ 和价值 $v_i \ge 0$，以及一个整数容量 $W \ge 0$。若物品集合 $S$ 满足 $\sum_{i \in S} w_i \le W$，则称它*可行*。目标是在可行集合中找到价值 $\sum_{i \in S} v_i$ 最大的一个。
:::

::: lean def:dyp-knapsack
:::

子问题使用前$i$项物品以及较小的容量。设$K(i, w)$为在$1, \dots, i$中，总重量不超过$w$的物品集合中的最大价值，对于$0 \le i \le n$和$0 \le w \le W$。

::: theorem thm:dyp-knapsack (背包表)
$K(0, w) = 0$ 对所有 $w$。对于 $i \ge 1$，若 $K(i, w) = K(i - 1, w)$，则 $w_i > w$，否则
$$
K(i, w) = \max\bigl(K(i - 1, w),\ v_i + K(i - 1, w - w_i)\bigr).
$$
所以@alg:dyp-knapsack在$O(nW)$步内找出最佳值$K(n, W)$和最优集合。
:::

::: proof
没有物品时，只剩下空集，其价值为 0。设 $i \ge 1$，设 $S$是 $1, \dots, i$中在容量为 $w$时的最佳集合。若 $i \notin S$，则 $S$是 $1, \dots, i - 1$中的一个集合，其容量为 $w$，因此其价值至多为 $K(i-1, w)$。若 $i \in S$，则 $w_i \le w$，且 $S \setminus \{i\}$是 $1, \dots, i - 1$中的一个集合，其重量至多为 $w - w_i$。因此，$S$的价值至多为 $v_i + K(i - 1, w - w_i)$。反之，$(i - 1, w)$的最佳集合对 $(i, w)$可行，当 $w_i \le w$时，将 $(i - 1, w - w_i)$的最佳集合与物品 $i$结合后也仍然可行。因此，$K(i, w)$是所有允许项的最大值。该表有 $(n + 1)(W + 1)$个条目，每个条目由上一行的两个条目在 $O(1)$步内得到。
:::

::: lean thm:dyp-knapsack
:::

::: algorithm alg:dyp-knapsack (0-1 背包问题)
输入：重量 $w_1, \dots, w_n \ge 1$、价值 $v_1, \dots, v_n \ge 0$ 和容量 $W$，都是整数。

1. 对所有 $w = 0, \dots, W$，令 $K(0, w) = 0$
2. 对于$i = 1, \dots, n$，对于$w = 0, \dots, W$：通过@thm:dyp-knapsack计算$K(i, w)$。
3. 令 $w = W$，$S = \emptyset$；对 $i = n, n - 1, \dots, 1$：
4. $\quad$若 $K(i, w) \ne K(i - 1, w)$：把 $i$ 加入 $S$，并令 $w = w - w_i$
5. 返回 $K(n, W)$ 和 $S$
:::

在第 4 步中，从第 $i - 1$ 行到第 $i$ 行的值发生变化，说明 $(i, w)$ 的每个最优集合都包含物品 $i$。所以回溯是从最优集合中选出各物品，共需 $O(n)$ 步。

@fig:dyp-knapsack 给出了五件物品的表格。最后一行是 $0, 4, 9, 13, 13, 13, 14, 18, 18, 19, 19$。按单位重量价值贪心选择，会依次取物品 2、1、3，总重量为 7，此时物品 4 和物品 5 都装不下，于是停止，价值为 18。而表格算出的是 19。Go 函数 `Knapsack` 填出的是同一张表。

::: figure fig:dyp-knapsack {fig=d12-dyp-knapsack width=0.9}
表格$K(i, w)$列出五件物品，其重量与价值分别为$(1, 4)$、$(2, 9)$、$(4, 5)$、$(5, 3)$、$(6, 6)$，容量为10。深色单元格表示更大的价值。从$(5, 10)$回溯时，按强调色单元格取出物品，因此最优集合为物品1、2和5，总重量为9，总价值为19。
:::

```go file=examples/D12/dynprog/knapsack.go region=knapsack
k := make([][]int, n+1) // k[i][w] is the best value of the first i items within weight w
for i := range k {
    k[i] = make([]int, c+1)
}
for i := 1; i <= n; i++ {
    it := items[i-1]
    for w := 0; w <= c; w++ {
        k[i][w] = k[i-1][w] // leave item i out
        if it.W <= w {
            k[i][w] = max(k[i][w], k[i-1][w-it.W]+it.V) // or take it
        }
    }
}
```

## 子集和

**子集和问题**询问：对于正整数$a_1, \dots, a_n$和目标值$t$，是否存在$a_i$的一个子集，其和为$t$。这是背包问题中当$w_i = v_i = a_i$和$W = t$取特定值时的情形，答案为“是”当且仅当$K(n, t) = t$。一个真值表即可解决。设$R_i$为$a_1, \dots, a_i$的所有子集的和中不超过$t$的部分。则$R_0 = \{0\}$和$R_i = R_{i-1} \cup \{s + a_i : s \in R_{i-1}\}$在$t$处截断。一个包含$t + 1$个真值的数组可表示$R_i$，若循环对$s$的遍历方向向下进行：此时每次读取的项$s - a_i$仍属于$R_{i-1}$。

```go file=examples/D12/dynprog/knapsack.go region=subset-sum
reach := make([]bool, t+1) // reach[s] is true when some subset of the items so far sums to s
reach[0] = true
for _, x := range a {
    for s := t; s >= x; s-- { // downwards, so that each item is used once
        reach[s] = reach[s] || reach[s-x]
    }
}
```

对于$3, 5, 7$，所有不超过15的子集和是$0, 3, 5, 7, 8, 10, 12, 15$，所以目标值11的答案是否。

## 伪多项式时间

这个界$O(nW)$看起来像多项式，但它不是输入规模的多项式。容量$W$只需约$\log_2 W$位来表示。因此，含$n$个物品、每个物品重量不超过$W$的实例，其长度约为$n \log_2 W$位，而$W$可能随这一长度呈指数增长。当有50个物品、每个物品的重量需要60位时，输入只有几千位，但表格约有$50 \cdot 2^{60}$个条目。

::: definition def:dyp-pseudo-polynomial (伪多项式时间)
设算法的输入中包含整数，并令$U$为这些整数中绝对值的最大值。若算法的步数至多是$U$与输入长度的多项式，则称该算法运行于**伪多项式时间**。
:::

::: lean def:dyp-pseudo-polynomial
:::

背包表和子集和表都在伪多项式时间内运行。当数值较小时，例如当$W \le n^2$时，或者数值用一进制表示时，它们在多项式时间内运行。第12章证明了子集和问题是NP完全的。因此，若有一个关于输入二进制长度的子集和多项式算法，也就为NP中的每个问题提供了多项式算法。该表并不与此矛盾，因为它的时间随数值$t$增长，而不是随该数值的位数（@exr:dyp-subset-sum-pseudo）增长。

::: check chk:dyp-knapsack
1. 填写表格$K(i, w)$，其中各物品为$(2, 3)$、$(3, 4)$、$(4, 5)$，容量为5。
2. 在子集和数组中，如果遍历$s$的循环从小到大进行，会出什么问题？试取$a_1 = 2$、$t = 4$。
3. @sec:dyp-subproblems中的斐波那契数表，在输入$n$的长度意义下是多项式时间的吗？
:::
