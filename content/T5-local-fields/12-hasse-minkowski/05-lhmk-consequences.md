---
title: 推论
---

关于零点的定理也是关于值和等价的定理。我们现在对$\mathbb{Q}$推出这些结论。本节中所有形式都是非退化的。

::: corollary cor:lhmk-meyer (梅耶定理) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
设$Q$是$\mathbb{Q}$上秩为$n \geq 5$的二次型，且它既取正值也取负值。则$Q$在$\mathbb{Q}$上有零点。
:::

::: proof
在$\mathbb{R}$上有零点，因为$Q$是不定的。在每个$\mathbb{Q}_p$上都有零点，由@thm:lqfm-isotropy得出。所以@thm:lhmk-hasse-minkowski给出了$\mathbb{Q}$上的零点。
:::

**梅耶定理**在哈塞–明可夫斯基定理之前就已知。它说明，从五个变量起，有限处不会造成障碍。界 $5$ 是最好的：$x^2 + y^2 + z^2 - 7w^2$ 是不定的，且没有零点，由@ex:lhmk-one-bad-place可知。

::: corollary cor:lhmk-represents (值) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
设$Q$是$\mathbb{Q}$上的形式，且$a \in \mathbb{Q}^\times$。则$Q$在$\mathbb{Q}$上表示$a$，当且仅当对每个位置$v$，$Q$在$\mathbb{Q}_v$上表示$a$。
:::

::: proof
由@cor:lqfm-represents可知，这是关于$Q \perp \langle -a \rangle$在$\mathbb{Q}$及每个$\mathbb{Q}_v$上的零点的一个命题。
:::

## 等价

::: theorem thm:lhmk-equivalence (所有位置上的等价) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
设$Q$和$Q'$是$\mathbb{Q}$上秩相同的两个形式。它们应当在$\mathbb{Q}$上等价，当且仅当对每个位置$v$，它们在$\mathbb{Q}_v$上等价。
:::

::: proof
一个方向是显然的。另一个方向，我们对秩$n$用数学归纳法。当$n = 0$时，无需证明。设$n \geq 1$，并设$Q$和$Q'$在每个$\mathbb{Q}_v$上都等价。选一个数$a \in \mathbb{Q}^\times$，使得$Q$在$\mathbb{Q}$上表示它。那么$Q$在每个$\mathbb{Q}_v$上都表示$a$，$Q'$也是如此。由@cor:lhmk-represents可知，$Q'$在$\mathbb{Q}$上表示$a$。所以由@eq:lqfm-split可得
$$ Q \cong \langle a \rangle \perp Q_1 , \qquad Q' \cong \langle a \rangle \perp Q_1' $$
这在$\mathbb{Q}$上成立。在每个$\mathbb{Q}_v$上，由@thm:lqfm-cancellation可以消去$\langle a \rangle$。所以$Q_1$和$Q_1'$在每个$\mathbb{Q}_v$上都等价。由归纳假设，它们在$\mathbb{Q}$上等价，$Q$和$Q'$也等价。
:::

