---
title: 设计
---

::: definition def:asm-design (设计（定义）)
设 $0 \le t \le k \le v$ 和 $\lambda \ge 1$ 为整数，设 $X$ 为包含 $v$ 个元素的集合，这些元素称为点。一个 $k$ 阶的 $X$ 的子集集合，称为块，当每个 $t$ 阶的 $X$ 的子集恰好包含在 $\lambda$ 个块中时，称为一个 $t$-$(v, k, \lambda)$ 设计。我们也将其称为 **t-设计**。
:::

::: lean def:asm-design
:::

这些块构成一个集合，所以没有重复的块。字母$b$表示块的个数。对于一个码，$X$是由第$n$个位置组成的集合。

::: definition def:asm-steiner (斯坦纳系统)
**斯坦纳系统**$S(t, k, v)$是一个$t$-$(v, k, 1)$设计。
:::

::: lean def:asm-steiner
:::

::: example ex:asm-first (最初的设计)
1. 由@prop:asm-fano可知，这七条直线构成$2$-$(7, 3, 1)$设计，即斯坦纳系统$S(2, 3, 7)$。
2. $X$的所有$k$元子集构成一个$t$-$(v, k, \lambda)$设计，其中$\lambda = \binom{v-t}{k-t}$，只要$t \le k$。
3. 这些直线不是3-设计：集合123在一条直线上，集合124不在任何直线上。
:::

## 较小的集合

