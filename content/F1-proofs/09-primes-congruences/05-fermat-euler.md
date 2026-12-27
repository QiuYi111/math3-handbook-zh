---
title: 逆元、费马小定理与欧拉定理
---

模 10 下，3 有一个伙伴：$3 \cdot 7 = 21 \equiv 1$。乘以 7 可以抵消乘以 3，因此 7 的作用就像$1/3$。2 没有伙伴，因为$2x$是偶数，$2x - 1$是奇数，所以 10 永远不整除$2x - 1$。本节将找出哪些数有伙伴，再用这些伙伴证明两个关于幂的古老定理。

## 模 n 的逆元

::: definition def:pc-inverse (模 n 的逆元)
设 $n \geq 2$。整数 $x$ 是 $a$ 模 $n$ 的逆元，如果 $ax \equiv 1 \pmod{n}$。我们称这样的 $x$ 为 $a$ 的**模逆元**。
:::

::: proposition prop:inverse-mod-n (模 n 的逆元)
设$n \geq 2$。整数$a$模$n$有逆元，当且仅当$\gcd(a, n) = 1$。这个逆元在模$n$下是唯一的：如果$ax \equiv 1$且$ay \equiv 1$，那么$x \equiv y \pmod{n}$。
:::

::: proof
设 $\gcd(a, n) = 1$。由贝祖等式（@thm:bezout）可知，存在整数 $x$ 和 $y$，使得 $ax + ny = 1$。则 $ax - 1 = -ny$，因此 $ax \equiv 1 \pmod{n}$。

反过来，设$ax \equiv 1 \pmod{n}$，因此对某个$k$有$ax - 1 = nk$。设$d = \gcd(a, n)$。那么$d$整除$a$和$n$，所以$d$整除$ax - nk = 1$。因此$d = 1$。

为证明唯一性，把$ay \equiv 1$乘以$x$。由@prop:pc-congruence-arithmetic得$x \equiv x(ay) = (ax)y \equiv y \pmod{n}$。
:::

::: lean prop:inverse-mod-n
:::

这个证明也是一套方法：把欧几里得算法倒过来算，就能得到逆元。例如，求 17 模 60 的逆元。欧几里得算法给出$60 = 3 \cdot 17 + 9$、$17 = 1 \cdot 9 + 8$和$9 = 1 \cdot 8 + 1$。倒推得$1 = 9 - 8 = 9 - (17 - 9) = 2 \cdot 9 - 17 = 2(60 - 3 \cdot 17) - 17 = 2 \cdot 60 - 7 \cdot 17$。所以$17 \cdot (-7) \equiv 1$，逆元是$-7 \equiv 53 \pmod{60}$。验证：$17 \cdot 53 = 901 = 15 \cdot 60 + 1$。

@fig:units-mod-10展示了模 10 下哪些类有逆元。它们是 1、3、7 和 9，即与 10 互素的类。其中 3 和 7 互为逆元，1 和 9 是各自的逆元，因为$9 \cdot 9 = 81 \equiv 1$。

::: figure fig:units-mod-10 {fig=f1-units-mod-10 width=0.4}
模 10 的十个类。只有着了色的 1、3、7 和 9 有逆元。弦连接互为逆元的 3 和 7，环表示 1 和 9 是各自的逆元。空心类与 10 有公因数 2 或 5。
:::

逆元可以用来消去。当因子与$n$互素时，它能修复@pit:pc-no-division。

::: corollary cor:pc-cancel (约去互素因子)
如果$\gcd(a, n) = 1$和$ab \equiv ac \pmod{n}$，那么$b \equiv c \pmod{n}$。
:::

::: proof
设$x$是$a$（@prop:inverse-mod-n）的逆。两边乘以$x$：$b \equiv (xa)b = x(ab) \equiv x(ac) = (xa)c \equiv c \pmod{n}$。
:::

## 费马小定理

再看模 7 下 3 的幂：$3^6 \equiv 1$。试试 2：$2^6 = 64 = 9 \cdot 7 + 1$，所以$2^6 \equiv 1$也成立。试试 5：$5^2 = 25 \equiv 4$，$5^3 \equiv 20 \equiv 6$，还有$5^6 \equiv 6^2 = 36 \equiv 1$。1640 年，费马发现这是一条规律。

