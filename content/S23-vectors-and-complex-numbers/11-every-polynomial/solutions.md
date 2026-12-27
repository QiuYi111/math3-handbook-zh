---
title: 答案与解法
---

## 自我检测

::: answer chk:fta-polynomials
1. 次数是 $2 + 1 = 3$，首项系数是 $1 \cdot 2 = 2$。
2. $(1 + i)^2 - 2(1 + i) + 2 = 2i - 2 - 2i + 2 = 0$，所以是的。由于$z^2 - 2z + 2 = (z - 1)^2 + 1 = (z - 1 - i)(z - 1 + i)$，因此$q(z) = z - 1 + i$。
3. $z^3 + 4z = z(z^2 + 4) = z(z - 2i)(z + 2i)$.
:::

::: answer chk:fta-fundamental
1. $2 + i$，由@thm:fta-conjugate-roots得出。
2. $z^2 + 2z + 5$的根是$-1 \pm 2i$，所以$z^2 + 2z + 5 = (z + 1 - 2i)(z + 1 + 2i)$。接下来，$x^3 - 8 = (x - 2)(x^2 + 2x + 4)$，而$x^2 + 2x + 4$有$b^2 - 4d = -12 < 0$。
3. 不对。第三个根（计重数）不可能是非实根，因为它的共轭将是第四个根。所以它必须是实根。因此它是第三个实根，或者两个实根中的一个具有重数$2$。
:::

::: answer chk:fta-winding
1. $M = |1| + |-3| = 4$ 和 $|a_2| = 1$。任何 $R > 4$ 都可以，例如 $R = 5$。
2. $L = |a_1| + |a_2| = 0 + 1 = 1$，以及 $r L = 1 < 3 = |a_0|$。由 @lem:fta-small可知，环绕数是 $0$。
3. 三、若根不在两个圆上：$4$个根在$|z| = 2$内，和$1$个在$|z| = 1$内。
:::

::: answer chk:fta-vieta
1. 和是 $-\frac{-2}{1} = 2$，积是 $(-1)^4\,\frac{5}{1} = 5$。
2. $(z - 1)(z + 1)(z - 2i) = (z^2 - 1)(z - 2i) = z^3 - 2iz^2 - z + 2i$.
3. $b = -(3 + i + 1 - 2i) = -4 + i$ 和 $c = (3 + i)(1 - 2i) = 3 - 6i + i + 2 = 5 - 5i$。
:::

## 练习题

::: solution exr:fta-degree
(a) 次数为$4$，首项系数为$3$，常数项为$2$。(b) $(z - i)^3 = z^3 - 3iz^2 - 3z + i$：次数为$3$，首项系数为$1$，常数项为$i$。(c) 次数为$2$的项相互抵消，因此该多项式为$5z - 1$：次数为$1$，首项系数为$5$，常数项为$-1$。(d) $(2z + i)(iz - 1) = 2iz^2 - 3z - i$：次数为$2$，首项系数为$2i$，常数项为$-i$。
:::

::: solution exr:fta-is-root
(a) $i^3 - i^2 + i - 1 = -i + 1 + i - 1 = 0$：是。(b) $(1 + i)^2 = 2i$，且$2i - 2 - 2i + 2 = 0$：是。(c) $(-1 + i)^2 = -2i$，且$-2i - 2 + 2i - 2 = -4$：否。(d) $(2i)^4 = 16$：是。
:::

::: solution exr:fta-factor
(a) $(z - 3i)(z + 3i)$。(b) 判别式为$-4$，它的平方根为$\pm 2i$。因此根为$\frac{4 \pm 2i}{2} = 2 \pm i$，因式为$(z - 2 - i)(z - 2 + i)$。(c) $z^4 - 16 = (z^2 - 4)(z^2 + 4) = (z - 2)(z + 2)(z - 2i)(z + 2i)$。(d) $z^3 + z^2 + z + 1 = (z + 1)(z^2 + 1) = (z + 1)(z - i)(z + i)$。
:::

::: solution exr:fta-conjugate-given
系数是实数，所以$1 - 2i$由@thm:fta-conjugate-roots可知是一个根。根的和是$-\frac{-3}{1} = 3$，因此第三个根是$3 - (1 + 2i) - (1 - 2i) = 1$。验证：$1 - 3 + 7 - 5 = 0$。
:::

::: solution exr:fta-sum-product
(a) 和为$3 + i$，积为$4$。(b) 和为$-\frac{-4}{2} = 2$，积为$(-1)^3\,\frac{6}{2} = -3$。(c) 和为$0$，积为$(-1)^5 \cdot (-1) = 1$。
:::

::: solution exr:fta-build-roots
(a) $(z - 2)(z - i)(z + i) = (z - 2)(z^2 + 1) = z^3 - 2z^2 + z - 2$.

