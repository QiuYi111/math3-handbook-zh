---
title: Tutte 矩阵
---

第二章用花算法求出了最大匹配。行列式给出一种更简单的完美匹配检验法：把随机数填入矩阵，再计算它的秩。检验可能出错，但出错概率可以任意小。

## 一个能检测完美匹配的行列式

::: definition def:gmx-tutte-matrix (Tutte 矩阵)
设$G$是一个图，顶点为$1, \dots, n$。对每条满足$i < j$的边$ij$，取一个变量$x_{ij}$。**Tutte 矩阵**$T(G)$是一个$n \times n$矩阵：对每条满足$i < j$的边$ij$，在$(i, j)$处填$x_{ij}$，在$(j, i)$处填$-x_{ij}$；其他位置都填$0$。
:::

::: lean def:gmx-tutte-matrix
:::

矩阵是反对称的：$T^{\mathsf T} = -T$。它的行列式是关于变量$x_{ij}$的多项式，系数为整数。@exr:gmat-tutte-matrix要求证明 Tutte 的以下定理[@tutte1947]。我们在这里证明它。

::: theorem thm:gmx-tutte-matrix (Tutte 的行列式定理) {lean="none: the Tutte matrix is not in Mathlib; the expansion of its determinant is long"}
多项式$\det T(G)$不为零当且仅当$G$存在完美匹配。对于每一个完美匹配$M$，单项式$\prod_{e \in M} x_e^2$在$\det T(G)$中的系数为1。
:::

::: proof
由@thm:det-formula，$\det T = \sum_\sigma \operatorname{sgn}\sigma \prod_i T_{i\sigma(i)}$。只有当对每个$i$，$i\sigma(i)$都是边时，一项才不为零。此时$\sigma$没有不动点，它的每个循环都沿着$G$的边走。长度为 2 的循环$(i\,j)$把边$ij$用两次，得到$T_{ij}T_{ji} = -x_{ij}^2$。

首先消去含奇循环的排列$\sigma$。在$\sigma$中位于奇循环上的顶点里，取最小的一个。令$\sigma'$为把$\sigma$中经过该顶点的奇循环反转后得到的排列。则$\sigma'$的奇循环作为集合与原排列相同，所以同一次反转会把它变回去，且$\sigma'' = \sigma$。该循环长度至少为 2，所以$\sigma' \ne \sigma$。两个排列的循环长度相同，所以$\operatorname{sgn}\sigma' = \operatorname{sgn}\sigma$。反转把循环上的每个因子$T_{i\sigma(i)}$替换为$T_{\sigma(i)i} = -T_{i\sigma(i)}$。循环长度为奇数，所以乘积变号。因此$\sigma$和$\sigma'$的项相互抵消。

其他项来自所有循环都是偶循环的排列。偶循环中每隔一条边取一条，就得到其顶点的一个完美匹配；长度为 2 的循环就是一条边。因此，如果$G$没有完美匹配，就没有项剩下，于是$\det T = 0$。

设$M$是一个完美匹配，$\sigma_M$为交换$M$中每条边的两个端点所得的排列。它有$n/2$个长度为 2 的循环，所以$\operatorname{sgn}\sigma_M = (-1)^{n/2}$，其项为$(-1)^{n/2}\prod_{e \in M}(-x_e^2) = \prod_{e \in M} x_e^2$。另一个只含偶循环的排列，只有每个变量的幂都是 2 时，才能给出这个单项式。长度至少为 4 的循环用的边各不相同，每条只用一次，所以该排列只有长度 2 的循环，都在$M$的边上。它就是$\sigma_M$，系数为 1。
:::

@fig:gmx-tutte-matrix展示了$K_4$情形的定理。此时$\det T$是一个多项式的平方。这对每个偶数阶的反对称矩阵都成立：这个多项式叫 Pfaffian，A2 会结合交错形式来讲它。

