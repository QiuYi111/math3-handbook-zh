---
title: 内积
---

函数$f(x) = 1$和函数$g(x) = x$在区间$[0, 1]$上相距多远？它们在$x = 1$处相等，在$x = 0$处相差1，所以只看最大差距并不能说明全部问题。更好的办法是把整个区间上的差的平方加起来，即$\int_0^1 (1 - x)^2 \, dx = \tfrac13$，就像在$\mathbb{R}^n$中求向量长度时把各分量的平方加起来一样。这时积分$\int_0^1 f(x) g(x) \, dx$就扮演了点积的角色。第一章从点积的四条规则推出了关于长度和角度的结论，而积分也满足同样的四条规则，所以这些结论对函数也成立。本节列出这四条规则，并在三个空间中逐一验证。

## 规则

::: definition def:inner-product (内积)
设$V$是一个实向量空间。**$V$上的一个内积**，是指给每一对属于$V$的向量$\mathbf{u}$、$\mathbf{v}$指定一个实数$\langle \mathbf{u}, \mathbf{v} \rangle$，使得对$V$中任意的$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$以及任意实数$c$，都有：

1. $\langle \mathbf{u}, \mathbf{v} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle$（对称性）；
2. $\langle \mathbf{u} + \mathbf{w}, \mathbf{v} \rangle = \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{w}, \mathbf{v} \rangle$ 和 $\langle c\mathbf{u}, \mathbf{v} \rangle = c \langle \mathbf{u}, \mathbf{v} \rangle$（线性）；
3. $\langle \mathbf{v}, \mathbf{v} \rangle \ge 0$，并且仅当$\mathbf{v} = \mathbf{0}$时$\langle \mathbf{v}, \mathbf{v} \rangle = 0$（正定性）。
:::

规则2要求对第一个位置线性。由对称性，也能对第二个位置线性：$\langle \mathbf{u}, \mathbf{v} + \mathbf{w} \rangle = \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{u}, \mathbf{w} \rangle$和$\langle \mathbf{u}, c\mathbf{v} \rangle = c \langle \mathbf{u}, \mathbf{v} \rangle$。取$c = 0$时，规则2给出$\langle \mathbf{0}, \mathbf{v} \rangle = 0$，对任意$\mathbf{v}$都成立。

::: definition def:inner-product-space (内积空间)
一个**内积空间**是实向量空间$V$，并带有$V$上的一个内积。向量$\mathbf{v}$的长度是$\lVert \mathbf{v} \rVert = \sqrt{\langle \mathbf{v}, \mathbf{v} \rangle}$，从$\mathbf{u}$到$\mathbf{v}$的距离是$\lVert \mathbf{u} - \mathbf{v} \rVert$，而当$\langle \mathbf{u}, \mathbf{v} \rangle = 0$时，称$\mathbf{u}$与$\mathbf{v}$正交。
:::

这个长度也叫$\mathbf{v}$的范数。正定性保证了平方根有意义，也保证了只有$\mathbf{0}$的长度为0。长度为1的向量叫单位向量；当$\mathbf{v} \neq \mathbf{0}$时，$\mathbf{v} / \lVert \mathbf{v} \rVert$是单位向量，因为$\lVert c\mathbf{v} \rVert = \sqrt{c^2 \langle \mathbf{v}, \mathbf{v} \rangle} = |c| \, \lVert \mathbf{v} \rVert$。

## 三个带内积的空间

::: example ex:orth-dot-product (点积)
在$\mathbb{R}^n$上，点积$\langle \mathbf{u}, \mathbf{v} \rangle = \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + \dots + u_n v_n$是一个内积。规则1和规则2就是@prop:dot-product-rules，规则3成立是因为$\mathbf{v} \cdot \mathbf{v} = v_1^2 + \dots + v_n^2$是平方和，它为0只有当每个$v_i$都是0。写成矩阵形式就是$\mathbf{u} \cdot \mathbf{v} = \mathbf{u}^{\mathsf T}\mathbf{v}$。本章在$\mathbb{R}^n$中讨论、又没有另外指定内积时，就用这个内积。
:::

