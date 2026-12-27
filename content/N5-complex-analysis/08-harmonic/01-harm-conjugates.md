---
title: 调和共轭
---

在 N2 中，开集$U \subseteq \mathbb{R}^2$上属于$C^2$类的函数$u$是调和函数，条件是$\Delta u = u_{xx} + u_{yy} = 0$（@def:harmonic）。我们把$\mathbb{R}^2$与$\mathbb{C}$等同，并把$u(z) = u(x, y)$写作$z = x + iy$的函数。本章中的调和函数都是实值的。

第一章发现调和函数是全纯函数的部分（@cor:hol-harmonic-parts）。本节将问题反过来：哪些调和函数是实部？

## 实部是调和的

::: definition def:harm-conjugate (调和共轭)
设 $u$ 在开集 $U$ 上是调和的。当 $u + iv$ 在 $U$ 上是全纯函数时，称调和函数 $v$ 在 $U$ 上是 $u$ 的**调和共轭函数**。
:::

::: lean def:harm-conjugate
:::

根据柯西-黎曼方程，$v$是$u$的调和共轭函数，当且仅当$u_x = v_y$和$u_y = -v_x$在$U$上成立。

::: theorem thm:harm-real-part (实部与虚部)
设$f = u + iv$在开集$U$上全纯。则$u$和$v$在$U$上是调和的，$v$是$u$的调和共轭，$-u$是$v$的调和共轭。
:::

::: proof
由@thm:cif-analytic可知，$f$具有所有阶导数，因此$u$与$v$属于$C^\infty$类。然后@cor:hol-harmonic-parts表明它们是调和函数。函数$-if = v - iu$是全纯的，所以$-u$是$v$的调和共轭函数。
:::

::: lean thm:harm-real-part
:::

一个区域上的调和共轭是唯一确定的（相差一个常数）。如果$v_1$和$v_2$都是$u$的调和共轭，则$(u + iv_1) - (u + iv_2) = i(v_1 - v_2)$是实部为$0$的全纯函数，因此由@prop:hol-modulus-constant知其为常数。

解析函数的实部与虚部互相垂直。柯西-黎曼方程给出$\nabla u \cdot \nabla v = u_x v_x + u_y v_y = -u_x u_y + u_y u_x = 0$。所以当$f' \ne 0$成立时，函数$u$的等值线与函数$v$的等值线互相垂直。

## 在单连通区域上的存在性

::: theorem thm:harm-conjugate-exists (存在调和共轭) {lean="none: this library has the statement only for a disc, not for a simply connected region"}
设$U$为单连通区域，$u$在$U$上为调和函数。则$u$在$U$上有调和共轭函数。因此，对在$U$上解析的解析函数$f$，有$u = \operatorname{Re} f$，且$f$在加上一个纯虚常数下是唯一的。
:::

::: proof
放入$g = u_x - i u_y$。它的实部$u_x$和虚部$-u_y$具有连续的偏导数，并且满足柯西-黎曼方程：
$$ (u_x)_x = u_{xx} = -u_{yy} = (-u_y)_y , \qquad (u_x)_y = u_{xy} = u_{yx} = -(-u_y)_x . $$
由@thm:hol-cr-sufficient可知，$g$在$U$上是全纯的。由@thm:cint-simply-connected可知，$g$在$U$上有原函数$F = U_1 + iV_1$。对$F$应用柯西-黎曼方程，得到$F' = \partial_x U_1 - i \, \partial_y U_1$。由$F' = g$可得$\nabla U_1 = \nabla u$，因此$U_1 - u$在区域$U$上是常数$c$。于是$f = F - c$是全纯函数，且$\operatorname{Re} f = u$，而$v = \operatorname{Im} f$是调和共轭。
:::

证明是一份食谱。所求函数$f$的导数是$u_x - iu_y$，而$f$是它的原函数。在@ex:hol-find-conjugate中，我们通过在$x$和$y$中的积分找到了相同的原函数。

圆盘是星形的，因此该定理在每个圆盘上都适用。所以，每个调和函数在每一点附近都是某个全纯函数的实部。结合@thm:cif-analytic可得一个从定义中不容易看出的事实：每个调和函数都属于$C^\infty$类。

::: example ex:harm-conjugate-polynomial (一个立方体)
设 $u = x^3 - 3xy^2$，所以 $\Delta u = 6x - 6x = 0$。则 $g = u_x - iu_y = 3x^2 - 3y^2 + 6ixy = 3z^2$，一个原函数是 $z^3$，且 $v = 3x^2 y - y^3$。确实 $z^3 = (x^3 - 3xy^2) + i(3x^2 y - y^3)$。
:::

## 模的对数

$U$的假设是必要的。函数$u = \log |z| = \frac{1}{2} \log(x^2 + y^2)$在$\mathbb{C} \setminus \{0\}$上是调和的。它是带分支割线平面（@def:cps-principal-log）上主对数的实部。但它在整个去心平面没有调和共轭函数。

::: example ex:harm-log-modulus ($\log |z|$没有共轭)
假设$v$是$\log |z|$在$\mathbb{C} \setminus \{0\}$上的调和共轭量，并设$f = \log |z| + iv$。如同上述证明一样，
$$ f'(z) = u_x - iu_y = \frac{x - iy}{x^2 + y^2} = \frac{\bar z}{|z|^2} = \frac{1}{z} . $$
所以$f$是$1/z$在去心平面上的一个原函数，且$\oint_{|z| = 1} dz/z = 0$。但由@prop:cint-circle-powers，这个积分等于$2\pi i$。因此不存在这样的$v$。
:::

在每一条割平面内，函数$\arg z$（采用连续的辐角选择）是$\log |z|$的调和共轭函数。围绕原点时，$\arg z$增加$2\pi$，因此在整个去心平面内无法实现连续的选择。@fig:harm-conjugate展示了两个函数的等值线。

::: figure fig:harm-conjugate {fig=n5-harm-conjugate width=0.45}
$\log |z|$的等值线是圆$|z| = 0.5, 1, 1.5, 2$，$\arg z$的等值线是角度为$k\pi/6$的射线。它们相交成直角。在去掉负实轴（画成虚线）的割平面上，$\operatorname{Arg} z$是$\log |z|$的调和共轭函数。穿过割缝时，它跃变$2\pi$。
:::

在非单连通区域上也可以存在共轭。在$\mathbb{C} \setminus \{0\}$上，函数$u = x/(x^2 + y^2) = \operatorname{Re}(1/z)$的共轭是$-y/(x^2 + y^2)$。该定理给出的是充分条件，而不是必要条件。

::: check chk:harm-conjugates
1. 求$u = e^x \cos y$在$\mathbb{C}$上的调和共轭。
2. $u = x^2 + y^2$是某个圆盘上的全纯函数的实部吗？
3. 证明$\log |z - 1| - \log |z + 1|$在去掉实轴线段$[-1, 1]$的平面上存在调和共轭。提示：$(z - 1)/(z + 1)$在$(-\infty, 0]$中取哪些值？
:::
