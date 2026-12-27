---
title: 复特征值
---

旋转$Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$把平面中的每个向量都转过$90^\circ$，因此没有实向量能保持方向。它的特征多项式是$p_Q(\lambda) = \lambda^2 + 1$，没有实根。但$\lambda^2 + 1$有两个[复]{.idx}根$i$和$-i$。试取$\lambda = i$，用复向量代入：
$$ Q\begin{bmatrix} 1 \\ -i \end{bmatrix} = \begin{bmatrix} i \\ 1 \end{bmatrix} = i\begin{bmatrix} 1 \\ -i \end{bmatrix} . $$
所以$(1, -i)$是$Q$在复数对空间$\mathbb{C}^2$中对应于特征值$i$的特征向量。本节说明复特征值总是存在，而且它们描述旋转。

## 复向量与复矩阵

第2章至第7章的方法只对元素使用算术中的四种运算。这些方法用复数代替实数也同样适用。空间$\mathbb{C}^n$是由$n$个复数组成的列表的集合，其中数乘使用复数；复矩阵按照与之前相同的规则乘以这类向量。消元、秩、零空间、逆矩阵和行列式，以及关于它们的定理，都同样适用。用第4章的话说，$\mathbb{C}$是一个域，前几章的线性代数在每个域上都成立。

所以@def:eigenvector和@def:eigenvalue对复$n \times n$矩阵$A$成立，其特征向量在$\mathbb{C}^n$中，特征值在$\mathbb{C}$中。@thm:eigenvalue-root也以相同的证明成立。实矩阵是其元素恰好为实数的复矩阵。它的复特征值都是$p_A$的复根，其中的实根即前几节中的特征值。

[代数基本定理]{.idx}（@thm:fta-fundamental）指出，每个次数为$n \ge 1$、系数为复数的多项式都是$n$个一次因式的乘积（@cor:fta-linear-factors）。对于首项系数为1的$p_A$，
$$ p_A(\lambda) = (\lambda - \lambda_1)(\lambda - \lambda_2) \cdots (\lambda - \lambda_n) $$ {#eq:eig-factor-complex}
其中$\lambda_1, \dots, \lambda_n$是复数，并按代数重数列出。因此，每个$n \times n$矩阵恰好有$n$个复特征值，并计入重数。下一个定理推广了@ex:eig-three-by-three中的检验。

::: theorem thm:trace-det-eigenvalues (由特征值求迹与行列式)
设$A$为一个$n \times n$矩阵，其复特征值为$\lambda_1, \dots, \lambda_n$，并按代数重数列出。则
$$ \lambda_1 + \lambda_2 + \dots + \lambda_n = \operatorname{tr} A \qquad\text{and}\qquad \lambda_1\lambda_2 \cdots \lambda_n = \det A . $$ {#eq:eig-trace-det}
:::

::: proof
展开乘积@eq:eig-factor-complex。含$\lambda^{n-1}$的项来自在$n - 1$个括号中选$\lambda$、在剩下的一个括号中选$-\lambda_j$；因此它的系数是$-(\lambda_1 + \dots + \lambda_n)$。常数项来自每个括号中都选$-\lambda_j$，所以它是$(-1)^n\lambda_1 \cdots \lambda_n$。这些是韦达公式（@thm:fta-vieta）。由@prop:eig-charpoly-coefficients（其证明对复矩阵也成立）可知，同样的系数是$-\operatorname{tr} A$和$(-1)^n\det A$。比较两者。
:::

::: lean thm:trace-det-eigenvalues
:::

对于旋转$Q$，特征值$i$和$-i$相加得$0 = \operatorname{tr} Q$，相乘得$1 = \det Q$。

## 共轭对

复向量$\mathbf{v}$的[共轭]{.idx}是由其各个分量的共轭组成的向量$\bar{\mathbf{v}}$。对于实矩阵$A$，规则$\overline{zw} = \bar{z}\bar{w}$和$\overline{z + w} = \bar{z} + \bar{w}$给出$\overline{A\mathbf{v}} = A\bar{\mathbf{v}}$。

::: proposition prop:eig-conjugate (共轭对)
设$A$是实$n \times n$矩阵。若$A\mathbf{v} = \lambda\mathbf{v}$，其中$\mathbf{v} \neq \mathbf{0}$，则$A\bar{\mathbf{v}} = \bar{\lambda}\bar{\mathbf{v}}$。所以$A$的非实特征值成对出现：$\lambda, \bar{\lambda}$，并伴有共轭的特征向量。
:::

::: proof
取$A\mathbf{v} = \lambda\mathbf{v}$两边的共轭。左边得到$\overline{A\mathbf{v}} = A\bar{\mathbf{v}}$，因为$A$是实数。右边得到$\bar{\lambda}\bar{\mathbf{v}}$。且$\bar{\mathbf{v}} \neq \mathbf{0}$。
:::

由@thm:fta-conjugate-roots可知，这些特征值也具有相同的代数重数。实$3 \times 3$矩阵要么有三个实特征值，要么有一个实特征值和一对共轭复特征值。这两种情况下，它至少有一个实特征值，因此有一个实特征向量。实空间映射总有一条不变的轴，而空间的旋转就绕这样的轴进行。

## 旋转与缩放

实$2 \times 2$矩阵的复特征值有几何意义。先看以下矩阵
$$ C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} = r\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} , $$ {#eq:eig-rotation-scaling}
其中$r = \sqrt{a^2 + b^2}$和$(a, b) = (r\cos\theta, r\sin\theta)$。矩阵$C$把每个向量旋转角度$\theta$，并把它的长度乘以$r$。它是一个[旋转-缩放矩阵]{.idx}。它的迹为$2a$，行列式为$a^2 + b^2$，因此$p_C(\lambda) = \lambda^2 - 2a\lambda + a^2 + b^2$，根为$\lambda = a \pm bi$。每个特征值的[模]{.idx}为$r$，就是缩放因子；它的[幅角]{.idx}为$\pm\theta$，就是旋转角度。如果把向量$(x, y)$与复数$x + iy$对应起来，那么$C$就是乘以$a + bi$。

下面的命题表明：每个有非实特征值的实$2 \times 2$矩阵，在适当的基下都是旋转-缩放矩阵。

::: proposition prop:eig-real-form (实形式)
设$A$是实$2 \times 2$矩阵，特征值为$\lambda = a - bi$，其中$a, b$是实数，且$b \neq 0$。设$\mathbf{v} = \mathbf{x} + i\mathbf{y}$是$\lambda$的特征向量，其中$\mathbf{x}, \mathbf{y}$属于$\mathbb{R}^2$。那么实矩阵$P = [\mathbf{x} \; \mathbf{y}]$可逆，并且
$$ A = PCP^{-1} , \qquad C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} . $$
:::

