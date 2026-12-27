---
title: 群律与韦伊方程
---

第一章通过连接三次曲线上的两个点作直线，找到了第三个点（@thm:cubc-rational-third）。在$y^2 = x^3 - 2$上，$P = (3, 5)$处的切线再次与曲线交于$(129/100, 383/1000)$（@prop:cubc-fermat-tangent），而经过$P$和该点的直线就是这条切线本身。再做一步能得到更多：关于$x$轴反射得到$2P$，连接$P$和$2P$的直线给出一个新的有理点（@fig:glaw-opening）。

::: figure fig:glaw-opening {fig=t4-glaw-opening width=0.95}
$y^2 = x^3 - 2$上的群律。左图：过$P = (3, 5)$和$Q = 2P$的弦与曲线第三次交于$P * Q$，过该点的竖直线给出$P + Q = 3P$，且$x = 164323/29241$。右图：$P$处的切线与曲线交于$P * P$，它的对称点是$2P = (129/100, -383/1000)$。
:::

本章证明“三点法则，然后反射”能使曲线上的点构成阿贝尔群，无穷远点$O$为零元。结合律是难点，其依据是凯利与巴查拉奇关于两条三次曲线相交于九个点的定理。

群律由此得到计算机可在任意域上执行的公式。本章对特征为2和3的情况建立了通用的 Weierstrass 方程，包括它的判别式$\Delta$和 j 不变量。

Nagell 算法把费马三次方程$x^3 + y^3 = z^3$化为$y^2 = x^3 - 432$。在$\mathbb{R}$上，该群是一个圆或两个圆；在$\mathbb{C}$上是一个环面；在$\mathbb{F}_5$上，曲线$y^2 = x^3 + x + 1$的群是由九个点组成的循环群。

## 目标

学完本章后，你可以：

- 通过图示和公式做点的加法与倍点；
- 证明椭圆曲线上的点构成一个阿贝尔群；
- 叙述 Cayley-Bacharach 定理，并对处于一般位置的九点证明它；
- 计算 Weierstrass 方程的判别式和 j 不变量；
- 把 Weierstrass 方程化为简式，并判断两条曲线何时同构；
- 把有有理拐点的三次曲线化为 Weierstrass 形式；
- 描述$E(\mathbb{R})$和$E(\mathbb{C})$，并为一个小素数$p$计算$E(\mathbb{F}_p)$。

## 先决条件

第一章要求了解射影平面（@def:cubc-projective-plane）、非奇异三次曲线（@prop:cubc-weierstrass-smooth）、直线与三次曲线交于三点这一事实（@thm:cubc-line-cubic）以及弦切规则（@def:cubc-chord-tangent）。A3 部分要求了解阿贝尔群、循环群和@thm:fab-structure。A5 部分要求了解有限域（@thm:ffld-existence）和多项式的判别式（@def:cgal-discriminant）。N5 部分要求了解$\mathbb{C}$上的椭圆曲线$y^2 = 4x^3 - g_2x - g_3$（@def:ell-elliptic-curve）、它的加法定理（@thm:ell-addition）以及复环面$\mathbb{C}/\Lambda$。