在$\mathbb{Q}_p$上，形式可由其秩、判别式及其哈塞不变量（@thm:lqfm-classification）确定。在$\mathbb{R}$上，它可由其签名$(r, s)$确定。因此，$Q$在$\mathbb{Q}$上的类由下述给出。
$$ n , \qquad d(Q) \in \mathbb{Q}^\times/\mathbb{Q}^{\times 2} , \qquad (r, s) , \qquad \varepsilon_v(Q) \text{ for all } v . $$ {#eq:lhmk-invariants}
只要知道$d(Q)$在$\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$中的值就够了，因为它给出了每个$\mathbb{Q}_v^\times/\mathbb{Q}_v^{\times 2}$上的判别式。只有有限多个符号$\varepsilon_v(Q)$等于$-1$。

::: example ex:lhmk-equivalence (两对二元形式)
1. 形式$x^2 + 15y^2$和$3x^2 + 5y^2$的判别式都是$15$。第一个形式的所有符号$(1, 15)_v = 1$都是1。对于第二个形式，$(3, 5)_3 = \left(\frac53\right) = -1$和$(3, 5)_5 = \left(\frac35\right) = -1$。所以它们在$\mathbb{Q}$上不等价。它们在位置$3$和$5$上不同，在其他所有位置上都等价。
2. 形式$2x^2 + 3y^2$和$5x^2 + 30y^2$的判别式分别是$6$和$150 = 6 \cdot 5^2$。对$(2, 3)$和$(5, 30)$，符号$-1$只在$2$和$3$处不同。两者都是正定的。所以它们等价。能说明这一点的一组基由$(1, 1)$和$(3, -2)$组成，它们的值分别是$2 + 3 = 5$和$18 + 12 = 30$。这两个向量正交，因为$2 \cdot 3 - 3 \cdot 2 = 0$。
:::

## 哪些不变量能够出现？

不变量之间有关系。符号$\varepsilon_v$的乘积等于$1$，因为它们都是希尔伯特符号的乘积。下一个定理说明，这是不同位置之间的唯一关系。

::: theorem thm:lhmk-existence (具有给定不变量的形式) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
设$n \geq 1$、$d \in \mathbb{Q}^\times$、$r, s \geq 0$，且$r + s = n$，并对每个位置$v$设$\varepsilon_v \in \{1, -1\}$。存在$\mathbb{Q}$上秩为$n$、判别式为$d$、符号差为$(r, s)$、哈塞不变量为$\varepsilon_v$的形式，当且仅当下列条件成立：

1. 几乎所有的$\varepsilon_v$都是$1$，并且$\prod_v \varepsilon_v = 1$；
2. 若$n = 1$，则所有$\varepsilon_v$都是$1$；若$n = 2$，则对每个满足$-d$是$\mathbb{Q}_v$中的平方数的$v$，都有$\varepsilon_v = 1$；
3. $d$的符号是$(-1)^s$，且$\varepsilon_\infty = (-1)^{s(s - 1)/2}$。
:::

::: proof
*这些条件是必要的。* 条件1是乘积公式。条件2是@prop:lqfm-existence对素数的情形。当$v = \infty$且$n = 2$时，满足$d < 0$的形式是不定的，并且有$\varepsilon_\infty = 1$。对于条件3，把形式在$\mathbb{R}$上写成$\langle 1, \dots, 1, -1, \dots, -1 \rangle$。一对数的（希尔伯特）符号是$-1$，当且仅当两个分量都是$-1$；这样的数对共有$s(s - 1)/2$个。

*这些条件是充分的。* 我们按$n$逐步上升进行证明。先注意关于$n \leq 3$的一个事实：$d$和$\varepsilon_\infty$的符号决定$s$。当$s = 0, 1, 2, 3$时，数对（希尔伯特符号对）$\bigl( (-1)^s, (-1)^{s(s - 1)/2} \bigr)$是$(1, 1)$、$(-1, 1)$、$(1, -1)$和$(-1, -1)$，它们互不相同。因此当$n \leq 3$时，一个具有正确$d$和正确$\varepsilon_v$的形式就有正确的符号差。

*秩 $1$。* 形式$\langle d \rangle$具有不变量。

*秩 $2$。* 对每个$v$，存在$x_v \in \mathbb{Q}_v^\times$，使得$(-d, x_v)_v = \varepsilon_v$。若$-d$是$\mathbb{Q}_v$中的平方，则由条件2，$x_v = 1$是好的。否则，正负两种符号都会出现。由条件1及@thm:lhmk-given-symbols（取$a_1 = -d$），存在$x \in \mathbb{Q}^\times$，使得对所有的$v$都有$(-d, x)_v = \varepsilon_v$。形式$\langle x, xd \rangle$的判别式为$d$，其哈塞不变量为
$$ (x, xd)_v = (x, -x)_v\,(x, -d)_v = \varepsilon_v . $$

*秩 $3$。* 设$B$为满足$\varepsilon_v = -(-d, -1)_v$的所有位置组成的集合。由条件1和乘积公式，这个集合是有限的。由弱逼近定理，存在$c \in \mathbb{Q}^\times$，使得对每个$v \in B$，$-cd$都不是$\mathbb{Q}_v$中的平方。我们寻找一个秩为$2$的形式$g$，满足
$$ d(g) = cd , \qquad \varepsilon_v(g) = \varepsilon_v \cdot (c, -d)_v . $$ {#eq:lhmk-rank-two-part}
由乘积公式，条件1对$g$成立。对于条件2，设$-cd$是$\mathbb{Q}_v$中的平方。则$v \notin B$，且$c$与$-d$属于同一个平方类。所以$(c, -d)_v = (-d, -d)_v = (-d, -1)_v = \varepsilon_v$，且$\varepsilon_v(g) = 1$。当$v = \infty$时，由此可知情形$d(g) < 0$、$\varepsilon_\infty(g) = -1$不会出现。其余三种情形分别对应符号差$(2, 0)$、$(1, 1)$和$(0, 2)$，所以条件3对其中一种成立。由秩$2$的情形，形式$g$存在。此时$\langle c \rangle \perp g$的判别式为$c \cdot cd = d$，由@eq:lqfm-hasse-sum得其不变量为
$$ \varepsilon_v(g) \cdot (c, cd)_v = \varepsilon_v \cdot (c, -d)_v \cdot (c, -d)_v = \varepsilon_v . $$

*秩 $n \geq 4$。* 我们用归纳法。秩为$n - 1 \geq 3$时，条件2是空的。若$r \geq 1$，则数$d$、$(r - 1, s)$和$\varepsilon_v$满足秩为$n - 1$的条件。设$f$是具有这些不变量的形式。那么$\langle 1 \rangle \perp f$具有给定的不变量，因为$(1, d)_v = 1$。若$r = 0$，则$s = n$。我们寻找一个秩为$n - 1$的形式$f$，满足
$$ d(f) = -d , \qquad \varepsilon_v(f) = \varepsilon_v \cdot (-1, -d)_v \quad \text{and signature } (0, n - 1) . $$
条件1成立。$-d$的符号是$(-1)^{n - 1}$，因此$(-1, -d)_\infty = (-1)^{n - 1}$。$\varepsilon_\infty(f)$的指数模$2$等于$\frac{n(n - 1)}2 - (n - 1) = \frac{(n - 1)(n - 2)}2$，这就是条件3。所以$f$存在，且$\langle -1 \rangle \perp f$具有给定的不变量。
:::

::: example ex:lhmk-existence (一个只有一个坏素数的定形式)
我们寻找一个秩为$3$的正定形式，满足$d = 1$，并且对除$p = 3$以外的所有$p$，它在$\mathbb{Q}_p$处都有零点。由@thm:lqfm-isotropy，对$v \neq 3, \infty$和$\varepsilon_3 = -(-1, -1)_3 = -1$它必须有$\varepsilon_v = (-1, -1)_v$。因此$\varepsilon_2 = \varepsilon_3 = -1$，其余所有符号都是$1$。乘积为$1$，条件3在$s = 0$时成立。所以这样的形式存在，并且在$\mathbb{Q}$上除等价外是唯一的。

它是$x^2 + 3y^2 + 3z^2$。它的判别式为$9$，不变量为$(3, 3)_v = (3, -1)_v$，在$2$和$3$处$-1$恰好成立。在位置$2$处有零点，因为$1^2 \cdot 3 + 2^2 \cdot 3 = 15$，且$-15 \equiv 1 \pmod 8$是$\mathbb{Q}_2$中的平方。
:::

::: check chk:lhmk-consequences
1. 对于哪些整数$c \geq 1$，$x^2 + y^2 + z^2 + w^2 - cu^2$在$\mathbb{Q}$上有零点？
2. $x^2 + 6y^2$与$2x^2 + 3y^2$在$\mathbb{Q}$上是否等价？
3. 在$\mathbb{Q}$上，是否存在秩为$4$的正定形式，满足$d = 1$，并且对所有素数$p$，它在$\mathbb{Q}_p$中都有零点？
:::
