---
title: 韦尔斯特拉斯方程
---

本节研究@sec:glaw-formulas的长形式，它在任意特征中都适用。它给出判断曲线何时非奇异的量。

## 一般方程

::: definition def:glaw-weierstrass (韦伊尔斯特拉斯方程)
设$K$为一个域。域$K$上的**韦尔斯特拉斯方程**是如下方程
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 $$ {#eq:glaw-weierstrass}
具有$a_1, a_2, a_3, a_4, a_6 \in K$。其射影形式是
$$ y^2z + a_1xyz + a_3yz^2 = x^3 + a_2x^2z + a_4xz^2 + a_6z^3 . $$
我们把方程写成 $[a_1, a_2, a_3, a_4, a_6]$。
:::

直线$z = 0$仅在$O = [0 : 1 : 0]$处与曲线相交三次，且关于$z$的导数在$O$处为1。因此$O$是每一个韦伊尔斯特拉斯方程的非奇异挠点。

## 配方与立方

设$K$的特征不同于 2。令$\eta = 2y + a_1x + a_3$。则$\eta^2 = 4y^2 + 4y(a_1x + a_3) + (a_1x + a_3)^2$，且@eq:glaw-weierstrass将前两项化为$4(x^3 + a_2x^2 + a_4x + a_6)$。所以
$$ \eta^2 = 4x^3 + b_2x^2 + 2b_4x + b_6 , $$ {#eq:glaw-square}
其中
$$ b_2 = a_1^2 + 4a_2 , \qquad b_4 = 2a_4 + a_1a_3 , \qquad b_6 = a_3^2 + 4a_6 . $$
再设特征也不为 3。代换$x = x' - b_2/12$消去项$b_2x^2$。为保持整数，写$x = (X - 3b_2)/36$和$\eta = Y/108$。于是@eq:glaw-square变为
$$ Y^2 = X^3 - 27c_4X - 54c_6 , $$ {#eq:glaw-short-from-long}
其中
$$ c_4 = b_2^2 - 24b_4 , \qquad c_6 = -b_2^3 + 36b_2b_4 - 216b_6 . $$
@exr:glaw-xy-weierstrass为$y^2 + xy = x^3 - 1$完成了这项工作。

## 判别式

还需要一个量。令
$$ b_8 = a_1^2a_6 + 4a_2a_6 - a_1a_3a_4 + a_2a_3^2 - a_4^2 . $$

::: definition def:glaw-discriminant (判别式与量 b 和 c)
对于韦尔斯特拉斯方程$[a_1, a_2, a_3, a_4, a_6]$，量$b_2, b_4, b_6, b_8$和$c_4, c_6$是上面给出的关于$a_i$的多项式。韦尔斯特拉斯方程的**判别式**是
$$ \Delta = -b_2^2b_8 - 8b_4^3 - 27b_6^2 + 9b_2b_4b_6 . $$ {#eq:glaw-delta}
:::

这些都是以$a_i$为变量、具有整数系数的多项式，因此在任意域上都有定义。一页代数可以验证两个恒等式：
$$ 4b_8 = b_2b_6 - b_4^2 , \qquad 1728\Delta = c_4^3 - c_6^2 . $$ {#eq:glaw-identities}
量$b_i$和$c_i$的权重为$i$，而$\Delta$的权重为 12。对于短形式$[0, 0, 0, a, b]$，可得$c_4 = -48a$、$c_6 = -864b$和$\Delta = -16(4a^3 + 27b^2)$。

当特征不是 2 时，将 @eq:glaw-square 写为 $\eta^2 = 4f(x)$，其中 $f$ 是首一多项式。直接展开得 $\Delta = 16 \operatorname{disc}(f)$，其中 $\operatorname{disc}(f)$ 是多项式（@def:cgal-discriminant）的判别式。

本卷中常用的曲线取这些值。

| 曲线 | $[a_1, a_2, a_3, a_4, a_6]$ | $c_4$ | $c_6$ | $\Delta$ |
|:---|:---|---:|---:|---:|
| $y^2 = x^3 - 2$ | $[0, 0, 0, 0, -2]$ | 0 | 1728 | $-1728$ |
| $y^2 = x^3 + 1$ | $[0, 0, 0, 0, 1]$ | 0 | $-864$ | $-432$ |
| $y^2 = x^3 - x$ | $[0, 0, 0, -1, 0]$ | 48 | 0 | 64 |
| $y^2 + y = x^3 - x$ | $[0, 0, 1, -1, 0]$ | 48 | $-216$ | 37 |
| $y^2 + xy = x^3 - 1$ | $[1, 0, 0, 0, -1]$ | 1 | 863 | $-431$ |

对于导体37的曲线，$b_4 = -2$，$b_6 = 1$和$\Delta = 64 - 27 = 37$。

## 非奇异方程

::: definition def:glaw-elliptic-curve (定义在域上的椭圆曲线)
域$K$上的**椭圆曲线**是域$K$上的一个韦尔斯特拉斯方程，其射影曲线是非奇异的，并连同其上的点$O = [0 : 1 : 0]$。它的群$E(K)$是曲线上坐标在$K$中的点的集合，运算为@def:glaw-group。
:::

该法则的定义只用到直线、拐点$O$和不可约性，所以对长形式也适用。特征 2 和 3 下的结合律未被@sec:glaw-associativity覆盖；参见[@silverman2009，命题 III.3.4(e)]。

::: theorem thm:glaw-nonsingular-delta (判别式判定奇点)
域$K$上的韦尔斯特拉斯方程非奇异，当且仅当$\Delta \neq 0$。
:::

::: proof
由于$O$是可逆的，仅需考虑仿射点，我们可以将$K$视为代数闭合的。设$F$为@eq:glaw-weierstrass两边之差。

假设特征不等于 2。在坐标 $(x, \eta)$ 下，曲线为 $\eta^2 = 4f(x)$，一点是奇点当且仅当 $\eta = 0$ 且 $x$ 是 $f$ 的二重根。这样的根存在当且仅当 $\Delta = 16\operatorname{disc}(f) = 0$。

假设特征为 2，则$F_y = a_1x + a_3$和$F_x = a_1y + x^2 + a_4$，因为$2 = 0$和$3 = 1$在$K$中。将@eq:glaw-delta对 2 取模得到$\Delta = a_1^4b_8 + a_3^4 + a_1^3a_3^3$，其中$b_8 = a_1^2a_6 + a_1a_3a_4 + a_2a_3^2 + a_4^2$。

若$a_1 = 0$，则$\Delta = a_3^4$。当$a_3 \neq 0$时，偏导数$F_y = a_3$永不为零，曲线是非奇异的。当$a_3 = 0$时，取$x_0$使$x_0^2 = a_4$成立，并取$y_0$使$y_0^2 = x_0^3 + a_2x_0^2 + a_4x_0 + a_6$成立。则$(x_0, y_0)$是奇点。

若$a_1 \neq 0$，则$F_y = 0$与$F_x = 0$有唯一解$x_0 = a_3/a_1$、$y_0 = (x_0^2 + a_4)/a_1$。该曲线是奇异的当且仅当$F(x_0, y_0) = 0$。在特征 2 下展开得$a_1^6 F(x_0, y_0) = \Delta$，结论成立。
:::

在特征为2的情况下，短形式具有 $a_1 = a_3 = 0$，因此 $\Delta = 0$，而 $y^2 + y = x^3$ 具有 $\Delta = 1$。

::: example ex:glaw-delta-f5 (同一个方程在两个域上)
在$\mathbb{F}_5$上，曲线$y^2 = x^3 + x + 1$有$\Delta = -496 \equiv 4$，因此它是椭圆曲线，且@sec:glaw-fields可找出它的九个点。接下来考虑$y^2 = x^3 + 2x + 2$。在$\mathbb{Q}$上，它有$\Delta = -16(32 + 108) = -2240 = -2^6 \cdot 5 \cdot 7$，不为 0。在$\mathbb{F}_5$上，同一个方程有$\Delta = 0$。事实上$x^3 + 2x + 2 \equiv (x - 1)^2(x + 2) \pmod 5$。第三章称 5 是坏约化的素数。
:::

## 算法

::: algorithm alg:glaw-invariants (韦尔斯特拉斯方程的不变量)
输入：域$K$中的系数$a_1, a_2, a_3, a_4, a_6$。
1. $b_2 \gets a_1^2 + 4a_2$; $b_4 \gets 2a_4 + a_1a_3$; $b_6 \gets a_3^2 + 4a_6$
2. $b_8 \gets a_1^2a_6 + 4a_2a_6 - a_1a_3a_4 + a_2a_3^2 - a_4^2$
3. $c_4 \gets b_2^2 - 24b_4$; $c_6 \gets -b_2^3 + 36b_2b_4 - 216b_6$
4. $\Delta \gets -b_2^2b_8 - 8b_4^3 - 27b_6^2 + 9b_2b_4b_6$
5. 若 $\Delta \neq 0$: $j \gets c_4^3/\Delta$ (@sec:glaw-j-invariant)
6. 返回 $b_2, b_4, b_6, b_8, c_4, c_6, \Delta$ 和 $j$
:::

`examples/T4/ellcurve/invariants.go`中的方法`Invariants`和`J`在$\mathbb{Q}$和$\mathbb{F}_p$上执行这些步骤。测试检查上面的表格和@eq:glaw-identities。

::: check chk:glaw-weierstrass
1. 将$y^2 + xy + y = x^3$写成$[a_1, a_2, a_3, a_4, a_6]$，并求出$b_2$、$b_4$、$b_6$。
2. 曲线$y^2 = x^3 + 1$在$\mathbb{F}_3$上是否光滑？
3. 为何系数$a_5$不出现？
:::