(b) $(z - i)(z - 2 - i) = z^2 - (2 + 2i)\,z + i(2 + i) = z^2 - (2 + 2i)\,z + (-1 + 2i)$.

（c）当系数为实数时，$-3i$也必须是根。因此，该多项式为$(z - 1)(z^2 + 9) = z^3 - z^2 + 9z - 9$。
:::

::: solution exr:fta-multiplicity
$1 - 3 + 2 = 0$。写出$z^3 - 3z + 2 = (z^3 - 1) - 3(z - 1) = (z - 1)(z^2 + z + 1 - 3) = (z - 1)(z^2 + z - 2)$和$z^2 + z - 2 = (z - 1)(z + 2)$。因此$z^3 - 3z + 2 = (z - 1)^2(z + 2)$。根$1$的重数为$2$，根$-2$的重数为$1$。这些根的和$1 + 1 - 2 = 0$与$-\frac{a_2}{a_3} = 0$一致。
:::

::: solution exr:fta-real-sixth
单位六次方根是$\pm 1$、$\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$和$-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$。由@eq:fta-real-quadratic可知，第一对非实根给出$x^2 - x + 1$，第二对给出$x^2 + x + 1$。所以
$$ x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1). $$
:::

::: solution exr:fta-odd
（a）$x^4 + 1$，或$(x^2 + 1)^2$。

(b) 由@cor:fta-real-factors可知，$5$等于因式$x - r$的个数加上二次因式个数的两倍。因此因式$x - r$的个数是奇数：$1$、$3$或$5$。每个因式$x - r$给出一个实根（计重数），而二次因式不给出实根。
:::

::: solution exr:fta-symmetric
由@thm:fta-vieta可知，$z_1 + z_2 + z_3 = 2$，$z_1 z_2 + z_1 z_3 + z_2 z_3 = 3$，$z_1 z_2 z_3 = 4$。如同@ex:fta-sum-squares，$z_1^2 + z_2^2 + z_3^2 = 2^2 - 2 \cdot 3 = -2$。实数的平方不是负数，所以如果三个根都是实数，它们的和至少为$0$。
:::

::: solution exr:fta-two-circles
对于$r = 1$：$L = |a_1| + |a_2| = 1$和$1 \cdot 1 < 2 = |a_0|$，因此环绕数是$0$。对于$R = 3$：$M = |a_0| + |a_1| = 2$，且$3 > 1$，$3 > 2$，因此环绕数是$2$。根$\pm\sqrt{2}\,i$的模为$\sqrt{2}$，在$1$与$3$之间：没有根位于小圆内，而两个根均位于大圆内。
:::

::: solution exr:fta-unity-vieta
对于$z^5 - 1$的根，根的和是$e_2$。由@thm:fta-vieta可知，它等于$(-1)^2\,\frac{a_3}{a_5} = 0$。
:::

::: hint exr:fta-diagonals
把$z^{n - 1} + z^{n - 2} + \dots + z + 1$写成一个次数为$1$的因式的乘积，再代入$z = 1$。
:::

::: solution exr:fta-diagonals
设$q(z) = z^{n - 1} + \dots + z + 1$。则$z^n - 1 = (z - 1)\,q(z)$。对$k = 1, \dots, n - 1$，有$(\omega^k - 1)\,q(\omega^k) = 0$且$\omega^k \ne 1$，所以$q(\omega^k) = 0$。因此$q$有$n - 1$个不同的根$\omega, \dots, \omega^{n - 1}$。它的次数为$n - 1$，首项系数为$1$，所以由@cor:fta-linear-factors可知：
$$ q(z) = (z - \omega)(z - \omega^2) \cdots (z - \omega^{n - 1}). $$
令$z = 1$：$n = (1 - \omega)(1 - \omega^2) \cdots (1 - \omega^{n - 1})$。两边取模。
:::

::: hint exr:fta-equal
考察$p - q$的根。
:::

::: solution exr:fta-equal
设$d = p - q$。它的系数是$p$与$q$的系数之差，并且对$n + 1$个不同的数$c$有$d(c) = 0$。假设$d$不是零多项式。如果$d$是常数，则它不是$0$，也没有根。否则$d$的次数在$1$与$n$之间，由@cor:fta-at-most-n可知它至多有$n$个根。两种情况都与$n + 1$个根矛盾。因此$d$是零多项式，$p$与$q$的系数相同。
:::

::: hint exr:fta-root-bound
假设$|c|$大于这个界，并对$R = |c|$使用@lem:fta-large证明的第一部分。
:::

::: solution exr:fta-root-bound
设$R = |c|$，并假设$R > 1$且$R > \frac{M}{|a_n|}$。@lem:fta-large的证明给出$|p(c) - a_n c^n| < |a_n c^n|$。如果$p(c) = 0$，这就意味着$|a_n c^n| < |a_n c^n|$，而这是错的。因此没有根的模大于这个界。对于$z^3 - z + 1$，$M = 1 + 1 = 2$，界为$2$。两个根的模分别为$1.32$和$0.87$。
:::

