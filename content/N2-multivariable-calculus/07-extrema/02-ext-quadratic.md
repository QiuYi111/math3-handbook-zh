---
title: 二次型
---

在临界点$\mathbf{a}$附近，二阶泰勒公式（@thm:taylor-second-order-rn）给出
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} + o(\lVert \mathbf{h} \rVert^2) , $$ {#eq:ext-taylor-critical}
因为一次项$\nabla f(\mathbf{a}) \cdot \mathbf{h}$为零。所以当$\mathbf{h}$较小时，$f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a})$的符号首先取决于二次型$\mathbf{h}^{\mathsf T} H \mathbf{h}$的符号。

## 四种类型

对称的$n \times n$矩阵$A$给出二次型$Q(\mathbf{h}) = \mathbf{h}^{\mathsf T} A \mathbf{h}$（@def:quadratic-form）。如果对每个$\mathbf{h} \ne \mathbf{0}$都有$Q(\mathbf{h}) > 0$，A1称$A$为正定（@def:positive-definite）；如果对每个$\mathbf{h}$都有$Q(\mathbf{h}) \ge 0$，称它为正半定（@def:positive-semidefinite）。如果$-A$是正定或半定的，则该矩阵是负定的或负半定的。如果$Q$既取正值又取负值，则该矩阵是不定的。

