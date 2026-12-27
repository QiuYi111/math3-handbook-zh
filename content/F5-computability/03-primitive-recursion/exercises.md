---
title: 练习
---

::: exercise exr:prec-pred {level=1}
1. 证明$\operatorname{pred}$不是只由初始函数复合而成的。（利用@sec:prec-initial中关于这类复合的结论。）
2. 将$\operatorname{pred} = \operatorname{Rec}(0, \operatorname{proj}^2_1)$在$3$处展开递归，并按@alg:prec-eval的意义统计调用次数。
:::

::: exercise exr:prec-ackermann-hand {level=1}
由@eq:prec-ackermann计算$A(1, 3)$和$A(2, 2)$，每次用到方程都要写出。将结果与$A(1, n) = n + 2$和$A(2, n) = 2n + 3$核对。
:::

::: exercise exr:prec-loop-monus {level=1}
为$\operatorname{sg}(x)$写一个深度为$1$的LOOP程序，为$x \mathbin{\dot -} y$写一个深度为$2$的LOOP程序。在$5, 2$和$2, 5$上运行第二个程序。
:::

::: exercise exr:prec-divides {level=2}
用两种方法证明谓词$x \mid y$"$x$整除$y$"是原始递归的：一种用有界存在量词，一种用$\operatorname{rem}$。注意$x = 0$的情形，此时$0 \mid y$当且仅当$y = 0$，并验证两种方法在该处结果一致。
:::

::: exercise exr:prec-prime-bound {level=2}
1. 证明$p_{n + 1} \le p_0 p_1 \cdots p_n + 1$，并得出$p_n \le 2^{2^n}$。
2. 利用第1部分，用一次有界极小化来定义$p_n$，而不用@prop:prec-nth-prime中的递归。（提示：$p_n$是恰好有$n$个质数比它小的那个质数。）
:::

::: exercise exr:prec-row-three {level=2}
证明对所有$n$成立$A(3, n) = 2^{n + 3} - 3$。
:::

::: exercise exr:prec-ackermann-rows {level=2}
设$2 \uparrow\uparrow k$为$k$个2构成的塔，$2 \uparrow\uparrow 1 = 2$且$2 \uparrow\uparrow (k + 1) = 2^{2 \uparrow\uparrow k}$。

1. 证明 $A(4, n) = 2 \uparrow\uparrow (n + 3) - 3$。
2. $A(4, 2)$有多少个十进制数字？
:::

::: exercise exr:prec-fibonacci {level=2}
用“值递归”定义斐波那契数：给出@eq:prec-course-of-values中$g$的递推步，并以列表形式计算$\overline{F}(4)$。与@sec:prec-course-of-values中的一对$a, b$比较：这两种定义中，哪一种在每一步向下传递的信息更多？
:::

::: exercise exr:prec-rows-pr {level=2}
1. 对每个固定的$m$，通过关于$m$的归纳法，结合@eq:prec-ackermann-iterate，证明行$n \mapsto A(m, n)$是原始递归的。
2. 证明为每一行给出一个项$t_m$。为什么这并不能说明$A$是原始递归的？
:::

::: exercise exr:prec-ackermann-steps {level=2}
设$N(m, n)$为@alg:prec-ackermann的步数，其递推关系为@sec:prec-ackermann。证明$N(1, n) = 2n + 2$和$N(2, n) = 2n^2 + 7n + 5$，并对照表中第二项进行验证。
:::

::: exercise exr:prec-diagonal-max {level=2}
设$f_0, f_1, \dots$为@thm:prec-diagonal和$D(x) = \max_{e \le x} f_e(x) + 1$的列表。

1. 证明$D$是总函数且可计算的，并且对于每一个一元原始递归函数$f$，都存在一个$e$，使得对所有$x \ge e$有$D(x) > f(x)$。
2. 推得$D$不是原始递归的。本章两种证明方法——基于增长或基于对角线——哪一个与此论证相似？
:::

::: exercise exr:prec-loop-depth-one {level=3}
证明：对于任意深度不超过$1$的 LOOP 程序$P$，存在常数$c$，使得$P$所计算的函数$f$对所有$x$都满足$f(x) \le c\,(\max x + 1)$。（证明程序运行过程中每个寄存器的值始终低于该上界。）由此可得，不存在深度为$1$的程序能计算$x \cdot y$。
:::

