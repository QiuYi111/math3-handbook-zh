---
title: 李代数
---

在 @eq:lgp-affine 的仿射群上，@sec:lgp-lie-groups 通过平移 $(1, 0)$ 处的基，求出了向量场 $E_1 = a \, \partial/\partial a$ 与 $E_2 = a \, \partial/\partial b$。利用 @eq:vff-bracket-coordinates 与 $E_1 = (a, 0)$、 $E_2 = (0, a)$ 计算它们的括号积，得
$$ [E_1, E_2] = DE_2 \cdot E_1 - DE_1 \cdot E_2 = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} a \\ 0 \end{pmatrix} - \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 0 \\ a \end{pmatrix} = \begin{pmatrix} 0 \\ a \end{pmatrix} = E_2 . $$
两个平移场的括号仍然是一个平移场。本节说明这种情况总是成立，并且使切空间在$e$处成为一个代数。

## 左不变场

::: definition def:lgp-left-invariant (左不变向量场)
李群$G$上的向量场$X$若对所有$g, h \in G$都满足$d(L_g)_h X(h) = X(gh)$，就称为**左不变向量场**。也就是说，对每个$g$，$X$都与它自己是$L_g$-相关的。
:::

::: lean def:lgp-left-invariant
:::

在$S^1$上，左不变场是$\partial_\theta$的常数倍，因为旋转会将$\partial_\theta$一个点处的向量带到$\partial_\theta$另一个点处。在仿射群上，$L_{(c, d)}$的雅可比行列式为$cI$，因此左不变场满足$X(ca, cb + d) = c X(a, b)$。由$(a, b) = (1, 0)$可知，这等价于$X(c, d) = c X(1, 0)$，所以左不变场是形式为$u E_1 + v E_2$的组合，其常数项为$u$和$v$。@fig:lgp-left-invariant在每组上画出一个场。

::: figure fig:lgp-left-invariant {fig=g4-lgp-left-invariant width=1.0}
左不变场。 (a) 场 $\partial_\theta$ 在 $S^1$ 上，每一点长度相同。 (b) 场 $E_1 + E_2 = a(\partial/\partial a + \partial/\partial b)$ 在仿射群上，半平面为 $a > 0$。箭头随 $a$ 增大而变长，因为平移使它们伸展。通过点 $(1, 0)$ 的曲线是积分曲线 $t \mapsto (e^t, e^t - 1)$。
:::

对于$v \in T_eG$，我们记$v^L$为域$v^L(g) = d(L_g)_e v$。这些是$E_k$的@prop:lgp-orientable，下一个定理表明它们都是左不变域。

