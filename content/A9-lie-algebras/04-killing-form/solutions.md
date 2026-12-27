---
title: 答案与解法
---

## 自查

::: answer chk:kill-opening
1. $\operatorname{ad} e$发送$f \mapsto h$、$h \mapsto -2e$和$e \mapsto 0$。所以$(\operatorname{ad} e)^2$将$f$发送给$-2e$和$e$，并将$h$发送给$0$。其一个非零元素是$-2$，位于第$e$行和第$f$列。对角线是$0$。
2. $\kappa(e + f, e + f) = 2\kappa(e, f) = 8$ 和 $\kappa(e - f, e - f) = -2\kappa(e, f) = -8$。
3. 在基$x$、$y$、$\operatorname{ad} x = \operatorname{diag}(0, 1)$下，$\operatorname{ad} y$把$x \mapsto -y$映到$y \mapsto 0$。所以$\kappa(x, x) = 1$，且$\kappa(x, y) = \kappa(y, y) = 0$。矩阵为$\operatorname{diag}(1, 0)$。
:::

::: answer chk:kill-trace-forms
1. 映射$x_V$和$y_V$都是数，所以它们可交换，且$[x, y]_V = x_Vy_V - y_Vx_V = 0$。因此对每个$z \in [L, L]$有$z_V = 0$。
2. 对于$z \in Z(L)$，$\operatorname{ad} z = 0$。所以$\kappa(z, y) = 0$对所有$y$成立。
3. 是的。如果$U \supseteq [L, L]$，那么$[L, U] \subseteq [L, L] \subseteq U$。在$\mathfrak{b}_2$中，$[L, L] = kE_{12}$。因此，$E_{11}$与$E_{12}$的张成空间是一个理想，且它不是$\operatorname{rad} \kappa$，因为$\kappa(E_{11}, E_{11}) = 1$。
:::

::: answer chk:kill-computing
1. $h^2 = E_{11} + E_{22}$，所以$\kappa(h, h) = 2n \cdot 2 = 4n$。
2. 当$n \equiv 4$模$5$时，存在$2n + 2 = 0$∈$\mathbb{F}_5$。对于其他$n$，该形式不是$0$：对于$x = E_{11} - E_{n+1,n+1}$，$\operatorname{tr}(x^2) = 2$。
3. 设$x_1 = x$，$x_2 = y$。唯一的非零$c_{1a}^b$是$c_{12}^2 = 1$。因此，和只有一个非零项，即$c_{12}^2c_{12}^2 = 1$。
:::

::: answer chk:kill-solvability
1. $E = 2\mathbb{Q} = \mathbb{Q}$，而$f$由任一有理数$f(2)$确定。对于$f(2) = 1$，$y = \operatorname{diag}(1, -1)$。
2. 不，因为$\operatorname{tr}(E_{11}^2) = 1$。这没有矛盾：$[L, L] = 0$，而该命题只讨论$x \in [L, L]$。
3. 设$h = E_{11} - E_{22} = [E_{12}, E_{21}]$。则$h \in [L, L]$且$\kappa(h, h) = 4n \neq 0$。由@prop:kill-solvable-converse，$\mathfrak{sl}_n$不可解。
:::

::: answer chk:kill-semisimplicity
1. $\kappa(t, t) = 1 + 1 = 2$。$u$与$v$的张成空间是阿贝尔理想，因此由@lem:kill-abelian-ideal知，它包含在$\operatorname{rad} \kappa$中。秩为$1$，所以$L$不是半单的。
2. 对于$z \in Z(L)$，$\operatorname{ad} z = 0$，所以$z \in \operatorname{rad} \kappa = 0$。
3. 是的，它的核是 $Z(L) = 0$。
:::

::: answer chk:kill-simple-ideals
1. 设$I$为维数$3$的理想。由@lem:kill-split知，$I$是半单的。它的每个单理想维数至少为$3$，所以$I$是单的。对$I^{\perp}$也一样，它也有维数$3$。所以$L$有两个单理想和$2^2 = 4$个理想。
2. 唯一的理想是$0$和$L$。另外，$L$不是阿贝尔的，否则$\operatorname{Rad} L = L \neq 0$。所以$L$是单的。
3. $\varphi$的核是$0$或$L$。如果它是$0$，则$L$同构于$K$的一个子代数，因此可解。但$\operatorname{Rad} L = 0 \neq L$。所以核是$L$。
:::

