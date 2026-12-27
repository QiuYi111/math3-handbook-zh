---
title: 每个子句包含三个文字
---

## 从 CNF-SAT 到 3-SAT

后面各节的归约从子句都等长且较短的公式出发。为子句设置的构件就是图中的一个固定部分，或一个固定的数。

::: definition def:ckl-three-sat (3-SAT（三文字析取子句可满足性问题）)
**3-SAT** 是 CNF-SAT 的限制：每个子句恰有三个文字，来自三个不同的变量。
:::

::: lean def:ckl-three-sat
:::

::: theorem thm:ckl-three-sat (3-SAT 是 NP-完全的) {lean="none: the proof needs the theorem of Cook and Levin, which this library has not stated yet"}
3-SAT 是 NP-完全的。
:::

::: proof
3-SAT 属于 NP，因为它是 CNF-SAT 的特例。我们逐个子句地把 CNF-SAT 归约到它。首先，从每个子句中去掉重复的文字，并删去同时含某文字及其否定的子句，因为每个赋值都满足这种子句。设$C = (\ell_1 \vee \dots \vee \ell_k)$是剩下的一个子句，设$y$、$z$、$y_1, y_2, \dots$是新变量，每个子句用不同的新变量。

- 若$k = 3$，则保持$C$。
- 若$k = 2$，则使用$(\ell_1 \vee \ell_2 \vee y) \wedge (\ell_1 \vee \ell_2 \vee \neg y)$。
- 若$k = 1$，使用$(\ell_1 \vee \pm y \vee \pm z)$取所有四种符号组合得到的四个子句。
- 若$k = 0$，使用三个新变量的八个子句，包含所有符号组合。没有任何赋值能满足它们，也没有任何赋值能满足空子句。
- 若$k \ge 4$，使用这条链
$$
(\ell_1 \vee \ell_2 \vee y_1) \wedge (\neg y_1 \vee \ell_3 \vee y_2) \wedge (\neg y_2 \vee \ell_4 \vee y_3) \wedge \dots \wedge (\neg y_{k-3} \vee \ell_{k-1} \vee \ell_k).
$$

对于$k \le 2$，具有相同$\ell$部分的新子句只在新变量的符号上不同。所以总有一个新子句的某个新文字为假，且这一组子句对一个赋值成立，当且仅当该赋值满足$C$。

对于$k \ge 4$，设某赋值使$\ell_t$为真。令$y_i$在$i \le t - 2$时为真，在$i \ge t - 1$时为假。于是链中每个子句都有一个真文字：在$\ell_t$之前的子句由$y_i$成立，$\ell_t$的子句由$\ell_t$成立，之后的子句由$\neg y_i$成立。反过来，设所有$\ell_i$都为假。那么第一个子句迫使$y_1$为真，第二个迫使$y_2$为真，依此类推直到$y_{k-3}$，而最后一个子句为假。所以，当且仅当$C$被满足时，链对$y_i$有满足赋值。

每个短子句最多花$8$个子句，长为$k \ge 4$的子句花$k - 2$个子句，所以新公式的规模是$O(|\varphi|)$，一遍扫描就能写出。原公式可满足当且仅当新公式可满足，因为每个子句的新变量不出现在别的子句中。
:::

该包的函数`ToThreeSAT`依照证明，分情况处理。测试将其应用于包含0到6个文字的随机公式。它们验证每个结果中每个子句都有三个在不同变量上的文字，并且结果可满足当且仅当输入可满足。

“三”这个界限在很强的意义下是紧的。C. A. Tovey 在 1984 年证明，即使每个变量至多出现在四个子句中，3-SAT 仍是 NP-完全的[@tovey1984]。他还证明，若 3-SAT 公式中每个变量至多出现在三个子句中，则该公式总是可满足的。@exr:ckl-four-occurrences要求的是前半部分。

## 每个子句包含两个文字

每个子句含两个文字时，问题属于 P。2-SAT 是 CNF-SAT 限制到长度至多两个文字的子句。

::: proposition prop:ckl-two-sat (2-SAT 属于 P) {lean="none: the proof needs the implication graph of a formula and its strong components, which this library has not stated yet"}
对$n$个变量和$m$个子句，2-SAT 可在$O(n + m)$步内判定。
:::

::: proof
只含一个文字$\ell$的子句等同于$(\ell \vee \ell)$。第六章构造蕴含图：对每个子句$(a \vee b)$，从$\neg a$到$b$，以及从$\neg b$到$a$，各加一条弧。它证明，公式可满足当且仅当没有变量和它的否定处于同一个强连通分量（@exr:gra-two-sat）。强连通分量需要$O(n + m)$步。
:::

所以，从子句含两个文字到含三个文字，就是从线性时间到 NP-完全的跨越，除非$\mathrm{P} = \mathrm{NP}$。原因在归约中看得到：两个文字的子句就是两个蕴含，而蕴含可以沿图的路径接续。三个文字的子句说的是“若$a$和$b$都为假，则$c$为真”，而同时涉及两个文字的条件无法放进只含单个文字的图里。同样的情形也出现在@sec:ckl-colouring的染色中：两种颜色容易，三种颜色就难。

::: check chk:ckl-three-sat
1. 写出子句$(x_1 \vee x_2 \vee x_3 \vee x_4 \vee x_5)$的链，并在仅$x_4$为真时给新变量赋值。
2. 为什么不同子句的新变量必须不同？
3. 写出$(x_1 \vee x_2) \wedge (\neg x_1 \vee x_2) \wedge (\neg x_2 \vee x_1)$的蕴含图。该公式可满足吗？
:::
