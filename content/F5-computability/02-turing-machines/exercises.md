---
title: 练习
---

::: exercise exr:turm-succ-trace {level=1}
在$111$和$1000$上运行@eq:turm-succ中的机器 Succ。把每次运行写成一列配置$u\,q\,v$，并对照@prop:turm-binary-successor检查步数。
:::

::: exercise exr:turm-erase {level=1}
机器 Erase 有行$q_0, 0 \mapsto \sqcup, \mathrm{R}, q_0$、$q_0, 1 \mapsto \sqcup, \mathrm{R}, q_0$和$q_0, \sqcup \mapsto \sqcup, \mathrm{R}, h$。它在@def:turm-computable的意义下计算哪个函数$\{ 0, 1 \}^* \to \{ 0, 1 \}^*$？在长度为$n$的词上它需要多少步？
:::

::: exercise exr:turm-add-proof {level=2}
证明@fig:turm-trace中的机器 Add 在输入$1^x \sqcup 1^y$上运行$2x + 2y + 4$步后停机，此时从磁头处起为$1^{x + y}$，其余各格都是空白。也要处理输入为单个空白的情形$x = y = 0$。
:::

::: exercise exr:turm-shift {level=2}
编写一台工作在$\{ 0, 1 \}$上的机器，使其将单词$w = a_0 \cdots a_{n - 1}$向右移动一个单元格。它必须在单元格$0$写入空格，在单元格$a_j$写入$j + 1$，并停在单元格$1$处。计算其步数。这是@alg:turm-from-regm用于$\mathrm{inc}$的移动方式。
:::

::: exercise exr:turm-copy-count {level=2}
证明@fig:turm-copy中的机器 Copy 在长度为$n$的词$w$上运行$2(n + 1)^2$步后停机，此时磁带上为$w \sqcup w$，磁头在第$0$格。先数循环每一轮（搬运一个符号）的步数，再数最后那趟走完的步数。
:::

::: exercise exr:turm-unary-binary {level=2}
1. 编写一台机器，把$1^x$变成$x$的二进制词，其中$0$代表$x = 0$。一种做法：在输入左边维护一个二进制计数器，每擦掉一个$1$，就对计数器运行一次 Succ。
2. 编写一台机器，把$x$的二进制词变回$1^x$。
3. 由此得出：定义在$\mathbb{N}$上的部分函数，用一进制表示时图灵可计算，当且仅当用二进制表示时图灵可计算。
:::

::: exercise exr:turm-anbn {level=2}
编写一台判定$\{ a, b \}$上集合$\{ a^n b^n : n \ge 0 \}$的机器，像 Pal 那样用$1$或$0$作答。证明它是正确的，并说明它在输入$a^n b^n$上的步数约为$n^2$。包中的机器 AnBn 需要$2n^2 + 3n + 2$步；请在你的机器或包中的机器上检验这一点。
:::

::: exercise exr:turm-bounded-space {level=2}
设$M$是一台机器，$w$是长度为$n$的词。假设$M$在$w$上的运行从不使磁头跑出$-c, \dots, n + c$这些格子。

1. 证明这段运行要么在$|Q| \cdot (n + 2c + 1) \cdot |\Gamma|^{n + 2c + 1}$步内停机，要么永不停机。
2. 由此推出：可以判定一段始终留在给定格子内的运行是否停机。为什么这不能判定所有运行是否停机？
:::

::: exercise exr:turm-regm-input {level=2}
取$d = 2$，以$0$为$\sqcup$，以$1$为$1$，如@thm:turm-regm-simulates所示。

1. 对 Add 在输入$2, 1$，即词$11 \sqcup 1$上的运行起点，计算$L$和$R$。
2. 按@eq:turm-move-numbers做 Add 的前三步，分别从$L$和$R$出发，并在@fig:turm-trace的磁带上核对每一对。
:::

::: exercise exr:turm-two-tapes-copy {level=2}
编写一台双带机器，在带$1$上把$w$变成$w \sqcup w$，用$O(n)$步，其中$n = |w|$。把它在单带上的模拟步数界定在@eq:turm-square-bound以内，并与 Copy 的$2(n + 1)^2$步比较。
:::

::: exercise exr:turm-beaver-bounds {level=2}
1. 对于每一个$n \ge 1$，构造一台具有$n$个状态的机器，使其在空白带上运行$n$步后停止，并留下$n$个1。由此得出$\Sigma(n) \ge n$和$S(n) \ge n$。
2. 证明 $S(n + 1) \ge S(n) + 1$。
:::

