---
title: 练习
---

::: exercise exr:jrad-z360 {level=1}
设$R = \mathbb{Z}/360$。

1. 求$J(R)$及其元素个数，以及满足$J(R)^m = 0$的最小$m$。
2. 将$R/J(R)$表示为域的乘积。
:::

::: exercise exr:jrad-kx3 {level=1}
1. 求$k[x]/(x^3)$的根及其各次幂。
2. 求$k[x]/(x^3 - x)$的根，答案取决于$k$的特征。
:::

::: exercise exr:jrad-one-minus {level=1}
1. 设$x = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$在$\mathbb{Q}$上。用等比级数求$(1 - x)^{-1}$，并验证乘积。
2. 设$u$是可逆元，$x$是幂零元，且$ux = xu$。证明$u + x$是可逆元。
3. 说明第2部分去掉$ux = xu$后不成立：在$M_2(\mathbb{Q})$中取$u = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$和$x = -E_{12}$。
:::

::: exercise exr:jrad-which {level=1}
求$\mathbb{Q}[x]$、$\mathbb{Z}[x]$、$k[[x]] \times k$和$M_2(\mathbb{F}_2)$的雅各布森根。
:::

::: exercise exr:jrad-product {level=2}
1. 证明 $J(R \times S) = J(R) \times J(S)$。
2. 利用第1部分和$\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$再求一次$J(\mathbb{Z}/72)$。
:::

::: exercise exr:jrad-matrix {level=2}
1. 证明$J(M_n(R)) = M_n(J(R))$。（提示：对$A \in M_n(J(R))$，用行、列运算消去$1 - A$的第一行和第一列；关于另一方向的包含关系，考察$E_{1i} X E_{j1}$。）
2. 求$J(M_2(\mathbb{Z}/4))$和$J(M_2(k[[x]]))$。
:::

::: exercise exr:jrad-semilocal-fractions {level=2}
设$R$是分母与6互素的分数$a/b$构成的环，其中$\gcd(b, 6) = 1$。

1. 求$R$的单位和极大理想，并证明$J(R) = 6R$和$R/J(R) \cong \mathbb{Z}/6$。
2. 证明$R$不是局部环。比较$J(R)$与$J(\mathbb{Z})$（子环$\mathbb{Z} \subset R$）。
:::

::: exercise exr:jrad-kxy {level=2}
设$R = k[[x, y]]$和$\mathfrak{m} = (x, y)$。

1. 证明$\mathfrak{m}$的每个极小生成集都有两个元素，因此$\mathfrak{m}$不是主理想。
2. 证明$x + y^2$和$y + x^3$生成$\mathfrak{m}$。
3. $\{x, y, x + y\}$是极小生成集吗？它的哪些二元子集能生成$\mathfrak{m}$？
:::

::: exercise exr:jrad-nakayama-fails {level=2}
1. 证明：若$J = J(R)$幂零，例如$R$是左阿廷环时，则对任意模$M$（无论是否有限生成），$JM = M$蕴含$M = 0$。
2. 设$I$是环$R$的左理想，使得对每个有限生成的左模$M$，$IM = M$蕴含$M = 0$。证明$I \subseteq J(R)$。
:::

::: exercise exr:jrad-lift-z {level=2}
1. 在$\mathbb{Z}/100$中模$N = (10)$，提升$\mathbb{Z}/10$的幂等元$5$和$6$，@alg:jrad-lift。证明这两个提升正交且相加等于$1$，并把它们与$\mathbb{Z}/100 \cong \mathbb{Z}/4 \times \mathbb{Z}/25$对应起来。
2. 在$\mathbb{Z}/1000$中提升$\mathbb{Z}/10$的幂等元$5$。在计算之前，先用$5^2 - 5$的幂估计所需的步数。
:::

::: exercise exr:jrad-klein {level=3}
设$R = \mathbb{F}_2[C_4]$，$R' = \mathbb{F}_2[C_2 \times C_2]$，其中$C_2 \times C_2 = \{1, g, h, gh\}$。

1. 设$a = 1 + g$，$b = 1 + h$。证明$R'$是局部环，其$J(R')$由$a$、$b$和$ab$张成，且$J(R')^2 = \mathbb{F}_2 ab$，$J(R')^3 = 0$。
2. 数出$R$和$R'$的理想个数（包括$0$和整个环）。由此推出$R \not\cong R'$，尽管二者维数都是$4$且都只有一个单模。
:::

