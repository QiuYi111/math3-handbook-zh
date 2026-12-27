---
title: 答案与解法
---

## 自我检测

::: answer chk:gliea-opening
1. $R_x(\pi)$和$R_y(\pi)$是矩阵$(1, -1, -1)$和$(-1, 1, -1)$。它们可交换，且每个矩阵都是其自身的逆。因此$P(\pi) = I$。该公式给出$4\arcsin 1 = 2\pi$，即一圈旋转，也等于$I$。
2. $\sin^2 30^\circ = \frac14$，而 $4\arcsin\frac14 = 57.9^\circ$。
3. 我们需要$\sin^2\frac t2 \le \sin 0.25^\circ = 0.004363$，因此有$\sin\frac t2 \le 0.06606$，于是$t \le 7.57^\circ$。
:::

::: answer chk:gliea-classical
1. $A^{\mathsf{T}}A = I$指出$\sum_k a_{kj}^2 = 1$，且复数的平方可以相互抵消。例如$\cosh^2 t + (-i\sinh t)^2 = 1$对所有$t$成立。
2. $X \in \mathbb{H}$，即$\bar X = -X$，所以 $X = xi + yj + zk$。这个$X$乘以@eq:gliea-quaternionic得到的复矩阵，是迹为$0$的斜埃尔米特矩阵，也就是$\mathfrak{su}(2)$。
3. $SU(2, 1)$有$m = 3$，所以维数是$8$。$Sp(4, \mathbb{R})$有$n = 2$，所以维数是$10$。
:::

::: answer chk:gliea-components
1. 两个。由@prop:gliea-connected可知$SO(3)$是连通的，而行列式为$-1$的矩阵构成陪集$-SO(3)$。只有$SO(3)$包含$I$，所以它就是所求的子群。
2. $\mathbb{R}^\times$不连通。开子群包含恒等分量，而此处它等于恒等分量。
3. 没有。有限子群是离散的，因此由@prop:gliea-components的第3部分可知，它位于$Z(G) = \{e\}$中。
:::

::: answer chk:gliea-functor
1. 核是 $2\pi\mathbb{Z}$，维数为 $0$。秩是 $1$，且 $1 - 1 = 0$。
2. 不能。由@prop:gliea-constant-rank的第3部分可知，其微分将是一个从$3$维空间到$2$维空间的单射线性映射。
3. $\mathbb{R}^2$ 和 $\mathbb{R} \times U(1)$。
:::

::: answer chk:gliea-semidirect
1. $(b, R)^{-1} = (-R^{-1}b, R^{-1})$，因为 $(b, R)(-R^{-1}b, R^{-1}) = (b - b, I)$。
2. 乘积完全相等，当且仅当对所有的$h$和$n'$都有$\alpha_h(n') = n'$，所以只有在作用平凡时才成立。
3. $\delta(A)b' = Ab'$，所以括号是 $(Ab' - A'b, \, AA' - A'A)$。
:::

