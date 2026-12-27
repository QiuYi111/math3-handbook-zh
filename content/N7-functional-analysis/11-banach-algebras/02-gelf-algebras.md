---
title: 巴拿赫代数
---

维纳代数、巴拿赫空间上的算子以及紧空间上的连续函数具有相同的结构：一个完备范数，以及乘法，并且范数控制乘法。本节定义这种结构，并把第8章的谱和格尔福德公式推广到这种结构上。

::: definition def:gelf-banach-algebra (巴拿赫代数)
一个**巴拿赫代数**是一个复巴拿赫空间$A$，带有一个乘积$(a, b) \mapsto a b$，该乘积满足结合律和双线性，并且满足
$$ \lVert a b \rVert \le \lVert a \rVert \, \lVert b \rVert \qquad (a, b \in A) . $$
$A$的一个单位是这样一个元素$1$：对每个$a$，都有$1 a = a 1 = a$，并且$\lVert 1 \rVert = 1$。如果对所有$a, b$都有$a b = b a$，则称该代数是交换的。元素$a$称为可逆的，如果存在$b \in A$，使得$a b = b a = 1$；此时称$a^{-1}$为它的逆元。
:::

::: lean def:gelf-banach-algebra
:::

单位是唯一的：如果$1$和$1'$都是单位，那么$1 = 1 \cdot 1' = 1'$。下面这个不等式说明乘法是连续的：$\lVert a b - a' b' \rVert \le \lVert a - a' \rVert \lVert b \rVert + \lVert a' \rVert \lVert b - b' \rVert$。本章中，除非另有说明，每个巴拿赫代数都有单位。如果$A$的闭子代数包含$1$，那么它本身也是巴拿赫代数。

## 四个例子

