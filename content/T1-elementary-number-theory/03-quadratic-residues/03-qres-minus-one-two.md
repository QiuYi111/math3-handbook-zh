---
title: -1 和 2 在什么情况下是平方数？
---

由@prop:qres-multiplicative，任何$a$的符号都是$-1$的符号与各素数符号的乘积。本节一次求出所有$p$的前两个，即$\left(\frac{-1}{p}\right)$和$\left(\frac{2}{p}\right)$。

## 剩余 -1

欧拉准则给出 $\left(\frac{-1}{p}\right) \equiv (-1)^{(p-1)/2}$，且两边均为 $\pm 1$，因此它们相等。指数 $(p - 1)/2$为偶数当且仅当 $p \equiv 1 \pmod 4$。所以 $-1$是模 5、13、17、29 的平方，不是模 3、7、11、19 的平方。

威尔逊定理甚至给出了$-1$的平方根。将每个$k$与$p - k \equiv -k$在$(p - 1)! \equiv -1$（@thm:zn-wilson）中配对：
$$
-1 \equiv (p - 1)! = \prod_{k=1}^{(p-1)/2} k (p - k) \equiv (-1)^{(p-1)/2} \Bigl( \bigl(\tfrac{p-1}{2}\bigr)! \Bigr)^2 \pmod p.
$$
对于$p \equiv 1 \pmod 4$，符号为$+1$，因此$x = \bigl(\frac{p-1}{2}\bigr)!$满足$x^2 \equiv -1$。对于$p = 13$、$6! = 720 \equiv 5$和$5^2 = 25 \equiv -1$。当$p$较大时，该根需要$p/2$次乘法，而@sec:qres-roots能更快地找到它。

剩余$-1$给出了关于素数的第一个新结果。

::: proposition prop:qres-primes-4k1 (形如 4k + 1 的素数)
有无穷多个质数 $p \equiv 1 \pmod 4$。
:::

::: proof
设$p_1, \dots, p_r$是任意有限多个形如$\equiv 1 \pmod 4$的素数，并设$N = (2 p_1 \cdots p_r)^2 + 1$。则$N > 1$是奇数，所以它有一个奇素因子$q$。由于$(2 p_1 \cdots p_r)^2 \equiv -1 \pmod q$，$-1$是模$q$的剩余，所以$q \equiv 1 \pmod 4$。如果$q$是$p_i$中的一个，它就会整除$N - (2 p_1 \cdots p_r)^2 = 1$。所以$q$是一个新的素数$\equiv 1 \pmod 4$，任何有限列表都无法包含全部这些素数。
:::

对于$\equiv 3 \pmod 4$的素数，有一个更简单的论证，用数$4 p_1 \cdots p_r - 1$：它$\equiv 3 \pmod 4$，所以它的一个素因子$\equiv 3 \pmod 4$。对于$1 \pmod 4$不成立，因为若干个$\equiv 3 \pmod 4$的素数的乘积可以是$\equiv 1$，这里需要剩余$-1$。

## 高斯引理

对于剩余 2，欧拉准则要求计算$2^{(p-1)/2} \bmod p$，但看不出公式。高斯找到了另一种用计数计算符号的方法，称为**高斯引理**。

::: theorem thm:qres-gauss-lemma (高斯引理)
设$p$为奇素数，$p \nmid a$，且$h = (p - 1)/2$。将倍数$a, 2a, \dots, ha$对$p$取模得到$0, \dots, p - 1$，并设$\mu$为其中大于$p/2$的个数。则
$$
\left(\frac{a}{p}\right) = (-1)^{\mu}.
$$
:::

::: proof
设$r_k$为$ka$除以$k = 1, \dots, h$的余数。若$r_k < p/2$成立，则取$s_k = r_k$，否则取$s_k = p - r_k$。则$1 \leq s_k \leq h$与$ka \equiv \pm s_k$，符号恰好为$-$共$\mu$次。$s_k$互不相同：若$s_j = s_k$，则$ja \equiv \pm ka$，因此$j \equiv \pm k$，且$j = k$，因为$2 \leq j + k \leq p - 1$。所以$s_1, \dots, s_h$是$1, \dots, h$的某种顺序。将$h$个同余式$ka \equiv \pm s_k$相乘：
$$
a^h \cdot h! \equiv (-1)^{\mu} \cdot h! \pmod p.
$$
消去单位$h!$得到$a^h \equiv (-1)^{\mu}$，并应用欧拉准则。
:::

证明思路与费马定理相同，在费马定理中，倍数$a, 2a, \dots, (p - 1)a$是单位，只是次序不同。这里只用了一半的倍数，并保留了符号。@fig:qres-gauss-lemma说明了$p = 13$和$a = 5$：六个余数中有三个大于$13/2$，所以$\left(\frac{5}{13}\right) = -1$。

