---
title: 离散分布
---

有限个取值$0, 1, \dots, n - 1$上的分布，就是一组概率$p(0), \dots, p(n - 1)$。表法就是逆变换，其代价随$n$增长。阿拉斯泰尔·沃克的别名法需要一张表，建表要费一些工夫；之后每次抽样花固定时间，与$n$无关。

## 表格法

分布函数在$i$处向上跳跃$p(i)$。设$c(i) = p(0) + \dots + p(i)$为累积和，满足$c(n - 1) = 1$。根据切换规则，$u$处的分位数函数是第一个满足$u \le c(i)$的$i$。因此离散分布的逆变换是：抽取$U$，返回第一个满足$U < c(i)$的$i$。当$c(i - 1) \le U < c(i)$时得到值$i$，对应长度为$p(i)$的区间。

程序可以用两种方式找到$i$。线性搜索依次检查$i = 0, 1, 2, \dots$，直到$U < c(i)$成立。对值$i$，它需要$i + 1$次比较，所以平均需要$\mathbb{E}[X] + 1$次比较。在有序列表$c(0) \le c(1) \le \dots$中做二分搜索，每次抽样大约需要$\log_2 n$次比较。`examples/P1/sampling`的类型`Table`用 Go 的函数`sort.Search`做二分搜索。

## 别名表

别名法把搜索换成在$n$列中做一次均匀选择。把这个分布想成$n$根柱子，第$i$根柱子的高度是$n \, p(i)$。平均高度是1。有些柱子高于1，有些低于1。从高柱上切下部分，填到低柱上，直到高度为1，规则是：每列最多从一根别的柱子得到一块。这样每列最多有两个值：自己底部的值，和顶部的一个别名值。

