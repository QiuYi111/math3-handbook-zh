---
title: 答案与解法
---

## 自我检测

::: answer chk:dual-functionals
1. $x_1 - 2x_3$和$0$是泛函。$x_1 x_2$不是，因为把向量加倍，它的值会变成4倍。$x_2 + 1$不是，因为它在零向量处的值为1。
2. $\varphi(x, y) = 3x - y$，所以 $\varphi(2, 5) = 6 - 5 = 1$。核是直线 $3x - y = 0$，由 $(1, 3)$张成。
3. 对于$p = a + bx + cx^2$，其值为$(a + b + c) + b = a + 2b + c$，所以该行是$(1, 2, 1)$。
:::

::: answer chk:dual-basis
1. 以$b_1, b_2$为列的矩阵是$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$，其逆矩阵为$\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}$。它的各行给出$\varphi_1 = x - y$和$\varphi_2 = y$。
2. $\varphi_1(v) = 2$和$\varphi_2(v) = 3$。事实上，$2(1, 0) + 3(1, 1) = (5, 3)$。
3. 由@eq:dual-expansions，$\varphi = 2\varphi_1 + 0 \varphi_2 - \varphi_3 = 2\varphi_1 - \varphi_3$。
:::

::: answer chk:dual-double-dual
1. $\operatorname{ev}_v(\varphi) = \varphi(1, 2) = 3 - 2 = 1$.
2. 证明使用了$\dim V^{**} = \dim V$，它来自@thm:dual-basis。对于$F[x]$，坐标泛函并不张成$V^{*}$：泛函$p \mapsto p(1)$，即所有系数之和，不是这些泛函的有限线性组合。因此，维数计算不成立；由@prop:dual-double-dual-infinite可知，结论也不成立。
3. 是的：$(\operatorname{ev}_v + \operatorname{ev}_w)(\varphi) = \varphi(v) + \varphi(w) = \varphi(v + w)$。它说明$E$保持和，是$E$线性性质的一半。
:::

::: answer chk:dual-annihilators
1. $W$的维数为2，因此$W^0$的维数为1。泛函$x - 2y + z$在$W$上为零，所以它是$W^0$的一组基。
2. 这两个向量线性无关，所以$\dim W = 2$和$\dim W^0 = 4 - 2 = 2$。一组基是$x_1 - x_3$，$x_2 - x_4$。
3. $\{0\}^0 = V^{*}$，因为每个泛函在 0 处都为零，且 $V^0 = \{0\}$。该公式表示为 $0 + n = n$ 和 $n + 0 = n$。
:::

::: answer chk:dual-map
1. $T'(\psi)(x, y) = (2x - y) + (x + 3y) = 3x + 2y$.
2. 兰兰的映射$x \mapsto Ax$从$F^5$到$F^3$，因此对偶映射从$(F^3)^{*}$到$(F^5)^{*}$。由@thm:dual-map-matrix可知，它的矩阵是$5 \times 3$矩阵$A^{\mathsf T}$。
3. 对每个$\psi$，都有$T'(\psi) = \psi \circ 0 = 0$，因此$T' = 0$。
:::

::: answer chk:dual-rank
1. 由秩-零度定理，秩为$6 - 3 = 3$，因此行空间的维数是3。矩阵$A^{\mathsf T}$是一个$6 \times 4$矩阵，秩为3，所以它的零空间维数是$4 - 3 = 1$。
2. 矩阵的零空间由$(1, -1, 1)$张成。由@thm:dual-map-rank可知，各行的线性组合就是那些在该空间上为零的泛函。由于$x - y$在$(1, -1, 1)$处取值为$1 + 1 = 2$，它不是各行向量的线性组合。
3. 由@eq:dual-kernel，$\ker T' = (\operatorname{im} T)^0 = W^0 = \{0\}$。
:::

