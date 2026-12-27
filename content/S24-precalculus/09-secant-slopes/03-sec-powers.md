---
title: 幂与根的斜率
---

函数$y = x^3$的图像在点$(2, 8)$处有多陡？步长$h \ne 0$的割线斜率是
$$ \frac{(2 + h)^3 - 8}{h} = \frac{12h + 6h^2 + h^3}{h} = 12 + 6h + h^2. $$
当$h = 0.1$时是$12.61$，当$h = -0.1$时是$11.41$，当$h = \pm 0.01$时是$12.0601$和$11.9401$。若$h_n \to 0$，则由@thm:sql-rules得$6h_n \to 0$和$h_n^2 \to 0$，所以这些斜率趋近于 12。斜率是 12。同样的做法适用于每一个幂，把$(2 + h)^3$的展开换成分卷 S21 中的二项式定理。

## 整数幂

::: theorem thm:sec-power (幂的斜率)
设$n \ge 1$为一个整数。函数$y = x^n$在点$(a, a^n)$处的斜率为$n a^{n-1}$。
:::

::: proof
当$n = 1$时，$y = x$的每一条割线就是直线本身，斜率为$1 = 1 \cdot a^0$。设$n \ge 2$。由二项式定理，
$$ (a + h)^n = a^n + n a^{n-1} h + \binom{n}{2} a^{n-2} h^2 + \dots + h^n. $$
减去$a^n$再除以$h \ne 0$：
$$ \frac{(a + h)^n - a^n}{h} = n a^{n-1} + h \left( \binom{n}{2} a^{n-2} + \binom{n}{3} a^{n-3} h + \dots + h^{n-2} \right). $$
设$h_k \ne 0$且当$k \to \infty$时$h_k \to 0$。对于每个满足$j \ge 1$的幂$h_k^j$，它趋近于 0，所以由求和法则，括号部分趋近于$\binom{n}{2} a^{n-2}$。于是$h_k$乘以括号部分趋近于$0 \cdot \binom{n}{2} a^{n-2} = 0$，割线斜率趋近于$n a^{n-1}$。
:::

证明说明了比极限更多的内容。割线斜率是数$n a^{n-1}$加上一个含因子$h$的项，而缩小步长去掉的正是这一项。@fig:sec-powers画出了在$(1, 1)$处的切线，其中$x^n$的斜率为$n$。

::: figure fig:sec-powers {fig=s24-sec-powers width=0.95}
（a）$y = x^2$、$y = x^3$和$y = x^4$的图像都经过$(1, 1)$。它们在该点的切线（虚线）斜率分别为 2、3 和 4。（b）$y = \sqrt x$和$y = \frac1x$的图像也经过$(1, 1)$，切线斜率分别为$\frac12$和$-1$。
:::

::: pitfall pit:sec-binomial (和的幂)
$(a + h)^n$不等于$a^n + h^n$。犯了这个错误，$x^n$的割线斜率就会是$\frac{h^n}{h} = h^{n-1}$，对$n \ge 2$它趋近于 0，这样每个幂函数在各处都是平的。二项式定理的中间项给出了斜率。
:::

## 和与倍数

多项式是若干个幂的倍数之和，所以还需要一条规则。

::: proposition prop:sec-sum-rule (和与倍数的斜率)
设$f$和$g$的图像在$x = a$处的斜率分别为$p$和$q$，并设$c$是一个数。那么$f + g$的图像在$a$处的斜率是$p + q$，$cf$的斜率是$cp$。常数函数在各处的斜率都是 0。
:::

::: proof
对于$h \ne 0$，$f + g$的割线斜率是
$$ \frac{f(a + h) + g(a + h) - f(a) - g(a)}{h} = \frac{f(a + h) - f(a)}{h} + \frac{g(a + h) - g(a)}{h}, $$
也就是$f$和$g$的割线斜率之和。对于非零步长数列$h_n \to 0$，这两部分分别趋近于$p$和$q$，由@thm:sql-rules的求和法则得$p + q$。对于$cf$，割线斜率是$f$的割线斜率的$c$倍，由倍数法则得$cp$。常数函数的每条割线都是水平的，斜率为 0。
:::

