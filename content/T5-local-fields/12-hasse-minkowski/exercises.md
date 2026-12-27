---
title: 练习
---

::: exercise exr:lhmk-two-conics {level=1}
对每个方程判断它是否有一个非$0$的有理数解。找出一个解，或指出在哪个质数处不存在解。

1. $3x^2 + 7y^2 = 19z^2$
2. $5x^2 + 11y^2 = 21z^2$
:::

::: exercise exr:lhmk-bad-places {level=1}
找出$x^2 + y^2 = 21z^2$不存在零点的所有位置。
:::

::: exercise exr:lhmk-small-squares {level=1}
将$11$、$14$和$19$表示为三个整数平方的和，将$7$表示为四个整数平方的和。在$100$与$120$之间的数中，哪些数不能表示为三个整数平方的和？
:::

::: exercise exr:lhmk-only-real {level=1}
给出$\mathbb{Q}$上秩$4$的形式，它在每个$\mathbb{Q}_p$中都有零点，而在$\mathbb{R}$中没有零点。秩$3$时可能吗？
:::

::: exercise exr:lhmk-three-five {level=2}
1. 在所有位写出$(3, 5)_v$和$(3, 7)_v$的符号，写成勒让德符号或$2$处的符号。
2. 仅使用乘积公式从$\left(\frac53\right)$求出$\left(\frac35\right)$，从$\left(\frac73\right)$求出$\left(\frac37\right)$。
:::

::: exercise exr:lhmk-primes-two-squares {level=2}
1. 对于哪些素数$p$，形式$x^2 + 2y^2$有$x, y \in \mathbb{Q}$？
2. 证明这些素数可写成此形式（$x, y \in \mathbb{Z}$）。
:::

::: exercise exr:lhmk-given-bad {level=2}
对每个集合，找形式$\langle a, b, -1 \rangle$，使其恰好在集合中的位无零点。

1. $\{3, 5\}$
2. $\{3, \infty\}$
3. $\{3, 5, 7, \infty\}$
:::

::: exercise exr:lhmk-all-points {level=2}
从$5x^2 + 7y^2 = 13z^2$的解$(1, 4, 3)$开始。

1. 证明这些三元组
$$ \bigl( 7u^2 - 56uw - 5w^2,\ \ 20w^2 - 10uw - 28u^2,\ \ 3(7u^2 + 5w^2) \bigr) , \qquad (u, w) \in \mathbb{Z}^2 , \ (u, w) \neq (0, 0) , $$
都是解，且每个不同于$0$的解都是其中一个解的有理倍数。
2. 哪个解对应$(u, w) = (1, -1)$？
:::

::: exercise exr:lhmk-scaled-sum {level=2}
1. 证明$x^2 + y^2$与$2x^2 + 2y^2$在$\mathbb{Q}$上等价，而$x^2 + y^2$与$3x^2 + 3y^2$不等价。
2. 在什么$a \in \mathbb{Q}^\times$下，$x^2 + y^2$和$ax^2 + ay^2$在$\mathbb{Q}$上等价？
:::

::: exercise exr:lhmk-four-rational {level=2}
利用该定理证明：每个正有理数都是四个有理数的平方和。哪些位需要论证？
:::

::: exercise exr:lhmk-repair {level=3}
形式$Q = x^2 + 3y^2$不满足条件@eq:lhmk-near。

1. 对哪些$x \in \mathbb{Q}^2$，不存在满足$Q(x - y) < 1$的$y \in \mathbb{Z}^2$？
2. 设$a$、$b$为奇数且$a^2 + 3b^2 = 4n$。证明$n$在$\mathbb{Z}$上可由$Q$表示。提示：$1 = Q\left(\frac12, \frac12\right)$，且这类形式可相乘。
3. 由此推出：能被$Q$在$\mathbb{Q}$上表示的整数也能在$\mathbb{Z}$上被表示。这些素数是什么？
:::

::: exercise exr:lhmk-two-z-squared {level=3}
证明整数$n \geq 1$有形式$x^2 + y^2 + 2z^2$（$x, y, z \in \mathbb{Z}$），当且仅当$n$没有形式$4^a(16b + 14)$（$a, b \geq 0$）。提示：观察$2n$。
:::

::: exercise exr:lhmk-definite-two-primes {level=3}
设$p$和$q$是不同的质数。

