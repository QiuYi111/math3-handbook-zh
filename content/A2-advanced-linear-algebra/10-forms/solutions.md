---
title: 答案与解法
---

## 自我检测

::: answer chk:form-bilinear
矩阵是$A = \begin{pmatrix} 0 & 1 \\ 1 & 3 \end{pmatrix}$。它是对称的，所以$B$也是对称的。因为$\det A = -1 \neq 0$，所以该型非退化。取$P = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$，新矩阵是$P^{\mathsf T}AP = \begin{pmatrix} 0 & 1 \\ 1 & 5 \end{pmatrix}$。
:::

::: answer chk:form-orthogonal-bases
矩阵是$\begin{pmatrix} 1 & 3 \\ 3 & 5 \end{pmatrix}$。保持$v_1 = (1, 0)$不变，把$e_2$替换成$v_2 = e_2 - 3e_1 = (-3, 1)$。于是$Q(v_2) = 9 - 18 + 5 = -4$，并且在基$v_1$、$v_2$下的矩阵是$\operatorname{diag}(1, -4)$。换句话说，$Q = (x_1 + 3x_2)^2 - 4x_2^2$。
:::

::: answer chk:form-quadratic
矩阵是$\begin{pmatrix} 3 & -2 & 0 \\ -2 & 0 & \frac12 \\ 0 & \frac12 & 0 \end{pmatrix}$。由@eq:form-polarization，$B(e_1, e_2) = \frac12(Q(e_1 + e_2) - Q(e_1) - Q(e_2)) = \frac12(-1 - 3 - 0) = -2$是第1行第2列的元素。
:::

::: answer chk:form-inertia
矩阵是$\begin{pmatrix} 1 & 2 & 0 \\ 2 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}$。主元是$1$、$1 - 4 = -3$和$2$，所以符号差是$(2, 1)$。特征值是$3$、$-1$和$2$，符号相同。
:::

::: answer chk:form-quadrics
$3x^2 + 2xy + 3y^2$的矩阵是$\begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$，特征值为 4 和 2。符号差是$(2, 0)$，所以这条圆锥曲线是椭圆。型$x^2 - y^2 - z^2$的符号差是$(1, 2)$。它的负型符号差为$(2, 1)$，值为$-1$，所以该曲面是双叶双曲面。
:::

::: answer chk:form-alternating
矩阵有$a_{13} = 1$、$a_{23} = 2$，对角线下方为相应的负值，其余位置为零。取$e_1 = (1, 0, 0)$和$f_1 = (0, 0, 1)$，因为$B(e_1, f_1) = 1$。按@alg:form-symplectic-basis的第5步，把$(0, 1, 0)$替换成$(0, 1, 0) - 2e_1 = (-2, 1, 0)$，而$B$在该向量和所有向量上都为零。所以$z_1 = (-2, 1, 0)$张成根基，秩为 2。
:::

::: answer chk:form-hermitian
保持$v_1 = (1, 0)$，使$H(v_1, v_1) = 1$成立。为消去$a_{12} = 2i$，令$v_2 = e_2 - 2ie_1 = (-2i, 1)$。于是$H(v_1, v_2) = -2i + 2i = 0$且$H(v_2, v_2) = -3$。符号差是$(1, 1)$。特征值 3 和$-1$给出相同的结果。
:::

## 练习题

::: solution exr:form-matrix-change
矩阵是$A = \begin{pmatrix} 1 & 3 \\ 1 & 2 \end{pmatrix}$，它不对称。取$P = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$，
$$ P^{\mathsf T}AP = \begin{pmatrix} 7 & -3 \\ 1 & -1 \end{pmatrix} . $$
例如$B(w_1, w_2) = 1 - 3 + 1 - 2 = -3$。因为$\det A = -1 \neq 0$，所以该型非退化。验证：$\det P^{\mathsf T}AP = -4 = (\det P)^2\det A$。对称部分的矩阵是$\frac12(A + A^{\mathsf T}) = \begin{pmatrix} 1 & 2 \\ 2 & 2 \end{pmatrix}$，反对称部分的矩阵是$\frac12(A - A^{\mathsf T}) = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。所以$B(x, y) = (x_1y_1 + 2x_1y_2 + 2x_2y_1 + 2x_2y_2) + (x_1y_2 - x_2y_1)$。
:::

