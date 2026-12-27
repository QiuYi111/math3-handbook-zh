---
title: 答案与解法
---

## 自我检测

::: answer chk:zn-residues
1. 是的，模 7 的余数是 $1, 3, 5, 0, 2, 4, 6$，每个类出现一次。
2. 零因子是 3、5、6、9、10 和 12，这些类与 15 有公因数。由$6b \equiv 0$得$5 \mid 2b$，所以$5 \mid b$，进而$b = 5$或$b = 10$。
3. 对$5r + 2$，是，可由@prop:zn-shift-scale得出，因为$\gcd(5, 12) = 1$。对$4r + 2$则不行：它的值模 12 只有 2、6 和 10。
:::

::: answer chk:zn-units
1. 模 18 的单位是 1、5、7、11、13 和 17。这些数的配对是 $5 \cdot 11 = 55 \equiv 1$ 和 $7 \cdot 13 = 91 \equiv 1$。单位 1 和 17 是它们自己的逆元。
2. 从 13 引出的弦终止于 17，且$13 \cdot 17 = 221 = 11 \cdot 20 + 1$。
3. 每个模 24 的单位都有 $a^2 \equiv 1$；对于 11，有 $121 = 5 \cdot 24 + 1$。所以 $11^{1001} = (11^2)^{500} \cdot 11 \equiv 11 \pmod{24}$。
:::

::: answer chk:zn-linear
1. $d = \gcd(15, 35) = 5$整除 35，所以有五个解。除以 5：$3x \equiv 5 \pmod 7$，且$3^{-1} \equiv 5$，因此$x \equiv 25 \equiv 4 \pmod 7$。解为 4、11、18、25 和 32。
2. 当且仅当$\gcd(8, 12) = 4$整除$b$，即当$b \equiv 0$时，也就是模 12 时 b 为 0、4 或 8。
3. 相加得$2x \equiv 4$，因此$x \equiv 2$，然后$y \equiv 1$。
:::

::: answer chk:zn-crt
1. $\rho(7) = (1, 2)$. 对于$(2, 3)$我们需要$x \equiv 2 \pmod 3$和$x \equiv 3 \pmod 5$，所以$x = 8$，如同在@fig:zn-crt-units的第2行第3列所示。
2. 由于$105 = 3 \cdot 5 \cdot 7$，且对每个素数模下有两个根，因此共有$2^3 = 8$个根。
3. $g = \gcd(9, 12) = 3$整除$5 - 2$。设$x = 2 + 9t$；则$9t \equiv 3 \pmod{12}$，所以$3t \equiv 1 \pmod 4$且$t \equiv 3$。因此$x \equiv 29 \pmod{36}$。
:::

::: answer chk:zn-lagrange
1. 模 7 下，$x(x + 1) \equiv 0$的两个根是 0 和 6。模 6 下，$x(x + 1)$总是偶数，当 $x \equiv 0$或 $2 \pmod 3$时，它是 3 的倍数。因此有四个根：0、2、3 和 5。
2. $16! \equiv -1 \equiv 16 \pmod{17}$由威尔逊定理可知。由于 $16 \equiv -1$，$15! \equiv (-1)/(-1) = 1$。
3. $x^3 - x = (x - 1) x (x + 1)$是三个连续整数的乘积，因此是2和3的倍数。拉格朗日定理需要素数模，而6不是素数。
:::

::: answer chk:zn-hensel
1. $f(2) = 5$，所以$c = 1$，和$f'(2) = 4 \equiv -1$。所以$t \equiv 1$，根是7：$7^2 + 1 = 50$。
2. 模 4 的根是 $\pm 1$，模 9 也是 $\pm 1$。四组结果在模 36 下分别为 1、17、19 和 35。
3. 导数$2x$在$x = 0$处为0，因此根不是单根。事实上，$x^2 \equiv 0 \pmod{p^2}$有$p$个根$0, p, \dots, (p - 1)p$。
:::