::: figure fig:gmx-tutte-matrix {fig=d3-gmx-tutte-matrix width=0.85}
左：$K_4$的 Tutte 矩阵。右：$K_4$的三个完美匹配。行列式为$(x_{12}x_{34} - x_{13}x_{24} + x_{14}x_{23})^2$，每个匹配给出括号中多项式的一项。
:::

## Schwartz–Zippel 引理

含很多变量的多项式很难展开，但容易在一点求值；非零多项式在随机点上很少为零。**Schwartz–Zippel 引理**（由 J. T. Schwartz 和 R. Zippel 提出）给出了这一概率的上界 [@schwartz1980；@zippel1979]。

::: theorem thm:gmx-schwartz-zippel (Schwartz–Zippel 引理)
设$p$是域$F$上关于$x_1, \dots, x_m$的多项式，不为零，总次数为$d$。设$S \subseteq F$是有限集，从$S$中独立、均匀地选取$s_1, \dots, s_m$。则
$$ \Pr\big[p(s_1, \dots, s_m) = 0\big] \le \frac{d}{\lvert S \rvert} . $$
:::

::: proof
对$m$作归纳。当$m = 1$时，非零、次数为$d$的多项式在$F$中至多有$d$个根。当$m \ge 2$时，把$p = \sum_{i=0}^{t} x_1^i q_i(x_2, \dots, x_m)$写成$q_t \ne 0$的形式。则$q_t$的总次数至多为$d - t$。设$A$是事件$q_t(s_2, \dots, s_m) = 0$。由归纳假设，$\Pr[A] \le (d - t)/|S|$。如果$A$不发生，则$p(x_1, s_2, \dots, s_m)$是关于$x_1$的$t$次非零多项式，且$s_1$是它的根的概率至多为$t/|S|$。所以
$$ \Pr[p = 0] \le \Pr[A] + \Pr[p = 0 \text{ and not } A] \le \frac{d - t}{\lvert S \rvert} + \frac{t}{\lvert S \rvert} . $$
:::

::: lean thm:gmx-schwartz-zippel
:::

::: corollary cor:gmx-random-matching-test (一个用于检测完美匹配的随机测试) {lean="none: rests on Tutte's determinant theorem"}
设$G$有$n$个顶点，$q$是素数。给$T(G)$的每个变量独立、均匀地取$\{0, 1, \dots, q - 1\}$中的一个值，并计算模$q$的行列式。如果$G$没有完美匹配，结果总是 0。如果$G$有完美匹配，结果是 0 的概率至多为$n/q$。
:::

::: proof
由@thm:gmx-tutte-matrix，$\det T$要么是零，要么是整系数多项式，且有一个系数为 1。在域$\mathbb{F}_q$中它仍不为零，因为系数 1 仍是 1。每一项的次数都是$n$。对@thm:gmx-schwartz-zippel取$F = \mathbb{F}_q$和$S = F$。
:::

::: algorithm alg:gmx-tutte-test (一个用于检测完美匹配的随机测试)
输入：一个有$n$个顶点的图$G$和一个素数$q$。

1. 如果$n$是奇数，则输出否
2. 对每条满足$i < j$的边$ij$，从$\{0, \dots, q - 1\}$中均匀地选取$s_{ij}$；在$(i, j)$处填$s_{ij}$，在$(j, i)$处填$q - s_{ij}$
3. 用高斯消元法计算这个矩阵模$q$的秩
4. 如果秩是$n$，则输出是。否则输出否。
:::

输出"是"时总是对的；输出"否"时出错的概率至多为$n/q$。函数`HasPerfectMatching`在`examples/D3/spectral`中，配合$q = 2^{31} - 1$使用。它按下面的方式填充矩阵：

```go file=examples/D3/spectral/spectral.go region=tutte
for _, e := range g.Edges() {
    i, j := e[0], e[1]
    x := rng.Uint64N(P) // a random value of the variable x_ij, from 0 to P - 1
    t[i][j] = x
    t[j][i] = (P - x) % P // the entry -x_ij modulo P
}
```

