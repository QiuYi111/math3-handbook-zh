---
title: 平方根与二次方程
---

方程$z^2 = -9$没有实数解。在$\mathbb{C}$中，它有两个解：$(3i)^2 = 9i^2 = -9$和$(-3i)^2 = 9i^2 = -9$。没有其他解。若$z^2 = -9$，则$z^2 - (3i)^2 = 0$，因此$(z - 3i)(z + 3i) = 0$。两个复数的乘积为0，当且仅当其中一个为0。确实，若$uv = 0$且$u \ne 0$，则$v = \frac{1}{u}\,uv = 0$。所以$z = 3i$或$z = -3i$。

## 负数的平方根

::: definition def:cx-sqrt-negative (负数的平方根)
对于一个实数 $a > 0$，
$$ \sqrt{-a} = i\sqrt{a}. $$
:::

::: lean def:cx-sqrt-negative
:::

所以$\sqrt{-9} = 3i$，$\sqrt{-121} = 11i$和$\sqrt{-2} = i\sqrt{2}$。数$\sqrt{-a}$是$z^2 = -a$的一个解，$-\sqrt{-a} = -i\sqrt{a}$是另一个解。这与正数的情况相同：$\sqrt{9}$是3，$x^2 = 9$的另一个解是$-3$。

前面卷册中给出的规则$\sqrt{a}\sqrt{b} = \sqrt{ab}$仅对$a, b \ge 0$成立。当两个数中有一个为负数时，该规则也成立。当两个数都为负数时，该规则不成立。

::: pitfall pit:cx-root-product (两个负数平方根的乘积)
$\sqrt{-4} \cdot \sqrt{-9}$是$-6$，不是$6$。由@def:cx-sqrt-negative，
$$ \sqrt{-4} \cdot \sqrt{-9} = 2i \cdot 3i = 6i^2 = -6, \qquad \text{but} \qquad \sqrt{(-4)(-9)} = \sqrt{36} = 6. $$
所以当$a$和$b$都是负数时，$\sqrt{a}\sqrt{b} = \sqrt{ab}$不成立。计算$\sqrt{-a}$之前，先把它写成$i\sqrt{a}$。
:::

## 二次方程

以前学过的二次公式，在判别式$D = b^2 - 4ac$为0或正数时，能解出$az^2 + bz + c = 0$。在复数范围内，判别式$D$为负数时它也能用。

