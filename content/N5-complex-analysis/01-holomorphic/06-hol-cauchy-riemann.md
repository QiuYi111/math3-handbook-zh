---
title: 柯西–黎曼方程
---

开集$U \subseteq \mathbb{C}$上的函数$f \colon U \to \mathbb{C}$也是从$\mathbb{R}^2$的一个子集到$\mathbb{R}^2$的映射。我们写成$f = u + iv$，其中$u = \operatorname{Re} f$和$v = \operatorname{Im} f$是$(x, y)$的实函数，$z = x + iy$。N2 给这个映射定义了全导数（@def:total-derivative），它是$\mathbb{R}^2$上的线性映射，其雅可比矩阵为
$$ J = \begin{pmatrix} u_x & u_y \\ v_x & v_y \end{pmatrix} . $$
本节找出哪些实导数就是复导数。

## 这些方程

由@sec:hol-polar，乘以$c = p + iq$是$\mathbb{R}^2$上的线性映射，其矩阵为@eq:hol-rotation-matrix，这个矩阵对角线上的元素相等，对角线两侧的元素互为相反数。线性映射$\mathbb{R}^2 \to \mathbb{R}^2$是乘以某个复数，当且仅当它的矩阵具有这种形式。

::: theorem thm:hol-cauchy-riemann (柯西–黎曼方程)
设$f = u + iv$在开集$U$上，且$a \in U$。则$f$在$a$处复可微，当且仅当$f$在$a$处有全导数，且它在$a$处的偏导数满足
$$ u_x = v_y, \qquad u_y = -v_x . $$ {#eq:hol-cauchy-riemann}
此时$f'(a) = u_x + i v_x = v_y - i u_y$，且$a$处的雅可比行列式为$|f'(a)|^2$。
:::

::: proof
将$h = s + it$与向量$(s, t)$等同。假设$f'(a) = c = p + iq$存在。由@prop:hol-linear-approximation可知，有$f(a + h) = f(a) + ch + o(|h|)$，且映射$h \mapsto ch$是线性的。因此，$f$在$a$处有全导数$h \mapsto ch$，其矩阵为@eq:hol-rotation-matrix。由@thm:jacobian-represents-derivative可知，该矩阵的元素是偏导数：$u_x = p = v_y$和$v_x = q = -u_y$。

反之，假设全导数存在且@eq:hol-cauchy-riemann成立。令$p = u_x(a)$，$q = v_x(a)$。则雅可比矩阵为$\begin{pmatrix} p & -q \\ q & p \end{pmatrix}$，因此全导数是由$c = p + iq$定义的映射$h \mapsto ch$。按全导数的定义，有$|f(a + h) - f(a) - ch| / |h| \to 0$，即@eq:hol-linear-approximation。其行列式为$p^2 + q^2 = |c|^2$。
:::

::: lean thm:hol-cauchy-riemann
:::

方程@eq:hol-cauchy-riemann称为**柯西-黎曼方程**。它们说明实导数是一段旋转加一个伸缩。@fig:hol-small-square说明了这一点在点$z_0$附近一个小正方形上的含义：该正方形在$z^2$作用下的像，接近一个旋转了$f'(z_0)$、伸缩了$|f'(z_0)|$的正方形。

::: figure fig:hol-small-square {fig=n5-hol-small-square width=0.8}
(a) 顶点为$z_0 = 1 + 0.5i$、$z_0 + h$、$z_0 + h + ih$和$z_0 + ih$的正方形，其中$h = 0.3$。(b) 它在$f(z) = z^2$作用下的像，以及虚线表示的它在$z \mapsto f(z_0) + f'(z_0)(z - z_0)$作用下的像。这里$f'(z_0) = 2 + i$，模为$\sqrt 5 = 2.236$，主辐角为$\arctan \tfrac12 = 0.464$。两个像相差$(z - z_0)^2$，在顶点处至多为$2h^2 = 0.18$。
:::

在一点处满足这些方程并不保证有复导数：@thm:hol-cauchy-riemann还要求全导数存在。函数$f(z) = \sqrt{|xy|}$在$0$处满足@eq:hol-cauchy-riemann，因为它的四个偏导数在那里都为零，但它在$0$处不可复微（@exr:hol-where-differentiable）。如果偏导数连续，由N2可知全导数自动存在。

::: theorem thm:hol-cr-sufficient (偏导数连续且满足方程)
设$f = u + iv$在开集$U$上。假设$u_x$、$u_y$、$v_x$和$v_y$在$U$上存在且连续，并且@eq:hol-cauchy-riemann在$U$的每一点处成立。那么$f$在$U$的每一点处复可微，且$f' = u_x + i v_x$连续。
:::

::: proof
具有连续偏导数的映射在每一点处都有全导数（@thm:c1-implies-differentiable）。在每一点应用@thm:hol-cauchy-riemann。
:::

::: lean thm:hol-cr-sufficient
:::

::: example ex:hol-exponential-cr (第二章称之为指数函数的那个函数)
设$f(x + iy) = e^x \cos y + i e^x \sin y$。则$u_x = e^x \cos y = v_y$，$u_y = -e^x \sin y = -v_x$，且偏导数连续。由@thm:hol-cr-sufficient可知，$f$在$\mathbb{C}$上复可微，且$f' = u_x + i v_x = f$。满足$g' = g$的实函数只有$e^x$的倍数，而$f$是满足同一性质的复函数，且$f(0) = 1$。
:::

## 维尔丁格导数

方程在变量$z = x + iy$和$\bar z = x - iy$中可写成简洁形式。由于$x = (z + \bar z)/2$和$y = (z - \bar z)/2i$，链式法则提示以下算子。

::: definition def:hol-wirtinger (维尔丁格导数)
对函数$f$，若其偏导数$f_x$和$f_y$存在，则**维尔丁格导数**是
$$ \frac{\partial f}{\partial z} = \frac12 \Big( \frac{\partial f}{\partial x} - i \frac{\partial f}{\partial y} \Big), \qquad \frac{\partial f}{\partial \bar z} = \frac12 \Big( \frac{\partial f}{\partial x} + i \frac{\partial f}{\partial y} \Big) . $$ {#eq:hol-wirtinger}
:::

::: lean def:hol-wirtinger
:::

对$f = u + iv$，$2\,\partial f / \partial \bar z$的实部是$u_x - v_y$，虚部是$u_y + v_x$。所以柯西-黎曼方程就是这一个复方程
$$ \frac{\partial f}{\partial \bar z} = 0 , $$
于是$\partial f / \partial z = u_x + i v_x = f'$。这些算子是线性的，并满足乘积法则。它们给出$\partial z / \partial z = 1$、$\partial \bar z / \partial z = 0$、$\partial z / \partial \bar z = 0$和$\partial \bar z / \partial \bar z = 1$。所以对$z$和$\bar z$的多项式，我们可以像$z$和$\bar z$是独立变量那样求导。例如$|z|^2 = z \bar z$有$\partial |z|^2 / \partial \bar z = z$，它只在$0$处为零。对二阶偏导数连续的函数，$\frac{\partial}{\partial z} \frac{\partial}{\partial \bar z} = \frac14 \big( \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} \big)$，所以N2中的拉普拉斯算子是$4 \partial^2 / \partial z \partial \bar z$。

::: check chk:hol-cauchy-riemann
1. 通过计算$u$和$v$，检验$z^3$是否满足柯西-黎曼方程。
2. 求所有实数$a, b$，使得$x^2 + a y^2 + i b xy$在$\mathbb{C}$上满足这些方程。
3. 计算$z^2 \bar z$的$\partial / \partial \bar z$，并找出这个函数在哪里复可微。
:::
