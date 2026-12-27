---
title: 综合除法
---

在S15第3章中，我们用霍纳法（@ex:poly-value）求出了$p(x) = 2x^3 - 5x^2 + x - 4$在$x = 3$处的值。从2开始，乘以3，再加上下一个系数，反复进行：
$$ 2, \qquad 2 \cdot 3 - 5 = 1, \qquad 1 \cdot 3 + 1 = 4, \qquad 4 \cdot 3 - 4 = 8. $$
现在用长除法，将同一个$p(x)$除以$x - 3$。商是$2x^2 + x + 4$，余数是8：
$$ 2x^3 - 5x^2 + x - 4 = (x - 3)\left(2x^2 + x + 4\right) + 8. $$
霍纳方案中的数2、1、4和8，就是商和余式的系数（@fig:pdiv-compare）。本节我们来看为什么会这样，并得到一种除以$x - a$的简便方法。

::: figure fig:pdiv-compare {fig=s17-pdiv-compare width=1}
$2x^3 - 5x^2 + x - 4$除以$x - 3$，做了两次。（a）长除法：标记的项是各当前余式的首项，系数为2、1、4，其余数为8。（b）综合除法只保留这些数，排成一行。
:::

## 除以$x - a$的长除法中的一步

看除以$x - a$的长除法中的一步。设当前余式为$c\,x^k + e\,x^{k-1} + (\text{lower terms})$。商的新项是$c\,x^{k-1}$，乘积是$c\,x^{k-1}(x - a) = c\,x^k - ac\,x^{k-1}$。我们把它减去：
$$ \left(c\,x^k + e\,x^{k-1} + \cdots\right) - \left(c\,x^k - ac\,x^{k-1}\right) = (e + ac)\,x^{k-1} + \cdots. $$
低次项保持不变。因此，每一步中新的首项系数，等于原来的下一个系数加上$a$倍的原来的首项系数。这就是霍纳方案中的一步：乘以$a$，再加上下一个系数。长除法剩下的部分只是抄写各项，所以可以省略。

## 方法