::: answer chk:gliea-adjoint
1. 取 $a = e^{tx'}$，并设 $b$ 在 $t = 0$ 处的导数为 $y'$。$(x, ay - bx)$ 的导数为 $(0, x'y - y'x)$。这就是 $\operatorname{ad}(x', y')(x, y)$。再把两个向量的名字对调。
2. $\operatorname{Ad}(\exp X)X = e^{\operatorname{ad}X}X = X + [X, X] + \cdots = X$。此外，$\exp X$ 与 $\exp tX$ 可交换。
3. $SU(2)$是连通的，所以核是中心$\{I, -I\}$（@ex:gliea-center-sun）。
:::

::: answer chk:gliea-complex
1. 不对。它是复子空间，所以$\mathfrak{g} \cap i\mathfrak{g} = \mathfrak{g} \ne 0$，且和不是直和。
2. $i\mathbb{R}$。$\mathbb{C}$中过$0$的每条实直线都是一个实形式，所以这样的实形式有无穷多个。每个都是维数为$1$的阿贝尔李代数，所以在同构意义下只有一个。
3. $\operatorname{Ad}(G)$ 不是有界的。取 $H$，其对角矩阵为 $(1, -1)$，则映射 $\operatorname{Ad}(\exp tH)$ 有特征值 $e^{2t}$。
:::

::: answer chk:gliea-computing
1. 这个形式是 $x_1x_1'$。$A$ 保持它，当且仅当 $A$ 的第一行是 $(1, 0)$ 或 $(-1, 0)$。第二行可自由选取，只需最后一个元素不为 $0$。维数为 $2$。
2. $Sp(5)$作用于$\mathbb{R}^{20}$。有$400$个未知量，四种形式给出$4 \cdot 400 = 1600$个方程。
3. 不能。让 $\mathbb{R}$ 通过 $A$ 作用于 $\mathbb{R}^2$，其中对角矩阵取 $(1, \lambda)$，而 $0 < \lambda \le 1$。李代数 $\mathbb{R}^2 \rtimes \mathbb{R}$ 的中心是 $0$，符号差为 $(1, 0)$，因为 $\mathbb{R}$ 的生成元经 $\kappa$ 得到 $1 + \lambda^2$。由 @exr:gliea-bianchi 可知，不同的 $\lambda$ 给出不同的代数。
:::

## 练习题

::: solution exr:gliea-dims
$\dim U(2) = 4$，$\dim SU(4) = 16 - 1 = 15$，$\dim Sp(3) = 3 \cdot 7 = 21$ 和 $\dim SO(7) = 7 \cdot 6/2 = 21$。群 $Sp(3)$ 和 $SO(7)$ 不同构。$Sp(3)$ 包含 $-I \ne I$，并且 $-I$ 位于它的中心。若 $SO(7)$ 的中心元素 $A$ 与 $SO(7)$ 中恰有两个元素为 $-1$ 的对角矩阵可交换。对 $j \ne k$，由 $e_j$ 和 $e_k$ 张成的平面，正是使这样的矩阵为 $-1$ 的空间，所以 $A$ 保持这个平面。两个这样的平面交于 $e_j$ 所在的直线，所以 $A$ 是对角矩阵。它与这些平面内的四分之一转动可交换，所以 $A = \pm I$，再由 $\det A = 1$ 得到 $A = I$。（第十章说明它们的李代数也不同。）
:::

::: solution exr:gliea-plane-motions
由第1.5节，每个等距变换都可写成 $x \mapsto Rx + b$，其中 $R \in O(2)$，所以 $E(2)$ 就是流形 $\mathbb{R}^2 \times O(2)$。圆周 $SO(2)$ 及其陪集 $O(2) \setminus SO(2)$ 都是连通的，并且是开集，所以 $E(2)$ 有两个连通分支 $\mathbb{R}^2 \times SO(2)$ 和 $\mathbb{R}^2 \times (O(2) \setminus SO(2))$。第一个分支由平移和绕任意点的旋转组成。第二个分支由反射和滑移反射组成，它们都是反向的等距变换。
:::

::: solution exr:gliea-affine
设 $X = xv_1 + yv_2$。对 $k \ge 1$，矩阵 $X^k$ 的第一行是 $(x^k, x^{k-1}y)$，第二行是 $0$。因此对 $x \ne 0$，
$$ \exp X = \Big( e^x, \, \frac{e^x - 1}{x} y \Big) , $$
且对 $x = 0$ 有 $\exp X = (1, y)$。由 @ex:gliea-ad-affine，$\operatorname{Ad}(a, b)$ 在基 $v_1, v_2$ 下的矩阵是 $\begin{pmatrix} 1 & 0 \\ -b & a \end{pmatrix}$，$\operatorname{ad} X$ 的矩阵是 $D = \begin{pmatrix} 0 & 0 \\ -y & x \end{pmatrix}$。这里 $D^k$ 的第二行是 $(-x^{k-1}y, x^k)$。当 $x \ne 0$ 时，级数 $e^D$ 的第二行是 $\big( -\frac{e^x - 1}{x}y, e^x \big)$，即 $(-b, a)$。当 $x = 0$ 时，它是 $(-y, 1)$，同样是 $(-b, a)$。
:::

::: solution exr:gliea-centers
*$U(n)$。* 设 $A$ 位于中心。$A$ 与 $SU(n)$ 可交换，因此当 $n \ge 2$ 时，用 @ex:gliea-center-sun 中的论证可得 $A = zI$，此时只要求 $|z| = 1$，没有其他条件。当 $n = 1$ 时，群是阿贝尔群。所以 $Z(U(n)) = \{ zI : |z| = 1 \}$，它是一个圆。

*$SO(4)$。* 对 $SO(7)$ 的论证（见 @exr:gliea-dims）对每个 $n \ge 3$ 都适用，因为由 $e_j, e_k$ 张成的平面与由 $e_j, e_l$ 张成的平面（其中 $l \ne k$）交于 $e_j$ 张成的直线。所以中心元素 $A$ 是 $I$ 或 $-I$。当 $n = 4$ 时，两者的行列式都是 $1$。$SO(4)$ 的中心是 $\{I, -I\}$。
:::

::: solution exr:gliea-gl-components
1. 多项式 $p(z) = \det(I + z(A - I))$ 满足 $p(0) = 1$ 和 $p(1) = \det A \ne 0$。它不是零多项式，所以零点只有有限个。复平面 $\mathbb{C}$ 去掉有限多个点后是道路连通的：从 $0$ 到 $1$ 有无数条圆弧，其中至多有限条经过零点。沿一条从 $0$ 到 $1$ 且避开零点的路径 $z(t)$，$I + z(t)(A - I)$ 是 $GL(n, \mathbb{C})$ 中从 $I$ 到 $A$ 的一条路径。
2. 设 $\det A = d > 0$，并设 $D_s$ 为对角矩阵 $(s, 1, \dots, 1)$。则 $D_{1/d}A \in SL(n, \mathbb{R})$。该群由 @prop:gliea-connected 连通。因此 $A$ 与 $D_d$ 在 $GL(n, \mathbb{R})$ 中相连；$D_d$ 与 $I$ 由 $D_s$ 相连，其中 $s$ 介于 $1$ 与 $d$ 之间。满足 $\det A < 0$ 的矩阵构成陪集 $D_{-1} \cdot \{ \det > 0 \}$。因此这两个集合都是连通的。它们是开集，因为 $\det$ 连续；并且它们互不相交。
:::

::: solution exr:gliea-un-quotient
1. 标量与矩阵可交换，因此$F$是一个同态。设$B \in U(n)$，并选取$z$使$z^n = \det B$成立。则$|z| = 1$、$\det(z^{-1}B) = 1$和$F(z^{-1}B, z) = B$。核为$\{ (z^{-1}I, z) : z \in U(1), \, z^{-n} = 1 \}$。映射$(z^{-1}I, z) \mapsto z$将其映到$n$次单位根，即一个阶为$n$的循环群。
2. 设$D(w)$为对角矩阵$(w, 1, \dots, 1)$。从$U(n)$到$SU(n) \times U(1)$的映射$B \mapsto \big( B \, D(\det B)^{-1}, \det B \big)$是光滑的，且$(A, w) \mapsto A \, D(w)$是它的光滑逆映射。当$n \ge 2$时，它不是同态。
3. $SU(n) \times U(1)$的中心是$\{ (\zeta I, z) : \zeta^n = 1 \}$，是$n \ge 2$个圆的并集。由@exr:gliea-centers可知，$U(n)$的中心是一个圆。同构将诱导中心之间的同胚。
:::

::: solution exr:gliea-o2-normal
对于$m \ge 3$，设$N_m$为由$2\pi/m$的整数倍角旋转组成的群。对于反射$S$和旋转$R$，有$SRS^{-1} = R^{-1}$。因此$N_m$在$O(2)$中是正规子群。它是有限群，所以是离散的。中心中的旋转满足$R = R^{-1}$，所以$R = \pm I$。由于$m \ge 3$，$N_m$包含其他旋转。群$O(2)$不连通，因此不与@prop:gliea-components矛盾。
:::

::: solution exr:gliea-sp-intersection
由@prop:gliea-quaternionic可知，$A \in Sp(n)$说明复矩阵$B$满足$B^*B = I$和$BJ = JB$。对于$v \in \mathbb{C}^{2n}$，有@eq:gliea-j，即$J(v) = -J_n\bar v$。因此，对所有$v$，$BJ = JB$等价于$BJ_n\bar v = J_n\bar B\bar v$，而这就是$BJ_n = J_n\bar B$。对于酉矩阵$B$，有$\bar B = (B^{\mathsf{T}})^{-1}$。所以该条件为$BJ_nB^{\mathsf{T}} = J_n$。这说明$B^{\mathsf{T}} \in Sp(2n, \mathbb{C})$。取两边的逆，并利用$J_n^{-1} = -J_n$，得到$(B^{\mathsf{T}})^{-1}J_nB^{-1} = J_n$，因此$J_n = B^{\mathsf{T}}J_nB$。这些步骤可以反向进行。所以$Sp(n) = U(2n) \cap Sp(2n, \mathbb{C})$。
:::

::: solution exr:gliea-heisenberg
$(x, y, z)$与$(x', y', z')$可交换当且仅当$xy' = x'y$。这对所有$x', y'$成立当且仅当$x = y = 0$。因此，中心是$\{ (0, 0, z) \}$。

$(x, y, z)$的逆是$(-x, -y, -z + xy)$。然后$(x, y, z)(a, b, c)(x, y, z)^{-1}$是
$$ (x + a, \, y + b, \, z + c + xb)(-x, -y, -z + xy) = (a, \, b, \, c + xb - ya) . $$
最后一个分量为 $z + c + xb - z + xy - (x + a)y$。该公式关于 $(a, b, c)$ 是线性的，因此它也是李代数 $\mathbb{R}^3$ 上的 $\operatorname{Ad}(x, y, z)(a, b, c)$。它对所有 $a, b$ 都等于 $(a, b, c)$，当且仅当 $x = y = 0$；而这就是中心。对于 @eq:gliea-ad，取一条曲线 $g(t)$，满足 $g(0) = e$ 和 $g'(0) = (x, y, z)$。$\operatorname{Ad}(g(t))(a, b, c)$ 的导数是 $(0, 0, xb - ya)$。对基向量与 $[x, y] = z$ 取括号，结果相同。
:::

::: solution exr:gliea-ker-ad
$\mathfrak{g} = \mathfrak{so}(2)$是一条直线，由四分之一转$Q$张成。一个旋转$R$与$Q$可交换，因此$\operatorname{Ad}(R) = 1$。对于一个反射$S$，有$SQS^{-1} = Q^{-1} = -Q$，所以$\operatorname{Ad}(S) = -1$。因此$\ker \operatorname{Ad} = SO(2)$。中心不包含任何反射，因为对一个旋转$R \ne \pm I$，有$SRS^{-1} = R^{-1} \ne R$。由相同的公式可知，中心旋转是$\pm I$，且这些旋转与所有矩阵可交换。因此中心是$\{I, -I\}$。

对于$R \in SO(2)$，$C_R$和恒等映射在$e$处有相同的微分。它们只在恒等分支上一致。步骤“由于$G$是连通的，因此它们相等”不成立。
:::

::: solution exr:gliea-dim-two
阿贝尔代数$\mathbb{R}^2$既是$\mathbb{R}^2$的李代数，也是环面$U(1) \times U(1)$的李代数。其中一个是紧的，另一个不是紧的。满足$[x, y] = y$的代数属于由满足$a > 0$的映射$x \mapsto ax + b$组成的群，因为$[v_1, v_2] = v_2$。它是一个半平面，因此连通。
:::

::: solution exr:gliea-aut-heisenberg
设$D$是一个自同构。$\mathfrak{n}_3$的中心由$z$张成，因此$Dz = \lambda z$，其中$\lambda \ne 0$。写出$Dx = ax + cy + ez$和$Dy = bx + dy + fz$。则$[Dx, Dy] = (ad - bc)z$，而这必须等于$D[x, y] = \lambda z$。所以$\lambda = ad - bc$。基的其余括号在两边都是$0$。因此，这些自同构就是矩阵
$$ \begin{pmatrix} a & b & 0 \\ c & d & 0 \\ e & f & ad - bc \end{pmatrix} , \qquad ad - bc \ne 0 . $$
它们构成一个群，它在$GL(3, \mathbb{R})$中是闭的。因此它是一个矩阵李群。作为流形，它是$GL(2, \mathbb{R}) \times \mathbb{R}^2$，维数为$4 + 2 = 6$。由@exr:gliea-gl-components可知，它有两个连通分支。
:::

::: solution exr:gliea-momentum
设$g = (c, \Lambda)$，其中$c \in \mathbb{R}^{1,3}$且$\Lambda \in O(1, 3)$；并设$X$属于平移的理想$V = \mathbb{R}^{1,3}$。由@eq:gliea-conjugation可知，用$(0, \Lambda)$作共轭会把平移$X$变为平移$\Lambda X$。用$(c, I)$作共轭不改变平移。因此$\operatorname{Ad}(g)X = \Lambda X$作用于$V$。设$p$是向量 $(p_0, \dots, p_3)$，表示$\ell$限制到$V$上的行向量。$g \cdot \ell$的行向量是$p' = p\Lambda^{-1}$。

令 $S = I_{1,3}$。练习中的数是 $pSp^{\mathsf{T}}$。由$\Lambda^{\mathsf{T}}S\Lambda = S$可得$\Lambda^{-1} = S\Lambda^{\mathsf{T}}S$，因为$S^2 = I$。因此
$$ \Lambda^{-1}S(\Lambda^{-1})^{\mathsf{T}} = S\Lambda^{\mathsf{T}}S \cdot S \cdot S\Lambda S = S\Lambda^{\mathsf{T}}S\Lambda S = S \cdot S \cdot S = S . $$
于是 $p'S(p')^{\mathsf{T}} = pSp^{\mathsf{T}}$。在物理学中，若取光速为$1$的单位制，这个数就是质量的平方。
:::

::: solution exr:gliea-sl2-real-forms
$\mathfrak{g}$的 Killing 形式$\kappa$是$4\operatorname{tr}(XY)$的限制，并且它在$\mathfrak{g}$上非退化：$\mathfrak{g}$的一组基是$\mathfrak{sl}(2, \mathbb{C})$的复基，形式在其上非退化。

*情形1：存在$X \in \mathfrak{g}$，使$\kappa(X, X) > 0$。* 作为矩阵，$X$的特征值是$\mu, -\mu$，其中$8\mu^2 = \kappa(X, X) > 0$。因此$\mu$是实数；约去一个实因子后，可使$\mu = 1$。把结果记为$H$。在$\mathbb{C}^2$的特征向量基下，它是对角矩阵；在这种基下，$\operatorname{ad} H$在$\mathfrak{sl}(2, \mathbb{C})$上的特征值是$2, 0, -2$。$\operatorname{ad} H$在$\mathfrak{g}$上的矩阵是实矩阵，且特征值相同。因此$\mathfrak{g}$存在非零向量$E, F \ne 0$，满足$[H, E] = 2E$和$[H, F] = -2F$。由雅可比恒等式得$[H, [E, F]] = 0$，所以$[E, F] = cH$，其中$c$是实数。在$\mathfrak{sl}(2, \mathbb{C})$中，向量$E$和$F$是两个矩阵单位的非零倍数，因此$c \ne 0$。把$F$换成$F/c$。于是$H, E, F$的括号关系与$\mathfrak{sl}(2, \mathbb{R})$相同。

*情形2：对所有$X \in \mathfrak{g}$，都有$\kappa(X, X) \le 0$。* 一个非退化且处处不为正的形式是负定的。由@eq:kill-skew可知，在$-\kappa$的一组标准正交基下，每个$\operatorname{ad} X$都是反对称的。因此，$\operatorname{ad}$是从$\mathfrak{g}$到$\mathfrak{so}(3)$的同态。它的核是$\mathfrak{g}$的中心，即$0$，因为中心向量都在$\kappa$的核中。两个代数的维数都是$3$。所以$\mathfrak{g} \cong \mathfrak{so}(3)$。代数$\mathfrak{su}(2)$也属于情形2，因此$\mathfrak{su}(2) \cong \mathfrak{so}(3) \cong \mathfrak{g}$。
:::

::: solution exr:gliea-schur-commuting
*三角形式。* 一族两两可交换的复矩阵有公共特征向量。若它们都是$I$的倍数，则每个向量都是特征向量。否则，族中某个$S$的特征空间不是全空间。由于族中其他矩阵与$S$可交换，这个特征空间在它们作用下不变，于是可以对维数归纳。对公共特征向量张成的商空间重复这一做法。这样，就有一组基使$\mathcal{A}$中的所有矩阵都是上三角矩阵。

*上界。* 我们沿用 [@mirzakhani1998] 的论证。对$n$归纳，证明：由两两可交换的上三角矩阵构成的空间$\mathcal{A}$，其维数至多为$\lfloor n^2/4 \rfloor + 1$。当$n = 1$时，上界是$1$。设$n \ge 2$。对$A \in \mathcal{A}$，令$A'$为去掉第一行和第一列后的块，令$A''$为去掉最后一行和最后一列后的块。对于三角矩阵，$A \mapsto A'$和$A \mapsto A''$与乘法相容，因此由这些块组成的空间$\mathcal{A}'$和$\mathcal{A}''$中的矩阵也两两可交换且为三角矩阵。由归纳假设，它们的维数至多为$k = \lfloor (n-1)^2/4 \rfloor + 1$。

映射$A \mapsto A'$的核$\mathcal{T}$由$\mathcal{A}$中除第一行$t$外其余元素均为$0$的矩阵组成。映射$A \mapsto A''$的核$\mathcal{S}$由除最后一列$s$外其余元素均为$0$的矩阵组成。对于$T \in \mathcal{T}$和$S \in \mathcal{S}$，$TS$在$(1, n)$处的元素为$t \cdot s = \sum_i t_is_i$，其他元素均为$0$。并且$(ST)_{ij} = s_iT_{nj} = 0$，因为当$n \ge 2$时$T$的最后一行是$0$。由$TS = ST$得$t \cdot s = 0$。因此，行向量$t$构成的子空间和列向量$s$构成的子空间是$\mathbb{C}^n$的两个子空间，彼此正交，且$\dim \mathcal{T} + \dim \mathcal{S} \le n$。这两个维数中至少有一个至多为$\lfloor n/2 \rfloor$。对相应映射应用秩公式，得到
$$ \dim \mathcal{A} \le k + \lfloor n/2 \rfloor = \lfloor (n-1)^2/4 \rfloor + \lfloor n/2 \rfloor + 1 = \lfloor n^2/4 \rfloor + 1 . $$
最后一步：当$n = 2m$时，结果是$m(m - 1) + m = m^2$；当$n = 2m + 1$时，结果是$m^2 + m$。

*达到上界。* 令$p = \lfloor n/2 \rfloor$和$q = n - p$。取所有形如$cI + N$的矩阵，其中$N$在右上角有一个任意的$p \times q$块，其余位置为$0$。两个这样的$N$的乘积是$0$。因此，这是一个维数为$pq + 1 = \lfloor n^2/4 \rfloor + 1$的可交换代数。
:::

::: solution exr:gliea-bianchi
*$\dim \mathfrak{g}' = 0$。* $\mathfrak{g}$是阿贝尔的，因此$\mathfrak{g} \cong \mathbb{R}^3$。

*$\dim \mathfrak{g}' = 1$.* 设$\mathfrak{g}' = \mathbb{R}z$和$[x, y] = \beta(x, y)z$，并考虑$\mathfrak{g}$上的斜对称形式$\beta \ne 0$。三维空间中的斜对称形式秩为 2，因此其根——即$\mathfrak{g}$的中心——是一条直线。若$z$在中心内，则取$x, y$使$\beta(x, y) = 1$成立。于是有$[x, y] = z$和$\mathfrak{g} \cong \mathfrak{n}_3$。否则，存在某个$x$，经缩放后满足$[x, z] = z$。$x, z$的张成空间是维数为 2 的非阿贝尔代数。中心$\mathbb{R}c$不在此张成空间内，因为$\beta$在其上非退化。因此，$\mathfrak{g}$是该非阿贝尔代数与$\mathbb{R}$的直积。

*$\dim \mathfrak{g}' = 2$.* 首先，$\mathfrak{g}'$是交换代数。否则它有一组基$u, v$，满足$[u, v] = v$。每个$\operatorname{ad} x$在$\mathfrak{g}'$上限制为导子，而该代数的所有导子的取值都在$\mathbb{R}v$中（@exr:lalg-der-two）。因此，对于第三个基向量$x$，$[x, u]$、$[x, v]$和$[u, v]$都在$\mathbb{R}v$中，于是$\mathfrak{g}'$会是一条直线。现取$x \notin \mathfrak{g}'$。则$\mathfrak{g}' = [x, \mathfrak{g}']$成立，所以$A = \operatorname{ad} x$在$\mathfrak{g}' = \mathbb{R}^2$上的限制可逆。该代数为$\mathbb{R}^2 \rtimes \mathbb{R}$，其中$\delta(1) = A$。反之，每个可逆的$A$都给出这样的代数。$\mathfrak{g}'$的另一组基会共轭$A$。另一种取法$x' = cx + w$满足$c \ne 0$、$w \in \mathfrak{g}'$时，会把$A$换成$cA$。同构保持$\mathfrak{g}'$。因此，$A$和$B$的代数同构当且仅当存在某个$c \ne 0$，使$B$共轭于$cA$。对于对角矩阵$(1, \lambda)$，满足$0 < \lambda \le 1$时，特征值之比表明这些代数互不相同。因此有无穷多个。

*$\dim \mathfrak{g}' = 3$.* 将$\mathfrak{g}$等同于$\mathbb{R}^3$。基向量的括号决定一个线性映射$L$，满足$[x, y] = L(x \times y)$。$L$是满射，因此可逆。对$x \in \mathfrak{g}$，令$\operatorname{tr} \operatorname{ad} x$为迹。它在括号上取$0$，所以在$\mathfrak{g}' = \mathfrak{g}$上取$0$。$y \mapsto L(x \times y)$的迹是$\sum_i L^{\mathsf{T}}e_i \cdot (x \times e_i) = x \cdot \sum_i e_i \times L^{\mathsf{T}}e_i$。对所有$x$都有$0$，当且仅当$L$是对称的。因此，旋转后的基$e_1, e_2, e_3$由特征向量组成，且
$$ [e_1, e_2] = \lambda_3 e_3 , \quad [e_2, e_3] = \lambda_1 e_1 , \quad [e_3, e_1] = \lambda_2 e_2 , \qquad \lambda_1 \lambda_2 \lambda_3 \ne 0 . $$
按$f_i = c_ie_i$，取$c_1 = |\lambda_2\lambda_3|^{-1/2}$，再以同样方式取$c_2, c_3$。于是$\lambda_i$变为$\lambda_i c_jc_k/c_i = \pm 1$，与旧的符号相同。映射$x \mapsto -x$会改变三个符号。因此，在循环顺序意义下，我们可以取符号$(+, +, +)$或$(+, +, -)$。第一种是$\mathfrak{so}(3)$。第二种是$\mathfrak{sl}(2, \mathbb{R})$：在那里$\kappa$取正值，例如$\kappa(e_1, e_1) = -2\lambda_2\lambda_3 = 2$。代数$\mathfrak{sl}(2, \mathbb{R})$满足$\mathfrak{g}' = \mathfrak{g}$，且不是$\mathfrak{so}(3)$，所以它一定是第二种。
:::

::: solution exr:gliea-cubic
曲线$e^{tX}$属于该群的条件是$f(e^{tX}v)$在$t$中对所有$v$为常数。它在$t$处的导数为$df_w(Xw)$在$w = e^{tX}v$处。因此，李代数由满足$X$且对所有$v$有$df_v(Xv) = 0$的元素构成。左边是一个关于$v$的三次型，其十个系数是$X$九个分量的线性函数。程序将其列出，并以指数到系数的映射形式表示该形式：

```go file=examples/G12/liealgebra/groups.go region=cubic
func (f Cubic) Equations() Matrix {
    row := map[[3]int]int{}
    eqs := Matrix{}
    for e, coeff := range f {
        for i := 0; i < 3; i++ {
            if e[i] == 0 {
                continue
            }
            // the term d/dx_i of the monomial times X[i][j] x_j
            for j := 0; j < 3; j++ {
                m := e
                m[i]--
                m[j]++
                r, ok := row[m]
                if !ok {
                    r = len(eqs)
                    row[m] = r
                    eqs = append(eqs, New(1, 9)[0])
                }
                x := eqs[r][3*i+j]
                x.Add(x, big.NewRat(coeff*int64(e[i]), 1))
            }
        }
    }
    return eqs
}
```

则`Algebra(3, f.Equations())`是李代数的一个基。

对$xyz$，条件是$yz(Xv)_1 + xz(Xv)_2 + xy(Xv)_3 = 0$。$y^2z$的系数是$X_{12}$，同样，所有非对角元素都是$0$。$xyz$的系数是迹。因此维数为$2$：即迹为$0$的对角矩阵。对$x^3 + y^3 + z^3$，条件是$\sum_{i,j} v_i^2X_{ij}v_j = 0$。所有单项式$v_i^2v_j$互不相同，因此$X = 0$。零空间是$0$，当且仅当线性方程组有某个$9 \times 9$阶子式不为$0$。这对$x^3 + y^3 + z^3$成立，因此在非零多项式的零点之外都成立。所以三个变量的大多数三次型具有离散群。`examples/G12/liealgebra`的检验对$100$个形式也找到了$0$，其系数为从$-9$到$9$的随机整数。对于二次型，维数至少为$3$。
:::

::: solution exr:gliea-lean
两边都展开为两个乘积。中间的因子$g^{-1}g$相消。

```lean
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Lie.OfAssociative
import Mathlib.Basic.Real.Basic

example {n : Type*} [Fintype n] [DecidableEq n] (g : (Matrix n n ℝ)ˣ)
    (X Y : Matrix n n ℝ) :
    (g : Matrix n n ℝ) * ⁅X, Y⁆ * (↑g⁻¹ : Matrix n n ℝ) =
      ⁅(g : Matrix n n ℝ) * X * (↑g⁻¹ : Matrix n n ℝ),
        (g : Matrix n n ℝ) * Y * (↑g⁻¹ : Matrix n n ℝ)⁆ := by
  simp only [Ring.lie_def, mul_sub, sub_mul, mul_assoc, Units.inv_mul_cancel_left]
```

对于矩阵群，这就是$\operatorname{Ad}(g)$保持括号的陈述。
:::
