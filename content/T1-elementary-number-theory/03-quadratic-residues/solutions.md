---
title: 答案与解法
---

## 自我检测

::: answer chk:qres-squares
1. 模 11：1、3、4、5、9。模 19：1、4、5、6、7、9、11、16、17。
2. 这些剩余是 3 的偶次幂，所以 9 和 13 是二次剩余，3 和 10 是二次非剩余。
3. $10 = 2 \cdot 5$ 是一个二次剩余乘一个二次非剩余，所以是二次非剩余。$25 = 5^2$ 是二次剩余。
:::

::: answer chk:qres-euler
1. 模 7 有 $2^3 = 8 \equiv 1$、$3^3 = 27 \equiv -1$ 和 $6^3 = 216 \equiv -1$。所以 $\left(\frac{6}{7}\right) = -1 = 1 \cdot (-1)$。
2. $\left(\frac{10}{13}\right) = (-1)(-1) = 1$。确实 $6^2 = 36 \equiv 10$。
3. $\left(\frac{50}{13}\right) = \left(\frac{2}{13}\right)\left(\frac{5}{13}\right)^2 = -1$. $\left(\frac{-36}{17}\right) = \left(\frac{-1}{17}\right) = (-1)^8 = 1$.
:::

::: answer chk:qres-minus-one-two
1. $-1$ 是模 37 和 73 的平方，这两个素数 $\equiv 1 \pmod 4$。2 是模 73 和 79 的平方，这两个素数 $\equiv \pm 1 \pmod 8$。
2. 数值是 3、6、9、1、4。其中 6 和 9 这两个超过 $11/2$，所以 $\mu = 2$ 和 $\left(\frac{3}{11}\right) = 1$。确实 $5^2 = 25 \equiv 3$。
3. $8! = 40320 \equiv 13 \pmod{17}$，和 $13^2 = 169 \equiv -1$。
:::

::: answer chk:qres-roots
1. $23 \equiv 3 \pmod 4$，所以 $x = 3^{6} = 729 \equiv 16$。确实 $16^2 = 256 \equiv 3$。另一个根是 7。
2. $16 = 2^4 \cdot 1$，所以 $s = 4$，$q = 1$。至多 $s - 1 = 3$ 轮。
3. 如果 $z$ 是二次剩余，则 $c = z^q$ 满足 $c^{2^{s-1}} = z^{(p-1)/2} \equiv 1$，所以 $c$ 的阶小于 $2^s$。它的幂消不掉阶为 $2^{s-1}$ 的误差 $t$。
:::

::: answer chk:qres-mod-n
1. $D = 9 - 4 = 5 \equiv 4^2$，因此有两个解：$2x + 3 \equiv \pm 4$给出$x \equiv 6$和$x \equiv 2$。
2. 17 和 25 满足 $\equiv 1 \pmod 8$。21 不满足。
3. $120 = 8 \cdot 3 \cdot 5$，所以有 $4 \cdot 2 \cdot 2 = 16$。
:::

::: answer chk:qres-sums
1. $x = 0, \dots, 6$的项是$1, 1, -1, -1, -1, -1, 1$，和为$-1$。
2. $11 \equiv 3 \pmod 4$，所以有 $11 + 1 = 12$ 个解。
3. $n_{23} = 5$，因为 2、3 和 4 是剩余类，且 $5 < \sqrt{23} + 1 \approx 5.8$。$n_{41} = 3$，远在 $\sqrt{41} + 1 \approx 7.4$之下。
:::

## 习题

::: solution exr:qres-list
模 11：1、3、4、5、9。模 19：1、4、5、6、7、9、11、16、17。模 23：1、2、3、4、6、8、9、12、13、16、18。三个列表分别有 5 个、9 个和 11 个元素。对这三个素数 $\equiv 3 \pmod 4$，$-1$ 分别是 $10$、$18$ 和 $22$，都不在各自的列表里。
:::

::: solution exr:qres-euler-compute
$3^8 \equiv -1 \pmod{17}$、$5^9 \equiv 1 \pmod{19}$、$6^{11} \equiv 1 \pmod{23}$和$(-2)^6 = 64 \equiv -1 \pmod{13}$。所以符号是$-1$、$1$、$1$和$-1$。
:::

::: solution exr:qres-solve-11
$x = 5^3 = 125 \equiv 4$，且 $4^2 = 16 \equiv 5$。两个根是 4 和 7。因为 $7^5 \equiv -1 \pmod{11}$，所以 7 是二次非剩余。
:::