::: answer chk:zn-computing
1. $1000 = (1111101000)_2$有10位数字，其中6位是1，因此需要9次平方运算和5次乘法运算。
2. 余数是 $26, 11, 4, 3, 1, 0$，系数是 $0, 1, -2, 5, -7, 26$。所以 $11^{-1} \equiv -7 \equiv 19 \pmod{26}$；验算：$11 \cdot 19 = 209 = 8 \cdot 26 + 1$。
3. 从$x = 1$、$M = 4$开始。然后$v \equiv (2 - 1) \cdot 4^{-1} \equiv 4 \pmod 5$，因此$x = 17$、$M = 20$。接着$v \equiv (3 - 17) \cdot 20^{-1} \equiv 4 \cdot 5 \equiv 2 \pmod 9$，所以$x = 17 + 40 = 57$，模180。
:::

## 练习题

::: solution exr:zn-inverses
$7^{-1} \equiv 9 \pmod{31}$，因为$63 = 2 \cdot 31 + 1$。$11^{-1} \equiv 19 \pmod{26}$，如同@chk:zn-computing所示。$9^{-1} \equiv 9 \pmod{40}$，因为$81 = 2 \cdot 40 + 1$。12 模 30 不存在逆元，因为$\gcd(12, 30) = 6$。
:::

::: solution exr:zn-solve-linear
1. $5^{-1} \equiv 7 \pmod{17}$，所以$x \equiv 21 \equiv 4$。对于$12x \equiv 18 \pmod{30}$，$d = 6$和$2x \equiv 3 \pmod 5$，所以$x \equiv 4 \pmod 5$：解为4、9、14、19、24和29（@pit:zn-divide-modulus）。对于$14x \equiv 9 \pmod{21}$，$d = 7$不能整除9，因此无解。
2. 设 $d = \gcd(a, n)$。则 $n \mid a(b - c)$当且仅当 $\frac{n}{d} \mid \frac{a}{d}(b - c)$。由于 $\gcd(a/d, n/d) = 1$，此式成立当且仅当 $\frac{n}{d} \mid b - c$（@lem:div-coprime-divides）。
:::

::: solution exr:zn-small-tables
省略全为0的行和列。模5时，行1、2、3、4分别为$1, 2, 3, 4$；$2, 4, 1, 3$；$3, 1, 4, 2$；$4, 3, 2, 1$。四个类都是单位元，其中$2 \cdot 3 = 1$和$1$以及$4$各自是自身的逆元。模6时，行1到5分别为$1, 2, 3, 4, 5$；$2, 4, 0, 2, 4$；$3, 0, 3, 0, 3$；$4, 2, 0, 4, 2$；$5, 4, 3, 2, 1$。单位元是1和5，各自是自身的逆元，而2、3和4是零因子。
:::

::: solution exr:zn-residue-systems
1. 是的：$8k \equiv k \pmod 7$，所以余数是$0, 1, \dots, 6$。
2. 不对：余数是$1, 4, 2, 2, 4, 1, 0$，3、5 和 6 被遗漏了。
3. 是的：七个数之间的绝对差值最多为6，因此没有两个数同余。
:::

::: solution exr:zn-crt-noncoprime
1. $\gcd(12, 18) = 6$整除$11 - 5$。设$x = 5 + 12t$；则$12t \equiv 6 \pmod{18}$，所以$2t \equiv 1 \pmod 3$且$t \equiv 2$。因此$x \equiv 29 \pmod{36}$。
2. $\gcd(10, 15) = 5$整除$8 - 3$。设$x = 3 + 10t$；则$10t \equiv 5 \pmod{15}$，所以$t \equiv 2 \pmod 3$。因此$x \equiv 23 \pmod{30}$。
3. $\gcd(6, 4) = 2$不能整除$2 - 1$：$x$会既是奇数又是偶数。无解。
:::

