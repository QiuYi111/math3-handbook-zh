---
title: 根式的积与商
---

计算$\sqrt{4} \cdot \sqrt{9}$和$\sqrt{4 \cdot 9}$。第一个是$2 \cdot 3 = 6$，第二个是$\sqrt{36} = 6$，两者一致。在计算器上试$\sqrt{2} \cdot \sqrt{8}$：显示$1.41421\ldots \times 2.82842\ldots = 4.0000\ldots$，以及$\sqrt{16} = 4$。两者也一致。本节证明这种情况总是成立，并给出商的同样法则。

所有证明都基于一个事实：两个非负数，若它们的平方相等，则这两个数相等。

::: lemma lem:surd-unique (平方相等)
设$x \ge 0$和$y \ge 0$满足$x^2 = y^2$。则$x = y$。
:::

::: proof
假设 $x < y$。那么 $y > 0$，因为 $y > x \ge 0$。由 $x < y$得 $x \cdot x \le x \cdot y < y \cdot y$，所以 $x^2 < y^2$。这是错误的。同样地，$y < x$得出 $y^2 < x^2$，这也是错误的。所以 $x = y$。
:::

这个引理给出了平方根的判别方法。要证明一个数$x$等于$\sqrt{c}$，我们需证明两件事：$x \ge 0$，和$x^2 = c$。然后$x$和$\sqrt{c}$都非负，并且平方相等为$c$，所以它们相等。

## 乘积法则

::: proposition prop:surd-product (积的平方根)
设$a \ge 0$和$b \ge 0$。则$\sqrt{a} \cdot \sqrt{b} = \sqrt{ab}$。
:::

::: proof
我们用$x = \sqrt{a} \cdot \sqrt{b}$和$c = ab$来检验。

| 步骤 | 原因 |
| --- | --- |
| $\sqrt{a} \ge 0$ 和 $\sqrt{b} \ge 0$ | 根的意义，@rem:surd-sqrt |
| $x = \sqrt{a}\sqrt{b} \ge 0$ | 两个非负数的乘积 |
| $x^2 = \left(\sqrt{a}\right)^2 \left(\sqrt{b}\right)^2$ | 乘积的幂，第一章 |
| $x^2 = ab$ | $\left(\sqrt{a}\right)^2 = a$和$\left(\sqrt{b}\right)^2 = b$ |
| $x = \sqrt{ab}$ | @lem:surd-unique，因为$\sqrt{ab} \ge 0$且$\left(\sqrt{ab}\right)^2 = ab$ |
:::

@fig:surd-product把例子$\sqrt{2} \cdot \sqrt{8} = 4$画成一个面积。在网格上画一个长为$\sqrt{2}$和$\sqrt{8}$的矩形。它的边是对角线，面积可以从网格上数出来。

::: figure fig:surd-product {fig=s15-surd-product width=0.85}
（a）单位方格网格上倾斜的矩形。一条边向右1格、向上1格，所以它的长是$\sqrt{2}$。另一条边向右2格、向下2格，所以它的长是$\sqrt{8}$。（b）它的面积：外面3乘3的正方形面积是9，减去四个直角三角形的面积$\frac{1}{2}, \frac{1}{2}, 2, 2$。所以面积是$9 - 5 = 4$，并且$\sqrt{2} \cdot \sqrt{8} = 4 = \sqrt{16}$。
:::

::: example ex:surd-product
(a) $\sqrt{3} \cdot \sqrt{12} = \sqrt{36} = 6$.

(b) $\sqrt{5} \cdot \sqrt{7} = \sqrt{35}$.

(c) $\sqrt{2} \cdot \sqrt{3} \cdot \sqrt{6} = \sqrt{6} \cdot \sqrt{6} = 6$.

（d）$\left(2\sqrt{3}\right)\left(5\sqrt{6}\right) = 10\sqrt{18}$。在下一节中，我们将$\sqrt{18}$化简为$3\sqrt{2}$，因此乘积是$30\sqrt{2}$。

(e) $\left(\sqrt{7}\right)^3 = \sqrt{7} \cdot \sqrt{7} \cdot \sqrt{7} = 7\sqrt{7}$.
:::

这个法则也可以从右往左用：$\sqrt{ab} = \sqrt{a}\sqrt{b}$。这个方向把根式拆成乘积，是化简根式的主要一步。

