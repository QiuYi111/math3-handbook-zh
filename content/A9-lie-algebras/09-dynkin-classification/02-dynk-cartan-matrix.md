---
title: 嘉当矩阵
---

一个基有$n$个向量。我们把它们的配对排成一个方阵。

## 基的矩阵

::: definition def:dynk-cartan-matrix (嘉当矩阵)
设$\alpha_1, \dots, \alpha_n$是$\Phi$的一个基$\Delta$中的元素，按固定顺序排列。该基的**嘉当矩阵**是矩阵$C = (c_{ij})$，其中$c_{ij} = \langle\alpha_i, \alpha_j\rangle$。
:::

::: lean def:dynk-cartan-matrix
:::

第一个下标是线性位置上的根，第二个下标是其平方长度的除数：
$$ c_{ij} = \frac{2(\alpha_i, \alpha_j)}{(\alpha_j, \alpha_j)}, \qquad s_{\alpha_j}(\alpha_i) = \alpha_i - c_{ij}\alpha_j . $$ {#eq:dynk-entry}
这是布尔巴基与洪普雷茨的约定。有些书籍使用转置矩阵。

基的另一种顺序会同时重排$C$的行和列。我们称之为$C$的重排。

各元素是什么样的？对角元都是$2$。设$i \neq j$。由@lem:rsys-obtuse，$(\alpha_i, \alpha_j) \leq 0$，所以$c_{ij}$和$c_{ji}$都$\leq 0$，并且它们要么都是$0$，要么都不是。由@prop:rsys-pairs，乘积$c_{ij}c_{ji}$是$0$、$1$、$2$或$3$。所以，一对非$0$的元素$(c_{ij}, c_{ji})$不是$(-1, -1)$，就是$(-1, -m)$或$(-m, -1)$，其中$m \in \{2, 3\}$。

::: example ex:dynk-rank-two-matrices (秩2)
对于$A_1 \times A_1$，对角线外的两个元素都是$0$；对于$A_2$，它们都是$-1$。$B_2$的基$\alpha_1 = \varepsilon_1 - \varepsilon_2$，$\alpha_2 = \varepsilon_2$满足$(\alpha_1, \alpha_2) = -1$。所以$c_{12} = -2/1 = -2$和$c_{21} = -2/2 = -1$。对于$G_2$，我们从@ex:rsys-g2-coordinates中取$\alpha_1$和$\alpha_2$。$B_2$和$G_2$的矩阵分别是
$$ \begin{pmatrix} 2 & -2 \\ -1 & 2 \end{pmatrix}, \qquad \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix} . $$
在$B_2$中，第二个根较短；在$G_2$中，第一个根较短。两种情况下，位于$-1$下方的项都在短根所在的列，因为我们除以的是它的长度平方。
:::

@fig:dynk-cartan-g2展示了$G_2$的矩阵、其图示以及它的两个简单根。

::: figure fig:dynk-cartan-g2 {fig=a9-dynk-cartan-g2 width=1}
$G_2$（a）的卡坦矩阵、其图示（b）和根系（c），其中简单根$\alpha_1$较短，$\alpha_2$较长。项$-3$表示：沿虚线，$\alpha_1$对应的反射把$\alpha_2$移到$\alpha_2 + 3\alpha_1$。
:::

::: example ex:dynk-classical-matrices (经典类型)
对于@prop:rsys-classical的基，链$\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3, \dots$中相邻的根内积为$-1$，长度为$\sqrt2$，所以它们的项为$-1$。链中不相邻的两个根互相正交。由此得到$A_n$。其他类型中，最后一个根$\alpha_n$是不同的。

- 在$B_n$中，$\alpha_n = \varepsilon_n$满足$(\alpha_{n-1}, \alpha_n) = -1$和$(\alpha_n, \alpha_n) = 1$。所以$c_{n-1,n} = -2$，且$c_{n,n-1} = -1$。
- 在$C_n$中，$\alpha_n = 2\varepsilon_n$满足$(\alpha_{n-1}, \alpha_n) = -2$和$(\alpha_n, \alpha_n) = 4$。所以$c_{n-1,n} = -1$，且$c_{n,n-1} = -2$。
- 在$D_n$（$n \geq 3$）中，$\alpha_n = \varepsilon_{n-1} + \varepsilon_n$与$\alpha_{n-1}$正交，与$\alpha_{n-2}$的内积为$-1$。所以$c_{n-2,n} = c_{n,n-2} = -1$。