::: answer chk:dual-interpolation
1. $l_0 = 1 - x$和$l_1 = x$。由于$p(0) = 3$和$p(1) = 8$，$p = 3 l_0 + 8 l_1$。
2. 由@eq:dual-lagrange-expansions可知，系数为$l_0(2) = -1$和$l_1(2) = 2$，因此$p(2) = -p(0) + 2p(1)$。对于$p = 3 + 5x$，两边均为13。
3. $w_0 = \int_0^1 (1 - x) \, dx = \frac12$和$w_1 = \int_0^1 x \, dx = \frac12$。这就是单区间上的梯形法则。
:::

## 练习题

::: solution exr:dual-basis-r2
以$b_1, b_2$为列的矩阵$B$的行列式为$4 - 6 = -2$，并且
$$ B^{-1} = \begin{pmatrix} -2 & \frac32 \\ 1 & -\frac12 \end{pmatrix} . $$
所以$\varphi_1 = -2x + \frac32 y$和$\varphi_2 = x - \frac12 y$。各值为$\varphi_1(b_1) = -2 + 3 = 1$、$\varphi_1(b_2) = -6 + 6 = 0$、$\varphi_2(b_1) = 1 - 1 = 0$和$\varphi_2(b_2) = 3 - 2 = 1$。$(5, 6)$的坐标是$\varphi_1(5, 6) = -1$和$\varphi_2(5, 6) = 2$，确实有$-(1, 2) + 2(3, 4) = (5, 6)$。
:::

::: solution exr:dual-basis-r3
对偶基是$\varphi_1 = x - y$，$\varphi_2 = y - z$，$\varphi_3 = z$。例如，$\varphi_2$在三个向量上的取值分别为0，1，0。泛函$x + y + z$在基上的取值为1，2，3，因此由@eq:dual-expansions可知它是$\varphi_1 + 2\varphi_2 + 3\varphi_3$。展开后为$x - y + 2y - 2z + 3z = x + y + z$。
:::

::: solution exr:dual-annihilator-compute
1. 泛函$ax + by + cz$在$(1, 2, 3)$上为零，当且仅当$a + 2b + 3c = 0$。方程组的一组基解是$(-2, 1, 0)$、$(-3, 0, 1)$，所以$L^0$的基是$-2x + y$、$-3x + z$。
2. 泛函$x + y + z$在平面上为零，而平面的零化子的维数是$3 - 2 = 1$。因此$x + y + z$构成一组基。
3. 两种情形下都有$1 + 2 = 3$和$2 + 1 = 3$。
:::

::: solution exr:dual-functionals-polys
设$p = a + bx + cx^2$。

1. 一个泛函：$p(2) = a + 2b + 4c$，其行为$(1, 2, 4)$。
2. 不是泛函：$p = 1$得到1，而$2p$得到4。
3. 一个泛函：$p'(1) = b + 2c$，其行为$(0, 1, 2)$。
4. 一个泛函：$\int_0^1 (ax + bx^2 + cx^3) \, dx = \frac{a}{2} + \frac{b}{3} + \frac{c}{4}$，其行为$(\frac12, \frac13, \frac14)$。
5. 不是泛函：$\deg x = 1$和$\deg 2x = 1$，不是2。
:::

::: solution exr:dual-derivative
1. 对$p = a_0 + a_1 x + a_2 x^2 + a_3 x^3$有$D'(\operatorname{ev}_1)(p) = p'(1) = a_1 + 2a_2 + 3a_3$。所以$D'(\operatorname{ev}_1) = \varphi_1 + 2\varphi_2 + 3\varphi_3$。
2. $D'(\varphi_k)(x^j) = \varphi_k(j x^{j - 1})$，当$j = k + 1$时为$j$，否则为0。所以当$k \le 2$时有$D'(\varphi_k) = (k + 1) \varphi_{k + 1}$，并且$D'(\varphi_3) = 0$。$D'$的矩阵在对角线下方有元素1、2、3。$D$的矩阵在对角线上方有这些元素，所以这两个矩阵互为转置。
3. 像$\varphi_1, 2\varphi_2, 3\varphi_3$中的向量线性无关，所以$D'$的秩为3，并且$\ker D'$由$\varphi_3$张成。另一方面，$\operatorname{im} D = \mathcal{P}_2$，并且$\mathcal{P}_2^0$由$\varphi_3$张成，正如@eq:dual-kernel所述。
:::