A1给出了几种检验方法（@thm:positive-definite-tests）。对称矩阵是正定的，当且仅当它的所有特征值都是正的，也当且仅当它的所有顺序主子式$\det A_1, \dots, \det A_n$都是正的。这里$A_k$是$A$的左上角$k \times k$块。由谱定理（@thm:spectral-real），$A$有一组由特征向量$\mathbf{q}_1, \dots, \mathbf{q}_n$构成的正交归一基，对应的特征值都是实数$\lambda_1, \dots, \lambda_n$。如果$\mathbf{h} = c_1 \mathbf{q}_1 + \dots + c_n \mathbf{q}_n$，那么
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} = \lambda_1 c_1^2 + \dots + \lambda_n c_n^2 . $$ {#eq:ext-form-eigen}
所以，特征值的符号决定了$A$的类型。所有$\lambda_i > 0$时它是正定的，所有$\lambda_i < 0$时它是负定的，有些$\lambda_i > 0$、有些$\lambda_j < 0$时它是不定的。当$\lambda_i$同号且有些$\lambda_i = 0$时，它是半定的但不是定的。对负定矩阵，顺序主子式的符号交替出现，从$\det A_1 < 0$开始（@pit:sym-minors-negative）。

## 一个一致界

在一元情形下，$f''(a) > 0$是一个正数。在$\mathbb{R}^n$中，我们需要一个同时对各个方向都成立的界，紧致性保证了这样的界存在。

::: lemma lem:ext-definite-bound (正定型有下界)
设$A$为对称正定$n \times n$矩阵，则存在一个$m > 0$，使得
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2 \qquad \text{for all } \mathbf{h} \in \mathbb{R}^n . $$
最大的这样的$m$是$A$的最小特征值。
:::

::: proof
单位球面$S = \{\mathbf{u} : \lVert \mathbf{u} \rVert = 1\}$是闭且有界的，因此由@thm:heine-borel可知它是紧致的。函数$Q(\mathbf{u}) = \mathbf{u}^{\mathsf T} A \mathbf{u}$是坐标变量的多项式，所以它是连续的。由@thm:extreme-value-rn知，它在$S$上取到最小值$m = Q(\mathbf{u}_0)$。由于$\mathbf{u}_0 \ne \mathbf{0}$，故有$m > 0$。对于$\mathbf{h} \ne \mathbf{0}$，将$\mathbf{h} = \lVert \mathbf{h} \rVert \mathbf{u}$表示为$\mathbf{u} \in S$。于是有$Q(\mathbf{h}) = \lVert \mathbf{h} \rVert^2 Q(\mathbf{u}) \ge m \lVert \mathbf{h} \rVert^2$，且当$\mathbf{h} = \mathbf{0}$时，两边均为0。

最后一个结论用@eq:ext-form-eigen。由于$\lVert \mathbf{h} \rVert^2 = c_1^2 + \dots + c_n^2$，该二次型至少是$\lambda_{\min} \lVert \mathbf{h} \rVert^2$，并且在$\lambda_{\min}$的特征向量处取到等号。所以不存在更大的$m$。
:::

::: lean lem:ext-definite-bound
:::

## 二阶矩阵

在二元情形下，对称矩阵的类型由它的行列式和一个元素决定。写成
$$ A = \begin{bmatrix} a & b \\ b & c \end{bmatrix}, \qquad Q(h, k) = ah^2 + 2bhk + ck^2, \qquad D = \det A = ac - b^2 . $$

::: proposition prop:ext-two-by-two-forms (一个2×2对称矩阵的类型)
1. 若$D > 0$和$a > 0$，则$A$是正定的。
2. 若$D > 0$和$a < 0$，则$A$为负定。
3. 若$D < 0$，则$A$是不定的。
4. 若$D = 0$，则$A$是半定的且不为定的。
:::

::: proof
对于$a \ne 0$，我们配方：
$$ a \, Q(h, k) = a^2 h^2 + 2abhk + ack^2 = (ah + bk)^2 + D k^2 . $$ {#eq:ext-complete-square}
设$D > 0$。则$ac > b^2 \ge 0$，所以$a \ne 0$。对$(h, k) \ne (0, 0)$，式@eq:ext-complete-square的右边是正的：若$k \ne 0$，则$Dk^2 > 0$；若$k = 0$，则$h \ne 0$，且$(ah)^2 > 0$。因此，$Q(h, k)$的符号与$a$相同。这就证明了第1部分和第2部分。

设$D < 0$。若$a \ne 0$，则$a Q(1, 0) = a^2 > 0$，且$a Q(-b, a) = 0 + D a^2 < 0$，所以$Q$既取正值又取负值。若$a = 0$，则由$D = -b^2 < 0$得$b \ne 0$；当$h$取遍$\mathbb{R}$时，$Q(h, 1) = 2bh + c$既取正值又取负值。

设 $D = 0$。若 $a \ne 0$，则 $aQ(h, k) = (ah + bk)^2 \ge 0$，所以 $Q$ 的符号与 $a$ 相同或为 0，且 $Q(-b, a) = 0$。若 $a = 0$，则 $b = 0$，所以 $Q = ck^2$，它有唯一确定的符号，且在 $(1, 0)$ 处为 0。
:::

::: lean prop:ext-two-by-two-forms
:::

特征值给出相同结果。由@thm:trace-det-eigenvalues可知，$A$的两个特征值的乘积为$D$，和为$a + c$，即迹。若$D > 0$，则二者同号，其符号与迹相同，也与$a$相同。若$D < 0$，则二者异号。

::: example ex:ext-three-forms (三种二次型及其等值线)
二次型$x^2 + xy + y^2$的矩阵满足$a = c = 1$和$b = \tfrac12$，因此得$D = \tfrac34 > 0$和$a > 0$。它是正定的，其等值线是椭圆。二次型$x^2 + 3xy + y^2$满足$b = \tfrac32$和$D = 1 - \tfrac94 = -\tfrac54 < 0$。它是不定的，其等值线是双曲线。二次型$(x + y)^2 = x^2 + 2xy + y^2$满足$D = 1 - 1 = 0$。它是半正定的，在直线$x + y = 0$上为 0，其等值线是成对的平行直线。@fig:ext-contour-classification展示了这三个图形。
:::

::: figure fig:ext-contour-classification {fig=n2-contour-classification width=0.95}
三个二次型的等值线。(a) 正定型$x^2 + xy + y^2$：以原点为中心的椭圆。(b) 不定型$x^2 + 3xy + y^2$：双曲线，其零等值线由两条过原点的直线组成。(c) 半定型$(x + y)^2$：平行直线，其零等值线在直线$x + y = 0$上。
:::

::: example ex:ext-three-by-three (一个负定的 3×3 矩阵)
设
$$ A = \begin{bmatrix} -2 & 1 & 0 \\ 1 & -2 & 1 \\ 0 & 1 & -2 \end{bmatrix} . $$
它的顺序主子式为$\det A_1 = -2$、$\det A_2 = 4 - 1 = 3$ 和$\det A = -2(4 - 1) - 1(-2 - 0) = -4$。符号依次为$-, +, -$，因此$-A$的顺序主子式为$2, 3, 4$，是正定的。所以$A$是负定的。该二次型为
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} = -2h_1^2 - 2h_2^2 - 2h_3^2 + 2h_1h_2 + 2h_2h_3 = -h_1^2 - (h_1 - h_2)^2 - (h_2 - h_3)^2 - h_3^2 , $$
且除$\mathbf{h} = \mathbf{0}$外，最后一个表达式总为负数。
:::

::: check chk:ext-quadratic
判断每个矩阵的类型。

1. $\begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix}$
2. $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$
3. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$
:::
