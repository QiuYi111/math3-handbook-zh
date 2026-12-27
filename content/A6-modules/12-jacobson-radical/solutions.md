---
title: 答案与解法
---

## 自我检测

::: answer chk:jrad-radical
1. 最大理想是 $(2)$ 和 $(3)$，所以 $J(\mathbb{Z}/12) = (2) \cap (3) = (6) = \{0, 6\}$。
2. 代入 $x = -12$。将 $x^2 = 144 = 0$ 代入 $\mathbb{Z}/72$，得 $(1 - x)^{-1} = 1 + x = -11 = 61$。验证：$13 \cdot 61 = 793 = 11 \cdot 72 + 1$。
3. 取 $r = 1$。则 $1 - r \cdot 3 = -2$不是$\mathbb{Z}$的单位。
:::

::: answer chk:jrad-examples
1. 最大理想是 $(3)$ 和 $(5)$，所以 $J = (15)$。然后 $15^2 = 225 = 5 \cdot 45$，所以 $J^2 = 0$ 和 $m = 2$。
2. $J$是严格上三角矩阵，维数为$3$；$J^2 = kE_{13}$的维数为$1$。
3. 这里$10 = 5 \cdot 2$，所以$q = 5$，$m = 2$和$J = (g^2 - 1)$。由@prop:jrad-group-algebra可知有五层$J^i/J^{i+1}$，每层维度为$2$，且$\dim J = 8$。
:::

::: answer chk:jrad-nakayama
1. 是的。$J(\mathbb{Z}/9) = (3)$，模 $3$ 下的像为 $(0, 1)$ 和 $(1, 0)$，是 $\mathbb{F}_3^2$ 的一组基。由 @cor:jrad-lift-generators 可知它们生成。
2. 不对。这个环是局部环，其极大理想为$\mathfrak{m} = 3\mathbb{Z}_{(3)}$，且$R/\mathfrak{m}R = \mathbb{F}_3$的维数为$1$。因此，最小生成集只有一个元素，例如$\{2\}$，因为$2$是单位。
3. $x^3 = x \cdot x^2$，所以理想是 $(x^2)$，且 $\{x^2\}$ 是一个极小生成集。
:::

::: answer chk:jrad-artinian
1. $J = (6)$、$J^2 = (36)$和$6^3 = 216 = 3 \cdot 72$，所以$k = 3$。简单模是$\mathbb{Z}/2$和$\mathbb{Z}/3$，每个极大理想对应一个。
2. $L_1$是恒等变换，其迹为$3 = 0$。$L_g$和$L_{g^2}$对基$1, g, g^2$进行置换，且无不动点，因此它们的迹为$0$。因此每个$\operatorname{tr}(L_{ax})$都是$0$，而$J$的维数为$2$。第二部分不成立，因为$\operatorname{char} k = 3$。
:::

::: answer chk:jrad-hopkins
1. $R/J = \mathbb{Z}/6$的长度是$2$，$J/J^2 = (6)/(36)$有$6$个元素，长度为$2$，$J^2 = \{0, 36\}$的长度是$1$。所以$\ell = 5$是$72 = 2^3 \cdot 3^2$的质因数个数。
2. 各层的维度是$2, 2, 2$，简单模的维度是$1$，因为$R/J \cong \mathbb{F}_3[C_2] \cong \mathbb{F}_3 \times \mathbb{F}_3$。所以长度是$6$。
3. 不对，它不是诺特模（@prop:flen-prufer），而有限长度的模是诺特模。
:::

::: answer chk:jrad-idempotents
1. 这里$n = 3^2 - 3 = 6$，且$n^2 = 0$在$\mathbb{Z}/36$中，所以一步就够了：$3 \cdot 9 - 2 \cdot 27 = -27 = 9$。检验：$81 = 9$，$9 \equiv 3 \pmod 6$。
2. $a^2 = E_{11} + E_{12}$，所以$a$是幂等元。$T_2(k)a = k(E_{11} + E_{12})$，它不等于$kE_{11} = T_2(k)E_{11}$。它们是同构的：$y \mapsto ya$和$z \mapsto zE_{11}$是互逆映射，因为$aE_{11} = E_{11}$和$E_{11}a = a$。
3. 它们是$9\mathbb{Z}/72 \cong \mathbb{Z}/8$，顶部为$\mathbb{Z}/2$，以及$64\mathbb{Z}/72 = 8\mathbb{Z}/72 \cong \mathbb{Z}/9$，顶部为$\mathbb{Z}/3$。
:::

