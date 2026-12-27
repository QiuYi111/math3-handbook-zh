---
title: 三个平方
---

哪些数是三个平方数之和？试看前几个数：$1$，$2 = 1 + 1$，$3 = 1 + 1 + 1$，$4$，$5 = 4 + 1$，$6 = 4 + 1 + 1$。数$7$不行。@fig:lhmk-three-squares列出了到$256$为止的数，每行八个。不行的数填满了$7$列，另外一些在$4$列和$8$列。

::: figure fig:lhmk-three-squares {fig=t5-lhmk-three-squares width=0.95}
从$1$到$256$的数分成四块，每行八个数。每行左边是该行的第一个数。实心格表示这个数不是三个平方数之和。$7$、$15$、$23$等所在的列都是实心格。其余的实心格是$4$和$16$乘这类数所得的数。
:::

::: theorem thm:lhmk-three-squares (三个平方) {lean="none: this library has only one direction, for one class of numbers modulo 8"}
设$n \geq 1$是整数。则$n = x^2 + y^2 + z^2$有满足$x, y, z \in \mathbb{Z}$的解，当且仅当$n$不能写成$4^a(8b + 7)$的形式，其中$a, b \geq 0$。
:::

这就是三平方定理。T1陈述了这个定理（@prop:sqs-three-squares），并证明了条件是必要的（@prop:sqs-three-squares-obstruction）。现在我们可以证明难的方向。哈塞-米诺夫斯基定理给出有理数$x, y, z$。下一个引理把它们变成整数。

