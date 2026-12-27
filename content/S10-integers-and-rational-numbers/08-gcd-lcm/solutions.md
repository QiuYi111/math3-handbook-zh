---
title: 答案与解法
---

::: answer chk:gcl-common-divisors
1. 24 和 36 的公因数是 1、2、3、4、6 和 12。所以 $\gcd(24, 36) = 12$。
2. 14 和 25 互质：它们的唯一公因数是 1。14 和 21 不互质，因为 7 同时整除它们。
3. $\tfrac{24}{36} = \tfrac{2}{3}$，分子分母同除以 12。$\tfrac{45}{60} = \tfrac{3}{4}$，分子分母同除以 15。
4. $\gcd(20, 30) = 10$，因此最大的方块边长为10。
:::

::: answer chk:gcl-common-multiples
1. 24、48 和 72。所以 $\operatorname{lcm}(6, 8) = 24$。
2. $\operatorname{lcm}(9, 12) = 36$和$\operatorname{lcm}(7, 9) = 63$。
3. $\operatorname{lcm}(8, 12) = 24$，所以 $\tfrac{3}{8} + \tfrac{5}{12} = \tfrac{9}{24} + \tfrac{10}{24} = \tfrac{19}{24}$。
4. $\operatorname{lcm}(10, 15) = 30$，所以30秒后。
:::

::: answer chk:gcl-with-prime-factors
1. 最大公约数是$2 \times 3^2 = 18$。最小公倍数是$2^3 \times 3^3 \times 5 = 1080$。
2. $90 = 2 \times 3^2 \times 5$，$84 = 2^2 \times 3 \times 7$。所以$\gcd(90, 84) = 2 \times 3 = 6$，$\operatorname{lcm}(90, 84) = 2^2 \times 3^2 \times 5 \times 7 = 1260$。
3. $\operatorname{lcm}(a, b) = 960 \div 4 = 240$.
4. 一个公因数必须同时整除两个数，所以对每个质因数，它取它的次数不能超过两个数各自所含的次数。指数较小的那个，是两者都允许的最大次数。
:::

::: answer chk:gcl-euclids-method
1. $\gcd(45, 27) = \gcd(18, 27) = \gcd(18, 9) = \gcd(9, 9) = 9$.
2. $252 = 1 \times 198 + 54$，$198 = 3 \times 54 + 36$，$54 = 1 \times 36 + 18$，$36 = 2 \times 18 + 0$。所以$\gcd(252, 198) = 18$。
3. $323 = 1 \times 221 + 102$，$221 = 2 \times 102 + 17$，$102 = 6 \times 17 + 0$。最大公约数是 17，所以它们不互质。
4. 由@prop:gcl-subtract可知，数对$a, b$和$a - b, b$的公因数完全相同。所以它们的最大公因数相等。
:::

::: solution exr:gcl-lists
1. 1、2、4 和 8。最大公因数是 8。
2. 1 和 5。最大公约数是 5。
3. 只有 1。最大公因数是 1。
:::

::: solution exr:gcl-coprime
1. 互质。
2. 不互质：3 能同时整除两个数。
3. 不互质：$51 = 3 \times 17$。
4. 互质：$25 = 5^2$和$36 = 2^2 \times 3^2$没有公共的质因数。
:::

::: solution exr:gcl-simplify
1. $\tfrac{3}{4}$，分子分母同除以 6。
2. $\tfrac{5}{7}$，分子分母同除以 7。
3. $\tfrac{2}{3}$，分子分母同除以 24。
:::

::: solution exr:gcl-multiples
1. 15.
2. 18.
3. 30.
4. 16.
:::

::: solution exr:gcl-add
1. $\operatorname{lcm}(6, 8) = 24$: $\tfrac{4}{24} + \tfrac{9}{24} = \tfrac{13}{24}$.
2. $\operatorname{lcm}(6, 10) = 30$: $\tfrac{25}{30} - \tfrac{9}{30} = \tfrac{16}{30} = \tfrac{8}{15}$.
:::

::: solution exr:gcl-primes
$\gcd(a, b) = 2^2 \times 3 \times 5 = 60$，$\operatorname{lcm}(a, b) = 2^3 \times 3^3 \times 5^2 = 5400$。验证：$a = 600$，$b = 540$，$60 \times 5400 = 324{,}000 = 600 \times 540$。
:::

::: solution exr:gcl-subtract
$\gcd(56, 21) = \gcd(35, 21) = \gcd(14, 21) = \gcd(14, 7) = \gcd(7, 7) = 7$.
:::

::: solution exr:gcl-tiles
$360 = 2^3 \times 3^2 \times 5$和$504 = 2^3 \times 3^2 \times 7$，所以$\gcd(360, 504) = 2^3 \times 3^2 = 72$。最大的瓷砖边长为72厘米。共有$5 \times 7 = 35$块瓷砖，因为$360 \div 72 = 5$和$504 \div 72 = 7$。
:::

::: solution exr:gcl-bags
袋数必须整除48和60。最大的这样的数是$\gcd(48, 60) = 12$。每袋有$48 \div 12 = 4$支铅笔和$60 \div 12 = 5$块橡皮。
:::

