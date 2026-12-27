---
title: 三条规则
---

现在，我们把平行六面体的$n$条边写成$n \times n$矩阵$A$的各行$\mathbf{r}_1, \dots, \mathbf{r}_n$，并寻找一个数$D(A)$，它具有@sec:volume中的性质。那一节的第二个性质，也就是伸缩，只是一条更强规则的一半。保持除第$i$行之外的所有行不变，那么$D$是第$i$行的线性函数：它对该行的和与数乘保持运算，就像乘积$A\mathbf{x}$对$\mathbf{x}$的和与数乘保持运算一样（@prop:mulvec-linear）。

考虑这种情况：取两个平行四边形，它们有公共边$\mathbf{u}$，对应的第二条边分别为$\mathbf{v}$和$\mathbf{w}$。以$\mathbf{v} + \mathbf{w}$为边、相对于$\mathbf{u}$所在直线的高，等于以$\mathbf{v}$为边和以$\mathbf{w}$为边时的高之和。所以$\mathbf{u}$与$\mathbf{v} + \mathbf{w}$张成的面积，等于另外两个面积之和，如@fig:linearity-in-a-row所示。对有向面积，这无需附加条件就成立：$D(\mathbf{u}, \mathbf{v} + \mathbf{w}) = D(\mathbf{u}, \mathbf{v}) + D(\mathbf{u}, \mathbf{w})$。用坐标表示，这就是规则$a(d + d') - b(c + c') = (ad - bc) + (ad' - bc')$。

::: figure fig:linearity-in-a-row {fig=a1-linearity-in-a-row width=0.95}
面积对其中一条边是线性的。（a）由$\mathbf{u} = (3, 0)$、$\mathbf{v} = (0.5, 1)$为边的平行四边形和由$\mathbf{u}$、$\mathbf{w} = (1, 1.5)$为边的平行四边形，面积分别为 3 和 4.5。（b）由$\mathbf{u}$和$\mathbf{v} + \mathbf{w} = (1.5, 2.5)$为边的平行四边形，在$\mathbf{u}$所在直线上方的高为$1 + 1.5$，面积为$3 + 4.5 = 7.5$。
:::

::: definition def:determinant (行列式)
一个用于$n \times n$阶矩阵的行列式函数是一个规则$D$，它为每一个$n \times n$矩阵$A$给出一个数$D(A)$，并满足以下三个性质：

1. $D$对每一行是线性的：如果其他行保持不变，则每个位置上都满足$D(\dots, \mathbf{r} + \mathbf{s}, \dots) = D(\dots, \mathbf{r}, \dots) + D(\dots, \mathbf{s}, \dots)$和$D(\dots, c\mathbf{r}, \dots) = c\, D(\dots, \mathbf{r}, \dots)$；
2. 如果$A$有两行相等，则$D(A) = 0$；
3. $D(I) = 1$.

由@thm:det-unique可知，对每个$n$都恰好有一个行列式函数。该函数在$A$处的值是$A$的**行列式**，记为$\det A$或$|A|$。
:::

用竖线记号时，行写在两条竖线之间：$\begin{vmatrix} a & b \\ c & d \end{vmatrix} = \det \begin{bmatrix} a & b \\ c & d \end{bmatrix}$。对于$n = 1$，唯一的行列式函数是$D([a]) = a$，因为由规则1和规则3可得$D([a]) = a\,D([1]) = a$。

