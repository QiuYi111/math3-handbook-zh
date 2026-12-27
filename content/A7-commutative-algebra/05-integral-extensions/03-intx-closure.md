---
title: 整闭包
---

由@prop:intx-tower可知，$B$中的整元素构成一个环。这个环是本章的主要研究对象。

::: definition def:intx-closure (整闭包)
设 $A \subseteq B$。$A$ 在 $B$ 中的**整闭包**是一个子环，由 $B$ 中所有在 $A$ 上整的元素组成。如果环 $A$ 在 $B$ 中的整闭包就是 $A$ 本身，就说这个环在 $B$ 中是整闭的。对于分式域为 $K$ 的整环 $A$，通常说的 $A$ 的整闭包，就是它在 $K$ 中的整闭包 $\overline{A}$。
:::

::: lean def:intx-closure
:::

::: definition def:intx-normal (整闭整环)
一个域$A$是**整闭域**，当它在它的分式域中是整闭的，即$\overline{A} = A$。另一个名称是正常域。
:::

::: lean def:intx-normal
:::

$A$在$B$中的整闭包$C$在$B$中是整闭的。事实上，$B$中在$C$上整的元素，由@prop:intx-tower的第4部分可知在$A$上也是整的，因此它属于$C$。对于数域$K$，$\mathbb{Z}$在$K$中的整闭包就是Dedekind所选的$K$的整数环（@sec:intx-opening），记作$\mathcal{O}_K$。

## 唯一分解整环

::: proposition prop:intx-ufd-normal (唯一分解整环是整闭的)
每个唯一分解整环都是整闭整环。
:::

::: proof
设$A$为唯一分解整环，其分式域为$K$。设$x \in K$在$A$上是整的，满足方程@eq:intx-integral-equation。把$x = a/b$写成$a, b \in A$的形式，其中$b \neq 0$，且没有素元同时整除二者。将方程乘以$b^n$得
$$ a^n = -b\,(a_1 a^{n-1} + a_2 a^{n-2} b + \dots + a_n b^{n-1}) . $$
若$b$不是单位，则素元$p$整除$b$，故整除$a^n$，故整除$a$。这与$a$和$b$的选择矛盾。所以$b$是单位且$x \in A$。
:::

::: lean prop:intx-ufd-normal
:::

所以$\mathbb{Z}$、$k[x_1, \dots, x_n]$和$\mathbb{Z}[i]$都是整闭的。特别地，在$\mathbb{Z}$上整的有理数一定是整数，而$\tfrac12$不是整的。环$k[x^2, x^3]$不是整闭的，因为$x = x^3/x^2$位于它的分式域中，并且是$T^2 - x^2$的根（@exr:intx-cusp）。

在整闭整环上，整元素的最小多项式的系数都在该整环中。这是所有显式计算的工具。

::: lemma lem:intx-minpoly (整元素的最小多项式)
设$A$为整闭整环，其分式域为$K$；设$L$是包含$K$的域，$b \in L$在$A$上是整的。则$b$在$K$上是代数的，其关于$K$的最小多项式$m_b$属于$A[x]$。
:::

::: proof
设$f \in A[x]$是首一的，且$f(b) = 0$。因此$b$在$K$上是代数的；由A5，@def:fext-minimal-polynomial，在$K[x]$中$m_b$整除$f$。在$m_b$关于$L$的分裂域$M$中，记$m_b = (x - b_1) \cdots (x - b_r)$。每个$b_j$都是$f$的根，因此在$A$上是整的。$m_b$的系数（差一个符号）是$b_1, \dots, b_r$的初等对称多项式。由@prop:intx-tower的第3部分，它们在$A$上是整的。它们属于$K$，因此属于$A$。
:::

::: lean lem:intx-minpoly
:::

## 二次域

