---
title: 答案与解法
---

## 自我检测

::: answer chk:rgm-algorithms
1. 这些配对是 $(105, 45)$、$(45, 15)$ 和 $(15, 0)$，因此是 $\gcd(105, 45) = 15$。
2. 一阶逻辑的公式有无穷多种解释，其中大多数解释的域是无限的。因此该规则不作用于有限数据，也无有限步数。
3. 搜寻在公式成立时会找到一个推导过程。当公式不成立时，搜寻将无限运行，且在任何一步都不会得知可以以“否”作为答案而终止。
:::

::: answer chk:rgm-machines
1. 迹是 $(1; 0, 1, 1)$, $(2; 0, 0, 1)$, $(3; 1, 0, 1)$, $(1; 1, 0, 1)$, $(4; 1, 0, 1)$, $(5; 1, 0, 0)$, $(6; 2, 0, 0)$, $(4; 2, 0, 0)$, $(7; 2, 0, 0)$。需要 $8 = 3 + 3 + 2$步。
2. 第一个程序执行$(1; 0, 0)$、$(2; 0, 1)$、$(3; 0, 0)$，经过$2$步后停止，状态为$0$，位于$R_0$。第二个程序执行$(1; 0, 0)$、$(2; 1, 0)$、$(3; 0, 0)$；数字$3$不是一条指令，因此经过$2$步后停止，状态为$0$。
3. $c_0 = (1; 0, 5)$和$c_1 = (1; 0, 5)$，所以$c_0$经过一步后返回。
:::

::: answer chk:rgm-computable
1. 一个参数时，它计算在$0$处为$0$、其余地方未定义的函数：当$x > 0$时，运行到达第2条指令并带有$R_2 = 0$，随后$\mathrm{dec}(2, 2)$跳转到自身。两个参数时，它在每一个$(0, y)$处为$0$，在每一个$(x, y)$处为$x > 0$和$y > 0$，而在每一个$(x, 0)$处且满足$x > 0$时未定义。当$y > 0$时，第2条指令降低$R_2$，然后进入第3条指令，但第3条指令不存在，因此运行在$2$步后停止，状态为$0$。当$y = 0$时，第2条指令跳转到自身。
2. 在$0, y$上需要$1$步。在$x, 0$上需要$3x + 1$步。
3. $x \mapsto x \mathbin{\dot -} 1$是全定义的。$(x, y) \mapsto \lfloor x / y \rfloor$在$(x, 0)$处未定义，因此它在$\mathbb{N}^2$上不是全定义的，而在$\mathbb{N} \times \{ 1, 2, 3, \dots \}$上是全定义的。
:::

::: answer chk:rgm-macros
1. 程序名称为$R_1$，因此为$z = R_2$，其展开形式为$1\ \mathrm{dec}(1, 3)$、$2\ \mathrm{dec}(2, 1)$、$3\ \mathrm{inc}(1)$、$4\ \mathrm{halt}$。它使用了$R_1$和$R_2$；暂存寄存器$t$无需使用。
2. 将$R_r$移入$R_s$会使$R_r$变空，而复制必须保留它。在$t$的作用下，每个单位同时进入$R_s$和$R_t$，然后将$R_t$移回$R_r$。没有第二个副本，程序无法恢复$R_r$并仍保留$R_s$。
3. 一条调用线路可以多次运行，就像程序中$\pi$在@thm:rgm-pairing-computable里的第3行所示。每次子程序运行后，都会在$u_0, \dots, u_q$中留下数值，下一次运行则期望除输入寄存器外，所有寄存器中都含有$0$。
:::

::: answer chk:rgm-coding
1. $\pi(4, 0) = T(4) = 10$和$\pi(0, 4) = T(4) + 4 = 14$。由于$T(5) = 15 \le 20 < 21 = T(6)$，对角线是$5$，$n = 5$和$m = 0$，因此$20 = \pi(0, 5)$。
2. $3 - 1 = 2 = \pi(0, 1)$和$1 - 1 = 0$是空序列的编码，因此$3$是$(0, 0)$的编码。$5 - 1 = 4 = \pi(1, 1)$，所以$5$是$(1, 0)$的编码。
3. 代码是$1, 2, 3, 4, 5, 6, 7$。$13$的最后一个字母是$((13 - 1) \bmod 2) + 1 = 1$，其余部分的代码是$6$，即$22$。所以$13$是$221$的代码，确实如此$2 \cdot 4 + 2 \cdot 2 + 1 = 13$。
:::

