---
title: 编程
---

一个寄存器保存一个自然数，而算法要处理数对、列表、字符串和公式。本节把所有这些对象都编码成单个数字，使得程序能生成编码并读出它的各部分。此后，只要编码上的对应函数可计算，列表或字符串上的函数就可计算，本卷也只用数字来工作。

## 配对

F1 用配对计算了$\mathbb{N}^2$
$$ \pi(m, n) = T(m + n) + n, \qquad T(d) = \frac{d(d + 1)}{2}, $$ {#eq:rgm-pairing}
并证明了$\pi \colon \mathbb{N}^2 \to \mathbb{N}$是双射（@prop:card-pairing）。满足$m + n = d$的数对构成网格的第$d$条对角线。它们依次得到从$T(d)$到$T(d) + d = T(d + 1) - 1$的$d + 1$个数，顺序为$(d, 0), (d - 1, 1), \dots, (0, d)$。所以按编号排列的数对组成@fig:rgm-pairing的路径：从$(m, n)$出发，下一个数对是
$$ \operatorname{next}(m, n) = \begin{cases} (m - 1, n + 1) & \text{if } m > 0, \\ (n + 1, 0) & \text{if } m = 0, \end{cases} $$
并且 $\pi(\operatorname{next}(m, n)) = \pi(m, n) + 1$。例如 $\pi(2, 1) = T(3) + 1 = 7$ 和 $\pi(3, 5) = T(8) + 5 = 41$。

逆由两个分量函数$\pi_1$和$\pi_2$组成，对每个$z$都有$z = \pi(\pi_1(z), \pi_2(z))$。要计算它们，先找$z$所在的对角线$d$，即满足$T(d) \le z$的最大$d$。然后计算$n = z - T(d)$和$m = d - n$。

::: algorithm alg:rgm-pair (配对与解配)
1. 配对：输入 $m, n$；返回 $T(m + n) + n$
2. 解配：输入$z$；$d \leftarrow 0$；当$T(d + 1) \le z$时，$d \leftarrow d + 1$
3. $n \leftarrow z - T(d)$, $m \leftarrow d - n$; 返回 $(m, n)$
:::

```go file=examples/F5/regm/code.go region=unpair
d := 0
for T(d+1) <= z {
    d++
}
n = z - T(d)
return d - n, n
```

::: figure fig:rgm-pairing {fig=f5-rgm-pairing width=1.0}
左：点$(m, n)$带着它的编号$\pi(m, n) = T(m + n) + n$。路径沿每条对角线$m + n = d$从$(d, 0)$走到$(0, d)$，然后跳到$(d + 1, 0)$；路径上的第$z$个点就是编号为$z$的数对。右：程序 UnpairFst 把点保存在$R_0$和$R_2$中，并沿着路径走$z$步，每一步对应$R_1$增加一。
:::

::: theorem thm:rgm-pairing-computable (这个配对是可计算的) {lean="none: the proof needs programs for multiplication and division, which this library has not stated yet"}
配对$\pi \colon \mathbb{N}^2 \to \mathbb{N}$及其分量$\pi_1, \pi_2 \colon \mathbb{N} \to \mathbb{N}$都是可计算的函数。
:::

::: proof
对于$\pi$，宏程序
$$ \begin{array}{ll} 1 & \mathrm{copy}(2, 0) \\ 2 & R_3 \leftarrow \mathrm{Add}(R_1, R_2) \\ 3 & R_0 \leftarrow \mathrm{Add}(R_0, R_3) \\ 4 & \mathrm{dec}(3, 6) \\ 5 & \mathrm{goto}\ 3 \\ 6 & \mathrm{halt} \end{array} $$
将$n$放入$R_0$，将$d = m + n$放入$R_3$。接着，第3行到第5行把$d$、$d - 1$、……、$1$依次加到$R_0$上，当$R_3$等于$0$时停止。所以，$R_0$在$n + T(d) = \pi(m, n)$处终止。由@prop:rgm-macro可知，$\pi$是可计算的。

对于$\pi_1$，@fig:rgm-pairing中的程序UnpairFst从配对$(R_0, R_2) = (0, 0)$开始，也就是编号为$0$的配对，$R_1$每增加一个单位，就沿配对走一步：
$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 9) & \quad & 6 & \mathrm{dec}(2, 1) \\ 2 & \mathrm{dec}(0, 5) & & 7 & \mathrm{inc}(0) \\ 3 & \mathrm{inc}(2) & & 8 & \mathrm{dec}(3, 6) \\ 4 & \mathrm{dec}(3, 1) & & 9 & \mathrm{halt} \\ 5 & \mathrm{inc}(2) & & & \end{array} $$
若$R_0 > 0$，指令2至4从$(m, n)$变为$(m - 1, n + 1)$。若$R_0 = 0$，指令2跳转到指令5，指令5至8把$1$加到$R_2$上，再把$R_2$移入$R_0$，于是$(0, n)$变为$(n + 1, 0)$。由$\pi(\operatorname{next}(m, n)) = \pi(m, n) + 1$并结合归纳法可知，走$z$步后，这个配对就是编号为$z$的配对，且$R_1 = 0$。因此，运行停止时，$\pi_1(z)$在$R_0$中，$\pi_2(z)$在$R_2$中。程序UnpairSnd以$\mathrm{clear}(0)$结束，并把$R_2$移入$R_0$，所以它计算的是$\pi_2$。
:::

