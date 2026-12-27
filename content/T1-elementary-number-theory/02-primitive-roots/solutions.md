---
title: 答案与解法
---

## 自我检测

::: answer chk:ord-order
1. $3^3 = 27 \equiv 1$，所以$\operatorname{ord}_{13}(3) = 3$。对于 2，我们检验 12 的因数：$2^2 = 4$、$2^3 = 8$、$2^4 \equiv 3$和$2^6 = 64 \equiv 12$都不等于 1，所以$\operatorname{ord}_{13}(2) = 12$。
2. 当且仅当$3 \mid m$。由于$100 = 3 \cdot 33 + 1$，$2^{100} \equiv 2 \pmod 7$。
3. $a^8$的阶是$12/\gcd(8, 12) = 3$，$a^5$的阶是$12/\gcd(5, 12) = 12$。
:::

::: answer chk:ord-counting
1. 20 的因数是 1、2、4、5、10 和 20，并且$1 + 1 + 2 + 4 + 4 + 8 = 20$。
2. 阶为 5 的单位有$\varphi(5) = 4$个，阶为 6 的单位有$\varphi(6) = 2$个。没有阶为 7 的单位，因为 7 不能整除 30。
3. 模 15 的阶为 2 的单位是 4、11 和 14。共有三个，多于$\varphi(2) = 1$，因为 15 不是质数。
:::

::: answer chk:ord-primitive-p
1. 3 和 5。3 的幂依次是$3, 2, 6, 4, 5, 1$，并且$5 \equiv 3^5$，其中$\gcd(5, 6) = 1$。
2. $28 = 2^2 \cdot 7$，所以我们检验指数 14 和 4。$2^4 = 16$，并且$2^7 = 128 \equiv 12$，所以$2^{14} \equiv 144 \equiv -1$。两者都不是 1。
3. 3 的幂$3^k$中，$k$为奇数的有：3、10、5、11、14、7、12 和 6。
:::

::: answer chk:ord-which-n
1. $18 = 2 \cdot 9$、$25$、$50 = 2 \cdot 25$和$54 = 2 \cdot 27$各有一个。$28 = 4 \cdot 7$和$100 = 4 \cdot 25$一个都没有。
2. 模 9，$2^2 = 4$和$2^3 = 8$都不等于 1，因此 2 的阶是$6 = \varphi(9)$。由于$2^{3-1} = 4 \not\equiv 1 \pmod 9$，由@prop:ord-lift-prime-power的第 1 部分可知，2 也是模 27 的原根。
3. $5^2 = 25 \equiv 9$，并且$7 \equiv -9$，所以$7 \equiv -5^2 \pmod{16}$。
:::

::: answer chk:ord-indices
1. $\operatorname{ind}_2(10) = 10$和$\operatorname{ind}_2(12) = 6$。现在$120 \equiv 3 \pmod{13}$，并且$\operatorname{ind}_2(3) = 4 \equiv 10 + 6 \pmod{12}$。
2. 这里$\gcd(3, 12) = 3$，所以一个单位是立方数当且仅当它的指数是 3 的倍数。因此 2（指数为 1）不是立方数，而 5（指数为 9）和 8（指数为 3）是立方数：$7^3 \equiv 5$和$2^3 = 8$。
3. 关键是$19^3 \bmod 23$。现在$19^2 = 361 \equiv 16$和$16 \cdot 19 = 304 \equiv 5$，所以关键是 5。
:::

::: answer chk:ord-carmichael
1. $\lambda_C(100) = \operatorname{lcm}(\lambda_C(4), \lambda_C(25)) = \operatorname{lcm}(2, 20) = 20$，和 $\lambda_C(1001) = \operatorname{lcm}(6, 10, 12) = 60$。
2. 2 模 15 的阶为 4：$2^2 = 4$和$2^4 = 16 \equiv 1$。
3. $\lambda_C(65) = \operatorname{lcm}(\lambda_C(5), \lambda_C(13)) = \operatorname{lcm}(4, 12) = 12$.
:::