::: solution exr:form-diagonalize
1. 主元$a_{11} = 1$给出$v_2 = e_2 - e_1$，并留下分块矩阵$\begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$。下一个主元是 1，它给出$v_3 = e_3 - 2v_2 = (2, -2, 1)$，最后一个主元是$5 - 4 = 1$。所以基$(1, 0, 0)$、$(-1, 1, 0)$、$(2, -2, 1)$是正交的，矩阵是$I$，且$Q = (x_1 + x_2)^2 + (x_2 + 2x_3)^2 + x_3^2$。符号差是$(3, 0)$。
2. 矩阵的对角线元素为零，其余位置都是$\frac12$。修正$v_1 = e_1 + e_2$得到主元$Q(v_1) = 1$。消去后得到$v_2 = e_2 - \frac12v_1 = (-\frac12, \frac12, 0)$，其值为$Q(v_2) = -\frac14$；以及$v_3 = e_3 - v_1 = (-1, -1, 1)$，其值为$Q(v_3) = 1 - 1 - 1 = -1$。验证$B(v_2, v_3) = 0$。对角矩阵是$\operatorname{diag}(1, -\frac14, -1)$，符号差是$(1, 2)$。
:::

::: solution exr:form-classify
1. 左边是$(x - 2y)^2$，符号差为$(1, 0)$。这条曲线是一对平行直线$x - 2y = 1$和$x - 2y = -1$。
2. 矩阵$\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$的行列式为$-3$，因此其符号为$(1, 1)$，曲线是双曲线。
3. 左边是$(x + y)^2 + z^2$，符号差为$(2, 0)$，根基由$(1, -1, 0)$张成。该曲面是椭圆柱面，其轴沿$(1, -1, 0)$。
4. 由@exr:form-diagonalize可知，符号差是$(1, 2)$。负型的符号差是$(2, 1)$，值为$-1$，所以该曲面是双叶双曲面。
:::

::: solution exr:form-mixed-hessian
对于$f$，海森矩阵是$\begin{pmatrix} 2 & 3 \\ 3 & 2 \end{pmatrix}$，行列式为$-5$。符号差是$(1, 1)$，所以原点是鞍点。沿直线$y = -x$，有$f = -x^2 < 0$。对于$g$，海森矩阵是$\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$，主元为 2 和$\frac32$。符号差是$(2, 0)$，所以原点是严格极小点。对角线元素只给出该型在两个坐标轴上的值，而$3xy$这一项使$f$在两轴之间为负。
:::

::: solution exr:form-hermitian-2
对第一个矩阵，行列式是$2 - |1 + i|^2 = 0$，迹是 3，所以特征值是 3 和 0。符号差是$(1, 0)$，该型退化，根基由$(1 + i, -2)$张成。对第二个矩阵，行列式是$-1$，所以特征值异号。它们是 1 和$-1$，符号差是$(1, 1)$，该型非退化。
:::

::: solution exr:form-perp-dim
设$n = \dim V$，$k = \dim W$。把$V$中的每个$v$送到$W$上的线性形式$w \mapsto B(w, v)$。映射$V \to W^*$是满射：映射$v \mapsto B(\cdot, v)$从$V$到$V^*$是同构，因为$B$非退化，并且$W$上的每个线性形式都可延拓到$V$上。它的核是$W^\perp$，所以$\dim W^\perp = n - k$。对$W$中的每个$w$，存在$W^\perp$中的$v$，使得$B(v, w) = \pm B(w, v) = 0$，所以$W \subseteq (W^\perp)^\perp$。两者维数都是$n - (n - k) = k$，所以它们相等。最后，$W \cap W^\perp$是$B$限制在$W$上的根基。如果它为 0，由维数计数得$V = W \oplus W^\perp$；如果它不为 0，这个和不是直和。
:::

