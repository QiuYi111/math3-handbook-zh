---
title: 线性同余式
---

一个单位$a$可以被除，因此$ax \equiv b \pmod n$有唯一解$x \equiv a^{-1} b$。本节处理每一个$a$，包括单位和零因子。

::: definition def:zn-linear-congruence (线性同余式)
设 $n \geq 2$，设 $a$ 和 $b$ 为整数。一个**线性同余式**是关于未知数 $x$ 的同余式 $ax \equiv b \pmod n$。它的模 $n$ 的解是 $\mathbb{Z}/n\mathbb{Z}$ 的同余类 $x$，满足 $ax = b$。
:::

看$6x \equiv 4 \pmod{10}$。乘以6将$0, 1, \dots, 9$映射到$0, 6, 2, 8, 4, 0, 6, 2, 8, 4$。这些值是偶类，每类出现两次，而@fig:zn-linear显示了指向4的两条箭头。因此，该同余方程有两个解：4和9，而$6x \equiv 5 \pmod{10}$没有解。

::: figure fig:zn-linear {fig=t1-zn-linear width=0.5}
映射$x \mapsto 6x$作用在$\mathbb{Z}/10\mathbb{Z}$上。每条箭头从外环上的$x$指向内环上的$6x$。只有五个偶类被映到，每个都由两条箭头映到。从4和9出发的两条蓝色箭头都终止于4，这正是$6x \equiv 4 \pmod{10}$的解。
:::

::: theorem thm:zn-linear-congruence (解线性同余方程)
设$n \geq 2$，且设$d = \gcd(a, n)$。同余式$ax \equiv b \pmod n$有解当且仅当$d \mid b$。此时它在模$n$下恰好有$d$个解。若$x_0$是其中之一，则这些解为
$$ x_0, \quad x_0 + \frac{n}{d}, \quad x_0 + 2 \frac{n}{d}, \quad \dots, \quad x_0 + (d - 1) \frac{n}{d} . $$
:::

::: proof
若$ax - b = ny$对整数$x$和$y$成立，则$d$整除$ax - ny = b$。反之，设$d \mid b$。由贝祖等式（@thm:bezout）可知，存在$u$和$v$使得$au + nv = d$成立。将等式两边乘以$b/d$：则$x_0 = u b/d$满足$a x_0 \equiv b \pmod n$。

现在设$x$为任意整数。则$ax \equiv b$成立当且仅当$a(x - x_0) \equiv 0 \pmod n$，即当且仅当$n \mid a(x - x_0)$。除以$d$：这说明$\frac{n}{d} \mid \frac{a}{d}(x - x_0)$。由于$\gcd(a/d, n/d) = 1$，@lem:div-coprime-divides将此转化为$\frac{n}{d} \mid x - x_0$。因此解是这些数$x_0 + k n/d$。对于$k = 0, 1, \dots, d - 1$，它们在模$n$下不同，而每一个其他的$k$都给出这些类之一。
:::

这个证明就是一个算法。把$a$、$b$和$n$都除以$d$，解模$n/d$的新同余式（它的系数是单位），再在上面的解之上列出模$n$的$d$个类。F1曾对方程$ax + ny = b$（@prop:div-linear-solvable）证明过同一事实。该定理就是这个事实按模$n$来读。

::: example ex:zn-linear-91 (一个有七个解的同余式)
解 $91x \equiv 35 \pmod{133}$。欧几里得算法得到 $133 = 91 + 42$、$91 = 2 \cdot 42 + 7$ 和 $42 = 6 \cdot 7$，因此 $d = 7$。由于 $7 \mid 35$，共有七个解。除以 7 得：$13x \equiv 5 \pmod{19}$。13 模 19 的逆元是 3，因为 $39 = 2 \cdot 19 + 1$，所以 $x \equiv 15 \pmod{19}$。模 133 的解为 15、34、53、72、91、110 和 129。
:::

## 含一个模的系统

两个同模的二元线性同余方程组可像在学校里那样通过消元法求解，但只有乘以单位元才是安全的。例如，考虑
$$ x + 2y \equiv 5, \qquad 3x + 4y \equiv 1 \pmod{11} . $$
从第二式中减去三倍的第一式：$-2y \equiv -14$，因此得$2y \equiv 14$和$y \equiv 7$，因为2是单位元。然后得$x \equiv 5 - 14 = -9 \equiv 2$。验证：$3 \cdot 2 + 4 \cdot 7 = 34 = 3 \cdot 11 + 1$。A1在任意域上通过高斯消元法求解此类方程组。在$\mathbb{Z}/n\mathbb{Z}$上，若$n$为合数，则主元必须是单位元，这可能失效。

::: pitfall pit:zn-divide-modulus (也要除以模数)
从$12x \equiv 18 \pmod{30}$出发，有人希望两边同除以6，得到$2x \equiv 3 \pmod{30}$。这个同余式无解，因为$2x - 3$是奇数。正确的步骤是同时约去模数：$2x \equiv 3 \pmod 5$，因此得到$x \equiv 4 \pmod 5$。模30时，这给出六个解：4、9、14、19、24 和 29，正如@thm:zn-linear-congruence对$d = 6$所述。
:::

::: check chk:zn-linear
1. $15x \equiv 25 \pmod{35}$有多少个解？求出它们。
2. 对于哪些$b$，$8x \equiv b \pmod{12}$有解？
3. 解 $x + y \equiv 3$，$x - y \equiv 1 \pmod 7$。
:::
