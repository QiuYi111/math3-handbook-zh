---
title: 行化简
---

@sec:elimination里讲的消元法要求每一列的对角线上都有非零项。下面是一个永远做不到的例子，交换也没用：

$$ \begin{aligned} x_1 + 3x_2 \phantom{{}+ x_3} + 2x_4 &= 1 \\ 2x_1 + 6x_2 + x_3 + 7x_4 &= 4 \\ x_1 + 3x_2 + 2x_3 + 8x_4 &= 5 \end{aligned} $$ {#eq:free-example}

用$R_2 \to R_2 - 2R_1$和$R_3 \to R_3 - R_1$清除第1列：

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 2 & 6 & 1 & 7 & 4 \\ 1 & 3 & 2 & 8 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 4 \end{array}\right]. $$

第二行算出来是$2 - 2 \cdot 1 = 0$、$6 - 2 \cdot 3 = 0$、$1 - 0 = 1$、$7 - 4 = 3$和$4 - 2 = 2$。现在第2列的第2行和第3行都是零，怎么换也换不上来非零项：未知数$x_2$从第一个方程以下的每个方程中都消失了。办法是不再坚持对角线。转到第3列，用第2行的元素1，通过$R_3 \to R_3 - 2R_2$把它下面的项消掉：

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 4 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$

最后一行是$0 = 0$，不管未知数怎么取都成立。前两行是$x_1 + 3x_2 + 2x_4 = 1$和$x_3 + 3x_4 = 2$。它们各自以一个另一个方程里没有的未知数开头，所以可以解出$x_1$和$x_3$，而把$x_2$和$x_4$留在那里不动。结果不是一个三角形，而是一个阶梯形。

## 阶梯形

非零行从左边数起的第一个非零元素，叫做这一行的*主元*。

::: definition def:echelon-form (阶梯形)
如果下面两件事都成立，就称这个矩阵处于**阶梯形**：每个零行都在所有非零行的下面；每个非零行的主元都在它上面一行主元的右边。
:::

::: definition def:pivot (主元)
阶梯形矩阵的**主元**是它的某个非零行的首个非零元素。包含主元的列称为主元列。
:::

首个非零元素逐行向下移动，并向右移动一列或更多列，如@fig:echelon-staircase所示。阶梯下方的所有元素都是零。上文计算结尾处的矩阵处于阶梯形，其主元是第1列和第3列中的两个1。@ex:elimination-three中的三角矩阵也处于阶梯形，其对角线上的主元是1、$-1$和7。

::: figure fig:echelon-staircase {fig=a1-staircase width=0.75}
阶梯形的阶梯。（a）主元用方块表示，依次向右下方移动；星号代表任意数，阶梯下方的元素都是零。（b）在简化阶梯形中，每个主元都是1，且其所在列的其余元素都是零。没有主元的列对应自由变量。
:::

阶梯形已足够用于回代。如果再化简主元列，就可以不经过回代直接读出解。

::: definition def:reduced-echelon-form (简化阶梯形)
如果一个矩阵满足以下条件，就称它处于**简化阶梯形**：它处于阶梯形，每个主元都是1，且每个主元都是其所在列中唯一的非零元素。
:::

在三个矩阵中

$$ \begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, $$

第一个是简化阶梯形。第二个是阶梯形，但不是简化阶梯形，因为第3列的主元1上方有元素3。第三个完全不是阶梯形：第二行的首个非零元素在第一行首个非零元素的左边。交换这两行后，它就变成简化阶梯形。

## 高斯-约当算法

**行化简**是通过行变换把矩阵化为简化阶梯形的过程。下面的算法逐列进行。它维护一个计数器$r$，记录下一个主元要放入的行。在每一列中，它查找第$r$行或该行以下的非零元素。如果没有，这一列就没有主元，算法继续处理下一列。如果有，就把那一行交换到第$r$行，将该行除以这个元素，使主元变成1，并清除主元上方和下方的元素。整个过程中，$a_{ik}$表示当前矩阵在已完成各步之后的对应元素。

::: algorithm alg:gauss-jordan (高斯-约当行化简)
1. 设 $r = 1$
2. 对于$k = 1, 2, \dots, n$
3. | 若某行$i \ge r$满足$a_{ik} \neq 0$
4. | | 交换第$i$行和第$r$行
5. | | 将第$r$行乘以$1 / a_{rk}$
6. | | 每行对应$i \neq r$，设定$R_i \to R_i - a_{ik} R_r$
7. | | 记录$k$为主元列，并设定$r = r + 1$
8. 返回矩阵及其主元列
:::

