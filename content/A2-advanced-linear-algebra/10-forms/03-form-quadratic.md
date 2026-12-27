---
title: 域上的二次型
---

## 二次型与极化

在A1中，二次型是一个定义在$x^{\mathsf T}Ax$上的函数$\mathbb{R}^n$。在一般域上，我们不通过矩阵来定义它，而是通过它的两个性质来定义。

::: definition def:form-quadratic-field (域上的二次型)
设$F$是一个**域上的二次型**，定义在$F$上的向量空间$V$上。它是指一个映射$Q : V \to F$，使得对每个$F$中的$a$和$V$中的$v$，都有$Q(av) = a^2Q(v)$，并且满足
$$ B_Q(u, v) = Q(u + v) - Q(u) - Q(v) $$
是双线性型。若对某个可逆矩阵$P$有$Q'(x) = Q(Px)$，则$F^n$上的两个二次型$Q$和$Q'$称为等价二次型。
:::

::: lean def:form-quadratic-field
:::

形式$B_Q$是对称的。在坐标下，二次型是一个次数为2的齐次多项式，$Q(x) = \sum_{i \le j} c_{ij}x_ix_j$（@exr:form-quadratic-polynomial）。每一个对称双线性型$B$给出一个二次型$Q(v) = B(v, v)$，然后$B_Q = 2B$。当我们能除以2时，这个关系是双向的。

::: theorem thm:form-polarization (极化)
设$F$中$1 + 1 \neq 0$。映射$B \mapsto Q$（其中$Q(v) = B(v, v)$）与映射$Q \mapsto B$（定义见下文）
$$ B(u, v) = \tfrac12\left(Q(u + v) - Q(u) - Q(v)\right) $$ {#eq:form-polarization}
它们是对称双线性型与$V$上二次型之间的互逆双射。
:::

::: proof
若$Q(v) = B(v, v)$与$B$对称，则$Q(u + v) - Q(u) - Q(v) = B(u, v) + B(v, u) = 2B(u, v)$，因此@eq:form-polarization给出$B$。反之，设$Q$为一个二次型且$B = \frac12B_Q$。则$B$是双线性的且对称，且$B(v, v) = \frac12(Q(2v) - 2Q(v)) = \frac12(4Q(v) - 2Q(v)) = Q(v)$。
:::

::: lean thm:form-polarization
:::

在矩阵中，多项式$\sum_{i \le j} c_{ij}x_ix_j$对应一个对称矩阵，其对角元为$c_{ii}$，非对角元为$c_{ij}/2$。所以$x_1^2 + 6x_1x_2 + 5x_2^2$对应的矩阵是$\begin{pmatrix} 1 & 3 \\ 3 & 5 \end{pmatrix}$。两个二次型等价，当且仅当它们的矩阵合同；@thm:form-orthogonal-basis表明，每个二次型都等价于一个对角型$d_1x_1^2 + \dots + d_nx_n^2$。实数情形就是拉格朗日的方法：逐个变量配方。

在特征 2 下，极化失效。在$\mathbb{F}_2$上，二次型$Q(x) = x_1x_2$不能写成$B(x, x)$，其中$B$为任意对称矩阵，因为当$1 + 1 = 0$时$B(x, x) = a_{11}x_1^2 + a_{22}x_2^2$。所以在特征 2 下，二次型携带的信息比它的双线性型$B_Q$更多，其理论与一般情形不同。从现在起，我们假设$1 + 1 \neq 0$。

## 答案取决于所在的域

两个对角型何时等价？用非零的$c$乘$x_k$，就是把$d_k$乘以$c^2$。所以起作用的只是$d_k$在模非零平方下的类，答案取决于$F$中哪些数是平方。

- 在$\mathbb{C}$中，每一个数都是平方数，其秩是唯一的不变量，正如@sec:form-orthogonal-bases所示。
- 在$\mathbb{R}$上，平方数是至少为0的数，每个$d_k$都可以表示为$1$、$-1$或$0$。@sec:form-inertia统计符号。
- 在$\mathbb{Q}$中有许多类。例如，$x^2 + y^2$和$x^2 + 3y^2$不等价，因为行列式1和3相差一个不是分数平方的因子。但$2x^2 + 2y^2$与$x^2 + y^2$等价，因为$2x^2 + 2y^2 = (x + y)^2 + (x - y)^2$。
- 在$\mathbb{F}_p$上，当$p$为奇数时，非零数中有一半是平方。每个数都是两个平方之和（@exr:form-two-squares），非退化型等价于$x_1^2 + \dots + x_{n-1}^2 + dx_n^2$，其中$d$是 1 或一个固定的非平方数[@serre1973]。所以每个秩有两个类。

@fig:form-finite-conic展示了一个有限域上的二次型。

::: figure fig:form-finite-conic {fig=a2-form-finite-conic width=0.95}
$x^2 + y^2 = 1$在平面$\mathbb{F}_p^2$上的点，$p = 11$（左）与$p = 13$（右）时，画成$p \times p$网格中的彩色点。每个“圆”有 12 个点：$p$除以 4 余 3 时是$p + 1$个，余 1 时是$p - 1$个。后一种情形下$-1 = 5^2$是平方，两条各向同性直线$y = 5x$和$y = -5x$（灰色）与曲线不相交。它们是曲线失去的两个方向。
:::

::: check chk:form-quadratic
写出矩阵$Q(x) = 3x_1^2 - 4x_1x_2 + x_2x_3$关于$\mathbb{Q}$的对称矩阵，并利用@eq:form-polarization求出$B(e_1, e_2)$。
:::
