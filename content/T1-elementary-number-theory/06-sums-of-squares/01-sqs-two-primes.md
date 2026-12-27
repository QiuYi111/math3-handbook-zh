---
title: 哪些质数可以表示为两个平方数的和？
---

一个数$n$是**两个平方的和**，当且仅当$n = x^2 + y^2$对某些整数$x$和$y$成立。零被允许，因此每个平方数都是一个这样的数。由于$(-x)^2 = x^2$，当我们只关心$n$是否是两个平方的和时，可以取$x, y \geq 0$。

## 费马的断言

在1640年12月25日致梅森的一封信中，费马指出：每个素数$p \equiv 1 \pmod 4$都只能以唯一一种方式表示成两个平方数之和[@weil1984]。他没有给出证明。欧拉经过多年努力，约在1749年找到了第一个证明。素数$p \equiv 3 \pmod 4$永远不能表示成两个平方数之和，用模4的简单论证即可证明。一个平方数模4等于$0$或$1$，所以$x^2 + y^2$模4等于$0$、$1$或$2$，永远不等于$3$。@fig:sqs-two-squares-primes展示了$p < 200$的分解情况。

::: figure fig:sqs-two-squares-primes {fig=t1-sqs-two-squares-primes width=0.85}
这些素数$p = x^2 + y^2 < 200$对应点$(x, y)$，满足$x \geq y \geq 1$，位于直线$y = x$上或下方，并在半径为$\sqrt{200}$的圆内。它们是2（橙色）和21个满足$p \equiv 1 \pmod 4$的素数。24个小于200且满足$p \equiv 3 \pmod 4$的素数没有对应点。
:::

## 图厄引理

下面的证明利用抽屉原理求出$x$和$y$。其主要步骤对任意素数和任意乘数$a$都成立。

::: theorem thm:sqs-thue (图厄引理)
设$p$为素数，$a$为整数，且$p \nmid a$。则存在整数$x$和$y$，使得
$$
a x \equiv y \pmod p, \qquad 0 < |x| < \sqrt p, \qquad 0 < |y| < \sqrt p .
$$
:::

::: proof
设$m = \lfloor \sqrt p \rfloor$。素数不是平方数，所以$m < \sqrt p < m + 1$。考虑$(m + 1)^2$个数对$(u, v)$，其中$0 \leq u, v \leq m$，以及每个数对的$a u - v$模$p$的余数。共有$(m + 1)^2 > p$个数对，却只有$p$个余数。由抽屉原理（@cor:card-pigeonhole），两个不同的数对$(u_1, v_1)$和$(u_2, v_2)$给出相同的余数。令$x = u_1 - u_2$，$y = v_1 - v_2$。则$a x \equiv y \pmod p$，且$|x|, |y| \leq m < \sqrt p$。若$x = 0$，则$p \mid y$，其中$|y| < p$，所以$y = 0$，这两个数对相同。若$y = 0$，则$p \mid a x$，由欧几里得引理得$p \mid x$，同样有$x = 0$和$y = 0$。所以$x \neq 0$且$y \neq 0$。
:::

这就是**图厄引理**，以挪威数学家阿克塞尔·图厄命名。@fig:sqs-thue-box展示了当$p = 13$和$a = 5$时数对所在的方框。

::: figure fig:sqs-thue-box {fig=t1-sqs-thue-box width=0.6}
当$p = 13$和$a = 5$时，16个数对$(u, v)$满足$0 \leq u, v \leq 3$，每个数对都标上$5u - v \bmod 13$。只有13个余数，所以有两个数对发生碰撞。数对$(0, 0)$和$(3, 2)$都得到0，所以$x = 3$，$y = 2$，$5 \cdot 3 \equiv 2 \pmod{13}$。
:::

## 定理

::: theorem thm:sqs-two-squares-prime (可以表示成两个平方数之和的素数)
一个奇素数$p$可以表示为两个平方数的和，当且仅当$p \equiv 1 \pmod 4$。素数$2 = 1^2 + 1^2$也是如此。
:::

::: proof
若$p \equiv 3 \pmod 4$，由模4的论证可知，它不是两个平方数之和。设$p \equiv 1 \pmod 4$。则$-1$是模$p$的平方剩余（@sec:qres-minus-one-two），因此存在$a$，使得$a^2 \equiv -1 \pmod p$，从而$p \nmid a$。图厄引理给出$x$和$y$，满足$a x \equiv y \pmod p$且$0 < |x|, |y| < \sqrt p$。于是
$$
x^2 + y^2 \equiv x^2 + a^2 x^2 = (1 + a^2) x^2 \equiv 0 \pmod p ,
$$
当$0 < x^2 + y^2 < 2p$时。这个范围内的$p$的唯一倍数是$p$，所以$p = x^2 + y^2$。
:::

这个结果称为**两平方定理**，也叫费马两平方定理。对于$p = 13$，我们取$a = 5$，因为$5^2 = 25 \equiv -1$。@fig:sqs-thue-box的方框给出$x = 3$，$y = 2$，确实有$13 = 3^2 + 2^2$。

证明通过约$p$对的搜索来找出$x$和$y$，当$p$较大时，这种方法很慢。@sec:sqs-gaussian提供了一种快速方法。费马的唯一性断言也成立：除了顺序和符号外，$p = x^2 + y^2$仅有一种形式（@exr:sqs-uniqueness）。

::: check chk:sqs-two-primes
1. 把29、37和41分别表示成两个平方数之和。
2. 对$p = 17$取$a = 4$运行证明：找出$x, y$，满足$4x \equiv y \pmod{17}$和$0 < |x|, |y| < \sqrt{17}$。
3. $p \equiv 3 \pmod 4$的证明在哪一步失败了？
:::
