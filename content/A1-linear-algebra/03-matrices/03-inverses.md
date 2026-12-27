---
title: 逆矩阵
---

旋转$90^\circ$把平面转四分之一圈。旋转$-90^\circ$把它转回来，所以这两个矩阵的乘积是$I$。能用这种方式还原的矩阵称为可逆矩阵，能还原它的矩阵称为它的逆矩阵。

::: definition def:inverse-matrix (逆矩阵)
设$A$是$n \times n$矩阵。一个$n \times n$矩阵$B$是$A$的**逆矩阵**，当
$$ AB = I \quad \text{and} \quad BA = I . $$
如果$A$有逆矩阵，$A$是可逆的，我们将其逆表示为$A^{-1}$。一个没有逆矩阵的方阵称为奇异矩阵。
:::

一个矩阵至多有一个逆矩阵。如果$B$和$C$都是$A$的逆矩阵，那么
$$ B = BI = B(AC) = (BA)C = IC = C , $$
由@prop:product-rules可知。所以记作$A^{-1}$是恰当的。@fig:inverse-undo展示了一个矩阵和它的逆矩阵依次作用的效果。

::: figure fig:inverse-undo {fig=a1-inverse-undo width=1.0}
网格上的矩阵及其逆矩阵。(a) 映射之前的网格和一座房子。(b) 作用$A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$之后。(c) 再作用$A^{-1} = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$之后，每个点都回到原位。
:::

## 2 × 2 矩阵

对$2 \times 2$矩阵，有专门的公式。设
$$ A = \begin{bmatrix} a & b \\ c & d \end{bmatrix} \quad \text{and} \quad C = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}. $$
相乘：$AC = CA = (ad - bc) I$。所以如果$ad - bc \neq 0$，其逆是$C$除以$ad - bc$：
$$ A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}. $$ {#eq:inverse-two}
数$ad - bc$是$A$的行列式，这是第七章的内容。如果$ad - bc = 0$，那么$AC = 0$，$A$就没有逆矩阵。逆矩阵$B$会给出$C = (BA)C = B(AC) = 0$，所以$a = b = c = d = 0$，而零矩阵没有逆矩阵。

::: example ex:inverse-two (2 × 2 矩阵的逆)
对$A = \begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix}$，$ad - bc = 6 - 5 = 1$，所以$A^{-1} = \begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$。验证一个乘积：$AA^{-1}$的第一行是$(2 \cdot 3 + 1 \cdot (-5), \; 2 \cdot (-1) + 1 \cdot 2) = (1, 0)$。
:::

矩阵$\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$有$ad - bc = 4 - 4 = 0$。它的第二列是第一列的两倍，因此它将每一个向量映射到$(1, 2)$的倍数上。它把平面压扁成一条直线，没有任何矩阵能将一条直线恢复为平面。@fig:singular-collapse展示了这种坍缩。

::: figure fig:singular-collapse {fig=a1-singular-collapse width=0.95}
奇异矩阵。(a) 网格和三个标记点。(b) 矩阵$\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$把整个平面映到经过$(1, 2)$的直线上。三个标记点在同一条直线$x + 2y = 2$上，并且都映到同一个点$(2, 4)$。
:::

## 逆矩阵与方程组

如果$A$可逆，方程组$A\mathbf{x} = \mathbf{b}$对每个$\mathbf{b}$都恰有一个解，即$\mathbf{x} = A^{-1}\mathbf{b}$。它是解，因为$A(A^{-1}\mathbf{b}) = I\mathbf{b} = \mathbf{b}$。它是唯一的，因为$A\mathbf{x} = \mathbf{b}$给出$\mathbf{x} = A^{-1}A\mathbf{x} = A^{-1}\mathbf{b}$。特别地，$A\mathbf{x} = \mathbf{0}$只有解$\mathbf{x} = \mathbf{0}$。

下一个定理说，对方阵来说，定义的一半就够了。这并不是关于乘积的纯形式结论。它用到了@cor:more-unknowns的计数，并且对非方阵不成立：$1 \times 2$矩阵$A = \begin{bmatrix} 1 & 0 \end{bmatrix}$和$2 \times 1$矩阵$B = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$有$AB = I_1$，但$BA \neq I_2$。

::: theorem thm:one-sided-inverse (单侧逆矩阵就是逆矩阵)
设$A$和$B$是$n \times n$矩阵，且$AB = I$。则$BA = I$，所以$A$和$B$可逆，且$B = A^{-1}$。
:::

::: proof
首先，$B\mathbf{x} = \mathbf{0}$只有解$\mathbf{x} = \mathbf{0}$，因为$B\mathbf{x} = \mathbf{0}$给出$\mathbf{x} = I\mathbf{x} = AB\mathbf{x} = \mathbf{0}$。所以齐次方程组$B\mathbf{x} = \mathbf{0}$没有自由变量，且$B$的$n$列中每一列都有主元。有$n$个主元的方阵，其简化行阶梯形是$I$，依据是@def:reduced-echelon-form。所以对每个$\mathbf{b}$，方程组$B\mathbf{x} = \mathbf{b}$化为$I\mathbf{x} = \mathbf{c}$，并且有解，依据是@cor:consistency。设$\mathbf{c}_j$是$B\mathbf{x} = \mathbf{e}_j$的解，令$C$是以$\mathbf{c}_1, \dots, \mathbf{c}_n$为各列的矩阵。则$BC = I$。现在
$$ A = AI = A(BC) = (AB)C = IC = C , $$
所以 $BA = BC = I$。
:::

