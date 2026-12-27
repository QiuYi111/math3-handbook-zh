---
title: 斯科伦-诺瑟定理
---

对于代数 $A$ 的一个单位 $u$，映射 $x \mapsto uxu^{-1}$ 是 $A$ 的一个自同构，且为内自同构。在中心单代数中，每个自同构都是内自同构。本节将证明这一点，并求出 $M_n(k)$ 和 $\mathbb{H}$ 的自同构。

## 定理

::: theorem thm:csa-skolem-noether (斯科伦-诺瑟定理) {lean="none: the Skolem-Noether theorem is not in Mathlib"}
设$A$是$k$上的中心单代数，$B$是$k$上的有限维单代数，$f, g : B \to A$是代数同态。存在单位$u \in A$，使得对所有$b \in B$都有$g(b) = u f(b) u^{-1}$。特别地，$A$关于$k$的每个自同构都是内自同构。
:::

斯科勒姆于1927年证明了该定理[@skolem1927]，诺特于1933年用下文证明所用的模的语言再次给出[@noether1933]。我们称之为**斯科勒姆-诺特定理**。

::: proof
设$R = B \otimes A^{\mathrm{op}}$。映射$b \otimes a \mapsto a \otimes b$是同构$R \cong A^{\mathrm{op}} \otimes B$，所以由@thm:csa-tensor知$R$是单的。它的维数有限。

