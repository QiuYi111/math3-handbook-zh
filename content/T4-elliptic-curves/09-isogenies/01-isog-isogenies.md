---
title: 同源
---

本章中，$K$是一个特征为$p \neq 2$的域，允许$p = 0$，$\overline{K}$是$K$的一个代数闭包。定义在$K$上的椭圆曲线由一个方程给出
$$ E : \ y^2 = f(x) , \qquad f(x) = x^3 + a_2x^2 + a_4x + a_6 \in K[x] , $$ {#eq:isog-curve}
其中$f$在$\overline{K}$中有三个互异的根。在$y$中配方法是一种可允许的变换（@def:glaw-change），当且仅当$p \neq 2$成立，因此每条@def:glaw-elliptic-curve型曲线都具有这样的方程。特征为2时需使用长Weierstrass形式，相关内容参见[@silverman2009, 第三章]。

## 有理映射

函数域$\overline{K}(E)$是$\overline{K}[x, y]/(y^2 - f(x))$的分式域，见@cor:cubc-function-field。由于$f$在$\overline{K}(x)$中不是平方，$\overline{K}(E) = \overline{K}(x)(y)$在$\overline{K}(x)$上的次数为 2，并且每个$h \in \overline{K}(E)$都能唯一地写成$h = a + by$，其中$a, b \in \overline{K}(x)$。在$a$和$b$都有定义的点$P = (x_0, y_0)$处，我们令$h(P) = a(x_0) + b(x_0)y_0$。

非零的$h$仅在有限个点处为零。确实$N = a^2 - b^2f \neq 0$，因为$f$不是平方数，且$h(P) = 0$推出$N(x_0) = h(P)\,(a(x_0) - b(x_0)y_0) = 0$。

设$E' : y^2 = g(x)$为另一种形式为@eq:isog-curve的曲线。一个*有理映射*$\phi : E \to E'$是$\overline{K}(E)$中的元素对$(R_1, R_2)$，满足$R_2^2 = g(R_1)$。它在两者均有定义的地方将$P$映射到$(R_1(P), R_2(P))$。我们默认它可延拓至整个$E(\overline{K})$[@silverman2009, 第二章命题 II.2.1]。根据上一段内容，若两个有理映射在无穷多个点上相等，则它们相等。处处取值为$O'$的映射视为常数映射。当$R_1, R_2 \in K(E)$成立时，称该映射在$K$上定义。

::: definition def:isog-isogeny (同构)
设$E$和$E'$是定义在$K$上的椭圆曲线。一个**同态**$\phi : E \to E'$是非恒定的有理映射，将$O$映射到$O'$。当存在从$E$到$E'$的同态时，称这两条曲线是*同构的*。从$E$到自身的同态称为$E$的*内射*。
:::

1. 对于一个整数$n \neq 0$，**乘以n的映射**$[n] : E \to E$将$P$映射到$nP$。它是一个有理映射，由@prop:glaw-formulas给出。当$n$为奇数时，它保持阶为2的点不变，且@sec:isog-degree处理了$n = 2$及复合结构，因此它不是常值映射。它的核是点的群$E[n]$，这些点满足$nP = O$（@def:tors-torsion-point）。
2. 对于$E$除以$\mathbb{F}_q$，域@def:ecff-frobenius的弗罗贝尼乌斯自同态$\varphi(x, y) = (x^q, y^q)$是一个自同态。
3. 映射$\phi$（取自@prop:mord-two-isogeny）是从$y^2 = x^3 + ax^2 + bx$到$\bar{E}$的同源。对$y^2 = x^3 - x$，该映射是到$y^2 = x^3 + 4x$上的满射$\phi(x, y) = (x - 1/x, \ y(1 + 1/x^2))$（@fig:isog-opening）。
4. 如果$K$包含$-1$的平方根$i$，那么$[i](x, y) = (-x, iy)$是$y^2 = x^3 - x$的内射，因为$(iy)^2 = -(x^3 - x) = (-x)^3 - (-x)$。

平移$P \mapsto P + T$（其中$T \neq O$）不是同源，因为它移动了$O$。同源的定义并不要求$\phi$保持加法，而下一定理表明这一点会自动成立。

::: theorem thm:isog-homomorphism (同构是同态。)
设$\phi : E \to E'$是一个同态。则$\phi(P + Q) = \phi(P) + \phi(Q)$对所有$P, Q \in E(\overline{K})$成立。
:::

我们不在此处一般性地证明该定理；详见@silverman2009中的定理 III.4.8，该证明使用了除子类群。在$\mathbb{C}$的某个子域上，第八章的环面给出了一个证明（@exr:isog-homomorphism-tori）。对于$[n]$和$\varphi$，它由@prop:ecff-frobenius-hom得出，而对于 2-同构情形，则由@prop:mord-two-isogeny得出。

同源$\phi$的*核*$\ker \phi$是满足$\phi(P) = O'$的所有$P$组成的集合；由上面的定理，它是一个子群。第 6 章的自同态，就是这里的自同态再加上$0$。由$P \mapsto \phi(P) + \psi(P)$给出的和$\phi + \psi$若不是零映射，就是同源。我们用$\operatorname{Hom}(E, E')$表示由所有同源$E \to E'$连同$0$组成的群。由@sec:isog-degree，同源的复合仍是同源。像第 6 章那样，我们用$n$表示$[n]$，用$\psi\phi$表示$\psi \circ \phi$。