::: solution exr:zn-square-roots-of-one
1. 根满足 $p^k \mid (x - 1)(x + 1)$。两个因式相差 2，因此奇素数 $p$至多整除其中一个，且 $p^k$整除该因式。所以是 $x \equiv 1$或 $x \equiv -1$，属于两个不同的类。
2. 模 2 时根为 1，模 4 时根为 1 和 3。设 $k \geq 3$。一个根 $x$ 是奇数，因此 $x - 1$ 和 $x + 1$ 是偶数，其中一个是 $2$ 乘以一个奇数。所以 $2^k$ 整除该积当且仅当 $2^{k-1}$ 整除另一个因子，即当 $x \equiv \pm 1 \pmod{2^{k-1}}$。这给出了模 $2^k$ 的四个类：$1$、$-1$、$1 + 2^{k-1}$ 和 $-1 + 2^{k-1}$。
3. 由@prop:zn-root-count、$N(n) = 2^r c$可知，其中$r$是能整除$n$的奇质数的个数。因子$c$在$n$中2的指数为0、1、2或至少3时，分别为1、1、2或4。例如$N(60) = 2^2 \cdot 2 = 8$，如@fig:zn-root-counts所示。
:::

::: solution exr:zn-wilson-13
$10! \equiv -1 \equiv 10 \pmod{11}$由威尔逊定理可知。模 13 下，@fig:zn-wilson-pairs的各对数的乘积为 1，因此 $12! \equiv 1 \cdot 12 \equiv 12 \equiv -1$。接着 $11! \cdot 12 \equiv -1$，且 $12 \equiv -1$，所以 $11! \equiv 1 \pmod{13}$。
:::

::: solution exr:zn-half-factorial
在$(p - 1)! = \prod_{k=1}^{h} k (p - k)$中，每个$p - k \equiv -k$。所以$-1 \equiv (p - 1)! \equiv (-1)^h (h!)^2$，且$(h!)^2 \equiv (-1)^{h+1} = (-1)^{(p+1)/2}$。对于$p \equiv 1 \pmod 4$，$(p + 1)/2$是奇数，所以$x = h!$满足$x^2 \equiv -1$。对于$p = 13$，$6! = 720 \equiv 5$，而且确实$25 = 26 - 1$。
:::

::: solution exr:zn-many-roots
1. 根是 0、1、3 和 4：$3^2 = 9 \equiv 3$和$4^2 = 16 \equiv 4$。模 6 时，$x(x - 1) \equiv 0$可以有两个非零因子，因为 6 存在零因子。
2. $2x^2 + 2x = 2x(x + 1)$是4的倍数，对每一个$x$都成立，因为$x(x + 1)$是偶数。它对4的次数为2。拉格朗日定理需要素模，而4不是素数。
:::

::: solution exr:zn-idempotents
模 10：0, 1, 5, 6。模 12：0, 1, 4, 9。模 30：0, 1, 6, 10, 15, 16, 21, 25。模一个素数幂 $p^k$，$p^k \mid e(e - 1)$ 和 $p$ 至多在一个互素因子 $e$ 和 $e - 1$ 中成立，因此是 $e \equiv 0$ 或 $1$。这些是 $x^2 - x$ 模每个 $r$ 个素数幂的两个根，所以模 $n$ 共有 $2^r$ 个根，由 @prop:zn-root-count 得出。
:::

::: solution exr:zn-power-chain
1. $23 = (10111)_2$：4 次平方和 3 次乘法，共 7 次乘法。 $1000 = (1111101000)_2$：9 次平方和 5 次乘法。
2. $x^2$，$x^3 = x^2 x$，$x^5 = x^3 x^2$，$x^{10}$，$x^{20}$和$x^{23} = x^{20} x^3$。
3. $\varphi(100) = 40$ 和 $2002 = 40 \cdot 50 + 2$，所以 $3^{2002} \equiv 3^2 = 9$。对 $2002 = (11111010010)_2$ 进行重复平方，产生 10 次平方和 6 次乘法，结果再次得到 9。
:::