::: definition def:pdiv-synthetic (综合除法)
设$p(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0$是次数为$n \ge 1$的多项式，$a$是一个数。$p$除以$x - a$的**综合除法**按以下规则计算数$b_{n-1}, b_{n-2}, \ldots, b_0$和$r$
$$ b_{n-1} = a_n, \qquad b_{k-1} = a_k + a\,b_k \ \text{ for } k = n - 1, \ldots, 1, \qquad r = a_0 + a\,b_0. $$
:::

在纸上，我们把$p$的系数排成一行，$a$写在左边（@fig:pdiv-synthetic）。第一个数直接移下来。然后，把底行的每个数乘以$a$，把乘积写在下一个系数的下面，再把这一列相加。

::: figure fig:pdiv-synthetic {fig=s17-pdiv-synthetic width=0.8}
$2x^3 - 5x^2 + x - 4$除以$x - 3$的综合除法。底行的每个数都乘以3，再移到下一列（斜向箭头），每列相加。底行的2、1、4给出商$2x^2 + x + 4$，最后一个数8是余式。
:::

::: theorem thm:pdiv-synthetic (综合除法给出商和余式)
设$b_{n-1}, \ldots, b_0$和$r$来自$p(x) = a_nx^n + \cdots + a_0$除以$x - a$的综合除法。那么
$$ p(x) = (x - a)\left(b_{n-1}x^{n-1} + \cdots + b_1x + b_0\right) + r. $$
所以，$q(x) = b_{n-1}x^{n-1} + \cdots + b_0$是商，数$r$是$p$除以$x - a$的余式。
:::

::: proof
我们展开$(x - a)\,q(x)$。乘积$x \cdot q(x)$给出$k = 1, \ldots, n$的项$b_{k-1}x^k$，而$-a \cdot q(x)$给出$k = 0, \ldots, n - 1$的项$-a\,b_kx^k$。因此在$(x - a)\,q(x)$中：

- $x^n$的系数是$b_{n-1} = a_n$；
- 对于$1 \le k \le n - 1$，$x^k$的系数是$b_{k-1} - a\,b_k$，而规则$b_{k-1} = a_k + a\,b_k$使它成为$a_k$；
- 常数项是$-a\,b_0$，而规则$r = a_0 + a\,b_0$使它成为$a_0 - r$。

所以$(x - a)\,q(x) = p(x) - r$，或$p(x) = (x - a)\,q(x) + r$。余式$r$是一个数，所以它是0，或者次数为0，小于$x - a$的次数1。由@thm:pdiv-division可知，$q$是商，$r$是余式。
:::

::: example ex:pdiv-synthetic-examples
（a）将$x^4 - 16$除以$x - 2$。系数是$1, 0, 0, 0, -16$，且$a = 2$。底行是
$$ 1, \quad 0 + 2 \cdot 1 = 2, \quad 0 + 2 \cdot 2 = 4, \quad 0 + 2 \cdot 4 = 8, \quad -16 + 2 \cdot 8 = 0. $$
所以$x^4 - 16 = (x - 2)\left(x^3 + 2x^2 + 4x + 8\right)$，余数为0。

（b）本章开头。对于$x^3 - 2x^2 - 5x + 6$和$a = 3$，底行是$1, 1, -2, 0$：商是$x^2 + x - 2$，余式是0。对于$a = 2$，底行是$1, 0, -5, -4$：商是$x^2 + 0x - 5 = x^2 - 5$，余式是$-4$。
:::

## 除以$ax - b$

要除以$2x - 1$，写成$2x - 1 = 2\left(x - \frac{1}{2}\right)$。我们用综合除法除以$x - \frac{1}{2}$，然后整体乘上因子2。

::: proposition prop:pdiv-linear-divisor (除以一次多项式)
设$a \ne 0$，并设$Q$和$r$分别是$p$除以$x - \frac{b}{a}$的商和余式。那么$p$除以$ax - b$的商是$\frac{1}{a}Q$，余式是同一个数$r$。
:::

::: proof
我们有$p = \left(x - \frac{b}{a}\right)Q + r$。由于$x - \frac{b}{a} = \frac{1}{a}(ax - b)$，这就是$p = (ax - b) \cdot \frac{1}{a}Q + r$。数$r$是0，或者次数为0，小于$ax - b$的次数1。由@thm:pdiv-division可知，$\frac{1}{a}Q$是商，$r$是余式。
:::

::: example ex:pdiv-synthetic-linear
将$6x^3 + x^2 - 4x + 1$除以$2x - 1$。用$x - \frac{1}{2}$进行综合除法，得到底行
$$ 6, \quad 1 + \tfrac{1}{2} \cdot 6 = 4, \quad -4 + \tfrac{1}{2} \cdot 4 = -2, \quad 1 + \tfrac{1}{2}(-2) = 0. $$
所以$Q = 6x^2 + 4x - 2$且$r = 0$。除以$2x - 1$的商是$\frac{1}{2}Q = 3x^2 + 2x - 1$。
:::

综合除法只适用于形如$x - a$的除式，或者用上面的步骤处理形如$ax - b$的除式。对于次数为2的除式，比如$x^2 + 1$，我们用长除法。

::: pitfall pit:pdiv-synthetic-sign
对于除式$x + 2$，左边的数是$-2$，不是2，因为$x + 2 = x - (-2)$。用2时，你除的是$x - 2$。另外，每缺一个幂次，就写一个0。对于$x^4 - 16$，上面一行是$1, 0, 0, 0, -16$，不是$1, -16$。
:::

底行的最后一个数是$r = a_0 + a\,b_0$。在霍纳方案中，它就是值$p(a)$。所以，$p$除以$x - a$的余式，就是$p$在$a$处的值。本章开头正是从这个事实出发的。

::: check chk:pdiv-synthetic
1. 用综合除法将$x^3 + 4x^2 - 3x - 10$除以$x - 2$。
2. 除以$x + 5$时，哪个数在左边？
3. 用综合除法将$2x^3 - x + 3$除以$x + 1$。
4. 将$3x^2 + 5x - 2$除以$3x - 1$。
:::
