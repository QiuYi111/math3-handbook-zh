---
title: 练习
---

::: exercise exr:murec-total {level=1}
$x \mapsto \mu y \, [\, x + y = 3 \,]$是全函数吗？给出它的定义域和值，并说明它在哪些地方无定义，是@fig:murec-search两种情况中的哪一种造成的。
:::

::: exercise exr:murec-sqrt-ten {level=1}
在$x = 10$处计算$\mu y \, [\, y^2 \ge x \,]$，写出搜索尝试的每个$y$对应的测试值。把结果与$10$的整数平方根比较，说明在哪些$x$上这两个函数一致。
:::

::: exercise exr:murec-half {level=1}
利用@prop:murec-inverse，把$x \mapsto 2x$的逆函数写成一个最小化形式。给出它的定义域，并用@prop:murec-inverse的第2部分判断$13$和$14$是否在值域中。
:::

::: exercise exr:murec-isqrt {level=2}
设 $r(x) = \lfloor \sqrt{x} \rfloor$。

1. 证明$r(x) = \mu y \, [\, (y + 1)^2 > x \,]$，且搜索在某个$y \le x$处停止。
2. 由此得出：$r$是原始递归的，依据是@def:prec-bounded-minimization。
3. 将$r$写成一个含有一个$\operatorname{Mu}$的项，如@fig:murec-search所示，并在$x = 10$处用预算评估器或手动计算其值。
:::

::: exercise exr:murec-finite-domain {level=2}
1. 证明$f(x) = \mu y \, [\, \operatorname{sg}(x \mathbin{\dot -} 2) + y = 0 \,]$在定义域$\{0, 1, 2\}$上是部分递归的。
2. 证明：每个定义域有限的偏函数都是偏递归的。
:::

::: exercise exr:murec-composition-domain {level=2}
设 $h(x) = \mu y \, [\, 2y = x \,]$ 和 $q(x) = \mu y \, [\, y^2 = x \,]$。求 $h \circ q$、$q \circ h$ 和 $\operatorname{zero} \circ h$ 的定义域，结合 @prop:murec-composition-partial。$\operatorname{zero} \circ h$ 是函数 $\operatorname{zero}$ 吗？
:::

::: exercise exr:murec-config-code {level=2}
将第一章程序 Add 的输入 $0, 1$运行，作为配置 $(\ell; r_0, r_1, r_2, r_3)$。计算第一个配置和终止配置的代码 @eq:murec-config-code，以及该运行过程的代码 $U$。此运行过程与 @fig:murec-t-predicate的运行过程共享哪些配置代码？
:::

::: exercise exr:murec-goldbach {level=2}
1. 把@eq:murec-goldbach括号内的谓词用量词表示，量词以$2n$为界，并由此得出它是原始递归的。
2. 设$G(n)$为@eq:murec-goldbach的括号内的谓词，设$\gamma'(x) = \mu n \, [\, n \ge x \wedge G(n) \,]$。证明$\gamma'$是部分递归的；证明哥德巴赫猜想成立当且仅当$\gamma'$的定义域为空；并证明$\gamma'$的定义域有限当且仅当该猜想有有限多个反例。
3. 这并不能让程序判断该猜想是否成立。
:::

::: exercise exr:murec-integers {level=2}
用代码$\zeta$的@sec:murec-equivalence：

1. 计算$-2$、$3$和$-6$的码，并验证代码分别为$3$和$6$的两个整数的乘积的码是$11$；
2. 把整数的乘法按码写成分类定义，并证明它是原始递归的。
:::

::: exercise exr:murec-rule110 {level=2}
把一行为$n$个单元格的串$w_1 \cdots w_n \in \{0, 1\}^n$编码为$\operatorname{code}(w_1, \dots, w_n)$。

1. 证明这个映射是原始递归的：输入一行的码，输出经过规则110一步之后该行的码，其中两端之外补$0$。
2. 证明$(z, t) \mapsto$$t$步之后的行的码是原始递归的。
3. 这个练习复制了@thm:murec-step-primitive的哪一部分？
:::