这些整数是第9.1节规则从@fig:dynk-opening的前四个图中读出的。
:::

程序用向量和精确分数计算矩阵。

::: algorithm alg:dynk-cartan (一个基的卡坦矩阵和图)
输入一个基$\alpha_1, \dots, \alpha_n$。输出矩阵$C$以及图的边的列表。

1. 对所有$i$和$j$计算$c_{ij} = 2(\alpha_i, \alpha_j)/(\alpha_j, \alpha_j)$。
2. 每一对$i < j$与$c_{ij} \neq 0$之间记录$c_{ij}c_{ji}$条线段，从$i$到$j$。若$c_{ij} < -1$，则从$i$指向$j$。若$c_{ji} < -1$，则从$j$指向$i$。
:::

```go file=examples/A9/dynkin/dynkin.go region=cartan
for i := range base {
    c[i] = make([]int, n)
    for j := range base {
        c[i][j] = int(rootsys.Pairing(base[i], base[j]).Num().Int64())
    }
}
```

## 矩阵决定根系

卡坦矩阵只包含$n^2$个整数。在@ex:rsys-g2-positive中，只需其中两个就足以找出$G_2$的所有根。这在一般情况下也成立。

::: theorem thm:dynk-cartan-determines (卡坦矩阵决定根系)
设$\alpha_1, \dots, \alpha_n$是$\Phi$在$E$中的一个基，$\alpha'_1, \dots, \alpha'_n$是根系$\Phi'$在$E'$中的一个基。假设两个卡坦矩阵相等。那么，满足$f(\alpha_i) = \alpha'_i$（对所有$i$）的线性映射$f \colon E \to E'$是从$\Phi$到$\Phi'$的同构。
:::

::: proof
由（B1），$f$是线性同构。设$(c_{ij})$为共同的卡坦矩阵。

*正根。* 我们对$h \geq 1$做归纳证明：对于满足$\sum k_i = h$的整数$k_i \geq 0$，向量$\sum k_i\alpha_i$是根，当且仅当$\sum k_i\alpha'_i$是根。当$h = 1$时，两者都是简单根。假设该命题对所有不超过$h$的和成立。

设$\beta = \sum k_j\alpha_j$是高度为$h$的根。由归纳法，$f(\beta)$是根。固定$i$。我们断言：$\beta + \alpha_i \in \Phi$当且仅当$f(\beta) + \alpha'_i \in \Phi'$。若$\beta = \alpha_i$，由（R2）知两者都不成立。否则，设$r$和$q$是$\beta$沿$\alpha_i$的根的链中的两个数。由于$\beta$不是$\alpha_i$的倍数，它在另一个简单根处的系数为正。所以，只有当$\beta - j\alpha_i$（$j \geq 1$）为正时，它才可能是根；此时其高度小于$h$。由归纳法，$\beta - j\alpha_i$是根当且仅当$f(\beta) - j\alpha'_i$是根。所以$r$对$f(\beta)$沿$\alpha'_i$的根的链来说是同一个数。此外
$$ \langle\beta, \alpha_i\rangle = \sum_j k_jc_{ji} = \langle f(\beta), \alpha'_i\rangle . $$
由@prop:rsys-strings，两条链的$q = r - \langle\beta, \alpha_i\rangle$值相同。向量$\beta + \alpha_i$是根当且仅当$q \geq 1$，这就证明了该断言。

由@prop:rsys-add-simple的第2部分，每个高度为$h + 1$的正根都可写成$\beta + \alpha_i$，其中$\beta$是高度为$h$的根，$i$是某个简单根的编号；在$\Phi'$中也一样。因此命题对$h + 1$成立。

*所有根及其配对。* 归纳法表明，$f$把$\Phi$的正根映到$\Phi'$的正根上。加上负根，就得到$f(\Phi) = \Phi'$。设$\alpha, \beta \in \Phi$。若$\beta = \pm\alpha$，则$\langle\beta, \alpha\rangle = \pm2 = \langle f(\beta), f(\alpha)\rangle$。否则由@prop:rsys-strings得$\langle\beta, \alpha\rangle = r - q$。由于$f(\beta + i\alpha) = f(\beta) + if(\alpha)$且$f(\Phi) = \Phi'$，两条链的$r$和$q$相同。所以配对一致。
:::

::: lean thm:dynk-cartan-determines
:::