::: answer chk:ord-decimals
1. $\operatorname{ord}_{21}(10) = \operatorname{lcm}(\operatorname{ord}_3(10), \operatorname{ord}_7(10)) = \operatorname{lcm}(1, 6) = 6$，并且$1/21 = 0.047619\ldots$。由于$1000 = 37 \cdot 27 + 1$，$\operatorname{ord}_{27}(10) = 3$，并且$1/27 = 0.037037\ldots$。
2. 4 是一个平方数。对于奇素数 $p$，$4^{(p-1)/2} = 2^{p-1} \equiv 1$，因此 4 的阶最多为 $(p - 1)/2$。
3. 周期恰好为 5 当且仅当$p \mid 10^5 - 1$并且$p \nmid 10 - 1$。所以$p = 41$或$p = 271$：$1/41 = 0.02439\ldots$和$1/271 = 0.00369\ldots$。
:::

## 练习题

::: solution exr:ord-by-hand
模 17，$2^4 = 16 \equiv -1$，所以$2^8 \equiv 1$，2 的阶是 8。接着$3^4 = 81 \equiv 13$和$3^8 \equiv 169 \equiv -1$，所以 3 的阶是 16。又$5^2 \equiv 8$、$5^4 \equiv 13$和$5^8 \equiv -1$，所以 5 的阶是 16。模 20，$3^2 = 9$和$3^4 = 81 \equiv 1$，所以 3 的阶是 4。并且$7^2 = 49 \equiv 9$，所以$7^4 \equiv 1$，7 的阶是 4。
:::

::: solution exr:ord-find-roots
模 13：2、6、7 和 11，共有$\varphi(12) = 4$个根。模 17：3、5、6、7、10、11、12 和 14，共有$\varphi(16) = 8$个。模 25：2 是模 5 的原根，并且$2^4 = 16 \not\equiv 1 \pmod{25}$，所以由@prop:ord-lift-prime-power可知，2 也是模 25 的原根。模 25 的所有原根是满足$\gcd(k, 20) = 1$的$2^k$：2、3、8、12、13、17、22 和 23，共有$\varphi(20) = 8$个。
:::

::: solution exr:ord-small-periods
周期是 6、6 和 16，因为$\operatorname{ord}_7(10) = 6$、$\operatorname{ord}_{13}(10) = 6$和$\operatorname{ord}_{17}(10) = 16$。$k/7$的小数是$0.142857\ldots$、$0.285714\ldots$、$0.428571\ldots$、$0.571428\ldots$、$0.714285\ldots$和$0.857142\ldots$。将$1/7$乘以$10^j$会使它的数字向左移动$j$位，而$10^j/7$的小数部分是$r/7$，其中$r = 10^j \bmod 7$。因为 10 是模 7 的原根，所以$r$遍历$1, \dots, 6$，因此每个$k/7$都是$1/7$块的平移。
:::

::: solution exr:ord-index-solve
对于$x^2 \equiv 10$：$2y \equiv \operatorname{ind}_2(10) = 10 \pmod{12}$，所以$y \equiv 5 \pmod 6$，$y = 5$或 11，并且$x \equiv 6$或 7。确实$36 \equiv 49 \equiv 10$。对于$5^x \equiv 8$：$9x \equiv 3 \pmod{12}$，所以$3x \equiv 1 \pmod 4$和$x \equiv 3 \pmod 4$。模 12，$x = 3, 7, 11$，因为 5 的阶是 4。
:::

::: solution exr:ord-product-roots
设$g$是一个原根。原根是满足$1 \leq k < p - 1$和$\gcd(k, p - 1) = 1$的$g^k$，所以它们的乘积是$g^S$，其中$S$是这些$k$的和。映射$k \mapsto p - 1 - k$将它们配对，所以$S = \varphi(p - 1)(p - 1)/2$。对于$p > 3$，$\varphi(p - 1)$是偶数，所以$p - 1$整除$S$，并且$g^S \equiv 1$。对于$p = 3$，唯一的原根是$2 \equiv -1$。
:::

