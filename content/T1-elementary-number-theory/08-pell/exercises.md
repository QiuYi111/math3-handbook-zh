---
title: 练习
---

::: exercise exr:pell-small {level=1}
通过尝试$y = 1, 2, 3, \dots$，求$d = 2, 3, 5, 6, 7$中每个取值时$x^2 - d y^2 = 1$的基本解。然后用$\sqrt d$的周期和@thm:pell-from-cf检验每个答案。
:::

::: exercise exr:pell-next {level=1}
利用$d = 2$和$d = 5$的基本解，求出各方程的接下来的三个正解。
:::

::: exercise exr:pell-identity {level=1}
通过展开乘积验证@prop:pell-composition。然后将$(9, 4)$与自身复合，得到$d = 5$；再将$x^2 - 5y^2 = -1$的解$(2, 1)$与自身复合。
:::

::: exercise exr:pell-13-29 {level=2}
利用展开式$\sqrt{13} = [3; \overline{1, 1, 1, 1, 6}]$和$\sqrt{29} = [5; \overline{2, 1, 1, 2, 10}]$，求$x^2 - d y^2 = -1$和$x^2 - d y^2 = 1$在$d$取这两个值时的最小正解。检验第二个解是否是第一个解的平方。
:::

::: exercise exr:pell-near-isosceles {level=2}
求所有边长为整数、两条直角边$a$和$a + 1$是相邻整数的直角三角形。证明斜边$c$满足$(2a + 1)^2 - 2c^2 = -1$，并列出前四个这样的三角形。
:::

::: exercise exr:pell-recurrence-3 {level=2}
证明$x^2 - 3y^2 = 1$的正解满足$x_{n+1} = 4x_n - x_{n-1}$和$y_{n+1} = 4y_n - y_{n-1}$。然后证明$y_n$为偶数当且仅当$n$为偶数。
:::

::: exercise exr:pell-no-negative {level=2}
证明$x^2 - d y^2 = -1$对$d = 3, 6, 7, 11, 12, 21, 34$无解。其中哪些只需考虑同余就能排除，哪些需要用到周期？
:::

::: exercise exr:pell-brahmagupta-two {level=2}
婆罗摩笈多法则。假设$a^2 - d b^2 = -2$。证明$x = a^2 + 1$和$y = ab$满足$x^2 - d y^2 = 1$。叙述并证明关于$a^2 - d b^2 = 2$的法则。用$9^2 - 83 \cdot 1^2 = -2$来运用这一法则，并用$d = 67$的查克拉瓦拉步中的三元组$(221, 27, -2)$来运用这一法则。
:::

::: exercise exr:pell-classes-3 {level=2}
证明$x^2 - 3y^2 = -2$的每一个解都是$\pm(1 + \sqrt 3)(2 + \sqrt 3)^n$，其中$n$为整数。$x^2 - 3y^2 = 6$有多少类？
:::

::: exercise exr:pell-prime-negative {level=3}
设$p \equiv 1 \pmod 4$是质数，$(x_1, y_1)$是$x^2 - p y^2 = 1$的基本解。证明$x_1$是奇数。分解$(x_1 - 1)(x_1 + 1) = p y_1^2$，并证明对其中一种符号的选择有$x_1 \pm 1 = 2s^2$，$x_1 \mp 1 = 2p t^2$，其中$s$和$t$是正整数。由$(x_1, y_1)$的最小性排除其中一种选择，再由另一种选择推出$s^2 - p t^2 = -1$。
:::

::: exercise exr:pell-chakravala-start {level=3}
证明第一个三元组满足 $|k| < \sqrt d$。然后证明步骤 @prop:pell-chakravala 也得到 $\gcd(b', k') = 1$，因此可以进行下一步。
:::

::: exercise exr:pell-square-triangular {level=3}
设$u_n$为第$n$个平方三角数，其中$u_0 = 0$，$u_1 = 1$，$u_2 = 36$。证明$u_{n+1} = 34u_n - u_{n-1} + 2$。利用@ex:pell-triangular和@prop:pell-recurrence。
:::

::: exercise exr:pell-group {level=3}
设$\eta$是$x^2 - d y^2 = -1$的解，且$\eta > 1$最小。证明$x^2 - d y^2 = \pm 1$的解恰好是$\pm\eta^n$，其中$n \in \mathbb{Z}$，并且$x^2 - d y^2 = -1$成立当且仅当$n$为奇数。
:::

::: exercise exr:pell-cattle {level=4 source=lenstra2002}
按照伦斯特拉对牛问题的叙述来解题。解出七个线性条件，并证明$4657$必须整除$m$。推导出@sec:pell-cattle中的方程$h^2 - D t^2 = 1$。说明牛问题的最小解来自这个方程的基本解。然后说明：对$u^n$，若$u$是$D_0 = 4729494$的基本解，则$n$必须是2329的倍数。
:::

::: exercise exr:pell-williams {level=4 source=williams1965}
阅读威廉斯、格尔曼和扎恩克在1965年如何解决牛问题，并将他们的方法与@sec:pell-cattle中所述的阿姆托尔的方法作比较。为什么把$\sqrt D$的连分数算完整个203254项的周期是个糟糕的计划？估算一个有206545位十进制数字的整数需要多少个36位字。
:::

::: exercise exr:pell-table {level=2 compute=true}
用 Go 函数`Fundamental`计算每个非平方数$d \leq 1000$的基本解。哪个$d$给出最大的$x_1$？它有多少位数字？有多少个$d \leq 1000$使$\sqrt d$的周期为奇数？与`Chakravala`用时相比如何？
:::