::: pitfall pit:surd-negative ($\sqrt{-4} \cdot \sqrt{-9} = \sqrt{36}$对吗？)
不对。这个法则只在$a \ge 0$且$b \ge 0$时成立。根式$\sqrt{-4}$和$\sqrt{-9}$在我们的数系中没有意义，所以它们的乘积也没有意义。在S23中，负数的平方根被当作复数，有了意义；在那里这个法则不成立：乘积是$-6$，不是6。
:::

## 商法则

::: proposition prop:surd-quotient (商的平方根)
设$a \ge 0$和$b > 0$。则$\dfrac{\sqrt{a}}{\sqrt{b}} = \sqrt{\dfrac{a}{b}}$。
:::

::: proof
设$x = \frac{\sqrt{a}}{\sqrt{b}}$。因为$b > 0$，所以$\sqrt{b} > 0$，因此商有意义。它是非负数，因为非负数除以正数得非负数。由商的乘方（第一章），$x^2 = \frac{\left(\sqrt{a}\right)^2}{\left(\sqrt{b}\right)^2} = \frac{a}{b}$。由@lem:surd-unique，$x = \sqrt{\frac{a}{b}}$。
:::

::: example ex:surd-quotient
(a) $\dfrac{\sqrt{75}}{\sqrt{3}} = \sqrt{25} = 5$.

(b) $\sqrt{\dfrac{9}{16}} = \dfrac{\sqrt{9}}{\sqrt{16}} = \dfrac{3}{4}$.

(c) $\sqrt{\dfrac{5}{36}} = \dfrac{\sqrt{5}}{6}$.

(d) $\sqrt{0.0002} = \sqrt{\dfrac{2}{10\,000}} = \dfrac{\sqrt{2}}{100} \approx 0.0141$.
:::

第（d）部分展示了这条规则的应用：十的偶数次幂开方后，变成十的幂，指数减半。同样地，$\sqrt{2\,000\,000} = \sqrt{2 \cdot 10^6} = 10^3\sqrt{2} \approx 1414$。

## 幂的方根

乘法法则和幂的运算法则结合使用。对于$a \ge 0$和整数$n \ge 1$，数$a^n$不是负数，且$\left(a^n\right)^2 = a^{2n}$。因此，由@lem:surd-unique可得$\sqrt{a^{2n}} = a^n$。例如，$\sqrt{3^4} = 3^2 = 9$和$\sqrt{x^6} = |x|^3$。

最后一个例子需要加绝对值。如果$x < 0$，那么$x^3 < 0$，而根式的结果永远不会是负数。用$|x|$代替$x$就完全没问题了：$|x|^6 = x^6$和$|x|^3 \ge 0$。当我们知道字母代表正数时，就可以去掉绝对值。

::: example ex:surd-letters
设 $x > 0$ 和 $y > 0$。则

(a) $\sqrt{x^3} = \sqrt{x^2 \cdot x} = \sqrt{x^2}\sqrt{x} = x\sqrt{x}$;

(b) $\sqrt{18x^2y^5} = \sqrt{9x^2y^4} \cdot \sqrt{2y} = 3xy^2\sqrt{2y}$;

(c) $\dfrac{\sqrt{12x^5}}{\sqrt{3x}} = \sqrt{\dfrac{12x^5}{3x}} = \sqrt{4x^4} = 2x^2$.
:::

::: pitfall pit:surd-cancel (我们能否约去根号内的和根号外的因式？)
不能。在$\frac{\sqrt{12}}{3}$中，不能约去3和12，因为12在根号内，3在根号外。先把两个数都放到根号的同一侧：$\frac{\sqrt{12}}{3} = \frac{2\sqrt{3}}{3}$，或者$\frac{\sqrt{12}}{3} = \frac{\sqrt{12}}{\sqrt{9}} = \sqrt{\frac{4}{3}}$。两者都正确，但都不等于$\sqrt{4} = 2$。
:::

::: check chk:surd-rules
1. 计算$\sqrt{2} \cdot \sqrt{32}$、$\sqrt{6} \cdot \sqrt{15} \cdot \sqrt{10}$和$\dfrac{\sqrt{98}}{\sqrt{2}}$。
2. 把$\sqrt{\dfrac{7}{25}}$和$\sqrt{0.03}$写成根号下是整数的形式。
3. 设 $x > 0$。化简 $\sqrt{25x^8}$ 和 $\sqrt{x^5}$。
4. 为什么$\sqrt{-2} \cdot \sqrt{-8} = 4$不是乘法法则的正确运用？
:::