::: exercise exr:prec-loop-while {level=3}
1. 在 LOOP 程序中加入指令$R_i \leftarrow R_i \mathbin{\dot -} 1$和$\mathrm{IF}\ R_i = 0\ \mathrm{THEN}\ Q\ \mathrm{END}$。把每条新指令改写成一个 LOOP 程序，证明新程序计算的函数并没有更多。
2. 改为加入指令$\mathrm{WHILE}\ R_i \ne 0\ \mathrm{DO}\ Q\ \mathrm{END}$：只要$R_i \ne 0$成立就反复运行$Q$，并在每轮循环前重新读取$R_i$。证明存在一个含一个 WHILE 循环的程序能计算$A$，也证明存在一个含 WHILE 循环的程序不会终止。
:::

::: exercise exr:prec-ackermann-graph {level=3}
$A$的图是$m, n, v$上的谓词$A(m, n) = v$。证明它是原始递归的，尽管$A$不是。

1. 设$a_1, \dots, a_j, b$是@alg:prec-ackermann的一个栈，$b$在栈顶，定义它的值为$A(a_1, A(a_2, \dots A(a_j, b) \dots))$。证明每一步不改变该值，且该值至少为$b + j$。
2. 由此可得：在$m, n$上按$A(m, n) = v$运行的过程中，每个栈至多含$v + 1$个数，每个数至多为$\max(m, v)$，且整个运行至多需要$K(m, v) = (v + 1)^2 (m + 1)^{v}$步。
3. 证明：在编码的栈上运行@alg:prec-ackermann的$t$步这一函数是原始递归的，并完成证明。
4. 为何这无法通过有界搜索$v$来计算$A(m, n)$？
:::

::: exercise exr:prec-ackermann1928 {level=4 source=ackermann1928}
阅读阿克曼的论文@ackermann1928。他的函数$\varphi(a, b, n)$有三个参数：$\varphi(a, b, 0) = a + b$，并且每一层$n + 1$都迭代第$n$层。

1. 写出他的方程，并验证水平$n = 1$和$n = 2$分别是$a \cdot b$和$a^b$。水平$n = 3$是什么？
2. 找出他证明$\varphi$不能用本章的递归定义的地方，并将他的证明思路与@thm:prec-ackermann-dominates比较。
:::

::: exercise exr:prec-peter1935 {level=4 source=peter1935}
阅读彼得的论文@peter1935和罗宾逊的论文@robinson1948。

1. 彼得的二元函数并不正好是@def:prec-ackermann中的$A$。罗宾逊做了哪些简化？
2. 彼得除了用增长性论证外，还通过对角线论证说明它不属于原始递归类。把她的对角线论证与@thm:prec-diagonal比较。
:::

::: exercise exr:prec-compute {level=2 compute=true}
使用 Go 包`examples/F5/prec`，在`examples`中运行`go test ./F5/prec`，或使用你自己写的程序。

1. 对于$m \le 3$和$n \le 6$，验证`AckStack`在$N(m, n)$步内返回$A(m, n)$；并验证对于$m \ge 1$，最高的栈中装有$A(m, n)$个数。$m = 0$时高度是多少？
2. 运行`AckStack(4, 1, nil)`并计时。证明每一步使栈中最大的数至多增加$1$，并由此得出在$4, 2$上运行至少需要$2^{65\,536} - 7$步。
3. 用`Eval`求值$\operatorname{mult}(3, 4)$和$4!$，并核对@sec:prec-recursion中的计数$2 + y(3x + 5)$和$178$。
:::

::: exercise exr:prec-lean {level=2 lean=true}
Mathlib 将阿克曼-彼得函数定义为`ack`，为前几行配有引理`ack_one`、`ack_two`和`ack_three`，并证明了`exists_lt_ack_of_nat_primrec`，即@thm:prec-ackermann-dominates对一元函数给出的形式。请从`ack_three`出发用 Lean 证明`ack 3 2 = 29`。阅读`exists_lt_ack_of_nat_primrec`的陈述，并与@thm:prec-ackermann-dominates比较。
:::

::: lean exr:prec-lean
:::