::: example ex:gauss-jordan (带自由变量的行化简)
对@eq:free-example的增广矩阵运行@alg:gauss-jordan，矩阵共有$n = 5$列。在第1列中，第1行的元素已经是1，所以步骤4和5不作改变，步骤6是本节开头的两条行变换$R_2 \to R_2 - 2R_1$、$R_3 \to R_3 - R_1$。此时$r = 2$。第2列在第2行和第3行都是零，所以这一列没有主元。在第3列中，第2行的元素是1；步骤6是$R_3 \to R_3 - 2R_2$，主元上方的元素已经是0。此时$r = 3$。第4列和第5列在第3行都是零，所以这两列没有主元。所得结果是前面计算出的最后一个矩阵，它的主元列是第1列和第3列：

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$ {#eq:free-example-rref}
:::

手算时常常分两步更方便。先向下消元，化为阶梯形。再从最下面的主元开始向上处理，把每个主元化为1，并清除它上方的元素。仍用前面的例子，从@ex:elimination-three的阶梯形开始。步骤$R_2 \to -R_2$和$R_3 \to \frac{1}{7}R_3$把主元变为1；接着$R_2 \to R_2 - 3R_3$和$R_1 \to R_1 - R_3$清除第3列，$R_1 \to R_1 - R_2$清除第2列：

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & 0 & 7 & 21 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & 1 & 3 & 11 \\ 0 & 0 & 1 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 0 & 3 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 3 \end{array}\right]. $$

最后一列就是解$(1, 2, 3)$：简化后的矩阵明确给出了$x = 1$，$y = 2$，$z = 3$。这两步与算法所做的行变换相同，只是顺序不同；下面的@thm:rref-unique表明，顺序不会改变结果。

例子中的Go函数`RREF`是用于`float64`数矩阵的算法。第一部分选择主元行。它与第3步有两处不同。它从第$r$行及其下方的行中，选取元素绝对值最大的那一行；当某个元素的绝对值小于一个很小的容差`tol`时，就把它当作零。@sec:cost解释了这两个选择。

```go file=examples/A1/rref/rref.go region=pivot
p := row // the row with the largest entry in this column
for i := row + 1; i < m; i++ {
    if math.Abs(r[i][col]) > math.Abs(r[p][col]) {
        p = i
    }
}
if math.Abs(r[p][col]) <= tol {
    for i := row; i < m; i++ {
        r[i][col] = 0 // treat round-off as an exact zero
    }
    continue // no pivot: this column has a free variable
}
r[row], r[p] = r[p], r[row] // swap rows
```

第二部分是第5到第7步。行和列从0开始计数，计数器$r$是变量`row`。

```go file=examples/A1/rref/rref.go region=eliminate
pv := r[row][col]
for j := col; j < n; j++ {
    r[row][j] /= pv // scale the pivot row: the pivot becomes 1
}
for i := 0; i < m; i++ {
    if i == row || r[i][col] == 0 {
        continue
    }
    f := r[i][col]
    for j := col; j < n; j++ {
        r[i][j] -= f * r[row][j] // row i minus f times the pivot row
    }
    r[i][col] = 0
}
pivots = append(pivots, col)
row++
```

该软件包的测试在本章的例题上运行`RREF`。对于@eq:free-example，浮点版本的处理方式不同：第1列中绝对值最大的元素是第2行的2，所以它先交换第1行和第2行。最终它仍然得到@eq:free-example-rref。

::: theorem thm:rref-exists (简化阶梯形的存在性)
每一个矩阵都与一个简化阶梯形矩阵行等价。
:::

::: proof
设$A$为$m \times n$矩阵，对它运行@alg:gauss-jordan。算法在循环执行$n$轮后停止，并且只用行变换，所以结果与$A$行等价。我们在每一轮之后检验一个结论，从而证明结果是简化阶梯形。处理第$k$列的那一轮之后的结论，设此时计数器的值为$r$，包含两部分：当前矩阵的前$k$列构成一个简化阶梯形矩阵，并且第$r$行到第$m$行在这些列中都是零。第一轮开始之前$k = 0$，$r = 1$，此时结论不作任何断言。

