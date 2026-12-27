---
title: 练习
---

::: exercise exr:cenum-evens {level=1}
用@thm:cenum-equivalent-forms的四种形式分别描述偶数集合。
:::

::: exercise exr:cenum-squares {level=1}
证明$x \mapsto x^2$的值域是可枚举的。再证明每个严格递增的全计算函数的值域都是可判定的。由此得出：没有程序能按递增顺序打印$K$的元素。
:::

::: exercise exr:cenum-injective {level=1}
证明每个无限可枚举集都是某个单射全计算函数的值域。哪些可枚举集不是？
:::

::: exercise exr:cenum-dlo {level=1}
证明稠密线性序且无端点的理论$\mathrm{DLO}$是可判定的。使用@prop:dfn-dlo-complete。
:::

::: exercise exr:cenum-uniform {level=2}
求两个变量的全计算函数$u$和$i$，使得对所有的$a$和$b$，都有$W_{u(a, b)} = W_a \cup W_b$和$W_{i(a, b)} = W_a \cap W_b$。
:::

::: exercise exr:cenum-decidable-subset {level=2}
证明每一个无限可枚举集都有一个无限可判定子集。
:::

::: exercise exr:cenum-tot-diagonal {level=2}
不借助 @thm:cenum-rice-shapiro 证明 $\mathrm{Tot}$ 不是可计算枚举的。假设 $\mathrm{Tot}$ 是一个总可计算的 $h$ 的值域，考察 $x \mapsto \varphi_{h(x)}(x) + 1$。
:::

::: exercise exr:cenum-graph {level=2}
证明部分函数$f \colon \mathbb{N} \rightharpoonup \mathbb{N}$可计算，当且仅当它的图$\{ (x, y) : f(x) = y \}$是可枚举的。
:::

::: exercise exr:cenum-cofinite {level=2}
证明$\{ e : \mathbb{N} \setminus W_e \text{ is finite} \}$既不是可枚举集（c.e.），也不是余可枚举集（co-c.e.）。
:::

::: exercise exr:cenum-self-domain {level=2}
证明存在$e$满足$W_e = \{ e \}$，也存在$e$，使得$P_e$和$P_{e + 1}$计算同一个函数。
:::

::: exercise exr:cenum-finite-codes {level=3}
借助$\operatorname{code}(\pi(x_1, \theta(x_1)), \dots, \pi(x_k, \theta(x_k)))$对一个函数$\theta$进行编码，其定义域为$x_1 < \dots < x_k$。设$\mathcal{C}$为一个可计算枚举类。证明：$\mathcal{C}$中所有有限函数的代码组成的集合是可计算枚举的。
:::

::: exercise exr:cenum-converse {level=3}
设$\mathcal{C}$为在$\overline{K}$的某一个点上$\psi$有定义的所有部分可计算函数的类。证明$\mathcal{C}$具有性质@thm:cenum-rice-shapiro，但不是可计算枚举的。
:::

::: exercise exr:cenum-index-inseparable {level=3}
用@thm:cenum-recursion证明$\{ e : \varphi_e(0) = 0 \}$和$\{ e : \varphi_e(0) = 1 \}$是递归不可分离的。
:::

::: exercise exr:cenum-simple {level=3}
波斯特把可计算枚举集$S$称为*简单*的，如果$\overline{S}$是无限的且不包括任何无限的可计算枚举集[@post1944]。让一个程序对所有$e$、$x$和$t$交错运行；并对每个$e$，把它在$W_e$中找到的第一个$x > 2e$放入$S$。证明$S$是简单的，但不是可判定的。
:::

::: exercise exr:cenum-kleene1938 {level=4 source=kleene1938}
克林给出了这一形式的递归定理：对每个部分可计算函数$\psi(z, x)$，都存在一个$e$，对所有$x$，均有$\varphi_e(x) \simeq \psi(e, x)$。由@thm:cenum-recursion推出它，再由它推出@thm:cenum-recursion。
:::

::: exercise exr:cenum-thompson1984 {level=4 source=thompson1984}
为汤普森的编译器建模。设$h$为全函数且可计算，即诚实的编译器。设$L \ne s$和$L'$是三个数：登录程序、编译器的源代码和带后门的登录程序。证明存在一个$e$，它满足$\varphi_e(L) = L'$、$\varphi_e(s) = e$，并对所有其他$x$满足$\varphi_e(x) = h(x)$。解释为什么$e$在拿到干净的源代码$s$后会在输出中复制出它自己。
:::

::: exercise exr:cenum-compute {level=2 compute=true}
使用 Go 包`examples/F5/ce`。

1. 运行`EnumerateK(60)`。它会列出$K$中的多少个成员？不超过$60$的数中，哪些没有被列出？
2. 为斐波那契数编写一个 transformer，就像测试中的`fact`是阶乘的 transformer 一样，然后在$20$上运行它求不动点。它能在$1000$单位的燃料耗尽前完成吗？
3. 在包`main`中编写一个 Go 程序，用`fmt.Printf`打印它自己的文本；再编写一个测试，像`TestQuine`那样将输出与文件逐字节比较。
:::

::: exercise exr:cenum-lean {level=2 lean=true}
在带 Mathlib 的 Lean 中，证明满足如下条件的谓词`p : ℕ → Prop`是可计算的：它有`DecidablePred`的实例，并且`REPred p`和`REPred fun n => ¬p n`都成立。使用`ComputablePred.computable_iff_re_compl_re`，并指出它是本章的哪一个定理。
:::

::: lean exr:cenum-lean
:::