::: solution exr:ord-inverse-order
$(n - 1)^2 \equiv (-1)^2 = 1$，并且当$n \geq 3$时，$-1 \not\equiv 1$，所以阶是 2。又$(a^{-1})^k \equiv 1$当且仅当$a^k \equiv 1$，所以$a$和$a^{-1}$的阶相同。设$a$的阶为奇数$d$。若$(-a)^m \equiv 1$，其中$m$是奇数，则$a^m \equiv -1$，所以$a^{2m} \equiv 1$和$d \mid 2m$，因此$d \mid m$和$a^m \equiv 1 \not\equiv -1$，矛盾。所以$m$是偶数，$a^m \equiv 1$和$d \mid m$，所以$2d \mid m$。并且$(-a)^{2d} = a^{2d} \equiv 1$。因此$-a$的阶是$2d$。
:::

::: solution exr:ord-fifth-powers
这里$\varphi(11) = 10$。对于$k = 5$，$d = 5$和$3^{10/5} = 9 \not\equiv 1$，所以无解。对于$k = 3$，$d = 1$，所以恰好有一个解。因为$3 \cdot 7 = 21 \equiv 1 \pmod{10}$，$x = 3^7$成立：$(3^7)^3 = 3^{21} = (3^{10})^2 \cdot 3 \equiv 3$。由于$3^5 = 243 \equiv 1$，$x \equiv 3^7 \equiv 9$，并且$9^3 = 729 \equiv 3$。单位的五次方属于$10/5 = 2$个类：1 和 10。
:::

::: solution exr:ord-fermat-primes
$p - 1 = 2^{2^m}$的唯一素因子是 2。由@prop:ord-test可知，$g$是原根当且仅当$g^{(p-1)/2} \not\equiv 1$。由@thm:ord-power-residue，取$k = 2$，可知$g$是平方当且仅当$g^{(p-1)/2} \equiv 1$。因此原根就是非平方数，共有$\varphi(p - 1) = (p - 1)/2$个。模 17，$3^8 \equiv -1$，所以 3 是原根。
:::

::: solution exr:ord-order-crt
由于$\gcd(m, n) = 1$，$a^e \equiv 1 \pmod{mn}$当且仅当$a^e \equiv 1$模$m$且模$n$，即两个阶都能整除$e$，这由@prop:ord-divides得出。这样的最小$e$是它们的最小公倍数。所以$\operatorname{ord}_{91}(2) = \operatorname{lcm}(3, 12) = 12$和$\operatorname{ord}_{143}(3) = \operatorname{lcm}(5, 3) = 15$。
:::

::: solution exr:ord-safe-prime
$\varphi(q) = 2p$，所以每个阶是 1、2、$p$或$2p$。阶为 1 意味着$a = 1$。阶为 2 意味着$a^2 \equiv 1$。由@thm:zn-lagrange可知，$x^2 - 1$只有根$\pm 1$，所以$a \equiv -1$。若$a$的阶是$p$，则$(-a)^p = -a^p \equiv -1$和$(-a)^2 = a^2 \not\equiv 1$，所以$-a$的阶是$2p$。若$a$的阶是$2p$，则$a^p \equiv -1$，因为它的平方是 1 且它不是 1，所以$(-a)^p \equiv 1$和$-a$的阶是$p$。对于$q = 23$，5 的阶是 22，而$-5 \equiv 18$的阶是 11。
:::

::: solution exr:ord-power-sums
设$g$是一个原根。单位$1, \dots, p - 1$是$g^0, \dots, g^{p-2}$，所以和是$\sum_{i=0}^{p-2} r^i$，其中$r = g^k$。若$(p - 1) \mid k$，则$r \equiv 1$，和是$p - 1 \equiv -1$。否则$r \not\equiv 1$，并且$(r - 1) \sum_{i=0}^{p-2} r^i = r^{p-1} - 1 \equiv 0$。由于$r - 1$是单位，和是$\equiv 0$。
:::

