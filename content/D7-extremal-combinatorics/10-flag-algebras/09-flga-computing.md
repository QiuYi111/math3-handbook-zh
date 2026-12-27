---
title: 用旗进行计算
---

## 旗的列表

包`flags`列出了某种类型的旗，计算乘积的平均值，并检验证书。它使用`math/big`中的有理数。

旗是顶点集$0, \dots, n - 1$上的图，其中前$k$个顶点按顺序作为根。如果存在一个保持前$k$个顶点不变的置换，能将一个图变成另一个图，则这两个图是同构的旗。顶点至多为8个时，我们可以尝试所有这些置换。函数`Class`把顶点对表示为一个数的二进制位，并返回出现的最小数值。两个旗同构，当且仅当它们属于同一个类。

为了列出大小为$\ell$的旗，我们从类型出发，每次加一个顶点，邻接集合可以任意选取。这样能列出所有旗，因为我们可以依次删去旗中的非根顶点，而类$\mathcal{G}$包含所有诱导子图。只有一个根时，在有向类（所有权图）中，大小为3、4、5、6的旗分别有6、20、90、544个；在无三角形图类中，则分别有5、12、35、111个。

## 乘积的平均值

由@def:flga-average和@eq:flga-product可知，图$L$在$[\![ F_a \cdot F_b ]\!]_\sigma$中的系数是一个概率。

::: algorithm alg:flga-products (乘积的平均值)
*输入：* 一个大小为$k$的类型$\sigma$，其大小为$\ell$的旗的列表$F_1, \dots, F_N$，以及一个具有$m \ge 2\ell - k$个顶点的图$L$。

1. 所有$a, b$都填$P_{ab} = 0$。
2. 对$L$的顶点的每个顺序$x_1, \dots, x_m$执行步骤3。根是$x_1, \dots, x_k$。集合$S_1$包含接下来的$\ell - k$个顶点，$S_2$包含再接下来的$\ell - k$个顶点。
3. 如果根的映射$i \mapsto x_i$给出类型$\sigma$，就找出根分别与$S_1$和$S_2$张成的旗$F_a$和$F_b$。把$P_{ab}$加1。
4. 处理完所有顺序后，将每个$P_{ab}$除以$m!$。

*输出：* 矩阵$P$，其中$P_{ab} = p([\![ F_a \cdot F_b ]\!]_\sigma; L)$。
:::

*为什么这是正确的。* 在随机顺序中，前$k$个顶点构成一个随机的单射映射，而$S_1, S_2$是其他顶点中随机选出的一对不相交集合。因此，$P_{ab}$是根张成$\sigma$且这两个集合分别给出$F_a$和$F_b$的概率。由@lem:flga-average和@eq:flga-chain-pairs可知，这就是当$L$有$m$个顶点时，$L$在$[\![ F_a \cdot F_b ]\!]_\sigma$中的系数。当$m = 5$时，只有120种顺序。

```go file=examples/D7/flags/flags.go region=pairs
count := make([][]int64, len(list))
for a := range count {
    count[a] = make([]int64, len(list))
}
all := int64(0)
Permute(identity(g.N), 0, func(p []int) {
    all++
    roots, first, second := p[:k:k], p[k:l], p[l:2*l-k]
    if g.Induced(roots) != sigma {
        return
    }
    a := at[s.Class(g.Induced(append(roots, first...)), k)]
    b := at[s.Class(g.Induced(append(roots, second...)), k)]
    count[a][b]++
})
```

## 证书的验证

要检验一个有理矩阵是否为半正定矩阵，我们使用消元法，且不进行行的交换。

```go file=examples/D7/flags/flags.go region=psd
for i := range a {
    if a[i][i].Sign() < 0 {
        return false
    }
    for j := i + 1; j < len(a); j++ {
        if a[i][i].Sign() == 0 {
            if a[i][j].Sign() != 0 {
                return false
            }
            continue
        }
        f := new(big.Rat).Quo(a[i][j], a[i][i])
        for l := i; l < len(a); l++ {
            a[j][l].Sub(a[j][l], new(big.Rat).Mul(f, a[i][l]))
        }
    }
}
return true
```

*为什么这是正确的。* 如果对角元素$a_{ii}$为负，那么这个矩阵不是半正定的。如果$a_{ii} = 0$且对某个$j$有$a_{ij} \ne 0$，那么向量$t e_i + e_j$给出$2 t a_{ij} + a_{jj}$，而它对某些$t$是负的。如果$a_{ii} = 0$且所有$a_{ij} = 0$成立，那么这一行不起作用，我们继续处理其他行。如果$a_{ii} > 0$，那么
$$ x^{\mathsf T} A x = a_{ii} \Bigl( x_i + \sum_{j > i} \frac{a_{ij}}{a_{ii}} x_j \Bigr)^2 + x'^{\mathsf T} A' x' , $$
其中$x'$的坐标是$x_i$之后的坐标，而$A'$是消元一步后留下的矩阵。对$x'$的每种取值，第一项都可以变为0。因此，$A$是半正定的，当且仅当$A'$是半正定的。

::: algorithm alg:flga-check (证书核查)
*输入：* 一个类$\mathcal{G}$，一个目标$T$，一个数$m$，以及具有有理对称矩阵$Q_j$的类型$\sigma_j$，如@thm:flga-certificate中所述。

1. 对于每一个$j$，检查$2\ell_j - k_j \le m$，并验证$Q_j$是半正定的。
2. 列出$\mathcal{G}$中具有$m$个顶点的所有图$L$。
3. 对每个$L$和每个$j$，按@alg:flga-products求出矩阵$P$，并把$v(L) = p(T; L) + \sum_j \sum_{a,b} (Q_j)_{ab} P_{ab}$加起来。
4. 设$B$为最大的$v(L)$。

*输出：* 界$B$和所有值$v(L)$，或一条说明某个矩阵不是半正定的消息。
:::

*为什么这是正确的。* 这就是@thm:flga-certificate，所有数都按分数计算。包中的函数`Check`执行这些步骤。

::: example ex:flga-program (本章的证书)
该软件包的测试会对这些证书进行验证。所有结果均精确无误。

| 类 | 目标 | $m$ | 平方 | 图 | 界 |
|---|---|---|---|---|---|
| 无三角形 | $K_2$ | 3 | $\frac12 (1 - 2e)^2$ | 3 | $\frac12$ |
| 所有图 | $D_1 + D_2$ | 3 | $\frac34 (1 - 2e)^2$ | 4 | $\frac34$ |
| 无$K_4$ | $K_2$ | 4 | 两个，见@exr:flga-complete-four | 10 | $\frac23$ |
| 无三角形 | $625\, C_5$ | 5 | 七个，见 @eq:flga-pentagon-identity | 14 | 24 |

对于最后一行，程序还确认了：值低于24的恰好是图$L_4, L_6, L_7, L_{11}$。
:::

验算不使用搜索，因此搜索可以采用任意的四舍五入和任意猜测。对于$m = 7$和3-图，列表要长得多，且验算本身需要仔细编程。形式化证明助手可以接手这项工作，正如@jeong2026的作者所述，他们正是这样做的。

::: check chk:flga-computing
1. 为什么程序不尝试`Class`中顶点的所有排列，而只尝试固定前$k$个顶点的排列？
2. 消元法解矩阵$\begin{pmatrix} 0 & 1 \\ 1 & 5 \end{pmatrix}$的结果是什么？为什么？
3. 在@alg:flga-products中，每一对集合$S_1, S_2$都会被多次遇到。当$m = 5$、$k = 1$、$\ell = 3$时，各是多少次？
:::