::: solution exr:dual-lagrange-nodes
1. 由@eq:dual-lagrange，$l_{-1} = \frac{x(x - 1)}{2}$，$l_0 = 1 - x^2$和$l_1 = \frac{x(x + 1)}{2}$。
2. $p = 2 l_{-1} + l_0 + 4 l_1 = (x^2 - x) + (1 - x^2) + (2x^2 + 2x) = 2x^2 + x + 1$。它在$-1, 0, 1$处的取值分别为2，1，4。
3. 系数是该泛函在$l_i$上的取值。由于$l_{-1}'(0) = -\frac12$、$l_0'(0) = 0$和$l_1'(0) = \frac12$，我们得到$p'(0) = \frac{p(1) - p(-1)}{2}$。这就是中心差商，而且它在$\mathcal{P}_2$上是精确的。
:::

::: solution exr:dual-onto-injective
由@thm:dual-map-rank，得$\operatorname{im} T' = (\ker T)^0$。由@eq:dual-annihilator-dimension，得$\dim (\ker T)^0 = \dim V - \dim \ker T$。因此，$T'$满射到$V^{*}$，其维数为$\dim V$，当且仅当$\dim \ker T = 0$，也就是当$T$为单射时。
:::

::: solution exr:dual-rules
1. 对任意$W^{*}$中的$\psi$和$V$中的$v$，有$(S + T)'(\psi)(v) = \psi(Sv + Tv) = \psi(Sv) + \psi(Tv)$，它等于$(S'\psi + T'\psi)(v)$。同样地，$\psi(cTv) = c \psi(Tv)$给出$(cT)' = cT'$。
2. 第一部分说明$T \mapsto T'$保持和与数乘。
3. 设$T' = 0$。则对所有$\psi$和$v$，有$\psi(Tv) = 0$。由@prop:dual-evaluation-injective应用于$W$，每个$Tv$都为0，因此$T = 0$。在有限维情形下，两个空间的维数都是$\dim V \cdot \dim W$，所以该映射是同构。在各组基下，它是$A \mapsto A^{\mathsf T}$，由@thm:dual-map-matrix可知。
:::

::: solution exr:dual-quadrature-compute
程序给出权重$\frac38, \frac98, \frac98, \frac38$。例如$l_0 = -\frac16 (x - 1)(x - 2)(x - 3)$的积分是$-\frac16 \cdot (-\frac94) = \frac38$。这是三次八分之一规则。在$x^3$上，该规则给出$\frac{9 + 72 + 81}{8} = \frac{81}{4}$，即$\int_0^3 x^3 \, dx$。在$x^4$上，它给出$\frac{9 + 144 + 243}{8} = \frac{99}{2}$，而积分是$\frac{243}{5}$。误差是$\frac{9}{10}$。
:::

::: solution exr:dual-lean
```lean
import Mathlib

open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

example {ι : Type*} [DecidableEq ι] [Finite ι] (b : Basis ι K V) (i j : ι) :
    b.dualBasis i (b j) = if j = i then 1 else 0 :=
  b.dualBasis_apply_self i j

example (f : V →ₗ[K] W) (ψ : Dual K W) (v : V) :
    f.dualMap ψ v = ψ (f v) :=
  rfl

example [FiniteDimensional K V] (U : Subspace K V) :
    finrank K U + finrank K U.dualAnnihilator = finrank K V :=
  U.finrank_add_finrank_dualAnnihilator_eq
```
第一个命题是@eq:dual-delta。第二个是双线性映射的定义，因此`rfl`证明了它。第三个是@eq:dual-annihilator-dimension。
:::

