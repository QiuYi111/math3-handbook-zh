---
title: 跳跃
---

在$A$中可计算枚举的集合的对角线给出了一个比$A$更难的集合。

::: definition def:ahier-jump (图灵跃迁)
集合$A$的**图灵跃迁**是$A' = \{ e : \varphi^A_e(e) \downarrow \}$。它的迭代是$A^{(0)} = A$和$A^{(n + 1)} = (A^{(n)})'$。特别地，$\emptyset^{(n)}$是空集的第$n$次跃迁，并且$\emptyset'' = \emptyset^{(2)}$。
:::

::: lean def:ahier-jump
:::

使用预言$\emptyset$时，每个答案都是“否”，所以预言程序的表现和普通程序一样。

::: proposition prop:ahier-empty-jump ($\emptyset'$是$K$) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
$\emptyset' \le_1 K$ 和 $K \le_1 \emptyset'$。
:::

::: proof
给定一个oracle程序$e$，将每个$\mathrm{ask}(r, k)$替换为$\mathrm{dec}(z, k)$，其中$z \ne 1$是程序未使用的寄存器。则$R_z$保持为$0$，因此新指令跳转至$k$，正如$\mathrm{ask}(r, k)$使用oracle$\emptyset$时所做的那样。新的程序$P_{e^*}$在使用oracle$\emptyset$时运行如同程序$e$，且$e \mapsto e^*$是可计算的。所以$e \in \emptyset' \iff \varphi_{e^*}(e) \downarrow$。由s-m-n定理和填充（@prop:halt-padding）可知，存在一个单射的可计算函数$h$，对所有$y$满足$\varphi_{h(e)}(y) \simeq \varphi_{e^*}(e)$。于是$e \in \emptyset' \iff h(e) \in K$。反之，设$d^\circ$为程序$d$，其指令相同，但作为oracle程序读取。它从不提问，且$d \mapsto d^\circ$是可计算的。所以$d \in K \iff \varphi^\emptyset_{d^\circ}(d) \downarrow$，且对oracle程序的s-m-n定理和填充同样给出$K \le_1 \emptyset'$，方式相同。
:::

兰兰的Go函数`Plain`完成了这个替换。对于预言程序$0, \dots, 19999$以及输入$0$、$1$和$2$，两个运行在前$300$步内一致。

::: theorem thm:ahier-jump (跳跃定理) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
对于每一个集合 $A$：

1. $A'$是$A$中可计算枚举的；
2. $A'$在$A$中不可计算，所以$A <_T A'$；
3. 集合$B$是$A$中可枚举的，当且仅当$B \le_1 A'$。
:::

::: proof
1. 把通用预言程序运行在$(e, e)$上并使用预言$A$，它恰好就在$A'$处停机。
2. 若$\chi_{A'} = \varphi^A_d$，则让预言程序$p$在输入$e$时计算$\varphi^A_d(e)$，若结果是$1$就循环，若结果是$0$就停机。于是$p \in A' \iff \varphi^A_p(p) \downarrow \iff \varphi^A_d(p) = 0 \iff p \notin A'$，与@thm:halt-halting中一样，得到矛盾。另一方面，$A \le_1 A'$：由s-m-n定理和填充，令$g(x)$为忽略输入、询问$x \in A$、回答“是”就停机、回答“否”就循环的预言程序，且$g$是单射的。则$g(x) \in A' \iff x \in A$。所以$A <_T A'$。
3. 若$f$把$B$归约到$A'$，则$x \in B$当且仅当第1部分的程序在$f(x)$上停机。反之，设$B = W^A_c$。由s-m-n定理和填充，存在单射可计算函数$f$，使得对所有$y$都有$\varphi^A_{f(x)}(y) \simeq \varphi^A_c(x)$：程序$f(x)$忽略它的输入。则$f(x) \in A' \iff \varphi^A_{f(x)}(f(x)) \downarrow \iff x \in B$。
:::

把$A = \emptyset$代入第3部分，再次说明$K$是$\Sigma_1$-完全的，这是通过@prop:ahier-empty-jump得到的。

::: proposition prop:ahier-jump-monotone (跃迁是单调的) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
若$A \le_T B$，则$A' \le_1 B'$。所以$A \equiv_T B$蕴含$A' \equiv_T B'$。
:::

::: proof
$A'$是$A$的可计算枚举（c.e.）的，根据@thm:ahier-jump的第一部分，因此它也是$B$的可计算枚举（c.e.）的，根据@prop:ahier-preorder的第三部分。@thm:ahier-jump的第三部分给出$A' \le_1 B'$。
:::

所以$\emptyset <_T \emptyset' <_T \emptyset'' <_T \cdots$，下一节将把这些跃迁放进层级中。

::: check chk:ahier-jump
1. $\emptyset'$是可计算枚举的吗？$\emptyset''$是可计算枚举的吗？
2. 如果$A$是可判定的，那么$A'$按$\equiv_T$是什么？
3. $A \le_m B$是否蕴含$A' \le_m B'$？
:::
