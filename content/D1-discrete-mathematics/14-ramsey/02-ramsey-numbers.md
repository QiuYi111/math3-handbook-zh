---
title: 拉姆齐数
---

聚会问题要求找出三名朋友或三名陌生人。要求$s$互为朋友或$t$互为陌生人。是否存在一个聚会规模，必然导致上述两种情况之一？@thm:r33的证明考察了一个顶点的邻居。同样的思路，结合归纳法，可以回答这个问题。

## 存在性

我们说$K_n$具有性质$(s, t)$，如果它的边无论怎样染成红色或蓝色，都含有一个红色$K_s$或一个蓝色$K_t$。若$K_n$具有性质$(s, t)$且$m \ge n$，则$K_m$也具有该性质。给$K_m$的边着色，只需看它的任意$n$个顶点之间的边，这$n$个顶点中必含有一个红色$K_s$或一个蓝色$K_t$。

::: lemma lem:ram-split (顶点处的分裂)
设 $s, t \ge 2$。假设 $K_a$ 具有性质 $(s - 1, t)$，且 $K_b$ 具有性质 $(s, t - 1)$。则 $K_{a + b}$ 具有性质 $(s, t)$。
:::

::: proof
给$K_{a + b}$的边着色，并取一个顶点$v$。设$A$为与$v$由红边相连的顶点组成的集合，$B$为与$v$由蓝边相连的顶点组成的集合。其余$a + b - 1$个顶点每个都恰好在$A$和$B$之一中，因此$|A| + |B| = a + b - 1$。那么$|A| \ge a$或$|B| \ge b$，否则$|A| + |B| \le a + b - 2$。

假设$|A| \ge a$。$A$内部的边含有一个红色$K_{s-1}$或蓝色$K_t$。蓝色$K_t$正是我们要的。如果$A$内有一个红色$K_{s-1}$，它连同$v$构成一个红色$K_s$，因为从$v$到$A$的每条边都是红色。情形$|B| \ge b$只需互换两种颜色：在$B$内的一个蓝色$K_{t-1}$连同$v$构成一个蓝色$K_t$。
:::

::: lean lem:ram-split
:::

@fig:ramsey-recursion展示了划分情况。命题@thm:r33的证明是借助引理以及$s = t = 3$和$a = b = 3$完成的：$K_3$具有性质$(2, 3)$，因为三角形的着色要么包含一条红边，要么是一个蓝三角形。

::: figure fig:ramsey-recursion {fig=d1-ramsey-recursion width=0.85}
@lem:ram-split的证明过程的拆分。来自$v$的红色边连接到集合$A$，蓝色边连接到集合$B$。如果$A$包含一个红色$K_{s-1}$，则$v$将其补全为一个红色$K_s$。如果$B$包含一个蓝色$K_{t-1}$，则$v$将其补全为一个蓝色$K_t$。
:::

::: theorem thm:ramsey-finite (两种颜色的拉姆齐定理)
对所有整数$s, t \ge 1$，存在一个$n$，使得$K_n$具有性质$(s, t)$。
:::

::: proof
我们对$s + t$用归纳法。若$s = 1$，则$n = 1$可以：一个顶点就是红色$K_1$。若$t = 1$，则$n = 1$同样可以。现在设$s, t \ge 2$，并假设对一切和更小的数对该命题成立。于是某个$K_a$具有性质$(s - 1, t)$，某个$K_b$具有性质$(s, t - 1)$。由@lem:ram-split，$K_{a + b}$具有性质$(s, t)$。
:::

::: lean thm:ramsey-finite
:::

## 拉姆齐数

::: definition def:ramsey-number (拉姆齐数)
设 $s, t \ge 1$。**拉姆齐数** $R(s, t)$是使得任意将 $K_n$的边染成红、蓝两色时，必存在一个红 $K_s$或一个蓝 $K_t$的最小 $n$。
:::

::: lean def:ramsey-number
:::

由@thm:ramsey-finite，这样的$n$存在，所以最小的一个也存在。要证$R(s, t) \le n$，就说明$K_n$的每种着色都有红色$K_s$或蓝色$K_t$。要证$R(s, t) > n$，就给出$K_n$的一种着色，其中两种都没有。由@thm:r33和@ex:ram-k5，得$R(3, 3) = 6$。

用图论的语言说，$R(s, t)$是满足下列条件的最小$n$：每个有$n$个顶点的图都含有大小为$s$的团，或含有大小为$t$的独立集。

::: proposition prop:ram-small (初始值)
设 $s, t \ge 1$。

1. $R(s, t) = R(t, s)$.
2. $R(1, t) = 1$ 和 $R(2, t) = t$。
:::

::: proof
1. 将每种着色中的两种颜色互换。一个红色$K_s$或蓝色$K_t$变为蓝色$K_s$或红色$K_t$。
2. 一个顶点就是红色$K_1$，所以$R(1, t) = 1$。对于$R(2, t)$，给$K_t$的边着色。如果某条边是红色，它就是红色$K_2$。如果没有红边，则整个$K_t$是一个蓝色$K_t$。所以$R(2, t) \le t$。对于$t \ge 2$，把$K_{t-1}$的所有边染成蓝色，既没有红色$K_2$，也没有蓝色$K_t$，所以$R(2, t) > t - 1$。对于$t = 1$，由第1部分得$R(2, 1) = 1$。
:::

::: lean prop:ram-small
:::

## 一个上界