::: solution exr:zn-hensel-singular
模 3 时，由费马小定理，$x^3 \equiv x$，所以唯一的根是 1。模 9 时，1、4、7 的立方分别为 $1, 64, 343$，都 $\equiv 1$，而其他类模 3 不全同余于 1。所以根是 1、4 和 7。模 27 时，$f(1) = 0$ 是 27 的倍数，但 $f(4) = 63$ 和 $f(7) = 342$ 不是。所以根是 1、10 和 19，它们是 1 的提升。导数 $3x^2$ $\equiv 0 \pmod 3$，所以根 1 不是单根，而类 $a + 3^j t$ 要么全是根，要么都不是根。
:::

::: hint exr:zn-wolstenholme
将$k$与$p - k$配对：$\frac{1}{k} + \frac{1}{p-k} = \frac{p}{k(p - k)}$。因此，和为$p$乘以$S = \sum_{k=1}^{(p-1)/2} \frac{1}{k(p - k)}$，只需证明$p$整除$S$的分子。模$p$，$k(p - k) \equiv -k^2$，所以$S \equiv -\frac{1}{2} \sum_{k=1}^{p-1} k^{-2}$。当$k$遍历单位元时，$k^{-1}$也遍历单位元，且$\sum_{k=1}^{p-1} k^2 = (p - 1)p(2p - 1)/6 \equiv 0$当$p \geq 5$成立时。
:::

::: solution exr:zn-product-of-units
将每个单位与其逆元配对。一个不是自身逆元的单位与另一个单位配对，其乘积为1。一个自身是逆元的单位是方程$x^2 \equiv 1$的根，而每一个根都是一个单位。因此，所有单位的乘积等于所有根的乘积。模15时，根为1、4、11和14，其乘积为$616 \equiv 1$。模18时，根为1和17，其乘积为$17 \equiv -1$。
:::

::: hint exr:zn-gauss-product
对于 $n \geq 3$，$x^2 \equiv 1$ 的根 $x$ 永远不会 $\equiv -x$，所以根成对出现 $\{x, -x\}$，其中 $x \cdot (-x) = -x^2 \equiv -1$。所以乘积为 $(-1)^{N(n)/2}$。由 @exr:zn-square-roots-of-one 可知，$N(n) = 2$ 恰好当 $n = 4$、$p^k$ 和 $2p^k$ 时成立，其余情况下 $N(n)$ 是 4 的倍数。
:::

::: hint exr:zn-wilson-history
在 @prop:zn-fermat-factor 中把 $x$ 换成 $-x$。对于奇数 $p$，$p - 1$ 是偶数，所以逐项有 $(x + 1) \cdots (x + p - 1) \equiv x^{p-1} - 1$。左边 $x^{p-1-j}$ 的系数是 $e_j$，所以对 $1 \leq j \leq p - 2$ 有 $e_j \equiv 0$。拉格朗日也用过另一种方法得到这些同余式：对 $P(x) = (x + 1) \cdots (x + p - 1)$ 比较 $(x + 1) P(x + 1)$ 和 $(x + p) P(x)$ 的系数[@weil1984]。再令 $x = 1$：$P(1) = p!$ 是 $p$ 的倍数，所以 $1 + e_1 + \dots + e_{p-1} \equiv 0$，且 $(p - 1)! = e_{p-1} \equiv -1$。
:::

::: solution exr:zn-roots-compute
对每个素数幂 $p^k \leq 200$，通过一个循环遍历 $x$，统计满足 $x^2 \equiv a$ 的 $x$ 的个数，并对每个 $a$ 计数。对 $n = p_1^{k_1} \cdots p_r^{k_r}$，$a$ 的计数是各 $a \bmod p_i^{k_i}$ 计数的乘积，这与直接遍历模 $n$ 的所有 $x$ 一致。同余式 $x^2 \equiv 1$ 的根最多，有 16 个，出现在 $n = 120 = 8 \cdot 3 \cdot 5$ 和 $n = 168 = 8 \cdot 3 \cdot 7$ 时。任何 $x^2 \equiv a$ 的根数最多为 20，出现在 $n = 200$ 和 $a = 25$ 时：模 8 下 $x^2 \equiv 1 \pmod 8$ 的四个根乘以 $0, 5, 10, 15, 20$ 的五个根，而后者是 $x^2 \equiv 0 \pmod{25}$ 的根数。
:::