假设处理完第$k$列后结论成立，现在看第$k + 1$列这一轮。如果从第$r$行开始都为零，在第$k + 1$列中也是如此，那么没有任何变化。此时第$r$行到第$m$行在第$1$列到第$k + 1$列中都是零，且第$k + 1$列没有首个非零元素，所以前$k + 1$列仍是简化阶梯形。否则，这一轮交换第$r$行或其下方的两行，缩放第$r$行，并从其他各行减去第$r$行的倍数。第$r$行到第$m$行在第$1$列到第$k$列中都是零，所以这些步骤都不改变前$k$列。之后，第$r$行在第$k + 1$列的首个非零元素是1，并且在所有先前主元的右边。第$k + 1$列除这个1外都是零，第$r + 1$行到第$m$行在第$1$列到第$k + 1$列中都是零。所以处理完第$k + 1$列后结论成立，其中用$r + 1$代替$r$。处理完第$n$列后，结论表明整个矩阵处于简化阶梯形。
:::

## 每个矩阵只有一个简化阶梯形

我们可以自行选择行变换的顺序，不同的顺序会经过不同的中间矩阵。连阶梯形也依赖于顺序：矩阵$\left[\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right]$和$\left[\begin{smallmatrix} 1 & 2 \\ 0 & 1 \end{smallmatrix}\right]$都是阶梯形，而$R_1 \to R_1 + R_2$把第一个变成第二个。简化阶梯形则不同。无论走哪条路，最终都会得到同一个矩阵。下面的证明是本章中最难的；初次阅读时可以暂且相信这个定理，继续往下读，学完@sec:homogeneous之后再回来看证明。

::: theorem thm:rref-unique (简化阶梯形的唯一性)
一个矩阵恰好与一个简化阶梯形矩阵行等价。
:::

::: proof
由@thm:rref-exists可知，至少存在一个。设$A$为$m \times n$，假设$A \sim B$且$A \sim C$，其中$B$和$C$处于简化阶梯形。于是$B \sim C$，我们通过对列数$n$作归纳来证明$B = C$。证明依照Yuster（1984）[@yuster1984]。思路如下：先去掉最后一列，对其余部分用归纳假设，再利用$B\mathbf{x} = \mathbf{0}$的解证明最后一列相同。

行变换不会把零列变成非零列，而且它的逆变换也是行变换，所以行变换保持一列为零或非零。对于$n = 1$，简化阶梯形矩阵只能是零列或列$(1, 0, \dots, 0)$。一个是零列，另一个不是，所以$B \sim C$迫使$B = C$。

设$n \ge 2$，并设$B'$和$C'$分别是$B$和$C$去掉最后一列后得到的矩阵。行变换对每一列分别起作用，所以把$B$变成$C$的那些行变换，也会把$B'$变成$C'$，因此$B' \sim C'$。去掉简化阶梯形矩阵的最后一列后，得到的仍是简化阶梯形矩阵。由归纳假设，$B' = C'$。所以$B$和$C$只在最后一列上可能不同。

假设它们确实不同，比如在第$i$行。由@thm:row-operations-preserve应用于$[B \mid \mathbf{0}] \sim [C \mid \mathbf{0}]$，齐次线性方程组$B\mathbf{x} = \mathbf{0}$和$C\mathbf{x} = \mathbf{0}$有相同的解。如果$\mathbf{x}$是它们的公共解，那么把$B\mathbf{x} - C\mathbf{x} = \mathbf{0}$中第$i$行写出来就是$(b_{in} - c_{in})x_n = 0$，因为第$i$行在$B$和$C$中的前$n - 1$个元素相同。所以每个解都满足$x_n = 0$。

现在假设$B$的第$n$列没有主元。设$B$的主元位于第$1, \dots, r$行、第$p_1, \dots, p_r$列。令$x_n = 1$，对$i = 1, \dots, r$令$x_{p_i} = -b_{in}$，$\mathbf{x}$的其余元素都取0。这时$B\mathbf{x}$的第$i \le r$行成为$x_{p_i} + b_{in}x_n = 0$。这是因为主元1是第$p_i$列中唯一的非零元素，而$\mathbf{x}$在主元列之外的元素都是零。第$r$行以下的各行都是零。这个$\mathbf{x}$满足$B\mathbf{x} = \mathbf{0}$，且$x_n = 1$，但我们已经排除了这种情形。所以$B$的第$n$列有主元；同理，$C$的第$n$列也有主元。

设$s$为$B' = C'$中非零行的个数。在$B$中，第$n$列的主元是某行的首个非零元素，该行在$B'$的对应列中为零；它正好在$B'$的主元下方，所以位于第$s + 1$行。作为简化阶梯形的主元，它是1，且第$n$列的其余元素都是零。对$C$也一样。所以$B$和$C$的最后一列都是第$s + 1$行为1、其余位置为0的列，从而$B = C$，这与我们的假设矛盾。
:::

