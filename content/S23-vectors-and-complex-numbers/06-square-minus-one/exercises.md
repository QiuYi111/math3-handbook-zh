---
title: 练习
---

::: exercise exr:cx-parts {level=1}
写出每个数的实部和虚部。说明它是实数、纯虚数，还是都不是。

(a) $6 - i$ (b) $-4$ (c) $7i$ (d) $\frac{2 + i}{3}$ (e) $i^2$ (f) $0$
:::

::: exercise exr:cx-compute {level=1}
计算。

(a) $(4 + i) + (2 - 3i)$ (b) $(4 + i) - (2 - 3i)$ (c) $(4 + i)(2 - 3i)$ (d) $(1 + 2i)^2$ (e) $(2 - i)(2 + i)$ (f) $i(1 - i)$ (g) $(1 + i)^3$
:::

::: exercise exr:cx-powers {level=1}
计算。

(a) $i^9$ (b) $i^{15}$ (c) $i^{42}$ (d) $(-i)^5$ (e) $i + i^2 + i^3 + \dots + i^8$ (f) $\frac{1}{i^3}$
:::

::: exercise exr:cx-conjugates {level=1}
设$z = 2 - 5i$和$w = -1 + 3i$。计算$\overline{z}$、$\overline{w}$、$z\overline{z}$、$z + \overline{z}$和$z - \overline{z}$。然后计算$\overline{zw}$和$\overline{z}\,\overline{w}$，并加以比较。
:::

::: exercise exr:cx-solve-simple {level=1}
在$\mathbb{C}$中求解。

(a) $z^2 = -16$ (b) $z^2 = -7$ (c) $z^2 + 9 = 0$ (d) $z^2 + 2z + 2 = 0$
:::

::: exercise exr:cx-root-pitfall {level=1}
(a) 计算$\sqrt{-3} \cdot \sqrt{-12}$和$\sqrt{(-3)(-12)}$。

(b) 计算$\sqrt{-3} \cdot \sqrt{12}$和$\sqrt{(-3) \cdot 12}$。

(c) 规则$\sqrt{a}\sqrt{b} = \sqrt{ab}$在哪一部分中不成立？用一句话说明原因。
:::

::: exercise exr:cx-divide {level=2}
计算，并用乘法检验（a）。

(a) $\frac{1 + 3i}{1 - i}$ (b) $\frac{4 - 2i}{i}$ (c) $\frac{5}{2 - i}$ (d) $\frac{2 + i}{3 + 4i}$
:::

::: exercise exr:cx-equal-solve {level=2}
求实数$x$和$y$。

(a) $(2x - y) + (x + y)i = 1 + 5i$ (b) $(x + yi)(1 + 2i) = 7 + 4i$
:::

::: exercise exr:cx-real-condition {level=2}
对于哪些实数 $t$，$(1 + ti)(2 + i)$是实数？对于哪些实数，它是纯虚数？
:::

::: exercise exr:cx-quadratics {level=2}
求解，并用韦达定理检验（c）。

(a) $z^2 - 6z + 13 = 0$ (b) $3z^2 - 2z + 1 = 0$ (c) $z^2 + z + 1 = 0$
:::

::: exercise exr:cx-from-roots {level=2}
（a）求一个具有实系数且解为$-1 + 4i$的二次方程。

(b) 求一个解为$2i$和$-2i$的二次方程。

(c) 是否存在实系数二次方程，其两个解分别为$i$和$1 + i$？请说明。
:::

::: exercise exr:cx-sqrt {level=2}
如@ex:cx-sqrt-3-4i所示，求$-5 + 12i$和$2i$的平方根。把各自的每一个根平方，进行检验。
:::

::: exercise exr:cx-false-proof {level=2}
一位朋友写道：
$$ -1 = i \cdot i = \sqrt{-1} \cdot \sqrt{-1} = \sqrt{(-1)(-1)} = \sqrt{1} = 1. $$
找出错误的步骤，并向你的朋友解释这个错误。
:::

::: exercise exr:cx-cardano-use {level=2}
用@eq:cx-cardano求$x^3 = 6x + 6$的一个实数解。不用计算器检验：令$u = \sqrt[3]{4}$，$v = \sqrt[3]{2}$，计算$uv$和$u^3 + v^3$。
:::

::: exercise exr:cx-bombelli-other {level=2}
用$x^3 - 15x - 4$除以$x - 4$，求$x^3 = 15x + 4$的另外两个解。与@fig:cx-opening比较。
:::

::: exercise exr:cx-associative {level=3}
设$z = a + bi$，$w = c + di$，$u = e + fi$。用@eq:cx-product证明$(zw)u = z(wu)$。这就完成了@prop:cx-rules(b)的证明。
:::

::: exercise exr:cx-sqrt-general {level=3}
设$a$和$b$是实数，且$b \ne 0$；设$(x + yi)^2 = a + bi$，其中$x$和$y$都是实数。

(a) 证明$x^2 + y^2 = \sqrt{a^2 + b^2}$。

(b) 求$x^2$和$y^2$。证明$a + bi$恰好有两个平方根，且二者互为相反数。

(c) 用你推导出的$3 + 4i$的公式，与@ex:cx-sqrt-3-4i比较。
:::

::: exercise exr:cx-complex-coefficients {level=3}
解$z^2 - 3z + (3 - i) = 0$。两个解是共轭复数吗？为什么@thm:cx-quadratic不适用？
:::

::: exercise exr:cx-depress {level=3}
(a) 证明代换$x = y + 2$把$x^3 - 6x^2 + 9x - 4 = 0$化为$y^3 = 3y + 2$。

(b) 用@eq:cx-cardano解$y^3 = 3y + 2$，并求出第一个方程的解$x$。

(c) 说明为什么代换$x = y - \frac{b}{3}$能把每个三次方程$x^3 + bx^2 + cx + d = 0$化成不含$y^2$项的三次方程。
:::

::: exercise exr:cx-conj-poly {level=3}
设$p(z) = z^3 + bz^2 + cz + d$，其中$b$、$c$、$d$都是实数。

(a) 证明：对每个复数$z$，都有$p(\overline{z}) = \overline{p(z)}$。

(b) 由此推出：若$z$是$p(z) = 0$的解，则$\overline{z}$也是解。

(c) 验证$1 + i$是$z^3 - 4z^2 + 6z - 4 = 0$的解，并求出全部三个解。
:::

::: exercise exr:cx-z-squared-conj {level=4 source=andreescu2005}
求所有满足$z^2 = \overline{z}$的复数$z$。
:::

## 谈谈它

1. 一位朋友说：“方程 $x^2 + 1 = 0$ 没有解。”另一位朋友说：“它有两个解。”谁说得对？写出一条在所有情况下都成立的正确句子。
2. 很久以前，许多数学家也不接受负数。讨论一下，什么能让一种新的数被接受：行之有效的规则、一个图形，还是解决问题的用途？
3. 为什么复数可以逐部分相加，却不能逐部分相除？回答时请用@fig:cx-product-grid。
4. 项目：了解1535年的竞赛以及塔尔塔利亚与卡尔达诺之间的争执，把故事讲给全班听。指出哪些部分是确凿的事实，哪些只是某一方的说法。
