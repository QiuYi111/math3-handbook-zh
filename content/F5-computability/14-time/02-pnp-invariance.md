---
title: 多项式不变性
---

多项式时间在多带机和寄存器程序上是相同的，但当乘法只需一步时则不同。

::: definition def:pnp-time-class (时间类别)
一台图灵机*判定*$A \subseteq \{ 0, 1 \}^*$，若它对每个字$w$都停机，当$1$时磁头下为$w \in A$，当$0$时为$w \notin A$。$\mathrm{TIME}(t)$是由单带机$M$判定的集合类，其中$t_M(n) = O(t(n))$，并且
$$ \mathrm{P} = \bigcup_{k \ge 1} \mathrm{TIME}(n^k) . $$
:::

::: lean def:pnp-time-class
:::

## 多条带

::: theorem thm:pnp-multitape (多条带带来平方开销) {lean="none: the proof builds a simulation of several tapes on one and counts its steps, and it is long"}
设$M$有$k$条带，判定$A$，且$t = t_M(n) \ge n \ge 1$。那么一台单带机在长度为$n$的字上判定$A$，最多用$(t + 1)(4t + 2k + 5) + 2t + 3 + c\,t$步，其中$c$为常数。因此$A \in \mathrm{TIME}(t^2)$，且若机器允许多条带，P 不变。
:::

::: proof
取@thm:turm-multitape中$M'$放入@eq:turm-square-bound所使用的$n \le t$。清理过程最多需要$c_0(n + t) \le 2c_0 t$步，因此$c = 2c_0$成立。由于$t \ge 1$，该上界不超过$(4k + 23 + c) t^2$。
:::

平方一般不能去掉：Pal₂ 需要$3n + 4$步，而由@thm:kolm-palindromes可知，判定回文的每台单带机都需要 $n^2$ 量级的时间。

## 寄存器程序

::: theorem thm:pnp-register-cost (注册程序与机器) {lean="none: this library has no cost model for register programs with arithmetic yet"}
输入和输出都是二进制数，没有前导零，空词用$0$表示，输入的长度为$n$。

1. 对于每个带算术运算的寄存器程序$P$，都存在一台多带机$M$和一个常数$c$，使得$M$停机当且仅当$P$停机，且输出相同。如果$P$的运行成本为对数成本$C$，那么$M$最多用$c(n + C)^2$步。
2. 对于每台单带机$M$，都存在一个不含$\mathrm{mul}$的寄存器程序$P$和一个常数$c$，使得$P$停机当且仅当$M$停机，且$M$的带内容被编码在其寄存器中。若$M$需要$t$步，则$P$的单位成本至多为$c(n + t + 1)$，对数成本至多为$c(n + t + 1)^2$。
:::

::: proof
1. $M$把每个寄存器按二进制单独存一条带，最低位在前，另用三条工作带。代价为$\lambda$的指令先把操作数复制到工作带，以免$i = j$造成干扰。一次带进位或借位的扫描可完成$\mathrm{inc}$、$\mathrm{dec}$、$\mathrm{add}$、$\mathrm{sub}$或$\mathrm{half}$，最多需$c_0 \lambda$步。$\mathrm{mul}$对$R_k$的每一位，加上$R_j$的一个移位副本，最多需$\lambda$次扫描。输入和输出用$O(n + C + 1)$步，并且$\sum \lambda^2 \le (\sum \lambda)^2 = C^2$。
2. 我们依照@thm:turm-regm-simulates，取底数$d = 2^b \ge |\Gamma|$，并按@eq:turm-move-numbers中的数字$L$和$R$表示带。乘以$d$需要$b$条指令$\mathrm{add}(i, i, i)$，计算$\lfloor R / d \rfloor$需要$b$条指令$\mathrm{half}$，且$R \bmod d = R \mathbin{\dot -} d \lfloor R / d \rfloor$。$P$先把输入的数字从最低位起移入$R$，对每一位的索引$i$执行$R := d R + i$，共用$O(n)$条指令。随后$M$的每一步最多需要$c$条指令。非空白格至多分布在$n + t$个格中，所以每条指令的计费至多为$1 + 3b(n + t + 2)$。
:::

因此，结合两部分和@thm:pnp-multitape，一个集合属于 P 当且仅当有寄存器程序以对数成本判定它，且该成本不超过$n$的某个多项式。

## 单位成本

在单位成本下，$\mathrm{mul}$破坏了这一点，因为平方运算一步就使一个数的长度加倍。程序 Square 为
$$ \mathrm{inc}(2), \ \mathrm{inc}(2), \ \mathrm{dec}(1, 6), \ \mathrm{mul}(2, 2, 2), \ \mathrm{dec}(3, 3), \ \mathrm{add}(0, 2, 3), \ \mathrm{halt} , $$
其中$R_3 = 0$使$\mathrm{dec}(3, 3)$跳转至第$3$行。

::: proposition prop:pnp-unit-cost (单位成本不是多项式) {lean="none: this library has no cost model for register programs with arithmetic yet"}
在输入$n$上，Square 的单位成本为$3n + 4$，输出$2^{2^n}$，有$2^n + 1$个二进制位。计算二进制形式$n \mapsto 2^{2^n}$的每台图灵机，在输入$n$上至少需要$2^n + 1 - \ell(n)$步。
:::

::: proof
$r$经过第$3$至$5$行后，得到$R_1 = n - r$和$R_2 = 2^{2^r}$，每行三条指令。然后$\mathrm{dec}(1, 6)$跳转，$\mathrm{add}$把$R_2$复制到$R_0$，因此单位成本为$2 + 3n + 2$。输出有$2^n + 1$个非空白格，其中至多$\ell(n)$个格曾存放输入。每步写一个格。
:::

由于$\ell(n) \le 3n + 4$，单位成本的任何多项式都无法界定图灵机的时间，这与@thm:pnp-register-cost的对数成本不同。

在输入$10$上，`Run`给出 Square 的单位成本$34$和对数成本$4188$，输出有$1025$位数字（@fig:pnp-unit-cost）。

::: figure fig:pnp-unit-cost {fig=f5-pnp-unit-cost width=1.0}
对数刻度上 Square 在输入$n = 0, \dots, 10$上的情况。单位成本$3n + 4$增长缓慢，而输出的长度$2^n + 1$和对数成本都随$n$翻倍。
:::

**科巴姆-埃德蒙兹论题**认为，实际可解的问题正是 P 类问题 [@cobham1965; @edmonds1965]。像丘奇-图灵论题（@def:murec-church-turing）一样，它无法被证明。

::: check chk:pnp-invariance
1. 一台具有三带的机器运行时间为$5n^2 + n$。@thm:pnp-multitape对单带给出的指数是多少？
2. 为何@thm:pnp-register-cost的证明要先复制操作数？
3. 平方在输入$3$时的输出是多少，以及对应的单位成本是多少？
:::