1. 证明$\mathbb{Q}$上秩$3$的正定形式不可能恰好在两个素数处无零点。
2. 证明存在$\mathbb{Q}$上秩$4$的正定形式，它在$\mathbb{Q}_p$、$\mathbb{Q}_q$处无零点，而对每个其他素数$\ell$，在$\mathbb{Q}_\ell$中都有零点。
3. 第2问的判别式能是$1$吗？
:::

::: exercise exr:lhmk-three-factors {level=3}
设$p$为一个满足$p \equiv 1 \pmod 8$的素数，设$q$为一个满足$\left(\frac qp\right) = 1$的素数。设$f = (x^2 - p)(x^2 - q)(x^2 - pq)$。

1. 证明$f$在$\mathbb{R}$和每个$\mathbb{Q}_\ell$（$\ell$为素数）中都有零点，而在$\mathbb{Q}$中无零点。找最小例子。
2. 这与@thm:lhmk-hasse-minkowski中$n = 2$的情形矛盾吗？
:::

::: exercise exr:lhmk-other-primes {level=3}
设$q$为素数，且$q \equiv 1 \pmod{16}$。我们考察$2y^2 = x^4 - qz^4$。

1. 证明该方程在$\mathbb{R}$和每个$\mathbb{Q}_p$中都有$0$以外的解。
2. 证明：若$2$不是模$q$的四次方，则$\mathbb{Q}$无解。对$q = 97$检验此条件。
3. 对于$q = 113$，数$2$是模$q$的四次方数。求一个整数解。
:::

::: exercise exr:lhmk-rank-four-again {level=4 source=serre1973}
设$K$是一个特征不同于$2$的域，设$Q$是定义在$K$上的秩为$4$的非退化型，设$d \in K^\times$为其判别式的一个代表。

1. 设$d$为平方。证明$Q$是各向同性的，当且仅当$Q$在给定的$3$维非退化子空间上的限制是各向同性的。
2. 设$d$不是平方。证明$Q$在$K$上是各向同性的，当且仅当它在$L = K(\sqrt d)$上是各向同性的。提示：把$L$中的零点写成$u + \sqrt d\,w$，其中$u, w \in K^4$，并考察以$(u, w)$为基的平面的判别式。
3. 假设@thm:lhmk-global-fields在每个域$\mathbb{Q}(\sqrt d)$及$\mathbb{Q}$上关于秩$3$成立。推导出在秩$4$上关于@thm:lhmk-hasse-minkowski成立，且不依赖@thm:lhmk-given-symbols。
:::

::: exercise exr:lhmk-compute-share {level=2 compute=true}
考虑形式$\langle a, b, c \rangle$，其整数系数$a, b, c \neq 0$的绝对值不超过$N$。对$N = 10$、$25$、$50$，这些形式中有多大比例有有理零点？解释比例为何变小。
:::

::: exercise exr:lhmk-lean {level=2 lean=true}
在 Lean 中证明$x^2 + y^2 = 3z^2$的整数解只有$0$。用模$3$的剩余类和对$\lvert z \rvert$的归纳法。为什么此时也不存在有理解？
:::

::: lean exr:lhmk-lean
:::

## 谈谈它

1. *局部答案的代价是什么？* 对含很多变量的方程，比较寻找有理零点与检验局部条件的工作量。@alg:lhmk-decide的哪一部分在大数值时很慢？从秩$5$开始，这部分会怎样变化？
2. *一条定律的两种形式。* 比较互反律及其补充与乘积公式。你更愿证明、使用还是记住哪一个？不按情形写出的公式掩盖了什么？
3. *失败作为来源。* 该原理对$2y^2 = x^4 - 17z^4$不成立。这是坏消息吗？讨论失败如何引出一个能衡量这种失败的新对象。
4. *讲一讲。* 找一位了解余数、但不了解$p$-进数的人，用五分钟说明为什么$x^2 + y^2 = 3z^2$除$0$外没有其他解。然后解释为什么同样的方法不能用于 Lind 和 Reichardt 的方程。
5. *一个小项目。* 编写一个程序，用达文波特与卡塞尔引理把$x^2 + y^2 + z^2 = n$的有理数解转化为整数解。从分母很大的随机有理数解开始，画出分母变小的速度。