::: theorem thm:asm-lambda-s (通过较小集合的块)
给定一个$t$-$(v, k, \lambda)$设计，并设$0 \le s \le t$。每个$s$元点集恰好包含在
$$ \lambda_s = \lambda \binom{v - s}{t - s} \Big/ \binom{k - s}{t - s} $$ {#eq:asm-lambda-s}
个块中。因此该设计也是一个$s$-$(v, k, \lambda_s)$设计。
:::

::: proof
设$S$是由$s$个点组成的集合，它包含在$m$个块中。我们用两种方法计算对$(T, B)$：其中$t$元子集$T$，块$B$满足$S \subseteq T \subseteq B$（@thm:double-counting）。包含$S$的$T$有$\binom{v-s}{t-s}$个，每个都包含在$\lambda$个块中。经过$S$的$m$个块中，每个都含有$\binom{k-s}{t-s}$个满足$S \subseteq T$的$T$。所以
$$ m \binom{k - s}{t - s} = \lambda \binom{v - s}{t - s} . $$ {#eq:asm-double}
由于$s \le t \le k$，左边的二项式系数不为0。所以对每个$S$，都有$m = \lambda_s$。
:::

::: lean thm:asm-lambda-s
:::

特别地，$b = \lambda_0$，而每个点都包含在$\lambda_1 = bk/v$个块中。证明没有用到块互不相同这一点。所以这个定理也适用于含有重复成员的$k$元子集列表，也适用于$\lambda = 0$。第11.4节会用到这一点。

::: example ex:asm-octad-numbers (S(5, 8, 24) 的数目)
假设一个斯坦纳系统$S(5, 8, 24)$存在。那么$\lambda_s = \binom{24-s}{5-s} / \binom{8-s}{5-s}$。对于$s = 0$来说，这是$42504/56 = 759$。@fig:asm-lambda列出了六个数字。
:::

::: figure fig:asm-lambda {fig=d5-asm-lambda width=1}
包含$s$个给定点（实心圆）的块的个数为$\lambda_s$，其中$S(5, 8, 24)$。从一个数到下一个数，所乘的因子是$(8 - s)/(24 - s)$。
:::

::: proposition prop:asm-divisibility (整除条件)
若一个$t$-$(v, k, \lambda)$设计存在，则对每个$0 \le s \le t$，$\binom{k-s}{t-s}$都整除$\lambda \binom{v-s}{t-s}$。
:::

::: proof
由@thm:asm-lambda-s可知该商是$\lambda_s$，它计算的是块的个数，所以是整数。
:::

::: lean prop:asm-divisibility
:::

对于一个$S(2, 3, v)$，若$v \ge 3$，则$\lambda_1 = (v - 1)/2$和$b = v(v - 1)/6$必须是整数。所以$v$是奇数。如果$v$除以 6 的余数是 5，那么 3 就不能整除$v(v - 1)$。所以$v$除以 6 的余数是 1 或 3。T. P. Kirkman 于 1847 年证明了这些条件也是充分的 [@havlicek2001]。但一般说来并不充分，如第 11.7 节所示。

## 不含某些点的块

::: proposition prop:asm-avoid (具有指定点的块)
给定一个$t$-$(v, k, \lambda)$设计。设$I$和$J$是两个不相交的集合，分别有$i$个和$j$个点，且$i + j \le t$。包含$I$且不含$J$中任何点的块的个数是
$$ \sum_{m=0}^{j} (-1)^m \binom{j}{m} \lambda_{i+m} . $$ {#eq:asm-avoid}
若$v - k \ge t$，则块的补集构成一个$t$-设计，块大小为$v - k$。
:::

::: proof
对于含$m$个元素的子集$A \subseteq J$，有$\lambda_{i+m}$个块包含$I \cup A$。于是对$J$中的点作容斥（@thm:inclusion-exclusion）就得到这个公式。

现在取$i = 0$和$j = t$。块$B$的补集包含$J$，恰好当$B$不含$J$中的任何点时成立。所以每个$t$元子集都包含在同样多的、即$\lambda'$个补集中。每个补集至少有$t$个点，所以它含有某个$t$元子集，并且$\lambda' \ge 1$。
:::

::: lean prop:asm-avoid
:::

对于七条直线，$\lambda' = 7 - 2 \cdot 3 + 1 = 2$。这就解释了重量为4的词：它们构成一个$2$-$(7, 4, 2)$设计。该公式也适用于含有重复成员的$k$元子集列表，因为@thm:asm-lambda-s也成立。

## 块的数量不少于点的数量

把点编号为$x_1, \dots, x_v$，把块编号为$B_1, \dots, B_b$。该设计的关联矩阵是$v \times b$矩阵$M$，若$x_i \in B_j$则$M_{ij} = 1$，否则$M_{ij} = 0$。$M M^{\mathsf T}$中对应两个点的元素计算的是同时包含这两个点的块的个数（@fig:asm-incidence）。

::: figure fig:asm-incidence {fig=d5-asm-incidence width=0.95}
七条直线的关联矩阵$M$，元素为1的位置用黑格表示，以及乘积$M M^{\mathsf T}$。每个点位于3条直线上，每两个点位于1条直线上。
:::

::: theorem thm:asm-fisher (费舍尔不等式)
一个满足$2 \le k < v$的$2$-$(v, k, \lambda)$设计至少有$v$个块。
:::

::: proof
由@thm:asm-lambda-s可知，每个点位于$\lambda_1 = \lambda (v - 1)/(k - 1)$个块中，并且$\lambda_1 > \lambda$，因为$k < v$。$M M^{\mathsf T}$的对角线元素是$\lambda_1$，其余元素是$\lambda$。设$x \in \mathbb{R}^v$满足$M^{\mathsf T} x = 0$。则
$$ 0 = x^{\mathsf T} M M^{\mathsf T} x = (\lambda_1 - \lambda) \sum_i x_i^2 + \lambda \Bigl( \sum_i x_i \Bigr)^2 . $$ {#eq:asm-fisher}
两项都至少为0，并且还有$\lambda_1 - \lambda > 0$，所以$x = 0$。因此从$\mathbb{R}^v$到$\mathbb{R}^b$的线性映射$x \mapsto M^{\mathsf T} x$的零空间是$\{0\}$。由@thm:rank-nullity-maps可知它的秩是$v$，而秩至多是$b$。
:::

::: lean thm:asm-fisher
:::

**费舍尔不等式** [@fisher1940] 在$k = v$时不成立，因为一个含全部点的块就是一个设计。七条直线具有$b = v$，所以这个界是紧的。

::: algorithm alg:asm-check-design (设计的检验)
1. 一个由$k$-子集组成的$\{1, \dots, v\}$集合，以及$t \le k$
2. 对每个$t$元子集$T$：计算包含$T$的块的个数
3. 如果所有计数都相同且为 $\lambda \ge 1$，则输出 $\lambda$；否则，报告这些块不构成一个 $t$-设计。
:::

::: lean alg:asm-check-design
:::

```go file=examples/D5/designs/designs.go region=lambda
lambda = -1
for s := range linear.WordsOfWeight(v, t) { // all t-subsets s
    count := 0
    for _, b := range blocks {
        if s&^b == 0 { // s lies in b
            count++
        }
    }
    if lambda >= 0 && count != lambda {
        return 0, false
    }
    lambda = count
}
return lambda, lambda > 0
```

这个检验要做$b \binom{v}{t}$次比较。对$S(5, 8, 24)$，这等于$759 \cdot 42504$，约3200万次。

::: check chk:asm-designs
1. 一个$S(2, 3, 9)$有多少个块？其中有多少个包含某个给定的点？
2. 一个$2$-$(16, 6, 1)$设计会有$\lambda_1 = 3$和$b = 8$。它存在吗？检验你所用的定理的假设条件。
3. 在 $S(5, 8, 24)$ 中，有多少个块包含一个给定的点且不包含另一个给定的点？
:::