设$d \neq 0, 1$为一个无平方因子整数。$\mathbb{Q}(\sqrt d)$中的每一个元素均可表示为具有有理$r$和$s$的$x = r + s\sqrt d$。其共轭为$\bar x = r - s\sqrt d$，其迹与范数为
$$ t = x + \bar x = 2r , \qquad n = x\bar x = r^2 - ds^2 . $$ {#eq:intx-trace-norm}
所以$x$是$X^2 - tX + n$的根。当$s \neq 0$时，这就是它在$\mathbb{Q}$上的最小多项式。在@prop:intx-quadratic的证明结束之前，$n$都指这个范数，而不是次数。

::: proposition prop:intx-quadratic (二次域的整数环)
设$d \neq 0, 1$是无平方因子数。$\mathbb{Z}$在$\mathbb{Q}(\sqrt d)$中的整闭包是
$$ \mathcal{O} = \begin{cases} \mathbb{Z}[\sqrt d] & \text{if } d \equiv 2, 3 \pmod 4, \\ \mathbb{Z}\bigl[\tfrac{1 + \sqrt d}{2}\bigr] & \text{if } d \equiv 1 \pmod 4. \end{cases} $$ {#eq:intx-quadratic}
:::

::: proof
情形$d \equiv 0 \pmod 4$不会出现，因为$d$无平方因子。当$d \equiv 1 \pmod 4$时，数$(1 + \sqrt d)/2$满足$t = 1$和$n = (1 - d)/4$，因此它是首一整系数多项式$X^2 - X + (1 - d)/4$的根。数$\sqrt d$是$X^2 - d$的根。所以由@prop:intx-tower的第3部分，@eq:intx-quadratic右边的环是整的。

反之，设$x = r + s\sqrt d$在$\mathbb{Z}$上是整的。若$s = 0$，则$x$是在$\mathbb{Z}$上整的有理数，因此由@prop:intx-ufd-normal得$x \in \mathbb{Z}$。若$s \neq 0$，则由@lem:intx-minpoly得$t, n \in \mathbb{Z}$。令$w = 2s$，于是$4n = t^2 - dw^2$且$dw^2 \in \mathbb{Z}$。把$w = u/v$写成最简分数，分母$v > 0$。则$v^2$整除$du^2$，所以$v^2$整除$d$；又因为$d$无平方因子，$v = 1$。所以$t, w \in \mathbb{Z}$，其中
$$ t^2 \equiv d w^2 \pmod 4 . $$
平方数模$4$是$0$或$1$。若$d \equiv 2, 3 \pmod 4$且$w$为奇数，则$t^2 \equiv d$不可能。所以$w$是偶数，于是$t$是偶数，且$x = t/2 + (w/2)\sqrt d \in \mathbb{Z}[\sqrt d]$。若$d \equiv 1 \pmod 4$，则$t^2 \equiv w^2$，所以$t \equiv w \pmod 2$，并且
$$ x = \frac{t + w\sqrt d}{2} = \frac{t - w}{2} + w \cdot \frac{1 + \sqrt d}{2} \in \mathbb{Z}\Bigl[\frac{1 + \sqrt d}{2}\Bigr] . $$
:::

::: lean prop:intx-quadratic
:::

对于$d = -1$和$d = -5$，整数环分别是$\mathbb{Z}[i]$和$\mathbb{Z}[\sqrt{-5}]$。对于$d = -3$，它是$\mathbb{Z}[\omega]$，如@sec:intx-opening所示；对于$d = 5$，它是$\mathbb{Z}[(1 + \sqrt 5)/2]$，所以$\mathbb{Z}[\sqrt 5]$不是整闭的（@fig:intx-quadratic）。

::: figure fig:intx-quadratic {fig=a7-intx-quadratic width=0.95}
$\mathbb{Q}(\sqrt{-1})$、$\mathbb{Q}(\sqrt{-3})$、$\mathbb{Q}(\sqrt{-5})$和$\mathbb{Q}(\sqrt 2)$的整数环。前三个画在复平面上。对于$\mathbb{Q}(\sqrt 2)$，点$a + b\sqrt 2$画在$(a, b)$处。对于$d = -3$，空心点是$\mathbb{Z}[\sqrt{-3}]$之外的整数。
:::

这个证明变成了一个判别法：$x$是整的，当且仅当它的迹和范数都是整数。对于$s = 0$这个判别法也成立，因为此时$t = 2x$且$n = x^2$，而满足$x^2 \in \mathbb{Z}$的有理数$x$是整数。

::: algorithm alg:intx-quadratic ($(a + b\sqrt d)/c$在$\mathbb{Z}$上是整的吗？)
输入：整数$a, b, c, d$，满足$c > 0$，且$d$不是完全平方数。输出：$x = (a + b\sqrt d)/c$的迹$t$和范数$n$，以及$x$是否在$\mathbb{Z}$上是整的。

```go file=examples/A7/integral/integral.go region=quadratic
t = Trace(x) // the sum of x and its conjugate
n = Norm(x)  // the product of x and its conjugate
// x is a root of the monic X^2 - tX + n, and x is integral exactly when t and n are integers
return t, n, t.IsInt() && n.IsInt()
```
:::

`examples/A7/integral`中的测试求出$\omega$的$t = n = 1$、$\sqrt{-3}/2$的范数$\tfrac34$以及$(1 + \sqrt{-5})/2$的范数$\tfrac32$。它们还对满足$c \le 6$和$\lvert a \rvert, \lvert b \rvert \le 12$的每个$(a + b\sqrt d)/c$，在$d$的十五个取值上运行这些测试，并把结果与@eq:intx-quadratic比较。

## 整闭包与局部化可交换

::: proposition prop:intx-normal-local (积分闭包与局部化)
1. 设$A \subseteq B$，设$C$是$A$在$B$中的整闭包，设$S \subseteq A$是乘法集。则$S^{-1}C$是$S^{-1}A$在$S^{-1}B$中的整闭包。
2. 对于整环$A$，以下等价：$A$是整闭的；对每个素理想$\mathfrak{p}$，$A_{\mathfrak{p}}$是整闭的；对每个极大理想$\mathfrak{m}$，$A_{\mathfrak{m}}$是整闭的。
:::

::: proof
1. 局部化保持单射为单射（A6，@prop:injf-localization-exact），所以$S^{-1}A \subseteq S^{-1}C \subseteq S^{-1}B$。设$c \in C$满足@eq:intx-integral-equation和$s \in S$。除以$s^n$得
$$ \Bigl(\frac cs\Bigr)^n + \frac{a_1}{s}\Bigl(\frac cs\Bigr)^{n-1} + \dots + \frac{a_n}{s^n} = 0 , $$
所以$c/s$在$S^{-1}A$上是整的。反之，设$b/s \in S^{-1}B$在$S^{-1}A$上是整的，其方程的系数分母为$s_1, \dots, s_n$。乘以$(st)^n$，其中$t = s_1 \cdots s_n$。由此得到$S^{-1}B$中的$(tb)^n + \alpha_1 (tb)^{n-1} + \dots + \alpha_n = 0$，满足$\alpha_i \in A$。所以由@eq:lclz-equivalence，存在$u \in S$在$B$中消去左边。乘以$u^{n-1}$可得$utb$是$X^n + u\alpha_1 X^{n-1} + \dots + u^n \alpha_n$的根。所以$utb \in C$，且$b/s = utb/(uts) \in S^{-1}C$。
2. 设$K$为$A$的分式域，$C$为$A$在$K$中的整闭包。对于素理想$\mathfrak{p}$和$S = A \setminus \mathfrak{p}$，有$S^{-1}K = K$，因此由第1部分可知，$A_{\mathfrak{p}}$的整闭包是$C_{\mathfrak{p}}$。若$C = A$，则对每个$\mathfrak{p}$都有$C_{\mathfrak{p}} = A_{\mathfrak{p}}$。第二个条件蕴含第三个条件。若对每个极大理想$\mathfrak{m}$都有$C_{\mathfrak{m}} = A_{\mathfrak{m}}$，则$A$-模$C/A$具有$(C/A)_{\mathfrak{m}} = C_{\mathfrak{m}}/A_{\mathfrak{m}} = 0$，所以$C/A = 0$由@prop:lclz-exact-local得出。
:::

::: lean prop:intx-normal-local
:::

所以，在整环中，整闭性是一种局部性质（@def:lclz-local-property），正如第2章所预告的那样。该环必须从一开始就是整环：$k \times k$的局部环是域，但$k \times k$不是整环。第10章利用这一点，把关于整数环的问题化归为局部环的问题。

::: check chk:intx-closure
1. $(3 + \sqrt{-7})/2$关于$\mathbb{Z}$是整的（integral）吗？$(1 + \sqrt{-7})/4$呢？
2. $\mathbb{Z}[\sqrt 3]$、$\mathbb{Z}[\sqrt{13}]$和$\mathbb{Z}[\sqrt{-6}]$中哪些是整闭的？
3. 证明$\mathbb{Z}_{(2)}[\sqrt{-3}]$不是整闭的，而$\mathbb{Z}_{(3)}[\sqrt{-3}]$是。使用@prop:intx-normal-local的第一部分。
:::
