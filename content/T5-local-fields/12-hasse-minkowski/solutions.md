---
title: 答案与解法
---

## 自我检测

::: answer chk:lhmk-opening
1. 由$m = 1$得$s = -\frac{22}{12} = -\frac{11}6$及点$\left(-\frac13, -\frac43\right)$。忽略符号，这就是解$(1, 4, 3)$。
2. 位置为$\infty$、$2$、$3$、$5$和$11$。由下一节的乘积公式，其中一个可以不考虑。一个小解是$(1, 1, 1)$。
3. 设$(x, y, z, w)$是$\mathbb{Z}_2$中的本原零点。若$w$为奇数，则$15w^2 \equiv 7 \pmod 8$，而三个平方数之和不可能是模$8$的$7$。若$w$为偶数，则$4$整除$x^2 + y^2 + z^2$，所以$x$、$y$和$z$都是偶数。这就矛盾了。
:::

::: answer chk:lhmk-product-formula
1. 在$\infty$处，符号是$1$。在$2$处，$10 = 2 \cdot 5$且$21 \equiv 5 \pmod 8$，所以指数模$2$为$e(5)e(21) + o(21) = 0 + 1$，符号是$-1$。在$3$处是$\left(\frac{10}3\right) = 1$，在$5$处是$\left(\frac{21}5\right) = 1$，在$7$处是$\left(\frac{10}7\right) = \left(\frac37\right) = -1$。乘积是$1$。
2. 如$5 \equiv 1 \pmod 4$，$2$处的符号为$1$。因此$5$和$103$处的符号相等：$\left(\frac5{103}\right) = \left(\frac{103}5\right) = \left(\frac35\right) = -1$。
3. 这条二次曲线在这两个位置要么都有点，要么都没有点。
:::

::: answer chk:lhmk-given-symbols
1. 例如 $x = 6$。在 $3$处符号为 $\left(\frac53\right) = -1$，在 $2$处为 $(-1)^{o(5)} = -1$，在 $5$处为 $\left(\frac65\right) = 1$。
2. 对于$3$和$\infty$取$x = -3$。在$3$处符号为$\left(\frac{-1}3\right) = -1$，在$2$处符号为$1$，因为$-3 \equiv 1 \pmod 4$。对于$5$和$7$则不存在：$-1$是$\mathbb{Q}_5$中的平方数，因此对所有$x$成立$(-1, x)_5 = 1$。
3. 数$t$是$T$中素数的乘积，所以$T$必为有限。公式$(a_i, x)_\ell = \left(\frac{a_i}\ell\right)$针对奇数的$\ell$。在情况1中没有损失，因为$2 \in S$。
:::

::: answer chk:lhmk-theorem
1. 对于秩$4$，它出现在@thm:lhmk-given-symbols的证明中。从秩$4$到秩$5$的步骤仅使用弱逼近。但归纳法从秩$4$开始，因此那里也需要狄利克雷定理。
2. 例如 $10 = 3^2 + 1^2 = 3 \cdot 1^2 + 7 \cdot 1^2$。
3. 对于秩$4$，形式$g$在$S$之外的所有位置处都是秩$2$的单位形式。当且仅当判别式取负后是模$p$的平方时，它才有零点。在其他所有位置处，值$c$必须谨慎选取，而这样的值有无穷多个。
:::

::: answer chk:lhmk-consequences
1. 对所有$c \geq 1$成立。该形式的秩为$5$，并且是不定的。这就是梅耶定理。
2. 都不对。两者都有判别式$6$。第一种形式仅有符号$(1, 6)_v = 1$。对于第二种形式，$(2, 3)_3 = \left(\frac23\right) = -1$。
3. 不成立。由于在每个素数处$d = 1$都是平方，所以对所有$p$都需要$\varepsilon_p = (-1, -1)_p$。于是对其他素数有$\varepsilon_2 = -1$，以及$\varepsilon_p = 1$。对于正定型，$\varepsilon_\infty = 1$。因此所有符号的乘积是$-1$，但这是不可能的。
:::

