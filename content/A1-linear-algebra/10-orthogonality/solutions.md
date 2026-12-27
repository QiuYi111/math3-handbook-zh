---
title: 答案与解法
---

## 自我检测

::: answer chk:inner-products
1. 不对。乘积是$(u_1 + u_2)(v_1 + v_2)$，取$\mathbf{u} = \mathbf{v} = (1, -1)$时它给出$1 - 1 - 1 + 1 = 0$，而$\mathbf{u} \neq \mathbf{0}$。正性不成立。
2. $\lVert x^2 \rVert^2 = \int_0^1 x^4 \, dx = \tfrac15$，所以 $\lVert x^2 \rVert = 1/\sqrt5$。
3. $(3, -2)$，因为$2 \cdot 1 \cdot 3 + 3 \cdot 1 \cdot (-2) = 0$。它的每个非零倍数也都行。
:::

::: answer chk:orthonormal-bases
1. 每个向量的长度都是$\sqrt{1 + 4 + 4}/3 = 1$，点积是$(2 + 2 - 4)/9$、$(2 - 4 + 2)/9$和$(4 - 2 - 2)/9$，全为0。由@thm:orthogonal-independent可知，$\mathbb{R}^3$中三个正交归一的向量构成一组基。$(3, 0, 3)$的坐标是$(3 + 0 + 6)/3 = 3$、$(6 + 0 - 6)/3 = 0$和$(6 + 0 + 3)/3 = 3$。
2. $(a, b) = (\tfrac45, -\tfrac35)$ 或 $(a, b) = (-\tfrac45, \tfrac35)$。
3. $\lVert Q\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{x} = \lVert \mathbf{x} \rVert^2$，所以 $\lVert Q\mathbf{x} \rVert = 5$。
:::

::: answer chk:complements
1. $W^{\perp}$是与$(1, 0, 1)$和$(0, 1, 1)$都正交的向量所组成的直线，即方程$x + z = 0$和$y + z = 0$的解。它是经过$(1, 1, -1)$的直线。
2. $C(A^{\mathsf T})^{\perp} = N(A)$的维数是$5 - 2 = 3$，$C(A)^{\perp} = N(A^{\mathsf T})$的维数是$3 - 2 = 1$。
3. 不能。由@thm:complement，在$\mathbb{R}^3$中，直线的正交补是一个平面。向量$(1, 1, 1)$属于过$(1, -1, 0)$的直线的正交补，$(0, 0, 1)$也属于这个正交补，但它不在过$(1, 1, 1)$的直线上。
:::

::: answer chk:projections
1. $\mathbf{a} \cdot \mathbf{b} = 6$和$\mathbf{a} \cdot \mathbf{a} = 3$，所以$\mathbf{p} = 2\mathbf{a} = (2, 2, 2)$和$\mathbf{e} = (-1, 0, 1)$，并且$\mathbf{e} \cdot \mathbf{a} = 0$。
2. $P = \tfrac15\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$，并且$P^2 = \tfrac{1}{25}\begin{bmatrix} 5 & 10 \\ 10 & 20 \end{bmatrix} = P$。
3. $\mathbf{0}$。向量$\mathbf{p} = \mathbf{0}$在$W$中，而$\mathbf{b} - \mathbf{0} = \mathbf{b}$在$W^{\perp}$中。
:::

::: answer chk:gram-schmidt
1. $\mathbf{q}_1 = (\tfrac35, \tfrac45)$。于是$(1, 0) \cdot \mathbf{q}_1 = \tfrac35$和$\mathbf{v}_2 = (1, 0) - \tfrac35\mathbf{q}_1 = (\tfrac{16}{25}, -\tfrac{12}{25})$，其长度为$\tfrac45$，所以$\mathbf{q}_2 = (\tfrac45, -\tfrac35)$。
2. $\lVert 1 \rVert = 1$，所以 $q_1 = 1$。然后 $\langle x, 1 \rangle = \tfrac12$ 和 $v_2 = x - \tfrac12$，结合 $\lVert v_2 \rVert^2 = \int_0^1 (x - \tfrac12)^2 \, dx = \tfrac{1}{12}$。所以 $q_2 = 2\sqrt3\,(x - \tfrac12)$。
3. $Q = A$和$R = I$。这是@thm:qr中所述类型的因式分解，且仅有一种。
:::