## 练习题

::: solution exr:jrad-z360
1. $360 = 2^3 \cdot 3^2 \cdot 5$，所以极大理想是$(2)$、$(3)$、$(5)$和$J = (30)$，共有$360/30 = 12$个元素。$J^2 = (900) = (180) \neq 0$，因为$\gcd(900, 360) = 180$。$30^3 = 27000 = 75 \cdot 360$，所以$J^3 = 0$和$m = 3$。
2. $R/J \cong \mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$，由@thm:rcrt-crt得出。
:::

::: solution exr:jrad-kx3
1. 唯一的极大理想是 $(x)$，所以 $J = (x)$、$J^2 = (x^2)$ 和 $J^3 = 0$。
2. $x^3 - x = x(x - 1)(x + 1)$。如果$\operatorname{char} k \neq 2$，三个根互不相同，所以由@thm:rcrt-crt和$J = 0$得$R \cong k^3$。如果$\operatorname{char} k = 2$，则$x^3 - x = x(x + 1)^2$，极大理想是$(x)$和$(x + 1)$，且$J = (x^2 + x)$。于是$J^2 = (x^2(x + 1)^2) = 0$，且$R/J \cong k \times k$。
:::

::: solution exr:jrad-one-minus
1. $x^2 = 3E_{13}$和$x^3 = 0$，所以
$$ (1 - x)^{-1} = 1 + x + x^2 = \begin{bmatrix} 1 & 1 & 5 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix} . $$
$(1 - x)(1 + x + x^2)$的第一行是$(1, 1 - 1, 5 - 3 - 2) = (1, 0, 0)$，第二行是$(0, 1, 3 - 3) = (0, 1, 0)$，第三行是$(0, 0, 1)$。
2. $u + x = u(1 + u^{-1}x)$。由于$u^{-1}$和$x$可交换，当$m$足够大时，$(u^{-1}x)^m = u^{-m}x^m = 0$。由@prop:jrad-unit-criterion，$1 + u^{-1}x$是单位，$u + x$也是单位。
3. $u + x = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$的行列式为$0$。这里$ux = -E_{22}$和$xu = -E_{11}$，因此$u$和$x$不交换。
:::

::: solution exr:jrad-which
对$\mathbb{Q}[x]$：若$f \in J$，则由@thm:jrad-characterizations的条件4（取$r = -x$），$1 + xf$是单位。单位是非零常数，所以$xf$是常数，$f = 0$。同样的论证适用于$\mathbb{Z}[x]$，它的单位是$\pm 1$。所以两个根都是$0$。在$k[[x]] \times k$中，极大理想是$(x) \times k$和$k[[x]] \times 0$，所以$J = (x) \times 0$。由@thm:artw-matrix-simple，$M_2(\mathbb{F}_2)$是单的，且$J \neq R$，所以$J = 0$。
:::

::: solution exr:jrad-product
1. 对于$R \times S$上的简单模，它被$0 \times S$或$R \times 0$零化，因为$(1, 0)$和$(0, 1)$是中心幂等元，它们的和是$1$。所以简单模是$R$上的简单模和$S$上的简单模，再由@thm:jrad-characterizations的条件2，$J(R \times S) = J(R) \times J(S)$。
2. $J(\mathbb{Z}/8) = (2)$和$J(\mathbb{Z}/9) = (3)$。$(2) \times (3)$中的元素对与模$72$中被$2$和$3$整除的类对应，所以$J(\mathbb{Z}/72) = (6)$。
:::

::: solution exr:jrad-matrix
1. 设$A \in M_n(J(R))$。$1 - A$的角元$1 - a_{11}$是单位，所以经行、列变换，$1 - A$化为块矩阵，角元为$1 - a_{11}$，下方块为$1 - A'$。$A'$的元素是$a_{ij} + a_{i1}(1 - a_{11})^{-1}a_{1j}$，它们属于$J(R)$。由归纳法，$1 - A$是单位。对每个$Y$，$YA \in M_n(J(R))$，所以$1 - YA$是单位，且$A \in J(M_n(R))$。反之，设$X \in J(M_n(R))$，并设$x = x_{ij}$是它的一个元素。则$xE_{11} = E_{1i}XE_{j1}$属于理想$J(M_n(R))$。对$r \in R$，$1 - (rE_{11})(xE_{11}) = \operatorname{diag}(1 - rx, 1, \dots, 1)$是单位。它的逆的角元为$v$，满足$v(1 - rx) = (1 - rx)v = 1$。所以$x \in J(R)$。
2. $J(M_2(\mathbb{Z}/4)) = M_2(2\mathbb{Z}/4)$和$J(M_2(k[[x]])) = M_2(xk[[x]])$。
:::