::: answer chk:lhmk-three-squares
1. $96 = 4^2 \cdot 6$和$1000 = 4 \cdot 250$是三个平方数的和。$112 = 4^2 \cdot 7$和$2023 = 8 \cdot 252 + 7$不是。
2. 近点是 $y = (1, 0)$。利用 $t = 5$ 和 $x = (7, 1)$ 可得 $a = 1 - 2 = -1$、$b = 2 \cdot 2 \cdot 5 - 2 \cdot 7 = 6$ 和 $t' = -5 + 6 = 1$。新点是 $-(7, 1) + 6(1, 0) = (-1, -1)$。
3. 它对$x^2 + y^2$成立，界为$\frac12$；对$x^2 + 2y^2$也成立，界为$\frac34$。对$x^2 + 3y^2$则不成立：在$\left(\frac12, \frac12\right)$处最小值为$\frac14 + \frac34 = 1$。对于$x^2 + xy + y^2 = \left(x + \frac y2\right)^2 + \frac34y^2$，我们先选第二个坐标，再选第一个坐标。这样至多得到$\frac14 + \frac3{16} < 1$，所以成立。
:::

::: answer chk:lhmk-failure
1. $2$是平方数这一点，用来证明$y$是模$17$的平方；即使$y$是偶数时也如此。$2$不是四次方数，这一点在最后导出矛盾。
2. 模$7$有$17 \equiv 3$，而$(1, 2, 0)$是一个解，因为$2 \cdot 4 = 8 \equiv 1$。模$11$有$17 \equiv 6$，而$(1, 5, 1)$是其中一个解：因为$2 \cdot 25 = 50 \equiv 6$，并且$1 - 6 = -5 \equiv 6$。
3. 是的。取$x = 1$。我们需要$y^2 = -8$，并且$-8 \equiv 9 = 3^2 \pmod{17}$。所以$-8$是$\mathbb{Z}_{17}$中的平方。
:::

::: answer chk:lhmk-integral
1. 两个判别式都是 $-20$: $0 - 4 \cdot 5$ 和 $4 - 4 \cdot 6$。它们在 $\mathbb{Q}$ 上不等价。第二个的对角形式是 $\langle 2, 10 \rangle$，因为 $2x^2 + 2xy + 3y^2 = 2\left(x + \frac y2\right)^2 + \frac52y^2$ 和 $\frac52 = 10 \cdot \frac14$。符号 $(2, 10)_5 = \left(\frac25\right)$ 是 $-1$，且 $(1, 5)_5 = 1$。
2. 向量$\left(1, \frac12\right)$的取值为$1 + \frac12 + \frac64 = 3$。
3. 它在$\mathbb{Z}_2$中可解。该形式在$\mathbb{Z}_2$上等价于$2x^2 + xy + 3y^2$，并且在$(1, 0)$处的值为$2$。它在$\mathbb{Z}$中不可解：$(2x + y)^2 + 23y^2 = 8$无解。
:::

::: answer chk:lhmk-computing
1. 第一种形式没有零点。在$p = 2$处有$d = 1$，而$\varepsilon_2$不等于$(-1, -1)_2$。在$p = 3$处也没有零点，因为$x^2 + y^2$不表示在$3$处赋值为奇数的数。第二种形式在$p = 2$处也没有零点。数$28$是$7$乘以一个平方数，因此这等于@ex:lhmk-one-bad-place。
2. 取 $t = 3$。则 $9 - 2 = 7 \cdot 1 \cdot 1^2$，所以 $b_1 = m = 1$ 和 $(x_1, y_1, z_1) = (0, 1, 1)$。我们得到 $(x, y, z) = (1, 1, 3)$，以及 $2 + 7 = 9$。
3. 由 @thm:lqfm-isotropy 知，每个秩至少为 $5$ 的形式在每个 $\mathbb{Q}_p$ 处都有零。
:::