::: solution exr:qres-gauss-count
当 $a = 3$ 时，数值 $3, 6, 9, 12, 2, 5$ 中有两个大于 $6.5$，所以 $\mu = 2$，$\left(\frac{3}{13}\right) = 1$。当 $a = 7$ 时，数值 $7, 1, 8, 2, 9, 3$ 中有三个大于 $6.5$，所以 $\mu = 3$，$\left(\frac{7}{13}\right) = -1$。
:::

::: solution exr:qres-three-table
质数 11、13、23、37 和 47 都满足$\equiv \pm 1 \pmod{12}$。质数 5、7、17、19、29、31、41 和 43 满足$\equiv \pm 5 \pmod{12}$，并且给出$-1$。
:::

::: solution exr:qres-8k7
$P = p_1 \cdots p_r$是奇数，所以$P^2 \equiv 1$且$N \equiv 7 \pmod 8$。如果$q \mid N$，那么$q$是奇数且$P^2 \equiv 2 \pmod q$，所以由@thm:qres-supplements得到$q \equiv \pm 1 \pmod 8$。如果所有$q \equiv 1 \pmod 8$都成立，那么$N \equiv 1$，这是不成立的。整除$N$的质数$q \equiv 7$不是$p_i$，因为那样会得到$q \mid 2$。从$p_1 = 7$开始并重复。
:::

::: solution exr:qres-product
设$g$为原根。当$0 \leq j < (p - 1)/2$时，剩余类是$g^{2j}$，乘积为$g^{m}$，即$m = (p - 1)(p - 3)/4$。由于$g^{(p-1)/2} \equiv -1$，故得到$(-1)^{(p-3)/2} = (-1)^{(p+1)/2}$。由威尔逊定理，非剩余类的乘积为$-1/(-1)^{(p+1)/2} = (-1)^{(p-1)/2}$。当$p = 7$时：$1 \cdot 2 \cdot 4 \equiv 1$和$3 \cdot 5 \cdot 6 \equiv -1$。当$p = 13$时：$1 \cdot 3 \cdot 4 \cdot 9 \cdot 10 \cdot 12 \equiv -1$和$2 \cdot 5 \cdot 6 \cdot 7 \cdot 8 \cdot 11 \equiv 1$。
:::

::: solution exr:qres-lift-7
模7：$x \equiv \pm 3$。令$x = 3 + 7t$：由$9 + 42t \equiv 2 \pmod{49}$得$1 + 6t \equiv 0 \pmod 7$，所以$t = 1$且$x = 10$。令$x = 10 + 49u$：由$100 + 980u \equiv 2 \pmod{343}$得$2 + 20u \equiv 0 \pmod 7$，所以$u = 2$且$x = 108$。根为模49的$\pm 10$，以及模343的$108$、$235$。
:::

::: solution exr:qres-quadratic-congruence
$D = 9 - 32 = -23 \equiv 3 \equiv 4^2 \pmod{13}$。于是$4x + 3 \equiv \pm 4$，所以$x \equiv 1/4 \equiv 10$或$x \equiv -7/4 \equiv 8$。对于$x^2 \equiv 49 \pmod{120}$：$49 \equiv 1 \pmod 8$给出4个根，并且49模3和5都是剩余，因此共有$4 \cdot 2 \cdot 2 = 16$个根。
:::

::: solution exr:qres-three-by-gauss
对于$1 \leq k \leq (p - 1)/2$，我们有$3k < 3p/2$。如果$3k > p$，余数$3k - p$小于$p/2$。所以$\mu$统计满足$p/2 < 3k < p$的$k$，即$p/6 < k < p/3$，共有$\lfloor p/3 \rfloor - \lfloor p/6 \rfloor$个。当$p = 12m + r$时，$\mu \equiv \lfloor r/3 \rfloor - \lfloor r/6 \rfloor \pmod 2$。对于$r = 1, 5, 7, 11$，这分别是0、1、1、2。
:::

::: solution exr:qres-minus-three
1. 如果$x$的阶为3，则$x^3 - 1 = (x - 1)(x^2 + x + 1) \equiv 0$且$x \not\equiv 1$，所以$(2x + 1)^2 \equiv -3$。如果$y^2 \equiv -3$，令$x = (y - 1)/2$；则$x^2 + x + 1 \equiv 0$，又因为$p \neq 3$，所以$x \not\equiv 1$。
2. 阶为3的单位存在当且仅当$3 \mid p - 1$（@prop:ord-count-of-order-d），即当$p \equiv 1 \pmod 6$。
3. 设$p_i \equiv 1 \pmod 6$。$N$是奇数且不能被3整除，每个质数$q \mid N$都满足$\left(\frac{-3}{q}\right) = 1$，所以$q \equiv 1 \pmod 6$。没有$p_i$整除$N$。
:::