::: theorem thm:fermat-little (费马小定理)
设$p$为质数，设$a$为整数且满足$p \nmid a$。则$a^{p-1} \equiv 1 \pmod{p}$。
:::

证明基于一个观察，@fig:multiplication-mod-7给出了$p = 7$时的情形。模 7 乘法表的每一行都包含$1, 2, \dots, 6$这些数，每个数恰好出现一次，但顺序不同。

::: figure fig:multiplication-mod-7 {fig=f1-multiplication-mod-7 width=0.42}
模 7 乘法表，列出 1 到 6 的类。阴影表示数值。每一行都是$1, \dots, 6$的一个排列。带框的那一行（3 所在的行）依次是 3、6、2、5、1、4。
:::

::: proof
由于$p$是质数且$p \nmid a$，$\gcd(a, p) = 1$。来看$p - 1$个数
$$ a \cdot 1, \; a \cdot 2, \; \dots, \; a \cdot (p - 1) . $$
它们都不是$\equiv 0$，因为$p \nmid a$和$p \nmid k$对$1 \leq k \leq p - 1$（@thm:euclid-lemma）。其中没有两个是全等的：如果$ak \equiv al$，则由@cor:pc-cancel得$k \equiv l$，因此$k = l$。所以它们的余数是$p - 1$个不同的数，来自$1, \dots, p - 1$，也就是说，它们以某种顺序排列。将这两个列表相乘：
$$ a^{p-1} \cdot (p - 1)! \equiv (p - 1)! \pmod{p} . $$
因子$(p - 1)!$是若干个不能被$p$整除的数的乘积，因此由欧几里得引理可知$p \nmid (p-1)!$。用@cor:pc-cancel约去该因子，得$a^{p-1} \equiv 1$。
:::

这就是**费马小定理**。两边同乘$a$，就得到对每个整数$a$都成立的形式，即使$p \mid a$时也成立：
$$ a^p \equiv a \pmod{p} . $$
还有第二种证明，用计数。做由$p$颗珠子组成的串，每颗珠子有$a$种颜色之一。这样的串共有$a^p$个。其中恰好$a$个只用一种颜色。把其余每条串的两端接起来做成环，再旋转这个环。当$p$是质数时，用两种或更多颜色的环在$p$个位置上看起来都不同，所以其余的串分成$p$个一组。因此$p \mid a^p - a$。@fig:necklaces展示了$a = 2$时$p = 3$或$p = 5$的分组。证明的完整写法见@exr:pc-necklace-proof。

::: figure fig:necklaces {fig=f1-necklaces width=0.95}
两种颜色的珠子串，$a = 2$。（a）三颗珠子的串共$2^3 = 8$个。其中一个全是空心，一个全着色。其余六个分成两组，每组三个，互为旋转。（b）五颗珠子时，$2^5 - 2 = 30$条串分成六组，每组五条。每个环代表一组。
:::

## 欧拉定理

费马定理要求模数是质数。欧拉找到了对任意$n$都成立的形式。在这个形式中，$p - 1$换成了有逆元的类的个数。

::: definition def:euler-phi (欧拉函数)
对$n \geq 1$，令$\varphi(n)$为满足$1 \leq k \leq n$且$\gcd(k, n) = 1$的整数$k$的个数。这就是**欧拉函数**。
:::

例如，$\varphi(10) = 4$（数的是 1、3、7 和 9），$\varphi(12) = 4$（数的是 1、5、7 和 11）。对质数$p$，$1, \dots, p - 1$中每个数都与$p$互素，所以$\varphi(p) = p - 1$。由@prop:inverse-mod-n，$\varphi(n)$是模$n$有逆元的类的个数。

::: proposition prop:euler-theorem (欧拉定理)
设$n \geq 2$和$\gcd(a, n) = 1$。则$a^{\varphi(n)} \equiv 1 \pmod{n}$。
:::

