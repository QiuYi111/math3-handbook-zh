---
title: 练习
---

::: exercise exr:asy-order {level=1}
将下列函数按增长速度从慢到快排序。每一步的依据用@prop:growth-hierarchy和@thm:big-o-rules表示。
$$ n \log_2 n, \quad 10^6 n, \quad 2^{n/2}, \quad (\log_2 n)^{10}, \quad n^{3/2}, \quad 3^n, \quad \frac{n^2}{\log_2 n}, \quad n! $$
:::

::: exercise exr:asy-constants {level=1}
用明确的常数$C$（或$c$）和$n_0$证明每个命题。

1. $5n^3 - 2n^2 + 100 = O(n^3)$.
2. $n^2 - 10 n = \Omega(n^2)$.
3. $\sqrt{n} + \log_2 n = O(\sqrt{n})$。（先证明当$n \ge 64$时$\log_2 n \le \sqrt{n}$成立。）
4. $(n + 1)^5 = \Theta(n^5)$.
5. $2^{n+10} = O(2^n)$，但$4^n$不是$O(2^n)$。
:::

::: exercise exr:asy-count-loops {level=1}
精确计算每个程序最内层语句的执行次数，将其表示为$n$的函数，并用$\Theta$给出结果。

```text
(a) for i = 1, ..., n:
        for j = 1, ..., i:
            for k = 1, ..., j:
                count
(b) m = n
    while m > 1:
        m = floor(m / 2)
        count
(c) for i = 1, ..., n:
        j = 1
        while j < i:
            j = 2 * j
            count
```

对于 (c)，给出上界$O(n \log n)$就够了；然后证明它也是$\Omega(n \log n)$。
:::

::: exercise exr:asy-dijkstra-run {level=1}
从$s$出发，在顶点为$s, a, b, c, d$、权重为$w(sa) = 7$、$w(sb) = 2$、$w(sc) = 6$、$w(ab) = 3$、$w(bc) = 4$、$w(ad) = 2$、$w(cd) = 5$的图上运行迪杰斯特拉算法。按顶点完成的顺序列出顶点，并给出每个顶点的$D$和$P$，再画出最短路径树。
:::

::: exercise exr:asy-big-o-rules {level=1}
由@def:big-o证明@thm:big-o-rules。从$f_1$的常数$C_1, n_1$和$f_2$的常数$C_2, n_2$出发，并使用$N = \max(n_1, n_2)$。在规则 1 中，为什么常数$|a|$并不总是足够？
:::

::: exercise exr:asy-binary-cost {level=2}
设$R(n)$为二分搜索在长度为$n$的已排序列表上所进行的最大轮数。

1. 证明查找$x < a_0$恰好需要$\lfloor \log_2 n \rfloor + 1$轮。因此$R(n) = \lfloor \log_2 n \rfloor + 1$，且@prop:asy-binary-search中的界是精确的。
2. 设$n = 2^k - 1$。证明查找列表中不存在的数恰好需要$k$轮。
3. 当$n = 16$时，查找大于所有元素的一个数$x$需要多少轮？解释为什么两边的情况不同。
:::

::: exercise exr:asy-insertion-invariant {level=2}
考虑插入排序中对固定$i$进行的一趟处理，设$b_0 \le b_1 \le \dots \le b_{i-1}$是处理前$a_0, \dots, a_{i-1}$的值。证明第 3 行和第 4 行的内层循环有如下不变式：在每次测试第 3 行之前，

- $a_0, \dots, a_{j-1}$等于$b_0, \dots, b_{j-1}$，
- $a_{j+1}, \dots, a_i$等于$b_j, \dots, b_{i-1}$，且它们每个都大于$x$。

推出：循环结束时，所有$a_0, \dots, a_{j-1}$都不超过$x$，并且第 5 行使$a_0, \dots, a_i$有序。内层循环为什么会停止？
:::

::: exercise exr:asy-merge-proof {level=2}
证明@lem:asy-merge。说明循环保持以下不变式：输出是有序的，并且最后一个元素在$i < p$时不超过$x_i$，在$j < q$时不超过$y_j$。然后统计比较次数。
:::

::: exercise exr:asy-merge-count {level=2}
1. 证明合并长度为$p$和$q$的两个有序列表至少需要$\min(p, q)$次比较，并找出恰好需要$\min(p, q)$次比较的列表。
2. 推出：归并排序对每个长度为$n = 2^k$的列表至少进行$\frac{n}{2} \log_2 n$次比较。因此它的比较次数对每个输入都是$\Theta(n \log n)$，而不仅限于最坏情况。
3. 找出一个长度为 4 的列表，使得归并排序进行 5 次比较；再找出一个长度为 4 的列表，使得归并排序进行 4 次比较。
:::