## 练习题

::: solution exr:lhmk-two-conics
1. 解$(2, 1, 1)$有$12 + 7 = 19$。
2. 无解。假设$(x, y, z)$是互素的整数解。对$3$取模得$2x^2 + 2y^2 \equiv 0$，所以$x \equiv y \equiv 0$，因为$-1$不是模$3$的平方数。于是$9$整除$21z^2$，且$3 \mid z$，矛盾。（第二个坏素数是$11$。）
:::

::: solution exr:lhmk-bad-places
该形式为$\langle 1, 1, -21 \rangle$，由@eq:lqfm-ternary知它在$v$处的符号为$(21, 21)_v = (21, -1)_v$。当$v = \infty$时，它是$1$。当$v = 3$时，它是$\left(\frac{-1}3\right) = -1$；当$v = 7$时，它是$\left(\frac{-1}7\right) = -1$。在$2$处它是$1$，因为$21 \equiv 1 \pmod 4$。所以坏位置是$3$和$7$。
:::

::: solution exr:lhmk-small-squares
我们有$11 = 9 + 1 + 1$、$14 = 9 + 4 + 1$和$19 = 9 + 9 + 1$。另外还有$7 = 4 + 1 + 1 + 1$。形如$4^a(8b + 7)$的数中，在$100$到$120$之间的是$103$、$111$、$119$和$112 = 16 \cdot 7$。
:::

::: solution exr:lhmk-only-real
取 $x^2 + y^2 + z^2 + 2w^2$。当 $p$ 为奇数时，形式 $\langle 1, 1, 1 \rangle$ 已经有零点。当 $p = 2$ 时，判别式 $2$ 不是完全平方数，因此由 @thm:lqfm-isotropy 可知存在零点。该形式是正定的。对于秩 $3$，这是不可能的，因为不良素数的个数是偶数（@cor:lhmk-one-place）。
:::

::: solution exr:lhmk-three-five
1. $(3, 5)_3 = \left(\frac53\right)$、$(3, 5)_5 = \left(\frac35\right)$和$(3, 5)_2 = 1$，因为$e(5) = 0$模$2$。$(3, 7)_3 = \left(\frac73\right)$、$(3, 7)_7 = \left(\frac37\right)$和$(3, 7)_2 = -1$，因为$e(3)$和$e(7)$是奇数。其他符号都是$1$。
2. $\left(\frac53\right) = \left(\frac23\right) = -1$。乘积是$1$，所以$\left(\frac35\right) = -1$。$\left(\frac73\right) = \left(\frac13\right) = 1$。在$2$处和在$7$处符号的乘积必须是$1$，所以$\left(\frac37\right) = -1$。
:::

::: solution exr:lhmk-primes-two-squares
1. 由@cor:lhmk-represents可知，对所有$v$（@lem:lqfm-binary-values）都需要有$(p, -2)_v = (1, 2)_v = 1$。对$p = 2$此条件成立，因为$2 = 0 + 2 \cdot 1$。对奇数的$p$，只需检查$2$和$p$这两个位置，其中一个是自由的。所以条件是$\left(\frac{-2}p\right) = 1$，即$p \equiv 1$或$p \equiv 3 \pmod 8$。
2. 对于$x \in \mathbb{Q}^2$，存在一个整点$y$，满足$Q(x - y) \leq \frac14 + 2 \cdot \frac14 = \frac34 < 1$。因此由@lem:lhmk-davenport-cassels可得整数$x$和$y$。
:::

::: solution exr:lhmk-given-bad
由@eq:lqfm-ternary可知，形式$\langle a, b, -1 \rangle$恰好满足$(a, b)_v = -1$的那些位置是坏位置。