::: exercise exr:turm-two-symbols-proof {level=3}
证明每个图灵可计算的部分函数$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$都由纸带字母表为$\{ \sqcup, 1 \}$的机器计算。使用@thm:turm-equivalence，并像@alg:turm-from-regm中那样编译一个寄存器程序，但将$R_i$保留为块$1^{r_i + 1}$，两个块之间只有一个空白，并且没有$\$$或$\#$。

1. 机器如何找到寄存器的末端？它如何执行$\mathrm{inc}$和$\mathrm{dec}$？
2. 它如何从带输入$1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$的情形出发，把各块排好？其中某些$x_i$可能是$0$，要让两个空白并排。
:::

::: exercise exr:turm-simulates-regm-steps {level=3}
设程序$P$带寄存器$R_0, \dots, R_m$，在$x_1, \dots, x_k$上的运行在$t$步后停机。证明@alg:turm-from-regm中$M_P$的磁带上的非空白符号从不超过$x_1 + \cdots + x_k + t + m + 2$个，并且$M_P$到停机为止的步数是$(t + 1)(x_1 + \cdots + x_k + t + m + 1)$量级。
:::

::: exercise exr:turm-minsky {level=3}
填入@prop:turm-two-counters的证明。

1. 编写宏“将寄存器 $A$ 乘以 $p$”，使用一个暂存寄存器 $B$。编写宏“如果 $p$ 能整除 $A$，则将 $A$ 除以 $p$ 并继续执行；否则保持 $A$ 不变，并跳转到行号 $k$”。余数保留在行号中，而不是寄存器中。
2. 将使用寄存器$R_0, \dots, R_m$的程序转换为使用两个寄存器的程序，如草图所示，并用对步骤的归纳法证明它始终保持$N = 2^{r_0} 3^{r_1} \cdots p_m^{r_m}$。
3. 写出将$2^x$转化为$3^x$的开始部分，以及将$N$转化为$2^{r_0}$的结束部分。
:::

::: exercise exr:turm-turing1937 {level=4 source=turing1937}
[@turing1937]为图灵的论文，请阅读其第1至第3节。

1. 图灵的第一台机器在空白带上打印$0 \sqcup 1 \sqcup 0 \sqcup 1 \cdots$，并且永不终止。以@def:turm-machine的形式写出它的转移表，并画出其时空图的前几行。
2. 图灵只把符号写在每隔一格的格子上，即“F格”，并用它们之间的格子做标记。为什么？本章中哪台机器也以同样的方式使用标记？
3. 如果一台机器无限地打印$0$和$1$，图灵就称它为圈自由机器；如果某台圈自由的机器能打印出一个实数的二进制数字，就称这个实数可计算。在本章中，机器通过停机来计算一个值。说明如何把本章中计算从$1^n$起的第$n$位数字的机器转化为图灵意义上的圈自由机器，以及反过来如何转化，并利用图灵从不擦除已打印数字这一事实。
:::

::: exercise exr:turm-minsky1961 {level=4 source=minsky1961}
阅读 Minsky 关于 Post 标签问题的论文 [@minsky1961]。其中提到的“Post”，译作“波斯特”，不译作任何人名。

1. 找出“两个计数器可模拟任意图灵机”这一命题，并把它的编码与@prop:turm-two-counters的编码作比较。
2. Minsky 用这一结果证明标签问题不可解。陈述标签问题，并说明从停机问题到标签问题的归约必须做什么。第7章定义了这样的归约。
:::

::: exercise exr:turm-compute {level=2 compute=true}
使用 Go 包`examples/F5/tm`，在`examples`目录下运行`go test ./F5/tm`，或使用你自己的模拟器。

1. 检查@sec:turm-machine中给出的 Add 的步数，以及@sec:turm-examples中给出的 Succ、Copy 和 Pal 的步数，并在所有长度不超过$10$的词上逐一核对。
2. 对$n = 1, 2, 3$逐一运行`Search(n, 50)`，并检查@sec:turm-busy-beaver中的下界。运行各冠军机器，并用`Diagram`画出它们的时空图。
3. 用`FromRegm`编译 Mult，在若干输入上统计数据数和步数，并与第1章中 Mult 的步数作比较。
:::

::: exercise exr:turm-lean {level=2 lean=true}
Mathlib 将磁带定义为 `Turing.Tape Γ`，方向定义为 `Turing.Dir`，移动定义为 `Turing.Tape.move`。在 Lean 中证明：先向左移动再向右移动会得到相同的磁带，由引理 `Turing.Tape.move_left_right`可得；先向右移动再向左移动也是如此。比较 `Turing.Tape` 与 @def:turm-configuration 的磁带：头在何处，空白符号在何处？
:::

::: lean exr:turm-lean
:::
