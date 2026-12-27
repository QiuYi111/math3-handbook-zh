---
title: 时钟
---

要精确地在$T(n)$步之后停止，机器必须先在至多约$T(n)$步内查明$T(n)$是多大。把$m \geq 1$的二进制表示记作$\operatorname{bin}(m)$，把它的长度记作$\ell(m) = \lfloor \log m \rfloor + 1$。

::: definition def:tihi-constructible (时间可构造函数) {lean="none: Mathlib has no such bounds"}
设函数$T \colon \mathbb{N} \to \mathbb{N}$满足$T(n) \geq n + 1$。如果某台机器能在等于函数值的时间内算出它，就称它为**时间可构造函数**。也就是说，对每个输入$x$，机器都在输出带上写出$\operatorname{bin}(T(|x|))$，并在$c \, T(|x|)$步内停机，其中$c$是常数。
:::

通常的界限都是这种形式，因为和与积保持这一性质。

::: proposition prop:tihi-constructible (可构造的界限) {lean="none: Mathlib has no such bounds"}
1. 如果$S$和$T$是时间可构造的，那么对每个$k \geq 1$，$S + T$、$S \cdot T$和$T^k$也都是时间可构造的。
2. 对$k \geq 1$，函数$n^k$、$n\lceil \log n \rceil$和$2^n$都是时间可构造的；它们各自在小于$n + 1$时取值为$n + 1$。
:::

::: proof
1. 在两条工作带上分别算出两个数，其间把输入头移回单元格$1$。这需要$O(S(n) + T(n))$步。把两个数相加还需$O(\ell(S(n)) + \ell(T(n)))$步。乘积用竖式乘法计算：对第一个数的每一位，加上第二个数的一个移位副本，共需$O(\ell(S(n)) \, \ell(T(n)))$步。由于$\ell(m) \leq m$，这些开销至多与结果同阶。对$T^k$，重复上述过程。
2. 机器从左到右读$x$，每读一个字母，就在一条工作带上的二进制计数器上加$1$。一次进位改变$f$位时，最多需要$2f$步；全部$n$次加法总共改变的位数少于$2n$（见D12，@thm:amz-counter）。所以执行$O(n)$步后，机器得到了$\operatorname{bin}(n)$。再对这些数做几次运算，就得到$\operatorname{bin}(n^k)$和$\operatorname{bin}(n + 1)$，输出其中较大的那个。这些运算需要$O(\log^2 n)$步，其中$k$是固定的。对$n \geq 2$，有$\lceil \log n \rceil = \ell(n - 1)$。于是机器先减$1$，再数出位数，然后乘以$n$。最后，$\operatorname{bin}(2^n)$以$1$开头，后面有$n$个 0；机器一边读输入，一边把它写出来。
:::

::: example ex:tihi-nlogn (用于$n\lceil \log n \rceil$的时钟)
设$|x| = 1000$。计数器达到$\operatorname{bin}(1000) = 1111101000$，其中有六个 1。由 D12 的精确计数，它共改变了$2 \cdot 1000 - 6 = 1994$位。数$999$有$10$位，所以$\lceil \log 1000 \rceil = 10$。乘积是$1000 \cdot 10 = 10\,000$，其二进制表示是$10011100010000$，有$14$位。所以经过几千步后，时钟就设好了。
:::

并非每个上界都是可构造的。@thm:tihi-gap给出了一个可计算但不可构造的上界，@exr:tihi-not-constructible要求证明这一点。

## 一台带时钟的机器

::: lemma lem:tihi-clock (一台机器的时钟) {lean="none: Mathlib does not count the steps of such machines"}
设$T$是时间可构造的，设$M$是任意一台机器。存在一台机器$M^T$，它在每个长度为$n$的输入$x$上都在$O(T(n))$步内停机。如果$M$在$T(n)$步内对$x$停机，那么$M^T$给出同样的答案；否则$M^T$拒绝$x$。$O(T(n))$中的常数只取决于$T$，与$M$无关。
:::