::: solution exr:jrad-semilocal-fractions
1. $a/b$是单位，当且仅当$\gcd(a, 6) = 1$。所以非单位是$2R \cup 3R$。设$I$是理想，且$a \in I \setminus 2R$，$a' \in I \setminus 3R$。若$I$是真理想，则$a \in 3R$，$a' \in 2R$。通分后，$a + a'$的分子与$6$互素，所以$a + a' \in I$是单位。因此真理想包含在$2R$或$3R$中。它们是极大理想，因为$R/2R \cong \mathbb{Z}/2$，$R/3R \cong \mathbb{Z}/3$。所以$J(R) = 2R \cap 3R = 6R$。映射$\mathbb{Z} \to R/6R$是满射，因为$b$模$6$可逆，其核为$6\mathbb{Z}$，所以$R/J(R) \cong \mathbb{Z}/6$。
2. $2$和$3$不是单位元，而$2 + 3 = 5$是。因此，非单位元不构成一个理想。$J(\mathbb{Z}) = 0$，而$J(R) \cap \mathbb{Z} = 6\mathbb{Z}$，所以子环的根不必是$J(R) \cap \mathbb{Z}$。
:::

::: solution exr:jrad-kxy
1. $\mathfrak{m}/\mathfrak{m}^2$在$k$上有基$x$、$y$，所以由@prop:jrad-minimal-generators，每个极小生成集都有$2$个元素。主理想只有一个生成元。
2. $x + y^2 \equiv x$和$y + x^3 \equiv y$模$\mathfrak{m}^2$，所以它们的像构成一组基。由@cor:jrad-lift-generators，它们生成$\mathfrak{m}$。
3. 它不是最小的，因为$x$和$y$已经生成。$x$、$y$、$x + y$中任取两个，它们在$\mathfrak{m}/\mathfrak{m}^2$中的像都线性无关，所以每个含两个元素的子集都生成$\mathfrak{m}$。
:::

::: solution exr:jrad-nakayama-fails
1. 设$J^k = 0$。若$JM = M$，则$J^2 M = J(JM) = JM = M$，由归纳法，对每个$i \geq 1$，$J^i M = M$。所以$M = J^k M = 0$。若$R$是左阿廷环，则由@thm:jrad-artinian-nilpotent，$J$是幂零的。
2. 设$\mathfrak{m}$是极大左理想，且$M = R/\mathfrak{m}$是单模，由一个元素生成。$IM$是子模，所以它是$0$或$M$。它不是$M$，因为$M \neq 0$。所以$I \subseteq \operatorname{Ann}(M) \subseteq \mathfrak{m}$。由于$\mathfrak{m}$是任意的，$I \subseteq J(R)$。
:::

::: solution exr:jrad-lift-z
1. 对$5$：$n = 20$和$n^2 = 0$在$\mathbb{Z}/100$中，所以一步得到$3 \cdot 25 - 2 \cdot 125 = -175 = 25$。对$6$：$3 \cdot 36 - 2 \cdot 216 = -324 = 76$。于是$25 \cdot 76 = 1900 = 0$，$25 + 76 = 1$。由于$25 \equiv 1 \pmod 4$，$25 \equiv 0 \pmod{25}$，提升后的$25$是$\mathbb{Z}/4$的单位元，$76$是$\mathbb{Z}/25$的单位元。
2. $n = 20$、$n^2 = 400 \neq 0$和$n^4 = 0$在$\mathbb{Z}/1000$中，所以至多两步。它们分别是$5 \mapsto -175 = 825$和$825 \mapsto 3 \cdot 625 - 2 \cdot 625 = 625$，因为$825^2 = 825^3 = 625$。第一步不够：$825^2 - 825 = 800$。
:::