::: figure fig:qres-gauss-lemma {fig=t1-qres-gauss-lemma width=0.95}
高斯引理用于$p = 13$和$a = 5$。$1 \cdot 5, \dots, 6 \cdot 5$模 13 的余数是 5, 10, 2, 7, 12, 4。其中三个（橙色）大于$p/2$，所以$\mu = 3$，$\left(\frac{5}{13}\right) = -1$。
:::

## 剩余 2

对于$a = 2$，倍数$2, 4, \dots, 2h = p - 1$都小于$p$，所以不必取模，$\mu$就是$p/2$与$p$之间偶数的个数。

::: theorem thm:qres-supplements (补充律)
设$p$为一个奇素数，则
$$
\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2}, \qquad \left(\frac{2}{p}\right) = (-1)^{(p^2-1)/8}.
$$
所以$-1$是剩余当且仅当$p \equiv 1 \pmod 4$，而$2$是剩余当且仅当$p \equiv \pm 1 \pmod 8$。
:::

::: proof
第一个公式已在上文证明。关于第二个公式，$2k > p/2$当且仅当$k > p/4$，所以$\mu = h - \lfloor p/4 \rfloor$。把$p = 8m + r$写成$r \in \{1, 3, 5, 7\}$：

1. $r = 1$：$\mu = 4m - 2m = 2m$，为偶数；
2. $r = 3$：$\mu = (4m + 1) - 2m$，为奇数；
3. $r = 5$：$\mu = (4m + 2) - (2m + 1)$，为奇数；
4. $r = 7$：$\mu = (4m + 3) - (2m + 1)$，为偶数。

所以$\left(\frac{2}{p}\right) = 1$当且仅当$p \equiv \pm 1 \pmod 8$。指数$(p^2 - 1)/8$具有相同的奇偶性：它在$p = 8m \pm 1$处是$8m^2 \pm 2m$，为偶数，在$p = 8m \pm 3$处是$8m^2 \pm 6m + 1$，为奇数。
:::

把两条定律相乘可得，$\left(\frac{-2}{p}\right) = 1$当且仅当$p \equiv 1$或$3 \pmod 8$。@fig:qres-two总结了这三个符号。例如，2 是模 7、17、23 和 31 的平方：$3^2 \equiv 2 \pmod 7$和$6^2 = 36 \equiv 2 \pmod{17}$。

::: figure fig:qres-two {fig=t1-qres-two width=0.95}
$-1$、$2$和$-2$模$p$的符号只取决于$p \bmod 8$。每一类下面列出的是该游戏中小于 60 的素数。
:::

与@prop:qres-primes-4k1相同的方法现在给出更多的等差数列。设$P$是一类中有限多个素数的乘积。

- 素数$p \equiv 3 \pmod 8$：设$N = P^2 + 2$，其中$P$为奇数。则$N \equiv 3 \pmod 8$。每个素数$q \mid N$都有$\left(\frac{-2}{q}\right) = 1$，所以$q \equiv 1$或$3 \pmod 8$。它们不可能都是$\equiv 1$，否则$N \equiv 1$。所以有某个$q \equiv 3 \pmod 8$整除$N$，而$q$不在列表中。
- 素数$p \equiv 5 \pmod 8$：设$N = P^2 + 4 \equiv 5 \pmod 8$。每个素数$q \mid N$都有$\left(\frac{-1}{q}\right) = \left(\frac{-4}{q}\right) = 1$，所以$q \equiv 1$或$5 \pmod 8$，与前面一样，有某个$q \equiv 5 \pmod 8$。
- 素数$p \equiv 1 \pmod 8$：设$N = (2P)^4 + 1$。对于素数$q \mid N$，$x = 2P$有$x^4 \equiv -1$和$x^8 \equiv 1$，所以由@prop:ord-divides，$\operatorname{ord}_q(x) = 8$且$8 \mid q - 1$。

@exr:qres-8k7处理最后一类，$7 \pmod 8$。狄利克雷证明了，每个满足$\gcd(a, n) = 1$的等差数列$a, a + n, a + 2n, \dots$都含有无穷多个素数，但他的证明要用到分析方法。第十章有更多说明。

::: check chk:qres-minus-one-two
1. 在素数 37、43、73、79 中，哪些使$-1$是平方？哪些使 2 是平方？
2. 用高斯引理计算$\left(\frac{3}{11}\right)$：把$3, 6, 9, 12, 15$模 11 取余并计数。
3. 由$8!$求$-1$模 17 的一个平方根。
:::
