---
title: 所有解
---

正数解按大小排列，因此存在最小的一个。

::: definition def:pell-fundamental (基本解（最小解）)
方程$x^2 - d y^2 = 1$的**基本解**是其$y_1$最小的正解$(x_1, y_1)$。我们也把数$\varepsilon = x_1 + y_1 \sqrt d$称为基本解。
:::

由@lem:pell-sizes可知，$\varepsilon$是大于1的$\mathbb{Z}[\sqrt d]$中范数为1的最小数。由@thm:pell-from-cf可知，若周期长度$k$为偶数，则$(x_1, y_1) = (p_{k-1}, q_{k-1})$；若$k$为奇数，则$(p_{2k-1}, q_{2k-1})$。下表列出了一些例子。

| $d$ | $\sqrt d$ | $k$ | $(x_1, y_1)$ |
| --- | ------ | --- | ------ |
| 2 | $[1; \overline{2}]$ | 1 | $(3, 2)$ |
| 3 | $[1; \overline{1, 2}]$ | 2 | $(2, 1)$ |
| 7 | $[2; \overline{1, 1, 1, 4}]$ | 4 | $(8, 3)$ |
| 13 | $[3; \overline{1, 1, 1, 1, 6}]$ | 5 | $(649, 180)$ |
| 29 | $[5; \overline{2, 1, 1, 2, 10}]$ | 5 | $(9801, 1820)$ |
| 61 | $[7; \overline{1, 4, 3, 1, 2, 2, 1, 3, 4, 1, 14}]$ | 11 | $(1766319049, 226153980)$ |

::: theorem thm:pell-all-solutions (所有解都是幂)
设$\varepsilon$为基本解。方程$x^2 - d y^2 = 1$的所有整数解恰好是数对$(x, y)$，其中
$$
x + y\sqrt d = \pm \varepsilon^n, \qquad n \in \mathbb{Z} .
$$
不同的数对$(\pm 1, n)$对应不同的解，正解是符号为$+$和$n \geq 1$的解。
:::

::: proof
由@prop:pell-composition，每个$\pm\varepsilon^n$的范数为$(\pm 1)^2 N(\varepsilon)^n = 1$，并且由于$\varepsilon^{-1} = \varepsilon'$，它属于$\mathbb{Z}[\sqrt d]$。反之，设$\alpha = x + y\sqrt d$的范数为 1。如有需要，用$-\alpha$替换$\alpha$，可设$\alpha > 0$。由于$\varepsilon > 1$，幂$\varepsilon^n$随$n \to \infty$增至无穷，随$n \to -\infty$减至 0。因此存在唯一的$n$满足$\varepsilon^n \leq \alpha < \varepsilon^{n+1}$。于是$\beta = \alpha \varepsilon^{-n}$的范数为 1 且$1 \leq \beta < \varepsilon$。若存在$\beta > 1$，它将是比$\varepsilon$更小的解，这是不可能的，所以$\beta = 1$且$\alpha = \varepsilon^n$。

所有这些数$\pm\varepsilon^n$都互不相同，因为正的那些随$n$严格增大。由@lem:pell-sizes可知，正解是那些大于1的，即$\varepsilon^n$且$n \geq 1$。
:::

因此，解的乘法群是$\{\pm 1\} \times \{\varepsilon^n\}$，它是有2个元素的群与无限循环群的直积。对于$d = 2$，每个解都是$\pm(3 + 2\sqrt 2)^n$的形式，而@fig:pell-composition展示了 1 的轨道。

## 递推关系

记$\varepsilon^n = x_n + y_n \sqrt d$（其中$n \geq 0$），则$(x_0, y_0) = (1, 0)$，且$(x_1, y_1)$是基本解。乘以$\varepsilon$得到从$n$到$n + 1$的递推。

::: proposition prop:pell-recurrence (解的递推关系式)
对于$n \geq 1$，
$$
x_{n+1} = x_1 x_n + d y_1 y_n, \qquad y_{n+1} = y_1 x_n + x_1 y_n ,
$$
且两个数列都满足 $u_{n+1} = 2x_1 u_n - u_{n-1}$。
:::

::: proof
把 $\varepsilon^{n+1} = \varepsilon \cdot \varepsilon^n$ 的右边展开，就得到第一组等式。对于第二组，由 $\varepsilon + \varepsilon' = 2x_1$ 和 $\varepsilon \varepsilon' = 1$ 可得 $\varepsilon^2 = 2x_1 \varepsilon - 1$。两边乘以 $\varepsilon^{n-1}$，就有 $\varepsilon^{n+1} = 2x_1 \varepsilon^n - \varepsilon^{n-1}$。分别比较含 $\sqrt d$ 和不含根号的部分，就得到 $x_n$ 和 $y_n$ 的递推关系。
:::

对于$d = 2$，递推式是$u_{n+1} = 6u_n - u_{n-1}$。它给出$x_n = 1, 3, 17, 99, 577, \dots$和$y_n = 0, 2, 12, 70, 408, \dots$。这些项以$\varepsilon^n$的速度增长，所以解很稀疏：$N$以下大约有$\log N/\log \varepsilon$个解。

::: example ex:pell-triangular (平方三角数)
何时三角数$n(n+1)/2$是平方数$m^2$？将$n(n+1) = 2m^2$乘以4再加1：$(2n+1)^2 - 8m^2 = 1$。这里$\sqrt 8 = [2; \overline{1, 4}]$，所以$k = 2$，基本解为$(p_1, q_1) = (3, 1)$。解$(3 + \sqrt 8)^j$为$(3, 1)$、$(17, 6)$、$(99, 35)$、$(577, 204)$，它们给出$n = 1, 8, 49, 288$，其中$m = 1, 6, 35, 204$。因此$1$、$36$、$1225$和$41616$既是平方数又是三角数。
:::

::: check chk:pell-all
1. 用递推式列出$x^2 - 3y^2 = 1$的前四个正解。
2. $(-3, 2)$是$d = 2$的解吗？把它写成$\pm\varepsilon^n$的形式。
3. 证明当$d = 2$时，$y_n$对所有$n$均为偶数。
:::