::: answer chk:kill-derivations
1. $\operatorname{ad} h$的矩阵是$\operatorname{diag}(2, 0, -2)$。设$D$是对角导子。由@thm:kill-derivations-inner，$D = \operatorname{ad} x$，且$[x, h] = Dh$是$h$的倍数。对于$x = \alpha e + \beta h + \gamma f$，$[x, h] = -2\alpha e + 2\gamma f$，所以$\alpha = \gamma = 0$。因此$D = \beta \operatorname{ad} h = \beta \operatorname{diag}(2, 0, -2)$。
2. $D = \operatorname{ad} x$，其中$x \in L = [L, L]$。所以$D$是交换子$[\operatorname{ad} u, \operatorname{ad} v]$的和，而它们的迹为$0$。
3. $k^2$的每个线性映射都是导子，因为所有括号都是$0$。唯一的内导子是$0$。所以恒等映射就是一个例子。
:::

::: answer chk:kill-real-forms
1. 这两个因子都是理想，且彼此正交，所以符号相加：$(0, 3) + (2, 1) = (2, 4)$。
2. 都不行。$\mathfrak{sl}_2(\mathbb{C})$在$\mathbb{R}$上的符号是$(3, 3)$。$\mathfrak{so}_4$的是$(0, 6)$，$\mathfrak{sl}_2(\mathbb{R}) \times \mathfrak{sl}_2(\mathbb{R})$的是$(4, 2)$。
3. 一个正项，没有负项，且有两个零，因为$\kappa(x, x) = (x_{11} - x_{22})^2$。
:::

## 练习题

::: solution exr:kill-b2
由@ex:kill-b2的括号关系，
$$ \operatorname{ad} E_{11} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \operatorname{ad} E_{22} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -1 \end{bmatrix}, \qquad \operatorname{ad} E_{12} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -1 & 1 & 0 \end{bmatrix} . $$
两个乘积的迹分别是$\kappa(E_{11}, E_{11}) = \kappa(E_{22}, E_{22}) = 1$和$\kappa(E_{11}, E_{22}) = -1$。与$\operatorname{ad} E_{12}$的乘积对角线为零。这与$\kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22})$一致。$\kappa$的根是平面$x_{11} = x_{22}$。但$\mathfrak{b}_2$可解，所以$\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$，两者不相等。
:::

::: solution exr:kill-heisenberg
1. 设$L^i$为下中心列，且$L^c = 0$。则对每个$x$，$\operatorname{ad} x$把$L^i$映入$L^{i+1}$。所以$\operatorname{ad} x \operatorname{ad} y$把$L^i$映入$L^{i+2}$，且它是幂零的。它的迹是$0$。
2. $u$与$v$的张成空间是阿贝尔理想，所以由@lem:kill-abelian-ideal知，它位于$\operatorname{rad} \kappa$中。映射$\operatorname{ad} t$是$\operatorname{diag}(0, 1, i)$，所以$\kappa(t, t) = 1 + i^2 = 0$。因此$\kappa = 0$。但$\operatorname{ad} t$有特征值$1$，所以它不是幂零的；由@thm:nsol-engel知，$L$也不是幂零的。
:::

::: solution exr:kill-so3
映射$\operatorname{ad} u \operatorname{ad} v$把$w$映到$u \times (v \times w) = v(u \cdot w) - w(u \cdot v)$。映射$w \mapsto v(u \cdot w)$的矩阵是$(v_iu_j)$，迹为$u \cdot v$。映射$w \mapsto w(u \cdot v)$是维数$3$的空间上的数乘，迹为$3\, u \cdot v$。所以$\kappa(u, v) = -2\, u \cdot v$。该矩阵是$-2I$，行列式为$-8$。
:::