三条规则足以进行计算。下面看$2 \times 2$的情况。把两行写成$(a, b) = a\mathbf{e}_1 + b\mathbf{e}_2$和$(c, d) = c\mathbf{e}_1 + d\mathbf{e}_2$，先对第1行、再对第2行使用规则1：
$$ D\!\begin{bmatrix} a & b \\ c & d \end{bmatrix} = ac\, D(\mathbf{e}_1, \mathbf{e}_1) + ad\, D(\mathbf{e}_1, \mathbf{e}_2) + bc\, D(\mathbf{e}_2, \mathbf{e}_1) + bd\, D(\mathbf{e}_2, \mathbf{e}_2) . $$
规则2使首项和末项为0，规则3得出$D(\mathbf{e}_1, \mathbf{e}_2) = 1$。下一个命题给出$D(\mathbf{e}_2, \mathbf{e}_1) = -1$。所以
$$ \det \begin{bmatrix} a & b \\ c & d \end{bmatrix} = ad - bc , $$ {#eq:det-two}
@sec:volume中的有符号面积，以及决定@eq:inverse-two中矩阵是否有逆的数值。

## 三个推论

这三条规则给出了第2章中每种行变换的效果。

::: proposition prop:axiom-consequences (行变换与行列式函数)
设$D$为一个行列式函数，设$A$为一个$n \times n$矩阵。

1. 如果$A$有一行全为0，则$D(A) = 0$。
2. 如果交换$A$的两行得到$B$，那么$D(B) = -D(A)$。
3. 如果$B$由$A$将第$c$$j$行加到第$i$行得到，且$i \neq j$，则$D(B) = D(A)$。
:::

::: proof
1. 零行是$0$乘以自身，所以由规则1得$D(A) = 0 \cdot D(A) = 0$。

3. 对第$i$行使用规则1，得$D(\dots, \mathbf{r}_i + c\mathbf{r}_j, \dots, \mathbf{r}_j, \dots) = D(\dots, \mathbf{r}_i, \dots, \mathbf{r}_j, \dots) + c\, D(\dots, \mathbf{r}_j, \dots, \mathbf{r}_j, \dots)$。最后的矩阵有两处是第$j$行，所以由规则2，它的值为0。

2. 只写出第$i$行和第$j$行，因为其他行保持不变。两处都是$\mathbf{r}_i + \mathbf{r}_j$的矩阵有两行相等。先由规则2，再在两处各用一次规则1，
$$ 0 = D(\mathbf{r}_i + \mathbf{r}_j, \mathbf{r}_i + \mathbf{r}_j) = D(\mathbf{r}_i, \mathbf{r}_i) + D(\mathbf{r}_i, \mathbf{r}_j) + D(\mathbf{r}_j, \mathbf{r}_i) + D(\mathbf{r}_j, \mathbf{r}_j) . $$
由规则2，首项和末项为0。所以$D(\mathbf{r}_j, \mathbf{r}_i) = -D(\mathbf{r}_i, \mathbf{r}_j)$。
:::

第2章的第三个行变换$R_i \to cR_i$（其中$c \neq 0$）将$D$乘以$c$；这就是规则1。所以每种行变换都使$D$的值乘以一个与$D$无关的数：乘以$-1$，乘以$c$，或乘以$1$。第3部分就是@fig:shear-preserves-area中的剪切，现在适用于每一种尺寸。

## 恰好一个行列式

::: theorem thm:det-unique (恰好一个行列式)
对每个$n \ge 1$，$n \times n$矩阵都恰好有一个行列式函数。
:::

::: proof
首先，至多有一个。设$D$和$D'$是两个行列式函数，$A$是一个$n \times n$矩阵。高斯-约旦消元法（@alg:gauss-jordan）通过行变换把$A$化为简化阶梯形$R$。由@prop:axiom-consequences和规则1，每一步都使$D$和$D'$乘以同一个非零数。所以$D(R) = m\,D(A)$和$D'(R) = m\,D'(A)$，其中$m \neq 0$。如果$R = I$，那么由规则3得$D(R) = D'(R) = 1$。如果$R \neq I$，那么$R$的主元少于$n$个，所以它的最后一行全为0，由@prop:axiom-consequences的第1部分得$D(R) = D'(R) = 0$。两种情况下都有$D(R) = D'(R)$，所以$D(A) = D'(A)$。

其次，存在一个。@thm:det-formula在@sec:permutations中写出一个函数，并检验它的三条规则。
:::

::: lean thm:det-unique
:::

唯一性的证明也是一种方法。它根据把$A$化为阶梯形的行变换来计算$\det A$，而@sec:by-elimination使它更快。存在性需要更多工作，因为这种方法不能说明对$A$的不同化简会得到同一个数。一个不依赖任何选择的公式解决了这个问题。

::: remark rem:exchange-rule (规则2的另一种形式)
许多书把@prop:axiom-consequences的第2部分当作规则2：交换两行会改变符号。对于实数和复数，这两种形式说的是同一件事。如果$A$有两行相等，交换这两行后$A$不变，但$D(A)$的符号改变，所以$D(A) = -D(A)$，从而$D(A) = 0$。最后一步是除以2。在只含两个元素0和1的@sec:general-solution域中，$1 + 1 = 0$，交换行的形式对相等的行没有说明，所以用规则2才是对的。@exr:lights-out在该域中计算。
:::

::: pitfall pit:det-sum
行列式对每一行是线性的，而不是对整个矩阵是线性的。一般地，$\det(A + B) \neq \det A + \det B$。当$A = B = I_2$时，左边是$\det(2I_2) = 4$，右边是2。
:::

::: pitfall pit:det-scalar
将整个矩阵乘以$c$，就是把它的$n$行各乘以$c$。所以$\det(cA) = c^n \det A$，而不是$c \det A$。把空间中立方体的所有棱长都加倍，体积乘以$2^3 = 8$。
:::

::: check chk:three-rules
1. 只用三条规则求$\det \begin{bmatrix} 0 & 3 \\ 2 & 0 \end{bmatrix}$。
2. 一个$3 \times 3$矩阵$A$满足$\det A = 5$。求$\det(2A)$、$\det(-A)$，以及交换$A$的第1行和第3行后所得矩阵的行列式。
3. $A$的第3行等于第1行加第2行。证明$\det A = 0$。
:::