这个证明也是一种方法：它从矩阵出发，按高度逐个找出所有正根。反过来很容易。同构$f$把基映到具有相同卡坦矩阵的基，因为它保持配对。

## 行列式

哪些整数矩阵是卡坦矩阵？下一个命题给出一个计算机可以检验的条件。矩阵的主子式是去掉一些行（也可以一行都不去）以及与这些行编号相同的列后剩下的行列式。

::: proposition prop:dynk-det (卡坦矩阵的行列式) {lean="none: this library has only the positive determinant and the values of the exceptional types, not the principal minors and not the values of the types A to D"}
1. 一个卡坦矩阵的所有主子式均为正数。特别地，$\det C > 0$。
2. 九种图的矩阵具有以下行列式。

| 类型 | $A_n$ | $B_n$ | $C_n$ | $D_n$ | $E_6$ | $E_7$ | $E_8$ | $F_4$ | $G_2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 行列式 | $n + 1$ | $2$ | $2$ | $4$ | $3$ | $2$ | $1$ | $1$ | $1$ |
:::

::: proof
1. 设$S$是下标集合，$G_S$是满足$i, j \in S$的、元素为$(\alpha_i, \alpha_j)$的矩阵。它是正定的，因为$\sum x_ix_j(\alpha_i, \alpha_j)$是$\sum x_i\alpha_i$的长度平方。所以$\det G_S > 0$。$C$中行和列都在$S$中的部分，是由$G_S$把每一列$j$乘以$2/(\alpha_j, \alpha_j) > 0$得到的。所以它的行列式为正。

2. 设$v$是一个只与顶点$w$相连的顶点。用$C - v$表示去掉$v$的行和列后的矩阵。我们先把$\det C$沿$v$的行展开，再沿$v$的列展开，得到
$$ \det C = 2\det(C - v) - c_{vw}c_{wv}\det(C - v - w) . $$ {#eq:dynk-leaf}
空矩阵的行列式为 $1$。

对于$A_n$，数$a_n = \det C$满足$a_0 = 1$、$a_1 = 2$和$a_n = 2a_{n-1} - a_{n-2}$，所以$a_n = n + 1$。对于$B_n$和$C_n$，去掉最后一个顶点。剩下的是$A_{n-1}$，所以$2n - 2(n - 1) = 2$。对于$D_n$，去掉顶点$n$，它连着$n - 2$。剩下的是$A_{n-1}$。再去掉$n - 2$，剩下的是$A_{n-3}$和单个顶点$n - 1$。我们得到$2n - (n - 2) \cdot 2 = 4$。

对于类型 E，先去掉最后一个顶点，再去掉一个。顶点$1, \dots, 5$组成$E_6$，它是一个图$D_5$，行列式为$4$；顶点$1, \dots, 4$组成$A_4$，行列式为$5$。所以$E_6$给出$2 \cdot 4 - 5 = 3$，$E_7$给出$2 \cdot 3 - 4 = 2$，$E_8$给出$2 \cdot 2 - 3 = 1$。对于$F_4$，去掉顶点$4$。剩下的是$B_3$，再去掉顶点$3$后是$A_2$。所以行列式为$2 \cdot 2 - 3 = 1$。对于$G_2$，行列式为$4 - 3 = 1$。
:::

从$E_7$到$E_8$这一步说明了为什么这个序列会停止。如果在$E_8$的长臂上再加一个顶点，行列式为$2 \cdot 1 - 2 = 0$。所以这个矩阵不是卡坦矩阵；继续用同样的递推，后面的数都是负数。

::: pitfall pit:dynk-transpose
有两种长度时，$C$不是对称的，它的转置矩阵属于对偶根系。$B_n$的转置矩阵就是$C_n$的矩阵，当$n \geq 3$时它们是不同的类型。使用表格或程序之前，先弄清哪个下标对应哪个位置。
:::

::: check chk:dynk-cartan-matrix
1. 求$C_3$的基$\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3, 2\varepsilon_3$的卡坦矩阵及其行列式。
2. 设 $\langle\alpha_1, \alpha_2\rangle = -2$ 和 $\langle\alpha_2, \alpha_1\rangle = -1$。用 @thm:dynk-cartan-determines 的证明方法求所有正根。
3. 行分别为$(2, -1, -1)$、$(-1, 2, -1)$、$(-1, -1, 2)$的矩阵，可能是卡坦矩阵吗？
:::