::: solution exr:jrad-klein
1. $R' \cong \mathbb{F}_2[a, b]/(a^2, b^2)$，因为$a^2 = 1 + g^2 = 0$，$b^2 = 0$。设$\mathfrak{m}$是$a$、$b$、$ab$的张成空间。则$\mathfrak{m}^2 = \mathbb{F}_2 ab$，$\mathfrak{m}^3 = 0$，所以由@prop:jrad-nil-in-radical得$\mathfrak{m} \subseteq J(R')$。又$R'/\mathfrak{m} \cong \mathbb{F}_2$是域，所以$\mathfrak{m}$是极大理想，$J(R') = \mathfrak{m}$，且$R'$是局部环。
2. $R \cong \mathbb{F}_2[s]/(s^4)$，其中$s = g + 1$，它的理想是$(s^i)$（对$0 \leq i \leq 4$）。共$5$个理想。在$R'$中，非零的$x = \alpha a + \beta b + \gamma ab$有$ax = \beta ab$，且$bx = \alpha ab$，所以每个非零理想都包含$ab$。理想是$0$、$\mathbb{F}_2 ab$，对应于$\mathfrak{m}/\mathfrak{m}^2 \cong \mathbb{F}_2^2$中三条直线$\mathbb{F}_2 v$的三个理想$\mathbb{F}_2 v + \mathbb{F}_2 ab$，然后$\mathfrak{m}$和$R'$。共$7$个理想，所以$R \not\cong R'$。
:::

::: solution exr:jrad-commutative-artinian
1. $J = J(R)$是幂零的（@thm:jrad-artinian-nilpotent），且$R/J \cong k_1 \times \dots \times k_r$，其中域为$k_i$（@thm:jrad-semisimple-quotient，@thm:artw-commutative）。由@prop:jrad-lift-orthogonal，$k_i$的单位提升为完备正交幂等元$e_i$，且$R \cong Re_1 \times \dots \times Re_r$。$Re_i$的极大理想是素理想，所以包含幂零理想$Je_i$。由于$Re_i/Je_i \cong k_i$是域，$Je_i$是唯一的极大理想，所以$Re_i$是局部环。
2. 极大理想是$(x)$和$(x - 1)$，所以$J = (x^2 - x)$，且$x$是模$J$的幂等元。这里$n = x^2 - x$满足$n^2 = x^2(x - 1)^2 = 0$，所以一步就够。由于$x^3 = x^2$在$R$中，这一步得到$e = 3x^2 - 2x^3 = x^2$。于是$e \equiv 0 \pmod{x^2}$，$e \equiv 1 \pmod{x - 1}$，所以$R \cong R(1 - e) \times Re \cong k[x]/(x^2) \times k$。
:::

::: solution exr:jrad-lift-conjugate
1. 设 $d = e - f$。则 $d^2 = e - 2ef + f$ 且 $d^3 = d^2 d = e - f = d$。所以 $d(1 - d^2) = 0$。由于 $d \in N$ 是幂零元，$1 - d^2$ 是单位，且 $d = 0$。
2. $u = 1 - bE_{12}$的逆是$1 + bE_{12}$，且有$uE_{11}u^{-1} = E_{11}(1 + bE_{12}) = E_{11} + bE_{12}$，因为$E_{12}E_{11} = 0$。
3. $eu = ef = uf$，因为$e(1 - e) = 0$，$(1 - f)f = 0$。模$J(R)$，$u \equiv e^2 + (1 - e)^2 = 1$，所以由@prop:jrad-unit-criterion，$u$是单位。于是$y \mapsto yu$把$Re$映到$Rf$，因为$yeu = yuf$，其逆为$z \mapsto zu^{-1}$，因为$fu^{-1} = u^{-1}e$。
:::

::: solution exr:jrad-triangular-ring
1. 设$I$为所讨论的集合，$\pi : T_2(R) \to R \times R$是映射到对角线的环映射。则$I = \pi^{-1}(J(R) \times J(R))$是理想。对于$X \in I$，$1 - X$是上三角矩阵，且对角线元素为$u$$v$，因此是单位元，其逆为$\begin{bmatrix} u^{-1} & -u^{-1}wv^{-1} \\ 0 & v^{-1} \end{bmatrix}$，其中$w$是$1 - X$的右下角元素。由于$I$是理想，故对每个$Y$有$YX \in I$，所以$1 - YX$是单位元。因此$I \subseteq J(T_2(R))$由@thm:jrad-characterizations的条件4得出。反之，$\pi$是满射，因此将$J(T_2(R))$映射到$J(R \times R) = J(R) \times J(R)$，由@prop:jrad-quotient和@exr:jrad-product可知。
2. $J(T_2(\mathbb{Z})) = \mathbb{Z}E_{12}$，作为$J(\mathbb{Z}) = 0$。$J(T_2(\mathbb{Z}/4))$是对角线位于$2\mathbb{Z}/4$的矩阵集合。$\begin{bmatrix} 2a & b \\ 0 & 2c \end{bmatrix}$与$\begin{bmatrix} 2a' & b' \\ 0 & 2c' \end{bmatrix}$的乘积是$2(ab' + bc')E_{12}$，所以$J^2 = (2\mathbb{Z}/4)E_{12} \neq 0$。然后$J^3 = J^2 J = 0$，所以$m = 3$。
:::

