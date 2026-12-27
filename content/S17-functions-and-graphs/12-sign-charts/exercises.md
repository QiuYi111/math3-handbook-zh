---
title: 练习
---

::: exercise exr:sgn-product-sign {level=1}
不进行计算，判断每个数的正负号。

(a) $(-3)(-4)(-5) \cdot 2$ (b) $\frac{(-1.5)^4 \cdot (-2)}{-7}$ (c) $\frac{(7 - 9)(3 - 8)}{1 - 4}$
:::

::: exercise exr:sgn-chart-basic {level=1}
制作符号图表，并解这个不等式。

(a) $(x - 1)(x + 4) > 0$ (b) $x(x - 2)(x + 3) \le 0$ (c) $(2 - x)(x + 5) \ge 0$
:::

::: exercise exr:sgn-poly-factored {level=1}
解每一个不等式。注意偶次幂的情况。

(a) $(x + 2)^2(x - 1) > 0$ (b) $(x - 3)^2(x + 1) \le 0$ (c) $x^2(x - 4)^3 \ge 0$
:::

::: exercise exr:sgn-quotient-basic {level=1}
解每一个不等式。

(a) $\frac{x - 3}{x + 1} < 0$ (b) $\frac{2x + 1}{x - 2} \ge 0$
:::

::: exercise exr:sgn-abs-basic {level=1}
解每个不等式，使用@prop:abs-basic。

(a) $\lvert x - 3 \rvert < 5$ (b) $\lvert 2x + 1 \rvert \ge 3$
:::

::: exercise exr:sgn-domain-basic {level=1}
求每个公式的自然定义域。

(a) $\sqrt{x^2 - 9}$ (b) $\frac{1}{\sqrt{x - x^2}}$
:::

::: exercise exr:sgn-poly-cubic {level=2}
因式分解左边，解这个不等式。

(a) $x^3 - 7x + 6 < 0$ (b) $2x^3 + 3x^2 - 8x + 3 \ge 0$
:::

::: exercise exr:sgn-poly-quartic {level=2}
解 $x^4 - 5x^2 + 4 \le 0$。提示：首先将 $x^4 - 5x^2 + 4$作为关于 $x^2$的多项式进行因式分解。
:::

::: exercise exr:sgn-no-root-factor {level=2}
解每一个不等式。每一侧都有一个没有实根的二次因式。

(a) $x^3 > 8$ (b) $x^4 + x^2 - 2 \le 0$
:::

::: exercise exr:sgn-rational-move {level=2}
解每一个不等式。不要乘以符号未知的表达式。

(a) $\frac{x + 1}{x - 2} \le 3$ (b) $\frac{1}{x - 1} < \frac{2}{x + 2}$
:::

::: exercise exr:sgn-rational-repeated {level=2}
解 $\frac{(x - 1)^2}{x(x - 3)} \ge 0$。哪一个解容易丢失？
:::

::: exercise exr:sgn-abs-two {level=2}
解$\lvert x - 1 \rvert + \lvert x + 2 \rvert < 5$。像在@prop:abs-sum-pieces中那样，在$-2$和1处把数轴分开。
:::

::: exercise exr:sgn-sqrt-ineq {level=2}
解每个不等式，使用@prop:sgn-sqrt。

(a) $\sqrt{x + 3} < x - 3$ (b) $\sqrt{4 - x} > x - 2$
:::

::: exercise exr:sgn-graphs-above {level=2}
$y = x^3$的图像在什么范围内位于$y = x^2 + 2x$的图像上方？两个图像在哪里相交？
:::

::: exercise exr:sgn-box-design {level=3}
从一张 24 厘米 × 9 厘米的卡片上，在每个角切下一个边长为 $x$ 厘米的正方形，再折起四边，得到一个无盖盒子。

（a）证明体积为 $V(x) = x(24 - 2x)(9 - 2x)$ cm³，对于 $0 < x < 4.5$。

(b) 证明 $V(x) - 200 = 2(x - 2)^2(2x - 25)$。

(c) 求出盒子的最大体积，以及给出该体积的$x$。
:::

::: exercise exr:sgn-parameter {level=3}
（a）对哪些数 $k$，有 $x^2 + kx + 4 > 0$ 对任意 $x$ 成立？

（b）对哪些数 $k$，有 $kx^2 + 4x + k < 0$ 对任意 $x$ 成立？
:::

::: exercise exr:sgn-means-apply {level=3}
（a）证明对所有正数$a$和$b$，有$\frac{a}{b} + \frac{b}{a} \ge 2$。何时成立等号？

(b) 验证 $x^3 - 12x + 16 = (x - 2)^2(x + 4)$。然后证明对任意 $x > 0$，都有 $x^2 + \frac{16}{x} \ge 12$。
:::

::: exercise exr:sgn-abs-quadratic {level=3}
解 $\lvert x^2 - 4 \rvert < 3x$。提示：首先说明为何每一个解都是正数。
:::

::: exercise exr:sgn-sum-fractions {level=3}
解 $\frac{1}{x} + \frac{1}{x - 1} + \frac{1}{x - 2} > 0$。
:::

::: exercise exr:sgn-three-means {level=4 source=rusczyk2008}
本题证明三个平均数的不等式，并用它来解决一个盒子问题。

（a）验证：对所有数 $a$、$b$ 和 $c$，
$$ a^3 + b^3 + c^3 - 3abc = \frac{1}{2}(a + b + c)\left[(a - b)^2 + (b - c)^2 + (c - a)^2\right]. $$

（b）推导出 $a^3 + b^3 + c^3 \ge 3abc$ 对所有 $a, b, c \ge 0$ 成立。然后代入 $a = \sqrt[3]{u}$、$b = \sqrt[3]{v}$、$c = \sqrt[3]{w}$，并证明 $\frac{u + v + w}{3} \ge \sqrt[3]{uvw}$ 对所有 $u, v, w \ge 0$ 成立。

从一张边长为 12 厘米的正方形纸板上，在每个角剪去一个边长为 $x$ 厘米的正方形，再折成一个无盖盒子。它的体积是 $x(12 - 2x)^2$。写出 $x(12 - 2x)^2 = \frac{1}{4} \cdot 4x \cdot (12 - 2x) \cdot (12 - 2x)$，并用 (b) 证明体积至多为 128 厘米³。当 $x$ 取何值时，体积等于 128 厘米³？
:::

## 想一想

1. 你的朋友说：“解$f(x) > 0$时，我在每个区间各取一个测试点。”这种方法什么时候有效？为什么当$f$是一次因式的乘积时，我们不需要测试点？
2. 为什么在符号表中，分母的零点永远不属于解集，即使是 $\ge$ 的情况？
3. 比较第四节中的两种工具：分类讨论与平方。你为$\lvert x - 1 \rvert < \lvert 2x + 4 \rvert$选择哪一种，为$\lvert x - 1 \rvert < 2x + 4$选择哪一种？
4. 在@ex:sgn-box中，我们没有画图就求出了最大体积。因式$(x - 2)^2$告诉了我们什么？为什么它的指数是偶数？