::: exercise exr:asy-harmonic {level=2}
1. 通过将每一项与$1/(2n)$和$1/n$比较，证明当$n \ge 1$时$\frac{1}{2} \le H_{2n} - H_n \le 1$。
2. 用@prop:harmonic-log证明：当$n \ge 22\,026$时，$H_n \ge 10$成立；当$n \le 8103$时，$H_n < 10$成立。使用$e^9 \approx 8103.1$和$e^{10} \approx 22\,026.5$。
3. 一个程序运行`for k = 1, ..., n: for j = k, 2k, 3k, ... up to n: count`。证明计数为$\sum_{k=1}^{n} \lfloor n/k \rfloor$，且这等于$\Theta(n \log n)$。
:::

::: exercise exr:asy-master-apply {level=2}
用@thm:master-theorem解每个递推关系（其中$n$是$b$的幂），或说明该定理为何不适用。

1. $T(n) = 3 T(n/3) + n$.
2. $T(n) = 2 T(n/4) + 1$.
3. $T(n) = 2 T(n/4) + \sqrt{n}$.
4. $T(n) = 16 T(n/4) + n$.
5. $T(n) = 2 T(n/2) + n^3$.
6. $T(n) = T(n - 1) + n$.

在第3部分中，指数$d = 1/2$不是整数；请验证该定理的证明仍然成立。
:::

::: exercise exr:asy-dijkstra-negative {level=2}
1. 在@pit:asy-negative-weights的图中，将每个权重增加2，使得所有权重非负。求新图中从$s$出发的最短路径。这些路径是否也是原图中的最短路径？
2. 以例说明，若将所有权重加上同一个常数，即使所有权重均为正数，也可能改变从$s$到$t$的最短路径。
3. 证明迪杰斯特拉算法按顶点距离顺序完成顶点：若$u$在$v$之前完成，则$d_w(s, u) \le d_w(s, v)$。
:::

::: exercise exr:asy-growth-proof {level=2}
证明 @prop:growth-hierarchy。
1. 用$c = 1 + h$表示$h > 0$，并由二项式展开的第$\binom{n}{k+1} h^{k+1}$项从下方界出$c^n$。
2. 对于一个整数$m \ge 2c$，比较$c^n / n!$与$(1/2)^{n-m}$。
3. 令$m = \lfloor \log_2 n \rfloor$，并使用第1部分，取$c = 2$。

然后证明列表中每个函数的增长速度都快于前一个函数。
:::

::: exercise exr:asy-master-all-n {level=2}
证明@cor:asy-master-all-n。设$g$为结论中的函数，找出常数$M$，使得对$n \ge b$有$g(bn) \le M g(n)$。然后比较$T(n)$与$T(b^k)$和$T(b^{k+1})$，其中$b^k \le n < b^{k+1}$。
:::

::: exercise exr:asy-dijkstra-invariant {level=2}
完成@thm:dijkstra-correct的证明。
1. 证明在把$u$加入$F$的那一轮之后，(I3) 成立。取一条从$s$到$v$的最短$(F \cup \{u\})$-游走$W$，并看$W$上$v$的前一个顶点。
2. 证明循环停止时，对每个顶点$v$，$D(v) = d_w(s, v)$成立，并且从$v$沿$P$往回走能到达$s$，并给出一条最短路径。
:::

::: exercise exr:asy-timing {level=2 compute=true}
`examples/D1/sorting`中的测试`TestTiming`对随机列表分别给两种排序计时。在你的计算机上用`go test -run TestTiming -v ./D1/sorting`运行它。

1. 记录时间，并用`FitExponent`拟合指数。将它们与@fig:timing-plot中的斜率2.09和0.98比较。
2. 根据插入排序在$n = 128\,000$处的时间，按增长规律$n^2$预测它在$n = 10^6$处的时间。然后进行实测。我们的服务器耗时6分54秒。预测值与实测值之间出现差异，可能是什么原因？
3. 将输入改为递增顺序的列表，再改为递减顺序的列表，并再次测量两种排序的耗时。用@prop:asy-insertion-cost解释结果。
:::

::: exercise exr:asy-lean {level=2 lean=true}
Lean 的库将列表上的归并排序定义为`List.mergeSort`，它接受一个列表和一个比较函数`le : α → α → Bool`。证明对自然数的归并排序能对列表排序并保留其元素：

