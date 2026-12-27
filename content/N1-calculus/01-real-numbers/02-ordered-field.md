---
title: 有序域的公理
---

学校代数使用的规则不多，例如$a + b = b + a$和“如果$a < b$则$a + c < b + c$”。我们把这份清单完整写下来，因为本书的每个证明都依赖它。清单分三组：两种运算的规则、顺序的规则，以及在@sec:completeness-axiom处多出的一条关于空隙的规则。

::: definition def:reals-ordered-field (有序域)
一个**有序域**是一个集合$F$，它有两个元素$0 \neq 1$，两种运算$+$和$\cdot$，以及一个关系$<$，使得以下规则对所有$x, y, z$∈$F$都成立。

- （A1）$x + y = y + x$和$(x + y) + z = x + (y + z)$。
- (A2) $x + 0 = x$.
- （A3）每个$x$都有一个相反数$-x$，满足$x + (-x) = 0$。
- （M1）$xy = yx$和$(xy)z = x(yz)$。
- (M2) $x \cdot 1 = x$.
- 每个$x \neq 0$都有一个逆元$x^{-1}$，满足$x x^{-1} = 1$。
- (D) $x(y + z) = xy + xz$.
- （O1）恰好有一个成立：$x < y$、$x = y$、$y < x$。
- （O2）如果$x < y$和$y < z$，那么$x < z$。
- （O3）如果$x < y$，那么$x + z < y + z$。
- （O4）如果$x < y$且$0 < z$，那么$xz < yz$。
:::

::: lean def:reals-ordered-field
:::

A1 到 D 这些规则使$F$成为一个域：它们让你能加、减、乘、除。O1 到 O4 这些规则使$F$成为有序域。我们用$x - y$表示$x + (-y)$，用$x / y$表示$x y^{-1}$，用$x > y$表示$y < x$，用$x \le y$表示“$x < y$或$x = y$”。当$x > 0$时，数$x$是正数；当$x < 0$时，它是负数。

有理数$\mathbb{Q}$配上通常的运算和顺序，构成一个有序域。下一节将介绍的实数域也是一个有序域。集合$\{0, 1\}$配上$1 + 1 = 0$构成一个域，但不存在满足 O1 到 O4 的顺序，正如@ex:reals-no-order所示。

## 接下来的规则

学校代数中关于方程和不等式的所有规则，都是由这十一条公理推出的。我们在这里证明其中一些，让你看看方法，其余的留作练习。

::: proposition prop:reals-order-rules (顺序的规则)
在有序域中，对所有 $x, y, z$：

1. $0 \cdot x = 0$且$(-1)x = -x$。
2. 若$x < y$，则$-y < -x$。特别地，$x > 0$当且仅当$-x < 0$。
3. $x^2 \ge 0$，等号仅当$x = 0$时成立。特别地，$1 > 0$。
4. 如果$x < y$且$z < 0$，那么$xz > yz$。
5. 如果$0 < x < y$，那么$0 < 1/y < 1/x$。
6. 如果$x \le y$且$u \le v$，那么$x + u \le y + v$。
:::

::: proof
1. 由 D 和 A2，$0 \cdot x = (0 + 0) x = 0 \cdot x + 0 \cdot x$。两边加上$-(0 \cdot x)$，得$0 = 0 \cdot x$。于是$x + (-1)x = (1 + (-1))x = 0 \cdot x = 0$，所以$(-1)x$是$x$的相反数。（相反数是唯一的：若$x + a = 0$且$x + b = 0$，则$a = a + (x + b) = (a + x) + b = b$。）
2. 由 O3，在$x < y$两边加上$-x - y$，得$-y < -x$。
3. 若$x > 0$，则取$z = x$用 O4 得$x \cdot x > 0 \cdot x = 0$。若$x < 0$，则由第2部分得$-x > 0$，且$x^2 = (-x)^2 > 0$，因为$(-x)(-x) = (-1)(-1)x^2$和$(-1)(-1) = -(-1) = 1$。若$x = 0$，则$x^2 = 0$。又因$1 = 1^2$和$1 \neq 0$，所以$1 > 0$。
4. 由第2部分，$-z > 0$。由 O4 得$x(-z) < y(-z)$，即$-xz < -yz$，再由第2部分得$yz < xz$。
5. 先证$1/x > 0$：若$1/x < 0$，则由第4部分得$1 = x \cdot (1/x) < 0$，这与第3部分矛盾。同理$1/y > 0$。用 O4 将$x < y$乘以正数$1/(xy)$，得$1/y < 1/x$。
6. 由 O3 得$x + u \le y + u$和$y + u \le y + v$，再由 O2 把两者接起来。
:::

::: example ex:reals-no-order (没有顺序的域)
设$F = \{0, 1\}$，其中$1 + 1 = 0$。假设$F$有一个满足 O1 到 O4 的顺序。由@prop:reals-order-rules的第3部分得$1 > 0$。再由 O3 得$1 + 1 > 0 + 1 = 1 > 0$，于是由 O2 得$1 + 1 > 0$。但$1 + 1 = 0$，而 O1 不允许$0 > 0$。所以不存在这样的顺序。同样的论证表明，在有序域中，数$1$、$1 + 1$、$1 + 1 + 1$等都互不相同且为正。因此，有序域中包含$\mathbb{N}$的一个副本、一个$\mathbb{Z}$的副本和一个$\mathbb{Q}$的副本。
:::

## 绝对值

在数轴上，一个数有大小和方向。绝对值不管方向。

