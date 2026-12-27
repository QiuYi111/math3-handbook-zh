---
title: 练习
---

::: exercise exr:form-matrix-change {level=1}
设$B(x, y) = x_1y_1 + 3x_1y_2 + x_2y_1 + 2x_2y_2$是$\mathbb{R}^2$上的双线性型。求$B$在标准基下的矩阵$A$，以及在基$w_1 = (1, 1)$、$w_2 = (1, -1)$下的矩阵。$B$是否非退化？将$B$写成对称型与交错型之和。
:::

::: exercise exr:form-diagonalize {level=1}
用对称消元法，求出$\mathbb{Q}^3$上每个二次型的一个正交基和对角矩阵。给出每个二次型作为实二次型的符号。

1. $Q(x) = x_1^2 + 2x_1x_2 + 2x_2^2 + 4x_2x_3 + 5x_3^2$
2. $Q(x) = x_1x_2 + x_2x_3 + x_1x_3$
:::

::: exercise exr:form-classify {level=1}
命名每条曲线或曲面。

1. $\mathbb{R}^2$中$x^2 - 4xy + 4y^2 = 1$的曲线
2. $\mathbb{R}^2$中$x^2 + 4xy + y^2 = 1$的曲线
3. $x^2 + 2xy + y^2 + z^2 = 1$在$\mathbb{R}^3$
4. $xy + yz + zx = 1$在$\mathbb{R}^3$
:::

::: exercise exr:form-mixed-hessian {level=1}
判断$f(x, y) = x^2 + 3xy + y^2$和$g(x, y) = x^2 - xy + y^2$在原点处的临界点的类型。两者的$x^2$项系数和$y^2$项系数均为正。为什么这还不足以作出判断？
:::

::: exercise exr:form-hermitian-2 {level=1}
求$\mathbb{C}^2$上矩阵为$\begin{pmatrix} 2 & 1 + i \\ 1 - i & 1 \end{pmatrix}$和$\begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix}$的埃尔米特型的符号。其中哪一个是退化的？
:::

::: exercise exr:form-perp-dim {level=2 lean=true}
设$B$是有限维空间$V$上的非退化对称型或交错型，$W$是一个子空间。证明$\dim W + \dim W^\perp = \dim V$和$(W^\perp)^\perp = W$。证明$B$限制在$W$上非退化当且仅当$V = W \oplus W^\perp$。
:::

::: lean exr:form-perp-dim
:::

::: exercise exr:form-quadratic-polynomial {level=2}
证明映射$Q : F^n \to F$是@def:form-quadratic-field意义下的二次型，当且仅当存在系数$c_{ij}$∈$F$，使$Q(x) = \sum_{i \le j} c_{ij}x_ix_j$。你的证明在特征2时也适用。用$Q$和$B_Q$表示$c_{ij}$。
:::

::: exercise exr:form-two-squares {level=2}
设$p$是奇素数。证明$\mathbb{F}_p$中的平方数集合$a^2$有$(p + 1)/2$个元素。由此推出：$\mathbb{F}_p$中每个$c$都能写成$a$和$b$的平方和，使$a^2 + b^2 = c$成立。这在$\mathbb{F}_2$中也成立吗？
:::

::: exercise exr:form-jacobi-minors {level=2}
设$A$是实对称$n \times n$矩阵，其各阶顺序主子式$D_1, \dots, D_n$均不为零，并令$D_0 = 1$。证明@alg:form-inertia无需修正，且其主元为$d_k = D_k/D_{k-1}$。由此推出$n_-$等于$D_0, D_1, \dots, D_n$中的符号变化次数。用这个结果求$\begin{pmatrix} 2 & 1 & 0 \\ 1 & -1 & 1 \\ 0 & 1 & 3 \end{pmatrix}$的符号。
:::

