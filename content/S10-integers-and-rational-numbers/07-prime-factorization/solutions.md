---
title: 答案与解法
---

::: answer chk:prm-primes-again
1. 满足$p \times p \le 143$的质数是 2、3、5、7 和 11，因为$13 \times 13 = 169$。而$143 = 11 \times 13$，所以 143 不是质数。
2. 是的。试一试 2、3、5、7 和 11，因为$11 \times 11 = 121$和$13 \times 13 = 169$。它们都不整除 127。
3. 7之后的下一个质数是11，且$11 \times 11 = 121$大于100。因此根据@prop:prm-test，从11起的质数都不需要考虑。
4. 51、55 和 57。（51 $= 3 \times 17$，55 $= 5 \times 11$，57 $= 3 \times 19$。）
:::

::: answer chk:prm-factor-trees
1. 例如，$72 = 8 \times 9$，$8 = 2 \times 4$，$4 = 2 \times 2$，$9 = 3 \times 3$。所以 $72 = 2^3 \times 3^2$。
2. $210 = 2 \times 3 \times 5 \times 7$ 和 $243 = 3^5$。
3. $8 \times 25 = 200$.
4. 末尾的 9 不是质数。把它分解：$9 = 3 \times 3$。所以$90 = 2 \times 3^2 \times 5$。
:::

::: answer chk:prm-only-one-way
1. 例如，$180 = 10 \times 18 = (2 \times 5) \times (2 \times 3 \times 3)$和$180 = 4 \times 45 = (2 \times 2) \times (3 \times 3 \times 5)$。两者都得到$2^2 \times 3^2 \times 5$。
2. 不对。第二个数含有质因数7，而第一个数没有。由@thm:prm-fundamental知，两个相等的数有相同的质因数。
3. 14 $= 2 \times 7$整除它，因为因数分解中有2和7。21 $= 3 \times 7$不能整除它，因为因数分解中没有3。
4. 16 不是“世界”中的质数，因为$16 = 4 \times 4$。28 也不是，因为$28 = 4 \times 7$。
:::

::: answer chk:prm-using-the-factorization
1. 1、2、4、7、14 和 28。
2. $(4 + 1) \times (3 + 1) = 20$.
3. 是的，指数6和2都是偶数。这个数是$2^3 \times 5 = 40$的平方，而$40 \times 40 = 1600$。
4. 2 和 5 的指数都是奇数。乘以$2 \times 5 = 10$，得到$2^2 \times 3^2 \times 5^2 = 900 = 30 \times 30$。
:::

::: solution exr:prm-test-list
57 $= 3 \times 19$、87 $= 3 \times 29$ 和 119 $= 7 \times 17$ 是合数。59、89 和 131 是质数：不超过 7 的质数都不能整除 59 或 89，不超过 11 的质数都不能整除 131。
:::

::: solution exr:prm-which-primes
1. 2、3、5 和 7，因为 $7 \times 7 = 49$和 $11 \times 11 = 121$。
2. 2、3、5、7 和 11，因为 $11 \times 11 = 121$和$13 \times 13 = 169$。
3. 2、3、5、7、11、13、17 和 19，因为 $19 \times 19 = 361$ 和 $23 \times 23 = 529$。
:::

::: solution exr:prm-trees
1. $48 = 6 \times 8 = (2 \times 3) \times (2 \times 2 \times 2) = 2^4 \times 3$.
2. $75 = 3 \times 25 = 3 \times 5^2$.
3. $98 = 2 \times 49 = 2 \times 7^2$.
:::

::: solution exr:prm-ladder
1. $252 \div 2 = 126$, $126 \div 2 = 63$, $63 \div 3 = 21$, $21 \div 3 = 7$。所以 $252 = 2^2 \times 3^2 \times 7$。
2. $990 \div 2 = 495$, $495 \div 3 = 165$, $165 \div 3 = 55$, $55 \div 5 = 11$。所以 $990 = 2 \times 3^2 \times 5 \times 11$。
:::

::: solution exr:prm-back
1. 60.
2. 54.
3. 315.
4. 400.
:::

::: solution exr:prm-powers
1. $2^2 \times 3^3 \times 5$.
2. $5^3 \times 7^2$.
:::

::: solution exr:prm-sieve
2、3、5、7、11 和 13 的倍数。下一个质数是 17，且 $17 \times 17 = 289$大于 200。不超过 200 的合数有一个质因数 $p$，满足 $p \times p \le 200$，根据 @prop:prm-test的证明，因此已被划去。
:::

::: solution exr:prm-two-trees
$120 = 10 \times 12 = (2 \times 5) \times (2 \times 2 \times 3)$和$120 = 2 \times 60 = 2 \times (2 \times 30) = 2 \times 2 \times (2 \times 15) = 2 \times 2 \times 2 \times 3 \times 5$。两棵树末端的质数都是 2、2、2、3 和 5，所以$120 = 2^3 \times 3 \times 5$。
:::

::: solution exr:prm-divides
$8 = 2^3$、$25 = 5^2$、$12 = 2^2 \times 3$和$50 = 2 \times 5^2$都能整除$n$。$9 = 3^2$不能整除，因为$n$中只有一个因数3。$16 = 2^4$不能整除，因为$n$中只有三个因数2。
:::

