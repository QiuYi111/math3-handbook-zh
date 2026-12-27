---
title: 一个域上的向量空间
---

域$F$上的向量空间由@def:vector-space中的八条规则定义，其中标量取自$F$。A1第4.7节已经作了这一改动，并指出消元法可以照用，不需要其他改动。本卷中$F$总是域，而“空间”指$F$上的向量空间。当有两个域同时出现时，我们说“$F$上的空间”或“$F$-空间”。本节汇集本卷其余部分用到的例子，并考察最小的平面。

## 标准例子

由$F$的$n$个元素组成的列表$F^n$，按元素逐个进行运算，构成一个空间。矩阵$F^{m \times n}$也一样。对任意集合$X$，从$X$到$F$的函数构成空间$F^X$，其中$(f + g)(x) = f(x) + g(x)$，$(cf)(x) = cf(x)$。$F^X$有两种情形经常用到：$X = \{1, \dots, n\}$时得到$F^n$，$X = \mathbb{N} = \{0, 1, 2, \dots\}$时得到序列空间$F^{\mathbb{N}}$。

多项式$F[x]$按系数逐项相加、逐项数乘，构成一个空间。把多项式看作它的系数序列$(a_0, a_1, a_2, \dots)$，该序列从某一项起全为零。若这样看，多项式空间是序列空间的一个子空间。

::: pitfall pit:fld-polynomial-function (多项式不是它的函数。)
在$\mathbb{R}$上，两个不同的多项式总在某一点取不同的值，因此A1可以把多项式与其函数等同起来。在有限域上，这一点不成立。在$\mathbb{F}_2[x]$中，多项式$x^2 + x$不是零多项式，但在$x = 0$处取$0$，在$x = 1$处取$1 + 1 = 0$。因此它在$\mathbb{F}_2$上给出零函数。本卷把多项式看作它的系数列表，并且$x^2 + x \neq 0$在$\mathbb{F}_2[x]$中。
:::

一个域是它每个子域上的空间。如果$F$是$K$的子域，那么$K$的元素可以相加；$c$∈$F$与$a$∈$K$的乘积$ca$是一个数乘。空间的各条规则就是域$K$的规则。因此，$\mathbb{C}$是$\mathbb{R}$上的空间，$\mathbb{R}$是$\mathbb{Q}$上的空间，$\mathbb{Q}(\sqrt{2})$是$\mathbb{Q}$上的空间，基为$1$、$\sqrt{2}$。这些空间是@sec:fld-change-of-field的内容。

## 任意域上的消元法

高斯消元法（@alg:gauss-jordan）只使用两件事：把某一行的倍数加到另一行，以及除以主元。它不用关于数的其他事实，所以用该域的算术，就能在任意域上运行。下面的Go版本把域作为参数。一个`Field[E]`就是类型为`E`的元素上带有运算`Zero`、`One`、`Add`、`Neg`、`Mul`、`Inv`和`IsZero`的对象。这个包有两个域：`Fp`是模素数的整数，`Q`是`math/big`的精确有理数。

::: algorithm alg:fld-rref (域上的行最简形式)
1. 设$\mathit{row} = 1$
2. 从$\mathit{col}$的每一列开始，从左到右
3. | 找一行$k \ge \mathit{row}$，使它在第$\mathit{col}$列的元素非零；若找不到，就进入下一列
4. | 交换第$k$行和第$\mathit{row}$行，并把第$\mathit{row}$行除以它的主元
5. | 从其他每一行中减去第$\mathit{row}$行的适当倍数，使该列其余元素都为零
6. | 把$\mathit{col}$记为主元列内的列，并把$\mathit{row}$加1
7. 返回矩阵和主元列
:::

```go file=examples/A2/field/field.go region=rref
var pivots []int
row := 0
for col := 0; row < len(r) && col < len(r[0]); col++ {
    k := row // find a nonzero entry at or below row in this column
    for k < len(r) && f.IsZero(r[k][col]) {
        k++
    }
    if k == len(r) {
        continue // no pivot in this column
    }
    r[row], r[k] = r[k], r[row]
    inv := f.Inv(r[row][col])
    for j := range r[row] { // make the pivot 1
        r[row][j] = f.Mul(inv, r[row][j])
    }
    for i := range r { // clear the column above and below
        if i != row && !f.IsZero(r[i][col]) {
            c := f.Neg(r[i][col])
            for j := range r[i] {
                r[i][j] = f.Add(r[i][j], f.Mul(c, r[row][j]))
            }
        }
    }
    pivots = append(pivots, col)
    row++
}
```

