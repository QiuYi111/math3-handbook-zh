---
title: 答案与解法
---

## 自我检测

::: answer chk:cx-cubic
1. $p = 9$和$q = 28$，所以$\frac{q^2}{4} - \frac{p^3}{27} = 196 - 27 = 169$，其平方根是 13。$t$的值是$14 + 13 = 27$和$14 - 13 = 1$，立方根分别是 3 和 1，所以$x = 3 + 1 = 4$。验算：$64 = 36 + 28$。
2. 对于$x^3 = 6x + 2$，这个数是$1 - 8 = -7$，是负数。对于$x^3 = 3x + 5$，这个数是$\frac{25}{4} - 1 = \frac{21}{4}$，是正数。只有第一个方程需要求负数的平方根。
3. $1 + 2\sqrt{-1} + \left(\sqrt{-1}\right)^2 = 2\sqrt{-1}$.
:::

::: answer chk:cx-numbers
1. $-2$ 和 $5$；$7$ 和 $0$；$0$ 和 $-1$；$\frac{1}{2}$ 和 $-\frac{3}{2}$。
2. $0 + 4i$和$-\frac{1}{3}i$是纯虚数，$\pi$是实数，$2 - i$既不是实数也不是纯虚数。
3. $2x = 6$ 和 $x + y = 1$，所以 $x = 3$ 和 $y = -2$。
:::

::: answer chk:cx-arithmetic
1. $2 + 3i$，$4 - 7i$，和$-3 + 15i + 2i - 10i^2 = 7 + 17i$。
2. $i^7 = i^4 i^3 = -i$，$i^{100} = (i^4)^{25} = 1$和$i^{2027} = -i$因为$2027 = 4 \cdot 506 + 3$。
3. $(1 - i)^2 = 1 - 2i + i^2 = -2i$ 和 $(1 - i)^4 = (-2i)^2 = -4$。
:::

::: answer chk:cx-conjugate
1. $4 + 7i$，$3i$和$6$。
2. $25 + 4 = 29$.
3. $\frac{(2 + 3i)(1 - i)}{2} = \frac{2 - 2i + 3i - 3i^2}{2} = \frac{5}{2} + \frac{1}{2}i$。验算：$\left(\frac{5}{2} + \frac{1}{2}i\right)(1 + i) = \frac{5}{2} + \frac{5}{2}i + \frac{1}{2}i - \frac{1}{2} = 2 + 3i$。并且$\frac{1}{3 - 4i} = \frac{3 + 4i}{25}$。
:::

::: answer chk:cx-quadratics
1. $z = \pm 5i$，并且$z = \pm i\sqrt{8} = \pm 2\sqrt{2}\,i$。
2. $D = 16 - 52 = -36$，所以 $z = \frac{-4 \pm 6i}{2} = -2 \pm 3i$。
3. 另一个解是$2 + 5i$。两解之和是 4，积是$4 + 25 = 29$，所以$z^2 - 4z + 29 = 0$。
4. 不是。$\sqrt{-2} \cdot \sqrt{-8} = i\sqrt{2} \cdot i\sqrt{8} = i^2 \sqrt{16} = -4$。
:::

## 练习题

::: solution exr:cx-parts
(a) $6$和$-1$，两者既不是实数也不是纯虚数。(b) $-4$和$0$，是实数。(c) $0$和$7$，是纯虚数。(d) $\frac{2}{3}$和$\frac{1}{3}$，两者既不是实数也不是纯虚数。(e) $i^2 = -1$，所以$-1$和$0$，是实数。(f) $0$和$0$，是实数。它不是纯虚数，因为它的虚部是 0。
:::

::: solution exr:cx-compute
(a) $6 - 2i$. (b) $2 + 4i$. (c) $8 - 12i + 2i - 3i^2 = 11 - 10i$. (d) $1 + 4i + 4i^2 = -3 + 4i$. (e) $4 - i^2 = 5$. (f) $i - i^2 = 1 + i$. (g) $(1 + i)^2 (1 + i) = 2i(1 + i) = -2 + 2i$.
:::

::: solution exr:cx-powers
(a) $i^9 = i^8 \cdot i = i$。(b) $i^{15} = i^{12} \cdot i^3 = -i$。(c) $42 = 4 \cdot 10 + 2$，所以$i^{42} = -1$。(d) $(-i)^5 = -i^5 = -i$。(e) 经过两个完整的循环，每个循环的和是$i - 1 - i + 1 = 0$，所以总和是 0。(f) $i^3 = -i$，并且$\frac{1}{-i} = i$，因为$(-i) \cdot i = 1$。
:::