::: proof
$M^T$ 包含了 $M$ 的工作带以及用于时钟的额外带。它首先在时钟的带子上写入 $\operatorname{bin}(T(n))$，然后将输入头移回 $1$ 单元。接着它重复两个操作：从时钟中减去 $1$，以及在其他带子上执行一步 $M$。当 $M$ 停止时，它以 $M$ 作为答案停止运行；如果在时钟到达 $0$ 之前停止，则拒绝。

一次减法可能改变许多位。但从$T(n)$倒着数到$0$，改变的位数与从$0$数到$T(n)$相同，只是顺序相反。所以所有减法总共改变的位数少于$2 \, T(n)$，它们共需$O(T(n))$步。
:::

所以，按构造，对于$\mathrm{DTIME}(T)$中的每个集合，都有一台在时间$O(T(n))$内停机的机器判定它。这样就得到了$\mathrm{P}$中所有集合的一个列表。

::: proposition prop:tihi-clocked-list (P 中带时钟机器的列表) {lean="none: Mathlib has no machine with a clock"}
存在机器$P_1, P_2, \dots$和多项式$p_1, p_2, \dots$，使得对每个$j$，$P_j$的运行时间为$p_j$，而$\mathrm{P}$就是某些$P_j$可判定的集合构成的类。有一个算法能从$j$算出$P_j$的编码和多项式$p_j$。
:::

::: proof
对$k \geq 1$，令$T_k(n) = n^k + k$，于是$T_k(n) \geq n + 1$。由@prop:tihi-constructible的证明可知这个函数是可构造的，该证明也给出了计算它的机器。把正整数对$(i, k)$按$j = 1, 2, \dots$编号。若$j$是$(i, k)$的编号，就令$P_j$为@lem:tihi-clock中所述的机器$M_i^{T_k}$。引理的证明是构造性的，所以有一个算法能写出$P_j$的表。它还给出一个显式常数$c_k$，使得$P_j$的运行时间为$p_j(n) = c_k (n^k + k)$。

所以每个$P_j$都判定$\mathrm{P}$中的一个集合。反过来，设机器$M = M_i$用整数$a, c \geq 1$在时间$c \max(n^a, n + 1)$内判定$A$。取$k = a + 1 + 2c$。当$n \leq 1$时，时间至多为$2c \leq T_k(n)$。当$n \geq 2$时，有$\max(n^a, n + 1) \leq n^{a + 1}$和$n^{2c} \geq c$，所以时间至多为$n^k \leq T_k(n)$。于是，对应对$(i, k)$的机器$P_j$判定$A$。
:::

这个列表没有说明原来的机器$M_i$中哪些是快的。它把每台慢机器都砍掉。我们无法做得更好。

::: pitfall pit:tihi-which-are-fast (没有算法能找到哪些机器是快的)
没有算法能找到机器$M_1, M_2, \dots$中那些在多项式时间内运行的机器。设$M$是一台机器，$w$是一个字。构造一台机器$M'$，它在输入$x$上让$M$在$w$上运行$|x|$步。若$M$到那时还未停机，$M'$就停机；否则$M'$再运行$2^{|x|}$步。所以$M'$在多项式时间内运行，当且仅当$M$在$w$上不停机。于是，能找出快机器的算法将能判定停机问题，这与@thm:halt-halting矛盾。当证明必须遍历$\mathrm{P}$中的所有集合时，就用带时钟的列表。
:::

::: check chk:tihi-clocks
1. 为什么$T(n) = n + \lfloor \log(n + 1) \rfloor + 1$是时间可构造的？
2. 当计数器从$1024$减少到$0$时，有多少位数字发生变化？
3. 在@prop:tihi-clocked-list的列表中，有两个数$j$属于同一个集合$A$。这有问题吗？
:::