::: answer chk:rgm-decidable
1. 两者都是可判定的。空程序计算常数$0$，即空集的指示函数，而$\mathrm{inc}(0)$计算常数$1$，即$\mathbb{N}$的指示函数。
2. 集合$\{ 1, 2, 3, \dots \}$是无限的，其有限补集为$\{ 0 \}$。偶数是无限的，其补集是无限个奇数。
3. 否：它的取值是$5$和$0$，不是$1$和$0$，因此它不计算$\chi$的素数。但素数是可判定的：宏程序$R_1 \leftarrow P(R_1)$后接程序$P_{24}$，该程序属于@sec:rgm-counting，将$5$映射到$1$，并将$0$映射到$0$，可计算其指示函数。
:::

::: answer chk:rgm-counting
1. $3 = 2 \cdot 1 + 1$等于$\mathrm{inc}(1)$。$4 = 2 \cdot 1 + 2$和$1 = \pi(1, 0)$，所以$4$等于$\mathrm{dec}(1, 0)$。$8 = 2 \cdot 3 + 2$和$3 = \pi(2, 0)$，所以$8$等于$\mathrm{dec}(2, 0)$。
2. $3 - 1 = 2 = \pi(0, 1)$，所以$P_3$是$\mathrm{halt}, \mathrm{halt}$。$4 - 1 = 3 = \pi(2, 0)$和$\#2$是$\mathrm{dec}(0, 0)$，所以$P_4$是$\mathrm{dec}(0, 0)$，立刻跳转到$0$。两者都计算常数$0$。
3. 设 $f(e) \simeq \varphi_e(e) + 1$。在 $\varphi_e(e)$有定义的地方，$f(e) \neq \varphi_e(e)$成立。在它无定义的地方，$f(e)$也无定义，因此 $f$与 $\varphi_e$在 $e$处一致，且论据无法产生差异。所以 $f$恰好在 $e$处无定义，且这些点满足 $\varphi_e(e) \uparrow$。第六章表明 $f$是可计算的。
:::

## 练习题

::: solution exr:rgm-add-trace
运行共走$20 = 3 \cdot 2 + 3 \cdot 4 + 2$步，并在$R_0$中停止，状态为$6$。

| $t$ | $\ell$ | $R_0$ | $R_1$ | $R_2$ | $t$ | $\ell$ | $R_0$ | $R_1$ | $R_2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 2 | 4 | 11 | 5 | 3 | 0 | 2 |
| 1 | 2 | 0 | 1 | 4 | 12 | 6 | 4 | 0 | 2 |
| 2 | 3 | 1 | 1 | 4 | 13 | 4 | 4 | 0 | 2 |
| 3 | 1 | 1 | 1 | 4 | 14 | 5 | 4 | 0 | 1 |
| 4 | 2 | 1 | 0 | 4 | 15 | 6 | 5 | 0 | 1 |
| 5 | 3 | 2 | 0 | 4 | 16 | 4 | 5 | 0 | 1 |
| 6 | 1 | 2 | 0 | 4 | 17 | 5 | 5 | 0 | 0 |
| 7 | 4 | 2 | 0 | 4 | 18 | 6 | 6 | 0 | 0 |
| 8 | 5 | 2 | 0 | 3 | 19 | 4 | 6 | 0 | 0 |
| 9 | 6 | 3 | 0 | 3 | 20 | 7 | 6 | 0 | 0 |
| 10 | 4 | 3 | 0 | 3 | | | | | |

$R_3$保持不变 $0$全程如此。
:::

::: solution exr:rgm-double
这个程序
$$ 1\ \mathrm{dec}(1, 5), \quad 2\ \mathrm{inc}(0), \quad 3\ \mathrm{inc}(0), \quad 4\ \mathrm{dec}(2, 1), \quad 5\ \mathrm{halt} $$
每单位$R_1$都将$2$加到$R_0$上。从$(1; a, b, 0)$出发，结合$b > 0$，经过四步得到$(1; a + 2, b - 1, 0)$。对$j$进行归纳，经过$4j$步后，配置变为$(1; 2j, x - j, 0)$，适用于$j \le x$。经过$4x$步后变为$(1; 2x, 0, 0)$，再走一步跃迁至$5$。因此整个运行过程共需$4x + 1$步；在$3$上耗时$13$。
:::

