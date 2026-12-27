---
title: 练习
---

::: exercise exr:tdeg-antisymmetric {level=1}
$\le_m$对集合是反对称的吗：$A \le_m B$和$B \le_m A$能否推出$A = B$？
:::

::: exercise exr:tdeg-k-join {level=1}
证明$K \oplus K \equiv_m K$，并证明$K \oplus \overline{K}$既不是c.e.的，也不是余c.e.的。
:::

::: exercise exr:tdeg-finite-simple {level=1}
一个有限集是简单的吗？一个可判定集，其补集无限，是简单的吗？
:::

::: exercise exr:tdeg-zero-degree {level=1}
证明$\emptyset$、$\mathbb{N}$和所有偶数都属于$\mathbf{0}$，尽管它们的m-度不同。
:::

::: exercise exr:tdeg-m-not-one {level=2}
证明$\{ 0 \} \equiv_m \{ 0, 1 \}$，但不证明$\{ 0, 1 \} \le_1 \{ 0 \}$。所以$1$-度把一些m-度分裂开来。
:::

::: exercise exr:tdeg-diagonal-creative {level=2}
证明$\{ e : \varphi_e(e) = 0 \}$是创造性的。
:::

::: exercise exr:tdeg-productive {level=2}
利用@prop:tdeg-k-creative，证明$\overline{K}$、$E = \{ e : W_e = \emptyset \}$和$\mathrm{Tot}$是生成集。
:::

::: exercise exr:tdeg-join-lub {level=2}
证明$\deg(A \oplus B)$是$\deg(A)$和$\deg(B)$在图灵度中的最小上界。
:::

::: exercise exr:tdeg-simple-intersection {level=2}
设$S_1$和$S_2$是简单集。证明$S_1 \cap S_2$是简单集。
:::

::: exercise exr:tdeg-above-uncountable {level=2}
证明：在每一个度$\mathbf{a}$之上，存在不可数多个度。
:::

::: exercise exr:tdeg-injury-bound {level=3}
证明：在@alg:tdeg-friedberg-muchnik中，要求$R_i$至多行动$2^i$次。
:::

::: exercise exr:tdeg-independent {level=3}
构造两两$A_i \not\le_T A_j$的集合$A_0, A_1, A_2, \dots \le_T \emptyset'$，适用于所有$i \ne j$。使用有限扩张，每个集合对应一个字符串。
:::

::: exercise exr:tdeg-relative {level=3}
证明对于每一个集合$C$，都存在集合$A, B$，使得$C \le_T A$、$C \le_T B$、$A, B \le_T C'$、$A \not\le_T B$和$B \not\le_T A$成立。
:::

::: exercise exr:tdeg-effective-inseparable {level=3}
设$A = \{ e : \varphi_e(e) = 0 \}$和$B = \{ e : \varphi_e(e) = 1 \}$。求一个全可计算的$q$，使得当$A \subseteq W_a$、$B \subseteq W_b$和$W_a \cap W_b = \emptyset$成立时，有$q(a, b) \notin W_a \cup W_b$。由此再次推导出@thm:cenum-inseparable。
:::

::: exercise exr:tdeg-post1944 {level=4 source=post1944}
阅读 Post 的演讲。他称一个补集无限的可枚举集$S$为 *超简单*，如果不存在可计算的、两两不相交的有限集序列$D_0, D_1, \dots$，且其中每个集合都与$\overline{S}$相交。这里，一个程序在输入$n$时输出$D_n$的列表。证明超简单集是简单集。Post 排除了哪些将$K$归约到超简单集的情形？
:::

::: exercise exr:tdeg-friedberg1957 {level=4 source=friedberg1957}
阅读弗里德伯格的笔记。将他的构造与@alg:tdeg-friedberg-muchnik进行比较：他如何选择见证者，以及他如何保护计算过程？
:::

::: exercise exr:tdeg-compute {level=2 compute=true}
使用 Go 包 `examples/F5/priority`。

1. 运行`FriedbergMuchnik(First(50), 300)`。数一数其中的动作，找出最后一个动作，并检查没有要求被破坏。解释原因。
2. 在`First(49)`前加上`Wait`，再次运行。哪些要求被破坏，各被破坏了几次？
:::

::: exercise exr:tdeg-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，用`partrec_iff_forall_turingReducible`证明两个部分递归函数$f, g \colon \mathbb{N} \rightharpoonup \mathbb{N}$是图灵等价的，即`f ≡ᵀ g`。这说明了部分递归函数的`TuringDegree`是什么？
:::

::: lean exr:tdeg-lean
:::