设$M_f$是空间$A$，作用为$(b \otimes a) \cdot x = f(b)\, x\, a$。这是左$R$-模：映射$x \mapsto f(b)x$和$x \mapsto xa$可交换，且@lem:csa-commuting给出同态$R \to \operatorname{End}_k(A)$，如@prop:csa-opposite的证明所示。用$g$以同样方式定义$M_g$。两个模的维数都是$\dim_k A$。在@eq:csa-dim-mnd之后的模论论证只用到了$R$是有限维单代数：$R \cong M_m(D')$，且每个$R$-模都是它的唯一单模的若干直和。所以$R$-模之间存在同构$\varphi : M_f \to M_g$。

$1 \otimes a$的作用给出$\varphi(xa) = \varphi(x)a$，所以$\varphi(x) = \varphi(1)x = ux$，其中$u = \varphi(1)$。由$b \otimes 1$的作用得到$\varphi(f(b)x) = g(b)\varphi(x)$，令$x = 1$即得$uf(b) = g(b)u$。由于$\varphi$是满射，所以对某个$x \in A$有$ux = 1$。于是$x \mapsto ux$是$A$上的双射，由$u(xu) = u = u \cdot 1$得$xu = 1$。所以$u$是单位，且$g(b) = uf(b)u^{-1}$。对$A$的自同构$g$，取$B = A$，$f = \mathrm{id}$。
:::

去掉假设，定理就不成立。交换代数$k \times k$（不单，也不中心）和$\mathbb{C}$$\mathbb{R}$（单，但不中心）中，每个内自同构都是恒等映射。所以交换$(x, y) \mapsto (y, x)$和$z \mapsto \bar z$都不是内自同构。

## 矩阵环的自同构

由@thm:csa-skolem-noether知，$M_n(k)$关于$k$的每个自同构都是某个$U \in \mathrm{GL}_n(k)$的$X \mapsto UXU^{-1}$。两个矩阵$U$、$U'$给出同一个自同构，当且仅当$U^{-1}U'$与每个矩阵可交换，即$U' = cU$$c \in k^\times$且
$$ \operatorname{Aut}_k M_n(k) \cong \mathrm{GL}_n(k)/k^\times . $$

::: example ex:csa-swap (在$M_2(k)$中的交换)
设$1 + 1 \neq 0$在$k$中，且
$$ I' = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad J' = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
则$I'^2 = J'^2 = 1$，$J'I' = -I'J'$。如@ex:csa-one-b那样，$i \mapsto I'$，$j \mapsto J'$给出$(1, 1)_k \cong M_2(k)$。所以由@lem:csa-quaternion-maps知，对$J', I'$有自同构$\sigma$属于单环$M_2(k)$，它交换$I'$和$J'$。定理说$\sigma$是一个共轭。确实，$U = I' + J'$有$UI' = 1 + J'I' = J'U$和$UJ' = I'U$，且
$$ U = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad \det U = -2 \neq 0 . $$
:::

对域$B$，定理说$x, y \in A$有相同的不可约极小多项式$m$时是共轭的，因为$k[x] \cong k[t]/(m) \cong k[y]$。例如，$jij^{-1} = -i$在$(a, b)_k$中（当$a$在$k$中不是平方时；直接计算在所有情形下都成立）。

## 四元数的自同构

设$P = \{ v \in \mathbb{H} : \bar v = -v \} = \mathbb{R}i + \mathbb{R}j + \mathbb{R}ij$，它是纯四元数空间，以基$i, j, ij$与$\mathbb{R}^3$等同。在$P$上范数是长度的平方，@fig:csa-quaternion-table与$a = b = -1$的乘法表给出，对$v, v' \in P$，
$$ vv' = -\langle v, v' \rangle + v \times v' , $$ {#eq:csa-pure-product}
其中$\langle\,,\rangle$是$\mathbb{R}^3$中的点积，$\times$是叉积。设$S^3 = \{ u \in \mathbb{H} : N(u) = 1 \}$，它在乘积下是群，且$u^{-1} = \bar u$。

::: proposition prop:csa-rotations (四元数的自同构是旋转。) {lean="none: the proof needs the action of the unit quaternions on the pure quaternions and the rotation angle formula, which are not in Lean yet"}
对$u \in S^3$，映射$c_u(v) = uv\bar u$把$P$映到$P$，且是旋转。设$w \in P$，$N(w) = 1$，并设$u = \cos(\theta/2) + \sin(\theta/2)\, w$。则$c_u$是绕轴$w$旋转角$\theta$的旋转。映射$u \mapsto c_u$是满同态$S^3 \to \mathrm{SO}(3)$，核为$\{\pm 1\}$，且
$$ \operatorname{Aut}_{\mathbb{R}} \mathbb{H} \cong S^3/\{\pm 1\} \cong \mathrm{SO}(3) . $$
:::

::: proof
**公式。** 取$w' \in P$，使$N(w') = 1$，$\langle w, w' \rangle = 0$。由@eq:csa-pure-product知$w^2 = -1$，$w'w = -ww'$，且$w, w', ww' = w \times w'$是$P$的正交归一基。记$c = \cos(\theta/2)$，$s = \sin(\theta/2)$。则$u$与$w$可交换，所以$c_u(w) = wu\bar u = w$。又$w'\bar u = w'(c - sw) = (c + sw)w' = uw'$，所以
$$ c_u(w') = u^2 w' = (c^2 - s^2 + 2cs\, w)\, w' = \cos\theta\; w' + \sin\theta\; ww' . $$
映射$c_u$是$\mathbb{H}$的自同构，因此$c_u(ww') = c_u(w)c_u(w') = \cos\theta\; ww' - \sin\theta\; w'$。在基$w, w', ww'$下，$c_u$的矩阵是绕$w$旋转$\theta$。

**同态。** 每个$u \in S^3$都能写成$u_0 + v$，其中$v \in P$且$u_0^2 + N(v) = 1$。若$v = 0$，则$u = \pm 1$且$c_u = \mathrm{id}$。否则取$w = v/\sqrt{N(v)}$和$\theta \in (0, 2\pi)$，满足$\cos(\theta/2) = u_0$。因此每个$c_u$都是旋转，且$c_{uu'} = c_u c_{u'}$。若$c_u$是恒等映射，则$u$与$i$和$j$都可交换，故由@prop:csa-quaternion-simple得$u \in \mathbb{R}$，且$u = \pm 1$。

**满射。** 设 $R \in \mathrm{SO}(3)$。则 $\det(R - I) = \det(R - RR^{\mathsf{T}}) = \det R \det(I - R^{\mathsf{T}}) = \det(I - R) = -\det(R - I)$，最后一步是因为 $R$的大小为奇数 $3$。所以 $R$有一个单位向量 $w$满足 $Rw = w$。它将平面 $w^\perp$映射到自身，行列式为 $1$，因此它以某个角度 $\theta$旋转 $w^\perp$。则 $R = c_u$对 $u = \cos(\theta/2) + \sin(\theta/2)w$成立。

**自同构。** 由@thm:csa-skolem-noether，$\mathbb{H}$的自同构都是$x \mapsto uxu^{-1}$，其中$u$是单位四元数。把$u$换成$u/\sqrt{N(u)}$不改变映射，因此$u \in S^3$且$u^{-1} = \bar u$。自同构固定$1$，所以它在$P$上的作用也被固定。
:::

::: example ex:csa-rotation (三阶旋转)
设$u = \frac{1}{2}(1 + i + j + ij)$。则$N(u) = 1$、$u_0 = \frac{1}{2} = \cos(\pi/3)$且$\sqrt{N(v)} = \frac{\sqrt 3}{2}$。因此$c_u$是绕$w = \frac{1}{\sqrt 3}(i + j + ij)$旋转$2\pi/3$。它把$i \mapsto j \mapsto ij \mapsto i$依次映到下一项。例如$ui = \frac{1}{2}(-1 + i + j - ij) = ju$，所以$c_u(i) = uiu^{-1} = j$。@fig:csa-rotation展示了这个旋转。
:::

::: figure fig:csa-rotation {fig=a6-csa-rotation width=0.8}
单位四元数$u = \frac{1}{2}(1 + i + j + ij)$按$v \mapsto uv\bar u$作用在纯四元数上。它表示绕轴$w = \frac{1}{\sqrt 3}(i + j + ij)$旋转$2\pi/3$。弧线显示了圆上三个端点的对应关系$i \mapsto j \mapsto ij \mapsto i$。
:::

::: check chk:csa-skolem-noether
1. 求$\mathbb{H}$中的单位四元数$u$，使$uiu^{-1} = j$。
2. 转置映射$X \mapsto X^{\mathsf{T}}$是$M_2(k)$的自同构吗？
3. 当$u = j$时，$c_u$是哪个旋转？
:::