::: solution exr:ord-universal-exponent
1. 每个阶都整除 $\varphi(n)$，因此它们的最小公倍数也整除它。对于 $n \geq 3$，单位 $-1$ 的阶为 2，因此 $2 \mid \lambda_C(n)$。
2. 由@prop:ord-carmichael-formula，$\lambda_C(n)$是$\lambda_C(q)$在$n$的各素数幂$q$上的最小公倍数。所以$\lambda_C(n) \leq 2$当且仅当每个$\lambda_C(q) \leq 2$。在奇素数幂中，只有$q = 3$满足$\lambda_C(q) = p^{k-1}(p - 1) \leq 2$；在 2 的幂中，只有 2、4 和 8 满足。因此$\lambda_C(n) \leq 2$当且仅当$n \mid 24$，对 24 的因数$n \geq 3$，有$\lambda_C(n) = 2$。
:::

::: solution exr:ord-midy
1. 对于$0 < a < n$，当$(10^j - 1)a/n$是整数时，$a/n$的数字从第一位起以周期$j$循环。由于$\gcd(a, n) = 1$，这意味着$n \mid 10^j - 1$，如@prop:ord-decimal-period所示。给$a/n$加上整数不会改变它的小数部分。所以周期是$\operatorname{ord}_n(10)$。对于$1/49$，是 42；对于$1/77$，是$\operatorname{lcm}(6, 2) = 6$。
2. $(10^k)^2 \equiv 1$并且$10^k \not\equiv 1$，所以由@thm:zn-lagrange得$10^k \equiv -1$。写成$10^k = pt - 1$。则$10^k/p$的小数部分是$1 - 1/p$。设这个块是$H \cdot 10^k + L$，两半分别是$H$和$L$。$10^k/p$的小数点后的数字是$1/p$移动$k$位所得，所以它的小数部分是$(L \cdot 10^k + H)/(10^{2k} - 1)$。现在$1/p = (H \cdot 10^k + L)/(10^{2k} - 1)$，并且$1/p$与$10^k/p$的小数部分之和为 1。所以$(H + L)(10^k + 1) = 10^{2k} - 1$，并且$H + L = 10^k - 1$。
:::

::: hint exr:ord-hooley
小于 1000 的素数的乘积约为$0.37400$，完整的乘积是$0.3739558\ldots$，接近实际计数。对于素数$p$，2 不是原根当且仅当对某个素数$q \mid p - 1$有$2^{(p-1)/q} \equiv 1$，即由@thm:ord-power-residue可知，2 是$q$次幂剩余。启发式地，占素数比例为分数$1/(q - 1)$的素数满足$q \mid p - 1$，其中 2 是$q$次幂的比例为分数$1/q$。如果这些事件对不同的$q$相互独立，那么以 2 为原根的素数比例为$A$。霍利的work表明，在该假设下，这个猜测的误差很小。
:::

::: hint exr:ord-heath-brown
1. 数 2、3 和 5 是质数，且它们都不是 $-1$ 或平方数。至多有两个质数不满足该猜想，因此这三个数中有一个满足该猜想。
2. 由@thm:ord-power-residue与$k = 2$可知，一个单位是平方当且仅当其指数为偶数。若$\operatorname{ind}(a)$和$\operatorname{ind}(b)$均为奇数，则$\operatorname{ind}(ab) \equiv \operatorname{ind}(a) + \operatorname{ind}(b)$在偶数$p - 1$模下为偶数。平方不是原根，因此若$a$和$b$是原根，则$ab$不是。
:::

::: hint exr:ord-diffie-hellman-paper
收到$A$后，听者先计算$a = \operatorname{ind}_g(A)$，再计算密钥$B^a$。取$p = 101$和$g = 2$，得到$A = 2^{37} \bmod 101 = 55$和$B = 2^{58} \bmod 101 = 47$，而且$47^{37}$和$55^{58}$都同余于$\equiv 82$。
:::

::: solution exr:ord-least-roots-compute
从筛法得到的素数中筛出小于$10^5$的素数，再逐个对它们调用`PrimitiveRoot`。其中最大的最小原根是 44，它对应素数$p = 71761$。在小于$10^5$的 9591 个奇素数中，有 3603 个的最小原根为 2，占比为$0.3757$，接近阿廷（Artin）常数$0.3739558$。除去 2 和 5 以外，数字 10 成为原根的素数占比为$0.3772$。
:::
