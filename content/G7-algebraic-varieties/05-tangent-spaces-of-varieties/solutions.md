---
title: 答案与解法
---

## 自我检测

::: answer chk:tspc-opening
1. 对于$v = (a, b)$我们有$(1 + tb)^2 - (1 + ta)^3 = t(2b - 3a) + t^2(\dots)$。所以直线相切当且仅当$2b = 3a$。在特征$2$时，这是$a = 0$，而在特征$3$时，这是$b = 0$。
2. 我们得到$-2ta + t^2(a^2 + b^2)$。如果$\operatorname{char} k \ne 2$，则零点至少是双重的，恰好对应于$a = 0$，直线$x = 0$。在特征$2$下，多项式是$(x + y)^2$，且每条直线至少有一个双重零点。
3. $F$在整个实轴上为零，因此在$t = 0$处的零点阶数大于任意数值。在$(0, 0, 1)$处得到$ta(1 + tc) - t^2b^2$，所以切向量方向是那些满足$a = 0$的方向。方向$(0, 0, 1)$就是其中之一。
:::

::: answer chk:tspc-tangent
1. 理想是$(xy)$，其导数为$(y, x)$。在$(0, 0)$处导数全为零，因此$T_pX = k^2$。在$(1, 0)$处导数为$(0, 1)$，因此$T_pX = k \times \{ 0 \}$。
2. $e_i$属于$f \mapsto \partial f/\partial x_i(p)$。$x_1 - p_1, \dots, x_n - p_n$的类是对偶基，因此$x_i - p_i$的类是对$e_i$的对偶。
3. 设$f$在三条坐标轴上恒为零。则$f(t, 0, 0) = 0$，因此$f$中不含项$cx$，同理也不含项$cy$和$cz$。所以原点处的切空间是$k^3$。对于$\mathbb{A}^2$的闭子集，各切空间的维数至多为$2$。同构保持这些维数。
:::

::: answer chk:tspc-differential
1. 矩阵的行是$(1, 0)$和$(y, x)$。对于$x \ne 0$，它是可逆的，核是$0$，纤维是一个点。对于$x = 0$，核是$\{ 0 \} \times k$，纤维是直线$x = 0$，且具有相同的切空间。
2. 这样的$\varphi$是同构$X \to Z$后接一个闭子集的包含映射$Z$。第一个映射的微分是同构，第二个映射的微分是包含。因此$d_p\varphi$将是单射。
3. 我们有 $(E + tA)^2 = E + 2tA + t^2A^2$。因此，在迹为 $0$的矩阵上，微分是 $A \mapsto 2A$。在特征为 $2$时，它是 $0$。
:::

::: answer chk:tspc-smooth
1. $y^2 - x^3 - x$的偏导数是$-3x^2 - 1$和$2y$。若$\operatorname{char} k \ne 2$，则奇点满足$y = 0$，所以$x = 0$或$x^2 = -1$。此时一阶导数为$-1$或$2$，不等于$0$。因此曲线光滑。在特征$2$下得到$x^2 = 1$，所以$x = 1$且$y^2 = 0$。唯一的奇点是$(1, 0)$。
2. 两个平面都光滑，且只在原点相交，所以由@eq:tspc-sing-union得$\operatorname{Sing} X = \{ 0 \}$。在$X$上恒为零的多项式在四条坐标轴上都为零，因此没有一次项。所以$\dim T_0X = 4$，尽管$\dim_0 X = 2$。
3. 切空间和维数相加：$\dim T_{(p,q)}(X \times Y) = \dim T_pX + \dim T_qY$，且$\dim_{(p,q)}(X \times Y) = \dim_p X + \dim_q Y$由@prop:vdim-product对各分量得出。差值$\dim T_pX - \dim_p X$和$\dim T_qY - \dim_q Y$均非负。因此它们的和为$0$当且仅当两者均为$0$。
:::

::: answer chk:tspc-parameters
1. 切线是$p_1v_1 + p_2v_2 = 0$。线性形式$v_1$在它上面不恒为$0$，当且仅当$p_2 \ne 0$。所以$x - p_1$在除$(1, 0)$和$(-1, 0)$之外的每个点处都是局部参数。
2. 从$y = u + \dots$开始，把它代入$y = u + y^3$。得到$y = u + u^3 + \dots$，进而得到$y^3 = u^3 + 3u^5 + \dots$。所以$T(y) = u + u^3 + 3u^5 + \dots$。
3. 维数是$2 + 2 - 3 = 1$。切空间是两个切平面的交线。
:::