::: theorem thm:ramsey-upper-bound (拉姆齐数的上界)
设 $s, t \ge 2$。则
$$ R(s, t) \le R(s - 1, t) + R(s, t - 1) , $$ {#eq:ram-recursion}
且对所有 $s, t \ge 1$，
$$ R(s, t) \le \binom{s + t - 2}{s - 1} . $$ {#eq:ram-binomial}
:::

::: proof
对于@eq:ram-recursion，设$a = R(s - 1, t)$和$b = R(s, t - 1)$。则$K_a$具有性质$(s - 1, t)$，$K_b$具有性质$(s, t - 1)$。由@lem:ram-split可知，$K_{a + b}$具有性质$(s, t)$，所以$R(s, t) \le a + b$。

对于@eq:ram-binomial，我们对$s + t$用归纳法。若$s = 1$，右边是$\binom{t - 1}{0} = 1 = R(1, t)$。若$t = 1$，右边是$\binom{s - 1}{s - 1} = 1 = R(s, 1)$。对于$s, t \ge 2$，由@eq:ram-recursion、归纳假设和帕斯卡法则得
$$ R(s, t) \le \binom{s + t - 3}{s - 2} + \binom{s + t - 3}{s - 1} = \binom{s + t - 2}{s - 1} . $$
:::

::: lean thm:ramsey-upper-bound
:::

递推关系得到$R(3, 4) \le R(2, 4) + R(3, 3) = 4 + 6 = 10$和$R(4, 4) \le 10 + 10 = 20$。真实值为$R(3, 4) = 9$和$R(4, 4) = 18$。当右边两项均为偶数时，奇偶性论证将递推关系提升一级（@exr:ram-r34）。

对于$s = t = k$，界@eq:ram-binomial是中心二项式系数$\binom{2k - 2}{k - 1}$。它小于$4^{k-1}$，因为帕斯卡三角形的整行$2k - 2$的和为$2^{2k-2}$（@cor:bin-row-sum）。所以
$$ R(k, k) < 4^{k - 1} . $$ {#eq:ram-four-k}

## 已知数值

@fig:ramsey-table收集了关于较小$s$和$t$的已知结果。每个精确值都需要两个证明：一种是用于下界的着色，另一种是说明任何更大图的着色都会失败。对于$R(4, 5) = 25$，第二部分是一个大规模的计算机搜索[@radziszowski2026]。

::: figure fig:ramsey-table {fig=d1-ramsey-table width=0.9}
已知的拉姆齐数$R(s, t)$，其中$3 \le s \le t$。单个数值表示确切值，范围表示目前已知的最优上下界，问号表示未知值。灰色数字是@eq:ram-binomial的二项式界，其增长速度远快于真实值。
:::

电脑可以通过回溯法找到好的着色方案。它按固定顺序一条条地为边着色。每着完一条边，它就检查新边是否构成红色的$K_s$或蓝色的$K_t$，若是，就尝试另一种颜色或退回上一步。

::: algorithm alg:ramsey-search (回溯法搜索一种着色)
输入：整数$n$、$s$和$t$。输出：$K_n$的边的一种着色，使得没有红色的$K_s$，也没有蓝色的$K_t$；或者报告不存在这样的着色。

1. 按$j$的顺序列出满足$i < j$的所有边$\{i, j\}$，$j$相等时按$i$的顺序排列。
2. 依次处理列表中的边。把当前边染成红色，并检查包含这条边、且只含有已着色边的顶点集。如果其中一个是红色的$K_s$，就改染成蓝色，并检查是否有蓝色的$K_t$。
3. 如果两种颜色都失败，就回到前一条边。如果它是红色，就改染成蓝色并重新检查。如果它是蓝色，就再往前退一条边。如果退过了第一条边，就报告不存在这样的着色。
4. 如果所有边都已着色，就报告这种着色。
:::

::: lean alg:ramsey-search
:::

`examples/D1/ramsey`中的 Go 函数`Search`实现了@alg:ramsey-search。当它给边$\{i, j\}$着色时，顶点$0, \dots, i - 1$发出的已着色边就是$j$。因此，经过$\{i, j\}$的、颜色为$c$的新团，由$i$、$j$以及$i$和$j$在该颜色下的公共邻居$w < i$中的一个颜色为$c$的团组成：

```go file=examples/D1/ramsey/ramsey.go region=search
size := [2]int{s, t} // the forbidden clique size of each color
var place func(e int) bool
place = func(e int) bool {
    if e == len(edges) {
        return true // all edges are colored
    }
    i, j := edges[e][0], edges[e][1]
    for _, c := range []int{Red, Blue} {
        col[i][j], col[j][i] = c, c
        if !closes(col, i, j, c, size[c]) && place(e+1) {
            return true
        }
    }
    return false // both colors fail: go back
}
```

在$K_5$上取$s = t = 3$时，搜索找到了一种类似于@ex:ram-k5中的着色；在$K_6$上，搜索证明了不存在这样的着色。在$K_8$上取$s = 3$和$t = 4$时，搜索在不到一秒内就找到了一种着色，这说明$R(3, 4) > 8$。对于$R(4, 4)$，在$K_{17}$上的同样搜索在我们的服务器上运行五分钟仍未完成，因此@exr:ram-search改用了一种构造方法。

::: check chk:ram-numbers
1. 利用@eq:ram-recursion和@prop:ram-small来估计$R(3, 5)$和$R(4, 5)$。
2. 计算$R(5, 5)$在@eq:ram-binomial下的界，并与@fig:ramsey-table比较。
3. 用图的语言解释为什么$R(s, t) = R(t, s)$。
:::