::: theorem thm:cx-quadratic (具有负判别式的二次方程)
设$a$、$b$和$c$为实数，且满足$a \ne 0$，并设$D = b^2 - 4ac < 0$。则方程$az^2 + bz + c = 0$有且仅有两个复数解。
$$ z = \frac{-b + i\sqrt{-D}}{2a} \qquad \text{and} \qquad z = \frac{-b - i\sqrt{-D}}{2a}, $$ {#eq:cx-quadratic-formula}
它们是彼此的共轭。
:::

::: proof
像处理实数那样配方：
$$ az^2 + bz + c = a\left[\left(z + \frac{b}{2a}\right)^2 - \frac{D}{4a^2}\right]. $$
设$w = z + \frac{b}{2a}$，设$r = \frac{\sqrt{-D}}{2a}$是实数，则$\frac{D}{4a^2} = -r^2 = (ir)^2$。因为$a \ne 0$，方程成立当且仅当$w^2 - (ir)^2 = 0$，即当$(w - ir)(w + ir) = 0$。所以$w = ir$或$w = -ir$，即$z = -\frac{b}{2a} \pm ir$。这两个数就是@eq:cx-quadratic-formula中的两个数。它们的实部都是$-\frac{b}{2a}$，虚部互为相反数，所以互为共轭。因为$r \ne 0$，它们不相等。
:::

::: lean thm:cx-quadratic
:::

所以，在$\mathbb{C}$中，每一个具有实系数的二次方程都有解：当$D > 0$时有两个实数解，当$D = 0$时有一个重实数解，当$D < 0$时有一对共轭复数解（@fig:cx-parabolas）。

::: figure fig:cx-parabolas {fig=s23-cx-parabolas width=0.95}
抛物线$y = x^2 - 2x + c$及其顶点。(a) 对于$c = -3$，图象与$x$轴交于$-1$和$3$。(b) 对于$c = 1$，它与轴在$1$处相切。(c) 对于$c = 5$，它与轴不相交，$x^2 - 2x + 5 = 0$的解是$1 \pm 2i$。实部 1 是顶点的$x$，顶点的高度是$4 = 2^2$。
:::

::: example ex:cx-quadratic
解$z^2 - 2z + 5 = 0$。这里$D = 4 - 20 = -16$和$\sqrt{16} = 4$，所以
$$ z = \frac{2 \pm 4i}{2} = 1 \pm 2i. $$
验证：$(1 + 2i)^2 - 2(1 + 2i) + 5 = (-3 + 4i) - 2 - 4i + 5 = 0$。对于$2z^2 + 2z + 1 = 0$我们得到$D = 4 - 8 = -4$和$z = \frac{-2 \pm 2i}{4} = -\frac{1}{2} \pm \frac{1}{2}i$。
:::

韦达定理同样成立。若$z_1$和$z_2$是$az^2 + bz + c = 0$的解，则$az^2 + bz + c = a(z - z_1)(z - z_2)$，因此$z_1 + z_2 = -\frac{b}{a}$且$z_1 z_2 = \frac{c}{a}$。由@prop:cx-conj-rules得，一对共轭复数$p \pm qi$的和为$2p$，积为$p^2 + q^2$。

::: example ex:cx-from-roots
求一个具有实系数的二次方程，其解为$3 + i$。另一个解必须是共轭$3 - i$。两解之和为6，乘积为$9 + 1 = 10$，因此$z^2 - 6z + 10 = 0$。
:::

## 复数的平方根

每一个复数都有平方根，不仅限于负实数。我们用@eq:cx-equal来求它们。

::: example ex:cx-sqrt-3-4i
求所有满足$z^2 = 3 + 4i$的$z$。设$z = x + yi$，其中$x$和$y$为实数。则$z^2 = (x^2 - y^2) + 2xyi$，而我们需要
$$ x^2 - y^2 = 3, \qquad xy = 2. $$
解是两条曲线的交点（@fig:cx-sqrt-curves）。由第二个方程得$x \ne 0$，即$y = \frac{2}{x}$。代入第一个方程：$x^2 - \frac{4}{x^2} = 3$，所以$x^4 - 3x^2 - 4 = 0$，且$(x^2 - 4)(x^2 + 1) = 0$。由于$x$是实数，故$x^2 + 1 > 0$，因此$x^2 = 4$。于是$x = 2$，$y = 1$或$x = -2$，$y = -1$。$3 + 4i$的平方根是$2 + i$和$-2 - i$。检验：$(2 + i)^2 = 4 + 4i + i^2 = 3 + 4i$。
:::

::: figure fig:cx-sqrt-curves {fig=s23-cx-sqrt-curves width=0.5}
曲线$x^2 - y^2 = 3$和$xy = 2$在两点$(2, 1)$和$(-2, -1)$相交。它们给出$3 + 4i$的两个平方根$2 + i$和$-2 - i$。
:::

同样的方法可以求出每个非零复数的两个平方根（@exr:cx-sqrt-general）。有了它们，二次公式对复系数方程也适用（@exr:cx-complex-coefficients）。第七章给出了更快地求$x$和$y$的方法，第十一章说明任意次数的多项式方程都有复数解（代数基本定理）。

::: check chk:cx-quadratics
1. 解$z^2 = -25$和$z^2 + 8 = 0$。
2. 解 $z^2 + 4z + 13 = 0$。
3. 求一个具有实系数且解为$2 - 5i$的二次方程。
4. $\sqrt{-2} \cdot \sqrt{-8}$等于4吗？
:::