::: solution exr:gcl-gears
标记再次重合时，经过的齿数是12和18的公倍数。最小的是$\operatorname{lcm}(12, 18) = 36$齿。因此，小齿轮转了$36 \div 12 = 3$圈，大齿轮转了$36 \div 18 = 2$圈。
:::

::: solution exr:gcl-lights
$6 = 2 \times 3$、$8 = 2^3$和$10 = 2 \times 5$。最小公倍数取较大的指数：$2^3 \times 3 \times 5 = 120$。所以经过120秒。
:::

::: solution exr:gcl-product
由@prop:gcl-product，$36 \times b = 6 \times 180 = 1080$，可知$b = 1080 \div 36 = 30$。验证：$36 = 2^2 \times 3^2$和$30 = 2 \times 3 \times 5$，故最大公约数是$2 \times 3 = 6$，最小公倍数是$2^2 \times 3^2 \times 5 = 180$。
:::

::: solution exr:gcl-euclid
1. $1001 = 6 \times 165 + 11$，$165 = 15 \times 11 + 0$。所以最大公约数是 11。
2. $299 = 1 \times 247 + 52$，$247 = 4 \times 52 + 39$，$52 = 1 \times 39 + 13$，$39 = 3 \times 13 + 0$。所以最大公约数是 13。
:::

::: solution exr:gcl-hard-fraction
$391 = 1 \times 323 + 68$，$323 = 4 \times 68 + 51$，$68 = 1 \times 51 + 17$，$51 = 3 \times 17 + 0$。所以$\gcd(323, 391) = 17$。接着$323 \div 17 = 19$，$391 \div 17 = 23$，所以这个分数是$\tfrac{19}{23}$。
:::

::: solution exr:gcl-true-false
1. 对。一个数的因数不会比它本身大。
2. 错误。$\operatorname{lcm}(4, 6) = 12$，但$4 \times 6 = 24$。
3. 对。2 同时整除它们，因此它们的最大公因数至少为 2。
4. 错误。两个质数 5 和 5 相等，且$\gcd(5, 5) = 5$。两个不同的质数总是互质。
:::

::: solution exr:gcl-consecutive
由@prop:gcl-subtract，$\gcd(n + 1, n) = \gcd(1, n) = 1$。所以$n$和$n + 1$互质。例如，$\gcd(21, 20) = \gcd(1, 20) = 1$。互质的两个数，最大公约数是 1，所以由@prop:gcl-product得$\operatorname{lcm}(20, 21) = 20 \times 21 = 420$。
:::

::: solution exr:gcl-errors
1. 最大公约数取较小的指数：$\gcd(12, 18) = 2 \times 3 = 6$。这个数是 36，也就是最小公倍数。
2. 40 是一个公倍数，但不是最小的：$\operatorname{lcm}(4, 10) = 20$。
3. 最大公约数是最后一个非零的余数：$\gcd(30, 12) = 6$。
:::

::: hint exr:gcl-golden
剪下能放入的最大正方形，观察剩下的矩形。写出每个新矩形的边长。
:::

::: solution exr:gcl-golden
1. 从边长 13 和 8 的矩形中，剪下一个边长为 8 的正方形。剩下的是长 5、宽 8 的矩形。接着剪出的正方形边长依次是 5、3、2、1 和 1。边长依次是：8、5、3、2、1、1。
2. 每切一次，就把边长对$a, b$换成$a - b, b$，由@prop:gcl-subtract可知最大公约数不变。当剩下的部分是边长为$s$的正方形时，过程停止。这个正方形两边的最大公约数是$\gcd(s, s) = s$。所以原来的两条边的最大公约数是$s$。
3. 边长依次是 13、8、5、3、2、1 和 1。它们正是说明中框图里数列 1、1、2、3、5、8、13 的倒序。每一条边都等于后面两条边的和。
:::

::: hint exr:gcl-three
看这三个数中质因数 2 的指数，它们分别是 1、2 和 1。哪个指数属于最大公约数，哪个属于最小公倍数？
:::

::: solution exr:gcl-three
不对。对于 2、4 和 6，$\gcd(2, 4, 6) = 2$和$\operatorname{lcm}(2, 4, 6) = 12$。它们的乘积是 24，但$2 \times 4 \times 6 = 48$。用指数表示：gcd 取每个质因数的三个指数中的最小值，lcm 取最大值。中间的指数会丢失。对于 2，指数分别是 1、2 和 1：gcd 取 1，lcm 取 2，两者相加为 3，但乘积有$1 + 2 + 1 = 4$。@prop:gcl-product的规则适用于两个数，因为两个指数中较小的与较大的之和等于它们的和。
:::

::: hint exr:gcl-big-lcm
使用@prop:gcl-product：$\operatorname{lcm}(a, b) = (a \times b) \div \gcd(a, b)$。用欧几里得方法求最大公约数。
:::

::: solution exr:gcl-big-lcm
依照欧几里得的方法，$\gcd(391, 493) = 17$，如@ex:gcl-method-euclid所示。由@prop:gcl-product得$\operatorname{lcm}(391, 493) = (391 \times 493) \div 17$。先做除法，使数小一些：$391 \div 17 = 23$，所以最小公倍数是$23 \times 493 = 11{,}339$。验证：$11{,}339 = 391 \times 29$，且$493 = 17 \times 29$。
:::