与$A$行等价的简化阶梯形矩阵称为$A$的简化阶梯形，记作$\operatorname{rref}(A)$。$A$的主元及其主元列，就是$\operatorname{rref}(A)$的主元及其主元列。$A$的任一阶梯形，其主元位置相同，因为将其变为$\operatorname{rref}(A)$的自下而上的过程只做缩放和消元，不移动任何首个非零元素。

## 主元变量与自由变量

回到@eq:free-example-rref。它的两个非零行就是方程

$$ x_1 + 3x_2 + 2x_4 = 1, \qquad x_3 + 3x_4 = 2. $$

每个主元未知数$x_1$或$x_3$都只出现在一个方程中，因为它所在的列只有一个1。其他未知数$x_2$和$x_4$没有被任何方程确定。任取它们的数值，方程就给出$x_1 = 1 - 3x_2 - 2x_4$和$x_3 = 2 - 3x_4$。每个解都是这样得到的。例如，取$x_2 = 0$、$x_4 = 0$，得$(1, 0, 2, 0)$；取$x_2 = 1$、$x_4 = 1$，得$(-4, 1, -1, 1)$。你可以在@eq:free-example中验证这两个解。

::: definition def:free-variable (主元变量与自由变量)
设$A\mathbf{x} = \mathbf{b}$是一个有$n$个未知数的线性方程组。如果$A$的第$j$列是主元列，那么未知数$x_j$叫做**主元变量**；如果不是主元列，那么它叫做**自由变量**。
:::

在@eq:free-example中，主元变量是$x_1$和$x_3$，自由变量是$x_2$和$x_4$。主元来自$A$，不是来自$[A \mid \mathbf{b}]$；@sec:general-solution说明了$[A \mid \mathbf{b}]$最后一列中有一个主元意味着什么。

齐次方程组$A\mathbf{x} = \mathbf{0}$有相同的主元变量和自由变量。它的简化形式是最后一列全为零的@eq:free-example-rref，所以它的解为$x_1 = -3x_2 - 2x_4$和$x_3 = -3x_4$。其中两个解值得特别介绍。令一个自由变量为1，另一个为0：

$$ x_2 = 1,\ x_4 = 0: \quad \mathbf{s}_1 = \begin{bmatrix} -3 \\ 1 \\ 0 \\ 0 \end{bmatrix}, \qquad x_2 = 0,\ x_4 = 1: \quad \mathbf{s}_2 = \begin{bmatrix} -2 \\ 0 \\ -3 \\ 1 \end{bmatrix}. $$

对于每个自由变量$x_f$，**特解**$\mathbf{s}_f$是方程组$A\mathbf{x} = \mathbf{0}$中令$x_f = 1$且其他自由变量全为0的解。它的主元位置上的元素，是矩阵$\operatorname{rref}(A)$第$f$列中对应元素改变符号后的结果，如@fig:special-solutions所示。在$\operatorname{rref}(A)$的第$i$行，方程是$x_{p} + (\text{entry in column } f) \cdot 1 = 0$，其中$p$是该行的主元列。$A\mathbf{x} = \mathbf{0}$的每个解都是$x_2\mathbf{s}_1 + x_4\mathbf{s}_2$；验证各元素：$-3x_2 - 2x_4$，然后$x_2$，然后$-3x_4$，然后$x_4$。

::: figure fig:special-solutions {fig=a1-special-solutions width=0.65}
从$R = \operatorname{rref}(A)$读出矩阵@eq:free-example的特解。每个自由列对应一个特解。它在自己位置上是1，在另一个自由变量的位置上是0，在主元位置上是自由列对应元素改变符号后的结果。
:::

::: algorithm alg:special-solutions (特殊解)
1. 计算$R = \operatorname{rref}(A)$及其主元列$p_1, \dots, p_r$
2. 对每个不是主元列的列$f$
3. | 在$\mathbb{R}^n$中令$\mathbf{s} = \mathbf{0}$，并令$s_f = 1$
4. | 对$i = 1, \dots, r$，令$s_{p_i} = -r_{if}$
5. | 输出 $\mathbf{s}$
:::

小金函数`SpecialSolutions`从`RREF`取得$R$及其主元列，做同样的事。它的测试把例题中的每个特解分别与$A$相乘，并检查乘积为$\mathbf{0}$。

```go file=examples/A1/rref/nullspace.go region=special
isPivot := make([]bool, n)
for _, p := range pivots {
    isPivot[p] = true
}
var out [][]float64
for f := 0; f < n; f++ {
    if isPivot[f] {
        continue
    }
    s := make([]float64, n)
    s[f] = 1
    for i, p := range pivots {
        s[p] = -r[i][f] // row i reads x_p + r[i][f] x_f = 0
    }
    out = append(out, s)
}
return out
```

