---
title: 二次剩余码
---

长度为23的戈莱码的定义集为$K_1$，这些恰是模23的非零平方数。对其他素数，平方数给出什么呢？

## 模一个素数的平方数

设$p$为奇素数。设$Q$为模$p$的非零平方类，设$N$为其余非零剩余类。群$\mathbb{F}_p^\times$是阶为偶数$p - 1$（@prop:ffld-generators）的循环群。平方类是生成元的偶次幂。所以

- $Q$和$N$各有$(p - 1)/2$个元素；
- $Q$中两个元素的积、或$N$中两个元素的积，都属于$Q$；而从两者中各取一个元素，其积属于$N$；
- $-1$（即生成元的$(p - 1)/2$次幂）属于$Q$当且仅当$p \equiv 1 \pmod 4$。

对于二进制码，我们需要$2 \in Q$。这在什么时候成立？设$\beta$是$\mathbb{F}_{p^2}$中阶为8的元素。它存在，因为8整除$p^2 - 1$。令$\gamma = \beta + \beta^{-1}$。由于$\beta^4 = -1$，有$\beta^2 + \beta^{-2} = \beta^{-2}(\beta^4 + 1) = 0$。所以$\gamma^2 = 2$，而2是模$p$的平方当且仅当$\gamma \in \mathbb{F}_p$，即当且仅当$\gamma^p = \gamma$。现在$\gamma^p = \beta^p + \beta^{-p}$。当$p \equiv \pm 1 \pmod 8$时，这等于$\gamma$；当$p \equiv \pm 3 \pmod 8$时，它等于$\beta^3 + \beta^{-3} = \beta^4 (\beta^{-1} + \beta) = -\gamma \ne \gamma$。所以$2 \in Q$当且仅当$p \equiv \pm 1 \pmod 8$。

## 这些码

::: definition def:cycc-qr (二次剩余码)
设$p \equiv \pm 1 \pmod 8$为素数，并设$\alpha$在$\mathbb{F}_2$的一个扩张中的阶为$p$。长度为$p$的二元**二次剩余码**是定义集（关于$\alpha$）为$Q$或$N$的长度为$p$的二元循环码。
:::

::: lean def:cycc-qr
:::

::: proposition prop:cycc-qr-dimension (维数与等价) {lean="none: rests on thm:cycc-zeros"}
设$p \equiv \pm 1 \pmod 8$为素数。集合$Q$和$N$是模$p$的2-分圆陪集的并。长度为$p$的两个二次剩余码维数都是$(p + 1)/2$，二者等价，且都包含字$11 \dots 1$。另选$\alpha$会得到同样的两个码。
:::

::: proof
由于$2 \in Q$，乘积$2Q$和$2N$分别等于$Q$和$N$。所以两者都是陪集的并，由@thm:cycc-zeros可知维数为$p - (p - 1)/2$。字$11 \dots 1$在每个$j \ne 0$处的变换都为0。由于$0 \notin Q \cup N$，它同时属于两个码。

设$C$的定义集为$Q$，且$u \in N$。将每个位置$i$上的字母移至位置$ui$。单词$c$变为$c'(x) = \sum_i c_i x^{ui}$，其变换为
$$ C'_j = \sum_i c_i \alpha^{uij} = C_{uj} . $$ {#eq:cycc-multiplier}
对于$j \in N$，有$uj \in Q$，所以$C'_j = 0$。因此$c'$属于定义集为$N$的码。两个码维数相同，所以该置换把一个码映到另一个码上。

若$\alpha' = \alpha^u$，则关于$\alpha$的定义集$Q$变为关于$\alpha'$的$u^{-1} Q$。后者是$Q$或$N$。
:::

对于$p = 7$，有$Q = \{1, 2, 4\} = K_1$，这些码是两个$[7, 4]$汉明码。对于$p = 23$，集合$Q$是$K_1$（@fig:cycc-qr），这些码是由@eq:cycc-golay-g给出的循环戈莱码，以及生成多项式反向的那个码。对于$p = 31$，2的阶为5，所以$Q$是三个陪集的并。

::: figure fig:cycc-qr {fig=d5-cycc-qr width=0.6}
模 23 的余数在圆上。填满的点是 11 个非零平方数，路径每次乘以 2。它经过每一个平方数。
:::

## 平方根界

两个码中都存在奇数重量的字，因为$11 \dots 1$的重量为$p$。

::: theorem thm:cycc-square-root (平方根界) {lean="none: rests on prop:cycc-qr-dimension"}
设$C$是素数长度$p$的二元二次剩余码，设$d$是码字的最小奇数重量。则$d^2 \ge p$。若$p \equiv 3 \pmod 4$，则还有$d^2 - d + 1 \ge p$。
:::