::: solution exr:kill-invariant
设$x$和$z$是基向量，满足$[h, x] = \lambda x$和$[h, z] = \mu z$。由@eq:kill-skew取$y = h$，得$(\lambda + \mu)(x, z) = 0$。数$\lambda$和$\mu$在$2$、$0$、$-2$之中。所以基上的所有值都是$0$，可能除了$(e, f)$、$(f, e)$和$(h, h)$。现在
$$ (h, h) = ([e, f], h) = (e, [f, h]) = 2(e, f), \qquad (h, h) = -([f, e], h) = -(f, [e, h]) = 2(f, e) . $$
所以$(f, e) = (e, f)$和$(h, h) = 2(e, f)$。形式$\kappa$有$\kappa(e, f) = \kappa(f, e) = 4$和$\kappa(h, h) = 8$。所以$(\ ,\ ) = c\kappa$，其中$c = \tfrac14(e, f)$。对于$k^2$的迹形式，$\operatorname{tr}(ef) = 1$，且$c = \tfrac14$。
:::

::: solution exr:kill-perp
1. 我们有$x \in [L, L]^{\perp}$，当且仅当对所有$y$和$z$，$([x, y], z) = (x, [y, z]) = 0$。该形式非退化，所以这当且仅当对所有$y$，$[x, y] = 0$。即$x \in Z(L)$。形式$\operatorname{tr}(xy)$在$\mathfrak{gl}_n$上非退化，因为$\operatorname{tr}(xE_{ji}) = x_{ij}$。在特征$0$下，$[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$。如果$x \in \mathfrak{sl}_n^{\perp}$，则对$i \neq j$，$x_{ij} = \operatorname{tr}(xE_{ji}) = 0$，且$x_{ii} - x_{jj} = \operatorname{tr}(x(E_{ii} - E_{jj})) = 0$。所以$x \in kI$。反过来，$\operatorname{tr}(cIy) = c\operatorname{tr} y = 0$在$\mathfrak{sl}_n$上。所以$\mathfrak{sl}_n^{\perp} = kI$，这就是中心。
2. 对于$x = \alpha e + \beta h + \gamma f$，$\kappa(x, h) = 8\beta$，$\kappa(x, e) = 4\gamma$。所以$U^{\perp} = \mathbb{C}e$。它不是理想，因为$[f, e] = -h$。这与@prop:kill-perp-ideal不矛盾，因为$U$不是理想。
:::

::: solution exr:kill-sl-n
1. 设$x = \operatorname{diag}(a_1, \dots, a_n)$，其中$\sum_i a_i = 0$。在$\mathfrak{gl}_n$上，$[x, E_{ij}] = (a_i - a_j)E_{ij}$。在$\mathfrak{sl}_n$上，对$i \neq j$，$E_{ij}$有特征值$a_i - a_j$，而对角矩阵有特征值$0$。所以
$$ \kappa(x, x) = \sum_{i,j}(a_i - a_j)^2 = 2n\sum_i a_i^2 - 2\Bigl(\sum_i a_i\Bigr)^2 = 2n\operatorname{tr}(x^2) . $$
2. 对于有不同特征值的矩阵$x$，它是$gx'g^{-1}$，其中$x'$为对角矩阵。用$g$作共轭是$\mathfrak{sl}_n$的自同构，所以$\operatorname{ad} x$与$\operatorname{ad} x'$共轭，且$\kappa(x, x) = \kappa(x', x')$。又$\operatorname{tr}(x^2) = \operatorname{tr}(x'^2)$。所以多项式$q(x) = \kappa(x, x) - 2n\operatorname{tr}(x^2)$在特征多项式的判别式$\Delta(x)$不为$0$处均为$0$。因此在$\mathfrak{sl}_n$的每一点，$q\Delta = 0$，所以$q\Delta$是零多项式。由于$\Delta \neq 0$（某个迹为$0$的对角矩阵$x$有互异元素），$q = 0$。两种形式都是对称的，且$\kappa(x, y) = \tfrac12(\kappa(x + y, x + y) - \kappa(x, x) - \kappa(y, y))$。所以对所有$x$和$y$，$\kappa(x, y) = 2n\operatorname{tr}(xy)$。
:::

