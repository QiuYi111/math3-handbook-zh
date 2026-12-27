---
title: 形状算子
---

高斯映射的微分把每个切平面线性地映到自身。改变符号后，它就是本章的主要研究对象。符号的取法使曲面朝法向量方向弯曲时得到正数。

## 形状算子是自伴的

::: definition def:gmap-shape-operator (形状算子)
设$S$为带高斯映射$\mathbf{N}$的定向正则曲面，并设$\mathbf{p} \in S$。曲面$S$在点$\mathbf{p}$处的**形状算子**是线性映射
$$ W_{\mathbf{p}} = -d\mathbf{N}_{\mathbf{p}} \colon T_{\mathbf{p}}S \to T_{\mathbf{p}}S . $$
它也叫[Weingarten映射]{.idx}。在坐标图中，$W(\mathbf{x}_u) = -\mathbf{N}_u$和$W(\mathbf{x}_v) = -\mathbf{N}_v$。
:::

::: lean def:gmap-shape-operator
:::

改变定向时，$\mathbf{N}$和$W_{\mathbf{p}}$变号。切平面带有$\mathbb{R}^3$的内积，即第四章的第一基本形式。关于这个内积，形状算子是自伴的（@def:cip-self-adjoint）。

::: theorem thm:gmap-self-adjoint (形状算子是自伴的)
对所有 $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$，
$$ \langle W_{\mathbf{p}}(\mathbf{w}_1), \mathbf{w}_2 \rangle = \langle \mathbf{w}_1, W_{\mathbf{p}}(\mathbf{w}_2) \rangle . $$
:::

::: proof
取坐标图$\mathbf{x}$，使$\mathbf{x}(u_0, v_0) = \mathbf{p}$。两边对$(\mathbf{w}_1, \mathbf{w}_2)$和$\mathbf{x}_u$都是双线性的，而$\mathbf{x}_v$是$T_{\mathbf{p}}S$的一组基。所以只需证明$\langle W(\mathbf{x}_u), \mathbf{x}_v \rangle = \langle \mathbf{x}_u, W(\mathbf{x}_v) \rangle$，即$\langle \mathbf{N}_u, \mathbf{x}_v \rangle = \langle \mathbf{x}_u, \mathbf{N}_v \rangle$。法向量垂直于切平面，所以在整个定义域上$\langle \mathbf{N}, \mathbf{x}_u \rangle = 0$和$\langle \mathbf{N}, \mathbf{x}_v \rangle = 0$。对关于$v$的第一个等式和关于$u$的第二个等式求导，得到
$$ \langle \mathbf{N}_v, \mathbf{x}_u \rangle + \langle \mathbf{N}, \mathbf{x}_{uv} \rangle = 0 , \qquad \langle \mathbf{N}_u, \mathbf{x}_v \rangle + \langle \mathbf{N}, \mathbf{x}_{vu} \rangle = 0 . $$
坐标图是光滑的，所以由@thm:schwarz得$\mathbf{x}_{uv} = \mathbf{x}_{vu}$。把两个等式相减。
:::

::: lean thm:gmap-self-adjoint
:::

## 二阶基本形式

内积空间上的自伴映射$W$给出二次型$\mathbf{w} \mapsto \langle W\mathbf{w}, \mathbf{w} \rangle$（@def:quadratic-form），且这个二次型决定该映射。

::: definition def:gmap-second-form (二阶基本形式)
曲面$S$在点$\mathbf{p}$处的**第二基本形式**是$T_{\mathbf{p}}S$上的二次型
$$ II_{\mathbf{p}}(\mathbf{w}) = \langle W_{\mathbf{p}}(\mathbf{w}), \mathbf{w} \rangle = -\langle d\mathbf{N}_{\mathbf{p}}(\mathbf{w}), \mathbf{w} \rangle . $$
:::

::: lean def:gmap-second-form
:::

和$W_{\mathbf{p}}$一样，二次型$II_{\mathbf{p}}$随定向改变而变号。第一基本形式$I_{\mathbf{p}}$衡量切向量，$II_{\mathbf{p}}$衡量法向量沿切向量的转动。在坐标图中，第二基本形式有三个系数，第一基本形式也有三个。