::: solution exr:dual-annihilator-basis-proof
对于$j > k$，函数$\varphi_j$在$b_1, \dots, b_k$上为零，因此它在其张成空间$W$上也为零，并且属于$W^0$。$\varphi_j$是线性无关的，因为它们是$V^{*}$的一个基的一部分。它们张成$W^0$：若$\psi$属于$W^0$，则由@eq:dual-expansions得$\psi = \sum_i \psi(b_i) \varphi_i$，且对任意$i \le k$有$\psi(b_i) = 0$。所以$\dim W^0 = n - k$。
:::

::: solution exr:dual-trace-form
对于矩阵$A$，令$\tau_A(X) = \operatorname{tr}(AX)$。每个$\tau_A$都是一个函数，而$A \mapsto \tau_A$是线性的。矩阵$A E_{ji}$的第$(r, s)$个元素在$s = i$时为$a_{rj}$，否则为0，因此$\tau_A(E_{ji}) = a_{ij}$。故$\tau_A = 0$仅当$A = 0$成立。$F^{n \times n}$及其对偶空间维数均为$n^2$，所以$A \mapsto \tau_A$是同构。

现在让 $f$ 满足 $f(XY) = f(YX)$，并写出 $f = \tau_A$。则 $\operatorname{tr}(AXY) = \operatorname{tr}(AYX) = \operatorname{tr}(XAY)$，所以 $\tau_{AX - XA}(Y) = 0$ 对所有 $Y$ 成立。因此 $AX = XA$ 对每一个 $X$ 成立。当 $X = E_{ij}$ 对 $i \neq j$ 成立时，条目 $(i, j)$ 给出 $a_{ii} = a_{jj}$，而条目 $(k, j)$ 对 $k \neq i$ 给出 $a_{ki} = 0$。所以 $A = cI$ 且 $f = c \operatorname{tr}$。
:::

::: solution exr:dual-gauss-two-point
1. 在1上精确性得到$w_0 + w_1 = 2$。在$x$上精确性得到$s(w_1 - w_0) = 0$，因此$w_0 = w_1 = 1$。
2. 两边都是线性的，因此该公式在$\mathcal{P}_3$上精确成立，当且仅当它在$1, x, x^2, x^3$上精确成立。在$x^3$上，由于函数是奇函数且节点关于原点对称，两边均为0。在$x^2$上，该公式给出$2s^2$，而积分值为$\frac23$。所以$s^2 = \frac13$。
3. 四次多项式$q = (x - t_0)^2 (x - t_1)^2$在两个节点处为零，因此该法则给出0。但$q \ge 0$，且$q$在节点之外为正，所以$\int_{-1}^{1} q > 0$。
:::

::: solution exr:dual-intersection-annihilator
一个在$W_1$上为零的函数在$W_1 \cap W_2$上也为零，因此$W_1^0 \subseteq (W_1 \cap W_2)^0$。同样的结论适用于$W_2$，且子空间包含其两个子空间的和。所以$W_1^0 + W_2^0 \subseteq (W_1 \cap W_2)^0$。设$n = \dim V$和$d_i = \dim W_i$。由第一个公式及@eq:dual-annihilator-dimension，
$$ \dim(W_1^0 + W_2^0) = (n - d_1) + (n - d_2) - \big(n - \dim(W_1 + W_2)\big) = n - \dim(W_1 \cap W_2) , $$
其中最后一步使用了$\dim(W_1 + W_2) = d_1 + d_2 - \dim(W_1 \cap W_2)$。这即是$\dim (W_1 \cap W_2)^0$，因此包含关系是等式。
:::