::: definition def:reals-absolute-value (绝对值)
有序域中$x$的**绝对值**是
$$ \lvert x \rvert = \begin{cases} x & \text{if } x \ge 0, \\ -x & \text{if } x < 0 . \end{cases} $$
$x$与$y$之间的距离是$\lvert x - y \rvert$。
:::

所以$\lvert 3 \rvert = 3$、$\lvert -3 \rvert = 3$和$\lvert 0 \rvert = 0$。$-2$与$3$之间的距离是$\lvert -2 - 3 \rvert = 5$，这是从一个点到另一个点的单位步数。@fig:reals-abs-distance画了两个距离，并画出了某个点周围所有在给定距离内的点的集合。

::: figure fig:reals-abs-distance {fig=n1-abs-distance width=1}
绝对值作为距离。(a) $\lvert x - y \rvert$是从$x$到$y$的线段长度，顺序无关：$\lvert -2 - 3 \rvert = \lvert 3 - (-2) \rvert = 5$。(b) 满足$\lvert x - 1 \rvert < 2$的点$x$构成从$-1$到$3$的开区间，即半径为 2、圆心为 1 的开区间。
:::

下面的规则可以通过分别检查情形$x \ge 0$和$x < 0$，由定义得出。

::: proposition prop:reals-abs-rules (绝对值的规则)
对所有 $x, y$ 和每一个 $a \ge 0$：

1. $\lvert x \rvert \ge 0$，等号成立当且仅当$x = 0$，且$\lvert -x \rvert = \lvert x \rvert$。
2. $-\lvert x \rvert \le x \le \lvert x \rvert$.
3. $\lvert xy \rvert = \lvert x \rvert \, \lvert y \rvert$.
4. $\lvert x \rvert \le a$当且仅当$-a \le x \le a$。把两处的$<$都换成相应的符号，结论同样成立。
:::

第四部分将一个关于距离的陈述转化为两个不含绝对值的不等式。用$x - c$代替$x$后，它读作
$$ \lvert x - c \rvert < r \quad \Longleftrightarrow \quad c - r < x < c + r . $$ {#eq:reals-abs-interval}
这种形式在全卷每一章都会出现：“$x$到$c$的距离小于$r$”。

::: example ex:reals-abs-solve (含有绝对值的不等式)
1. $\lvert 2x - 5 \rvert < 3$表示$-3 < 2x - 5 < 3$，所以$2 < 2x < 8$和$1 < x < 4$。
2. $\lvert x - 1 \rvert < \lvert x + 1 \rvert$说的是：$x$到1的距离比到$-1$的距离小。两边都不小于0，所以可以平方：$x^2 - 2x + 1 < x^2 + 2x + 1$，即$x > 0$。图示也相符：到1的距离比到$-1$的距离小的点，都在中点0的右侧。
3. $\lvert x^2 - 4 \rvert \le 5$表示$-5 \le x^2 - 4 \le 5$，因此$x^2 \le 9$，即$-3 \le x \le 3$。左不等式$x^2 \ge -1$对每一个$x$都成立。
:::

## 三角不等式

::: theorem thm:reals-triangle (三角不等式)
对有序域中的任意$x$和$y$，都有$\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$。
:::

::: proof
由@prop:reals-abs-rules的第2部分，有$-\lvert x \rvert \le x \le \lvert x \rvert$和$-\lvert y \rvert \le y \le \lvert y \rvert$。再用量@prop:reals-order-rules的第6部分把这两式相加：
$$ -\bigl(\lvert x \rvert + \lvert y \rvert\bigr) \le x + y \le \lvert x \rvert + \lvert y \rvert . $$
第四部分结合$a = \lvert x \rvert + \lvert y \rvert$，将@prop:reals-abs-rules转化为$\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$。
:::

::: lean thm:reals-triangle
:::

@fig:reals-triangle-inequality说明了什么时候两边相等。如果$x$和$y$方向相同，两步就叠加起来，于是取等号。如果它们方向相反，一步的一部分会被另一步抵消，左边就变小。当$x = 5$且$y = -2$时，左边是$3$，右边是$7$。

::: figure fig:reals-triangle-inequality {fig=n1-triangle-inequality width=1}
数轴上的三角不等式。每个数都画成从0出发的一段。 (a) $x = 3$和$y = 2$指向同一方向：$\lvert x + y \rvert = 5 = \lvert x \rvert + \lvert y \rvert$。 (b) $x = 5$和$y = -2$指向相反方向：$\lvert x + y \rvert = 3 < 7 = \lvert x \rvert + \lvert y \rvert$。
:::

这个名字来源于平面，其中三角形的三条边遵循相同的规则（A1已对向量证明了这一点）。在直线上，我们最常将其用于距离。用$x - z$和$z - y$代替$x$和$y$时，它给出
$$ \lvert x - y \rvert \le \lvert x - z \rvert + \lvert z - y \rvert , $$ {#eq:reals-triangle-distance}
从$x$经$z$到$y$的行程，绝不短于直达行程。在第二章，这一步将“$a_n$接近$L$且$L$接近$M$”转化为“$a_n$接近$M$”。

::: check chk:ordered-field
1. 已知$1 > 0$，哪个公理能推出$x + 1 > x$？
2. 解$\lvert x + 2 \rvert \le 1$，并将答案写成两个不等式。
3. 求 $x$ 和 $y$，已知 $\lvert x + y \rvert = 1$ 和 $\lvert x \rvert + \lvert y \rvert = 9$。
:::
