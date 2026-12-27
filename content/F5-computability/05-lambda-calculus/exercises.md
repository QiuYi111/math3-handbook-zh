---
title: 练习
---

::: exercise exr:lcalc-free {level=1}
求出$(\lambda x.\, x y)(\lambda y.\, y z)\, x$的自由变量，并给出一个与之α等价的项，其中没有变量既是绑定的又是自由的。
:::

::: exercise exr:lcalc-first {level=1}
将$(\lambda x y.\, x) a b$和$(\lambda x y.\, x)(\lambda z.\, z)\, a b$化为标准形式，并计数步骤。
:::

::: exercise exr:lcalc-add {level=2}
按正规序将$\mathsf{add}\, c_2 c_3$归约到$c_5$，并写出$6$步中的每一步。
:::

::: exercise exr:lcalc-and {level=2}
给出$\mathsf{and}$、$\mathsf{or}$和$\mathsf{not}$在$\mathsf{true}$和$\mathsf{false}$上的项，并检查它们的表格。
:::

::: exercise exr:lcalc-strategies {level=2}
设$D = \lambda x.\, x x x$。分别按正规序和应用序归约$(\lambda x.\, z)(D D)$。项的大小会怎样变化？
:::

::: exercise exr:lcalc-exp-zero {level=2}
1. 证明$\mathsf{exp}\, c_m c_0 \twoheadrightarrow_\beta \lambda x.\, x$，并说明它与$c_1$不是β相等的。
2. 证明：对每个$n$，$\lambda m n.\, n\, (\mathsf{mult}\, m)\, c_1$都计算出$m^n$。
:::

::: exercise exr:lcalc-ackermann {level=3}
设 $T = \lambda f n.\, n f (f c_1)$，因此 $\mathsf{ack} = \lambda m.\, m T\, \mathsf{succ}$。

1. 证明：对于@def:prec-ackermann中的函数$A$，有$\mathsf{ack}\, c_m c_n =_\beta c_{A(m, n)}$。
2. 第三章证明了$A$不是原始递归的。为什么由迭代构造出的$\mathsf{ack}$不会与此相矛盾？
:::

::: exercise exr:lcalc-weak-cr {level=3}
1. 证明：若$M \to_\beta N_1$且$M \to_\beta N_2$，则$N_1$和$N_2$有共同的归约结果。
2. 找出对象$a, b, c, d$以及它们之间的步骤，使其具有第1问的性质，且其中$b$有两个不同的正规形式。为什么这不与@thm:lcalc-church-rosser矛盾？
:::

::: exercise exr:lcalc-eater {level=3}
找出一个项$M$，使得对每个项$N$都有$M N =_\beta M$；并证明$M$没有β正规形式。
:::

::: exercise exr:lcalc-bracket-beta {level=3}
证明：将λ项$M$翻译成组合子后，再按@eq:lcalc-ski把它读作λ项，所得结果与$M$β相等。
:::

::: exercise exr:lcalc-undecidable {level=3}
第6章证明：不存在一个程序，能对一个寄存器程序$e$和输入$x$判断$e$在$x$上是否停机。由此推出：不存在一个程序，能判断一个闭λ项是否有β正规形式。
:::

::: exercise exr:lcalc-church1941 {level=4 source=church1941}
Church 1941年的著作在λI演算中进行，其中只有当$x$在$M$中自由出现时，$\lambda x.\, M$才是一个项。

1. 若$M$是λI项且$M \to_\beta N$，则$N$是λI项且具有$\operatorname{FV}(N) = \operatorname{FV}(M)$。
2. $c_0$、$c_1$、$\mathsf{succ}$、$\mathsf{add}$、$\mathsf{mult}$和$\mathsf{K}$中，哪些是λI项？为什么 Church 让数从$1$开始？
:::

::: exercise exr:lcalc-schonfinkel1924 {level=4 source=schonfinkel1924}
Schönfinkel 的论文除了$\mathsf{S}$和$\mathsf{K}$之外，还有组合子$\mathsf{B}$和$\mathsf{C}$，满足$\mathsf{B}\, f g x = f (g x)$和$\mathsf{C}\, f x y = f y x$。用$\mathsf{S}$和$\mathsf{K}$表示$\mathsf{B}$和$\mathsf{C}$，并用弱步验证。
:::

::: exercise exr:lcalc-compute {level=2 compute=true}
使用 Go 包`examples/F5/lambda`，用来自`examples`的`go test ./F5/lambda`进行测试，或使用自己的程序。

1. 对$n \le 5$按正规序归约$\mathsf{fact}\, c_n$，并核对@fig:lcalc-factorial中的步骤。
2. 对$m, n \le 3$归约$\mathsf{ack}\, c_m c_n$，并验证$\mathsf{ack}\, c_3 c_3$在$3\,795$步内到达$c_{61}$。
3. 将$c_2$翻译成组合子，把它应用于$f$和$x$，并数出到$f (f x)$的弱步数。
:::

::: exercise exr:lcalc-lean {level=2 lean=true}
在 Lean 中，假设`Church α := (α → α) → α → α`，定义两个数的乘积，并用`rfl`验证$2 \cdot 3 = 6$。定义从`ℕ`到`Church α`的映射`ofNat`，并证明`Church.add (ofNat m) (ofNat n) = ofNat (m + n)`。
:::

::: lean exr:lcalc-lean
:::