::: answer chk:tspc-bertini
1. 在$[1 : 1 : 1]$处的导数是$(1, -2, 1)$，所以$\mathbb{T}_pX$是直线$x - 2y + z = 0$。$X$上的点是$[s^2 : st : t^2]$。直线$ax + by + cz = 0$与$X$的交点是$as^2 + bst + ct^2$的零点。当且仅当$b^2 = 4ac$时，只有一个零点。这些直线是切线。
2. 导数为$dx^{d - 1}, dy^{d - 1}, dz^{d - 1}$。若$d \ne 0$在$k$中成立，则它们没有公共零点，该形式光滑。若特征$p$整除$d$，则该形式是$p$次幂，因而是奇异的。
3. 设$o$为顶点。若$p \ne o$，则切平面$\mathbb{T}_pX$包含$o$。所以若平面$H$满足$o \notin H$，它不含任何满足$p \in H$的$\mathbb{T}_pX$，且由@prop:tspc-transversal知$X \cap H$光滑。证明中要求$J(a)$在每一点处的秩为$n - r$。在$o$处秩为$0$。所以对所有平面$H$的配对$(o, H)$，其所有子式都为零；这些子式定义了一个维数为$3$的闭集。集合$Z$本身不含配对$(o, H)$，因为$\mathbb{T}_oX = \mathbb{P}^3$不在任何平面内。它的维数是$2$，但它不是闭集。证明需要维数至多为$n - 1 = 2$的闭集。
:::

::: answer chk:tspc-dual
1. 差一个常数因子，该形式的矩阵为$A$，其中$a_{13} = a_{31} = 1$，$a_{22} = -2$，其余为零。在$A^{-1}$中，元素$-2$变为$-1/2$。所以$C^*$是$2uw - v^2/2 = 0$，即$v^2 = 4uw$。在$[1 : 1 : 1]$处的切线是$[1 : -2 : 1]$，且$4 = 4$。
2. 对于$X = \{ p \}$，我们有$\mathbb{T}_pX = \{ p \}$。而$X^*$是经过$p$的所有超平面构成的集合，是$\check{\mathbb{P}}^n$中的一张超平面。对于$\mathbb{P}^2$中的直线$X$，每个切空间都是$X$，所以$X^*$是一个点。
3. 微分为$(y, x)$，且在任何特征下$W$都是原点。过$q \ne 0$的各纤维光滑。过$0$的纤维是各坐标轴的并，它是奇异的。所以最大的$V$是$\mathbb{A}^1 \setminus \{ 0 \}$。
:::

::: answer chk:tspc-link-g4
1. 函数$x_i - p_i$对$i \le n$成立。若它们在$T_pX$的一个向量上为零，则该向量的其他坐标也为零，因为$B$可逆。所以它们的线性部分是$(T_pX)^*$的一组基。
2. 在实点$p$处，可以从实生成元中选取$f_j$个。关于实变量的隐函数定理给出一个以$n$个实坐标为坐标的坐标图。所以实点集要么是空集，要么是维数为$n$的流形。对于$x^2 + y^2 + 1 = 0$，它是空集。
:::

## 练习题

::: solution exr:tspc-cone
多项式$xy - z^3$关于$x$的次数为$1$，且$y$与$z^3$没有公因式。所以它不可约，并生成$I(X)$。它的导数为$(y, x, -3z^2)$。在原点处导数都为零，且$T_0X = k^3$。在$(1, 1, 1)$处得到$T_pX = \{ v : v_1 + v_2 = 3v_3 \}$。在特征$3$下，这是$v_1 + v_2 = 0$。

在$(x, y, z)$处的切空间相同，当且仅当$(y, x, -3z^2) = s(1, 1, -3)$，其中$s \ne 0$。所以$x = y = s$，而$X$的方程给出$z^3 = s^2$。

- 若$\operatorname{char} k \ne 3$，则也有$z^2 = s$。于是$z^3 = z^4$，其中$z \ne 0$，所以$z = 1$且$s = 1$。只有点$(1, 1, 1)$本身具有这个切空间。
- 在特征$3$下，第三个坐标不给出约束。记$s = t^3$。则$z^3 = t^6$，所以$z = t^2$。这些点是$(t^3, t^3, t^2)$，其中$t \ne 0$，构成$X$上的一整条曲线。
:::

