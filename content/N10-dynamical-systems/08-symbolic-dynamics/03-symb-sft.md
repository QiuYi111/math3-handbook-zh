---
title: 有限型移位空间
---

开篇的逻辑映射使用了所有由$0$和$1$组成的序列。其他映射仅使用部分序列：在具有@sec:symb-markov划分的帐篷映射中，符号$2$总是后接$3$。本节研究由一组禁止词定义的序列集合，并计算其周期点。

## 子移位

::: definition def:symb-sft (有限型子移位)
一个**子移位**是闭集 $X \subseteq \Sigma_N$ 且满足 $\sigma(X) \subseteq X$；集合 $X$ 的移位是 $\sigma$ 在 $X$ 上的限制。对于一个词的集合 $F$，令 $X_F$ 为不包含 $F$ 中任何词的序列的集合。如果 $F$ 是有限的，则 $X_F$ 是一个**有限型子移位**。

对于一个$N \times N$矩阵$A$，其元素为$0$和$1$，设
$$ \Sigma_A = \{ s \in \Sigma_N : A_{s_i s_{i+1}} = 1 \text{ for all } i \ge 0 \} . $$ {#eq:symb-sigma-a}
这就是由$A_{ij} = 0$的、长度为$2$的词$ij$组成的集合$F$的$X_F$。
:::

对每个$F$，集合$X_F$都是子移位。如果$F$中的词都不出现在$s$中，那么它们也不会出现在$\sigma(s)$中，而$X_F$的补集是开集$\sigma^{-k}([w])$的并集，其中$w \in F$且$k \ge 0$。取一个有限型子移位，其禁止词长度不超过$m + 1$。如果把它长度不超过$m$的允许词作为它的符号，它就变成某个$\Sigma_A$，因此矩阵$A$描述了所有有限型子移位。我们使用$\Sigma_A$，并始终假设$A$的每一行和每一列都含有$1$，使得每个符号前面和后面都有符号可接。

将矩阵画成一张图。它的顶点是符号，当$A_{ij} = 1$，即当$j$可以接在$i$之后时，就有一条从$i$到$j$的边。$\Sigma_A$中的点是图中的无限路径，按顶点序列来读。A2的图中，当$A_{ij} > 0$时有一条从$j$到$i$的边；它是转置矩阵$A^{\mathsf T}$的图，边方向全部反过来，因此同样的路径要倒过来读。特别地，$A$按@def:man-irreducible的意义不可约，当且仅当在我们的图中从每个顶点都有路径到达每个顶点；而当$A^m > 0$对某个$m$成立时，它才是本原的。

最简单的例子是禁止一个词。

::: example ex:symb-golden-mean (黄金均值移位)
**黄金均值移位**是$\Sigma_2$的子移位$\Sigma_A$，其中
$$ A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} , $$
是不包含词$11$的序列的集合。它的图在$0$处有一个环，有一条从$0$到$1$的边，还有一条反向的边（@fig:symb-graphs）。$A$的特征多项式为$t^2 - t - 1$，其根为$\varphi = (1 + \sqrt5)/2$，即黄金比例，以及$-1/\varphi$。这就是该名称的来源。
:::