::: exercise exr:jrad-commutative-artinian {level=3}
1. 证明：交换的阿廷环是有限个局部环的乘积。（提示：提升$R/J(R)$的幂等元。）
2. 将$R = k[x]/(x^2(x - 1))$写成局部环的乘积。从$R/J(R)$的幂等元$x$出发，用@alg:jrad-lift的一步提升它。
:::

::: exercise exr:jrad-lift-conjugate {level=3}
1. 设$R$交换，$N$是幂零理想，$e$、$f$是幂等元且$e - f \in N$。证明$e = f$。（提示：计算$(e - f)^3$。）
2. 证明$E_{11} + bE_{12}$中的幂等元在$T_2(k)$中与$E_{11}$共轭。
3. 设$e$、$f$是任意环$R$的幂等元，且$e - f \in J(R)$。证明$u = ef + (1 - e)(1 - f)$是可逆元，$eu = uf$，并由此推出$Re \cong Rf$。
:::

::: exercise exr:jrad-triangular-ring {level=3}
1. 设$R$为任意环。证明$J(T_2(R))$恰为所有形如$\begin{bmatrix} a & b \\ 0 & c \end{bmatrix}$且$a, c \in J(R)$的矩阵。
2. 求$J(T_2(\mathbb{Z}))$和$J(T_2(\mathbb{Z}/4))$，以及满足$J(T_2(\mathbb{Z}/4))^m = 0$的最小$m$。
:::

::: exercise exr:jrad-jacobson1945 {level=4 source=jacobson1945}
@jacobson1945中的根是在不一定有$1$的环中定义的。它用到运算$x \circ y = x + y - xy$。

1. 证明$\circ$满足结合律，且$0$是其单位元，并且在有$1$的环中$1 - x \circ y = (1 - x)(1 - y)$。
2. 称$x$为左拟正则的，如果存在$y$使$y \circ x = 0$。在有$1$的环中，证明这等价于$1 - x$有左逆。由此推出$J(R)$是所有元素都是左拟正则元的最大左理想。
3. 在无$1$的环$2\mathbb{Z}$中，找出元素$x$，使对某个$y \in 2\mathbb{Z}$，有$y \circ x = 0$。证明满足此条件的元素构成的最大理想是$0$。
:::

::: exercise exr:jrad-hopkins1939 {level=4 source=hopkins1939}
霍普金斯也研究了不必具有$1$的环。本题说明@thm:jrad-hopkins-levitzki需要$1$。

1. 在$\mathbb{Z}(p^\infty)$上定义乘积$ab = 0$。证明这是一个无$1$的环，且是左阿廷环但不是左诺特环。
2. 在$R' = \mathbb{Z} \times \mathbb{Z}(p^\infty)$上定义$(m, a)(n, b) = (mn, mb + na)$。证明$R'$是一个带有$1$的环，且$0 \times \mathbb{Z}(p^\infty)$是一个平方为$0$的理想。证明$R'$既不是左阿廷环，也不是左诺特环。
3. 设$R$是一个左阿廷环，且$1$成立。证明：$R$不存在左理想$I \cong \mathbb{Z}(p^\infty)$，使得其每个子群都是左理想。
:::

::: exercise exr:jrad-compute {level=2 compute=true}
使用`examples/A6/radical`中的`CyclicFp`、`GroupFp`、`RadicalFp`和`LayersFp`，或使用你自己依照@alg:jrad-radical编写的程序。

1. 列出$J^i/J^{i+1}$层$\mathbb{F}_p[C_n]$在$p = 2$与$n \leq 12$时、在$p = 3$与$n \leq 7$时以及在$p = 5$与$n \leq 5$时的维数，并与@prop:jrad-group-algebra比较。
2. 对哪些$n \leq 12$，$\mathbb{F}_2[C_n]$的根序列恰好有两层？
3. 求$\mathbb{F}_2[C_2 \times C_2]$、$\mathbb{F}_3[C_2 \times C_2]$、$\mathbb{F}_2[S_3]$和$\mathbb{F}_3[S_3]$的层。
:::

::: exercise exr:jrad-lean {level=2 lean=true}
在 Mathlib 中，`IsNilpotent x`指出 $x^m = 0$对某个 $m$成立。当 $x$是幂零元时，证明 $1 - x$是单位，如同@prop:jrad-unit-criterion的第一部分所述。

```lean
example {R : Type*} [Ring R] {x : R} (hx : IsNilpotent x) : IsUnit (1 - x) := by
  sorry
```
:::
