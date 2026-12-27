---
title: ζ函数与扩张域上的点
---

定义在$\mathbb{F}_q$上的曲线，也可看作每个有限扩张$\mathbb{F}_{q^n}$上的曲线。点数$N_n = \#E(\mathbb{F}_{q^n})$构成一个序列，本节说明单个值$a$就能确定整个序列。

## 扩张域上的点

设$E$是$\mathbb{F}_q$上的椭圆曲线，其迹为$a$。由哈塞界，多项式$T^2 - aT + q$的判别式$a^2 - 4q \le 0$。所以它的根是一对共轭复数$\alpha$和$\bar{\alpha}$，当$a^2 = 4q$时二者相等，并且
$$ \alpha + \bar{\alpha} = a , \qquad \alpha\bar{\alpha} = q , \qquad |\alpha| = \sqrt{q} . $$

::: theorem thm:ecff-extension-count (扩张域上的点)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线，其迹为$a$，令$\alpha$、$\bar{\alpha}$为$T^2 - aT + q$的根。则对任意$n \ge 1$，
$$ \#E(\mathbb{F}_{q^n}) = q^n + 1 - \alpha^n - \bar{\alpha}^n . $$ {#eq:ecff-extension-count}
:::

::: proof
由@prop:ecff-frobenius-hom(c)，$E(\mathbb{F}_{q^n})$是$\varphi^n - 1$的核。幂$\varphi^n$为$(x, y) \mapsto (x^{q^n}, y^{q^n})$，即曲线$E$在$\mathbb{F}_{q^n}$上的弗罗贝尼乌斯自同态。由@prop:ecff-degree(b)在$\mathbb{F}_{q^n}$上成立（取$r = -1$和$s = 1$），自同态$\varphi^n - 1$可分。所以$\#E(\mathbb{F}_{q^n}) = \deg(\varphi^n - 1)$。

多项式$T^2 - aT + q$是首一多项式，系数为整数，因此在$\mathbb{Z}[T]$中可作除法。
$$ T^n - 1 = (T^2 - aT + q)\,g(T) + vT + u $$
设$g \in \mathbb{Z}[T]$且$u, v \in \mathbb{Z}$。代入$\varphi$。$\varphi$的幂可交换，由@eq:ecff-char-poly知$\varphi^2 - a\varphi + q = 0$，因此$\varphi^n - 1 = u + v\varphi$。改代入$\alpha$和$\bar{\alpha}$：$\alpha^n - 1 = u + v\alpha$和$\bar{\alpha}^n - 1 = u + v\bar{\alpha}$。由@lem:ecff-char-poly，
$$ \deg(\varphi^n - 1) = u^2 + auv + qv^2 = (u + v\alpha)(u + v\bar{\alpha}) = (\alpha^n - 1)(\bar{\alpha}^n - 1) , $$
因为$(u + v\alpha)(u + v\bar{\alpha}) = u^2 + uv(\alpha + \bar{\alpha}) + v^2\alpha\bar{\alpha}$。展开并代入$\alpha^n\bar{\alpha}^n = q^n$，得@eq:ecff-extension-count。
:::

这些和$t_n = \alpha^n + \bar{\alpha}^n$是整数。它们从$t_0 = 2$和$t_1 = a$开始，并满足$t_n = a t_{n-1} - q t_{n-2}$，因为$\alpha^2 = a\alpha - q$。所以$t_2 = a^2 - 2q$和$t_3 = a^3 - 3qa$。

对于$y^2 = x^3 + x + 1$在$\mathbb{F}_5$上，我们有$a = -3$和$\alpha = (-3 + i\sqrt{11})/2$。于是$t_2 = 9 - 10 = -1$和$t_3 = -27 + 45 = 18$。因此$\#E(\mathbb{F}_{25}) = 26 + 1 = 27$，这正是@sec:ecff-frobenius中所计，并且$\#E(\mathbb{F}_{125}) = 126 - 18 = 108$。直接计数$\mathbb{F}_{125}$上的点也得到 108。对于$y^2 = x^3 - x$在$\mathbb{F}_7$上，迹为 0，所以$\alpha = i\sqrt{7}$、$t_2 = -14$和$\#E(\mathbb{F}_{49}) = 50 + 14 = 64$。

## zeta 函数

设$\mathbb{Q}[[T]]$为有理系数形式幂级数环。对于常数项为 0 的级数$f$，令$\exp(f) = \sum_{k \ge 0} f^k/k!$。 $\exp(f)$的每个系数都是有限和，且$\exp(f + g) = \exp(f)\exp(g)$。

::: definition def:ecff-zeta (曲线的ζ函数)
设$E$是椭圆曲线，定义在$\mathbb{F}_q$上，令$N_n = \#E(\mathbb{F}_{q^n})$。曲线$E$在$\mathbb{F}_q$上的**ζ函数**是级数
$$ Z(E/\mathbb{F}_q, T) = \exp\Big( \sum_{n \ge 1} \frac{N_n}{n} T^n \Big) \in \mathbb{Q}[[T]] . $$
:::