1. $a = 2$，$b = 15$。$3$和$5$处的符号是$\left(\frac23\right) = \left(\frac25\right) = -1$。在$2$处，符号是$(-1)^{o(15)} = 1$。
2. $a = -1$，$b = -3$。$\infty$处的符号是$-1$，在$3$处是$\left(\frac{-1}3\right) = -1$。在$2$处是$1$，因为$-3 \equiv 1 \pmod 4$。
3. $a = -7$, $b = -15$. 在$\infty$处符号为$-1$。在$3$和$5$处分别为$\left(\frac{-7}3\right) = \left(\frac23\right) = -1$和$\left(\frac{-7}5\right) = \left(\frac35\right) = -1$。在$7$处为$\left(\frac{-15}7\right) = \left(\frac{-1}7\right) = -1$。符号个数$-1$为偶数，因此在$2$处符号为$1$。
:::

::: solution exr:lhmk-all-points
1. 除以$z^2$并取$P = \left(\frac13, \frac43\right)$。过$P$且斜率为$m$的直线上的点为$\left(\frac13 + s, \frac43 + ms\right)$。由于$P$在曲线上，因此$s$的方程为
$$ s \Bigl( (5 + 7m^2)s + \tfrac{10 + 56m}3 \Bigr) = 0 . $$
所以第二个点的坐标是 s=$s = -\frac{10 + 56m}{3(5 + 7m^2)}$，以及
$$ X = \frac{7m^2 - 56m - 5}{3(5 + 7m^2)} , \qquad Y = \frac{20 - 10m - 28m^2}{3(5 + 7m^2)} . $$
取$m = \frac uw$时，这是练习题中的三元组除以其第三坐标的结果。第三坐标永远不为$0$。当$w = 0$时，该三元组是$7u^2(1, -4, 3)$，这是过$P$的竖直直线上的第二个点。点$P$本身在切线上，此时$m = -\frac{10}{56} = -\frac5{28}$。因此曲线上每个有理点都位于某一条直线上。除$0$以外的解满足$z \neq 0$，因为$5x^2 + 7y^2 = 0$只有零解$0$。所以它是某个三元组的倍数。
2. 对于$(1, -1)$我们得到$(7 + 56 - 5, 20 + 10 - 28, 36) = (58, 2, 36) = 2 \cdot (29, 1, 18)$。事实上$5 \cdot 841 + 7 = 4212 = 13 \cdot 324$。
:::

::: solution exr:lhmk-scaled-sum
1. 向量$(1, 1)$和$(1, -1)$关于$x^2 + y^2$正交，并且两者的值都是$2$。所以在这个基下，该形式是$\langle 2, 2 \rangle$。对于第二组，$(3, 3)_3 = (3, -1)_3 = -1$，但是$(1, 1)_3 = 1$。
2. 当且仅当$a$是两个有理数的平方和。如果这些形式等价，那么$x^2 + y^2$表示$a$。如果$a = r^2 + s^2$，那么$(r, s)$和$(-s, r)$正交，并且两者的值都是$a$。
:::

::: solution exr:lhmk-four-rational
设$a > 0$是有理数，并且$Q = \langle 1, 1, 1, 1 \rangle$。由@cor:lhmk-represents，我们考察每个位置。在$\infty$处，$a$有实数平方根。对于奇素数，形式$\langle 1, 1, 1 \rangle$是迷向的，所以它能表示所有数。对于$p = 2$，形式$\langle 1, 1, 1, 1, -a \rangle$的秩为$5$，由@thm:lqfm-isotropy知它有零点，所以由@cor:lqfm-represents可知$Q$表示$a$。最后的论证对每个素数都成立，所以只有$\infty$需要单独论证。
:::

