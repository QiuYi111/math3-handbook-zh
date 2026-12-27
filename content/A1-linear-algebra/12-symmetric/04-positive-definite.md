---
title: 正定矩阵
---

碗状的@fig:quadratic-surfaces从其最低点$\mathbf{0}$向各个方向上升。除了$\mathbf{0}$之外，其能量在每一点都为正。当一个问题要求寻找最小值时，就会出现这样的矩阵。

::: definition def:positive-definite (正定矩阵)
对称矩阵 $A$是 **正定** 的，当且仅当 $\mathbf{x}^{\mathsf T}A\mathbf{x} > 0$对每一个向量 $\mathbf{x} \neq \mathbf{0}$成立。
:::

::: definition def:positive-semidefinite (半正定矩阵)
对称矩阵 $A$是**半正定**的，当且仅当$\mathbf{x}^{\mathsf T}A\mathbf{x} \ge 0$对每一个向量$\mathbf{x}$成立。
:::

负定、半负定的说法相同，只是不等号反向，即$-A$是正定或半正定的。能量能取两种符号的对称矩阵叫做[不定矩阵]{.idx}。例如，$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$是正定的：除非$x = y = 0$，$2x^2 + 2xy + 2y^2 = x^2 + y^2 + (x + y)^2$为正。矩阵$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$是半正定但不是正定，因为$(x + y)^2$在$(1, -1)$处为 0。矩阵$\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$是不定的：它的能量在$(1, 1)$处为 6，在$(1, -1)$处为$-2$。元素为正并不能保证矩阵正定。

## 五次测验

按定义，要检查无穷多个向量$\mathbf{x}$。下一条定理把这件事化为有限次检验。设$A$是$n$阶矩阵，用$A_k$表示它左上角的$k \times k$子矩阵，也就是由前$k$行和前面同样多的列交出的方阵。行列式$\det A_1, \dots, \det A_n$称为$A$的顺序主子式。

::: theorem thm:positive-definite-tests (正定矩阵的检验方法)
对实对称$n \times n$矩阵$A$，下面各条等价。

1. 能量：$\mathbf{x}^{\mathsf T}A\mathbf{x} > 0$对每个$\mathbf{x} \neq \mathbf{0}$成立。
2. 特征值：$A$的所有特征值均为正数。
3. 因子分解：$A = R^{\mathsf T}R$，其中$R$是某个矩阵，可以是长方形的，其列线性无关。
4. 余子式：$\det A_k > 0$ 对于 $k = 1, \dots, n$。
5. 主元：消去过程中不进行行交换可得到$n$个主元，且它们均为正数。
:::

::: proof
我们证明$1 \Rightarrow 2 \Rightarrow 3 \Rightarrow 1$，然后证明$1 \Rightarrow 4 \Rightarrow 5 \Rightarrow 1$。

$1 \Rightarrow 2$。设$A\mathbf{q} = \lambda\mathbf{q}$，其中$\mathbf{q}$是实单位向量（@thm:symmetric-real-eigenvalues）。那么$0 < \mathbf{q}^{\mathsf T}A\mathbf{q} = \lambda\, \mathbf{q}^{\mathsf T}\mathbf{q} = \lambda$。

$2 \Rightarrow 3$。设$A = Q\Lambda Q^{\mathsf T}$，并设$\sqrt\Lambda$为对角矩阵，其对角元素是$\sqrt{\lambda_k}$（这些元素存在，因为$\lambda_k > 0$）。令$R = \sqrt\Lambda\, Q^{\mathsf T}$。那么$R^{\mathsf T}R = Q\sqrt\Lambda\sqrt\Lambda Q^{\mathsf T} = A$。矩阵$R$是两个可逆矩阵的乘积，所以它的列线性无关。

$3 \Rightarrow 1$。由@eq:transpose-dot得$\mathbf{x}^{\mathsf T}R^{\mathsf T}R\mathbf{x} = (R\mathbf{x}) \cdot (R\mathbf{x}) = \|R\mathbf{x}\|^2$。若$\mathbf{x} \neq \mathbf{0}$，则向量$R\mathbf{x}$可表示为矩阵$R$的线性无关列的线性组合，且系数不全为零，所以$R\mathbf{x} \neq \mathbf{0}$，且$\|R\mathbf{x}\|^2 > 0$。