::: definition def:lgp-lie-algebra (李代数)
一个**李代数**是实向量空间$\mathfrak{g}$，配备一个双线性映射$[\cdot, \cdot] \colon \mathfrak{g} \times \mathfrak{g} \to \mathfrak{g}$，称为括号，该括号是反对称的，$[y, x] = -[x, y]$，并且满足雅可比恒等式。
$$ [x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0 . $$
:::

::: lean def:lgp-lie-algebra
:::

光滑向量场$\mathfrak{X}(M)$构成一个无限维的李代数，由@thm:vff-bracket-jacobi给出。空间$\mathbb{R}^3$配备叉积是一个李代数，由叉积的雅可比恒等式在@prop:vff-rotation-brackets的证明中得出。每个配备括号$0$的向量空间是阿贝尔李代数。空间$M(n, \mathbb{R})$配备交换子$[A, B] = AB - BA$是一个李代数：展开雅可比恒等式的十二个乘积，它们成六对相互抵消。

::: theorem thm:lgp-lie-algebra (李群的李代数)
设$G$是一个李群。

1. 对于每一个$v \in T_eG$，场$v^L$是光滑且左不变的。每一个左不变场$X$等于$X(e)^L$，因此$v \mapsto v^L$是从$T_eG$到所有左不变场空间的线性同构。
2. 两个左不变向量场的括号是左不变的。
3. 所以$[v, w] = [v^L, w^L](e)$在$T_eG$上定义了一个李代数结构，具有$[v, w]^L = [v^L, w^L]$。
:::

::: proof
1. 对$v_k = v$，向量场$v^L$是@prop:lgp-orientable中$E_k$的场，所以它是光滑的。对$g, h \in G$，链式法则和$L_g \circ L_h = L_{gh}$给出
$$ d(L_g)_h \, v^L(h) = d(L_g)_h \, d(L_h)_e \, v = d(L_{gh})_e \, v = v^L(gh) , $$
所以$v^L$是左不变的。如果$X$是左不变的，那么$X(g) = X(g e) = d(L_g)_e X(e) = X(e)^L(g)$。映射$v \mapsto v^L$是线性的，它是一对一的，因为$v^L(e) = v$，并且它是所有左不变场的满射，正如我们已证明的那样。
2. 设$X$和$Y$是左不变的。对每个$g$，它们都与自身是$L_g$相关的。由@thm:vff-bracket-jacobi的第4项可知，$[X, Y]$与自身是$L_g$相关的，因此它是左不变的。
3. 由1和2，$[v^L, w^L] = u^L$对$u = [v^L, w^L](e) = [v, w]$成立。因此，同构1将$T_eG$的括号映射到场的括号。场的括号是双线性的、反对称的，并满足雅可比恒等式（@thm:vff-bracket-jacobi），所以$T_eG$的括号也具有这些性质。
:::

::: lean thm:lgp-lie-algebra
:::

带此括号的空间$T_eG$是**李群的李代数**$G$，记为$\mathfrak{g}$或$\operatorname{Lie}(G)$。其维数等于$G$的维数。对于仿射群，本节开头的计算说明$[v_1, v_2] = v_2$在$v_1 = \partial/\partial a$和$v_2 = \partial/\partial b$处于$(1, 0)$。对于像$T^n$这样的阿贝尔群，左不变场是角度场的常数组合，其括号为零，因此$\mathfrak{t}^n = \mathbb{R}^n$的括号为$0$。

## 矩阵群与换位子

对于矩阵群，括号有一个公式。

::: proposition prop:lgp-commutator (矩阵群的括号是交换子。) {lean="none: this library has not stated it yet"}
$\mathrm{GL}_n(\mathbb{R})$的李代数是$\mathfrak{gl}(n, \mathbb{R}) = M(n, \mathbb{R})$，括号为$[A, B] = AB - BA$。设$H$是矩阵李群，则$\mathfrak{h} = T_I H$对交换子封闭，$\mathfrak{h}$的括号就是交换子。
:::

::: proof
兰兰所在的群$\mathrm{GL}_n(\mathbb{R})$在$M(n, \mathbb{R})$中是开集，因此在其每个点处的切空间是$M(n, \mathbb{R})$。由@sec:lgp-lie-groups可知$d(L_g)(A) = gA$，所以$A^L(g) = gA$。这是$M(n, \mathbb{R})$上一个线性映射的限制，该映射在$g$处的导数将$K$映射到$KA$。由@eq:vff-bracket-coordinates可知，
$$ [A^L, B^L](g) = DB^L(g) \, A^L(g) - DA^L(g) \, B^L(g) = (gA)B - (gB)A = g(AB - BA) . $$
在$g = I$处是$AB - BA$。

设$\iota \colon H \to \mathrm{GL}_n(\mathbb{R})$为包含关系，设$A \in T_I H$。对于$h \in H$，$H$的左平移是$\mathrm{GL}_n(\mathbb{R})$左平移的限制。因此，$A$在$H$上的左不变场为$h \mapsto hA$，且与$A^L$在$\mathrm{GL}_n(\mathbb{R})$上的场$\iota$相关。根据@thm:vff-bracket-jacobi的第4项，这两个场在$H$上的括号与$[A^L, B^L]$$\iota$-相关。在$I$处，这说明$A$与$B$在$\mathfrak{h}$上的括号为$AB - BA$，因而属于$T_I H$。
:::

@prop:lgp-dimensions的表格给出了斜矩阵的李代数$\mathfrak{so}(n)$、迹为$\mathfrak{sl}(n, \mathbb{R})$的矩阵的李代数$0$、$\mathfrak{u}(n)$和$\mathfrak{su}(n)$，每种都带有交换子。直接验证一致：若$A^{\mathsf{T}} = -A$和$B^{\mathsf{T}} = -B$，则$(AB - BA)^{\mathsf{T}} = BA - AB$，且$\operatorname{tr}(AB) = \operatorname{tr}(BA)$对所有$A$和$B$给出$\operatorname{tr}[A, B] = 0$。在仿射群的矩阵形式中，$v_1 = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$和$v_2 = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$具有$v_1 v_2 - v_2 v_1 = v_2$，正如本节首次计算所发现的。

## 三个三维李代数

对于$\mathbf{w} \in \mathbb{R}^3$，设$\hat{\mathbf{w}}$为具有$\hat{\mathbf{w}} \mathbf{x} = \mathbf{w} \times \mathbf{x}$（@sec:smf-rotations）的斜矩阵。

::: proposition prop:lgp-so3-cross (旋转代数是交叉积。)
映射$\mathbf{w} \mapsto \hat{\mathbf{w}}$是从$\mathbb{R}^3$到$\mathfrak{so}(3)$的线性同构，并且$[\hat{\mathbf{a}}, \hat{\mathbf{b}}] = (\mathbf{a} \times \mathbf{b})^\wedge$。因此，$\mathfrak{so}(3)$是带有叉积的$\mathbb{R}^3$。
:::

::: proof
斜$3 \times 3$矩阵在对角线上方有三个自由元素，它们正是$\mathbf{w}$各元素（至多差一个符号），所以该映射是同构。对$\mathbf{x} \in \mathbb{R}^3$，叉积的雅可比恒等式给出
$$ [\hat{\mathbf{a}}, \hat{\mathbf{b}}] \mathbf{x} = \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) - \mathbf{b} \times (\mathbf{a} \times \mathbf{x}) = (\mathbf{a} \times \mathbf{b}) \times \mathbf{x} . $$
:::

