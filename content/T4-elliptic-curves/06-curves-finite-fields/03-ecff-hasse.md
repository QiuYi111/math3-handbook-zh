---
title: 哈塞界
---

证明的思路很短。计数$\#E(\mathbb{F}_q)$就是$\varphi - 1$的核的大小。这个大小等于$\varphi - 1$的次数，而每个自同态都对应一个次数。次数表现为长度的平方，所以柯西-施瓦茨不等式用$\deg \varphi = q$和$\deg 1 = 1$来界定$\deg(\varphi - 1)$。

## 自同态的次数

设$\psi \neq 0$是$E$的一个自同态。由于$\psi(-P) = -\psi(P)$，并且第一个坐标为$x(P)$的点只有$P$和$-P$，所以值$x(\psi(P))$只依赖于$x(P)$。第9章证明它是$x(P)$的有理函数。

::: definition def:ecff-degree (次数与可分离性)
设$\psi \neq 0$是$E$的自同态，并设$r = u/v$（其中$u, v \in \overline{\mathbb{F}}_q[x]$互素）是这样的有理函数：当$P$和$\psi(P)$都不是$O$时，有$x(\psi(P)) = r(x(P))$。$\psi$的*次数*定义为$\deg \psi = \max(\deg u, \deg v)$。当导数$r'$不为零时，自同态$\psi$称为*可分的*。我们规定$\deg 0 = 0$。这些与[@silverman2009，第III.4节]中所用的扩张次数$[\overline{\mathbb{F}}_q(E) : \psi^*\overline{\mathbb{F}}_q(E)]$和可分性一致。
:::

对于$\varphi$，这个函数是$r = x^q$，所以$\deg \varphi = q$，且$r' = qx^{q-1} = 0$：弗罗贝尼乌斯是不可分的。对于$y^2 = x^3 + ax + b$，@prop:glaw-formulas中的倍点公式给出
$$ x(2P) = \frac{x^4 - 2ax^2 - 8bx + a^2}{4(x^3 + ax + b)} , $$
所以当$p \ge 5$时，有$\deg 2 = 4$。我们采用以下事实，不再证明。

::: proposition prop:ecff-degree (关于次数的事实)
设$E$是$\mathbb{F}_q$上的椭圆曲线，设$\psi$、$\chi$是$E$的自同态。

(a) $\deg(\psi\chi) = \deg \psi \cdot \deg \chi$，并且对$m \in \mathbb{Z}$有$\deg m = m^2$，以及$\deg \varphi = q$，当$\psi \neq 0$时还有$\deg \psi \ge 1$。

(b) 若$\psi \neq 0$，则它的核至多有$\deg \psi$个点，当$\psi$可分时取等号。对满足$p \nmid r$的整数$r$和$s$，自同态$r + s\varphi$是可分的。

(c) 存在一个自同态$\hat{\psi}$，称为$\psi$的对偶，满足$\hat{\psi}\psi = \psi\hat{\psi} = \deg \psi$。此外，对$m \in \mathbb{Z}$有$\widehat{\psi + \chi} = \hat{\psi} + \hat{\chi}$、$\widehat{\psi\chi} = \hat{\chi}\hat{\psi}$和$\hat{m} = m$。

(d) 若$p \nmid n$，则$E[n] \cong \mathbb{Z}/n \times \mathbb{Z}/n$。群$E[p]$要么是平凡群，要么是阶为$p$的循环群。
:::

::: proof
第9章从三个引用的结果推出这些事实：不可分同源的对偶、求和法则$\widehat{\psi + \chi} = \hat{\psi} + \hat{\chi}$，以及求和不变微分的影响。见[@silverman2009，第III.4至III.6节]的(a)、(c)、(d)，以及[@silverman2009，第III.5节]中(b)里$r + s\varphi$的可分性。
:::

## 次数作为二次型

