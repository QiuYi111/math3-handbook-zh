---
title: 答案与解法
---

## 自我检测

::: answer chk:rcp-statement
1. $\left(\frac{13}{17}\right) = \left(\frac{17}{13}\right) = \left(\frac{4}{13}\right) = 1$。7 和 19 都$\equiv 3 \pmod 4$，所以$\left(\frac{7}{19}\right) = -\left(\frac{19}{7}\right) = -\left(\frac{5}{7}\right) = -\left(\frac{2}{5}\right) = 1$。而$-46 \equiv 5 \pmod{17}$，又$\left(\frac{5}{17}\right) = \left(\frac{2}{5}\right) = -1$。
2. 是。$\left(\frac{2}{71}\right) = 1$，因为$71 \equiv 7 \pmod 8$、$\left(\frac{3}{71}\right) = -\left(\frac{2}{3}\right) = 1$、$\left(\frac{5}{71}\right) = \left(\frac{1}{5}\right) = 1$。
3. 对于$p = 2$；对于$p = 3$（其中$-3 \equiv 0$）；对于素数$p \equiv 1 \pmod 3$。对于$p > 3$，$\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$，如@exr:rcp-minus-three所示。
:::

::: answer chk:rcp-eisenstein
1. $\lfloor 3k/11 \rfloor$在$k = 1, \dots, 5$时的值为$0, 0, 0, 1, 1$，所以$T = 2$，$\left(\frac{3}{11}\right) = 1$。确实，$5^2 = 25 \equiv 3$。
2. $\lfloor 11k/7 \rfloor$在$k = 1, 2, 3$时的值为$1, 3, 4$，所以$T = 8$，$\left(\frac{11}{7}\right) = 1$。这些正是@fig:rcp-opening中对角线以下的 8 个点。
:::

::: answer chk:rcp-lattice
1. 矩形的格点为$(1, 1)$、$(1, 2)$、$(1, 3)$。对角线$3y = 7x$在$x = 1$处的高度为$7/3$，所以有 2 个点在其下方，1 个在其上方。总数为 3，是奇数，确实有$\left(\frac{3}{7}\right) = -1$，$\left(\frac{7}{3}\right) = 1$。
2. $\sum_{k=1}^{5} \lfloor 13k/11 \rfloor = 1 + 2 + 3 + 4 + 5 = 15$，且$\sum_{l=1}^{6} \lfloor 11l/13 \rfloor = 0 + 1 + 2 + 3 + 4 + 5 = 15$。和$30 = 5 \cdot 6$与该命题一致，符号的乘积是$(-1)^{30} = 1$。
:::

::: answer chk:rcp-gauss-sums
1. 7 的平方剩余是 1, 2, 4，所以 $g = \zeta + \zeta^2 - \zeta^3 + \zeta^4 - \zeta^5 - \zeta^6$。由于 $7 \equiv 3 \pmod 4$，$g^2 = -7$。
2. 这个和是$\zeta^2 - \zeta^4 - \zeta^6 + \zeta^8 = \zeta^2 - \zeta^4 - \zeta + \zeta^3 = -g$，且$\left(\frac{2}{5}\right) = -1$。
3. $\left(\frac{a(1 - a)}{5}\right)$在$a = 0, \dots, 4$时的值依次为$0, 0, -1, 1, -1$，因为$a(1 - a) \equiv 0, 0, 3, 4, 3$。所以$c_1 = -1 = -\varepsilon$。
:::

::: answer chk:rcp-gauss-proof
1. $(1 + x)^3 = 1 + 3x + 3x^2 + x^3 \equiv 1 + x^3 \pmod 3$.
2. $p^* = -3 \equiv 2 \pmod 5$，且$(p^*)^2 = 4 \equiv -1$。证明给出$\left(\frac{5}{3}\right) = \left(\frac{-3}{5}\right) = -1$，确实$5 \equiv 2$不是模 3 的平方数。
:::

::: answer chk:rcp-jacobi
1. 用规则计算：$\left(\frac{21}{55}\right) = \left(\frac{55}{21}\right) = \left(\frac{13}{21}\right) = \left(\frac{21}{13}\right) = \left(\frac{8}{13}\right) = \left(\frac{2}{13}\right)^3 = -1$。用定义计算：$\left(\frac{21}{5}\right) \left(\frac{21}{11}\right) = \left(\frac{1}{5}\right) \left(\frac{10}{11}\right) = 1 \cdot (-1) = -1$。
2. $21 \equiv 5 \pmod 8$，所以$\left(\frac{2}{21}\right) = -1$。所以 2 不是模 21 的平方数；事实上，它不是模 3 的平方数。
3. 定义将勒让德符号在$n$的素因子上相乘，且这些符号仅对奇素数有定义。因式分解需要$n \geq 1$，而$n = 1$给出空积1。
:::