::: solution exr:rgm-empty-program
是的：@def:rgm-program允许$n = 0$。第一个格局$(1; 0, x)$有$\ell = 1$，它不是空列表的数$1, \dots, n$之一。所以它是停机格局，运行$0$步后停机，此时$0$在$R_0$中。空程序计算常值函数$0$。$\mathrm{halt}$和$\mathrm{dec}(0, 0)$也计算它，它们是$P_1$和$P_4$。
:::

::: solution exr:rgm-monus-max-even
1. 程序 Monus 是
$$ 1\ \mathrm{dec}(2, 4), \quad 2\ \mathrm{dec}(1, 7), \quad 3\ \mathrm{dec}(3, 1), \quad 4\ \mathrm{dec}(1, 7), \quad 5\ \mathrm{inc}(0), \quad 6\ \mathrm{dec}(3, 4), \quad 7\ \mathrm{halt}. $$
指令 1 到 3 每消耗$R_2$一个单位，就从$R_1$中取走一个单位；当$R_1$先耗尽，即当$x \le y$时，停机，结果为$0$。然后指令 4 到 6 把$R_1$剩余的$x - y$移入$R_0$。
2. 程序Max是
$$ \begin{array}{llcllcll} 1 & \mathrm{dec}(1, 5) & \quad & 5 & \mathrm{dec}(2, 11) & \quad & 9 & \mathrm{inc}(0) \\ 2 & \mathrm{inc}(0) & & 6 & \mathrm{inc}(0) & & 10 & \mathrm{dec}(3, 8) \\ 3 & \mathrm{dec}(2, 8) & & 7 & \mathrm{dec}(3, 5) & & 11 & \mathrm{halt} \\ 4 & \mathrm{dec}(3, 1) & & & & & & \end{array} $$
指令 1 到 4 从$R_1$和$R_2$中各取走一个单位，并使$R_0$加一，只要两者中都有单位。如果$R_1$先耗尽，指令 5 到 7 把$R_2$的剩余部分移入$R_0$，最终值为$y$。如果$R_2$先耗尽，在指令 3 处，已从$R_1$取走的那个单位已经计入，指令 8 到 10 把$R_1$的剩余部分移入$R_0$，最终值为$x$。在输入$2, 5$上，它$19$步后停机，结果为$5$。
3. 程序 IsEven 是
$$ 1\ \mathrm{inc}(0), \quad 2\ \mathrm{dec}(1, 7), \quad 3\ \mathrm{dec}(0, 5), \quad 4\ \mathrm{dec}(2, 2), \quad 5\ \mathrm{inc}(0), \quad 6\ \mathrm{dec}(2, 2), \quad 7\ \mathrm{halt}. $$
$R_0$从$1$开始。对于每单位的$R_1$，指令3将$R_0$从$1$降低到$0$，或找到$0$并跳转到5，使其提升到$1$。因此，当$x$为偶数时，$R_0$结束于$1$，当$x$为奇数时，结束于$0$。
:::

::: solution exr:rgm-codes
1. 按质数的幂，$2^{2} \cdot 3^{1} \cdot 5^{3} = 1500$。通过配对，$\operatorname{code}(2) = 1 + \pi(2, 0) = 4$，$\operatorname{code}(0, 2) = 1 + \pi(0, 4) = 15$和$\operatorname{code}(1, 0, 2) = 1 + \pi(1, 15) = 1 + T(16) + 15 = 152$。
2. $3$是$(0, 0)$和$5$的$(1, 0)$，如同@chk:rgm-coding所示。对于$20$：$19 = T(5) + 4 = \pi(1, 4)$，而$4$是$(2)$的代码，因此$20$是$(1, 2)$的代码。
3. 一个长度为$k$的序列的码能被$p_1, \dots, p_k$整除，且不能被其他任何质数整除。数字$10 = 2 \cdot 5$能被$p_3 = 5$整除，但不能被$p_2 = 3$整除。
:::

