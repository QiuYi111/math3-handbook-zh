---
title: 多项式同余与拉格朗日定理
---

在实数范围内，次数为$d$的多项式最多有$d$个根。模一个素数时，这个上界仍然成立，这一简单事实具有重要后果。模一个合数时，该结论不成立。

::: definition def:zn-polynomial-congruence (多项式同余)
设 $n \geq 2$，设 $f(x) = c_d x^d + \dots + c_1 x + c_0$的系数为整数。一个**多项式同余**是同余式 $f(x) \equiv 0 \pmod n$。它的模 $n$的根是 $\mathbb{Z}/n\mathbb{Z}$的剩余类 $x$，满足 $f(x) = 0$。$f$模 $n$的次数是满足 $n \nmid c_k$的最大 $k$。
:::

模$n$的次数可能小于实际次数：$6x^2 + x + 1$模3和模2的次数均为1。若$f(a) \equiv 0$且$a \equiv a'$，则$f(a') \equiv 0$由@prop:pc-congruence-arithmetic得出，因此根是类，我们在$\mathbb{Z}/n\mathbb{Z}$中计数它们。

## 模一个素数最多有 d 个根。

::: theorem thm:zn-lagrange (关于多项式同余的拉格朗日定理)
设$p$为质数，设$f$具有整数系数且模$p$下次数为$d \geq 0$。则$f(x) \equiv 0 \pmod p$模$p$至多有$d$个根。
:::

::: proof
去掉系数是$p$倍数的项。这不会改变$f$对$p$的模值，因此我们可以取$p \nmid c_d$。我们对$d$进行归纳。对于$d = 0$，$f = c_0$在$p \nmid c_0$中无根。设$d \geq 1$，并设$a$为一个根；若不存在，则结论成立。用$x - a$进行长除法得到
$$ f(x) = (x - a) g(x) + f(a) , $$
其中$g$的系数均为整数，且最高次项系数为$c_d$，因此$g$对模$p$而言是$d - 1$次的。设$b$为任意一个根，则$(b - a) g(b) \equiv f(b) - f(a) \equiv 0 \pmod p$成立。模$p$下不存在零因子，所以$b \equiv a$或$g(b) \equiv 0$成立。由归纳法可知，$g$至多有$d - 1$个根，因此$f$至多有$d$个根。
:::

这是**多项式同余的拉格朗日定理**。证明中使用了一个关于$p$的事实：两个非零类的乘积不为0。这一点在合数$n$上不成立，因此定理也失效。模8时，同余式$x^2 \equiv 1$有四个根：1、3、5和7，因为$(x - 1)(x + 1)$是两个偶数的乘积，其中一个还是4的倍数。@fig:zn-squares-mod-8将此与$p = 7$进行比较。

::: figure fig:zn-squares-mod-8 {fig=t1-zn-squares-mod-8 width=0.9}
平方$x^2$，对所有类$x$。（a）模 7 时，只有 1 和 6 的平方为 1（蓝色），正如@thm:zn-lagrange对 2 次多项式所允许的。（b）模 8 时，四个类 1、3、5 和 7 的平方为 1。
:::

费马定理指出，每个$p - 1$类$1, \dots, p - 1$都是$x^{p-1} - 1$的根。拉格朗日定理则给出了这个多项式对$p$的因式分解。

::: proposition prop:zn-fermat-factor (因式分解 $x^{p-1} - 1$)
设$p$为质数。多项式
$$ h(x) = x^{p-1} - 1 - (x - 1)(x - 2) \cdots (x - (p - 1)) $$
是$p$的倍数。
:::

::: proof
$x^{p-1}$项相互抵消，因此$h$的次数至多为$p - 2$。每个$k$满足$1 \leq k \leq p - 1$都是$h$模$p$的根，因为$k^{p-1} \equiv 1$（@thm:fermat-little）且乘积含有因子$k - k = 0$。若$h$的某个系数不是$p$的倍数，则$h$模$p$的次数至多为$p - 2$，且有$p - 1$个根，与@thm:zn-lagrange矛盾。
:::

## 威尔逊定理

比较@prop:zn-fermat-factor与$-1 \equiv (-1)^{p-1} (p - 1)! \pmod p$中的常数项。当$p$为奇数，$(-1)^{p-1} = 1$也为奇数，且当$p = 2$时，两边均为奇数。这得到**威尔逊定理**及其逆定理。

::: theorem thm:zn-wilson (威尔逊定理)
一个整数$n \geq 2$是质数当且仅当$(n - 1)! \equiv -1 \pmod n$。
:::

::: proof
对于素数$n$，该定理由@prop:zn-fermat-factor得出，如上所述。这里给出第二个证明，它@fig:zn-wilson-pairs说明了$p = 13$。将每个模$p$的单位与其逆元配对。当$a^2 \equiv 1$时，单位等于其自身的逆元，即当$p \mid (a - 1)(a + 1)$时，因此仅对$a \equiv 1$和$a \equiv -1$成立。其余单位成对出现，乘积为1。所以所有单位的乘积$1, \dots, p - 1$为$1 \cdot (-1) = -1$。

反过来说，设$n$为合数，$n = ab$整除$1 < a < n$。则$a \leq n - 1$，所以$a$整除$(n - 1)!$。若$(n - 1)! \equiv -1 \pmod n$，则$a$也整除$(n - 1)! + 1$，于是$a \mid 1$。这为假，故$(n - 1)! \not\equiv -1$。
:::

::: figure fig:zn-wilson-pairs {fig=t1-zn-wilson-pairs width=0.45}
模13的单位排成一个钟面，每对互为逆元的数用一条弦相连：$2 \cdot 7$、$3 \cdot 9$、$4 \cdot 10$、$5 \cdot 8$和$6 \cdot 11$都模13等于$1$。只有1和12（橙色圆环）与自己互为逆元。所以$12! \equiv 1 \cdot 12 \equiv -1 \pmod{13}$。
:::

威尔逊定理是一种判断质数的方法，但效率很低。计算 $(n - 1)!$ 模 $n$ 需要 $n - 2$ 次乘法，远超过试除法所需的次数。第11章给出了需要对一百位整数进行每次试验约一千次乘法的测试方法。

::: example ex:zn-wilson-composite ($n = 9$的逆命题)
$8! = 40320 = 4480 \cdot 9$，所以$8! \equiv 0 \pmod 9$，不是$-1$。事实上$(n - 1)! \equiv 0 \pmod n$对每一个合数$n$（除了4），且$3! = 6 \equiv 2 \pmod 4$。
:::

::: check chk:zn-lagrange
1. $x^2 + x \equiv 0$模7有多少个根，模6有多少个根？
2. 求 $16! \bmod 17$ 和 $15! \bmod 17$。
3. 为何$x^3 \equiv x \pmod 6$对六个年级都成立，尽管次数为3？
:::