::: answer chk:rcp-applications
1. 3、7、13、19、31 和 37：质数 3 以及质数 $\equiv 1 \pmod 3$。
2. $37 = 5^2 + 3 \cdot 2^2$，且$43 = 4^2 + 3 \cdot 3^2$。
3. 对于$F_1 = 5$：$3^2 = 9 \equiv -1 \pmod 5$。对于$F_2 = 17$：$3^4 = 81 \equiv -4$，所以$3^8 \equiv 16 \equiv -1 \pmod{17}$。
:::

## 习题

::: solution exr:rcp-compute
$\left(\frac{17}{101}\right) = \left(\frac{101}{17}\right) = \left(\frac{16}{17}\right) = 1$。$\left(\frac{71}{73}\right) = \left(\frac{73}{71}\right) = \left(\frac{2}{71}\right) = 1$，因为$71 \equiv 7 \pmod 8$。对于第三点，$\left(\frac{-1}{31}\right) = -1$，$\left(\frac{3}{31}\right) = -\left(\frac{31}{3}\right) = -1$，且$\left(\frac{7}{31}\right) = -\left(\frac{3}{7}\right) = \left(\frac{7}{3}\right) = 1$。所以$\left(\frac{-21}{31}\right) = 1$，确实$14^2 = 196 \equiv -21 \pmod{31}$。
:::

::: solution exr:rcp-minus-three
$\left(\frac{-3}{p}\right) = \left(\frac{-1}{p}\right) \left(\frac{3}{p}\right) = (-1)^{(p-1)/2} \cdot (-1)^{(p-1)/2} \left(\frac{p}{3}\right) = \left(\frac{p}{3}\right)$。 所以 $-3$ 是平方数，当且仅当 $p \equiv 1 \pmod 3$。 在 50 以下，这些素数是 7、13、19、31、37 和 43。
:::

::: solution exr:rcp-gauss-five
由于$\zeta^4 = \bar\zeta$和$\zeta^3 = \overline{\zeta^2}$，得到$\zeta + \zeta^4 = 2\cos 72^\circ$和$\zeta^2 + \zeta^3 = 2\cos 144^\circ$。现在$\cos 144^\circ = -\cos 36^\circ = -(\sqrt 5 + 1)/4$。所以$g = (\sqrt 5 - 1)/2 + (\sqrt 5 + 1)/2 = \sqrt 5$。
:::

::: solution exr:rcp-eisenstein-compute
对于$(5/11)$，在$k = 1, \dots, 5$时的值是$\lfloor 5k/11 \rfloor$、$0, 0, 1, 1, 2$。所以$T = 4$，符号为 1；确实$4^2 = 16 \equiv 5$。对于$(3/13)$，在$k = 1, \dots, 6$时的值是$\lfloor 3k/13 \rfloor$、$0, 0, 0, 0, 1, 1$。所以$T = 2$，符号为 1；确实$4^2 = 16 \equiv 3$。
:::

::: solution exr:rcp-seven
由互反律$\left(\frac{7}{p}\right) = (-1)^{(p-1)/2} \left(\frac{p}{7}\right)$，模 7 的平方剩余是 1、2、4。如果$p \equiv 1 \pmod 4$，我们需要$p \equiv 1, 2, 4 \pmod 7$，这给出$p \equiv 1, 9, 25 \pmod{28}$。如果$p \equiv 3 \pmod 4$，我们需要$p \equiv 3, 5, 6 \pmod 7$，这给出$p \equiv 3, 19, 27 \pmod{28}$。这六个同余类是模 28 的$\pm 1$、$\pm 3$、$\pm 9$。
:::

::: solution exr:rcp-ten
$\left(\frac{10}{p}\right) = \left(\frac{2}{p}\right) \left(\frac{5}{p}\right)$，其中：$\left(\frac{2}{p}\right) = 1$ 当且仅当 $p \equiv \pm 1 \pmod 8$，$\left(\frac{5}{p}\right) = 1$ 当且仅当 $p \equiv \pm 1 \pmod 5$。当两个因数都为 1 时积为 1，得到$p \equiv 1, 9, 31, 39 \pmod{40}$；或者两个因数都为$-1$时积为 1，得到$p \equiv 3, 13, 27, 37 \pmod{40}$。所以 10 是$p \equiv \pm 1, \pm 3, \pm 9, \pm 13 \pmod{40}$的平方数。
:::

::: solution exr:rcp-jacobi-compute
$2024 = 8 \cdot 253$和$10007 \equiv 7 \pmod 8$，所以三次二分保持$t = 1$。配对是$(253, 10007)$；然后$(140, 253)$在翻转之后，因为$253 \equiv 1 \pmod 4$；然后$(35, 253)$在两次二分之后；然后$(8, 35)$在翻转之后。由于$35 \equiv 3 \pmod 8$，三次二分得到$t = -1$，配对为$(1, 35)$。答案是$-1$。由于10007是质数，这是一个勒让德符号，且2024不是模10007的平方数。
:::