## 秩

由@thm:rref-unique可知，主元的个数只取决于$A$，与得到$\operatorname{rref}(A)$的途径无关。这个数是本学科中最常用的数。

::: definition def:rank (秩)
矩阵$A$的**秩**是它的简化阶梯形中主元的个数。
:::

记作$\operatorname{rank} A$。@eq:free-example的矩阵秩为2，这个连续例子的矩阵秩为3，零矩阵的秩为0。一个$m \times n$矩阵每行至多有一个主元，每列也至多有一个主元，所以它的秩至多为$m$，也至多为$n$。秩就是主元变量的个数，$n$减去秩就是自由变量的个数。下一个定理说明，自由变量通过它们的特解，描述了齐次方程组的全部解。

::: theorem thm:rank-nullity (秩与特殊解)
设$A$是一个秩为$r$的$m \times n$矩阵。那么$A\mathbf{x} = \mathbf{0}$有$n - r$个特解，并且$A\mathbf{x} = \mathbf{0}$的每个解都唯一地表示成这些特解的线性组合。
:::

::: proof
设$R = \operatorname{rref}(A)$。它有$r$个主元列，所以有$n - r$个自由列，每个自由列$f$给出一个特解$\mathbf{s}_f$。由@thm:row-operations-preserve可知，$A\mathbf{x} = \mathbf{0}$和$R\mathbf{x} = \mathbf{0}$的解相同，所以我们研究$R$。

设$\mathbf{x}$是一个解，令$\mathbf{y} = \mathbf{x} - \sum_f x_f \mathbf{s}_f$，其中是对自由列$f$求和。由@prop:mulvec-linear可知，$R\mathbf{y} = R\mathbf{x} - \sum_f x_f R\mathbf{s}_f = \mathbf{0}$。对于自由列$g$，当$f = g$时，$\mathbf{s}_f$中第$g$个元素为1，否则为0，所以$\mathbf{y}$中第$g$个元素为$x_g - x_g = 0$。因此$\mathbf{y}$在每个自由位置上都是0。对于$i \le r$，$R\mathbf{y} = \mathbf{0}$的第$i$行是$y_{p_i} + \sum_f r_{if}\,y_f = 0$，其中$p_i$是第$i$行的主元列；自由位置上的元素为0，所以$y_{p_i} = 0$。因此$\mathbf{y} = \mathbf{0}$，即$\mathbf{x} = \sum_f x_f \mathbf{s}_f$。

为了证明唯一性，假设对某些数$c_f$有$\mathbf{x} = \sum_f c_f \mathbf{s}_f$。对于自由列$g$，右端第$g$个元素为$c_g$。所以$c_g = x_g$，这些数就被确定了。
:::

这个证明还说明了更多：组合的系数正是$\mathbf{x}$本身的自由位置上的元素。在例题中，取$x_2 = 5$和$x_4 = -1$时，$A\mathbf{x} = \mathbf{0}$的解是$5\mathbf{s}_1 - \mathbf{s}_2 = (-15 + 2, 5, 3, -1) = (-13, 5, 3, -1)$，不需要再消元。用第5章的语言说，这些特解构成$A\mathbf{x} = \mathbf{0}$的解空间的一组基，该定理说明这个空间的维数为$n - r$。这种叙述形式$\operatorname{rank} A + \dim \{\mathbf{x} : A\mathbf{x} = \mathbf{0}\} = n$就是第6章的秩-零度定理。

::: lean thm:rank-nullity
:::

::: pitfall pit:echelon-not-unique
一个矩阵的阶梯形不唯一，所以两个人把同一个矩阵化成阶梯形，可能都做对了，却得到不同的矩阵。可以比较简化阶梯形，也可以比较主元列，这两种做法结果一致。
:::

::: pitfall pit:rank-of-what
方程组的系数矩阵$A$的秩与增广矩阵$[A \mid \mathbf{b}]$的秩可以不同。自由变量的个数等于$n$减去$A$的秩。如果改用$[A \mid \mathbf{b}]$来数主元个数，只要最后一列有主元，数出来的结果就是错的。
:::

::: check chk:row-reduction
1. $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$是否处于简化行阶梯形式？它的主元列是哪些？
2. 把$\begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 7 \end{bmatrix}$化为简化阶梯形，并写出它的秩。
3. 写出$x_1 + 2x_2 - x_3 = 0$的特解。这是一个含三个未知数、只有一个方程的方程组。
4. 设$3 \times 5$矩阵的秩为3。$A\mathbf{x} = \mathbf{0}$有多少个特解？
:::