::: solution exr:tspc-singular-cubic
我们有$x^3 - 3x + 2 = (x - 1)^2(x + 2)$。它在$k[x]$中不是平方，因为它的次数是奇数。所以$f = y^2 - x^3 + 3x - 2$不可约，并生成该曲线的理想。它的导数是$-3x^2 + 3$和$2y$。

*特征不为$2$或$3$。* 此时$y = 0$且$x = \pm 1$。对于$x = -1$，右边是$4 \ne 0$。所以$(1, 0)$是唯一的奇点。

*特征 $3$.* 一阶导数是 $0$，且 $y = 0$。由于 $2 = -1$，右边是 $(x - 1)^3$。因此 $x = 1$。

*特征 $2$.* 二阶导数是 $0$。一阶导数给出 $x^2 = 1$，因此得到 $x = 1$，进而得到 $y^2 = 0$。所有情况下奇点都是 $(1, 0)$。

当$x = 1 + u$时，方程为$y^2 = u^2(u + 3)$。若$\operatorname{char} k \ne 2, 3$，最低次项为$y^2 - 3u^2$，是两个不同一次形式的乘积。这是一个节点。在特征$3$时得到尖点$y^2 = u^3$。在特征$2$时得到$y^2 = u^3 + u^2$，或$(y - u)^2 = u^3$，也是一个尖点。
:::

::: solution exr:tspc-umbrella
设$F = x^2w - y^2z$。它关于$w$的次数为$1$，且$x^2$与$y^2z$没有公因式。所以$F$不可约，该曲面的奇点是$F$及其各偏导数的公共零点。关于$x, y, z, w$的偏导数为
$$ 2xw , \quad -2yz , \quad -y^2 , \quad x^2 . $$
最后两个得到 $x = y = 0$。然后其余项也消失，得到 $F = 0$。因此奇点集是直线 $x = y = 0$，在任意特征下均成立。
:::

::: solution exr:tspc-cusp-map
由@eq:tspc-jacobian知，$d_t\varphi$是列向量$(2t, 3t^2)$。设$t \ne 0$。在特征$2$下，第二个分量不为$0$；在其他特征下，第一个分量不为$0$。所以$d_t\varphi$是单射。同理，方程$y^2 - x^3$在$(t^2, t^3)$处的偏导数$(-3x^2, 2y)$不会都等于$0$。所以$T_{\varphi(t)}C$的维数为$1$，且$d_t\varphi$是同构。

对于$t = 0$的微分是$0$，所以它不是单射的。由于$T_{(0,0)}C = k^2$，它也不是满射的。
:::

::: solution exr:tspc-product
切空间只依赖于仿射邻域。因此设$X \subseteq \mathbb{A}^m$和$Y \subseteq \mathbb{A}^n$为仿射簇。由@eq:tspc-jacobian可知，两个投影的微分分别是$k^{m + n}$到$k^m$和$k^n$的坐标投影。因此该命题中的映射是$(v, w) \mapsto (v, w)$。它是单射。接下来要证明：对每一对满足$v \in T_pX$且$w \in T_qY$的$(v, w)$，都有$T = T_{(p,q)}(X \times Y)$。

态射$X \to X \times Y$，$x \mapsto (x, q)$，的微分是$v \mapsto (v, 0)$。因此$(v, 0) \in T$。同理，$y \mapsto (p, y)$给出$(0, w) \in T$。由于$T$是向量空间，所以$(v, w) \in T$。
:::