::: solution exr:dual-span-criterion
若$\varphi = \sum_i c_i \varphi_i$，则$\varphi$为零，其中所有$\varphi_i$均为零。反之，$\Phi$的核是$\ker \varphi_1 \cap \dots \cap \ker \varphi_m$，所以$\ker \Phi \subseteq \ker \varphi$。在$\operatorname{im} \Phi$上定义$\lambda$为$\lambda(\Phi(v)) = \varphi(v)$。此定义成立：若$\Phi(v) = \Phi(w)$，则$v - w$属于$\ker \Phi$，所以$\varphi(v) = \varphi(w)$。它具有线性性质。将$\operatorname{im} \Phi$的一个基扩充为$F^m$的一个基，并令$\lambda$在新向量上为零。则$\lambda$是$F^m$上的一个泛函，所以$\lambda(y) = \sum_i c_i y_i$。因此$\varphi(v) = \lambda(\Phi(v)) = \sum_i c_i \varphi_i(v)$。
:::

::: solution exr:dual-erdos-kaplansky
1. 限制$\psi \mapsto \psi|_B$是线性的。它是单射的，因为线性映射由其在基上的取值唯一确定。它是满射的，依据@thm:fld-free-on-basis，因为任何定义在$B$上的函数都可以延拓为一个线性映射。
2. 每个向量都是基$B$的有限子集$S$的线性组合。由于$B$是无限的，有限子集共有$|B|$个，每个有限子集最多给出$\max(|F|, \aleph_0)$个向量。因此$|V| \le |B| \cdot \max(|F|, \aleph_0) = \max(|F|, |B|)$。反过来，$V$包含$B$，又包含某个基向量的倍数$cb$，所以$|V| \ge \max(|F|, |B|)$。
3. 设$a_1, \dots, a_k$互不相同，且设$\sum_j c_j u_{a_j} = 0$。前$k$个坐标构成一个线性方程组，其矩阵是$a_j$的范德蒙德矩阵。该矩阵可逆，因此所有$c_j = 0$成立。故得$\dim F^B \ge |F|$。单位序列也相互独立，所以$F^B$具有无限维。由第2部分知$|F^B| = \max(|F|, \dim F^B) = \dim F^B$。但$|F^B| = |F|^{\aleph_0}$，所以$\dim V^{*} = \dim F^B = |F|^{\aleph_0} \ge 2^{\aleph_0} > \aleph_0 = \dim V$。
:::

::: solution exr:dual-trace-form-field
1. 兰兰将$c = a + b\sqrt 2$作用于$1$得到$a + b\sqrt 2$，并将$\sqrt 2$作用于$2b + a\sqrt 2$。其矩阵为$\begin{pmatrix} a & 2b \\ b & a \end{pmatrix}$，迹为$2a$。
2. 对于$c = u + v\sqrt 2$和$x = a + b\sqrt 2$，乘积$cx$具有有理部分$ua + 2vb$，所以$\operatorname{Tr}(cx) = 2ua + 4vb$。映射$c \mapsto \operatorname{Tr}(c \, \cdot)$从$K$到其对偶空间是线性的。它是单射的：如果$\operatorname{Tr}(cx) = 0$对所有$x$成立，则$x = 1$得出$u = 0$，而$x = \sqrt 2$得出$v = 0$。两个空间的维数都是2，因此它是同构的。对于函数$a + b\sqrt 2 \mapsto b$，我们需要$2u = 0$和$4v = 1$，所以$c = \frac{\sqrt 2}{4}$。
3. 乘以$s$在基$1, s$下的矩阵是$\begin{pmatrix} 0 & t \\ 1 & 0 \end{pmatrix}$，其迹为0。乘以$a$在$F$中的迹是$2a = 0$，因为$2 = 0$在$F$中成立。所以$\operatorname{Tr}$在$K$上为零，且$x \mapsto \operatorname{Tr}(cx)$对每一个$c$都为零。$K$的非零线性泛函都不是这种形式。出现这种情况的域称为不可分扩张。
:::
