---
title: 练习
---

::: exercise exr:rgm-add-trace {level=1}
在输入$2, 4$上运行@eq:rgm-add中的程序 Add。把完整的执行轨迹按@fig:rgm-opening的格式列成表格，并对照@prop:rgm-add检查步数。
:::

::: exercise exr:rgm-double {level=1}
编写一个计算$x \mapsto 2x$的程序。统计其在$x$上的运行步骤，并通过数学归纳法证明该步骤数。
:::

::: exercise exr:rgm-empty-program {level=1}
空程序，即没有指令的程序，在@def:rgm-program的意义下是否算作一个程序？它在输入$x$上的运行结果是什么？它计算的是哪一个一元部分函数？请列举两个其他计算相同函数的程序。
:::

::: exercise exr:rgm-monus-max-even {level=2}
编写程序以计算下列函数，并解释每个程序为何能正确工作。

1. 截断减法 $x \mathbin{\dot -} y$。
2. 最大值 $\max(x, y)$。
3. 偶数集的指示函数。
:::

::: exercise exr:rgm-codes {level=2}
1. 用质数幂计算序列$(1, 0, 2)$的编码，如@def:inc-godel-number；再用迭代配对计算，如@thm:rgm-sequence-coding。
2. 按迭代配对，哪些序列的编码是$3$、$5$和$20$？
3. 证明数$10$不是任何序列在质数幂编码下的编码。
:::

::: exercise exr:rgm-squares {level=2}
证明完全平方数集合$\{ 0, 1, 4, 9, \dots \}$是可判定的。描述一个判定它的宏程序，并说明其运行为何会终止。
:::

::: exercise exr:rgm-halts-even {level=2}
编写一个程序，当输入为 $x$ 时，恰好在 $x$ 为偶数时停止运行。然后编写一个程序，恰好在 $x$ 是 $3$ 的倍数时停止运行。
:::

::: exercise exr:rgm-bounded {level=2}
设$P$是程序，$x$是输入。

1. 假设在$P$于$x$上运行期间，每个寄存器的值始终不超过$B$。证明该运行要么终止，要么在至多$n(B + 1)^{m + 1}$步内重复一个配置，其中$n$是指令数，$R_0, \dots, R_m$是该运行使用的寄存器。
2. 由此推出：不含指令$\mathrm{inc}$的程序在每个输入上要么终止，要么重复一个配置。
3. 给出一个程序和输入，使得该程序既不终止，也不重复出现任何配置。
:::

::: exercise exr:rgm-padding {level=2}
证明：每个一元可计算函数都有无穷多个索引；对每个$e$，都有无穷多个$e'$满足$\varphi_{e'} = \varphi_e$。
:::

::: exercise exr:rgm-pairing-proof {level=3}
完整证明@thm:rgm-pairing-computable。验证$\pi$的宏程序，用其第3至第5行循环的不变量，证明它对每个$m, n$都给出$\pi(m, n)$。然后对$z$归纳，证明UnpairFst在输入$z$时停机，且$R_0 = \pi_1(z)$和$R_2 = \pi_2(z)$。
:::

::: exercise exr:rgm-sequence-proof {level=3}
完整证明@thm:rgm-sequence-coding。在第3部分，写出$\operatorname{entry}(z, i)$的宏程序，并证明它对每个输入都停机且给出正确值，包括满足$i = 0$或$i > \operatorname{lh}(z)$的输入。
:::

::: exercise exr:rgm-closure-proof {level=3}
证明@thm:rgm-decidable-closure，给出显式的宏程序，调用$P_A$和$P_B$，并用$\mathrm{dec}$的测试代替算术运算。然后证明：若$A \subseteq \mathbb{N}^2$可判定，则集合$\{ x : (x, y) \in A \text{ for some } y \le x \}$也可判定。
:::

::: exercise exr:rgm-nth-prime {level=3}
设$p_1 = 2$、$p_2 = 3$、$p_3 = 5$、…为质数，并对$n \ge 1$设$p(0) = 0$和$p(n) = p_n$。证明$p$可计算，并给出一个宏程序，它调用质数指示函数的程序。说明你的程序为什么对每个输入都停机。
:::

::: exercise exr:rgm-search {level=3}
设$f \colon \mathbb{N}^2 \to \mathbb{N}$是全可计算函数，$g(x)$是最小的$y$，使$f(x, y) = 0$成立；若不存在这样的$y$，则无定义。证明$g$是可计算的部分函数。给出一个$f$，使$g$为空函数；再给出一个$f$，使$g(x) = \lfloor \sqrt{x} \rfloor$。
:::

::: exercise exr:rgm-lambek {level=4 source=lambek1961}
Lambek的论文《How to program an infinite abacus》[@lambek1961]给出了一种带算盘上计数器的机器。

1. 阅读论文并列出其指令。它们与$\mathrm{inc}$、$\mathrm{dec}$和$\mathrm{halt}$相比如何？
2. Lambek将程序画成图。用他的记号画出@eq:rgm-mult中的程序Mult。
3. Lambek证明他的机器能计算由复合、递归和搜索定义的一类函数中的每个函数。本章的@prop:rgm-macro完成了他证明中的哪些步骤？
:::

::: exercise exr:rgm-shepherdson {level=4 source=shepherdson1963}
Shepherdson和Sturgis在《Computability of recursive functions》[@shepherdson1963]中定义了无限寄存器机。

1. 阅读他们的第一节等前几节。他们的机器有几组指令。将最接近我们的一组中的每条指令写成以$\mathrm{inc}$、$\mathrm{dec}$和$\mathrm{halt}$为基础的宏，也将我们的每条指令写成以他们的指令为基础的宏。
2. 他们证明，只需少数几种指令就足够。将他们对指令集的约简与@alg:rgm-expand的展开作比较。
3. 他们的哪些结果表明寄存器机计算部分递归函数？本卷第4章在哪里证明了同样的结论？
:::

::: exercise exr:rgm-compute {level=2 compute=true}
使用Go包`examples/F5/regm`，用`examples`中的`go test ./F5/regm`，或使用你自己的模拟器。

1. 在文中的输入上运行Add、Mult、Monus、Div和Rem，核对文中给出的每个步数和每个值。
2. 计算Mult在$x, y \le 20$上的步数，并核对@prop:rgm-mult的公式。
3. 用`ProgramOf`解码$e = 0, \dots, 30$的程序$P_e$，找出计算一元常量函数$1$的程序。
:::

::: exercise exr:rgm-lean {level=2 lean=true}
Mathlib用`Nat.pair`和`Nat.unpair`对有序对进行编码。在Lean中借助引理`Nat.unpair_pair`证明`Nat.unpair (Nat.pair 3 5) = (3, 5)`，借助`decide`证明`Nat.pair 3 5 = 28`。然后由`Nat.unpair_pair`和`Nat.pair_unpair`证明`Nat.pair`是双射。
:::

::: lean exr:rgm-lean
:::