::: solution exr:kill-gl-n
由@prop:kill-sl-n，$\kappa(x, y) = 2\operatorname{tr}((nx - (\operatorname{tr} x)I)y)$。形式$\operatorname{tr}(xy)$在$\mathfrak{gl}_n$上非退化。在特征$2$下，$\kappa = 0$，且根为$\mathfrak{gl}_n$。在其他情形下，$x \in \operatorname{rad} \kappa$当且仅当$nx = (\operatorname{tr} x)I$。如果$n \neq 0$在$k$中，则$x$是数量矩阵，且每个$x = cI$都满足$ncI = (nc)I$。所以根为$kI$。这涵盖了特征$0$，以及不整除$n$的奇数$p$。如果奇素数$p$整除$n$，则条件是$\operatorname{tr} x = 0$，且根为$\mathfrak{sl}_n$。

$\mathfrak{sl}_n$与$kI$的维数之和为$n^2$。所以和是直和且等于$\mathfrak{gl}_n$，当且仅当$I \notin \mathfrak{sl}_n$，即$n \neq 0$在$k$中成立。这对每个不整除$n$的特征都成立，对$p = 2$也成立。
:::

::: solution exr:kill-real-forms
1. 这里$\kappa(x, x) = 2n\operatorname{tr}(x^2)$。对于对称的$x \neq 0$，$\operatorname{tr}(x^2) = \sum_{i,j} x_{ij}^2 > 0$。对于反对称的$x \neq 0$，$\operatorname{tr}(x^2) = -\sum_{i,j} x_{ij}^2 < 0$。如果$x$对称而$y$反对称，则$\operatorname{tr}(xy) = \operatorname{tr}((xy)^{\mathsf T}) = \operatorname{tr}(y^{\mathsf T}x^{\mathsf T}) = -\operatorname{tr}(yx)$，所以$\operatorname{tr}(xy) = 0$。每个矩阵都是一个对称矩阵与一个反对称矩阵之和，且后者的迹为$0$。所以$\mathfrak{sl}_n(\mathbb{R})$是迹为$0$的对称矩阵与反对称矩阵的正交和。维数分别为$\tfrac12n(n + 1) - 1$和$\tfrac12n(n - 1)$。
2. 在$\mathfrak{sl}_2(\mathbb{R})$中，$h$与$e$的张成空间是子代数，因为$[h, e] = 2e$。在带叉积的$\mathfrak{so}_3 = \mathbb{R}^3$中，设$u$和$v$是平面$U$的一组基。则$u \times v \neq 0$与$U$正交，所以它不在$U$中。所以$U$不是子代数。
:::

::: solution exr:kill-affine
写出 $x = (a, v)$ 和 $y = (b, w)$。然后 $[x, y] = (ab - ba, aw - bv)$。所以 $V = \{(0, v)\}$ 是一个理想，且 $\operatorname{ad} x$ 在 $V$ 上的作用为 $a$，在 $L/V \cong \mathfrak{sl}_2$ 上的作用为 $\operatorname{ad} a$。在扩展了 $V$ 的一个基的 $L$ 的基底下，$\operatorname{ad} x \operatorname{ad} y$ 的矩阵有两个对角块，其迹分别为 $\operatorname{tr}(ab)$ 和 $4\operatorname{tr}(ab)$。所以 $\kappa(x, y) = 5\operatorname{tr}(ab)$。

形式$\operatorname{tr}(ab)$在$\mathfrak{sl}_2$上是非退化的，因此$\operatorname{rad} \kappa = V$，维数为$2$。理想$V$是阿贝尔的，所以$V \subseteq \operatorname{Rad} L$。$\operatorname{Rad} L$在$L/V \cong \mathfrak{sl}_2$中的像是一个可解理想，因此它是$0$。所以$\operatorname{Rad} L = V$。

由于$[\mathfrak{sl}_2, \mathfrak{sl}_2] = \mathfrak{sl}_2$，$[L, L]$包含所有$(a, 0)$。并且$[h, E_{13}] = E_{13}$、$[h, E_{23}] = -E_{23}$。所以$[L, L] = L$。
:::