::: lemma lem:ecff-quadratic (次数是正定二次型)
对于满射$\psi$和$\chi$，有$B(\psi, \chi) = \deg(\psi + \chi) - \deg \psi - \deg \chi$。则$B(\psi, \chi) = \hat{\psi}\chi + \hat{\chi}\psi$为整数，$B$是反对称且双线性的，且
$$ B(\psi, \chi)^2 \le 4 \deg \psi \deg \chi . $$ {#eq:ecff-cauchy-schwarz}
:::

::: proof
由@prop:ecff-degree(c)，
$$ \deg(\psi + \chi) = (\hat{\psi} + \hat{\chi})(\psi + \chi) = \hat{\psi}\psi + \hat{\psi}\chi + \hat{\chi}\psi + \hat{\chi}\chi = \deg \psi + \hat{\psi}\chi + \hat{\chi}\psi + \deg \chi . $$
中间这一步利用了复合运算对加法的分配性质：$\alpha(\beta + \gamma) = \alpha\beta + \alpha\gamma$，因为$\alpha$是同态，且$(\beta + \gamma)\alpha = \beta\alpha + \gamma\alpha$由和的定义得出。所以$B(\psi, \chi) = \hat{\psi}\chi + \hat{\chi}\psi$。其余三项都是整数，因此这个内射是整数。该公式在$\psi$和$\chi$之间对称，并且关于$\chi$线性，因为$\widehat{\chi_1 + \chi_2} = \hat{\chi}_1 + \hat{\chi}_2$。故$B$是双线性的。

对于整数$r$和$s$，双线性性质和$B(\psi, \psi) = \deg(2\psi) - 2\deg \psi = 2\deg \psi$给出
$$ 0 \le \deg(r\psi - s\chi) = r^2 \deg \psi - rs\,B(\psi, \chi) + s^2 \deg \chi . $$
右边的二次型$g(r, s)$在$\mathbb{Z}^2$上非负。由于$g(r/t, s/t) = g(r, s)/t^2$，它在$\mathbb{Q}^2$上非负，并由连续性可知在$\mathbb{R}^2$上非负。若$\deg \psi = 0$，则$\psi = 0$成立，且@eq:ecff-cauchy-schwarz两边都为零。否则令$s = 1$：关于$r$的多项式$g(r, 1)$没有两个不同的实根，因此其判别式$B(\psi, \chi)^2 - 4\deg \psi \deg \chi$至多为0。
:::

## 界限

::: theorem thm:ecff-hasse (哈塞界)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线。则
$$ |q + 1 - \#E(\mathbb{F}_q)| \le 2\sqrt{q} . $$
:::

::: proof
由@prop:ecff-frobenius-hom(c)，$E(\mathbb{F}_q)$是$\varphi - 1$的核。由于$\varphi \neq 1$（它将$E(\mathbb{F}_q)$外的点映射），@prop:ecff-degree(b)结合$r = -1$与$s = 1$可知，内态射$\varphi - 1$是分离的。因此$\#E(\mathbb{F}_q) = \deg(\varphi - 1)$。由$B$的定义、双线性性质及@prop:ecff-degree(a)，
$$ \deg(\varphi - 1) = \deg \varphi + \deg(-1) + B(\varphi, -1) = q + 1 - B(\varphi, 1) . $$
因此 $a = q + 1 - \#E(\mathbb{F}_q) = B(\varphi, 1)$。现在 @eq:ecff-cauchy-schwarz与$\psi = \varphi$及$\chi = 1$结合得$a^2 \le 4q \cdot 1$。
:::

这是**哈塞界**。对于素数$q = p$，不等式是严格的，因为$a^2 = 4p$会使$4p$成为平方数。对于$q = p^2$，可以出现等号。曲线$y^2 = x^3 - x$在$\mathbb{F}_9$上有16个点，所以$a = 10 - 16 = -6 = -2\sqrt{9}$。

该证明也说明了$a$是什么。由于$a = B(\varphi, 1)$，公式@lem:ecff-quadratic给出了下一个引理。

::: lemma lem:ecff-char-poly (弗罗贝尼乌斯多项式)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线，其迹为$a$。则$\varphi + \hat{\varphi} = a$且
$$ \varphi^2 - a\varphi + q = 0 $$ {#eq:ecff-char-poly}
作为内射。对于整数 $r$ 和 $s$，$\deg(r + s\varphi) = r^2 + ars + qs^2$。
:::

::: proof
由@lem:ecff-quadratic，得$a = B(\varphi, 1) = \hat{\varphi} \cdot 1 + \hat{1} \cdot \varphi = \hat{\varphi} + \varphi$。将$\hat{\varphi} = a - \varphi$右边乘以$\varphi$。由于$\hat{\varphi}\varphi = \deg \varphi = q$，因此得到$q = a\varphi - \varphi^2$。对于最后的结论，双线性性质给出$\deg(r + s\varphi) = r^2 \deg 1 + rs\,B(1, \varphi) + s^2 \deg \varphi = r^2 + ars + qs^2$。
:::

对于$y^2 = x^3 + x + 1$除以$\mathbb{F}_5$，这表示为$\varphi^2 + 3\varphi + 5 = 0$。关于点$(0, 1)$：$\varphi(0, 1) = (0, 1)$，因此左边是$(1 + 3 + 5)(0, 1) = 9(0, 1) = O$，因为该群的阶为9。

## 误差的分布

Hasse界给出$a_p/(2\sqrt{p})$在$[-1, 1]$中，于是存在角$\theta_p \in [0, \pi]$使$a_p = 2\sqrt{p}\cos\theta_p$。Mikio Sato和John Tate在1963年前后猜想这些角如何分布。对于$\mathbb{Q}$上无复乘的曲线，值$\cos\theta_p$在$[-1, 1]$上应具有密度$\tfrac{2}{\pi}\sqrt{1 - t^2}$。这就是Sato-Tate定理。其证明由Barnet-Lamb、Geraghty、Harris和Taylor于2011年在Clozel、Harris、Shepherd-Barron和Taylor工作的基础上完成。曲线$y^2 + y = x^3 - x$没有复乘，@fig:ecff-sato-tate将其值与半圆作比较。

::: figure fig:ecff-sato-tate {fig=t4-ecff-sato-tate width=0.85}
由@fig:ecff-counts的 1228 个值$a_p/(2\sqrt{p})$构成的直方图，共分十个宽度为$0.2$的箱，缩放至面积为 1，旁边是半圆密度$\tfrac{2}{\pi}\sqrt{1 - t^2}$。
:::

::: check chk:ecff-hasse
1. 哪些整数可以由哈塞界$\#E(\mathbb{F}_7)$？
2. 计算过$\mathbb{F}_q$的曲线在迹为$a$时的$\deg(1 + \varphi)$，并与$\#E(\mathbb{F}_q)$进行比较。
3. 对于$y^2 = x^3 - x$除以$\mathbb{F}_7$，写出关系式@eq:ecff-char-poly。
:::
