---
title: 图灵机与寄存器机
---

带上的寄存器

## 磁带上的寄存器

图灵机把程序的寄存器$R_0, \dots, R_m$按一元表示依次保存，每个块后有一个分隔符$\#$，左端有一个标记$\$$，如@fig:turm-regm-on-tape所示：
$$ \$\ 1^{r_0}\ \#\ 1^{r_1}\ \#\ \cdots\ \#\ 1^{r_m}\ \# . $$ {#eq:turm-registers}
对于各寄存器$3, 2, 0, 1$，纸带为$\$111\#11\#\#1\#$。存放$0$的寄存器是一个空块，即两个相邻的分隔符。

::: figure fig:turm-regm-on-tape {fig=f5-turm-regm-on-tape width=1.0}
磁带上的$R_0 = 3$、$R_1 = 2$、$R_2 = 0$和$R_3 = 1$个寄存器，以分隔符分隔的单数形式排列。下方，执行$\mathrm{inc}(2)$之后的磁带情况是：在$R_2$块的开头放入一个$1$，并使其右侧的所有单元格向右移动一位。
:::

::: algorithm alg:turm-from-regm (将注册程序编译为图灵机)
1. 一个用于$k$个变量函数的程序$P = I_1, \dots, I_n$，命名寄存器为$R_0, \dots, R_m$
2. 建立阶段：在$1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$上，在每个块之间的空白处以及最后一个块之后写上$\#$。为寄存器$R_{k + 1}, \dots, R_m$加上$\#$。向后走，在左侧写上$\#\$$，即$R_0$的空块；然后在$\$$右侧一格进入$I_1$的状态
3. $\mathrm{inc}(r)$：经过$r$个分隔符；在$R_r$块的第一格写上$1$，并把带上其余部分右移一格，同时把一个符号保持在状态中。走回$\$$，进入下一条指令的状态
4. $\mathrm{dec}(r, j)$：经过$r$个分隔符。遇到$\#$时该块为空，因此向后走并进入$I_j$的状态。遇到$1$时，将其标记为$X$，并向后走到$\$$。将纸带从$\$$到该标记的单元右移一格，从而删除$1$，并进入下一条指令的状态
5. $\mathrm{halt}$，或$1, \dots, n$之外的数：除$R_0$的块外擦除每个块，擦除$\$$和分隔符，并在$R_0$的第一个$1$处停机
:::

::: theorem thm:turm-simulates-regm (图灵机模拟了寄存器机。) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
对于每一个程序$P$和每一个$k$，机器$M_P$计算的是函数@alg:turm-from-regm的偏函数$\varphi^{(k)}_P$，该偏函数有$k$个参数且$P$可计算。因此，每一个可计算的偏函数都是图灵可计算的。
:::

::: proof
若纸带上只有@eq:turm-registers而别无其他，则称$M_P$的一个格局与$P$的格局$(\ell; r_0, \dots, r_m)$*同步*。其状态必须是启动$I_\ell$的状态，且读写头位于$\$$右侧的单元。建立阶段之后，$M_P$与$P$运行的起始格局$(1; 0, x_1, \dots, x_k, 0, \dots, 0)$同步。

设$M_P$与$c$同步，且$c$不停机。若$I_\ell = \mathrm{inc}(r)$，则计数分隔符的状态停在$R_r$的块的第一个单元上。移位在那里写入$1$，并将后面每个符号向右移动一格，因此$R_r$的块增加一个$1$，而其他块长度不变。向后走停在$\$$上，机器进入$I_{\ell + 1}$的状态：它与下一个格局$c'$同步。若$I_\ell = \mathrm{dec}(r, j)$且$r_r = 0$，机器在$R_r$的块开始处找到$\#$，并在纸带不变的情况下进入$I_j$的状态。若$r_r > 0$，它将该块的一个$1$标记出来，移位则把$\$$以及直到该标记的每个单元向右移动一格。被标记的单元接收其左侧的符号，该块失去一个$1$。每种情形都只需有限步，因此由归纳法，$M_P$经过与$c_0, c_1, c_2, \dots$同步的格局。