::: solution exr:kill-compute-sl3
程序返回矩阵@fig:kill-gram-sl3。该包的测试`TestSL3Gram`将每个元素与$6\operatorname{tr}(xy)$比较，并检验行列式。所有元素均为$0$或$\pm 6$或$12$，因此它们在模$2$和模$3$下是$0$，且秩为$0$。在模$5$下，行列式为$-3 \cdot 6^8 \equiv -3 \neq 0$，因此秩为$8$。
:::

::: solution exr:kill-lean
```lean
import Mathlib

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L]
    (h : ∀ x : L, ∀ y ∈ LieAlgebra.derivedSeries K L 1, killingForm K L x y = 0) :
    LieAlgebra.IsSolvable L := by
  exact LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero h
```

程序从`h`的类型中找出域$K$。形式的第一分量遍历$L$，第二分量遍历$[L, L]$。该形式是对称的，因此这是@cor:kill-solvable-killing的假设。
:::

::: solution exr:kill-char-two
由@prop:kill-sl-n，$\kappa(x, y) = 6\operatorname{tr}(xy) = 0$。设$I$是$\mathfrak{sl}_3$的一个阿贝尔理想，且假设$x \in I$和$x \neq 0$。对于$y \in \mathfrak{sl}_3$，$[x, y] \in I$，因此$[x, [x, y]] = 0$。在特征$2$时，
$$ [x, [x, y]] = x^2y - 2xyx + yx^2 = x^2y - yx^2 = [x^2, y] . $$
所以$x^2$与每一个$E_{ij}$、$i \neq j$可交换。这些生成所有矩阵，因为$E_{ii} = E_{ij}E_{ji}$。因此$x^2 = cI_3$对某个$c \in K$成立。

在代数闭包上，令$c = b^2$。则$(x - b)^2 = x^2 - b^2 = 0$，所以$b$是$x$的唯一特征值，且$\operatorname{tr} x = 3b = b$。但$\operatorname{tr} x = 0$。因此$b = 0$且$x^2 = 0$。

一个$3 \times 3$矩阵$x \neq 0$满足$x^2 = 0$，其秩为$1$，且对$K$上的可逆$g$有$x = gE_{12}g^{-1}$。用$g^{-1}$共轭是$\mathfrak{sl}_3$的自同构。它把$I$映成阿贝尔理想$I'$，该理想包含$E_{12}$。于是$I'$也包含$z = [E_{21}, E_{12}] = E_{22} - E_{11}$。把上述论证用于$I'$和$z$，得$z^2 = 0$。但$z^2 = E_{11} + E_{22} \neq 0$。这是矛盾。所以$\mathfrak{sl}_3$没有非零阿贝尔理想，由@prop:nsol-no-abelian知它是半单的。
:::

::: solution exr:kill-trace-lemma
1. 如前所述，$x = s + n$，其中$s = \operatorname{diag}(a_1, \dots, a_m)$。对$y = \operatorname{diag}(\overline{a_1}, \dots, \overline{a_m})$，有$[y, E_{ij}] = (\overline{a_i} - \overline{a_j})E_{ij}$，且$\overline{a_i} - \overline{a_j} = \overline{a_i - a_j}$只依赖于$a_i - a_j$。因此存在多项式$r$，满足$r(a_i - a_j) = \overline{a_i - a_j}$和$r(0) = 0$，且$\operatorname{ad} y = r(\operatorname{ad} s)$。如同文中的证明，当$x \neq 0$时，$\operatorname{ad} s$是$\operatorname{ad} x$的无常数项多项式。所以$\operatorname{ad} y$把$B$映到$A$中，且$y \in M$。又$y$是$s$的多项式，所以$ny$是幂零的。由假设得$0 = \operatorname{tr}(xy) = \sum_i a_i\overline{a_i} = \sum_i |a_i|^2$。所以每个$a_i$都是$0$，且$x = n$。
2. 选取$V$的一个基。则$A$、$B$和$M$都是$k$上的矩阵空间。设$A'$、$B'$分别为$A$和$B$在$\mathfrak{gl}_m(\mathbb{C})$中的复张成，设$M'$为满足$[z, B'] \subseteq A'$的复$z$空间。条件$[z, B] \subseteq A$是系数在$k$中的齐次线性方程组：取$k$上的线性函数，它们在$A$上为零，作用于与$B$的一个基的括号上。同样的方程在$\mathbb{C}$上定义$M'$。消元得到解在$k$上的一组基，它也是$\mathbb{C}$上的基。所以$M'$是$M$的复张成。若$x \in M$对某个$\operatorname{tr}(xy) = 0$和所有$y \in M$成立，则它对所有$y \in M'$成立。由$\mathbb{C}$上的引理，$x$幂零。
:::

