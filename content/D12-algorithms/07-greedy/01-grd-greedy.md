---
title: 贪心选择
---

## 区间调度

给定 $n$ 个请求。请求 $i$ 是时间段上的半开区间 $[s_i, f_i)$，开始时间 $s_i$ 小于结束时间 $f_i$。如果两个请求的区间不相交，即一个结束时不晚于另一个开始，就称它们兼容。**区间调度** 问题要求找出两两兼容的请求组成的最大集合。在 @fig:grd-opening 中，答案包含六个请求。

贪心规则选一个请求，删掉与它重叠的请求，然后重复。可以想到好几种规则。最早开始的请求可能很长，把其他请求全都挡住。最短的请求可能同时与两个彼此兼容的请求重叠。@exr:grd-earliest-start和@exr:grd-shortest给出了小规模输入，说明这两种规则会失败。可行的规则是选最早结束的请求。它把场地尽早空出来，留给其余的请求。

::: algorithm alg:grd-interval-scheduling (最早完成时间)
输入：区间 $[s_1, f_1), \dots, [s_n, f_n)$。

1. 将区间排序，使得 $f_1 \le f_2 \le \dots \le f_n$
2. 设$A = \emptyset$和$\ell = -\infty$，$A$中最后一个区间的结束时间
3. 对于$i = 1, \dots, n$：
4. $\quad$若 $s_i \ge \ell$：将 $i$加至 $A$，并设定 $\ell = f_i$
5. 返回 $A$
:::

排序需要 $O(n \log n)$ 步，循环需要 $O(n)$ 步。每个区间在 $A$ 中都从前一个区间的结束位置或之后开始，因此 $A$ 是两两兼容的。Go 函数 `Schedule` 按索引的排序顺序运行循环。

```go file=examples/D12/greedy/intervals.go region=schedule
var chosen []int
last := -1 << 62        // the finish time of the last chosen interval
for _, i := range idx { // the intervals by increasing finish time
    if iv[i].S >= last { // compatible with all chosen intervals
        chosen = append(chosen, i)
        last = iv[i].F
    }
}
```

## 贪心解始终保持领先

为什么$A$可以尽可能大？将$A$与任意一个相容集合$O$比较。把两个集合都按结束时间排列。按贪心规则，对每个$r$，$A$中的第$r$个区间都不晚于$O$中的第$r$个区间结束。因此，$A$每一步都领先于$O$，$O$不可能包含超过$A$个区间。@fig:grd-stays-ahead展示了两个含四个区间的最优集合。在每一步比较中，贪心集合的结束时间都提前一个单位。

::: figure fig:grd-stays-ahead {fig=d12-grd-stays-ahead width=0.95}
区间 $a = [0, 2)$、$b = [1, 3)$、$c = [2, 5)$、$d = [3, 6)$、$e = [5, 8)$、$f = [6, 9)$、$g = [8, 10)$ 和 $h = [9, 11)$。最早完成时间选择 $a, c, e, g$。集合 $b, d, f, h$ 也是最优解。虚线连接第 $r$ 个完成时间，贪心选择永远不会更晚。
:::

::: theorem thm:grd-interval-scheduling (最早完成时间是最佳的。)
设$A = \{i_1, \dots, i_k\}$为@alg:grd-interval-scheduling的输出，满足$f_{i_1} \le \dots \le f_{i_k}$，且设$O = \{j_1, \dots, j_m\}$为任意一组两两相容的区间，满足$f_{j_1} \le \dots \le f_{j_m}$。则对$r = 1, \dots, \min(k, m)$有$f_{i_r} \le f_{j_r}$，且$m \le k$成立。因此$A$是最大的相容集合。
:::

::: proof
$O$中的区间互不相交，因此按结束时间排列时，每个区间的开始时间都不早于前一个区间的结束时间：$s_{j_r} \ge f_{j_{r-1}}$。

我们通过关于$r$的归纳法证明$f_{i_r} \le f_{j_r}$。对于$r = 1$，该算法添加排序列表中的第一个区间，它所有区间的结束时间最短，因此$f_{i_1} \le f_{j_1}$。设$r \ge 2$，并假设$f_{i_{r-1}} \le f_{j_{r-1}}$。则$s_{j_r} \ge f_{j_{r-1}} \ge f_{i_{r-1}}$，因而$f_{j_r} > s_{j_r} \ge f_{i_{r-1}}$。所以$j_r$在$i_{r-1}$之后出现在排序顺序中。当循环到达$j_r$时，有两种情况。如果循环在$i_{r-1}$和$j_r$之间添加了一个区间，那么这个区间是$i_r$，且$f_{i_r} \le f_{j_r}$由排序顺序保证。否则，则$\ell = f_{i_{r-1}} \le s_{j_r}$，因此$j_r$通过第4行的检验，并且$i_r = j_r$。在两种情况下，$i_r$都存在且$f_{i_r} \le f_{j_r}$成立。

归纳法进行$r = 1, \dots, m$，并表明对这些$r$中的每一项，$i_r$均存在。因此$m \le k$。
:::

::: lean thm:grd-interval-scheduling
:::

证明显示的不仅是大小。贪心集合完成其第$r$个请求的时间，不会晚于任何兼容集合所能达到的最早时间。这种证明方式称为“始终领先”论证。我们找到一个进展度量，这里就是第$r$个选择的完成时间。然后通过归纳法证明，贪心解在每一步之后在这个度量上都保持领先。

## 什么是贪心算法

**贪心算法**分步构造解。每一步都按固定的局部规则做出当前最好的选择，并且从不撤销选择。D1 在贪心着色（@alg:greedy-coloring）中见过这样一种算法：给每个顶点涂上其邻居尚未使用的最小颜色。它至多使用$\Delta + 1$种颜色（@thm:greedy-bound），但不一定使用最少的颜色。Kruskal 算法和 Prim 算法（@alg:kruskal，@alg:prim）也是贪心的，并且是最优的。

证明一个贪心算法是最优的包含两个部分，形式可能不同。

1. 贪心选择是安全的：某个最优解包含算法的第一个选择。
2. 其余部分是一个规模更小但类型相同的问题：在第一次选择之后剩下的问题的最优解，加上该选择，就是整个问题的最优解。

对于区间调度问题，第一部分指出：某个最优解包含最早结束的区间$i_1$。事实上，在任意最优解$O$中，我们可以用区间$i_1$替换$j_1$：区间$i_1$不晚于$j_1$结束，因此它与$j_2, \dots, j_m$相容。第二部分说明，剩下的问题是在满足$s_i \ge f_{i_1}$的区间上进行区间调度。对$n$进行归纳，就能再次证明@thm:grd-interval-scheduling。“始终领先”论证把这两部分合并成一次归纳。@sec:grd-exchange的交换论证通过一次交换证明第一部分。

::: check chk:grd-greedy
1. 在区间$[0, 3)$、$[1, 2)$、$[2, 6)$、$[3, 5)$、$[4, 7)$、$[5, 8)$上运行@alg:grd-interval-scheduling。它会选择哪些区间？
2. 给出三个区间，使“选开始最晚的区间，然后重复”这一规则最优，并说明这个规则为什么总是最优。
3. 在@thm:grd-interval-scheduling的证明中，我们何时使用了$O$中区间两两相容的性质？
:::