::: solution exr:tspc-chain
设 $q = \varphi(p)$ 和 $u = \psi(q)$。对于函数，我们有 $(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$。因此，诱导的映射满足相同的规则。
$$ \mathfrak{m}_u/\mathfrak{m}_u^2 \to \mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2 . $$
对偶映射把复合的顺序反过来，这就给出了链式法则。用导子来说，就是$D \circ (\psi \circ \varphi)^* = (D \circ \varphi^*) \circ \psi^*$。

恒等映射的拉回是恒等映射，所以它的微分也是恒等映射。如果$\varphi$有逆态射$\psi$，那么$d_q\psi \circ d_p\varphi$和$d_p\varphi \circ d_q\psi$都是恒等映射。如果$\varphi$是取值恒为常数函数，则它在$q$处为零的函数拉回后是$0$。因此$\varphi^*$在$\mathfrak{m}_q$上是$0$，且$d_p\varphi = 0$。
:::

::: solution exr:tspc-orthogonal
1. 我们有$(E + tA)^{\mathsf{T}}(E + tA) - E = t(A^{\mathsf{T}} + A) + t^2A^{\mathsf{T}}A$。因此，在$E$处，这$n^2$个方程的线性部分是$A^{\mathsf{T}} + A$的各元素。所以$T_E\mathrm{O}_n(k)$包含在满足$A^{\mathsf{T}} = -A$的矩阵空间中。由于$2 \ne 0$，这些矩阵的对角线为$0$，对角线上方的元素可以任意取。因此这个空间的维数是$n(n - 1)/2$。

   矩阵$A^{\mathsf{T}}A - E$是对称矩阵。所以$\mathrm{O}_n(k)$由$\mathbb{A}^{n^2}$中的$n(n + 1)/2$个方程给出。由@cor:vdim-many-equations可知，每个分支的维数至少为$n^2 - n(n + 1)/2 = n(n - 1)/2$。结合@eq:tspc-dim-bound，得到
   $$ \frac{n(n - 1)}{2} \le \dim_E \mathrm{O}_n(k) \le \dim T_E\mathrm{O}_n(k) \le \frac{n(n - 1)}{2} . $$
   所以它们都相等，且$E$是一个光滑点。
2. 这里 $\mathrm{O}_1(k) = \{ a : a^2 = 1 \} = \{ 1 \}$，因为 $a^2 - 1 = (a - 1)^2$。它的切空间是 $0$。但每一个 $1 \times 1$ 矩阵满足 $A^{\mathsf{T}} = -A$。方程 $a^2 - 1$ 不能生成理想 $(a - 1)$。
:::

::: solution exr:tspc-linear-space
选择坐标，使线性子空间$\Lambda$由$x_{m + 1} = \dots = x_n = 0$给出。由于$F \ne 0$，有$m < n$。因为$F$在$\Lambda$上恒为零，所以$F$的每个单项式都含有变量$x_{m + 1}, \dots, x_n$之一。因此$F = \sum_{i > m} x_iG_i$，其中各多项式$G_i$是$0$或次数为$d - 1 \ge 1$的齐次多项式。在$\Lambda$的点处有$F = 0$，且
$$ \frac{\partial F}{\partial x_j} = 0 \ \text{ for } j \le m , \qquad \frac{\partial F}{\partial x_i} = G_i \ \text{ for } i > m . $$
由@cor:vdim-many-equations可知，$n - m$个多项式$G_i$--$\Lambda \cong \mathbb{P}^m$上，有公共零点，因为$n - m \le m$。在该点，$F$及其所有偏导数都为零。

设$X \subseteq \mathbb{P}^3$是光滑曲面，它的每个分支的维数都是$2$。那么$I(X) = (F)$，其中$F$是一个齐次多项式（@exr:vdim-codimension-one）。这个$F$没有重因子，所以它是光滑的齐次多项式（@prop:tspc-smooth-form）。这里$n = 3$。平面的$m = 2 \ge 3/2$。所以若$X$包含一个平面，则$\deg F = 1$，且$X$就是这个平面。
:::

::: solution exr:tspc-euler
1. 在偏导数的公共零点$a$处，@eq:tspc-euler给出$d \cdot F(a) = 0$。由于$d \ne 0$在$k$中，有$F(a) = 0$。因此$F$在$[a]$处奇异。反过来就是定义。
2. 如$d = 0$在$k$中所示，导数为$z^{d - 1}$、$-y^{d - 2}z$和$y^{d - 1} - z^{d - 2}x$。第一个给出$z = 0$。如$d \ge 3$所示，第三个给出$y = 0$。因此$[1 : 0 : 0]$是唯一的公共零点，且该形式在此处的值为$1$。所以它是一个光滑形式。
3. 设$q = [a]$和$e = d/p$。设$G^p$的偏导数为$pG^{p - 1} \, \partial G/\partial x_j = 0$。因此$F + G^p$和$F$有相同的偏导数，我们只需$G(a)^p = -F(a)$。若$F(a) = 0$，取$G = \ell^e$，其中线性形式$\ell \ne 0$在$a$处为零。否则取线性形式$\ell$满足$\ell(a) = 1$，并取$c \in k$满足$c^p = -F(a)$，令$G = c\ell^e$。
:::

::: solution exr:tspc-one-equation
设$A = \mathcal{O}_{\mathbb{A}^n,p}$，其极大理想为$\mathfrak{m}$，并设$I = I(X)A$。那么$\mathcal{O}_{X,p} = A/I$，且$A$是维数为$n$的正则局部环（A7，@prop:rlr-polynomial-local）。对满足$f(p) = 0$的多项式$f$，有$f \in \mathfrak{m}^2$，当且仅当$d_pf = 0$；这由@thm:tspc-cotangent对$\mathbb{A}^n$得到。

*从 2 到 1。* 我们有$\mathcal{O}_{X,p} = A/(f)$，且$f \notin \mathfrak{m}^2$。由 A7，@cor:rlr-hypersurface，它是正则的。它的维数是$n - 1$，因为$A$是整环，且$f \ne 0$。因此$p$是光滑的，且$\dim_p X = n - 1$。

*从 1 到 2。*$A/I$是维数为$n - 1$的正则环。由 A7，@prop:rlr-quotient的第二部分，$I$由一个正则参数系的子集$u_1, \dots, u_i$生成。由第一部分，$A/I$的维数是$n - i$。因此$i = 1$且$I = (u_1)$，其中$u_1 \notin \mathfrak{m}^2$。$I$中的元素形如$f/h$，其中$f \in I(X)$且$h(p) \ne 0$。设$u_1 = f/h$。由于$h$是$A$中的单位，$f$也生成$I$，因此$f \notin \mathfrak{m}^2$。所以$d_pf \ne 0$。
:::

::: solution exr:tspc-determinantal
*秩至多为$r - 1$。* 设$A \in M_{r - 1}$。对每个$t$，矩阵$A + tE_{ij}$的秩至多为$r$，因为$tE_{ij}$的秩至多为$1$。因此，每个$f \in I(M_r)$对所有$t$都满足$f(A + tE_{ij}) = 0$，且$d_Af(E_{ij}) = 0$。从而$T_AM_r$包含所有的$E_{ij}$，它就是维数为$mn$的整个空间。但由@prop:vdim-determinantal可知$mn - \dim M_r = (m - r)(n - r) > 0$。所以$A$是奇异的。

*秩为$r$。* 集合$M_r \setminus M_{r - 1}$是$M_r$中的非空开集。由@thm:tspc-smooth-dense可知，它包含$M_r$的一个光滑点$A_0$。对其他任意秩为$r$的矩阵$A$，存在可逆矩阵$g$和$h$，使得$A = gA_0h$。映射$B \mapsto gBh$是同构$M_r \to M_r$，把$A_0$映到$A$。因此$A$是光滑点。
:::

::: solution exr:tspc-finite-iso
该命题在$Y$上是局部的。因此设$Y$为仿射的，$A = k[Y]$和$B = k[X]$，是$A$上的有限代数。由于$\varphi$是满射，$\varphi^* : A \to B$是单射，我们将$A$视为$B$的一个子环。我们证明$A = B$。设$q \in Y$带有极大理想$\mathfrak{n} \subseteq A$，并设$p$是$q$上的点。

*$B$的局部化。* 设$B_{\mathfrak{n}}$是$B$在中分母属于$A \setminus \mathfrak{n}$的环。它是局部环$A_{\mathfrak{n}} = \mathcal{O}_{Y,q}$上的有限代数。因此，它的每个极大理想与$A_{\mathfrak{n}}$的交都是极大理想（A7，@prop:intx-field）。这些极大理想对应位于$q$上方的$X$中的点，而这些点只有一个，即$p$。所以$B_{\mathfrak{n}}$是局部环，且它就是$\mathcal{O}_{X,p}$。

*两次用中山引理。* 由于$d_p\varphi$是单射，其对偶映射$\mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$是满射。因此$\mathfrak{m}_p = \mathfrak{m}_q\mathcal{O}_{X,p} + \mathfrak{m}_p^2$。对$\mathcal{O}_{X,p}$-模$\mathfrak{m}_p$用中山引理（A6，@thm:jrad-nakayama），得到$\mathfrak{m}_p = \mathfrak{m}_q\mathcal{O}_{X,p}$。由于$\mathcal{O}_{X,p} = k + \mathfrak{m}_p$，这给出$\mathcal{O}_{X,p} = \mathcal{O}_{Y,q} + \mathfrak{m}_q\mathcal{O}_{X,p}$。现在$\mathcal{O}_{X,p}$是$\mathcal{O}_{Y,q}$上的有限生成模。再用一次中山引理，得到$\mathcal{O}_{X,p} = \mathcal{O}_{Y,q}$。

所以，包含映射$A \to B$在$A$的每个极大理想处局部化后都变成满射。由 A7，@prop:lclz-exact-local，它是满射。因此$A = B$，且$\varphi$是$Y$上的同构。

映射到尖点是双射且有限的，但在$t = 0$处的微分是$0$。
:::

::: solution exr:tspc-group
设$g, h \in G$和$c = hg^{-1}$。映射$x \mapsto cx$是态射，因为它由$x \mapsto (c, x)$再接乘法得到。它的逆是$x \mapsto c^{-1}x$。因此它是同构$G \to G$，并把$g$映到$h$。由@thm:tspc-smooth-dense可知，$G$有光滑点。因此所有点都是光滑的。

由@prop:tspc-one-component可知，每个点只位于一个分支上，所以各分支互不相交。这个同构把经过$g$的分支映到经过$h$的分支。因此这两个分支的维数相同。
:::

::: solution exr:tspc-pencil
由@cor:vdim-many-equations，$X$非空，且每个分支的维数至少为$n - 2$。设$p = [v] \in X$。在$v$处的两行导数是$(2v_i)$和$(2a_iv_i)$。假设它们线性相关。则存在不全为$0$的$\lambda$和$\mu$，使得对所有的$i$都有$(\lambda + \mu a_i)v_i = 0$。若$\mu = 0$，则$v = 0$，这不对。若$\mu \ne 0$，则至多有一个$i$满足$\lambda + \mu a_i = 0$，因为$a_i$互不相同。所以恰好有一个$v_i$不为$0$。这与$\sum v_i^2 = 0$矛盾。因此这两行线性无关，且$\dim \mathbb{T}_pX \le n - 2$。由@eq:tspc-dim-bound和下界，$\dim_p X = n - 2 = \dim \mathbb{T}_pX$。所以$X$是纯维数$n - 2$的光滑簇。

现在令 $n = 3$、$a_0 = a_1$ 和 $b_i = a_i - a_0 \ne 0$ 为 $i = 2, 3$。在 $X$ 上有 $b_2x_2^2 + b_3x_3^2 = 0$。这是两个平面 $x_2 = \pm cx_3$ 的并集，具有 $c^2 = -b_3/b_2 \ne 0$。在每个平面中，以坐标 $x_0, x_1, x_3$，第一个方程是 $x_0^2 + x_1^2 + (c^2 + 1)x_3^2 = 0$。这里 $c^2 + 1 \ne 0$，因为 $a_2 \ne a_3$。所以 $X$ 是两个位于不同平面中的光滑二次曲线的并集。两者都包含点 $[1 : \pm\mathrm{i} : 0 : 0]$，其中 $\mathrm{i}^2 = -1$。由 @prop:tspc-one-component 知，这些点在 $X$ 上是奇点。
:::

::: solution exr:tspc-biduality
设$r = \dim X$，设$X_0$为$X$的光滑点集，且
$$ C = \{ (p, H) : p \in X_0 , \ \mathbb{T}_pX \subseteq H \} , \qquad C_X = \overline{C} . $$
1. 如同证明@thm:tspc-bertini一样，$C$在$X_0 \times \check{\mathbb{P}}^n$中是闭集，因为$J(a)$在$X_0$上的秩为$n - r$。由@thm:mrat-complete可知，投影$C \to X_0$将闭集映为闭集。它的纤维是维数为$n - r - 1 \ge 0$的线性空间。由@thm:vdim-irreducible知$C$不可约，且$\dim C = r + (n - r - 1) = n - 1$成立。其闭包也满足同样结论。$C_X$在$\check{\mathbb{P}}^n$中的像是闭集，而$C$的像在其中稠密。所以它是$X^*$。
2. 由@lem:tspc-generic-surjective可知，对于支配态射$C \to X^*$，存在一个非空开集$C' \subseteq C$，在其中每个点$c = (p, H) \in C'$处有三个性质：点$c$在$C$上光滑，$H$在$X^*$上光滑，且$T_cC \to T_HX^*$是满射。

   设$p = [a]$，且设$h$为$H$的系数向量。选取$i$和$j$，满足$a_i \ne 0$和$h_j \ne 0$。我们可以假设$a_i = 1$和$h_j = 1$，并在坐标图$x_i = 1$和$y_j = 1$中讨论。在那里，$C$由$k^{n + 1}$中的向量对$(x, y)$构成，函数$\sum_l x_ly_l$在$C$上恒为零。所以，$C$在$c$处的切向量$(v, w)$满足
   $$ \sum_l h_lv_l + \sum_l a_lw_l = 0 . $$
   这里$v$是$X$在$p$处（在坐标图中）的切向量。由@lem:tspc-chart可知，点$[a + v]$位于$\mathbb{T}_pX \subseteq H$中。由于$p \in H$也成立，有$\sum_l h_lv_l = 0$。因此$\sum_l a_lw_l = 0$。由满射性可知，这对每个$w \in T_HX^*$都成立。又因为$\sum_l a_lh_l = 0$，@lem:tspc-chart表明$\mathbb{T}_HX^*$位于$\check{\mathbb{P}}^n$的超平面$\sum_l a_ly_l = 0$中。这个超平面就是所有满足$p \in H'$的$H'$的集合。
3. 簇$X^*$是$C_X$的像，所以不可约，其维数至多为$n - 1$。因此，第1部分对$X^*$成立，且$C_{X^*}$不可约，维数为$n - 1$。由第2部分可知，$(H, p) \in C_{X^*}$对所有$(p, H) \in C'$成立。集合$C'$在$C_X$中稠密。所以交换因子后，$C_X \subseteq C_{X^*}$。两者都不可约、是闭集，且维数相同，因此相等（@exr:vdim-proper-subset）。$C_X$在$\mathbb{P}^n$中的像是闭集，且包含$X_0$，所以它是$X$。由第1部分，$C_{X^*}$在$\mathbb{P}^n$中的像是$X^{**}$。因此$X^{**} = X$。
:::

::: solution exr:tspc-kleiman
设$r = \dim X$、$s = \dim Y$和$m = \dim G = (n + 1)^2$。考虑$\mu : G \times X \to \mathbb{P}^n$、$\mu(g, x) = gx$和$W = \mu^{-1}(Y)$。

*$\mu$的微分。* 固定$x = [a]$。映射$\omega : G \to \mathbb{P}^n$，$g \mapsto gx$，是$g \mapsto ga \in k^{n + 1} \setminus \{ 0 \}$后接$b \mapsto [b]$。第一个映射的微分是$A \mapsto Aa$，它是到$k^{n + 1}$的满射。第二个映射在每一点附近有右逆：在$U_i$上，取第$i$个坐标为固定值$c \ne 0$的向量。由链式法则，它的微分是满射。因此，$d_g\omega$是满射。由@prop:tspc-product和线性性，
$$ d_{(g,x)}\mu(\alpha, v) = d_g\omega(\alpha) + d_xg(v) \qquad (\alpha \in T_gG , \ v \in T_xX) , $$
其中$g$也表示$x \mapsto gx$映射$\mathbb{P}^n$。

*$W$是光滑的。* 设$(g, x) \in W$和$y = gx$。由于$\dim T_yY = s$，在$y$附近存在正则函数$f_1, \dots, f_{n - s}$，它们在$Y$上为零，且在$y$处的线性部分线性无关。它们的零点集包含$Y$，该零点集在$y$处的切空间维数至多为$s$。由@eq:tspc-dim-bound可知，它在$y$处光滑，维数为$s$；由@prop:tspc-one-component可知，它在$y$附近等于$Y$。因此，在$(g, x)$附近，集合$W$是定义在$G \times X$上的$n - s$个函数$\mu^*f_j$的零点集。由@cor:vdim-many-equations可知，它的各分量维数至少为$m + r - n + s$。线性部分$d_yf_j \circ d\mu$线性无关，因为$d\mu$是满射。它们的公共核是$K = d\mu^{-1}(T_yY)$，维数为$m + r - n + s$，且包含$T_{(g,x)}W$。所以$W$在$(g, x)$处光滑，且$T_{(g,x)}W = K$。

*一般情形$g$.* 若$W = \emptyset$，取$V = G$。否则令$W_1, \dots, W_l$为$W$的分量。由@prop:tspc-one-component可知它们互不相交，因此每个在$W$中都是开集且光滑的。若$W_i \to G$不是主导的，令$V_i$为它的像的闭包的补集。若它是主导的，令$V_i$为@thm:tspc-generic-smooth中的开集。定义$V = V_1 \cap \dots \cap V_l$。

设$g \in V$，且设$y = gx$为$gX$与$Y$的公共点。则$(g, x)$位于一个支配$G$的分支$W_i$上，且$T_{(g,x)}W \to T_gG$是满射。因此，对每个$\alpha \in T_gG$，存在向量$v \in T_xX$满足$(\alpha, v) \in K$，即$d_g\omega(\alpha) + d_xg(v) \in T_yY$。由于$d_xg(v) \in T_y(gX)$，得$d_g\omega(\alpha) \in T_y(gX) + T_yY$。左边取遍$T_y\mathbb{P}^n$。所以$T_y(gX) + T_yY = T_y\mathbb{P}^n$。簇$gX$是光滑的，因为它同构于$X$。所以$gX$与$Y$在$y$处横截相交。
:::

::: solution exr:tspc-cubic-count
1. $F$有一个重因子。则$F = L^2M$，其中线性形式$L$和$M$定义在代数闭包上。系数上的弗罗贝尼乌斯映射$a \mapsto a^q$保持$F$。由唯一分解性，它保持$L$，至多相差一个常数因子。若$L$的一个系数是$1$，则它保持$L$，所以$L$的系数属于$\mathbb{F}_q$。直线$V(L)$有$\mathbb{F}_q$上的点，且$F$在这些点处奇异。

   $F$没有重因子。如果$F$不可约，则它至多有一个奇点。过其中两点的直线与$3$次曲线有两个二重零点，所以这条直线是曲线的一个分量。如果$F$是一个一次形式与一个不可约二次形式的乘积，那么奇点是某条直线与一个光滑二次曲线的公共点，至多有两个。如果$F$是三个一次形式的乘积，那么奇点是其中两条直线的公共点，至多有三个。所以奇点的个数是$1$、$2$或$3$。Frobenius 映射$[x : y : z] \mapsto [x^q : y^q : z^q]$置换这些奇点。所以存在$e \le 3$，使得它的$e$次幂固定其中一个奇点。该点的坐标属于$\mathbb{F}_{q^e}$。
2. 根据第1部分，只需检验三个域上的点即可。该程序（本章文件中的`Cubics`）对每种形式都执行此操作。

| $q$ | 形式 | 光滑 | 奇异 | 奇异形式所占比例 |
| --- | --- | --- | --- | --- |
| $2$ | $1023$ | $336$ | $687$ | $0.672$ |
| $3$ | $29524$ | $16848$ | $12676$ | $0.429$ |

由@prop:tspc-general-hypersurface可知，奇异形式构成$\mathbb{P}^9$中的一个不可约超曲面，所以对于大的$q$，其占比接近$1/q$（@sec:vdim-computing）。对于$q = 2$和$q = 3$，它仍比$1/q$大，分别大出$0.17$和$0.10$。光滑形式的个数为$2 \cdot 168$和$3 \cdot 5616$。这里$168$和$5616$是群$\mathrm{PGL}_3(\mathbb{F}_q)$在$q = 2$和$q = 3$时的阶。
:::

::: solution exr:tspc-fermat-lean
由`key`可知，对$x_i$求导，在$v$处的值为$3v_i^2$。由于$3 \ne 0$，它等于$0$当且仅当$v_i = 0$。

```lean
import Mathlib.Algebra.MvPolynomial.PDeriv

open MvPolynomial in
example {K : Type*} [Field K] (h3 : (3 : K) ≠ 0) (v : Fin 3 → K) :
    (∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 0) ↔ v = 0 := by
  have key : ∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 3 * v i ^ 2 := by
    intro i
    simp [Derivation.leibniz_pow, pderiv_X, Pi.single_apply]
  simp only [key]
  simp [h3, funext_iff]
```
:::