::: lean prop:lgp-so3-cross
:::

用$A_1 = \hat{\mathbf{e}}_1$、$A_2 = \hat{\mathbf{e}}_2$、$A_3 = \hat{\mathbf{e}}_3$可得
$$ [A_1, A_2] = A_3 , \qquad [A_2, A_3] = A_1 , \qquad [A_3, A_1] = A_2 . $$ {#eq:lgp-so3-brackets}
第五章的旋转场$V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$是线性场$\mathbf{x} \mapsto \hat{\mathbf{a}} \mathbf{x}$，但@prop:vff-rotation-brackets赋予了它们括号$[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$，并带有负号。场$V_{\mathbf{a}}$定义在$\mathbb{R}^3$上，而不是在群上，而@sec:lgp-actions解释了这个符号。

兰兰所在的群$SU(2)$具有斜埃尔米特矩阵迹为$0$的李代数$\mathfrak{su}(2)$，该代数@eq:lgp-quaternion-matrix与四元数$bi + cj + dk$对应，其实部为$0$。在这些四元数上，$ij - ji = 2k$，依此类推，循环进行。因此，$X_1 = \frac{1}{2}\varphi(i)$、$X_2 = \frac{1}{2}\varphi(j)$、$X_3 = \frac{1}{2}\varphi(k)$满足$[X_1, X_2] = X_3$、$[X_2, X_3] = X_1$、$[X_3, X_1] = X_2$，括号运算为@eq:lgp-so3-brackets。映射$X_k \mapsto A_k$是李代数的同构$\mathfrak{su}(2) \cong \mathfrak{so}(3)$，尽管$SU(2) = S^3$与$SO(3)$是不同的流形。@sec:lgp-su2-so3找到了其背后的群映射。

代数 $\mathfrak{sl}(2, \mathbb{R})$ 有基
$$ H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} , \quad E = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} , \quad F = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} , \qquad [H, E] = 2E , \quad [H, F] = -2F , \quad [E, F] = H . $$ {#eq:lgp-sl2-brackets}
它不与$\mathfrak{so}(3)$同构。在$\mathfrak{sl}(2, \mathbb{R})$中，映射$Y \mapsto [H, Y]$具有特征向量$E$，对应的特征值为$2$。在$\mathfrak{so}(3)$中，映射$\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$没有实特征值，除了$0$，因为$\mathbf{a} \times \mathbf{y}$与$\mathbf{y}$正交。一个同构会将一个映射映到另一个映射，并保持相同的特征值。

## 不变形式

一个$k$-形式$\omega$在$G$上是左不变的，如果$L_g^* \omega = \omega$对所有$g$成立。这样的形式由其在$e$处的取值决定，这是一个交替的$k$-形式在$\mathfrak{g}$上，如同向量场的情况。由于$d$与拉回相容，$d\omega$也是左不变的。因此，左不变形式是德拉姆复形中的有限维子复形。取$\mathfrak{g}$的一个基$v_1, \dots, v_n$满足$[v_i, v_j] = \sum_k c^k_{ij} v_k$，并取对应的对偶左不变$1$-形式$\theta^1, \dots, \theta^n$。函数$\theta^k(v_j^L)$是常数，所以@eq:dfm-invariant-formula给出$d\theta^k(v_i^L, v_j^L) = -c^k_{ij}$，即
$$ d\theta^k = -\sum_{i < j} c^k_{ij} \, \theta^i \wedge \theta^j . $$ {#eq:lgp-maurer-cartan}
对于紧致连通李群，这个小复形计算了第10章中的德拉姆上同调群：$H^k(G)$是左不变形式的上同调。这一思想可追溯至Cartan [@cartan1929]，我们不加证明地陈述之。它将拓扑问题化归为在$\mathfrak{g}$上的线性代数问题，如下两个例子所示。

对于环面 $T^n$，所有 $c^k_{ij}$ 都消失，因此 $d = 0$ 在不变微分形式上成立，且 $H^k(T^n)$ 的维数为 $\binom{n}{k}$，即与 $\mathbb{R}^n$ 上交错 $k$-形式的维数相同。当 $n = 2$ 时，这就是 @prop:drc-torus。对于 $S^3 = SU(2)$，取上面的基 $X_1, X_2, X_3$，@eq:lgp-maurer-cartan 给出 $d\theta^1 = -\theta^2 \wedge \theta^3$、$d\theta^2 = -\theta^3 \wedge \theta^1$ 和 $d\theta^3 = -\theta^1 \wedge \theta^2$。因此 $d$ 在不变 $1$-形式到不变 $2$-形式之间是一一对应且满射的。于是 $H^1 = H^2 = 0$ 和 $H^3 \cong \mathbb{R}$ 由 $\theta^1 \wedge \theta^2 \wedge \theta^3$ 的类张成，正如 @thm:drc-spheres 用 Mayer-Vietoris 序列所发现的那样。

::: check chk:lgp-lie-algebra
1. 求群 $\mathbb{R}_{>0}$ 在乘法下的左不变向量场，以及通过点 $1$、在点 $1$ 处取值为 $1$ 的该向量场的积分曲线。
2. 计算 $[\hat{\mathbf{a}}, \hat{\mathbf{b}}]$，分别用矩阵交换子和叉积，对 $\mathbf{a} = (1, 0, 0)$ 与 $\mathbf{b} = (0, 1, 1)$ 进行计算。
3. 在 @eq:lgp-sl2-brackets 中检查 $[E, F] = H$。
:::