::: solution exr:jrad-jacobson1945
1. $(x \circ y) \circ z$与$x \circ (y \circ z)$都等于$x + y + z - xy - xz - yz + xyz$，且$x \circ 0 = 0 \circ x = x$成立。又有$(1 - x)(1 - y) = 1 - x - y + xy = 1 - x \circ y$。
2. 当且仅当$y \circ x = 0$时，$(1 - y)(1 - x) = 1$成立。因此，$x$是左准则元当且仅当$1 - x$有左逆，此时该左逆为$1 - y$。根据@thm:jrad-characterizations的条件3，$J(R)$是由左准则元构成的左理想。若$L$是这样的左理想且$x \in L$，则每个$rx \in L$都有左逆，因而$1 - rx$有左逆，且$x \in J(R)$成立。
3. $y \circ x = 0$表示$y(x - 1) = x$。由于$\gcd(x, x - 1) = 1$，这需要$x - 1 = \pm 1$，因此$x \in \{0, 2\}$，伴随着$y = x$。$2\mathbb{Z}$的一个非零理想是一个群$2m\mathbb{Z}$，它是无限的，所以$\{0, 2\}$内的最大理想是$0$。
:::

::: solution exr:jrad-hopkins1939
1. 每一个乘积都是$0$，因此每个子群都是左理想。由@prop:flen-prufer可知，左理想满足降链条件，但不满足升链条件。若$e$是$1$，则对每个$a$都有$a = ea = 0$。
2. $R'$是结合的，因为三个元素的任一乘积都具有形式$(mnl, \ \dots)$，其中第二项为$mnc + mlb + nla$。单位元是$(1, 0)$。$N = 0 \times \mathbb{Z}(p^\infty)$满足$(m, a)(0, b) = (0, mb)$和$N^2 = 0$。$\mathbb{Z}(p^\infty)$的每个子群对倍数运算封闭，因此$0 \times H_0 \subset 0 \times H_1 \subset \cdots$是不终止的左理想链。左理想$2^j\mathbb{Z} \times \mathbb{Z}(p^\infty)$构成无限下降的链。
3. 由@thm:jrad-hopkins-levitzki可知，$R$是左诺特环。若$I$的每一个子群都是左理想，则$I$中的群$H_k$将构成一个不终止的左理想的递增链。
:::

::: solution exr:jrad-compute
1. 在 $\mathbb{F}_2$ 上，对于 $n = 1, \dots, 12$：$[1]$，$[1, 1]$，$[3]$，$[1, 1, 1, 1]$，$[5]$，$[3, 3]$，$[7]$，八个 $1$，$[9]$，$[5, 5]$，$[11]$，$[3, 3, 3, 3]$。在 $\mathbb{F}_3$ 上，对于 $n = 1, \dots, 7$：$[1]$，$[2]$，$[1, 1, 1]$，$[4]$，$[5]$，$[2, 2, 2]$，$[7]$。在 $\mathbb{F}_5$ 上，对于 $n = 1, \dots, 5$：$[1]$，$[2]$，$[3]$，$[4]$，五个 $1$。每个列表中的 $q$ 项等于 $m$，正如 @prop:jrad-group-algebra 所说。
2. 两层表示$q = 2$，所以$n \equiv 2 \pmod 4$：$n = 2, 6, 10$。
3. $[1, 2, 1]$对于$\mathbb{F}_2[C_2 \times C_2]$，$[4]$对于$\mathbb{F}_3[C_2 \times C_2]$，$[5, 1]$对于$\mathbb{F}_2[S_3]$，以及$[2, 2, 2]$对于$\mathbb{F}_3[S_3]$。列表$[4]$表示$J = 0$，因为$3$不能整除$4$。
:::

::: solution exr:jrad-lean
Mathlib 中有如下结论：`IsNilpotent.isUnit_one_sub`，对任意环成立。

```lean
example {R : Type*} [Ring R] {x : R} (hx : IsNilpotent x) : IsUnit (1 - x) :=
  hx.isUnit_one_sub
```
:::