::: lemma lem:gmap-second-form-coefficients (第二基本形式的系数)
在法向量为$\mathbf{N}$的图$\mathbf{x}$中，设
$$ e = \langle \mathbf{N}, \mathbf{x}_{uu} \rangle , \qquad f = \langle \mathbf{N}, \mathbf{x}_{uv} \rangle , \qquad g = \langle \mathbf{N}, \mathbf{x}_{vv} \rangle . $$ {#eq:gmap-efg}
然后 $e = -\langle \mathbf{N}_u, \mathbf{x}_u \rangle$，$f = -\langle \mathbf{N}_u, \mathbf{x}_v \rangle = -\langle \mathbf{N}_v, \mathbf{x}_u \rangle$，$g = -\langle \mathbf{N}_v, \mathbf{x}_v \rangle$，和
$$ II_{\mathbf{p}}(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = e\,a^2 + 2f\,ab + g\,b^2 = \begin{pmatrix} a & b \end{pmatrix} B \begin{pmatrix} a \\ b \end{pmatrix} , \qquad B = \begin{pmatrix} e & f \\ f & g \end{pmatrix} . $$ {#eq:gmap-matrix}
:::

::: proof
$\langle \mathbf{N}, \mathbf{x}_u \rangle = 0$对$u$的导数是$\langle \mathbf{N}_u, \mathbf{x}_u \rangle + \langle \mathbf{N}, \mathbf{x}_{uu} \rangle = 0$，由此得到$e$。$f$的公式就是@thm:gmap-self-adjoint的证明中的等式，而$\langle \mathbf{N}, \mathbf{x}_v \rangle = 0$对$v$的导数是$g$。最后，
$$ II(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = -\langle a\,\mathbf{N}_u + b\,\mathbf{N}_v, \ a\,\mathbf{x}_u + b\,\mathbf{x}_v \rangle = e\,a^2 + 2f\,ab + g\,b^2 . $$
:::

::: lean lem:gmap-second-form-coefficients
:::

高斯用字母$D$、$D'$、$D''$表示第二种形式，许多书籍则使用$L$、$M$、$N$。我们遵循多默的$e$、$f$、$g$[@docarmo2016]。@eq:ffm-matrix的矩阵$M$和$B$的矩阵都是对称的，但只有$M$是正定的。

## 第二基本形式作为高度

第二基本形式有直接含义：它衡量曲面高出其切平面的程度。

::: proposition prop:gmap-height (第二基本形式是高度的海森矩阵)
选取坐标，使$\mathbf{p} = \mathbf{0}$，$T_{\mathbf{p}}S$为$xy$平面且$\mathbf{N}(\mathbf{p}) = (0, 0, 1)$。在$\mathbf{p}$附近，曲面是$z = h(x, y)$的图形，其中$h(0, 0) = 0$，$\nabla h(0, 0) = \mathbf{0}$，且对$\mathbf{w} = (a, b, 0) \in T_{\mathbf{p}}S$，
$$ II_{\mathbf{p}}(\mathbf{w}) = \begin{pmatrix} a & b \end{pmatrix} \operatorname{Hess} h(0, 0) \begin{pmatrix} a \\ b \end{pmatrix} , \qquad h(a, b) = \tfrac{1}{2}\, II_{\mathbf{p}}(\mathbf{w}) + o(a^2 + b^2) . $$ {#eq:gmap-height}
:::

::: proof
由@prop:rsf-local-graph可知，$\mathbf{p}$的某个邻域是切平面上的图形，因此是一个$z = h(x, y)$，其中$h(0, 0) = 0$。平面$z = 0$在$\mathbf{0}$处相切，所以$\nabla h(0, 0) = \mathbf{0}$。坐标图$\mathbf{x}(x, y) = (x, y, h(x, y))$满足$\mathbf{x}_x \times \mathbf{x}_y = (-h_x, -h_y, 1)$，它在原点处为$(0, 0, 1)$。因此，坐标图的法向量在$\mathbf{p}$处与给定定向一致。由于$\mathbf{x}_{xx} = (0, 0, h_{xx})$、$\mathbf{x}_{xy} = (0, 0, h_{xy})$和$\mathbf{x}_{yy} = (0, 0, h_{yy})$，由@eq:gmap-efg可得原点处的$e = h_{xx}$、$f = h_{xy}$、$g = h_{yy}$。所以$B$是$h$在$(0, 0)$（@def:hessian）处的Hessian矩阵，而$\mathbf{x}_x$、$\mathbf{x}_y$在原点处的值分别是$(1, 0, 0)$、$(0, 1, 0)$。第二句话是二阶泰勒公式（@thm:taylor-second-order-rn），因为$h$及其梯度在原点处均为零。
:::

所以到二阶近似时，该曲面是其切平面之上函数$\frac{1}{2} II_{\mathbf{p}}$的图像。当$II_{\mathbf{p}}(\mathbf{w}) > 0$时，曲面在方向$\mathbf{w}$上朝$\mathbf{N}$上升；当$II_{\mathbf{p}}(\mathbf{w}) < 0$时，曲面在方向$\mathbf{N}$上远离下降。

::: example ex:gmap-forms (平面、球面、圆柱面和鞍面)
1. 在平面上$\mathbf{N}$为常数，因此$W = 0$和$II = 0$。
2. 在半径为$r$的球面上，取向外法向量时，$d\mathbf{N} = \frac{1}{r}\,\mathrm{id}$，因此$W = -\frac{1}{r}\,\mathrm{id}$和$II(\mathbf{w}) = -\lVert \mathbf{w} \rVert^2/r$。取向内法向量时，$II(\mathbf{w}) = \lVert \mathbf{w} \rVert^2/r$。在坐标图@eq:rsf-spherical中，坐标图的法向量为$\mathbf{x}_\theta \times \mathbf{x}_\varphi = \cos\varphi\,\mathbf{x}$，即向外法向量，单位球面有$e = -\cos^2\varphi$、$f = 0$、$g = -1$。
3. 圆柱体$\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$具有$\mathbf{x}_u \times \mathbf{x}_v = (r\cos u, r\sin u, 0)$，因此$\mathbf{N} = (\cos u, \sin u, 0)$指向外侧。由$\mathbf{x}_{uu} = (-r\cos u, -r\sin u, 0)$和$\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$可得$e = -r$和$f = g = 0$。单位向量$\mathbf{x}_u/r$具有$II = -1/r$，母线方向$\mathbf{x}_v$具有$II = 0$。
4. 原点处的鞍面$z = xy$处于@prop:gmap-height的情形，其中$h = xy$。其Hessian矩阵的元素为$0, 1, 1, 0$，所以$II_{\mathbf{0}}(a, b, 0) = 2ab$。它在对角线$a = b$上为正，在$a = -b$上为负。
:::

::: check chk:gmap-shape-operator
1. 求原点处图形$z = 3x^2 - xy + y^2$的$e$、$f$、$g$。
2. 证明在坐标图$r\,\mathbf{x}(\theta, \varphi)$中，半径为$r$的球面的矩阵$B$等于其第一基本形式矩阵$M$的$-1/r$倍。
:::