::: solution exr:cx-conjugates
$\overline{z} = 2 + 5i$，$\overline{w} = -1 - 3i$，$z\overline{z} = 4 + 25 = 29$，$z + \overline{z} = 4$，还有$z - \overline{z} = -10i$。接着，$zw = -2 + 6i + 5i - 15i^2 = 13 + 11i$，所以$\overline{zw} = 13 - 11i$。又有$\overline{z}\,\overline{w} = (2 + 5i)(-1 - 3i) = -2 - 6i - 5i - 15i^2 = 13 - 11i$。两者相等，这正是@prop:cx-conj-rules(c) 所说明的。
:::

::: solution exr:cx-solve-simple
(a) $\pm 4i$. (b) $\pm i\sqrt{7}$. (c) $\pm 3i$. (d) $D = 4 - 8 = -4$，所以 $z = \frac{-2 \pm 2i}{2} = -1 \pm i$。
:::

::: solution exr:cx-root-pitfall
(a) $\sqrt{-3} \cdot \sqrt{-12} = i\sqrt{3} \cdot i\sqrt{12} = i^2 \sqrt{36} = -6$，但$\sqrt{(-3)(-12)} = \sqrt{36} = 6$。

(b) $\sqrt{-3} \cdot \sqrt{12} = i\sqrt{36} = 6i$，并且$\sqrt{-36} = 6i$。两者相同。

(c) 该规则在 (a) 中不成立，因为根号下的两个数都是负数，两个因式$i$相乘得到$i^2 = -1$。
:::

::: solution exr:cx-divide
（a）$\frac{(1 + 3i)(1 + i)}{2} = \frac{1 + i + 3i + 3i^2}{2} = \frac{-2 + 4i}{2} = -1 + 2i$。验证：$(-1 + 2i)(1 - i) = -1 + i + 2i - 2i^2 = 1 + 3i$。

(b) $\frac{(4 - 2i)(-i)}{i \cdot (-i)} = -4i + 2i^2 = -2 - 4i$.

(c) $\frac{5(2 + i)}{5} = 2 + i$.

(d) $\frac{(2 + i)(3 - 4i)}{25} = \frac{6 - 8i + 3i - 4i^2}{25} = \frac{10 - 5i}{25} = \frac{2}{5} - \frac{1}{5}i$.
:::

::: solution exr:cx-equal-solve
(a) $2x - y = 1$和$x + y = 5$。把两式相加：$3x = 6$，所以$x = 2$，并且$y = 3$。

(b) $x + yi = \frac{7 + 4i}{1 + 2i} = \frac{(7 + 4i)(1 - 2i)}{5} = \frac{7 - 14i + 4i - 8i^2}{5} = \frac{15 - 10i}{5} = 3 - 2i$，所以$x = 3$，并且$y = -2$。
:::

::: solution exr:cx-real-condition
$(1 + ti)(2 + i) = 2 + i + 2ti + ti^2 = (2 - t) + (1 + 2t)i$。当$1 + 2t = 0$时它是实数，即$t = -\frac{1}{2}$，此时它是$\frac{5}{2}$。当$2 - t = 0$且$1 + 2t \ne 0$时它是纯虚数，即$t = 2$，此时它是$5i$。
:::

::: solution exr:cx-quadratics
（a）$D = 36 - 52 = -16$，所以 $z = \frac{6 \pm 4i}{2} = 3 \pm 2i$。

（b）$D = 4 - 12 = -8$，所以 $z = \frac{2 \pm i\sqrt{8}}{6} = \frac{1 \pm i\sqrt{2}}{3}$。

（c）$D = 1 - 4 = -3$，所以$z = \frac{-1 \pm i\sqrt{3}}{2}$。和是$-1 = -\frac{b}{a}$，积是$\frac{1}{4} + \frac{3}{4} = 1 = \frac{c}{a}$。
:::

::: solution exr:cx-from-roots
(a) 另一个解是$-1 - 4i$。两解之和是$-2$，积是$1 + 16 = 17$，所以$z^2 + 2z + 17 = 0$。

(b) 两解之和是 0，积是$-4i^2 = 4$，所以$z^2 + 4 = 0$。