::: solution exr:rcp-jacobi-21
对$a = 1, 4, 5, 16, 17, 20$，$\left(\frac{a}{21}\right) = \left(\frac{a}{3}\right) \left(\frac{a}{7}\right)$等于 1。这十二个单位的平方是 1、4 和 16。单位 5、17 和 20 只出现在第一组中：对它们来说，两个因数都是$-1$。
:::

::: solution exr:rcp-8k3
$P = p_1 \cdots p_r$是奇数，所以$P^2 \equiv 1$和$N \equiv 3 \pmod 8$。素数$q \mid N$是奇数，且有$P^2 \equiv -2 \pmod q$，所以$\left(\frac{-2}{q}\right) = \left(\frac{-1}{q}\right) \left(\frac{2}{q}\right) = 1$。两个因数恰好相等时，正好是$q \equiv 1, 3 \pmod 8$。如果每个素因数都是$\equiv 1 \pmod 8$，那么$N \equiv 1$。所以某个$q \equiv 3 \pmod 8$整除$N$，而$q$不是$p_i$，因为否则会有$q \mid 2$。从$p_1 = 3$开始，重复这一过程。
:::

::: solution exr:rcp-5k4
$N$是奇数，且$N \equiv -1 \pmod 5$。素数$q \mid N$是奇数，$q \neq 5$，且$q > n$，因为$q \leq n$会给出$q \mid n!$和$q \mid 1$。由$5 (n!)^2 \equiv 1 \pmod q$得到$\left(\frac{5}{q}\right) = \left(\frac{5 (n!)^2}{q}\right) = 1$。由互反律$\left(\frac{q}{5}\right) = 1$，所以$q \equiv \pm 1 \pmod 5$。如果所有素因数都是$\equiv 1$，那么$N \equiv 1 \pmod 5$。所以某个素因数是$\equiv 4 \pmod 5$，并且它大于$n$。由于$n$是任意的，这样的素数有无穷多个。
:::