::: solution exr:prm-count
1. $5 + 1 = 6$.
2. $3 \times 3 = 9$.
3. $2 \times 2 \times 2 \times 2 = 16$.
4. $100 = 2^2 \times 5^2$，所以 $3 \times 3 = 9$。
:::

::: solution exr:prm-squares
1. 是平方数：$m = 2^2 \times 3 = 12$。
2. 不是完全平方数：指数是奇数。
3. $196 = 2^2 \times 7^2$是平方数：$m = 2 \times 7 = 14$。
4. $252 = 2^2 \times 3^2 \times 7$不是平方数：7的指数是1。
:::

::: solution exr:prm-make-square
1. $12 = 2^2 \times 3$：乘以3，得到$36$。
2. $45 = 3^2 \times 5$：乘以5，得到$225$。
3. $360 = 2^3 \times 3^2 \times 5$：乘以$2 \times 5 = 10$，得到$3600 = 60 \times 60$。
:::

::: solution exr:prm-chairs
$96 = 2^5 \times 3$有$6 \times 2 = 12$个因数。1 行和 96 行不行，因为这两者都会破坏条件。因此，可能的行数有 10 种：2、3、4、6、8、12、16、24、32和48。
:::

::: solution exr:prm-world
1. $22 = 3 \times 7 + 1$ 和 $55 = 3 \times 18 + 1$。
2. 大于1且小于55的“世界”中的数是：4，7，10，13，16，19，22，25，28，31，34，37，40，43，46，49 和 52。其中任何两个数相乘都不等于4，10，22 或 55。例如，55 的大于 1 的因数只有 5、11 和 55，而 5 和 11 都不在这个“世界”中。
3. $220 = 10 \times 22 = 4 \times 55$，且220在这个“世界”中，因为$220 = 3 \times 73 + 1$。
:::

::: solution exr:prm-six
只有$6k + 1$和$6k + 5$。数$6k$、$6k + 2$和$6k + 4$是偶数，所以它们是2或合数。数$6k + 3 = 3 \times (2k + 1)$是3的倍数，所以它是3或合数。
:::

::: solution exr:prm-errors
1. $51 = 3 \times 17$，所以 51 是合数。
2. 9 不是质数。它的质因数分解是 $2^2 \times 3^2$。
3. 指数是3和1，所以个数是$(3 + 1) \times (1 + 1) = 8$。
4. 质数必须大于1。数1只有一个因数，所以它不是质数。
:::

::: solution exr:prm-odd-divisors
$360 = 2^3 \times 3^2 \times 5$。奇因数不含因数2，所以它整除$3^2 \times 5 = 45$。奇因数是 1、3、5、9、15 和 45。
:::

::: hint exr:prm-endless
在第 1 部分中，质数 2、3、5 和 7 中的每一个都整除这个积，所以它们分别除“积加 1”时，余数都是 1。在第 2 部分中，使用@prop:prm-prime-divisor。
:::

::: solution exr:prm-endless
1. $2 \times 3 \times 5 \times 7 + 1 = 211$。2、3、5 和 7 中的每一个都整除 210，所以它们分别除 211 时，余数都是 1。
2. 将列表中的所有质数相乘，再加 1。把这个结果记作$N$。如同第 1 部分所述，列表中的任何质数都不能整除$N$。但$N$大于 1，因此由@prop:prm-prime-divisor可知它有一个质因数。这个质因数不在列表中。
3. 不对。理由中并没有说$N$是质数。它说的是$N$有一个不在列表中的质因数。这里的质数59和509都不在列表2、3、5、7、11、13之中。
:::

::: hint exr:prm-twelve
把 12 写成大于 1 的数的乘积，所有方式有：12，$6 \times 2$，$4 \times 3$和$3 \times 2 \times 2$。每种方式都给出一种因式分解形式，例如$p^2 \times q \times r$。
:::

::: solution exr:prm-twelve
由@prop:prm-count可知，各指数加一的数相乘必须等于12。可能的组合有12、$6 \times 2$、$4 \times 3$和$3 \times 2 \times 2$。因此，该数的形式是$p^{11}$、$p^5 \times q$、$p^3 \times q^2$或$p^2 \times q \times r$之一。每种形式中最小的数，会把最大的指数放在最小的质数上：$2^{11} = 2048$、$2^5 \times 3 = 96$、$2^3 \times 3^2 = 72$和$2^2 \times 3 \times 5 = 60$。其中最小的是 60。所有有 12 个因数的数都具有这些形式之一，所以小于 60 的数没有 12 个因数。
:::

::: hint exr:prm-odd-count
$(a + 1) \times (b + 1) \times \dots$何时为奇数？对于这些配对：一个因数什么时候与它的搭档相同？
:::

::: solution exr:prm-odd-count
平方数，而且只有平方数。第一种理由：因数的个数是$a + 1$这样的数相乘的结果，每个指数对应一个因数$a$。这个乘积是奇数，当且仅当每个因数$a + 1$都是奇数，也就是每个指数都是偶数。由@prop:prm-square可知，这意味着这个数是平方数。第二种理由：$n$的因数成对出现，为$d$和$n \div d$。每一对都是两个不同的因数，除非$d \times d = n$。因此，因数个数是奇数，当且仅当$n$是平方数。数1只有一个因数，它也是平方数。
:::