同样的定义适用于任何定义在$\mathbb{F}_q$上的曲线。射影直线在$\mathbb{F}_{q^n}$上有$q^n + 1$个点，下一证明表明其ζ函数为$1/((1 - T)(1 - qT))$。

::: theorem thm:ecff-zeta-rational (zeta函数是有理函数)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线，其迹为$a$。则
$$ Z(E/\mathbb{F}_q, T) = \frac{1 - aT + qT^2}{(1 - T)(1 - qT)} . $$ {#eq:ecff-zeta-rational}
它作为有理函数满足$Z(E/\mathbb{F}_q, 1/(qT)) = Z(E/\mathbb{F}_q, T)$。
:::

::: proof
在$\mathbb{C}[[T]]$中工作。对复数$c$，令$L_c = \sum_{n \ge 1} c^n T^n/n$和$g = \exp(L_c)$。$\exp(f)$的导数为$f'\exp(f)$，所以$g' = g \sum_{n \ge 1} c^n T^{n-1} = cg/(1 - cT)$。于是$h = (1 - cT)g$有$h' = -cg + (1 - cT)g' = 0$且常数项为 1，所以$h = 1$和$\exp(L_c) = 1/(1 - cT)$。

由@thm:ecff-extension-count，$\sum_n N_n T^n/n = L_q + L_1 - L_\alpha - L_{\bar{\alpha}}$。由于$\exp$将和转化为积，
$$ Z(E/\mathbb{F}_q, T) = \frac{(1 - \alpha T)(1 - \bar{\alpha}T)}{(1 - T)(1 - qT)} , $$
并且 $(1 - \alpha T)(1 - \bar{\alpha}T) = 1 - aT + qT^2$。对于最后一个结论，将 $Z(E/\mathbb{F}_q, 1/(qT))$ 的分子和分母同时乘以 $qT^2$。分子变为 $qT^2 - aT + 1$，分母变为 $(qT - 1)(T - 1)$。
:::

所以整个序列$N_1, N_2, \dots$由$N_1$编码。对于$y^2 = x^3 - x$在$\mathbb{F}_7$上，ζ函数是$(1 + 7T^2)/((1 - T)(1 - 7T))$。

## 关于 E 的黎曼假设

令$s$为复数，令$T = q^{-s}$，则$\zeta_E(s) = Z(E/\mathbb{F}_q, q^{-s})$是$s$的函数。它起着黎曼ζ函数的作用。@thm:ecff-zeta-rational的函数方程把$s$和$1 - s$联系起来，因为$1/(q \cdot q^{-s}) = q^{-(1 - s)}$。

$\zeta_E$的零点是$s$中具有$1 - \alpha q^{-s} = 0$或$1 - \bar{\alpha}q^{-s} = 0$的项，即$q^s = \alpha$或$q^s = \bar{\alpha}$。由于$|q^s| = q^{\operatorname{Re} s}$和$|\alpha| = |\bar{\alpha}| = \sqrt{q}$，每一个零点都有$\operatorname{Re} s = \tfrac12$。这相当于黎曼假设。它等价于哈塞界。若$a^2 > 4q$，则$T^2 - aT + q$的根为实数且互异，其乘积为$q$，因此其中一个根的绝对值大于$\sqrt{q}$。@fig:ecff-roots展示了在$\mathbb{F}_5$上出现的迹的根。

::: figure fig:ecff-roots {fig=t4-ecff-roots width=0.7}
当$\mathbb{F}_5$上允许的迹$a = -4, \dots, 4$取遍九个值时，多项式$T^2 - aT + 5$的 18 个根$\alpha$、$\bar{\alpha}$在复平面上的位置。它们全都落在半径为$\sqrt{5}$的圆上，其中$a$对应的那一对根，其实部为$a/2$。$y^2 = x^3 + x + 1$的那一对根$(-3 \pm i\sqrt{11})/2$用标记标出。
:::

兰兰（Weil）证明了：对于$\mathbb{F}_q$上任意亏格为$g$的光滑射影曲线$C$，这些结论都成立。ζ函数是$P(T)/((1 - T)(1 - qT))$，其中$P \in \mathbb{Z}[T]$的次数为$2g$，其根的绝对值为$1/\sqrt{q}$。当$g = 1$时，这正是@thm:ecff-zeta-rational，即哈塞界。1949 年，Weil 猜想这些结论对任意维数的代数簇也成立[@weil1949]。Bernard Dwork 于 1960 年证明了有理性，Pierre Deligne 于 1974 年证明了黎曼假设的类比。

::: check chk:ecff-zeta
1. 求 $\#E(\mathbb{F}_{125})$，其中$y^2 = x^3 - x$在$\mathbb{F}_5$上有 8 个点。
2. 一条定义在$\mathbb{F}_5$上的曲线有$\alpha = 2 + i$。它在$\mathbb{F}_5$和$\mathbb{F}_{25}$上分别有多少个点？
3. 写$Z(E/\mathbb{F}_5, T)$为$y^2 = x^3 + x + 1$。
:::