```lean
example (l : List ℕ) :
    (l.mergeSort fun x y => decide (x ≤ y)).SortedLE ∧
    (l.mergeSort fun x y => decide (x ≤ y)).Perm l := by
  sorry
```

使用`List.sortedLE_mergeSort`和`List.mergeSort_perm`。然后求`#eval [5, 2, 4, 6, 1, 3].mergeSort (fun x y => decide (x ≤ y))`的值。@thm:merge-sort-correct的哪一部分分别由这两个库引理说明？
:::

::: lean exr:asy-lean
:::

::: exercise exr:asy-master-general {level=3}
设$a \ge 1$和$b \ge 2$为整数，$d \ge 0$为实数。设$T(1) \ge 0$和$T(n) = a \, T(n/b) + f(n)$为$b$的幂次$n$，其中$c_1 n^d \le f(n) \le c_2 n^d$对所有$n \ge 1$成立，且有常数$0 < c_1 \le c_2$。证明@thm:master-theorem的三条结论仍然成立。（将$T$与以$f$分别被$c_1 n^d$和$c_2 n^d$替代后的递推关系的解$T_1$和$T_2$进行比较。）
:::

::: exercise exr:asy-sorting-average {level=3}
1. 设一棵二叉树有$N \ge 1$个叶子节点，令$S$为所有叶子节点深度之和。证明$S \ge N \log_2 N$。（对树的顶点数进行归纳。若根节点的子树分别有$N_1$和$N_2$个叶子节点，则有$S = S_1 + S_2 + N$。利用$x \log_2 x + (N - x) \log_2 (N - x) \ge N \log_2 (N/2)$对$0 < x < N$成立，这由$x \log_2 x$的凸性得出。）
2. 推导出：每种比较排序在$n$个不同数的$n!$种排列顺序上平均至少做$\log_2 n!$次比较，因此平均为$\Omega(n \log n)$。
3. 对于$n = 3$，其上界为$\log_2 6 \approx 2.58$。使用@fig:decision-tree求插入排序在6种顺序下的平均比较次数。
:::

::: exercise exr:asy-akra-bazzi {level=4}
阿克拉-巴齐定理@akra1998求解各部分大小不同的递推关系。简单形式：设$T(n) = \sum_{i=1}^{k} a_i \, T(b_i n) + g(n)$，其中$a_i > 0$，$0 < b_i < 1$，$g(n) = \Theta(n^d)$，$d \ge 0$，并适当取整和选定初值。设实数$p$满足$\sum_i a_i b_i^p = 1$。则
$$ T(n) = \Theta\Bigl( n^p \Bigl( 1 + \int_1^n \frac{g(u)}{u^{p+1}} \, du \Bigr) \Bigr) . $$

1. 证明：当$k = 1$，$a_1 = a$且$b_1 = 1/b$时，主定理是一个特例：在三种情形下分别计算$p$和积分。
2. 将定理应用于$T(n) = T(n/3) + T(2n/3) + n$。证明$p = 1$，并推导出$T(n) = \Theta(n \log n)$。
3. 不用定理，用强归纳法证明该递推关系的$T(n) = O(n \log n)$，取$T(n) = T(\lfloor n/3 \rfloor) + T(n - \lfloor n/3 \rfloor) + n$，其中$T(1) = T(2) = 1$。对$n \ge 2$尝试界$T(n) \le C n \log_2 n$。对$n \le 7$直接验证；对$n \ge 8$，使用$\lfloor n/3 \rfloor \ge 2$和$n - \lfloor n/3 \rfloor \le 3n/4$。$C$取哪些值可行？
4. 画出$T(n)$的调用树，画到深度3，并标出每一层的工作量。为什么每层最多做$n$的工作？为什么大约有$\log_{3/2} n$层？
:::

## 讨论

- @sec:comparing-growth中的表说明，对任何机器，$2^n$步对$n = 100$都无济于事。以插入排序和归并排序为例，讨论更快的计算机和更好的算法哪个帮助更大。
- 最坏情况提供了一种保证，但大多数输入并非最坏情况。讨论在什么情况下平均情况是更好的衡量标准，以及为什么需要对输入赋予概率。
- 大多数研究人员认为 P 不等于 NP，但没有人能证明这一点。讨论一下数学领域如何接受一个猜想作为工作假设，如果该猜想被证明是错误的，又会带来什么变化。