::: answer chk:orthogonal-matrices
1. 第一行必须是与$(\tfrac35, \tfrac45)$正交的单位向量，所以是$(a, b) = (\tfrac45, -\tfrac35)$或$(-\tfrac45, \tfrac35)$。于是各行正交归一，所以$QQ^{\mathsf T} = I$，再由@prop:orthogonal-matrix，$Q$是正交矩阵。
2. 兰兰、本和小金三者都等于 $\det Q$，即 $1$ 或 $-1$：$\det Q^{\mathsf T} = \det Q$，$\det Q^{-1} = 1/\det Q = \det Q$ 和 $\det Q^3 = (\det Q)^3 = \det Q$。
3. $\lVert \mathbf{x} \rVert = \lVert Q\mathbf{x} \rVert = \sqrt{9 + 16 + 144} = 13$.
:::

::: answer chk:householder
1. 由@prop:orth-householder-target，得$\mathbf{v} = (0, 1) - (1, 0) = (-1, 1)$和$H = I - \begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$。镜像所在的直线是$y = x$。
2. 由$x_1 = -3 < 0$，得$\alpha = 5$和$\mathbf{v} = (-3 - 5, 4) = (-8, 4)$。反射把$\mathbf{x}$送到$(5, 0)$。
3. 第二次反射的法向量在第1个位置上是0。所以$H_2$保持第1行不变，并且在每一列中，只通过一个线性变换改变$2, \dots, m$这些项。在第1列中，这些项是0，而线性变换把$\mathbf{0}$变为$\mathbf{0}$。
:::

## 练习题

::: solution exr:orth-check-inner
1. 是的，它是权重为 2 和 1 的加权乘积 @eq:orth-weighted。
2. 不对。它不是线性的：$\langle \mathbf{0}, \mathbf{0} \rangle = 1$，而线性应满足$\langle 0\mathbf{x}, \mathbf{y} \rangle = 0$。正性也不成立。
3. 不对。$\langle \mathbf{e}_1, \mathbf{e}_1 \rangle = 0$，并且$\langle (1, -1), (1, -1) \rangle = -2$。
4. 是的。对称性和线性成立，因为每一项都是$\mathbf{x}$的一个分量与$\mathbf{y}$的一个分量的乘积，中间两项又是对称的。关于正性，$\langle \mathbf{x}, \mathbf{x} \rangle = x_1^2 + 2x_1x_2 + 2x_2^2 = (x_1 + x_2)^2 + x_2^2$，它等于0当且仅当$x_2 = 0$且$x_1 + x_2 = 0$，即当$\mathbf{x} = \mathbf{0}$。
:::

::: solution exr:orth-project-lines
1. $\mathbf{a} \cdot \mathbf{b} = 7$和$\mathbf{a} \cdot \mathbf{a} = 25$，所以$\mathbf{p} = \tfrac{7}{25}(3, 4) = (\tfrac{21}{25}, \tfrac{28}{25})$和$\mathbf{e} = (\tfrac{4}{25}, -\tfrac{3}{25})$。验证：$\tfrac{12 - 12}{25} = 0$。
2. $\mathbf{a} \cdot \mathbf{b} = 3$和$\mathbf{a} \cdot \mathbf{a} = 2$，所以$\mathbf{p} = (\tfrac32, 0, \tfrac32)$和$\mathbf{e} = (-\tfrac12, 2, \tfrac12)$。验证：$-\tfrac12 + \tfrac12 = 0$。
3. $\mathbf{a} \cdot \mathbf{b} = 1$和$\mathbf{a} \cdot \mathbf{a} = 4$，所以$\mathbf{p} = (\tfrac14, \tfrac14, \tfrac14, \tfrac14)$和$\mathbf{e} = (\tfrac34, -\tfrac14, -\tfrac14, -\tfrac14)$。验证：$\tfrac34 - \tfrac34 = 0$。
:::

