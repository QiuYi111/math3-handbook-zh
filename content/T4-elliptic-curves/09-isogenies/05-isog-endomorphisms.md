---
title: 自同态环
---

自同态的和与复合仍是自同态或零映射，因此它们构成一个环。

::: definition def:isog-endomorphism-ring (椭圆曲线的自同态环)
设$E$是定义在$K$上的椭圆曲线。椭圆曲线的**自同态环**$E$就是$\operatorname{End}(E) = \operatorname{Hom}(E, E)$，其中加法为$(\alpha + \beta)(P) = \alpha(P) + \beta(P)$，乘法为$\alpha\beta = \alpha \circ \beta$。它的单位构成$E$的自同构群$\operatorname{Aut}(E)$。
:::

环公理成立，因为每个$\alpha$都是同态。映射$n \mapsto [n]$是单射环同态$\mathbb{Z} \to \operatorname{End}(E)$。由于次数是乘性的，$\operatorname{End}(E)$没有零因子，并且$\operatorname{Hom}(E, E')$没有有限阶元素（@exr:isog-no-zero-divisors）。这里的自同态都定义在$\overline{K}$上。

## 可能的环

::: theorem thm:isog-endomorphism-classification (自同态环)
设$E$是定义在$K$上的椭圆曲线，且$\alpha \in \operatorname{End}(E)$。

1. $t = \alpha + \hat{\alpha}$是整数，且$\alpha^2 - t\alpha + \deg \alpha = 0$。若$\alpha \notin \mathbb{Z}$，则$t^2 < 4\deg \alpha$，并且$\mathbb{Z}[\alpha]$同构于$\mathbb{Z}[T]/(T^2 - tT + \deg \alpha)$，后者是虚二次域的一个子环。
2. 环$\operatorname{End}(E)$是$\mathbb{Z}$，或是某个虚二次数域中的序，或是$\mathbb{Q}$上某个定四元数代数中的序。
3. 若$p = 0$，则$\operatorname{End}(E)$是交换的。对于$\mathbb{F}_q$上的$E$，它是四元数代数中的序，当且仅当$E$是超奇异的。
:::

这里，*序*是指一个子环；它作为自由$\mathbb{Z}$-模，秩等于该代数的维数。$\mathbb{Q}$上的定四元数代数有一组基$1, \beta, \gamma, \beta\gamma$，满足$\beta^2 = a$、$\gamma^2 = b$和$\gamma\beta = -\beta\gamma$，其中$a$和$b$是负有理数。我们证明第1部分和第3部分中$K \subseteq \mathbb{C}$的情形，其余内容引用。

::: proof
1. 设$d = \deg \alpha$。由@thm:isog-dual得$\widehat{1 - \alpha}(1 - \alpha) = (1 - \hat{\alpha})(1 - \alpha) = 1 - (\alpha + \hat{\alpha}) + d$。所以$\alpha + \hat{\alpha} = 1 + d - \deg(1 - \alpha)$是一个整数$t$，且$\alpha^2 - t\alpha + d = \alpha^2 - (\alpha + \hat{\alpha})\alpha + \hat{\alpha}\alpha = 0$。由@prop:isog-deg-quadratic中$B$的定义，得$B(1, -\alpha) = \deg(1 - \alpha) - 1 - d = -t$，于是由双线性得$B(1, \alpha) = t$。因此
$$ \deg(m - n\alpha) = m^2 - tmn + dn^2 \geq 0 $$
对所有整数$m, n$，并且由同一命题得$t^2 \leq 4d$。若$t^2 = 4d$，则$\deg(t - 2\alpha) = t^2 - 2t^2 + 4d = 0$，所以$2\alpha = [t]$。若$t$为奇数，则$[t]$是$E[2]$上的双射，而$2\alpha$消去$E[2]$。因此$t$是偶数，而$2(\alpha - t/2) = 0$给出$\alpha = t/2 \in \mathbb{Z}$。于是对$\alpha \notin \mathbb{Z}$有$t^2 < 4d$。则该型是正定的，并且除非$m = n = 0$，有$m - n\alpha \neq 0$。$\mathbb{Z}[T]/(T^2 - tT + d)$中的每个元素都是某个$m - nT$，所以$\mathbb{Z}[\alpha]$同构于该环，而这个环嵌入$\mathbb{Q}(\sqrt{t^2 - 4d})$。

3. 若$K \subseteq \mathbb{C}$，则$\mathbb{C}$上的每条曲线同态都来自对应环面之间的全纯映射[@silverman2009，定理 VI.4.1]。由@thm:ctor-maps，$\operatorname{End}(E)$就是由$c\Lambda \subseteq \Lambda$满足$c \in \mathbb{C}$的元素构成的环，它是交换的。

其余结论见[@silverman2009，第 III.9 节]，即秩的界 4、三种情形的列表，以及特征 0 的一般域情形。与超奇异曲线的联系见[@silverman2009，定理 V.3.1]，由德林发现[@deuring1941]。
:::

对于$\mathbb{F}_q$上的$\varphi$，第1部分为@lem:ecff-char-poly。对于$\mathbb{F}_5$上的$y^2 = x^3 + x + 1$，它写为$\varphi^2 + 3\varphi + 5 = 0$，所以$\varphi$的表现像$(-3 \pm \sqrt{-11})/2$。

## 额外的自同态

设$E$为$y^2 = x^3 - x$，其中$i \in \overline{K}$是$-1$的一个平方根。自同态$[i](x, y) = (-x, iy)$的度为 1，且$[i]^2 = [-1]$（@exr:isog-i-squared）。因此$a + bi \mapsto a + b[i]$是环同态$\mathbb{Z}[i] \to \operatorname{End}(E)$。这里$t = 0$，所以$\deg(a + b[i]) = a^2 + b^2$，该同态是单射，且$1 + [i]$的度为 2。它的核是满足$(-x, iy) = (x, -y)$的点集，即$\{O, (0, 0)\}$。

这就是从@prop:isog-two-isogeny到$y^2 = x^3 + 4x$的2-同源$\phi$的核。所以由@lem:isog-factor得$1 + [i] = \lambda\phi$，其中$\lambda$的度为 1。代入$u = 1 + i$，于是$u^4 = -4$，映射$\lambda(x, y) = (x/u^2, \ y/u^3)$把$y^2 = x^3 + 4x$送到$y^2 = x^3 - x$。在第八章的环面上，$[i]$是四分之一转$z \mapsto iz$（@fig:isog-i-action）。

::: figure fig:isog-i-action {fig=t4-isog-i-action width=0.7}
$y^2 = x^3 - x$上的自同态$[i]$，经过缩放后，作用在它的环面$\mathbb{C}/(\mathbb{Z} + \mathbb{Z}i)$上。乘以$i$会把实线方块绕 0 旋转四分之一圈，变成虚线方块。在 4 个阶整除 2 的点中，它固定两个带圈的点和$0$$(1 + i)/2$，它们对应曲线上的$O$和$(0, 0)$。它交换$1/2$和$i/2$，后者对应曲线上的$(1, 0)$和$(-1, 0)$。$1 + [i]$的核是$\{0, (1 + i)/2\}$。
:::

在$\mathbb{F}_5$上，第9.3节的两个3次同源都属于$\mathbb{Z}[\varphi]$。由@lem:ecff-char-poly得$\deg(r + s\varphi) = r^2 - 3rs + 5s^2$。所以$2 + \varphi$和$1 + \varphi$的度都是 3，且二者都是可分的。

1. 在$E(\mathbb{F}_5)$上，映射$\varphi$是恒等映射，所以$(2 + \varphi)P = 3P$，其核为$\{O, (2, \pm1)\}$。由@lem:isog-factor知，$2 + \varphi$是Vélu同源到$y^2 = x^3 + x + 4$之后再接一个同构回到$E$。
2. 若$y^2 = 3$，则$y^4 = 9 = -1$在$\mathbb{F}_5$中，因此$y^5 = -y$且$\varphi(1, y) = (1, -y)$。所以$\{O, (1, \pm\sqrt3)\}$是$1 + \varphi$的核。兰兰的内射有此核，是$(1 + \varphi)$倍的自同构，即$\pm1$，因为$j = 2$[@silverman2009，定理III.10.1]。兰兰的映射将$(0, 1)$映射到$(4, 2) = 2(0, 1) = (1 + \varphi)(0, 1)$，因此它是$1 + \varphi$。

## 一个非交换环

由@prop:ecff-x3-minus-x，当$p \equiv 3 \pmod 4$时，$y^2 = x^3 - x$在$\mathbb{F}_p$上是超奇异的。于是$i \notin \mathbb{F}_p$，所以$i^p = -i$。设$\varphi$是$\mathbb{F}_p$上的弗罗贝尼乌斯自同态。则
$$ \varphi[i](x, y) = (-x^p, \ i^py^p) = (-x^p, -iy^p) , \qquad [i]\varphi(x, y) = (-x^p, \ iy^p) . $$
所以 $\varphi[i] = -[i]\varphi$。由于 $[i]\varphi \neq 0$且 $\operatorname{End}(E)$中没有阶为 2 的元素，两个乘积不同。迹是 $a_p = 0$，因此 $\varphi^2 = -p$。由 $\beta = [i]$和 $\gamma = \varphi$可得 $\beta^2 = -1$、$\gamma^2 = -p$和 $\gamma\beta = -\beta\gamma$。非交换环既不是 $\mathbb{Z}$，也不是域中的整环。因此由 @thm:isog-endomorphism-classification的第 2 部分可知，$\operatorname{End}(E)$是四元数代数中的整环，正如第 3 部分对超奇异曲线的预测所示。@exr:isog-deuring1941计算了 $\mathbb{Z} + \mathbb{Z}\beta + \mathbb{Z}\gamma + \mathbb{Z}\beta\gamma$上的度。

::: check chk:isog-endomorphisms
1. 求$t$，以及@thm:isog-endomorphism-classification中第一部分的二次方程对于$\alpha = 1 + [i]$在$y^2 = x^3 - x$上的表达式。
2. 在$\mathbb{F}_5$上，求$\deg(1 - \varphi)$关于$y^2 = x^3 + x + 1$，并说明其意义。
3. 为何$[i]$与$\varphi$在$y^2 = x^3 - x$上关于$\mathbb{F}_p$可交换，当且仅当$p \equiv 1 \pmod 4$？
:::