::: solution exr:kill-simple-ideals
空间$S$是理想，所以由@lem:kill-split得$L = S \oplus S^{\perp}$和$S \cap S^{\perp} = 0$。假设$S^{\perp} \neq 0$。设$J$为$L$中维数最小的非零理想，且包含于$S^{\perp}$。由@lem:kill-split，$J$的每个理想都是$L$的理想，所以$J$只有理想$0$和$J$。由@prop:nsol-no-abelian，它不是阿贝尔的。所以$J$是单理想，且$J \subseteq S$。于是$J \subseteq S \cap S^{\perp} = 0$，矛盾。所以$S^{\perp} = 0$且$S = L$。

设$S_1, \dots, S_r$为互不相同的单理想。对$i \neq j$，$S_i \cap S_j$是$S_i$的理想，也是$S_j$的理想。若它不为$0$，则它与二者都相等，这不可能。所以$[S_i, S_j] \subseteq S_i \cap S_j = 0$。令$x \in S_1 \cap (S_2 + \dots + S_r)$。则$[x, S_1] = 0$，因为$x$是$S_2, \dots, S_r$中元素之和。所以$x$属于$S_1$的中心，这中心是$S_1$的理想且不为$S_1$，所以它是$0$。把$S_1$换成每个$S_i$也都一样。所以和是直和，且单理想只有有限多个。关于唯一性，这里的$L_i$就是全部单理想。$\kappa(L_i, L_j) = 0$这一结论如同文中那样推出。
:::

::: solution exr:kill-classical
1. 我们有$M_{12}^2 = -E_{11} - E_{22}$，所以$\operatorname{tr}(M_{12}^2) = -2$。由矩阵单位的乘法，对$j \ge 3$有$[M_{12}, M_{1j}] = M_{2j}$和$[M_{12}, M_{2j}] = -M_{1j}$。又对$a, b \ge 3$有$[M_{12}, M_{ab}] = 0$，且$[M_{12}, M_{12}] = 0$。所以$(\operatorname{ad} M_{12})^2$在$2(n - 2)$个向量$M_{1j}$、$M_{2j}$上为$-1$，在其余向量上为$0$。它的迹为$-2(n - 2)$。

   设$\{a, b\} \neq \{c, d\}$。则某个下标只属于两个集合中的一个，不妨设为$a$。令$g$为对角矩阵，在第$a$位取$-1$，其余位置取$1$。映射$x \mapsto gxg^{-1}$是$\mathfrak{so}_n$的自同构，因为$g$是正交的。它把$M_{ab}$映成$-M_{ab}$，把$M_{cd}$映成$M_{cd}$。自同构保持$\kappa$（@prop:kill-iso），所以$\kappa(M_{ab}, M_{cd}) = -\kappa(M_{ab}, M_{cd}) = 0$。同理$\operatorname{tr}(M_{ab}M_{cd}) = 0$。置换矩阵也是正交的。用置换矩阵共轭可把$M_{12}$映成任意的$M_{ab}$，所以$\kappa(M_{ab}, M_{ab}) = -2(n - 2)$且$\operatorname{tr}(M_{ab}^2) = -2$。因此$\kappa$与$(n - 2)\operatorname{tr}(xy)$在一个基上相等。