## 同态的形状

下一个引理证明了第六章所承诺的内容：$\phi(P)$的第一个坐标是$x(P)$的有理函数。

::: lemma lem:isog-form (等价映射的形式)
设$\phi : E \to E'$是曲线$y^2 = f(x)$与$y^2 = g(x)$之间的同态。则存在$r, s \in \overline{K}(x)$，其中$r$非常数，以及$s \neq 0$。
$$ \phi(x, y) = \bigl(r(x), \ y\,s(x)\bigr) , \qquad f(x)\,s(x)^2 = g(r(x)) . $$ {#eq:isog-form}
:::

::: proof
设$\sigma$是$\overline{K}(E)$关于$\overline{K}(x)$的自同构$a + by \mapsto a - by$。在坐标下，$h \circ [-1] = \sigma(h)$，因为$-(x, y) = (x, -y)$。记$\phi = (R_1, R_2)$。由@thm:isog-homomorphism知，对所有$P$有$\phi(-P) = -\phi(P)$，从而得到$\sigma(R_1) = R_1$和$\sigma(R_2) = -R_2$。写出$R_1 = a + by$，第一个方程说明$b = 0$，因此$R_1 = r(x)$。第二个方程说明$R_2$在$\overline{K}(x)$中无分量，故$R_2 = y\,s(x)$。关系$R_2^2 = g(R_1)$变为$f s^2 = g(r)$。

若$s = 0$，则$g(r) = 0$，所以$r$是$g$的根，且$\phi$为常数。若$r$为常数$c$，则$f s^2 = g(c)$，且$f$将是常数乘以平方。所以$r$不是常数，且$s \neq 0$。
:::

对于上面的$\phi$的$y^2 = x^3 - x$的同态，$r = (x^2 - 1)/x$和$s = (x^2 + 1)/x^2$。其核是$\{O, T\}$，包含$T = (0, 0)$，即$r$的极点处的点。分支上的点$P = (2, \sqrt6)$和卵形上的点$P + T = (-\tfrac12, \tfrac{\sqrt6}{4})$都映射到$(\tfrac32, \tfrac54\sqrt6)$。

$y^2 = x^3 - x$的每个2阶点都给出一个这类同源，分别映到三条不同的曲线（@fig:isog-kernel）。第9.3节给出了公式。

::: figure fig:isog-kernel {fig=t4-isog-kernel width=0.85}
实点为$y^2 = x^3 - x$及其三个阶为2的点$T_1 = (-1, 0)$、$T_2 = (0, 0)$和$T_3 = (1, 0)$。子群$\{O, T_k\}$是映射到名为$T_k$的曲线的2-同构的核：$y^2 = x^3 - 11x + 14$、$y^2 = x^3 + 4x$和$y^2 = x^3 - 11x - 14$。前一个和最后一个具有$j = 287496$，中间一个具有$j = 1728$。
:::

::: check chk:isog-isogenies
1. $(x, y) \mapsto (x + 1, y)$是否是从$y^2 = x^3 - x$到$y^2 = (x - 1)^3 - (x - 1)$的同态？它是否是曲线的同构？
2. 求@lem:isog-form中$r$和$s$在$[-1]$及$[i]$上的值，在$y^2 = x^3 - x$上。
3. 为何常值映射$E \to E'$取值为$O'$不是同构，尽管它是同态？
:::