::: solution exr:lhmk-repair
1. 设$x = (x_1, x_2)$，并设$\delta_i \leq \frac12$是$x_i$到最近整数的距离。$Q(x - y)$的最小值是$\delta_1^2 + 3\delta_2^2 \leq \frac14 + \frac34 = 1$。仅当$\delta_1 = \delta_2 = \frac12$时，它才等于$1$。所以条件恰好在$2x_1$和$2x_2$都是奇整数时不成立。
2. 我们可以改变$b$的符号。因此我们可以假设$a + b \equiv 0 \pmod 4$。然后$a - 3b = (a + b) - 4b \equiv 0 \pmod 4$。我们来计算
$$ \Bigl( \frac{a - 3b}4 \Bigr)^2 + 3\Bigl( \frac{a + b}4 \Bigr)^2 = \frac{4a^2 + 12b^2}{16} = \frac{a^2 + 3b^2}4 = n . $$
这里交叉项$-6ab$和$6ab$相互抵消。
3. 设$Q$在$\mathbb{Q}$上表示$n$。我们按照@lem:lhmk-davenport-cassels的证明，取分母$t$最小的解$\frac1tx$。如果存在近点，那么$t = 1$或$t$就不是最小的。如果不存在，那么$\frac1tx = \left(\frac a2, \frac b2\right)$，其中$a$为奇数，且$b$，于是第2部分给出一个整数解。素数$p$在$\mathbb{Q}$上具有这种形式，当且仅当对所有$v$都有$(p, -3)_v = 1$。对$p = 3$此式成立。对$p = 2$，在$3$处的符号是$\left(\frac23\right) = -1$。对$p > 3$，在$2$处的符号是$1$，因为$-3 \equiv 1 \pmod 4$，且$p$是奇数。在$3$处它等于$\left(\frac p3\right)$。所以这些素数是$3$以及所有$p \equiv 1 \pmod 3$。
:::

::: solution exr:lhmk-two-z-squared
如果 $n = x^2 + y^2 + 2z^2$，那么
$$ 2n = (x + y)^2 + (x - y)^2 + (2z)^2 . $$
所以$2n$是三个平方数的和。现在考虑$2n = u^2 + v^2 + w^2$。这个和是偶数，因此在$u$、$v$、$w$中奇数的个数是$0$或$2$。因此我们可以假设$w$是偶数，且$u$与$v$同奇偶性。由$x = \frac{u + v}2$、$y = \frac{u - v}2$和$z = \frac w2$可得$x^2 + y^2 + 2z^2 = n$。

所以$n$具有这种形式，当且仅当$2n$是三个平方数的和。由@thm:lhmk-three-squares可知，这恰好当$2n = 4^c(8b + 7)$不成立时不成立。由于$2n$是偶数，故$c \geq 1$。结合$c = a + 1$，得$n = 2 \cdot 4^a(8b + 7) = 4^a(16b + 14)$。
:::

::: solution exr:lhmk-definite-two-primes
1. 正定形式在$\infty$处没有零点。因此，若有两个坏素数，就会有三个坏位置。这与@cor:lhmk-one-place矛盾。
2. 由弱逼近可知，存在一个数$d > 0$，它在$\mathbb{Q}_p$和$\mathbb{Q}_q$中是平方数，在$\mathbb{Q}_r$中不是平方数，且对另一个素数$r$，情况同样如此。我们选取符号$\varepsilon_\ell = -(-1, -1)_\ell$，其中$\ell = p$和$\ell = q$取这个符号，$\varepsilon_\infty = 1$取为，所有其他素数$\ell \neq r$取$\varepsilon_\ell = (-1, -1)_\ell$。符号$\varepsilon_r$的选取使得乘积为$1$。由@thm:lhmk-existence可知，存在一个秩为$4$的形式，其判别式为$d$，符号差为$(4, 0)$，并具有这些符号。由@thm:lqfm-isotropy可知，它在$p$和$q$处没有零点。它在$r$处有零点，因为$d$在那里不是平方数。在所有其他素数处，它也有零点，因为其符号允许。
3. 不对。对于$d = 1$，该形式在$\ell$处有零点，当且仅当$\varepsilon_\ell = (-1, -1)_\ell$。所有$v$上的符号$(-1, -1)_v\varepsilon_v$之积为$1$。在$\infty$处，这个符号是$-1$。所以坏素数的个数是奇数。
:::