::: example ex:orth-weighted (加权内积)
设$w_1, \dots, w_n$为正数。那么
$$ \langle \mathbf{u}, \mathbf{v} \rangle_w = w_1 u_1 v_1 + w_2 u_2 v_2 + \dots + w_n u_n v_n $$ {#eq:orth-weighted}
是$\mathbb{R}^n$上的内积。规则1和规则2成立的理由与点积相同。对于规则3，$\langle \mathbf{v}, \mathbf{v} \rangle_w = \sum w_i v_i^2$是若干非负项的和，它为0只有当每个$v_i$都是0，因为每个$w_i > 0$。加权内积用来衡量各项权重不同的数据：在第11章中，越可信的测量值得到的权重越大。
:::

::: example ex:orth-functions (区间上的函数空间)
设$V$是区间$[0, 1]$上连续函数构成的空间。连续函数的和与数乘仍是连续的，所以$V$是@prop:function-space的空间$\mathcal{F}([0, 1])$的子空间。定义
$$ \langle f, g \rangle = \int_0^1 f(x) g(x) \, dx . $$ {#eq:orth-integral}
规则1和规则2来自积分的性质。对于规则3，$\langle f, f \rangle = \int_0^1 f(x)^2 \, dx \ge 0$。如果$f$不是零函数，那么在某点$x_0$处$f(x_0) \neq 0$。由于$f$连续，所以在$x_0$附近长度为$\delta > 0$的一段区间上$f(x)^2 > \tfrac12 f(x_0)^2$，因此积分至少为$\tfrac12 \delta f(x_0)^2 > 0$。
:::

在函数空间中，内积是一个面积：即$f g$的图像下方的面积，轴下方的部分算作负的。取$f(x) = 1$和$g(x) = x$，则
$$ \langle f, g \rangle = \int_0^1 x \, dx = \tfrac12, \qquad \lVert f \rVert^2 = \int_0^1 1 \, dx = 1, \qquad \lVert g \rVert^2 = \int_0^1 x^2 \, dx = \tfrac13 . $$
@fig:function-angle的（a）图显示了面积$\tfrac12$。用$g(x) = x - \tfrac12$代替$x$后，轴上方的面积与轴下方的面积相互抵消，如（b）图所示，且$\langle 1, x - \tfrac12 \rangle = \tfrac12 - \tfrac12 = 0$。这两个函数正交。

::: figure fig:function-angle {fig=a1-function-angle width=0.95}
两个函数在$[0, 1]$上的内积是它们乘积下的有符号面积。（a）对于$f = 1$和$g = x$，其乘积为$x$，阴影部分的面积是$\tfrac12$。（b）对于$f = 1$和$g = x - \tfrac12$，轴下方的灰色区域抵消了上方的阴影区域，因此内积为0，这两个函数是正交的。
:::

::: example ex:orth-not-inner (非内积的乘积)
1. $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1 - u_2 v_2$在$\mathbb{R}^2$违反了规则3，因为$\langle \mathbf{e}_2, \mathbf{e}_2 \rangle = -1$。
2. $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1$在$\mathbb{R}^2$违反了规则3，因为$\langle \mathbf{e}_2, \mathbf{e}_2 \rangle = 0$而$\mathbf{e}_2 \neq \mathbf{0}$。
3. 在次数至多为1的多项式上，$\langle p, q \rangle = p(0) q(0)$给出$\langle x, x \rangle = 0$，因此它以同样的方式违反了规则3。它只在一个点上衡量多项式，而$x$在该点为0。
:::

## 长度与角度

第一章中，柯西-施瓦茨不等式、三角不等式和勾股定理的证明仅使用了三条规则。因此，它们在每一个内积空间中都成立。我们再次用新的语言给出这些证明，因为本章的其余部分都依赖于它们。

::: proposition prop:orth-pythagoras (内积空间中的勾股定理)
设$\mathbf{u}$和$\mathbf{v}$是内积空间中的向量。那么$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$。特别地，如果$\mathbf{u}$和$\mathbf{v}$正交，那么$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$。
:::

::: proof
由对每个变量都是线性的，以及对称性，
$$ \langle \mathbf{u} + \mathbf{v}, \mathbf{u} + \mathbf{v} \rangle = \langle \mathbf{u}, \mathbf{u} \rangle + \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{v}, \mathbf{u} \rangle + \langle \mathbf{v}, \mathbf{v} \rangle = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2 . $$
若$\langle \mathbf{u}, \mathbf{v} \rangle = 0$，则中间项为0。
:::

::: theorem thm:orth-cauchy-schwarz (内积空间中的柯西—施瓦茨不等式)
设$\mathbf{u}$和$\mathbf{v}$是内积空间中的向量。那么$|\langle \mathbf{u}, \mathbf{v} \rangle| \le \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$，且等号恰好在一个向量是另一个向量的倍数时成立。另外，$\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$。
:::

::: proof
如果$\mathbf{u} = \mathbf{0}$，则两边都是0，且$\mathbf{u} = 0\mathbf{v}$。设$\mathbf{u} \neq \mathbf{0}$，并令$t = \langle \mathbf{v}, \mathbf{u} \rangle / \langle \mathbf{u}, \mathbf{u} \rangle$和$\mathbf{r} = \mathbf{v} - t\mathbf{u}$。那么$\langle \mathbf{r}, \mathbf{u} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle - t \langle \mathbf{u}, \mathbf{u} \rangle = 0$，所以$t\mathbf{u}$和$\mathbf{r}$正交。由@prop:orth-pythagoras，
$$ \lVert \mathbf{v} \rVert^2 = t^2 \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{r} \rVert^2 \ge t^2 \lVert \mathbf{u} \rVert^2 = \frac{\langle \mathbf{u}, \mathbf{v} \rangle^2}{\lVert \mathbf{u} \rVert^2} . $$
乘以$\lVert \mathbf{u} \rVert^2$并开平方。当且仅当$\mathbf{r} = \mathbf{0}$时取等号，即当$\mathbf{v} = t\mathbf{u}$时。反过来，如果$\mathbf{v} = c\mathbf{u}$，那么两边都等于$|c| \, \lVert \mathbf{u} \rVert^2$；如果$\mathbf{u} = c\mathbf{v}$且$\mathbf{u} \neq \mathbf{0}$，那么$c \neq 0$且$\mathbf{v} = c^{-1}\mathbf{u}$。

对于三角不等式，@prop:orth-pythagoras和第一部分给出$\lVert \mathbf{u} + \mathbf{v} \rVert^2 \le \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2$。
:::

::: lean thm:orth-cauchy-schwarz
:::

因此，对于非零的$\mathbf{u}$和$\mathbf{v}$，商$\langle \mathbf{u}, \mathbf{v} \rangle / (\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert)$介于$-1$和$1$之间，并且它恰好是$[0, \pi]$中一个角$\theta$的余弦，如@def:angle所示。对于$[0, 1]$上的$f = 1$和$g = x$，
$$ \cos \theta = \frac{1/2}{1 \cdot (1/\sqrt3)} = \frac{\sqrt3}{2}, \qquad \theta = 30^\circ . $$
两个函数之间的夹角本身没有独立的图形，但它遵循平面角的每一条规律，因为任意两个向量张成的空间维数至多为2。

::: example ex:orth-make-orthogonal (使一个多项式与常数 1 正交)
在次数不超过2的多项式上，使用内积$\langle p, q \rangle = \int_{-1}^{1} p(x) q(x) \, dx$；命题@ex:orth-functions的证明也适用于$[-1, 1]$。对于哪个数$c$，$x^2 - c$与常数1正交？我们需要
$$ \langle x^2 - c, 1 \rangle = \int_{-1}^{1} (x^2 - c) \, dx = \tfrac23 - 2c = 0, $$
所以$c = \tfrac13$。$x^2 - \tfrac13$也与$x$正交吗？乘积$x^3 - \tfrac13 x$是奇函数，所以它在$[-1, 1]$上的积分为0。并且$\langle 1, x \rangle = \int_{-1}^1 x \, dx = 0$。因此$1$、$x$和$x^2 - \tfrac13$彼此正交。@exr:orth-legendre继续给出这一列。
:::

::: pitfall pit:orth-depends-on-product
正交性取决于所用的内积。向量$\mathbf{u} = (1, 1)$和$\mathbf{v} = (3, -2)$有$\mathbf{u} \cdot \mathbf{v} = 1$，所以按点积它们并不正交。对于使用$w_1 = 2$和$w_2 = 3$的加权内积，$\langle \mathbf{u}, \mathbf{v} \rangle_w = 2 \cdot 3 + 3 \cdot (-2) = 0$，所以它们正交。说“正交”之前，要说明用的是哪个内积。
:::

::: pitfall pit:orth-length-not-additive
长度不能相加：$\lVert \mathbf{u} + \mathbf{v} \rVert$至多为$\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$，并且仅当一个向量是另一个向量的非负倍数时取等号。相加的是长度的平方，而且只在向量正交时才成立。
:::

::: check chk:inner-products
1. $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1 + u_1 v_2 + u_2 v_1 + u_2 v_2$是$\mathbb{R}^2$上的内积吗？试一试$\mathbf{u} = \mathbf{v} = (1, -1)$。
2. 在$[0, 1]$上取内积@eq:orth-integral，求$x^2$的长度。
3. 找出一个非零向量，使它在权重$w_1 = 2$和$w_2 = 3$的加权内积下与$(1, 1)$正交。
:::
