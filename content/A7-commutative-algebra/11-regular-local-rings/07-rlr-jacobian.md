---
title: 雅可比准则
章节：RLR-雅可比矩阵
---

## 将点移动到原点

@lem:rlr-linear从线性部分读出原点处的嵌入维数。在其他点，线性部分由导数给出。设$P = k[x_1, \dots, x_n]$。偏导数$\partial f/\partial x_j$是$f$作为$x_j$上的多项式、在其余变量的多项式环中的形式导数。它在任何特征下都满足和与积的求导法则，如A5中的@prop:sepn-derivative-rules。

对于$f_1, \dots, f_m \in P$和$a \in k^n$，设$J(a)$是定义在$k$上的$m \times n$矩阵，其第$i$行第$j$列的元素为$(\partial f_i/\partial x_j)(a)$。它是$f_1, \dots, f_m$在$a$处的雅可比矩阵。

::: lemma lem:rlr-rank (由导数求嵌入维数)
设$k$为任意域，$I = (f_1, \dots, f_m)$是$P$的理想，$a \in k^n$是$f_i$的公共零点。设$\mathfrak{m}_a = (x_1 - a_1, \dots, x_n - a_n)$和$A = (P/I)_{\mathfrak{m}_a}$。则
$$ \operatorname{edim} A = n - \operatorname{rank} J(a) . $$ {#eq:rlr-rank}
:::

::: proof
令$y_j = x_j - a_j$。对每个$f \in P$，我们断言
$$ f = f(a) + \sum_{j=1}^n \frac{\partial f}{\partial x_j}(a)\, y_j + (\text{terms of degree at least } 2 \text{ in the } y_j) . $$ {#eq:rlr-taylor}
这对常数和$x_j$成立。若它对$f$和$g$成立，则它对$f + g$成立，并由乘积法则对$fg$成立。所以它对所有多项式成立。从$x_j$到$y_j$的变量替换把$a$移到原点，而$f_i$的线性部分是$J(a)$的第$i$行。现在应用@lem:rlr-linear。
:::

::: lean lem:rlr-rank
:::

该引理适用于任意理想，但需要一个坐标在$k$中的点。它描述了比较的一侧。另一侧是$A$的维数。

## 准则

设 $k$ 是代数闭的，$X \subseteq k^n$ 是一个不可约的仿射簇，其坐标环为 $k[X] = P/I(X)$ 和 $d = \dim k[X]$。$X$ 在 $a \in X$ 处的局部环是将 $k[X]$ 在于 $a$ 处消失的函数构成的最大理想 $\mathfrak{m}_a$ 上的局部化。我们称 $X$ 在 $a$ 处是正则的，如果该环是正则的；否则称为在 $a$ 处是奇点的。

::: theorem thm:rlr-jacobian (雅可比准则)
设$k$是一个代数闭域，$X \subseteq k^n$是维数为$d$的不可约仿射簇。设$f_1, \dots, f_m$生成理想$I(X)$。则对任意$a \in X$
$$ \operatorname{rank} J(a) \le n - d , $$
且$X$在$a$处正则当且仅当$\operatorname{rank} J(a) = n - d$。
:::

::: proof
设$A$是$X$在$a$处的局部环。理想$I(X)$是素理想（@prop:nlst-varieties），所以$k[X]$是仿射整环。由@thm:nlst-dimension可知，$k[X]$中每条极大素理想链的长度都是$d$。以$\mathfrak{m}_a$为终点且不能再细化的链是极大的，因为它从$0$开始，而$\mathfrak{m}_a$是极大理想。所以$\dim A = d$。由@lem:rlr-rank可知，$\operatorname{edim} A = n - \operatorname{rank} J(a)$。于是$d \le \operatorname{edim} A$就是第一个结论，而等号成立即表示正则。
:::

::: lean thm:rlr-jacobian
:::

这就是**雅可比准则**。对$f_i$的假设不能去掉：它们必须生成整个理想$I(X)$，仅有零点集为$X$的多项式是不够的。方程$x^2 = 0$在$k^1$中的零点集是$X = \{0\}$，维数为$0$。它的导数$2x$在$0$处为零，所以秩为$0$而不是$n - d = 1$。但$I(X) = (x)$，且$x$的导数为$1$。方程$x^2$描述环$k[x]/(x^2)$，这个环不是正则的。若多项式$f_i$的零点集为$X$，且在$a$处秩为$n - d$，则$X$在$a$处仍然正则。把它们加入$I(X)$的生成元不会降低秩。只有反向命题不成立。

对于可约簇$X$，维数取决于点。设$f_1, \dots, f_m$生成$I(X)$，$A$是$X$在$a$处的局部环。$A$的极小素理想对应于$X$中经过$a$的各个分支，所以$\dim A$是这些分支中维数的最大值。由@lem:rlr-rank可知，$A$正则当且仅当$\operatorname{rank} J(a) = n - \dim A$。例如，设$X$是平面$z = 0$与$z$轴的并，且$I(X) = (z) \cap (x, y) = (xz, yz)$。$J$的两行是$(z, 0, x)$和$(0, z, y)$。在$(0, 0, 1)$处秩为$2 = 3 - 1$，在$(1, 0, 0)$处秩为$1 = 3 - 2$，所以$X$在这两点都正则。在原点处秩为$0$，小于$3 - 2$，所以$X$在该点奇异。

::: example ex:rlr-cone (锥的顶点)
多项式$xz - y^2$不可约：它作为$x$的多项式次数为$1$，且系数$z$和$-y^2$没有公因子。所以它生成锥$X \subset k^3$的理想，其中$n - d = 1$。矩阵为
$$ J = \begin{pmatrix} z & -2y & x \end{pmatrix} . $$
它的秩为$0$当且仅当$x = z = 0$且$2y = 0$。在锥上，$x = 0$推出$y = 0$。所以在任何特征下，原点都是唯一的奇点。@fig:rlr-cone说明了这一点。
:::

::: figure fig:rlr-cone {fig=a7-rlr-cone width=0.5}
锥$xz = y^2$及锥上过顶点的三条直线，沿方向$(1, 0, 0)$、$(0, 0, 1)$和$(1, 1, 1)$，图中方向标为$(x, y, z)$。这些方向线性无关，所以没有平面包含它们。这与顶点处的嵌入维数$3$一致。
:::

::: example ex:rlr-twisted-cubic (扭转三次曲线)
设$X = \{(t, t^2, t^3)\} \subset k^3$。映射$k[x, y, z] \to k[t]$满足$x \mapsto t$、$y \mapsto t^2$和$z \mapsto t^3$，其核为$(y - x^2, z - x^3)$。所以这是$I(X)$，且$d = 1$。矩阵为
$$ J(a) = \begin{pmatrix} -2t & 1 & 0 \\ -3t^2 & 0 & 1 \end{pmatrix} . $$
最后两列在每一点都给出秩$2 = n - d$，所以$X$处处正则（@fig:rlr-jacobian）。
:::

::: figure fig:rlr-jacobian {fig=a7-rlr-jacobian width=0.62}
扭转三次曲线在$t = -1$、$0$和$1$处的情形。每一点上的两个箭头是雅可比矩阵的两行，分别是$y - x^2$（深色）和$z - x^3$（灰色）的梯度，长度在空间中已缩放到相同。它们线性无关，曲线沿与两者都垂直的方向延伸。
:::

::: algorithm alg:rlr-jacobian (雅可比矩阵的秩)
输入：关于$n$个变量的多项式$f_1, \dots, f_m$，系数在$\mathbb{Q}$中，以及一个公共零点$a \in \mathbb{Q}^n$。输出：$\operatorname{rank} J(a)$。$a$处的嵌入维数是$n$减去这个秩。与@alg:rlr-edim一样，程序取整数系数。

```go file=examples/A7/regular/regular.go region=jacobian
m := make([][]*big.Rat, len(fs))
for i, f := range fs {
    m[i] = make([]*big.Rat, len(a))
    for j := range a {
        m[i][j] = Eval(Partial(f, j), a) // the entry df_i/dx_j at a
    }
}
return Rank(m) // by exact Gaussian elimination
```
:::

测试在扭转三次曲线上尝试的每个点$(t, t^2, t^3)$处都得到秩$2$，只在锥的顶点处得到秩$0$。

## 奇异点集

::: corollary cor:rlr-singular-locus (奇异点组成闭集)
设$X \subseteq k^n$同@thm:rlr-jacobian。$X$的奇异点组成$X$的闭子集。它是$f_1, \dots, f_m$的零点集，也是矩阵$(\partial f_i/\partial x_j)$所有$n - d$阶子式的零点集。这些子式就是它有$n - d$行、$n - d$列的子矩阵的行列式。
:::

::: proof
由@thm:rlr-jacobian可知，当且仅当$\operatorname{rank} J(a) < n - d$时，$X$在$a$处奇异。域上的矩阵的秩至少为$r$，当且仅当存在$r$行和$r$列构成可逆矩阵，因为行秩与列秩相等（A1，@thm:row-rank-column-rank）。因此该条件表示所有大小为$n - d$的子式在$a$处都为零。对$X = k^n$，数$n - d$为$0$。空子式的值为$1$，因此没有奇点。
:::

::: lean cor:rlr-singular-locus
:::

::: example ex:rlr-umbrella (一条奇点直线)
多项式$x^2 - y^2z$不可约：它关于$z$的次数为$1$，且$x^2$与$y^2$没有公因式。对曲面$x^2 = y^2z$，我们得到$J = (2x, -2yz, -y^2)$。若这一行为零，则$y = 0$，方程给出$x = 0$。反之，这一行在每个点$(0, 0, z)$处都为零。因此奇点集是$z$轴，在任意特征（@fig:rlr-singular-locus）下都成立。
:::

::: figure fig:rlr-singular-locus {fig=a7-rlr-singular-locus width=0.55}
这个实曲面是$x^2 = y^2z$。当$z > 0$时，两个片$x = \pm y\sqrt z$沿$z$轴相交；当$z < 0$时，只剩这条轴。轴上所有点都是奇点。轴的虚线部分被一个面片挡住。
:::

一个代数簇的所有点都能是奇点吗？不可约超曲面总有一个正则点（@exr:rlr-hypersurface）。G7 证明每个不可约代数簇都有一个正则点。

在非代数闭域上，@lem:rlr-rank对坐标为$k$中元素的点仍成立。在另一个极大理想处，余域为$\kappa$，局部环为$A$，取$\kappa$中的导数类。秩为$n - \dim A$仍然充分，但当$\kappa$在$k$上不可分时，它可能不再必要。@exr:rlr-zariski证明了第一个结论，并给出一个所有导数都为零的正则局部环。

::: check chk:rlr-jacobian
1. 求$xy = z^2$在特征为$2$的代数闭域上的奇点。
2. 对$x^2 + y^2 - 1$计算$J$。在什么特征下，零点集上每一点的秩都是$0$？为什么这不与@thm:rlr-jacobian矛盾？
3. 曲线$X$在$k^3$中的维数为$1$，而$I(X)$需要三个生成元。@thm:rlr-jacobian允许$J(a)$有哪些秩？
:::
