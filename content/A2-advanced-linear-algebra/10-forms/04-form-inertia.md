---
title: 西尔维斯特惯性定律
---

## 符号差

在$\mathbb{R}$上，@thm:form-orthogonal-basis给出每个对称型的一个对角矩阵$\operatorname{diag}(d_1, \dots, d_n)$。对每个$d_k \neq 0$，用$\sqrt{|d_k|}$除$v_k$，便使每个对角元成为$1$、$-1$或$0$。不同的正交基给出不同的数$d_k$，如@fig:form-congruence所示。西尔维斯特定律指出，在所有正交基中，各种符号出现的个数都相同。

::: definition def:form-signature (符号差)
设$B$是$n$维实空间上的对称双线性型，它在某个正交基下的矩阵为$\operatorname{diag}(d_1, \dots, d_n)$。设$n_+$、$n_-$、$n_0$分别是$d_k$中正数、负数和零的个数。数对$(n_+, n_-)$称为$B$的**符号差**，也即它的二次型和矩阵的符号差。
:::

::: lean def:form-signature
:::

这个定义要等下一个定理之后才有意义。

::: theorem thm:form-sylvester (西尔维斯特定律)
设$Q$是$n$维实空间$V$上的二次型，$v_1, \dots, v_n$是一个正交基，且$Q(v_k) = d_k$。那么$n_+$是满足以下条件的子空间$U$的最大维数：对每个$U$中的$u \neq 0$，都有$Q(u) > 0$。同样，$n_-$是二次型$Q$为负定的子空间的最大维数，且$n_0 = \dim \operatorname{rad} B$。因此，这三个数不依赖于正交基。
:::

::: proof
将基排序，使$d_1, \dots, d_p > 0$且$d_{p+1}, \dots, d_n \le 0$。对$u = \sum_k x_kv_k$，我们有$Q(u) = \sum_k d_kx_k^2$。在$U = \operatorname{span}(v_1, \dots, v_p)$上，当$u \neq 0$时它是正的，所以最大维数至少为$p$。现设$W$是使$Q$正定的子空间，并令$N = \operatorname{span}(v_{p+1}, \dots, v_n)$。对$N$中的每个$u$，都有$Q(u) = \sum_{k > p} d_kx_k^2 \le 0$。所以$W \cap N = 0$，因此
$$ \dim W \le n - \dim N = p . $$
这证明了$n_+$的结论。将其应用于$-Q$，得到$n_-$。在正交基中，根空间由$v_k$张成，且$d_k = 0$，因此$n_0 = \dim \operatorname{rad} B$。
:::

::: lean thm:form-sylvester
:::

@fig:form-sylvester展示了$x^2 - y^2$的两个正交基。每个基包含一个具有$Q > 0$的向量和一个具有$Q < 0$的向量。

::: figure fig:form-sylvester {fig=a2-form-sylvester width=0.6}
$Q(x, y) = x^2 - y^2$中由各向同性直线$y = \pm x$划分的区域$Q > 0$（彩色）和$Q < 0$（灰色）。黑色：标准基。彩色：基$w_1 = (2, 1)$、$w_2 = (1, 2)$，它关于$B$正交，且$Q(w_1) = 3$、$Q(w_2) = -3$。这两个向量关于直线$y = x$互为镜像。每个正交基在每个区域中各有一个向量。
:::

::: theorem thm:form-real-classification (实对称矩阵在合同意义下的分类) {lean="none: Mathlib has the equivalence of a real quadratic form with a sum of squares with weights 1, minus 1 and 0, but not the matrix form up to congruence"}
每一个实对称矩阵$A$都合同于一个形式为的矩阵
$$ \begin{pmatrix} I_{n_+} & & \\ & -I_{n_-} & \\ & & 0 \end{pmatrix} . $$
所以，两个实对称的$n \times n$矩阵合同，当且仅当它们的符号相同。秩为$n_+ + n_-$。
:::

::: proof
@thm:form-orthogonal-basis以及上述的缩放得到一个这样的矩阵。具有不同符号的两个这样的矩阵不互为@thm:form-sylvester。合同是等价关系，因此具有相同符号的两个矩阵都合同于同一个标准型，因而彼此合同。
:::

所以，实对称的$n \times n$矩阵分为$(n + 1)(n + 2)/2$类，每一类对应一对满足$n_+ + n_- \le n$的$(n_+, n_-)$。@fig:form-signature-table展示了$n = 3$时的10个类。

::: figure fig:form-signature-table {fig=a2-form-signature-table width=0.7}
三元实二次型的类。每种签名对应位于点$(n_+, n_-)$处的一个点。同一条对角线上的点具有相同的秩$n_+ + n_-$。彩色：四个非退化类，秩为3。每个点的标签是该类的一个型，例如$x^2 + y^2 - z^2$对应$(2, 1)$。
:::

## 计算签名的三种方法

谱定理给出第一种方法。实对称$A$可以写成$A = ODO^{\mathsf T}$，其中$O$是正交矩阵，$D$是以特征值为对角元的对角矩阵（@thm:spectral-real）。因为$O^{\mathsf T} = O^{-1}$，这也是合同变换。因此$n_+$和$n_-$分别数正、负特征值，按重数计。下面矩阵@ex:form-elimination的特征值为$-0.516$、$0.171$和$11.34$，所以它的符号差是$(2, 1)$。主元$1$、$-3$和$\frac13$给出同样的答案，但计算量小得多。这是第二种方法，不需要开平方，也不需要迭代。在$\mathbb{Q}$上精确算术给出有理元素矩阵的精确符号差。

兰兰的 Go 函数`Inertia`在$\mathbb{Q}$上运行@alg:form-inertia，并统计主元的符号。这些测试将统计结果与第9章雅可比方法所得特征值的符号作比较，所用的矩阵是阶数不超过12的随机整数矩阵。

第三种方法用左上$k \times k$块的前主子式$D_k = \det A_k$。如果所有$D_k \neq 0$，就不需要修补：主元是$d_k = D_k/D_{k-1}$，其中$D_0 = 1$，而$n_-$是序列$1, D_1, \dots, D_n$中符号变化的次数（@exr:form-jacobi-minors）。当所有$D_k > 0$时，这就是 A1 中的正定矩阵判别法（@thm:positive-definite-tests）。对$A = \begin{pmatrix} a & 1 \\ 1 & c \end{pmatrix}$，主子式是$a$和$ac - 1$，@fig:form-signature-regions画出了它们给出的三个区域。

::: figure fig:form-signature-regions {fig=a2-form-signature-regions width=0.6}
$ax^2 + 2xy + cy^2$的符号，其矩阵为$\begin{pmatrix} a & 1 \\ 1 & c \end{pmatrix}$，是关于$a$和$c$的函数。彩色：$(2, 0)$，正定。深灰色：$(0, 2)$，负定。白色：$(1, 1)$。在双曲线$ac = 1$（黑色）上，该型退化，右支上符号为$(1, 0)$，左支上符号为$(0, 1)$。
:::

@fig:form-signature-regions显示，符号在矩阵的每个区域内保持不变，只在行列式为零的地方改变。非退化型的元素作微小变化时，其符号不变（@exr:form-signature-stable）。

::: check chk:form-inertia
用对称消去法求$Q(x) = x_1^2 + 4x_1x_2 + x_2^2 + 2x_3^2$的符号，并用特征值验证之。
:::