::: solution exr:orth-check-orthonormal
1. 每个向量有四个分量 $\pm\tfrac12$，因此其长度是 $\sqrt{4/4} = 1$。两个不同的向量恰好在两个位置符号相同，在两个位置符号不同，所以它们的点积是 $\tfrac14(1 + 1 - 1 - 1) = 0$。在 $\mathbb{R}^4$ 中的四个正交单位向量构成一个基，依据是 @thm:orthogonal-independent。
2. $\mathbf{v} \cdot \mathbf{q}_1 = \tfrac{10}{2} = 5$，$\mathbf{v} \cdot \mathbf{q}_2 = \tfrac{1 + 2 - 3 - 4}{2} = -2$，$\mathbf{v} \cdot \mathbf{q}_3 = \tfrac{1 - 2 + 3 - 4}{2} = -1$，$\mathbf{v} \cdot \mathbf{q}_4 = \tfrac{1 - 2 - 3 + 4}{2} = 0$。所以$\mathbf{v} = 5\mathbf{q}_1 - 2\mathbf{q}_2 - \mathbf{q}_3$，并且$25 + 4 + 1 + 0 = 30 = 1 + 4 + 9 + 16$。
:::

::: solution exr:orth-gs-hand
$r_{11} = \lVert \mathbf{a}_1 \rVert = 2$和$\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$。然后$r_{12} = \mathbf{a}_2 \cdot \mathbf{q}_1 = 5$和$\mathbf{v}_2 = (1, 2, 3, 4) - \tfrac52(1, 1, 1, 1) = (-\tfrac32, -\tfrac12, \tfrac12, \tfrac32)$，其中$r_{22} = \lVert \mathbf{v}_2 \rVert = \sqrt{5}$。所以$\mathbf{q}_2 = (-3, -1, 1, 3)/(2\sqrt5)$，并且
$$ \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \\ 1 & 4 \end{bmatrix} = \begin{bmatrix} 1/2 & -3/(2\sqrt5) \\ 1/2 & -1/(2\sqrt5) \\ 1/2 & 1/(2\sqrt5) \\ 1/2 & 3/(2\sqrt5) \end{bmatrix} \begin{bmatrix} 2 & 5 \\ 0 & \sqrt5 \end{bmatrix} . $$
:::

::: solution exr:orth-angle-functions
1. $\lVert x \rVert^2 = \tfrac13$、$\lVert x^2 \rVert^2 = \tfrac15$和$\langle x, x^2 \rangle = \int_0^1 x^3 \, dx = \tfrac14$。所以$\lVert x \rVert = 1/\sqrt3$、$\lVert x^2 \rVert = 1/\sqrt5$和$\cos\theta = \tfrac14\sqrt{15} \approx 0.968$，因此$\theta \approx 14.5^\circ$。这两个函数指向几乎相同的方向。
2. $\langle x^2 - cx, x \rangle = \tfrac14 - \tfrac{c}{3} = 0$给出$c = \tfrac34$。
:::

::: solution exr:orth-complement-compute
1. $x + 2y + 3z = 0$的解，以$(-2, 1, 0)$、$(-3, 0, 1)$为基。
2. $x_1 + x_3 = 0$与$x_2 + x_4 = 0$的解，以$(-1, 0, 1, 0)$、$(0, -1, 0, 1)$为基底。
3. 平面是$\{(1, 1, 1)\}^{\perp}$，它的线$L$经过$(1, 1, 1)$，且$W = L^{\perp}$。由@thm:complement，$W^{\perp} = (L^{\perp})^{\perp} = L$，以$(1, 1, 1)$为基。
:::