::: solution exr:lhmk-three-factors
1. 三个数$p$、$q$和$pq$都不是平方数，因此$f$没有有理零点。它有一个实零点$\sqrt p$。对于$\ell = 2$，数$p \equiv 1 \pmod 8$在$\mathbb{Q}_2$中是平方数。对于$\ell = p$，数$q$是模$p$的平方数，因此也是$\mathbb{Q}_p$中的平方数。对于奇素数$\ell = q$，由互反律得$\left(\frac pq\right) = \left(\frac qp\right) = 1$，因为$p \equiv 1 \pmod 4$。所以$p$是$\mathbb{Q}_q$中的平方数。对所有其他$\ell$，符号$\left(\frac p\ell\right)$、$\left(\frac q\ell\right)$和$\left(\frac{pq}\ell\right)$的乘积为$1$。因此至少有一个是$1$。最小的例子是$p = 17$和$q = 2$，因为$6^2 = 36 \equiv 2 \pmod{17}$。小于$17$的素数都不模$8$余$1$。
2. 不对。该定理会针对一个二次型$x^2 - py^2$。这三个因子各自都在无穷多个素数处失效。对于不同的素数，失效的是不同的因子。
:::

::: solution exr:lhmk-other-primes
1. 我们来看@thm:lhmk-lind-reichardt的证明。对于$\mathbb{R}$、$p = q$和$p \equiv \pm 1 \pmod 8$，数$2$是平方数$c^2$，且$(c, c, 0)$是一个解。对于$p = 2$，数$q \equiv 1 \pmod{16}$在$\mathbb{Z}_2$中是四次方：它的平方根$u \equiv 1 \pmod 8$本身又是平方数。对于$p \equiv 5 \pmod 8$和$p \equiv 3 \pmod 8$，证明只用到一点：约数$17$不能整除$p$。
2. $17$的证明适用。奇素数$p \mid y$满足$\left(\frac qp\right) = 1$，于是由$q \equiv 1 \pmod 4$得$\left(\frac pq\right) = 1$。数$2$是模$q$的平方数，因为$q \equiv 1 \pmod 8$。所以$y$是模$q$的平方数，进而$2$应是模$q$的四次方。对于$q = 97$，数$2$是四次方，当且仅当$2^{24} \equiv 1$。但$2^{12} = 4096 = 42 \cdot 97 + 22$，而$22^2 = 484 = 5 \cdot 97 - 1$。所以$2^{24} \equiv -1$。
3. 解$(5, 16, 1)$满足$2 \cdot 256 = 512 = 625 - 113$。
:::

::: solution exr:lhmk-rank-four-again
1. 子空间中的零点也是$Q$的零点。现在设$Q$是各向同性的。由@eq:lqfm-split得$Q \cong \langle 1, -1 \rangle \perp \langle e, f \rangle$。判别式为$-ef$，它是平方数。因此$f$与$-e$同类，且$\langle e, f \rangle$也是各向同性的。所以$K^4$包含一个平面，在该平面上$Q$恒为$0$：它由两部分中各取一个零点张成。这个平面与一个维数为$3$的子空间有非$0$的公共向量。
2. 在$K$上的零点，也是在$L$上的零点。反之，设$Q(u + \sqrt d\,w) = 0$，其中$u$和$w$不同时为$0$。这意味着
$$ Q(u) + d\,Q(w) = 0 , \qquad B(u, w) = 0 . $$
假设$Q$在$K$上没有零点。则$u \neq 0$且$w \neq 0$。令$e = Q(w) \neq 0$，我们有$Q(u) = -de \neq 0$。这些向量互相正交，因此构成一个平面的基，该平面的形式为$\langle e, -de \rangle$。于是$Q \cong \langle e, -de \rangle \perp \langle f, g \rangle$，判别式为$-de^2fg$。它属于$d$类，所以$-fg$是平方数。于是$\langle f, g \rangle$在$K$上有零点，矛盾。
3. 设$Q$在$\mathbb{Q}$上的秩为$4$，且在每个位置处都有零点，令$d$为其判别式。若$d$是平方数，则其在维数为$3$的非退化子空间上的限制$Q'$，由第1部分可知，在每个位置$\mathbb{Q}_v$处都有零点。所以它有有理零点。若$d$不是平方数，令$L = \mathbb{Q}(\sqrt d)$。每个完备化$L_w$都包含一个域$\mathbb{Q}_v$，因此$Q$在$L_w$上有零点。在$L_w$上判别式是平方数，由第1部分可知$Q'$在$L_w$上有零点。由秩为$3$的形式在$L$上的定理，形式$Q'$在$L$上有零点。所以$Q$在$L$上各向同性，由第2部分可知它在$\mathbb{Q}$上也各向同性。
:::

