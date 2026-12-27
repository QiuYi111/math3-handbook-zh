---
title: 练习
---

::: exercise exr:bnt-expand {level=1}
展开 (a) $(x + 1)^4$, (b) $(x - 2)^4$, (c) $(2 + y)^5$。
:::

::: exercise exr:bnt-six {level=1}
写出帕斯卡三角形的第6行，并展开$(a + b)^6$和$(a - b)^6$。
:::

::: exercise exr:bnt-coefficients {level=1}
求 (a) $(x + 3)^7$中$x^4$的系数，(b) $(1 - 2x)^6$中$x^2$的系数。
:::

::: exercise exr:bnt-third {level=1}
求$(x - 2)^{10}$的第三项。
:::

::: exercise exr:bnt-estimate-two {level=1}
用级数的前几项估算$1.01^8$和$0.98^5$，精确到小数点后四位。然后用计算器验证。
:::

::: exercise exr:bnt-hundred-one {level=1}
用二项式定理计算$101^4$和$1001^3$，不使用计算器。
:::

::: exercise exr:bnt-no-x {level=2}
求在 (a) $\left(x + \frac{1}{x}\right)^8$、(b) $\left(2x - \frac{1}{x^2}\right)^6$ 中不含$x$的项。
:::

::: exercise exr:bnt-plus-minus {level=2}
化简$(a + b)^4 + (a - b)^4$。然后不使用计算器，求$\left(\sqrt{2} + 1\right)^4 + \left(\sqrt{2} - 1\right)^4$。
:::

::: exercise exr:bnt-find-n {level=2}
(a) 在$(1 + x)^n$中，$x^2$的系数是 45。求$n$。(b) 在$(1 + 2x)^n$中，$x$的系数是 24。求$n$和$x^2$的系数。
:::

::: exercise exr:bnt-middle {level=2}
求$\left(x - \frac{1}{x}\right)^{10}$的中间项。
:::

::: exercise exr:bnt-largest {level=2}
$(1 + x)^{15}$中哪些系数最大？求出它们的值。
:::

::: exercise exr:bnt-three {level=2}
用二项式定理证明$\sum_{k=0}^{n} \binom{n}{k} 2^k = 3^n$。再通过计算给$n$名学生每人发一枚红、白或蓝徽章的方法数，来证明它。
:::

::: exercise exr:bnt-odd-committee {level=2}
一个俱乐部有10名成员。可以组成多少个成员人数为奇数的委员会？
:::

::: exercise exr:bnt-two-chairs {level=3}
通过计数证明：对每个$n \ge 2$，$\sum_{k=2}^{n} k(k - 1) \binom{n}{k} = n(n - 1) 2^{n-2}$成立。
:::

::: exercise exr:bnt-thousand {level=3}
$1.01^{1000}$大于1000吗？不用计算器判断。
:::

::: exercise exr:bnt-divisible {level=3}
用二项式定理证明：对每个整数$n \ge 1$，$6^n - 1$能被5整除，$9^n - 1$能被8整除。
:::

::: exercise exr:bnt-last-digits {level=3}
不用计算器，求$11^{10}$和$9^{10}$的最后两位数字。
:::

::: exercise exr:bnt-vandermonde {level=4}
设$m, n, r$为整数，且满足$r \le m$和$r \le n$。比较$(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$两边$x^r$的系数，并证明它。
$$ \sum_{k=0}^{r} \binom{m}{k} \binom{n}{r - k} = \binom{m + n}{r}. $$
第二种证明：用由$m$名女性和$n$名男性中选出$r$人组成的委员会来证明。然后证明$\sum_{k=0}^{n} \binom{n}{k}^2 = \binom{2n}{n}$。
:::

::: exercise exr:bnt-root-three {level=4}
证明：对每个$n \ge 1$，$\left(2 + \sqrt{3}\right)^n + \left(2 - \sqrt{3}\right)^n$是偶数。由此推出$\left(2 + \sqrt{3}\right)^n$比一个整数略小，并求出$n = 5$时那个整数。
:::

## 讨论一下

1. 11的幂给出了帕斯卡三角形前几行的数字，直到第4行。101的幂以每两位为一组的形式给出这些数字，例如$101^2 = 10201$。它们最多能管到第几行？为什么？
2. 本章用两种方法证明二项式定理：字母串计数法和数学归纳法。哪种证明更容易让你记住公式？用长度为3的字母串向朋友讲解计数证明。
3. 一位朋友写道：$(a + b)^2 = a^2 + b^2$，“因为幂要进入括号”。你会用哪个数字例子和哪幅图来说服这位朋友？

项目：估计值$1.05^n \approx 1 + 0.05n + \frac{n(n - 1)}{2} 0.05^2$用了二项式定理的前三项。制作一个表格，列出$n = 1, 2, \dots, 20$、估计值和计算器得到的值。从哪个$n$开始，估计值的误差超过1%？解释为什么估计值总是偏小。