$\pi$的宏程序展开后包含$96$条指令，在输入$3, 4$时经过$4389$步后停止，状态为$\pi(3, 4) = 32$。UnpairFst 在输入$7$上经过$47$步后停止，状态为$2$；UnpairSnd 经过$56$步后停止，状态为$1$，因为$7 = \pi(2, 1)$。

Mathlib采用了一种不同的配对方式`Nat.pair`，其中`Nat.pair 3 5 = 28`，而$\pi(3, 5) = 41$。任何一个程序可计算、且其逆映射也可由程序计算的双射$\mathbb{N}^2 \to \mathbb{N}$，也同样适用。本章的Lean练习采用了Mathlib的配对方式。

## 有限序列

F2用数$p_1^{a_1 + 1} \cdots p_k^{a_k + 1}$给序列$(a_1, \dots, a_k)$编码，其中$p_i$是第$i$个素数（@def:inc-godel-number）。这种编码是单射，但大多数数都不是任何序列的码：从$0$到$200$的数中，只有$27$个是。本章用配对给序列编码，每个数都恰好是一个序列的码。

::: theorem thm:rgm-sequence-coding (序列编码) {lean="none: the proof needs the computable pairing, which this library has not stated yet"}
把有限自然数序列的码定义为
$$ \operatorname{code}() = 0, \qquad \operatorname{code}(a_1, a_2, \dots, a_k) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_k)) \quad (k \ge 1). $$
1. 映射$\operatorname{code}$是从自然数有限序列集合到$\mathbb{N}$的双射。
2. 对于每一个$k$，函数$(a_1, \dots, a_k) \mapsto \operatorname{code}(a_1, \dots, a_k)$是可计算的。
3. 序列$\operatorname{lh}(z)$的长度是$z$的可计算函数，其第$i$项$\operatorname{entry}(z, i)$也是$z$的可计算函数，当$i = 0$或$i > \operatorname{lh}(z)$时取值为$0$。
:::

::: proof
1. 我们对$z$进行强归纳，证明$z$恰好是一个序列的码。空序列是唯一以$0$为码的序列，因为其他每个码都至少为$1$。设$z \ge 1$，并设$(h, w) = (\pi_1(z - 1), \pi_2(z - 1))$是唯一满足$\pi(h, w) = z - 1$的数对。序列$(a_1, \dots, a_k)$的码为$z$当且仅当$k \ge 1$、$a_1 = h$且$\operatorname{code}(a_2, \dots, a_k) = w$。由于$w \le \pi(h, w) = z - 1 < z$，由归纳假设可知，码为$w$的序列恰好有一个，从而码为$z$的序列也恰好有一个。
2. 对于固定的$k$，该码由$k$层嵌套配对组成，每层配对之后再加$\mathrm{inc}$。一个宏程序通过调用@thm:rgm-pairing-computable中$\pi$的程序来计算它，因此@prop:rgm-macro适用。
3. 长度表示从$z$到$\pi_2(z - 1)$能够重复经过的次数，直到到达$0$为止。宏程序
$$ 1\ \mathrm{dec}(1, 5),\quad 2\ \mathrm{inc}(0),\quad 3\ R_1 \leftarrow \mathrm{UnpairSnd}(R_1),\quad 4\ \mathrm{goto}\ 1,\quad 5\ \mathrm{halt} $$
它以$R_0$为计数器执行这一操作；由于$\pi_2(z - 1) < z$，程序停机。对于入口，一个宏程序在$R_1$中放入$z$，在$R_2$中放入$i$，然后从$R_1$中减去$1$。只要$i > 1$成立，就把$R_1$换成$\pi_2(R_1)$，并从它和$R_2$中各减去$1$。然后把$\pi_1(R_1)$放入$R_0$。当$R_1$比$i$先变成$0$，或者$i = 0$成立时，它停机，结果为$0$。程序包中的 EntryMacro 就是这一程序。
:::