::: solution exr:rcp-test-pairs
1000 以下有 167 个奇素数，共有$\binom{167}{2} = 13861$对。这些素数中有 87 个满足$\equiv 3 \pmod 4$，这给出$\binom{87}{2} = 3741$对符号相反的素数。程序用筛法列出素数，通过反复平方计算每个符号为$a^{(p-1)/2} \bmod p$，并比较$\left(\frac{p}{q}\right) \left(\frac{q}{p}\right)$和$(-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$。`TestReciprocity`在`jacobi_test.go`中用第 3 章的函数`Legendre`做同样的事。
:::

::: solution exr:rcp-gauss-square-direct
1. $g_b g_{-b} = \left(\frac{b}{p}\right) \left(\frac{-b}{p}\right) g^2 = \left(\frac{-1}{p}\right) g^2$，因为$\left(\frac{b}{p}\right)^2 = 1$。
2. $\sum_b g_b g_{-b} = \sum_{a, c} \left(\frac{ac}{p}\right) \sum_{b=1}^{p-1} \zeta^{b(a-c)}$。内层求和当$a = c$时为$p - 1$，否则为$-1$，因为$p$次单位根之和为 0。
3. 含$a = c$的项给出$(p - 1)(p - 1)$。含$a \neq c$的项给出$-\sum_{a \neq c} \left(\frac{ac}{p}\right) = -\bigl(\sum_a \left(\frac{a}{p}\right)\bigr)^2 + (p - 1) = p - 1$。总和是$p(p - 1)$。结合第 1 部分，$(p - 1) \left(\frac{-1}{p}\right) g^2 = p(p - 1)$，所以$g^2 = \left(\frac{-1}{p}\right) p$。
:::

::: solution exr:rcp-squares-count
1. 这些平移构成阶为$q$的循环群，所以每个解轨道有 1 个或$q$个成员。只有一个成员的轨道是常数解$(x, \dots, x)$，其中$q x^2 \equiv 1 \pmod p$。这样的解有$1 + \left(\frac{q^{-1}}{p}\right) = 1 + \left(\frac{q}{p}\right)$个。所以$N \equiv 1 + \left(\frac{q}{p}\right) \pmod q$。
2. 由费马定理$p^{q-1} \equiv 1$，由欧拉判别法$p^{(q-1)/2} \equiv \left(\frac{p}{q}\right) \pmod q$。又$\left(\frac{(-1)^{(q-1)/2}}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$。所以$1 + \left(\frac{q}{p}\right) \equiv 1 + \left(\frac{p}{q}\right) (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}} \pmod q$。两边都是 0 或 2，且$q \geq 3$，所以它们相等。这就是互反律。
:::

::: solution exr:rcp-fermat-divisors
由$2^{2^m} \equiv -1 \pmod q$，2 模$q$的阶是$2^{m+1}$，所以$2^{m+1} \mid q - 1$。因为$m \geq 2$，$q \equiv 1 \pmod 8$，所以 2 是平方数且$2^{(q-1)/2} \equiv 1$。于是阶$2^{m+1}$整除$(q - 1)/2$，这就给出了结论。对于$F_5$，因数是$\equiv 1 \pmod{128}$，且$641 = 5 \cdot 128 + 1$。700 以下的候选数是 129、257、385、513 和 641，其中只有 257 和 641 是素数。所以欧拉只需要两次试除。
:::

::: solution exr:rcp-composite-test
写成$n = p^k m$，其中$k$是奇数且$p \nmid m$。选取一个模$p$的非剩余$b$，由中国剩余定理得到$a$，满足$a \equiv b \pmod p$和$a \equiv 1 \pmod m$。于是$a$是模$n$的单位，且$\left(\frac{a}{n}\right) = \left(\frac{b}{p}\right)^k \left(\frac{1}{m}\right) = (-1)^k = -1$。
:::

::: solution exr:rcp-eisenstein-even
1. 如果$r_u$是偶数，那么$(-1)^{r_u} r_u = r_u$是偶数，且在 2 和$p - 1$之间。如果$r_u$是奇数，那么$-r_u \equiv p - r_u$，它也是偶数，且在 2 和$p - 1$之间。如果两个数相同，那么$au \equiv \pm av$和$p \mid u \mp v$。但$u - v$的大小小于$p$，且$u + v$是偶数，所以$u + v \neq p$。因此$u = v$，而这$(p - 1)/2$个数恰好填满所有偶数。
2. $r_u$的乘积是$\equiv \prod au = a^{(p-1)/2} \prod u$，由第 1 部分，$(-1)^{r_u} r_u$的乘积是$\equiv \prod u$。所以$a^{(p-1)/2} (-1)^{\sum r_u} \equiv 1$，欧拉判别法给出第一个公式。因为$au$是偶数而$p$是奇数，$r_u \equiv \lfloor au/p \rfloor \pmod 2$，这给出第二个公式。
3. 对于$u = 2, 4, 6$，值$\lfloor 2u/7 \rfloor$是$0, 1, 1$，和为 2。所以$\left(\frac{2}{7}\right) = 1$，确实$3^2 \equiv 2 \pmod 7$。
:::

::: solution exr:rcp-rousseau
1. 第一个坐标由威尔逊定理给出$((p - 1)!)^{(q-1)/2} \equiv (-1)^{(q-1)/2}$。模$q$的威尔逊定理也给出$\bigl(\frac{q-1}{2}\bigr)!^2 \equiv (-1)^{(q+1)/2}$，所以第二个坐标给出$\bigl(\frac{q-1}{2}\bigr)!^{p-1} \equiv (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2}}$。
2. 模$p$，与$p$互素的数$1 \leq x \leq (pq - 1)/2$是$(q - 1)/2$即$1, \dots, p - 1$个完整的段，然后再加$1, \dots, (p - 1)/2$。它们的乘积为$\equiv (-1)^{(q-1)/2} \bigl(\frac{p-1}{2}\bigr)!$。必须去掉$q$的倍数$q, 2q, \dots, \frac{p-1}{2} q$，其乘积为$q^{(p-1)/2} \bigl(\frac{p-1}{2}\bigr)! \equiv \left(\frac{q}{p}\right) \bigl(\frac{p-1}{2}\bigr)!$。作除法即得模$p$的结论，而模$q$的结论相同，只是$p$与$q$互换。
3. $S$的每个元素都是$T$中某个元素的$\pm$倍，所以两个乘积只差一个符号$\varepsilon = \pm 1$，且两个坐标中符号相同。模$p$时这给出$\left(\frac{q}{p}\right) = \varepsilon$。模$q$时这给出$\left(\frac{p}{q}\right) = \varepsilon (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2} - \frac{p-1}{2}} = \varepsilon (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$。把两者相乘。
:::

::: solution exr:rcp-lemmermeyer
第一个证明（1801年）是对素数作归纳。第二个证明（1801年）使用二元二次型的属。第三个证明（1808年）和第五个证明（1818年）用高斯引理计数。第四个证明（1811年）和第六个证明（1818年）使用高斯和。第七个和第八个证明是在他的遗稿中找到的，在他去世后付印；它们研究模$p$的多项式，接近有限域。@sec:rcp-lattice按爱森斯坦的形式沿用第三个证明，@sec:rcp-gauss-proof沿用第六个证明。
:::
