---
title: 中国剩余定理作为一种映射
---

F1曾证明：当$\gcd(m, n) = 1$时，方程组$x \equiv a \pmod m$、$x \equiv b \pmod n$模$mn$恰有一个解（@thm:chinese-remainder）。这里我们把该定理看作两套类的集合之间的映射，并看到这个映射保持和、积与单位。这就把$n$上的每个问题都转化为$n$各素数幂上的问题。

## 映射

设 $m, n \geq 2$。将一个类 $x$ 模 $mn$ 映射到其模 $m$ 和模 $n$ 的类对：
$$ \rho(x) = (x \bmod m, \; x \bmod n) . $$
这个映射是良定义的：如果$x \equiv x' \pmod{mn}$，那么$x \equiv x'$模$m$且模$n$。我们逐项相加、逐项相乘，因此$\mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$也是一个环。

::: theorem thm:zn-crt-map (中国剩余定理映射)
设$m, n \geq 2$且$\gcd(m, n) = 1$。映射$\rho$从$\mathbb{Z}/mn\mathbb{Z}$到$\mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$是双射，且$\rho(x + y) = \rho(x) + \rho(y)$、$\rho(xy) = \rho(x) \rho(y)$、$\rho(1) = (1, 1)$成立。一个类$x$是模$mn$的单位，当且仅当$\rho(x)$的两个分量都是单位。
:::

::: proof
这个映射是满射，因为对每个数对$(a, b)$，都存在$x$是模@thm:chinese-remainder方程组的解，使得$\rho(x)$等于这个数对。两个集合都有$mn$个元素，所以满射就是双射。和与积的规则成立，因为先模$m$再模$n$取余（@prop:pc-congruence-arithmetic）保持和与积。

对于单位元素，令 $x y \equiv 1 \pmod{mn}$。则 $\rho(x) \rho(y) = \rho(1) = (1, 1)$，所以 $\rho(x)$ 的两个分量都是单位。反之，设 $\rho(x) = (a, b)$，其单位为 $a$ 和 $b$。取 $y$，其中 $\rho(y) = (a^{-1}, b^{-1})$，由于 $\rho$ 是满射，这样的元素存在。则 $\rho(xy) = (1, 1) = \rho(1)$，且 $xy = 1$，因为 $\rho$ 是单射。
:::

@fig:zn-crt-units画出了$15 = 3 \cdot 5$的映射图。模 15 的类排成一个 3 行 5 列的网格，行由模 3 的类决定，列由模 5 的类决定。单位元填满模 3 单位元所在的行和模 5 单位元所在的列，所以共有$2 \cdot 4 = 8$个单位元。

::: figure fig:zn-crt-units {fig=t1-zn-crt-units width=0.55}
按模3的余数（行）和模5的余数（列）分类的类。每个格子代表一个类，因此映射$\rho$是双射。八个单位（蓝色）是行号为1或2，且列号为1、2、3或4的格子。
:::

计算两边的单位个数，再次得到欧拉函数是乘性的（@prop:pc-phi-multiplicative）：当$\gcd(m, n) = 1$时，$\varphi(mn) = \varphi(m) \varphi(n)$成立。对于两个以上模数的情况，同样的证明给出从$\mathbb{Z}/n\mathbb{Z}$到$n$中各素数幂$p^k$对应的$\mathbb{Z}/p^k\mathbb{Z}$的乘积的双射（@cor:pc-crt-many）。

## 计数解

设$f$是一个整数系数多项式。则$f(x) \equiv 0 \pmod{mn}$当且仅当$f(x) \equiv 0$模$m$和模$n$，因为$\rho$保持和与积。所以双射$\rho$将$f$模$mn$的根与模$m$和模$n$的根对匹配。

::: proposition prop:zn-root-count (用中国剩余定理计数根)
设$f$是一个整数系数的多项式，设$N(n)$为$\mathbb{Z}/n\mathbb{Z}$中$x$的个数，其中$f(x) = 0$。若$\gcd(m, n) = 1$，则$N(mn) = N(m) N(n)$。因此对于$n = p_1^{k_1} \cdots p_r^{k_r}$，
$$ N(n) = N(p_1^{k_1}) \cdots N(p_r^{k_r}) . $$
:::

例如，$x^2 \equiv 1$模3和模5各有两个根$\pm 1$。所以它模15有四个根，即1、4、11和14。@fig:zn-root-counts显示了这一同余式在$n \leq 100$时的$N(n)$。下面两节将求出$N(p^k)$。

## 不互质的模数

如果$\gcd(m, n) > 1$，那么映射$\rho$不是一一对应的。从$\mathbb{Z}/12\mathbb{Z}$到$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$，它把 0 和 6 都映到$(0, 0)$。这样的方程组可能无解，正如@pit:pc-crt-coprime所提醒的，但这种失败很容易发现。

::: proposition prop:zn-crt-general (具有任意模的系统)
设 $m, n \geq 1$，$g = \gcd(m, n)$ 和 $L = \operatorname{lcm}(m, n)$。系统 $x \equiv a \pmod m$、$x \equiv b \pmod n$ 有解当且仅当 $a \equiv b \pmod g$。则其解构成模 $L$ 的一个类。
:::

::: proof
如果$x$是解，那么$g$整除$x - a$和$x - b$，所以$g \mid a - b$。反之，设$g \mid a - b$。我们需要$x = a + mt$满足$a + mt \equiv b \pmod n$，也就是$mt \equiv b - a \pmod n$。由@thm:zn-linear-congruence，这个同余式有解$t$，因为$g \mid b - a$。如果$x$和$x'$是两个解，那么$m$和$n$都整除$x - x'$。$m$和$n$的公倍数对每个素数都至少含有两者中较大的指数（@prop:pc-divisors），所以$L$整除$x - x'$。并且每个满足$L \mid x - x'$的$x'$仍然是解。
:::

::: example ex:zn-crt-nonprime (模 4 和 模 6)
对于$x \equiv 3 \pmod 4$和$x \equiv 5 \pmod 6$，$g = 2$整除$5 - 3$。写出$x = 3 + 4t$；然后$4t \equiv 2 \pmod 6$，所以$2t \equiv 1 \pmod 3$和$t \equiv 2$。因此$x = 11$，解是模$L = 12$的11的同余类。方程组$x \equiv 1 \pmod 4$、$x \equiv 2 \pmod 6$无解：$x$会既是奇数又是偶数。
:::

::: check chk:zn-crt
1. 求$\rho(7)$和$\rho^{-1}(2, 3)$在$\rho$从$\mathbb{Z}/15\mathbb{Z}$到$\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/5\mathbb{Z}$映射下的结果。
2. $x^2 \equiv 1 \pmod{105}$有多少个根？
3. 解$x \equiv 2 \pmod 9$$x \equiv 5 \pmod{12}$。
:::
