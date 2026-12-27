---
title: SAT 需要时间或空间。
---

截至2026年12月25日，还没有人能对某个$\varepsilon > 0$证明：在@def:tihi-machine的机器上，$\mathrm{SAT}$需要时间$n^{1 + \varepsilon}$。但同时使用很少时间和很少空间的机器可以被排除。

## 模型与代码

本节中的所有机器都是@def:tihi-machine型机器，空间如@def:spcx-space所示。一台机器若对每个输入在时间$t$和空间$s$上均能作出决定，则称该机器决定一个集合。

我们固定合取范式公式的编码，含$0$、$1$、$+$、$-$和$;$五个符号，每个符号用三位编码。文字由一个符号（$+$表示变量本身，$-$表示其否定）后接变量编号组成，允许前导零。子句由若干文字依次列出，后接$;$；同一文字可以出现两次。$\mathrm{SAT}$是可满足公式编码的集合。若存在常数$d$，使对所有$n \geq 1$都有$f(n) \leq n^d + d$，且一台机器从$\operatorname{bin}(n)$计算$\operatorname{bin}(f(n))$的时间关于$\log n$是多项式的，就称函数$f$是*整洁的*。我们机器的有限控制器负责处理长度为$0$的输入。整洁函数的和与积仍整洁；对有理数$r > 0$和$\lceil \log n \rceil^a$，$\lfloor n^r \rfloor$也整洁，因为可用二分法找根。

::: theorem thm:phie-fortnow (SAT 的时间和空间) {lean="none: Mathlib has no such machines"}
不管常数$c$取什么值，都没有机器能在时间$c \, m^{1.2}$、空间$c \, m^{0.2}$内判定$\mathrm{SAT}$，其中$m \geq 1$是输入长度。
:::

这就是**可满足性问题的时间-空间权衡**，形式由 Fortnow 给出，并由 Fortnow、Lipton、van Melkebeek 和 Viglas 给出（@fortnow1997，@fortnowlipton2005）。证明中假设机器$\mathrm{Sol}$在时间$c \, m^{1.2}$、空间$c \, m^{0.2}$内判定$\mathrm{SAT}$。

## 取出一个量词

::: lemma lem:phie-solver (有了快速求解器，猜测就变成确定性步骤) {lean="none: Mathlib has no such machines"}
假设$\mathrm{Sol}$如上所述。设$T$为整洁且时间可构造的，且设$L \in \mathrm{NTIME}(T)$。则对于一个常数$a$，一台机器能在时间$O(T(n)^{1.2} (\log n)^a)$和空间$O(T(n)^{0.2} (\log n)^a)$内决定$L$。
:::

$L$的公式太长，放不进这么大空间。于是机器按@thm:npcr-short-cook-levin的第3部分，逐个算出$\mathrm{Sol}$读到的每个字母。

::: proof
*公式。* 设$N$在时间$c_0 T$内判定$L$。由于$T$整洁，@thm:npcr-short-cook-levin的第3部分适用。按其证明，从$\operatorname{bin}(n)$出发，机器可在关于$\log n$多项式的时间内算出$\Phi_n$的子句数$K$，还可算出一个数$b = O(\log n)$，足以容纳$\Phi_n$的所有变量。设$w_x$是$\varphi_x$经三处改动后的编码。固定$z_1 \cdots z_n = x$的$n$个子句排在最前，顺序固定。每个子句通过重复文字，恰好凑成三个文字。每个编号恰好$b$位。于是每个子句的编码长度同为$W = 3 (3(b + 1) + 1)$，$w_x$的长度为$m' = (n + K) W = O(T(n) (\log n)^2)$。由第1部分，$x \in L$当且仅当$w_x \in \mathrm{SAT}$。

*磁带。* 机器$D$有$\mathrm{Sol}$的工作带，一条记录$\mathrm{Sol}$输入头位置$h$的二进制带，以及用于计算一个子句的带。它在$w_x$上逐步运行$\mathrm{Sol}$，不写$w_x$。子句从$0$开始编号时，$w_x$第$h$位的字母在子句$j = \lfloor (h - 1)/W \rfloor$的第$h - 1 - jW$位。