::: proof
设$C$的定义集为$Q$；当$N$时，交换下面两个集合。设$c \in C$具有奇数重量$d$，设$u \in N$，并设$c'$是在$R_p$中取值为$c'(x) = \sum_i c_i x^{ui}$的字。由@eq:cycc-multiplier，它的变换在$N$上为0。所以$R_p$中的乘积$w = c c'$对所有$j \ne 0$都有变换$W_j = C_j C'_j = 0$（@prop:ffc-convolution）。在$j = 0$处，$\mathbb{F}_2$中有$W_0 = c(1) c'(1) = d^2 = 1$。字$11 \dots 1$具有相同的变换，因为$p$是奇数。所以由@thm:ffc-fourier-inverse
$$ c(x) \, c'(x) = 1 + x + \dots + x^{p-1} \quad \text{in } R_p . $$
左边是$d^2$个$x$的幂的和。所有$p$次幂都出现，因此$d^2 \ge p$。

若 $p \equiv 3 \pmod 4$ 成立，则 $-1 \in N$ 成立，且可取 $u = -1$。$d^2$ 的指数是 $i - i'$ 与 $c_i = c_{i'} = 1$ 位置之差。$d$ 与 $i = i'$ 配对均得到指数 0。因此至多出现 $1 + d^2 - d$ 个不同的指数。
:::

该定理涉及最小奇数权。第6.7节说明它是最小距离。

对于$p = 23$，值$d = 5$给出$5^2 - 5 + 1 = 21 < 23$。因此$d \ge 6$，又因为$d$是奇数，所以$d \ge 7$。这是戈莱码的最小距离。

## 这些程序

`examples/D5/cyclic`中的函数`Residue`不用域扩张就能找到这些码。

::: algorithm alg:cycc-qr (两个二次剩余码)
1. 输入：一个质数$p \equiv \pm 1 \pmod 8$
2. 计算平方$i^2 \bmod p$（$1 \le i < p$）组成的集合$Q$，以及其他非零剩余组成的集合$N$
3. 若$p \equiv 1 \pmod 8$，则$\varepsilon \leftarrow 1$；若$p \equiv 7 \pmod 8$，则$\varepsilon \leftarrow 0$
4. 对于$B = Q$和$B = N$：输出$\gcd \bigl( \varepsilon + \sum_{i \in B} x^i, \ x^p - 1 \bigr)$
:::

为什么成立？设$a(x) = \sum_{i \in Q} x^i$和$b(x) = \sum_{i \in N} x^i$。因为$2Q = Q$，所以$a(\alpha^j)^2 = a(\alpha^{2j}) = a(\alpha^j)$，于是所有值都在$\mathbb{F}_2$中。这个值只取决于包含$j$的集合：是$Q$、$N$还是$\{0\}$。当$j \ne 0$时，有$a(\alpha^j) + b(\alpha^j) = \sum_{i \ne 0} \alpha^{ij} = 1$，而乘以$u \in N$会交换$a$和$b$。所以$a$在一个集合$Q$、$N$上取 0，在另一个集合上取 1。在$j = 0$处，值$\varepsilon + (p - 1)/2$在$\mathbb{F}_2$中为 1。因此$\varepsilon + a$是其中一个码的生成幂等元，$\varepsilon + b$是另一个码的生成幂等元，而@eq:cycc-gcd给出生成多项式。

为了找出最轻的权值，`MinWeights`按格雷码的顺序遍历全部$2^k$个码字。当$p = 47$时，一共有$2^{24}$个码字。`TestResidue`得到这个表。

| $p$ | $k$ | 由界得到的最大奇 $d$ | 最小奇权值 | 大于 0 的最小偶权值 |
| --- | --- | --- | --- | --- |
| 7 | 4 | 3 | 3 | 4 |
| 17 | 9 | 5 | 5 | 6 |
| 23 | 12 | 7 | 7 | 8 |
| 31 | 16 | 7 | 7 | 8 |
| 41 | 21 | 7 | 9 | 10 |
| 47 | 24 | 9 | 11 | 12 |

这个界对前四个质数都精确，但对 41 和 47 不精确（@fig:cycc-sqrt）。

::: figure fig:cycc-sqrt {fig=d5-cycc-sqrt width=0.85}
平方根界向上取整到奇数，以及二元二次剩余码的真实最小距离，其中$p \le 47$。曲线是$\sqrt{p}$。
:::

同样的构造在$\mathbb{F}_q$上成立，只要质数$q \ne p$是模$p$的平方。当$q = 3$且$p = 11$时，有$3 \equiv 5^2$，定义集$Q = \{1, 3, 4, 5, 9\}$给出一个$[11, 6]_3$码。`TestTernaryGolay`求得最小距离为 5。由 Pless 的定理 [@pless1968]，它等价于三元戈莱码$\mathcal{G}_{11}$。

::: check chk:cycc-qr
1. 对于哪些素数 $p < 100$ 且 $p > 47$，存在二元二次剩余码？
2. 质数$p = 103$模 8 余 7。平方根界对最小奇权值说明了什么？
3. $d^2 \ge p$的证明在哪里用到了$d$是奇数这一条件？
:::
