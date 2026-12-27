---
title: 练习
---

::: exercise exr:mrdp-odd-composites {level=1}
证明奇合数集是丢番图集。给出一个多项式方程来表示它。
:::

::: exercise exr:mrdp-order {level=1}
证明$x \le y$是丢番图关系，并证明$z = \max(x, y)$和$z = \min(x, y)$也是。
:::

::: exercise exr:mrdp-descent {level=1}
数对$(97, 56)$是$x^2 - 3 y^2 = 1$的解。反复使用@thm:mrdp-pell-solutions中的下降步骤，直到到达$(1, 0)$。这时$(97, 56)$的下标$n$是多少？
:::

::: exercise exr:mrdp-coprime {level=2}
证明$\{ (a, b) : \gcd(a, b) = 1 \}$是丢番图集。分别讨论$a = 0$和$b = 0$的情形。
:::

::: exercise exr:mrdp-not-divides {level=2}
证明关系“$x$不能整除$y$”是丢番图的。注意处理$x = 0$的情形。
:::

::: exercise exr:mrdp-double {level=2}
利用加法公式证明$x_{2n} = 2 x_n^2 - 1$和$y_{2n} = 2 x_n y_n$。由$x_3(2) = 26$和$y_3(2) = 15$计算$x_6(2)$和$y_6(2)$。
:::

::: exercise exr:mrdp-mod-a {level=2}
证明对所有$n$，$x_n(a) \equiv 1 \pmod{a - 1}$和$x_n(a) \equiv (-1)^n \pmod{a + 1}$成立。
:::

::: exercise exr:mrdp-power-two {level=2}
证明：不是$2$的幂的数构成一个丢番图集。然后利用@thm:mrdp-exponential证明：$2$的幂也构成一个丢番图集。
:::

::: exercise exr:mrdp-primes-bounded {level=2}
证明素数构成一个丢番图集，通过@cor:mrdp-bounded和@exr:mrdp-not-divides，无需威尔逊定理或@thm:mrdp-mrdp。
:::

::: exercise exr:mrdp-register-small {level=2}
一行程序$\mathrm{dec}(1, 2)$处于正常形式。对于输入$x = 3$，写出$s$，最小的$K$值@alg:mrdp-arithmetize，以及数字$I$$R_1$$Z_1$$L_1$$L_2$$M_1$。检查@prop:mrdp-register中的条件(9)。
:::

::: exercise exr:mrdp-pell-units {level=3}
给出@thm:mrdp-pell-solutions的第二个证明。证明$\mathbb{N}^2$中的解$(x, y) \ne (1, 0)$满足$x + y \sqrt{d} \ge a + \sqrt{d}$。然后证明$x + y \sqrt{d}$位于某个区间$[\varepsilon^n, \varepsilon^{n + 1})$内，其中$\varepsilon = a + \sqrt{d}$，再除以$\varepsilon^n$。
:::

::: exercise exr:mrdp-gcd-y {level=3}
证明$\gcd(y_m, y_n) = y_{\gcd(m, n)}$对任何$a \ge 2$的佩尔序列成立。
:::

::: exercise exr:mrdp-infinitely-many {level=3}
证明不存在一个算法可以判断具有整数系数的多项式方程在$\mathbb{N}$中是否有无穷多个解。
:::

::: exercise exr:mrdp-positive {level=3}
证明不存在一个算法，可以判断一个具有整数系数的多项式方程是否有正整数解。
:::

::: exercise exr:mrdp-matiyasevich1970 {level=4 source=matiyasevich1970}
马蒂亚谢维奇使用了斐波那契数$F_0 = 0$、$F_1 = 1$、$F_{n + 2} = F_{n + 1} + F_n$。证明$F_{n + 1}^2 - F_{n + 1} F_n - F_n^2 = (-1)^n$，并且$y^2 - xy - x^2 = \pm 1$在$\mathbb{N}$中的解满足$x \le y$，这些解就是数对$(F_n, F_{n + 1})$。然后证明：对$n \ge 3$，$F_n^2 \mid F_m$蕴含$F_n \mid m$。
:::

::: exercise exr:mrdp-davis1973 {level=3 source=davis1973}
戴维斯证明了素数是丢番图集，依据$p > 1$和$\gcd((p - 1)!, p) = 1$。结合@prop:mrdp-binomial进行推导。证明满足$p$且$p$和$p + 2$均为素数的集合是丢番图集。为什么这并不能决定孪生素数是否无穷多？
:::

::: exercise exr:mrdp-compute {level=2 compute=true}
使用 Go 包 `examples/F5/dioph`。

1. 对$2 \le a \le 20$运行`CheckPell(a, 50)`。它检查了@prop:mrdp-congruences的哪些部分？
2. 在`EvenNormal`上运行`Arithmetize`，输入为$0, 2, \dots, 10$，并对每个结果执行`Check`。$s$如何依赖于$x$？
3. 更改$R_1$中的一位数字，用于输入$4$，然后运行`Check`。哪个条件不成立？
:::

::: exercise exr:mrdp-lean {level=2 lean=true}
在 Lean 中配合 Mathlib，用`norm_num`证明`(26 : ℤ) ^ 2 - 3 * 15 ^ 2 = 1`。然后用`Pell.pell_eq`证明：对满足$a = 2$的每一对`Pell.xn`和`Pell.yn`，恒等式$x_n^2 - 3 y_n^2 = 1$成立。
:::

::: lean exr:mrdp-lean
:::