::: lemma lem:lhmk-davenport-cassels (达文波特和卡斯尔斯) {lean="none: the proof is long and is left to a later pass"}
设$Q$是$\mathbb{Q}$上$k$个变量的正定二次型，且对所有的$x \in \mathbb{Z}^k$都有$Q(x) \in \mathbb{Z}$。假设对每个$x \in \mathbb{Q}^k$，存在$y \in \mathbb{Z}^k$，使得
$$ Q(x - y) < 1 . $$ {#eq:lhmk-near}
如果$Q$在$\mathbb{Q}$上表示一个整数$n \geq 1$，那么它在$\mathbb{Z}$上表示$n$。
:::

这是**达文波特-卡斯尔斯引理**。

::: proof
*思路。* 取分母最小的有理解，再取一个靠近它的整点。过这两点的直线与曲面$Q = n$交于另一个点。我们证明这个点（的坐标）的分母更小。

设$B$是具有$Q(x + y) = Q(x) + 2B(x, y) + Q(y)$的双线性型。对$x, y \in \mathbb{Z}^k$，数$2B(x, y)$是整数。设$t \geq 1$是使得存在$x \in \mathbb{Z}^k$满足$Q(x) = t^2n$的最小正整数。我们要证明$t = 1$。

由@eq:lhmk-near，存在$y \in \mathbb{Z}^k$，使得$z = \frac1tx - y$满足$Q(z) < 1$。若$z = 0$，则$\frac1tx = y$是整点，且$Q(y) = n$，所以$t = 1$。设$z \neq 0$。则$0 < Q(z) < 1$，因为$Q$是正定的。我们定义整数
$$ a = Q(y) - n , \qquad b = 2nt - 2B(x, y) , \qquad t' = at + b , $$ {#eq:lhmk-dc-numbers}
以及向量$x' = ax + by \in \mathbb{Z}^k$。两个简单的计算即可完成证明。首先，
$$ \begin{aligned} Q(x') &= a^2Q(x) + 2ab\,B(x, y) + b^2Q(y) \\ &= a^2t^2n + ab(2nt - b) + b^2(n + a) = n(at + b)^2 = t'^2n . \end{aligned} $$
其次，
$$ \begin{aligned} tt' &= at^2 + bt = t^2Q(y) - nt^2 + 2nt^2 - 2tB(x, y) \\ &= t^2Q(y) - 2tB(x, y) + Q(x) = t^2\,Q\bigl( \tfrac1tx - y \bigr) = t^2Q(z) . \end{aligned} $$
所以$t' = tQ(z)$，且$0 < t' < t$。于是$x'$和$t'$与$t$的选取矛盾。
:::

@fig:lhmk-davenport-cassels展示了一步。

::: figure fig:lhmk-davenport-cassels {fig=t5-lhmk-davenport-cassels width=0.75}
圆$x^2 + y^2 = 13$上的一步。有理点$(\frac{18}5, \frac15)$靠近整点$(4, 0)$。过这两点的直线与圆再次相交于$(-2, 3)$。分母从$5$变为$1$。
:::

这个证明是一个算法：重复这一步，直到$t = 1$。因子$Q(z)$说明分母缩小了多少。

::: example ex:lhmk-three-squares (19 的两步)
我们有$43^2 + 15^2 + 15^2 = 2299 = 11^2 \cdot 19$。所以$\frac1{11}(43, 15, 15)$是$n = 19$的有理解。最近的整点是$y = (4, 1, 1)$，其$Q(y) = 18$。@eq:lhmk-dc-numbers给出的数是
$$ a = -1 , \qquad b = 2 \cdot 19 \cdot 11 - 2(172 + 30) = 14 , \qquad t' = -11 + 14 = 3 , $$
且$x' = -(43, 15, 15) + 14(4, 1, 1) = (13, -1, -1)$。事实上$169 + 1 + 1 = 9 \cdot 19$。

第二步中，$\frac13(13, -1, -1)$靠近$(4, 0, 0)$。现在$a = -3$，$b = 114 - 104 = 10$，$t' = -9 + 10 = 1$。新点是$-3(13, -1, -1) + 10(4, 0, 0) = (1, 3, 3)$，且$1 + 9 + 9 = 19$。
:::

::: proof of=thm:lhmk-three-squares
由@prop:sqs-three-squares-obstruction，条件是必要的。我们证明它是充分的。设$Q = \langle 1, 1, 1 \rangle$，并设$n \geq 1$不能写成$4^a(8b + 7)$的形式。我们先证明$Q$在$\mathbb{Q}$上表示$n$。由@cor:lhmk-represents，我们可以逐个位置考察。

- 对$v = \infty$，这成立，因为$n > 0$。
- 对奇素数$p$，形式$Q$由@prop:lqfm-unimodular是各向同性的。所以它是通用的。
- 对$p = 2$，我们有$d(Q) = 1$，而由@cor:lqfm-values，$Q$表示每个不属于$-1$类的数。设$n = 4^an'$，其中$4$不整除$n'$。若$n'$为偶数，则$n$不属于单位类。若$n'$为奇数，则$n' \not\equiv 7 \pmod 8$，所以$-n'$模$8$不等于$1$，也不是$\mathbb{Q}_2$中的平方。两种情况下，$n$都不属于$-1$类。

现在我们使用@lem:lhmk-davenport-cassels。形式$Q$是正定的，并且在$\mathbb{Z}^3$上取整数值。对$x \in \mathbb{Q}^3$，选取$y \in \mathbb{Z}^3$，使得对每个$i$都有$\lvert x_i - y_i \rvert \leq \frac12$。那么$Q(x - y) \leq \frac34 < 1$。所以$Q$在$\mathbb{Z}$上表示$n$。
:::

::: corollary cor:lhmk-triangular (三个三角数) {lean="none: the proof needs the theorem of three squares, which this library has not stated yet"}
每个整数$n \geq 0$都是三个形如$\frac{m(m + 1)}2$的三角数之和，其中$m \geq 0$。
:::

::: proof
数$8n + 3$是三个平方数之和，$8n + 3 = x^2 + y^2 + z^2$。平方数模$8$只能是$0$、$1$或$4$，三个平方数之和模$8$为$3$时，三个平方数必都为$1$。因此$x$、$y$、$z$都是奇数，不妨取它们为正数。记$x = 2k + 1$、$y = 2l + 1$、$z = 2m + 1$，则$x^2 = 8 \cdot \frac{k(k + 1)}2 + 1$，同理$y$与$z$也成立。所以
$$ n = \frac{k(k + 1)}2 + \frac{l(l + 1)}2 + \frac{m(m + 1)}2 . $$
:::

1796年7月10日，高斯将这个定理写入日记，并写下“EUREKA”。例如$8 \cdot 5 + 3 = 43 = 25 + 9 + 9$给出$5 = 3 + 1 + 1$。

四个平方总是够用的。如果$n = 4^a(8b + 7)$，那么$8b + 6$是三个平方数之和，因此$8b + 7$是四个平方数之和，$n$也是四个平方数之和。这是拉格朗日定理（@thm:sqs-four-squares）的第二个证明。

::: pitfall pit:lhmk-near (距离条件是必需的)
形式$x^2 + 11y^2$只取整数值，且是正定的。它在$\mathbb{Q}$上表示$3$，因为$3 = \left(\frac12\right)^2 + 11\left(\frac12\right)^2$。在$\mathbb{Z}$上它不能表示$3$。条件@eq:lhmk-near对$x = \left(\frac12, \frac12\right)$不成立：$Q(x - y)$的最小值是$3$。
:::

::: check chk:lhmk-three-squares
1. 下列数中，哪些是三个平方数之和？$96$、$112$、$1000$和$2023$。
2. 从$\left(\frac75, \frac15\right)$在$x^2 + y^2 = 2$上出发，做引理的一步。
3. 形式$x^2 + y^2$、$x^2 + 2y^2$、$x^2 + 3y^2$、$x^2 + xy + y^2$中，哪些满足@eq:lhmk-near？
:::