::: solution exr:form-quadratic-polynomial
假设$Q$是一个二次型。根据$B_Q$的定义，$Q(u + v) = Q(u) + Q(v) + B_Q(u, v)$成立。将此结果应用于$u = x_1e_1$和$v = x_2e_2 + \dots + x_ne_n$，并依次对$v$进行同样的处理：
$$ Q(x) = \sum_i x_i^2Q(e_i) + \sum_{i < j} x_ix_jB_Q(e_i, e_j) . $$
所以$c_{ii} = Q(e_i)$且对$i < j$有$c_{ij} = B_Q(e_i, e_j)$。没有出现除法，所以这在特征 2 下也成立。反之，这种形式的多项式$Q$满足$Q(ax) = a^2Q(x)$，且$Q(x + y) - Q(x) - Q(y) = \sum_{i \le j} c_{ij}(x_iy_j + y_ix_j)$，而这是双线性的。
:::

::: solution exr:form-two-squares
若$a^2 = b^2$，则$(a - b)(a + b) = 0$，所以$b = \pm a$。对$a \neq 0$，数$a$和$-a$不同，因为$p$是奇数。所以$p - 1$个非零数给出$(p - 1)/2$个非零平方数，加上 0 共有$(p + 1)/2$个平方数。集合$\{a^2\}$和集合$\{c - b^2\}$各有$(p + 1)/2$个$\mathbb{F}_p$中的元素。合起来有$p + 1 > p$个元素，所以它们相交：对某些$a$和$b$，有$a^2 = c - b^2$。在$\mathbb{F}_2$中也成立，因为$0 = 0^2 + 0^2$和$1 = 1^2 + 0^2$。
:::

::: solution exr:form-jacobi-minors
假设前$k - 1$步不需要修正。这些步骤把前面行的倍数加到后面的行，列也做同样的操作。这样的步骤保持所有顺序主子式，并使前$k \times k$块变成对角矩阵$\operatorname{diag}(d_1, \dots, d_k)$。所以$D_k = d_1 \cdots d_k$，且$d_k = D_k/D_{k-1} \neq 0$。因此第$k$步也不需要修正。现在$d_k < 0$当且仅当$D_k$与$D_{k-1}$异号，所以$n_-$是符号改变的次数。在例子中，$D_1 = 2$、$D_2 = -3$和$D_3 = -11$。序列$1, 2, -3, -11$有一次符号改变，主元为$2$、$-\frac32$和$\frac{11}{3}$。符号差是$(2, 1)$。
:::

::: solution exr:form-parabola
这里$A = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$，$b = (-1, -1)$，$c = 0$。方程组$Ax_0 = -b$即$x_0 - y_0 = 1$和$-x_0 + y_0 = 1$，它们没有公共解。在新坐标$(x - y)^2 = 2u^2$和$-2x - 2y = -2\sqrt2\,v$下，方程是$v = u^2/\sqrt2$，这是一条抛物线。一般来说，由@thm:spectral-real旋转坐标轴，使$A = \operatorname{diag}(\lambda, 0)$且有$\lambda > 0$。方程是$\lambda x^2 + 2b_1x + 2b_2y + c = 0$。中心存在当且仅当$b_2 = 0$，所以这里$b_2 \neq 0$。配方得到$\lambda(x + b_1/\lambda)^2 = -2b_2y + c'$，这是一条抛物线。
:::

::: solution exr:form-symplectic-4
因为$B(e_1, e_2) = 1$，第一对是$e_1 = (1, 0, 0, 0)$、$f_1 = (0, 1, 0, 0)$。第5步得到$v_3 + e_1 = (1, 0, 1, 0)$和$v_4 - f_1 = (0, -1, 0, 1)$，这两个向量的$B$为 2。在$\mathbb{Q}$上，第二对是$e_2 = (1, 0, 1, 0)$和$f_2 = (0, -\frac12, 0, \frac12)$，秩为 4。在$\mathbb{F}_2$上，数 2 就是 0，所以向量$(1, 0, 1, 0)$和$(0, 1, 0, 1)$张成根基，秩为 2。Pfaffian 为$a_{12}a_{34} - a_{13}a_{24} + a_{14}a_{23} = 1 - 0 + 1 = 2$，且$\det A = 4$。秩恰为 4 当且仅当域中$\det A \neq 0$，在$\mathbb{F}_2$中则是$4 = 0$。在 Go 中，`SymplecticBasis(field.Q{}, a)`返回$m = 2$，用`field.NewFp(2)`的域作同样的调用返回$m = 1$。
:::