$1 \Rightarrow 4$。设$\mathbf{z} \in \mathbb{R}^k$非零，并设$\mathbf{x} \in \mathbb{R}^n$是$\mathbf{z}$后面接$n - k$个零。则$\mathbf{z}^{\mathsf T}A_k\mathbf{z} = \mathbf{x}^{\mathsf T}A\mathbf{x} > 0$。所以$A_k$满足检验1，因而也满足检验2：其特征值都为正。由其特征分解$A_k = Q\Lambda Q^{\mathsf T}$和乘积法则，可得$\det A_k = \det\Lambda$，即$A_k$的特征值之积，它为正。

$4 \Rightarrow 5$。假设不交换行的消元过程已经得到主元$d_1, \dots, d_{k-1}$，且都不为零。到目前为止，只把第$1, \dots, k - 1$行的倍数加到了它们下面的行。因此，当前矩阵的前$k$行与前面同样多的列交出的方阵，正好是对$A_k$做相同消元的结果。这个$k \times k$子矩阵是上三角矩阵，对角元为$d_1, \dots, d_k$。把一行的倍数加到另一行不会改变行列式（@thm:det-elimination）。所以$\det A_k = d_1d_2\cdots d_k$，并且
$$ d_k = \frac{\det A_k}{\det A_{k-1}} , $$ {#eq:pivot-minors}
其中$\det A_0 = 1$。如果所有$\det A_k > 0$都成立，则每个$d_k$都为正，并且对$k$作归纳可得，消元从不需要交换行。

$5 \Rightarrow 1$。不交换行的消元法给出$A = LU$，其中$L$是对角元全为1的下三角矩阵，$U$是对角元为主元$d_k$的上三角矩阵（@thm:lu）。设$D$为主元组成的对角矩阵，并设$U = DM$，其中$M$是对角元全为1的上三角矩阵。则$A = LDM$；又因$A = A^{\mathsf T}$，也有$A = M^{\mathsf T}DL^{\mathsf T}$。由$LDM = M^{\mathsf T}DL^{\mathsf T}$得$(M^{\mathsf T})^{-1}LD = DL^{\mathsf T}M^{-1}$。左边是下三角矩阵，右边是上三角矩阵，所以两者都是对角矩阵。左边的对角元为$D$，所以$(M^{\mathsf T})^{-1}LD = D$，再由$D$可逆得$L = M^{\mathsf T}$。所以
$$ A = LDL^{\mathsf T} , \qquad \mathbf{x}^{\mathsf T}A\mathbf{x} = (L^{\mathsf T}\mathbf{x})^{\mathsf T}D(L^{\mathsf T}\mathbf{x}) = \sum_{k=1}^n d_k\, (L^{\mathsf T}\mathbf{x})_k^2 . $$ {#eq:ldlt}
对于$\mathbf{x} \neq \mathbf{0}$，向量$L^{\mathsf T}\mathbf{x}$不是零向量，因为$L^{\mathsf T}$可逆；且每个$d_k > 0$都成立。所以和为正。
:::

::: lean thm:positive-definite-tests
:::

分解式@eq:ldlt值得记住。对于不需要交换行的对称矩阵，消元时的乘子已经给出了上三角因子：$U = DL^{\mathsf T}$。公式@eq:ldlt也把能量写成平方和，系数是主元；手算时用[配方法]{.idx}做的正是这件事。例如，$2x^2 + 2xy + 2y^2 = 2(x + \tfrac12 y)^2 + \tfrac32 y^2$的主元是2和$\tfrac32$，乘子是$\tfrac12$。

::: example ex:sym-second-difference (二阶差分矩阵)
@eq:det-second-difference的矩阵$K = \begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix}$通过了全部五个测试。

1. 能量：$\mathbf{x}^{\mathsf T}K\mathbf{x} = 2x_1^2 + 2x_2^2 + 2x_3^2 - 2x_1x_2 - 2x_2x_3 = x_1^2 + (x_2 - x_1)^2 + (x_3 - x_2)^2 + x_3^2$。它只在$x_1 = 0$、$x_2 = x_1$、$x_3 = x_2$时等于0，即$\mathbf{x} = \mathbf{0}$时。
2. 特征值：$2 - \sqrt2$、$2$和$2 + \sqrt2$，对应的特征向量分别为$(1, \sqrt2, 1)$、$(1, 0, -1)$和$(1, -\sqrt2, 1)$。
3. 因子：检验1中的平方和是$\|R\mathbf{x}\|^2$，对应$4 \times 3$差分矩阵$R$，其行分别为$(1, 0, 0)$、$(-1, 1, 0)$、$(0, -1, 1)$和$(0, 0, -1)$。它的各列线性无关，且$R^{\mathsf T}R = K$。
4. 余子式：$\det K_1 = 2$，$\det K_2 = 3$，$\det K_3 = 4$。
5. 主元：$2$，$\tfrac32$，$\tfrac43$，即@eq:pivot-minors中的商$\tfrac21$，$\tfrac32$，$\tfrac43$。
:::

你应该用哪种检验？对于$2 \times 2$矩阵$\begin{bmatrix} a & b \\ b & c \end{bmatrix}$，用主子式最快：$a > 0$且$ac - b^2 > 0$。对于大矩阵，检验5采用@sec:cholesky的Cholesky分解形式，这是程序使用的方法，代价约为$n^3/3$次运算。检验3适合用来证明：形如$R^{\mathsf T}R$的矩阵，如@ex:gram中的矩阵$A^{\mathsf T}A$，是半正定的；当$R$的各列线性无关时，它是正定的（@exr:sym-ata）。检验1是定义，也可以用来证明正定矩阵的和是正定的（@exr:sym-sum-pd）。

对于半正定矩阵，检验1、2、3用相同的证明仍然成立，只需把“$> 0$”换成“$\ge 0$”，并在检验3中取任意$R$。检验4则不适用：矩阵$\begin{bmatrix} 0 & 0 \\ 0 & -1 \end{bmatrix}$的顺序主子式为0和0（即都为0），而它的能量$-y^2$为负。@exr:sym-sylvester-semidefinite给出了正确的检验。

::: pitfall pit:sym-minors-negative
对于负定矩阵，顺序主子式并非全为负数，而是正负交替：$\det A_k$的符号与$(-1)^k$相同，因为对正定矩阵$B = -A$有$\det(-B_k) = (-1)^k\det B_k$。例如，大小为2的$-I$的两个顺序主子式为$-1$和$1$。
:::

## 碗形

正定矩阵给出一个具有唯一解的最小化问题。设$A$为正定矩阵，且
$$ f(\mathbf{x}) = \tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x} . $$
于是$A$可逆（其特征值不为零）。设$\mathbf{x}^* = A^{-1}\mathbf{b}$，利用$A^{\mathsf T} = A$简单计算可得
$$ f(\mathbf{x}) - f(\mathbf{x}^*) = \tfrac12(\mathbf{x} - \mathbf{x}^*)^{\mathsf T}A(\mathbf{x} - \mathbf{x}^*) . $$
除非$\mathbf{x} = \mathbf{x}^*$，否则右边为正。所以，$A\mathbf{x} = \mathbf{b}$的解是碗的最低点，而$f$的等值线是@cor:principal-axes的椭圆平移后，中心位于$\mathbf{x}^*$。对于多元函数，在一阶导数为零的点处，二阶导数组成的矩阵起着$A$的作用。当它是正定矩阵时，该点是局部极小点。这就是多元微积分中的二阶导数检验。