::: example ex:fld-system-f5 (五元素域上的方程组)
解$\mathbb{F}_5$：
$$ x + 2y + 3z = 1 , \qquad 2x + y + z = 0 , \qquad 3x + y = 2 . $$
用第1行的2倍去减第2行，用第1行的3倍去减第3行。模5得
$$ \left[\begin{array}{ccc|c} 1 & 2 & 3 & 1 \\ 0 & 2 & 0 & 3 \\ 0 & 0 & 1 & 4 \end{array}\right] , $$
例如，第2行的第2个元素是$1 - 2 \cdot 2 = -3 = 2$，第3行的第3个元素是$0 - 3 \cdot 3 = -9 = 1$。2的逆是3，所以第2行乘以3得到$y = 9 = 4$。第3行说明$z = 4$。接着$x = 1 - 2 \cdot 4 - 3 \cdot 4 = -19 = 1$。唯一的解是$(1, 4, 4)$。Go测试把它代入每个方程检验：以第二个方程为例，$2 + 4 + 4 = 10 = 0$。
:::

矩阵的秩随域而变。整数矩阵是$\mathbb{Q}$上的矩阵，化简后也是每个$\mathbb{F}_p$上的矩阵。在$\mathbb{F}_p$上消元，就是在$\mathbb{Q}$上消元并保留余数，只要没有主元是$p$的倍数。当某个主元是$p$的倍数时，模$p$的秩可能下降。

::: example ex:fld-rank-depends (随域而变的秩)
数 1、2 和 6 上的范德蒙德矩阵是
$$ A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 4 \\ 1 & 6 & 36 \end{bmatrix} , \qquad \det A = (2 - 1)(6 - 1)(6 - 2) = 20 . $$
在$\mathbb{Q}$上，它的秩为3。在$\mathbb{F}_5$上，6变成1，36也变成1，所以第1行和第3行相等，秩为2。在$\mathbb{F}_2$上，各行是$(1, 1, 1)$、$(1, 0, 0)$、$(1, 0, 0)$，秩又是2。在$\mathbb{F}_3$和$\mathbb{F}_7$上，秩为3，因为3和7都不能整除20。一般地，设$r$是在$\mathbb{Q}$上的秩。在$\mathbb{F}_p$上的秩至多为$r$；只有$p$中的素数能整除每个$r \times r$阶子式时，秩才会变小，这里只有2和5。
:::

## 有限域上的平面

域含$q$个元素时，空间$\mathbb{F}_q^2$共有$q^2$个点。过原点的直线由一个非零向量$v$生成，就是它的$q$个倍数$tv$。两个非零向量互为倍数时，确定同一条直线，并且每条直线上有$q - 1$个非零向量。因此，（过原点的直线共有）
$$ \frac{q^2 - 1}{q - 1} = q + 1 $$
条。当$\mathbb{F}_3$时这是4，即@fig:fld-opening中的4条直线。一般的直线形如集合$p + \operatorname{span}(v)$，就是把一条过原点的直线平移一个点$p$。同一条过原点的直线的各个平移副本互相平行：它们不相交，并且合起来覆盖整个平面。每条过原点的直线有$q^2 / q = q$个副本，所以在$\mathbb{F}_q$上的平面共有$q(q + 1)$条直线；当$q = 3$时是12条。@fig:fld-finite-plane-lines画出了全部12条。

::: figure fig:fld-finite-plane-lines {fig=a2-fld-finite-plane-lines width=0.95}
$\mathbb{F}_3$上的平面中的12条直线，分为4组平行线。在每个小图中，同一方向的3条直线用3种颜色画出，它们合起来覆盖9个点。来自不同小图的两条直线恰好交于一点。
:::

图中展示了有限几何的公理。两点恰在一条直线上，方向不同的两条直线恰交于一点。证明归结为解一个$2 \times 2$方程组，就像在$\mathbb{R}$上那样。这类平面用于设计实验，@exr:fld-plane-design则计算其中的各个部分。

::: check chk:fld-spaces
1. 列出$\mathbb{F}_5^2$中经过$(0, 0)$和$(1, 3)$的直线上的点。$\mathbb{F}_5^2$中有多少条过原点的直线？
2. 找出一个非零多项式，$\mathbb{F}_3[x]$中的这个多项式在$\mathbb{F}_3$上取零函数。
3. $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$在$\mathbb{Q}$上、在$\mathbb{F}_2$上以及在$\mathbb{F}_3$上的秩是多少？
:::