然后检验秩：

```go file=examples/D3/spectral/spectral.go region=tutte-test
t := TutteMatrix(g, rng)
return RankModP(t) == n // the determinant is nonzero modulo P
```

高斯消元法大约需要$n^3$次运算。由 L. Lovász 的一个定理【[@lovasz1979]】，秩还给出了最大匹配的大小。

::: theorem thm:gmx-lovasz-rank (Tutte 矩阵的秩) {lean="none: rests on the Tutte matrix and the Tutte-Berge formula"}
$T(G)$在变量$x_{ij}$的有理函数域上的秩是$2\nu(G)$。
:::

我们只证明下界。设$M$是一个最大匹配，$U$是它的$2\nu(G)$个顶点组成的集合。$U$的这些行和列组成$G[U]$的 Tutte 矩阵，该矩阵有完美匹配$M$。由@thm:gmx-tutte-matrix，它的行列式不为零，所以秩至少为$2\nu(G)$。对随机取值，秩为$2\nu(G)$的概率至少为$1 - n/q$。测试在 400 个随机图上把`MatchingNumber`与第二章的花算法作比较。

## 多米诺铺砖

一张多米诺骨牌覆盖棋盘上两个相邻的方格。用多米诺铺满$m \times n$棋盘，就是网格图$P_m \square P_n$的一个完美匹配：每张多米诺是连接两个方格的一条边。当$m = 2$时，左边一列要么放一张竖的多米诺，要么放两张横的多米诺，所以铺法数$f(n)$满足$f(n) = f(n - 1) + f(n - 2)$，其中$f(1) = 1$，$f(2) = 2$。这些是斐波那契数，且$f(5) = 8$。@fig:gmx-dominoes展示了这八种铺法。

对每个固定的$m$，这些数关于$n$满足一个线性递推，例如$m = 3$时的$f(n) = 4f(n - 2) - f(n - 4)$，但递推式会随$m$增大而变长。P. W. Kasteleyn，以及独立得到结果的 H. N. V. Temperley 和 M. E. Fisher，找到了对所有$m$和$n$都适用的乘积公式 [@kasteleyn1961；@temperley1961]。

::: theorem thm:gmx-kasteleyn (Kasteleyn 的公式) {lean="none: needs Pfaffians and plane graphs, which Mathlib does not have"}
一个$m \times n$棋盘的骨牌铺法数是
$$ \prod_{j=1}^{\lceil m/2 \rceil} \prod_{k=1}^{\lceil n/2 \rceil} \left( 4\cos^2\frac{\pi j}{m+1} + 4\cos^2\frac{\pi k}{n+1} \right) . $$
:::

我们不证明它。思路是：在网格的 Tutte 矩阵中选取符号，使它的 Pfaffian 的所有项符号相同。于是铺法数等于$\sqrt{|\det|}$，其中的矩阵，其特征值来自路径的特征值。对于$m = 2$和$n = 5$，三个因子是$1 + 3$、$1 + 1$和$1 + 0$，乘积为 8。对于$4 \times 4$棋盘，乘积是 36。当$m$和$n$都是奇数时，对应$j = (m+1)/2$和$k = (n+1)/2$的因子是 0，这是必然的。

::: figure fig:gmx-dominoes {fig=d3-gmx-dominoes width=0.85}
左：八种$2 \times 5$板的多米诺铺砖方式。右：一种$4 \times 4$板的铺砖方式，共有36种，以及它所对应的网格图的完美匹配。
:::

::: check chk:gmx-tutte-matrix
1. 只用$T^{\mathsf T} = -T$这一事实，证明当$n$为奇数时$\det T(G) = 0$。
2. 求路径 $1, 2, 3, 4$ 的 $\det T(P_4)$。
3. 用两种方法求$2 \times 3$棋盘的骨牌铺法数：用递推，以及用@thm:gmx-kasteleyn。
:::
