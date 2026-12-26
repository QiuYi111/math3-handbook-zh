---
title: 答案与解法
---

::: answer chk:prime-rectangles
1. $1 \times 10$和$2 \times 5$。10的因数是1、2、5和10。
2. 5和11是质数。$4 = 2 \times 2$和$9 = 3 \times 3$是合数。
3. 质数正好有两个因数。1只有一个因数，就是1本身。
:::

::: answer chk:prime-test
1. $23 \div 2$、$23 \div 3$和$23 \div 4$都留下余数，而$5 \times 5 = 25$大于23。所以23是质数。
2. $51 \div 3 = 17$没有余数，所以$51 = 3 \times 17$是合数。
3. 74是偶数而且大于2，所以$74 = 2 \times 37$是合数。
:::

::: answer chk:prime-sieve
1. 31、37、41、43和47。
2. 不是。$77 = 7 \times 11$。7的倍数那一步会把它划掉。
3. 不是。所以筛法没有把它划掉，97是质数。
:::

::: answer chk:prime-break
1. $18 = 2 \times 9 = 2 \times 3 \times 3$.
2. $100 = 10 \times 10 = 2 \times 2 \times 5 \times 5$.
3. 不是，因为6和8不是质数。$6 = 2 \times 3$和$8 = 2 \times 2 \times 2$，所以$48 = 2 \times 2 \times 2 \times 2 \times 3$。
:::

::: answer chk:prime-game
1. 14 和 41。只有 41 是质数，因为$14 = 2 \times 7$。
2. 例如2和2（只有22），还有2和5（25和52）。还有4和4、5和5、6和6，以及1和5（15和$51 = 3 \times 17$）。
:::

::: solution exr:prime-rect-list
8：$1 \times 8$和$2 \times 4$；因数是1、2、4和8。14：$1 \times 14$和$2 \times 7$；因数是1、2、7和14。16：$1 \times 16$、$2 \times 8$和$4 \times 4$；因数是1、2、4、8和16。
:::

::: solution exr:prime-factors-list
2：1和2。17：1和17。29：1和29。21：1、3、7和21。所以2、17和29是质数，21不是，因为$21 = 3 \times 7$。
:::

::: solution exr:prime-or-not
11、19 和 31 是质数。6、25 和 27 是合数：$6 = 2 \times 3$、$25 = 5 \times 5$、$27 = 3 \times 9$。
:::

::: solution exr:prime-sieve-read
从1到10：有4个质数，是2、3、5和7。从41到50：有3个，是41、43和47。从91到100：有1个，是97。
:::

::: solution exr:prime-fill
(a) $18 = 2 \times 9$和$9 = 3 \times 3$，所以$18 = 2 \times 3 \times 3$。(b) $45 = 5 \times 9$和$9 = 3 \times 3$，所以$45 = 3 \times 3 \times 5$。(c) 每个十是$2 \times 5$，所以$100 = 2 \times 2 \times 5 \times 5$。
:::

::: solution exr:prime-test-numbers
37：2、3、4、5和6都留下余数，而$7 \times 7 = 49$大于37，所以37是质数。39：$39 = 3 \times 13$，是合数。49：$49 = 7 \times 7$，是合数。53：2、3、4、5、6和7都留下余数，而$8 \times 8 = 64$大于53，所以53是质数。
:::

::: solution exr:prime-break-list
$12 = 2 \times 2 \times 3$. $30 = 2 \times 3 \times 5$. $45 = 3 \times 3 \times 5$. $64 = 2 \times 2 \times 2 \times 2 \times 2 \times 2$.
:::

::: solution exr:prime-riddle
20到30之间的质数是23和29。23的数字加起来是5，29的数字加起来是11。所以这个数是29。
:::

::: solution exr:prime-odd-composite
9、15、21、25、27、33、35、39、45和49。一共有十个。
:::

::: solution exr:prime-chairs
不是。23 是质数，所以它只能摆成 1 行 23 个。用 24 把椅子，她可以摆成 2 行 12 个、3 行 8 个或 4 行 6 个。她还可以把这些长方形转一转：摆成 6 行 4 个、8 行 3 个或 12 行 2 个。
:::

::: solution exr:prime-ends-in-1
例如$21 = 3 \times 7$、$51 = 3 \times 17$、$81 = 9 \times 9$和$91 = 7 \times 13$。
:::

::: solution exr:prime-gap-2
3和5、5和7、11和13、17和19、29和31、41和43。
:::

::: solution exr:prime-two-choices
只有掷出 1 和 3 这一种：13 和 31 都是质数。掷出其他每一对时，两个数里最多只有一个质数。例如，掷出 1 和 4，可以组成 14 和 41，只有 41 是质数。
:::

::: hint exr:prime-211
211 比 (a) 中的数多 1。211 除以 2，余数是多少？除以 3 呢？
:::

::: solution exr:prime-211
(a) $2 \times 3 \times 5 \times 7 = 210$。(b) 210 是 2 的倍数，也是 3、5 和 7 的倍数。210 之后，2 的下一个倍数是 212，3、5 和 7 的下一个倍数分别是 213、215 和 217。所以，比 210 多 1 的 211 不是它们中任何一个的倍数：每次除都余 1。(c) 再试 11 和 13：$211 = 11 \times 19 + 2$和$211 = 13 \times 16 + 3$。到 14 为止的其他数，比如 4、6、9 和 10，都是 2、3 或 5 的倍数，而 211 不是。接着$15 \times 15 = 225$大于 211，所以可以停下来了。因此 211 是质数。
:::

::: hint exr:prime-sums
对于 11，两个质数中必须有一个是偶数。哪个质数是偶数？
:::

::: solution exr:prime-sums
$4 = 2 + 2$、$6 = 3 + 3$、$8 = 3 + 5$、$10 = 5 + 5$、$12 = 5 + 7$、$14 = 7 + 7$、$16 = 5 + 11$、$18 = 7 + 11$、$20 = 7 + 13$。有些数不止一种写法，比如$10 = 3 + 7$。对于 11：两个奇数相加得偶数，所以两个质数中必须有一个是偶数。唯一的偶质数是 2，而$11 = 2 + 9$。但 9 不是质数。所以 11 不能写成两个质数的和。
:::

::: hint exr:prime-most-rectangles
数一数因数对。有很多小因数的数，比如2、3和4，可以试一试。
:::

::: solution exr:prime-most-rectangles
36 和 48，它们各有 5 个长方形。36：$1 \times 36$、$2 \times 18$、$3 \times 12$、$4 \times 9$和$6 \times 6$。48：$1 \times 48$、$2 \times 24$、$3 \times 16$、$4 \times 12$和$6 \times 8$。像 24、30、40 和 42 这样的数只能摆出 4 个长方形。
:::