(c) 不是。系数为实数时，要么两个解都是实数，要么判别式为负，这时的两个解互为共轭。数$i$不是实数，所以另一个解必须是$\overline{i} = -i$，而不是$1 + i$。
:::

::: solution exr:cx-sqrt
对于$-5 + 12i$：$x^2 - y^2 = -5$和$xy = 6$。由$y = \frac{6}{x}$得$x^4 + 5x^2 - 36 = 0$，所以$(x^2 + 9)(x^2 - 4) = 0$和$x^2 = 4$。根为$2 + 3i$和$-2 - 3i$。检验：$(2 + 3i)^2 = 4 + 12i - 9 = -5 + 12i$。

对于$2i$：$x^2 - y^2 = 0$和$xy = 1$。所以$y = x$或$y = -x$，且$xy = 1 > 0$排除了$y = -x$。然后$x^2 = 1$，根为$1 + i$和$-1 - i$。检验：$(1 + i)^2 = 2i$。
:::

::: solution exr:cx-false-proof
第三步，$\sqrt{-1} \cdot \sqrt{-1} = \sqrt{(-1)(-1)}$，是错的。它把规则$\sqrt{a}\sqrt{b} = \sqrt{ab}$用于$a$和$b$都是负数的情况，而这种情况下该规则不成立（@pit:cx-root-product）。正确的值是$\sqrt{-1} \cdot \sqrt{-1} = i \cdot i = -1$。
:::

::: solution exr:cx-cardano-use
$p = 6$和$q = 6$，所以$\frac{q^2}{4} - \frac{p^3}{27} = 9 - 8 = 1$。$t$的值是$3 + 1 = 4$和$3 - 1 = 2$，所以$x = \sqrt[3]{4} + \sqrt[3]{2}$。检验：$uv = \sqrt[3]{8} = 2$，所以$3uv = 6$，且$u^3 + v^3 = 4 + 2 = 6$。由第1节中$(u + v)^3$的展开式得$x^3 = 3uv \cdot x + (u^3 + v^3) = 6x + 6$。
:::

::: solution exr:cx-bombelli-other
$x^3 - 15x - 4 = (x - 4)(x^2 + 4x + 1)$. 方程 $x^2 + 4x + 1 = 0$有 $D = 16 - 4 = 12$，所以 $x = \frac{-4 \pm \sqrt{12}}{2} = -2 \pm \sqrt{3}$。这些是函数 @fig:cx-opening图像在 $x$轴上接近 $-3.73$ 和 $-0.27$的另外两个交点。
:::

::: hint exr:cx-associative
先计算$zw$，再乘以$u$，然后计算$wu$。结果的每一部分都是四个三字母乘积的和。
:::

::: solution exr:cx-associative
$zw = (ac - bd) + (ad + bc)i$，所以
$$ (zw)u = (ace - bde - adf - bcf) + (acf - bdf + ade + bce)i. $$
$wu = (ce - df) + (cf + de)i$，所以
$$ z(wu) = (ace - adf - bcf - bde) + (acf + ade + bce - bdf)i. $$
实部有相同的四项，虚部也有相同的四项。
:::

::: hint exr:cx-sqrt-general
对于（a），两个实数方程是 $x^2 - y^2 = a$ 和 $2xy = b$。计算 $(x^2 + y^2)^2 = (x^2 - y^2)^2 + (2xy)^2$。
:::

::: solution exr:cx-sqrt-general
（a）$(x^2 + y^2)^2 = (x^2 - y^2)^2 + 4x^2 y^2 = a^2 + b^2$。由于$x^2 + y^2 \ge 0$，得到$x^2 + y^2 = \sqrt{a^2 + b^2}$。

(b) 把$x^2 - y^2 = a$中的两式相加，再相减：
$$ x^2 = \frac{\sqrt{a^2 + b^2} + a}{2}, \qquad y^2 = \frac{\sqrt{a^2 + b^2} - a}{2}. $$
因为$b \ne 0$，所以$\sqrt{a^2 + b^2} > |a|$，两者都是正数。因此$x$有两种选择，每种选择都唯一确定$y = \frac{b}{2x}$。这样恰好得到两个平方根$x + yi$和$-x - yi$，它们互为相反数。每个都是平方根：它的$x$和$y$满足$2xy = b$，并且由前面两个公式可得$x^2 - y^2 = a$。