::: proof
将 $A\mathbf{v} = \lambda\mathbf{v}$展开为实部和虚部：
$$ A\mathbf{x} + iA\mathbf{y} = (a - bi)(\mathbf{x} + i\mathbf{y}) = (a\mathbf{x} + b\mathbf{y}) + i(-b\mathbf{x} + a\mathbf{y}) . $$
由于$A\mathbf{x}$和$A\mathbf{y}$是实向量，所以$A\mathbf{x} = a\mathbf{x} + b\mathbf{y}$和$A\mathbf{y} = -b\mathbf{x} + a\mathbf{y}$。矩阵$PC$的列是$a\mathbf{x} + b\mathbf{y}$和$-b\mathbf{x} + a\mathbf{y}$，所以$AP = PC$。

还需证明$\mathbf{x}$和$\mathbf{y}$线性无关。假设它们线性相关。则两者都是某个实向量$\mathbf{u} \neq \mathbf{0}$的倍数，设$\mathbf{x} = s\mathbf{u}$和$\mathbf{y} = t\mathbf{u}$，且$\mathbf{v} = (s + it)\mathbf{u}$，其中$s + it \neq 0$。把$A\mathbf{v} = \lambda\mathbf{v}$除以$s + it$，得$A\mathbf{u} = \lambda\mathbf{u}$。左边是实数，右边的虚部是$-b\mathbf{u} \neq \mathbf{0}$。这就矛盾了，因此$P$可逆，且$A = PCP^{-1}$。
:::

::: example ex:eig-real-form (一个螺旋)
设$A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$。它的迹为 2，行列式为$-3 + 8 = 5$，所以$p_A(\lambda) = \lambda^2 - 2\lambda + 5$且$\lambda = 1 \pm 2i$。取$\lambda = 1 - 2i$，得
$$ A - \lambda I = \begin{bmatrix} 2 + 2i & -2 \\ 4 & -2 + 2i \end{bmatrix} . $$
第一行给出$(2 + 2i)v_1 = 2v_2$，所以$\mathbf{v} = (1, 1 + i)$。第二行也一致：$4 + (-2 + 2i)(1 + i) = 4 - 4 = 0$。所以$\mathbf{x} = (1, 1)$和$\mathbf{y} = (0, 1)$；取$a = 1$，得$b = 2$，
$$ \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ -1 & 1 \end{bmatrix} . $$
检查$AP = PC$：两边都等于$\begin{bmatrix} 1 & -2 \\ 3 & -1 \end{bmatrix}$。在基$\mathbf{x}, \mathbf{y}$下，矩阵$A$旋转$\theta = \arctan 2 \approx 63.4^\circ$，并拉伸$r = |1 + 2i| = \sqrt{5}$。在通常的基下，这个旋转的圆变成椭圆，点$A^k\mathbf{x}_0$沿螺旋线运动。@fig:rotation-scaling使用矩阵$0.42A$，其中$r = 0.42\sqrt{5} \approx 0.94 < 1$，因此螺旋向内卷。
:::

::: figure fig:rotation-scaling {fig=a1-rotation-scaling}
点$\mathbf{x}_k = (0.42A)^k\mathbf{x}_0$（$A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$，$\mathbf{x}_0 = (1, 0)$，$k = 0, \dots, 30$）。(a) 在通常的坐标下，这些点依次落在不断缩小的椭圆上。(b) 在基$\mathbf{x} = (1, 1)$的坐标下，即$\mathbf{y} = (0, 1)$，同样的点每步旋转$63.4^\circ$，落在不断缩小的圆上，缩放因子为$0.94$。
:::

::: pitfall pit:eig-complex-not-none
“没有实特征值”并不意味着“没有特征值”。每一个方阵都有复特征值。一个没有实特征值的实矩阵没有实特征向量，其作用会使每个方向都包含旋转成分。
:::

::: pitfall pit:eig-real-form-order
在@prop:eig-real-form中，符号很重要。如果取$a + bi$的特征向量而不是$a - bi$的，同样的构造会得到$C$，其中$b$换成$-b$，即旋转$-\theta$。两个答案对各自的基都正确，但你不能把一个的特征值和另一个的特征向量混用。
:::

::: check chk:eig-complex
1. 求$\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$的复特征值，及其模和幅角。
2. 实$3 \times 3$矩阵的特征值为$2$和$1 + i$。求它的第三个特征值、迹和行列式。
3. 解释为什么当$\det A < 0$时，实$2 \times 2$矩阵有两个实特征值。
:::