Go 函数$P$按$r_0$的方式模拟。对 Add，它构造一台有$R_0$个状态、$M_P$行的机器，运行$P$步后在$1^{r_0}$上停机，结果为$M_P$。测试@def:turm-computable编译了第1章的十二个程序，其中包括 Mult、Div、Rem 以及拆对的两个部分。它检查某个范围内的所有输入。这十二个程序中，Loop 和 HaltsIfEven 的运行并不总能停机。每条指令耗费的步数与磁带长度同阶，所以这种模拟很慢，但这里速度并不重要。
:::

Go函数`FromRegm`执行@alg:turm-from-regm。在Add操作中，它构建一台具有$56$个状态和$140$行的机器，经过$328$步后，在$111 \sqcup 11$处停止，最终结果为$11111$。测试`TestFromRegm`编译了第一章中的十二个程序，其中包括Mult、Div、Rem以及拆对的两个部分。它检查所有输入直到某个界限。十二个程序中的两个——Loop和HaltsIfEven——其运行过程并不总是终止。每条指令消耗的步骤数量与磁带长度成正比，因此模拟过程较慢，但此处速度并不重要。

## 一条带上有两个数

反过来，寄存器机可以保存图灵机的磁带。将磁带字母表编号为$\Gamma = \{ \gamma_0, \gamma_1, \dots, \gamma_{d - 1} \}$，用$\gamma_0 = \sqcup$和$d \ge 2$，并将每个符号读作其索引的数字。在头部处剪断磁带。从头部向右的单元格，向外读取，构成一个以$d$为底的数$R$的各位数字，最低位位于头部下方。头部左侧的单元格，向外读取，构成一个数$L$的各位数字。由于除有限多个单元格外其余都是空白的，因此$L$和$R$是自然数。