::: solution exr:lhmk-compute-share
三个系数同号的形式没有实零点。这类形式占所有形式的四分之一。对于其余形式，我们可以改变所有符号并交换变量，因此只需统计$\langle a, b, -c \rangle$中满足$1 \leq a, b, c \leq N$的形式。测试`TestShare`能找出这些数。

| $N$ | 有零 | 的 $N^3$ | 所有形式的份额 |
| --- | --- | --- | --- |
| $10$ | $502$ | $1000$ | $37.7\%$ |
| $25$ | $5361$ | $15625$ | $25.7\%$ |
| $50$ | $33514$ | $125000$ | $20.1\%$ |

最后一列是商$\frac34$。设$p$为奇素数，它恰好整除一个系数，且指数为奇数。则另外两个系数$a$和$b$必须满足$\left(\frac{-ab}p\right) = 1$，而这对大约一半的配对成立。较大的数平均有更多素因子，因此这样的条件更多。
:::

::: solution exr:lhmk-lean
```lean
import Mathlib

theorem no_zero_aux (n : ℕ) : ∀ x y z : ℤ, z.natAbs = n → x ^ 2 + y ^ 2 = 3 * z ^ 2 → z = 0 := by
  induction n using Nat.strong_induction_on with
  | _ n ih =>
    intro x y z hn h
    by_contra hz
    have key : ∀ a b : ZMod 3, a ^ 2 + b ^ 2 = 0 → a = 0 ∧ b = 0 := by decide
    have h' : (x : ZMod 3) ^ 2 + (y : ZMod 3) ^ 2 = 0 := by
      have h1 := congrArg (Int.cast : ℤ → ZMod 3) h
      push_cast at h1
      rw [h1, show (3 : ZMod 3) = 0 from by decide, zero_mul]
    obtain ⟨hx, hy⟩ := key _ _ h'
    obtain ⟨a, rfl⟩ := (ZMod.intCast_zmod_eq_zero_iff_dvd x 3).1 hx
    obtain ⟨b, rfl⟩ := (ZMod.intCast_zmod_eq_zero_iff_dvd y 3).1 hy
    push_cast at h
    have h4 : z ^ 2 = 3 * (a ^ 2 + b ^ 2) := by linarith
    obtain ⟨c, rfl⟩ := Int.prime_three.dvd_of_dvd_pow ⟨_, h4⟩
    have h6 : a ^ 2 + b ^ 2 = 3 * c ^ 2 := by linarith
    have hc : c ≠ 0 := by rintro rfl; exact hz (by norm_num)
    have hlt : c.natAbs < n := by
      have := Int.natAbs_pos.2 hc
      rw [Int.natAbs_mul] at hn
      norm_num at hn
      omega
    exact hc (ih _ hlt a b c rfl h6)

theorem no_zero (x y z : ℤ) (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) : x = 0 ∧ y = 0 ∧ z = 0 := by
  obtain rfl := no_zero_aux _ x y z rfl h
  refine ⟨?_, ?_, rfl⟩ <;> nlinarith [sq_nonneg x, sq_nonneg y]
```
有理数解可以乘以一个公分母，从而得到整数解。这个整数解为$0$，当且仅当原解为$0$。
:::