2. $\mathfrak{sp}_{2n}$的元素在上方各行为块$a$、$b$，在下方各行为块$c$、$-a^{\mathsf T}$，其中$b$和$c$对称。所以$\operatorname{ad} x$对每对$(i, j)$有特征值$t_i - t_j$，来自$a$；对$i \le j$，有特征值$t_i + t_j$和$-(t_i + t_j)$，来自$b$和$c$。设$P = \sum_i t_i^2$和$Q = (\sum_i t_i)^2$。则
$$ \sum_{i,j}(t_i - t_j)^2 = 2nP - 2Q, \qquad 2\sum_{i \le j}(t_i + t_j)^2 = \sum_{i,j}(t_i + t_j)^2 + \sum_i(2t_i)^2 = 2nP + 2Q + 4P . $$
和是 $\kappa(x, x) = (4n + 4)P$。由于 $\operatorname{tr}(x^2) = 2P$，因此是 $(2n + 2)\operatorname{tr}(x^2)$，如命题第2部分所述。
:::

::: solution exr:kill-derivations-inner
1. 映射$x \mapsto \operatorname{tr}(D \operatorname{ad} x)$是$L$上的线性函数。由于$\kappa$非退化，它是某个$d \in L$的$\kappa(d, \cdot)$。于是对所有$x$有$\operatorname{tr}(E \operatorname{ad} x) = \operatorname{tr}(D \operatorname{ad} x) - \kappa(d, x) = 0$。映射$E$是导子，所以由@eq:kill-der-ad得$\operatorname{ad}(Ex) = [E, \operatorname{ad} x]$。$\mathfrak{gl}(L)$上的形式$\operatorname{tr}(ab)$是不变的，且
$$ \kappa(Ex, y) = \operatorname{tr}([E, \operatorname{ad} x]\operatorname{ad} y) = \operatorname{tr}(E[\operatorname{ad} x, \operatorname{ad} y]) = \operatorname{tr}(E \operatorname{ad}[x, y]) = 0 . $$
所以 $Ex = 0$ 对所有 $x$ 成立，因为 $\kappa$ 是非退化的。因此 $D = \operatorname{ad} d$。
2. 映射$\operatorname{ad} m$将理想$L$送入$L$，且它是$L$的导数。由第1部分可知，存在$x \in L$，对所有$y \in L$均有$[m, y] = [x, y]$。因此$m - x \in C$，且$M = L + C$。此外$L \cap C = Z(L) = 0$。空间$C$是$M$的理想，由雅可比恒等式可知：对$c \in C$、$m \in M$和$y \in L$，有$[[m, c], y] = [m, [c, y]] - [c, [m, y]] = 0$。
:::