::: solution exr:rgm-squares
数字$x$是完全平方数当且仅当$y \cdot y = x$对某个$y \le x$成立，因为$y \le y^2$对每一个$y$都成立。一个宏程序将$y = 0$存入寄存器，并重复执行：通过调用Mult计算$w = y \cdot y$；若$w = x$，则终止并输出$1$；若$y = x$，则终止并输出$0$；否则将$1$加到$y$上。测试$w = x$成立当且仅当$(w \mathbin{\dot -} x) + (x \mathbin{\dot -} w) = 0$，该值通过调用Monus和Add计算，并通过$\mathrm{dec}$进行检验。循环最多运行$x + 1$次，每次调用均终止，因为Mult、Monus和Add均为全函数，因此该程序在任意输入下最终终止，输出为$\chi(x)$，其中$\chi$是完全平方数的指示函数。
:::

::: solution exr:rgm-halts-even
程序@sec:rgm-decidable每次从$R_1$中取出$2$，在第1条指令处当$R_1$为$0$时停止运行，并在第2条指令处当$R_1$耗尽时跳转到循环$5\ \mathrm{dec}(2, 5)$。对于$3$的倍数：
$$ 1\ \mathrm{dec}(1, 5), \quad 2\ \mathrm{dec}(1, 6), \quad 3\ \mathrm{dec}(1, 6), \quad 4\ \mathrm{dec}(2, 1), \quad 5\ \mathrm{halt}, \quad 6\ \mathrm{dec}(2, 6). $$
每轮从$R_1$中扣除$3$。当$R_1$在每轮开始时变为$0$时，运行停止；当$R_1$在一轮内耗尽时，循环至6，即当$x$不是$3$的倍数时。
:::

::: solution exr:rgm-bounded
1. 一条不终止的运行配置具有$\ell \in \{ 1, \dots, n \}$和寄存器中的$\{ 0, \dots, B \}$，因此这样的配置最多有$N = n(B + 1)^{m + 1}$个。如果$c_0, \dots, c_N$中的任何一个都不终止，这些$N + 1$种配置至多取$N$个值，其中有两个相等。
2. 没有$\mathrm{inc}$时，任何寄存器在其开始时的值都不会超过，因此第1部分适用，且$B$为最大输入。
3. 程序$1\ \mathrm{inc}(0)$、$2\ \mathrm{dec}(1, 1)$在输入$0$时：指令2总是跳转到1，且$R_0$每两步增长$1$。因此程序永不终止，且任何时候都不会出现两个相同的配置。Div在$x, 0$上的例子也是如此。
:::

::: solution exr:rgm-padding
设$P = P_e$有$n$条指令。将每个跳转$\mathrm{dec}(r, k)$中$k \notin \{ 1, \dots, n \}$的情况改为$\mathrm{dec}(r, n + 1)$，并在末尾添加$j + 1$条指令$\mathrm{halt}$，$j = 0, 1, 2, \dots$。每个新程序在寄存器上的运行过程与$P$逐步相同，只有一处变化：当$P$因跳转越界或执行超过指令$n$而停止时，新程序到达指令$n + 1$，即$\mathrm{halt}$。因此它计算出$\varphi_e$。不同$j$对应的程序长度不同，因此按@prop:rgm-numbering，它们的编号不同。
:::

::: solution exr:rgm-pairing-proof
$\pi$的程序中，第1、2行给出$R_0 = n$和$R_3 = d = m + n$。断言：每次运行到达第3行且有$R_3 = j$时，都有$R_0 = n + T(d) - T(j)$。当$j = d$时成立。第3行加上$j$，当$j \ge 1$时得到$n + T(d) - T(j - 1)$。若$j \ge 1$，第4行把$R_3$减为$j - 1$，第5行回到第3行，断言对$j - 1$成立。若$j = 0$，第3行加上$0$，第4行跳到第6行。于是得到$R_0 = n + T(d) - T(0) = \pi(m, n)$。运行$d$轮后到达$j = 0$，所以程序终止。

对于UnpairFst，断言：执行指令1到8共$i \le z$轮后，运行停在指令1，且有$R_1 = z - i$、$(R_0, R_2) = (\pi_1(i), \pi_2(i))$和$R_3 = 0$。当$i = 0$时成立，因为$\pi(0, 0) = 0$。第$i + 1$轮中，指令1减小$R_1$。若$R_0 = m > 0$，指令2到4给出$(m - 1, n + 1)$。若$R_0 = 0$，指令2跳到5，得到$R_2 = n + 1$，指令6到8把$R_2$移入$R_0$，当$R_2 = 0$时跳到1，得到$(n + 1, 0)$。两种情况下，新的数对都是$\operatorname{next}(\pi_1(i), \pi_2(i))$，即编号为$i + 1$的数对。经过$z$轮后，指令1发现$R_1 = 0$，跳到9。
:::