*字母。* 若$j \geq n$，$D$按第3部分在关于$\log n$多项式的时间内算出$\Phi_n$的第$j - n + 1$个子句。若$j < n$，该子句固定$z_{j+1}$，$D$需要自身输入的第$x_{j+1}$个字母。因为$\mathrm{Sol}$的头每步最多移动一个格子，所以$j$最多变化$1$。因此$D$在$j < n$期间把输入头留在第$j + 1$格，之后移到第$n + 1$格，并在$\mathrm{Sol}$的每一步至多移动一格。第$h = 0$格和第$h = m' + 1$格为空白。

*耗时。* $D$先用时间$O(n)$数出$x$的字母个数。之后$\mathrm{Sol}$的每一步耗时是$\log n$的多项式。因此总时间为$O(n + m'^{1.2} (\log n)^{a_0}) = O(T(n)^{1.2} (\log n)^{2.4 + a_0})$，空间为$O(m'^{0.2} + (\log n)^{a_0}) = O(T(n)^{0.2} (\log n)^{a_0})$，$a_0$为常数。
:::

## 加回一个量词

为了检查机器的运行，一名玩家报出$k$个分段端点处的格局，另一名玩家选一个分段（@fig:phie-speedup）。

::: figure fig:phie-speedup {fig=d14-phie-speedup width=0.95}
时间$t$、空间$s$的机器运行切成$k$段。第一名玩家给出$C_1, \dots, C_{k-1}$。第二名玩家选一段（图中是第三段），机器检查$C_2$能否到达$C_3$。
:::

::: lemma lem:phie-cut (把运行切成若干段) {lean="none: Mathlib has no such machines"}
设机器$D$在时间$t$、空间$s$内判定$L$，并设$k \geq 2$，其中$t$、$s \geq \log n$、$k$整洁，且$t(n) \leq k(n)^2 s(n)$。则存在整洁函数$\lambda$满足$\lambda(n) = O(k(n) s(n))$，以及集合$Q \in \mathrm{NTIME}(m + 1)$（$m$是输入长度），使得对所有长度至少为$1$的$x$，
$$ x \in L \iff \exists C \in \{0, 1\}^{\lambda(|x|)} \; \langle x, C \rangle \notin Q . $$
:::

::: proof
把$n$处的值记为$t$、$s$、$k$、$\lambda$。可让$D$在停机前擦掉各带，并把各头移到第$0$格，于是它只有一个接受格局$C_{\mathrm{acc}}$。这使$t$乘上一个常数。把新上界记为$t$，于是有$t \leq e_0 k^2 s$，其中$e_0$为常数。对长度为$n$的输入，把$D$的每个格局编码为长度恰为$e s$的词，其中$e$为常数，输入头位置用二进制表示；这占用$s \geq \log n$空间。设$\lambda = (k - 1) e s$，$u = \lceil t/k \rceil$。

设在$x$上，起始格局为$C_0$，且$C_k = C_{\mathrm{acc}}$。若$C$是一列$k - 1$个格局编码$C_1, \dots, C_{k-1}$且满足$|C| = \lambda$，并且对每个$i \leq k$，$D$都在$u$步内从$C_{i-1}$走到$C_i$，就令$\langle x, C \rangle \notin Q$。已停机的运行视为原地不动。其他所有词都不属于$Q$。

若$x \in L$，设$C_i$为$D$在$x$上走$i u$步后的格局。由于$k u \geq t$，有$C_k = C_{\mathrm{acc}}$，且$\langle x, C_1 \cdots C_{k-1} \rangle \notin Q$。若$\langle x, C \rangle \notin Q$，则各段首尾相接，构成$D$在$x$上从起点到$C_{\mathrm{acc}}$的一次运行，因此$x \in L$。

一台非确定性机器如下判定$Q$：它数出$n$，并在时间$O(n)$内算出$\lambda$、$k$、$u$和$e s$。它在时间$O(m)$内检查输入格式；若格式不对就接受。否则它猜$i$，把$C_{i-1}$复制到工作带，把输入头移到$D$的输入头当前所指的$x$那个字母，并运行$D$共$u$步。若结果与$C_i$不同就接受。这共用时间$O(m + u)$。由于$k - 1 \geq k/2$，我们有$u \leq t/k + 1 \leq e_0 k s + 1 = O(\lambda + 1)$；在运行$D$的路径上，有$\lambda \leq m$。因此所有路径都在时间$O(m + 1)$内停机。
:::

## 证明