::: solution exr:kill-char-poly
1. 设 $p_j(x) = \operatorname{tr}((\operatorname{ad} x)^j)$。由牛顿恒等式可知，每个 $c_i$都是关于 $p_1, \dots, p_i$的有理系数多项式。因此只需证明 $p_j$是不变量。令 $a = \operatorname{ad} x$和 $b = \operatorname{ad} y$。则有 $\operatorname{ad}(x + s[y, x]) = a + s[b, a]$。由乘积法则及 $\operatorname{tr}(uv) = \operatorname{tr}(vu)$，函数 $\operatorname{tr}((a + s[b, a])^j)$在 $s = 0$处的导数为
$$ j\operatorname{tr}(a^{j-1}[b, a]) = j\operatorname{tr}(a^{j-1}ba) - j\operatorname{tr}(a^{j-1}ab) = j\operatorname{tr}(a^jb) - j\operatorname{tr}(a^jb) = 0 . $$
设$\operatorname{ad} x$的特征值为$\lambda_i$，且$c_2 = \sum_{i<j}\lambda_i\lambda_j = \tfrac12(p_1^2 - p_2)$、$p_2(x) = \kappa(x, x)$。若$L = [L, L]$，则$\operatorname{ad} x$是交换子之和，所以$p_1 = 0$和$c_2(x) = -\tfrac12\kappa(x, x)$。
2. 首先令 $x = \operatorname{diag}(a_1, a_2, a_3)$。矩阵 $\operatorname{ad} x$ 的特征值为 $0$ 两次，且为 $\pm(a_i - a_j)$ 对应 $i < j$。令 $u_1, u_2, u_3$ 为三个平方 $(a_i - a_j)^2$。则 $\det(T - \operatorname{ad} x) = T^2(T^2 - u_1)(T^2 - u_2)(T^2 - u_3)$，且
$$ c_2 = -(u_1 + u_2 + u_3), \qquad c_4 = u_1u_2 + u_1u_3 + u_2u_3, \qquad c_6 = -u_1u_2u_3 . $$
这里 $a_1 + a_2 + a_3 = 0$ 和 $p = a_1a_2 + a_1a_3 + a_2a_3$。所以 $\sum_i a_i^2 = -2p$，和 $u_1 + u_2 + u_3 = 2\sum_i a_i^2 - 2p = -6p$。这得到 $c_2 = 6p$。乘积 $u_1u_2u_3$ 是 $T^3 + pT - q$ 的判别式 $-4p^3 - 27q^2$，所以 $c_6 = 4p^3 + 27q^2$。

   对于$c_4$，设$l$为第三个下标。则$(a_i - a_j)^2 = (a_i + a_j)^2 - 4a_ia_j = a_l^2 - 4a_ia_j$，且$a_ia_j = p - a_l(a_i + a_j) = p + a_l^2$。所以平方是$-3a_l^2 - 4p$。两个数乘积之和$-3a_l^2 - 4p$是$9\sum_{l<m}a_l^2a_m^2 + 24p\sum_l a_l^2 + 48p^2$。结合$\sum_{l<m}a_l^2a_m^2 = p^2 - 2a_1a_2a_3(a_1 + a_2 + a_3) = p^2$，得$9p^2 - 48p^2 + 48p^2 = 9p^2$。

   三个方程的两边在共轭运算下不变，因此对所有具有不同特征值的$x$成立。它们是多项式，因此对所有$x \in \mathfrak{sl}_3$也成立，如同解@exr:kill-sl-n所示。

   假设$F(c_2, c_6) = 0$在$\mathfrak{sl}_3$上对多项式$F$成立，该多项式有两个变量。每一对$(p, q) \in \mathbb{C}^2$都属于某个$x \in \mathfrak{sl}_3$，例如$T^3 + pT - q$的伴随矩阵。对于给定的复数$r$和$s$，取$p = r/6$和$q$满足$27q^2 = s - 4p^3$。因此，对所有$r$和$s$有$F(r, s) = 0$，且$F = 0$。
:::

::: solution exr:kill-cartan-thesis
1. 放入 $J = I \cap I^{\perp}$。它是由 @prop:kill-perp-ideal生成的理想。设 $x, y \in J$和$z \in L$。则 $\kappa([x, y], z) = \kappa(x, [y, z]) = 0$，因为 $x \in I^{\perp}$和$[y, z] \in I$。所以 $[x, y] \in \operatorname{rad} \kappa = 0$，且 $J$是阿贝尔群。由 @lem:kill-abelian-ideal得 $J \subseteq \operatorname{rad} \kappa = 0$。
2. 对$\dim L$进行归纳。设$I$是$L$中一个非零理想，且其维数最小。由第1部分及维数公式、$L = I \oplus I^{\perp}$和$[I, I^{\perp}] \subseteq I \cap I^{\perp} = 0$可知。因此，$I$中的每一个理想都是$L$的理想，同样的结论也适用于$I^{\perp}$。由@lem:kill-abelian-ideal知，理想$I$不是阿贝尔的。所以$I$是单理想。若$I^{\perp} \neq 0$，其李形式是$\kappa$在@prop:kill-ideal-restriction上的限制。它是非退化的，因为$L$是$I$与$I^{\perp}$的正交和。由归纳法知，$I^{\perp}$是若干单理想的直和，而这些理想都是$L$的理想。
3. 在第4.6节中，假设是$\operatorname{Rad} L = 0$。存在$I \cap I^{\perp}$，其李形式为$0$，而@cor:kill-solvable-killing需要特征$0$，使其可解。$\kappa$的非退化性也来自卡坦准则。在假设$\kappa$非退化的情况下，只需进行一次括号运算即可，域的具体性质无关紧要。代价是更强的假设：由@exr:kill-char-two可知，在特征$2$下，半单代数可能具有$\kappa = 0$。
:::