::: hint exr:fta-cubes
每个根都满足$z_j^3 = z_j - 1$。对于第二个和，先通分。
:::

::: solution exr:fta-cubes
由@thm:fta-vieta可知，$e_1 = 0$，$e_2 = -1$，$e_3 = (-1)^3 \cdot 1 = -1$。对$j = 1, 2, 3$加上$z_j^3 = z_j - 1$：立方和为$e_1 - 3 = -3$。接下来，
$$ \frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3} = \frac{z_2 z_3 + z_1 z_3 + z_1 z_2}{z_1 z_2 z_3} = \frac{e_2}{e_3} = 1. $$
没有根是$0$，因为$e_3 \ne 0$。
:::

::: hint exr:fta-real-roots-pair
将@cor:fta-real-factors证明的最后一部分用两次：如果一个实系数多项式是实二次因式乘以$t$，则$t$的系数为实数。
:::

::: solution exr:fta-real-roots-pair
设$s(z) = (z - c)(z - \overline{c}) = z^2 - 2\operatorname{Re} c\; z + |c|^2$是一个实二次式。写出$p(z) = (z - c)^2\,q(z)$。由@thm:fta-conjugate-roots可知，$p(\overline{c}) = 0$。由于$\overline{c} \ne c$，因式$(\overline{c} - c)^2$不是$0$，所以$q(\overline{c}) = 0$，且$q(z) = (z - \overline{c})\,q_1(z)$。因此$p = s\,t$，其中$t(z) = (z - c)\,q_1(z)$。如同@cor:fta-real-factors的证明，$t$的系数为实数。现在$t(c) = 0$，所以由@thm:fta-conjugate-roots得$t(\overline{c}) = 0$，同样地$t = s\,t_1$，其实数部分为$t_1$。因此$p = s^2\,t_1$，且$p$的次数至少为$4$。
:::

::: hint exr:fta-min-modulus
代入$z = c + h$并展开：$p(c + h) = p(c) + b_k h^k + b_{k + 1}h^{k + 1} + \dots + b_n h^n$，其中$b_k$是$p(c)$之后第一个不等于$0$的系数。由第10章可知，存在数$u$满足$u^k = -\frac{p(c)}{b_k}$。尝试$h = t\,u$，其中$t > 0$是一个很小的实数。
:::

::: solution exr:fta-min-modulus
关于变量$h$的多项式$p(c + h)$的次数为$n$，首项系数为$a_n \ne 0$，所以有一些$b_k$满足$k \ge 1$，而它们不$0$。按提示选取$u$。对$0 < t \le 1$，
$$ p(c + tu) = p(c) - p(c)\,t^k + t^{k + 1}\left(b_{k + 1}u^{k + 1} + b_{k + 2}u^{k + 2}\,t + \dots\right). $$
设$C = |b_{k + 1}|\,|u|^{k + 1} + \dots + |b_n|\,|u|^n$。由三角不等式，
$$ |p(c + tu)| \le |p(c)|\,(1 - t^k) + C\,t^{k + 1} = |p(c)| - t^k\left(|p(c)| - C\,t\right). $$
如果还满足$C\,t < |p(c)|$，右边就小于$|p(c)|$。所以对较小的$t$，$z = c + tu$成立。由N3实分析中的一个定理，$|p|$在平面上取到最小值。由本题可知该最小值为$0$，这再次给出@thm:fta-fundamental。
:::

::: hint exr:fta-real-enough
$p\,\overline{p}$中$z^m$的系数是$\sum_{j + k = m} a_j\,\overline{a_k}$。第二部分使用@thm:fta-conjugate-roots的证明：$\overline{p}(c) = \overline{p(\overline{c})}$。
:::

::: solution exr:fta-real-enough
$\sum_{j + k = m} a_j\,\overline{a_k}$的共轭是$\sum_{j + k = m} \overline{a_j}\,a_k$。这正是把$j$与$k$的名称互换后得到的同一个和。所以$p\,\overline{p}$的每个系数都等于自己的共轭，因此是实数。

设$p$的次数为$n \ge 1$，系数为复数。则$p\,\overline{p}$的系数是实数，次数为$2n \ge 1$，所以由假设它有复根$c$。于是$p(c)\,\overline{p}(c) = 0$。如果$p(c) = 0$，就完成了。否则$\overline{p}(c) = 0$。如同@thm:fta-conjugate-roots的证明中那样对各项取共轭：$\overline{p}(c) = \overline{p(\overline{c})}$。因此$p(\overline{c}) = 0$，且$\overline{c}$是$p$的根。
:::