1. 对于一个巴拿赫空间$X \ne \{0\}$，具有算子范数的有界算子$B(X)$与乘积$S T = S \circ T$构成一个带有单位元$I$的巴拿赫代数。不等式$\lVert S T \rVert \le \lVert S \rVert \lVert T \rVert$由范数的定义得出。若$\dim X \ge 2$，则$B(X)$不是可交换的。
2. 对于紧豪斯多夫空间$K$，连续函数$C(K)$按逐点乘积构成一个交换巴拿赫代数，其范数为最大值范数。它的单位是常值函数$1$，并且$\lVert f g \rVert_\infty \le \lVert f \rVert_\infty \lVert g \rVert_\infty$。
3. $\ell^1(\mathbb{Z})$空间，带卷积运算
$$ (x * y)_n = \sum_{k \in \mathbb{Z}} x_k \, y_{n - k} $$ {#eq:gelf-convolution}
是一个交换巴拿赫代数。第11.1节的估计给出$\lVert x * y \rVert_1 \le \lVert x \rVert_1 \lVert y \rVert_1$。单位是$e_0$，并且$e_m * e_n = e_{m + n}$。映射$x \mapsto \sum_n x_n e^{i n t}$是$\ell^1(\mathbb{Z})$到$W$的线性双射，并且保持范数；由@eq:gelf-product可知，它把$x * y$映为两个函数的乘积。因此$W$和$\ell^1(\mathbb{Z})$是同一个巴拿赫代数。满足$n < 0$时$x_n = 0$的序列构成一个闭子代数$\ell^1(\mathbb{N})$，因为对这些序列，@eq:gelf-convolution中的求和只取$0 \le k \le n$。
4. 设$\overline{\mathbb{D}}$为闭单位圆盘。圆盘代数$\mathcal{A}(\mathbb{D})$是$C(\overline{\mathbb{D}})$中多项式的闭包。它是$C(\overline{\mathbb{D}})$的一个闭子代数，包含$1$，因此是一个交换Banach代数。

@fig:gelf-algebras展示了四个交换的例子，每个例子都附有第11.3节为它对应的紧空间。对于$\ell^1(\mathbb{Z})$，这个空间是圆周；对于$\ell^1(\mathbb{N})$和$\mathcal{A}(\mathbb{D})$，这个空间是闭圆盘。

::: figure fig:gelf-algebras {fig=n7-gelf-algebras width=0.95}
四个交换巴拿赫代数及其特征空间：$C(K)$对应一个紧空间$K$，这里取闭区间；$\ell^1(\mathbb{Z})$对应单位圆周；$\ell^1(\mathbb{N})$和圆盘代数都对应闭单位圆盘。每幅图中标出的点是一个特征。
:::

## 可逆元素

设$G(A)$是$A$中所有可逆元素组成的集合。如果$a, b \in G(A)$，那么$a b \in G(A)$，其逆元为$b^{-1} a^{-1}$。N3（@prop:cmap-neumann）中的诺伊曼级数在每个巴拿赫代数中都成立。

::: proposition prop:gelf-units-open (可逆元素构成一个开集)
1. 如果$\lVert a \rVert < 1$，那么$1 - a$可逆，$(1 - a)^{-1} = \sum_{n=0}^{\infty} a^n$，且$\lVert (1 - a)^{-1} \rVert \le 1/(1 - \lVert a \rVert)$。
2. 设 $a \in G(A)$ 和 $\lVert b - a \rVert < 1 / \lVert a^{-1} \rVert$。则 $b \in G(A)$。所以 $G(A)$ 是开集。
3. 在第2部分中，设$q = \lVert a^{-1} \rVert \lVert b - a \rVert$。则$\lVert b^{-1} - a^{-1} \rVert \le \lVert a^{-1} \rVert \, q / (1 - q)$。因此映射$a \mapsto a^{-1}$在$G(A)$上连续。
:::

::: proof
第1部分是@prop:cmap-neumann的证明，只要把$a$写成代替下一步中算子的位置，其余照搬即可。由于$\lVert a^n \rVert \le \lVert a \rVert^n$，部分和$s_N = \sum_{n \le N} a^n$构成柯西序列，并且$(1 - a) s_N = s_N (1 - a) = 1 - a^{N+1} \to 1$。

第二部分中，设$c = a^{-1} (a - b)$。则$\lVert c \rVert \le q < 1$，且$b = a (1 - c)$是两个可逆元素的乘积，由第一部分可知。

对于第3部分，$b^{-1} = (1 - c)^{-1} a^{-1}$，所以
$$ b^{-1} - a^{-1} = \big( (1 - c)^{-1} - 1 \big) a^{-1} = \sum_{n=1}^{\infty} c^n a^{-1} , $$
范数至多为$\sum_{n \ge 1} q^n \lVert a^{-1} \rVert = \lVert a^{-1} \rVert q / (1 - q)$。
:::

::: lean prop:gelf-units-open
:::

第2部分中的球会碰到不可逆元素组成的集合。@fig:gelf-units用复$2 \times 2$矩阵在算子范数下的代数说明了这一点：取$a = \operatorname{diag}(2, 1)$，则$\lVert a^{-1} \rVert = 1$。图中画的是实对称矩阵$\begin{pmatrix} 2 + s & t \\ t & 1 + s \end{pmatrix}$所在的平面。它与$a$的差的两个特征值是$s \pm t$，所以这个球是正方形$|s| + |t| < 1$。不可逆矩阵满足$(2 + s)(1 + s) = t^2$，这条曲线在$s = -1$、$t = 0$处与正方形相切。

::: figure fig:gelf-units {fig=n7-gelf-units width=0.6}
对角线为$(2 + s, 1 + s)$、非对角线元素为$t$的对称矩阵构成的平面。阴影的正方形是@prop:gelf-units-open第2部分中以$\operatorname{diag}(2, 1)$为中心的球。两条曲线构成不可逆矩阵的集合，且在一个角落处与正方形相切。
:::

## 谱

谱的定义与第8章相同。对于$a \in A$，$\sigma(a)$是所有使$z - a$不可逆的$z \in \mathbb{C}$组成的集合，$r(a) = \max \{ |z| : z \in \sigma(a) \}$是谱半径。对于$A = B(X)$，一个算子在$B(X)$中可逆，当且仅当它是双射，这由有界逆定理（@thm:omap-bounded-inverse）得出。因此$\sigma(T)$就是@def:sptr-spectrum的谱。在$\mathbb{C} \setminus \sigma(a)$上定义$R(z) = (z - a)^{-1}$。

@exr:sptr-gelfand-ring要求给出接下来的两个结果。我们现在就来证明它们。第8.4节和第8.5节的证明可以照搬，只需做三处改动：用$a$代替$T$，用$1$代替$I$，以及用作用于$R(z)$的泛函$f \in A^*$代替$f(R(z) x)$。

::: proposition prop:gelf-spectrum (谱是紧致且非空的)
对每个$a \in A$，$\sigma(a)$是圆盘$|z| \le \lVert a \rVert$中的紧的非空子集。
:::

::: proof
对于$|z| > \lVert a \rVert$，写成$z - a = z (1 - a / z)$。由@prop:gelf-units-open的第1部分，它是可逆的。由第2部分，$\sigma(a)$的补集是开集。所以$\sigma(a)$是闭的且有界的，如同@thm:sptr-closed-bounded中一样；由第3部分，预解式是连续的。

预解式恒等式@prop:sptr-resolvent-identity的证明相同。对于$f \in A^*$，@lem:sptr-cauchy-riemann的第1部分对$g(z) = f(R(z))$成立，只需用$f(R(z)^2)$代替$f(R(z)^2 x)$。假设$\sigma(a)$是空集。那么@thm:sptr-nonempty的证明对每个$f \in A^*$都给出$f(a^{-1}) = 0$。这里$a^{-1} \ne 0$，因为$a a^{-1} = 1 \ne 0$。由范数化泛函（@exr:hahn-complex-real）得到一个$f$，满足$f(a^{-1}) = \lVert a^{-1} \rVert \ne 0$，矛盾。
:::

::: lean prop:gelf-spectrum
:::

::: proposition prop:gelf-radius (格尔福德公式)
对于每一个$a \in A$，
$$ r(a) = \lim_{n \to \infty} \lVert a^n \rVert^{1/n} = \inf_{n \ge 1} \lVert a^n \rVert^{1/n} . $$
:::

::: proof
@prop:sptr-polynomial-mapping的证明对$z \in \sigma(a)$给出$z^n \in \sigma(a^n)$，所以$r(a)^n \le r(a^n) \le \lVert a^n \rVert$。对于另一个方向的不等式，仿照@thm:sptr-gelfand的证明，用$h(z) = z^{n+1} f(R(z))$和$f \in A^*$。在大的圆周上，$h$的平均值是$f(a^n)$，所以$|f(a^n)| \le C_\rho \rho^{n+1} \lVert f \rVert$。取范数化泛函，使$f(a^n) = \lVert a^n \rVert$且$\lVert f \rVert = 1$，则对每个$\rho > r(a)$有$\lVert a^n \rVert \le C_\rho \rho^{n+1}$。
:::

::: lean prop:gelf-radius
:::

谱依赖于所在的代数。在$C(\mathbb{T})$中，函数$z$有逆$\overline{z}$，其谱为$\mathbb{T}$。在圆盘代数中，它的谱是$\overline{\mathbb{D}}$。@exr:sptr-gelfand-ring的第3部分已经证明过这一点：多项式在$C(\mathbb{T})$中的闭包，也就是限制在圆周上的圆盘代数，这一点由最大模原理得出。第11.4节将说明，把$e_1$放在$\ell^1(\mathbb{Z})$和$\ell^1(\mathbb{N})$中，会出现同样的现象。

## 格尔福德-马祖尔定理

一个巴拿赫代数，如果其中每个非零元素都可逆，就称为巴拿赫除代数。下一个结果是**格尔福德-马祖尔定理**。

::: theorem thm:gelf-mazur (格尔福德-马祖尔)
设$A$为具有单位元的巴拿赫代数，其中每个非零元素均可逆。则$A = \{ z 1 : z \in \mathbb{C} \}$。
:::

::: proof
设 $a \in A$。由 @prop:gelf-spectrum可知存在一个 $z \in \sigma(a)$。则 $z - a$不可逆，因此 $z - a = 0$且 $a = z 1$。
:::

::: lean thm:gelf-mazur
:::

这一定理需要复数标量。在实数范围内，$\mathbb{C}$是维数为$2$的巴拿赫除代数。第11.3节把这一定理应用于交换巴拿赫代数的商代数。

::: check chk:gelf-algebras
1. 设 $\lVert a \rVert < 1$。证明 $\lVert (1 - a)^{-1} - 1 \rVert \le \lVert a \rVert / (1 - \lVert a \rVert)$。
2. 求 $\sigma(f)$ 和 $r(f)$ 在 $f(s) = s^2$ 中关于 $C[-1, 2]$ 的值，并验证 Gelfand 公式。
3. 设$N$为$2 \times 2$矩阵，对角线上方角落处的元素为$1$，其余位置为$0$。求$\sigma(N)$、$r(N)$和$\lVert N \rVert$在$B(\mathbb{C}^2)$中的值。
:::