程序逐步寻找碗的最低点时，碗的形状很重要。[最陡下降法]{.idx}从$\mathbf{x}$出发，沿$f$下降最快的方向，即$\mathbf{b} - A\mathbf{x}$的方向前进，直到$f$不再下降为止。每一步都停在直线与一条等值线相切处，所以下一步与这一步成直角。@fig:energy-bowl给出了结果。当$\lambda_{\max}/\lambda_{\min}$接近1时，等值线接近圆，几步就能到达底部。当该比值很大时，碗是一条长谷，各步在谷中来回曲折。第13章给这个比值起了个名字：条件数。

::: figure fig:energy-bowl {fig=a1-energy-bowl width=0.95}
从$(10, 1)$出发，在$f(\mathbf{x}) = \tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x}$上做最陡下降，并画出经过前几步的等值线。(a) $A = \operatorname{diag}(1, 2)$：4步后，$f$降到其初始值的$10^{-6}$以下。(b) $A = \operatorname{diag}(1, 10)$：各步在长谷中来回曲折，需要35步。
:::

::: check chk:sym-tests
1. 对于哪些数 $b$，$\begin{bmatrix} 4 & b \\ b & 9 \end{bmatrix}$是正定的？
2. 求$\begin{bmatrix} 1 & 2 & 0 \\ 2 & 5 & 3 \\ 0 & 3 & 10 \end{bmatrix}$的主元，并判断它是否为正定矩阵。将其能量表示为平方和的形式。
3. $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$是正定、半正定还是不定的？给出一个能量为0的向量。
:::