::: solution exr:orth-projection-matrix
1. 以$A$记列向量为$(1, 0, 1)$和$(1, 1, 0)$、$A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$和$(A^{\mathsf T}A)^{-1} = \tfrac13\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}$的矩阵。于是
$$ P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T} = \frac13\begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & -1 \\ 1 & -1 & 2 \end{bmatrix} . $$
它是对称的，直接计算乘积得到$P^2 = \tfrac19\begin{bmatrix} 6 & 3 & 3 \\ 3 & 6 & -3 \\ 3 & -3 & 6 \end{bmatrix} = P$。
2. $\mathbf{n} = (1, -1, -1)$与两列都正交。则 $I - P = \tfrac13\begin{bmatrix} 1 & -1 & -1 \\ -1 & 1 & 1 \\ -1 & 1 & 1 \end{bmatrix} = \mathbf{n}\mathbf{n}^{\mathsf T}/3$。
3. $P\mathbf{b}$在$C(P)$中。对$C(P)$中的每个向量$P\mathbf{y}$，由@eq:transpose-dot，$(\mathbf{b} - P\mathbf{b}) \cdot P\mathbf{y} = (P^{\mathsf T}(\mathbf{b} - P\mathbf{b})) \cdot \mathbf{y} = (P\mathbf{b} - P^2\mathbf{b}) \cdot \mathbf{y} = 0$。所以$P\mathbf{b}$是$\mathbf{b}$在$C(P)$上的正交投影。
:::

::: solution exr:orth-qr-small
$\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$，其中$r_{11} = 2$、$r_{12} = (3 + 1 + 1 + 3)/2 = 4$、$\mathbf{v}_2 = (3, 1, 1, 3) - 2(1, 1, 1, 1) = (1, -1, -1, 1)$、$r_{22} = 2$和$\mathbf{q}_2 = \tfrac12(1, -1, -1, 1)$。所以
$$ Q = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \\ 1 & -1 \\ 1 & 1 \end{bmatrix}, \qquad R = \begin{bmatrix} 2 & 4 \\ 0 & 2 \end{bmatrix} . $$
然后 $Q^{\mathsf T}\mathbf{b} = (5, 0)$，而 $R\hat{\mathbf{x}} = (5, 0)$给出 $\hat x_2 = 0$ 和 $\hat x_1 = \tfrac52$。投影是 $A\hat{\mathbf{x}} = (\tfrac52, \tfrac52, \tfrac52, \tfrac52)$，误差 $(-\tfrac32, -\tfrac12, \tfrac12, \tfrac32)$ 与两列向量正交。
:::

::: solution exr:orth-four-subspaces
行运算$R_2 \to R_2 - 2R_1$得到行$(1, 2, 0)$和$(0, 0, 1)$，因此$\operatorname{rank} A = 2$。行空间的基为$(1, 2, 0)$、$(0, 0, 1)$，零空间的基为$(-2, 1, 0)$；这两行都与$(-2, 1, 0)$正交，且$2 + 1 = 3$。列空间是$\mathbb{R}^2$的全部，基为$(1, 2)$、$(0, 1)$，左零空间是$\{\mathbf{0}\}$，基为空；$2 + 0 = 2$。对于分解，$\mathbf{x}_n$是$\mathbf{x}$在零空间上的投影，即$\tfrac{-2 + 1}{5}(-2, 1, 0) = (\tfrac25, -\tfrac15, 0)$，且$\mathbf{x}_r = \mathbf{x} - \mathbf{x}_n = (\tfrac35, \tfrac65, 1) = \tfrac35(1, 2, 0) + (0, 0, 1)$。然后$A\mathbf{x} = (3, 7)$和$A\mathbf{x}_r = (\tfrac35 + \tfrac{12}{5}, \tfrac65 + \tfrac{24}{5} + 1) = (3, 7)$。
:::

