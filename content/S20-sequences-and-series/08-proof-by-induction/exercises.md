---
title: 练习
---

::: exercise exr:dmn-write {level=1}
对于每一个陈述，写出$P(1)$、$P(n)$和$P(n + 1)$的完整内容。（a）$1 + 5 + 9 + \dots + (4n - 3) = n(2n - 1)$。（b）$7^n - 1$能被6整除。（c）$3^n \ge 2n + 1$。
:::

::: exercise exr:dmn-three-step {level=1}
由数学归纳法证明：对每一个整数$n \ge 1$，都有$1 + 4 + 7 + \dots + (3n - 2) = \frac{n(3n - 1)}{2}$。
:::

::: exercise exr:dmn-product {level=1}
计算 $\left(1 + \frac11\right)\left(1 + \frac12\right)\left(1 + \frac13\right)$，猜测 $n$ 个这样的因数的乘积的公式，并用数学归纳法证明它。
:::

::: exercise exr:dmn-find-error {level=1}
兰兰想要证明$2 + 4 + \dots + 2n = n(n + 1)$。她的步骤写的是：“$2 + 4 + \dots + 2n + 2(n + 1) = (n + 1)(n + 2)$。从两边减去$2(n + 1)$：$2 + 4 + \dots + 2n = (n + 1)(n + 2) - 2(n + 1) = n(n + 1)$，这是正确的。” 什么错了？写出一个正确的步骤。
:::

::: exercise exr:dmn-neighbours {level=2}
证明对每一个$n \ge 1$都成立$1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}$。
:::

::: exercise exr:dmn-guess-thirds {level=2}
计算 $S_n = \frac1{1 \cdot 4} + \frac1{4 \cdot 7} + \dots + \frac1{(3n - 2)(3n + 1)}$ 对于 $n = 1, 2, 3$。猜测一个公式，如同 @ex:dmn-guess，并用数学归纳法证明它。
:::

::: exercise exr:dmn-six {level=2}
证明对每一个$n \ge 1$，$n^3 + 5n$都能被6整除。可使用$n(n + 1)$是偶数这一事实。
:::

::: exercise exr:dmn-cubes {level=2}
证明$2^n > n^3$在$n = 9$时为假，在$n = 10$时为真。证明它对每一个$n \ge 10$都成立。用$\left(\frac{n + 1}{n}\right)^3 < 2$代替$n \ge 10$。
:::

::: exercise exr:dmn-recursive {level=2}
一个数列具有 $a_1 = 2$ 和 $a_{n + 1} = 3a_n - 2$，关于 $n \ge 1$。计算 $a_2, a_3, a_4$。猜测一个形式为 $a_n = 3^{n - 1} + c$ 的公式，并用数学归纳法证明它。
:::

::: exercise exr:dmn-fib-bound {level=2}
证明对每个$n \ge 1$，$F_n < 2^n$都成立，其中$F_n$是斐波那契数。用两个奠基情形$n = 1$和$n = 2$，以及从$n$和$n + 1$到$n + 2$的递推步骤。
:::

::: exercise exr:dmn-lines {level=2}
画$n$条直线在平面上，使得没有两条平行，且没有三条交于同一点。证明它们将平面分成$1 + \frac{n(n + 1)}{2}$个区域。在每一步中，计算原有直线将新直线分割成多少段。
:::

::: exercise exr:dmn-coins {level=2}
硬币面值为 3 和 5。证明任意大于等于 8 的整数金额都可以用这些硬币支付。使用@thm:dmn-strong并验证三个基础情况：8、9 和 10，然后从$n - 2$推导到$n + 1$。
:::

::: exercise exr:dmn-binary {level=3}
每一个自然数$n \ge 1$都可以表示为不同的2的幂之和，例如$13 = 8 + 4 + 1$。使用@thm:dmn-strong和不超过$n$的最大2的幂。
:::

::: exercise exr:dmn-fib-add {level=3}
设$m \ge 1$为定值，且设$F_0 = 0$。证明对任意$n \ge 1$都有$F_{m + n} = F_{m - 1}F_n + F_m F_{n + 1}$。先验证$m = 3$和$n = 4$的情形。
:::

::: exercise exr:dmn-all-equal {level=3}
找出错误。“设$P(n)$为：若$a$和$b$是整数$\ge 1$，且其中较大的是$n$，则$a = b$。$P(1)$成立，因为此时$a = b = 1$。假设$P(n)$，令$a$和$b$中较大的为$n + 1$。那么$a - 1$和$b - 1$中较大的是$n$，所以由$P(n)$得$a - 1 = b - 1$，且$a = b$。因此所有整数都相等。”
:::

::: exercise exr:dmn-squares-bound {level=3}
尝试用数学归纳法证明$1 + \frac14 + \frac19 + \dots + \frac1{n^2} < 2$，并观察归纳步骤为何不成立。然后证明对所有$n \ge 1$成立的更强命题$1 + \frac14 + \dots + \frac1{n^2} \le 2 - \frac1n$。
:::

## 谈谈它

1. 为什么多米诺骨牌需要两个条件？为一个假命题构造一排多米诺骨牌，使其基础情形为真，但递推步骤为假；再构造一排，使其基础情形为真，递推步骤也为真。
2. 数学归纳法可以证明一个公式，却无法发现它。本章中的公式是从哪里来的呢？
3. 在@exr:dmn-squares-bound中，更强的命题比较弱的命题更容易证明。这如何可能？
