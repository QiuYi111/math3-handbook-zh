---
title: 克拉默法则与逆矩阵
---

对于$2 \times 2$矩阵，第三章用公式@eq:inverse-two求出了它的逆矩阵：交换对角线上的两个元素，把另外两个元素变号，再除以$ad - bc$。这个矩阵中的元素$d$、$-b$、$-c$、$a$都是余子式。任意阶的矩阵都是如此。

::: definition def:adjugate (伴随矩阵)
一个$n \times n$矩阵$A$的**伴随矩阵**是指一个$n \times n$矩阵$\operatorname{adj} A$，它的$(i, j)$元是余子式$C_{ji}$。伴随矩阵就是余子式矩阵的转置。
:::

注意下标的顺序：若位置$(j, i)$处的元素是矩阵$A$中的元素，它的余子式就放在位置$(i, j)$。对于$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$，四个余子式分别是$C_{11} = d$、$C_{12} = -c$、$C_{21} = -b$和$C_{22} = a$，所以
$$ \operatorname{adj} A = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix} . $$

::: proposition prop:adjugate (伴随矩阵与逆矩阵)
对于每一个$n \times n$矩阵$A$，
$$ A \operatorname{adj} A = (\operatorname{adj} A) A = (\det A)\, I . $$
所以若$\det A \neq 0$，则
$$ A^{-1} = \frac{1}{\det A} \operatorname{adj} A . $$ {#eq:inverse-adjugate}
:::

::: proof
$A \operatorname{adj} A$的$(i, k)$元是$a_{i1}C_{k1} + a_{i2}C_{k2} + \dots + a_{in}C_{kn}$。当$k = i$时，由@prop:cofactor-expansion可知，这就是$\det A$按第$i$行展开的结果。当$k \neq i$时，令$A'$为矩阵$A$，它把第$k$行换成第$i$行。余子式$C_{k1}, \dots, C_{kn}$与第$k$行无关，所以对于$A$和$A'$它们相同，而上述和就是$\det A'$按第$k$行展开的结果。但$A'$有两行相同，所以这个和等于 0。这就证明了$A \operatorname{adj} A = (\det A) I$。对列和@eq:cofactor-column作同样的论证，可得$(\operatorname{adj} A) A = (\det A) I$。若$\det A \neq 0$，则除以$\det A$。
:::

这个证明顺带说明了一个有用的事实：$A$的某一行乘以另一行的余子式，结果为 0。这叫做[用异行余子式展开]{.idx}。

::: example ex:inverse-adjugate (用代数余子式求逆矩阵)
设 $A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 1 & 0 & 1 \end{bmatrix}$。它的九个余子式为
$$ C_{11} = 1, \; C_{12} = 3, \; C_{13} = -1, \; C_{21} = -2, \; C_{22} = 1, \; C_{23} = 2, \; C_{31} = 6, \; C_{32} = -3, \; C_{33} = 1 . $$
沿第一行展开得 $\det A = 1 \cdot 1 + 2 \cdot 3 + 0 = 7$。将 $C_{ji}$ 放入位置 $(i, j)$：
$$ A^{-1} = \frac17 \begin{bmatrix} 1 & -2 & 6 \\ 3 & 1 & -3 \\ -1 & 2 & 1 \end{bmatrix} . $$
检查$AA^{-1}$的一个元素：用$A$的第 2 行乘以第 2 列，得$\tfrac17(0 \cdot (-2) + 1 \cdot 1 + 3 \cdot 2) = 1$。
:::

## 克拉默法则

逆矩阵的公式给出了方阵线性方程组解的公式。

::: corollary cor:cramer (克拉默法则)
设$A$是$n \times n$矩阵，且$\det A \neq 0$，又设$\mathbf{b}$属于$\mathbb{R}^n$。方程组$A\mathbf{x} = \mathbf{b}$恰有一个解，并且
$$ x_i = \frac{\det B_i}{\det A} \quad \text{for } i = 1, \dots, n , $$ {#eq:cramer}
其中$B_i$是把矩阵$A$的第$i$列换成$\mathbf{b}$后得到的矩阵。
:::

::: proof
由@thm:det-invertible，$A$可逆，所以唯一解是$\mathbf{x} = A^{-1}\mathbf{b} = \frac{1}{\det A} (\operatorname{adj} A) \mathbf{b}$。$(\operatorname{adj} A)\mathbf{b}$的$i$元是$C_{1i}b_1 + C_{2i}b_2 + \dots + C_{ni}b_n$。这就是$\det B_i$按它的第$i$列展开的结果。事实上，$B_i$的第$b_1, \dots, b_n$列是那列元素，其余各列与$A$相同，所以它沿第$i$列的余子式与$A$相同。
:::

::: lean cor:cramer
:::

::: example ex:cramer-two (两个未知数的克拉默法则)
求解$2x + y = 3$和$5x + 3y = 7$。这里$\det A = 2 \cdot 3 - 1 \cdot 5 = 1$，且
$$ x = \begin{vmatrix} 3 & 1 \\ 7 & 3 \end{vmatrix} = 2, \qquad y = \begin{vmatrix} 2 & 3 \\ 5 & 7 \end{vmatrix} = -1 . $$
检查：$2 \cdot 2 - 1 = 3$和$5 \cdot 2 - 3 = 7$。
:::

克拉默法则说明了解如何依赖于数据：每个$x_i$都是一个分数，分子和分母都是$A$与$\mathbf{b}$各元素的多项式。若所有元素都是整数且$\det A = \pm 1$，则解的各分量都是整数；由@eq:inverse-adjugate可知，$A^{-1}$的各元素也都是整数。

## 为何程序不采用它

作为一种方法，克拉默法则需要计算$n + 1$个行列式。用消元法计算每个行列式约需$\tfrac23 n^3$次运算，所以这个法则总共约需$\tfrac23 n^4$次运算；而用一次消元求解整个方程组只需约$\tfrac23 n^3$次运算。若用余子式展开计算行列式，代价就高得多了。Go 函数很短。

::: algorithm alg:cramer (克拉默法则)
1. 用@alg:det-elimination计算$d = \det A$；若$d = 0$，则停止：该法则不适用
2. 对于$i = 1, 2, \dots, n$
3. | 令$B_i$为把$A$的第$i$列换成$\mathbf{b}$得到的矩阵
4. | 令$x_i = \det B_i / d$
5. 返回 $\mathbf{x}$
:::

```go file=examples/A1/det/cramer.go region=cramer
n := len(a)
d := Det(a)
if d == 0 {
    return nil, ErrSingular
}
x := make([]float64, n)
for i := 0; i < n; i++ {
    bi := clone(a)
    for r := 0; r < n; r++ {
        bi[r][i] = b[r] // column i of a becomes b
    }
    x[i] = Det(bi) / d
}
return x, nil
```

@fig:cramer-cost给出了三种方法在随机矩阵上的运行时间。余子式展开在$n = 11$时需要 20 秒，在$n = 15$时约需一周。用消元法计算行列式的克拉默法则，其增长速度比消元法高出一个$n$的幂次，在$n = 256$时约慢 260 倍。还有第二个理由不推荐这个法则。考虑舍入误差时，它算出的解对应的残差$A\mathbf{x} - \mathbf{b}$可能比部分主元消元法算出的解大得多，即使$n = 2$时也是如此[@higham2002，第 1 章]。

::: figure fig:cramer-cost {fig=a1-cramer-cost width=0.9}
在单核上用 Go 求解随机$n \times n$矩阵的方程组$A\mathbf{x} = \mathbf{b}$所需的时间（对数坐标）。余子式展开只计算$\det A$，按$n!$增长，在$n = 11$时需要 20 秒。用消元法计算行列式的克拉默法则按$n^4$增长，消元法加回代按$n^3$增长；虚线表示这些斜率。
:::

克拉默法则和伴随矩阵的价值在于证明和小规模情形。它们表明：在$\det A \neq 0$成立处，$A^{-1}$和解都连续地依赖于各元素；并且能对含字母的$2 \times 2$和$3 \times 3$方程组给出精确解。

::: pitfall pit:cramer-singular
克拉默法则需要$\det A \neq 0$。若$\det A = 0$，则方程组无解或有无穷多解，@eq:cramer中会出现除以零。即使所有$\det B_i$也都为 0，该法则也无法判断是哪种情形；消元法可以。
:::

::: check chk:cramer
1. 对$A = \begin{bmatrix} 4 & 3 \\ 1 & 1 \end{bmatrix}$，求$\operatorname{adj} A$和$A^{-1}$。
2. 用克莱姆法则求解$x + 2y = 4$、$3x - y = 5$。
3. 一个$3 \times 3$矩阵有$\det A = 2$。使用$A \operatorname{adj} A = (\det A) I$和乘积法则求$\det(\operatorname{adj} A)$。
:::
