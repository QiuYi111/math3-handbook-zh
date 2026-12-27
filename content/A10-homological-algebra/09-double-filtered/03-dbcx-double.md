---
title: 双复形
---

## 总复形的两个滤子

设$C$是双复形，按直和的形式设$\operatorname{Tot}(C)$为$\operatorname{Tot}^{\oplus}(C)$。若对角线都是有限的，这就是@def:chcx-total的总复形。它有两个由子复形给出的滤子：
$$ {}^{I}F^p\operatorname{Tot}(C)^n = \bigoplus_{i \geq p} C^{i,\,n-i} , \qquad {}^{II}F^p\operatorname{Tot}(C)^n = \bigoplus_{j \geq p} C^{n-j,\,j} . $$ {#eq:dbcx-two-filtrations}
第一个滤子保留从$p$起的各列，第二个滤子保留从$p$起的各行（@fig:dbcx-two-filtrations）。它们是子复形，因为$D$只向右和向上延伸。两者都是穷竭的。

::: figure fig:dbcx-two-filtrations {fig=a10-dbcx-two-filtrations width=0.95}
同一个总复形的两个滤子。图中左边，子复形${}^{I}F^2$由列$p \geq 2$组成；右边，子复形${}^{II}F^1$由行$q \geq 1$组成。灰色的对角线给出$\operatorname{Tot}(C)$的各项。
:::

记$H_I^{p,q}(C)$为第$q$行在位置$(p, q)$处的上同调，记$H_{II}^{p,q}(C)$为第$p$列在这个位置处的上同调。映射$d_I$作用在$H_{II}(C)$上，$d_{II}$作用在$H_I(C)$上，因为方块交换。

::: theorem thm:dbcx-double (双复形的两个谱序列) {lean="none: Mathlib has no the two spectral sequences of a double complex"}
设$C$是双复形。由滤子@eq:dbcx-two-filtrations得到**双复形的两个谱序列**，其中
$$ {}^{I}E_1^{p,q} = H_{II}^{p,q}(C), \qquad {}^{I}E_2^{p,q} = H^p\big(H_{II}^{\bullet,q}(C), d_I\big) , $$ {#eq:dbcx-first}
$$ {}^{II}E_1^{p,q} = H_I^{q,p}(C), \qquad {}^{II}E_2^{p,q} = H^p\big(H_I^{q,\bullet}(C), d_{II}\big) . $$ {#eq:dbcx-second}

1. 若每条对角线$p + q = n$只有有限个非零项，则两者都收敛到$H^{p+q}(\operatorname{Tot}(C))$，且滤子是有限的。
2. 若存在$q_0$，使得对$q < q_0$有$C^{p,q} = 0$，则第一个谱序列收敛到$H^{p+q}(\operatorname{Tot}^{\oplus}(C))$。
3. 若存在$p_0$，使得对$p < p_0$有$C^{p,q} = 0$，则第二个谱序列收敛到$H^{p+q}(\operatorname{Tot}^{\oplus}(C))$。
:::

::: proof
*第一页。* ${}^{I}F$中关于层$p$、总次数为$p + q$的部分是$C^{p,q}$。$D$中留在本层的部分是$(-1)^pd_{II}$。所以${}^{I}E_1^{p,q} = H_{II}^{p,q}(C)$。设$x \in C^{p,q}$且$d_{II}x = 0$。则$Dx = d_Ix$属于${}^{I}F^{p+1}$，并且$d_1[x] = [d_Ix]$。这给出@eq:dbcx-first。

*第二个谱序列。* 设$C'$为双复形，取$C'^{p,q} = C^{q,p}$，并把两个微分互换。与@thm:chcx-acyclic-rows的证明中一样，乘上符号$(-1)^{pq}$给出从$\operatorname{Tot}(C')$到$\operatorname{Tot}(C)$的同构，它作用在$C^{p,q}$上。这个同构把第一个谱序列的滤子${}^{I}F$映成第二个谱序列的滤子${}^{II}F$。因此@eq:dbcx-second是@eq:dbcx-first，其中$C'$。

*收敛性。* 第1部分中两个滤子都有界，因而适用@thm:dbcx-convergence。第2部分中，因为对所有$i \geq p$都有$n - i < q_0$，所以对$p > n - q_0$有${}^{I}F^p\operatorname{Tot}(C)^n = 0$。因此滤子下有界，适用@thm:dbcx-bounded-below。第3部分就是对$C'$应用第2部分。
:::

第一个谱序列中，$p$编号各列。第二个谱序列中，$p$编号各行，因此它的一页上的位置$(p, q)$对应于网格的（行、列）位置$(q, p)$。

许多双复形来自链复形，其中$C^{-p,-q} = C_{p,q}$。这时我们写$E^r_{p,q} = E_r^{-p,-q}$，其第二页是$E^2_{p,q} \Rightarrow H_{p+q}(\operatorname{Tot}(C))$，其中双次数$(-r, r - 1)$处为$d^r$。若对$p < 0$及对$q < 0$都有$C_{p,q} = 0$，则所有对角线都是有限的。

## 阶梯

::: proposition prop:dbcx-staircase (阶梯式的微分) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
设$x_0 \in C^{p,q}$且$d_{II}x_0 = 0$，再设$r \geq 1$。$x_0$在${}^{I}E_1^{p,q}$中的类能存活到第$r$页，当且仅当存在$x_i \in C^{p+i,\,q-i}$，使得对$1 \leq i \leq r - 1$成立
$$ d_Ix_{i-1} = (-1)^{p+i-1}\,d_{II}x_i \qquad (1 \leq i \leq r - 1) . $$ {#eq:dbcx-staircase}
则$d_r[x_0] = [d_Ix_{r-1}]$。特别地，若$d_Ix_0 = d_{II}y$，则$d_2[x_0] = (-1)^p[d_Iy]$。
:::

::: proof
$D(x_0 + x_1 + \cdots)$在列$p + i$中的分量是$d_Ix_{i-1} + (-1)^{p+i}d_{II}x_i$。因此@eq:dbcx-staircase说明：$D(x_0 + \cdots + x_{r-1})$在$p + r$列之前的各列中没有分量，而在列$p + r$中的分量是$d_Ix_{r-1}$。于是这个元素属于$Z_r^{p,q}$，它的$D$表示$d_r$。

反之，设$x_0$在$E_1$中的类等于某个$z \in Z_r^{p,q}$的类。由$r = 1$情形下的@eq:dbcx-page，存在$z = x_0 + f + Dg$，满足$f \in {}^{I}F^{p+1}$和$g \in {}^{I}F^p$。所以$D(x_0 + f) = Dz$属于${}^{I}F^{p+r}$。$f$在列$p + 1, \dots, p + r - 1$中的分量是$x_i$。

对于$r = 2$取$x_1 = (-1)^py$。
:::

@fig:dbcx-staircase给出$d_2$。$y$的选取不影响$E_2$中的类。

::: figure fig:dbcx-staircase {fig=a10-dbcx-staircase width=0.9}
分两步算微分$d_2$。从$x_0$出发，映射$d_I$向右移动。对下方某一行中的某个$y$，结果得到$d_{II}y$。于是$d_Iy$代表$d_2[x_0]$，相差符号$(-1)^p$。
:::

::: example ex:dbcx-nine (开复合体的所有页面)
对复形@eq:dbcx-nine，第一个谱序列满足${}^{I}E_1 = {}^{I}E_2$，在$(0, 0)$、$(0, 1)$、$(0, 2)$和$(2, 0)$处各有一个类。对$d_2$，从$x_0 = x$开始。于是$d_Ix = u = d_{II}y$，且$d_2[x] = [d_Iy] = [w]$。对$a$，有$d_Ia = v = d_{II}b$和$d_Ib = 0$，所以$d_2[a] = 0$。页${}^{I}E_3 = {}^{I}E_\infty$在$(0, 0)$处有$e$的类，在$(0, 2)$处有$a$的类。

第二个谱序列从${}^{II}E_1$开始，在$(0, 0)$处有$e$的类，在$(1, 1)$处有$b$的类，其微分是$0$，因此${}^{II}E_1 = {}^{II}E_\infty$。两个极限在总次数$0$和$2$处的维数都是$1$，与@ex:dbcx-opening中一样。
:::

## 用计算机算出的两个谱序列

在域上，所有页的维数都来自秩。设$C$为有限维滤过复形，记$\rho_n(p, q)$为映射$F^pC^n \to C^{n+1}/F^qC^{n+1}$的秩，该映射由$d$诱导。则$\dim Z_r^{p,n-p} = \dim F^pC^n - \rho_n(p, p + r)$。

::: proposition prop:dbcx-ranks (由秩求各页) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
记$z_r^p(n) = \dim Z_r^{p,\,n-p}$。对$r \geq 1$和$n = p + q$，
$$ \dim E_r^{p,q} = z_r^p(n) - z_{r-1}^{p+1}(n) - z_{r-1}^{p-r+1}(n - 1) + z_r^{p-r+1}(n - 1) . $$ {#eq:dbcx-ranks}
:::

::: proof
设$W = Z_{r-1}^{p-r+1}$在次数$n - 1$。由@eq:dbcx-page，分母的维数是$z_{r-1}^{p+1}(n) + \dim dW - \dim(Z_{r-1}^{p+1} \cap dW)$。满足$dw \in F^{p+1}C$的元素$w \in W$正是$Z_r^{p-r+1}$的元素，它们的$dw$在$Z_{r-1}^{p+1}$中。所以交集是$dZ_r^{p-r+1}$。映射$d$在$W$上和$Z_r^{p-r+1}$上的核相同。因此$\dim dW - \dim dZ_r^{p-r+1} = z_{r-1}^{p-r+1}(n - 1) - z_r^{p-r+1}(n - 1)$。
:::

::: algorithm alg:dbcx-two (双复形的两个谱序列)
输入：一个双复形，它在元素个数为素数的域上只有有限个基元素。输出：对所有$r \geq 1$的$\dim {}^{I}E_r^{p,q}$与$\dim {}^{II}E_r^{p,q}$。

1. 用@alg:chcx-total构造$D$的矩阵。给$C^{p,q}$的每个基元素分别赋予第一个谱序列的层$p$和第二个谱序列的层$q$。
2. 数字$\rho_n(p, q)$是块$D$的秩，其列来自层$\geq p$，行来自层$< q$。
3. 返回数@eq:dbcx-ranks，直到$r$大于层数。
:::

```go file=examples/A10/dbcx/pages.go region=page
func (f Filtered) Page(r, p, n int) int {
    return f.z(r, p, n) - f.z(r-1, p+1, n) - f.z(r-1, p-r+1, n-1) + f.z(r, p-r+1, n-1)
}
```

::: algorithm alg:dbcx-staircase (阶梯)
输入：如前所述的双复形，以及满足$d_{II}x_0 = 0$的$x_0 \in C^{p,q}$。输出：使@eq:dbcx-staircase的$x_i$存在的最大$r$，这些$x_i$和$d_Ix_{r-1}$；或者返回无法进行，因为$x_0$是上循环的分量。

1. 对$r = 1, 2, \dots$，把所有$x_1, \dots, x_{r-1}$一起解方程@eq:dbcx-staircase。
2. 当$r$是使得$r + 1$无解的第一个数时，返回$r$的解。
3. 若列编号$p + r$超出复形范围，则返回该上循环。
:::

必须对所有$x_i$一起求解。一个错误的$x_1$可能使阶梯停止，尽管换一个$x_1$可以继续。对最大的$r$，类$d_r[x_0]$不是$0$，否则$x_0$会存活到第$r + 1$页。程序包`examples/A10/dbcx`的测试在两个情形上分别运行两个程序：情形一为@eq:dbcx-nine，情形二为$100$，都是$\mathbb{F}_3$上的随机双复形。两个极限在每个总次数上的维数相同，且与$D$的秩一致。

::: check chk:dbcx-double
1. 第二个谱序列在位置$(3, 1)$处的类位于网格的哪里，它的$d_2$又走向哪个位置？
2. 在@ex:chcx-square中，以$\mathbb{Q}$代替$\mathbb{Z}$，${}^{I}E_1$是什么？
3. 一个双复形的非零项只出现在$q \in \{0, 1\}$。第一个序列中哪些微分可以非零？
:::