@fig:rgm-prime-powers比较序列$(1, 0, 2)$的两种码。迭代配对从末尾往前做：$1 + \pi(2, 0) = 4$，然后$1 + \pi(0, 4) = 15$，再然后$1 + \pi(1, 15) = 152$。

::: figure fig:rgm-prime-powers {fig=f5-rgm-prime-powers width=1.0}
序列$(1, 0, 2)$的两种码。上图：F2用素数幂给出的码，$2^{1 + 1} \cdot 3^{0 + 1} \cdot 5^{2 + 1} = 1500$。下图：本章从末尾往前迭代配对给出的码，$4$，然后$15$，再然后$152$。用配对编码时，每个数都恰好是一个序列的码；而从$0$到$200$的数中，用素数幂编码时只有$27$个是序列的码。
:::

## 字符串

字母表$\{ 1, 2, \dots, b \}$上的字符串是有限个字母组成的序列，所以可以用@thm:rgm-sequence-coding给它编码。一种更简短的编码把字符串写成$b$进制数，用数字$1, \dots, b$代替$0, \dots, b - 1$。这就是*$b$进制双射记法*：
$$ \operatorname{str}_b(c_1 c_2 \cdots c_k) = c_1 b^{k - 1} + c_2 b^{k - 2} + \dots + c_k, $$
空字符串的编码是$0$。例如$\operatorname{str}_2(121) = 4 + 4 + 1 = 9$和$\operatorname{str}_3(31) = 9 + 1 = 10$。当允许数字$0$时，如同普通的$b$进制一样，字符串$1$和$01$会得到相同的编码。如果不允许，则编码是一一对应的关系。

::: proposition prop:rgm-strings (字符串作为数字)
设 $b \ge 1$。
1. 映射$\operatorname{str}_b$是从$\{ 1, \dots, b \}$上的字符串到$\mathbb{N}$的双射。
2. 码为$z > 0$的字符串的最后一个字母是$c = ((z - 1) \bmod b) + 1$，其余字符串的码是$(z - c)/b$。在末尾加上字母$c$，会把码$z$变为$bz + c$。
3. 这些函数（关于$z$的函数、字符串的长度，以及两个字符串拼接的码）都是关于码的可计算函数。
:::

::: proof
第1和第2部分。对于$z > 0$，码为$z$的字符串的最后一个字母$c$满足$c \equiv z \pmod b$和$1 \le c \le b$，并且只有$c = ((z - 1) \bmod b) + 1$满足这两条。其余部分的码是$(z - c)/b < z$。对$z$进行强归纳，如@thm:rgm-sequence-coding中那样，可知每个码恰好对应一个字符串。在末尾加上$c$，相当于把前面各位的值乘以$b$，再加上$c$。
3. 第2部分的函数使用$\bmod$、除法、减法、乘法和加法，这些运算由@prop:rgm-div及其之前的程序计算，@prop:rgm-macro则把它们组合起来。长度是从一个码开始，能在到达$0$之前去掉多少次最后一个字母。把$u$和$v$拼起来，得到的码是$\operatorname{str}_b(u) \cdot b^{|v|} + \operatorname{str}_b(v)$，其中只用到乘积、幂和加法。
:::

::: lean prop:rgm-strings
:::

所以，按定义，从字符串到字符串的函数是可计算的，当且仅当它在码上对应的函数是可计算的。由第3部分可知，码的选择无关紧要：在两种这样的码之间转换本身就是可计算的。当$b = 1$时，字符串的码就是它的长度，字符串$1^x$是$x$的一元表示，也就是第2章图灵机的输入。

::: check chk:rgm-coding
1. 计算 $\pi(4, 0)$、$\pi(0, 4)$，以及编号为 $20$ 的数对。
2. 哪个序列的码是$3$，哪个序列的码是$5$？
3. 对字符串$1$、$2$、$11$、$12$、$21$、$22$、$111$求$\operatorname{str}_2$。$\{ 1, 2 \}$上的哪个字符串的码是$13$？
:::