::: solution exr:orth-parallelogram
1. 由@prop:orth-pythagoras、$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$，并以$-\mathbf{v}$代替$\mathbf{v}$，得$\lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$。相加。在边长为$\mathbf{u}$和$\mathbf{v}$的平行四边形中，两条对角线的平方和等于四条边的平方和。
2. 对于$\mathbf{u} = (1, 0)$和$\mathbf{v} = (0, 1)$，$\lVert \mathbf{u} + \mathbf{v} \rVert_{\max} = \lVert \mathbf{u} - \mathbf{v} \rVert_{\max} = 1$，因此等式左边为2，而右边是$2 + 2 = 4$。由于该法则对每个内积都成立，因此没有一个内积能产生这些长度。
:::

::: solution exr:orth-reflector-three
1. $\lVert \mathbf{x} \rVert = 3$和$x_1 > 0$，所以$\alpha = -3$和$\mathbf{v} = (1 + 3, 2, 2) = (4, 2, 2)$，其中$\mathbf{v}^{\mathsf T}\mathbf{v} = 24$。然后
$$ H = I - \frac{1}{12}\begin{bmatrix} 16 & 8 & 8 \\ 8 & 4 & 4 \\ 8 & 4 & 4 \end{bmatrix} = \frac13\begin{bmatrix} -1 & -2 & -2 \\ -2 & 2 & -1 \\ -2 & -1 & 2 \end{bmatrix} . $$
2. $H\mathbf{x} = \tfrac13(-1 - 4 - 4, -2 + 4 - 2, -2 - 2 + 4) = (-3, 0, 0)$. $H$由其形式可知是对称的。$H$的列向量长度为$\sqrt{1 + 4 + 4}/3 = 1$，它们的点积分别为$(2 - 4 + 2)/9 = 0$、$(2 + 2 - 4)/9 = 0$和$(4 - 2 - 2)/9 = 0$，因此$H^{\mathsf T}H = H^2 = I$。
3. $H(0, 3, 0) = (-2, 2, -1)$是$H$的第二列的3倍，其长度为$\sqrt{4 + 4 + 1} = 3$。
:::

::: solution exr:orth-nearest-line
正则方程是 $\langle 1, 1 \rangle a + \langle x, 1 \rangle b = \langle x^2, 1 \rangle$ 和 $\langle 1, x \rangle a + \langle x, x \rangle b = \langle x^2, x \rangle$，即 $a + \tfrac12 b = \tfrac13$ 和 $\tfrac12 a + \tfrac13 b = \tfrac14$。它们给出 $b = 1$ 和 $a = -\tfrac16$，因此最接近的多项式是 $x - \tfrac16$。误差 $e = x^2 - x + \tfrac16$ 具有 $\langle e, 1 \rangle = \tfrac13 - \tfrac12 + \tfrac16 = 0$ 和 $\langle e, x \rangle = \tfrac14 - \tfrac13 + \tfrac{1}{12} = 0$。由于 $e$ 与 $x - \tfrac16$ 垂直，$\lVert e \rVert^2 = \langle e, x^2 \rangle = \tfrac15 - \tfrac14 + \tfrac{1}{18} = \tfrac{1}{180}$，且距离为 $1/\sqrt{180} = 1/(6\sqrt5) \approx 0.075$。
:::

::: hint exr:orth-complement-proof
1. 由@eq:orth-coordinates，将$\mathbf{v} = \sum_i \langle \mathbf{v}, \mathbf{q}_i \rangle \mathbf{q}_i$写出。向量$\mathbf{v}$在$W^{\perp}$中，当且仅当对$i \le k$有$\langle \mathbf{v}, \mathbf{q}_i \rangle = 0$。于是$\dim W^{\perp} = n - k$，把基的两部分角色互换，同样可得$(W^{\perp})^{\perp} = W$。
2. 关于第一个，一个向量与每个$\mathbf{u} + \mathbf{w}$正交，当且仅当它与每个$\mathbf{u}$和每个$\mathbf{w}$都正交。关于第二个，对$U^{\perp}$和$W^{\perp}$应用第一个结果并取正交补，得$(X^{\perp})^{\perp} = X$。
:::