::: example ex:phie-exponents (指数)
设$L \in \mathrm{NTIME}(n^2)$。在相差 $\log n$ 的幂的意义下，@lem:phie-solver 给出了一个判定 $L$ 的机器，时间为 $t \approx n^{2.4}$，空间为 $s \approx n^{0.4}$。该机器有 $k \approx n$ 个部分，字符串 $C$ 的长度约为 $k s \approx n^{1.4}$，每个部分需要 $t/k \approx n^{1.4}$ 步。所以，对长度为 $m \approx n^{1.4}$ 的输入，$Q$ 可在非确定性线性时间内判定；由 @lem:phie-solver，它也可在确定性时间约为 $m^{1.2} \approx n^{1.68}$ 内判定。所以，一个能猜测 $C$ 的机器可在非确定性时间约为 $n^{1.68}$ 内判定 $L$，这小于 $n^2$。
:::

::: proof (的 @thm:phie-fortnow)
设$g(n) = n^2 + 2$和$f(n) = \lfloor n^{19/10} \rfloor + 2$。两者都是整洁且时间可构造的：机器计算输入长度，并通过二分查找根的值来算出该数。函数$f$非递减，且$f(n + 1) = o(g(n))$。由@thm:tihi-ntime-hierarchy，存在一个集合$L \in \mathrm{NTIME}(g) \setminus \mathrm{NTIME}(f)$。我们证明$L \in \mathrm{NTIME}(f)$，这是矛盾。

由 @lem:phie-solver，存在一台机器 $D$ 在时间 $t(n) = c_1 (\lfloor n^{12/5} \rfloor + 1) \lceil \log n \rceil^a$ 和空间 $s(n) = c_1 (\lfloor n^{2/5} \rfloor + 1) \lceil \log n \rceil^a$ 内判定 $L$，其中 $c_1$ 和 $a$ 是常数；当 $n$ 足够大时，$(n^2 + 2)^{1.2} \leq 2 n^{2.4}$ 成立。设 $k(n) = c_2 (n + 1)$，其中常数 $c_2$ 大到使 $t(n) \leq k(n)^2 s(n)$ 成立。由 @lem:phie-cut 得 $\lambda(n) = O(n^{1.4} (\log n)^a)$ 和 $Q \in \mathrm{NTIME}(m + 1)$。函数 $m + 1$ 是整洁且时间可构造的。由 @lem:phie-solver，一台机器在时间 $O(m^{1.2} (\log m)^{a'})$ 内判定 $Q$，从而也判定其补集。

判定 $L$ 的非确定性机器计算 $\lambda(n)$，猜测该长度的 $C$，在工作带上写下 $\langle x, C \rangle$，然后在这个串上运行判定 $Q$ 补集的机器。这里 $m = 2n + 2 + \lambda(n) = O(n^{1.4} (\log n)^a)$。所以时间是 $O(n + m^{1.2} (\log m)^{a'}) = O(n^{1.68} (\log n)^{1.2 a + a'})$，它至多是 $f(n)$ 的常数倍，因为 $1.68 < 1.9$。所以 $L \in \mathrm{NTIME}(f)$。
:::

同样的证明对时间 $n^c$ 和空间 $n^{\varepsilon}$ 也成立，只要 $c (c + \varepsilon) < 2$（@exr:phie-root-two）。借助更多的交替，四位作者排除了时间 $n^c$ 与空间 $n^{o(1)}$ 的组合，对每个 $c < (1 + \sqrt{5})/2 \approx 1.618$ 都成立（@fortnowlipton2005）。截至2026年12月25日，关于空间 $n^{o(1)}$ 已知的最佳结果来自 Williams：它覆盖每个 $c < 2 \cos(\pi/7) \approx 1.8019$（@williams2008）。Buss 和 Williams 证明，只以这种方式交换交替层的证明，不可能得到更大的指数（@busswilliams2015）。

::: check chk:phie-fortnow
1. 在@lem:phie-solver的证明中，为什么$D$把只涉及 $x$ 的 $n$ 个子句放在最前面？
2. 在@ex:phie-exponents中，如果 $k \approx n^{1/2}$，字符串 $C$ 的长度是多少？最后一台机器此时需要多少时间？
3. 为何与$f(n) = \lfloor n^{19/10} \rfloor + 2$矛盾，而不与$f(n) = n^{1.68}$矛盾？
:::