(c) 对于$3 + 4i$：$\sqrt{9 + 16} = 5$，所以$x^2 = 4$和$y^2 = 1$。取$x = 2$，得到$y = \frac{4}{4} = 1$。平方根是$\pm(2 + i)$，如@ex:cx-sqrt-3-4i所示。
:::

::: hint exr:cx-complex-coefficients
配方得$\left(z - \frac{3}{2}\right)^2 = \frac{-3 + 4i}{4}$。按@ex:cx-sqrt-3-4i的方法求$-3 + 4i$的平方根。
:::

::: solution exr:cx-complex-coefficients
$z^2 - 3z + (3 - i) = \left(z - \frac{3}{2}\right)^2 - \frac{9}{4} + 3 - i$，所以方程是 $\left(z - \frac{3}{2}\right)^2 = \frac{-3 + 4i}{4}$。对于 $(x + yi)^2 = -3 + 4i$，我们需要 $x^2 - y^2 = -3$ 和 $xy = 2$，所以 $x^4 + 3x^2 - 4 = 0$，$(x^2 + 4)(x^2 - 1) = 0$，根为 $\pm(1 + 2i)$。因此 $z - \frac{3}{2} = \pm\frac{1 + 2i}{2}$，且 $z = 2 + i$ 或 $z = 1 - i$。用韦达定理检验：根的和为 3，且 $(2 + i)(1 - i) = 2 - 2i + i - i^2 = 3 - i$。解不是共轭的。@thm:cx-quadratic 不适用，因为系数 $3 - i$ 不是实数。
:::

::: hint exr:cx-depress
对于（c），仅展开含有 $y^2$ 的项。它们来自 $\left(y - \frac{b}{3}\right)^3$ 和 $b\left(y - \frac{b}{3}\right)^2$。
:::

::: solution exr:cx-depress
（a）$(y + 2)^3 - 6(y + 2)^2 + 9(y + 2) - 4 = (y^3 + 6y^2 + 12y + 8) - (6y^2 + 24y + 24) + (9y + 18) - 4 = y^3 - 3y - 2$。因此方程是 $y^3 = 3y + 2$。

（b）$p = 3$和$q = 2$，所以$\frac{q^2}{4} - \frac{p^3}{27} = 1 - 1 = 0$。$t$的两个值都是1，所以$y = 1 + 1 = 2$和$x = 4$。检验：$64 - 96 + 36 - 4 = 0$。

（c）$\left(y - \frac{b}{3}\right)^3$含有$y^2$项$3 \cdot y^2 \cdot \left(-\frac{b}{3}\right) = -by^2$，而$b\left(y - \frac{b}{3}\right)^2$含有$y^2$项$by^2$。项$cx$和$d$不产生$y^2$。因此，$y^2$项相互抵消。
:::

::: hint exr:cx-conj-poly
由@prop:cx-conj-rules(c)可知，一个幂的共轭等于其底数的共轭的幂。实数的共轭是它本身。
:::

::: solution exr:cx-conj-poly
（a）由@prop:cx-conj-rules（c）和（d）可知，$\overline{z^3} = \overline{z}^3$、$\overline{bz^2} = \overline{b}\,\overline{z}^2 = b\overline{z}^2$、$\overline{cz} = c\overline{z}$和$\overline{d} = d$。和的共轭等于共轭的和，所以$\overline{p(z)} = \overline{z}^3 + b\overline{z}^2 + c\overline{z} + d = p(\overline{z})$。

（b）如果 $p(z) = 0$，那么 $p(\overline{z}) = \overline{0} = 0$。

（c）$(1 + i)^2 = 2i$和$(1 + i)^3 = -2 + 2i$，所以$p(1 + i) = (-2 + 2i) - 8i + (6 + 6i) - 4 = 0$。由（b）知，$1 - i$也是解。这两个根给出因式$(z - 1 - i)(z - 1 + i) = z^2 - 2z + 2$，并且$z^3 - 4z^2 + 6z - 4 = (z^2 - 2z + 2)(z - 2)$。解为$1 + i$、$1 - i$和$2$。
:::

::: hint exr:cx-z-squared-conj
写出$z = x + yi$，并比较各部分：$x^2 - y^2 = x$和$2xy = -y$。第二个方程给出$y = 0$或$x = -\frac{1}{2}$。共有四个解。在第十章中，其中三个解再次出现。
:::