::: hint exr:orth-group
1. 按@prop:orth-matrix-group。
2. 如果$Q$是上三角，那么$Q^{-1}$也是：回代求解$Q\mathbf{x} = \mathbf{e}_j$，其中对$i > j$有$x_i = 0$，这个$\mathbf{x}$就是$Q^{-1}$的第$j$列。而$Q^{-1} = Q^{\mathsf T}$是下三角。既是上三角又是下三角的矩阵是对角矩阵，它的对角元素$d$满足$d^2 = 1$。
3. $Q_2^{\mathsf T}Q_1$是正交的，$R_2R_1^{-1}$是上三角矩阵且对角线元素为正，因此两者都是$I$。
:::

::: hint exr:orth-legendre
1. $\langle x^k, x^l \rangle = \int_{-1}^1 x^{k+l} \, dx$在$k + l$为偶数时等于$2/(k + l + 1)$，为奇数时等于0。对$x^3$，只需它在$x$上的投影，且$\langle x^3, x \rangle / \langle x, x \rangle = \tfrac{2/5}{2/3} = \tfrac35$。
2. $P_0 = 1$, $P_1 = x$, $P_2 = \tfrac12(3x^2 - 1)$, $P_3 = \tfrac12(5x^3 - 3x)$.
3. 奇次与偶次幂的乘积是奇函数。
:::

::: hint exr:orth-reorthogonalize
第二轮去掉第一轮中因舍入误差重新混入的沿$\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$的部分。在双精度计算中，两轮的误差损失对所有四个阶次都保持在$10^{-15}$附近，而经典的一轮方法从八阶开始误差达到约1。第二轮需要的运算量是原来的两倍。
:::

::: hint exr:orth-householder-count
1. 在第$k$阶段，块有$m - k + 1$行和$n - k + 1$列。每一列都需要与$\mathbf{v}$做点积并更新，约需$4(m - k + 1)$次运算。对$4(m - k + 1)(n - k + 1)$关于$k = 1, \dots, n$求和，其中$\sum j \approx n^2/2$，$\sum j^2 \approx n^3/3$。
2. @alg:gram-schmidt的第$j$步计算$j - 1$个点积，并做$j - 1$次长度为$m$的更新，约需$4m(j - 1)$次运算，总计约$2mn^2$次运算。
3. 在最内层循环中，每进行一次乘法运算和一次加法运算均计为一次。
:::

::: hint exr:orth-cartan-dieudonne
对$n$用归纳法。当$n = 1$时，$Q = \pm 1$，且$-1$是一个反射。当$n > 1$时，若$Q\mathbf{e}_1 \neq \mathbf{e}_1$，令$H$是@prop:orth-householder-target的反射，它把$Q\mathbf{e}_1$送到$\mathbf{e}_1$；否则令$H = I$。于是$HQ$是正交的，并且固定$\mathbf{e}_1$，所以它把$\mathbf{e}_1^{\perp}$映到自身，且$HQ = \begin{bmatrix} 1 & 0 \\ 0 & Q' \end{bmatrix}$，其中$Q'$是$n - 1$阶正交矩阵。$\mathbb{R}^{n-1}$中以$\mathbf{v}'$为法向量的反射，就是$\mathbb{R}^n$中以$(0, \mathbf{v}')$为法向量的反射的一个分块。关于行列式，由@prop:orth-householder以及$\mathbf{v}$和$\mathbf{v}^{\perp}$的一组基，每个反射都有$\det H = -1$。
:::
