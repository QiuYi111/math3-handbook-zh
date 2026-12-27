---
title: 练习
---

::: exercise exr:gcl-lists {level=1}
列出公因数，并求最大公因数。

1. 16 和 24。
2. 20 和 45。
3. 14 和 15。
:::

::: exercise exr:gcl-coprime {level=1}
哪些数对互质？

1. 9 和 16。
2. 12 和 27。
3. 17 和 51。
4. 25 和 36。
:::

::: exercise exr:gcl-simplify {level=1}
把每个分数化成最简分数。

1. $\tfrac{18}{24}$.
2. $\tfrac{35}{49}$.
3. $\tfrac{48}{72}$.
:::

::: exercise exr:gcl-multiples {level=1}
求最小公倍数。

1. 3 和 5。
2. 6 和 9。
3. 10 和 15。
4. 8 和 16。
:::

::: exercise exr:gcl-add {level=1}
用最小公分母通分。

1. $\tfrac{1}{6} + \tfrac{3}{8}$.
2. $\tfrac{5}{6} - \tfrac{3}{10}$.
:::

::: exercise exr:gcl-primes {level=1}
设$a = 2^3 \times 3 \times 5^2$和$b = 2^2 \times 3^3 \times 5$。分别用质因数相乘的形式和数值形式求出$\gcd(a, b)$和$\operatorname{lcm}(a, b)$。
:::

::: exercise exr:gcl-subtract {level=1}
用减法，如同@prop:gcl-subtract所示，求$\gcd(56, 21)$。
:::

::: exercise exr:gcl-tiles {level=2}
一块地板长360厘米、宽504厘米。用同样大小的正方形地砖铺满，不切割。求地砖的最大边长，以及需要多少块这样的地砖。
:::

::: exercise exr:gcl-bags {level=2}
安娜有48支铅笔和60块橡皮。她把它们全部分装进袋子，每个袋子里的东西都一样。她最多能装多少个袋子？每个袋子里有什么？
:::

::: exercise exr:gcl-gears {level=2}
两个齿轮互相咬合。一个齿轮有12个齿，另一个齿轮有18个齿。每个齿轮的一个齿上各有一个记号，现在两个记号正好相碰。每个齿轮各转多少圈后，两个记号才会再次相碰？
:::

::: exercise exr:gcl-lights {level=2}
三盏灯分别每隔6秒、8秒和10秒闪一次。它们现在同时闪。经过多少秒它们会再次同时闪？
:::

::: exercise exr:gcl-product {level=2}
$a$和$b$的最大公约数是6，最小公倍数是180。其中一个数是36。求另一个数，并检验你的答案。
:::

::: exercise exr:gcl-euclid {level=2}
用带余除法的欧几里得方法。

1. $\gcd(1001, 165)$.
2. $\gcd(299, 247)$.
:::

::: exercise exr:gcl-hard-fraction {level=2}
把$\tfrac{323}{391}$化成最简分数。用欧几里得的方法求最大公约数。
:::

::: exercise exr:gcl-true-false {level=2}
真或假？给出理由或例子。

1. $\gcd(a, b)$永不会大于$a$和$b$中较小的那个数。
2. $\operatorname{lcm}(a, b)$总是$a \times b$。
3. 如果$a$和$b$都是偶数，它们就不互质。
4. 两个质数总是互质的。
:::

::: exercise exr:gcl-consecutive {level=2}
用@prop:gcl-subtract说明两个相邻的整数（例如20和21）总是互质的。$\operatorname{lcm}(20, 21)$是多少？
:::

::: exercise exr:gcl-errors {level=2}
每行有一个错误。找出错误并改正。

1. $\gcd(12, 18) = 2^2 \times 3^2 = 36$.
2. $\operatorname{lcm}(4, 10) = 40$.
3. 欧几里得的方法得出$30 = 2 \times 12 + 6$和$12 = 2 \times 6 + 0$，所以$\gcd(30, 12) = 0$。
:::

::: exercise exr:gcl-golden {level=3}
1. 用欧几里得的方法把一个长13、宽8的长方形切成正方形，如@fig:gcl-squares所示。列出各个正方形的边长。
2. 解释为什么最后一个小正方形的边长是$\gcd(13, 8)$。
3. 用同样的方法切一块长21、宽13的长方形。你发现正方形的边长有什么规律？
:::

::: exercise exr:gcl-three {level=3}
对于三个数，$\gcd(a, b, c)$是能整除这三个数的最大数，$\operatorname{lcm}(a, b, c)$是大于0且能同时被这三个数整除的最小数。一定有$\gcd(a, b, c) \times \operatorname{lcm}(a, b, c) = a \times b \times c$吗？用2、4和6来检验，并用指数来解释。
:::

::: exercise exr:gcl-big-lcm {level=3}
求 $\operatorname{lcm}(391, 493)$，无需列出倍数，也无需先进行质因数分解。
:::

## 讨论

- 在下面每个情境中，判断需要的是公因数还是公倍数：铺地砖、公交车同时发车、装有相同物品的袋子、齿轮。什么问题能帮你做出判断？
- 你最喜欢用哪种方法求$\gcd(a, b)$：列表、质因数分解，还是欧几里得的方法？对于大数，哪种方法最快？
- 用@fig:gcl-squares中的长方形，给同学讲清楚为什么$\gcd(a, b) = \gcd(a - b, b)$。
- 小项目：找一找你附近按固定时间发车的两条公交线路、两列火车，或两盏按固定时间亮的灯。找出它们同时出现的时刻，并用钟表验证一下。
