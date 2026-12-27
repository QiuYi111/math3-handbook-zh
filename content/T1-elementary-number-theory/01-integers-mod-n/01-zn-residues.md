---
title: 同余类与 $\mathbb{Z}/n\mathbb{Z}$
---

固定一个模数 $n \geq 2$。F1将整数分为 $n$ 个剩余类 $[0], [1], \dots, [n-1]$（@def:residue-class），并证明了同余数的和与积也是同余的（@prop:pc-congruence-arithmetic）。本节为这些类赋予名称，并考察其乘法表。

## 剩余系

要进行类的运算，我们从每个类中选取一个整数。余数$0, 1, \dots, n - 1$是通常的选择，但其他选择往往更好。

::: definition def:zn-complete-system (完全剩余系)
设 $n \geq 2$。如果一组 $n$ 个整数恰好包含每个模 $n$ 的剩余类中的一个整数，那么它就是模 $n$ 的**完全剩余系**。
:::

因为共有 $n$ 个剩余类，所以一组 $n$ 个整数是完全剩余系，当且仅当其中没有两个元素模 $n$ 同余。余数 $\{0, 1, \dots, n-1\}$ 构成一个完全剩余系。当 $n$ 为奇数时，从 $-(n-1)/2$ 到 $(n-1)/2$ 的数构成另一个完全剩余系，称为最小绝对剩余。模 7 时，它们是 $-3, -2, \dots, 3$，能让手算更简短：$6 \cdot 5 \equiv (-1)(-2) = 2 \pmod 7$。

::: proposition prop:zn-shift-scale (移动完全剩余系)
设$\{r_1, \dots, r_n\}$是模$n$的完全剩余系，设$\gcd(a, n) = 1$，且设$b$为任意整数。则$\{a r_1 + b, \dots, a r_n + b\}$是模$n$的完全剩余系。
:::

::: proof
有$n$个数，因此只需证明其中没有两个同余。若$a r_i + b \equiv a r_j + b$，则$a r_i \equiv a r_j$，且由约去$a$（@cor:pc-cancel）得$r_i \equiv r_j$。则$i = j$，因为$r_i$属于不同的类。
:::

条件$\gcd(a, n) = 1$是必需的。模6时，数字$2 \cdot 0, 2 \cdot 1, \dots, 2 \cdot 5$给出余数$0, 2, 4, 0, 2, 4$，且有三个类被遗漏。

## 类的环

::: definition def:zn-ring (模 n 的整数)
设 $n \geq 2$。模 $n$的剩余类集合，配备加法 $[a] + [b] = [a + b]$与乘法 $[a][b] = [ab]$，构成 $\mathbb{Z}/n\mathbb{Z}$，即模 $n$的整数。
:::

和与积不依赖于我们从类中选取的整数$a$和$b$，这由@prop:pc-congruence-arithmetic可知。因此整数运算的规则得以延续：和与积都满足交换律和结合律，乘法对加法满足分配律，$[0]$和$[1]$分别是加法和乘法的单位元，而$[-a]$是$[a]$的相反数。在代数的语言中，$\mathbb{Z}/n\mathbb{Z}$是一个交换环。

F1用$\mathbb{Z}_n$表示这个集合，其他书也这样写。我们写作$\mathbb{Z}/n\mathbb{Z}$，因为在数论中$\mathbb{Z}_p$常用来表示$p$进整数，它出现在@sec:zn-hensel中。当$n = p$是素数时，A2用$\mathbb{F}_p$表示同一集合，以强调它是一个域。不会引起混淆时，我们省略括号，写作$3 \cdot 4 = 0$，见$\mathbb{Z}/12\mathbb{Z}$。

## 零因子

在整数中，乘积为零当且仅当其中一个因数为零。在$\mathbb{Z}/12\mathbb{Z}$中这一点不成立：$3 \cdot 4 = 0$、$2 \cdot 6 = 0$和$8 \cdot 9 = 0$。@fig:zn-opening中的橙色单元格显示了所有这样的乘积。

::: definition def:zn-zero-divisor (零因子)
设 $n \geq 2$。如果对于某个类 $b \neq 0$，有 $ab = 0$，那么 $a \neq 0$ 是 $\mathbb{Z}/n\mathbb{Z}$ 的一个**零因子**。
:::

::: proposition prop:zn-zero-divisor-gcd (零因子与最大公因数)
设 $n \geq 2$ 和 $a \not\equiv 0 \pmod n$。则 $a$ 模 $n$ 是零因子当且仅当 $\gcd(a, n) > 1$。
:::

::: proof
设$d = \gcd(a, n) > 1$和$b = n/d$。则$0 < b < n$，所以$b \not\equiv 0$，且$ab = (a/d) n \equiv 0$。反过来，设$\gcd(a, n) = 1$和$ab \equiv 0$。则$n \mid ab$，由@lem:div-coprime-divides所以$n \mid b$，且$b \equiv 0$。
:::

对于素数$p$，不存在零因子，且每个非零类都有逆元（@prop:inverse-mod-n）。对于合数$n = rs$，当$1 < r, s < n$时，乘积$rs$为0，而$r$和$s$均不为0。每个非零类要么是零因子，要么有逆元，绝不会同时具备两者，这一点将在下一节中说明。

::: example ex:zn-tables-12 ($\mathbb{Z}/12\mathbb{Z}$的表格)
在@fig:zn-opening中，5 所在的行读作$0, 5, 10, 3, 8, 1, 6, 11, 4, 9, 2, 7$。它恰好包含每个类一次，所以对每一个$c$，$5x = c$都恰有一个解，而且$5 \cdot 5 = 1$。8 所在的行读作$0, 8, 4, 0, 8, 4, \dots$，只包含$4 = \gcd(8, 12)$的倍数。所以当$4 \mid c$时，$8x = c$有四个解，否则无解。@sec:zn-linear证明了每一行都遵循这一规律。
:::

::: pitfall pit:zn-cancel (消去零因子)
由$3 \cdot 4 \equiv 3 \cdot 8 \pmod{12}$不能推出$4 \equiv 8$。从$ab \equiv ac$中约去$a$需要$\gcd(a, n) = 1$（@cor:pc-cancel）。一般说来，由$ab \equiv ac \pmod n$只能推出$b \equiv c \pmod{n/\gcd(a, n)}$，@exr:zn-solve-linear要求你证明这一点。
:::

::: check chk:zn-residues
1. $\{1, 3, 5, 7, 9, 11, 13\}$是模7的完全剩余系吗？
2. 求$\mathbb{Z}/15\mathbb{Z}$的所有零因子，并求模 6 时所有满足$6b = 0$的$b \neq 0$。
3. 模 12 时，$\{5 r + 2 : r = 0, 1, \dots, 11\}$ 是否是完全剩余系？那 $\{4 r + 2\}$ 呢？
:::