::: definition def:alias-table (别名表)
具有$n$列的**别名表**是一对列表：$\mathrm{Prob}(0), \dots, \mathrm{Prob}(n - 1)$，取值在$[0, 1]$中；$\mathrm{Alias}(0), \dots, \mathrm{Alias}(n - 1)$，取值在$\{0, \dots, n - 1\}$中。它给出分布
$$ q(j) = \frac1n \Big( \mathrm{Prob}(j) + \sum_{i \,:\, \mathrm{Alias}(i) = j} \big( 1 - \mathrm{Prob}(i) \big) \Big) , \qquad j = 0, \dots, n - 1 . $$ {#eq:sim-alias-law}
当$q = p$时，该表就是分布$p$的别名表。
:::

::: lean def:alias-table
:::

采样器独立地从$\{0, \dots, n - 1\}$上均匀抽取一列$I$，从$[0, 1)$上均匀抽取一个数$V$。若$V < \mathrm{Prob}(I)$，返回$I$，否则返回$\mathrm{Alias}(I)$。值$j$有两种出现方式：列$j$以概率$\frac1n \mathrm{Prob}(j)$保留自己的值；每个以$j$为别名的列$i$以概率$\frac1n (1 - \mathrm{Prob}(i))$给出$j$。合计为$q(j)$，即@eq:sim-alias-law。因此采样器从$q$中抽取；当表是分布$p$的别名表时，就从$p$中抽取。

::: proposition prop:alias-correct (每个分布都有别名表)
设$p$是$\{0, \dots, n - 1\}$上的分布。那么$p$有别名表，下面的填平过程用$O(n)$步建出它。表中至多有$n - 1$列满足$\mathrm{Prob}(i) < 1$。
:::

::: lean prop:alias-correct
:::

证明留作@exr:sim-alias-split。思路是证明尚未完成的各列高度之和总等于它们的个数。下面的算法是 Michael Vose（1991）形式的填平过程，他把低值和高值分别保存在两个列表中 [@walker1977; @vose1991]。

::: algorithm alg:alias-method (别名法)
输入：一个分布$p$：$\{0, \dots, n - 1\}$。输出：一个别名表，以及每次调用采样器得到一个样本。

1. 对每个$i$，令$h(i) = n \, p(i)$。若$h(i) < 1$，把$i$放入列表 Small，否则放入 Large。
2. 当 Small 和 Large 都不为空时：
3. | 从 Small 中取出$s$，从 Large 中取出$l$。令$\mathrm{Prob}(s) = h(s)$，并令$\mathrm{Alias}(s) = l$。
4. | 令$h(l) = h(l) - (1 - h(s))$。若$h(l) < 1$，把$l$从 Large 移到 Small。
5. 对 Small 或 Large 中剩下的每个$i$，令$\mathrm{Prob}(i) = 1$，并令$\mathrm{Alias}(i) = i$。
6. 抽样：在$\{0, \dots, n - 1\}$上均匀抽取$I$，在$[0, 1)$上均匀抽取$V$。若$V < \mathrm{Prob}(I)$成立，则返回$I$，否则返回$\mathrm{Alias}(I)$。
:::

::: lean alg:alias-method
:::

采样器使用一次`IntN`和一次`Float64`。

```go file=examples/P1/sampling/sampling.go region=alias-sample
i := rng.IntN(len(a.Prob))
if rng.Float64() < a.Prob[i] {
    return i
}
return a.Alias[i]
```

::: example ex:sim-alias-five (例题：五个值的别名表)
取$\{0, 1, 2, 3, 4\}$上的$p = (0.30, 0.25, 0.20, 0.15, 0.10)$。高度$5 p(i)$为$1.5, 1.25, 1, 0.75, 0.5$。所以 Small 是$(3, 4)$，Large 是$(0, 1, 2)$，因为高度恰好为1的会进入 Large。Go 代码取每个列表的最后一个元素。

1. $s = 4$，$l = 2$：$\mathrm{Prob}(4) = 0.5$，$\mathrm{Alias}(4) = 2$。现在$h(2) = 1 - 0.5 = 0.5 < 1$，所以把2移到 Small。
2. $s = 2$，$l = 1$：$\mathrm{Prob}(2) = 0.5$，$\mathrm{Alias}(2) = 1$，把$h(1) = 1.25 - 0.5 = 0.75$移到 Small。
3. $s = 1$，$l = 0$：$\mathrm{Prob}(1) = 0.75$，$\mathrm{Alias}(1) = 0$，并且$h(0) = 1.5 - 0.25 = 1.25$。
4. $s = 3$，$l = 0$：$\mathrm{Prob}(3) = 0.75$，$\mathrm{Alias}(3) = 0$，并且$h(0) = 1.25 - 0.25 = 1$。
5. Small 为空，Large 中剩下0：$\mathrm{Prob}(0) = 1$，$\mathrm{Alias}(0) = 0$。

表格是$\mathrm{Prob} = (1, 0.75, 0.5, 0.75, 0.5)$和$\mathrm{Alias} = (0, 0, 1, 0, 2)$，如@fig:alias-table所示。对照@eq:sim-alias-law检查：数值0对应$\frac15 (1 + 0.25 + 0.25) = 0.30$，数值1对应$\frac15 (0.75 + 0.5) = 0.25$，数值2对应$\frac15 (0.5 + 0.5) = 0.20$，数值3和4分别对应$\frac{0.75}{5} = 0.15$和$\frac{0.5}{5} = 0.10$。
:::

::: figure fig:alias-table {fig=p1-alias-table width=1}
别名法用于$p = (0.30, 0.25, 0.20, 0.15, 0.10)$。（a）高度为$5 \, p(i)$的条形图，平均高度为1（虚线）。（b）对@ex:sim-alias-five作均衡后得到的别名表。每列的高度均为1，下部保留值$i$，上部标有其值，提供$\mathrm{Alias}(i)$。每种颜色的面积均为$5 \, p(i)$，与（a）相同。
:::

## 应选用哪种方法

| 方法 | 准备 | 单个样本 | 内存 |
|---|---|---|---|
| 线性查找 | $O(n)$ | $\mathbb{E}[X] + 1$ 次比较 | $n$ 个数字 |
| 二分查找 | $O(n)$ | 约 $\log_2 n$ 次比较 | $n$ 个数字 |
| 别名表 | $O(n)$ | 2 个均匀数，1 次比较 | $2n$ 个数字 |

对于只使用一次的分布，准备阶段占主导，线性查找最简单。对于取值很多、要抽取大量样本的分布，例如语言模型中的词项，别名法最快。当分布每抽一次样本就变化时，例如马尔可夫链的每一行只用几次就换到下一行，通常选用表格法。

::: pitfall pit:sim-modulo-bias (取模偏差)
程序需要$\{0, \dots, 5\}$中的一个均匀值，并用32位随机整数$x$计算$x \bmod 6$。$x$的$2^{32}$个取值不能分成六个等大的类，因为$2^{32} = 6 \cdot 715827882 + 4$。取值0到3的概率为$715827883 / 2^{32}$，取值4和5的概率为$715827882 / 2^{32}$。这里的偏差很小，但当取值范围接近$2^{31}$时，偏差接近一个因子2。Go 的`IntN`方法采用拒绝法避免偏差，即@sec:sim-rejection的方法。
:::

::: check chk:sim-discrete
1. 用表格法，在$\{0, 1, 2\}$上以线性查找绘制分布$(0.1, 0.2, 0.7)$，分别取$U = 0.05$、$0.25$和$0.95$。平均比较次数是多少？
2. 别名表有$\mathrm{Prob} = (1, 0.6, 0.3)$和$\mathrm{Alias} = (0, 0, 1)$。求它所给出的分布。
3. 一个别名表的列为何永远不会需要超过两个值？
:::
