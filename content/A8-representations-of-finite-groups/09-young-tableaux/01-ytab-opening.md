---
title: 图的填充
---

第8章给出了$S_n$的不可约特征标，但没有为它们构造模。平凡特征标、符号特征标和标准特征标$\pi - 1$来自我们已经知道的模。对于$\chi^{(2, 2)}$，@exr:symr-column-sums在$M^{(2, 2)}$中找到了一个模，它由一个填充各列的带符号和构成。本章对每个分拆都做同样的事。第一步是给这些填充和它们所带的群命名。

## 填充表

设$\lambda$是$n$的一个划分，与其Young图（@def:symr-young-diagram）相对应。

::: definition def:ytab-tableau (Young 表)
一个形状为$\lambda$的**年轻表**是将$\lambda$的图示用数字$1, \dots, n$填满，每个方格中填一个数。我们用$t(i, j)$表示方格$(i, j)$中的数。
:::

::: lean def:ytab-tableau
:::

一个年轻表是盒子到$\{1, \dots, n\}$的双射，每个形状对应$n!$个这样的双射。这些是@def:symr-tabloid的填充。群$S_n$作用于它们：$\sigma t$是具有$(\sigma t)(i, j) = \sigma(t(i, j))$的表。这个作用是自由且传递的，因此对于两个相同形状的表$t$和$s$，存在唯一的$\sigma$使得$s = \sigma t$成立。

::: definition def:ytab-standard (标准杨表)
一个年轻表是**标准年轻表**，如果其数字在每行从左到右递增，在每列从上到下也递增。
:::

::: lean def:ytab-standard
:::

在标准表图中，数字 $1$ 位于盒子 $(1, 1)$ 中，数字 $n$ 位于一个同时结束其行和其列的盒子中。形状为 $\lambda$ 的标准表图是 @sec:symr-lattice 与 Young 图中通往 $\lambda$ 的路径相匹配的填充方式。因此，它们的个数是 $f^\lambda$。对于 $(3, 2)$，形状为 @fig:ytab-opening 的五个标准表图的行有
$$ 123|45, \quad 124|35, \quad 125|34, \quad 134|25, \quad 135|24 , $$
其中用一条横线分隔各行。对于$(n)$和$(1^n)$，只有一个标准表；而对于$(n - 1, 1)$，有$n - 1$个，对应第二行中每一种选择$k \ge 2$的情况。

## 行组与列组

一个表 $t$ 以两种方式切割 $\{1, \dots, n\}$：按其行的数字集合，以及按其列的数字集合。

::: definition def:ytab-row-column-groups (行组与列组)
设 $t$ 为一个杨表。行群 $R_t$ 是将 $t$ 每一行数字集合映射到自身的排列 $\sigma \in S_n$ 构成的群。列群 $C_t$ 是将 $t$ 每一列数字集合映射到自身的排列构成的群。
:::

::: lean def:ytab-row-column-groups
:::

设表$t_0$中各行按顺序排列数字为$1, \dots, n$。则$R_{t_0}$是$S_\lambda$在@def:symr-young-subgroup中的杨子群。一般地，有$R_t \cong S_{\lambda_1} \times S_{\lambda_2} \times \cdots$和$C_t \cong S_{\lambda'_1} \times S_{\lambda'_2} \times \cdots$。反复使用三个事实。

1. $R_{\sigma t} = \sigma R_t \sigma^{-1}$ 和 $C_{\sigma t} = \sigma C_t \sigma^{-1}$ 对于 $\sigma \in S_n$。事实上，$\sigma t$的行是 $t$的行在 $\sigma$作用下的像。
2. $R_t \cap C_t = 1$一个在两个群中的排列会保持每个数字在其行、在其列，因此也在其宫格中。
3. $\{t\}$ 在 @def:symr-tabloid 中的稳定子恰好是 $R_t$: $\sigma\{t\} = \{t\}$ 当且仅当 $\sigma \in R_t$。

例如，设 $t = 124|35$。则 $R_t$交换 $\{1, 2, 4\}$ 和 $\{3, 5\}$，所以 $|R_t| = 3! \cdot 2! = 12$。$t$ 的列是 $\{1, 3\}$、$\{2, 5\}$ 和 $\{4\}$，所以 $C_t = \{1, (1\ 3), (2\ 5), (1\ 3)(2\ 5)\}$。

## 列出标准表格图

兰兰的格路给出了标准表图的构造程序。按顺序填入数字$1, 2, \dots, n$。在每一步中，已填的方格构成一个图示，下一个数字放入一个能延伸某一行且不越过上一行的方格中。

::: algorithm alg:ytab-standard (形状为λ的标准杨表)
一个$\lambda$的划分$n$。输出形状为$\lambda$的所有标准杨表。

1. 从空行开始，放入$k = 1$。
2. 若$k > n$，记录表。否则，对于每行$i$的数字少于$\lambda_i$个，且要么$i = 1$，或第$i - 1$行长度大于第$i$行的情况，将$k$添加至第$i$行，继续执行$k + 1$，并再次移除$k$。
:::

```go file=examples/A8/young/young.go region=standard
var place func(k int)
place = func(k int) {
    if k > n {
        c := make(Tableau, len(t))
        for i := range t {
            c[i] = append([]int(nil), t[i]...)
        }
        out = append(out, c)
        return
    }
    for i := range lam {
        if len(t[i]) < lam[i] && (i == 0 || len(t[i-1]) > len(t[i])) {
            t[i] = append(t[i], k)
            place(k + 1)
            t[i] = t[i][:len(t[i])-1]
        }
    }
}
place(1)
```

行$i - 1$的条件使填入的方格构成一个图，因此列会递增。由于数字按递增顺序添加，行也会递增。包的检测检查所有$\lambda$的计数是否为$f^\lambda$，且满足$n \le 8$。

::: check chk:ytab-opening
1. 形状为$(2, 2, 1)$的标准表图列出来。
2. 设 $t = 13|24$。求 $R_t$ 和 $C_t$。
3. 证明 $C_t = R_{t'}$，其中 $t'$ 是 $t$ 关于对角线的反射，是一个形状为 $\lambda'$ 的表。
:::