::: exercise exr:form-parabola {level=2}
考虑二次曲线$x^2 - 2xy + y^2 - 2x - 2y = 0$。证明它没有中心，即$Ax_0 = -b$无解。然后用坐标$u = (x - y)/\sqrt2$和$v = (x + y)/\sqrt2$证明它是抛物线。更一般地，证明矩阵为$A$、符号为$(1, 0)$且没有中心的二次曲线是抛物线。
:::

::: exercise exr:form-symplectic-4 {level=2 compute=true}
设$B$是$F^4$上的交错型，其矩阵为$A = \begin{pmatrix} 0 & 1 & 0 & 1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 1 \\ -1 & 0 & -1 & 0 \end{pmatrix}$。用@alg:form-symplectic-basis分别求出$F = \mathbb{Q}$和$F = \mathbb{F}_2$的辛基，并用`SymplecticBasis`验证两者。计算普法夫式，并解释为什么它在$\mathbb{Q}$上秩为4，而在$\mathbb{F}_2$上秩为2。
:::

::: exercise exr:form-count-conic {level=2 compute=true}
编写一个程序，计算$x^2 + y^2 = 1$和$x^2 + y^2 = 0$在$\mathbb{F}_p^2$中当$p < 100$为奇素数时的解的个数。将第一个解的个数与$p - (-1)^{(p-1)/2}$比较，并用@fig:form-finite-conic的各向同性直线解释第二个解的个数。
:::

::: exercise exr:form-signature-stable {level=3}
设$A$是实对称$n \times n$矩阵，且$\det A \neq 0$。证明存在某个$\varepsilon > 0$，使任何满足$\lVert A' - A \rVert < \varepsilon$的实对称$A'$矩阵都与$A$有相同的符号。举例说明当$\det A = 0$时结论不成立。
:::

::: exercise exr:form-odd-skew {level=3 lean=true}
设$F$是满足$1 + 1 \neq 0$的域，$A$是$F$上的$n \times n$矩阵，满足$A^{\mathsf T} = -A$，且$n$为奇数。证明$\det A = 0$，这里不能由@thm:form-symplectic-basis推出。说明该结论在$\mathbb{F}_2$上不成立，并解释为什么当$A$为交错矩阵时，@thm:form-symplectic-basis仍能推出$\det A = 0$。
:::

::: lean exr:form-odd-skew
:::

::: exercise exr:form-trace-signature {level=3}
设$n \times n$为实数矩阵，令$B(X, Y) = \operatorname{tr}(XY)$。证明$B$是对称且非退化的，其符号为$(n(n + 1)/2, n(n - 1)/2)$。与二次型$\operatorname{tr}(X^{\mathsf T}Y)$比较。
:::

::: exercise exr:form-hermitian-real-part {level=3}
设$H$是复空间$V$（维数为$n$）上的埃尔米特型，符号为$(n_+, n_-)$；令$S = \operatorname{Re}H$和$\omega = \operatorname{Im}H$是$V$看作实空间上的两个形式。证明$S$的符号为$(2n_+, 2n_-)$，$\omega$是交错型，且$\omega$非退化当且仅当$H$非退化。
:::

::: exercise exr:form-witt-cancellation {level=4 source=witt1937}
设$F$是满足$1 + 1 \neq 0$的域。设$Q$是$V$上的非退化二次型，$v$是满足$Q(v) \neq 0$的向量，其反射为$s_v(x) = x - \frac{2B(v, x)}{Q(v)}v$。证明$s_v$保持$Q$不变。然后证明维特消去定理：若$Q_1 \perp Q$与$Q_2 \perp Q$等价，且三个二次型$Q_1$、$Q_2$、$Q$都非退化，则$Q_1$与$Q_2$等价。这里$\perp$表示直和空间上两部分正交的形式之和。
:::

::: exercise exr:form-finite-field {level=4 source=serre1973}
设$q$为奇数，$F$是含$q$个元素的域。证明$F^n$上两个非退化二次型等价，当且仅当它们的行列式相差一个非零平方因子。因此对每个$n \ge 1$，恰好有两个等价类。
:::