::: solution exr:form-count-conic
程序遍历所有$p^2$对。第一个计数是$p + 1$，对应$p = 3, 7, 11, 19, \dots$；$p - 1$对应$p = 5, 13, 17, 29, \dots$，合计为$p - (-1)^{(p-1)/2}$。第二个计数在$p$除以 4 余 3 时为 1，余 1 时为$2p - 1$。在第二种情况下$-1 = s^2$，且$x^2 + y^2 = (x - sy)(x + sy)$在过原点的两条直线上为零，这两条直线共有一个点。过$(-1, 0)$且斜率为$t$的直线与曲线还有一个交点，除非$1 + t^2 = 0$。所以曲线对$p$个斜率各有一个点，再加上$(-1, 0)$本身，并减去每个迷向斜率对应的一点。
:::

::: hint exr:form-signature-stable
设$(p, q)$为$A$的符号，具有$p + q = n$。取一个维数为$p$的子空间$U$，在此子空间上满足$x^{\mathsf T}Ax > 0$，并令$m > 0$为$x^{\mathsf T}Ax$在$U$的单位向量上的最小值。对于$\lVert A' - A \rVert < m$，形式$A'$在$U$上仍为正。对$q$做同样的处理，并使用$n'_+ + n'_- \le n$。以例证为例，比较$\operatorname{diag}(1, \varepsilon)$与$\operatorname{diag}(1, -\varepsilon)$在$\operatorname{diag}(1, 0)$附近的情况。
:::

::: hint exr:form-odd-skew
比较 $\det A$、$\det A^{\mathsf T}$ 和 $\det(-A) = (-1)^n\det A$，并除以 2。在 $\mathbb{F}_2$ 处观察 $1 \times 1$ 矩阵 $(1)$。交替矩阵具有偶数秩，而偶数小于奇数 $n$。
:::

::: hint exr:form-trace-signature
将 $X = S + K$ 分成对称部分和反对称部分。证明 $\operatorname{tr}(SK) = 0$，证明 $\operatorname{tr}(S^2) = \sum_{i,j} s_{ij}^2$，并证明 $\operatorname{tr}(K^2) = -\sum_{i,j} k_{ij}^2$。然后计算两部分的维数。形式 $\operatorname{tr}(X^{\mathsf T}Y) = \sum_{i,j} x_{ij}y_{ij}$ 是正定的。
:::

::: hint exr:form-hermitian-real-part
取$v_1, \dots, v_n$作为@thm:form-hermitian-inertia中的一个基。证明$v_1, iv_1, \dots, v_n, iv_n$是实基，且对$S$正交，满足$S(iv_k, iv_k) = S(v_k, v_k) = H(v_k, v_k)$。对于$\omega$，使用$\omega(u, v) = S(iu, v)$：若向量在$\omega$的退化子中，则该向量也在$S$的退化子中。
:::

::: hint exr:form-witt-cancellation
取$Q$的一组正交基，就只需把 1 维的型$ax^2$与$a \neq 0$消去。这样，整个空间有型$\Phi$，并且有两个向量$u$和$w$满足$\Phi(u) = \Phi(w) = a$，而$Q_1$和$Q_2$在$u^\perp$和$w^\perp$上分别是$\Phi$。因为$\Phi(u + w) + \Phi(u - w) = 4a \neq 0$，两者中有一个不为 0。证明：第一种情形下$s_{u-w}$把$u$送到$w$，第二种情形下$s_ws_{u+w}$这样做。这个映射保持$\Phi$，所以它把$u^\perp$送到$w^\perp$。
:::

::: hint exr:form-finite-field
重复在含有$q$个元素的域中计算@exr:form-two-squares，以表明对所有非零的$a$和$b$，$ax^2 + by^2 = c$都有解。因此，秩至少为2的非退化形式可取值1。分离出一个向量$v$的线，并结合$Q(v) = 1$，通过归纳法得到$x_1^2 + \dots + x_{n-1}^2 + dx_n^2$。$d$对非零平方的模类，等同于其行列式所属于的类，共有两类。
:::