::: solution exr:qres-consecutive
对于$1 \leq a \leq p - 2$，当两者都是剩余时，乘积$\frac14\bigl(1 + \left(\frac{a}{p}\right)\bigr)\bigl(1 + \left(\frac{a+1}{p}\right)\bigr)$为1，否则为0。展开并求和。$\sum_{a=1}^{p-2} \left(\frac{a}{p}\right) = -\left(\frac{-1}{p}\right)$且$\sum_{a=1}^{p-2} \left(\frac{a+1}{p}\right) = -1$。由于$4a(a + 1) = (2a + 1)^2 - 1$，由@prop:qres-quadratic-sum得$\sum_{a=0}^{p-1} \left(\frac{a(a+1)}{p}\right) = -1$，且$a = 0$和$a = p - 1$两项为0。计数为$\bigl(p - 2 - \left(\frac{-1}{p}\right) - 1 - 1\bigr)/4$。
:::

::: solution exr:qres-five-mod-eight
$\bigl(a^{(p-1)/4}\bigr)^2 = a^{(p-1)/2} \equiv 1$，所以$a^{(p-1)/4} \equiv \pm 1$。如果$+1$：$x^2 = a^{(p+3)/4} = a \cdot a^{(p-1)/4} \equiv a$。如果$-1$：$x^2 = 4a^2 (4a)^{(p-5)/4} = a (4a)^{(p-1)/4} = a \cdot 2^{(p-1)/2} a^{(p-1)/4} \equiv a (-1)(-1)$。对于$a = 10$，当$p = 13$时：$10^3 \equiv -1$，所以$x = 20 \cdot 40 \equiv 7$，且$7^2 = 49 \equiv 10$。
:::

::: solution exr:qres-mod-n-count
由@prop:qres-mod-n-count取$d = 1$，该数为$N_2 \cdot 2^r$，其中$r$是$n$的奇质因子个数。它恰好为2，当且仅当$N_2 = 1$且$r = 1$（$n = p^k$或$2p^k$），或者$N_2 = 2$且$r = 0$（$n = 4$）。这些是大于2且有原根的模数：偶数阶循环群恰有两个元素满足$x^2 = 1$。
:::

::: solution exr:qres-gauss-two
1. 如果$x^2 \equiv 2$，那么$(p - x)^2$也一样，且$x$、$p - x$中有一个是奇数。于是$x \geq 3$，且$0 < x^2 - 2 < p^2$。
2. $x$是奇数，所以$pm = x^2 - 2 \equiv 7 \pmod 8$。由$p \equiv 3$得$m \equiv 5$，由$p \equiv 5$得$m \equiv 3$。质数的乘积$\equiv \pm 1 \pmod 8$满足$\equiv \pm 1$，所以$m$有质因子$q \equiv \pm 3$，且$q \leq m < p$。
3. $q \mid x^2 - 2$，所以2是模$q$的二次剩余，而$q$是另一个更小的此类质数。
:::

::: solution exr:qres-burgess
1. 这样的数是小于$n_p$的质数的乘积，而这些质数都是剩余，由@prop:qres-multiplicative可知它也是剩余。
2. 它们共有15343个，包含1。这约占183395个剩余的8.4%，因此大多数剩余的质因子都大于41。
3. 每个$n \leq x < p$的数，只要其质因子都不在$(x^{1/u}, x]$中，就是剩余，所以不超过$x$的非剩余至多有约$x \ln u$个。总和至少为$x - 2x \ln u$。取$x = p^{1/2} (\ln p)^2$：则当$p$充分大时，$(1 - 2\ln u) x > \sqrt p \ln p$，与不等式矛盾。所以$n_p \leq x^{1/u}$，且$u$接近$\sqrt e$可推出任意大于$1/(2\sqrt e)$的指数。
:::

::: solution exr:qres-least-nonresidue-compute
最大值是$n_p = 43$，出现在$p = 366791$。记录为$n_p$时的$p$值：2在3，3在7，5在23，7在71，11在311，13在479。接下来还有17在1559，19在5711，23在10559，29在18191，31在31391，43在366791。在78497个奇质数中，有39276个满足$n_p = 2$，比例约为0.5003。$n_p$的平均值约为3.65。对于$p = 366791$，$\sqrt p + 1 \approx 606.6$和$2 (\ln p)^2 \approx 328$都远高于43。
:::
