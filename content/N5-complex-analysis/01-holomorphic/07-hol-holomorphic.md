---
title: 解析函数
---

在一个点有复导数说明不了什么：$|z|^2$只在$0$处有复导数，别处都没有。复分析研究的函数，在开集的每一点都有复导数。它们是本书的主要内容。

::: definition def:hol-holomorphic (全纯函数)
设$U \subseteq \mathbb{C}$为开集。若函数$f \colon U \to \mathbb{C}$在$U$的每一点都复可微，则称它是$U$上的**全纯函数**。用$H(U)$表示$U$上的全纯函数集合。若函数在某个圆盘$D(a, r)$上全纯，则称它在点$a$处全纯。
:::

::: lean def:hol-holomorphic
:::

::: definition def:hol-entire (整函数)
**整函数**是在整个$\mathbb{C}$上全纯的函数。
:::

::: lean def:hol-entire
:::

多项式是整函数，有理函数$p/q$在$q \neq 0$的开集上是全纯的。@ex:hol-exponential-cr的函数是整函数。由@prop:hol-rules可知，全纯函数的和、积和复合仍全纯，分母不为零的商也全纯。所以$H(U)$构成一个环，也是$\mathbb{C}$上的向量空间。由@sec:hol-complex-derivative可知，函数$\bar z$、$\operatorname{Re} z$和$|z|$不在任何开集上全纯。

## 常数函数

在区间上导数为$0$的实函数，由中值定理知它是常数。在平面上，区间变成了区域，证明沿着@prop:hol-region-polygonal的路径进行。

::: theorem thm:hol-zero-derivative (在一个区域上导数为零)
设$U$是区域，$f \in H(U)$，且$U$上$f' = 0$。则$f$是常数。
:::

::: proof
写$f = u + iv$。由@thm:hol-cauchy-riemann可知$u_x + i v_x = f' = 0$和$v_y - i u_y = f' = 0$，所以$u$和$v$的四个偏导数在$U$上全为零。设$[p, q]$是$U$中平行于实轴的线段。在它上面，$u$是$x$的函数，导数为$u_x = 0$，所以由N1的中值定理得$u(p) = u(q)$，对$v$也一样。对于平行于虚轴的线段，我们用$u_y = v_y = 0$。由@prop:hol-region-polygonal可知，$U$中任意两点都可由这种线段组成的路径相连，所以$f$在两点处取相同的值。
:::

::: lean thm:hol-zero-derivative
:::

区域很重要：函数@ex:hol-not-region有$f' = 0$但不是常数。@thm:hol-zero-derivative有一系列后果，因为对全纯函数的许多条件会迫使它的导数为零。

::: proposition prop:hol-modulus-constant (模或实部为常数)
设$U$为区域，$f \in H(U)$。若$\operatorname{Re} f$是常数，或$\operatorname{Im} f$是常数，或$|f|$在$U$上是常数，则$f$是常数。
:::

::: proof
写$f = u + iv$。若$u$是常数，则$u_x = u_y = 0$，所以由@eq:hol-cauchy-riemann得$v_y = 0$和$v_x = 0$，并且$f' = u_x + i v_x = 0$。应用@thm:hol-zero-derivative。$v$的情况相同。

设$|f|^2 = u^2 + v^2 = c$在$U$上。若$c = 0$，则$f = 0$。否则，分别对$x$和$y$求导，并利用@eq:hol-cauchy-riemann，把$v_x$换成$-u_y$，把$v_y$换成$u_x$：
$$ u u_x - v u_y = 0, \qquad v u_x + u u_y = 0 . $$
这是关于$(u_x, u_y)$的线性方程组，其行列式为$u^2 + v^2 = c \neq 0$。所以$U$上$u_x = u_y = 0$，由@thm:hol-zero-derivative和第一种情况一样可得$u$是常数。
:::

::: lean prop:hol-modulus-constant
:::

所以，在区域上取值于圆的​​全纯函数是常数；@exr:hol-line-constant表明取值于直线时也一样。在区域上取实值的全纯函数是常数。全纯函数具有一种实可微函数所没有的刚性。

## 实部与虚部是调和的

设$f = u + iv$在$U$上是全纯的，且暂假设$u$和$v$具有连续的二阶偏导数。对@eq:hol-cauchy-riemann的第一式关于$x$求导，对第二式关于$y$求导：
$$ u_{xx} = v_{yx}, \qquad u_{yy} = -v_{xy} . $$
由施瓦茨定理（@thm:schwarz），$v$的混合偏导数相等，所以$u_{xx} + u_{yy} = 0$。同样的论证适用于$v$。

::: corollary cor:hol-harmonic-parts (实部与虚部都是调和的)
设 $f = u + iv \in H(U)$，且假设 $u$ 和 $v$ 具有连续的二阶偏导数。则 $u$ 和 $v$ 在 $U$ 上是调和的：每个函数都是 N2 意义下的调和函数（@def:harmonic），满足 $\Delta u = \Delta v = 0$。
:::

::: lean cor:hol-harmonic-parts
:::

第四章表明，对每个全纯函数，关于二阶导数的假设都成立：全纯函数有各阶导数。因此，每个全纯函数的实部都是调和的。第八章反过来，对圆盘上的调和函数$u$，找出调和函数$v$，使得$u + iv$是全纯的。

::: example ex:hol-find-conjugate (具有给定实部的全纯函数)
设$u = x^2 - y^2 + x$，它是调和的。我们寻找$v$，满足$v_y = u_x = 2x + 1$和$v_x = -u_y = 2y$。第一个方程给出$v = 2xy + y + g(x)$，第二个方程则给出$2y + g'(x) = 2y$，所以$g$是常数$C$。然后$u + iv = z^2 + z + iC$。
:::

::: check chk:hol-holomorphic
1. $f(z) = 1/(z^2 + 1)$在哪个开集上是全纯的？
2. 设$f$在区域上全纯，且$f^2$是常数。证明$f$是常数。
3. $u = x^2 + y^2$是全纯函数的实部吗？
:::
