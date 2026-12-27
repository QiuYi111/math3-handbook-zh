---
title: 余切向量
---

$M$上的光滑函数$f$在每一点都有微分$df_p \colon T_pM \to T_{f(p)}\mathbb{R}$。目标空间是$\mathbb{R}$的一个副本，所以$df_p$是$T_pM$上的线性泛函。切空间上的线性泛函构成第二族空间，其重要性与第一族相同。第8章用它们构造微分形式。

## 余切空间

::: definition def:tgt-cotangent-space (余切空间)
$M$在$p$处的**余切空间**是对偶空间$T_p^*M$，即$T_pM$的对偶空间，也就是线性映射$T_pM \to \mathbb{R}$（@def:dual-space）组成的空间。它的元素是$p$处的**余向量**。
:::

::: lean def:tgt-cotangent-space
:::

对光滑函数$f$，按$c \, d/dt \mapsto c$把$T_{f(p)}\mathbb{R}$与$\mathbb{R}$等同起来。于是$df_p$就成为余向量
$$ df_p(v) = v(f) , \qquad v \in T_pM . $$ {#eq:tgt-df}
确实，$df_p(v)$是导子$g \mapsto v(g \circ f)$，它关于$d/dt$的系数是它在$\mathbb{R}$的坐标函数$t$上的取值$v(f)$。所以$df_p$记录了$f$沿$p$处所有切向量的导数。在$\mathbb{R}^n$中，$df_{\mathbf{a}}(\mathbf{v}) = \nabla f(\mathbf{a}) \cdot \mathbf{v}$：余向量就是作用于列向量的偏导数行。

::: proposition prop:tgt-dual-basis (图册的对偶基) {lean="none: this library has not stated it yet"}
设$(x^i)$是点$p$处一个光滑坐标图的坐标。余向量$dx^1|_p, \dots, dx^n|_p$构成基$\partial/\partial x^1|_p, \dots, \partial/\partial x^n|_p$（@def:dual-basis）的对偶基。对$p$附近的光滑函数$f$以及每个余向量$\omega \in T_p^*M$，
$$ df_p = \sum_{i=1}^n \frac{\partial f}{\partial x^i}(p) \, dx^i|_p , \qquad \omega = \sum_{i=1}^n \omega\Big( \frac{\partial}{\partial x^i}\Big|_p \Big) \, dx^i|_p . $$ {#eq:tgt-df-coordinates}
如果$(\tilde{x}^j)$是另一个坐标图的坐标，那么
$$ d\tilde{x}^j|_p = \sum_{i=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, dx^i|_p , \qquad \omega_i = \sum_{j=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, \tilde{\omega}_j , $$ {#eq:tgt-covector-change}
其中$\omega_i$和$\tilde{\omega}_j$是$\omega$在两个对偶基中的分量。
:::

::: proof
由@eq:tgt-df得$dx^i|_p(\partial/\partial x^j|_p) = \partial x^i/\partial x^j = \delta^i_j$。所以$dx^i|_p$构成对偶基。线性泛函由它在基上的取值确定，这就是@eq:tgt-df-coordinates的第二个公式。第一个公式是$\omega = df_p$的情形，因为由@eq:tgt-coordinate-vector得$df_p(\partial/\partial x^i|_p) = \partial f/\partial x^i(p)$。@eq:tgt-covector-change的第一个公式是$f = \tilde{x}^j$时的@eq:tgt-df-coordinates。对于第二个公式，有$\omega_i = \omega(\partial/\partial x^i|_p)$，并把$\partial/\partial x^i|_p$按@eq:tgt-change-basis展开。
:::

比较这两条规则。切向量的分量按@eq:tgt-change-components变化：新分量是雅可比矩阵乘以旧分量。余向量的分量变化方向相反：旧分量是转置的雅可比矩阵乘以新分量。正因如此，物理学把切向量称为逆变的，把余向量称为共变的。

::: example ex:tgt-polar-covectors (极坐标再次出现)
在$\mathbb{R}^2$去掉一条射线后的区域上，其中$r = \sqrt{x^2 + y^2}$，$\theta$为角度，由@eq:tgt-df-coordinates得
$$ dr = \frac{x \, dx + y \, dy}{r} , \qquad d\theta = \frac{-y \, dx + x \, dy}{r^2} . $$
可以对照@ex:tgt-polar检验对偶基关系：$dr(\partial/\partial r) = (x\cos\theta + y\sin\theta)/r = 1$和$d\theta(\partial/\partial r) = (-y\cos\theta + x\sin\theta)/r^2 = 0$。余向量$d\theta$由这个公式在整个去心平面上定义，尽管$\theta$本身不是这样。第10章说明，去心平面上没有光滑函数$f$满足$df = d\theta$。这是德拉姆上同调的第一个例子。
:::

::: example ex:tgt-height-covector (高度函数的微分)
由@ex:tgt-height-differential可知，在坐标图$\varphi_N$中，
$$ dh = \frac{4u^1}{(s + 1)^2} \, du^1 + \frac{4u^2}{(s + 1)^2} \, du^2 , $$
它只在$\mathbf{u} = \mathbf{0}$处为零，即南极。在$\varphi_S$中，它只在北极处为零。所以$dh_p = 0$恰好成立于两个极点，即$h$的最小值和最大值处。在其他所有点，$dh_p$是非零余向量，其核是过$p$的纬线圈的切线。
:::

## 余向量作为线条堆叠

切向量是一条箭头。余向量最好画成一组平行线。在$\mathbb{R}^2$中，余向量$\omega = a \, dx + b \, dy \ne 0$的等值线是$ax + by = k$，对应于$k \in \mathbb{Z}$。数字$\omega(\mathbf{v})$表示箭头$\mathbf{v}$穿过这些线条的数目，并带有符号。余向量越大，线条越密集。对于$df_p$，这些线条是$f$在$p$处线性部分的等值曲线。它们是$f$的等值曲线的切线，间距由$f$的变化率决定。@fig:tgt-covector展示了$f(x, y) = x^2 + 2y^2$的这种线条堆叠。

::: figure fig:tgt-covector {fig=g4-tgt-covector width=1.0}
余向量作为一族平行线。(a) 点$p = (1, 0.5)$附近$f(x, y) = x^2 + 2y^2$的等值曲线$f = 0.25k$。(b) 余向量$df_p = 2 \, dx + 2 \, dy$画成$p$附近区域的等值线$2x + 2y = 0.25k$；$p$处的切向量$\mathbf{v} = (0.25, 0.125)$终点落在过$p$的线之后的第3条线上，因为$df_p(\mathbf{v}) = 0.75$。
:::

这幅图与坐标变换相符。沿$x$方向把平面拉伸$2$倍。箭头变长，其分量增大到$2$倍。一族平行线变稀疏，其分量缩小到$2$分之一。箭头穿过的线条数不变。

## 余切丛

::: definition def:tgt-cotangent-bundle (余切丛)
$M$的**余切丛**是各余切空间的不交并$T^*M = \bigsqcup_{p \in M} T_p^*M$，投影为$\pi(p, \omega) = p$。对光滑坐标图$(U, (x^i))$，其自然坐标图把$\big( p, \sum_i \xi_i \, dx^i|_p \big)$映到$(x^1(p), \dots, x^n(p), \xi_1, \dots, \xi_n)$。
:::

::: lean def:tgt-cotangent-bundle
:::

@thm:tgt-tangent-bundle的证明完全一样，一字不差。唯一的变化是过渡映射，现在是
$$ (\mathbf{x}, \boldsymbol{\xi}) \mapsto \Big( \tau(\mathbf{x}), \, \big( D\tau(\mathbf{x})^{\mathsf T} \big)^{-1} \boldsymbol{\xi} \Big) , $$
由@eq:tgt-covector-change。元素光滑的可逆矩阵，其逆矩阵的元素也光滑，所以这个映射是光滑的。因此$T^*M$是$2n$维光滑流形，且$\pi$是光滑的。

切空间$T_pM$和余切空间$T_p^*M$的维数都是$n$，因此它们是同构的。但这种同构并非来自流形本身，因为坐标变换规则不同。在每个切空间上定义一个内积，就能得到这样的同构，第七章将这种选择称为黎曼度量。

余切丛是经典力学的相空间。若一个系统的位置构成流形$M$，坐标为$q^i$，则状态由位置和动量组成，动量是余向量$\sum_i p_i \, dq^i$。哈密顿方程是$T^*M$上的一个向量场。经典力学中的体积形式，C8，就从这一图景出发。

::: check chk:tgt-cotangent
1. 计算$f(x, y) = x^2 y$的$df_{(1, 2)}$，并在$\mathbf{v} = (1, -1)$处求值。
2. 用$dr$和$d\theta$表示$dx$。
3. 当$M = SO(3)$时，$T^*_pM$的维数是多少？当$M = T^*S^2$时呢？
:::