::: lean thm:one-sided-inverse
:::

::: proposition prop:inverse-product (乘积的逆矩阵)
如果$A$和$B$是可逆的$n \times n$矩阵，那么$AB$可逆，并且
$$ (AB)^{-1} = B^{-1} A^{-1} . $$
:::

::: proof
由@prop:product-rules，$(AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = AIA^{-1} = AA^{-1} = I$。由@thm:one-sided-inverse，这一个乘积就够了。
:::

顺序反过来，就像袜子和鞋：先穿袜子，再穿鞋；脱的时候先脱鞋。要撤销先$B$后$A$，就要先撤销$A$，再撤销$B$。

## 用高斯-约旦消元法求逆矩阵

@thm:one-sided-inverse的证明也是一种方法。求$A^{-1}$，就是解$n$个方程组$A\mathbf{x} = \mathbf{e}_j$。它们的系数矩阵都是$A$，所以一起化简：写出$n \times 2n$矩阵$[\,A \mid I\,]$，做行化简。如果左半部分变成$I$，右半部分就是$A^{-1}$。如果左半部分的主元少于$n$个，$A$就是奇异的。

::: algorithm alg:inverse (用高斯-约旦消元法求逆矩阵)
1. 构造$n \times 2n$矩阵$[\,A \mid I\,]$
2. 用@alg:gauss-jordan对它做行化简
3. 如果左半部分是$I$
4. | 返回右半部分，即 $A^{-1}$
5. 否则报告$A$是奇异的
:::

::: example ex:gauss-jordan-inverse (一个 3 × 3 矩阵的逆)
设$A = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$。第1行减去第2行，然后第2行减去第3行：
$$ \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 1 & 2 & 1 & 0 & 1 & 0 \\ 0 & 1 & 2 & 0 & 0 & 1 \end{array}\right] \to \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & -1 & 1 & 0 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right]. $$
现在消去主元上方的元素：第3行从第2行中减去，然后第2行从第1行中减去：
$$ \to \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 0 & -2 & 2 & -1 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right] \to \left[\begin{array}{rrr|rrr} 1 & 0 & 0 & 3 & -2 & 1 \\ 0 & 1 & 0 & -2 & 2 & -1 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right]. $$
所以$A^{-1} = \begin{bmatrix} 3 & -2 & 1 \\ -2 & 2 & -1 \\ 1 & -1 & 1 \end{bmatrix}$。验证：$A$的第1行乘$A^{-1}$的第1列得$3 - 2 + 0 = 1$，$A$的第2行乘第1列得$3 - 4 + 1 = 0$。
:::

Go 的代码使用了函数`RREF`对矩阵$[\,A \mid I\,]$进行@sec:row-reduction操作。

```go file=examples/A1/rref/inverse.go region=gaussjordan
n := len(a)
aug := make(Matrix, n) // the n by 2n matrix [a | I]
for i := range a {
    aug[i] = make([]float64, 2*n)
    copy(aug[i], a[i])
    aug[i][n+i] = 1
}
r, pivots := RREF(aug, tol)
if len(pivots) < n || pivots[n-1] != n-1 {
    return nil, ErrSingular // a pivot is missing on the left
}
inv := make(Matrix, n)
for i := range r {
    inv[i] = r[i][n:] // the left half is I, the right half is the inverse
}
return inv, nil
```

代价是对$n$行$2n$列进行行化简，约需$2n^3$次运算，是单次消元的三倍。求解一个方程组$A\mathbf{x} = \mathbf{b}$时，不要先计算$A^{-1}$再计算$A^{-1}\mathbf{b}$：直接对$[\,A \mid \mathbf{b}\,]$消元代价更低，丢失的有效数字也更少。@sec:lu说明了如何用一次消元求解多个方程组。

::: pitfall pit:inverse-sum
和的逆矩阵不等于各矩阵逆的和。例如，$I$和$-I$可逆，但$I + (-I) = 0$不可逆。即使$A + B$可逆，$(A + B)^{-1}$一般也不等于$A^{-1} + B^{-1}$：当$A = B = I$时，左边是$\tfrac12 I$，右边是$2I$。
:::

::: pitfall pit:inverse-order
$(AB)^{-1}$等于$B^{-1}A^{-1}$，而不是$A^{-1}B^{-1}$。只有当$A^{-1}$和$B^{-1}$可交换时，两者才相等。
:::

::: check chk:inverses
1. 求$\begin{bmatrix} 4 & 7 \\ 1 & 2 \end{bmatrix}$的逆矩阵，并验证所求的结果。@eq:inverse-two
2. 对于哪些数$t$，$\begin{bmatrix} 1 & t \\ t & 4 \end{bmatrix}$是奇异的？
3. 若$A^2 = I$，则$A^{-1}$是多少？给出一个不同于$\pm I$的矩阵，使它的平方等于$A^2 = I$。
:::