@fig:symb-graphs中的第二个例子是矩阵
$$ B = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix} , $$ {#eq:symb-matrix-b}
其图在$0$处有一个环，并包含循环$0 \to 1 \to 2 \to 0$。在$\Sigma_B$中，$1$后面总是$2$，$2$后面总是$0$。$B$的特征多项式为$t^3 - t^2 - 1$。

::: figure fig:symb-graphs {fig=n10-symb-graphs panels=2 width=1.0}
两个有限型子移位的图。(a) 黄金均值移位，其矩阵为@ex:symb-golden-mean中的$A$：禁止的词是$11$。(b) 矩阵为@eq:symb-matrix-b中式$B$的移位。每个顶点是一个符号，从$i$到$j$的边表示$j$可以接在$i$之后。这两个矩阵都是本原的：$A^2 > 0$和$B^4 > 0$。
:::

## 用矩阵计数

词$w_0 \ldots w_{n-1}$在$\Sigma_A$中是允许的，当$A_{w_i w_{i+1}} = 1$对$0 \le i < n - 1$成立时，也就是说，它是图中一条有$n - 1$条边的路径。由于每个顶点都有出边，每个允许的词都是$\Sigma_A$中某个点的开头。矩阵元$(A^k)_{ij}$是对所有顶点$v_1, \ldots, v_{k-1}$求$A_{i v_1} A_{v_1 v_2} \cdots A_{v_{k-1} j}$的乘积之和，因此它计数的是从$i$到$j$的有$k$条边的路径数。所以，长度为$n$的允许词的个数$W_n$是$A^{n-1}$的所有矩阵元之和。

::: theorem thm:symb-trace (周期点与迹)
设$A$是一个由$0$和$1$组成的矩阵。对每个$n \ge 1$，满足$\sigma^n(s) = s$的点$s \in \Sigma_A$的个数是
$$ N_n = \operatorname{tr} A^n . $$ {#eq:symb-trace}
:::

::: proof
满足$\sigma^n(s) = s$的点是$s = \overline{s_0 \ldots s_{n-1}}$，这由@thm:symb-shift的证明可知。它属于$\Sigma_A$当且仅当它的所有相邻符号对都是允许的：$A_{s_0 s_1} = \cdots = A_{s_{n-2} s_{n-1}} = 1$和$A_{s_{n-1} s_0} = 1$。这些就是有$n$条边的闭路径$s_0 \to s_1 \to \cdots \to s_{n-1} \to s_0$。从$i$回到$i$的闭路径数为$(A^n)_{ii}$，再对$i$求和得$\operatorname{tr} A^n$。
:::

对于黄金均值移位，$A^n$的迹是$1, 3, 4, 7, 11, 18, 29$，其中$n = 1, \ldots, 7$，即卢卡斯数；词的个数是斐波那契数$W_n = F_{n+2}$：$2, 3, 5, 8, 13, \ldots$。不动点是$\overline{0}$，周期为$2$的三个点是$\overline{0}$、$\overline{01}$和$\overline{10}$。由@eq:orb-divisor-sum可知，素周期为$n$的点有$P_n = \sum_{d \mid n} \mu_M(n/d) \operatorname{tr} A^d$个。

这些计数可以通过直接搜索来验证；直接搜索列出所有$N^n$个词，并逐个检验每对相邻符号。搜索大约需要$n N^n$步。程序用重复平方法计算$A$的幂，需要$O(N^3 \log n)$步。

::: algorithm alg:symb-count (有限型子移位的词与周期点)
1. 输入：一个由$0$和$1$组成的$N \times N$矩阵$A$，以及一个长度$n \ge 1$
2. 用反复平方法计算$A^{n-1}$和$A^n$。
3. $W_n \leftarrow$$A^{n-1}$的所有矩阵元之和，即长度为$n$的允许词的个数
4. $N_n \leftarrow \operatorname{tr} A^n$，即满足$\sigma^n(s) = s$的点数
5. 对于较小的$n$，进行检验：列出所有长度为$n$的词$w$，统计其中满足$A_{w_i w_{i+1}} = 1$（对$i < n - 1$）的词，再统计其中还满足$A_{w_{n-1} w_0} = 1$的词
6. 返回 $W_n$ 和 $N_n$
:::

Go 包`shift`中的函数`Periodic`按第4步计算$N_n$，函数`Words`计算$W_n$，函数`Search`执行第5步。函数`Prime`应用@eq:orb-divisor-sum的莫比乌斯反演。

```go file=examples/N10/shift/shift.go region=count
var t int64
p := Pow(a, n)
for i := range p {
    t += p[i][i]
}
return t
```

对于@eq:symb-matrix-b的矩阵$B$，两种方法都给出$N_n = 1, 1, 4, 5, 6, 10, 15, 21, \ldots$，其中$n = 1, 2, \ldots$。由凯莱-哈密顿定理得$B^3 = B^2 + I$，因此当$n \ge 4$时$N_n = N_{n-1} + N_{n-3}$。

::: check chk:symb-sft
1. 写出$\Sigma_3$中符号从不紧跟自身的子移位所对应的矩阵，并求出其不动点的个数。
2. 列出@eq:symb-matrix-b中矩阵$B$对应的$\Sigma_B$中满足$\sigma^3(s) = s$的点。
3. 为什么$\Sigma_2$中包含词$11$的序列的集合不是子移位？
:::