::: proof
重复费马定理的证明，使用更少的数字。设$r_1, \dots, r_m$，其中$m = \varphi(n)$，为从1到$n$中与$n$互素的数。这些数$ar_1, \dots, ar_m$也与$n$互素（@thm:euclid-lemma）。其中没有两个同余，由@cor:pc-cancel可知。因此它们的余数是$r_1, \dots, r_m$的某种顺序，且
$$ a^m \cdot r_1 \cdots r_m \equiv r_1 \cdots r_m \pmod{n} . $$
乘积$r_1 \cdots r_m$与$n$互素，所以可以约去它，剩下$a^m \equiv 1$。
:::

这就是**欧拉定理**。当$n = p$时，它就是费马定理。当$n = 10$时，它说明如果$a$是奇数且不是 5 的倍数，那么$a^4 \equiv 1 \pmod{10}$成立。这就是@ex:pc-last-digit中$7^{100}$的末位数字是 1 的原因。现在@pit:pc-no-division就说得通了：当$\gcd(a, n) = 1$时，$a$的指数可以按模$\varphi(n)$化简，而不能按模$n$化简。

## 计算大幂

欧拉定理在指数小于$\varphi(n)$，或当$\gcd(a, n) > 1$时无济于事。此时计算机采用反复平方法。为求得$3^{100} \bmod 7$，不断平方：$3^2 \equiv 2$，$3^4 \equiv 4$，$3^8 \equiv 2$，$3^{16} \equiv 4$，$3^{32} \equiv 2$，$3^{64} \equiv 4$。由于$100 = 64 + 32 + 4$，我们得到$3^{100} = 3^{64} \cdot 3^{32} \cdot 3^4 \equiv 4 \cdot 2 \cdot 4 = 32 \equiv 4 \pmod{7}$，如@ex:pc-powers-of-three所示。指数的二进制表示指示了需要相乘的那些平方项。

::: algorithm alg:modpow (平方与乘法)
1. 给定整数$a \geq 0$、$k \geq 0$和$n \geq 2$
2. 令$r = 1$和$s = a \bmod n$
3. 当$k > 0$时
4. | 如果$k$是奇数，把$r$换成$rs \bmod n$
5. | 把$s$换成$s^2 \bmod n$，把$k$换成$\lfloor k/2 \rfloor$
6. 返回$r$，它就是$a^k \bmod n$
:::

每一步中$r \cdot s^k \bmod n$都不变，最后$k = 0$，所以$r$就是答案。循环运行的次数等于$k$的二进制位数，所以一个 600 位的指数大约需要 2000 步，而不是$10^{600}$步。在 Go 语言中，乘积可能超过 64 位，所以程序每一步都用 128 位的乘积来计算。

```go file=examples/F1/modpow/modpow.go region=modpow
// Pow returns a^k mod n for n >= 1. It reads the bits of k from the right:
// each step squares the power a^(2^i), and multiplies it into the result
// when bit i of k is 1. So it makes about 2 log2(k) multiplications.
func Pow(a, k, n uint64) uint64 {
    result := 1 % n
    a %= n
    for k > 0 {
        if k&1 == 1 {
            result = mulMod(result, a, n)
        }
        a = mulMod(a, a, n)
        k >>= 1
    }
    return result
}
```

::: pitfall pit:pc-fermat-converse
费马定理的逆命题不成立。如果$a^{n-1} \equiv 1 \pmod{n}$，则$n$不一定是质数。满足$a = 2$的最小的例子是$n = 341 = 11 \cdot 31$，其中$2^{340} \equiv 1 \pmod{341}$。更糟的是，$561 = 3 \cdot 11 \cdot 17$对每个与 561 互素的$a$都满足$a^{560} \equiv 1 \pmod{561}$。这样的数称为卡迈克尔数。基于费马定理的检验可以证明一个数是合数，却不能证明一个数是质数。
:::

::: check chk:pc-fermat
1. 求 4 模 9 的逆元。
2. 模 12 的哪些类有逆元？每个类的逆元是什么？
3. 求 $5^{100} \bmod 13$。
4. 计算 $\varphi(15)$。
:::
