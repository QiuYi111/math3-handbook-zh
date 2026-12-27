---
title: 练习
---

::: exercise exr:rrt-integer-candidates {level=1}
列出可能的整数根，然后找出所有根。

(a) $x^3 - 2x^2 - 5x + 6$ (b) $x^3 - x^2 - 4x + 4$
:::

::: exercise exr:rrt-list {level=1}
列出每个多项式的可能根。然后找出有理根（如果有）。

(a) $2x^3 - x + 3$ (b) $3x^2 + 5x - 2$ (c) $4x^3 - 1$
:::

::: exercise exr:rrt-check-root {level=1}
（a）证明$\frac{2}{3}$是$3x^3 - 2x^2 + 3x - 2$的根，并将该多项式因式分解。

（b）不计算，说明为什么$\frac{3}{2}$不是根。
:::

::: exercise exr:rrt-factor {level=1}
将$2x^3 - 3x^2 - 3x + 2$分解为具有整数系数的一次因式。
:::

::: exercise exr:rrt-no-rational {level=1}
（a）证明$x^3 + x + 1$没有有理根。

（b）证明它在 $-1$ 和 0 之间有一个根。
:::

::: exercise exr:rrt-sqrt-irrational {level=1}
证明$\sqrt{5}$和$\sqrt[3]{3}$是无理数。使用$x^2 - 5$和$x^3 - 3$的候选值。
:::

::: exercise exr:rrt-solve-cubic {level=2}
解 $2x^3 - 5x^2 - 4x + 3 = 0$。
:::

::: exercise exr:rrt-quartic {level=2}
求$x^4 + x^3 - 7x^2 - x + 6$的所有根，并将该多项式因式分解。
:::

::: exercise exr:rrt-mixed {level=2}
求$x^4 - 4x^2 + 3$的所有实数根。其中哪些是有理数？
:::

::: exercise exr:rrt-fractions-coeff {level=2}
求 $x^3 + \frac{1}{2}x^2 - \frac{5}{2}x + 1$ 的根。提示：首先将其化为具有整数系数的多项式。
:::

::: exercise exr:rrt-parameter {level=2}
对于哪些整数 $k$，多项式 $x^3 + kx + 2$ 有有理根？对每一个这样的 $k$，给出该根。
:::

::: exercise exr:rrt-depress {level=2}
（a）把$x = t - 1$代入$x^3 + 3x^2 - 2$，证明得到$t^3 - 3t$。

(b) 解 $x^3 + 3x^2 - 2 = 0$。
:::

::: exercise exr:rrt-irrational-sum {level=2}
（a）证明$1 + \sqrt{2}$是$x^2 - 2x - 1$的一个根。

（b）用两种方法证明$1 + \sqrt{2}$是无理数：一种用该多项式的候选根，另一种用@prop:rrt-sum-rational。
:::

::: exercise exr:rrt-cardano-clean {level=2}
使用卡尔丹公式计算$t^3 + 9t - 26$。证明它给出一个整数，并且这个整数是唯一的实根。
:::

::: exercise exr:rrt-parity {level=3}
设$f$是一个整数系数的多项式。

（a）证明：对任意整数$a$和$b$，$a - b$整除$f(a) - f(b)$。提示：$a^k - b^k = (a - b)\left(a^{k-1} + a^{k-2}b + \cdots + b^{k-1}\right)$。

（b）证明：如果$f(0)$和$f(1)$都是奇数，则$f$没有整数根。

（c）不列举候选值，证明$x^5 + 3x + 7$没有整数根。
:::

::: exercise exr:rrt-cardano-sum {level=3}
证明
$$ \sqrt[3]{2 + \sqrt{5}} + \sqrt[3]{2 - \sqrt{5}} = 1. $$
提示：找出一个以这个数为根、没有二次项的三次方程。
:::

::: exercise exr:rrt-monic-trick {level=3}
设 $f(x) = 2x^3 + x^2 + x - 1$。

（a）代入$y = 2x$，并证明$4f(x) = y^3 + y^2 + 2y - 4$。

(b) 求$y^3 + y^2 + 2y - 4$的有理根，再由这些有理根求$f$的有理根。

（c）说明这个技巧如何把每个整系数多项式变成首一多项式。
:::

::: exercise exr:rrt-negative-d {level=3}
设$f(x) = x^3 - 15x - 4$，如@ex:rrt-negative-d所示。

(a) 求$f$的所有三个根。

（b）假设存在一个数$i$满足$i^2 = -1$，并且按通常规则对它进行计算。证明$(2 + i)^3 = 2 + 11i$和$(2 - i)^3 = 2 - 11i$。

（c）把$\sqrt{-121} = 11i$代入卡尔丹公式。它给出$f$的哪个根？
:::

::: exercise exr:rrt-sum-sqrt {level=3}
求一个以$\sqrt{2} + \sqrt{5}$为根的四次整系数多项式。证明$\sqrt{2} + \sqrt{5}$是无理数。
:::

::: exercise exr:rrt-theodorus {level=4 source=oconnor1999th}
在《泰阿泰德篇》中，柏拉图记载，昔兰尼的泰奥多罗斯证明了3、5等一直到17的平方根都是无理数。用当时的说法，这些长度与单位长度不可公度。

（a）从2到17的整数$n$中，哪些使$\sqrt{n}$是无理数？

（b）用@thm:rrt-roots证明（a）的答案。

（c）不用有理根定理，证明$\sqrt{3}$是无理数。像F1中证明$\sqrt{2}$那样，设$\frac{p}{q}$为最简分数，并使用@prop:prm-euclid。

（d）为何（c）的证明对$\sqrt{4}$不成立？
:::

## 讨论

1. 你的朋友说：“有理根定理给出了多项式的根。”它给出了什么？没有给出什么？
2. 哪些多项式的候选根列表很短，哪些很长？比较$x^3 + 5x - 1$和$12x^3 + 5x - 30$。
3. 比较F1中$\sqrt{2}$是无理数的证明和第4节的证明。哪一个更容易改用来证明$\sqrt[3]{7}$是无理数？
4. 对于三次方程，何时查找有理根比用卡尔丹公式更好？何时用卡尔丹公式更好？