::: solution exr:rgm-sequence-proof
第1和第2部分在文中已证明。第3部分的程序为$\operatorname{entry}$，其中$z$代入$R_1$，$i$代入$R_2$。
$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 8) & \quad & 5 & R_1 \leftarrow \mathrm{UnpairSnd}(R_1) \\ 2 & \mathrm{dec}(2, 8) & & 6 & \mathrm{goto}\ 1 \\ 3 & \mathrm{dec}(2, 7) & & 7 & R_0 \leftarrow \mathrm{UnpairFst}(R_1) \\ 4 & \mathrm{inc}(2) & & 8 & \mathrm{halt} \end{array} $$
断言：每次运行到达第1行，都对某个$j \ge 1$成立：$R_1$中存有$(a_j, \dots, a_k)$的编码，且$R_2 = i - j + 1$、$R_0 = 0$。若$R_1 = 0$，则序列在到达$i$前已结束，第1行以$0$终止。否则第1行把$\pi(a_j, \operatorname{code}(a_{j + 1}, \dots))$放入$R_1$。若$R_2 = 0$，这只在$i = 0$时发生，第2行以$0$终止。若$R_2 = 1$，即$j = i$，第3行跳到7，把$a_j = a_i$放入$R_0$。若$R_2 \ge 2$，第2到4行把$R_2$减1，第5行把$R_1$换成$(a_{j + 1}, \dots, a_k)$的编码，所以断言对$j + 1$成立。每轮都使$R_1$减小，因为$\pi_2(z - 1) < z$，所以程序终止。
:::

::: solution exr:rgm-closure-proof
对于补集，宏程序
$$ 1\ R_{k + 1} \leftarrow P_A(R_1, \dots, R_k), \quad 2\ \mathrm{dec}(k + 1, 4), \quad 3\ \mathrm{halt}, \quad 4\ \mathrm{inc}(0), \quad 5\ \mathrm{halt} $$
当$\chi_A(x) = 1$时以$0$终止，当$\chi_A(x) = 0$时以$1$终止。求交集时，调用$P_A$，当值为$0$时带着$R_0 = 0$跳到最后的$\mathrm{halt}$；然后对$P_B$做同样的事；最后执行$\mathrm{inc}(0)$并终止。求并集时，两次调用中只要有一个给出$1$，就以$1$终止；两个都不给出时，就以$0$终止。

对于有界搜索，设$x$在$R_1$中：把$y = 0$放入$R_2$，然后重复以下步骤。在$R_1, R_2$上调用$P_A$。若结果为$1$，以$1$终止；若为$R_2 = R_1$，以$0$终止；否则把$1$加到$R_2$上。测试$R_2 = R_1$按@exr:rgm-squares中的方式完成。循环最多运行$x + 1$次，且每次调用都会终止。
:::

::: solution exr:rgm-nth-prime
包中的宏程序 NthPrime 是
$$ 1\ \mathrm{dec}(1, 6), \quad 2\ \mathrm{inc}(2), \quad 3\ R_3 \leftarrow \mathrm{IsPrime}(R_2), \quad 4\ \mathrm{dec}(3, 2), \quad 5\ \mathrm{goto}\ 1, \quad 6\ \mathrm{copy}(2, 0), \quad 7\ \mathrm{halt}. $$
$R_2$依次尝试候选数$1, 2, 3, \dots$，$R_1$倒数还需要找多少个质数。第2到4行移到下一个候选数，直到它是质数；然后第5行回到第1行，由第1行计数。当$R_1$为$0$时，最后一个找到的质数在$R_2$中，第6行把它复制到$R_0$。若$n = 0$，第1行直接跳到6，给出$0$。两个质数之间的搜索会结束，因为质数有无穷多个（欧几里得定理），所以程序对任意输入都会终止。展开后有$131$条指令，输入$5$时经$6283$步以$11$终止。
:::

::: solution exr:rgm-search
让$F$计算$f$。宏程序
$$ 1\ R_3 \leftarrow F(R_1, R_2), \quad 2\ \mathrm{dec}(3, 5), \quad 3\ \mathrm{inc}(2), \quad 4\ \mathrm{goto}\ 1, \quad 5\ \mathrm{copy}(2, 0), \quad 6\ \mathrm{halt} $$
尝试$y = 0, 1, 2, \dots$中的值，存入$R_2$。每次调用都停机，因为$f$全定义。如果对某个$y$有$f(x, y) = 0$，运行就在最小的这样的$y$处停机，$y$在$R_0$中。如果没有这样的值，它就永远运行，并且$g(x)$无定义。所以该程序计算$g$。