::: example ex:sec-cubic (三次函数的切线)
设 $f(x) = x^3 - 3x$。由 @thm:sec-power 和 @prop:sec-sum-rule 知，其图像在 $x = a$ 处的斜率为 $3a^2 - 3$。在点 $(2, 2)$ 处，斜率为 $3 \cdot 4 - 3 = 9$，切线为 $y = 2 + 9(x - 2)$，即 $y = 9x - 16$。在 $x = 1$ 和 $x = -1$ 处，斜率为 0，切线为水平的。
:::

## 倒数与平方根

对于$\frac1x$和$\sqrt x$，S21 中没有二项式定理，但它们的割线斜率可以用另一种方式化简。

::: proposition prop:sec-reciprocal (1/x 的斜率)
设 $a \ne 0$。函数 $y = \frac1x$在点 $\left(a, \frac1a\right)$处的斜率为 $-\frac{1}{a^2}$。
:::

::: proof
取一个包含$a$、且不包含 0 的开区间。对于这个区间内的步长$h \ne 0$和$a + h$，把分数通分：
$$ \frac{1}{h}\left(\frac{1}{a + h} - \frac{1}{a}\right) = \frac{1}{h} \cdot \frac{a - (a + h)}{a(a + h)} = -\frac{1}{a(a + h)}. $$
若$h_n \to 0$，则$a(a + h_n) \to a^2 \ne 0$，由@thm:sql-rules的商法则得$-\frac{1}{a(a + h_n)} \to -\frac{1}{a^2}$。
:::

::: proposition prop:sec-root (平方根的斜率)
设 $a > 0$。函数 $y = \sqrt x$在点 $(a, \sqrt a)$处的斜率为 $\frac{1}{2\sqrt a}$。
:::

::: proof
对于满足$a + h > 0$的步长$h \ne 0$，把割线斜率的分子和分母同乘分子有理化因子$\sqrt{a + h} + \sqrt a$。由平方差公式得
$$ \frac{\sqrt{a + h} - \sqrt a}{h} = \frac{(a + h) - a}{h\left(\sqrt{a + h} + \sqrt a\right)} = \frac{1}{\sqrt{a + h} + \sqrt a}. $$
若$h_n \to 0$，则$a + h_n \to a$，且$\sqrt{a + h_n} \to \sqrt a$由@prop:sql-inside得出。分母趋近于$2\sqrt a > 0$，商法则给出斜率$\frac{1}{2\sqrt a}$。
:::

这两个结果都符合@thm:sec-power的规则。取$n = -1$时，规则$n a^{n-1}$给出$-a^{-2} = -\frac{1}{a^2}$；取$n = \frac12$时，它给出$\frac12 a^{-1/2} = \frac{1}{2\sqrt a}$。N1 证明了这个规则对一切实数指数都成立。

当$a = 0$时，平方根没有斜率。当$h > 0$时，它的割线斜率是$\frac{\sqrt h}{h} = \frac{1}{\sqrt h}$；当$h$缩小时，这些斜率无限增大：图像从原点沿$y$轴竖直向上。该处的切线是竖直的，而竖直线没有斜率。

::: check chk:sec-powers
1. 求$y = x^5$在$(-1, -1)$和$(2, 32)$处的斜率。
2. 求曲线$y = x^3 - 2x^2 + 4$在横坐标为$x = 2$的点处的切线。
3. 求$y = \frac1x$在$\left(2, \frac12\right)$处的斜率，以及$y = \sqrt x$在$(9, 3)$处的斜率。
4. $y = x^3 - 12x$ 的图像在哪里有水平切线？
:::
