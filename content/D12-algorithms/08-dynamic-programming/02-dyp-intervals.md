---
title: 加权区间调度
---

## 各个请求上的取值

第七章通过最早结束时间选择了最大的一组不相交区间（@alg:grd-interval-scheduling）。现在每个请求$j$都有一个值$v_j > 0$，例如它所支付的租金，而礼堂希望获得总价值最大的结果。输入是$n$个半开区间$[s_j, f_j)$及其对应的值$v_j$，目标是选出一组两两不相交的区间，使其值的总和最大。

尚无已知的贪心规则能奏效。@fig:dyp-weighted-intervals展示了八个请求。按最早完成时间规则，会选择请求1、4和6，其值为$7 + 6 + 3 = 16$。按最大价值优先规则，会先选2，再选8，值同样为16。最优集合是$\{1, 4, 8\}$，其值为20。早期看似合理的选择，可能阻碍后面高价值请求的选取，只有比较两种情况才能确定结果。

::: figure fig:dyp-weighted-intervals {fig=d12-dyp-weighted-intervals width=0.95}
八个请求，按完成时间编号，其值为$v_j$。一条虚线连接请求$j$的开始到请求$p(j)$的结束，即在时间$s_j$前完成的最后一个请求。各列给出$v_j$、$p(j)$和$\mathrm{OPT}(j)$。最优集合$\{1, 4, 8\}$以斜体颜色标出，其值为20。
:::

## 递推关系

给请求编号，使得$f_1 \le f_2 \le \dots \le f_n$。对于每个$j$，令$p(j)$为满足$f_i \le s_j$的最大$i < j$，若不存在则为0。请求$1, \dots, p(j)$恰好是在$j$开始前结束的那些请求，因为这些请求都在$j$之前，而结束时间是递增的。令$\mathrm{OPT}(j)$为$1, \dots, j$中一组互不相交请求的最大值，其中$\mathrm{OPT}(0) = 0$。子问题是$n + 1$个前缀。

::: proposition prop:dyp-weighted-intervals (加权区间的递推关系)
对于$j = 1, \dots, n$，
$$
\mathrm{OPT}(j) = \max\bigl(\mathrm{OPT}(j - 1),\ v_j + \mathrm{OPT}(p(j))\bigr).
$$
:::

::: proof
两项都是$1, \dots, j$中某些集合的值。对$\mathrm{OPT}(j - 1)$最优的那个集合是其中一项。对$1, \dots, p(j)$最优的集合再加上$j$，构成另一个集合，因为它的所有请求都在$s_j$前完成。所以$\mathrm{OPT}(j)$至少等于这两个值的最大值。

对于另一个方向，设$O$是$1, \dots, j$中的一个最优集合。若$j \notin O$，则$O$包含在$1, \dots, j - 1$中，其值至多为$\mathrm{OPT}(j - 1)$。若$j \in O$，取其中任意另一个请求$i \in O$。那么$i < j$，所以$f_i \le f_j$。两者互不相交，因此$f_i \le s_j$或$f_j \le s_i$。后一种情况会得到$f_j \le s_i < f_i \le f_j$，这是不可能的。所以$f_i \le s_j$且$i \le p(j)$。因此$O \setminus \{j\}$是$1, \dots, p(j)$中的一个集合，其值至多为$\mathrm{OPT}(p(j))$，而$O$的值至多为$v_j + \mathrm{OPT}(p(j))$。
:::

::: lean prop:dyp-weighted-intervals
:::

证明的形式与本章所有证明相同。在最优解中，要么包含最后一个请求，要么不包含。无论哪种情况，其余部分都是某个子问题的解，而且必须是最优解；否则可以用更好的解替换它。

::: algorithm alg:dyp-weighted-intervals (加权区间调度)
输入：请求$[s_j, f_j)$，其值为$v_j > 0$。

1. 将请求排序，使得$f_1 \le \dots \le f_n$
2. 对于$j = 1, \dots, n$：通过二分查找在$f_1, \dots, f_{j-1}$中寻找$s_j$以得到$p(j)$
3. 设$M[0] = 0$；对$j = 1, \dots, n$，设$M[j] = \max(M[j-1], v_j + M[p(j)])$
4. 设$j = n$，$A = \emptyset$；当$j > 0$时：
5. $\quad$若 $v_j + M[p(j)] \ge M[j - 1]$：将 $j$加至 $A$，并设定 $j = p(j)$
6. $\quad$ 否则设置 $j = j - 1$
7. 返回$M[n]$和$A$
:::

排序和$n$的二分查找需要$O(n \log n)$步。表格和回溯过程需要$O(n)$步，因为每个条目都使用了两个更早的条目。在@fig:dyp-weighted-intervals中，表格是$7, 9, 9, 13, 13, 16, 18, 20$。回溯从$j = 8$开始：$v_8 + M[4] = 7 + 13 = 20 \ge 18$，因此请求8在集合中且为$j = p(8) = 4$。接着$6 + M[1] = 13 \ge 9$，所以4在集合中且为$j = 1$，而$7 + 0 \ge 0$将1加入集合。最终集合是$\{1, 4, 8\}$。

Go 函数`WeightedIntervals`按完成时间对索引排序，并用`sort.Search`求出$p(j)$。代码清单就是表格和回溯过程。

```go file=examples/D12/dynprog/intervals.go region=weighted-intervals
opt := make([]int, n+1) // opt[j] is the best value of the first j jobs
for j := 1; j <= n; j++ {
    opt[j] = max(opt[j-1], jobs[idx[j-1]].V+opt[p[j]])
}
var chosen []int
for j := n; j > 0; { // walk back through the table
    if jobs[idx[j-1]].V+opt[p[j]] >= opt[j-1] { // job j is in an optimal set
        chosen = append(chosen, idx[j-1])
        j = p[j]
    } else {
        j--
    }
}
```

回退过程是正确的，因为有 @prop:dyp-weighted-intervals 的证明。如果 $v_j + M[p(j)] \ge M[j-1]$，则在 $1, \dots, j$ 中存在一个最优集合包含 $j$，其余部分是 $1, \dots, p(j)$ 中的一个最优集合。否则，不存在包含 $j$ 的最优集合。因此，不需要第二个选择表：回退过程再次比较相同的两个数值。

## 分段最小二乘法

用同样的子问题可以解决拟合问题。要点$(x_1, y_1), \dots, (x_n, y_n)$满足$x_1 < \dots < x_n$，用一条由若干线段组成的曲线来拟合。每段用最小二乘法拟合一组连续的点，并加一个惩罚项$c > 0$。记$e(i, j)$为穿过点$i, \dots, j$的一条直线的最小二乘误差。前$j$个点的最佳代价满足
$$
\mathrm{OPT}(j) = \min_{1 \le i \le j} \bigl(e(i, j) + c + \mathrm{OPT}(i - 1)\bigr), \qquad \mathrm{OPT}(0) = 0,
$$
因为最后一段覆盖点$i, \dots, j$，其中$i$取某个值。这里每个子问题要考虑$j$种选择，而不是两种。一旦知道了$n(n+1)/2$个误差$e(i, j)$，根据@prop:dyp-memo-cost，填表需要$O(n^2)$步。

::: check chk:dyp-intervals
1. 请求$[0, 3)$、$[2, 5)$、$[4, 7)$、$[6, 9)$的值分别为$2, 5, 3, 5$。求$p(j)$、表格和一个最优集合。
2. 为什么 @alg:dyp-weighted-intervals 按完成时间排序而不是按开始时间？
3. 当所有值都为$v_j = 1$时，回溯得到的集合与@alg:grd-interval-scheduling得到的是否相同？
:::