对于$f(x, y) = 1$，$g$是空函数。对于$f(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$，它是可计算的，且$f(x, y) = 0$当且仅当$(y + 1)^2 > x$，满足条件的最小$y$是$\lfloor \sqrt{x} \rfloor$。
:::

::: solution exr:rgm-lambek
1. 兰兰的算盘有能放计数器的位置，数量没有上限。它的两个操作是：给某个位置加一个计数器，以及从某个位置拿走一个计数器，若该位置为空则走另一个出口。这两项是$\mathrm{inc}$和$\mathrm{dec}$；图中的出口起$\mathrm{halt}$的作用。
2. Mult的示意图是@fig:rgm-flowchart，每个$\mathrm{inc}$和$\mathrm{dec}$对应一个节点，没有“跳转”节点：图中箭头可以指向任何位置，所以不需要寄存器$z$。
3. 兰兰先用新的位置把图连接起来，并先复制参数，再把图组合成复合函数的图，就像调用@prop:rgm-macro那样。递归和搜索在图中是循环，如@exr:rgm-nth-prime和@exr:rgm-search所示。
:::

::: solution exr:rgm-shepherdson
1. 最接近我们的指令有：给寄存器加$1$，从寄存器减$1$，以及寄存器为空时跳转。我们的指令可以看作它们的宏，它们的指令也可以看作我们的宏。寄存器为空时跳转但不改变寄存器，就是先执行$\mathrm{dec}(r, k)$，再在减法的分支上执行$\mathrm{inc}(r)$。而$\mathrm{dec}(r, k)$是先测试，再做减法。
2. 他们更大的指令集设有清除和复制指令，并说明其中每一条都可由小指令集中的指令块实现，正如@alg:rgm-expand对清除和复制所做的那样。他们的子程序就是@prop:rgm-macro中的调用。
3. 他们证明，他们的机器恰好能计算部分递归函数：每个部分递归函数都能通过为复合、递归和搜索编写程序计算，而能计算的也只有部分递归函数，这一点通过编码运行过程证明。第4章对寄存器机证明了这两个方向。
:::

::: solution exr:rgm-compute
1. 测试`TestStatedRuns`检查正文给出的步数和数值。其中包括：Add在$3, 2$上执行$17$步，Mult在$3, 4$上执行$94$步，Monus在$5, 2$上执行$17$步，Div在$17, 5$上执行$124$步，Rem在$17, 5$上执行$138$步，以及其他各项。
2. 测验`TestPrograms`检验$x(7y + 3) + 1$是否满足$x, y \le 12$；以$20$代替$12$后，该检验同样通过。
3. 它们是$P_2 = \mathrm{inc}(0)$、$P_5 = \mathrm{inc}(0), \mathrm{halt}$、$P_{14} = \mathrm{inc}(0), \mathrm{halt}, \mathrm{halt}$和$P_{18} = \mathrm{inc}(1), \mathrm{inc}(0)$。
:::

::: solution exr:rgm-lean
Mathlib中的配对方式是Szudzik的：当$a < b$时为$\mathtt{pair}(a, b) = b^2 + a$，否则为$a^2 + a + b$，所以`Nat.pair 3 5 = 25 + 3 = 28`，并由`decide`求值。`Nat.unpair_pair`说明解配对能还原配对，由此得到单射性；`Nat.pair_unpair`说明每个数都是一个数对，由此得到满射性。该文件已与Mathlib核对。

```lean
import Mathlib

example : Nat.pair 3 5 = 28 := by decide

example : Nat.unpair (Nat.pair 3 5) = (3, 5) := Nat.unpair_pair 3 5

theorem pair_bijective : Function.Bijective (fun p : ℕ × ℕ => Nat.pair p.1 p.2) := by
  constructor
  · rintro ⟨a, b⟩ ⟨c, d⟩ h
    have := congrArg Nat.unpair h
    simpa [Nat.unpair_pair] using this
  · intro z
    exact ⟨Nat.unpair z, Nat.pair_unpair z⟩
```
:::
