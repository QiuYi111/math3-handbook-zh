---
title: Levi-Civita 定理
---

在切丛上还有一个条件，因为向量场有括号运算。

## 扭力

::: definition def:lcc-torsion (扭力)
**联络的挠率** $\nabla$ 在 $TM$ 中是
$$ T(X, Y) = \nabla_X Y - \nabla_Y X - [X, Y] . $$ {#eq:lcc-torsion}
若$T = 0$，则联络无挠。
:::

在$T(fX, Y)$中，含有$Yf$的两项相互抵消，且$T$是反对称的。因此$T$是一个张量。在局部坐标系$T(\partial_i, \partial_j) = (\Gamma^k_{ij} - \Gamma^k_{ji}) \partial_k$中成立。所以联络没有扭率当且仅当$\Gamma^k_{ij} = \Gamma^k_{ji}$在每个局部坐标系中成立。对于从$f(s, t)$到$M$的映射，这种对称性给出
$$ D_s \, \partial_t f = D_t \, \partial_s f , $$ {#eq:lcc-symmetry}
因为在@eq:lcc-along-chart中两边都等于$(\partial_s \partial_t f^k + \Gamma^k_{ij} \, \partial_s f^i \, \partial_t f^j) \partial_k$。

## 每个度量唯一对应一个联络

::: theorem thm:lcc-levi-civita (列维-奇维塔)
设$M$是黎曼流形。在$TM$上恰有一个联络既是度量联络又无挠。
:::

它是$M$的**列维-奇维塔联络**。证明先求出$\langle \nabla_X Y, Z \rangle$的公式，再把它作为定义。

::: proof
唯一性。设$\nabla$满足这两个条件。分别对$X \langle Y, Z \rangle$、$Y \langle Z, X \rangle$和$Z \langle X, Y \rangle$写出度量条件@eq:lcc-metric。将前两个方程相加，再减去第三个方程，然后把$\nabla_Y X$换成$\nabla_X Y - [X, Y]$，并利用$\nabla_Y Z - \nabla_Z Y = [Y, Z]$和$\nabla_X Z - \nabla_Z X = -[Z, X]$。结果是
$$ \begin{aligned} 2 \langle \nabla_X Y, Z \rangle = {} & X \langle Y, Z \rangle + Y \langle Z, X \rangle - Z \langle X, Y \rangle \\ & + \langle [X, Y], Z \rangle - \langle [Y, Z], X \rangle + \langle [Z, X], Y \rangle . \end{aligned} $$ {#eq:lcc-koszul}
右边不包含$\nabla$，且$\langle \cdot, \cdot \rangle$非退化。因此$\nabla_X Y$被确定。

存在性。设$C(X, Y, Z)$为@eq:lcc-koszul的右边。它对每个变元都可加。当用$fZ$代替$Z$时，额外的项$(Xf) \langle Y, Z \rangle + (Yf) \langle Z, X \rangle - (Yf) \langle Z, X \rangle - (Xf) \langle Z, Y \rangle$相互抵消。所以$C(X, Y, \cdot)$对函数是线性的。它是$1$-形式，并且存在唯一的向量场$\nabla_X Y$，使得对所有$Z$都有$2 \langle \nabla_X Y, Z \rangle = C(X, Y, Z)$。我们来验证这些规则。

- *关于$X$是线性的。* 对于$fX$，额外项为$(Yf) \langle Z, X \rangle - (Zf) \langle X, Y \rangle - (Yf) \langle X, Z \rangle + (Zf) \langle X, Y \rangle = 0$。
- *乘积法则。* 对于$fY$，额外项为$(Xf) \langle Y, Z \rangle - (Zf) \langle X, Y \rangle + (Xf) \langle Y, Z \rangle + (Zf) \langle Y, X \rangle = 2 (Xf) \langle Y, Z \rangle$。
- *无挠。* 交换$X$和$Y$时，和式中只有项$\langle [X, Y], Z \rangle$改变。所以$C(X, Y, Z) - C(Y, X, Z) = 2 \langle [X, Y], Z \rangle$。
- *度量。* 在$C(X, Y, Z) + C(X, Z, Y)$中，所有项都抵消，只剩下$2 X \langle Y, Z \rangle$。
:::

方程@eq:lcc-koszul就是**科祖尔公式**。

::: remark rem:lcc-nondegenerate (证明中用到的事实)
证明用到了$\langle \cdot, \cdot \rangle$对称、光滑且非退化。它没有用到$\langle v, v \rangle$为正。因此该定理对符号为$(n - 1, 1)$的度量也成立，如相对论中那样，C15 会讨论它。
:::

## 克里斯托费尔符号

将$X = \partial_i$、$Y = \partial_j$和$Z = \partial_l$代入@eq:lcc-koszul。括号为零，再用$(g_{kl})$的逆矩阵$(g^{kl})$，得到
$$ \Gamma^k_{ij} = \tfrac{1}{2} \, g^{kl} \big( \partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij} \big) . $$ {#eq:lcc-christoffel}

::: example ex:lcc-warped (旋转度量)
设$g = dr^2 + f(r)^2 d\theta^2$。系数导数中唯一不为$0$的是$\partial_r g_{\theta\theta} = 2ff'$。所以
$$ \Gamma^r_{\theta\theta} = -f f' , \qquad \Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = \frac{f'}{f} , $$ {#eq:lcc-warped-gamma}
其他符号都是$0$。当$f = \sin r$时，这是球面，且$\nabla_{\partial_\theta} \partial_\theta = -\sin r \cos r \, \partial_r$与@eq:lcc-opening一致。
:::

::: example ex:lcc-half-plane (半平面)
设$g = (dx^2 + dy^2)/y^2$在$y > 0$上。则$\partial_y g_{xx} = \partial_y g_{yy} = -2/y^3$，由@eq:lcc-christoffel给出
$$ \Gamma^x_{xy} = \Gamma^x_{yx} = -\frac{1}{y} , \qquad \Gamma^y_{xx} = \frac{1}{y} , \qquad \Gamma^y_{yy} = -\frac{1}{y} . $$ {#eq:lcc-half-plane-gamma}
将向量$V = \partial_y$从$(0, b)$沿水平线$c(t) = (t, b)$移动。方程为$\dot{V}^x = V^y/b$和$\dot{V}^y = -V^x/b$。因此$V(t) = \sin(t/b) \, \partial_x + \cos(t/b) \, \partial_y$。向量顺时针旋转，角度是路径的双曲长度$t/b$。
:::

## 等距与子流形

这一构造只用到了度量。所以等距同构$\varphi \colon M \to N$把$M$的联络映到$N$的联络。局部等距同构也是如此，因为联络是局部的。所以局部等距同构与平行移动可交换。

::: proposition prop:lcc-submanifold (子流形)
设$N$是黎曼流形，联络为$\bar{\nabla}$，设$M \subseteq N$是带诱导度量的子流形。那么$M$的列维-奇维塔联络就是切向部分$\nabla_X Y = (\bar{\nabla}_X Y)^\top$。
:::

::: proof
场$Y$是$TN|_M$的一个截面，即$TN$经包含映射的拉回。由@prop:lcc-induced，这个丛有联络$\bar{\nabla}$。所以右端是有意义的。正如@ex:lcc-projection中那样，它是$TM$上的联络，并且正如@ex:lcc-subbundle中那样是度量联络。对于挠率，把$X$和$Y$延拓为$N$的某个开集上的场$\bar{X}$和$\bar{Y}$。则$\bar{\nabla}_{\bar{X}} \bar{Y} - \bar{\nabla}_{\bar{Y}} \bar{X} = [\bar{X}, \bar{Y}]$。在$M$的点处，这个括号为$[X, Y]$，它切于$M$。因此切向部分给出$T = 0$。由@thm:lcc-levi-civita，这就是 Levi-Civita 联络。
:::

当$N = \mathbb{R}^m$时，联络$\bar{\nabla}$就是普通的导数。所以投影联络就是列维-奇维塔联络。对于$\mathbb{R}^3$中的曲面，符号@eq:lcc-christoffel就是@def:egr-christoffel的符号。

## 度量的共形变换

设$g' = e^{2u} g$。在@eq:lcc-koszul中，因子$e^{2u}$的导数产生三个额外项，并且
$$ \nabla'_X Y = \nabla_X Y + (Xu) Y + (Yu) X - \langle X, Y \rangle \operatorname{grad} u . $$ {#eq:lcc-conformal}
这里的内积和梯度都是关于$g$的。@exr:lcc-conformal要求写出细节。

::: example ex:lcc-conformal-half-plane (平坦度量下的半平面)
设$g = dx^2 + dy^2$在$y > 0$上，并令$u = -\log y$，所以$g' = (dx^2 + dy^2)/y^2$。于是$\nabla_{\partial_i} \partial_j = 0$、$\partial_x u = 0$、$\partial_y u = -1/y$和$\operatorname{grad} u = -\frac{1}{y} \partial_y$。所以@eq:lcc-conformal给出
$$ \nabla'_{\partial_x} \partial_x = \frac{1}{y} \partial_y , \qquad \nabla'_{\partial_x} \partial_y = -\frac{1}{y} \partial_x , \qquad \nabla'_{\partial_y} \partial_y = -\frac{2}{y} \partial_y + \frac{1}{y} \partial_y = -\frac{1}{y} \partial_y . $$
这些是符号 @eq:lcc-half-plane-gamma。
:::

::: pitfall pit:lcc-torsion-frame
在不是由坐标图给出的标架中，无挠并不意味着联络系数是对称的。对正交标架$\nabla_{e_i} e_j - \nabla_{e_j} e_i = [e_i, e_j]$，括号不必为零。例子@eq:lcc-christoffel只适用于坐标场。
:::

::: check chk:lcc-levi-civita
1. 在$\mathbb{R}^3$上取平凡联络$\nabla$，定义$\nabla'_X Y = \nabla_X Y + X \times Y$，其中乘积是叉积。它是度量联络吗？它的挠率是什么？
2. 哪个联络属于度量 $c^2 g$，且具有常数 $c > 0$？
3. 由@eq:lcc-warped-gamma计算$dr^2 + r^2 d\theta^2$的克里斯托费尔符号，并与第2.2节第三题比较。
:::