头读取数字$a = R \bmod d$。写入数字$b$会将$R$变为$R - a + b$。向右移动会使头下的数字移至左半部分，向左移动则使左半部分的第一个数字移至头下：
$$ \text{right:}\quad L' = dL + b,\quad R' = \Bigl\lfloor \frac{R - a + b}{d} \Bigr\rfloor ; \qquad \text{left:}\quad L' = \Bigl\lfloor \frac{L}{d} \Bigr\rfloor,\quad R' = d\,(R - a + b) + (L \bmod d) . $$ {#eq:turm-move-numbers}
@fig:turm-tape-as-numbers在底数$3$中向右移动一步。

::: figure fig:turm-tape-as-numbers {fig=f5-turm-tape-as-numbers width=1.0}
带子上有两个以$3$为底的数字，空白处作为数字$0$。上方，头左侧的细胞$1, 2$表示$L = 2 + 1 \cdot 3 = 5$，头右侧的细胞$1, 0, 2$表示$R = 1 + 0 \cdot 3 + 2 \cdot 9 = 19$，头读取$19 \bmod 3 = 1$。机器写入$2$并向右移动。下方，$L' = 3 \cdot 5 + 2 = 17$和$R' = (19 - 1 + 2) \operatorname{div} 3 = 6$。
:::

::: theorem thm:turm-regm-simulates (一台寄存器机模拟一台图灵机) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
对于每一个计算部分函数 $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ 的图灵机 $M$，都存在一个寄存器程序来计算 $f$。因此，每一个图灵可计算的部分函数都是可计算的。
:::

::: proof
我们编写一个宏程序，它转换成程序@prop:rgm-macro。它把$L$和$R$保存在两个寄存器中，把$M$的状态保存在程序所在行的行号中。乘以和除以常数$d$分别可由@prop:rgm-mult和@prop:rgm-div计算，余数$x - d \lfloor x / d \rfloor$也可以，因此公式@eq:turm-move-numbers是宏程序中的几行。

1. *输入。* 从$x_1, \dots, x_k$开始，程序计算$R$。这个数的数字来自$1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$，其中数字$1$来自符号$1$。从$x_k$到$x_1$，程序把$R$乘以$d$，再加上$1$；每循环$x_i$次就做一次乘法，并在两个块之间乘以$d$一次，以表示空格。程序设置$L = 0$。
2. *一步。* 每个状态$q$对应一段程序。它计算$a = R \bmod d$，然后通过检验$a$是否为$0, 1, \dots, d - 1$，转到负责状态对$(q, a)$的程序段。如果$\delta(q, a) = (b, D, p)$，这段程序就为$b$和$D$计算@eq:turm-move-numbers，然后转到状态$p$对应的程序段。如果$\delta(q, a)$未定义，就转到输出。
3. *输出。* 当$M$停机时，从头开始读$1^y$，其余格子为空，此时$R$的数字是$y$个1，后面接着0。程序在$R$的底部数出$1$，每次除以$d$，最后停机，$y$在$R_0$中。

考虑程序首次进入某个状态的时刻（整体第$(t+1)$次）。由对$t$的归纳可知，$L$和$R$则是$M$在执行$t$步后磁带的两部分，此时的状态为$M$。因此，程序恰好在$M$停止时停止，且$f(x_1, \dots, x_k)$处于$R_0$中。
:::

::: theorem thm:turm-equivalence (图灵机与寄存器机一致。) {lean="none: the proof needs the two simulations, which this library has not stated yet"}
部分函数$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$是图灵可计算的，当且仅当它在@def:rgm-computable的意义下可计算。
:::

::: proof
@thm:turm-simulates-regm给出一个方向，@thm:turm-regm-simulates给出另一个方向。
:::

对词上的函数也一样。字母表$\Sigma$上的词可以按@prop:rgm-strings的双射表示法表示成数，两台机器可以互相转换这两种形式。从现在起，“可计算”可以指这两种意义中的任一种，本书选择能使论证更简短的那种机器。

## 两个寄存器就足够了

@thm:turm-regm-simulates的程序使用固定数量的寄存器，输入多大都一样。明斯基证明，只要输入和输出按@minsky1961编码，两个寄存器就够了。

::: proposition prop:turm-two-counters (两个寄存器就足够了) {lean="none: the proof codes the registers in one number and simulates the machine, and it is long"}
对于每一个可计算的部分函数$f \colon \mathbb{N} \rightharpoonup \mathbb{N}$，都存在一个程序，具有如下性质：它仅使用$R_0$、$R_1$以及一个用于跳转的寄存器$z$，该寄存器值永不增加；当该程序在输入$2^x$上运行时，恰好在$f(x) \downarrow$成立时停止，并以$2^{f(x)}$处于$R_0$的状态结束。
:::

我们简述证明。设$P$用寄存器$R_0, \dots, R_m$计算$f$，并设$p_0 = 2$、$p_1 = 3$、$p_2 = 5$……是质数。双寄存器程序把一个寄存器用来存数$N = p_0^{r_0} p_1^{r_1} \cdots p_m^{r_m}$，另一个作暂存。程序$\mathrm{inc}(i)$把$N$乘以$p_i$：它把$N$搬到暂存寄存器，每搬走一个单位，就加上一个$p_i$。程序$\mathrm{dec}(i, j)$检验$p_i$是否整除$N$：它把$N$搬到暂存寄存器，同时反复除以$p_i$，并用程序当前所在行的行号记录余数，这只需要$p_i$行。若余数为$0$，商就是$N / p_i$；否则再乘回去，加上余数，然后跳转。开始时，程序把$2^x$变成$3^x$，即$r_1 = x$的编码；结束时，它把最后一个寄存器的编码变成$2^{r_0}$。@exr:turm-minsky要求写出细节。编码很重要：从$x$本身开始的双寄存器程序会弱得多。本书之后不再使用双寄存器形式，但它说明机器所需的东西可以多么少。

::: check chk:turm-equivalence
1. 写出寄存器$R_0 = 0$、$R_1 = 2$、$R_2 = 1$对应的磁带@eq:turm-registers。$\mathrm{dec}(1, j)$之后是什么？
2. 以$3$为进制，当$L = 5$、$R = 19$如@fig:turm-tape-as-numbers所示时，机器写入$0$并向左移动。用@eq:turm-move-numbers计算$L'$和$R'$，并在磁带上核对。
3. 双寄存器程序为寄存器$r_0 = 1$、$r_1 = 0$、$r_2 = 2$记下的是哪个数$N$？$\mathrm{inc}(1)$之后$N$是多少？
:::