::: exercise exr:murec-compile-registers {level=3}
1. 证明@alg:murec-compile针对$\operatorname{Mu}(f)$的宏程序不会改变$R_1, \dots, R_k$，而针对$\operatorname{Rec}(f, g)$的宏程序仅改变$R_0$和$R_k, R_{k + 1}, R_{k + 2}$。
2. 程序$\mathrm{copy}(2, 0)$、$\mathrm{halt}$用于$\operatorname{proj}^3_2$，它命名了$R_0$和$R_2$。只用$R_2$之后的新寄存器，按@alg:rgm-expand展开它，在$5, 7, 9$上运行，并说明哪里出了问题。然后改用$R_3$之后的新寄存器再展开一次。
:::

::: exercise exr:murec-step-clear {level=3}
给寄存器机添加指令$\mathrm{zero}(r)$，它把$R_r$设为$0$，然后执行下一条指令；它的编号是$3r + 2$，而$\mathrm{inc}(r)$和$\mathrm{dec}(r, j)$分别变成$3r + 1$和$3\pi(r, j) + 3$。证明该机器满足@thm:murec-step-primitive所述的形式，并由此得出正规形定理对该机器成立。
:::

::: exercise exr:murec-graph {level=3}
利用@def:murec-t-predicate中的$T = T_1$和$U$，证明：

1. 恰好当$\exists s \, T(e, x, s)$时，$\varphi_e(x)$有定义；
2. $\varphi_e(x) = y$当且仅当$\exists s \, [\, T(e, x, s) \wedge U(s) = y \,]$。

所以，可计算函数的定义域和图像都是原始递归关系的投影。第8章为这类集合命名。
:::

::: exercise exr:murec-pair-search {level=3}
证明在@prop:murec-one-mu中可以把函数$u$取为$\pi_1$，即一对的第一分量：每个以$k$个变量为输入的部分递归函数$f$，都是某个原始递归的$g$的$f(x) \simeq \pi_1(\mu z \, [\, g(x, z) = 0 \,])$。（搜索值和运行组成的数对。）
:::

::: exercise exr:murec-kleene1936 {level=4 source=kleene1936}
阅读克莱尼关于广义递归函数的论文 [@kleene1936]。

1. 它以什么形式陈述范式定理？它的谓词与@def:murec-t-predicate中的$T_k$有何不同？后者编码寄存器程序的运行。
2. 克莱尼研究的是由方程组定义的广义递归函数，而不是程序。在他的证明中，什么相当于程序的一次运行？
:::

::: exercise exr:murec-gandy1980 {level=4 source=gandy1980}
阅读甘迪关于机制原理的论文@gandy1980。

1. 用你自己的话陈述他的四个原则，并验证一个在有限行上运行的细胞自动机，如@fig:murec-gandy，是否满足这些原则。
2. 考虑这样一台机器：它的所有部件都能在一步之内互相作用，不论距离多远，部件的数量也不受限制。它违反了哪条原理？为什么甘迪定理因此对它计算什么不提供任何结论？
:::

::: exercise exr:murec-compute {level=2 compute=true}
使用 Go 包`examples/F5/mu`和来自`examples`的`go test ./F5/mu`，或者使用你自己的程序。

1. 将包中的术语$\operatorname{mult}$、$\dot -$和$\lfloor \sqrt{\cdot} \rfloor$编译成寄存器程序，对表格@sec:murec-to-machines中的参数运行这些程序，并验证表格中的值、指令和步骤。
2. 用`Eval`计算同样的项，并检查调用次数。编译后程序的步数是否大致上是调用次数的某个固定倍数？
3. 找出使`Eval`得到$\lfloor \sqrt{20} \rfloor$的最小预算。
:::

::: exercise exr:murec-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，由`Primrec.nat_mul`、`Primrec.succ`、`Primrec.id`、`Primrec.comp`、`Primrec₂.comp`和`Primrec.to_comp`证明`Computable (fun n : ℕ => n * n + 1)`。然后阅读`Nat.rfind_spec`、`Nat.rfind_min`和`Nat.Partrec.Code.exists_code`的陈述，指出它们分别对应本章中的哪些结果。
:::

::: lean exr:murec-lean
:::
